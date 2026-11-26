# Chromium 渲染管线（四）：Paint 阶段 —— 三层嵌套 div 如何变成绘制指令

> 系列文章：以一个三级嵌套 div 为例，追踪它从 DOM 到像素的完整旅程。
> 上一篇：[PrePaint 阶段——属性树的构建](./prepaint.md) · 下一篇：[Compositing 阶段——从 PaintArtifact 到 cc::Layer](./compositing.md)
>
> 本系列基于 2026-07 的 Chromium checkout。

## 概述

Layout 算出了三个盒子的几何，PrePaint 构建了属性树（`transform: translate(50px)`、`opacity: 0.5`）。**Paint 阶段**把盒子的外观真正"画"出来：遍历布局树，把每个盒子的绘制指令录制成**显示项（display item）**，再把显示项按属性分组为 **paint chunk**，最终封装成一份 **PaintArtifact**。

本文的例子是一个三级嵌套结构：

```html
<div style="width:100px;height:100px;background:red;opacity:0.5;transform:translate(50px);padding: 5px; box-sizing: border-box">
  <div style="width: 50px; height: 50px; background:blue; padding: 10px; box-sizing: border-box">
    <div style="width: 25px; height: 25px; background: yellow"></div>
  </div>
</div>
```

它比单个 div 多出三个值得追踪的问题：

1. **只有最外层 div 是合成层，里面两层不是**——为什么？
2. **三个矩形怎么被画进同一段指令流**——内层元素没有自己的 transform / opacity，它们的绘制会落在哪里？
3. **`opacity` 作用在最外层，却同时影响里面两层**——这个"分组"语义在哪一层实现？

先看最终产物，再往回追：

```
PaintArtifact
├─ DisplayItemList:
│    [0] DrawingDisplayItem  client=外层 div  type=kBoxDecorationBackground
│         visual_rect=(0,0,100,100)  record=[DrawRectOp(red)]
│    [1] DrawingDisplayItem  client=中层 div  type=kBoxDecorationBackground
│         visual_rect=(5,5,50,50)    record=[DrawRectOp(blue)]
│    [2] DrawingDisplayItem  client=内层 div  type=kBoxDecorationBackground
│         visual_rect=(15,15,25,25)  record=[DrawRectOp(yellow)]
└─ PaintChunks:
     [0] PaintChunk  包含 item[0]、item[1] 和 item[2]
         properties = TransformNode(translate(50px,0)) · EffectNode(opacity 0.5)
```

三个矩形是三条独立的绘制指令，但**共用同一个 chunk**，transform 和 opacity 完全不在指令里——它们是 chunk 的属性状态。下面逐层解释这是怎么来的。

---

## 一、生命周期入口：Paint 阶段在哪里

浏览器把一帧的工作拆成一组固定阶段，用一个状态机（`DocumentLifecycle`）串起来。Paint 阶段是其中之一，由 `LocalFrameView::UpdateLifecyclePhasesInternal` 推进到 `kPaintClean` 时执行：

```
LocalFrameView::UpdateLifecyclePhasesInternal(target_state=kPaintClean)
└─ RunPaintLifecyclePhase(PaintBenchmarkMode::kNormal)
   └─ PaintTree(...)
```

状态机里对这一步的注释值得注意：

```
// In InPaint step, paint artifacts are generated and raster invalidations
// are issued.
// In CAP, composited layers are generated/updated.
//
// 【译】在 InPaint 这一步，会生成 paint artifact 并发出 raster invalidation；
// 在 CAP 这一步，会生成/更新 composited layer。
kInPaint,
kPaintClean,
```

**分层（生成 composited layers）也属于 Paint 阶段**，但发生在 PaintArtifact 产出之后——也就是本文结尾的 CAP 部分。

`PaintTree` 是本次绘制的总指挥，骨架是：

```
frame_view.Lifecycle().AdvanceTo(kInPaint);
CullRectUpdater::Update();          // 先算裁剪矩形
GraphicsContext graphics_context(paint_controller);
PaintFrame(graphics_context);        // 真正的绘制
paint_controller->CommitNewDisplayItems();
frame_view.Lifecycle().AdvanceTo(kPaintClean);
```

其中 `PaintController` 的职责注释一句话概括了它：

```
// Responsible for processing display items as they are produced, and producing
// a final paint artifact when complete. This class includes logic for caching,
// cache invalidation, and merging.
//
// 【译】负责在 display item 产生的过程中处理它们，并在完成时产出一份最终的
// paint artifact。这个类还包含缓存、缓存失效与合并的逻辑。
```

注意 "caching, cache invalidation, and merging"——它不只是个容器，还是缓存系统的大脑。

---

## 二、从根 Layer 开始：为什么最外层 div 独占一个 layer

绘制从根 PaintLayer 开始：

```
PaintLayerPainter layer_painter(*root_layer);
layer_painter.Paint(context, paint_flags);
```

`PaintLayerPainter::Paint` 对**每个 paint layer** 做两件事：**建立 layer chunk**，然后**按 phase 分发绘制**。

关键在"哪些元素有 paint layer"。最外层 div 因为 `opacity < 1` 和 `transform` 成为 **stacked element**，`LayoutBox::LayerTypeRequired()` 返回 `kNormalPaintLayer`——它有**自己的 self-painting layer**，会单独经历一次完整的 layer 绘制流程。

里面两层 div 都只是普通块级元素，没有 transform、没有 opacity，**不构成 self-painting layer**。它们不会得到自己的 layer，而是在外层 layer 的绘制过程中被**递归**画进去。

这是本例第一个重要结论：**layer 的边界决定了谁的属性状态独立生效**。最外层的 transform/opacity 之所以能"包裹"住里面两层，正是因为它们处在同一个 layer、同一套属性状态之下。

### 2.1 建立 layer chunk

`PaintLayerPainter::Paint` 首先为整个 layer 打开一个 paint chunk，属性状态取父元素的 `LocalBorderBoxProperties()`——这正是 PrePaint 构建的属性树接入绘制路径的入口：

```
layer_chunk_properties.emplace(
    controller, object.FirstFragment().LocalBorderBoxProperties(),
    paint_layer_, DisplayItem::kLayerChunk);
```

### 2.2 Paint phase 顺序

接着按固定顺序分发绘制。先画 layer 自己的背景：

```
if (should_paint_background) {
  PaintWithPhase(PaintPhase::kSelfBlockBackgroundOnly, context, paint_flags);
}
```

再建 foreground chunk，按顺序画后代：

```
PaintWithPhase(PaintPhase::kDescendantBlockBackgroundsOnly, ...);  // 后代块背景
PaintWithPhase(PaintPhase::kForcedColorsModeBackplate, ...);       // 强制色模式背板
PaintWithPhase(PaintPhase::kFloat, ...);                           // 浮动
PaintWithPhase(PaintPhase::kForeground, ...);                      // 前景
PaintWithPhase(PaintPhase::kDescendantOutlinesOnly, ...);          // 后代轮廓
```

这个顺序解释了三个矩形的 z 序：**先画红（外层背景）、再画蓝（中层背景）、最后画黄（内层背景）**——后画的叠在先画的之上。

---

## 三、Fragment 与 Phase：绘制的两个维度

每个 phase 内部，还要沿另一个维度遍历：**fragment**。

一个元素的内容可能被拆成多个 fragment（多列、分页），每个 fragment 有自己的几何。本例的三个 div 都是简单块级元素，各只有 **一个 fragment**。

```
for (const FragmentData& fragment : FragmentDataIterator(...)) {
  ...
  PaintFragmentWithPhase(phase, fragment, fragment_idx, physical_fragment, ...);
}
```

`PaintFragmentWithPhase` 做两件核心的事：

**其一，CullRect 可见性检查。** 它在 Paint 阶段开头由 `CullRectUpdater::Update()` 统一算好，写入 `FragmentData`。不可见直接返回。对本例，三个 div 都在视口内（先假设如此），通过。

**其二，挂属性状态。** 用该 fragment 的 `LocalBorderBoxProperties()` 创建 `ScopedPaintChunkProperties`：

```
ScopedPaintChunkProperties fragment_properties(
    context.GetPaintController(),
    fragment_data.LocalBorderBoxProperties(), fragment, ...);
```

这是一个 RAII 对象：构造时在 PaintController 中记录"当前属性状态"，析构时恢复。**作用域内产生的所有显示项，都会关联到同一套 transform/clip/effect**——合成线程后续可以批量施加，而不必让每个显示项各存一份。

然后委托给绘制器（NG 布局路径走 `BoxFragmentPainter`）：

```
BoxFragmentPainter(*physical_fragment).Paint(paint_info);
```

**phase 在交给子元素时的转换**：`PaintInfo::ForDescendants()` 把 `kDescendantBlockBackgroundsOnly` 转回 `kBlockBackground` 再传给后代。这一步在每个「父 → 子」的绘制交接点都会发生一次（完整走法见 5.1）。

---

## 四、画红色：从 phase 到 DrawRectOp

这是本文最核心的调用链。`BoxFragmentPainter::Paint` 逐层下钻，为最外层 div 画出一个红色矩形：

```
PaintFragmentWithPhase
└─ BoxFragmentPainter::Paint
   └─ PaintInternal
      └─ PaintObject
         └─ PaintBoxDecorationBackground
            └─ PaintBoxDecorationBackgroundWithRect
               └─ PaintBoxDecorationBackgroundWithDecorationData
                  └─ PaintBoxDecorationBackgroundWithRectImpl
                     └─ PaintBackground
                        └─ BoxPainterBase::PaintFillLayers
                           └─ PaintFillLayer
                              └─ PaintFillLayerBackground
                                 └─ context.FillRect(...)
```

### 4.1 三层绘制结构

`BoxFragmentPainter::Paint` 有个典型的三层结构：

```
Paint()         - 入口，判断是否原子绘制（<img>/<video> 可一次性画完）
   ↓
PaintInternal() - 按 phase 分发
   ↓
PaintObject()   - 执行实际绘制
```

本例的最外层 div 是普通 `LayoutBlock`，`IsPaintedAtomically()` 为 false，走正常分阶段路径。

`PaintInternal` 中，phase 从 `kBlockBackground` 转为 `kSelfBlockBackgroundOnly`：

```
if (ShouldPaintSelfBlockBackground(original_phase)) {
  info.phase = PaintPhase::kSelfBlockBackgroundOnly;
  ...
  PaintObject(info, paint_offset);          // 画自己的背景
  // 有 overflow 滚动时这里还会再调一次，画滚动内容空间背景
}
if (original_phase != PaintPhase::kSelfBlockBackgroundOnly) {
  ScopedBoxContentsPaintState contents_paint_state(...);
  PaintObject(contents_paint_state.GetPaintInfo(), ...);   // 画内容/后代
}
```

`PaintObject` 在 `kSelfBlockBackgroundOnly` 下画完背景就 `return`——这就是"只画自己、不管子元素"的 phase。子元素留到后续 phase 处理（第五节）。

### 4.2 计算绘制区域

```
if (paint_info.IsPaintingBackgroundInContentsSpace()) {
  // 滚动内容空间：包含整个溢出区域
  paint_rect = layout_box.ScrollableOverflowRect();
  background_client = &layout_box.GetScrollableArea()
                           ->GetScrollingBackgroundDisplayItemClient();
} else {
  // 普通情况：border box
  paint_rect.offset = paint_offset;
  paint_rect.size = box_fragment_.Size();     // 100x100
  background_client = &GetDisplayItemClient();
}
```

最外层 div 没有滚动，走 else：`paint_rect = {0, 0, 100, 100}`（相对局部空间），`background_client` 是最外层 div 的 `DisplayItemClient`。

**DisplayItemClient 是显示项的身份标识**，用于缓存查找：同一个 client 的显示项下一帧可以复用，跳过整个绘制。

### 4.3 BoxDecorationData：决定画什么

```
BoxDecorationData box_decoration_data(paint_info, box_fragment_);
if (!box_decoration_data.ShouldPaint()) return;
```

`BoxDecorationData` 分析样式决定画什么：`ShouldPaintBackground()`、`ShouldPaintBorder()`、`ShouldPaintShadow()`、`HasAppearance()`。最外层 div 只有背景。背景色来自 ComputedStyle：

```
Color BackgroundColor() const {
  return style_.VisitedDependentColor(GetCSSPropertyBackgroundColor());
}
```

返回 `#ff0000`。注意样式解析早在 Layout 之前的 style recalc 阶段就已完成——Paint 只是读结果。

### 4.4 DrawingRecorder：录制的边界

```
if (DrawingRecorder::UseCachedDrawingIfPossible(
        paint_info.context, background_client, display_item_type)) {
  return;   // 缓存命中直接返回
}
DrawingRecorder recorder(paint_info.context, background_client,
                         display_item_type, visual_rect);
```

`DrawingRecorder` 是一个 RAII 对象——**这就是"显示项"的录制边界**：

- **构造时**：`BeginRecording()` 开启一个新的 `PaintOpBuffer`
- **作用域内**：所有绘制调用都往这个 buffer 里 push 指令
- **析构时**：`EndRecording()` 取出 `PaintRecord`，封装成 `DrawingDisplayItem` 交给 PaintController

### 4.5 填充层：PaintFillLayers → PaintFillLayer

`BoxPainterBase::PaintFillLayers` 按**逆序**迭代 `FillLayer` 链（本例只有最底层），逐个调用 `PaintFillLayer`。后者先决定画不画：

```
const FillLayerInfo fill_layer_info =
    GetFillLayerInfo(color, bg_layer, bleed_avoidance, ...);
if (!fill_layer_info.should_paint_image && !fill_layer_info.should_paint_color)
  return;
```

`FillLayerInfo` 里 `should_paint_color = is_bottom_layer && ...`——**只有最底层会画背景色**（上层被图片盖住），这是 CSS 语义。本例走快速路径 `PaintFastBottomLayer`，直接 `context.FillRoundedRect(...)`（矩形无圆角，退化为画矩形）。

### 4.6 最终落笔：FillRect → DrawRectOp

颜色装进 `cc::PaintFlags`，然后画矩形：

```
void GraphicsContext::FillRect(const gfx::RectF& rect, const Color& color, ...) {
  cc::PaintFlags flags = ImmutableState()->FillFlags();
  flags.setColor(color.toSkColor4f());      // 红色写进 PaintFlags
  flags.setBlendMode(xfer_mode);
  DrawRect(rect, flags, auto_dark_mode);
}
```

`DrawRect` 最终调用 `canvas_->drawRect(...)`。这里的 canvas 是 `cc::PaintCanvas`——而绘制状态下，它的实现是 **`RecordPaintCanvas`：把绘制调用录进一个 `PaintOpBuffer`**（光栅化时则换成 backed-by-SkCanvas 的实现）。

**于是最外层 div 的背景落盘为：**

```
cc::DrawRectOp { rect = SkRect(0,0,100,100), flags = PaintFlags(#ff0000) }
```

放进一个 `cc::PaintRecord`。**`translate(50px)` 和 `opacity: 0.5` 都不在这里**——它们只存在于 chunk 的属性状态中（第九节），在合成/光栅阶段才起作用。

### 4.7 显示项诞生：DrawingRecorder 析构

作用域结束时 `DrawingRecorder` 析构，把整个 record 变成显示项：

```
DrawingRecorder::~DrawingRecorder() {
  context_.GetPaintController().CreateAndAppend<DrawingDisplayItem>(
      client_, type_, visual_rect_, context_.EndRecording(), ...);
}
```

`CreateAndAppend` 在 `DisplayItemList` 里就地（placement new）构造出 `DrawingDisplayItem`，随后进入 `ProcessNewItem` 完成注册与分块。

---

## 五、递归画子元素：三层如何被画进同一个 layer

### 5.1 phase 是怎么一层层传下去的

"后代背景"这一趟遍历的起点是 layer 绘制器：`PaintLayerPainter::PaintForegroundPhases` 对 layer 根元素以 `kDescendantBlockBackgroundsOnly` 调用 `PaintWithPhase`。完整走法如下（以最外层 div 为 layer 根）：

```
PaintLayerPainter::PaintForegroundPhases                       ← 起点
└─ PaintWithPhase(kDescendantBlockBackgroundsOnly)
   └─ BoxFragmentPainter::Paint(外层 div, phase=kDescendantBlockBackgroundsOnly)
      └─ PaintInternal
         │  ShouldPaintSelfBlockBackground(该 phase) == false
         │  → 不画自己的背景，phase 原样保留
         └─ PaintObject(...)                                     ← 进入"遍历后代"分支
            └─ PaintBlockChildren(...)
               ├─ PaintInfo paint_info_for_descendants = paint_info.ForDescendants();   ← ★转换点
               │    kDescendantBlockBackgroundsOnly  →  kBlockBackground
               └─ BoxFragmentPainter(中层 div).Paint(paint_info_for_descendants)
                  └─ PaintInternal                      ← 中层 div 收到的是 kBlockBackground
                     ├─ ShouldPaintSelfBlockBackground(kBlockBackground) == true
                     │  → info.phase = kSelfBlockBackgroundOnly → 画蓝色
                     └─ ShouldPaintDescendantBlockBackgrounds(kBlockBackground) == true
                        → info.phase = kDescendantBlockBackgroundsOnly
                        └─ PaintObject(...) → PaintBlockChildren(...)
                           └─ ForDescendants() → kBlockBackground
                              └─ BoxFragmentPainter(内层 div).Paint(...) → 画黄色
```

四个关键点：

**其一，起点是「第二趟」遍历。** 外层 div 作为 self-painting layer 的根，先后被两趟 phase 走过：第一趟 `kSelfBlockBackgroundOnly` 画红背景（第四节），第二趟才是这里的 `kDescendantBlockBackgroundsOnly`。

**其二，名字里的 "Descendant...Only" 是说「只画后代、不含自己」。** 所以外层 div 收到它时**不画自己**——`ShouldPaintSelfBlockBackground()` 只认 `kBlockBackground` 和 `kSelfBlockBackgroundOnly`，不认这个 phase，于是跳过画背景，直接去遍历后代。

**其三，转换发生在交给子元素的那一刻。** `PaintBlockChildren` 取出 `PaintInfo::ForDescendants()` 的结果传给每个子元素，而这个函数做的唯一事情就是：

```
if (phase == PaintPhase::kDescendantBlockBackgroundsOnly)
  phase = PaintPhase::kBlockBackground;
```

phase 枚举自己的注释把这条约定写得很明白：

```
// Paint backgrounds of non-self-painting descendants only. The painter should
// call each non-self-painting child's paint method by passing
// PaintInfo::ForDescendants() which converts kDescendantBlockBackgroundsOnly
// to kBlockBackground.
//
// 【译】只绘制"非 self-painting 后代"的背景。绘制者应当以
// PaintInfo::ForDescendants() 去调用每个非 self-painting 子元素的 paint 方法，
// 该函数会把 kDescendantBlockBackgroundsOnly 转换成 kBlockBackground。
```

所以**子元素收到的从来不是 `kDescendantBlockBackgroundsOnly`，而是 `kBlockBackground`**（语义为「画自己 + 后代」）。

**其四，中层 div 会把 phase 再翻回去。** 中层 div 收到 `kBlockBackground` 后，`PaintInternal` 里有一段：

```
if (ShouldPaintDescendantBlockBackgrounds(original_phase))
  info.phase = PaintPhase::kDescendantBlockBackgroundsOnly;
```

而 `ShouldPaintDescendantBlockBackgrounds()` 对 `kBlockBackground` **也返回 true**。于是每往下走一层，这个循环就完整转一圈：

```
收到 kBlockBackground  →  画自己  →  翻成 kDescendantBlockBackgroundsOnly
                                     →  ForDescendants() 换成 kBlockBackground  →  交给孩子
```

只有 layer 根是特例——它因为背景已被第一趟画掉，直接以 `...Only` 起步，跳过"画自己"那一拍。层级再深也只是把这个循环多转一圈（黄里面还有绿，就是绿再走一遍）。这也说明背景绘制是**深度优先、前序**的：`PaintBlockChildren` 对每个孩子是"画孩子的背景 → 立刻递归进孩子的孩子"。

顺带一条跳过规则：`PaintBlockChildren` 遍历子元素时会**跳过有 self-painting layer 的孩子**（`HasSelfPaintingLayer()`），那些孩子由 layer 树遍历（`PaintLayerPainter`）单独绘制。这正是「外层 div 由 `PaintLayerPainter` 用两个 phase 画、里面两层由 `PaintBlockChildren` 递归画」的代码依据。

### 5.2 内层元素是怎么画的

三层走的是**同一套绘制代码**，只是参数不同：每一层的 `paint_offset` 是它在父坐标系里的位置，`paint_rect.size` 是各自的盒子尺寸，颜色各自不同。

**关键点一：坐标全在同一个空间。** 外层的 transform 给整棵子树建立了一个局部坐标系（第四篇里冻结出来的 `外层::Transform` 节点），三层画的矩形都记在这个坐标系里的坐标：

- 红 `(0,0,100,100)`（外层，第四节画）
- 蓝 `(5,5,50,50)`（中层——外层的 `padding: 5px` 把它推离了原点）
- 黄 `(15,15,25,25)`（内层——外层的 5px + 中层的 `padding: 10px` 累加起来）

三者处在**同一个局部坐标系**里，蓝色那个 (5,5)、黄色那个 (15,15) 就是它们在该坐标系里的实际位置（不是相对各自父元素的局部坐标）。外层的 `translate(50px)` 不在其中任何一个坐标里。

**关键点二：内层元素根本没有切换属性状态。** 这一点容易想当然。中层、内层 div 都不是 self-painting layer，它们**不走 `PaintFragmentWithPhase`**（那是 layer 自身 fragment 的路径，其中的 `ScopedPaintChunkProperties` 只被 `PaintLayerPainter` 用到）。它们走的是 `PaintBlockChildren → PaintBlockChild → BoxFragmentPainter::Paint`。

它们的属性由每层 `PaintInternal` 开头的 `ScopedPaintState` 处理。`AdjustForPaintProperties()` 的做法是：从当前属性出发，**只有当该 fragment 真的带 `PaintOffsetTranslation` / `Transform` / `Effect` 节点时，才推入一份新的 chunk 属性**（而且这些节点对非 stacked 元素来说只能是恒等变换 / 无真实效果——真实的 transform、opacity 会让元素成为 self-painting layer，由 `PaintLayerPainter` 负责）。本例的中层、内层 div 都没有这些节点——**即使内层已经被中层的 padding 推到了 (10,10)**——于是 `ScopedPaintState` 什么都不推，它们直接画进**当前正在生效的 chunk**，也就是外层 layer 打开的那个 chunk。可见"偏移"是 paint offset 的事、"chunk 属性"是 property node 的事，两者互不影响。

所以三条显示项落在同一个 chunk，原因不是"切换后发现属性相同"，而是**内层元素压根没有切换属性状态**。如果其中任何一层带了会生成属性节点的样式（transform、opacity、`overflow: hidden` 的 clip 等），`ScopedPaintState` / `ScopedBoxContentsPaintState` 就会在这里推入新属性，chunk 随之断开。

这就回答了开头的第二个问题：**三层元素被画进了同一个 layer chunk，因为它们共享同一套属性状态**。一旦属性状态发生任何变化，这里就会断开（见第七节的反例）。

---

## 六、DisplayItem 与缓存

### 6.1 结构

```
struct DrawingDisplayItem {
  Id id;                            // { client_id, type, fragment }
  const PaintRecord record;         // 上面那些 DrawRectOp 所在
  gfx::Rect visual_rect;            // 局部空间（transform 节点坐标）下的边界
};
```

- **Type**：三个 div 都是 `kBoxDecorationBackground`（背景绘制属于 Drawing 类别）。
- **Id**：`(client_id, type, fragment)` 三元组，`client_id` 区分是外、中、内哪一层。
- **VisualRect**：注释写得很明白——"the bounding box of all pixels of this display item, in the transform space of the containing paint chunk"。本例中三个分别是 `(0,0,100,100)`、`(5,5,50,50)`、`(15,15,25,25)`。

### 6.2 存储与失效

`DisplayItemList` 是一段就地存储的 `ItemSlot` 数组，显示项在其中 placement-new，尽可能避免拷贝。

缓存判定的核心是：

```
DisplayItemClient::IsValid()  ==  (GetPaintInvalidationReason() == kNone)
```

`Invalidate()` 按"最大失效原因"单调更新。命中路径 `UseCachedItemIfPossible` 按 `(client_id, type, fragment)` 在上一帧的列表里找旧项，找到就整项搬进新列表（`AppendByMoving`），**不重新执行绘制代码**。

首帧 `cache_is_all_invalid_ = true`，三个 div 都走完整录制；从第二帧起，只要没失效，三条 `DrawRectOp` 都不会被重新生成（第十一节有完整走查）。

---

## 七、PaintChunk：为什么三个矩形在同一个 chunk

单个显示项只描述"画什么"，**在哪套 transform/clip/effect 下画**由 chunk 决定。

```
struct PaintChunk {
  wtf_size_t begin_index;    // 在 DisplayItemList 中的区间
  wtf_size_t end_index;
  Id id;                     // 跨帧匹配用
  PropertyTreeState properties;   // 本 chunk 的完整属性
  gfx::Rect bounds;               // 局部空间
  ...                             // 不透明区域、是否含文本等分析结果
};
```

### 7.1 分段规则

`PaintChunker` 的规则一句话："contiguous ranges of the display list with identical properties"。

- `WillCreateNewChunk()`：`will_force_new_chunk_ || current_properties_ != chunks_.back().properties`——**属性树状态一旦变化就开新 chunk**
- 否则，新显示项只是把当前 chunk 的 `end_index` 推进一格，并 Union 它的 bounds

### 7.2 本例的 chunk

外层 layer 打开 chunk 时用的是外层元素的 `LocalBorderBoxProperties()`。里面两层的属性与它相同，所以三条显示项落在同一个 chunk：

```
PaintChunk {
  properties: TransformNode = translate(50px, 0)   ← PrePaint 构建
              EffectNode    = opacity: 0.5          ← PrePaint 构建
              ClipNode      = (继承，无自身 clip)
  bounds:     局部空间 (0,0,100,100)
  display items: [ 红 DrawRectOp, 蓝 DrawRectOp, 黄 DrawRectOp ]
}
```

**这就是"transform / opacity 不打进绘制坐标"的原因**：绘制指令永远只记录局部坐标，变换与透明度由 chunk 的属性状态统一施加。

### 7.3 反例：什么时候会断开

如果给中层 div 加上 `overflow: hidden`，它会引入自己的 ClipNode（作用于它的**内容**），属性状态与外层不再相同，PaintChunker 会在这里断开：

```
PaintChunk[0]  外层属性状态         [ 红 DrawRectOp, 蓝 DrawRectOp ]
PaintChunk[1]  中层的 Contents 属性  [ 黄 DrawRectOp ]（含 clip）
```

注意断点的位置：蓝色的**自身背景**不受自己 overflow 的裁剪，所以仍留在外层 chunk；被裁的是它的**内容**（黄），于是黄被隔到新 chunk。**chunk 的数量，直接反映了这一片内容里"属性状态的切换次数"**——这也是后续合成阶段做裁剪、可见性判断、层划分的基本单位。

### 7.4 chunk 上的分析结果

每加入一个显示项，`IncrementDisplayItemIndex` 会顺便分析它：

- 更新 `chunk.bounds` 与 `drawable_bounds`
- 纯色矩形是完全不透明的 → `rect_known_to_be_opaque = (0,0,100,100)`
- 检查 record 里有没有文字指令（决定 LCD 亚像素文本能否启用）——本例没有

这些标记是给下游光栅化阶段做优化用的。

---

## 八、PaintArtifact：Paint 阶段的最终产物

```
class PaintArtifact {
  HeapVector<DisplayItem> display_item_list_;   // 就地存储的显示项数组
  PaintChunks chunks_;                          // HeapVector<PaintChunk>
  DebugInfo debug_info_;                        // client 名 / DOMNodeId（调试用）
};
```

它的注释说明了双重身份：

```
// A PaintArtifact represents the output of painting, consisting of paint chunks
// and display items (in DisplayItemList).
//
// A PaintArtifact not only represents the output of the current painting, but
// also serves as cache of individual display items and paint chunks for later
// paintings as long as the display items and paint chunks are valid.
//
// 【译】PaintArtifact 表示绘制的输出，由 paint chunk 与 display item（存放在
// DisplayItemList 中）组成。
//
// PaintArtifact 不仅表示当前这一次绘制的输出；只要其中的 display item 与
// paint chunk 仍然有效，它同时充当后续绘制的缓存。
```

产出流程：`PaintTree` 里创建 `PaintController` → 画完 → `CommitNewDisplayItems()`：

```
const PaintArtifact& PaintController::CommitNewDisplayItems() {
  paint_chunker_.Finish();                       // 收尾所有 chunk
  PaintArtifact& paint_artifact = *new_paint_artifact_;
  new_paint_artifact_ = nullptr;                 // 之后任何绘制都会崩溃，防止误改已提交数据
  if (persistent_data_) {
    old_paint_artifact_ = persistent_data_->current_paint_artifact_.Get();
    persistent_data_->CommitNewDisplayItems(paint_artifact, ...);
  }
  return paint_artifact;
}
```

提交后 `cache_is_all_invalid_ = false`，`current_paint_artifact_` 指向新产物——它同时成为**下一帧的缓存来源**。

---

## 九、坐标、transform 与 opacity 都去哪了

### 9.1 为什么是局部坐标

**三个显示项记录的都是局部坐标**，`translate(50px)` 没有被应用进去。证据链：
1. `PaintOffset()` 的定义就是"相对 fragment 属性树状态中 transform 节点原点的偏移"
2. 背景矩形构造时 `paint_rect.offset = paint_offset; paint_rect.size = box_fragment_.Size()`
3. `VisualRect` 与 chunk `bounds` 的注释都明说"in the coordinate space of the containing transform node"

也就是说：

> **最终屏幕位置 = 布局位置 + paint offset + 属性树变换**，绘制时只负责前两段里的局部部分，变换段留给合成阶段。

### 9.2 group opacity：一个必须理解的语义

`opacity: 0.5` 在最外层元素上，但**三个矩形都被它影响**。这不是巧合，而是 CSS 的**分组（group）语义**：元素的 `opacity < 1` 会创建一个组，后代先作为一个整体被渲染，然后整组一起施加透明度。

在本例中：

- **分组渲染**：先画红（100×100），再画蓝（50×50，位于红内部 (5,5) 处），再画黄（25×25，位于蓝内部 (10,10) 处、即红内部 (15,15) 处），得到一个组
- **整组 50%**：`结果 = 背景×0.5 + 组×0.5`

所以组内每个区域都是纯粹的 50% 颜色：

| 区域 | 组内最上层的颜色 | 结果 |
|------|----------------|------|
| 黄方块 `(15,15)`–`(40,40)` | 黄 | `0.5×黄 + 0.5×背景` |
| 蓝方块剩下的部分 | 蓝 | `0.5×蓝 + 0.5×背景` |
| 红方块剩下的部分 | 红 | `0.5×红 + 0.5×背景` |

如果换成"三个 div 各加 `opacity: 0.5`"（不分组），以最内区域为例：

```
0.5×黄 + 0.5×( 0.5×蓝 + 0.5×( 0.5×红 + 0.5×背景 ) )
= 0.5×黄 + 0.25×蓝 + 0.125×红 + 0.125×背景
```

蓝色和红色都会透出来，颜色明显不同。**这就是为什么最外层的 opacity 能"包住"里面两层——它作用在组上，而不是逐个元素上。**

而这个"组"在实现上就是：**三条显示项落在同一个 chunk，该 chunk 的 EffectNode 携带 opacity 0.5**。属性状态天然地完成了分组。

### 9.3 这个组最终怎么执行

chunk 上的 EffectNode 在合成阶段有两种落地方式（取决于元素是否被提升为独立合成层）：

- **提升为合成层**：EffectNode 变成 cc 层的属性，元素内容先画到离屏 render surface，再整体施加 alpha 合成
- **留在层内**：转换器直接在 `PaintOpBuffer` 里插入一条 `SaveLayerAlphaOp` 把整段内容包起来

本例的最外层 div 因为有 `transform` + `opacity`，很可能走前一条路。无论哪条，**绘制指令本身都不需要知道 opacity 存在**。

---

## 十、缓存：第二帧与第三帧

假设页面继续渲染。多级缓存让"什么都没变"的帧几乎零成本：

| 层级 | 缓存对象 | 命中后跳过 |
|------|---------|-----------|
| Paint | DisplayItem | 整个绘制逻辑（第一节的调用链） |
| CAP | cc 层内容 | 重新录制 cc::DisplayItemList |
| Raster | Tile | GPU 光栅化 |
| GPU | 纹理 | 重新上传 |

**第二帧（无变化）**：`UseCachedDrawingIfPossible` 对红、蓝、黄三条显示项都命中，直接搬进新列表，三条 `DrawRectOp` 都不重新生成 → CAP 检测到内容未变 → tile 未失效 → 直接复用上一帧的 GPU 纹理。

**第三帧（中层 div 改色）**：Style 变化触发 `client.Invalidate(kStyle)` → 缓存失效 → 重新执行完整绘制，生成新的 `DrawRectOp`（新颜色）→ CAP 重新录制该层内容 → 相关 tile 失效 → 重新光栅化。注意**只有失效的那条显示项重录**，另外两条仍走缓存。

**transform 动画则完全不进 Paint**：PrePaint 阶段直接把新矩阵推给合成器，显示项一条都不动——这正是属性树与显示项解耦换来的收益。

---

## 十一、交出 PaintArtifact：CAP 与后续

Paint 的最后一步是把 PaintArtifact 转成合成器的输入，这一过程叫 **CAP（Compositing After Paint）**，由 `PaintArtifactCompositor::Update` 完成，分三个阶段：

1. **Layerize**：分析各 chunk 的属性和失效范围，决定分层策略
2. **UpdateCompositedLayer**：创建/更新 `cc::Layer`，把显示项转成 cc 的 `DisplayItemList`（`PaintChunksToCcLayer`）
3. **PropertyTreeManager**：把 Blink 的 paint property tree 映射到 cc 的 property trees

本文的 chunk 属性 `TransformNode(translate)` + `EffectNode(opacity 0.5)`，在这一步成为 cc 属性树上对应的节点。之后：

```
主线程                          CAP 产出 cc::Layer 树 + 属性树
   │
   ├─ commit ─────────────────→ cc impl 线程（pending tree）
   │                              │  PictureLayerImpl 持有 DisplayItemList
   │                              │  TileManager 按视口调度光栅化
   │                              ↓
   │                           viz / GPU 进程
   │                              │  反序列化 op → Skia 光栅化成纹理
   │                              ↓
   └──────────────────────────── 屏幕
```

光栅化时，`PaintOpBuffer` 里的 `DrawRectOp` 被回放成像素；而 chunk 上的 transform / opacity，在这个阶段才真正作用到结果上。**CAP 如何分层与合并、这些属性如何映射到 cc 属性树，是下一篇的主题。**

---

## 十二、调用链总结

### 从 Paint 入口到三条绘制指令

```
LocalFrameView::UpdateLifecyclePhasesInternal(kPaintClean)
└─ RunPaintLifecyclePhase
   ├─ PaintTree  [AdvanceTo(kInPaint)]
   │  ├─ CullRectUpdater::Update
   │  └─ PaintFrame → FramePainter::Paint
   │     └─ PaintLayerPainter(root_layer).Paint
   │        ├─ ScopedPaintChunkProperties(外层 LocalBorderBoxProperties, kLayerChunk)
   │        ├─ PaintWithPhase(kSelfBlockBackgroundOnly)          ── 红色
   │        │  └─ PaintFragmentWithPhase
   │        │     └─ BoxFragmentPainter::Paint → PaintInternal → PaintObject
   │        │        └─ PaintBoxDecorationBackground
   │        │           ├─ DrawingRecorder(kBoxDecorationBackground)
   │        │           └─ PaintBackground → PaintFillLayers → PaintFillLayer
   │        │              └─ PaintFastBottomLayer
   │        │                 └─ context.FillRect → DrawRect
   │        │                    └─ canvas->drawRect(SkRect(0,0,100,100), flags(red))
   │        │                       → DrawRectOp 进 PaintOpBuffer
   │        │           [析构] CreateAndAppend<DrawingDisplayItem>
   │        │
   │        └─ PaintWithPhase(kDescendantBlockBackgroundsOnly)     ── 蓝、黄
   │           └─ BoxFragmentPainter::Paint(外层 div) → PaintInternal → PaintObject
   │              └─ PaintBlockChildren
   │                 ├─ paint_info.ForDescendants()
   │                 │    kDescendantBlockBackgroundsOnly → kBlockBackground
   │                 └─ BoxFragmentPainter(中层 div).Paint(phase=kBlockBackground)
   │                    ├─ 画蓝：canvas->drawRect(SkRect(5,5,50,50), flags(blue))
   │                    └─ PaintInternal 把 phase 翻回 kDescendantBlockBackgroundsOnly
   │                       └─ PaintBlockChildren → ForDescendants() → kBlockBackground
   │                          └─ BoxFragmentPainter(内层 div).Paint
   │                             └─ 画黄：canvas->drawRect(SkRect(15,15,25,25), flags(yellow))
   │
   ├─ CommitNewDisplayItems
   └─ AdvanceTo(kPaintClean)
   └─ PushPaintArtifactToCompositor（CAP，在 kPaintClean 之后）
```

### 核心数据结构

```
PaintOp（基类）
  ├─ DrawRectOp / DrawRRectOp / DrawPathOp ...
  ├─ DrawImageRectOp / DrawTextBlobOp ...
  └─ SaveLayerOp / SaveLayerAlphaOp / SaveLayerFiltersOp ...

PaintRecord
  └─ PaintOpBuffer: [PaintOp, PaintOp, ...]      // 连续内存里的指令流

DisplayItem
  └─ DrawingDisplayItem { Id, VisualRect, PaintRecord }

PaintChunk
  ├─ begin_index / end_index                     // 对应的显示项区间
  ├─ PropertyTreeState (transform, clip, effect)
  └─ bounds / 不透明区 / has_text

PaintArtifact
  ├─ DisplayItemList: [DisplayItem, ...]
  └─ PaintChunks: [PaintChunk, ...]
```

### 几个反复出现的设计要点

1. **指令与属性分离**：显示项只记录局部几何，transform/clip/effect 全部挂在 chunk 上。这让滚动、动画、变换不必重录指令。
2. **分组由属性状态天然表达**：本例的 group opacity 不需要任何特殊代码——三条显示项共享同一个带 opacity 的 EffectNode，就自动构成了一个组。
3. **chunk 数量 = 属性切换次数**：给中层 div 加一个 `overflow: hidden` 会让一个 chunk 变成两个。chunk 是后续合成优化的基本单位。
4. **缓存优先**：`DisplayItem → 层内容 → tile → GPU 纹理` 四级缓存，每级都以"这一段是否失效"为前提，失效粒度越细越好。
5. **RAII 管理生命周期**：`DrawingRecorder`、`ScopedPaintChunkProperties` 都用构造/析构自动圈定作用域，边界清晰不易出错。

---

## 补充

### 为什么最外层 div 是 self-painting layer

`LayoutBox::LayerTypeRequired()`：`IsStacked()`（有 transform 或 opacity < 1）→ `kNormalPaintLayer`。stacking context 的形成细节见系列第二篇（Layout 阶段）。

### 滚动 / 动画时的行为

- **滚动**：位置变化 → paint offset 变化 → PrePaint 判定失效（`kLayout` 原因）→ chunk 重建；但显示项内容若未变，仍能按 id 命中缓存
- **transform 动画**：`DirectlyUpdateCcTransform` 直接把新矩阵推到合成器，**不走 Paint**
- **opacity 动画**：更新 EffectNode 的 opacity 即可，显示项不变

### 本系列其他篇章

| 篇目 | 内容 |
|------|------|
| 一：总览 | 渲染管线生命周期与各阶段产物 |
| 二：Layout | 样式计算、几何诞生、PaintLayer / stacking context |
| 三：PrePaint | 属性树构建、paint invalidation |
| 四：Paint（本文） | 显示项、paint chunk、PaintArtifact |
| 五：Compositing 与 Raster | cc 层、属性树映射、tile 光栅化 |

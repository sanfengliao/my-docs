# Chromium 渲染管线（三）：PrePaint 阶段 —— 属性树的构建与失效

> 系列文章：以一个三级嵌套 div 为例，追踪它从 DOM 到像素的完整旅程。
> 上一篇：[Layout 阶段——几何的诞生](./layout.md) · 下一篇：[Paint 阶段——显示项的诞生](./paint.md)
>
> 本系列基于 2026-07 的 Chromium checkout。文中只保留文件路径、不标注行号——源码在持续迭代，行号会漂移，文件与函数名才是稳定的锚点。

## 概述

Layout 算出盒子几何（100×100 等），但**位置信息没有进入绘制坐标**——盒子画在自己的局部空间里，真正决定它"在屏幕上哪里"的，是 **paint property tree（属性树）**。PrePaint 阶段的任务（`document_lifecycle.h` 的职责注释）：

```cpp
// In InPrePaint step, any data needed by painting are prepared.
// Paint property trees are built and paint invalidations are issued.
//
// 【译】在 InPrePaint 这一步，绘制所需的数据会被准备好：构建 paint property
// tree，并发出 paint invalidation。
kInPrePaint,
kPrePaintClean,
```

**贯穿本文的例子**——三层嵌套，只有最外层带 transform / opacity：

```html
<div style="width:100px;height:100px;background:red;opacity:0.5;transform:translate(50px);padding: 5px; box-sizing: border-box">
  <div style="width: 50px; height: 50px; background:blue; padding: 10px; box-sizing: border-box">
    <div style="width: 25px; height: 25px; background: yellow"></div>
  </div>
</div>
```

这个例子最值得注意的一点是：**三个元素里，只有最外层会产生属性树节点**。中层和内层都是普通块级元素——没有 transform、没有 opacity、没有 overflow——它们不建任何节点，却依然正确地画在父元素坐标系里。外层和中层都用 `padding` 把下一层推离原点：外层 `padding: 5px` 让中层相对外层偏移 (5,5)，中层 `padding: 10px` 再让内层偏移 (10,10)，于是**内层相对外层的总偏移是 (15,15)**——这些非零偏移**同样不需要任何节点**（`box-sizing: border-box` 只是让盒子自身尺寸不变，与本文主题无关）。也就是说，"建不建节点"和"偏移是不是零"完全是两回事。要理解"为什么不用建"和"不建怎么还能定位"，就必须搞清楚 PrePaint 的两条主线：**paint offset 的隐式累积 / 显式冻结**，以及**属性树的父子连接规则**。

PrePaint 结束时，这三个元素会构建出这样的属性树（先给结论，下文逐步推导）：

```
┌─ Transform 树 ──────────────────────────────────────────────┐
│ Root()                                                       │
│  └─ VisualViewport::ScrollTranslation   translate(0,0)      │ ← 视觉视口
│     └─ LayoutView::PaintOffsetTranslation 恒等               │ ← 根 LayoutView
│        └─ LayoutView::ScrollTranslation  translate(0,-scrollY)│
│           └─ 外层::PaintOffsetTranslation  translate(8,8)   │ ← body margin 累积后被冻结
│              └─ 外层::Transform  translate(50,0)           │ ← CSS transform
│                 │     origin(50,50)                          │
│                 └─ [中层 / 内层：继承，无节点]               │
├─ Effect 树 ──────────────────────────────────────────────────┤
│ Root()                                                       │
│  └─ 外层::Effect  opacity 0.5                                │ ← 只有外层有 opacity
│        local_transform_space = 外层::Transform               │
├─ Clip 树 ────────────────────────────────────────────────────┤
│ Root() → LayoutView::OverflowClip(视口) → [三层都继承，无节点] │
└──────────────────────────────────────────────────────────────┘
```

> **版本差异提醒**：本 checkout 已完全 unified compositing（CAP）——`PaintLayerCompositor` 已从代码库删除，生命周期里"compositing"只剩 `kInCompositingInputsUpdate`（只做 `UpdateDescendantDependentFlags()`，不建层）；真正的分层发生在 Paint 阶段之后（系列第五篇）。`Document::UpdateLifecycleToPrePaintClean` 在此版本不存在，PrePaint 由 `LocalFrameView::UpdateLifecyclePhases` 驱动。

---

## 一、生命周期入口

**调用链**：

```
LocalFrameView::UpdateLifecyclePhases(kPrePaintClean)        local_frame_view.cc
└─ UpdateLifecyclePhasesInternal                             local_frame_view.cc
   ├─ RunCompositingInputsLifecyclePhase                     local_frame_view.cc
   └─ RunPrePaintLifecyclePhase                              local_frame_view.cc
      └─ PrePaintTreeWalk().WalkTree(*this)                  pre_paint_tree_walk.cc
```

`RunPrePaintLifecyclePhase`（`local_frame_view.cc`）：

```cpp
    Lifecycle().AdvanceTo(DocumentLifecycle::kInPrePaint);
    GetPage()->GetLinkHighlight().UpdateBeforePrePaint();
    PrePaintTreeWalk().WalkTree(*this);
```

`PrePaintTreeWalk` 的类注释（`pre_paint_tree_walk.h`）：

```cpp
// This class walks the whole layout tree, beginning from the root
// LocalFrameView, across frame boundaries. Helper classes are called for each
// tree node to perform actual actions.  It expects to be invoked in InPrePaint
// phase.
//
// 【译】这个类会走遍整棵布局树，从根 LocalFrameView 开始、跨越 frame 边界。
// 每访问一个树节点就会调用辅助类去做实际的动作。它应当在 InPrePaint 阶段被调用。
```

`local_frame_view.cc` 还注明 Compositing Inputs 阶段与 PrePaint 对开发者不区分，devtools 的 trace 事件里都归在 "PrePaint" 下。

---

## 二、执行流程：一次 PrePaint 的主循环

### 2.1 三层循环

PrePaint 的整个执行是**三层层叠的遍历**：

```
WalkTree(root_frame_view)              pre_paint_tree_walk.cc  ① 跨 frame
└─ Walk(LocalFrameView)                                          ② 每个 frame
   └─ Walk(LayoutView) → … → 递归                               ③ 布局树
      └─ WalkInternal(每个 LayoutObject)
```

- ① `WalkTree`：从根 `LocalFrameView` 开始，穿过 frame 边界（iframe 内的 frame 也会走到）；
- ② `Walk(LocalFrameView)`：为每个 frame 建立遍历上下文——`PaintPropertyTreeBuilder::SetupContextForFrame` 把 frame 的位置累进 paint offset（`paint_property_tree_builder.cc`：`context.current.paint_offset += PhysicalOffset(frame_view.Location())`），并初始化 absolute/fixed 两套平行上下文；
- ③ `Walk(LayoutView)`：进入布局树，对每个 LayoutObject 递归调 `WalkInternal`。

### 2.2 WalkInternal：每个对象的三步曲

`WalkInternal`（`pre_paint_tree_walk.cc`）对每个 LayoutObject 做三件事：**更新自身属性**、**失效检查**、**更新子代属性**：

```cpp
  std::optional<PaintPropertyTreeBuilder> property_tree_builder;
  if (context.tree_builder_context) {
    property_tree_builder.emplace(object, pre_paint_info,
                                  *context.tree_builder_context);
    property_tree_builder->UpdateForSelf();          // ① 自身属性
  }
  ...
  if (paint_invalidator_.InvalidatePaint(...)) {...} // ② 失效检查
  if (context.tree_builder_context) {
    property_tree_builder->UpdateForChildren();       // ③ 子代属性（clip/scroll 等）
    property_tree_builder->IssueInvalidationsAfterUpdate();
  }
```

`UpdateForSelf` 的顺序（`paint_property_tree_builder.cc`，`FragmentPaintPropertyTreeBuilder::UpdateForSelf`）——**顺序本身就是信息**：

```
UpdateForObjectLocation            paint offset 累加、写入 FragmentData
├─ UpdatePaintOffset
└─ UpdateForPaintOffsetTranslation 判定要不要建 POT（PaintOffsetTranslation，见 §3.3）、取值
UpdatePaintOffsetTranslation       有 transform 的元素把 offset 收进节点   ← 外层命中
UpdateStickyTranslation
UpdateTranslate/Rotate/Scale/Offset
UpdateTransform                    ← CSS transform（只有外层命中）
UpdateElementCaptureEffect
UpdateClipPathClip
UpdateEffect                       ← CSS opacity（只有外层命中）
UpdateCssClip
UpdateFilter
...
UpdateLocalBorderBoxContext        把 (transform, clip, effect) 三元组写进 FragmentData
```

对本文的例子，命中的只有 `UpdatePaintOffsetTranslation`、`UpdateTransform`、`UpdateEffect` 三项，且**全部集中在外层**；中层和内层的 `UpdateForSelf` 除了累加 paint offset 之外几乎什么都不做。这也正是"三个元素只建三个节点"的原因。

### 2.3 父子顺序：父先完整结束，子才动手

`WalkInternal` 的调用点在 `Walk(LayoutObject&...)`（`pre_paint_tree_walk.cc`），子树的递归在**其后**：

```cpp
  WalkInternal(object, context, pre_paint_info);      // 父对象完整处理
  ...
  if (!child_walk_blocked) {
    ...
    WalkChildren(object, physical_fragment, context, is_inside_fragment_child);
  }
```

**这意味着父的 `UpdateForSelf` + `UpdateForChildren` 全部跑完后，才轮到子**。这个顺序是属性树连通性的保证：父构建完节点，会把它写回遍历上下文（`paint_property_tree_builder.cc`）：

```cpp
context_.current.transform = properties_->Transform();
```

于是子 Update 时，parent 参数取到的就是父的 `Transform` 节点。**连接的规则由此确定：parent = 祖先链上第一个有对应类型节点的对象**。

本例里这条规则有一个很直观的体现：中层、内层都不建 transform 节点，但它们读到的 `context_.current.transform` 是**外层**写回的 `外层::Transform`——它们沿着祖先链"穿透"到第一个有节点的对象，并**继承**它。属性树的树形结构之所以能用"每个节点一个 parent 指针"表达，靠的就是这个先序、自顶向下的构建顺序。

（既然要"写回上下文"，而遍历又是深度优先的，那 A 的子树走完后，它的兄弟 B 会不会误认 A 的 transform 为父？——见 §2.4。）

`WalkChildren` 本身也有个优化：无变化时整体 early out（`pre_paint_tree_walk.cc` 的 `NeedsTreeBuilderContextUpdate` 判断）——这是滚动时 PrePaint 极快的原因之一。

### 2.4 为什么深度优先不会"串味"：上下文是每个对象一份拷贝

看完 §2.3 会冒出一个自然的疑问：既然 `UpdateTransform` 会把新节点写回 `context_.current.transform`，而遍历又是深度优先的，那么 A 的子树走完之后，A 的**兄弟** B 会不会错误地把 A（或 A 的后代）的 transform 当成自己的父节点？

不会。关键在于：**这个上下文不是"一个共享可变对象"，而是"每个对象一份值拷贝"**。

```cpp
void PrePaintTreeWalk::Walk(const LayoutObject& object,
                            const PrePaintTreeWalkContext& parent_context,
                            PrePaintInfo* pre_paint_info) {
  ...
  // 以 parent_context 为蓝本，构造属于"本对象"的局部 context
  PrePaintTreeWalkContext context(parent_context, needs_tree_builder_context_update);
  WalkInternal(object, context, pre_paint_info);        // 只改自己这一份
  ...
  WalkChildren(object, physical_fragment, context, ...); // 把自己的这一份传给孩子
}
```

`context` 是 `STACK_ALLOCATED()` 的栈上局部变量，构造函数是拷贝语义（`pre_paint_tree_walk.h`）：

```cpp
PrePaintTreeWalkContext(const PrePaintTreeWalkContext& parent_context,
                        bool needs_tree_builder_context)
    : PrePaintTreeWalkContextBase(parent_context) {
  if (needs_tree_builder_context) {
    tree_builder_context.emplace(*parent_context.tree_builder_context);  // 拷贝
  }
}
```

所以 `context_.current.transform = ...` 改的是**该对象自己那份拷贝**。设父节点 P 有孩子 A（A 还带子 A1）和 B：

```
Walk(P, context_parent)
├─ context_P = copy(context_parent)
├─ WalkInternal(P) → context_P.current.transform = P::Transform
└─ WalkChildren(P, context_P)
   ├─ Walk(A, context_P)
   │  ├─ context_A = copy(context_P)          ← 含 P::Transform
   │  ├─ WalkInternal(A) → context_A.current.transform = A::Transform  ← 只改 context_A
   │  └─ WalkChildren(A, context_A) → Walk(A1, context_A) → …
   └─ Walk(B, context_P)                      ← 拿到的仍是 context_P，未被 A 污染
      └─ context_B = copy(context_P)          ← 含 P::Transform ✓
```

`WalkChildren` 把**同一个 `context_P`** 传给 P 的每个孩子；A 在自己 `context_A` 上的改动随栈帧销毁而消失，传不到 B。

**这带来一个很优雅的推论：不需要任何"恢复/回退"步骤。** 如果 `context` 是共享可变的，就必须在递归返回时把 `current.transform` 显式还原，否则兄弟节点就会串味——而这里靠值语义自动做到了；父节点的原对象从头到尾没被碰过，"恢复"不可能忘。

`Walk` 里还有个 `CheckTreeBuilderContextState(object, parent_context)`（`#if DCHECK_IS_ON()`），专门在 debug 构建里断言"传进来的 `parent_context` 确实和该对象的属性树父节点一致"——万一哪天这个不变式被破坏，它会直接抓出来。

### 2.5 上下文：遍历状态的传播载体

`WalkInternal` 每步读写的 `context` 是 `PrePaintTreeWalkContext`（`pre_paint_tree_walk.h`），其中关键的是内嵌的 `PaintPropertyTreeBuilderContext`（`paint_property_tree_builder.h`），其 `fragment_context` 里的 `ContainingBlockContext current` 携带：

| 指针 | 含义 | 谁写 |
|------|------|------|
| `current.transform` | 当前 transform 空间 | 每个对象的 UpdateTransform / UpdatePaintOffsetTranslation 末尾 |
| `current.paint_offset` | 当前累积的 paint offset | UpdatePaintOffset |
| `current.clip` | 当前 clip 空间 | UpdateOverflowClip 等 |
| `current.scroll` | 当前 scroll 空间 | UpdateScrollAndScrollTranslation |

另有 `absolute_position / fixed_position` **两套平行上下文**（初始化于 `SetupContextForFrame`）——absolute/fixed 定位的元素取平行上下文，而不是 `current`（详见 §15.2）。本例三个元素都是 in-flow，只用 `current`。

---

## 三、数据组织：属性树怎么存

> 本节回答"树长什么样"：**树是逻辑树，节点实体分散存放**。

### 3.1 四棵树

`platform/graphics/paint/README.md`：

> Paint properties are represented by four paint property trees (transform, clip, effect and scroll) each of which contains corresponding type of paint property nodes. **Each paint property node has a pointer to the parent node. The parent node pointers link the paint property nodes in a tree.**

树的唯一形态就是每个节点上的 `parent_` 指针（`paint_property_node.h`：`Member<const PaintPropertyNode> parent_`）。四棵树 = 四类节点 + 各自的根（`TransformPaintPropertyNode::Root()` 等，根是 sentinel，`IsRoot()` = `!parent_`）。

### 3.2 节点实体：挂在 LayoutObject 的 ObjectPaintProperties 上

节点**挂在哪**？挂在使用它的 LayoutObject 的 `ObjectPaintProperties` 上（`core/paint/object_paint_properties.h` 类注释：由 PaintPropertyTreeBuilder 在 PrePaint 阶段构建，**每个 LayoutObject 拥有自己的节点**）。

存储容器（`object_paint_properties.h`）：

```cpp
using NodeList = SparseVector<NodeId, Member<PaintPropertyNode>, 2>;
NodeList nodes_;
```

一个稀疏数组，按 `NodeId` 枚举索引，枚举把节点按树分区：

```
Transforms:  kFirstTransform … kLastTransform, kTransformAlias
Scroll:      kScroll
Effects:     kFirstEffect … kLastEffect, kEffectAlias
Clips:       kFirstClip … kLastClip, kClipAlias
```

`ADD_NODE` 宏为每个槽生成三件套：`Foo()` 取节点 / `UpdateFoo(parent, state)` 新建或更新 / `ClearFoo()` 删除。**一个 LayoutObject 可以同时持有 transform 树的分支、effect 树的节点、clip 树的节点**——它们各自的 `parent_` 指向完全不同 LayoutObject 上的节点。

`FragmentData` 持有指向 `ObjectPaintProperties` 的指针（`fragment_data.h`），放在 `rare_data_` 里延迟分配：

```cpp
ObjectPaintProperties& EnsurePaintProperties() {
  if (!rare_data_->paint_properties) {
    rare_data_->paint_properties = MakeGarbageCollected<ObjectPaintProperties>();
  }
  return *rare_data_->paint_properties;
}
```

注意 `EnsurePaintProperties` 是**按需**创建的——本例的中层、内层因为不产生任何节点，这个 `ObjectPaintProperties` 对象根本不会被分配。

### 3.3 同一个 LayoutObject 内部的 transform 层级

同一个对象的多个 transform 节点不是平铺的，有固定层级（`object_paint_properties.h` 的注释）：

```
[ PaintOffsetTranslation ]        ← 有 transform/fixed 等时把 paint offset 收进节点
+-[ StickyTranslation ]           ← position: sticky 的偏移
+-[ AnchorPositionScrollTranslation ]
+-[ Translate ]                   ← CSS translate（独立属性）
+-[ Rotate ]
+-[ Scale ]
+-[ Offset ]
+-[ Transform ]                   ← CSS transform（外层的 translate(50px)）
+-[ ContentTranslation ]
+-[ Perspective ]
+-[ ReplacedContentTransform ]  或  [ ScrollTranslation ]
```

`CSSTransformPropertiesOutsideToInside()` 按这个顺序读回 `{Translate, Rotate, Scale, Offset, Transform}`。本例：**只有外层**命中 `kPaintOffsetTranslation` 和 `kTransform` 两个槽。

> **POT 是什么**：`PaintOffsetTranslation`（本文简称 **POT**）是这里最容易被忽略、却贯穿全文的一个节点，单独说清楚：
>
> - **是什么**：一个 `TransformPaintPropertyNode`，内容是一个纯平移 `translate(x, y)`。它**不是 CSS 属性**，而是引擎内部生成的节点。
> - **什么时候建**：`NeedsPaintOffsetTranslation()` 为真时——有 CSS transform、是滚动容器、`position: sticky/fixed`、isolation 等（§4 有详列）。`object_paint_properties.h` 里对这条规则的原话：
>
>   ```cpp
>   // [ PaintOffsetTranslation ]
>   // |   Normally paint offset is accumulated without creating a node until
>   // |   we see, for example, transform or position:fixed.
>   ```
> - **值是多少**：创建那一刻 `context_.current.paint_offset` 的整数部分（`ToRoundedVector2d`）；建完后 `current.paint_offset` 被重置为**亚像素残差**（小数部分，本例为零，见 §4）。所以它记录的是"进入这个元素时，累积的 paint offset 有多少"。
> - **为什么要建**：**把 paint offset 冻进节点，等于给该元素及其子树声明一个新的坐标系原点**。好处有二——语义上明确"从这里开始是新坐标系"；性能上，祖先的偏移再变化也不影响这棵子树的显示项（因为偏移已经固化在节点里），这正是 §8.4"父滚动、子不重录"的机制。
> - **排在最外层**：同一个对象内部，POT 是离根最近的那个 transform 节点，CSS 的 `Transform` 排在它里面。

### 3.4 根级骨架：页面加载时就存在的节点

`current.transform` 的**起点**是根：`PaintPropertyTreeBuilderFragmentContext` 构造时（`paint_property_tree_builder.cc`）：

```cpp
current.transform = absolute_position.transform = fixed_position.transform =
    &TransformPaintPropertyNode::Root();
current.clip = ... = &ClipPaintPropertyNode::Root();
current_effect(&EffectPaintPropertyNode::Root());
```

主 frame 上，`VisualViewportPaintPropertyTreeBuilder::Update` 在 walk 开始前先建一组**视觉视口节点**（`visual_viewport.cc`，多数条件创建）：

| 节点 | 触发条件 |
|------|----------|
| DeviceEmulationTransform | DevTools 设备模拟非恒等 |
| OverscrollElasticityTransform | macOS 橡皮筋 |
| PageScaleTransform | `scale_ != 1.f`（pinch 缩放） |
| ScrollTranslation | 无条件（未滚动时恒等） |

然后 LayoutView（根滚动容器）自己会建（`UpdatePaintOffsetTranslation` 里 `is_frame_paint_offset_translation = true`；`UpdateScrollAndScrollTranslation` 建 ScrollTranslation）——测试 `DocScrollingTraditional`（`paint_property_tree_builder_test.cc`）验证了整条链：

```cpp
EXPECT_TRUE(DocPreTranslation()->IsIdentity());
EXPECT_EQ(GetVisualViewport().GetScrollTranslationNode(),
          DocPreTranslation()->Parent());
EXPECT_EQ(gfx::Vector2dF(0, -100), DocScrollTranslation()->Get2dTranslation());
EXPECT_EQ(DocPreTranslation(), DocScrollTranslation()->Parent());
```

所以**完整的根级骨架**是：

```
Root()
└─ VisualViewport::ScrollTranslation      ← 视觉视口滚动（恒等，除非 pinch）
   └─ LayoutView::PaintOffsetTranslation  ← 恒等，is_frame_paint_offset_translation
      └─ LayoutView::ScrollTranslation    ← 根滚动容器滚动偏移，挂 ScrollNode
```

html/body 不会建任何 transform 节点——`NeedsPaintOffsetTranslation` 只对"有 transform / fixed / 滚动容器"等条件的对象建节点，普通块只是把偏移累进上下文。**paint offset 是"隐式累积"的，只有遇到需要建节点的对象才被"冻结"成节点**。本文的中层、内层就是"隐式累积"的典型：它们连冻结点都没有。

### 3.5 PropertyTreeState：跨树组合的三元组

节点是分散的，但每片内容永远生活在一个完整的 (transform, clip, effect) 上下文里——`PropertyTreeStateOrAlias`（`property_tree_state.h`）：

```cpp
class PropertyTreeStateOrAliasBase : public Data {
  // Data 里只有三个 Member 指针：
  Member<const TransformPaintPropertyNodeOrAlias> transform_;
  Member<const ClipPaintPropertyNodeOrAlias> clip_;
  Member<const EffectPaintPropertyNodeOrAlias> effect_;
```

- `PropertyTreeState::Root()` = 三个 Root 节点的三元组；
- `Unalias()` 逐个解 alias；
- `Changed(change, relative_to)` 沿三棵树的路径查变更。

最常用的实例：`FragmentData::LocalBorderBoxProperties()`（`fragment_data.h`）——`UpdateLocalBorderBoxContext` 把 (transform, clip, effect) 三元组写进 `rare_data_->local_border_box_properties`，Paint 阶段挂 chunk 直接取用（系列第四篇）。

对本例，三个元素的三元组是：

| 元素 | transform | clip | effect |
|------|-----------|------|--------|
| 外层 | 外层::Transform | LayoutView::OverflowClip | 外层::Effect |
| 中层 | 外层::Transform（继承） | LayoutView::OverflowClip | 外层::Effect（继承） |
| 内层 | 外层::Transform（继承） | LayoutView::OverflowClip | 外层::Effect（继承） |

**三者完全相同**——这正是第四篇里"三条显示项落进同一个 chunk"在上游的根源。

### 3.6 Alias：不贡献渲染的结构节点

四棵树里除了"真节点"，还有一类**别名节点（alias）**——它没有自己的值，取值时要用父节点的。`paint_property_node.h` 里对它的定义就是全部：

```cpp
// Returns true if this node is an alias for its parent. A parent alias is a
// node which on its own does not contribute to the rendering output, and only
// exists to enforce a particular structure of the paint property tree. Its
// value is ignored during display item list generation, instead the parent
// value is used. See Unalias().
//
// 【译】若该节点是父节点的 alias 则返回 true。parent alias 是一种自身不贡献
// 渲染输出的节点，它存在的唯一目的是强制 paint property tree 的某种结构。在
// 生成 display item list 时它的值会被忽略，改而使用父节点的值。参见 Unalias()。
bool IsParentAlias() const { return is_parent_alias_; }
```

关键词：**它不贡献渲染输出，只用来强制树的某种结构；取值时忽略它、用父节点的值。**

#### 3.6.1 类型三件套：别名在类型上就取不到值

每种属性有三个类型（以 transform 为例）：

| 类型 | 角色 |
|------|------|
| `TransformPaintPropertyNode` | **真节点**，持有 `Matrix()`、`Origin()` 等值 |
| `TransformPaintPropertyNodeAlias` | **别名节点**，只有一个 parent，没有任何值 |
| `TransformPaintPropertyNodeOrAlias` | 两者共同的基类，只有树操作（`Changed`、`AddChanged`…） |

关键在第三行：`TransformPaintPropertyNodeOrAlias` 里**根本没有 `Matrix()`**。也就是说——

> **拿到一个 `*OrAlias` 指针，你在类型上就调不出值来，编译期逼你先 `Unalias()`。**

这比"记得要解 alias"的约定可靠得多。`PropertyTreeStateOrAlias`（§3.5）持有的正是 `*OrAlias` 指针，消费时才解 alias。

#### 3.6.2 Unalias()：沿 parent 链走到第一个真节点

```cpp
// Returns the first node up the parent chain that is not an alias; return the
// root node if every node is an alias.
//
// 【译】沿 parent 链向上，返回第一个不是 alias 的节点；若整条链都是 alias，
// 则返回根节点。
const PaintPropertyNode& Unalias() const {
  const auto* node = this;
  while (node->Parent() && node->IsParentAlias()) {
    node = node->Parent();
  }
  return *node;
}

// 父节点解 alias 后的结果——很常用，因为父节点本身也可能是个别名
const PaintPropertyNode* UnaliasedParent() const {
  return Parent() ? &Parent()->Unalias() : nullptr;
}
```

#### 3.6.3 别名从哪来：isolation 节点

只有一处会创建它们——元素需要"隔离"时（`NeedsIsolationNodes`）：

```cpp
static bool NeedsIsolationNodes(const LayoutObject& object) {
  if (!object.HasLayer()) return false;
  // Paint containment establishes isolation.
  // Style & Layout containment also establish isolation.
  // 【译】paint containment 会建立 isolation；style containment 与 layout
  // containment 同时满足时同样会建立 isolation。
  if (object.ShouldApplyPaintContainment() ||
      (object.ShouldApplyStyleContainment() && object.ShouldApplyLayoutContainment()))
    return true;
  // Layout view establishes isolation with the exception of local roots
  // 【译】LayoutView 会建立 isolation，local root 除外。
  if (object.IsLayoutView() && IsInLocalSubframe(object)) return true;
  ...
}
```

即 `contain: paint`、style + layout containment、local-root 的 LayoutView。创建代码（`paint_property_tree_builder.cc`）：

```cpp
void FragmentPaintPropertyTreeBuilder::UpdateTransformIsolationNode() {
  if (NeedsPaintPropertyUpdate()) {
    if (NeedsIsolationNodes(object_)) {
      OnUpdateTransform(properties_->UpdateTransformIsolationNode(
          *context_.current.transform));          // ← 只传 parent，没有 state
    } else {
      OnClearTransform(properties_->ClearTransformIsolationNode());
    }
  }
  if (properties_->TransformIsolationNode())
    context_.current.transform = properties_->TransformIsolationNode();
}
```

注意 `UpdateTransformIsolationNode(*parent)` **只收一个 parent、没有 state**——这正是"别名没有值"的体现（对比真节点的 `UpdateTransform(parent, state, animation_state)`）。effect 树和 clip 树各有对应的 `EffectIsolationNode` / `ClipIsolationNode`，而且"全有或全无"（代码里有 DCHECK 保证三者同时存在或同时不存在）。`ObjectPaintProperties` 里它们是独立槽位（`kTransformAlias` / `kEffectAlias` / `kClipAlias`，由 `ADD_ALIAS_NODE` 宏生成）。

建出来的结构（一个 `contain: paint` 的元素 E）：

```
Transform 树:
  T_parent                       ← E 进入时的当前 transform
  └─ TransformIsolationNode      ← alias，值恒等于 T_parent
     └─ [E 子树自己建的 transform 节点]
```

`context_.current.transform` 被设成这个别名，于是 **E 的子树里新建的 transform 节点都会挂在它之下**。

#### 3.6.4 为什么要它：一个"可检测但不影响几何"的边界标记

既然值恒等于父节点、几何上完全透明，建它做什么？答案是**让"隔离边界"在树上可被检测**。消费点在 `UpdateForChildren`：

```cpp
bool is_isolated = true;
is_isolated &= builder.HasIsolationNodes();
builder.UpdateForChildren();
is_isolated &= builder.HasIsolationNodes();   // 前后都有 isolation 节点才算隔离
...
if (is_isolated) {
  context_.force_subtree_update_reasons &=
      ~PaintPropertyTreeBuilderContext::kSubtreeUpdateIsolationBlocked;
}
```

`kSubtreeUpdateIsolationBlocked` 控制属性树**子树更新是否穿透边界**传播——要判断"这里是不是边界"，就需要一个树上的标记，而这个标记**不能改变几何**（否则 `contain: paint` 会莫名其妙地移动内容）。alias 正好满足：它在结构上存在、在值上不存在。同一套机制也服务 effect 树（`isolation: isolate`、blend mode 的隔离）。

#### 3.6.5 小结

| 概念 | 一句话 |
|------|--------|
| **alias** | 树上"没有值"的节点，取值时用父节点的值 |
| **`IsParentAlias()`** | 判断是不是这种节点 |
| **`Unalias()`** | 跳过连续 alias，取到第一个真节点 |
| **`UnaliasedParent()`** | 父节点解 alias 后的结果 |
| **创建点** | isolation（`contain: paint` 等）→ `TransformIsolationNode` 等 |
| **存在理由** | 给"隔离边界"一个**不改变几何**的结构标记 |
| **为什么必须 unalias** | 存的指针是 `*OrAlias`，基类没有取值接口，类型系统强制先解 alias |

> 本例三个元素都没有 containment，属性树里**没有 alias**——这节是为完整性，也因为 §3.5 里 `*OrAlias` 这个类型会在后面反复出现。

### 3.7 本例的 ObjectPaintProperties

PrePaint 结束时，只有**外层**有一个稀疏数组，里面活跃三个槽位：

```
外层::ObjectPaintProperties:
├─ [kPaintOffsetTranslation] TransformPaintPropertyNode  translate(8,8)
│      parent → LayoutView::ScrollTranslation   ← 跳过 html/body，直接连根容器
├─ [kTransform]             TransformPaintPropertyNode  translate(50,0), origin(50,50)
│      parent → 自己的 PaintOffsetTranslation    ← 同一对象内部也靠 parent 相连
└─ [kEffect]                EffectPaintPropertyNode    opacity 0.5
       parent → EffectPaintPropertyNode::Root()   ← effect 树，与 transform 链完全独立
       local_transform_space → 自己的 Transform

中层::ObjectPaintProperties: 不存在（kPaintOffsetTranslation / kTransform / kEffect 都不满足）
内层::ObjectPaintProperties: 不存在
```

注意两点：

1. **三棵树独立连接**。外层的 transform 链是 `LayoutView::ScrollTranslation → POT → Transform`；effect 链却一路到底挂 `Root`——因为 html/body/外层之前没有任何元素有 opacity/filter（`NeedsEffect` 见 §6.1）。effect 节点上的 `local_transform_space` 指回 `外层::Transform`，说明这个效果**在哪个坐标系里生效**——这是和"挂在树上哪个位置"完全不同的一回事（§6.3）。
2. **中层和内层没有任何节点**。它们的几何位置全靠"继承外层的 transform 空间 + 自己的 paint offset"确定：中层是 (5,5)（外层 padding 所致），内层再叠加中层 padding 的 (10,10) 后是 (15,15)。下一节解释这些偏移从哪来、为什么（无论是零还是非零）都不需要节点。

---

## 四、PaintOffset：位置如何进入属性树

paint offset 是"盒子的局部坐标系原点 相对于属性树 transform 节点 的偏移"——它把 layout 的几何位置和属性树串起来。

**计算**（`pre_paint_tree_walk.cc`，来自 fragment tree 父子相对偏移）→ **累加**（`UpdatePaintOffset`，`paint_property_tree_builder.cc`）：

```cpp
    if (pre_paint_info_) {
      context_.current.paint_offset += pre_paint_info_->paint_offset;
    } else {
      context_.current.paint_offset += box->PhysicalLocation();
    }
```

**写入 FragmentData**（`UpdateForObjectLocation`）：

```cpp
  context_.old_paint_offset = fragment_data_.PaintOffset();   // 旧值供失效判定
  UpdatePaintOffset();
  UpdateForPaintOffsetTranslation(paint_offset_translation);
  ...
  PhysicalOffset paint_offset_delta =
      fragment_data_.PaintOffset() - context_.current.paint_offset;
  if (!paint_offset_delta.IsZero() && ...) {
    full_context_.force_subtree_update_reasons |=
        PaintPropertyTreeBuilderContext::kSubtreeUpdateIsolationBlocked;
    object_.GetMutableForPainting().SetShouldCheckForPaintInvalidation();
    fragment_data_.SetPaintOffset(context_.current.paint_offset);
```

### 增量 vs 累积：加进去的是父相对量，留下的是节点相对量

`UpdatePaintOffset` 只做一件事——把对象自己的偏移加到上下文里。但要分清**加进去的那个值**和**累加出来的结果**：

- **加进去的增量**：对象**相对父 fragment**（或包含块）的偏移。fragment 路径的 `pre_paint_info_->paint_offset` 在 `pre_paint_tree_walk.cc` 里被赋成 `link.offset`——即"该 fragment 相对父 fragment 挪了多少"；legacy 路径的 `box->PhysicalLocation()` 同理。
- **`context_.current.paint_offset`**：**父传下来的值 + 本对象的增量**，含义是**相对"当前 transform 节点"的总偏移**——横跨从那个节点到当前对象的**所有**祖先。

两者一般**并不相等**。本例里最清楚的一处是**外层**：

- 外层相对它的父 body 偏移是 **(0,0)**（它是 body 的第一个孩子，就在内容原点）；
- 但它进来时的 `current.paint_offset` 是 **(8,8)**（html、body 的偏移一路累积下来的）。

(8,8) 是"相对根级那几个 transform 节点"的偏移，而不是"相对 body"的。**累加 + 遇到需要建节点的元素就冻结/重置**这一对动作，才让坐标既能穿透没有节点的普通块、又能在该断开的地方断开（下一小节）。

> 一个例外：`position: absolute / fixed` 的元素，DOM 父并不携带它的坐标。`UpdatePaintOffset` 会先切到 `absolute_position` / `fixed_position` 平行上下文（见 §15.2），而那个上下文是在**包含块**处被记下的——所以这类元素"加进去的增量"是相对包含块，而非 DOM 父。

### 冻结与重置：本例的 paint offset 演变

冻结分两步，落在两个函数里。

**第一步：算值、拆出残差**（`UpdateForPaintOffsetTranslation`）——判定通过后，把当前累计偏移的**整数部分**取出来当 POT 的值，**小数部分**留下继续往下传：

```cpp
  // We should use the same subpixel paint offset values for snapping regardless
  // of paint offset translation. If we create a paint offset translation we
  // round the paint offset but keep around the residual fractional component
  // (i.e. subpixel accumulation) for the transformed content to paint with.
  //
  // 【译】无论是否创建 paint offset translation，snapping 都应使用相同的亚像素
  // paint offset 值。当我们创建 paint offset translation 时，会把 paint offset
  // 取整，但保留其小数残差（即 subpixel accumulation），供变换后的内容绘制时使用。
  paint_offset_translation = ToRoundedVector2d(context_.current.paint_offset);

  PhysicalOffset subpixel_accumulation =
      context_.current.paint_offset - PhysicalOffset(*paint_offset_translation);
  ...
  ResetPaintOffset(subpixel_accumulation);   // 注意：重置为"残差"，不是零
```

（`NeedsIsolationNodes()` 为真的元素会直接 `ResetPaintOffset()` 丢掉残差——亚像素不跨隔离边界传播。）

**第二步：真正把节点建出来**（`UpdatePaintOffsetTranslation`）——用那个整数值造一个纯平移矩阵，更新到 `kPaintOffsetTranslation` 槽：

```cpp
  if (paint_offset_translation) {
    TransformPaintPropertyNode::State state{
        {gfx::Transform::MakeTranslation(*paint_offset_translation)}};   // 纯平移
    ...
    OnUpdateTransform(
        properties_->UpdatePaintOffsetTranslation(*parent, std::move(state)));  // ← 节点在这里诞生
    context_.current.transform = properties_->PaintOffsetTranslation();       // 写回上下文
  } else {
    OnClearTransform(properties_->ClearPaintOffsetTranslation());
  }
```

`ResetPaintOffset` 本身是个小 helper：

```cpp
  void ResetPaintOffset(PhysicalOffset new_offset = PhysicalOffset()) {
    context_.current.paint_offset_for_oof_in_fragmentainer -=
        context_.current.paint_offset - new_offset;
    context_.current.paint_offset = new_offset;
  }
```

**为什么要留残差**：paint offset 是 `LayoutUnit`（可能带小数）的，而节点矩阵只取整数部分——这样"是否建节点"不影响像素对齐（snapping）用的值，渲染位置不会因此抖动。小数部分继续留在上下文里传给子树，子树照旧按亚像素精度定位。本例三处偏移 (8,8)、(5,5)、(10,10) 恰好都是整数、残差为零，所以下表里"重置"后就是 (0,0)。

`NeedsPaintOffsetTranslation`（同文件）的判定条件里有 `box_model.HasTransform()`。本例只有外层命中，于是五个对象的演变是：

| 对象 | 进入时 paint_offset | 动作 | 出去时 paint_offset |
|------|--------------------|------|--------------------|
| html | (0,0)（根骨架内） | **无节点**，只累加 | (0,0) |
| body | (0,0) | **无节点**，累加 body margin | (8,8) |
| **外层** | (8,8) | 建 POT，`ToRoundedVector2d(8,8)` **冻结**；重置 | (0,0) |
| 中层 | (0,0) + 自身 fragment 偏移 (5,5) = (5,5) | **无节点** | (5,5) |
| 内层 | (5,5) + 自身 fragment 偏移 (10,10) = **(15,15)** | **无节点** | (15,15) |

三个结论：

1. **冻结是"有 transform 才发生"的**。外层因为 `HasTransform()` 而建 POT，把此刻累计的 (8,8) 收进节点，然后重置到 0——从此它的子树（中层、内层）都在这个节点之下，坐标归零重算。
2. **不冻结的对象，偏移就一直在上下文里滚**。html、body、中层、内层都是这样——偏移一直累加，直到遇到"下一个要建节点的对象"才被冻结。
3. **"建不建节点"看的是属性，不是偏移的值**。外层建 POT 是因为它 `HasTransform()`，跟"偏移恰好是 (8,8)"无关；中层没有 transform，所以不建 POT，尽管它给内层制造了偏移；内层被两层 padding 一路推到 (15,15)，同样**不建任何节点**——这个 (15,15) 只是安静地记在 `内层::FragmentData::PaintOffset()` 里。换句话说：**节点存在的意义是"声明一个新的坐标系"，而普通块的偏移只是同一坐标系内部的一次平移**。
4. **冻结的用处：不只是"归零"，更是"隔离"**。把偏移固化进 POT，等于给这棵子树划了一道边界——此后**祖先的偏移怎么变，都不会让子树里已经录好的显示项失效**，因为子树引用的是 POT 这个节点、而 POT 的值没变。滚动长页面时 `LayoutView::ScrollTranslation` 一直在变、页面内容却不必重绘，靠的就是这一点（§8.4 有对应的场景）。这也是 POT 存在的真正理由：**把"会频繁变化的偏移"挡在子树之外**。

   `NeedsPaintOffsetTranslation` 末尾那段注释，正是这个用意的原文：

   ```cpp
     // Don't let paint offset cross composited layer boundaries when possible,
     // to avoid unnecessary full layer paint/raster invalidation when paint
     // offset in ancestor transform node changes which should not affect the
     // descendants of the composited layer.
     //
     // 【译】尽可能不要让 paint offset 跨越 composited layer 的边界——否则当祖先
     // transform 节点里的 paint offset 变化时，会对合成层的后代产生本不该有的
     // 整层 paint/raster 失效。
   ```

   注意它说的是"composited layer boundaries"这个特例——对合成层，隔离尤其关键，所以命中 direct compositing reason 的元素（即使没有 transform）也会建 POT（这正是该函数里 `!direct_compositing_reasons.empty()` 那一支的由来）。

> 对比系列第四篇：正是因为中层/内层既没有自己的属性节点、`LocalBorderBoxProperties()` 又和外层完全一致，它们在 Paint 阶段才会被画进外层的同一个 chunk。

---

## 五、transform 节点构建：本例只有外层

### 5.1 触发条件

`NeedsTransform`（`paint_property_tree_builder.cc`）：

```cpp
object.StyleRef().HasTransformOperations() → true
```

五个对象里**只有外层命中**（只有它有 `transform` 属性）。中层、内层没有 transform，不进这条路径。

§2.3 描述的"父写回、子继承"机制在这里同样成立，只不过表现为"外层内部 POT → Transform 的链"加上"中、内层继承外层的 Transform"（§5.4）。

### 5.2 矩阵计算

`UpdateTransform` → `UpdateIndividualTransform`。核心在矩阵计算 lambda：

```cpp
        style.ApplyTransform(
            matrix, &box, reference_box,
            ComputedStyle::kIncludeTransformOperations,
            ComputedStyle::kExcludeTransformOrigin,   // 原点单独存，不进 matrix
            ComputedStyle::kExcludeMotionPath,
            ComputedStyle::kExcludeIndependentTransformProperties);
```

`ComputedStyle::ApplyTransform`（`computed_style.cc`）逐操作累乘：

```cpp
  if (apply_operations == kIncludeTransformOperations) {
    for (const auto& operation : Transform().Operations()) {
      operation->Apply(result, box_size);
    }
  }
```

`translate()` 的落地（`translate_transform_operation.h`，inline 无 .cc）：

```cpp
  void Apply(gfx::Transform& transform,
             const gfx::SizeF& border_box_size) const override {
    transform.Translate3d(X(border_box_size), Y(border_box_size), Z());
  }
```

外层的 `translate(50px)` → `Translate3d(50, 0, 0)`。

### 5.3 TransformOrigin 单独存

`TransformAndOriginState`：`{matrix, GetTransformOrigin(box, reference_box)}`；`GetTransformOrigin` 默认 50% 50%：

| 元素 | 尺寸 | origin |
|------|------|--------|
| 外层 | 100×100 | (50,50,0) |
| 中层 | 50×50（无 transform，不建节点） | — |
| 内层 | 25×25（无 transform，不建节点） | — |

**origin 不进矩阵**，单独存 state，最终生效时 `MatrixWithOriginApplied()`（`transform_paint_property_node.h`）：

```cpp
  gfx::Transform MatrixWithOriginApplied() const {
    gfx::Transform result = Matrix();
    result.ApplyTransformOrigin(Origin().x(), Origin().y(), Origin().z());
    return result;
  }
```

对纯平移，origin 不影响结果：`translate(50,0)` 的 origin 抵消后仍是 `translate(50,0)`——但这是通用机制（旋转/缩放必须）。

### 5.4 节点落位：同一个对象内的链 + 上下文写回

写入节点：

```cpp
      auto effective_change_type = (properties_->*updater)(
          *context_.current.transform, std::move(state), animation_state);
      DirectlyUpdateCcTransform(*(properties_->*getter)(), object_,
                                effective_change_type);
```

`UpdateTransform` 末尾把新节点写回上下文——**子元素（这里是中层、内层）的 parent 参数就来自这里**：

```cpp
context_.current.transform = properties_->Transform();
```

`UpdatePaintOffsetTranslation` 里同样写回。外层的内部链因此是：

```
外层:  context.current.transform = Root→…→LayoutView::ScrollTranslation
       ├─ UpdatePaintOffsetTranslation → POT(8,8)，current.transform = POT
       └─ UpdateTransform → Transform(50,0)，current.transform = Transform
中层:  context.current.transform = 外层::Transform   ← 继承（无自己的节点）
内层:  context.current.transform = 外层::Transform   ← 继承（无自己的节点）
```

---

## 六、effect 节点构建：opacity 0.5

### 6.1 触发条件

`NeedsEffect` → `NeedsEffectIgnoringClipPathAnd2DScale`（`paint_property_tree_builder.cc`）：

```cpp
  if (style.Opacity() != 1.0f)
    return true;
```

**五个对象里只有外层命中**（只有它 `opacity: 0.5`）。但 `NeedsEffectIgnoringClipPathAnd2DScale` 里有个前置门槛——先算

```cpp
const bool is_css_isolated_group = object.HasLayer() && object.IsStackingContext();
if (!is_css_isolated_group && !object.IsSVG())
  return false;
```

也就是说，`opacity != 1` 这一项要生效，元素得先是"有 layer 的 stacking context"。外层因为 transform + opacity 同时成立，正好满足；中层、内层既没有 layer 也不是 stacking context，在门槛处就被挡掉，effect 链上不产生任何节点。

由于 html/body/外层之前没有任何元素建过 effect 节点，**外层::Effect 是全页 effect 树上的第一个节点**，parent 直接是 `EffectPaintPropertyNode::Root()`。

### 6.2 状态组装与更新

`UpdateEffect`，核心状态组装与更新：

```cpp
      EffectPaintPropertyNode::State state;
      state.is_in_canvas_subtree = context_.is_in_canvas_subtree;
      state.local_transform_space = context_.current.transform;   // 外层::Transform！
      if (EffectCanUseCurrentClipAsOutputClip())
        state.output_clip = context_.current.clip;
      state.opacity = style.Opacity();          // 0.5
      ...
      auto effective_change_type = properties_->UpdateEffect(
          *parent_effect, std::move(state), animation_state);
      DirectlyUpdateCcOpacity(object_, *properties_, effective_change_type);
```

### 6.3 区分两个概念：parent 与 local_transform_space

本例最容易混淆的一点：

| 字段 | 值 | 含义 |
|------|-----|------|
| 外层::Effect 的 **parent**（树连接） | `EffectPaintPropertyNode::Root()` | effect 树上挂在哪——沿 stacking context 链（`context_.current_effect`）传播，前面没人建过节点，所以挂 Root |
| `state.local_transform_space`（几何参考） | `外层::Transform` | 效果在哪个坐标系里生效——取 `context_.current.transform` |

**"挂在哪"和"在哪个坐标系里"是两回事**。外层::Effect 的树父节点是 Root，但它的几何空间是外层的 transform 空间

这里有个容易写错的细节值得强调：`UpdateForSelf` 中 `UpdateTransform()` **先于** `UpdateEffect()` 执行，而 `UpdateTransform` 末尾已把 `context_.current.transform` 更新为**元素自己的** `Transform` 节点，所以 `local_transform_space` 是 `外层::Transform`，而不是它的父级 transform 空间（`paint_property_tree_builder_test.cc` 里对 effect 的 `LocalTransformSpace()` 断言也印证了这一点——没有 CSS transform 时它等于该元素的 `PaintOffsetTranslation`）。

`EffectPaintPropertyNode::Update` 与 `State::ComputeChange`（`effect_paint_property_node.cc`）：opacity 变化时 `IsOpacityChangeSimple`——0.5→0.5 相等则 `kUnchanged`；0.5→0.8 且都非 1.0 则 `kChangedOnlySimpleValues`（走 `DirectlyUpdateCcOpacity` 直推合成器，不重 paint）。

---

## 七、clip 节点：本例没有，根有

**三个元素自身都不产生任何 clip 节点。** 证据：

- `NeedsOverflowClip` 依赖 `ShouldClipOverflowAlongEitherAxis()`（`layout_object.h` = `GetOverflowClipAxes() != kNoOverflowClip`）；
- `LayoutBox::ComputeOverflowClipAxes`（`layout_box.cc`）对无 overflow 的非滚动盒返回 `kNoOverflowClip`——三个 div 都不滚动、overflow 默认 visible。

但**根 LayoutView 有**（viewport clip）：

- `IsScrollContainer()` → `kOverflowClipBothAxis`（LayoutView 是根滚动容器）；
- `NeedsOverflowClip` 里：`if (IsA<LayoutView>(object) && !object.GetFrame()->ClipsContent()) return false;`——主 frame `ClipsContent()` 为 true，所以 LayoutView 会建 clip；
- clip rect 来自 `box_fragment.OverflowClipRect(...)`，即视口大小。

`UpdateOverflowClip` 在 `UpdateForChildren` 里运行——**clip 属于"子代属性"**，因为它由内容溢出决定。本例的 clip 树是 `[LayoutView 的 OverflowClip（视口）] → [三层都继承，无自身节点]`：内容永远被视口裁剪，但自身不裁剪任何东西。**如果给某一层加上 `overflow: hidden`，那一层就会在这里多出一个 clip 节点**——这会让它的 `LocalBorderBoxProperties()` 与其它层不同，进而在 Paint 阶段把 chunk 断开（系列第四篇 §7.3 的反例）。

---

## 八、节点更新：新建、复用与变更分级

### 8.1 Update 模板：首次加载 vs 后续帧

`ObjectPaintProperties::Update` 模板（`object_paint_properties.h`）：

```cpp
    if (!nodes_.HasField(node_id)) {
      nodes_.SetField(node_id, NodeType::Create(parent, std::move(state)));
      return PaintPropertyChangeType::kNodeAddedOrRemoved;  // 首次加载走这里
    }
    auto* node = GetNode<NodeType>(node_id);
    const PaintPropertyChangeType changed =
        node->Update(parent, std::move(state), animation_state);
```

**首次加载**（本文例子的场景）：外层的三个槽位都是空的 → 全走 `kNodeAddedOrRemoved`。**后续帧**：槽位存在 → 走 `Node::Update` 比较新旧 state。

`TransformPaintPropertyNode::Update`（`transform_paint_property_node.h`，inline）：

```cpp
    auto parent_changed = SetParent(parent);
    auto state_changed = state_.ComputeChange(state, animation_state);
    if (state_changed != PaintPropertyChangeType::kUnchanged) {
      state_ = std::move(state);
      AddChanged(state_changed);
    }
    return std::max(parent_changed, state_changed);
```

### 8.2 变更分级：PaintPropertyChangeType

`PaintPropertyChangeType` 枚举（`paint_property_node.h`），按重要性排序：

```cpp
kUnchanged
kChangedOnlyCompositedValues    // 合成器动画/直推已处理的值
kChangedOnlySimpleValues        // 值变但不级联（如 opacity 在 [0,1) 内变化）
kChangedOnlyValues              // 值变，性质未知
kNodeAddedOrRemoved             // 树拓扑变了
```

`State::ComputeChange`（`transform_paint_property_node.cc`）先比较 flattens/backface/rendering_context_id 等，再进 `ComputeTransformChange`：矩阵相等 → `kUnchanged`；2d 轴对齐保持 → `kChangedOnlySimpleValues`。

### 8.3 简单值直推：不重建树的路径

`kChangedOnlySimpleValues` 触发 `DirectlyUpdateCcTransform` / `DirectlyUpdateCcOpacity`（`paint_property_tree_builder.cc`），把新值直接推给合成器对应的 cc 节点——**不重建属性树、不触发 paint**。每个 blink 节点缓存着 cc 节点 id（`paint_property_node.h` 的 `cc_node_id_` + `cc_sequence_number_`），直推就是写这个 id 对应的 cc 节点。

### 8.4 本例的变更场景表

| 场景 | 结果 |
|------|------|
| 首次加载（本文） | 外层的 3 个节点全部 `kNodeAddedOrRemoved` → `IssueInvalidationsAfterUpdate` 标记 `SetPaintArtifactCompositorNeedsUpdate()` → Paint 后全量分层 |
| 外层动画 transform | `外层::Transform` `kChangedOnlySimpleValues` → `DirectlyUpdateCcTransform`，**三条显示项完全不动** |
| 外层动画 opacity | `外层::Effect` 简单值变化 → `DirectlyUpdateCcOpacity`，同样不重 paint |
| 父滚动（LayoutView::ScrollTranslation 变） | 外层的 paint offset 已冻结在 `外层::PaintOffsetTranslation` 里 → 内两层显示项不重录 |
| 中层加 `overflow: hidden` | 中层多出 clip 节点 → `kNodeAddedOrRemoved`，且它的属性状态从此与外层不同 → Paint 阶段 chunk 断开 |

`AddChanged` 还有副作用：清空 GeometryMapper 缓存（`transform_paint_property_node.h` 的 `GeometryMapperTransformCache::ClearCache()`），保证映射不会用到旧矩阵。

---

## 九、Paint invalidation：决定下一帧画不画

### 9.1 调用点与链

`pre_paint_tree_walk.cc`：

```cpp
  if (paint_invalidator_.InvalidatePaint(
          object, pre_paint_info,
          base::OptionalToPtr(context.tree_builder_context),
          paint_invalidator_context)) {
```

**调用链**：`PaintInvalidator::InvalidatePaint`（`paint_invalidator.cc`）→ `object.InvalidatePaint(context)` → `LayoutObject::InvalidatePaint`（`layout_object.cc`）→ `ObjectPaintInvalidatorWithContext(*this, context).InvalidatePaint()`（`object_paint_invalidator.cc`）。

### 9.2 失效原因

`ObjectPaintInvalidatorWithContext::ComputePaintInvalidationReason`（`object_paint_invalidator.cc`）：paint offset 变了 → `kLayout`；否则 box → `kIncremental`。随后 `InvalidateDisplayItemClients(reason)` → `client.Invalidate(reason)`（`display_item_client.h`，按"最大失效原因"单调更新）。

**首次加载**：三个元素的 `DisplayItemClient` 构造时初始 reason 即 `kJustCreated`（`display_item_client.h`）——新版本没有 `kInitial` 这个枚举值。完整枚举见 `platform/graphics/paint/paint_invalidation_reason.h`：`kNone, kIncremental, kHitTest, kStyle, kOutline, kImage, kBackground, kSelection, kCaret, kLayout, kAppeared, kDisappeared, kScrollControl, kSubtree, kSVGResource, kDocumentMarker, kJustCreated, kReordered, kChunkAppeared, ...`。

Layout 阶段会对新对象 `SetShouldCheckForPaintInvalidation()`，让 PrePaint 里的检查不提前返回。

### 9.3 失效的下游：重录 or 缓存复用

`DisplayItemClient::IsValid()` = reason == `kNone`。失效的 client 在 Paint 阶段（系列第四篇）走完整录制；未失效的走 `UseCachedItemIfPossible` 按 id 搬旧项。注意**失效是按元素（client）独立的**：只改中层颜色时，只有中层的显示项重录，外层和内层仍走缓存。

---

## 十、GeometryMapper：属性树的消费者

### 10.1 PrePaint 本身不直接调用

一个容易踩坑的结论：**`pre_paint_tree_walk.cc` 和 `paint_invalidator.cc` 里没有任何 GeometryMapper 调用**（只有 `paint_property_tree_builder.cc` 一处注释提及）。PrePaint 只负责**构建属性树**；把局部坐标映射到祖先/屏幕空间的计算，全部发生在后续阶段，消费的就是刚建好的属性树。

### 10.2 映射原理

`platform/graphics/paint/geometry_mapper.cc`：

```cpp
bool GeometryMapper::LocalToLocalRootViewportRect(
    const PropertyTreeState& local_state,
    FloatClipRect& mapping_rect, ...) {
  return LocalToAncestorVisualRect(local_state, PropertyTreeState::Root(),
                                   mapping_rect, clip_behavior, flags);
}
```

`SourceToDestinationProjectionInternal`——source 是 destination 直接子节点时直接取节点矩阵：

```cpp
  if (source.Parent() && &destination == &source.Parent()->Unalias()) {
    ...
    if (source.IsIdentityOr2dTranslation() && source.Origin().IsOrigin()) {
      extra_result.has_animation = source.HasActiveTransformAnimation();
      return source.Matrix();     // 就是 MakeTranslation(50,0)（含 origin 时抵消）
    }
  }
```

映射时还做 clip 求交 `LocalToAncestorClipRectInternal`。

### 10.3 本例的坐标验证

外层的 `Transform` 节点矩阵 = `Translate3d(50,0,0)`，`MatrixWithOriginApplied()` 抵消 origin 后 = `translate(50,0)`。沿整条链累乘（设 body margin 8px）：

```
屏幕位置 = (8,8) [外层::PaintOffsetTranslation] · (50,0) [外层::Transform]
         = (58, 8)     ← 外层的左上角屏幕坐标

中层叠加自己相对外层的 (5,5)：   (8,8) + (50,0) + (5,5)  = (63, 13)
内层再叠加相对中层的 (10,10)：   (8,8) + (50,0) + (15,15) = (73, 23)
```

`translate(50px)` 把整个三层结构整体向右平移 50px——三层共用同一个 `外层::Transform`，所以是一起平移的；中层、内层各自额外的 (5,5) / (10,10) 则是它们在同一个坐标系里的位置。这也再次说明：**中层、内层没有自己的节点，却照样能被正确定位——节点负责"坐标系"，paint offset 负责"坐标系里的位置"**。

**主要消费方**：

| 消费方 | 用途 |
|--------|------|
| `layout_object.cc` `MapToVisualRectInAncestorSpaceInternalFastPath` | visual rect / hit test / 相交检测 |
| `cull_rect.cc` `CullRect::ApplyPaintPropertiesWithoutExpansion` | cull rect 沿属性树映射（下节） |
| `paint_layer.cc` | layer 局部空间映射 |

### 10.4 TransformCache：懒构建的映射缓存

每个 `TransformPaintPropertyNode` 带一个懒构建的 `GeometryMapperTransformCache`（`transform_paint_property_node.h`）：

```cpp
  const GeometryMapperTransformCache& GetTransformCache() const {
    if (!transform_cache_) {
      transform_cache_ = MakeGarbageCollected<GeometryMapperTransformCache>();
    }
    transform_cache_->UpdateIfNeeded(*this);   // 只有需要时才算屏幕矩阵
    return *transform_cache_;
  }
```

缓存 `screen_transform`、`root_of_2d_translation`、`nearest_scroll_translation` 等（`geometry_mapper_transform_cache.h`）。这就是 §8.4 里 `AddChanged` 必须清空它的原因——节点矩阵变了，缓存的屏幕矩阵就过期了。

---

## 十一、CullRect：视口裁剪（在 Paint 阶段运行）

文件是 `core/paint/cull_rect_updater.cc` + `platform/graphics/paint/cull_rect.cc`（`core/paint/cull_rect.cc` 不存在）。**它在 Paint 阶段运行**（`local_frame_view.cc` 的 `PaintTree` 内），PrePaint 只负责标记 `SetPaintArtifactCompositorNeedsUpdate`。

`cull_rect_updater.cc`：

```cpp
void CullRectUpdater::Update() {
  DCHECK(starting_layer_.IsRootLayer());
  TRACE_EVENT0("blink,benchmark", "CullRectUpdate");
  UpdateInternal(CullRect::Infinite());   // 根层 cull rect 从"无穷大"开始
}
```

首屏的完整过程：根 Layer 的 cull rect 是 `CullRect::Infinite()`；内容的 cull rect 由 `ComputeFragmentContentsCullRect` → `CullRect::ApplyPaintProperties`（`cull_rect.cc`）沿属性树映射：`ApplyPaintPropertiesWithoutExpansion` **先与 clip（视口/LayoutView OverflowClip）求交、再用 `SourceToDestinationRect` 变换**，`expansion_ratio` 做滑动窗口外扩（`ShouldProactivelyUpdate`）。

所以"首次全屏"时：**根层是无穷大、内容层被视口 clip 求交成有限矩形**。

---

## 十二、完整执行轨迹：三层例子的逐对象 Walkthrough

把上面所有机制串成一次真实的 PrePaint 执行。**列：当前对象 → UpdateForSelf 的动作 → context.current.transform 演变 → paint_offset 演变 → 新建节点**。

### 第 0 步：WalkTree 前的准备

`WalkTree` → `Walk(LocalFrameView)`：
- `PaintPropertyTreeBuilderFragmentContext` 构造：transform/clip/scroll → Root()，effect → Root()；
- `VisualViewportPaintPropertyTreeBuilder::Update`：本例页面无缩放/模拟 → 只建 `VisualViewport::ScrollTranslation`（恒等）；
- `SetupContextForFrame`：`paint_offset += frame_view.Location()`，初始化 absolute/fixed 平行上下文。

### 第 1 步：LayoutView（根滚动容器）

`Walk(LayoutView)` → `WalkInternal(LayoutView)`：

| 动作 | 结果 |
|------|------|
| UpdatePaintOffset | paint_offset = (0,0)（frame 内） |
| UpdatePaintOffsetTranslation | `LayoutView::PaintOffsetTranslation`（恒等，`is_frame_paint_offset_translation=true`），current.transform = 它 |
| UpdateScrollAndScrollTranslation | `LayoutView::ScrollTranslation`（`translate(0,-scrollY)`，挂 ScrollNode），current.transform = 它 |
| UpdateForChildren → UpdateOverflowClip | `LayoutView::OverflowClip`（视口大小），current.clip = 它 |

### 第 2 步：html / body（无节点，只累积）

```
WalkInternal(html)：NeedsPaintOffsetTranslation 不满足（无 transform）→ 无节点
                     paint_offset += html 的 fragment 偏移 (0,0) → (0,0)
WalkInternal(body)：同样无节点
                     paint_offset += body 的 margin (8,8) → (8,8)
```

**隐式累积**：html/body 不建任何节点，偏移只在 `context.current.paint_offset` 里滚。

### 第 3 步：外层（唯一建节点的元素）

| 动作 | context.current.transform | paint_offset | 新建节点 |
|------|--------------------------|--------------|----------|
| UpdatePaintOffset | `LayoutView::ScrollTranslation` | (8,8) | — |
| UpdateForPaintOffsetTranslation | | (8,8) → **冻结** → 重置 (0,0) | `外层::PaintOffsetTranslation` translate(8,8) |
| UpdateTransform → ApplyTransform（`computed_style.cc`）→ `Translate3d(50,0,0)`（`translate_transform_operation.h`） | = 外层::POT → **= 外层::Transform** | (0,0) | `外层::Transform` translate(50,0), origin(50,50) |
| UpdateEffect `state.opacity = 0.5` | `local_transform_space = 外层::Transform` | | `外层::Effect` opacity 0.5, **parent = Effect::Root()** |
| UpdateLocalBorderBoxContext | | | 外层的 FragmentData 三元组 = (Transform, 继承 clip, Effect) |
| InvalidatePaint | | | reason = kJustCreated |
| UpdateForChildren → UpdateOverflowClip | | | 不建（无 overflow） |

### 第 4 步：中层（无节点）

`WalkChildren` 走进外层的 fragment → `WalkInternal(中层)`：

| 动作 | context.current.transform | paint_offset | 新建节点 |
|------|--------------------------|--------------|----------|
| UpdatePaintOffset | `外层::Transform`（继承） | (0,0) + 自身 fragment 偏移 (5,5) = (5,5) | — |
| UpdateForPaintOffsetTranslation | | (5,5) | **不建**（无 transform） |
| UpdateTransform | | | **不建**（无 transform） |
| UpdateEffect | | | **不建**（无 opacity/filter） |
| UpdateLocalBorderBoxContext | | | 三元组 = (外层::Transform, 继承 clip, 外层::Effect) |
| InvalidatePaint | | | reason = kJustCreated |

### 第 5 步：内层（有偏移，但仍无节点）

| 动作 | context.current.transform | paint_offset | 新建节点 |
|------|--------------------------|--------------|----------|
| UpdatePaintOffset | `外层::Transform`（继承） | (5,5) + 自身 fragment 偏移 (10,10) = **(15,15)** | — |
| UpdateForPaintOffsetTranslation | | (15,15) | **不建**（无 transform） |
| UpdateTransform / UpdateEffect | | | **不建** |
| UpdateLocalBorderBoxContext | | | 三元组 = (外层::Transform, 继承 clip, 外层::Effect)；paint offset 记为 (15,15) |
| InvalidatePaint | | | reason = kJustCreated |

关键：内层的 paint offset 是 **(15,15)** 而不是零，但它没有任何需要建节点的属性，所以**照样不产生节点**——这个偏移只是被 `UpdateForObjectLocation` 写进 `FragmentData::PaintOffset()`，并在 Paint 阶段体现为"黄色矩形画在 (15,15) 而不是 (0,0)"（系列第四篇）。

### 最终状态

```
一个 ObjectPaintProperties（外层的）、三个节点、三条链（见 §3.7 图）
三个元素的 FragmentData::LocalBorderBoxProperties() 完全相同
  = (外层::Transform, LayoutView::OverflowClip, 外层::Effect)
  → Paint 阶段（第四篇）三条显示项挂到同一个 chunk 上，
    分别画在各自的局部 (0,0,100,100) / (5,5,50,50) / (15,15,25,25)
  → 合成阶段（第五篇）整体按 translate(50px) 平移并施加 opacity 0.5
```

---

## 十三、调用链总结

### 从 PrePaint 入口到属性树构建完成

```
LocalFrameView::UpdateLifecyclePhases(kPrePaintClean)          local_frame_view.cc
└─ UpdateLifecyclePhasesInternal                                local_frame_view.cc
   ├─ RunCompositingInputsLifecyclePhase                       local_frame_view.cc
   └─ RunPrePaintLifecyclePhase (AdvanceTo kInPrePaint)         local_frame_view.cc
      └─ PrePaintTreeWalk::WalkTree(root_frame_view)            pre_paint_tree_walk.cc
         ├─ Walk(LocalFrameView)                                pre_paint_tree_walk.cc
         │  ├─ PaintPropertyTreeBuilder::SetupContextForFrame  （paint offset += frame location）
         │  └─ VisualViewportPaintPropertyTreeBuilder::Update  （Root 之上的骨架节点）
         └─ Walk(LayoutView) → … → Walk(外层) → Walk(中层) → Walk(内层)
            └─ WalkInternal(每对象)                             pre_paint_tree_walk.cc
               ├─ PaintPropertyTreeBuilder::UpdateForSelf()     paint_property_tree_builder.cc
               │  ├─ UpdateForObjectLocation
               │  │  ├─ UpdatePaintOffset (paint_offset += child.offset)
               │  │  └─ UpdateForPaintOffsetTranslation (冻结 offset)
               │  ├─ UpdatePaintOffsetTranslation (MakeTranslation)
               │  ├─ UpdateTransform → UpdateIndividualTransform   ← 只有外层进入
               │  │  └─ ComputedStyle::ApplyTransform            computed_style.cc
               │  │     └─ TranslateTransformOperation::Apply (Translate3d(50,0,0))
               │  │                                            translate_transform_operation.h
               │  │  └─ context_.current.transform = 新节点      paint_property_tree_builder.cc
               │  ├─ UpdateEffect (state.opacity = style.Opacity())  ← 只有外层进入
               │  │  └─ local_transform_space = context_.current.transform
               │  └─ UpdateLocalBorderBoxContext (写入 FragmentData)
               ├─ PaintInvalidator::InvalidatePaint              pre_paint_tree_walk.cc
               │  └─ LayoutObject::InvalidatePaint                layout_object.cc
               │     └─ ComputePaintInvalidationReason            object_paint_invalidator.cc
               │        └─ client.Invalidate(reason)              display_item_client.h
               ├─ UpdateForChildren → UpdateOverflowClip (仅根/滚动容器有)
               ├─ IssueInvalidationsAfterUpdate（标记 PAC 需更新）
               └─ WalkChildren（父完整结束后才走子）              pre_paint_tree_walk.cc
```

### 三层例子的最终属性树

```
┌─ Transform 树 ────────────────────────────────────────────┐
│ Root()                                                    │
│  └─ VisualViewport::ScrollTranslation                     │
│     └─ LayoutView::PaintOffsetTranslation (恒等)          │
│        └─ LayoutView::ScrollTranslation                   │
│           └─ 外层::PaintOffsetTranslation  translate(8,8) │
│              └─ 外层::Transform  translate(50,0)         │
│                 └─ [中层 / 内层：继承，无节点]            │
├─ Effect 树 ───────────────────────────────────────────────┤
│ Root() → 外层::Effect(opacity 0.5)                        │
├─ Clip 树 ─────────────────────────────────────────────────┤
│ Root() → LayoutView::OverflowClip(视口) → [继承]            │
└───────────────────────────────────────────────────────────┘
```

---

## 十四、补充细节

### 15.1 简单值变化的直推路径

opacity/transform 的简单变化（`kChangedOnlySimpleValues`）走 `DirectlyUpdateCcOpacity` / `DirectlyUpdateCcTransform` 直接把新值推给合成器——不重建属性树、不触发 paint。**这就是 CSS opacity/transform 动画在合成器线程流畅运行（compositor-driven animation）的架构前提**，也是三层例子里"外层动画、内两层显示项不动"的机制来源（§8.4）。

### 15.2 遍历上下文的三套坐标系

`ContainingBlockContext` 除了 `current`，还有 `absolute_position` 和 `fixed_position` 两套平行上下文——absolute/fixed 定位元素的 transform/clip/scroll 空间不沿 DOM 链，而是沿**包含块链**。fixed 元素会跳过普通祖先直接链到视觉视口（§3.4 那个挂载点的用途）。本例三个元素都是 in-flow，只用 `current`。

### 15.3 PrePaint 与 devtools

`local_frame_view.cc`：compositing inputs 与 prepaint 的 trace 事件合并为 "PrePaint"——排障时看到 devtools 里的 "PrePaint" 实际包含两个阶段。

### 15.4 本系列其他篇章

| 篇目 | 内容 |
|------|------|
| 一：总览 | 渲染管线生命周期与各阶段产物 |
| 二：Layout | 样式计算、几何诞生、PaintLayer/stacking context |
| 三：PrePaint（本文） | 属性树构建与失效 |
| 四：Paint | 显示项与 PaintArtifact |
| 五：Compositing 与 Raster | cc 层、像素与屏幕 |

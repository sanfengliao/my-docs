# Chromium 渲染管线（二）：Layout 阶段 —— 100×100 的几何诞生

> 系列文章：以一个 `<div style="width:100px;height:100px;background:red;opacity:0.5;transform:translate(-50px)">` 为例，追踪它从 DOM 到像素的完整旅程。
> 上一篇：[总览——渲染管线生命周期](./overview.md) · 下一篇：[PrePaint 阶段——属性树的构建](./prepaint.md)
>
> 本系列基于 2026-07 的 Chromium checkout（`git describe: pre_blink_merge-1493628-g33d413303fc97`）。

## 概述
Layout 阶段回答两个问题：**这个 div 是什么**（样式）和**它有多大、在哪**（几何）。对本文的 div，这一阶段结束时：

- `ComputedStyle` 里存着：`width/height = Length(100, kFixed)`、`background = FillLayer(red)`、`opacity = 0.5f`、`transform = TransformOperations{Translate(-50px)}`；
- 布局树里多了一个 `LayoutBlockFlow`；
- `PhysicalBoxFragment::Size()` = 100×100，`LayoutBox::frame_location_` = (8,8)（取决于页面上下文）；
- `translate(-50px)` **没有参与任何布局计算**——它留在样式里，直到 PrePaint 阶段才变成属性树节点。

> **版本差异提醒（重要）**：本 checkout 是**彻底 LayoutNG-only**。老文章里的 `LayoutBlockFlow::UpdateLayout`、`LayoutBlock::UpdateBlockLayout`、`LayoutBox::UpdateLayout`、`LayoutNGBlockFlow`、`ng/` 目录**全部不存在**（已逐一验证：`core/layout/` 已扁平化，布局分派直接由 `BlockNode` 到 `BlockLayoutAlgorithm`）。本文按实际代码给出等价路径。

---

## 一、生命周期入口

### 1.1 状态机

`DocumentLifecycle::LifecycleState`（`core/dom/document_lifecycle.h:47-80`）——Layout 相关的一段：

```cpp
kVisualUpdatePending,
kInStyleRecalc, kStyleClean,
kInPerformLayout, kAfterPerformLayout, kLayoutClean,
kInCompositingInputsUpdate, kCompositingInputsClean,
kInPrePaint, kPrePaintClean,
kInPaint, kPaintClean,
```

### 1.2 两个入口

- **同步/强制入口**：`Document::UpdateStyleAndLayout(DocumentUpdateReason)`（`core/dom/document.cc:3053`）——脚本调用 `offsetHeight` 等强制同步布局时走这里。
- **合成器驱动入口**：`LocalFrameView::UpdateLifecycleToLayoutClean`（`core/frame/local_frame_view.cc:2192`）——每帧 BeginMainFrame 时由 compositor 触发。

两者最终汇聚到 `LocalFrameView::UpdateStyleAndLayoutInternal`（`local_frame_view.cc:3530-3561`）——"StyleAndLayout"阶段的实际执行体：

```cpp
do {
  frame_->GetDocument()->UpdateStyleAndLayoutTreeForThisDocument();  // :3537 样式+布局树
  ...
  if (NeedsLayout()) {          // :3552 仅当有脏标记才跑布局
    UpdateLayout();             // :3555
    layout_updated = true;
  }
} while (post_style_update_scope.Apply());
```

状态推进：`Document::UpdateStyle` 里 `AdvanceTo(kInStyleRecalc)`（`document.cc:2773`）；`PerformLayout` 里 `AdvanceTo(kInPerformLayout)`（`local_frame_view.cc:768`）→ `kAfterPerformLayout`（:836）→ `kLayoutClean`（:883）。

---

## 二、样式计算：ComputedStyle 的诞生

### 2.1 调用链

```
Document::UpdateStyleAndLayoutTreeForThisDocument (document.cc:2600)
  → Document::UpdateStyle (document.cc:2764)
      → lifecycle_.AdvanceTo(kInStyleRecalc) (2773)
      → style_engine.UpdateStyleAndLayoutTree() (2781)
          → StyleEngine::UpdateStyleAndLayoutTree (style_engine.cc:4179)
              → if (NeedsStyleRecalc()) RecalcStyle() (4194-4198)
              → if (NeedsLayoutTreeRebuild()) RebuildLayoutTree() (4203-4206)
```

`StyleEngine::RecalcStyle`（`style_engine.cc:4040`）从 `style_recalc_root_` 开始：

```cpp
  Element& root_element = style_recalc_root_.RootElement();   // :4047
  root_element.RecalcStyle(change, style_recalc_context);     // :4052
```

`Element::RecalcStyle`（`core/dom/element.cc:5115`）→ `RecalcOwnStyle`（:5489）→ `StyleForLayoutObject`（:4900）→ `StyleResolver::ResolveStyle`（`core/css/resolver/style_resolver.cc:1367`）→ `StyleCascade::Apply`（`style_cascade.cc:297`）→ `StyleBuilder::ApplyProperty`（`style_builder.cc:65`），最终 `SetComputedStyle(new_style)` 存回元素（`element.cc:5638`）。

### 2.2 div 的 ComputedStyle 存储

ComputedStyle 继承自生成的 `ComputedStyleBase`，数据在 `out/Default/gen/third_party/blink/renderer/core/style/computed_style_base.h`：

| 属性 | 类型 | 存储位置 | 解析函数 |
|------|------|----------|----------|
| `width` | `Length`（`platform/geometry/length.h:403`，`kFixed` 枚举 :116-119） | `box_data_->width_`（gen:7513） | `ConvertLengthSizing`（style_builder_converter.cc:2130）→ `Length(100, kFixed)` |
| `height` | `Length` | `box_data_->height_`（gen:7500） | 同上 |
| `background` | `FillLayer` 链表 | `background_data_->background_`（gen:7811） | `BackgroundColor::ApplyValue`（gen:3243） |
| `opacity` | `float` | `svg_data_->opacity_`（gen:7690） | `Opacity::ApplyValue`（gen:11779）→ 0.5f |
| `transform` | `TransformOperations` | `svg_data_->transform_`（gen:7688） | `Transform::ApplyValue`（gen:17116）→ `ConvertTransformOperations`（style_builder_converter.cc:3270） |

几个值得注意的结构：

- **`FillLayer` 是单向链表**（`fill_layer.h:330` 的 `Member<FillLayerWrapper> next_`）——`background: red` 只有一个头结点（颜色型），多背景时才会长出链。系列第四篇（Paint）里 `PaintFillLayers` 逆序遍历的就是这条链。
- **`TransformOperations`**（`platform/transforms/transform_operations.h`）的 `operations_` 是 `Vector<scoped_refptr<TransformOperation>>`（:133）。`translate(-50px)` 解析出 `TranslateTransformOperation`（`translate_transform_operation.h:38-49`，成员 `Length x_/y_/z_` :112-114），由 `StyleBuilderConverter::ConvertTranslate`（`style_builder_converter.cc:3341`）创建。
- `opacity` 存在 `svg_data_` 里有点反直觉——这是生成的 ComputedStyleBase 的历史字段划分，对上层无影响。

---

## 三、LayoutObject 创建：div 变成 LayoutBlockFlow

样式算完，`RebuildLayoutTree` 阶段为元素创建布局对象：

```
StyleEngine::RebuildLayoutTree (style_engine.cc:4126)
  → Element::RebuildLayoutTree (element.cc:5959)
      → AttachLayoutTree (element.cc:4592)
          → LayoutTreeBuilderForElement::CreateLayoutObject (core/dom/layout_tree_builder.cc:105)
              → node_->LayoutObjectIsNeeded(*style_) (124)   // display != none/contents
              → node_->CreateLayoutObject(*style_) (127)     // Element::CreateLayoutObject (element.cc:4240)
                  → LayoutObject::CreateObject(this, style)  (element.cc:4241)
```

`LayoutObject::CreateObject`（`core/layout/layout_object.cc:343`），核心 switch（:380）：

```cpp
switch (style.Display()) {
  ...
  case EDisplay::kBlock:        // :391
  case EDisplay::kFlowRoot:
  case EDisplay::kInlineBlock:
  case EDisplay::kListItem:
    return CreateBlockFlowOrListItem(element, style);   // :395
  ...
}
```

`CreateBlockFlowOrListItem`（`layout_object.cc:447-460`）：

```cpp
  // Create a plain LayoutBlockFlow
  return MakeGarbageCollected<LayoutBlockFlow>(element);   // :459
```

**我们的 div（`display: block` 默认）→ `LayoutBlockFlow`**（`core/layout/layout_block_flow.h:62`）。注意在本版本中 `LayoutBlockFlow` 就是 NG 实现本身——没有 `LayoutNGBlockFlow`、没有 `LayoutNGMixin` 基类（全树搜索仅剩注释残留，如 `layout_object.cc:621`）。

新对象挂进布局树时被标记为需要布局（`LayoutObjectChildList::InsertChildNode`，`core/layout/layout_object_child_list.cc:148`）：

```cpp
new_child->SetNeedsLayoutAndIntrinsicWidthsRecalc(
    layout_invalidation_reason::kAddedToLayout);        // :216-217
...
if (!owner->ChildNeedsFullLayout()) {
  owner->SetChildNeedsLayout();                          // :227-230
}
```

`kAddedToLayout` 标记沿祖先链传播到 LayoutView——这就是首次加载时 div 被布局的起点（见第六节）。

---

## 四、布局主流程：100px 从哪来

### 4.1 分派

**老链 `LayoutBlockFlow::UpdateLayout → LayoutBlock::UpdateBlockLayout → LayoutBox::UpdateLayout` 已删除**，实际链为：

```
LocalFrameView::UpdateLayout (local_frame_view.cc:854)
  → PerformLayout() (882)                        → LocalFrameView::PerformLayout (716)
      → GetLayoutView()->LayoutRoot() (832)
          → LayoutView::LayoutRoot (layout_view.cc:848)
              → BlockNode(this).Layout(builder.ToConstraintSpace()) (910)
                  → BlockNode::Layout (block_node.cc:405)
                      → LayoutWithAlgorithm (block_node.cc:190)
                          → DetermineAlgorithmAndRun (block_node.cc:156)
                              → CreateAlgorithmAndRun<BlockLayoutAlgorithm> (186)
                                  → BlockLayoutAlgorithm::Layout() (block_layout_algorithm.cc:600)
```

`DetermineAlgorithmAndRun` 按 box type 选择算法——div 没有 flex/table/grid 等特化，走 **`BlockLayoutAlgorithm`**。子树根路径（局部 relayout）由 `LayoutBox::LayoutSubtreeRoot`（`layout_box.cc:968`）进入；块内子元素递归：`LayoutInflow`（`block_layout_algorithm.cc:124`）→ `LayoutBlockChild`（:109）→ `node->Layout(...)`（:120）。

### 4.2 100px 尺寸的解析

几何初值来自 `BlockNode::Layout`（`block_node.cc:478-481`）→ `CalculateInitialFragmentGeometry`（`core/layout/length_utils.cc:1673`）：

```cpp
  const LayoutUnit inline_size = ... ComputeInlineSizeForFragment(space, node, border_padding, min_max_sizes_func);  // :1710-1713
  const auto block_size = ComputeInitialBlockSizeForFragment(space, node, border_padding, default_block_size, inline_size);  // :1741-1742
  return {LogicalSize(inline_size, block_size), border, scrollbar, padding};  // :1744
```

宽度解析：`ComputeInlineSizeForFragment`（:601）→ `ResolveInlineLengthInternal`（**`length_utils.cc:40`**）→ `Length::kFixed` 分支（:66-108）调 `MinimumValueForLength`（**`platform/geometry/length_functions.h:52-60`**）：

```cpp
  inline LayoutUnit MinimumValueForLength(const Length& length, ...) {
    if (length.IsFixed()) [[likely]] {
      return LayoutUnit(length.Pixels());   // :56  width:100px → LayoutUnit(100)
    }
```

即 `width:100px` → `LayoutUnit(100)`（加上 border+padding 成为 border-box inline size）。高度走 `ComputeBlockSizeForFragment`（`length_utils.h:314`）对称计算。

### 4.3 结果写回 LayoutBox

布局结果驻留在 **fragment** 上，LayoutBox 只持有指针和缓存：

- `BlockNode::FinishLayout`（`block_node.cc:829`）→ `StoreResultInLayoutBox`（:916）→ `box_->SetCachedLayoutResult`（**`layout_box.cc:2542`**）→ `SetLayoutResult`（:2582）→ `AppendLayoutResult`（:2629），存进 `layout_results_`；
- `CopyFragmentDataToLayoutBox`（`block_node.cc:1215`）→ `UpdateChildLayoutBoxLocations`（**`core/layout/layout_box_utils.cc:354`**）→ `UpdateBoxChildLocations`（:124）→ `SetChildLocation`（:57）→ `child_layout_box->SetLocation(offset)`（**`:114`**）——写入 `frame_location_`；
- `box_->UpdateAfterLayout()`（`block_node.cc:1236-1237`，定义 **`layout_box.cc:1133`**）：`ClearNeedsLayout()`（:1174）、`SetScrollableOverflowFromLayoutResults()`（:1137，实现 :3182）。

尺寸读取是懒拷贝：`LayoutBox::StitchedSize`（**`layout_box.cc:3684`**，`frame_size_ = ComputeSize()` :3689）→ `ComputeSize`（:3694）→ `first_fragment.Size()`（:3702）。

物理盒存储成员：`PhysicalOffset frame_location_`（**`layout_box.h:1288`**）、`PhysicalSize frame_size_`（**`layout_box.h:1291`**，注释 "TODO(crbug.com/1353190): Remove frame_size_"——说明尺寸已迁移到 fragment）。

**结果：`PhysicalBoxFragment::Size()` = 100×100，`frame_location_` = 页面中的实际位置。**

---

## 五、transform 不进布局（证据）

**结论：`translate(-50px)` 不进入布局**——div 的尺寸和位置完全由 width/height + 父块定位决定，transform 只影响 paint property tree。证据：

1. `BlockLayoutAlgorithm`（`block_layout_algorithm.cc`）全文**没有任何 Transform/ApplyTransform 调用**；`CalculateInitialFragmentGeometry`/`ComputeSize` 只用 style 的 width/height/border/padding。
2. **自身 ink overflow 不含自身 transform**：`PhysicalBoxFragment::ComputeSelfInkOverflow`（`core/layout/physical_box_fragment.cc:1109`），起始就是 `PhysicalRect ink_overflow(LocalRect())`（:1113），只扩展 `BoxDecorationOutsets()`（阴影等，:1139）。
3. **scrollable overflow 只在"向祖先传播"时应用子元素 transform**：`ScrollableOverflowCalculator::ScrollableOverflowForPropagation`（`core/layout/scrollable_overflow_calculator.cc:240`），:295-300：
   ```cpp
   // Apply any transforms to the overflow.
   if (std::optional<gfx::Transform> transform = GetTransformForChildFragment(
           child_fragment, *node_.GetLayoutBox(), size_)) {
     overflow = PhysicalRect::EnclosingRect(transform->MapRect(gfx::RectF(overflow)));
   }
   ```
   `GetTransformForChildFragment`（`core/layout/transform_utils.cc:51`）只在传播语境使用。
4. transform 的消费点在 PrePaint：`FragmentPaintPropertyTreeBuilder::UpdateTransform`（`core/paint/paint_property_tree_builder.cc:1610`，见第三篇）；`opacity` 同理建 EffectNode（:1978）。

> 这解释了为什么"CSS transform 不影响布局"是引擎级别的保证：布局算法的代码里根本没有 transform 的分支。

---

## 六、PaintLayer 与 stacking context

### 6.1 Layer 创建

Layer 在 LayoutObject 首次 `SetStyle` → `StyleDidChange` 时创建：

- `LayoutBoxModelObject::StyleDidChange`（`core/layout/layout_box_model_object.cc:199-210`）：
  ```cpp
  PaintLayerType type = LayerTypeRequired();
  if (type != kNoPaintLayer) {
    if (!Layer()) { ... CreateLayerAfterStyleChange(); }   // :210
  }
  ```
- `CreateLayerAfterStyleChange`（:341）：`first_fragment.SetLayer(MakeGarbageCollected<PaintLayer>(this))`（:346）。
- 何时需要：`LayoutBox::LayerTypeRequired`（**`layout_box.cc:556`**）：
  ```cpp
  if (IsStacked() || HasHiddenBackface() || ...) return kNormalPaintLayer;  // :558-563
  if (HasNonVisibleOverflow() && !IsLayoutReplaced()) return kOverflowClipPaintLayer;  // :566
  return kNoPaintLayer;
  ```

### 6.2 stacking context：div 有两条理由

`IsStacked()`（**`layout_object.h:721-737`**）= `position != static` **或** `IsStackingContext(style)`。`IsStackingContext` 依赖 `ComputedStyle::CalculateIsStackingContextWithoutContainment`（**`core/style/computed_style.cc:2916`**）：

```cpp
  if (HasTransformRelatedProperty()) return true;      // :2932-2934  ← transform
  if (HasStackingGroupingProperty(BoxReflect())) return true;   // :2935
```

- `HasTransformRelatedProperty`（`computed_style.h:2269`）= `HasTransform() || Preserves3D() || ...`——**我们的 div 因为 `transform: translate(-50px)` 命中**；
- `HasStackingGroupingProperty`（`computed_style.h:2224`），首条即 `if (HasNonInitialOpacity()) return true;`（:2225-2227）——**又因为 `opacity: 0.5`（非初始值）命中**。

两条理由各自成立，所以 div 一定是 stacking context，`LayerTypeRequired()` 返回 `kNormalPaintLayer` → **self-painting layer**（`PaintLayer::ShouldBeSelfPaintingLayer`，`paint_layer.cc:2274`；`UpdateSelfPaintingLayer` :2278）。

stacking node 更新：`PaintLayer::StyleDidChange`（`paint_layer.cc:2392`）→ `PaintLayerStackingNode::StyleDidChange`（`paint_layer_stacking_node.cc:403`，比较新旧 `IsStackingContext()`/`IsStacked()`，变了就 `DirtyStackingContextZOrderLists` :429）。

> 正是这个 self-painting layer，让它在系列第四篇（Paint）里拥有独立的 `kLayerChunk`，并完整经历 layer 绘制流程。

---

## 七、布局脏标记：谁触发本轮布局

- 判读：`LayoutObject::NeedsLayout`（**`layout_object.h:1427-1432`**）：
  ```cpp
  return bitfields_.SelfNeedsFullLayout() || bitfields_.ChildNeedsFullLayout() || bitfields_.NeedsSimplifiedLayout();
  ```
- 设置：`SetNeedsLayout`（inline，**`core/layout/layout_object_inlines.h:36`**）：置 `SetSelfNeedsFullLayout(true)` + `SetNeedsOverflowRecalc()`（:43-46），然后 `MarkContainerChainForLayout()`（:53-55）。
- 向上传播：`LayoutObject::MarkContainerChainForLayout`（**`layout_object.cc:1541`**）：沿 `Container()` 链给祖先 `SetChildNeedsFullLayout(true)`（:1596），直至遇到已 full-layout 的祖先（:1558-1560）或 LayoutView，最后 `ScheduleRelayout()`（:1612-1613）。

**首次加载的完整链路**：`InsertChildNode` 打 `kAddedToLayout` 标记 → 传播到 LayoutView → `LocalFrameView::NeedsLayout()` 为真（`UpdateStyleAndLayoutInternal:3552`）→ `UpdateLayout()` → 布局完成后 `UpdateAfterLayout` 里 `ClearNeedsLayout()`（`layout_box.cc:1174`）。

---

## 八、调用链总结

### 从入口到布局完成

```
[BeginMainFrame / 强制同步]
LocalFrameView::UpdateLifecycleToLayoutClean (local_frame_view.cc:2192)   // 或 Document::UpdateStyleAndLayout (document.cc:3053)
→ LocalFrameView::UpdateStyleAndLayoutInternal (local_frame_view.cc:3530)
→ Document::UpdateStyleAndLayoutTreeForThisDocument (document.cc:2600)
→ Document::UpdateStyle (document.cc:2764)
→ StyleEngine::UpdateStyleAndLayoutTree (style_engine.cc:4179)
→ StyleEngine::RecalcStyle (style_engine.cc:4040)
→ Element::RecalcStyle (element.cc:5115) → RecalcOwnStyle (element.cc:5489)
→ StyleForLayoutObject (element.cc:4900) → StyleResolver::ResolveStyle (style_resolver.cc:1367)
→ StyleCascade::Apply (style_cascade.cc:297) → StyleBuilder::ApplyProperty (style_builder.cc:65)
→ [width/height→Length(100px, kFixed), opacity→0.5f, transform→TransformOperations{Translate(-50px)}] SetComputedStyle (element.cc:5638)
→ StyleEngine::RebuildLayoutTree (style_engine.cc:4126)
→ Element::RebuildLayoutTree (element.cc:5959) → AttachLayoutTree (element.cc:4592)
→ LayoutTreeBuilderForElement::CreateLayoutObject (layout_tree_builder.cc:105)
→ LayoutObject::CreateObject (layout_object.cc:343, switch :380) → LayoutBlockFlow (layout_object.cc:459)
→ LayoutObjectChildList::InsertChildNode (layout_object_child_list.cc:148) → SetNeedsLayout(kAddedToLayout) (:216)
→ LocalFrameView::UpdateLayout (:854) → PerformLayout (:716) → LayoutView::LayoutRoot (layout_view.cc:848)
→ BlockNode::Layout (block_node.cc:405) → LayoutWithAlgorithm (:190) → DetermineAlgorithmAndRun (:156)
→ BlockLayoutAlgorithm::Layout (block_layout_algorithm.cc:600/821)
→ CalculateInitialFragmentGeometry (length_utils.cc:1673) → ComputeInlineSizeForFragment (:601)
→ ResolveInlineLengthInternal (:40) → MinimumValueForLength (length_functions.h:52) → 100px
→ BlockNode::FinishLayout (block_node.cc:829) → StoreResultInLayoutBox (:916)
→ LayoutBox::SetCachedLayoutResult (layout_box.cc:2542) → layout_results_
→ CopyFragmentDataToLayoutBox (block_node.cc:1215) → UpdateChildLayoutBoxLocations (layout_box_utils.cc:354)
→ SetChildLocation (:57) → LayoutBox::SetLocation (:114) → frame_location_
→ LayoutBox::UpdateAfterLayout (layout_box.cc:1133) → ClearNeedsLayout (:1174) / SetScrollableOverflowFromLayoutResults (:3182)
→ Lifecycle().AdvanceTo(kLayoutClean) (local_frame_view.cc:883 / document.cc:3086)
→ [下一阶段 pre-paint] FragmentPaintPropertyTreeBuilder::UpdateTransform (paint_property_tree_builder.cc:1610)  // transform 在此生效
```

### 本文 div 的 Layout 产物

```
ComputedStyle:   width=Length(100,fixed) height=Length(100,fixed)
                 background=FillLayer(red)  opacity=0.5f
                 transform=TransformOperations{TranslateTransformOperation(-50px)}
LayoutObject:    LayoutBlockFlow (display:block → kBlock → LayoutBlockFlow)
Fragment:        PhysicalBoxFragment Size=100×100
LayoutBox:       frame_location_=(8,8)  frame_size_=100×100 (懒拷贝自 fragment)
PaintLayer:      kNormalPaintLayer（stacking context：transform 和 opacity 双触发）→ self-painting layer
```

---

## 九、关键文件索引

| 文件 | 内容 |
|------|------|
| `document.cc:3053` | `Document::UpdateStyleAndLayout()` — 同步入口 |
| `local_frame_view.cc:2192` | `UpdateLifecycleToLayoutClean()` — 合成器驱动入口 |
| `local_frame_view.cc:3530` | `UpdateStyleAndLayoutInternal()` — StyleAndLayout 执行体 |
| `local_frame_view.cc:716` | `PerformLayout()` |
| `document_lifecycle.h:47` | 生命周期状态机 |
| `style_engine.cc:4040` | `RecalcStyle()` |
| `element.cc:5115` | `Element::RecalcStyle()` |
| `element.cc:5489` | `RecalcOwnStyle()` |
| `style_resolver.cc:1367` | `StyleResolver::ResolveStyle()` |
| `style_cascade.cc:297` | `StyleCascade::Apply()` |
| `style_builder.cc:65` | `StyleBuilder::ApplyProperty()` |
| `style_builder_converter.cc:2130` | `ConvertLengthSizing()` — width/height → Length |
| `style_builder_converter.cc:3341` | `ConvertTranslate()` — translate(-50px) → TranslateTransformOperation |
| `computed_style_base.h:7513` | `box_data_->width_` 等存储 |
| `layout_tree_builder.cc:105` | `LayoutTreeBuilderForElement::CreateLayoutObject()` |
| `layout_object.cc:343` | `LayoutObject::CreateObject()` — display 分派 switch |
| `layout_object.cc:459` | `CreateBlockFlowOrListItem()` — div → LayoutBlockFlow |
| `layout_object_child_list.cc:148` | `InsertChildNode()` — kAddedToLayout 标记 |
| `layout_view.cc:848` | `LayoutView::LayoutRoot()` |
| `block_node.cc:405` | `BlockNode::Layout()` |
| `block_node.cc:156` | `DetermineAlgorithmAndRun()` — 算法选择 |
| `block_layout_algorithm.cc:600` | `BlockLayoutAlgorithm::Layout()` |
| `length_utils.cc:1673` | `CalculateInitialFragmentGeometry()` |
| `length_utils.cc:40` | `ResolveInlineLengthInternal()` |
| `length_functions.h:52` | `MinimumValueForLength()` — **100px → LayoutUnit(100)** |
| `block_node.cc:916` | `StoreResultInLayoutBox()` |
| `layout_box.cc:2542` | `SetCachedLayoutResult()` — layout_results_ |
| `layout_box_utils.cc:354` | `UpdateChildLayoutBoxLocations()` |
| `layout_box.cc:1133` | `UpdateAfterLayout()` |
| `layout_box.cc:3684` | `StitchedSize()` / `ComputeSize()` |
| `layout_box.h:1288` | `frame_location_` / `frame_size_` |
| `physical_box_fragment.cc:1109` | `ComputeSelfInkOverflow()` — 不含自身 transform |
| `scrollable_overflow_calculator.cc:240` | 传播时才应用子元素 transform |
| `layout_box_model_object.cc:199` | `StyleDidChange()` — layer 创建入口 |
| `layout_box.cc:556` | `LayerTypeRequired()` — IsStacked → kNormalPaintLayer |
| `layout_object.h:721` | `IsStacked()` |
| `computed_style.cc:2916` | `CalculateIsStackingContextWithoutContainment()` |
| `computed_style.h:2224` | `HasStackingGroupingProperty()` — opacity 命中 |
| `layout_object.h:1427` | `NeedsLayout()` |
| `layout_object_inlines.h:36` | `SetNeedsLayout()` |
| `layout_object.cc:1541` | `MarkContainerChainForLayout()` |

---

## 十、补充细节

### 10.1 LayoutNG-only 证据汇总

| 证据 | 说明 |
|------|------|
| 无 `ng/` 子目录 | `core/layout/` 扁平化，算法直接在里面 |
| 无 `LayoutNGBlockFlow`/`LayoutNGMixin` 类 | 全树 grep 只命中注释 |
| 无 `RuntimeEnabledFeatures::LayoutNG*` | runtime_enabled_features.json5 无条目 |
| `UpdateLayout` 虚函数全删 | 布局分派 = `DetermineAlgorithmAndRun` → `BlockLayoutAlgorithm` |

### 10.2 强制同步布局

脚本读 `offsetWidth/offsetHeight/getBoundingClientRect` 时走 `Document::UpdateStyleAndLayout`（`document.cc:3053`），把整个 StyleAndLayout 提前到脚本执行中——这是"强制同步布局 (forced synchronous layout)"的机制。

### 10.3 本系列其他篇章

| 篇目 | 内容 |
|------|------|
| 一：总览 | 渲染管线生命周期与各阶段产物 |
| 二：Layout（本文） | 样式计算、几何诞生、PaintLayer/stacking context |
| 三：PrePaint | 属性树构建、paint invalidation |
| 四：Paint | 显示项与 PaintArtifact |
| 五：Compositing 与 Raster | cc 层、像素与屏幕 |

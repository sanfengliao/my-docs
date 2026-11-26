# `position: sticky` 源码逐步讲解

> 以执行流程为主线，从 CSS 到合成器，一步步拆解 Chromium 中 sticky 的实现。
> 每步附代码位置和精简后的核心代码。

---

## Step 1：什么是 sticky 元素？

一个元素要成为 sticky，需要 CSS 中设置 `position: sticky` 并且至少有**一个方向的 inset 不是 auto**（`top`/`bottom`/`left`/`right`）。

`ComputedStyle` 里有两个方法判断：

```cpp
// computed_style.h:1579-1583
bool HasStickyConstrainedPosition() const {
  return GetPosition() == EPosition::kSticky &&
         (!Top().IsAuto() || !Right().IsAuto() ||
          !Bottom().IsAuto() || !Left().IsAuto());
}
```

- `position: sticky` 但没有 inset → 等同于 `static`，`HasStickyConstrainedPosition()` 返回 false
- `position: sticky; top: 0` → 真正的 sticky 元素

另一个相关方法：

```cpp
// computed_style.h:1575
bool HasInFlowPosition() const {
  return GetPosition() == EPosition::kRelative ||
         GetPosition() == EPosition::kSticky;
}
```

注意：sticky 是 **in-flow** 的，它的 layout 处理和 relative 一样——元素占据正常的文档流位置，sticky 偏移是在 layout 结果之上额外加的。

**要点：** sticky = `position: sticky` + 至少一个非 auto 的 inset。它是 in-flow 定位，layout 阶段不特殊处理。

---

## Step 2：Layout 阶段 — sticky 在 fragment tree 中传播

Layout 阶段不改变 sticky 元素的位置，但要做一件关键的事：**确定每个 sticky 元素粘到哪个滚动容器**。

这件事在 `FragmentBuilder::PropagateStickyDescendants()` 中完成。每次把一个子 fragment 挂到父 fragment 上时调用：

```cpp
// fragment_builder.cc:131-153
void FragmentBuilder::PropagateStickyDescendants(
    const PhysicalFragment& child) {
  // 第一步：获取当前 fragment 在哪些轴上可滚动
  const PhysicalAxes scrollable_axes = GetOverflowScrollAxes();

  // 第二步：如果子 fragment 自己就有 sticky 定位
  if (child.HasStickyConstrainedPosition()) {
    const PhysicalAxes axes =
        LayoutBoxModelObject::StickyConstrainedAxes(child.Style());
    const PhysicalAxes consumed = scrollable_axes & axes;
    const PhysicalAxes pending = axes ^ consumed;
    EnsureStickyDescendants().emplace_back(
        To<LayoutBoxModelObject>(child.GetMutableLayoutObject()),
        consumed, pending);
  }

  // 第三步：处理子 fragment 传上来的 sticky descendants
  for (const auto& item : child.StickyDescendants()) {
    if (auto* pending_obj = item.GetIfPending()) {
      const PhysicalAxes consumed =
          scrollable_axes & item.PendingAxes();
      const PhysicalAxes pending = item.PendingAxes() ^ consumed;
      EnsureStickyDescendants().emplace_back(
          pending_obj, consumed, pending);
    }
  }
}
```

### 2a. 确定当前容器的可滚动轴

`GetOverflowScrollAxes()` 返回当前 fragment 在哪些物理轴上可滚动：

```cpp
// fragment_builder.cc:339-353
PhysicalAxes FragmentBuilder::GetOverflowScrollAxes() const {
  if (!node_ || node_.IsInline() || IsFragmentainerBoxType())
    return kPhysicalAxesNone;           // inline 元素不是滚动容器

  if (const auto* box = DynamicTo<LayoutBox>(GetLayoutObject());
      box && box->IsScrollContainer()) {
    if (const auto* scrollable_area = box->GetScrollableArea())
      return scrollable_area->ScrollableAxes();  // 按轴返回
  }
  return kPhysicalAxesNone;             // 普通 block，不滚动
}
```

三种情况：

| 当前 fragment | `scrollable_axes` |
|---|---|
| 普通 `<div>` | `kNone` |
| `overflow: scroll` | `kBoth` |
| `overflow-x: scroll; overflow-y: clip`（flag ON） | `kHorizontal` |

### 2b. 子元素自己是 sticky

`StickyConstrainedAxes()` 从 CSS inset 判断活跃轴：

```cpp
// layout_box_model_object.cc:719-739
PhysicalAxes StickyConstrainedAxes(const ComputedStyle& style) {
  if (style.GetPosition() != EPosition::kSticky)
    return kPhysicalAxesNone;
  PhysicalAxes axes = kPhysicalAxesNone;
  if (!style.Top().IsAuto() || !style.Bottom().IsAuto())
    axes |= kPhysicalAxesVertical;
  if (!style.Left().IsAuto() || !style.Right().IsAuto())
    axes |= kPhysicalAxesHorizontal;
  return axes;
}
```

- `top: 0` → `kVertical`
- `left: 0` → `kHorizontal`
- `top: 0; left: 0` → `kBoth`

### 2c. SplitAxisItem：消费 vs 传播

核心就是这两行：

```cpp
const PhysicalAxes consumed = scrollable_axes & axes;  // 被当前容器"捕获"
const PhysicalAxes pending = axes ^ consumed;           // 向祖先继续传播
```

这里产生一个 `SplitAxisItem`，追踪两个信息：
- `consumed_axes_`：哪些轴被**当前**这个 fragment 处理了
- `pending_axes_`：哪些轴还要**继续向上**找滚动容器

### 2d. 处理子元素的已传播 sticky

第三步处理子 fragment 从更深处传上来的 sticky descendants。对于每个还有 pending 轴的 descendant：

```cpp
const PhysicalAxes consumed = scrollable_axes & item.PendingAxes();
const PhysicalAxes pending = item.PendingAxes() ^ consumed;
```

继续拆分：当前容器能滚动的轴被消费，剩余继续向上。

### 例子

```html
<div style="overflow:scroll">               <!-- 滚动容器，scrolls both -->
  <div style="overflow-y:scroll; overflow-x:clip">  <!-- 单轴滚动容器 -->
    <div style="position:sticky; top:0; left:0">     <!-- sticky 元素 -->
```

传播过程：

```
sticky 元素: top:0 → Y轴, left:0 → X轴 → axes = kBoth
   ↓ 经过单轴容器
scrollable_axes = kVertical (只滚 Y)
consumed = kVertical & kBoth = kVertical   → 被这个容器捕获
pending  = kBoth ^ kVertical = kHorizontal → 继续向上
   ↓ 经过双轴滚动容器
scrollable_axes = kBoth
consumed = kBoth & kHorizontal = kHorizontal → 被祖先捕获
pending  = kHorizontal ^ kHorizontal = kNone → 传播停止
```

最终结果：sticky 元素的 Y 轴粘到内层单轴容器，X 轴粘到外层双轴容器。

**要点：** `PropagateStickyDescendants()` 的核心逻辑是 `consumed = scrollable_axes & sticky_axes`，`pending = sticky_axes ^ consumed`。每个 sticky 元素生成一个 `SplitAxisItem`，按轴分拆，沿 fragment tree 逐层向上传播。

---

## Step 3：Layout 之后 — 约束矩形的计算

Layout 完成、fragment tree 建立后，滚动容器（`ScrollableArea`）要为它消费的每个 sticky descendant 计算**约束矩形**。这是 sticky 能"粘住"的关键数据。

触发点在 `UpdateAllStickyConstraints()`：

```cpp
// paint_layer_scrollable_area.cc:2359-2372
void PaintLayerScrollableArea::UpdateAllStickyConstraints() {
  for (const auto& fragment : GetLayoutBox()->PhysicalFragments()) {
    for (const auto& item : fragment.StickyDescendants()) {
      if (auto* sticky_descendant = item.GetIfConsumed()) {   // ← 只处理被本容器消费的
        StickyConstraintsData data =
            sticky_descendant->ComputeStickyPositionConstraints(
                *Layer(), item.ConsumedAxes());               // ① 计算约束
        sticky_descendant->SetStickyConstraints(data);        // ② 存储约束
        sticky_descendant->StickyConstraints().ComputeStickyOffset(
            ScrollPosition(), item.ConsumedAxes());           // ③ 计算当前偏移
      }
    }
  }
}
```

注意 `item.GetIfConsumed()` — 只处理在**当前容器消费了轴**的 sticky 元素。这是和 `SplitAxisItem` 配套的关键过滤。

### 3a. ComputeStickyPositionConstraints() — 核心

```cpp
// layout_box_model_object.cc:528-698
StickyConstraintsData LayoutBoxModelObject::ComputeStickyPositionConstraints(
    const PaintLayer& scroll_container_layer,
    PhysicalAxes scroll_axes) const {
  ...
```

它分四步计算。

#### ① 判断是否 fixed-to-view（是否有 fixed 阻断）

```cpp
// layout_box_model_object.cc:534-545
bool is_fixed_to_view = false;
{
  // 从 sticky 元素向上走 paint layer 链，找是否有 position:fixed 祖先
  const PaintLayer* walk = Layer();
  while (walk && walk != &scroll_container_layer && !is_fixed_to_view) {
    walk = walk->ContainingScrollContainerLayer(&is_fixed_to_view);
  }
  CHECK(walk == &scroll_container_layer || is_fixed_to_view);
}
```

如果 sticky 元素和滚动容器之间有个 `position: fixed` 元素，sticky 不会随这个容器滚动（`is_fixed_to_view = true`）。

#### ② 找到 sticky container（包含块）

```cpp
// layout_box_model_object.cc:548-555
LayoutBlock* sticky_container = StickyContainer();
while (sticky_container->IsAnonymous()) {       // 跳过匿名块
  if (sticky_container->Parent() && sticky_container->Parent()->IsFieldset())
    break;
  sticky_container = sticky_container->ContainingBlock();
}
```

包含块是 sticky 元素移动的"笼子"——sticky 元素永远不能移出包含块的范围。

#### ③ 计算三个关键矩形

**包含块矩形**（相对于滚动容器的坐标）：

```cpp
// layout_box_model_object.cc:567-604
PhysicalRect scroll_container_relative_containing_block_rect;
if (sticky_container == scroll_container) {
  scroll_container_relative_containing_block_rect =
      sticky_container->ScrollableOverflowRect();
} else {
  PhysicalRect local_rect = sticky_container->PhysicalPaddingBoxRect();
  scroll_container_relative_containing_block_rect =
      sticky_container->LocalToAncestorRect(local_rect, scroll_container, flags);
}
```

**sticky box 矩形**（元素自身位置）：

```cpp
// layout_box_model_object.cc:611-629
PhysicalRect scroll_container_relative_sticky_box_rect;
{
  const LayoutBox& box = To<LayoutBox>(*this);
  sticky_box_rect = PhysicalRect(box.PhysicalLocation(), box.StitchedSize());
  scroll_container_relative_sticky_box_rect =
      location_container->LocalToAncestorRect(sticky_box_rect, scroll_container, flags);
}
```

**约束矩形**（sticky 元素可移动的范围）：

```cpp
// layout_box_model_object.cc:639-640
const PhysicalRect constraining_rect =
    scroll_container->ComputeStickyConstrainingRect();
```

`ComputeStickyConstrainingRect()` 返回滚动容器的 overflow clip rect 减去 padding：

```cpp
// layout_box.cc:4197-4207
PhysicalRect LayoutBox::ComputeStickyConstrainingRect() const {
  PhysicalRect constraining_rect = OverflowClipRect(PhysicalOffset());
  constraining_rect.Contract(PhysicalBoxStrut(
      PaddingTop(), PaddingRight(), PaddingBottom(), PaddingLeft()));
  return constraining_rect;
}
```

#### ④ 按轴创建 PerAxisData

最后，对每个活跃轴创建一个 `PerAxisData`：

```cpp
// layout_box_model_object.cc:642-698（精简）
auto compute_axis_data = [&](PhysicalAxis axis,
                             const Length& min_length,   // top / left
                             const Length& max_length,   // bottom / right
                             ...) -> PerAxisData* {
  // 只处理被消费的轴
  if (!(axes & scroll_axes)) return nullptr;

  // 解析 inset 值
  std::optional<LayoutUnit> min_inset, max_inset;
  if (!min_length.IsAuto())
    min_inset = MinimumValueForLength(min_length, available_size);
  if (!max_length.IsAuto())
    max_inset = MinimumValueForLength(max_length, available_size);

  // 如果空间不够同时满足两个 inset，减少 end inset
  if (min_inset && max_inset) {
    LayoutUnit free_space = available_size - sticky_box_size - *min_inset - *max_inset;
    if (free_space < LayoutUnit()) {
      *max_inset += free_space;   // top 优先于 bottom
    }
  }

  return MakeGarbageCollected<PerAxisData>(
      axis,
      scroll_container_relative_containing_block_rect,   // 包含块
      scroll_container_relative_sticky_box_rect,          // sticky box
      constraining_rect,                                  // 约束矩形
      location_container, sticky_container, &scroll_container_layer,
      is_fixed_to_view, min_inset, max_inset, ...);
};

return StickyConstraintsData{
    compute_axis_data(PhysicalAxis::kHorizontal,
                      style.Left(), style.Right(), ...),
    compute_axis_data(PhysicalAxis::kVertical,
                      style.Top(), style.Bottom(), ...)};
```

### 3b. 存储到 FragmentData

`SetStickyConstraints()` 把两个轴的数据存到 `FragmentData`：

```cpp
// fragment_data.h:68-82
bool SetStickyConstraints(StickyConstraintsData constraints) {
  x_sticky_constraints = constraints.x_data;
  y_sticky_constraints = constraints.y_data;
  ...
}
```

### 图例总结

```
                    ┌─────────────────────────┐
                    │   constraining_rect     │  ← sticky 可移动范围（clip rect - padding）
                    │   ┌───────────────────┐ │
                    │   │ containing_block   │ │  ← 包含块（"笼子"，不可越出）
                    │   │  ┌─────────────┐   │ │
                    │   │  │ sticky box  │   │ │  ← 元素本身
                    │   │  └─────────────┘   │ │
                    │   └───────────────────┘ │
                    └─────────────────────────┘
       滚动 →  sticky box 向上移动 → 碰到 constraining 边缘粘住 → 到包含块边界为止
```

**要点：** 每个轴一个 `PerAxisData`，存 3 个关键矩形（sticky box / containing block / constraining rect）和 2 个 inset（min/max）。所有矩形都换算到滚动容器坐标系。约束计算完毕存到 `FragmentData`。

---

## 待续：Step 4+

- Step 4：`PerAxisData::ComputeOffset()` — 最核心的数学部分，如何算出最终的 sticky offset
- Step 5：Paint 阶段 — `UpdateStickyTranslation()` 生成 transform 节点
- Step 6：合成器 — `TransformTree::StickyPositionOffset()` 帧级计算

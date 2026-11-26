# Chromium `position: sticky` 实现详解

## 概述

`position: sticky` 是 CSS Positioned Layout Module Level 3 引入的定位模式。元素在滚动容器内如同 `position: relative`，但当滚动越过指定阈值后，元素"粘住"在视口边缘，如同 `position: fixed`——不过只在包含块（containing block）的边界内。

Chromium 的实现跨越多层：CSS 解析 → Layout（约束计算）→ Fragment Tree（传播）→ Paint（生成 transform 节点）→ Compositor（帧级 sticky offset 计算）。

---

## 一、数据结构

### 1.1 Blink 层：`StickyPositionScrollingConstraints`

**文件：** `third_party/blink/renderer/core/page/scrolling/sticky_position_scrolling_constraints.h`

这是 Blink 侧的核心约束结构。

```cpp
struct StickyPositionScrollingConstraints {
  // 两个独立的轴数据 — sticky 本质上是按轴独立的
  PerAxisData* x_data_ = nullptr;  // 水平轴
  PerAxisData* y_data_ = nullptr;  // 垂直轴
};
```

每个 `PerAxisData` 存储（`sticky_position_scrolling_constraints.h:94-200`）：

| 字段 | 含义 |
|------|------|
| `min_inset` / `max_inset` | 距滚动容器边缘的偏移（如 `top: 50px` → `min_inset=50`） |
| `scroll_container_relative_containing_block_range` | 包含块相对于滚动容器的位置和尺寸 |
| `scroll_container_relative_sticky_box_range` | sticky 元素相对于滚动容器的位置和尺寸 |
| `constraining_range` | 约束矩形（通常是滚动容器的 padding box） |
| `location_container` | 坐标计算基准（inline 元素的容器，block 元素的 LocationContainer） |
| `sticky_container` | 包含块 |
| `containing_scroll_container_layer` | 滚动容器的 PaintLayer |
| `is_fixed_to_view` | sticky 元素和滚动容器之间有 `position: fixed` 阻断 |
| `total_sticky_box_sticky_offset` | 缓存：累计 sticky box 偏移（用于嵌套 sticky） |
| `total_containing_block_sticky_offset` | 缓存：累计包含块偏移 |
| `sticky_offset` | 本次计算的实际偏移 |

**关键设计：两条轴相互独立。**`x_data_` 和 `y_data_` 分别对应不同的滚动祖先，这正是单轴滚动容器的基础。

### 1.2 Blink 层：片段树传播 — `SplitAxisItem<LayoutBoxModelObject>`

**文件：** `third_party/blink/renderer/core/layout/split_axis_item.h`

sticky 在 fragment tree 中通过 `SplitAxisItem<LayoutBoxModelObject>` 传播：

```cpp
template <class T>
class SplitAxisItem {
  Member<T> value_;              // sticky 元素的 LayoutBoxModelObject
  PhysicalAxes consumed_axes_;   // 被当前 fragment 消费的轴
  PhysicalAxes pending_axes_;    // 需要继续向上传播的轴
};
```

### 1.3 Compositor 层：`StickyPositionConstraint` 和 `StickyPositionNodeData`

**文件：** `cc/trees/sticky_position_constraint.h`，`cc/trees/property_tree.h:417-442`

```cpp
// cc 层的约束（精简版，只含合成所需信息）
struct StickyPositionConstraint {
  bool is_anchored_left/right/top/bottom;
  float left/right/top/bottom_offset;
  gfx::RectF constraint_box_rect;           // 约束矩形
  gfx::RectF scroll_container_relative_sticky_box_rect;
  gfx::RectF scroll_container_relative_containing_block_rect;
  gfx::Vector2dF pixel_snap_offset;
  ElementId x_scroll_ancestor_element_id;   // 关键：X 轴滚动祖先
  ElementId y_scroll_ancestor_element_id;   // 关键：Y 轴滚动祖先
  ElementId nearest_element_shifting_sticky_box;
  ElementId nearest_element_shifting_containing_block;
};

// Property tree 节点关联数据
struct StickyPositionNodeData {
  int x_scroll_ancestor;              // X 轴 scroll node ID
  int y_scroll_ancestor;              // Y 轴 scroll node ID
  StickyPositionConstraint constraints;
  int nearest_node_shifting_sticky_box;
  int nearest_node_shifting_containing_block;
  gfx::Vector2dF total_sticky_box_sticky_offset;
  gfx::Vector2dF total_containing_block_sticky_offset;
};
```

### 1.4 Paint 层：`StickyTranslation` transform 节点

**文件：** `third_party/blink/renderer/core/paint/object_paint_properties.h:295`

每个 sticky 元素在 paint property tree 中有一个 `StickyTranslation` 变换节点（transform node 类型）。这个节点携带 sticky offset 作为 2D translation。

```cpp
// Property tree 节点结构（逻辑）
Scroll node (滚动容器)
  └── OverflowClip node
       └── Transform node
            └── StickyTranslation node  ← 携带 sticky_constraint
                 └── [子元素的实际内容]
```

---

## 二、完整流程

### Phase 1: CSS 解析与样式计算

`position: sticky` 解析为 `EPosition::kSticky`。相关的偏移属性被解析为 insets：

```
top/right/bottom/left → Length (auto 或具体值)
```

`StickyConstrainedAxes()`（`layout_box_model_object.cc:719-739`）根据 inset 值判断 sticky 在哪些物理轴上活跃：

```cpp
PhysicalAxes LayoutBoxModelObject::StickyConstrainedAxes(const ComputedStyle& style) {
  if (style.GetPosition() != EPosition::kSticky) return kPhysicalAxesNone;
  PhysicalAxes axes = kPhysicalAxesNone;
  if (!style.Top().IsAuto() || !style.Bottom().IsAuto())
    axes |= kPhysicalAxesVertical;
  if (!style.Left().IsAuto() || !style.Right().IsAuto())
    axes |= kPhysicalAxesHorizontal;

  // 单轴滚动容器 flag OFF 时：任一轴活跃则两轴都活跃（向后兼容）
  if (!RuntimeEnabledFeatures::SingleAxisScrollContainersEnabled() && axes)
    axes = kPhysicalAxesBoth;
  return axes;
}
```

---

### Phase 2: Layout — Fragment Tree 传播

Layout 阶段，sticky 元素的信息通过 fragment tree 逐层向上传播。

#### 2.1 FragmentBuilder::PropagateStickyDescendants()

**文件：** `third_party/blink/renderer/core/layout/fragment_builder.cc:131-153`

这是传播的核心。每当一个子 fragment 被添加到父 fragment 时调用：

```cpp
void FragmentBuilder::PropagateStickyDescendants(const PhysicalFragment& child) {
  // 1. 获取当前 fragment 的可滚动轴
  const PhysicalAxes scrollable_axes = GetOverflowScrollAxes();

  // 2. 子 fragment 自己是 sticky — 创建新的 SplitAxisItem
  if (child.HasStickyConstrainedPosition()) {
    const PhysicalAxes axes = LayoutBoxModelObject::StickyConstrainedAxes(child.Style());
    const PhysicalAxes consumed = scrollable_axes & axes;   // 当前容器可消费
    const PhysicalAxes pending = axes ^ consumed;            // 需继续向上
    EnsureStickyDescendants().emplace_back(obj, consumed, pending);
  }

  // 3. 子元素的 propagated sticky descendants — 拆分消费/传播
  for (const auto& item : child.StickyDescendants()) {
    if (auto* pending_obj = item.GetIfPending()) {
      const PhysicalAxes consumed = scrollable_axes & item.PendingAxes();
      const PhysicalAxes pending = item.PendingAxes() ^ consumed;
      EnsureStickyDescendants().emplace_back(pending_obj, consumed, pending);
    }
  }
}
```

**传播逻辑：**
- 普通 block（非滚动容器）：`scrollable_axes = kNone`，所有 sticky 继续向上传播
- 滚动容器（双轴）：`scrollable_axes = kBoth`，全部消费，停止传播
- 单轴滚动容器（如 overflow-y: scroll, overflow-x: clip）：只消费 Y 轴，X 轴继续传播

#### 2.2 GetOverflowScrollAxes()

**文件：** `third_party/blink/renderer/core/layout/fragment_builder.cc:339-353`

```cpp
PhysicalAxes FragmentBuilder::GetOverflowScrollAxes() const {
  if (!node_ || node_.IsInline() || IsFragmentainerBoxType())
    return kPhysicalAxesNone;
  if (const auto* box = DynamicTo<LayoutBox>(GetLayoutObject());
      box && box->IsScrollContainer()) {
    if (const auto* scrollable_area = box->GetScrollableArea())
      return scrollable_area->ScrollableAxes();  // 已是按轴的！
  }
  return kPhysicalAxesNone;
}
```

#### 2.3 PhysicalFragment 访问器

**文件：** `third_party/blink/renderer/core/layout/physical_fragment.h:668-679`

```cpp
// 所有 sticky descendants（split by axis）
const GCedHeapVector<SplitAxisItem<...>>& StickyDescendants() const;

// 被当前 fragment 消费的（consumed != none）
// → ScrollableArea 用它来更新 sticky 约束

// 需要继续向上传播的（pending != none）
// → 父 fragment 的 PropagateStickyDescendants() 读取
```

#### 2.4 存储

**文件：** `physical_fragment.h:121-138`

```cpp
struct PropagatedData {
  Member<const GCedHeapVector<SplitAxisItem<LayoutBoxModelObject>>> sticky_descendants;
  Member<const GCedHeapVector<Member<Element>>> snap_areas;  // ← 这个也要改成 SplitAxisItem!
  // ...
};
```

---

### Phase 3: Post-Layout — 约束计算

Layout 完成后，`ScrollableArea` 为它的每个 sticky descendant 计算约束。

#### 3.1 UpdateAllStickyConstraints()

**文件：** `third_party/blink/renderer/core/paint/paint_layer_scrollable_area.cc:2359-2372`

```cpp
void PaintLayerScrollableArea::UpdateAllStickyConstraints() {
  for (const auto& fragment : GetLayoutBox()->PhysicalFragments()) {
    for (const auto& item : fragment.StickyDescendants()) {
      if (auto* sticky_descendant = item.GetIfConsumed()) {
        // 1. 计算约束矩形
        StickyConstraintsData data =
            sticky_descendant->ComputeStickyPositionConstraints(
                *Layer(), item.ConsumedAxes());
        // 2. 存储约束
        sticky_descendant->SetStickyConstraints(data);
        // 3. 计算当前 scroll position 下的 sticky offset
        sticky_descendant->StickyConstraints().ComputeStickyOffset(
            ScrollPosition(), item.ConsumedAxes());
      }
    }
  }
}
```

#### 3.2 ComputeStickyPositionConstraints()

**文件：** `third_party/blink/renderer/core/layout/layout_box_model_object.cc:528-698`

这是计算约束矩形的核心函数。对每个活跃的物理轴：

1. **找到 sticky 容器（包含块）** — `StickyContainer()`
2. **计算包含块矩形** — 相对于滚动容器的 padding box
3. **计算 sticky box 矩形** — 元素的布局位置
4. **获取约束矩形** — `ComputeStickyConstrainingRect()`，通常是滚动容器的 padding box
5. **计算 inset 值** — 从 `top/right/bottom/left` CSS 属性解析
6. **处理 over-constrained 情况** — `top` 和 `bottom` 冲突时，`top` 优先

```cpp
StickyConstraintsData result{
  x_data: PerAxisData(PhysicalAxis::kHorizontal,
    containing_block_rect, sticky_box_rect, constraining_rect,
    location_container, sticky_container, scroll_container_layer,
    is_fixed_to_view, left_inset, right_inset),
  y_data: PerAxisData(PhysicalAxis::kVertical,
    containing_block_rect, sticky_box_rect, constraining_rect,
    location_container, sticky_container, scroll_container_layer,
    is_fixed_to_view, top_inset, bottom_inset)
};
```

#### 3.3 ComputeStickyOffset()

**文件：** `third_party/blink/renderer/core/page/scrolling/sticky_position_scrolling_constraints.cc:147-157`

按轴独立计算：

```cpp
void ComputeStickyOffset(gfx::PointF scroll_position, PhysicalAxes scroll_axes) {
  if (x_data_ && (scroll_axes & kPhysicalAxesHorizontal))
    x_data_->ComputeOffset(scroll_position.x());
  if (y_data_ && (scroll_axes & kPhysicalAxesVertical))
    y_data_->ComputeOffset(scroll_position.y());
}
```

#### 3.4 PerAxisData::ComputeOffset()

**文件：** `sticky_position_scrolling_constraints.cc:66-145`

核心算法——每个轴的 offset 计算是独立的：

```
1. 取 sticky_box_range（sticky 元素的原始位置）
2. 取 containing_block_range（包含块的范围，即"笼子"）
3. 加上祖先 sticky 偏移（处理嵌套 sticky）
4. 取 content_box_range（约束矩形 + scroll_position）
5. 如果有 max_inset（right/bottom）：
   delta = (content_box.end - inset) - sticky_box.end
   delta = max(0, delta)  （不能反向移动）
   delta = max(available_space, delta)  （不能越出包含块）
   sticky_box += delta
6. 如果有 min_inset（left/top）：
   delta = (content_box.start + inset) - sticky_box.start
   delta = min(0, delta)
   delta = min(available_space, delta)
   sticky_box += delta
7. sticky_offset = sticky_box 的新位置 - 原始位置
8. 更新缓存：total_sticky_box_sticky_offset, total_containing_block_sticky_offset
```

算法遵循 CSS 规范：`top` 优先于 `bottom`（max_inset 先于 min_inset），sticky 元素不能越出其包含块。

---

### Phase 4: Paint — 生成 paint property tree

#### 4.1 UpdateStickyTranslation()

**文件：** `third_party/blink/renderer/core/paint/paint_property_tree_builder.cc:908-1023`

Paint 阶段，每个 sticky 元素在 property tree 中生成一个 `StickyTranslation` 变换节点：

```cpp
void FragmentPaintPropertyTreeBuilder::UpdateStickyTranslation(pixel_snap_offset) {
  // 1. 计算 2D translation = pixel_snap_offset + StickyPositionOffset()
  gfx::Vector2dF translation = rounded(pixel_snap + sticky_position_offset);

  // 2. 创建 TransformPaintPropertyNode::State
  state.transform = MakeTranslation(translation);
  state.direct_compositing_reasons = CompositingReason::kStickyPosition;
  state.compositor_element_id = CompositorElementId(UniqueId(), kStickyTranslation);

  // 3. 如果可以合成（有 scroll ancestor），创建 CompositorStickyConstraint
  if (x_scroll_ancestor_id || y_scroll_ancestor_id) {
    auto constraint = std::make_unique<CompositorStickyConstraint>();
    // 填充所有约束数据：offsets, rects, scroll ancestors, shifting ancestors
    constraint->x_scroll_ancestor_element_id = x_scroll_ancestor_id;
    constraint->y_scroll_ancestor_element_id = y_scroll_ancestor_id;
    state.sticky_constraint = std::move(constraint);
  }
}
```

**关键：`x_scroll_ancestor_element_id` 和 `y_scroll_ancestor_element_id` 是独立的。**单轴滚动容器下，一个 sticky 元素的 X 轴可以粘到容器 A，Y 轴粘到容器 B。

#### 4.2 NeedsStickyTranslation()

**文件：** `paint_property_tree_builder.cc:591`

```cpp
static bool NeedsStickyTranslation(const LayoutObject& object) {
  return object.IsStickyPositioned() &&
         To<LayoutBoxModelObject>(object).StickyConstraints().HasAnyConstraint();
}
```

#### 4.3 Transform tree 层级

StickyTranslation 节点插在元素自身的 transform 和父元素的 transform 之间：

```
[父 Transform]
  └── [父 OverflowClip]
       └── [父 Scroll (如果有)]
            └── ... 
                 └── [StickyTranslation]  ← sticky offset 在这里
                      └── [元素自身 Transform]
                           └── [子内容]
```

---

### Phase 5: Compositor — 帧级 sticky offset

#### 5.1 TransformTree::StickyPositionOffset()

**文件：** `cc/trees/property_tree.cc:477-607`

合成器在每帧按轴独立计算 sticky offset，避免主线程参与：

```cpp
gfx::Vector2dF TransformTree::StickyPositionOffset(const TransformNode& node) {
  StickyPositionNodeData* sticky_data = MutableStickyPositionData(node.id);
  const StickyPositionConstraint& constraint = sticky_data->constraints;

  // 1. 获取 X 轴和 Y 轴的 scroll node（可能是不同的！）
  const ScrollNode* scroll_node_x = ...;
  const ScrollNode* scroll_node_y = ...;

  // 2. 从 transform tree 获取 scroll_position（不是 scroll tree）
  //    这样 sticky 不会"跑在"主线程重绘之前
  gfx::PointF scroll_position;
  if (transform_node_x) scroll_position.set_x(transform_node_x->scroll_offset().x());
  if (transform_node_y) scroll_position.set_y(transform_node_y->scroll_offset().y());

  // 3. 查找祖先 sticky 偏移（处理嵌套 sticky）
  //    - nearest_node_shifting_sticky_box：在 sticky 和包含块之间的祖先
  //    - nearest_node_shifting_containing_block：在包含块和滚动容器之间的祖先

  // 4. 调用 StickyPositionConstraint::StickyPositionOffset()
  //    传入 scroll_position, constraint_box_expansion,
  //         ancestor_sticky_box_offset, ancestor_containing_block_offset
  gfx::Vector2dF sticky_offset = constraint.StickyPositionOffset(...);

  // 5. 缓存累计偏移供后代使用
  sticky_data->total_sticky_box_sticky_offset = ...;
  sticky_data->total_containing_block_sticky_offset = ...;

  return sticky_offset + constraint.pixel_snap_offset;
}
```

#### 5.2 在合成中使用

**文件：** `cc/trees/property_tree.cc:842`

```cpp
// 计算 transform 矩阵时应用 sticky offset
transform.Translate(StickyPositionOffset(*node));
```

---

## 三、关键设计决策

### 3.1 按轴独立（Per-Axis Independence）

sticky 的核心设计是**两条轴独立计算**。`x_data_` 和 `y_data_` 分别存储，`x_scroll_ancestor` 和 `y_scroll_ancestor` 分别指向不同的滚动容器。

这是单轴滚动容器（single-axis scroller）实现的前提——一个 sticky 元素的 X 轴可以粘到外层的 X 轴滚动容器，Y 轴粘到内层的 Y 轴滚动容器。

### 3.2 避免 Layout-Inducing

sticky offset 的计算故意设计为**不触发 layout**。约束矩形（sticky box rect, containing block rect, constraining box rect）在 layout 阶段缓存，scroll 时只做简单的矩形滑动计算，无需重新布局。

### 3.3 嵌套 Sticky 处理

嵌套 sticky 引入了复杂性。内层 sticky 的位置受外层 sticky 的偏移影响。Chromium 通过追踪两种祖先偏移来解决：

- **`total_sticky_box_sticky_offset`**：sticky 元素与其包含块之间的 sticky 祖先的累计偏移（只影响 sticky box）
- **`total_containing_block_sticky_offset`**：包含块与滚动容器之间的 sticky 祖先的累计偏移（同时影响 sticky box 和 containing block）

### 3.4 合成 vs 主线程

当 sticky 元素有自己的 compositing layer 时（`CompositingReason::kStickyPosition`），sticky offset 完全在合成器中计算，主线程不需要参与 scroll 响应。约束数据（`StickyPositionConstraint`）作为 transform node 的 `sticky_constraint` 存储在 property tree 中。

---

## 四、调用链总结

### 从 CSS 到屏幕的完整路径

```
1. CSS 解析
   position: sticky → EPosition::kSticky
   top/right/bottom/left → Length offsets

2. Layout — Fragment Tree 传播
   FragmentBuilder::PropagateStickyDescendants(child)
     → GetOverflowScrollAxes()                     [当前容器的可滚动轴]
     → StickyConstrainedAxes(child.Style())        [sticky 元素的活跃轴]
     → consumed = scrollable_axes & sticky_axes    [被消费的轴]
     → pending = sticky_axes ^ consumed            [继续向上的轴]
     → SplitAxisItem(sticky_obj, consumed, pending)
     → PhysicalFragment::StickyDescendants()

3. Post-Layout — 约束计算
   ScrollableArea::UpdateAllStickyConstraints()
     → fragment.StickyDescendants()
     → item.GetIfConsumed()                        [只处理消费的轴]
     → ComputeStickyPositionConstraints(...)       [计算约束矩形]
     → ComputeStickyOffset(scroll_position, axes)  [计算当前偏移]
       → x_data_->ComputeOffset(scroll.x)          [X 轴独立计算]
       → y_data_->ComputeOffset(scroll.y)          [Y 轴独立计算]
     → SetStickyConstraints(data)                  [存储到 fragment_data]

4. Paint — Property Tree 生成
   FragmentPaintPropertyTreeBuilder::UpdateStickyTranslation()
     → box_model.StickyPositionOffset()             [获取 sticky offset]
     → 创建 TransformPaintPropertyNode (StickyTranslation)
     → 如可合成：创建 CompositorStickyConstraint
         x_scroll_ancestor_element_id ← CompositorStickyScrollAncestorForAxis(X)
         y_scroll_ancestor_element_id ← CompositorStickyScrollAncestorForAxis(Y)

5. Compositor — 帧级更新
   TransformTree::StickyPositionOffset(node)
     → 获取 x/y_scroll_ancestor scroll nodes     [可不同！]
     → 获取当前 scroll_position
     → 获取祖先 sticky 偏移
     → StickyPositionConstraint::StickyPositionOffset()
     → 缓存 total_sticky_box/containing_block offsets
     → property_tree.cc:842: transform.Translate(sticky_offset)
```

## 五、关键文件索引

| 文件 | 内容 |
|------|------|
| `split_axis_item.h` | `SplitAxisItem<T>` 模板 — 按轴拆分的传播数据结构 |
| `layout_box_model_object.cc:719` | `StickyConstrainedAxes()` — 从 CSS 确定活跃轴 |
| `layout_box_model_object.cc:528` | `ComputeStickyPositionConstraints()` — 约束矩形计算 |
| `fragment_builder.cc:131` | `PropagateStickyDescendants()` — **传播核心** |
| `fragment_builder.cc:339` | `GetOverflowScrollAxes()` — 本容器的可滚动轴 |
| `physical_fragment.h:668` | `StickyDescendants()` / `ConsumedStickyDescendants()` |
| `sticky_position_scrolling_constraints.h` | `StickyPositionScrollingConstraints` / `PerAxisData` |
| `sticky_position_scrolling_constraints.cc:66` | `PerAxisData::ComputeOffset()` — 偏移计算核心 |
| `sticky_position_scrolling_constraints.cc:147` | `ComputeStickyOffset()` — 按轴分发 |
| `paint_layer_scrollable_area.cc:2359` | `UpdateAllStickyConstraints()` — 触发点 |
| `paint_layer_scrollable_area.cc:2374` | `EnqueueForStickyUpdateIfNeeded()` — 增量更新入队 |
| `paint_layer_scrollable_area.cc:2385` | `InvalidatePaintForStickyDescendants()` — scroll 时更新 |
| `paint_property_tree_builder.cc:908` | `UpdateStickyTranslation()` — paint transform 节点 |
| `paint_property_tree_builder.cc:591` | `NeedsStickyTranslation()` |
| `sticky_position_constraint.h` | `cc::StickyPositionConstraint` |
| `property_tree.h:417` | `cc::StickyPositionNodeData` |
| `property_tree.cc:477` | `TransformTree::StickyPositionOffset()` — 合成器帧级计算 |

---

## 六、补充细节

### 6.1 CSS 解析：生成代码

`position` 属性是自动生成的（非手写）：

- **生成文件** `out/Default/gen/third_party/blink/renderer/core/css/properties/longhands.cc:125-152`：`ApplyValue` 方法将 `CSSIdentifierValue` 映射到 `blink::EPosition`
- **映射表** `out/Default/gen/.../css_value_id_mappings_generated.h:160-161`：`sticky` → `EPosition::kSticky`
- **快速路径** `css/parser/css_parser_fast_paths.cc:1334`：识别 `kSticky`

### 6.2 SubtreeIsSticky 标记

**文件：** `css/resolver/style_adjuster.cc:1338-1346`

```cpp
// 当节点有 position: sticky 时，设置 SubtreeIsSticky 标记
// 该标记沿 DOM 树向下继承，用于跟踪 sticky 子树以保障 document lifecycle
```

### 6.3 CompuStickyConstrainingRect()

**文件：** `layout/layout_box.cc:4197-4207`

返回 overflow clip rect 减去 padding，为 sticky 元素提供"可移动的舞台"。

### 6.4 Property Tree Manager Blink→CC 桥接

**文件：** `platform/graphics/compositing/property_tree_manager.cc:502-558`

构建 compositor transform tree 时：
- 为带有 `sticky_constraint` 的节点调用 `transform_tree_.EnsureStickyPositionData(id)`
- 将 ElementId 解析为 scroll/transform node 索引
- 追踪 sticky 是否附着到 outer viewport

### 6.5 Viz 序列化

**文件：** `cc/mojo_embedder/viz_layer_context.cc:431-531`

`SerializeStickyPositionData()` 将 `StickyPositionNodeData` 序列化为 `viz::mojom::StickyPositionNodeData`，传递给 display compositor。

### 6.6 Scroll 触发 sticky 更新的完整链路

```
Scroll 事件
  → PaintLayerScrollableArea::InvalidatePaintForScrollOffsetChange()  [line 568]
    → InvalidatePaintForStickyDescendants()                            [line 2385]
      → 遍历所有 consumed sticky descendants
      → ComputeStickyOffset(scroll_position, axes)                    [按轴计算]
      → SetNeedsPaintPropertyUpdate()                                 [触发重绘]
```

当 layout 发生变化后：
```
PerformPostLayoutTasks()
  → ExecutePendingStickyUpdates()                    [local_frame_view.cc:1912]
    → UpdateAllStickyConstraints()                   [每个待更新的 scrollable area]
      → ComputeStickyPositionConstraints()           [重新计算约束矩形]
      → ComputeStickyOffset()                        [按当前 scroll 计算偏移]
```

---

## 七、与 scroll-snap per-axis 的关系

sticky 的 `SplitAxisItem<Element>` 传播模式是 snap per-axis 改动的直接参考。两者的关键相似点：

| 概念 | Sticky | Snap (待改) |
|------|--------|------------|
| 传播数据结构 | `SplitAxisItem<LayoutBoxModelObject>` | `SplitAxisItem<Element>` |
| 创建时机 | `PropagateStickyDescendants()` | `PropagateSnapAreas()` |
| 消费轴判定 | `GetOverflowScrollAxes() & sticky_axes` | `GetOverflowScrollAxes() & snap_axes` |
| 消费端 | `UpdateAllStickyConstraints()` | `UpdateSnapContainerData()` |
| 按轴独立 | x/y scroll ancestor 不同 | X/Y snap 容器不同 |

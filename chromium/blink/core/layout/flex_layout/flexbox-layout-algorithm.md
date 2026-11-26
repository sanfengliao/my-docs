# Chromium CSS Flexbox 布局算法完整解析

> 基于 Chromium 源码 (`33d413303fc97`)，对 Flexbox 布局算法的完整实现分析。

---

## 目录

1. [算法总体架构](#1-算法总体架构)
2. [核心数据结构](#2-核心数据结构)
3. [Phase 1: ConstructAndAppendFlexItems — 构建 FlexItem](#3-phase-1-constructandappendflexitems--构建-flexitem)
   - [3.1 解析 flex-basis → base_content_size](#31-解析-flex-basis--base_content_size)
   - [3.2 计算自动最小尺寸](#32-计算自动最小尺寸)
   - [3.3 计算 main_axis_min_max_sizes](#33-计算-main_axis_min_max_sizes)
   - [3.4 hypothetical_content_size：首次钳制](#34-hypothetical_content_size首次钳制)
   - [3.5 BlockSizeFunc 的妙用](#35-blocksizefunc-的妙用)
4. [Phase 2: BreakFlexItemsIntoLines — 换行](#4-phase-2-breakflexitemsintolines--换行)
5. [Phase 3: LineFlexer — 弹性长度伸缩](#5-phase-3-lineflexer--弹性长度伸缩)
   - [5.1 模式判断：Grow vs Shrink](#51-模式判断grow-vs-shrink)
   - [5.2 初始化冻结](#52-初始化冻结)
   - [5.3 ResolveFlexibleLengths 迭代](#53-resolveflexiblelengths-迭代)
   - [5.4 完整收缩示例](#54-完整收缩示例)
6. [Phase 4: 确定行交叉轴尺寸](#6-phase-4-确定行交叉轴尺寸)
7. [Phase 5: GiveItemsFinalPositionAndSize — 最终定位与布局](#7-phase-5-giveitemsfinalpositionandsize--最终定位与布局)
   - [7.1 交叉轴空间分配](#71-交叉轴空间分配)
   - [7.2 主轴内容分布与 Auto Margin](#72-主轴内容分布与-auto-margin)
   - [7.3 逐个 item 最终布局与对齐](#73-逐个-item-最终布局与对齐)
8. [分片（Fragmentation）支持](#8-分片fragmentation支持)
9. [Intrinsic Size 计算](#9-intrinsic-size-计算)
10. [完整流程图](#10-完整流程图)

---

## 1. 算法总体架构

Flex 布局算法入口为 `FlexLayoutAlgorithm::Layout()` → `LayoutInternal()`，整个流程分为多个阶段：

```cpp
// flex_layout_algorithm.cc:1233-1395
const LayoutResult* FlexLayoutAlgorithm::LayoutInternal() {
  // Phase 1-3: 构建 FlexItem, 换行, 伸缩分配
  PlaceFlexItems(Phase::kLayout, &flex_lines, &oof_children,
                 &total_intrinsic_block_size);

  // Phase 4: 计算容器 block-size
  total_block_size_ = ComputeBlockSizeForFragment(...);

  // Phase 5: 应用 reverse，最终定位与布局
  ApplyReversals(&flex_lines);
  GiveItemsFinalPositionAndSize(&flex_lines, ...);

  // Phase 6: 分片支持（如果有分页/分栏）
  if (InvolvedInBlockFragmentation(container_builder_)) {
    GiveItemsFinalPositionAndSizeForFragmentation(...);
  }

  // 后处理: OOF 元素、baseline、break token 等
  ...
}
```

---

## 2. 核心数据结构

### FlexItem

Flex 算法围绕 `FlexItem` 进行。每个 flex 子项在算法中被抽象为以下关键尺寸字段：

```cpp
// flex_item.h
struct FlexItem {
  // ❶ flex-basis 解析后的原始基准尺寸（不含 border/padding）
  LayoutUnit base_content_size;

  // ❷ = clamp(base_content_size, min, max)，首次 min/max 钳制
  LayoutUnit hypothetical_content_size;

  // ❸ 主轴方向的 min/max 约束（不含 border/padding）
  MinMaxSizes main_axis_min_max_sizes;

  // ❹ LineFlexer 迭代输出的最终 content 尺寸
  LayoutUnit flexed_content_size;

  // 伸缩属性
  float flex_grow;
  float flex_shrink;
  ItemPosition alignment;

  // LineFlexer 内部状态
  double free_space_fraction;    // 分配权重（每轮 FreezeItems 重算）
  FlexerState state;             // kNone / kMinViolation / kMaxViolation / kFrozen
  ...
};
```

### FlexLine

```cpp
// flex_line.h
struct FlexLine {
  Vector<wtf_size_t> item_indices;         // 该行的 flex item 索引
  LayoutUnit main_axis_free_space;         // 主轴剩余自由空间
  LayoutUnit line_cross_size;              // 该行的交叉轴尺寸
  LayoutUnit major_baseline;               // major baseline group 最大 ascent
  LayoutUnit minor_baseline;               // minor baseline group 最大 ascent
  unsigned main_axis_auto_margin_count;    // 该行 auto margin 数量
  LayoutUnit cross_axis_offset;            // 该行的交叉轴偏移
  ...
};
```

---

## 3. Phase 1: ConstructAndAppendFlexItems — 构建 FlexItem

`ConstructAndAppendFlexItems`（line 806）遍历所有 flex 子项，对每个子项执行以下计算。这是整个算法最复杂的部分，确定了后续伸缩所需的全部参数。

### 3.1 解析 flex-basis → base_content_size

```cpp
// flex_layout_algorithm.cc:989-1029, 简化逻辑
const LayoutUnit base_border_size = ([&]() {
  if (flex-basis is not auto) {
    // 直接用 flex-basis 的值解析
    return resolve(flex-basis);               // 路径 A
  }

  // flex-basis: auto → 回退到主轴的 width/height
  const Length& main_size = is_horizontal_flow_ ? Width() : Height();

  // 解析 width/height, 若为 auto → 用 max-content 作为 fallback
  // (webkit-box 特殊情况用 fit-content)
  return resolve(main_size, fallback: Length::MaxContent());  // 路径 B
})();

base_content_size = base_border_size
                  - main_axis_border_padding    // 减去 border+padding
                  + scrollbar_width;            // + scrollbar（content 不含 border/padding，但含 scrollbar）
```

这里调用 `ResolveMainInlineLength` / `ResolveMainBlockLength`，两者的 length resolver 可以处理 `calc-size()`、百分比等。

### 3.2 计算自动最小尺寸

详见前文 [flexbox-auto-min-size.md](./flexbox-auto-min-size.md)。核心：

```cpp
if (ShouldApplyAutoMinSize(child)) {
  specified_size_suggestion = resolve(Width/Height);  // auto → Max()
  content_size_suggestion  = min_content_size;         // min-content
  auto_min_size = min(specified, content);
  auto_min_length = Length::Fixed(auto_min_size);
}
```

四个条件必须全部满足才应用：

| # | 条件 | 代码 |
|---|------|------|
| 1 | 不是 `-webkit-box` | `is_webkit_box_ == false` |
| 2 | 没有 size containment | `!child.ShouldApplySizeContainment()` |
| 3 | 主轴 overflow = visible | `!IsOverflowValueScrollable{XY}()` |
| 4 | min 属性 = auto | `min.HasAuto()` |

### 3.3 计算 main_axis_min_max_sizes

```cpp
// flex_layout_algorithm.cc:1149-1161
MinMaxSizes min_max_sizes_in_main_axis_direction =
    is_main_axis_inline_axis
        ? ComputeMinMaxInlineSizes(
              flex_basis_space, child, border_padding,
              base::OptionalToPtr(auto_min_length),   // ← 自动 min-size，替换 min:auto
              MinMaxSizesFunc, TransferredSizesMode::kIgnore)
        : ComputeMinMaxBlockSizes(
              flex_basis_space, child, border_padding,
              base::OptionalToPtr(auto_min_length), BlockSizeFunc);

// 减去 border+padding → content-only 的 min/max
min_max_sizes_in_main_axis_direction -= main_axis_border_padding;
```

`ComputeMinMaxInlineSizes` / `ComputeMinMaxBlockSizes` 将以下来源统一解析为一个 `MinMaxSizes`：

```
min_size = max(
    min(style.minWidth, auto_min_length),      ← 显式 min 与自动 min 取小
    transferred_min_from_aspect_ratio           ← css-sizing-4
)

max_size = min(
    style.maxWidth,
    transferred_max_from_aspect_ratio
)

// 相互钳制确保有效
min_size = min(min_size, max_size)
max_size = max(max_size, min_size)
```

### 3.4 hypothetical_content_size：首次钳制

```cpp
// flex_item.h:47-48
hypothetical_content_size(
    main_axis_min_max_sizes.ClampSizeToMinAndMax(base_content_size))
```

规范中的 **hypothetical main size** = hypothetical_content_size + border + padding。这一步确保了即使 flex item 不需要收缩/伸展，min/max 也已被尊重。

### 3.5 BlockSizeFunc 的妙用

`BlockSizeFunc`（line 891）是一个 lazy-computation lambda，用于在 `main_axis_is_block`（column layout）时获取 block direction 的尺寸：

```
BlockSizeFunc(type):
  ├─ 替换元素 → ComputeReplacedSize(ignoreBlockLengths).block_size
  │    (忽略 height 声明, 取内容固有尺寸)
  │
  ├─ 非替换 + aspect-ratio + type=kContent
  │   → BlockSizeFromAspectRatio(inline_size)
  │   (通过 aspect-ratio 将 inline size 转为 block size)
  │
  ├─ 尝试避免 layout → CalculateIntrinsicBlockSizeIgnoringChildren()
  │   (size containment 或默认 block-size 的情况)
  │
  ├─ 实际 layout → child.Layout(child_space)
  │   → layout_result->IntrinsicBlockSize()
  │
  └─ aspect-ratio 有 → clamp by transferred min/max
      → min_max.ClampSizeToMinAndMax(intrinsic_size)
```

`BlockSizeFunc` 被多次调用（content_size_suggestion 计算 + min/max 计算），但 `layout_result` 是共享的——第一次需要 layout 时执行，后续复用结果，避免重复 Layout。

---

## 4. Phase 2: BreakFlexItemsIntoLines — 换行

```cpp
// flex_layout_algorithm.cc:1406-1408
const FlexLineBreakerResult result = BreakFlexItemsIntoLines(
    base::span(flex_items_), line_break_size, gap_between_items_,
    is_multi_line_, balance_min_line_count_);
```

**单行模式** (`flex-wrap: nowrap`)：所有 item 放入一行，直接返回。

**多行模式** (`flex-wrap: wrap / wrap-reverse`)：使用 **Knuth-Plass 换行算法**的变种（`flex_line_breaker.cc`），以 `hypothetical main size` 为每项宽度，寻找最优断行点。

该算法的核心公式：

> Score(end) = min_i ( Score(i) + line_penalty(i, end) )
>
> line_penalty = (free_space_on_line)²</blockquote>

换行器会为每一行返回：
- `line.count`：该行的 item 数量
- `line.sum_hypothetical_main_size`：该行的 hypothetical_main_size 总和

---

## 5. Phase 3: LineFlexer — 弹性长度伸缩

`LineFlexer`（`line_flexer.cc`）实现了 [规范 §9.7 Resolving Flexible Lengths](https://www.w3.org/TR/css-flexbox-1/#resolve-flexible-lengths)。对每一行独立运行。

```cpp
// line_flexer.h
void Run() {
  while (ResolveFlexibleLengths()) {
    continue;  // 迭代直到所有 item 收敛（无 violation）
  }
}
```

### 5.1 模式判断：Grow vs Shrink

```cpp
// line_flexer.cc:16-17
mode_ = sum_hypothetical_main_size < main_axis_inner_size ? kGrow : kShrink;
```

| 条件 | 模式 | 行为 |
|------|------|------|
| Σ hypothetical < 容器主轴尺寸 | `kGrow` | 按 `flex-grow` 分配多余空间 |
| Σ hypothetical ≥ 容器主轴尺寸 | `kShrink` | 按 `flex-shrink` 回收不足空间 |

### 5.2 初始化冻结

```cpp
// line_flexer.cc:28-38
FreezeItems([mode](const FlexItem& item) {
  float flex_factor = (mode == kGrow) ? item.flex_grow : item.flex_shrink;

  // 冻结 flex factor = 0 的
  if (flex_factor == 0.f) return true;

  // 冻结已经被 min/max 限制住的
  return mode == kGrow
             ? base > hypothetical     // max-violation: 已经大到 max 了
             : base < hypothetical;    // min-violation: 已经小到 min 了
});
```

`FreezeItems` 同时计算：

```cpp
// 每个未冻结 item 的分配权重
if (mode_ == kGrow) {
  item.free_space_fraction = flex_grow / total_flex_factor_;         // grow 权重
} else {
  item.free_space_fraction = (flex_shrink * base_size)                 // shrink 权重
                            / Σ(flex_shrink * base_size);             //   (带权)
}
```

Shrink 模式使用权重的理由：规范要求 `flex-shrink` 的收缩量与 item 大小成正比——大 item 按比例多缩。

### 5.3 ResolveFlexibleLengths 迭代

```cpp
// line_flexer.cc:139-169
for (auto& item : base::Reversed(line_items_)) {  // 反向遍历
  if (item.state == kFrozen) continue;

  // 按权重分配自由空间
  extra_size = (fraction == 1.0)
      ? free_space_                              // 最后一项拿全部剩余
      : LayoutUnit::FromDoubleRound(
            free_space_ * item.free_space_fraction);

  free_space_ -= extra_size;

  // 尝试新尺寸 = 基准 + 分配量
  item_size = item.base_content_size + extra_size;

  // ★★★ min/max 钳制 ★★★
  adjusted = item.main_axis_min_max_sizes.ClampSizeToMinAndMax(item_size);
  item.flexed_content_size = adjusted;

  // 检测 violation
  violation = adjusted - item_size;
  if (violation) {
    item.state = (violation < 0) ? kMaxViolation : kMinViolation;
  }
}
```

**为什么反向遍历？** 避免浮点误差累积。三个 item 各拿 `1/3 * 100px` 会产生 `33.33 → 33.33 → 33.34` 的舍入误差。反向遍历确保最后一项拿全部剩余的整数像素。

**Violation 处理**：

```cpp
if (total_violation) {
  // 冻结合并（同方向 violation 的 item）
  FreezeItems([state](item) { return item.state == state; });
  return true;  // 重算 free_space, 继续循环
}
return false;   // 收敛
```

### 5.4 完整收缩示例

```
容器宽度: 300px, flex-basis: 150px, flex-shrink: 1
Item A: min=0      Item B: min=80     Item C: min=120

初始: A=150, B=150, C=150  (Σ = 450, 需缩 150)

▸ 迭代 1: (free_space = 300, 每个需缩 50)
  A: 150-50=100, min=0   → 100  ✓
  B: 150-50=100, min=80  → 100  ✓
  C: 150-50=100, min=120 → 120  ← MIN VIOLATION → 冻结 C
  剩余 free_space = 300-100-100-120 = -20

▸ 迭代 2: (free_space = 300, A/B 各缩 10)
  A: 100-10=90, min=0  → 90  ✓
  B: 100-10=90, min=80 → 90  ✓
  无 violation → 收敛 ✓

最终: A=90, B=90, C=120
```

没有 min 保护的 A 被压到 90px，有 `min=80` 的 B 和 `min=120` 的 C 被各自保护。这展示了 **min-width/min-height 如何在整个算法中直接影响最终结果**。

---

## 6. Phase 4: 确定行交叉轴尺寸

LineFlexer 完成后，`PlaceFlexItems` 继续对每行中的每个 item 确定其交叉轴尺寸（line 1474-1559）。

对于有 `definite_line_cross_size` 的单行 flexbox，跳过计算直接用容器交叉轴尺寸。

否则，对每个 item：
- **替换元素** → `ComputeReplacedSize()`
- **主轴 = block 轴时** → `ComputeInlineSizeForFragment()`
- **主轴 = inline 轴时** → 需要实际 `Layout()` 获取 block size

Baseline 对齐还要计算 ascent/descent：
```cpp
// line 1541-1556
const LayoutUnit ascent = layout_result
    ? BaselineAscent(item, fragment)
    : SynthesizedBaselineAscent(item, cross_axis_size);
const LayoutUnit descent = cross_axis_margin_size - ascent;
max_major_ascent = std::max(max_major_ascent, ascent);
max_major_descent = std::max(max_major_descent, descent);
```

行的 cross size = 该行所有 item 的 `cross_axis_margin_size`（含 margin）的最大值。

---

## 7. Phase 5: GiveItemsFinalPositionAndSize — 最终定位与布局

### 7.1 交叉轴空间分配

```cpp
// flex_layout_algorithm.cc:1724-1762
cross_axis_free_space = container_cross_size - Σ(line_cross_size) - gaps;

if (!is_multi_line_) {
  // 单行: line_cross_size = 容器 cross_size（占满）
  line_cross_size = cross_axis_content_size;
} else if (free_space >= 0 && align_content == stretch) {
  // 多行 + stretch: 将多余空间均分给每行
  LayoutUnitDiffuser extra(cross_axis_free_space, num_lines);
  for (line : lines) line.line_cross_size += extra.Next();
}

// 计算 content-distribution 空间 (space-between, space-around 等)
space_between_lines = ContentDistributionSpace(align_content, free_space, num_lines);
```

对于 `stretch` 行为，使用 `LayoutUnitDiffuser` 无偏地扩散像素。

### 7.2 主轴内容分布与 Auto Margin

```cpp
// flex_layout_algorithm.cc:1796-1819
// 如果该行有 auto margin 且有正 free space → 不分布 justify-content，全给 auto margin
if (flex_line.main_axis_auto_margin_count && free_space > 0) {
  main_axis_free_space = 0;                               // justify-content 不生效
  main_axis_auto_margin = LayoutUnitDiffuser(              // 平均分给每个 auto margin
      flex_line.main_axis_free_space, auto_margin_count);
}

space_between_items = ContentDistributionSpace(
    justify_content, main_axis_free_space, line_items_size);
```

### 7.3 逐个 item 最终布局与对齐

```cpp
// flex_layout_algorithm.cc:1830-2018
for (item_index in line.item_indices) {
  const FlexItem& item = flex_items_[item_index];

  // ★ 用 flexed_content_size 构建最终的 child_space
  const ConstraintSpace child_space = BuildSpaceForLayout(
      item.block_node, item.alignment,
      is_initial_block_size_indefinite,
      override_inline_size: nullopt,
      main_axis_final_size: item.FlexedBorderBoxSize(),  // flexed + border+padding
      line_cross_size: flex_line.line_cross_size);

  // ★ 实际布局子元素
  const LayoutResult* layout_result = item.block_node.Layout(child_space);

  // 交叉轴对齐: center, flex-start, flex-end, stretch, baseline
  cross_axis_offset = AlignItem(item, cross_axis_space, line, fragment);
  // 主轴对齐: 按 justify-content 分布 + auto margin
  main_axis_offset += margin + space_between_items + gap + flexed_border_box_size;

  container_builder_.AddResult(*layout_result, offset, margins);
}
```

交叉轴对齐的精妙之处：

```cpp
// flex_layout_algorithm.cc:1923-1961
const LayoutUnit cross_axis_offset = [&]() {
  // safe alignment: 负空间钳制为 0，防止溢出
  const LayoutUnit space =
      is_safe ? cross_axis_space.ClampNegativeToZero() : cross_axis_space;

  switch (item.alignment) {
    case kCenter:       return space / 2;
    case kFlexStart:    return 0;
    case kFlexEnd:      return space;
    case kStretch:      return is_wrap_reverse ? space : 0;
    case kBaseline:     return max_ascent - item_ascent;
    case kLastBaseline: return space - (max_ascent - item_ascent);
  }
}() + line_cross_axis_offset + margin.CrossStart();
```

---

## 8. 分片（Fragmentation）支持

当 flex 容器跨页/跨列时，进入 `GiveItemsFinalPositionAndSizeForFragmentation`（line 2041）。核心机制：

1. **FlexBreakTokenData**：存储在 break token 中，包含所有 lines 和 items 的状态
2. **逐片段推进**：`FlexItemIterator` 遍历 lines 和 items，`ConsumeRemainingFragmentainerSpace` 消费分片器剩余空间
3. **行间断点**：`BreakBeforeRowIfNeeded` / `MovePastRowBreakPoint` 处理行级别的断页
4. **列断点信息**：`FlexColumnBreakInfo` 跟踪各列的断页进度

每个 item 的 `total_remaining_block_size` 随着分片推进递减：
```cpp
// flex_line.h:56
LayoutUnit total_remaining_block_size;
// 最初 = item 的总 block size
// 随着 fragmentation 递减；变负表示 item 因 fragmentation 而扩展
```

---

## 9. Intrinsic Size 计算

Flex 容器自身的 intrinsic inline size 通过 `ComputeMinMaxSizes`（line 2934）和 `ComputeMinMaxSizeOfRowContainer`（line 2808）计算。

对于 **column-wrap** flexbox，这是最复杂的场景，因为它需要知道"理想"的 column 数量。实现在 `Phase::kColumnWrapIntrinsicSize` 阶段：

```cpp
// flex_layout_algorithm.cc:830-841 (在 ConstructAndAppendFlexItems 中)
if (phase == Phase::kColumnWrapIntrinsicSize) {
  // 计算每个子项的 max-content contribution
  // 用于确定列数，进而确定容器的 intrinsic inline size
  ComputeMinAndMaxContentContribution(parent_style, child, space);
}
```

---

## 10. 完整流程图

```
                         LayoutInternal()
                              │
                              ▼
              ┌───────────────────────────────────┐
              │     PlaceFlexItems()               │
              │                                    │
              │  ┌──────────────────────────────┐  │
              │  │ ConstructAndAppendFlexItems() │  │ ← 构建 FlexItem
              │  │                               │  │
              │  │ for each child:               │  │
              │  │   ├ flex-basis → base_size    │  │
              │  │   ├ ShouldApplyAutoMinSize?   │  │
              │  │   │   ├ YES → compute (3.2)   │  │
              │  │   │   └ NO  → nullptr         │  │
              │  │   ├ ComputeMinMax{Inline/Block}Sizes │
              │  │   │   → main_axis_min_max     │  │
              │  │   ├ hypothetical =            │  │
              │  │   │   clamp(base, min, max)   │  │
              │  │   └ flex_items_.push(...)     │  │
              │  └──────────────────────────────┘  │
              │                │                    │
              │                ▼                    │
              │  ┌──────────────────────────────┐  │
              │  │ BreakFlexItemsIntoLines()     │  │ ← Knuth-Plass 换行
              │  │                               │  │
              │  │ 使用 hypothetical_main_size   │  │
              │  │ → 决定每行的 items            │  │
              │  └──────────────────────────────┘  │
              │                │                    │
              │                ▼                    │
              │  ┌──────────────────────────────┐  │
              │  │ for each flex line:           │  │
              │  │   LineFlexer::Run()            │  │ ← flex-grow/shrink
              │  │   │                            │  │
              │  │   │ while ResolveFlexibleLengths():│
              │  │   │   ├ dist free_space        │  │
              │  │   │   ├ clamp(③) → violation?  │  │
              │  │   │   └ freeze + re-loop       │  │
              │  │   │                            │  │
              │  │   → flexed_content_size ④      │  │
              │  │                                │  │
              │  │   ├ 计算 items cross size     │  │
              │  │   └ 确定 line_cross_size       │  │
              │  └──────────────────────────────┘  │
              └───────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────────────┐
              │ ApplyReversals()                   │ ← row-rev / wrap-rev
              └───────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────────────┐
              │ GiveItemsFinalPositionAndSize()     │ ← 最终布局
              │                                    │
              │  ├ align-content 分配行空间        │
              │  ├ justify-content 分配主轴空间    │
              │  │                                  │
              │  │ for each item:                   │
              │  │   ├ BuildSpaceForLayout(         │
              │  │   │   flexed_border_box_size)    │
              │  │   ├ child.Layout(space)          │ ← 真正 Layout!
              │  │   ├ 交叉轴对齐 offset            │
              │  │   ├ 主轴 auto margin             │
              │  │   └ AddResult(offset, margins)   │
              │  └──────────────────────────────────
              └───────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────────────┐
              │ 分片处理 (if needed)                │
              │  ├ FlexItemIterator                │
              │  ├ ConsumeFragmentainerSpace        │
              │  └ BreakTokenData                    │
              └───────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────────────┐
              │ 后处理                              │
              │  ├ OOF 元素布局                    │
              │  ├ baseline propagation            │
              │  ├ break token 写入                │
              │  └ gap decoration                  │
              └───────────────────────────────────┘
                              │
                              ▼
                     container_builder_.ToBoxFragment()
```

### 尺寸流转总结

```
CSS Properties          Intermediate Sizes         Final
───────────────         ─────────────────         ─────
flex-basis ──────→ base_content_size ① ──┐
                                         │
min-width/height ──────────┐             │
  (+ auto-min-size)        │             │
max-width/height ──────┤   │             │
aspect-ratio transfer ─┤   │             │
                         ▼   ▼             ▼
                main_axis_min_max ③  hypothetical ②
                         │                │
                         │         LineFlexer (clamp + distribute)
                         │                │
                         └── clamp ────→ flexed_content_size ④
                                                  │
                                     BuildSpaceForLayout()
                                                  │
                                     child.Layout() → 最终 fragment
```

---

> **相关规范**：[CSS Flexbox Level 1](https://www.w3.org/TR/css-flexbox-1/) | [CSS Sizing Level 4](https://drafts.csswg.org/css-sizing-4/) | [CSS Break Level 3](https://www.w3.org/TR/css-break-3/)

> **源码版本**：Chromium `33d413303fc97`
>
> **主要文件**：
> - `third_party/blink/renderer/core/layout/flex/flex_layout_algorithm.cc` — 主算法
> - `third_party/blink/renderer/core/layout/flex/line_flexer.cc` — 伸缩算法
> - `third_party/blink/renderer/core/layout/flex/flex_item.h` — FlexItem 数据结构
> - `third_party/blink/renderer/core/layout/flex/flex_line.h` — FlexLine 数据结构
> - `third_party/blink/renderer/core/layout/flex/flex_line_breaker.cc` — Knuth-Plass 换行
> - `third_party/blink/renderer/core/layout/length_utils.cc` — min/max 长度解析

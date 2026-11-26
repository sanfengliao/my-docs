# Chromium 渲染管线（五）：Compositing 阶段：从 PaintArtifact 到 cc::Layer

> 系列文章：以一个三级嵌套 div 为例，追踪它从 DOM 到像素的完整旅程。
> 上一篇：[Paint 阶段，显示项的诞生](./paint.md)
>
> 本系列基于 2026-07 的 Chromium checkout。文中只保留文件路径、不标注行号，源码在持续迭代，行号会漂移，文件与函数名才是稳定的锚点。

## 从 PaintArtifact 到合成层

Paint 阶段结束时我们有了 PaintArtifact：三条显示项、一个 paint chunk、以及构建好的属性树。但这些只有 Blink 主线程看得懂，合成器（cc）要的是一组 `cc::Layer` + 一套 cc 属性树。把两者接起来的架构叫 CAP（Compositing After Paint），入口是 `PaintArtifactCompositor::Update`。

对于这个例子，需要先回答一个问题：

> 这三层 div 会不会各自拥有自己的合成层？

答案是不会。静态的 `transform: translate(50px)` 和 `opacity: 0.5` 都不构成 direct compositing reason（只有 `will-change`、动画、3D transform 才算），于是：

- 三条显示项所在的那个 chunk 被合并进主内容层（一个 `cc::PictureLayer`）；
- `translate(50px)` 和 `opacity: 0.5` 被烘进显示列表，光栅时由 Skia 执行；
- 变换可以在光栅时执行，也可以交给独立的层在合成时处理。这种负担转移称为 burden transfer。

三级嵌套例子中的 div 共用外层的 transform / effect，属性状态相同，整个页面只有一个 chunk，无法展示 `Layerizer` 的合并循环。第 3 节因此改用一个多 chunk 的例子，内容转换和属性树部分仍沿用三级嵌套例子。

一次 `Update` 分三个阶段：

```
PaintArtifact
   ↓
【阶段 1】Layerize                 决定哪些 chunk 合并/独立 → PendingLayers
   ↓ DecompositeTransforms         把 2D 平移拆进 layer offset
【阶段 2】UpdateCompositedLayer     每个 PendingLayer → cc::Layer + cc::DisplayItemList
【阶段 3】PropertyTreeManager       建 cc 属性树节点，把 index 写回 layer
   ↓
cc::Layer 树 + cc::PropertyTrees
```

## 一、生命周期入口

Paint 完成后（`kPaintClean`），`LocalFrameView::PushPaintArtifactToCompositor`（`local_frame_view.cc`）把 PaintArtifact 交给合成器：

```cpp
  paint_artifact_compositor_->Update(
      paint_controller_persistent_data_->GetPaintArtifact(),
      viewport_properties, scroll_translation_nodes,
      std::move(view_transition_requests));
```

`PaintArtifactCompositor` 的职责（`platform/graphics/compositing/README.md`）：

> Inputs: `PaintArtifact`；Outputs: List of `cc::Layer` objects and `cc::PropertyTree`'s.

`Update` 的主体（`paint_artifact_compositor.cc`）顺序就是三个阶段：

```cpp
  // ① 分层决策
  pending_layers_ = Layerizer(*this, artifact, old_size).Layerize();
  // ①.5 把可拆的 2D 平移拆进 layer offset
  PendingLayer::DecompositeTransforms(pending_layers_);

  LayerListBuilder layer_list_builder;
  PropertyTreeManager property_tree_manager(...);

  for (wtf_size_t i = 0; i < pending_layers_.size(); i++) {
    ...
    pending_layer.UpdateCompositedLayer(*old_pending_layer, property_state_for_paint, ...); // ②
    int transform_id = property_tree_manager.EnsureCompositorTransformNode(transform);       // ③
    int effect_id    = property_tree_manager.SwitchToEffectNodeWithSynthesizedClip(...);     // ③
    int clip_id      = property_tree_manager.EnsureCompositorClipNode(clip);                 // ③
    layer.SetTransformTreeIndex(transform_id);
    layer.SetClipTreeIndex(clip_id);
    layer.SetEffectTreeIndex(effect_id);
    layer_list_builder.Add(&layer);
  }
  property_tree_manager.Finalize();
  root_layer_->SetChildLayerList(std::move(layers));
```

`old_pending_layer_matcher` 在主循环之外负责跨帧匹配：它根据 chunk 组成寻找上一帧对应的 PendingLayer，复用其中的 `cc::Layer` 和 `cc_display_item_list_`。内容未变时，后续流程便有机会跳过重新录制。

## 二、合成层的含义

先明确本文中“合成层”的含义。

合成层 = 一个独立的 `cc::Layer`（普通内容对应 `cc::PictureLayer`）。一个层在任何时候都同时意味着三件事：

1. 它是光栅化的单位，它光栅化成自己的一张纹理；
2. 它的 transform / clip / opacity 存在 cc 属性树里，层自身记录三个 index（`transform_tree_index` / `clip_tree_index` / `effect_tree_index`）；
3. viz 拿这张纹理 + 属性树节点做合成。

所以"div 不会有自己的合成层"的准确含义是：它的内容被合并进最近的内容层（通常是根内容层），和兄弟共用一张纹理；它的变换和透明度没有了自己的存放位置，而是被"烘"进那张共享纹理。

两种分层方式在属性变化时的开销不同：

| | 有自己的层 | 没有自己的层（合并） |
|---|---|---|
| 内容光栅化到 | 自己的纹理 | 与兄弟共用的纹理 |
| `transform` / `opacity` 存在哪 | cc 属性树的 `TransformNode` / `EffectNode` | 显示列表里的画布变换 op / `SaveLayerAlphaOp` |
| 改 transform 时 | 合成器线程改一个矩阵，不重绘、不重栅 | 必须重录显示列表 + 重新光栅化共享纹理 |
| 触发条件 | 有 direct compositing reason | 静态 2D `translate` / 静态 `opacity` 不算 |

独立的层需要额外的纹理内存和带宽，但可以把 transform 更新的负担从光栅阶段转移到合成阶段。这就是这里所说的 burden transfer。

### 一个对照例子

下面比较同一个元素是否设置 `will-change` 时的结果：

```html
<!-- A：静态 transform -->
<div style="width:60px;height:60px;background:blue;transform:translate(40px,0)"></div>

<!-- B：加了 will-change -->
<div style="width:60px;height:60px;background:blue;will-change:transform;transform:translate(40px,0)"></div>
```

两者在 CAP 阶段的产物完全不同：

```
A（无自己的层）
  PendingLayers: [ 根内容层 ]                 ← 只此一层
  显示列表（根层）: [ ..., TranslateOp(40,0), DrawRecordOp(蓝块), ... ]
  cc 属性树: 蓝块没有对应节点

B（有自己的层）
  PendingLayers: [ 根内容层, 蓝块层 ]          ← 两层
  显示列表（蓝块层）: [ DrawRecordOp(蓝块) ]   ← 画在局部坐标，不含 translate
  cc 属性树: 蓝块层 --transform_tree_index--> TransformNode(local = translate(40,0))
```

A 把 `translate(40,0)` 录在显示列表里，修改它需要重新录制和光栅化；B 把它存在属性树节点中，修改时只需更新矩阵。第 3 节的分层算法决定 chunk 采用哪种方式。

## 三、阶段一：Layerize（分层与合并）

### 3.1 递归的边界是 effect 节点

入口：

```cpp
PendingLayers PaintArtifactCompositor::Layerizer::Layerize() {
  LayerizeGroup(EffectPaintPropertyNode::Root(), /*canvas_child_id=*/kInvalidDOMNodeId,
                /*force_draws_content=*/false);
  ...
}
```

`Layerizer` 递归调用 `LayerizeGroup`，各次调用共用成员游标 `chunk_cursor_`，沿 chunk 列表向前推进。类注释说明了遍历和合并规则：

> [原文]
> This function loops over the list of paint chunks, scoped by an isolated group (i.e. effect node). Inside of the loop, chunks are tested for overlap and merge compatibility. Subgroups are handled by recursion, and will be tested for "decompositing" upon return.
>
> Merge compatibility means consecutive chunks may be layerized into the same backing (i.e. merged) if their property states don't cross direct-compositing boundary.
>
> Non-consecutive chunks that are nevertheless compatible may still be merged, if reordering of the chunks won't affect the ultimate result. This is determined by overlap testing…
>
> [译文]
> 这个函数在 paint chunk 列表上循环，作用域由某个 isolated group（即 effect 节点）圈定。循环体里，chunk 会被检测 overlap 与 merge 兼容性；子组交给递归处理，并在返回时做 "decompositing" 测试。
>
> Merge 兼容性是指：相邻 chunk 只要属性状态没有跨过 direct-compositing 边界，就可以被 layerize 到同一块 backing（也就是合并）。
>
> 不相邻但依然兼容的 chunk 也可能被合并，前提是重排它们不影响最终结果。这由 overlap 检测判定：只要两者在屏幕空间的有效边界不重叠，就可以安全重排……

这里有两个约束：

1. 递归的边界永远是 effect 节点（"isolated group"）。transform / clip 的差异不构成分组，它们靠 upcast 解决（§3.4）。
2. 合并不要求 chunk 连续。不相邻的 chunk 只要"调换顺序不影响结果"（即屏幕空间不重叠）也可以合并。

主循环看下一个 chunk 的 effect 节点，分三种情况：

```cpp
    const auto& chunk_effect = chunk_cursor_->properties.Effect().Unalias();
    if (&chunk_effect == &current_group) {
      // A. 属于当前组（且不属于任何子组）→ 建 PendingLayer
      pending_layers_.emplace_back(artifact_, *chunk_cursor_, canvas_child_id,
                                   compositor_.ChunkCompositingType(artifact_, *chunk_cursor_));
      ++chunk_cursor_;
      if (pending_layers_.back().ChunkRequiresOwnLayer())
        continue;        // scrollbar / foreign layer / scroll hit-test：直接跳过合并
    } else {
      const EffectPaintPropertyNode* subgroup =
          StrictUnaliasedChildOfAlongPath(current_group, chunk_effect);
      if (!subgroup)
        break;           // B. 不属于当前组 → 退出本组
      // C. 属于子组 → 递归，再尝试把子组"拆"回父组
      wtf_size_t first_layer_in_subgroup = pending_layers_.size();
      LayerizeGroup(*subgroup, canvas_child_id, force_draws_content || subgroup->DrawsContent());
      if (first_layer_in_subgroup != pending_layers_.size() - 1)
        continue;        // 子组产出 ≥2 层，已经知道合不起来，不再尝试
      if (!DecompositeEffect(current_group, first_layer_in_current_group,
                             *subgroup, first_layer_in_subgroup))
        continue;
    }
```

Case A 先为属于当前 effect 组的 chunk 创建一个 `PendingLayer`，再尝试将它合并到前面的层。“每个 chunk 一个层”只是中间状态。兼容的连续 chunk 最终可以落到同一个层中，这种逐个尝试的方式也比直接计算最优分组简单。

单独创建对象后，新层可以依次与多个候选层比较，并保留 chunk 的原始属性状态（`pending_layers_.back().GetPropertyTreeState()`），供 `CanUpcastWith` 使用。直接把 chunk 放进已有层，就无法保留这份独立的比较状态。

合并只向前试探。处理第 i 个 chunk 时，前 i-1 个 chunk 的分层已经确定，后来的 chunk 不会让早先的层重新分组。

### 3.2 合并循环：反向试探，重叠即停

Case A 或子组拆解之后，落到合并循环：

```cpp
    auto is_composited_scroll = [this](const TransformPaintPropertyNode& t) {
      return compositor_.NeedsCompositedScrolling(t);
    };
    wtf_size_t candidate_index = pending_layers_.size() - 1;
    while (candidate_index > first_layer_in_current_group &&
           pending_layers_.size() - candidate_index <= layer_merge_distance_limit_) {   // ← 只看最近 N 个
      --candidate_index;
      PendingLayer& candidate_layer = pending_layers_[candidate_index];
      auto merge_result = candidate_layer.Merge(new_layer, compositor_.lcd_text_preference_,
                                                compositor_.device_pixel_ratio_,
                                                is_composited_scroll);
      if (merge_result.merged) {
        pending_layers_.pop_back();          // ← 合并成功：新层消失
        break;
      }
      if (new_layer.MightOverlap(candidate_layer)) {
        new_layer.SetCompositingTypeToOverlap();   // ← 重叠：停止向后试探
        break;
      }
    }
```

合并循环的行为如下：

- 方向是"旧的吸收新的"：`candidate.Merge(new_layer)`，candidate 是已有的那个层，new_layer 是刚建出来的。合并成功后 `pop_back()` 让新层消失，候选层把 guest 的 chunk 追加进自己的 `chunks_`；
- `Merge` 返回 `MergeResult{merged, scroll_range_dependent}`，不是 bool；
- `MightOverlap` 是"停止条件"而不是"失败条件"：一旦发现重叠，就不能继续往前找候选（乱序合并会改变叠加结果），当前层只能停在"重叠层"这个身份上；
- 只看最近 `layer_merge_distance_limit_` 个层（默认 50）。这是把最坏复杂度从 O(n²) 压下来的关键，也正是"和前一个不兼容、和更早的兼容"这种情况能成立的原因。

另外有两条路会完全跳过这个循环：`ChunkRequiresOwnLayer()`（foreign layer / 滚动条 / scroll hit-test，见 §3.1 里的那个 `continue`），以及"新层是第一个使用最近直接合成祖先的层"那段优化，它们已知合不进任何前驱，索性不试探。

### 3.3 换个例子：嵌套 effect 下的递归与合并

为了展示合并循环和嵌套递归，这里改用带有嵌套 effect 组的例子：

```html
<div style="width:200px;height:200px;background:green;opacity:0.8">
  <div style="width:80px;height:80px;background:red"></div>
  <div style="width:80px;height:80px;background:blue;opacity:0.5"></div>
  <div style="width:80px;height:80px;background:yellow"></div>
</div>
```

两个 `opacity` 建出两层嵌套的 effect 节点（effect 树上的父节点是"最近的带 effect 的祖先"）：

```
Effect 树:
Effect::Root()
└─ 外层::Effect   (opacity 0.8)
   └─ 蓝块::Effect (opacity 0.5)
```

按绘制顺序，它产出 3 个 chunk：

| chunk | 内容 | effect | transform |
|-------|------|--------|-----------|
| 0 | 绿底 + 红块 | `外层::Effect` | 根 |
| 1 | 蓝块 | `蓝块::Effect` | 根 |
| 2 | 黄块 | `外层::Effect` | 根 |

绿底和红块属性状态相同，属于同一个 chunk。蓝块插在中间，把 `current_properties_` 换成了另一套（effect 变成 `蓝块::Effect`）。于是后面的黄块虽然属性又变回去，也合不回 chunk 0，`PaintChunker` 判定"要不要新开 chunk"时只看紧邻的上一个：

```cpp
bool PaintChunker::WillCreateNewChunk() const {
  return will_force_new_chunk_ ||
         current_properties_ != chunks_.back().properties;   // ← 只跟 back() 比
}
```

而且 `EnsureCurrentChunk()` 是单向线性扫描：一旦断开就 `return true` 往前走，没有回头与更早的同属性 chunk 合并的逻辑。所以：

> chunk 数量 ≈ "属性状态的切换次数 + 1"，而不是"属性状态的种数"。

这正是 Layerizer 必须处理"不相邻的 chunk 也能合并"（§3.1 注释那句）的原因：chunk 是连续性的分段，而层不要求连续，只要屏幕空间不重叠，chunk 0 和 chunk 2 就能落进同一个层。

#### 递归与合并的完整推演

```
LayerizeGroup(Root)
│  cursor→chunk0，effect = 外层::Effect ≠ Root，但是它的严格后代
│  → Case C：递归
│
├─ LayerizeGroup(外层::Effect)
│  │  cursor→chunk0，effect == 本组 → Case A → 建 L0（组内第一个，无候选可合）
│  │  cursor→chunk1，effect = 蓝块::Effect，是本组的严格后代
│  │  → Case C：再递归（第二层）
│  │
│  ├─ LayerizeGroup(蓝块::Effect)
│  │  │  cursor→chunk1 → Case A → 建 L1（组内唯一，无可合）
│  │  │  cursor→chunk2，effect 回到 外层::Effect
│  │  │    → StrictUnaliasedChildOfAlongPath(蓝块::Effect, 外层::Effect) = nullptr
│  │  │    → Case B：break，退出本组
│  │  └─ 返回：子组只产出 1 层（L1）
│  │
│  │  DecompositeEffect(外层::Effect, …, 蓝块::Effect, L1)
│  │    静态 opacity → HasDirectCompositingReasons() = false → 剥掉 蓝块::Effect
│  │    L1 的状态被 upcast 到 外层::Effect
│  │
│  │  合并循环：候选 L0 → 同 effect ✓ → 合并成功，L1 被 pop
│  │  cursor→chunk2 → Case A → 建 L2
│  │  合并循环：候选 L0 → 合并成功，L2 被 pop
│  └─ 返回：子组只产出 1 层（L0）
│
│  DecompositeEffect(Root, …, 外层::Effect, L0)
│    同样剥掉 外层::Effect，L0 的状态被 upcast 到 Root
│  合并循环：Root 组里只有它自己（candidate_index > first_layer_in_current_group 为假）→ 不合并
└─ 返回
最终：pending_layers_ = [ L0 ]     ← 3 个 chunk，1 个层
```

对应 §3.1 的三个分支：

- Case A（chunk0 / chunk1 / chunk2），三个 chunk 各自先独立成层，再由合并循环收回；
- Case C（chunk0 和 chunk1 处各一次），递归下沉了 两层，正好对应 effect 树的两层嵌套；把蓝块的 `opacity` 拿掉就只剩一层递归；
- Case B（在 `蓝块::Effect` 那层扫到 chunk2 时），chunk2 的 effect 不是 `蓝块::Effect` 的后代，`StrictUnaliasedChildOfAlongPath` 返回 nullptr，于是 `break` 退出子组、把控制权交还上一层。

每层递归返回时都会尝试 `DecompositeEffect`。蓝块和外层的 effect 依次被拆解，最终 Root 组里只剩一个层。递归先完成各组内部的分层，返回后再判断能否将子组并回父组。

> 用 transform 差异做合并的演示不在这里，见 §3.4 提到的单元测试 `Merge2DTransform`：它的三个 chunk 就是"无变换 / `translate(50,50)` / 无变换"，最终合成 1 层，且黑块被画在 (50,50)，变换被烘进了这个层的绘制内容。

### 3.4 合并的判定：CanUpcastWith

`PendingLayer::Merge` 将合并判定交给 `CanMerge`，后者通过 `PendingLayer::CanUpcastWith` 调用 `PropertyTreeState::CanUpcastWith`（`platform/graphics/paint/property_tree_state.cc`）。

以下注释中，home 是已有层，即 `Merge` 的 `this`，合并后保留；guest 是传入的 `new_layer`，合并后移除。方法注释中的 "Merges `guest` into `this`…" 也说明了这个方向。四条准则都以 home 为参照：

```
// A number of criteria need to be met:
//   1. The guest effect must be a descendant of the home effect. However this
//      check is enforced by the layerization recursion. Here we assume the guest
//      has already been upcasted to the same effect.
//   2. The guest transform and the home transform have compatible backface
//      visibility.
//   3. The guest transform space must be within compositing boundary of the
//      home transform space.
//   4. The local space of each clip on the ancestor chain must be within
//      compositing boundary of the home transform space.
//
// 【译】需要满足若干条准则：
//   1. guest 的 effect 必须是 home effect 的后代。不过这一条由 layerization 递归保证，
//      这里假定 guest 已经被 upcast 到同一个 effect。
//   2. guest 与 home 的 transform 必须有兼容的 backface visibility。
//   3. guest 的 transform space 必须位于 home transform space 的 compositing boundary 之内。
//   4. 祖先链上每个 clip 的 local space 必须位于 home transform space 的 compositing boundary 之内。
```

§3.5 的 `DecompositeEffect` 也会调用 `CanUpcastWith`。那里以临时构造的父组状态 `group_state` 作为 home，判断 guest 能否提升到该状态。

transform 的处理是合并的关键：

```cpp
  if (&Transform() == &guest.Transform()) {
    upcast_transform = &Transform();                    // 相同：直接用
  } else {
    auto same_boundary =
        InSameTransformCompositingBoundary(Transform(), guest.Transform(), is_composited_scroll);
    if (same_boundary == kNotSameBoundary)
      return std::nullopt;                              // 跨合成边界：不能合

    if (Transform().IsBackfaceHidden() != guest.Transform().IsBackfaceHidden())
      return std::nullopt;

    if (same_boundary == kSameBoundary) {
      upcast_transform =
          &Transform().LowestCommonAncestor(guest.Transform()).Unalias();   // ★取 LCA
    } else { ... }                                       // fixed/sticky 跨合成边界的特例
  }
```

合并后层的 transform = 两个 chunk transform 的 LCA。所以当两个 chunk 的 transform 不同时，较深的那个会在合并那一刻被"提升掉"，层停在两者的公共祖先上，那份位移改由显示列表补回（§5.5）。这一步不改变任何像素。（§3.3 的例子没有 transform 差异，走的是上面那条"相同即直接用"的快路径；差异路径的行为由 §3.4 提到的 `Merge2DTransform` 测试覆盖。）

其余合并条件包括：`canvas_child_id` 必须一致；LCD text 强偏好下两个层的 `HasText()` 必须相同；以及合并后的可见范围（`GeometryMapper::VisibilityLimit`）、已知不透明区、hit-test 不透明度的合并。

### 3.5 DecompositeEffect：把子组"拆"回父组

递归处理完子组后，若子组只产出 1 个 PendingLayer，就尝试把它拆回父组（`paint_artifact_compositor.cc`）：

```cpp
  PendingLayer& layer = pending_layers_[layer_index];
  if (&layer.GetPropertyTreeState().Effect() != &effect)
    return false;                                      // 效果没对齐
  if (layer.ChunkRequiresOwnLayer())
    return false;
  if (effect.HasDirectCompositingReasons())
    return false;                                      // ★静态 opacity 0.5 → false，可拆

  PropertyTreeState group_state(effect.LocalTransformSpace().Unalias(),
                                effect.OutputClip() ? effect.OutputClip()->Unalias()
                                                    : layer.GetPropertyTreeState().Clip(),
                                effect);
  std::optional<PropertyTreeState::UpcastResult> upcast_result =
      group_state.CanUpcastWith(layer.GetPropertyTreeState(), is_composited_scroll);
  if (!upcast_result)
    return false;
  ...
  upcast_result->upcasted_state.SetEffect(parent_effect);   // 剥掉这一层 effect
  layer.Upcast(upcast_result->upcasted_state);
```

`group_state` 用 `effect.LocalTransformSpace()` 当 transform、`effect.OutputClip()` 当 clip，判定"这层 effect 能不能被剥掉"。其中，`HasDirectCompositingReasons()` 决定是否存在阻止拆解的直接合成原因。

blend mode 另有约束：非 `kSrcOver` 的混合模式要能拆，前提是 src（本层）和 dest（父组里之前的层）最终会在同一个合成层里（否则混合拿不到对方）。代码里有一段专门检查前驱兄弟层的数量与 `CanMergeWithDecompositedBlendMode`。

### 3.6 反例：什么时候会"自成一层"

给 §3.3 例子里的蓝块加 `will-change: opacity`：

- `蓝块::Effect` 有了 direct compositing reason；
- `DecompositeEffect` 里那句 `if (effect.HasDirectCompositingReasons()) return false;` 直接拦下，蓝块组不再被拆解；
- 蓝块自成一层，`pending_layers_` 变成 `[根内容层, 蓝块层]`。

分层时需要检查属性状态中是否存在必须独立的节点（`HasDirectCompositingReasons()`）。`CompositingReason` 的清单在 `platform/graphics/compositing/compositing_reasons.cc`，`kWillChangeOpacity` / `kWillChangeTransform` / `kActiveOpacityAnimation` / `k3DTransform` 等，没有"静态 opacity < 1"或"静态 2D translate"。

## 四、阶段 1.5：DecompositeTransforms

分层完成后，`PendingLayer::DecompositeTransforms` 跑一遍，把纯 2D 平移从各层的 transform 状态里"拆"出来：

```cpp
      if (!node->IsIdentityOr2dTranslation() || node->ScrollNode() ||
          node->HasDirectCompositingReasonsOtherThan3dTransform() ||
          !node->FlattensInheritedTransformSameAsParent() ||
          !node->BackfaceVisibilitySameAsParent()) {
        mark_not_decompositable(*node);      // 不合格：把它和所有祖先都标 false
        break;
      }
      can_be_decomposited.insert(node, true);
```

拆出来后累加到层的 `offset_of_decomposited_transforms_`（最终成为 cc::Layer 的 `offset_to_transform_parent`），并把层的 transform 指向上一个不可拆的祖先：

```cpp
    while (!transform->IsRoot() && can_be_decomposited.at(transform)) {
      pending_layer.offset_of_decomposited_transforms_ += transform->Get2dTranslation();
      ...
      transform = &transform->Parent()->Unalias();
    }
    pending_layer.property_tree_state_.SetTransform(*transform);
    pending_layer.bounds_.Offset(pending_layer.OffsetOfDecompositedTransforms());
```

不可拆标记会向祖先传播：一个节点不可拆，它的所有祖先也都不可拆（`mark_not_decompositable` 沿 `UnaliasedParent()` 往上标）。clip / effect 的 `LocalTransformSpace()` 也会触发这条标记，因为 clip / effect 的生效空间不能被平移悄悄带走。

§3.3 的例子最终使用根 transform，因此这一步没有可拆节点。只有层自身带着可拆的 2D 平移时，这一步才会调整层状态和偏移。

## 五、阶段二：内容转换（PaintChunks → cc::DisplayItemList）

前面的分层和变换拆解已经确定层的数量及各层包含的 chunk。接下来为每个 `PendingLayer` 创建或复用 `cc::Layer`，并将 PaintChunks 转换为 cc 的 `DisplayItemList`。

### 5.1 UpdateCompositedLayer：按类型分发

```cpp
void PendingLayer::UpdateCompositedLayer(
    PendingLayer* old_pending_layer,
    PropertyTreeState property_state_for_paint,
    cc::LayerSelection& layer_selection,
    bool tracks_raster_invalidations,
    cc::LayerTreeHost* layer_tree_host) {
  // 只在 PaintArtifactCompositor::CollectPendingLayers() 用
  non_composited_scroll_translations_.clear();

  switch (compositing_type_) {
    case PendingLayer::kForeignLayer:
      UpdateForeignLayer();
      break;
    case PendingLayer::kScrollHitTestLayer:
      UpdateScrollHitTestLayer(old_pending_layer);
      break;
    case PendingLayer::kScrollbarLayer:
      UpdateScrollbarLayer(old_pending_layer);
      break;
    default:
      DCHECK(!ChunkRequiresOwnLayer());
      if (UsesSolidColorLayer()) {
        UpdateSolidColorLayer(old_pending_layer);
      } else {
        UpdateContentLayer(old_pending_layer, property_state_for_paint,
                           tracks_raster_invalidations);
      }
      break;
  }

  cc::Layer& layer = CcLayer();
  layer.SetLayerTreeHost(layer_tree_host);

  UpdateLayerProperties(layer_selection, /*selection_only=*/false);

  if (!layer.subtree_property_changed() &&
      PropertyTreeStateChanged(old_pending_layer)) {
    layer.SetSubtreePropertyChanged();
  }
}
```

| 分支 | 做什么 |
|------|--------|
| `kForeignLayer` | `<video>` / `<canvas>` 之类已经是 cc::Layer 的内容，直接取回来复用，不重新录制显示列表 |
| `kScrollHitTestLayer` | 只为滚动命中测试存在的层：不画内容，只设 bounds / hit-test 属性 |
| `kScrollbarLayer` | 滚动条层（`cc::SolidColorScrollbarLayer` / `PaintedScrollbarLayer`）|
| `UsesSolidColorLayer()` | 整层能被一条 `SolidColorDrawQuad` 描述时走 `UpdateSolidColorLayer()`，连纹理都省了 |
| 其余 | `UpdateContentLayer()`：通用的 `cc::PictureLayer` + 显示列表 |

两个细节：

- `old_pending_layer` 贯穿所有分支，它由 `old_pending_layer_matcher` 从上一帧匹配而来，用来搬旧对象（复用上一帧的 `cc::Layer` 或 `content_layer_client_`）。各分支里那句 `if (old_pending_layer) cc_layer_ = std::move(...)` / `content_layer_client_ = std::move(...)` 就是它；
- 末尾的 `SetSubtreePropertyChanged()`：属性树状态变了就打标记，让 cc 知道这棵子树的合成参数需要重算。

### 5.2 通用内容：UpdateContentLayer

```cpp
void PendingLayer::UpdateContentLayer(PendingLayer* old_pending_layer,
                                      PropertyTreeState property_state_for_paint,
                                      bool tracks_raster_invalidations) {
  ...DCHECKs...
  if (old_pending_layer) {
    content_layer_client_ = std::move(old_pending_layer->content_layer_client_);  // 复用上一帧
  }
  if (!content_layer_client_) {
    content_layer_client_ = MakeGarbageCollected<ContentLayerClientImpl>();
    content_layer_client_->GetRasterInvalidator().SetTracksRasterInvalidations(
        tracks_raster_invalidations);
  }
  content_layer_client_->UpdateCcPictureLayer(*this, property_state_for_paint);
}
```

`ContentLayerClientImpl` 是跨帧复用的载体：只要这个层还在（`old_pending_layer` 匹配上了），上一帧的 client、`cc::PictureLayer`、`DisplayItemList` 都被搬过来，下面的"快速路径"才有机会命中。

### 5.3 UpdateCcPictureLayer：失效比对 + 快速路径 + 转换

`UpdateCcPictureLayer` 负责将 Blink 的绘制内容转换为 cc 数据（`content_layer_client_impl.cc`）：

```cpp
void ContentLayerClientImpl::UpdateCcPictureLayer(const PendingLayer& pending_layer,
                                                  const PropertyTreeState& layer_state) {
  auto [layer_offset, layer_bounds] = pending_layer.Bounds();   // 含 decomposited 平移

  // ① 比对新旧 PaintChunks，生成光栅失效区域
  raster_invalidator_->Generate(pending_layer.Chunks(), layer_offset, layer_bounds, layer_state);

  // ② 快速路径：内容未变 → 直接复用旧 DisplayItemList，跳过整个转换
  bool may_be_unchanged = cc_display_item_list_ && layer_bounds == old_layer_bounds &&
                          cc_picture_layer_->draws_content() == pending_layer.DrawsContent();
  if (may_be_unchanged) return;

  // ③ 重新录制
  cc_display_item_list_ = base::MakeRefCounted<cc::DisplayItemList>();
  PaintChunksToCcLayer::ConvertInto(pending_layer.Chunks(), property_state_for_paint,
                                    layer_offset, /*under_invalidation_checking_params=*/nullptr,
                                    *cc_display_item_list_);
  ...
  cc_display_item_list_->Finalize();

  // ④ 更新 cc::PictureLayer 自身的属性
  cc_picture_layer_->SetOffsetToTransformParent(layer_offset);
  cc_picture_layer_->SetBounds(layer_bounds);
  cc_picture_layer_->SetIsDrawable(pending_layer.DrawsContent());
  cc_picture_layer_->SetBackgroundColor(pending_layer.ComputeBackgroundColor());
}
```

第一步生成光栅失效区域，供后续 `TileManager` 安排 `RasterTask`；第二步检查能否复用显示列表；需要重新录制时，第三步将 PaintChunks 转换为 cc 的 DisplayItemList；最后更新层的几何信息和属性。

`cc::PictureLayer` 本身不持有内容，它通过 `cc::ContentLayerClient` 接口取：`Display()` 时回调 `PaintContentsToDisplayList()`，返回的就是这个 `cc_display_item_list_`。

### 5.4 ConversionContext：用状态栈翻译属性差异

`ConvertInto` 内部是 `ConversionContext`，它维护一个状态栈，把每个 chunk 与"当前状态"之间的差异翻译成成对的 Save/Restore + 变换 op。

```cpp
class ConversionContext {
  STACK_ALLOCATED();
 public:
  void Convert(const PaintChunkSubset& chunks, const gfx::Rect* additional_cull_rect = nullptr);
 private:
  ScrollTranslationAction SwitchToEffect(const EffectPaintPropertyNode&);
  ScrollTranslationAction SwitchToClip(const ClipPaintPropertyNode&);
  ScrollTranslationAction SwitchToTransform(const TransformPaintPropertyNode&);

  ChunkToLayerMapper chunk_to_layer_mapper_;   // 坐标映射（chunk 空间 → layer 空间）
  HeapVector<StateEntry> state_stack_;         // 已打开的 clip/effect，用于配对 Restore
  const TransformPaintPropertyNode* current_transform_;
  const ClipPaintPropertyNode* current_clip_;
  const EffectPaintPropertyNode* current_effect_;
  Result& result_;                             // 输出（cc::DisplayItemList）
};
```

`Convert` 的主循环对每个 chunk 做四件事：

```cpp
  for (; chunk_it != end_chunk; ++chunk_it) {
    const auto& chunk = *chunk_it;
    if (chunk.effectively_invisible) continue;                   // ① 跳过不可见
    PropertyTreeState chunk_state = chunk.properties.Unalias();  //    Unalias 到真节点
    if (!HasDrawing(chunk_it, chunk_state)) continue;            //    跳过没有绘制内容的 chunk

    TranslateForLayerOffsetOnce();                               // ② 层偏移只发一次
    chunk_to_layer_mapper_.SwitchToChunkWithState(chunk, chunk_state);

    // ③ 按 Effect → Clip → Transform 的顺序切到本 chunk 的状态
    ScrollTranslationAction action = SwitchToEffect(chunk_state.Effect());
    if (!action) action = SwitchToClip(chunk_state.Clip());
    if (!action) action = SwitchToTransform(chunk_state.Transform());
    if (action.type == ScrollTranslationAction::kEnd) return;    // 滚动内容结束，回到外层

    // ④ 逐条显示项输出
    for (const auto& item : chunk_it.DisplayItems()) {
      PaintRecord record = /* DrawingDisplayItem::GetPaintRecord() 或 ScrollbarDisplayItem::Paint() */;
      gfx::Rect visual_rect = chunk_to_layer_mapper_.MapVisualRect(item.VisualRect());
      result_.StartPaint();
      if (!record.empty()) push<cc::DrawRecordOp>(std::move(record));   // ★直接引用 Blink 的 PaintRecord
      result_.EndPaintOfUnpaired(visual_rect);
    }
    UpdateEffectBounds(gfx::RectF(chunk.drawable_bounds), chunk_state.Transform());
  }
```

这里的偏移和边界都以层空间为准：

- `TranslateForLayerOffsetOnce()`：层的偏移只用一次 `Save + TranslateOp(layer_offset)` 表达，之后所有内容都在这套坐标里画；
- `visual_rect` 被映射到层空间（`MapVisualRect`），所以 `EndPaintOfUnpaired` 记的是层坐标，而不是 chunk 的局部坐标。

状态栈与配对。每打开一个 clip / effect 就压一个 `StateEntry`：

```cpp
struct StateEntry {
  enum Type { kEffect, kClip, kClipOmitted };
  Type type;
  const ClipPaintPropertyNode* clip;      // EndClip 用
  const EffectPaintPropertyNode* effect;  // EndEffect 用
  ...
};
```

配对是栈式的，所以析构时必须把栈里剩下的全部收尾，否则 Save/Restore 不配对、画布状态就错乱了：

```cpp
template <typename Result>
ConversionContext<Result>::~ConversionContext() {
  while (state_stack_.size()) {
    if (state_stack_.back().IsEffect()) EndEffect();
    else                                EndClip();
  }
  EndTransform();
  if (translated_for_layer_offset_) AppendRestore();
}
```

### 5.5 三种状态切换

切换顺序固定是 Effect → Clip → Transform，因为 effect 可能依赖 clip（output clip）、clip 又依赖 transform（local transform space）。三者都用 `LowestCommonAncestor` 求最小公共祖先，把切换次数降到最低。

`SwitchToEffect`：两阶段。 effect 是嵌套的，所以分"退"和"进"两步：

```cpp
  if (&target_effect == current_effect_) return {};                     // 已在目标状态
  const auto& lca_effect =
      target_effect.LowestCommonAncestor(*current_effect_).Unalias();
  while (current_effect_ != &lca_effect) { EndClips(); EndEffect(); }    // ① 逐层退到 LCA

  HeapVector<...> pending_effects;
  for (const auto* effect = &target_effect; effect != &lca_effect;       // ② 收集 LCA → 目标 的路径
       effect = effect->UnaliasedParent())
    pending_effects.push_back(effect);
  for (const auto& sub_effect : base::Reversed(pending_effects))         // ③ 从上往下逐层进
    StartEffect(*sub_effect);
```

`StartEffect`：先进入 effect 自己的坐标系（output clip + local transform space），再按"有什么效果"选 op：

```cpp
  if (effect.OutputClip()) {
    SwitchToClip(effect.OutputClip()->Unalias());
    SwitchToTransform(effect.LocalTransformSpace().Unalias());   // 顺带优化光栅
  } else {
    EndClips();                                                  // 没有 output clip：退出所有 clip
  }

  bool has_filter = !!effect.Filter();
  bool has_backdrop_filter = !!effect.BackdropFilter();
  bool has_opacity = effect.Opacity() != 1.f;
  bool has_other_effects = effect.BlendMode() != SkBlendMode::kSrcOver;
  ...
  } else {
    // 只有 opacity
    save_layer_id = push<cc::SaveLayerAlphaOp>(effect.Opacity());  // ★opacity 在这里被烘进显示列表
  }
```

filter / backdrop-filter / blend mode 分别对应 `SaveLayerOp(image_filter)` / `SaveLayerFiltersOp` / `SaveLayerOp(blend)`，这正是 §2 那条"烘进像素还是提升成层"的线在显示列表里的落点。

`SwitchToClip` + `CombineClip`：clip 同样嵌套，用 LCA 求路径；但相邻的矩形 clip 可以合并成一条 `ClipRectOp`，省下一对 Save/Restore：

```cpp
static bool CombineClip(const ClipPaintPropertyNode& clip, FloatRoundedRect& combined_clip_rect) {
  if (clip.PixelMovingFilter())
    return true;                                   // pixel-moving filter 的 clip 直接合（无需裁剪）
  if (parent->ClipPath())
    return false;                                  // 父节点带 clip path：不合
  if (&transform_space != &parent_transform_space) { ... }   // 不同 transform 空间：不合（有例外）
  if (clip_is_rounded && combined_is_rounded)
    return false;                                  // 两个都是圆角：不合
  ...
  combined_clip_rect = FloatRoundedRect(
      IntersectRects(combined_clip_rect.Rect(), clip.PaintClipRect().Rect()));  // 标准情况：取交集
  return true;
}
```

`SwitchToTransform`：最简单，不需要嵌套，先 `EndTransform()` 收掉上一个，再算投影矩阵：

```cpp
  EndTransform();
  if (&target_transform == current_transform_) return {};
  if (auto action = ComputeScrollTranslationAction(target_transform)) return action;  // 滚动特例

  gfx::Transform projection;
  bool valid_projection = TargetToCurrentProjection(target_transform, projection);
  if (valid_projection && projection.IsIdentity()) return {};        // 无变换，省掉 Save/Restore

  result_.StartPaint();
  push<cc::SaveOp>();
  if (!valid_projection) [[unlikely]] {
    push<cc::ClipRectOp>(SkRect::MakeEmpty(), SkClipOp::kIntersect, false);  // 投影无效 → 裁成空
  } else if (projection.IsIdentityOr2dTranslation()) {
    push<cc::TranslateOp>(translation.x(), translation.y());         // 2D 平移走快路径
  } else {
    push<cc::ConcatOp>(gfx::TransformToSkM44(projection));
  }
  result_.EndPaintOfPairedBegin();
```

注意它先回滚再重算：`EndTransform()` 之后又判断了一次 `current_transform_`，因为回滚可能已经把它变成目标了。

### 5.6 本例的显示列表

对三级嵌套例子：三条显示项在同一个 chunk，且这个 chunk 的 effect 已经在 §3.5 被 `DecompositeEffect` 剥掉、transform 被 §4 拆进 layer offset，层的状态与 chunk 的状态"对齐"，于是三种切换一个都不触发，转换结果只有三条 `DrawRecordOp`：

```
SaveOp
  TranslateOp(layer_offset)                       ← 层自身的偏移（TranslateForLayerOffsetOnce）
    DrawRecordOp[ DrawRectOp(0,0,100,100), 红 ]
    DrawRecordOp[ DrawRectOp(5,5,50,50),   蓝 ]
    DrawRecordOp[ DrawRectOp(15,15,25,25), 黄 ]
  RestoreOp
```

`StartEffect` 里 `effect.Opacity() != 1.f` 那一支不会走到，因为 opacity 早在 Layerize 阶段就被 decomposite 掉了。这就是"三层 div 没有自己的合成层"在代码里的确切样子：`translate(50px)` 和 `opacity: 0.5` 一个也没进 cc 属性树，全被烘进了这一张纹理。

那什么时候会触发切换？只要层里存在"状态与层不一致"的 chunk 就会，比如 §3.3 那个例子里被拆解、但最终仍带着自己的 transform/effect 状态的 chunk，`ConversionContext` 就会为它发出对应的 `Save/Restore + op`。

## 六、阶段三：PropertyTreeManager

为每个 PendingLayer 的最终状态建/取 cc 属性树节点，并把 index 写回 layer：

```cpp
    int transform_id = property_tree_manager.EnsureCompositorTransformNode(state.Transform());
    int effect_id    = property_tree_manager.SwitchToEffectNodeWithSynthesizedClip(
        state.Effect(), state.Clip(), layer.draws_content());
    int clip_id      = property_tree_manager.EnsureCompositorClipNode(state.Clip());
    layer.SetTransformTreeIndex(transform_id);
    layer.SetClipTreeIndex(clip_id);
    layer.SetEffectTreeIndex(effect_id);
```

`EnsureCompositorTransformNode` 的复用靠 Blink 节点上缓存的 cc 节点 id（`paint_property_node.h` 的 `cc_node_id_` / `cc_sequence_number_`）：命中就直接返回，miss 才递归建父节点再插新节点。

这一层缓存正是"属性动画只改一个矩阵、不重建树"的基础，`DirectlyUpdateCcTransform`（`paint_property_tree_builder.cc`）直推的就是这个 id 指向的 cc 节点。对本文两个例子，层状态都停在根，所以引用的全是根节点。

## 七、本例的完整走查

把 §3~§6 串成三级嵌套例子的一次真实执行：

| 阶段 | 动作 | 结果 |
|------|------|------|
| 入口 | `PushPaintArtifactToCompositor` → `Update` | 输入 1 个 chunk（3 条显示项）|
| Layerize | `LayerizeGroup(Root)`：chunk 的 effect 是 `外层::Effect`（Root 的子组）→ Case C 递归 | 子组产出 1 个层 |
| | 回到 Root 组，`DecompositeEffect(Root, …, 外层::Effect, …)`：`HasDirectCompositingReasons()` = false → 剥掉 effect | 层状态 → `(外层::Transform, clip, Root)` |
| | 合并循环：`candidate_index > first_layer_in_current_group` 为假（组里只有它自己）→ 不执行 | 仍是 1 个层 |
| DecompositeTransforms | 层的 transform `外层::Transform` = `translate(50,0)`，是纯 2D 平移、无 scroll/direct reason → 拆出 | 层 offset += (50,0)，层状态 → 更靠上的祖先 |
| UpdateCompositedLayer | 普通内容 → `UpdateContentLayer` → `UpdateCcPictureLayer` | 1 个 `cc::PictureLayer` + `cc::DisplayItemList`（3 条 `DrawRecordOp`）|
| PropertyTreeManager | 层停在根状态 | 引用根 Transform/Clip/Effect 节点 |
| 输出 | 挂到 `root_layer_` | 全页 1 个合成层 |

## 八、调用链与数据结构

```
LocalFrameView::PushPaintArtifactToCompositor                     local_frame_view.cc
└─ PaintArtifactCompositor::Update                                 paint_artifact_compositor.cc
   ├─ Layerizer(*this, artifact, old_size).Layerize()              ← ① 分层
   │  └─ LayerizeGroup(EffectPaintPropertyNode::Root(), ...)
   │     ├─ A: emplace_back(PendingLayer)                          ← chunk 属于当前组
   │     ├─ B: break                                               ← chunk 不属于当前组
   │     ├─ C: LayerizeGroup(subgroup) → DecompositeEffect(...)    ← 子组递归 + 尝试拆解
   │     └─ 合并循环: candidate_layer.Merge(new_layer, ...)         ← 反向试探 + MightOverlap 停止
   │        └─ PendingLayer::CanMerge → CanUpcastWith
   │           └─ PropertyTreeState::CanUpcastWith                 property_tree_state.cc
   │              └─ Transform().LowestCommonAncestor(guest).Unalias()
   │
   ├─ PendingLayer::DecompositeTransforms(pending_layers_)         ← ①.5 拆 2D 平移
   │
   └─ for (each pending_layer)
      ├─ PendingLayer::UpdateCompositedLayer                       ← ② 建层 + 录内容
      │  └─ (普通内容) UpdateContentLayer → ContentLayerClientImpl::UpdateCcPictureLayer
      │     └─ PaintChunksToCcLayer::ConvertInto                   paint_chunks_to_cc_layer.cc
      │        └─ ConversionContext::Convert
      │           ├─ SwitchToEffect → StartEffect → SaveLayerAlphaOp
      │           ├─ SwitchToClip   → StartClip  → ClipRectOp (CombineClip 合并)
      │           ├─ SwitchToTransform → TranslateOp / ConcatOp
      │           └─ push<cc::DrawRecordOp>(PaintRecord)
      ├─ property_tree_manager.EnsureCompositorTransformNode / ... ← ③ 属性树
      └─ layer.SetTransformTreeIndex / SetClipTreeIndex / SetEffectTreeIndex
```

### 数据结构

```
PaintArtifact                  输入：DisplayItemList + PaintChunks
PendingLayer                   中间：{ chunks_, property_tree_state_, compositing_type_,
                                       bounds_, offset_of_decomposited_transforms_,
                                       cc_layer_ | content_layer_client_ }
cc::Layer                      输出：PictureLayer / SolidColorLayer / ForeignLayer / ...
cc::DisplayItemList            输出：cc 格式的绘制指令（含 DrawRecordOp）
cc::PropertyTrees              输出：TransformTree / ClipTree / EffectTree / ScrollTree
```

## 九、补充

### 9.1 DisplayItemList 复用

`UpdateCcPictureLayer` 里有一条快速路径：`cc_display_item_list_` 存在、`layer_bounds` 未变、`draws_content` 未变时，直接返回旧的 DisplayItemList，跳过整个 `ConvertInto`。这条路径可以省去内容转换。

### 9.2 属性树直推

`DirectlyUpdateCcTransform` / `DirectlyUpdateCcOpacity` 直接把新值写到 cc 属性树节点上，不重新 Paint、不重新 Layerize。`PaintArtifactCompositor::DirectlyUpdateTransform` 是它的对应物：

```cpp
  cc::TransformNode* cc_node = ...transform_tree_mutable()
      .Node(transform.CcNodeId(sequence_number_));
  if (cc_node) {
    cc_node->local = transform.Matrix();
    cc_node->needs_local_transform_update = true;
    return true;
  }
```

前提是那个 transform 节点已经有 cc 节点 id（也就是它属于某个有自己层的元素）。这也是为什么"没有自己的层"的元素享受不到这个优化，它压根没有对应的 cc 节点。

### 9.3 提交与光栅

CAP 输出的 cc::Layer 树 + DisplayItemList 在 `LayerTreeHost::Commit` 时同步到 impl 线程（pending tree → active tree），随后 `TileManager` 按视口给 `PictureLayerImpl` 排 `RasterTask`，最终在 viz/GPU 进程里 `DisplayItemList::Raster` 回放，`DrawRecordOp` 会调回 Blink 的 `PaintRecord::Playback`，把 `DrawRectOp` 交给 Skia。

### 9.4 层偏移与 PaintRecord 复用

- `offset_of_decomposited_transforms_` 与属性树 transform 并存的必要性：前者是"这个层的原点相对父层挪了多少"，只影响光栅时的 tile 网格与纹理对齐（`raster_translation`），后者才参与最终合成。把 2D 平移拆出来，是为了让层在合成时仍能走"纹素对齐"的快路径。
- `DrawRecordOp` 包一层而不是展开：Blink 的 `PaintRecord` 是引用计数共享的，包一层 `DrawRecordOp` 就能跨线程/跨进程原样传递，序列化时只传一次（§5.4 的"不拷贝 op"）。

### 9.5 本系列其他篇章

| 篇目 | 内容 |
|------|------|
| 一：总览 | 渲染管线生命周期与各阶段产物 |
| 二：Layout | 样式计算、几何诞生、PaintLayer / stacking context |
| 三：PrePaint | 属性树构建与 paint invalidation |
| 四：Paint | 显示项、paint chunk、PaintArtifact |
| 五：Compositing（本文） | 分层与合并、内容转换、cc 属性树 |

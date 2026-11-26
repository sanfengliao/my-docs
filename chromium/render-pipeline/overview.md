# Chromium 渲染管线（一）：总览 —— 一个 div 的像素之旅

> 系列文章：以一个 `<div style="width:100px;height:100px;background:red;opacity:0.5;transform:translate(-50px)">` 为例，追踪它从 DOM 到像素的完整旅程。
> 下一篇：[Layout 阶段——100×100 的几何诞生](./layout.md)
>
> 本系列基于 2026-07 的 Chromium checkout（`git describe: pre_blink_merge-1493628-g33d413303fc97`）。

## 引言

在浏览器里，一个红色半透明、左移 50px 的方块出现在屏幕上，背后是一条横跨 Blink（渲染引擎）与 cc（合成器）两大代码库的流水线。它被拆成六个阶段：

```
DOM
 │  ① 样式计算 (Style Recalc)
 ▼
ComputedStyle
 │  ② 布局 (Layout)
 ▼
LayoutObject + Fragment (100×100)
 │  ③ PrePaint（属性树 + 失效）
 ▼
Paint Property Tree (translate / opacity / clip)
 │  ④ Paint（显示列表）
 ▼
PaintArtifact (DrawRectOp 红矩形)
 │  ⑤ Compositing（分层）
 ▼
cc::Layer + cc::DisplayItemList (SaveLayerAlphaOp / TranslateOp)
 │  ⑥ Raster（光栅）
 ▼
像素 (50% alpha 的红色，左移 50px)
```

每个阶段都在上一篇结束时留下"产物"，下一篇以它为输入。本文先把整条流水线串起来：生命周期状态机如何驱动这六步、每个阶段的输入/输出是什么。

> **一个重要的事实**：本系列追踪的这个 div，在默认情况下（无 will-change、无动画、无 3D transform）**不会拥有自己的合成层**——它的 opacity 和 translate 被"烘进"光栅时的绘制指令里。这与你可能读过的旧文章不同，具体见第五篇。

---

## 一、生命周期状态机：流水线的时钟

流水线由 `LocalFrameView::UpdateLifecyclePhases` 驱动，`DocumentLifecycle::LifecycleState`（`core/dom/document_lifecycle.h:47-80`）定义每个阶段的状态：

```cpp
kUninitialized, kInactive,
kVisualUpdatePending,                       // 有更新待处理
kInStyleRecalc, kStyleClean,                // ① 样式
kInPerformLayout, kAfterPerformLayout, kLayoutClean,  // ② 布局
kInCompositingInputsUpdate, kCompositingInputsClean,  // (旧"Compositing"的残存，只算输入标记)
kInPrePaint, kPrePaintClean,                // ③ PrePaint
kInPaint, kPaintClean,                      // ④ Paint
kStopping, kStopped,
```

`document_lifecycle.h:70-74` 的职责注释是理解这段状态机的钥匙：

```cpp
// In InPaint step, paint artifacts are generated and raster invalidations
// are issued.
// In CAP, composited layers are generated/updated.
kInPaint,
```

**注意最后一句：分层（composited layers）属于 Paint 阶段**，发生在 PaintArtifact 产出之后——它不是独立的 lifecycle 状态，这在旧版本里是不同的（旧版有 `kCompositingClean` 状态，本版本已删除）。

### 各状态段的职责（`document_lifecycle.h` 注释）

| 状态 | 职责 |
|------|------|
| `kInStyleRecalc` | 样式树重新计算（`Document::UpdateStyle` 驱动） |
| `kInPerformLayout` | 布局树遍历、fragment 几何计算 |
| `kInCompositingInputsUpdate` | 只算 compositing inputs 标记（`UpdateDescendantDependentFlags()`），不建层 |
| `kInPrePaint` | "any data needed by painting are prepared. Paint property trees are built and paint invalidations are issued." |
| `kInPaint` | "paint artifacts are generated and raster invalidations are issued. In CAP, composited layers are generated/updated." |

### 驱动函数

`UpdateLifecyclePhasesInternal`（`local_frame_view.cc:2450`）按目标状态推进：

```cpp
  // local_frame_view.cc:2541-2546
  run_more_lifecycle_phases = RunCompositingInputsLifecyclePhase(target_state);  // → kCompositingInputsClean
  ...
  run_more_lifecycle_phases = RunPrePaintLifecyclePhase(target_state);           // → kPrePaintClean
  ...
  // local_frame_view.cc:2665-2666
  DCHECK_EQ(target_state, DocumentLifecycle::kPaintClean);
  RunPaintLifecyclePhase(PaintBenchmarkMode::kNormal);                            // → kPaintClean
```

`local_frame_view.cc:2536-2539` 还注明：compositing inputs 与 prepaint 对 web 开发者无差别，devtools 的 trace 事件里合并为 "PrePaint"。

---

## 二、六阶段速览（本 div 的视角）

### ① Style Recalc —— 样式从 CSS 变成 ComputedStyle

**入口**：`Document::UpdateStyleAndLayoutTreeForThisDocument`（`document.cc:2600`）→ `StyleEngine::RecalcStyle`（`style_engine.cc:4040`）→ `Element::RecalcStyle`（`element.cc:5115`）→ `StyleResolver::ResolveStyle`（`style_resolver.cc:1367`）。

**本 div 的产物**：

| 属性 | ComputedStyle 中的值 |
|------|---------------------|
| width / height | `Length(100, kFixed)`（`box_data_->width_` 等） |
| background | `FillLayer` 单结点链表，颜色 red（`background_data_->background_`） |
| opacity | `0.5f`（`svg_data_->opacity_`） |
| transform | `TransformOperations{TranslateTransformOperation(-50px)}`（`svg_data_->transform_`） |

**本篇详见**：[第二篇 Layout](./layout.md) §2

### ② Layout —— 几何诞生

**入口**：`LocalFrameView::UpdateStyleAndLayoutInternal`（`local_frame_view.cc:3530`）→ `LayoutView::LayoutRoot` → `BlockNode::Layout`（`block_node.cc:405`）→ `BlockLayoutAlgorithm::Layout`（`block_layout_algorithm.cc:600`）。

**本 div 的产物**：`LayoutBlockFlow`；`PhysicalBoxFragment::Size()` = 100×100；`frame_location_` = (8,8)；`PaintLayer`（stacking context，transform 和 opacity 双触发）。

**关键性质**：`translate(-50px)` **不参与布局**——布局算法里没有 transform 的分支（证据见第二篇 §5）。几何与视觉变换彻底解耦。

**本篇详见**：[第二篇 Layout](./layout.md)

### ③ PrePaint —— 属性树与失效

**入口**：`RunPrePaintLifecyclePhase`（`local_frame_view.cc:2887`）→ `PrePaintTreeWalk::WalkTree`（`pre_paint_tree_walk.cc:61`）→ 每个对象 `PaintPropertyTreeBuilder::UpdateForSelf`（`paint_property_tree_builder.cc:4001`）。

**本 div 的产物**：

```
ClipNode   (LayoutView OverflowClip, 视口)      ← div 自身无 clip
└─ TransformNode (PaintOffsetTranslation)  translate(8,8)
   └─ TransformNode (Transform)            translate(-50,0), origin(50,50)
      └─ EffectNode (Effect)               opacity: 0.5
```

同时完成 paint invalidation（本 div 首次加载 reason = `kJustCreated`，`display_item_client.h:26`）。

**本篇详见**：[第三篇 PrePaint](./prepaint.md)

### ④ Paint —— 显示列表

**入口**：`RunPaintLifecyclePhase`（`local_frame_view.cc:2954`）→ `PaintTree`（:3141）→ `PaintLayerPainter::Paint`（`paint_layer_painter.cc:287`）→ `BoxFragmentPainter::Paint`（`box_fragment_painter.cc:644`）→ … → `context.FillRect`（`box_painter_base.cc:1271`）。

**本 div 的产物**：

```
PaintArtifact
├─ DisplayItemList: [DrawingDisplayItem]
│    Id        = (div 的 client_id, kBoxDecorationBackground)
│    VisualRect = (0,0,100,100) 局部空间
│    record    = cc::PaintRecord[ DrawRectOp(SkRect(0,0,100,100), PaintFlags(#ff0000)) ]
└─ PaintChunks: [ PaintChunk ]
     id         = (div 的 client, kLayerChunk)
     properties = TransformNode(translate(-50px,0)) · EffectNode(opacity 0.5)
```

**关键性质**：绘制坐标是**局部空间**——translate/opacity 不在绘制指令里，在 chunk 的属性状态里。

**本篇详见**：[第四篇 Paint](./paint.md)

### ⑤ Compositing —— 分层决策

**入口**：`PushPaintArtifactToCompositor`（`local_frame_view.cc:3257`）→ `PaintArtifactCompositor::Update`（`paint_artifact_compositor.cc:1127`）→ `Layerizer::Layerize`。

**本 div 的归宿（关键结论）**：静态 `opacity: 0.5` + 2D `translate` **不构成 direct compositing reason**（只有 will-change、动画、3D transform 才算，`compositing_reason_finder.cc:416`）→ `DecompositeEffect`（`paint_artifact_compositor.cc:759`）剥掉 effect → chunk 合并进主内容层：

```
cc::DisplayItemList
  [ SaveOp
    TranslateOp(-50, 0)        ← translate 烘进显示列表 (paint_chunks_to_cc_layer.cc:301)
    SaveLayerAlphaOp(0.5)      ← opacity 烘进显示列表 (:734)
    DrawRecordOp[红矩形]       ← (:1136)
    ... ]
```

**本篇详见**：[第五篇 Compositing 与 Raster](./compositing.md)

### ⑥ Raster + Draw —— 像素与屏幕

- **Commit**：`LayerTreeHost::UpdateLayers`（`layer_tree_host.cc:956`）→ `ProxyImpl::ScheduledActionCommit`（`proxy_impl.cc:826`）→ `ActivateSyncTree`（`layer_tree_host_impl.cc:4007`）→ `RasterSource`；
- **Raster**：`TileManager::PrepareTiles`（`tile_manager.cc:673`）→ `RasterTaskImpl::RunOnWorkerThread`（:149）→ 软件：`RasterBufferProvider::PlaybackToMemory` → `DisplayItemList::Raster`（`display_item_list.cc:85`）→ SkCanvas 执行 `saveLayerAlpha(0.5) · translate(-50,0) · drawRect(red)`——**红色 50% 透明、左移 50px 的像素在此诞生**；GPU：`GpuRasterBufferProvider::RasterizeSource` → `RasterCHROMIUM`；
- **Draw**：`LayerTreeHostImpl::DrawLayers`（:2775）→ `GenerateCompositorFrame` → `SubmitCompositorFrame` → viz `Display::DrawAndSwap`（`display.cc:747`）→ `SurfaceAggregator::Aggregate` → `SkiaRenderer::DrawTileDrawQuad` → 屏幕。

**本篇详见**：[第五篇 Compositing 与 Raster](./compositing.md)

---

## 三、从浏览器进程到屏幕进程：两条流水线的接力

前五阶段（Blink 侧）都发生在**渲染进程主线程**，⑥ 中光栅发生在**光栅线程/GPU 进程**，合成发生在**viz 进程**：

```
渲染进程（主线程）              渲染进程（光栅线程）          viz 进程
① 样式 → ② 布局 → ③ PrePaint → ④ Paint → ⑤ 分层          Draw
                                 │  commit                    │
                                 └─→ impl 线程                │
                                     tile 光栅（软件/GPU）───→ 合成 → 屏幕
```

这个划分的意义：**主线程只负责"描述"，像素生成在线程外**——滚动、动画如果不动主线程数据（如合成器驱动的 transform 动画），每帧只需重新 draw，不用重跑①②③④。

---

## 四、本系列核心知识点一览

| # | 知识点 | 出处 |
|---|--------|------|
| 1 | 生命周期状态机：StyleAndLayout → CompositingInputs → PrePaint → Paint；分层在 Paint 之后，不是独立状态 | 本篇 §1 |
| 2 | ComputedStyle 的存储：Length / FillLayer / float / TransformOperations | 第二篇 §2 |
| 3 | LayoutNG-only：无 UpdateLayout 虚函数，分派 = `DetermineAlgorithmAndRun` → `BlockLayoutAlgorithm` | 第二篇 §4 |
| 4 | `width:100px → LayoutUnit(100)`：`MinimumValueForLength`（`length_functions.h:52`） | 第二篇 §4 |
| 5 | transform 不进布局：布局算法无 transform 分支，溢出传播时才应用 | 第二篇 §5 |
| 6 | stacking context：transform（computed_style.cc:2932）与 opacity（:2935）各自独立触发 | 第二篇 §6 |
| 7 | PrePaint 构建属性树：`PaintOffsetTranslation` + `Transform` + `Effect` 三层节点；div 无 clip | 第三篇 §3-5 |
| 8 | 失效机制：`kJustCreated` 初始 reason、`IsValid()`、简单值变化直推合成器 | 第三篇 §6 |
| 9 | 绘制坐标是局部空间，transform/opacity 在 chunk 属性状态里 | 第四篇 §7 |
| 10 | 背景绘制链：`PaintFillLayers → PaintFillLayerBackground → context.FillRect`（box_painter_base.cc:1271） | 第四篇 §3 |
| 11 | **静态 opacity/translate 不独立成层**：`HasDirectCompositingReasons` 只认 will-change/动画/3D | 第五篇 §2 |
| 12 | opacity 烘进 `SaveLayerAlphaOp(0.5)`、translate 烘进 `TranslateOp(-50,0)`，光栅时由 Skia 执行 | 第五篇 §3 |
| 13 | 无 SkPicture 中间产物：`DisplayItemList::Raster` 直接回放到 SkCanvas | 第五篇 §5 |

---

## 五、系列导航

| 篇目 | 文件 | 内容 |
|------|------|------|
| 一：总览 | `render-pipeline-overview.md`（本文） | 生命周期、六阶段产物、主线程/光栅/合成三线接力 |
| 二：Layout | `render-pipeline-layout.md` | 样式计算、LayoutBlockFlow、100×100 几何、stacking context |
| 三：PrePaint | `render-pipeline-prepaint.md` | PrePaintTreeWalk、属性树（transform/effect/clip）、失效、GeometryMapper |
| 四：Paint | `render-pipeline-paint.md` | PaintLayerPainter、背景绘制链、DisplayItem/PaintChunk/PaintArtifact |
| 五：Compositing 与 Raster | `render-pipeline-compositing-raster.md` | 分层决策、显示列表转换、tile 光栅、viz 合成 |

## 六、阅读建议

- **想知道"div 为什么这样显示"**：先读第二篇（几何）和第三篇（属性树），再看第四篇（怎么画）。
- **想优化性能**：重点读第三篇 §6（失效）和第五篇 §2（分层决策）——"负担转移"（烘进光栅 vs 独立成层）是本代码库渲染优化的核心机制。
- **对照 DevTools**：Performance 面板的 trace 事件名（StyleRecalc / Layout / PrePaint / Paint / Rasterize / Draw）与本文各阶段一一对应；Layers 面板可以验证第五篇的结论——默认下这个 div 不占独立层，加了 `will-change: transform` 后立刻多一层。

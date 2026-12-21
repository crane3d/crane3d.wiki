# Three.js GPU 资源释放问题分析、优化方案与测试计划

> 关联调研文档：[Crane3D Three.js 可视化架构与数据全生命周期调研](topics-visulizatoin)  
> 适用范围：`src/editor/`、`src/visual_model/`、`src/command/`、`src/commands/export/`、`__tests__/`

---

## 1. WebGL 架构合规性与冷/热路径分层原则

在制定修复方案前，先明确两个底层的 WebGL 约束，避免“堵住内存泄漏却引入渲染冲突或帧率下降”：

### 1.1 是否会与 GPU 显示流水线冲突？
- **底层无硬件竞态**：WebGL 运行在浏览器单线程事件循环中，GL 指令经由 Chromium Command Buffer 按严格 FIFO 顺序提交给 GPU 进程。`geometry.dispose()` / `texture.dispose()` 底层调用的 `gl.deleteBuffer` / `gl.deleteTexture` 在 WebGL 规范中属于**标记删除（Deferred Deletion）**——只要该资源仍在已提交但未执行完的 DrawCall 或 VAO 中被引用，驱动（ANGLE / D3D11 / Vulkan）会等该帧指令执行完毕后再真正回收显存，不会导致崩溃或读取悬空显存。
- **必须规避应用层时序冲突**：如果资源仍被 `Viewport.scene`、`OutlinePass.selectedObjects` 或 Undo/Redo 历史栈引用时就被提前 `dispose()`，下一帧绘制会触发无效重传、黑块或 WebGL Warning。因此所有释放必须满足两个前提：
  1. **引用计数归零**（既不在活跃场景，也不在任何有效 Memento 快照中）；
  2. **释放时机晚于视图更新信号**（在 `objectRemoved` / `historyChanged` 更新完 `OutlinePass.selectedObjects` 之后再执行 `dispose()`）。

### 1.2 冷路径 vs 热路径分层策略（避免降低 GPU 效率）
在 WebGL2 / ANGLE 后端下，每次 `dispose()` + 重建都会触发 `gl.deleteBuffer` → `gl.createBuffer` → `gl.bufferData`（显存重分配 + IPC 拷贝）→ 新建 VAO。因此必须按调用频率区别对待：

| 路径类型 | 典型场景 | 触发频率 | GPU 效率影响与最优策略 |
| :--- | :--- | :--- | :--- |
| **冷路径（低频）** | 撤销栈淘汰、清空/切换文档、实体彻底删除、删除参考图、OBJ 导出、命令结束 | 秒级 ~ 分钟级 | 直接 `dispose()` 几乎无性能损耗，且可防止显存累积导致驱动换页（Paging）或 OOM 掉帧。**策略：引用计数归零后立即 `dispose()`。** |
| **热路径（高频）** | 鼠标悬停边高亮（`hoverDelta` → `highlightEdges`）、交互拖拽预览（`GeometryFactory.doUpdate`） | **60Hz–120Hz** | 每帧 `create + dispose` 会造成 VBO/VAO 抖动、Command Buffer 压力和 JS TypedArray GC 卡顿。**策略：边高亮采用持久动态缓冲复用（`DynamicDrawUsage` + `instanceCount` + 2x 按需扩容）；拖拽预览保留即时释放并在后续评估帧尾缓冲池。** |

---

## 2. 问题总览与优先级

| 编号 | 优先级 | 路径类型 | 问题简述 | 涉及文件与行号 |
| :---: | :---: | :---: | :--- | :--- |
| **ISSUE-1** | **P0** | 冷路径 | 撤销栈淘汰与文档清空未释放 `visual.Item` GPU 缓冲 | `src/editor/History.ts:51-57`<br>`src/editor/GeometryDatabase.ts:249-252, 442-450` |
| **ISSUE-2** | **P0** | **热路径** | 悬停/选中边高亮每次触发都新建并丢弃 `LineSegmentsGeometry` | `src/visual_model/RenderedSceneBuilder.ts:266-272`<br>`src/visual_model/VisualModel.ts:448-454` |
| **ISSUE-3** | **P1** | 冷路径 | `Solid.dispose()` 遗漏懒加载克隆的 `this._outline` 几何体 | `src/visual_model/VisualModel.ts:86-99, 119-126` |
| **ISSUE-4** | **P1** | 冷路径 | 参考图 `ImageEmpty` 遗漏 `PlaneGeometry` 且误销毁共享纹理；`Images.clear()` 未释放纹理 | `src/editor/Empties.ts:42-46, 87-92, 122-126`<br>`src/editor/Images.ts:32-34` |
| **ISSUE-5** | **P2** | 冷路径 | `ExportFactory.doCommit()` 未释放临时几何体；Gizmo 几何体缺乏统一 `dispose()` | `src/commands/export/ExportFactory.ts:101-120`<br>`src/command/AbstractGizmo.ts:178-183` |

---

## 3. 逐项根因分析与详细修复方案

### ISSUE-1：正式几何体（`visual.Item`）随撤销栈与文档清空的引用计数释放（P0 · 冷路径）

#### 现状与根因
- `GeometryDatabase._removeItem()` 为支持 Undo/Redo，仅删除 Map 映射并释放 SMLib `HandleRef`，**保留 `visual.Item`** 由 `History` 的 `GeometryMemento.geometryModel` 继续引用。
- 当新操作清空 `_redoStack` 或执行 `History.clear()` 时，`GeometryMemento.dispose()`（`src/editor/History.ts:51-57`）只释放了 `handleModel`，**未对脱离引用的 `visual.Item` 调用 `view.dispose()`**。
- `GeometryDatabase.clear()`（第 442–450 行）与 `clearTemporaryObjects()`（第 249–252 行）直接 `clear()` 而未逐个 `dispose()`。

#### 修复方案：引入视图引用计数（镜像 `HandleRef` 设计）
1. 在 `GeometryDatabase` 中维护 `private readonly viewRefCounts = new Map<visual.Item, number>()`，提供 `retainView(view)` 与 `releaseView(view)`（归零时调用 `view.dispose()`）。
2. 全生命周期接入：
   - `insertItem()`：`retainView(view)`。
   - `_removeItem()`：`releaseView(view)`（若历史栈仍持有，计数 > 0，保证 Undo 完整）。
   - `saveToMemento()`：为快照内所有 `view` 执行 `retainView(view)`，将释放回调传给 `GeometryMemento`。
   - `restoreFromMemento(m)`：严格遵守**先 `retain` 目标快照，再 `release` 当前 `geometryModel`**，避免共享视图计数短暂归零。
   - `GeometryMemento.dispose()`：释放 `handleModel` 的同时，对快照内所有 `view` 执行 `releaseView(view)`。
   - `GeometryDatabase.clear()`：遍历当前 `geometryModel` 调用 `releaseView(view)` 后再 `clear()`。
   - `GeometryDatabase.clearTemporaryObjects()`：遍历 `temporaryObjects.children` 和 `phantomObjects.children` 执行 `dispose()` 后再 `clear()`。

```mermaid
stateDiagram-v2
    [*] --> ActiveDB: insertItem() [refCount = 1]
    ActiveDB --> ActiveAndHistory: saveToMemento() [refCount = 2]
    ActiveAndHistory --> HistoryOnly: _removeItem() [refCount = 1, 保留供Undo]
    HistoryOnly --> ActiveAndHistory: undo / restoreFromMemento() [refCount = 2]
    HistoryOnly --> Disposed: GeometryMemento.dispose() [refCount = 0 -> view.dispose()]
    ActiveDB --> Disposed: clear() [refCount = 0 -> view.dispose()]
    Disposed --> [*]
```

---

### ISSUE-2：边高亮热路径改为“持久动态缓冲复用 + 按需扩容”（P0 · 热路径）

#### 现状与根因
- `RenderedSceneBuilder.highlightEdges()`（`src/visual_model/RenderedSceneBuilder.ts:266-272`）在每次 `hoverDelta` / 选择变更时调用 `edgegroup.temp.clear()` 并通过 `edgegroup.slice(edges)` 新建 `LineSegmentsGeometry` 与 `LineSegments2`。
- 这导致两个问题：一是旧 `LineSegmentsGeometry` 未 `dispose()` 产生高频显存泄漏；二是即使简单补上 `dispose()`，60Hz–120Hz 鼠标移动时仍会每帧触发 `deleteBuffer + createBuffer + VAO 重建`。

#### 优化修复方案（WebGL 高性能复用模型）
放弃“每次重建 + 销毁”，在 `CurveGroup` 上为 `selected` 和 `hovered` 各维护 1 个**可复用的动态 `LineSegments2` 槽位**：

1. **动态缓冲槽位结构**（`CurveGroup` 内部封装 `HighlightEdgeBuffer`）：
   - 持有单个 `LineSegments2`、`LineSegmentsGeometry` 和容量字段 `capacitySegments`（初始按需分配，例如 64 段）。
   - 将底层 `InstancedInterleavedBuffer` 的 `usage` 设为 `THREE.DynamicDrawUsage`。
2. **高频更新路径（0 次 GL 分配/销毁）**：
   - 增加脏检查：若本次高亮的 `edges` 集合与上次完全一致，直接跳过更新。
   - 若 `edges.length === 0`：仅设置 `line.visible = false`（不销毁缓冲）。
   - 若目标总线段数 `segCount <= capacitySegments`：直接将 `this.line.geometry.attributes.instanceStart` 中对应区间的顶点坐标覆写到复用缓冲的 `Float32Array` 中，设置 `geometry.instanceCount = segCount`，置 `instanceStart.data.needsUpdate = true`（底层走 `gl.bufferSubData` 局部更新），并设 `line.visible = true`。
3. **2 倍按需扩容**：
   - 仅当 `segCount > capacitySegments` 时，才 `dispose()` 旧 `LineSegmentsGeometry` 并按 `Math.max(segCount, capacitySegments * 2)` 重建新缓冲。
4. **随实体销毁统一释放**：
   - 在 `CurveGroup.dispose()` 中统一释放 `selected` 与 `hovered` 槽位以及 `this.temp` 中所有残余几何体。

> **对比收益**：鼠标在复杂实体 1,000 条边上连续划过 10 秒时，GPU `createBuffer`/`deleteBuffer` 次数从 **~600 次降至 1–2 次**，彻底消除显存泄漏与 VAO/VBO 抖动。

---

### ISSUE-3：`Solid.dispose()` 遗漏 `this._outline` 克隆几何体修复（P1 · 冷路径）

#### 现状与根因
- `Solid.computeOutline()`（`src/visual_model/VisualModel.ts:86-99`）调用 `faces.geometry.clone()` 缓存在 `this._outline` 中；`Solid.dispose()`（第 119–126 行）未释放它。

#### 修复方案
在 `Solid.dispose()` 中遍历释放 `this._outline` 中的 `Mesh.geometry`（**不释放共享材质**）并置空 `this._outline = undefined`；同时确保在 `Viewport` 响应 `objectRemoved` / `historyChanged` 更新完 `OutlinePass.selectedObjects` 之后才触发实际 `dispose()`。

---

### ISSUE-4：参考图（`ImageEmpty`）与贴图缓存（`Images`）所有权分离（P1 · 冷路径）

#### 现状与根因
1. `ImageEmpty.dispose()`（`src/editor/Empties.ts:42-46`）遗漏 `this.plane.geometry.dispose()`，且直接调用 `material.map!.dispose()` 会破坏被 `Empties.duplicate()` 共享的同一份 `THREE.Texture`。
2. `Empties.delete()` 未接入撤销栈淘汰释放；`Images.clear()`（`src/editor/Images.ts:32-34`）仅清空 Map 未 `texture.dispose()`。

#### 修复方案
1. **明确所有权**：`Images` 唯一负责 `THREE.Texture` 的销毁（`Images.clear()` 遍历调用 `texture.dispose()`）；`ImageEmpty.dispose()` 仅释放自身独享的 `this.plane.geometry` 和 `this.plane.material`。
2. **接入引用计数**：为 `Empties` 与 `EmptyMemento` 增加与 ISSUE-1 相同的 `retainEmpty` / `releaseEmpty` 机制，在 `Memento.dispose()` 中调用 `this.empties.dispose()`。

---

### ISSUE-5：OBJ 导出提交与 Gizmo 几何体清理规范（P2 · 冷路径）

#### 修复方案
1. **`ExportFactory.doCommit()`**（`src/commands/export/ExportFactory.ts:101-120`）：用 `try ... finally` 释放 `objects` 内全部 `line.geometry`、`line.userData.geometry` 以及 `merged` 合并几何体。
2. **`AbstractGizmo`**：明确区分**模块级静态共享几何体**（如 `MiniGizmos.ts` 常量，禁止销毁）与**实例私有几何体**，在 `AbstractGizmo` 增加 `protected disposeGeometries()` 钩子，在命令结束清理时只释放实例私有几何体。

---

## 4. 质量保障：功能防回退、内存测试与交互性能/帧率测试体系

为确保修改**有效消除泄漏、无功能回退、且不牺牲甚至提升 CAD 核心交互流畅度**，建立与现有 `__tests__/MemoryManagement.test.ts`、`__tests__/Performance.test.ts` 互补的三层验证体系。

### 4.1 三档模型规模基准（Benchmark Fixtures）

测试必须同时覆盖小模型与大模型，避免“小模型通过但大模型卡顿或 OOM”：

| 规模档位 | 构成方式（自动化生成 + 真实样例） | 几何复杂度参考 | 重点验证目标 |
| :--- | :--- | :--- | :--- |
| **小模型（Small）** | 1–10 个基础实体（Box/Cylinder 布尔 + 倒角 + 草图曲线） | < 5,000 三角面<br>< 200 条边 | 绝对显存归零断言、高频操作极致低延迟、功能正确性。 |
| **中模型（Medium）** | 50–100 个实体（阵列 + 多面倒角 + 抽壳 + 2 张参考图） | 50k–150k 三角面<br>2,000–5,000 条边 | 日常主力建模体验：Snap、Hover、Gizmo 拖拽稳定 60 FPS。 |
| **大模型（Large）** | 300–500+ 个实体（复杂装配体 `.smb`/`.step` 或程序化网格阵列） | 500k–1.5M+ 三角面<br>15,000+ 条边 | 显存峰值控制、射线拾取与 Snap 延迟、大模型 Orbit/拖动帧率衰减底线。 |

---

### 4.2 三层测试架构

#### L1：Jest 无头单元测试（CI 每次提交必跑，防功能回退 + 精确释放计数）
新增 `__tests__/visual_model/ThreeResourceDisposal.test.ts`，在 JSDOM/Node 环境下通过 Spy 监控 `THREE.BufferGeometry.prototype.dispose`、`THREE.Material.prototype.dispose`、`THREE.Texture.prototype.dispose`：

1. **功能防回退用例（Regression Guards）**：
   - **Undo/Redo 安全性**：建体 → 删除 → Undo → 断言 `view.dispose()` **未被调用**，且恢复后的实体可正常访问 `geometry.attributes.position`、正常触发 `outline` 与 `highlightEdges`。
   - **共享纹理安全性**：`addImage()` → `duplicate()` 生成 2 个 `ImageEmpty` → 删除并淘汰其一 → 断言被删实例的 `PlaneGeometry` 与 `MeshBasicMaterial` 已 `dispose()`，而共享的 `THREE.Texture` **未被销毁**，另一实例仍可正常引用。
   - **全局共享材质保护**：执行多轮建体/删体/`Editor.clear()` 后，断言 `MaterialDatabase` 与 `GizmoMaterialDatabase` 的共享材质 `dispose` 未被误调用。
   - **边高亮边界正确性**：空集合 → 1 条边 → 50 条边 → 500 条边（触发 2x 扩容）→ 0 条边 → 切换实体，验证 `instanceCount`、`visible`、顶点坐标与扩容时旧缓冲释放次数精确匹配。
2. **精确生命周期闭环用例**：
   - `History` 覆盖 `_redoStack` 与 `History.clear()` 后，脱离引用的 `Solid` / `Curve3D` / `Region` / `ImageEmpty` 的 `dispose()` 恰好各调用 **1 次**。
   - `Solid.outline` 访问后再销毁 `Solid`，克隆几何体 `dispose()` 被调用 1 次。
   - `ExportFactory.doCommit()` 完成后，临时 `WireframeGeometry`、面 `BufferGeometry` 与 `merged` 全部 `dispose()`。

#### L2：真实 Electron + WebGLRenderer 内存与帧率自动化测试（PR / 夜间回归）
JSDOM 无法执行真实 WebGL 编译、VAO 绑定和驱动显存分配，必须通过真实 Electron 进程（或开发态内置 Benchmark Runner `tools/perf/viewport-benchmark.cjs`）采集真实图形指标：

- **显存与内存探针**：
  - `viewport.renderer.info.memory.geometries`（GPU 活跃几何体数）
  - `viewport.renderer.info.memory.textures`（GPU 活跃纹理数）
  - `viewport.renderer.info.render.calls` / `triangles` / `lines`（每帧 DrawCall 与图元数）
  - `process.memoryUsage().rss` 与 V8 `performance.memory.usedJSHeapSize`
  - `kernel.lifecycle.getHandleStats()`（确保内核句柄与 Three.js 视图同步归零）
- **帧率与交互延迟探针**：
  - 通过 `requestAnimationFrame` 记录连续 300 帧的 `frameDeltaMs`，输出 **平均 FPS、P50 / P95 / P99 帧耗时、掉帧率（> 20ms 帧占比）**；
  - 利用已有 `performance.mark('begin-hover')` / `performance.measure('hover')` 扩展埋点，分别统计 **拾取（GeometryPicker）/ 捕捉（SnapPicker）/ 高亮（RenderedSceneBuilder）/ 细分（SMLib）/ 渲染（composer.render）** 五段耗时占比。

#### L3：五大核心交互场景专项基准（直接衡量 CAD 用户体验）

| 场景 | 自动化操作脚本 | 核心采集指标 | 验收基线（A/B 对比修改前） |
| :--- | :--- | :--- | :--- |
| **1. 高频边/面 Hover 扫掠** | 在小/中/大模型视口中，按网格路径派发 500 次 `pointermove` 连续扫过实体边与面 | `geometries` 增量、`hover` 单次 P95 耗时、扫掠期间 FPS | `geometries` 增长为 **0**（扩容外）；单次 `hover` P95 耗时不劣化（预期下降 30%+）；中模型 ≥ 55 FPS。 |
| **2. Snap 捕捉交互** | 启动 `LineCommand` / `MoveCommand`，开启全部 Snap（端点/中点/交点/面/轴），在密集拓扑区域连续移动光标 300 步 | `SnapPicker` P95 耗时、`AxisSnap`/`SnapIndicator` 残留数、捕捉期 FPS | 捕捉结束 `helpers.scene.children` 归零、`geometries` 无持续增长；中模型捕捉 P95 帧耗时 < 16.7ms，大模型无明显掉帧卡顿。 |
| **3. Gizmo 连续拖动预览** | 选中实体/面执行 `Move` / `Extrude` / `Fillet`，模拟 120 帧连续拖拽 `pointermove` → Esc 取消，再重复 120 帧 → Enter 提交 | 拖动期 `geometries` 峰值波动、拖动 FPS（拆分 SMLib vs Three.js 耗时）、结束归零 | 拖动期 `geometries` 稳定在 `基线 + 1~2`（不随帧数攀升）；取消或提交后瞬时回落至基线；Three.js 侧单帧开销 < 3ms。 |
| **4. 视口轨道导航（Orbit/Zoom/X-Ray）** | 在无选中 / 选中 1 体 / 选中 50 体 + 开启 X-Ray 状态下，连续旋转缩放 300 帧 | P50/P95/P99 帧耗时、DrawCall、`OutlinePass` 耗时 | 与修改前相比帧率波动 ≤ ±2%（无性能回退），`geometries`/`textures` 恒定不变。 |
| **5. 200 轮建模+撤销+切文档压力测试** | 循环 200 轮：`建体 → 布尔/倒角 → 扫掠 Hover → 设材质 → 删体 → Undo → Redo → 新操作清 Redo 栈`，末尾执行 `Editor.clear()` | `geometries`、`textures`、RSS 增长率、`activeBrepCount` | 结束时 `geometries` / `textures` 严格回到基线（Δ = 0）；`activeBrepCount === 0`；预热后 RSS 无单调线性上升趋势。 |

---

## 5. 分阶段执行计划

| 阶段 | 目标与任务 | 涉及文件 | 验收标准 |
| :--- | :--- | :--- | :--- |
| **Phase 0：建立基准探针与基线数据**（0.5 天） | 1. 搭建 `ThreeResourceDisposal.test.ts` 与 Electron 基准脚本<br>2. 在**修改前**跑通小/中/大模型 5 大场景并留存基线 JSON（记录当前泄漏速率与 FPS） | `__tests__/visual_model/ThreeResourceDisposal.test.ts`<br>`tools/perf/viewport-benchmark.cjs` | 可复现当前 ISSUE-1/2/3/4 的 `geometries`/`textures` 泄漏数字，并拿到修改前 FPS/P95 基线。 |
| **Phase 1：热路径复用与局部缺陷修复**（1.5 天） | 1. 修复 **ISSUE-2**（`CurveGroup` 持久动态缓冲复用 + `instanceCount` + 2x 扩容）<br>2. 修复 **ISSUE-3**（`Solid.dispose()` 释放 `_outline`）<br>3. 修复 **ISSUE-5a**（`ExportFactory.doCommit()` `finally` 释放） | `VisualModel.ts`<br>`RenderedSceneBuilder.ts`<br>`ExportFactory.ts` | 场景 1（Hover 扫掠）`geometries` 增量归零且帧率持平或提升；L1 单测全绿。 |
| **Phase 2：几何视图与撤销栈引用计数闭环**（1.5–2 天） | 1. 修复 **ISSUE-1**（`GeometryDatabase` + `GeometryMemento` 引用计数）<br>2. 修复 `clear()` / `clearTemporaryObjects()` 及与 `OutlinePass` 的释放顺序 | `GeometryDatabase.ts`<br>`History.ts`<br>`Viewport.tsx`（如需信号顺序护栏） | 场景 5（200 轮建模+撤销+清文档）`geometries` 严格归零；Undo/Redo 功能防回退用例全绿。 |
| **Phase 3：参考图与纹理生命周期闭环**（1 天） | 1. 修复 **ISSUE-4**（`ImageEmpty` 与 `Images` 所有权分离 + `EmptyMemento` 引用计数） | `Empties.ts`<br>`Images.ts`<br>`History.ts` | 复制参考图删其一贴图不失效；`Editor.clear()` 后 `textures` 严格归零。 |
| **Phase 4：Gizmo 清理规范、全量 A/B 验收与文档同步**（1 天） | 1. 修复 **ISSUE-5b**（`AbstractGizmo.disposeGeometries()`）<br>2. 在小/中/大模型上运行完整 5 场景 A/B 对比（修改前 vs 修改后）<br>3. 同步更新 `docs/deisgn/03-editor-database-and-history.md` 与 `docs/deisgn/04-viewport-and-rendering.md` | `AbstractGizmo.ts`<br>相关 `*Gizmo.ts`<br>`docs/deisgn/*.md` | 1. 全量 Jest 单测与 UI 测试通过。<br>2. A/B 报告确认：内存/显存泄漏归零，且 Snap/Hover/拖动/Orbit 在小/中/大模型上 P95 帧率无回退。 |

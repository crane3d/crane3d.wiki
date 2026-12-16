# 06. 命令系统、建模算子与 3D Gizmo 交互

> 核心源码：`src/command/*`, `src/commands/GeometryCommands.ts`, `src/commands/**/*Factory.ts`, `src/commands/**/*Gizmo.ts`, `tools/audit-three-geometry.cjs`

## 1. 基于 `CancellablePromise` 的命令协程模型

CAD 建模命令通常包含多阶段交互（例如：`Loft` 依次选择截面 -> 调整连续性 -> 确认或取消）。Crane3D 使用 **`CancellablePromise`**（`src/util/CancellablePromise.ts`）将多步交互写为线性 `async/await` 协程：

* **资源自动注册与清理 (`CancellableRegistor.ts`)**：命令运行期间创建的临时预览、3D Gizmo、浮动对话框（`<crane3d-dialog>`）与键盘监听均注册到当前 `Command` 上下文中。
* **中断与回滚语义**：按 `Esc`、右键取消或启动新命令时，`CommandExecutor` 调用 `cancel()` 向上传播中断信号，销毁临时预览与 Gizmo 并恢复 `GeometryDatabase` 原状。
* **Quasimode（准模式，`Quasimode.ts`）**：支持在主命令运行期间临时切入子交互模式，完成后无缝返回主命令协程。

## 2. Command-Factory 分离与 `GeometryFactory` 状态机

所有建模工具（`src/commands/<tool>/`）严格分离 **交互控制（Command）**、**几何计算（GeometryFactory）**、**视口操纵器（Gizmo）** 与 **参数对话框（Dialog）**，全部通过 `IKernel` / `HandleRef` 调用 SMLib，且所有几何逻辑严格脱离 Three.js 几何计算依赖（由 `tools/audit-three-geometry.cjs` 静态审计保障）：

```mermaid
stateDiagram-v2
    [*] --> none
    none --> updating: update()
    failed --> updating: update()
    updated --> updating: update()
    updating --> failed: error
    updating --> updated: success
    none --> committed: commit()
    updated --> committed: commit()
    failed --> committed: commit()
    updating --> committed: commit()
    none --> cancelled: cancel()
    updated --> cancelled: cancel()
    failed --> cancelled: cancel()
    updating --> cancelled: cancel()
    committed --> [*]
    cancelled --> [*]
```

* **`update()`**：通过 `getKernelQueue()`（带 `channelId` 预览抢占）异步调用 SMLib 算子生成临时几何体与幻影参考体，并派发 `factoryUpdated`。
* **`commit()`**：提交最终 `HandleRef` 至 `GeometryDatabase` 并释放工厂内部临时句柄。
* **`cancel()`**：清理临时/幻影对象并恢复原始模型。
* **组合工厂 (`MultiFactory` & `FactoryBuilder`)**：通过 `@delegate` 装饰器批量代理多选对象的并行建模操作。

### 2.1 交互拖拽内核错误韧性与亚公差保护
* **统一内核异常标签 (`KernelOperationError`)**：全部 24 个建模工厂与 `GeometryDatabase` 曲线采样统一抛出带 `isKernelError = true`（及可选 `failingTopologyIds`）的 `KernelOperationError`，由 `GeometryFactory.notifyOfError()` 优雅吞吐瞬态预览失败；`GeometryFactory.update()` 在 `updating` 并发分支中亦对 `doPhantoms()` 做异常隔离，避免快速鼠标拖拽期间出现未捕获异常或卡死。
* **亚公差 (`< 1e-4`) 退化防护**：`ExtrudeFactory`、`CylinderFactory`、`FilletFactory`、`ThinSolidFactory`、`ExtrudeSurfaceFactory` 等在极小拖拽距离下直接按 `NoOpError` 短路，避免将退化微几何体送入 SMLib 布尔/网格化管线；临时/幻影 `HandleRef` 在 `finally` 块中确定性释放。
* **回归守护**：`__tests__/commands/KernelErrorResilience.test.ts` 对全部 `src/commands/**/*Factory.ts` 执行静态与运行时韧性校验。

## 3. 创建命令与自动面域提取

| 类别 | 代表命令 | 底层 SMLib 能力 |
| :--- | :--- | :--- |
| **圆与圆弧** | `CenterCircle`、`TwoPointCircle`、`ThreePointCircle`、`CenterPointArc`、`ThreePointArc` | `kernel.curves.createCircle` / `createArc` / `createArc3Pt` |
| **椭圆与多边形** | `CenterEllipse`、`ThreePointEllipse`、`Polygon` | `kernel.curves.createEllipse` / `createPolygon` |
| **矩形与长方体** | `CenterRectangle`、`CornerRectangle`、`ThreePointRectangle`、`CenterBox`、`CornerBox`、`ThreePointBox` | `kernel.curves.createRectangle` / `kernel.primitives.createBox` |
| **曲线与螺旋线** | `Line`、`Curve`、`Spiral`、`CharacterCurve` | `createLine` / `createInterpolatedSpline` / `createSpiral` |
| **基本实体** | `Sphere`、`Cylinder` | `kernel.primitives.createSphere` / `createCylinder` |

当生成 2D 共面曲线时，`PlanarCurveDatabase` 与 `RegionManager` 调用 6 阶段 2D DCEL `PlanarRegionExtractor` 自动切割最小闭合环并创建 `PlaneInstance<Region>`（标记为 `automatics`），可直接选中执行拉伸。

## 4. 实体修改、布尔运算与拉伸扫掠

### 4.1 布尔与切割 (`src/commands/boolean/`)
* **`BooleanFactory` / `MovingBooleanFactory` / `MultiBooleanFactory`**：调用 SMLib `booleanUnion` / `booleanSubtract` / `booleanIntersect`（含 `transformHandle` 位移与 CoW 克隆，并拒绝退化空并集输出）。
* **`PossiblyBooleanFactory`**：结合 `getBoundingBox` AABB 粗筛与 `booleanIntersect` 体积/面积校验，实现新建基本体或拉伸时自动与相交实体执行并/差/交集。
* **`CutFactory` / `SplitFactory` / `MultiCutFactory`**：调用原生 SMLib `cutBrep` 与 `imprintBrep`，支持半空间平面切割、闭合曲面切割与单面印刻。
* **幻影颜色编码 (`BooleanPhantomStrategy`)**：Difference 差集工具体为**红色**、Intersect 交集为**绿色**、Union 并集为**蓝色**半透明幻影。

### 4.2 拉伸、旋转、扫掠、放样与抽壳
* **拉伸 (`ExtrudeFactory`)**：支持 `CurveExtrudeFactory`、`RegionExtrudeFactory`、`FaceExtrudeFactory`（含 `pushPullPlanarFace` 与 `extrude` 双向/拔模/薄壁）及 `PossiblyBooleanExtrudeFactory` 联合布尔拉伸。
* **高级特征**：`RevolutionFactory`（旋转 + `offsetBrep` 厚度）、`SweepFactory` / `PipeFactory` / `EvolutionFactory`（`curveSweep` / `pipeSweep`）、`LoftFactory`（`loftCurves`）、`ThinSolidFactory`（`shellSolid`）、`SlotFactory`（沿外法向向内切槽与底边圆角）、`ArrayFactory`（矩形/径向阵列）。

### 4.3 轮廓编辑、面修改与镜像对称
* **轮廓编辑 (`src/commands/modify_contour/`)**：`ModifyContourPointFactory`（移动/缩放/旋转/删除控制点）、`ModifyContourSegmentFactory`（段偏移与邻接求交）、`ContourFilletFactory`（拐角圆弧裁剪）与 `ViewportMoveControlPointCommand`。
* **面与边修改 (`src/commands/modifyface/`, `src/commands/fillet/`)**：`OffsetFaceFactory`（`offsetBrep` / `pushPullPlanarFace`）、`DraftSolidFactory`（`draftExtrude` / 倾斜半空间裁剪）、`FilletFactory`（圆角/倒角模式切换与 `removeFillet` 删圆角）。
* **镜像与对称 (`src/commands/mirror/`)**：`MirrorFactory`（调用 `mirrorHandle` 支持实体与曲线）与 `SymmetryFactory`（组合 `shouldCut` 与 `shouldUnion` 实现切割/镜像/合并 4 种模式）。

## 5. 3D 变换 Gizmo 体系 (`src/command/AbstractGizmo.ts`, `src/commands/translate/`)

所有复合操纵器均继承自 `CompositeGizmo`，遵循统一轴色编码（**X=红、Y=绿、Z=蓝、XY=黄、YZ=青、XZ=品红、屏幕/等比=白**），并由 `AdvancedGizmoTriggerStrategy` 区分点击与拖拽阈值：

| 复合 Gizmo | 子组件构成 | 状态机与辅助器 |
| :--- | :--- | :--- |
| **`MoveGizmo`** | 3× `MoveAxisGizmo` + 3× `PlanarMoveGizmo` + `CircleMoveGizmo` | `VectorStateMachine`、`AxisHelper` |
| **`RotateGizmo`** | 3× `AxisAngleGizmo` + `AngleGizmo` + 背面遮挡器 | `QuaternionStateMachine`、`NumberHelper` |
| **`ScaleGizmo`** | 3× `ScaleAxisGizmo` + 3× `PlanarScaleGizmo` + `CircleScaleGizmo` | `MagnitudeStateMachine`、`DashedLineMagnitudeHelper` |
| **`FilletSolidGizmo`** | 主半径手柄、倒角角度手柄与多点变半径控制点 | 实时联动 `FilletDialog` |

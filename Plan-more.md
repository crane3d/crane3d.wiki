**审核结论：目前仍有大量几何建模命令使用 Three.js 参与几何计算，尚未完全实现 SMLib 负责几何建模、Three.js 负责显示的架构。**

本次审核基于当前 `master` 分支，提交 `cded9b89`，并在此基础上对 `docs/cmds/` 目录下的全部 73 个几何建模命令（含已迁入 `src/commands/modify_contour/ViewportMoveControlPointCommand.ts` 的视口拖拽控制点命令）及其关联的 49 个 Factory 进行了逐一扫描与接口需求提取。

## 一、整体统计

通过 TypeScript 静态分析及转译后的运行时依赖检查，得到以下结果。

| 范围 | 文件总数 | 引用 Three.js | 运行时依赖 Three.js |
|---|---:|---:|---:|
| Factory 建模工厂 | 48 | 34 | 29 |
| Command 命令 | 38 | 19 | 16 |
| commands 全部文件 | 155 | 73 | 65 |

其中约 **60% 的建模工厂存在 Three.js 运行时直接依赖**。这些依赖包含几何计算、参数处理和显示辅助，不能全部视为几何内核问题。

## 二、明确存在的几何计算问题

以下是已经核实的典型案例。

| 优先级 | 建模功能 | Three.js 参与的计算 | 代码位置 |
|---|---|---|---|
| P0 | 捕捉交点 | 无限直线求交、平行判断、距离容差 | `src/editor/curves/CrossPointDatabase.ts:20` |
| P0 | 三点圆 | 外接圆圆心、法向、半径 | `src/commands/circle/CircleFactory.ts:18` |
| P0 | 圆弧 | 方向、象限、夹角 | `src/commands/arc/ArcFactory.ts:21` |
| P0 | 椭圆 | 长短轴、法向、短半径 | `src/commands/ellipse/EllipseFactory.ts:12` |
| P0 | 切割 | 切割平面、包围盒相交判断 | `src/commands/boolean/CutFactory.ts:68` |
| P1 | 矩形 | 正交基、角点、法向 | `src/commands/rect/RectangleFactory.ts:23` |
| P1 | 长方体 | 局部坐标系、方向、变换 | `src/commands/box/BoxFactory.ts:80` |
| P1 | 轮廓编辑 | 偏移方向、顶点位置重算 | `src/commands/modify_contour/ModifyContourSegmentFactory.ts:116` |
| P1 | 轮廓圆角 | 顶点去重、夹角、旋转轴 | `src/commands/modify_contour/ContourFilletFactory.ts:208` |
| P2 | 阵列 | 平移、旋转矩阵生成 | `src/commands/array/ArrayFactory.ts:79` |
| P2 | 镜像 | 镜像平面、偏移方向 | `src/commands/mirror/MirrorFactory.ts:129` |

### 特别发现：选点求交出现了回退

之前实现的 SMLib 原生 `intersectAxes` 接口，在当前版本中已经找不到了。

目前 `src/editor/curves/CrossPointDatabase.ts:20` 又使用 Three.js 自行计算直线交点：

```typescript
const w = new THREE.Vector3().subVectors(a.origin, b.origin);
const bDot = d1.dot(d2);
const denom = 1 - bDot * bDot;
if (denom < 1e-10) return undefined;
```

Git 历史显示，`intersectAxes` 接口在 `4b4d12c0` 中被移除。

**建议优先恢复原生 SMLib 求交能力。**

## 三、目前哪些功能已经使用 SMLib

部分命令已经正确调用 SMLib 创建最终几何对象。

| 功能 | SMLib 接口 |
|---|---|
| 直线 | `curves.createLine()` |
| 三点圆弧 | `curves.createArc3Pt()` |
| 圆 | `curves.createCircle()` |
| 椭圆 | `curves.createEllipse()` |
| 平面投影 | `curves.projectCurveToPlane()` |
| 布尔运算 | `solids.booleanUnion/Subtract/Intersect()` |
| 镜像 | `solids.mirrorHandle()` |
| 切割 | `solids.cutBrep()` |
| 曲线求交 | `queries.intersectCurves()` |

问题在于部分命令的关键几何参数仍由 Three.js 预先计算。

例如三点圆目前的执行流程：

```text
用户选择三个点
    ↓
Three.js 计算圆心、半径、法向
    ↓
SMLib createCircle
    ↓
生成曲线 HandleRef
```

建议调整为：

```text
用户选择三个点
    ↓
SMLib createCircle3Pt
    ↓
SMLib 求解圆心、半径、法向及退化条件
    ↓
生成曲线 HandleRef
    ↓
Three.js 显示
```

## 四、建议明确架构边界

| 功能 | 应由谁负责 |
|---|---|
| NURBS 曲线、曲面 | SMLib |
| B-Rep 拓扑 | SMLib |
| 几何求交、投影、距离 | SMLib |
| 圆心、半径、法向求解 | SMLib |
| 精确捕捉、切点、交点 | SMLib |
| 几何容差、退化判断 | SMLib |
| 实体布尔、倒角、拉伸 | SMLib |
| 相机、视口 | Three.js |
| WebGL 渲染 | Three.js |
| Gizmo、辅助线显示 | Three.js |
| 鼠标交互、屏幕坐标转换 | Three.js |

## 五、现有审计工具的不足

之前的 `tools/audit-kernel.cjs` 主要检查旧 C3D 兼容接口。即使旧接口引用全部清零，仍可能存在大量 Three.js 自行实现的几何算法。

建议增加专项审计工具 `tools/audit-three-geometry.cjs`，重点检查：

- `crossVectors`、`dot`、`angleTo`
- `distanceTo`、`projectOnPlane`
- `THREE.Plane`、`THREE.Box3`
- `THREE.Ray`、`THREE.Line3`
- `Math.acos`、`Math.atan2` 等几何公式
- 自行实现的求交、投影、拟合和容差判断
- 采样后重新构造精确曲线的操作

---

## 六、全部 73 个几何建模命令全量扫描结果

基于 `docs/cmds/` 目录下全部 **73 个**命令文档及其对应的源文件与 49 个关联 Factory 文件，通过 TypeScript AST 逐一扫描，区分 **“Three.js 几何计算”** 与 **“仅用于视口/Gizmo 朝向定位的合法显示逻辑”**，结果如下：

### 6.1 存在 Three.js 几何计算、需迁移至 SMLib 的命令（39 个）

| 分类 | 命令列表 | 涉及源文件 / Factory | 现有 Three.js 几何计算内容 |
|---|---|---|---|
| 基础曲线（11） | `CenterCircleCommand`, `TwoPointCircleCommand`, `ThreePointCircleCommand`, `CenterPointArcCommand`, `CenterEllipseCommand`, `ThreePointEllipseCommand`, `CenterRectangleCommand`, `CornerRectangleCommand`, `ThreePointRectangleCommand`, `PolygonCommand`, `SpiralCommand` | `CircleFactory.ts`, `ArcFactory.ts`, `EllipseFactory.ts`, `RectangleFactory.ts`, `PolygonFactory.ts`, `SpiralFactory.ts` | 外接圆圆心/法向/半径、两点圆中点与水平垂直定向、圆弧象限与 `Math.atan2` 夹角、椭圆长短轴/法向叉积、矩形 `Matrix4` 正交基与角点、正多边形半径/模式换算、螺旋线轴向/径向退化与锥角计算、`EditCircleFactory` 用 `Box3` 估算圆心半径 |
| 基础实体（4） | `CenterBoxCommand`, `CornerBoxCommand`, `ThreePointBoxCommand`, `CylinderCommand` | `BoxFactory.ts`, `CylinderFactory.ts` | 盒体局部右手坐标系 `Matrix4.makeBasis`、轴对齐判断、高度法向重定向；圆柱高度向量、半径与退化检查 |
| 布尔 / 切割 / 镜像 / 孔槽 / 拔模（7） | `BooleanCommand`, `CutCommand`, `MirrorCommand`, `FreestyleMirrorCommand`, `SlotCommand`, `DraftSolidCommand`, `FreestyleDraftSolidCommand` | `BooleanFactory.ts`, `CutFactory.ts`, `MirrorFactory.ts`, `SlotFactory.ts`, `DraftSolidFactory.ts`, `BooleanCommand.ts`, `MirrorCommand.ts` | 布尔对象质心（`Box3`）与工具体平移矩阵；切割平面与 `Box3.intersectsBox`、曲线切割构造半空间包围盒、面分割两平面交线求解；镜像对称平面偏移、8 顶点点积半空间裁剪判断；槽口局部坐标系构建与遍历边 `1e-3` 容差筛选底边；拔模用 `crossVectors` + `pushPullPlanarFace` + `cutBrep` 模拟而非直接调用原生拔模 |
| 轮廓编辑（8） | `ModifyContourCommand`, `MoveControlPointCommand`, `MoveControlPointCommand (ViewportMoveControlPointCommand.ts)`, `RotateControlPointCommand`, `ScaleControlPointCommand`, `FreestyleMoveControlPointCommand`, `FreestyleRotateControlPointCommand`, `FreestyleScaleControlPointCommand` | `ContourFilletFactory.ts`, `ModifyContourSegmentFactory.ts`, `ModifyContourPointFactory.ts` | 轮廓顶点 `distanceTo` 去重、线段重建、逐角 `Math.acos(dot)` 与 `crossVectors` 求角平分线与旋转轴；轮廓段平面法向估算、偏移方向叉积与顶点平移；控制点平移/旋转/缩放目标坐标计算 |
| 变换 / 放置 / 阵列（9） | `MoveItemCommand`, `RotateItemCommand`, `ScaleItemCommand`, `FreestyleMoveItemCommand`, `FreestyleRotateItemCommand`, `FreestyleItemScaleCommand`, `PlaceCommand`, `RadialArrayCommand`, `RectangularArrayCommand` | `TranslateCommand.ts`, `FreestyleTranslateCommand.ts`, `TranslateItemFactory.ts`, `PlaceFactory.ts`, `ArrayFactory.ts`, `RadialArrayCommand.ts`, `RectangularArrayCommand.ts` | 选中对象质心（`Box3.expandByObject/getCenter`）；自由旋转角度/参考轴四元数投影计算；平移/绕轴旋转/缩放/对齐放置的 `Matrix4` 与 `Quaternion` 复合矩阵构建；矩形/环形阵列的平移与旋转矩阵生成 |

> **公共底层模块补充**：`src/editor/curves/CrossPointDatabase.ts` 中的 `intersectInfiniteLines`（Three.js 点积/叉积求交）与 `intersectLineWithHandle`（`Box3` 估算有限线段再求交）影响所有绘图命令的捕捉交点，列为 P0 优先修复。

### 6.2 已无 Three.js 几何计算（干净或仅用于 Gizmo/渲染定位）的命令（34 个）

- **已直接走 SMLib 内核的建模命令（20 个）**：`BridgeCurvesCommand`、`CharacterCurveCommand`、`CurveCommand`、`LineCommand`、`JoinCurvesCommand`、`MultilineCommand`、`TrimCommand`、`ThreePointArcCommand`、`SphereCommand`、`ExtrudeCommand`、`RevolutionCommand`、`EvolutionCommand`、`PipeCommand`、`LoftCommand`、`FilletSolidCommand`、`ThinSolidCommand`、`ExtensionShellCommand`、`OffsetCurveCommand`（仅回退质心用到 `Box3`，迁入查询接口即可）、`DuplicateCommand`、`RebuildCommand`。
- **删除 / 面修改 / 入口分发命令（14 个）**：`DeleteCommand`、`RemoveItemCommand`、`RemoveFaceCommand`、`RemoveEdgeCommand`、`RemoveControlPointCommand`、`PurifyFaceCommand`、`ModifyFaceCommand`、`ActionFaceCommand`、`OffsetFaceCommand`、`RefilletFaceCommand`、`MoveCommand`、`RotateCommand`、`ScaleCommand`、`ShellCommand`。
- 说明：`ExtrudeCommand`、`LoftCommand`、`PipeCommand`、`RevolutionCommand`、`ThinSolidCommand`、`CylinderCommand` 中出现的 `gizmo.quaternion.setFromUnitVectors(...)` 仅用于设置 3D 视口中 Gizmo 控件的显示朝向，属于 Three.js 渲染与交互边界，**保留不迁移**。

---

## 七、去除 Three.js 几何依赖所需新增的 SMLib 封装接口清单

以下接口需同步扩展至 `src/kernel/interfaces.ts`、`src/kernel/smlib/binding.ts`、`src/kernel/smlib/*.ts` 以及底层 C++ N-API 绑定 `addon.cc`（同步更新 `src/kernel/mock/` 测试桩）。

### 7.1 `IKernelQueries`（公共求交、包围盒与平面分类 — P0）

| # | 接口名称 | 接口签名（TypeScript） | 替代的 Three.js 计算 | 对应模块 / 命令 |
|---:|---|---|---|---|
| Q1 | `intersectLines` | `intersectLines(params: { originA: Vec3; dirA: Vec3; originB: Vec3; dirB: Vec3; tolerance?: number }): KernelResult<{ point: Vec3; tA: number; tB: number } \| null>` | 恢复 `4b4d12c0` 移除的 `intersectAxes`，替代 `intersectInfiniteLines` | `CrossPointDatabase.ts`（全绘图命令捕捉） |
| Q2 | `intersectLineCurve` | `intersectLineCurve(params: { origin: Vec3; direction: Vec3; curveHandle: RawHandle; tolerance?: number }): KernelResult<Array<{ point: Vec3; tLine: number; tCurve: number }>>` | 替代 `intersectLineWithHandle` 中用 `Box3` 估算线段再求交 | `CrossPointDatabase.ts` |
| Q3 | `intersectPlanes` | `intersectPlanes(params: { originA: Vec3; normalA: Vec3; originB: Vec3; normalB: Vec3; tolerance?: number }): KernelResult<{ origin: Vec3; direction: Vec3 } \| null>` | 替代 `SplitFaceFactory` 中手写平面-平面交线叉积与行列式求解 | `CutCommand` (`CutFactory.ts`) |
| Q4 | `classifyBrepAgainstPlane` | `classifyBrepAgainstPlane(params: { handle: RawHandle; planeOrigin: Vec3; planeNormal: Vec3; tolerance?: number }): KernelResult<'front' \| 'back' \| 'spanning'>` | 替代 `THREE.Plane.intersectsBox` 及 8 顶点点积半空间判断 | `CutCommand`, `MirrorCommand`, `FreestyleMirrorCommand` |
| Q5 | `getCombinedBoundingBox` | `getCombinedBoundingBox(handles: readonly RawHandle[]): KernelResult<BoundingBox3 & { center: Vec3; size: Vec3 }>` | 替代 `THREE.Box3.setFromObject / expandByObject / getCenter` 计算对象质心与尺寸 | `BooleanCommand`, `Move/Rotate/ScaleItemCommand`, `Freestyle*Command`, `Radial/RectangularArrayCommand`, `OffsetCurveCommand`, `CircleFactory` |

### 7.2 `IKernelCurves`（基础曲线图元与轮廓编辑 — P0/P1）

| # | 接口名称 | 接口签名（TypeScript） | 替代的 Three.js 计算 | 对应命令 |
|---:|---|---|---|---|
| C1 | `createCircle3Pt` | `createCircle3Pt(params: { p1: Vec3; p2: Vec3; p3: Vec3 }): KernelResult<RawHandle>` | 替代 `computeCircumcircle` 外接圆圆心/法向/半径及共线容差 | `ThreePointCircleCommand` |
| C2 | `createCircle2Pt` | `createCircle2Pt(params: { p1: Vec3; p2: Vec3; normal: Vec3 }): KernelResult<RawHandle>` | 替代两点圆中点、半径与法向定向计算 | `TwoPointCircleCommand`, `CenterCircleCommand` |
| C3 | `createArcCenterStartEnd` | `createArcCenterStartEnd(params: { center: Vec3; start: Vec3; end: Vec3; normalHint?: Vec3 }): KernelResult<RawHandle>` | 替代 `CenterPointArcFactory` 中 `crossVectors`/`dot`/`Math.atan2` 象限夹角计算 | `CenterPointArcCommand` |
| C4 | `createEllipseFromPoints` | `createEllipseFromPoints(params: { center: Vec3; majorPoint: Vec3; minorPoint: Vec3 }): KernelResult<RawHandle>` | 替代 `createEllipseFromPoints` 长短轴/法向叉积与短半径投影 | `CenterEllipseCommand`, `ThreePointEllipseCommand` |
| C5 | `createRectangle3Pt` | `createRectangle3Pt(params: { p1: Vec3; p2: Vec3; p3: Vec3 }): KernelResult<RawHandle>` | 替代 `ThreePointRectangleFactory.orthogonal` 正交基与角点计算 | `ThreePointRectangleCommand` |
| C6 | `createRectangleFromCorners` | `createRectangleFromCorners(params: { corner1: Vec3; corner2: Vec3; planeNormal: Vec3; upHint?: Vec3 }): KernelResult<RawHandle>` | 替代 `CornerRectangleFactory` / `CenterRectangleFactory` 中 `Matrix4` 逆变换求角点 | `CornerRectangleCommand`, `CenterRectangleCommand` |
| C7 | `createPolygonFromCenterPoint` | `createPolygonFromCenterPoint(params: { center: Vec3; vertexPoint: Vec3; normal: Vec3; sides: number; inscribed?: boolean }): KernelResult<RawHandle>` | 替代多边形半径、旋转起始角及内切/外接模式换算 | `PolygonCommand` |
| C8 | `createSpiralFromPoints` | `createSpiralFromPoints(params: { axisStart: Vec3; axisEnd: Vec3; startPoint: Vec3; turns: number; taperAngleRad?: number }): KernelResult<RawHandle>` | 替代螺旋线轴向归一化、径向退化回退与锥度 `radiusEnd` 计算 | `SpiralCommand` |
| C9 | `getContourCornerInfo` | `getContourCornerInfo(params: { handle: RawHandle }): KernelResult<Array<{ origin: Vec3; bisector: Vec3; axis: Vec3; angleRad: number; maxRadius: number }>>` | 替代 `ContourFilletFactory` 控制点去重、`Math.acos(dot)`、`crossVectors` 求角平分线 | `ModifyContourCommand` |
| C10 | `filletContourVertices` | `filletContourVertices(params: { handle: RawHandle; vertexRadii: ReadonlyArray<{ vertexIndex: number; radius: number }> }): KernelResult<RawHandle>` | 替代手动拆线段、逐角 `filletCurves` 再 `joinCurves` | `ModifyContourCommand` |
| C11 | `offsetContourSegment` | `offsetContourSegment(params: { handle: RawHandle; segmentIndex: number; distance: number }): KernelResult<RawHandle>` | 替代 `ModifyContourSegmentFactory` 平面法向估算与线段法向平移顶点 | `ModifyContourCommand` |
| C12 | `transformCurveControlPoints` | `transformCurveControlPoints(params: { handle: RawHandle; indices: readonly number[]; matrix: Mat4 }): KernelResult<RawHandle>` | 替代 `ModifyContourPointFactory` 在 Three.js 端计算控制点平移/旋转/缩放目标位置 | `Move/Rotate/ScaleControlPointCommand`, `Freestyle*ControlPointCommand` |

### 7.3 `IKernelPrimitives` 与 `IKernelSolids`（实体图元、切割、特征与对称 — P1/P2）

| # | 接口名称 | 接口签名（TypeScript） | 替代的 Three.js 计算 | 对应命令 |
|---:|---|---|---|---|
| P1 | `createBoxFromCorners` | `createBoxFromCorners(params: { p1: Vec3; p2: Vec3; p3: Vec3; p4: Vec3 }): KernelResult<RawHandle>` | 替代 `BoxFactory.ts` 局部右手坐标系 `Matrix4.makeBasis`、轴对齐判断与二次变换 | `CenterBoxCommand`, `CornerBoxCommand`, `ThreePointBoxCommand` |
| P2 | `createCylinderFromPoints` | `createCylinderFromPoints(params: { baseCenter: Vec3; radiusPoint: Vec3; heightPoint: Vec3 }): KernelResult<RawHandle>` | 替代 `CylinderFactory.ts` 高度向量、半径与退化检查 | `CylinderCommand` |
| S1 | `cutBrepByCurve` | `cutBrepByCurve(params: { target: RawHandle; curveHandle: RawHandle; extrudeDirHint?: Vec3; keepBoth?: boolean }): KernelResult<SolidOperationOutput[]>` | 替代 `cutSolidByCurveSmlib` 用 Three.js 构造大包围盒半空间实体再做布尔交/差 | `CutCommand` |
| S2 | `imprintBrepByPlane` / `imprintBrepByCurve` | `imprintBrepByPlane(params: { target: RawHandle; faceIds: readonly number[]; planeOrigin: Vec3; planeNormal: Vec3 }): KernelResult<SolidOperationOutput>`；`imprintBrepByCurve(params: { target: RawHandle; faceIds: readonly number[]; curveHandle: RawHandle; direction?: Vec3 }): KernelResult<SolidOperationOutput>` | 替代 `SplitFaceFactory` 构造临时拉伸薄片再 `imprintBrep` | `CutCommand` |
| S3 | `draftFaces`（补齐并切换） | 复用并完善现有 `solids.draftFaces({ handle, faceIds, neutralOrigin, pullDirection, angleRad })`（补齐中性面/旋转轴参数） | 替代 `DraftSolidFactory.ts` 中 Three.js 估算延伸距离 + `pushPullPlanarFace` + `cutBrep` 模拟拔模 | `DraftSolidCommand`, `FreestyleDraftSolidCommand` |
| S4 | `createSlotOnFace` | `createSlotOnFace(params: { target: RawHandle; faceId: number; p1: Vec3; p2: Vec3; width: number; depth: number; floorRadius?: number; tailAngleRad?: number }): KernelResult<SolidOperationOutput>` | 替代 `SlotFactory.ts` 构造局部坐标系、手动拉伸布尔差与遍历边 `1e-3` 容差倒圆角 | `SlotCommand` |
| S5 | `symmetryMirrorSolid` | `symmetryMirrorSolid(params: { handle: RawHandle; planeOrigin: Vec3; planeNormal: Vec3; offset?: number; clipHalfSpace: boolean; unionResult: boolean }): KernelResult<SolidOperationOutput[]>` | 替代 `SymmetryFactory` 中偏移平面计算、`clipSolidToHalfSpace` 与后续布尔合并编排 | `MirrorCommand`, `FreestyleMirrorCommand` |

### 7.4 `IKernelLifecycle` / 变换与阵列（P2）

| # | 接口名称 | 接口签名（TypeScript） | 替代的 Three.js 计算 | 对应命令 |
|---:|---|---|---|---|
| T1 | `arrayLinear` | `arrayLinear(params: { handle: RawHandle; dir1: Vec3; step1: number; count1: number; dir2?: Vec3; step2?: number; count2?: number }): KernelResult<RawHandle[]>` | 替代 `RectangularArrayFactory` 在 Three.js 中生成平移矩阵数组 | `RectangularArrayCommand` |
| T2 | `arrayRadial` | `arrayRadial(params: { handle: RawHandle; center: Vec3; axis: Vec3; angleStepRad: number; count: number; radialDir?: Vec3; radialStep?: number; radialCount?: number }): KernelResult<RawHandle[]>` | 替代 `RadialArrayFactory` 在 Three.js 中拼接 `T(c)·R(axis,θ)·T(-c)` 矩阵 | `RadialArrayCommand` |
| T3 | `translateHandle` / `rotateHandle` / `scaleHandle` | `translateHandle({ handle, delta })`、`rotateHandle({ handle, pivot, axis, angleRad })`、`scaleHandle({ handle, pivot, scale })` | 替代 `TranslateItemFactory.ts` 与 `BooleanFactory.ts` 中用 `THREE.Matrix4` 组装变换矩阵 | `MoveItemCommand`, `RotateItemCommand`, `ScaleItemCommand`, `Freestyle*ItemCommand`, `BooleanCommand` |
| T4 | `placeHandle` | `placeHandle(params: { handle: RawHandle; fromOrigin: Vec3; fromX: Vec3; fromZ: Vec3; toOrigin: Vec3; toX: Vec3; toZ: Vec3; scale?: number; flip?: boolean; offset?: number; angleRad?: number }): KernelResult<RawHandle>` | 替代 `PlaceFactory.ts` 中 6 个 `THREE.Matrix4` / `Quaternion` 复合变换计算 | `PlaceCommand` |

---

## 八、分阶段开发与迁移计划

按照“**先审计门禁与公共求交 → 再基础图元与切割 → 再轮廓编辑与实体特征 → 最后变换阵列与全量清理**”的顺序分 5 个阶段执行。

### Phase 0：专项审计工具与公共求交/查询恢复（P0）
- **新增工具**：编写 `tools/audit-three-geometry.cjs`，基于 TypeScript AST 扫描 `src/commands/` 与 `src/editor/` 中所有 Three.js 几何计算（`crossVectors`、`dot`、`angleTo`、`distanceTo`、`THREE.Plane`、`THREE.Box3`、`THREE.Ray`、`THREE.Line3`、`Math.acos/atan2` 等），支持白名单排除纯 Gizmo/渲染文件并输出可量化基线报告。
- **SMLib 接口实现**：在 C++ N-API `addon.cc` 与 `src/kernel/` 中实现 **Q1–Q5**（`intersectLines`、`intersectLineCurve`、`intersectPlanes`、`classifyBrepAgainstPlane`、`getCombinedBoundingBox`）。
- **上层迁移**：改造 `src/editor/curves/CrossPointDatabase.ts` 彻底去除 Three.js 求交逻辑；补充直线-直线、直线-曲线、平行/退化容差单元测试。
- **验收标准**：`CrossPointDatabase` 零 Three.js 几何计算；选点捕捉交点测试全通过。

### Phase 1：基础曲线图元与切割平面原生化（P0）
- **SMLib 接口实现**：实现 **C1–C6**（`createCircle3Pt`、`createCircle2Pt`、`createArcCenterStartEnd`、`createEllipseFromPoints`、`createRectangle3Pt`、`createRectangleFromCorners`）及 **S1–S2**（`cutBrepByCurve`、`imprintBrepByPlane`、`imprintBrepByCurve`）。
- **上层迁移**：改造 `CircleFactory.ts`、`ArcFactory.ts`、`EllipseFactory.ts`、`RectangleFactory.ts`、`CutFactory.ts`，删除 `computeCircumcircle`、`createEllipseFromPoints`、`orthogonal`、`wouldCut`、`cutSolidByCurveSmlib` 中的 Three.js 几何算法。
- **验收标准**：三点圆/两点圆/圆心弧/椭圆/三点矩形/角点矩形/切割与面分割共 10 个命令的 Factory 零 Three.js 几何计算，单元测试与交互测试通过。

### Phase 2：基础实体、多边形/螺旋线与轮廓编辑原生化（P1）
- **SMLib 接口实现**：实现 **C7–C12**（`createPolygonFromCenterPoint`、`createSpiralFromPoints`、`getContourCornerInfo`、`filletContourVertices`、`offsetContourSegment`、`transformCurveControlPoints`）与 **P1–P2**（`createBoxFromCorners`、`createCylinderFromPoints`）。
- **上层迁移**：改造 `PolygonFactory.ts`、`SpiralFactory.ts`、`BoxFactory.ts`、`CylinderFactory.ts`、`ContourFilletFactory.ts`、`ModifyContourSegmentFactory.ts`、`ModifyContourPointFactory.ts`。
- **验收标准**：长方体（3 种）、圆柱、多边形、螺旋线及全部 8 个轮廓/控制点编辑命令零 Three.js 几何计算。

### Phase 3：实体特征、镜像、阵列与变换原生化（P2）
- **SMLib 接口实现**：完善 **S3**（`draftFaces`），实现 **S4–S5**（`createSlotOnFace`、`symmetryMirrorSolid`）与 **T1–T4**（`arrayLinear`、`arrayRadial`、`translateHandle/rotateHandle/scaleHandle`、`placeHandle`）。
- **上层迁移**：改造 `DraftSolidFactory.ts`、`SlotFactory.ts`、`MirrorFactory.ts`、`ArrayFactory.ts`、`TranslateItemFactory.ts`、`PlaceFactory.ts`、`BooleanFactory.ts`，以及 `BooleanCommand`、`TranslateCommand`、`FreestyleTranslateCommand`、`RadialArrayCommand`、`RectangularArrayCommand` 中的质心/轴向几何计算。
- **验收标准**：拔模、槽口、镜像/对称、阵列、移动/旋转/缩放/放置命令全部去除 Three.js 几何计算。

### Phase 4：全量验收与架构守卫（P3）
- **静态门禁**：运行 `node tools/audit-three-geometry.cjs --strict`，强制满足第九章定义的**最终检验标准**（几何建模 Factory 层 `three` 引用清零、几何建模 Command 层 Three.js 几何计算清零/引用清零、公共求交层清零）。
- **自动化测试**：全量 Jest 单元测试（含 SMLib 原生绑定与 Mock 测试）100% 通过。
- **端到端交互验证**：在 Electron 应用中逐类验证曲线绘制、捕捉交点、实体拉伸/切割/拔模/槽口/镜像、轮廓倒角/段偏移、阵列与放置操作，确认几何精度与交互流畅度无回退。

---

## 九、`src/commands/` 彻底去除 Three.js 引用的可行性结论与最终检验标准

对 `src/commands/` 目录中全部 **74 个**包含 `import ... from 'three'` 的文件进行逐类核查后，结论为：**按“几何建模逻辑”口径可以彻底清零 `three` 引用，但不能对整个 `src/commands/` 目录做无差别清零**——因为该目录下混放了 4 类本身属于 Three.js 渲染/交互职责边界的文件：

| 类别 | 文件数 | 典型文件 | 为何保留 `three` 引用 |
|---|---:|---|---|
| 3D 视口操控手柄（`*Gizmo.ts`） | 19 | `MoveGizmo.ts`, `ExtrudeGizmo.ts`, `FilletGizmo.ts` 等 | 继承 `THREE.Object3D`，负责渲染 `THREE.Mesh/Line` 与鼠标拖拽交互，属显示层职责 |
| 材质编辑模块（`material/`） | 2 | `SetMaterialCommand.ts`, `MaterialDialog.tsx` | 直接编辑 WebGL 渲染材质（`THREE.MeshPhysicalMaterial` / `THREE.Color`），非几何建模 |
| 网格导出工厂 | 1 | `src/commands/export/ExportFactory.ts` | 基于 `THREE.BufferGeometry` 导出 OBJ/STL/GLTF 网格 |
| 空对象/参考图变换工厂 | 1 | `src/commands/translate/TranslateEmptyFactory.ts` | 操作视口参考图（`THREE.Object3D`），无 SMLib 几何实体 |

除上述 **23 个**纯渲染/交互/导出文件外，其余 **51 个几何建模文件（32 个几何建模 Factory + 19 个几何建模 Command）**中引用 `three` 的原因只有两类，均可彻底清除：
1. **几何计算与参数类型**（全部 32 个几何建模 Factory + 19 个 Command）：迁移至第七章列出的 SMLib 封装接口，统一使用内核无关的 `Vec3` / `Mat4` / `HandleRef`。
2. **4 处预览材质常量与 10 处 Gizmo 朝向赋值**：
   - `BooleanFactory.ts`、`MirrorFactory.ts`、`DraftSolidFactory.ts`、`TranslateItemFactory.ts` 中定义的 `THREE.MeshBasicMaterial` 预览材质常量，抽离至 `editor.materials` / `src/visual_model/`。
   - `ExtrudeCommand.ts`、`LoftCommand.ts`、`PipeCommand.ts`、`RevolutionCommand.ts`、`ShellCommand.ts`、`CylinderCommand.ts` 等命令中调用的 `gizmo.quaternion.setFromUnitVectors(...)`，下沉封装为各 `*Gizmo.ts` 的语义方法（如 `gizmo.alignToAxis(dir: Vec3)`）。

### 最终检验标准（计划完成门禁）

本迁移计划以以下 4 项作为**最终验收标准**，全部满足方可视为完成：

1. **几何建模 Factory 层 `three` 引用清零（硬指标）**
   - `src/commands/` 下所有几何建模 `*Factory.ts`（白名单仅排除 `ExportFactory.ts` 与 `TranslateEmptyFactory.ts`）中，**`import ... from 'three'` 数量 = 0**，全部几何建模逻辑仅通过 `src/kernel` 的 SMLib 封装接口完成。
2. **几何建模 Command 层 `three` 引用清零（硬指标）**
   - `src/commands/` 下全部 73 个几何建模命令所在文件（白名单仅排除 `SetMaterialCommand.ts`）中，将 Gizmo 朝向对齐下沉至 `*Gizmo.ts`、边界坐标统一转为 `Vec3` 后，**`import ... from 'three'` 数量 = 0**（不再存在任何 Three.js 几何计算或 `THREE.*` 直接引用）。
3. **静态审计脚本零违规**
   - 运行 `node tools/audit-three-geometry.cjs --strict` 退出码为 `0`：白名单（`*Gizmo.ts`、`material/`、`ExportFactory.ts`、`TranslateEmptyFactory.ts`）之外的 `src/commands/` 文件 `three` 导入为 0，且 `CrossPointDatabase.ts` 等公共捕捉求交模块 Three.js 几何计算为 0。
4. **编译、单测与 Electron 实操验证通过**
   - `npx tsc --noEmit` 0 错误、全量 Jest 单元测试 100% 通过、Electron 实际建模交互验证无回退。

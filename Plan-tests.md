# 全量几何命令、选项组合与 SMLib C++ 测试补全计划

> 刷新时间：2026-12-14  
> 目标仓库：`crane3d/plasticity`  
> 当前状态：**P0 / P1 / P2 / P3 全部完成并验证通过**  
> 适用规范：遵循 `AGENTS.md` 中的测试与变更记录约定（代码改动已同步更新 `docs/changes.log`）。

---

## 1. 现状盘点（基于仓库实时扫描）

| 维度 | 统计数量 | 现状说明 |
| :--- | :--- | :--- |
| 命令文件 (`src/commands/**/*Command.ts`) | **39** | 涵盖图元、曲线、特征、布尔、直接建模、变换、阵列及辅助命令（含 `MoveControlPointCommand` 迁移至 `src/commands/modify_contour/`） |
| 工厂文件 (`src/commands/**/*Factory.ts`) | **48** | 几何核心逻辑全量迁移至 SMLib 封装接口（`audit-three-geometry.cjs --strict` 0 违规） |
| 命令测试文件 (`__tests__/commands/*.test.ts`) | **46** | 其中 **36** 个已纳入 `jest.ci.config.ts`（含新增 `CommandOptionMatrix.test.ts`、`CharacterCurve.test.ts`、`ExportFactory.test.ts`、`Rebuild.test.ts`），其余 **10** 个为 UI/Gizmo/交互或旧 `Contour3D` 段级控制点模型测试 |
| CI 命令测试中的 `.skip` | **0** | 全仓仅剩 3 处非 CI/旧模型 `.skip`：`Snap.test.ts`（2 处）、`ModifyContourPoint.test.ts`（1 处 `describe.skip('Arc3D')`，未纳入 CI） |
| SMLib 原生导出接口 (`backends/smlib/src/addon.cc`) | **98** | 覆盖图元、曲线、布尔、特征、直接建模、空间查询与 CSMB v1 序列化 |
| SMLib C++ 单元测试 (`backends/smlib/tests/`) | **2** 个可执行目标 | `smlib_smoke` + `smlib_unit_tests`（4 大域套件共 **348 项 C++ 断言全通过**，0 句柄泄漏） |

### 当前 CI 与 C++ 门禁基线
- `npm run ci`（`jest.ci.config.ts`）：**66/66 suites passed，526 passed，2 skipped，0 failed**。
- `npm run test:smlib:cpp`：`smlib_smoke` 与 `smlib_unit_tests` **全部退出码 0（348/348 checks passed）**。
- `npx tsc --noEmit`：**0 errors**；`node tools/audit-three-geometry.cjs --strict`：**0 violations**。

---

## 2. 三层测试架构与断言规范

为避免“只测正常路径不测选项”“只测 JS 包装不测 C++ 内核”的盲区，所有命令补测均按以下三层对齐并完成落地：

1. **几何命令测试（TS / Jest）**
   - 文件位置：`__tests__/commands/<CommandOrDomain>.test.ts`
   - 覆盖重点：工厂完整生命周期（`calculate()` / `update()` / `commit()` / `cancel()`）、返回值类型与数量、拓扑有效性、句柄无泄漏（`getHandleStats()` 前后一致）、异常/边界输入。
2. **几何命令选项组合测试（TS / Jest 参数矩阵）**
   - 文件位置：`__tests__/commands/CommandParameterMatrix.test.ts` 与 `__tests__/commands/CommandOptionMatrix.test.ts`（以 `test.each` 参数矩阵实现）。
   - 覆盖重点：`PossiblyBoolean*`（`targets` 空/重叠/分离 × `operationType` × `newBody`）、双向拉伸/旋转、`capEnds`、圆角/倒角模式、抽壳开口数、布尔 `keepTools`/多工具体、切割/镜像/对称、椭圆/螺旋/多边形/桥接/拼接/偏移/放置/延伸/参数曲线/导出精度单调性。
3. **命令对应 SMLib C++ 测试（Native C++）**
   - 文件位置：`backends/smlib/tests/unit_tests.cpp`（由 `smlib_unit_tests` 驱动，含 4 个模块化域套件）。
   - 覆盖重点：解析几何真值（体积、表面积、曲线长度、包围盒、质心、曲率）、拓扑计数与有效性、Copy-on-Write 不可变性、`CraneTopologyIdAttr` 追踪与指纹回退、`HandleTable` 代际安全与内存归零（`activeBrepCount == 0`、`activeCurveCount == 0`）、错误码映射。

---

## 3. 全量命令测试完成矩阵

> 图例：✅ 已完成并纳入 CI / C++ 套件 | 🟡 遗留 UI/Gizmo 或旧 `Contour3D` 段级模型（已记录边界）

### 3.1 基础图元命令

| 命令 / 工厂 | 关键选项 / 模式 | 几何命令测试 (TS) | 选项组合矩阵 (TS) | 对应 SMLib C++ 测试 |
| :--- | :--- | :--- | :--- | :--- |
| `BoxCommand` / `Corner/Center/ThreePointBoxFactory` / `PossiblyBoolean*BoxFactory` | `p1..p4`, `targets`（空/重叠/不相交）, `operationType`, `newBody` | ✅ `Box.test.ts`、`MissingCoreFactories.test.ts` | ✅ `CommandParameterMatrix.test.ts`、`CommandOptionMatrix.test.ts` | ✅ `TestPrimitivesAndLifecycle`（`CreateBoxBrep` / `CreateBoxFromCornersBrep` / 零负尺寸拒绝 / CoW / ID 保真） |
| `CylinderCommand` / `EditableCylinderFactory` / `PossiblyBooleanCylinderFactory` | `p0/p1/p2`, `radius`, `height`, `axis`, `targets`, `operationType`, `newBody` | ✅ `Cylinder.test.ts`、`MissingCoreFactories.test.ts` | ✅ `CommandParameterMatrix.test.ts`、`CommandOptionMatrix.test.ts` | ✅ `TestPrimitivesAndLifecycle`（`CreateCylinderBrep` / 斜轴 / `CreateCylinderFromPointsBrep` / 零半径拒绝） |
| `SphereCommand` / `PossiblyBooleanSphereFactory` | `center`, `radius`, `targets`, `operationType`, `newBody` | ✅ `Sphere.test.ts`、`MissingCoreFactories.test.ts` | ✅ `CommandParameterMatrix.test.ts`、`CommandOptionMatrix.test.ts` | ✅ `TestPrimitivesAndLifecycle`（`CreateSphereBrep` 体积/面积/非原点中心/负半径拒绝） |
| （内核图元）Cone / Torus | `bottomRadius/topRadius/height`, `majorRadius/minorRadius`, `axis` | ✅ `primitives.test.ts` | ✅ `primitives.test.ts` | ✅ `TestPrimitivesAndLifecycle`（圆锥/圆台解析体积、圆环体积面积与 `minor>=major` 拒绝） |

### 3.2 曲线与轮廓命令

| 命令 / 工厂 | 关键选项 / 模式 | 几何命令测试 (TS) | 选项组合矩阵 (TS) | 对应 SMLib C++ 测试 |
| :--- | :--- | :--- | :--- | :--- |
| `LineFactory` / `PhantomLineFactory` | `p1`, `p2`, 零长度退化 | ✅ `Line.test.ts`、`MissingCoreFactories.test.ts` | ✅ `CommandParameterMatrix.test.ts` | ✅ `TestCurves`（`CreateLineCurve` 长度/中点/退化拒绝） |
| `ThreePointArcCommand` / `CenterPointArcFactory` / `ThreePointArcFactory` | `center/normal/start/angleRad`, `p1/p2/p3` | ✅ `Arc.test.ts` | ✅ `CommandParameterMatrix.test.ts` | ✅ `TestCurves`（`CreateArcCurve` / `CreateArc3PtCurve` / `CreateArcCenterStartEndCurve` / 共线拒绝） |
| `CircleCommand` / `Center/TwoPoint/ThreePoint/EditCircleFactory` | `center/normal/radius`, `p2` | ✅ `Circle.test.ts`、`MissingCoreFactories.test.ts` | ✅ `CommandParameterMatrix.test.ts` | ✅ `TestCurves`（`CreateCircleCurve` / `CreateCircle3PtCurve` / `CreateCircle2PtCurve`） |
| `EllipseCommand` / `CenterEllipseFactory` / `ThreePointEllipseFactory` | `center`, `p2`, `p3`, 非 XY 平面 | ✅ `MissingCoreFactories.test.ts` | ✅ `CommandOptionMatrix.test.ts`（长短轴互换、斜平面、三点椭圆） | ✅ `TestCurves`（`CreateEllipseCurve` 方程校验 / `CreateEllipseFromPointsCurve`） |
| `RectangleCommand` / `Corner/Center/Diagonal/ThreePoint/Edit*RectangleFactory` | `width/length`, `orientation`, 创建+编辑模式 | ✅ `Rectangle.test.ts`、`MissingCoreFactories.test.ts` | ✅ `CommandParameterMatrix.test.ts`、`CommandOptionMatrix.test.ts`（补齐 `Diagonal` / `EditCorner` / `EditCenter`） | ✅ `TestCurves`（`CreateRectangleCurve` / `CreateRectangle3PtCurve` / `CreateRectangleFromCornersCurve`） |
| `PolygonCommand` / `PolygonFactory` | `vertexCount` (3/4/6/8), `orientation` | ✅ `CommandParameterMatrix.test.ts` | ✅ `CommandOptionMatrix.test.ts`（多边数 + 斜平面） | ✅ `TestCurves`（`CreatePolygonCurve` / `CreatePolygonFromCenterPointCurve` / `sides<3` 拒绝） |
| `CurveCommand` / `CurveWithPreviewFactory` | `closed`, `points` | ✅ `Curve.test.ts` | ✅ `CommandParameterMatrix.test.ts` | ✅ `TestCurves`（`CreateInterpolatedSplineCurve` 开/闭样条） |
| `SpiralCommand` / `SpiralFactory` | `degrees`, `height`（正/负）, `radius` | ✅ `MissingCoreFactories.test.ts` | ✅ `CommandOptionMatrix.test.ts`（0.5/2/3 圈、负高度） | ✅ `TestCurves`（`CreateSpiralCurve` 渐缩螺旋 / `CreateSpiralFromPointsCurve`） |
| `MultilineCommand` / `MultilineFactory` | `radius`, 折线/闭合偏移 | ✅ `Multiline.test.ts` | ✅ `CommandParameterMatrix.test.ts` | ✅ `TestCurves`（`OffsetCurveOp` / `SampleCurveOp` / `EvaluateCurveOp`） |
| `CharacterCurveCommand` / `CharacterCurveFactory` | `x/y/zFunction`, `tMin`, `tMax`（已修复 `deunit` 换算） | ✅ `CharacterCurve.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts`（`tMin>=tMax` 与空表达式边界） | ✅ 复用 `CreateInterpolatedSplineCurve` |
| `BridgeCurvesCommand` / `BridgeCurvesFactory` / `ConnectingSplineFactory` | `t1/t2`, `sense1/sense2`, `tension1/tension2` | ✅ `CommandOptionMatrix.test.ts` | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestCurves`（`BlendCurvesOp`） |
| `JoinCurvesCommand` / `JoinCurvesFactory` | 首尾相连 / 间隙超限拒绝 | ✅ `CommandOptionMatrix.test.ts` | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestCurves`（`JoinCurvesOp` 成功与间隙拒绝） |
| `TrimCommand` / `TrimFactory` | 裁剪与交点 | ✅ `Trim.test.ts` | ✅ `Trim.test.ts` | ✅ `TestCurves` + `TestQueriesAndIO`（`TrimCurveOp` / `SplitCurveOp` / `IntersectCurvesOp`） |
| `OffsetCurveCommand` / `OffsetContourFactory` / `OffsetSpaceCurveFactory` | `distance`（正/负） | ✅ `CommandOptionMatrix.test.ts`（`OffsetContour.test.ts` 保留旧法向符号预期未入 CI） | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestCurves`（`OffsetCurveOp` / `OffsetContourSegmentOp`） |
| `ContourFactory` / `ModifyContourCommand` | 轮廓创建/倒角/控制点变换 | ✅ `Contour.test.ts`（`ModifyContourPoint/Segment.test.ts` 依赖旧 `Contour3D` 段级模型，未入 CI） | 🟡 `TestCurves` 已覆盖原生轮廓 C++ 算子 | ✅ `TestCurves`（`GetContourCornerInfoOp` / `FilletContourVerticesOp` / `OffsetContourSegmentOp` / `Get/Edit/TransformCurveControlPointsOp`） |

### 3.3 特征建模与曲面命令

| 命令 / 工厂 | 关键选项 / 模式 | 几何命令测试 (TS) | 选项组合矩阵 (TS) | 对应 SMLib C++ 测试 |
| :--- | :--- | :--- | :--- | :--- |
| `ExtrudeCommand` / `Curve/Face/RegionExtrudeFactory` / `PossiblyBoolean*ExtrudeFactory` | `distance1`, `distance2`, `operationType`, `newBody` | ✅ `Extrude.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts`（双向拉伸 + `PossiblyBooleanExtrudeFactory`） | ✅ `TestSolids`（`ExtrudeOp` 曲线/面/双向/开盖） |
| `ExtrudeSurfaceFactory` | 开放曲线成片体 (`isClosed=false`) | ✅ `CommandOptionMatrix.test.ts` | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestSolids`（`ExtrudeOp` `capEnds=false`） |
| `RevolutionCommand` / `RevolutionFactory` | `side1`, `side2` ($2\pi$ / $\pi$ / 双向) | ✅ `Revolution.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts`（Pappus 定理体积校验） | ✅ `TestSolids`（`RevolveOp` 全周/半周） |
| `EvolutionCommand` / `SweepFactory` / `PipeFactory` / `PossiblyBooleanPipeFactory` | `sectionSize`, `capEnds`, `operationType`, `newBody` | ✅ `Sweep.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts`（`PipeFactory` / `PossiblyBooleanPipeFactory` / `curveSweep` 开闭盖） | ✅ `TestSolids`（`PipeSweepOp` 开闭盖回归 + `CurveSweepOp`） |
| `LoftCommand` / `LoftFactory` | 双截面 / 三截面、`degree`、`capEnds` | ✅ `Loft.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestSolids`（`LoftCurvesOp` 圆台解析体积） |
| `SlotCommand` / `SlotFactory` | 槽宽/槽深/角度/目标体减法 | ✅ `Slot.test.ts`（已纳入 CI） | ✅ `Slot.test.ts` | ✅ `TestSolids`（`CreateSlotOnFaceOp`） |
| `RegionFactory` | 外环 + 内孔环 | ✅ `Region.test.ts`（已纳入 CI） | ✅ `untested-methods.test.ts` | ✅ `TestSolids`（`CreatePlanarRegionOp` 含内孔面积扣减） |
| `ExtensionCommand` / `ExtensionShellFactory` | `distance`, `continuity` | ✅ `CommandOptionMatrix.test.ts` | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestSolids`（`ExtendShellOp`） |

### 3.4 编辑、布尔与直接建模命令

| 命令 / 工厂 | 关键选项 / 模式 | 几何命令测试 (TS) | 选项组合矩阵 (TS) | 对应 SMLib C++ 测试 |
| :--- | :--- | :--- | :--- | :--- |
| `BooleanCommand` / `BooleanFactory` / `MultiBooleanFactory` | `Union`/`Difference`/`Intersect`, `keepTools`, 多工具体 | ✅ `Boolean.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestSolids`（`BooleanOp` 容斥体积 + 多工具体 + CoW） |
| `CutCommand` / `CutFactory` / `SplitFactory` | 平面/曲线切割 | ✅ `Cut.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestSolids`（`CutBrepByPlaneOp` / `CutBrepByBrepOp` / `CutBrepByCurveOp` / `Imprint*`） |
| `FilletCommand` / `FilletFactory` | 圆角/倒角、多边、超限半径拒绝 | ✅ `Fillet.test.ts`（已纳入 CI） | ✅ `CommandParameterMatrix.test.ts`、`CommandOptionMatrix.test.ts` | ✅ `TestSolids`（`FilletEdgesOp` / `ChamferEdgesOp` / `RemoveFilletOp` / 超限拒绝） |
| `ShellCommand` / `ThinSolidFactory` | 单开口/双开口、`thickness1` | ✅ `CommandOptionMatrix.test.ts` | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestSolids`（`ShellSolidOp` 精确体积差 + 错误映射） |
| `DraftSolidFactory` | 拔模角/高度 | ✅ `DraftSolid.test.ts`（已纳入 CI） | ✅ `DraftSolid.test.ts` | ✅ `TestSolids`（`DraftExtrudeOp` / `DraftFacesOp`） |
| `ModifyFaceCommand` / `OffsetFaceFactory` | 推拉平面、移除圆角、实体偏置 | ✅ `OffsetFace.test.ts`（已纳入 CI） | ✅ `phase3-advanced-solids.test.ts` | ✅ `TestSolids`（`PushPullPlanarFaceOp` / `RemoveFilletOp` / `OffsetBrepOp`） |
| `MirrorCommand` / `MirrorFactory` / `SymmetryFactory` | `shouldCut`, `shouldUnion`, 斜平面镜像 | ✅ `Mirror.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestSolids`（`MirrorBrepOp` / `SymmetryMirrorSolidOp`） |
| `RebuildCommand` / `RebuildFactory` | 曲线重建 | ✅ `Rebuild.test.ts`（已纳入 CI） | ✅ `Rebuild.test.ts` | — |
| `PlaceCommand` / `PlaceFactory` | `flip` × `scale` × `degrees` × `offset` | ✅ `CommandOptionMatrix.test.ts` | ✅ `CommandOptionMatrix.test.ts` | ✅ `TestPrimitivesAndLifecycle`（`MakePlaceMat4` + `TransformBrep`） |

### 3.5 阵列、变换与导出命令

| 命令 / 工厂 | 关键选项 / 模式 | 几何命令测试 (TS) | 选项组合矩阵 (TS) | 对应 SMLib C++ 测试 |
| :--- | :--- | :--- | :--- | :--- |
| `RectangularArray` / `RadialArray` | 1D/2D、径向角度与份数 | ✅ `Array.test.ts`（已纳入 CI） | ✅ `Array.test.ts` | ✅ `TransformBrep` / `CloneBrep` |
| `Move` / `Rotate` / `Scale` / `TranslateEmpty` | 平移、旋转、缩放、空体变换 | ✅ `Move.test.ts`、`Rotate.test.ts`、`Scale.test.ts`、`TranslateEmpty.test.ts`（全部已纳入 CI，0 `.skip`） | ✅ `untested-methods.test.ts` | ✅ `TestPrimitivesAndLifecycle` + `TestCurves`（`TransformBrep` / `TransformCurve`） |
| `ExportFactory` | `sag`, `angle`, 离散精度单调性 | ✅ `ExportFactory.test.ts`（已纳入 CI） | ✅ `CommandOptionMatrix.test.ts`（`draft` vs `high` 三角面数单调性） | ✅ `TestPrimitivesAndLifecycle` + `TestQueriesAndIO`（`TessellateBrep` / `CSMB` v1 往返与损坏数据拒绝） |

---

## 4. SMLib C++ 单元测试套件（`backends/smlib/tests/unit_tests.cpp`）

已按 4 个模块化域套件完成全量实现并通过 `npm run test:smlib:cpp` 验证（共 **348 项断言全绿，0 句柄泄漏**）：

1. **`TestPrimitivesAndLifecycle`**：`CreateBoxBrep`、`CreateBoxFromCornersBrep`、`CreateSphereBrep`、`CreateCylinderBrep`（Z 轴 + 斜轴）、`CreateCylinderFromPointsBrep`、`CreateConeBrep`（圆锥 + 圆台）、`CreateTorusBrep`、`CloneBrep`、`TransformBrep`（平移/旋转/非均匀缩放/`MakePlaceMat4` CoW + ID 保真）、`TessellateBrep`、`GetFaceInfo`、`GetEdgeInfo`、`BeginTopologyTracking` 指纹回退、代际句柄安全与清零校验。
2. **`TestCurves`**：`CreateLineCurve`、`CreateArcCurve`、`CreateArc3PtCurve`、`CreateArcCenterStartEndCurve`、`CreateCircleCurve`、`CreateCircle3PtCurve`、`CreateCircle2PtCurve`、`CreateEllipseCurve`、`CreateEllipseFromPointsCurve`、`CreateRectangleCurve`、`CreateRectangle3PtCurve`、`CreateRectangleFromCornersCurve`、`CreatePolygonCurve`、`CreatePolygonFromCenterPointCurve`、`CreateInterpolatedSplineCurve`（开/闭）、`CreateSpiralCurve`（渐缩）、`CreateSpiralFromPointsCurve`、`OffsetCurveOp`、`TransformCurve`、`MirrorCurve`、`ProjectCurveToPlaneOp`、`ProjectCurveOntoBrepOp`、`JoinCurvesOp`（相连成功 + 间隙拒绝）、`ExtractEdgeCurveOp`、`TrimCurveOp`、`SplitCurveOp`、`BlendCurvesOp`、`FilletCurvesOp`、`Get/Edit/TransformCurveControlPointsOp`、`GetContourCornerInfoOp`、`FilletContourVerticesOp`、`OffsetContourSegmentOp`。
3. **`TestSolids`**：`ExtrudeOp`（曲线双向/开盖 + BRep 面）、`RevolveOp`（$2\pi$/$\pi$ Pappus 体积）、`BooleanOp`（Union/Subtract/Intersect 容斥体积 + 多工具体 + CoW）、`CutBrepByPlaneOp`、`CutBrepByBrepOp`、`CutBrepByCurveOp`、`ImprintBrepOp`、`ImprintBrepByPlaneOp`、`ImprintBrepByCurveOp`、`MirrorBrepOp`、`SymmetryMirrorSolidOp`、`FilletEdgesOp`（+ 超限拒绝）、`RemoveFilletOp`、`ChamferEdgesOp`、`LoftCurvesOp`（圆台解析解）、`PipeSweepOp`（`capEnds=false/true` 回归）、`CurveSweepOp`、`ShellSolidOp`（精确体积差 + 错误映射）、`OffsetBrepOp`、`CreatePlanarRegionOp`（含内孔面积扣减）、`DraftExtrudeOp`、`DraftFacesOp`、`PushPullPlanarFaceOp`（精确体积增量）、`ExtendShellOp`、`CreateSlotOnFaceOp`。
4. **`TestQueriesAndIO`**：`GetBoundingBox`、`GetCurveBoundingBox`、`GetCombinedBoundingBoxOp`、`ClosestPointOnCurveOp`、`ClosestPointOnEdgeOp`、`ClosestPointOnFaceOp`、`IntersectCurvesOp`、`IntersectCurveBrepOp`、`IntersectLinesOp`、`IntersectLineCurveOp`、`IntersectPlanesOp`、`ClassifyPointInSolidOp`（inside/outside/on_boundary）、`ClassifyBrepAgainstPlaneOp`（front/back/spanning）、`GetCurveCanonicalInfoOp`、`GetEdgeCanonicalInfoOp`、`EvaluateCurveDerivativesOp`、`EvaluateEdgeDerivativesOp`、`SerializeBrepToSmb` + `DeserializeBrepFromSmb`（`CSMB` v1 拓扑 ID 无损往返 + 损坏数据拒绝）。

---

## 5. 分阶段执行完成记录与验收结果

- ✅ **P0（高危盲区与 CI 基线）**：补齐 `cutBrep`/`createPlanarRegion`/`imprintBrep`/曲线变换与镜像测试，解除 `TranslateEmpty.test.ts` 3 处 `.skip`，接入 14 个核心命令测试套件至 CI。
- ✅ **P1（高频命令选项组合矩阵）**：新增 `__tests__/commands/CommandOptionMatrix.test.ts`（71 条参数矩阵用例），覆盖 `PossiblyBoolean*`（Box/Cylinder/Sphere/Pipe/Extrude）、`Extrude`/`Revolution`/`Sweep`/`Pipe`/`Loft`/`Fillet`/`ThinSolid`/`Boolean`/`Cut`/`Mirror`/`Symmetry`、`Rectangle`（Diagonal/EditCorner/EditCenter）、`Ellipse`、`Spiral`、`Polygon`、`BridgeCurves`、`JoinCurves`、`OffsetSpaceCurve` 等全量选项组合。
- ✅ **P2（SMLib C++ 单元测试套件）**：扩展 `backends/smlib/tests/unit_tests.cpp` 为 4 大域套件，覆盖全部核心几何、曲线、实体、查询与 CSMB v1 IO 算子，`npm run test:smlib:cpp` 输出 **348/348 checks passed**，0 句柄泄漏。
- ✅ **P3（其余命令收尾与文档同步）**：修复 `CharacterCurveFactory.ts` 单位换算（`deunit`），将 `CharacterCurve.test.ts`、`ExportFactory.test.ts`、`Rebuild.test.ts` 与 `CommandOptionMatrix.test.ts` 纳入 `jest.ci.config.ts`，同步更新 `docs/plans/tests.md` 与 `docs/changes.log`。

### 验收结果汇总
- `npm run ci`：**66/66 suites passed（526 passed，2 skipped，0 failed）**，CI 命令测试中 **0** 个 `.skip`。
- `npm run test:smlib:cpp`：**`smlib_smoke` + `smlib_unit_tests`（348/348 checks passed，退出码 0，0 句柄泄漏）**。
- `npx tsc --noEmit`：**0 errors**。
- `node tools/audit-three-geometry.cjs --strict`：**0 violations**。

---

## 6. 附录

### A. 当前未纳入 `jest.ci.config.ts` 的 10 个 `__tests__/commands/*.test.ts` 文件（UI/Gizmo/旧段级模型）
- UI / Gizmo / 交互框架测试（7 个）：`CommandExecutor.test.ts`、`CompositeGizmo.test.ts`、`FilletGizmo.test.ts`、`GeometryFactory.test.ts`、`MiniGizmo.test.ts`、`ModifyContourGizmo.test.ts`、`PointPickerInteraction.test.ts`
- 旧 `Contour3D` 段级控制点/法向符号约定测试（3 个）：`ModifyContourPoint.test.ts`、`ModifyContourSegment.test.ts`、`OffsetContour.test.ts`

### B. 当前全仓 `.skip` 位置（共 3 处，均不在 CI 命令测试内）
- `__tests__/Snap.test.ts:255` — `test.skip('additionalSnapsForLast', ...)`
- `__tests__/Snap.test.ts:266` — `test.skip('additionalSnapsForLast when given a coplanar curve snap', ...)`
- `__tests__/commands/ModifyContourPoint.test.ts:40` — `describe.skip('Arc3D', ...)`（未纳入 CI）

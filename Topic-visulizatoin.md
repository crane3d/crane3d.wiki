# Crane3D Three.js 可视化架构与数据全生命周期调研

> 本文档基于 Crane3D 当前源码（`src/`）全面梳理 Three.js 的依赖版本、模块目录分布、命令调用情况，以及 Three.js 数据的**生成、使用与删除（生命周期）**流程。关于调研中发现的 GPU 资源释放缺口与修复方案，请参阅 [Three.js 资源释放问题与修复计划](todo-threeissues)。

---

## 1. 总体概览与依赖版本

- **依赖版本**：`package.json` 锁定 `"three": "0.187.0"` 与 `"@types/three": "^0.187.0"`。`vendor/` 目录下无 Three.js 魔改源码（仅包含 Windows MSVC 运行时 DLL）。
- **坐标系约定**：`src/editor/Editor.ts` 在模块初始化阶段执行 `THREE.Object3D.DEFAULT_UP.copy(Z)`，全局采用 CAD 标准的 **Z-Up 右手坐标系**。
- **调试挂载**：`src/renderer.ts` 通过 `Object.defineProperty(window, 'THREE', ...)` 将 `THREE` 暴露到全局窗口对象。
- **使用的 `three/addons/` 扩展模块**：
  - **宽线渲染**：`Line2`、`LineSegments2`、`LineGeometry`、`LineSegmentsGeometry`、`LineMaterial`（用于 CAD 实体边、空间曲线、X-Ray 虚线、Gizmo 与捕捉辅助线）。
  - **后处理管线**：`EffectComposer`、`RenderPass`、`OutputPass`、`Pass`、`FullScreenQuad`、`CopyShader`。
  - **贴图与导出工具**：`EXRLoader`（加载 HDRI 与 Matcap `.exr` 贴图）、`OBJExporter`、`BufferGeometryUtils`。

---

## 2. 使用 Three.js 的目录与模块分布

`src/` 下共有 **77 个源码文件**直接引入 Three.js，按架构分层可分为 7 个核心模块：

![Crane3D Three.js 模块分层架构与 VisualModel 场景图原理](https://raw.githubusercontent.com/crane3d/crane3d/master/docs/topics/images/threejs-architecture.svg)

| 目录 | 直接引入文件数 | 核心文件与职责 |
| :--- | :---: | :--- |
| `src/visual_model/` | 8 | **几何视图桥接层**：`VisualModel.ts`、`VisualModelBuilder.ts`、`RenderedSceneBuilder.ts`、`GeometryPicker.ts`、`VisualModelRaycasting.ts`、`VisualModelBoxcasting.ts`、`Intersectable.ts`、`PreviewMaterials.ts`。负责将 SMLib 内核数据映射为 `THREE.Object3D` 层级树，管理高亮材质、轮廓克隆、射线拾取与框选。 |
| `src/components/viewport/` | 14 | **视口与渲染管线层**：`Viewport.tsx`、`OutlinePass.ts`、`ViewportNavigator.ts`、`ProxyCamera.ts`、`OrbitControls.ts`、`GridHelper.ts`、`FloorHelper.ts`、`ConstructionPlaneGenerator.ts`、`ViewportControl.ts`、`ViewportControlMultiplexer.ts`、`ViewportPointControl.ts`、`SnapOverlay.tsx`、`KeyboardEventManager.ts`。管理 `WebGLRenderer`、多场景 `EffectComposer`、透视/正交代理相机、轨道控制、网格与导航球。 |
| `src/editor/` | 14 | **编辑器数据与状态层**：`Editor.ts`、`GeometryDatabase.ts`、`DatabaseLike.ts`、`Scene.ts`、`Nodes.ts`、`MaterialDatabase.ts`、`Empties.ts`、`Images.ts`、`TextureLoader.ts`、`LayerManager.ts`、`PlaneDatabase.ts`、`History.ts`、`ImporterExporter.ts`、`serialization/Crane3DDocument.ts`。管理正式与临时 `THREE.Scene`、材质库、参考图平面、贴图缓存、图层掩码及撤销/序列化状态。 |
| `src/editor/snaps/` | 13 | **捕捉系统层**：`Snap.ts`、`PointSnap.ts`、`AxisSnap.ts`、`PlaneSnap.ts`、`ConstructionPlaneSnap.ts`、`Snaps.ts`、`SnapManager.ts`、`SnapManagerGeometryCache.ts`、`SnapPicker.ts`、`SnapPickerStrategy.ts`、`PointPickerSnapPicker.ts`、`PointPickerSnapPickerStrategy.ts`、`GizmoSnapPicker.ts`。使用 `Vector3`/`Matrix4`/`Plane`/`Ray` 进行几何捕捉，并在 `AxisSnap` 中用 `Line2` 绘制辅助线。 |
| `src/command/` | 13 | **命令与交互基础设施**：`AbstractGizmo.ts`、`CompositeGizmo.ts`、`MiniGizmos.ts`、`GizmoMaterials.ts`、`AdvancedGizmoTriggerStrategy.ts`、`SnapIndicator.ts`、`SnapPresenter.ts`、`ObjectPicker.ts`、`point-picker/PointPicker.ts`、`point-picker/PointPickerModel.ts`、`AbstractDialog.ts`、`AbstractFactory.ts`、`GeometryFactory.ts`。提供 Gizmo 交互状态机、捕捉指示器与工厂基类。 |
| `src/commands/` | 23（+1 间接使用 `THREE.`） | **具体业务命令**：覆盖 17 个命令子目录（详见第 3 节）。 |
| `src/selection/`、`src/util/`、`src/components/*`、`src/renderer.ts` | 11 | **选择、工具与 UI 集成**：`Boxcaster.ts`、`ViewportSelector.ts`、`SelectionDatabase.ts`；`Helpers.ts`（`Helper` 基类与 `helpers.scene`/`axes`）、`Constants.ts`、`Conversion.ts`；`Outliner.tsx`、`Snaps.tsx`、`Palette.tsx`、`NumberScrubber.tsx`、`renderer.ts`。 |

---

## 3. 使用 Three.js 的命令（Commands）清单

`src/commands/` 下共 33 个命令子目录，对 Three.js 的依赖分为**直接依赖**与**间接依赖**两类：

### 3.1 直接依赖 Three.js 的命令（17 个子目录，24 个文件）

| 分类 | 命令目录与文件 | Three.js 使用方式 |
| :--- | :--- | :--- |
| **Gizmo 交互控件类**（14 个目录，19 个文件） | `boolean/CutGizmo.ts`、`box/BoxGizmo.ts`、`curve/OffsetCurveGizmo.ts`、`cylinder/CylinderGizmo.ts`、`evolution/PipeGizmo.ts`、`extend/ExtensionShellGizmo.ts`、`extrude/ExtrudeGizmo.ts`、`fillet/FilletGizmo.ts`、`mirror/MirrorGizmo.ts`、`modifyface/OffsetFaceGizmo.ts`、`modifyface/RefilletGizmo.ts`、`modify_contour/FilletCurveGizmo.ts`、`modify_contour/ModifyContourGizmo.ts`、`place/PlaceGizmo.ts`、`rect/RectangleGizmo.ts`（`RectangleFactory.ts` 亦引用 `THREE.`）、`spiral/SpiralGizmo.ts`、`translate/MoveGizmo.ts`、`RotateGizmo.ts`、`ScaleGizmo.ts` | 继承 `AbstractGizmo` / `CompositeGizmo` / `MiniGizmos`，构建可见手柄（`Mesh` / `Line2`）与不可见拾取体（`picker`），通过 `Vector3`/`Quaternion`/`Matrix4`/`Plane` 计算拖拽增量并挂载到 `editor.helpers.scene`。 |
| **材质编辑类** | `material/SetMaterialCommand.ts`、`material/MaterialDialog.tsx` | 克隆 `THREE.MeshPhysicalMaterial` / `THREE.MeshBasicMaterial`，绑定 UI 面板实时修改颜色、金属度、粗糙度、透明度与 `depthFunc`。 |
| **网格导出类** | `export/ExportFactory.ts` | 预览阶段将 SMLib 细分面转为 `BufferGeometry` + `WireframeGeometry` + `LineSegments` 挂入 `db.temporaryObjects`；提交阶段调用 `BufferGeometryUtils.mergeGeometries` 与 `OBJExporter.parse()` 输出 Wavefront `.obj`。 |
| **空对象变换类** | `translate/TranslateEmptyFactory.ts` | 直接操作参考图 `Empty`（`THREE.Object3D`）的 `position`、`quaternion`、`scale` 与矩阵变换。 |

### 3.2 间接依赖 Three.js 的命令（其余 16 个子目录）

- 所有建模与编辑命令（`arc`、`array`、`character-curve`、`circle`、`duplicate`、`ellipse`、`hole`、`line`、`loft`、`multiline`、`polygon`、`rebuild`、`region`、`sphere`、`thin-solid` 等）均通过 `GeometryFactory` 调用 `GeometryDatabase` 生成临时预览与正式 `visual.Item`，并借助 `PointPicker`/`ObjectPicker` 使用射线拾取与捕捉视觉反馈。
- `delete/DeleteCommand.ts` 通过 `db.removeItem()`、`scene.deleteEmpty()`、`scene.deleteGroup()` 触发视图对象的移除。

---

## 4. Three.js 数据的生成流程

![Crane3D Three.js 数据生成流程图](https://raw.githubusercontent.com/crane3d/crane3d/master/docs/topics/images/threejs-data-generation-flow.svg)

### 4.1 正式几何体视图生成（SMLib → VisualModel）

入口为 `GeometryDatabase.addItem()` / `replaceItem()` → `insertItem(handleRef)`（`src/editor/GeometryDatabase.ts`）：

1. **实体（Solid）**：
   - 调用 `kernelMeshCreator.createKernelMesh(model.raw, 'standard')` 从 SMLib 获取 `FaceMeshChunk[]` 与 `EdgePolylineChunk[]`。
   - `SolidBuilder.fromKernelMesh()`（`src/visual_model/VisualModelBuilder.ts`）执行两项关键合并优化：
     - **面合并（`FaceGroupBuilder.fromKernelChunks`）**：将所有面片合并为单个 `THREE.BufferGeometry`，按面记录 `GeometryGroup(start, count)` 与包围盒 `THREE.Box3`，构造单 DrawCall 的 `THREE.Mesh` 并封装进 `FaceGroup`，同时向 `topologyModel` 注册每个 `Face`。
     - **边合并（`CurveEdgeGroupBuilder.fromKernelChunks`）**：将所有边折线转为成对顶点写入 `LineSegmentsGeometry`，构造正常实线（`Layers.CurveEdge`）与 X-Ray 透视虚线（`Layers.CurveEdge_XRay`）两个 `LineSegments2`，封装进 `CurveGroup<CurveEdge>`。
   - 最终装配为 `Solid -> SolidLOD -> SolidLevel -> (CurveGroup, FaceGroup)`，分配正数 ID 写入 `view.userData.simpleName`，对 `HandleRef` 执行 `retain()` 后存入 `geometryModel` 与 `handleModel`，派发 `objectAdded` / `objectReplaced` 信号。
2. **空间曲线（Curve3D）**：
   - 调用 `getKernel().curves.sampleCurve({ handle, chordTolerance: 0.01 })` 采样折线点列。
   - `SpaceInstanceBuilder.fromKernelCurve()` 构建 `LineSegments2`（正常 + X-Ray）和 `BetterRaycastingPoints`（控制点），装配为 `SpaceInstance<Curve3D> -> Curve3D -> (CurveGroup<CurveSegment>, ControlPointGroup)`。
3. **平面区域（Region）**：
   - 调用 `createKernelMesh(model.raw, 'standard')` → `PlaneInstanceBuilder.fromKernelMesh()` 构造单 `THREE.Mesh`，装配为 `PlaneInstance<Region> -> Region`。

### 4.2 临时预览与幻影对象生成

- 在交互命令拖拽过程中，`GeometryFactory.doUpdate()` / `doPhantoms()`（`src/command/GeometryFactory.ts`）调用 `GeometryDatabase.addTemporaryItem()`、`replaceWithTemporaryItem()` 或 `addPhantom()`。
- `_addTemporaryItem()` 分配负数 ID（`negativeCounter--`），使用 `'preview'` 精度（曲线 `chordTolerance: 0.05`）生成 `visual.Item`，直接挂载到 `db.temporaryObjects` 或 `db.phantomObjects` 两个独立的 `THREE.Scene`。
- 新建的临时对象初始 `visible = false`，待同批次所有异步网格计算完成后，再同步隐藏旧对象并 `show()` 新临时对象，避免渲染闪烁。

### 4.3 材质、贴图、参考图与辅助对象生成

- **共享材质**：`MaterialDatabase.ts` 与 `RenderedSceneBuilder.ts` 在模块顶层创建全局共享的 `LineMaterial`、`MeshMatcapMaterial`、`MeshPhysicalMaterial` 和 `BetterRaycastingPointsMaterial`；用户自定义材质由 `SetMaterialCommand` 克隆后注册到 `BasicMaterialDatabase.materials`。
- **纹理加载**：`TextureLoader.ts` 通过 `EXRLoader` 加载并缓存 Matcap/HDRI `THREE.DataTexture`；`Images.ts` 将本地图片 `Buffer` 封装为 `Blob` ObjectURL，通过 `THREE.TextureLoader` 解码为 `SRGBColorSpace` 纹理并缓存于 `path2texture`。
- **参考图（Empty）**：`Empties.addImage()` 创建 `ImageEmpty`，构造 `PlaneGeometry(5 * aspect, 5, 1, 1)` 与 `MeshBasicMaterial({ map: texture, side: DoubleSide })` 的平面网格。
- **视口与辅助对象**：`Viewport` 构造 `WebGLRenderer`、`EffectComposer`、3 个 `THREE.Scene` 及 `GridHelper`；`Helpers` 构造 `helpers.scene` 与 `THREE.AxesHelper(10_000)`；各命令 Gizmo 在 `execute()` 时加入 `editor.helpers.scene`。

---

## 5. Three.js 数据的使用流程

![Viewport 按需渲染管线与 7-Pass EffectComposer 合成原理](https://raw.githubusercontent.com/crane3d/crane3d/master/docs/topics/images/threejs-render-pipeline.svg)

### 5.1 按需渲染与帧循环（`src/components/viewport/Viewport.tsx`）

1. **脏标记驱动**：`Viewport.start()` 订阅 20 个 `EditorSignals`（模型增删改、选择/悬停变化、Gizmo/Factory 更新、历史变更、图层切换等）以及 `OrbitControls` 的 `change` 事件，触发 `setNeedsRender()`。`renderer.setAnimationLoop` 持续驱动 `animate()`，仅当 `needsRender === true` 或导航球动画进行中时才执行 `render()`。
2. **每帧动态装配与解挂**：
   - `Viewport` 的 `scene`、`phantomsScene`、`helpersScene` 并不长期持有业务对象。每帧渲染前，将 `editorScene.visibleObjects`、`db.temporaryObjects`、`grid.getOverlay()`、`helpers.axes` 加入 `scene`；将 `db.phantomObjects` 加入 `phantomsScene`；将 `helpers.scene` 加入 `helpersScene`。
   - 渲染前派发 `signals.renderPrepared({ camera, resolution })`，同步所有 `LineMaterial.resolution`（Three.js 宽线材质要求）；遍历执行 `Helper.update(camera)` 使 Gizmo 保持屏幕恒定尺寸；同步 `camera.layers = editor.layers.visible`。
   - 依次执行 7 个 `EffectComposer` Pass：主场景 `RenderPass` → `OutlinePass(Hover)` → `OutlinePass(Selection)` → `phantomsPass`（清深度不清颜色） → `helpersPass`（清深度不清颜色，保证 Gizmo 置顶） → `ViewportNavigatorPass` → `OutputPass`。
   - 帧末调用 `scene.clear()`、`helpersScene.clear()`、`phantomsScene.clear()` 解除父子挂载，支持多视口共享同一套 `VisualModel` 实例。

### 5.2 高亮、轮廓与材质状态管理（`src/visual_model/RenderedSceneBuilder.ts`）

- **面高亮**：通过 `FaceGroup.mesh.geometry` 的 `groups` 与 `materialIndex`（`0: hovered`、`1: selected`、`2: unselected`、`3: hovered_phantom`）配合材质数组切换，避免拆分合并后的 `BufferGeometry`。
- **边高亮**：`highlightEdges()` 根据选中/悬停边集合调用 `CurveGroup.slice(edges)` 从 `instanceStart` 缓冲区切片生成临时 `LineSegments2`，挂载到 `edgegroup.temp` 中叠加渲染。
- **控制点高亮**：直接原地改写 `ControlPointGroup.points.geometry.attributes.color` 顶点色缓冲并置 `needsUpdate = true`。
- **实体轮廓**：`Solid.outline` 懒加载克隆 `faces.mesh` 与其 `geometry`（调用 `clearGroups()`）并同步 `matrixWorld`，送入 `OutlinePass.selectedObjects`。

### 5.3 交互拾取、框选与捕捉

- **射线拾取（`src/visual_model/GeometryPicker.ts`）**：使用 `THREE.Raycaster` 并与 `LayerManager.visible` 同步图层；在非 X-Ray 模式下截取近距离交点集合，投影到 NDC 屏幕空间计算 2D 距离 `dist2d`，再按拓扑优先级（`ControlPoint(1) < Curve3D(2) < CurveEdge(3) < Region(4) < Face(4.1)`）排序并映射回 `visual.TopologyItem`。
- **框选（`src/selection/Boxcaster.ts`、`src/visual_model/VisualModelBoxcasting.ts`）**：构造视锥体对实体、面、边、曲线与控制点执行框选相交判定。
- **Gizmo 交互（`src/command/AbstractGizmo.ts`）**：对不可见的 `picker` 做射线相交，触发 hover/down/move/up 状态机，将鼠标轨迹投影到面向相机的 3D 平面或轴线上计算偏移量，实时回调 `GeometryFactory.update()`。

---

## 6. Three.js 数据的删除与生命周期管理

![Three.js 数据全生命周期时序图](https://raw.githubusercontent.com/crane3d/crane3d/master/docs/topics/images/threejs-interaction-lifecycle-seq.svg)

### 6.1 各类资源的实际删除与释放矩阵

| 数据类别 | 移除/销毁入口 | 实际释放行为 | 现状评估 |
| :--- | :--- | :--- | :--- |
| **临时预览 / 幻影对象** | `GeometryFactory.cleanupTemps()` / `cleanupPhantoms()` → `TemporaryObject.cancel()` | 执行 `view.dispose()`、`into.remove(view)`、`retainedHandle.release()`，并恢复原对象可见性。 | 正常流程释放完整；但 `GeometryDatabase.clearTemporaryObjects()` 仅调用 `scene.clear()` 未 `dispose()`。 |
| **正式几何体（Solid / Curve / Region）** | `DeleteCommand` → `RemoveItemCommand` → `db.removeItem()` → `_removeItem()`；以及 `History.clear()` / `_redoStack` 清空 | `_removeItem()` 仅从 Map 移除引用并释放 SMLib `HandleRef`，**刻意不调用 `view.dispose()`**，因为撤销栈中的 `GeometryMemento` 仍持有 `visual.Item` 以便 Undo/Redo。 | **存在 GPU 释放缺口**：当 `GeometryMemento.dispose()` 或 `GeometryDatabase.clear()` 执行时，仅释放了 `handleModel`，未对脱离所有引用的 `visual.Item` 调用 `view.dispose()`。 |
| **参考图（ImageEmpty）与贴图** | `RemoveEmptyCommand` → `scene.deleteEmpty()` → `empties.delete()`；`Images.clear()` | `empties.delete()` 仅移除 Map 引用（供 Undo）；仅 `empties.removeItem()` 调用了 `empty.dispose()`。 | **存在缺口与共享纹理风险**：`ImageEmpty.dispose()` 未释放 `PlaneGeometry`，且直接 `material.map!.dispose()` 可能误毁被 `duplicate()` 共享的 `THREE.Texture`；`Images.clear()` 未释放纹理。 |
| **高亮切片边与实体轮廓** | `RenderedSceneBuilder.highlightEdges()`、`CurveGroup.dispose()`、`Solid.dispose()` | `highlightEdges()` 直接 `edgegroup.temp.clear()`；`Solid.dispose()` 仅释放 `lod.all` 中的 `edges` 与 `faces`。 | **存在高频泄漏**：每次悬停/选中边变化都会丢弃未 `dispose()` 的 `LineSegmentsGeometry`；`Solid._outline` 的克隆 `BufferGeometry` 亦未释放。 |
| **Gizmo 与捕捉辅助** | 命令结束时 `CompositeDisposable.dispose()` | `editor.helpers.remove(this)` 从辅助场景摘除；`GizmoMaterialDatabase` 有独立 `dispose()`。 | 具体 Gizmo 的临时几何体依赖 GC，缺乏统一 `dispose()` 钩子。 |
| **视口、后处理与网格** | `Viewport.dispose()`、`OutlinePass.dispose()`、`GridHelper.dispose()`、`FloorHelper.dispose()` | 显式释放 `EffectComposer`、2 个 `OutlinePass`（3 个 `WebGLRenderTarget`、6 个 `ShaderMaterial`、`FullScreenQuad`）及重建网格时的旧 `BufferGeometry` / `LineBasicMaterial`。 | **管理最完整**。 |

### 6.2 后续治理入口

上述 GPU 显存释放缺口的根因分析、架构修复方案与分阶段执行计划已整理至：
- **[docs/todo/threeissues.md](todo-threeissues)**

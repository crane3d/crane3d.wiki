# Three.js r140 → r187 升级技术分析与实施计划

- **目标仓库**：`crane3d/crane3d`
- **当前版本**：`three: ^0.140.0`、`@types/three: 0.139.0`
- **目标版本**：`three: 0.187.0`（`r187`，Three.js 无独立 LTS 分支，`r187` 为 2026-10-30 发布的最新稳定版）、`@types/three: ^0.187.0`
- **升级原则**：**不做向前兼容**。彻底清除 `r140` 时代遗留的手动线性色转换补丁、过时 `@ts-expect-error`、非标准 `three/examples/jsm/*` 路径与废弃 API，直接采用 `r187` 原生现代管线。
- **影响面概览**：全库共 **187** 个文件引用 `three`（含 `src/`、`__tests__/`、`__mocks__/`），涉及 **47** 处 `three/examples/jsm/*` 导入、**32** 处 `.convertSRGBToLinear()` 调用、1 个自定义后处理通道（`OutlinePass.js`）、1 个自定义视口导航通道（`ViewportNavigatorPass`）、18 个自定义 `Object3D`/`Group`/`Points` 子类以及核心射线拾取与导出管线。

---

## 第一部分：技术分析

### 1.1 升级跨度与核心变化判断

从 `r140`（2022）直升 `r187`（2026）跨越 47 个小版本，Three.js 在底层完成了五次结构性演进：
1. **色彩管理默认开启（r152–r155）**：`THREE.ColorManagement.enabled` 默认变为 `true`，`sRGBEncoding`/`outputEncoding`/`GammaCorrectionShader` 被彻底移除，统一为 `ColorSpace` + `OutputPass`。
2. **模块体系全面纯 ESM（r160+）**：废弃并移除了 CommonJS 构建（`three.cjs`）与旧路径约定，官方通过 `package.json` `exports` 映射推荐 `three/addons/*.js`。
3. **光照与 PBR 物理模型升级（r155、r186–r187）**：强制物理光照单位（`useLegacyLights` 移除）；`r186–r187` 移除 `CubeUVReflectionMapping`，将 PMREM 重构为 CubeRenderTarget，并升级 PBR 多散射与 EON 粗糙漫反射 BRDF。
4. **渲染目标与视口 DPR 语义修正（r187）**：`WebGLRenderer.setViewport()` 与 `setScissor()` 在绑定离屏 `WebGLRenderTarget` 时**不再自动乘以 `pixelRatio`**，仅在渲染到默认屏幕帧缓冲时缩放。
5. **大量历史别名与旧 API 清理（r144–r186）**：移除 `Scene.autoUpdate`、`*BufferGeometry` 别名、`BufferGeometryUtils.mergeBufferGeometries`、`PCFSoftShadowMap`，废弃 `THREE.Clock`（由 `Timer` 替代）。

对 Crane3D 而言有一个**显著利好**：全库扫描确认**不存在任何 `THREE.*Light` 实例**（Normal 模式使用 `MeshMatcapMaterial` + `.exr`，Rendered 模式使用 `scene.environment` EXR IBL + `MeshPhysicalMaterial`），因此 `r155` 灯光强度 $\pi$ 倍缩放变更**无直接冲击**，改造重心集中在**色彩管线、离屏视口 DPR、自定义后处理、ESM/Jest 集成与射线拾取**五个领域。

---

### 1.2 兼容性破坏点与现有用法逐项改动清单

#### 1. 色彩管理与后处理伽马管线（高危，直接影响全视口色彩一致性）

在 `r140` 时期，`ColorManagement` 默认关闭，Crane3D 通过「手动 `.convertSRGBToLinear()` + `ShaderPass(GammaCorrectionShader)`」手工模拟线性工作流。在 `r187` 中 `ColorManagement.enabled = true` 默认启用，凡是通过 CSS 字符串或十六进制传入 `new THREE.Color(...)` 或 `.setStyle(...)` 的颜色都会**自动从 sRGB 转换为线性工作空间**；若保留原有 `.convertSRGBToLinear()`，会导致**二次伽马转换（画面整体严重发暗、色相偏沉）**。

必须清理和重构的全部位置如下：

| 文件与行号 | 现有用法（r140） | r187 改造方案（不保留兼容） |
| :--- | :--- | :--- |
| `src/command/GizmoMaterials.ts:111-123` | 12 处 `new THREE.Color(style.colors.*).convertSRGBToLinear()` | 全部移除 `.convertSRGBToLinear()` |
| `src/command/GizmoMaterials.ts:33, 37` | `new LineMaterial({ color: normalColor.getHex(), ... })` | 改为直接传 `color: normalColor`（或先 `normalColor.getHex(THREE.SRGBColorSpace)`）。直接 `.getHex()` 在线性模式下会引发色值二次转换 |
| `src/components/viewport/Viewport.tsx:58-62` | 5 处 `gridColor1`/`gridColor2`/`backgroundColor`/`selectionOutlineColor`/`hoverOutlineColor` 调用 `.convertSRGBToLinear()` | 全部移除 `.convertSRGBToLinear()` |
| `src/components/viewport/Viewport.tsx:7, 127, 135` | `import { GammaCorrectionShader } ...` + `new ShaderPass(GammaCorrectionShader)` | 替换为 `import { OutputPass } from 'three/addons/postprocessing/OutputPass.js'` 并加入 `composer` 末尾；显式确认 `renderer.outputColorSpace = THREE.SRGBColorSpace`、`renderer.toneMapping = THREE.NoToneMapping` |
| `src/components/viewport/ViewportNavigator.ts:29-31` | 3 处 `new THREE.Color('#...').convertSRGBToLinear()` | 移除 `.convertSRGBToLinear()` |
| `src/components/viewport/ViewportNavigator.ts:214, 224` | `context.fillStyle = color.getStyle()` + `new THREE.CanvasTexture(canvas)` | `getStyle()` 传入 `THREE.SRGBColorSpace`（`color.getStyle(THREE.SRGBColorSpace)`），且 `texture.colorSpace = THREE.SRGBColorSpace` |
| `src/util/Helpers.ts:80-82` | 3 处坐标轴颜色 `.convertSRGBToLinear()` | 全部移除 `.convertSRGBToLinear()` |
| `src/visual_model/RenderedSceneBuilder.ts:358-364` | 7 处 `setTheme()` 中 `.setStyle(...).convertSRGBToLinear()` | 全部移除 `.convertSRGBToLinear()` |
| `src/visual_model/RenderedSceneBuilder.ts:503, 511` | `invisible_highlighted`、`invisible_hovered` 中 `.convertSRGBToLinear()` | 移除 `.convertSRGBToLinear()` |
| `src/editor/Images.ts:23` | `texture.encoding = THREE.sRGBEncoding;` | 改为 `texture.colorSpace = THREE.SRGBColorSpace;` |
| `src/visual_model/RenderedSceneBuilder.ts:116-118, 229-231, 242-244` | 将 `controlPoint_*.r/g/b * 255` 写入 `Uint8Array` 顶点色 | 核验 `color` 属性在 `PointsMaterial` 线性管线下的最终显示亮度（因 `new THREE.Color(0xffff88)` 已为线性分量，写入归一化 `Uint8Array` 在 `r187` 线性着色器中可直接匹配，需通过视觉回归确认无色差） |

#### 2. r187 离屏 `setViewport()` DPR 变更（高危，直接影响 HiDPI 视口导航器）

- **位置**：`src/components/viewport/ViewportNavigator.ts:258-277`
- **现状分析**：`ViewportNavigatorPass` 位于 `OutputPass` 之前，渲染时 `this.renderToScreen` 为 `false`，绑定目标为离屏 `readBuffer`。在 `r140–r186` 中，`renderer.setViewport()` 即使绑定了 `WebGLRenderTarget` 也会自动乘以 `pixelRatio`，因此旧代码先将 `EffectComposer` 传入的物理像素 `width`/`height` 除以 `renderer.getPixelRatio()`，再按 CSS 像素传入 `dim`/`padding`/`paddingTop`。
- **r187 破坏点**：`r187` 修正了该历史行为——当绑定 `WebGLRenderTarget` 时，`setViewport()` / `setScissor()` **直接按目标纹理的物理像素执行，不再乘以 `pixelRatio`**。若不修改，在 Retina / Windows 150%–200% 缩放屏上，右上角导航立方体会缩小到 `1/dpr` 且偏移至错误象限。
- **改造方案**：
  - 渲染到 `readBuffer` 时，使用物理像素直接计算：`dpr = renderer.getPixelRatio()`，`d = dim * dpr`、`p = padding * dpr`、`pt = paddingTop * dpr`，调用 `renderer.setViewport(this.width - d - p, this.height - d - pt, d, d)`。
  - 仅当 `this.renderToScreen === true`（直接画到屏幕 canvas）时才按 CSS 像素计算。
  - 同步更新单元测试 `__tests__/components/GuiLayout.test.ts:293-305` 与 `__mocks__/FakeViewport.ts`，增加 `dpr = 1` 与 `dpr = 2` 双断言用例。

#### 3. 已移除/废弃的核心 API 与几何工具

| 文件与行号 | 现有用法 | r187 改造方案 |
| :--- | :--- | :--- |
| `src/components/viewport/Viewport.tsx:177-178` | `this.scene.autoUpdate = false;` / `this.helpersScene.autoUpdate = false;` | 改为 `this.scene.matrixWorldAutoUpdate = false;` 与 `this.helpersScene.matrixWorldAutoUpdate = false;`（`Scene.autoUpdate` 已在 r154 移除） |
| `src/components/viewport/ViewportNavigator.ts:56` | `new THREE.PlaneBufferGeometry(1.5 * halfSize, 1.5 * halfSize)` | 改为 `new THREE.PlaneGeometry(1.5 * halfSize, 1.5 * halfSize)`（`*BufferGeometry` 别名已移除） |
| `src/commands/export/ExportFactory.ts:114` | `BufferGeometryUtils.mergeBufferGeometries(geometries)` | 改为 `BufferGeometryUtils.mergeGeometries(geometries)`，并增加返回 `null` 时的显式错误处理（注意：`src/visual_model/VisualModelBuilder.ts:453` 的同名函数为 Crane3D 自研内核网格合并函数，无需更名） |
| `src/components/viewport/Viewport.tsx:333-336` | `private readonly clock = new THREE.Clock();` + `this.clock.getDelta()` | 替换为 `import { Timer } from 'three/addons/misc/Timer.js'`；在 `animate(timestamp)` 中调用 `this.timer.update(timestamp)` + `this.timer.getDelta()`（`Clock` 已于 r183 废弃） |
| `src/components/viewport/Viewport.tsx:738, 748, 751` | 3 处 `// @ts-expect-error('three.js @types are out of date')` | 删除。升级 `@types/three` 至 `0.187.x` 后 `samples` 已是合法字段，保留注释会触发 TS2578 编译错误 |
| `src/components/viewport/Viewport.tsx:735-740` | Linux 下 `new THREE.DepthTexture(size.width, size.height, THREE.FloatType)` + `samples: 4` | 在 r187 WebGL2 环境下实测 Linux（含 SwiftShader）MSAAFBO + 浮点深度纹理是否报 `FRAMEBUFFER_INCOMPLETE_ATTACHMENT`；如存在兼容性问题，改用标准 `samples: 4` 默认深度缓冲或 `DepthFormat` + `UnsignedIntType` |
| `src/visual_model/RenderedSceneBuilder.ts:429-433` | 创建 `face_unhighlighted_colored_matcap` 后误给 `face_unhighlighted_matcap` 重复赋值 | 顺带修正为配置 `face_unhighlighted_colored_matcap.fog` / `polygonOffset*` |

#### 4. 自定义后处理 `OutlinePass.js` 升级与清理

`src/components/viewport/OutlinePass.js`（347 行）是从旧版 Three.js Fork 并裁剪的选中/悬停轮廓通道，存在多处隐患：
1. **非标准参数**：第 43 行 `WebGLRenderTarget` 构造选项含 `skipInvalidateFramebuffer: true`（非 Three.js 标准配置），应移除并显式使用 `HalfFloatType` 或 `UnsignedByteType` 与主管线对齐。
2. **自定义 GLSL 着色器核验**：包含 4 个 `ShaderMaterial`（`materialCopy`、`prepareMaskMaterial`、`edgeDetectionMaterial`、`overlayMaterial`），需对照 `r187` 核验 `#include <packing>`、`perspectiveDepthToViewZ`/`orthographicDepthToViewZ`、`morphtarget_vertex`/`skinning_vertex` 宏及 `FullScreenQuad` 接口。
3. **直接覆写 `Scene.children`**：第 151 行 `this.renderScene.children = this.selectedObjects;` 绕过了 `Object3D.add/remove` 与父子矩阵维护，若目标节点已有父节点或矩阵依赖父级，存在脆弱耦合；建议重构为保持现有零拷贝性能前提下的安全渲染封装，或在 `render()` 前后做好 `overrideMaterial` 与矩阵状态保护。
4. **GPU 资源泄漏**：`dispose()`（第 112–118 行）仅释放了 3 个 `WebGLRenderTarget`，未释放 `this.fsQuad` 以及 6 个内部 `Material`（`maskBufferMaterial`、`depthMaterial`、`prepareMaskMaterial`、`edgeDetectionMaterial`、`overlayMaterial`、`materialCopy`）。
5. **类型化**：直接迁移为 `OutlinePass.ts`，与 `Viewport.tsx` 共享强类型检查。

#### 5. 模块导入路径（47 处）与构建/测试链（纯 ESM）

- **导入路径统一**：全库共 47 处 `three/examples/jsm/...` 导入（部分带 `.js`，部分省略 `.js`），涉及：
  - `Line2`、`LineGeometry`、`LineMaterial`、`LineSegments2`、`LineSegmentsGeometry`（分布在 `src/command/`、`src/commands/`、`src/editor/`、`src/visual_model/`、`__mocks__/FakeMaterials.ts`、`__tests__/visual_model/`）
  - `EffectComposer`、`RenderPass`、`ShaderPass`、`Pass`、`CopyShader`、`GammaCorrectionShader`（`src/components/viewport/`）
  - `EXRLoader`（`src/editor/TextureLoader.ts`、`__tests__/console.ts`、`__tests__/viewport/Viewport.test.ts`）
  - `OBJExporter`、`BufferGeometryUtils`（`src/commands/export/ExportFactory.ts`）
  - **改造**：全部统一为 `three/addons/<subpath>.js`（含 `jest.mock('three/addons/loaders/EXRLoader.js')`），彻底消除扩展名缺失问题。
- **Jest 纯 ESM 适配**：
  - `three@0.187.0` 已移除 `three.cjs`，为纯 ESM 包。当前 `jest.config.ts` 使用 `preset: 'ts-jest/presets/js-with-ts'` 且 `transformIgnorePatterns: []`。
  - 需验证 `ts-jest` 对 `node_modules/three/build/three.module.js` 及 `node_modules/three/examples/jsm/**/*.js`（`three/addons/*` 解析目标）的转换是否畅通；必要时配置 `transformIgnorePatterns: ['/node_modules/(?!(three)/)']` 与 `moduleNameMapper: { '^three/addons/(.*)$': 'three/examples/jsm/$1' }`，确保 75 个 CI 套件与 120 个本地测试文件正常加载且不明显拖慢测试速度。
- **Webpack 与 TypeScript**：
  - `tsconfig.json` 已配置 `"module": "esnext"` 与 `"moduleResolution": "bundler"`，原生支持 `three/addons/*` 的 `exports` 映射。
  - `webpack.renderer.config.js`（Webpack 5）原生支持 `package.json` `exports`；需核验 `TerserPlugin({ keep_classnames: true })` 与 `three@0.187.0` tree-shaking 无异常。

#### 6. `Line2` / `LineSegments2` / 射线拾取与自定义 `Object3D` 子类

- **`VisualModelRaycasting.ts:433`**：`new THREE.InstancedInterleavedBuffer([], 6, 1)` 在 `@types/three@0.187` 下不接受空数组 `[]`，需改为 `new THREE.InstancedInterleavedBuffer(new Float32Array(0), 6, 1)`。
- **`LineSegments2.raycast()` 阈值语义核验**：`ObjectPicker.ts`、`PointPicker.ts`、`BridgeCurvesCommand.ts`、`TrimCommand.ts`、`FilletCommand.ts`、`SlotCommand.ts` 均配置了 `raycasterParams.Line2.threshold`（数值从 `1` 到 `200` 不等）。`r140 -> r187` 期间 `LineSegments2.raycast()` 增加了 `worldUnits` 支持并调整了内部投影距离计算，必须通过单测和实际交互验证拾取容差未发生漂移。
- **自定义 `Object3D` 子类与 `dispose()`**：`VisualModel.ts`（12 处自定义 `dispose()`）、`FloorHelper.ts`（3 处 `dispose()`）、`ProxyCamera.ts`、`BetterRaycastingPoints` 等 18 个子类需与 `r187` 基类字段/方法签名对齐，确认无覆盖冲突（尤其是 `raycast`、`copy`、`clone`、`dispose`、`matrixWorldAutoUpdate`）。
- **Rendered 模式 IBL 与 PBR**：`TextureLoader.ts` 使用 `EXRLoader` 加载 `studio_small_03_1k.exr`、`ceramic_dark.exr`、`basic_side.exr`。`r186–r187` 中 `EXRLoader` 默认且仅使用 `HalfFloatType`，且 `MeshPhysicalMaterial` 采用了更新的 PMREM 与多散射/EON 漫反射模型。虽然代码层面无需改写加载逻辑，但 Rendered 模式的高光与粗糙漫反射观感可能出现轻微物理级差异，需纳入视觉回归重点审阅。

---

### 1.3 代码架构升级设计

借本次大版本升级（不背负向前兼容包袱），同步完成四项架构升级：

1. **统一色彩管理契约（Single Color Space Architecture）**
   - 全项目严格遵循 Three.js `r187` 线性工作流契约：所有主题/UI 配置色均以 sRGB 字符串或 hex 存储，直接交由 `THREE.Color` 自动转线性；所有 sRGB 图像/Canvas 贴图显式标注 `colorSpace = THREE.SRGBColorSpace`；EXR/MatCap/数据贴图保持默认线性（`NoColorSpace` / `LinearSRGBColorSpace`）；后处理末端由 `OutputPass` 统一执行输出转换。
   - 在 `eslint.config.mjs` 新增受限规则（`no-restricted-imports` / `no-restricted-syntax`），禁止新增 `three/examples/jsm/*` 导入与业务代码裸调 `.convertSRGBToLinear()`。
2. **后处理管线与显存生命周期闭环**
   - 确立标准管线顺序：`RenderPass(scene)` → `OutlinePass(hover)` → `OutlinePass(selection)` → `RenderPass(phantoms)` → `RenderPass(helpers)` → `ViewportNavigatorPass` → `OutputPass`。
   - 将 `OutlinePass.js` 升级为强类型 `OutlinePass.ts`，补齐 `Viewport.dispose()` 对 `composer`、`renderTarget`、`outlinePassSelection`、`outlinePassHover`、`grid` 的完整释放链路。
3. **强类型与纯 ESM 模块边界**
   - 锁定 `three` 与 `@types/three` 同主/次版本号（`0.187.x`），清除全部历史 `@ts-expect-error` 补丁。
   - 全库统一使用 `three/addons/*.js`，为未来进一步演进（如按需探索 WebGPU Renderer 或 TSL 节点材质）打好模块基础。
4. **云端自动化视觉回归基础设施（与 `TODO.md` 联动）**
   - 在仓库 `tools/visual-regression/` 下沉淀一套基于无头 `Xvfb` + SwiftShader（`--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`）+ Electron + `canvas` 的确定性截图回归工具（默认仅截屏以保证速度，视频录制作为可选能力供用户指南按需启用）。
   - 该工具既作为本次升级的**核心验收闸门**，也可直接复用于 `TODO.md` 中“软件截图与软件指南视频录制”的长期需求。

---

## 第二部分：分阶段升级实施计划与验收标准

### 2.0 总体执行原则

- **分支策略**：新建独立分支 `chore/upgrade-three-r187`，每个 Phase 独立提交（Commit），确保任意阶段可精准定位与回退。
- **不推送原则**：全部阶段在本地完成验证后再由维护者决定推送时机。
- **硬性闸门**：上一 Phase 验收标准未 100% 达标前，不进入下一 Phase。

---

### Phase 0：视觉基线冻结与无头截图回归工具搭建（r140）

**目标**：在升级代码前，于当前 `r140` 版本冻结全量视觉与行为基线，确保升级后“效果保持一致”有客观量化依据。

**执行步骤**：
1. 搭建 `tools/visual-regression/capture.cjs` 与 `tools/visual-regression/compare.cjs`：
   - 使用 `xvfb-run` 启动无头 Electron，固定渲染参数：`--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --disable-gpu-sandbox`，固定窗口尺寸 `1280×720`（分别跑 `devicePixelRatio = 1` 与 `devicePixelRatio = 2`）。
   - 提供确定性场景注入钩子（关闭随机抖动、固定相机位置/朝向/FOV、等待 EXR/MatCap 异步加载完成且稳定渲染 3 帧后再截帧）。
   - 使用项目内置 `canvas` 计算两张 PNG 的逐像素绝对误差均值（MAE）与超阈值差异像素占比，输出 Diff 热力图（升级对比仅使用截屏，不纳入慢速录屏指标）。
2. 在 `r140` 上采集 **8 个标准回归场景**基线并归档至临时基线目录（不入主仓库 Git，或仅保留脚本）：
   - **S1 默认空视口**：背景色、XY `FloorHelper` 网格、三轴、右上角 `ViewportNavigator`。
   - **S2 正交与自定义平面网格**：Top 正交视图 `OrthoModeGrid` + 非 XY 平面 `CustomGrid`。
   - **S3 MatCap Normal 实体**：立方体 + 圆柱 + 倒角实体（验证 `ceramic_dark.exr`、边线 `LineSegments2`、`polygonOffset` 无 Z-fighting）。
   - **S4 选中与悬停反馈**：实体选中 `OutlinePass` 轮廓、悬停轮廓、单面高亮、单边高亮、曲线控制点高亮。
   - **S5 X-Ray 与 Phantom 预览**：开启 X-Ray、布尔差集半透明红 Phantom 预览与虚线遮挡边。
   - **S6 Rendered PBR 模式**：切换 `isRenderMode = true`，验证 `studio_small_03_1k.exr` 环境光与 `MeshPhysicalMaterial`。
   - **S7 Gizmo 交互态**：激活 Move / Rotate / Scale Gizmo，验证红绿蓝黄等轴线与色块亮度。
   - **S8 ImageEmpty 与 HiDPI 导航器**：加载一张测试图片为 `ImageEmpty`（验证 sRGB 色彩），并在 `dpr = 2` 下截图验证 `ViewportNavigator` 尺寸与坐标。
3. 运行 `npx jest --config jest.ci.config.ts` 与 `npx tsc --noEmit`，记录当前 `r140` 通过基线（75 suites）。

**验收标准**：
- [ ] 8 个场景基线 PNG（含 `dpr=1`、`dpr=2`）全部生成且画面完整无黑屏。
- [ ] 连续两次运行采集脚本，自身对比误差 `MAE < 0.05 / 255` 且差异像素占比 `< 0.01%`（证明渲染环境确定性）。
- [ ] `r140` 基线 `tsc` 与 Jest CI 套件 100% 通过。

---

### Phase 1：依赖升级、模块路径统一与构建/测试链路打通

**目标**：完成 `three@0.187.0` 与 `@types/three@^0.187.0` 升级，打通 TypeScript、Webpack 与 Jest 的纯 ESM 解析。

**执行步骤**：
1. 更新 `package.json`：
   - `"three": "0.187.0"`
   - `"@types/three": "^0.187.0"`
   - 执行 `yarn install` 更新 `yarn.lock`。
2. 批量迁移全部 **47 处** `three/examples/jsm/*` 导入为 `three/addons/*.js`（覆盖 `src/`、`__tests__/`、`__mocks__/`）。
3. 删除 `src/components/viewport/Viewport.tsx` 第 738、748、751 行过时的 `@ts-expect-error` 注释。
4. 适配 `jest.config.ts`：
   - 调整 `transformIgnorePatterns` 确保 `node_modules/three`（纯 ESM）能被 `ts-jest` 正常转换。
   - 如 `ts-jest` 无法直接解析 `three/addons/*`，在 `moduleNameMapper` 中增加 `'^three/addons/(.*)$': '<rootDir>/node_modules/three/examples/jsm/$1'`。
   - 更新 `__tests__/console.ts` 与 `__tests__/viewport/Viewport.test.ts` 中的 `EXRLoader` mock 路径。

**验收标准**：
- [ ] `grep -rn "three/examples/jsm" src/ __tests__/ __mocks__/` 输出为空。
- [ ] `npx tsc --noEmit` 不存在任何模块找不到（TS2307）或 `Unused @ts-expect-error`（TS2578）错误，仅剩待 Phase 2/3 处理的明确 API 变更错误。
- [ ] 单个基础 Jest 用例（如 `__tests__/viewport/GridHelper.test.ts`）可正确加载 `three@0.187.0` 运行，无 ESM `SyntaxError: Cannot use import statement outside a module`。

---

### Phase 2：核心 API 迁移、色彩管理与材质管线重构

**目标**：彻底完成 `r187` 色彩管理、移除废弃 API，使 `tsc` 达到 0 错误。

**执行步骤**：
1. **色彩管理全面切换**：
   - 删除 5 个文件共 **32 处** `.convertSRGBToLinear()`（`GizmoMaterials.ts`、`Viewport.tsx`、`ViewportNavigator.ts`、`Helpers.ts`、`RenderedSceneBuilder.ts`）。
   - 修正 `GizmoMaterials.ts:33, 37` 的 `LineMaterial` 颜色传参（不再对线性色裸调 `.getHex()`）。
   - 更新 `Images.ts:23`：`texture.colorSpace = THREE.SRGBColorSpace`。
   - 更新 `ViewportNavigator.ts:214, 224`：`color.getStyle(THREE.SRGBColorSpace)` 与 `CanvasTexture` 设置 `SRGBColorSpace`。
   - 在 `Viewport.tsx` 用 `OutputPass` 替换 `ShaderPass(GammaCorrectionShader)`，显式设置 `renderer.outputColorSpace = THREE.SRGBColorSpace` 与 `renderer.toneMapping = THREE.NoToneMapping`。
2. **废弃 API 替换**：
   - `Viewport.tsx:177-178`：`autoUpdate` → `matrixWorldAutoUpdate`。
   - `Viewport.tsx:333-336`：`THREE.Clock` → `Timer`（`three/addons/misc/Timer.js`）。
   - `ViewportNavigator.ts:56`：`PlaneBufferGeometry` → `PlaneGeometry`。
   - `ExportFactory.ts:114`：`mergeBufferGeometries` → `mergeGeometries` + 空值防护。
   - 修复 `RenderedSceneBuilder.ts:429-433` `face_unhighlighted_colored_matcap` 属性错写。
3. **RenderTarget 检查**：
   - 检查 `Viewport.tsx:732-755` `makeRenderTarget` 在 Linux（SwiftShader 与原生桌面）下的 `DepthTexture` + `samples: 4` 行为，确保帧缓冲完整。

**验收标准**：
- [ ] 全库扫描 `convertSRGBToLinear`、`sRGBEncoding`、`GammaCorrectionShader`、`PlaneBufferGeometry`、`mergeBufferGeometries`、`.autoUpdate` 均为 0 命中。
- [ ] `npx tsc --noEmit` 返回 0 错误。

---

### Phase 3：后处理 `OutlinePass`、HiDPI `ViewportNavigatorPass` 与射线拾取适配

**目标**：完成高风险自定义渲染与交互模块的现代化升级，并跑通全量单元测试与打包。

**执行步骤**：
1. **迁移 `OutlinePass.js` → `OutlinePass.ts`**：
   - 移除 `skipInvalidateFramebuffer: true`；适配 `r187` `Pass` / `FullScreenQuad` / `CopyShader` 类型签名。
   - 核验 4 个 `ShaderMaterial` GLSL 代码在 WebGL2 + `r187` 下的编译与运行表现（零 shader warning）。
   - 补全 `dispose()`，释放 `fsQuad` 与全部 6 个内部材质，并在 `Viewport.dispose()` 中接入 `composer.dispose()` 与 `outlinePass*.dispose()`。
2. **修复 `ViewportNavigatorPass` r187 离屏 `setViewport` 逻辑**：
   - 区分 `this.renderToScreen` 与离屏 `readBuffer`，离屏模式下按物理像素（`dim * dpr`、`padding * dpr`、`paddingTop * dpr`）设置 `setViewport`。
   - 同步更新 `__tests__/components/GuiLayout.test.ts` 与 `__mocks__/FakeViewport.ts`，补充 `dpr=2` 断言。
3. **适配 `VisualModelRaycasting.ts` 与 `LineSegments2`**：
   - 修复 `InstancedInterleavedBuffer` 构造参数为 `new Float32Array(0)`。
   - 校验 `LineSegments2.raycast()` 与 `ObjectPicker`/`PointPicker` 各命令的 `Line2.threshold` 拾取行为。
   - 核验 18 个自定义 `Object3D` 子类的原型方法与 `dispose()` 链。
4. **ESLint 防回退规则**：
   - 在 `eslint.config.mjs` 禁止引入 `three/examples/jsm/*`。

**验收标准**：
- [ ] `npx jest --config jest.ci.config.ts` 全量 CI 套件 100% 通过（含 `VisualModelRaycasting.test.ts`、`GuiLayout.test.ts`、`ExportFactory.test.ts`、`GridHelper.test.ts`）。
- [ ] `npx jest __tests__/viewport/Viewport.test.ts` 与 `VisualModel.test.ts` 全部通过。
- [ ] `yarn run build`（Electron Forge + Webpack 生产打包）0 错误；无头启动应用控制台无 WebGL / Shader / 运行时异常。

---

### Phase 4：效果一致性视觉回归、性能与显存验收

**目标**：用客观像素级指标与实测数据验证 `r187` 渲染效果、交互精度与资源稳定性。

**执行步骤**：
1. 在与 Phase 0 完全一致的云端无头环境下，用 `r187` 重新采集全部 8 个标准场景截图（`dpr=1` 与 `dpr=2`，仅截屏对比）。
2. 运行 `tools/visual-regression/compare.cjs` 与 `r140` 基线逐场景比对，生成量化报告与 Diff 热力图。
3. 执行专项验证：
   - **HiDPI 导航器校验**：核对 `dpr=1` 与 `dpr=2` 下导航立方体右上角位置与尺寸。
   - **射线拾取专项**：验证面、边、曲线、控制点、Gizmo 轴在透视/正交视图下的命中精度。
   - **显存泄漏检查**：自动化循环「新建实体 → 选中高亮 → 删除 → 切换文档」50 轮，采样 `renderer.info.memory.geometries` 与 `renderer.info.memory.textures`。
   - **性能对比**：运行 `__tests__/Performance.test.ts` 并对比 8 场景截屏总耗时与渲染帧耗时。

**量化验收标准（全部满足方可通过）**：

| 验收维度 | 覆盖场景 / 指标 | 硬性通过阈值 |
| :--- | :--- | :--- |
| **UI / 网格 / 背景 / 轮廓 / Gizmo / ImageEmpty 色彩与几何一致性** | S1、S2、S4、S5、S7、S8 | 通道平均绝对误差 `MAE < 2.0 / 255`；差异超容差（`Δ > 5`）像素占比 `< 0.5%` |
| **HiDPI 视口导航器定位精度** | S1、S8（`dpr=1` & `dpr=2`） | 导航器包围盒像素位置与尺寸误差 `= 0 px`（允许边缘抗锯齿 `≤ 1 px`） |
| **MatCap Normal 实体渲染一致性** | S3 | 平均亮度偏移 `< 2%`；轮廓与边线对齐误差 `≤ 1 px`；无 Z-fighting |
| **Rendered PBR 模式观感验收** | S6 | 允许因 r186–r187 多散射与 EON BRDF 带来的物理级微调，但人工审阅对比图与 Diff 热力图必须确认：**无过曝、无整体发黑、无色带（banding）、无透明排序错误** |
| **WebGL 控制台零错误** | 全部 8 个截屏场景全程 | `0` 个 WebGL error、`0` 个 Shader compile warning、`0` 个 Three.js deprecation warning |
| **显存与性能稳定性** | 50 轮创建/销毁循环 & 帧耗时 | `geometries` / `textures` 计数在循环结束后回归基线（无单调增长）；平均渲染耗时不劣于 `r140` 基线 `+10%` |

---

### Phase 5：设计文档同步与收尾

**目标**：按仓库治理规范同步所有受影响的设计与变更文档。

**执行步骤**：
1. 对照 `docs/AGENTS.md` 映射矩阵，同步刷新以下文档：
   - `docs/deisgn/01-architecture-overview.md`（Three.js 版本升级至 `0.187.0`）
   - `docs/deisgn/04-viewport-and-rendering.md`（更新 `ColorManagement`、`OutputPass`、`Timer`、`OutlinePass.ts`、`ViewportNavigatorPass` 物理像素 DPR 契约与后处理架构图）
   - `docs/deisgn/08-build-testing-and-ci.md`（更新依赖版本、Jest 纯 ESM 配置与无头视觉回归脚本说明）
2. 运行 Wiki 同步校验：
   ```bash
   npx jest __tests__/tools/SyncWikiPrepare.test.ts --config jest.ci.config.ts
   ```
3. 更新根目录 `TODO.md`（将 Three.js 升级与截图基线条目移至已完成里程碑）与 `CHANGELOG.md`（严禁修改 `docs/changes.log`）。

**验收标准**：
- [ ] 上述 3 篇 `docs/deisgn/` 文档版本号、架构图与代码实现 100% 一致。
- [ ] `SyncWikiPrepare.test.ts` 通过，无断链或路径冲突。
- [ ] `git status` 干净，所有变更均在本地分支提交（不推送 `origin`）。

---

### 2.6 关键风险与应对预案

| 风险项 | 触发原因 | 应对与缓解策略 |
| :--- | :--- | :--- |
| **Linux / SwiftShader 下 MSAA + 浮点深度纹理异常** | `Viewport.tsx:737` 在 Linux 下对 `samples: 4` 的 `WebGLRenderTarget` 附加了 `DepthTexture(FloatType)`，r187 WebGL2 校验更严格 | Phase 2 优先在沙盒无头 Linux 验证；若报错，切换为原生 `samples: 4` 深度渲染缓冲（不额外挂载 `FloatType` `DepthTexture`）并验证 Z-buffer 精度 |
| **双倍 Gamma 漏网点导致局部颜色偏暗** | 除 32 处显式 `.convertSRGBToLinear()` 外，可能存在通过 `.getHex()` 往返传递线性色的隐式路径 | Phase 4 对全部 8 个场景逐像素对比，任何亮度系统性偏暗（约 `x^2.2`）的局部区域均可被 Diff 热力图直接定位 |
| **Jest 转换纯 ESM `three` 耗时增加** | `three@0.187.0` 移除 CJS，若 `ts-jest` 对 `node_modules/three` 每次无缓存转译会拖慢单测 | 开启 Jest 缓存，或评估对 `node_modules/three` 使用轻量化 `@swc/jest` / Babel 转换器 |
| **`Line2` 屏幕像素阈值在透视/正交下微漂** | `r140 -> r187` 间 `LineSegments2.raycast()` 演进 | 以 `VisualModelRaycasting.test.ts` 与实机点击验证为准，必要时按比例校准 `ObjectPicker` / `PointPicker` 的 `Line2.threshold` |
| **Rendered PBR 模式与 `r140` 亮度存在物理级差异** | r186–r187 PMREM 与 EON 漫反射 BRDF 升级 | 属于 Three.js 物理准确度提升；若默认 `defaultPhysicalMaterial` 观感偏暗/偏亮，可通过微调 `scene.environmentIntensity`（r163+ 原生属性）对齐整体曝光 |

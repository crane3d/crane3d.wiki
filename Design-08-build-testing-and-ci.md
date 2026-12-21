# 08. 构建、测试、打包与 CI 工程规范

> 核心源码：`package.json`, `tsconfig.json`, `forge.config.js`, `webpack.*.config.js`, `jest.ci.config.ts`, `eslint.config.mjs`, `.github/workflows/ci.yml`, `.github/workflows/sync-wiki.yml`, `AGENTS.md`, `docs/AGENTS.md`

## 1. 开发环境、原生模块校验与常用命令

仓库使用 **Node.js `26.15.0` LTS**（`.nvmrc`）+ 内置 **Yarn `4.19.0`**（`.yarn/releases/yarn-4.19.0.cjs`，`nodeLinker: node-modules`）+ **Electron `45.7.0`** + **Electron Forge `8.0.1`** + **TypeScript `6.0.3`**（`moduleResolution: "bundler"`，`src/types.d.ts`）+ **Jest `30.5.2`** + **ESLint `10.17.0`** + **CMake `3.22+` / C++17 编译器**（Windows: Visual Studio 2022 MSVC；macOS: Xcode CLT；Linux: `build-essential`）。

### 1.1 `tools/ensure-smlib.cjs` 原生模块校验与自动重编机制
* `yarn install --immutable` 仅安装 JS/Electron 依赖，不编译 `build/Release/smlib.node`。
* `start`、`package`、`make`、`publish`、`test`、`ci` 均在 `package.json` 中显式串联 `yarn ensure:smlib`（`node tools/ensure-smlib.cjs`）：
  * `build/Release/smlib.node` 已存在且**不早于** `backends/smlib/src/` 与 `CMakeLists.txt` 的修改时间时，约 10ms 快速跳过；
  * 当 `smlib.node` 缺失或检测到 C++ 源码 / `CMakeLists.txt` 变更过期时，先校验 `external/usd-brep` 子模块是否就绪，随后自动执行 CMake Release 增量重编。
* 如需彻底清理缓存重编，可执行 `yarn clean:smlib && yarn build:smlib`。

| 任务 | 命令 | 说明 |
| :--- | :--- | :--- |
| **初始化子模块** | `git submodule update --init --recursive` | 拉取 `external/usd-brep`（SMLib 源码） |
| **安装依赖** | `yarn install --immutable` | 按 Yarn 4 lockfile 锁定安装 JS 依赖 |
| **校验 SMLib 插件** | `yarn ensure:smlib` | 运行 `tools/ensure-smlib.cjs`：缺失或源码过期时自动编译 `smlib.node` |
| **强制编译 SMLib** | `yarn build:smlib` | 强制执行 CMake 增量编译 `backends/smlib` -> `build/Release/smlib.node` |
| **清理 SMLib 构建** | `yarn clean:smlib` | 删除 `backends/smlib/build` 与 `build/Release/smlib.node` |
| **C++ 单元测试** | `yarn test:smlib:cpp` | 编译并运行 `smlib_smoke` 与 `smlib_unit_tests`（414 项断言） |
| **启动开发模式** | `yarn start` | `ensure:smlib` + 启动 Electron Forge 8 + Webpack 5 开发服务器 |
| **类型检查** | `yarn typecheck` | TypeScript `6.0.3` 严格检查（`tsc --noEmit`，`isolatedModules: true`） |
| **代码规范检查** | `yarn lint` | 运行 ESLint `10.17.0` flat config（`eslint.config.mjs`） |
| **全量 CI 测试** | `yarn ci` | `ensure:smlib` + 运行 `jest.ci.config.ts` 全量 **119 个测试套件**（`<rootDir>/__tests__/**/*.test.ts` 自动发现） |
| **本地 ASan 检查** | `yarn check:asan` | 启用 CMake `ENABLE_ASAN=ON`（MSVC `/EHsc /Zi /FS /fsanitize=address`；GCC/Clang `-fsanitize=address`）运行全部 414 项 C++ 断言 |
| **本地内存/句柄压测** | `yarn check:leaks` | 运行 200 轮原生建模、网格化与 SMB 序列化压测，断言零句柄泄漏与内存平稳 |
| **提交前一键体检** | `yarn check:local` | 依次执行 `typecheck`、`ensure:smlib`、`check:leaks`、`check:asan` 与核心 Jest 套件 |
| **收集诊断报告** | `yarn diag:collect` | 汇总最近一次运行/崩溃会话（`--crash`）生成符号化 `diagnostic-report.txt` |
| **性能基准** | `yarn bench` | 运行 `__tests__/Performance.test.ts` |
| **应用打包** | `yarn package` | `ensure:smlib` + 构建独立 Electron 45 应用至 `out/`（自动内嵌 `smlib.node`） |
| **生成安装包** | `yarn make` | `ensure:smlib` + 生成跨平台安装包（Windows Squirrel、macOS ZIP、Linux DEB/RPM/Flatpak/Snap） |

## 2. 双端 Webpack 5 与 Electron Forge 8 打包管线

```mermaid
flowchart LR
    A["external/usd-brep + backends/smlib"] -->|"yarn build:smlib"| B["build/Release/smlib.node (+ .pdb)"]
    C["src/index.ts"] -->|"webpack.main.config.js"| D[".webpack/main/index.cjs + dot-crane3d/"]
    E["src/renderer.ts"] -->|"webpack.renderer.config.js"| F["Renderer Bundle + CSS/HDRI/MatCap"]
    B & D & F -->|"electron-forge 8 package/make"| G["跨平台桌面产物 (out/)"]
```

* **`webpack.main.config.js`** (`electron-main`)：编译主进程至 `package.json` `main` 指定的 `.webpack/main/index.cjs`，并将 `dot-crane3d/` 默认配置复制到产物目录。
* **`webpack.renderer.config.js`** (`electron-renderer`)：编译渲染进程 Preact JSX、Tailwind CSS、静态资源并拷贝 `build/Release/smlib.node`；开发模式关闭 Terser 压缩以加快热构建并保留清晰堆栈，生产模式开启 `keep_classnames` 压缩。
* **`forge.config.js` 预编译保护**：当 `build/Release/smlib.node` 已由 CMake 构建就绪时，自动同步 `.forge-meta` 避免 `@electron/rebuild` (`4.2.1`) 误清空预编译产物。

## 3. 分层测试体系 (`jest.ci.config.ts`)

CI 测试已全面切换为 `<rootDir>/__tests__/**/*.test.ts` 全量自动发现，覆盖 **119 个 Jest 套件** + **414 项 C++ 单元测试断言**，分为七大层次：

| 测试层次 | 覆盖位置 | 核心验证内容 |
| :--- | :--- | :--- |
| **C++ 内核单元测试** | `backends/smlib/tests/unit_tests.cpp` | 基本体、曲线、实体算子、查询、网格化策略、崩溃诊断、CSMB v1 序列化与 `HandleTable` 零泄漏（414 项断言，支持 ASan） |
| **内核分析与不变量** | `__tests__/kernel/analytical/`, `__tests__/kernel/invariants/` | 体积/面积/弧长解析真值、网格绕序一致性、3 层拓扑 ID、CoW 不可变性、2D DCEL 区域提取、1,000 轮内存压测 |
| **建模命令与韧性矩阵** | `__tests__/commands/` | 全量建模命令、轮廓点/段编辑、参数/选项组合矩阵（`CommandParameterMatrix` / `CommandOptionMatrix`）、24 工厂拖拽错误韧性（`KernelErrorResilience`）与 E2E 闭环 |
| **视口、选择、捕捉与编辑器** | `__tests__/viewport/`, `__tests__/selection/`, `__tests__/visual_model/`, `__tests__/editor/` | 视口控制/选框投射/点击拾取、选择集转换与拓扑环路扩展、捕捉策略与缓存、曲线/区域/事务管理、历史栈与文档导入导出 |
| **诊断与工程工具** | `__tests__/diagnostics/`, `__tests__/tools/` | 按会话日志/轮转/保留策略、诊断报告导出与符号化、崩溃备份隔离、`ensure-smlib` 与 Wiki 同步预处理（`SyncWikiPrepare`） |
| **UI 布局与组件回归** | `__tests__/components/GuiLayout.test.ts`, `UiComponents.test.ts` | 便携 JSDOM 26 环境（`__tests__/jsdom-env.js`）：全画幅布局契约、多分辨率零遮挡、鼠标透传、`TitleBar`/菜单交互与事件异常防护 |
| **全命令对话框覆盖** | `__tests__/components/CommandDialogs.test.ts` | 自动扫描并验证全部 29 个 `*Dialog.tsx` 挂载、参数联动与事件安全 |

> **测试与文档双同步约束 (`AGENTS.md` & `docs/AGENTS.md`)**：
> 1. 修改 GUI 布局、HUD Web Components 或任意命令对话框/功能时，必须同步更新并通过 `__tests__/components/` 下的对应单元测试。
> 2. 修改涉及架构、构建链、内核边界、诊断或 UI 布局的代码时，必须按 [`docs/AGENTS.md`](https://github.com/crane3d/crane3d/blob/master/docs/AGENTS.md) 映射表同步刷新对应的 `docs/deisgn/` 文档。

## 4. 扩展新建模命令的标准步骤

1. **几何工厂 (`src/commands/<tool>/<Tool>Factory.ts`)**：继承 `GeometryFactory`（或 `PossiblyBooleanFactory`），通过 `getKernel()` 与 `getKernelQueue()` 调用 SMLib 算子，严格管理 `HandleRef` 生命周期，使用 `KernelOperationError` 报告内核失败并做好 `< 1e-4` 亚公差保护（禁止引入 Three.js 几何计算）。
2. **交互 Gizmo 与对话框**：按需继承 `CompositeGizmo` 与 `AbstractDialog` 编写视口手柄与参数面板。
3. **命令协程 (`<Tool>Command.ts`)**：继承 `Command`，使用 `CancellablePromise` 串联拾取、Gizmo 交互与 `factory.commit()`。
4. **注册、测试与文档**：在 `src/commands/GeometryCommands.ts`、`src/components/toolbar/icons.ts` 与 `src/startup/default-keymap.ts` 完成注册；补齐 `__tests__/commands/`、`__tests__/components/` 单元测试与 `docs/cmds/<Tool>Command.md` 命令文档。

## 5. CI、Wiki 自动同步与演进约束

* **主 CI 工作流 (`.github/workflows/ci.yml`)**：使用 Node.js `26.15.0` + Corepack Yarn 4 与 `submodules: recursive`，依次执行 `yarn install --immutable`、`yarn build:smlib`、`yarn test:smlib:cpp`、`yarn lint && yarn exec tsc --noEmit`、`yarn ci` 与 `yarn package`。
* **Wiki 自动同步工作流 (`.github/workflows/sync-wiki.yml`)**：监听 `master` 分支下 `docs/**` 改动（并支持 `workflow_dispatch` 手动触发），运行 `tools/sync-wiki-prepare.cjs` 将 `docs/` 扁平化防重名映射、自动改写相对链接与图片 Raw URL、生成 `Home.md` / `_Sidebar.md` / `_Footer.md` 与各板块索引页（`Design-Index` / `Features-Index` / `Commands-Index` / `Plans-Index` / `Topics-Index`，覆盖 `docs/topics/` 技术专题）后自动推送至 GitHub Wiki。
* **核心版本边界**：
  * **Three.js 锁定 `0.187.0`**：保留 `WebGLRenderer` 路径，通过 ESLint `no-restricted-imports` 禁止旧版 `three/examples/jsm/*` 路径；重大渲染变更可通过 `tools/visual-regression/`（`Xvfb` + Electron SwiftShader 无头截图比对，详见 `docs/google.md`）验证视觉回归。
  * **C++ 格式化**：统一由 `.clang-format` 管控。
  * **提交规范**：遵循 Conventional Commits（`<type>(<scope>): <summary>`）。

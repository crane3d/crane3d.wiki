# 08. 构建、测试、打包与 CI 工程规范

> 核心源码：`package.json`, `forge.config.js`, `webpack.*.config.js`, `jest.ci.config.ts`, `.github/workflows/ci.yml`, `AGENTS.md`

## 1. 开发环境、原生模块校验与常用命令

仓库使用 **Node.js `22.x`** + 内置 **Yarn `3.1.1`**（`.yarn/releases/yarn-3.1.1.cjs`，`nodeLinker: node-modules`）+ **Electron `35.x` LTS** + **CMake `3.20+` / C++17 编译器**（Windows: Visual Studio 2022 MSVC；macOS: Xcode CLT；Linux: `build-essential`）。

### 1.1 `tools/ensure-smlib.cjs` 原生模块校验机制
* `yarn install --immutable` 仅安装 JS/Electron 依赖，不编译 `build/Release/smlib.node`。
* `start`、`package`、`make`、`publish`、`test`、`ci` 均在 `package.json` 中显式串联 `yarn ensure:smlib`（`node tools/ensure-smlib.cjs`）：
  * `build/Release/smlib.node` 已存在时约 10ms 快速跳过；
  * 缺失时先检查 `external/usd-brep` 子模块是否就绪，再自动执行 CMake Release 编译。
* 修改 `backends/smlib/` C++ 源码后，需显式执行 `yarn build:smlib`（`--force` 增量重编）或 `yarn clean:smlib && yarn build:smlib`。

| 任务 | 命令 | 说明 |
| :--- | :--- | :--- |
| **初始化子模块** | `git submodule update --init --recursive` | 拉取 `external/usd-brep`（SMLib 源码） |
| **安装依赖** | `yarn install --immutable` | 按 Yarn 3 lockfile 锁定安装 JS 依赖 |
| **校验 SMLib 插件** | `yarn ensure:smlib` | 运行 `tools/ensure-smlib.cjs`：仅在缺失 `smlib.node` 时自动编译 |
| **强制编译 SMLib** | `yarn build:smlib` | 强制执行 CMake 增量编译 `backends/smlib` -> `build/Release/smlib.node` |
| **清理 SMLib 构建** | `yarn clean:smlib` | 删除 `backends/smlib/build` 与 `build/Release/smlib.node` |
| **C++ 单元测试** | `yarn test:smlib:cpp` | 编译并运行 `smlib_smoke` 与 `smlib_unit_tests`（348 项断言） |
| **启动开发模式** | `yarn start` | `ensure:smlib` + 启动 Electron Forge + Webpack 5 开发服务器 |
| **类型检查** | `yarn typecheck` | TypeScript `5.9.3` 严格检查（`tsc --noEmit`，`isolatedModules: true`） |
| **代码规范检查** | `yarn lint` | 运行 ESLint v9 flat config（`eslint.config.mjs`） |
| **全量 CI 测试** | `yarn ci` | `ensure:smlib` + 运行 `jest.ci.config.ts` 全部 **69 个测试套件**（含内存压测与 UI 测试） |
| **性能基准** | `yarn bench` | 运行 `__tests__/Performance.test.ts` |
| **应用打包** | `yarn package` | `ensure:smlib` + 构建独立 Electron 35 应用至 `out/`（自动内嵌 `smlib.node`） |
| **生成安装包** | `yarn make` | `ensure:smlib` + 生成跨平台安装包（Windows Squirrel、macOS ZIP、Linux DEB/RPM/Flatpak/Snap） |

## 2. 双端 Webpack 5 与 Electron Forge 7 打包管线

```mermaid
flowchart LR
    A["external/usd-brep + backends/smlib"] -->|"yarn build:smlib"| B["build/Release/smlib.node"]
    C["src/index.ts"] -->|"webpack.main.config.js"| D["Main Bundle + dot-crane3d/"]
    E["src/renderer.ts"] -->|"webpack.renderer.config.js"| F["Renderer Bundle + CSS/HDRI/MatCap"]
    B & D & F -->|"electron-forge package/make"| G["跨平台桌面产物 (out/)"]
```

* **`webpack.main.config.js`** (`electron-main`)：编译主进程并将 `dot-crane3d/` 默认配置复制到产物目录。
* **`webpack.renderer.config.js`** (`electron-renderer`)：编译渲染进程 Preact JSX、Tailwind CSS、静态资源并拷贝 `build/Release/smlib.node`。
* **`forge.config.js` 预编译保护**：当 `build/Release/smlib.node` 已由 CMake 构建就绪时，自动同步 `.forge-meta` 避免 `@electron/rebuild` 误清空预编译产物。

## 3. 分层测试体系 (`jest.ci.config.ts`)

CI 测试覆盖 **69 个 Jest 套件** + **C++ 单元测试**，分为五大层次：

| 测试层次 | 覆盖位置 | 核心验证内容 |
| :--- | :--- | :--- |
| **C++ 内核单元测试** | `backends/smlib/tests/unit_tests.cpp` | 基本体、曲线、实体算子、查询、CSMB v1 序列化与 `HandleTable` 零泄漏（348 项断言） |
| **内核分析与不变量** | `__tests__/kernel/analytical/`, `__tests__/kernel/invariants/` | 体积/面积/弧长解析真值、3 层拓扑 ID、CoW 不可变性、2D DCEL 区域提取、1,000 轮内存压测 |
| **建模命令与矩阵** | `__tests__/commands/` | 全量建模命令、参数组合矩阵（`CommandParameterMatrix` / `CommandOptionMatrix`）与 E2E 闭环 |
| **UI 布局与组件回归** | `__tests__/components/GuiLayout.test.ts`, `UiComponents.test.ts` | 便携 JSDOM 环境（`__tests__/jsdom-env.js`）：全画幅布局契约、多分辨率零遮挡、鼠标透传、`TitleBar`/菜单交互与事件异常防护 |
| **全命令对话框覆盖** | `__tests__/components/CommandDialogs.test.ts` | 自动扫描并验证全部 29 个 `*Dialog.tsx` 挂载、参数联动与事件安全 |

> **测试同步约束 (`AGENTS.md`)**：修改 GUI 布局、HUD Web Components 或任意命令对话框/功能时，必须同步更新并通过 `__tests__/components/` 下的对应单元测试后方可推送。

## 4. 扩展新建模命令的标准步骤

1. **几何工厂 (`src/commands/<tool>/<Tool>Factory.ts`)**：继承 `GeometryFactory`（或 `PossiblyBooleanFactory`），通过 `getKernel()` 与 `getKernelQueue()` 调用 SMLib 算子，严格管理 `HandleRef` 生命周期。
2. **交互 Gizmo 与对话框**：按需继承 `CompositeGizmo` 与 `AbstractDialog` 编写视口手柄与参数面板。
3. **命令协程 (`<Tool>Command.ts`)**：继承 `Command`，使用 `CancellablePromise` 串联拾取、Gizmo 交互与 `factory.commit()`。
4. **注册与测试**：在 `src/commands/GeometryCommands.ts`、`src/components/toolbar/icons.ts` 与 `src/startup/default-keymap.ts` 完成注册，并在 `__tests__/commands/` 与 `__tests__/components/` 补齐单元测试。

## 5. 三平台 CI 与演进约束

* **GitHub Actions (`.github/workflows/ci.yml`)**：在 `ubuntu-latest`、`windows-latest`、`macos-latest` 三平台矩阵上使用 `submodules: recursive` 拉取代码，依次执行 `yarn install --immutable`、`yarn build:smlib`、`yarn test:smlib:cpp`、`yarn lint && yarn exec tsc --noEmit`、`yarn ci` 与 `yarn package`。
* **核心版本边界**：
  * **Three.js 锁定 `^0.140.0`**：视口后处理与可视化构建器绑定 r140 接口，禁止随意跨大版本升级。
  * **C++ 格式化**：统一由 `.clang-format` 管控。
  * **提交规范**：遵循 Conventional Commits（`<type>(<scope>): <summary>`）。

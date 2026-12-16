# Crane3D 跨平台诊断、日志、崩溃捕获与本地内存检查技术方案及实施计划

## 1. 背景与目标

### 1.1 现状痛点

当前 Crane3D（Electron 45 + TypeScript + `smlib.node` 原生 C++ 几何内核）在排错方面存在以下明显短板：

1. **原生崩溃缺少精确现场**：当 `smlib.node` 发生悬空指针解引用、越界读写或未捕获异常时，Electron 主进程仅能看到 `Renderer process gone: reason=crashed exitCode=-1073741819 (0xC0000005)` 等退出码，无法直接定位到具体的 C++ 源文件、函数名和行号。
2. **缺少统一落盘日志**：日志分散在主进程与渲染进程的 `console.log` 中；渲染进程一旦崩溃或窗口关闭，所有控制台输出即刻丢失，且没有日志级别控制与历史归档。
3. **句柄与内存泄漏不可见**：虽然 `smlib.node` 已提供 `getHandleStats()`，但运行时未接入自动巡检，也缺少原生进程 RSS、V8 `arrayBuffers` 与 Three.js GPU 资源的统一观测。
4. **CI 反馈周期过长**：GitHub Actions 三端流水线耗时较长，不适合日常开发阶段高频自检；缺少一套在本地几秒到几十秒内手工触发的跨平台 ASan / 内存泄漏体检工具。

### 1.2 设计目标与原则

- **全平台一致**：完整支持 Windows、macOS、Linux，仅依赖各平台系统自带 API 与现有工具链，不引入重型第三方原生依赖（如 Crashpad/Breakpad 外部编译链）。
- **按会话（Per-Session）隔离**：**每次启动应用创建一个独立会话目录**，本次运行的元数据、统一日志、内存快照、原生崩溃报告与汇总诊断报告全部归档在同一会话中，绝不与历史运行串味。
- **低侵入、低开销**：正常建模状态下对渲染帧率与 N-API 调用耗时几乎零影响；崩溃捕获路径严格遵循信号安全 / 极简内存原则。
- **本地优先的检查闭环**：提供跨平台本地手工触发命令（`yarn check:asan`、`yarn check:leaks`、`yarn check:local`、`yarn diag:collect`），不依赖慢速远程 CI。
- **面向协作排错**：一键生成结构化纯文本诊断报告 `diagnostic-report.txt`，直接提供给开发者或 AI 即可在第一时间定位到精确代码位置与复现轨迹。

---

## 2. 总体架构与按会话（Per-Session）存储模型

### 2.1 系统分层架构

```text
+-----------------------------------------------------------------------+
|  Electron Main Process (src/index.ts + src/diagnostics/SessionManager)|
|  - 创建/清理会话目录、维护 session.json                                  |
|  - 统一写 app.log / memory.jsonl                                      |
|  - 监听 uncaughtException / unhandledRejection / render-process-gone  |
|  - 崩溃后自动或手动汇总生成 diagnostic-report.txt                       |
+---------------------------^---------------------------^---------------+
                            | IPC (log / stage / mem)   | env: CRANE3D_SESSION_DIR
+---------------------------+---------------+   +-------+---------------------------+
| Electron Renderer Process                 |   | Native Addon (smlib.node)         |
| - 统一 Logger 封装 (INFO/WARN/ERROR...)    |   | - crash_diagnostics.cc/.h         |
| - 全局错误 / webglcontextlost 拦截          |   |   * 跨平台崩溃信号/异常处理器       |
| - DiagnosticsMonitor (HandleStats +       |   |   * 64 槽 N-API 黑匣子环形缓冲     |
|   V8 Memory + Three.js GPU 巡检)          |   | - getProcessMemoryStats()         |
| - 菜单入口：Export Diagnostic Report       |   | - getRecentNativeCalls()          |
+-------------------------------------------+   +-----------------------------------+
```

### 2.2 会话目录结构

日志根目录优先读取环境变量 `CRANE3D_LOG_DIR`，未设置时使用 Electron 标准日志路径 `app.getPath('logs')`：

- **Windows**：`%APPDATA%\Crane3D\logs\sessions\`
- **macOS**：`~/Library/Logs/Crane3D/sessions/`
- **Linux**：`~/.config/Crane3D/logs/sessions/`

每次启动生成一个独立会话目录，命名格式为 `YYYY-MM-DD_HH-mm-ss_pid<PID>`：

```text
<logs>/sessions/2026-12-16_00-05-12_pid12345/
├── session.json           # 会话元数据与最终退出状态
├── app.log                # 本次会话统一日志（Main + Renderer + Startup 阶段）
├── memory.jsonl           # 本次会话的内存、句柄与 GPU 巡检时间序列（JSON Lines）
├── native-crash.log       # 若本次会话发生 C++ 原生崩溃：调用栈 + 黑匣子轨迹
└── diagnostic-report.txt  # 手动导出或崩溃时自动汇总的纯文本诊断报告
```

### 2.3 `session.json` 结构定义

```json
{
  "sessionId": "2026-12-16_00-05-12_pid12345",
  "appVersion": "0.7.2",
  "electronVersion": "45.7.0",
  "nodeVersion": "26.15.0",
  "platform": "win32",
  "arch": "x64",
  "osRelease": "10.0.22631",
  "cpuModel": "AMD Ryzen ...",
  "startedAt": "2026-12-16T00:05:12.345Z",
  "endedAt": null,
  "status": "running",
  "lastStartupStage": "backup-load-loaded",
  "crash": {
    "reason": "crashed",
    "exitCode": -1073741819,
    "exitCodeHex": "0xC0000005",
    "hasNativeCrashLog": true,
    "occurredAt": "2026-12-16T00:05:40.102Z"
  }
}
```

### 2.4 会话生命周期与清理策略

1. **启动初始化（Main）**：
   - `SessionManager.init()` 在 `app.on('ready')` 之前创建本次会话目录与初始 `session.json`（`status: "running"`）。
   - 将 `process.env.CRANE3D_SESSION_DIR` 与 `process.env.CRANE3D_SESSION_ID` 注入环境，确保渲染进程与 `smlib.node` 原生层天然写入同一个会话目录。
   - 检查上一次会话：若上一次会话存在 `native-crash.log` 或 `status === "running"`（硬崩溃未正常退出），记录 `previousCrashSessionDir`，便于一键导出上次崩溃现场。
2. **崩溃响应（Main）**：
   - 监听 `webContents.on('render-process-gone')`，更新 `session.json`（`status: "crashed"` 及退出码/十六进制码），并立即生成该会话的 `diagnostic-report.txt`，在控制台打印该报告的完整路径。
3. **正常退出（Main）**：
   - 在 `app.on('before-quit')` / `will-quit` 中将 `session.json` 更新为 `status: "exited"`、`endedAt`，并关闭文件流。
4. **自动滚动清理**：
   - 每次启动清理旧会话，默认保留 **最近 15 个普通会话** + **最近 5 个包含崩溃记录的会话**（上限 20 个目录），防止长期开发占用过多磁盘。

---

## 3. 跨平台统一日志系统（Logger）

### 3.1 模块划分

- **`src/diagnostics/SessionManager.ts`**（仅 Main 进程使用）：管理会话目录、`session.json`、日志写入流、滚动清理与报告汇总。
- **`src/diagnostics/Logger.ts`**（Main & Renderer 通用接口）：
  - 提供 `logger.debug / info / warn / error / fatal(scope, message, meta?)`。
  - 默认级别为 `INFO`，可通过环境变量 `CRANE3D_LOG_LEVEL=debug` 开启全量调试输出。
  - 输出格式统一为可读单行文本：
    ```text
    [2026-12-16T00:05:12.401Z] [INFO ] [renderer:Startup] kernel-init-done {"version":"10.0.0"}
    ```

### 3.2 跨进程写入与防丢机制

- **Main 进程**：直接追加写入 `<sessionDir>/app.log`，同时镜像输出到终端（开发模式）。
- **Renderer 进程**：
  - `DEBUG / INFO / WARN`：通过异步 `ipcRenderer.send('diag:log', entry)` 发往主进程写入，不阻塞交互渲染。
  - `ERROR / FATAL` 与启动关键节点（`Startup`）：通过 `ipcRenderer.sendSync('diag:log-sync', entry)` 同步落盘，保证即使下一毫秒发生 `0xC0000005` 崩溃，最后一条关键日志也已经安全落盘。
- **单文件保护**：单会话 `app.log` 超过 10MB 时自动截断轮转为 `app.log.1`，防止死循环打爆磁盘。

### 3.3 全局异常与渲染异常拦截

- **Main 进程**：`process.on('uncaughtException')`、`process.on('unhandledRejection')`、`app.on('child-process-gone')`、`webContents.on('render-process-gone')`。
- **Renderer 进程**：`window.addEventListener('error')`、`window.addEventListener('unhandledrejection')`、Three.js 画布的 `webglcontextlost` / `webglcontextrestored`。

---

## 4. 跨平台原生崩溃捕获与黑匣子轨迹

在 `backends/smlib/src/` 新增 `crash_diagnostics.h` 与 `crash_diagnostics.cc`，通过 `InitContext()`（或模块加载时）自动初始化，输出文件路径固定为 `<CRANE3D_SESSION_DIR>/native-crash.log`（若未设置环境变量，则回退到 `<os.tmpdir()>/crane3d/native-crash-<pid>.log`）。

### 4.1 N-API 黑匣子环形缓冲（Flight Recorder，全平台通用）

- 定义固定容量 **64 槽** 的静态环形数组（零动态堆分配）：
  ```cpp
  struct NativeCallRecord {
      uint64_t seq;
      uint64_t startTimeMs;
      uint64_t durationUs;
      char opName[48];
      int64_t primaryHandleId;   // -1 表示无句柄
      int32_t statusCode;        // 0=in-flight, 1=ok, -1=error
  };
  ```
- 在 `addon.cc` 各导出函数入口放置轻量 RAII 守卫 `NativeCallScope scope("tessellate", handle.index);`：
  - 构造时写入当前槽位（`statusCode = 0` 表示正在执行）；
  - 析构时回填 `durationUs` 与 `statusCode`。
- 一旦发生原生崩溃，崩溃处理器直接遍历静态环形缓冲区，将 **正在执行中的原生函数** 及前 63 条调用记录用纯低层 I/O 写入 `native-crash.log`。
- 同时向 JS 暴露 `getRecentNativeCalls()`，供正常运行时导出诊断报告使用。

### 4.2 分平台原生调用栈捕获

#### Windows (MSVC)

- **构建符号**：在 `backends/smlib/CMakeLists.txt` 中，MSVC Release 模式下为 `smlib` 目标添加 `/Zi` 编译选项与 `/DEBUG` 链接选项，生成 `smlib.pdb` 并在 `POST_BUILD` 中随 `smlib.node` 一同复制到 `build/Release/smlib.pdb`（仅生成外部符号文件，不影响 Release 性能）。
- **异常捕获**：调用 `SetUnhandledExceptionFilter(CraneUnhandledExceptionFilter)`。
- **堆栈符号化**：使用 Windows 系统自带的 `DbgHelp.lib`（`SymInitialize`、`StackWalk64`、`SymFromAddr`、`SymGetLineFromAddr64`），直接输出：
  - 异常代码与名称（如 `0xC0000005 EXCEPTION_ACCESS_VIOLATION`）与异常地址；
  - 最多 32 帧调用栈：`#00 crane::smlib::TessellateBrep (backends/smlib/src/tessellator.cc:428)`；
  - 黑匣子最近 64 步 N-API 调用轨迹。

#### macOS & Linux (Clang / GCC)

- **构建符号**：在 `backends/smlib/CMakeLists.txt` 中，为非 MSVC 编译器添加 `-g1 -fno-omit-frame-pointer`（最小行号表，几乎不增加体积和编译时间）。
- **信号捕获**：
  - 使用 `sigaltstack` 预分配 64KB 备用信号栈（避免栈溢出导致处理器本身崩溃）。
  - 注册 `sigaction` 拦截 `SIGSEGV`、`SIGABRT`、`SIGBUS`、`SIGFPE`、`SIGILL`，并将原处理器保存以便写盘完成后恢复并重新触发默认退出。
- **信号安全写盘**：
  - 严格只调用 async-signal-safe 函数（`open`、`write`、`close`、`backtrace`、`backtrace_symbols_fd`），把信号编号、故障地址 `si_addr`、原始调用栈帧及静态黑匣子环形缓冲直接写入 `native-crash.log`。
- **事后行号还原**：
  - 在 `tools/symbolize-crash.cjs`（以及 `diagnostic-report.txt` 生成阶段）自动检测平台：macOS 调用 `atos`，Linux 调用 `llvm-symbolizer` 或 `addr2line`，将 `native-crash.log` 中的偏移地址自动还原为精确 `文件:行号`。

---

## 5. 跨平台内存、句柄与 GPU 资源泄漏监控

### 5.1 原生层新增接口

在 `backends/smlib/src/addon.cc`（及 `src/kernel/interfaces.ts`、`src/kernel/smlib/`、`src/kernel/mock/`）新增两个只读诊断方法：

1. **`getProcessMemoryStats()`**：
   - **Windows**：`GetProcessMemoryInfo(GetCurrentProcess(), ...)` → `rssBytes` (`WorkingSetSize`)、`privateBytes` (`PagefileUsage`)。
   - **macOS**：`task_info(mach_task_self(), MACH_TASK_BASIC_INFO, ...)` → `rssBytes` (`resident_size`)、`virtualBytes`。
   - **Linux**：读取 `/proc/self/statm` → `rssBytes`、`virtualBytes`。
2. **`getRecentNativeCalls()`**：返回黑匣子环形缓冲中最近 64 条原生调用记录数组。

### 5.2 前端运行期监控（`src/diagnostics/DiagnosticsMonitor.ts`）

- **采集触发时机**：
  - 应用启动完成（`backup-load-*` 之后）记一次基线快照；
  - 每次 `commandFinishedSuccessfully`、`New Document` 执行后做一次轻量增量巡检；
  - 每隔 60 秒记录一条周期快照写入 `<sessionDir>/memory.jsonl`。
- **单条快照内容**：
  ```json
  {
    "ts": "2026-12-16T00:08:00.000Z",
    "trigger": "command:ExtrudeCommand",
    "handles": { "activeBrepCount": 2, "activeCurveCount": 1, "activeSurfaceCount": 0, "totalAllocated": 45, "totalDisposed": 42 },
    "scene": { "solids": 2, "curves": 1, "undoStackDepth": 5 },
    "memory": { "rssMB": 312.4, "heapUsedMB": 86.2, "externalMB": 14.5, "arrayBuffersMB": 8.1 },
    "gpu": { "geometries": 18, "textures": 4 }
  }
  ```
- **泄漏自动告警规则**：
  - 执行 `New Document`（清空文档与撤销栈）后，若 `activeBrepCount + activeCurveCount + activeSurfaceCount > 0`，立即写入一条 `[WARN] [DiagnosticsMonitor] Handle leak detected after New Document` 日志。
  - 若连续 5 次命令后，`activeHandles - expectedMaxUndoHandles` 持续单调递增，写入 `[WARN]` 日志并记录最近执行的命令序列。

---

## 6. 本地手工触发的快速检查工具（替代慢速 CI）

在 `tools/` 下提供四个跨平台 Node 脚本，并在 `package.json` 注册对应 `scripts`，开发期间随时按需手工运行：

### 6.1 `yarn check:asan`（`tools/check-asan.cjs`）

- **作用**：在本地用 AddressSanitizer 编译并运行全部 400+ 项 SMLib C++ 单元测试，专门抓取悬空指针（UAF）、堆/栈越界、Double-Free。
- **跨平台实现**：
  - 使用独立构建目录 `backends/smlib/build-asan`（与日常 `backends/smlib/build` 完全隔离，增量编译仅需数秒）。
  - **Windows (MSVC)**：自动检测 Visual Studio / CMake，传入 `/fsanitize=address`（并自动将 MSVC ASan runtime DLL 目录加入运行 `PATH`）。
  - **macOS (Clang)**：传入 `-fsanitize=address -fno-omit-frame-pointer`。
  - **Linux (GCC/Clang)**：传入 `-fsanitize=address -fno-omit-frame-pointer`，并支持 `--leaks` 参数开启 `ASAN_OPTIONS=detect_leaks=1`。
- **默认模式**：优先对 `backends/smlib/src/*.cc` 与 `unit_tests.cpp` 启用 ASan 并链接已编好的静态库（首次约 3 秒，增量 1 秒）；传入 `--full` 时对全量 `smlib_kernel` + `SM_API` 也开启 ASan 编译。

### 6.2 `yarn check:leaks`（`tools/check-leaks.cjs`）

- **作用**：直接加载本地已编译的 `build/Release/smlib.node`，三端统一执行 200 轮高频建模压测（涵盖：原语、圆/多边形创建、平面区域、拉伸、旋转、布尔并/差/交、圆角、多质量档离散、SMB 序列化/反序列化、销毁）。
- **自动判定门禁**：
  1. 压测结束后 `getHandleStats()` 的 `activeBrepCount === 0`、`activeCurveCount === 0`、`activeSurfaceCount === 0`。
  2. 对比第 50 轮（预热后）与第 200 轮的进程 RSS 和 V8 `arrayBuffers`，若净增长超过阈值（默认 25MB），以非零退出码报错并打印逐阶段增长曲线。
- **耗时**：通常 3–6 秒完成。

### 6.3 `yarn check:local`（`tools/check-local.cjs`）

- **作用**：本地提交前的一键快速体检，依次执行：
  1. `yarn typecheck`（`tsc --noEmit`）
  2. `yarn ensure:smlib`（源码有变动自动增量重编）
  3. `yarn check:leaks`（原生句柄与内存泄漏压测）
  4. `yarn check:asan`（C++ ASan 内存安全测试）
  5. 核心快速 Jest 测试集（`UiComponents`、`NewDocument`、`KernelErrorResilience`、`tessellation-strategy`、`NativeSmlibOps`）
- 整体控制在约 30–45 秒内完成，并输出汇总红绿表。

### 6.4 `yarn diag:collect`（`tools/collect-diagnostics.cjs`）

- **作用**：在命令行一键收集最近一次会话（或通过 `--crash` 指定最近一次崩溃会话）的数据，在项目根目录或系统临时目录生成 `crane3d-diagnostic-<sessionId>.txt` 并打印路径，方便直接发送排错。

---

## 7. 一键诊断报告格式与协作排错闭环

### 7.1 `diagnostic-report.txt` 标准模板

```text
================ CRANE3D DIAGNOSTIC REPORT ================
Session ID     : 2026-12-16_00-05-12_pid12345
App Version    : 0.7.2 (Electron 45.7.0 / Node 26.15.0)
OS / Arch      : win32 x64 (10.0.22631)
Status         : crashed (exitCode=-1073741819 / 0xC0000005)
Last Stage     : backup-load-loaded

--- [1] NATIVE CRASH LOG (SYMBOLIZED) ---
<native-crash.log 完整内容：异常码、精确 C++ 文件:行号调用栈、64 步黑匣子轨迹>

--- [2] MEMORY & HANDLE SNAPSHOTS (LAST 10) ---
<memory.jsonl 末尾 10 条摘要>

--- [3] RECENT APPLICATION LOGS (LAST 200 LINES) ---
<app.log 末尾 200 行，含启动阶段、命令执行记录与 JS 堆栈>
===========================================================
```

### 7.2 界面入口与自动化体验

- **菜单栏**：在 `Help` 菜单新增两项：
  - `Export Diagnostic Report...`：弹出保存对话框，导出当前会话的 `diagnostic-report.txt`。
  - `Open Logs Folder`：直接在系统文件管理器中打开 `<logs>/sessions/` 目录。
- **崩溃自动生成**：一旦主进程捕获到 `render-process-gone` 崩溃，自动在当前会话目录生成 `diagnostic-report.txt`，并在终端输出一行醒目提示：
  `[App] Diagnostic report written to: <path/to/diagnostic-report.txt>`。
- **排错协作流**：今后遇到任何崩溃、卡死或内存异常，只需将 `diagnostic-report.txt`（或本地 `yarn check:asan` / `yarn check:leaks` 的终端输出）直接贴出，即可一步定位到精确源码行号与调用序列。

---

## 8. 分阶段实施计划与文件清单

### Phase 1：按会话日志与诊断基础架构（Main + Renderer）

- **新增文件**：
  - `src/diagnostics/SessionManager.ts`（会话目录、生命周期、`session.json`、日志写入、滚动清理、报告生成）
  - `src/diagnostics/Logger.ts`（Main/Renderer 统一分级 Logger）
  - `src/diagnostics/DiagnosticsMonitor.ts`（内存、句柄、GPU 巡检与泄漏告警）
- **修改文件**：
  - `src/index.ts`（接入 `SessionManager`、`diag:log` / `diag:log-sync` / `diag:memory` / `diag:export-report` IPC、崩溃自动生成报告）
  - `src/renderer.ts`（接入统一 Logger、全局错误与 `webglcontextlost` 监听、`DiagnosticsMonitor` 启动）
  - `src/Menu.ts`（在 `Help` 菜单增加 `Export Diagnostic Report...` 与 `Open Logs Folder`）

### Phase 2：跨平台原生崩溃捕获、黑匣子与内存查询（C++ / N-API）

- **新增文件**：
  - `backends/smlib/src/crash_diagnostics.h`
  - `backends/smlib/src/crash_diagnostics.cc`（Windows `DbgHelp` + POSIX `sigaltstack/backtrace` + 64 槽黑匣子 + 跨平台进程内存查询）
- **修改文件**：
  - `backends/smlib/CMakeLists.txt`（MSVC 开启 `/Zi` `/DEBUG` + 链接 `DbgHelp` + 复制 `.pdb`；GCC/Clang 开启 `-g1 -fno-omit-frame-pointer`；加入 `crash_diagnostics.cc`）
  - `backends/smlib/src/addon.cc`（在 `InitContext` 初始化崩溃处理器；关键 N-API 入口挂载 `NativeCallScope`；导出 `getProcessMemoryStats` 与 `getRecentNativeCalls`）
  - `src/kernel/interfaces.ts`、`src/kernel/smlib/binding.ts`、`src/kernel/smlib/index.ts`、`src/kernel/mock/index.ts`（补充 TypeScript 类型与绑定）

### Phase 3：本地手工触发检查脚本（跨平台）

- **新增文件**：
  - `tools/check-asan.cjs`
  - `tools/check-leaks.cjs`
  - `tools/check-local.cjs`
  - `tools/collect-diagnostics.cjs`
  - `tools/symbolize-crash.cjs`（macOS `atos` / Linux `addr2line` 符号还原辅助）
- **修改文件**：
  - `package.json`（新增 `check:asan`、`check:leaks`、`check:local`、`diag:collect` 脚本）
  - `webpack.renderer.config.js`（Windows 下同步拷贝 `build/Release/smlib.pdb` 供开发环境符号化）

### Phase 4：单元测试与文档收尾

- **新增/更新测试**：
  - `__tests__/diagnostics/SessionDiagnostics.test.ts`（覆盖会话目录创建与清理、`session.json` 状态流转、日志分级与同步写入、崩溃报告汇总、句柄泄漏检测告警）
  - `__tests__/kernel/NativeSmlibOps.test.ts`（覆盖 `getProcessMemoryStats()` 与 `getRecentNativeCalls()` 黑匣子记录验证）
  - `backends/smlib/tests/unit_tests.cpp`（覆盖黑匣子环形缓冲回绕与进程内存查询基础断言）
  - `jest.ci.config.ts`（将新增诊断测试加入 CI 列表）

---

## 9. 验收标准与风险控制

### 验收标准

1. 每次 `yarn start` 均生成独立会话目录，包含 `session.json`、`app.log`、`memory.jsonl`，正常退出后 `session.json` 状态变为 `exited`，超过保留上限的旧会话被自动清理。
2. 触发一次模拟原生崩溃（或空指针测试桩）时，Windows 与 macOS/Linux 均能在当前会话目录下生成非空 `native-crash.log`，包含**精确 C++ 函数/行号**（或可还原帧）以及**黑匣子最近调用轨迹**，主进程自动生成 `diagnostic-report.txt`。
3. `yarn check:asan`、`yarn check:leaks`、`yarn check:local` 在本地可独立运行且全部通过，退出码准确反映检查结果。
4. 新增的 TypeScript 与 C++ 单元测试 100% 通过，`npx tsc --noEmit` 零报错。

### 风险与注意事项

- **信号处理器安全性**：Linux/macOS 信号处理器内部严禁调用 `malloc`、`std::string`、`std::ofstream` 等非 async-signal-safe 操作，全部使用栈缓冲与 POSIX `open/write/close`。
- **Windows PDB 体积**：`smlib.pdb` 仅用于本地开发与按需排错，不强行打入对外发布的精简安装包（或在需要符号化时作为独立构建产物保留）。
- **性能开销控制**：`NativeCallScope` 仅操作固定大小静态结构体数组（纯指针与整数写入），单次 N-API 调用额外耗时 < 100 纳秒，不影响交互拖拽帧率。

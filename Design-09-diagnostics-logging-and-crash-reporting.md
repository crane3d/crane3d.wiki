# 09. 跨平台诊断、统一日志、原生崩溃捕获与本地检查工具

本文档说明 Crane3D 诊断与可观测性子系统的架构原理、底层存储模型、跨平台实现细节及日常使用方式，对应源码位于 `src/diagnostics/`、`backends/smlib/src/crash_diagnostics.*` 与 `tools/`。

## 1. 架构总览与按会话（Per-Session）存储模型

Crane3D 运行在 **Electron 主进程 + 渲染进程 + `smlib.node` 原生 C++ 内核** 三层结构之上。为避免不同运行周期的日志混杂、同时保证原生崩溃瞬间现场不丢失，诊断系统采用 **按会话隔离（Per-Session Isolation）** 架构：

```text
+-----------------------------------------------------------------------+
|  Electron Main Process (src/index.ts + src/diagnostics/SessionManager)|
|  - 启动时创建独立会话目录并维护 session.json                            |
|  - 统一写入 app.log（10MB 轮转）与 memory.jsonl                        |
|  - 监听 uncaughtException / unhandledRejection / render-process-gone  |
|  - 崩溃后自动汇总或由菜单手动导出 diagnostic-report.txt                 |
+---------------------------^---------------------------^---------------+
                            | IPC (diag:log / sync /    | 环境变量
                            |      diag:memory)         | CRANE3D_SESSION_DIR
+---------------------------+---------------+   +-------+---------------------------+
| Electron Renderer Process                 |   | Native Addon (smlib.node)         |
| - 统一 Logger (DEBUG/INFO/WARN/ERROR/FATAL)|   | - crash_diagnostics.h/.cc         |
| - 全局 error / unhandledrejection /       |   |   * 跨平台崩溃信号/异常处理器      |
|   webglcontextlost 捕获                    |   |   * 64 槽零分配 N-API 黑匣子缓冲   |
| - DiagnosticsMonitor (句柄/内存/GPU 巡检)  |   | - getProcessMemoryStats()         |
+-------------------------------------------+   | - getRecentNativeCalls()          |
                                                +-----------------------------------+
```

### 1.1 日志目录与会话结构

日志根目录优先读取环境变量 `CRANE3D_LOG_DIR`，未配置时使用 Electron 标准日志目录 `app.getPath('logs')`：

- **Windows**：`%APPDATA%\Crane3D\logs\sessions\`
- **macOS**：`~/Library/Logs/Crane3D/sessions/`
- **Linux**：`~/.config/Crane3D/logs/sessions/`

每次启动创建独立子目录 `YYYY-MM-DD_HH-mm-ss_pid<PID>`，包含本次运行的全部诊断数据：

| 文件名 | 写入方 | 说明 |
| :--- | :--- | :--- |
| `session.json` | 主进程 `SessionManager` | 会话元数据（版本、OS/CPU、启动与结束时间、最后启动阶段 `lastStartupStage`、退出状态 `running` / `exited` / `crashed` 与崩溃退出码） |
| `app.log` | 主进程（聚合主/渲染进程） | 统一分级日志，单文件超过 10MB 自动轮转为 `app.log.1` |
| `memory.jsonl` | 主进程（接收 `DiagnosticsMonitor`） | JSON Lines 格式的内存、原生句柄与 Three.js GPU 资源时间序列快照 |
| `native-crash.log` | 原生层 `crash_diagnostics.cc` | 仅在发生原生 C++ 崩溃时写入：信号/异常码、原生堆栈帧与 64 步黑匣子轨迹 |
| `diagnostic-report.txt` | 主进程或 `yarn diag:collect` | 聚合 `session.json`、`native-crash.log`（含符号化）、末尾 10 条内存快照与末尾 200 行应用日志的纯文本诊断报告 |

### 1.2 会话生命周期与自动滚动清理

1. **启动**：主进程在 `app.on('ready')` 之前调用 `sessionManager.init()` 创建会话目录，并将 `CRANE3D_SESSION_DIR`、`CRANE3D_SESSION_ID` 注入进程环境，使渲染进程加载的 `smlib.node` 自动向同一会话目录写入崩溃现场。
2. **崩溃检测与恢复**：`render-process-gone` 触发时，`sessionManager.recordCrash()` 立即将 `session.json` 标记为 `crashed`、记录退出码与十六进制码（如 `0xC0000005`），并自动生成 `diagnostic-report.txt` 打印完整路径。
3. **正常退出**：`before-quit` / `will-quit` 钩子调用 `sessionManager.markExited()`，更新 `status: "exited"` 与 `endedAt`。
4. **滚动清理**：每次启动自动扫描历史目录，默认保留 **最近 15 个普通会话** + **最近 5 个包含崩溃记录的会话**，超出部分自动删除。

---

## 2. 跨进程统一日志系统（`src/diagnostics/Logger.ts`）

`Logger` 提供统一的 `debug`、`info`、`warn`、`error`、`fatal` 方法，单行格式为：

```text
[2026-12-16T00:05:12.401Z] [INFO ] [renderer:Startup] kernel-init-done {"version":"10.0.0"}
```

- **日志级别控制**：默认 `INFO`，设置环境变量 `CRANE3D_LOG_LEVEL=debug` 可开启 `DEBUG` 输出。
- **防丢分层传输**：
  - 渲染进程的 `DEBUG` / `INFO` / `WARN` 走异步 `ipcRenderer.send('diag:log')`，不阻塞 3D 渲染线程。
  - `ERROR` / `FATAL` 以及 `Startup` 关键阶段走同步 `ipcRenderer.sendSync('diag:log-sync')`，确保即使下一毫秒发生原生段错误，关键日志已安全落盘。
- **全局异常拦截**：主进程监听 `uncaughtException`、`unhandledRejection`、`child-process-gone`；渲染进程监听 `window.error`、`unhandledrejection` 及画布 `webglcontextlost` / `webglcontextrestored`。

---

## 3. 跨平台原生崩溃捕获与 64 槽黑匣子（`backends/smlib/src/crash_diagnostics.*`）

### 3.1 64 槽零分配黑匣子环形缓冲（Flight Recorder）

`crash_diagnostics.cc` 维护容量为 64 的静态结构体数组 `NativeCallRecord gRingBuffer[64]`（全程零动态堆分配）。`backends/smlib/src/addon.cc` 在模块注册阶段通过 `ExportTraced<Fn>` 为全部建模、查询、离散与序列化 N-API 入口自动挂载轻量 RAII 守卫 `NativeCallScope`：

- 入口构造时写入递增序号 `seq`、函数名 `opName`、主句柄 `primaryHandleId` 与 `statusCode = 0`（`IN_FLIGHT`）；
- 正常返回或返回错误时回填耗时 `durationUs` 与 `statusCode`（`1 = OK`，`-1 = ERROR`）；
- 一旦在原生调用中途崩溃，崩溃处理器直接把环形缓冲写入 `native-crash.log`，即可一眼看出崩溃瞬间正在执行哪一步原生算子、操作哪个句柄以及前 63 步调用历史。
- 正常运行时也可通过 `kernel.lifecycle.getRecentNativeCalls()` 读取当前轨迹。

### 3.2 分平台堆栈捕获与符号还原

| 平台 | 构建调试符号 | 崩溃捕获机制 | 行号还原方式 |
| :--- | :--- | :--- | :--- |
| **Windows (MSVC)** | `/Zi` + `/DEBUG` 生成 `build/Release/smlib.pdb`（Webpack 开发环境同步拷贝） | `SetUnhandledExceptionFilter` + `DbgHelp.lib`（`StackWalk64`、`SymFromAddr`、`SymGetLineFromAddr64`） | 崩溃时直接输出精确 `函数名 (文件:行号)` |
| **macOS (Clang)** | `-g1 -fno-omit-frame-pointer` | `sigaltstack`（64KB 备用栈）+ `sigaction` 拦截 `SIGSEGV/SIGABRT/SIGBUS/SIGFPE/SIGILL` + `backtrace_symbols_fd` | `tools/symbolize-crash.cjs` 调用 `atos` 自动还原 |
| **Linux (GCC/Clang)** | `-g1 -fno-omit-frame-pointer`（测试目标附加 `-rdynamic`） | 同上，严格仅使用 async-signal-safe 的 `open/write/close` 写盘 | `tools/symbolize-crash.cjs` 调用 `llvm-symbolizer` 或 `addr2line` 自动还原 |

---

## 4. 运行期内存、句柄与 GPU 资源泄漏监控

- **原生进程内存统计**：`kernel.lifecycle.getProcessMemoryStats()` 分别使用 Windows `GetProcessMemoryInfo`、macOS `task_info(MACH_TASK_BASIC_INFO)` 与 Linux `/proc/self/statm` 返回 `rssBytes`、`privateBytes`、`virtualBytes`。
- **`DiagnosticsMonitor`（`src/diagnostics/DiagnosticsMonitor.ts`）**：
  - 在启动完成、`commandFinishedSuccessfully`、`backupLoaded`（含 `New Document`）以及每 60 秒周期采集 `HandleStats`、场景实体/撤销栈计数、V8 与原生内存、Three.js `renderer.info.memory`（`geometries` / `textures`），通过 `diag:memory` 写入 `memory.jsonl`。
  - **自动告警规则**：
    1. 执行 `New Document` 清空场景与撤销栈后，若仍有活跃原生句柄（`activeBrepCount + activeCurveCount + activeSurfaceCount > 0`），立即写入 `[WARN]` 句柄泄漏日志。
    2. 若连续 5 次命令后超额活跃句柄持续单调递增，写入 `[WARN]` 日志并附带最近 5 条命令序列。

---

## 5. 使用方式与本地手工检查工具链

### 5.1 桌面端菜单入口

- **`Help -> Export Diagnostic Report...`**：弹出保存对话框，将当前会话的完整 `diagnostic-report.txt` 导出到指定路径。
- **`Help -> Open Logs Folder`**：在系统文件管理器中直接打开 `<logs>/sessions/` 目录。

### 5.2 命令行诊断与本地体检脚本

为弥补 GitHub Actions 三端 CI 反馈较慢的问题，项目提供一组跨平台本地手工触发命令：

```bash
# 本地 AddressSanitizer 内存安全检查（运行全部 414 项 C++ 单元测试）
# 默认快速模式仅对 backends/smlib/src/*.cc 与单元测试启用 ASan；加 --full 可全量编译内核
yarn check:asan

# 200 轮原生建模 / 离散 / SMB 序列化压测，断言零句柄泄漏且 RSS / ArrayBuffers 增长 < 25MB
yarn check:leaks

# 本地提交前一键体检（依次执行 typecheck -> ensure:smlib -> check:leaks -> check:asan -> 核心 Jest 测试）
yarn check:local

# 命令行一键收集最近一次会话（或加 --crash 收集最近一次崩溃会话）的诊断报告并自动符号化
yarn diag:collect
yarn diag:collect --crash
```

# 02. SMLib 几何内核与 N-API 绑定架构

> 核心源码：`external/usd-brep/`, `backends/smlib/`, `src/kernel/`, `tools/cad-converter/`

## 1. 架构定位

Crane3D 的全部精确 NURBS 曲线、曲面与 B-Rep 实体运算均由开源 C++ 几何内核 **SMLib (`external/usd-brep`)** 完成，并通过 CMake + Node-API（N-API）编译为原生模块 `build/Release/smlib.node`，由渲染进程通过 `IKernel` 抽象层统一调用。

* **零闭源依赖**：所有旧版闭源内核资产与运行时兼容代理（Compat Proxy）已彻底移除；业务代码禁止在 `src/kernel/smlib/binding.ts` 之外直接加载 `.node` 模块。
* **1:1 世界单位**：SMLib 全链路运行在 **1:1 世界坐标系单位**下，无历史缩放系数换算。
* **纯 N-API ABI 隔离**：`backends/smlib` 仅依赖稳定 N-API C 接口（`node-addon-api`），与 Electron 35 LTS 的 V8 运行时完全解耦。

## 2. TypeScript 内核抽象层 (`src/kernel/`)

```text
src/kernel/
├── index.ts                     # getKernel() 单例与共享 KernelExecutionQueue (getKernelQueue)
├── interfaces.ts                # 平台无关 IKernel 契约（lifecycle / primitives / curves / solids / queries / tessellation / io）
├── types.ts                     # HandleRef、TopologyId、KernelError 错误码与网格数据结构
├── queue.ts                     # 串行执行队列与预览通道抢占（channelId 覆盖旧预览帧）
├── compat-enums.ts              # 独立几何/布尔枚举定义
├── smlib/
│   ├── binding.ts               # 原生 smlib.node 安全加载封装（__non_webpack_require__）
│   ├── handle-ref.ts            # 引用计数 HandleRef + FinalizationRegistry 兜底释放
│   ├── primitives.ts            # Box / Sphere / Cylinder / Cone / Torus
│   ├── curves.ts                # 13+ 原生曲线算子与采样/求值
│   ├── solids.ts                # 拉伸、旋转、布尔、圆角、倒角、放样、扫掠、抽壳、偏移、印刻与直接建模
│   ├── queries.ts               # 质量属性、包围盒、面/边信息、最近点、求交与点包容测试
│   ├── tessellation.ts          # 面片网格与边折线离散化
│   └── io.ts                    # .smb 二进制序列化与反序列化
├── geometry2d/
│   └── PlanarRegionExtractor.ts # 6 阶段 2D DCEL 平面草图闭合区域提取引擎
└── mock/
    └── index.ts                 # 轻量化 MockKernel（用于无原生模块场景测试）
```

## 3. C++ 原生模块结构 (`backends/smlib/`)

```text
backends/smlib/
├── CMakeLists.txt               # 编译 build/Release/smlib.node 及 smlib_smoke / smlib_unit_tests
├── tests/
│   └── unit_tests.cpp           # 4 大领域套件（348 项断言，含零泄漏 HandleTable 校验）
└── src/
    ├── addon.cc                 # N-API 导出入口（56+ 原生算子）
    ├── handle_table.h/.cc       # 世代句柄表（Generational HandleTable），防 UAF 与悬垂句柄
    ├── topology_id.h/.cc        # 3 层稳定拓扑 ID 追踪（CraneTopologyIdAttr + SmCopyBrepMap + 几何指纹兜底）
    ├── error_mapper.h           # SMLib 状态码 -> 结构化 KernelError（含 failingTopologyIds）
    ├── ops_primitives.h/.cc     # 基本体生成
    ├── ops_curves.h/.cc         # 直线、圆、圆弧、椭圆、多边形、样条、螺旋线、偏移、投影、连接、镜像、变换
    ├── ops_solids.h/.cc         # 拉伸、旋转、布尔、切割、印刻(Imprint)、圆角、倒角、放样、扫掠、抽壳、偏移、删圆角、拔模、推拉面
    ├── ops_queries.h/.cc        # 质量属性、包围盒、面/边查询、最近点、曲线/实体求交、点包容测试
    ├── ops_tessellation.h/.cc   # 面片网格细分与边离散折线提取
    └── ops_io.h/.cc             # .smb 读写与 CSMB v1 拓扑 ID 封装信封
```

## 4. 关键工程约束与安全机制

### 4.1 V8 Memory Cage 托管内存安全
Electron 21+ 启用 V8 Memory Cage 后禁止使用指向 C++ 裸堆内存的 `napi_create_external_arraybuffer`。`backends/smlib` 中所有跨边界返回的顶点、法线、索引与 `.smb` 二进制数据均分配 V8 托管的 `Napi::Float32Array` / `Napi::Uint32Array` / `Napi::Uint8Array` 并执行 `memcpy` 填充，确保在 Electron 35 LTS 下零崩溃。

### 4.2 Copy-on-Write (CoW) 不可变语义
所有修改型实体算子（布尔、圆角、倒角、抽壳、推拉面、印刻等）在进入 SMLib API 前均先克隆源 B-Rep 并继承 `CraneTopologyIdAttr` 拓扑 ID，保证 Undo/Redo 历史快照中持有的 `HandleRef` 内容绝对不可变。

### 4.3 3 层稳定拓扑 ID 追踪 (`topology_id.h/.cc`)
1. **属性附着**：通过自定义 `CraneTopologyIdAttr` 为每个 `SmFace` / `SmEdge` 分配持久化整数 ID。
2. **变更映射**：通过 `SmCopyBrepMap` 与 `SmTrackTopologyChanges` 在克隆、变换与布尔操作间延续未破坏面/边的 ID，并在缺失映射时回退至几何质心/面积指纹匹配。
3. **跨文件持久化**：`ops_io.cc` 通过自描述 `CSMB` v1 信封随 `.smb` 几何流同步导出与恢复拓扑 ID 表。

### 4.4 2D DCEL 平面区域提取引擎 (`PlanarRegionExtractor.ts`)
将任意共面 3D 草图曲线经 **6 阶段流水线**（共面分桶 -> 求交分割 -> 顶点焊接与悬垂边裁剪 -> 极角排序与最小环追踪 -> 有向面积与孔洞嵌套 -> `createPlanarRegion` 精确 Sheet B-Rep 生成）自动提取为可直接拉伸的闭合面域。

### 4.5 进程外 STEP / IGES 转换器 (`tools/cad-converter/`)
外部工业格式 `.step` / `.stp` / `.iges` / `.igs` 通过独立子进程 CLI（`crane-cad-converter`）完成与 `.smb` 的双向转换，输出结构化 JSON（`{ "ok": true/false, ... }`），将外部格式解析风险与主渲染进程完全隔离。

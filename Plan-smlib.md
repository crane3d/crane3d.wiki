# C3D 替换为 SMLib（usd-brep）可执行工程规格与开发计划

> **文档定位**：本文件为 **AI 编程代理（Codex / Claude Code / OpenCode / Antigravity 等）与工程师可直接按卡执行的详细实现规格书**。
> **核心目标**：将 Crane3D 当前因缺少授权码（`license-key.json`）而无法运行的闭源 C3D 内核（`c3d.node`），彻底替换为 `external/usd-brep` 中的开源几何内核 **SMLib**（Apache-2.0），并在 Phase 1 提前解除 `electron@^19.1.9` 锁定、升级至 `electron@^35.x` LTS。

---

## 0. 执行模型强制操作协议（Agent Execution Protocol）

任何模型在执行本计划中的任意任务卡（`T0.1` ～ `T4.2`）时，**必须严格遵守以下 8 条铁律**：

1. **目录与语言物理边界（不可违反）**：
   - `external/`：**仅存放第三方外部库源码**（如 `external/usd-brep/`），禁止将自研业务或绑定代码写入此目录；尽量零修改上游源码（确需修复编译兼容时必须以最小补丁记录原因）。
   - `backends/`（与 `src/` 平级）：**仅存放纯 C++ 代码、CMake 脚本与纯 C++ 单元测试**（`backends/smlib/`），禁止在 `backends/` 下创建任何 `.ts`/`.tsx`/`.js` 文件；编译产物统一输出至 `build/Release/smlib.node`。
   - `src/kernel/`：**承载全部内核相关 TypeScript 代码**（引擎无关契约、队列调度、2D 区域算法、`src/kernel/smlib/` TS 适配层、`src/kernel/mock/` 测试桩、`src/kernel/legacy-c3d-stub.ts` 过渡桩）。`src/kernel/smlib/` **严禁反向 `import`** `src/editor/`、`src/commands/`、`src/components/`、`src/selection/`、`src/visual_model/`。
2. **禁止臆造 `SM_API` C++ 函数签名**：
   - 编写每个 C++ 算子文件前，**必须先读取本地 `external/usd-brep/source/SM_API/inc/*.h` 与 `external/usd-brep/source/SMLib/inc/*.h` 的真实函数声明与参数注释**，严格以头文件中的 `Pure / Consumes / Mutates` 标注为准。
3. **V8 托管内存红线（Electron 35+ V8 Memory Cage 硬约束）**：
   - **绝对禁止**调用 `napi_create_external_arraybuffer` 或 `Napi::ArrayBuffer::New(env, ptr, len, finalizer)` 包装 C++ 裸指针。
   - 所有返回给 JS 的二进制数据（顶点、法线、索引、边折线、`.smb` 字节流）**必须**走 `Napi::ArrayBuffer::New(env, byteLength)` + `std::memcpy`。
4. **不可变与写时拷贝红线（Undo/Redo 安全）**：
   - 所有暴露给 JS 的建模 N-API 函数对外语义均为**不可变（Immutable）**：不得原地修改或销毁调用方传入的句柄。
   - 凡调用 `SM_API` 的 `Consumes` 或 `Mutates` 接口（布尔、切割、圆角、倒角、修复、变换等），C++ 内部**必须先调用 `SmApiBrepCopy` 克隆工作副本**，操作失败时用 RAII 守卫释放副本，原句柄零副作用。
5. **单线程并发红线（`SmContext` 非线程安全）**：
   - `SmApiGetOrCreateContext()` 内部遍历标记无锁，**严禁**使用 `Napi::AsyncWorker` 多线程并发调用 `SmApi*` 或使用 Node `worker_threads` 共享进程执行 SMLib。
   - 所有调用必须通过 `src/kernel/queue.ts` 的 `KernelExecutionQueue` 串行化；若后续需并行，仅允许使用独立 OS 进程（Electron `utilityProcess`）。
6. **无 C3D 授权前提下的开发原则**：
   - **不实现 `C3dKernelAdapter`**，不要尝试加载或运行 `build/Release/c3d.node`；原代码与原 `__tests__/` 仅作静态规格参考。
   - 所有正确性验证必须基于**解析几何真值 + 拓扑/网格不变量 + 内存零泄漏压测 + 迁移后的命令单测**。
7. **异常安全红线**：
   - C++ N-API 边界函数全部包裹 `try { ... } catch (...)`，将 `SmApiStatus` 与 C++ 异常转换为统一 JS 对象 `{ ok: false, error: KernelError }`（或标准 N-API Error），严禁未捕获异常穿透导致 Electron 渲染进程闪退。
8. **单卡原子提交与门禁验证**：
   - 严格按任务卡编号顺序执行；每完成一张任务卡，必须执行该卡列出的全部 **验证命令** 并全部通过后，才能进入下一张任务卡。

---

## 一、总体架构与目录树

```text
crane3d/
├── external/                           # [外部库] 第三方 C++ 源码（M0.1 从 vendor/ 迁移）
│   └── usd-brep/                       #   NVIDIA usd-brep (SMLib + SM_API)
├── backends/                           # [纯 C++] 与 src/ 平级，仅含 C++/CMake，产出 build/Release/smlib.node
│   └── smlib/
│       ├── CMakeLists.txt              #   独立纯 C++ 构建（零 Packman/OpenUSD/Python）
│       ├── src/
│       │   ├── common.h                #   公共类型、V8 托管 Buffer 工具、宏与异常宏
│       │   ├── handle_table.h/.cc      #   Generational HandleTable（SmBrep/SmCurve/SmSurface 生命周期管理）
│       │   ├── ownership_guard.h       #   RAII 临时对象守卫与 Copy-on-Write 辅助
│       │   ├── error_mapper.h/.cc      #   SmApiStatus -> KernelErrorCode 映射
│       │   ├── topology_id.h/.cc       #   SmAttribute + SmCopyBrepMap + SmTrackTopologyChanges + 指纹兜底
│       │   ├── tessellator.h/.cc       #   SmApiTessellate -> SmPolyBrep -> FaceMeshChunk/EdgePolylineChunk
│       │   ├── ops_primitives.h/.cc    #   Box / Sphere / Cylinder / Cone / Torus / Plane
│       │   ├── ops_curves.h/.cc        #   Line / Arc / Circle / Ellipse / Rect / Polygon / Spline / Offset / Project
│       │   ├── ops_solids.h/.cc        #   Extrude / Revolve / Sweep / Loft / Boolean / Cut / Fillet / Chamfer / Shell / Mirror / Transform
│       │   ├── ops_queries.h/.cc       #   FaceInfo / EdgeInfo / ClosestPoint / Intersect / MassProps / BBox / Validate
│       │   ├── ops_io.h/.cc            #   .smb 读写（Uint8Array <-> SmBrep）
│       │   └── addon.cc                #   N-API 模块注册与 SmContext 单次初始化
│       └── tests/
│           ├── CMakeLists.txt
│           ├── smoke_main.cpp          #   M0.1 独立纯 C++ 冒烟程序（脱离 Node/Electron 验证编译与基本几何）
│           └── unit_tests.cpp          #   M0.2 C++ 层句柄表、CoW、法向校正、内存泄漏测试
├── build/
│   └── Release/
│       └── smlib.node                  # [构建产物] 单一静态链接 N-API 原生插件
├── src/
│   └── kernel/                         # [全部内核 TS 代码]
│       ├── types.ts                    #   引擎无关数据类型、枚举、网格契约、结构化错误
│       ├── interfaces.ts               #   IKernel 及 7 个正交子接口定义
│       ├── queue.ts                    #   单线程串行执行队列 + Latest-Wins 预览防抖
│       ├── index.ts                    #   内核单例工厂（getKernel / setKernelForTesting）
│       ├── legacy-c3d-stub.ts          #   Phase 1~3 过渡期编译隔离桩（Phase 4 删除）
│       ├── geometry2d/
│       │   └── PlanarRegionExtractor.ts#   Phase 3: 共面曲线求交打断 + DCEL 最小环与内孔提取
│       ├── smlib/                      #   SMLib 的 TS 适配实现
│       │   ├── binding.ts              #     加载 build/Release/smlib.node 与底层 RawBinding 类型声明
│       │   ├── handle-ref.ts           #     HandleRef 引用计数（retain/release）+ FinalizationRegistry
│       │   ├── primitives.ts           #     IKernelPrimitives 实现
│       │   ├── curves.ts               #     IKernelCurves 实现
│       │   ├── solids.ts               #     IKernelSolids 实现
│       │   ├── queries.ts              #     IKernelQueries 实现
│       │   ├── tessellation.ts         #     IKernelTessellation 实现
│       │   ├── io.ts                   #     IKernelIO 实现
│       │   └── index.ts                #     SmlibKernel 组装导出
│       └── mock/
│           └── index.ts                #   纯内存 MockKernel（供无原生依赖的 UI/状态机测试）
├── tools/
│   └── cad-converter/                  # [Phase 3 可选] 独立进程 OCCT CLI（STEP/IGES <-> SMB）
└── __tests__/
    └── kernel/
        ├── analytical/                 #   解析几何公式真值测试
        ├── invariants/                 #   水密、法向、CoW 不可变、Round-Trip、10k 压测
        └── fixtures/                   #   external/usd-brep/TestFilesSmb 回归用例
```

---

## 二、核心契约代码规格（所有任务卡共享的唯一真相源）

> 执行模型在创建以下文件时，**必须严格保持类型名称、字段名与返回结构一致**，确保 C++ N-API 层与 TS 适配层零协议偏差。

### 2.1 统一 TS 数据契约（`src/kernel/types.ts`）

```ts
export type Vec3 = readonly [number, number, number];
export type Vec2 = readonly [number, number];
/** 列主序 4x4 变换矩阵（与 THREE.Matrix4.elements 完全一致，长度 16） */
export type Mat4 = readonly [
  number, number, number, number,
  number, number, number, number,
  number, number, number, number,
  number, number, number, number,
];
/** [minX, minY, minZ, maxX, maxY, maxZ] */
export type BoundingBox3 = readonly [number, number, number, number, number, number];

export type KernelEntityKind = 'solid' | 'sheet' | 'curve' | 'region';
export type TessellationQuality = 'preview' | 'standard' | 'fine';

export interface RawHandle {
  readonly id: number;          // uint32 HandleTable slot index
  readonly generation: number;  // uint32 generation counter
  readonly kind: KernelEntityKind;
}

export type KernelErrorCode =
  | 'INVALID_INPUT'
  | 'INVALID_HANDLE'
  | 'NON_MANIFOLD_TOPOLOGY'
  | 'BOOLEAN_FAILED'
  | 'FILLET_FAILED'
  | 'SHELL_FAILED'
  | 'TESSELLATION_FAILED'
  | 'IO_ERROR'
  | 'NOT_YET_MIGRATED'
  | 'CANCELLED'
  | 'INTERNAL_ERROR';

export interface KernelError {
  readonly code: KernelErrorCode;
  readonly smStatus?: number;
  readonly operation: string;
  readonly message: string;
  readonly failingTopologyIds?: number[];
}

export type KernelResult<T> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: KernelError };

export interface FaceMeshChunk {
  readonly faceId: number;            // 稳定拓扑 ID（对应原 C3D SimpleName）
  readonly positions: Float32Array;   // xyz * vertexCount（V8 托管）
  readonly normals: Float32Array;     // nxnynz * vertexCount（V8 托管）
  readonly indices: Uint32Array;      // 3 * triangleCount（V8 托管）
  readonly boundingBox: BoundingBox3;
}

export interface EdgePolylineChunk {
  readonly edgeId: number;
  readonly positions: Float32Array;   // xyz * pointCount（V8 托管）
  readonly startVertexId: number;
  readonly endVertexId: number;
}

export interface VertexPoint {
  readonly vertexId: number;
  readonly position: Vec3;
}

export interface KernelMeshData {
  readonly faces: FaceMeshChunk[];
  readonly edges: EdgePolylineChunk[];
  readonly vertices: VertexPoint[];
}

export interface KernelMassProperties {
  readonly volume: number;
  readonly surfaceArea: number;
  readonly centroid: Vec3;
  readonly boundingBox: BoundingBox3;
  readonly faceCount: number;
  readonly edgeCount: number;
  readonly vertexCount: number;
  readonly shellCount: number;
  readonly isClosed: boolean;
  readonly isManifold: boolean;
}

export interface KernelFaceInfo {
  readonly faceId: number;
  readonly surfaceType: 'plane' | 'cylinder' | 'cone' | 'sphere' | 'torus' | 'nurbs' | 'other';
  readonly area: number;
  readonly centroid: Vec3;
  readonly normalAtCentroid: Vec3;
  readonly isPlanar: boolean;
  readonly planeOrigin?: Vec3;
  readonly planeNormal?: Vec3;
  readonly adjacentEdgeIds: number[];
}

export interface KernelEdgeInfo {
  readonly edgeId: number;
  readonly curveType: 'line' | 'circle' | 'arc' | 'ellipse' | 'nurbs' | 'other';
  readonly length: number;
  readonly isClosed: boolean;
  readonly startPoint: Vec3;
  readonly endPoint: Vec3;
  readonly midpoint: Vec3;
  readonly adjacentFaceIds: number[];
}

export interface TopologyChangeRecord {
  /** 被分裂的旧拓扑 ID -> 对应的新子拓扑 ID 列表 */
  readonly splitFaces: Record<number, number[]>;
  readonly splitEdges: Record<number, number[]>;
  /** 本次操作新生成的拓扑 ID（如圆角面、拉伸侧面） */
  readonly createdFaceIds: number[];
  readonly createdEdgeIds: number[];
  /** 本次操作被删除的拓扑 ID */
  readonly deletedFaceIds: number[];
  readonly deletedEdgeIds: number[];
}

export interface SolidOperationOutput {
  readonly handle: RawHandle;
  readonly changes?: TopologyChangeRecord;
}

export interface ClosestPointResult {
  readonly point: Vec3;
  readonly distance: number;
  readonly parameterU: number;
  readonly parameterV?: number;
  readonly normal?: Vec3;
  readonly tangent?: Vec3;
}

export interface CurveIntersectionPoint {
  readonly point: Vec3;
  readonly paramA: number;
  readonly paramB: number;
}

export interface TessellationOptions {
  readonly quality: TessellationQuality;
  /** 可选覆盖参数：弦高容差（世界单位） */
  readonly chordHeightTolerance?: number;
  /** 可选覆盖参数：法向夹角容差（度） */
  readonly normalAngleDegrees?: number;
}

export interface HandleStats {
  readonly activeBrepCount: number;
  readonly activeCurveCount: number;
  readonly activeSurfaceCount: number;
  readonly totalAllocated: number;
  readonly totalDisposed: number;
}
```

### 2.2 串行调度队列与预览合并（`src/kernel/queue.ts`）

```ts
export interface EnqueueOptions {
  /** 同一 channelId（如 'preview:extrude'）的新任务到来时，自动取消队列中尚未开始执行的旧任务 */
  readonly channelId?: string;
}

export class KernelExecutionQueue {
  private tail: Promise<void> = Promise.resolve();
  private pendingByChannel = new Map<string, { cancelled: boolean; reject: (err: unknown) => void }>();

  enqueue<T>(task: () => T, options: EnqueueOptions = {}): Promise<T> {
    const channel = options.channelId;
    if (channel !== undefined) {
      const prev = this.pendingByChannel.get(channel);
      if (prev) {
        prev.cancelled = true;
        prev.reject({ code: 'CANCELLED', operation: channel, message: 'Superseded by newer preview update' });
        this.pendingByChannel.delete(channel);
      }
    }

    return new Promise<T>((resolve, reject) => {
      const token = { cancelled: false, reject };
      if (channel !== undefined) {
        this.pendingByChannel.set(channel, token);
      }

      this.tail = this.tail.then(() => {
        if (channel !== undefined && this.pendingByChannel.get(channel) === token) {
          this.pendingByChannel.delete(channel);
        }
        if (token.cancelled) return;
        try {
          resolve(task());
        } catch (err) {
          reject(err);
        }
      });
    });
  }
}
```

### 2.3 C++ 句柄表与托管内存骨架（`backends/smlib/src/`）

```cpp
// backends/smlib/src/common.h
#pragma once
#include <napi.h>
#include <cstdint>
#include <cstring>
#include <string>
#include <vector>

namespace crane::smlib {

enum class HandleKind : uint8_t { Brep = 1, Curve = 2, Surface = 3 };

struct KernelHandle {
    uint32_t index = 0;
    uint32_t generation = 0;
    HandleKind kind = HandleKind::Brep;
};

// 唯一允许的 ArrayBuffer 构造工具（V8 托管内存，严禁 External ArrayBuffer）
inline Napi::ArrayBuffer CreateManagedBuffer(Napi::Env env, const void* src, size_t byteLength) {
    auto buf = Napi::ArrayBuffer::New(env, byteLength);
    if (byteLength > 0 && src != nullptr) {
        std::memcpy(buf.Data(), src, byteLength);
    }
    return buf;
}

inline Napi::Object MakeErrorResult(
    Napi::Env env,
    const std::string& code,
    const std::string& operation,
    const std::string& message,
    int smStatus = 0,
    const std::vector<uint32_t>& failingTopoIds = {}
) {
    Napi::Object err = Napi::Object::New(env);
    err.Set("code", code);
    err.Set("operation", operation);
    err.Set("message", message);
    if (smStatus != 0) err.Set("smStatus", Napi::Number::New(env, smStatus));
    if (!failingTopoIds.empty()) {
        Napi::Array arr = Napi::Array::New(env, failingTopoIds.size());
        for (size_t i = 0; i < failingTopoIds.size(); ++i) {
            arr.Set(i, Napi::Number::New(env, failingTopoIds[i]));
        }
        err.Set("failingTopologyIds", arr);
    }
    Napi::Object res = Napi::Object::New(env);
    res.Set("ok", Napi::Boolean::New(env, false));
    res.Set("error", err);
    return res;
}

inline Napi::Object MakeOkResult(Napi::Env env, Napi::Value value) {
    Napi::Object res = Napi::Object::New(env);
    res.Set("ok", Napi::Boolean::New(env, true));
    res.Set("value", value);
    return res;
}

} // namespace crane::smlib
```

```cpp
// backends/smlib/src/handle_table.h
#pragma once
#include "common.h"
#include <vector>

class SmBrep;
class SmCurve;
class SmSurface;

namespace crane::smlib {

struct HandleStats {
    size_t activeBrepCount = 0;
    size_t activeCurveCount = 0;
    size_t activeSurfaceCount = 0;
    uint64_t totalAllocated = 0;
    uint64_t totalDisposed = 0;
};

class HandleTable {
public:
    static HandleTable& Instance();

    KernelHandle InsertBrep(SmBrep* brep);
    KernelHandle InsertCurve(SmCurve* curve);
    KernelHandle InsertSurface(SmSurface* surface);

    SmBrep* GetBrep(const KernelHandle& h) const;
    SmCurve* GetCurve(const KernelHandle& h) const;
    SmSurface* GetSurface(const KernelHandle& h) const;

    bool Dispose(const KernelHandle& h);
    void DisposeAll();
    HandleStats GetStats() const;

private:
    struct Slot {
        uint32_t generation = 1;
        HandleKind kind = HandleKind::Brep;
        void* ptr = nullptr;
        bool occupied = false;
    };
    std::vector<Slot> slots_;
    std::vector<uint32_t> freeList_;
    HandleStats stats_;
};

} // namespace crane::smlib
```

---

## 三、分阶段可执行任务卡（Task Cards: T0.1 ～ T4.2）

> 每张任务卡均为独立可执行单元，可直接作为 Prompt 上下文派发给编码模型执行。

---

### Phase 0：外部库归口、纯 C++ 构建与 `smlib.node` 原型（第 1～2 周）

#### Task `T0.1`：迁移外部库子模块至 `external/usd-brep` 并验证源码就绪
- **前置条件**：本地仓库已初始化 git 子模块。
- **必读文件**：
  - `.gitmodules`
  - `.gitignore`
- **执行步骤**：
  1. 执行 `git mv vendor/usd-brep external/usd-brep`（若子模块未拉取，确保 `.gitmodules` 中路径同步更新为 `external/usd-brep`，并将本机 SSH 别名按需改为标准 HTTPS URL `https://github.com/NVIDIA-Omniverse/usd-brep.git` 以支持 CI 拉取）。
  2. 执行 `git submodule sync --recursive && git submodule update --init --recursive`。
  3. 检查 `.gitignore`，确认不会忽略 `backends/`，并忽略 `backends/smlib/build/`（CMake 临时构建目录）。
  4. 核对目录 `external/usd-brep/source/SMLib/src`、`external/usd-brep/source/SMLib/inc`、`external/usd-brep/source/SM_API/src`、`external/usd-brep/source/SM_API/inc` 存在且非空。
- **验证命令与完成标准**：
  - `git status` 显示子模块路径 cleanly 迁移至 `external/usd-brep`。
  - `ls external/usd-brep/source/SM_API/inc/SmApiBrep.h` 返回存在。

#### Task `T0.2`：编写 `backends/smlib/CMakeLists.txt` 纯 C++ 静态库构建与冒烟测试
- **前置条件**：`T0.1` 完成；本机已安装 CMake 3.22+ 与 VS 2022（Windows）/ GCC or Clang（Linux/macOS）。
- **必读文件**（编写 CMake 前**必须逐行阅读**）：
  - `external/usd-brep/premake5.lua`
  - `external/usd-brep/premake5-public.lua`
  - `external/usd-brep/source/SMLib/premake5.lua`
  - `external/usd-brep/source/SM_API/premake5.lua`
  - `external/usd-brep/source/SM_API/inc/SmApiTypes.h`
  - `external/usd-brep/source/SMLib/inc/SmConfig.h`
- **新建/修改文件**：
  - 新建 `backends/smlib/CMakeLists.txt`
  - 新建 `backends/smlib/tests/smoke_main.cpp`
  - 修改 `package.json`（新增脚本 `"build:smlib"`、`"test:smlib:cpp"`，并按需新增 devDependency `cmake-js` 或在脚本中调用 `cmake`）
- **核心实现规格**：
  1. **静态库 `SMLib`**：
     - 严格对照 `external/usd-brep/source/SMLib/premake5.lua` 中的 `files`、`removefiles`、`defines`、`includedirs` 配置 CMake `add_library(SMLib STATIC ...)`。
     - 注意排除仅用于 DLL 入口的文件（如 `SmDllMain.cpp`，如存在）。
     - 若 `SMLib` 源码依赖预编译头 `StdAfx.h`，通过 `target_precompile_headers` 或强制包含（MSVC `/FI"StdAfx.h"`，GCC/Clang `-include StdAfx.h`）处理，**不要批量修改上游 `.cpp` 文件**。
     - 统一静态库符号宏：检查 `SmConfig.h` 与 `SmApiTypes.h`，若支持静态库宏则定义；若宏写死 `__declspec(dllimport/dllexport)`，通过编译定义覆写（例如 `SMAPI_EXPORT=` / 对应 `SMLib` 导出宏为空）或通过 `-D` 宏控制。
  2. **静态库 `SM_API`**：
     - 收集 `external/usd-brep/source/SM_API/src/*.cpp`（对照 `source/SM_API/premake5.lua` 排除不需要的文件），`target_link_libraries(SM_API PUBLIC SMLib)`。
     - **严禁**链接 OpenUSD、TBB（除非 `SMLib` 源码显式 `#include <tbb/...>`，若发现依赖则先确认 `premake5.lua` 中是否可选关闭）、Python、OCCT。
  3. **跨平台编译选项**：
     - C++ 标准：`CMAKE_CXX_STANDARD 17`，`CMAKE_POSITION_INDEPENDENT_CODE ON`（Linux/macOS 静态库编入 `.node` 必需 `-fPIC`）。
     - Windows MSVC：`CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreadedDLL"`（`/MD`，禁止 `/MT` 导致与 Node 堆不兼容），关闭无关告警 `/W1` 或 `/wd4996 /wd4244 /wd4267 /wd4251` 保持日志干净，定义 `NOMINMAX`、`WIN32_LEAN_AND_MEAN`、`_CRT_SECURE_NO_WARNINGS`。
  4. **独立冒烟程序 `smlib_smoke`**（`backends/smlib/tests/smoke_main.cpp`）：
     - 读取 `SmApiGeneral.h`、`SmApiPrimitives.h`、`SmApiBrep.h`、`SmApiQueries.h`、`SmApiTessellationParams.h` 确认精确签名。
     - 在 `main()` 中：初始化 `SmContext` → 创建 $10 \times 20 \times 30$ 的 Box → 查询体积/面积或包围盒 → 调用 `SmApiTessellate` 生成 `SmPolyBrep` → 统计面数（应为 6）、三角面数（$\ge 12$）→ 销毁 `SmPolyBrep` 与 `SmBrep` → 断言失败返回非零退出码。
- **验证命令与完成标准**：
  ```bash
  cmake -S backends/smlib -B backends/smlib/build -DBUILD_NAPI_ADDON=OFF -DBUILD_CPP_TESTS=ON
  cmake --build backends/smlib/build --config Release --target smlib_smoke
  ./backends/smlib/build/Release/smlib_smoke   # Windows: .\backends\smlib\build\Release\smlib_smoke.exe
  ```
  - 零编译/链接错误，零 OpenUSD/Python 依赖；`smlib_smoke` 退出码为 `0` 且输出 `faces=6, volume=6000.000000`。

#### Task `T0.3`：实现 `backends/smlib` N-API 核心底座与首批基元/三角化/查询接口
- **前置条件**：`T0.2` 通过。
- **必读文件**：
  - `external/usd-brep/source/SM_API/inc/SmApiGeneral.h`
  - `external/usd-brep/source/SM_API/inc/SmApiPrimitives.h`
  - `external/usd-brep/source/SM_API/inc/SmApiBrep.h`
  - `external/usd-brep/source/SM_API/inc/SmApiQueries.h`
  - `external/usd-brep/source/SM_API/inc/SmApiTessellationParams.h`
  - `external/usd-brep/source/SMLib/inc/SmPoly.h`（重点看 `SmPolyFace::GetOriginalFace()`、`SmPolyEdge::GetOriginalEdgeuse()`、`SmPolyVertex`）
  - `external/usd-brep/source/SMLib/inc/SmAttribute.h`、`SmFace.h`、`SmEdge.h`、`SmVertex.h`
  - `external/usd-brep/KNOWN_ISSUES.md`
- **新建/修改文件**：
  - 更新 `backends/smlib/CMakeLists.txt`（增加 `BUILD_NAPI_ADDON=ON` 目标 `smlib`，使用 `node-addon-api` + `CMAKE_JS_INC`/`CMAKE_JS_LIB` 或 Node headers，设置 `PREFIX ""`、`SUFFIX ".node"`，编译后自动拷贝至 `${CMAKE_SOURCE_DIR}/../../build/Release/smlib.node`）
  - 新建 `backends/smlib/src/common.h`
  - 新建 `backends/smlib/src/handle_table.h` & `handle_table.cc`
  - 新建 `backends/smlib/src/ownership_guard.h`（实现 `ScopedBrep`、`ScopedPolyBrep`、`ScopedCurve` RAII 析构守卫）
  - 新建 `backends/smlib/src/error_mapper.h` & `error_mapper.cc`
  - 新建 `backends/smlib/src/topology_id.h` & `topology_id.cc`（实现 `CraneTopologyIdAttr : public SmAttribute` 及 `AssignInitialTopologyIds(SmBrep*)`、`GetTopologyId(const SmFace*/SmEdge*/SmVertex*)`）
  - 新建 `backends/smlib/src/tessellator.h` & `tessellator.cc`
  - 新建 `backends/smlib/src/ops_primitives.h` & `ops_primitives.cc`
  - 新建 `backends/smlib/src/ops_queries.h` & `ops_queries.cc`（先实现 `computeMassProperties`、`getBoundingBox`、`getFaceInfo`、`getEdgeInfo`）
  - 新建 `backends/smlib/src/addon.cc`
  - 新建 `backends/smlib/tests/unit_tests.cpp`
- **核心实现规格**：
  1. **`tessellator.cc` 关键算法**：
     - 根据 `quality` 映射默认 `SmApiTessellationParams`：`preview`（`normalAngle=20°`）、`standard`（`normalAngle=8°`）、`fine`（`normalAngle=3°`）；调用方传入显式 `chordHeightTolerance`/`normalAngleDegrees` 时覆盖。
     - 调用 `SmApiTessellate` 生成 `SmPolyBrep`，放入 `ScopedPolyBrep` 确保异常时自动释放。
     - 遍历 `SmPolyFace`：
       - 获取 `const SmFace* origFace = polyFace->GetOriginalFace()`，读取其 `faceId = GetTopologyId(origFace)`；
       - 提取每个三角形顶点 `(p0, p1, p2)`：计算面积 $0.5 \cdot \|(p_1 - p_0) \times (p_2 - p_0)\|$，**若面积 $< 10^{-12}$ 则跳过**（过滤极点退化三角）；
       - **法向翻转防护（`KNOWN_ISSUES.md`）**：计算几何叉乘法向 $n_{\text{tri}}$，与 `origFace` 在三角形质心处求得的解析法向（考虑 `SmFaceuse` 朝向）做点积；若 $n_{\text{tri}} \cdot n_{\text{analytic}} < 0$，交换 `idx1`/`idx2` 并取反顶点法线；
       - 按 `faceId` 聚合顶点数组、法线数组、索引数组与局部包围盒。
     - 遍历 `SmPolyEdge`：通过 `GetOriginalEdgeuse()` → `GetEdge()` 读取 `edgeId`，聚合连续折线点 `positions` 及两端点 `startVertexId`/`endVertexId`。
     - 全部输出数组通过 `CreateManagedBuffer` 拷贝进 V8 托管 `Float32Array` / `Uint32Array`。
  2. **首批 N-API 导出函数清单**（`addon.cc`）：
     - `initContext(): KernelResult<{ version: string }>`
     - `disposeHandle(handle: RawHandle): KernelResult<boolean>`
     - `disposeAll(): KernelResult<void>`
     - `getHandleStats(): KernelResult<HandleStats>`
     - `createBox(params: { center: Vec3; size: Vec3 }): KernelResult<RawHandle>`
     - `createSphere(params: { center: Vec3; radius: number }): KernelResult<RawHandle>`
     - `createCylinder(params: { origin: Vec3; axis: Vec3; radius: number; height: number }): KernelResult<RawHandle>`
     - `createCone(params: { origin: Vec3; axis: Vec3; bottomRadius: number; topRadius: number; height: number }): KernelResult<RawHandle>`
     - `createTorus(params: { center: Vec3; axis: Vec3; majorRadius: number; minorRadius: number }): KernelResult<RawHandle>`
     - `tessellate(handle: RawHandle, options: TessellationOptions): KernelResult<KernelMeshData>`
     - `computeMassProperties(handle: RawHandle): KernelResult<KernelMassProperties>`
     - `getFaceInfo(handle: RawHandle, faceId: number): KernelResult<KernelFaceInfo>`
     - `getEdgeInfo(handle: RawHandle, edgeId: number): KernelResult<KernelEdgeInfo>`
     - `cloneHandle(handle: RawHandle): KernelResult<RawHandle>`
     - `transformHandle(handle: RawHandle, matrix: Mat4): KernelResult<RawHandle>`（内部先 `SmApiBrepCopy` 再变换，不修改原句柄）
- **验证命令与完成标准**：
  ```bash
  yarn build:smlib
  node -e "const sm = require('./build/Release/smlib.node'); console.log(sm.initContext()); const b = sm.createBox({center:[0,0,0], size:[10,20,30]}); console.log(sm.computeMassProperties(b.value)); console.log(sm.tessellate(b.value, {quality:'standard'}).value.faces.length); sm.disposeHandle(b.value); console.log(sm.getHandleStats());"
  ```
  - 输出 `faces.length === 6`、`volume` 接近 `6000`（误差 `< 1e-4`）、`activeBrepCount === 0`。

#### Task `T0.4`：建立 `src/kernel/` 核心 TS 契约、SMLib 适配层首批代码与解析真值测试
- **前置条件**：`T0.3` 通过。
- **新建文件**：
  - `src/kernel/types.ts`（严格按本文档 2.1 节）
  - `src/kernel/interfaces.ts`（定义 `IKernel` 及 7 个子接口：`lifecycle`、`primitives`、`curves`、`solids`、`queries`、`tessellation`、`io`）
  - `src/kernel/queue.ts`（严格按本文档 2.2 节）
  - `src/kernel/smlib/binding.ts`（加载 `../../../build/Release/smlib.node` 并声明强类型 `SmlibNativeBinding`）
  - `src/kernel/smlib/handle-ref.ts`（实现 `HandleRef`：`retain()`、`release()`、`readonly raw: RawHandle`、`isDisposed`、`FinalizationRegistry` 兜底）
  - `src/kernel/smlib/primitives.ts`、`tessellation.ts`、`queries.ts`、`index.ts`
  - `src/kernel/mock/index.ts`（纯内存 `MockKernel`：返回合成 Box 网格与固定质量属性）
  - `src/kernel/index.ts`（导出 `getKernel()`、`setKernelForTesting()` 及所有 `types.ts` / `interfaces.ts`）
  - `__tests__/kernel/analytical/primitives.test.ts`
  - `__tests__/kernel/invariants/memory-and-mesh.test.ts`
- **解析真值与不变量用例（必须全部写入测试）**：
  1. `Box(10, 20, 30)`：$V = 6000$，$A = 2200$，`faceCount = 6`，`edgeCount = 12`，`vertexCount = 8`，`isClosed = true`，`isManifold = true`，欧拉数 $8 - 12 + 6 = 2$。
  2. `Sphere(r=5)`：$V = \frac{4}{3}\pi \cdot 125 \approx 523.5988$（容差 `1e-2`），$A = 4\pi \cdot 25 \approx 314.1593$（容差 `1e-2`）。
  3. `Cylinder(r=4, h=10)`：$V = 160\pi \approx 502.6548$，$A = 2\pi \cdot 4 \cdot 14 = 112\pi \approx 351.8584$，`faceCount = 3`。
  4. `Torus(R=10, r=2)`：$V = 2\pi^2 \cdot 10 \cdot 4 = 80\pi^2 \approx 789.5684$，$A = 4\pi^2 \cdot 10 \cdot 2 = 80\pi^2$。
  5. **网格有向体积不变量**：从 `tessellate()` 输出的所有三角形计算 $\sum \frac{1}{6} p_0 \cdot (p_1 \times p_2)$，必须 $> 0$ 且与解析体积偏差 $< 1\%$；检查所有顶点/法线不含 `NaN`/`Infinity`。
  6. **世代句柄安全**：释放句柄后再次调用 `tessellate(staleHandle)` 必须返回 `{ ok: false, error: { code: 'INVALID_HANDLE' } }`，不可崩溃。
  7. **10,000 次压力与泄漏测试**：循环 10,000 次 `createBox → tessellate → dispose`，断言结束时 `getHandleStats().activeBrepCount === 0` 且 Node RSS 增长 $< 50\text{ MB}$。
- **验证命令与完成标准**：
  ```bash
  yarn exec tsc --noEmit
  yarn exec jest __tests__/kernel/
  ```
  - 全部测试绿灯通过。

---

### Phase 1：切断 `c3d.node`、底座直连 SMLib 与升级 Electron 35+（第 3～5 周）

#### Task `T1.1`：建立过渡期隔离桩并切断全部 7 处直连 `c3d.node` 的运行时加载
- **前置条件**：`T0.4` 通过。
- **必读文件**：
  - `src/renderer.ts`
  - `src/kernel/kernel.ts`
  - `src/editor/Clipboard.ts`
  - `src/editor/MeshCreator.ts`
  - `src/editor/SolidCopier.ts`
  - `src/util/Conversion.ts`
  - `src/visual_model/VisualModelBuilder.ts`
  - `__tests__/console.ts`
  - `jest.config.ts`
- **新建/修改文件**：
  - 新建 `src/kernel/legacy-c3d-stub.ts`
  - 修改 `src/kernel/kernel.ts`
  - 修改 `src/renderer.ts`（删除 `import c3d from '../build/Release/c3d.node'` 与 `EnableMathModules`，改为调用 `getKernel().lifecycle.init()`）
  - 修改上述其余 5 个直连 `c3d.node` 的文件，使其不再直接 `import` `build/Release/c3d.node`
  - 修改 `__tests__/console.ts`（移除对 `license-key.json` 与 `c3d.node` 的顶层导入）
- **核心实现规格**：
  - `src/kernel/legacy-c3d-stub.ts` 导出一个带类型的递归 `Proxy` 对象，满足尚未迁移的旧命令文件在 `tsc --noEmit` 下保持类型兼容；**但在运行时一旦被调用任何函数或 `new` 构造**，立即抛出结构化错误 `new KernelNotMigratedError(symbolPath)`（`code: 'NOT_YET_MIGRATED'`），由 `CommandExecutor.ts` 捕获并显示非致命提示，绝不触发 `require('c3d.node')`。
  - `src/kernel/kernel.ts` 保留 `export * from './index'`，并临时转导出 `legacy-c3d-stub` 的类型别名以保证过渡期全仓 `tsc --noEmit` 通过。
- **验证命令与完成标准**：
  ```bash
  git grep "build/Release/c3d.node" src/ __tests__/
  yarn lint
  yarn exec tsc --noEmit
  yarn exec jest __tests__/kernel/
  ```
  - `git grep "build/Release/c3d.node" src/` 返回 **0 匹配**；`lint`、`tsc`、内核单测全绿。

#### Task `T1.2`：重构渲染管线与射线拾取（`MeshCreator` / `VisualModelBuilder` / `VisualModelRaycasting`）
- **前置条件**：`T1.1` 通过。
- **必读文件**：
  - `src/editor/MeshCreator.ts`
  - `src/visual_model/VisualModel.ts`
  - `src/visual_model/VisualModelBuilder.ts`
  - `src/visual_model/VisualModelRaycasting.ts`
  - `src/visual_model/VisualModelBoxcasting.ts`
  - `src/visual_model/RenderedSceneBuilder.ts`
- **修改文件**：
  - `src/editor/MeshCreator.ts`
  - `src/visual_model/VisualModel.ts`
  - `src/visual_model/VisualModelBuilder.ts`
  - `src/visual_model/VisualModelRaycasting.ts`
  - `src/visual_model/VisualModelBoxcasting.ts`
- **核心实现规格**：
  1. **`MeshCreator.ts`**：
     - 定义 `CachedSerialMeshCreator`：使用 `Map<string, KernelMeshData>`（Key 为 `${handle.id}:${handle.generation}:${quality}`，LRU 上限 512 项）调用 `getKernel().tessellation.tessellate(handle, { quality })`。
     - 保留兼容 `MeshLike` 适配或直接将 `VisualModelBuilder` 消费类型切换为 `KernelMeshData`（推荐直接切换，避免无意义的二次拷贝）。
  2. **`VisualModelBuilder.ts`**：
     - 对 `KernelMeshData.faces` 中每个 `FaceMeshChunk` 构造 `THREE.BufferGeometry`（`position` = `new THREE.BufferAttribute(chunk.positions, 3)`、`normal` = `new THREE.BufferAttribute(chunk.normals, 3)`、`setIndex(new THREE.BufferAttribute(chunk.indices, 1))`），并将 `chunk.faceId` 绑定为 `Face` 视图对象的 `simpleName`。
     - 对 `KernelMeshData.edges` 中每个 `EdgePolylineChunk` 构造 `LineSegmentsGeometry` / `CurveEdge`，绑定 `chunk.edgeId`。
  3. **`VisualModelRaycasting.ts` & `VisualModelBoxcasting.ts`**：
     - 彻底移除 `c3d.MeshGrid.LineGridIntersect` 与 `c3d.Grid` 依赖。
     - `Face.raycast()` 直接委托给底层 `THREE.Mesh.prototype.raycast`，命中结果直接带有世界坐标交点、面索引与 `faceId`。
     - `CurveEdge.raycast()` 直接委托给 Three.js `LineSegments2` 射线检测。
     - `VisualModelBoxcasting.ts` 基于 `BufferGeometry` 顶点位置与视锥体平面判定实现框选，零 `c3d` 依赖。
- **验证命令与完成标准**：
  - 新增 `__tests__/visual_model/smlib-visual-pipeline.test.ts`：用 `SmlibKernel` 创建 Box → `CachedSerialMeshCreator` 生成网格 → `VisualModelBuilder` 生成 Three.js `Solid` 对象 → 用 `THREE.Raycaster` 从 `(0, 0, 100)` 向 `(0, 0, -1)` 发射射线，断言精确命中顶面、命中距离正确、命中对象携带有合法 `faceId`。
  - `yarn exec tsc --noEmit && yarn exec jest __tests__/visual_model/smlib-visual-pipeline.test.ts` 通过。

#### Task `T1.3`：重构 `GeometryDatabase`、`History`、`SelectionDatabase` 并打通首批 3 个实体命令
- **前置条件**：`T1.2` 通过。
- **必读文件**：
  - `src/editor/DatabaseLike.ts`
  - `src/editor/GeometryDatabase.ts`
  - `src/editor/History.ts`
  - `src/selection/SelectionDatabase.ts`
  - `src/commands/box/BoxFactory.ts`
  - `src/commands/sphere/SphereFactory.ts`
  - `src/commands/cylinder/CylinderFactory.ts`
- **修改文件**：
  - `src/editor/DatabaseLike.ts`、`src/editor/GeometryDatabase.ts`、`src/editor/History.ts`、`src/selection/SelectionDatabase.ts`
  - `src/commands/box/BoxFactory.ts`、`src/commands/sphere/SphereFactory.ts`、`src/commands/cylinder/CylinderFactory.ts`
- **核心实现规格**：
  1. **`GeometryDatabase.ts` & `History.ts`**：
     - 内部几何模型表由 `Map<SimpleName, c3d.Item>` 重构为 `Map<SimpleName, HandleRef>`。
     - 新增实体时 `handleRef.retain()`；移除实体时 `handleRef.release()`；`History.saveToMemento()` 保存的快照对每个活跃 `HandleRef` 执行 `retain()`，历史栈截断或 `clear()` 时统一 `release()`，保证零悬垂句柄与零泄漏。
     - `SelectionDatabase.ts` 中所有按 `SimpleName`（整数 `faceId` / `edgeId`）的选中索引直接复用 SMLib 提供的稳定 `topoId`。
  2. **迁移 `BoxFactory`、`SphereFactory`、`CylinderFactory`**：
     - 替换为调用 `getKernel().primitives.createBox / createSphere / createCylinder`（通过 `KernelExecutionQueue`，预览阶段传 `channelId: 'preview:primitive'` 与 `quality: 'preview'`）。
     - 删除这 3 个命令文件对 `c3d` 的所有引用。
- **验证命令与完成标准**：
  - 迁移并跑通 `__tests__/commands/Box.test.ts` 与 `__tests__/commands/Cylinder.test.ts`（断言创建实体体积、面数、替换、撤销/重做后句柄正确回收）。
  - `yarn exec tsc --noEmit && yarn exec jest __tests__/commands/Box.test.ts __tests__/commands/Cylinder.test.ts`。

#### Task `T1.4`：提前升级 `electron` 至 `35.x` LTS 并接入 `smlib.node` 打包与 CI
- **前置条件**：`T1.3` 通过（应用运行时已零 `c3d.node` 依赖）。
- **必读文件**：
  - `package.json`
  - `forge.config.js`
  - `webpack.renderer.config.js`
  - `.github/workflows/ci.yml`
  - `TODO.md`、`handoff.md`
- **修改文件**：
  - `package.json`（升级 `"electron": "^35.7.5"`，或当前最新 35.x LTS）
  - `webpack.renderer.config.js`（调整 `CopyPlugin`：不再强制要求 `build/Release/*.dll|*.dylib|*.so`，改为仅当存在平台动态库时可选复制；`smlib.node` 静态链接后只需 `node-loader` 打包 `smlib.node` 本身）
  - `forge.config.js`（移除仅针对旧预编译 `c3d.node` 的 `.forge-meta` 临时绕过逻辑，改用 `build/Release/smlib.node` 检测）
  - `.github/workflows/ci.yml`（新增 `Build SMLib native addon` 步骤：先 `git submodule update --init external/usd-brep`，再执行 `yarn build:smlib` → `yarn lint` → `yarn exec tsc --noEmit` → `yarn exec jest __tests__/kernel/` → `yarn package`）
- **验证命令与完成标准**：
  ```bash
  yarn install
  yarn build:smlib
  yarn lint
  yarn exec tsc --noEmit
  yarn exec jest __tests__/kernel/ __tests__/visual_model/smlib-visual-pipeline.test.ts __tests__/commands/Box.test.ts
  yarn package
  ```
  - Electron 35+ 启动界面无 V8 External Buffer 报错，可在视口交互创建 Box/Sphere/Cylinder、选面/选边并 Undo/Redo。

---

### Phase 2：MVP 建模闭环垂直切片迁移（第 6～9 周）

#### Task `T2.1`：完善三层稳定拓扑 ID 追踪（`SmCopyBrepMap` + `SmTrackTopologyChanges`）
- **前置条件**：Phase 1 全部通过。
- **必读文件**：
  - `external/usd-brep/source/SMLib/inc/SmCopyBrepMap.h`
  - `external/usd-brep/source/SMLib/inc/SmTrackTopologyChanges.h`
  - `backends/smlib/src/topology_id.h/.cc`
- **修改文件**：
  - `backends/smlib/src/topology_id.h` & `topology_id.cc`
- **核心实现规格**：
  1. `CopyBrepWithTopologyIds(const SmBrep* src, SmBrep*& dst)`：调用 `SmApiBrepCopy` 并借助 `SmCopyBrepMap` 将源实体每个 `SmFace`/`SmEdge`/`SmVertex` 的 `CraneTopologyIdAttr` 1:1 透传到 `dst`。
  2. `BeginTopologyTracking` / `FinalizeTopologyTracking(SmBrep* result, TopologyChangeRecord& out)`：
     - 操作前挂接 `SmTrackTopologyChanges`；
     - 操作后遍历变更映射：保留未修改实体的原 ID；记录 `splitFaces`/`splitEdges`；为新创建面/边分配递增 ID；
     - **几何指纹兜底**：对仍无 `CraneTopologyIdAttr` 的残余拓扑，按 `(surfaceType, round(centroid*1000), round(area*1000))` 匹配前序快照或生成确定性 ID。
- **验证命令与完成标准**：
  - 在 `backends/smlib/tests/unit_tests.cpp` 与 `__tests__/kernel/invariants/topology-id.test.ts` 中验证：`cloneHandle` 后 6 个面 `faceId` 完全一致；`transformHandle` 后 6 个面 `faceId` 完全一致且原句柄未变。

#### Task `T2.2`：实现曲线原生算子与基础草图命令迁移
- **前置条件**：`T2.1` 通过。
- **必读文件**：
  - `external/usd-brep/source/SM_API/inc/SmApiCurves.h`
  - `external/usd-brep/source/SM_API/inc/SmApiQueries.h`
  - `src/commands/line/`、`rect/`、`circle/`、`arc/`、`ellipse/`、`polygon/`、`curve/` 下各 `*Factory.ts`
- **新建/修改文件**：
  - 新建 `backends/smlib/src/ops_curves.h` & `ops_curves.cc`（在 `addon.cc` 注册导出）
  - 新建 `src/kernel/smlib/curves.ts`
  - 迁移 `src/commands/line/`、`rect/`、`circle/`、`arc/`、`ellipse/`、`polygon/`、`curve/` 下的 Factory 至 `IKernelCurves`
  - 新建 `__tests__/kernel/analytical/curves.test.ts`
- **N-API 导出清单**：
  - `createLine({ start: Vec3, end: Vec3 })`
  - `createArc({ center: Vec3, normal: Vec3, start: Vec3, angleRad: number })` 及三点圆弧 `createArc3Pt({ p1, p2, p3 })`
  - `createCircle({ center: Vec3, normal: Vec3, radius: number })`
  - `createEllipse({ center: Vec3, normal: Vec3, majorAxis: Vec3, majorRadius: number, minorRadius: number })`
  - `createRectangle({ center: Vec3, normal: Vec3, xAxis: Vec3, width: number, height: number })`
  - `createPolygon({ center: Vec3, normal: Vec3, radius: number, sides: number })`
  - `createInterpolatedSpline({ points: Vec3[], closed: boolean })`
  - `offsetCurve({ handle, distance, planeNormal })`、`projectCurveOntoBrep({ curveHandle, brepHandle, direction })`、`joinCurves({ handles, tolerance })`
  - `sampleCurve({ handle, chordTolerance }): KernelResult<{ positions: Float32Array; length: number; isClosed: boolean }>`
  - `evaluateCurve({ handle, t }): KernelResult<{ point: Vec3; tangent: Vec3 }>`
- **验证命令与完成标准**：
  - 解析真值：圆周长 $= 2\pi r$、圆弧长度 $= r\theta$、矩形周长 $= 2(w+h)$、偏移圆半径 $= r + d$（误差 $< 10^{-5}$）。
  - 迁移并跑通 `__tests__/commands/Curve.test.ts`。

#### Task `T2.3`：实现核心实体特征、布尔运算与写时拷贝保障
- **前置条件**：`T2.2` 通过。
- **必读文件**：
  - `external/usd-brep/source/SM_API/inc/SmApiBrep.h`
  - `src/commands/extrude/`、`boolean/`、`translate/`、`mirror/`、`duplicate/`、`delete/` 下各 `*Factory.ts`
- **新建/修改文件**：
  - 新建 `backends/smlib/src/ops_solids.h` & `ops_solids.cc`（注册至 `addon.cc`）
  - 新建 `src/kernel/smlib/solids.ts`
  - 迁移 `extrude`、`boolean`、`translate`、`mirror`、`duplicate`、`delete` 命令至 `IKernelSolids` / `IKernelLifecycle`
  - 新建 `__tests__/kernel/analytical/booleans-and-sweeps.test.ts`
  - 新建 `__tests__/kernel/invariants/copy-on-write.test.ts`
- **N-API 导出清单（全部强制 Copy-on-Write，返回 `SolidOperationOutput`）**：
  - `extrude({ profileHandle, direction: Vec3, distance: number, distanceBack?: number, draftAngleRad?: number, capEnds?: boolean })` → 调用 `SmApiCreateLinearSweep` / `TaperExtrude`
  - `revolve({ profileHandle, axisOrigin: Vec3, axisDir: Vec3, angleRad: number })` → 调用 `RotationalSweep`
  - `booleanUnion({ target, tools })` → 克隆 `target` 与所有 `tools` 后调用 `SmApiBooleanUnion`
  - `booleanSubtract({ target, tools })` → 克隆后调用 `SmApiBooleanSubtract`
  - `booleanIntersect({ target, tools })` → 克隆后调用 `SmApiBooleanIntersect`
  - `cutBrep({ target, cutter })` → 克隆后调用 `SmApiCut`
  - `mirrorHandle({ handle, planeOrigin: Vec3, planeNormal: Vec3 })`
- **解析真值与不变量必测用例**：
  1. $10\times 10\times 10$ 正方体减去中心 $4\times 4\times 10$ 方柱通孔：$V = 840 \pm 10^{-3}$，水密，`isManifold = true`，欧拉示性数 $V - E + F = 0$（亏格 $G=1$）。
  2. 两 $10^3$ 正方体沿 X 重叠 $5$：Union $V=1500$、Subtract $V=500$、Intersect $V=500$。
  3. 半径 $5$ 圆沿 Z 拉伸高度 $10$：$V = 250\pi \approx 785.398$。
  4. **CoW 不可变断言**：上述布尔执行后，原 `target` 与 `tool` 的 `volume === 1000`、`faceCount === 6`、`faceId` 集合完全不变。
- **验证命令与完成标准**：
  ```bash
  yarn build:smlib
  yarn exec jest __tests__/kernel/analytical/booleans-and-sweeps.test.ts __tests__/kernel/invariants/copy-on-write.test.ts
  ```

#### Task `T2.4`：实现精确几何查询与 `SnapManager` 吸附系统迁移
- **前置条件**：`T2.3` 通过。
- **必读文件**：
  - `external/usd-brep/source/SM_API/inc/SmApiQueries.h`
  - `external/usd-brep/source/SM_API/inc/SmApiIntersectors.h`
  - `src/editor/snaps/SnapManager.ts`、`Snaps.ts`、`PlaneSnap.ts`、`AxisSnap.ts`
- **修改文件**：
  - 完善 `backends/smlib/src/ops_queries.cc` 与 `src/kernel/smlib/queries.ts`
  - 迁移 `src/editor/snaps/*.ts` 脱离 `c3d`
- **N-API 导出清单**：
  - `closestPointOnCurve({ handle, edgeId?, point: Vec3 }): KernelResult<ClosestPointResult>`
  - `closestPointOnFace({ handle, faceId, point: Vec3 }): KernelResult<ClosestPointResult>`
  - `intersectCurves({ curveA, curveB, tolerance }): KernelResult<CurveIntersectionPoint[]>`
  - `intersectCurveBrep({ curveHandle, brepHandle, tolerance }): KernelResult<Vec3[]>`
  - `classifyPointInSolid({ handle, point: Vec3 }): KernelResult<'inside' | 'outside' | 'on_boundary'>`
- **验证命令与完成标准**：
  - 跑通 `__tests__/kernel/analytical/queries.test.ts`（点到平面/圆柱面/圆弧最近点解析真值，误差 `< 1e-6`）及迁移后的 `__tests__/Snap.test.ts`、`__tests__/PlaneSnap.test.ts`、`__tests__/SnapManager.test.ts`。

#### Task `T2.5`：实现 `.smb` 持久化、文档格式 v2 与剪贴板迁移（MVP 里程碑收口）
- **前置条件**：`T2.4` 通过。
- **必读文件**：
  - `external/usd-brep/source/SM_API/inc/SmApiImportExport.h`
  - `src/editor/serialization/Crane3DDocument.ts`
  - `src/editor/serialization/Chunkifier.ts`
  - `src/editor/serialization/Backup.ts`
  - `src/editor/Clipboard.ts`
- **新建/修改文件**：
  - 新建 `backends/smlib/src/ops_io.h` & `ops_io.cc`（通过临时文件或内存流封装 `SmApiWriteBrepToFile` / `SmApiReadBrepFromFile`，以 V8 托管 `Uint8Array` 返回，同时支持序列化/反序列化该实体的 `topologyIdTable`）
  - 新建 `src/kernel/smlib/io.ts`
  - 修改 `src/editor/serialization/Crane3DDocument.ts`（支持 `schemaVersion: 2, kernel: 'smlib'`，保存 `.smb` Chunk + 拓扑 ID 表；打开 v1 旧档时给出明确提示）
  - 修改 `src/editor/Clipboard.ts`（改为基于 `cloneHandle` / `serializeToSmb`）
- **验证命令与完成标准**：
  - 新增 `__tests__/kernel/invariants/serialization-roundtrip.test.ts`：复杂布尔实体 → `serializeToSmb` → `disposeHandle` → `deserializeFromSmb` → 校验体积、面数、包围盒、全部 `faceId` 严格一致。
  - 跑通完整 MVP 端到端集成测试（创建 → 拉伸 → 布尔 → 选面 → 复制粘贴 → 撤销重做 → 保存 `.crane` → 重载验证）。

---

### Phase 3：进阶特征、2D 区域引擎与格式交换（第 10～14 周）

#### Task `T3.1`：实现圆角、倒角、放样、扫掠、抽壳、偏移与孔/阵列命令
- **前置条件**：Phase 2 全部通过。
- **必读文件**：
  - `external/usd-brep/source/SM_API/inc/SmApiFillets.h`
  - `external/usd-brep/source/SM_API/inc/SmApiBrep.h`（`SmApiCreateSkin`、`SmApiShellBrepFull`、`SmApiOffsetBrepFull`、`PipeSweep`、`CurveSweep`）
  - `external/usd-brep/source/SM_API/inc/SmApiHeal.h`
  - `external/usd-brep/KNOWN_ISSUES.md`
  - `src/commands/fillet/`、`loft/`、`evolution/`、`thin-solid/`、`hole/`、`array/`、`spiral/`
- **修改文件**：
  - 扩展 `backends/smlib/src/ops_solids.cc`、`ops_curves.cc`（补 `createSpiral`）、`tessellator.cc`
  - 扩展 `src/kernel/smlib/solids.ts`、`curves.ts`
  - 迁移上述 7 组命令 Factory
- **核心实现规格**：
  - 圆角/倒角/抽壳调用前强制 `SmApiBrepCopy`，必要时先执行 `SmApiHealBrep` 预处理；若 SMLib 算子失败，映射为 `FILLET_FAILED` / `SHELL_FAILED` 并回传 `failingTopologyIds`（传入的 `edgeIds` / `faceIds`），原实体不受影响。
  - `hole` 命令组合实现：草图轮廓扫掠成圆柱/槽口体 → `booleanSubtract`。
  - `array` 命令组合实现：批量 `transformHandle` 克隆。
- **验证命令与完成标准**：
  - 解析真值：`10^3` 正方体去除顶面抽壳壁厚 $t=1$，体积 $= 10^3 - 8^2 \times 9 = 424 \pm 10^{-2}$；正方体 12 边圆角/倒角后水密且全部三角法向朝外。
  - 跑通 `external/usd-brep/TestFilesSmb` 回归集与迁移后的 `__tests__/commands/Fillet.test.ts`。

#### Task `T3.2`：实现 2D 平面区域提取引擎（DCEL）与草图轮廓命令迁移
- **前置条件**：`T2.4` 通过。
- **必读文件**：
  - `external/usd-brep/source/SM_API/inc/SmApiTrimmedSurfaces.h`（`SmApiTrimSurfaceWith3dCurves`）
  - `src/editor/curves/PlanarCurveDatabase.ts`、`CrossPointDatabase.ts`、`RegionManager.ts`、`ContourManager.ts`
  - `src/commands/region/`、`modify_contour/`、`multiline/`、`character-curve/`、`extend/`、`rebuild/`
- **新建/修改文件**：
  - 新建 `src/kernel/geometry2d/PlanarRegionExtractor.ts`
  - 扩展 `backends/smlib/src/ops_solids.cc`（暴露 `createPlanarRegion({ planeOrigin, planeNormal, outerLoopCurves, innerHoleLoops })` → 内部调用 `SmApiCreatePlane` + `SmApiTrimSurfaceWith3dCurves`）
  - 迁移 `PlanarCurveDatabase.ts`、`CrossPointDatabase.ts`、`RegionManager.ts`、`ContourManager.ts` 及对应 6 组命令
- **DCEL 算法详细步骤（`PlanarRegionExtractor.ts`）**：
  1. **共面分桶**：将所有平面曲线按归一化法向（强制第一个非零分量为正）与原点距离 $d = n \cdot p_0$ 按容差 `1e-4` 分组。
  2. **求交打断**：同桶内按 2D 包围盒过滤候选对 → 调用 `kernel.queries.intersectCurves` 收集所有交点参数 $t \in [0, 1]$ → 按参数升序将每条曲线切分为互不相交的原子弧段 `HalfEdge`（成对生成正向/反向半边）。
  3. **顶点焊接与悬挂边剪枝**：将弧段端点按 `1e-5` 空间哈希合并为顶点；循环删除所有出度 $\le 1$ 的顶点及其关联边（消除开放毛刺线段）。
  4. **极角排序与最小环追踪**：在每个顶点处，计算每条出边在起点的 2D 切向角 $\theta \in [-\pi, \pi)$ 并升序排列；对任意未访问半边 $e = (u \to v)$，在 $v$ 处取其反向半边 $(v \to u)$ 的前驱出边（最小左转角）继续前进，直至闭合构成基本面环 `Cycle`。
  5. **外环/内孔嵌套判定**：按离散采样点计算每个 `Cycle` 的 2D 有向面积（$A > 0$ 为逆时针候选区域，$A < 0$ 为顺时针外边界或孔洞）；对负面积环中排除最外无界环后的每个内孔，通过射线奇偶法找到包含它的最小正面积外环，建立 `RegionDescriptor { outerLoop, holeLoops }`。
  6. **构造精确 BRep Region**：调用 `kernel.solids.createPlanarRegion` 生成 `kind: 'region'` 的 Sheet BRep，供 `RegionManager` 渲染高亮与 `extrude` 拉伸。
- **验证命令与完成标准**：
  - 单元测试覆盖：① 单个矩形（1 区域）；② 井字交叉 4 直线（1 封闭中心区，8 悬挂毛刺被剪枝）；③ 大圆套小圆同心环（1 区域含 1 内孔，面积 $= \pi(R^2 - r^2)$）；④ 田字格（4 独立区域）。
  - 迁移并跑通 `__tests__/commands/Contour.test.ts`、`__tests__/commands/Trim.test.ts`、`__tests__/commands/Multiline.test.ts`。

#### Task `T3.3`：实现直接建模（`modifyface` Tier 1/2）与独立进程 STEP/IGES 转换器
- **前置条件**：`T3.1`、`T3.2` 通过。
- **必读文件**：
  - `external/usd-brep/source/SM_API/inc/SmApiFillets.h`（`SmApiRemoveFillet`）
  - `external/usd-brep/source/SM_API/inc/SmApiBrep.h`（`SmApiOffsetBrepFull`、`SmApiCreateDraftSweep`）
  - `external/usd-brep/source/OCCT_BREP_IMPORT/` & `OCCT_BREP_EXPORT/`
  - `src/commands/modifyface/`、`src/editor/ImporterExporter.ts`
- **新建/修改文件**：
  - 扩展 `backends/smlib/src/ops_solids.cc`（暴露 `removeFillet`、`pushPullPlanarFace`）与 `src/kernel/smlib/solids.ts`
  - 迁移 `src/commands/modifyface/` 中 Tier 1（删除圆角、面偏移、拔模）与 Tier 2（推拉平面：`pushPullPlanarFace` 提取目标平面环 → 沿法向线性拉伸增量体 → 正向 Union / 负向 Subtract）
  - 更新 `src/editor/ImporterExporter.ts`：进程内原生支持 `.smb` / `.obj` / `.stl`（直接从 `KernelMeshData` 生成 OBJ/STL）
  - 新建 `tools/cad-converter/`（独立 CLI 进程封装 OCCT 转换器）：
    - CLI 调用协议：`crane-cad-converter --in <input_path> --out <output_path> --format smb|step|iges`，stdout 输出 JSON `{ "ok": true, "entities": 1 }` 或 `{ "ok": false, "error": "..." }`，退出码 `0`/`1`。
  - 清理所有剩余命令对 `src/kernel/legacy-c3d-stub.ts` 的引用。
- **验证命令与完成标准**：
  - `git grep "legacy-c3d-stub" src/` 返回 **0 匹配**。
  - `pushPullPlanarFace` 解析真值：$10^3$ 正方体顶面外推 $+5$ → $V = 1500$；内推 $-3$ → $V = 700$。
  - OBJ / STL / SMB 导入导出单测通过（若本机具备 OCCT，同时验证 STEP 往返测试）。

---

### Phase 4：全量清理 C3D 与跨平台 CI 收尾（第 15～16 周）

#### Task `T4.1`：彻底删除全部 C3D 历史资产与文档同步
- **前置条件**：Phase 3 全部通过且 `legacy-c3d-stub` 引用归零。
- **删除文件/目录清单**：
  - `src/kernel/legacy-c3d-stub.ts`
  - `lib/c3d/`（含 `enums.ts`、`c3d.d.ts`）
  - `generate/`（全部旧 C3D C++ 代码生成器）
  - `build/Release/c3d.node`、`build/Release/c3d.dll` 及旧 C3D 附属 DLL
  - 清理 `package.json` 中 `generate`、`gbs`、`backtrace*`、`node-gyp` 等 C3D 遗留脚本
- **更新文档**：
  - `AGENTS.md`、`TODO.md`、`docs/deisgn/02-c3d-kernel-and-codegen.md`
- **验证命令与完成标准**：
  ```bash
  git grep -i "c3d" src/ backends/ __tests__/
  yarn lint
  yarn exec tsc --noEmit
  ```
  - `git grep` 无任何 `c3d` 源码引用；`lint` 与 `tsc` 全绿。

#### Task `T4.2`：全量内存/性能压测与三平台源码构建 CI 闭环
- **前置条件**：`T4.1` 通过。
- **修改文件**：
  - 迁移并完善 `__tests__/MemoryManagement.test.ts`（1,000 轮复杂 `create → boolean → fillet → tessellate → undo → dispose` 循环，断言句柄表活跃数归零且 RSS 稳定）
  - 迁移并完善 `__tests__/Performance.test.ts`（建立基准耗时记录）
  - 更新 `.github/workflows/ci.yml`：三平台（`ubuntu-latest` / `windows-latest` / `macos-latest`）均完整执行：
    1. `actions/checkout@v4`（`submodules: recursive` 拉取 `external/usd-brep`）
    2. `yarn install --immutable`
    3. `yarn build:smlib`（从源码编出各平台 `build/Release/smlib.node`）
    4. `yarn test:smlib:cpp`（C++ 单元测试）
    5. `yarn lint` && `yarn exec tsc --noEmit`
    6. `yarn ci`（Jest 全量测试）
    7. `yarn package`（Electron 35+ 三平台打包）
- **验证命令与完成标准**：
  - Windows / Linux / macOS 三平台 GitHub Actions 全绿，零 C3D 残留，项目切换完成。

---

## 四、给编排器 / 多 Agent 协作的派发建议

若使用 **Orchestrator / 多 Agent** 流水线执行本计划，推荐按以下依赖 DAG 并行/串行派发任务卡：

```text
T0.1 (子模块迁移)
  └─> T0.2 (CMake + 纯 C++ 冒烟)
        └─> T0.3 (backends/smlib N-API 基座 + 基元/三角化)
              └─> T0.4 (src/kernel 契约 + 解析真值单测)
                    └─> T1.1 (切断 c3d.node + legacy-c3d-stub)
                          ├─> T1.2 (MeshCreator / VisualModel / Raycasting)
                          └─> T2.1 (C++ 拓扑 ID 传播)  [可与 T1.2 并行]
                                └─> T1.3 (DB / History / Selection + Box/Sphere/Cylinder)
                                      └─> T1.4 (升级 Electron 35+ & CI)
                                            ├─> T2.2 (曲线 C++ & 命令)
                                            │     └─> T2.3 (拉伸/旋转/布尔 C++ & 命令)
                                            │           ├─> T2.4 (查询与吸附)
                                            │           ├─> T2.5 (文档 v2 & 剪贴板)
                                            │           └─> T3.1 (圆角/放样/扫掠/抽壳)
                                            └─> T3.2 (2D DCEL 区域引擎，依赖 T2.4)
                                                  └─> T3.3 (modifyface Tier 1/2 + STEP CLI)
                                                        └─> T4.1 (清理 C3D) -> T4.2 (压测 & 三平台 CI)
```

每张任务卡在派发给下游编码模型时，直接引用格式：
> “请严格按照 `docs/plans/smlib.md` 第 0 节协议与 **Task `T0.2`** 的全部规格、必读文件和验证命令完成实现，在全部验证命令通过前不要结束。”

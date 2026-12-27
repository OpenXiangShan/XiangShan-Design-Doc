# 性能事件与调试 {#sec:cute-performance}

## 总体设计 {#sec:cute-perf-design}

CUTE 将 TaskController 的任务状态与 LocalMMU 的请求状态组成 `CutePerfToCoreIO`，上送控制核 HPM。接口包含 9 个 backend events 和 12 个 mem events，每项宽度为 6 bit；顶层对整组事件打一拍。下表索引对应 CUTE 本地接口中的位置，控制核通过事件选择逻辑将这些输入映射到 HPM 计数器。

任务事件记录任务占用、完成和退休，请求事件记录 LocalMMU 已握手的外部请求。一条任务可以产生多条请求，多个模块可以同周期活动。控制核先提交矩阵指令再交付命令，CUTE 的完成和退休事件在后续异步执行过程中产生。

## 后端事件 {#sec:cute-perf-backend}

Table: CUTE backendEvents {#tbl:cute-backend-events}

| 本地索引 | 来源 | 计数语义 |
| --- | --- | --- |
| 0 | `ownedWork` | 命令 FIFO 头有效或发射窗口非空的周期 |
| 1 | `retire` | 窗口头任务退休，一次退休计 1 |
| 2 | `compDone` | CDC 完成写回，Compute 整体完成计 1 |
| 3 | `releaseDone` | Release 返回握手计 1 |
| 4 | `mteActive` | Compute FU tracker busy 的周期 |
| 5 | `mmaNonfpDone` | 完成的 Compute 为非浮点类型计 1 |
| 6 | `mmaFp16Done` | 完成的 Compute 类型为 FP16×FP16→FP32 计 1 |
| 7 | `mmaBf16Done` | 完成的 Compute 类型为 BF16×BF16→FP32 计 1 |
| 8 | `mmaTf32Done` | 完成的 Compute 类型为 TF32×TF32→FP32 计 1 |

`mteActive` 在 Compute FU tracker busy 时计数，覆盖供数等待、有效计算和流水线排空。`ownedWork` 在 命令 FIFO 头有效或发射窗口非空时计数，覆盖任务等待、执行和等待退休的周期。

默认配置支持 FP16、BF16、TF32。`mmaNonfpDone` 检查命令的 `!isfp`，采用 FP32 累加的 MXINT4 不计入此项。FP8 和块缩放乘加都计入 `compDone`，没有单独的类型计数，须结合任务追踪区分。

## 访存事件 {#sec:cute-perf-memory}

Table: CUTE memEvents {#tbl:cute-mem-events}

| 本地索引 | 来源 | 计数语义 |
| --- | --- | --- |
| 0 | `trLoader0Done` | TL0 完成 |
| 1 | `trLoader1Done` | TL1 完成 |
| 2 | `accLoader0Done` | AL0 完成 |
| 3 | `storeDone` | TS0、SS0 或 AS0 完成 |
| 4 | `trLoader0Active` | TL0 忙周期 |
| 5 | `trLoader1Active` | TL1 忙周期 |
| 6 | `accLoader0Active` | AL0 忙周期 |
| 7 | `accStorer0Active` | AS0 忙周期 |
| 8 | `rdReq` | 本周期至少一个 LocalMMU 下游读请求握手时计 1 |
| 9 | `wrReq` | 本周期至少一个 LocalMMU 下游写请求握手时计 1 |
| 10 | `rd32BReq` | 所有已握手读请求的 `popcount(RequestMask)>>5` 之和 |
| 11 | `wr32BReq` | 所有已握手写请求的 `popcount(RequestMask)>>5` 之和 |

TL0、TL1 均可执行普通或转置 A/B 加载和 ZeroTr。AL0 还执行 ZeroAcc。清零只产生内部占用和完成事件。SL0、SL1 没有独立的加载完成项。`storeDone` 覆盖三类存储，`accStorer0Active` 只统计 AS0。控制核的事件名称和顺序见 [HPM](../backend/HPM.md)。

`rdReq`、`wrReq` 对各通道握手信号进行或运算，统计有请求握手的周期数。32 B 项对各通道分别计数再求和。全掩码请求每条贡献 `D/32`（默认 D=64 B，贡献 2），同周期多条请求按条数累加。

## 请求计数与带宽统计 {#sec:cute-perf-bandwidth}

对一段观察区间，`32 × sum(rd32BReq)` 和 `32 × sum(wr32BReq)` 分别表示按请求掩码累计的字节量。除以观察周期可得到 CUTE 该请求接口的平均请求字节/周期；再乘实际运行频率才得到对应接口速率。

计数点位于 LocalMMU 的下游请求接口，包含加载末拍未写入寄存器的字节及 SS0 的补零字节。HBL2 缺失和 DDR 流量须在相应接口统计。独立时钟下，性能事件通过[增量队列](Integration.md)传递，计算平均带宽时需明确所用时钟域及采样区间。

Compute、loader 和外部请求可以同周期活动，其占用计数分别覆盖各自执行阶段。任务停顿发生在入窗后的依赖或资源等待、FU 供数等待、阵列反压、返回缓冲阻塞、写应答等待等位置；任务追踪记录中的发射、读完和完成时点可用于划分这些阶段。

## ChiselDB 任务事件 {#sec:cute-perf-trace}

TaskController 定义四类基本任务表，将发射和完成事件关联到同一任务。

Table: CUTE ChiselDB 任务表 {#tbl:cute-chiseldb-tables}

| 表 | 主要字段和用途 |
| --- | --- |
| `CUTELoadEvent` | `eventType`、寄存器、行列数、转置、A/B/C mask、`fifoIdx`、`slotId`、`seqId`；关联分配、发射、物理 loader 完成 |
| `CUTEComputeEvent` | A/B/C 编号、M/N/K、类型、`slotId`、`seqId`；区分计算发射、A 读完、B 读完、C 写完 |
| `CUTEStoreEvent` | 寄存器号、`isAcc`、行列数、转置、`slotId`、`seqId`，关联存储发射和完成 |
| `CUTEReleaseEvent` | 同步寄存器编号、`slotId`、`seqId`；关联 Release 的调度与完成 |

`slotId` 是窗口槽号，退休后复用；`seqId` 是 16 bit 序号，按任务分配推进并在溢出时回绕。任务关联使用时间、序号和任务属性共同定位。`fifoIdx` 按任务类别分别推进，记录该类别内部的顺序；窗口年龄由入窗顺序决定。

这些表通过 ChiselDB 输出，生成和记录由仿真/调试配置决定。控制核 HPM 计数器则由 `CutePerfToCoreIO` 事件驱动，二者分别提供任务明细和累计统计。

## 矩阵预取相关观察 {#sec:cute-perf-prefetch}

默认 `EnableMatrixPrefetch=true`。开启相应追踪时，`CUTEMatrixPrefetchDesc` 记录加载任务号、流、基址、步长、外层行数、内层 beat 数、有效字节数、分组宽度和转置属性。`CUTECStoreDesc` 单独记录 ACC 存储描述符，`CUTEMemoryTrace` 记录 Cute2TL 的访问。

`MatrixPrefetchTag` 进入缓存用于训练，`MatrixTraceTag` 用于追踪。默认的预取选择与需求取消见[矩阵引导预取](../cache/l2cache/MatrixPrefetch.md)。

## 实现对应 {#sec:cute-perf-sources}

本节对应 [性能接口 Bundle](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/Bundles.scala)、[TaskController 事件](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TaskController.scala)、[LocalMMU 请求计数](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/LocalMMU.scala)、[顶层事件映射](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala) 和 [Cute2TL 追踪](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTE2YGJK.scala)。

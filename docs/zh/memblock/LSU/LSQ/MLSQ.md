# 矩阵访存队列 MLSQ {#sec:mlsq}

## 功能描述 {#sec:mlsq-function}

矩阵访存队列 `MlsQueue` 管理控制核中的矩阵访存指令，记录已分配指令的地址准备状态，并保存因 TLB 缺失而需要重新执行的请求。它由 VirtualMlsQueue 和 MlsQueueReplay 两部分组成，队列项保存指令、地址和控制状态。

VirtualMlsQueue 在 MLSU 返回无重发的地址准备结果时设置完成标志，并据此回收队列项。指令提交后，CUTE 独立跟踪数据搬运并报告任务完成，MLSQ 的回收条件中没有 CUTE 数据返回事件。

## 子模块列表 {#sec:mlsq-modules}

Table: 矩阵访存队列子模块 {#tbl:MLSQ-submodules}

| 子模块 | 功能 | 默认项数 |
| --- | --- | --- |
| VirtualMlsQueue | 按程序序分配矩阵访存指令，记录地址准备状态，回收连续完成的队首项 | 8 |
| MlsQueueReplay | 保存 TLB 缺失请求，等待唤醒后重新送入 MLSU | 8 |

两个队列分别管理状态和容量。矩阵描述符在后端写回后由 AmuCtrlBuffer 按 ROB 索引保存，指令提交后进入 CUTE 的任务发射窗口。

## 总体设计 {#sec:mlsq-design}

矩阵访存队列与 MLSU 的连接关系如 [@fig:MLSQ-overall] 所示。

![矩阵访存队列的分配、准备完成与重发路径](./figure/xsai-mlsq.svg){#fig:MLSQ-overall}

分派时，矩阵访存指令在 LSQ 分配掩码中使用独立的 bit2，并取得 `mlsqIdx`。标量和向量 Load / Store 分别使用 LoadQueue、StoreQueue 分配位。每条矩阵访存指令分配一个 MLSQ 项，整个矩阵共用该项的地址准备状态。

LSQ 分配控制器维护矩阵队列的空闲计数和分配指针。分派接收条件同时考虑 LoadQueue、StoreQueue、MLSQ 的空闲空间；重定向后根据队列反馈的取消数量恢复分配指针与计数。

## VirtualMlsQueue {#sec:mlsq-virtual}

### 队列项与分配 {#sec:mlsq-alloc}

VirtualMlsQueue 为每项保存 `allocated`、ROB 索引和准备完成标志 `committed`。分配时设置 `allocated`，记录指令的 ROB 索引，并清除准备完成标志。

`committed` 由 MLSU 的地址准备结果置位，用作 VirtualMlsQueue 的回收条件。ROB 退休由后端提交逻辑控制，矩阵外部访问完成由 CUTE 跟踪。

### 准备完成与回收 {#sec:mlsq-reclaim}

MLSU s3 将指令的 `mlsqIdx`、地址准备状态和重发原因送回队列。当请求不需要重发且 `updateAddrValid` 有效时，对应项置为准备完成。

队列从队首查找连续已准备完成的项，每次最多回收 `CommitWidth` 项，并在第一个未完成项处停止推进。回收数量和队首指针反馈给 LSQ 分配控制器及 MlsQueueReplay。

### 重定向恢复 {#sec:mlsq-redirect}

重定向按每项保存的 ROB 索引确定取消范围，并清除受影响项的 `allocated`。取消数量经过寄存后用于回退分配指针；恢复逻辑同时计入受重定向影响的新分配项，并根据队首回收后的指针确定分配指针的下界。

## MlsQueueReplay {#sec:mlsq-replay}

### 重发原因与保存信息 {#sec:mlsq-reasons}

当前 `MlsReplayCauses` 只定义 `C_TM`，表示 TLB 缺失。重发队列使用 FreeList 分配空项，并保存以下信息：

- 原指令及 ROB、MLSQ 索引。
- 起始虚拟地址、行步长和两项矩阵规模。
- TLB hint 标识、缺失原因和 `tlbWaitRob` 等待标志。
- `allocated`、`scheduled` 和 `blocking` 状态。

首次发生 TLB 缺失时分配一个重发项；再次重发仍缺失时更新原项，不重复分配。

### 重发唤醒 {#sec:mlsq-wakeup}

`tlbWaitRob=0` 时，`C_TM` 项等待匹配的 TLB hint 或 `replay_all`。hint 路径已满或入队同拍已唤醒时，该项可以重新参与选择。

`tlbWaitRob=1` 时，入队项置 blocking，唤醒条件改为 `!isAfter(robIdx, robDeqPtr)`。此时即使收到匹配的 hint，也要等到 ROB 队首推进到该指令。重发再次缺失时重新记录等待条件。

### 选择与重发流水线 {#sec:mlsq-select}

可以重发的项必须已分配、尚未被调度且未阻塞。选择逻辑优先考虑靠近 VirtualMlsQueue 队首的就绪项，否则按入队年龄选择。

重发分为三级：选择队列项，读取保存的虚拟地址与指令信息，将请求送回 MLSU。选中项设置 `scheduled`，在该次执行结果返回前保持已调度状态。输出请求经 MLSU 仲裁并完成 valid/ready 握手后进入 s0，背压期间保留在重发流水线末级。

连续重发受冷却计数控制。一次重发的等待时间取决于 TLB hint 或 ROB 队首推进、就绪项选择、冷却计数及 MLSU 握手。

### 释放与取消 {#sec:mlsq-cancel}

重发结果不再需要重发，或产生非 TLB 缺失的异常时，释放对应的重发项。若仍需重发，则清除 `scheduled` 并更新阻塞和 hint 信息。重定向也会按 ROB 索引释放受影响的项。

MLSQ 管理地址准备和 TLB 缺失重发，未实现矩阵访存的 RAW / RAR 违例检查。矩阵数据的缓存事务由 CUTE 与二级缓存处理，任务完成通过矩阵同步机制通知控制核。

## 对应实现 {#sec:mlsq-sources}

- [MlsQueue.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/mem/lsqueue/MlsQueue.scala)
- [VirtualMlsQueue.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/mem/lsqueue/VirtualMlsQueue.scala)
- [MlsQueueReplay.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/mem/lsqueue/MlsQueueReplay.scala)
- [LSQWrapper.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/mem/lsqueue/LSQWrapper.scala)

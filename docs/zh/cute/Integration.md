# 访存接口与系统集成 {#sec:cute-integration}

## 接口列表 {#sec:cute-interfaces}

CUTE 的控制入口与矩阵数据访问分别连接控制核和 HBL2。控制核决定何时将矩阵命令交给 CUTE；CUTE 内部的 TaskController 决定各命令的数据操作何时开始和完成。存储一致性由实际接入的缓存系统处理，LocalMMU 只负责 CUTE 内部访问流组织。

Table: CUTE 顶层和适配接口 {#tbl:cute-integration-io}

| 接口 | 方向和握手 | 功能 | 默认配置 |
| --- | --- | --- | --- |
| `ctrl2top.amuCtrl` | 控制核→CUTE，Decoupled | 异步矩阵命令及操作数 | 1 路 |
| `ctrl2top.mrelease` | CUTE→控制核，Decoupled | J 位同步寄存器完成向量 | 32 bit |
| `mmu2llc.Request` | CUTE→Cute2TL，P 路 Decoupled | 地址、读写类型、8D bit 写数据、D bit 掩码、64 bit SourceID 和矩阵属性 | 8 路，512 bit 数据 |
| `mmu2llc.Response` | Cute2TL→CUTE，P 路 Decoupled | 64 bit SourceID、8D bit 数据和一致性属性 | 8 路，512 bit 数据 |
| `Cute2TL.node` | P 个独立 TileLink client | 64 B Get/PutFullData 请求与普通应答 | 8 个 |
| `Cute2TL.matrix_data_in` | HBL2→Cute2TL，P 路 Decoupled | 每路 512 bit 矩阵读数据和 64 bit source | 8 路 |
| `perf` | CUTE→控制核 | 9 个后端事件和 12 个访存事件，顶层打一拍 | 21 项 |
| `matrixPrefetch` | 可选，CUTE→HBL2 | 传递描述符和任务状态 | 开启 |

符号见[配置空间](Configuration.md)。XSTile 将 B 个缓存返回口接至 P 个矩阵输入。`B≤P` 时一一相连，多出的输入置无效。`B>P` 时每 `B/P` 个连续返回口共用一个仲裁器。因而同钟下矩阵数据接口每拍最多传输 `64×min(B,P)` B（默认 512 B），实际受缓存、仲裁及反压限制。

默认 legacy 模块各使用内部请求口 0。参数化模块可同时提交多路候选请求，通道配置见 [@sec:cute-parameterized-loader] [矩阵加载与存储](MemoryLoader.md#sec:cute-parameterized-loader)。

## LocalMMU 请求仲裁 {#sec:cute-localmmu}

`CollisionAwareLocalMMUScheduler` 按以下优先级考察八类请求。

```text
AL0 > TL0 > SL0 > TL1 > SL1 > AS0 > TS0 > SS0
```

请求 lane 表示发起端口，`physicalInput` 由地址选择的 L2 bank 决定，`returnBank` 从原始标识提取，表示返回路由的目的 bank。三者可以不同。调度器先处理候选间的端口冲突。对需要检查返回路由的访问流，同一物理输入只选一路，再检查 Omega 网络路径是否冲突，将通过的候选映射回请求 lane。

只有请求握手才移交事务并占用分配式标识。阻塞期间，组合仲裁结果和候选标识可以变化。返回端仍通过 ready 对实际发生的竞争施加反压。

控制核 MLSU 将翻译后的物理基地址写入命令的 `baseAddr`。loader 在该地址上叠加行 stride 和 beat 偏移，LocalMMU 将生成的请求地址直接交给下游。上游配置中命名为 `BaseVaddr` 的字段也保存这条命令提供的地址；CUTE 内部没有 TLB 或 PTW，后续各行和 beat 访问需要落在系统提供的有效物理地址范围内。

## 事务标识 {#sec:cute-transaction}

### 来源标签 {#sec:cute-source-tag}

LocalMMU 用 SourceID 的低三位区分访问流，高位保存该流的原始事务标识：

```text
encodedSourceId = (origId << 3) | sourceTag
```

Table: LocalMMU 来源标签 {#tbl:cute-source-tags}

| 访问流 | sourceTag |
| --- | --- |
| TL0 | 0 |
| TL1 | 1 |
| AL0 | 2 |
| AS0 | 3 |
| SL0 | 4 |
| SL1 | 5 |
| TS0 | 6 |
| SS0 | 7 |

来源标签由实际发出请求的单元决定。例如同一条 LoadB 选择 TL0 或 TL1 时，标签分别为 0 或 1。返回时先按低三位分流，再恢复模块内部标识。

### 分配式与自编码式标识 {#sec:cute-source-id}

legacy AL0、AS0 置位 `UseAllocatedSourceID`，共用 `LLCSourceMaxNum` 项 busy 表（默认 64 项）。每周期至多分配一个编号，优先选择最高的空闲项，同时记录来源。`origId[60]` 标记分配式编号，附加来源标签后对应 `AmeIndex[63]`。应答握手时回收编号。

TR、缩放因子和参数化 ACC 通路自行编码原始标识。加载可携带行、beat 和写入位置等信息，存储用编号匹配写应答。两种标识均通过 `AmeIndex` 传输。

## Cute2TL 请求转换 {#sec:cute-tilelink}

Cute2TL 为 P 个通道（默认 8 个）分别创建一个 `TLClientNode`，各 client 的 TileLink `source` 范围为 `IdRange(0,1)`，请求 source 固定为 0。CUTE 内部允许区分多个在途请求所需的真实 64 bit 标识由 TileLink user 字段 `AmeIndex` 携带。

每条读请求转换为一个 64 B Get，每条写请求转换为一个 64 B PutFullData。写掩码必须全一，适配器对此有断言。MatrixReg 的部分字节更新在 loader 内部完成；外部写接口覆盖整条 64 B 数据。

Table: TileLink 矩阵扩展字段 {#tbl:cute-tl-fields}

| 字段 | 生成规则和用途 |
| --- | --- |
| `AmeIndex` | 保存完整 `RequestSourceID`，由返回路径带回以恢复原事务 |
| `MatrixKey` | C read 为二进制 `11`；其它矩阵请求，包括 C store，为 `01` |
| `ReqSource` | 分别标记 `MatrixRead` 或 `MatrixWrite`，用于缓存请求来源统计 |
| `MatrixPrefetchTag` | 默认启用，按有效位、访问流和任务号关联需求访问与预取描述符 |

`MatrixIsAcc && !RequestType_isWrite` 选择 C read 的 `11` 编码，C store 使用 `01`。`MatrixPrefetchTag` 随请求进入缓存，`MatrixTraceTag` 留在 Cute2TL 的调试记录中用于关联任务。

## 数据返回与应答合并 {#sec:cute-responses}

矩阵读数据由 HBL2 的独立 `matrix_data_in` 返回，包含 512 bit data 和 64 bit source。TileLink D 通道提供普通应答以及 `AmeIndex`。Cute2TL 在每个通道将这两路合并为内部 `MMUResponseIO`。

若本周期存在矩阵数据，优先选择该路 source 和数据；TL-D 的 ready 拉低。如果没有矩阵数据，则选择 TL-D 的 `AmeIndex` 作为响应标识。内部响应 ready 同时反压被选中的路径。C store 的 ACK 只需要标识，不消费矩阵读数据。

Cute2TL 的 `ReseponseData` 直接连接 `matrix_data_in.data`，TL-D 提供应答标识，因此 HBL2 需要按矩阵扩展协议返回读数据。缓存侧的请求、返回 Hint 配对及数据组织见 [二级缓存](../cache/l2cache/CoupledL2.md) 的 XSAI 集成部分。

例如，TL1 发出普通 A 加载时，将目标坐标等信息编码到原始标识中，LocalMMU 附加标签 1。HBL2 返回数据和标识，Cute2TL 合并响应，LocalMMU 将其送回 TL1。TL1 按返回坐标将数据分发至 TR，待全部有效片段写入才报告完成。

## 地址、一致性和异常边界 {#sec:cute-address-boundary}

Cute2TL 的全部请求进入同一组 TileLink client，`RequestConherent` 不参与总线选择。返回一致性属性固定为 true，noncoherent SourceID 接口的 valid 固定为 false；缓存一致性行为由 HBL2 处理。

地址翻译阶段的异常由控制核处理。内部响应携带数据、SourceID 和一致性属性。Cute2TL 未将 TileLink `denied`、`corrupt` 转换为矩阵指令精确异常。存储单元依据写应答回收在途状态。

默认外部读写均以 64 B 为单位。各类存储对于连续维和步长的要求见 [@sec:cute-store-boundary] [存储边界](MemoryLoader.md#sec:cute-store-boundary)。

## 加速器时钟域 {#sec:cute-clocks}

默认 CUTE 与控制核同钟。`--enable-accelerator-cdc` 选择独立的 `acceleratorClock`，在该域生成复位。`--disable-accelerator-cdc` 恢复同钟连接。命令、Release 返回、每路矩阵读数据和 TileLink 分别使用 `cdc.command`、`completion`、`matrixData`、`tileLink` 指定的异步队列或桥，深度默认依次为 4、4、2、8。

性能事件按项累计为 24 bit 增量。异步队列阻塞时，发送端保持待发包，同时另行累计新事件。控制核每拍每项最多输出 63，余数留待后续周期。因而控制核收到事件的周期与加速器发生事件的周期可不同。

`matrixPrefetch` 控制信号在 XSTile 中仍直接连接到 L2。上述异步队列未覆盖这组信号，独立时钟与矩阵预取同时启用时须另行核对跨域条件。

## 同步与忙闲 {#sec:cute-sync}

控制核在 ROB 提交后向 `amuCtrl` 交付命令，CUTE 在数据操作结束后完成任务，并按窗口顺序退休。Release 在更老 Store 的 ACK 收齐后向控制核发送完成向量，Fence 据此更新同步计数器；此时无关 Load/Compute 可以继续运行。`macquire` 等待计数器达到目标值，`mfence` 则请求标量 SBuffer 排空并等待 `sbIsEmpty`，两者分别处理矩阵任务完成和标量存储排序。详见 [@sec:matrix-sync] [矩阵同步](../backend/FunctionUnit/IntFunctionUnit.md#sec:matrix-sync)。

Cute2TL 的 `idle` 固定为 true，其值独立于任务和在途访问状态。TaskController 的资源占用事件反映各执行模块状态；软件同步使用 Release 和控制核同步寄存器协议，具体语义见 [@sec:cute-release] [Release](TaskController.md#sec:cute-release)。

## 实现对应 {#sec:cute-integration-sources}

[LocalMMU.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/LocalMMU.scala) · [CollisionAwareLocalMMUScheduler.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CollisionAwareLocalMMUScheduler.scala) · [CUTE2YGJK.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTE2YGJK.scala) · [CUTEParameters.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTEParameters.scala) · [CUTETOP.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala) · [XSTile.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/XSTile.scala) · [CuteAsyncCrossing.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/cutewrapper/CuteAsyncCrossing.scala)

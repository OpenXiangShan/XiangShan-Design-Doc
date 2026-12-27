# 矩阵加载与存储 MemoryLoader {#sec:cute-loader}

## 设计规格 {#sec:cute-loader-spec}

MemoryLoader 在外部存储系统与[矩阵寄存器](MatrixReg.md)之间搬运数据。以下沿用[配置空间](Configuration.md)的记号，外部每拍 D 字节（接入 HBL2 时为 64 B）。加载按掩码更新有效部分，存储发送全掩码的 PutFullData。

## 总体设计 {#sec:cute-loader-design}

![矩阵数据的加载、重排和存储](./figure/cute-loaders.svg){#fig:cute-loaders}

[@fig:cute-loaders] 中，TL0、TL1 均可加载普通或转置的 A、B。SL0、SL1 加载缩放因子。AL0 加载 ACC。TS0、SS0、AS0 分别将 TR、缩放因子、ACC 写回内存。TaskController 优先选用空闲的 TL0、SL0。

执行单元在任务握手时锁存配置。加载请求已发完时，可能还有响应在途或等待写入寄存器。存储的最后一个请求发出后，还须收齐写应答。各执行单元通过完成握手释放任务资源，依赖和访存次序见[任务控制](TaskController.md)。

## TR 加载 {#sec:cute-tr-load}

### 地址生成 {#sec:cute-tr-address}

普通 A、B 的内存形状分别为 M×K、N×K，转置时为 K×M、K×N。设 r 为内存行号，b 为行内 beat 号，L 为连续维的元素数，w 为元素位宽。基址和步长的单位均为字节。指令字段与源布局的关系见 [MLSU](../memblock/LSU/MLSU.md#tbl:MLSU-source-layout)。

```text
rowBytes = ceil(L * w / 8)
beats    = ceil(rowBytes / D)
address  = base + r * stride + b * D
```

legacy 实现只使用一个请求口。每组最多 P 行（默认 8 行），先遍历同一 beat 的各行，再推进 beat，最后切换行组。每次读取完整一拍，尾部同样需要可读空间。行数或 beat 数为零时直接完成。

### 响应与填充 {#sec:cute-tr-fill}

单通道请求将寄存器坐标、末拍标志和异或交换控制编码在 SourceID 中。返回时按标识恢复位置。内存中第 r 行的第 c 个元素普通加载到 TR 的 `(r,c)`，转置加载到 `(c,r)`。两种方式共用按行分发的写入通路。

尾拍掩码以半字节为单位生成。例如 e4 一行 65 个元素占 33 B，最后一个字节只写低半字节。未覆盖的位置保留原值。剩余行传输次数从 `rows × beats` 开始，每周期减去 `lines.fire` 的个数，最后一次寄存器写入后进入完成状态。

## 缩放因子加载与存储 {#sec:cute-scale-transfer}

每个因子占 1 B，普通布局逐行存放各组因子，转置布局逐组存放各行因子。`ScaleWalk` 保存外层坐标和行内偏移，按行尾、内存缓存行边界和寄存器片段边界中最近的一处切分。SL 按对齐的缓存行读取，再按偏移选出有效字节。

普通布局下，基址对齐且 stride 等于每行因子数时，连续短行可共用一拍。每行用满 S 个因子且 `0<S<D` 时，每拍最多合并 `D/S` 行（默认 64/8=8 行）。SS0 收集片段，在整拍凑齐或到达任务末尾时发出写请求。下游阻塞时暂存已发起的同步读返回。

## ACC 加载与存储 {#sec:cute-acc-transfer}

### 加载 {#sec:cute-acc-load}

AL0 按 e32 加载，基址及多行的 stride 按 D 字节 对齐（默认 64 B）。每个响应包含 `D/4` 个元素，分成 `D/(4P)` 份（默认 16 个元素、2 份）。普通加载沿块列分配，转置加载沿块行分配，每次最多写两份。

源坐标 `(r,c)` 转置后 `bank=c%P`、`lane=r%P`，块坐标为 `(floor(c/P),floor(r/P))`（默认 P=8）。经奇偶地址映射后，两个槽可以同拍写入不同的 SRAM。末拍按有效元素产生字节掩码，未写入的 lane 保持原值。

### 存储 {#sec:cute-acc-store}

legacy 和参数化 AS0 共用 `driveAccStore`。普通存储拼接同一 bank 的 `D/(4P)` 个相邻块字（默认 2 个）。转置存储从各 bank 取同一 lane，按列拼成 D 字节（默认 64 B）。读前检查输出队列空间，读返回入队后由发送游标生成写地址。已发送数和已应答数分别按请求、应答握手累加。

令 `z=D/(4P)`，每次授权每个 bank 可读 `min(2,z)` 个块字。每拍数据需 `ceil(z/2)` 次读授权，默认 1 次。P=4、D=64 B 时需 2 次，前一次读回的半拍数据暂存至后一半返回。

### 存储边界 {#sec:cute-store-boundary}

下表按转置选择后的内存行描述。非空存储的基址须按 D 字节 对齐（默认 64 B）。多行按整拍步长存放时，stride 也须按 D 字节 对齐，行间不能重叠。

Table: 矩阵存储条件 {#tbl:cute-store-limits}

| 单元 | 连续维与步长 | 默认配置 | 空任务 |
| --- | --- | --- | --- |
| TS0 | 行元素数为 `8D/w` 的整数倍 | e4、e8、e16、e32 分别为 128、64、32、16 的整数倍 | 直接完成 |
| AS0 | 普通布局 N、转置布局 M 为 `D/4` 的整数倍 | 16 个 e32 元素的整数倍 | 触发断言 |
| SS0 普通 | 紧凑布局 stride 等于行字节数，或按 D 字节 对齐分行 | 紧凑或按 64 B 对齐 | 直接完成 |
| SS0 转置 | 行字节数和 stride 均为 D 的整数倍 | 64 B 的整数倍 | 直接完成 |

TS0、AS0 不支持尾部部分写。普通 SS0 对紧凑布局的最后一拍或分行布局中各行的剩余字节补零，目的缓冲区须为完整写入留出空间。例如 9 行、每行 8 个因子，stride 为 8 B 时写两条缓存行，第二条的高 56 B 为零。这些存储条件由 CUTE 检查，违反断言的访问不产生 MLSU 精确异常。

## 寄存器清零 {#sec:cute-zero}

ZeroTr 令 TL 和配套 SL 在内部生成零数据，待两者均完成后释放任务。ZeroAcc 通过 AL0 清零整个 ACC。清零覆盖寄存器的全部容量，无须访问 HBL2。

## 参数化 loader {#sec:cute-parameterized-loader}

`LoaderBridgeChannelConfig` 依次指定 TL0、TL1、AL0、TS0、AS0。`L` 选择 legacy，数字 1、2、4、8 选择参数化实现，通道数须整除 `Matrix_MN`。AL0 和 AS0 须同时选择 legacy 或同时选择参数化实现，后者的通道数可不同。SL0、SL1、SS0 使用固定的单通道实现。

Table: 参数化访存通路 {#tbl:cute-parameterized-loaders}

| 通路 | 请求和返回 | 参数化路径的深度或模式默认值 |
| --- | --- | --- |
| TL0、TL1 | 各有 P 个独立行游标，P 个 `TrLoadResponseFifoDepth` 深的返回 FIFO，写入同一物理 bank 时仲裁 | 各 8 个 FIFO，深度 2 |
| AL0 | P 个 bank 各自保存请求进度，数据与元数据队列深度为 `AccLoader0FillQueueDepth`，支持转置 | 8 个 bank，深度 2 |
| TS0 | 按配置宽度发出 TR 写请求，接收 P 路 ACK | 8 路 ACK |
| AS0 | 普通存储按 bank 独立推进，转置存储联合取数，`AccStorer0DirectAckCountMode` 控制应答路径 | 直接累计各路 ACK |

`ResponseChannelBridge` 按标识选择返回目的，经过 Omega 网络进入每个 bank 的队列，深度为 `ResponseBridgeQueueDepth`（默认 8）。路径竞争和队列满都会产生反压。请求仲裁与返回标识见[访存接口与系统集成](Integration.md)。

## 实现对应 {#sec:cute-loader-sources}

[TrMemoryLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TrMemoryLS.scala) · [ScaleMemoryLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/ScaleMemoryLS.scala) · [AccMemoryLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/AccMemoryLS.scala) · [MultiChannelTrMLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/MultiChannelTrMLS.scala) · [MultiChannelAccMLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/MultiChannelAccMLS.scala) · [ResponseChannelBridge.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/ResponseChannelBridge.scala)

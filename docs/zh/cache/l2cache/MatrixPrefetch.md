# 矩阵引导预取 {#sec:matrix-prefetch}

`CuteProfile.prefetch` 选择矩阵预取策略。控制核配置据此将 `MatrixPrefetchParameters` 加入 L2 预取源，再由实际来源派生 CUTE 的 `EnableMatrixPrefetch`。联合约束见[配置空间](../../cute/Configuration.md)。

Table: 矩阵预取配置 {#tbl:matrix-prefetch-config}

| 配置 | 矩阵引导预取 | 其他预取来源 |
| --- | --- | --- |
| DefaultMatrixConfig | 开启 | 保留 |
| DefaultMatrixNoPrefetchConfig | 关闭 | 保留 |
| DefaultMatrixOnlyPrefetchConfig | 开启 | 移除 |

## 控制接口 {#sec:matrix-prefetch-control}

CUTE 通过 `MatrixPrefetchControl` 传递任务信息。L2 预取器用 16 项描述符表跟踪加载任务。描述符包含任务号、流、基址、步长、行数、行内 beat 数、有效行字节数、分组宽度和转置属性。缩放因子加载不分配描述符。

令连续维有 l 个 w bit 元素，`rowBytes=ceil(lw/8)`，`innerCount=ceil(rowBytes/64)`。转置 LoadA 的 `groupWidth` 取 R 的字节数（默认 32），普通 LoadA 及 LoadB、LoadC 取 P（默认 8）。描述符表深度固定为 16，即使 CUTE 的发射窗口 W 取 4 或 8 也不缩小。

Table: 矩阵预取控制事件 {#tbl:matrix-prefetch-control}

| 事件 | 产生条件与用途 |
| --- | --- |
| `allocate` | LoadA、LoadB、LoadC 入窗，登记描述符 |
| `activate` | 加载发射，标记对应任务已开始 |
| `retire` | 加载退休，释放描述符 |
| `compute` | 计算发射及占用期间提供 16 bit 任务序号 |
| `cStoreStart`、`cStoreEnd` | 标记 AS0 的发射和完成 |

## 地址生成与调度 {#sec:matrix-prefetch-scheduling}

地址生成器按组、行和缓存行遍历描述符覆盖的地址。未对齐的起始地址向下取整到缓存行边界，按每行的有效范围判断末行地址。预取请求以只读 Hint 送往对应 Slice，数据由后续需求 Get 取得。

默认开启 `enableAOnCompute`、`enableAEarly` 和 `selectReadyBank`。预取器从未激活的 A 加载中排除当拍激活或退休的任务，按年龄仅保留最老的两个。已经遍历完的任务仍占用名次。从地址有效且目标 bank 可接收的候选中优先选择最老者，每拍至多发出一条，无须等待计算开始。

关闭 `enableAEarly` 后，A 加载须比 `compute.valid` 指示的计算任务年轻。关闭 `enableAOnCompute` 后，改在 ACC 存储期间预取下一行 A。由 A 触发 B、由 B 触发 C 的两种策略默认关闭。

## 队列与需求取消 {#sec:matrix-prefetch-queue}

每个 bank 的矩阵预取 FIFO 深度为 `inflightEntries`（默认 32），共 `B × inflightEntries` 项（默认 256 项）。空时可直通，满时反压生成器。传统来源使用 `OverwriteQueue`。两路出队请求轮询仲裁后送至 SinkA。

需求取消默认开启。需求访问在 `train.fire` 时携带 20 bit 标签，由 1 bit 有效位、3 bit 流和 16 bit 任务号组成。只有标签有效且与 `targetTag`、缓存行 tag 和 set 均匹配时才取消。非队头项先标记，到达队头后回收。legacy TL 转置加载和参数化 TL 加载的标签为零，不能触发该匹配。

## 实现对应 {#sec:matrix-prefetch-sources}

[TaskController.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TaskController.scala) · [Prefetcher.scala](https://github.com/OpenXiangShan/XSAICache/blob/fdd005d96ddbc031c8a9f0d525021428a9a77f93/src/main/scala/coupledL2/prefetch/Prefetcher.scala) · [MatrixPrefetcher.scala](https://github.com/OpenXiangShan/XSAICache/blob/fdd005d96ddbc031c8a9f0d525021428a9a77f93/src/main/scala/coupledL2/prefetch/MatrixPrefetcher.scala) · [MatrixPrefetchQueue.scala](https://github.com/OpenXiangShan/XSAICache/blob/fdd005d96ddbc031c8a9f0d525021428a9a77f93/src/main/scala/coupledL2/prefetch/MatrixPrefetchQueue.scala)

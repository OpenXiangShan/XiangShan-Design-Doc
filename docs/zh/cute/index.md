# CUTE 矩阵计算单元 {#sec:cute}

## 术语说明 {#sec:cute-terms}

Table: CUTE 术语说明 {#tbl:cute-terms}

| 术语 | 描述 |
| --- | --- |
| CUTE | 接收控制核异步矩阵命令、执行矩阵加载、乘加和存储的计算单元 |
| TaskController | 矩阵任务的译码、依赖维护、发射和退休模块 |
| MatrixReg | 保存 A/B 数据的 TR、同编号的缩放因子寄存器和保存 C 的 ACC |
| TL、SL、AL | 分别为 TR、缩放因子和 ACC 的加载单元，相应的存储单元为 TS、SS、AS |
| DataController | MatrixReg 与计算阵列之间的供数、取数和地址控制模块；分别记为 ADC、BDC、CDC |
| MTE | MatrixTE，由多个归约乘加单元 FReducePE 构成的计算阵列 |
| 归约块 | 一次向每个 PE 提供的 A、B 向量，各 R 字节（默认 32 B）；其元素数由数据类型决定 |
| 任务完成 | 对应 MemoryLoader 或 DataController 的完成握手，或调度器内的 Release/NopLike 完成 |
| 任务退休 | TaskController 从发射窗口头释放已完成的任务；与控制核 ROB 提交分别维护 |

## 功能 {#sec:cute-function}

CUTE 在控制核之外执行矩阵数据搬运和矩阵乘加。控制核通过 `AmuCtrlIO` 下发已经确定操作数、矩阵寄存器编号、形状和数据类型的命令；CUTE 维护这些命令之间的矩阵寄存器依赖，将就绪任务发往不同执行模块。矩阵数据留在 CUTE 的 MatrixReg 中，计算输入和输出不经过控制核的标量寄存器堆。

`C ← C + A × Bᵀ` 从四个 TR 中选择两个源，从四个 ACC 中选择一个读写目的。两个源可以使用同一 TR。块缩放运算按 TR 编号读取相应的缩放因子。寄存器的组织和端口见[矩阵寄存器](MatrixReg.md)。

TaskController 允许没有依赖且执行资源不同的任务重叠执行。对同一个矩阵寄存器的读写按任务年龄建立依赖；A、B 操作数被计算阵列读完后，可以提前允许后续加载覆盖，从而使下一批操作数加载与前一批计算流水线排空重叠。

## 总体设计 {#sec:cute-design}

![CUTE 模块及控制、数据通路](./figure/cute-overview.svg){#fig:cute-overview}

[@fig:cute-overview] 中，TaskController 将已提交命令分配给各执行资源。加载和存储单元经 LocalMMU 和 Cute2TL 访问 HBL2。ADC、BDC 沿归约维读取向量和缩放因子，CDC 提供 C 块并将结果 D 写回 ACC。

Table: CUTE 子模块列表 {#tbl:cute-submodules}

| 子模块 | 功能 |
| --- | --- |
| TaskController | 命令缓冲、发射窗口、矩阵寄存器依赖、执行资源占用、完成汇合和按序退休 |
| TrXorArray | TR 的单口 SRAM 阵列，按半字节掩码写入 |
| ScaleMatrixReg | 每个 TR 对应一组缩放因子，按字节写入 |
| AccMatrixReg | ACC 按块行、块列的奇偶性选择物理 SRAM |
| TL0、TL1、TS0 | 两个对称的 TR 加载单元和一个 TR 存储单元 |
| SL0、SL1、SS0 | 两个缩放因子加载单元和一个存储单元 |
| AccMemoryWrapper | AL0 加载或清零 ACC，AS0 存储 ACC |
| ADataController、BDataController | 根据块坐标取数，保存复用或受反压的操作数 |
| CDataController | 生成遍历坐标，控制 ACC 读改写和在途块数 |
| MatrixTE/FReducePE | P×P 个 PE（默认 8×8），同一行广播 A、同一列广播 B，每个 PE 计算一组向量点积加 C |
| LocalMMU | 各访问流仲裁、事务标识分配和来源标签编码、响应分流 |
| Cute2TL | 将内部访存请求转换为 TileLink 请求，并合并矩阵数据返回与普通应答 |

LocalMMU 将请求地址直接送往 Cute2TL，负责请求仲裁和事务标识管理。命令基地址由控制核 MLSU 翻译后提供，loader 据此生成各行请求地址。Cute2TL 的矩阵读数据使用独立的 `matrix_data_in` 通道，请求标识通过 HBL2 扩展字段传递。接口细节见 [访存接口与系统集成](Integration.md)。

## 配置参数 {#sec:cute-parameters}

下文用 H、T 表示寄存器规模，用 P、R 表示计算阵列规模，用 D 表示外部每拍字节数。各表的默认值和框图中的实例规模取 `DefaultMatrixConfig`。独立 IP 的配置入口、联合限制和派生过程见[配置空间](Configuration.md)。

Table: CUTE 主要参数与资源 {#tbl:cute-default-params}

| 参数或资源 | 整核取值或表达式 | 默认值 | 含义 |
| --- | --- | --- | --- |
| H | 128, 256 | 128 | TR 行数和 ACC 边长 |
| T | 64, 128 B | 64 B | TR 行宽 |
| P | 4, 8 | 8 | PE 阵列边长和逻辑访存端口数 |
| R | 32, 64 B | 32 B | 每个 PE 的单侧归约宽度 |
| D | 64 B | 64 B | XSAI 的矩阵传输粒度 |
| TR | 4 × HT B | 4 × 8 KiB | A、B 共享 |
| Scale | 4 × HS B | 4 × 1 KiB | S 由已启用的缩放格式决定 |
| ACC | 4 × 4H² B | 4 × 64 KiB | 每元素 32 bit |

Table: 整核矩阵配置 {#tbl:cute-profiles}

| 配置 | PE 阵列 | L2 bank 数 | TL0 / TL1 / AL0 / TS0 / AS0 | 矩阵预取 |
| --- | --- | --- | --- | --- |
| DefaultMatrixConfig | 8×8 | 8 | L / L / L / L / L | 开启 |
| DefaultMatrixOnlyPrefetchConfig | 8×8 | 8 | L / L / L / L / L | 仅矩阵 |
| DefaultMatrixNoPrefetchConfig | 8×8 | 8 | L / L / L / L / L | 关闭 |
| DefaultMatrixMediumBandWidthConfig | 8×8 | 8 | L / L / 2 / L / 8 | 关闭 |
| DefaultMatrixFullBandWidthConfig | 8×8 | 8 | 8 / 8 / 8 / 8 / 8 | 关闭 |
| MinimalMatrixConfig、TinyMatrixConfig | 4×4 | 2 | L / L / L / L / L | 关闭 |

表中各预设均取 H=128、T=64 B、R=32 B。L 表示 legacy，数字表示参数化通道数。Minimal 和 Tiny 均采用 512 KiB L2，保留两种同格式 FP8 和 BF16 乘加，Minimal 另支持 INT8/UINT8。二者均不生成缩放因子阵列。通道约束见[矩阵加载与存储](MemoryLoader.md)。

`FpgaDiffDefaultMatrixConfig`、`FpgaDiffMinimalMatrixConfig` 和 `FpgaDiffTinyMatrixConfig` 分别沿用 Default、Minimal 和 Tiny 的阵列、精度、访存和预取配置，另行开启 FPGA 差分接口。

## 支持的精度与峰值算力 {#sec:cute-types}

以下十组对应 `MatrixIsaParams` 中的布尔开关，默认全部启用。`FpeOp` 是 PE 内部的十六进制编码。整数编码按有符号×有符号、有符号×无符号、无符号×有符号、无符号×无符号排列。G 表示一侧每个因子覆盖的元素数。

Table: 矩阵乘加精度与单阵列算力 {#tbl:cute-default-types}

| A、B → C、D | 配置开关 | FpeOp | G | (每 PE 元素数 L, K 上限) | 默认 (L, Kmax) | MAC/拍 | 默认 MAC/拍 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| INT4, UINT4 → INT32 | `enableInt4Int32` | 04–07 | — | (2R, 2T) | (64, 128) | 2P²R | 4096 |
| INT8, UINT8 → INT32 | `enableInt8Int32` | 00–03 | — | (R, T) | (32, 64) | P²R | 2048 |
| FP8 E4M3, E5M2 → FP32 | `enableFp8Fp32` | 08, 09 | — | (R, T) | (32, 64) | P²R | 2048 |
| FP16 → FP32 | `enableFp16Fp32` | 0c | — | (R/2, T/2) | (16, 32) | P²R/2 | 1024 |
| BF16 → FP32 | `enableBf16Fp32` | 0d | — | (R/2, T/2) | (16, 32) | P²R/2 | 1024 |
| TF32 → FP32 | `enableTf32Fp32` | 0e | — | (R/4, T/4) | (8, 16) | P²R/4 | 512 |
| MXFP8 E4M3, E5M2 → FP32 | `enableMxfp8Fp32` | 18, 19 | 32 | (R, T) | (32, 64) | P²R | 2048 |
| MXFP4 → FP32 | `enableMxfp4Fp32` | 1c | 32 | (2R, 2T) | (64, 128) | 2P²R | 4096 |
| NVFP4 → FP32 | `enableNvfp4Fp32` | 1d | 16 | (2R, 2T) | (64, 128) | 2P²R | 4096 |
| MXINT4 → FP32 | `enableMxint4Fp32` | 1e | 32 | (2R, 2T) | (64, 128) | 2P²R | 4096 |

非缩放整数乘加允许同位宽下四种符号组合。其余各项要求 A、B 格式相同。以 MXINT4 为例，输入为 4 bit 整数，分组缩放后累加到 FP32。配置编码和合法性检查见 [MCfgGen](../backend/CtrlBlock/MCfgGen.md)。

设源元素存储宽度为 w bit，`L=8R/w`，`Kmax=8T/w`。流水线填满、每拍接收一块时，每个 PE 产生一个含 L 对乘数的点积加 C。按一乘一加计两次操作，缩放不另计。单阵列峰值为 `2P²L` 次操作/拍，在 CUTE 时钟为 f GHz 时为 `2P²L × f / 1000` TOPS（浮点为 TFLOPS）。同一阵列上的不同精度互斥，表中算力不能相加。

Table: 各阵列配置的峰值操作数（次/拍） {#tbl:cute-array-peak}

| w | 表达式 | P=4, R=32 | P=4, R=64 | P=8, R=32（默认） | P=8, R=64 |
| --- | --- | --- | --- | --- | --- |
| 4 | 4P²R | 2048 | 4096 | 8192 | 16384 |
| 8 | 2P²R | 1024 | 2048 | 4096 | 8192 |
| 16 | P²R | 512 | 1024 | 2048 | 4096 |
| 32 | P²R/2 | 256 | 512 | 1024 | 2048 |

只查已启用精度对应的行。例如 Tiny 的 BF16 峰值为 512 次/拍。非空任务的有效操作数为 `2MNK`，仅考虑尾块时，阵列利用率为 `MNK / (ceil(M/P) × ceil(N/P) × ceil(K/L) × P²L)`。供数停顿、ACC 冲突和流水线填充、排空还会降低实际吞吐率。

## 形状与访问边界 {#sec:cute-limits}

M、N 上限均为 H（默认 128），按 P×P 块（默认 8×8）向上取整。最后一个归约块按 K 屏蔽输入。任一维为零时直接完成。遍历及写回范围见 [@sec:cute-compute-shape] [计算形状](Compute.md#sec:cute-compute-shape)。

加载的写掩码和乘加的尾块掩码作用于不同位置。存储向 HBL2 发出整行写请求，分块还须满足各类 [@sec:cute-store-boundary] [存储边界](MemoryLoader.md#sec:cute-store-boundary)。

## 章节组织 {#sec:cute-chapters}

- [配置空间](Configuration.md) 给出独立参数、系统约束和派生量。
- [任务控制 TaskController](TaskController.md)：命令入口、依赖掩码、发射、完成和 Release。
- [矩阵寄存器 MatrixReg](MatrixReg.md) 介绍 TR、缩放因子和 ACC 的布局与访问时序。
- [矩阵加载与存储 MemoryLoader](MemoryLoader.md)：普通加载、转置、清零、结果重排和参数化通道。
- [计算数据通路](Compute.md) 介绍控制器遍历、广播阵列和 FPE 流水线。
- [矩阵乘加数值规约](Numerics.md) 定义输入格式、归约精度、舍入点和差分算例。
- [访存接口与系统集成](Integration.md)：请求标识、TileLink 扩展、返回路径和同步边界。
- [性能事件与调试](Performance.md)：硬件事件含义、统计口径和任务追踪。

## 实现对应 {#sec:cute-sources}

本章对应 [XSAI DefaultMatrixConfig](https://github.com/OpenXiangShan/XSAI/blob/1476228a3715/src/main/scala/top/Configs.scala)、[CUTE 参数定义](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTEParameters.scala) 和 [CUTE 顶层连接](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala)。

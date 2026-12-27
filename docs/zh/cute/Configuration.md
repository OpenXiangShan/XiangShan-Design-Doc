# CUTE 配置空间 {#sec:cute-config}

## 配置入口 {#sec:cute-config-input}

生成一个 CUTE 实例，先用 `CuteProfile` 选择寄存器和阵列规模、精度集合、访存通道及控制参数，再由宿主通过 `CuteParamsKey` 提供 `CuteParams`。XSAI 通过 `CuteProfileKey` 为控制核和 CUTE 选择同一份配置。`MatrixCuteConfig.withPrefetch` 确定预取源，`bind` 在每个核上检查配置并绑定 L2、差分和预取接口。

本章默认值指 `DefaultMatrixConfig` 选择的 `CuteProfile.DefaultPrefetch` 及其整核绑定。单独构造 `CuteProfile()` 得到 `H=128, T=64, P=4, R=64`，未选择任何乘加类型或预取源。`CuteParams()` 的外部拍宽为 64 B，L2 bank 数为 4。`CuteProfile.Default` 的几何和精度与整核默认值相同，未选择矩阵预取。

## 寄存器与阵列规模 {#sec:cute-config-geometry}

Table: 几何参数及宿主接口 {#tbl:cute-config-geometry}

| 符号 | 参数 | 独立 IP 构造约束 | 接入 XSAI 后的取值 | 默认值 |
| --- | --- | --- | --- | --- |
| H | `Tensor_MN` | `128 × 2^a` 行 | 128, 256 | 128 |
| T | `Tensor_K` | `64 × 2^b` B | 64, 128 B | 64 B |
| P | `Matrix_MN` | `2^c`，`4 ≤ P ≤ H`，整除 H、D | 4, 8 | 8 |
| R | `ReduceWidthByte` | 32, 64 B，整除 T | 32, 64 B | 32 B |
| D | `outsideDataWidth / 8` | 32, 64 B，`R ≤ D ≤ T` | 64 B | 64 B |
| B | `L2NBanks` | 正的 2 的幂，地址选 bank 要求 `B ≤ 8` | 1, 2, 4, 8 | 8 |

a、b、c 为非负整数。独立使用完整命令、乘加和访存通路时，还须检查以下条件。取值范围根据生成器和数据通路推导，表中的构造约束单独使用时不足以保证完整功能。

1. `Mtilex` 宽 9 bit。整寄存器访问须表示 H 行以及 e4 的 2T 个元素，即 `H ≤ 511` 且 `2T ≤ 511`。即使关闭 INT4 乘加仍有 e4 搬运。令 `U=H/P`、`Q=T/R`，转置标签要求 `UQ > 2`。默认 U=16、Q=2。
2. ACC 每拍分为 `D/(4P)` 个字，须为正整数。参数化 TL 的写路由器接收 P 路输入，仅支持 1、2、4、8 路。要能任意选用两类 loader，取 `P ∈ {4,8}`。独立 IP 的 `(D,R)` 可取 `(32,32)、(64,32)、(64,64)`。`Cute2TL` 的矩阵返回固定为 512 bit，接入时只保留后两组。
3. 只使用 legacy TL 时，独立 IP 在 `D=64` 下还可满足 `P=16` 的 ACC 字宽条件。该组合不能使用参数化 TL，也不能通过 `validateForCore`。旧预设名中的算力、容量和单模块可接受的参数均不能用作整核支持依据。
4. LocalMMU 从地址 bit 6 起取 `log₂B` 位，B=1 时恒为 0。调度器的物理输入号只有 `log₂P` 位。`B>P` 时多个 bank 共用调度编号，返回侧还需仲裁。`B<P` 时回数端口有空闲。独立 IP 采用 32 B 拍宽时，地址选 bank 的起始位仍为 6。

因此对需完整搬运且可切换 loader 的实例，H、T、P 各有两个取值，独立 IP 有 `2×2×2×3=24` 种几何组合，整核有 16 种。这里未计入 B、精度和通道等选项，也未表示所有组合均经过整核仿真。

## 精度选择与派生量 {#sec:cute-config-derived}

`isa` 从 [@sec:cute-types] [精度表](index.md#sec:cute-types) 按组选择。整核的 10 个开关可独立选择。乘加至少启用一组，因而有 `2^10−1=1023` 种非空选择，默认启用全部 18 个操作码。`fpeOps=None` 时由开关生成操作码集合。独立 PE 可用 `Some(set)` 直接选取操作码，接入控制核时显式集合必须等于开关展开的完整集合。`enableFp8Fp16`、`enableFp8Bf16` 和 `enableFp16Fp16` 均须为 false。`MatrixTE` 固定 `ResultWidthByte=4`。MXFP6 的内部编号 1a、1b 没有对应的整核精度选择。

给定 H、T、P、R 和 `isa` 即可确定寄存器容量、各精度的峰值算力和归约边界。TR、ACC 各固定为 4 个。每个 TR 是否配有缩放因子寄存器及其容量由 `isa` 和 T 确定。D、B 和通道数影响供数带宽，不改变 PE 的算术定义。

一行缩放因子占 S 字节，按已选类型中的最大需求确定。按下式从上到下取第一个满足条件的值。关闭全部缩放类型时省去缩放阵列和访存单元。

```text
S = T / 8   if NVFP4
    T / 16  else if MXFP4 or MXINT4
    T / 32  else if MXFP8
    0       otherwise
```

Table: 每核派生量 {#tbl:cute-config-derived}

| 含义 | 表达式 | 默认值 |
| --- | --- | --- |
| TR 行长、总长（bit） | `TRLEN=8T`, `TLEN=8TH` | 512, 65536 |
| ACC 行长、总长（bit） | `ARLEN=32H`, `ALEN=32H²` | 4096, 524288 |
| 行数、结果位宽 | `ROWNUM=H`, `MELEN=32` | 128, 32 |
| 每行因子数、每块预留因子数 | `S`, `S/Q` | 8, 4 |
| 单端 PE 因子总线宽度 | `8 × (R/8)` bit，实际使用 `L/G` B | 32 bit |
| 单个 TR、ACC 的逻辑 bank 数 | P | 8 |
| 单个逻辑 bank 的 TR、ACC 深度 | `UQ`, `U²` | 32, 256 |
| 每次计算 A、B 各自的读取量，C 或 D 块大小 | `PR` B, `4P²` B | 256 B, 256 B |
| 一次乘加最多迭代次数 | `U²Q` | 512 |
| 单轴、归约、迭代计数位宽 | `ceil(log₂(x+1))`, `x=U,Q,U²Q` | 5, 2, 10 bit |
| 四组寄存器总容量 | `4H(T+S+4H)` B | 292 KiB |

## 控制、访存与队列 {#sec:cute-config-control}

Table: 控制与访存参数 {#tbl:cute-config-control}

| 参数 | 取值与生效条件 | 默认值 |
| --- | --- | --- |
| `TaskCtrlIssueWindowDepth` (W) | 4, 8, 16。命令 FIFO 同深，槽号宽 `log₂W`，每个等待掩码宽 W | 16，4 bit，16 bit |
| `MsyncRegs` (J) | 8, 16, 32。Release 索引宽 `log₂J`，完成向量宽 J | 32，5 bit，32 bit |
| `channels` | TL0、TL1、AL0、TS0、AS0 分别取 L 或整除 P 的 1、2、4、8。AL0 和 AS0 同为 L 或同为数字 | `TL0LTL1LAL0LTS0LAS0L` |
| `abBatchSchedule` | `Natural`, `Rotate(o)`, `Permute(o,m)`，整数 `o ≥ 0, m > 0` | `Rotate(1)` |
| `LLCSourceMaxNum` (X) | 正的 2 的幂，LocalMMU 分配 X 个槽，编号字段 `log₂X+1` bit | 64，7 bit |
| `MemorysourceMaxNum` (Y) | 正的 2 的幂。legacy AL0 查找表深度 `max(X,Y)`，索引要求 `max(X,Y) ≥ 2` | 64，表深 64 |
| `AccLoader0ReadFromMemoryFIFODepth` (Fₐ) | 正的 2 的幂。legacy AL0 要求至少 2，共享填充表 Fₐ 项，普通加载每个 bank 的索引环可用 Fₐ−1 项 | 4，每个索引环可用 3 项 |
| `TrLoadResponseFifoDepth` | 正整数，参数化 TL 各写入 lane 的响应队列深度 | 2 |
| `AccLoader0FillQueueDepth` | 正整数，参数化 AL0 填充数据及元数据队列深度 | 2 |
| `ResponseBridgeQueueDepth` | 正整数，参数化响应桥队列深度 | 8 |
| `EnableOmegaInputQueue` | 布尔值，控制 Omega 网络入口缓冲 | true |
| `AccStorer0DirectAckCountMode` | 布尔值，参数化 AS0 直接累计 ACK 或经响应桥返回 | true |

`MMUAddrWidth` 由宿主地址空间确定，默认 64 bit。命令的基址和步长字段各 48 bit，内部位宽须能表示基址、步长和所有有效访问的末字节地址。若其最大值为 A，至少需要 `ceil(log₂(A+1))` 位，还须覆盖选 bank 所用的地址位。整核沿用 64 bit。`TrLoader0ReadFromMemoryFIFODepth` 和 `TrLoader1ReadFromMemoryFIFODepth` 各默认 4，构造时要求为正的 2 的幂，对应 legacy 路径至少为 2。现有 `TrLineLoader` 单路直通，多路使用 `TrLoadResponseFifoDepth`，上述两个兼容字段不改变实际队列。

L 选择 legacy 实现。数字 1 仍使用参数化实现。旧字符串 `A…B…CL…CS…[AS…]` 省略 AS 时，TS0 继承 TL0 的数字宽度，TL0 为 L 时得到数字 1。SL0、SL1、SS0 在 S 非零时固定各一路。各类访存的返回方式见 [@sec:cute-parameterized-loader] [参数化 loader](MemoryLoader.md#sec:cute-parameterized-loader)。

数值通道宽度为 c 时，把 P 个逻辑 bank 分成 c 个连续组，bank i 属于 `floor(i/(P/c))` 组。TL、AL 以及经响应桥的 AS 每组每拍至多选一路请求，返回按目标 bank 进入各自的队列。每座响应桥有 P 个深度为 `ResponseBridgeQueueDepth` 的目的队列。开启入口缓冲时，另有 P 个深度为 2 的队列。以全带宽配置为例，P=c=8，每组一个 bank，每座桥有 64 个目的队列槽和 16 个入口槽。默认 legacy 路径使用仲裁器。

仅当 `P=B=8` 且对应 TL 选择数字 8 时，非转置、非清零的加载才可改变完整行组的顺序。设 `n=floor(rows/P)`，第 i 个完整组按自然序取 i，轮转取 `(i+o) mod n`，置换取 `(i×m+o) mod n`。m 与 n 不互素时使用自然序。没有完整组时跳过此步骤，尾组保持原序。默认 TL 为 L，轮转不生效。

## 预取、时钟与调试 {#sec:cute-config-host}

Table: 宿主绑定与跨时钟域参数 {#tbl:cute-config-host}

| 参数 | 取值或派生条件 | 默认值 |
| --- | --- | --- |
| `prefetch` | `None` 或 `Some(CutePrefetch(...))`。`matrixOnly` 为布尔值，选择是否仅保留矩阵源 | 开启，`matrixOnly=false` |
| `inflightEntries` | `CutePrefetch` 要求正整数。接入 `MatrixPrefetchQueue` 时该值须为至少 2 的 2 的幂，且所有已选 L2 预取源的最大深度也须满足此条件 | 32 |
| `cdc.enable` | 布尔值，命令行 `--enable-accelerator-cdc` 和 `--disable-accelerator-cdc` 可覆盖 | false |
| `cdc.command`, `completion`, `matrixData`, `tileLink` | 各队列深度为正的 2 的幂，`sync ≥ 2`，`safe`、`narrow` 为布尔值 | 深度 4, 4, 2, 8，`sync=3, safe=true, narrow=false` |
| `cdc.perfSnapshot` | 深度固定为 1，`sync ≥ 2`，`safe` 为布尔值 | `sync=3, safe=true` |
| `Debug` | 总体、ADC、BDC、CDC、TL0、TL1、ACC 访存、MAC 的 8 个布尔调试开关 | 全关 |

`EnableMatrixPrefetch` 取决于最终 L2 预取源。`matrixPrefetch` 在 XSTile 内直连，独立异步时钟下应关闭矩阵预取或另行提供跨域保护。`EnableDifftest` 取自整核调试选项，默认关闭，可用 `--enable-difftest` 开启。仅当启用 CUTE、差分和独立时钟时，生成 `DifftestAsyncClockName=Some("cute_hart_<HartId>")`。差分编译宏 `CONFIG_DIFF_MMA_REDUCE_WIDTH_BYTES` 取 R，模型须按该值确定[归约边界](Numerics.md)。

软件可从 `trlenb` 读出 T，由 `tlenb/trlenb` 得到 H。容量相同的实例可以采用不同的 P、R 和精度集合。仅凭这些容量 CSR 无法选择正确的归约边界。运行参考模型时须同时提供所选配置的 R 和精度集合。

## 配置举例 {#sec:cute-config-example}

在 `CuteProfile.Default` 上选择下列参数，保留全部精度，使用 4×4 阵列和 64 B 归约宽度。

```scala
val profile = CuteProfile.Default.copy(
  Tensor_MN = 256, Tensor_K = 128, Matrix_MN = 4, ReduceWidthByte = 64
).withChannels("TL02TL12AL02TS04AS04")
profile.validateForCore()
```

此时 `U=64, Q=2, S=16`，单个 TR、Scale、ACC 分别占 32、4、256 KiB。FP16 的 `L=32`、`Kmax=64`，每拍峰值为 512 MAC。若将 TS0 改为 8 路，将超过 P。若仅将 T 增至 256 B，则 e4 整行需要表示 512 个元素，超出命令字段。

## 实现对应 {#sec:cute-config-sources}

[CUTEParameters.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTEParameters.scala) · [CUTETOP.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala) · [Configs.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a3715/src/main/scala/top/Configs.scala) · [Parameters.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a3715/src/main/scala/xiangshan/Parameters.scala) · [XSCuteTop.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a3715/src/main/scala/cutewrapper/XSCuteTop.scala)

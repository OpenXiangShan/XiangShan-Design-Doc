# 计算数据通路 {#sec:cute-compute}

## 设计规格 {#sec:cute-compute-spec}

- MatrixTE 由 P×P 个 FReducePE 组成（默认 8×8），符号定义见[配置空间](Configuration.md)。
- 每个 PE 输入 A、B 各 8R bit（默认 256 bit）和一个 32 bit C，输出一个 32 bit D。
- 同一阵列行广播 A 向量，同一阵列列广播 B 向量。
- ADC、BDC、CDC 以同一遍历顺序供数，MTE 输入锁步握手。
- FReducePE 包含一级输入寄存器和 MACPipe0～MACPipe8，共十级，支持逐级反压。
- 跨归约块的累加状态保存在 C SRAM，通过逐块读改写推进。

## 总体设计 {#sec:cute-compute-design}

![MatrixTE 广播阵列、FReducePE 流水线及 C 读改写](./figure/cute-compute.svg){#fig:cute-compute}

[@fig:cute-compute] 以默认配置为例。ADC、BDC 各读取 P 个归约向量（默认 8 个）。PE `(i,j)` 对 A 的第 i 个向量与 B 的第 j 个向量求点积，再加上 C 块的 `(i,j)` 元素。P² 个输出按行优先拼成 4P² B 的 D 块（默认 64 个输出，共 256 B），由 CDC 写回 ACC。

图中突出显示了接收 A3 和 B5 的 PE `(3,5)`。S3 标出每个 32 bit lane 内一组部分积的操作数位宽。S6 的四棵加法树各归约八个内部项。普通路径在 S7 将四个部分和两两相加，FP4 和 MXINT4 路径则分别处理四个部分和。S8 在两条路径上分别累加 C。S9 将两路浮点结果分别规格化到 26 bit 和 36 bit，再按格式选取高 24 bit。整数结果取普通路径的低 32 bit。橙色虚线传递阶码、缩放和特殊值信息。

A 沿阵列行广播、B 沿阵列列广播。各 PE 独立接收完整归约向量对，在自身流水线中计算点积和累加值，并输出对应的 D 元素。

## 计算形状限制 {#sec:cute-compute-shape}

设源元素位宽为 w，M、N、K 均以元素计。`M,N ≤ H`（默认 128），`K × w ≤ 8T`（默认 512 bit）。CDC 使用以下块数控制遍历。

```text
Mb = ceil(M / P)
Nb = ceil(N / P)
Kg = ceil(K * w / (8 * R))
```

任一块数为零时直接完成。非空任务执行 `Mb × Nb × Kg` 次读改写。M、N 的边界块仍读写完整的 P×P 块（默认 8×8），写掩码全一。软件不能依赖块内超出 M、N 范围的 ACC 元素保持原值。

最后一个 K 块以半字节为单位将无效输入置零。e4 的 K 为奇数时，末字节只有低半字节参与运算。缩放因子的有效位取自所覆盖组的首个半字节，末组只要有一个有效元素就保留该组因子。该掩码只作用于阵列输入，TR 中的原数据不变。

## DataController 遍历与供数 {#sec:cute-traversal}

### 地址和循环次序 {#sec:cute-loop}

CDC 的读游标为三个控制器提供相同的块坐标。每轮 K 从左上角开始，偶数块行从左向右，奇数块行从右向左。下式中的 TR 地址是计算端口的逻辑地址，物理映射见[矩阵寄存器](MatrixReg.md)。

TR 行组步长为 `Q=T/R`（默认 2），ACC 块行步长为 `U=H/P`（默认 16）。

```text
for k in 0 .. Kg-1:
    for i in 0 .. Mb-1:
        for t in 0 .. Nb-1:
            j = t if i % 2 == 0 else Nb-1-t
            Aentry = i * Q + k
            Bentry = j * Q + k
            Centry = i * U + (j XOR (i % 2))
            ACC[Centry] = dot(A[Aentry], B[Bentry]) + ACC[Centry]
```

每轮首块同时读取 A、B。若源编号相同，两个请求地址也相同，读端口合并请求并广播返回值。此后沿行移动只更新 B，换行只更新 A。ADC、BDC 按 `newRow`、`newColumn` 发起读取，保留另一侧向量，缩放因子随各自源同步更新。行距由寄存器容量决定，与本次任务的 Nb、Kg 无关。

以默认配置为例，NVFP4 取 `M=9, N=17, K=65` 时，每行需要 5 个缩放因子。两轮 K 均按 `(0,0) → (0,1) → (0,2) → (1,2) → (1,1) → (1,0)` 遍历，共写回 12 个块。第二轮每条向量只有一个半字节有效。若要按普通布局存储结果，N 还须满足 [@sec:cute-store-boundary] [存储边界](MemoryLoader.md#sec:cute-store-boundary)。

### 读写控制和反压 {#sec:cute-backpressure}

MatrixTE 用 PE(0,0) 的 `AVector.ready` 产生 `ComputeGo`。读游标在 `block.valid && ComputeGo` 时推进。SRAM 在下一拍返回，若此时阵列阻塞，控制器保存返回值，直到输入握手。各 PE 锁步工作，CDC 向整个阵列广播 D 的 ready。

写游标与读游标使用相同的顺序，只在 D 握手时推进。CDC 将可用额度初始化为 `min(Mb × Nb, 12)`，发起一次读消耗一个额度，写回一次归还一个。额度为零时停止发读，保证下一轮读同一块之前前一轮已写回。若当拍写地址与待读地址奇偶性相同，两个访问会占用同一单口 SRAM，读请求也要推迟。

ADC、BDC 送出最后一组向量后分别解除源读依赖。CDC 在最后一个 D 块写回后报告完成。每轮 K 均实际更新 ACC，差分接口只上报最后一轮的结果数据及任务结束事件。

## FReducePE 流水线 {#sec:cute-fpe}

5 bit `opcode` 选择运算类型。输入级同时接收 `AVector`、`BVector` 和 `CAdd`，块缩放运算还要求两路缩放因子有效。各级保存 valid，当前级为空或下一级可以接收时才允许装入新数据。

Table: FReducePE 寄存阶段 {#tbl:cute-fpe-pipeline}

| 寄存阶段 | 主要操作 |
| --- | --- |
| 输入级 | 锁存操作数、缩放因子和操作码 |
| MACPipe0 | 按格式解码，汇总各 lane 的异常属性 |
| MACPipe1～2 | 生成乘积，比较指数，选择各组缩放因子并计算缩放后的指数 |
| MACPipe3～4 | 产生移位量，执行对阶和分组求和 |
| MACPipe5～6 | 处理分组缩放，将部分和与 C 归约 |
| MACPipe7 | 前导零计数、规格化、截取有效数和整数结果 |
| MACPipe8 | 处理次正规数、无穷和 NaN，选择最终结果 |

### 数据格式与结果 {#sec:cute-results}

INT4、INT8 分别支持 A、B 独立选择有符号或无符号，取归约结果的低 32 bit。FP8、FP16、BF16、TF32 采用同格式输入和 FP32 累加。NVFP4 每 16 个元素共用一个 E4M3 因子，MXFP4、MXINT4、MXFP8 每 32 个元素共用一个 E8M0 因子，两侧分别缩放，均输出 FP32。元素数见 [@sec:cute-types] [支持的精度与峰值算力](index.md#sec:cute-types)。

MMA 的 `rm`、`sat` 字段不控制该流水线。浮点结果取决于分组、对阶、归约和截取次序。次正规数通过右移有效数生成，零统一为正零。异常结果中 NaN 为 `0x7fc00000`，正负无穷分别为 `0x7f800000`、`0xff800000`。

逐元素计算方法、位宽及边界算例见[矩阵乘加数值规约](Numerics.md)。

## 实现对应 {#sec:cute-compute-sources}

[MatrixTE.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/MatrixTE.scala) · [ADataController.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/ADataController.scala) · [BDataController.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/BDataController.scala) · [CDataController.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CDataController.scala) · [FReducePE.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/cute-fpe/fpe/src/main/scala/top/FReducePE.scala) · [MACPipes.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/cute-fpe/fpe/src/main/scala/top/MACPipes.scala)

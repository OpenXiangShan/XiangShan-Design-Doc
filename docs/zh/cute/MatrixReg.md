# 矩阵寄存器 MatrixReg {#sec:cute-reg}

## 设计规格 {#sec:cute-reg-spec}

A、B 是乘加操作的两个源，均可选择 TR0～TR3。块缩放乘加还读取相同编号的缩放因子。ACC0～ACC3 保存累加值。三类存储阵列均采用读延迟为一拍的单口 SRAM。

符号见[配置空间](Configuration.md)。记 `U=H/P`（默认 16）、`Q=T/R`（默认 2）。F 为 TR 物理 bank 数，V、Z 分别为缩放阵列的访问带宽与 bank 数，计算方法见下文。S=0 时省去缩放阵列。

Table: 每个寄存器的物理组织 {#tbl:cute-matrixreg-geometry}

| 属性 | TR | 缩放因子 | ACC | 默认值（TR / 缩放因子 / ACC） |
| --- | --- | --- | --- | --- |
| 容量（B） | HT | HS | 4H² | 8192 / 1024 / 65536 |
| 物理 SRAM 数 | F | Z | 2P | 16 / 8 / 16 |
| 每个 SRAM 深度 | HT/(32F) | HS/V | U²/2 | 16 / 16 / 128 |
| 字宽（B） | 32 | V/Z | 4P | 32 / 8 / 32 |
| 最小写入粒度（bit） | 4 | 8 | 8 | 4 / 8 / 8 |

![TR、缩放因子和 ACC 的物理组织](./figure/cute-matrixreg.svg){#fig:cute-matrixreg}

[@fig:cute-matrixreg] 中，TR 和缩放因子阵列使用异或映射支持横向与纵向访问。ACC 通过交换奇数块行中的相邻块列，使相邻两块可以同时访问。

TR 图中每格对应一个 SRAM 字，覆盖 8 行、每行 4 B，格内数字为物理 bank 号。五种轮廓都从左上角开始，各覆盖 16 个不同的 bank。每个轮廓表示 512 B 的对齐区域，其中一次访存传输 64 B。

## TR 地址映射 {#sec:cute-tr-map}

记 r 为行号，q 为行内半字节编号。w bit 的第 k 个元素从 `q=k×w/4` 开始。一个 SRAM 字容纳 8 行，每行 8 个半字节。`rev(x,n)` 将 x 的低 n 位反转。`F=max(D/4,PR/32)`（默认 16）。默认配置下 set 为 `floor(r/8)`，下表和图均以此配置为例。

```text
bank   = rev(r >> 3, log2(F)) XOR ((q % (2*D)) >> 3)
set    = floor(r / (8 * (F / (D/4)))) * (T/D) + floor(q / (2*D))
offset = (r % 8) * 8 + q % 8
```

Table: TR 地址映射举例 {#tbl:cute-ab-layout}

| r | q | bank | set | offset |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 7 | 7 | 0 | 0 | 63 |
| 8 | 0 | 8 | 1 | 0 |
| 8 | 64 | 0 | 1 | 0 |
| 127 | 127 | 0 | 15 | 63 |

普通加载一拍 D 字节 分散到 D/4 个 bank，每个 bank 写入一个字中的 4 B。转置 e4 一拍含 2D 个元素，固定 q 后每 8 行落在一个 bank。默认一拍 64 B，对应 16 个 bank 或 128 个 e4 元素。存储时按相同映射逆向拼接。

### 计算读端口 {#sec:cute-tr-read}

一次计算读 P 行、每行 R 字节，访问 `ceil(P/8) × R/4` 个物理 bank（默认 8 行、每行 32 B，共 8 个 bank）。`TrXorExchange` 恢复字序，P=4 时根据起始行选择半字。计算拥有读端口时，同一 TR 禁止访存读写。

两源同号时，每轮 K 的首块同时请求第 0 行组。`TrMatrixRegReadPortRouter` 核对地址相同后只发一次读请求，下一拍将数据送给两个读者。此后的蛇形遍历每步只改变一个坐标，另一路复用已保存的向量，详见[计算数据通路](Compute.md)。

## 缩放因子地址映射 {#sec:cute-scale-map}

记 g 为行内因子编号。令 h、b 为映射周期的行数、列数，y、x 为一个字的行数、列数。默认 `S=8, V=64, h=64, b=8, y=8, x=1, Z=8`，每字保存连续 8 行中同一组的因子，`set=floor(r/8)`。

```text
V = max(D, P * S/Q)
h = max(min(D,H), P)
b = max(min(D,S), S/Q)
y = V/b
x = V/h
Z = V/(x*y)
a = floor(r/y) % Z
bank = rev(a, log2(Z)) XOR (floor(g/x) % Z)
set  = (floor(r/h) * (S/b) + floor(g/b)) * Z + a
lane = (r % y) * x + g % x
```

一次计算按 P 行、每行 S/Q 个因子对齐读取（默认 8 行、每行 4 个），再按格式和 K 块号选取每行 `L/G` 个有效字节。物理行距保持为 S。计算读、存储读和加载写互斥。

## ACC 地址映射 {#sec:cute-acc-map}

将矩阵坐标 `(m,n)` 分解为块行 i、块列 j 和块内坐标。物理地址由下式确定。

```text
i = floor(m / P)
j = floor(n / P)
bank  = m % P
lane  = n % P
entry = i * U + (j XOR (i % 2))
SRAM  = entry % 2
set   = floor(entry / 2)
```

Table: 默认配置下 ACC 相邻块的地址 {#tbl:cute-c-layout}

| i | j | entry | SRAM | set |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 17 | 1 | 8 |
| 1 | 1 | 16 | 0 | 8 |

每个 bank 的偶、奇 SRAM 各有一个端口。水平相邻的块 0、1 和竖直相邻的块 0、17 均选择不同 SRAM。AL0、AS0 因而可以成对写入或读出相邻块，两个槽的地址必须分别落在奇、偶 SRAM。

CDC 按同一映射读取 C、写回 D。每个 P×P 块在 P 个 bank 中各占一个字（默认 8×8 块，8 个 bank）。计算写回打开整个字的写掩码，加载可按字节更新。CDC 根据当拍写回地址推迟与写回访问同一物理 SRAM 的读请求。

## 清零和部分更新 {#sec:cute-reg-update}

ZeroTr 清零整个 TR 及同编号的缩放因子，ZeroAcc 清零整个 ACC。两者都在内部产生零数据。加载只更新掩码有效的部分，乘加对 K 尾部的屏蔽只作用于送往阵列的输入。

## 实现对应 {#sec:cute-reg-sources}

[TrMatrixReg.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TrMatrixReg.scala) · [ScaleMatrixReg.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/ScaleMatrixReg.scala) · [AccMatrixReg.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/AccMatrixReg.scala) · [CUTETOP.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala)

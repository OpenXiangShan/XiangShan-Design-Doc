# 矩阵乘加数值规约 {#sec:cute-numerics}

## 适用范围 {#sec:cute-numerics-scope}

本节给出 XSAI V2 的 `mmacc` 数值规约草案。对 [@sec:cute-types] [支持的乘加精度](index.md#sec:cute-types)，以配置的单侧归约宽度 R（32 或 64 B，默认 32 B）和操作数位串确定每个有效 ACC 元素的期望位串。分组、对阶精度和舍入点均属于结果定义。模型可使用任意精度整数，不依赖宿主浮点环境。本节的 B、P、H、T 分别用于偏置、乘积、候选阶码集合和对阶项。

矩阵扩展规格规定有效区域内计算 `C + A × Bᵀ`。本节细化其数值计算，适用于已通过[指令合法性检查](../backend/FunctionUnit/MatrixFunctionUnit.md)的操作。

已有架构要求与实现的差异见[@sec:cute-numerics-csr] [控制与状态](#sec:cute-numerics-csr)，须在冻结前单独裁定。

## 元素次序与归约边界 {#sec:cute-numerics-order}

按 TR 中的逻辑行取数，A 取第 i 行，B 取第 j 行。行内从低位到高位依次编号，4 bit 元素先取低半字节。下标从 0 开始，`[a,b)` 表示左闭右开区间，`w` 是单个源元素的存储位宽。

```text
L = 8 * R / w
d = log2(R / 32)
slices = R / 8
for i in [0,M):
    for j in [0,N):
        c = ACC[i,j]
        for b in [0,ceil(K/L)):
            k0 = b * L
            r = min(L, K - k0)
            x = A[i, k0:k0+r]
            y = B[j, k0:k0+r]
            c = reduce_block(x, y, c, scales_A[i], scales_B[j], k0)
        ACC[i,j] = c
```

每块只使用 r 对元素。其余位置两侧均补正零，完全越界的因子字节清零，不参加异常判断。组大小为 G 时，元素 t 使用第 `floor((k0+t)/G)` 个因子。尾组只要有一个有效位置就读取因子，即使所有有效乘积均为零。

每块输出 32 bit，下一块重新解码该位串。不同输出元素间可任意调度。同一元素的各块按 K 递增处理。任一维为零时不执行读改写，原位串保持不变。非空任务在有效区域之外的结果未定义，实际写使能见[@sec:cute-compute-shape] [计算形状限制](Compute.md#sec:cute-compute-shape)。

## 整数运算与记号 {#sec:cute-numerics-int}

`U(w,x)` 取 x 模 `2^w` 的非负余数。`S(w,x)` 将这 w 位解释为二进制补码。除显式指定位宽处外，运算精确。`shr(x,d)` 在绝对值上右移 d 位再恢复符号，负数向零截断。移出的位全部丢弃，不形成粘滞位。`[P]` 在条件 P 成立时为 1，否则为 0。

```text
shr(x,d) = sign(x) * floor(abs(x) / 2^d)
decode_int(v,w,signed) = S(w,v) if signed else U(w,v)
```

普通 INT4、INT8 的 A、B 独立选择符号。每对元素精确相乘，`reduce_block` 返回 `U(32, c + sum(decode_int(x[t],w,sA) * decode_int(y[t],w,sB)))`。累加不移位，溢出回绕。块缩放 MXINT4 使用下文的定点解释。

## 浮点解码与特殊值 {#sec:cute-numerics-decode}

Table: 浮点字段与缩放分组 {#tbl:cute-numerics-fields}

| 格式 | 符号、阶码、小数位数 | 偏置 B | 每块元素数 L | 默认 L | 每因子元素数 G |
| --- | --- | --- | --- | --- | --- |
| TF32 | 1, 8, 10 | 127 | R/4 | 8 | — |
| BF16 | 1, 8, 7 | 127 | R/2 | 16 | — |
| FP16 | 1, 5, 10 | 15 | R/2 | 16 | — |
| FP8 / MXFP8 E4M3 | 1, 4, 3 | 7 | R | 32 | — / 32 |
| FP8 / MXFP8 E5M2 | 1, 5, 2 | 15 | R | 32 | — / 32 |
| NVFP4 / MXFP4 E2M1 | 1, 2, 1 | 1 | 2R | 64 | 16 / 32 |
| FP32 (C, D) | 1, 8, 23 | 127 | — | — | — |

从高位到低位依次为符号 s、阶码 q 和 f 位小数 F。TF32 占 32 bit，先清除最低 13 位，再取 `[31]`、`[30:23]`、`[22:13]`，分类也只看这些位。对有限值定义有效阶码 e 和带符号整数有效数 m。

```text
e = max(1,q)
m = (-1)^s * ([q != 0] * 2^f + F)
value = m * 2^(e-B-f)
```

- TF32、BF16、FP16、E5M2 与 FP32 的阶码全一时，小数全零表示无穷，其余为 NaN。E4M3 仅低 7 位全一表示 NaN，无无穷。E2M1 全部编码有限。阶码为零的非零数无隐含 1。
- MX 系列因子为 E8M0。字节 `u=0xff` 表示 NaN，其他值为 `2^(u-127)`，包括 `0x00`。NVFP4 因子忽略 bit 7，按正 E4M3 解码，`0x7f` 和 `0xff` 均为 NaN。两侧分别取因子。

浮点块先按以下优先级判定，命中即返回。

1. 任一输入、有效因子或 C 为 NaN，任一乘积为零乘无穷，或乘积与 C 的集合中同时有正负无穷，返回 `0x7fc00000`。符号和 NaN 载荷均不保留。
2. 有无穷时，乘积符号取两输入符号异或。按唯一的无穷符号返回 `0x7f800000` 或 `0xff800000`。
3. 其余情况按下文计算。这里先分类输入，有限乘积不单独转成 FP32，故超出 FP32 范围的有限乘积仍可能相消。

## FP8、MXFP8、FP16、BF16 和 TF32 归约 {#sec:cute-numerics-fp}

每对非零乘数产生一个整数乘积 P 和一个以 FP32 偏置表示的参考阶码 h。h 由输入阶码直接相加得到，乘积在比较前不规格化。`u[t],v[t]` 表示元素 t 对应的因子字节。MXFP8 每 32 对乘数取一对因子，R=64 时两组因子独立，选阶范围仍为整个块。下标 c 表示解码后的 C。

```text
delta[t] = u[t] + v[t] - 254 if MXFP8 else 0
P[t] = mx[t] * my[t]
h[t] = ex[t] + ey[t] - 2*B + 127 + delta[t]
H = { h[t] for t in [0,r) if P[t] != 0 }
if mc != 0: H.add(ec)
if mc == 0 and format in {TF32, BF16, MXFP8}: H.add(-6)
if H is empty: return 0
E = max(H)
T[t] = 0 if P[t] == 0 else shr(P[t] * 2^(25-2*f), min(31,E-h[t]))
T_c = 0 if mc == 0 else shr(mc * 4, min(31,E-ec))
```

TF32、FP16 的乘积左移 5 位，BF16 左移 11 位，E4M3 左移 19 位，E5M2 左移 21 位。对阶后每项有 27 位幅值。C 的 24 位有效数补两位低位零。先截断各项，再做带符号加法。相反符号的两项即使高位完全相消，也无法恢复已移出的低位。

按 K 顺序将补零后的 L 项等分为 `slices=R/8` 段（默认 4 段），每段对应 64 bit 源数据。两半向量共用同一个 E。令 `d=log₂(R/32)`（默认 0），半块和与最终和分别为 `32+d` 和 `33+d` 位。两级部分和与最终和的单位均为 `2^(E-127-25)`。

```text
for g in [0,slices):
    Aseg[g] = S(31, sum(T[g*L/slices : (g+1)*L/slices]))
V[0] = S(32+d, sum(Aseg[0 : slices/2]))
V[1] = S(32+d, sum(Aseg[slices/2 : slices]))
Z = S(33+d, V[0] + V[1] + T_c)
return pack(Z,E,25)
```

## NVFP4、MXFP4 和 MXINT4 归约 {#sec:cute-numerics-fp4}

每块按 K 顺序分成 `R/8` 段（默认 4 段），每段 16 对。第 g 段取第 `floor((k0+16g)/G)` 对因子 u、v。NVFP4 每段更新因子，MXFP4 和 MXINT4 每两段更新一次。即使共用因子，仍按 16 对分段求和、独立对阶。最终和宽 `50+d` 位（默认 50 位）。

- E2M1 取 `a=2×value`，按低三位从 0 到 7 查幅值表 `[0,1,2,3,4,6,8,12]`，bit 3 为符号。MXINT4 取 `a=S(4,bits)`，实际值为 `a/4`。另一侧同理得到 b。
- 段内求和精确。以单个乘积是否非零判定该段是否参与选阶。非零乘积相消得到的零和仍参与选阶。NVFP4 的任一因子为零时该段无贡献，也不参与选阶。

```text
H = {ec} if mc != 0 else {}
if mc == 0 and format in {MXFP4, MXINT4}: H.add(-12)
for g in [0,slices):
    p = [a[t]*b[t] for t in [16*g,16*g+16)]
    P = S(13, sum(p))
    if all products in p are zero: continue
    if NVFP4:
        if mu == 0 or mv == 0: continue
        h[g] = eu + ev - 14 + 127
        W[g] = S(21, P * mu * mv) * 2^27
    else:
        h[g] = u + v - 254 + 127
        W[g] = P * 2^31 if MXINT4 else P * 2^33
    H.add(h[g])
if H is empty: return 0
E = max(H)
T[g] = S(47, shr(W[g], min(63,E-h[g])))       # 0 for skipped segments
T_c = 0 if mc == 0 else shr(mc * 2^12, min(63,E-ec))
Z = S(50+d, sum(T) + T_c)
return pack(Z,E,35)
```

其中 `eu,mu` 和 `ev,mv` 分别是两个 NVFP4 因子的有效阶码和整数有效数，MX 路径直接使用因子字节 u、v。对阶后单位为 `2^(E-127-35)`。NVFP4 乘积和两个因子共含 `2+3+3=8` 位小数，故左移 `35-8=27` 位。MXFP4 和 MXINT4 分别含 2 和 4 位小数。

## 规格化与舍入 {#sec:cute-numerics-pack}

`pack(Z,E,p)` 将 `Z × 2^(E-127-p)` 编码为 FP32。找到幅值中最高的 1，将其移至 bit 23，保留含该位在内的 24 位。右移只截断，不论末位奇偶均不进位。阶码不足时再右移产生次正规数。有限溢出输出同号无穷，精确零或下溢至零统一输出正零。

```text
if Z == 0: return 0
s = [Z < 0] * 2^31
n = bit_length(abs(Z)) - 1
q = E + n - p
m = shr(abs(Z), n-23) if n >= 23 else abs(Z) * 2^(23-n)
if q >= 255: return s + 0x7f800000
if q >= 1: return s + q * 2^23 + U(23,m)
F = shr(m,1-q)
return s + F if F != 0 else 0
```

上述截断发生在各项对阶和每块输出两处。将整个点积精确求和后仅向零舍入一次、按 K 逐项执行 FP32 FMA、把乘积先转成 FP32 都可能改变结果。

## 控制与状态 {#sec:cute-numerics-csr}

矩阵扩展规格 `511ddf6996d9` 的 `spec/matmul.adoc`、`spec/matmul_zmabt.adoc` 给出乘加语义和索引，`spec/program_model.adoc` 定义矩阵 CSR。下表分开列出架构要求和当前硬件行为。仅比较 ACC 数据不能判定 CSR 或异常处理合规。

Table: 乘加控制和状态的冻结待决项 {#tbl:cute-numerics-csr}

| 项目 | 规格约束 | 当前实现及待决事项 |
| --- | --- | --- |
| `mfrm` | 0～4 对应 RNE、RTZ、RDN、RUP、RMM。动态舍入指令使用 5～7 触发非法指令异常 | Mma 传递 `rm`，合法性检查未使用该值，FReducePE 固定截断。须明确 `mmacc` 是否使用动态舍入及适用的舍入点 |
| `mxrm`、`msaten`、`msat` | 定点舍弃低位时按 `mxrm` 舍入。定义了饱和的组合在 `msaten=1` 时饱和并累积饱和标志 | 普通整数乘加不舍弃低位，`sat` 不参与运算，溢出回绕且不更新 `msat`。须确定支持饱和的组合与饱和时机 |
| `mfflags` | 浮点矩阵乘法累积 NV、OF、UF、NX | CUTE 没有异常标志写回通路，原值保持。须补齐异常产生条件和写回时序，或经规格修订明确例外 |

## 位级算例与差分判定 {#sec:cute-numerics-examples}

下表均取 `R=32 B`、`M=N=1`、`mfrm=0`、`msaten=0`。数据和因子为十六进制位串，`t:(A,B)` 指定十进制下标 t 的一对输入。`0..7` 表示从 0 到 7 重复该输入对。未列位置补零。因子对按组列出，`—` 表示不使用因子。期望 D 由上述算法确定。

Table: 单个 ACC 元素的输入与输出 {#tbl:cute-numerics-examples}

| 类型 | K | 输入对 | 因子对 | C | D |
| --- | --- | --- | --- | --- | --- |
| I4 × U4 | 1 | `0:(8,f)` | — | `00000000` | `ffffff88` |
| I8 × I8 | 1 | `0:(01,01)` | — | `7fffffff` | `80000000` |
| FP16 | 3 | `0:(3c00,3c00) 1:(0c00,0c00) 2:(0c00,0c00)` | — | `00000000` | `3f800001` |
| FP16 | 17 | `0:(3c00,3c00) 1:(0c00,0c00) 16:(0c00,0c00)` | — | `00000000` | `3f800000` |
| FP16 | 3 | `0:(3c00,3c00) 1:(bc00,3c00) 2:(0800,0800)` | — | `00000000` | `00000000` |
| FP16 | 1 | `0:(8e00,0c00)` | — | `bf800000` | `bf800000` |
| BF16 | 1 | `0:(0080,3f00)` | — | `00000000` | `00400000` |
| BF16 | 1 | `0:(8001,3f00)` | — | `00000000` | `80008000` |
| BF16 | 1 | `0:(8001,3700)` | — | `00000000` | `00000000` |
| BF16 | 8 | `0..7:(0080,3280)` | — | `00000000` | `00000001` |
| BF16 | 1 | `0:(7f7f,4000)` | — | `00000000` | `7f800000` |
| TF32 | 1 | `0:(3f801fff,3f800000)` | — | `00000000` | `3f800000` |
| FP8 E4M3 | 1 | `0:(7e,38)` | — | `00000000` | `43e00000` |
| FP8 E5M2 | 1 | `0:(7c,80)` | — | `00000000` | `7fc00000` |
| MXFP8 E5M2 | 3 | `0:(3c,3c) 1:(0c,0c) 2:(0c,0c)` | `(7f,7f)` | `00000000` | `3f800001` |
| MXFP8 E4M3 | 1 | `0:(38,38)` | `(00,7f)` | `00000000` | `00400000` |
| MXINT4 | 1 | `0:(8,4)` | `(7f,7f)` | `00000000` | `c0000000` |
| MXFP4 | 33 | `0:(2,2) 32:(a,2)` | `(7f,7f) (80,7f)` | `00000000` | `bf800000` |
| NVFP4 | 17 | `0:(2,2) 16:(1,2)` | `(b8,38) (40,38)` | `00000000` | `40000000` |
| NVFP4 | 1 | `0:(0,0)` | `(7f,38)` | `3f800000` | `7fc00000` |

FP16 的前三个算例分别区分以下行为。

1. `K=3` 时乘积依次为 `1, 2^-24, 2^-24`。`E=127`，对阶后为 `2^25, 2, 2`，和为 `2^25+4`。逐项 FP32 FMA 按 RNE 两次遇到中点，均舍回 1，结果为 `3f800000`，与本规约相差 1 ULP。
2. 将最后一对移到 `t=16`。R=32 时第一块的 `2^25+2` 截断为 `3f800000`，第二块加上 `2^-24` 后再次截断为该值。R=64 时三项同属一块，只在最后打包一次，结果为 `3f800001`。
3. `1, -1, 2^-26` 中第三项在对阶时已经截为零。前两项相消后结果为正零，精确点积则为 `32800000`。

差分时先核对 R，再以同一条已提交指令的类型、规模、源位串、因子和初始 ACC 为输入，逐有效元素比较完整 32 位。若不一致，依次比较首个不同块的分类、E、各对阶项、Z 和打包值。CSR 与异常另行比较。模型可跨输出元素并行，任何 SIMD 实现都须保持上述截断点和最终位串。

### BF16 次正规数的判定 {#sec:cute-numerics-bf16}

对上表算例单独调用 XSAI 锁定的 [DiffTest CPU 计算函数](https://github.com/OpenXiangShan/difftest/blob/d68101d8e5c0839427515122106c83fef3ddf7af/src/test/csrc/difftest/mma/backend/mma_backend_cpu.cpp)，在 R=32 和 R=64 两种配置下均有下列两项与草案不同。R=64 时按上文调整 K=17 的 FP16 期望值。这里比较的是计算函数的输出，整核指令执行及 CSR 行为须另外验证。

Table: BF16 差异定位（C 为正零） {#tbl:cute-numerics-bf16}

| 输入 | 草案 D | CPU 函数输出 | 分歧位置 |
| --- | --- | --- | --- |
| `8001 × 3700`, K=1 | `00000000` | `80000000` | 乘积为 `−2^-150`，应截为正零。`finish_fp32_chunks_cpu` 在有效数下溢为零时仍保留负号 |
| `0080 × 3280`, K=8 | `00000001` | `00000000` | 八项各为 `2^-152`，取 `E=−6` 后和为 `2^-149`。`initialize_fp32_chunks_cpu` 让零 C 以阶码 1 参与选阶，各项对阶后均为零 |

## 实现对应 {#sec:cute-numerics-sources}

[FVecDecoder.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/cute-fpe/fpe/src/main/scala/top/FVecDecoder.scala) · [MACPipes.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/cute-fpe/fpe/src/main/scala/top/MACPipes.scala) · [Mma.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/backend/fu/wrapper/Mma.scala) · [Unprivileged.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/backend/fu/NewCSR/Unprivileged.scala)

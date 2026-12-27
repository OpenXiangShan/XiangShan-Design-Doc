# Matrix Multiply-Accumulate Numerical Specification {#sec:cute-numerics}

## Scope {#sec:cute-numerics-scope}

This draft defines XSAI V2 `mmacc` results for the [@sec:cute-types] [supported precisions](index.md#sec:cute-types). The configured reduction width R per operand (32 or 64 B, default 32 B) and the operand bits determine each valid ACC element. Grouping, alignment precision and rounding points are part of the definition. An arbitrary-precision integer model needs no host floating-point environment. In this section B, P, H and T denote bias, products, candidate exponents and aligned terms respectively.

The matrix extension specifies `C + A × Bᵀ` in the active region. The following rules refine the arithmetic for operations that pass the [instruction legality checks](../backend/FunctionUnit/MatrixFunctionUnit.md).

Differences between architectural requirements and the implementation are listed under [@sec:cute-numerics-csr] [Control and status](#sec:cute-numerics-csr) for resolution before freeze.

## Element order and reduction boundaries {#sec:cute-numerics-order}

Use logical TR row i for A and row j for B. Number elements from low to high bits within a row, low nibble first for 4-bit elements. Indices start at zero, `[a,b)` excludes b, and `w` is the storage width of a source element in bits.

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

Only r pairs participate. Pad both inputs with positive zeros and clear fully masked scale bytes before exception classification. For group size G, element t uses scale index `floor((k0+t)/G)`. A partial group uses its scale even if all its active products are zero.

Each block returns 32 bits, which the next block decodes anew. Independent output elements may execute in any order. Blocks of one element execute in increasing K order. A zero dimension suppresses all updates and preserves the input bits. For nonempty tasks, results outside the active region are unspecified. See [@sec:cute-compute-shape] [shape limits](Compute.md#sec:cute-compute-shape) for physical write enables.

## Integer arithmetic and notation {#sec:cute-numerics-int}

`U(w,x)` is the nonnegative residue of x modulo `2^w`. `S(w,x)` interprets those bits as two’s complement. Arithmetic is exact unless a width is specified. `shr(x,d)` shifts the magnitude right by d and restores the sign, truncating negative values toward zero. Discarded bits contribute no sticky bit. `[P]` is 1 when P is true and 0 otherwise.

```text
shr(x,d) = sign(x) * floor(abs(x) / 2^d)
decode_int(v,w,signed) = S(w,v) if signed else U(w,v)
```

For ordinary INT4 and INT8, A and B independently select signedness. Multiply each pair exactly and return `U(32, c + sum(decode_int(x[t],w,sA) * decode_int(y[t],w,sB)))` from `reduce_block`. Accumulation uses no shift and wraps on overflow. Scaled MXINT4 uses the fixed-point interpretation below.

## Floating-point decoding and special values {#sec:cute-numerics-decode}

Table: Floating-point fields and scale groups {#tbl:cute-numerics-fields}

| Format | Sign, exponent, fraction bits | Bias B | Elements per block L | Default L | Elements per scale G |
| --- | --- | --- | --- | --- | --- |
| TF32 | 1, 8, 10 | 127 | R/4 | 8 | — |
| BF16 | 1, 8, 7 | 127 | R/2 | 16 | — |
| FP16 | 1, 5, 10 | 15 | R/2 | 16 | — |
| FP8 / MXFP8 E4M3 | 1, 4, 3 | 7 | R | 32 | — / 32 |
| FP8 / MXFP8 E5M2 | 1, 5, 2 | 15 | R | 32 | — / 32 |
| NVFP4 / MXFP4 E2M1 | 1, 2, 1 | 1 | 2R | 64 | 16 / 32 |
| FP32 (C, D) | 1, 8, 23 | 127 | — | — | — |

From high to low, fields are sign s, exponent q and f fraction bits F. TF32 occupies 32 bits. Clear the low 13 bits first and use `[31]`, `[30:23]` and `[22:13]` for both classification and arithmetic. For finite values define effective exponent e and signed integer significand m.

```text
e = max(1,q)
m = (-1)^s * ([q != 0] * 2^f + F)
value = m * 2^(e-B-f)
```

- For TF32, BF16, FP16, E5M2 and FP32, an all-ones exponent denotes infinity with zero fraction and NaN otherwise. E4M3 has NaN only when all seven low bits are set and has no infinity. All E2M1 encodings are finite. Subnormals have no hidden one.
- MX scales use E8M0. Byte `u=0xff` denotes NaN. Every other byte, including `0x00`, denotes `2^(u-127)`. NVFP4 scales ignore bit 7 and decode as positive E4M3, with both `0x7f` and `0xff` denoting NaN. Each side supplies its own scale.

Apply these rules in priority order and return on the first match.

1. Return `0x7fc00000` for a NaN input, active NaN scale, NaN C, zero times infinity, or infinities of both signs among the products and C. Discard NaN signs and payloads.
2. Infinite products use the XOR of operand signs. Return `0x7f800000` or `0xff800000` according to the sole infinity sign present.
3. Otherwise use the finite algorithms below. Finite products do not undergo individual FP32 conversion. Products beyond FP32 range can therefore cancel.

## FP8, MXFP8, FP16, BF16 and TF32 reduction {#sec:cute-numerics-fp}

Each nonzero product gives an integer P and reference exponent h with the FP32 bias. Add input exponents without normalizing products before comparison. `u[t],v[t]` denote the scale bytes for element t. MXFP8 uses one pair per 32 products. At R=64 the two groups have independent scales and share a block exponent. Subscript c denotes decoded C.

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

Left-shift TF32 and FP16 products by 5, BF16 by 11, E4M3 by 19 and E5M2 by 21. Aligned products have 27 magnitude bits. Append two low zeros to the 24-bit significand of C. Truncate each term before signed addition. Cancellation cannot recover bits already shifted out.

Split the padded L terms in K order into `slices=R/8` segments (default 4), each covering 64 source bits. Both halves share E. With `d=log₂(R/32)` (default 0), half sums and the final sum have `32+d` and `33+d` bits. Both partial-sum levels and the final sum use units of `2^(E-127-25)`.

```text
for g in [0,slices):
    Aseg[g] = S(31, sum(T[g*L/slices : (g+1)*L/slices]))
V[0] = S(32+d, sum(Aseg[0 : slices/2]))
V[1] = S(32+d, sum(Aseg[slices/2 : slices]))
Z = S(33+d, V[0] + V[1] + T_c)
return pack(Z,E,25)
```

## NVFP4, MXFP4 and MXINT4 reduction {#sec:cute-numerics-fp4}

Split each block in K order into `R/8` segments (default 4) of 16 pairs. Segment g uses scale pair u, v at `floor((k0+16g)/G)`. NVFP4 changes scales every segment, MXFP4 and MXINT4 every two. Even with shared scales, sum and align each 16-pair segment independently. The final sum has `50+d` bits (default 50).

- For E2M1 use `a=2×value`. The low three bits index magnitudes `[0,1,2,3,4,6,8,12]`, with bit 3 as sign. For MXINT4 use `a=S(4,bits)` with real value `a/4`. Decode b identically.
- Sum each segment exactly. A segment participates in exponent selection if any individual product is nonzero, even if cancellation leaves a zero sum. A zero NVFP4 scale on either side removes the segment from both the sum and exponent selection.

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

Here `eu,mu` and `ev,mv` are the effective exponents and integer significands of the two NVFP4 scales. The MX paths use scale bytes u and v directly. The aligned unit is `2^(E-127-35)`. NVFP4 products with both scales have `2+3+3=8` fractional bits, hence the `35-8=27` shift. MXFP4 and MXINT4 products have 2 and 4 fractional bits respectively.

## Normalization and rounding {#sec:cute-numerics-pack}

`pack(Z,E,p)` encodes `Z × 2^(E-127-p)` as FP32. Move the most significant one of the magnitude to bit 23 and retain 24 bits including that bit. Right shifts discard bits without incrementing, regardless of parity. A second shift produces subnormals. Finite overflow yields signed infinity. Exact zero and underflow to zero both yield positive zero.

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

Truncation occurs during alignment of individual terms and again at each block output. A single final truncation of an exact dot product, sequential FP32 FMA over K, or conversion of each product to FP32 may all change the result.

## Control and status {#sec:cute-numerics-csr}

Matrix extension revision `511ddf6996d9` specifies the operation and indexing in `spec/matmul.adoc` and `spec/matmul_zmabt.adoc`, and the matrix CSRs in `spec/program_model.adoc`. The table distinguishes architectural requirements from current hardware behavior. Comparing ACC bits alone cannot establish CSR or exception compliance.

Table: Multiply-accumulate control and status decisions pending freeze {#tbl:cute-numerics-csr}

| Item | Specification | Implementation and open decision |
| --- | --- | --- |
| `mfrm` | 0–4 select RNE, RTZ, RDN, RUP and RMM. Dynamic rounding with 5–7 raises an illegal instruction exception | Mma forwards `rm` without checking it. FReducePE truncates unconditionally. Define whether `mmacc` uses dynamic rounding and at which points |
| `mxrm`, `msaten`, `msat` | `mxrm` controls discarded fixed-point bits. Combinations defining saturation saturate with `msaten=1` and accrue the saturation flag | Ordinary integer MAC discards no low bits, ignores `sat`, wraps on overflow and leaves `msat` unchanged. Define which combinations saturate and when |
| `mfflags` | Floating-point matrix multiplication accrues NV, OF, UF and NX | CUTE has no flag writeback path and preserves the prior value. Specify exception conditions and implement writeback timing, or document an approved architectural exception |

## Bit examples and differential checking {#sec:cute-numerics-examples}

The table uses `R=32 B`, `M=N=1`, `mfrm=0` and `msaten=0`. Data and scales are hexadecimal bit strings. `t:(A,B)` gives one pair at decimal index t. `0..7` repeats it at indices 0 through 7. Unlisted positions are zero. Scale pairs are in group order and `—` denotes no scaling. D follows the algorithm above.

Table: Inputs and outputs for one ACC element {#tbl:cute-numerics-examples}

| Type | K | Input pairs | Scale pairs | C | D |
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

The first three FP16 cases distinguish the following behaviors.

1. At `K=3` the products are `1, 2^-24, 2^-24`. With `E=127` the aligned terms are `2^25, 2, 2`, summing to `2^25+4`. Sequential FP32 FMA with RNE encounters two ties, both rounding to 1, yielding `3f800000`, one ULP below the specified result.
2. Move the last pair to `t=16`. At R=32 the first block truncates `2^25+2` to `3f800000` and adding `2^-24` in the second block truncates to the same value. At R=64 all three terms share one block. Packing once gives `3f800001`.
3. For `1, -1, 2^-26` the third term truncates to zero during alignment. Cancellation gives positive zero, whereas the exact dot product yields `32800000`.

First match R, then compare all 32 bits of each valid element using the same committed instruction, type, dimensions, source bits, scales and initial ACC. For the first differing block, compare classification, E, aligned terms, Z and packed bits in order. Check CSRs and exceptions separately. SIMD may parallelize output elements while preserving truncation points and resulting bits.

### BF16 subnormal checks {#sec:cute-numerics-bf16}

Calling the [DiffTest CPU arithmetic routines](https://github.com/OpenXiangShan/difftest/blob/d68101d8e5c0839427515122106c83fef3ddf7af/src/test/csrc/difftest/mma/backend/mma_backend_cpu.cpp) pinned by XSAI on the vectors above gives the same two differences from this draft at R=32 and R=64. The R=64 comparison uses the adjusted FP16 result for K=17 above. This comparison covers arithmetic routines only. Full instruction execution and CSR behavior require separate checks.

Table: BF16 discrepancies with positive zero C {#tbl:cute-numerics-bf16}

| Input | Draft D | CPU result | Divergence |
| --- | --- | --- | --- |
| `8001 × 3700`, K=1 | `00000000` | `80000000` | The product `−2^-150` truncates to positive zero. `finish_fp32_chunks_cpu` retains the negative sign after the significand underflows to zero |
| `0080 × 3280`, K=8 | `00000001` | `00000000` | Eight terms of `2^-152` sum to `2^-149` with `E=−6`. `initialize_fp32_chunks_cpu` includes zero C at exponent 1, discarding every aligned term |

## Implementation references {#sec:cute-numerics-sources}

[FVecDecoder.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/cute-fpe/fpe/src/main/scala/top/FVecDecoder.scala) · [MACPipes.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/cute-fpe/fpe/src/main/scala/top/MACPipes.scala) · [Mma.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/backend/fu/wrapper/Mma.scala) · [Unprivileged.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/backend/fu/NewCSR/Unprivileged.scala)

# Matrix Registers: MatrixReg {#sec:cute-reg}

## Design Specifications {#sec:cute-reg-spec}

Both A and B can select TR0 through TR3. Block-scaled operations also read scales with the same indices. ACC0 through ACC3 hold accumulator values. All three arrays use single-port SRAMs with one-cycle read latency.

See [Configuration space](Configuration.md) for notation. Let `U=H/P` (default 16) and `Q=T/R` (default 2). F counts physical TR banks. V and Z denote scale bandwidth and bank count, defined below. Omit the scale arrays when S=0.

Table: Physical organization per register {#tbl:cute-matrixreg-geometry}

| Property | TR | Scale | ACC | Defaults (TR / Scale / ACC) |
| --- | --- | --- | --- | --- |
| Capacity (B) | HT | HS | 4H² | 8192 / 1024 / 65536 |
| SRAM count | F | Z | 2P | 16 / 8 / 16 |
| Depth per SRAM | HT/(32F) | HS/V | U²/2 | 16 / 16 / 128 |
| Word size (B) | 32 | V/Z | 4P | 32 / 8 / 32 |
| Write granularity (bits) | 4 | 8 | 8 | 4 / 8 / 8 |

![Physical organization of TRs, scales and ACCs](./figure/cute-matrixreg.svg){#fig:cute-matrixreg}

In [@fig:cute-matrixreg], XOR banking supports horizontal and vertical accesses to TRs and scales. Swapping adjacent block columns in odd ACC block rows allows adjacent blocks to be accessed together.

Each TR cell represents one SRAM word spanning eight rows of 4 B each. Its number identifies the physical bank. Each of the five outlines starts at the top left and covers 16 distinct banks. An outline spans an aligned 512 B region. A single memory transfer moves 64 B within that region.

## TR address mapping {#sec:cute-tr-map}

Let r be the row and q the nibble column. Element k of width w bits starts at `q=k×w/4`. One SRAM word holds eight rows of eight nibbles. `rev(x,n)` reverses the low n bits of x. `F=max(D/4,PR/32)` (default 16). The figure and examples use the default geometry, where set is `floor(r/8)`.

```text
bank   = rev(r >> 3, log2(F)) XOR ((q % (2*D)) >> 3)
set    = floor(r / (8 * (F / (D/4)))) * (T/D) + floor(q / (2*D))
offset = (r % 8) * 8 + q % 8
```

Table: TR mapping examples {#tbl:cute-ab-layout}

| r | q | bank | set | offset |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 7 | 7 | 0 | 0 | 63 |
| 8 | 0 | 8 | 1 | 0 |
| 8 | 64 | 0 | 1 | 0 |
| 127 | 127 | 0 | 15 | 63 |

An ordinary D-byte beat spans D/4 banks and writes 4 B per word. A transposed e4 beat holds 2D elements, mapping every eight rows at fixed q to one bank. The default 64 B beat spans 16 banks or 128 e4 elements. Stores invert this mapping.

### Compute read port {#sec:cute-tr-read}

A compute read covers P rows of R bytes in `ceil(P/8) × R/4` physical banks (default 8 rows of 32 B in 8 banks). `TrXorExchange` restores word order. For P=4 the starting row selects a half-word. Compute ownership excludes concurrent memory access to the same TR.

For identical source indices, both operands request row group zero at the start of each K sweep. `TrMatrixRegReadPortRouter` checks that the addresses agree, issues one read and sends the response to both readers one cycle later. Each subsequent step of the serpentine traversal changes only one coordinate, so the other operand reuses its saved vector. See the [compute datapath](Compute.md).

## Scale address mapping {#sec:cute-scale-map}

Let g index scales within a row. The mapping period has h rows and b columns. A word has y rows and x columns. Defaults are `S=8, V=64, h=64, b=8, y=8, x=1, Z=8`. One word holds the same group in eight consecutive rows and `set=floor(r/8)`.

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

Compute reads P rows aligned to S/Q scales per row (default 8 rows of 4), then selects `L/G` active bytes per row by format and K block. Physical stride stays S. Compute reads, store reads and load writes are mutually exclusive.

## ACC address mapping {#sec:cute-acc-map}

Split matrix coordinates `(m,n)` into block row i, block column j and in-block coordinates. The physical address is given by

```text
i = floor(m / P)
j = floor(n / P)
bank  = m % P
lane  = n % P
entry = i * U + (j XOR (i % 2))
SRAM  = entry % 2
set   = floor(entry / 2)
```

Table: Adjacent ACC block addresses in the default configuration {#tbl:cute-c-layout}

| i | j | entry | SRAM | set |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 17 | 1 | 8 |
| 1 | 1 | 16 | 0 | 8 |

Each bank has one port per even and odd SRAM. Horizontal neighbors 0 and 1 and vertical neighbors 0 and 17 select different SRAMs. AL0 and AS0 can therefore write or read adjacent blocks in pairs. Their two slots must select opposite parities.

CDC uses this mapping to read C and write D. Each P×P block occupies one word in each of P banks (default 8×8 across 8 banks). Compute writes entire words and loads can update individual bytes. CDC delays reads targeting the same physical SRAM as the current writeback.

## Zeroing and partial updates {#sec:cute-reg-update}

ZeroTr clears an entire TR and its matching scale register. ZeroAcc clears an entire ACC. Both generate zeros internally. Loads update only masked positions. The MMA K-tail mask applies only to the operands sent to the array.

## Implementation {#sec:cute-reg-sources}

[TrMatrixReg.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TrMatrixReg.scala) · [ScaleMatrixReg.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/ScaleMatrixReg.scala) · [AccMatrixReg.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/AccMatrixReg.scala) · [CUTETOP.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala)

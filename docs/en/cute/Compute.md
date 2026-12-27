# Compute Data Path {#sec:cute-compute}

## Design Specifications {#sec:cute-compute-spec}

- MatrixTE contains P×P FReducePEs (default 8×8). See [Configuration space](Configuration.md) for notation.
- Each PE takes 8R bits each of A and B (default 256 bits) and a 32-bit C, producing a 32-bit D.
- A vectors are broadcast along array rows, and B vectors along array columns.
- ADC, BDC, and CDC supply data in the same traversal order, with lockstep MTE input handshakes.
- FReducePE has an input register followed by MACPipe0 through MACPipe8. All ten stages support backpressure.
- Accumulation state across reduction blocks resides in C SRAM and advances through block-by-block read-modify-write.

## Overall Design {#sec:cute-compute-design}

![MatrixTE broadcast array, FReducePE pipeline, and C read-modify-write](./figure/cute-compute.svg){#fig:cute-compute}

[@fig:cute-compute] shows the default configuration. ADC and BDC each read P reduction vectors (default 8). PE `(i,j)` forms the dot product of A vector i and B vector j and adds C element `(i,j)`. CDC writes the P² row-major outputs to ACC as a 4P² B block (default 64 outputs, 256 B).

The highlighted PE `(3,5)` receives A3 and B5. S3 labels the operand widths for one set of partial products in each 32-bit lane. At S6, four trees each reduce eight internal terms. S7 combines the four partial sums in pairs on the regular path and processes them individually on the FP4 and MXINT4 path. S8 adds C separately on each path. S9 normalizes the two floating-point magnitudes to 26 and 36 bits, respectively, then selects the top 24 bits according to the format. Integer results use the low 32 bits of the regular sum. Dashed orange lines carry exponent, scale and special-value information.

A is broadcast along array rows, and B along array columns. Each PE independently receives a complete pair of reduction vectors, computes the dot product and accumulator value in its own pipeline, and produces the corresponding D element.

## Compute Shape Constraints {#sec:cute-compute-shape}

For w bits per source element, M, N and K count elements. `M,N ≤ H` (default 128) and `K × w ≤ 8T` (default 512 bits). CDC uses the following block counts.

```text
Mb = ceil(M / P)
Nb = ceil(N / P)
Kg = ceil(K * w / (8 * R))
```

Any zero block count completes immediately. A nonempty task makes `Mb × Nb × Kg` read-modify-writes. M and N edge blocks still read and write a full P×P block (default 8×8) with an all-ones mask. Software cannot rely on preservation of ACC elements outside M or N within that block.

In the final K block, invalid input nibbles are zeroed. For odd K at e4, only the low nibble of the last byte participates. The first nibble of each group determines scale validity, so a partially populated group keeps its scale. Masking affects array inputs and leaves TR contents intact.

## DataController Traversal and Operand Supply {#sec:cute-traversal}

### Addresses and Loop Order {#sec:cute-loop}

The CDC read cursor supplies common block coordinates to all three controllers. Each K sweep starts at the top left, moving right on even block rows and left on odd ones. TR addresses below are logical compute-port addresses. See [Matrix Registers](MatrixReg.md) for the physical mapping.

TR row groups have stride `Q=T/R` (default 2). ACC block rows have stride `U=H/P` (default 16).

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

The first block reads both operands. Identical TR IDs then imply identical addresses, so the port merges the reads and broadcasts the result. A horizontal step updates only B. A row transition updates only A. ADC and BDC issue reads according to `newRow` and `newColumn`, retaining the other vector and updating scales with their respective sources. Register capacity fixes the strides independently of Nb and Kg.

In the default configuration, for NVFP4 with `M=9, N=17, K=65`, each row needs five scales. Both sweeps visit `(0,0) → (0,1) → (0,2) → (1,2) → (1,1) → (1,0)`, giving twelve block writes. Only one nibble per vector is valid in the second sweep. An ordinary result store additionally requires N to meet the [@sec:cute-store-boundary] [store boundaries](MemoryLoader.md#sec:cute-store-boundary).

### Read and Write Control {#sec:cute-backpressure}

MatrixTE takes `ComputeGo` from `AVector.ready` of PE(0,0). The read cursor advances on `block.valid && ComputeGo`. SRAM returns data one cycle later. If the array stalls, the controllers hold the data until the input handshake. The PEs operate in lockstep and CDC broadcasts D ready to the array.

The write cursor follows the read order and advances on a D handshake. CDC starts with `min(Mb × Nb, 12)` credits. Each read consumes one and each write restores one. At zero credits, reads stop until a write retires, preventing a subsequent sweep from reading a stale block. A read also waits if its address has the same parity as the current write and would use the same single-port SRAM.

ADC and BDC independently release source dependencies after delivering their final vectors. CDC reports completion after the last D write. Every K sweep updates ACC physically. The differential testing interface reports data from the final sweep and a task completion event.

## FReducePE Pipeline {#sec:cute-fpe}

A 5-bit `opcode` selects the operation. The input stage accepts `AVector`, `BVector` and `CAdd` together. Block-scaled operations also require valid scales on both sides. Each stage holds a valid bit and accepts new data when empty or when its successor can advance.

Table: FReducePE register stages {#tbl:cute-fpe-pipeline}

| Stage | Operation |
| --- | --- |
| Input | Capture operands, scales and opcode |
| MACPipe0 | Decode formats and combine exception flags across lanes |
| MACPipe1–2 | Form products, compare exponents, select group scales and compute scaled exponents |
| MACPipe3–4 | Compute shifts, align terms and form partial sums |
| MACPipe5–6 | Apply block scaling and reduce partial sums with C |
| MACPipe7 | Count leading zeros, normalize and extract the significand and integer result |
| MACPipe8 | Handle subnormals, infinities and NaNs and select the final result |

### Formats and Results {#sec:cute-results}

INT4 and INT8 allow independent signedness for A and B and retain the low 32 bits of the sum. FP8, FP16, BF16 and TF32 use matching operand formats and FP32 accumulation. NVFP4 shares one E4M3 scale per 16 elements. MXFP4, MXINT4 and MXFP8 share one E8M0 scale per 32 elements. Each side has its own scales and all scaled operations produce FP32. See [@sec:cute-types] [supported precisions and peak throughput](index.md#sec:cute-types) for element counts.

The MMA `rm` and `sat` fields do not control this pipeline. Floating-point results depend on grouping, alignment, reduction and truncation order. Subnormals use a right-shifted significand. Zero is always positive. NaN is `0x7fc00000`, and positive and negative infinity are `0x7f800000` and `0xff800000` respectively.

See the [numerical specification](Numerics.md) for the element algorithm, widths and boundary examples.

## Implementation References {#sec:cute-compute-sources}

[MatrixTE.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/MatrixTE.scala) · [ADataController.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/ADataController.scala) · [BDataController.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/BDataController.scala) · [CDataController.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CDataController.scala) · [FReducePE.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/cute-fpe/fpe/src/main/scala/top/FReducePE.scala) · [MACPipes.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/cute-fpe/fpe/src/main/scala/top/MACPipes.scala)

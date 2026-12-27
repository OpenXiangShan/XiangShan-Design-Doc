# CUTE Matrix Compute Unit {#sec:cute}

## Terminology {#sec:cute-terms}

Table: CUTE terminology {#tbl:cute-terms}

| Term            | Description                                                                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| CUTE            | A compute unit that accepts asynchronous matrix commands from the control core and performs matrix loads, multiply-accumulates, and stores     |
| TaskController  | The module responsible for matrix task decoding, dependency tracking, issue, and retirement                                                    |
| MatrixReg | TRs for A/B data, matching scale registers and ACCs for C |
| TL, SL, AL | Loaders for TRs, scales and ACCs, with corresponding storers TS, SS and AS |
| DataController  | The modules that supply and collect data and control addresses between MatrixReg and the compute array, denoted ADC, BDC, and CDC              |
| MTE             | MatrixTE, a compute array composed of multiple FReducePE reduction multiply-accumulate units                                                   |
| Reduction block | The A and B vectors supplied to each PE in one operation, each R bytes (default 32 B); the element count depends on the data type                     |
| Task completion | The completion handshake of the corresponding MemoryLoader or DataController, or Release/NopLike completion within the scheduler               |
| Task retirement | TaskController releases a completed task from the head of the issue window; this is maintained separately from control-core ROB commit         |

## Functionality {#sec:cute-function}

CUTE performs matrix data transfers and matrix multiply-accumulates outside the control core. Through `AmuCtrlIO`, the control core sends commands whose operands, matrix register numbers, shapes, and data types have been determined. CUTE tracks matrix register dependencies between these commands and issues ready tasks to the execution modules. Matrix data remains in CUTE's MatrixReg; compute inputs and outputs do not pass through the control core's scalar register file.

For `C ← C + A × Bᵀ`, the two sources select from four TRs and the read/write destination selects one of four ACCs. Both sources may use the same TR. Block-scaled operations read the scale registers indexed by the source TRs. See [matrix registers](MatrixReg.md) for organization and ports.

TaskController allows tasks with no dependencies and different execution resources to overlap. Reads and writes to the same matrix register are ordered by task age. Once the compute array has consumed the A and B operands, subsequent loads may overwrite them early, allowing the next operands to load while the previous computation drains its pipeline.

## Overall Design {#sec:cute-design}

![CUTE modules, control paths, and data paths](./figure/cute-overview.svg){#fig:cute-overview}

In [@fig:cute-overview], TaskController dispatches committed commands to execution resources. Loaders and storers access HBL2 through LocalMMU and Cute2TL. ADC and BDC read vectors and scales along K. CDC supplies C blocks and writes the results D to the ACC.

Table: CUTE submodules {#tbl:cute-submodules}

| Submodule                       | Function                                                                                                                                     |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| TaskController                  | Command buffering, issue window, matrix register dependencies, execution resource ownership, completion aggregation, and in-order retirement |
| TrXorArray | Single-port TR SRAM array with nibble write masks |
| ScaleMatrixReg | Byte-masked scale storage for each TR |
| AccMatrixReg | Selects physical ACC SRAMs by block row and column parity |
| TL0, TL1, TS0 | Two symmetric TR loaders and one TR storer |
| SL0, SL1, SS0 | Two scale loaders and one scale storer |
| AccMemoryWrapper | AL0 loads or clears an ACC and AS0 stores it |
| ADataController, BDataController | Fetch operands by block coordinates and retain reused or stalled operands |
| CDataController | Generates block coordinates and controls ACC updates and outstanding blocks |
| MatrixTE/FReducePE              | A P×P PE array (default 8×8); A is broadcast along each row and B along each column, and each PE computes a vector dot product plus C          |
| LocalMMU                        | Access-stream arbitration, transaction ID allocation and source-tag encoding, and response routing                                           |
| Cute2TL                         | Converts internal memory requests to TileLink requests and merges matrix read data with ordinary acknowledgements                            |

LocalMMU forwards request addresses directly to Cute2TL and handles request arbitration and transaction IDs. The control-core MLSU translates the command base address; the loader uses it to generate each row's request addresses. Cute2TL uses a separate `matrix_data_in` channel for matrix read data, and request IDs pass through HBL2 extension fields. See [Memory Interface and System Integration](Integration.md) for interface details.

## Configuration parameters {#sec:cute-parameters}

H and T specify register geometry, P and R specify array geometry, and D denotes external bytes per beat. Table defaults and instance sizes in the diagrams refer to `DefaultMatrixConfig`. See [Configuration space](Configuration.md) for standalone IP parameters, joint constraints and derivations.

Table: CUTE parameters and resources {#tbl:cute-default-params}

| Parameter or resource | Integrated range or expression | Default | Meaning |
| --- | --- | --- | --- |
| H | 128, 256 | 128 | TR rows and ACC side length |
| T | 64, 128 B | 64 B | TR row width |
| P | 4, 8 | 8 | PE array side length and logical memory ports |
| R | 32, 64 B | 32 B | Reduction width per operand per PE |
| D | 64 B | 64 B | Matrix transfer size in XSAI |
| TR | 4 × HT B | 4 × 8 KiB | Shared by A and B |
| Scale | 4 × HS B | 4 × 1 KiB | S depends on the enabled scaled formats |
| ACC | 4 × 4H² B | 4 × 64 KiB | 32 bits per element |

Table: Integrated matrix configurations {#tbl:cute-profiles}

| Configuration | PE array | L2 banks | TL0 / TL1 / AL0 / TS0 / AS0 | Matrix prefetch |
| --- | --- | --- | --- | --- |
| DefaultMatrixConfig | 8×8 | 8 | L / L / L / L / L | On |
| DefaultMatrixOnlyPrefetchConfig | 8×8 | 8 | L / L / L / L / L | Matrix only |
| DefaultMatrixNoPrefetchConfig | 8×8 | 8 | L / L / L / L / L | Off |
| DefaultMatrixMediumBandWidthConfig | 8×8 | 8 | L / L / 2 / L / 8 | Off |
| DefaultMatrixFullBandWidthConfig | 8×8 | 8 | 8 / 8 / 8 / 8 / 8 | Off |
| MinimalMatrixConfig, TinyMatrixConfig | 4×4 | 2 | L / L / L / L / L | Off |

All listed presets use H=128, T=64 B and R=32 B. L denotes a legacy unit and a number denotes the parameterized channel count. Minimal and Tiny both use a 512 KiB L2 and support both same-format FP8 operations and BF16. Minimal also supports INT8/UINT8. Neither includes scale storage. See [matrix loads and stores](MemoryLoader.md) for channel constraints.

`FpgaDiffDefaultMatrixConfig`, `FpgaDiffMinimalMatrixConfig` and `FpgaDiffTinyMatrixConfig` add FPGA DiffTest interfaces to Default, Minimal and Tiny respectively, retaining the corresponding arrays, precisions, memory channels and prefetch settings.

## Supported precisions and peak throughput {#sec:cute-types}

The ten Boolean groups in `MatrixIsaParams` are all enabled by default. `FpeOp` gives hexadecimal PE codes. Integer codes are ordered signed × signed, signed × unsigned, unsigned × signed and unsigned × unsigned. G counts elements per scale on each side.

Table: Matrix multiply-accumulate precisions and throughput per array {#tbl:cute-default-types}

| A, B → C, D | Enable flag | FpeOp | G | (Elements per PE L, max K) | Default (L, Kmax) | MAC/cycle | Default MAC/cycle |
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

Unscaled integers permit all four signedness combinations at each width. All other operations require identical A and B formats. MXINT4, for example, takes 4-bit integer inputs and accumulates scaled groups into FP32. See [MCfgGen](../backend/CtrlBlock/MCfgGen.md) for encoding and legality checks.

For w stored bits per source element, `L=8R/w` and `Kmax=8T/w`. With a full pipeline accepting one block per cycle, each PE produces one L-term dot product plus C. Count a multiply and an add as two operations, excluding scaling. Peak throughput is `2P²L` operations/cycle or `2P²L × f / 1000` TOPS (TFLOPS for floating point) at a CUTE clock of f GHz. Precisions share the array and their peaks cannot be added.

Table: Peak operations per cycle by array configuration {#tbl:cute-array-peak}

| w | Expression | P=4, R=32 | P=4, R=64 | P=8, R=32 (default) | P=8, R=64 |
| --- | --- | --- | --- | --- | --- |
| 4 | 4P²R | 2048 | 4096 | 8192 | 16384 |
| 8 | 2P²R | 1024 | 2048 | 4096 | 8192 |
| 16 | P²R | 512 | 1024 | 2048 | 4096 |
| 32 | P²R/2 | 256 | 512 | 1024 | 2048 |

Use only rows for enabled precisions. Tiny, for example, peaks at 512 BF16 operations/cycle. A nonempty task performs `2MNK` useful operations. Utilization accounting only for edge blocks is `MNK / (ceil(M/P) × ceil(N/P) × ceil(K/L) × P²L)`. Operand stalls, ACC conflicts, pipeline fill and drain further reduce sustained throughput.

## Shape and Access Boundaries {#sec:cute-limits}

M and N are bounded by H (128 by default) and rounded up to P×P blocks (8×8 by default). K masks the final reduction block. Any zero dimension completes immediately. See [@sec:cute-compute-shape] [Compute shape](Compute.md#sec:cute-compute-shape) for traversal and writeback.

Load masks control register updates and reduction masks control PE inputs. Stores use full-line writes to HBL2, so tiling must also respect the [@sec:cute-store-boundary] [store constraints](MemoryLoader.md#sec:cute-store-boundary).

## Chapter Organization {#sec:cute-chapters}

- [Configuration space](Configuration.md) defines independent inputs, system constraints and derived quantities.
- [Task Control: TaskController](TaskController.md): command input, dependency masks, issue, completion, and Release.
- [Matrix registers](MatrixReg.md) describes TR, scale and ACC layouts and access timing.
- [Matrix Loads and Stores: MemoryLoader](MemoryLoader.md): ordinary loads, transposition, zeroing, result rearrangement, and parameterized channels.
- [Compute Data Path](Compute.md) describes traversal, broadcasting and the FPE pipeline.
- [Matrix Multiply-Accumulate Numerical Specification](Numerics.md) defines operand formats, reduction precision, rounding points and differential examples.
- [Memory Interface and System Integration](Integration.md): request IDs, TileLink extensions, return paths, and synchronization boundaries.
- [Performance Events and Debugging](Performance.md): hardware event meanings, counting semantics, and task tracing.

## Implementation References {#sec:cute-sources}

This chapter corresponds to [XSAI DefaultMatrixConfig](https://github.com/OpenXiangShan/XSAI/blob/1476228a3715/src/main/scala/top/Configs.scala), [CUTE parameter definitions](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTEParameters.scala), and [CUTE top-level connections](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala).

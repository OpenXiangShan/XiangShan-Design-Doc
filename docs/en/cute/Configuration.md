# CUTE configuration space {#sec:cute-config}

## Configuration entry points {#sec:cute-config-input}

To generate a CUTE instance, select register and array geometry, precisions, memory channels and control parameters in `CuteProfile`. The host supplies `CuteParams` through `CuteParamsKey`. In XSAI, `CuteProfileKey` selects the same profile for the core and CUTE. `MatrixCuteConfig.withPrefetch` selects prefetch sources and `bind` checks each core and binds its L2, DiffTest and prefetch interfaces.

Defaults below refer to `CuteProfile.DefaultPrefetch` as bound by `DefaultMatrixConfig`. The bare `CuteProfile()` constructor gives `H=128, T=64, P=4, R=64` with no MMA types or prefetch source. `CuteParams()` uses a 64 B beat and four L2 banks. `CuteProfile.Default` has the integrated default geometry and precisions with no matrix prefetch selection.

## Register and array geometry {#sec:cute-config-geometry}

Table: Geometry and host interfaces {#tbl:cute-config-geometry}

| Symbol | Parameter | Standalone construction constraints | Integrated values | Default |
| --- | --- | --- | --- | --- |
| H | `Tensor_MN` | `128 × 2^a` rows | 128, 256 | 128 |
| T | `Tensor_K` | `64 × 2^b` B | 64, 128 B | 64 B |
| P | `Matrix_MN` | `2^c`, `4 ≤ P ≤ H`, divides H and D | 4, 8 | 8 |
| R | `ReduceWidthByte` | 32, 64 B, divides T | 32, 64 B | 32 B |
| D | `outsideDataWidth / 8` | 32, 64 B, `R ≤ D ≤ T` | 64 B | 64 B |
| B | `L2NBanks` | Positive power of two, `B ≤ 8` for address banking | 1, 2, 4, 8 | 8 |

a, b and c are nonnegative integers. A standalone instance using the full command, MMA and memory paths must also satisfy the following conditions. These bounds follow from generator and datapath analysis. Constructor checks alone do not establish full functionality.

1. The 9-bit `Mtilex` must represent H rows and 2T packed e4 elements for whole-register transfers. Thus `H ≤ 511` and `2T ≤ 511` even with INT4 MMA disabled. Let `U=H/P` and `Q=T/R`. Transpose tags require `UQ > 2`. Defaults are U=16 and Q=2.
2. An ACC beat spans `D/(4P)` words, a positive integer. The parameterized TL write router receives P lanes and supports 1, 2, 4 or 8. Use `P ∈ {4,8}` to allow either loader implementation. Standalone `(D,R)` pairs are `(32,32), (64,32), (64,64)`. The 512-bit matrix return in `Cute2TL` permits only the last two pairs.
3. With legacy TL only, standalone `P=16` at `D=64` also meets the ACC word-width constraint. This case cannot use parameterized TL or pass `validateForCore`. Legacy preset names and isolated module parameters do not establish integrated support.
4. LocalMMU uses `log₂B` address bits starting at bit 6, or zero for B=1. The scheduler has only `log₂P` physical-input bits. For `B>P`, multiple banks share a scheduling index and the return side arbitrates. For `B<P`, some return ports are idle. With 32 B standalone beats, bank selection still starts at bit 6.

For full transfers with interchangeable loaders, H, T and P each have two choices. This gives `2×2×2×3=24` standalone geometries and 16 integrated geometries. These counts exclude B, precisions and channel options and do not imply full-core simulation of every combination.

## Precision selection and derived quantities {#sec:cute-config-derived}

Select `isa` by group from [@sec:cute-types] [Supported precisions](index.md#sec:cute-types). The ten independent core flags give `2^10−1=1023` nonempty selections for MMA. All 18 opcodes are enabled by default. With `fpeOps=None` the flags generate the opcode set. A standalone PE accepts an explicit `Some(set)`. In a core it must match the full groups expanded from the flags. `enableFp8Fp16`, `enableFp8Bf16` and `enableFp16Fp16` must all be false. `MatrixTE` fixes `ResultWidthByte=4`. Internal MXFP6 codes 1a and 1b have no integrated precision selection.

H, T, P, R and `isa` determine register capacity, peak throughput by precision and reduction boundaries. There are four TRs and four ACCs. T and `isa` determine the presence and capacity of scale storage per TR. D, B and channel counts affect data supply without changing PE arithmetic.

A scale row occupies S bytes, sized for the largest enabled requirement. Take the first applicable case below. Disabling all scaled formats removes the scale arrays and transfer units.

```text
S = T / 8   if NVFP4
    T / 16  else if MXFP4 or MXINT4
    T / 32  else if MXFP8
    0       otherwise
```

Table: Derived quantities per core {#tbl:cute-config-derived}

| Quantity | Expression | Default |
| --- | --- | --- |
| TR row and register length (bits) | `TRLEN=8T`, `TLEN=8TH` | 512, 65536 |
| ACC row and register length (bits) | `ARLEN=32H`, `ALEN=32H²` | 4096, 524288 |
| Rows and result width | `ROWNUM=H`, `MELEN=32` | 128, 32 |
| Scales per row and reserved per block | `S`, `S/Q` | 8, 4 |
| PE scale bus per operand | `8 × (R/8)` bits, `L/G` B used | 32 bits |
| Logical banks per TR or ACC | P | 8 |
| TR and ACC depth per logical bank | `UQ`, `U²` | 32, 256 |
| A or B read size and C or D block size | `PR` B, `4P²` B | 256 B, 256 B |
| Maximum iterations per MMA | `U²Q` | 512 |
| Axis, reduction and iteration counter widths | `ceil(log₂(x+1))`, `x=U,Q,U²Q` | 5, 2, 10 bits |
| Total register capacity | `4H(T+S+4H)` B | 292 KiB |

## Control, memory and queues {#sec:cute-config-control}

Table: Control and memory parameters {#tbl:cute-config-control}

| Parameter | Values and conditions | Default |
| --- | --- | --- |
| `TaskCtrlIssueWindowDepth` (W) | 4, 8, 16. Command FIFO depth W, slot width `log₂W`, wait masks W bits each | 16, 4 bits, 16 bits |
| `MsyncRegs` (J) | 8, 16, 32. Release index width `log₂J`, completion vector width J | 32, 5 bits, 32 bits |
| `channels` | TL0, TL1, AL0, TS0 and AS0 each take L or a divisor of P in 1, 2, 4, 8. AL0 and AS0 must both be L or both numeric | `TL0LTL1LAL0LTS0LAS0L` |
| `abBatchSchedule` | `Natural`, `Rotate(o)`, `Permute(o,m)`, integers `o ≥ 0, m > 0` | `Rotate(1)` |
| `LLCSourceMaxNum` (X) | Positive power of two. LocalMMU allocates X slots with a `log₂X+1` bit ID field | 64, 7 bits |
| `MemorysourceMaxNum` (Y) | Positive power of two. Legacy AL0 lookup depth `max(X,Y)` must be at least 2 for indexing | 64, depth 64 |
| `AccLoader0ReadFromMemoryFIFODepth` (Fₐ) | Positive power of two, at least 2 for legacy AL0. The shared fill table has Fₐ entries. Each bank index ring for ordinary loads has Fₐ−1 usable slots | 4, with 3 usable slots per ring |
| `TrLoadResponseFifoDepth` | Positive integer, response FIFO per write lane in parameterized TL | 2 |
| `AccLoader0FillQueueDepth` | Positive integer, data and metadata queue depth for parameterized AL0 fills | 2 |
| `ResponseBridgeQueueDepth` | Positive integer, queue depth in parameterized response bridges | 8 |
| `EnableOmegaInputQueue` | Boolean, buffers Omega network inputs | true |
| `AccStorer0DirectAckCountMode` | Boolean, parameterized AS0 counts ACKs directly or receives them via the bridge | true |

The host address space determines `MMUAddrWidth` (64 bits by default). The command base and stride each occupy 48 bits. The internal width must cover the base, stride and last byte of each access. For a maximum A it needs at least `ceil(log₂(A+1))` bits and must cover the bank-select bits. XSAI retains 64 bits. `TrLoader0ReadFromMemoryFIFODepth` and `TrLoader1ReadFromMemoryFIFODepth` default to 4 each. Construction requires positive powers of two and at least 2 for the corresponding legacy path. `TrLineLoader` bypasses buffering on a single lane and uses `TrLoadResponseFifoDepth` on multiple lanes, so these two compatibility fields do not resize queues.

L selects legacy logic. Numeric 1 still selects parameterized logic. When AS is omitted in `A…B…CL…CS…[AS…]`, TS0 inherits the numeric width of TL0, taking 1 for legacy TL0. SL0, SL1 and SS0 each have one lane when S is nonzero. See [@sec:cute-parameterized-loader] [Parameterized loaders](MemoryLoader.md#sec:cute-parameterized-loader) for response handling.

For a numeric width c, partition P logical banks into c contiguous groups. Bank i belongs to `floor(i/(P/c))`. TL, AL and bridged AS select at most one request per group per cycle. Responses queue by destination bank. Each bridge has P destination queues of depth `ResponseBridgeQueueDepth` and optionally P input queues of depth 2. In the full-bandwidth profile P=c=8, each group has one bank, with 64 destination slots and 16 input slots per bridge. Default legacy paths use arbiters.

Only non-transposed loads from memory with `P=B=8` and numeric TL width 8 can reorder full row groups. For `n=floor(rows/P)`, full group i maps to i in natural order, `(i+o) mod n` for rotation and `(i×m+o) mod n` for permutation. Non-coprime m and n select natural order. Skip this step if there are no full groups. A partial group retains its original order. Default legacy TL paths do not rotate.

## Prefetch, clocks and debug {#sec:cute-config-host}

Table: Host bindings and clock crossing parameters {#tbl:cute-config-host}

| Parameter | Values or derivation | Default |
| --- | --- | --- |
| `prefetch` | `None` or `Some(CutePrefetch(...))`. Boolean `matrixOnly` selects exclusive use of matrix prefetch | Enabled, `matrixOnly=false` |
| `inflightEntries` | `CutePrefetch` requires a positive integer. `MatrixPrefetchQueue` requires a power of two of at least 2. The maximum depth across selected L2 sources must satisfy the same condition | 32 |
| `cdc.enable` | Boolean, overridden by `--enable-accelerator-cdc` and `--disable-accelerator-cdc` | false |
| `cdc.command`, `completion`, `matrixData`, `tileLink` | Each depth is a positive power of two, `sync ≥ 2`, Boolean `safe` and `narrow` | Depths 4, 4, 2, 8, `sync=3, safe=true, narrow=false` |
| `cdc.perfSnapshot` | Depth fixed at 1, `sync ≥ 2`, Boolean `safe` | `sync=3, safe=true` |
| `Debug` | Eight Boolean debug flags for global, ADC, BDC, CDC, TL0, TL1, ACC transfers and MAC | All off |

`EnableMatrixPrefetch` follows the final L2 source list. XSTile directly wires `matrixPrefetch`. Disable matrix prefetch for unrelated clocks or provide a separate crossing. The core debug option `EnableDifftest` defaults to false and can be set with `--enable-difftest`. Only CUTE with both DiffTest and independent clocks generates `DifftestAsyncClockName=Some("cute_hart_<HartId>")`. DiffTest sets `CONFIG_DIFF_MMA_REDUCE_WIDTH_BYTES` to R. Models must use it for [reduction boundaries](Numerics.md).

Software can read T from `trlenb` and H from `tlenb/trlenb`. Instances of equal capacity can differ in P, R and enabled precisions. The capacity CSRs alone cannot identify reduction boundaries. Supply R and the enabled precisions to the reference model.

## Example configuration {#sec:cute-config-example}

The following `CuteProfile.Default` variant retains all precisions and selects a 4×4 array with 64 B reductions.

```scala
val profile = CuteProfile.Default.copy(
  Tensor_MN = 256, Tensor_K = 128, Matrix_MN = 4, ReduceWidthByte = 64
).withChannels("TL02TL12AL02TS04AS04")
profile.validateForCore()
```

Here `U=64, Q=2, S=16`. Each TR, Scale and ACC occupies 32, 4 and 256 KiB respectively. FP16 has `L=32`, `Kmax=64` and a peak of 512 MAC/cycle. An eight-lane TS0 would exceed P. Increasing T alone to 256 B would require 512 e4 elements per row, exceeding the command field.

## Implementation references {#sec:cute-config-sources}

[CUTEParameters.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTEParameters.scala) · [CUTETOP.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala) · [Configs.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a3715/src/main/scala/top/Configs.scala) · [Parameters.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a3715/src/main/scala/xiangshan/Parameters.scala) · [XSCuteTop.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a3715/src/main/scala/cutewrapper/XSCuteTop.scala)

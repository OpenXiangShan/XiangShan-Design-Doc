# Matrix Loads and Stores: MemoryLoader {#sec:cute-loader}

## Design Specifications {#sec:cute-loader-spec}

MemoryLoader moves data between memory and the [matrix registers](MatrixReg.md). Using the notation in [Configuration space](Configuration.md), one beat carries D bytes (64 B with HBL2). Loads update masked positions and stores use full-mask PutFullData.

## Overall Design {#sec:cute-loader-design}

![Matrix load, rearrangement and store paths](./figure/cute-loaders.svg){#fig:cute-loaders}

In [@fig:cute-loaders], either TL0 or TL1 can load A or B in ordinary or transposed order. SL0 and SL1 load scales. AL0 loads ACC. TS0, SS0 and AS0 write TR, scales and ACC back to memory, respectively. TaskController prefers TL0 and SL0 when available.

Each unit captures its configuration on the task handshake. After the last load request, responses may still be in flight or waiting for a register write. After the last store request, all write acknowledgments must arrive. A completion handshake releases the resource. See [TaskController](TaskController.md) for dependencies and memory ordering.

## TR Loads {#sec:cute-tr-load}

### Address Generation {#sec:cute-tr-address}

Ordinary A and B occupy M×K and N×K elements in memory. Transposed layouts occupy K×M and K×N. Let r be the memory row, b the beat within the row, L the contiguous element count and w the element width in bits. Base and stride use bytes. See [MLSU](../memblock/LSU/MLSU.md#tbl:MLSU-source-layout) for the instruction fields.

```text
rowBytes = ceil(L * w / 8)
beats    = ceil(rowBytes / D)
address  = base + r * stride + b * D
```

The legacy implementation uses one request port. Groups contain up to P rows (default 8). Traverse rows for each beat, then advance the beat, then the group. Reads fetch a full beat, including at the tail. Zero rows or beats complete immediately.

### Response and Fill {#sec:cute-tr-fill}

Single-channel requests encode register coordinates, a last-beat flag and XOR exchange control in SourceID. Each response recovers its own position. Memory element `(r,c)` maps to TR position `(r,c)` for an ordinary load and `(c,r)` for a transpose load. Both use the same line scatter path.

The tail mask has nibble granularity. For example, 65 e4 elements occupy 33 B and update only the low nibble of the last byte. Masked positions retain their values. The remaining transfer count starts at `rows × beats` and decreases by the number of `lines.fire` handshakes each cycle. Completion follows the last register write.

## Scale Loads and Stores {#sec:cute-scale-transfer}

Each scale occupies 1 B. Ordinary layout stores groups within a row. Transposed layout stores rows within a group. `ScaleWalk` tracks an outer coordinate and an inner offset, splitting at the nearest row end, cache-line boundary or register fragment boundary. SL reads aligned cache lines and selects valid bytes by offset.

For ordinary layout, consecutive short rows can share a beat when the base is aligned and stride equals the scale count per row. Full rows of S scales with `0<S<D` pack up to `D/S` rows per beat (default 64/8=8). SS0 collects fragments and issues a write on a full beat or task end. It buffers outstanding synchronous reads under downstream stalls.

## ACC Loads and Stores {#sec:cute-acc-transfer}

### Loads {#sec:cute-acc-load}

AL0 loads e32 with the base and multi-row stride aligned to D bytes (default 64 B). A response has `D/4` elements in `D/(4P)` pieces (default 16 elements in two pieces). Ordinary loads distribute across block columns and transposed loads across block rows, writing up to two pieces at a time.

After transposition, source `(r,c)` selects `bank=c%P`, `lane=r%P` and block `(floor(c/P),floor(r/P))` (default P=8). Parity mapping allows the two slots to write different SRAMs in one cycle. The final byte mask preserves unwritten lanes.

### Stores {#sec:cute-acc-store}

Legacy and parameterized AS0 share `driveAccStore`. Ordinary stores concatenate `D/(4P)` adjacent block words from one bank (default 2). Transposed stores gather one lane across banks to form D bytes (default 64 B) in column order. Reads check output queue space. The send cursor generates addresses after enqueue. Request and ACK handshakes increment separate counters.

Let `z=D/(4P)`. Each read grant provides `min(2,z)` words per bank. A beat requires `ceil(z/2)` grants, one by default. For P=4 and D=64 B, the first half is buffered until the second grant returns the other half.

### Store Boundaries {#sec:cute-store-boundary}

These conditions refer to memory rows after transpose selection. Nonempty stores require a D-byte aligned base (default 64 B). For multiple rows with whole-beat stride, align stride to D bytes and avoid overlap.

Table: Matrix store constraints {#tbl:cute-store-limits}

| Unit | Contiguous dimension and stride | Default configuration | Empty task |
| --- | --- | --- | --- |
| TS0 | Row length a multiple of `8D/w` elements | Multiples of 128, 64, 32, 16 for e4, e8, e16, e32 | Complete immediately |
| AS0 | N normally or M when transposed a multiple of `D/4` | Multiple of 16 e32 elements | Assertion |
| SS0 ordinary | Compact stride equal to row bytes or D-byte aligned rows | Compact or 64 B aligned | Complete immediately |
| SS0 transposed | Row bytes and stride multiples of D | Multiples of 64 B | Complete immediately |

TS0 and AS0 do not support partial tail writes. Ordinary SS0 zero-fills unused bytes in the last compact beat or at the end of each separately stored row. Reserve space for the full writes. For example, nine rows of eight scales with an 8 B stride write two cache lines, with 56 zero bytes at the end of the second. CUTE checks these requirements with assertions. Violations do not raise precise MLSU exceptions.

## Register Zeroing {#sec:cute-zero}

ZeroTr generates zeros locally in TL and the associated SL and waits for both to finish. ZeroAcc uses AL0 to clear the entire ACC. Zeroing covers the full register capacity without accessing HBL2.

## Parameterized Loaders {#sec:cute-parameterized-loader}

`LoaderBridgeChannelConfig` specifies TL0, TL1, AL0, TS0 and AS0 in order. `L` selects legacy. A numeric width of 1, 2, 4 or 8 selects a parameterized path and must divide `Matrix_MN`. AL0 and AS0 must both be legacy or both parameterized. Their numeric widths may differ. SL0, SL1 and SS0 use fixed single-channel implementations.

Table: Parameterized memory paths {#tbl:cute-parameterized-loaders}

| Path | Requests and responses | Depth or mode defaults for parameterized paths |
| --- | --- | --- |
| TL0, TL1 | Each has P independent row cursors and P response FIFOs of depth `TrLoadResponseFifoDepth`. Conflicting physical writes arbitrate | 8 FIFOs per loader, depth 2 |
| AL0 | P banks maintain request progress and data and metadata queues of depth `AccLoader0FillQueueDepth`. Supports transpose | 8 banks, depth 2 |
| TS0 | Issue TR writes at the configured width and receive ACKs on P lanes | 8 ACK lanes |
| AS0 | Independent banks for ordinary stores, coordinated reads for transpose. `AccStorer0DirectAckCountMode` selects the ACK path | Count ACKs directly |

`ResponseChannelBridge` uses the response ID to route through the Omega network to a per-bank queue of depth `ResponseBridgeQueueDepth` (default 8). Path conflicts and full queues cause backpressure. See [Memory interface and integration](Integration.md) for arbitration and response IDs.

## Implementation References {#sec:cute-loader-sources}

[TrMemoryLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TrMemoryLS.scala) · [ScaleMemoryLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/ScaleMemoryLS.scala) · [AccMemoryLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/AccMemoryLS.scala) · [MultiChannelTrMLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/MultiChannelTrMLS.scala) · [MultiChannelAccMLS.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/MultiChannelAccMLS.scala) · [ResponseChannelBridge.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/ResponseChannelBridge.scala)

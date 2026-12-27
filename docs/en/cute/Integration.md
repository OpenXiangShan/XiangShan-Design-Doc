# Memory Interface and System Integration {#sec:cute-integration}

## Interface List {#sec:cute-interfaces}

CUTE's control input and matrix data accesses connect to the control core and HBL2, respectively. The control core decides when to deliver matrix commands to CUTE; TaskController inside CUTE decides when each command's data operation starts and completes. The connected cache system handles memory coherence; LocalMMU only organizes access streams within CUTE.

Table: CUTE top-level and adapter interfaces {#tbl:cute-integration-io}

| Interface | Direction and handshake | Function | Default |
| --- | --- | --- | --- |
| `ctrl2top.amuCtrl` | Core → CUTE, Decoupled | Asynchronous commands and operands | 1 port |
| `ctrl2top.mrelease` | CUTE → core, Decoupled | J-bit synchronization completion vector | 32 bits |
| `mmu2llc.Request` | CUTE → Cute2TL, P Decoupled ports | Address, operation, 8D data bits, D mask bits, 64-bit SourceID and matrix attributes | 8 ports, 512 data bits |
| `mmu2llc.Response` | Cute2TL → CUTE, P Decoupled ports | 64-bit SourceID, 8D data bits and coherence attribute | 8 ports, 512 data bits |
| `Cute2TL.node` | P independent TileLink clients | 64 B Get/PutFullData and ordinary responses | 8 clients |
| `Cute2TL.matrix_data_in` | HBL2 → Cute2TL, P Decoupled ports | 512 matrix data bits and 64 source bits per port | 8 ports |
| `perf` | CUTE → core | 9 backend and 12 memory events, registered at the top | 21 events |
| `matrixPrefetch` | Optional, CUTE → HBL2 | Descriptors and task status | Enabled |

See [Configuration space](Configuration.md) for notation. XSTile connects B cache outputs to P matrix inputs. For `B≤P`, ports pair directly and spare inputs are invalid. For `B>P`, each group of `B/P` consecutive outputs shares an arbiter. With a shared clock the matrix return interface carries at most `64×min(B,P)` B per cycle (default 512 B), subject to cache service, arbitration and stalls.

Each default legacy unit uses internal request port 0. Parameterized units can present multiple candidates. See [@sec:cute-parameterized-loader] [Matrix Loads and Stores](MemoryLoader.md#sec:cute-parameterized-loader) for channel configuration.

## LocalMMU Request Arbitration {#sec:cute-localmmu}

`CollisionAwareLocalMMUScheduler` considers eight sources in the following priority order.

```text
AL0 > TL0 > SL0 > TL1 > SL1 > AS0 > TS0 > SS0
```

The request lane identifies the issuing port, `physicalInput` is the L2 bank selected by the address, and `returnBank` identifies the response destination extracted from the original ID. These may differ. The scheduler resolves port conflicts among candidates. For streams with route checks it selects one candidate per physical input, checks Omega path compatibility and maps survivors back to request lanes.

Only a request handshake transfers ownership and consumes an allocated ID. Combinational grants and candidate IDs can change while stalled. Return ports still apply backpressure through ready when responses contend.

The control-core MLSU writes the translated physical base address into the command's `baseAddr`. The loader adds row stride and beat offsets to that address, and LocalMMU forwards the generated request address directly downstream. The upstream configuration field named `BaseVaddr` also holds the address supplied by the command; CUTE has no internal TLB or PTW, and subsequent row and beat accesses must lie within the valid physical address ranges provided by the system.

## Transaction IDs {#sec:cute-transaction}

### Source Tags {#sec:cute-source-tag}

LocalMMU distinguishes access streams with the low three bits of SourceID, retaining the stream's original transaction ID in the upper bits:

```text
encodedSourceId = (origId << 3) | sourceTag
```

Table: LocalMMU source tags {#tbl:cute-source-tags}

| Access stream | sourceTag |
| ------------- | --------- |
| TL0 | 0 |
| TL1 | 1 |
| AL0 | 2 |
| AS0 | 3 |
| SL0 | 4 |
| SL1 | 5 |
| TS0 | 6 |
| SS0 | 7 |

The issuing unit determines the tag. For example, LoadB uses tag 0 on TL0 and tag 1 on TL1. The return path demultiplexes on the low three bits before restoring the unit's ID.

### Allocated and Self-Encoded IDs {#sec:cute-source-id}

Legacy AL0 and AS0 set `UseAllocatedSourceID` and share a busy table of `LLCSourceMaxNum` entries (default 64). At most one ID is allocated per cycle, taking the highest free slot and recording the source. `origId[60]` marks allocation and maps to `AmeIndex[63]` after tagging. Response handshakes reclaim IDs.

TR, scale and parameterized ACC paths encode their own IDs. Loads may encode row, beat and write position. Stores use IDs to associate acknowledgments. Both schemes use `AmeIndex`.

## Cute2TL Request Conversion {#sec:cute-tilelink}

Cute2TL creates one `TLClientNode` for each of the P channels (default 8). Every client's TileLink `source` range is `IdRange(0,1)`, and request source is fixed at 0. The true 64-bit ID needed to distinguish multiple in-flight CUTE requests is carried by the TileLink user field `AmeIndex`.

Each read request becomes one 64 B Get, and each write request becomes one 64 B PutFullData. Write masks must be all ones, which the adapter checks with an assertion. Partial-byte MatrixReg updates occur inside loaders; the external write interface covers the entire 64 B transfer.

Table: TileLink matrix extension fields {#tbl:cute-tl-fields}

| Field               | Generation rule and use                                                                                        |
| ------------------- | -------------------------------------------------------------------------------------------------------------- |
| `AmeIndex`          | Holds the complete `RequestSourceID` and returns through the response path to recover the original transaction |
| `MatrixKey`         | Binary `11` for C reads; `01` for other matrix requests, including C stores                                    |
| `ReqSource`         | Marks `MatrixRead` or `MatrixWrite` for cache request-source statistics                                        |
| `MatrixPrefetchTag` | Enabled by default, associates demand accesses with descriptors by valid bit, stream and task ID |

`MatrixIsAcc && !RequestType_isWrite` selects the `11` encoding for C reads; C stores use `01`. `MatrixPrefetchTag` travels into the cache with the request, while `MatrixTraceTag` remains in Cute2TL's debug records for task correlation.

## Read Data Return and Acknowledgement Merging {#sec:cute-responses}

HBL2 returns matrix read data through the separate `matrix_data_in`, carrying 512-bit data and a 64-bit source. TileLink channel D provides ordinary acknowledgements and `AmeIndex`. Cute2TL merges these two paths into an internal `MMUResponseIO` on each channel.

If matrix data is present in the current cycle, its source and data take priority, and TL-D ready is deasserted. Otherwise, TL-D `AmeIndex` supplies the response ID. Internal response ready backpressures the selected path. C store ACKs require only an ID and do not consume matrix read data.

Cute2TL's `ReseponseData` connects directly to `matrix_data_in.data`, while TL-D supplies acknowledgement IDs, so HBL2 must return read data according to the matrix extension protocol. See the XSAI integration section of [L2 Cache](../cache/l2cache/CoupledL2.md) for cache-side requests, return Hint pairing, and data organization.

For example, TL1 encodes destination coordinates in an ordinary A load ID. LocalMMU appends tag 1. HBL2 returns data and the ID, Cute2TL merges responses and LocalMMU routes the result to TL1. TL1 scatters the line into TR according to the returned coordinates and completes after all valid fragments have been written.

## Address, Coherence, and Exception Boundaries {#sec:cute-address-boundary}

All Cute2TL requests enter the same group of TileLink clients; `RequestConherent` does not select the bus. Returned coherence attributes are fixed true, and noncoherent SourceID interface valid is fixed false; HBL2 handles cache coherence behavior.

The core handles translation exceptions. Internal responses carry data, SourceID and coherence attributes. Cute2TL does not convert TileLink `denied` or `corrupt` into precise matrix exceptions. Store units retire outstanding transactions on write acknowledgments.

Default external reads and writes transfer 64 B. See [@sec:cute-store-boundary] [Store Boundaries](MemoryLoader.md#sec:cute-store-boundary) for contiguous dimension and stride requirements.

## Accelerator Clock Domain {#sec:cute-clocks}

CUTE shares the core clock by default. `--enable-accelerator-cdc` selects `acceleratorClock` with a local reset and `--disable-accelerator-cdc` restores the shared clock. Commands, Release returns, each matrix read port and TileLink use asynchronous queues or bridges configured by `cdc.command`, `completion`, `matrixData` and `tileLink`, with default depths 4, 4, 2 and 8.

Performance events accumulate as 24-bit deltas per event. While the asynchronous queue stalls, the sender holds the current packet and accumulates newer events separately. The core emits up to 63 per event per cycle and drains the remainder later. Event delivery can therefore occur later than the source cycle.

XSTile still connects `matrixPrefetch` control directly to L2. The asynchronous queues do not cover these signals. Using matrix prefetch with independent clocks requires separate crossing checks.

## Synchronization and Busy State {#sec:cute-sync}

The control core delivers commands to `amuCtrl` after ROB commit. CUTE completes tasks after their data operations finish and retires them in window order. After all older Store ACKs arrive, Release sends a completion vector to the control core, and Fence updates synchronization counters; unrelated Load/Compute tasks may still be running. `macquire` waits for the counter to reach its target, while `mfence` requests scalar SBuffer draining and waits for `sbIsEmpty`; they handle matrix task completion and scalar store ordering, respectively. See [@sec:matrix-sync] [Matrix Synchronization](../backend/FunctionUnit/IntFunctionUnit.md#sec:matrix-sync).

Cute2TL's `idle` is fixed true, independently of task and in-flight access state. TaskController resource-activity events reflect the execution modules' state; software synchronizes through Release and the control-core synchronization register protocol. See [@sec:cute-release] [Release](TaskController.md#sec:cute-release) for its semantics.

## Implementation References {#sec:cute-integration-sources}

[LocalMMU.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/LocalMMU.scala) · [CollisionAwareLocalMMUScheduler.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CollisionAwareLocalMMUScheduler.scala) · [CUTE2YGJK.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTE2YGJK.scala) · [CUTEParameters.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTEParameters.scala) · [CUTETOP.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala) · [XSTile.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/XSTile.scala) · [CuteAsyncCrossing.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/cutewrapper/CuteAsyncCrossing.scala)

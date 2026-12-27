# Performance Events and Debugging {#sec:cute-performance}

## Overall Design {#sec:cute-perf-design}

CUTE combines TaskController task state and LocalMMU request state into `CutePerfToCoreIO` and sends it to the control-core HPM. The interface contains 9 backend events and 12 memory events, each 6 bits wide; the top level delays the entire event group by one cycle. The indices below identify positions in CUTE's local interface; the control core maps these inputs to HPM counters through event-selection logic.

Task events record task occupancy, completion, and retirement; request events record external requests that handshake downstream of LocalMMU. One task may generate multiple requests, and multiple modules may be active in the same cycle. The control core commits a matrix instruction before delivering its command; CUTE completion and retirement events occur during subsequent asynchronous execution.

## Backend Events {#sec:cute-perf-backend}

Table: CUTE backendEvents {#tbl:cute-backend-events}

| Local index | Source         | Counting semantics                                                                     |
| ----------- | -------------- | -------------------------------------------------------------------------------------- |
| 0           | `ownedWork`    | Cycles with a valid command FIFO head or nonempty issue window                         |
| 1           | `retire`       | Counts 1 when a window-head task retires                                               |
| 2           | `compDone`     | Counts 1 when CDC finishes writeback and Compute completes overall                     |
| 3 | `releaseDone` | One per Release return handshake |
| 4           | `mteActive`    | Cycles when the Compute FU tracker is busy                                             |
| 5           | `mmaNonfpDone` | Counts 1 when a non-floating-point Compute completes                                   |
| 6           | `mmaFp16Done`  | Counts 1 when an FP16×FP16→FP32 Compute completes                                      |
| 7           | `mmaBf16Done`  | Counts 1 when a BF16×BF16→FP32 Compute completes                                       |
| 8           | `mmaTf32Done`  | Counts 1 when a TF32×TF32→FP32 Compute completes                                       |

`mteActive` counts cycles with the Compute FU tracker busy, covering data-supply waits, active computation, and pipeline draining. `ownedWork` counts cycles with a valid command FIFO head or nonempty issue window, covering task waiting, execution, and waiting for retirement.

The default configuration supports FP16, BF16 and TF32. `mmaNonfpDone` tests `!isfp` and excludes MXINT4 with FP32 accumulation. FP8 and block-scaled operations contribute to `compDone` and require task traces for a type breakdown.

## Memory Events {#sec:cute-perf-memory}

Table: CUTE memEvents {#tbl:cute-mem-events}

| Local index | Source           | Counting semantics                                                                         |
| ----------- | ---------------- | ------------------------------------------------------------------------------------------ |
| 0 | `trLoader0Done` | TL0 completion |
| 1 | `trLoader1Done` | TL1 completion |
| 2 | `accLoader0Done` | AL0 completion |
| 3 | `storeDone` | TS0, SS0 or AS0 completion |
| 4 | `trLoader0Active` | TL0 busy cycles |
| 5 | `trLoader1Active` | TL1 busy cycles |
| 6 | `accLoader0Active` | AL0 busy cycles |
| 7 | `accStorer0Active` | AS0 busy cycles |
| 8           | `rdReq`          | Counts 1 if at least one LocalMMU downstream read request handshakes in the current cycle  |
| 9           | `wrReq`          | Counts 1 if at least one LocalMMU downstream write request handshakes in the current cycle |
| 10          | `rd32BReq`       | Sum of `popcount(RequestMask)>>5` over all read requests that handshake                    |
| 11          | `wr32BReq`       | Sum of `popcount(RequestMask)>>5` over all write requests that handshake                   |

Both TL0 and TL1 execute ordinary or transposed A/B loads and ZeroTr. AL0 also executes ZeroAcc. Zeroing generates only internal activity and completion events. SL0 and SL1 have no separate load completion events. `storeDone` covers all three store paths while `accStorer0Active` counts AS0 only. See [HPM](../backend/HPM.md) for core event names and order.

`rdReq` and `wrReq` OR the channel handshakes to count cycles with requests. The 32 B events count each channel separately and sum the contributions. Each full-mask request contributes `D/32` (2 for the default D=64 B), including concurrent requests.

## Request Counts and Bandwidth Statistics {#sec:cute-perf-bandwidth}

Over an observation interval, `32 × sum(rd32BReq)` and `32 × sum(wr32BReq)` give cumulative bytes according to request masks. Dividing by observed cycles yields average request bytes per cycle at this CUTE request interface; multiplying by the actual operating frequency gives the corresponding interface rate.

The counters observe outgoing LocalMMU requests, including unused bytes in a load tail and padding written by SS0. Measure HBL2 misses and DDR traffic separately. With independent clocks, events cross through a [delta queue](Integration.md). Specify the clock domain and sampling interval when deriving bandwidth.

Compute, loaders, and external requests may be active in the same cycle, and their activity counts cover their respective execution stages. Tasks may stall after window entry on dependencies or resources, on FU data supply, array backpressure, blocked return buffers, or write acknowledgements. Issue, read-completion, and completion timestamps in task traces can separate these stages.

## ChiselDB Task Events {#sec:cute-perf-trace}

TaskController defines four basic task tables to associate issue and completion events with the same task.

Table: CUTE ChiselDB task tables {#tbl:cute-chiseldb-tables}

| Table              | Main fields and use                                                                                                                                         |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CUTELoadEvent`    | `eventType`, register, row/column counts, transpose, A/B/C mask, `fifoIdx`, `slotId`, `seqId`; correlates allocation, issue, and physical loader completion |
| `CUTEComputeEvent` | A/B/C numbers, M/N/K, type, `slotId`, `seqId`; distinguishes compute issue, A read completion, B read completion, and C write completion                    |
| `CUTEStoreEvent` | Register ID, `isAcc`, dimensions, transpose, `slotId` and `seqId` link store issue with completion |
| `CUTEReleaseEvent` | Synchronization register number, `slotId`, `seqId`; correlates Release scheduling and completion                                                            |

`slotId` is the window slot number, reused after retirement; `seqId` is a 16-bit sequence number that advances on task allocation and wraps on overflow. Task correlation uses time, sequence number, and task attributes together. `fifoIdx` advances separately for each task class and records order within that class; window age is determined by window-entry order.

These tables are output through ChiselDB, with generation and recording controlled by simulation/debug configuration. Control-core HPM counters are driven by `CutePerfToCoreIO` events; the two provide task details and cumulative statistics, respectively.

## Matrix Prefetch Observations {#sec:cute-perf-prefetch}

`EnableMatrixPrefetch=true` by default. With tracing enabled, `CUTEMatrixPrefetchDesc` records the load task ID, stream, base, stride, outer row count, inner beat count, valid bytes, group width and transpose flag. `CUTECStoreDesc` records ACC store descriptors separately and `CUTEMemoryTrace` records Cute2TL accesses.

`MatrixPrefetchTag` travels to the cache for training. `MatrixTraceTag` is used for tracing. See [Matrix-Guided Prefetching](../cache/l2cache/MatrixPrefetch.md) for default selection and demand cancellation.

## Implementation References {#sec:cute-perf-sources}

This section corresponds to [performance interface Bundles](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/Bundles.scala), [TaskController events](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TaskController.scala), [LocalMMU request counters](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/LocalMMU.scala), [top-level event mapping](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTETOP.scala), and [Cute2TL tracing](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/CUTE2YGJK.scala).

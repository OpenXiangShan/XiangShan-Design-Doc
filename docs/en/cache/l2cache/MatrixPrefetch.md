# Matrix-Guided Prefetching {#sec:matrix-prefetch}

`CuteProfile.prefetch` selects the policy. Core configuration adds `MatrixPrefetchParameters` to the L2 sources accordingly, then derives `EnableMatrixPrefetch` from the actual sources. See [Configuration space](../../cute/Configuration.md) for joint constraints.

Table: Matrix prefetch configurations {#tbl:matrix-prefetch-config}

| Configuration | Matrix-guided prefetching | Other prefetch sources |
| --- | --- | --- |
| DefaultMatrixConfig | Enabled | Retained |
| DefaultMatrixNoPrefetchConfig | Disabled | Retained |
| DefaultMatrixOnlyPrefetchConfig | Enabled | Removed |

## Control Interface {#sec:matrix-prefetch-control}

CUTE supplies task information through `MatrixPrefetchControl`. The L2 prefetcher tracks loads in a 16-entry descriptor table. Each descriptor carries the task ID, stream, base, stride, row count, beats per row, valid bytes per row, group width and transpose flag. Scale loads do not allocate descriptors.

For l contiguous elements of w bits, `rowBytes=ceil(lw/8)` and `innerCount=ceil(rowBytes/64)`. Transposed LoadA uses R in bytes (default 32) for `groupWidth`. Ordinary LoadA and both layouts of LoadB and LoadC use P (default 8). The descriptor table retains 16 entries even with CUTE window depth W=4 or 8.

Table: Matrix prefetch control events {#tbl:matrix-prefetch-control}

| Event | Timing and purpose |
| --- | --- |
| `allocate` | Register a descriptor on window allocation of LoadA, LoadB or LoadC |
| `activate` | Mark a load active on issue |
| `retire` | Release the descriptor on load retirement |
| `compute` | Supply a 16-bit task ID on compute issue and while busy |
| `cStoreStart`, `cStoreEnd` | Mark AS0 issue and completion |

## Address Generation and Scheduling {#sec:matrix-prefetch-scheduling}

Address generators walk groups, rows and cache lines in the descriptor. They round the starting address down to a cache-line boundary and determine the final line from each row's valid extent. Read-only Hints go to the target Slice. A later demand Get retrieves the data.

By default, `enableAOnCompute`, `enableAEarly` and `selectReadyBank` are set. The prefetcher excludes loads activating or retiring this cycle and considers only the oldest two inactive A loads. A completed address walk still occupies its rank. Among candidates with a valid address and a ready target bank it chooses the oldest, issuing at most one line per cycle even before compute starts.

With `enableAEarly` cleared, A loads must be younger than the compute task indicated by `compute.valid`. Clearing `enableAOnCompute` selects a next-row A walk during ACC stores. A-triggered B and B-triggered C prefetches are disabled by default.

## Queues and Demand Cancellation {#sec:matrix-prefetch-queue}

Each bank has a matrix FIFO of depth `inflightEntries` (default 32), for `B × inflightEntries` slots total (default 256). Empty FIFOs allow bypass and full FIFOs stall generation. Conventional sources use `OverwriteQueue`. Round-robin arbitration sends dequeued requests to SinkA.

Demand cancellation is enabled by default. On `train.fire`, a demand carries a 20-bit tag consisting of a valid bit, a 3-bit stream and a 16-bit task ID. Cancellation requires a valid matching `targetTag` and matching cache-line tag and set. A non-head match is marked and reclaimed at the head. Legacy TL transpose loads and parameterized TL loads carry a zero tag and cannot trigger this match.

## Implementation References {#sec:matrix-prefetch-sources}

[TaskController.scala](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TaskController.scala) · [Prefetcher.scala](https://github.com/OpenXiangShan/XSAICache/blob/fdd005d96ddbc031c8a9f0d525021428a9a77f93/src/main/scala/coupledL2/prefetch/Prefetcher.scala) · [MatrixPrefetcher.scala](https://github.com/OpenXiangShan/XSAICache/blob/fdd005d96ddbc031c8a9f0d525021428a9a77f93/src/main/scala/coupledL2/prefetch/MatrixPrefetcher.scala) · [MatrixPrefetchQueue.scala](https://github.com/OpenXiangShan/XSAICache/blob/fdd005d96ddbc031c8a9f0d525021428a9a77f93/src/main/scala/coupledL2/prefetch/MatrixPrefetchQueue.scala)

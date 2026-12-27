# Task Control: TaskController {#sec:cute-task}

## Design Specifications {#sec:cute-task-spec}

- The command input uses `AmuCtrlIO` with a `ready/valid` handshake.
- The command FIFO and circular issue window each have 16 entries by default. Supported depths are 4, 8 and 16.
- At most one ready task issues per cycle, with the oldest ready task taking priority.
- Tracks owners for TL0, TL1, SL0, SL1, AL0, Compute, TR stores and ACC stores.
- Completion dependencies, A-read-completion dependencies, and B-read-completion dependencies maintain matrix register ordering.
- Tasks may issue and complete out of order; at most one task retires from the window head per cycle.

## Overall Design {#sec:cute-task-design}

![TaskController command buffering, issue window, and completion paths](./figure/cute-task-window.svg){#fig:cute-task-window}

In [@fig:cute-task-window], the command FIFO holds `AmuCtrlIO`. Admission of its head builds access sets, dependency masks and traversal parameters. The status array holds validity, issue and completion flags. `slotPayloads` holds commands and parameters. Each resource uses `ownerSlot` to route completion to the original slot.

ROB commit allows the command to leave the core. Window retirement reclaims the CUTE task record. Release returns update synchronization counters.

## Command Input and Decoding {#sec:cute-command}

`AmuCtrlIO` contains a 2-bit op and 126-bit data field. DiffTest adds pc and coreid. The ingress handshake enqueues a command. A full FIFO backpressures the producer. See [matrix functional units](../backend/FunctionUnit/MatrixFunctionUnit.md) for the fields.

At the core boundary, `XSCore` checks the dimensions of scale transfers. If either dimension is zero, the core accepts the command locally, leaves valid low towards CUTE and emits no `DiffAmuCtrlEvent`. The command consumes no CUTE FIFO or issue window entry.

MMA selects an operation using `blockScaled` and the source and destination types. MLS selects the matrix with `isA`, `isB` and `isacc` and identifies scales via `widths`. Addresses and strides count bytes, data dimensions count elements and scale columns count groups.

`readA` and `readB` mark the two compute sources. `dst` identifies a load, zero or compute destination and `storeSrc` the store source. A TR and its matching scales share a dependency bit. ACCs use four separate bits.

Table: Task classes and execution resources {#tbl:cute-task-fu}

| Task               | Function                                                        | Resources required for issue              |
| ------------------ | --------------------------------------------------------------- | ----------------------------------------- |
| LoadA, LoadB | Ordinary or transposed load | TL0 or TL1, preferring TL0 when ready |
| ScaleLoad | Load scales | SL0, then SL1 |
| LoadC, ZeroAcc | Load or clear an ACC | AL0 |
| ZeroTr | Clear a TR and its scales | One TL and one SL |
| Compute | Multiply-accumulate | ADC, BDC and CDC ready, source ports available |
| Store | Write TR data, scales or ACC data | TS0, SS0 or AS0 |
| Release | Return a synchronization event | Return channel handshake |
| NopLike | No data operation | Completes in the window |

TS0 and SS0 share a store tracker. Profiles without scaling omit SL, SS and scale storage. ZeroTr then requires only one TL.

## Issue Window {#sec:cute-issue-window}

The ring tracks age with `winHead`, `winTail` and `winCount`. At depth W the pointers have `log₂W` bits each, the count has `ceil(log₂(W+1))` bits and the three wait masks total `3W` bits per slot. For default W=16 these widths are 4, 5 and 48 bits.

Table: Issue-window slot state {#tbl:cute-window-state}

| Field                            | Meaning                                                                                              |
| -------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `valid`                          | The slot holds a live task                                                                           |
| `issued`                         | The task has been sent to an execution module or executed within the scheduler                       |
| `completed`                      | The task's data operation is complete                                                                |
| `readADone`, `readBDone`         | Compute has supplied all A/B operands to the array and no longer reads the corresponding TR |
| `waitCompleteMask`               | Older window slots whose completion is required                                                      |
| `waitReadAMask`, `waitReadBMask` | Older Compute slots whose A/B read completion is required                                            |
| `opKind`, `slotPayloads` | Task class and separately stored payload at the same index |
| `seqId`                          | A 16-bit task sequence number used to correlate debug events                                         |
| `fifoIdx`                        | A debug index maintained separately for each task class                                              |

The FIFO head may enter a non-full window. In a full window, a simultaneous retirement frees the head slot for reuse. Dependency generation excludes the retiring task.

## Dependency Construction and Resolution {#sec:cute-dependency}

When a new task enters the window, its read/write sets are compared only with strictly older live slots. Dependencies are established at entry and subsequently tested against older task state bits; retirement broadcasts the retiring slot number and clears its bit from all wait masks. The window does not rename matrix registers.

Table: Matrix register dependency rules {#tbl:cute-task-dependencies}

| Relationship between the older and new tasks                                  | Wait condition                        |
| ----------------------------------------------------------------------------- | ------------------------------------- |
| Older write to a TR, scales or ACC followed by access to the same bit | Wait for `completed` |
| Older Compute reads a TR before a write to the TR or its scales | Wait for `readADone` and/or `readBDone` for the matching sources |
| Older Store reads a register before an overwrite | Wait for `completed` |
| Store followed by Load or Release | Wait for the older Store |
| MLS followed by Store | Wait for the older MLS |

Independent loads can overlap. Memory pairs involving a store execute in order even for distinct registers and addresses. When Compute and Store both read a TR, issue logic uses `mmaPortA`, `mmaPortB` and `storePort` to enforce exclusive port ownership.

For example, consider tasks entering the window in the order `LoadA tr0`, `LoadB tr1`, `Compute tr0,tr1,acc0`, `LoadA tr0`, `Store acc0`. Compute waits for the first two loads. The second `LoadA tr0` waits for Compute's `readADone` and may start before C result writeback completes. Store waits for both Compute and the second load of tr0 to complete. Once the array has accepted all A operands, the next load can overwrite tr0 while the PEs continue processing in-flight data and writing C.

## Oldest-Ready Issue {#sec:cute-issue}

Each unissued slot calculates dependency readiness and resource readiness separately. Dependency readiness requires no unsatisfied bits in any of the three wait masks; resource readiness depends on the module busy and ready conditions in [@tbl:cute-task-fu].

Two priority encoders search ready slots from `winHead` to the end and across the entire window in parallel. The first search takes precedence, with wraparound to lower indices on a miss. Newly admitted or newly unblocked tasks compete starting in the following cycle.

At allocation, `beatsOrGroups` is `ceil(b/D)` for b valid bytes per memory row and `ceil(Kw/(8R))` for MMA with w bits per source element. Beat width D and reduction width R default to 64 B and 32 B. Issue forwards counts and tail information to the unit.

## Completion and Retirement Timing {#sec:cute-retirement}

Each resource associates an outstanding task with `busy` and `ownerSlot`. Completion updates its slot and releases the resource. The TL and SL assigned to ZeroTr must own the same slot and handshake together once both completions are valid.

ADC and BDC set `readADone` and `readBDone` after the array accepts the final vectors. An overwrite of a shared source TR waits for both. CDC completes Compute after the final ACC write, by which time both reads must have completed, possibly in the same cycle.

The window head can retire when it is complete. If it completes through a FU handshake in the current cycle, retirement logic may also use that completion directly. Only one entry retires per cycle; completed younger tasks wait for preceding tasks to release in order. Retirement and acceptance of a new task can occur together to maintain window capacity.

## Release Synchronization Semantics {#sec:cute-release}

Release waits for all older stores, including write acknowledgements for TS0, SS0 and AS0. It sets the bit selected by `msyncRd`. When `mrelease.ready` is low, the controller retains the selected slot, keeps the return valid and suspends other issues until the handshake completes Release.

A store dependent on an older Compute extends the wait through that dependency chain. Unrelated loads and computations may continue. Release still retires in window order.

Fence updates the synchronization counters on receipt. `macquire` waits for the target count and `mfence` separately waits for the scalar SBuffer to drain. See [@sec:matrix-sync] [matrix synchronization](../backend/FunctionUnit/IntFunctionUnit.md#sec:matrix-sync).

## Implementation References {#sec:cute-task-sources}

This section corresponds to [TaskController](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TaskController.scala), [AmuCtrlIO and task interfaces](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/Bundles.scala), and [the YGJKControl completion interface](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/config_ygjk.scala).

# Architecture Overview {#sec:overview}

XiangShan AI (XSAI) builds on the Kunminghu V2 high-performance general-purpose processor, integrates the CUTE matrix compute unit, and extends the control core's matrix configuration, command commit, memory access, and synchronization mechanisms. The control core executes general-purpose programs and scalar and vector operations, while CUTE executes asynchronous matrix tasks. They work together through command interfaces, the memory system, and synchronization interfaces.

This chapter uses `DefaultMatrixConfig` to introduce the main XSAI modules and their relationships. The overall architecture is shown in [@fig:xsai-overview].

![XSAI overall architecture and matrix data path](figure/xsai-architecture.svg){#fig:xsai-overview}

[View the full architecture diagram](figure/xsai-architecture.svg)

In [@fig:xsai-overview-comparison], components retained from Kunminghu V2 appear at 50% opacity to highlight XSAI additions and modifications.

![Architecture comparison between XSAI and Kunminghu V2](figure/xsai-architecture-comparison.svg){#fig:xsai-overview-comparison}

[View the full architecture comparison diagram](figure/xsai-architecture-comparison.svg)

## Control Core {#sec:overview-core}

The control core retains the instruction-fetch and out-of-order execution structure of Kunminghu V2. Its frontend comprises the branch prediction unit, fetch target queue, instruction cache, instruction fetch unit, and instruction buffer, supplying the backend with instructions. The backend handles decode, rename, dispatch, scheduling, execution, and retirement. Integer, floating-point, and vector execution resources each have issue queues and physical register files.

XSAI adds rename, scheduling, and execution paths for the Mx matrix dimension registers to the backend. Mx holds the matrix dimensions M, N, and K, while MCfgGen maintains matrix register data type configuration. MSET0/MSET1 handle matrix dimension writes and reads; MMA and MZERO generate compute or zeroing commands from the configuration and operands. For matrix memory instructions, MLSU translates and checks the starting address before generating a memory command for CUTE.

Matrix execution units write commands to AmuCtrlBuffer in the ROB. After commit, the buffer sends at most one command per cycle to CUTE in program order. The control core's vector execution resources also support BF16 format conversion, widening multiply-accumulate, base-2 exponentiation, and other operations, providing element-wise computation for inference programs alongside matrix multiply-accumulate.

See [Backend Overview](backend/index.md), [Matrix Function Units](backend/FunctionUnit/MatrixFunctionUnit.md), and [Vector Floating-Point Unit](backend/VFPU.md) for the control-core pipeline and function units.

## CUTE Matrix Compute Unit {#sec:overview-cute}

CUTE comprises TaskController, matrix registers, MTE, load and store units, and memory interfaces. TaskController buffers commands from the control core, maintains matrix register dependencies and execution resource occupancy in the Issue Window, dispatches tasks to ready execution resources, and tracks task completion and retirement.

A and B share four tile registers (TRs). With block scaling enabled, each TR has a matching scale register. Four accumulator registers (ACCs) hold initial values and results. Mx holds dimensions in the core, while CUTE stores the elements and scale factors.

MTE is the matrix compute execution resource scheduled by TaskController. It includes operand supply, the MatrixTE compute array, and result writeback. The array comprises P×P PEs (default 8×8) as specified by [CUTE configuration](cute/Configuration.md). It reads A and B operands from tr and accumulator values from acc, performs `C ← C + A × Bᵀ`, and writes the result back to acc.

Both TR loaders accept ordinary and transposed A or B matrices. Two separate loaders supply scale factors for block-scaled operations. TR, scale and ACC stores have separate datapaths and write to memory in program order.

The execution resources access HBL2 through LocalMMU and Cute2TL. LocalMMU handles request arbitration, transaction identifier management, and response routing, while Cute2TL converts TileLink requests and adapts responses. See [CUTE Matrix Compute Unit](cute/index.md) for the implementation of each submodule.

## Memory System {#sec:overview-memory}

The control core's LSU/LSQ handles scalar and vector memory accesses through DCache, the TLB hierarchy, and page-table walkers. The matrix memory path adds MLSU, DTLB/PMP, and matrix memory queues to supply translated physical base addresses to CUTE commands and maintain memory instruction exception and replay state.

Each core has B HBL2 banks (default eight, 2 MiB total). Matrix accesses share the directory, MSHRs and coherence machinery with the core. Dedicated channels return complete lines. With matrix prefetch enabled, CUTE sends load descriptors from the issue window to HBL2 for [matrix-guided prefetching](cache/l2cache/MatrixPrefetch.md) of subsequent A tiles. The multicore system connects to the shared L3 and system interconnect through CHI.

See [MLSU](memblock/LSU/MLSU.md) and [HBL2](cache/l2cache/HBL2.md) for translation and cache access.

## System Support and Debug {#sec:overview-system}

CSRs and privileged control logic maintain processor state. CLINT provides timers and software interrupts, while IMSIC receives message-signaled interrupts. The Debug module provides external debug access, and performance monitoring records events from the control core, CUTE, and memory system for software tuning and diagnosis.

See [CSRs](backend/CSR.md), [Performance Monitoring](backend/HPM.md), [Debug Module](backend/DebugModule/DM.md), and [CUTE Performance Events and Debug](cute/Performance.md) for the relevant designs.

## Control-Core and CUTE Cooperation {#sec:overview-paths}

### Command Path {#sec:overview-command}

Decode, rename, scheduling and execution provide the dimensions, types and operands. AmuCtrlBuffer selects the oldest committed command with valid writeback data for the single `AmuCtrlIO` port. TaskController schedules tasks according to register dependencies, memory ordering and resource availability.

### Matrix Data Path {#sec:overview-data}

Matrix reads return through HBL2, Cute2TL and LocalMMU to the selected loader. The MTE combines TR vectors and optional scale factors with the C block from the ACC. Each reduction writes back to the ACC. A separate store reads the selected register and writes through HBL2.

### Synchronization Path {#sec:overview-sync}

Software uses `mrelease` and `macquire` to coordinate the control core and matrix tasks. After the write acknowledgments for the older Stores required by Release have arrived, CUTE returns a synchronization notification to the control core through `AmuRelease`. The Fence unit updates the corresponding msync counter, and `macquire` waits for the counter to reach the software-specified target. Software uses this protocol to schedule subsequent operations that depend on matrix results and to reuse buffers.

See [Memory Interfaces and System Integration](cute/Integration.md) for the interfaces, address handling, and synchronization semantics of these three paths.

## Reading Guide {#sec:overview-reading}

Table: Main modules and subsequent chapters {#tbl:overview-reading}

| Topic | Subsequent chapters |
| --- | --- |
| Instruction supply | [Branch Prediction](frontend/BPU/index.md), [Instruction Fetch Unit](frontend/IFU/index.md), and [Instruction Cache](frontend/ICache/index.md) |
| Matrix configuration, execution, and commit | [MCfgGen](backend/CtrlBlock/MCfgGen.md), [Matrix Function Units](backend/FunctionUnit/MatrixFunctionUnit.md), and [AmuCtrlBuffer](backend/CtrlBlock/AMUCtrlBuffer.md) |
| Matrix tasks, computation, and data storage | [TaskController](cute/TaskController.md), [Matrix Registers](cute/MatrixReg.md), and [Compute Data Path](cute/Compute.md) |
| Matrix data transfer | [MLSU](memblock/LSU/MLSU.md), [Loads and Stores](cute/MemoryLoader.md), and [HBL2](cache/l2cache/HBL2.md) |
| Control-core and matrix-task synchronization | [Integer Function Units](backend/FunctionUnit/IntFunctionUnit.md) and [System Integration](cute/Integration.md) |

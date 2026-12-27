# 任务控制 TaskController {#sec:cute-task}

## 设计规格 {#sec:cute-task-spec}

- 命令入口采用 `AmuCtrlIO` 的 `ready/valid` 握手。
- 命令 FIFO 和环形发射窗口默认各 16 项，深度可配置为 4、8 或 16。
- 每周期至多发射一个就绪任务，采用最老就绪优先。
- 分别跟踪 TL0、TL1、SL0、SL1、AL0、Compute、TR 存储和 ACC 存储的拥有者。
- 通过完成依赖、A 读完成依赖、B 读完成依赖维护矩阵寄存器顺序。
- 任务可以乱序发射和完成，每周期至多从窗口头退休一个任务。

## 总体设计 {#sec:cute-task-design}

![TaskController 命令缓冲、发射窗口及完成路径](./figure/cute-task-window.svg){#fig:cute-task-window}

[@fig:cute-task-window] 中，命令 FIFO 保存 `AmuCtrlIO`。队首命令入窗时生成访问集合、依赖掩码和遍历参数。状态表保存有效、发射和完成状态，`slotPayloads` 保存命令及参数。执行资源用 `ownerSlot` 将完成返回送到原槽。

ROB 提交允许命令离开控制核。窗口退休回收 CUTE 中的任务记录。同步计数器由 Release 返回更新。

## 命令入口与译码 {#sec:cute-command}

`AmuCtrlIO` 包含 2 bit 的 op 和 126 bit 的 data。开启差分时另带 pc 和 coreid。入口握手后命令进入 FIFO，FIFO 满时向上游施加反压。字段定义见[矩阵功能单元](../backend/FunctionUnit/MatrixFunctionUnit.md)。

在控制核与 CUTE 之间，`XSCore` 检查缩放因子访存命令的行列数。只要有一维为零，控制核就直接接收该命令，不向 CUTE 置 valid，也不产生 `DiffAmuCtrlEvent`。这类命令不占用 CUTE 的 FIFO 和窗口项。

MMA 按 `blockScaled` 和源、目的类型选择计算操作。MLS 用 `isA`、`isB`、`isacc` 选择矩阵，用 `widths` 识别缩放因子。地址、步长以字节计，数据规模以元素计，缩放因子的列数以组计。

`readA`、`readB` 分别标记计算的两个源。`dst` 标记加载、清零和计算的目的，`storeSrc` 标记存储源。TR 与同编号缩放因子使用同一依赖位，ACC 另占四位。

Table: 任务分类和执行资源 {#tbl:cute-task-fu}

| 任务 | 功能 | 发射所需资源 |
| --- | --- | --- |
| LoadA、LoadB | 普通或转置加载 | TL0、TL1 中优先选就绪的 TL0 |
| ScaleLoad | 读取缩放因子 | 优先 SL0，其次 SL1 |
| LoadC、ZeroAcc | 加载或清零 ACC | AL0 |
| ZeroTr | 清零 TR 及配套缩放因子 | 一条 TL 和一条 SL |
| Compute | 乘加 | ADC、BDC、CDC 就绪，源端口可用 |
| Store | 写回 TR、缩放因子或 ACC | TS0、SS0 或 AS0 |
| Release | 返回同步事件 | 返回通道握手 |
| NopLike | 无数据操作 | 窗口内完成 |

TS0 和 SS0 共用一个存储任务记录。关闭块缩放支持时不例化 SL、SS 和缩放因子寄存器，ZeroTr 只需一条 TL。

## 发射窗口 {#sec:cute-issue-window}

窗口用 `winHead`、`winTail`、`winCount` 维护环形年龄顺序。设深度为 W，头尾指针各宽 `log₂W` 位，项数宽 `ceil(log₂(W+1))` 位，每槽三个等待掩码共 `3W` 位。默认 W=16，分别为 4、5、48 位。

Table: 发射窗口槽状态 {#tbl:cute-window-state}

| 字段 | 含义 |
| --- | --- |
| `valid` | 槽保存一个存活任务 |
| `issued` | 任务已经发给执行模块或在调度器内执行 |
| `completed` | 任务的数据操作已完成 |
| `readADone`、`readBDone` | Compute 已将全部 A/B 操作数交给阵列，不再读对应 TR |
| `waitCompleteMask` | 需要等待完成的更老窗口槽集合 |
| `waitReadAMask`、`waitReadBMask` | 需要等待 A/B 读完成的更老 Compute 槽集合 |
| `opKind`、`slotPayloads` | 任务类别及同索引的独立载荷 |
| `seqId` | 16 bit 任务序号，用于关联调试事件 |
| `fifoIdx` | 分类别维护的调试索引 |

窗口未满时允许 FIFO 头入窗。满窗时若窗口头同拍退休，新命令可复用该槽，建立依赖时排除被回收的旧任务。

## 依赖建立与解除 {#sec:cute-dependency}

新任务入窗时，仅与严格更老且仍存活的槽比较读写集合。依赖在入窗时建立，随后通过老任务的状态位判断是否已经满足；老任务退休时广播槽号，清除所有等待掩码中的对应位。窗口不进行矩阵寄存器重命名。

Table: 矩阵寄存器依赖规则 {#tbl:cute-task-dependencies}

| 更老任务与新任务的关系 | 等待条件 |
| --- | --- |
| 老任务写 TR、缩放因子或 ACC，后继访问同一依赖位 | 等待 `completed` |
| 老 Compute 读 TR，后继覆盖该 TR 或其缩放因子 | 按源分别等待 `readADone`、`readBDone` |
| 老 Store 读寄存器，后继覆盖该寄存器 | 等待 `completed` |
| 老 Store 后接 Load 或 Release | 等待老 Store 完成 |
| 老 MLS 后接 Store | 等待老 MLS 完成 |

两条 Load 可在无寄存器冲突时重叠。任一方为 Store 的两条访存任务按序执行，即使它们访问不同寄存器和地址。Compute 和 Store 都只读某一 TR 时，发射逻辑按 `mmaPortA`、`mmaPortB`、`storePort` 互斥使用读端口。

例如，依次进入窗口的任务为 `LoadA tr0`、`LoadB tr1`、`Compute tr0,tr1,acc0`、`LoadA tr0`、`Store acc0`。Compute 等待前两个加载完成；第二条 `LoadA tr0` 等待 Compute 的 `readADone`，可以在 C 结果写回完成前开始。Store 既要等待 Compute 完成，也要等待前面的第二条加载 tr0 的任务完成。A 的全部操作数被阵列接收后，后续加载即可覆盖 tr0，同时 PE 继续处理在途数据并写回 C。

## 最老就绪发射 {#sec:cute-issue}

每个未发射槽分别计算依赖就绪与资源就绪。依赖就绪要求三个等待掩码中没有尚未满足的位；资源就绪由 [@tbl:cute-task-fu] 中的模块占用和 ready 决定。

两个优先编码器并行搜索从 `winHead` 到窗口末尾的就绪项和全部就绪项。前者命中时优先，否则回绕到低编号槽。新入窗或当拍才解除依赖的任务从下一拍开始参与选择。

入窗时计算 `beatsOrGroups`。设有效内存行长为 b 字节、源元素位宽为 w bit，加载取 `ceil(b/D)`，乘加取 `ceil(Kw/(8R))`。D 为外部拍宽，R 为归约宽度，默认分别为 64 B、32 B。发射时将块数及尾部信息交给执行单元。

## 完成与退休时序 {#sec:cute-retirement}

每个执行资源用 `busy` 和 `ownerSlot` 关联在途任务。完成握手更新原槽并释放资源。ZeroTr 同时占用的 TL 和 SL 必须指向同一槽，两者的完成信号均有效时才一起握手。

ADC、BDC 在最后一组向量被阵列接收后分别置 `readADone`、`readBDone`。若两个源同号，覆盖该 TR 必须同时满足两项依赖。CDC 完成最后一次 ACC 写回后结束 Compute，结束时两个源必须已读完或同拍读完。

窗口头已经完成时可以退休；如果窗口头在本周期通过 FU 完成握手，退休逻辑也允许使用该完成结果直接退休。每周期只退休一项，年轻任务即使已经完成，也需要等前面的任务依次释放。退休同时可以接收新任务，维持窗口容量。

## Release 的同步语义 {#sec:cute-release}

Release 入窗时等待全部更老的 Store，覆盖 TS0、SS0 和 AS0 的写应答。发射时将 `msyncRd` 对应位置一。若 `mrelease.ready` 为低，控制器锁定选中的槽，保持返回有效并暂停其他发射，直到返回握手才将 Release 标为完成。

若 Store 依赖更老的 Compute，Release 也会等待这条依赖链。无关的 Load 或 Compute 可以继续执行。Release 完成后仍按窗口顺序退休。

Fence 根据收到的事件更新同步计数器。`macquire` 等待计数器达到目标值，`mfence` 单独等待标量 SBuffer 排空。详见 [@sec:matrix-sync] [矩阵同步](../backend/FunctionUnit/IntFunctionUnit.md#sec:matrix-sync)。

## 实现对应 {#sec:cute-task-sources}

本节对应 [TaskController](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/TaskController.scala)、[AmuCtrlIO 与任务接口](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/Bundles.scala) 和 [YGJKControl 完成接口](https://github.com/OpenXiangShan/CUTE/blob/36d1527f5ee490626b6a5043ae347f839518bf3e/src/main/scala/config_ygjk.scala)。

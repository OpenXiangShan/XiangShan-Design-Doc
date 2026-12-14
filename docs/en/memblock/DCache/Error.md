# Error Handling and Custom Fault Injection Instructions

## Functional Description

CtrlUnit 用于控制 DCache 的 ECC 错误注入。每个核的 L1 DCache 配置一个 MMIO 寄存器控制器，每个支持 ECC
的硬件单元设置一个 Control Bank。软件通过 MMIO 访存指令读写配置寄存器。配置完成后，L1 DCache 会在后续读访问（例如 Load 或
MainPipe）中触发注入的错误。具体支持范围和限制见[ECC、总线错误与 RNMI](../../ras.md)。

### Feature 1: Address Space

* The address space 0x38022000-0x3802207F, totaling 128 bytes, is the local
  space for each hart.

### Feature 2: DCache Control Bank

* As shown in Figure \ref{fig:CtrlBank}, each Control Bank contains the
  following registers: ECCCTL, ECCEID, and ECCMASK, each of which is 8 bytes in
  size.

![CtrlBank Layout](./figure/DCache-ECCCtrlBank.svg){#fig:CtrlBank width=17%}

* ECCCTL (ECC Control): ECC injection control register

  ![ECCCTL](./figure/DCache-ECCCTL.svg){#fig:EccCtrl width=50%}

  * ese (error signaling enable): Indicates that the injection is valid,
    initialized to 0. When the injection is successful, ese will be pulled low.

  * pst: Injection support signal. When pst=1, after the ECCEID counter
    decrements to 0 and injection is successful, the injection timer is reset to
    the previously set ECCEID value for re-injection; when pst==0, injection
    occurs only once.

  * ede (error delay enable): Indicates the counter is active, initialized to 0.
    If

    * If ese==1 and ede==0, error injection takes effect immediately.

    * When ese==1 and ede==1, the injection becomes effective only after ECCEID
      decrements to 0.

  * cmp (component): Indicates the injection target, initialized to 0.

    * 1’b0: Injection target is tag

    * 1’b1: Injection target is data

  * bank: Bank valid signal, initialized to 0. When a bit in the bank is set,
    the corresponding mask becomes active.

* ECCEID (ECC Error Inject Delay): ECC injection delay controller.

  ![ECCEID](./figure/DCache-ECCEID.svg){#fig:EccEid width=50%}

  * When ese==1 and ede==1, the decrement starts until it reaches 0. Currently,
    the same clock frequency as the core is used, but it can also be divided.
    Since ECC injection depends on DCache access, the timing of EID and ECC
    error triggering may not align.

* ECCMASK (ECC Mask): ECC injection mask register.

  ![ECCMASK](./figure/DCache-ECCMASK.svg){#fig:EccMask width=50%}

  * 0 indicates no inversion, 1 indicates inversion. Tag injection only uses the
    bits corresponding to the tag length in ECCMASK0; any excess bits have no
    effect.

### Feature 3: Bus Error Unit Controller

* DCache 检测到的本地 ECC 错误在满足报告条件时发送到 Bus Error Unit 控制器处理。Bus Error Unit 控制器保存的信息有：

  Table: Information stored by the Bus Error Unit

  | Field            | Descrption                          | Initial value | Address    |
  | ---------------- | ----------------------------------- | ------------- | ---------- |
  | cause            | Cause of the error event            | 0             | 0x38010000 |
  | value            | Physical address of the error event | Undefined     | 0x38010008 |
  | enable           | 事件捕获有效掩码                            | 0xF           | 0x38010010 |
  | global_interrupt | Global interrupt enable mask        | 0             | 0x38010018 |
  | accrued          | Accumulated Event Mask              | 0             | 0x38010020 |
  | local_interrupt  | Hart local interrupt enable mask    | 0             | 0x38010028 |

  `enable` 只控制事件是否有资格更新 `cause` 和 `value`，不直接控制 `accrued` 的更新或中断输出。当前四个事件源依次为
  I_ECC、D_ECC、U_ECC 和 L2_ECC，因此其复位值均为 1 时，寄存器低四位为 `0xF`。本地中断条件为
  `(accrued & local_interrupt) != 0`，全局中断条件为
  `(accrued & global_interrupt) != 0`；两种中断掩码复位值均为 0。事件被记录后是否产生 NMI，还取决于对应的掩码和
  `mnstatus.NMIE`。

  `cause` 和 `value` 只保存一份记录，而 `accrued` 按事件源累积。当前 I_ECC 的事件编号也是 0，且硬件仅在
  `cause == 0` 时接受新的记录，因此 `cause == 0` 不能独立表示没有错误；软件应同时检查 `accrued`。`accrued`
  按普通读写寄存器访问。

  * Address space

    The physical address space of the Bus Error Unit is: 0x38010000 - 0x38010fff

  * Supported error types

    * ICache ECC Error

    * DCache Ecc Error

    * Uncache Ecc Error（U_ECC，报告 Uncache Store 返回的 denied/corrupt）

    * L2Cache Ecc Error

  * Controlled interrupt

    * Local interrupt: It can only be reported to the Hart where the Bus Error
      Unit resides, and is reported to the backend, which is responsible for
      interrupt handling. Currently, the NMI_31 interrupt is used.

    * Global interrupt: If a global interrupt occurs, the Bus Error Unit sends
      the interrupt information to the PLIC, which is responsible for reporting
      the interrupt.

### Feature 4: L1 DCache ECC Error Handling Process

* Report error

  * Tag ECC 错误：在需要 Tag 的访问路径中，只要参与判断的 way 出现 ECC 错误，就认为该请求发生 Tag ECC
    错误；实际报告还受操作类型限制。

    Table: Tag ECC Error and Tag Hit Relationship

    | Hit | Error                 | Tag Error        |
    | --- | --------------------- | ---------------- |
    | N   | N                     | N                |
    | N   | Y                     | Y (probably hit) |
    | Y   | N                     | N                |
    | Y   | Y(hit with error)     | Y                |
    | Y   | Y (hit with no error) | N                |

    Relationship between Tag Hit and Tag ECC Error and the judgment result in
    the table

    * Data ECC Error: If a hit line has an ECC error, it is considered an ECC
      error. If there is no hit, it is not handled.

    * 本地 ECC 错误是否生成精确同步异常取决于访问路径。对于普通 Load，`EnableAccurateLoadError` 默认关闭，此时本地
      ECC 主要通过 BEU 报告；开启并满足 `cache_error_enable` 等条件后才使用延迟错误形成 Hardware
      Error。来自下级总线的 denied/corrupt 使用独立路径，不受该参数控制。

    * 有效的本地 ECC 错误需要向 BEU 发送错误信息，但部分非 miss Store 和非 LR Atomic 路径会抑制 MainPipe
      的报告。错误事件被 BEU 记录后，还须满足本地中断掩码和 RNMI 接收条件才可能产生 NMI。

* Regular memory access instruction

  * 对于普通 Load，本地 Tag/Data ECC 错误会发送到 BEU。精确的 Hardware Error（19）路径受
    `EnableAccurateLoadError` 控制，且当前默认关闭。下级 TL denied 产生 Load Access Fault（5），仅
    corrupt 产生 Hardware Error（19）。

* Probe/Snoop

  * For Probe/Snoop

    * If a tag ECC error occurs, there is no need to change the cache state, and
      a ProbeAck request with corrupt=1 must be returned to L2.

    * If a data ECC error occurs, change the cache state according to the rules.
      If data needs to be returned, a ProbeAckData request with corrupt=1 must
      be returned to L2.

* Replace/Evict

  * For Replace/Evict,

    * If a tag ECC error occurs, a Release request with corrupt=1 must be
      returned to L2.

    * If a data ECC error occurs, a ReleaseData request with corrupt=1 must be
      returned to L2.

* Store to DCache

  * For Sbuffer writing data to DCache

    * If a tag ECC error occurs, the cacheline is released according to the
      Replace/Evict process, and the data is written into the DCache without
      reporting the error to L2.

    * If a data ECC error occurs, the data is written directly without reporting
      the error to L2.

    * 当前 StorePipe 地址试探路径的 `error` 和响应中的 `tag_error` 固定为 0。非 miss Store 进入
      MainPipe 时也会抑制该次本地错误报告。

* Atomics

  * 对于 Atomic，下级 TL denied 按操作类型产生 Load/Store Access Fault，仅 corrupt 产生 Hardware
    Error。MainPipe 的本地 ECC 位于独立错误字段，当前 AtomicsUnit 不直接消费该字段，不能将本地 ECC 与下级 TL
    错误统一描述。

* Multiple Error Selection

  * 如果同时出现多个错误，当前汇聚优先级为 MainPipe > ldu0 > ldu1 > ldu2；硬件选择一条错误信息送往 BEU。

\newpage
## Overall Block Diagram

![Error Architecture](./figure/DCache-CtrlUnit.svg){#fig:CtrlUnit width=40%}

## Interface Timing

### Configuration register timing

* Configuration registers can be read and written via the tilelink interface, as
  shown in Figure \ref{fig:DCache-Error-Config-Timing}, with the write address
  and data transmitted on the A channel.

  * Configure the EccMask0 register at address 0x38022010 with the data value
    0xff;

  * Configure the EccEid register at address 0x38022008 with a write value of
    0x4.

  * Configure the EccCtl register at address 0x38022000 with the data value 0x5

![Configuration Register
Timing](./figure/DCache-Error-Config-Timing.svg){#fig:DCache-Error-Config-Timing
width=80%}

### Tag Injection Timing

* As shown in Figure \ref{fig:DCache-Error-TagInj-Timing}, after configuring the
  registers (EccCtl, EccEid, and EccMask0), injection begins when the timer
  counts down to 0:

  * The tag injection interface io_pseudoError_0_valid is asserted.

  * Upon successful injection (i.e., when io_pseudoError_0_valid &&
    io_pseudoError_0_ready == 1), the ese bit of EccCtl will be cleared, ending
    the injection.

  * Taking MainPipe as an example, the s1_tag_error, s2_tag_error, and
    s3_tag_error signals are sequentially raised, and finally, the error
    information is reported to the BEU through the io_error port.

![Tag Injection
Timing](./figure/DCache-Error-TagInj-Timing.svg){#fig:DCache-Error-TagInj-Timing
width=80%}

\newpage

### Data injection timing

* As shown in Figure \ref{fig:DCache-Error-DataInj-Timing}, after configuring
  the registers (EccCtl, EccEid, and EccMask2), when the timer counts down to 0,
  injection begins:

  * The tag injection interface io_pseudoError_1_valid is asserted,

  * Upon successful injection (i.e., when io_pseudoError_1_valid &&
    io_pseudoError_1_ready == 1), the ese bit of EccCtl will be cleared, ending
    the injection;

  * Taking MainPipe as an example, s2_data_error and s3_data_error are
    sequentially raised, and finally, error information is reported to the BEU
    via the io_error port.

![Data Injection
Timing](./figure/DCache-Error-DataInj-Timing.svg){#fig:DCache-Error-DataInj-Timing
width=80%}

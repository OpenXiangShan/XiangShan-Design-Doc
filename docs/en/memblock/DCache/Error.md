# Error Handling and Custom Fault Injection Instructions

## Functional Description

CtrlUnit controls DCache ECC injection. Each core has an L1 DCache MMIO controller with one Control Bank per protected unit. Software programs the registers through MMIO. A subsequent read, such as a load or MainPipe access, triggers injection. See [ECC, bus errors and RNMI](../../ras.md) for scope and limitations.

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

* DCache reports eligible local ECC errors to the Bus Error Unit. The table lists the information recorded there.

  Table: Information stored by the Bus Error Unit

  | Field            | Descrption                          | Initial value | Address    |
  | ---------------- | ----------------------------------- | ------------- | ---------- |
  | cause            | Cause of the error event            | 0             | 0x38010000 |
  | value            | Physical address of the error event | Undefined     | 0x38010008 |
  | enable           | Event capture mask                  | 0xF           | 0x38010010 |
  | global_interrupt | Global interrupt enable mask        | 0             | 0x38010018 |
  | accrued          | Accumulated Event Mask              | 0             | 0x38010020 |
  | local_interrupt  | Hart local interrupt enable mask    | 0             | 0x38010028 |

  `enable` gates updates of `cause` and `value`. It resets to `0xF` for I_ECC, D_ECC, U_ECC and L2_ECC. Accumulation and interrupt delivery are independent of `enable`. The local and global conditions are `(accrued & local_interrupt) != 0` and `(accrued & global_interrupt) != 0`. Both masks reset to zero. NMI acceptance also depends on `mnstatus.NMIE`.

  `cause` and `value` hold a single record. `accrued` is an ordinary read/write bitmap. Because source I_ECC is numbered zero and capture requires `cause == 0`, software must also check `accrued` to determine whether an error occurred.

  * Address space

    The physical address space of the Bus Error Unit is: 0x38010000 - 0x38010fff

  * Supported error types

    * ICache ECC Error

    * DCache Ecc Error

    * Uncache ECC Error (U_ECC for denied or corrupt responses to Uncache stores)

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

  * A tag ECC error on any way involved in a tag lookup marks the request as erroneous. Reporting depends on the operation.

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

    * For ordinary loads, `EnableAccurateLoadError` defaults to false and local ECC errors are primarily reported through the BEU. When enabled, a delayed error can raise Hardware Error if `cache_error_enable` and the other conditions hold. Lower-level denied and corrupt responses are independent of this option.

    * MainPipe suppresses some local reports for non-miss stores and non-LR atomics. NMI delivery also requires the local interrupt mask and RNMI acceptance conditions.

* Regular memory access instruction

  * Ordinary loads report local tag and data errors to the BEU. The precise Hardware Error (19) path depends on `EnableAccurateLoadError`, disabled by default. Lower-level TileLink denied raises Load Access Fault (5), while corrupt alone raises Hardware Error (19).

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

    * StorePipe address probes tie `error` and response `tag_error` low. A non-miss store entering MainPipe also suppresses its local report.

* Atomics

  * For atomics, lower-level TileLink denied raises the corresponding Load or Store Access Fault. Corrupt alone raises Hardware Error. MainPipe reports local ECC in a separate field that AtomicsUnit does not consume directly.

* Multiple Error Selection

  * The BEU receives one report in priority order MainPipe > ldu0 > ldu1 > ldu2.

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

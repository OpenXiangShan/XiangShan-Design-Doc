# ECC, Bus Errors and RNMI {#sec:ras}

This chapter describes ECC checking, bus error propagation, Bus Error Unit (BEU) events and resumable non-maskable interrupts (RNMIs).

## Local ECC checks {#sec:ras-local}

Table: Local ECC protection and response {#tbl:ras-local}

| Module | Default protection | Response to detected errors |
| --- | --- | --- |
| L1 ICache | One parity bit for metadata and one per 64-bit data unit | Report to BEU, invalidate and refetch from L2. A corrupt TL response raises Instruction Access Fault (1) |
| L1 DCache | SECDED for tags and data | Report or propagate according to the load, store, probe, replacement or atomic path. Precise local load errors depend on `EnableAccurateLoadError`, disabled by default |
| L2 Cache | SECDED for tags and data, with 9 check bits per 128 data bits | Report local errors to the BEU or propagate them through denied/corrupt. The error source and access type determine the synchronous exception |
| L2 TLB Page Cache | Optional SECDED for l0/l1 SRAM entries | `enablePTWECC` defaults to false. When enabled, invalidate entries, return a miss and restart the page walk on error |

Parity detects odd numbers of bit errors, misses even numbers and cannot correct errors. SECDED can correct a single bit. The current DCache and L2 data read paths use the error indication and return the original data without selecting the corrected value.

ICache recovers local errors by invalidating and refetching. Precise DCache errors also depend on build parameters and `cache_error_enable`. Some non-miss stores and non-LR atomics suppress MainPipe reports.

## CHI and TL error propagation {#sec:ras-chi}

Poison, DataCheck and RespErr can occur together. DataCheck protects link data independently of SRAM ECC. The table shows individual CHI read errors in isolation.

Table: CHI read error propagation {#tbl:ras-chi}

| CHI read data error | TL denied | TL corrupt | Synchronous exception for an ordinary data load |
| --- | --- | --- | --- |
| Nonzero Poison | 0 | 1 | Hardware Error (19) |
| DataCheck failure | 0 | 1 | An assertion checks valid responses for this error |
| RespErr=DERR | 0 | 1 | Hardware Error (19) |
| RespErr=NDERR | 1 | 1 | Load Access Fault (5) |

Ordinary data loads, including NC and MMIO loads, check `denied` first and then `corrupt && !denied`. Instruction fetches raise Instruction Access Fault on a corrupt response. Prefetched, canceled or flushed requests need not generate a corresponding architectural exception.

TL denied/corrupt carries read response errors to the requester. Paths connected to the BEU generate source-specific events, such as U_ECC on a failed Uncache store completion.

A CHI read DataCheck failure contributes to corrupt. An assertion checks valid responses for DataCheck failures. Local L2 BEU reports originate in Directory and DataStorage checks.

On MMIO store completion, DERR and NDERR both map to TL denied. The returned `AccessAck` has corrupt tied low and raises Store Access Fault (7). NC stores issue after commit. Failures generate U_ECC but cannot raise a precise exception on the original store.

A dataless write completion has no Poison or DataCheck fields corresponding to those in a read DAT response. MMIOBridge does not directly report to the BEU. Uncache stores turn denied/corrupt into U_ECC. An MMIO store failure can generate both Store Access Fault and U_ECC.

## BEU events and software-visible state {#sec:ras-beu}

The default BEU base is `0x38010000`. Registers are spaced eight bytes apart.

Table: BEU registers {#tbl:ras-regs}

| Offset | Register | Function |
| --- | --- | --- |
| `0x00` | `cause` | One recorded source ID |
| `0x08` | `value` | One recorded error address |
| `0x10` | `enable` | Mask of sources eligible to update `cause` and `value` |
| `0x18` | `global_interrupt` | Masks `accrued` for the PLIC interrupt |
| `0x20` | `accrued` | Sticky event bits by source |
| `0x28` | `local_interrupt` | Masks `accrued` for local NMI31 |

Table: BEU event sources {#tbl:ras-events}

| ID | Name | Source |
| --- | --- | --- |
| 0 | I_ECC | Local ICache check failure |
| 1 | D_ECC | Selected local DCache report |
| 2 | U_ECC | Uncache store denied/corrupt |
| 3 | L2_ECC | Local L2 check failure |

The four implemented bits of `enable` reset to `0xF`. They gate capture of `cause` and `value` independently of `accrued`. Both interrupt masks reset to zero. The local and global conditions are `(accrued & local_interrupt) != 0` and `(accrued & global_interrupt) != 0` respectively.

`cause` and `value` hold a single record. Concurrent sources can each set their `accrued` bit. Later eligible assignments override earlier ones in the same cycle. Capture requires `cause == 0`, which is also the ID of I_ECC. Thus a zero cause can indicate an ICache event, and a later event can overwrite its address. Check `accrued` and save `cause` and `value` before servicing errors. Use ordinary read/write semantics for `accrued`. Writing a one sets the bit.

`smblockctl[6]` also gates DCache and Uncache reports. NMI delivery requires the corresponding `local_interrupt` bit and the RNMI acceptance conditions.

## RNMI {#sec:ras-rnmi}

NMI31 combines external NMI31 and the BEU local interrupt with a bitwise OR. NMI43 has a separate external input and takes priority if both are pending. NMI acceptance is independent of `mstatus.MIE` and `mie` but depends on `mnstatus.NMIE`, debug state and single stepping.

RNMI entry switches to M-mode, saves `mnepc`, `mncause` and `mnstatus.MNPP/MNPV`, and clears `NMIE`. The entry address uses `mtvec`, selecting BASE in Direct mode and BASE + 4 × cause in Vectored mode. `mnret` restores state and sets `NMIE`. Software must enable RNMI as needed because `NMIE` resets to zero. A further non-debug trap during RNMI handling enters critical-error handling.

`mnepc` identifies the interrupted execution point. Use `mncause`, BEU records and source registers to locate the fault. Service persistent error sources and accumulated events before returning.

## Error injection {#sec:ras-inject}

ICache and DCache provide MMIO interfaces to test error detection. See [ICache CtrlUnit](frontend/ICache/CtrlUnit.md) and [DCache error handling](memblock/DCache/Error.md) for fields, addresses and limitations.

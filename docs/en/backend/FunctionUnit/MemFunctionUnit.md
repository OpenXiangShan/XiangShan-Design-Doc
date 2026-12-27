# MemFunctionUnit

- Version: V2R2A
- Status: OK
- Date: 2026/12/27
- commit: [XSAI 1476228a](https://github.com/OpenXiangShan/XSAI/tree/1476228a37152c09c0488fa3cd2c03008d3b5848)

The scalar memory functional units include ldu, stu, and mou. XSAI adds MLSU0 to the Mem scheduling and execution path to check addresses and parameters for matrix memory control requests. The instructions supported by each functional unit are listed below:

## ldu

table: Instructions supported by ldu fu

| Functional Unit | Supported Instructions | Extension | Description |
| --------------- | ---------------------- | --------- | ----------- |
| ldu             | FLD                    | D         | scalar      |
| ldu             | FLW                    | F         | scalar      |
| ldu             | LB                     | I         | scalar      |
| ldu             | LBU                    | I         | scalar      |
| ldu             | LD                     | D         | scalar      |
| ldu             | LH                     | I         | scalar      |
| ldu             | LHU                    | I         | scalar      |
| ldu             | LW                     | I         | scalar      |
| ldu             | LWU                    | I         | scalar      |
| ldu             | HLV.B                  |           | scalar      |
| ldu             | HLV.BU                 |           | scalar      |
| ldu             | HLV.D                  |           | scalar      |
| ldu             | HLV.H                  |           | scalar      |
| ldu             | HLV.HU                 |           | scalar      |
| ldu             | HLV.W                  |           | scalar      |
| ldu             | HLV.WU                 |           | scalar      |
| ldu             | HLVX.HU                |           | scalar      |
| ldu             | HLVX.WU                |           | scalar      |

## stu

Table: Instructions Supported by SDU FU

| Functional Unit | Supported Instructions | Extension | Description |
| --------------- | ---------------------- | --------- | ----------- |
| stu             | SB                     | I         | scalar      |
| stu             | SD                     | I         | scalar      |
| stu             | SH                     | I         | scalar      |
| stu             | SW                     | I         | scalar      |
| stu             | FSD                    | D         | scalar      |
| stu             | FSW                    | F         | scalar      |
| stu             | FSH                    | Zfh       | scalar      |
| stu             | CBO_CLEAN              | CBO       | scalar      |
| stu             | CBO_FLUSH              | CBO       | scalar      |
| stu             | CBO_INVAL              | CBO       | scalar      |
| stu             | CBO_ZERO               | CBO       | scalar      |
| stu             | HSV.B                  |           | scalar      |
| stu             | HSV.D                  |           | scalar      |
| stu             | HSV.H                  |           | scalar      |
| stu             | HSV.W                  |           | scalar      |

## mou

Table: Instructions Supported by mou fu

| Functional Unit | Supported Instructions | Extension | Description |
| --------------- | ---------------------- | --------- | ----------- |
| mou             | AMOADD_D               | A         | scalar      |
| mou             | AMOADD_W               | A         | scalar      |
| mou             | AMOAND_D               | A         | scalar      |
| mou             | AMOAND_W               | A         | scalar      |
| mou             | AMOMAX_D               | A         | scalar      |
| mou             | AMOMAX_W               | A         | scalar      |
| mou             | AMOMAXU_D              | A         | scalar      |
| mou             | AMOMAXU_W              | A         | scalar      |
| mou             | AMOMIN_D               | A         | scalar      |
| mou             | AMOMIN_W               | A         | scalar      |
| mou             | AMOMINU_D              | A         | scalar      |
| mou             | AMOMINU_W              | A         | scalar      |
| mou             | AMOOR_D                | A         | scalar      |
| mou             | AMOOR_W                | A         | scalar      |
| mou             | AMOSWAP_D              | A         | scalar      |
| mou             | AMOSWAP_W              | A         | scalar      |
| mou             | AMOXOR_D               | A         | scalar      |
| mou             | AMOXOR_W               | A         | scalar      |
| mou             | LR_D                   | A         | scalar      |
| mou             | LR_W                   | A         | scalar      |
| mou             | SC_D                   | A         | scalar      |
| mou             | SC_W                   | A         | scalar      |

## MLSU

MLSU0 receives matrix memory instructions with the integer base, stride, mx dimensions and an mcfg snapshot. MlsUnit checks the register class, dimensions and scale format for the operation and checks the base through the DTLB and PMP. It returns exceptions or an AMU memory descriptor to the backend.

Table: Instructions Supported by MLSU

| Category             | Instructions                    | Function                                     |
| -------------------- | ------------------------------- | -------------------------------------------- |
| Ordinary load        | mla, mlb, mlc                   | Load A, B, or accumulator C                  |
| Transpose load       | mla.t, mlb.t, mlc.t             | Transpose during loading                     |
| Ordinary store       | msa, msb, msc                   | Store A, B, or accumulator C                 |
| Transpose store      | msa.t, msb.t, msc.t             | Transpose during storing                     |
| Scale load | MLASCALE, MLBSCALE, MLASCALET, MLBSCALET | Load ordinary or transposed A/B scales |
| Scale store | MSASCALE, MSBSCALE, MSASCALET, MSBSCALET | Store ordinary or transposed A/B scales |

Untransposed A, B and C data transfers and A and B scale transfers select whole-register mode with rs2=x0. MlsUnit derives dimensions and stride from physical register capacity.

TS0, SS0 and AS0 write back A/B data, scale factors and C data respectively. See [matrix loads and stores](../../cute/MemoryLoader.md) for alignment and length constraints.

MLSU writes its control results to [AmuCtrlBuffer](../CtrlBlock/AMUCtrlBuffer.md), which sends them to CUTE for data movement after ROB commit. See [MLSU](../../memblock/LSU/MLSU.md) for matrix memory queues, cross-page checks, and translation paths.

See [MlsUnit.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/mem/pipeline/MlsUnit.scala).

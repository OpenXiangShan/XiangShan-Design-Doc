# MemFunctionUnit

- 版本：V2R2A
- 状态：OK
- 日期：2026/12/27
- commit：[XSAI 1476228a](https://github.com/OpenXiangShan/XSAI/tree/1476228a37152c09c0488fa3cd2c03008d3b5848)

标量访存功能单元包括 ldu, stu, mou；XSAI 另在 Mem 调度与执行通路增加 MLSU0，负责矩阵访存控制请求的地址和参数检查。每个功能单元支持的指令如下表：

## ldu

table: ldu fu 支持的指令

| 功能单元 | 支持指令 | 扩展 | 描述   |
| -------- | -------- | ---- | ------ |
| ldu      | FLD      | D    | scalar |
| ldu      | FLW      | F    | scalar |
| ldu      | LB       | I    | scalar |
| ldu      | LBU      | I    | scalar |
| ldu      | LD       | D    | scalar |
| ldu      | LH       | I    | scalar |
| ldu      | LHU      | I    | scalar |
| ldu      | LW       | I    | scalar |
| ldu      | LWU      | I    | scalar |
| ldu      | HLV.B    |      | scalar |
| ldu      | HLV.BU   |      | scalar |
| ldu      | HLV.D    |      | scalar |
| ldu      | HLV.H    |      | scalar |
| ldu      | HLV.HU   |      | scalar |
| ldu      | HLV.W    |      | scalar |
| ldu      | HLV.WU   |      | scalar |
| ldu      | HLVX.HU  |      | scalar |
| ldu      | HLVX.WU  |      | scalar |

## stu

table: sdu fu 支持的指令

| 功能单元 | 支持指令  | 扩展 | 描述   |
| -------- | --------- | ---- | ------ |
| stu      | SB        | I    | scalar |
| stu      | SD        | I    | scalar |
| stu      | SH        | I    | scalar |
| stu      | SW        | I    | scalar |
| stu      | FSD       | D    | scalar |
| stu      | FSW       | F    | scalar |
| stu      | FSH       | Zfh  | scalar |
| stu      | CBO_CLEAN | CBO  | scalar |
| stu      | CBO_FLUSH | CBO  | scalar |
| stu      | CBO_INVAL | CBO  | scalar |
| stu      | CBO_ZERO  | CBO  | scalar |
| stu      | HSV.B     |      | scalar |
| stu      | HSV.D     |      | scalar |
| stu      | HSV.H     |      | scalar |
| stu      | HSV.W     |      | scalar |

## mou

table: mou fu 支持的指令

| 功能单元 | 支持指令  | 扩展 | 描述   |
| -------- | --------- | ---- | ------ |
| mou      | AMOADD_D  | A    | scalar |
| mou      | AMOADD_W  | A    | scalar |
| mou      | AMOAND_D  | A    | scalar |
| mou      | AMOAND_W  | A    | scalar |
| mou      | AMOMAX_D  | A    | scalar |
| mou      | AMOMAX_W  | A    | scalar |
| mou      | AMOMAXU_D | A    | scalar |
| mou      | AMOMAXU_W | A    | scalar |
| mou      | AMOMIN_D  | A    | scalar |
| mou      | AMOMIN_W  | A    | scalar |
| mou      | AMOMINU_D | A    | scalar |
| mou      | AMOMINU_W | A    | scalar |
| mou      | AMOOR_D   | A    | scalar |
| mou      | AMOOR_W   | A    | scalar |
| mou      | AMOSWAP_D | A    | scalar |
| mou      | AMOSWAP_W | A    | scalar |
| mou      | AMOXOR_D  | A    | scalar |
| mou      | AMOXOR_W  | A    | scalar |
| mou      | LR_D      | A    | scalar |
| mou      | LR_W      | A    | scalar |
| mou      | SC_D      | A    | scalar |
| mou      | SC_W      | A    | scalar |

## MLSU

MLSU0 接收矩阵访存指令，读取整数基址、步长和 mx 规模，随指令取得 mcfg 快照。MlsUnit 根据访存类别检查寄存器号、规模和缩放格式，并通过 DTLB 和 PMP 检查起始基址。后端接收异常信息或 AMU 访存描述符。

Table: MLSU 支持的指令

| 类别 | 指令 | 功能 |
| ---- | ---- | ---- |
| 普通装载 | mla、mlb、mlc | 装载 A、B 或累加器 C |
| 转置装载 | mla.t、mlb.t、mlc.t | 装载时转置 |
| 普通存储 | msa、msb、msc | 存储 A、B 或累加器 C |
| 转置存储 | msa.t、msb.t、msc.t | 存储时转置 |
| 缩放因子装载 | MLASCALE、MLBSCALE、MLASCALET、MLBSCALET | 普通或转置读取 A/B 缩放因子 |
| 缩放因子存储 | MSASCALE、MSBSCALE、MSASCALET、MSBSCALET | 普通或转置写出 A/B 缩放因子 |

非转置的 A、B、C 数据及 A、B 缩放因子访存均可用 rs2=x0 选择整寄存器形式。MlsUnit 按寄存器物理容量生成规模和步长。

A/B 数据、缩放因子与 C 数据分别由 TS0、SS0 和 AS0 写回。各类存储的对齐和长度条件见[矩阵加载与存储](../../cute/MemoryLoader.md)。

MLSU 的控制结果写入 [AmuCtrlBuffer](../CtrlBlock/AMUCtrlBuffer.md)，待 ROB 提交后送往 CUTE 执行数据搬运。矩阵访存的队列、跨页检查和翻译路径见 [MLSU](../../memblock/LSU/MLSU.md)。

实现见 [MlsUnit.scala](https://github.com/OpenXiangShan/XSAI/blob/1476228a37152c09c0488fa3cd2c03008d3b5848/src/main/scala/xiangshan/mem/pipeline/MlsUnit.scala)。

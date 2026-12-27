# 前言 {.unnumbered .unlisted}

香山原生AI处理器，简称香山AI（XSAI），是一款兼顾高性能通用计算和AI推理的“通推一体” AICPU。

本文档为《香山原生AI处理器设计文档》，详细介绍了 XSAI 处理器 IP 的微架构设计实现细节。

XSAI 基于昆明湖 V2 微架构，主要包括控制核、CUTE 矩阵计算单元和高带宽二级缓存 HBL2。控制核承担通用计算、向量运算和矩阵任务控制，CUTE 执行矩阵计算，HBL2 为控制核与 CUTE 提供一致性存储访问。主要模块及协作关系见[总体架构](overview.md)。

本文档的在线版本与 PDF 发布页如下：

* 网页版：[昆明湖 V2R2A（XSAI）设计文档](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v2r2a/)
* PDF 发布页：[XiangShan-Design-Doc Releases](https://github.com/OpenXiangShan/XiangShan-Design-Doc/releases)

您可访问香山文档网站 [docs.xiangshan.cc](https://docs.xiangshan.cc/) 获取更多文档。

本文档以中文为源文档，源文件托管于 GitHub，英文版随中文内容同步更新。欢迎您参与校对、纠错与翻译工作，共同完善文档内容！

## 声明 {.unnumbered .unlisted}

版权所有 © 2024 - 2025 香山开源处理器团队·北京开源芯片研究院

本文档采用“[知识共享 署名 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)”协议公开发布。您可以根据该协议的规定，自由地使用、修改、分发本文档，但必须给出恰当的署名、表明原始许可协议、标注是否对原始文档作了修改。具体许可条款以知识共享组织公布的完整法律文本为准。

本文档仅提供阶段性信息，可能不定期根据实际情况更新。除非另有约定，本文档中的所有陈述、信息和建议不构成任何明示或暗示的担保。

## 版本信息 {.unnumbered .unlisted}

本文所述 {{processor_name}} 设计以 2026-12-27 的 XSAI `master` 为准。CUTE 和 XSAICache 的版本由该提交的子模块指针确定。

| 仓库 | 分支或集成来源 | 源码提交 |
| --- | --- | --- |
| [XSAI](https://github.com/OpenXiangShan/XSAI) | `origin/master` | [`1476228a3715`](https://github.com/OpenXiangShan/XSAI/commit/1476228a37152c09c0488fa3cd2c03008d3b5848) |
| [CUTE](https://github.com/OpenXiangShan/CUTE) | XSAI 子模块指针 | [`36d1527f5ee4`](https://github.com/OpenXiangShan/CUTE/commit/36d1527f5ee490626b6a5043ae347f839518bf3e) |
| [XSAICache](https://github.com/OpenXiangShan/XSAICache) | XSAI 子模块指针 | [`fdd005d96ddb`](https://github.com/OpenXiangShan/XSAICache/commit/fdd005d96ddbc031c8a9f0d525021428a9a77f93) |

各章用 `DefaultMatrixConfig` 给出默认值。CUTE 的寄存器容量、阵列规模、归约宽度和精度集合由[配置空间](cute/Configuration.md)确定。

[@sec:cute-types] [支持的精度与峰值算力](cute/index.md#sec:cute-types)列出每拍运算量，[矩阵乘加数值规约](cute/Numerics.md)给出分块、舍入和位级算例。默认每核 HBL2 有 8 个 bank，开启[矩阵引导预取](cache/l2cache/MatrixPrefetch.md)。

| 日期       | 版本            | 说明                                         |
| ---------- | --------------- | -------------------------------------------- |
| 2026-12-27 | kunminghu-v2r2a | 更新矩阵指令、任务调度、寄存器组织、混合精度计算、访存和预取设计，补充配置空间、分精度算力、乘加数值规约及 ECC 与 RNMI 处理 |
| 2026-10-16 | kunminghu-v2r2a | XSAI 控制核、矩阵访存、HBL2 与 CUTE 设计说明 |

# Preface {.unnumbered .unlisted}

XiangShan's native AI processor, XiangShan AI (XSAI), is an AICPU that integrates high-performance general-purpose computing and AI inference.

This document, _XiangShan Native AI Processor Design Document_, describes the microarchitecture and implementation of the XSAI processor IP.

XSAI builds on the Kunminghu V2 microarchitecture. Its main components are the control core, the CUTE matrix compute unit, and the high-bandwidth L2 cache (HBL2). The control core handles general-purpose computing, vector operations, and matrix task control. CUTE performs matrix computation, and HBL2 provides coherent memory access for the control core and CUTE. See [Architecture Overview](overview.md) for the main modules and their relationships.

The online documentation and PDF releases are available at:

* Website: [Kunminghu V2R2A (XSAI) Design Document](https://docs.xiangshan.cc/projects/design/en/kunminghu-v2r2a/)
* PDF releases: [XiangShan-Design-Doc Releases](https://github.com/OpenXiangShan/XiangShan-Design-Doc/releases)

You can visit the XiangShan Documentation website [docs.xiangshan.cc](https://docs.xiangshan.cc/) for more documents.

Chinese is the source language of this document. The source files are hosted on GitHub, and the English version is updated alongside the Chinese content. You are welcome to help improve the documentation through proofreading, corrections, and translation.

## Notice {.unnumbered .unlisted}

Copyright © 2024–2025 The XiangShan Team · Beijing Institute of Open Source Chip

This document is publicly released under the “[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)” license. You are free to use, modify, and distribute this document under the terms of the license, provided that you give appropriate credit, indicate the original license, and note if any changes were made. For full details, please refer to the complete legal text published by Creative Commons.

This document provides interim information and may be updated periodically as needed. Unless otherwise specified, all statements, information, and recommendations contained herein do not constitute any express or implied warranties.

## Version Information {.unnumbered .unlisted}

The {{processor_name}} design follows XSAI `master` as of December 27, 2026. The XSAI commit pins the CUTE and XSAICache revisions.

| Repository                                              | Branch or Integration Source | Source Commit                              |
| ------------------------------------------------------- | ---------------------------- | ------------------------------------------ |
| [XSAI](https://github.com/OpenXiangShan/XSAI) | `origin/master` | [`1476228a3715`](https://github.com/OpenXiangShan/XSAI/commit/1476228a37152c09c0488fa3cd2c03008d3b5848) |
| [CUTE](https://github.com/OpenXiangShan/CUTE) | XSAI submodule pointer | [`36d1527f5ee4`](https://github.com/OpenXiangShan/CUTE/commit/36d1527f5ee490626b6a5043ae347f839518bf3e) |
| [XSAICache](https://github.com/OpenXiangShan/XSAICache) | XSAI submodule pointer | [`fdd005d96ddb`](https://github.com/OpenXiangShan/XSAICache/commit/fdd005d96ddbc031c8a9f0d525021428a9a77f93) |

Defaults refer to `DefaultMatrixConfig`. See [Configuration space](cute/Configuration.md) for register capacity, array size, reduction width and precisions.

See [@sec:cute-types] [Supported precisions and peak throughput](cute/index.md#sec:cute-types) for operations per cycle and [MMA numerical specification](cute/Numerics.md) for grouping, rounding and bit-level examples. HBL2 defaults to eight banks per core with [matrix-guided prefetching](cache/l2cache/MatrixPrefetch.md).

| Date       | Version         | Description                                                   |
| ---------- | --------------- | ------------------------------------------------------------- |
| 2026-12-27 | kunminghu-v2r2a | Updated matrix instructions, scheduling, register organization, mixed-precision computation, memory accesses and prefetching. Added configuration ranges, per-precision throughput, MAC numerical rules and ECC and RNMI handling |
| 2026-10-16 | kunminghu-v2r2a | XSAI control core, matrix memory paths, HBL2, and CUTE design |

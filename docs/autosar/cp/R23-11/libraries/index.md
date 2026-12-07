---
title: "库（Libraries）"
---

AUTOSAR 库是一组为相关目的而提供的函数集合（如 CRC 计算、E2E 通信保护、定点/浮点数学与插值等）。库可以被基础软件模块（包括 RTE）、SW-C、其他库或集成代码调用；它们在调用者的上下文中、于同一保护环境中运行，只能调用库，可重入、无内部状态、不需要初始化，并且是同步的（没有等待点）。本节收录 AUTOSAR 规范中库相关文档与说明性指南的中文翻译。

## 文章

- [Macro Encapsulation of Interpolation Calls（插值调用宏封装）](macro_encapsulation_of_interpolation_calls/index.md)
- [Specification of CRC Routines（CRC 例程规范）](crc/index.md)
- [Specification of SW-C End-to-End Communication Protection Library（SW-C 端到端通信保护库规范）](e2e/index.md)
- [Specification of Bit Handling Routines（位处理例程规范）](bfx/index.md)
- [Specification of Basic Software Multicore Library（基础软件多核库规范）](bmc/index.md)
- [Specification of Floating Point Math Routines（浮点数学例程规范）](mfl/index.md)
- [Specification of Fixed Point Math Routines（定点数学例程规范）](mfx/index.md)
- [Specification of Floating Point Interpolation Routines（浮点插值例程规范）](ifl/index.md)
- [Specification of Fixed Point Interpolation Routines（定点插值例程规范）](ifx/index.md)
- [Specification of Extended Fixed Point Routines（扩展定点例程规范）](efx/index.md)

## 相关内容

- [CP AUTOSAR 总览](../../index.md)
* [R23-11 版本总览](../index.md)

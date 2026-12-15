---
title: "库（Libraries）"
---

**AUTOSAR** 库是一组为相关目的而提供的函数集合（如内存操作、CRC 计算、E2E 通信保护、定点/浮点数学与插值等）。库可以被基础软件模块（包括 RTE）、SW-C、其他库或集成代码调用；它们在调用者的上下文中、于同一保护环境中运行，只能调用库，可重入、无内部状态、不需要初始化，并且是同步的（没有等待点）。本页面收录 **R25-11** 版本中已翻译的库规范。

## 文章

* [Specification of MSFLibrary（内存标准函数库规范）](msf_library/index.md)

## 相关内容

* [R25-11 版本总览](../index.md)
* [R23-11 库](../../R23-11/libraries/index.md)
* [CP AUTOSAR 总览](../../index.md)

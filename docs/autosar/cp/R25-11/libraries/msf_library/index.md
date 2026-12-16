---
title: "Specification of MSFLibrary（内存标准函数库规范）"
spec: AUTOSAR_CP_SWS_MSFLibrary
release: R25-11
---

<!-- 源文档 AUTOSAR_CP_SWS_MSFLibrary（R25-11），Type A。源 ch.6 Requirements Tracing 与附录 A（Not applicable requirements）按 STANDARD.md §1 丢弃；ch.9 Sequence diagrams 为 None，按占位规则省略；源 ch.10 配置规范含「库无配置、本章为空」的实际说明句，保留为 §8。源 7.5 Security Events 译为 §6.5。源 8.3.1–8.3.4 的例程组为英文散文标题，文章保留为 §7.3.x 中文组标题，函数条目下沉为 §7.3.x.1；源 8.7 Version API → §7.7。需求项 ID 整体省略；源文内联约束引用 [CP_SWS_Msf_CONSTR_00001] 与 versioninfo 参数说明中的 [SRS_BSW_00321] 按 STANDARD.md §4 的源文忠实内联引用例外保留。附录 B 的编号列作为数据原样保留。源文档异常：① 8.3.4 MemSet 服务表在 markdown 中被分页符与误入的 8.6.1「无强制接口」表碎片切断，已按同版本 PDF 第 16–17 页复原；② 8.3.2 的 Description 与后续正文使用 NrOfElements，而 Syntax/参数表使用 NrOfDWords，照源保留，未统一；③ MemMove 的服务 ID 为 0x30，照源保留；④ 所有 API 项在源文档中标记为 DRAFT，该状态属文档元数据，不写入译文；⑤ 源 §7.4 只有开发/运行时/生产/扩展生产四类错误小节，无瞬态故障小节，不自行增补；⑥ 表号沿用源文档的「表8.1」（Bfx 等库文章先例，不随章节重编号）。 -->

## 1. 简介和功能概述

本规范定义 **AUTOSAR** 内存标准函数库（**Memory Standard Function Library**，**Msf**）的功能与 **API**。

本规范提供的功能类似于 **C** 环境所提供的现有标准函数（见 [\[1, ISO-IEC-9899-1999\]](#ref-1)）。**AUTOSAR** 提供本规范，是为了统一现有的类似函数，并避免依赖编译器供应商提供的现有 &lt;string.h&gt;。

## 2. 缩略语

以下术语表包含与 **Msf** 模块相关、但未包含在 [\[2, AUTOSAR 术语表\]](#ref-2) 中的缩略语和缩写。

**Msf**
> 内存标准函数（**Memory Standard Functions**）

## 3. 相关文档

### 3.1. 输入文件和相关标准与规范

<a id="ref-1"></a>[1] ISO/IEC 9899:1999
> <https://www.iso.org>

<a id="ref-2"></a>[2] Glossary
> AUTOSAR_FO_TR_Glossary

<a id="ref-3"></a>[3] General Specification of Basic Software Modules
> AUTOSAR_CP_SWS_BSWGeneral

<a id="ref-4"></a>[4] Requirements on Libraries
> AUTOSAR_CP_RS_Libraries

<a id="ref-5"></a>[5] General Requirements on Basic Software Modules
> AUTOSAR_CP_RS_BSWGeneral

<a id="ref-6"></a>[6] Specification of Platform Types for Classic Platform
> AUTOSAR_CP_SWS_PlatformTypes

### 3.2. 相关规范

**AUTOSAR** 提供了基础软件模块通用规范 [\[3, SWS BSW General\]](#ref-3)，该规范也适用于 **BSW** 模块，并（部分地）适用于库。

## 4. 约束和假设

### 4.1. 限制

无限制。

### 4.2. 汽车域的适用性

无限制。

## 5. 对其他模块的依赖

无对其他模块的依赖。

## 6. 功能规格

### 6.1. API 行为

本库提供各种经过运行时优化的内存处理函数。

以下函数应作为 **C** 标准库（见 [\[1, ISO-IEC-9899-1999\]](#ref-1)）&lt;string.h&gt; 中相应函数的替代品：

* 内存块复制函数：string.h/memcpy -> [Msf_MemCopy](#7311-msf_memcopy)
* 面向重叠内存区域的内存块复制函数：string.h/memmove -> [Msf_MemMove](#7331-msf_memmove)
* 内存填充函数：string.h/memset -> Msf_MemSet_TypeMn

此外，还为 32 位对齐区域提供了优化的 memcopy：

[Msf_MemCopyAligned_u32](#7321-msf_memcopyaligned_u32)

### 6.2. 初始化和关闭

由于 **Msf** 是一个库，因此不需要初始化，也没有关闭功能。

### 6.3. 库 API 的使用

**Msf API** 可以由 **BSW** 模块或 **SWC** 直接调用。不需要端口定义，它是纯粹的函数调用。

库的使用应有文档记录。如果 **BSW** 模块或 **SWC** 使用了某个库，开发者应在 **BSWMDT** / **SWCT** 中添加一个 Implementation.DependencyOnArtifact。

### 6.4. 错误分类

《**General Specification of Basic Software Modules**》（基础软件模块通用规范）[\[3\]](#ref-3) 第 7.2 节「**Error Handling**」（错误处理）详细描述了基础软件的错误处理。其中最重要的是，它构成了一个由 **BSW** 模块中可能发生的五种错误类型组成的分类方案。

由于库不依赖其他 **BSW** 模块，因此库不报告错误。

#### 6.4.1. 开发错误

不存在开发错误。

#### 6.4.2. 运行时错误

不存在运行时错误。

#### 6.4.3. 生产错误

不存在生产错误。

#### 6.4.4. 扩展生产错误

不存在扩展生产错误。

### 6.5. 安全事件

本模块不报告安全事件。

## 7. API规范

### 7.1. 导入的类型

在本章中，列出了从以下文件包含的所有类型。

| 模块 | 头文件 | 导入类型 |
| --- | --- | --- |
| Std | Std_Types.h | Std_VersionInfoType |

可以观察到，由于 **C** 语言提供的整数类型的大小是由实现定义的，因此每种整数类型可表示的值的范围在不同的实现之间会有所不同。

因此，为了提高软件的可移植性，这些类型定义在 [\[6\]](#ref-6) 中。库例程名称中使用了以下助记符（**mnemonic**）。

**注意：**

返回类型/参数类型为布尔型的 **API** 的命名约定为 `_u8`，应将其解释为 `_b`（**Boolean**，布尔）。

如果返回类型/参数类型中没有布尔数据类型，则 `_u8` 仅应解释为 `_u8`。

表8.1：基本类型（**Base Types**）

| 大小 | 平台类型 | 助记符 |
| --- | --- | --- |
| 无符号 8 位 | boolean | u8 |
| 有符号 8 位 | sint8 | s8 |
| 有符号 16 位 | sint16 | s16 |
| 有符号 32 位 | sint32 | s32 |
| 无符号 8 位 | uint8 | u8 |
| 无符号 16 位 | uint16 | u16 |
| 无符号 32 位 | uint32 | u32 |

作为本文档其余部分的约定：

* 助记符将用于例程的名称中（使用 &lt;InTypeMn1&gt;，表示输入 1 的类型助记符）；
* 真实类型将用于例程原型的描述中（使用 &lt;InType&gt; 或 &lt;OutType&gt;）。

### 7.2. 类型定义

**Msf** 模块没有类型定义。

### 7.3. 函数定义

#### 7.3.1. 内存复制例程（**Memory Copy Routine**）

##### 7.3.1.1. Msf_MemCopy

**说明**: 将 `NrOfBytes` 个字节的值从源 `Src` 所指向的位置直接复制到目标 `Dest` 所指向的内存块。服务 ID 0x0100。本服务为同步调用，可重入。参数 Src（in）：指向源输入数据的指针。参数 NrOfBytes（in）：块大小。参数（inout）：无。参数 Dest（out）：指向目标数据的指针。返回值：`void*`，`Dest` 地址的副本。可通过 **Msf.h** 获得。

```C
void* Msf_MemCopy ( void* Dest, const void* Src, uint32 NrOfBytes )
```

源指针和目标指针所指向对象的底层类型对本函数无关紧要，其结果是数据的二进制副本。若要对 32 位对齐的 32 位双字执行更快的复制操作，请使用 [Msf_MemCopyAligned_u32](#7321-msf_memcopyaligned_u32)。

**数组大小限制（Array size restrictions）**

为避免未定义行为，目标参数和源参数所指向的数组大小应至少为 `NrOfBytes` 字节，且不得重叠。这适用于 Msf_MemCopy 和 [Msf_MemCopyAligned_u32](#7321-msf_memcopyaligned_u32)。

#### 7.3.2. 对齐内存复制例程（**Aligned Memory Copy Routine**）

##### 7.3.2.1. Msf_MemCopyAligned_u32

**说明**: 将源指针 `Src` 所指位置起的 `NrOfElements` 个 32 位字的值直接复制到目标指针 `Dest` 所指的内存块。源地址和数据内存地址应按数据类型对齐。源数据区域和目标数据区域不得重叠。服务 ID 0x0101。本服务为同步调用，可重入。参数 Src（in）：指向源输入数据的指针。参数 NrOfDWords（in）：32 位双字元素的数量。参数（inout）：无。参数 Dest（out）：指向目标数据的指针。返回值：`uint32*`，指向目标数据的指针。可通过 **Msf.h** 获得。

```C
uint32* Msf_MemCopyAligned_u32 ( uint32* Dest, const uint32* Src, uint32 NrOfDWords )
```

源地址和数据内存地址应对齐到 32 位边界。本函数不得对未对齐的指针访问执行任何前导补齐（run-in）处理。对于未对齐到 32 位边界、或字宽为 8 位或 16 位的数据，请使用 [Msf_MemCopy](#7311-msf_memcopy)。

另请考虑 [CP_SWS_Msf_CONSTR_00001]。

与 [Msf_MemCopy](#7311-msf_memcopy) 和 [Msf_MemMove](#7331-msf_memmove) 不同，大小参数 `NrOfElements` 定义的是 32 位双字的数量，而不是字节数。

#### 7.3.3. 内存移动例程（**Memory Move Routine**）

##### 7.3.3.1. Msf_MemMove

**说明**: 将 `NrOfBytes` 个字节的值从源指针 `Src` 所指向的位置直接复制到目标 `Dest` 所指向的内存块。复制过程如同使用了一个中间缓冲区，因此允许目标区域与源区域重叠。服务 ID 0x30。本服务为同步调用，可重入。参数 Src（in）：指向源输入数据的指针。参数 NrOfBytes（in）：块大小。参数（inout）：无。参数 Dest（out）：指向目标数据的指针。返回值：`void*`，`Dest` 地址的副本。可通过 **Msf.h** 获得。

```C
void* Msf_MemMove ( void* Dest, const void* Src, uint32 NrOfBytes )
```

源指针和目标指针所指向对象的底层类型对本函数无关紧要，其结果是数据的二进制副本。函数实现应在不使用任何临时缓冲区的情况下进行复制。如果目标地址大于源地址，则复制循环的方向为从右到左；否则为从左到右。

#### 7.3.4. 内存填充例程（**Memory Filling Routine**）

##### 7.3.4.1. Msf_MemSet_&lt;TypeMn&gt;

**说明**: 将 `Dest` 所指向内存块的前 `NrOfElements` 个、类型为 **API** 类型 `<Type>` 的字设置为指定值。服务 ID 0x40 至 0x42。本服务为同步调用，可重入。参数 Pattern（in）：填充模式。参数 NrOfElements（in）：元素数量。参数（inout）：无。参数 Dest（out）：指向目标数据的指针。返回值：`<Type>*`，指向目标数据的指针。可通过 **Msf.h** 获得。

```C
<Type>* Msf_MemSet_<TypeMn> (
    <Type>* Dest,
    <Type> Pattern,
    uint32 NrOfElements
)
```

**函数列表：**

| 函数 ID [hex] | 函数原型 |
| --- | --- |
| 0x40 | `uint8 *Msf_MemSet_u8(uint8 *Dest, uint8 Pattern, uint32 NrOfElements)` |
| 0x41 | `uint16 *Msf_MemSet_u16(uint16 *Dest, uint16 Pattern, uint32 NrOfElements)` |
| 0x42 | `uint32 *Msf_MemSet_u32(uint32 *Dest, uint32 Pattern, uint32 NrOfElements)` |

### 7.4. 回调通知

**Msf** 库没有回调通知。

### 7.5. 调度函数

**Msf** 库没有调度函数。

### 7.6. 期望接口

无期望接口。

#### 7.6.1. 强制接口

不存在强制接口。

#### 7.6.2. 可选接口

不存在可选接口。

#### 7.6.3. 可配置接口

无可配置接口。

### 7.7. 版本 API（**Version API**）

#### 7.7.1. Msf_GetVersionInfo

**说明**: 返回本库的版本信息。服务 ID 0xff。本服务为同步调用，可重入。参数（in）：无。参数（inout）：无。参数 versioninfo（out）：指向存储本模块版本信息的位置的指针，格式遵循 [SRS_BSW_00321]。返回值：无。可通过 **Msf.h** 获得。

```C
void Msf_GetVersionInfo ( Std_VersionInfoType* versioninfo )
```

## 8. 配置规范

总体而言，本章定义配置参数及其到容器的聚类组织。由于库没有配置，本章为空。

## B. AUTOSAR 可追溯项变更历史

请注意，本章中的列表还包含在后续版本中已从规范中移除的可追溯项。这些项在文档中不会显示为超链接。

### B.1. 本文档按照 AUTOSAR 发行版 R24-11 的变更历史

#### B.1.1. R24-11 中新增的规范项

表B.1：R24-11 中新增的规范项（**Added Specification Items in R24-11**）

| 编号 | 标题 |
| --- | --- |
| [CP_SWS_Msf_00003] | Msf_MemCopy API 函数的定义 |
| [CP_SWS_Msf_00005] | Msf_MemCopyAligned_u32 API 函数的定义 |
| [CP_SWS_Msf_00007] | Msf_MemMove API 函数的定义 |
| [CP_SWS_Msf_00009] | Msf_MemSet_&lt;TypeMn&gt; API 函数的定义 |
| [CP_SWS_Msf_00011] | Msf_GetVersionInfo API 函数的定义 |
| [CP_SWS_Msf_00012] | Msf 模块导入数据类型的定义 |
| [CP_SWS_Msf_00013] | Msf 模块所需强制接口的定义 |
| [CP_SWS_Msf_00014] | Msf 模块所请求可选接口的定义 |

#### B.1.2. R24-11 中变更的规范项

无。

#### B.1.3. R24-11 中删除的规范项

无。

#### B.1.4. R24-11 中新增的约束

表B.2：R24-11 中新增的约束（**Added Constraints in R24-11**）

| 编号 | 标题 |
| --- | --- |
| [CP_SWS_Msf_CONSTR_00001] | 数组大小限制 |

#### B.1.5. R24-11 中变更的约束

无。

#### B.1.6. R24-11 中删除的约束

无。

### B.2. 本文档按照 AUTOSAR 发行版 R25-11 的变更历史

#### B.2.1. R25-11 中新增的规范项

无。

#### B.2.2. R25-11 中变更的规范项

无。

#### B.2.3. R25-11 中删除的规范项

无。

#### B.2.4. R25-11 中新增的约束

无。

#### B.2.5. R25-11 中变更的约束

无。

#### B.2.6. R25-11 中删除的约束

无。

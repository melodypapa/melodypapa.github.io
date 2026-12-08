---
title: "Data Distribution Service Transformer（数据分发服务转换器）"
spec: AUTOSAR_CP_SWS_DataDistributionServiceTransformer
release: R25-11
---

<!-- 源文档 AUTOSAR_CP_SWS_DataDistributionServiceTransformer（R25-11），Type A 模块规范；按七章骨架 + 内容型续编章节组织。源第 6 章「Requirements Tracing」为纯 ID 追溯表，按骨架决议整章省略，故功能规格编号 7.x → 6.x、API 编号 8.x → 7.x；源附录 A「Not applicable requirements」按骨架决议省略；源附录 C「Referenced Meta Classes」以内容型续编章节「10. 引用的元类」呈现（源表号 C.x 改以类名子标题组织）；源附录 B 译为「B. AUTOSAR 可追溯项变更历史」，B.1.1 的 PDF 四列断行表格已还原为规范项 ID 列表，表尾被截断的 CP_SWS_DdsXf_00751、CP_SWS_DdsXf_91002 依正文补全，B.1.4 约束项以列表呈现。源需求项 ID 标记、Upstream requirements 元数据、Status/atp 标签与 ⌈ ⌋ 定界符整体省略，需求项以粗体标题 + 段落呈现。文档元信息「Known Limitations」省略。图 7.1–7.4 为内容插图，已提取嵌入；源表 2.1、2.2 按第 2 章规则以粗体词条 + 引用块呈现，表 7.1、7.2 与错误分类表以 GFM 呈现。 -->

## 1. 简介和功能概述

本规范描述 **AUTOSAR Classic Platform** 中 **Data Distribution Service Transformer**（**DDS** 转换器）的功能、API 和配置。

DDS 转换器的作用是将应用层的输入数据元素（`VariableDataPrototype`）和操作（`ClientServerOperation`）复制到 **RTE** 提供的缓冲区中。反之，DDS 转换器必须将接收到的数据复制到应用提供的缓冲区的数据元素中。

这些过程在本文档中称为 `VariableDataPrototype` 和 `ClientServerOperation` 的编组（**Marshalling**）与解编组（**Unmarshalling**）。

DDS 转换器是无状态的，无需存储任何状态信息。

与 SOME/IP [\[1\]](#ref-1) 不同，DDS 转换器不实现网络协议。其作用是在同一 **ECU** 内，通过缓冲区对 **RTE** 与 Dds 之间交换的信息进行编码和解码（见图 7.1）。

图7.1：DDS 转换器概览（**Overview of DDS Transformer**）

![Figure7-1.png](Figure7-1.png)

图 7.1 展示了 **AUTOSAR Classic Platform** 通信栈中 DDS 转换器与 Dds 一起用于服务器侧 `ClientServerInterface` 应用示例的情形。

当 **SW-C** 发起一次配置为需要转换的跨 **ECU** 通信时，**SW-C** 将数据交给 **RTE**。**RTE** 执行配置的转换器链，其中包含 DDS 转换器。

首先，**RTE** 通过 DdsXf 执行应用样本，后者创建 **SW-C** 数据的副本（注意：数据被复制到 **RTE** 提供的内存缓冲区中），并将其作为 **PDU** 发送给 Dds。随后，Dds 从 **PDU** 中提取数据、进行序列化，并打包成一个或多个 **DDS-RTPS** 消息 **PDU**。最后，该 **PDU** 被发送到网络栈（**SoAd**、**TcpIp** 等）。

接收侧的 DDS 转换器以对称方式将数据从接收到的 **PDU** 复制回原始数据结构。这些数据被交给接收 **SW-C**。从 **SW-C** 的角度看，数据是否被转换是完全透明的。DDS 转换器还提供了为该转换器类规定的一部分转换器错误，并且仅支持异位（**out-of-place**）缓冲区处理。

DDS 转换器是类别为 `Serializer` 的转换器。

按照 [\[4\]](#ref-4) 的转换器类规定，每个转换器链中每个转换器类最多只允许一个转换器，且 `Serializer` 类转换器应将结构化数据类型映射为线性字节数组，因此 DDS 转换器只能位于转换器链的首位。该性质由源文档的相应需求项形式化。

此外，如果安全（**safety**）与信息安全（**security**）的处理在 Dds 范围内执行，则不得将其他转换器与 DDS 转换器组合定义，如 [\[7\]](#ref-7) 中 `[constr_3822]` 所述。

DDS 转换器没有模块特定的 **EcuC**，因为其全部配置基于 `DdsTransformationDescription` 和 `DdsTransformationISignalProps`。

图7.2：DDS 转换器特定配置（**DDS Transformer Specific Configuration**）

![Figure7-2.png](Figure7-2.png)

表7.1：DdsTransformationDescription

| 类 | DdsTransformationDescription |
| --- | --- |
| 注意 | `DdsTransformationDescription` 用于规定 DDS 转换器特定的属性。 |
| 基类 | `ARObject`、`Describable`、`TransformationDescription` |
| 聚合自 | `TransformationTechnology.transformationDescription` |
| 属性 | 类型、多重性、类别与注意均为空 |

表7.2：DdsTransformationISignalProps

| 类 | «atpVariation» DdsTransformationISignalProps |
| --- | --- |
| 注意 | `DdsTransformationISignalProps` 类为 DDS 转换器规定 **ISignal** 特定的配置属性。 |
| 基类 | `ARObject`、`Describable`、`TransformationISignalProps` |
| 聚合自 | `ISignal.transformationISignalProps`、`ISignalGroup.transformationISignalProps` |
| 属性 | 类型、多重性、类别与注意均为空 |

**DDS 转换器配置**：DDS 转换器应按 [\[7\]](#ref-7) 中定义的 `[constr_3821]` 进行配置。

## 2. 缩略语、缩写和定义

下文词汇表包括与 DDS 转换器模块相关、但 [\[2\]](#ref-2) 中未包含的缩略语、缩写和定义。

### 2.1. 缩略语和缩写

**Dds**
> 数据分发服务基础软件模块（即 **AUTOSAR CP** 中的 **DDS** 中间件实现）

**DdsXf**
> 数据分发服务转换器，**DDS** 转换器

### 2.2. 定义

**TransactionHandle**
> 参见 [\[3\]](#ref-3) 中的 `SWS_Rte_08732`。

## 3. 相关文档

### 3.1. 输入文件和相关标准与规范

<a id="ref-1"></a>[1] Specification of SOME/IP Transformer（AUTOSAR_CP_SWS_SOMEIPTransformer）
> [AUTOSAR SOME/IP Transformer（SOME/IP转换器）](../../../R23-11/communication/someipxf/index.md)

<a id="ref-2"></a>[2] Glossary（AUTOSAR_FO_TR_Glossary）
> [AUTOSAR 术语表](../../../../glossary.md)

<a id="ref-3"></a>[3] Specification of RTE Software（AUTOSAR_CP_SWS_RTE）
> [AUTOSAR RTE](../../../R23-11/rte/rte/index.md)

<a id="ref-4"></a>[4] General Specification of Transformers（AUTOSAR_CP_ASWS_TransformerGeneral）

<a id="ref-5"></a>[5] Requirements on Transformer（AUTOSAR_CP_RS_Transformer）

<a id="ref-6"></a>[6] General Requirements on Basic Software Modules（AUTOSAR_CP_RS_BSWGeneral）

<a id="ref-7"></a>[7] System Template（AUTOSAR_CP_TPS_SystemTemplate）

<a id="ref-8"></a>[8] Specification of Data Distribution Service for Classic Platform（AUTOSAR_CP_SWS_DataDistributionService）
> [Data Distribution Service for Classic Platform（经典平台数据分发服务）](../../../R23-11/communication/data_distribution/index.md)

<a id="ref-9"></a>[9] Specification of Platform Types for Classic Platform（AUTOSAR_CP_SWS_PlatformTypes）

<a id="ref-10"></a>[10] General Specification of Basic Software Modules（AUTOSAR_CP_SWS_BSWGeneral）

### 3.2. 相关规范

**AUTOSAR** 提供了关于转换器的通用规范 [\[4\]](#ref-4)，该规范对 **DDS** 转换器同样有效。因此，「ASWS Transformer General」规范应被视为 **DDS** 转换器的附加且必需的规范。

## 4. 约束和假设

当使用 `SenderReceiverInterface` 或 `ClientServerInterface` 通信时，**DDS** 转换器可用于所有域应用。

`TriggerInterface` 类型的数据结构由一个长度等于零的 **ISignal** 组成，而 DdsXf 仅为 `ClientServerInterface` 提供基础设施报头。因此，**DDS** 转换器不支持 `TriggerInterface` 和 `DdsXf_ExtractProtocolHeaderFields` 函数。

### 4.1. 限制

**DDS** 转换器适用 [\[4\]](#ref-4) 中所有通用转换器限制。

## 5. 对其他模块的依赖

必须存在 **AUTOSAR RTE** [\[3\]](#ref-3) 才能执行转换器。

### 5.1. 文件结构

源代码文件结构在 [\[4\]](#ref-4) 中定义。

## 6. 功能规格

### 6.1. 转换器基础设施报头

**DDS** 转换器基础设施报头参数是 **DDS** 转换器仅在 `ClientServerInterface` 上下文中添加到所提供缓冲区的附加信息。

该信息由 Dds 用于支持由 **DDS** 中间件实现的请求-响应方法特性，如 [\[8\]](#ref-8) 所述。

#### 6.1.1. 基础设施报头定义

**DdsXf 基础设施报头定义**：DdsXf 基础设施报头应按如下方式定义：

- `requestId` [32 位]
  - `clientId` [16 位]
  - `sequenceCounter` [16 位]
- `reserved` [24 位]
- `returnValue` [8 位]

图7.3：基础设施报头的格式（**Format of infrastructure header**）

![Figure7-3.png](Figure7-3.png)

#### 6.1.2. 基础设施报头的 reserved 参数

**基础设施报头的 reserved 参数**：基础设施报头数据结构的 `reserved` 参数应设置为 `0`。

转换后缓冲区的完整内存布局如图 7.4 所示。

图7.4：完整缓冲区（**The complete buffer**）

![Figure7-4.png](Figure7-4.png)

### 6.2. 参数和数据结构的编组

#### 6.2.1. 基本数据类型的编组

**基本数据类型的编组**：DdsXf 应将源 **AUTOSAR** 基本数据类型的原始副本写入所提供的内存缓冲区。

#### 6.2.2. ARRAY 类别 ImplementationDataType 的编组

**ARRAY 类别 ImplementationDataType 的编组**：DdsXf 应将类别为 `ARRAY` 的源 `ImplementationDataType` 的原始副本写入所提供的内存缓冲区。

#### 6.2.3. STRUCTURE 类别 ImplementationDataType 的编组

**STRUCTURE 类别 ImplementationDataType 的编组**：DdsXf 应将类别为 `STRUCTURE` 的源 `ImplementationDataType` 的原始副本写入所提供的内存缓冲区。

#### 6.2.4. TYPE_REFERENCE 类别 ImplementationDataType 的编组

**TYPE_REFERENCE 类别 ImplementationDataType 的编组**：DdsXf 应将类别为 `TYPE_REFERENCE` 的源 `ImplementationDataType` 的原始副本写入所提供的内存缓冲区。

注意：按该需求项定义的数据类型也称为「重定义实现数据类型」（**Redefinition Implementation Data Type**），如 [\[3\]](#ref-3) 第 5.3.4.2 节所述。

#### 6.2.5. UNION 数据类型的编组

**UNION 数据类型的编组**：类别为 `UNION` 的 `ImplementationDataType` 不由 **DDS** 转换器管理。如果某个数据类型以包含联合体（**union**）的 `ImplementationDataType` 作为类型，**DDS** 转换器 **BSW** 配置验证应失败。

#### 6.2.6. POINTER 数据类型的编组

**POINTER 数据类型的编组**：类别为 `POINTER` 的 `ImplementationDataType` 不由 Dds 管理。如果某个数据类型以包含指针（**pointer**）的 `ImplementationDataType` 作为类型，**DDS** 转换器 **BSW** 配置验证应失败。

注意：各类字符串类型（如定长、变长、不同编码）的处理由 ARRAY 与 STRUCTURE 的编组需求项覆盖。**DDS** 转换器对参数执行原始复制，不执行任何数据结构一致性检查。这类检查属于 Dds 中实现的 **DDS** 中间件逻辑。

有关 **AUTOSAR CP** 平台基本数据类型、枚举和 `ImplementationDataType` 的详细信息，请参见 [\[9\]](#ref-9) 第 8.2 节，以及 [\[3\]](#ref-3) 第 5.5.4、5.3.4.2 节。

### 6.3. 参数和数据结构的解编组

#### 6.3.1. 基本数据类型的解编组

**基本数据类型的解编组**：DdsXf 应从按 6.2.1 创建的、表示相同 **AUTOSAR** 基本数据类型的源内存缓冲区中检索一个 **AUTOSAR** 基本数据类型。

#### 6.3.2. ARRAY 类别 ImplementationDataType 的解编组

**ARRAY 类别 ImplementationDataType 的解编组**：DdsXf 应从按 6.2.2 创建的源内存缓冲区中检索类别为 `ARRAY` 的 `ImplementationDataType`。

#### 6.3.3. STRUCTURE 类别 ImplementationDataType 的解编组

**STRUCTURE 类别 ImplementationDataType 的解编组**：DdsXf 应从按 6.2.3 创建的源内存缓冲区中检索类别为 `STRUCTURE` 的 `ImplementationDataType`。

#### 6.3.4. TYPE_REFERENCE 类别 ImplementationDataType 的解编组

**TYPE_REFERENCE 类别 ImplementationDataType 的解编组**：DdsXf 应从按 6.2.4 创建的源内存缓冲区中检索类别为 `TYPE_REFERENCE` 的 `ImplementationDataType`。

### 6.4. 错误分类

文档「基础软件模块通用规范」[\[10\]](#ref-10) 的「错误处理」一节详细描述了基础软件的错误处理。首先，它构成了一个分类方案，包含 **BSW** 模块中可能出现的五种错误类型。

在此基础上，以下各小节规定了按相应小节排列的特定错误。

#### 6.4.1. 开发错误

##### 6.4.1.1. DdsXf 模块中开发错误的定义

| 错误类型 | 相关错误码 | 错误值 |
| --- | --- | --- |
| 在转换器模块以 `Init` 初始化之前、或在调用 `DeInit` 之后调用除 `GetVersionInfo` 之外的任何其他 API 服务时的错误码 | `DDSXF_E_UNINIT` | 0x01 |
| 选择了无效配置集时的错误码 | `DDSXF_E_INIT_FAILED` | 0x02 |
| 以错误的参数调用 API 服务 | `DDSXF_E_PARAM` | 0x03 |
| 以无效指针调用 API 服务 | `DDSXF_E_PARAM_POINTER` | 0x04 |

#### 6.4.2. 运行时错误

没有运行时错误。

#### 6.4.3. 生产错误

没有生产错误。

#### 6.4.4. 扩展生产错误

适用于 **DDS** 转换器的所有扩展生产错误在 [\[4\]](#ref-4) 中规定。

## 7. API规范

### 7.1. 导入的类型

除 [\[4\]](#ref-4) 中规定的类型外，没有从其他模块导入的类型。

在 **DDS** 转换器导入的模块互链接头（**Module Interlink Headers**）文件中，包含 **RTE** 已知的所有 `ImplementationDataType`。借助该机制，**DDS** 转换器知道所有需要转换的数据的数据类型。

#### 7.1.1. DdsXf 模块导入数据类型的定义

| 模块 | 头文件 | 导入类型 |
| --- | --- | --- |
| Rte | Rte.h | Rte_Cs_TransactionHandleType |
| Std | Std_Types.h | Std_ReturnType |
|  | Std_Types.h | Std_VersionInfoType |

### 7.2. 类型定义

#### 7.2.1. 数据类型 DdsXf_ConfigType 的定义

| 项目 | 内容 |
| --- | --- |
| 名称 | `DdsXf_ConfigType` |
| 类别 | Structure |
| 元素 | implementation specific |
| 元素类型 | - |
| 元素注释 | - |
| 说明 | 这是包含转换器初始化数据的数据结构的类型。 |
| 可通过 | DdsXf.h |

### 7.3. 函数定义

**DDS** 转换器提供 [\[4\]](#ref-4) 所一般要求的一组特定接口的子集。

**DdsTransformationDescription 的定义要求**：**DDS** 转换器应仅为满足以下条件的转换器提供函数：`TransformationTechnology` 在 `transformationDescription` 角色中聚合了 `DdsTransformationDescription`。

#### 7.3.1. 通用

##### 7.3.1.1. DdsXf_GetVersionInfo

**说明**：该服务返回被调用的转换器模块的版本信息。服务 ID 0x00；同步；可重入；无输入参数；无输入输出参数；输出参数 `VersionInfo` 为存储本模块版本信息的位置的指针；无返回值；可通过 `DdsXf.h` 使用。

```C
void DdsXf_GetVersionInfo ( Std_VersionInfoType* VersionInfo )
```

#### 7.3.2. SenderReceiverInterface API

##### 7.3.2.1. DdsXf_&lt;transformerId&gt;

**说明**：该函数使用 Dds 的编组过程转换一次发送方/接收方通信。它以数据元素为输入，输出一个包含已编组数据的 `uint8` 数组。已编组数据的长度应由转换器在运行时计算，并在输出参数 `bufferLength` 中返回。它可能小于 **RTE** 用于缓冲区分配的最大缓冲区尺寸。服务 ID 0x03；同步；不可重入；输入参数 `dataElement` 为应被转换的数据元素；无输入输出参数；输出参数 `buffer` 为 **RTE** 分配的缓冲区，转换器必须将转换后的数据存储在其中；输出参数 `bufferLength` 为缓冲区的已用长度；返回值 `uint8`（0x00（`E_OK`）：编组成功）；可通过 `DdsXf.h` 使用。

```C
uint8 DdsXf_<transformerId> (
  uint8* buffer,
  uint32* bufferLength,
  <paramtype> dataElement
)
```

**DdsXf_&lt;transformerId&gt; 的参数定义**：在 7.3.2.1 中定义的函数 `DdsXf_<transformerId>` 中，参数 `paramtype`、`type`、`transformerId` 应按 [\[4\]](#ref-4) 中的 `[SWS_Xfrm_00036]` 定义。

7.3.2.1 中规定的函数适用于每个使用 Dds 的 `VariableDataPrototype` 编组过程的已转换 `SenderReceiverInterface` 通信（见 7.3.2.4）。

##### 7.3.2.2. 转换器链中的 DDS 转换器

**转换器链中的 DDS 转换器**：如果 `DataTransformation` 被某个 **ISignal** 以 `dataTransformation` 角色引用，且该 **ISignal** 引用的 `SystemSignal` 被 `SenderReceiverToSignalMapping` 引用，则对于从该 `DataTransformation` 到某个 `TransformationTechnology` 的有序引用列表 `transformerChain` 中的第一个引用，应存在 7.3.2.1 中规定的函数 `DdsXf_<transformerId>`。

注意：该需求项是对 [\[4\]](#ref-4) 中更通用的 `[SWS_Xfrm_00037]` 的限制。

##### 7.3.2.3. DataPrototypeMapping 中的 DDS 转换器

**DataPrototypeMapping 中的 DDS 转换器**：7.3.2.1 中规定的函数 `DdsXf_<transformerId>` 应按 [\[4\]](#ref-4) 中的 `[SWS_Xfrm_00106]` 存在。

##### 7.3.2.4. DDS 转换器数据编组过程

**DDS 转换器数据编组过程**：7.3.2.1 中规定的函数 `DdsXf_<transformerId>` 应按 6.2.1、6.2.2、6.2.3、6.2.4、6.2.5、6.2.6，将 `SenderReceiverInterface` 通信的基本或复杂数据元素原始复制到所提供缓冲区中。

##### 7.3.2.5. DdsXf_Inv_&lt;transformerId&gt;

**说明**：该函数使用 Dds 的解编组过程解编组一次发送方/接收方通信。它以包含已编组数据的 `uint8` 数组为输入，输出将传递给 **RTE** 的原始数据元素。服务 ID 0x04；同步；可重入；输入参数 `buffer` 为 **RTE** 分配的缓冲区，其中 **Rte** 存储着仍处于编组状态的数据；输入参数 `bufferLength` 为缓冲区的已用长度；无输入输出参数；输出参数 `dataElement` 为转换的结果、包含已解编组数据元素的数据元素；返回值 `uint8`（0x00（`E_OK`）：解编组成功；0x01（`E_NO_DATA`）：没有可解编组的数据；0x89（`E_SER_MALFORMED_MESSAGE`）：接收到的消息是畸形的，转换器无法产生输出）；可通过 `DdsXf.h` 使用。

```C
uint8 DdsXf_Inv_<transformerId> (
  const uint8* buffer,
  uint32 bufferLength,
  <type>* dataElement
)
```

##### 7.3.2.6. DdsXf_Inv_&lt;transformerId&gt; 的参数定义

**DdsXf_Inv_&lt;transformerId&gt; 的参数定义**：在 7.3.2.5 中定义的函数 `DdsXf_Inv_<transformerId>` 中，参数 `type`、`transformerId` 应按 [\[4\]](#ref-4) 中的 `[SWS_Xfrm_00042]` 定义。

7.3.2.5 中规定的函数适用于每个使用 Dds 的 `VariableDataPrototype` 解编组过程的已转换 `SenderReceiverInterface` 通信（见 7.3.2.9）。

##### 7.3.2.7. 转换器链中的 DDS 反向转换器

**转换器链中的 DDS 反向转换器**：如果 `DataTransformation` 被某个 **ISignal** 以 `dataTransformation` 角色引用，且该 **ISignal** 引用的 `SystemSignal` 被 `SenderReceiverToSignalMapping` 引用，则对于从该 `DataTransformation` 到某个 `TransformationTechnology` 的有序引用列表 `transformerChain` 中的第一个引用，应存在 7.3.2.5 中规定的函数 `DdsXf_Inv_<transformerId>`。

注意：该需求项是对 [\[4\]](#ref-4) 中更通用的 `[SWS_Xfrm_00043]` 的限制。

##### 7.3.2.8. DataPrototypeMapping 中的 DDS 反向转换器

**DataPrototypeMapping 中的 DDS 反向转换器**：7.3.2.1 中规定的函数 `DdsXf_<transformerId>` 应按 [\[4\]](#ref-4) 中的 `[SWS_Xfrm_00107]` 存在。

##### 7.3.2.9. DDS 转换器数据解编组过程

**DDS 转换器数据解编组过程**：7.3.2.5 中规定的函数 `DdsXf_Inv_<transformerId>` 应从按 7.3.2.4 创建的所提供缓冲区中检索 `SenderReceiverInterface` 的基本或复杂数据元素集合。

##### 7.3.2.10. 空缓冲区的 DDS 转换器数据解编组

**空缓冲区的 DDS 转换器数据解编组**：如果以 `buffer` 等于 `NULL_PTR`、`bufferLength` 等于 0 调用 7.3.2.5 中规定的 `DdsXf_Inv_<transformerId>`，则不得修改输出缓冲区，且 `DdsXf_Inv_<transformerId>` 应返回 `E_NO_DATA`。

#### 7.3.3. ClientServerInterface API

##### 7.3.3.1. DdsXf_&lt;transformerId&gt;

**说明**：该函数使用 Dds 的编组过程转换一次客户端/服务器通信。它以操作参数和可选的返回值为输入，输出一个包含已编组数据的 `uint8` 数组。已编组数据的长度应由转换器在运行时计算，并在输出参数 `bufferLength` 中返回。它可能小于 **RTE** 用于缓冲区分配的最大缓冲区尺寸。服务 ID 0x08；同步；不可重入；输入参数 `TransactionHandle` 为按照 `SWS_Rte_08732` 的事务句柄（`clientId` 和 `sequenceCounter`），用于区分多个请求；输入参数 `returnValue` 为从服务器侧发往调用客户端的返回值，该参数仅对客户端/服务器通信响应的编组器可用，条件是 `ClientServerOperation` 定义了至少一个 `PossibleError`，或激活了自主错误反应；输入参数 `data_1` 和 `data_n` 为应被转换的客户端/服务器操作参数（与相应接口中的顺序相同）；无输入输出参数；输出参数 `buffer` 为 **RTE** 分配的缓冲区，转换器必须将转换后的数据存储在其中；输出参数 `bufferLength` 为缓冲区的已用长度；返回值 `uint8`（0x00（`E_OK`）：编组成功）；可通过 `DdsXf.h` 使用。

```C
uint8 DdsXf_<transformerId> (
  const Rte_Cs_TransactionHandleType* TransactionHandle,
  uint8* buffer,
  uint32* bufferLength,
  Std_ReturnType returnValue,
  <paramtype> data_1,
  ...
  <paramtype> data_n
)
```

##### 7.3.3.2. DdsXf_&lt;transformerId&gt; 的参数定义

**DdsXf_&lt;transformerId&gt; 的参数定义**：在 7.3.3.1 中定义的函数 `DdsXf_<transformerId>` 中，参数 `paramtype`、`type`、`transformerId` 应按 [\[4\]](#ref-4) 中的 `[SWS_Xfrm_00038]` 定义。

请注意，被转换的 `ClientServerOperation` 的 IN 参数和 IN-OUT 参数从转换器的角度看都是 IN 参数，因为转换器只读取它们而不写入。

7.3.3.1 中规定的函数适用于使用 Dds 的 `VariableDataPrototype`、`ClientServerOperation` 编组过程的每个已转换 `ClientServerInterface` 通信的服务器和每个客户端（见 7.3.3.4）。

该函数同时存在于客户端和服务器上，但参数不同。

在客户端上，它对客户端/服务器调用的请求进行编组。此时 API 的 `data_1`、…、`data_n` 参数对应 `ClientServerOperation` 的 IN 和 INOUT 参数。参数 `returnValue` 不存在。

在服务器上，它对客户端/服务器调用的响应进行编组。此时 API 的 `data_1`、…、`data_n` 参数对应 `ClientServerOperation` 的 INOUT 和 OUT 参数。如果为 `ClientServerOperation` 定义了至少一个 `possibleError`，则此处存在参数 `returnValue`，因为必须传输该操作的返回码。

##### 7.3.3.3. 转换器链中的 DDS 转换器

**转换器链中的 DDS 转换器**：7.3.3.1 中规定的函数 `DdsXf_<transformerId>` 应按 [\[4\]](#ref-4) 中的 `[SWS_Xfrm_00039]` 定义。

由于该需求项，7.3.3.1 的 API 同时存在于客户端和服务器上。

##### 7.3.3.4. DDS 转换器操作参数编组过程

**DDS 转换器操作参数编组过程**：7.3.3.1 中规定的函数 `DdsXf_<transformerId>` 应按 6.2.1、6.2.2、6.2.3、6.2.4、6.2.5、6.2.6，将 `ClientServerInterface` 通信的基本或复杂操作参数原始复制到所提供缓冲区中。

##### 7.3.3.5. DDS 转换器基础设施报头设置

**DDS 转换器基础设施报头设置**：7.3.3.1 中规定的函数 `DdsXf_<transformerId>` 应按 6.1.1 定义的格式设置基础设施报头。

##### 7.3.3.6. 基础设施报头 returnValue 设置

**基础设施报头 returnValue 设置**：如果在服务器侧执行，7.3.3.1 中规定的函数 `DdsXf_<transformerId>` 应按 6.1.1 定义的格式，将输入参数 `returnValue` 复制到所提供缓冲区的 `returnValue` 字段中。

##### 7.3.3.7. 基础设施报头 clientId 设置

**基础设施报头 clientId 设置**：7.3.3.1 中规定的函数 `DdsXf_<transformerId>` 应按 6.1.1 定义的格式，将输入参数 `TransactionHandle` 数据结构的 `clientId` 字段复制到所提供缓冲区的 `requestId.clientId` 字段中。

##### 7.3.3.8. 基础设施报头 sequenceCounter 设置

**基础设施报头 sequenceCounter 设置**：7.3.3.1 中规定的函数 `DdsXf_<transformerId>` 应按 6.1.1 定义的格式，将输入参数 `TransactionHandle` 数据结构的 `sequenceCounter` 字段复制到所提供缓冲区的 `requestId.sequenceCounter` 字段中。

##### 7.3.3.9. 基础设施报头 reserved 设置

**基础设施报头 reserved 设置**：7.3.3.1 中规定的函数 `DdsXf_<transformerId>` 应按 6.1.1 定义的格式，将所提供缓冲区的 `reserved` 字段设置为 `0`。

##### 7.3.3.10. DdsXf_Inv_&lt;transformerId&gt;

**说明**：该函数使用 Dds 的解编组过程解编组一次客户端/服务器通信。它以包含已编组数据的 `uint8` 数组为输入，输出服务器可运行实体的返回值以及必须从服务器传递到客户端的操作参数。服务 ID 0x07；同步；不可重入；输入参数 `buffer` 为 **RTE** 分配的缓冲区，其中 **Rte** 存储着仍处于编组状态的数据；输入参数 `bufferLength` 为缓冲区的已用长度；无输入输出参数；输出参数 `TransactionHandle` 为按照 `SWS_Rte_08732` 的事务句柄（`clientId` 和 `sequenceCounter`），用于区分多个请求；输出参数 `returnValue` 为从服务器侧发往调用客户端的返回值，该参数仅对客户端/服务器通信响应的编组器可用，条件是 `ClientServerOperation` 定义了至少一个 `PossibleError`，或激活了自主错误反应；输出参数 `data_1` 和 `data_n` 为应被转换的客户端/服务器操作参数（与相应接口中的顺序相同）；返回值 `uint8`（0x00（`E_OK`）：解编组成功；0x01（`E_NO_DATA`）：没有可编组的数据；0x89（`E_SER_MALFORMED_MESSAGE`）：接收到的消息是畸形的，转换器无法产生输出）；可通过 `DdsXf.h` 使用。

```C
uint8 DdsXf_Inv_<transformerId> (
  Rte_Cs_TransactionHandleType* TransactionHandle,
  const uint8* buffer,
  uint32* bufferLength,
  Std_ReturnType returnValue,
  <type>* data_1,
  ...
  <type>* data_n
)
```

##### 7.3.3.11. DdsXf_Inv_&lt;transformerId&gt; 的参数定义

**DdsXf_Inv_&lt;transformerId&gt; 的参数定义**：在 7.3.3.10 中定义的函数 `DdsXf_Inv_<transformerId>` 中，参数 `paramtype`、`type`、`transformerId` 应按 [\[4\]](#ref-4) 中的 `[SWS_Xfrm_00044]` 定义。

请注意，被转换的 `ClientServerOperation` 的 IN 参数和 IN-OUT 参数从转换器的角度看都是 OUT 参数，因为转换器只读取它们而不写入。

7.3.3.1 中规定的函数适用于使用 Dds 的 `VariableDataPrototype`、`ClientServerOperation` 解编组过程的每个已转换 `ClientServerInterface` 通信的服务器和每个客户端（见 7.3.3.13）。

该函数同时存在于客户端和服务器上，但参数不同。

在服务器上，它对客户端/服务器调用的请求进行解编组。此时 API 的 `data_1`、…、`data_n` 参数对应 `ClientServerOperation` 的 IN 和 INOUT 参数。参数 `returnValue` 不存在。

在客户端上，它对客户端/服务器调用的响应进行解编组。此时 API 的 `data_1`、…、`data_n` 参数对应 `ClientServerOperation` 的 INOUT 和 OUT 参数。如果 `ClientServerOperation` 定义了至少一个 `possibleError`，则 `returnValue` 应通过从返回码值中减去 0x1F 确定。否则，返回值应设置为返回码的实际值。

##### 7.3.3.12. 转换器链中的 DDS 反向转换器

**转换器链中的 DDS 反向转换器**：7.3.3.10 中规定的函数 `DdsXf_Inv_<transformerId>` 应按 [\[4\]](#ref-4) 中的 `[SWS_Xfrm_00045]` 定义。

由于该需求项，7.3.3.10 的 API 同时存在于客户端和服务器上。

##### 7.3.3.13. DDS 转换器操作参数解编组过程

**DDS 转换器操作参数解编组过程**：7.3.3.10 中规定的函数 `DdsXf_Inv_<transformerId>` 应从按 7.3.3.4 和 7.3.3.5 创建的所提供缓冲区中检索 `ClientServerInterface` 中的基本或复杂操作参数集合。

##### 7.3.3.14. DDS 转换器基础设施报头获取

**DDS 转换器基础设施报头获取**：7.3.3.1 中规定的函数 `DdsXf_Inv_<transformerId>` 应从按 7.3.3.4 和 7.3.3.6 创建的所提供缓冲区中获取基础设施报头。

##### 7.3.3.15. DDS 转换器 returnValue 获取

**DDS 转换器 returnValue 获取**：如果在客户端侧执行，7.3.3.10 中规定的函数 `DdsXf_Inv_<transformerId>` 应从按 7.3.3.4 和 7.3.3.5 创建的所提供缓冲区中，将 `returnValue` 复制到输出参数 `*returnValue` 中。

##### 7.3.3.16. DDS 转换器 clientId 获取

**DDS 转换器 clientId 获取**：7.3.3.10 中规定的函数 `DdsXf_Inv_<transformerId>` 应从按 7.3.3.4 和 7.3.3.5 创建的所提供缓冲区中，将 `requestId.clientId` 复制到输出参数 `TransactionHandle->clientId` 中。

##### 7.3.3.17. DDS 转换器 sequenceCounter 获取

**DDS 转换器 sequenceCounter 获取**：7.3.3.10 中规定的函数 `DdsXf_Inv_<transformerId>` 应从按 7.3.3.4 和 7.3.3.5 创建的所提供缓冲区中，将 `requestId.sequenceCounter` 复制到输出参数 `TransactionHandle->sequenceCounter` 中。

##### 7.3.3.18. 基础设施报头 reserved 字段检查

**基础设施报头 reserved 字段检查**：如果按 7.3.3.4 和 7.3.3.5 创建的所提供缓冲区包含未设置为 `0` 的 `reserved` 字段，则 7.3.3.10 中规定的函数 `DdsXf_Inv_<transformerId>` 应返回 `E_SER_MALFORMED_MESSAGE`，且不得修改输出缓冲区。

##### 7.3.3.19. 空缓冲区的 DDS 转换器操作参数解编组过程

**空缓冲区的 DDS 转换器操作参数解编组过程**：如果以 `buffer` 等于 `NULL_PTR`、`bufferLength` 等于 0 调用 7.3.3.10 中规定的 `DdsXf_Inv_<transformerId>`，则不得修改输出缓冲区，且 `DdsXf_Inv_<transformerId>` 应返回 `E_NO_DATA`。

### 7.4. 回调通知

**DDS** 转换器没有回调函数。

### 7.5. 调度函数

**DDS** 转换器没有调度函数。

### 7.6. 期望接口

没有期望接口。

## 8. 时序图

无时序图。

## 9. 配置规范

Dds 没有模块特定的配置可用。应使用 [\[4\]](#ref-4) 中定义的 **EcuC**。

### 9.1. 如何阅读本章

详情请参见 [\[10\]](#ref-10) 第 10.1 章「配置规范简介」。

### 9.2. 容器和配置参数

本规范没有任何配置参数。

### 9.3. 发布信息

详情请参见 [\[10\]](#ref-10) 第 10.3 章「发布信息」。

## 10. 引用的元类

为完整起见，本章包含一组类表，表示在本文档上下文中提及、但未直接包含在具体元模型语义描述范围内的元类（**meta-class**）。

### 10.1. ClientServerInterface

| 类 | `ClientServerInterface` |
| --- | --- |
| 说明 | 客户端/服务器接口声明可由客户端在服务器上调用的若干操作。标签：`atp.recommendedPackage=PortInterfaces` |
| 基类 | `ARElement`、`ARObject`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`PortInterface`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `operation` | `ClientServerOperation` | * | aggr | 此 `ClientServerInterface` 的 `ClientServerOperation`。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=operation.shortName, operation.variationPoint.shortLabel`，`vh.latestBindingTime=blueprintDerivationTime`。此属性仅由 **AUTOSAR Classic Platform** 使用。 |
| `possibleError` | `ApplicationError` | * | aggr | 作为此接口一部分定义的应用错误。 |

### 10.2. ClientServerOperation

| 类 | `ClientServerOperation` |
| --- | --- |
| 说明 | 在客户端/服务器接口范围内声明的操作。 |
| 基类 | `ARObject`、`AtpClassifier`、`AtpFeature`、`AtpStructureElement`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `ApplicationInterface.command`、`AtpClassifier.atpFeature`、`ClientServerInterface.operation`、`DiagnosticDataElementInterface.read`、`DiagnosticDataIdentifierInterface.read`、`DiagnosticDataIdentifierInterface.write`、`DiagnosticExtendedDataRecordInterface.provide`、`DiagnosticRoutineInterface.requestResult`、`DiagnosticRoutineInterface.start`、`DiagnosticRoutineInterface.stop`、`PhmRecoveryActionInterface.recovery`、`ServiceInterface.method` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `argument`（有序） | `ArgumentDataPrototype` | * | aggr | 此 `ClientServerOperation` 的参数。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=argument.shortName, argument.variationPoint.shortLabel`，`vh.latestBindingTime=blueprintDerivationTime` |
| `diagArgIntegrity` | `Boolean` | 0..1 | attr | 此属性仅应在诊断例程的实现中使用，用于支持以下情形：输入参数和输出参数分配在共享缓冲区中，对输出参数的试探性写操作可能意外覆盖输入参数。该情形可能出现在分片执行期间，或输出参数为数组（按引用调用）时。值为 `true` 表示该 `ClientServerOperation` 知晓共享缓冲区的使用并采取预防措施避免意外覆盖输入参数。如果该属性不存在或设置为 `false`，则 `ClientServerOperation` 无需考虑共享缓冲区的使用。此属性仅由 **AUTOSAR Classic Platform** 使用。 |
| `possibleError` | `ApplicationError` | * | ref | 所引用操作可能引发的错误。此属性仅由 **AUTOSAR Classic Platform** 使用。 |

### 10.3. DataPrototypeMapping

| 类 | `DataPrototypeMapping` |
| --- | --- |
| 说明 | 定义两个特定 `VariableDataPrototype`、`ParameterDataPrototype` 或 `ArgumentDataPrototype` 的映射，二者的 `shortName` 不同、结构不同（特定条件由 `[constr_1187]` 描述）和/或语义（分辨率或范围）不同，且处于两个不同的 `SenderReceiverInterface`、`NvDataInterface` 或 `ParameterInterface` 或 `Operation` 上下文中。如果语义不同，则适用以下规则：仅当被引用的 `DataPrototype` 由引用类别为 `TEXTTABLE`、`SCALE_LINEAR_AND_TEXTTABLE` 或 `BITFIELD_TEXTTABLE` 的 `CompuMethod` 的 `AutosarDataType` 作为类型时，`textTableMapping` 才适用。若 `DataPrototype` 由引用类别为 `LINEAR`、`IDENTICAL` 的 `CompuMethod` 或未引用 `CompuMethod`（类似于 `IDENTICAL`）的 `AutosarDataType` 作为类型，则线性换算因子根据被引用 `Unit` 的 `factorSiToUnit`、`offsetSiToUnit` 属性以及 `CompuRationalCoeffs` 计算（源文档此处截断）。 |
| 基类 | `ARObject` |
| 聚合自 | `ClientServerOperationMapping.argumentMapping`、`VariableAndParameterInterfaceMapping.dataMapping` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `firstDataPrototype` | `AutosarDataPrototype` | 0..1 | ref | 在 `SenderReceiverInterface`、`NvDataInterface`、`ParameterInterface` 或 `Operation` 上下文中要映射的第一个 `DataPrototype`。 |
| `firstToSecondDataTransformation` | `DataTransformation` | 0..1 | ref | 此引用定义从 `DataPrototypeMapping.firstDataPrototype` 通信到 `DataPrototypeMapping.secondDataPrototype` 时，是否需要执行转换器链的 `DataTransformation <Mip>_<transformerId>` 函数。如果被引用的 `DataTransformation` 是对称的（即属性 `DataTransformation.dataTransformationKind` 设置为 `symmetric`），则此引用还规定转换器链的反向 `DataTransformation <Mip>_Inv_<transformerId>` 函数（即从 `DataPrototypeMapping.secondDataPrototype` 到 `DataPrototypeMapping.firstDataPrototype`）。 |
| `secondDataPrototype` | `AutosarDataPrototype` | 0..1 | ref | 在 `SenderReceiverInterface`、`NvDataInterface`、`ParameterInterface` 或 `Operation` 上下文中要映射的第二个 `DataPrototype`。 |
| `secondToFirstDataTransformation` | `DataTransformation` | 0..1 | ref | 此引用定义从 `DataPrototypeMapping.secondDataPrototype` 通信到 `DataPrototypeMapping.firstDataPrototype` 时，是否需要执行转换器链的反向 `DataTransformation <Mip>_Inv_<transformerId>` 函数。 |
| `subElementMapping` | `SubElementMapping` | * | aggr | 表示所拥有的 `SubElementMapping`。构造型：`atpSplitable`。标签：`atp.Splitkey=subElementMapping` |
| `textTableMapping` | `TextTableMapping` | 0..2 | aggr | 应用的 `TextTableMapping`。 |

### 10.4. DataTransformation

| 类 | `DataTransformation` |
| --- | --- |
| 说明 | `DataTransformation` 表示一个转换器链，是一个有序的转换器列表。 |
| 基类 | `ARObject`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `DataTransformationSet.dataTransformation` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dataTransformationKind` | `DataTransformationKindEnum` | 0..1 | attr | 此属性控制要应用的 `DataTransformation` 类型。 |
| `executeDespiteDataUnavailability` | `Boolean` | 0..1 | attr | 规定即使没有可用的输入数据，是否仍执行转换器链。 |
| `transformerChain`（有序） | `TransformationTechnology` | * | ref | 此属性表示转换器链的定义，这些转换器应按从 `DataTransformation` 引用的顺序执行。 |

### 10.5. ISignal

| 类 | `ISignal` |
| --- | --- |
| 说明 | 交互层（**Interaction Layer**）的信号。**RTE** 支持「信号扇出」（**signal fan-out**），即同一 `SystemSignal` 在不同 `SignalIPdu` 中发送给多个接收方。为支持 **RTE** 的「信号扇出」，每个 `SignalIPdu` 包含若干 `ISignal`。如果同一 `SystemSignal` 要映射到多个 `SignalIPdu`，则每个 `ISignalToIPduMapping` 需要一个 `ISignal`。`ISignal` 描述预编译配置的 **RTE** 与可能后构建配置的 **Com** 栈之间的接口（见 **ECUC** 参数映射）。对于 `SystemSignalGroup`，应为 `SystemSignalGroup` 中包含的每个 `SystemSignal` 创建一个 `ISignal`。标签：`atp.recommendedPackage=ISignals` |
| 基类 | `ARElement`、`ARObject`、`CollectableElement`、`FibexElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Referrable`、`UploadableDesignElement`、`UploadablePackageElement` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dataTransformation` | `DataTransformation` | 0..1 | ref | 对 `DataTransformation` 的可选引用，表示用于转换要放入此 `ISignal` 的数据的转换器链。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=dataTransformation.dataTransformation, dataTransformation.variationPoint.shortLabel`，`vh.latestBindingTime=codeGenerationTime` |
| `dataTypePolicy` | `DataTypePolicyEnum` | 0..1 | attr | 通过聚合 `SwDataDefProps`，`ISignal` 规定其在网络上的表示方式。该表示遵循特定策略。注意这会造成一定冗余，此冗余是有意为之，可用于支持灵活的开发方法以及后续的一致性检查。如果选择 `networkRepresentationFromComSpec` 策略，则应使用由 `PortPrototype` 聚合的 `ComSpec` 中的网络表示。如果选择 `override` 策略，则 `networkRepresentationProps` 不满足 `PortInterface` 和 `ComSpec` 中规定的要求。如果系统描述不使用完整的软件组件描述（**VFB** 视图），则可选择 `legacy` 策略。 |
| `initValue` | `ValueSpecification` | 0..1 | aggr | 在系统描述不使用完整软件组件描述（**VFB** 视图）时，可选定义 `ISignal` 的 `initValue`。这支持包含遗留系统信号。该值可用于配置信号的「初始值」。如果 `SystemSignal` 存在完整的数据映射，则该信息可能来自已配置的 `SenderComSpec` 和 `ReceiverComSpec`。此时，`SenderComSpec` 和/或 `ReceiverComSpec` 中的初始值覆盖此可选值规范。**RTE** 规范还适用进一步的限制。 |
| `iSignalProps` | `ISignalProps` | 0..1 | aggr | 可存储在不同文件中的附加可选 `ISignal` 属性。构造型：`atpSplitable`。标签：`atp.Splitkey=iSignalProps` |
| `iSignalType` | `ISignalTypeEnum` | 0..1 | attr | 此属性定义该 `ISignal` 是数组（在 **COM** 配置中产生 `UINT8_N` / `UINT8_DYN` `ComSignalType`）还是基本类型。 |
| `length` | `UnlimitedInteger` | 0..1 | attr | 信号大小，以位为单位。该大小需根据 **RTE** 中使用的从基本数据类型到 `BaseType` 的映射，从被映射的 `VariableDataPrototype` 推导。对于动态长度信号，表示最大大小。允许 `ISignal` 长度为 0 位。 |
| `networkRepresentationProps` | `SwDataDefProps` | 0..1 | aggr | 实际网络表示的规范。为此目的使用 `SwDataDefProps` 仅限于 `compuMethod` 和 `baseType` 属性。可选的 `baseType` 属性 `memAllignment` 和 `byteOrder` 不得使用。`SystemTemplate` 元素中的 `dataTypePolicy` 属性定义是否忽略此网络表示并从 `ComSpec` 的网络表示中获取信息。如果系统集成方选择 `override`，则网络表示可能违反 `PortInterface` 和 `ComSpec` 网络表示中定义的要求。如果系统描述不使用完整软件组件描述（**VFB** 视图），则此元素用于配置 `ComSignalDataInvalidValue` 和数据语义。构造型：`atpSplitable`。标签：`atp.Splitkey=networkRepresentationProps` |
| `receptionDefaultValue`（有序） | `ValueSpecification` | * | aggr | 当接收到的数据少于预期时，用于在接收侧填充数据的值。该值应覆盖整个预期的 `ISignal` 网络载荷。标签：`atp.Status=obsolete` |
| `systemSignal` | `SystemSignal` | 0..1 | ref | 对要在 `ISignal` 中传输的 `SystemSignal` 的引用。 |
| `timeoutSubstitutionValue` | `ValueSpecification` | 0..1 | aggr | 为 `ISignal` 定义并启用 `ComTimeoutSubstitution`。 |
| `transformationISignalProps` | `TransformationISignalProps` | * | aggr | 转换器链由有序的转换器列表组成。每个转换器的 `ISignal` 特定配置属性在 `TransformationISignalProps` 类中定义。所有 `ISignal` 共有的转换器配置属性在 `TransformationTechnology` 类中描述。构造型：`atpSplitable`。标签：`atp.Splitkey=transformationISignalProps` |

### 10.6. ImplementationDataType

| 类 | `ImplementationDataType` |
| --- | --- |
| 说明 | 描述实现层面可复用的数据类型。通常对应 C 代码中的 `typedef`。标签：`atp.recommendedPackage=ImplementationDataTypes` |
| 基类 | `ARElement`、`ARObject`、`AbstractImplementationDataType`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`AutosarDataType`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dynamicArraySizeProfile` | `String` | 0..1 | attr | 规定当此数据类型为可变大小数组时数组将遵循的配置档。 |
| `isStructWithOptionalElement` | `Boolean` | 0..1 | attr | 仅当属性 `category` 设置为 `STRUCTURE` 时此属性有效。如果设置为 `true`，表示创建该 `ImplementationDataType` 时有意将结构中至少一个元素定义为可选。 |
| `subElement`（有序） | `ImplementationDataTypeElement` | * | aggr | 规定数组、结构体或联合体数据类型的一个元素。`ImplementationDataTypeElement` 的聚合受可变性约束，以支持表示结构的 `ImplementationDataType` 内部元素的条件存在。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=subElement.shortName, subElement.variationPoint.shortLabel`，`vh.latestBindingTime=preCompileTime` |
| `symbolProps` | `SymbolProps` | 0..1 | aggr | 表示 `ImplementationDataType` 的 `SymbolProps`。构造型：`atpSplitable`。标签：`atp.Splitkey=symbolProps.shortName` |
| `typeEmitter` | `NameToken` | 0..1 | attr | 此属性用于控制 **AUTOSAR** 工具链的哪一部分应触发数据类型定义。 |

### 10.7. SenderReceiverInterface

| 类 | `SenderReceiverInterface` |
| --- | --- |
| 说明 | 发送方/接收方接口声明要发送和接收的若干数据元素。标签：`atp.recommendedPackage=PortInterfaces` |
| 基类 | `ARElement`、`ARObject`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`CollectableElement`、`DataInterface`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`PortInterface`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dataElement` | `VariableDataPrototype` | * | aggr | 此 `SenderReceiverInterface` 的数据元素。 |
| `invalidationPolicy` | `InvalidationPolicy` | * | aggr | 特定 `dataElement` 的 `InvalidationPolicy`。 |
| `metaDataItemSet` | `MetaDataItemSet` | * | aggr | 此聚合定义与所包含 `SenderReceiverInterface` 的 `dataElement` 关联的固定元数据项集合。 |

### 10.8. SenderReceiverToSignalMapping

| 类 | `SenderReceiverToSignalMapping` |
| --- | --- |
| 说明 | 发送方/接收方通信数据元素到信号的映射。 |
| 基类 | `ARObject`、`DataMapping` |
| 聚合自 | `SystemMapping.dataMapping` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dataElement` | `VariableDataPrototype` | 0..1 | iref | 对数据元素的引用。实例引用由 `VariableDataPrototypeInSystemInstanceRef` 实现。 |
| `senderToSignalTextTableMapping` | `TextTableMapping` | 0..1 | aggr | 此映射允许在 `PortPrototype` 中定义的发送 `DataPrototype` 与为 `SystemSignal` 定义的 `physicalProps` 之间进行文本表转换。 |
| `signalToReceiverTextTableMapping` | `TextTableMapping` | 0..1 | aggr | 此映射允许在为 `SystemSignal` 定义的 `physicalProps` 与 `PortPrototype` 中定义的接收 `DataPrototype` 之间进行文本表转换。 |
| `systemSignal` | `SystemSignal` | 0..1 | ref | 对用于承载该数据元素的系统信号的引用。 |

### 10.9. SystemSignal

| 类 | `SystemSignal` |
| --- | --- |
| 说明 | 系统信号表示通信系统对驻留在不同 **ECU** 上的 **SW** 组件之间交换数据的视图。系统信号允许以扁平结构表示该通信，即为相连 **SW** 组件实例发送和接收的每个数据元素原型恰好定义一个系统信号。标签：`atp.recommendedPackage=SystemSignals` |
| 基类 | `ARElement`、`ARObject`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dynamicLength` | `Boolean` | 0..1 | attr | 动态长度信号的长度在运行时可变。配置中仅规定此类信号的最大长度（`ISignal` 元素的 `length` 属性）。 |
| `physicalProps` | `SwDataDefProps` | 0..1 | aggr | 物理表示的规范。构造型：`atpSplitable`。标签：`atp.Splitkey=physicalProps` |

### 10.10. TransformationTechnology

| 类 | `TransformationTechnology` |
| --- | --- |
| 说明 | `TransformationTechnology` 是转换器链中的一个转换器。标签：`xml.namePlural=TRANSFORMATION-TECHNOLOGIES` |
| 基类 | `ARObject`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `DataTransformationSet.transformationTechnology` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `bufferProperties` | `BufferProperties` | 0..1 | aggr | 必需 `BufferProperties` 的聚合。 |
| `hasInternalState` | `Boolean` | 0..1 | attr | 此属性定义转换器是否有内部状态。 |
| `needsOriginalData` | `Boolean` | 0..1 | attr | 规定此转换器是否可访问 **SWC** 的原始数据。 |
| `protocol` | `String` | 0..1 | attr | 规定此转换器实现的协议。 |
| `transformationDescription` | `TransformationDescription` | 0..1 | aggr | 转换器可通过转换器特定参数进行配置，这些参数由 `TransformationDescription` 表示。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=transformationDescription, transformationDescription.variationPoint.shortLabel`，`vh.latestBindingTime=postBuild` |
| `transformerClass` | `TransformerClassEnum` | 0..1 | attr | 规定此转换器所属的转换器类。 |
| `version` | `String` | 0..1 | attr | 所实现协议的版本。 |

### 10.11. TriggerInterface

| 类 | `TriggerInterface` |
| --- | --- |
| 说明 | 触发器接口声明可由触发器源发送的若干触发器。标签：`atp.recommendedPackage=PortInterfaces` |
| 基类 | `ARElement`、`ARObject`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`PortInterface`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `trigger` | `Trigger` | * | aggr | 此触发器接口的 `Trigger`。 |

### 10.12. VariableDataPrototype

| 类 | `VariableDataPrototype` |
| --- | --- |
| 说明 | `VariableDataPrototype` 表示通常可由应用软件层修改的形式化通用信息片段。`VariableDataPrototype` 用于多种上下文，具体上下文赋予原本通用的 `VariableDataPrototype` 特定语义。 |
| 基类 | `ARObject`、`AtpFeature`、`AtpPrototype`、`AutosarDataPrototype`、`DataPrototype`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `ApplicationInterface.indication`、`AtpClassifier.atpFeature`、`BswInternalBehavior.arTypedPerInstanceMemory`、`BswModuleDescription.providedData`、`BswModuleDescription.requiredData`、`BulkNvDataDescriptor.bulkNvBlock`、`DiagnosticSovdAccessArgument.contentObject`、`InternalBehavior.staticMemory`、`NvBlockDescriptor.ramBlock`、`NvDataInterface.nvData`、`SenderReceiverInterface.dataElement`、`ServiceInterface.event`、`SwcInternalBehavior.arTypedPerInstanceMemory`、`SwcInternalBehavior.explicitInterRunnableVariable`、`SwcInternalBehavior.implicitInterRunnableVariable` |
| 属性 | 类型、多重性、类别与注意均为空 |

## B. AUTOSAR 可追溯项变更历史

请注意，本章中的列表还包含在后续版本中已从规范中移除的需求。这些需求在文档中不会显示为超链接。

### B.1. R25-11 变更历史

#### B.1.1. R25-11 中新增的规范项

表B.1：R25-11 中新增的规范项

```text
CP_SWS_DdsXf_00141
CP_SWS_DdsXf_00142
CP_SWS_DdsXf_00143
CP_SWS_DdsXf_00144
CP_SWS_DdsXf_00145
CP_SWS_DdsXf_00146
CP_SWS_DdsXf_00147
CP_SWS_DdsXf_00148
CP_SWS_DdsXf_00149
CP_SWS_DdsXf_00152
CP_SWS_DdsXf_00153
CP_SWS_DdsXf_00160
CP_SWS_DdsXf_00161
CP_SWS_DdsXf_00163
CP_SWS_DdsXf_00164
CP_SWS_DdsXf_00165
CP_SWS_DdsXf_00166
CP_SWS_DdsXf_00167
CP_SWS_DdsXf_00168
CP_SWS_DdsXf_00169
CP_SWS_DdsXf_00170
CP_SWS_DdsXf_00180
CP_SWS_DdsXf_00183
CP_SWS_DdsXf_00184
CP_SWS_DdsXf_00228
CP_SWS_DdsXf_00229
CP_SWS_DdsXf_00231
CP_SWS_DdsXf_00232
CP_SWS_DdsXf_00264
CP_SWS_DdsXf_00265
CP_SWS_DdsXf_00266
CP_SWS_DdsXf_00728
CP_SWS_DdsXf_00730
CP_SWS_DdsXf_00731
CP_SWS_DdsXf_00732
CP_SWS_DdsXf_00738
CP_SWS_DdsXf_00740
CP_SWS_DdsXf_00741
CP_SWS_DdsXf_00742
CP_SWS_DdsXf_00751
CP_SWS_DdsXf_91002
```

#### B.1.2. R25-11 中变更的规范项

无。

#### B.1.3. R25-11 中删除的规范项

无。

#### B.1.4. R25-11 中新增的约束

```text
CP_SWS_DdsXf_CONSTR_00733
CP_SWS_DdsXf_CONSTR_00734
CP_SWS_DdsXf_CONSTR_00735
SWS_DdsXf_CONSTR_00151
```

#### B.1.5. R25-11 中变更的约束

无。

#### B.1.6. R25-11 中删除的约束

无。







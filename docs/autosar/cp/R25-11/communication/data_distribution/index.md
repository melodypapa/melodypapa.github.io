---
title: "Data Distribution Service for Classic Platform（经典平台数据分发服务）"
spec: AUTOSAR_CP_SWS_DataDistributionService
release: R25-11
---

## 1. 简介和功能概述

本规范规定了数据分发服务 **AUTOSAR** 基础软件模块 **DDS BSW** 的功能、**API** 和配置。

### 1.1. DDS 协议概述

数据分发服务 DDS（**Data Distribution Service**）是由对象管理组织（**OMG**）定义的中间件协议和 **API** 标准。

**DDS** 的初步概述可以参见 **AUTOSAR_FO_RS_DataDistributionService** 中的第 [4](#4-约束和假设) 章，或者直接参考 **OMG** 的标准 [\[2\]](#ref-2)。

## 2. 缩略语和缩写

### 2.1. 缩略语

对于下表中未列出的缩略语和缩写，请参见 [3，AUTOSAR 术语表]。

**DdsXf**
> DDS 转换器（**DDS Transformer**）。
{: .glossary-source}

**DW**
> 数据写入器（**Data Writer**）。
{: .glossary-source}

**DR**
> 数据读取器（**Data Reader**）。
{: .glossary-source}

**FSM**
> 有限状态机（**Finite State Machine**）。
{: .glossary-source}

### 2.2. 术语表

* **DDS PDU** / **非 DDS PDU**：包含/不包含 **DDS** 数据的 **PDU**（例如：列出或未列在 [**DdsAppDataTxPduCollection**](#92311-ddsappdatatxpducollection)、[**DdsAppDataRxPduCollection**](#92312-ddsappdatarxpducollection)、[**DdsDomainParticipantUnicastRtpsPduCollection**](#923311-ddsdomainparticipantunicastrtpspducollection)、[**DdsDomainMulticastRtpsCollection**](#9234-ddsdomainmulticastrtpscollection)、[**DdsDomainParticipantDpUnicastRtpsPduCollection**](#923312-ddsdomainparticipantdpunicastrtpspducollection) 或 [**DdsDomainDpMulticastRtpsPdusCollection**](#9235-ddsdomaindpmulticastrtpspduscollection) 容器中的 **PDU**）。
* **服务接口元素**（**Service interface element**）：属于服务接口（**Service interface**）的原子元素，定义见 [6.1.2.1](#6121-dds-服务接口元素) 节。
* **未使用的 SoAdConnection**（**Unused SoAdConnection**）：引用按 [SWS_SoAd_00676] 设置的 SoAdSocketRemoteAddress 的 SoAdConnection。在本规范中，“重置 SoAdConnection”与“将 SoAdConnection 置为未使用”含义相同。
* **样本**（**Sample**）：在 **DDS** 协议中，样本是数据通信的基本单元，由数据负载以及相关元数据（包括时间戳和标识符）组成，这些元数据对于确保发布者与订阅者之间的正确解释、同步和及时交付至关重要。在 **AUTOSAR** 经典平台上下文中，[VariableDataPrototype](#1016-variabledataprototype) 或 [ClientServerOperation](#104-clientserveroperation) 的实例构成上述样本的负载。

## 3. 相关文档

### 3.1. 输入文件和相关标准与规范

<a id="ref-1"></a>[1] Requirements on Data Distribution Service
> AUTOSAR_FO_RS_DataDistributionService

<a id="ref-2"></a>[2] Data Distribution Service (DDS), Version 1.4
> https://www.omg.org/spec/DDS/1.4

<a id="ref-3"></a>[3] Glossary
> AUTOSAR_FO_TR_Glossary

<a id="ref-4"></a>[4] General Specification of Basic Software Modules
> AUTOSAR_CP_SWS_BSWGeneral

<a id="ref-5"></a>[5] Specification of Socket Adaptor
> AUTOSAR_CP_SWS_SocketAdaptor

<a id="ref-6"></a>[6] Specification of RTE Software
> AUTOSAR_CP_SWS_RTE

<a id="ref-7"></a>[7] Specification of PDU Router
> AUTOSAR_CP_SWS_PDURouter

<a id="ref-8"></a>[8] DDS Interoperability Wire Protocol, Version 2.2
> https://www.omg.org/spec/DDSI-RTPS/2.2

<a id="ref-9"></a>[9] Specification of Default Error Tracer
> AUTOSAR_CP_SWS_DefaultErrorTracer

<a id="ref-10"></a>[10] Specification of Crypto Service Manager
> AUTOSAR_CP_SWS_CryptoServiceManager

<a id="ref-11"></a>[11] Specification of CRC Library
> AUTOSAR_CP_SWS_CRCLibrary

<a id="ref-12"></a>[12] SOME/IP Protocol Specification
> AUTOSAR_FO_PRS_SOMEIPProtocol

<a id="ref-13"></a>[13] System Template
> AUTOSAR_CP_TPS_SystemTemplate

<a id="ref-14"></a>[14] RPC over DDS, Version 1.0
> https://www.omg.org/spec/DDS-RPC/1.0

<a id="ref-15"></a>[15] Specification of DDS Service Communication Protocol
> AUTOSAR_FO_PRS_DDSCommunicationProtocol

<a id="ref-16"></a>[16] DDS Security, Version 1.1
> https://www.omg.org/spec/DDS-SECURITY/1.1

<a id="ref-17"></a>[17] ISO 26262:2018 Road vehicles -- Functional Safety
> https://www.iso.org

<a id="ref-18"></a>[18] Specification of DDS Service Discovery Protocol
> AUTOSAR_FO_PRS_DDSServiceDiscoveryProtocol

<a id="ref-19"></a>[19] Extensible and Dynamic Topic Types for DDS, Version 1.2
> https://www.omg.org/spec/DDS-XTypes/1.2

<a id="ref-20"></a>[20] Specification of Platform Types for Classic Platform
> AUTOSAR_CP_SWS_PlatformTypes

<a id="ref-21"></a>[21] Specification of ECU Configuration
> AUTOSAR_CP_TPS_ECUConfiguration

### 3.2. 相关规范

**AUTOSAR** 提供了关于基本软件模块的通用规范 [\[4\]](#ref-4)，该规范同样适用于 **Dds**。

因此，规范 **SWS BSW General** 应被视为 **Dds** 的附加且必需的规范。

## 4. 约束和假设

### 4.1. 约束和假设

#### 4.1.1. 假设

* **DDS PDU** / **非 DDS PDU** 的串联。通过 **IpduM** 将 **DDS PDU** 与 **非 DDS PDU** 串联，不在本概念的范围之内。
* **SoAdConnection** 状态。假定每个使用的 **SoAdConnection** 均处于打开状态。注意：**SoAdConnection** 可通过 **SoAd_OpenSoCon** 显式打开，也可由 **SoAd** 自动打开，详情请参见 [\[5\]](#ref-5) 中的 **SoAdSocketAutomaticSoConSetup** 参数说明。
* 双向服务接口元素中的应用 Tx **PDU** 格式。[**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 的格式应按 [6.1.2.2](#6122-双向服务接口元素) 节中的规则定义。
* 服务接口元素中的 [**DdsDataWriter**](#9233171-ddsdatawriter)/[**DdsDataReader**](#9233181-ddsdatareader)。服务接口元素实例所使用的 [**DdsDataWriter**](#9233171-ddsdatawriter) 与 [**DdsDataReader**](#9233181-ddsdatareader) 在发送和接收方向上分别最多只能处理一个应用 **PDU**（参见 [CP_SWS_Dds_CONSTR_00960]、[CP_SWS_Dds_CONSTR_00961]）。

#### 4.1.2. 限制

以下列出的功能在 CP **AUTOSAR** R25-11 中不受支持：

* **DDS/CAN** 数据网关：不支持。
* 共享内存通信（**Shared-memory communication**）：不支持。
* 立即发送（**Immediate transmission**）：不支持。
* 立即接收（**Immediate reception**）：不支持。
* [**Dds_Transmit**](#733-dds_transmit) 与 [**Dds_TriggerTransmit**](#743-dds_triggertransmit) 两个 **API** 始终可用，但只能使用其中之一（例如：[**Dds_Transmit**](#733-dds_transmit) 仅在由下层调用时替代 [**Dds_TriggerTransmit**](#743-dds_triggertransmit) 使用）。
* 软件集群连接层 **SwCluC**（**Software Cluster Connection Layer**）：不支持。
* 多核分布：假定 **Dds** 模块位于并运行于单个分区中（每个分区没有多组 Tx/Rx 主函数）。
* 应用服务控制（例如 **BswM** 支持）：对于 **SOME/IP**，服务控制是必要的，以便应用能够管理 ECU 状态变化、通信通道的可用性以及事件组。对于 **Dds**，不存在事件组的概念，但该概念对于管理其他场景可能极为有用。
* **Dds_DeInit**：不支持。
* 通信栈状态：不考虑底层通信栈不可用的情况，**Dds** 将继续重试（参见 [CP_SWS_Dds_01015]）。
* 通信栈停止/重启：底层通信栈的停止/重启目前由实现决定，将在后续版本中结合上述“通信栈状态”限制一并确定。
* 端到端保护：端到端保护由 **Dds** 模块使用 **DDS** 标准定义的机制实现（包括计数器同步，参见 [6.1.5](#615-功能安全机制) 节）。因此，SW-C-RTE-DdsXf-PduRDds 这一段不受保护。下一版本将重新考虑该部分的设计。
* 服务实例之间共享 Domain Participant：单个 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 不能在多个 [**DdsProvidedServiceInstance**](#9233111-ddsprovidedserviceinstance) / [**DdsConsumedServiceInstance**](#9233112-ddsconsumedserviceinstance) 之间共享。在当前 **ECUC** 模型中，这意味着 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 只能聚合一个 [**DdsProvidedServiceInstance**](#9233111-ddsprovidedserviceinstance) / [**DdsConsumedServiceInstance**](#9233112-ddsconsumedserviceinstance)（参见 [CP_SWS_Dds_CONSTR_00970]、[CP_SWS_Dds_CONSTR_00971]）。
* 通信用例：下表汇总了受支持的通信路径。

表 4.1：**DDS** 支持的通信路径

| 短名 | 支持 |
| --- | --- |
| 基于信号，[SenderReceiverInterface](#1011-senderreceiverinterface) | 是 |
| 基于信号，[ClientServerInterface](#103-clientserverinterface) | 是 |
| 基于信号，[TriggerInterface](#1015-triggerinterface) | 是 |
| 面向服务 | 是 |
| 诊断 | 否 |
| DLT | 否 |
| XCP | 否 |
| Mirror | 否 |

#### 4.1.3. 约束

* **DDS** 与 **SOME/IP** 的网络交互：**Dds** 与 **SOME/IP** 共享相同的总线类型，因此需要提供某种机制以确保二者互不干扰。该机制主要通过 **UDP** 端口选择实现：**SOME/IP** 与 **DDS** 永远不得共享接收端口号。
* **DDS** 与 **SOME/IP** 的 **SoAd** 资源共享：不得在同一套接字连接上混合 **DDS** 与 **SOME/IP**（或任何其他潜在协议）的通信。套接字（或一组套接字）应仅保留给 **DDS**。
* **DDS PDU** / **非 DDS PDU** 的串联：**DDS** 与 **SOME/IP** 不得共享同一套接字连接。套接字（或一组套接字）应仅保留给 **DDS**。
* **UDP** 用法：根据 **OMG** 规范 [\[2\]](#ref-2)，ECU 间（**inter-ecu**）通信应使用 **UDP/IP PSM**。

### 4.2. 汽车域的适用性

本模块适用于需要使用和/或受益于 **DDS** 通信的所有领域。

## 5. 对其他模块的依赖

本节描述与 **AUTOSAR** 基本软件架构中其他模块和文件的关系。它包含 **Dds** 模块从其他模块需要的配置信息和服务的简要描述。

### 5.1. RTE (BSW Scheduler)

RTE BSW Scheduler（参考文献 [\[6\]](#ref-6)）调用 **Dds BSW** 的主函数，这些函数对于 **Dds** 的周期处理函数是必需的。

### 5.2. PDU 路由器

**Dds** 模块使用 **PduR**（参考文献 [\[7\]](#ref-7)）作为中间层模块。

### 5.3. StbM

**OMG** 标准规定，原始发送的每个 **RTPS** 消息都可以包含时间戳（参考文献 [\[8\]](#ref-8) 8.3.2.2）。接收应用程序可以使用它来估计发送方和接收方时钟之间的时间偏移（例如：在 **DESTINATION_ORDER QoS** 策略中处理）。**StbM_GetCurrentTime API** 可用于保证所需的时间精度（参考文献 [\[8\]](#ref-8) 8.3.5.8、9.4.2.9）。

### 5.4. 默认错误跟踪器

为了能够报告开发或运行时错误，**Dds** 模块必须能够访问默认错误跟踪器（参考文献 [\[9\]](#ref-9)）的错误挂钩。

### 5.5. 加密服务管理器

为了支持安全功能（例如：密钥管理、消息认证代码生成和验证），**Dds** 需使用加密服务模块 API（参考文献 [\[10\]](#ref-10)）：

**Dds** 需要：
- MAC 生成接口 (Csm_MacGenerate)，用于生成要添加到要发送的消息中的 **MAC**。
- MAC 验证接口 (Csm_MacVerify)，用于检查接收到的消息中的 **MAC**。

### 5.6. 循环冗余校验

为了支持安全功能，**Dds** 需使用 **CRC 库**（参考文献 [\[11\]](#ref-11)）。**Dds** 需要 **Crc_CalculateCRC32** 或 **Crc_CalculateCRC64** API 来计算要添加到要发送的消息或检查接收的消息的 **CRC**。

### 5.7. 套接字适配器（Socket Adaptor）

Socket Adaptor（参考文献 [\[5\]](#ref-5)）在以太网协议栈与 **Dds** 之间转交服务请求。**Dds** 模块与 **SoAd** 交互，在预定义的 **SoAdSocketConnection** 中更新远程端点信息（IP 地址和端口号）。


## 6. 功能规格

### 6.1. 概述

**Dds** 模块实现了 **DDS** 通信的所有接口逻辑（实体管理、**QoS** 等）以及 **DDSI-RTPS** 标准层 [\[8\]](#ref-8)。

**Dds** 模块是一个容器，封装了符合 **OMG** 标准的成熟中间件的实现，并定义了基于 **AUTOSAR** 经典平台典型 **PDU** 的接口。由于其中间件性质，应用 **PDU** 必须原样承载应用所产生的数据，以便随后由完全位于模块内部的逻辑进行处理（参见图 7.1）。

图 7.1：**Dds** 在 **AUTOSAR** 经典平台中的功能方案

![Figure7-1.png](Figure7-1.png)

它由若干功能方面组成：

* **RTPS** 协议序列化
* **RTPS** 协议反序列化
* 数据过滤（**Data filtering**）
* 数据重排序（**Data reordering**）
* 数据持久化（**Data persistency**）
* 数据重传（**Data re-transmission**）
* 安全（**Security**）
* 端到端保护（**E2E protection**）
* 远程过程调用（**Remote Procedure Call**）
* **Participant**、**Endpoint** 与服务实例的发现过程

基本上，**Dds** 消费应用 **PDU**，并根据内部逻辑决定是否通过传输层产生并发送新的 **RTPS PDU**。

#### 6.1.1. 通信路径

**Dds** 支持以下 **AUTOSAR** 经典平台通信路径：

* 基于信号，[SenderReceiverInterface](#1011-senderreceiverinterface)
* 基于信号，[ClientServerInterface](#103-clientserverinterface)
* 基于信号，[TriggerInterface](#1015-triggerinterface)

图 7.2：[SenderReceiverInterface](#1011-senderreceiverinterface) 通信路径

![Figure7-2.png](Figure7-2.png)

图 7.3：[ClientServerInterface](#103-clientserverinterface)，服务器侧

![Figure7-3.png](Figure7-3.png)

图 7.4：[TriggerInterface](#1015-triggerinterface) 通信路径

![Figure7-4.png](Figure7-4.png)

**DataWriter** 与 **DataReader** 表示内部功能块，展示 **PDU** 与相关 **DDS** 中间件对象之间的映射（它们在 **ECUC** 中分别建模为 [**DdsDataWriter**](#9233171-ddsdatawriter) / [**DdsDataReader**](#9233181-ddsdatareader)）。**RTPS** 处理器表示模块的逻辑。

考虑发送方向，应用数据被送入 **Dds Transformer**，后者仅将 [VariableDataPrototype](#1016-variabledataprototype) 与 [ClientServerOperation](#104-clientserveroperation) 复制到缓冲区中，该缓冲区将作为 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 的内容。在相反方向上，[VariableDataPrototype](#1016-variabledataprototype) 与 [ClientServerOperation](#104-clientserveroperation) 的结果同样从所接收的 **PDU** 中提取。

[TriggerInterface](#1015-triggerinterface) 用例可视为数据为空的 [SenderReceiverInterface](#1011-senderreceiverinterface) 特例，因此该场景不使用 **Dds Transformer**。

一般情况下，结构化数据被传递给 **DDS** 中间件，由其执行自身的处理，将结果数据序列化为 **RTPS** 报文，然后将最终的 **RTPS** 报文保存到下层 **PDU**（[**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 或 [**DdsRtpsMulticastDataTxPdu**](#92341-ddsrtpsmulticastdatatxpdu)）中。该 **PDU** 被转发至 **PduR**，然后前往传输层（例如 **SoAd**）。

因此，由 **DDS** 中间件的内部策略决定使用哪个目标 **PDU**。

**Dds** 仅通过为传入和传出 **PDU** 提供基于 **PDU** 的接口来与 **PduR** 交互。传输层提供一组适合实现 **DDS** 通信的连接。

连接甚至可由 **Dds** 动态发现引擎自动配置。

#### 6.1.2. 面向服务的架构

在 **AUTOSAR** 经典平台中，**SOME/IP** [\[12\]](#ref-12) 是历史上为处理 **SOA** 特性而设计的协议。本规范引入 **DDS** 作为实现面向服务通信的方式；关于 **SOA** 的简要介绍见 [\[1\]](#ref-1)。

**DDS** 可通过三种基础 **AUTOSAR** [PortInterface](#1010-portinterface) 实现 **SOA** 应用所需的中间件，支持不同的通信样式：**Event**、**Method** 与 **Field**：

* [SenderReceiverInterface](#1011-senderreceiverinterface)
* [ClientServerInterface](#103-clientserverinterface)
* [TriggerInterface](#1015-triggerinterface)

**AUTOSAR** 经典平台在 [13，第 [10.1](#101-applicationerror) 章 AUTOSAR_CP_TPS_SystemTemplate] 中引入服务接口。

每个服务接口元素实例均使用 [VariableDataPrototype](#1016-variabledataprototype)、[ClientServerOperation](#104-clientserveroperation) 或 [Trigger](#1014-trigger) 建模，并由一个或两个 [ISignalIPdu](#108-isignalipdu) 唯一标识。

表 7.1：服务接口模型在 **AUTOSAR** 经典平台中的表示

| 服务接口元素 | 表示方式 | 标识方式 |
| --- | --- | --- |
| Event | [SenderReceiverInterface](#1011-senderreceiverinterface) 中的 [VariableDataPrototype](#1016-variabledataprototype) | 一个 [ISignalIPdu](#108-isignalipdu) |
| Request-Response Method | [ClientServerInterface](#103-clientserverinterface) 中的 [ClientServerOperation](#104-clientserveroperation) | 请求一个 [ISignalIPdu](#108-isignalipdu)，回复一个 [ISignalIPdu](#108-isignalipdu) |
| 带参数的 Fire-Forget Method | [SenderReceiverInterface](#1011-senderreceiverinterface) 中的 [VariableDataPrototype](#1016-variabledataprototype) | 一个 [ISignalIPdu](#108-isignalipdu) |
| 不带参数的 Fire-Forget Method | [TriggerInterface](#1015-triggerinterface) 中的 [Trigger](#1014-trigger) | 一个 [ISignalIPdu](#108-isignalipdu) |
| Field Notifier | [SenderReceiverInterface](#1011-senderreceiverinterface) 中的 [VariableDataPrototype](#1016-variabledataprototype) | 一个 [ISignalIPdu](#108-isignalipdu) |
| Field Getter | [ClientServerInterface](#103-clientserverinterface) 中带有 direction 为 out 的 [ArgumentDataPrototype](#102-argumentdataprototype) 的 [ClientServerOperation](#104-clientserveroperation) | 请求一个 [ISignalIPdu](#108-isignalipdu)，回复一个 [ISignalIPdu](#108-isignalipdu) |
| Field Setter | [ClientServerInterface](#103-clientserverinterface) 中带有 direction 为 in 的 [ArgumentDataPrototype](#102-argumentdataprototype) 的 [ClientServerOperation](#104-clientserveroperation) | 请求一个 [ISignalIPdu](#108-isignalipdu)，回复一个 [ISignalIPdu](#108-isignalipdu) |

每个服务接口元素均可按照参考文档中规定的特定规则归入 [Collection](#105-collection) 类中。此类 [Collection](#105-collection) 能够模拟自适应平台中 ServiceInterface 的含义。

##### 6.1.2.1. Dds 服务接口元素

在本规范中，系统模板元素（[**DdsCpProvidedServiceInstance**](#107-ddscpprovidedserviceinstance) 与 [**DdsCpConsumedServiceInstance**](#106-ddscpconsumedserviceinstance)）以及 ECU 配置模板元素（[**DdsProvidedServiceInstance**](#9233111-ddsprovidedserviceinstance) 与 [**DdsConsumedServiceInstance**](#9233112-ddsconsumedserviceinstance)）派生自服务接口 [Collection](#105-collection) 概念，以便对实现此类服务接口的服务实例进行建模和配置。

表 7.2 给出了各服务接口元素与 **Dds** ECU 配置模型中所定义对象的映射。

定义了两种不同的服务接口元素集合：

* 双向（**Bidirectional**）：两个 ECU 之间实现 Request-Response 通信样式
* 单向（**Unidirectional**）：一个 ECU 向另一个 ECU 使用单向数据发送通信样式

表 7.2：服务接口元素在 **Dds** ECU 配置模型中的映射

| 服务接口元素 | 表示方式 | 主题数据类型 | 通信样式 |
| --- | --- | --- | --- |
| Event | [DdsServiceEventSender](#92331111-ddsserviceeventsender)、[DdsServiceEventReceiver](#92331121-ddsserviceeventreceiver) | [FO_PRS_DDS_00101] | 单向 |
| Request-Response Method | [DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod) | [FO_PRS_DDS_00301] [FO_PRS_DDS_00302] | 双向 |
| 带参数的 Fire-Forget Method | [DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod) | [FO_PRS_DDS_00301] | 单向 |
| 不带参数的 Fire-Forget Method | [DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod) | [FO_PRS_DDS_00301] | 单向 |
| Field Notifier | [DdsServiceFieldsFieldNotifierSender](#923311141-ddsservicefieldsfieldnotifiersender)、[DdsServiceFieldsFieldNotifierReceiver](#923311221-ddsservicefieldsfieldnotifierreceiver) | [FO_PRS_DDS_00401] | 单向 |
| Field Getter | [DdsServiceFieldsFieldServer](#92331114-ddsservicefieldsfieldserver)、[DdsServiceFieldsFieldClient](#92331122-ddsservicefieldsfieldclient) | [FO_PRS_DDS_00408] [FO_PRS_DDS_00409] | 双向 |
| Field Setter | [DdsServiceFieldsFieldServer](#92331114-ddsservicefieldsfieldserver)、[DdsServiceFieldsFieldClient](#92331122-ddsservicefieldsfieldclient) | [FO_PRS_DDS_00408] [FO_PRS_DDS_00409] | 双向 |

用于实现 **SOA** 特性的每个 **Topic** 应基于其建模的服务接口元素映射到定义良好的 **Topic** 数据类型。双向服务接口元素依赖两个 **Topic**，而单向元素仅依赖一个。

对于每个元素，通过比较上述两张表可以明显看出，各 **PDU** 与各 **Topic** 之间存在一一对应关系。此外，鉴于以下断言：第一，通用元素管理 [**DdsDataWriter**](#9233171-ddsdatawriter)、[**DdsDataReader**](#9233181-ddsdatareader) 或二者的组合；第二，通用 [**DdsDataWriter**](#9233171-ddsdatawriter)/[**DdsDataReader**](#9233181-ddsdatareader) 只能关联一个 **Topic**。由此可知，通用 [**DdsDataWriter**](#9233171-ddsdatawriter)/[**DdsDataReader**](#9233181-ddsdatareader) 只能引用单个 **PDU**。该条件在 [CP_SWS_Dds_CONSTR_00960]、[CP_SWS_Dds_CONSTR_00961] 中形式化。

第 [11](#11-服务接口元素详述) 章更详细地描述了使用 **DDS** 实现 **SOA** 架构的内容，重点说明了 **DDS** 中间件构建块以及所支持的 [PortInterface](#1010-portinterface)。

##### 6.1.2.2. 双向服务接口元素

双向服务接口元素分别是第 [6.2.1.8.4](#62184-方法) 章和第 [6.2.1.8.5.2](#621852-getter-和-setter) 章中定义的 Request-Response 方法与 Getter/Setter 操作 Field。

它们依赖 [\[14, DDS RPC Specification\]](#ref-14) 和 [\[15, AUTOSAR DDS Protocol Specification\]](#ref-15) 中规定的远程过程调用协议，并依据 [CP_SWS_Dds_00904]、[CP_SWS_Dds_00905]、[CP_SWS_Dds_00908]、[CP_SWS_Dds_00909] 实现。

为满足第 [6.2.1.8.1](#62181-双向服务接口元素通用需求) 章的全部需求，**Dds** 要求由以下之一引用的特定 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 的格式按 [CP_SWS_DdsXf_00143]、[CP_SWS_DdsXf_00169] 定义，如图 7.5 所示：

* [DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataWriterRef
* [DdsServiceFieldsFieldServerGetter](#923311142-ddsservicefieldsfieldservergetter).DdsDataWriterRef
* [DdsServiceFieldsFieldServerSetter](#923311143-ddsservicefieldsfieldserversetter).DdsDataWriterRef
* [DdsServiceFieldsFieldClientGetter](#923311222-ddsservicefieldsfieldclientgetter).DdsDataWriterRef
* [DdsServiceFieldsFieldClientSetter](#923311223-ddsservicefieldsfieldclientsetter).DdsDataWriterRef

此类服务元素基于 [ClientServerOperation](#104-clientserveroperation) 的使用，因此需要管理 requestId 字段以区分同一服务类型的不同请求，遵循 [6，RTE 规范第 4.3.2 章] 中定义的语义。

相关规则由 [CP_SWS_Dds_00925]、[CP_SWS_Dds_00926]、[CP_SWS_Dds_00927]、[CP_SWS_Dds_00928] 规定。

更多功能细节见第 [12](#12-双向服务接口元素功能通信方案rteddsxfddssoad) 章。

图 7.5：处理请求和响应服务元素时预期的应用 **PDU** 格式

![Figure7-5.png](Figure7-5.png)

#### 6.1.3. QoS 管理

**DDS BSW** 可以支持 **QoS** 策略的子集（甚至是空的）。没有强制实施的 **QoS**。实际支持哪种 **QoS** 策略是特定于供应商的。

每个实体都可以通过静态配置来定义自己的一组支持的 **QoS** 策略。

##### 6.1.3.1. TRANSPORT_PRIORITY QoS 映射

**DDS 标准** 定义了特定数据写入器（**DataWriter**）的 **TRANSPORT_PRIORITY QoS**。其目的是允许应用程序利用能够发送具有不同优先级的消息的传输（可以选择 32 位有符号整数范围内的任何值；较高的值表示较高的优先级）。在 **AUTOSAR CP** 中，最接近传输优先级概念的信息是 SoAd 模块的 SoAdSocketConnectionGroup 父对象中定义的 SoAdSocketFramePriority 的值。这指定了为相关 SoAdConnectionGroup 拥有的所有 SoAdSocketConnection 处理的以太网帧的优先级。

不幸的是，**DDS 模块** 的应用层（例如，上层 **PDU** 和 [**DdsDataWriter**](#9233171-ddsdatawriter)）与其传输层（例如，下层 **PDU**）之间没有直接链接。

换句话说：**Dds** 模块在运行时根据相应 [**DdsDataWriter**](#9233171-ddsdatawriter) 的配置选择下层 **PDU**。如果有的话，**Dds** 模块应选择属于配置了所需 SoAdSocketFramePriority 的 SoAdSocketConnectionGroup 的 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu)。

注意：**TRANSPORT_PRIORITY QoS** 被认为只是底层传输协议的提示。该策略取决于底层传输为其发送的消息设置优先级的能力。

图 7.6：DataWriter 传输优先级 QoS 值

![Figure7-6.png](Figure7-6.png)

#### 6.1.4. 信息安全机制

在 **AP** 与 **CP** 之间、甚至在 **CP** 与非 **AUTOSAR** 平台之间打开通信路径可能带来安全风险，因此可能需要使用一些安全机制。

**Dds BSW** 模块通过使用 **DDS** 安全规范 [\[16\]](#ref-16) 来保证某些安全机制。使用该规范对于保证与其他 **DDS** 系统的互操作性（既包括 **AP**（其中已在使用 **DDS** 安全），也包括非 **AUTOSAR** 系统）是必要的。然而，实现该规范可能非常消耗资源。特别是在较慢的微控制器上使用时，这些功能需要硬件加速。为克服该问题，选择了一个可保证最低安全级别的 **DDS** 安全功能子集。

在此阶段，实现 **DDS** 安全的目标是保证消息认证、数据完整性和组认证。安全机制可以在配置时启用或禁用。若启用，则所有安全参数必须在预编译时静态配置。关于安全参数配置的详细信息，请参见 [9.2.3.3.1.4](#923314-ddsdomainparticipantcryptoinfo) 节。

若已配置，则会为整个 **RTPS** 消息添加消息认证码（**MAC**）。**AUTOSAR CSM** 用于密钥管理和 **MAC** 计算。使用哪种算法是可配置的（从受支持的算法中选择）。

用于散列算法的密钥是与某个 **DomainParticipant** 关联的实体之间共享的对称密钥，因此认证是在 **DomainParticipant** 级别完成的（而不是针对单个 **Publisher**/**Subscriber**，也不是针对单个 **DataWriter**/**DataReader**）。特定 **DomainParticipant** 所使用的对称密钥应直接由 **CSM** 管理，**CSM** 应向 **DDS** 提供用于使用其服务的句柄。

为上述目的，使用 **DDS** 加密插件（**DDS Cryptographic Plugin**），它提供保护整个 **RTPS** 消息的接口。应用安全之后得到的 **RTPS** 消息如下图所示。

图 7.7：**Dds RTPS** 消息编码

![Figure7-7.png](Figure7-7.png)

#### 6.1.5. 功能安全机制

根据 **ISO 26262**，在运行于不同软件分区或不同 ECU 的发送方与接收方之间的通信链路上，存在一组可被考虑的故障。

端到端保护的概念假定，与安全相关的数据交换应在运行时受到保护，以抵御通信链路内部故障的影响。

**DDS** 规范具有内在的安全机制（计数器、**CRC**、**QoS** 策略），可用于支持功能安全论证。

关于 [\[17\]](#ref-17) 中定义的、在追求功能安全过程中需要应对的可能故障的完整列表，以及 **DDS** 为支持这些故障所提供的机制，请参见 [\[15\]](#ref-15) 第 6.12 节与第 [6.2.3](#623-功能安全需求) 章。

#### 6.1.6. 发现机制

在本文件中，术语 **Dds** 动态发现引擎（**Dds Dynamic Discovery engine**）表示 **Dds** 在运行时获取有关远程 **Participant**、远程 **Endpoint** 的存在性及其在服务实例方面关系的信息的能力。

这可以通过支持三种不同的发现机制（使用单播和多播范式）来实现：

* 简单参与者发现协议（**Simple Participant Discovery Protocol**，**SPDP**）[\[8\]](#ref-8)
* 简单端点发现协议（**Simple Endpoint Discovery Protocol**，**SEDP**）[\[8\]](#ref-8)
* 服务发现协议（**Service Discovery protocol**）[\[18\]](#ref-18)

**DDS** 协议同时支持用于发现流量以及用户流量的单播和多播协议 [\[8\]](#ref-8)。

注意：**DDS** 用户流量中的 IP 多播。在 **DDS** 中使用 IP 多播允许将单条消息同时发送给多个订阅者。该方法不仅最大限度地减少带宽占用并简化流量管理，还通过消除逐条消息发送的需要来增强可扩展性，并通过并发数据交付降低时延。此外，与 **DDS QoS** 设置结合使用时，多播可优化网络资源，即使在复杂或实时汽车系统中也能保持稳健、高性能的通信。典型场景：**DDS DataWriter** 可以使用多播组在特定 **Topic** 上传输单条消息，从而确保将该消息同时分发给所有订阅该 **Topic** 的 **DDS DataReader**，并优化带宽占用与同步。

**Dds** 模块通过多播支持 **SPDP** 协议，并通过单播支持 **SEDP** 协议。这是通过定义不同的 **PDU** 集合实现的。

允许三种不同的网络场景：

* 全动态（**All dynamic**）：参与者发现、端点发现与服务实例发现（**SPDP** 启用、**SEDP** 启用且启用服务实例发现）。
* 部分动态（**Partially Dynamic**）：静态参与者发现，但其余均为动态（静态远程 **Participant**、动态 **Endpoint** 与服务实例。**SPDP** 启用以进行匹配，**SEDP** 启用且启用服务实例发现）。
* 全静态（**All static**）：配置的 **Participant**、**Endpoint** 与服务实例（**SPDP** 禁用、**SEDP** 禁用且服务实例为静态配置）。

图 7.8：**Dds** 发现引擎

![Figure7-8.png](Figure7-8.png)

在 **AUTOSAR** 经典配置中，传输层应确保配置一组预定义的连接，支持单播通信以及在适用情况下的多播通信。更多细节可参见第 [13](#13-示例) 章。

在全静态配置中，**Dds** 模块不直接管理这些连接，而仅通过显式分配给每个 [**DdsRemoteDomainParticipant**](#92331101-ddsremotedomainparticipant) 的 **RTPS PDU**（单播情形）以及分配给共享同一 **DdsDomainId** 的所有 [**DdsRemoteDomainParticipant**](#92331101-ddsremotedomainparticipant) 的 **RTPS PDU**（多播情形）来使用它们。

在全动态或部分动态配置的网络环境中，**Dds** 模块必须对连接施加直接控制。此时出现两种运行场景：

* 全动态：**Dds** 模块通过将可用 **SoAdConnection** 与已发现远程 **Domain Participant** 对应的 &lt;IP 地址, 端口&gt; 对相关联，为数据流量和 **SEDP** 元流量配置该连接。这就在 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 与 [**DdsRtpsDpDataTxPdu**](#9233121-ddsrtpsdpdatatxpdu) 实体及其各自的 **SoAdConnection** 之间建立了唯一映射。
* 部分动态：在此场景中，通用本地 **Domain Participant** 预期与之通信的远程 **Domain Participant** 标识符是预先配置的，而端点（远程 **Data Writer**、远程 **Data Reader** 及其相关 **QoS** 参数）事先未知。**SPDP** 与 **SEDP** 发现过程仍必须启用，由此产生的连接管理遵循与全动态场景相同的方式。关键区别在于，只应接受标识符与预先配置值匹配的已发现远程 **Domain Participant**。

注意：此处有必要回顾，**DDS** 协议标准 [\[8\]](#ref-8) 将单个 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 定义为唯一可关联 &lt;IP 地址, 端口&gt; 对的实体；与其关联的各种端点在协议语义内才可引用。

从行为角度看，**Dds** 模块将三种发现机制实现为一种后台过程，仅当用户连接或 **SEDP** 连接需要更新时才出现。

主要特性如下：

* 启动（**Start-up**）：发现引擎在 [**Dds_Init**](#731-dds_init) 调用之后的最开始启动。
* 外部控制（**External control**）：不支持外部（例如 **SW-C** 通过 **BswM**）控制。
* 连接处理（**Connections handling**）：支持对 **SoAd** 本地连接的运行时控制。
* 发现流量（即元流量）：所采用的每种协议产生的元流量均由 **RTPS PDU** 承载。

第 [13](#13-示例) 章给出了连接配置的示例。

##### 6.1.6.1. 套接字连接控制

**Dds** 与单个连接的交互通过 **SoAd** 导出的接口进行，以设置 &lt;IP 地址, 端口&gt; 对。这对于必须按照需求 [CP_SWS_Dds_01010] 和 [CP_SWS_Dds_01011] 使用 **SPDP** 或 **SEDP** 的单个参与者是有意义的。

图 7.9：描述 SoAdConnection 控制的有限状态机

![Figure7-9.png](Figure7-9.png)

动态行为由图 7.9 中的有限状态机示意表示。它描述了由发现引擎控制的单个 **SoAdConnection** 连接状态的演化。

* **FsmState**：**Unused**。该 **SoAdConnection** 不能用于发送消息，尚未设置远程地址。
* **FsmState**：**Active**。该 **SoAdConnection** 已配置有效的远程 IP 地址与端口，可用于发送消息。
* **FsmEvent**：**evRemoteParticipantDiscovered**。**SPDP** 发现了新的远程 **Domain Participant**（即新的 IP 地址与端口已准备好设置到连接中）。每个希望与其通信的 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 必须执行以下操作：
* -将 &lt;远程 IP 地址, 远程端口&gt; 对分配给由特定 **SoConnId** 标识的未使用 **SoAdConnection**。分配后，该 **SoAdConnection** 变为活动状态。
* -维护 **SoConnId** 与 &lt;远程 IP 地址, 远程端口&gt; 对之间的关联。
* **FsmEvent**：**evRemoteParticipantRemoved**。已知的远程参与者已被移除。每个曾与其通信的 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 不再能够通信，必须执行以下操作：
* -将涉及的 **SoAdConnection** 重置为 **Unused**
* -移除涉及的 **SoAdConnection** 的 **SoConnId** 与被移除 **Domain Participant** 的 &lt;远程 IP 地址, 远程端口&gt; 对之间的关联

上述行为在 [CP_SWS_Dds_01019]、[CP_SWS_Dds_01020]、[CP_SWS_Dds_01013]、[CP_SWS_Dds_01014] 以及第 [8.3.1](#831-远程端点地址设置) 章、第 [8.3.2](#832-将-soadconnection-置为未使用) 章的时序图中形式化。

### 6.2. 通用需求

根据 [\[2\]](#ref-2) 第 2.2.1.2 节 "Conceptual Outline"，在同一 **DDS Domain** 内，主题名称应是唯一的。

主题名称唯一性：在配置校验期间，如果同一 **DDS Domain** 内的不同 [**DdsTopic**](#923319-ddstopic) 共享相同的名称，则应抛出校验错误。

#### 6.2.1. 通信需求

##### 6.2.1.1. 序列化需求

**Dds** 应将 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 序列化为 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 或 [**DdsRtpsMulticastDataTxPdu**](#92341-ddsrtpsmulticastdatatxpdu)。[**DdsDataWriter**](#9233171-ddsdatawriter) 所使用的 **PDU**（[**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 或 [**DdsRtpsMulticastDataTxPdu**](#92341-ddsrtpsmulticastdatatxpdu)）应在运行时根据 **DDS** 中间件的内部策略进行选择。

放入 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu)、[**DdsRtpsDpDataTxPdu**](#9233121-ddsrtpsdpdatatxpdu)、[**DdsRtpsMulticastDataTxPdu**](#92341-ddsrtpsmulticastdatatxpdu) 或 [**DdsRtpsDpMulticastDataTxPdu**](#92351-ddsrtpsdpmulticastdatatxpdu) 的数据应符合 [\[8\]](#ref-8) 中定义的 **DDS** 线上互操作协议（**RTPS**）。为保证这种符合性，**Dds** 模块应按上述文档 [\[19\]](#ref-19) 第 7.4.3.5 节定义的 **DDS** 标准序列化规则对负载进行序列化。

**Dds** 模块应按 [FO_PRS_DDS_00501] 序列化 **AUTOSAR** 原始数据类型，遵循 [\[19\]](#ref-19) 第 7.2.2.2 节中为等效 **DDS PRIMITIVE_TYPE** 定义的标准序列化规则。

表 7.3 给出了 **AUTOSAR CP** 平台原始数据类型所等效的 **DDS PRIMITIVE_TYPE**。关于 **AUTOSAR CP** 平台数据类型，请参见 [\[20\]](#ref-20) 第 8.2 章。

表 7.3：**AUTOSAR CP** 平台原始数据类型的序列化

| 类型 | DDS 类型 | 备注 |
| --- | --- | --- |
| boolean | Boolean | |
| uint8 | Byte | |
| uint16 | UInt16 | |
| uint32 | UInt32 | |
| uint64 | UInt64 | |
| sint8 | Byte | |
| sint16 | Int16 | |
| sint32 | Int32 | |
| sint64 | Int64 | |
| uint8_least | Byte | |
| uint16_least | UInt16 | |
| uint32_least | UInt32 | |
| sint8_least | Byte | |
| sint16_least | Int16 | |
| sint32_least | Int32 | |
| float32 | Float32 | |
| float64 | Float64 | |

**Dds** 模块应按 [FO_PRS_DDS_00502] 序列化类别为 **ENUMERATION** 的 [**ImplementationDataType**](#109-implementationdatatype)（参见 [\[6\]](#ref-6) 第 5.5.4 章），遵循 [\[19\]](#ref-19) 第 7.2.2.4.1.1 节中为 **DDS ENUM_TYPE** 定义的标准序列化规则。

**Dds** 模块应按 [FO_PRS_DDS_00507] 序列化类别为 **ARRAY** 的 [**ImplementationDataType**](#109-implementationdatatype)（参见 [\[6\]](#ref-6) 第 5.3.4.4 章），遵循 [\[19\]](#ref-19) 第 7.2.2.4.3 节中为 **DDS ARRAY_TYPE** 定义的标准序列化规则。

**Dds** 模块应按 [FO_PRS_DDS_00503] 序列化类别为 **STRUCTURE** 的 [**ImplementationDataType**](#109-implementationdatatype)（参见 [\[6\]](#ref-6) 第 7.2.2.4.4.1 章），遵循 [\[19\]](#ref-19) 第 7.4.3.5 节中为 **DDS STRUCT_TYPE** 定义的标准序列化规则。**Dds** 模块应将结构的所有可选成员标记为可选（参见 [\[19\]](#ref-19) 第 7.2.2.4.4.5 节）。

类别为 **UNION** 的 [**ImplementationDataType**](#109-implementationdatatype)（参见 [\[6\]](#ref-6) 第 7.2.2.4.4.2 章）不由 **Dds** 管理。

如果某个 [**DdsTopic**](#923319-ddstopic) 链接的 [**ImplementationDataType**](#109-implementationdatatype) 包含联合体（**union**），则 **Dds** 配置校验应失败。

类别为 **POINTER** 的 [**ImplementationDataType**](#109-implementationdatatype)（参见 [\[6\]](#ref-6) 第 7.2.2.4.6 章）不由 **Dds** 管理。

如果某个 [**DdsTopic**](#923319-ddstopic) 链接的 [**ImplementationDataType**](#109-implementationdatatype) 包含指针，则 **Dds** 配置校验应失败。

**Dds** 模块应按 [FO_PRS_DDS_00504] 和 [FO_PRS_DDS_00505] 对字符串进行编码，遵循 [\[19\]](#ref-19) 第 7.4.1.1.2 节。

##### 6.2.1.2. 反序列化需求

在接收侧，**Dds** 模块应按 **DDS** 线上互操作协议（[\[8\]](#ref-8)）将给定的 [**DdsRtpsDataRxPdu**](#9233111-ddsrtpsdatarxpdu) 反序列化为符合 **AUTOSAR** 的 **PDU**。反序列化后的 [**DdsRtpsDataRxPdu**](#9233111-ddsrtpsdatarxpdu) 或 [**DdsRtpsMulticastDataRxPdu**](#92342-ddsrtpsmulticastdatarxpdu) 随后作为 [**DdsAppDataRxPdu**](#923121-ddsappdatarxpdu) 提供给上层。

##### 6.2.1.3. 发送队列管理

**Dds** 模块应提供 [**Dds_Transmit**](#733-dds_transmit) 函数，使 **PduR** 能够发起上层 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 的发送。调用时，[**Dds_Transmit**](#733-dds_transmit) 函数将收到的 **PDU** 保存到队列中，然后返回。

关于 [**Dds_Transmit**](#733-dds_transmit) **API** 的特定需求，请参见 [7.3.3](#733-dds_transmit) 节。

**Dds** 模块应管理一组内部队列，用于存储到达的发送方向的上层 **PDU**。

注意：队列的属性可通过 **DdsTxQueueSize** 和 **DdsTxQueueUnicastPduRef**/**DdsTxQueueMulticastPduRef** 进行配置。

发送函数（例如 [**Dds_MainFunction_Tx**](#752-dds_mainfunction_tx)）应根据队列各自的周期确定发送队列的处理顺序。如果某些队列具有相同的周期值，则它们之间的相互顺序未定义。

对于每个队列，发送函数应根据所配置的处理算法对所接收数据执行全部 **DDS** 中间件处理（**QoS** 管理、功能安全与信息安全任务、序列化）。

发送队列应具有自己的处理周期。队列的特定周期应是 **[DdsGeneral](#922-ddsgeneral).DdsMainTxFunctionPeriod** 的整数倍。

如果队列中存储了多个 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu)，则应在收到前一次发送的 [**Dds_TxConfirmation**](#742-dds_txconfirmation) 之后，再发送队列中的下一个 **PDU**。

队列处理的顺序应取决于所配置的 **DdsQueueAlgorithm**：

* **FIFO**：应先处理队列中最早接收到的发送方向的上层 **PDU**
* **LIFO**：应先处理队列中最晚接收到的发送方向的上层 **PDU**
* **VENDOR_SPECIFIC**：实现/供应商特定的处理算法

##### 6.2.1.4. 发送需求

**Dds** 模块应提供 [**Dds_MainFunction_Tx**](#752-dds_mainfunction_tx) 函数，用于执行实际的 **DDS** 中间件处理（以及随后的 **PDU** 发送）。关于 [**Dds_MainFunction_Tx**](#752-dds_mainfunction_tx) 的特定需求，请参见 [7.5.2](#752-dds_mainfunction_tx) 节。

**DDSI-RTPS** [\[8\]](#ref-8) 在发送 **RTPS** 消息时同时支持 **UDP** 单播和 **UDP** 多播。二者并不互斥：根据系统的通信设计约束（网络架构、性能、功能安全、信息安全等），在同一个域中可以只使用其中之一，也可以同时使用二者。为支持单播和多播地址，应正确配置 **SoAd**。

在配置校验期间，如果某个 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 或 [**DdsRtpsDpDataTxPdu**](#9233121-ddsrtpsdpdatatxpdu) 属于配置了多播 **SoAdSocketRemoteIpAddress** 的 **SoAdSocketConnection**，则应抛出校验错误。

在配置校验期间，如果某个 [**DdsRtpsMulticastDataTxPdu**](#92341-ddsrtpsmulticastdatatxpdu) 或 [**DdsRtpsDpMulticastDataTxPdu**](#92351-ddsrtpsdpmulticastdatatxpdu) 属于配置了单播 **SoAdSocketRemoteIpAddress** 的 **SoAdSocketConnection**，则应抛出校验错误。

**Dds** 应确保 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 所携带的 **MetaData** 在对应的 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 中保持不变。

如果某个 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 满足以下条件：

* 它引用配置了 **SOCKET_CONNECTION_ID_16** 类型 **MetaDataItem** 的全局 **PDU** 结构
* 它是对某个 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 进行处理的结果，该 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 由 [**DdsDataWriter**](#9233171-ddsdatawriter) 引用，而该 [**DdsDataWriter**](#9233171-ddsdatawriter) 又由 **[DdsDataSender](#923315-ddsdatasender).DdsSenderDataWriterRef** 引用

则 **Dds** 应使用 **PduInfoType.MetaDataPtr** 提供 **SoAdConnection** 的套接字连接标识符（**SoConId**），以到达所需的远程 **DomainParticipant**。

注意：**MetaData** 定义于 [\[21, AUTOSAR_TPS_ECUConfiguration\]](#ref-21)。

注意：**SOCKET_CONNECTION_ID_16** 类型的 **MetaDataItem** 并非强制使用，取决于 **SoAd** 的配置方式（参见第 [13](#13-示例) 章）。需求 [CP_SWS_Dds_00722] 规定 **Dds** 应支持该特性。

在“全动态”或“部分动态”场景中，**Dds** 应使用 [**DdsRtpsDpDataTxPdu**](#9233121-ddsrtpsdpdatatxpdu) 或 [**DdsRtpsDpMulticastDataTxPdu**](#92351-ddsrtpsdpmulticastdatatxpdu) 两种 **PDU** 中至少一种用于发现发送目的。

##### 6.2.1.5. 接收队列管理

**Dds** 模块应管理一组内部队列，用于存储到达的接收方向的下层 **PDU**。

注意：队列的属性可通过 **DdsRxQueueSize** 和 **DdsRxQueueUnicastPduRef**/**DdsRxQueueMulticastPduRef** 进行配置。

接收函数（例如 [**Dds_MainFunction_Rx**](#751-dds_mainfunction_rx)）应根据队列周期确定接收队列的处理顺序。如果某些队列具有相同的 **[DdsGeneral](#922-ddsgeneral).DdsMainRxFunctionPeriod** 值，则它们之间的相互顺序未定义。

对于每个队列，接收函数应根据所配置的处理算法对所接收数据执行全部 **DDS** 中间件操作（**QoS** 管理、功能安全与信息安全任务、反序列化）。

接收队列应具有自己的处理周期。队列的特定周期应是 **[DdsGeneral](#922-ddsgeneral).DdsMainRxFunctionPeriod** 的整数倍。

队列处理的顺序应取决于所配置的算法：

* **FIFO**：应先处理队列中最早接收到的接收方向的下层 **PDU**
* **LIFO**：应先处理队列中最晚接收到的接收方向的下层 **PDU**
* **VENDOR_SPECIFIC**：处理顺序未做规定

##### 6.2.1.6. 接收需求

由以太网接口接收到的每个接收方向的下层 **PDU**，都通过 **SoAd** 交给 **PDU** 路由器。**PDU** 路由器通过调用 [**Dds_RxIndication**](#741-dds_rxindication) 回调将这些 **PDU** 路由到 **Dds** 接收接口。

关于 [**Dds_RxIndication**](#741-dds_rxindication) **API** 的特定需求，请参见 [7.4.1](#741-dds_rxindication) 节。

与发送类似，**DDSI-RTPS** [\[8\]](#ref-8) 在接收 **RTPS** 消息时也同时支持 **UDP** 单播和 **UDP** 多播。二者同样并不互斥：根据系统的通信设计约束（网络架构、性能、功能安全、信息安全等），在同一个域中可以只使用其中之一，也可以同时使用二者。

为支持单播和多播地址，应正确配置 **SoAd**。

在配置校验期间，如果某个 [**DdsRtpsDataRxPdu**](#9233111-ddsrtpsdatarxpdu) 或 [**DdsRtpsDpDataRxPdu**](#9233122-ddsrtpsdpdatarxpdu) 属于配置了多播 **SoAdSocketRemoteIpAddress** 的 **SoAdSocketConnection**，则应抛出校验错误。

在配置校验期间，如果某个 [**DdsRtpsMulticastDataRxPdu**](#92342-ddsrtpsmulticastdatarxpdu) 或 [**DdsRtpsDpMulticastDataRxPdu**](#92352-ddsrtpsdpmulticastdatarxpdu) 属于配置了单播 **SoAdSocketRemoteIpAddress** 的 **SoAdSocketConnection**，则应抛出校验错误。

**Dds** 应确保 [**DdsRtpsDataRxPdu**](#9233111-ddsrtpsdatarxpdu) 所携带的 **MetaData** 在对应的 [**DdsAppDataRxPdu**](#923121-ddsappdatarxpdu) 中保持不变。

在“全动态”或“部分动态”场景中，**Dds** 应使用 [**DdsRtpsDpDataRxPdu**](#9233122-ddsrtpsdpdatarxpdu) 或 [**DdsRtpsDpMulticastDataRxPdu**](#92352-ddsrtpsdpmulticastdatarxpdu) 两种 **PDU** 中至少一种用于发现接收目的。

##### 6.2.1.7. 时序需求

如有需要，**DDS** 中间件应通过调用 **StbM_GetCurrentTime** **API** 来获取时间戳。**Dds** 模块应使用所配置的时基引用（参见 **[DdsGeneral](#922-ddsgeneral).DdsSynchronizedTimeBaseRef**）调用 **StbM_GetCurrentTime**，以获取 **RTPS** 报文所需的时间戳。

**RTPS** 报文所需的时间戳应由 **StbM_GetCurrentTime** 这一 **StbM** **API** 提供。**Dds** 模块应使用所配置的时基引用（参见 **[DdsGeneral](#922-ddsgeneral).DdsSynchronizedTimeBaseRef**）调用 **StbM_GetCurrentTime**，以获取 **RTPS** 报文所需的时间戳。

注意：**AUTOSAR Dds** 模块不负责为接收或发送的 **PDU** 打时间戳，该职责属于 **DDS** 中间件。

##### 6.2.1.8. 面向服务的架构需求

如果某个 [**DdsDataWriter**](#9233171-ddsdatawriter) 被以下 **ECUC** 参数之一引用：

* [DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataWriterRef
* [DdsServiceFieldsFieldServerGetter](#923311142-ddsservicefieldsfieldservergetter).DdsDataWriterRef
* [DdsServiceFieldsFieldServerSetter](#923311143-ddsservicefieldsfieldserversetter).DdsDataWriterRef
* [DdsServiceFieldsFieldClientGetter](#923311222-ddsservicefieldsfieldclientgetter).DdsDataWriterRef
* [DdsServiceFieldsFieldClientSetter](#923311223-ddsservicefieldsfieldclientsetter).DdsDataWriterRef
* [DdsServiceFieldsFieldNotifierSender](#923311141-ddsservicefieldsfieldnotifiersender).DdsDataWriterRef
* [DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod).DdsDataWriterRef
* [DdsServiceEventSender](#92331111-ddsserviceeventsender).DdsDataWriterRef

则 **[DdsDataWriter](#9233171-ddsdatawriter).DdsDataWriterAppTxPduRef** 的多重性上限应为 1。

如果某个 [**DdsDataReader**](#9233181-ddsdatareader) 被以下 **ECUC** 参数之一引用：

* [DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataReaderRef
* [DdsServiceFieldsFieldServerGetter](#923311142-ddsservicefieldsfieldservergetter).DdsDataReaderRef
* [DdsServiceFieldsFieldServerSetter](#923311143-ddsservicefieldsfieldserversetter).DdsDataReaderRef
* [DdsServiceFieldsFieldClientGetter](#923311222-ddsservicefieldsfieldclientgetter).DdsDataReaderRef
* [DdsServiceFieldsFieldClientSetter](#923311223-ddsservicefieldsfieldclientsetter).DdsDataReaderRef
* [DdsServiceFieldsFieldNotifierReceiver](#923311221-ddsservicefieldsfieldnotifierreceiver).DdsDataReaderRef
* [DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod).DdsDataReaderRef
* [DdsServiceEventReceiver](#92331121-ddsserviceeventreceiver).DdsDataReaderRef

则 **[DdsDataReader](#9233181-ddsdatareader).DdsDataReaderAppRxPduRef** 的多重性上限应为 1。

###### 6.2.1.8.1. 双向服务接口元素通用需求

由以下之一引用的特定 [**DdsAppDataRxPdu**](#923121-ddsappdatarxpdu) 的格式应按 [CP_SWS_DdsXf_00143]、[CP_SWS_DdsXf_00169] 定义：

* [DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataReaderRef
* [DdsServiceFieldsFieldServerGetter](#923311142-ddsservicefieldsfieldservergetter).DdsDataReaderRef
* [DdsServiceFieldsFieldServerSetter](#923311143-ddsservicefieldsfieldserversetter).DdsDataReaderRef
* [DdsServiceFieldsFieldClientGetter](#923311222-ddsservicefieldsfieldclientgetter).DdsDataReaderRef
* [DdsServiceFieldsFieldClientSetter](#923311223-ddsservicefieldsfieldclientsetter).DdsDataReaderRef

注意：[CP_SWS_Dds_00921] 的原因在于，**Dds** 产生的接收 **PDU** 理应预期由 **DDS Transformer** 处理，而后者期望定义良好的布局。反之，当 **DDS Transformer** 必须生成用于发送的 **PDU** 时，**Dds** 假定其按相同布局构建（参见第 [6.1.2.2](#6122-双向服务接口元素) 章）。

给定由 **[DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataWriterRef**、**[DdsServiceFieldsFieldServerGetter](#923311142-ddsservicefieldsfieldservergetter).DdsDataWriterRef**、**[DdsServiceFieldsFieldServerSetter](#923311143-ddsservicefieldsfieldserversetter).DdsDataWriterRef** 之一引用的特定 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu)，从 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 获取的 requestId 应按如下方式映射：

* ReplyHeader.relatedRequestId.writer_guid.entityKey = requestId.clientId
* ReplyHeader.sequenceCounter = requestId.sequenceCounter

**ReplyHeader** 是 [14，DDS-RPC 规范第 7.5.1.1.1 节] 中定义的标准 Reply Header。

给定由 **[DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataWriterRef**、**[DdsServiceFieldsFieldClientGetter](#923311222-ddsservicefieldsfieldclientgetter).DdsDataWriterRef**、**[DdsServiceFieldsFieldClientSetter](#923311223-ddsservicefieldsfieldclientsetter).DdsDataWriterRef** 之一引用的特定 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu)，从 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 获取的 requestId 应按如下方式映射：

* RequestHeader.requestId.writer_guid.entityKey = requestId.clientId
* RequestHeader.sequenceCounter = requestId.sequenceCounter

**RequestHeader** 是 [14，DDS-RPC 规范第 7.5.1.1.1 节] 中定义的标准 Request Header。

给定由 **[DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataReaderRef**、**[DdsServiceFieldsFieldServerGetter](#923311142-ddsservicefieldsfieldservergetter).DdsDataReaderRef**、**[DdsServiceFieldsFieldServerSetter](#923311143-ddsservicefieldsfieldserversetter).DdsDataReaderRef** 之一引用的特定 [**DdsAppDataRxPdu**](#923121-ddsappdatarxpdu)，requestId 应按如下方式获取：

* requestId.clientId = RequestHeader.requestId.writer_guid.entityKey
* requestId.sequenceCounter = RequestHeader.sequenceCounter

**RequestHeader** 是 [14，DDS-RPC 规范第 7.5.1.1.1 节] 中定义的标准 Request Header。

给定由 **[DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataReaderRef**、**[DdsServiceFieldsFieldClientGetter](#923311222-ddsservicefieldsfieldclientgetter).DdsDataReaderRef**、**[DdsServiceFieldsFieldClientSetter](#923311223-ddsservicefieldsfieldclientsetter).DdsDataReaderRef** 之一引用的特定 [**DdsAppDataRxPdu**](#923121-ddsappdatarxpdu)，requestId 应按如下方式获取：

* requestId.clientId = ReplyHeader.relatedRequestId.writer_guid.entityKey
* requestId.sequenceCounter = ReplyHeader.sequenceCounter

**ReplyHeader** 是 [14，DDS-RPC 规范第 7.5.1.1.1 节] 中定义的标准 Reply Header。

根据 **DDS-RPC** [\[14\]](#ref-14) 规范，应用服务器生成的返回码（以下称为 **returnValue**）应基于定义其结构和语义的相应 [14，DDS-RPC IDL 模板] 映射到发送给客户端的回复消息中。由于该错误码表示为枚举类型，且 **returnValue** 字段的值因具体应用而异，当前规范未就此映射建立任何通用规则。

本文件仅规定返回码的精确映射，以确保与符合 **AUTOSAR** 自适应平台规范的接口完全兼容（参见 [CP_SWS_Dds_00930]、[CP_SWS_Dds_00931]）。

如果由 **[DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataWriterRef**、**[DdsServiceFieldsFieldServerGetter](#923311142-ddsservicefieldsfieldservergetter).DdsDataWriterRef**、**[DdsServiceFieldsFieldServerSetter](#923311143-ddsservicefieldsfieldserversetter).DdsDataWriterRef** 之一引用的特定 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 按 [CP_SWS_DdsXf_00143]、[CP_SWS_DdsXf_00169] 定义，则 **returnValue** 应映射到按 [FO_PRS_DDS_00303] 定义的 **ErrorCode** 字段。

如果由 **[DdsServiceMethodsRequestReplyMethod](#92331112-ddsservicemethodsrequestreplymethod).DdsDataReaderRef**、**[DdsServiceFieldsFieldClientGetter](#923311222-ddsservicefieldsfieldclientgetter).DdsDataReaderRef**、**[DdsServiceFieldsFieldClientSetter](#923311223-ddsservicefieldsfieldclientsetter).DdsDataReaderRef** 之一引用的特定 [**DdsAppDataRxPdu**](#923121-ddsappdatarxpdu) 按 [CP_SWS_Dds_00921] 定义，则 **returnValue** 应由按 [FO_PRS_DDS_00303] 定义的 **ErrorCode** 字段复制。

###### 6.2.1.8.2. 单向服务接口元素通用需求

如果某个 [**DdsRtpsDataTxPdu**](#9233112-ddsrtpsdatatxpdu) 满足以下条件：

* 它引用配置了 **SOCKET_CONNECTION_ID_16** 类型 **MetaDataItem** 的全局 **PDU** 结构
* 它是对以下之一所引用的某个 [**DdsAppDataTxPdu**](#923111-ddsappdatatxpdu) 进行处理的结果：
* -[DdsServiceEventSender](#92331111-ddsserviceeventsender).DdsDataWriterRef
* -客户端侧的 [DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod).DdsDataWriterRef
* -[DdsServiceFieldsFieldNotifierSender](#923311141-ddsservicefieldsfieldnotifiersender).DdsDataWriterRef

则 **Dds** 应使用 **PduInfoType.MetaDataPtr** 提供套接字连接标识符（**SoConId**），该连接适合到达所需的远程 **Domain Participant**。

注意：**MetaData** 定义于 [\[21, AUTOSAR_TPS_ECUConfiguration\]](#ref-21)。

###### 6.2.1.8.3. 事件

通过由 [**DdsServiceEventSender**](#92331111-ddsserviceeventsender) 引用的 [**DdsDataWriter**](#9233171-ddsdatawriter) 所引用的 [**DdsTopic**](#923319-ddstopic) 发送 **Event** 样本，应按照 [\[15\]](#ref-15) 的 [FO_PRS_DDS_00100]、[FO_PRS_DDS_00101] 与 [FO_PRS_DDS_00102] 实现。

通过由 [**DdsServiceEventReceiver**](#92331121-ddsserviceeventreceiver) 引用的 [**DdsDataReader**](#9233181-ddsdatareader) 所引用的 [**DdsTopic**](#923319-ddstopic) 接收 **Event** 样本，应按照 [\[15\]](#ref-15) 的 [FO_PRS_DDS_00100]、[FO_PRS_DDS_00101]、[FO_PRS_DDS_00103]、[FO_PRS_DDS_00104] 与 [FO_PRS_DDS_00108] 实现。

###### 6.2.1.8.4. 方法

###### 6.2.1.8.4.1. 请求和响应方法

在某个 [**DdsConsumedServiceInstance**](#9233112-ddsconsumedserviceinstance) 中，通过 [**DdsDataWriter**](#9233171-ddsdatawriter) 或 [**DdsDataReader**](#9233181-ddsdatareader) 所引用的 [**DdsTopic**](#923319-ddstopic) 调用由 [**DdsServiceMethodsRequestReplyMethod**](#92331112-ddsservicemethodsrequestreplymethod) 定义的方法，应按照 [\[15\]](#ref-15) 的 [FO_PRS_DDS_00300]、[FO_PRS_DDS_00301]、[FO_PRS_DDS_00302]、[FO_PRS_DDS_00303]、[FO_PRS_DDS_00304]、[FO_PRS_DDS_00305]、[FO_PRS_DDS_00308] 与 [FO_PRS_DDS_00309] 实现。

由 [**DdsDataReader**](#9233181-ddsdatareader) 与 [**DdsDataWriter**](#9233171-ddsdatawriter) 所引用的 [**DdsTopic**](#923319-ddstopic) 所引用的 **DdsTopicImplementationType** 应被忽略。

在某个 [**DdsProvidedServiceInstance**](#9233111-ddsprovidedserviceinstance) 中，通过 [**DdsDataWriter**](#9233171-ddsdatawriter) 或 [**DdsDataReader**](#9233181-ddsdatareader) 所引用的 [**DdsTopic**](#923319-ddstopic) 分派由 [**DdsServiceMethodsRequestReplyMethod**](#92331112-ddsservicemethodsrequestreplymethod) 定义的方法，应按照 [\[15\]](#ref-15) 的 [FO_PRS_DDS_00300]、[FO_PRS_DDS_00301]、[FO_PRS_DDS_00302]、[FO_PRS_DDS_00303]、[FO_PRS_DDS_00306]、[FO_PRS_DDS_00307]、[FO_PRS_DDS_00309]、[FO_PRS_DDS_00312] 与 [FO_PRS_DDS_00313] 实现。

由 [**DdsDataReader**](#9233181-ddsdatareader) 与 [**DdsDataWriter**](#9233171-ddsdatawriter) 所引用的 [**DdsTopic**](#923319-ddstopic) 所引用的 **DdsTopicImplementationType** 应被忽略。

###### 6.2.1.8.4.2. 带参数的 Fire and Forget 方法

定义为 [**DdsServiceMethodsFireAndForgetMethod**](#92331113-ddsservicemethodsfireandforgetmethod) 且带参数（即在 [SenderReceiverInterface](#1011-senderreceiverinterface) 内引用 VARIABLE-DATAPROTOTYPE）的“Fire and Forget”或“无响应”方法，应按照 [CP_SWS_Dds_00905] 与 [CP_SWS_Dds_00906] 中描述的规则处理，排除与该方法的回复的准备、发送、接收和处理相关的所有机制。

###### 6.2.1.8.4.3. 不带参数的 Fire and Forget 方法

定义为 [**DdsServiceMethodsFireAndForgetMethod**](#92331113-ddsservicemethodsfireandforgetmethod) 且不带参数（即在 [TriggerInterface](#1015-triggerinterface) 内引用 TRIGGER）的“Fire and Forget”或“无响应”方法，应按照 [CP_SWS_Dds_00905] 与 [CP_SWS_Dds_00906] 中描述的规则处理，排除与该方法的回复的准备、发送、接收和处理相关的所有机制。

如果定义了 **[DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod).DdsDataElementRef**，则不得定义 **[DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod).DdsTriggerRef**。

如果定义了 **[DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod).DdsTriggerRef**，则不得定义 **[DdsServiceMethodsFireAndForgetMethod](#92331113-ddsservicemethodsfireandforgetmethod).DdsDataElementRef**。

###### 6.2.1.8.5. 字段

###### 6.2.1.8.5.1. 通知器

通过由 [**DdsServiceFieldsFieldNotifierSender**](#923311141-ddsservicefieldsfieldnotifiersender) 引用的 [**DdsDataWriter**](#9233171-ddsdatawriter) 所引用的 [**DdsTopic**](#923319-ddstopic) 发送 **Field Notifier** 样本，应按照 [\[15\]](#ref-15) 的 [FO_PRS_DDS_00400]、[FO_PRS_DDS_00401] 与 [FO_PRS_DDS_00402] 实现。

通过由 [**DdsServiceFieldsFieldNotifierReceiver**](#923311221-ddsservicefieldsfieldnotifierreceiver) 引用的 [**DdsDataReader**](#9233181-ddsdatareader) 所引用的 [**DdsTopic**](#923319-ddstopic) 接收 **Field Notifier** 样本，应按照 [\[15\]](#ref-15) 的 [FO_PRS_DDS_00400]、[FO_PRS_DDS_00401]、[FO_PRS_DDS_00403] 与 [FO_PRS_DDS_00404] 实现。

###### 6.2.1.8.5.2. Getter 和 Setter

在某个 [**DdsConsumedServiceInstance**](#9233112-ddsconsumedserviceinstance) 中，通过由 [**DdsServiceFieldsFieldClientGetter**](#923311222-ddsservicefieldsfieldclientgetter) 或 [**DdsServiceFieldsFieldClientSetter**](#923311223-ddsservicefieldsfieldclientsetter) 引用的 [**DdsDataWriter**](#9233171-ddsdatawriter) 或 [**DdsDataReader**](#9233181-ddsdatareader) 所引用的 [**DdsTopic**](#923319-ddstopic) 调用 **Field Get/Set** 方法，应按照 [\[15\]](#ref-15) 的 [FO_PRS_DDS_00407]、[FO_PRS_DDS_00408]、[FO_PRS_DDS_00409]、[FO_PRS_DDS_00410]、[FO_PRS_DDS_00411]、[FO_PRS_DDS_00414] 与 [FO_PRS_DDS_00415] 实现。

由 [**DdsDataReader**](#9233181-ddsdatareader) 与 [**DdsDataWriter**](#9233171-ddsdatawriter) 所引用的 [**DdsTopic**](#923319-ddstopic) 所引用的 **DdsTopicImplementationType** 应被忽略。

在某个 [**DdsProvidedServiceInstance**](#9233111-ddsprovidedserviceinstance) 中，通过由 [**DdsServiceFieldsFieldClientGetter**](#923311222-ddsservicefieldsfieldclientgetter) 或 [**DdsServiceFieldsFieldClientSetter**](#923311223-ddsservicefieldsfieldclientsetter) 引用的 [**DdsDataWriter**](#9233171-ddsdatawriter) 或 [**DdsDataReader**](#9233181-ddsdatareader) 所引用的 [**DdsTopic**](#923319-ddstopic) 分派 **Field Get/Set** 方法，应按照 [\[15\]](#ref-15) 的 [FO_PRS_DDS_00407]、[FO_PRS_DDS_00408]、[FO_PRS_DDS_00409]、[FO_PRS_DDS_00412]、[FO_PRS_DDS_00413]、[FO_PRS_DDS_00415]、[FO_PRS_DDS_00418] 与 [FO_PRS_DDS_00419] 实现。

由 [**DdsDataReader**](#9233181-ddsdatareader) 与 [**DdsDataWriter**](#9233171-ddsdatawriter) 所引用的 [**DdsTopic**](#923319-ddstopic) 所引用的 **DdsTopicImplementationType** 应被忽略。

##### 6.2.1.9. 动态发现需求

协议支持的需求如下。

如果某个 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 的 [**DdsRemoteDomainParticipantCollection**](#9233110-ddsremotedomainparticipantcollection) 中未定义任何 **[DdsRemoteDomainParticipantCollection](#9233110-ddsremotedomainparticipantcollection).[DdsRemoteDomainParticipant](#92331101-ddsremotedomainparticipant)**，则应根据 [\[8\]](#ref-8) 的 DDS-RTPS 第 8.5 章采用 **SPDP**。

如果某个 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 的 [**DdsRemoteDomainParticipantCollection**](#9233110-ddsremotedomainparticipantcollection) 中定义了 **[DdsRemoteDomainParticipantCollection](#9233110-ddsremotedomainparticipantcollection).[DdsRemoteDomainParticipant](#92331101-ddsremotedomainparticipant)**，且未定义 **[DdsRemoteDomainParticipant](#92331101-ddsremotedomainparticipant).[DdsRemoteDataReader](#923311012-ddsremotedatareader)** 或 **[DdsRemoteDomainParticipant](#92331101-ddsremotedomainparticipant).[DdsRemoteDataWriter](#923311011-ddsremotedatawriter)**，则应根据 [\[8\]](#ref-8) 的 DDS-RTPS 第 8.5 章采用 **SEDP**。

如果 **[DdsConsumedServiceInstance](#9233112-ddsconsumedserviceinstance).DdsRequiredServiceInstanceId** 设置为 **ANY**，则 **Dds** 模块应根据 [\[18\]](#ref-18) 的 FO-PRS-DDSServiceDiscoveryProtocol 采用动态服务实例发现（**Dynamic Service Instance Discovery**）。

如果 [**DdsRtpsDpDataTxPdu**](#9233121-ddsrtpsdpdatatxpdu) 或 [**DdsRtpsDpMulticastDataTxPdu**](#92351-ddsrtpsdpmulticastdatatxpdu) 之一的发送失败，**Dds** 应继续重传该 **PDU**，直至成功完成。

对于每个 [**DdsDomainParticipant**](#92331-ddsdomainparticipant)，**Dds** 应可选地通过以下方式访问通用连接：

* **[DdsRtpsDataTxPdu](#9233112-ddsrtpsdatatxpdu).DdsSoAdSocketConnectionRef**，用于单播流量
* **[DdsRtpsMulticastDataTxPdu](#92341-ddsrtpsmulticastdatatxpdu).DdsSoAdSocketConnectionRef**，用于多播流量
* **[DdsRtpsDpDataTxPdu](#9233121-ddsrtpsdpdatatxpdu).DdsSoAdSocketConnectionRef**，用于单播发现流量
* **[DdsRtpsDpMulticastDataTxPdu](#92351-ddsrtpsdpmulticastdatatxpdu).DdsSoAdSocketConnectionRef**，用于多播发现流量

当发现远程参与者时，**Dds** 应在 **SoAdConnection** 内配置向这些参与者发送消息所需的 &lt;IP 地址, 端口&gt; 对。

当远程参与者被移除时，**Dds** 应将配置了向这些参与者发送消息所需 &lt;IP 地址, 端口&gt; 对的 **SoAdConnection** 标记为未使用。

为满足 [CP_SWS_Dds_01013]，**Dds** 应使用以下 **API** 之一：**SoAd_SetUniqueRemoteAddr**（参见 [\[5\]](#ref-5) 第 8.3.4.15 节）、**SoAd_SetRemoteAddr**（参见 [\[5\]](#ref-5) 第 8.3.4.14 节）。

为满足 [CP_SWS_Dds_01014]，**Dds** 应使用以下 **API** 之一：**SoAd_ReleaseRemoteAddr**（参见 [\[5\]](#ref-5) 第 8.3.4.15 节）。

#### 6.2.2. 信息安全需求

为与其他 **DDS** 系统兼容并互通，**Dds** 模块应通过使用 **DDS** 安全规范 [\[16\]](#ref-16) 来实现安全机制。

**Dds** 模块应通过在待发送消息中添加消息认证码（**MAC**），保证 **DomainParticipant** 级别的数据完整性和消息认证；该 **MAC** 使用对称密钥算法计算。所得消息仍应符合 **DDSI-RTPS**。

**Dds** 应为每个 **DomainParticipant** 配置对所需每个 **CSM** 作业的引用：一个用于计算 **MAC** 的作业（**DdsDomainParticipantCsmAuthenticateJob**），以及一个用于校验所接收消息 **MAC** 的作业（**DdsDomainParticipantCsmVerifyJob**）。关于配置细节，请参见 [**DdsDomainParticipantCryptoInfo**](#923314-ddsdomainparticipantcryptoinfo)。在发送侧，**Dds** 应将 **DdsDomainParticipantCsmAuthenticateJob** 计算所得的 **MAC** 添加到该 **DomainParticipant** 的每条消息中。在接收侧，**Dds** 应校验 **DdsDomainParticipantCsmVerifyJob** 的结果。

**CSM** 作业 **DdsDomainParticipantCsmAuthenticateJob** 应配置为调用 **Csm_MacGenerate**，而 **DdsDomainParticipantCsmVerifyJob** 应配置为调用 **Csm_MacVerify**。

如果同一个 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 相关的 **DdsDomainParticipantCsmAuthenticateJob**/**DdsDomainParticipantCsmVerifyJob** 链接的 **CSM** 作业未分别配置 **Csm_MacGenerate** 和 **Csm_MacVerify**，则 **Dds** 配置校验应失败。

关于配置细节，请参见 [**DdsDomainParticipantCryptoInfo**](#923314-ddsdomainparticipantcryptoinfo)。

与单个 **DomainParticipant** 相关的每一对 **CSM** 认证/校验作业，都应使用相同的密钥（仅支持对称密钥算法）。对于每个 **DomainParticipant**，所使用的 **CSM** 作业应配置相同的密钥。

如果同一个 [**DdsDomainParticipant**](#92331-ddsdomainparticipant) 相关的 **DdsDomainParticipantCsmAuthenticateJob**/**DdsDomainParticipantCsmVerifyJob** 链接的 **CSM** 作业未配置相同的密钥，则 **Dds** 配置校验应失败。

关于配置细节，请参见 [**DdsDomainParticipantCryptoInfo**](#923314-ddsdomainparticipantcryptoinfo)。

如果 **MAC** 计算失败（例如 **Csm_MacGenerate()** 或 **Csm_MacVerify()** 返回任何错误），则 **Dds** 模块应使用运行时错误码 [**DDS_E_CSM_LIBRARY_ERROR**](#632-运行时错误) 调用 **Det_ReportRuntimeError()** **API**，并丢弃待发送的消息。

在这种情况下，发送期间 **Dds** 应以 result = **E_NOT_OK** 调用 **PduR_DdsTxConfirmation** 函数。

在接收侧，如果 **MAC** 校验失败，则 **Dds** 模块应使用运行时错误码 [**DDS_E_CSM_CHECK_FAILED**](#632-运行时错误) 调用 **Det_ReportRuntimeError()** **API**，并丢弃该消息。

#### 6.2.3. 功能安全需求

**Dds** 模块应使用带计数器的子消息（例如 **AckNack**、**Data**、**DataFrag** 等），以保证针对信息重复或插入故障的安全机制。在接收侧，如果收到计数器重复的消息，**Dds** 模块应丢弃该消息，并使用运行时错误码 [**DDS_E_SAMPLE_REJECTED**](#632-运行时错误) 调用 **Det_ReportRuntimeError()** **API**。

**Dds** 模块应使用带计数器的子消息（例如 **AckNack**、**Data**、**DataFrag** 等），以保证针对信息丢失或顺序错误故障的安全机制。在接收侧，如果收到计数器不连续的消息，**Dds** 模块应丢弃该消息，并使用运行时错误码 [**DDS_E_SAMPLE_LOST**](#632-运行时错误) 调用 **Det_ReportRuntimeError()** **API**。

**Dds** 模块应使用能够监控超时的 **QoS**（例如 **DEADLINE**、**LATENCY_BUDGET**、**LIFESPAN** 和 **TIME_BASED_FILTER**，分别参见 [**DdsDeadline**](#92367-ddsdeadline)、[**DdsLatencyBudget**](#92368-ddslatencybudget)、[**DdsLifespan**](#923616-ddslifespan) 和 [**DdsTimeBasedFilter**](#923612-ddstimebasedfilter)），以保证针对信息延迟故障的安全机制（关于这些 **QoS** 策略的详细信息请参见 [\[2\]](#ref-2)）。

在发送侧，如果某项时序约束未被满足，则 **Dds** 模块应丢弃该消息，并使用运行时错误码 [**DDS_E_SENDER_TIMING_MISSED**](#632-运行时错误) 调用 **Det_ReportRuntimeError()** **API**。

在接收侧，如果某项时序约束未被满足，则 **Dds** 模块应丢弃该消息，并使用运行时错误码 [**DDS_E_RECEIVER_TIMING_MISSED**](#632-运行时错误) 调用 **Det_ReportRuntimeError()** **API**。

**Dds** 模块应使用 **CRC** 校验来保证针对信息损坏故障的安全机制。

在接收侧，如果 **CRC** 校验失败，则 **Dds** 模块应使用运行时错误码 [**DDS_E_CRC_CHECK_FAILED**](#632-运行时错误) 调用 **Det_ReportRuntimeError()** **API**，并丢弃该消息。

### 6.3. 错误分类

文档 "基础软件模块通用规范" [\[4\]](#ref-4) 第 7.2 章 "错误处理" 详细描述了基础软件的错误处理。首先，它构成了一个由 **BSW** 模块中可能出现的五种错误类型组成的分类方案。

在此基础上，以下各小节按各自的错误类型规定了具体的错误。

#### 6.3.1. 开发错误

| 错误类型 | 相关错误码 | 错误值 |
| --- | --- | --- |
| 模块未初始化 | DDS_E_UNINIT | 0x00 |
| 作为参数传入了空指针 | DDS_E_PARAM_POINTER | 0x02 |
| 无效的上层 **PduId** | DDS_E_U_PDUID_INVALID | 0x03 |
| 无效的下层 **PduId** | DDS_E_L_PDUID_INVALID | 0x04 |

#### 6.3.2. 运行时错误

| 错误类型 | 相关错误码 | 错误值 |
| --- | --- | --- |
| 上层模块请求被拒绝 | DDS_E_U_PDUID_REJECTED | 0x10 |
| 下层模块通知被忽略 | DDS_E_L_PDUID_IGNORED | 0x11 |
| **CSM** 库错误 | DDS_E_CSM_LIBRARY_ERROR | 0x30 |
| **CSM** 校验错误 | DDS_E_CSM_CHECK_FAILED | 0x40 |
| **CRC** 校验失败 | DDS_E_CRC_CHECK_FAILED | 0x41 |
| 样本被拒绝 | DDS_E_SAMPLE_REJECTED | 0x42 |
| 样本丢失 | DDS_E_SAMPLE_LOST | 0x43 |
| 接收侧未满足时序约束 | DDS_E_RECEIVER_TIMING_MISSED | 0x44 |
| 发送侧未满足时序约束 | DDS_E_SENDER_TIMING_MISSED | 0x45 |
| 内部错误 | DDS_INTERNAL_ERROR | 0x46 |

#### 6.3.3. 生产错误

无生产错误。

#### 6.3.4. 扩展生产错误

无扩展生产错误。

## 7. API规范

### 7.1. 导入的类型

本章列出从以下文件中包含的全部类型。

| 模块 | 头文件 | 导入的类型 |
| --- | --- | --- |
| ComStack_Types | ComStack_Types.h | PduIdType |
| ComStack_Types | ComStack_Types.h | PduInfoType |
| ComStack_Types | ComStack_Types.h | PduLengthType |
| Csm | Rte_Csm_Type.h | Crypto_OperationModeType |
| Csm | Rte_Csm_Type.h | Crypto_VerifyResultType |
| SoAd | SoAd.h | SoAd_SoConIdType |
| StbM | Rte_StbM_Type.h | StbM_SynchronizedTimeBaseType |
| StbM | Rte_StbM_Type.h | StbM_TimeBaseStatusType |
| StbM | Rte_StbM_Type.h | StbM_TimeStampType |
| StbM | Rte_StbM_Type.h | StbM_TimeTupleType |
| StbM | Rte_StbM_Type.h | StbM_UserDataType |
| StbM | StbM.h | StbM_VirtualLocalTimeType |
| Std | Std_Types.h | Std_ReturnType |
| Std | Std_Types.h | Std_VersionInfoType |
| TcpIp | TcpIp.h | TcpIp_DomainType |
| TcpIp | TcpIp.h | TcpIp_SockAddrType |

### 7.2. 类型定义

#### 7.2.1. Dds_ConfigType

**说明**: 包含 **Dds** 初始化数据的数据结构。种类为结构体，元素为实现特定。该数据结构的内容是实现特定的。可通过**Dds.h**获得。

### 7.3. 函数定义

以下为提供给上层模块的函数列表。

#### 7.3.1. Dds_Init

**说明**: 初始化 **AUTOSAR Dds** 层的接口和变量。服务 ID 0x00。本服务为同步调用，不可重入。参数 Dds_ConfigPtr（in）：指向所选配置结构的指针。该服务无返回值。可通过**Dds.h**获得。

```C
void Dds_Init ( const Dds_ConfigType* Dds_ConfigPtr )
```

函数 **Dds_Init** 应根据配置初始化所有模块相关的变量和常量。

函数 **Dds_Init** 应将所有实体初始化为 "**enabled**" 状态。

函数 **Dds_Init** 应清空所有内部队列。

#### 7.3.2. Dds_GetVersionInfo

**说明**: 返回本模块的版本信息。服务 ID 0x01。本服务为同步调用，可重入。参数 versioninfo（out）：指向用于存放本模块版本信息的位置的指针。该服务无返回值。可通过**Dds.h**获得。

```C
void Dds_GetVersionInfo ( Std_VersionInfoType* versioninfo )
```

如果 **Dds** 模块的开发错误检测已启用，则函数 **Dds_GetVersionInfo** 应检查参数 **versioninfo** 是否为 **NULL_PTR**。如果 **versioninfo** 为空指针，则函数 **Dds_GetVersionInfo** 应报告开发错误 [**DDS_E_PARAM_POINTER**](#631-开发错误)。

#### 7.3.3. Dds_Transmit

**说明**: 请求发送一条消息。服务 ID 0x02。本服务为同步调用，对于不同的 **PduId** 可重入，对于同一 **PduId** 不可重入。参数 TxPduId（in）：待发送 **PDU** 的标识。参数 PduInfoPtr（in）：**PDU** 数据的长度与指针，以及元数据的指针。返回值 [Std_ReturnType](#71-导入的类型)：**E_OK** 表示发送请求已被接受；**E_NOT_OK** 表示发送请求未被接受。可通过**Dds.h**获得。

```C
Std_ReturnType Dds_Transmit ( PduIdType TxPduId, const PduInfoType* PduInfoPtr )
```

如果开发错误检测已启用，且函数调用因以下原因失败，则函数 **Dds_Transmit** 应调用 **Det_ReportError**：

- **Dds** 模块未初始化（[**DDS_E_UNINIT**](#631-开发错误)）
- PduInfoPtr 等于 **NULL_PTR**（[**DDS_E_PARAM_POINTER**](#631-开发错误)）
- 上层 **TxPduId** 无效（[**DDS_E_U_PDUID_INVALID**](#631-开发错误)）

如果上层模块的发送请求无法被接受，或相应的发送队列已满，则 **Dds_Transmit** 应使用运行时错误码 [**DDS_E_U_PDUID_REJECTED**](#632-运行时错误) 调用 **Det_ReportRuntimeError**，然后返回 **E_NOT_OK**。

如果上层模块的发送请求可以被接受，则 **Dds_Transmit** 应将待发送的上层 **PDU** 存入相应的发送队列，更新指示新 **PDU** 存放位置的队列偏移量，并返回 **E_OK**。

### 7.4. 回调通知

以下为提供给其他模块的函数列表。

#### 7.4.1. Dds_RxIndication

**说明**: 指示从 **PDU** 路由器接口模块接收到一个 **PDU**。服务 ID 0x42。本服务为同步调用，对于不同的 **PduId** 可重入，对于同一 **PduId** 不可重入。参数 RxPduId（in）：所接收 **PDU** 的 ID。参数 PduInfoPtr（in）：包含所接收 **PDU** 的长度（**SduLength**）、指向包含该 **PDU** 的缓冲区指针（**SduDataPtr**），以及与该 **PDU** 相关的元数据。该服务无返回值。可通过**Dds.h**获得。

```C
void Dds_RxIndication ( PduIdType RxPduId, const PduInfoType* PduInfoPtr )
```

如果开发错误检测已启用，且函数调用因以下原因失败，则函数 **Dds_RxIndication** 应调用 **Det_ReportError**：

- **Dds** 模块未初始化（[**DDS_E_UNINIT**](#631-开发错误)）
- PduInfoPtr 等于 **NULL_PTR**（[**DDS_E_PARAM_POINTER**](#631-开发错误)）
- 下层 **RxPduId** 无效（[**DDS_E_L_PDUID_INVALID**](#631-开发错误)）

如果接收方向的下层 **PDU** 无法被接受，或相应的内部队列已满，则 **Dds_RxIndication** 应使用运行时错误码 [**DDS_E_L_PDUID_IGNORED**](#632-运行时错误) 调用 **Det_ReportRuntimeError**，然后返回。

如果接收方向的下层 **PDU** 可以被接受，则 **Dds_RxIndication** 应将此 **PDU** 存入相应的内部队列，然后返回。

#### 7.4.2. Dds_TxConfirmation

**说明**: **PDU** 路由器接口模块确认一个 **PDU** 的发送，或发送失败。服务 ID 0x40。本服务为同步调用，对于不同的 **PduId** 可重入，对于同一 **PduId** 不可重入。参数 TxPduId（in）：已发送 **PDU** 的 ID。参数 result（in）：**E_OK** 表示该 **PDU** 已发送；**E_NOT_OK** 表示该 **PDU** 发送失败。该服务无返回值。可通过**Dds.h**获得。

```C
void Dds_TxConfirmation ( PduIdType TxPduId, Std_ReturnType result )
```

如果开发错误检测已启用，且函数调用因以下原因失败，则函数 **Dds_TxConfirmation** 应调用 **Det_ReportError**：

- **Dds** 模块未初始化（[**DDS_E_UNINIT**](#631-开发错误)）
- 下层 **TxPduId** 无效（[**DDS_E_L_PDUID_INVALID**](#631-开发错误)）

**Dds_TxConfirmation** 应使用相同的输入参数调用 **PduR_DdsTxConfirmation**，然后返回。

#### 7.4.3. Dds_TriggerTransmit

**说明**: 在该 **API** 中，上层模块（被调用模块）应检查可用数据是否适合 **PduInfoPtr->SduLength** 所报告的缓冲区大小。如果适合，则应将其数据复制到 **PduInfoPtr->SduDataPtr** 提供的缓冲区中，并更新 **PduInfoPtr->SduLength** 中实际复制的数据长度。如果不适合，则应在不修改 **PduInfoPtr** 的情况下返回 **E_NOT_OK**。服务 ID 0x41。本服务为同步调用，对于不同的 **PduId** 可重入，对于同一 **PduId** 不可重入。参数 TxPduId（in）：请求发送的 **SDU** 的 ID。参数 PduInfoPtr（inout）：包含指向应复制 **SDU** 数据的缓冲区指针（**SduDataPtr**），以及以 **SduLength** 表示的可用缓冲区大小；返回时，服务将在 **SduLength** 中指示所复制 **SDU** 数据的长度。返回值 [Std_ReturnType](#71-导入的类型)：**E_OK** 表示 **SDU** 已复制，**SduLength** 指示所复制的字节数；**E_NOT_OK** 表示未复制任何 **SDU** 数据，此时不得使用 **PduInfoPtr**，因为它可能包含空指针或指向无效数据。可通过**Dds.h**获得。

```C
Std_ReturnType Dds_TriggerTransmit ( PduIdType TxPduId, PduInfoType* PduInfoPtr )
```

如果开发错误检测已启用，且函数调用因以下原因失败，则函数 **Dds_TriggerTransmit** 应调用 **Det_ReportError**：

- **Dds** 模块未初始化（[**DDS_E_UNINIT**](#631-开发错误)）
- PduInfoPtr 等于 **NULL_PTR**（[**DDS_E_PARAM_POINTER**](#631-开发错误)）
- 下层 **TxPduId** 无效（[**DDS_E_L_PDUID_INVALID**](#631-开发错误)）

在函数 **Dds_TriggerTransmit** 中，**Dds BSW** 应将其 **PDU** 发送缓冲区的内容复制到 **PduInfoPtr->SduDataPtr** 给定的 **PDU** 缓冲区，并相应地用所复制数据的长度更新 **PduInfoPtr->SduLength**。

如果针对同一 **PduId** 的另一个 **Dds_TriggerTransmit** 请求尚未完成，则函数 **Dds_TriggerTransmit** 应使用错误码 [**DDS_E_L_PDUID_IGNORED**](#632-运行时错误) 调用 **Det_ReportRuntimeError**。

**Dds** 配置的校验应考虑 **Com** 的配置。如果属于 **Dds** 的任何 I-PDU 具有非 **NULL** 值的 **Com_TxTriggerTransmit**，则校验应返回错误，该配置应被拒绝并视为无效。

### 7.5. 调度函数

以下函数由基础软件调度器直接调用。它们没有返回值，也没有参数。所有函数都应不可重入。

#### 7.5.1. Dds_MainFunction_Rx

**说明**: **Dds** 模块用于接收的调度函数。服务 ID 0x10。本服务由基础软件调度器直接调用，无参数、无返回值。可通过**SchM_Dds.h**获得。

```C
void Dds_MainFunction_Rx ( void )
```

如果在 **Dds_MainFunction_Rx** 的处理过程中发生任何错误或违例，则 **Dds_MainFunction_Rx** 应使用 **DDS_INTERNAL_ERROR** 错误码调用 **Det_ReportRuntimeError**，丢弃所接收数据并返回。

如果在 **Dds_MainFunction_Rx** 的处理过程中一切正常，则 **Dds_MainFunction_Rx** 应找到用于管理数据接收的相应读取器，并以得到的上层 **PDU** 作为输入参数调用 **PduR_DdsRxIndication**。

#### 7.5.2. Dds_MainFunction_Tx

在 **Dds_MainFunction_Tx** 函数中，应执行用于发送的全部 **DDS** 中间件处理。**DDS** 的内部处理不属于本规范的范畴：它是供应商特定的（只要实现符合 **DDS OMG** 规范 [\[2\]](#ref-2)）。以下小节给出用于规定 **AUTOSAR API** 的所需需求。

**说明**: **Dds** 模块用于发送的调度函数。服务 ID 0x11。本服务由基础软件调度器直接调用，无参数、无返回值。可通过**SchM_Dds.h**获得。

```C
void Dds_MainFunction_Tx ( void )
```

如果在 **Dds_MainFunction_Tx** 的处理过程中发生任何错误或违例，则 **Dds_MainFunction_Tx** 应使用 **DDS_INTERNAL_ERROR** 错误码调用 **Det_ReportRuntimeError**，应以 result = **E_NOT_OK** 调用 **PduR_DdsTxConfirmation**，丢弃所接收数据并返回。

如果在 **Dds_MainFunction_Tx** 的处理过程中一切正常，则 **Dds_MainFunction_Tx** 应找到用于管理数据发送的相应写入器，并以得到的下层 **PDU** 作为输入参数调用 **PduR_DdsTransmit**。

### 7.6. 期望接口

本章列出从其他模块所需的全部接口。

#### 7.6.1. 必需接口

| API 函数 | 头文件 | 描述 |
| --- | --- | --- |
| Det_ReportError | Det.h | 用于报告开发错误的服务。 |
| Det_ReportRuntimeError | Det.h | 用于报告运行时错误的服务。如果已配置回调（**callout**），则应调用该回调。 |
| PduR_DdsRxIndication | PduR_Dds.h | 指示从下层通信接口模块接收到一个 **PDU**。 |
| PduR_DdsTransmit | PduR_Dds.h | 请求发送一个 **PDU**。 |
| PduR_DdsTxConfirmation | PduR_Dds.h | 下层通信接口模块确认一个 **PDU** 的发送，或发送失败。 |

#### 7.6.2. 可选接口

| API 函数 | 头文件 | 描述 |
| --- | --- | --- |
| Crc_CalculateCRC32 | Crc.h | 该服务对长度为 **Crc_Length** 的数据字节计算 **CRC32**。 |
| Crc_CalculateCRC64 | Crc.h | 该服务对长度为 **Crc_Length** 的数据字节计算 **CRC64**，使用多项式 0x42F0E1EBA9EA3693。该 **CRC** 例程由 **E2E** 配置文件 7 使用。 |
| Csm_MacGenerate | Csm.h | 使用给定数据执行 **MAC** 生成，并将 **MAC** 存储到 **MAC** 指针所指向的内存位置。 |
| Csm_MacVerify | Csm.h | 通过比较以给定数据生成的 **MAC** 来校验给定的 **MAC**。 |
| SoAd_GetRemoteAddr | SoAd.h | 获取由 **SoConId** 指定的 **SoAd** 套接字连接实际使用的远程地址（IP 地址和端口）。 |
| SoAd_OpenSoCon | SoAd.h | 该服务打开由 **SoConId** 指定的套接字连接。 |
| SoAd_ReleaseRemoteAddr | SoAd.h | 通过该 **API** 服务，应释放（即恢复为配置的远程地址设置）指定套接字连接的远程地址（IP 地址和端口）。 |
| SoAd_SetRemoteAddr | SoAd.h | 通过该 **API** 服务，应设置指定套接字连接的远程地址（IP 地址和端口）。 |
| SoAd_SetUniqueRemoteAddr | SoAd.h | 该 **API** 服务应返回已设置指定远程地址（IP 地址和端口）的 **SoAdSocketConnectionGroup** 的套接字连接索引，或将该远程地址分配给同一 **SoAdSocketConnectionGroup** 中未使用的套接字连接。 |
| StbM_GetCurrentTime | StbM.h | 返回时间元组（本地时间、全局时间和时基状态）以及用户数据详情。注意：该 **API** 应在锁定中断/在独占区内调用，以避免中断（即避免函数返回时时间戳已过期的风险）。 |

## 8. 时序图

### 8.1. 发送

#### 8.1.1. Dds 消息发送

图 9.1：Dds 发送路径

![Figure9-1.png](Figure9-1.png)

#### 8.1.2. Dds 消息发送确认

图 9.2：Dds 发送确认路径

![Figure9-2.png](Figure9-2.png)

#### 8.1.3. Dds 消息触发发送

图 9.3：Dds 触发发送路径

![Figure9-3.png](Figure9-3.png)

### 8.2. 接收

#### 8.2.1. Dds 接收指示事件

图 9.4：Dds 接收路径

![Figure9-4.png](Figure9-4.png)

### 8.3. 发现

#### 8.3.1. 远程端点地址设置

图 9.5：远程 Participant 发现事件及随后的 IP 地址/端口设置

![Figure9-5.png](Figure9-5.png)

#### 8.3.2. 将 SoAdConnection 置为未使用

图 9.6：远程 Participant 发现事件移除及随后将相关连接置为未使用

![Figure9-6.png](Figure9-6.png)

## 9. 配置规范

本章总体上规定了配置参数及其向容器的聚簇方式。为便于理解，9.1 节描述了基础知识，并规定了参数规范所使用的模板（表格）。将其保留在规范中有助于保证可理解性。

9.2 节规定了 **Dds** 模块的结构（容器）及其参数。

9.3 节规定了 **Dds** 模块的发布信息。

配置规范的阅读方式、参数表的各列含义（**SWS** 条目、参数名称、父容器、描述、多重性、类型、取值范围、默认值、Post-Build 变体值、值配置类、作用域/依赖）以及 **ECUC** 参数的通用约定，请参见 [\[3, SWS BSW General\]](#ref-3) 第 10.1 章 "配置规范简介"。

### 9.1. 如何阅读本章

有关详细信息，请参见 [\[3, SWS BSW General\]](#ref-3) 第 10.1 章 "配置规范简介"。

### 9.2. 容器和配置参数

以下各小节汇总了全部配置参数。

#### 9.2.1. Dds

| SWS 条目 | [ECUC_Dds_00001] |
| --- | --- |
| 模块名称 | Dds |
| 描述 | **Dds** 模块的配置。 |
| Post-Build 变体支持 | true |
| 支持的配置变体 | VARIANT-POST-BUILD, VARIANT-PRE-COMPILE |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsConfig | 1 | 该容器包含 **AUTOSAR Dds** 模块的配置参数和子容器。 |
| DdsGeneral | 1 | 该容器列出 **Dds** 模块的通用配置参数。 |

下图给出 **Dds BSW** 的 **UML** 图：

![Figure10-1.png](Figure10-1.png)

#### 9.2.2. DdsGeneral

| SWS 条目 | [ECUC_Dds_00002] |
| --- | --- |
| 容器名称 | DdsGeneral |
| 父容器 | Dds |
| 描述 | 该容器列出 **Dds** 模块的通用配置参数。 |

| SWS 条目 | [ECUC_Dds_00003] |
| --- | --- |
| 参数名称 | DdsDevErrorDetect |
| 父容器 | DdsGeneral |
| 描述 | 打开或关闭开发错误检测与通知。true：启用检测与通知；false：禁用检测与通知。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 取值范围 | - |
| 默认值 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

| SWS 条目 | [ECUC_Dds_00004] |
| --- | --- |
| 参数名称 | DdsMainRxFunctionPeriod |
| 父容器 | DdsGeneral |
| 描述 | 该参数定义 **Dds_MainFunction_Rx** 周期性调用的周期时间，单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | ]0 .. INF[ |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

| SWS 条目 | [ECUC_Dds_00127] |
| --- | --- |
| 参数名称 | DdsMainTxFunctionPeriod |
| 父容器 | DdsGeneral |
| 描述 | 该参数定义 **Dds_MainFunction_Tx** 周期性调用的周期时间，单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | ]0 .. INF[ |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

| SWS 条目 | [ECUC_Dds_00128] |
| --- | --- |
| 参数名称 | DdsSynchronizedTimeBaseRef |
| 父容器 | DdsGeneral |
| 描述 | 对 **StbM** 同步时基的引用。 |
| 多重性 | 0..1 |
| 类型 | 对 StbMSynchronizedTimeBase 的符号名引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

![Figure10-2.png](Figure10-2.png)

#### 9.2.3. DdsConfig

| SWS 条目 | [ECUC_Dds_00005] |
| --- | --- |
| 容器名称 | DdsConfig |
| 父容器 | Dds |
| 描述 | 该容器包含 **AUTOSAR Dds** 模块的配置参数和子容器。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsAppDataRxPduCollection | 0..1 | 面向应用层的上层 Rx **PDU** 集合。 |
| DdsAppDataTxPduCollection | 0..1 | 面向应用层的上层 Tx **PDU** 集合。 |
| DdsDomainDpMulticastRtpsPduCollection | 0..1 | 用于传输 **SPDP** 发现流量的低层多播 **PDU** 集合。 |
| DdsDomainMulticastRtpsPduCollection | 0..1 | 用于传输用户流量的低层多播 **PDU** 集合。 |
| DdsDomainParticipantCollection | 0..1 | **DDS Domain Participant** 的集合。 |
| DdsRxQueueCollection | 0..1 | Rx 队列的集合。 |
| DdsTxQueueCollection | 0..1 | Tx 队列的集合。 |

![Figure10-3.png](Figure10-3.png)

##### 9.2.3.1. DdsAppDataPduCollection

**DdsAppDataTxPduCollection** 和 **DdsAppDataRxPduCollection** 容器对应用层与 **Dds** 模块之间交互所使用的全部上层 **PDU**（分别为 Tx 和 Rx）池进行建模。它们只是一个唯一的定义点，用于集中定义全部上层 **PDU**（它们只是容器的容器）。

下图给出 **DdsAppDataTxPduCollection** 和 **DdsAppDataRxPduCollection** 的 **UML** 图：

![Figure10-4.png](Figure10-4.png)

###### 9.2.3.1.1. DdsAppDataTxPduCollection

| SWS 条目 | [ECUC_Dds_00131] |
| --- | --- |
| 容器名称 | DdsAppDataTxPduCollection |
| 父容器 | DdsConfig |
| 描述 | 面向应用层的上层 Tx **PDU** 集合。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsAppDataTxPdu | 0..* | 用于将数据从应用发送到 **DDS** 本身的上层 **PDU**。 |

###### 9.2.3.1.1.1. DdsAppDataTxPdu

| SWS 条目 | [ECUC_Dds_00132] |
| --- | --- |
| 容器名称 | DdsAppDataTxPdu |
| 父容器 | DdsAppDataTxPduCollection |
| 描述 | 用于将数据从应用发送到 **DDS** 本身的上层 **PDU**。 |

| SWS 条目 | [ECUC_Dds_00133] |
| --- | --- |
| 参数名称 | DdsAppDataTxPduId |
| 父容器 | DdsAppDataTxPdu |
| 描述 | 当前 **PDU** 的本地 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为该参数生成的符号名） |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00134] |
| --- | --- |
| 参数名称 | DdsAppDataTxPduRef |
| 父容器 | DdsAppDataTxPdu |
| 描述 | 对 **AUTOSAR ECU** 配置规范所描述的全局 **PDU** 结构中某个 **PDU** 的引用。**Dds** 模块使用该引用推导 **PDU** ID。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.1.2. DdsAppDataRxPduCollection

| SWS 条目 | [ECUC_Dds_00178] |
| --- | --- |
| 容器名称 | DdsAppDataRxPduCollection |
| 父容器 | DdsConfig |
| 描述 | 面向应用层的上层 Rx **PDU** 集合。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsAppDataRxPdu | 0..* | 用于将所接收数据从 **DDS** 发送到应用的上层 **PDU**。 |

###### 9.2.3.1.2.1. DdsAppDataRxPdu

| SWS 条目 | [ECUC_Dds_00135] |
| --- | --- |
| 容器名称 | DdsAppDataRxPdu |
| 父容器 | DdsAppDataRxPduCollection |
| 描述 | 用于将所接收数据从 **DDS** 发送到应用的上层 **PDU**。 |

| SWS 条目 | [ECUC_Dds_00136] |
| --- | --- |
| 参数名称 | DdsAppDataRxPduId |
| 父容器 | DdsAppDataRxPdu |
| 描述 | 当前 **PDU** 的本地 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为该参数生成的符号名） |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

| SWS 条目 | [ECUC_Dds_00137] |
| --- | --- |
| 参数名称 | DdsAppDataRxPduRef |
| 父容器 | DdsAppDataRxPdu |
| 描述 | 对 **AUTOSAR ECU** 配置规范所描述的全局 **PDU** 结构中某个 **PDU** 的引用。**Dds** 模块使用该引用推导 **PDU** ID。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

##### 9.2.3.2. DdsQueueCollection

**DdsTxQueueCollection** 和 **DdsRxQueueCollection** 容器对分别用于保存以下内容的全部队列池进行建模：

* 从 **PduR**（作为上层）到 **DDS** 的 **DdsAppDataTxPdu**；
* 从 **PduR**（作为下层）到 **DDS** 的 **DdsRtpsDataRxPdu** 或 **DdsRtpsMulticastDataRxPdu**。

它们只是一个唯一的定义点，用于集中定义全部队列（它们只是容器的容器）。

###### 9.2.3.2.1. DdsRxQueueCollection

| SWS 条目 | [ECUC_Dds_00180] |
| --- | --- |
| 容器名称 | DdsRxQueueCollection |
| 父容器 | DdsConfig |
| 描述 | Rx 队列的集合。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsRxQueue | 0..* | 用于保存从 **PduR**（作为下层）到 **DDS** 的 **DdsRtpsDataRxPdu** 的队列。单个队列可用于保存一个或多个 **DdsRtpsDataRxPdu**。 |

###### 9.2.3.2.1.1. DdsRxQueue

| SWS 条目 | [ECUC_Dds_00167] |
| --- | --- |
| 容器名称 | DdsRxQueue |
| 父容器 | DdsRxQueueCollection |
| 描述 | 用于保存从 **PduR**（作为下层）到 **DDS** 的 **DdsRtpsDataRxPdu** 的队列。单个队列可用于保存一个或多个 **DdsRtpsDataRxPdu**。 |

注意：单个队列可用于保存一个或多个 **DdsRtpsDataRxPdu** 或 **DdsRtpsMulticastDataRxPdu**。

这些队列的处理由 **DDS** 中间件依据其自身的内部策略（**QoS** 策略、已订阅的 **DdsDataReader** 等）负责。

下图给出 **DdsRxQueue** 模板的 **UML** 图：

![Figure10-5.png](Figure10-5.png)

| SWS 条目 | [ECUC_Dds_00170] |
| --- | --- |
| 参数名称 | DdsQueueAlgorithm |
| 父容器 | DdsRxQueue |
| 描述 | 单个队列的调度算法。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | FIFO：先进先出；LIFO：后进先出；VENDOR_SPECIFIC：供应商特定的顺序 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

| SWS 条目 | [ECUC_Dds_00169] |
| --- | --- |
| 参数名称 | DdsRxQueuePeriod |
| 父容器 | DdsRxQueue |
| 描述 | 单个队列的调度周期，时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00168] |
| --- | --- |
| 参数名称 | DdsRxQueueSize |
| 父容器 | DdsRxQueue |
| 描述 | 队列大小，单位为字节。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00172] |
| --- | --- |
| 参数名称 | DdsRxQueueMulticastPduRef |
| 父容器 | DdsRxQueue |
| 描述 | 对要存入该队列的接收方向多播下层 **PDU** 的引用。 |
| 多重性 | 0..65535 |
| 类型 | 对 DdsRtpsMulticastDataRxPdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00171] |
| --- | --- |
| 参数名称 | DdsRxQueueUnicastPduRef |
| 父容器 | DdsRxQueue |
| 描述 | 对要存入该队列的接收方向单播下层 **PDU** 的引用。 |
| 多重性 | 0..65535 |
| 类型 | 对 DdsRtpsDataRxPdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

##### 9.2.3.2.2. DdsTxQueueCollection

| SWS 条目 | [ECUC_Dds_00181] |
| --- | --- |
| 容器名称 | DdsTxQueueCollection |
| 父容器 | DdsConfig |
| 描述 | Tx 队列的集合。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsTxQueue | 0..* | 用于保存从 **PduR**（作为上层）到 **DDS** 的 **DdsAppDataTxPdu** 的队列。单个队列可用于保存一个或多个 **DdsAppDataTxPdu**。 |

###### 9.2.3.2.2.1. DdsTxQueue

| SWS 条目 | [ECUC_Dds_00173] |
| --- | --- |
| 容器名称 | DdsTxQueue |
| 父容器 | DdsTxQueueCollection |
| 描述 | 用于保存从 **PduR**（作为上层）到 **DDS** 的 **DdsAppDataTxPdu** 的队列。单个队列可用于保存一个或多个 **DdsAppDataTxPdu**。 |

注意：单个 **DdsTxQueue** 可用于保存一个或多个 **DdsAppDataTxPdu**。

这些队列的处理由 **DDS** 中间件依据其自身的内部策略（**QoS** 策略、待发布的 **DdsDataWriter** 等）负责。

下图给出 **DdsTxQueue** 模板的 **UML** 图：

![Figure10-6.png](Figure10-6.png)

| SWS 条目 | [ECUC_Dds_00170] |
| --- | --- |
| 参数名称 | DdsQueueAlgorithm |
| 父容器 | DdsTxQueue |
| 描述 | 单个队列的调度算法。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | FIFO：先进先出；LIFO：后进先出；VENDOR_SPECIFIC：供应商特定的顺序 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

| SWS 条目 | [ECUC_Dds_00175] |
| --- | --- |
| 参数名称 | DdsTxQueuePeriod |
| 父容器 | DdsTxQueue |
| 描述 | 单个队列的调度周期，时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00174] |
| --- | --- |
| 参数名称 | DdsTxQueueSize |
| 父容器 | DdsTxQueue |
| 描述 | 队列大小，单位为字节。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00176] |
| --- | --- |
| 参数名称 | DdsTxQueuePduRef |
| 父容器 | DdsTxQueue |
| 描述 | 对要存入该队列的发送方向上层 **PDU** 的引用。 |
| 多重性 | 0..65535 |
| 类型 | 对 DdsAppDataTxPdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

##### 9.2.3.3. DdsDomainParticipantCollection

| SWS 条目 | [ECUC_Dds_00179] |
| --- | --- |
| 容器名称 | DdsDomainParticipantCollection |
| 父容器 | DdsConfig |
| 描述 | **DDS Domain Participant** 的集合。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsDomainParticipant | 1..65535 | 该容器表示当前节点所属的单个 "**Domain Participant**" 的配置。一个节点可以属于多个 **Domain Participant**，并且只能与属于同一 **Domain Participant** 的其他节点通信。 |

###### 9.2.3.3.1. DdsDomainParticipant

下图给出 **DdsDomainParticipant** 容器的 **UML** 图：

![Figure10-7.png](Figure10-7.png)

| SWS 条目 | [ECUC_Dds_00012] |
| --- | --- |
| 容器名称 | DdsDomainParticipant |
| 父容器 | DdsDomainParticipantCollection |
| 描述 | 该容器表示当前节点所属的单个 "**Domain Participant**" 的配置。一个节点可以属于多个 **Domain Participant**，并且只能与属于同一 **Domain Participant** 的其他节点通信。 |

| SWS 条目 | [ECUC_Dds_00138] |
| --- | --- |
| 参数名称 | DdsDomainId |
| 父容器 | DdsDomainParticipant |
| 描述 | 该 **DDS** 节点所属域的 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00014] |
| --- | --- |
| 参数名称 | DdsDomainParticipantId |
| 父容器 | DdsDomainParticipant |
| 描述 | **Dds Domain Participant** 的标识。只有属于同一 **Domain Participant** 的实体之间才能相互通信。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00228] |
| --- | --- |
| 参数名称 | DdsParticipantLeaseDuration |
| 父容器 | DdsDomainParticipant |
| 描述 | 发送 **SPDP** 通告消息的周期速率。时间以秒为单位。 |
| 多重性 | 0..1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | 0 .. 65.534 |
| 默认值 | - |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00229] |
| --- | --- |
| 参数名称 | DdsSpdpResendPeriod |
| 父容器 | DdsDomainParticipant |
| 描述 | 每当从某 **Participant** 收到通告时，该 **Participant** 应被视为存活多长时间。若某 **Participant** 在此时间段内未能发送另一通告，则该 **Participant** 可被视为已消失。时间以秒为单位。 |
| 多重性 | 0..1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | 0 .. 65.534 |
| 默认值 | - |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsDomainParticipantUnicastRtpsPduCollection | 0..1 | 指向下层网络层的单播下层 **PDU** 集合。 |
| DdsDomainParticipantDpUnicastRtpsPduCollection | 0..1 | 用于服务发现通信的单播低层 **PDU** 集合。 |
| DdsDomainParticipantQoS | 0..1 | 该容器表示 **Dds Domain Participant** 所支持的 **QoS** 配置。 |
| DdsDomainParticipantCryptoInfo | 0..1 | 该容器包含属于该 **DomainParticipant** 的实体所使用的 **加密服务** 配置。若该容器不存在，则表示不支持任何安全机制。 |
| DdsDataSender | 0..65535 | 便于易用性：定义与 **Sender/Receiver** 接口关联的 **DDS DataWriter**。 |
| DdsDataReceiver | 0..65535 | 便于易用性：定义与 **Sender/Receiver** 接口关联的 **DDS DataReader**。 |
| DdsPublisher | 0..65535 | 该容器表示一个 **Publisher** 的配置。 |
| DdsSubscriber | 0..65535 | 该容器表示一个 **Subscriber** 的配置。 |
| DdsTopic | 0..65535 | 该容器表示一个 **Topic** 的配置。 |
| DdsRemoteDomainParticipantCollection | 0..1 | 远程 **Domain Participant** 的集合。 |
| DdsProvidedServiceInstance | 0..65535 | 服务器侧的服务实例配置。 |
| DdsConsumedServiceInstance | 0..65535 | 客户端侧的服务实例配置。 |

###### 9.2.3.3.1.1. DdsDomainParticipantUnicastRtpsPduCollection

| SWS 条目 | [ECUC_Dds_00143] |
| --- | --- |
| 容器名称 | DdsDomainParticipantUnicastRtpsPduCollection |
| 父容器 | DdsDomainParticipant |
| 描述 | 指向下层网络层的单播下层 **PDU** 集合。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsRtpsDataRxPdu | 0..1 | 用于将数据从下层网络层发送到 **DDS** 本身的单播接收下层 **PDU**。 |
| DdsRtpsDataTxPdu | 0..65535 | 用于将数据从 **DDS** 发送到下层网络层的单播发送下层 **PDU**。 |

下图给出单播 **RTPS PDU** 集合：

![Figure10-8.png](Figure10-8.png)

###### 9.2.3.3.1.1.1. DdsRtpsDataRxPdu

| SWS 条目 | [ECUC_Dds_00148] |
| --- | --- |
| 容器名称 | DdsRtpsDataRxPdu |
| 父容器 | DdsDomainParticipantUnicastRtpsPduCollection |
| 描述 | 用于将数据从下层网络层发送到 **DDS** 本身的单播接收下层 **PDU**。 |

| SWS 条目 | [ECUC_Dds_00149] |
| --- | --- |
| 参数名称 | DdsRtpsDataRxPduId |
| 父容器 | DdsRtpsDataRxPdu |
| 描述 | 当前 **PDU** 的本地 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为该参数生成的符号名） |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00150] |
| --- | --- |
| 参数名称 | DdsRtpsDataRxPduRef |
| 父容器 | DdsRtpsDataRxPdu |
| 描述 | 对 **AUTOSAR ECU** 配置规范所描述的全局 **PDU** 结构中某个 **PDU** 的引用。**Dds** 模块使用该引用推导 **PDU** ID。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.3.1.1.2. DdsRtpsDataTxPdu

| SWS 条目 | [ECUC_Dds_00145] |
| --- | --- |
| 容器名称 | DdsRtpsDataTxPdu |
| 父容器 | DdsDomainParticipantUnicastRtpsPduCollection |
| 描述 | 用于将数据从 **DDS** 发送到下层网络层的单播发送下层 **PDU**。 |

| SWS 条目 | [ECUC_Dds_00146] |
| --- | --- |
| 参数名称 | DdsRtpsDataTxPduId |
| 父容器 | DdsRtpsDataTxPdu |
| 描述 | 当前 **PDU** 的本地 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为该参数生成的符号名） |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00147] |
| --- | --- |
| 参数名称 | DdsRtpsDataTxPduRef |
| 父容器 | DdsRtpsDataTxPdu |
| 描述 | 对 **AUTOSAR ECU** 配置规范所描述的全局 **PDU** 结构中某个 **PDU** 的引用。**Dds** 模块使用该引用推导 **PDU** ID。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00185] |
| --- | --- |
| 参数名称 | DdsSoAdSocketConnectionRef |
| 父容器 | DdsRtpsDataTxPdu、DdsRtpsDpDataTxPdu、DdsRtpsDpMulticastDataTxPdu、DdsRtpsMulticastDataTxPdu |
| 描述 | 注意：在使用 **SPDP**/**SEDP** 时该参数是必需的，因为 **Dds BSW** 需要知道 **DdsRtpsDataTxPdu** 与该 **PDU** 打算使用的 **SoAd** 连接（例如 remoteParticipantIpAddress、remoteParticipantPort）之间的关系。在当前模型中，可以仅使用一个 **DdsRtpsDataTxPdu** 和 **PDU** 元数据来绕过该问题；但只使用一个 **PDU** 时，**Dds** 无法并行化传输（参见第 [13](#13-示例) 章）。 |
| 多重性 | 0..65535 |
| 类型 | 对 SoAdSocketConnection 的符号名引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

###### 9.2.3.3.1.2. DdsDomainParticipantDpUnicastRtpsPduCollection

**DdsDomainParticipantDpUnicastRtpsPduCollection** 容器对**服务发现**通信中朝向下方网络层的单播低层 **PDU** 池进行建模。

图 10.9：DdsDomainParticipantDpUnicastRtpsPduCollection

![Figure10-21.png](Figure10-21.png)

| SWS 条目 | [ECUC_Dds_00183] |
| --- | --- |
| 容器名称 | DdsDomainParticipantDpUnicastRtpsPduCollection |
| 父容器 | DdsDomainParticipant |
| 描述 | 服务发现通信中朝向下方网络层的单播低层 **PDU** 集合。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsRtpsDpDataRxPdu | 0..1 | 用于从下层网络层接收服务发现数据的单播接收低层 **PDU**。 |
| DdsRtpsDpDataTxPdu | 0..65535 | 用于将服务发现数据从 **DDS** 发送到下层网络层的单播发送低层 **PDU**。 |

###### 9.2.3.3.1.2.1. DdsRtpsDpDataTxPdu

| SWS 条目 | [ECUC_Dds_00184] |
| --- | --- |
| 容器名称 | DdsRtpsDpDataTxPdu |
| 父容器 | DdsDomainParticipantDpUnicastRtpsPduCollection |
| 描述 | 用于将服务发现数据从 **DDS** 发送到下层网络层的单播发送低层 **PDU**。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | true |
| 多重性配置类 | Pre-compile time：X（VARIANT-PRE-COMPILE）；Link time：-；Post-build time：X（VARIANT-POST-BUILD） |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsRtpsDataTxPduId | 1 | [ECUC_Dds_00146] |
| DdsRtpsDataTxPduRef | 1 | [ECUC_Dds_00147] |
| DdsSoAdSocketConnectionRef | 0..65535 | [ECUC_Dds_00185] |

| SWS 条目 | [ECUC_Dds_00146] |
| --- | --- |
| 参数名称 | DdsRtpsDataTxPduId |
| 说明 | 定义见 [9.2.3.3.1.1.2](#9233112-ddsrtpsdatatxpdu) 中 `DdsRtpsDataTxPdu` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00147] |
| --- | --- |
| 参数名称 | DdsRtpsDataTxPduRef |
| 说明 | 定义见 [9.2.3.3.1.1.2](#9233112-ddsrtpsdatatxpdu) 中 `DdsRtpsDataTxPdu` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00185] |
| --- | --- |
| 参数名称 | DdsSoAdSocketConnectionRef |
| 说明 | 定义见 [9.2.3.3.1.1.2](#9233112-ddsrtpsdatatxpdu) 中 `DdsRtpsDataTxPdu` 下的同名参数。 |

###### 9.2.3.3.1.2.2. DdsRtpsDpDataRxPdu

| SWS 条目 | [ECUC_Dds_00187] |
| --- | --- |
| 容器名称 | DdsRtpsDpDataRxPdu |
| 父容器 | DdsDomainParticipantDpUnicastRtpsPduCollection |
| 描述 | 用于从下层网络层接收服务发现数据的单播接收低层 **PDU**。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | true |
| 多重性配置类 | Pre-compile time：X（VARIANT-PRE-COMPILE）；Link time：-；Post-build time：X（VARIANT-POST-BUILD） |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsRtpsDataRxPduId | 1 | [ECUC_Dds_00149] |
| DdsRtpsDataRxPduRef | 1 | [ECUC_Dds_00150] |

| SWS 条目 | [ECUC_Dds_00149] |
| --- | --- |
| 参数名称 | DdsRtpsDataRxPduId |
| 说明 | 定义见 [9.2.3.3.1.1.1](#9233111-ddsrtpsdatarxpdu) 中 `DdsRtpsDataRxPdu` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00150] |
| --- | --- |
| 参数名称 | DdsRtpsDataRxPduRef |
| 说明 | 定义见 [9.2.3.3.1.1.1](#9233111-ddsrtpsdatarxpdu) 中 `DdsRtpsDataRxPdu` 下的同名参数。 |

###### 9.2.3.3.1.3. DdsDomainParticipantQoS

| SWS 条目 | [ECUC_Dds_00013] |
| --- | --- |
| 容器名称 | DdsDomainParticipantQoS |
| 父容器 | DdsDomainParticipant |
| 描述 | 该容器表示 **Dds Domain Participant** 所支持的 **QoS** 配置。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsUserData | 0..1 | 描述 **DDS** 的 **USER_DATA** **QoS** 策略。 |
| DdsEntityFactory | 0..1 | 描述 **DDS** 的 **ENTITY_FACTORY** **QoS** 策略。 |

###### 9.2.3.3.1.4. DdsDomainParticipantCryptoInfo

| SWS 条目 | [ECUC_Dds_00015] |
| --- | --- |
| 容器名称 | DdsDomainParticipantCryptoInfo |
| 父容器 | DdsDomainParticipant |
| 描述 | 该容器包含属于该 **DomainParticipant** 的实体所使用的加密服务配置。若该容器不存在，则表示不支持任何安全机制。 |

| SWS 条目 | [ECUC_Dds_00020] |
| --- | --- |
| 参数名称 | DdsDomainParticipantCsmAuthenticateJob |
| 父容器 | DdsDomainParticipantCryptoInfo |
| 描述 | 对用于认证数据的 **CSM** 作业的引用。 |
| 多重性 | 1 |
| 类型 | 对 CsmJob 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00021] |
| --- | --- |
| 参数名称 | DdsDomainParticipantCsmVerifyJob |
| 父容器 | DdsDomainParticipantCryptoInfo |
| 描述 | 对用于校验数据的 **CSM** 作业的引用。 |
| 多重性 | 1 |
| 类型 | 对 CsmJob 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

下图给出 **CryptoInfo** 容器：

![Figure10-10.png](Figure10-10.png)

###### 9.2.3.3.1.5. DdsDataSender

| SWS 条目 | [ECUC_Dds_00157] |
| --- | --- |
| 容器名称 | DdsDataSender |
| 父容器 | DdsDomainParticipant |
| 描述 | 便于易用性：定义与 **Sender/Receiver** 接口关联的 **DDS DataWriter**。 |

| SWS 条目 | [ECUC_Dds_00158] |
| --- | --- |
| 参数名称 | DdsSenderDataWriterRef |
| 父容器 | DdsDataSender |
| 描述 | 对 **sender** 所使用的 **DataWriter** 的引用。 |
| 多重性 | 1 |
| 类型 | 对 DdsDataWriter 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.3.1.6. DdsDataReceiver

| SWS 条目 | [ECUC_Dds_00159] |
| --- | --- |
| 容器名称 | DdsDataReceiver |
| 父容器 | DdsDomainParticipant |
| 描述 | 便于易用性：定义与 **Sender/Receiver** 接口关联的 **DDS DataReader**。 |

| SWS 条目 | [ECUC_Dds_00160] |
| --- | --- |
| 参数名称 | DdsReceiverDataReaderRef |
| 父容器 | DdsDataReceiver |
| 描述 | 对 **receiver** 所使用的 **DataReader** 的引用。 |
| 多重性 | 1 |
| 类型 | 对 DdsDataReader 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.3.1.7. DdsPublisher

| SWS 条目 | [ECUC_Dds_00016] |
| --- | --- |
| 容器名称 | DdsPublisher |
| 父容器 | DdsDomainParticipant |
| 描述 | 该容器表示一个 **Publisher** 的配置。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsPublisherQoS | 0..1 | 该容器表示与当前 **Dds Publisher** 相关的 **QoS** 配置。 |
| DdsDataWriter | 1..65535 | 该容器表示一个 **data writer** 的配置。一个 **publisher** 可以引用一个或多个 **writer**，但一个 **writer** 只能属于单个 **publisher**。 |

下图给出 **Publisher** 结构：

![Figure10-11.png](Figure10-11.png)

###### 9.2.3.3.1.7.1. DdsDataWriter

| SWS 条目 | [ECUC_Dds_00023] |
| --- | --- |
| 容器名称 | DdsDataWriter |
| 父容器 | DdsPublisher |
| 描述 | 该容器表示一个 **data writer** 的配置。一个 **publisher** 可以引用一个或多个 **writer**，但一个 **writer** 只能属于单个 **publisher**。 |

下图给出 **DataWriter** 结构：

![Figure10-12.png](Figure10-12.png)

| SWS 条目 | [ECUC_Dds_00139] |
| --- | --- |
| 参数名称 | DdsDataWriterAppDataTxPduRef |
| 父容器 | DdsDataWriter |
| 描述 | 该引用指向 **Dds** 模块上层用于传递待以 **DDS** 序列化数据在网络上发送的数据的 **DdsAppDataTxPdu**。 |
| 多重性 | 1..65535 |
| 类型 | 对 DdsAppDataTxPdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00140] |
| --- | --- |
| 参数名称 | DdsDataWriterRemoteDataReaders |
| 父容器 | DdsDataWriter |
| 描述 | 对当前 **DdsDataWriter** 必须向其发送数据的远程 **DdsDataReader** 的引用。对于每个已配置的远程 **DdsDataReader**，本地 **DdsDataWriter** 应使用为该远程 **DataReader** 配置的 **DdsDataReaderRemotePdu** 发送数据。 |
| 多重性 | 0..65535 |
| 类型 | 对 DdsRemoteDataReader 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00029] |
| --- | --- |
| 参数名称 | DdsDataWriterTopicRef |
| 父容器 | DdsDataWriter |
| 描述 | 该引用选择当前 **Dds Writer** 希望发布到的 **Topic**。 |
| 多重性 | 1 |
| 类型 | 对 DdsTopic 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsDataWriterQoS | 1 | 该容器表示当前 **Dds DataWriter** 所支持的 **QoS** 配置。 |

###### 9.2.3.3.1.7.2. DdsDataWriterQoS

| SWS 条目 | [ECUC_Dds_00028] |
| --- | --- |
| 容器名称 | DdsDataWriterQoS |
| 父容器 | DdsDataWriter、DdsRemoteDataWriter |
| 描述 | 该容器表示当前 **Dds DataWriter** 所支持的 **QoS** 配置。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsDeadline | 0..1 | 若存在，则该容器表示 **DEADLINE** **QoS** 策略。 |
| DdsDestinationOrder | 0..1 | 若存在，则该容器表示 **DESTINATION_ORDER** **QoS** 策略。 |
| DdsDurability | 0..1 | 若存在，则该容器表示 **DURABILITY** **QoS** 策略。 |
| DdsDurabilityService | 0..1 | 若存在，则该容器表示 **DURABILITY_SERVICE** **QoS** 策略。 |
| DdsHistory | 0..1 | 若存在，则该容器表示 **HISTORY** **QoS** 策略。 |
| DdsLatencyBudget | 0..1 | 若存在，则该容器表示 **LATENCY_BUDGET** **QoS** 策略。 |
| DdsLifespan | 0..1 | 若存在，则该容器表示 **LIFESPAN** **QoS** 策略。 |
| DdsLiveliness | 0..1 | 若存在，则该容器表示 **LIVELINESS** **QoS** 策略。 |
| DdsOwnership | 0..1 | 若存在，则该容器表示 **OWNERSHIP** **QoS** 策略。 |
| DdsOwnershipStrength | 0..1 | 描述 **DDS** 的 **OWNERSHIP_STRENGTH** **QoS** 策略。 |
| DdsReliability | 0..1 | 若存在，则该容器表示 **RELIABILITY** **QoS** 策略。 |
| DdsResourceLimits | 0..1 | 若存在，则该容器表示 **RESOURCE_LIMITS** **QoS** 策略。 |
| DdsTransportPriority | 0..1 | 若存在，则该容器表示 **TRANSPORT_PRIORITY** **QoS** 策略。 |
| DdsUserData | 0..1 | 若存在，则该容器表示 **USER_DATA** **QoS** 策略。 |
| DdsWriterDataLifecycle | 0..1 | 描述 **DDS** 的 **WRITER_DATA_LIFECYCLE** **QoS** 策略。 |

###### 9.2.3.3.1.8. DdsSubscriber

| SWS 条目 | [ECUC_Dds_00017] |
| --- | --- |
| 容器名称 | DdsSubscriber |
| 父容器 | DdsDomainParticipant |
| 描述 | 该容器表示一个 **Subscriber** 的配置。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsSubscriberQoS | 0..1 | 该容器表示与当前 **Dds Subscriber** 相关的 **QoS** 配置。 |
| DdsDataReader | 1..65535 | 该容器表示一个 **data reader** 的配置。一个 **subscriber** 可以引用一个或多个 **reader**，但一个 **reader** 只能属于单个 **subscriber**。 |

下图给出 **Subscriber** 结构：

![Figure10-13.png](Figure10-13.png)

###### 9.2.3.3.1.8.1. DdsDataReader

| SWS 条目 | [ECUC_Dds_00075] |
| --- | --- |
| 容器名称 | DdsDataReader |
| 父容器 | DdsSubscriber |
| 描述 | 该容器表示一个 **data reader** 的配置。一个 **subscriber** 可以引用一个或多个 **reader**，但一个 **reader** 只能属于单个 **subscriber**。 |

| SWS 条目 | [ECUC_Dds_00141] |
| --- | --- |
| 参数名称 | DdsDataReaderAppDataRxPduRef |
| 父容器 | DdsDataReader |
| 描述 | 该引用指向 **Dds** 模块用于将反序列化后的 **DDS** 数据转发给 **DDS** 模块上层时所使用的 **DdsAppDataRxPdu**。 |
| 多重性 | 1..65535 |
| 类型 | 对 DdsAppDataRxPdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00142] |
| --- | --- |
| 参数名称 | DdsDataReaderRemoteDataWriters |
| 父容器 | DdsDataReader |
| 描述 | 对当前 **DdsDataReader** 希望从其接收数据的远程 **DdsDataWriter** 的引用。来自某个远程 **writer** 的数据通过该 **DdsRemoteDataWriter** 所引用的 **DdsRemoteDataWriterPdu** 接收。 |
| 多重性 | 0..65535 |
| 类型 | 对 DdsRemoteDataWriter 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00076] |
| --- | --- |
| 参数名称 | DdsDataReaderTopicRef |
| 父容器 | DdsDataReader |
| 描述 | 该引用选择当前 **Dds Reader** 希望发布到的 **Topic**。 |
| 多重性 | 1 |
| 类型 | 对 DdsTopic 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

下图给出 **DataReader** 结构：

![Figure10-14.png](Figure10-14.png)

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsDataReaderQoS | 1 | 该容器表示当前 **Dds DataReader** 所支持的 **QoS** 配置。 |

###### 9.2.3.3.1.8.2. DdsDataReaderQoS

| SWS 条目 | [ECUC_Dds_00079] |
| --- | --- |
| 容器名称 | DdsDataReaderQoS |
| 父容器 | DdsDataReader、DdsRemoteDataReader |
| 描述 | 该容器表示当前 **Dds DataReader** 所支持的 **QoS** 配置。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsDeadline | 0..1 | 若存在，则该容器表示 **DEADLINE** **QoS** 策略。 |
| DdsDestinationOrder | 0..1 | 若存在，则该容器表示 **DESTINATION_ORDER** **QoS** 策略。 |
| DdsHistory | 0..1 | 若存在，则该容器表示 **HISTORY** **QoS** 策略。 |
| DdsLatencyBudget | 0..1 | 若存在，则该容器表示 **LATENCY_BUDGET** **QoS** 策略。 |
| DdsLiveliness | 0..1 | 若存在，则该容器表示 **LIVELINESS** **QoS** 策略。 |
| DdsOwnership | 0..1 | 若存在，则该容器表示 **OWNERSHIP** **QoS** 策略。 |
| DdsReaderDataLifecycle | 0..1 | 描述 **DDS** 的 **READER_DATA_LIFECYCLE** **QoS** 策略。 |
| DdsReliability | 0..1 | 若存在，则该容器表示 **RELIABILITY** **QoS** 策略。 |
| DdsResourceLimits | 0..1 | 若存在，则该容器表示 **RESOURCE_LIMITS** **QoS** 策略。 |
| DdsTimeBasedFilter | 0..1 | 描述 **DDS** 的 **TIME_BASED_FILTER** **QoS** 策略。 |
| DdsUserData | 0..1 | 若存在，则该容器表示 **USER_DATA** **QoS** 策略。 |

###### 9.2.3.3.1.9. DdsTopic

| SWS 条目 | [ECUC_Dds_00018] |
| --- | --- |
| 容器名称 | DdsTopic |
| 父容器 | DdsDomainParticipant |
| 描述 | 该容器表示一个 **Topic** 的配置。 |

| SWS 条目 | [ECUC_Dds_00103] |
| --- | --- |
| 参数名称 | DdsTopicName |
| 父容器 | DdsTopic |
| 描述 | 标识 **Topic** 的名称。**Publisher** 与 **Subscriber** 的互信通信基于 **Topic** 名称：只有共享同一 **Topic** 的实体之间才能相互通信。 |
| 多重性 | 1 |
| 类型 | EcucStringParamDef |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU dependency: inter-ECU - 该值应在各配置之间共享。 |

| SWS 条目 | [ECUC_Dds_00104] |
| --- | --- |
| 参数名称 | DdsTopicImplementationType |
| 父容器 | DdsTopic |
| 描述 | 该引用选择该 **Topic** 所关联的 **ImplementationDataType**。**Topic** 用于发布定义良好的数据类型，该类型由所引用的 **ImplementationDataType** 描述。 |
| 多重性 | 0..1 |
| 类型 | 对 IMPLEMENTATION-DATA-TYPE 的外部引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsTopicQoS | 1 | 该容器包含 **DdsTopic** 所支持的 **QoS** 配置。 |

###### 9.2.3.3.1.9.1. DdsTopicQoS

| SWS 条目 | [ECUC_Dds_00102] |
| --- | --- |
| 容器名称 | DdsTopicQoS |
| 父容器 | DdsTopic |
| 描述 | 该容器包含 **DdsTopic** 所支持的 **QoS** 配置。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsDeadline | 0..1 | 若存在，则该容器表示 **DEADLINE** **QoS** 策略。 |
| DdsDestinationOrder | 0..1 | 若存在，则该容器表示 **DESTINATION_ORDER** **QoS** 策略。 |
| DdsDurability | 0..1 | 若存在，则该容器表示 **DURABILITY** **QoS** 策略。 |
| DdsDurabilityService | 0..1 | 若存在，则该容器表示 **DURABILITY_SERVICE** **QoS** 策略。 |
| DdsHistory | 0..1 | 若存在，则该容器表示 **HISTORY** **QoS** 策略。 |
| DdsLatencyBudget | 0..1 | 若存在，则该容器表示 **LATENCY_BUDGET** **QoS** 策略。 |
| DdsLifespan | 0..1 | 若存在，则该容器表示 **LIFESPAN** **QoS** 策略。 |
| DdsLiveliness | 0..1 | 若存在，则该容器表示 **LIVELINESS** **QoS** 策略。 |
| DdsOwnership | 0..1 | 若存在，则该容器表示 **OWNERSHIP** **QoS** 策略。 |
| DdsReliability | 0..1 | 若存在，则该容器表示 **RELIABILITY** **QoS** 策略。 |
| DdsResourceLimits | 0..1 | 若存在，则该容器表示 **RESOURCE_LIMITS** **QoS** 策略。 |
| DdsTopicData | 0..1 | 描述 **DDS** 的 **TOPIC_DATA** **QoS** 策略。 |
| DdsTransportPriority | 0..1 | 若存在，则该容器表示 **TRANSPORT_PRIORITY** **QoS** 策略。 |

下图给出 **Topic** 结构：

![Figure10-15.png](Figure10-15.png)

###### 9.2.3.3.1.10. DdsRemoteDomainParticipantCollection

| SWS 条目 | [ECUC_Dds_00182] |
| --- | --- |
| 容器名称 | DdsRemoteDomainParticipantCollection |
| 父容器 | DdsDomainParticipant |
| 描述 | 远程 **Domain Participant** 的集合。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsRemoteDomainParticipant | 0..65535 | 远程端点的静态配置。该容器包含关于远程端点的可达性和 **QoS** 参数的信息。 |

###### 9.2.3.3.1.10.1. DdsRemoteDomainParticipant

| SWS 条目 | [ECUC_Dds_00161] |
| --- | --- |
| 容器名称 | DdsRemoteDomainParticipant |
| 父容器 | DdsRemoteDomainParticipantCollection |
| 描述 | 远程端点的静态配置。该容器包含关于远程端点的可达性和 **QoS** 参数的信息。 |

| SWS 条目 | [ECUC_Dds_00162] |
| --- | --- |
| 参数名称 | DdsRtpsRemoteDomainParticipantId |
| 父容器 | DdsRemoteDomainParticipant |
| 描述 | 远程 **DDS** 节点的 **DomainParticipant** ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsRemoteDataReader | 0..65535 | 特定远程 **DataReader** 的配置。 |
| DdsRemoteDataWriter | 0..65535 | 特定远程 **DataWriter** 的配置。 |

下图给出 **Remote Domain Participant** 结构：

![Figure10-16.png](Figure10-16.png)

###### 9.2.3.3.1.10.1.1. DdsRemoteDataWriter

| SWS 条目 | [ECUC_Dds_00163] |
| --- | --- |
| 容器名称 | DdsRemoteDataWriter |
| 父容器 | DdsRemoteDomainParticipant |
| 描述 | 特定远程 **DataWriter** 的配置。 |

| SWS 条目 | [ECUC_Dds_00164] |
| --- | --- |
| 参数名称 | DdsRemoteDataWriterPdu |
| 父容器 | DdsRemoteDataWriter |
| 描述 | 用于从给定远程 **DataWriter** 接收数据的 **PDU**。它既可能引用单播 **PDU**，也可能引用多播 **PDU**（选择引用 **DdsRtpsDataRxPdu** 或 **DdsRtpsMulticastDataRxPdu**）。 |
| 多重性 | 1 |
| 类型 | 对 [DdsRtpsDataRxPdu, DdsRtpsMulticastDataRxPdu] 的选择引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.3.1.10.1.2. DdsRemoteDataReader

| SWS 条目 | [ECUC_Dds_00165] |
| --- | --- |
| 容器名称 | DdsRemoteDataReader |
| 父容器 | DdsRemoteDomainParticipant |
| 描述 | 特定远程 **DataReader** 的配置。 |

| SWS 条目 | [ECUC_Dds_00166] |
| --- | --- |
| 参数名称 | DdsRemoteDataReaderPdu |
| 父容器 | DdsRemoteDataReader |
| 描述 | 用于向给定远程 **DataReader** 发送数据的 **PDU**。它既可能引用单播 **PDU**，也可能引用多播 **PDU**（选择引用 **DdsRtpsDataTxPdu** 或 **DdsRtpsMulticastDataTxPdu**）。 |
| 多重性 | 1 |
| 类型 | 对 [DdsRtpsDataTxPdu, DdsRtpsMulticastDataTxPdu] 的选择引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.3.1.11. DdsProvidedServiceInstance

**DdsProvidedServiceInstance** 是服务器侧用于收集各类服务接口元素的容器。

图 10.17：DdsProvidedServiceInstance

![Figure10-22.png](Figure10-22.png)

| SWS 条目 | [ECUC_Dds_00193] |
| --- | --- |
| 容器名称 | DdsProvidedServiceInstance |
| 父容器 | DdsDomainParticipant |
| 描述 | 该容器表示在 **DDS** 之上的具体实现中，ECUC 级别的已提供服务实例的配置。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDiscoveryType | 1 | [ECUC_Dds_00197] |
| DdsFieldReplyTopicName | 0..1 | [ECUC_Dds_00199] |
| DdsFieldRequestTopicName | 0..1 | [ECUC_Dds_00198] |
| DdsMethodReplyTopicName | 0..1 | [ECUC_Dds_00201] |
| DdsMethodRequestTopicName | 0..1 | [ECUC_Dds_00200] |
| DdsServiceInstanceId | 0..1 | [ECUC_Dds_00195] |
| DdsServiceInterfaceId | 1 | [ECUC_Dds_00194] |
| DdsServiceMajorVersion | 1 | [ECUC_Dds_00203] |
| DdsServiceMinorVersion | 1 | [ECUC_Dds_00204] |
| DdsTransportProtocol | 1 | [ECUC_Dds_00202] |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsServiceEventSender | 0..65535 | 表示一个依赖 **DdsDataWriter**、关联到 SenderReceiverInterface 中 VariableDataPrototype 的 **Event** 发送方。 |
| DdsServiceFieldsFieldServer | 0..65535 | 收集服务器侧处理 **Field** 动作所需的配置。 |
| DdsServiceMethodsFireAndForgetMethod | 0..65535 | 收集处理依赖 **Fire And Forget** 通信范式的方法所需的全部配置。角色（例如服务器侧与客户端侧）在父对象中定义。 |
| DdsServiceMethodsRequestReplyMethod | 0..65535 | 收集处理依赖 **Remote Procedure Call** 通信范式的方法所需的全部配置。角色（例如服务器侧与客户端侧）在父对象中定义。 |

| SWS 条目 | [ECUC_Dds_00197] |
| --- | --- |
| 参数名称 | DdsDiscoveryType |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00199] |
| --- | --- |
| 参数名称 | DdsFieldReplyTopicName |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00198] |
| --- | --- |
| 参数名称 | DdsFieldRequestTopicName |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00201] |
| --- | --- |
| 参数名称 | DdsMethodReplyTopicName |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00200] |
| --- | --- |
| 参数名称 | DdsMethodRequestTopicName |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00195] |
| --- | --- |
| 参数名称 | DdsServiceInstanceId |
| 父容器 | DdsProvidedServiceInstance |
| 描述 | 服务实例标识符（**DDS** 用它来标识与服务实例关联的 **DomainParticipant**）。 |
| 多重性 | 0..1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00194] |
| --- | --- |
| 参数名称 | DdsServiceInterfaceId |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00203] |
| --- | --- |
| 参数名称 | DdsServiceMajorVersion |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00204] |
| --- | --- |
| 参数名称 | DdsServiceMinorVersion |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00202] |
| --- | --- |
| 参数名称 | DdsTransportProtocol |
| 说明 | 定义见 [9.2.3.3.1.12](#9233112-ddsconsumedserviceinstance) 中 `DdsConsumedServiceInstance` 下的同名参数。 |

[CP_SWS_Dds_CONSTR_00970] DdsDomainParticipant 只能聚合一个 DdsProvidedServiceInstance

###### 9.2.3.3.1.11.1. DdsServiceEventSender

| SWS 条目 | [ECUC_Dds_00205] |
| --- | --- |
| 容器名称 | DdsServiceEventSender |
| 父容器 | DdsProvidedServiceInstance |
| 描述 | 表示一个依赖 **DdsDataWriter**、关联到 SenderReceiverInterface 中 VariableDataPrototype 的 **Event** 发送方。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataElementRef | 0..1 | [ECUC_Dds_00206] |
| DdsDataWriterRef | 0..1 | [ECUC_Dds_00207] |

| SWS 条目 | [ECUC_Dds_00206] |
| --- | --- |
| 参数名称 | DdsDataElementRef |
| 说明 | 定义见 [9.2.3.3.1.12.1](#92331121-ddsserviceeventreceiver) 中 `DdsServiceEventReceiver` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00207] |
| --- | --- |
| 参数名称 | DdsDataWriterRef |
| 父容器 | DdsServiceEventSender、DdsServiceFieldsFieldClientGetter、DdsServiceFieldsFieldClientSetter、DdsServiceFieldsFieldNotifierSender、DdsServiceFieldsFieldServerGetter、DdsServiceFieldsFieldServerSetter、DdsServiceMethodsFireAndForgetMethod、DdsServiceMethodsRequestReplyMethod |
| 描述 | 表示对 **DdsDataWriter** 的引用。它是在 **Dds** 服务实例中建模发送通信路径的主要对象。 |
| 多重性 | 0..1 |
| 类型 | 对 DdsDataWriter 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

[CP_SWS_Dds_CONSTR_00950] Event 发送方的 DdsDataElementRef：若 DdsServiceEventSender 存在，则应定义 DdsServiceEventSender.DdsDataElementRef。

[CP_SWS_Dds_CONSTR_00952] Event 发送方的 DdsDataWriterRef：若 DdsServiceEventSender 存在，则应定义 DdsServiceEventSender.DdsDataWriterRef。

###### 9.2.3.3.1.11.2. DdsServiceMethodsRequestReplyMethod

| SWS 条目 | [ECUC_Dds_00215] |
| --- | --- |
| 容器名称 | DdsServiceMethodsRequestReplyMethod |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 收集处理依赖 **Remote Procedure Call** 通信范式的方法所需的全部配置。角色（例如服务器侧与客户端侧）在父对象中定义。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataReaderRef | 0..1 | [ECUC_Dds_00211] |
| DdsDataWriterRef | 0..1 | [ECUC_Dds_00207] |
| DdsOperationRef | 0..1 | [ECUC_Dds_00216] |

| SWS 条目 | [ECUC_Dds_00211] |
| --- | --- |
| 参数名称 | DdsDataReaderRef |
| 说明 | 定义见 [9.2.3.3.1.12.1](#92331121-ddsserviceeventreceiver) 中 `DdsServiceEventReceiver` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00207] |
| --- | --- |
| 参数名称 | DdsDataWriterRef |
| 说明 | 定义见 [9.2.3.3.1.11.1](#92331111-ddsserviceeventsender) 中 `DdsServiceEventSender` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00216] |
| --- | --- |
| 参数名称 | DdsOperationRef |
| 父容器 | DdsServiceMethodsRequestReplyMethod |
| 描述 | 表示对 ClientServerOperation 的外部引用。 |
| 多重性 | 0..1 |
| 类型 | 对外部 CLIENT-SERVER-OPERATION 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

###### 9.2.3.3.1.11.3. DdsServiceMethodsFireAndForgetMethod

| SWS 条目 | [ECUC_Dds_00217] |
| --- | --- |
| 容器名称 | DdsServiceMethodsFireAndForgetMethod |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 收集处理依赖 **Fire And Forget** 通信范式的方法所需的全部配置。角色（例如服务器侧与客户端侧）在父对象中定义。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataElementRef | 0..1 | [ECUC_Dds_00206] |
| DdsDataReaderRef | 0..1 | [ECUC_Dds_00211] |
| DdsDataWriterRef | 0..1 | [ECUC_Dds_00207] |
| DdsTriggerRef | 0..1 | [ECUC_Dds_00218] |

| SWS 条目 | [ECUC_Dds_00206] |
| --- | --- |
| 参数名称 | DdsDataElementRef |
| 说明 | 定义见 [9.2.3.3.1.12.1](#92331121-ddsserviceeventreceiver) 中 `DdsServiceEventReceiver` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00211] |
| --- | --- |
| 参数名称 | DdsDataReaderRef |
| 说明 | 定义见 [9.2.3.3.1.12.1](#92331121-ddsserviceeventreceiver) 中 `DdsServiceEventReceiver` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00207] |
| --- | --- |
| 参数名称 | DdsDataWriterRef |
| 说明 | 定义见 [9.2.3.3.1.11.1](#92331111-ddsserviceeventsender) 中 `DdsServiceEventSender` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00218] |
| --- | --- |
| 参数名称 | DdsTriggerRef |
| 父容器 | DdsServiceMethodsFireAndForgetMethod |
| 描述 | 在 Fire-And-Forget 方法不带参数的情况下，表示对 TriggerInterface 中 Trigger 的外部引用。 |
| 多重性 | 0..1 |
| 类型 | 对外部 TRIGGER 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

###### 9.2.3.3.1.11.4. DdsServiceFieldsFieldServer

| SWS 条目 | [ECUC_Dds_00208] |
| --- | --- |
| 容器名称 | DdsServiceFieldsFieldServer |
| 父容器 | DdsProvidedServiceInstance |
| 描述 | 收集服务器侧处理 **Field** 动作所需的配置。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsServiceFieldsFieldNotifierSender | 0..1 | 收集服务器侧处理全部 **Field** 通知动作所需的配置。 |
| DdsServiceFieldsFieldServerGetter | 0..1 | 收集服务器侧处理全部 **Field** Getter 动作所需的配置。 |
| DdsServiceFieldsFieldServerSetter | 0..1 | 收集服务器侧处理全部 **Field** Setter 动作所需的配置。 |

###### 9.2.3.3.1.11.4.1. DdsServiceFieldsFieldNotifierSender

| SWS 条目 | [ECUC_Dds_00209] |
| --- | --- |
| 容器名称 | DdsServiceFieldsFieldNotifierSender |
| 父容器 | DdsServiceFieldsFieldServer |
| 描述 | 收集服务器侧处理全部 **Field** 通知动作所需的配置。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataElementRef | 0..1 | [ECUC_Dds_00206] |
| DdsDataWriterRef | 0..1 | [ECUC_Dds_00207] |

[CP_SWS_Dds_CONSTR_00954] Field 通知器发送方的 DdsDataElementRef：若 DdsServiceFieldsFieldNotifierSender 存在，则应定义 DdsServiceFieldsFieldNotifierSender.DdsDataElementRef。

[CP_SWS_Dds_CONSTR_00958] Field 通知器发送方的 DdsDataWriterRef：若 DdsServiceFieldsFieldNotifierSender 存在，则应定义 DdsServiceFieldsFieldNotifierSender.DdsDataWriterRef。

###### 9.2.3.3.1.11.4.2. DdsServiceFieldsFieldServerGetter

| SWS 条目 | [ECUC_Dds_00210] |
| --- | --- |
| 容器名称 | DdsServiceFieldsFieldServerGetter |
| 父容器 | DdsServiceFieldsFieldServer |
| 描述 | 收集服务器侧处理全部 **Field** Getter 动作所需的配置。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataReaderRef | 0..1 | [ECUC_Dds_00211] |
| DdsDataWriterRef | 0..1 | [ECUC_Dds_00207] |
| DdsGetOperationRef | 0..1 | [ECUC_Dds_00212] |

| SWS 条目 | [ECUC_Dds_00212] |
| --- | --- |
| 参数名称 | DdsGetOperationRef |
| 说明 | 定义见 [9.2.3.3.1.12.2.2](#923311222-ddsservicefieldsfieldclientgetter) 中 `DdsServiceFieldsFieldClientGetter` 下的同名参数。 |

###### 9.2.3.3.1.11.4.3. DdsServiceFieldsFieldServerSetter

| SWS 条目 | [ECUC_Dds_00214] |
| --- | --- |
| 容器名称 | DdsServiceFieldsFieldServerSetter |
| 父容器 | DdsServiceFieldsFieldServer |
| 描述 | 收集服务器侧处理全部 **Field** Setter 动作所需的配置。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataReaderRef | 0..1 | [ECUC_Dds_00211] |
| DdsDataWriterRef | 0..1 | [ECUC_Dds_00207] |
| DdsSetOperationRef | 0..1 | [ECUC_Dds_00213] |

| SWS 条目 | [ECUC_Dds_00213] |
| --- | --- |
| 参数名称 | DdsSetOperationRef |
| 说明 | 定义见 [9.2.3.3.1.12.2.3](#923311223-ddsservicefieldsfieldclientsetter) 中 `DdsServiceFieldsFieldClientSetter` 下的同名参数。 |

###### 9.2.3.3.1.12. DdsConsumedServiceInstance

**DdsConsumedServiceInstance** 是客户端侧用于收集各类服务接口元素的容器。

图 10.20：DdsConsumedServiceInstance

![Figure10-23.png](Figure10-23.png)

| SWS 条目 | [ECUC_Dds_00219] |
| --- | --- |
| 容器名称 | DdsConsumedServiceInstance |
| 父容器 | DdsDomainParticipant |
| 描述 | 该容器表示在 **DDS** 之上的具体实现中，ECUC 级别的已消费服务实例的配置。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDiscoveryType | 1 | [ECUC_Dds_00197] |
| DdsFieldReplyTopicName | 0..1 | [ECUC_Dds_00199] |
| DdsFieldRequestTopicName | 0..1 | [ECUC_Dds_00198] |
| DdsMethodReplyTopicName | 0..1 | [ECUC_Dds_00201] |
| DdsMethodRequestTopicName | 0..1 | [ECUC_Dds_00200] |
| DdsRequiredServiceInstanceId | 0..1 | [ECUC_Dds_00220] |
| DdsResourceIdentifierType | 0..1 | [ECUC_Dds_00196] |
| DdsServiceInterfaceId | 1 | [ECUC_Dds_00194] |
| DdsServiceMajorVersion | 1 | [ECUC_Dds_00203] |
| DdsServiceMinorVersion | 1 | [ECUC_Dds_00204] |
| DdsTransportProtocol | 1 | [ECUC_Dds_00202] |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsServiceEventReceiver | 0..65535 | 表示一个依赖 **DdsDataReader**、关联到 SenderReceiverInterface 中 VariableDataPrototype 的 **Event** 接收方。 |
| DdsServiceFieldsFieldClient | 0..65535 | 收集客户端侧处理全部 **Field** 动作所需的配置。 |
| DdsServiceMethodsFireAndForgetMethod | 0..65535 | 收集处理依赖 **Fire And Forget** 通信范式的方法所需的全部配置。角色（例如服务器侧与客户端侧）在父对象中定义。 |
| DdsServiceMethodsRequestReplyMethod | 0..65535 | 收集处理依赖 **Remote Procedure Call** 通信范式的方法所需的全部配置。角色（例如服务器侧与客户端侧）在父对象中定义。 |

| SWS 条目 | [ECUC_Dds_00197] |
| --- | --- |
| 参数名称 | DdsDiscoveryType |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | **DDS** 服务实例所支持的发现方案。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | domainParticipantUserDataQos：**USER_DATA QoS** 策略用于公布和发现每个 **Domain Participant** 所承载的可用服务实例 [\[18\]](#ref-18)。 |
| 取值范围 | topic：使用用途专用的 **Topic** 传递服务实例的可用性以及如何绑定这些服务实例 [\[18\]](#ref-18)。 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00199] |
| --- | --- |
| 参数名称 | DdsFieldReplyTopicName |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 与 **Field** 关联的 **DDS** 回复 **Topic** 的名称。 |
| 多重性 | 0..1 |
| 类型 | EcucStringParamDef |
| 默认值 | - |
| 正则表达式 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | inter-ECU —— 该值应在各配置之间共享。 |

| SWS 条目 | [ECUC_Dds_00198] |
| --- | --- |
| 参数名称 | DdsFieldRequestTopicName |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 与 **Field** 关联的 **DDS** 请求 **Topic** 的名称。 |
| 多重性 | 0..1 |
| 类型 | EcucStringParamDef |
| 默认值 | - |
| 正则表达式 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | inter-ECU —— 该值应在各配置之间共享。 |

| SWS 条目 | [ECUC_Dds_00201] |
| --- | --- |
| 参数名称 | DdsMethodReplyTopicName |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 与 **Method** 关联的 **DDS** 回复 **Topic** 的名称。 |
| 多重性 | 0..1 |
| 类型 | EcucStringParamDef |
| 默认值 | - |
| 正则表达式 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | inter-ECU —— 该值应在各配置之间共享。 |

| SWS 条目 | [ECUC_Dds_00200] |
| --- | --- |
| 参数名称 | DdsMethodRequestTopicName |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 与 **Method** 关联的 **DDS** 请求 **Topic** 的名称。 |
| 多重性 | 0..1 |
| 类型 | EcucStringParamDef |
| 默认值 | - |
| 正则表达式 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | inter-ECU —— 该值应在各配置之间共享。 |

| SWS 条目 | [ECUC_Dds_00220] |
| --- | --- |
| 参数名称 | DdsRequiredServiceInstanceId |
| 父容器 | DdsConsumedServiceInstance |
| 描述 | 该属性表示描述所需服务实例 ID 的能力。若配置为 0xFFFF（**ANY**），则接受任何实例 ID。 |
| 多重性 | 0..1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00196] |
| --- | --- |
| 参数名称 | DdsResourceIdentifierType |
| 父容器 | DdsConsumedServiceInstance |
| 描述 | 带内实例标识字段用于区分与共享同一 **DDS Topic** 的特定服务实例相关的样本。 |
| 多重性 | 0..1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | instanceId：使用带内实例标识字段区分与共享同一 **DDS Topic** 的特定服务实例相关的样本 [\[18\]](#ref-18)。 |
| 取值范围 | partition：使用 **DDS PARTITION QoS** 策略隔离与特定服务实例相关的 **DDS Topic** [\[18\]](#ref-18)。 |
| 取值范围 | topicPrefix：为与特定服务实例相关的 **DDS Topic** 分配唯一前缀 [\[18\]](#ref-18)。 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00194] |
| --- | --- |
| 参数名称 | DdsServiceInterfaceId |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 服务接口标识符。 |
| 多重性 | 1 |
| 类型 | EcucStringParamDef |
| 默认值 | - |
| 正则表达式 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00203] |
| --- | --- |
| 参数名称 | DdsServiceMajorVersion |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 服务主版本号。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00204] |
| --- | --- |
| 参数名称 | DdsServiceMinorVersion |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 服务次版本号。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00202] |
| --- | --- |
| 参数名称 | DdsTransportProtocol |
| 父容器 | DdsConsumedServiceInstance、DdsProvidedServiceInstance |
| 描述 | 该属性定义此实例打算使用哪种（哪些）传输层协议。 |
| 多重性 | 1 |
| 类型 | EcucStringParamDef |
| 默认值 | - |
| 正则表达式 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | inter-ECU —— 该值应在各配置之间共享。 |

[CP_SWS_Dds_CONSTR_00971] DdsDomainParticipant 只能聚合一个 DdsConsumedServiceInstance

###### 9.2.3.3.1.12.1. DdsServiceEventReceiver

| SWS 条目 | [ECUC_Dds_00221] |
| --- | --- |
| 容器名称 | DdsServiceEventReceiver |
| 父容器 | DdsConsumedServiceInstance |
| 描述 | 表示一个依赖 **DdsDataReader**、关联到 SenderReceiverInterface 中 VariableDataPrototype 的 **Event** 接收方。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataElementRef | 0..1 | [ECUC_Dds_00206] |
| DdsDataReaderRef | 0..1 | [ECUC_Dds_00211] |

| SWS 条目 | [ECUC_Dds_00206] |
| --- | --- |
| 参数名称 | DdsDataElementRef |
| 父容器 | DdsServiceEventReceiver、DdsServiceEventSender、DdsServiceFieldsFieldNotifierReceiver、DdsServiceFieldsFieldNotifierSender、DdsServiceMethodsFireAndForgetMethod |
| 描述 | 表示对 VariableDataPrototype 的外部引用。 |
| 多重性 | 0..1 |
| 类型 | 对外部 VARIABLE-DATA-PROTOTYPE 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00211] |
| --- | --- |
| 参数名称 | DdsDataReaderRef |
| 父容器 | DdsServiceEventReceiver、DdsServiceFieldsFieldClientGetter、DdsServiceFieldsFieldClientSetter、DdsServiceFieldsFieldNotifierReceiver、DdsServiceFieldsFieldServerGetter、DdsServiceFieldsFieldServerSetter、DdsServiceMethodsFireAndForgetMethod、DdsServiceMethodsRequestReplyMethod |
| 描述 | 表示对 **DdsDataReader** 的引用。它是在 **Dds** 服务实例中建模接收通信路径的主要对象。 |
| 多重性 | 0..1 |
| 类型 | 对 DdsDataReader 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

[CP_SWS_Dds_CONSTR_00951] Event 接收方的 DdsDataElementRef：若 DdsServiceEventReceiver 存在，则应定义 DdsServiceEventReceiver.DdsDataElementRef。

[CP_SWS_Dds_CONSTR_00953] Event 接收方的 DdsDataReaderRef：若 DdsServiceEventReceiver 存在，则应定义 DdsServiceEventReceiver.DdsDataReaderRef。

###### 9.2.3.3.1.12.2. DdsServiceFieldsFieldClient

| SWS 条目 | [ECUC_Dds_00222] |
| --- | --- |
| 容器名称 | DdsServiceFieldsFieldClient |
| 父容器 | DdsConsumedServiceInstance |
| 描述 | 收集客户端侧处理全部 **Field** 动作所需的配置。 |
| 多重性 | 0..65535 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsServiceFieldsFieldClientGetter | 0..1 | 收集客户端侧处理全部 **Field** Getter 动作所需的配置。 |
| DdsServiceFieldsFieldClientSetter | 0..1 | 收集客户端侧处理全部 **Field** Setter 动作所需的配置。 |
| DdsServiceFieldsFieldNotifierReceiver | 0..1 | 收集客户端侧处理全部 **Field** 通知动作所需的配置。 |

###### 9.2.3.3.1.12.2.1. DdsServiceFieldsFieldNotifierReceiver

| SWS 条目 | [ECUC_Dds_00223] |
| --- | --- |
| 容器名称 | DdsServiceFieldsFieldNotifierReceiver |
| 父容器 | DdsServiceFieldsFieldClient |
| 描述 | 收集客户端侧处理全部 **Field** 通知动作所需的配置。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataElementRef | 0..1 | [ECUC_Dds_00206] |
| DdsDataReaderRef | 0..1 | [ECUC_Dds_00211] |

[CP_SWS_Dds_CONSTR_00955] Field 通知器接收方的 DdsDataElementRef：若 DdsServiceFieldsFieldNotifierReceiver 存在，则应定义 DdsServiceFieldsFieldNotifierReceiver.DdsDataElementRef。

[CP_SWS_Dds_CONSTR_00959] Field 通知器接收方的 DdsDataReaderRef：若 DdsServiceFieldsFieldNotifierReceiver 存在，则应定义 DdsServiceFieldsFieldNotifierReceiver.DdsDataReaderRef。

###### 9.2.3.3.1.12.2.2. DdsServiceFieldsFieldClientGetter

| SWS 条目 | [ECUC_Dds_00224] |
| --- | --- |
| 容器名称 | DdsServiceFieldsFieldClientGetter |
| 父容器 | DdsServiceFieldsFieldClient |
| 描述 | 收集客户端侧处理全部 **Field** Getter 动作所需的配置。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataReaderRef | 0..1 | [ECUC_Dds_00211] |
| DdsDataWriterRef | 0..1 | [ECUC_Dds_00207] |
| DdsGetOperationRef | 0..1 | [ECUC_Dds_00212] |

| SWS 条目 | [ECUC_Dds_00212] |
| --- | --- |
| 参数名称 | DdsGetOperationRef |
| 父容器 | DdsServiceFieldsFieldClientGetter、DdsServiceFieldsFieldServerGetter |
| 描述 | 表示对 ClientServerOperation 的外部引用。它建模 **Field** 中的 Get 操作。 |
| 多重性 | 0..1 |
| 类型 | 对外部 CLIENT-SERVER-OPERATION 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

###### 9.2.3.3.1.12.2.3. DdsServiceFieldsFieldClientSetter

| SWS 条目 | [ECUC_Dds_00225] |
| --- | --- |
| 容器名称 | DdsServiceFieldsFieldClientSetter |
| 父容器 | DdsServiceFieldsFieldClient |
| 描述 | 收集客户端侧处理全部 **Field** Setter 动作所需的配置。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDataReaderRef | 0..1 | [ECUC_Dds_00211] |
| DdsDataWriterRef | 0..1 | [ECUC_Dds_00207] |
| DdsSetOperationRef | 0..1 | [ECUC_Dds_00213] |

| SWS 条目 | [ECUC_Dds_00213] |
| --- | --- |
| 参数名称 | DdsSetOperationRef |
| 父容器 | DdsServiceFieldsFieldClientSetter、DdsServiceFieldsFieldServerSetter |
| 描述 | 表示对 ClientServerOperation 的外部引用。它建模 **Field** 中的 Set 操作。 |
| 多重性 | 0..1 |
| 类型 | 对外部 CLIENT-SERVER-OPERATION 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

##### 9.2.3.4. DdsDomainMulticastRtpsCollection

| SWS 条目 | [ECUC_Dds_00144] |
| --- | --- |
| 容器名称 | DdsDomainMulticastRtpsCollection |
| 父容器 | DdsConfig |
| 描述 | 用于传输用户流量的低层多播 **PDU** 集合。 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsRtpsMulticastDataTxPdu | 0..1 | 用于将数据从 **DDS** 发送到下层网络层的多播下层发送 **PDU**。 |
| DdsRtpsMulticastDataRxPdu | 0..1 | 用于将数据从下层网络层发送到 **DDS** 本身的多播接收下层 **PDU**。 |

**DdsDomainMulticastRtpsCollection** 容器对朝向下方网络层的全部用户多播低层 **PDU**（Tx 与 Rx）池进行建模。

图 10.9：DdsDomainMulticastRtpsCollection

![Figure10-9.png](Figure10-9.png)

###### 9.2.3.4.1. DdsRtpsMulticastDataTxPdu

| SWS 条目 | [ECUC_Dds_00151] |
| --- | --- |
| 容器名称 | DdsRtpsMulticastDataTxPdu |
| 父容器 | DdsDomainMulticastRtpsCollection |
| 描述 | 用于将数据从 **DDS** 发送到下层网络层的多播下层发送 **PDU**。 |

| SWS 条目 | [ECUC_Dds_00152] |
| --- | --- |
| 参数名称 | DdsRtpsMulticastDataTxPduId |
| 父容器 | DdsRtpsMulticastDataTxPdu |
| 描述 | 当前 **PDU** 的本地 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为该参数生成的符号名） |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00153] |
| --- | --- |
| 参数名称 | DdsRtpsMulticastDataTxPduRef |
| 父容器 | DdsRtpsMulticastDataTxPdu |
| 描述 | 对 **AUTOSAR ECU** 配置规范所描述的全局 **PDU** 结构中某个 **PDU** 的引用。**Dds** 模块使用该引用推导 **PDU** ID。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.4.2. DdsRtpsMulticastDataRxPdu

| SWS 条目 | [ECUC_Dds_00154] |
| --- | --- |
| 容器名称 | DdsRtpsMulticastDataRxPdu |
| 父容器 | DdsDomainMulticastRtpsCollection |
| 描述 | 用于将数据从下层网络层发送到 **DDS** 本身的多播接收下层 **PDU**。 |

| SWS 条目 | [ECUC_Dds_00155] |
| --- | --- |
| 参数名称 | DdsRtpsMulticastDataRxPduId |
| 父容器 | DdsRtpsMulticastDataRxPdu |
| 描述 | 当前 **PDU** 的本地 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为该参数生成的符号名） |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00156] |
| --- | --- |
| 参数名称 | DdsRtpsMulticastDataRxPduRef |
| 父容器 | DdsRtpsMulticastDataRxPdu |
| 描述 | 对 **AUTOSAR ECU** 配置规范所描述的全局 **PDU** 结构中某个 **PDU** 的引用。**Dds** 模块使用该引用推导 **PDU** ID。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

##### 9.2.3.5. DdsDomainDpMulticastRtpsPdusCollection

**DdsDomainDpMulticastRtpsPduCollection** 容器对用于传输 **SPDP** 发现流量的低层多播 **PDU** 池进行建模。

图 10.24：DdsDomainDpMulticastRtpsPdusCollection

![Figure10-24.png](Figure10-24.png)

| SWS 条目 | [ECUC_Dds_00188] |
| --- | --- |
| 容器名称 | DdsDomainDpMulticastRtpsPduCollection |
| 父容器 | DdsConfig |
| 描述 | 用于传输 **SPDP** 发现流量的低层多播 **PDU** 集合。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| DdsRtpsDpMulticastDataRxPdu | 0..1 | 用于从下层网络层接收服务发现数据的多播接收低层 **PDU**。 |
| DdsRtpsDpMulticastDataTxPdu | 0..1 | 用于将服务发现数据从 **DDS** 发送到下层网络层的多播低层发送 **PDU**。 |

###### 9.2.3.5.1. DdsRtpsDpMulticastDataTxPdu

| SWS 条目 | [ECUC_Dds_00189] |
| --- | --- |
| 容器名称 | DdsRtpsDpMulticastDataTxPdu |
| 父容器 | DdsDomainDpMulticastRtpsPduCollection |
| 描述 | 用于将服务发现数据从 **DDS** 发送到下层网络层的多播低层发送 **PDU**。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | true |
| 多重性配置类 | Pre-compile time：X（VARIANT-PRE-COMPILE）；Link time：-；Post-build time：X（VARIANT-POST-BUILD） |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDomainId | 1 | [ECUC_Dds_00138] |
| DdsRtpsMulticastDataTxPduId | 1 | [ECUC_Dds_00152] |
| DdsRtpsMulticastDataTxPduRef | 1 | [ECUC_Dds_00153] |
| DdsSoAdSocketConnectionRef | 0..65535 | [ECUC_Dds_00185] |

| SWS 条目 | [ECUC_Dds_00138] |
| --- | --- |
| 参数名称 | DdsDomainId |
| 说明 | 定义见 [9.2.3.3.1](#92331-ddsdomainparticipant) 中 `DdsDomainParticipant` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00152] |
| --- | --- |
| 参数名称 | DdsRtpsMulticastDataTxPduId |
| 父容器 | DdsRtpsDpMulticastDataTxPdu、DdsRtpsMulticastDataTxPdu |
| 描述 | 当前 **PDU** 的本地 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为该参数生成的符号名） |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | withAuto = true |

| SWS 条目 | [ECUC_Dds_00153] |
| --- | --- |
| 参数名称 | DdsRtpsMulticastDataTxPduRef |
| 父容器 | DdsRtpsDpMulticastDataTxPdu、DdsRtpsMulticastDataTxPdu |
| 描述 | 对 **AUTOSAR ECU** 配置规范所描述的全局 **PDU** 结构中某个 **PDU** 的引用。**Dds** 模块使用该引用推导 **PDU** ID。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| SWS 条目 | [ECUC_Dds_00185] |
| --- | --- |
| 参数名称 | DdsSoAdSocketConnectionRef |
| 说明 | 定义见 [9.2.3.3.1.1.2](#9233112-ddsrtpsdatatxpdu) 中 `DdsRtpsDataTxPdu` 下的同名参数。 |

###### 9.2.3.5.2. DdsRtpsDpMulticastDataRxPdu

| SWS 条目 | [ECUC_Dds_00190] |
| --- | --- |
| 容器名称 | DdsRtpsDpMulticastDataRxPdu |
| 父容器 | DdsDomainDpMulticastRtpsPduCollection |
| 描述 | 用于从下层网络层接收服务发现数据的多播接收低层 **PDU**。 |
| 多重性 | 0..1 |
| Post-Build 变体多重性 | true |
| 多重性配置类 | Pre-compile time：X（VARIANT-PRE-COMPILE）；Link time：-；Post-build time：X（VARIANT-POST-BUILD） |

**包含的参数**

| 参数名称 | 多重性 | ECUC ID |
| --- | --- | --- |
| DdsDomainId | 1 | [ECUC_Dds_00138] |
| DdsRtpsMulticastDataRxPduId | 1 | [ECUC_Dds_00155] |
| DdsRtpsMulticastDataRxPduRef | 1 | [ECUC_Dds_00156] |

| SWS 条目 | [ECUC_Dds_00138] |
| --- | --- |
| 参数名称 | DdsDomainId |
| 说明 | 定义见 [9.2.3.3.1](#92331-ddsdomainparticipant) 中 `DdsDomainParticipant` 下的同名参数。 |

| SWS 条目 | [ECUC_Dds_00155] |
| --- | --- |
| 参数名称 | DdsRtpsMulticastDataRxPduId |
| 父容器 | DdsRtpsDpMulticastDataRxPdu、DdsRtpsMulticastDataRxPdu |
| 描述 | 当前 **PDU** 的本地 ID。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为该参数生成的符号名） |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | withAuto = true |

| SWS 条目 | [ECUC_Dds_00156] |
| --- | --- |
| 参数名称 | DdsRtpsMulticastDataRxPduRef |
| 父容器 | DdsRtpsDpMulticastDataRxPdu、DdsRtpsMulticastDataRxPdu |
| 描述 | 对 **AUTOSAR ECU** 配置规范所描述的全局 **PDU** 结构中某个 **PDU** 的引用。**Dds** 模块使用该引用推导 **PDU** ID。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

##### 9.2.3.6. DdsQoSPolicies

该容器包含 **Dds** 模块所支持的 **QoS** 策略的配置。各 **QoS** 策略的具体语义以 [\[1\]](#ref-2) 中对应章节的定义为准。

###### 9.2.3.6.1. DdsUserData

[CP_SWS_Dds_01001] DDS USER_DATA 语义：若为特定实体（DdsDomainParticipants、DdsDataReaders 或 DdsDataWriters）配置了 **DdsUserData**（用于 **DDS USER_DATA QoS** 策略的容器），则 **Dds** 应为该实体提供用户定义的信息，以便与同一 **DDS Domain** 中的其他实体交换。用户数据信息仅通过内置 **Topic** 在 **DomainParticipant** 的上下文中分发，而不是随每条交换的消息分发。

**DdsUserDataValue** 缓冲区应按各方之间的外部约定进行静态配置，且在运行时永不修改。由于其静态配置且应用无法访问、不能修改其内容，因此不需要 **API**。

注意：**USER_DATA QoS** 的配置与含义是供应商特定的，可用于在实体之间交换任何类型的信息。其处理由 **DDS** 中间件完成，超出本文档范围。关于该 **QoS** 主题的任何细节，请以 [\[2\]](#ref-2) 的 "USER_DATA" 章为参考。

| SWS 条目 | [ECUC_Dds_00019] |
| --- | --- |
| 容器名称 | DdsUserData |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsDomainParticipantQoS |
| 描述 | 描述 **DDS** 的 **USER_DATA** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00124] |
| --- | --- |
| 参数名称 | DdsUserDataValue |
| 父容器 | DdsUserData |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**USER_DATA**" 章。 |
| 多重性 | 1 |
| 类型 | EcucStringParamDef |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.2. DdsTopicData

| SWS 条目 | [ECUC_Dds_00106] |
| --- | --- |
| 容器名称 | DdsTopicData |
| 父容器 | DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **TOPIC_DATA** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00126] |
| --- | --- |
| 参数名称 | DdsTopicDataValue |
| 父容器 | DdsTopicData |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**TOPIC_DATA**" 章。 |
| 多重性 | 1 |
| 类型 | EcucStringParamDef |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.3. DdsGroupData

| SWS 条目 | [ECUC_Dds_00024] |
| --- | --- |
| 容器名称 | DdsGroupData |
| 父容器 | DdsPublisherQoS、DdsSubscriberQoS |
| 描述 | 描述 **DDS** 的 **GROUP_DATA** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00125] |
| --- | --- |
| 参数名称 | DdsGroupDataValue |
| 父容器 | DdsGroupData |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**GROUP_DATA**" 章。 |
| 多重性 | 1 |
| 类型 | EcucStringParamDef |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.4. DdsDurability

| SWS 条目 | [ECUC_Dds_00034] |
| --- | --- |
| 容器名称 | DdsDurability |
| 父容器 | DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **DURABILITY** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00035] |
| --- | --- |
| 参数名称 | DdsDurabilityKind |
| 父容器 | DdsDurability |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DURABILITY**" 章。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | PERSISTENT（其余取值见 [\[1\]](#ref-2) "DURABILITY" 章） |
| 默认值 | VOLATILE |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.5. DdsDurabilityService

| SWS 条目 | [ECUC_Dds_00036] |
| --- | --- |
| 容器名称 | DdsDurabilityService |
| 父容器 | DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **DURABILITY_SERVICE** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00037] |
| --- | --- |
| 参数名称 | DdsDurabilityServiceCleanupDelay |
| 父容器 | DdsDurabilityService |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DURABILITY_SERVICE**" 章。时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00119] |
| --- | --- |
| 参数名称 | DdsDurabilityServiceHistoryDepth |
| 父容器 | DdsDurabilityService |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DURABILITY_SERVICE**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00038] |
| --- | --- |
| 参数名称 | DdsDurabilityServiceHistoryKind |
| 父容器 | DdsDurabilityService |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DURABILITY_SERVICE**" 章。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | KEEP_ALL、KEEP_LAST |
| 默认值 | KEEP_LAST |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00121] |
| --- | --- |
| 参数名称 | DdsDurabilityServiceMaxInstances |
| 父容器 | DdsDurabilityService |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DURABILITY_SERVICE**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00120] |
| --- | --- |
| 参数名称 | DdsDurabilityServiceMaxSamples |
| 父容器 | DdsDurabilityService |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DURABILITY_SERVICE**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00122] |
| --- | --- |
| 参数名称 | DdsDurabilityServiceMaxSamplesPerInstance |
| 父容器 | DdsDurabilityService |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DURABILITY_SERVICE**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.6. DdsPresentation

| SWS 条目 | [ECUC_Dds_00025] |
| --- | --- |
| 容器名称 | DdsPresentation |
| 父容器 | DdsPublisherQoS、DdsSubscriberQoS |
| 描述 | 描述 **DDS** 的 **PRESENTATION** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00069] |
| --- | --- |
| 参数名称 | DdsPresentationAccessScope |
| 父容器 | DdsPresentation |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**PRESENTATION**" 章。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | GROUP、INSTANCE、TOPIC |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00070] |
| --- | --- |
| 参数名称 | DdsPresentationCoherentAccess |
| 父容器 | DdsPresentation |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**PRESENTATION**" 章。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

| SWS 条目 | [ECUC_Dds_00071] |
| --- | --- |
| 参数名称 | DdsPresentationOrderedAccess |
| 父容器 | DdsPresentation |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**PRESENTATION**" 章。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

###### 9.2.3.6.7. DdsDeadline

| SWS 条目 | [ECUC_Dds_00039] |
| --- | --- |
| 容器名称 | DdsDeadline |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **DEADLINE** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00040] |
| --- | --- |
| 参数名称 | DdsDeadlinePeriod |
| 父容器 | DdsDeadline |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DEADLINE**" 章。时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.8. DdsLatencyBudget

| SWS 条目 | [ECUC_Dds_00041] |
| --- | --- |
| 容器名称 | DdsLatencyBudget |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **LATENCY_BUDGET** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00042] |
| --- | --- |
| 参数名称 | DdsLatencyBudgetDuration |
| 父容器 | DdsLatencyBudget |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**LATENCY_BUDGET**" 章。时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.9. DdsOwnership

| SWS 条目 | [ECUC_Dds_00043] |
| --- | --- |
| 容器名称 | DdsOwnership |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **OWNERSHIP** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00044] |
| --- | --- |
| 参数名称 | DdsOwnershipKind |
| 父容器 | DdsOwnership |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**OWNERSHIP**" 章。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | EXCLUSIVE、SHARED |
| 默认值 | SHARED |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.10. DdsOwnershipStrength

| SWS 条目 | [ECUC_Dds_00045] |
| --- | --- |
| 容器名称 | DdsOwnershipStrength |
| 父容器 | DdsDataWriterQoS |
| 描述 | 描述 **DDS** 的 **OWNERSHIP_STRENGTH** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00046] |
| --- | --- |
| 参数名称 | DdsOwnershipStrengthValue |
| 父容器 | DdsOwnershipStrength |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**OWNERSHIP_STRENGTH**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | 0 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.11. DdsLiveliness

| SWS 条目 | [ECUC_Dds_00047] |
| --- | --- |
| 容器名称 | DdsLiveliness |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **LIVELINESS** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00049] |
| --- | --- |
| 参数名称 | DdsLivelinessLeaseDuration |
| 父容器 | DdsLiveliness |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**LIVELINESS**" 章。时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00048] |
| --- | --- |
| 参数名称 | DdsLivenessKind |
| 父容器 | DdsLiveliness |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**LIVELINESS**" 章。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | AUTOMATIC、MANUAL_BY_PARTICIPANT、MANUAL_BY_TOPIC |
| 默认值 | AUTOMATIC |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.12. DdsTimeBasedFilter

| SWS 条目 | [ECUC_Dds_00087] |
| --- | --- |
| 容器名称 | DdsTimeBasedFilter |
| 父容器 | DdsDataReaderQoS |
| 描述 | 描述 **DDS** 的 **TIME_BASED_FILTER** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00088] |
| --- | --- |
| 参数名称 | DdsTimeBasedFilterMinimumSeparation |
| 父容器 | DdsTimeBasedFilter |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**TIME_BASED_FILTER**" 章。时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.13. DdsPartition

| SWS 条目 | [ECUC_Dds_00026] |
| --- | --- |
| 容器名称 | DdsPartition |
| 父容器 | DdsPublisherQoS、DdsSubscriberQoS |
| 描述 | 描述 **DDS** 的 **PARTITION** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00072] |
| --- | --- |
| 参数名称 | DdsPartitionName |
| 父容器 | DdsPartition |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**PARTITION**" 章。 |
| 多重性 | 1..65534 |
| 类型 | EcucStringParamDef |
| 取值范围 | - |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.14. DdsReliability

| SWS 条目 | [ECUC_Dds_00050] |
| --- | --- |
| 容器名称 | DdsReliability |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **RELIABILITY** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00051] |
| --- | --- |
| 参数名称 | DdsReliabilityKind |
| 父容器 | DdsReliability |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**RELIABILITY**" 章。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | BEST_EFFORT、RELIABLE |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00052] |
| --- | --- |
| 参数名称 | DdsReliabilityMaxBlockingTime |
| 父容器 | DdsReliability |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**RELIABILITY**" 章。时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | 0.1 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.15. DdsTransportPriority

| SWS 条目 | [ECUC_Dds_00053] |
| --- | --- |
| 容器名称 | DdsTransportPriority |
| 父容器 | DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **TRANSPORT_PRIORITY** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00054] |
| --- | --- |
| 参数名称 | DdsTransportPriorityValue |
| 父容器 | DdsTransportPriority |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**TRANSPORT_PRIORITY**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | 0 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.16. DdsLifespan

| SWS 条目 | [ECUC_Dds_00055] |
| --- | --- |
| 容器名称 | DdsLifespan |
| 父容器 | DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **LIFESPAN** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00056] |
| --- | --- |
| 参数名称 | DdsLifespanDuration |
| 父容器 | DdsLifespan |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**LIFESPAN**" 章。时间单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 65.534] |
| 默认值 | - |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.17. DdsDestinationOrder

| SWS 条目 | [ECUC_Dds_00057] |
| --- | --- |
| 容器名称 | DdsDestinationOrder |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **DESTINATION_ORDER** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00058] |
| --- | --- |
| 参数名称 | DdsDestinationOrderKind |
| 父容器 | DdsDestinationOrder |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**DESTINATION_ORDER**" 章。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | BY_RECEPTION_TIMESTAMP、BY_SOURCE_TIMESTAMP |
| 默认值 | BY_RECEPTION_TIMESTAMP |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.18. DdsHistory

| SWS 条目 | [ECUC_Dds_00059] |
| --- | --- |
| 容器名称 | DdsHistory |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **HISTORY** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00060] |
| --- | --- |
| 参数名称 | DdsHistoryKind |
| 父容器 | DdsHistory |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**HISTORY**" 章。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 取值范围 | KEEP_ALL、KEEP_LAST |
| 默认值 | KEEP_LAST |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00063] |
| --- | --- |
| 参数名称 | DdsHistoryOrderDepth |
| 父容器 | DdsHistory |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**HISTORY**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | 1 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.19. DdsResourceLimits

| SWS 条目 | [ECUC_Dds_00061] |
| --- | --- |
| 容器名称 | DdsResourceLimits |
| 父容器 | DdsDataReaderQoS、DdsDataWriterQoS、DdsTopicQoS |
| 描述 | 描述 **DDS** 的 **RESOURCE_LIMITS** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00064] |
| --- | --- |
| 参数名称 | DdsResouceLimitsMaxInstances |
| 父容器 | DdsResourceLimits |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**RESOURCE_LIMITS**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | 65534 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00062] |
| --- | --- |
| 参数名称 | DdsResouceLimitsMaxSamples |
| 父容器 | DdsResourceLimits |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**RESOURCE_LIMITS**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | 65534 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00065] |
| --- | --- |
| 参数名称 | DdsResouceLimitsMaxSamplesPerInstance |
| 父容器 | DdsResourceLimits |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**RESOURCE_LIMITS**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | 65534 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

###### 9.2.3.6.20. DdsEntityFactory

| SWS 条目 | [ECUC_Dds_00027] |
| --- | --- |
| 容器名称 | DdsEntityFactory |
| 父容器 | DdsDomainParticipantQoS、DdsPublisherQoS、DdsSubscriberQoS |
| 描述 | 描述 **DDS** 的 **ENTITY_FACTORY** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00073] |
| --- | --- |
| 参数名称 | DdsEntityFactoryAutoenableCreatedEntities |
| 父容器 | DdsEntityFactory |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**ENTITY_FACTORY**" 章。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 取值范围 | - |
| 默认值 | true |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

###### 9.2.3.6.21. DdsWriterDataLifecycle

| SWS 条目 | [ECUC_Dds_00066] |
| --- | --- |
| 容器名称 | DdsWriterDataLifecycle |
| 父容器 | DdsDataWriterQoS |
| 描述 | 描述 **DDS** 的 **WRITER_DATA_LIFECYCLE** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00067] |
| --- | --- |
| 参数名称 | DdsAutodisposeUnregisteredInstances |
| 父容器 | DdsWriterDataLifecycle |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**WRITER_DATA_LIFECYCLE**" 章。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 取值范围 | - |
| 默认值 | true |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: local |

###### 9.2.3.6.22. DdsReaderDataLifecycle

| SWS 条目 | [ECUC_Dds_00095] |
| --- | --- |
| 容器名称 | DdsReaderDataLifecycle |
| 父容器 | DdsDataReaderQoS |
| 描述 | 描述 **DDS** 的 **READER_DATA_LIFECYCLE** **QoS** 策略。 |

| SWS 条目 | [ECUC_Dds_00097] |
| --- | --- |
| 参数名称 | DdsAutopurgeDisposedSamplesDelay |
| 父容器 | DdsReaderDataLifecycle |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**READER_DATA_LIFECYCLE**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | 65534 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

| SWS 条目 | [ECUC_Dds_00096] |
| --- | --- |
| 参数名称 | DdsAutopurgeNowriterSamplesDelay |
| 父容器 | DdsReaderDataLifecycle |
| 描述 | 参见 **DDS** [\[1\]](#ref-2) 的 "**READER_DATA_LIFECYCLE**" 章。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65534 |
| 默认值 | 65534 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | scope: ECU |

### 9.3. 发布信息

详细信息请参见 [\[3, SWS BSW General\]](#ref-3) 的第 10.3 章 "发布信息（**Published Information**）"。

## B. AUTOSAR 可追溯项变更历史

请注意，本章的列表还包含在后续版本中已从规范中移除的可追溯项。这些项在文档中不会显示为超链接。

### B.1. 本文档可追溯项在 AUTOSAR R25-11 版本中的变更历史

#### B.1.1. R25-11 中新增的规范项

表 B.1：R25-11 中新增的规范项

| 编号 | 标题 |
| --- | --- |
| [CP_SWS_Dds_00720] | DdsAppDataTxPdu 元数据处理 |
| [CP_SWS_Dds_00721] | DdsRtpsDataRxPdu 元数据处理 |
| [CP_SWS_Dds_00722] | DdsDataSender 上下文中 DdsRtpsDataTxPdu 的元数据处理 |
| [CP_SWS_Dds_00723] | 单向服务元素上下文中 DdsRtpsDataTxPdu 的元数据处理 |
| [CP_SWS_Dds_00737] | 用于发现目的的 RTPS 发送 PDU |
| [CP_SWS_Dds_00738] | 用于发现目的的 RTPS 接收 PDU |
| [CP_SWS_Dds_00900] | 由 DdsServiceEventSender 对象引用的 DdsDataWriter 所引用的 DdsTopic 的配置与操作 |
| [CP_SWS_Dds_00901] | 服务器侧 Field Notifier 上下文中由 DdsDataWriter 引用的 DdsTopic 的配置与操作 |
| [CP_SWS_Dds_00902] | 由 DdsServiceEventReceiver 对象引用的 DdsDataReader 所引用的 DdsTopic 的配置与操作 |
| [CP_SWS_Dds_00903] | 客户端侧 Field Notifier 上下文中由 DdsDataReader 引用的 DdsTopic 的配置与操作 |
| [CP_SWS_Dds_00904] | 客户端侧 Request and Response Method 上下文中引用的 DdsTopic 的配置与操作 |
| [CP_SWS_Dds_00905] | 服务器侧 Request and Response Method 上下文中引用的 DdsTopic 的配置与操作 |
| [CP_SWS_Dds_00906] | 带参数的 "Fire and Forget" 方法的处理 |
| [CP_SWS_Dds_00907] | 不带参数的 "Fire and Forget" 方法的处理 |
| [CP_SWS_Dds_00908] | 客户端侧 Fields Getter/Setter 上下文中由 DdsDataWriter 或 DdsDataReader 引用的 DdsTopic 的配置与操作 |
| [CP_SWS_Dds_00909] | 服务器侧 Fields Getter/Setter 上下文中由 DdsDataWriter 或 DdsDataReader 引用的 DdsTopic 的配置与操作 |
| [CP_SWS_Dds_00921] | 双向服务接口元素上下文中 DdsAppDataRxPdu 的格式 |
| [CP_SWS_Dds_00925] | 双向服务接口元素上下文中服务器侧 DdsAppDataTxPdu 的 requestId 映射 |
| [CP_SWS_Dds_00926] | 双向服务接口元素上下文中客户端侧 DdsAppDataTxPdu 的 requestId 映射 |
| [CP_SWS_Dds_00927] | 双向服务接口元素上下文中服务器侧 DdsAppDataRxPdu 的 requestId 映射 |
| [CP_SWS_Dds_00928] | 双向服务接口元素上下文中客户端侧 DdsAppDataRxPdu 的 requestId 映射 |
| [CP_SWS_Dds_00930] | 双向服务元素上下文中服务器侧 returnValue 映射 |
| [CP_SWS_Dds_00931] | 双向服务元素上下文中客户端侧 returnValue 映射 |
| [CP_SWS_Dds_01010] | SPDP 支持 |
| [CP_SWS_Dds_01011] | SEDP 支持 |
| [CP_SWS_Dds_01012] | 动态服务实例发现支持 |
| [CP_SWS_Dds_01013] | 远程 Domain Participant 发现事件之后 Dds 的动作 |
| [CP_SWS_Dds_01014] | 远程 Domain Participant 移除事件之后 Dds 的动作 |
| [CP_SWS_Dds_01015] | 网络故障时的发现行为 |
| [CP_SWS_Dds_01019] | 设置远程 Domain Participant 地址 |
| [CP_SWS_Dds_01020] | 重置远程 Domain Participant 地址 |
| [CP_SWS_Dds_01031] | 远程 Participant 连接访问 |
| [ECUC_Dds_00183] | DdsDomainParticipantDpUnicastRtpsPduCollection 的定义 |
| [ECUC_Dds_00184] | DdsRtpsDpDataTxPdu 的定义 |
| [ECUC_Dds_00185] | DdsSoAdSocketConnectionRef 的定义 |
| [ECUC_Dds_00187] | DdsRtpsDpDataRxPdu 的定义 |
| [ECUC_Dds_00188] | DdsDomainDpMulticastRtpsPduCollection 的定义 |
| [ECUC_Dds_00189] | DdsRtpsDpMulticastDataTxPdu 的定义 |
| [ECUC_Dds_00190] | DdsRtpsDpMulticastDataRxPdu 的定义 |
| [ECUC_Dds_00191] | DdsRxQueueDpUnicastPduRef 的定义 |
| [ECUC_Dds_00192] | DdsRxQueueDpMulticastPduRef 的定义 |
| [ECUC_Dds_00193] | DdsProvidedServiceInstance 的定义 |
| [ECUC_Dds_00194] | DdsServiceInterfaceId 的定义 |
| [ECUC_Dds_00195] | DdsServiceInstanceId 的定义 |
| [ECUC_Dds_00196] | DdsResourceIdentifierType 的定义 |
| [ECUC_Dds_00197] | DdsDiscoveryType 的定义 |
| [ECUC_Dds_00198] | DdsFieldRequestTopicName 的定义 |
| [ECUC_Dds_00199] | DdsFieldReplyTopicName 的定义 |
| [ECUC_Dds_00200] | DdsMethodRequestTopicName 的定义 |
| [ECUC_Dds_00201] | DdsMethodReplyTopicName 的定义 |
| [ECUC_Dds_00202] | DdsTransportProtocol 的定义 |
| [ECUC_Dds_00203] | DdsServiceMajorVersion 的定义 |
| [ECUC_Dds_00204] | DdsServiceMinorVersion 的定义 |
| [ECUC_Dds_00205] | DdsServiceEventSender 的定义 |
| [ECUC_Dds_00206] | DdsDataElementRef 的定义 |
| [ECUC_Dds_00207] | DdsDataWriterRef 的定义 |
| [ECUC_Dds_00208] | DdsServiceFieldsFieldServer 的定义 |
| [ECUC_Dds_00209] | DdsServiceFieldsFieldNotifierSender 的定义 |
| [ECUC_Dds_00210] | DdsServiceFieldsFieldServerGetter 的定义 |
| [ECUC_Dds_00211] | DdsDataReaderRef 的定义 |
| [ECUC_Dds_00212] | DdsGetOperationRef 的定义 |
| [ECUC_Dds_00213] | DdsSetOperationRef 的定义 |
| [ECUC_Dds_00214] | DdsServiceFieldsFieldServerSetter 的定义 |
| [ECUC_Dds_00215] | DdsServiceMethodsRequestReplyMethod 的定义 |
| [ECUC_Dds_00216] | DdsOperationRef 的定义 |
| [ECUC_Dds_00217] | DdsServiceMethodsFireAndForgetMethod 的定义 |
| [ECUC_Dds_00218] | DdsTriggerRef 的定义 |
| [ECUC_Dds_00219] | DdsConsumedServiceInstance 的定义 |
| [ECUC_Dds_00220] | DdsRequiredServiceInstanceId 的定义 |
| [ECUC_Dds_00221] | DdsServiceEventReceiver 的定义 |
| [ECUC_Dds_00222] | DdsServiceFieldsFieldClient 的定义 |
| [ECUC_Dds_00223] | DdsServiceFieldsFieldNotifierReceiver 的定义 |
| [ECUC_Dds_00224] | DdsServiceFieldsFieldClientGetter 的定义 |
| [ECUC_Dds_00225] | DdsServiceFieldsFieldClientSetter 的定义 |
| [ECUC_Dds_00228] | DdsParticipantLeaseDuration 的定义 |
| [ECUC_Dds_00229] | DdsSpdpResendPeriod 的定义 |

#### B.1.2. R25-11 中变更的规范项

表 B.2：R25-11 中变更的规范项

| 编号 | 标题 |
| --- | --- |
| [CP_SWS_Dds_00852] | Dds_Transmit —— 错误条件 |
| [ECUC_Dds_00005] | DdsConfig 的定义 |
| [ECUC_Dds_00012] | DdsDomainParticipant 的定义 |

#### B.1.3. R25-11 中删除的规范项

无。

#### B.1.4. R25-11 中新增的约束

表 B.3：R25-11 中新增的约束

| 编号 | 标题 |
| --- | --- |
| [CP_SWS_Dds_CONSTR_00950] | Event 发送方的 DdsDataElementRef |
| [CP_SWS_Dds_CONSTR_00951] | Event 接收方的 DdsDataElementRef |
| [CP_SWS_Dds_CONSTR_00952] | Event 发送方的 DdsDataWriterRef |
| [CP_SWS_Dds_CONSTR_00953] | Event 接收方的 DdsDataReaderRef |
| [CP_SWS_Dds_CONSTR_00954] | Field 通知器发送方的 DdsDataElementRef |
| [CP_SWS_Dds_CONSTR_00955] | Field 通知器接收方的 DdsDataElementRef |
| [CP_SWS_Dds_CONSTR_00956] | Fire and Forget 方法的 DdsDataElementRef |
| [CP_SWS_Dds_CONSTR_00957] | Fire and Forget 方法的 DdsTriggerRef |
| [CP_SWS_Dds_CONSTR_00958] | Field 通知器发送方的 DdsDataWriterRef |
| [CP_SWS_Dds_CONSTR_00959] | Field 通知器接收方的 DdsDataReaderRef |
| [CP_SWS_Dds_CONSTR_00960] | 服务接口元素中使用的 DdsDataWriter |
| [CP_SWS_Dds_CONSTR_00961] | 服务接口元素中使用的 DdsDataReader |
| [CP_SWS_Dds_CONSTR_00970] | DdsDomainParticipant 只能聚合一个 DdsProvidedServiceInstance |
| [CP_SWS_Dds_CONSTR_00971] | DdsDomainParticipant 只能聚合一个 DdsConsumedServiceInstance |

#### B.1.5. R25-11 中变更的约束

无。

#### B.1.6. R25-11 中删除的约束

表 B.4：R25-11 中删除的约束

| 编号 | 标题 |
| --- | --- |
| [CP_SWS_Dds_CONSTR_00725] | 不进行数据序列化 |

## 10. 引用的元类

为完整起见，本章包含一组类表，表示在本文档上下文中提及、但未直接包含在具体元模型语义描述范围内的元类（**meta-class**）。

### 10.1. ApplicationError

| 项目 | 内容 |
| --- | --- |
| 类 | `ApplicationError` |
| 说明 | 这是与 **AUTOSAR** 接口的元素相关联的用户自定义错误。它特定于 **AUTOSAR** 软件组件所提供的特定功能或服务。 |
| 基类 | `ARObject`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `ClientServerInterface.possibleError` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `errorCode` | `Integer` | 0..1 | attr | **RTE** 生成器被迫将该值分配给相应的错误符号。注意，对于错误码，某些范围是预定义的（参见 **RTE** 规范）。 |

### 10.2. ArgumentDataPrototype

| 项目 | 内容 |
| --- | --- |
| 类 | `ArgumentDataPrototype` |
| 说明 | 操作的参数，携带方向和实现信息。 |
| 基类 | `ARObject`、`AtpFeature`、`AtpPrototype`、`AutosarDataPrototype`、`DataPrototype`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `AtpClassifier.atpFeature`、`ClientServerOperation.argument` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `direction` | `ArgumentDirectionEnum` | 0..1 | attr | 该属性规定参数的方向。 |
| `serverArgumentImplPolicy` | `ServerArgumentImplPolicyEnum` | 0..1 | attr | 定义服务器 `RunnableEntity` 的参数类型如何实现。若未定义该属性，其语义等同于：对原始类型与结构，将该属性设置为 `useArgumentType`。 |

### 10.3. ClientServerInterface

| 项目 | 内容 |
| --- | --- |
| 类 | `ClientServerInterface` |
| 说明 | 客户端/服务器接口声明可由客户端在服务器上调用的若干操作。标签：`atp.recommendedPackage=PortInterfaces` |
| 基类 | `ARElement`、`ARObject`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`PortInterface`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `operation` | `ClientServerOperation` | * | aggr | 此 `ClientServerInterface` 的 `ClientServerOperation`。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=operation.shortName, operation.variationPoint.shortLabel`，`vh.latestBindingTime=blueprintDerivationTime`。此属性仅由 **AUTOSAR Classic Platform** 使用。 |
| `possibleError` | `ApplicationError` | * | aggr | 作为此接口一部分定义的应用错误。 |

### 10.4. ClientServerOperation

| 项目 | 内容 |
| --- | --- |
| 类 | `ClientServerOperation` |
| 说明 | 在客户端/服务器接口范围内声明的操作。 |
| 基类 | `ARObject`、`AtpClassifier`、`AtpFeature`、`AtpStructureElement`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `ApplicationInterface.command`、`AtpClassifier.atpFeature`、`ClientServerInterface.operation`、`DiagnosticDataElementInterface.read`、`DiagnosticDataIdentifierInterface.read`、`DiagnosticDataIdentifierInterface.write`、`DiagnosticExtendedDataRecordInterface.provide`、`DiagnosticRoutineInterface.requestResult`、`DiagnosticRoutineInterface.start`、`DiagnosticRoutineInterface.stop`、`PhmRecoveryActionInterface.recovery`、`ServiceInterface.method` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `argument`（有序） | `ArgumentDataPrototype` | * | aggr | 此 `ClientServerOperation` 的参数。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=argument.shortName, argument.variationPoint.shortLabel`，`vh.latestBindingTime=blueprintDerivationTime` |
| `diagArgIntegrity` | `Boolean` | 0..1 | attr | 该属性仅应用于诊断例程的实现，以支持输入参数与输出参数分配在共享缓冲区中、对输出参数的试探性写操作可能意外覆盖输入参数的情形。该情形可能出现在分片执行期间，或输出参数为数组（按引用调用）时。值为 `true` 表示该 `ClientServerOperation` 知晓共享缓冲区的使用，并采取预防措施避免意外覆盖输入参数。若该属性不存在或设置为 `false`，则 `ClientServerOperation` 无需考虑共享缓冲区的使用。此属性仅由 **AUTOSAR Classic Platform** 使用。 |
| `possibleError` | `ApplicationError` | * | ref | 所引用操作可能引发的错误。此属性仅由 **AUTOSAR Classic Platform** 使用。 |

### 10.5. Collection

| 项目 | 内容 |
| --- | --- |
| 类 | `Collection` |
| 说明 | 该元类规定一组元素的集合。集合可用于为一组元素表达附加方面。注意，`Collection` 是 `ARElement`，因此即使不明显，它也适用于例如 `EvaluatedVariant`。通常 `Collection` 的类别为 `SET`。另一方面，集合也可表达元素之间的任意关系，这由类别 `RELATION` 表示（另见 [TPS_GST_00347]）。此时，该集合表示从 `sourceElement` 到 `targetElement`、角色为 `role` 的关联。标签：`atp.recommendedPackage=Collections` |
| 基类 | `ARElement`、`ARObject`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `autoCollect` | `AutoCollectEnum` | 0..1 | attr | 该属性反映所引用对象在多大程度上属于该集合。标签：`xml.sequenceOffset=20` |
| `collectedInstance` | `AtpFeature` | * | iref | 该实例引用支持特定实例属于该集合的用例。标签：`xml.sequenceOffset=60`。InstanceRef 由 `AnyInstanceRef` 实现。 |
| `collectionSemantics` | `NameToken` | 0..1 | attr | 提供根据预期用例表达 `Collection` 语义的能力。`collectionSemantics` 以 `NameToken` 指定，且必须由所有相关方达成一致。标签：`xml.sequenceOffset=25` |
| `element` | `Identifiable` | * | ref | 集合中的元素。注意 `Collection` 本身是可收集的，因此集合可以嵌套。在 `category="RELATION"` 的情况下，它表示关系的目标端。标签：`xml.sequenceOffset=40` |
| `elementRole` | `Identifier` | 0..1 | attr | 该属性允许表示集合的特定角色。注意适用语义应由双方共同商定；特别是它表示 `element` 在 `sourceElement` 上下文中的角色。标签：`xml.sequenceOffset=30` |
| `sourceElement` | `Identifiable` | * | ref | 仅当 `Category = "RELATION"` 时使用。表示关系的源。标签：`xml.sequenceOffset=50` |
| `sourceInstance` | `AtpFeature` | * | iref | 仅当 `Category = "RELATION"` 时使用。表示关系的源实例。标签：`xml.sequenceOffset=70`。InstanceRef 由 `AnyInstanceRef` 实现。 |

### 10.6. DdsCpConsumedServiceInstance

| 项目 | 内容 |
| --- | --- |
| 类 | `DdsCpConsumedServiceInstance` |
| 说明 | 该元类表示在 **DDS** 之上的具体实现中描述已消费（所需）服务实例的存在性与配置的能力。标签：`atp.Status=candidate` |
| 基类 | `ARObject`、`AbstractServiceInstance`、`DdsCpServiceInstance`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `ServiceInstanceCollectionSet.serviceInstance` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `consumedEvent` | `DdsServiceInstanceEventCp` | * | aggr | 已消费事件的集合。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=consumedEvent.shortName, consumedEvent.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=postBuild` |
| `consumedField` | `DdsServiceInstanceFieldCp` | * | aggr | 已消费字段的集合。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=consumedField.shortName, consumedField.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=postBuild` |
| `consumedOperation` | `DdsServiceInstanceOperationCp` | * | aggr | 已消费操作的集合。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=consumedOperation.shortName, consumedOperation.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=postBuild` |
| `localUnicastAddress` | `ApplicationEndpoint` | 0..1 | ref | 消费该服务的本地地址。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=localUnicastAddress.applicationEndpoint, localUnicastAddress.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=systemDesignTime`，`xml.namePlural=LOCAL-UNICAST-ADDRESSES` |
| `requiredServiceInstanceId` | `PositiveInteger` | 0..1 | attr | 该属性描述所需的服务实例 ID。标签：`atp.Status=candidate` |
| `staticRemoteMulticastAddress` | `ApplicationEndpoint` | 0..1 | ref | 该引用定义服务提供方的远程多播地址。仅当服务器的远程多播地址由配置确定而非在运行时确定时，才应使用该引用。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=staticRemoteMulticastAddress.applicationEndpoint, staticRemoteMulticastAddress.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=systemDesignTime`，`xml.namePlural=STATIC-REMOTE-MULTICAST-ADDRESSES` |
| `staticRemoteUnicastAddress` | `ApplicationEndpoint` | 0..1 | ref | 该引用定义服务提供方的远程单播地址。仅当服务器的远程单播地址由配置确定而非在运行时确定时，才应使用该引用。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=staticRemoteUnicastAddress.applicationEndpoint, staticRemoteUnicastAddress.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=systemDesignTime`，`xml.namePlural=STATIC-REMOTE-UNICAST-ADDRESSES` |

### 10.7. DdsCpProvidedServiceInstance

| 项目 | 内容 |
| --- | --- |
| 类 | `DdsCpProvidedServiceInstance` |
| 说明 | 该元类表示在 **DDS** 之上的具体实现中描述已提供服务实例的存在性与配置的能力。标签：`atp.Status=candidate` |
| 基类 | `ARObject`、`AbstractServiceInstance`、`DdsCpServiceInstance`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `ServiceInstanceCollectionSet.serviceInstance` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `localUnicastAddress` | `ApplicationEndpoint` | 0..1 | ref | 提供该服务的本地地址。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=localUnicastAddress.applicationEndpoint, localUnicastAddress.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=systemDesignTime`，`xml.namePlural=LOCAL-UNICAST-ADDRESSES` |
| `providedEvent` | `DdsServiceInstanceEventCp` | * | aggr | 已提供事件的集合。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=providedEvent.shortName, providedEvent.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=postBuild` |
| `providedField` | `DdsServiceInstanceFieldCp` | * | aggr | 已提供字段的集合。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=providedField.shortName, providedField.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=postBuild` |
| `providedOperation` | `DdsServiceInstanceOperationCp` | * | aggr | 已提供操作的集合。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=providedOperation.shortName, providedOperation.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=postBuild` |
| `providedServiceInstanceId` | `PositiveInteger` | 0..1 | attr | 该属性描述已提供的服务实例 ID。标签：`atp.Status=candidate` |
| `staticRemoteMulticastAddress` | `ApplicationEndpoint` | 0..1 | ref | 该引用定义服务消费者的远程多播地址。仅当客户端的远程多播地址由配置确定而非在运行时确定时，才应使用该引用。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=staticRemoteMulticastAddress.applicationEndpoint, staticRemoteMulticastAddress.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=systemDesignTime`，`xml.namePlural=STATIC-REMOTE-MULTICAST-ADDRESSES` |
| `staticRemoteUnicastAddress` | `ApplicationEndpoint` | * | ref | 该引用定义服务消费者的远程单播地址。仅当客户端的远程单播地址由配置确定而非在运行时确定时，才应使用该引用。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=staticRemoteUnicastAddress.applicationEndpoint, staticRemoteUnicastAddress.variationPoint.shortLabel`，`atp.Status=candidate`，`vh.latestBindingTime=systemDesignTime`，`xml.namePlural=STATIC-REMOTE-UNICAST-ADDRESSES` |

### 10.8. ISignalIPdu

| 项目 | 内容 |
| --- | --- |
| 类 | `ISignalIPdu` |
| 说明 | 表示由 **Com** 处理的 IPdu。在 **AUTOSAR COM** 中组装和拆解的 `ISignalIPdu` 由一个或多个信号组成。在不执行复用的情况下，该 IPdu 被路由到接口层或从接口层路由。每个 IPdu 最多允许一个动态长度信号。标签：`atp.recommendedPackage=Pdus` |
| 基类 | `ARElement`、`ARObject`、`CollectableElement`、`FibexElement`、`IPdu`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Pdu`、`Referrable`、`UploadableDesignElement`、`UploadablePackageElement` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `iPduTimingSpecification` | `IPduTiming` | 0..1 | aggr | **Com** IPdu 的时序规范（传输模式）。该信息在系统提取中对发送方是必需的，对接收方可省略。`atpVariation`：**PDU** 的时序可以变化。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=iPduTimingSpecification, iPduTimingSpecification.variationPoint.shortLabel`，`vh.latestBindingTime=postBuild` |
| `iSignalToPduMapping` | `ISignalToIPduMapping` | * | aggr | 定义该 SignalIPdu 中所包含的 SignalToIPduMapping。`atpVariation`：**PDU** 的内容可以变化。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=iSignalToPduMapping.shortName, iSignalToPduMapping.variationPoint.shortLabel`，`vh.latestBindingTime=postBuild` |
| `unusedBitPattern` | `Integer` | 0..1 | attr | **AUTOSAR COM** 与 **AUTOSAR IPDUM** 使用该位模式填充 IPDU 中未使用的区域。该属性是避免未定义行为的必需属性。该字节模式将在整个 IPdu 中重复。 |

### 10.9. ImplementationDataType

| 项目 | 内容 |
| --- | --- |
| 类 | `ImplementationDataType` |
| 说明 | 描述实现层面可复用的数据类型，通常对应 C 代码中的 `typedef`。标签：`atp.recommendedPackage=ImplementationDataTypes` |
| 基类 | `ARElement`、`ARObject`、`AbstractImplementationDataType`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`AutosarDataType`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dynamicArraySizeProfile` | `String` | 0..1 | attr | 当该数据类型为可变尺寸数组时，规定数组所遵循的档案。 |
| `isStructWithOptionalElement` | `Boolean` | 0..1 | attr | 仅当属性 `category` 设置为 `STRUCTURE` 时有效。若设为 `true`，表示该 `ImplementationDataType` 创建时意图将结构中至少一个元素定义为可选。 |
| `subElement`（有序） | `ImplementationDataTypeElement` | * | aggr | 规定数组、结构或联合数据类型的元素。`ImplementationDataTypeElement` 的聚合受可变性约束，以支持表示结构的 `ImplementationDataType` 内部元素的条件存在。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=subElement.shortName, subElement.variationPoint.shortLabel`，`vh.latestBindingTime=preCompileTime` |
| `symbolProps` | `SymbolProps` | 0..1 | aggr | 表示该 `ImplementationDataType` 的 `SymbolProps`。构造型：`atpSplitable`。标签：`atp.Splitkey=symbolProps.shortName` |
| `typeEmitter` | `NameToken` | 0..1 | attr | 该属性用于控制 **AUTOSAR** 工具链的哪一部分应触发数据类型定义。 |

### 10.10. PortInterface

| 项目 | 内容 |
| --- | --- |
| 类 | `PortInterface`（抽象） |
| 说明 | 软件组件端口所提供或所需的接口的抽象基类。 |
| 基类 | `ARElement`、`ARObject`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Referrable` |
| 子类 | `ClientServerInterface`、`DataInterface`、`ModeSwitchInterface`、`TriggerInterface` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `isService` | `Boolean` | 0..1 | attr | 若该 `PortInterface` 用于以下组件（`ApplicationSwComponentType`、`ServiceProxySwComponentType`、`SensorActuatorSwComponentType`、`ComplexDeviceDriverSwComponentType`、`ServiceSwComponentType`、`EcuAbstractionSwComponentType`）与位于同一 ECU 上的 `ServiceSwComponentType`（即 **AUTOSAR** 服务）之间的通信，则设置该标志；否则不设置。构造型：`atpVariation`。标签：`vh.latestBindingTime=blueprintDerivationTime`。此属性仅由 **AUTOSAR Classic Platform** 使用。 |
| `serviceKind` | `ServiceProviderEnum` | 0..1 | attr | 该属性提供有关所应用服务性质的更多细节。此属性仅由 **AUTOSAR Classic Platform** 使用。 |

### 10.11. SenderReceiverInterface

| 项目 | 内容 |
| --- | --- |
| 类 | `SenderReceiverInterface` |
| 说明 | 发送方/接收方接口声明若干要发送和接收的数据元素。标签：`atp.recommendedPackage=PortInterfaces` |
| 基类 | `ARElement`、`ARObject`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`CollectableElement`、`DataInterface`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`PortInterface`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dataElement` | `VariableDataPrototype` | * | aggr | 此 `SenderReceiverInterface` 的数据元素。 |
| `invalidationPolicy` | `InvalidationPolicy` | * | aggr | 针对特定 `dataElement` 的失效策略。 |
| `metaDataItemSet` | `MetaDataItemSet` | * | aggr | 该聚合定义与所属 `SenderReceiverInterface` 的 `dataElement` 相关联的固定元数据项集合。 |

### 10.12. SystemSignal

| 项目 | 内容 |
| --- | --- |
| 类 | `SystemSignal` |
| 说明 | 系统信号表示通信系统对驻留在不同 ECU 上的软件组件之间交换数据的视图。系统信号允许以扁平结构表示该通信：对于相连软件组件实例所发送和接收的每个数据元素原型，恰好定义一个系统信号。标签：`atp.recommendedPackage=SystemSignals` |
| 基类 | `ARElement`、`ARObject`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `dynamicLength` | `Boolean` | 0..1 | attr | 动态长度信号的长度在运行时可变；配置中仅规定此类信号的最大长度（`ISignal` 元素中的 `length` 属性）。 |
| `physicalProps` | `SwDataDefProps` | 0..1 | aggr | 物理表示的规范。构造型：`atpSplitable`。标签：`atp.Splitkey=physicalProps` |

### 10.13. TransformationTechnology

| 项目 | 内容 |
| --- | --- |
| 类 | `TransformationTechnology` |
| 说明 | `TransformationTechnology` 是转换器链中的一个转换器。标签：`xml.namePlural=TRANSFORMATION-TECHNOLOGIES` |
| 基类 | `ARObject`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `DataTransformationSet.transformationTechnology` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `bufferProperties` | `BufferProperties` | 0..1 | aggr | 必需 `BufferProperties` 的聚合。 |
| `hasInternalState` | `Boolean` | 0..1 | attr | 该属性定义转换器是否具有内部状态。 |
| `needsOriginalData` | `Boolean` | 0..1 | attr | 规定该转换器是否可访问 **SWC** 的原始数据。 |
| `protocol` | `String` | 0..1 | attr | 规定该转换器所实现的协议。 |
| `transformationDescription` | `TransformationDescription` | 0..1 | aggr | 转换器可通过转换器特定参数进行配置，这些参数由 `TransformationDescription` 表示。构造型：`atpSplitable`；`atpVariation`。标签：`atp.Splitkey=transformationDescription, transformationDescription.variationPoint.shortLabel`，`vh.latestBindingTime=postBuild` |
| `transformerClass` | `TransformerClassEnum` | 0..1 | attr | 规定该转换器属于哪个转换器类。 |
| `version` | `String` | 0..1 | attr | 所实现协议的版本。 |

### 10.14. Trigger

| 项目 | 内容 |
| --- | --- |
| 类 | `Trigger` |
| 说明 | 在给定上下文中提供（即释放）或需要（即用于激活某项内容）的触发器。 |
| 基类 | `ARObject`、`AtpClassifier`、`AtpFeature`、`AtpStructureElement`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `AtpClassifier.atpFeature`、`BswModuleDescription.releasedTrigger`、`BswModuleDescription.requiredTrigger`、`ServiceInterface.trigger`、`TriggerInterface.trigger` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `swImplPolicy` | `SwImplPolicyEnum` | 0..1 | attr | 当设置为 `queued` 时，该属性允许对触发器进行排队处理。此属性仅由 **AUTOSAR Classic Platform** 使用。 |
| `triggerPeriod` | `MultidimensionalTime` | 0..1 | aggr | 在周期驱动（时间或角度）的外部触发情形下，可选地定义周期。此属性仅由 **AUTOSAR Classic Platform** 使用。 |

### 10.15. TriggerInterface

| 项目 | 内容 |
| --- | --- |
| 类 | `TriggerInterface` |
| 说明 | 触发器接口声明可由触发源发送的若干触发器。标签：`atp.recommendedPackage=PortInterfaces` |
| 基类 | `ARElement`、`ARObject`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpType`、`CollectableElement`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`PortInterface`、`Referrable` |
| 聚合自 | `ARPackage.element` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `trigger` | `Trigger` | * | aggr | 此触发器接口的 `Trigger`。 |

### 10.16. VariableDataPrototype

| 项目 | 内容 |
| --- | --- |
| 类 | `VariableDataPrototype` |
| 说明 | `VariableDataPrototype` 表示应用软件层通常可修改的、形式化的通用信息片段。`VariableDataPrototype` 用于多种上下文，具体上下文赋予原本通用的 `VariableDataPrototype` 特定语义。 |
| 基类 | `ARObject`、`AtpFeature`、`AtpPrototype`、`AutosarDataPrototype`、`DataPrototype`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `ApplicationInterface.indication`、`AtpClassifier.atpFeature`、`BswInternalBehavior.arTypedPerInstanceMemory`、`BswModuleDescription.providedData`、`BswModuleDescription.requiredData`、`BulkNvDataDescriptor.bulkNvBlock`、`DiagnosticSovdAccessArgument.contentObject`、`InternalBehavior.staticMemory`、`NvBlockDescriptor.ramBlock`、`NvDataInterface.nvData`、`SenderReceiverInterface.dataElement`、`ServiceInterface.event`、`SwcInternalBehavior.arTypedPerInstanceMemory`、`SwcInternalBehavior.explicitInterRunnableVariable`、`SwcInternalBehavior.implicitInterRunnableVariable` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `initValue` | `ValueSpecification` | 0..1 | aggr | 规定 `VariableDataPrototype` 的初始值。 |

## 11. 服务接口元素详述

本节汇总 **Event** 在 **AUTOSAR** 经典分层架构中的处理方式，遵循 [13，第 10.1.1 节] 规定的 Service Interface 到 PortInterface 的映射。

### 11.1. 事件

图 D.1 汇总了 **Event** 在 **AUTOSAR** 经典分层架构中的处理方式。

图 D.1：使用 **Dds** 的 **Event** 架构实现

![FigureD-1.png](FigureD-1.png)

在这种情况下，**Dds** 甚至可以使用 **DdsTopicImplementationType** 从原始数据执行转换。这与数据导向通信路径所使用的行为相同。

注意：图中 **DdsXf** 框以“灰色”显示，表示该模块可能存在也可能不存在。基本上，唯一不能使用 **DdsXf** 的用例，是使用 **Com** 并采用以字节数组为类型的 VariableDataPrototype 的 SenderReceiverInterface。

### 11.2. 方法

本节汇总 **Method** 在 **AUTOSAR** 经典分层架构中的处理方式。

更多细节另请参见 [13，第 10.1.2 节]。

#### 11.2.1. 请求和响应方法

在 **Dds** 模块中，服务接口的请求和响应 **Method** 按照 [\[14\]](#ref-14) 中描述的 **DDS-RPC** 标准实现。

图 D.2 给出了该架构。

图 D.2：使用 **Dds** 的 **Method** 架构实现

![FigureD-2.png](FigureD-2.png)

#### 11.2.2. 带参数的 Fire and Forget 方法

带参数的 Fire and Forget 方法与第 11.2.1 节所述方法的主要区别在于：前者不期望来自服务器的响应。

图 D.3 给出了该架构。

图 D.3：带参数的 Fire and Forget 方法的架构实现

![FigureD-3.png](FigureD-3.png)

#### 11.2.3. 不带参数的 Fire and Forget 方法

图 D.4：不带参数的 Fire and Forget 方法的架构实现

![FigureD-4.png](FigureD-4.png)

不带参数的 Fire and Forget 方法是第 11.2.2 节所述 Fire and Forget 方法的特例。在 **AUTOSAR** 经典平台中，此类行为通过 TriggerInterface 实现。作为触发源的客户端 **SW-C** 向作为触发汇的服务器 **SW-C** 发送服务请求。

### 11.3. 字段

从功能角度看，**Field** 混合了 **Event** 与 **Method** 的通信范式。图 D.5、图 D.6、图 D.7 展示了 **Field** 在 **AUTOSAR** 经典分层架构中的处理方式。

这些图分别描述：**Field Notifier**、**Field Getter** 与 **Field Setter**。

更多细节请参见 [13，第 10.1.4 节]。

图 D.5：使用 **Dds** 的 **Field Notifier** 架构实现

![FigureD-5.png](FigureD-5.png)

图 D.6：使用 **Dds** 的 **Field Getter** 架构实现

![FigureD-6.png](FigureD-6.png)

图 D.7：使用 **Dds** 的 **Field Setter** 架构实现

![FigureD-7.png](FigureD-7.png)

## 12. 双向服务接口元素功能通信方案（RTE、DdsXf、Dds、SoAd）

为了将 **DDS** 中间件与 **AUTOSAR CP** 的 ClientServerInterface 通信样式对接，**Dds** 需要将 requestId 与 returnValue 映射到 **DDS** 中间件资源，反之亦然。

关于 requestId：在客户端侧，**Dds** 期望在 **DdsAppDataTxPdu** 中获取 requestId，必须将其映射到发出的 **DdsRtpsDataTxPdu** 中；随后还必须从响应的 **DdsRtpsDataRxPdu** 执行反向映射，并提取 **RTE** 识别正确服务实例所需的 requestId。

同样，在服务器侧，**Dds** 必须从接收到的请求 **DdsRtpsDataRxPdu** 中提取 requestId，并将其映射到发出的 **DdsAppDataRxPdu** 中。

图 E.1 给出了客户端侧 Request and Response Method 的映射示例。

图 E.1：客户端侧将 requestId 映射到内部 **DDS** 中间件资源

![FigureE-1.png](FigureE-1.png)

注意：requestId 应由 **RTE** 生成的 `TransactionHandle` 填充。它允许客户端区分对同一方法的多次调用。因此，requestId 仅需对单个客户端与服务器的组合唯一。生成响应消息时，服务器必须将 requestId 从请求复制到响应消息中。这使客户端能够在有多个未完成请求的情况下，将响应映射到所发出的请求。

returnValue 应由服务器侧所执行 ClientServerOperation 的 `ApplicationError` 填充。

## 13. 示例

### 13.1. 传输层配置

无论场景是完全静态还是动态，传输层以及更一般地，确保通过由 **RTPS PDU** 组成的接口与 **Dds** 连通所需的整个配置，都是关键要素。一旦 **SoAd** 能够为每个远程 **Domain Participant** 提供所有必要连接，**Dds** 就必须精确定义 **DdsRtpsDataTxPdu** 与目标远程 **Participant** 之间的关系。

以下示例说明了一些可能的配置。

在第一个示例中，必须作出以下假设：

* 在某个 **DdsDomainParticipant** 中，只有一个 **DdsRtpsDataTxPdu** 通过 **PduR** 以直通方式连接到某个 **SoAdPduRoute**。
* 上一点中定义的 **SoAdPduRoute** 是该 **DdsDomainParticipant** 所使用的 **SoAdConnectionGroup** 所拥有的唯一路由。
* 该 **SoAdPduRoute** 聚合的 **SoAdPduRouteDest** 数量应大于或等于可处理的最大远程 **Domain Participant** 数量。
* **DdsDataSender** 与单向服务接口元素应按 [CP_SWS_Dds_00722]、[CP_SWS_Dds_00723] 使用 **MetaData**。

图 F.1 给出了按上述规则使用单播用户流量与多播发现流量的典型 **SoAd** 配置示例。

图 F.1：仅使用一个 **DdsRtpsDataTxPdu** 覆盖全部 **SoAdConnection** 的 **SoAd** 配置示例

![FigureF-1.png](FigureF-1.png)

图 F.2 给出了使用多个 **DdsRtpsDataTxPdu** 的另一示例。**DdsRtpsDataTxPdu01** 只能处理 **SoConnId01** 与 **SoConnId02**，而 **DdsRtpsDataTxPdu02** 可以处理 **SoConnId03**，因此 **Dds** 应知道使用哪个合适的 **DdsRtpsDataTxPdu** 来到达所需的远程 **Domain Participant**。

图 F.2：使用一对 **DdsRtpsDataTxPdu** 的 **SoAd** 配置示例

![FigureF-2.png](FigureF-2.png)

解决该问题最通用的方法，是在通用 **DdsRtpsDataTxPdu** 与用于传输的 **SoAdConnection** 之间建立直接链接。这样，**Dds** 就能访问并在必要时修改该 **SoAdConnection** 的配置。

图 F.3：使用直接引用、包含一对 **DdsRtpsDataTxPdu** 的 **SoAd** 配置示例

![FigureF-3.png](FigureF-3.png)

#### 13.1.1. 发现连接配置

本章说明发现连接的一种可能配置，并简要提及完整发现过程的典型行为：用户流量与 **SEDP** 流量通过单播连接处理，而 **SPDP** 流量通过默认 **DDS** 多播组 [\[8\]](#ref-8) 传输。

发现过程的初始阶段由 **Simple Participant Discovery Protocol**（**SPDP**）处理，它负责检测与指定 `domainId` 关联的所有活动节点。通信初始化通过静态预配置的多播接口完成，该接口由 `SocketConnectionMultiSoConnIdMulti` 标识，并使用由 **PDU** 对 `SedpMultiRtpsRxPdu`、`SedpMultiRtpsTxPdu` 定义的传输通道。

一个通用本地 **DdsDomainParticipant** 将针对特定 `domainId` 的通告消息发送到为 **SPDP** 配置的多播组（`239.255.0.1`）。该消息包含一组 **IP** 地址与端口（称为 **locator**），远程参与者可使用这些定位符与发起通告的参与者建立通信（在本例中，定位符列表包含两对地址：用于用户流量的 `192.168.0.1:7411`，以及后续 **SEDP** 过程所需的 `192.168.0.1:7410`）。

收到发现信息后，本地参与者评估与远程参与者的兼容性。若双方共享相同的 **DdsTopic** 以及至少一个兼容的分区，则视为有效匹配。若未找到匹配，则丢弃发现数据，该远程参与者不会在本地上下文中被视为活动。

一旦两个参与者相互发现，**SEDP**（**Simple Endpoint Discovery Protocol**）阶段开始，使 **DataWriter** 与 **DataReader** 能够相互识别。在此阶段，建立 **SEDP UDP** 流量所需的单播连接。

当检测到远程 **DataWriter** 或 **DataReader** 时，**DDS** 参与者检查本地应用是否包含相应实体。仅当满足以下条件时，本地与远程实体之间的匹配才有效：**DataReader** 与 **DataWriter** 共享相同的 **DdsTopic**、使用相同的数据类型，并且具有兼容的 **DdsDataWriterQoS**、**DdsDataReaderQoS**。

仅当两个应用都已将其各自的本地实体链接到匹配的远程实体时，本地 **DdsDataWriter**/**DdsDataReader** 与远程 **DataReader**/**DataWriter** 之间才能通信。换言之，需要双方就连接达成一致。在此阶段结束时，与用户流量相关的单播连接即建立。

图 F.4：**SPDP** 与 **SEDP** 连接的 **SoAd** 配置示例

![FigureF-4.png](FigureF-4.png)

图 F.5：发现连接

![FigureF-5.png](FigureF-5.png)

### 13.2. SOME/IP 与 DDS 混合架构

**SOME/IP** 与 **DDS** 协议可以共存，为面向服务的通信提供两种不同方法。

图 F.6 从服务器 **SW-C** 的角度展示了依赖 **SOME/IP** 与 **Dds** 模块的 **AUTOSAR** 经典平台 ECU 间通信栈架构。

单个 ClientServerInterface 映射应管理两对 **SystemSignal**，每个 **TransformationTechnology** 一对。这样，单个 **SW-C** 就能处理来自 **SOME/IP** 与 **DDS** 客户端的服务请求。

图 F.6：服务器侧：使用 **SOME/IP** 与 **DDS** 的架构

![FigureF-6.png](FigureF-6.png)

图 F.7 展示了两次 **Method** 调用的情况。

**SOME/IP** 客户端请求的通信路径以白色高亮显示，来自 **DDS** 客户端的路径以黄色高亮显示。它们在不同的 &lt;IP 地址, 端口&gt; 对上接收，路径选择通过 **PDU** 静态完成。由 **RTE** 选择响应的适当路径。

图 F.7：服务器侧：响应路径选择

![FigureF-7.png](FigureF-7.png)

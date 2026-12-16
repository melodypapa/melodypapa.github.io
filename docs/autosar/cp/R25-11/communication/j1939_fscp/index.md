---
title: "SAE J1939 Functional Safety Communication Protocol（SAE J1939 功能安全通信协议）"
spec: AUTOSAR_CP_SWS_SAEJ1939FunctionalSafetyCommProtocol
release: R25-11
---

## 1. 简介和功能概述

本规范描述 **AUTOSAR** 基础软件模块 **SAE J1939 功能安全通信协议**的功能、**API** 和配置。

本模块按照 **SAE J1939-76** 规范，提供初始化、安全数据组（**Safety Data Group**，**SDG**）操作、安全报头消息/安全数据消息处理、生产者与消费者应用 **SWC** 之间的时间监督以及错误管理服务。

请注意：在本规范余下部分中，缩写 **SDG** 均指 **SAE J1939-76** 的安全数据组；请勿将该缩写与 [\[1\]](#ref-1)（CP TPS 系统模板）中描述的特殊数据组混淆。

**SAE J1939 功能安全通信协议**属于服务层，其位置如图 1.1 所示。

![Figure1-1.png](Figure1-1.png)

图 1.1：J1939 功能安全通信协议（**J1939 Functional Safety Communication Protocol**）

**E2E PROFILE_76** 已引入，用于 **J1939** 消息的端到端保护。该新配置文件的描述见 **E2E 协议**。

### 1.1. 功能安全通信协议

#### 1.1.1. 非分段 SAE J1939 消息的功能安全

**SAE J1939-76** 定义了一种消息，使应用能够根据所需的功能安全等级满足功能安全要求。该消息称为安全报头消息（**Safety Header Message**，**SHM**，**PGN = 0x0E00**），并与需要功能安全覆盖的普通 **SAE J1939** 消息配对；后者称为安全数据消息（**Safety Data Message**，**SDM**）。**SDM** 最多可包含 8 字节数据。**SHM** 包含序列号、**CRC** 以及足以将其与 **SDM** 关联的 **CAN ID** 信息。**SHM** 与 **SDM** 一起称为安全数据组（**SDG**）。

**SHM** 的传输先于关联 **SDM** 的传输。**SDM** 必须在关联 **SHM** 传输后的规定持续时间（**SRVT**）内发送。接收 **SDG** 的网络节点会先验证 **SHM** 中的数据，然后再使用 **SDM** 中的数据。无意检查 **SDM** 功能安全的网络节点可以忽略 **SHM**，仍可处理 **SDM**。

**SDM** 对应于 [\[1\]](#ref-1)（CP TPS 系统模板）中的 **J1939ProtectedIPdu**，其中包含需要保护的特定 **PGN** 的有效载荷。在 [\[1\]](#ref-1) 中链接到 **J1939ProtectedIPdu** 的 **ISignalIPdu** 对应于 **J1939-76 SDG**，同时包含 **SAE J1939 功能安全通信协议**上层提供的 **SHM** 部分（更具体地说，由 **E2E** 保护层提供）和应用提供的 **SDM** 有效载荷。派生之后，**SDG** 由 **ComIPdu** 表示，该 **ComIPdu** 通过全局 **Pdu** 被 **J1939FscpSdgRxPduRef** 或 **J1939FscpSdgTxPduRef** 引用。

图 1.2 展示了 **ISignalIPdu** 或 **ComIPdu** 的布局，以及它如何映射到 **SDG**。

![Figure1-2.png](Figure1-2.png)

图 1.2：ComIPdu 布局（**ComIPdu Layout**）

**PGN** 保护通过 **E2E 转换器**执行；对于 **CAN** 信号，这需要引入 **ISignalGroup** 来表示 **SAE J1939** 消息。此外，序列化还需要 **COM 基转换器**，它位于转换链的第一级。以下示例说明如何为 **J1939 PG EEC1** 建模 **I-PDU** 布局，以满足 **SAE J1939-76** 规范的 **E2E** 保护要求。

示例见第 [1.1.1.1](#1111-示例-1) 节。

**PGN** 必须建模为 **ISignalGroup**，并映射到数据类型为实现记录的发送者-接收者接口的数据元素。在这种情况下，转换器链必须遵循以下顺序：

1. **COM 基转换器**
2. **E2E 转换器**

请注意，**CRC** 计算由 **CRC 库**执行；**E2E 库**调用 **CRC 库**，而 **E2E 转换器**又使用 **E2E 库**。对于 **SAE J1939-76**，**CRC** 计算使用整条消息（8 字节或更少）。

##### 1.1.1.1. 示例 1

**PGN F004（EEC1）**定义以下信号。

表 1.1：EEC1 IPdu 信号布局（**EEC1 IPdu Signal Layout**）

| 字节编号 | SP 标签 | SP 长度（位） |
|---|---|---:|
| 1 | 发动机扭矩模式（Engine Torque Mode） | 4 |
| 1 | 实际发动机—百分比扭矩（分数部分）（Actual Engine - Percent Torque (Fractional)） | 4 |
| 2 | 驾驶员需求发动机—百分比扭矩（Driver's Demand Engine - Percent Torque） | 8 |
| 3 | 实际发动机—百分比扭矩（Actual Engine - Percent Torque） | 8 |
| 4–5 | 发动机转速（Engine Speed） | 16 |
| 6 | 发动机控制设备的控制源地址（Source Address of Controlling Device for Engine Control） | 8 |
| 7 | 发动机启动机模式（Engine Starter Mode） | 4 |
| 7 | 保留（reserved） | 4 |
| 8 | 发动机需求—百分比扭矩（Engine Demand - Percent Torque） | 8 |

#### 1.1.2. SAE J1939 功能安全协议 BSW 模块

**SAE J1939 功能安全通信协议**负责处理 **SDG**（包括 **SHM** 和 **SDM**）的发送与接收。对于需要功能安全保护的待发送消息，该协议确定关联 **SDM** 的 **SHM** 数据字段值。对于接收到的 **SDG**，该协议验证所接收 **SDG** 的 **SHM** 中的数据字段，并将状态报告到 **SDM** 的数据字段。换言之，该模块在发送时拆分 **SDG**，在接收时组合 **SHM** 与 **SDM**。

### 1.2. SAE J1939 术语

**J1939** 的术语与通常的 **AUTOSAR** 术语有明显差异。为保持一致，本简介使用 **J1939** 规范的术语，而本规范余下部分将使用 **AUTOSAR** 中更常见的术语：

* “**I-PDU**”取代“参数组（**parameter group**）”；
* “**ISignalIPdu**”描述 **SDG** 的数据（**SHM + SDM**）；
* “**J1939ProtectedIPdu**”描述 **SDM** 的数据；
* “**ISignalGroup**”描述需要保护的参数集合；
* “**ISignal**”描述单个参数。

## 2. 缩略语和简称

以下术语表收录与 **SAE J1939 功能安全通信协议**模块相关、但未包含在 [\[2\]](#ref-2)（AUTOSAR 术语表）中的术语、缩略语和简称。

**BSW**
> 基础软件（模块）（**Basic Software**（module））。

**CAN ID**
> 符合 [\[3\]](#ref-3)（ISO 11898）的 **CAN** 标识符，为 11 位或 29 位；后者由 [\[4\]](#ref-4)（SAE J1939-21）定义，由 **Priority**、**EDP**、**DP**、**PDUF**、**PDUS/DA** 和 **SA** 组成。

**CanIf**
> CAN 接口（**CAN Interface**），见 [\[5\]](#ref-5)（CP SWS CAN 接口）。

**COM**
> 通信模块（**Communication module**），见 [\[6\]](#ref-6)（CP SWS COM）。

**ComXf**
> COM 基转换器（**COM Based Transformer**），见 [\[7\]](#ref-7)（CP SWS COM 基转换器）。

**CRC**
> 循环冗余校验（**Cyclic Redundancy Check**），一种非常常见的校验和。

**CrcLib**
> CRC 库（**CRC Library**），见 [\[8\]](#ref-8)（CP SWS CRC 库）。

**DA**
> 目标地址（**Destination Address**），是 **SAE J1939** 消息 29 位 **CAN** 标识符的一部分。

**DEM**
> 诊断事件管理器（**Diagnostic Event Manager**），存储包含诊断事件和测试结果的 **DTC** 及相关信息，见 [\[9\]](#ref-9)（CP SWS 诊断事件管理器）。

**DET**
> 默认错误追踪器（**Default Error Tracer**），支持开发错误和运行时错误报告，见 [\[10\]](#ref-10)（CP SWS 默认错误追踪器）。

**DP**
> 数据页（**Data Page**），18 位 **PGN** 的最高有效位（**MSB**）。

**E2E**
> 端到端保护（**End-to-End protection**），一种可用于实现更高（**A**）**SIL** 等级的安全概念。

**E2ELib**
> E2E 库（**E2E Library**），见 [\[11\]](#ref-11)（CP SWS E2E 库）。

**E2EProtocol**
> E2E 协议（**E2E Protocol**），见 [\[12\]](#ref-12)（FO PRS E2E 协议）。

**E2EXf**
> E2E 转换器（**E2E Transformer**），见 [\[13\]](#ref-13)（CP SWS E2E 转换器）。

**EcuM**
> ECU 状态管理器（**ECU State Manager**），见 [\[14\]](#ref-14)（CP SWS ECU 状态管理器）。

**EDP**
> 扩展数据页（**Extended Data Page**），18 位 **PGN** 的第二位（紧跟 **MSB** 之后）。

**J1939Fscp**
> SAE J1939 功能安全通信协议（本模块）。

**MetaData**
> 随 **PDU** 一起传输的元数据，由一组元数据项组成。

**MetaDataItem**
> 具有定义类型和大小的单个元数据项。

**Parameter**
> 参数（**Parameter**），**SAE J1939** 中表示信号的术语，包括定义的比例、限值、偏移和物理单位。

**Parameter Group**
> 参数组（**Parameter Group**）是 **SAE J1939** 应用层的消息。每个参数组包含若干参数（信号），并由 **PGN** 唯一标识。

**PDU**
> 协议数据单元（**Protocol Data Unit**），在 **AUTOSAR** 协议栈各层之间传输的消息，也称为 **I-PDU**。

**PDU1**
> J1939 PDU 类型 1；这类 **PG** 可发送到特定目标地址。

**PDU2**
> J1939 PDU 类型 2；这类 **PG** 只能以广播方式发送。

**PDUF**
> PDU 格式（**PDU Format**），18 位 **PGN** 的中间字节，用于标识 **PG** 并确定 **PGN** 的布局（**PDU1**/​**PDU2**）。

**PduR**
> PDU 路由器（**PDU Router**），见 [\[15\]](#ref-15)（CP SWS PDU 路由器）。

**PDUS**
> PDU 特定字段（**PDU Specific**），18 位 **PGN** 的低字节，进一步标识不能具有目标地址的 **PDU2 PG**。

**PG**
> 参数组（**Parameter Group**），**SAE J1939** 中表示特定消息布局的术语。

**PGN**
> 参数组编号（**Parameter Group Number**），是 **SAE J1939** 参数组的唯一标识符（18 位：**EDP**、**DP**、**PDUF**、**PDUS**），包含在许多 **J1939** 协议消息的有效载荷以及 **SAE J1939** 消息的 29 位 **CAN** 标识符中。

**PRI**
> 优先级（**Priority**），**SAE J1939** 消息 29 位标识符的一部分。

**RTE**
> AUTOSAR 运行时环境（**Runtime Environment**），处理应用 **SW-C** 以及基础软件与应用之间的接口，见 [\[16\]](#ref-16)（SWS RTE）。

**SA**
> 源地址（**Source Address**），**SAE J1939** 消息 29 位标识符的一部分。

**SAE**
> 汽车工程师学会（**Society of Automotive Engineers**），负责制定 **J1939** 规范。

**SAE J1939**
> 由 **SAE** 制定的重型车辆网络串行控制与通信标准，见 [\[17\]](#ref-17)（SAE J1939）。

**SAE J1939-21**
> 由 **SAE** 制定的 **CAN 2.0** 数据链路层，见 [\[4\]](#ref-4)（SAE J1939-21）。

**SAE J1939-76**
> 由 **SAE** 制定的功能安全通信协议层，见 [\[18\]](#ref-18)（SAE J1939-76）。

**SchM**
> 基础软件调度管理器（**Basic Software Schedule Manager**），是 **RTE** 的一部分。

**SCT**
> 安全周期时间（**Safety Cycle Time**），按照 **SAE J1939-76**，同一 **SDG** 的两个实例之间经过的时间。

**SDG**
> SAE J1939-76 安全数据组（**Safety Data Group**），由其后跟随 **SDM** 的 **SHM** 组成。

**SDM**
> SAE J1939-76 安全数据消息（**Safety Data Message**），是 **SDG** 的一部分。

**SHM**
> SAE J1939-76 安全报头消息（**Safety Header Message**），是 **SDG** 的一部分。

**SNA**
> 信号不可用（**Signal Not Available**），在 **SAE J1939 PG**/参数中所有位均置为 1。

**SPN**
> 可疑参数编号（**Suspect Parameter Number**），**SAE J1939** 参数的唯一标识符。

**SRVT**
> 安全相关验证时间（**Safety-Relevant Validation Time**），按照 **SAE J1939-76**，在 **SDG** 的 **SHM** 与 **SDM** 之间经过的时间。

**SW-C**
> （应用的）AUTOSAR 软件组件（**Software Component**）。

## 3. 相关文档

### 3.1. 输入文件和相关标准与规范

<a id="ref-1"></a>[1] **System Template**，AUTOSAR_CP_TPS_SystemTemplate

<a id="ref-2"></a>[2] **Glossary**，AUTOSAR_FO_TR_Glossary

<a id="ref-3"></a>[3] **ISO 11898-1:2015 - Road vehicles - Controller area network (CAN)**

<a id="ref-4"></a>[4] **SAE J1939-21 Data Link Layer**

<a id="ref-5"></a>[5] **Specification of CAN Interface**，AUTOSAR_CP_SWS_CANInterface

<a id="ref-6"></a>[6] **Specification of Communication**，AUTOSAR_CP_SWS_COM

<a id="ref-7"></a>[7] **Specification of COM Based Transformer**，AUTOSAR_CP_SWS_COMBasedTransformer

<a id="ref-8"></a>[8] **Specification of CRC Library**，AUTOSAR_CP_SWS_CRCLibrary

<a id="ref-9"></a>[9] **Specification of Diagnostic Event Manager**，AUTOSAR_CP_SWS_DiagnosticEventManager

<a id="ref-10"></a>[10] **Specification of Default Error Tracer**，AUTOSAR_CP_SWS_DefaultErrorTracer

<a id="ref-11"></a>[11] **Specification of SW-C End-to-End Communication Protection Library**，AUTOSAR_CP_SWS_E2ELibrary

<a id="ref-12"></a>[12] **E2E Protocol Specification**，AUTOSAR_FO_PRS_E2EProtocol

<a id="ref-13"></a>[13] **Specification of Module E2E Transformer**，AUTOSAR_CP_SWS_E2ETransformer

<a id="ref-14"></a>[14] **Specification of ECU State Manager**，AUTOSAR_CP_SWS_ECUStateManager

<a id="ref-15"></a>[15] **Specification of PDU Router**，AUTOSAR_CP_SWS_PDURouter

<a id="ref-16"></a>[16] **Specification of RTE Software**，AUTOSAR_CP_SWS_RTE

<a id="ref-17"></a>[17] **SAE J1939 - Serial Control and Communications Heavy Duty Vehicle Network**

<a id="ref-18"></a>[18] **SAE J1939-76 Functional Safety Communications Protocol**

<a id="ref-19"></a>[19] **General Specification of Basic Software Modules**，AUTOSAR_CP_SWS_BSWGeneral

<a id="ref-20"></a>[20] **Layered Software Architecture**，AUTOSAR_CP_EXP_LayeredSoftwareArchitecture

<a id="ref-21"></a>[21] **Requirements on BSW Modules for SAE J1939**，AUTOSAR_CP_RS_SAEJ1939

<a id="ref-22"></a>[22] **General Requirements on Basic Software Modules**，AUTOSAR_CP_RS_BSWGeneral

<a id="ref-23"></a>[23] **Specification of Communication Stack Types**，AUTOSAR_CP_SWS_CommunicationStackTypes

<a id="ref-24"></a>[24] **Specification of Standard Types**，AUTOSAR_CP_SWS_StandardTypes

### 3.2. 相关规范

**AUTOSAR** 提供基础软件模块通用规范 [\[19\]](#ref-19)（CP SWS BSW General），该规范同样适用于 **SAE J1939 功能安全通信协议**。

因此，[\[19\]](#ref-19)（CP SWS BSW General）应被视为 **SAE J1939 功能安全通信协议**的附加必需规范。

## 4. 约束和假设

### 4.1. 限制

**SAE J1939 功能安全通信协议**按照 **SAE J1939-76** 的规定制定，后者能够满足功能安全标准 **IEC 61508-2:2010**（最高 **SIL 3**）和工业安全通信标准 **IEC 61784-3:2016**。系统设计人员有责任进行分析，确定 **SAE J1939 功能安全通信协议**、**E2E** 保护层及其到 **AUTOSAR** 架构的集成是否满足功能安全目标。部分限制见 **SAE J1939-76** 的 4.3 节“限制”（**Limitations**）和 4.4 节“SAE J1939 PG 约束”（**SAE J1939 PG Constraints**）。

请注意，由于 **AUTOSAR** 的架构，**SAE J1939 功能安全通信协议**只能检测 **SAE J1939-76** 附录 A.1“定性分析”（**Qualitative Analysis**）中表 A1 所列 **IEC 61784-3** 通信错误的一个子集。大多数通信错误由 **E2E** 保护层检测，并且只有这些错误才能作为叠加错误与数据一起直接报告给应用。

以下通信错误由 **SAE J1939 功能安全通信协议**直接检测：

* 不可接受延迟仅针对 **SRVT** 检测，并通过运行时错误 [**J1939FSCP_E_TIMEOUT_RX_SRVT**](#642-运行时错误) 报告。**SCT** 必须由应用直接测量和监督。
* 寻址问题可能通过运行时错误 [**J1939FSCP_E_UNKNOWN_PGN**](#642-运行时错误)、[**J1939FSCP_E_NO_SDM_RECEIVED**](#642-运行时错误) 或 [**J1939FSCP_E_NO_SHM_RECEIVED**](#642-运行时错误) 报告，或者根据实际观察到的问题导致消息被静默丢弃。

**AUTOSAR ECU** 也可以通过将 **SDM** 配置为普通通信消息来完全忽略 **SHM**。

### 4.2. 汽车域的适用性

**J1939** 由 **SAE** 制定，是面向重型公路车辆、农业车辆和工程车辆的标准，不用于乘用车。

## 5. 对其他模块的依赖

[\[20\]](#ref-20)（EXP 分层软件架构）展示了 **SAE J1939 功能安全通信协议**相邻模块的概览。

**SAE J1939 功能安全通信协议**模块（**J1939Fscp**）与 **PDU 路由器**（**PduR**）和**默认错误追踪器**（**DET**）具有直接接口和/或配置依赖。除此之外，还存在对**通信模块**（**COM**）和 **CAN 接口**（**CanIf**）的间接依赖。

**SAE J1939 功能安全通信协议**模块包含 **PDU 路由器**和**默认错误追踪器**的头文件。

### 5.1. 文件结构

#### 5.1.1. 代码文件结构

详见 [\[19\]](#ref-19)（SWS BSW General）的 5.1.6“代码文件结构”（**Code file structure**）。

#### 5.1.2. 头文件结构

详见 [\[19\]](#ref-19)（SWS BSW General）的 5.1.7“头文件结构”（**Header file structure**）。

## 6. 功能规格

本章定义 **SAE J1939 功能安全通信协议**模块（**J1939Fscp**）的行为。模块 **API** 在第 [7](#7-api规范) 章定义，配置在第 [9](#9-配置规范) 章定义。

### 6.1. 概述

**PDU 路由器**通过 **J1939Fscp** 处理 **SDG** 的发送请求。**J1939Fscp** 负责处理应用（通过 **COM** 和 **PduR**）发起的 **SDG**（派生自 **ISignalIPdu**）传输请求，提取 **SHM**（自动派生）和 **SDM**（派生自 **J1939ProtectedIPdu**），并确保按照 **SAE J1939-76** 的要求，在 **SHM** 与 **SDM** 之间以正确的时间间隔（**SRVT**）发送这些 **PDU**。发送路径如图 6.1 所示。

![Figure7-1.png](Figure7-1.png)

图 6.1：SDG 处理的发送路径（**Transmission Path for SDG Processing**）

在发送 **SHM** 和 **SDM** 消息之前，**E2E 库**会执行 **E2E** 保护计算。**J1939Fscp** 使用 **E2E 库**的结果，确保 **SHM** 的格式正确并传递到下层。

同样，在接收侧，**J1939Fscp** 接收 **SHM** 和 **SDM**，组装 **SDG**，并将其传递到上层进行进一步处理。接收路径如图 6.2 所示。

![Figure7-2.png](Figure7-2.png)

图 6.2：SDG 处理的接收路径（**Reception Path for SDG Processing**）

与上层交换的 **SDG** 包含 **SHM** 的保护数据，其后是 **SDM** 的 **PGN** 数据（见图 1.2）。保护数据恰好为 5 字节：1 字节序列号，随后是 4 字节小端字节序的 **CRC**。**PGN** 数据包含应用提供的数据，长度可以为 1 至 8 字节。

**SRVT 发送监督**

在消息发送期间，**J1939Fscp** 应确保 **SHM** 与 **SDM** 之间的时间间隔（**SRVT**）满足 **SAE J1939-76** 的时序要求。

**SRVT 接收监督**

在消息接收期间，**J1939Fscp** 应确保 **SHM** 与 **SDM** 之间的时间间隔（**SRVT**）满足 **SAE J1939-76** 的时序要求。

**从多个源地址接收同一 PGN**

**J1939Fscp** 应能够处理来自多个源地址的 **SDM**（同一 **PGN**，例如 **TSC1**），并应确保所有接收到的 **SDM** 都满足 **SRVT** 要求。

### 6.2. 模块处理

本节描述 **J1939Fscp** 的辅助功能。

#### 6.2.1. 初始化

**J1939Fscp** 通过 `[J1939Fscp_Init](#741-j1939fscp_init)` 初始化，通过 `[J1939Fscp_DeInit](#742-j1939fscp_deinit)` 去初始化。除 `[J1939Fscp_GetVersionInfo](#743-j1939fscp_getversioninfo)` 和 `[J1939Fscp_Init](#741-j1939fscp_init)` 外，**J1939Fscp** 的 **API** 函数只能在模块正确初始化后调用。

**模块初始化**

调用 `[J1939Fscp_Init](#741-j1939fscp_init)` 会初始化所有内部变量，并将 **J1939Fscp** 设置为已初始化状态。

**模块关闭**

调用 `[J1939Fscp_DeInit](#742-j1939fscp_deinit)` 会将 **J1939Fscp** 重新设置为未初始化状态。

**重新初始化**

在已初始化状态下调用 `[J1939Fscp_Init](#741-j1939fscp_init)` 时，**J1939Fscp** 不应重新初始化其内部变量。如果启用了 **DET** 报告（见 `J1939FscpDevErrorDetect`），它应改为以错误码 `[J1939FSCP_E_REINIT](#641-开发错误)` 调用 `Det_ReportError`。

#### 6.2.2. 时序相关功能

为了能够测量时间，**J1939Fscp** 通过 `[J1939Fscp_MainFunction](#761-j1939fscp_mainfunction)` 周期性触发。

**主函数的使用**

**J1939Fscp** 应将 `[J1939Fscp_MainFunction](#761-j1939fscp_mainfunction)` 用于时序相关目的。

### 6.3. 消息处理

#### 6.3.1. 消息发送

**PduR** 调用 `[J1939Fscp_Transmit](#744-j1939fscp_transmit)` 发起每个 **SDG** 的传输。在相应 **SHM** 和 **SDM** 传输之后，**J1939Fscp** 通过 `PduR_J1939FscpTxConfirmation` 向 **PduR** 报告成功或失败。另见图 6.1 和图 8.1。

**SDG 分解与 SHM 发送**

调用 `[J1939Fscp_Transmit](#744-j1939fscp_transmit)` 时，**J1939Fscp** 应将提供的 **SDG** 数据拆分为 **SHM** 部分和 **SDM**。应存储 **SDM** 数据，同时按下文“SHM 组成：CAN ID”所述构造 **SHM**。最后，**J1939Fscp** 应调用 `PduR_J1939FscpTransmit` 发送 **SHM**。

**SHM 组成：CAN ID**

**J1939Fscp** 应根据通过 `[J1939Fscp_Transmit](#744-j1939fscp_transmit)` 提供的 **SDG** 数据以及 **SHM** 布局中反映的 **CAN ID** 部分构造 **SHM**。这些 **CAN ID** 部分应取自 `CanIfTxPduCfg.CanIfTxPduCanId`（由 `J1939FscpSdmTxPduRef` 通过全局 **PDU** 间接引用），并在 `CanIfTxPduCfg.CanIfTxPduCanIdMask` 声明 `CanIfTxPduCanId` 的某些部分可变时，取自类型为 `CAN_ID_32` 的 `MetaDataItem`。

**SHM 组成：优先级**

对于 **SHM** 的发送，**J1939Fscp** 应按以下方式确定优先级：

1. `J1939FscpShmTxPriority` 的值（如果已配置）。
2. 如果可通过 `J1939FscpSdgTxPduRef` 所引用全局 **PDU** 的 `CAN_ID_32` 类型 `MetaDataItem` 获得优先级，则取小于或等于该值的优先级。
3. 否则，取小于或等于 **SDM** 的 **CAN ID** 所配置优先级的值。

**SHM** 的布局见 [\[18\]](#ref-18)（SAE J1939-76）第 6.1 节“安全报头消息定义”（**Safety Header Message Definition**）。

**SDM 发送**

当 **SHM** 成功发送而调用 `[J1939Fscp_TxConfirmation](#752-j1939fscp_txconfirmation)` 时，**J1939Fscp** 应使用 `J1939FscpTxSrvt` 启动 **SRVT** 计时器，并调用 `PduR_J1939FscpTransmit` 发送存储的 **SDM**。

**SDM 重试**

当 `PduR_J1939FscpTransmit` 返回 **SDM** 发送错误且 **SRVT** 计时器尚未到期时，**J1939Fscp** 应重试发送 **SDM**。

**成功的 SDG 确认**

当 **SDM** 成功发送而调用 `[J1939Fscp_TxConfirmation](#752-j1939fscp_txconfirmation)` 时，**J1939Fscp** 应停止 **SRVT** 计时器，并调用 `PduR_J1939FscpTxConfirmation`，通知 **PduR** **SDG** 已成功发送。

**失败的 SDG 确认**

当 `PduR_J1939FscpTransmit` 返回 **SHM** 发送错误、收到 **SHM** 或 **SDM** 的否定发送确认，或者 **SRVT** 计时器到期时，**J1939Fscp** 应以 `E_NOT_OK` 调用 `PduR_J1939FscpTxConfirmation`，通知 **PduR** **SDG** 发送失败。

**发送期间的 SRVT 超时**

当 **SRVT** 计时器到期时，**J1939Fscp** 还应向 **DET** 报告运行时错误 `[J1939FSCP_E_TIMEOUT_TX_SRVT](#642-运行时错误)`。

#### 6.3.2. 消息接收

**PduR** 调用 `[J1939Fscp_RxIndication](#751-j1939fscp_rxindication)`，通知 **J1939Fscp** 已接收 **SHM** 和 **SDM PDU**。另见图 6.2 和图 8.2。

**SHM 接收**

当针对 **SHM** 调用 `[J1939Fscp_RxIndication](#751-j1939fscp_rxindication)` 时，**J1939Fscp** 应将接收到的 **SDG PGN** 与已配置的 **SDM** 进行比较。如果找到匹配的 **SDM**，**J1939Fscp** 应存储 **SA** 和 **DA**（仅当 **PGN** 为 **PDU1** 类型时存储后者）、**CRC** 和序列号，并使用 `J1939FscpRxSrvt` 启动 **SRVT** 计时器。

**SHM** 的布局见 [\[18\]](#ref-18)（SAE J1939-76）第 6.1 节“安全报头消息定义”。

**SDM 接收**

当针对某个 **SDM** 调用 `[J1939Fscp_RxIndication](#751-j1939fscp_rxindication)`，且该 **SDM** 与先前 **SHM** 接收时存储的数据匹配时，**J1939Fscp** 应停止 **SRVT** 计时器，按下文“SDG 组成”所述组装 **SDG** 数据，并调用 `PduR_J1939FscpRxIndication` 将 **SDG** 转发给 **PduR**。

**SDG 组成**

**J1939Fscp** 应根据接收到的 **SHM** 和 **SDM** 构造 **SDG** 数据：将序列号放在第一个字节，**CRC** 放在随后五个字节，并将 **SDM** 数据放在 `J1939FscpSdgRxPduRef` 所引用 **PDU** 的剩余字节中。

**接收期间的 SRVT 超时**

当 **SRVT** 计时器到期时，**J1939Fscp** 应停止 **SDG** 接收，并向 **DET** 报告运行时错误 `[J1939FSCP_E_TIMEOUT_RX_SRVT](#642-运行时错误)`。

**未知 PGN**

当针对某个 **SHM** 调用 `[J1939Fscp_RxIndication](#751-j1939fscp_rxindication)`，且接收到的 **SDG PGN** 与任何已配置 **SDM** 均不匹配时，**J1939Fscp** 应向 **DET** 报告运行时错误 `[J1939FSCP_E_UNKNOWN_PGN](#642-运行时错误)`，并丢弃接收到的 **SHM**。

**缺少 SDM**

当针对某个 **SHM** 调用 `[J1939Fscp_RxIndication](#751-j1939fscp_rxindication)`，且该 **SHM** 与先前 **SHM** 接收时存储的数据匹配时，**J1939Fscp** 应停止 **SDG** 接收，向 **DET** 报告运行时错误 `[J1939FSCP_E_NO_SDM_RECEIVED](#642-运行时错误)`，并按“SHM 接收”所述开始新的 **SDG** 接收。

**缺少 SHM**

当针对某个 **SDM** 调用 `[J1939Fscp_RxIndication](#751-j1939fscp_rxindication)`，且该 **SDM** 与先前 **SHM** 接收时存储的数据不匹配时，**J1939Fscp** 应向 **DET** 报告运行时错误 `[J1939FSCP_E_NO_SHM_RECEIVED](#642-运行时错误)`，并丢弃接收到的 **SDM**。

**并行接收具有相同 PGN 的 SDG**

绑定到同一 `[J1939FscpRxPg](#915-j1939fscprxpg)`、可由 **J1939Fscp** 并行处理的 **SDG** 数量应受 `J1939FscpRxInstances` 限制。

#### 6.3.3. 时序监督

**J1939Fscp** 在发送侧和接收侧监督 **SRVT**，其影响在上述相应章节中描述。

**SRVT 超时监督**

**J1939Fscp** 应使用按已配置 `J1939FscpMainFunctionPeriod` 触发的 `[J1939Fscp_MainFunction](#761-j1939fscp_mainfunction)`，按照 **SAE J1939-76** 规范监督 **SHM** 与 **SDM** 消息之间的最大时间间隔（**SRVT**）。

### 6.4. 错误分类

[\[19\]](#ref-19)（CP SWS BSW General）第 7.2 章“错误处理”（**Error Handling**）详细描述基础软件的错误处理。最重要的是，它构成了由基础软件模块中可能发生的五种错误类型组成的分类方案。

在此基础上，本节在以下各小节中规定特定错误。

#### 6.4.1. 开发错误

表 6.1：J1939Fscp 模块中的开发错误（**Development errors in module J1939 Fscp**）

| 错误类型 | 相关错误码 | 错误值 |
|---|---|---:|
| 模块未初始化时调用了 **API** | `J1939FSCP_E_UNINIT` | 0x01 |
| `[J1939Fscp_Init](#741-j1939fscp_init)` 被调用两次 | `J1939FSCP_E_REINIT` | 0x02 |
| 使用无效配置指针调用 `[J1939Fscp_Init](#741-j1939fscp_init)` | `J1939FSCP_E_INIT_FAILED` | 0x03 |
| 使用 **NULL** 指针调用 **API** 服务 | `J1939FSCP_E_PARAM_POINTER` | 0x04 |
| 使用错误的 **PDU ID** 调用 **API** 服务 | `J1939FSCP_E_INVALID_PDU_SDU_ID` | 0x05 |
| 使用错误的 **PDU** 长度调用 **API** 服务 | `J1939FSCP_E_INVALID_SIZE` | 0x06 |

#### 6.4.2. 运行时错误

表 6.2：J1939Fscp 模块中的运行时错误（**Runtime errors in module J1939Fscp**）

| 错误类型 | 相关错误码 | 错误值 |
|---|---|---:|
| 收到具有未知 **PGN** 的 **SHM** 消息 | `J1939FSCP_E_UNKNOWN_PGN` | 0x01 |
| 连续收到两个 **SDM PDU**，其间没有 **SHM PDU** | `J1939FSCP_E_NO_SHM_RECEIVED` | 0x02 |
| 连续收到两个 **SHM PDU**，其间没有 **SDM PDU** | `J1939FSCP_E_NO_SDM_RECEIVED` | 0x03 |
| **SDG** 接收的 **SRVT** 已超时 | `J1939FSCP_E_TIMEOUT_RX_SRVT` | 0x04 |
| **SDG** 发送的 **SRVT** 已超时 | `J1939FSCP_E_TIMEOUT_TX_SRVT` | 0x05 |

#### 6.4.3. 生产错误

**J1939Fscp** 模块不定义生产错误。

#### 6.4.4. 扩展生产错误

**J1939Fscp** 模块不定义扩展生产错误。

### 6.5. 安全事件

**J1939Fscp** 模块不报告安全事件。

## 7. API规范

### 7.1. API 参数检查

**J1939Fscp** 对所有调用的 **API** 执行参数检查。当 **PDU/SDU ID** 检查失败时，报告开发错误 `[J1939FSCP_E_INVALID_PDU_SDU_ID](#641-开发错误)`；当调用提供 **NULL** 指针时，报告 `[J1939FSCP_E_PARAM_POINTER](#641-开发错误)`。

**无效 PDU ID**

如果通过 `J1939FscpDevErrorDetect` 启用了开发错误检测，**J1939Fscp** 应根据已配置的 ID 检查其 **API** 函数的 `PduIdType` 参数，并在调用提供未知 ID 时报告开发错误 `[J1939FSCP_E_INVALID_PDU_SDU_ID](#641-开发错误)`。

`[J1939FSCP_E_PARAM_POINTER](#641-开发错误)` 应按照 [\[19\]](#ref-19)（SWS BSW General）中 [SWS_BSW_00212] 的规定报告。

`[J1939FSCP_E_UNINIT](#641-开发错误)` 应按照 [\[19\]](#ref-19)（SWS BSW General）中 [SWS_BSW_00243] 的规定报告。

### 7.2. 导入的类型

本节列出 **J1939Fscp** 使用的所有类型及其定义模块。

表 7.1：J1939Fscp 的导入数据类型（**Imported datatypes of module J1939 Fscp**）

| 模块 | 头文件 | 导入类型 |
|---|---|---|
| Comtype | `ComStack_Types.h` | `PduIdType` |
| Comtype | `ComStack_Types.h` | `PduInfoType` |
| Comtype | `ComStack_Types.h` | `PduLengthType` |
| Std | `Std_Types.h` | `Std_ReturnType` |
| Std | `Std_Types.h` | `Std_VersionInfoType` |

`ComStack_Types.h` 中声明的类型在 [\[23\]](#ref-23)（SWS Communication Stack Types）中定义，`Std_Types.h` 中声明的类型在 [\[24\]](#ref-24)（SWS Standard Types）中定义。

### 7.3. 类型定义

#### 7.3.1. J1939Fscp_ConfigType

| 项目 | 内容 |
|---|---|
| 名称 | `J1939Fscp_ConfigType` |
| 种类 | 结构体 |
| 元素 | 实现特定 |
| 元素类型 | - |
| 元素注释 | - |
| 描述 | 这是 **J1939 功能安全通信协议**配置的基础类型。指向该结构体实例的指针将用于 **J1939 功能安全通信协议**的初始化。该结构体的内容未标准化，取决于模块配置。见第 [9](#9-配置规范) 章配置规范。 |
| 可通过以下头文件获得 | `J1939Fscp.h` |

### 7.4. 函数定义

本节列出提供给上层模块的函数。

#### 7.4.1. J1939Fscp_Init

**说明**：初始化 **J1939 功能安全通信协议**。服务 ID `0x01`；同步；不可重入。

* **参数（输入）**：`configPtr` — 指向所选配置结构体的指针。
* **参数（输入/输出）**：无。
* **参数（输出）**：无。
* **返回值**：无。
* **可通过以下头文件获得**：`J1939Fscp.h`。

```C
void J1939Fscp_Init(const J1939Fscp_ConfigType* configPtr)
```

详见第 [6.2.1](#621-初始化) 节。参数检查见第 [7.1](#71-api-参数检查) 节。

`[J1939FSCP_E_INIT_FAILED](#641-开发错误)` 应按照 [\[19\]](#ref-19)（SWS BSW General）中 [SWS_BSW_00050] 的规定报告。

#### 7.4.2. J1939Fscp_DeInit

**说明**：将 **J1939 功能安全通信协议**重置为未初始化状态。服务 ID `0x02`；同步；不可重入。

* **参数（输入）**：无。
* **参数（输入/输出）**：无。
* **参数（输出）**：无。
* **返回值**：无。
* **可通过以下头文件获得**：`J1939Fscp.h`。

```C
void J1939Fscp_DeInit(void)
```

详见第 [6.2.1](#621-初始化) 节。

#### 7.4.3. J1939Fscp_GetVersionInfo

**说明**：返回本模块的版本信息。服务 ID `0x03`；同步；不可重入。

* **参数（输入）**：无。
* **参数（输入/输出）**：无。
* **参数（输出）**：`versionInfo` — 指向存储本模块版本信息位置的指针。
* **返回值**：无。
* **可通过以下头文件获得**：`J1939Fscp.h`。

```C
void J1939Fscp_GetVersionInfo(Std_VersionInfoType* versionInfo)
```

详见 [\[19\]](#ref-19)（SWS BSW General）第 8.3.4 节“获取版本信息”（**Get Version Information**）。**J1939Fscp** 的模块 ID 在 [\[19\]](#ref-19) 第 11.2 章“模块”（**Modules**）中定义。参数检查见第 [7.1](#71-api-参数检查) 节。

#### 7.4.4. J1939Fscp_Transmit

**说明**：请求发送 **PDU**。服务 ID `0x49`；同步；对于不同 `PduId` 可重入，对于同一 `PduId` 不可重入。

* **参数（输入）**：`TxPduId` — 待发送 **PDU** 的标识符；`PduInfoPtr` — 指向 **PDU** 数据的指针、数据长度以及指向 `MetaData` 的指针。
* **参数（输入/输出）**：无。
* **参数（输出）**：无。
* **返回值**：`Std_ReturnType`；`E_OK` — 传输请求已接受；`E_NOT_OK` — 传输请求未接受。
* **可通过以下头文件获得**：`J1939Fscp.h`。

```C
Std_ReturnType J1939Fscp_Transmit(PduIdType TxPduId, const PduInfoType* PduInfoPtr)
```

详见第 [6.3.1](#631-消息发送) 节。参数检查见第 [7.1](#71-api-参数检查) 节。

**无效 PDU 长度**

如果通过 `J1939FscpDevErrorDetect` 启用了开发错误检测，**J1939Fscp** 应检查 `PduInfoPtr->SduLength` 不超过 13 且与已配置的 **SDM** 长度匹配，否则报告开发错误 `[J1939FSCP_E_INVALID_SIZE](#641-开发错误)`。

### 7.5. 回调通知

本节列出提供给其他模块的函数。

#### 7.5.1. J1939Fscp_RxIndication

**说明**：下层通信接口模块指示已接收到 **PDU**。服务 ID `0x42`；同步；对于不同 `PduId` 可重入，对于同一 `PduId` 不可重入。

* **参数（输入）**：`RxPduId` — 接收到的 **PDU** 的 ID；`PduInfoPtr` — 包含所接收 **PDU** 的长度（`SduLength`）、指向包含该 **PDU** 的缓冲区的指针（`SduDataPtr`）以及与该 **PDU** 相关的元数据。
* **参数（输入/输出）**：无。
* **参数（输出）**：无。
* **返回值**：无。
* **可通过以下头文件获得**：`J1939Fscp.h`。

```C
void J1939Fscp_RxIndication(PduIdType RxPduId, const PduInfoType* PduInfoPtr)
```

详见第 [6.3.2](#632-消息接收) 节。错误处理见第 [6.2.1](#621-初始化) 节，参数检查见第 [7.1](#71-api-参数检查) 节。

#### 7.5.2. J1939Fscp_TxConfirmation

**说明**：下层通信接口模块确认 **PDU** 已发送或发送失败。服务 ID `0x40`；同步；对于不同 `PduId` 可重入，对于同一 `PduId` 不可重入。

* **参数（输入）**：`TxPduId` — 已发送 **PDU** 的 ID；`result` — `E_OK`：**PDU** 已发送；`E_NOT_OK`：**PDU** 发送失败。
* **参数（输入/输出）**：无。
* **参数（输出）**：无。
* **返回值**：无。
* **可通过以下头文件获得**：`J1939Fscp.h`。

```C
void J1939Fscp_TxConfirmation(PduIdType TxPduId, Std_ReturnType result)
```

详见第 [6.3.1](#631-消息发送) 节。错误处理见第 [6.2.1](#621-初始化) 节，参数检查见第 [7.1](#71-api-参数检查) 节。

### 7.6. 调度函数

该函数由基础软件调度器（**SchM**）直接调用。

#### 7.6.1. J1939Fscp_MainFunction

**说明**：**J1939 功能安全通信协议**的主函数，用于调度和超时监督。服务 ID `0x04`。

* **参数（输入）**：无。
* **参数（输入/输出）**：无。
* **参数（输出）**：无。
* **返回值**：无。
* **可通过以下头文件获得**：`SchM_J1939Fscp.h`。

```C
void J1939Fscp_MainFunction(void)
```

**主函数周期**

`J1939Fscp_MainFunction` 的调用频率由配置参数 `J1939FscpMainFunctionPeriod` 确定。

详见第 [6.3.3](#633-时序监督) 节。

### 7.7. 期望接口

本节列出其他模块需要提供的所有接口。

#### 7.7.1. 强制接口

本节定义实现模块核心功能所需的所有接口。

表 7.2：J1939Fscp 需要的强制接口（**Mandatory interfaces required by module J1939Fscp**）

| API 函数 | 头文件 | 描述 |
|---|---|---|
| `Det_ReportRuntimeError` | `Det.h` | 报告运行时错误的服务。如果已配置调出函数，则应调用该调出函数。 |

#### 7.7.2. 可选接口

本节定义实现模块可选功能所需的所有接口。

表 7.3：J1939Fscp 请求的可选接口（**Optional interfaces requested by module J1939Fscp**）

| API 函数 | 头文件 | 描述 |
|---|---|---|
| `Det_ReportError` | `Det.h` | 报告开发错误的服务。 |
| `PduR_J1939FscpRxIndication` | `PduR_J1939Fscp.h` | 下层通信接口模块指示已接收到 **PDU**。 |
| `PduR_J1939FscpTransmit` | `PduR_J1939Fscp.h` | 请求发送 **PDU**。 |
| `PduR_J1939FscpTxConfirmation` | `PduR_J1939Fscp.h` | 下层通信接口模块确认 **PDU** 已发送或发送失败。 |

## 8. 时序图

### 8.1. 消息发送

图 8.1 展示 **J1939Fscp** 消息的发送。

![Figure9-1.png](Figure9-1.png)

### 8.2. 消息接收

图 8.2 展示 **J1939Fscp** 消息的接收。

![Figure9-2.png](Figure9-2.png)

### 8.3. 信号组转换

图 8.3 展示用于 **J1939Fscp** 发送的信号组转换。

![Figure9-3.png](Figure9-3.png)

## 9. 配置规范

本章定义配置参数及其到容器的分组。关于容器和参数定义的一般信息，见 [\[19\]](#ref-19)（SWS BSW General）第 10.1 节“配置规范简介”（**Introduction to configuration specification**）。关于 **J1939Fscp** 发布信息的详细内容，见 [\[19\]](#ref-19) 第 10.3 节“发布信息”（**Published Information**）。

第 9.1 节规定 **J1939Fscp** 模块的结构（容器）和参数，第 9.2 节规定部分配置约束。

### 9.1. 容器与配置参数

以下各小节汇总 **J1939Fscp** 的全部配置参数，参数的详细含义见第 6 章和第 7 章。

其中部分容器和参数派生自 [\[1\]](#ref-1)（CP TPS 系统模板）的类和属性，该文档也包含这些派生规则。

以下各图概览 **J1939Fscp** 可用的配置参数。

![Figure10-1.png](Figure10-1.png)

图 9.1：模块配置（**Module Configuration**）

![Figure10-2.png](Figure10-2.png)

图 9.2：通用配置（**General Configuration**）

![Figure10-3.png](Figure10-3.png)

图 9.3：接收通道配置（**Configuration of Rx Channels**）

![Figure10-4.png](Figure10-4.png)

![Figure10-4b.png](Figure10-4b.png)

图 9.4：接收 PDU 配置（**Configuration of Rx PDUs**，源文档第 1、2 部分）

![Figure10-5.png](Figure10-5.png)

图 9.5：发送通道配置（**Configuration of Tx Channels**）

源文档的“图 10.6：发送 PDU 配置”（**Figure 10.6: Configuration of Tx PDUs**）图注后仅有分页装饰图，未包含可提取的实际图像；发送 PDU 的容器结构见下文 9.1.11–9.1.13。

#### 9.1.1. J1939Fscp

**J1939 功能安全通信协议**按照 **SAE J1939-76** 处理用于 **E2E** 保护通信的 **SHM** 和 **SDM** 消息。

* **支持的配置变体**：`VARIANT-LINK-TIME`、`VARIANT-POST-BUILD`、`VARIANT-PRE-COMPILE`。

包含的容器：

| 容器名称 | 多重性 | 说明 |
|---|---:|---|
| `J1939FscpConfigSet` | 1 | **J1939Fscp** 模块的配置参数和子容器。 |
| `J1939FscpGeneral` | 1 | **J1939Fscp** 模块的通用配置参数。 |

#### 9.1.2. J1939FscpGeneral

* **父容器**：`J1939Fscp`
* **多重性**：1
* **说明**：**J1939Fscp** 模块的通用配置参数。
* **包含的容器**：无。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpDevErrorDetect` | 1 | `EcucBooleanParamDef` | - | `false` | 启用/禁用开发错误检测。值配置类：预编译时间，所有变体。 |
| `J1939FscpMainFunctionPeriod` | 1 | `EcucFloatParamDef` | `]0 .. INF[` | - | `J1939Fscp_MainFunction` 的执行周期。值配置类：预编译时间，所有变体。 |
| `J1939FscpVersionInfoApi` | 1 | `EcucBooleanParamDef` | - | `false` | 启用/禁用 `J1939Fscp_GetVersionInfo()` 获取主版本、次版本和补丁版本信息的功能。值配置类：预编译时间，所有变体。 |

#### 9.1.3. J1939FscpConfigSet

* **父容器**：`J1939Fscp`
* **多重性**：1
* **说明**：**J1939Fscp** 模块的配置参数和子容器。
* **包含的参数**：无。

| 容器名称 | 多重性 | 说明 |
|---|---:|---|
| `J1939FscpRxChannel` | `0..*` | **J1939Fscp** 用于接收的物理 **CAN** 通道。 |
| `J1939FscpTxChannel` | `0..*` | **J1939Fscp** 用于发送的物理 **CAN** 通道。 |

#### 9.1.4. J1939FscpRxChannel

* **父容器**：`J1939FscpConfigSet`
* **多重性**：`0..*`；支持构建后变体多重性。
* **说明**：**J1939Fscp** 用于接收的物理 **CAN** 通道。

| 参数名称 | 多重性 | 类型 | 说明 |
|---|---:|---|---|
| `J1939FscpRxChannelComMNetworkHandleRef` | 1 | 对 `ComMChannel` 的符号名称引用 | 引用与 `J1939FscpRxChannel` 对应的 `ComMChannel`，用于验证 **J1939Fscp** 配置。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |

包含的容器：

| 容器名称 | 多重性 | 说明 |
|---|---:|---|
| `J1939FscpRxPg` | `1..*` | 包含所接收 **SDM** 和上层 **PDU** 的配置。 |
| `J1939FscpShmRxPdu` | 1 | 包含用于接收 **SHM PG** 的 **PDU** 配置；该 **PDU** 使用 `CAN_ID_32` 类型的元数据项。 |

#### 9.1.5. J1939FscpRxPg

* **父容器**：`J1939FscpRxChannel`
* **多重性**：`1..*`；支持构建后变体多重性。
* **说明**：包含所接收 **SDM** 和上层 **PDU** 的配置。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpRxInstances` | 1 | `EcucIntegerParamDef` | `0 .. 64009` | - | 配置可并行接收的具有相同 **PGN** 的 **SDG** 最大数量。仅当为 `J1939FscpSdgRxPdu` 配置元数据时相关。支持构建后变体多重性。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |
| `J1939FscpRxSrvt` | 1 | `EcucFloatParamDef` | `]0 .. INF[` | - | 设置安全相关验证时间最大值（**SRVT_Maximum**），用于在接收到 **SHM** 后确定对应 **SDM** 的超时。超时后丢弃整个 **SDG**。；值配置类：预编译 + 链接 + 构建后 |

包含的容器：

| 容器名称 | 多重性 | 说明 |
|---|---:|---|
| `J1939FscpSdgRxPdu` | 1 | 包含用于将接收到的 **SDG** 转发到上层的 **PDU** 配置；该 **PDU** 可生成 `CAN_ID_32` 类型的元数据项。 |
| `J1939FscpSdmRxPdu` | 1 | 包含用于接收 **SDM PG** 的 **PDU** 配置；该 **PDU** 可使用 `CAN_ID_32` 类型的元数据项。 |

#### 9.1.6. J1939FscpSdgRxPdu

* **父容器**：`J1939FscpRxPg`
* **多重性**：1
* **说明**：包含用于将接收到的 **SDG** 转发到上层的 **PDU** 配置；该 **PDU** 可生成 `CAN_ID_32` 类型的元数据项。
* **包含的容器**：无。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpSdgRxPduId` | 1 | `EcucIntegerParamDef`（生成符号名称） | `0 .. 65535` | - | 用于向 **PduR** 进行 `RxIndication` 的 **PDU** 标识符；`withAuto = true`。；值配置类：预编译，所有变体 |
| `J1939FscpSdgRxPduRef` | 1 | 对 `Pdu` 的引用 | - | - | 引用全局 **PDU**。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |

#### 9.1.7. J1939FscpSdmRxPdu

* **父容器**：`J1939FscpRxPg`
* **多重性**：1
* **说明**：包含用于接收 **SDM PG** 的 **PDU** 配置；该 **PDU** 可使用 `CAN_ID_32` 类型的元数据项。
* **包含的容器**：无。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpSdmRxPduId` | 1 | `EcucIntegerParamDef`（生成符号名称） | `0 .. 65535` | - | 用于来自 **PduR** 的 `RxIndication` 的 **PDU** 标识符；`withAuto = true`。；值配置类：预编译，所有变体 |
| `J1939FscpSdmRxPduRef` | 1 | 对 `Pdu` 的引用 | - | - | 引用全局 **PDU**。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |

#### 9.1.8. J1939FscpShmRxPdu

* **父容器**：`J1939FscpRxChannel`
* **多重性**：1
* **说明**：包含用于接收 **SHM PG** 的 **PDU** 配置；该 **PDU** 使用 `CAN_ID_32` 类型的元数据项。
* **包含的容器**：无。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpShmRxPduId` | 1 | `EcucIntegerParamDef`（生成符号名称） | `0 .. 65535` | - | 用于来自 **PduR** 的 `RxIndication` 的 **PDU** 标识符；`withAuto = true`。；值配置类：预编译，所有变体 |
| `J1939FscpShmRxPduRef` | 1 | 对 `Pdu` 的引用 | - | - | 引用全局 **PDU**。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |

#### 9.1.9. J1939FscpTxChannel

* **父容器**：`J1939FscpConfigSet`
* **多重性**：`0..*`；支持构建后变体多重性。
* **说明**：**J1939Fscp** 用于发送的物理 **CAN** 通道。

| 参数名称 | 多重性 | 类型 | 说明 |
|---|---:|---|---|
| `J1939FscpTxChannelComMNetworkHandleRef` | 1 | 对 `ComMChannel` 的符号名称引用 | 引用与 `J1939FscpTxChannel` 对应的 `ComMChannel`，用于验证 **J1939Fscp** 配置。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |

包含的容器：

| 容器名称 | 多重性 | 说明 |
|---|---:|---|
| `J1939FscpShmTxPdu` | 1 | 包含用于发送 **SHM PG** 的 **PDU** 配置；该 **PDU** 生成 `CAN_ID_32` 类型的元数据项。 |
| `J1939FscpTxPg` | `1..*` | 包含所发送 **SDM** 和上层 **PDU** 的配置。 |

#### 9.1.10. J1939FscpTxPg

* **父容器**：`J1939FscpTxChannel`
* **多重性**：`1..*`；支持构建后变体多重性。
* **说明**：包含所发送 **SDM** 和上层 **PDU** 的配置。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpShmTxPriority` | `0..1` | `EcucIntegerParamDef` | `0 .. 7` | - | 配置发送 **SHM** 消息时使用的优先级。该参数可用于覆盖来自 `J1939FscpSdgTxPdu` 元数据的优先级。支持构建后变体值。；值配置类：预编译 + 链接 + 构建后 |
| `J1939FscpTxSrvt` | 1 | `EcucFloatParamDef` | `]0 .. INF[` | - | 设置安全相关验证时间最大值（**SRVT_Maximum**），用于确定发送 **SHM** 消息后传输对应 **SDM** 消息的时间限制。超过该时间后丢弃 **SDM**。；值配置类：预编译 + 链接 + 构建后 |

包含的容器：

| 容器名称 | 多重性 | 说明 |
|---|---:|---|
| `J1939FscpSdgTxPdu` | 1 | 包含用于从上层接受待发送 **SDG** 的 **PDU** 配置；该 **PDU** 可使用 `CAN_ID_32` 类型的元数据项。 |
| `J1939FscpSdmTxPdu` | 1 | 包含用于发送 **SDM PG** 的 **PDU** 配置；该 **PDU** 可生成 `CAN_ID_32` 类型的元数据项。 |

#### 9.1.11. J1939FscpSdgTxPdu

* **父容器**：`J1939FscpTxPg`
* **多重性**：1
* **说明**：包含用于从上层接受待发送 **SDG** 的 **PDU** 配置；该 **PDU** 可使用 `CAN_ID_32` 类型的元数据项。
* **包含的容器**：无。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpSdgTxPduId` | 1 | `EcucIntegerParamDef`（生成符号名称） | `0 .. 65535` | - | 用于来自 **PduR** 的 `Transmit` 的 **PDU** 标识符；`withAuto = true`。；值配置类：预编译，所有变体 |
| `J1939FscpSdgTxPduRef` | 1 | 对 `Pdu` 的引用 | - | - | 引用全局 **PDU**。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |

#### 9.1.12. J1939FscpSdmTxPdu

* **父容器**：`J1939FscpTxPg`
* **多重性**：1
* **说明**：包含用于发送 **SDM PG** 的 **PDU** 配置；该 **PDU** 可生成 `CAN_ID_32` 类型的元数据项。
* **包含的容器**：无。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpSdmTxPduId` | 1 | `EcucIntegerParamDef`（生成符号名称） | `0 .. 65535` | - | 用于向 **PduR** 进行 `TxConfirmation` 的 **PDU** 标识符；`withAuto = true`。；值配置类：预编译，所有变体 |
| `J1939FscpSdmTxPduRef` | 1 | 对 `Pdu` 的引用 | - | - | 引用全局 **PDU**。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |

#### 9.1.13. J1939FscpShmTxPdu

* **父容器**：`J1939FscpTxChannel`
* **多重性**：1
* **说明**：包含用于发送 **SHM PG** 的 **PDU** 配置；该 **PDU** 生成 `CAN_ID_32` 类型的元数据项。
* **包含的容器**：无。

| 参数名称 | 多重性 | 类型 | 范围 | 默认值 | 说明 |
|---|---:|---|---|---|---|
| `J1939FscpShmTxPduId` | 1 | `EcucIntegerParamDef`（生成符号名称） | `0 .. 65535` | - | 用于向 **PduR** 进行 `TxConfirmation` 的 **PDU** 标识符；`withAuto = true`。；值配置类：预编译，所有变体 |
| `J1939FscpShmTxPduRef` | 1 | 对 `Pdu` 的引用 | - | - | 引用全局 **PDU**。；值配置类：预编译 + 链接（VARIANT-LINK-TIME、VARIANT-POST-BUILD），无独立构建后值 |

### 9.2. 配置约束

本节列出 **J1939Fscp** 的配置约束。

**时序约束**

`J1939FscpMainFunctionPeriod` 的配置应使周期时间足够小，以应对 `J1939FscpRxSrvt` 和 `J1939FscpTxSrvt` 的所有已配置值。

**元数据发送约束**

作为 `J1939FscpSdgTxPduRef` 和 `J1939FscpSdmTxPduRef` 引用的两个全局 **PDU** 应引用同一 `MetaDataType`，或者均不引用 `MetaDataType`。

**元数据接收约束**

作为 `J1939FscpSdgRxPduRef` 和 `J1939FscpSdmRxPduRef` 引用的两个全局 **PDU** 应引用同一 `MetaDataType`，或者均不引用 `MetaDataType`。

## B. AUTOSAR 可追溯项变更历史

请注意，本章列表还包括在后续版本中已从规范移除的可追溯项；这些项在文档中不作为超链接出现。

### B.1. 本文档在 AUTOSAR R25-11 版本的可追溯项变更历史

#### B.1.1. R25-11 新增规范项

无。

#### B.1.2. R25-11 变更的规范项

```text
[ECUC_J1939Fscp_00017]
```

#### B.1.3. R25-11 删除的规范项

无。

#### B.1.4. R25-11 新增约束

无。

#### B.1.5. R25-11 变更的约束

无。

#### B.1.6. R25-11 删除的约束

无。

### B.2. 本文档在 AUTOSAR R24-11 版本的可追溯项变更历史

#### B.2.1. R24-11 新增规范项

```text
[CP_SWS_J1939Fscp_00001] [CP_SWS_J1939Fscp_00002] [CP_SWS_J1939Fscp_00003] [CP_SWS_J1939Fscp_00004] [CP_SWS_J1939Fscp_00005] [CP_SWS_J1939Fscp_00006]
[CP_SWS_J1939Fscp_00007] [CP_SWS_J1939Fscp_00008] [CP_SWS_J1939Fscp_00009] [CP_SWS_J1939Fscp_00010] [CP_SWS_J1939Fscp_00011] [CP_SWS_J1939Fscp_00012]
[CP_SWS_J1939Fscp_00013] [CP_SWS_J1939Fscp_00014] [CP_SWS_J1939Fscp_00015] [CP_SWS_J1939Fscp_00016] [CP_SWS_J1939Fscp_00017] [CP_SWS_J1939Fscp_00018]
[CP_SWS_J1939Fscp_00020] [CP_SWS_J1939Fscp_00021] [CP_SWS_J1939Fscp_00022] [CP_SWS_J1939Fscp_00023] [CP_SWS_J1939Fscp_00024] [CP_SWS_J1939Fscp_00025]
[CP_SWS_J1939Fscp_00026] [CP_SWS_J1939Fscp_00027] [CP_SWS_J1939Fscp_00028] [CP_SWS_J1939Fscp_90001] [CP_SWS_J1939Fscp_90002] [CP_SWS_J1939Fscp_90003]
[CP_SWS_J1939Fscp_90004] [CP_SWS_J1939Fscp_90005] [CP_SWS_J1939Fscp_90006] [CP_SWS_J1939Fscp_90007] [CP_SWS_J1939Fscp_90008] [CP_SWS_J1939Fscp_90009]
[CP_SWS_J1939Fscp_90010] [CP_SWS_J1939Fscp_90011] [CP_SWS_J1939Fscp_90012] [CP_SWS_J1939Fscp_90013] [ECUC_J1939Fscp_00001] [ECUC_J1939Fscp_00002]
[ECUC_J1939Fscp_00003] [ECUC_J1939Fscp_00004] [ECUC_J1939Fscp_00005] [ECUC_J1939Fscp_00006] [ECUC_J1939Fscp_00007] [ECUC_J1939Fscp_00008]
[ECUC_J1939Fscp_00009] [ECUC_J1939Fscp_00010] [ECUC_J1939Fscp_00011] [ECUC_J1939Fscp_00012] [ECUC_J1939Fscp_00013] [ECUC_J1939Fscp_00014]
[ECUC_J1939Fscp_00015] [ECUC_J1939Fscp_00016] [ECUC_J1939Fscp_00017] [ECUC_J1939Fscp_00018] [ECUC_J1939Fscp_00019] [ECUC_J1939Fscp_00020]
[ECUC_J1939Fscp_00021] [ECUC_J1939Fscp_00022] [ECUC_J1939Fscp_00023] [ECUC_J1939Fscp_00024] [ECUC_J1939Fscp_00025] [ECUC_J1939Fscp_00026]
[ECUC_J1939Fscp_00027] [ECUC_J1939Fscp_00028] [ECUC_J1939Fscp_00029] [ECUC_J1939Fscp_00030] [ECUC_J1939Fscp_00031] [ECUC_J1939Fscp_00032]
[ECUC_J1939Fscp_00033] [ECUC_J1939Fscp_00035]
```

#### B.2.2. R24-11 变更的规范项

无。

#### B.2.3. R24-11 删除的规范项

无。

#### B.2.4. R24-11 新增约束

```text
[CP_SWS_J1939Fscp_CONSTR_00001] [CP_SWS_J1939Fscp_CONSTR_00002] [CP_SWS_J1939Fscp_CONSTR_00003]
```

#### B.2.5. R24-11 变更的约束

无。

#### B.2.6. R24-11 删除的约束

无。

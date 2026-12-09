---
title: "Requirements on Data Distribution Service（数据分发服务需求）"
spec: AUTOSAR_FO_RS_DataDistributionService
release: R25-11
---

<!-- 源文档 AUTOSAR_FO_RS_DataDistributionService（R25-11），需求规范（RS），不受 Type A 七章骨架约束；章节结构镜像源文档自身编号。需求项 ID [FO_RS_Dds_*] 与 {DRAFT} 标记按 2026-11-03 批次决议整体省略（标题仅翻译），需求项按其在源文档中的出现顺序补予小节编号（4.2.1.1–4.2.1.7、4.2.2.1、4.2.3.1、4.2.4.1–4.2.4.2、4.2.5.1、4.2.6.1–4.2.6.2、4.2.7.1–4.2.7.4、4.2.8.1–4.2.8.4）。源 §2.2.1/§2.2.2 为「No content」占位节，按占位规则省略；源 §3.2「Abbreviations: None」与源 §4.3「Non-Functional Requirements: None.」为占位节，按占位规则省略；源附录 A「Appendix」为「No content」占位，按占位规则省略。封面元数据表、免责声明与目录按 EXP 流程省略；图 4.1（DDS 逻辑视图）沿用 R23-11 文章的同一插图嵌入，图中散落标签（Topic、QoS、DataWriter 等）为 PDF 转换噪声，予以丢弃。源附录 B 译为「A. AUTOSAR 可追溯项变更历史」，按 R25-11、R24-11、R23-11、R22-11 四个版本分节，纯 ID 列省略、仅保留标题列表（R25-11 新增 8 项、R24-11 变更 14 项、R23-11 新增 14 项、R22-11 新增 14 项）。参考文献按 R25-11 源文档的 12 条编号重排（相对 R23-11：DDS-XTypes [6]→[10]、DDS Security [7]→[11]、E2E Library [8]→[12]、Glossary [5]→[6]），正文引用同步映射。 -->

## 1. 文档范围

本文档规定数据分发服务（**DDS**）[\[1\]](#ref-1) 的需求，**AUTOSAR CP** 和 **AP** 应支持该服务。

**DDS** 是由对象管理组（**OMG**）标准化的、面向数据中心连接的中间件协议和 **API** 标准，因此每一条需求都直接派生自 **OMG** 标准。

详细列表见 [第 4.2 节](#42-功能需求)。

## 2. 所用约定

### 2.1. 文档约定

**AUTOSAR** 文档中需求的表述遵循约束 TPS\_STDT\_00078 规定的表格，见 **Standardization Template** 的「Support for Traceability」章（[\[2\]](#ref-2)）。

需求的表达应使用约束 TPS\_STDT\_00053 规定的义务表达动词形式，见 **Standardization Template** 的「Support for Traceability」章（[\[2\]](#ref-2)）。

在需求中，应使用以下特定语义（基于互联网工程任务组 **IETF**）。

本文档中的关键词「**MUST**」「**MUST NOT**」「**REQUIRED**」「**SHALL**」「**SHALL NOT**」「**SHOULD**」「**SHOULD NOT**」「**RECOMMENDED**」「**MAY**」和「**OPTIONAL**」应解释为：

- **SHALL**：该词表示该定义是本规范的绝对要求。
- **SHALL NOT**：该短语表示该定义是本规范的绝对禁止。
- **MUST**：该词表示由于法律原因，该定义是本规范的绝对要求。
- **MUST NOT**：该短语表示由于法律约束，该定义是本规范的绝对禁止。
- **SHOULD**：该词，或形容词「**RECOMMENDED**」，表示在特定情形下可能存在充分的理由忽略某个特定条目，但在选择不同做法之前，必须理解其全部影响并仔细权衡。
- **SHOULD NOT**：该短语，或短语「**NOT RECOMMENDED**」，表示在特定情形下，某种特定行为是可接受甚至有用的，但在实现以此标签描述的任何行为之前，应充分理解其全部影响并仔细权衡。
- **MAY**：该词，或形容词 **OPTIONAL**，表示某个条目是真正可选的。一家供应商可以选择包含该条目，因为特定市场需要它，或者因为该供应商认为它能增强产品；而另一家供应商可能省略同一条目。不包含某个特定选项的实现，**MUST** 准备好与包含该选项的另一实现互操作，尽管功能可能有所减少。同样，包含某个特定选项的实现，**MUST** 准备好与不包含该选项的另一实现互操作（当然，该选项所提供的特性除外。）

### 2.2. 需求指南

本文档中定义的功能需求按其功能进行了分组。后续章节详述的分组为：

- 通用（**General**）：[第 4.2.1 节](#421-通用)——与 **DDS OMG** 标准相关的各类需求，以及在 **AUTOSAR CP** 和 **AP** 架构中的引入。
- 安全（**Security**）：[第 4.2.2 节](#422-安全)——保证一定程度的安全性所需的需求。
- 功能安全（**Safety**）：[第 4.2.3 节](#423-功能安全)——按照 ISO-26262 [\[3\]](#ref-3) 保证一定程度的功能安全所需的需求。
- **DDS-DCPS** 配置：[第 4.2.4 节](#424-dds-dcps-配置)——陈述与数据中心发布者/订阅者通信范式符合性的需求。
- 单向 DDS 通信的需求：[第 4.2.5 节](#425-单向-dds-通信的需求)——与所使用 **DDS** 传输协议相关的需求。
- **DDSI-RTPS**：[第 4.2.6 节](#426-ddsi-rtps-的需求)——陈述与 **OMG** DDSI-RTPS 协议 [\[4\]](#ref-4) 符合性的需求。
- 面向服务的架构需求：[第 4.2.7 节](#427-面向服务的架构需求)——陈述与 **AUTOSAR** 中面向服务架构定义符合性的需求。
- 动态发现（**Dynamic Discovery**）：[第 4.2.8 节](#428-动态发现需求)——陈述与 **OMG** SPDP、SEDP 协议 [\[4\]](#ref-4) 及 **AUTOSAR** 服务发现 [\[5\]](#ref-5) 符合性的需求。

## 3. 缩略语和缩写

### 3.1. 缩略语

缩略语和缩写参见 [\[6\]](#ref-6)。

**DDS-RPC**
> 基于数据分发服务的远程过程调用（**RPC over DDS**）

## 4. 需求规格

本章描述驱动 **RS DDS** 规范定义工作的全部需求。

### 4.1. 功能概述

数据分发服务（**DDS**）[\[1\]](#ref-1) 是对象管理组（**OMG**）的中间件协议和 **API** 标准。它将系统的组件集成在一起，提供低延迟的数据连接、极高的可靠性和可扩展的架构。

**DDS** 中间件是一个软件层，它将应用与操作系统、网络传输和底层数据格式的细节抽象开来。数据线上格式、发现、连接、可靠性、协议、传输选择、**QoS**、安全等底层细节都由中间件透明管理。

**DDS** 提供 **QoS** 受控的数据共享。应用通过发布和订阅由其主题名（**Topic name**）标识的主题（**Topic**）进行通信。订阅可以指定时间和内容过滤器，只获取在主题上发布的数据的一个子集。一个系统中可以定义多个 **DDS** 域（**Domain**），除非显式部署了跨域路由组件，否则每个域完全隔离运行。

**DDS** 独特地以数据为中心。数据中心性确保所有消息都包含应用理解其接收数据所需的上下文信息。数据中心性的本质在于 **DDS** 知道它存储什么数据，并控制如何共享该数据。使用传统以消息为中心的中间件的程序员必须编写发送消息的代码。相反，使用以数据为中心的中间件的程序员编写指定如何以及何时共享数据的代码。**DDS** 代表应用的需求透明地实现受控、高效、安全的数据共享，而不是在应用（用户）代码中管理所有这些复杂性。

#### 4.1.1. 全局数据空间

**DDS** 应用依赖于一个独立于所用平台的数据模型。该模型定义全局数据空间（**global data space**），并规定发布者（**Publisher**）和订阅者（**Subscriber**）如何引用该空间的一部分。数据模型可以简单到只是一组互不相关的数据结构，每个由一个主题和一个数据类型（**Data Type**）标识。

主题由全局数据空间内的名称唯一标识。此外，数据类型提供中间件操纵数据所需的结构信息。类型化接口的使用意味着需要一个生成工具，将类型描述转换为适当的接口和实现，以填补类型化接口、通用中间件与平台特定细节（例如编程语言）之间的空隙。

![图4.1：DDS 的逻辑视图（**The DDS logical view**）](Figure4-1.png)

以下定义可能有助于更好地理解本文档中需求的含义和上下文：

- **Entity**（实体）：**DDS** 的基础对象类，几乎所有其他对象都是它的特化。
- **Topic**（主题）：主题关联一个名称、一个数据类型和一组 **QoS** 策略值。除主题 **QoS** 之外，与该主题关联的 **DataWriter** 的 **QoS** 以及与该 **DataWriter** 关联的 **Publisher** 的 **QoS** 控制发布者侧行为，而相应的主题、**DataReader** 和 **Subscriber** 的 **QoS** 控制订阅者侧行为。
- **Publisher**（发布者）：该实体负责数据分发。它可以将不同数据类型的数据发布到不同主题。
- **DataWriter**（数据写者）：应用必须使用一个或多个 **DataWriter** 向 **Publisher** 传达某个主题数据对象的存在和值更新。当数据对象值通过相应的 **DataWriter** 传达给 **Publisher** 后，执行分发是 **Publisher** 的职责（**Publisher** 将按照其自身的 **QoS** 或附加到相应 **DataWriter** 的 **QoS** 完成分发）。
- **Subscriber**（订阅者）：该实体负责数据接收。它可以从不同主题接收不同数据类型的数据。
- **DataReader**（数据读者）：应用必须使用一个或多个 **DataReader** 向 **Subscriber** 传达对某个主题值更新的兴趣。当数据对象值通过相应的 **DataReader** 传达给 **Subscriber** 后，通知并将数据交给应用是 **Subscriber** 的职责（**Subscriber** 将按照其自身的 **QoS** 或附加到相应 **DataReader** 的 **QoS** 完成此操作）。
- **Domain**（域）：表示一个通信平面，只有附加到同一域的 **Publisher** 和 **Subscriber** 才能通过 **DomainParticipant** 实体交互。
- **Quality of Services (QoS)**（服务质量）：**QoS** 是用于规定实体行为的一般概念。**QoS** 由单个 **QoS** 策略组成。影响多个实体的一个或多个 **QoS** 策略的特定值可以分组在 **QoS** profile 中。

#### 4.1.2. 面向服务的架构

在 **AUTOSAR** 中，服务实例（**Service Instance**）是实现服务接口（**Service Interface**）的功能实体。服务接口将符合不同通信范式（大多是发布-订阅、请求-响应等通用且众所周知的模式的 **AUTOSAR** 特化）的命名元素分组在一起。

在面向服务的架构（**SOA**）中，应用可以提供（即充当服务器）或需要（即充当客户端）符合预先约定服务接口的服务实例。在此类场景中，应用松耦合，并通过提供面向服务功能的中间件层进行通信。

**DDS** 可以通过支持 **AUTOSAR Adaptive Platform** 通信管理功能集群 [\[8\]](#ref-8) 定义的以下五种通信方式来实现这些 **SOA** 功能：

- 发现（**Discovery**）：服务实例在网络中动态实例化和被发现的能力
- 事件（**Events**）：从服务提供方向订阅服务消费方的单向类型化数据传输
- 触发器（**Triggers**）：从服务提供方向订阅服务消费方的单向触发器传输
- 方法（**Methods**）：服务消费方与服务提供方之间的双向或单向方法调用
- 字段（**Fields**）：服务提供方上的类型化数据元素，服务消费方可显式读取、修改或订阅

本文档定义 **DDS** 中间件实现的一般需求，以在 **AUTOSAR** 中实现该级别的 **SOA** 支持，其方式与 SOME/IP 协议 [\[9\]](#ref-9) 类似且并行。

#### 4.1.3. 动态发现

以下各小节描述发现协议的不同层次，直至 **AUTOSAR** 与 **DDS** 下的 **SOA** 服务实例发现支持。

##### 4.1.3.1. OMG DDS 发现

**DDS** 发现是不同 **ECU** 上的 **DomainParticipant**、**DataWriter** 和 **DataReader** 动态获知彼此存在与参数的幕后技术。

每个 **DomainParticipant** 维护一个内部易失数据库，其中保存所有已知 **DomainParticipant** 及其承载的 **DataReader**/**DataWriter** 的信息。正是该数据库使 **DataWriter** 与 **DataReader** 能够匹配并最终相互通信。为创建和刷新该数据库，每个应用遵循一个众所周知的发现过程。

**RTPS** 规范将发现协议拆分为两个独立协议：参与者发现协议（**Participant Discovery Protocol**，**PDP**）和端点发现协议（**Endpoint Discovery Protocol**，**EDP**）。

参与者发现协议规定参与者如何在网络中相互发现。

一旦两个参与者相互发现，它们就使用端点发现协议交换各自所含端点（**DataWriter** 和 **DataReader**）的信息。

**DDS** 中间件实现可以选择支持多种 PDP 和 EDP，可能是供应商特定的。只要两个参与者至少有一个共同的 PDP 和 EDP，它们就可以交换发现信息。

为在动态发现场景中实现互操作，如 [4.2.8.1](#4281-按-dds-rtps-规范可选支持-spdp) 和 [4.2.8.2](#4282-按-dds-rtps-规范可选支持-sedp) 所规定，所有 **DDS** 实现至少应提供以下发现协议（详见 [\[4\]](#ref-4)）：

- 简单参与者发现协议（**Simple Participant Discovery Protocol**，**SPDP**）
- 简单端点发现协议（**Simple Endpoints Discovery Protocol**，**SEDP**）

##### 4.1.3.2. AUTOSAR 服务实例发现

一旦 **DDS DomainParticipant** 相互发现，还会进行一组附加交换，以便：

- 提供服务的应用通告可用的服务实例
- 需要服务的应用发现并绑定到服务实例

有关 **AUTOSAR DDS** 服务发现协议的详细信息，请参见 [\[5\]](#ref-5)。

### 4.2. 功能需求

#### 4.2.1. 通用

##### 4.2.1.1. DDS 符合性

| 描述 | **AUTOSAR** 的 **DDS** 组件应符合 [\[1\]](#ref-1) 中定义的 **DDS** 最小 Profile（**Minimum Profile**）、[\[4\]](#ref-4) 中定义的 **DDS** 线上互操作协议（**DDSI-RTPS**），以及 [\[10\]](#ref-10) 中定义的 **DDS-XTYPES** 最小编程接口和网络互操作 Profile。 |
| --- | --- |
| 理由 | 与实现 **DDS** 的其他节点互操作 |
| 依赖项 | - |
| 用例 | • 不同类型架构之间的互通信（例如：**AP**/**CP** 通信兼容性）<br>* 与基于 **DDS** 的仿真器或 **ADAS** 系统互通信（例如基于 **ROS2**） |
| 适用平台 | **FO**、**CP** |
| 支撑材料 | **OMG** Data Distribution Service 协议规范 [\[1\]](#ref-1)；**OMG** DDS Interoperability Wire Protocol [\[4\]](#ref-4)；**OMG** Extensible and Dynamic Topic Types for DDS [\[10\]](#ref-10) |

##### 4.2.1.2. DDS 标准序列化规则

| 描述 | 发送到网络的数据包应符合 [\[4\]](#ref-4) 中定义的 **DDS** 互操作线上协议（**DDSI-RTPS**）。 |
| --- | --- |
| 理由 | 与实现 **DDS** 的其他节点互操作 |
| 依赖项 | - |
| 用例 | • 不同类型架构之间的互通信<br>* 与基于 **DDS** 的仿真器或 **ADAS** 系统互通信（例如基于 **ROS2**） |
| 支撑材料 | **OMG** DDS Interoperability Wire Protocol [\[4\]](#ref-4) |
| 适用平台 | **FO**、**CP** |

##### 4.2.1.3. DDS 载荷序列化规则

| 描述 | 载荷的序列化应按照 [\[10\]](#ref-10) 中定义的 **DDS** 标准序列化规则完成。 |
| --- | --- |
| 理由 | 与实现 **DDS** 的其他节点互操作 |
| 依赖项 | - |
| 用例 | • 不同类型架构之间的互通信<br>* 与基于 **DDS** 的仿真器或 **ADAS** 系统互通信（例如基于 **ROS2**） |
| 支撑材料 | **OMG** Extensible and Dynamic Topic Types for DDS [\[10\]](#ref-10) |
| 适用平台 | **FO**、**CP** |

##### 4.2.1.4. DDS 服务质量

| 描述 | **AUTOSAR** 的 **DDS** 组件应支持 **DDS QoS** 策略。 |
| --- | --- |
| 理由 | 利用 **QoS** 策略特性 |
| 依赖项 | - |
| 用例 | • 时间敏感网络支持<br>* 功能安全支持<br>* 自定义呈现顺序 |
| 支撑材料 | **OMG** Data Distribution Service 协议规范 [\[1\]](#ref-1) |
| 适用平台 | **FO**、**CP** |

##### 4.2.1.5. DDS AUTOSAR 组件接收未序列化数据

| 描述 | 为了更好地集成 **DDS** 的数据中心能力，**AUTOSAR** 的 **DDS** 组件应以未序列化格式接收和产生数据。 |
| --- | --- |
| 理由 | 为了利用全部 **DDS** 功能，**DDS** 组件应使用未变换的数据工作。**DDS** 中间件应知晓其接收到的应用数据类型。 |
| 依赖项 | - |
| 用例 | - |
| 支撑材料 | **OMG** Data Distribution Service 协议规范 [\[1\]](#ref-1) |
| 适用平台 | **FO**、**CP** |

##### 4.2.1.6. 类型定义

| 描述 | **DDS** 中间件应为每个受支持的 **AUTOSAR** 平台，定义 **DDS** 通信中相关的 **AUTOSAR** 类型与 **DDS** 类型之间无歧义的映射。 |
| --- | --- |
| 理由 | 应用软件组件将只与 **AUTOSAR API** 和类型系统打交道，因此需要支持数据格式一致性的内部映射。 |
| 依赖项 | - |
| 用例 | - |
| 支撑材料 | **OMG** Extensible and Dynamic Topic Types for DDS [\[10\]](#ref-10) |
| 适用平台 | **FO**、**CP** |

##### 4.2.1.7. 定制

| 描述 | **DDS** 应允许在 **ECU** 内对 **DDS** 实体进行定制。 |
| --- | --- |
| 理由 | 与其他基于 **DDS** 的系统互操作，适配它们的数据架构和特定 **QoS** 策略。 |
| 依赖项 | - |
| 用例 | - |
| 支撑材料 | - |
| 适用平台 | **FO**、**CP** |

#### 4.2.2. 安全

##### 4.2.2.1. 安全机制

| 描述 | **DDS** 中间件应支持并实现 **DDS Security** [\[11\]](#ref-11) 的 **DDSI-RTPS** 线上协议扩展，以保证数据完整性和数据认证。 |
| --- | --- |
| 理由 | 由于将提供外部和混合通信，通信必须被保护 |
| 依赖项 | - |
| 用例 | • 与车辆内其他平台的安全互操作 |
| 支撑材料 | **OMG** DDS Security Specification [\[11\]](#ref-11) |
| 适用平台 | **FO**、**CP** |

#### 4.2.3. 功能安全

##### 4.2.3.1. 功能安全机制

| 描述 | **DDS** 中间件应支持符合 **ISO 26262** 的 **E2E** [\[12\]](#ref-12) 功能安全机制，且不破坏 **DDS** 与 **DDSI-RTPS** 规范的符合性。 |
| --- | --- |
| 理由 | 由于将提供外部和混合通信，通信必须纳入功能安全机制 |
| 依赖项 | - |
| 用例 | • 与车辆内其他平台的安全互操作 |
| 支撑材料 | ISO 26262 [\[3\]](#ref-3) |
| 适用平台 | **FO**、**CP** |

#### 4.2.4. DDS-DCPS 配置

##### 4.2.4.1. 发布

| 描述 | **DDS AUTOSAR** 组件应允许在特定主题上发布数据。 |
| --- | --- |
| 理由 | 发送数据 |
| 依赖项 | - |
| 用例 | 发送类型化数据 |
| 支撑材料 | **OMG** Data Distribution Service 协议规范 [\[1\]](#ref-1) |
| 适用平台 | **FO**、**CP** |

##### 4.2.4.2. 订阅

| 描述 | **DDS AUTOSAR** 组件应允许订阅特定主题。 |
| --- | --- |
| 理由 | 接收类型化数据 |
| 依赖项 | - |
| 用例 | 接收特定数据类型 |
| 支撑材料 | **OMG** Data Distribution Service 协议规范 [\[1\]](#ref-1) |
| 适用平台 | **FO**、**CP** |

#### 4.2.5. 单向 DDS 通信的需求

##### 4.2.5.1. 传输协议

| 描述 | **AUTOSAR DDS** 组件应支持其下层的不同传输协议。 |
| --- | --- |
| 理由 | **AUTOSAR DDS** 组件不感知传输协议。 |
| 依赖项 | - |
| 用例 | • 时间关键通信使用基于 **UDP** 的 **DDS**<br>* 时间非关键的大数据通信使用基于 **TCP** 的 **DDS**<br>* **ECU** 内部通信使用共享内存 |
| 支撑材料 | DDS Interoperability Wire Protocol（[\[4\]](#ref-4)，第 9 章） |
| 适用平台 | **FO**、**CP** |

#### 4.2.6. DDSI-RTPS 的需求

##### 4.2.6.1. RTPS 消息封装

| 描述 | **AUTOSAR** 的 **DDS** 组件应将数据封装进 **RTPS** 消息。 |
| --- | --- |
| 理由 | **DDS** 使用 **RTPS** 消息互通信 |
| 依赖项 | - |
| 用例 | **DDS** 互通信 |
| 支撑材料 | - |
| 适用平台 | **FO**、**CP** |

##### 4.2.6.2. RTPS 消息解封装

| 描述 | **AUTOSAR** 的 **DDS** 组件应从 **RTPS** 消息中解封装数据。 |
| --- | --- |
| 理由 | **DDS** 使用 **RTPS** 消息互通信 |
| 依赖项 | - |
| 用例 | **DDS** 互通信 |
| 支撑材料 | - |
| 适用平台 | **FO**、**CP** |

#### 4.2.7. 面向服务的架构需求

##### 4.2.7.1. DDS 事件通信支持

| 描述 | **DDS** 应支持事件通信（**event communication**），即由服务提供方产生并发送的单向通信。 |
| --- | --- |
| 理由 | 基于事件的通信需要在网络通信中予以考虑 |
| 依赖项 | - |
| 用例 | 传输基于事件产生的数据，例如换挡（**gear-shifts**） |
| 支撑材料 | 《SOME/IP 协议规范》[\[9\]](#ref-9) |
| 适用平台 | **FO**、**CP** |

##### 4.2.7.2. DDS 方法通信支持

| 描述 | **DDS** 应支持方法通信（**method communication**），包括双向和单向 **RPC** 通信。在后一种情况下，被调用方无需将结果告知调用方；而在前一种情况下，调用方必须将结果告知被调用方。 |
| --- | --- |
| 理由 | 远程过程调用要么需要接收结果，要么不需要 |
| 依赖项 | - |
| 用例 | 远程过程调用 |
| 支撑材料 | 《SOME/IP 协议规范》[\[9\]](#ref-9)、**OMG** RPC over DDS [\[7\]](#ref-7) |
| 适用平台 | **FO**、**CP** |

##### 4.2.7.3. DDS 双向方法通信的错误处理支持

| 描述 | **DDS** 应支持双向方法通信的错误处理，并将被调用方侧的错误传达回调用方。 |
| --- | --- |
| 理由 | 对于由中心方持有的属性，该通信模式提供显式访问和面向订阅的数据访问。 |
| 依赖项 | - |
| 用例 | 车辆中的某一方持有中心属性，该属性由多个其他方设置和/或使用。 |
| 支撑材料 | 《SOME/IP 协议规范》[\[9\]](#ref-9)、**OMG** RPC over DDS [\[7\]](#ref-7) |
| 适用平台 | **FO**、**CP** |

##### 4.2.7.4. DDS 带 getter、setter 和通知事件的字段通信

| 描述 | **DDS** 应支持带 getter、setter 和通知事件的字段通信。 |
| --- | --- |
| 理由 | 对于由中心方持有的属性，该通信模式提供显式访问和面向订阅的数据访问。 |
| 依赖项 | - |
| 用例 | 车辆中的某一方持有中心属性，该属性由多个其他方设置和/或使用。 |
| 支撑材料 | 《SOME/IP 协议规范》[\[9\]](#ref-9)、**OMG** RPC over DDS [\[7\]](#ref-7) |
| 适用平台 | **FO**、**CP** |

#### 4.2.8. 动态发现需求

##### 4.2.8.1. 按 DDS-RTPS 规范可选支持 SPDP

| 描述 | **DDS** 应可选支持简单参与者发现协议（**SPDP**）。注意：如果缺少静态远程 **DomainParticipant** 配置，则需要支持 **SPDP**。 |
| --- | --- |
| 理由 | 该协议是通用简单参与者协议（**PDP**）的唯一标准实现。它代表整个 **DDS** 动态发现过程的第一步。每个参与者的目标是获得其 peers 列表中所有远程参与者的完整列表。peers 列表是参与者可与之通信的节点列表。 |
| 依赖项 | - |
| 用例 | **DDS** 中间件应用 |
| 支撑材料 | **OMG** DDS Interoperability Wire Protocol（**DDS-RTPS**）[\[4\]](#ref-4) |
| 适用平台 | **FO**、**CP** |

##### 4.2.8.2. 按 DDS-RTPS 规范可选支持 SEDP

| 描述 | **DDS** 应可选支持简单端点发现协议（**SEDP**）。注意：如果缺少静态远程端点（writer、reader）配置，则需要支持 **SEDP**。 |
| --- | --- |
| 理由 | 该协议是通用简单端点协议（**EDP**）的唯一标准实现。它代表整个 **DDS** 动态发现过程的第二步。一旦远程参与者列表已知，每个参与者的目标是获得其拥有的所有实体（即 **RTPS** writer/reader）的完整列表。 |
| 依赖项 | - |
| 用例 | **DDS** 中间件应用 |
| 支撑材料 | **OMG** DDS Interoperability Wire Protocol（**DDS-RTPS**）[\[4\]](#ref-4) |
| 适用平台 | **FO**、**CP** |

##### 4.2.8.3. 支持 DomainParticipant USER_DATA QoS 策略

| 描述 | 如要支持 **AUTOSAR DDS** 服务发现协议规范所述的 **FO PRS DDSServiceDiscoveryProtocol** 服务发现，**DDS** 应支持 **DomainParticipant** 的 `USER_DATA` QoS 策略。 |
| --- | --- |
| 理由 | `USER_DATA` QoS 策略是与 **AP** 兼容所必需的 |
| 依赖项 | - |
| 用例 | **AUTOSAR** 应用中的 **DDS** 中间件 |
| 支撑材料 | **OMG** DDS Interoperability Wire Protocol（**DDS-RTPS**）[\[4\]](#ref-4)、**AUTOSAR** 服务发现协议规范 [\[5\]](#ref-5) |
| 适用平台 | **FO**、**CP** |

##### 4.2.8.4. 支持 Publisher/Subscriber PARTITION QoS 策略

| 描述 | 如要支持 **AUTOSAR DDS** 服务发现协议规范所述的基于 Partition 的资源标识，**DDS** 应支持 **Publisher**/**Subscriber** 的 `PARTITION` QoS 策略。 |
| --- | --- |
| 理由 | 在特定 **DDS** 域中唯一实例化并可寻址。在该机制中，使用 **DDS** **Publisher** 和 **Subscriber** 实体的 `PARTITION` QoS 策略。 |
| 依赖项 | - |
| 用例 | **AUTOSAR** 应用中的 **DDS** 中间件 |
| 支撑材料 | **OMG** DDS Interoperability Wire Protocol（**DDS-RTPS**）[\[4\]](#ref-4)、**AUTOSAR** 服务发现协议规范 [\[5\]](#ref-5) |
| 适用平台 | **FO**、**CP** |

## 5. 参考文献

<a id="ref-1"></a>[1] Data Distribution Service (DDS), Version 1.4
> http://www.omg.org/spec/DDS/1.4

<a id="ref-2"></a>[2] Standardization Template
> AUTOSAR_FO_TPS_StandardizationTemplate

<a id="ref-3"></a>[3] ISO 26262:2018 道路车辆——功能安全
> https://www.iso.org

<a id="ref-4"></a>[4] DDS Interoperability Wire Protocol, Version 2.2
> http://www.omg.org/spec/DDSI-RTPS/2.2

<a id="ref-5"></a>[5] Specification of DDS Service Discovery Protocol
> [DDS Service Discovery Protocol Specification（DDS 服务发现协议规范）](../prs_dds_service_discovery_protocol/index.md)

<a id="ref-6"></a>[6] Glossary
> [AUTOSAR 术语表](../../../../glossary.md)

<a id="ref-7"></a>[7] RPC over DDS, Version 1.0
> https://www.omg.org/spec/DDS-RPC/1.0

<a id="ref-8"></a>[8] Specification of Communication Management
> AUTOSAR_AP_SWS_CommunicationManagement

<a id="ref-9"></a>[9] SOME/IP Protocol Specification
> AUTOSAR_FO_PRS_SOMEIPProtocol

<a id="ref-10"></a>[10] Extensible and Dynamic Topic Types for DDS, Version 1.2
> https://www.omg.org/spec/DDS-XTypes/1.2

<a id="ref-11"></a>[11] DDS Security, Version 1.1
> https://www.omg.org/spec/DDS-SECURITY/1.1

<a id="ref-12"></a>[12] Specification of SW-C End-to-End Communication Protection Library
> AUTOSAR_CP_SWS_E2ELibrary

## A. AUTOSAR 可追溯项变更历史

请注意，本章中的列表还包括在后续版本中已从规范中移除的可追溯项。这些可追溯项在文档中不作为超链接出现。

由于本批次决议整体省略需求项 ID，本章按版本以标题列表呈现。

### A.1. 本文档依据 AUTOSAR 版本 R25-11 的可追溯项变更历史

#### A.1.1. R25-11 中新增的需求

表A.1：R25-11 中新增的需求

| 标题 |
| --- |
| DDS 事件通信支持 |
| DDS 方法通信支持 |
| DDS 双向方法通信的错误处理支持 |
| DDS 带 getter、setter 和通知事件的字段通信 |
| 按 DDS-RTPS 规范可选支持 SPDP |
| 按 DDS-RTPS 规范可选支持 SEDP |
| 支持 DomainParticipant USER_DATA QoS 策略 |
| 支持 Publisher/Subscriber PARTITION QoS 策略 |

#### A.1.2. R25-11 中变更的需求

无

#### A.1.3. R25-11 中删除的需求

无

### A.2. 本文档依据 AUTOSAR 版本 R24-11 的可追溯项变更历史

#### A.2.1. R24-11 中新增的需求

无

#### A.2.2. R24-11 中变更的需求

表A.2：R24-11 中变更的需求

| 标题 |
| --- |
| DDS 符合性 |
| DDS 标准序列化规则 |
| DDS 载荷序列化规则 |
| DDS 服务质量 |
| **DDS AUTOSAR** 组件接收未序列化数据 |
| 类型定义 |
| 定制 |
| 安全机制 |
| 功能安全机制 |
| 发布 |
| 订阅 |
| 传输协议 |
| RTPS 消息封装 |
| RTPS 消息解封装 |

#### A.2.3. R24-11 中删除的需求

无

### A.3. 本文档依据 AUTOSAR 版本 R23-11 的可追溯项变更历史

#### A.3.1. R23-11 中新增的需求

表A.3：R23-11 中新增的需求

| 标题 |
| --- |
| DDS 符合性 |
| DDS 标准序列化规则 |
| DDS 载荷序列化规则 |
| DDS 服务质量 |
| **DDS AUTOSAR** 组件接收未序列化数据 |
| 类型定义 |
| 定制 |
| 安全机制 |
| 功能安全机制 |
| 发布 |
| 订阅 |
| 传输协议 |
| RTPS 消息封装 |
| RTPS 消息解封装 |

#### A.3.2. R23-11 中变更的需求

无

#### A.3.3. R23-11 中删除的需求

无

### A.4. 本文档依据 AUTOSAR 版本 R22-11 的可追溯项变更历史

#### A.4.1. R22-11 中新增的需求

表A.4：R22-11 中新增的需求

| 标题 |
| --- |
| DDS 符合性 |
| DDS 标准序列化规则 |
| DDS 载荷序列化规则 |
| DDS 服务质量 |
| 类型定义 |
| 定制 |
| 安全机制 |
| 功能安全机制 |
| 发布 |
| 订阅 |
| 传输协议 |
| RTPS 消息封装 |
| RTPS 消息解封装 |
| **DDS AUTOSAR** 组件接收未序列化数据 |

#### A.4.2. R22-11 中变更的需求

无

#### A.4.3. R22-11 中删除的需求

无

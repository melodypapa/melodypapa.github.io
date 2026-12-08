---
title: "DDS Service Discovery Protocol Specification（DDS 服务发现协议规范）"
spec: AUTOSAR_FO_PRS_DDSServiceDiscoveryProtocol
release: R25-11
---

<!-- 源文档 AUTOSAR_FO_PRS_DDSServiceDiscoveryProtocol（R25-11），协议规范（PRS），不受 Type A 七章骨架约束；章节结构镜像源文档自身编号（1–7 + 附录）。源第 4 章「Protocol Requirements」的 4.1「Requirements Traceability」为纯 ID 追溯表，按 2026-11-03 Foundation 批次决议省略（该章引言保留，故后续章号不变）；协议项 ID 标记、Status/Upstream requirements 元数据、草稿标志与 ⌈ ⌋ 定界符整体省略，协议项以编号子标题 + 段落形式呈现，标题仅翻译。整节内容仅为占位的 1.2.2「Limitations」、1.3.3「Dependencies to the Application Layer」、3.2「Related specification」、6.4「Services / Commands」、第 8 章「Protocol usage and guidelines」与附录 A「Appendix」按 2026-10-28 占位节决议省略。源附录 B 译为「A. AUTOSAR 可追溯项变更历史」。本文档无内容插图（源图均为封面、分隔与页面装饰），不嵌入图片。源表 2.1、7.1 以 GFM 呈现，表 7.1 的 PDF 断词伪影已还原为完整标识符。 -->

## 1. 简介和概述

本协议规范详细说明 **OMG® DDS®** 数据类型、QoS 策略、序列以及 AUTOSAR 基于 DDS 的服务发现协议的语义。

AUTOSAR 平台采用面向服务的架构（**Service-Oriented Architecture**，**SOA**）通信范式。在 **SOA** 系统中，应用将内聚地组合各类元素（**Element**）的服务接口（**Service Interface**）作为服务实例（**Service Instance**）提供、需要或两者兼有。

在此背景下，可通过 **Classic Platform** 的 DDS 基础软件模块和 **Adaptive Platform** 的 DDS 网络绑定所启用的 **OMG® DDS®** 来通告和发现服务实例。

### 1.1. 协议目的和目标

本协议定义如何使用 **OMG® DDS®** 中间件标准来通告和发现服务实例。

### 1.2. 协议的适用性

本协议适用于以下环境中的 DDS 服务实例通告与发现：

- AUTOSAR **Classic Platform**
- AUTOSAR **Adaptive Platform**
- 以 AUTOSAR 互操作为目标的非 AUTOSAR 平台

#### 1.2.1. 约束和假设

以下约束和假设适用于本文档：

- **OMG® DDS®** 系列标准已经定义了线上协议、数据类型描述格式、QoS 策略和 API。
- 相反，本文档中的「协议」以服务接口通告与发现过程中涉及的 **OMG® DDS®** API 交互、QoS 策略配置和数据类型定义来描述。

### 1.3. 依赖关系

#### 1.3.1. 对其他协议层的依赖

本文档描述的协议间接依赖以下 **OMG® DDS®** 协议标准：

- 由 [\[1\]](#ref-1) 定义的 DDS 线上互操作协议（**DDSI-RTPS**）
- 由 [\[2\]](#ref-2) 定义的 **DDS-XTYPES** 最小编程接口和网络互操作 Profile

#### 1.3.2. 对其他标准和规范的依赖

本文档描述的协议面向以下 **OMG® DDS®** 标准和 Profile：

- 由 [\[3\]](#ref-3) 定义的 DDS 最小 Profile（**Minimum Profile**）
- 由 [\[1\]](#ref-1) 定义的 DDS 线上互操作协议（**DDSI-RTPS**）
- 由 [\[2\]](#ref-2) 定义的 **DDS-XTYPES** 最小编程接口和网络互操作 Profile

## 2. 用例

表2.1：用例（**Use Cases**）

| ID | 名称 | 说明 |
| --- | --- | --- |
| UC_001 | 提供服务 | 某个应用向网络中的其他应用提供某个服务接口的实例，并发布该实例的样本。 |
| UC_002 | 要求服务 | 某个应用尝试发现某个服务接口的实例，该实例可能由网络中的其他应用提供。 |
| UC_003 | 消费服务 | 某个应用绑定到已发现的、由网络中的其他应用提供的服务接口实例。 |
| UC_004 | 灵活的通信路径 | 开发者希望在不了解谁会接收数据、谁在发送所需数据的情况下设计其应用。动态服务发现使得在运行期动态创建通信路径成为可能。 |

## 3. 相关文档

### 3.1. 输入文件和相关标准与规范

<a id="ref-1"></a>[1] DDS Interoperability Wire Protocol, Version 2.2
> https://www.omg.org/spec/DDSI-RTPS/2.2

<a id="ref-2"></a>[2] Extensible and Dynamic Topic Types for DDS, Version 1.2
> https://www.omg.org/spec/DDS-XTypes/1.2

<a id="ref-3"></a>[3] Data Distribution Service (DDS), Version 1.4
> https://www.omg.org/spec/DDS/1.4

<a id="ref-4"></a>[4] ISO/IEC C++ 2003 Language DDS PSM, Version 1.0
> https://www.omg.org/spec/DDS-PSM-Cxx/1.0

<a id="ref-5"></a>[5] Interface Definition Language (IDL), Version 4.2
> https://www.omg.org/spec/IDL/4.2

## 4. 协议需求

实现本协议需要一个支持以下内容的 **OMG® DDS®** 中间件实现：

- 由 [\[3\]](#ref-3) 定义的 DDS 最小 Profile（**Minimum Profile**）
- 由 [\[1\]](#ref-1) 定义的 DDS 线上互操作协议（**DDSI-RTPS**）
- 由 [\[2\]](#ref-2) 定义的 **DDS-XTYPES** 最小编程接口和网络互操作 Profile

## 5. 术语和缩略语定义

### 5.1. 缩略语和缩写

**OMG**
> 对象管理组（**Object Management Group**）

**QoS**
> 服务质量（**Quality of Service**）

**DDSI**
> 数据分发服务互操作性（**Data Distribution Service Interoperability**）

**RTPS**
> 实时发布-订阅（**Real-Time Publish-Subscribe**）

**XTYPES**
> 可扩展类型（**eXtensible Types**）

### 5.2. 术语定义

**Entity**
> 所有其他 DDS 实体的基类。

**DomainParticipant**
> 表示应用在某个通信平面上的参与，该通信平面将运行在同一组物理计算机上的应用彼此隔离。

**Topic**
> 表示要发布和订阅的数据的最基本描述。

**Publisher**
> 提供发布内容的实际分发。

**DataWriter**
> 为应用提供设置给定 **Topic** 下要发布的数据值的功能。

**Subscriber**
> 提供对由其订阅所产生的数据的实际接收。

**DataReader**
> 为应用提供以下功能：(1) 声明其希望接收的数据（即建立订阅）；(2) 访问所附加的 **Subscriber** 接收到的数据。

**QoS Profile**
> 适用于一个或多个 DDS 实体的 **QoS** 策略值的分组。

## 6. 协议规范

### 6.1. 引言

在 AUTOSAR 中，两种不同的服务发现协议由 `<DDSServiceInstanceDiscoveryType>` 配置，并在以下小节中规定：

- **基于 DomainParticipant QoS 的发现协议**：利用 DDS **DomainParticipant** 实体的 **USER_DATA** QoS 策略，为其分配下文第 6.7 节所述的目的专用格式字符串。该方法快速且轻量，因为除 **DomainParticipant** 之外无需创建其他 DDS 实体即可执行服务实例发现。
- **基于 Topic 的发现协议**：采用具有明确定义类型的目的专用 **Topic**，以发布-订阅、基于实例的方式分发服务实例通告，如下文第 6.8 节所述。该协议虽然更消耗资源（通告侧需要创建低至单个 **DataWriter** 的 DDS 实体，发现侧同样需要 **DataReader**），但增强了互操作性，并支持持久化（**persistence**）、路由（**routing**）和耐久性（**durability**）等高级 DDS 特性。

在这些协议的范围内，三种不同的资源标识机制由 `<DDSServiceInstanceResourceIdentifierType>` 配置，用于定义服务接口及其各个实例（「资源」）如何在特定 DDS Domain 中唯一实例化并可寻址：

- **基于 Partition 的机制**：利用 DDS **Publisher** 和 **Subscriber** 实体的 **PARTITION** QoS 策略，将每个服务实例及其消费者隔离到唯一命名的 DDS Partition 中。该机制是基于 DomainParticipant QoS 的发现协议的事实默认选择，同时也可用于基于 Topic 的发现协议。
- **基于 Topic 前缀的机制**：将唯一的服务实例标识符包含在构成该服务接口的所有 DDS **Topic** 名称中。可用于基于 Topic 的发现协议。
- **基于 Instance 的机制**：使用带内（即包含在 AUTOSAR DDS 数据类型中）的唯一服务实例标识符字段来唯一标识不同的服务实例。可用于基于 Topic 的发现协议。

### 6.2. 消息格式

消息格式由 **OMG® DDSI-RTPS** 标准（[\[1\]](#ref-1)）定义。

### 6.3. 消息类型

消息类型由 **OMG® DDSI-RTPS** 标准（[\[1\]](#ref-1)）定义。

### 6.5. 序列（下层）

序列由 **OMG® DDS®** 标准（[\[3\]](#ref-3)）定义。

### 6.6. 错误消息

错误消息由 **OMG® DDSI-RTPS** 标准（[\[1\]](#ref-1)）定义。

### 6.7. 通过 DomainParticipant USER_DATA QoS 策略进行服务发现

#### 6.7.1. 服务实例通告

要通告一个服务实例，必须执行以下操作：

- 为服务实例分配 DDS **DomainParticipant** 实体。
- 将服务接口标识符、服务实例标识符和服务接口契约版本添加到 DDS **DomainParticipant** 的 **USER_DATA** QoS 策略中。

##### 6.7.1.1. 为服务实例分配 DDS DomainParticipant 实体

一个或多个服务实例通过 DDS **DomainParticipant** 实体进入由 `<DDSServiceInstanceDomainID>` 配置的特定 DDS Domain。同一地址空间和 DDS Domain 中的不同服务实例可以共享同一个 DDS **DomainParticipant** 实体，只要它们使用由 `<DDSServiceInstanceQosProfile>` 配置的相同 DDS **QoS Profile**。

在创建新的 DDS **DomainParticipant** 实体之前，应查找当前进程中符合上述配置条件的现有 DDS **DomainParticipant** 实体。如果查找成功，应将找到的 DDS **DomainParticipant** 实体分配给该服务实例<sup>1</sup>；否则，应根据所需配置创建新的 DDS **DomainParticipant** 实体并分配给该服务实例。

在为该服务实例创建或分配了合适的 DDS **DomainParticipant** 实体之后，应创建一个 DDS **Publisher** 实体和一个 DDS **Subscriber** 实体，以容纳与该服务实例关联的所有 DDS **DataWriter** 和 **DataReader** 实体。如果采用基于 Partition 的资源标识机制（见本章引言），则新建的 DDS **Publisher** 和 **Subscriber** 实体的 **PARTITION** QoS 应包含以下 partition 名称：

```
ara.com://services/<svcId>_<svcInId>
```

其中：

- `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
- `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。

> 1 这些规则确保对于给定的 Domain 和 **QoS Profile** 只创建一个 **DomainParticipant**。

DDS **Publisher** 和 **Subscriber** 实体可以在发现和服务实例的不同元素之间复用；因此，在包含它们的 DDS **DomainParticipant** 实体准备释放之前，不应移除它们。

##### 6.7.1.2. 将服务接口标识符、服务实例标识符和服务接口契约版本添加到 DDS DomainParticipant 的 USER_DATA QoS 策略

服务通告应配置与服务实例关联的 DDS **DomainParticipant** 实体的 **USER_DATA** QoS 策略，以使用 [\[1\]](#ref-1) 中定义的 DDS 原生发现机制传播服务接口标识符、服务实例标识符和服务接口契约版本。

**USER_DATA** QoS 策略将用户定义的值插入 DDS **DomainParticipant** 实体的 Participant Announcement 消息中。代理和原生 DDS 应用应使用该信息将某个 DDS **DomainParticipant** 识别为承载一个或多个服务实例的「AUTOSAR DDS DomainParticipant」。

服务接口标识符、服务实例标识符和服务接口契约版本应按照以下模式以字符串格式编码在 **USER_DATA** QoS 策略中：

```
ara.com://services/<svcId>_<svcInId>-<svcMajVersion>.<svcMinVersion> [&<svcId>_<svcInId>-<svcMajVersion>.<svcMinVersion>]*
```

其中：

- `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
- `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。
- `<svcMajVersion>` 是服务接口的 `<DDSInterfaceMajorVersion>` 的字符串化值。
- `<svcMinVersion>` 是服务接口的 `<DDSInterfaceMinorVersion>` 的字符串化值。

由于一个 DDS **DomainParticipant** 实体可以承载一个或多个服务实例（如上述 6.7.1.1 所述），上述语法允许向 **USER_DATA** QoS 策略值追加一个或多个 `<svcId>_<svcInId>-<svcMajVersion>.<svcMinVersion>` 元组：

- 如果 **USER_DATA** QoS 策略值为空，则应将其设置为 `ara.com://services/<svcId>_<svcInId>-<svcMajVersion>.<svcMinVersion>`。
- 否则，如果 **USER_DATA** QoS 值非空，则应在当前值后追加服务接口、实例标识符和契约版本，并以与号（`&`）为前缀（即 `&<svcId>_<svcInId>-<svcMajVersion>.<svcMinVersion>`）。

##### 6.7.1.3. 停止服务实例的通告

当指示停止通告某个服务实例时，应执行以下操作：

- 从承载该不再通告的服务实例的 DDS **DomainParticipant** 实体的 **USER_DATA** QoS 策略中，移除相应的服务接口、服务实例标识符和服务契约版本。
- 释放专为该服务实例 Partition 建立的、特定于该服务实例的 DDS **Publisher** 和 **Subscriber** 实体。

#### 6.7.2. 服务实例发现

当指示发现服务实例时，必须执行以下操作：

- 查找适合执行客户端操作的 DDS **DomainParticipant** 实体。
- 在 DDS **DomainParticipant** 实体中发现远程服务实例。

##### 6.7.2.1. 查找适合执行客户端操作的 DDS DomainParticipant 实体

应为服务实例发现分配一个能够发现其他 DDS **DomainParticipant** 实体并与之通信的 DDS **DomainParticipant** 实体：

- 如果同一地址空间中存在符合已配置 DDS Domain ID（`<DDSServiceInstanceDomainID>`）和 QoS Profile（`<DDSServiceInstanceQosProfile>`）的现有 DDS **DomainParticipant** 实体，则可以复用该实体。
- 否则，应创建新的 DDS **DomainParticipant** 实体。

有关创建/分配 DDS **DomainParticipant** 实体的更多细节，请参见 6.7.1.1。

##### 6.7.2.2. 在 DDS DomainParticipant 实体中发现远程服务实例

在服务实例发现上下文中创建或分配的 DDS **DomainParticipant** 实体负责发现分配给服务实例的远程 **DomainParticipant**（见 6.7.2.1）。

要检索已发现的服务实例列表，应遍历本地 DDS **DomainParticipant** 实体迄今已发现的远程 DDS **DomainParticipant** 实体列表。这应通过调用 DDS **DomainParticipant** 实体用于 **DCPSParticipant** Topic 的内置 DDS **DataReader** 实体上的 `read()` 来完成。**DCPSParticipant** 是 [\[1\]](#ref-1) 中定义的标准 DDS **Topic**，DDS **DomainParticipant** 实体使用它向其他 DDS **DomainParticipant** 实体通告其在网络中的存在。

除其他信息外，**DCPSParticipant** Topic 还传播 DDS **DomainParticipant** 实体的 **USER_DATA** QoS 策略值，提供识别远程 AUTOSAR DDS **DomainParticipant** 实体及其包含的服务实例所需的全部信息。

应根据 6.7.1.2 中描述的模式解析每个远程 DDS **DomainParticipant** 实体的 **USER_DATA** QoS 策略值的内容，查找与所需服务接口标识符、服务实例标识符和服务接口契约版本条件匹配的服务实例条目。

当指示启动持续的服务实例搜索时，必须执行以下操作：

- 查找适合执行客户端操作的 DDS **DomainParticipant** 实体。
- 定义 DDS 内置 DomainParticipant Topic Listener。
- 将 DDS **BuiltinParticipantListener** 绑定到 DDS **DomainParticipant** 实体。

##### 6.7.2.3. 定义 DDS BuiltinParticipantListener

应定义一个 DDS 内置 DomainParticipant Topic Listener，用于在发现远程 DDS **DomainParticipant** 实体时处理通知。该 DDS 内置 DomainParticipant Topic Listener 实现应派生自标准 **DataReaderListener** 类 [\[3\]](#ref-3)，并指定要处理样本的数据类型为 **ParticipantBuiltinTopicData**——即与 **DCPSParticipant** Topic [\[1\]](#ref-1) 样本的内置 DDS **DataReader** 关联的数据类型。

该 DDS 内置 DomainParticipant Topic Listener 应实现以下回调：

- `on_data_available()`，用于在以下情况下发出通知：
  - 根据 6.7.2.2 在 DDS **DomainParticipant** 实体中发现新的服务实例。
  - 根据 6.7.2.2，某个已知服务实例不再被 DDS **DomainParticipant** 实体包含。
- `on_liveliness_changed()`，用于在以下情况下发出通知：
  - 分配给服务实例的 DDS **DomainParticipant** 实体不再存在（即实例状态为 `NOT_ALIVE_DISPOSED` 或 `NOT_ALIVE_NO_WRITERS`）。

##### 6.7.2.4. 将 BuiltinParticipantListener 绑定到 DDS DomainParticipant 实体

要将 DDS 内置 DomainParticipant Topic Listener 绑定到 DDS **DomainParticipant** 实体，应创建新的 DDS 内置 DomainParticipant Topic Listener 对象（见 6.7.2.3）。然后，应使用 `set_listener()` 将新创建的 DDS 内置 DomainParticipant Topic Listener 绑定到该 DDS **DomainParticipant**，并设置 `StatusMask = DATA_AVAILABLE_STATUS | DDS_DATA_AVAILABLE_STATUS`<sup>2</sup>。

当包含它的 DDS **DomainParticipant** 实体根据 6.7.2.5 被销毁时，应解绑该 DDS 内置 DomainParticipant Topic Listener。

当指示停止异步服务实例发现时，必须执行以下操作：

- 从 DDS **DomainParticipant** 实体解绑 DDS 内置 DomainParticipant Topic Listener。

> 2 注意，`set_listener()` 和 **StatusMask** 的语法以 [\[3\]](#ref-3) 中规定的 DDS 平台无关模型（**Platform-Independent Model**）描述。不同的平台特定映射（**Platform-Specific Mapping**），例如 [\[4\]](#ref-4) 中规定的 **DDSCPP-PSM**，会将这些概念映射为更贴近语言习惯的构造。

##### 6.7.2.5. 从 DDS DomainParticipant 实体解绑 BuiltinParticipantListener

当指示从 DDS **DomainParticipant** 实体解绑 DDS 内置 DomainParticipant Topic Listener 时，应调用 `set_listener()` 并设置 `StatusMask = STATUS_MASK_NONE` 以禁用该 DDS 内置 DomainParticipant Topic Listener，然后释放该 DDS 内置 DomainParticipant Topic Listener 对象。

### 6.8. 通过 Topic 进行服务发现

#### 6.8.1. 服务实例通告

要通告一个服务实例，必须执行以下操作：

- 为服务实例分配 DDS **DomainParticipant** 实体。
- 通过 ara.com://services/discovery DDS **Topic** 发布服务接口标识符、服务实例标识符、服务接口契约版本和资源标识符类型。

##### 6.8.1.1. 为服务实例分配 DDS DomainParticipant 实体

一个或多个服务实例通过 DDS **DomainParticipant** 实体进入由 `<DDSServiceInstanceDomainID>` 配置的特定 DDS Domain。同一地址空间和 DDS Domain 中的不同服务实例可以共享同一个 DDS **DomainParticipant** 实体，只要它们使用由 `<DDSServiceInstanceQosProfile>` 配置的相同 DDS **QoS Profile**。

在创建新的 DDS **DomainParticipant** 实体之前，应查找当前进程中符合上述配置条件的现有 DDS **DomainParticipant** 实体。如果查找成功，应将找到的 DDS **DomainParticipant** 实体分配给该服务实例<sup>3</sup>；否则，应根据所需配置创建新的 DDS **DomainParticipant** 实体并分配给该服务实例。

在为该服务实例创建或分配了合适的 DDS **DomainParticipant** 实体之后，应创建一个 DDS **Publisher** 实体和一个 DDS **Subscriber** 实体，以容纳与该服务实例关联的所有 DDS **DataWriter** 和 **DataReader** 实体。如果采用基于 Partition 的资源标识机制（见本章引言），则新建的 DDS **Publisher** 和 **Subscriber** 实体的 **PARTITION** QoS 应包含以下 partition 名称：

```
ara.com://services/<svcId>_<svcInId>
```

其中：

- `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
- `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。

> 3 这些规则确保对于给定的 Domain 和 **QoS Profile** 只创建一个 **DomainParticipant**。

DDS **Publisher** 和 **Subscriber** 实体可以在发现和服务实例的不同元素之间复用；因此，在包含它们的 DDS **DomainParticipant** 实体准备释放之前，不应移除它们。

##### 6.8.1.2. 通过 ara.com://services/discovery DDS Topic 通告服务接口标识符、服务实例标识符、服务接口契约版本和资源标识符类型

服务通告应配置支持通过以下 topic 发布通告消息的 DDS **Topic**、**Publisher** 和 **DataWriter** 对象：

```
ara.com://services/discovery
```

其类型为 **ServiceAnnouncementMessage**，定义如下<sup>4</sup>：

```idl
module dds {
  module ara {
    module com {

      enum ServiceInstanceResourceIdentifierType {
        SERVICE_INSTANCE_RESOURCE_PARTITION,
        SERVICE_INSTANCE_RESOURCE_TOPIC_PREFIX,
        SERVICE_INSTANCE_RESOURCE_INSTANCE_ID
      };

      struct ServiceVersion {
        uint32 major_version;
        uint32 minor_version;
      };

      struct ServiceAnnouncementMessage {
        @key string<256> interface_id;
        @key uint16 instance_id;
        ServiceVersion version;
        ServiceInstanceResourceIdentifierType identifier_type;
      };

    };  // module com
  };  // module ara
};  // module dds
```

其中：

- `interface_id` 是服务接口的 `<DDSServiceInterfaceID>` 值。
- `instance_id` 是服务实例的 `<DDSServiceInstanceID>` 值。
- `version.major_version` 是服务接口的 `<DDSInterfaceMajorVersion>` 值。
- `version.minor_version` 是服务接口的 `<DDSInterfaceMinorVersion>` 值。
- `identifier_type` 是 `<DDSServiceInstanceResourceIdentifierType>` 的值。

为了保证所有服务接口消费者（包括在服务实例通告之后才加入的消费者）都能接收到 **ServiceAnnouncementMessage** 样本，应为 ara.com://services/discovery topic 设置以下 DDS **DataWriter** QoS 策略：

- **RELIABILITY** 设置为 **RELIABLE**
- **HISTORY** 设置为 **KEEP_LAST**，**DEPTH** 设置为 1
- **DURABILITY** 设置为 **TRANSIENT_LOCAL**

一旦 ara.com://services/discovery topic 的 DDS **DataWriter** 正确设置并准备就绪，提供服务的服务实例应：

1. 实例化一个 **ServiceAnnouncementMessage** 样本，用唯一标识该服务实例的适当值更新它，并使用它通过 `register_instance()` 注册一个唯一实例（以 `interface_id` 和 `instance_id` 为键）。
2. 使用上一步返回的 **Instance Handle**，通过 `write()` 发布该样本。
3. 保留该样本和 **Instance Handle** 的副本，以便在服务实例拆除时使用（见 6.8.1.3）。

> 4 DDS 类型通常使用 **OMG IDL** [\[5\]](#ref-5) 定义，它提供了表示数据类型和接口的标准、与语言无关的格式。尽管本规范自始至终使用 IDL 定义数据类型，但并不强制使用 IDL（即，符合规范的实现可以选择手工构造这些类型、从等价的 XML 语法运行代码生成，或运行供应商特定的机制来生成实际的数据类型）。

##### 6.8.1.3. 停止服务实例的通告

当指示停止通告某个服务实例时，应执行以下操作：

- 使用服务实例通告期间保留的样本和 **Instance Handle** 调用 `dispose()`（见 6.8.1.2）。

#### 6.8.2. 服务实例发现

当指示查找远程服务实例时，必须执行以下操作：

- 查找适合执行客户端操作的 DDS **DomainParticipant** 实体。
- 在 DDS **DomainParticipant** 实体中发现远程服务实例。

##### 6.8.2.1. 查找适合执行客户端操作的 DDS DomainParticipant 实体

应为服务实例发现分配一个能够发现其他 DDS **DomainParticipant** 实体并与之通信的 DDS **DomainParticipant** 实体：

- 如果同一地址空间中存在符合已配置 DDS Domain ID（`<DDSServiceInstanceDomainID>`）和 QoS Profile（`<DDSServiceInstanceQosProfile>`）的现有 DDS **DomainParticipant** 实体，则可以复用该实体。
- 否则，应创建新的 DDS **DomainParticipant** 实体。

有关创建/分配 DDS **DomainParticipant** 实体的更多细节，请参见 6.8.1.1。

##### 6.8.2.2. 通过 ara.com://services/discovery topic 发现远程服务实例

在服务实例发现上下文中创建或分配的 DDS **DomainParticipant**、**Subscriber** 和 **DataReader** 实体负责发现分配给服务实例的远程 DDS **DomainParticipant**（见 6.8.2.1）。

要检索可用服务实例列表，应接收并处理来自 ara.com://services/discovery topic 的入站 **ServiceAnnouncementMessage** 样本。这应通过调用与 6.8.1.2 定义的 DDS **Topic** 和 QoS 策略匹配的 DDS **DataReader** 实体上的 `read()` 来完成。

应根据 6.8.1.2 中描述的模式解析 **ServiceAnnouncementMessage** 样本的内容，查找与所需服务接口标识符、服务实例标识符和服务接口契约版本条件匹配的服务实例条目。

当指示启动持续的服务实例搜索时，必须执行以下操作：

- 查找适合执行客户端操作的 DDS **DomainParticipant** 实体。
- 创建 DDS **Topic** 实体，并通过 **Listener** 和 **WaitSet** 等 DDS 异步操作特性监视 ara.com://services/discovery topic。

##### 6.8.2.3. 停止在 DDS DomainParticipant 实体中异步发现服务实例

当指示停止异步服务实例发现时，应停止通过 ara.com://services/discovery topic 监视 **ServiceAnnouncementMessage** 样本的到达。

## 7. 配置参数

本章列出 DDS 服务发现协议使用的所有参数。

### 7.1. 服务发现

表7.1：映射表——DDS 协议参数（**Mapping Table - DDS Protocol Parameters**）

| DDS 协议参数 | 说明 | AP 配置 | CP 配置 |
| --- | --- | --- | --- |
| `<DDSServiceInterfaceID>` | DDS 服务接口的 ID | DdsServiceInterfaceDeployment.serviceInterfaceId | - |
| `<DDSServiceInstanceID>` | DDS 服务实例的 ID | DdsProvidedServiceInstance.serviceInstanceId 和 DdsRequiredServiceInstance.requiredServiceInstanceId | - |
| `<DDSServiceInstanceDomainID>` | DDS 服务实例运行所在的 DDS Domain 的 ID | DdsProvidedServiceInstance.domainId 和 DdsRequiredServiceInstance.domainId | - |
| `<DDSInterfaceMajorVersion>` | DDS 服务接口的主版本 | ServiceInterface.majorVersion | - |
| `<DDSInterfaceMinorVersion>` | DDS 服务接口的次版本 | ServiceInterface.minorVersion | - |
| `<DDSServiceInstanceQosProfile>` | 特定 DDS 服务实例内所有方法与字段方法的 QoS Profile | DdsRequiredServiceInstance.qosProfile | - |
| `<DDSServiceInstanceDiscoveryType>` | DDS 服务实例的发现机制 | DdsProvidedServiceInstance.discoveryType 和 DdsRequiredServiceInstance.discoveryType | - |
| `<DDSServiceInstanceRessourceIdentifierType>` | DDS 服务实例的资源标识方案 | DdsProvidedServiceInstance.resourceIdentifierType | - |

## A. AUTOSAR 可追溯项变更历史

请注意，本章中的列表还包含在后续版本中已从规范中移除的可追溯项。这些项不会在文档中显示为超链接。

由于本批次决议整体省略需求项 ID，本附录源文档中的纯 ID 枚举列表以数量形式呈现。

### A.1. 本文档依据 AUTOSAR 版本 R25-11 的可追溯项变更历史

#### A.1.1. R25-11 中新增的规范项

无。

#### A.1.2. R25-11 中变更的规范项

无。

#### A.1.3. R25-11 中删除的规范项

无。

### A.2. 本文档依据 AUTOSAR 版本 R24-11 的可追溯项变更历史

#### A.2.1. R24-11 中新增的规范项

新增 14 项。

#### A.2.2. R24-11 中变更的规范项

无。

#### A.2.3. R24-11 中删除的规范项

无。

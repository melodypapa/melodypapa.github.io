---
title: "DDS Service Communication Protocol Specification（DDS 服务通信协议规范）"
spec: AUTOSAR_FO_PRS_DDSCommunicationProtocol
release: R25-11
---

<!-- 源文档 AUTOSAR_FO_PRS_DDSCommunicationProtocol（R25-11），协议规范（PRS），不受 Type A 七章骨架约束；章节结构镜像源文档自身编号（1–8 + 附录）。源第 4.1 章「Requirements Traceability」为纯 ID 追溯表，按 2026-11-03 Foundation 批次决议省略（第 4 章引言保留，故后续章号不变）；协议项 ID 标记、Status/Upstream requirements 元数据、草稿标志与 ⌈ ⌋ 定界符整体省略，协议项以编号子标题 + 段落形式呈现，标题仅翻译。整节内容仅为占位的 1.2.2「Limitations」、1.3.3「Dependencies to the Application Layer」、3.2「Related specification」、6.4「Services / Commands」、第 8 章「Protocol usage and guidelines」与附录 A「Appendix」按 2026-10-28 占位节决议省略。源附录 B 译为「A. AUTOSAR 可追溯项变更历史」，纯 ID 枚举列表以数量形式呈现。本文档无内容插图（源图均为封面、分隔与页面装饰），不嵌入图片。源表 2.1、5.1、5.2、7.1 以 GFM 呈现；表 7.1 的 PDF 断词伪影已还原为完整标识符。源第 6.11 节「Serialization of Payload」的协议项 00500 无源编号子节，以无编号标题呈现，其余协议项以「章.节.序号」编号子标题呈现，源 6.11.1–6.11.7 子节编号保持不变。 -->

## 1. 简介和概述

本协议规范详细说明基于 **OMG® DDS®** 的 AUTOSAR 面向服务通信协议的数据类型、QoS 策略、序列与语义。

AUTOSAR 平台采用包括面向服务的架构（**Service-Oriented Architecture**，**SOA**）在内的通信范式。在 **SOA** 系统中，应用将内聚地组合各类元素（**Element**）的服务接口（**Service Interface**）作为服务实例（**Service Instance**）提供、需要或两者兼有。

在此背景下，可通过 **Classic Platform** 的 Dds 基础软件模块和 **Adaptive Platform** 的 DDS 网络绑定所启用的 **OMG® DDS®**，在提供服务实例（提供方）与需要服务实例（消费方）的应用之间实现面向服务通信。

### 1.1. 协议目的和目标

本协议定义如何使用 **OMG® DDS®** 中间件标准，在提供服务实例（提供方）与需要服务实例（消费方）的应用之间实现面向服务通信。

### 1.2. 协议的适用性

本协议适用于以下环境中的 DDS 面向服务通信：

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
| UC_001 | 提供基于事件的通信 | 某个应用向网络中的其他应用提供某个服务接口的事件（**Event**），并发布该事件的样本。 |
| UC_002 | 要求基于事件的通信 | 某个应用订阅并接收某个服务接口的事件样本，该事件可能由网络中的其他应用提供。 |
| UC_003 | 提供基于触发器的通信 | 某个应用向网络中的其他应用提供某个服务接口的触发器（**Trigger**），并发布该触发器的样本。 |
| UC_004 | 要求基于触发器的通信 | 某个应用订阅并接收某个服务接口的触发器样本，该触发器可能由网络中的其他应用提供。 |
| UC_005 | 提供基于方法的通信 | 某个应用通过发布/接收某个服务接口的方法（**Method**）样本，向网络中的其他应用提供该方法。 |
| UC_006 | 要求基于方法的通信 | 某个应用通过发布/接收某个服务接口的方法样本，调用该方法，该方法可能由网络中的其他应用提供。 |
| UC_007 | 提供基于字段的通信 | 某个应用通过发布/接收某个服务接口的字段（**Field**）样本，向网络中的其他应用提供该字段。 |
| UC_008 | 要求基于字段的通信 | 某个应用通过发布/接收某个服务接口的字段样本，调用/订阅该字段，该字段可能由网络中的其他应用提供。 |

## 3. 相关文档

### 3.1. 输入文件和相关标准与规范

<a id="ref-1"></a>[1] DDS Interoperability Wire Protocol, Version 2.2
> https://www.omg.org/spec/DDSI-RTPS/2.2

<a id="ref-2"></a>[2] Extensible and Dynamic Topic Types for DDS, Version 1.2
> https://www.omg.org/spec/DDS-XTypes/1.2

<a id="ref-3"></a>[3] Data Distribution Service (DDS), Version 1.4
> https://www.omg.org/spec/DDS/1.4

<a id="ref-4"></a>[4] RPC over DDS, Version 1.0
> https://www.omg.org/spec/DDS-RPC/1.0

<a id="ref-5"></a>[5] Interface Definition Language (IDL), Version 4.2
> https://www.omg.org/spec/IDL/4.2

<a id="ref-6"></a>[6] E2E Protocol Specification（AUTOSAR_FO_PRS_E2EProtocol）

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

在服务发现协议（**Service-Oriented Discovery protocol**）的范围内，可配置三种不同的资源标识机制，用于定义服务接口及其各个实例（「资源」）如何在特定 DDS Domain 中唯一实例化并可寻址：

- **基于 Partition 的机制**：利用 DDS **Publisher** 和 **Subscriber** 实体的 **PARTITION** QoS 策略，将每个服务实例及其消费者隔离到唯一命名的 DDS Partition 中。该机制是基于 DDS **DomainParticipant** QoS 的发现协议的事实默认选择，同时也可用于基于 DDS **Topic** 的发现协议。
- **基于 DDS Topic 前缀的机制**：将唯一的服务实例标识符包含在构成该服务接口的所有 DDS **Topic** 名称中。可用于基于 DDS **Topic** 的发现协议。
- **基于 Instance 的机制**：使用带内（即包含在 AUTOSAR DDS 数据类型中）的唯一服务实例标识符字段（**Field**）来唯一标识不同的服务实例。可用于基于 DDS **Topic** 的发现协议。

如后续协议规范项所示，资源标识机制的选择会影响不同服务实例如何通过 DDS 传递事件、触发器、方法和字段等元素。

### 6.2. 消息格式

消息格式由 **OMG® DDSI-RTPS** 标准（[\[1\]](#ref-1)）定义。

### 6.3. 消息类型

消息类型由 **OMG® DDSI-RTPS** 标准（[\[1\]](#ref-1)）定义。

### 6.5. 序列（下层）

序列由 **OMG® DDS®** 标准（[\[3\]](#ref-3)）定义。

### 6.6. 错误消息

错误消息由 **OMG® DDSI-RTPS** 标准（[\[1\]](#ref-1)）定义。

### 6.7. 处理事件

#### 6.7.1. 将事件映射到 DDS Topic

服务接口的每个事件均应映射到一个 DDS **Topic**。该 DDS **Topic** 应按如下方式配置：

- DDS **Topic** 名称应按以下规则推导：
  - 如果服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION` 或 `SERVICE_INSTANCE_RESOURCE_INSTANCE_ID`，则 DDS **Topic** 名称应设置为 `ara.com://services/<svcId>/<svcMajVersion>.<svcMinVersion>/<eventTopicName>`。
  - 此外，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，则该 DDS **Topic** 的样本应通过 DDS **DataWriter** 和 **DataReader** 发送和接收，且它们各自的父 DDS **Publisher** 和 **Subscriber** 对象应在 **PARTITION** QoS 策略中包含以下 partition：`ara.com://services/<svcId>/<svcInId>`。
  - 最后，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_TOPIC_PREFIX`，则 topic 名称应设置为 `ara.com://services/<svcId>/<svcInId>/<eventTopicName>`。
  - 其中：
    - `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
    - `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。
    - `<svcMajVersion>` 是服务接口的 `<DDSInterfaceMajorVersion>` 的字符串化值。
    - `<svcMinVersion>` 是服务接口的 `<DDSInterfaceMinorVersion>` 的字符串化值。
    - `<eventTopicName>` 是服务接口事件的 `<DDSEventTopicName>` 值。
- DDS **Topic** 的 Topic 数据类型应按 [6.7.2](#672-dds-topic-数据类型定义) 中的规定定义，并应以等效的数据类型名称注册。

#### 6.7.2. DDS Topic 数据类型定义

表示事件的 DDS **Topic** 的数据类型应按以下 IDL 定义构造：

```c
struct <EventTypeName>EventType {
  @key uint16 instance_id;
  <EventTypeName> data;
};
```

其中：

- `<EventTypeName>` 是与该事件关联的实现数据类型所定义的符号。
- `instance_id` 是该类型的 `@key` 成员，用于将具有相同 `instance_id` 的所有样本标识为同一 DDS **Topic** 实例的样本。
- `data` 是事件的实际值，应按 DDS 序列化规则构造和编码。当引用比取值带来实现优势时，可选地允许 `@external` 注解。

#### 6.7.3. 发送事件样本

当指示发送事件样本时，应按 [6.7.2](#672-dds-topic-数据类型定义) 构造等效 DDS **Topic** 数据类型的新样本。

- 实例 ID 字段（`instance_id`）应设置为 `<DDSServiceInstanceID>` 的值。
- 数据字段（`data`）应设置为要发送的数据。

然后，该样本应作为参数传给与该事件关联的 DDS **DataWriter** 的 `write()` 函数，该函数应按序列化规则序列化该样本，并通过 DDS 发布。

DDS 序列化规则在第 [6.11](#611-载荷序列化) 节中定义。

#### 6.7.4. 订阅事件

当指示以给定的缓存大小订阅某个事件时，应使用 DDS **Subscriber** 创建 DDS **DataReader**（见 6.7.5），并遵循 `[FO_PRS_DDSSD_00101]`、`[FO_PRS_DDSSD_00105]`、`[FO_PRS_DDSSD_00201]` 和 `[FO_PRS_DDSSD_00205]`。

#### 6.7.5. 为事件订阅创建 DDS DataReader

应为与服务接口事件关联的 DDS **Topic**（见 6.7.1）创建 DDS **DataReader**。如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保代理仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00105]` 或 `[FO_PRS_DDSSD_00205]` 中创建的 DDS **Subscriber** 来创建该 DDS **DataReader**。

DDS **DataReader** 应按如下方式配置：

- `DataReaderQos`：定义要用于该 DDS **DataReader** 的 DDS QoS Profile，取自 `<DDSServiceInstanceEventQosProfile>`。要配置 **DataReader** 的缓存大小，应按如下方式覆盖 **DataReader** 的 **HISTORY** QoS 值：
  - `history.kind = KEEP_LAST_HISTORY_QOS`
  - `history.depth = <cache size value>`
- `Listener`：按 [6.7.6](#676-为已订阅的事件定义-dds-datareader-listener) 创建的 DDS **DataReader** Listener。
- `StatusMask`：应设置为 `STATUS_MASK_NONE`。

#### 6.7.6. 为已订阅的事件定义 DDS DataReader Listener

应创建一个 DDS **DataReader** Listener 实例，能够在收到新样本和/或事件订阅的匹配状态发生变化时处理通知。该对象应处理 [6.7.2](#672-dds-topic-数据类型定义) 中规定的 DDS **Topic** 数据类型的样本。

DDS **DataReader** Listener 应按指定说明提供以下回调：

- `on_data_available()` 回调：当 DDS **DataReader** 缓存中出现有效样本时，将收到的事件样本分发给上层处理器。
- `on_subscription_matched()` 回调：将订阅状态转发给上层处理器。

#### 6.7.7. 取消订阅事件

当指示取消订阅某个服务事件时，应删除与该事件关联的 DDS **DataReader**。

#### 6.7.8. 获取事件的订阅状态

当指示提供订阅状态时，应检查与该事件订阅关联的 DDS **DataReader** 是否存在（见 6.7.4）：

- 如果该 DDS **DataReader** 存在，应调用其 `get_subscription_matched_status()` 函数，然后：
  - 如果所得 `SubscriptionMatchedStatus` 的 `total_count` 属性大于零，则订阅状态应确定为已订阅。
  - 否则，订阅状态应确定为待定。
- 否则，如果该 DDS **DataReader** 不存在，则订阅状态应确定为未订阅。

#### 6.7.9. 从事件检索新数据样本

当指示检索新的事件数据样本时，应对与该事件关联的 DDS **DataReader** 执行 `take()` 操作。

#### 6.7.10. 请求事件的空闲样本槽数量

当指示提供空闲样本槽数量时，应返回 DDS **DataReader** 缓存中的空闲样本槽数量。

#### 6.7.11. 注册事件接收处理器

当指示注册事件接收处理器时，应执行以下操作：

- 使用 `get_listener()` 函数获取对 DDS **DataReader** 的 **Listener** 的引用（见 6.7.6）。
- 将 **Listener** 的 `on_data_available` 回调设置为新的事件接收处理器。
- 通过调用 `set_listener()` 并将 `listener` 设置为新的 **Listener** 对象，更新 DDS **DataReader** 的 **Listener**。
- 按如下方式设置 `StatusMask`：
  - 如果 `StatusMask` 的原值为 `STATUS_MASK_NONE` 或 `DATA_AVAILABLE_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS`。
  - 如果 `StatusMask` 的原值为 `SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`。

#### 6.7.12. 注销事件接收处理器

当指示注销事件接收处理器时，应执行以下操作：

- 使用 `get_listener()` 函数获取对 DDS **DataReader** 的 **Listener** 的引用（见 6.7.6）。
- 将 **Listener** 的 `on_data_available` 回调设置为 `NULL`。
- 通过调用 `set_listener()` 并将 `listener` 设置为新的 **Listener** 对象，更新 DDS **DataReader** 的 listener。
- 按如下方式设置 `StatusMask`：
  - 如果 `StatusMask` 的原值为 `STATUS_MASK_NONE` 或 `DATA_AVAILABLE_STATUS`，则将其设置为 `STATUS_MASK_NONE`。
  - 如果 `StatusMask` 的原值为 `SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `SUBSCRIPTION_MATCHED_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `SUBSCRIPTION_MATCHED_STATUS`。

#### 6.7.13. 注册事件订阅状态变更处理器

当指示注册事件订阅状态变更处理器时，应执行以下操作：

- 使用 `get_listener()` 函数获取对 DDS **DataReader** 的 **Listener** 的引用（见 6.7.6）。
- 将 **Listener** 的 `set_subscription_state_change_handler` 回调设置为新的事件接收处理器。
- 通过调用 `set_listener()` 并将 `listener` 设置为新的 **Listener** 对象，更新 DDS **DataReader** 的 listener。
- 按如下方式设置 `StatusMask`：
  - 如果 `StatusMask` 的原值为 `STATUS_MASK_NONE` 或 `SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `SUBSCRIPTION_MATCHED_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`。

#### 6.7.14. 注销事件订阅状态变更处理器

当指示注销事件订阅状态变更处理器时，应执行以下操作：

- 使用 `get_listener()` 函数获取对 DDS **DataReader** 的 **Listener** 的引用（见 6.7.6）。
- 将 **Listener** 的 `set_subscription_state_change_handler` 回调设置为 `NULL`。
- 通过调用 `set_listener()` 并将 `listener` 设置为新的 **Listener** 对象，更新 DDS **DataReader** 的 listener。
- 按如下方式设置 `StatusMask`：
  - 如果 `StatusMask` 的原值为 `STATUS_MASK_NONE` 或 `SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `STATUS_MASK_NONE`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS`。

### 6.8. 处理触发器

#### 6.8.1. 将触发器映射到 DDS Topic

服务接口的每个触发器均应映射到一个 DDS **Topic**。该 DDS **Topic** 应按如下方式配置：

- DDS **Topic** 名称应按以下规则推导：
  - 如果服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION` 或 `SERVICE_INSTANCE_RESOURCE_INSTANCE_ID`，则 DDS **Topic** 名称应设置为 `ara.com://services/<svcId>/<svcMajVersion>.<svcMinVersion>/<triggerTopicName>`。
  - 此外，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，则该 DDS **Topic** 的样本应通过 DDS **DataWriter** 和 **DataReader** 发送和接收，且它们各自的父 DDS **Publisher** 和 **Subscriber** 对象应在 **PARTITION** QoS 策略中包含以下 partition：`ara.com://services/<svcId>/<svcInId>`。
  - 最后，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_TOPIC_PREFIX`，则 topic 名称应设置为 `ara.com://services/<svcId>/<svcInId>/<triggerTopicName>`。
  - 其中：
    - `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
    - `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。
    - `<svcMajVersion>` 是服务接口的 `<DDSInterfaceMajorVersion>` 的字符串化值。
    - `<svcMinVersion>` 是服务接口的 `<DDSInterfaceMinorVersion>` 的字符串化值。
    - `<triggerTopicName>` 是服务接口事件的 `<DDSTriggerTopicName>` 值。
- DDS **Topic** 的数据类型应按 [6.8.2](#682-dds-topic-数据类型定义) 中的规定定义，并应以等效的数据类型名称注册。

#### 6.8.2. DDS Topic 数据类型定义

表示触发器的 DDS **Topic** 的数据类型应按以下 IDL 定义构造：

```c
struct TriggerType {
  @key uint16 instanceIdentifier;
};
```

其中：

`instance_id` 是该类型的 `@key` 成员，用于将具有相同 `instance_id` 的所有样本标识为同一 DDS **Topic** 实例的样本。

#### 6.8.3. 发送触发器样本

当指示发送触发器样本时，应按 [6.8.2](#682-dds-topic-数据类型定义) 构造等效 DDS **Topic** 数据类型的新样本。

然后，该样本应作为参数传给与该触发器关联的 DDS **DataWriter** 的 `write()` 函数，该函数应通过 DDS 发布该样本。

#### 6.8.4. 订阅触发器

当指示订阅某个触发器时，应使用 DDS **Subscriber** 创建 DDS **DataReader**（见 6.8.5），并遵循 `[FO_PRS_DDSSD_00101]`、`[FO_PRS_DDSSD_00105]`、`[FO_PRS_DDSSD_00201]` 和 `[FO_PRS_DDSSD_00205]`。

#### 6.8.5. 为触发器订阅创建 DDS DataReader

应为与服务接口触发器关联的 DDS **Topic**（见 6.8.1）创建 DDS **DataReader**。如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保代理仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00105]` 或 `[FO_PRS_DDSSD_00205]` 中创建的 DDS **Subscriber** 来创建该 DDS **DataReader**。

DDS **DataReader** 应按如下方式配置：

- `DataReaderQos`：定义要用于该 DDS **DataReader** 的 DDS QoS Profile，取自 `<DDSServiceInstanceTriggerQosProfile>`。
- `Listener`：按 [6.8.6](#686-为已订阅的触发器定义-dds-datareader-listener) 创建的 DDS **DataReader** Listener 实例。
- `StatusMask`：应设置为 `STATUS_MASK_NONE`。

#### 6.8.6. 为已订阅的触发器定义 DDS DataReader Listener

应创建一个 DDS **DataReader** Listener 对象，能够在收到新样本和/或触发器订阅的匹配状态发生变化时处理通知。该对象应处理 [6.8.2](#682-dds-topic-数据类型定义) 中规定的 DDS **Topic** 数据类型的样本。

DDS **DataReader** Listener 应按指定说明提供以下回调：

- `on_data_available()` 回调：当 DDS **DataReader** 缓存中出现有效样本时，将收到的触发器样本分发给上层处理器。
- `on_subscription_matched()` 回调：将订阅状态转发给上层处理器。

#### 6.8.7. 取消订阅触发器

当指示取消订阅某个服务触发器时，应删除与该触发器关联的 DDS **DataReader**。

#### 6.8.8. 获取触发器的订阅状态

当指示提供订阅状态时，应检查与该触发器订阅关联的 DDS **DataReader** 是否存在（见 6.8.5）：

- 如果该 DDS **DataReader** 存在，应调用其 `get_subscription_matched_status()` 函数，然后：
  - 如果所得 `SubscriptionMatchedStatus` 的 `total_count` 属性大于零，则订阅状态应确定为已订阅。
  - 否则，订阅状态应确定为待定。
- 否则，如果该 DDS **DataReader** 不存在，则订阅状态应确定为未订阅。

#### 6.8.9. 从触发器检索新通知

当指示检索新的触发器通知时，应对与该触发器关联的 DDS **DataReader** 执行 `take()` 操作，记录总数并丢弃样本本身。

#### 6.8.10. 注册触发器接收处理器

当指示注册触发器接收处理器时，应执行以下操作：

- 使用 `get_listener()` 函数获取对 DDS **DataReader** 的 **Listener** 的引用（见 6.8.5）。
- 将 **Listener** 的 `on_data_available` 回调设置为新的触发器接收处理器。
- 通过调用 `set_listener()` 并将 `listener` 设置为新的 **Listener** 对象，更新 DDS **DataReader** 的 **Listener**。
- 按如下方式设置 `StatusMask`：
  - 如果 `StatusMask` 的原值为 `STATUS_MASK_NONE` 或 `DATA_AVAILABLE_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS`。
  - 如果 `StatusMask` 的原值为 `SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`。

#### 6.8.11. 注销触发器接收处理器

当指示注销触发器接收处理器时，应执行以下操作：

- 使用 `get_listener()` 函数获取对 DDS **DataReader** 的 **Listener** 的引用（见 6.8.5）。
- 将 **Listener** 的 `on_data_available` 回调设置为 `NULL`。
- 通过调用 `set_listener()` 并将 `listener` 设置为新的 **Listener** 对象，更新 DDS **DataReader** 的 listener。
- 按如下方式设置 `StatusMask`：
  - 如果 `StatusMask` 的原值为 `STATUS_MASK_NONE` 或 `DATA_AVAILABLE_STATUS`，则将其设置为 `STATUS_MASK_NONE`。
  - 如果 `StatusMask` 的原值为 `SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `SUBSCRIPTION_MATCHED_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `SUBSCRIPTION_MATCHED_STATUS`。

#### 6.8.12. 注册触发器订阅状态变更处理器

当指示注册触发器订阅状态变更处理器时，应执行以下操作：

- 使用 `get_listener()` 函数获取对 DDS **DataReader** 的 **Listener** 的引用（见 6.8.5）。
- 将 **Listener** 的 `set_subscription_state_change_handler` 回调设置为新的触发器接收处理器。
- 通过调用 `set_listener()` 并将 `listener` 设置为新的 **Listener** 对象，更新 DDS **DataReader** 的 listener。
- 按如下方式设置 `StatusMask`：
  - 如果 `StatusMask` 的原值为 `STATUS_MASK_NONE` 或 `SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `SUBSCRIPTION_MATCHED_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`。

#### 6.8.13. 注销触发器订阅状态变更处理器

当指示注销触发器订阅状态变更处理器时，应执行以下操作：

- 使用 `get_listener()` 函数获取对 DDS **DataReader** 的 **Listener** 的引用（见 6.8.5）。
- 将 **Listener** 的 `set_subscription_state_change_handler` 回调设置为 `NULL`。
- 通过调用 `set_listener()` 并将 `listener` 设置为新的 **Listener** 对象，更新 DDS **DataReader** 的 listener。
- 按如下方式设置 `StatusMask`：
  - 如果 `StatusMask` 的原值为 `STATUS_MASK_NONE` 或 `SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `STATUS_MASK_NONE`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS`。
  - 如果 `StatusMask` 的原值为 `DATA_AVAILABLE_STATUS | SUBSCRIPTION_MATCHED_STATUS`，则将其设置为 `DATA_AVAILABLE_STATUS`。

### 6.9. 处理方法调用

RPC over DDS 规范（**DDS-RPC**）[\[4\]](#ref-4) 引入了 DDS 服务（**DDS Service**）的概念。这些服务提供了定义和实现方法所需的机制，DDS「客户端」应用可使用 DDS 数据中心发布-订阅中间件 [\[3\]](#ref-3) 的构建块远程调用这些方法。本节通过定义 ara::com 服务方法与 DDS 服务方法之间的适当映射，规定如何通过 DDS 处理面向服务的方法调用。

#### 6.9.1. 将方法映射到 DDS Topic

包含一个或多个方法的每个服务接口都应具有一组关联的 DDS **Topic**，使服务实例能够提供这些方法，并使客户端应用能够调用它们。

DDS **Topic** 应按照 RPC over DDS 规范 [\[4\]](#ref-4) 的 Basic Service Mapping Profile 构造，该 Profile 为每个 DDS 服务分配两个 DDS **Topic**：一个请求 DDS **Topic** 和一个应答 **Topic**。因此，包含一个或多个方法的每个服务接口都应触发创建两个等效的 DDS **Topic**。

等效的 DDS 请求 **Topic** 应按如下方式配置：

- 请求 DDS **Topic** 名称应从 Manifest 按以下规则推导：
  - 如果服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION` 或 `SERVICE_INSTANCE_RESOURCE_INSTANCE_ID`，则 DDS **Topic** 名称应设置为 `ara.com://services/<svcId>/<svcMajVersion>.<svcMinVersion>/<methodRequestTopicName>`。
  - 此外，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，则该 DDS **Topic** 的样本应通过 DDS **DataWriter** 和 **DataReader** 发送和接收，且它们各自的父 DDS **Publisher** 和 **Subscriber** 对象应在 **PARTITION** QoS 策略中包含以下 partition：`ara.com://services/<svcId>/<svcInId>`。
  - 最后，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_TOPIC_PREFIX`，则 topic 名称应设置为 `ara.com://services/<svcId>/<svcInId>/<methodRequestTopicName>`。
  - 其中：
    - `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
    - `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。
    - `<svcMajVersion>` 是服务接口的 `<DDSInterfaceMajorVersion>` 的字符串化值。
    - `<svcMinVersion>` 是服务接口的 `<DDSInterfaceMinorVersion>` 的字符串化值。
    - `<methodRequestTopicName>` 是服务接口事件的 `<DDSMethodRequestTopicName>` 值。
- 请求 DDS **Topic** 的数据类型应按 [6.9.2](#692-将方法映射到-dds-topic-请求数据类型定义) 中的规定定义，并应以等效数据类型的名称注册。

等效的 DDS 应答 **Topic** 应按如下方式配置：

- 应答 DDS **Topic** 名称应从 Manifest 按以下规则推导：
  - 如果服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION` 或 `SERVICE_INSTANCE_RESOURCE_INSTANCE_ID`，则 DDS **Topic** 名称应设置为 `ara.com://services/<svcId>/<svcMajVersion>.<svcMinVersion>/<methodReplyTopicName>`。
  - 此外，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，则该 DDS **Topic** 的样本应通过 DDS **DataWriter** 和 DDS **DataReader** 发送和接收，且它们各自的父 DDS **Publisher** 和 **Subscriber** 对象应在 **PARTITION** QoS 策略中包含以下 partition：`ara.com://services/<svcId>/<svcInId>`。
  - 最后，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_TOPIC_PREFIX`，则 topic 名称应设置为 `ara.com://services/<svcId>/<svcInId>/<methodReplyTopicName>`。
  - 其中：
    - `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
    - `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。
    - `<svcMajVersion>` 是服务接口的 `<DDSInterfaceMajorVersion>` 的字符串化值。
    - `<svcMinVersion>` 是服务接口的 `<DDSInterfaceMinorVersion>` 的字符串化值。
    - `<methodReplyTopicName>` 是服务接口事件的 `<DDSMethodReplyTopicName>` 值。
- 应答 DDS **Topic** 的数据类型应按 [6.9.3](#693-将方法映射到-dds-topic-应答数据类型定义) 中的规定定义，并应以等效数据类型的名称注册。

#### 6.9.2. 将方法映射到 DDS Topic 请求数据类型定义

如 [\[4\]](#ref-4) 第 7.5.1.1.6 节所规定，请求 DDS **Topic** 数据类型是一个结构，由带元数据的 **Request Header** 和带数据的 **Call Structure** 组成。请求 DDS **Topic** 数据类型的 IDL 定义如下：

```c
struct <svcId>Method_Request {
  dds::rpc::RequestHeader header;
  <ServiceInterafaceID>Method_Call data;
};
```

其中：

`<svcId>` 是 `<DDSServiceInterfaceID>` 的值。

`dds::rpc::RequestHeader` 是 [\[4\]](#ref-4) 第 7.5.1.1.1 节定义的标准 **Request Header**。

`<svcId>Method_Call` 是根据 [\[4\]](#ref-4) 第 7.5.1.1.6 节规定的规则，保存相应方法输入参数值的联合体。

`dds::rpc::RequestHeader` 应按 [\[4\]](#ref-4) 第 7.5.1.1.1 节的规定构造。在此基础上，`instanceName`（**RequestHeader** 结构的一个成员，指定 DDS 服务实例名称）应设置为提供这些方法的服务实例的 `<DDSServiceInstanceID>` 值的字符串表示。

`<svcId>Method_Call` 应按 [\[4\]](#ref-4) 第 7.5.1.1.6 节的规定构造：

- 联合体的名称应为 `<svcId>Method_Call`。
- 联合体的判别式应为 32 位有符号整数。
- 对于不支持和未知的操作，联合体应具有类型为 `dds::rpc::UnknownOperation`（定义于 [\[4\]](#ref-4) 第 7.5.1.1.1 节）的默认分支。
- 对于服务接口中定义的每个方法，联合体应具有一个 case 标签，其中：
  - case 标签的整数值应为 `<DDSServiceInterfaceMethodName>` 的字符串表示的 32 位哈希。DDS 服务通信协议实现应按 [\[4\]](#ref-4) 第 7.5.1.1.2 节的规定计算该哈希。服务接口在 OMG IDL [\[5\]](#ref-5) 中的表示应定义 32 位有符号整数常量（即 `const int32 <svcId>Method_<methodName>_Hash;`，其中 `<methodName>` 为 `<DDSServiceInterfaceMethodName>`），以简化联合体 case 的表示（见下文）。
  - case 标签的成员名称应为 `<DDSServiceInterfaceMethodName>` 的值。
  - 每个 case 标签的类型应为 `<svcId>Method_<methodName>_In`，其应按 [\[4\]](#ref-4) 第 7.5.1.1.4 节的规定构造（见下文）。

`<svcId>Method_Call` 的 IDL 定义如下：

```c
union <svcId>Method_Call switch(int32) {
  default:
    dds::rpc::UnknownOperation unknownOp;
  case <svcId>Method_<method0Name>_Hash:
    <svcId>Method_<method0Name>_In <method0Name>;
  case <svcId>Method_<method1Name>_Hash:
    <svcId>Method_<method1Name>_In <method1Name>;
  // ...
  case <svcId>Method_<methodNName>_Hash:
    <svcId>Method_<methodNName>_In <methodNName>;
};
```

如 [\[4\]](#ref-4) 第 7.5.1.1.4 节所定义，`<svcId>Method_<methodName>_In` 结构应包含该方法的所有输入和输入/输出参数作为成员。

`<svcId>Method_<methodName>_In` 的 IDL 表示如下：

```c
struct <svcId>Method_<methodName>_In {
  <ArgumentDataPrototype[0]>;
  <ArgumentDataPrototype[1]>;
  // ...
  <ArgumentDataPrototype[n]>;
};
```

根据 [\[4\]](#ref-4)，对于没有输入参数的方法，应生成一个包含名为 `dummy`、类型为 `dds::rpc::UnusedMember`（见 [\[4\]](#ref-4) 第 7.5.1.1.1 节）的单一成员的 `<svcId>Method_<methodName>_In` 结构。

生成的请求 DDS **Topic** 数据类型应按 DDS 序列化规则编码。联合体（如 `<svcId>Method_Call` 联合体）应按 [\[2\]](#ref-2) 第 7.4.3.5 节的规定序列化。

#### 6.9.3. 将方法映射到 DDS Topic 应答数据类型定义

如 [\[4\]](#ref-4) 第 7.5.1.1.7 节所规定，应答 DDS **Topic** 数据类型是一个结构，由带元数据的 **Reply Header** 和带数据的 **Return Structure** 组成。应答 DDS **Topic** 数据类型的 IDL 定义如下：

```c
struct <svcId>Method_Reply {
  dds::rpc::ReplyHeader header;
  <svcId>Method_Return data;
};
```

其中：

`<svcId>` 是 `<DDSServiceInterfaceID>` 的值。

`dds::rpc::ReplyHeader` 是 [\[4\]](#ref-4) 第 7.5.1.1.1 节定义的标准 **Reply Header**。

`<svcId>Method_Return` 是根据 [\[4\]](#ref-4) 第 7.5.1.1.7 节规定的规则，保存相应响应的返回值（即返回值、输出参数值和/或错误）的联合体。

`dds::rpc::ReplyHeader` 应按 [\[4\]](#ref-4) 第 7.5.1.1.1 节的规定构造。

`<svcId>Method_Return` 应按 [\[4\]](#ref-4) 第 7.5.1.1.7 节的规定构造：

- 联合体的名称应为 `<svcId>Method_Return`。
- 联合体的判别式应为 32 位有符号整数。
- 对于不支持和未知的操作，联合体应具有类型为 `dds::rpc::UnknownOperation`（定义于 [\[4\]](#ref-4) 第 7.5.1.1.1 节）的默认分支。
- 对于服务接口中定义的每个方法，联合体应具有一个 case 标签，其中：
  - case 标签的整数值应为 `<DDSServiceInterfaceMethodName>` 的字符串表示的 32 位哈希。DDS 服务通信协议实现应按 [\[4\]](#ref-4) 第 7.5.1.1.2 节的规定计算该哈希。服务接口在 OMG IDL [\[5\]](#ref-5) 中的表示应定义 32 位有符号整数常量（即 `const int32 <svcId>Method_<methodName>_Hash;`，其中 `<methodName>` 为 `<DDSServiceInterfaceMethodName>`），以简化联合体 case 的表示（见下文）。
  - case 标签的成员名称应为 `<DDSServiceInterfaceMethodName>` 的值。
  - 每个 case 标签的类型应为 `<svcId>Method_<methodName>_Result`，其应按 [\[4\]](#ref-4) 第 7.5.1.1.4 节的规定构造（见下文）。

`<svcId>Method_Return` 的 IDL 定义如下：

```c
union <svcId>Method_Return switch(int32) {
  default:
    dds::rpc::UnknownOperation unknownOp;
  case <svcId>Method_<method0Name>_Hash:
    <svcId>Method_<method0Name>_Result <method0Name>;
  case <svcId>Method_<method1Name>_Hash:
    <svcId>Method_<method1Name>_Result <method1Name>;
  // ...
  case <svcId>Method_<methodNName>_Hash:
    <svcId>Method_<methodNName>_Result <methodNName>
};
```

如 [\[4\]](#ref-4) 第 7.5.1.1.5 节所定义，`<svcId>Method_<methodName>_Result` 联合体应按如下方式构造：

- 联合体的判别式应为 32 位有符号整数。
- 联合体应具有标签为 `dds::RETCODE_OK` 的 case，表示成功返回：
  - 如 [\[3\]](#ref-3) 第 2.3.3 节所规定，`RETCODE_OK` 的值应为 `0x00`。
  - 成功 case 应具有名为 `result`、类型为 `<svcId>Method_<methodName>_Out` 的单一成员（见下文）。
- 联合体还应具有标签为 `dds::RETCODE_ERROR` 的 case，表示该方法可能返回的应用层错误：
  - 如 [\[3\]](#ref-3) 第 2.3.3 节所规定，`RETCODE_ERROR` 的值应为 `0x01`。
  - 错误 case 应具有名为 `error`、类型为 `ara::core::ErrorCode` 的单一成员（见下文 6.9.4）。

`<svcId>Method_<methodName>_Result` 的 IDL 表示如下：

```c
union <svcId>Method_<methodName>_Result switch(int32) {
  case dds::RETCODE_OK:
    <svcId>Method_<methodName>_Out result;
  case dds::RETCODE_ERROR:
    ara::core::ErrorCode error;
};
```

最后，如 [\[4\]](#ref-4) 第 7.5.1.1.5 节所定义，`<svcId>Method_<methodName>_Out` 结构应按如下方式构造：

- 该结构应包含该方法的所有输入/输出参数和输出参数作为成员。
- 表示输入/输出参数和输出参数的结构成员应按其声明顺序出现在结构中。
- 如果该方法没有输入/输出参数和输出参数，则该结构应包含名为 `dummy`、类型为 `dds::rpc::UnusedMember` 的单一成员（依据 [\[4\]](#ref-4) 第 7.5.1.1.1 节）。

`<svcId>Method_<methodName>_Out` 的 IDL 表示如下：

```c
struct <svcId>Method_<methodName>_Out {
  <ArgumentDataPrototype[0]>;
  <ArgumentDataPrototype[1]>;
  // ...
  <ArgumentDataPrototype[n]>;
};
```

生成的应答 DDS **Topic** 数据类型应按 DDS 序列化规则编码。联合体（如 `<svcId>Method_<methodName>_Result` 联合体）应按 [\[2\]](#ref-2) 第 7.4.3.5 节的规定序列化。

#### 6.9.4. ara::core::ErrorCode 的映射

应用层错误应按以下 IDL [\[5\]](#ref-5) 表示：

```c
module dds {
  module ara {
    module core {

      struct ErrorCode {
        uint64 error_domain_value;
        int32 error_code;
      };

    }; // module core
  }; // module ara
}; // module dds
```

其中：

`error_domain_value` 是表示错误所属应用域的 64 位无符号整数（见 `<DDSServiceInterfaceMethodErrorDomain>`）。

`error_code` 是表示实际错误码的 32 位有符号整数（见 `<DDSServiceInterfaceMethodErrorCode>`）。

`ara::core::ErrorCode` 应按 DDS 序列化规则序列化。

DDS 序列化规则在第 [6.11](#611-载荷序列化) 节中定义。

#### 6.9.5. 创建用于在客户端处理方法请求的 DDS DataWriter

应在客户端实例化时，为与服务接口方法关联的请求 DDS **Topic**（见 6.9.2）创建 DDS **DataWriter**。

如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保客户端仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00105]` 中创建的 DDS **Publisher**（其 partition 名称为 `ara.com://services/<svcId>_<reqSvcInId>`）来创建该 DDS **DataWriter**。

DDS **DataWriter** 应按如下方式配置：

- `DataWriterQos` 应设置为 `<DDSServiceInstanceQosProfile>`。

#### 6.9.6. 创建用于在客户端处理方法响应的 DDS DataReader

应在客户端实例化时，为与服务接口方法关联的应答 DDS **Topic**（见 6.9.3）创建 DDS **DataReader**。

如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保客户端仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00105]` 中创建的 DDS **Subscriber**（其 partition 名称为 `ara.com://services/<svcId>_<reqSvcInId>`）来创建该 DDS **DataReader**。

DDS **DataReader** 应按如下方式配置：

- `DataReaderQos` 应设置为 `<DDSServiceInstanceQosProfile>`。

#### 6.9.7. 创建用于在服务器侧处理方法请求的 DDS DataReader

应在服务器实例化时，为与服务接口方法关联的请求 DDS **Topic**（见 6.9.2）创建 DDS **DataReader**。

如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保客户端仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00101]` 中创建的 DDS **Subscriber**（其 partition 名称为 `ara.com://services/<svcId>_<reqSvcInId>`）来创建该 DDS **DataReader**。

DDS **DataReader** 应按如下方式配置：

- `DataReaderQos` 应设置为 `<DDSServiceInstanceQosProfile>`。
- `Listener` 和 `StatusMask` 应根据所需的方法调用处理模式设置：
  - 对于异步调用处理模式，`Listener` 应设置为 [6.9.12](#6912-创建用于在服务器侧处理异步请求的-dds-datareader-listener) 中规定的 DDS **DataReader** Listener 类的实例，`StatusMask` 应设置为 `DATA_AVAILABLE_STATUS`。
  - 对于同步调用处理模式，`Listener` 应保持未设置，`StatusMask` 应设置为 `STATUS_MASK_NONE`。

#### 6.9.8. 创建用于在服务器侧处理方法响应的 DDS DataWriter

应在服务器实例化时，为与服务接口方法关联的应答 DDS **Topic**（见 6.9.3）创建 DDS **DataWriter**。

如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保客户端仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00101]` 中创建的 DDS **Publisher**（其 partition 名称为 `ara.com://services/<svcId>_<reqSvcInId>`）来创建该 DDS **DataWriter**。

DDS **DataWriter** 应按如下方式配置：

- `DataReaderQos` 应设置为 `<DDSServiceInstanceQosProfile>`。

#### 6.9.9. 从客户端调用服务方法

当指示从客户端调用某个方法时，应构造请求 **Topic** 的新样本（即 [6.9.2](#692-将方法映射到-dds-topic-请求数据类型定义) 中定义的请求 DDS **Topic** 数据类型的实例），构造方式如下：

- 初始化 `RequestHeader` 对象：
  - `requestId` 应按 [\[4\]](#ref-4) 规定的规则设置。
  - `instanceName` 应设置为远程服务实例的 `<DDSServiceInstanceID>` 的字符串表示值。
- 初始化 `<svcId>Method_Call` 对象：应选择适当的联合体 case（如 [6.9.2](#692-将方法映射到-dds-topic-请求数据类型定义) 所规定，方法名称的哈希是选择联合体 case 的判别式），然后相应地设置包含所有输入参数和输入/输出参数的结构。

然后，该样本应作为参数传给在 [6.9.5](#695-创建用于在客户端处理方法请求的-dds-datawriter) 中创建的、用于在客户端处理方法请求的 DDS **DataWriter** 的 `write()` 方法，该 DataWriter 应按 DDS 序列化规则序列化该样本，并通过 DDS 发布。

DDS 序列化规则在第 [6.11](#611-载荷序列化) 节中定义。

#### 6.9.10. 向客户端通知方法调用的响应

要向客户端应用通知方法调用的响应，应从应答 DDS **Topic** 样本中提取结果值或错误值。

如果收到的 DDS 应答 DDS **Topic** 样本中、保存特定方法调用响应的 `<svcId>Method_<methodName>_Result` 联合体的判别式为 `dds::RETCODE_OK`（即 [\[3\]](#ref-3) 所定义的 0），则应使用相应 `<DDSServiceInterfaceID>Method_<methodName>_Out` 结果中表示输入/输出参数和输出参数的成员来设置方法结果值（见 6.9.3）。

否则，对于任何其他判别式值，方法错误值应设置为收到的 `ara::core::ErrorCode`（见 6.9.3）。

无论哪种情况，相关处理都应在相应 DDS **DataReader** 收到新的应答 DDS **Topic** 样本时执行（见 6.9.6）。

DDS **DataReader** 的 `take()` 操作应用于处理该样本。此外，为将请求与响应关联，应将收到样本的 `header.relatedRequestId` 与在 [6.9.9](#699-从客户端调用服务方法) 中设置并发送的原始 `requestId` 进行比较。<sup>1</sup>

如果收到的 `relatedRequestId` 与客户端已发送的任何 `requestId` 都不对应，则应丢弃该响应。<sup>2</sup>

> 1 RPC over DDS 规范 [\[4\]](#ref-4) 未强制规定在订阅方法应答的 DDS **DataReader** 上调用 `take()` 操作的具体机制或上下文。因此，本规范的实现者可以采用不同方法解决此问题。
>
> 2 例如，代理可以使用类似字典的数据结构临时保存每个请求的请求数据（以其 `dds::SampleIdentity` `requestId` 为键），并在（[6.9.6](#696-创建用于在客户端处理方法响应的-dds-datareader) 中创建的 DDS **DataReader** 上）安装一个 DDS **DataReader** Listener，其 `on_data_available()` 方法可以使用收到应答 DDS **Topic** 样本的 `relatedRequestId` 寻址，向应用层通知收到应答。或者，合规的解决方案也可以使用 `dds::core::Waitset` [\[3\]](#ref-3) 在异步上下文中调用 `take()`，阻塞直到收到预期样本。

#### 6.9.11. 在服务器侧处理方法调用（异步）

如果期望异步请求处理，则应创建 DDS **DataReader** Listener 以异步处理请求（如 [6.9.12](#6912-创建用于在服务器侧处理异步请求的-dds-datareader-listener) 所述），并根据 [6.9.7](#697-创建用于在服务器侧处理方法请求的-dds-datareader) 将其实例附加到处理请求的 DDS **DataReader**。该 listener 负责识别处理请求的内部回调，并将请求数据分发给它（见 6.9.12）。

#### 6.9.12. 创建用于在服务器侧处理异步请求的 DDS DataReader Listener

根据 6.9.7，异步请求处理需要在服务器侧实例化 DDS **DataReader** Listener 以异步处理请求。该对象应处理 [6.9.2](#692-将方法映射到-dds-topic-请求数据类型定义) 中规定的 DDS **Topic** 数据类型的样本。

DDS **DataReader** Listener 应按指定说明实现以下方法：

- `on_data_available()` 方法，负责使用 `take()` 操作从 DDS **DataReader** 的缓存中读取收到的请求，并将其分发给适当的方法进行处理。为识别应处理每个请求的回调，`on_data_available()` 应使用 `<svcId>Method_Call` 的联合体判别式，并向目标回调提供该联合体 case 中的特定参数。

#### 6.9.13. 在服务器侧处理方法调用（同步）

如果期望同步请求处理，协议实现负责在处理方法关联的请求 DDS **Topic** 的 DDS **DataReader** 上调用 `take()`（见 6.9.7）。

每个同步操作应仅从 DDS **DataReader** 的缓存中 `take()` 第一个样本，并根据 `<svcId>Method_Call` 联合体判别式的值将调用分发给适当的回调，并向目标方法提供该联合体 case 中的特定参数。

#### 6.9.14. 从服务器侧发送方法调用响应

在服务实例方法返回时（无论是正常返回还是通过某个可能的应用层错误返回），应发送响应。

要发送该响应，应构造应答 DDS **Topic** 的新样本（即 [6.9.3](#693-将方法映射到-dds-topic-应答数据类型定义) 中定义的应答 DDS **Topic** 数据类型的实例），构造方式如下：

- 初始化 `ReplyHeader` 对象：
  - `relatedRequestId` 应设置为触发该方法调用的请求的 `header.requestId` 属性值（见 6.9.9）。
- 初始化 `<svcId>Method_Return` 对象：
  - 选择适当的联合体 case（如 [6.9.3](#693-将方法映射到-dds-topic-应答数据类型定义) 所规定，方法名称的哈希是选择联合体 case 的判别式）。
  - 设置 `<svcId>Method_<methodName>_Result` 联合体，根据操作产生的是名义结果还是引发了错误来选择其联合体判别式：
    - 如果操作产生了名义结果，则应选择 `dds::RETCODE_OK` 的联合体 case，并使用所有输出参数和输入/输出参数设置 `<svcId>Method_<methodName>_Out` 结构。
    - 否则，如果操作引发了错误，则应选择判别式 `0x01` 的联合体 case，并构造相应的 `ara::core::ErrorCode`（见 6.9.3）。

然后，该样本应作为参数传给在 [6.9.8](#698-创建用于在服务器侧处理方法响应的-dds-datawriter) 中创建的、用于在服务器侧处理方法响应的 DDS **DataWriter** 的 `write()` 方法，该 DataWriter 应按 DDS 序列化规则序列化该样本，并通过 DDS 发布。<sup>3</sup>

DDS 序列化规则在第 [6.11](#611-载荷序列化) 节中定义。

> 3 源文档此处标注的引用为服务器侧请求侧的 DDS **DataReader** 项，据其语义应为服务器侧方法响应的 DDS **DataWriter**（6.9.8）；译文按语义引用。

### 6.10. 处理字段

#### 6.10.1. 将字段通知器映射到 DDS Topic

服务接口的每个字段通知器（**Field Notifier**）均应映射到一个 DDS **Topic**。该 DDS **Topic** 应按如下方式配置：

- DDS **Topic** 名称应按以下规则推导：
  - 如果服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION` 或 `SERVICE_INSTANCE_RESOURCE_INSTANCE_ID`，则 DDS **Topic** 名称应设置为 `ara.com://services/<svcId>/<svcMajVersion>.<svcMinVersion>/<fieldTopicName>`。
  - 此外，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，则该 DDS **Topic** 的样本应通过 DDS **DataWriter** 和 **DataReader** 发送和接收，且它们各自的父 DDS **Publisher** 和 **Subscriber** 对象应在 **PARTITION** QoS 策略中包含以下 partition：`ara.com://services/<svcId>/<svcInId>`。
  - 最后，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_TOPIC_PREFIX`，则 topic 名称应设置为 `ara.com://services/<svcId>/<svcInId>/<fieldTopicName>`。
  - 其中：
    - `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
    - `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。
    - `<svcMajVersion>` 是服务接口的 `<DDSInterfaceMajorVersion>` 的字符串化值。
    - `<svcMinVersion>` 是服务接口的 `<DDSInterfaceMinorVersion>` 的字符串化值。
    - `<fieldTopicName>` 是服务接口事件的 `<DDSEventTopicName>` 值。
- DDS **Topic** 的数据类型应按 [6.10.2](#6102-字段通知器-dds-topic-数据类型定义) 中的规定定义，并应以等效的数据类型名称注册。

#### 6.10.2. 字段通知器 DDS Topic 数据类型定义

表示字段通知器的 DDS **Topic** 的数据类型应按以下 IDL 定义构造：

```c
struct <FieldTypeName>FieldNotifierType {
  @key uint16 instance_id;
  <FieldTypeName> data;
};
```

其中：

`<FieldTypeName>` 是实现数据类型所定义的符号。

`instance_id` 是该类型的 `@key` 成员，用于将具有相同 `instance_id` 的所有样本标识为同一 DDS **Topic** 实例的样本。

`data` 是字段通知的实际值，应按 DDS 序列化规则构造和编码。当引用比取值带来实现优势时，可选地允许 `@external` 注解。

#### 6.10.3. 发送字段通知器样本

当指示发送字段通知样本时，应按 [6.10.2](#6102-字段通知器-dds-topic-数据类型定义) 构造等效 DDS **Topic** 数据类型的新样本。

- 实例 ID 字段（`instance_id`）应设置为 `<DDSServiceInstanceID>`。
- 数据字段（`data`）应设置为要发送的数据。

然后，该样本应作为参数传给与该字段通知器关联的 DDS **DataWriter** 的 `write()` 函数，该函数应按序列化规则序列化该样本，并通过 DDS 发布。

DDS 序列化规则在第 [6.11](#611-载荷序列化) 节中定义。

#### 6.10.4. 订阅字段通知器

当指示以给定的缓存大小订阅某个字段通知时，应使用 DDS **Subscriber** 创建 DDS **DataReader**（见 6.10.5），并遵循 `[FO_PRS_DDSSD_00101]`、`[FO_PRS_DDSSD_00105]`、`[FO_PRS_DDSSD_00201]` 和 `[FO_PRS_DDSSD_00205]`。

#### 6.10.5. 为字段通知器订阅创建 DDS DataReader

应为与服务接口字段通知器关联的 DDS **Topic**（见 6.10.1）创建 DDS **DataReader**。如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保代理仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00105]` 或 `[FO_PRS_DDSSD_00205]` 中创建的 DDS **Subscriber** 来创建该 DDS **DataReader**。

DDS **DataReader** 应按如下方式配置：

- `DataReaderQos`：定义要用于该 DDS **DataReader** 的 DDS QoS Profile，取自 `<DDSServiceInstanceFieldNotifierQosProfile>`。要配置 **DataReader** 的缓存大小，应按如下方式覆盖 **DataReader** 的 **HISTORY** QoS 值：
  - `history.kind = KEEP_LAST_HISTORY_QOS`
  - `history.depth = <cache size value>`
- `Listener`：按 [6.10.6](#6106-为字段订阅创建-datareaderlistener) 创建的 DDS **DataReader** Listener 概念的实例。
- `StatusMask`：应设置为 `STATUS_MASK_NONE`。

#### 6.10.6. 为字段订阅创建 DataReaderListener

DDS 实现应定义 DDS **DataReader** Listener，以按照 [6.7.6](#676-为已订阅的事件定义-dds-datareader-listener) 中规定的说明，在收到新样本和/或订阅的匹配状态发生变化时处理字段通知。

该 DDS **DataReader** Listener 应指定要处理的样本为 [6.10.2](#6102-字段通知器-dds-topic-数据类型定义) 中规定的 DDS **Topic** 数据类型。

#### 6.10.7. 取消订阅字段通知器

当指示取消订阅某个服务字段通知器时，应删除与该字段关联的 DDS **DataReader**。

#### 6.10.8. 将字段 Get 和 Set 操作映射到 DDS Topic

包含一个或多个定义为具有 Get 和/或 Set 操作的字段的每个服务接口，都应具有一组关联的 DDS **Topic**，以提供这些方法并使客户端应用能够调用它们。

与 [6.9.1](#691-将方法映射到-dds-topic) 保持一致，这些 DDS 服务应按照 RPC over DDS 规范 [\[4\]](#ref-4) 的 Basic Service Mapping Profile 构造。因此，包含一个或多个定义为具有 Get 和/或 Set 操作的字段的每个服务接口都应触发创建一对 DDS **Topic**：一个请求 DDS **Topic** 和一个应答 **Topic**。

等效的 DDS 请求 DDS **Topic** 应按如下方式配置：

- 请求 DDS **Topic** 名称应从 Manifest 按以下规则推导：
  - 如果服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION` 或 `SERVICE_INSTANCE_RESOURCE_INSTANCE_ID`，则 DDS **Topic** 名称应设置为 `ara.com://services/<svcId>/<svcMajVersion>.<svcMinVersion>/<fieldRequestTopicName>`。
  - 此外，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，则该 DDS **Topic** 的样本应通过 DDS **DataWriter** 和 **DataReader** 发送和接收，且它们各自的父 DDS **Publisher** 和 **Subscriber** 对象应在 **PARTITION** QoS 策略中包含以下 partition：`ara.com://services/<svcId>/<svcInId>`。
  - 最后，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_TOPIC_PREFIX`，则 topic 名称应设置为 `ara.com://services/<svcId>/<svcInId>/<fieldRequestTopicName>`。
  - 其中：
    - `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
    - `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。
    - `<svcMajVersion>` 是服务接口的 `<DDSInterfaceMajorVersion>` 的字符串化值。
    - `<svcMinVersion>` 是服务接口的 `<DDSInterfaceMinorVersion>` 的字符串化值。
    - `<fieldRequestTopicName>` 是服务接口事件的 `<DDSFieldRequestTopicName>` 值。
- 请求 DDS **Topic** 的数据类型应按 [6.10.9](#6109-字段-get-和-set-操作的请求-dds-topic-数据类型定义) 中的规定定义。

等效的 DDS 应答 **Topic** 应按如下方式配置：

- 应答 DDS **Topic** 名称应从 Manifest 按以下规则推导：
  - 如果服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION` 或 `SERVICE_INSTANCE_RESOURCE_INSTANCE_ID`，则 DDS **Topic** 名称应设置为 `ara.com://services/<svcId>/<svcMajVersion>.<svcMinVersion>/<fieldReplyTopicName>`。
  - 此外，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，则该 DDS **Topic** 的样本应通过 DDS **DataWriter** 和 **DataReader** 发送和接收，且它们各自的父 DDS **Publisher** 和 **Subscriber** 对象应在 **PARTITION** QoS 策略中包含以下 partition：`ara.com://services/<svcId>/<svcInId>`。
  - 最后，如果所提供或消费的服务实例通告时 `<DDSServiceInstanceResourceIdentifierType>` 属性设置为 `SERVICE_INSTANCE_TOPIC_PREFIX`，则 topic 名称应设置为 `ara.com://services/<svcId>/<svcInId>/<fieldReplyTopicName>`。
  - 其中：
    - `<svcId>` 是服务接口的 `<DDSServiceInterfaceID>` 值。
    - `<svcInId>` 是服务实例的 `<DDSServiceInstanceID>` 的字符串化值。
    - `<svcMajVersion>` 是服务接口的 `<DDSInterfaceMajorVersion>` 的字符串化值。
    - `<svcMinVersion>` 是服务接口的 `<DDSInterfaceMinorVersion>` 的字符串化值。
    - `<fieldReplyTopicName>` 是服务接口事件的 `<DDSFieldReplyTopicName>` 值。
- 应答 DDS **Topic** 的数据类型应按 [6.10.10](#61010-字段-get-和-set-操作的应答-dds-topic-数据类型定义) 中的规定定义。

#### 6.10.9. 字段 Get 和 Set 操作的请求 DDS Topic 数据类型定义

如 [\[4\]](#ref-4) 第 7.5.1.1.6 节所规定，请求 DDS **Topic** 数据类型是一个结构，由带元数据的 **Request Header** 和带数据的 **Call Structure** 组成。用于处理字段 Get 和 Set 操作的 DDS 服务的请求 DDS **Topic** 数据类型的 IDL 定义如下：

```c
struct <svcId>Field_Request {
  dds::rpc::RequestHeader header;
  <svcId>Field_Call data;
};
```

其中：

`<svcId>` 是 `<DDSServiceInterfaceID>` 的值。

`dds::rpc::RequestHeader` 是 [\[4\]](#ref-4) 第 7.5.1.1.1 节定义的标准 **Request Header**。

`<svcId>Field_Call` 是根据 [\[4\]](#ref-4) 第 7.5.1.1.6 节规定的规则，保存相应方法输入参数值的联合体。

`dds::rpc::RequestHeader` 应按 [\[4\]](#ref-4) 第 7.5.1.1.1 节的规定构造。在此基础上，`instanceName`（**RequestHeader** 结构的一个成员，指定 DDS 服务实例名称）应设置为提供字段（具有 Get 或 Set 操作）的服务实例的 `<DDSServiceInstanceID>` 值的字符串表示。

`<svcId>Field_Call` 应按 [\[4\]](#ref-4) 第 7.5.1.1.6 节的规定构造：

- 联合体的名称应为 `<svcId>Field_Call`。
- 联合体的判别式应为 32 位有符号整数。
- 对于不支持和未知的操作，联合体应具有类型为 `dds::rpc::UnknownOperation`（定义于 [\[4\]](#ref-4) 第 7.5.1.1.1 节）的默认分支。
- 对于每个定义为具有 Get 操作的字段以及每个定义为具有 Set 操作的字段，联合体应各具有一个 case 标签，其中：
  - case 标签的整数值应为字段 Get 或 Set 操作名称的 32 位哈希，即 `Get<fieldName>` 和 `Set<fieldName>`，其中 `<fieldName>` 为 `<DDSServiceInterfaceFieldName>` 的值。DDS 服务通信协议实现应按 [\[4\]](#ref-4) 第 7.5.1.1.2 节的规定计算该哈希。服务接口在 OMG IDL [\[5\]](#ref-5) 中的表示应定义 32 位有符号整数常量（即 `const int32 <svcId>Field_Get<fieldName>_Hash` 或 `const int32 <svcId>Field_Set<fieldName>_Hash`），以简化联合体 case 的表示（见下文）。
  - Get 操作的 case 标签成员名称应为 `get<fieldName>`，Set 操作应为 `set<fieldName>`。
  - Get 操作的每个 case 标签类型应为 `<svcId>Field_Get<fieldName>_In`，Set 操作应为 `<svcId>Field_Set<fieldName>_In`，其应按 [\[4\]](#ref-4) 第 7.5.1.1.4 节的规定构造（见下文）。

`<svcId>Field_Call` 联合体的 IDL 定义如下：

```c
union <svcId>Field_Call switch(int32) {
  default:
    dds::rpc::UnknownOperation unknownOp;
  case <svcId>Field_Get<field0Name>_Hash:
    <svcId>Field_Get<field0Name>_In get<field0Name>;
  case <svcId>Field_Set<field0Name>_Hash:
    <svcId>Field_Set<field0Name>_In set<field0Name>;
  case <svcId>Field_Get<field1Name>_Hash:
    <svcId>Field_Get<field1Name>_In get<field1Name>;
  case <svcId>Field_Set<field1Name>_Hash:
    <svcId>Field_Set<field1Name>_In set<field1Name>;
  // ...
  case <svcId>Field_Get<fieldNName>_Hash:
    <svcId>Field_Get<fieldNName>_In get<fieldNName>;
  case <svcId>Field_Set<fieldNName>_Hash:
    <svcId>Field_Set<fieldNName>_In set<fieldNName>;
};
```

根据 [\[4\]](#ref-4) 第 7.5.1.1.4 节，`<svcId>Field_Set<FieldName>_In` 结构应包含一个表示要设置的字段值的字段。相反，`<svcId>Field_Get<fieldName>_In` 应包含名为 `dummy`、类型为 `dds::rpc::UnusedMember`（见 [\[4\]](#ref-4) 第 7.5.1.1.1 节）的单一成员，以表示该方法没有输入参数。

生成的请求 DDS **Topic** 数据类型应按 DDS 序列化规则编码。联合体（如 `<svcId>Field_Call` 联合体）应按 [\[2\]](#ref-2) 第 7.4.3.5 节的规定序列化。

#### 6.10.10. 字段 Get 和 Set 操作的应答 DDS Topic 数据类型定义

如 [\[4\]](#ref-4) 第 7.5.1.1.7 节所规定，应答 DDS **Topic** 数据类型是一个结构，由带元数据的 **Reply Header** 和带数据的 **Return Structure** 组成。用于处理字段 Get 和 Set 操作的 DDS 服务的应答 DDS **Topic** 数据类型的 IDL 定义如下：

```c
struct <svcId>Field_Reply {
  dds::rpc::ReplyHeader header;
  <svcId>Field_Return data;
};
```

其中：

`<svcId>` 是 `<DDSServiceInterfaceID>` 的值。

`dds::rpc::RequestHeader` 是 [\[4\]](#ref-4) 第 7.5.1.1.1 节定义的标准 **Request Header**。

`<svcId>Field_Return` 是根据 [\[4\]](#ref-4) 第 7.5.1.1.7 节规定的规则，保存相应响应输入参数值的联合体。

`dds::rpc::ReplyHeader` 应按 [\[4\]](#ref-4) 第 7.5.1.1.1 节的规定构造。

`<svcId>Field_Return` 应按 [\[4\]](#ref-4) 第 7.5.1.1.7 节的规定构造，其中：

- 联合体的名称应为 `<svcId>Field_Return`。
- 联合体的判别式应为 32 位有符号整数。
- 对于不支持和未知的操作，联合体应具有类型为 `dds::rpc::UnknownOperation`（定义于 [\[4\]](#ref-4) 第 7.5.1.1.1 节）的默认分支。
- 对于每个定义为具有 Get 操作的字段以及每个定义为具有 Set 操作的字段，联合体应各具有一个 case 标签，其中：
  - case 标签的整数值应为字段 Get 或 Set 操作名称的 32 位哈希，即 `Get<fieldName>` 和 `Set <fieldName>`，其中 `<fieldName>` 为 `<DDSServiceInterfaceFieldName>` 的值。DDS 服务通信协议实现应按 [\[4\]](#ref-4) 第 7.5.1.1.2 节的规定计算该哈希。服务接口在 OMG IDL [\[5\]](#ref-5) 中的表示应定义 32 位有符号整数常量（即 `const int32 <svcId>Field_Get<fieldName>_Hash` 或 `const int32 <svcId>Field_Set<fieldName>_Hash`），以简化联合体 case 的表示（见下文）。
  - Get 操作的 case 标签成员名称应为 `get<fieldName>`，Set 操作应为 `set<fieldName>`。
  - Get 操作的每个 case 标签类型应为 `<svcId>Field_Get<fieldName>_Result`，Set 操作应为 `<svcId>Field_Set<fieldName>_Result`，其应按 [\[4\]](#ref-4) 第 7.5.1.1.4 节的规定构造（见下文）。

`<svcId>Field_Return` 的 IDL 定义如下：

```c
union <svcId>Field_Return switch(int32) {
  default:
    dds::rpc::UnknownOperation unknownOp;
  case <svcId>Field_Get<field0Name>_Hash:
    <svcId>Field_Get<field0Name>_Result get<field0Name>;
  case <svcId>Field_Set<field0Name>_Hash:
    <svcId>Field_Set<field0Name>_Result set<field0Name>;
  case <svcId>Field_Get<field1Name>_Hash:
    <svcId>Field_Get<field1Name>_Result get<field1Name>;
  case <svcId>Field_Set<field1Name>_Hash:
    <svcId>Field_Set<field1Name>_Result set<field1Name>;
  // ...
  case <svcId>Field_Get<fieldNName>_Hash:
    <svcId>Field_Get<fieldNName>_Result get<fieldNName>;
  case <svcId>Field_Set<fieldNName>_Hash:
    <svcId>Field_Set<fieldNName>_Result set<fieldNName>;
};
```

Get 和 Set 操作具有相同的输出参数。因此，根据 [\[4\]](#ref-4) 第 7.5.1.1.5 节，`<svcId>Field_Get<fieldName>_Result` 和 `<svcId>Field_Set<fieldName>_Result` 两个联合体均应按如下方式构造：

- 联合体的判别式应为 32 位有符号整数。
- 联合体应具有标签为 `dds::RETCODE_OK` 的 case，表示成功返回：
  - 如 [\[3\]](#ref-3) 第 2.3.3 节所规定，`RETCODE_OK` 的值应为 `0`。
  - 成功 case 应具有名为 `result_`、类型为 `<svcId>Field_Get<fieldName>_Out` 的单一成员，用于保存要返回给 Get 操作的值；或类型为 `<svcId>Field_Set<FieldName>_Out`，用于保存要返回给 Set 操作的值（见下文）。

`<svcId>Field_Get<fieldName>_Result` 的 IDL 表示如下：

```c
union <svcId>Field_Get<fieldName>_Result switch(int32) {
  case dds::RETCODE_OK:
    <svcId>Field_Get<fieldName>_Out result_;
};
```

类似地，`<svcId>Field_Set<fieldName>_Result` 的 IDL 表示如下：

```c
union <svcId>Field_Set<fieldName>_Result switch(int32) {
  case dds::RETCODE_OK:
    <svcId>Field_Set<fieldName>_Out result_;
};
```

`<svcId>Field_Get<fieldName>_Out` 及其对应类型 `<svcId>Field_Set<fieldName>_Out` 均应映射到包含名为 `return_`、类型为该字段所定义数据类型的单一成员的结构。

生成的应答 DDS **Topic** 数据类型应按 DDS 序列化规则编码。联合体（如 `<svcId>Field_Return` 联合体）应按 [\[2\]](#ref-2) 第 7.4.3.5 节的规定序列化。

#### 6.10.11. 创建用于在客户端处理 get/set 请求的 DDS DataWriter

应在客户端实例化时，为与服务接口字段的 Get 和 Set 操作关联的请求 DDS **Topic**（见 6.10.9）创建 DDS **DataWriter**。

如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保代理仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00105]` 中创建的 DDS **Publisher**（其 partition 名称为 `ara.com://services/<svcId>_<reqSvcInId>`）来创建该 DDS **DataWriter**。

DDS **DataWriter** 应按如下方式配置：

- `DataWriterQos` 应设置为 `<DDSServiceInstanceQosProfile>`。

#### 6.10.12. 创建用于在客户端处理 get/set 响应的 DDS DataReader

应在客户端实例化时，为与服务接口字段的 Get 和 Set 操作关联的应答 DDS **Topic**（见 6.10.10）创建 DDS **DataReader**。

如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保代理仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00105]` 中创建的 DDS **Subscriber**（其 partition 名称为 `ara.com://services/<svcId>_<reqSvcInId>`）来创建该 DDS **DataReader**。

DDS **DataReader** 应按如下方式配置：

- `DataReaderQos` 应设置为 `<DDSServiceInstanceQosProfile>`。

#### 6.10.13. 创建用于在服务器侧处理 get/set 请求的 DDS DataReader

应在服务器实例化时，为与服务接口字段的 Get 和 Set 操作关联的请求 DDS **Topic**（见 6.10.9）创建 DDS **DataReader**。

如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保客户端仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00101]` 中创建的 DDS **Subscriber**（其 partition 名称为 `ara.com://services/<svcId>_<reqSvcInId>`）来创建该 DDS **DataReader**。

DDS **DataReader** 应按如下方式配置：

- `DataReaderQos` 应设置为 `<DDSServiceInstanceQosProfile>`。
- `Listener` 和 `StatusMask` 应根据所需的方法调用处理模式设置：
  - 对于异步调用处理模式，`Listener` 应设置为 [6.9.12](#6912-创建用于在服务器侧处理异步请求的-dds-datareader-listener) 中规定的 DDS **DataReader** Listener 类的实例，`StatusMask` 应设置为 `DATA_AVAILABLE_STATUS`。
  - 对于同步调用处理模式，`Listener` 应保持未设置，`StatusMask` 应设置为 `STATUS_MASK_NONE`。

#### 6.10.14. 创建用于在服务器侧处理 get/set 响应的 DDS DataWriter

应在服务器实例化时，为与服务接口字段的 Get 和 Set 操作关联的应答 DDS **Topic**（见 6.10.10）创建 DDS **DataWriter**。

如果所提供或消费的服务实例通告时 `identifier_type` 属性设置为 `SERVICE_INSTANCE_RESOURCE_PARTITION`，为确保客户端仅与其绑定的服务实例通信，应使用在 `[FO_PRS_DDSSD_00101]` 中创建的 DDS **Publisher**（其 partition 名称为 `ara.com://services/<svcId>_<reqSvcInId>`）来创建该 DDS **DataWriter**。

DDS **DataWriter** 应按如下方式配置：

- `DataReaderQos` 应设置为 `<DDSServiceInstanceQosProfile>`。

#### 6.10.15. 从客户端调用与字段关联的 Get 和 Set 操作

当指示从客户端调用与某个字段关联的 Get 或 Set 操作时，应构造相应请求 **Topic** 的新样本（即 [6.10.9](#6109-字段-get-和-set-操作的请求-dds-topic-数据类型定义) 中定义的请求 DDS **Topic** 数据类型的实例），构造方式如下：

- 初始化 `RequestHeader` 对象：
  - `requestId` 应按 [\[4\]](#ref-4) 规定的规则设置。
  - `instanceName` 应设置为远程服务实例的 `<DDSServiceInstanceID>` 的字符串表示值。
- 初始化 `<svcId>Field_Call` 对象：应选择适当的联合体 case（如 [6.10.9](#6109-字段-get-和-set-操作的请求-dds-topic-数据类型定义) 所规定，字段 Get/Set 操作名称的哈希是选择联合体 case 的判别式），并按如下方式设置：
  - 如果该调用对应 Get 操作，DDS 服务通信协议应保持 `<svcId>Field_Get<fieldName>_In` 结构的 `dummy` 成员未设置。
  - 否则，如果该调用对应 Set 操作，DDS 服务通信协议应相应地将 `<svcId>Field_Set<fieldName>_In` 结构的唯一成员设置为该字段的新值。

然后，该样本应作为参数传给在 [6.10.11](#61011-创建用于在客户端处理-getset-请求的-dds-datawriter) 中创建的、用于在客户端处理 get/set 请求的 DDS **DataWriter** 的 `write()` 方法，该 DataWriter 应按 DDS 序列化规则序列化该样本，并通过 DDS 发布。

DDS 序列化规则在第 [6.11](#611-载荷序列化) 节中定义。

#### 6.10.16. 向客户端通知 Get 和 Set 操作调用的响应

要向客户端应用通知调用 Get 或 Set 操作的响应，应从应答 DDS **Topic** 样本中提取结果值：对于 get 操作，从 `<svcId>Field_Get<FieldName>_Result` 结构提取；对于 set 操作，从 `<svcId>Field_Set<FieldName>_Out` 提取。

相关 set 操作应在相应 DDS **DataReader** 收到新的应答 **Topic** 样本时执行（见 6.10.12）。应使用 DDS **DataReader** 的 `take()` 方法接收样本。此外，为将请求与响应关联，DDS 服务通信协议应将收到样本的 `header.relatedRequestsId` 与在 [6.10.15](#61015-从客户端调用与字段关联的-get-和-set-操作) 中发送的原始 `requestId` 进行比较。<sup>4</sup>

如果 `relatedRequestId` 与客户端已发送的任何 `requestId` 都不对应，则应丢弃该响应。

> 4 参见 [6.9.10](#6910-向客户端通知方法调用的响应) 的脚注。

#### 6.10.17. 在服务器侧处理与字段关联的 Get 和 Set 操作调用（异步）

如果期望异步请求处理，则应创建 DDS **DataReader** Listener 以异步处理请求（如 [6.10.18](#61018-创建用于在服务器侧处理字段-get-和-set-操作异步请求的-datareaderlistener) 所述），并根据 [6.10.13](#61013-创建用于在服务器侧处理-getset-请求的-dds-datareader) 将其实例附加到处理请求的 DDS **DataReader**。该 listener 负责识别处理请求的内部回调，并将请求数据分发给它（见 6.10.18）。

#### 6.10.18. 创建用于在服务器侧处理字段 Get 和 Set 操作异步请求的 DataReaderListener

根据 6.10.13，异步请求处理需要在服务器侧实例化 DDS **DataReader** Listener 以异步处理请求。该对象应处理 [6.10.9](#6109-字段-get-和-set-操作的请求-dds-topic-数据类型定义) 中规定的 DDS **Topic** 数据类型的样本。

DDS **DataReader** Listener 应按指定说明实现以下回调：

- `on_data_available()` 回调，负责使用 `take()` 操作从 DDS **DataReader** 的缓存中读取收到的请求，并将其分发给上层平台层。为识别服务实例的字段及要为该字段调用的回调，`on_data_available()` 应使用 `<svcId>Field_Call` 联合体的联合体判别式（见 6.10.9）。
  - 对于 Set 操作，应将收到的 `<svcId>Field_<FieldName>_In` 结构的唯一成员（其中包含要设置的新值）传给回调。
  - 对于 Get 操作，回调应提供该 Get 操作的预期结果。

#### 6.10.19. 在服务器侧处理与字段关联的 Get 和 Set 操作调用（同步）

如果期望同步请求处理，协议实现负责在处理方法关联的请求 DDS **Topic** 的 DDS **DataReader** 上调用 `take()`（见 6.10.9）。

每个同步操作应仅从 DDS **DataReader** 的缓存中 `take()` 第一个样本，并根据 `<svcId>Field_Call` 联合体判别式的值将调用分发给适当的回调，并向目标回调提供该联合体 case 中的特定参数。

#### 6.10.20. 从服务器侧发送与字段关联的 Get 和 Set 操作调用的响应

在服务实例字段 Get 或 Set 回调返回时，应向客户端发送响应。

要发送该响应，应构造应答 DDS **Topic** 的新样本（即 [6.10.10](#61010-字段-get-和-set-操作的应答-dds-topic-数据类型定义) 中定义的应答 DDS **Topic** 数据类型的实例），构造方式如下：

- 初始化 `ReplyHeader` 对象：
  - `relatedRequestId` 应设置为触发该方法调用的请求的 `header.requestId` 属性值（见 6.10.15）。
- 初始化 `<svcId>Field_Return` 对象：
  - 选择适当的联合体 case（如 [6.10.10](#61010-字段-get-和-set-操作的应答-dds-topic-数据类型定义) 所规定，字段 Get/Set 操作名称的哈希是选择联合体 case 的判别式）。
  - 设置适当的 `<svcId>Field_Get<FieldName>_Result`（用于 Get 操作）或 `<svcId>Field_Set<FieldName>_Result`（用于 Set 操作）。在两种情况下，均应选择 `dds::RETCODE_OK` 的联合体 case，并将相应结构设置为字段 Get 或 Set 回调返回时检索到的值。

然后，该样本应作为参数传给在 [6.10.14](#61014-创建用于在服务器侧处理-getset-响应的-dds-datawriter) 中创建的、用于在服务器侧处理 Get 和 Set 操作响应的 DDS **DataWriter** 的 `write()` 函数，该 DataWriter 应按 DDS 序列化规则序列化该样本，并通过 DDS 发布。

DDS 序列化规则在第 [6.11](#611-载荷序列化) 节中定义。

### 6.11. 载荷序列化

本节概述通用数据类型映射，AUTOSAR 平台随后为其各自的本地类型系统进行特化。

#### DDS 标准序列化规则

载荷的序列化应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的 DDS 标准序列化规则进行。

#### 6.11.1. 基本数据类型

##### 6.11.1.1. 基本数据类型的 DDS 序列化

基本数据类型应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的、与等效 `PRIMITIVE_TYPE` 对应的标准序列化规则进行序列化，并通过 6.11.1.2 进行映射。

##### 6.11.1.2. DDS 基本数据类型的映射

| 类型 | DDS 类型 | 备注 |
| --- | --- | --- |
| 布尔 | Boolean | |
| 无符号 8 位整数 | Byte | 应编码为 Byte 类型（不透明 8 位类型）。 |
| 无符号 16 位整数 | UInt16 | |
| 无符号 32 位整数 | UInt32 | |
| 无符号 64 位整数 | UInt64 | |
| 有符号 8 位整数 | Byte | 应编码为 Byte 类型（不透明 8 位类型）。 |
| 有符号 16 位整数 | Int16 | |
| 有符号 32 位整数 | Int32 | |
| 有符号 64 位整数 | Int64 | |
| 32 位浮点小数 | Float32 | |
| 64 位浮点小数 | Float64 | |

#### 6.11.2. 枚举数据类型

##### 6.11.2.1. 枚举数据类型的 DDS 序列化

枚举数据类型应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的 `ENUM_TYPE` 标准序列化规则进行序列化。

`ENUM_TYPE` 的位边界（**bit bound**）应设置为该枚举底层基本数据类型的大小（以位为单位）。

#### 6.11.3. 结构化数据类型（struct）

##### 6.11.3.1. 结构化数据类型的 DDS 序列化

结构化数据类型（也称为记录，**record**）应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的 `STRUCT_TYPE` 标准序列化规则进行序列化。

结构的可选成员应按 [\[2\]](#ref-2) 第 7.2.2.4.4.5 节的规定标记为可选。

#### 6.11.4. 字符串

##### 6.11.4.1. 字符串类型的 DDS 序列化

字符串数据类型应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的 `STRING_TYPE` 标准序列化规则进行序列化。

##### 6.11.4.2. DDS 中字符串的编码格式与字节序

[\[2\]](#ref-2) 第 7.4.1.1.2 节规定了 `STRING_TYPE` 的标准字符编码格式：UTF-8。序列化版本不应包含字节顺序标记（**Byte Order Mark**，**BOM**），因为字节序信息已通过 RTPS 封装标识符和 XCDR 序列化格式 [\[2\]](#ref-2) 提供。

#### 6.11.5. 向量和数组

##### 6.11.5.1. 向量类型的 DDS 序列化

向量（也称为变长连续序列，**variable-length contiguous sequence**）类型应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的 `SEQUENCE_TYPE` 标准序列化规则进行序列化。

对于维度大于一的向量类型，DDS 服务通信协议实现应将其序列化为嵌套的 DDS 序列。

##### 6.11.5.2. 数组类型的 DDS 序列化

数组（也称为定长连续序列，**fixed-length contiguous sequence**）类型应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的 `ARRAY_TYPE` 标准序列化规则进行序列化。

#### 6.11.6. 关联映射

##### 6.11.6.1. 字典类型的 DDS 序列化

字典（也称为关联映射，**associative map**）类型应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的 `MAP_TYPE` 标准序列化规则进行序列化。

#### 6.11.7. 变体

##### 6.11.7.1. 变体类型的 DDS 序列化

变体类型应按照 [\[2\]](#ref-2) 第 7.4.3.5 节定义的 `UNION_TYPE` 标准序列化规则进行序列化。

### 6.12. 端到端通信保护

本 DDS 服务通信协议以标准 DDS 类型、QoS 策略和 API 定义。因此，为其他协议描述的端到端通信保护在此不适用，因为 API 调用不能像序列化消息那样进行校验和计算或载荷封装。

这绝不意味着 DDS 免于 E2E 保护保证；这些保证只是由 DDS 中间件提供。[\[6\]](#ref-6) 中定义的不同类型故障（源自 ISO-26262-6:2011 附录 D.2.4）及其相应的 DDS/RTPS 保护机制由以下各项描述。

#### 6.12.1. 信息重复或插入

应使用 [\[1\]](#ref-1) 第 8.3.5.4 节「SequenceNumber」定义的子消息 64 位序列号，以及第 8.3.7 节「RTPS Submessages」中额外的 `SequenceNumber` 类型字段，以保证针对信息重复或插入故障的安全机制。

这些机制仅对在接收方检测丢失有用；如果还需要在发送方检测，则应结合使用 **RELIABILITY** DDS QoS 策略（定义于 [\[1\]](#ref-1) 第 2.2.3.14 节「RELIABILITY」）。

在接收方，如果收到计数器重复的消息，则应丢弃该消息，并将故障报告给上层平台层。

#### 6.12.2. 信息丢失或顺序错误

应使用 [\[1\]](#ref-1) 第 8.3.5.4 节「SequenceNumber」定义的子消息 64 位序列号，以及第 8.3.7 节「RTPS Submessages」中额外的 `SequenceNumber` 类型字段，以保证针对信息丢失或顺序错误故障的安全机制。

在接收方，如果收到计数器不连续的消息，则应丢弃该消息，并将故障报告给上层平台层。

#### 6.12.3. 信息延迟或通信通道阻塞访问

应使用 DDS QoS 策略监控信息延迟故障，例如 `DEADLINE`、`LATENCY_BUDGET`、`LIFESPAN` 和 `LIVELINESS`（有关这些 QoS 策略的详细信息，请参见 [\[3\]](#ref-3)）。

如果接收方或发送方未满足时序约束，则应将该故障报告给上层平台层。

#### 6.12.4. 信息损坏

应使用 `HeaderExtension` 子消息中的 `rtpsMessageChecksum`（RTPS 2.5 或更高版本）以保证针对信息损坏故障的安全机制。

这些机制仅对在接收方检测损坏有用。

在接收方，如果收到校验和无效的消息，则应丢弃该消息，并将故障报告给上层平台层。

## 7. 配置参数

本章列出 DDS 服务通信协议使用的所有参数。

### 7.1. 服务导向通信

表7.1：映射表——DDS 协议参数（**Mapping Table - DDS Protocol Parameters**）

| DDS 协议参数 | 说明 | AP 配置 | CP 配置 |
| --- | --- | --- | --- |
| `<DDSServiceInterfaceID>` | DDS 服务接口的 ID | DdsServiceInterfaceDeployment.serviceInterfaceId | - |
| `<DDSServiceInstanceID>` | DDS 服务实例的 ID | DdsProvidedServiceInstance.serviceInstanceId 和 DdsRequiredServiceInstance.requiredServiceInstanceId | - |
| `<DDSInterfaceMajorVersion>` | DDS 服务接口的主版本 | ServiceInterface.majorVersion | - |
| `<DDSInterfaceMinorVersion>` | DDS 服务接口的次版本 | ServiceInterface.minorVersion | - |
| `<DDSServiceInstanceRessourceIdentifierType>` | DDS 服务实例的资源标识方案 | DdsProvidedServiceInstance.resourceIdentifierType | - |
| `<DDSEventTopicName>` | DDS 服务接口中事件对应的 DDS Topic 名称后缀 | DdsEventDeployment.topicName | - |
| `<DDSServiceInstanceEventQoSProfile>` | 特定 DDS 服务实例中事件对应的 QoS Profile | DdsQosProps.qosProfile | - |
| `<DDSTriggerTopicName>` | DDS 服务接口中触发器对应的 DDS Topic 名称后缀 | DdsEventDeployment.topicName | - |
| `<DDSServiceInstanceTriggerQoSProfile>` | 特定 DDS 服务实例中触发器对应的 QoS Profile | DdsQosProps.qosProfile | - |
| `<DDSMethodRequestTopicName>` | 承载 DDS 服务接口的所有服务实例方法请求的 DDS Topic 名称后缀 | DdsServiceInterfaceDeployment.methodRequestTopicName | - |
| `<DDSMethodReplyTopicName>` | 承载 DDS 服务接口的所有服务实例方法应答的 DDS Topic 名称后缀 | DdsServiceInterfaceDeployment.methodReplyTopicName | - |
| `<DDSServiceInterfaceMethodName>` | 服务接口方法的名称 | ClientServerOperation.shortName | - |
| `<DDSServiceInterfaceMethodErrorDomain>` | 应用层错误的错误域 | ApApplicationErrorDomain.value | - |
| `<DDSServiceInterfaceMethodErrorCode>` | 应用层错误的错误码 | ApApplicationError.errorCode | - |
| `<DDSServiceInstanceQosProfile>` | 特定 DDS 服务实例中所有方法及字段方法的 QoS Profile | DdsRequiredServiceInstance.qosProfile | - |
| `<DDSServiceInstanceFieldNotifierQosProfile>` | 特定 DDS 服务实例中字段通知器对应的 QoS Profile | DdsQosProps.qosProfile | - |
| `<DDSFieldRequestTopicName>` | 承载 DDS 服务接口的所有服务实例字段请求的 DDS Topic 名称后缀 | DdsServiceInterfaceDeployment.fieldRequestTopicName | - |
| `<DDSFieldReplyTopicName>` | 承载 DDS 服务接口的所有服务实例字段应答的 DDS Topic 名称后缀 | DdsServiceInterfaceDeployment.fieldReplyTopicName | - |
| `<DDSServiceInterfaceFieldName>` | 服务接口字段的名称 | ClientServerOperation.shortName | - |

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

新增 76 项。

#### A.2.2. R24-11 中变更的规范项

无。

#### A.2.3. R24-11 中删除的规范项

无。








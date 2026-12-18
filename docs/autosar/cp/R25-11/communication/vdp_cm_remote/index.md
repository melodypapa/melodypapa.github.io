---
title: "VDP-CM Remote（VDP 通信模块远程端）"
spec: AUTOSAR_CP_SWS_VDPCMRemote
release: R25-11
---

## 已知限制

无。

## 1. 简介和功能概述

本规范描述 **AUTOSAR** 基础软件模块 **VDP-CM Remote**<sup>1</sup> 的功能、**API** 和配置。

**VDP-CM Remote** 实现 [\[1\]](#ref-1)（VDP PRS）所规定的车辆数据协议（**Vehicle Data Protocol**，**VDP**）的远程 **ECU** 侧。

> 1 **CM** 代表通信模块（**Communication Module**），参见第 [2](#2-定义和缩略语) 章。

## 2. 定义和缩略语

以下术语表包含与 **VDP-CM Remote** 模块相关、但未包含在 [\[2\]](#ref-2)（**AUTOSAR** 术语表）中的缩略语和缩写。

### 2.1. 缩略语

**CM**
> 通信模块（**Communication Module**）。

**DCA**
> 数据类适配器（**Data Class Adapter**）。

**DP**
> 数据点（**Data point**）。

**VDP**
> 车辆数据协议（**Vehicle Data Protocol**）。

**VdpCmR**
> VDP-CM Remote 模块的技术名称。

### 2.2. 定义

**Data point**
> 数据点是指车辆内部具有明确定义语义、可被采集的数据资源（例如车速）。

**Data point sample**
> 数据点样本是指在特定时刻获取的数据点的值（例如 12 点时的车速）。

**DCA Remote**
> DCA Remote 指数据类适配器远程端（**Data Class Adapter Remote**）。DCA Remote 直接连接到 CM Remote，并可直接访问另一侧的数据点。它们可以通过例如集成商代码、**AUTOSAR** 复杂设备驱动程序或特定 **SWC** 来实现。

**VDP Slot ID**
> VDP Slot ID 指在数据采集任务生命周期内动态关联到抽象数据点的 ID。该动态关联是协议 VDP 的一部分，通过添加动态配置命令建立。

## 3. 相关文档

### 3.1. 输入文件和相关标准与规范

<a id="ref-1"></a>[1] **Vehicle Data Protocol Specification**，AUTOSAR_FO_PRS_VDP

<a id="ref-2"></a>[2] **Glossary**，AUTOSAR_FO_TR_Glossary

<a id="ref-3"></a>[3] **General Specification of Basic Software Modules**，AUTOSAR_CP_SWS_BSWGeneral

<a id="ref-4"></a>[4] **Requirements on Vehicle Data Protocol**，AUTOSAR_FO_RS_VDP

<a id="ref-5"></a>[5] **Specification of PDU Router**，AUTOSAR_CP_SWS_PDURouter

<a id="ref-6"></a>[6] **Specification of Synchronized Time-Base Manager**，AUTOSAR_CP_SWS_SynchronizedTimeBaseManager

<a id="ref-7"></a>[7] **Specification of NVRAM Manager**，AUTOSAR_CP_SWS_NVRAMManager

<a id="ref-8"></a>[8] **Specification of Default Error Tracer**，AUTOSAR_CP_SWS_DefaultErrorTracer

<a id="ref-9"></a>[9] **General Requirements on Basic Software Modules**，AUTOSAR_CP_RS_BSWGeneral

### 3.2. 相关规范

**AUTOSAR** 提供了基础软件模块通用规范 [\[3\]](#ref-3)（SWS BSW General），该规范同样适用于 **VDP-CM Remote**。

此外，由于 **VDP-CM Remote** 实现了 **VDP**，因此规范 [\[1\]](#ref-1)（VDP PRS）和 [\[4\]](#ref-4)（VDP RS）同样适用于 **VDP-CM Remote**。

因此，上述规范应被视为 **VDP-CM Remote** 的附加必需规范。

## 4. 约束和假设

### 4.1. 限制

无。

### 4.2. 汽车域的适用性

参见第 [1](#1-简介和功能概述) 章简介。

## 5. 对其他模块的依赖

### 5.1. PduR

为了在通信总线上接收和发送 VDP 消息，**VDPCM Remote** 模块与 **PDU 路由器** [\[5\]](#ref-5) 交互。

### 5.2. StbM

为了获取同步时间值（由全局时基（**Global Time Base**）导出的本地时基（**Local Time Base**）），使用 **StbM** 模块 [\[6\]](#ref-6)。

### 5.3. NvM

为了加载和存储动态配置，可以选择使用 **NvM** 模块 [\[7\]](#ref-7)。

### 5.4. 默认错误跟踪器（Det）

为了能够报告开发错误并通过 **DET** 将该信息转发到通信总线，**VDP-CM Remote** 模块与 **DET** 模块 [\[8\]](#ref-8) 交互。不过，与 **DET** 的交互是可选的。

## 6. 功能规格

### 6.1. 初始化

**初始化**

调用 [**VdpCmR_Init**](#731-vdpcmr_init) 会初始化所有内部变量，并将 **VdpCmR** 模块设置为已初始化状态。

### 6.2. 与 PduR 的通信

**通信配置**

**VdpCmR** 应使用 [**VdpCmRCsl**](#924-vdpcmrcsl) 的内容来配置其通信和安全层。

**非安全与安全 PDU 接收**

**VdpCmR** 应接收以非安全方式（强制）以及以安全方式（可选，由项目定义）传输的 PDU。

**接收 PDU 配置**

**VdpCmR** 应使用由容器 [**VdpCmRCslRxPdu**](#9242-vdpcmrcslrxpdu) 定义的通用 PDU 从 **PduR** 接收数据。

当传输为安全传输时，PDU 已经由 **SecOC** 处理，并且只有非安全的 PDU 部分由 **PduR** 传递给 **VdpCmR**。因此，**VdpCmR** 在接收时不会区分安全 PDU 与非安全 PDU。

**非安全与安全 PDU 发送**

**VdpCmR** 应能够以非安全方式（强制）以及以安全方式（可选，由项目定义）发送 PDU。

**非安全发送 PDU 配置**

**VdpCmR** 应使用由强制容器 [**VdpCmRCslTxPdu**](#9241-vdpcmrcsltxpdu) 定义的通用 PDU，通过 **PduR** 发送非安全 PDU。

**安全发送 PDU 配置**

如果配置了可选容器 [**VdpCmRCslSecuredTxPdu**](#9243-vdpcmrcslsecuredtxpdu)，则 **VdpCmR** 应使用由该容器定义的通用 PDU，通过 **PduR** 发送安全 PDU。

对于 **VdpCmR**，处理非安全发送 PDU 与处理安全发送 PDU 没有区别。取决于所选的 PDU ID，**PduR** 会先将消息转发给 **SecOC**，或直接发送。

**VdpCmR** 的用户必须决定：对于该用例，非安全通信是否足够，或是否要求安全通信。非安全通信在安全性方面可能存在缺点，而安全通信则会带来计算安全部分的额外开销。VDP 协议允许在数据点动态配置的 VDP 设置中通过参数（**SECOC**）在数据点级别定义所采集数据的安全传输。

### 6.3. VDP 消息的处理

**VdpCmR** 模块通过接收数据路径（**Rx Data Path**）从 **PduR** 接收 VDP 消息。这些消息控制 **VdpCmR** 以及所连接的 DCA Remote（在 **AUTOSAR** 中实现为独立的 **CDD**）。

**传入消息**

**VdpCmR** 应提供通过 **PduR** 模块从一个其他 **ECU** 接收 VDP 消息的功能。

**接收缓冲区**

**VdpCmR** 应使用大小为 **VdpCmRRxBufferSize** 的接收缓冲区来存储接收到的 VDP 消息。

**接收 StartOfReception**

当 **PduR** 调用 [**VdpCmR_StartOfReception**](#7411-vdpcmr_startofreception) 时，**VdpCmR** 应将该接收缓冲区返回给 **PduR**（参见图 8.1）。

**接收 CopyRxData**

当 **PduR** 调用 [**VdpCmR_CopyRxData**](#7412-vdpcmr_copyrxdata) 时，**VdpCmR** 应将传入的接收数据复制到其接收缓冲区中。

**接收 TpRxIndication**

当 **PduR** 调用 [**VdpCmR_TpRxIndication**](#7413-vdpcmr_tprxindication) 时，**VdpCmR** 应在下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时触发对接收缓冲区的处理。

**接收缓冲区处理**

当请求处理接收缓冲区时，**VdpCmR** 应在 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 中解析并处理接收缓冲区内的 VDP 消息，并在处理后清空接收缓冲区。

**传入的 VDP 请求**

**VdpCmR** 模块应按协议规范处理传入消息，包括以下类型：

* 获取协议版本请求（`MT = 0`）
* 控制消息请求（`MT = 1`）

所有其他 `MT` 值应以协议错误消息（`PEC = 4`）予以响应。

**获取协议版本**

**VdpCmR** 模块应通过将协议版本响应写入数据消息缓冲区来处理传入的获取协议版本请求，并应请求在下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时发送该数据消息缓冲区。

**控制消息类型**

**VdpCmR** 模块应按协议规范处理具有以下命令类型（`CT`）的传入控制消息：

* 添加动态配置（`CT = 0`）
* 移除动态配置（`CT = 1`）
* 激活（`CT = 2`）
* 触发（`CT = 3`）

所有其他 `CT` 值应以协议错误消息（`PEC = 1`（无效选项））予以响应。

**最大 VDP Slot ID**

**VdpCmR** 应忽略大于所配置 **VdpCmRVdpSlotIdCount**（即最大有效 `VDP_SLOT_ID`）的 `VDP_SLOT_ID`。在这种情况下，**VdpCmR** 应针对一个请求中这些 `VDP_SLOT_ID` 中最小的一个，向数据消息缓冲区添加一个错误 VDP Slot ID 超出范围（`EC = 0x77`），并请求在下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时发送该数据消息缓冲区。

#### 6.3.1. DCA 配置

**VdpCmR** 与 DCA Remote 交互，即配置 DCA Remote 并采集其提供的数据。

**DCA Remote 数量**

**VdpCmR** 应与容器 [**VdpCmRDcaRemotes**](#923-vdpcmrdcaremotes) 内配置的 DCA Remote 通信。[**VdpCmRDcaRemotes**](#923-vdpcmrdcaremotes) 内 [**VdpCmRDcaRemote**](#9231-vdpcmrdcaremote) 容器的数量定义 DCA Remote 的数量。

**DCA Remote 名称**

**VdpCmR** 应使用 DCA Remote 的 API 与其通信，具体如第 [7.6.3](#763-可配置接口) 章所述。函数名 `&lt;DcaRemote&gt;_functionXXX`（如 `&lt;DcaRemote&gt;_AddDpDCfg`）的前缀通过外层容器 [**VdpCmRDcaRemote**](#9231-vdpcmrdcaremote) 的名称配置，`&lt;DcaRemote&gt;` 应替换为该名称。

**DCA Remote ID 映射**

**VdpCmR** 应通过包含在 [**VdpCmRDcaRemote**](#9231-vdpcmrdcaremote) 容器内的配置参数 **VdpCmRDcaRemoteId** 实现 DCA Remote ID 与相应 DCA Remote 之间的映射。这样，当从 **PduR** 接收到仅包含一个 DCA Remote ID 的 VDP 消息时，可以调用正确的 DCA Remote 函数。

**DCA Remote ID 未知**

如果 **VdpCmR** 接收到包含未知 DCA Remote ID 的控制消息，则它应将错误 DCA Remote ID 未知（`EC = 0x76`）连同该 DCA Remote ID 追加到数据消息缓冲区，并请求在下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时发送该数据消息缓冲区。

#### 6.3.2. 添加动态配置

如果请求中未给出负载，**VdpCmR** 几乎可以立即响应，只需预先处理协议规范中描述的两个错误情形（缺少 `TCT` 或 `TCT` 已设置）。

**添加动态配置——仅周期传输**

在收到带有标志 `T_CYCLIC` 的添加动态配置请求（`CT = 0`）时，**VdpCmR** 应校验当前未配置周期传输，然后，如果扩展头中给出了 `TCT`，则开始定期发送数据消息。

如果该请求没有进一步的负载，**VdpCmR** 应立即以确认予以响应。

以下需求规定 **VdpCmR** 模块在与 DCA Remote 交互时的行为。

**添加动态配置——DCA Remote 动态配置**

如果添加动态配置请求（`CT = 0`）的负载不为空，**VdpCmR** 应遍历所有 `DCA_REM_DCFG`，并针对每个 `DCA_REM_DCFG` 执行以下步骤，以将信息分发到正确的 DCA Remote：

1. 找到由给定 DCA Remote ID 索引的 DCA Remote。
2. 遍历 `DCA_REM_DP_DCFG_CT` 中的后续数据点动态配置 `DP_DCFG`。
3. (a) 根据 `DP_DCFG` 中包含的信息构造 `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)`，并且
4. (b) 使用所构造的 `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 在已识别的 DCA Remote 上调用 API `&lt;DcaRemote&gt;_AddDpDCfg`。

在以下需求中，词语“构造（**construct**）”表示另有后续需求描述确切的映射。如果使用动词“设置（**set**）”或“包含（**contain**）”，则协议级别的参数值可以直接设置到程序参数中。

**添加动态配置——[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype) 的构造**

为根据 `DP_DCFG` 中包含的信息构造 `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)`，**VdpCmR** 应按如下方式映射 `DP_DCFG` 中的元素：

* `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 中的 `VdpSlotId` 应设置为 `VDP_SLOT_ID`，
* 应使用 `DP_DCFG` 中 `COL` 的信息构造 `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 的 `SamplingMode`，
* 如果给出，则 `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 的 `SamplingCycleTime` 应设置为 `SCT`；如果未给出，则 `SamplingCycleTime` 应设置为 0，
* 应使用 VDP 设置 `SET` 中的 `INIT_ACT` 构造 `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 的 `ActiveState`，
* `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 的 `DcaRemDpDCfgLen` 应设置为 `DCA_REM_DP_DCFG_LEN`，并且
* `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 的 `DcaRemDpDCfg` 应指向包含 `DCA_REM_DP_DCFG` 的内存。

**添加动态配置——采样模式**

为构造 `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 的 `SamplingMode`，应根据协议级别的 `COL` 按如下方式设置：

* 如果 `SCHANGE = 0` 且 `SCYCLIC = 0`，则 `SamplingMode = PCMR_DCA_SAMPLING_MODE_ON_REQUEST`
* 如果 `SCHANGE = 1` 且 `SCYCLIC = 0`，则 `SamplingMode = PCMR_DCA_SAMPLING_MODE_ON_CHANGE`，
* 如果 `SCHANGE = 0` 且 `SCYCLIC = 1`，则 `SamplingMode = PCMR_DCA_SAMPLING_MODE_CYCLIC`
* 如果 `SCHANGE = 1` 且 `SCYCLIC = 1`，则 `SamplingMode = PCMR_DCA_SAMPLING_MODE_CYCLIC_OR_ON_CHANGE`。

**添加动态配置——采样模式**

为构造 `[VdpCmR_Dca_VdpSlotIdDpDCfgPairType](#7233-vdpcmr_dca_vdpslotiddpdcfgpairtype)` 的 `ActiveState`，应根据协议级别的 `SET` 按如下方式设置：

* 如果 `INIT_ACT = 0`，则 `ActiveState = VDPCMR_DCA_DP_INACTIVE`，
* 如果 `INIT_ACT = 1`，则 `ActiveState = VDPCMR_DCA_DP_ACTIVE`。

除此之外，**VdpCmR** 还需要按以下需求所述在内部处理配置的某些部分。

**添加动态配置——VDP 设置**

**VdpCmR** 应实现除每个 `DP_DCFG` 中给出的初始激活状态之外的 VDP 设置处理，并在模块中实现相应的行为，例如时间戳分辨率和持久化。

**添加动态配置——返回的错误**

如果 **VdpCmR** 对 API `&lt;DcaRemote&gt;_AddDpDCfg` 的调用未成功，即未返回 `E_OK`，则 **VdpCmR** 应将由错误码和相关 `VDP_SLOT_ID` 构成的配对追加到添加动态配置响应中。API 的错误码应按如下方式映射到协议级别的错误码：

* `VDPCMR_DCA_E_VDP_SLOT_ID_ALREADY_IN_USE` 映射到 `EC = 0x7A`（不一致错误）
* `VDPCMR_DCA_E_INVALID_DCA_REM_DP_DCFG` 映射到 `EC = 0x04`
* `VDPCMR_DCA_E_DUPLICATE_DCA_REM_DP_DCFG` 映射到 `EC = 0x05`
* `VDPCMR_DCA_E_DP_LIMIT_REACHED` 映射到 `EC = 0x06`
* `VDPCMR_DCA_E_SAMPLING_MODE_CYCLIC_NOT_SUPPORTED` 映射到 `EC = 0x07`
* `VDPCMR_DCA_E_SAMPLING_MODE_ON_CHANGE_NOT_SUPPORTED` 映射到 `EC = 0x08`
* `VDPCMR_DCA_E_SAMPLING_MODE_CYCLIC_AND_ON_CHANGE_NOT_SUPPORTED` 映射到 `EC = 0x09`
* `E_NOT_OK` 映射到 `EC = 0x00`

实现特定的错误码（即 0x40-0x6F）未明确提及，因为在 **VdpCmR** 中的进一步处理是允许的但未标准化。

#### 6.3.3. 移除动态配置

**移除动态配置请求**

**VdpCmR** 模块应校验标志（`T_CYCLIC`）、（`GLOBAL`）和（`DCA`）与负载的组合的有效性，并按照协议规范对无效组合以错误予以响应。

**移除动态配置请求——周期**

如果设置了（`T_CYCLIC`）标志，**VdpCmR** 应移除其内部周期传输设置。

**移除动态配置请求——VDP Slot ID**

如果未设置任何标志或设置了（`T_CYCLIC`）标志，**VdpCmR** 应遍历负载中包含的 `VDP_SLOT_ID`，找到相应的 DCA Remote，并使用该 `VDP_SLOT_ID` 调用 `&lt;DcaRemote&gt;_DeleteDpDCfg`。

**移除动态配置请求——全局**

如果设置了（`GLOBAL`）标志，**VdpCmR** 应对所有现有 DCA 调用 `&lt;DcaRemote&gt;_DeleteAllDpDCfgs`。

**移除动态配置请求——DCA**

如果设置了（`DCA`）标志，**VdpCmR** 应遍历负载中包含的 DCA，并对每个 DCA 调用 `&lt;DcaRemote&gt;_DeleteAllDpDCfgs`。

#### 6.3.4. 激活

**激活状态**

如果激活请求消息中的激活状态（`ACT`）设置为 1，**VdpCmR** 模块应激活采样，否则去激活采样。

**激活请求负载**

**VdpCmR** 模块应解码控制消息负载内以 DDLE 编码包含的所有 `VDP_SLOT_ID`。

**远程 DCA 处的激活**

在收到带负载的激活请求（`CT = 2`）时，**VdpCmR** 应遍历所提供的 `VDP_SLOT_ID`，并

1. 校验该 `VDP_SLOT_ID`，并且
2. 如果校验成功，则以该 `VDP_SLOT_ID` 和消息的激活状态（`ACT`）作为参数，在相应的 DCA Remote 上调用 API `&lt;DcaRemote&gt;_SetDpActivationState`。

**激活请求——VdpCmR 中的校验**

如果在激活请求处理过程中对某个 `VDP_SLOT_ID` 的校验失败，则 **VdpCmR** 应将适当的错误码 `EC`（协议规范中允许用于激活响应的错误码之一）和相关 `VDP_SLOT_ID` 追加到响应的负载中。

**VdpCmR** 还应（如果尚未设置）将响应中的确认标志 `ACK` 设置为 0（不确认）。

此处，解析“相应的 DCA Remote”需要在 **VdpCmR** 中执行。这可以通过简单的查找表来实现，该表在处理添加动态配置或移除动态配置请求时被编辑。

**激活请求——DCA Remote 中的采样错误**

如果使用特定 `VDP_SLOT_ID` 调用 `&lt;DcaRemote&gt;_SetDpActivationState` 返回的不是 `E_OK`，则 **VdpCmR** 应将以下映射的错误码追加到激活响应的负载中

* `E_NOT_OK`：`EC = 0x00`（通用错误）
* `VDPCMR_DCA_E_UNKNOWN_VDP_SLOT_ID`：`EC = 0x7A`（不一致错误）
* 0x40 - 0x6F：`EC` 等于返回值。

以及该 `VDP_SLOT_ID`。

**VdpCmR** 还应（如果尚未设置）将响应中的确认标志 `ACK` 设置为 0（不确认）。

**激活请求——响应**

**VdpCmR** 应仅在请求的全部负载以及 `ACT` 标志已被处理，并且响应负载（如有必要）已构建、包含所有发生的错误之后，才对该激活请求作出响应。

#### 6.3.5. 触发

**触发请求——传输**

在收到带 `TX_TRIG = 1` 的触发请求（`CT = 3`）时，**VdpCmR** 应请求在下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时发送数据消息缓冲区。

如果不包含负载，**VdpCmR** 应立即以无负载的确认（`ACK = 1`）响应。

触发请求中的负载是可选的。如果包含负载，则应按以下需求进行处理。

**触发请求——采样**

在收到带负载的触发请求（`CT = 3`）时，**VdpCmR** 应遍历所提供的 `VDP_SLOT_ID`，并

1. 校验该 `VDP_SLOT_ID`，并且
2. 如果校验成功，则以该 `VDP_SLOT_ID` 作为参数，在相应的 DCA Remote 上调用 API `&lt;DcaRemote&gt;_TriggerDpOneTimeSampling`。

在上述需求中，并不要求采样必须在调用 API `&lt;DcaRemote&gt;_TriggerDpOneTimeSampling` 期间立即发生。允许 DCA Remote 稍后在例如下一主函数周期中进行采样。

VDP 协议规范已充分描述允许的错误码及其用法，因此，只需规定追加错误码这一事实。

**触发请求——采样——VdpCmR 中的校验**

如果在触发请求处理过程中对某个 `VDP_SLOT_ID` 的校验失败，则 **VdpCmR** 应将适当的错误码 `EC`（协议规范中允许用于触发响应的错误码之一）和相关 `VDP_SLOT_ID` 追加到响应的负载中。

**VdpCmR** 还应（如果尚未设置）将响应中的确认标志 `ACK` 设置为 0（不确认）。

此处，解析“相应的 DCA Remote”需要在 **VdpCmR** 中执行。这可以通过简单的查找表来实现，该表在处理添加动态配置或移除动态配置请求时被编辑。

**触发请求——采样——DCA Remote 中的采样错误**

如果使用特定 `VDP_SLOT_ID` 调用 `&lt;DcaRemote&gt;_TriggerDpOneTimeSampling` 返回的不是 `E_OK`，则 **VdpCmR** 应将以下映射的错误码追加到触发响应的负载中

* `E_NOT_OK`：`EC = 0x00`（通用错误）
* `VDPCMR_DCA_E_SAMPLING_ERROR`：`EC = 0x02`（无法触发采样）
* `VDPCMR_DCA_E_UNKNOWN_VDP_SLOT_ID`：`EC = 0x7A`（不一致错误）
* 0x40 - 0x6F：`EC` 等于返回值。

以及该 `VDP_SLOT_ID`。

**VdpCmR** 还应（如果尚未设置）将响应中的确认标志 `ACK` 设置为 0（不确认）。

**触发请求——响应**

**VdpCmR** 应仅在请求的全部负载以及 `TX_TRIG` 标志已被处理，并且响应负载（如有必要）已构建、包含所有发生的错误之后，才对该触发请求作出响应。

### 6.4. 数据点样本的提交

当 DCA Remote 调用 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 时，**VdpCmR** 将所提供的数据适当地存储在大小由配置参数 **VdpCmRTxBufferSize** 决定的数据消息缓冲区中。除此之外，该函数不包含其他功能，除非该特定数据点的传输配置为“采样时（**on sample**）”。

**添加数据点样本**

**VdpCmR** 应能够通过服务 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 接收数据点样本。

如果所有参数均有效，则 **VdpCmR** 应将一个新的数据点样本信息（**Data Point Sample Information**，**DPSI**）添加到数据消息缓冲区，其中该 DPSI 的 `VDP_SLOT_ID` 为 API 调用中的 `vdpslotid`。

如果成功，**VdpCmR** 应返回 `E_OK`。

**添加过大的样本**

如果 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 传入的数据消息大于 **VdpCmRMaxDataLen**，则 **VdpCmR** 应返回 `E_NOT_OK`。

向 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 传入无效参数的情况主要在 [CP_SWS_VdpCmR_01203] 中说明。

**获取当前时间戳**

调用 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 时，**VdpCmR** 应通过 **StbM_GetCurrentTime** 和时基标识符 **VdpCmRStbMSynchronizedTimeBaseRef** 获取当前时间戳。

**消息中的首个数据样本**

当调用 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 且其为上一次数据消息发送后的首个样本时，下一数据消息的参考时间戳 `REF_TS` 应设置为当前时间戳，并且 DPSI 中的相对时间戳 `REF_TS` 应设置为 0。

**消息中的连续数据样本**

当调用 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 且其不是上一次数据消息发送后的首个样本时，相对时间戳 `REF_TS` 应按所要求的分辨率、相对于前一个样本的时间戳计算。

**时基错误**

当 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 内使用的时间戳不同步（可通过时间戳元素 `timeBaseStatus` 确定）时，**VdpCmR** 应在写入数据点之前，向数据消息缓冲区写入时基错误（`EC = 0x72`）。时基错误在每个数据消息缓冲区中只应写入一次。

需要说明的是，差值计算基于绝对时间戳，而非相对时间戳。

**数据**

调用 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 时，DPSI 中的数据长度 `DLEN` 应设置为 `dataLen` 的 DDLE 编码值，并且应从 `ptrData` 读取 `dataLen` 字节并插入 DPSI 的 `DATA` 字段。

数据样本的传输应始终在 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 中异步进行（参见图 8.2）。

**采样时传输**

如果数据点应按采样时方式传输，则对 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 的调用应请求在下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时发送数据消息缓冲区。

#### 6.4.1. 错误处理

大多数可能报告给 DCA Remote 的错误已在 [CP_SWS_VdpCmR_01203] 中充分规定。尤其是对 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 的不成功调用可能以 **VDPCMR_E_BUFFER_FULL** 予以应答；当模块内部数据消息缓冲区已满且需要先发送该缓冲区才能成功调用 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 时，也应使用该返回值。

**AddSample 缓冲区已满**

**VdpCmR** 应始终在数据消息缓冲区中预留空间，以追加一个表明数据消息缓冲区已满的异步错误 `ASYNC_ERR`，即（`EC = 0x74`）。如果剩余缓冲区空间不足以存储随 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 提供的数据样本的下一个 DPSI，则 **VdpCmR** 应将上述异步错误追加到数据消息缓冲区，并请求在下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时发送该缓冲区。

随后 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 应返回 **VDPCMR_E_BUFFER_FULL**。

**最大时间戳长度**

**VdpCmR** 应将 DDLE 编码时间戳的大小限制为配置参数 **VdpCmRMaxRelTimestampLen**。如果编码后的时间戳需要更多字节存储，则 **VdpCmR** 应将时间戳设置为最大时间戳值（所有位均置位）并返回 `E_NOT_OK`。

### 6.5. 异步错误的提交

当 DCA Remote 调用 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 时，**VdpCmR** 向数据消息缓冲区添加一个异步错误。这些错误作为数据点信息的一种特定类型在数据帧内传输。一般而言，该函数与 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 类似，只是其中包含的是错误信息而不是数据点。

**添加异步错误**

**VdpCmR** 应能够通过服务 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 接收异步错误信息。

如果所有参数均有效，则 **VdpCmR** 应将一个新的异步错误信息（`ASYNC_ERR`）添加到数据消息缓冲区，其 `VDP_SLOT_ID` 设置为 API 调用中的 `vdpslotid`。

如果成功，**VdpCmR** 应返回 `E_OK`。

向 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 传入无效参数的情况主要在 [CP_SWS_VdpCmR_01204] 中说明。

**错误信息**

调用 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 时，`ASYNC_ERR` 中的错误信息长度 `ERR_LEN` 应设置为 `errorInfoLen` 的值，并且应从 `ptrErrorInfo` 读取 `errorInfoLen` 字节并插入 `ASYNC_ERR` 的 `ERR_INFO` 字段。

**异步错误已包含**

当调用 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 传入的错误（即 `VDP_SLOT_ID` 与 `errorCode` 的配对）已包含在数据消息缓冲区中时，它不会再次添加该错误，并返回 `E_OK`。

**数据源错误**

当调用 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 且 `errorCode` 为数据源错误（**Data source error**）时，DCA Remote 应将 DDLE 编码的 DCA Remote ID 写入 `ERR_INFO`。

异步错误的传输应始终类似于数据样本，在 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 中异步进行。

#### 6.5.1. 错误处理

大多数可能报告给 DCA Remote 的错误已在 [CP_SWS_VdpCmR_01204] 中充分规定。尤其是对 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 的不成功调用可能以 **VDPCMR_E_BUFFER_FULL** 予以应答；当模块内部数据消息缓冲区已满且需要先发送该缓冲区才能成功调用 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 时，也应使用该返回值。

**AddAsyncError 缓冲区已满**

**VdpCmR** 应始终在下一个待发送数据消息缓冲区中预留空间，以追加一个表明缓冲区已满的异步错误 `ASYNC_ERR`，即（`EC = 0x74`）。如果剩余缓冲区空间不足以存储随 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 提供的错误的下一个 `ASYNC_ERR`，则 **VdpCmR** 应将上述异步错误追加到数据消息缓冲区，并请求在下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时发送该缓冲区。

随后 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 应返回 **VDPCMR_E_BUFFER_FULL**。

### 6.6. 数据消息的传输

本节描述数据消息的传输，该传输仅在 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 中执行。关于如何实现“采样时”传输模式的说明，另请参见上一节中的 [CP_SWS_VdpCmR_00405]。

**周期性调用 [VdpCmR_MainFunction](#751-vdpcmr_mainfunction)**

**VdpCmR** 的函数 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 应以所配置的周期 **VdpCmRMainFunctionPeriod** 周期性调用。

**周期传输**

如果传输模式设置为周期（cyclic），则 **VdpCmR** 应在调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时校验周期时间是否到期。如果到期，**VdpCmR** 应在本次 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 调用中请求发送数据消息。

**超出缓冲区阈值**

调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 时，**VdpCmR** 应检查数据消息缓冲区中是否已填充了达到编译期配置阈值（**VdpCmRTxAutoTransmissionThreshold**）的数据点样本。如果是，则 **VdpCmR** 应在本次 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 调用中请求发送数据消息缓冲区。

**传输与 MTDT**

在 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 中，在检查周期传输模式和缓冲区阈值之后，**VdpCmR** 应检查是否请求了发送数据消息。如果是，则 **VdpCmR** 应校验自上次数据消息传输之后是否至少达到了通过 **VdpCmRMinTxDistanceTime** 配置的最小传输间隔时间（**MTDT**）。如果是，则 **VdpCmR** 应锁定数据消息缓冲区，并使用包含自上次传输以来所有数据样本和异步错误的数据消息缓冲区调用 **PduR_VdpCmRTransmit**（参见图 8.2）。否则，**VdpCmR** 应将数据消息的发送推迟到下一次调用 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction)。

**数据消息缓冲区已锁定**

如果数据消息缓冲区已锁定，**VdpCmR** 应对 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 或 [**VdpCmR_AddAsyncError**](#7332-vdpcmr_addasyncerror) 的任何调用以错误 **VDPCMR_E_BUFFER_BUSY** 予以响应。

**发送时复制数据**

使用 **PduR_VdpCmRTransmit** 开始传输后，**PduR** 将一次或多次调用 [**VdpCmR_CopyTxData**](#7414-vdpcmr_copytxdata)。**VdpCmR** 应将数据消息缓冲区复制到所提供的 PDU 缓冲区中（参见图 8.2）。

**发送确认**

当 **PduR** 针对发送 PDU 调用 [**VdpCmR_TpTxConfirmation**](#7415-vdpcmr_tptxconfirmation) 时，**VdpCmR** 应清空数据消息缓冲区并释放其锁定，而不管 [**VdpCmR_TpTxConfirmation**](#7415-vdpcmr_tptxconfirmation) 的结果如何。

**VdpCmR** 不实现任何错误情形下的重试或服务质量机制。接收侧可以通过序列计数器确定数据包丢失。

### 6.7. 动态配置的持久化

**VdpCmR** 可以持久化数据点的动态配置，以便在启动后（例如复位后）立即开始数据采集。它不会持久化所采集的数据。

**持久化**

**VdpCmR** 应能够有条件地将 `DP_DCFG` 持久化到 NvM 中。

**NvM 块描述符**

由 ECUC 参数 **VdpCmRNvmBlockDescriptor** 引用的 NvM 块描述符应为在 **NvM_ReadBlock**、**NvM_WriteBlock**、**NvM_GetErrorStatus** 或 **NvM_SetRamBlockStatus** 期间处理的块。

**NvM 块名称**

支持的 NvM 块名称应为 `VdpCmR_NvmRomBlockData`。

**读取持久化数据**

**VdpCmR** 应使用函数 **NvM_ReadBlock** 从 NvM 读取持久化的 **VdpCmR** 数据块。

**写入持久化数据**

**VdpCmR** 应使用函数 **NvM_WriteBlock** 将持久化的 **VdpCmR** 数据块写入 NvM。

**获取持久化数据错误状态**

**VdpCmR** 应使用函数 **NvM_GetErrorStatus** 获取与 NvM 块相关的状态和错误信息。

**NvM RAM 块镜像**

在使用 RAM 镜像的情况下，**VdpCmR** 应使用函数 **NvM_SetRamBlockStatus** 更新持久化的 **VdpCmR** 数据块的 RAM 镜像状态。

使用 RAM 镜像是可选的。它可以将数据访问与对 NvM 的慢速访问解耦。此外，它还可以通过减少写访问次数来改善 NvM 的耐久性。

**启用持久化**

如果配置了 ECUC 参数 **VdpCmRNvmBlockDescriptor**，则为 **VdpCmR** 启用持久化。此时，它应持久化每个配置了（`PERSIST`）= 1 的 `DP_DCFG`。

**加载持久化配置**

如果启用了持久化，则在函数 [**VdpCmR_Init**](#731-vdpcmr_init) 中，**VdpCmR** 应加载所持久化的 `DP_DCFG` 条目，并类似于添加动态配置请求那样配置相应的 DCA Remote（参见第 [6.3.2](#632-添加动态配置) 章）。

**加载持久化配置失败**

如果加载持久化配置失败，**VdpCmR** 应在没有任何 `DP_DCFG` 的情况下启动（类似于持久化禁用的情况）。

**存储持久化配置**

如果启用了持久化，**VdpCmR** 应在处理添加动态配置请求之后和/或在 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 中周期性地将（`PERSIST`）= 1 的 `DP_DCFG` 写入 NvM。

### 6.8. 错误分类

文档 [\[3\]](#ref-3)（**General Specification of Basic Software Modules**）的“错误处理（**Error Handling**）”一节详细描述了基础软件的错误处理。首先，它构成了一个包含基础软件模块中可能出现的五类错误的分类方案。

在此基础上，以下各小节规定了相应的具体错误。

#### 6.8.1. 开发错误

**VdpCmR 模块中开发错误的定义**

| 错误类型 | 相关错误码 | 错误值 |
| --- | --- | --- |
| 组件未初始化 | VDPCMR_E_UNINIT | 0x1 |
| 传入的参数无效 | VDPCMR_E_ARG_INVALID | 0x2 |
| 数据长度超过预先配置的数据长度 | VDPCMR_E_DATA_LEN_EXCEEDED | 0x3 |

**VdpCmR 错误：未初始化**

如果为 **VdpCmR** 模块启用了开发错误检测，则当 **VdpCmR** 尚未初始化时，除 [**VdpCmR_Init**](#731-vdpcmr_init) 和 [**VdpCmR_GetVersionInfo**](#732-vdpcmr_getversioninfo) 之外的任何公共 **API** 函数调用都应报告 **DET** 错误 **VDPCMR_E_UNINIT**。

**VdpCmR 错误：无效参数**

如果为 **VdpCmR** 模块启用了开发错误检测，则当使用无效参数（例如 `NULL` 指针）调用 **VdpCmR** 时，任何公共 **API** 函数调用都应报告 **DET** 错误 **VDPCMR_E_ARG_INVALID**。

**VdpCmR 错误：数据长度超出**

如果为 **VdpCmR** 模块启用了开发错误检测，则当传入的数据大于预先配置的数据长度 **VdpCmRMaxDataLen** 时，任何 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 调用都应报告 **DET** 错误 **VDPCMR_E_DATA_LEN_EXCEEDED**。

#### 6.8.2. 运行时错误

没有运行时错误。

#### 6.8.3. 生产错误

没有生产错误。

#### 6.8.4. 扩展生产错误

没有扩展生产错误。

### 6.9. 安全事件

该模块不报告安全事件。

## 7. API规范

### 7.1. 导入的类型

本章列出 **VdpCmR** 包含的所有类型及其所在文件和定义模块。

| 模块 | 头文件 | 导入类型 |
| --- | --- | --- |
| Comtype | ComStack_Types.h | BufReq_ReturnType |
| Comtype | ComStack_Types.h | PduIdType |
| Comtype | ComStack_Types.h | PduInfoType |
| Comtype | ComStack_Types.h | PduLengthType |
| Comtype | ComStack_Types.h | RetryInfoType |
| Comtype | ComStack_Types.h | TpDataStateType |
| NvM | Rte_NvM_Type.h | NvM_BlockIdType |
| NvM | Rte_NvM_Type.h | NvM_RequestResultType |
| StbM | Rte_StbM_Type.h | StbM_SynchronizedTimeBaseType |
| StbM | Rte_StbM_Type.h | StbM_TimeBaseStatusType |
| StbM | Rte_StbM_Type.h | StbM_TimeStampType |
| StbM | Rte_StbM_Type.h | StbM_TimeTupleType |
| StbM | Rte_StbM_Type.h | StbM_UserDataType |
| StbM | StbM.h | StbM_VirtualLocalTimeType |
| Std | Std_Types.h | Std_ReturnType |
| Std | Std_Types.h | Std_VersionInfoType |

### 7.2. 类型定义

#### 7.2.1. VdpCmR_ReturnType

**说明**: **VdpCmR** 模块的 **Std_ReturnType** 覆盖返回值，取值范围：

* **VDPCMR_DCA_E_UNKNOWN_VDP_SLOT_ID**（0x02）：未知 VDP Slot ID。
* **VDPCMR_DCA_E_VDP_SLOT_ID_ALREADY_IN_USE**（0x03）：VDP Slot ID 已被使用。
* **VDPCMR_DCA_E_SAMPLING_ERROR**（0x04）：数据点采样失败。
* **VDPCMR_DCA_E_INVALID_DCA_REM_DP_DCFG**（0x05）：提供的 DCA_REM_DP_DCFG 无效。
* **VDPCMR_DCA_E_DUPLICATE_DCA_REM_DP_DCFG**（0x06）：提供的 DCA_REM_DP_DCFG 已被提交。
* **VDPCMR_DCA_E_DP_LIMIT_REACHED**（0x07）：已达到该 DCA Remote 可配置数据点的最大数量。
* **VDPCMR_DCA_E_SAMPLING_MODE_CYCLIC_NOT_SUPPORTED**（0x08）：不支持周期采样模式。
* **VDPCMR_DCA_E_SAMPLING_MODE_ON_CHANGE_NOT_SUPPORTED**（0x09）：不支持变化时采样模式。
* **VDPCMR_DCA_E_SAMPLING_MODE_CYCLIC_AND_ON_CHANGE_NOT_SUPPORTED**（0x0A）：不支持周期及变化时采样模式。
* **VDPCMR_DCA_E_CUSTOM_ERROR_0**（0x40）：48 个自定义错误中的第一个，可由 DCA 的实现者定义。
* **VDPCMR_DCA_E_CUSTOM_ERROR_47**（0x6F）：48 个自定义错误中的最后一个，可由 DCA 的实现者定义。
* **VDPCMR_E_BUFFER_FULL**（0xA0）：缓冲区已满。
* **VDPCMR_E_BUFFER_BUSY**（0xA1）：缓冲区当前正被访问。
* **VDPCMR_E_RECONFIGURING**（0xA2）：重新配置正在进行中。
* **VDPCMR_E_VDP_SLOT_ID_INVALID**（0xA3）：VDP Slot ID 无效。

可通过 **VdpCmR.h** 获得。

#### 7.2.2. VdpCmR_ConfigType

**说明**: 这是包含 **VdpCmR** 初始化数据的数据结构的类型。种类为结构体（**Structure**），元素为实现特定；元素类型为 `-`；元素注释：初始化数据结构的内容是实现特定的。可通过 **VdpCmR.h** 获得。

由于该类型仅用于符合性目的（即 [**VdpCmR_Init**](#731-vdpcmr_init) 现在根据 SWS_BSW_00050 将指向该类型的指针作为参数），因此如何实现它由开发者自行决定，因为它对 **VdpCmR** 模块没有任何用途。

#### 7.2.3. DCA Remote 类型

本章包含 **VdpCmR** 与 DCA Remote 交互所需的类型定义。

##### 7.2.3.1. VdpCmR_Dca_DpActiveStateEnumType

**说明**: 枚举类型，取值范围：

* **VDPCMR_DCA_DP_INACTIVE**（0x00）：数据点当前不应被自动采样。
* **VDPCMR_DCA_DP_ACTIVE**（0x01）：数据点当前应被自动采样。

该枚举包含数据点可能的激活状态。可通过 **VdpCmR_Externals.h** 获得。

##### 7.2.3.2. VdpCmR_Dca_SamplingModeEnumType

**说明**: 枚举类型，取值范围：

* **VDPCMR_DCA_SAMPLING_MODE_ON_REQUEST**（0x00）：数据通过触发请求（请求时）采样。
* **VDPCMR_DCA_SAMPLING_MODE_CYCLIC**（0x01）：数据周期采样或请求时采样。
* **VDPCMR_DCA_SAMPLING_MODE_ON_CHANGE**（0x02）：数据变化时采样或请求时采样。
* **VDPCMR_DCA_SAMPLING_MODE_CYCLIC_OR_ON_CHANGE**（0x03）：数据周期采样、变化时采样或请求时采样。

该枚举包含 DCA Remote 可能的采样模式。可通过 **VdpCmR_Externals.h** 获得。

##### 7.2.3.3. VdpCmR_Dca_VdpSlotIdDpDCfgPairType

**说明**: 聚合了在 DCA Remote 中配置数据点采样所需的全部信息以及 VdpSlotId。种类为结构体。可通过 **VdpCmR_Externals.h** 获得。

| 元素 | 类型 | 注释 |
| --- | --- | --- |
| DcaRemDpDCfg | uint8* | 指向该数据点的动态配置的指针。 |
| DcaRemDpDCfgLen | uint16 | DcaRemDpDCfg 中内容的长度 |
| SamplingCycleTime | uint16 | 以毫秒为单位的周期时间 |
| ActiveState | [VdpCmR_Dca_DpActiveStateEnumType](#7231-vdpcmr_dca_dpactivestateenumtype) | 数据点的初始激活状态。 |
| SamplingMode | [VdpCmR_Dca_SamplingModeEnumType](#7232-vdpcmr_dca_samplingmodeenumtype) | 指示应如何获取采样模式。 |
| VdpSlotId | uint16 | 可在其上提交样本、并可通过其设置激活和触发的 VdpSlotId。 |

### 7.3. 函数定义

#### 7.3.1. VdpCmR_Init

**说明**: 初始化组件内部表并建立内部缓冲区。服务 ID 0x00。本服务为同步调用，不可重入。参数 configPtr（in）：指向所选配置集的指针；无输入输出参数；无输出参数；无返回值。注意：如果配置了 Nv 块引用，则 NvM 必须在 VdpCmR 初始化之前完成初始化。可通过 **VdpCmR.h** 获得。

```C
void VdpCmR_Init ( const VdpCmR_ConfigType* configPtr )
```

**初始化时的配置指针**

配置指针 ConfigPtr 目前未被使用，因此在调用 **VdpCmR_Init** API 时应将其设置为 **NULL_PTR** 值。

#### 7.3.2. VdpCmR_GetVersionInfo

**说明**: 返回本模块的版本信息。服务 ID 0x01。本服务为同步调用，不可重入。无输入参数；无输入输出参数；输出参数 versionInfo：指向用于存放本模块版本信息的位置的指针；无返回值。可通过 **VdpCmR.h** 获得。

```C
void VdpCmR_GetVersionInfo ( Std_VersionInfoType* versionInfo )
```

#### 7.3.3. 用于 DCA Remote 的 API

本节包含必须由 DCA Remote 调用的 **VdpCmR** 函数。

##### 7.3.3.1. VdpCmR_AddSample

**说明**: DCA Remote 使用该函数将给定数据点的样本添加到数据消息缓冲区。**VdpCmR** 会为样本添加当前时间戳。服务 ID 0x02。本服务为同步调用，不可重入。参数 vdpSlotId（in）：分配给该数据点的 VDP Slot ID；ptrData（in）：指向数据样本数据的指针；dataLen（in）：数据样本数据的长度；无输入输出参数；无输出参数。返回值 Std_ReturnType：**E_OK** 表示未发生错误；**E_NOT_OK** 表示通用错误（将在任何开发错误情形或通用错误下报告）；**VDPCMR_E_BUFFER_FULL** 表示缓冲区已满（丢弃数据或重试）；**VDPCMR_E_BUFFER_BUSY** 表示缓冲区当前正被访问（重试）；**VDPCMR_E_RECONFIGURING** 表示重新配置正在进行中（丢弃数据）；**VDPCMR_E_VDP_SLOT_ID_INVALID** 表示 VDP Slot ID 无效。可通过 **VdpCmR.h** 获得。

```C
Std_ReturnType VdpCmR_AddSample ( uint16 vdpSlotId, const void* ptrData, uint16 dataLen )
```

##### 7.3.3.2. VdpCmR_AddAsyncError

**说明**: DCA Remote 使用该函数将异步错误添加到数据消息缓冲区。服务 ID 0x03。本服务为同步调用，不可重入。参数 vdpSlotId（in）：分配给引起该错误的数据点的 VDP Slot ID；errorCode（in）：应添加的异步错误码；ptrErrorInfo（in）：与该错误关联的错误信息，可以为空指针；errorInfoLen（in）：应追加的错误信息的长度；无输入输出参数；无输出参数。返回值 Std_ReturnType：**E_OK** 表示未发生错误；**E_NOT_OK** 表示将在任何开发错误情形或通用错误下报告；**VDPCMR_E_BUFFER_FULL** 表示缓冲区已满（丢弃数据或重试）；**VDPCMR_E_BUFFER_BUSY** 表示缓冲区当前正被访问（重试）；**VDPCMR_E_RECONFIGURING** 表示重新配置正在进行中（丢弃数据）；**VDPCMR_E_VDP_SLOT_ID_INVALID** 表示 VDP Slot ID 无效。可通过 **VdpCmR.h** 获得。

```C
Std_ReturnType VdpCmR_AddAsyncError ( uint16 vdpSlotId, uint8 errorCode, const uint8* ptrErrorInfo, uint8 errorInfoLen )
```

### 7.4. 回调通知

只有针对 **PduR** 的回调通知。

#### 7.4.1. 用于 PduR 的 API

本节包含 **PduR** 的回调通知。它们由 **PduR** 规定并调用，但由 **VdpCmR** 实现。

##### 7.4.1.1. VdpCmR_StartOfReception

**说明**: 该函数调用指示分段 PDU 的接收开始。服务 ID 0x46。本服务为同步调用，可重入。参数 id（in）：I-PDU 的标识；info（in）：指向 PduInfoType 结构的指针，该结构包含传输协议 I-PDU 接收的首帧或单帧的负载数据（不含协议信息）和负载长度，以及与该 PDU 相关的 MetaData。如果首帧/单帧数据与 MetaData 均不可用，则将该参数设置为 NULL_PTR；TpSduLength（in）：待接收的 N-SDU 的总长度；无输入输出参数；输出参数 bufferSizePtr：接收模块中可用的接收缓冲区，该参数用于在传输协议模块中计算块大小（BS）。返回值 BufReq_ReturnType：**BUFREQ_OK** 表示连接已被接受，bufferSizePtr 指示可用的接收缓冲区，接收继续；如果没有所请求大小的缓冲区，则 bufferSizePtr 应指示接收缓冲区大小为 0；**BUFREQ_E_NOT_OK** 表示连接已被拒绝，接收中止，bufferSizePtr 保持不变；**BUFREQ_E_OVFL** 表示无法提供所需长度的缓冲区，接收中止，bufferSizePtr 保持不变。可通过 **VdpCmR_Externals.h** 获得。

```C
BufReq_ReturnType VdpCmR_StartOfReception ( PduIdType id, const PduInfoType* info, PduLengthType TpSduLength, PduLengthType* bufferSizePtr )
```

##### 7.4.1.2. VdpCmR_CopyRxData

**说明**: 调用该函数向高层提供 I-PDU 段（N-PDU）的已接收数据。每次调用该函数提供 I-PDU 数据的下一部分。剩余缓冲区的大小写入 bufferSizePtr 所指示的位置。服务 ID 0x44。本服务为同步调用，可重入。参数 id（in）：已接收 I-PDU 的标识；info（in）：提供源缓冲区（SduDataPtr）和待复制的字节数（SduLength）。SduLength 为 0 可用于查询高层模块中当前可用的缓冲区大小，此时 SduDataPtr 可为 NULL_PTR；无输入输出参数；输出参数 bufferSizePtr：数据复制后剩余的可用接收缓冲区。返回值 BufReq_ReturnType：**BUFREQ_OK** 表示数据复制成功；**BUFREQ_E_NOT_OK** 表示因发生错误而未复制数据。可通过 **VdpCmR_Externals.h** 获得。

```C
BufReq_ReturnType VdpCmR_CopyRxData ( PduIdType id, const PduInfoType* info, PduLengthType* bufferSizePtr )
```

##### 7.4.1.3. VdpCmR_TpRxIndication

**说明**: 通过 TP API 接收到 I-PDU 后调用，result 指示传输是否成功。服务 ID 0x45。本服务为同步调用，可重入。参数 id（in）：已接收 I-PDU 的标识；result（in）：**E_OK** 表示 PDU 已接收；**E_NOT_OK** 表示 PDU 接收失败；无输入输出参数；无输出参数；无返回值。可通过 **VdpCmR_Externals.h** 获得。

```C
void VdpCmR_TpRxIndication ( PduIdType id, Std_ReturnType result )
```

##### 7.4.1.4. VdpCmR_CopyTxData

**说明**: 调用该函数以获取 I-PDU 段（N-PDU）的发送数据。除非 `retry->TpDataState` 为 `TP_DATARETRY`，否则每次调用该函数提供 I-PDU 数据的下一部分；在后一种情况下，函数从 `retry->TxTpDataCnt` 所指示的当前位置偏移处重新开始复制数据。剩余数据的大小写入 availableDataPtr。服务 ID 0x43。本服务为同步调用，可重入。参数 id（in）：已发送 I-PDU 的标识；info（in）：提供目标缓冲区（SduDataPtr）和待复制的字节数（SduLength）。如果可用发送数据不足，上层模块不复制任何数据并返回 **BUFREQ_E_BUSY**，下层模块可重试该调用。SduLength 为 0 可用于指示 retry 参数中的状态变化，或查询上层模块中当前可用的数据量，此时 SduDataPtr 可为 NULL_PTR；retry（in）：该参数用于确认已发送数据，或在传输问题后重传数据。如果 retry 参数为 NULL_PTR，则表示发送数据在复制后可立即从缓冲区中移除；否则，retry 参数必须指向有效的 RetryInfoType 元素。如果 TpDataState 指示 `TP_CONFPENDING`，则先前复制的数据必须保留在 TP 缓冲区中，以便进行错误恢复。`TP_DATACONF` 表示在此调用之前复制的所有数据均已确认，可从 TP 缓冲区中移除；本次 API 调用复制的数据除外，它将在稍后得到确认。`TP_DATARETRY` 表示本次 API 调用应复制先前复制的数据，以从错误中恢复；此时 TxTpDataCnt 指定距当前数据复制位置的字节偏移；无输入输出参数；输出参数 availableDataPtr：指示上层模块 Tx 缓冲区中可用的剩余字节数。支持动态负载长度的 TP 模块（例如 FrIsoTp）可使用 availableDataPtr 确定后续 CF 的大小。返回值 BufReq_ReturnType：**BUFREQ_OK** 表示已按要求将数据完整复制到发送缓冲区；**BUFREQ_E_BUSY** 表示由于所需发送数据量不可用，请求无法满足，下层模块可稍后重试该调用，未复制任何数据；**BUFREQ_E_NOT_OK** 表示数据未被复制，请求失败。可通过 **VdpCmR_Externals.h** 获得。

```C
BufReq_ReturnType VdpCmR_CopyTxData ( PduIdType id, const PduInfoType* info, const RetryInfoType* retry, PduLengthType* availableDataPtr )
```

##### 7.4.1.5. VdpCmR_TpTxConfirmation

**说明**: 在 I-PDU 通过其网络发送之后调用该函数，result 指示传输是否成功。服务 ID 0x48。本服务为同步调用，可重入。参数 id（in）：已发送 I-PDU 的标识；result（in）：**E_OK** 表示 PDU 已发送；**E_NOT_OK** 表示 PDU 发送失败；无输入输出参数；无输出参数；无返回值。可通过 **VdpCmR_Externals.h** 获得。

```C
void VdpCmR_TpTxConfirmation ( PduIdType id, Std_ReturnType result )
```

### 7.5. 调度函数

这些函数由基础软件调度器直接调用。以下函数不应有返回值，也不应有参数。所有函数都应不可重入。

#### 7.5.1. VdpCmR_MainFunction

**说明**: 该周期主函数处理传入请求、传出响应和数据消息。服务 ID 0x22。本函数由基础软件调度器直接调用，无参数、无返回值。可通过 **VdpCmR.h** 获得。

```C
void VdpCmR_MainFunction ( void )
```

### 7.6. 期望接口

本章列出需要从其他模块获取的所有接口。

#### 7.6.1. 必需接口

本节定义履行模块核心功能所需的所有接口。

| API 函数 | 头文件 | 描述 |
| --- | --- | --- |
| PduR_VdpCmRTransmit | PduR_VdpCmR.h | 请求发送一个 PDU。 |
| StbM_GetCurrentTime | StbM.h | 返回时间元组（本地时间、全局时间和时基状态）以及用户数据详情。注意：该 API 应在锁定中断/在独占区内调用，以避免中断（即避免函数返回时时间戳已过期的风险）。 |

#### 7.6.2. 可选接口

本节定义履行模块可选功能所需的所有接口。

| API 函数 | 头文件 | 描述 |
| --- | --- | --- |
| Det_ReportError | Det.h | 上报开发错误的服务。 |
| NvM_GetErrorStatus | NvM.h | 读取与块相关的错误/状态信息的服务。 |
| NvM_ReadBlock | NvM.h | 将 NV 块的数据复制到其对应 RAM 块的服务。 |
| NvM_SetRamBlockStatus | NvM.h | 用于设置永久 RAM 块的 RAM 块状态或 NVRAM 块显式同步状态的服务。 |
| NvM_WriteBlock | NvM.h | 将 RAM 块的数据复制到其对应 NV 块的服务。 |

#### 7.6.3. 可配置接口

本节列出目标函数可被配置的所有接口。目标函数通常是回调函数。这类接口的名称不是固定的，因为它们是可配置的。

从 **VdpCmR** 到 DCA Remote 的接口是可配置的。**API** 由 **VdpCmR** 规定，其实现需要在特定的 DCA Remote 中完成。

`&lt;DcaRemote&gt;` 应替换为外层容器 [**VdpCmRDcaRemote**](#9231-vdpcmrdcaremote) 的已配置名称。

##### 7.6.3.1. &lt;DcaRemote&gt;_AddDpDCfg

**说明**: **VdpCmR** 使用该函数向 DCA Remote 添加新的动态配置。本服务为同步调用，不可重入。参数 ptrVdpSlotIdDCfgPair（in）：包含 VDP Slot ID 及其相应的数据点配置；无输入输出参数；无输出参数。返回值 Std_ReturnType：允许 **E_OK**、**E_NOT_OK**、**VDPCMR_DCA_E_VDP_SLOT_ID_ALREADY_IN_USE**、**VDPCMR_DCA_E_INVALID_DCA_REM_DP_DCFG**、**VDPCMR_DCA_E_DUPLICATE_DCA_REM_DP_DCFG**、**VDPCMR_DCA_E_DP_LIMIT_REACHED**、**VDPCMR_DCA_E_SAMPLING_MODE_CYCLIC_NOT_SUPPORTED**、**VDPCMR_DCA_E_SAMPLING_MODE_ON_CHANGE_NOT_SUPPORTED**、**VDPCMR_DCA_E_SAMPLING_MODE_CYCLIC_AND_ON_CHANGE_NOT_SUPPORTED**、**VDPCMR_DCA_E_CUSTOM_ERROR_0** .. **VDPCMR_DCA_E_CUSTOM_ERROR_47**。可通过 **&lt;DcaRemote&gt;.h** 获得。

```C
Std_ReturnType <DcaRemote>_AddDpDCfg ( const VdpCmR_Dca_VdpSlotIdDpDCfgPairType* ptrVdpSlotIdDCfgPair )
```

##### 7.6.3.2. &lt;DcaRemote&gt;_SetDpActivationState

**说明**: **VdpCmR** 使用该函数激活或去激活 DCA Remote 中的数据点。本服务为同步调用，不可重入。参数 vdpSlotId（in）：应被激活或去激活的数据点的 VDP Slot ID；activeState（in）：指示采样应开始还是停止；无输入输出参数；无输出参数。返回值 Std_ReturnType：允许 **E_OK**、**E_NOT_OK**、**VDPCMR_DCA_E_UNKNOWN_VDP_SLOT_ID**、**VDPCMR_DCA_E_CUSTOM_ERROR_0** .. **VDPCMR_DCA_E_CUSTOM_ERROR_47**。可通过 **&lt;DcaRemote&gt;.h** 获得。

```C
Std_ReturnType <DcaRemote>_SetDpActivationState ( uint16 vdpSlotId, VdpCmR_Dca_DpActiveStateEnumType activeState )
```

##### 7.6.3.3. &lt;DcaRemote&gt;_TriggerDpOneTimeSampling

**说明**: **VdpCmR** 使用该函数触发 DCA Remote 中数据点的一次采样。本服务为同步调用，不可重入。参数 vdpSlotId（in）：应被采样一次的数据点的 VDP Slot ID；无输入输出参数；无输出参数。返回值 Std_ReturnType：允许 **E_OK**、**E_NOT_OK**、**VDPCMR_DCA_E_UNKNOWN_VDP_SLOT_ID**、**VDPCMR_DCA_E_SAMPLING_ERROR**。可通过 **&lt;DcaRemote&gt;.h** 获得。

```C
Std_ReturnType <DcaRemote>_TriggerDpOneTimeSampling ( uint16 vdpSlotId )
```

##### 7.6.3.4. &lt;DcaRemote&gt;_DeleteDpDCfg

**说明**: **VdpCmR** 使用该函数移除 DCA Remote 中的一个数据点。本服务为同步调用，不可重入。参数 vdpSlotId（in）：应被移除的数据点的 VDP Slot ID；无输入输出参数；无输出参数；无返回值。可通过 **&lt;DcaRemote&gt;.h** 获得。

```C
void <DcaRemote>_DeleteDpDCfg ( uint16 vdpSlotId )
```

##### 7.6.3.5. &lt;DcaRemote&gt;_DeleteAllDpDCfgs

**说明**: **VdpCmR** 使用该函数从 DCA Remote 中移除所有数据点。本服务为同步调用，不可重入。无输入参数；无输入输出参数；无输出参数；无返回值。可通过 **&lt;DcaRemote&gt;.h** 获得。

```C
void <DcaRemote>_DeleteAllDpDCfgs ( void )
```

### 7.7. 服务接口

没有服务接口。

## 8. 时序图

以下时序图展示一个通信示例序列：其中 `&lt;DcaRemote&gt;_AddDpDCfg` 从 **PduR** 传递到 **VdpCmR**，再从 **VdpCmR** 传递到 DCA Remote。

![Figure9-1.png](Figure9-1.png)

图 8.1：从 **PduR** 经 **VdpCmR** 到 DCA Remote 的通信示例。

以下时序图展示一个通信示例序列：其中数据样本通过 [**VdpCmR_AddSample**](#7331-vdpcmr_addsample) 从不同 DCA Remote 传递到 **VdpCmR**。随后在 [**VdpCmR_MainFunction**](#751-vdpcmr_mainfunction) 调用中，它将该数据消息传递给 **PduR**。

![Figure9-2.png](Figure9-2.png)

图 8.2：从 DCA Remote 经 **VdpCmR** 到 **PduR** 的通信示例。

## 9. 配置规范

本章定义配置参数及其向容器的聚簇。为支持规范，9.1 节描述基础内容。

9.2 节规定 **VdpCmR** 模块的结构（容器）及其参数。

9.3 节规定 **VdpCmR** 模块的发布信息。

### 9.1. 如何阅读本章

有关详细信息，请参见 [\[3\]](#ref-3) 第 10.1 章“配置规范简介”。

### 9.2. 容器和配置参数

以下各小节汇总了全部配置参数。参数的详细含义见第 [6](#6-功能规格) 章和第 [7](#7-api规范) 章。

#### 9.2.1. VdpCmR

图 9.1：VdpCmR

![Figure10-1.png](Figure10-1.png)

| SWS 条目 | [ECUC_VdpCmR_00001] |
| --- | --- |
| 模块名称 | VdpCmR |
| 描述 | 车辆数据协议是一种以低计算开销和低内存占用在 ECU 上采集数据的协议。该模块用于对其进行配置。 |
| Post-Build 变体支持 | false |
| 支持的配置变体 | VARIANT-PRE-COMPILE |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| VdpCmRCsl | 1 | 该容器规定通信与安全层。 |
| VdpCmRDcaRemotes | 1 | 该容器规定 ECU 上应通过编译期配置路径连接到 VdpCmR 的每个 DCA Remote |
| VdpCmRGeneral | 1 | 该容器规定 VdpCmR 的通用参数。 |

#### 9.2.2. VdpCmRGeneral

图 9.2：VdpCmRGeneral

![Figure10-2.png](Figure10-2.png)

| SWS 条目 | [ECUC_VdpCmR_00002] |
| --- | --- |
| 容器名称 | VdpCmRGeneral |
| 父容器 | VdpCmR |
| 描述 | 该容器规定 VdpCmR 的通用参数。 |
| 多重性 | 1 |

| SWS 条目 | [ECUC_VdpCmR_00012] |
| --- | --- |
| 参数名称 | VdpCmRDevErrorDetect |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定是否启用开发错误检测。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 默认值 | true |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00009] |
| --- | --- |
| 参数名称 | VdpCmRMainFunctionPeriod |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定主函数的周期，单位为秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0.01 .. 1] |
| 默认值 | 0.01 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00005] |
| --- | --- |
| 参数名称 | VdpCmRMaxDataLen |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定数据消息中数据字段的最大长度（字节）。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 1 .. 16383 |
| 默认值 | 8 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00011] |
| --- | --- |
| 参数名称 | VdpCmRMaxDcaRemDpDCfgLen |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定 DCA Remote 数据点配置字段的最大长度（字节）。注意：该参数会影响 RAM 使用量。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 1 .. 16383 |
| 默认值 | 1 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00010] |
| --- | --- |
| 参数名称 | VdpCmRMaxRelTimestampLen |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定相对时间戳的最大可编码长度（字节）。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 1 .. 6 |
| 默认值 | 6 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00013] |
| --- | --- |
| 参数名称 | VdpCmRMinTxDistanceTime |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定最小传输间隔时间，即两个连续 VDP 数据消息之间必须经过的最小时间。注意：该参数直接限制由 VdpCmR 产生的总线负载。如果配置过高，可能会导致数据丢失。单位：秒。 |
| 多重性 | 1 |
| 类型 | EcucFloatParamDef |
| 取值范围 | [0 .. 60] |
| 默认值 | 0.01 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00014] |
| --- | --- |
| 参数名称 | VdpCmRRxBufferSize |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定接收缓冲区的大小（字节）。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 256 .. 4096 |
| 默认值 | 1024 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00008] |
| --- | --- |
| 参数名称 | VdpCmRTxAutoTransmissionThreshold |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数定义请求自动传输时数据消息缓冲区的阈值（百分比）。即每当超过该阈值时，组件将尽快发起缓冲区的传输。取决于具体设置，该参数可以防止数据丢失。注意：建议根据 DCA Remote 的预期吞吐量设置该参数。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 25 .. 100 |
| 默认值 | 90 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00007] |
| --- | --- |
| 参数名称 | VdpCmRTxBufferSize |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定发送缓冲区的大小（字节）。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 512 .. 4096 |
| 默认值 | 1024 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00006] |
| --- | --- |
| 参数名称 | VdpCmRVdpSlotIdCount |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定可同时配置的 VDP Slot ID 的最大数量。注意：VDP Slot ID 16383 始终保留用于错误处理。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 1 .. 16382 |
| 默认值 | 127 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00016] |
| --- | --- |
| 参数名称 | VdpCmRNvmBlockDescriptor |
| 父容器 | VdpCmRGeneral |
| 描述 | 该引用用于加载和存储 VdpCmR 模块的非易失性数据。支持的 NvM 块名称为：VdpCmR_NvmRomBlockData |
| 多重性 | 0..1 |
| 类型 | 对 NvMBlockDescriptor 的符号名引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00015] |
| --- | --- |
| 参数名称 | VdpCmRStbMSynchronizedTimeBaseRef |
| 父容器 | VdpCmRGeneral |
| 描述 | 该参数规定 VdpCmR 的 StbM 同步时基引用。 |
| 多重性 | 1 |
| 类型 | 对 StbMSynchronizedTimeBase 的符号名引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

#### 9.2.3. VdpCmRDcaRemotes

图 9.3：VDP-CM Remote DCA

![Figure10-3.png](Figure10-3.png)

| SWS 条目 | [ECUC_VdpCmR_00003] |
| --- | --- |
| 容器名称 | VdpCmRDcaRemotes |
| 父容器 | VdpCmR |
| 描述 | 该容器规定 ECU 上应通过编译期配置路径连接到 VdpCmR 的每个 DCA Remote |
| 多重性 | 1 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| VdpCmRDcaRemote | 1..* | 该容器规定一个 DCA Remote 实体的通用参数。请注意，该容器的实际多重性也定义 DCA Remote 的数量。该容器的 shortName 应用于区分 DCA Remote 的可配置接口。 |

##### 9.2.3.1. VdpCmRDcaRemote

| SWS 条目 | [ECUC_VdpCmR_00018] |
| --- | --- |
| 容器名称 | VdpCmRDcaRemote |
| 父容器 | VdpCmRDcaRemotes |
| 描述 | 该容器规定一个 DCA Remote 实体的通用参数。请注意，该容器的实际多重性也定义 DCA Remote 的数量。该容器的 shortName 应用于区分 DCA Remote 的可配置接口。 |
| 多重性 | 1..* |
| Post-Build 变体多重性 | false |

| SWS 条目 | [ECUC_VdpCmR_00019] |
| --- | --- |
| 参数名称 | VdpCmRDcaRemoteId |
| 父容器 | VdpCmRDcaRemote |
| 描述 | 该参数规定 DCA Remote ID |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 1 .. 16383 |
| 默认值 | - |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

#### 9.2.4. VdpCmRCsl

图 9.4：VDP-CM Remote Csl

![Figure10-4.png](Figure10-4.png)

[SWS_VdpCmR_CONSTR_00001] VdpCmRCslTxPdu.VdpCmRCslTxPduRef 的限制：VdpCmRCslTxPdu.VdpCmRCslTxPduRef 的唯一有效目标是由 GeneralPurposeIPdu 派生且其 category 属性设置为值 VDP 的 Pdu。

[SWS_VdpCmR_CONSTR_00002] VdpCmRCslRxPdu.VdpCmRCslRxPduRef 的限制：VdpCmRCslRxPdu.VdpCmRCslRxPduRef 的唯一有效目标是由 GeneralPurposeIPdu 派生且其 category 属性设置为值 VDP 的 Pdu。

| SWS 条目 | [ECUC_VdpCmR_00004] |
| --- | --- |
| 容器名称 | VdpCmRCsl |
| 父容器 | VdpCmR |
| 描述 | 该容器规定通信与安全层。 |
| 多重性 | 1 |

**包含的容器**

| 容器名称 | 多重性 | 作用域/依赖 |
| --- | --- | --- |
| VdpCmRCslRxPdu | 1 | 该容器规定通用接收消息。 |
| VdpCmRCslSecuredTxPdu | 0..1 | 该容器规定安全发送消息。 |
| VdpCmRCslTxPdu | 1 | 该容器规定通用发送消息。 |

##### 9.2.4.1. VdpCmRCslTxPdu

| SWS 条目 | [ECUC_VdpCmR_00025] |
| --- | --- |
| 容器名称 | VdpCmRCslTxPdu |
| 父容器 | VdpCmRCsl |
| 描述 | 该容器规定通用发送消息。 |
| 多重性 | 1 |

| SWS 条目 | [ECUC_VdpCmR_00026] |
| --- | --- |
| 参数名称 | VdpCmRCslTxHandleId |
| 父容器 | VdpCmRCslTxPdu |
| 描述 | 该 Pdu 的符号句柄，在 VdpCmR 上下文中必须唯一。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00027] |
| --- | --- |
| 参数名称 | VdpCmRCslTxPduRef |
| 父容器 | VdpCmRCslTxPdu |
| 描述 | 对“全局”Pdu 结构的引用，以允许 COM-Stack 中句柄 ID 的统一。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

##### 9.2.4.2. VdpCmRCslRxPdu

| SWS 条目 | [ECUC_VdpCmR_00022] |
| --- | --- |
| 容器名称 | VdpCmRCslRxPdu |
| 父容器 | VdpCmRCsl |
| 描述 | 该容器规定通用接收消息。 |
| 多重性 | 1 |

| SWS 条目 | [ECUC_VdpCmR_00023] |
| --- | --- |
| 参数名称 | VdpCmRCslRxHandleId |
| 父容器 | VdpCmRCslRxPdu |
| 描述 | 该 Pdu 的符号句柄，在 VdpCmR 上下文中必须唯一。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00024] |
| --- | --- |
| 参数名称 | VdpCmRCslRxPduRef |
| 父容器 | VdpCmRCslRxPdu |
| 描述 | 对“全局”Pdu 结构的引用，以允许 COM-Stack 中句柄 ID 的统一。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

##### 9.2.4.3. VdpCmRCslSecuredTxPdu

| SWS 条目 | [ECUC_VdpCmR_00028] |
| --- | --- |
| 容器名称 | VdpCmRCslSecuredTxPdu |
| 父容器 | VdpCmRCsl |
| 描述 | 该容器规定安全发送消息。 |
| 多重性 | 0..1 |

| SWS 条目 | [ECUC_VdpCmR_00029] |
| --- | --- |
| 参数名称 | VdpCmRCslSecuredTxHandleId |
| 父容器 | VdpCmRCslSecuredTxPdu |
| 描述 | 该 Pdu 的符号句柄，在 VdpCmR 上下文中必须唯一。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 取值范围 | 0 .. 65535 |
| 默认值 | - |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

| SWS 条目 | [ECUC_VdpCmR_00030] |
| --- | --- |
| 参数名称 | VdpCmRCslSecuredTxPduRef |
| 父容器 | VdpCmRCslSecuredTxPdu |
| 描述 | 对“全局”Pdu 结构的引用，以允许 COM-Stack 中句柄 ID 的统一。 |
| 多重性 | 1 |
| 类型 | 对 Pdu 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 作用域/依赖 | - |

### 9.3. 发布信息

有关详细信息，请参见 [\[3\]](#ref-3) 第 10.3 章“发布信息”。

## 10. 引用的元类

为完整起见，本章包含一组类表，表示在本文档上下文中提及、但未直接包含在具体元模型语义描述范围内的元类（**meta-class**）。

本章为生成内容。

### 10.1. EcucReferenceDef

| 类 | `EcucReferenceDef` |
| --- | --- |
| 说明 | 规定 ECU 配置描述中参数容器之间的引用。此类仅由 **AUTOSAR Classic Platform** 使用。 |
| 基类 | `ARObject`、`AtpDefinition`、`EcucAbstractInternalReferenceDef`、`EcucAbstractReferenceDef`、`EcucCommonAttributes`、`EcucDefinitionElement`、`Identifiable`、`MultilanguageReferrable`、`Referrable` |
| 聚合自 | `EcucDestinationUriPolicy.reference`、`EcucParamConfContainerDef.reference` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `destination` | `EcucContainerDef` | 0..1 | ref | 仅允许将一个参数容器的引用作为目标。构造型：`atpUriDef` |

### 10.2. GeneralPurposeIPdu

| 类 | `GeneralPurposeIPdu` |
| --- | --- |
| 说明 | 该元素用于由 **PduR** 路由的、不带属性的 **AUTOSAR** Pdu。请注意，此类 Pdu 的类别名称在 **AUTOSAR** 系统模板中已标准化。标签：`atp.recommendedPackage=Pdus` |
| 基类 | `ARElement`、`ARObject`、`CollectableElement`、`FibexElement`、`IPdu`、`Identifiable`、`MultilanguageReferrable`、`PackageableElement`、`Pdu`、`Referrable`、`UploadableDesignElement`、`UploadablePackageElement` |
| 聚合自 | `ARPackage.element` |

### 10.3. Identifiable（抽象）

| 类 | `Identifiable`（抽象） |
| --- | --- |
| 说明 | 该类（在命名空间边界内）可通过其标识符被引用。此外，Identifiable 是显著构成 **AUTOSAR** 描述整体结构的对象。特别是，Identifiable 可以包含 Identifiable。 |
| 基类 | `ARObject`、`MultilanguageReferrable`、`Referrable` |
| 子类 | `ARPackage`、`AbstractDoIpLogicAddressProps`、`AbstractEvent`、`AbstractImplementationDataTypeElement`、`AbstractSecurityEventFilter`、`AbstractSecurityIdsmInstanceFilter`、`AbstractServiceInstance`、`AppOsTaskProxyToEcuTaskProxyMapping`、`ApplicationEndpoint`、`ApplicationError`、`ApplicationPartitionToEcuPartitionMapping`、`AppliedStandard`、`AsynchronousServerCallResultPoint`、`AtpBlueprint`、`AtpBlueprintable`、`AtpClassifier`、`AtpFeature`、`AutosarOperationArgumentInstance`、`AutosarVariableInstance`、`BinaryManifestAddressableObject`、`BinaryManifestItemDefinition`、`BinaryManifestResource`、`BinaryManifestResourceDefinition`、`BlockState`、`BswInternalTriggeringPoint`、`BswModuleDependency`、`BuildActionEntity`、`BuildActionEnvironment`、`CanTpAddress`、`CanTpChannel`、`CanTpNode`、`Chapter`、`ClientIdDefinition`、`ClientServerOperation`、`Code`、`CollectableElement`、`ComManagementMapping`、`CommConnectorPort`、`CommunicationConnector`、`CommunicationController`、`Compiler`、`ConsistencyNeeds`、`ConsumedEventGroup`、`CouplingElementAbstractDetails`、`CouplingPort`、`CouplingPortAbstractShaper`、`CouplingPortStructuralElement`、`CpSoftwareClusterResource`、`CpSoftwareClusterResourceToApplicationPartitionMapping`、`CpSoftwareClusterToApplicationPartitionMapping`、`CpSoftwareClusterToEcuInstanceMapping`、`CpSoftwareClusterToResourceMapping`、`CryptoServiceMapping`、`CyclicHandlingComDataToOsTaskProxyMapping`、`DataPrototypeGroup`、`DataPrototypeTransformationPropsIdent`、`DataTransformation`、`DdsAbstractServiceInstanceElementCp`、`DdsCpDomain`、`DdsCpPartition`、`DdsCpQosProfile`、`DdsCpTopic`、`DependencyOnArtifact`、`DiagEventDebounceAlgorithm`、`DiagnosticAuthTransmitCertificateEvaluation`、`DiagnosticConnectedIndicator`、`DiagnosticDataElement`、`DiagnosticDebounceAlgorithmProps`、`DiagnosticExtendedDataRecordElement`、`DiagnosticFunctionInhibitSource`、`DiagnosticParameterElement`、`DiagnosticRoutineSubfunction`、`DltApplication`、`DltArgument`、`DltArgumentProps`、`DltLogChannel`、`DltMessage`、`DoIpInterface`、`DoIpLogicAddress`、`DoIpRoutingActivation`、`ECUMapping`、`EOCExecutableEntityRefAbstract`、`EcuPartition`、`EcuPartitionToCoreMapping`、`EcucContainerValue`、`EcucDefinitionElement`、`EcucDestinationUriDef`、`EcucEnumerationLiteralDef`、`EcucQuery`、`EcucValidationCondition`、`EthernetWakeupSleepOnDatalineConfig`、`EventHandler`、`ExclusiveArea`、`ExecutableEntity`、`ExecutionTime`、`FMAttributeDef`、`FMFeatureMapAssertion`、`FMFeatureMapCondition`、`FMFeatureMapElement`、`FMFeatureRelation`、`FMFeatureRestriction`、`FMFeatureSelection`、`FlatInstanceDescriptor`、`FlexrayArTpNode`、`FlexrayTpConnectionControl`、`FlexrayTpNode`、`FlexrayTpPduPool`、`FrameTriggering`、`GeneralParameter`、`GlobalTimeGateway`、`GlobalTimeMaster`、`GlobalTimeSlave`、`HeapUsage`、`HwAttributeDef`、`HwAttributeLiteralDef`、`HwPin`、`HwPinGroup`、`IEEE1722TpAcfBus`、`IEEE1722TpAcfBusPart`、`IPSecRule`、`IPv6ExtHeaderFilterList`、`ISignalToIPduMapping`、`ISignalTriggering`、`IdentCaption`、`ImpositionTime`、`InternalTriggeringPoint`、`J1939Node`、`J1939SharedAddressCluster`、`J1939TpNode`、`Keyword`、`LifeCycleState`、`LinScheduleTable`、`LinTpNode`、`Linker`、`MacAddressVlanMembership`、`MacMulticastGroup`、`MacSecKayParticipant`、`McDataInstance`、`MemorySection`、`ModeDeclaration`、`ModeDeclarationMapping`、`ModeSwitchPoint`、`ModeSwitchSenderComSpecProps`、`NetworkEndpoint`、`NmCluster`、`NmEcu`、`NmNode`、`NvBlockDescriptor`、`PackageableElement`、`ParameterAccess`、`PduActivationRoutingGroup`、`PduToFrameMapping`、`PduTriggering`、`PerInstanceMemory`、`PhysicalChannel`、`PortElementToCommunicationResourceMapping`、`PortGroup`、`PortInterfaceMapping`、`QueuedReceiverComSpecProps`、`ResourceConsumption`、`RootSwCompositionPrototype`、`RptComponent`、`RptContainer`、`RptExecutableEntity`、`RptExecutableEntityEvent`、`RptExecutionContext`、`RptProfile`、`RptServicePoint`、`RteEventInCompositionSeparation`、`RteEventInCompositionToOsTaskProxyMapping`、`RteEventInSystemSeparation`、`RteEventInSystemToOsTaskProxyMapping`、`RunnableEntityGroup`、`SdgAttribute`、`SdgClass`、`SecOcJobRequirement`、`SecureCommunicationAuthenticationProps`、`SecureCommunicationFreshnessProps`、`SecurityEventContextDataElement`、`SecurityEventContextProps`、`ServerCallPoint`、`ServerComSpecProps`、`ServiceNeeds`、`SignalServiceTranslationElementProps`、`SignalServiceTranslationEventProps`、`SignalServiceTranslationProps`、`SocketAddress`、`SomeipTpChannel`、`StackUsage`、`StaticSocketConnection`、`StructuredReq`、`SwGenericAxisParamType`、`SwServiceArg`、`SwcServiceDependency`、`SwcToApplicationPartitionMapping`、`SwcToEcuMapping`、`SwcToImplMapping`、`SwitchAsynchronousTrafficShaperGroupEntry`、`SwitchAtsInstanceEntry`、`SwitchFlowMeteringEntry`、`SwitchStreamFilterActionDestPortModification`、`SwitchStreamFilterEntry`、`SwitchStreamFilterRule`、`SwitchStreamGateEntry`、`SwitchStreamIdentification`、`SystemMapping`、`SystemSignalGroupToCommunicationResourceMapping`、`SystemSignalToCommunicationResourceMapping`、`TDCpSoftwareClusterMapping`、`TDCpSoftwareClusterResourceMapping`、`TcpOptionFilterList`、`TimingClock`、`TimingClockSyncAccuracy`、`TimingCondition`、`TimingConstraint`、`TimingDescription`、`TimingExtensionResource`、`TimingModeInstance`、`TlsCryptoCipherSuite`、`TlsCryptoCipherSuiteProps`、`Topic1`、`TpAddress`、`TraceableTable`、`TraceableText`、`TracedFailure`、`TransformationISignalPropsIdent`、`TransformationProps`、`TransformationTechnology`、`Trigger`、`VariableAccess`、`VariationPointProxy`、`ViewMap`、`VlanConfig`、`WaitPoint` |

| 属性 | 类型 | 多重性 | 类别 | 注意 |
| --- | --- | --- | --- | --- |
| `adminData` | `AdminData` | 0..1 | aggr | 表示可标识对象的管理数据。构造型：`atpSplitable`；标签：`atp.Splitkey=adminData`，`xml.sequenceOffset=-40` |
| `annotation` | `Annotation` | * | aggr | 在定义模型元素时提供附加说明的可能性（例如 ECU 配置参数值）。这些内容并非用作文档，而只是设计说明。标签：`xml.sequenceOffset=-25` |
| `category` | `CategoryString` | 0..1 | attr | 类别是使 Identifiable 语义专门化的关键字。它影响属性的预期存在性和约束的适用性。标签：`xml.sequenceOffset=-50` |
| `desc` | `MultiLanguageOverviewParagraph` | 0..1 | aggr | 表示所讨论对象的一般性简要（一段）描述。仅一段！Desc 用于汇总到概览表中。该属性有助于人类读者识别所讨论的对象。更详细的文档（特别是关于对象如何构建或使用）应放入 "introduction"。标签：`xml.sequenceOffset=-60` |
| `introduction` | `DocumentationBlock` | 0..1 | aggr | 表示关于所讨论对象如何构建或使用的更多信息。因此它是一个 DocumentationBlock。标签：`xml.sequenceOffset=-30` |
| `uuid` | `String` | 0..1 | attr | 该属性的目的是为元类实例提供全局唯一标识符。其值应为以标识符类型为前缀的全局唯一字符串。例如，要包含由 The Open Group 定义的 DCE UUID，UUID 前应加 "DCE:"。该属性的值可用于支持不同 AUTOSAR 模型的合并。UUID（通用唯一标识符）的形式取自 Open Group（原 Open Software Foundation）定义的标准。该标准应用广泛，包括 Microsoft 将其用于 COM（GUID），许多公司将其用于基于 CORBA 的 DCE。生成这些 128 位 ID 的方法已在标准中发布，其有效性和唯一性在实践中没有争议。如果省略 id 命名空间，则假定为 DCE。示例为 "DCE:2fac1234-31f8-11b4-a222-08002b34c003"。uuid 属性对 AUTOSAR 模型没有语义含义，也不要求 AUTOSAR 工具管理时间戳。标签：`xml.attribute=true` |

## B. AUTOSAR 可追溯项变更历史

请注意，本章的列表还包含在后续版本中已从规范中移除的可追溯项。这些项在文档中不会显示为超链接。

### B.1. 本文档可追溯项在 AUTOSAR R25-11 版本中的变更历史

#### B.1.1. R25-11 中新增的规范项

表 B.1：R25-11 中新增的规范项

| 编号 | 标题 |
| --- | --- |
| [CP_SWS_VdpCmR_00100] | 初始化 |
| [CP_SWS_VdpCmR_00101] | 传入消息 |
| [CP_SWS_VdpCmR_00102] | 接收缓冲区 |
| [CP_SWS_VdpCmR_00103] | 接收 StartOfReception |
| [CP_SWS_VdpCmR_00104] | 接收 CopyRxData |
| [CP_SWS_VdpCmR_00105] | 接收 TpRxIndication |
| [CP_SWS_VdpCmR_00106] | 接收缓冲区处理 |
| [CP_SWS_VdpCmR_00107] | 传入的 VDP 请求 |
| [CP_SWS_VdpCmR_00108] | 获取协议版本 |
| [CP_SWS_VdpCmR_00109] | 控制消息类型 |
| [CP_SWS_VdpCmR_00110] | 添加动态配置——仅周期传输 |
| [CP_SWS_VdpCmR_00111] | 添加动态配置——DCA Remote 动态配置 |
| [CP_SWS_VdpCmR_00112] | 添加动态配置——VdpCmR_Dca_VdpSlotIdDpDCfgPairType 的构造 |
| [CP_SWS_VdpCmR_00113] | 添加动态配置——采样模式 |
| [CP_SWS_VdpCmR_00114] | 添加动态配置——采样模式 |
| [CP_SWS_VdpCmR_00115] | 添加动态配置——VDP 设置 |
| [CP_SWS_VdpCmR_00116] | 添加动态配置——返回的错误 |
| [CP_SWS_VdpCmR_00119] | 最大 VDP Slot ID |
| [CP_SWS_VdpCmR_00120] | 移除动态配置请求 |
| [CP_SWS_VdpCmR_00121] | 移除动态配置请求——周期 |
| [CP_SWS_VdpCmR_00122] | 移除动态配置请求——VDP Slot ID |
| [CP_SWS_VdpCmR_00123] | 移除动态配置请求——全局 |
| [CP_SWS_VdpCmR_00124] | 移除动态配置请求——DCA |
| [CP_SWS_VdpCmR_00130] | 激活状态 |
| [CP_SWS_VdpCmR_00131] | 激活请求负载 |
| [CP_SWS_VdpCmR_00132] | 远程 DCA 处的激活 |
| [CP_SWS_VdpCmR_00133] | 激活请求——VdpCmR 中的校验 |
| [CP_SWS_VdpCmR_00134] | 激活请求——DCA Remote 中的采样错误 |
| [CP_SWS_VdpCmR_00135] | 激活请求——响应 |
| [CP_SWS_VdpCmR_00140] | 触发请求——传输 |
| [CP_SWS_VdpCmR_00141] | 触发请求——采样 |
| [CP_SWS_VdpCmR_00142] | 触发请求——采样——VdpCmR 中的校验 |
| [CP_SWS_VdpCmR_00143] | 触发请求——采样——DCA Remote 中的采样错误 |
| [CP_SWS_VdpCmR_00144] | 触发请求——响应 |
| [CP_SWS_VdpCmR_00150] | 通信配置 |
| [CP_SWS_VdpCmR_00151] | 非安全与安全 PDU 接收 |
| [CP_SWS_VdpCmR_00152] | 接收 PDU 配置 |
| [CP_SWS_VdpCmR_00153] | 非安全与安全 PDU 发送 |
| [CP_SWS_VdpCmR_00154] | 非安全发送 PDU 配置 |
| [CP_SWS_VdpCmR_00155] | 安全发送 PDU 配置 |
| [CP_SWS_VdpCmR_00210] | DCA Remote 数量 |
| [CP_SWS_VdpCmR_00211] | DCA Remote 名称 |
| [CP_SWS_VdpCmR_00212] | DCA Remote ID 映射 |
| [CP_SWS_VdpCmR_00213] | DCA Remote ID 未知 |
| [CP_SWS_VdpCmR_00401] | 添加数据点样本 |
| [CP_SWS_VdpCmR_00402] | 添加过大的样本 |
| [CP_SWS_VdpCmR_00403] | 消息中的连续数据样本 |
| [CP_SWS_VdpCmR_00404] | 数据 |
| [CP_SWS_VdpCmR_00405] | 采样时传输 |
| [CP_SWS_VdpCmR_00406] | 消息中的首个数据样本 |
| [CP_SWS_VdpCmR_00407] | AddSample 缓冲区已满 |
| [CP_SWS_VdpCmR_00408] | 最大时间戳长度 |
| [CP_SWS_VdpCmR_00409] | 时基错误 |
| [CP_SWS_VdpCmR_00410] | 获取当前时间戳 |
| [CP_SWS_VdpCmR_00501] | 添加异步错误 |
| [CP_SWS_VdpCmR_00503] | 错误信息 |
| [CP_SWS_VdpCmR_00504] | 异步错误已包含 |
| [CP_SWS_VdpCmR_00505] | 数据源错误 |
| [CP_SWS_VdpCmR_00506] | AddAsyncError 缓冲区已满 |
| [CP_SWS_VdpCmR_00601] | 持久化 |
| [CP_SWS_VdpCmR_00602] | NvM 块描述符 |
| [CP_SWS_VdpCmR_00603] | NvM 块名称 |
| [CP_SWS_VdpCmR_00604] | 读取持久化数据 |
| [CP_SWS_VdpCmR_00605] | 写入持久化数据 |
| [CP_SWS_VdpCmR_00606] | 获取持久化数据错误状态 |
| [CP_SWS_VdpCmR_00607] | NvM RAM 块镜像 |
| [CP_SWS_VdpCmR_00608] | 启用持久化 |
| [CP_SWS_VdpCmR_00609] | 加载持久化配置 |
| [CP_SWS_VdpCmR_00610] | 加载持久化配置失败 |
| [CP_SWS_VdpCmR_00611] | 存储持久化配置 |
| [CP_SWS_VdpCmR_00701] | 周期性调用 VdpCmR_MainFunction |
| [CP_SWS_VdpCmR_00702] | 周期传输 |
| [CP_SWS_VdpCmR_00703] | 超出缓冲区阈值 |
| [CP_SWS_VdpCmR_00704] | 传输与 MTDT |
| [CP_SWS_VdpCmR_00705] | 数据消息缓冲区已锁定 |
| [CP_SWS_VdpCmR_00706] | 发送时复制数据 |
| [CP_SWS_VdpCmR_00707] | 发送确认 |
| [CP_SWS_VdpCmR_01000] | VdpCmR 模块中开发错误的定义 |
| [CP_SWS_VdpCmR_01001] | VdpCmR 错误：未初始化 |
| [CP_SWS_VdpCmR_01002] | VdpCmR 错误：无效参数 |
| [CP_SWS_VdpCmR_01003] | VdpCmR 错误：数据长度超出 |
| [CP_SWS_VdpCmR_01100] | VdpCmR 模块的 Std_ReturnType 扩展定义 |
| [CP_SWS_VdpCmR_01101] | 数据类型 VdpCmR_ConfigType 的定义 |
| [CP_SWS_VdpCmR_01102] | 数据类型 VdpCmR_Dca_DpActiveStateEnumType 的定义 |
| [CP_SWS_VdpCmR_01103] | 数据类型 VdpCmR_Dca_SamplingModeEnumType 的定义 |
| [CP_SWS_VdpCmR_01104] | 数据类型 VdpCmR_Dca_VdpSlotIdDpDCfgPairType 的定义 |
| [CP_SWS_VdpCmR_01200] | API 函数 VdpCmR_Init 的定义 |
| [CP_SWS_VdpCmR_01201] | 初始化时的 VdpCmR ConfigPtr |
| [CP_SWS_VdpCmR_01202] | API 函数 VdpCmR_GetVersionInfo 的定义 |
| [CP_SWS_VdpCmR_01203] | API 函数 VdpCmR_AddSample 的定义 |
| [CP_SWS_VdpCmR_01204] | API 函数 VdpCmR_AddAsyncError 的定义 |
| [CP_SWS_VdpCmR_01300] | 回调函数 VdpCmR_StartOfReception 的定义 |
| [CP_SWS_VdpCmR_01301] | 回调函数 VdpCmR_CopyRxData 的定义 |
| [CP_SWS_VdpCmR_01302] | 回调函数 VdpCmR_TpRxIndication 的定义 |
| [CP_SWS_VdpCmR_01303] | 回调函数 VdpCmR_CopyTxData 的定义 |
| [CP_SWS_VdpCmR_01304] | 回调函数 VdpCmR_TpTxConfirmation 的定义 |
| [CP_SWS_VdpCmR_01400] | 调度函数 VdpCmR_MainFunction 的定义 |
| [CP_SWS_VdpCmR_01500] | VdpCmR 模块所需的强制接口定义 |
| [CP_SWS_VdpCmR_01501] | VdpCmR 模块请求的可选接口定义 |
| [CP_SWS_VdpCmR_01600] | 可配置接口 &lt;DcaRemote&gt;_AddDpDCfg 的定义 |
| [CP_SWS_VdpCmR_01601] | 可配置接口 &lt;DcaRemote&gt;_SetDpActivationState 的定义 |
| [CP_SWS_VdpCmR_01602] | 可配置接口 &lt;DcaRemote&gt;_TriggerDpOneTimeSampling 的定义 |
| [CP_SWS_VdpCmR_01603] | 可配置接口 &lt;DcaRemote&gt;_DeleteDpDCfg 的定义 |
| [CP_SWS_VdpCmR_01604] | 可配置接口 &lt;DcaRemote&gt;_DeleteAllDpDCfgs 的定义 |
| [CP_SWS_VdpCmR_02000] | VdpCmR 模块导入数据类型的定义 |
| [ECUC_VdpCmR_00001] | EcucModuleDef VdpCmR 的定义 |
| [ECUC_VdpCmR_00002] | EcucParamConfContainerDef VdpCmRGeneral 的定义 |
| [ECUC_VdpCmR_00003] | EcucParamConfContainerDef VdpCmRDcaRemotes 的定义 |
| [ECUC_VdpCmR_00004] | EcucParamConfContainerDef VdpCmRCsl 的定义 |
| [ECUC_VdpCmR_00005] | EcucIntegerParamDef VdpCmRMaxDataLen 的定义 |
| [ECUC_VdpCmR_00006] | EcucIntegerParamDef VdpCmRVdpSlotIdCount 的定义 |
| [ECUC_VdpCmR_00007] | EcucIntegerParamDef VdpCmRTxBufferSize 的定义 |
| [ECUC_VdpCmR_00008] | EcucIntegerParamDef VdpCmRTxAutoTransmissionThreshold 的定义 |
| [ECUC_VdpCmR_00009] | EcucFloatParamDef VdpCmRMainFunctionPeriod 的定义 |
| [ECUC_VdpCmR_00010] | EcucIntegerParamDef VdpCmRMaxRelTimestampLen 的定义 |
| [ECUC_VdpCmR_00011] | EcucIntegerParamDef VdpCmRMaxDcaRemDpDCfgLen 的定义 |
| [ECUC_VdpCmR_00012] | EcucBooleanParamDef VdpCmRDevErrorDetect 的定义 |
| [ECUC_VdpCmR_00013] | EcucFloatParamDef VdpCmRMinTxDistanceTime 的定义 |
| [ECUC_VdpCmR_00014] | EcucIntegerParamDef VdpCmRRxBufferSize 的定义 |
| [ECUC_VdpCmR_00015] | EcucReferenceDef VdpCmRStbMSynchronizedTimeBaseRef 的定义 |
| [ECUC_VdpCmR_00016] | EcucReferenceDef VdpCmRNvmBlockDescriptor 的定义 |
| [ECUC_VdpCmR_00018] | EcucParamConfContainerDef VdpCmRDcaRemote 的定义 |
| [ECUC_VdpCmR_00019] | EcucIntegerParamDef VdpCmRDcaRemoteId 的定义 |
| [ECUC_VdpCmR_00022] | EcucParamConfContainerDef VdpCmRCslRxPdu 的定义 |
| [ECUC_VdpCmR_00023] | EcucIntegerParamDef VdpCmRCslRxHandleId 的定义 |
| [ECUC_VdpCmR_00024] | EcucReferenceDef VdpCmRCslRxPduRef 的定义 |
| [ECUC_VdpCmR_00025] | EcucParamConfContainerDef VdpCmRCslTxPdu 的定义 |
| [ECUC_VdpCmR_00026] | EcucIntegerParamDef VdpCmRCslTxHandleId 的定义 |
| [ECUC_VdpCmR_00027] | EcucReferenceDef VdpCmRCslTxPduRef 的定义 |
| [ECUC_VdpCmR_00028] | EcucParamConfContainerDef VdpCmRCslSecuredTxPdu 的定义 |
| [ECUC_VdpCmR_00029] | EcucIntegerParamDef VdpCmRCslSecuredTxHandleId 的定义 |
| [ECUC_VdpCmR_00030] | EcucReferenceDef VdpCmRCslSecuredTxPduRef 的定义 |

#### B.1.2. R25-11 中变更的规范项

无。

#### B.1.3. R25-11 中删除的规范项

表 B.2：R25-11 中删除的规范项

| 编号 | 标题 |
| --- | --- |
| [SWS_XYZ_00001] | 规范项标题 |
| [SWS_XYZ_00004] | 生产错误 &lt;MODULE&gt;_E_&lt;DESCRIPTIVE_NAME&gt;[_INSTANCE&gt;] 的规范 |
| [SWS_XYZ_00005] | 扩展生产错误 &lt;MODULE&gt;_E_&lt;DESCRIPTIVE_NAME&gt;[_INSTANCE&gt;] 的规范 |

#### B.1.4. R25-11 中新增的约束

表 B.3：R25-11 中新增的约束

| 编号 | 标题 |
| --- | --- |
| [SWS_VdpCmR_CONSTR_00001] | VdpCmRCslTxPdu.VdpCmRCslTxPduRef 的限制 |
| [SWS_VdpCmR_CONSTR_00002] | VdpCmRCslRxPdu.VdpCmRCslRxPduRef 的限制 |

#### B.1.5. R25-11 中变更的约束

无。

#### B.1.6. R25-11 中删除的约束

无。

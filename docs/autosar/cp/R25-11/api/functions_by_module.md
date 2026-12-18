---
title: "AUTOSAR API 函数清单（按模块）"
---

本页按模块分表（模块与表内函数均按字母排序）汇总站内已翻译 AUTOSAR 文章中定义的函数：**名称**直达文章中该条目的定义小节，**简述**取自条目「说明」的第一句。**由脚本自动生成，请勿手工编辑**（`python .agents/skills/autosar-translate/scripts/gen_api_list.py`；源：站内已翻译文章的章节标题与「说明」块）。

## Data Distribution Service for Classic Platform（经典平台数据分发服务）（8）

来源：[Data Distribution Service for Classic Platform（经典平台数据分发服务）](../communication/data_distribution/index.md) · SWS_DataDistributionService

| 函数 | 简述 |
|---|---|
| [**Dds_GetVersionInfo**](../communication/data_distribution/index.md#732-dds_getversioninfo) | 返回本模块的版本信息。 |
| [**Dds_Init**](../communication/data_distribution/index.md#731-dds_init) | 初始化 AUTOSAR Dds 层的接口和变量。 |
| [**Dds_MainFunction_Rx**](../communication/data_distribution/index.md#751-dds_mainfunction_rx) | Dds 模块用于接收的调度函数。 |
| [**Dds_MainFunction_Tx**](../communication/data_distribution/index.md#752-dds_mainfunction_tx) | Dds 模块用于发送的调度函数。 |
| [**Dds_RxIndication**](../communication/data_distribution/index.md#741-dds_rxindication) | 指示从 PDU 路由器接口模块接收到一个 PDU。 |
| [**Dds_Transmit**](../communication/data_distribution/index.md#733-dds_transmit) | 请求发送一条消息。 |
| [**Dds_TriggerTransmit**](../communication/data_distribution/index.md#743-dds_triggertransmit) | 在该 API 中，上层模块（被调用模块）应检查可用数据是否适合 PduInfoPtr->SduLength 所报告的缓冲区大小。 |
| [**Dds_TxConfirmation**](../communication/data_distribution/index.md#742-dds_txconfirmation) | PDU 路由器接口模块确认一个 PDU 的发送，或发送失败。 |

## Data Distribution Service Transformer（数据分发服务转换器）（1）

来源：[Data Distribution Service Transformer（数据分发服务转换器）](../communication/data_distribution_service_transformer/index.md) · SWS_DataDistributionServiceTransformer

| 函数 | 简述 |
|---|---|
| [**DdsXf_GetVersionInfo**](../communication/data_distribution_service_transformer/index.md#7311-ddsxf_getversioninfo) | — |

## SAE J1939 Functional Safety Communication Protocol（SAE J1939 功能安全通信协议）（7）

来源：[SAE J1939 Functional Safety Communication Protocol（SAE J1939 功能安全通信协议）](../communication/j1939_fscp/index.md) · SWS_SAEJ1939FunctionalSafetyCommProtocol

| 函数 | 简述 |
|---|---|
| [**J1939Fscp_DeInit**](../communication/j1939_fscp/index.md#742-j1939fscp_deinit) | — |
| [**J1939Fscp_GetVersionInfo**](../communication/j1939_fscp/index.md#743-j1939fscp_getversioninfo) | — |
| [**J1939Fscp_Init**](../communication/j1939_fscp/index.md#741-j1939fscp_init) | — |
| [**J1939Fscp_MainFunction**](../communication/j1939_fscp/index.md#761-j1939fscp_mainfunction) | — |
| [**J1939Fscp_RxIndication**](../communication/j1939_fscp/index.md#751-j1939fscp_rxindication) | — |
| [**J1939Fscp_Transmit**](../communication/j1939_fscp/index.md#744-j1939fscp_transmit) | — |
| [**J1939Fscp_TxConfirmation**](../communication/j1939_fscp/index.md#752-j1939fscp_txconfirmation) | — |

## Specification of I2C Driver（I2C 驱动程序规范）（10）

来源：[Specification of I2C Driver（I2C 驱动程序规范）](../communication/i2c_driver/index.md) · SWS_I2CDriver

| 函数 | 简述 |
|---|---|
| [**I2C_AsyncTransmit**](../communication/i2c_driver/index.md#734-i2c_asynctransmit) | 根据提供给 I2C_SetupEB() 服务的参数执行异步数据传输。 |
| [**I2C_DeInit**](../communication/i2c_driver/index.md#732-i2c_deinit) | 反初始化 I2C 驱动程序。 |
| [**I2C_GetChannelStatus**](../communication/i2c_driver/index.md#738-i2c_getchannelstatus) | 返回指定 I2C 硬件外设的状态。 |
| [**I2C_GetSequenceResult**](../communication/i2c_driver/index.md#737-i2c_getsequenceresult) | 返回给定 SequenceId 的当前状态。 |
| [**I2C_GetVersionInfo**](../communication/i2c_driver/index.md#736-i2c_getversioninfo) | 返回本模块的版本信息。 |
| [**I2C_Init**](../communication/i2c_driver/index.md#731-i2c_init) | 初始化 I2C 驱动程序。 |
| [**I2C_MainFunction**](../communication/i2c_driver/index.md#751-i2c_mainfunction) | 使目标通道可用于处理请求（寻址）。 |
| [**I2C_SeqEndNotification**](../communication/i2c_driver/index.md#7631-i2c_seqendnotification) | 用户为每个序列提供的回调例程，用于通知调用方序列已完成。 |
| [**I2C_SetupEB**](../communication/i2c_driver/index.md#733-i2c_setupeb) | 为指定的 EB I2C 驱动程序作业设置缓冲区和数据长度。 |
| [**I2C_SyncTransmit**](../communication/i2c_driver/index.md#735-i2c_synctransmit) | 根据提供给 I2C_SetupEB() 服务的参数，以阻塞机制发送或接收数据。 |

## Specification of MSFLibrary（内存标准函数库规范）（4）

来源：[Specification of MSFLibrary（内存标准函数库规范）](../libraries/msf_library/index.md) · SWS_MSFLibrary

| 函数 | 简述 |
|---|---|
| [**Msf_GetVersionInfo**](../libraries/msf_library/index.md#771-msf_getversioninfo) | 返回本库的版本信息。 |
| [**Msf_MemCopy**](../libraries/msf_library/index.md#7311-msf_memcopy) | 将 NrOfBytes 个字节的值从源 Src 所指向的位置直接复制到目标 Dest 所指向的内存块。 |
| [**Msf_MemCopyAligned_u32**](../libraries/msf_library/index.md#7321-msf_memcopyaligned_u32) | 将源指针 Src 所指位置起的 NrOfElements 个 32 位字的值直接复制到目标指针 Dest 所指的内存块。 |
| [**Msf_MemMove**](../libraries/msf_library/index.md#7331-msf_memmove) | 将 NrOfBytes 个字节的值从源指针 Src 所指向的位置直接复制到目标 Dest 所指向的内存块。 |

## VDP-CM Remote（VDP 通信模块远程端）（10）

来源：[VDP-CM Remote（VDP 通信模块远程端）](../communication/vdp_cm_remote/index.md) · SWS_VDPCMRemote

| 函数 | 简述 |
|---|---|
| [**VdpCmR_AddAsyncError**](../communication/vdp_cm_remote/index.md#7332-vdpcmr_addasyncerror) | DCA Remote 使用该函数将异步错误添加到数据消息缓冲区。 |
| [**VdpCmR_AddSample**](../communication/vdp_cm_remote/index.md#7331-vdpcmr_addsample) | DCA Remote 使用该函数将给定数据点的样本添加到数据消息缓冲区。 |
| [**VdpCmR_CopyRxData**](../communication/vdp_cm_remote/index.md#7412-vdpcmr_copyrxdata) | 调用该函数向高层提供 I-PDU 段（N-PDU）的已接收数据。 |
| [**VdpCmR_CopyTxData**](../communication/vdp_cm_remote/index.md#7414-vdpcmr_copytxdata) | 调用该函数以获取 I-PDU 段（N-PDU）的发送数据。 |
| [**VdpCmR_GetVersionInfo**](../communication/vdp_cm_remote/index.md#732-vdpcmr_getversioninfo) | 返回本模块的版本信息。 |
| [**VdpCmR_Init**](../communication/vdp_cm_remote/index.md#731-vdpcmr_init) | 初始化组件内部表并建立内部缓冲区。 |
| [**VdpCmR_MainFunction**](../communication/vdp_cm_remote/index.md#751-vdpcmr_mainfunction) | 该周期主函数处理传入请求、传出响应和数据消息。 |
| [**VdpCmR_StartOfReception**](../communication/vdp_cm_remote/index.md#7411-vdpcmr_startofreception) | 该函数调用指示分段 PDU 的接收开始。 |
| [**VdpCmR_TpRxIndication**](../communication/vdp_cm_remote/index.md#7413-vdpcmr_tprxindication) | 通过 TP API 接收到 I-PDU 后调用，result 指示传输是否成功。 |
| [**VdpCmR_TpTxConfirmation**](../communication/vdp_cm_remote/index.md#7415-vdpcmr_tptxconfirmation) | 在 I-PDU 通过其网络发送之后调用该函数，result 指示传输是否成功。 |

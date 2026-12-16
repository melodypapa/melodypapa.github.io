---
title: "Specification of I2C Driver（I2C 驱动程序规范）"
spec: AUTOSAR_CP_SWS_I2CDriver
release: R25-11
---

## 1. 简介和功能概述

**I2C** 驱动程序提供对通过 **I2C** 总线连接的设备进行读取和写入的服务。它提供对多个目标设备（**Target**，例如 **EEPROM**）的 **I2C** 通信访问。

本规范描述 **I2C 驱动程序**模块的功能、**API** 和配置。

**I2C** 驱动程序实现控制器（**Controller**）模式和目标（**Target**）模式。该驱动程序向上层提供硬件无关的 **API**，可用于配置 **I2C** 并启动同步和异步数据传输。硬件和软件设置可以使用 **AUTOSAR** 标准配置工具进行配置。**I2C** 数据传输所需的信息配置在一个数据结构中，该结构作为参数传递给驱动程序的 **API**。驱动程序按照 **AUTOSAR** 的定义向错误管理器报告错误。

![Figure1-1.png](Figure1-1.png)

图 1.1：序列与作业的术语（**Terminology for Sequence and Job**）

配置 **I2C** 驱动程序时，应遵循以下步骤：

* 应根据用户（**EB**）提供的数据用途定义 **I2C 作业**（**I2C Job**）。
* 应定义由多个**作业**组成的 **I2C 序列**（**I2C Sequence**），以便按有序方式传输数据。

该驱动程序支持多控制器（**multi master**）模式。

## 2. 缩略语和简称

以下术语表收录与 **I2C 驱动程序**模块相关、但未包含在 [\[1，AUTOSAR 术语表\]](#ref-1) 中的缩略语和简称。

**Controller**
> 控制其他设备（**Target**）的设备。此外，它还启动传输、生成时钟信号并终止传输。旧称“**Master**”。

**Rx**
> 接收（在总线通信语境中）。

**SCL**
> 串行时钟（**Serial Clock**）。

**SDA**
> 串行数据（**Serial Data**）。

**Target**
> 由控制器设备寻址的设备。旧称“**Slave**”。

**TX**
> 发送（在总线通信语境中）。

**Sequence**
> 序列是将要传输的多个连续**作业**（**Job**）。

**Job**
> 作业是具有相同定义条件的数据的软件交换介质：配置参数、具有相同大小的数据元素数量以及数据指针。作业可以在不同序列之间共享。

**Request Queue**
> 请求队列仅对传输请求本身进行排队，不保存数据。

**active request**
> 活动请求是正在进行的传输。

**pending request**
> 待处理请求是已排队的传输请求。

**EB**
> 外部缓冲作业（**Externally Buffered Jobs**）。包含待传输数据的缓冲区位于 **I2C** 驱动程序之外。

## 3. 相关文档

### 3.1. 输入文件

<a id="ref-1"></a>[1] **Glossary**，AUTOSAR_FO_TR_Glossary

<a id="ref-2"></a>[2] **General Specification of Basic Software Modules**，AUTOSAR_CP_SWS_BSWGeneral

<a id="ref-3"></a>[3] **Specification of MCU Driver**，AUTOSAR_CP_SWS_MCUDriver

### 3.2. 相关标准和规范

**UM10204 - I2C-bus specification and user manual**，NXP Semiconductors，2021。

### 3.3. 相关规范

**AUTOSAR** 提供基础软件模块通用规范 [\[2\]](#ref-2)（**SWS BSW General**），该规范同样适用于 **I2C 驱动程序**。

因此，**SWS BSW General** 规范应被视为 **I2C 驱动程序**的附加必需规范。

## 4. 约束和假设

### 4.1. 限制

无限制。

### 4.2. 汽车域的适用性

无限制。

## 5. 对其他模块的依赖

**I2C 驱动程序**模块在其初始化函数中不负责设置配置时钟、预分频器和 **PLL** 的寄存器。这必须由 **MCU** 模块完成 [\[3\]](#ref-3)。

**注意：** **I2C** 外设可能依赖系统时钟、预分频器和 **PLL**。因此，系统时钟的任何变化（例如 **PLL** 开启/关闭或时钟分频器变化）也可能影响 **I2C** 硬件的时钟设置。

## 6. 功能规格

### 6.1. 背景与原理

**I2C** 驱动程序广泛应用于汽车行业。由于 **AUTOSAR** 过去没有 **I2C** 标准，各公司分别开发了自己的 **I2C** 驱动程序。因此，其接口的个性化导致与其他制造商驱动程序的不兼容。例如，使用 **I2C** 驱动程序的外部硬件驱动程序在交付时可能无法与其他公司的 **I2C** 驱动程序协同工作。这一原则与 **AUTOSAR** 理念相矛盾：**AUTOSAR** 倡导独立于制造商的组件，并致力于减少类似软件组件的重复开发。因此，制定 **I2C** 的 **AUTOSAR** 标准是有益的。

### 6.2. 通用设计要求

#### 6.2.1. 多控制器 I2C 模式下的仲裁检测与处理

如果设置了 [**I2CMultiMaster**](#9224-i2cmultimaster)，**I2C** 驱动程序应按照 **I2C** 规范对多控制器模式的要求实现仲裁检测和处理。在传输过程中，控制器监视 **SDA** 线；当它尝试发送隐性位（逻辑 1）时，如果检测到另一个控制器正在发送显性位（逻辑 0），则在失去仲裁后，控制器应立即停止传输并释放总线。

#### 6.2.2. 时钟线监视与同步

如果设置了 [**I2CMultiMaster**](#9224-i2cmultimaster)，**I2C** 驱动程序应通过在传输期间监视 **SCL** 线，并考虑其他控制器或目标设备的时钟拉伸，来支持时钟同步。如果 **SCL** 线被另一设备保持为低电平，控制器应暂停传输并等待该线释放（变为高电平），然后再继续下一个时钟周期。

#### 6.2.3. 传输前的总线空闲检查

如果设置了 [**I2CMultiMaster**](#9224-i2cmultimaster)，**I2C** 驱动程序应在启动任何传输之前验证 **I2C** 总线是否空闲。当 **SDA** 和 **SCL** 两条线均处于高电平时，总线视为空闲。如果总线忙碌（任一线为低电平），控制器应等待总线变为空闲后再继续。

#### 6.2.4. 通信失败时的传输重试

**I2C** 驱动程序应为失败的传输实现重试机制。失败包括仲裁丢失、**NACK** 响应或超时。检测到失败后，驱动程序应中止当前事务，等待总线变为空闲，并重试传输，尝试次数最多为 [**I2CMaximumRetry**](#9223-i2cmaximumretry) 规定的最大次数。

#### 6.2.5. 总线卡死状态的恢复

当检测到总线卡死（例如 **SDA** 保持低电平）时，**I2C** 驱动程序应实现总线恢复过程。恢复过程应包括手动翻转 **SCL** 线最多 9 次，以释放任何卡死的目标设备，随后发出停止条件并重新初始化 **I2C** 外设。

### 6.3. 错误分类

基础软件模块通用规范 [\[2，General Specification of Basic Software Modules\]](#ref-2) 的第 7.2 章“错误处理”（**Error Handling**）详细描述了基础软件的错误处理。最重要的是，它给出了可发生于 **BSW** 模块中的五类错误的分类方案。

在此基础上，以下各节规定了特定错误，并分别安排在相应的小节中。

#### 6.3.1. 开发错误

**I2C** 模块的开发错误定义如下。

| 错误类型 | 相关错误代码 | 错误值 |
|---|---|---:|
| 使用错误参数调用 **API** 服务 | I2C_E_PARAM_JOB | 0x00 |
| 使用错误参数调用 **API** 服务 | I2C_E_PARAM_SEQUENCE | 0x01 |
| 使用了指针的意外值调用 **API** 服务 | I2C_E_PARAM_POINTER | 0x02 |
| 未初始化模块即使用 **API** 服务（详见 [SWS_BSW_00243]） | I2C_E_UNINIT | 0x03 |
| 在错误条件下调用 **API** | I2C_E_WRONG_CONDITION | 0x04 |
| 使用意外的硬件单元 **ID** 调用 **API** | I2C_E_PARAM_UNIT | 0x05 |

#### 6.3.2. 运行时错误

**I2C** 模块的运行时错误定义如下。

| 错误类型 | 相关错误代码 | 错误值 |
|---|---|---:|
| 收到 **NACK** 时报告错误 | I2C_E_NACK_RECEIVED | 0x00 |
| 控制器失去仲裁时报告错误。通常发生于 **SDA** 卡死在低电平或高电平，或者另一控制器赢得仲裁过程时 | I2C_E_ARBITRATION_FAILURE | 0x01 |
| 发生 **FIFO** 溢出时报告错误 | I2C_E_FIFO_HANDLING | 0x02 |

##### 6.3.2.1. 错误 I2C_E_FIFO_HANDLING

如果 **I2C** 硬件支持 **FIFO**，任何与 **FIFO** 相关的错误都应作为运行时错误 [**I2C_E_FIFO_HANDLING**](#632-运行时错误) 报告。

##### 6.3.2.2. 错误 I2C_E_NACK_RECEIVED

**NACK** 错误应作为运行时错误 [**I2C_E_NACK_RECEIVED**](#632-运行时错误) 报告。

##### 6.3.2.3. I2C_E_ARBITRATION_FAILURE

失去仲裁，或者 **SCL** 线卡死在低电平或高电平，应作为运行时错误 [**I2C_E_ARBITRATION_FAILURE**](#632-运行时错误) 报告。

**注意：** 这通常发生于 **SDA** 卡死在低电平，或者另一控制器赢得仲裁过程时。

#### 6.3.3. 生产错误

无生产错误。

#### 6.3.4. 扩展生产错误

无扩展生产错误。

## 7. API规范

### 7.1. 导入的类型

本章列出从以下头文件包含的所有类型。

| 模块 | 头文件 | 导入的类型 |
|---|---|---|
| Std | Std_Types.h | Std_ReturnType |
| Std | Std_Types.h | Std_VersionInfoType |

### 7.2. 类型定义

#### 7.2.1. I2C_AddressType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_AddressType |
| 种类 | 类型 |
| 派生自 | uint16 |
| 范围 | 0..1023；另见 I2cDeviceAddress |
| 描述 | 用于寻址由控制器访问的目标设备的类型。大于 0x7F（127）的值会导致扩展寻址。 |
| 可通过 | I2c.h |

#### 7.2.2. I2C_ChannelStatusType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_ChannelStatusType |
| 种类 | 枚举 |
| 范围 | I2C_IDLE = 0x01：—；I2C_BUSY = 0x02：— |
| 描述 | 用于定义 **I2C** 硬件外设特定状态范围的类型。 |
| 可通过 | I2c.h |

#### 7.2.3. I2C_ChannelType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_ChannelType |
| 种类 | 类型 |
| 派生自 | uint8 |
| 描述 | 规定 **I2C** 硬件微控制器外设（单元）的标识（**ID**）。 |
| 可通过 | I2c.h |

#### 7.2.4. I2C_ConfigType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_ConfigType |
| 种类 | 结构 |
| 元素 | 实现特定 |
| 元素类型 | — |
| 元素注释 | 初始化数据结构的内容是 **I2C** 特定的。 |
| 描述 | 该外部数据结构类型应包含 **I2C** 驱动程序的初始化数据。 |
| 可通过 | I2c.h |

#### 7.2.5. I2C_DataPtrType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_DataPtrType |
| 种类 | 指针 |
| 类型 | uint8* |
| 描述 | 用于一般缓冲区处理的指针类型定义。 |
| 可通过 | I2c.h |

#### 7.2.6. I2C_JobType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_JobType |
| 种类 | 类型 |
| 派生自 | uint8 |
| 描述 | 这是作业标识符的类型。 |
| 可通过 | I2c.h |

#### 7.2.7. I2C_NumberOfDataType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_NumberOfDataType |
| 种类 | 类型 |
| 派生自 | uint16 |
| 描述 | 用于定义传输期间待发送和/或接收的数据元素数量的类型。 |
| 可通过 | I2c.h |

#### 7.2.8. I2C_SequenceType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_SequenceType |
| 种类 | 类型 |
| 派生自 | uint8 |
| 描述 | 这是序列标识符的类型。 |
| 可通过 | I2c.h |

#### 7.2.9. I2C_SequenceResultType

| 字段 | 定义 |
|---|---|
| 名称 | I2C_SequenceResultType |
| 种类 | 枚举 |
| 范围 | I2C_SEQ_OK = 0x00：序列的最后一次传输已成功完成。 |
|  | I2C_SEQ_PENDING = 0x01：**I2C** 驱动程序正在执行 **I2C** 序列。该状态的含义与 I2C_BUSY 相同。 |
|  | I2C_SEQ_QUEUED = 0x02：**I2C** 序列已排队，等待传输。 |
|  | I2C_SEQ_NACK = 0x03：**I2C** 序列遇到 **NACK** 信号。 |
|  | I2C_SEQ_FAILED = 0x04：序列的最后一次传输失败。 |
| 描述 | 该类型为 **I2C** 驱动程序定义特定的序列状态范围。 |
| 可通过 | I2c.h |

### 7.3. 函数定义

#### 7.3.1. I2C_Init

**说明**: 初始化 **I2C** 驱动程序。服务 ID 为 `0x00`；同步调用，不可重入。参数 ConfigPtr（in）：指向 **I2C** 驱动程序配置集的指针。无输入/输出或输出参数，无返回值。可通过 **I2c.h** 获得。

```C
void I2C_Init ( const I2C_ConfigType* ConfigPtr )
```

**I2C_Init** 函数应：

* 使用 [**I2CChannelBaseAddress**](#9242-i2cchannelbaseaddress) 为每个 [**I2CChannel**](#924-i2cchannel) 初始化 **I2C** 硬件，并相应配置 [**I2CBaudRate**](#9241-i2cbaudrate)。
* 将每个 [**I2CSequence**](#926-i2csequence) 的序列结果设置为 **I2C_SEQ_OK**。

通过执行 **I2C_Init** 重新初始化 **I2C** 驱动程序之前，必须先执行 [**I2C_DeInit**](#732-i2c_deinit) 进行反初始化。

#### 7.3.2. I2C_DeInit

**说明**: 反初始化 **I2C** 驱动程序。服务 ID 为 `0x01`；同步调用，不可重入。无参数，无返回值。可通过 **I2c.h** 获得。

```C
void I2C_DeInit ( void )
```

**I2C_DeInit** 函数应将 **I2C** 外设反初始化为上电复位状态。

**注意：** 这将包括停止任何正在进行的传输。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且驱动程序尚未初始化，则 **I2C_DeInit** 函数应报告开发错误 [**I2C_E_UNINIT**](#631-开发错误)。

#### 7.3.3. I2C_SetupEB

**说明**: 为指定的 **EB I2C** 驱动程序作业设置缓冲区和数据长度。服务 ID 为 `0x02`；同步调用，不可重入。参数 JobId（in）：传输中使用的作业；NodeAddress（in）：任何非零值都会覆盖静态配置的节点地址；TxDataBufferPtr（in）：指向 **TX** 发送数据位置的指针；RxDataBufferPtr（in）：指向 **RX** 接收数据位置的指针；Length（in）：将从 TxDataBufferPtr 发送和/或接收到 RxDataBufferPtr 的数据长度（数据元素数量）。返回 **Std_ReturnType**：**E_OK** 表示成功，**E_NOT_OK** 表示因实现定义的错误而拒绝请求。可通过 **I2c.h** 获得。

```C
Std_ReturnType I2C_SetupEB ( I2C_JobType JobId, I2C_AddressType NodeAddress, const I2C_DataPtrType* TxDataBufferPtr, I2C_DataPtrType* RxDataBufferPtr, I2C_NumberOfDataType Length )
```

**I2C_SetupEB** 函数的返回值为：**E_OK** 表示设置命令已被接受；**E_NOT_OK** 表示设置命令未被接受。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），当 **RxDataBufferPtr** 和 **TxDataBufferPtr** 同时为 **NULL** 指针，或者二者同时不为 **NULL** 指针时，**I2C_SetupEB** 函数应报告开发错误 [**I2C_E_PARAM_POINTER**](#631-开发错误)。

在控制器模式下，当调用 **I2C_SetupEB** 且参数 **RxDataBufferPtr** 为 **NULL** 指针时，由 [**I2C_AsyncTransmit**](#734-i2c_asynctransmit) 或 [**I2C_SyncTransmit**](#735-i2c_synctransmit) 触发的相应传输应为 **I2C** 总线上的写操作；否则，当参数 **TxDataBufferPtr** 为 **NULL** 指针时，相应传输应为读操作。

在目标模式下，当调用 **I2C_SetupEB** 且参数 **TxDataBufferPtr** 为 **NULL** 指针时，由 [**I2C_AsyncTransmit**](#734-i2c_asynctransmit) 或 [**I2C_SyncTransmit**](#735-i2c_synctransmit) 触发的相应监听应为 **I2C** 总线上的读操作。

在目标模式下，当调用 **I2C_SetupEB** 且参数 **RxDataBufferPtr** 为 **NULL** 指针时，由 [**I2C_AsyncTransmit**](#734-i2c_asynctransmit) 或 [**I2C_SyncTransmit**](#735-i2c_synctransmit) 触发的相应监听应为 **I2C** 总线上的写操作。

调用 **I2C_SetupEB** 且参数 **NodeAddress** 设置为非零值时，相应传输应使用参数 **NodeAddress** 给出的节点地址；设置为零时，相应传输应使用配置的节点地址 [**I2CDeviceAddress**](#9251-i2cdeviceaddress)。上述传输由 [**I2C_AsyncTransmit**](#734-i2c_asynctransmit) 或 [**I2C_SyncTransmit**](#735-i2c_synctransmit) 触发。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且 **JobId** 无效（即未在 [**I2CJobId**](#9252-i2cjobid) 中配置），**I2C_SetupEB** 函数应报告开发错误 [**I2C_E_PARAM_JOB**](#631-开发错误)。

#### 7.3.4. I2C_AsyncTransmit

**说明**: 根据提供给 **[I2C_SetupEB](#733-i2c_setupeb)()** 服务的参数执行异步数据传输。异步操作完成时调用回调 **[I2C_SeqEndNotification](#7631-i2c_seqendnotification)()**。服务 ID 为 `0x03`；异步调用，不可重入。参数 SequenceId（in）：用于数据交换的序列。返回 **Std_ReturnType**：**E_OK** 表示成功，**E_NOT_OK** 表示请求被拒绝。可通过 **I2c.h** 获得。

```C
Std_ReturnType I2C_AsyncTransmit ( I2C_SequenceType SequenceId )
```

当调用 **I2C_AsyncTransmit**，且同一 [**I2CChannel**](#924-i2cchannel) 上没有其他序列处于 **I2C_SEQ_PENDING** 状态时，**I2C** 驱动程序应接管 [**I2C_SetupEB**](#733-i2c_setupeb) 给定的参数集，启动长度为 **Length** 字节的传输，将序列结果设置为 **I2C_SEQ_PENDING**，并返回 **E_OK**。

当调用 **I2C_AsyncTransmit**，且同一 [**I2CChannel**](#924-i2cchannel) 上有其他序列处于 **I2C_SEQ_PENDING** 状态时，**I2C** 驱动程序应将该请求按 **FIFO** 排队，将状态设置为 **I2C_SEQ_QUEUED**，并返回 **E_OK**。

当调用 **I2C_AsyncTransmit**，且请求的序列在同一 [**I2CChannel**](#924-i2cchannel) 上与另一个处于 **I2C_SEQ_PENDING** 状态的序列共享一个作业（即引用同一个 [**I2CJob**](#925-i2cjob)）时，**I2C** 驱动程序应拒绝该请求并返回 **E_NOT_OK**。

当调用 **I2C_AsyncTransmit**，且同一 [**I2CChannel**](#924-i2cchannel) 上的另一个序列处于 **I2C_SEQ_PENDING** 状态、并具有更高 [**I2CJobPriority**](#9253-i2cjobpriority) 的作业时，**I2C** 驱动程序应执行以下操作之一：

* 如果 [**I2CSeqInterruptible**](#9262-i2cseqinterruptible) 设置为 **true**，**I2C** 驱动程序应以更高优先级的序列中断当前序列。该序列传输完成后，应继续完成被中断的序列。
* 如果 [**I2CSeqInterruptible**](#9262-i2cseqinterruptible) 设置为 **false**，**I2C** 驱动程序应在当前序列完成后立即传输更高优先级的序列。

最后，它应返回 **E_OK**。

**注意：** 作业是原子的，不能被中断。

![Figure8-1.png](Figure8-1.png)

图 8.1：可中断序列（**Interruptable sequences**）

当调用 **I2C_AsyncTransmit**，且请求的序列已处于 **I2C_SEQ_PENDING** 状态时，**I2C** 驱动程序不应考虑此新请求。在这种情况下，函数应返回 **E_NOT_OK**。

如果 [**I2CSequence**](#926-i2csequence) 由多个作业（[**I2CAssignedJob**](#9265-i2cassignedjob)）组成，**I2C_AsyncTransmit** 函数应从序列中的第一个作业传输到最后一个作业。此外，应确保第一条消息传输使用起始条件（**S**），序列中所有后续作业使用重复起始条件（**Sr**）。最后一个作业执行后，或者发生任何错误时，**I2C** 驱动程序应将状态设置为：

* **I2C_SEQ_FAILED**：发生任何失败；
* **I2C_SEQ_NACK**：收到 **NACK** 消息；
* **I2C_SEQ_OK**：所有操作均成功执行。

随后，它应调用序列通知回调函数 [**I2C_SeqEndNotification**](#7631-i2c_seqendnotification)。

最后一个作业执行后，如果 **FIFO** 队列非空（即同一 [**I2CChannel**](#924-i2cchannel) 上有其他序列处于 **I2C_SEQ_QUEUED** 状态），**I2C** 驱动程序应按照“无正在进行的传输”的要求传输下一个 **FIFO** 元素，并将该元素从队列中移除。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且未事先对序列中的所有作业调用一次 [**I2C_SetupEB**](#733-i2c_setupeb)，**I2C_AsyncTransmit** 函数应报告开发错误 [**I2C_E_PARAM_SEQUENCE**](#631-开发错误)。

**注意：** 并非每次调用 **I2C_AsyncTransmit** 之前都需要调用 [**I2C_SetupEB**](#733-i2c_setupeb)；例如，如果 **EB** 参数没有变化，单次调用 [**I2C_SetupEB**](#733-i2c_setupeb) 就足够了。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且 **SequenceId** 无效（即未在 [**I2CSequenceId**](#9263-i2csequenceid) 中配置），**I2C_AsyncTransmit** 函数应报告开发错误 [**I2C_E_PARAM_SEQUENCE**](#631-开发错误)。

#### 7.3.5. I2C_SyncTransmit

**说明**: 根据提供给 **[I2C_SetupEB](#733-i2c_setupeb)()** 服务的参数，以阻塞机制发送或接收数据。服务 ID 为 `0x04`；同步调用，不可重入。参数 SequenceId（in）：用于数据交换的序列。返回 **Std_ReturnType**：**E_OK** 表示成功，**E_NOT_OK** 表示请求被拒绝。可通过 **I2c.h** 获得。

```C
Std_ReturnType I2C_SyncTransmit ( I2C_SequenceType SequenceId )
```

当调用 **I2C_SyncTransmit**，且同一 [**I2CChannel**](#924-i2cchannel) 上没有其他序列处于 **I2C_SEQ_PENDING** 状态时，**I2C** 驱动程序应接管 [**I2C_SetupEB**](#733-i2c_setupeb) 给定的参数集，启动长度为 **Length** 字节的传输，将序列结果设置为 **I2C_SEQ_PENDING**，并返回 **E_OK**。

当调用 **I2C_SyncTransmit**，且同一 [**I2CChannel**](#924-i2cchannel) 上有任何其他异步序列处于 **I2C_SEQ_PENDING** 状态时，**I2C** 驱动程序应拒绝该请求并返回 **E_NOT_OK**。

如果 [**I2CSequence**](#926-i2csequence) 由多个作业（[**I2CAssignedJob**](#9265-i2cassignedjob)）组成，**I2C_SyncTransmit** 函数应从序列中的第一个作业传输到最后一个作业。此外，应确保第一条消息传输使用起始条件（**S**），序列中所有后续作业使用重复起始条件（**Sr**）。最后一个作业执行后，**I2C** 驱动程序应返回 **E_OK**。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且未事先对序列中的所有作业调用一次 [**I2C_SetupEB**](#733-i2c_setupeb)，**I2C_SyncTransmit** 函数应报告开发错误 [**I2C_E_PARAM_SEQUENCE**](#631-开发错误)。

**注意：** 并非每次调用 **I2C_SyncTransmit** 之前都需要调用 [**I2C_SetupEB**](#733-i2c_setupeb)；例如，如果 **EB** 参数没有变化，单次调用 [**I2C_SetupEB**](#733-i2c_setupeb) 就足够了。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且 **SequenceId** 无效（即未在 [**I2CSequenceId**](#9263-i2csequenceid) 中配置），**I2C_SyncTransmit** 函数应报告开发错误 [**I2C_E_PARAM_SEQUENCE**](#631-开发错误)。

#### 7.3.6. I2C_GetVersionInfo

**说明**: 返回本模块的版本信息。服务 ID 为 `0x07`；同步调用，可重入。参数 VersionInfo（in）：指向存储本模块版本信息位置的指针。无返回值。可通过 **I2c.h** 获得。

```C
void I2C_GetVersionInfo ( Std_VersionInfoType* VersionInfo )
```

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且参数 **VersionInfo** 为 **NULL** 指针，**I2C_GetVersionInfo** 函数应报告开发错误 [**I2C_E_PARAM_POINTER**](#631-开发错误)。

#### 7.3.7. I2C_GetSequenceResult

**说明**: 返回给定 **SequenceId** 的当前状态。服务 ID 为 `0x09`；同步调用，可重入。参数 SequenceId（in）：要查询的序列。返回 [**I2C_SequenceResultType**](#729-i2c_sequenceresulttype)：当前状态。可通过 **I2c.h** 获得。

```C
I2C_SequenceResultType I2C_GetSequenceResult ( I2C_SequenceType SequenceId )
```

**I2C_GetSequenceResult** 函数应返回：

* **I2C_SEQ_OK**：序列的当前传输已成功完成；
* **I2C_SEQ_PENDING**：**I2C** 驱动程序正在执行一个 **I2C** 序列；
* **I2C_SEQ_FAILED**：序列的当前传输失败；
* **I2C_SEQ_NACK**：遇到 **NACK** 信号；
* **I2C_SEQ_QUEUED**：**I2C** 序列已排队，等待传输。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且 **SequenceId** 无效（即未在 [**I2CSequenceId**](#9263-i2csequenceid) 中配置），**I2C_GetSequenceResult** 函数应报告开发错误 [**I2C_E_PARAM_SEQUENCE**](#631-开发错误)。

#### 7.3.8. I2C_GetChannelStatus

**说明**: 返回指定 **I2C** 硬件外设的状态。服务 ID 为 `0x0B`；同步调用，可重入。参数 Channel（in）：**I2C** 硬件微控制器外设（单元）**ID**。返回 [**I2C_ChannelStatusType**](#722-i2c_channelstatustype)：**I2C_IDLE**（0x01）或 **I2C_BUSY**（0x02）。可通过 **I2c.h** 获得。

```C
I2C_ChannelStatusType I2C_GetChannelStatus ( I2C_ChannelType Channel )
```

**I2C_GetChannelStatus** 应返回指定 **I2C** 硬件单元的状态：

* 如果给定硬件单元正忙于传输序列，返回 **I2C_BUSY**；
* 如果给定硬件单元未传输任何序列，返回 **I2C_IDLE**。

如果启用了开发错误检测（**[I2CDevErrorDetect](#9221-i2cdeverrordetect) == True**），且 **Channel** 无效（即未在 [**I2CChannel**](#924-i2cchannel) 中配置），**I2C_GetChannelStatus** 函数应报告开发错误 [**I2C_E_PARAM_SEQUENCE**](#631-开发错误)。

### 7.4. 回调通知

本章列出 **I2C** 模块向较低层模块提供的所有函数。**I2C 驱动程序**模块属于 **AUTOSAR** 软件架构的最低层，因此本模块规范未识别出任何回调函数。

### 7.5. 调度函数

#### 7.5.1. I2C_MainFunction

**说明**: 使目标通道可用于处理请求（寻址）。调用时，目标通道变为可用于开始传入或传出传输。服务 ID 为 `0x10`。可通过 **I2c.h** 获得。

```C
void I2C_MainFunction ( void )
```

如果 [**I2CPollingMode**](#9244-i2cpollingmode) 设置为 **I2C_CHANNEL_MODE_POLLING**，**I2C** 驱动程序应使用 **I2C_MainFunction** 轮询硬件，而不使用中断。

### 7.6. 期望接口

本章列出其他模块要求提供的所有接口。

#### 7.6.1. 强制接口

**I2C 驱动程序**模块需要一些接口来实现其核心功能。

| API 函数 | 头文件 | 描述 |
|---|---|---|
| 无强制接口。 |  |  |

#### 7.6.2. 可选接口

本节定义实现 **I2C 驱动程序**可选功能所需的所有接口。

| API 函数 | 头文件 | 描述 |
|---|---|---|
| Det_ReportRuntimeError | Det.h | 报告运行时错误的服务。如果已配置调用回调，则应调用该调用回调。 |

#### 7.6.3. 可配置接口

本节列出目标函数可配置的所有接口。目标函数通常是回调函数。此类接口的名称不是固定的，因为它们可以配置。

##### 7.6.3.1. I2C_SeqEndNotification

**说明**: 用户为每个序列提供的回调例程，用于通知调用方序列已完成。同步调用，可重入。参数 SequenceId（in）：已完成的序列；Result（in）：当前已执行序列的状态。无输入/输出、输出参数和返回值。可通过 **I2c_Externals.h** 获得。

```C
void (*I2C_SeqEndNotification) ( I2C_SequenceType SequenceId, I2C_SequenceResultType Result )
```

**注意：** 根据调用函数的不同，该例程可能在中断级别被调用。

## 8. 时序图

### 8.1. SetupEB/AsyncTransmit

以下时序图展示了一个由 3 个作业组成的序列传输过程中，[**I2C_SetupEB**](#733-i2c_setupeb) / [**I2C_AsyncTransmit**](#734-i2c_asynctransmit) 调用流程的示例。写入或读取访问取决于用户。开始时初始化模块，结束时再次反初始化模块。

![Figure9-1.png](Figure9-1.png)

图 8.1：SetupEB/AsyncTransmit

### 8.2. SetupEB/SyncTransmit

以下时序图展示了两个各由 2 个作业组成的序列传输过程中，[**I2C_SetupEB**](#733-i2c_setupeb) / [**I2C_SyncTransmit**](#735-i2c_synctransmit) 调用流程的示例。写入或读取访问取决于用户。开始时初始化模块，结束时再次反初始化模块。

![Figure9-2.png](Figure9-2.png)

图 8.2：SetupEB/SyncTransmit

## 9. 配置规范

本章总体定义配置参数及其到容器的聚类组织。为支持本规范，第 9.1 节描述基础知识，并规定用于参数规范的模板（表）。为保证可理解性，本规范保留源文档第 10.1 节。

第 9.2 节规定 **I2C 驱动程序**模块的结构（容器）和参数。第 9.3 节规定 **I2C 驱动程序**模块的发布信息。

### 9.1. 如何阅读本章

详见 [\[2\]](#ref-2) 第 10.1 章“配置规范简介”（**Introduction to configuration specification**）。

### 9.2. 容器与配置参数

以下各节汇总所有配置参数。参数的详细含义在第 [6](#6-功能规格) 章和第 [7](#7-api规范) 章中描述。必要时可以添加更多硬件/实现特定的参数。

#### 9.2.1. I2C

| 字段 | 定义 |
|---|---|
| 模块名称 | I2C |
| 描述 | I2C（集成电路间，Inter-Integrated Circuit）模块的配置。 |
| Post-Build 变体支持 | true |
| 支持的配置变体 | VARIANT-POST-BUILD、VARIANT-PRE-COMPILE |

| 容器名称 | 多重性 | 依赖 |
|---|---|---|
| I2CConfigSet | 1..* | 多重配置集的基础。 |
| I2CGeneral | 1 | I2C 的通用配置参数。 |

**I2C 内核的分区映射：** **I2CKernelEcucPartitionRef** 引用的 **ECUC** 分区应为 **I2CEcucPartitionRef** 所引用 **ECUC** 分区的子集。

**分区上的 I2C 可用性：** 如果 **I2CEcucPartitionRef** 引用一个或多个 **ECUC** 分区，则 **I2CKernelEcucPartitionRef** 的多重性应为 1，并且也应引用这些 **ECUC** 分区之一。

#### 9.2.2. I2CGeneral

| 字段 | 定义 |
|---|---|
| 容器名称 | I2CGeneral |
| 父容器 | I2C |
| 描述 | I2C 的通用配置参数。 |
| 多重性 | 1 |

| 参数名称 | 多重性 |
|---|---|
| I2CDevErrorDetect | 1 |
| I2CMainFunctionPeriod | 0..1 |
| I2CMaximumRetry | 1 |
| I2CMultiMaster | 1 |
| I2CVersionInfoApi | 1 |
| I2CEcucPartitionRef | 0..* |
| I2CKernelEcucPartitionRef | 0..1 |

无包含的容器。

##### 9.2.2.1. I2CDevErrorDetect

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CDevErrorDetect |
| 父容器 | I2CGeneral |
| 描述 | 开启或关闭开发错误检测与通知。**true**：启用开发错误检测；**false**：禁用开发错误检测。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 默认值 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.2.2. I2CMainFunctionPeriod

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CMainFunctionPeriod |
| 父容器 | I2CGeneral |
| 描述 | — |
| 多重性 | 0..1 |
| 类型 | EcucFloatParamDef |
| 范围 | [-INF .. INF] |
| 默认值 | 0.01 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.2.3. I2CMaximumRetry

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CMaximumRetry |
| 父容器 | I2CGeneral |
| 描述 | 传输故障后的最大重试次数。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 范围 | 0 .. 10 |
| 默认值 | 3 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.2.4. I2CMultiMaster

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CMultiMaster |
| 父容器 | I2CGeneral |
| 描述 | 定义驱动程序是否支持多控制器。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 默认值 | — |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.2.5. I2CVersionInfoApi

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CVersionInfoApi |
| 父容器 | I2CGeneral |
| 描述 | 启用或禁用 **I2C_GetVersionInfo()** 函数，以获取主版本、次版本和补丁版本信息。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 默认值 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.2.6. I2CEcucPartitionRef

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CEcucPartitionRef |
| 父容器 | I2CGeneral |
| 描述 | 将 **I2C** 驱动程序映射到零个或多个 **ECUC** 分区，以使驱动程序 **API** 在相应分区中可用。 |
| 多重性 | 0..* |
| 类型 | 对 EcucPartition 的引用 |
| Post-Build 变体多重性 | true |
| Post-Build 变体值 | true |
| 多重性配置类 | Pre-compile time：X；Link time：-；Post-build time：- |
| 值配置类 | Pre-compile time：X；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.2.7. I2CKernelEcucPartitionRef

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CKernelEcucPartitionRef |
| 父容器 | I2CGeneral |
| 描述 | 将 **I2C** 内核映射到零个或一个 **ECUC** 分区，以将驱动程序内核分配给特定核。所引用的 **ECUC** 分区是 **I2C** 驱动程序所映射到的 **ECUC** 分区的子集。 |
| 多重性 | 0..1 |
| 类型 | 对 EcucPartition 的引用 |
| Post-Build 变体多重性 | true |
| Post-Build 变体值 | true |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

#### 9.2.3. I2CConfigSet

| 字段 | 定义 |
|---|---|
| 容器名称 | I2CConfigSet |
| 父容器 | I2C |
| 描述 | 多重配置集的基础。 |
| 多重性 | 1..* |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

无包含的参数。

| 容器名称 | 多重性 | 依赖 |
|---|---|---|
| I2CChannel | 1..* | I2C 的硬件特定配置参数。 |
| I2CJob | 1..* | I2C 的作业特定配置参数。 |
| I2CSequence | 1..* | I2C 的序列特定配置参数。 |

#### 9.2.4. I2CChannel

| 字段 | 定义 |
|---|---|
| 容器名称 | I2CChannel |
| 父容器 | I2CConfigSet |
| 描述 | I2C 的硬件特定配置参数。 |
| 多重性 | 1..* |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| 参数名称 | 多重性 |
|---|---|
| I2CBaudRate | 1 |
| I2CChannelBaseAddress | 1 |
| I2cChannelMode | 1 |
| I2CPollingMode | 1 |

无包含的容器。

##### 9.2.4.1. I2CBaudRate

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CBaudRate |
| 父容器 | I2CChannel |
| 描述 | 总线波特率，单位为 kbit/s。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 范围 | 0 .. 18446744073709551615 |
| 默认值 | 100 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.4.2. I2CChannelBaseAddress

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CChannelBaseAddress |
| 父容器 | I2CChannel |
| 描述 | 通道的寄存器地址。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 范围 | 0 .. 18446744073709551615 |
| 默认值 | — |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.4.3. I2cChannelMode

| 字段 | 定义 |
|---|---|
| 参数名称 | I2cChannelMode |
| 父容器 | I2CChannel |
| 描述 | 选择通道用于控制器模式还是目标模式。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 范围 | I2C_CHANNEL_MODE_CONTROLLER：通道用于控制器模式；I2C_CHANNEL_MODE_TARGET：通道用于目标模式 |
| 默认值 | I2C_CHANNEL_MODE_CONTROLLER |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.4.4. I2CPollingMode

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CPollingMode |
| 父容器 | I2CChannel |
| 描述 | 选择通道用于轮询模式还是中断模式。 |
| 多重性 | 1 |
| 类型 | EcucEnumerationParamDef |
| 范围 | I2C_CHANNEL_MODE_INTERRUPT：通道使用中断；I2C_CHANNEL_MODE_POLLING：通道由 I2C_MainFunction 轮询 |
| 默认值 | I2C_CHANNEL_MODE_INTERRUPT |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

#### 9.2.5. I2CJob

| 字段 | 定义 |
|---|---|
| 容器名称 | I2CJob |
| 父容器 | I2CConfigSet |
| 描述 | I2C 的作业特定配置参数。 |
| 多重性 | 1..* |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| 参数名称 | 多重性 |
|---|---|
| I2CDeviceAddress | 1 |
| I2CJobId | 1 |
| I2CJobPriority | 1 |

无包含的容器。

##### 9.2.5.1. I2CDeviceAddress

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CDeviceAddress |
| 父容器 | I2CJob |
| 描述 | 由控制器访问的目标设备地址。大于 0x7F（127）的值会导致扩展寻址。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 范围 | 0 .. 1023 |
| 默认值 | 0 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.5.2. I2CJobId

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CJobId |
| 父容器 | I2CJob |
| 描述 | 作业的标识符。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为此参数生成符号名称） |
| 范围 | 0 .. 255 |
| 默认值 | 0 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.5.3. I2CJobPriority

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CJobPriority |
| 父容器 | I2CJob |
| 描述 | 定义作业优先级（0：较低优先级；3：较高优先级）。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef |
| 范围 | 0 .. 3 |
| 默认值 | 2 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

#### 9.2.6. I2CSequence

| 字段 | 定义 |
|---|---|
| 容器名称 | I2CSequence |
| 父容器 | I2CConfigSet |
| 描述 | I2C 的序列特定配置参数。 |
| 多重性 | 1..* |
| Post-Build 变体多重性 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |

| 参数名称 | 多重性 |
|---|---|
| I2CEndNotification | 1 |
| I2CSeqInterruptible | 1 |
| I2CSequenceId | 1 |
| I2CAssignedChannel | 1 |
| I2CAssignedJob | 1..* |

无包含的容器。

##### 9.2.6.1. I2CEndNotification

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CEndNotification |
| 父容器 | I2CSequence |
| 描述 | 传输结束通知，用于告知用户传输请求已被处理。 |
| 多重性 | 1 |
| 类型 | EcucFunctionNameDef |
| 默认值 | — |
| 正则表达式 | — |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.6.2. I2CSeqInterruptible

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CSeqInterruptible |
| 父容器 | I2CSequence |
| 描述 | 定义序列是否可以被包含更高优先级作业的序列中断。 |
| 多重性 | 1 |
| 类型 | EcucBooleanParamDef |
| 默认值 | false |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.6.3. I2CSequenceId

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CSequenceId |
| 父容器 | I2CSequence |
| 描述 | I2C 序列的标识符。 |
| 多重性 | 1 |
| 类型 | EcucIntegerParamDef（为此参数生成符号名称） |
| 范围 | 0 .. 254 |
| 默认值 | 0 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.6.4. I2CAssignedChannel

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CAssignedChannel |
| 父容器 | I2CSequence |
| 描述 | 引用分配给作业的总线。 |
| 多重性 | 1 |
| 类型 | 对 I2CChannel 的引用 |
| Post-Build 变体值 | false |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

##### 9.2.6.5. I2CAssignedJob

| 字段 | 定义 |
|---|---|
| 参数名称 | I2CAssignedJob |
| 父容器 | I2CSequence |
| 描述 | 对作业的引用。属性：requiresIndex=true。 |
| 多重性 | 1..* |
| 类型 | 对 I2CJob 的引用 |
| Post-Build 变体多重性 | false |
| Post-Build 变体值 | false |
| 多重性配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 值配置类 | Pre-compile time：X（All Variants）；Link time：-；Post-build time：- |
| 依赖 | — |

### 9.3. 发布信息

详见 [\[2\]](#ref-2) 第 10.3 章“发布信息”（**Published Information**）。

## B. AUTOSAR 可追溯项变更历史

### B.1. R24-11 的可追溯项历史

#### B.1.1. R24-11 新增的规范项

```text
CP_SWS_I2C_00101 CP_SWS_I2C_00102 CP_SWS_I2C_00103 CP_SWS_I2C_00104
CP_SWS_I2C_00105 CP_SWS_I2C_00106 CP_SWS_I2C_00310 CP_SWS_I2C_00410
CP_SWS_I2C_00700 CP_SWS_I2C_00701 CP_SWS_I2C_00702 CP_SWS_I2C_00703
CP_SWS_I2C_00704 CP_SWS_I2C_00705 CP_SWS_I2C_00801 CP_SWS_I2C_00803
CP_SWS_I2C_00804 CP_SWS_I2C_00805 CP_SWS_I2C_00806 CP_SWS_I2C_00807
CP_SWS_I2C_00808 CP_SWS_I2C_00809 CP_SWS_I2C_00810 CP_SWS_I2C_00811
CP_SWS_I2C_00820 CP_SWS_I2C_00821 CP_SWS_I2C_00822 CP_SWS_I2C_00823
CP_SWS_I2C_00824 CP_SWS_I2C_00827 CP_SWS_I2C_00828 CP_SWS_I2C_00830
CP_SWS_I2C_00831 CP_SWS_I2C_00832 CP_SWS_I2C_00833 CP_SWS_I2C_00834
CP_SWS_I2C_00835 CP_SWS_I2C_80701 CP_SWS_I2C_80702 CP_SWS_I2C_80801
CP_SWS_I2C_80802 CP_SWS_I2C_80803 CP_SWS_I2C_80804 CP_SWS_I2C_80805
CP_SWS_I2C_80806 CP_SWS_I2C_80901 CP_SWS_I2C_82002 CP_SWS_I2C_82105
CP_SWS_I2C_82108 CP_SWS_I2C_82303 CP_SWS_I2C_82304 CP_SWS_I2C_82305
CP_SWS_I2C_82307 CP_SWS_I2C_82308 CP_SWS_I2C_82309 CP_SWS_I2C_82403
CP_SWS_I2C_82404 CP_SWS_I2C_82407 CP_SWS_I2C_82409 CP_SWS_I2C_82601
CP_SWS_I2C_82806 ECUC_I2c_00001 ECUC_I2c_00002 ECUC_I2c_00003
ECUC_I2c_00004 ECUC_I2c_00005 ECUC_I2c_00006 ECUC_I2c_00007
ECUC_I2c_00008 ECUC_I2c_00009 ECUC_I2c_00010 ECUC_I2c_00011
ECUC_I2c_00012 ECUC_I2c_00014 ECUC_I2c_00015 ECUC_I2c_00016
ECUC_I2c_00017 ECUC_I2c_00018 ECUC_I2c_00019
```

#### B.1.2. R24-11 变更的规范项

无。

#### B.1.3. R24-11 删除的规范项

无。

### B.2. R25-11 的可追溯项历史

#### B.2.1. R25-11 新增的规范项

| 编号 | 标题 |
|---|---|
| CP_SWS_I2C_00107 | 返回值 |
| CP_SWS_I2C_00836 | 多控制器 I2C 模式下的仲裁检测与处理 |
| CP_SWS_I2C_00837 | 时钟线监视与同步 |
| CP_SWS_I2C_00838 | 传输前的总线空闲检查 |
| CP_SWS_I2C_00839 | 通信失败时的传输重试 |
| CP_SWS_I2C_00840 | 总线卡死状态的恢复 |
| CP_SWS_I2C_00841 | 开发错误检测 |
| CP_SWS_I2C_80902 | 轮询模式 |
| CP_SWS_I2C_82306 | 另一使用共享作业的传输正在进行 |
| CP_SWS_I2C_82311 | 高优先级传输 |
| CP_SWS_I2C_91000 | 数据类型 I2C_ChannelStatusType 的定义 |
| CP_SWS_I2C_91001 | API 函数 I2C_GetChannelStatus 的定义 |
| ECUC_I2C_00001 | EcucModuleDef I2C 的定义 |
| ECUC_I2C_00002 | EcucParamConfContainerDef I2CGeneral 的定义 |
| ECUC_I2C_00003 | EcucParamConfContainerDef I2CConfigSet 的定义 |
| ECUC_I2C_00004 | EcucBooleanParamDef I2CDevErrorDetect 的定义 |
| ECUC_I2C_00005 | EcucBooleanParamDef I2CVersionInfoApi 的定义 |
| ECUC_I2C_00006 | EcucParamConfContainerDef I2CJob 的定义 |
| ECUC_I2C_00007 | EcucParamConfContainerDef I2CSequence 的定义 |
| ECUC_I2C_00008 | EcucParamConfContainerDef I2CChannel 的定义 |
| ECUC_I2C_00009 | EcucFunctionNameDef I2CEndNotification 的定义 |
| ECUC_I2C_00010 | EcucReferenceDef I2CAssignedJob 的定义 |
| ECUC_I2C_00011 | EcucIntegerParamDef I2CSequenceId 的定义 |
| ECUC_I2C_00012 | EcucReferenceDef I2CAssignedChannel 的定义 |
| ECUC_I2C_00014 | EcucIntegerParamDef I2CBaudRate 的定义 |
| ECUC_I2C_00015 | EcucIntegerParamDef I2CChannelBaseAddress 的定义 |
| ECUC_I2C_00016 | EcucEnumerationParamDef I2cChannelMode 的定义 |
| ECUC_I2C_00017 | EcucIntegerParamDef I2CJobId 的定义 |
| ECUC_I2C_00018 | EcucIntegerParamDef I2CDeviceAddress 的定义 |
| ECUC_I2C_00021 | EcucReferenceDef I2CEcucPartitionRef 的定义 |
| ECUC_I2C_00022 | EcucReferenceDef I2CKernelEcucPartitionRef 的定义 |
| ECUC_I2C_00023 | EcucFloatParamDef I2CMainFunctionPeriod 的定义 |
| ECUC_I2C_00024 | EcucBooleanParamDef I2CMultiMaster 的定义 |
| ECUC_I2C_00025 | EcucIntegerParamDef I2CMaximumRetry 的定义 |
| ECUC_I2C_00027 | EcucIntegerParamDef I2CJobPriority 的定义 |
| ECUC_I2C_00028 | EcucEnumerationParamDef I2CPollingMode 的定义 |
| ECUC_I2C_00029 | EcucBooleanParamDef I2CSeqInterruptible 的定义 |

#### B.2.2. R25-11 变更的规范项

| 编号 | 标题 |
|---|---|
| CP_SWS_I2C_00101 | 开发错误检测 |
| CP_SWS_I2C_00103 | Setup EB 节点地址覆盖 |
| CP_SWS_I2C_00104 | 开发错误检测 |
| CP_SWS_I2C_00105 | Setup EB 缓冲区指针—目标模式 |
| CP_SWS_I2C_00106 | Setup EB 缓冲区指针—目标模式 |
| CP_SWS_I2C_00310 | 开发错误检测 |
| CP_SWS_I2C_00410 | 开发错误检测 |
| CP_SWS_I2C_00700 | I2C 模块开发错误的定义 |
| CP_SWS_I2C_00701 | I2C 模块运行时错误的定义 |
| CP_SWS_I2C_00704 | I2C_E_ARBITRATION_FAILURE |
| CP_SWS_I2C_00803 | 数据类型 I2C_AddressType 的定义 |
| CP_SWS_I2C_00808 | 数据类型 I2C_ChannelType 的定义 |
| CP_SWS_I2C_00822 | API 函数 I2C_SetupEB 的定义 |
| CP_SWS_I2C_00823 | API 函数 I2C_AsyncTransmit 的定义 |
| CP_SWS_I2C_00824 | API 函数 I2C_SyncTransmit 的定义 |
| CP_SWS_I2C_00830 | I2C 模块所请求可选接口的定义 |
| CP_SWS_I2C_00833 | I2C 模块导入数据类型的定义 |
| CP_SWS_I2C_00835 | I2C_GetChannelStatus |
| CP_SWS_I2C_80702 | 开发错误检测 |
| CP_SWS_I2C_82002 | 初始化 |
| CP_SWS_I2C_82108 | 开发错误检测 |
| CP_SWS_I2C_82303 | 无正在进行的传输 |
| CP_SWS_I2C_82304 | 另一传输正在进行 |
| CP_SWS_I2C_82307 | 多个作业 |
| CP_SWS_I2C_82308 | 使用排队元素继续 |
| CP_SWS_I2C_82309 | 开发错误检测 |
| CP_SWS_I2C_82403 | 无正在进行的传输 |
| CP_SWS_I2C_82404 | 另一传输正在进行 |
| CP_SWS_I2C_82407 | 多个作业 |
| CP_SWS_I2C_82409 | 开发错误检测 |
| CP_SWS_I2C_82601 | 开发错误检测 |

#### B.2.3. R25-11 删除的规范项

| 编号 | 标题 |
|---|---|
| CP_SWS_I2C_00705 | I2C_E_BUS_FAILURE |
| CP_SWS_I2C_00804 | 数据类型 I2C_DataType 的定义 |
| CP_SWS_I2C_00806 | 数据类型 I2C_DataConstPtrType 的定义 |
| CP_SWS_I2C_80801 | 无正在进行的监听 |
| CP_SWS_I2C_80802 | 驱动程序处于监听模式 |
| CP_SWS_I2C_80803 | 收到最后一条消息或发生任何错误 |
| CP_SWS_I2C_80804 | 开发错误检测 |
| CP_SWS_I2C_80805 | I2C_E_WRONG_MODE |
| CP_SWS_I2C_80806 | 收到消息 |
| CP_SWS_I2C_80901 | 永久监听（目标模式） |
| CP_SWS_I2C_82806 | 开发错误检测 |
| ECUC_I2c_00001 | EcucModuleDef I2c 的定义 |
| ECUC_I2c_00002 | EcucParamConfContainerDef I2cGeneral 的定义 |
| ECUC_I2c_00003 | EcucParamConfContainerDef I2cConfigSet 的定义 |
| ECUC_I2c_00004 | EcucBooleanParamDef I2cDevErrorDetect 的定义 |
| ECUC_I2c_00005 | EcucBooleanParamDef I2cVersionInfoApi 的定义 |
| ECUC_I2c_00006 | EcucParamConfContainerDef I2cJob 的定义 |
| ECUC_I2c_00007 | EcucParamConfContainerDef I2cSequence 的定义 |
| ECUC_I2c_00008 | EcucParamConfContainerDef I2cChannel 的定义 |
| ECUC_I2c_00009 | EcucFunctionNameDef I2cEndNotification 的定义 |
| ECUC_I2c_00010 | EcucReferenceDef I2cAssignedJob 的定义 |
| ECUC_I2c_00011 | EcucIntegerParamDef I2cSequenceId 的定义 |
| ECUC_I2c_00012 | EcucReferenceDef I2cAssignedChannel 的定义 |
| ECUC_I2c_00014 | EcucIntegerParamDef I2cBaudRate 的定义 |
| ECUC_I2c_00015 | EcucIntegerParamDef I2cHwUnitBaseAddress 的定义 |
| ECUC_I2c_00016 | EcucEnumerationParamDef I2cHwUnitMode 的定义 |
| ECUC_I2c_00017 | EcucIntegerParamDef I2cJobId 的定义 |
| ECUC_I2c_00018 | EcucIntegerParamDef I2cDeviceAddress 的定义 |
| ECUC_I2c_00019 | EcucBooleanParamDef I2cTargetListening 的定义 |

#### B.2.4. R25-11 新增的约束

| 编号 | 标题 |
|---|---|
| CP_SWS_I2C_CONSTR_00001 | I2C 内核的分区映射 |
| CP_SWS_I2C_CONSTR_00002 | 分区上的 I2C 可用性 |

#### B.2.5. R25-11 变更的约束

无。

#### B.2.6. R25-11 删除的约束

无。

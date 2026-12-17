# EMB

[English](README.md)

EMB-C 是用于 2-5 通道 EMU 的单主板方案。

Happy Hare 已通过 [PR #1501](https://github.com/moggieuk/Happy-Hare/pull/1501)
集成对 EMB-C 主板的支持，目前可在
[development 分支](https://github.com/moggieuk/Happy-Hare/tree/development) 中使用，
并将随 4.3 正式版发布。

AFC 也已完成对 EMB-C 主板的支持，相关
[PR #925](https://github.com/AFCProject/AFC-Klipper-Add-On/pull/925) 已合并到主分支。

## 必需的 I2C 插件与固件兼容性

> [!IMPORTANT]
> **EMB-C 板载 TCA9548A I2C 复用器，使用通过该复用器连接的温湿度传感器时，
> 必须安装并配置 [TCA9548A Klipper 插件](https://github.com/jacksky6/TCA9548A-klipper-addon)。**
> Happy Hare 和 AFC 均需要此插件；多色软件已支持主板，并不代表可以省略此插件。

插件负责为各传感器切换对应的 I2C 通道。能否捕获受支持环境传感器的 I2C 通信错误，
并在不停止 Klipper 的情况下重试，取决于固件是否支持新的 I2C 协议：

- **Klipper：**需要 **`v0.13.0-525-g8965958` 或更新版本**，即包含
  [提交 `8965958a8b6c`](https://github.com/Klipper3d/klipper/commit/8965958a8b6c)
  的版本。该提交引入可返回 `i2c_bus_status` 的 `i2c_transfer` 协议，
  使插件能在主机侧处理 `NACK`、`BUS_TIMEOUT` 等错误。
  **必须同时更新 Klipper 上位机程序，并使用匹配源码重新编译、刷写 EMB-C 的 MCU 固件；
  只更新上位机程序不够。**
- **Kalico：**当前主分支**尚不支持上述 I2C 错误上报特性**。插件可以在旧协议模式下运行，
  但传感器缺失或故障仍可能触发 MCU 停机，进而停止 Kalico。旧版 Klipper 也存在相同限制，
  仅安装插件无法获得错误恢复能力。

安装步骤及兼容性检查见插件的[安装说明](https://github.com/jacksky6/TCA9548A-klipper-addon/blob/main/README_CN.md#installation)
和 [I2C 恢复特征检查](https://github.com/jacksky6/TCA9548A-klipper-addon/blob/main/README_CN.md#i2c-recovery-check)。
上述恢复能力针对插件支持的温湿度传感器通信错误；温度读数超出配置的安全范围时，
仍会触发 Klipper 正常的安全停机。

## 主板配置模板

- [Happy-Hare-Config](Happy-Hare-Config/README_CN.md)：Happy Hare 配置模板。
- [AFC-Config](AFC-Config/README_CN.md)：AFC 配置模板。

在使用这些模板覆盖已有配置前，建议备份相关原始配置文件。这样在 Happy Hare 或 AFC 升级后出现兼容性问题时，可以更方便地恢复或排查。

硬件资料和更详细的使用说明将后续补充。

![EMB-C 正面](assets/EMB-Front.jpg)

## 接线示意

![EMB-C 主板接线图（以单通道接线为例）](assets/emb_wiring_diagram.jpg)

## 安装示例

![EMB-C 在 EMU 外壳中的安装实拍](assets/2.jpg)

## 刷机教程（EMB-C V1）

### 1. 选择连接与刷机方式

EMB-C V1 使用 **STM32G0B1RBT6** 主控和 **8 MHz 外部晶振**。
Katapult（旧称 CanBoot）是可选引导程序，本教程用于通过 CAN 更新固件；
不安装 Katapult，也可以通过 MCU 自带的 USB DFU 模式刷写 USB 串口或 CAN 固件。

| 连接 / 更新方式 | Klipper 的 Bootloader offset | 刷写路径 |
| --- | --- | --- |
| CAN + Katapult | `8KiB bootloader` | 首次通过 USB DFU 安装 Katapult，之后通过 CAN 更新 Klipper |
| CAN，不安装 Katapult | `No bootloader` | 通过 USB DFU 刷写 Klipper |
| USB 串口，不安装 Katapult | `No bootloader` | 通过 USB DFU 刷写 Klipper |

以下命令均在 Linux 上位机的 SSH 终端执行，假设 Klipper 位于 `~/klipper`，
Python 环境位于 `~/klippy-env`，CAN 接口名为 `can0`。
上位机需要具备 Klipper 编译环境；USB DFU 刷写还需要 `dfu-util`，
`lsusb` 命令由 `usbutils` 软件包提供。

使用 CAN 时，先配置好上位机 CAN 接口，并确保**上位机、Katapult 和 Klipper 的
CAN 速率一致**，本文示例使用 `1000000` bit/s。
按照丝印核对 24V、GND、CAN-H、CAN-L 接线；正常使用 24V 供电时，
应拔掉 **VBUS / 5V USB 跳线帽**。

CAN 总线需要**两端各一个 120Ω 终端电阻**。仅当 EMB-C 位于需要终端电阻的总线末端时，
才短接板上的 `120R` 跳线，并将 CAN 适配器上已有的终端电阻计入总数。
全部断电后，CAN-H 与 CAN-L 之间应测得约 60Ω。
详见 [Klipper CAN 终端电阻说明](https://www.klipper3d.org/CANBUS.html#terminating-resistors)。

![EMB-C V1 的 CAN、24V 供电和终端电阻跳线位置](assets/flash-can-power-termination.png)

请在打印机空闲时刷机。刷写前停止上位机的 Klipper 服务，
待主板运行新固件后再启动服务。

### 2. 安装 Katapult（可选，用于 CAN 更新）

如果准备直接通过 DFU 刷写 Klipper，请跳过本节。

```bash
cd ~
git clone https://github.com/Arksine/katapult
cd ~/katapult
make clean
make menuconfig
```

已经下载过 Katapult 时，直接使用现有目录，不必再次克隆。编译参数如下：

| Katapult 配置项 | 设置值 |
| --- | --- |
| Micro-controller Architecture | `STMicroelectronics STM32` |
| Processor model | `STM32G0B1` |
| Build Katapult deployment application | `Do not build` |
| Clock Reference | `8 MHz crystal` |
| Communication interface | `CAN bus (on PB8/PB9)` |
| Application start offset | `8KiB offset` |
| CAN bus speed | `1000000`，或你的总线速率 |
| Support bootloader entry on rapid double click of reset button | 勾选，启用快速双击 Reset 进入引导程序 |
| Enable bootloader entry on button (or gpio) state | 不勾选 |
| Enable Status LED | 不勾选 |

![Katapult 编译参数：STM32G0B1、8 MHz 晶振、CAN PB8/PB9、8 KiB 偏移](assets/flash-katapult-menuconfig.png)

按 `Q` 退出、`Y` 保存，然后编译：

```bash
make
```

编译产物为 `~/katapult/out/katapult.bin`。

![Katapult 编译完成及产物位置](assets/flash-katapult-build.png)

按照后文的 [DFU 操作步骤](#enter-dfu-mode)进入 USB DFU 模式，
确认 `lsusb` 显示 `0483:df11` 后，**在 Katapult 目录下**执行：

```bash
cd ~/katapult
make flash FLASH_DEVICE=0483:df11
```

![首次通过 USB DFU 刷入 Katapult](assets/flash-katapult-dfu.png)

刷写后断开 USB，拔掉 VBUS 跳线帽，再接入 CAN 和 24V 供电。查询主板 UUID：

```bash
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

必要时快速双击 Reset 进入 Katapult。记录**自己主板的** `canbus_uuid`，
截图中的值仅为示例。首次刷入 Katapult 后可能显示 `Application: CanBoot`。

![Katapult 运行时查询 CAN UUID](assets/flash-katapult-can-query.png)

### 3. 编译 Klipper 固件

```bash
cd ~/klipper
make clean
make menuconfig
```

| Klipper 配置项 | 设置值 |
| --- | --- |
| Enable extra low-level configuration options | 勾选 |
| Micro-controller Architecture | `STMicroelectronics STM32` |
| Processor model | `STM32G0B1` |
| Clock Reference | `8 MHz crystal` |
| Bootloader offset，不安装 Katapult | `No bootloader` |
| Bootloader offset，已按上文安装 Katapult | `8KiB bootloader` |
| Communication interface，使用 USB 串口 | `USB (on PA11/PA12)` |
| Communication interface，使用 CAN | `CAN bus (on PB8/PB9)` |
| CAN bus speed，仅 CAN 模式 | `1000000`，必须与上位机和 Katapult 一致 |

通信接口**二选一**，Bootloader offset 必须与主板实际安装的引导程序匹配。
下图展示的是 **CAN + Katapult** 配置。

![Klipper 编译参数：CAN 通信与 8 KiB Katapult 引导程序](assets/flash-klipper-menuconfig.png)

按 `Q` 退出、`Y` 保存，然后编译：

```bash
make
```

编译产物为 `~/klipper/out/klipper.bin`。请使用与上位机匹配的 Klipper 源码，
并满足前文所述的 I2C 错误上报版本要求。

![Klipper 编译完成及 klipper.bin 位置](assets/flash-klipper-build.png)

### 4. 通过 Katapult 在 CAN 模式下刷写或更新 Klipper

适用于已安装 Katapult，且 Klipper 使用匹配的 `8KiB bootloader` 偏移和 CAN 接口的情况。
接好 CAN 和 24V 供电，保持 VBUS 跳线帽拔除；按上文命令查询 UUID，
必要时快速双击 Reset 进入 Katapult。

将 `YOUR_CAN_UUID` 替换为自己主板的实际 UUID：

```bash
cd ~/katapult/scripts
python3 flashtool.py -i can0 -f ~/klipper/out/klipper.bin -u YOUR_CAN_UUID
```

![通过 Katapult 刷写 Klipper，完成时显示 Programming Complete](assets/flash-klipper-katapult.png)

出现 `Programming Complete` 后，在上位机 Klipper 连接该设备之前，再次查询：

```bash
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

此时应显示 `Application: Klipper`。已经被运行中的 Klipper 配置并连接的设备，
不会出现在此查询结果中。在 Happy Hare 或 AFC 主板配置对应的 MCU 段中填写实际 UUID：

```ini
canbus_uuid: YOUR_CAN_UUID
```

后续升级时，使用相同参数重新编译 Klipper，再重复刷写命令即可。
刷写工具可以请求正在运行 Klipper 固件的 MCU 进入引导程序；
如果自动进入失败，使用前面启用的快速双击 Reset 功能。

### 5. 通过 USB DFU 直接刷写 Klipper

适用于**不安装 Katapult**、直接刷写 USB 串口或 CAN 固件的情况。
请先选择 `No bootloader` 和所需的通信接口，完成 Klipper 编译。

<a id="enter-dfu-mode"></a>

#### 进入 DFU 模式

仅依靠 USB 供电刷机时，短接 **VBUS / 5V USB 跳线**。
如果主板已经使用 24V 供电，则不短接该跳线，使用下面的 Reset 按键方法。
使用支持**数据传输**的 USB-C 线连接主板与上位机。

![EMB-C V1 的 BOOT 按键和 VBUS 跳线；BOOT 正上方为 NRST 复位键](assets/flash-dfu-boot-vbus.png)

- **主板完全断电时：**按住 BOOT，插入 USB 给主板供电，再松开 BOOT。
- **主板已经通电时：**连接 USB，按住 BOOT，按下并松开 Reset（NRST），最后松开 BOOT。

检查是否识别到 STM32 DFU 设备：

```bash
lsusb
```

应看到 `0483:df11`，设备名称为 `STM Device in DFU Mode`。
如果没有出现，请重新执行 BOOT / Reset 操作，并检查数据线和供电。

![lsusb 中的 STM32 DFU 设备 0483:df11](assets/flash-dfu-lsusb.png)

#### 写入 Klipper 固件

主板进入 DFU 后，**在 Klipper 目录下**执行：

```bash
cd ~/klipper
make flash FLASH_DEVICE=0483:df11
```

如有提示，输入上位机的 sudo 密码。如果缺少 `dfu-util`，需在上位机安装
`dfu-util` 软件包；如果缺少的是 `make`，则应补齐编译工具。

![直接通过 DFU 刷写 Klipper，截图中下载完成后出现状态查询报错](assets/flash-klipper-dfu.png)

原截图中先出现 `File downloaded successfully`，随后出现
`Error during download get_status`。**必须确认主板能启动，并被识别为预期固件，
才能判断刷写成功。**其他报错或主板无法正常启动时，应继续排查，不能一概忽略。

断开 USB，拔掉 VBUS 跳线帽，恢复正常 24V 供电。
如果编译的是 USB 串口固件，重新连接 USB 数据线后查询串口路径：

```bash
ls /dev/serial/by-id/
```

![Klipper STM32G0B1 设备的 USB 串口路径](assets/flash-usb-serial-id.png)

将自己主板完整的 `/dev/serial/by-id/usb-Klipper_stm32g0b1xx_...-if00` 路径，
以 `serial: ...` 的形式填入对应 MCU 配置段，不要照抄截图中的设备 ID。
如果编译的是直接 CAN 固件，则使用上一节的 CAN UUID 查询方法，填写 `canbus_uuid`。
更新主板配置后，再启动上位机 Klipper 服务。

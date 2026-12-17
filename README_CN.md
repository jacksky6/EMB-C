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

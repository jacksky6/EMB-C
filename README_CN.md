# EMB

[English](README.md)

EMB-C 是用于 2-5 通道 EMU 的单主板方案。

Happy Hare 已通过 [PR #1501](https://github.com/moggieuk/Happy-Hare/pull/1501)
集成对 EMB-C 主板的支持，目前可在
[development 分支](https://github.com/moggieuk/Happy-Hare/tree/development) 中使用，
并将随 4.3 正式版发布。

AFC 也已完成对 EMB-C 主板的支持，相关
[PR #925](https://github.com/AFCProject/AFC-Klipper-Add-On/pull/925) 已合并到主分支。

- [Happy-Hare-Config](Happy-Hare-Config/README_CN.md)：Happy Hare 配置模板。
- [AFC-Config](AFC-Config/README_CN.md)：AFC 配置模板。

在使用这些模板覆盖已有配置前，建议备份相关原始配置文件。这样在 Happy Hare 或 AFC 升级后出现兼容性问题时，可以更方便地恢复或排查。

硬件资料和更详细的使用说明将后续补充。

![EMB-C 正面](assets/EMB-Front.jpg)

## 接线示意

![EMB-C 与 EMU 舱门转接板及前置按键板的接线示意](assets/1.jpg)

![EMB-C 主板接线图（以单通道接线为例）](assets/emb_wiring_diagram.jpg)

## 安装示例

![EMB-C 在 EMU 外壳中的安装实拍](assets/2.jpg)

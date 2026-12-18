<a id="top"></a>

<div align="center">

# ROMOMO 开源关节模组

<img src="assets/motor-exploded-cropped.gif" alt="ROMOMO 关节模组结构爆炸图" width="640">

<br>

[![模组数量](https://img.shields.io/badge/Modules-4-1971c2?style=flat-square)](#关节模组)
[![官网模组产品页](https://img.shields.io/badge/Product-ROMOMO-0b7285?style=flat-square)](https://roboparty.com/romodynamics_actuator)
[![开源协议](https://img.shields.io/badge/License-CERN--OHL--W--2.0%20%26%20CC--BY--SA--4.0-2f9e44?style=flat-square)](LICENSES.md)

[English](README.md) · [快速上手](#快速上手) · [文档手册](#文档手册) · [目录与下载](#目录与下载) · [许可声明](#许可声明) · [社区交流](#community)

</div>

## 介绍

ROMOMO 是 [RoboParty（萝博派对）](https://roboparty.com/romodynamics_actuator) 开源的高性能关节模组，身形紧凑、扭矩强劲，最高峰值转矩可达 **160N·m**。

- **高扭矩小体积**：紧凑轻量化机身释放强劲扭矩，适配人形机器人手腕、颈部、双臂、肩膀、腰部、大腿及小腿等多关节安装。
- **抱箍固定**：采用抱箍式安装结构，拆装便捷，关节对位固定稳定可靠。
- **中空走线**：中心预留中空走线通道，整机布线整洁不外露。
- **开源生态**：开放硬件图纸、3D 模型（STEP）与规格测试资料，便于调参调控、整机集成与二次开发。

https://github.com/user-attachments/assets/c0934fdf-b29b-4da0-8547-d2da3f05c657

## 关节模组

RMM 系列关节模组，采用双编码器。`2E` 型号支持 CAN FD / EtherCAT 双总线与中空走线，`2C` 型号支持 CAN FD。


| 型号                                   | 尺寸 / 重量              | 减速比  | 额定 / 峰值转速  | 额定 / 峰值转矩 | 资料                                                                                                                                                                         |
| ------------------------------------ | -------------------- | ----: | ----------: | ---------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [**RMM10062-2E**](modules/RMM10062/) | Φ100×62mm · &lt;1260g | 22   | 80/130RPM  | 44/160N·m | [规格书](modules/RMM10062/RMM10062-2E-Spec-V1.0.pdf) · [STEP](modules/RMM10062/RMM10062-2E-V1.0.STEP) · [硬件图纸](modules/RMM10062/RMM10062-2E-Hardware-Drawings.pdf) · [负载报告](modules/RMM10062/RMM10062-2E-Load-Test-Report-V1.0.zh-CN.xlsx) |
| [**RMM8463-2E**](modules/RMM8463/)   | Φ84×63mm · &lt;800g  | 20   | 60/155RPM  | 20/68N·m  | [规格书](modules/RMM8463/RMM8463-2E-Spec-V1.0.pdf) · [STEP](modules/RMM8463/RMM8463-2E-V1.0.STEP) · [硬件图纸](modules/RMM8463/RMM8463-2E-Hardware-Drawings.pdf) · [负载报告](modules/RMM8463/RMM8463-2E-Load-Test-Report-V1.0.zh-CN.xlsx)       |
| [**RMM6562-2E**](modules/RMM6562/)   | Φ65×62mm · &lt;520g    | 19.5 | 60/200RPM  | 10/35N·m  | [规格书](modules/RMM6562/RMM6562-2E-Spec-V1.0.pdf) · [STEP](modules/RMM6562/RMM6562-2E-V1.0.STEP) · [硬件图纸](modules/RMM6562/RMM6562-2E-Hardware-Drawings.pdf) · [负载报告](modules/RMM6562/RMM6562-2E-Load-Test-Report-V1.0.zh-CN.xlsx)       |
| [**RMM5552-2C**](modules/RMM5552/)   | Φ55×52mm · &lt;380g     | 36   | 153/189RPM | 9/30N·m   | [规格书](modules/RMM5552/RMM5552-2C-Spec-V1.0.pdf) · [STEP](modules/RMM5552/RMM5552-2C-V1.0.STEP) · [负载报告](modules/RMM5552/RMM5552-2C-Load-Test-Report-V1.0.zh-CN.xlsx)       |


> 以上为各型号官方标称参数，外形尺寸取整到毫米；峰值参数对应短时工况。具体结构加工与电气选型请参考 [`modules/`](modules/) 目录中对应型号的规格书。
>
> EDU 系列模组详情请参阅 [ROMOMO-edu](https://github.com/Roboparty/ROMOMO-edu)。

## 快速上手

### 1. 上位机调试

从 [ROMOMO-GUI](https://github.com/Roboparty/ROMOMO-GUI) 下载上位机程序 RoboDrive，直接运行可执行文件即可。

按 [CAN FD 连接指南](docs/Quick-Start-CAN-FD.zh-CN.pdf) 或 [USB 串口连接指南](docs/Quick-Start-Serial.zh-CN.pdf) 接线并扫描模组。参数配置、运动测试和固件升级详见 [上位机使用手册](docs/Host-Software-User-Manual-V1.1.zh-CN.docx)。

### 2. Python 开发

```bash
pip install romomo-motors
```

适合把模组接入自己的控制程序：通过 CAN FD 使能/失能模组，以 MIT 模式（位置、速度、Kp、Kd、前馈力矩）批量控制最多 8 台，并实时读取位置、速度、电流、温度和故障码。源码见 [ROMOMO-pip](https://github.com/Roboparty/ROMOMO-pip)，基于 [roboparty_motors](https://github.com/Roboparty/roboparty_motors) 构建，底层通信协议见 [CAN FD 协议手册](docs/CAN-FD-Protocol-Manual-V1.1.zh-CN.docx)。

## 文档手册


| 分类       | 文档                                                      | 版本 / 日期           | 内容概要                         |
| -------- | ------------------------------------------------------- | ----------------- | ---------------------------- |
| **通用文档** | [CAN FD 通信协议手册](docs/CAN-FD-Protocol-Manual-V1.1.zh-CN.docx) | V1.1 · 2026-12-15 | CAN FD 协议帧格式、控制模式、各型号量程与状态反馈定义 |
| **通用文档** | [上位机使用手册](docs/Host-Software-User-Manual-V1.1.zh-CN.docx) | V1.1 · 2026-12 | 使用 RoboDrive 配置、标定和调试模组 |
| **故障排查** | [固件升级问题排查](docs/Firmware-Upgrade-Troubleshooting.zh-CN.pdf) | 2026-12-02 | 串口或 CAN FD 升级超时、无法识别模组时的处理方法 |
| **快速入门** | [USB 串口连接指南](docs/Quick-Start-Serial.zh-CN.pdf) | 2026-11-24 | 通过 USB 串口连接模组并在上位机中扫描 |
| **快速入门** | [CAN FD 连接指南](docs/Quick-Start-CAN-FD.zh-CN.pdf) | 2026-11-24 | 通过 CAN FD 连接模组并在上位机中扫描 |
| **通用文档** | [RMM 关节模组硬件介绍](docs/RMM-Hardware-Introduction-V1.0.docx) | V1.0 · 2026-11-18 | RMM 系列硬件架构、驱动板及双总线接口说明       |


## 目录与下载

### 仓库结构


| 目录                     | 说明                                |
| ---------------------- | --------------------------------- |
| [`modules/`](modules/) | 4 款 RMM 模组的规格书、STEP 模型和负载测试报告，以及 RMM10062、RMM8463 和 RMM6562 的硬件图纸 |
| [`docs/`](docs/)       | 连接指南、CAN FD 协议手册、RoboDrive 上位机手册、硬件介绍和固件升级故障排查 |


<details class="orca-details">
<summary>展开完整目录树</summary>

```text
ROMOMO/
├── assets/
├── docs/
│   ├── CAN-FD-Protocol-Manual-V1.1.en.docx
│   ├── CAN-FD-Protocol-Manual-V1.1.zh-CN.docx
│   ├── Firmware-Upgrade-Troubleshooting.en.pdf
│   ├── Firmware-Upgrade-Troubleshooting.zh-CN.pdf
│   ├── Host-Software-User-Manual-V1.1.en.docx
│   ├── Host-Software-User-Manual-V1.1.zh-CN.docx
│   ├── Quick-Start-CAN-FD.en.pdf
│   ├── Quick-Start-CAN-FD.zh-CN.pdf
│   ├── Quick-Start-Serial.en.pdf
│   ├── Quick-Start-Serial.zh-CN.pdf
│   └── RMM-Hardware-Introduction-V1.0.docx
├── modules/
│   ├── RMM10062/   (规格书 + STEP + 硬件图纸 + 负载测试报告)
│   ├── RMM8463/    (规格书 + STEP + 硬件图纸 + 负载测试报告)
│   ├── RMM6562/    (规格书 + STEP + 硬件图纸 + 负载测试报告)
│   └── RMM5552/    (规格书 + STEP + 负载测试报告)
├── LICENSE
├── LICENSES.md
├── README.md
└── README.zh-CN.md
```

</details>

### 克隆仓库

```bash
git clone https://github.com/Roboparty/ROMOMO.git
```

## 许可声明


| 资料范围                              | 适用协议                                                            | 备注                               |
| --------------------------------- | --------------------------------------------------------------- | -------------------------------- |
| **硬件设计**（STEP 模型、技术图纸、规格书文件）      | [CERN-OHL-W-2.0](LICENSE)                                       | 完整范围见 [LICENSES.md](LICENSES.md) |
| **文档与测试资料**（README、图片、手册、测试报告与用例） | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | 完整范围见 [LICENSES.md](LICENSES.md) |
| **软件、固件与源代码**                     | `GPL-3.0-only`                                                  | 本仓库不包含代码，详见对应代码仓库声明              |


第三方及供应商文件保留原有许可条款。上述协议不授予商标、专利、隐私或肖像权，RoboParty、Roboto Origin 及相关产品标识仍受适用商标规则约束。

> **免责声明**：本仓库资料按现状提供，仅供参考、开发与测试使用。测试报告和测试用例不构成安全保证、性能保证或适用于特定用途的保证，使用前请结合实际硬件、软件版本与运行环境独立验证。

<a id="community"></a>

## 开放共建，连接同行者

交流开发经验，分享你的项目，与 RoboParty 社区一起探索。

<p align="center">

  <a href="https://roboparty.com"><img src="https://img.shields.io/badge/Website-RoboParty-2563EB?style=flat-square&labelColor=6B7280" alt="Website: RoboParty" height="24"></a>
  <a href="https://qm.qq.com/q/JqZNKhqNWK"><img src="https://img.shields.io/badge/QQ-546376843-12B7F5?style=flat-square&logo=tencentqq&logoColor=white" alt="QQ 群：546376843" height="24"></a>
  <a href="assets/wechat.png"><img src="https://img.shields.io/badge/WeChat-RoboParty-07C160?style=flat-square&logo=wechat&logoColor=white" alt="微信：RoboParty 交流群" height="24"></a>
  <a href="https://x.com/RoboParty_DEV"><img src="https://img.shields.io/badge/X-%40RoboParty_DEV-181818?style=flat-square&logo=x&logoColor=white" alt="X：@RoboParty_DEV" height="24"></a>
  <a href="https://discord.gg/DTcW6rR3Xa"><img src="https://img.shields.io/badge/Discord-roboparty-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord：roboparty" height="24"></a>
  <a href="https://t.me/RoboParty_channel1"><img src="https://img.shields.io/badge/Telegram-RoboParty-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram：RoboParty_channel1" height="24"></a>
  <a href="https://space.bilibili.com/3546938634930456"><img src="https://img.shields.io/badge/Bilibili-roboparty-FB7299?style=flat-square&logo=bilibili&logoColor=white" alt="哔哩哔哩：roboparty" height="24"></a>

</p>

<h3 align="center">RoboParty 生态</h3>

<p align="center">

  <a href="https://github.com/Roboparty/RP1"><img src="https://opengraph.githubassets.com/1/Roboparty/RP1" alt="RP1" width="24%"></a>
  <a href="https://github.com/Roboparty/Party_OS"><img src="https://opengraph.githubassets.com/1/Roboparty/Party_OS" alt="Party_OS" width="24%"></a>
  <a href="https://github.com/Roboparty/roboto_origin"><img src="https://opengraph.githubassets.com/f44bef10dbc6297cb05885961f85cf827ff0fce1ddd05ab08623bc02f79d338b/Roboparty/roboto_origin" alt="roboto_origin" width="24%"></a>
  <a href="https://github.com/Roboparty/human-humanoid-tools"><img src="https://opengraph.githubassets.com/1/Roboparty/human-humanoid-tools" alt="human-humanoid-tools" width="24%"></a>

</p>

---

<p align="center">

  <strong>RoboParty</strong><br>
  硬件开放，智能开放，可能性属于每一个人。

</p>

<p align="center">

  <a href="LICENSES.md">CERN-OHL-W-2.0 &amp; CC BY-SA 4.0</a> &nbsp; · &nbsp; © <a href="https://roboparty.com">RoboParty</a> &nbsp; · &nbsp; <a href="#top">返回顶部</a>

</p>
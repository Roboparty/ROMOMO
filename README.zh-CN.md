<a id="top"></a>

<div align="center">

# ROMOMO 开源关节模组

<img src="assets/motor-exploded-cropped.gif" alt="ROMOMO 关节模组结构爆炸图" width="640">

<br>

[![模组数量](https://img.shields.io/badge/Modules-8-1971c2?style=flat-square)](#介绍)
[![官网模组产品页](https://img.shields.io/badge/Product-ROMOMO-0b7285?style=flat-square)](https://roboparty.com/products/ROMOMO)
[![开源协议](https://img.shields.io/badge/License-CERN--OHL--W--2.0%20%26%20CC--BY--SA--4.0-2f9e44?style=flat-square)](LICENSES.md)

[English](README.md) · [文档手册](#文档手册) · [目录与下载](#目录与下载) · [许可声明](#许可声明) · [社区交流](#community)

</div>

## 介绍

ROMOMO 是 [RoboParty（萝博派对）](https://roboparty.com/products/ROMOMO) 开源的关节模组，身形紧凑、扭矩强劲。涵盖 **RMM** 与 **EDU** 两大系列共 **8 款**模组，最高峰值转矩可达 **160N·m**（RMM10062），适配人形机器人多关节及科研教育场景。

- **高扭矩小体积**：紧凑轻量化机身释放强劲扭矩，适配人形机器人手腕、颈部、双臂、肩膀、腰部、大腿及小腿等多关节安装。
- **抱箍固定**：采用抱箍式安装结构，拆装便捷，关节对位固定稳定可靠。
- **中空走线**：中心预留中空走线通道，整机布线整洁不外露。
- **全开源生态**：硬件图纸、3D 模型（STEP）与规格测试资料完全开放，便于调参调控、整机集成与二次开发。


### RMM 系列

高性能关节模组，全系采用双编码器。`2E` 型号支持 CAN FD / EtherCAT 双总线与中空走线，`2C` 型号支持 CAN FD。

| 型号 | 适配部位 | 尺寸 / 重量 | 减速比 | 额定 / 峰值转速 | 额定 / 峰值转矩 | 资料直达 |
|---|---|---|---:|---:|---:|---|
| [**RMM10062-2E**](modules/RMM10062/) | 腰部 · 大腿 | Φ100×61.7mm · ≤1260g | 22 | 80/130RPM | 44/160N·m | [规格书](modules/RMM10062/RMM10062-2E-Spec-V1.0.pdf) · [STEP](modules/RMM10062/RMM10062-2E-V1.0.STEP) · [测试报告](modules/RMM10062/RMM10062-2E-Test-Report-V1.0.pdf) |
| [**RMM8463-2E**](modules/RMM8463/) | 肩膀 · 大腿 | Φ84×63mm · <800g | 20 | 60/155RPM | 20/68N·m | [规格书](modules/RMM8463/RMM8463-2E-Spec-V1.0.pdf) · [STEP](modules/RMM8463/RMM8463-2E-V1.0.STEP) |
| [**RMM6562-2E**](modules/RMM6562/) | 颈部 · 双臂 · 小腿 | Φ65×61.2mm · 520g | 19.5 | 60/200RPM | 10/35N·m | [规格书](modules/RMM6562/RMM6562-2E-Spec-V1.0.pdf) · [STEP](modules/RMM6562/RMM6562-2E-V1.0.STEP) · [测试报告](modules/RMM6562/RMM6562-2E-Test-Report-V1.0.pdf) |
| [**RMM5552-2C**](modules/RMM5552/) | 手腕 | Φ55×52mm · ≤380g | 36 | 153/189RPM | 9/30N·m | [规格书](modules/RMM5552/RMM5552-2C-Spec-V1.0.pdf) · [STEP](modules/RMM5552/RMM5552-2C-V1.0.STEP) |

### EDU 系列

面向教育与科研场景的关节模组，全系采用 CAN FD 总线。

| 型号 | 尺寸 / 重量 | 减速比 | 额定 / 峰值转速 | 额定 / 峰值转矩 | 资料直达 |
|---|---|---:|---:|---:|---|
| [**EDU12055-2C**](modules/EDU12055/) | Φ120×55.5mm · 1420g | 9 | 167/200RPM | 40/120N·m | [规格书](modules/EDU12055/EDU12055-2C-Spec-V1.0.pdf) · [STEP](modules/EDU12055/EDU12055-2C-V1.0.STEP) |
| [**EDU5757-2C**](modules/EDU5757/) | Φ57×56.5mm · 416g | 42 | 60/117RPM | 9/30N·m | [规格书](modules/EDU5757/EDU5757-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5757/EDU5757-2C-V1.0.STEP) |
| [**EDU5552-2C**](modules/EDU5552/) | Φ55×52mm · ≤380g | 36 | 153/189RPM | 9/30N·m | [规格书](modules/EDU5552/EDU5552-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5552/EDU5552-2C-V1.0.STEP) |
| [**EDU5747-2C**](modules/EDU5747/) | Φ57×47mm · 310g | 10 | 330/410RPM | 3/7N·m | [规格书](modules/EDU5747/EDU5747-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5747/EDU5747-2C-V1.0.STEP) |

> 以上参数均核对自 [`modules/`](modules/) 目录中各型号公开规格书与测试报告；峰值参数对应短时工况，具体结构加工与电气选型请以对应型号官方规格书为准。


## 文档手册

| 分类 | 文档 | 版本 / 日期 | 内容概要 |
|---|---|---|---|
| **通用文档** | [CAN FD 通信协议手册](docs/CAN-FD-Protocol-Manual-V0.4.pdf) | V0.4 · 2026-10-08 | 自定义 CAN FD 协议帧格式、控制模式与状态反馈定义 |
| **通用文档** | [RMM 关节模组硬件介绍](docs/RMM-Hardware-Introduction-V1.0.pdf) | V1.0 · 2026-10-13 | RMM 系列硬件架构、驱动板及双总线接口说明 |
| **通用文档** | [上位机使用手册](docs/Host-Software-User-Manual-V1.0.pdf) | V1.0 · 2026-10 | 配套上位机软件安装、参数标定与调试流程 |
| **测试规范** | [Pre-DV 测试内容规范](test/Pre-DV-Test-Specification-V1.0.pdf) | V1.0 · 2026-08-31 | Pre-DV 阶段机械、电气与控制验证项目及判定标准 |
| **测试规范** | [关节模组测试用例](test/Pre-DV-Test-Cases-V1.0.pdf) | V1.0 · 2026-08-31 | RoboParty 关节模组 Pre-DV 测试用例清单 |


## 目录与下载

### 仓库结构

| 目录 | 说明 |
|---|---|
| [`modules/`](modules/) | 8 款模组独立子目录，均含规格书（PDF）与 3D 模型（STEP），`RMM10062` / `RMM6562` 另含测试报告 |
| [`docs/`](docs/) | 全系列通用的协议手册、硬件介绍与上位机使用文档 |
| [`test/`](test/) | Pre-DV 阶段测试内容规范与测试用例清单 |

<details>
<summary>展开完整目录树</summary>

```text
ROMOMO/
├── docs/
│   ├── CAN-FD-Protocol-Manual-V0.4.pdf
│   ├── Host-Software-User-Manual-V1.0.pdf
│   └── RMM-Hardware-Introduction-V1.0.pdf
├── test/
│   ├── Pre-DV-Test-Cases-V1.0.pdf
│   └── Pre-DV-Test-Specification-V1.0.pdf
├── modules/
│   ├── RMM10062/   (spec + STEP + test report)
│   ├── RMM8463/    (spec + STEP)
│   ├── RMM6562/    (spec + STEP + test report)
│   ├── RMM5552/    (spec + STEP)
│   ├── EDU12055/   (spec + STEP)
│   ├── EDU5757/    (spec + STEP)
│   ├── EDU5552/    (spec + STEP)
│   └── EDU5747/    (spec + STEP)
├── LICENSE
├── LICENSES.md
├── README.md
└── README.zh-CN.md
```

</details>

### 克隆仓库

> 本仓库中的 8 份 STEP 3D 模型通过 **Git LFS** 管理，克隆前请先安装并启用 Git LFS。

```bash
git lfs install
git clone https://github.com/Roboparty/ROMOMO.git
```

如果已通过普通方式克隆但 STEP 模型缺失，请在仓库根目录执行：

```bash
git lfs pull
```

## 许可声明

| 资料范围 | 适用协议 | 备注 |
|---|---|---|
| **硬件设计**（STEP 模型、技术图纸、规格书及制造文件） | [CERN-OHL-W-2.0](LICENSE) | 完整范围见 [LICENSES.md](LICENSES.md) |
| **文档与测试资料**（README、图片、手册、测试报告与用例） | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | 完整范围见 [LICENSES.md](LICENSES.md) |
| **软件、固件与源代码** | `GPL-3.0-only` | 本仓库不包含代码，详见对应代码仓库声明 |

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

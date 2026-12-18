<a id="top"></a>

<div align="center">

# ROMOMO Open-Source Joint Modules

<img src="assets/motor-exploded-cropped.gif" alt="ROMOMO joint module exploded view" width="640">

<br>

[![Modules](https://img.shields.io/badge/Modules-4-1971c2?style=flat-square)](#joint-modules)
[![Product Page](https://img.shields.io/badge/Product-ROMOMO-0b7285?style=flat-square)](https://roboparty.com/romodynamics_actuator)
[![License](https://img.shields.io/badge/License-CERN--OHL--W--2.0%20%26%20CC--BY--SA--4.0-2f9e44?style=flat-square)](LICENSES.md)

[中文说明](README.zh-CN.md) · [Quick Start](#quick-start) · [Documentation](#documentation) · [Repository and Download](#repository-and-download) · [License](#license) · [Community](#community)

</div>

## Introduction

ROMOMO is a series of high-performance open-source joint modules by [RoboParty](https://roboparty.com/romodynamics_actuator), featuring a compact form factor and strong torque output, with peak torque of up to **160N·m**.

- **Compact, High-Torque**: A compact, lightweight body delivers strong torque, suited to humanoid wrist, neck, arm, shoulder, waist, thigh, and calf joints.
- **Clamp Mounting**: Clamp-style mounting for quick assembly and disassembly, with stable and reliable joint alignment.
- **Hollow-Shaft Routing**: A central hollow passage keeps cabling clean and fully enclosed.
- **Open-Source Ecosystem**: Hardware drawings, 3D models (STEP), and specification/test materials are open for tuning, system integration, and further development.

https://github.com/user-attachments/assets/838467ad-2f95-4025-b600-2b2936c11b17

## Joint Modules

RMM series joint modules with dual encoders. `2E` models support dual CAN FD / EtherCAT buses and hollow-shaft routing; `2C` models support CAN FD.

| Model | Dimensions / Weight | Gear Ratio | Rated / Peak Speed | Rated / Peak Torque | Resources |
|---|---|---:|---:|---:|---|
| [**RMM10062-2E**](modules/RMM10062/) | Φ100×62mm · &lt;1260g | 22 | 80/130RPM | 44/160N·m | [Spec](modules/RMM10062/RMM10062-2E-Spec-V1.0.pdf) · [STEP](modules/RMM10062/RMM10062-2E-V1.0.STEP) · [Hardware drawings](modules/RMM10062/RMM10062-2E-Hardware-Drawings.pdf) · [Load test](modules/RMM10062/RMM10062-2E-Load-Test-Report-V1.0.en.xlsx) |
| [**RMM8463-2E**](modules/RMM8463/) | Φ84×63mm · &lt;800g | 20 | 60/155RPM | 20/68N·m | [Spec](modules/RMM8463/RMM8463-2E-Spec-V1.0.pdf) · [STEP](modules/RMM8463/RMM8463-2E-V1.0.STEP) · [Hardware drawings](modules/RMM8463/RMM8463-2E-Hardware-Drawings.pdf) · [Load test](modules/RMM8463/RMM8463-2E-Load-Test-Report-V1.0.en.xlsx) |
| [**RMM6562-2E**](modules/RMM6562/) | Φ65×62mm · &lt;520g | 19.5 | 60/200RPM | 10/35N·m | [Spec](modules/RMM6562/RMM6562-2E-Spec-V1.0.pdf) · [STEP](modules/RMM6562/RMM6562-2E-V1.0.STEP) · [Load test](modules/RMM6562/RMM6562-2E-Load-Test-Report-V1.0.en.xlsx) |
| [**RMM5552-2C**](modules/RMM5552/) | Φ55×52mm · &lt;380g | 36 | 153/189RPM | 9/30N·m | [Spec](modules/RMM5552/RMM5552-2C-Spec-V1.0.pdf) · [STEP](modules/RMM5552/RMM5552-2C-V1.0.STEP) · [Load test](modules/RMM5552/RMM5552-2C-Load-Test-Report-V1.0.en.xlsx) |

> Parameters above are official nominal values, with dimensions rounded to the nearest millimeter. Peak ratings describe short-duration operation. For mechanical design and electrical selection, refer to the specification sheet of each model in [`modules/`](modules/).
>
> For details on EDU series joint modules, see [ROMOMO-edu](https://github.com/Roboparty/ROMOMO-edu).

## Quick Start

### 1. Host Software

Download RoboDrive from [ROMOMO-GUI](https://github.com/Roboparty/ROMOMO-GUI). If you use the prebuilt version, run the executable directly. The Qt Creator instructions in the CAN FD guide apply only when running from source.

Follow the [CAN FD connection guide](docs/Quick-Start-CAN-FD.en.pdf) or the [USB serial connection guide](docs/Quick-Start-Serial.en.pdf) to connect and scan for modules. See the [Host Software User Manual](docs/Host-Software-User-Manual-V1.1.en.docx) for parameter settings, motion tests, and firmware upgrades.

### 2. Python

```bash
pip install romomo-motors
```

Integrate the modules into your own control programs: enable/disable modules over CAN FD, command up to 8 modules at once in MIT (impedance) control mode (position, velocity, Kp, Kd, feed-forward torque), and read back position, velocity, current, temperature, and fault codes in real time. Source code is available at [ROMOMO-pip](https://github.com/Roboparty/ROMOMO-pip), built on [roboparty_motors](https://github.com/Roboparty/roboparty_motors); see the [CAN FD Protocol Manual](docs/CAN-FD-Protocol-Manual-V1.1.en.docx) for the underlying protocol.

## Documentation

| Category | Document | Version / Date | Summary |
|---|---|---|---|
| **Manual** | [CAN FD Protocol Manual](docs/CAN-FD-Protocol-Manual-V1.1.en.docx) | V1.1 · 2026-12-15 | CAN FD frame formats, control modes, model-specific ranges, and status feedback |
| **Manual** | [Host Software User Manual](docs/Host-Software-User-Manual-V1.1.en.docx) | V1.1 · 2026-12 | Configure, calibrate, and debug modules in RoboDrive |
| **Troubleshooting** | [Firmware Upgrade Troubleshooting](docs/Firmware-Upgrade-Troubleshooting.en.pdf) | 2026-12-02 | Fixes for serial or CAN FD upgrade timeouts and undetected modules |
| **Quick Start** | [USB Serial Connection Guide](docs/Quick-Start-Serial.en.pdf) | 2026-11-24 | Connect a module over USB serial and scan for it in the host software |
| **Quick Start** | [CAN FD Connection Guide](docs/Quick-Start-CAN-FD.en.pdf) | 2026-11-24 | Connect a module over CAN FD and scan for it in the host software |
| **Manual** | [RMM Hardware Introduction](docs/RMM-Hardware-Introduction-V1.0.docx) | V1.0 · 2026-11-18 | RMM series hardware architecture, driver boards, and dual-bus interfaces |

## Repository and Download

### Repository Layout

| Directory | Contents |
|---|---|
| [`modules/`](modules/) | Specs, STEP models, and load test reports for all 4 modules, plus hardware drawings for RMM10062 and RMM8463 |
| [`docs/`](docs/) | Connection guides, CAN FD protocol manual, RoboDrive user manual, hardware introduction, and firmware upgrade troubleshooting |

<details>
<summary>Show full directory tree</summary>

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
│   ├── RMM10062/   (spec + STEP + hardware drawings + load test reports)
│   ├── RMM8463/    (spec + STEP + hardware drawings + load test reports)
│   ├── RMM6562/    (spec + STEP + load test reports)
│   └── RMM5552/    (spec + STEP + load test reports)
├── LICENSE
├── LICENSES.md
├── README.md
└── README.zh-CN.md
```

</details>

### Clone the Repository

```bash
git clone https://github.com/Roboparty/ROMOMO.git
```

## License

| Material Scope | License | Notes |
|---|---|---|
| **Hardware designs** (STEP models, technical drawings, spec sheets) | [CERN-OHL-W-2.0](LICENSE) | Full mapping in [LICENSES.md](LICENSES.md) |
| **Documentation & test materials** (READMEs, images, manuals, test reports and cases) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Full mapping in [LICENSES.md](LICENSES.md) |
| **Software, firmware & source code** | `GPL-3.0-only` | No code in this repository; see the license notice of each code repository |

Third-party and vendor-supplied files retain their original terms. These licenses do not grant trademark, patent, privacy, or publicity rights; RoboParty, Roboto Origin, and related marks remain subject to applicable trademark rules.

> **Disclaimer:** Materials in this repository are provided as-is for reference, development, and testing only. Test reports and test cases do not constitute safety, performance, or fitness-for-purpose guarantees. Independently validate against your actual hardware, software versions, and operating environment before use.

<a id="community"></a>

## Built in the Open. Built Together.

Share your development experience and projects, and explore with the RoboParty community.

<p align="center">
  <a href="https://roboparty.com"><img src="https://img.shields.io/badge/Website-RoboParty-2563EB?style=flat-square&labelColor=6B7280" alt="Website: RoboParty" height="24"></a>
  <a href="https://qm.qq.com/q/JqZNKhqNWK"><img src="https://img.shields.io/badge/QQ-546376843-12B7F5?style=flat-square&logo=tencentqq&logoColor=white" alt="QQ group 546376843" height="24"></a>
  <a href="assets/wechat.png"><img src="https://img.shields.io/badge/WeChat-RoboParty-07C160?style=flat-square&logo=wechat&logoColor=white" alt="WeChat: RoboParty community QR code" height="24"></a>
  <a href="https://x.com/RoboParty_DEV"><img src="https://img.shields.io/badge/X-%40RoboParty_DEV-181818?style=flat-square&logo=x&logoColor=white" alt="X: @RoboParty_DEV" height="24"></a>
  <a href="https://discord.gg/DTcW6rR3Xa"><img src="https://img.shields.io/badge/Discord-roboparty-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord: roboparty" height="24"></a>
  <a href="https://t.me/RoboParty_channel1"><img src="https://img.shields.io/badge/Telegram-RoboParty-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram: RoboParty_channel1" height="24"></a>
  <a href="https://space.bilibili.com/3546938634930456"><img src="https://img.shields.io/badge/Bilibili-roboparty-FB7299?style=flat-square&logo=bilibili&logoColor=white" alt="Bilibili: roboparty" height="24"></a>
</p>

<h3 align="center">The RoboParty Ecosystem</h3>

<p align="center">
  <a href="https://github.com/Roboparty/RP1"><img src="https://opengraph.githubassets.com/1/Roboparty/RP1" alt="RP1" width="24%"></a>
  <a href="https://github.com/Roboparty/Party_OS"><img src="https://opengraph.githubassets.com/1/Roboparty/Party_OS" alt="Party_OS" width="24%"></a>
  <a href="https://github.com/Roboparty/roboto_origin"><img src="https://opengraph.githubassets.com/f44bef10dbc6297cb05885961f85cf827ff0fce1ddd05ab08623bc02f79d338b/Roboparty/roboto_origin" alt="roboto_origin" width="24%"></a>
  <a href="https://github.com/Roboparty/human-humanoid-tools"><img src="https://opengraph.githubassets.com/1/Roboparty/human-humanoid-tools" alt="human-humanoid-tools" width="24%"></a>
</p>

---

<p align="center">
  <strong>RoboParty</strong><br>
  Open hardware. Open intelligence. Shared possibility.
</p>

<p align="center">
  <a href="LICENSES.md">CERN-OHL-W-2.0 &amp; CC BY-SA 4.0</a> &nbsp; · &nbsp; © <a href="https://roboparty.com">RoboParty</a> &nbsp; · &nbsp; <a href="#top">Back to top</a>
</p>

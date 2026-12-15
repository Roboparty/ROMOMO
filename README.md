<a id="top"></a>

<div align="center">

# ROMOMO Open-Source Joint Modules

<img src="assets/motor-exploded-cropped.gif" alt="ROMOMO joint module exploded view" width="640">

<br>

[![Modules](https://img.shields.io/badge/Modules-8-1971c2?style=flat-square)](#introduction)
[![Product Page](https://img.shields.io/badge/Product-ROMOMO-0b7285?style=flat-square)](https://roboparty.com/products/ROMOMO)
[![License](https://img.shields.io/badge/License-CERN--OHL--W--2.0%20%26%20CC--BY--SA--4.0-2f9e44?style=flat-square)](LICENSES.md)

[中文说明](README.zh-CN.md) · [Documentation](#documentation) · [Repository and Download](#repository-and-download) · [License](#license) · [Community](#community)

</div>

## Introduction

ROMOMO is an open-source joint module lineup by [RoboParty](https://roboparty.com/products/ROMOMO), featuring a compact form factor and high torque output. It spans **8 modules** across the **RMM** and **EDU** series, delivering up to **160N·m** peak torque (RMM10062) for humanoid multi-joint integration, research, and education.

- **Compact, High-Torque**: Lightweight, space-saving body delivering strong output torque across humanoid wrist, neck, arm, shoulder, waist, thigh, and calf joints.
- **Clamp Mounting**: Clamp-style mechanical interface for quick assembly, disassembly, and reliable joint alignment.
- **Hollow-Shaft Routing**: Built-in central hollow-shaft passage for clean internal cabling without exposed wires.
- **Open-Source Ecosystem**: Hardware drawings, 3D models (STEP), and specification/test materials are fully open to facilitate tuning, integration, and secondary development.


### RMM Series

High-performance joint modules with dual encoders. `2E` models support dual CAN FD / EtherCAT buses and hollow-shaft routing, while `2C` models support CAN FD.

| Model | Joint | Dimensions / Weight | Ratio | Rated / Peak Speed | Rated / Peak Torque | Resources |
|---|---|---|---:|---:|---:|---|
| [**RMM10062-2E**](modules/RMM10062/) | Waist · Thigh | Φ100×61.7mm · ≤1260g | 22 | 80/130RPM | 44/160N·m | [Spec](modules/RMM10062/RMM10062-2E-Spec-V1.0.pdf) · [STEP](modules/RMM10062/RMM10062-2E-V1.0.STEP) · [Report](modules/RMM10062/RMM10062-2E-Test-Report-V1.0.pdf) |
| [**RMM8463-2E**](modules/RMM8463/) | Shoulder · Thigh | Φ84×63mm · <800g | 20 | 60/155RPM | 20/68N·m | [Spec](modules/RMM8463/RMM8463-2E-Spec-V1.0.pdf) · [STEP](modules/RMM8463/RMM8463-2E-V1.0.STEP) |
| [**RMM6562-2E**](modules/RMM6562/) | Neck · Arms · Calf | Φ65×61.2mm · 520g | 19.5 | 60/200RPM | 10/35N·m | [Spec](modules/RMM6562/RMM6562-2E-Spec-V1.0.pdf) · [STEP](modules/RMM6562/RMM6562-2E-V1.0.STEP) · [Report](modules/RMM6562/RMM6562-2E-Test-Report-V1.0.pdf) |
| [**RMM5552-2C**](modules/RMM5552/) | Wrist | Φ55×52mm · ≤380g | 36 | 153/189RPM | 9/30N·m | [Spec](modules/RMM5552/RMM5552-2C-Spec-V1.0.pdf) · [STEP](modules/RMM5552/RMM5552-2C-V1.0.STEP) |

### EDU Series

Joint modules designed for education and research, using the CAN FD bus across the lineup.

| Model | Dimensions / Weight | Ratio | Rated / Peak Speed | Rated / Peak Torque | Resources |
|---|---|---:|---:|---:|---|
| [**EDU12055-2C**](modules/EDU12055/) | Φ120×55.5mm · 1420g | 9 | 167/200RPM | 40/120N·m | [Spec](modules/EDU12055/EDU12055-2C-Spec-V1.0.pdf) · [STEP](modules/EDU12055/EDU12055-2C-V1.0.STEP) |
| [**EDU5757-2C**](modules/EDU5757/) | Φ57×56.5mm · 416g | 42 | 60/117RPM | 9/30N·m | [Spec](modules/EDU5757/EDU5757-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5757/EDU5757-2C-V1.0.STEP) |
| [**EDU5552-2C**](modules/EDU5552/) | Φ55×52mm · ≤380g | 36 | 153/189RPM | 9/30N·m | [Spec](modules/EDU5552/EDU5552-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5552/EDU5552-2C-V1.0.STEP) |
| [**EDU5747-2C**](modules/EDU5747/) | Φ57×47mm · 310g | 10 | 330/410RPM | 3/7N·m | [Spec](modules/EDU5747/EDU5747-2C-Spec-V1.0.pdf) · [STEP](modules/EDU5747/EDU5747-2C-V1.0.STEP) |

> Parameters above are verified against the published specification sheets and test reports in [`modules/`](modules/). Peak ratings describe short-duration operation; refer to the corresponding official specification sheets for mechanical design and electrical selection.


## Documentation

| Category | Document | Version / Date | Summary |
|---|---|---|---|
| **Manual** | [CAN FD Protocol Manual](docs/CAN-FD-Protocol-Manual-V0.4.pdf) | V0.4 · 2026-10-08 | Custom CAN FD frame format, control modes, and telemetry feedback |
| **Manual** | [RMM Hardware Introduction](docs/RMM-Hardware-Introduction-V1.0.pdf) | V1.0 · 2026-10-13 | RMM series hardware architecture, driver board, and dual-bus interfaces |
| **Manual** | [Host Software User Manual](docs/Host-Software-User-Manual-V1.0.pdf) | V1.0 · 2026-10 | Companion host software installation, calibration, and debugging guide |
| **Testing** | [Pre-DV Test Specification](test/Pre-DV-Test-Specification-V1.0.pdf) | V1.0 · 2026-08-31 | Pre-DV mechanical, electrical, and control verification items and criteria |
| **Testing** | [Pre-DV Test Cases](test/Pre-DV-Test-Cases-V1.0.pdf) | V1.0 · 2026-08-31 | RoboParty joint-module Pre-DV test case checklist |


## Repository and Download

### Repository Layout

| Directory | Contents |
|---|---|
| [`modules/`](modules/) | Per-module folders containing spec sheet (PDF), 3D CAD model (STEP), and test reports (`RMM10062`, `RMM6562`) |
| [`docs/`](docs/) | Shared technical manuals (CAN FD protocol, hardware introduction, host software) |
| [`test/`](test/) | Pre-DV verification test specification and test case checklist |

<details>
<summary>Show full directory tree</summary>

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

### Clone the Repository

> The 8 STEP 3D models are stored via **Git LFS**. Install and enable Git LFS before cloning.

```bash
git lfs install
git clone https://github.com/Roboparty/ROMOMO.git
```

If you already cloned without Git LFS and the STEP models are missing, run from the repository root:

```bash
git lfs pull
```

## License

| Material Scope | License | Notes |
|---|---|---|
| **Hardware designs** (STEP models, technical drawings, specs, manufacturing files) | [CERN-OHL-W-2.0](LICENSE) | Full mapping in [LICENSES.md](LICENSES.md) |
| **Documentation & test materials** (READMEs, images, manuals, reports, test cases) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Full mapping in [LICENSES.md](LICENSES.md) |
| **Software, firmware & source code** | `GPL-3.0-only` | Not included here; governed by their respective code repositories |

Third-party and vendor-supplied files retain their original terms. These licenses do not grant trademark, patent, privacy, or publicity rights; RoboParty, Roboto Origin, and related marks remain subject to applicable trademark rules.

> **Disclaimer:** Materials are provided as-is for reference, development, and testing. Test reports and test cases do not constitute safety, performance, or fitness-for-purpose guarantees. Independently validate against actual hardware, firmware versions, and operating environments before use.

<a id="community"></a>

## Built in the Open. Built Together.

Meet the community, share your work, and connect with RoboParty.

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

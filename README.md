# ROMOMO Open Materials

[![Hardware license](https://img.shields.io/badge/license-CERN--OHL--W--2.0-2f9e44?style=flat-square)](LICENSE) [![Docs license](https://img.shields.io/badge/docs-CC--BY--SA--4.0-0b7285?style=flat-square)](https://creativecommons.org/licenses/by-sa/4.0/) [![Modules](https://img.shields.io/badge/modules-8-2f9e44?style=flat-square)](https://github.com/Roboparty/ROMOMO) [![Formats](https://img.shields.io/badge/formats-PDF%20%7C%20Markdown-f08c46?style=flat-square)](https://github.com/Roboparty/ROMOMO)

Public documentation, specifications, and test reports for RoboParty / ROMOMO joint modules.

[中文说明](README.zh-CN.md) · [Browse the files](https://github.com/Roboparty/ROMOMO/tree/master)

![ROMOMO joint module exploded view](motor-exploded-cropped.gif)

## At A Glance

| Module | Rated voltage | Reduction ratio | Rated speed | Peak speed | Rated torque | Peak torque | Evidence |
|---|---:|---:|---:|---:|---:|---:|---|
| RMM10062-2E | 48 V | 22 | 80 RPM | 130 RPM | 44 N·m | 160 N·m | Test report + spec + 3D |
| RMM6562-2E | 48 V | 19.5 | 60 RPM | 200 RPM | 10 N·m | 35 N·m | Test report + spec + 3D |
| RMM8463-2E | 48 V | 20 | 60 RPM | 155 RPM | 20 N·m | 68 N·m | Spec + 3D |
| RMM5552-2C | 48 V | 36 | 153 RPM | 189 RPM | 9 N·m | 30 N·m | Spec + 3D |
| EDU5552-2C | 48 V | 36 | 153 RPM | 189 RPM | 9 N·m | 30 N·m | Spec + 3D |
| EDU5747-2C | 48 V | 10 | 330 RPM | 410 RPM | 3 N·m | 7 N·m | Spec + 3D |
| EDU5757-2C | 48 V | 42 | 60 RPM | 117 RPM | 9 N·m | 30 N·m | Spec + 3D |
| EDU12055-2C | 48 V | 9 | 167 RPM | 200 RPM | 40 N·m | 120 N·m | Spec + 3D |

> Values above are transcribed from the published specification and test-report PDFs. A dash indicates that the value is not listed in the corresponding published specification.

## Document Map

```mermaid
flowchart LR
    A[ROMOMO materials] --> B[Module data]
    A --> C[Common documentation]
    A --> D[Test evidence]
    B --> B1[RMM series]
    B --> B2[EDU series]
    B1 --> B1a[RMM10062 / 6562 / 8463 / 5552]
    B2 --> B2a[EDU5552 / 5747 / 5757 / 12055]
    C --> C1[CAN-FD manual]
    C --> C2[Hardware introduction]
    C --> C3[Host computer manual]
    D --> D1[Test reports]
    D --> D2[Pre-DV test contents]
    D --> D3[Test cases]
```

## Repository Layout

```text
RMM10062/                     RMM10062 spec + 3D model + test report
RMM6562/                      RMM6562 spec + 3D model + test report
RMM8463/                      RMM8463 spec + 3D model
RMM5552/                      RMM5552 spec + 3D model
EDU5552/                      EDU5552 spec + 3D model
EDU5747/                      EDU5747 spec + 3D model
EDU5757/                      EDU5757 spec + 3D model
EDU12055/                     EDU12055 spec + 3D model
CANFD协议手册.pdf              CAN-FD protocol manual
RMM关节模组硬件介绍-V261013.pdf  Hardware introduction
上位机使用手册.pdf              Host computer user manual
关节模组Pre-DV_测试内容_V1.0.pdf  Pre-DV test contents
萝博派对关节模组测试用例v1.0.pdf  Joint-module test cases
```

Each module directory contains the module spec sheet (`*规格书.pdf`) and a STEP 3D model (`*关节模组电机.STEP`); modules with test evidence also include the test report.

STEP models are stored with **Git LFS**. Install it (`git lfs install`) before cloning; if the models are missing after a plain clone, run `git lfs pull`.

## Scope

This repository contains documentation, 3D models, and test materials only. Software, firmware, and source code are not included here and are licensed separately under the `GPL-3.0-only` license declared by their respective code repositories.

## License

RoboParty-owned hardware designs (mechanical CAD/STEP models, technical drawings, module specification sheets, and manufacturing documents) are licensed under [CERN-OHL-W-2.0](LICENSE). Documentation, images, and test materials are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Third-party files retain their original terms. See [LICENSES.md](LICENSES.md) for the scope of each licence.

These licences do not grant trademark, patent, privacy, publicity, or third-party rights. RoboParty, Roboto Origin, and related product marks remain subject to applicable trademark rules.

## Disclaimer

The materials are provided as-is for reference, development, and testing. Test reports and test cases do not constitute safety, performance, or fitness-for-purpose guarantees. Validate the materials against the actual hardware, software version, and operating environment before use.


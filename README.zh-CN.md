# ROMOMO 开源资料

[![硬件许可](https://img.shields.io/badge/license-CERN--OHL--W--2.0-2f9e44?style=flat-square)](LICENSE) [![文档许可](https://img.shields.io/badge/docs-CC--BY--SA--4.0-0b7285?style=flat-square)](https://creativecommons.org/licenses/by-sa/4.0/) [![模组数量](https://img.shields.io/badge/modules-8-2f9e44?style=flat-square)](https://github.com/Roboparty/ROMOMO)

RoboParty / ROMOMO 关节模组的公开文档、规格资料和测试报告。

[English README](README.md) · [浏览仓库文件](https://github.com/Roboparty/ROMOMO/tree/master)

![ROMOMO 关节模组爆炸图](motor-exploded-cropped.gif)

## 关键参数

| 模组 | 额定电压 | 减速比 | 额定转速 | 峰值转速 | 额定转矩 | 峰值转矩 | 资料状态 |
|---|---:|---:|---:|---:|---:|---:|---|
| RMM10062-2E | 48 V | 22 | 80 RPM | 130 RPM | 44 N·m | 160 N·m | 测试报告 + 规格书 + 3D |
| RMM6562-2E | 48 V | 19.5 | 60 RPM | 200 RPM | 10 N·m | 35 N·m | 测试报告 + 规格书 + 3D |
| RMM8463-2E | 48 V | 20 | 60 RPM | 155 RPM | 20 N·m | 68 N·m | 规格书 + 3D |
| RMM5552-2C | 48 V | 36 | 153 RPM | 189 RPM | 9 N·m | 30 N·m | 规格书 + 3D |
| EDU5552-2C | 48 V | 36 | 153 RPM | 189 RPM | 9 N·m | 30 N·m | 规格书 + 3D |
| EDU5747-2C | 48 V | 10 | 330 RPM | 410 RPM | 3 N·m | 7 N·m | 规格书 + 3D |
| EDU5757-2C | 48 V | 42 | 60 RPM | 117 RPM | 9 N·m | 30 N·m | 规格书 + 3D |
| EDU12055-2C | 48 V | 9 | 167 RPM | 200 RPM | 40 N·m | 120 N·m | 规格书 + 3D |

> 参数来自仓库中的规格书和测试报告。`—` 表示对应公开规格中未列出该数据。

## 资料关系

```mermaid
flowchart LR
    A[ROMOMO 资料] --> B[模组资料]
    A --> C[通用文档]
    A --> D[测试依据]
    B --> B1[RMM 系列]
    B --> B2[EDU 系列]
    B1 --> B1a[RMM10062 / 6562 / 8463 / 5552]
    B2 --> B2a[EDU5552 / 5747 / 5757 / 12055]
    C --> C1[CAN-FD 协议]
    C --> C2[硬件介绍]
    C --> C3[上位机手册]
    D --> D1[测试报告]
    D --> D2[Pre-DV 测试内容]
    D --> D3[测试用例]
```

## 目录结构

```text
RMM10062/                     RMM10062 规格书 + 3D 模型 + 测试报告
RMM6562/                      RMM6562 规格书 + 3D 模型 + 测试报告
RMM8463/                      RMM8463 规格书 + 3D 模型
RMM5552/                      RMM5552 规格书 + 3D 模型
EDU5552/                      EDU5552 规格书 + 3D 模型
EDU5747/                      EDU5747 规格书 + 3D 模型
EDU5757/                      EDU5757 规格书 + 3D 模型
EDU12055/                     EDU12055 规格书 + 3D 模型
CANFD协议手册.pdf              CAN-FD 协议手册
RMM关节模组硬件介绍-V261013.pdf  关节模组硬件介绍
上位机使用手册.pdf              上位机使用手册
关节模组Pre-DV_测试内容_V1.0.pdf  Pre-DV 测试内容
萝博派对关节模组测试用例v1.0.pdf  关节模组测试用例
```

每个模组目录包含规格书（`*规格书.pdf`）与 STEP 3D 模型（`*关节模组电机.STEP`）；有测试依据的模组另含测试报告。

STEP 模型使用 **Git LFS** 管理。克隆前请先安装（`git lfs install`）；若普通 clone 后模型缺失，执行 `git lfs pull`。

## 范围

本仓库只包含文档、3D 模型和测试资料，不包含软件、固件或源代码。代码根据对应代码仓库声明的 `GPL-3.0-only` 许可证单独授权。

## 许可证

RoboParty 自有硬件设计（机械 CAD/STEP 模型、技术图纸、模组规格书及制造文件）采用 [CERN-OHL-W-2.0](LICENSE)。说明文档、图片与测试资料采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。第三方文件保留原有许可条款，具体适用范围见 [LICENSES.md](LICENSES.md)。

上述协议不授予商标、专利、隐私、肖像或第三方内容相关权利。RoboParty、Roboto Origin 及相关产品标识仍受适用的商标规则约束。

## 免责声明

资料按现状提供，仅供参考、开发和测试使用。测试报告和测试用例不构成安全保证、性能保证或适用于特定用途的保证。使用前请结合实际硬件、软件版本和运行环境独立验证。


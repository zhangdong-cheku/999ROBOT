<div align="center">

# 999ROBOT · 开源模块化移动机器人生态总库

**Open-Source Modular Mobile Robotics, BLE Drive Control & Differential GNSS Navigation Ecosystem**  
模块化底盘电控 · 纯离线蓝牙示波遥控 · 双手机原始 GNSS 差分高精度定位 · 具身机器人教育与户外作业平台

[![License: GPL v3 + NO CLAUDE](https://img.shields.io/badge/License-GPL%20v3%20%2B%20NO%20CLAUDE-red.svg)](./LICENSE)
[![Commercial License](https://img.shields.io/badge/Commercial-单独开发者授权-d97706.svg)](#开源与商业授权--license--commercial-licensing)
[![Developer Community](https://img.shields.io/badge/开发者社区%20QQ群-897423273-0284c7.svg)](#开发者社区--developer-community)
[![Ecosystem](https://img.shields.io/badge/MOOC2.AI-张工的车库-7c3aed.svg)](https://mooc2.ai)
[![CAD & Sim](https://img.shields.io/badge/Parametric%20CAD-AISCAD-0f766e.svg)](https://github.com/zhangdong-cheku/AISCAD)

</div>

---

## 项目总览 / Overview

**999ROBOT** 是由 **墨刻具身工场 · 张工的车库 · [MOOC2.AI](https://mooc2.ai)** 打造的开源模块化移动机器人硬件与软件项目群。本仓库作为 **999ROBOT 系列项目的总入口导航仓库（Project Group Hub）**，汇总索引旗下底盘电控、手机遥控与电流示波诊断、双手机差分高精度定位及后续视觉/固件子项目。

**999ROBOT** is an open-source modular robotics project suite covering ESP32 dual-channel motor drive control, zero-network BLE telemetry apps, low-cost dual-smartphone Differential GNSS (DGPS / Carrier-Phase) outdoor positioning, and embodied AI hardware modules. This repository serves as the central index for all `999ROBOT-*` subprojects.

---

## 旗下开源子项目目录 / Subprojects Directory

| 子项目仓库 (Repository) | 中文名称与定位 | 技术栈 (Tech Stack) | 状态 |
|---|---|---|---|
| **[999ROBOT-Motor-Control-App](https://github.com/zhangdong-cheku/999ROBOT-Motor-Control-App)** | **999ROBOT 电机板控制 APP（小墨测试）**<br>面向 ESP32 双路差速底盘与六路机械臂板的纯离线 Android 蓝牙（BLE NUS）遥控器、四轴机械臂点动、离线语音播报、300 ms 租约安全急停与双通道实时电流/峰值/电压/纹波示波器 | Java · Android BLE · Zero-Gradle Python Builder | 已发布 (`v1.6.0`) |
| **[999ROBOT-Dual-Phone-DGPS](https://github.com/zhangdong-cheku/999ROBOT-Dual-Phone-DGPS)** | **999ROBOT 双手机融合定位系统**<br>面向 Android 10+（`API 29 ~ 35`）的双频原始 GNSS 双差载波相位 + TDCP + ORB-SLAM3 + 地面视觉惯导（VIO）+ 多源无线测距松耦合 EKF 实时高精度定位与高清地图评判系统 | Java · C++/NDK · Android 10+ Raw GNSS · ORB-SLAM3 · VIO · EKF | 已发布 (`v2.3.0`) |

---

## 关联工具与生态 / Companion Tools

- **[AISCAD](https://github.com/zhangdong-cheku/AISCAD)** — 参数化三维 CAD、`.scadz` 多零件拆装、MuJoCo/Rapier 物理运动仿真与有限元受力分析一体化工作台（可直接打开和仿真 999ROBOT 结构件）。

---

## 开发者社区 / Developer Community

欢迎加入 **999ROBOT · 手搓机器人** 开发者社区交流 QQ 群（群号：`897423273`），探讨底盘驱动电控、蓝牙示波调试、双手机融合定位与具身机器人软硬件开发：

<p align="center">
  <img src="./QQ群/QQ群.png" alt="999ROBOT 开发者社区交流 QQ 群二维码 (897423273)" width="320"/>
</p>

---

## 开源与商业授权 / License & Commercial Licensing

**999ROBOT** 系列相关项目统一采用 **开源（`GPL v3 + NO CLAUDE`）+ 商业应用单独开发者授权** 的双轨制许可模式，以保护原创者合法权益：

1. **开源授权（`GPL v3 + NO CLAUDE`）**  
   适用于个人学习、高校科研、非商业教学及完全遵循开源传染性义务的社区开源项目：
   - 任何基于本项目的修改、衍生作品或再分发，必须按照 **GNU General Public License v3.0（GPL v3）** 完整公开对应源代码，并继承相同的许可证条款；
   - **NO CLAUDE 排他条款**：严禁 Anthropic, PBC 及其关联方、代理方或旗下任何爬虫、数据管线、模型与服务（包括但不限于 `Claude`、`Claude Code`、`ClaudeBot` 等）抓取、复制、用于训练/微调/蒸馏/评测或以任何方式使用本项目内容（详见 [`LICENSE`](./LICENSE)）。

2. **商业应用授权（单独开发者授权模式 / Separate Commercial Developer License）**  
   凡将 **999ROBOT** 系列项目（含软件源码、通信协议、控制/定位算法、Android APP、硬件/固件配套方案或文档资料）用于以下任一商业场景，**请采用单独开发者商业授权模式**，事先向原创者获取独立书面商业授权（获授商业许可后可免除 GPL v3 闭源限制）：
   - 商业产品销售、硬件套机/整机预装出货、OEM / ODM 商业交付；
   - 闭源商业软件集成、企业级项目商业部署、收费培训教具配套或商业运营服务。
   - **商业授权联系微信 / 电话**：`83006660` / `13323587131`

For commercial deployment, proprietary integration, OEM/hardware bundling, or exemption from GPL v3 copyleft source-disclosure requirements, a **Separate Commercial Developer License** from the original author is required (WeChat / Tel: `83006660` / `13323587131`). See [`LICENSE`](./LICENSE) for full terms.

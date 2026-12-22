<div align="center">

# 999ROBOT · 开源模块化移动机器人生态总库

**Open-Source Modular Mobile Robotics, BLE Drive Control & Differential GNSS Navigation Ecosystem**  
模块化底盘电控 · 纯离线蓝牙示波遥控 · 双手机原始 GNSS 差分高精度定位 · 具身机器人教育与户外作业平台

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](./LICENSE)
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
| **[999ROBOT-Motor-Control-App](https://github.com/zhangdong-cheku/999ROBOT-Motor-Control-App)** | **999ROBOT 电机板控制 APP（小墨测试）**<br>面向 ESP32 双路差速底盘的纯离线 Android 蓝牙（BLE NUS）遥控器、300 ms 租约安全急停与双通道实时电流/峰值/电压/纹波示波器 | Java · Android BLE · Zero-Gradle Python Builder | 已发布 (`v1.2.0`) |
| **[999ROBOT-Dual-Phone-DGPS](https://github.com/zhangdong-cheku/999ROBOT-Dual-Phone-DGPS)** | **999ROBOT 双手机 GPS 差分高精度定位系统**<br>面向 Android 10+（`API 29 ~ 35`）的一机三模双频（`L1/L5` + `B1I/B2a`）双差载波相位 + TDCP + ESKF 实时高精度定位软件与六维精度评判系统（内置导航原点 3s 快速标定与卷尺真值核验） | Java · Android 10+ Raw GNSS · ESKF · Python Builder & Evaluator | 已发布 (`v1.0.0`) |

---

## 关联工具与生态 / Companion Tools

- **[AISCAD](https://github.com/zhangdong-cheku/AISCAD)** — 参数化三维 CAD、`.scadz` 多零件拆装、MuJoCo/Rapier 物理运动仿真与有限元受力分析一体化工作台（可直接打开和仿真 999ROBOT 结构件）。

---

## 开源协议 / License

系列原创代码统一采用 **[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE)**（`SPDX-License-Identifier: LicenseRef-MITNC-1.0`）开源。

---
type: company
status: active
name_cn: Bota Systems
name_en: Bota Systems
category: force-sensing-data-platform
country: Switzerland
sector_focus: [force-sensing, haptic-teleoperation, manipulation-data]
importance: medium
listed: false
tickers: []
aliases: [BotaSys]
tags: [company, robotics, data-capture, force-tactile]
updated: 2026-04-10
summary: Bota Systems 是力/扭矩传感和机器人 AI 数据采集平台公司，重点在用触觉、力控和 haptic teleoperation 提高 manipulation 数据质量。
---

# Bota Systems｜公司

## 公司定位

Bota Systems 是机器人力/扭矩传感和 data collection platform 公司。对机器人数据产业来说，它不是传统意义上的数据服务商，而是让机器人采集高质量 force/tactile manipulation data 的硬件和软件基础设施。

## 为什么重要

- 机器人 manipulation 的关键难点是接触，单纯 RGB 视频很难表达力、摩擦、滑移和夹持。
- Bota Systems 明确把 force sensing、haptic teleoperation、kinesthetic teaching 和 episode recording 作为 Physical AI 数据采集能力。
- 它支持多种机器人品牌和 gripper，可能成为数据工厂的传感器/触觉基础层。

## 核心产品与路线

- Force / torque sensors。
- Haptic teleoperation。
- Kinesthetic teaching。
- Episode recording。
- SQL database 和数据采集 UI。
- 支持 Franka、UR、Kuka、Kinova、Yaskawa、Stäubli 等机器人。

## 商业模式

- `Hardware sale`：销售力/扭矩和触觉相关硬件。
- `Data collection platform`：提供 click-and-collect workflow、episode recording 和 haptic teleop。
- `Integration service`：适配客户机器人、gripper 和低层控制接口。
- `Partner infrastructure`：作为数据公司或 robot OEM 的采集硬件供应商。

## 能力拆解

- `Robot state`：joint position、velocity、torque、Cartesian pose/twist。
- `Force / tactile`：TCP wrench、fingertip tactile sensing。
- `Vision`：POV 3D cameras 和 wrist cameras。
- `Language`：text/audio stored in SQL database。
- `Control`：Python、C++、ROS force control。

## 优势

- 力/触觉数据在灵巧操作里比纯视觉更稀缺。
- 硬件层集成能提高数据真实性和同步质量。
- 适配多个工业机器人品牌，适合工业和研究数据工厂。
- 能补足 teleop 数据中的 contact dynamics。

## 短板

- 它更多是 picks-and-shovels 工具，不一定直接拥有数据利润池。
- 高质量 force/tactile 数据是否能提升 policy，需要客户训练结果证明。
- 对 humanoid 全身操作，本体适配复杂度可能高于工业臂。

## 关键观察

Bota Systems 应被放在“机器人数据采集基础设施”层，而不是普通传感器供应商层。未来数据公司若要卖高价值 manipulation 数据，力/触觉采集能力会变得越来越重要。

## 待验证问题

- 是否有机器人 foundation model 团队使用其平台采集数据。
- episode recording 数据是否能原生导出到 LeRobot / RLDS / HDF5 / MCAP。
- haptic teleoperation 的实际延迟和操作员学习曲线。
- 触觉数据对 ACT / Diffusion / VLA policy 的提升幅度。

## 相关页面

- [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人数据公司商业模式与机会｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]

## 主要来源

- [Bota Systems Physical AI](https://www.botasys.com/physical-ai)

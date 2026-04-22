---
type: company
status: watchlist
name_cn: Sentientx
name_en: Sentientx
category: robot-data-service
country: Unknown
sector_focus: [teleoperation, motion-capture, umi, real-world-rl]
importance: medium
listed: false
tickers: []
aliases: []
tags: [company, robotics, data-engine, teleoperation, watchlist]
updated: 2026-04-10
summary: Sentientx 是面向机器人真实世界训练数据的服务公司，公开服务覆盖 teleoperation、motion capture、UMI gripper data 和 real-world RL。
---

# Sentientx｜公司

## 公司定位

Sentientx 定位为机器人真实世界训练数据服务商，官网明确说“不做 simulation，不做 egocentric video”，而是提供能 transfer 的高价值 robot data，包括 teleoperation、motion capture、UMI gripper data 和 real-world RL。

## 为什么重要

- 它明确服务 robot policy training，而不是泛化的数据标注。
- 官网列出 end-effector pose、gripper state、proprioceptive state、multi-view RGB、depth、point cloud 和 language annotations。
- 它强调 domain-expert operators，而不是 generic teleop workers。
- 它公开提出 pilot batch 100-500 demonstrations，再根据模型表现扩到 5,000+，这是合理的商业节奏。

## 核心产品与路线

- Teleoperation data collection。
- Motion capture data collection。
- UMI gripper data collection。
- Real-world reinforcement learning。
- Complex task decomposition。
- Hardware and integration service。

## 商业模式

- `Pilot demonstration batch`：先采 100-500 条 demonstration 验证。
- `Scaled production`：基于模型表现扩展到 5,000+ 数据量。
- `Robot-hosted collection`：客户把机器人送到 Sentientx facility。
- `On-site deployment`：Sentientx 团队到客户 facility 采集。
- `Data strategy consulting`：为复杂工业任务拆分训练组件。

## 能力拆解

- `Teleop`：10-50 Hz recording，end-effector pose，gripper state，多视角 RGB。
- `Mocap`：full-body skeletal tracking、hand/finger pose、retargeting to robot kinematics。
- `UMI`：gripper pose、force data、多指协调、object interaction。
- `Real-world RL`：supervised autonomy、reward labeling、recovery demonstrations、edge case collection。
- `格式`：RLDS、HDF5、LeRobot、Open X-Embodiment 或 custom schema。

## 优势

- 服务描述非常贴近当前 robot learning 数据痛点。
- 强调 recovery demonstrations 和 edge-case collection，符合 deployment 数据价值。
- 支持客户送机器人或现场部署，灵活性强。
- 格式支持表述清楚。

## 短板

- 公开客户、团队、融资和外部验证不足，暂列 watchlist。
- “不做 egocentric video”可形成差异化，但也可能错过 VLA 预训练所需的人类第一视角数据。
- 真实世界 RL 服务执行难度高，需要安全、保险和客户远程监控机制。

## 关键观察

Sentientx 是非常值得跟踪的机器人原生数据服务样本。它的公开服务菜单几乎覆盖了当前 manipulation policy 最缺的数据类型，但需要验证商业执行和客户复购。

## 待验证问题

- 是否已有公开客户或案例。
- facility 能覆盖哪些机器人和末端执行器。
- real-world RL 是否真的在客户模型闭环中运行。
- 数据交付是否包含 calibration、metadata、QA reports 和 train/val split。

## 相关页面

- [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人数据公司商业模式与机会｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]

## 主要来源

- [Sentientx Services](https://www.sentientx.io/services)


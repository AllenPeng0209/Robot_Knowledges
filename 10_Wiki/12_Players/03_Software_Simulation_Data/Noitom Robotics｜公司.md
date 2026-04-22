---
type: company
status: active
name_cn: 诺亦腾机器人
name_en: Noitom Robotics
category: data-capture-infrastructure
country: China / global
sector_focus: [teleoperation, humanoid, data-capture]
importance: medium
listed: false
tickers: []
aliases: [Noitom, Adam-U]
tags: [company, robotics, teleoperation, data]
updated: 2026-04-10
summary: Noitom Robotics 的 Adam-U 代表以动作捕捉、VR 遥操作、触觉手和多模态同步为核心的数据采集基础设施路线。
---

# Noitom Robotics｜公司

## 公司定位

Noitom Robotics 是面向 humanoid data collection 和 embodied AI 的采集基础设施玩家。它的核心价值不是直接做通用机器人模型，而是提供更高质量的遥操作、动作捕捉和多模态数据采集系统。

## 为什么重要

- 人形机器人模仿学习的上游瓶颈是高质量示教数据。
- Adam-U 这类平台把 mocap、VR feedback、触觉手和机器人本体组合在一起，目标是提高采集数据的自然性和同步质量。
- 对数据生产产业链来说，它代表 `Teleop / Capture Infra` 类公司，而不是 OEM 自建数据工厂。
- 它和 LeRobot / RLDS 这类格式生态的关系值得跟踪，因为采集端越标准，数据越容易进入训练闭环。

## 核心产品与路线

- Adam-U humanoid data collection platform。
- 低延迟动作捕捉遥操作。
- VR HMD 双目反馈。
- 触觉灵巧手和多模态同步采集。
- ROS 2 和 NVIDIA Isaac 兼容路线。

## 商业模式

- `Data collection platform sale`：销售或部署 Adam-U 这类人形数据采集平台。
- `Teleop / mocap infrastructure`：向模型公司、实验室或整机厂提供动作捕捉和遥操作基础设施。
- `Hardware + integration service`：围绕触觉手、VR feedback、ROS 2 / Isaac 兼容做系统集成。
- `Potential managed collection`：如果进一步提供操作员和数据交付，可从设备商升级为数据工厂服务商。

## 能力拆解

- `操作员接口`：动作捕捉、VR 头显、远程操作反馈。
- `机器人本体`：31-DoF humanoid platform。
- `末端执行`：触觉灵巧手。
- `数据采集`：动作、力/触觉、视觉多模态同步。
- `工程接口`：ROS 2、Isaac 生态兼容。

## 优势

- mocap teleop 能降低高自由度人形机器人示教门槛。
- VR 反馈能让操作员获得更接近第一人称的远程控制体验。
- 多模态同步数据比单纯视频示教更适合训练接触丰富操作。
- 作为基础设施公司，可服务多家模型和整机团队。

## 短板

- 采集硬件不等于数据壁垒，长期价值取决于是否能形成数据标准、QA 和训练接口。
- 如果客户主要自建数据闭环，Noitom 的议价权可能受限。
- 人形 teleop 数据是否能规模化取决于操作员训练、任务设计和成本结构。

## 关键观察

Noitom 的价值应放在数据生产链条中理解：它解决的是“如何更自然、更同步、更完整地采集 humanoid demonstration data”，而不是直接回答“哪种 policy 最强”。

## 待验证问题

- Adam-U 是否能形成可复制的数据工厂，而不只是采集 demo 平台。
- 采集数据是否能稳定转换到 LeRobot / RLDS / OpenX 或客户内部格式。
- 多模态触觉数据能否显著提升灵巧手和接触任务成功率。
- 单 episode 采集成本相对普通 teleop 方案是否足够低。

## 相关页面

- [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]

## 主要来源

- [Noitom Robotics Adam-U](https://noitomrobotics.com/purpose-built-humanoid-data-collection-platform-for-embodied-ai/)

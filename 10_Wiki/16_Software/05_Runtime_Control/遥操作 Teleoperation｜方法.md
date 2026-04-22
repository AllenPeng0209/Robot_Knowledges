---
type: concept
subtype: method
status: active
name_cn: 遥操作
name_en: Teleoperation
aliases: [Teleoperation, XR Teleoperation, Teleop]
tags: [concept, robotics, software, teleoperation]
importance: high
updated: 2026-04-10
summary: 遥操作不是临时替代自动化的过渡方案，而是 embodied AI 时代最关键的数据生产入口之一。
---

# 遥操作 Teleoperation｜方法

## 定义

遥操作是指由人类操作者通过 XR、手柄、动捕、外骨骼或主从机械系统远程控制机器人执行任务，同时记录状态、动作与环境反馈的数据采集和控制方式。

## 为什么重要

- 对 embodied AI 来说，遥操作最重要的价值不是“远程控制”本身，而是把高质量示教变成训练数据。
- 它是把 `人类技能 -> 机器人轨迹 -> 训练样本` 压成标准管线的最现实入口。
- 在当前阶段，很多公司最真实的数据资产并不是模型，而是高质量 teleop episode 库。

## 技术原理

- 上游是操作者输入层，包括 XR 头显、手势追踪、控制器、mocap、触觉手套和外骨骼。
- 中间是映射与同步层，把人类姿态、手部动作、视角和控制信号映射到机器人本体。
- 下游是数据记录层，把 RGB(D)、关节状态、末端执行器状态、力/触觉、IMU 和任务标签同步保存。
- 成熟管线通常还会直接接入 [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]、评估工具链和真实机器人回放。

## 核心指标

- 操作延迟与同步精度
- 人体动作到机器人动作的映射保真度
- episode 级别的成功率、失败率与可恢复性
- 数据多模态完整性，包括视觉、关节、力觉、任务标签
- 单位小时可产出多少高质量训练样本

## 技术路线分歧

- 一条路线偏 `XR / first-person teleop`，优点是成本较低、规模化快，缺点是接触与细粒度映射不总是充分。
- 一条路线偏 `mocap / exoskeleton / haptics`，优点是动作和力反馈更精确，缺点是系统更贵、运营复杂。
- 一条路线把遥操作当最终产品能力，另一条路线把它当数据工厂入口；当前产业价值主要偏向后者。

## 产业链玩家

- [[20_Research/23_Company_Deep_Dives/宇树算法与数据栈｜专题]] 代表 `teleop -> LeRobot -> 训练验证` 的开放链路。
- [[10_Wiki/12_Players/05_Embodiment_OEMs/智元机器人 AGIBOT｜公司]] 强调 `free-form teleoperation`、WBC 和力控采集。
- [[10_Wiki/12_Players/03_Software_Simulation_Data/Noitom Robotics｜公司]] 强调 mocap、触觉手和多模态采集设备一体化。
- [OBayData](https://obaydata.com/) 和 [Polyborg AI](https://polyborg.ai/) 则更像把采集、QA、交付标准化成服务。

## 成本与瓶颈

- 最大成本通常不是软件本身，而是操作者培训、采集时长、设备折旧、QA 和失败样本筛选。
- 最大瓶颈不是“能不能录”，而是“录出来的数据能不能直接训练、能不能跨本体复用、能不能保留失败和恢复轨迹”。
- 这也是为什么遥操作越来越像 [[10_Wiki/11_Maps/机器人数据引擎｜地图]] 的基础设施，而不是孤立方法。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，遥操作是最快构建 manipulation 数据库的方法之一。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，它适合高价值长尾任务的示教与恢复数据收集。
- 它与 [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]] 的关系很强，因为越高自由度的末端，越依赖更高质量的 teleop 数据。

## 相关页面

- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]
- [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]]
- [[20_Research/23_Company_Deep_Dives/宇树算法与数据栈｜专题]]

## 主要来源

- [Unitree xr_teleoperate](https://github.com/unitreerobotics/xr_teleoperate)
- [AGIBOT WORLD 2026](https://www.agibot.com/article/231/detail/54.html)
- [Noitom Robotics Adam-U](https://noitomrobotics.com/purpose-built-humanoid-data-collection-platform-for-embodied-ai/)
- [OBayData](https://obaydata.com/)

---
type: concept
subtype: hardware
status: active
name_cn: 执行器
name_en: Actuator
aliases: [Actuator]
tags: [concept, robotics, hardware, actuator]
importance: high
updated: 2026-04-10
summary: 执行器是把控制意图变成真实运动输出的核心模块，也是机器人性能、成本、位置反馈、线束可靠性和供应链价值最集中的硬件抓手之一。
---

# 执行器 Actuator｜硬件

## 定义

执行器是把电能与控制指令转成位置、速度或力矩输出的硬件模块，通常由电机、驱动器、编码器、传动机构和热管理设计共同组成。

## 为什么重要

- 它直接决定机器人能不能“动得出来、动得准、动得久”。
- 在很多机器人里，执行器既是最大成本池之一，也是最容易暴露可靠性短板的地方。
- 谁能把执行器做得更轻、更强、更耐用，谁就更接近把整机做成可部署产品。

## 技术原理

- 电机负责原始动力输出，传动结构负责把速度换成可用力矩。
- 编码器、电流环和位置环负责闭环控制，让输出更稳定可预测。
- 对人形和移动操作来说，执行器不是单颗零件，而是“力矩密度、回驱性、精度、热设计”一起做权衡的系统模块。

## 核心指标

- 力矩密度与连续输出能力
- 峰值力矩、响应速度和控制带宽
- 回差、刚度、回驱性与效率
- 重量、体积、温升与寿命
- 单位成本、良率和维护难度

## 技术路线分歧

- 带减速器的高集成关节，仍是当前人形主流，因为更容易在体积内做出高力矩。
- 准直驱或直接驱动路线更有潜力做出更好回驱性和控制手感，但体积、热和成本压力更大。
- 串联弹性、柔顺关节和更强力控路线更安全，但会增加结构和控制复杂度。

## 产业链玩家

- 上游是电机、磁材、驱动芯片、[[10_Wiki/15_Hardware/编码器与位置反馈 Encoder｜零部件]]、[[10_Wiki/15_Hardware/连接器与线束 Connectivity｜零部件]] 和 [[10_Wiki/15_Hardware/谐波减速器 Harmonic Reducer｜零部件]] 等传动件供应商。
- 中游是关节模组和整机厂，把执行器调成适合 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]] 和 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]] 的运动平台。
- 有代表性的整机方向玩家包括 [[10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司]]、[[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]]、[[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]]。
- 关键上游玩家包括 [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/三花智控 Sanhua｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/拓普集团 Tuopu｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/绿的谐波 Leaderdrive｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/五洲新春 Wuzhou Xinchun｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/北特科技 Beite｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/贝斯特 Best Precision｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/步科股份 Kinco｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/雷赛智能 Leadshine｜公司]]。

## 成本与瓶颈

- 最大难点不是单项指标，而是同时做到高力矩密度、低回差、低发热和低成本。
- 真正卡人的往往是制造一致性、寿命、冲击工况下的稳定性，以及批量装配后的标定效率。
- 从供应链看，执行器的相关供应商之所以重要，是因为它们往往决定整机的上限和量产节奏。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]] 来说，执行器是 locomotion 和 manipulation 两条主线的共同底座。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]] 来说，它影响抓取速度、重复精度和协作安全性。
- 它与 [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]、[[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]] 紧密耦合，硬件和控制往往要一起看。

## 相关页面

- [[10_Wiki/11_Maps/机器人硬件总纲｜地图]]
- [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]]
- [[10_Wiki/15_Hardware/谐波减速器 Harmonic Reducer｜零部件]]
- [[10_Wiki/15_Hardware/行星滚柱丝杠 Planetary Roller Screw｜零部件]]
- [[10_Wiki/15_Hardware/无框力矩电机 Frameless Torque Motor｜零部件]]
- [[10_Wiki/15_Hardware/编码器与位置反馈 Encoder｜零部件]]
- [[10_Wiki/15_Hardware/连接器与线束 Connectivity｜零部件]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]

## 主要来源

- 当前以公开产品资料和整机系统判断为主，待后续补充更多关节模组拆解与供应链资料。
- [[10_Wiki/11_Maps/机器人硬件总纲｜地图]]

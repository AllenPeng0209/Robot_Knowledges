---
type: concept
subtype: component
status: active
name_cn: 无框力矩电机
name_en: Frameless Torque Motor
aliases: [Frameless Torque Motor, Torque Motor]
tags: [concept, robotics, hardware, motor, actuator]
importance: high
updated: 2026-04-10
summary: 无框力矩电机是高集成机器人关节中的核心动力件，优势是高功率密度和结构集成自由度，难点是热、效率、磁材、绕组和驱动控制。
---

# 无框力矩电机 Frameless Torque Motor｜零部件

## 定义

无框力矩电机通常由定子和转子直接集成到关节结构中，不带传统外壳和轴承框架，适合在机器人关节内实现高集成度和紧凑动力输出。

## 为什么重要

- 它是旋转关节和部分线性执行器的核心动力来源。
- 机器人要同时追求轻量、高扭矩、低热和高响应，无框电机比传统电机更适合做结构一体化设计。
- 电机、驱动和控制策略会直接影响 [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]] 的可实现上限。

## 核心指标

- 峰值/连续扭矩和功率密度。
- 温升、效率和散热路径。
- 转动惯量、齿槽转矩和控制带宽。
- 与减速器、编码器、力矩传感器的集成难度。
- 磁材、绕组、驱动板和供应稳定性。

## 关键公司

- [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/Maxon｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/Faulhaber｜公司]]、Nidec、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/Kollmorgen｜公司]]：海外高端电机能力。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鸣志电器 MOONS｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/江苏雷利 Leili｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鼎智科技 DINGS Motion｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/步科股份 Kinco｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/雷赛智能 Leadshine｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/汇川技术 Inovance｜公司]]：国内电机/伺服/驱动相关观察池。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/拓普集团 Tuopu｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]：从关节模组和 actuator system 层面集成电机。

## 与 Tesla Optimus 的关系

- Tesla 官方没有披露 Optimus 无框力矩电机供应商。
- 由于 Tesla 强调系统级自研和垂直整合，电机设计规范很可能由 Tesla 主导，部分零件和制造可外采。
- 需要继续跟踪 Gen 3 发布后，手部、腕部、肩髋等关节的电机结构是否有明显变化。

## 相关页面

- [[10_Wiki/15_Hardware/机器人关节模组 Robot Joint Module｜系统]]
- [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]]
- [[10_Wiki/15_Hardware/行星滚柱丝杠 Planetary Roller Screw｜零部件]]
- [[10_Wiki/15_Hardware/编码器与位置反馈 Encoder｜零部件]]
- [[20_Research/21_Theses/特斯拉 Optimus 供应链深度调查｜专题]]

## 主要来源

- [Schaeffler: Humanoids at Schaeffler](https://www.schaeffler.com/remotemedien/media/_shared_media_rwd/08_investor_relations/presentations/20260205_humanoids_at_schaeffler.pdf)
- [Kollmorgen robot-ready frameless servo motors](https://www.kollmorgen.com/en-us/newsroom/press-releases/2022/kollmorgen-introduces-new-generation-robot-ready-frameless-servo-motors)
- [步科股份 2024 年年度报告](https://www.100est.com/res/financial-report/r2024/SH688160_202504241661694668.pdf)

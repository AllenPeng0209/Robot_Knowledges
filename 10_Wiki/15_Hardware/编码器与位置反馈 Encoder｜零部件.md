---
type: concept
subtype: component
status: active
name_cn: 编码器与位置反馈
name_en: Encoder and Position Feedback
aliases: [Encoder, Position Feedback, Rotary Encoder, Angle Encoder, Resolver]
tags: [concept, robotics, hardware, encoder, position-feedback]
importance: high
updated: 2026-04-10
summary: 编码器和位置反馈件决定机器人关节能否知道真实位置、速度和误差，是闭环控制、关节安全、二次编码器和高精度操作的底层零件。
---

# 编码器与位置反馈 Encoder｜零部件

## 定义

编码器、角度编码器、旋转编码器和 resolver 用于测量电机或关节的角度、速度和位置信息。机器人关节通常同时关注电机端反馈和减速器后端/关节输出端反馈，后者也常被称为 secondary encoder。

## 为什么重要

- 没有高质量位置反馈，[[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]] 很难把理论控制效果落到真实硬件。
- 人形机器人关节空间紧凑，编码器要在小体积、高振动、温升、冲击和电磁干扰下稳定工作。
- 二次编码器能帮助补偿减速器回差、弹性变形和装配误差，对高精度操作、安全碰撞监测和维护诊断很关键。

## 核心指标

- 分辨率、绝对精度、重复精度和延迟。
- 抗污染、抗磁场、抗振动和温度稳定性。
- 中空轴、薄型化和关节集成空间。
- 通信接口，例如 EnDat、BiSS、SPI、EtherCAT 相关方案。
- 是否支持诊断、温度、振动或安全功能。

## 关键公司

- [[10_Wiki/12_Players/13_Components_Sensing_Perception/Renishaw｜公司]]：磁性编码器、光栅和机器人案例。
- [[10_Wiki/12_Players/13_Components_Sensing_Perception/Heidenhain｜公司]]：高精度角度/旋转/线性编码器，机器人二次编码器 benchmark。
- [[10_Wiki/12_Players/13_Components_Sensing_Perception/Tamagawa Seiki｜公司]]：resolver、encoder、servo motor 和 IMU，长期用于工业、汽车和机器人运动反馈。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/雷赛智能 Leadshine｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/步科股份 Kinco｜公司]]：国产运动控制厂商通常会把电机、驱动和编码器作为系统方案提供。

## 对长城的判断

长城机器人试点不能只验收“机器人会动”，还要验收关节 feedback stack：

- 关节端是否有输出端位置反馈。
- 是否记录电机端/关节端位置误差。
- 是否能从编码器数据发现回差、松动、振动和撞击后的性能衰退。
- 供应商是否开放原始关节日志，而不是只给上层 SDK 状态。

## 相关页面

- [[10_Wiki/15_Hardware/机器人关节模组 Robot Joint Module｜系统]]
- [[10_Wiki/15_Hardware/无框力矩电机 Frameless Torque Motor｜零部件]]
- [[10_Wiki/15_Hardware/谐波减速器 Harmonic Reducer｜零部件]]
- [[10_Wiki/11_Maps/机器人零部件与上游供应链地图｜地图]]

## 主要来源

- [Renishaw PAL Robotics encoder case](https://www.renishaw.com/tw/pal-robotics-integrates-magnetic-encoder-technology-into-robots-to-achieve-balance--43036)
- [HEIDENHAIN Robotics](https://www.heidenhain.us/industries/robotics/)
- [HEIDENHAIN SPS 2024 robotics encoders](https://www.heidenhain.com/news/press-releases/heidenhain-solutions-at-sps2024)
- [Tamagawa Seiki Servo Motors / Drivers](https://www.tamagawa-seiki.com/products/servomotor/)


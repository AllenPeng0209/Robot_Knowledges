---
type: concept
subtype: component
status: active
name_cn: 力矩传感器
name_en: Torque Sensor
aliases: [Torque Sensor, Force Torque Sensor, F/T Sensor]
tags: [concept, robotics, hardware, sensor, force-control]
importance: high
updated: 2026-04-10
summary: 力矩传感器和力/力矩传感器决定机器人在接触任务中的安全、力控和恢复能力，是从演示走向真实部署的关键感知硬件。
---

# 力矩传感器 Torque Sensor｜零部件

## 定义

力矩传感器用于测量关节或末端执行器受到的力矩；六维力/力矩传感器进一步测量三轴力和三轴力矩。它们让机器人能感知接触、碰撞、插入、拧紧、抓取和人机协作中的真实受力。

## 为什么重要

- 视觉只能告诉机器人“看到什么”，力觉告诉机器人“碰到了什么、用了多大力、是否卡住”。
- 工厂任务中的插接、拧紧、搬运、夹具上料、质检和异常恢复，都需要稳定力控。
- 没有低成本可靠力觉，机器人容易停留在开放空间 demo，难进入复杂接触工位。

## 核心指标

- 量程、精度、分辨率和漂移。
- 抗冲击、抗过载、温漂和长期稳定性。
- 尺寸、重量和关节集成难度。
- 采样频率、延迟和控制接口。
- 单价和批量一致性。

## 关键公司

- [[10_Wiki/12_Players/13_Components_Sensing_Perception/Bota Systems｜公司]]：机器人力/力矩传感器，适合跟踪机器人数据采集和力控。
- [[10_Wiki/12_Players/13_Components_Sensing_Perception/ATI Industrial Automation｜公司]]：传统高端六维力/力矩传感器代表。
- [[10_Wiki/12_Players/13_Components_Sensing_Perception/柯力传感 Keli Sensing｜公司]]：国产力传感和机器人六维力方向观察对象。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]：官方 humanoid 材料把 torque sensor、force sensor 纳入 humanoid portfolio。
- 昊志机电、Honeywell、Bosch、XELA Robotics、Touchlab：需要按具体产品线继续跟踪。

## 对长城的判断

长城机器人试点应把力觉作为验收项：

- 机器人是否记录关节力矩和末端力。
- 失败轨迹是否包含力觉异常。
- 安全 supervisor 是否能根据力/力矩触发降级或停止。
- 供应商能否提供传感器校准、漂移补偿和更换流程。

## 相关页面

- [[10_Wiki/15_Hardware/机器人关节模组 Robot Joint Module｜系统]]
- [[10_Wiki/15_Hardware/编码器与位置反馈 Encoder｜零部件]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[20_Research/21_Theses/特斯拉 Optimus 供应链深度调查｜专题]]

## 主要来源

- [Schaeffler: Humanoids at Schaeffler](https://www.schaeffler.com/remotemedien/media/_shared_media_rwd/08_investor_relations/presentations/20260205_humanoids_at_schaeffler.pdf)
- [ATI Force/Torque Sensors](https://ati.novanta.com/products/force-torque-sensors/)

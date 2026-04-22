---
type: concept
subtype: component
status: active
name_cn: 连接器与线束
name_en: Connectivity and Cable Harness
aliases: [Connectivity, Connector, Cable Harness, Robot Wiring]
tags: [concept, robotics, hardware, connector, harness]
importance: medium
updated: 2026-04-10
summary: 连接器与线束不是最性感的机器人零件，但它们决定关节、手部、传感器和电源能否在高弯折、高振动、粉尘油污和快速维修环境下可靠运行。
---

# 连接器与线束 Connectivity｜零部件

## 定义

连接器与线束负责机器人内部和外部的电源、信号、数据和安全链路连接，包括关节内小型连接器、伺服电机连接器、M12/工业连接器、拖链线缆、耐弯折线束和 AMR 自动充电连接器。

## 为什么重要

- 人形机器人和移动操作机器人有大量高频运动关节，线束疲劳和接触不良会直接变成停机。
- 关节小型化要求连接器同时做到高密度、抗振动、抗误插、低维护和可快速更换。
- 工厂、越野和户外任务会暴露粉尘、水汽、油污、温差、冲击和反复插拔问题。

## 核心指标

- 电流/电压能力、信号完整性和屏蔽。
- IP 等级、耐油、耐化学、耐弯折和高振动可靠性。
- 插拔寿命、锁止结构和现场维修难度。
- 是否支持 power + signal + data 一体化，减少机器人内部线束复杂度。
- 自动充电、盲插和 docking 连接可靠性。

## 关键公司

- [[10_Wiki/12_Players/14_Components_Structure_Connectivity/TE Connectivity｜公司]]：servo motor、robotics、warehouse automation 和 safety torque sensor 相关连接方案。
- [[10_Wiki/12_Players/14_Components_Structure_Connectivity/Molex｜公司]]：工业机器人连接器、M12、重载连接器、机器人臂线缆和小型机器人连接方案。
- [[10_Wiki/12_Players/14_Components_Structure_Connectivity/Amphenol｜公司]]：自动化、机器人连接器和 cable assemblies 观察对象。
- [[10_Wiki/12_Players/19_Manufacturing_Test_Equipment/立讯精密 Luxshare Precision｜公司|立讯精密]]、[[10_Wiki/12_Players/19_Manufacturing_Test_Equipment/富士康 Foxconn｜公司|富士康]]、[[10_Wiki/12_Players/19_Manufacturing_Test_Equipment/Jabil｜公司]]：更偏系统制造、线束和整机装配能力，也应在量产阶段关注。

## 对长城的判断

长城做 `车+机器人` 时，连接器与线束要进入硬件验收：

- 机器人是否支持自动充电/车载 docking。
- 关节线束是否经过弯折寿命、扭转、油污、粉尘和冲击验证。
- 维修时能否模块化更换，而不是拆半台机器人。
- 供应商是否能提供线束失效数据和备件策略。

## 相关页面

- [[10_Wiki/15_Hardware/机器人关节模组 Robot Joint Module｜系统]]
- [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/02_Off-road_Vehicle_Robot_Dog/越野车加机器狗 Off-road Vehicle Robot Dog｜场景]]
- [[10_Wiki/11_Maps/机器人零部件与上游供应链地图｜地图]]

## 主要来源

- [TE Connectivity iREX 2025](https://www.te.com/en/about-te/events/irex-2025.html)
- [TE INTERCONTEC connectors](https://www.te.com/usa-en/products/brands/intercontec.html)
- [Molex Industrial Robot Connectors](https://www.molex.com/en-us/industries-applications/industrial-automation/industrial-automation-robotics-connectors-and-sensors/industrial-robot-connectors)
- [Molex Harsh Environment Connectors](https://www.molex.com/en-us/industries-applications/industrial-automation/harsh-environment-connectors)


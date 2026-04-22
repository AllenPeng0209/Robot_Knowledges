---
type: system
status: active
tags: [system, robotics, orchestration, open-rmf, facility]
updated: 2026-04-14
summary: 多机器人与设施级编排处理的不是单台机器人导航，而是 traffic management、mission allocation、电梯门禁对接、充电与 deadlock recovery，这层对工厂、仓储、医院都很关键。
---

# 多机器人与设施级编排 Multi-Robot Orchestration｜系统

## 这页回答什么

当场地里不只一台机器人时，软件上到底需要什么样的 orchestration 层，以及为什么 `traffic management / mission allocation / elevator / door / charging / fleet adapter` 是设施级能力。

## 核心结论

- 单机导航成熟，不等于多机系统成熟。
- 多机器人系统真正难的是共享资源冲突和设施接口，而不是路径规划本身。
- 这层越成熟，机器人越像设施能力，而不是独立设备。

## 设施级编排通常包含什么

| 模块 | 主要职责 |
| --- | --- |
| Mission allocation | 哪台机器人接哪单、优先级怎么排 |
| Traffic management | 走廊、路口、狭窄通道避免冲突 |
| Fleet adapter | 不同品牌机器人接入同一任务层 |
| Facility adapter | 电梯、门禁、自动门、闸机、充电桩 |
| Resource locking | 工位、库位、门、电梯这类共享资源协调 |
| Deadlock recovery | 互相等待、通道堵塞、任务超时处理 |

## 真实复杂度来自哪里

- 医院和园区最难的是电梯、门禁和人流共处。
- 仓储最难的是多机器人、AMR、叉车、人工共同占用资源。
- 工厂最难的是 `任务优先级 + 工位互锁 + 与生产节拍对齐`。

## Open-RMF 的意义

- Open-RMF 代表的是“设施级机器人编排”的标准化尝试。
- 它把多品牌 fleet、任务队列、交通管理和设施适配器放到同一框架中。
- 对想做 serious deployment 的团队，这层比单一机器人 SDK 更接近长期基础设施。

## 对长城最重要的判断

- 长城一旦从单机 demo 走到厂内多站点 deployment，就必须建设：
  - 多 fleet 任务层
  - 设施接口适配器
  - deadlock / congestion 处理
  - 统一 mission SLA

## 相关页面

- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人定位、建图与导航栈 SLAM VIO Navigation｜系统]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人工业软件集成层 MES、WMS、SCADA、PLC｜系统]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人中间件 Middleware 与通信栈｜系统]]

## 主要来源

- [Open-RMF docs](https://openrmf.readthedocs.io/en/latest/)
- [Open-RMF homepage](https://www.open-rmf.org/)

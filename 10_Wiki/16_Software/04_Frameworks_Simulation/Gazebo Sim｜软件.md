---
type: concept
subtype: software
status: active
name_cn: Gazebo Sim
name_en: Gazebo Sim
aliases: [Gazebo, gz-sim, Ignition Gazebo]
tags: [concept, robotics, software, gazebo]
importance: high
updated: 2026-04-14
summary: Gazebo Sim 是开源 robotics simulator，价值在 high-fidelity physics、rendering、sensor models 与 ROS 2 集成，是 ROS-native 系统联调的重要仿真底座。
---

# Gazebo Sim｜软件

## 定义

Gazebo Sim 是开源机器人仿真器，提供 physics、rendering、sensor models、GUI、plugins 和异步消息/服务接口。

## 为什么重要

- 它依然是 ROS-native 机器人开发里最重要的开源仿真环境之一。
- 对导航、AMR、系统联调、教学、ROS 2 集成验证非常关键。
- 在企业现实里，很多团队不是先接触 Isaac，而是先接触 Gazebo。

## 官方信号

- 官方明确写的是 `open source robotics simulator`。
- 同时强调 `high fidelity physics, rendering, and sensor models`，以及 GUI、plugins、asynchronous message passing and services。
- 文档单列 ROS 2 Integration via Bridge、ROS 2 Interoperability，说明它的系统集成属性很强。

## 它最强的地方

### 1. ROS-native

- 和 [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]] 的衔接成熟。
- 更适合做系统级联调，而不是只做纯训练 benchmark。

### 2. 开源和可扩展

- 对插件、transport、physics、sensor、SDF world 的支持清晰。
- 团队更容易掌控底层行为，不会完全被商业平台锁死。

### 3. 适合系统验证

- 对移动机器人、导航、多节点消息流验证很有价值。
- 适合做“系统通没通”的工程验证。

## 它的短板

- 在 frontier embodied 学习和 synthetic data 工业化上，不如 [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Sim｜软件]] 强。
- 在纯 physics/control 研究上，也不一定比 [[10_Wiki/16_Software/04_Frameworks_Simulation/MuJoCo｜软件]] 更简洁。

## 对长城的意义

- 长城如果内部 ROS 2 团队较多，Gazebo Sim 应该进入第一批系统联调工具。
- 它最适合的位置不是“唯一训练平台”，而是 `ROS-native system simulator`。

## 相关页面

- [[10_Wiki/16_Software/04_Frameworks_Simulation/机器人仿真平台 Simulation Platforms｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人中间件 Middleware 与通信栈｜系统]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Sim2Real 与 Domain Randomization｜专题]]

## 主要来源

- [Gazebo Sim](https://gazebosim.org/libs/sim/)
- [Getting Started with Gazebo](https://gazebosim.org/docs/harmonic/getstarted/)

---
type: concept
subtype: topic
status: active
name_cn: 机器人仿真平台
name_en: Robot Simulation Platforms
aliases: [Simulation Platforms, Robot Simulators]
tags: [concept, robotics, software, simulation]
importance: high
updated: 2026-04-14
summary: 机器人仿真平台不是单一类别产品，而是分成 physics engine、digital twin platform、ROS-native simulator 和 high-throughput learning simulator 几条路线，各自服务不同训练与部署问题。
---

# 机器人仿真平台 Simulation Platforms｜专题

## 定义

机器人仿真平台是把 `physics、sensor、scene、asset、controller、data generation、benchmark` 组织在一起的实验与训练环境。

## 为什么重要

- 没有仿真，训练成本高、危险场景难覆盖、benchmark 难统一。
- 但“有仿真”不等于“能 sim2real”，关键在于平台选型是否和任务类型匹配。
- 机器人行业常犯的错，是把所有 simulator 当成一类产品比较。

## 当前四条主路线

| 路线 | 代表 | 最强价值 | 最适合任务 | 主要短板 |
| --- | --- | --- | --- | --- |
| 数字孪生 / 工业仿真平台 | [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Sim｜软件]] | OpenUSD、sensor realism、synthetic data、digital twin | 工厂、仓储、合成数据、工业验证 | 栈较重、平台依赖高 |
| 通用 physics engine | [[10_Wiki/16_Software/04_Frameworks_Simulation/MuJoCo｜软件]] | 快速、准确的 articulated contact dynamics | 控制、RL、locomotion、contact-rich research | 不是最强数字孪生平台 |
| ROS-native 通用 simulator | [[10_Wiki/16_Software/04_Frameworks_Simulation/Gazebo Sim｜软件]] | 开源、ROS 2 集成、系统联调 | ROS-native 集成、教学、系统验证、导航 | frontier embodied 学习生态不如 NVIDIA 强 |
| 高吞吐 manipulation sim | [[10_Wiki/16_Software/07_Eval_Benchmarks/ManiSkill｜软件]] / SAPIEN | GPU 并行、real2sim、manip baseline | manipulation、policy benchmark、synthetic data | 工业数字孪生和部署周边较弱 |

## 一句话判断

- 如果你要 `industrial digital twin + sensor realism + synthetic data`，先看 [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Sim｜软件]]。
- 如果你要 `control / RL / contact-rich physics research`，先看 [[10_Wiki/16_Software/04_Frameworks_Simulation/MuJoCo｜软件]]。
- 如果你要 `ROS 2 system integration + open-source simulator`，先看 [[10_Wiki/16_Software/04_Frameworks_Simulation/Gazebo Sim｜软件]]。
- 如果你要 `high-throughput manipulation training`，[[10_Wiki/16_Software/07_Eval_Benchmarks/ManiSkill｜软件]] 是重要对照组。

## 仿真平台最关键的六个选型维度

### 1. 物理真实性

- 接触
- 摩擦
- 关节约束
- actuator abstraction

### 2. 传感器真实性

- camera
- depth
- LiDAR
- contact / tactile
- RTX / ray tracing / annotation

### 3. 训练吞吐

- 并行环境数量
- GPU 利用率
- 数据收集速度

### 4. 资产与场景管线

- URDF / MJCF / USD / SDF
- CAD / BIM / warehouse assets
- scene randomization

### 5. 中间件连接能力

- 是否原生对接 [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
- 是否适配 [[10_Wiki/17_Systems/03_Runtime_Integration/机器人中间件 Middleware 与通信栈｜系统]]
- 是否方便接入 telemetry、replay、deployment eval

### 6. sim2real 路线

- 是否有 domain randomization
- 是否有 system identification
- 是否有 real deployment validation workflow

## 当前产业判断

- [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Sim｜软件]] 正在成为 `industrial-grade simulation + synthetic data` 的事实强者。
- [[10_Wiki/16_Software/04_Frameworks_Simulation/MuJoCo｜软件]] 仍是控制、locomotion、contact-rich RL 的关键基座。
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Gazebo Sim｜软件]] 在 ROS-native 系统联调和 open ecosystem 里仍然关键。
- 未来不会只有一个 simulator 统一吃掉所有场景，更可能是多平台并存。

## 对长城的启发

- 长城不应该只买一个仿真工具然后希望它解决全部问题。
- 更合理的是三层组合：
  - `MuJoCo / ManiSkill`：控制、locomotion、policy baseline
  - `Isaac Lab / Isaac Sim`：大规模训练、synthetic data、digital twin
  - `Gazebo Sim`：ROS-native 集成与系统验证

## 相关页面

- [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Sim｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/MuJoCo｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Gazebo Sim｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Lab｜软件]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/ManiSkill｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Sim2Real 与 Domain Randomization｜专题]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/合成数据与数字孪生 Synthetic Data｜专题]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人中间件 Middleware 与通信栈｜系统]]

## 主要来源

- [Isaac Sim Documentation](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html)
- [MuJoCo Overview](https://mujoco.readthedocs.io/en/stable/overview.html)
- [Gazebo Sim](https://gazebosim.org/libs/sim/)
- [ManiSkill Documentation](https://maniskill.readthedocs.io/en/latest/)

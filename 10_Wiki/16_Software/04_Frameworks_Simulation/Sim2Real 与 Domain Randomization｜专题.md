---
type: concept
subtype: topic
status: active
name_cn: Sim2Real 与 Domain Randomization
name_en: Sim2Real and Domain Randomization
aliases: [Sim2Real, Domain Randomization]
tags: [concept, robotics, software, sim2real, synthetic-data]
importance: high
updated: 2026-04-14
summary: Sim2Real 不是一句“仿真转真实”，而是一整套把仿真策略、随机化环境、系统辨识和真实评估闭环起来的工程方法；Domain Randomization 是其中最常见但并不万能的桥接手段。
---

# Sim2Real 与 Domain Randomization｜专题

## 定义

Sim2Real 指的是把在模拟环境里训练出来的感知模型或控制策略迁移到真实机器人。Domain Randomization 是最常见的方法之一，通过随机化材质、光照、相机、摩擦、动力学和扰动，让策略在仿真中见到更多变化，从而减少真实世界落差。

## 为什么重要

- 真实机器人试错太贵。
- 真实危险场景不好采。
- 很多 locomotion、抓取和工业场景需要先在 sim 里大规模试。

所以 Sim2Real 是机器人算法和数据层绕不开的桥。

## 它真正包含的四件事

1. `高质量仿真环境`
   不只是几何建模，还包括动力学、接触、传感器和任务脚本。

2. `随机化`
   随机化视觉和动力学，让模型别只记住单一环境。

3. `系统辨识`
   用真实数据校准 simulator 参数，让 digital twin 更接近真机。

4. `真实评估闭环`
   没有真实评估集，Sim2Real 只是猜测，不是能力。

## Domain Randomization 最常随机什么

- 纹理、材质、颜色、光照
- 相机位姿、内参、噪声
- 物体质量、摩擦、弹性
- 关节阻尼、延迟、动力学误差
- 地面形态、障碍、扰动

## 什么时候最有效

- 视觉感知预训练
- grasp detection / pose estimation
- locomotion 和导航中的鲁棒性提升
- 工业和仓储等结构化环境

## 什么时候不能只靠它

- 高接触 manipulation
- 软体、布料、线缆等复杂物理
- 长时序开放世界任务
- 人类行为强耦合的家庭环境

## 对产业最重要的判断

- Domain Randomization 是重要工具，但不是万能钥匙。
- 真正有效的 Sim2Real，往往是 `仿真 + 系统辨识 + 真实小批量数据 + 真实评估` 的组合。
- 只说“我们在仿真里训好了”，没有真实评估和系统辨识，基本不能当 deployment 证据。

## 和数据层的关系

- 它与 [[10_Wiki/16_Software/04_Frameworks_Simulation/合成数据与数字孪生 Synthetic Data｜专题]] 强耦合。
- 与 [[10_Wiki/16_Software/02_Learning_Methods/强化学习 Reinforcement Learning｜方法]]、[[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]] 也直接相关。
- 对真实公司来说，Sim2Real 成败常常取决于有没有 `高质量真实回流数据`。

## 对长城的含义

- 长城如果要做四足、工业户外和越野辅助机器人，Sim2Real 是必须补的工程能力。
- 但不能只建 simulator，还要建 `系统辨识、真实回放、真实评估集`。
- 否则仿真资产很容易停留在 PPT 层。

## 相关页面

- [[10_Wiki/16_Software/04_Frameworks_Simulation/合成数据与数字孪生 Synthetic Data｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/强化学习 Reinforcement Learning｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据飞轮 Data Flywheel｜专题]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]

## 主要来源

- [Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World](https://arxiv.org/abs/1703.06907)
- [Using Simulation and Domain Adaptation to Improve Efficiency of Deep Robotic Grasping](https://arxiv.org/abs/1709.07857)
- [Using Simulation and Domain Adaptation to Improve Efficiency of Deep Robotic Grasping | Google Research](https://research.google/pubs/using-simulation-and-domain-adaptation-to-improve-efficiency-of-deep-robotic-grasping/)
- [Benchmarking Offline Reinforcement Learning on Real-Robot Hardware](https://arxiv.org/abs/2307.15690)

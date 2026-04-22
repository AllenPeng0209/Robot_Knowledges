---
type: concept
subtype: topic
status: active
name_cn: 机器人训练框架
name_en: Robot Training Frameworks
aliases: [Training Frameworks, Robot Learning Frameworks]
tags: [concept, robotics, software, training-frameworks]
importance: high
updated: 2026-04-14
summary: 机器人训练框架不是单纯的训练脚本集合，而是把数据格式、benchmark、simulation connector、训练 recipe 和推理验证压成可复现工作流的基础设施层。
---

# 机器人训练框架 Training Frameworks｜专题

## 定义

机器人训练框架是把 `dataset schema、policy implementation、benchmark、simulation connector、training scripts、evaluation hooks` 组织到一起的学习工作台。

## 为什么重要

- 算法论文可以抄，但训练框架决定复现速度和团队协作效率。
- 同样的数据和模型，接在不同训练框架上，迭代速度和可复现性可能完全不同。
- 对车厂和大公司而言，训练框架更重要的价值不是“最强模型”，而是 `数据接口统一 + benchmark 稳定 + 训练/评估流程可审计`。

## 不要把训练框架和模型混为一谈

- `ACT / Diffusion / Pi0 / GR00T` 是方法或模型族。
- `LeRobot / Isaac Lab / robomimic / ManiSkill` 更像训练与实验基础设施。
- 真正的组织能力，往往体现在“能否快速接入新模型、旧数据、仿真环境和评测集”。

## 当前最值得跟踪的四类训练框架

| 类型 | 代表 | 最强价值 | 最适合场景 | 主要短板 |
| --- | --- | --- | --- | --- |
| 开源 embodied 学习工具链 | [[10_Wiki/16_Software/04_Frameworks_Simulation/LeRobot｜软件]] | 数据、模型、benchmark、真实机器人接入统一 | 开放数据、teleop 到 IL/VLA 训练、快速复现 | 不是完整 deployment OS |
| GPU 仿真优先训练栈 | [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Lab｜软件]] | 大规模 RL / IL / sim2real 与云训练 | humanoid、quadruped、mobile manipulation、合成数据 | NVIDIA 依赖深，栈较重 |
| manipulation benchmark 框架 | [[10_Wiki/16_Software/04_Frameworks_Simulation/robomimic｜软件]] | manipulation IL benchmark 可复现 | 离线示教学习、算法对比、研究基线 | 更偏研究，不是工业部署平台 |
| manipulation sim-train 一体化 | [[10_Wiki/16_Software/07_Eval_Benchmarks/ManiSkill｜软件]] | 高吞吐仿真、real2sim、manipulation baseline | manipulation、mobile manip、policy eval | 仍偏研究社区，生产化周边较弱 |

## 一句话判断

- 如果你要 `开放数据接口 + 快速复现 + PyTorch-native`，优先看 [[10_Wiki/16_Software/04_Frameworks_Simulation/LeRobot｜软件]]。
- 如果你要 `大规模 GPU 仿真训练 + humanoid/quadruped + sim2real`，优先看 [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Lab｜软件]]。
- 如果你要 `manipulation offline IL benchmark`，优先看 [[10_Wiki/16_Software/04_Frameworks_Simulation/robomimic｜软件]]。
- 如果你要 `高吞吐 manipulation sim + policy eval`，[[10_Wiki/16_Software/07_Eval_Benchmarks/ManiSkill｜软件]] 是重要对照组。

## 关键比较维度

### 1. 数据接口

- 是否原生支持 episode 数据格式
- 是否方便接入 [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- 是否有 processor / transform / replay 工具

### 2. 算法覆盖

- 是否只支持 RL
- 是否支持 imitation learning、diffusion、VLA
- 是否支持自定义 policy

### 3. benchmark 与复现

- 是否自带标准任务集
- 是否能稳定复现论文结果
- 是否能横向比较多个 policy

### 4. simulation connector

- 是否原生对接 [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Sim｜软件]]、[[10_Wiki/16_Software/04_Frameworks_Simulation/MuJoCo｜软件]]、[[10_Wiki/16_Software/04_Frameworks_Simulation/Gazebo Sim｜软件]]
- 是否支持 sim2real 验证闭环

### 5. 真实机器人接入

- 是否支持 teleop 数据采集
- 是否有 real-robot inference / replay / eval 工具
- 是否能纳入 deployment 级评测流程

## 当前产业判断

- `LeRobot` 正在成为开源 embodied 学习工具链里的标准入口之一，因为它同时占住了数据、模型、benchmark 和真实机器人接入。
- `Isaac Lab` 更像大规模训练底座，不只是 RL 框架，而是与 [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Sim｜软件]]、sim2real、遥操作、multi-GPU/cloud 绑定的学习平台。
- `robomimic` 的地位更接近 manipulation 学术与工程基线，不一定是最终生产框架，但非常适合做 policy benchmark 和 reproducibility 基准。
- 这三类框架未来会共存，不太会只剩一条路线。

## 对长城的启发

- 长城不该一开始就自研全部训练框架。
- 更现实的策略是：
  - 以 [[10_Wiki/16_Software/04_Frameworks_Simulation/LeRobot｜软件]] 作为开放数据与 baseline 层
  - 以 [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Lab｜软件]] 作为大规模仿真训练 benchmark 层
  - 以 [[10_Wiki/16_Software/04_Frameworks_Simulation/robomimic｜软件]] 作为 manipulation policy benchmark 层
  - 自己掌握 `canonical episode schema + eval gate + rollout governance`

## 相关页面

- [[10_Wiki/16_Software/04_Frameworks_Simulation/LeRobot｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Lab｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/robomimic｜软件]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/ManiSkill｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/机器人仿真平台 Simulation Platforms｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/强化学习 Reinforcement Learning｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]

## 主要来源

- [LeRobot](https://huggingface.co/docs/lerobot/index)
- [Isaac Lab Documentation](https://isaac-sim.github.io/IsaacLab/main/index.html)
- [robomimic Overview](https://robomimic.github.io/docs/introduction/overview.html)
- [ManiSkill Documentation](https://maniskill.readthedocs.io/en/latest/)

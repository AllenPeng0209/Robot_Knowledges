---
type: concept
subtype: software
status: active
name_cn: LeRobot
name_en: LeRobot
aliases: [Hugging Face LeRobot]
tags: [concept, robotics, software, lerobot]
importance: high
updated: 2026-04-14
summary: LeRobot 是当前开源 embodied AI 里最值得跟踪的训练框架之一，价值在于把 models、datasets、benchmarks、simulation connector 和 real-world robotics 工具压成统一入口。
---

# LeRobot｜软件

## 定义

LeRobot 是 Hugging Face 推动的开源机器人学习工具链，面向真实世界机器人学习，核心围绕 `models + datasets + tools + benchmarks + real robot workflows` 展开。

## 为什么重要

- 它不是单一模型库，而是在尝试成为开源 embodied learning 的统一入口。
- 对行业最关键的价值是降低复现门槛，把数据、训练和评测拉到同一套 PyTorch 工作流里。
- 对想快速建立机器人学习团队的组织来说，LeRobot 是当前最现实的 baseline 之一。

## 官方信号

- 官方文档明确写的是 “state-of-the-art machine learning for real-world robotics”。
- 目标是提供 `models, datasets, and tools for real-world robotics in PyTorch`。
- 官方同时提供 policy、benchmark、simulation、robot processor 和真实机器人入口，说明它已经不是单纯 dataset 工具。

## 它真正强在哪

### 1. 数据与模型在同一入口

- dataset、policy、benchmark 和 real robot processor 放在同一文档体系下。
- 这让 `teleop -> dataset -> training -> evaluation` 的工作流更连贯。

### 2. 开源 embodied 模型生态聚集

- 文档里已经把 `ACT、SmolVLA、Pi0、Pi05、GR00T N1.5、X-VLA` 这些方法纳入统一入口。
- 这意味着 LeRobot 越来越像“开源 embodied app store”的底层基座。

### 3. 真机与仿真接口兼容

- 官方文档同时给出 `Control & Train Robots in Sim (LeIsaac)` 和 `NVIDIA IsaacLab Arena Environments`。
- 这说明它的目标不是只做离线训练，还要和仿真、benchmark、真实机器人推理对齐。

## 最适合的使用方式

- 建立组织内部第一版机器人学习 baseline
- 接入 [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]] 的数据工作流
- 复现主流 IL / VLA / policy 论文
- 给 OEM 或车厂建立开放 benchmark 环境

## 不适合直接神化的地方

- 它不是低层控制框架。
- 它不是 robot ops 平台。
- 它也不能替代大规模工业仿真平台和 deployment governance。

更准确的定位，是 `open embodied learning workbench`。

## 对长城的意义

- 如果长城需要建立开放 benchmark 和内部学习栈，LeRobot 非常适合做第一层。
- 但长城不应该把核心资产放在“是否完全依赖 LeRobot”上，而应该放在：
  - 自有 episode schema
  - 自有 eval gate
  - 自有 rollout policy

## 相关页面

- [[10_Wiki/16_Software/04_Frameworks_Simulation/机器人训练框架 Training Frameworks｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Isaac Lab｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/机器人仿真平台 Simulation Platforms｜专题]]

## 主要来源

- [LeRobot](https://huggingface.co/docs/lerobot/index)
- [LeRobotDataset v3.0](https://huggingface.co/docs/lerobot/lerobot-dataset-v3)

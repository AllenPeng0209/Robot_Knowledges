---
type: concept
subtype: method
status: active
name_cn: 模仿学习
name_en: Imitation Learning
aliases: [IL, Imitation Learning, Behavior Cloning]
tags: [concept, robotics, software, imitation-learning]
importance: high
updated: 2026-04-10
summary: 模仿学习是 embodied AI 当前最实用的落地训练范式之一，核心不是算法名字，而是示教数据质量、覆盖度和失败恢复信息。
---

# 模仿学习 Imitation Learning｜方法

## 定义

模仿学习是让机器人从人类示教、遥操作轨迹或专家策略中学习动作决策的训练范式，常见实现包括行为克隆、带时序建模的策略学习和更复杂的 diffusion / ACT 类方法。

## 为什么重要

- 在当前机器人产业里，模仿学习是把真实世界数据最快转成可部署策略的核心路径之一。
- 它对 manipulation、装配、分拣和 service task 特别关键，因为这些任务很难完全靠手工规则写出来。
- 产业上看，谁掌握更高质量的示教与数据清洗能力，谁就更容易把模仿学习变成可复制优势。

## 技术原理

- 输入通常包括视觉、机器人状态、任务指令和历史动作。
- 标签通常来自人类示教、teleop、专家策略或高质量回放。
- 训练目标是最小化预测动作与专家动作之间的偏差，或者直接学习更长时域的 action chunk / trajectory。
- 在真实系统里，模仿学习通常还要和 [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]、[[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]、安全约束与执行监控结合。

## 核心指标

- 未见任务与未见物体的泛化能力
- 少量示教下的数据效率
- 对失败恢复、重试和异常扰动的鲁棒性
- episode 成功率与长时序成功率
- 数据清洗与重放后的可复现性

## 技术路线分歧

- 一条路线偏简单行为克隆，训练和部署都更直接，但容易受 covariate shift 影响。
- 一条路线偏更强的时序建模，例如 [[10_Wiki/16_Software/02_Learning_Methods/ACT Action Chunking Transformer｜方法]]、[[10_Wiki/16_Software/02_Learning_Methods/Diffusion Policy｜方法]]、[[10_Wiki/16_Software/01_Foundation_Models/Pi0 Pi05｜方法]] 一类策略，优点是动作表达能力更强，代价是训练和推理更重。
- 一条路线重视分层标注和 skill decomposition，另一条路线尽量保持原始轨迹端到端；这背后反映的是数据工程和模型工程谁更吃重。

## 产业链玩家

- [unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot) 公开支持 `ACT / Diffusion / Pi0 / Pi05 / GR00T`，是当前最有代表性的开放产业样本之一。
- [AGIBOT WORLD 2026](https://www.agibot.com/article/231/detail/54.html) 第一阶段公开就明确聚焦 imitation learning，并保留 error-recovery trajectory。
- [Noitom Robotics Adam-U](https://noitomrobotics.com/purpose-built-humanoid-data-collection-platform-for-embodied-ai/) 则把高质量 teleop 和多模态采集作为 IL 的上游基础设施。

## 成本与瓶颈

- 最大瓶颈不是训练脚本，而是示教质量、任务覆盖度、失败样本、同步精度和数据格式统一。
- 许多团队的问题不是“不会训练 IL”，而是训练数据里没有足够多的恢复动作、接触信息和任务分层标签。
- 从产业链角度看，模仿学习把价值往 [[10_Wiki/11_Maps/机器人数据引擎｜地图]] 和 [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]] 推，而不只是推向模型本身。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，模仿学习是把复杂操作快速从示教迁移到机器人上的关键方法。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，它尤其适合抓取、开关门、装配和服务流程中的高维操作。
- 它与 [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]] 强耦合，因为高质量遥操作几乎就是高质量 IL 数据的直接来源。

## 相关页面

- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]
- [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/ACT Action Chunking Transformer｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/Diffusion Policy｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/Pi0 Pi05｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/GR00T｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[20_Research/23_Company_Deep_Dives/宇树算法与数据栈｜专题]]

## 主要来源

- [Unitree unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot)
- [AGIBOT WORLD 2026](https://www.agibot.com/article/231/detail/54.html)
- [LeRobot](https://github.com/huggingface/lerobot)

---
type: concept
subtype: method
status: active
name_cn: 强化学习
name_en: Reinforcement Learning
aliases: [RL, Reinforcement Learning]
tags: [concept, robotics, software, reinforcement-learning]
importance: high
updated: 2026-04-14
summary: 强化学习在机器人里的价值主要不在“万能大脑”，而在低层控制、恢复策略、难以直接示教的行为优化，以及把离线数据和仿真数据进一步转成更优策略。
---

# 强化学习 Reinforcement Learning｜方法

## 定义

强化学习是让机器人通过试错和奖励信号学习策略的范式。与模仿学习直接学习专家动作不同，RL 的目标是优化长期回报。

## 为什么重要

- 有些能力很难直接靠 demonstration 学出来，例如高动态 locomotion、恢复策略、接触细节和长期回报优化。
- RL 擅长在给定目标下自己搜索更优行为。
- 在机器人里，它更常见的价值不是完全替代 IL，而是补 `低层控制 + 恢复能力 + 后训练优化`。

## 在机器人里的三种现实用法

### 1. 低层控制

- 四足、人形 locomotion、平衡、足端接触、恢复动作，常常由 RL 学出来。
- 这类场景 reward 比较清楚，状态也更结构化。

### 2. manipulation 后训练

- 对抓取、放置、插拔、开门等任务，RL 常用于在已有策略基础上继续优化成功率。
- 特别是 offline-to-online、IL + RL 混合路线。

### 3. 恢复与自适应

- 当机器人偏离正常轨迹、遇到扰动或接触异常时，RL 学到的恢复策略往往比纯规则更有弹性。

## 技术现实

- 纯在线 RL 在真实机器人上通常太贵、太慢、太危险。
- 更现实的路线通常是：
  - `simulation RL`
  - `offline RL`
  - `IL 初始化 + RL fine-tuning`
  - `offline-to-online RL`

因此，机器人产业里讨论 RL，必须同时讨论 [[10_Wiki/16_Software/04_Frameworks_Simulation/Sim2Real 与 Domain Randomization｜专题]]、离线数据质量和部署安全。

## 为什么它没有想象中“万能”

- reward design 很难。
- 样本效率低。
- 真实机器人试错成本高。
- 安全风险大。
- 很多商业任务比起 reward engineering，更适合先用 demonstration 冷启动。

这也是为什么当前 embodied AI 主流更偏 `IL / VLA / world model`，而不是所有事情都直接 RL。

## 但它依然关键的地方

- locomotion
- 动态恢复
- 接触优化
- sim 里可大规模试错的控制问题
- 从静态数据进一步挖策略 improvement 的 offline RL

## 对产业判断最重要的结论

- 不要把 RL 理解成“替代所有数据”，它更像 `把已有数据和仿真继续压出策略增益` 的工具。
- 对 deployment 级机器人，RL 最大价值常常来自 `恢复能力、扰动鲁棒性和控制精修`。
- 对长城这类车厂，RL 更适合优先看在 `四足 / 工业户外 / 越野辅助 / 高动态恢复` 上的价值。

## 相关页面

- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/DAgger Dataset Aggregation｜方法]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Sim2Real 与 Domain Randomization｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/Fleet Learning 与 Online Adaptation｜专题]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[10_Wiki/11_Maps/机器人软件栈总纲｜地图]]

## 主要来源

- [Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems](https://arxiv.org/abs/2005.01643)
- [QT-Opt: Scalable Deep Reinforcement Learning for Vision-Based Robotic Manipulation](https://research.google/pubs/qt-opt-scalable-deep-reinforcement-learning-for-vision-based-robotic-manipulation/)
- [Benchmarking Offline Reinforcement Learning on Real-Robot Hardware](https://arxiv.org/abs/2307.15690)
- [Learning to Walk in the Real World](https://proceedings.mlr.press/v155/ha21c/ha21c.pdf)

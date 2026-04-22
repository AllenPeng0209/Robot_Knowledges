---
type: concept
subtype: software
status: active
name_cn: robomimic
name_en: robomimic
aliases: [Stanford robomimic]
tags: [concept, robotics, software, robomimic]
importance: medium
updated: 2026-04-14
summary: robomimic 是 manipulation 领域非常重要的离线示教学习框架，核心价值在 demonstration datasets、offline learning algorithms 和 reproducible benchmarks。
---

# robomimic｜软件

## 定义

robomimic 是面向机器人示教学习的训练框架，强调 `demonstration datasets + offline learning algorithms + reproducible benchmarks`。

## 为什么重要

- 在 manipulation 领域，它是最像“共同语言”的开源 benchmark 框架之一。
- 官方目标非常明确：让 robot learning 更 accessible、更 reproducible，并能公平 benchmark 任务和算法。
- 对产业团队来说，它最有价值的地方不是部署，而是做 manipulation policy 基准和算法对照。

## 它最适合做什么

- manipulation IL baseline
- offline demonstration learning
- benchmark reproduction
- 多算法横向对比

## 它为什么仍值得关注

- 很多团队直接跳去 foundation model 叙事，但连最基础的 manipulation benchmark 都没有统一复现。
- robomimic 这类框架正好填这个空白。
- 如果连 robomimic 上的基线都跑不稳，谈 deployment 级动作模型通常还太早。

## 强项

- dataset、algorithm、benchmark 体系清晰
- 强调 reproducibility
- manipulation 任务积累深
- 适合做研究到工程的第一层算法筛选

## 短板

- 更偏研究框架，不是规模 deployment 平台。
- 没有把 robot ops、OTA、teleop、site acceptance 这些生产化问题纳入核心。
- 对 humanoid / fleet / multi-robot 不是主战场。

## 对长城的意义

- 长城如果要做工厂 manipulation 或 mobile manipulation，robomimic 非常适合作为 `policy benchmark harness`。
- 但不应把它当未来统一软件底座。

## 相关页面

- [[10_Wiki/16_Software/04_Frameworks_Simulation/机器人训练框架 Training Frameworks｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/Diffusion Policy｜方法]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/LeRobot｜软件]]
- [[20_Research/21_Theses/02_Software_Governance/机器人离线评测 Offline Eval｜专题]]

## 主要来源

- [robomimic Overview](https://robomimic.github.io/docs/introduction/overview.html)
- [What Matters in Learning from Offline Human Demonstrations for Robot Manipulation](https://arxiv.org/abs/2108.03298)

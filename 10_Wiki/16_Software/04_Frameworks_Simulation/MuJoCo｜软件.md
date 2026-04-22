---
type: concept
subtype: software
status: active
name_cn: MuJoCo
name_en: MuJoCo
aliases: [DeepMind MuJoCo]
tags: [concept, robotics, software, mujoco]
importance: high
updated: 2026-04-14
summary: MuJoCo 是通用物理引擎，在 articulated structures 与 contact dynamics 上长期是机器人控制、locomotion 和 RL 的关键基座。
---

# MuJoCo｜软件

## 定义

MuJoCo 是通用物理引擎，目标是为 robotics、machine learning 等需要快速且准确 articulated dynamics 与 contact simulation 的场景提供底座。

## 为什么重要

- 它长期是 locomotion、control、RL 和 contact-rich research 的事实基础设施之一。
- 和更重的数字孪生平台不同，MuJoCo 的核心价值是 `physics + speed + controllability`。

## 官方信号

- 官方明确说 MuJoCo 是 `general purpose physics engine`。
- 目标是支持需要 `fast and accurate simulation of articulated structures interacting with their environment` 的研究和开发。
- 文档特别强调 generalized coordinates、optimization-based contact dynamics、MJCF/MJModel/mjData 分离。

## 它最强的地方

### 1. articulated contact dynamics

- 对 locomotion、manipulation、whole-body control 很关键。
- 适合研究控制器、接触行为、状态估计、系统辨识。

### 2. 速度与可控性

- API 和模型结构清晰，适合做大规模采样和 control/RL 实验。
- 对想快速迭代低层策略的团队非常友好。

### 3. 模型表达

- 支持 MJCF 和 URDF。
- 对 actuator、joint、tendon、constraint 的表达很强。

## 它不擅长什么

- 不是最强的工业数字孪生平台。
- 不是最完整的 sensor-rich synthetic data 平台。
- 对大规模 industrial scene pipeline 和 OpenUSD 资产流没有 Isaac Sim 那么强。

## 对长城的意义

- 长城如果要验证 locomotion、动态恢复、关节级控制和接触丰富任务，MuJoCo 应该作为必备对照组。
- 更适合做 `physics/control benchmark`，而不是唯一企业仿真平台。

## 相关页面

- [[10_Wiki/16_Software/04_Frameworks_Simulation/机器人仿真平台 Simulation Platforms｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/强化学习 Reinforcement Learning｜方法]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Sim2Real 与 Domain Randomization｜专题]]

## 主要来源

- [MuJoCo Overview](https://mujoco.readthedocs.io/en/stable/overview.html)

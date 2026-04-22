---
type: concept
subtype: method
status: active
name_cn: 扩散策略
name_en: Diffusion Policy
aliases: [Diffusion Policy, Action Diffusion, Visuomotor Diffusion Policy]
tags: [concept, robotics, software, imitation-learning, diffusion]
importance: high
updated: 2026-04-10
summary: Diffusion Policy 将机器人动作序列建模为条件扩散生成过程，擅长表达多模态操作轨迹，是 ACT 之外最重要的模仿学习策略基线之一。
---

# Diffusion Policy｜方法

## 定义

Diffusion Policy 是一种把机器人动作生成看作条件扩散过程的 visuomotor policy。模型在观测条件下，从噪声动作序列逐步去噪，生成未来一段可执行动作。

## 为什么重要

- 真实 manipulation 经常存在多种正确动作，例如从左边或右边抓、先推再抓或直接抓。
- 传统行为克隆容易把多种动作平均成一个坏动作，Diffusion Policy 更适合表达这种多模态动作分布。
- 它已经成为机器人模仿学习工具链中的重要 baseline，宇树 `unitree_lerobot` 也公开支持 Diffusion Policy 训练验证。
- 对 embodied AI 来说，它连接了生成模型能力和真实动作执行，是理解“生成式策略”的关键入口。

## 技术原理

- 训练时给真实动作序列加入噪声，让模型学习在观测条件下还原动作。
- 推理时从随机噪声开始，迭代去噪得到动作序列。
- 实际执行一般采用 receding horizon，只执行生成动作中的前几步，然后重新观测和规划。
- 条件输入可以是图像、状态、语言目标或任务编码。
- 相比单步 policy，Diffusion Policy 更适合处理连续接触、绕障和需要微调的操作动作。

## 核心指标

- 多模态任务成功率
- 推理延迟与控制频率
- 轨迹平滑性
- 对扰动和初始状态变化的鲁棒性
- 训练数据规模和质量敏感性

## 技术路线分歧

- 相比 ACT，Diffusion Policy 的表达能力通常更强，但推理成本和部署复杂度更高。
- 相比 Pi0 / GR00T 这类 foundation policy，它更像任务级或场景级策略，而不是天然跨本体通用策略。
- 在真实产品里，它更适合作为 manipulation skill learner，而不是独立承担全部感知、规划、控制和安全。

## 数据要求

- 需要高质量 action trajectory，而不是只有粗粒度任务成功标签。
- 多模态动作数据越丰富，Diffusion Policy 的优势越明显。
- 对时间对齐、动作频率、状态归一化和 episode 切分非常敏感。
- 如果数据里没有失败恢复或扰动后的重试，策略可能在真实部署中缺少 recovery behavior。

## 产业链玩家

- Diffusion Policy 官方项目展示了多种真实机器人 manipulation 任务。
- LeRobot 社区把 diffusion policy 作为可复用训练范式。
- 宇树公开支持 Diffusion Policy，说明它已进入人形/移动操作机器人开发者生态。

## 成本与瓶颈

- 推理迭代次数会影响实时性，尤其在高频控制和低算力边缘设备上。
- 训练稳定性依赖数据预处理和归一化，数据 pipeline 不稳时很难定位问题。
- 长任务仍需要更高层的 skill sequencing 或 VLA 规划，否则 diffusion 只解决局部动作生成。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，Diffusion Policy 是复杂双臂和灵巧操作的重要候选。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，它适合处理移动到位后的连续 manipulation skill。
- 对工业场景，它在柔性抓取、插拔、装配和非结构化工位里更值得关注。

## 相关页面

- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/ACT Action Chunking Transformer｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]

## 主要来源

- [Diffusion Policy official project](https://diffusion-policy.cs.columbia.edu/)
- [Diffusion Policy paper](https://arxiv.org/abs/2303.04137)
- [Unitree unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot)


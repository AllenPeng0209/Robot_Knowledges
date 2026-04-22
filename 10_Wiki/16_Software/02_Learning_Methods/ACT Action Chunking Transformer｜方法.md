---
type: concept
subtype: method
status: active
name_cn: 动作分块 Transformer
name_en: Action Chunking Transformer
aliases: [ACT, Action Chunking Transformer, Action Chunking with Transformers]
tags: [concept, robotics, software, imitation-learning, manipulation]
importance: high
updated: 2026-04-10
summary: ACT 是当前机器人模仿学习里最重要的工程基线之一，核心价值在于用 action chunk 降低逐步动作预测的误差累积，并提高真实操作任务的动作平滑性。
---

# ACT Action Chunking Transformer｜方法

## 定义

ACT 是一种面向机器人模仿学习的策略结构，通常用视觉、机器人状态和任务上下文作为输入，直接预测未来一段动作序列，也就是 `action chunk`。它最有代表性的落地样本来自 ALOHA 体系中的双臂精细操作任务。

## 为什么重要

- ACT 是机器人 manipulation 领域非常实用的 supervised imitation learning 基线。
- 它把策略输出从“下一步动作”提升到“未来一小段动作”，能缓解高频控制下的 jitter 和 compounding error。
- 对产业判断来说，ACT 的意义不只是模型结构，而是它让小规模高质量示教数据更容易变成可运行策略。
- 宇树的 `unitree_lerobot` 已把 ACT 放进公开训练验证链路，说明它已经进入开发者工具栈，而不只是论文方法。

## 技术原理

- 输入侧通常包括多相机图像、关节状态、末端状态和语言/任务标签。
- 输出侧不是单个动作，而是固定 horizon 的动作片段。
- 执行时通常采用 receding-horizon 方式，每个控制周期重新预测或融合多个重叠 action chunk。
- 训练上接近行为克隆，但模型通过时序结构学习动作连续性与短期计划。
- 对双臂、灵巧手、接触丰富任务，action chunk 可以把“拿起、对齐、插入、放下”中的微动作连续性保留下来。

## 核心指标

- episode 成功率
- action chunk 长度与控制频率匹配度
- 轨迹平滑性和接触稳定性
- 少量示教数据下的泛化能力
- 对相机视角、物体位置和初始状态变化的鲁棒性

## 技术路线分歧

- `ACT` 更像强工程基线，优势是可训练、可调、可解释，适合先把一个任务跑起来。
- `Diffusion Policy` 更擅长表达多模态动作分布，但推理成本和调参复杂度通常更高。
- `Pi0 / Pi05 / GR00T` 代表 foundation policy 路线，目标是跨任务跨本体泛化，但仍需要高质量本地数据微调。
- 实际公司不会只选一个算法；更常见的是用 ACT / diffusion 做任务基线，用 VLA / foundation policy 做上层泛化，再用安全控制栈兜底。

## 数据要求

- ACT 对数据同步质量很敏感，尤其是图像、状态和动作时间戳。
- 示教轨迹需要足够平滑，否则模型会学习到人类遥操作中的抖动。
- 任务标签必须清晰，最好能区分成功、失败、恢复、重试和人工干预。
- 如果训练集只包含理想成功轨迹，真实部署时遇到偏离状态会容易崩。

## 产业链玩家

- ALOHA 体系验证了低成本双臂硬件加高质量示教数据的可行性。
- Hugging Face LeRobot 把 ACT 纳入开源机器人学习工具链。
- 宇树通过 [unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot) 公开支持 ACT 训练、数据转换和真实机器人验证。

## 成本与瓶颈

- 主要瓶颈不是 ACT 代码，而是高质量 episode 的生产和筛选。
- 对人形机器人来说，全身运动与手部操作耦合后，ACT 的输出空间会快速变大，需要更强的 action abstraction 或分层控制。
- 对长任务来说，ACT 需要和 task decomposition、VLA 指令理解、失败恢复策略结合，否则容易只解决短 horizon 操作。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，ACT 是从 teleop 数据快速训练局部操作技能的实用路径。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，ACT 适合处理“移动到位后”的抓取、开门、放置、整理等局部技能。
- 对工业机器人，ACT 的价值更多在柔性操作和小批量任务迁移，而不是替代成熟的确定性轨迹规划。

## 相关页面

- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/Diffusion Policy｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/Pi0 Pi05｜方法]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]

## 主要来源

- [ALOHA project](https://tonyzhaozh.github.io/aloha/)
- [Action Chunking with Transformers paper](https://arxiv.org/abs/2304.13705)
- [Unitree unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot)


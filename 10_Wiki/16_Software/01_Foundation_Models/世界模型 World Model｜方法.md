---
type: concept
subtype: method
status: active
name_cn: 世界模型
name_en: World Model
aliases: [World Model, World-Model-Action, Dynamics Model, UnifoLM-WMA]
tags: [concept, robotics, software, world-model, synthetic-data]
importance: high
updated: 2026-04-10
summary: 世界模型在机器人里不是抽象概念，而是连接未来状态预测、合成数据生成、策略增强和仿真评估的关键方法层。
---

# 世界模型 World Model｜方法

## 定义

世界模型是让系统学习“动作会如何改变世界”的模型。对机器人来说，它通常用于预测未来观测、状态变化、接触结果或任务进展，并进一步服务于合成数据生成、策略训练和动作决策。

## 为什么重要

- 机器人比纯语言模型更难，因为动作会改变物理世界，错误动作还可能造成不可逆后果。
- 世界模型提供了在真实执行前进行预测、筛选和 rollout 的可能。
- 宇树的 UnifoLM-WMA-0 明确把 world model 用作 synthetic data simulation engine 和 policy enhancement，说明这条路线已经进入整机厂公开算法栈。
- 数据稀缺时，世界模型和数字孪生可以提高训练样本效率，但不能完全替代真实数据。

## 技术原理

- 输入包括当前观测、机器人状态、动作候选和任务上下文。
- 模型预测未来状态、图像、接触、物体位姿或成功概率。
- 训练可以来自真实 episode、仿真数据、Open-X 这类跨本体数据集和公司自有数据。
- 输出可以用于生成 synthetic data，也可以用于动作候选评估和策略增强。
- 在更完整系统里，世界模型会和 VLA、motion planner、whole-body controller 和 safety monitor 协同。

## 核心指标

- 未来状态预测准确性
- 对接触和物体动力学的预测能力
- synthetic data 对真实策略提升的贡献
- rollout horizon 可用长度
- sim2real gap
- 对未见物体和未见环境的泛化能力

## 技术路线分歧

- 一条路线把世界模型作为仿真引擎，重点是生成训练数据。
- 一条路线把世界模型作为策略增强器，重点是行动前预测结果。
- 一条路线把世界模型作为 foundation model 的一部分，和 VLA/action head 端到端结合。
- 产业上最难的是证明它能稳定提升真实机器人成功率，而不是只生成看起来合理的视频或轨迹。

## 数据要求

- 需要 action-conditioned 的真实交互数据，只看视频通常不够。
- 需要对失败、碰撞、滑落、接触变化等非理想过程有足够覆盖。
- 需要和机器人状态、力/触觉、物体位姿、任务标签同步。
- 如果训练数据缺少物理接触信息，世界模型容易学到视觉相关性，而不是真正可执行动力学。

## 产业链玩家

- Unitree 的 [UnifoLM-WMA-0](https://github.com/unitreerobotics/unifolm-world-model-action) 是当前整机厂公开世界模型路线的重要样本。
- NVIDIA 的 Cosmos / Isaac / GR00T 生态也应从“世界建模 + 仿真 + 策略训练”的组合来理解。
- DataMesh Robotics 代表工业数字孪生和 synthetic data 供应侧。

## 成本与瓶颈

- 高保真世界模型需要大量多模态交互数据，成本并不低。
- 短期预测容易，长 horizon 预测会快速累积误差。
- 生成数据如果没有真实验证闭环，可能放大错误物理规律。
- 对人形机器人，全身动力学、接触、手部操作和环境变化叠加，使世界模型难度显著高于桌面机械臂。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，世界模型是长任务和真实环境泛化的重要候选能力。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，它可以帮助机器人在执行前预估移动、抓取和环境交互后果。
- 对工业机器人，世界模型更容易先在可控数字孪生场景里落地。

## 相关页面

- [[10_Wiki/16_Software/04_Frameworks_Simulation/合成数据与数字孪生 Synthetic Data｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- [[10_Wiki/16_Software/01_Foundation_Models/GR00T｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]

## 主要来源

- [Unitree UnifoLM-WMA-0](https://github.com/unitreerobotics/unifolm-world-model-action)
- [NVIDIA GR00T N1.6](https://research.nvidia.com/labs/gear/gr00t-n1_6/)
- [DataMesh Robotics](https://datamesh.com/robotics/)

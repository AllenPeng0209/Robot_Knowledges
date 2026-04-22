---
type: concept
subtype: method
status: active
name_cn: Pi0 / Pi05 机器人策略
name_en: Pi0 / Pi05 Robot Policy
aliases: [Pi0, Pi05, π0, π0.5, openpi, Physical Intelligence]
tags: [concept, robotics, software, foundation-model, vla]
importance: high
updated: 2026-04-10
summary: Pi0 / Pi05 代表机器人基础策略路线，重点不在单任务 policy，而在跨任务预训练、少量真实数据微调和长期任务执行。
---

# Pi0 Pi05｜方法

## 定义

Pi0 / Pi05 是 Physical Intelligence 公开展示和开源相关代码权重的机器人策略路线。它们可以理解为面向真实机器人控制的 foundation policy，目标是把跨本体、跨任务数据预训练转成可微调、可部署的动作模型。

## 为什么重要

- Pi0 把机器人策略从“每个任务单独训练”推向“基础模型预训练 + 本体/任务微调”。
- openpi 公开代码、权重、推理示例和微调流程，使这条路线成为行业可复现的参照系。
- Pi05 强调更长 horizon、更开放的家庭环境和更自然的语言指令，是机器人从短 demo 走向真实服务任务的关键方向。
- 宇树 `unitree_lerobot` 已公开支持 Pi0 / Pi05，说明这种 foundation policy 正在被整机厂开发工具链接入。

## 技术原理

- 基础模型先从跨机器人、跨任务数据中学习通用感知和动作先验。
- 下游任务再用少量目标机器人数据微调，让模型适配特定 embodiment、相机配置和动作空间。
- 输入通常包括视觉、语言指令、机器人状态和历史上下文。
- 输出通常是连续动作或动作片段，并需要底层控制器、安全约束和任务监控配合。
- openpi 的产业价值在于提供可检查的工程路径，而不只是展示视频。

## 核心指标

- 跨任务泛化能力
- 未见环境和未见物体成功率
- 少量数据微调效率
- 长 horizon 任务成功率
- 语言指令粒度适配能力
- 失败后的恢复与重试能力

## 技术路线分歧

- `Pi0 / Pi05` 走 foundation policy 路线，核心问题是通用预训练能否降低每个新任务的数据成本。
- `ACT / Diffusion Policy` 更像任务级强基线，优势是直接、可控、数据需求清楚。
- `GR00T` 更偏 humanoid generalist model 与 NVIDIA 生态，和 Isaac/Cosmos/Sim pipeline 绑定更深。
- 对公司来说，不应只问“谁模型更大”，而要问“模型能否被自己的数据引擎持续微调和评估”。

## 数据要求

- 基础预训练需要跨平台、跨任务数据，单一机器人数据很难形成通用先验。
- 微调阶段需要目标机器人真实数据，尤其是摄像头视角、关节状态、动作空间和任务定义一致的数据。
- 长任务需要不仅记录成功演示，还要记录失败、中断、恢复和子任务边界。
- 如果本体差异太大，基础模型迁移仍会遇到 action space 和 dynamics mismatch。

## 产业链玩家

- Physical Intelligence 是这一路线的代表。
- Hugging Face / LeRobot 生态降低了下游团队使用和复现实验的门槛。
- 宇树通过 `unitree_lerobot` 把 Pi0 / Pi05 放到 G1 + 灵巧手的数据和部署链路里。

## 成本与瓶颈

- 基础模型不是数据替代品，而是把数据需求从“每任务从零开始”改成“需要高质量适配数据”。
- 长 horizon 成功率仍是瓶颈，尤其是家庭和服务场景中不可控变量太多。
- 微调数据少不代表数据便宜，因为高质量 teleop、QA、episode 标注和真实评测仍然昂贵。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，Pi0 / Pi05 是通用家庭和服务任务最值得跟踪的 foundation policy 路线之一。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，它们代表“语言任务 -> 移动与操作协同执行”的上层能力。
- 对工业机器人，这一路线短期更像柔性工位增强，而不是替代所有成熟自动化逻辑。

## 相关页面

- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/ACT Action Chunking Transformer｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/Diffusion Policy｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/GR00T｜方法]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]

## 主要来源

- [Physical Intelligence openpi announcement](https://www.pi.website/blog/openpi)
- [Physical Intelligence Pi05](https://www.pi.website/blog/pi05)
- [openpi GitHub](https://github.com/Physical-Intelligence/openpi)
- [Unitree unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot)


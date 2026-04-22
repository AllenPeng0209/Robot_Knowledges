---
type: concept
subtype: method
status: active
name_cn: GR00T 通用人形机器人模型
name_en: GR00T
aliases: [NVIDIA GR00T, GR00T N1, GR00T N1.5, GR00T N1.6]
tags: [concept, robotics, software, foundation-model, humanoid]
importance: high
updated: 2026-04-10
summary: GR00T 是 NVIDIA 面向通用人形机器人的基础模型路线，值得作为 humanoid foundation model、仿真数据和真实遥操作数据融合的产业样本来跟踪。
---

# GR00T｜方法

## 定义

GR00T 是 NVIDIA 面向通用人形机器人和 embodied AI 的基础模型路线。它不是单一算法模块，而是把视觉语言模型、动作生成、真实/仿真数据、机器人平台适配和评估工具链组合起来的 humanoid generalist model 体系。

## 为什么重要

- GR00T 代表大厂把 AI 基础模型能力、GPU 算力、仿真平台和机器人生态整合到一条产业链。
- NVIDIA 的路线把 `model + simulation + data + deployment ecosystem` 绑定在一起，和单纯开源 policy repo 不同。
- 对人形机器人公司来说，GR00T 的关键问题不是“能不能直接拿来商用”，而是它是否会成为通用人形模型的事实参考架构。
- 宇树 `unitree_lerobot` 公开支持 GR00T，NVIDIA GR00T N1.6 页面也提到 Unitree G1 相关数据与真实机器人评估，说明两者已有明确生态交集。

## 技术原理

- 上层用视觉语言能力理解任务、环境和指令。
- 动作侧通常以 action chunk 或连续动作序列形式输出。
- 数据侧混合真实遥操作、机器人数据集、仿真数据和特定平台数据。
- 训练后还需要 DAgger、fine-grained subtask annotation、real robot evaluation 等工程闭环。
- 在 NVIDIA 生态里，GR00T 还要和 Isaac、Cosmos、Omniverse、GPU 推理栈一起理解。

## 核心指标

- 跨人形本体泛化能力
- 双臂操作与全身协同能力
- 未见物体、未见环境、未见指令成功率
- 仿真到真实迁移效果
- 数据追加后模型改进速度
- 真实机器人长任务稳定性

## 技术路线分歧

- GR00T 是平台生态路线，Pi0 / Pi05 更像开源 foundation policy 路线。
- ACT / Diffusion Policy 是可复现的任务级策略，GR00T 试图覆盖更宽的人形任务空间。
- 世界模型路线更强调可交互预测和合成数据生成，GR00T 更强调通用人形策略与生态部署。
- 产业上可能出现“整机厂自建数据 + 外部 foundation model + 本地策略微调”的混合模式。

## 数据要求

- 需要覆盖多机器人、多任务、多场景的真实数据。
- 需要高质量 teleop 数据，尤其是双臂、全身和灵巧手相关数据。
- 需要仿真数据补足危险、稀有、难采集任务，但不能只依赖 synthetic。
- 需要细粒度子任务标注，否则语言指令到动作执行的映射会不稳定。

## 产业链玩家

- NVIDIA 是 GR00T 体系的核心推动者。
- Unitree G1、Agibot Genie-1、Bimanual YAM 等平台出现在 GR00T N1.6 相关评测和数据语境中。
- 对机器人公司来说，是否接入 NVIDIA 生态会影响其仿真、训练和部署路径。

## 成本与瓶颈

- 大模型能力必须落到真实机器人闭环评估，否则容易停留在 demo。
- 人形机器人 action space 大、动力学复杂，模型输出仍需要底层控制和安全边界。
- OOD 泛化仍然困难，特别是开放家庭环境和复杂长任务。
- NVIDIA 生态集成度高是优势，也可能带来工具链锁定。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，GR00T 是最值得跟踪的通用模型路线之一。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，它提供“语言理解 + 动作策略 + 仿真训练”的上层能力参考。
- 对工业机器人，它更可能先在人形/移动操作混合场景中验证，而不是立刻替代传统 PLC/工业臂控制栈。

## 相关页面

- [[10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司]]
- [[10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/Pi0 Pi05｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]

## 主要来源

- [NVIDIA GR00T N1.6](https://research.nvidia.com/labs/gear/gr00t-n1_6/)
- [Unitree unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot)


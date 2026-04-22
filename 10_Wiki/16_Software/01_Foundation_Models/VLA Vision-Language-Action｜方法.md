---
type: concept
subtype: method
status: active
name_cn: VLA
name_en: Vision-Language-Action
aliases: [VLA, Vision-Language-Action]
tags: [concept, robotics, software, vla]
importance: high
updated: 2026-04-10
summary: VLA 试图把视觉理解、语言指令和动作输出统一进一个模型接口，它很重要，但当前真正受限的仍是数据、评估和执行闭环。
---

# VLA Vision-Language-Action｜方法

## 定义

VLA 是把视觉输入、语言任务描述和动作输出统一到同一模型或方法框架中的机器人路线，目标是提升任务泛化和少示教能力。

## 为什么重要

- 它是具身智能里最吸引人的方法叙事之一，因为它承诺“看懂、听懂、做出来”在一个接口里完成。
- 对机器人公司来说，VLA 提供了把互联网模型能力迁移到物理动作空间的想象空间。
- 但它真正重要的地方，不是 demo，而是它是否能在新任务和真实环境里减少工程定制。
- 从价值捕获角度看，VLA 是软件层里最有希望直接拿走平台价值的一支，因为一旦模型和数据接口能跨本体复用，它不只是降集成成本，还可能形成收费的模型平台和开发标准，见 [[10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题]]。

## 技术原理

- 常见做法是把图像、文本和机器人状态编码成统一表征，再预测动作 token、轨迹或低维控制目标。
- 训练数据通常来自人类示教、远程操控、仿真数据、互联网视频或多机体混合数据。
- 在部署侧，VLA 往往还要借助 [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]、[[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]] 和 [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]] 才能形成稳定闭环。

## 核心指标

- 未见任务和未见场景的成功率
- 对少量示教和跨本体迁移的数据效率
- 动作延迟、执行稳定性和长时序成功率
- 安全约束下的可控性与人工干预频率
- 数据采集成本与评估可重复性

## 技术路线分歧

- 一条路线强调端到端，直接从多模态输入到动作输出；另一条路线更像“VLM + 规划 + 控制”的分层系统。
- 一条路线押大规模预训练和通用表示；另一条路线更重视高质量机器人专用数据。
- 当前最大的分歧不是“VLA 有没有用”，而是“它应该替代多少传统机器人栈”。

## 产业链玩家

- 大模型和多模态基础设施玩家会影响预训练与部署底座，例如 [[10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司]]。
- 本体与系统玩家会争夺谁能把 VLA 变成真实机器人能力，例如 [[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]]、[[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]]。
- 对研究生态来说，[[10_Wiki/13_Sectors/具身智能 Embodied AI｜概念]] 是其最直接的概念母体。

## 成本与瓶颈

- 当前最大成本是高质量机器人动作数据，而不是模型参数本身。
- 最大瓶颈是评估标准缺失、长尾任务覆盖不足、动作安全性和真实世界闭环鲁棒性。
- 这也是为什么 VLA 很容易制造期待，但距离稳定部署仍常差一整层工程系统。
- 在现阶段，它创造的现实价值更多还是减少部分示教和规则工程成本，而不是马上替代 [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]] 里的硬件成本项；软件层能否真正捕获高利润，取决于数据网络和部署闭环是否形成。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]] 来说，VLA 决定的是“通用操作想象力”，不是单独决定量产节奏。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]] 来说，它更适合作为提效器，而不是立刻替代成熟任务栈。
- 它和 [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]] 的关系很强，因为越复杂的末端能力，越需要更高维的数据和更好的动作接口。

## 相关页面

- [[10_Wiki/13_Sectors/具身智能 Embodied AI｜概念]]
- [[10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题]]
- [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
- [[10_Wiki/16_Software/01_Foundation_Models/Pi0 Pi05｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/GR00T｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]]
- [[10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司]]
- [[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]]

## 主要来源

- [OpenVLA](https://openvla.github.io/)
- [RT-2](https://robotics-transformer2.github.io/)

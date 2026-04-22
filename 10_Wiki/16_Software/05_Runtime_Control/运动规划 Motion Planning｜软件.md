---
type: concept
subtype: software
status: active
name_cn: 运动规划
name_en: Motion Planning
aliases: [Motion Planning]
tags: [concept, robotics, software, motion-planning]
importance: high
updated: 2026-04-09
summary: 运动规划负责把任务目标翻译成可执行、可避障、可落地的轨迹，是机器人从“知道要做什么”走向“真的做出来”的关键接口层。
---

# 运动规划 Motion Planning｜软件

## 定义

运动规划是为机器人生成满足几何、动力学和环境约束的可执行动作序列与轨迹的过程，通常位于任务决策与底层控制之间。

## 为什么重要

- 它是高层意图进入真实物理世界前的第一道可部署性筛选。
- 没有规划，机器人即使看懂场景或接到语言指令，也很难稳定完成动作。
- 对复杂系统来说，规划层是连接感知、地图、控制和安全约束的系统接口。
- 从价值链看，运动规划通常不直接像核心零部件那样抓住 BOM 价值，但它能显著降低现场适配、失败率和人工调试成本，因此更常以集成效率和 TCO 改善来兑现价值，见 [[10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题]]。

## 技术原理

- 常见分层包括任务层、路径层、轨迹层和在线重规划层。
- 规划器会结合运动学、碰撞检测、约束优化和控制接口，输出给执行器或控制器可接受的目标。
- 在真实系统里，它通常通过 [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]] 与环境模型、传感器和 [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]] 交互。

## 核心指标

- 规划成功率与规划时间
- 轨迹平滑度、碰撞裕度和可执行性
- 在线重规划延迟
- 对动态环境和接触任务的适应能力
- 与底层控制、末端执行器和任务系统的接口稳定性

## 技术路线分歧

- 采样式方法更通用、易扩展，但在复杂约束下可能慢且不稳定。
- 优化式方法更适合处理多约束与平滑性，但调参和初值敏感度更高。
- 学习式规划或 end-to-end policy 看起来更优雅，但在安全边界、可解释性和部署一致性上仍有明显限制。

## 产业链玩家

- 开源生态和工具链玩家提供通用框架，例如 MoveIt 这类主流规划栈。
- 平台厂商会把规划与仿真、感知和部署工具链打通。
- 真正形成差异的，通常是整机厂如何把规划层和本体结构、末端执行器、任务定义深度耦合。

## 成本与瓶颈

- 规划层的最大成本不是软件 license，而是建模、调参、现场适配和异常工况覆盖。
- 真正卡部署的常常是环境变化、抓取接触、传感误差和控制接口不稳定。
- 所以 motion planning 的 deployability 取决于它和硬件、感知、控制是否形成闭环，而不是算法单点漂亮与否。
- 对整机厂来说，规划做得好更多是缩短集成周期、降低任务切换成本和运维 TCO；只有当规划栈能跨场景、跨机型复用时，软件层才更接近独立的价值捕获。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]] 来说，运动规划是商业化最直接的技术门槛之一。
- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]] 来说，它不仅要管手臂，还要和平衡、步态、接触约束一起考虑。
- 它与 [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]]、[[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]] 的关系，决定了“通用意图”能否落成“安全动作”。

## 相关页面

- [[10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]]
- [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]

## 主要来源

- [MoveIt Documentation](https://moveit.picknik.ai/main/index.html)
- [OMPL](https://ompl.kavrakilab.org/)

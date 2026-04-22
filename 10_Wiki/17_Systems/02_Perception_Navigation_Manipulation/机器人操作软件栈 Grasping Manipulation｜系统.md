---
type: system
status: active
tags: [system, robotics, manipulation, grasping, motion-planning]
updated: 2026-04-14
summary: 把机器人操作真正拆成目标识别、姿态估计、抓取规划、运动规划、接触控制和恢复策略六层，说明 manipulation 是完整系统问题，不是单一 policy 问题。
---

# 机器人操作软件栈 Grasping Manipulation｜系统

## 这页回答什么

机器人“会抓、会放、会插、会拧”在软件上到底由哪些层组成，为什么 manipulation 是系统集成问题，而不是单一模型或单一 planner 问题。

## 核心结论

- manipulation 不是“抓取模型”一层，而是 `感知 -> 姿态 -> grasp -> motion -> contact -> recovery` 的长链路。
- 当前最容易被低估的是 `visual servo / force control / tactile recovery`，这些比单次抓取演示更接近 deployment 成败。
- 真正进工厂以后，最有价值的不是炫技动作，而是稳定完成 `取、放、插、按、扫码、补料、开关门`。

## 六层操作栈

| 层级 | 主要职责 | 典型对象 |
| --- | --- | --- |
| Scene understanding | 目标识别、语义分割、工作空间理解 | detector、segmenter、scene graph |
| Pose estimation | 目标位姿、抓取点、放置位姿 | pose estimator、keypoint、ICP |
| Grasp synthesis | 抓取候选生成、质量评估 | grasp planner、grasp scorer |
| Motion planning | 无碰撞路径、约束求解 | MoveIt、planning scene、IK |
| Servo / contact | 近场对准、接触修正、力控 | visual servo、MoveIt Servo、force loop |
| Recovery | 失败重试、重定位、请求接管 | retry、regrasp、fallback |

## 真正难的地方

### 1. 感知和抓取点并不是一回事

- 检测到物体，不等于知道如何抓。
- 机器人需要同时知道 `从哪里抓、以什么姿态抓、抓起来以后如何不碰撞、放哪`。
- 对透明、反光、柔性、堆叠物体，这个难度会快速上升。

### 2. 运动规划只是中段

- motion planner 负责把目标位姿转成可执行轨迹，但它必须依赖：
  - 正确的 planning scene
  - 可用的 IK
  - 关节和工具约束
- 所以很多“规划失败”其实根因不在 planner，而在 scene 或 grasp 输入。

### 3. 最后几厘米要靠 servo 和接触反馈

- 真正的操作成功率，很大程度取决于 `接近目标后的微调`。
- visual servo、力控、触觉反馈和 compliance 对插接、装配、推拉、放置尤为关键。
- 如果没有最后几厘米的软件栈，系统会停留在 demo 阶段。

### 4. 恢复能力比单次成功更值钱

- 部署级操作栈必须能处理：
  - 抓空
  - 滑落
  - 被遮挡
  - 工装偏移
  - 目标不在预期位置
- 所以 recovery policy 是操作软件栈的标准配置，不是补充项。

## 工业语言下的操作软件

- 对 B2B 客户，采购语言通常不是 `foundation model`，而是：
  - 支持哪些 task primitive
  - 对哪些料件和工装有稳定 recipe
  - 失败后怎么恢复
  - 与 PLC / MES / WMS 怎么打通

## 对长城最重要的判断

- 长城最该优先沉淀的操作 primitive 是：
  - `pick/place`
  - `press/button`
  - `open/close`
  - `insert/align`
  - `scan/confirm`
- 这些 primitive 一旦软件化，才能复用到线边、仓储、越野和服务类场景。

## 相关页面

- [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人感知栈：3D视觉、LiDAR、tactile、IMU｜系统]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人技能运行时与任务编排 Skill Runtime｜系统]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人工业软件集成层 MES、WMS、SCADA、PLC｜系统]]

## 主要来源

- [MoveIt documentation](https://moveit.picknik.ai/main/index.html)
- [MoveIt Servo tutorial](https://moveit.picknik.ai/main/doc/examples/moveit_servo/moveit_servo_tutorial.html)
- [PickNik MoveIt Pro](https://picknik.ai/pro/)

---
type: system
status: active
tags: [system, robotics, skill-runtime, task-orchestration, behavior-tree]
updated: 2026-04-14
summary: 机器人技能运行时把高层模型、动作 primitive、行为树、任务状态和恢复策略接成可交付系统，是大脑真正变成产品的中间层。
---

# 机器人技能运行时与任务编排 Skill Runtime｜系统

## 这页回答什么

为什么机器人不能只靠“大脑模型”直接上线，必须有 `skill graph / behavior tree / state machine / task planner / recovery policy` 这一层来把模型和执行系统粘起来。

## 核心结论

- skill runtime 是机器人软件里最容易被低估、但最接近采购语言的一层。
- 真正可交付系统，不是“一个模型做完全部”，而是 `模型 + 技能 + 守卫条件 + 恢复策略`。
- 这层越清晰，越容易做验证、回滚、审计和客户化。

## 这一层通常包含什么

| 模块 | 主要职责 | 为什么重要 |
| --- | --- | --- |
| Skill interface | 统一技能输入输出、前置条件、后置条件 | 没有接口就很难复用 |
| Blackboard / world state | 保存任务上下文、物体状态、站点状态 | 长任务必须有共享状态 |
| Behavior tree / state machine | 组织执行逻辑、条件跳转和 fallback | 让系统可解释、可审计 |
| Task planner | 子任务拆解、技能选择、任务排序 | 连接高层意图和底层技能 |
| Recovery policy | 失败重试、切换技能、请求接管 | 决定恢复率和可部署性 |
| Runtime observability | 记录每一步做了什么、为什么失败 | 决定排障和持续学习效率 |

## 为什么它比单纯模型更接近 B2B 采购语言

- B2B 客户很少直接买“模型”，更常买的是：
  - 某套工位 task library
  - 某种稳定流程 runtime
  - 某种异常恢复和 SOP
- 也就是说，客户真正关心的是 `这个系统怎么执行、怎么停、怎么恢复、怎么审计`。

## 三种典型实现路线

### 1. Behavior tree 路线

- 优点是结构清晰、可解释、容易表达 guard / fallback。
- 特别适合需要显式恢复逻辑和安全门槛的工业场景。

### 2. State machine 路线

- 更适合流程固定、状态边界清晰的任务。
- 在简单工站、设备交互和安全状态切换里仍然非常有效。

### 3. Skill graph + planner 路线

- 用高层 planner 选择技能，再由 runtime 负责编排和守卫。
- 这是当前更接近具身大模型落地的路线，因为它允许高层灵活、低层稳定。

## 当前主流参考样本

| 样本 | 代表意义 |
| --- | --- |
| [[10_Wiki/16_Software/06_Developer_Tools_SDKs/BehaviorTree.CPP｜软件]] | 开源行为树底座 |
| [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/PickNik｜公司]] | manipulation runtime 与行为执行平台 |
| [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Intrinsic｜公司]] | 工业技能编排和 Flowstate 软件层 |
| [[10_Wiki/16_Software/06_Developer_Tools_SDKs/Open-RMF Fleet Adapter｜软件]] | 多机器人任务分发与设施级编排 |

## 对长城最重要的判断

- 长城最该自建的不是某个模型本身，而是：
  - `技能接口规范`
  - `task graph`
  - `recovery library`
  - `station contract`
- 这样外部模型和本体才能替换，而业务流程不会一起推倒重来。

## 相关页面

- [[10_Wiki/16_Software/01_Foundation_Models/具身大模型训练与推理栈 Embodied Model Training Inference｜专题]]
- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/BehaviorTree.CPP｜软件]]
- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/MoveIt｜软件]]
- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/Open-RMF Fleet Adapter｜软件]]
- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人操作软件栈 Grasping Manipulation｜系统]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人实时控制与边缘推理 Runtime｜系统]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/多机器人与设施级编排 Multi-Robot Orchestration｜系统]]
- [[20_Research/21_Theses/02_Software_Governance/机器人 MLOps、DataOps 与发布治理｜专题]]

## 主要来源

- [BehaviorTree.CPP](https://www.behaviortree.dev/)
- [Intrinsic Flowstate](https://www.intrinsic.ai/flowstate)
- [PickNik MoveIt Pro](https://picknik.ai/pro/)
- [Open-RMF docs](https://openrmf.readthedocs.io/en/latest/)

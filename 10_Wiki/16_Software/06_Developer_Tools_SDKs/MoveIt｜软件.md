---
type: concept
subtype: software
status: active
name_cn: MoveIt
name_en: MoveIt
aliases: [MoveIt 2, MoveIt Pro]
tags: [concept, robotics, software, manipulation, motion-planning, moveit]
importance: high
updated: 2026-04-14
summary: MoveIt 是 ROS 2 manipulation developer stack 的事实标准之一，强项在运动规划、碰撞检查、Planning Scene、Task Constructor 和 Servo，而不是通用机器人“大脑”。
---

# MoveIt｜软件

## 定义

MoveIt 是 ROS 2 上最重要的 manipulation 平台之一，围绕 `kinematics + motion planning + collision checking + trajectory processing + task construction + servo control` 组织机械臂工作流。

## 为什么重要

- 它是很多机械臂、双臂、移动操作项目的默认开发底座。
- 官方文档把它定义为 ROS 2 的 robotic manipulation platform，并明确覆盖 motion planning、manipulation、3D perception、kinematics、control 和 navigation。
- 这意味着它不是一个单点规划器，而是 manipulation software stack 的工程入口。

## 它最强的地方

### 1. Planning Scene 与碰撞感知

- MoveIt 的核心价值不是“会规划”，而是把规划建立在统一 `Planning Scene` 上。
- 这让环境物体、附着物、碰撞体和机器人状态能进入同一上下文。
- 对工业工位和移动操作来说，这比单纯算法名称更重要。

### 2. 插件化运动规划

- 官方文档明确说明 MoveIt 通过 plugin interface 接 motion planners。
- 默认路线围绕 OMPL，同时也支持 Pilz industrial motion planner 和 CHOMP。
- 这使它更像 `planning orchestration layer`，而不是单一 planner。

### 3. move_group / MoveGroupInterface

- `move_group` 是它对外暴露动作规划与执行能力的关键节点。
- C++ 接口允许基于 planning group 快速建立应用层控制逻辑。
- 对开发团队来说，这大幅降低了 manipulation 应用的起步成本。

### 4. Task Constructor 与 Servo

- 官方目录里已经把 `MoveIt Task Constructor` 和 `MoveIt Servo` 放成一级概念。
- 前者更适合多步操作任务拆解，后者更适合 Cartesian jog、teleop、近实时控制和末端微调。
- 这说明 MoveIt 不是只做“离线规划”，而是在向 runtime 侧延伸。

## 最适合什么

- 机械臂抓取与放置
- 工位级装配与插接
- 移动操作中的机械臂子系统
- 需要显式碰撞检查、路径约束和轨迹处理的工业任务

## 不适合直接神化的地方

- 它不是 [[10_Wiki/16_Software/01_Foundation_Models/具身大模型训练与推理栈 Embodied Model Training Inference｜专题]]。
- 它不负责 fleet ops、OTA 和大规模部署治理。
- 它也不是所有低延迟闭环控制的最终答案，Servo 仍要和底层实时运行时配合。

更准确的定位，是 `manipulation developer platform`。

## 对长城的意义

- 如果长城要做线边操作、双臂装配、治具交互、移动操作臂，MoveIt 应进入第一批标准工具栈。
- 更合理的做法不是把 MoveIt 当成护城河，而是把它放在：
  - `manipulation benchmark layer`
  - `planning scene standard layer`
  - `task library execution layer`
- 真正应该自建的是 `station contract + recovery library + supplier-independent task spec`。

## 相关页面

- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/机器人开发工具与 SDK｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]
- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人操作软件栈 Grasping Manipulation｜系统]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人技能运行时与任务编排 Skill Runtime｜系统]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/PickNik｜公司]]

## 主要来源

- [MoveIt 2 Documentation](https://moveit.picknik.ai/main/index.html)
- [Motion Planning](https://moveit.picknik.ai/main/doc/concepts/motion_planning.html)
- [Move Group C++ Interface](https://moveit.picknik.ai/main/doc/examples/move_group_interface/move_group_interface_tutorial.html)
- [MoveIt Servo Tutorial](https://moveit.picknik.ai/main/doc/examples/moveit_servo/moveit_servo_tutorial.html)

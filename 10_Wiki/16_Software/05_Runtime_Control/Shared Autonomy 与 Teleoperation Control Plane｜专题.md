---
type: topic
status: active
tags: [software, robotics, teleoperation, shared-autonomy, control-plane]
updated: 2026-04-14
summary: Shared autonomy 不是纯遥控，也不是全自动，而是把接管机制、assist 模式、UI、时延预算、录制回流和安全互锁变成统一控制平面。
---

# Shared Autonomy 与 Teleoperation Control Plane｜专题

## 这页回答什么

机器人在真实部署里，为什么经常不是“全自动”也不是“纯遥控”，而是 shared autonomy；以及这套控制平面到底由哪些软件部件组成。

## 核心结论

- shared autonomy 是当前大多数复杂机器人商业化的真实形态，不是临时过渡。
- 这层最关键的不是手柄，而是 `接管协议、权限、时延预算、录制回流和安全互锁`。
- 如果 teleop 不结构化记录，就失去它作为数据飞轮和运维飞轮的价值。

## 控制平面的关键模块

| 模块 | 主要职责 |
| --- | --- |
| Intervention policy | 什么情况下允许接管、何时必须接管 |
| Assist mode | 远程操作到底控制高层目标还是低层动作 |
| Operator UI | 视频、地图、状态、报警、任务上下文 |
| Latency budget | 视频、控制、确认链路各自允许多大延迟 |
| Session recording | 记录视频、状态、指令、事件和结果 |
| Safety interlock | 接管时的权限、互锁、审计和急停边界 |

## 三种常见模式

### 1. Full teleop

- 适合极早期采数和极端异常场景。
- 好处是灵活，坏处是成本高且难规模化。

### 2. Shared autonomy

- 机器人自主完成大部分流程，人类只在难段接管。
- 这是目前最现实、也最有数据价值的模式。

### 3. Supervisory autonomy

- 人更多做批准、派单、恢复确认，而不是持续操作。
- 是 shared autonomy 进一步成熟后的目标状态。

## Latency budget 为什么必须单独算

- teleop 不是只看平均网络延迟，还要看：
  - 视频链路
  - 控制链路
  - 状态回传
  - 安全互锁确认
- 如果这些预算不清楚，就无法判断某任务能否远程接管。

## 录制回流为什么是资产

- 一次接管 session 至少应该回流：
  - 触发原因
  - 操作上下文
  - 操作轨迹
  - 恢复结果
  - 是否可用于训练
- 否则 teleop 只会变成成本，不会变成数据资产。

## 对长城最重要的判断

- 长城应该把 teleop 定义成标准软件产品，而不是工程临时工具。
- 至少要有：
  - 统一 intervention taxonomy
  - 统一 session replay
  - 统一 operator audit trail
  - 统一从接管到训练数据的转换规则

## 相关页面

- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/17_Systems/05_Safety_Security/机器人网络安全与设备信任 Cybersecurity｜系统]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据飞轮 Data Flywheel｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人 MLOps、DataOps 与发布治理｜专题]]

## 主要来源

- [Formant teleoperation overview](https://formant.io/resources/learn/learn-teleoperation/)
- [Freedom Robotics docs](https://docs.freedomrobotics.ai/)
- [Viam fleet](https://www.viam.com/product/fleet)

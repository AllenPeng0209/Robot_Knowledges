---
type: concept
subtype: software
status: active
name_cn: Nav2
name_en: Nav2
aliases: [Navigation2, ROS 2 Navigation]
tags: [concept, robotics, software, navigation, nav2]
importance: high
updated: 2026-04-14
summary: Nav2 是 ROS 2 时代最重要的开源导航 SDK 之一，强项在 server/plugin 架构、BT Navigator、recovery 和 lifecycle 管理，适合把 AMR 导航做成可维护系统。
---

# Nav2｜软件

## 定义

Nav2 是 ROS 2 上的开源导航框架，围绕 `planner / controller / smoother / route / behavior server + BT Navigator + lifecycle management` 组织移动机器人导航工作流。

## 为什么重要

- 它是很多 AMR、配送机器人和室内物流机器人默认采用的导航栈。
- 官方文档把概念层明确拆成 Behavior Trees、navigation servers、state estimation、environmental representation 和 lifecycle nodes。
- 这说明 Nav2 的价值不只是“从 A 到 B”，而是把导航变成一套可配置、可恢复、可上线的系统。

## 它最强的地方

### 1. Server / plugin 架构

- Nav2 官方把 planner、controller、smoother、route、behavior server 独立成模块。
- 这让不同算法可以按插件方式替换，而不是把全部逻辑绑死在单一节点里。
- 对工程团队来说，这比单一最优算法更重要。

### 2. BT Navigator

- Nav2 把 behavior tree 放在导航执行入口，而不是只做底层路径搜索。
- 这让导航天然带上 `fallback / recovery / task flow` 语义。
- 也是它和 [[10_Wiki/16_Software/06_Developer_Tools_SDKs/BehaviorTree.CPP｜软件]] 结合最紧密的地方。

### 3. Lifecycle 管理

- 官方 API 文档把 lifecycleStartup、waitUntilNav2Active 等能力直接暴露给开发者。
- 这意味着 Nav2 不是“能跑起来就行”，而是考虑了上线、切换、启动时序和可维护性。

### 4. 导航扩展面很广

- 文档覆盖 docking、collision monitor、GPS localization、semantic segmentation、VIO augmentation、speed limit 和 keepout zone。
- 这说明它是通用导航开发平台，而不只是 demo stack。

## 最适合什么

- 室内 AMR
- 工厂线边配送
- 园区/楼宇内物流
- 需要 recovery 和 facilities 接入的移动机器人

## 主要边界

- 它最强的是 ROS 2 indoor navigation，而不是通用室外 autonomy stack。
- 它不直接解决机械臂 manipulation。
- 对复杂 outdoor、dynamic semantics、端到端移动操作，仍要和其他系统层结合。

## 对长城的意义

- 长城如果要在工厂、园区、仓储先做移动底盘与物流机器人，Nav2 应是第一批标准 benchmark。
- 更务实的做法，是把 Nav2 用作：
  - `indoor navigation baseline`
  - `recovery behavior baseline`
  - `facility-ready navigation SDK`
- 但长城仍应自建 `地图治理、任务接口、站点 contract、调度与回写`。

## 相关页面

- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/机器人开发工具与 SDK｜专题]]
- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/BehaviorTree.CPP｜软件]]
- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人定位、建图与导航栈 SLAM VIO Navigation｜系统]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/多机器人与设施级编排 Multi-Robot Orchestration｜系统]]
- [[10_Wiki/17_Systems/06_Facility_Interfaces/README]]

## 主要来源

- [Nav2 Concepts](https://docs.nav2.org/concepts/index.html)
- [Nav2 Behavior Trees](https://docs.nav2.org/behavior_trees/index.html)
- [Nav2 Simple Commander API](https://docs.nav2.org/commander_api/index.html)

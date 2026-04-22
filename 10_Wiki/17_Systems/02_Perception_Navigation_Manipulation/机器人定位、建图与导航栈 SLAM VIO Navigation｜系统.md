---
type: system
status: active
tags: [system, robotics, slam, vio, localization, navigation]
updated: 2026-04-14
summary: 把机器人导航真正拆成状态估计、建图、定位、全局规划、局部控制与恢复策略六层，避免把“能移动”误解成单一导航算法问题。
---

# 机器人定位、建图与导航栈 SLAM VIO Navigation｜系统

## 这页回答什么

机器人从“知道自己在哪”到“知道怎么过去”，软件上到底经过哪些层，`SLAM / VIO / localization / mapping / planning / recovery` 各自承担什么职责。

## 核心结论

- 导航不是单一算法，而是 `状态估计 + 地图 + 规划 + 控制 + 恢复` 的闭环。
- 室内 AMR 级导航已接近成熟，但 `动态环境 + 语义理解 + 与操作耦合` 仍是明显缺口。
- 真正让导航可部署的，不只是地图精度，而是 `重定位、异常恢复和业务系统回写`。

## 六层导航栈

| 层级 | 主要职责 | 典型软件对象 |
| --- | --- | --- |
| State estimation | IMU、轮速、视觉、LiDAR 融合 | EKF、UKF、VIO |
| Mapping | occupancy、semantic、topological maps | 2D/3D map、voxel、semantic map |
| Localization | 机器人在已有地图中的位置估计 | AMCL、scan matching、VIO relocalization |
| Global planning | 站点级路径与路线 | global planner、route server |
| Local control | 避障、速度控制、近场通过 | controller、collision avoidance |
| Recovery | 卡死、失锁、绕行、重试 | recovery behavior、fallback mode |

## 关键模块

### 1. 状态估计

- 状态估计负责把 `IMU、编码器、相机、LiDAR` 融合成可用位姿。
- 这一层的好坏会直接影响 `漂移、重定位时间、protective stop 频率`。
- 对户外、越野和四足来说，状态估计往往比全局规划更先成为瓶颈。

### 2. 建图

- 地图至少分三类：`几何地图`、`语义地图`、`业务地图`。
- 真正落地时，业务系统更关心的是 `库位、工位、禁行区、充电点、电梯/门禁节点`。
- 如果地图更新机制不稳定，现场维护成本会快速上升。

### 3. 定位

- localization 的目标不是“理论最优”，而是场地变化后还能快速恢复。
- 真实 deployment 里最关键的指标包括：
  - 重定位时间
  - 遮挡/反光后恢复率
  - 地图更新后的兼容性

### 4. 规划与局部控制

- 全局规划负责路线，局部控制负责近场通过和动态障碍应对。
- 很多导航事故不是 global planner 算不出路，而是 local controller 在人机共处场景里抖动、停滞或过度保守。

### 5. 恢复策略

- 恢复不是补丁，而是导航系统的标准组成部分。
- 包括 `原地等待、局部重规划、倒退、请求接管、重新建图、切换保守模式`。
- 如果没有 recovery，导航成熟度就很难真正过 M3。

## 成熟度判断

- `标准室内导航`：M5
- `仓储/工厂复杂路线`：M4
- `动态人流与门店`：M3-M4
- `与双臂操作耦合导航`：M2-M3
- `户外越野与复杂地形`：M2-M3

## 对长城最重要的判断

- 车厂场景里，导航栈不能只看到达率，还要看：
  - 与 [[10_Wiki/17_Systems/03_Runtime_Integration/机器人工业软件集成层 MES、WMS、SCADA、PLC｜系统]] 的任务回写
  - 与 [[10_Wiki/17_Systems/04_RobotOps_Orchestration/多机器人与设施级编排 Multi-Robot Orchestration｜系统]] 的交通协调
  - 与 [[10_Wiki/17_Systems/03_Runtime_Integration/机器人实时控制与边缘推理 Runtime｜系统]] 的时延与安全边界
- 在可复用工具栈上，[[10_Wiki/16_Software/06_Developer_Tools_SDKs/Nav2｜软件]] 是最值得固定成 indoor navigation baseline 的开源 SDK。
- 如果视觉导航和边缘推理占比高，[[10_Wiki/16_Software/06_Developer_Tools_SDKs/Isaac ROS｜软件]] 应进入加速 benchmark 池。

## 相关页面

- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人感知栈：3D视觉、LiDAR、tactile、IMU｜系统]]
- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人操作软件栈 Grasping Manipulation｜系统]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/多机器人与设施级编排 Multi-Robot Orchestration｜系统]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]
- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/Nav2｜软件]]
- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/Isaac ROS｜软件]]

## 主要来源

- [Nav2 documentation](https://docs.nav2.org/)
- [SLAM Toolbox docs](https://docs.ros.org/en/ros2_packages/humble/api/slam_toolbox/index.html)
- [robot_localization docs](https://docs.ros.org/en/noetic/api/robot_localization/html/index.html)
- [Isaac ROS visual SLAM](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_visual_slam/index.html)

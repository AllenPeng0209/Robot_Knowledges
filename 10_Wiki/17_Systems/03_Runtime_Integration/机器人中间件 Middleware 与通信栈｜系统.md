---
type: system
status: active
tags: [system, robotics, middleware, ros2, dds, zenoh, micro-ros, open-rmf]
updated: 2026-04-14
summary: 机器人中间件不是单一产品，而是由 ROS 2 接口层、DDS/Zenoh 传输层、micro-ROS 嵌入式层和 Open-RMF 多机器人编排层共同构成的通信与系统集成栈。
---

# 机器人中间件 Middleware 与通信栈｜系统

## 这页回答什么

机器人真正的 middleware stack 到底由哪些层组成，为什么 `ROS 2 != 全部中间件`，以及 DDS、Zenoh、micro-ROS、Open-RMF 分别解决什么问题。

## 核心结论

- 机器人中间件不是单层，而是至少四层：
  - `应用接口层`：[[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
  - `传输层`：DDS / Zenoh
  - `嵌入式层`：micro-ROS
  - `多机器人与设施编排层`：Open-RMF
- 真正的系统能力，不在“用了 ROS 2”这句空话，而在于你怎么选 RMW、怎么连 MCU、怎么做多机器人编排。

## 分层结构

| 层级 | 代表 | 解决的问题 | 典型场景 |
| --- | --- | --- | --- |
| 应用接口层 | [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]] | 节点、topic、service、action、工具链 | 机器人主系统开发 |
| 传输与发现层 | DDS / Zenoh | discovery、serialization、transport | 单站点、跨主机、跨网络 |
| MCU/RTOS 层 | micro-ROS | 把 ROS 2 概念带到 MCU | 电机板、传感器板、安全控制板 |
| 多机器人编排层 | Open-RMF | task queue、conflict-free scheduling、fleet adapters | 医院、园区、楼宇、多品牌 fleet |

## ROS 2 在这层里的真实定位

- 官方文档明确指出，ROS 2 支持多个 middleware implementation，并且并不是 `one size fits all`。
- ROS 2 最重要的价值在于接口、生态和开发者工具，而不是替代所有传输与编排问题。
- 所以更准确的理解应该是：`ROS 2 是应用接口骨架，不是整套中间件世界的终点。`

## DDS 层该怎么理解

### 价值

- DDS 长期是 ROS 2 的默认基础传输层。
- 适合局域网、工业网络和对可靠性/发现机制较敏感的系统。

### 现实问题

- 不同 DDS vendor 并不总能无缝互通。
- ROS 2 官方文档直接提醒，跨 vendor 通信并不保证全部场景都兼容，分布式系统最好统一 ROS version 和 RMW implementation。
- 如果 workspace 里存在多个 RMW implementation，Fast DDS 在可用时会被默认选中。

### 我当前判断

- 工程上最实际的做法通常不是“全部都能混插”，而是尽早统一 RMW。

## Zenoh 为什么值得单独看

- ROS 2 官方已经把 Zenoh 列为 ROS 2 ecosystem 扩展出的其他 middleware architecture。
- Zenoh 官方把自己定义成 `distributed service to define, manage and operate on key/value spaces`，同时具有 publisher / subscriber / queryable / storage 这些抽象。
- 这使它在跨网络、边云协同、分布式数据路径上很有吸引力。

### 我的判断

- Zenoh 最值得跟踪的，不是“会不会替代全部 DDS”，而是它是否会在 WAN、cloud-edge、机器人到云的数据路径上变成更强的一层。

## micro-ROS 的位置

- micro-ROS 把 ROS 2 的 nodes、pub/sub、client/service、lifecycle 等核心概念带到 MCU。
- 官方明确说它基于标准 ROS 2 client support library，并通过 DDS-XRCE 针对 microcontrollers 优化。
- 这意味着整机系统里，MCU 和 Linux 主机之间不必完全割裂。

### 这层为什么重要

- 真正量产机器人里，很多关键组件根本不跑 Linux，而跑 FreeRTOS、Zephyr、NuttX 等 RTOS。
- 如果没有 micro-ROS 这一层，主机系统和板级控制会更割裂。

## Open-RMF 的位置

- OpenRMF 官方明确说 core packages 提供 `task queuing、conflict-free resource scheduling、robot fleet adapters` 等集中式功能。
- 它建立在 ROS 2 之上，但官方也明确说 direct use of ROS 2 is not required to use Open-RMF。
- 这说明它不是简单 ROS 包，而是更靠上的 `multi-fleet orchestration layer`。

## 怎么选

### 厂内单机或单 fleet

- ROS 2 + 一个统一 RMW 往往够用。

### 多主机、跨网络、边云协同

- 需要认真评估 DDS 与 Zenoh 的边界。

### 电机/传感/安全板卡

- 需要 micro-ROS 或等价嵌入式桥接层。

### 多品牌机器人、门禁、电梯、楼宇协同

- 需要 Open-RMF 这类更高层编排框架。

## 对长城的意义

- 长城如果后面要同时做车厂内 deployment 和对外商业项目，中间件选型不能只靠研发习惯。
- 至少要把四个问题提前定清楚：
  - 主系统统一什么 RMW
  - MCU 和主机怎么打通
  - 边云数据路径走什么协议
  - 多机器人编排是否押 Open-RMF 兼容

## 相关页面

- [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/Gazebo Sim｜软件]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人 Robot Ops 与 Observability 玩家调查｜专题]]

## 主要来源

- [Different ROS 2 middleware vendors](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Different-Middleware-Vendors.html)
- [Features and Architecture | micro-ROS](https://micro.ros.org/docs/overview/features/)
- [Zenoh Abstractions](https://zenoh.io/docs/manual/abstractions/)
- [OpenRMF](https://openrmf.readthedocs.io/en/latest/)

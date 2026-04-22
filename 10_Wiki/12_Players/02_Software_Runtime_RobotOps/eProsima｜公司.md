---
type: company
status: active
name_cn: eProsima
name_en: eProsima
category: middleware
country: ES
sector_focus: [dds, fast-dds, micro-xrce-dds, integration-service, middleware]
listed: false
tickers: []
aliases: [Fast DDS, Micro XRCE-DDS]
tags: [company, robotics, middleware, dds, ros2]
importance: medium
updated: 2026-04-14
summary: eProsima 是机器人中间件层的重要公司样本，核心资产是 Fast DDS、Micro XRCE-DDS 和 Integration Service，实际影响力来自 ROS 2 默认 RMW 与嵌入式 DDS 桥接。
---

# eProsima｜公司

## 公司定位

- eProsima 是 `middleware company`。
- 它最重要的产品不是机器人本体，而是 `Fast DDS、Micro XRCE-DDS、Integration Service`。

## 为什么重要

- eProsima 文档首页直接写明，公司专注于高性能 distributed systems 的 middleware 和 tools。
- Fast DDS 官方文档明确写到，它在 ROS 2 LTS 和多数非 LTS 版本里是默认 middleware。
- 这意味着 eProsima 在机器人软件生态里虽不显眼，但实际影响非常深。

## 核心产品

### 1. Fast DDS

- DDS C++ implementation。
- 提供 data-centric pub/sub。
- 强项在 predictable、scalable、resource efficient。

### 2. Micro XRCE-DDS

- 让 resource-constrained devices 进入 DDS 网络。
- 对 MCU、传感器板、安全板非常关键。

### 3. Integration Service

- 用于跨协议、跨系统通信整合。
- 能把 ROS 2、DDS 等异构系统桥到一起。

## 优势

- 深嵌 ROS 2 生态。
- 横跨 Linux 主机、DDS、MCU、集成服务。
- 是实际工程里“没人注意但离不开”的基础设施公司。

## 短板

- 更偏底层，不直接拥有上层应用入口。
- 对非中间件工程师来说感知度低。

## 对长城的意义

- 长城如果后面自建标准软件栈，eProsima 路线必须理解，不然 ROS 2 和 MCU 的边界会模糊。
- 它更适合放在 `通信底座 benchmark`，而不是业务平台 benchmark。

## 相关页面

- [[10_Wiki/11_Maps/机器人软件生态玩家地图｜地图]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人软件生态与大脑小脑玩家调查｜专题]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人中间件 Middleware 与通信栈｜系统]]
- [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/ZettaScale｜公司]]

## 主要来源

- [eProsima documentation index](https://docs.eprosima.com/)
- [Fast DDS](https://fast-dds.docs.eprosima.com/)
- [ROS 2 using Fast DDS middleware](https://fast-dds.docs.eprosima.com/en/2.10.x/fastdds/ros2/ros2.html)
- [Micro XRCE-DDS](https://micro-xrce-dds.docs.eprosima.com/)

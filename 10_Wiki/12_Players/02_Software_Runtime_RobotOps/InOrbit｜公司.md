---
type: company
status: active
name_cn: InOrbit
name_en: InOrbit
category: robot-ops-platform
country: US
sector_focus: [robot-ops, orchestration, fleet-management, warehouse-automation, analytics]
listed: false
tickers: []
aliases: [InOrbit Control, InOrbit Connect, RobOps Copilot, IOWA, Space Intelligence]
tags: [company, robotics, robops, orchestration, fleet-management]
importance: high
updated: 2026-04-11
summary: InOrbit 是 robot ops 赛道里最偏 orchestration 和 enterprise operations 的平台公司之一，核心价值在把机器人、IoT、业务系统和空间数据接成 software-defined operations。
---

# InOrbit｜公司

## 一句话判断

- InOrbit 是 `RobOps / orchestration / fleet operations` 赛道里最偏 enterprise operations 的平台之一。
- 它不只是监控机器人，而是想把机器人、业务系统和空间本身一起编排。

## 公司定位

- InOrbit 官方最新定位是 `AI-powered robot orchestration platform`，并提出 `Space Intelligence` 这一上层叙事。
- 从产品边界看，它比 [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]] 更偏 `orchestration / warehouse and facility operations`，比 [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Foxglove｜公司]] 更偏 `现场运营与业务联动`。
- 它试图从 “管机器人” 走到 “管机器人所在空间里的业务执行”。

## 为什么重要

- 机器人规模化以后，客户最关心的不是单机状态，而是 `这个空间里的任务有没有被完成`。
- InOrbit 的价值在于把 `missions、alerts、teleop、integrations、warehouse workflows、cross-vendor operations` 往同一个控制面收敛。
- 对长城这种未来可能同时面对工厂、仓储、园区和外部客户场景的团队，这条路线很有参考价值。

## 产品与能力

### 1. RobOps 控制面

- 通过 agent 接入机器人，统一查看 fleet-level analytics 和单机诊断。
- 官方 FAQ 明确支持 `monitor、control、remote interventions`。

### 2. Orchestration 与 missions

- `Missions` 支持定义、执行和分析 repeatable robot behaviors。
- 官方明确提到可与 `WMS / ERP / WES` 结合，做 pallet move、picking、warehouse tasks 等。

### 3. Space Intelligence

- 最新主站把平台上提到 `space intelligence`，强调 robot、IoT、non-robotic equipment 与业务系统的同步。
- 这比传统 fleet management 更接近 `warehouse OS / facility OS` 的方向。

### 4. Ecosystem 与多品牌互联

- `InOrbit Connect` 和 `Robot Directory` 体现了它很重视多品牌接入。
- `Robot Space` 则是产品展示与多厂商共存的物理样板场。

## 商业化与部署证据

### 平台与产品信号

- InOrbit FAQ 明确自称为 `AI-powered, cloud-based robot management service`，强调支持从 early-stage startup 到 large fleet。
- 官方写明其机器人接入方式是轻 agent + bi-directional connection，并支持多种 teleoperation 和命令执行机制。

### 运营能力信号

- `RobOps Copilot` 说明 InOrbit 正在把 AI 引入 robot operations 分析与 incident exploration。
- `IOWA` 则显示它在垂直场景上已经开始将 warehouse automation 作为独立解决方案来卖。
- `Total Support` 和 Robot Operations Center 叙事，说明它不只卖 SaaS，还试图卖经验和运营方法。

### 关键判断

- InOrbit 更像是 `enterprise robot operations platform`，而不是纯粹的开发者工具。
- 它的长期方向，是把机器人接进业务执行系统，而不仅仅是做远程 dashboard。

## 对长城 / 车厂的启发

- 对长城最值得学的是：
  - `mission` 应该成为产品化单元，而不是临时脚本。
  - fleet data 要和 `WMS / ERP / MES / 工单系统` 连起来。
  - robot ops 平台最终要回答的是业务执行，而不只是设备在线。
- 如果长城后面做 `厂内物流、园区配送、仓储机器人、设施机器人`，InOrbit 这条路线很值得重点 benchmark。

## 关键风险与待验证

- `Space Intelligence` 是否会把产品边界拉得过宽，从而削弱某些具体垂直场景的深度。
- 在 warehouse/facility 这类强集成场景里，InOrbit 与 SI、WES、WMS、robot OEM 的边界会不会持续冲突。
- 与 [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]] 相比，它在 teleop 和现场支持体验上的相对优势仍需持续验证。

## 相关页面

- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人 Robot Ops 与 Observability 玩家调查｜专题]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Foxglove｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Viam｜公司]]
- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/01_Warehouse_Fulfillment/仓储拣选与箱体处理 Warehouse Manipulation｜场景]]

## 主要来源

- [InOrbit homepage](https://www.inorbit.ai/)
- [InOrbit FAQ](https://www.inorbit.ai/faq)
- [InOrbit Operations](https://www.inorbit.ai/operations)
- [Mission InOrbit webinar](https://www.inorbit.ai/webinar/missions)
- [InOrbit RobOps Copilot](https://www.inorbit.ai/robopscopilot)
- [InOrbit Warehouse Automation](https://www.inorbit.ai/warehouseautomation)
- [Introducing Total Support](https://www.inorbit.ai/blog/introducing-total-support)
- [InOrbit Connect](https://connect.inorbit.ai/join)
- [InOrbit Robot Space press release](https://www.inorbit.ai/press/inorbitrobotspace)

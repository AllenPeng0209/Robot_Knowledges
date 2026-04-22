---
type: scenario
status: active
domain: robotics
sector_focus: [logistics, port, yard-automation, autonomous-vehicles]
buyer: [terminal-operator, port-operator, logistics-operator]
robot_form: [terminal-tractor, yard-automation-system, autonomous-yard-vehicle]
maturity: scaling-in-high-control-sites
importance: high
tags: [scenario, robotics, port, yard, autonomy]
updated: 2026-04-16
summary: 港口与码头场站是典型的车-机器人协同场景，核心不是 humanoid，而是 terminal tractor、yard orchestration、fleet safety 和 24/7 重资产场站自动化。
sector: logistics-retail-facility
subsector: port-yard
task_primitives: [towing, transport, dispatch, queuing, handoff]
environment: [industrial-outdoor, controlled-yard, heavy-traffic]
budget_owner: [terminal-operator, port-ops, logistics-automation]
deployment_maturity: [autonomous-terminal-tractor-m3-m4]
roi_driver: [throughput, labor-savings, safety, asset-utilization]
data_flywheel_strength: high
safety_complexity: high
related_players: [embotech, terberg, apm-terminals]
---

# 港口与码头场站 Port Yard Robotics｜场景

## 场景定义

机器人和 autonomous vehicles 在港口、集装箱码头和大型 yard 场站中执行 terminal tractor 牵引、箱区转运、任务调度、排队协同和场站自动化。

## 为什么有需求

- 港口是 24/7 重资产、高 throughput 场景。
- yard 任务重复、路径受控、调度集中，非常适合低速 autonomy。
- 与城市道路不同，港口是更可控的“工业 outdoor autonomy”。
- 这类场景对车厂特别重要，因为它本质上是 `低速特种车辆 + site orchestration`。

## 机器人做什么

- 牵引拖车和集装箱相关设备。
- 在堆场、岸桥、闸口之间执行固定和半固定路线运输。
- 执行调度、排队、等待、交接和 priority routing。
- 与 TOS、yard system 和人工设备协同。

## 适合什么机器人形态

- `autonomous terminal tractor`：核心形态。
- `yard orchestration software`：没有编排层，单车价值有限。
- `inspection robot / quadruped`：可作为场站巡检补充，但不是主生产任务。

## 典型任务流与替代动作

- 典型任务流通常是 `任务生成 -> 车辆调度 -> 接驳/牵引 -> 场站运行 -> 到点交接 -> 返回下一单`。
- 最先替代的是高重复、可规则化的 yard towing。
- 场站真正值钱的是 `throughput、设备利用率和安全`，而不是机器人形式本身。

## 数据需求

- Yard 地图、箱位、任务优先级和调度规则。
- 车辆状态、等待时间、near miss 和 bottleneck 数据。
- 与 TOS、gate system、equipment allocation 的接口数据。

## 落地门槛

- 场站安全和 mixed traffic。
- 需要与现有 terminal software、设备和流程深度集成。
- 大客户对 uptime、事故率和长期维护要求极高。

## 买方、预算与 ROI

- 真实买方通常是 `terminal operator`、`port operator`、`yard automation team`。
- 预算来源是 `吞吐提升`、`人工短缺`、`设备利用率提升` 和 `安全改善`。
- 关键 KPI 包括 `moves per hour`、`tractor utilization`、`事故与 near miss`、`等待时间`、`整体 turnaround`。

## 市场规模与成熟度判断

- 该场景不是概念验证阶段，而是已经进入 serious industrial deployment。
- 但它也不是“标准化消费品”市场，更像大型项目制与平台化并存的 `M3-M4` 场景。
- 对车厂而言，这条线比 humanoid 更接近既有工程体系。

## 标杆案例与产业判断

- Embotech + Terberg + APM Terminals 说明 autonomous terminal tractor 已经进入世界级自动化码头。
- 这类场景验证的是 `车辆 autonomy + industrial safety + site integration`，而非通用操作。
- 对长城这类车厂，港口场站是最值得长期研究的 B2B robotized vehicle 赛道之一。

## 机会判断

这是 A 级场景。不是热度最高，但非常硬核，且高度匹配车厂迁移能力。

## 相关页面

- [[10_Wiki/13_Sectors/车-机器人协同 Vehicle-Robot System｜赛道]]
- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/05_Airport_Ground_Handling/机场地服与行李处理 Airport Ground Operations｜场景]]
- [[10_Wiki/13_Sectors/建筑、矿业与基础设施机器人 Construction Mining Infrastructure Robotics｜赛道]]
- [[20_Research/21_Theses/越野机器人与车厂机器人关键赛道｜专题]]

## 主要来源

- [Embotech Autonomous Terminal Tractor Solution](https://www.embotech.com/ats)
- [Terberg and Embotech expand automated terminal tractor fleet in Rotterdam](https://www.terbergspecialvehicles.com/en/news/apm-terminals-maasvlakte-ii-embotech-and-terberg-expand-automated-terminal-tractor-fleet-in-rotterdam/)
- [Embotech and APM Terminals / Terberg press release](https://www.embotech.com/wp-content/uploads/2307_PR_Embotech_ANG_Terberg_EN_final.pdf)

---
type: scenario
status: active
domain: robotics
sector_focus: [mining, off-road-autonomy, industrial-robotics]
buyer: [mining-operator, heavy-industry, contractor]
robot_form: [autonomous-haul-truck, off-road-vehicle, quadruped, inspection-robot]
maturity: autonomous-haulage-established-field-robotics-expanding
importance: high
tags: [scenario, robotics, mining, autonomy, off-road]
updated: 2026-04-16
summary: 矿山无人运输与矿区巡检是最典型的 off-road industrial autonomy 场景之一，核心不是人形，而是 haulage autonomy、极端环境可靠性、remote ops 和矿区安全。
sector: energy-field-inspection
subsector: mining-field-operations
task_primitives: [haulage, transport, patrol, inspection, remote-operations]
environment: [industrial-outdoor, rugged, hazardous, remote]
budget_owner: [mine-operations, autonomous-operations, safety, maintenance]
deployment_maturity: [haulage-autonomy-m4-m5, field-robotics-m2-m3]
roi_driver: [safety, utilization, labor-savings, uptime]
data_flywheel_strength: high
safety_complexity: high
related_players: [caterpillar, komatsu, anybotics]
---

# 矿山无人运输与矿区巡检 Mining Field Robotics｜场景

## 场景定义

机器人和 autonomous vehicles 在露天矿、矿区道路、采场和矿山设施中执行 haul truck 无人运输、矿区巡检、危险区域侦察和 remote operations。

## 为什么有需求

- 矿山是极端缺人、高风险、高价值的 off-road 场景。
- 运输路线相对固定但环境恶劣，非常适合重型 autonomy。
- 这里的成熟度往往比很多 humanoid 场景高得多。
- 对车厂来说，它验证的是 `越野底盘、极端环境可靠性、低速重载 autonomy、远程运维`。

## 机器人做什么

- 无人 haul truck 执行矿区运输。
- 轻型 off-road vehicle 执行巡查、补给和人员替代出勤。
- 四足或轮式机器人进入危险区域读表、巡检和侦察。
- 远程操作中心进行任务监控和异常接管。

## 适合什么机器人形态

- `autonomous haul truck`：主生产形态。
- `off-road utility vehicle`：轻型辅助任务。
- `四足/巡检机器人`：进入人不适合频繁到达的设施区域。
- `无人机`：高处和大范围巡查补充。

## 典型任务流与替代动作

- 典型任务流通常是 `任务指派 -> 路径执行 -> 装卸点协同 -> 返回循环 -> 异常告警/接管`。
- 最成熟的是 `haulage autonomy`。
- 下一层是 `矿区 inspection + remote operations`。
- 长期再向 `maintenance assistance` 扩展。

## 数据需求

- 路线地图、坡度、装卸点、天气和路况数据。
- 车辆状态、轮胎/动力系统健康、停机和 near miss 数据。
- 安全事件、人工接管和任务效率数据。

## 落地门槛

- 极端温度、粉尘、坡道、重载、安全停机和通信覆盖。
- 与既有矿山调度、设备和安全系统集成。
- 远程运维能力和现场服务网络缺一不可。

## 买方、预算与 ROI

- 真实买方通常是 `mine operator`、`autonomous haulage team`、`安全与运维体系`。
- 预算来源是 `安全提升`、`劳动力短缺`、`设备利用率提升`、`减少停机`。
- 关键 KPI 包括 `tons moved`、`utilization`、`safety incidents`、`downtime`、`autonomous operating hours`。

## 市场规模与成熟度判断

- `autonomous haulage` 是当前重型 off-road autonomy 里最成熟的场景之一，可看作 `M4-M5`。
- `矿区巡检机器人` 和更灵活的 off-road robot stack 仍大致在 `M2-M3`。
- 这说明矿山不是未来叙事，而是现实产业 benchmark。

## 标杆案例与产业判断

- Caterpillar 和 Komatsu 的 autonomous haulage 是这条赛道最硬的产业样本。
- 未来的增量空间不只是更大的矿卡，而是把 `haulage + inspection + remote ops + field robotics` 打通。
- 对车厂来说，矿山是“越野机器人 serious market”的最高含金量之一。

## 机会判断

这是 A 级场景。它和普通巡检不同，更接近重型车辆平台业务，对车厂尤其值得长期跟踪。

## 相关页面

- [[10_Wiki/13_Sectors/车-机器人协同 Vehicle-Robot System｜赛道]]
- [[10_Wiki/13_Sectors/建筑、矿业与基础设施机器人 Construction Mining Infrastructure Robotics｜赛道]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/01_Industrial_Inspection/工业巡检与危险环境维护 Industrial Inspection｜场景]]
- [[20_Research/21_Theses/越野机器人与车厂机器人关键赛道｜专题]]

## 主要来源

- [Caterpillar Command for hauling](https://www.cat.com/en_US/products/new/technology/autonomy/command/command-for-hauling.html)
- [Komatsu Autonomous Haulage System](https://www.komatsu.com/en/products/automation/autonomous-haulage-system/)
- [Komatsu AHS reaches major milestone](https://www.komatsu.jp/en/newsroom/2024/20240624)

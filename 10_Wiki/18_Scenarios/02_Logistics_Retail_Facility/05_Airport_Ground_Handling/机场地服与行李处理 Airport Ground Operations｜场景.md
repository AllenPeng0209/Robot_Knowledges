---
type: scenario
status: active
domain: robotics
sector_focus: [logistics, airport-operations, autonomous-vehicles]
buyer: [airport-operator, ground-handler, airline]
robot_form: [autonomous-tractor, baggage-transport-robot, airside-vehicle]
maturity: pilot-to-early-operations
importance: high
tags: [scenario, robotics, airport, ground-handling]
updated: 2026-04-16
summary: 机场地服与行李处理是被低估的高价值场景，核心不是“机场导览机器人”，而是 airside 受控环境下的 baggage、dolly、tractor 和 turnaround logistics 自动化。
sector: logistics-retail-facility
subsector: airport-ground-handling
task_primitives: [transport, towing, routing, handoff, yard-orchestration]
environment: [airport-airside, safety-critical, mixed-traffic]
budget_owner: [airport-ops, ground-handler, airline-ops]
deployment_maturity: [airside-autonomy-m2-m3]
roi_driver: [turnaround-time, labor-savings, safety, utilization]
data_flywheel_strength: high
safety_complexity: high
related_players: [aurrigo, dnata, swissport]
---

# 机场地服与行李处理 Airport Ground Operations｜场景

## 场景定义

机器人和 autonomous vehicles 在机场 airside 与 landside 环境中执行行李转运、dolly movement、车辆牵引、站坪物流和航班周转相关的地面服务任务。

## 为什么有需求

- 机场对 `准点率、周转时间、安全和 staffing` 极其敏感。
- 地服任务重复、时间窗刚性强、路径受控，适合自动化。
- 空侧环境比城市开放道路更可控，但安全约束更严，因此是 autonomy 的独特窗口。
- 这不是“公共服务机器人”，而是 `high-SLA logistics robot` 场景。

## 机器人做什么

- 行李车与 dollies 的牵引和转运。
- 航站楼与机坪之间的物资/行李流转。
- 站坪上固定路线的 autonomous towing。
- 地服调度、排队、等待和任务编排。
- 后续可扩展到 cargo handling、equipment repositioning 和 airside orchestration。

## 适合什么机器人形态

- `autonomous ground vehicle`：当前主形态，尤其是 baggage tractor / dolly tug。
- `yard orchestration software + vehicle`：不是单车智能，而是 fleet 调度。
- `AMR/移动操作`：适合 terminal 内部配送或后场物流，但空侧主任务仍是车类机器人。
- `人形机器人`：短期不是主形态。

## 典型任务流与替代动作

- 典型任务流通常是 `接收航班任务 -> 车辆调度 -> 到指定位置挂接/取放 -> 按安全路线运行 -> 交接 -> 返回待命或下一单`。
- 最容易先替代的是固定路线、低速、规则明确的地面转运。
- 高价值来自 `减少 turnaround 延误、提升设备利用率、降低人力短缺冲击`。
- 未来真正的壁垒在 `vehicle autonomy + airport ops orchestration + safety case`。

## 数据需求

- 机场地图、禁行区、站坪规则、任务优先级和交通规则。
- 航班周转计划、车辆状态、位置信息和等待时间。
- mixed traffic 事件、near miss、安全日志和任务完成率。
- 与 ground handling IT、flight ops 和 resource planning 系统的接口数据。

## 落地门槛

- 机场运营安全是最高门槛之一。
- 需要与既有地服流程、调度系统、人工司机和 ramp control 协同。
- mixed traffic、天气、夜间、临时管制和航班波峰会带来复杂异常。
- 技术可行只是门槛的一半，另一半是 `airport safety approval + operational trust`。

## 买方、预算与 ROI

- 真实买方通常是 `airport operator`、`ground handler`、`airline ops`。
- 预算来源是 `turnaround efficiency`、`人力短缺`、`设备利用率`、`安全和保险压力`。
- 关键 KPI 包括 `on-time turnaround`、`任务完成率`、`人工接管率`、`near-miss incidents`、`vehicle utilization`。
- 这是少数物流自动化里天然带有强编排和强调度属性的场景。

## 市场规模与成熟度判断

- 该场景仍处于 `pilot -> early operations` 阶段，不宜夸大成熟度。
- 但与很多纯展示型场景不同，这里已经出现真实机场和地服集团级公开试点。
- 因此更合理的判断是 `M2-M3`：方向已被验证，规模渗透仍早。

## 标杆案例与产业判断

- Schiphol 与 Aurrigo 的合作说明，机场正在把 autonomy 当作真实 ops 议题而不是展会展示。
- dnata 把 autonomous vehicles 用到实际机场操作里，说明 global ground handler 已开始认真评估。
- Swissport 与 Aurrigo 的全球试点进一步证明，未来竞争不只是单车，而是 `fleet + ops integration`。
- 这条线与车厂能力有天然相似性：车辆平台、低速 autonomy、安全认证、运维网络。

## 机会判断

这是 A- 级场景。短期不如工厂和仓储好复制，但 buyer 质量高、SLA 强、长期价值大。对于长城这样的车厂视角，它尤其值得持续盯。

## 相关页面

- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/01_Warehouse_Fulfillment/仓储拣选与箱体处理 Warehouse Manipulation｜场景]]
- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[20_Research/21_Theses/机器人应用场景缺口与下一批新增清单｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [Schiphol and Aurrigo aviation solutions](https://www.schiphol.nl/en/aviation-solutions/aurrigo/)
- [dnata rolls out autonomous vehicles in airport operations](https://www.dnata.com/media-centre/dnata-rolls-out-autonomous-vehicles-in-airport-operations/)
- [Swissport and Aurrigo Zurich pilot](https://www.swissport.com/en/news/press-release/2025/swissport-and-aurrigo-launch-first-global-pilot-of-autonomous-ground-handling-solutions-at-zurich-airport)

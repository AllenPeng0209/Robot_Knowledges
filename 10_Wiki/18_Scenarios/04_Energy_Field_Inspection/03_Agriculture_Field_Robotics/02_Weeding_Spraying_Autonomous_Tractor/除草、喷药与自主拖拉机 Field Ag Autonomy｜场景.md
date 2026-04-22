---
type: scenario
status: active
domain: robotics
sector_focus: [agriculture, autonomy, precision-spraying, weeding]
buyer: [grower, dealer, agri-service, fleet-owner]
robot_form: [autonomous-sprayer, targeted-vision-sprayer, autonomy-ready-tractor]
maturity: commercializing
importance: high
tags: [scenario, robotics, agriculture, autonomy, spraying]
updated: 2026-04-16
summary: 农业里的除草、喷药与自主拖拉机是最成熟的一条 autonomy 子线，核心逻辑是把视觉识别、精准喷洒、夜间作业、远程监控和 dealer support 绑成持续可交付系统，而不是单台无人机式产品。
sector: energy-field-inspection
subsector: field-ag-autonomy
task_primitives: [weed-detection, spot-spray, tillage, route-following, remote-supervision]
environment: [row-crop, orchard, field, outdoor]
budget_owner: [grower, farm-operations, agri-service, dealer]
deployment_maturity: [targeted-spraying-m4-m5, tillage-autonomy-m3-m4]
roi_driver: [chemical-savings, labor-optimization, longer-operating-window, coverage]
data_flywheel_strength: high
safety_complexity: high
related_players: [john-deere, guss-automation, carbon-robotics]
---

# 除草、喷药与自主拖拉机 Field Ag Autonomy｜场景

## 场景定义

机器人和 autonomy-ready 农机在田间执行 `杂草识别`、`精准喷药`、`自主耕整地`、`夜间连续作业` 和 `多车远程监控`。

## 为什么这是农业自动化主线

- ROI 最清楚：节省化学投入、减少暴露、拉长作业窗口、提升覆盖面积。
- 任务标准化程度高于采摘，且更容易和现有农机、渠道和 dealer network 结合。
- 这条线已经不是科研玩具，而是 `OEM + software + dealer service` 的 serious commercial system。

## 机器人/农机做什么

- 基于视觉、ML 和喷头控制只对杂草喷药。
- 在果园/葡萄园里远程监管多台 autonomous sprayer。
- 在耕整地场景执行 autonomy-ready tractor + tillage tool 联合作业。
- 将作业数据、weed pressure、as-applied maps 和 field insights 回传到运营中心。

## 标杆路线

### 1. 精准喷洒 / targeted spraying

- John Deere See & Spray 用 camera vision + ML 区分作物与杂草，并只喷需要的区域。
- 它的价值已经不只是节省药剂，而是把每一趟作业变成 `数据采集 + field insights`。

### 2. 自主果园喷洒

- Deere + GUSS 代表高价值作物里的 autonomous sprayer 路线。
- 单个操作员远程监控多台 sprayer，本质上已经是农业版 robot ops。

### 3. 自主拖拉机与 tillage autonomy

- John Deere autonomy precision upgrade 把 16 cameras、360° perception 和现有精细农业工具链接到 tractor 上。
- 这里真正卖的是 `延长工作时间 + 释放人工`，不是无人驾驶叙事本身。

## 买方、预算与 KPI

- 主要买方是 `大型种植者`、`农业服务商`、`经销商体系`。
- 关键预算来自 `化学品成本`、`人工/司机短缺`、`作业窗口紧张` 和 `设备利用率`。
- 核心 KPI 是 `药剂节省`、`亩均覆盖效率`、`单人监管台数`、`夜间连续运行`、`安全停机率`。

## 市场规模与成熟度判断

- `targeted spraying` 和 `autonomous orchard sprayer` 已经接近 `M4-M5`。
- `autonomous tillage` 在大型 OEM 路线上进入 `M3-M4`。
- 因此这条线是农业里最值得认真 benchmark 的 autonomy 系统，而不是边缘题材。

## 为什么对车厂有启示

- 它本质上是 `低速 autonomy + rugged compute + telematics + fleet supervision + dealer support`。
- 这和矿山、港口、工地、户外运维的系统逻辑高度相似。
- 车厂如果要学农业，不该只看作物识别模型，而要看 `OEM 平台如何把 autonomy 变成长期运营产品`。

## 关键门槛

- 农时窗口短，对 uptime 和 support 响应要求高。
- 户外粉尘、振动、日夜切换对感知与喷洒控制要求高。
- 安全责任链复杂，远程监管不能等于无人负责。
- dealer 与售后体系往往比模型本身更决定扩张速度。

## 相关页面

- [[10_Wiki/13_Sectors/农业机器人 Agricultural Robotics｜赛道]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/农业精准作业 Agriculture Robotics｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/01_Orchard_Vineyard_Logistics/果园与葡萄园运输 Orchard Vineyard Logistics｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/03_Harvest_Assist_Harvesting/采收辅助与采摘机器人 Harvest Assist Harvesting Robotics｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/05_Mining_Field_Operations/矿山无人运输与矿区巡检 Mining Field Robotics｜场景]]

## 主要来源

- [John Deere and GUSS Automation Unveil Electric Option and Smart Apply Upgrade](https://www.deere.com/en/news/all-news/deere-guss-operation-unveil-electric-option/)
- [John Deere See & Spray Gen 2](https://deere.com/en/sprayers/see-spray/)
- [John Deere Next Generation Perception System](https://deere.com/en/news/all-news/next-generation-perception-system)
- [John Deere Autonomy](https://www.deere.com/en/electronics/autonomy/)
- [Autonomous Tractor](https://www.deere.com/en/autonomous/)

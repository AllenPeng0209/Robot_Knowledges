---
type: scenario
status: active
domain: robotics
sector_focus: [agriculture, orchard, vineyard, outdoor-logistics]
buyer: [grower, vineyard-operator, nursery-operator, agri-service]
robot_form: [autonomous-field-cart, tow-platform, collaborative-outdoor-robot]
maturity: specialized-deployment
importance: medium
tags: [scenario, robotics, agriculture, orchard, vineyard]
updated: 2026-04-16
summary: 果园与葡萄园运输是农业机器人里最接近“低速 outdoor AMR”的子场景，价值不在复杂抓取，而在 harvest assist、拖运、点对点运输和轻量附件扩展，ROI 通常比采摘更清晰。
sector: energy-field-inspection
subsector: orchard-vineyard-logistics
task_primitives: [follow, haul, tow, shuttle, scouting]
environment: [orchard, vineyard, nursery, uneven-outdoor]
budget_owner: [grower, operations, agri-service]
deployment_maturity: [m3-m4]
roi_driver: [labor-savings, walking-reduction, shift-productivity, fast-deployment]
data_flywheel_strength: medium
safety_complexity: medium
related_players: [burro]
---

# 果园与葡萄园运输 Orchard Vineyard Logistics｜场景

## 场景定义

机器人在果园、葡萄园、苗圃和高价值作物基地执行 `跟随运输`、`拖运采收箱`、`点对点 shuttle`、`巡田` 和 `轻附件作业`。

## 为什么先看这个子场景

- 这是农业里最容易先成立的 `people-following / teach-and-repeat / row navigation` 场景。
- 它不要求高难度 dexterity，因此更容易先把 autonomy、fleet 和 service network 做起来。
- 很多农业创业公司最后先跑通的，不是采摘，而是 `减少走路、搬运和拖运时间`。

## 机器人做什么

- 跟随采收工或地勤人员移动。
- 搬运果箱、工具、苗木和补给。
- 在果行和葡萄行之间执行 teach-and-repeat 或 row following。
- 牵引 carts、拖车和轻量作业附件。
- 兼作 scouting、patrol 或 spot spraying/mowing 的平台底座。

## 适合什么机器人形态

- `autonomous field cart`：最现实。
- `tow platform`：适合苗圃、葡萄园和果园物流。
- `多用途 outdoor robot base`：可挂喷洒、割草、扫描等模块。

## 买方、预算与 KPI

- 主要买方是 `果园/葡萄园运营方`、`nursery`、`农业服务商`。
- 预算逻辑来自 `减人`、`减少步行与驾驶时间`、`收获节拍提升` 和 `多季复用率`。
- 关键 KPI 是 `每班运输次数`、`每小时搬运量`、`单台替代工时`、`路线完成率`、`故障中断时间`。

## 标杆样本与行业判断

- Burro 的路线很典型：先做 `no infrastructure` 的 outdoor collaborative robot，再往 towing、mowing、spraying、guarding 扩展。
- 它的价值不是某个 fancy model，而是 `pop-up autonomy + route sharing + OTA + fleet dashboard` 组合起来的 outdoor ops 能力。
- 这也是为什么该子场景和园区/工地/solar 的轻型越野平台是相通的。

## 市场规模与成熟度判断

- 这类运输/拖运子任务已经出现稳定部署样本，大致在 `M3-M4`。
- 相比采摘，它的作业对象更标准、失败成本更低、远程接管更容易，因此更适合先复制。

## 对车厂的启示

- 这是农业版的 `low-speed outdoor vehicle platform`。
- 如果车厂看农业机器人，最该先看的不是机械手采摘，而是 `轻型越野平台 + 任务附件 + field ops` 的组合。

## 相关页面

- [[10_Wiki/13_Sectors/农业机器人 Agricultural Robotics｜赛道]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/农业精准作业 Agriculture Robotics｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/02_Weeding_Spraying_Autonomous_Tractor/除草、喷药与自主拖拉机 Field Ag Autonomy｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/03_Harvest_Assist_Harvesting/采收辅助与采摘机器人 Harvest Assist Harvesting Robotics｜场景]]
- [[20_Research/21_Theses/越野机器人与车厂机器人关键赛道｜专题]]

## 主要来源

- [Burro Robots](https://burro.ai/robots)
- [Burro](https://burro.ai/)

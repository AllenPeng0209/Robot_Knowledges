---
type: scenario
status: active
domain: robotics
sector_focus: [construction, site-automation, outdoor-robotics]
buyer: [general-contractor, epc, site-ops, developer]
robot_form: [site-layout-robot, autonomous-construction-machine, inspection-robot]
maturity: narrow-task-scaling
importance: high
tags: [scenario, robotics, construction, site]
updated: 2026-04-16
summary: 建筑工地与重型场站机器人短期不会先通用化，而会沿着 layout、scan、pile driving、excavation、solar installation 等窄任务先成熟；它和车厂最相关的不是 humanoid，而是 rugged platform、remote ops 和 equipment autonomy。
sector: energy-field-inspection
subsector: construction-site-robotics
task_primitives: [layout, scanning, excavation, pile-driving, installation]
environment: [industrial-outdoor, changing-site, rugged]
budget_owner: [general-contractor, epc, site-ops]
deployment_maturity: [narrow-task-construction-m2-m3]
roi_driver: [labor-savings, schedule-compression, rework-reduction, safety]
data_flywheel_strength: medium
safety_complexity: high
related_players: [built-robotics, dusty-robotics, boston-dynamics]
---

# 建筑工地与重型场站机器人 Construction Site Robotics｜场景

## 场景定义

机器人和 autonomous construction equipment 在建筑工地、基础设施建设和大型 outdoor worksite 中执行现场测量、layout、scan、pile driving、挖掘、材料搬运和施工辅助。

## 为什么有需求

- 工地缺人、返工贵、计划波动大。
- 很多任务高危、重复、环境恶劣。
- 虽然工地整体非结构化，但其中很多子任务高度流程化。
- 因此建筑机器人不会先走通用人形，而会先走 `narrow-task construction robotics`。

## 机器人做什么

- 工地放样和标线。
- 现场扫描、进度记录和数字孪生更新。
- pile driving、excavation 等窄任务施工。
- 太阳能工地的打桩和 panel 安装辅助。
- 危险区域勘察和设备巡检。

## 适合什么机器人形态

- `site layout robot`
- `autonomous excavator / pile driver`
- `扫描与巡检机器人`
- `专用 solar construction robot`
- `四足机器人` 可用于复杂地面巡检，但不是主施工形态。

## 典型任务流与替代动作

- 典型任务流通常是 `施工计划 -> 子任务建模 -> 机器人执行窄任务 -> 数据回写 -> 质量复核 -> 下一工序`。
- 最先替代的是 `重复、规则明确的高价值工序`，比如放样、打桩、固定路径土方。
- 最难的是高变环境下的多工种协同和开放式 manipulation。

## 数据需求

- BIM / site map / task plan / quality tolerance。
- 设备运行日志、site progress、返工点、天气和地形变化。
- 安全事件、人工接管和 schedule variance 数据。

## 落地门槛

- 工地变化快，现场标准化程度低。
- 多承包商、多设备、多工序协同复杂。
- 设备安全、监管和保险责任要求高。
- 如果不能接入数字化施工工作流，机器人很容易沦为孤岛设备。

## 买方、预算与 ROI

- 真实买方通常是 `general contractor`、`EPC`、`site operations`、`developer-backed project teams`。
- 预算来源是 `工期压缩`、`返工减少`、`劳动力短缺`、`安全改善`。
- 关键 KPI 包括 `schedule adherence`、`rework reduction`、`机器人 uptime`、`unit task output`、`safety incidents`。

## 市场规模与成熟度判断

- 建筑机器人整体还不算成熟大市场。
- 但 narrow-task 路线已经出现明显 production signal，大致可看作 `M2-M3`。
- 尤其在 solar construction 这样的流程化工地，成熟度会高于通用建筑工地。

## 标杆案例与产业判断

- Built Robotics 的 pile driving / excavation 说明施工机器人正在从 demo 走向 equipment product。
- Dusty Robotics 说明 layout 这类上游数字工序天然适合机器人化。
- Boston Dynamics 在 construction 的应用说明，巡检和 site capture 是四足更现实的切口。
- 对车厂来说，这条线的意义在于验证 `重型移动平台 + autonomy + service network` 能否外溢到 worksite。

## 机会判断

这是 A- 到 B+ 之间的场景。不会像港口和矿山那样快形成统一平台，但对车厂和越野/特种车辆玩家很值得深挖。

## 相关页面

- [[10_Wiki/13_Sectors/车-机器人协同 Vehicle-Robot System｜赛道]]
- [[10_Wiki/13_Sectors/建筑、矿业与基础设施机器人 Construction Mining Infrastructure Robotics｜赛道]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/04_Utility_Solar_Wind/电网、太阳能与风电运维 Utility Solar Wind Robotics｜场景]]
- [[20_Research/21_Theses/越野机器人与车厂机器人关键赛道｜专题]]

## 主要来源

- [Built Robotics RPD 35 / RPS 25 specs](https://assets.builtrobotics.com/production/public/download/Technical-Specifications-Online.pdf)
- [Built Robotics solar construction thesis](https://www.builtrobotics.com/)
- [Dusty Robotics FieldPrinter](https://www.dustyrobotics.com/fieldprinter)
- [Boston Dynamics Spot construction applications](https://bostondynamics.com/solutions/construction/)

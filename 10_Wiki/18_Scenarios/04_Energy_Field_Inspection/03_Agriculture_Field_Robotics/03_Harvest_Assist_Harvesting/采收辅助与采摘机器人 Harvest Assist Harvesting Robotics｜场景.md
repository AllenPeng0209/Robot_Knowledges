---
type: scenario
status: active
domain: robotics
sector_focus: [agriculture, harvesting, vision, manipulation]
buyer: [grower, packing-operator, specialty-crop-farm]
robot_form: [harvest-assist-platform, autonomous-harvester, mobile-manipulator]
maturity: pilot-to-early-commercial
importance: medium
tags: [scenario, robotics, agriculture, harvesting, manipulation]
updated: 2026-04-16
summary: 采收辅助与采摘机器人是农业里最有叙事张力但最难规模化的子场景，真正先成立的通常不是完全通用采摘，而是单作物、半结构化环境、带 packline 或 tray workflow 的 harvest system。
sector: energy-field-inspection
subsector: harvest-assist-harvesting
task_primitives: [fruit-detection, picking, tray-handling, sorting, packline]
environment: [berry-field, orchard, controlled-outdoor]
budget_owner: [grower, operations, specialty-crop-owner]
deployment_maturity: [harvest-assist-m2-m3, autonomous-harvesting-m1-m2]
roi_driver: [labor-shortage, picking-consistency, yield-protection, 24-7-operation]
data_flywheel_strength: high
safety_complexity: medium
related_players: [advanced-farm, harvest-croo]
---

# 采收辅助与采摘机器人 Harvest Assist Harvesting Robotics｜场景

## 场景定义

机器人在草莓、苹果等高价值作物场景中执行 `成熟果识别`、`轻柔采摘`、`托盘/果盒处理`、`现场分选` 和 `采后 packline 衔接`。

## 为什么这条线最难

- 采摘需要同时解决 `成熟度判断`、`柔性接触`、`果损控制`、`遮挡处理` 和 `节拍`。
- 同一个场景里，天气、光照、果实朝向和植株形态都在持续变化。
- 所以真正能成立的通常是 `单作物 + 单种栽培体系 + 辅助 workflow 一体化`，不是通用机械手。

## 机器人做什么

- 用 stereo vision / AI 判断成熟、健康和可采摘性。
- 用 soft gripper 或专用末端执行器进行采摘。
- 自主穿行作物行间并完成 tray stacking、储箱、转运。
- 将 picking、sorting、packing 数据接到 grower software 或 packline。

## 标杆路线

### 1. harvest assist

- 先帮人减少走动、托盘搬运和分拣负担。
- 这种路线更容易先形成稳定 ROI。

### 2. 单作物 autonomous harvester

- Harvest CROO 聚焦草莓，强调 16 independently working robots、autonomous navigation 和 grower software。
- advanced.farm 聚焦草莓与苹果，强调 hybrid-electric drive、autonomous navigation、soft gripper 和 emulator。

### 3. harvesting + packline 一体化

- 真正 serious 的系统不会停在“能摘”，而是继续接 `sorting / packing / analytics`。
- 这决定了它更像完整 workflow 设备，而不是孤立机器人。

## 买方、预算与 KPI

- 主要买方是 `specialty crop grower`、`packing operator`、`大型农场运营方`。
- 预算逻辑来自 `采摘工短缺`、`高峰季节人工不稳定`、`品质一致性` 和 `可持续 24/7 作业`。
- 核心 KPI 是 `每小时采摘量`、`损伤率`、`成熟判断准确率`、`停机率`、`人机协作 headcount saving`。

## 市场规模与成熟度判断

- `harvest assist` 大致在 `M2-M3`。
- `fully autonomous harvesting` 依然以单作物 early commercial / pilot 为主，大致在 `M1-M2`。
- 这个场景值得研究，但不适合被误判成农业里最快规模化的一条线。

## 对行业的启示

- 农业最难的问题往往不是 mobility，而是 `soft manipulation under long-tail variance`。
- 这也是为什么采摘对 embodied AI 很有研究价值，但商业化路径反而慢于 spraying、transport、tillage。
- 看这条线时要重点看 `crop specificity`、`workflow integration`、`service model`，而不是只看 demo 视频。

## 相关页面

- [[10_Wiki/13_Sectors/农业机器人 Agricultural Robotics｜赛道]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/农业精准作业 Agriculture Robotics｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/01_Orchard_Vineyard_Logistics/果园与葡萄园运输 Orchard Vineyard Logistics｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/02_Weeding_Spraying_Autonomous_Tractor/除草、喷药与自主拖拉机 Field Ag Autonomy｜场景]]
- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人操作软件栈 Grasping Manipulation｜系统]]

## 主要来源

- [Harvest CROO Technology](https://www.harvestcroo.com/technology)
- [Harvest CROO demonstrates commercial viability](https://www.harvestcroorobotics.com/press/harvest-croo-demonstrates-commercially-viable-automated-robotic-strawberry-harvesting)
- [advanced.farm technology](https://advanced.farm/technology/)
- [advanced.farm strawberry harvester](https://advanced.farm/technology/strawberry-harvester/)

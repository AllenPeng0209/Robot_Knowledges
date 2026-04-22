---
type: scenario
status: active
domain: robotics
sector_focus: [agriculture, field-robotics, computer-vision]
buyer: [grower, farm-operator, agri-services, equipment-dealer]
robot_form: [agriculture-machine, mobile-platform, robot-arm]
maturity: specialized-deployment
importance: medium
tags: [scenario, robotics, agriculture, field-robotics]
updated: 2026-04-16
summary: 农业机器人更适合作为场景簇理解，而不是单一任务页；当前最该拆开的三条子线是果园/葡萄园运输、除草喷药/自主拖拉机、采收辅助/采摘，它们的 maturity、buyer 和 system design 完全不同。
sector: energy-field-inspection
subsector: agriculture-field-robotics
task_primitives: [weeding, spraying, harvesting, scouting, towing]
environment: [outdoor, field, seasonal]
budget_owner: [grower, agri-service, farm-ops]
deployment_maturity: [weeding-spraying-m3-m4, harvesting-m1-m2]
roi_driver: [labor-savings, chemical-reduction, yield, acreage-coverage]
data_flywheel_strength: high
safety_complexity: medium
related_players: [carbon-robotics, burro, naio-technologies]
---

# 农业精准作业 Agriculture Robotics｜场景

## 场景定义

机器人在农田、果园、温室和农业加工环节执行除草、精准喷洒、采摘、分选、巡田、病虫害检测、产量预测和土壤/作物数据采集。

## 这页怎么用

- 这页现在更适合作为 `农业子场景总览页`。
- 真正做行业判断时，至少要分开看三条线：
  - [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/01_Orchard_Vineyard_Logistics/果园与葡萄园运输 Orchard Vineyard Logistics｜场景]]
  - [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/02_Weeding_Spraying_Autonomous_Tractor/除草、喷药与自主拖拉机 Field Ag Autonomy｜场景]]
  - [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/03_Harvest_Assist_Harvesting/采收辅助与采摘机器人 Harvest Assist Harvesting Robotics｜场景]]

## 为什么有需求

- 农业劳动力短缺、季节性强，采摘和田间作业招工难。
- 农药、除草剂、用水和食品安全要求推动精准作业。
- Carbon Robotics LaserWeeder 这类产品显示，AI 视觉 + 机械/激光执行可以先在高价值专用任务中商业化。
- IFR 2025 服务机器人报告中农业机器人在专业服务机器人样本中仍是重要类别。

## 农业机器人不是一个统一市场

### 1. 果园与葡萄园运输

- 核心是 follow-me、tow、haul、row navigation。
- 这类任务更接近 low-speed outdoor AMR。
- 详见 [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/01_Orchard_Vineyard_Logistics/果园与葡萄园运输 Orchard Vineyard Logistics｜场景]]。

### 2. 除草、喷药与自主拖拉机

- 核心是 targeted spraying、autonomy-ready tractor 和 dealer-backed support。
- 这是农业里最成熟的一条 autonomy 主线。
- 详见 [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/02_Weeding_Spraying_Autonomous_Tractor/除草、喷药与自主拖拉机 Field Ag Autonomy｜场景]]。

### 3. 采收辅助与采摘

- 核心是 soft manipulation、成熟度判断和 packline integration。
- 叙事最强，但商业化通常最慢。
- 详见 [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/03_Harvest_Assist_Harvesting/采收辅助与采摘机器人 Harvest Assist Harvesting Robotics｜场景]]。

## 机器人做什么

- 识别作物和杂草，执行激光除草、机械除草或精准喷洒。
- 识别成熟果实并采摘。
- 温室内搬运、巡检和采样。
- 记录作物生长、病虫害、缺水、营养状态。
- 给农机和农场管理系统提供作业数据。

## 适合什么机器人形态

- `农业专机`：最现实，围绕单作物和单任务优化。
- `移动平台 + vision`：适合巡田、除草、喷洒。
- `机械臂采摘`：适合高价值果蔬，但难度高。
- `人形机器人`：短期不适合大田，可能在温室或农业加工后段有限使用。

## 典型任务流与替代动作

- 典型任务流通常是 `进入田块/温室 -> 感知作物与杂草/成熟度 -> 执行除草/喷洒/采摘 -> 记录结果 -> 返回补能/维护 -> 把作业数据同步到农场系统`。
- 当前最先成立的是 `除草`、`精准喷洒`、`巡田`、`分选`，因为它们更标准、更容易量化 ROI。
- 采摘虽然需求大，但对末端执行器、成熟度判断、软体接触和节拍要求更高，商业化更慢。
- 农业里很少存在“通用机器人”机会，大多数成功路线都是围绕单作物、单区域、单痛点做深。

## 数据需求

- 作物图像、杂草、土壤、天气、光照、季节和地块数据。
- 作物品种、生长阶段、病虫害、成熟度标签。
- 机器人作业轨迹、漏检、误杀、损伤、堵塞和维护记录。
- 作业后产量、品质和农药/除草剂节省效果。

## 落地门槛

- 户外光照、泥土、雨水、粉尘和地形变化大。
- 农业季节性强，设备利用率和回收期难算。
- 销售渠道依赖经销商、服务商和农机生态。
- 采摘任务对灵巧手、视觉和末端执行器要求高。

## 买方、预算与 ROI

- 真实买方往往是 `大型种植者`、`农业服务商`、`农机渠道`，而不是单个技术部门。
- 预算来源主要是 `人工除草/采摘成本`、`化学投入成本`、`缺工` 和 `产量/品质提升`。
- 关键 KPI 是 `亩均成本下降`、`杂草杀灭率`、`药剂节省`、`单日覆盖面积`、`作物损伤率`。
- 农业场景里，服务网络和旺季响应能力与算法同样重要。

## 市场规模与成熟度判断

- IFR 2024 农业机器人样本销量约 `19,500` 台，说明农业自动化已经是真实市场，但仍以专机为主。
- Carbon Robotics 官方披露 LaserWeeder 已被 `100+` growers 部署，能以 `5,000+ weeds/min` 的速度工作，支持 `100+` crop models，并可实现最高 `99%` 杂草清除。
- Burro 说明 `户外运输/协作平台` 已进入 `M3-M4`；John Deere/GUSS 说明 `精准喷洒/自主农机` 已接近 `M4-M5`；采摘与更通用农业操作大致仍在 `M1-M2`。
- 详见 [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]。

## 标杆案例与产业判断

- Carbon Robotics 代表的是“从单点 ROI 极强的除草切入，再逐步平台化”的路线。
- 农业机器人与车厂/工业机器人很不同，决定胜负的除了本体和算法，还有 `区域化服务、经销网络、维护和季节性利用率`。
- 这是很好的对照场景，因为它说明：有真实痛点，不代表可以直接做通用 humanoid。
- 如果要研究户外 embodied AI，这个场景最有价值的是 `长期环境变化 + 感知决策 + 设备可靠性`。

## 机会判断

这是 B 级但长期重要的场景。真正机会在 `high-value crop + clear chemical/labor saving + service network`，而不是泛泛做“农业机器人”。对具身智能知识库来说，它是户外长尾和专用数据飞轮的重要对照层。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[10_Wiki/13_Sectors/农业机器人 Agricultural Robotics｜赛道]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/01_Orchard_Vineyard_Logistics/果园与葡萄园运输 Orchard Vineyard Logistics｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/02_Weeding_Spraying_Autonomous_Tractor/除草、喷药与自主拖拉机 Field Ag Autonomy｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/03_Agriculture_Field_Robotics/03_Harvest_Assist_Harvesting/采收辅助与采摘机器人 Harvest Assist Harvesting Robotics｜场景]]
- [[20_Research/21_Theses/前沿机器人应用场景机会｜专题]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/合成数据与数字孪生 Synthetic Data｜专题]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [Carbon Robotics LaserWeeder](https://carbonrobotics.com/laserweeder)
- [Carbon Robotics product line](https://carbonrobotics.com/products)
- [Burro Robots](https://burro.ai/robots)
- [John Deere and GUSS Automation](https://www.deere.com/en/news/all-news/deere-guss-operation-unveil-electric-option/)
- [John Deere See & Spray](https://deere.com/en/sprayers/see-spray/)
- [Harvest CROO Technology](https://www.harvestcroo.com/technology)
- [IFR World Robotics 2025 Service Robots Executive Summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2025_Service_Robots.pdf)

---
type: scenario
status: active
domain: robotics
sector_focus: [forestry, reforestation, wildland-fire, field-robotics]
buyer: [forestry-company, land-owner, government-agency, utility-vegetation, wildfire-operator]
robot_form: [autonomous-off-road-vehicle, quadruped, tracked-robot, reforestation-robot]
maturity: pilot-to-early-deployment
importance: medium
tags: [scenario, robotics, forestry, wildland, off-road]
updated: 2026-04-16
summary: 林业与野外作业机器人不是单一产品类，而是由重造林、野火防控、林地巡检和植被管理四类任务组成的 rugged field robotics 集合；真正关键的是复杂地形、长距离运维和低频高价值任务闭环。
sector: energy-field-inspection
subsector: forestry-wildland
task_primitives: [reforestation, scouting, fireline, vegetation-management, rugged-hauling]
environment: [forest, burned-land, rugged-terrain, off-road]
budget_owner: [forestry-ops, public-land-management, wildfire-management, utility-vegetation]
deployment_maturity: [precision-forestry-m3-m4, reforestation-pilot-m1-m2, wildfire-robotics-m1-m2]
roi_driver: [labor-shortage, hazard-reduction, terrain-access, coverage, survival-rate]
data_flywheel_strength: medium
safety_complexity: high
related_players: [john-deere, namu-robotics, wildfire-robotics]
---

# 林业、重造林与野外作业 Forestry Wildland Robotics｜场景

## 场景定义

机器人在林地、火烧迹地、野外保护区和高坡度地带执行 `重造林`、`火线控制`、`林地巡检`、`植被管理` 和 `物资运输` 等任务。

## 为什么这是独立场景

- 林业和野外作业的核心不是 dexterity，而是 `复杂地形 + 长距离作业 + 极低结构化环境 + 危险暴露`。
- buyer 也和普通工业巡检不同，更多是 `林业公司`、`公共土地管理部门`、`野火管理机构`、`公用事业植被管理团队`。
- 这个场景高度依赖 `rugged mobility`、`远程运维`、`任务级 autonomy` 和 `全天候可靠性`，很接近 vehicle-adjacent robotics 的能力边界。

## 主要任务簇

### 1. 重造林与补植

- 火烧迹地或偏远坡地的苗木运输、打孔、栽植、点位记录。
- 关键不是“会不会种”，而是 `能不能在危险坡地持续工作并留下可审计 planting data`。

### 2. 野火防控与 fireline 支持

- 火线侦察、边界监测、夜间连续作业、预防性 firebreak。
- 更先进的方案开始把机器人定义成 `危险区连续施工单元`，而不是单纯侦察器。

### 3. 林地巡检与植被管理

- 林区道路巡检、病虫害/倒木监测、边界巡查、设施检查。
- 对公用事业和基础设施来说，也可以延伸到 `线路廊道 vegetation management`。

### 4. 野外运输与人机协作

- 在车辆难以深入的地带运送苗木、工具、传感器和应急物资。
- 这类任务对四足和轻型越野平台比 humanoid 更友好。

## 机器人做什么

- 在坡地和碎石、泥地、燃烧残留地形上保持稳定移动。
- 结合视觉、RTK、地形感知执行路径规划和微点位决策。
- 记录种植点、覆盖面积、苗木存活 proxy 和任务轨迹。
- 在野火/野外巡查里持续上传热像、边界信息和任务状态。

## 适合什么机器人形态

- `自主越野平台`：适合 fireline、重造林物资和野外运输。
- `四足机器人`：适合复杂地形巡检、边界侦察和轻量载荷任务。
- `专用重造林机器人`：适合栽植、点位和苗木处理一体化。
- `tracked/fireline robot`：适合贴近火场的重型持续作业。

## 为什么对车厂相关

- 这是典型 `底盘 > 灵巧手` 的机器人场景。
- 关键能力是 `rugged platform`、`补能/换电`、`远程指挥`、`全天候通信` 和 `field service network`。
- 对车厂来说，它比很多室内 humanoid 场景更接近现有能力迁移路径。

## 买方、预算与 KPI

- 真实买方通常是 `forestry operator`、`public land agency`、`wildfire management team`、`utility vegetation contractor`。
- 预算逻辑主要来自 `缺工`、`危险暴露`、`覆盖效率`、`重造林成本` 和 `夜间连续作业能力`。
- 关键 KPI 是 `覆盖面积`、`单位作业成本`、`任务完成率`、`树苗存活率 proxy`、`火线控制长度`、`人员替代暴露时间`。

## 市场规模与成熟度判断

- `precision forestry` 已有成熟数字化与 fleet monitoring 底座，大致在 `M3-M4`。
- `autonomous reforestation` 与 `robotic fireline` 仍以 pilot 和 early field validation 为主，大致在 `M1-M2`。
- 所以这不是一个已经大规模爆发的 category，但它是高价值、强政策和强公共安全属性的典型 rugged robotics 前沿场景。

## 标杆样本与行业判断

- John Deere 的 `Precision Forestry` 说明林业首先形成的是 `fleet visibility + maps + jobsite operations`，不是一步到位的全无人。
- Namu Robotics 代表 `autonomous tree planting + data trail` 路线，卖点是更快种植、可验证存活率和 ESG/carbon 数据。
- Wildfire Robotics 代表 `火线控制机器人` 路线，卖的不是单个机器人，而是 `夜间持续 containment` 和降低消防员暴露。

## 关键门槛

- GNSS 条件复杂、林下遮挡强，定位与通信难度大。
- 泥地、坡地、火后残骸等环境对可靠性极不友好。
- 任务频率未必像工厂那样高，商业模型必须和服务网络一起设计。
- 在公共土地和野火防控里，合规、责任和跨部门协同复杂度高。

## 机会判断

这是 `B+` 级的 off-road strategic scenario。短期不会像矿山无人运输那样成熟，但它非常适合拿来观察 `极端地形 autonomy`、`野外 robot ops`、`service-led deployment` 和 `vehicle-robot synergy`。

## 相关页面

- [[10_Wiki/13_Sectors/农业机器人 Agricultural Robotics｜赛道]]
- [[10_Wiki/13_Sectors/巡检、安防与公共安全机器人 Inspection Security Robotics｜赛道]]
- [[10_Wiki/13_Sectors/车-机器人协同 Vehicle-Robot System｜赛道]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/01_Industrial_Inspection/工业巡检与危险环境维护 Industrial Inspection｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/08_Emergency_Public_Safety/应急救援与公共安全越野机器人 Emergency Public Safety Off-road Robotics｜场景]]
- [[20_Research/21_Theses/越野机器人与车厂机器人关键赛道｜专题]]
- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]

## 主要来源

- [John Deere Precision Forestry](https://www.deere.com/en/technology-products/forestry-and-logging-technology/precision-forestry-technology/)
- [Namu Robotics](https://namurobotics.ai/)
- [Namu Robotics Technology](https://namurobotics.ai/our_technology.html)
- [Wildfire Robotics](https://www.wildfirerobotics.com/)
- [AutoPlant project](https://www.ltu.se/en/research/research-subjects/machine-design/project/project/2023-12-07-autoplant)

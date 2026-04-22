---
type: scenario
status: active
domain: robotics
sector_focus: [emergency-response, public-safety, firefighting, hazmat]
buyer: [fire-department, emergency-management, police, hazmat-team, industrial-emergency-response]
robot_form: [quadruped, tracked-firefighting-robot, drone-ugv-team, off-road-command-system]
maturity: early-deployment
importance: high
tags: [scenario, robotics, emergency, public-safety, off-road]
updated: 2026-04-16
summary: 应急救援与公共安全越野机器人最先成立的不是 fully autonomous rescue，而是危险侦察、热像/气体感知、远程接管、物资运输和人机协同灭火；采购语言是 responder safety、scene awareness 和 incident command，不是通用智能。
sector: energy-field-inspection
subsector: emergency-public-safety
task_primitives: [reconnaissance, gas-sensing, thermal-mapping, supply-carry, remote-intervention]
environment: [disaster-site, smoke, debris, hazardous-zone, forest-fire]
budget_owner: [public-safety, emergency-response, industrial-safety]
deployment_maturity: [reconnaissance-m3-m4, suppression-support-m2-m3]
roi_driver: [responder-safety, faster-scene-awareness, reduced-exposure, coverage, mission-success]
data_flywheel_strength: medium
safety_complexity: very-high
related_players: [boston-dynamics, deep-robotics, unitree, shark-robotics]
---

# 应急救援与公共安全越野机器人 Emergency Public Safety Off-road Robotics｜场景

## 场景定义

机器人在火场、坍塌区、危化泄漏区、爆炸事故现场、野外灾害和公共安全事件中执行 `危险侦察`、`热像/气体感知`、`物资运输`、`通信中继`、`远程灭火支持` 和 `人机协同搜救`。

## 为什么这是独立场景

- 这里的核心价值不是替代整支救援队，而是把机器人变成 `first in, data first, human second` 的前置单元。
- buyer 的语言是 `消防员暴露时间`、`热区信息`、`危化读数`、`指挥决策质量`，不是单纯人工替代。
- 这个场景和普通巡检不同，极端强调 `remote ops`、`payload modularity`、`incident command integration` 和 `任务可靠性`。

## 机器人做什么

- 先于人员进入烟雾、高温、坍塌或毒气区域。
- 采集热像、气体、视频、音频和辐射/危化信息。
- 侦察可通行路径、入口状态、被困者线索。
- 携带氧气瓶、破拆工具、软管或通信节点进入核心区域。
- 在森林火场执行侦察、吹风灭火或水炮支援。

## 适合什么机器人形态

- `四足机器人`：擅长楼梯、碎石、坍塌环境和室内复杂地形。
- `tracked firefighting robot`：擅长高流量灭火、重载和极端热环境。
- `轮腿混合平台`：兼顾越障和速度，适合复杂地面。
- `drone + UGV 编队`：空中看全局，地面进危险区。

## 关键任务流

- 典型任务流通常是 `接警 -> 到场部署 -> 机器人先行侦察 -> 指挥中心判读 -> 人机协同推进 -> 物资/灭火支援 -> 现场回放复盘`。
- 真正先成立的是 `侦察和信息采集`，因为最容易直接降低人员风险。
- `直接灭火` 和 `复杂救援操作` 仍然更难，需要更强的载荷、热管理和通信体系。

## 买方、预算与 KPI

- 主要买方包括 `消防部门`、`应急管理`、`公共安全部门`、`工业园区 ERT`、`危化/能源企业安全团队`。
- 预算往往来自 `装备升级`、`灾害响应能力建设` 和 `高危作业替人`。
- 关键 KPI 是 `人员暴露时长下降`、`首次有效侦察时间`、`现场信息完整度`、`可进入区域比例`、`任务连续时间`。

## 市场规模与成熟度判断

- `public safety reconnaissance` 已经出现真实采购和实战使用，大致在 `M3-M4`。
- `firefighting suppression robot` 和 `forest fire specialized robot dog` 仍在早期扩张，大致在 `M2-M3`。
- 所以它不是概念场景，但也不是完全标准化的大众品类，更像高价值、低频、强可靠性的专业装备市场。

## 标杆样本与行业判断

- Boston Dynamics Spot 在 Oswego County 的案例说明，真正起作用的是 `热像侦察 + 危险区进入 + 与现有无人机体系协同`。
- DEEP Robotics 的 rescue solution 已经把工作流写得很清楚：远程控制、气体感知、热像、受困者沟通和救援物资运输。
- Unitree fire rescue solution 说明四足已经从侦察扩展到 `水炮 / 风机 / 森林火应用` 的模块化装备路线。
- Shark Robotics 代表另一条路线：重型 tracked firefighting robot，重点是极端环境下的大流量压制和 battle-tested deployment。

## 为什么对车厂重要

- 这个场景很适合 `越野车 + 机器人 + 通信与指挥系统` 组合。
- 车辆可以承担运输、补能、车载指挥、基站和装备挂载角色。
- 对车厂而言，这比纯室内服务机器人更接近 `rugged platform + service network` 能力延伸。

## 关键门槛

- 事故现场通信极易中断，必须有点对点通信、自组网或多载体中继。
- 高温、烟尘、毒气和水环境对硬件与密封要求极高。
- 真正的采购不看 demo，而看演练、标准作业流程和跨部门 interoperability。
- 事故责任和安全认证要求高，售后与培训体系不能缺。

## 机会判断

这是 `A-` 级 off-road strategic scenario。它的规模未必像制造或仓储那样大，但在 `公共安全装备升级`、`高危行业安全` 和 `越野车-机器人系统` 上有很强的示范与平台价值。

## 相关页面

- [[10_Wiki/13_Sectors/国防与应急机器人 Defense Emergency Robotics｜赛道]]
- [[10_Wiki/13_Sectors/巡检、安防与公共安全机器人 Inspection Security Robotics｜赛道]]
- [[10_Wiki/13_Sectors/车-机器人协同 Vehicle-Robot System｜赛道]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/02_Off-road_Vehicle_Robot_Dog/越野车加机器狗 Off-road Vehicle Robot Dog｜场景]]
- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/07_Forestry_Wildland/林业、重造林与野外作业 Forestry Wildland Robotics｜场景]]
- [[20_Research/21_Theses/越野机器人与车厂机器人关键赛道｜专题]]
- [[20_Research/21_Theses/长城汽车机器人场景组合与优先级｜专题]]

## 主要来源

- [Boston Dynamics Spot public safety case](https://bostondynamics.com/case-studies/oswego-county-uses-spot-to-help-keep-first-responders-and-the-community-safer/)
- [Spot to the Rescue](https://bostondynamics.com/blog/spot-to-the-rescue/)
- [DEEP Robotics Rescue](https://www.deeprobotics.cn/en/index/rescue)
- [Unitree Fire Rescue Solutions](https://www.unitree.com/industry/fireRescue)
- [Shark Robotics](https://www.shark-robotics.com/)

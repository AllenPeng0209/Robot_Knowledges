---
type: scenario
status: active
domain: robotics
sector_focus: [teleoperation, humanoid, mobile-manipulation, data-engine]
buyer: [warehouse, manufacturing, facility-management, healthcare, security]
robot_form: [humanoid, mobile-manipulator, quadruped, service-robot]
maturity: frontier-hybrid-operations
importance: high
tags: [scenario, robotics, teleoperation, robot-labor]
updated: 2026-04-11
summary: 远程机器人劳动力是自动化不足时的过渡商业模式，通过 teleop 先交付任务结果，同时积累训练自主策略的数据；它本质上卖的是 SLA，而不是一台机器人。
sector: cross-cutting
subsector: remote-robotic-labor
task_primitives: [teleop, exception-recovery, remote-presence, hybrid-autonomy]
environment: [cross-scenario, network-dependent, ops-heavy]
budget_owner: [operations, innovation-budget, site-management]
deployment_maturity: [hybrid-ops-m1-m2]
roi_driver: [task-completion, intervention-rate, autonomy-improvement, sla]
data_flywheel_strength: high
safety_complexity: high
related_players: [sanctuary-ai, agility-robotics, 1x]
---

# 远程机器人劳动力 Remote Robotic Labor｜场景

## 场景定义

客户购买的不是机器人硬件，而是由机器人、远程操作员、部分自主策略和运维系统共同交付的任务服务。机器人在现场执行，远程人员在失败、异常或高难动作时接管。

## 为什么有需求

- 很多前沿机器人还不能完全自主，但可以通过 remote intervention 达到可用 SLA。
- 遥操作能解决早期部署失败率问题，同时产生高价值 demonstration、failure 和 recovery 数据。
- 客户更关心任务完成率，不一定关心背后是自主还是人类接管。
- 这条路径可以让机器人公司先商业化，再用真实任务数据提高自主率。

## 机器人做什么

- 仓库拣选失败时远程接管。
- 工厂线边异常处理。
- 医院、酒店、设施运营中的开门、取放、送物。
- 危险巡检中的远程确认和少量干预。
- 安防、公共服务和夜间值守中的远程存在。

## 适合什么机器人形态

- `人形机器人`：远程操作能缓解自主能力不足。
- `移动操作机器人`：适合半结构化任务。
- `四足机器人`：适合危险巡检和远程 presence。
- `服务机器人`：适合低风险、可接管的室内任务。

## 典型任务流与替代动作

- 典型任务流通常是 `机器人自主执行 -> 异常触发 intervention -> 远程操作员接管 -> 恢复任务 -> 数据回传训练系统`。
- 这套模式最先替代的不是整岗，而是 `长尾异常处理`、`低频高难动作`、`夜间值守`、`远程存在`。
- 对客户来说，买到的是任务结果；对机器人公司来说，积累到的是最珍贵的失败与恢复数据。
- 如果自主率长期提不上去，这种模式就会退化成昂贵的远程外包，而不是 scalable robotics。

## 数据需求

- 遥操作视频、动作、力/触觉、语音和控制指令。
- intervention trigger、接管原因、接管时长、恢复方式。
- 自主成功率、人工接管率、任务 SLA。
- 操作员技能、培训、疲劳、质量和成本。
- 客户现场授权、数据脱敏和访问日志。

## 落地门槛

- 网络延迟、带宽、稳定性和断线安全。
- 操作员培训、排班、质量控制和劳动合规。
- 数据隐私、跨境传输和客户现场机密。
- 如果人工接管比例过高，成本结构会失控。
- 机器人公司必须清楚区分“卖机器人”和“卖劳动力服务”的组织能力。

## 买方、预算与 ROI

- 买方通常是 `operations`、`创新团队`、`仓储/工厂/设施负责人`，他们更看重 SLA 而非 autonomy purity。
- 预算来源往往是 `临时缺工`、`夜班值守`、`危险任务替代`、`试点验证预算`。
- 关键 KPI 是 `任务完成率`、`人工接管率`、`单任务总成本`、`可复制站点数`、`自主率提升速度`。
- 这类模式的本质是服务型商业模式，所以必须同时管理人力、调度、培训和数据闭环。

## 市场规模与成熟度判断

- 这是一个没有统一权威销量口径的过渡性市场，更适合用 `真实商业 deployment` 和 `任务完成记录` 判断。
- Sanctuary AI 2023 在零售商业环境完成 `110` 个真实任务，说明“先卖 task completion，再逐步提高 autonomy”是可行路径。
- 这一模式整体仍处于 `M1-M2`，但对 humanoid / mobile manipulation 是关键桥梁，因为它直接连接部署和数据生产。
- 详见 [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]。

## 标杆案例与产业判断

- Sanctuary 的早期商业部署、Amazon 对无法处理 item 的人工升级、Diligent 的 human-guided learning，都说明纯自治不是唯一切口。
- 真正有价值的公司，会把 `teleop service`、`data engine`、`policy learning` 和 `客户 SLA` 绑在一起。
- 这条路径尤其适合 early humanoid，因为它让企业可以先卖结果，再慢慢减少人工接管。
- 但如果没有清晰的人机协作边界和成本控制，这条路也很容易失控。

## 机会判断

这是 B+ 到 A 之间的过渡机会。它不一定是最终形态，但可能是 humanoid 和 mobile manipulation 从 demo 到 deployment 的关键桥梁。最有价值的是能把 teleop 服务、数据生产、模型训练和自主率提升绑定起来的公司。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[20_Research/21_Theses/前沿机器人应用场景机会｜专题]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人数据公司商业模式与机会｜专题]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [Sanctuary AI Deploys First Humanoid General-Purpose Robot Commercially](https://sanctuary.ai/resources/news/sanctuary-ai-deploys-first-humanoid-general-purpose-robot-commercially)
- [Agility Robotics Digit at GXO](https://www.agilityrobotics.com/videos/digits-first-day-of-work-at-gxo)
- [Amazon Vulcan](https://www.aboutamazon.com/news/operations/amazon-vulcan-robot-pick-stow-touch)

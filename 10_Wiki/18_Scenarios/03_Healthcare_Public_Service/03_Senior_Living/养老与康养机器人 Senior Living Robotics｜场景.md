---
type: scenario
status: active
domain: robotics
sector_focus: [service-robotics, eldercare, assistive-robotics]
buyer: [senior-living-operator, home-care-provider, assisted-living, payer]
robot_form: [mobile-service-robot, assistive-robot, social-robot, mobile-manipulator]
maturity: logistics-social-support-early-adoption-direct-care-frontier
importance: high
tags: [scenario, robotics, eldercare, senior-living]
updated: 2026-04-16
summary: 养老与康养不该直接等同于家庭通用机器人；短期最现实的机会是物流、提醒、check-in、陪伴和 caregiver support，直接 ADL 辅助与 bedside physical care 仍远早期。
sector: healthcare-public-service
subsector: senior-living
task_primitives: [delivery, monitoring, reminder, check-in, companionship]
environment: [senior-living, assisted-living, home-care, compliance-sensitive]
budget_owner: [senior-living-ops, care-provider, payer, family]
deployment_maturity: [logistics-and-support-m2-m3, direct-adl-assist-m1]
roi_driver: [caregiver-time-release, resident-safety, response-time, resident-retention]
data_flywheel_strength: medium
safety_complexity: high
related_players: [diligent-robotics, labrador-systems, intuition-robotics]
---

# 养老与康养机器人 Senior Living Robotics｜场景

## 场景定义

机器人在养老院、康养社区、居家养老和 home care 体系中执行送物、提醒、例行 check-in、陪伴、夜间巡查和 caregiver support 等任务。

## 为什么有需求

- 老龄化与护理短缺是全球长期结构性压力。
- senior living 与医院不同，核心问题不只是物流，而是 `低强度高频支持` 与 `caregiver capacity extension`。
- 许多需求并不要求强灵巧操作，而要求 `稳定、可解释、低维护、可持续陪伴`。
- 因此这个场景不该被并入家庭通用机器人，也不该只作为医院的延伸。

## 机器人做什么

- 向住户送餐、送水、送药、送毛巾和小件物资。
- 做例行 check-in、提醒服药、提醒活动和日程。
- 陪伴聊天、激活社交和 wellness 互动。
- 夜间巡查和异常上报。
- 支持 caregiver 做轻量流程化工作，而不是直接代替护理判断。

## 适合什么机器人形态

- `移动服务机器人`：最现实，用于送物和 check-in。
- `assistive robot`：像 Labrador 这类“把东西送到手边”的 physical help。
- `social robot / AI care companion`：用于缓解孤独、做日程与 wellness 引导。
- `移动操作机器人`：未来可能进入门、柜、取放等轻操作，但成本和安全仍是门槛。

## 典型任务流与替代动作

- 典型任务流通常是 `排班/提醒生成 -> 机器人到房间或公共区 -> 完成送物/交互/检查 -> 记录状态 -> 触发 caregiver 跟进或下一项任务`。
- 最容易先替代的是 `重复送物`、`简单提醒`、`日常问候`、`routine check-in`。
- 最难的是 `扶抱、翻身、喂食、洗浴、临床判断` 等高责任 ADL/护理动作。
- 因此短期商业化更像 `care support layer`，不是 `full robotic caregiver`。

## 数据需求

- 住户作息、活动安排、提醒配置和权限。
- 房间地图、可通行区域、危险区域和常见障碍。
- 任务完成记录、住户反馈、异常呼叫和 caregiver 接管日志。
- 陪伴类机器人还需要 interaction、engagement 和 adherence 数据。

## 落地门槛

- 这是高安全和高伦理敏感场景。
- 住户接受度、家属信任和运营团队配合，比一般商用机器人更重要。
- 场景高度碎片化，环境结构化程度低于医院。
- 一旦进入直接照护，责任和合规门槛迅速抬升。

## 买方、预算与 ROI

- 真实买方通常是 `senior living operator`、`home care provider`、`养老服务组织`，有时也包括 `payer / public program`。
- 家庭会为单点产品付费，但机构场景更容易先形成规模部署。
- 关键 KPI 包括 `caregiver time released`、`resident response time`、`engagement`、`fall-risk related workflow coverage`、`staff retention`。
- 住户与家属满意度在这个场景里会比一般 B2B 场景更早影响复购。

## 市场规模与成熟度判断

- 这是长期大市场，但不要把它当成已经成熟的“机器人护理”市场。
- 当前更成熟的是 `陪伴/提醒` 和 `送物/物理辅助` 两条窄任务路径。
- 因此应拆成两层：
  - `companionship / reminders / simple logistics` 大致为 `M2-M3`
  - `direct ADL / physical care assistance` 仍大致为 `M1`
- 这也是为什么它应单独建页，而不是塞进家庭通用机器人。

## 标杆案例与产业判断

- Diligent 进入 senior living 的动作很重要，说明医院物流方法论正在外溢到康养场景。
- Labrador 代表 `practical physical assistance` 路线，强调把东西送到人手边，而不是做全能 humanoid。
- ElliQ 代表 `AI care companion` 路线，说明康养场景里 interaction value 本身就是付费点。
- 产业上，这个场景未来很大，但近期最该关注的是 `care ops support` 而不是“机器人照护替代人类”。

## 机会判断

这是 A- 到 B+ 之间的场景。长期极大，但短期不能高估 direct care。最现实的切口是 `delivery + check-in + reminder + companionship + escalation` 五件事。

## 相关页面

- [[10_Wiki/18_Scenarios/06_Consumer_Service/02_Home_Generalist/家庭通用助理 Home Generalist Robot｜场景]]
- [[10_Wiki/18_Scenarios/03_Healthcare_Public_Service/01_Hospital_Logistics_Care/医院物流与护理辅助 Hospital Robotics｜场景]]
- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[20_Research/21_Theses/机器人应用场景缺口与下一批新增清单｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [Diligent Robotics expansion into senior living](https://www.diligentrobots.com/blog/diligent-robotics-selected-for-agetech-collaborative-from-aarp-accelerator-program-signaling-expansion-into-senior-living)
- [Labrador Systems first business customers from senior living and home care](https://labradorsystems.com/labrador-systems-announces-first-business-customers-of-its-award-winning-personal-assistive-robots/)
- [Intuition Robotics ElliQ commercial availability](https://www.intuitionrobotics.com/post/announcement-commercial-availability-of-elliq)
- [Intuition Robotics partnership with United Church Homes](https://www.intuitionrobotics.com/post/united-church-homes-and-intuition-robotics-partner-to-bring-elliq-to-older-adults)

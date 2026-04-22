---
type: scenario
status: active
domain: robotics
sector_focus: [service-robotics, healthcare, mobile-manipulation]
buyer: [hospital, health-system, senior-care-provider]
robot_form: [mobile-service-robot, mobile-manipulator]
maturity: deployed-logistics-frontier-care-assist
importance: high
tags: [scenario, robotics, healthcare, hospital]
updated: 2026-04-11
summary: 医院机器人最现实的起点不是直接照护病人，而是样本、药品、耗材、PPE 和中央供应室物品的院内物流；真正跑通的关键是流程集成、责任链和护士时间释放。
sector: healthcare-public-service
subsector: hospital-logistics-care
task_primitives: [delivery, transport, door-elevator-interaction, light-manipulation]
environment: [hospital-indoor, human-dense, compliance-heavy]
budget_owner: [hospital-operations, nursing-leadership, pharmacy, it]
deployment_maturity: [hospital-logistics-m3-m4, care-assist-m1-m2]
roi_driver: [nurse-time-release, response-time, traceability, labor-savings]
data_flywheel_strength: medium
safety_complexity: high
related_players: [diligent-robotics, aethon, swisslog]
---

# 医院物流与护理辅助 Hospital Robotics｜场景

## 场景定义

机器人在医院、诊所和护理机构中执行非患者接触任务，包括送样本、送药、运送 PPE、跑中央供应室、补充耗材、取送物品、开电梯门和跨科室物流。

## 为什么有需求

- 医护人力紧张，护士和临床人员大量时间被非核心跑腿任务占用。
- 医院是半结构化环境，有固定楼层、电梯、走廊、科室和流程。
- Moxi 等产品已经验证非患者接触任务的早期落地逻辑。
- IFR 2025 服务机器人报告显示，医疗机器人在样本供应商数据中增长明显，其中诊断和医学实验室分析机器人增长尤其快。

## 机器人做什么

- 运送 lab samples、药品、PPE、血液、器械和耗材。
- 从 central supply fetching items。
- 按护理站需求派单。
- 通过电梯、自动门和门禁在院内移动。
- 未来扩展到病房整理、远程巡房、跌倒检测和轻量护理辅助。

## 适合什么机器人形态

- `移动服务机器人`：最现实，先解决院内物流。
- `移动操作机器人`：用于开门、按电梯、取放耗材和轻量整理。
- `人形机器人`：短期不一定必要，除非要进入为人类设计的复杂病区环境。

## 典型任务流与替代动作

- 典型任务流通常是 `接收护理站/药房/实验室请求 -> 到指定点取物 -> 核对身份和任务 -> 通过门禁和电梯 -> 送达并完成签收 -> 返回/接下一单`。
- 最容易先替代的是 `院内跑腿`、`PPE/药品/样本配送`、`中央供应室取送`、`夜间补给`。
- 直接接触患者的护理动作、扶抱、翻身、喂食和临床判断仍明显更难，合规门槛也更高。
- 医院里最值钱的不是单次配送，而是把护士从大量非临床任务中释放出来。

## 数据需求

- 医院地图、门禁、电梯、房间编号和配送路线。
- 任务单、物资类型、优先级和签收状态。
- 电梯调用、自动门、障碍、人流和拥堵数据。
- 药品、样本和耗材的 traceability 数据。
- 护士反馈和节省时间。

## 落地门槛

- 医院 IT、安全、隐私、无线网络和门禁集成。
- 药品、样本和医疗物资交接的责任链。
- 机器人不能干扰急救、病人、访客和护理工作。
- 真正照护人体的任务合规门槛远高于物流任务。

## 买方、预算与 ROI

- 真实买方通常是 `hospital operations`、`logistics/transport`、`pharmacy`、`nursing leadership` 和 `IT`。
- 预算来源通常是 `运营效率提升`、`临床人员时间释放`、`药房/样本物流自动化`，而不是单独的创新预算。
- 关键 KPI 包括 `deliveries completed`、`任务响应时间`、`护士步数/小时节省`、`电梯与门禁成功率`、`差错率`。
- 医院愿不愿意扩部署，往往取决于机器人是否能稳定进入工作流，而不是技术部门是否喜欢它。

## 市场规模与成熟度判断

- IFR 2024 医疗机器人大类销量约 `16,700` 台，但这包含医疗与实验室相关多个子类，不等于 hospital logistics 单一市场。
- Diligent Robotics 2025 披露，Moxi 已在 `23` 个 health systems、`31` 个 hospital-level partnerships 中完成超过 `1,000,000` 次配送，并节省近 `600,000` 小时临床时间。
- 院内 last-mile logistics 已达到 `M3-M4`，而真正的护理辅助、人形 bedside support 仍大致处于 `M1-M2`。
- 详见 [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]。

## 标杆案例与产业判断

- Diligent Moxi 证明医院不是“只能 demo、不能落地”的场景，前提是先做非患者接触任务。
- [[10_Wiki/12_Players/08_Service_Logistics_Operators/Swisslog｜公司|Swisslog Healthcare]] 与 [[10_Wiki/12_Players/08_Service_Logistics_Operators/Diligent Robotics｜公司|Diligent]] 的合作说明，医院物流机器人会越来越像 `现有 transport automation` 的补充层，而不是孤立机器人项目。
- 这类场景的护城河来自 `流程嵌入、合规、IT 集成、护理认可度、持续运维`，不是外观像不像人。
- 从产业角度看，医院是服务机器人里极少数同时具备 `高痛点、高复购、高流程刚性` 的场景。

## 机会判断

这是 A 级偏上的真实场景。医院 last-mile logistics 已经有清晰价值，但“通用护理机器人”仍远未成熟。最务实的路径是先从物流与非患者接触任务切入，再逐步叠加轻量操作和远程辅助。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[10_Wiki/13_Sectors/服务机器人 Service Robot｜赛道]]
- [[10_Wiki/12_Players/08_Service_Logistics_Operators/Diligent Robotics｜公司]]
- [[10_Wiki/12_Players/08_Service_Logistics_Operators/Swisslog｜公司]]
- [[20_Research/21_Theses/机器人标准安全合规与责任｜专题]]
- [[20_Research/21_Theses/前沿机器人应用场景机会｜专题]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [Diligent Robotics hits 1 million hospital deliveries](https://www.diligentrobots.com/blog/not-a-pilot-not-a-prototypediligent-robotics-hits-1-million-humanoid-deliveriesnbspacross-fleetnbspsupportingnbsphealthcare-customers)
- [Swisslog Healthcare partners with Diligent Robotics](https://www.diligentrobots.com/blog/swisslog-healthcare-partners-with-diligent-robotics-to-enhance-hospital-logistics)
- [IFR World Robotics 2025 Service Robots Executive Summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2025_Service_Robots.pdf)

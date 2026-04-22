---
type: scenario
status: active
domain: robotics
sector_focus: [service-robotics, healthcare, pharmacy-automation]
buyer: [pharmacy, health-system, hospital-operations, it]
robot_form: [pharmacy-automation-system, hospital-amr, mobile-service-robot]
maturity: central-pharmacy-mature-internal-delivery-scaling
importance: high
tags: [scenario, robotics, healthcare, pharmacy]
updated: 2026-04-16
summary: 药房自动化不是医院物流的附属页，而是独立的高价值场景；中央药房自动化已成熟，下一步机会在院内发药、夜间补药、门诊取药和药品 traceability 的机器人化。
sector: healthcare-public-service
subsector: pharmacy-automation
task_primitives: [storage, dispensing, picking, delivery, traceability]
environment: [hospital-indoor, compliance-heavy, security-sensitive]
budget_owner: [pharmacy, hospital-operations, medication-management, it]
deployment_maturity: [central-pharmacy-m5, intra-hospital-medication-logistics-m3-m4]
roi_driver: [pharmacist-time-release, dispensing-accuracy, turnaround-time, traceability]
data_flywheel_strength: medium
safety_complexity: high
related_players: [bd, diligent-robotics, aethon, swisslog]
---

# 药房自动化与院内发药 Pharmacy Automation｜场景

## 场景定义

机器人和自动化系统在中央药房、院内药品配送和门诊取药环节执行存储、调剂、拣配、补药、院内安全配送与交接追踪。

## 为什么有需求

- 药房人工短缺、错配风险和夜间补药压力都是真实痛点。
- 中央药房自动化已经成熟，说明 `药品 handling` 不是概念需求，而是长期预算项。
- 下一步真正的前沿机会不在“机器人会不会送药”，而在 `药房系统 + 院内物流 + traceability` 能否串成闭环。
- 和通用医院物流相比，这一场景的 `责任链、权限、审计` 更强，因而更值得单独建页。

## 机器人做什么

- 药品存储、自动拣选、计数、包装和发药。
- 药房到护理站的安全配送。
- 夜间补药、紧急药品快速调拨。
- 门诊 24/7 自助取药柜或机器人取药。
- 药品批次、交接、签收和异常日志记录。

## 适合什么机器人形态

- `药房自动化系统`：中央药房和门诊药房的核心形态，成熟度最高。
- `院内配送 AMR`：连接药房与病区，是最现实的增量机会。
- `移动服务机器人`：用于病区和护理站最后一段安全交付。
- `人形机器人`：短期不是必要形态，除非要操作完全按人工设计的药房环境。

## 典型任务流与替代动作

- 典型任务流通常是 `处方/补药请求 -> 药房存取与核对 -> 安全封装 -> 自动配送 -> 护理站或取药点签收 -> 日志回写`。
- 最先替代的是 `药品存取和院内跑腿`，不是药师的专业审方。
- 高价值不在“少跑几次腿”，而在 `更短的补药时间、更低的错配率、更完整的药品可追踪性`。
- 药师和护士被释放出来后，能把时间转回临床沟通和药事管理。

## 数据需求

- 药品库存、批次、效期、位置和访问权限。
- 病区补药请求、优先级、签收日志和异常记录。
- 电梯、门禁、护理站位置、配送路线和任务状态。
- 与药房系统、HIS/EMR、审计系统的接口数据。

## 落地门槛

- 医疗合规和药品安全责任链。
- 药品交付权限管理和 secure handoff。
- 药房系统、护理站流程和院内门禁电梯集成。
- 对 uptime、准确率和可追溯性的要求明显高于一般院内物流。

## 买方、预算与 ROI

- 真实买方通常是 `pharmacy director`、`medication management`、`hospital operations`、`IT`。
- 预算来源不是“创新试点”，而是 `药房自动化预算`、`药品差错控制`、`效率提升` 和 `夜间/高峰 staffing pressure`。
- 关键 KPI 包括 `dispense turnaround time`、`错误率`、`补药响应时间`、`pharmacist time released`、`traceability completeness`。
- 只要机器人系统接入药房工作流，复购逻辑通常强于普通展示型服务机器人。

## 市场规模与成熟度判断

- 中央药房自动化属于成熟市场，早已不是新叙事。
- 更值得跟踪的增量层，是 `院内药品配送与 secure last-mile handoff`。
- 因此应把这个场景拆成两层理解：
  - `central pharmacy automation` 大致为 `M5`
  - `robotic medication logistics inside hospitals` 大致为 `M3-M4`
- 这里没有单一权威 TAM 更适合直接引用，但 buyer 明确、流程刚性强、复购逻辑成立。

## 标杆案例与产业判断

- BD 与 Henry Ford Health 的合作说明，药房自动化正在从孤立设备升级为 `connected medication management + robotics`。
- Torbay 和 Leeds 的公开案例说明，NHS 体系内药房机器人仍在持续扩容，说明这是长期效率项而不是短期风口。
- Straub Benioff 的院内药品配送机器人说明，药房与病区之间的 last-mile 已开始单独成立。
- 产业上，这个场景最像“医院物流的高责任、高粘性升级版”。

## 机会判断

这是 A 级场景。它不像 bedside care 那样叙事性感强，但比大多数服务机器人场景更接近真实采购和复购。对具身智能公司而言，先切入 `secure medication logistics`，比直接做照护机器人更务实。

## 相关页面

- [[10_Wiki/18_Scenarios/03_Healthcare_Public_Service/01_Hospital_Logistics_Care/医院物流与护理辅助 Hospital Robotics｜场景]]
- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[10_Wiki/13_Sectors/医疗与手术机器人 Medical Surgical Robotics｜赛道]]
- [[20_Research/21_Theses/机器人应用场景缺口与下一批新增清单｜专题]]
- [[20_Research/21_Theses/机器人场景机器人样本库｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [BD and Henry Ford Health Sign Pharmacy Automation Partnership](https://news.bd.com/2025-09-22-BD-and-Henry-Ford-Health-Sign-Pharmacy-Automation-Partnership-to-Revolutionize-Medication-Storage-and-Prescription-Delivery)
- [Torbay and South Devon NHS inpatient pharmacy robot](https://www.torbayandsouthdevon.nhs.uk/about-us/news-and-publications/news/2026/01/new-inpatient-pharmacy-robot-31186/)
- [Boots pharmacy robot at St James's Hospital](https://www.leedsth.nhs.uk/news/new-robot-transforms-boots-pharmacy-at-st-jamess-hospital/)
- [Straub Benioff autonomous medication delivery robot](https://www.hawaiipacifichealth.org/news/2025/new-delivery-robot-straub-benioff/)

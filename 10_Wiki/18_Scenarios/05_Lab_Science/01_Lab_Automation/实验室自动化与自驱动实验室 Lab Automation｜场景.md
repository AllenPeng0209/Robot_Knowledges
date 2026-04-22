---
type: scenario
status: active
domain: robotics
sector_focus: [lab-automation, ai-for-science, mobile-manipulation]
buyer: [biotech, pharma, university-lab, materials-lab, national-lab]
robot_form: [lab-automation, robot-arm, mobile-manipulator, cloud-lab]
maturity: deployed-in-specialized-labs-frontier-generalization
importance: high
tags: [scenario, robotics, lab-automation, ai-for-science]
updated: 2026-04-11
summary: 实验室自动化与自驱动实验室是 AI for Science 的物理执行层，真正的价值不只是节省人工，而是把实验执行变成可编排、可回放、可学习的数据引擎。
sector: lab-science
subsector: lab-automation
task_primitives: [liquid-handling, instrument-operation, protocol-execution, sample-transfer, scheduling]
environment: [lab-indoor, controlled, protocol-driven]
budget_owner: [r-and-d-ops, lab-automation, platform-science]
deployment_maturity: [fixed-platform-m4-m5, generalist-mobile-lab-m1-m2]
roi_driver: [throughput, reproducibility, turnaround-time, data-generation]
data_flywheel_strength: high
safety_complexity: high
related_players: [opentrons, highres-biosolutions, strateos]
---

# 实验室自动化与自驱动实验室 Lab Automation｜场景

## 场景定义

机器人在生物、化学、材料、药物发现和医学检验实验室中执行样本处理、移液、培养、检测、仪器操作、实验排程、数据记录和自主实验闭环。

## 为什么有需求

- 科学实验存在大量重复、精细、耗时和对一致性要求高的操作。
- 医疗实验室、诊断和分析设备已经是机器人应用增长点。
- AI for Science 需要机器人把模型生成的实验计划转化为真实实验数据。
- CMU AI Science Foundry 这类 programmable cloud lab 显示，AI、自动化、机器人、计算和数据存储正在被整合为新型科研基础设施。

## 机器人做什么

- 移液、样本分装、试剂添加、培养和清洗。
- 操作显微镜、质谱、色谱、培养箱、离心机等仪器。
- 自动排程实验并记录环境条件。
- 根据结果调整下一轮实验。
- 远程接收科学家或 AI agent 的实验任务。

## 适合什么机器人形态

- `固定实验室自动化平台`：最成熟，适合高频标准流程。
- `机械臂 + instrument API`：适合连接多个仪器。
- `移动操作机器人`：适合在人类实验室内操作不同设备，是前沿方向。
- `Cloud lab`：把机器人实验能力包装成远程服务。

## 典型任务流与替代动作

- 典型任务流通常是 `实验设计 -> 样本和试剂准备 -> protocol 执行 -> 仪器读数 -> 结果上传 -> 下一轮实验优化`。
- 最容易产品化的是 `固定 protocol`，如移液、样本分装、NGS/蛋白组学流程、检验分析。
- 更前沿的方向是 `agent 设计实验 -> 机器人执行 -> 结果自动反馈到模型`，这已经超出传统 lab automation。
- 如果一个系统不能稳定记录上下文和实验元数据，它就很难形成真正的 autonomous science 数据飞轮。

## 数据需求

- 实验协议、仪器状态、样本 metadata、环境条件。
- 操作轨迹、失败原因、污染、气泡、试剂不足、仪器异常。
- 实验结果、模型预测、下一轮实验选择。
- 审计日志、样本链路、权限和合规记录。

## 落地门槛

- 科学实验对可重复性、污染控制和样本追踪要求极高。
- 很多实验室仪器缺少统一 API，需要大量集成。
- 移动操作进入实验室要处理玻璃器皿、液体、精密设备和安全风险。
- 客户愿意付费，但采购周期、验证周期和合规要求较重。

## 买方、预算与 ROI

- 真实买方通常是 `R&D operations`、`lab automation lead`、`药企研发平台团队`、`核心实验平台负责人`。
- 预算来源是 `实验吞吐提升`、`人员从重复实验中释放`、`数据一致性`、`减少返工`、`缩短 discovery cycle`。
- 关键 KPI 是 `throughput`、`实验重复性`、`protocol turnaround time`、`error rate`、`样本追踪完整性`。
- 这个场景最强的 ROI 不是减少一个实验员，而是让实验平台更像计算平台一样可编排。

## 市场规模与成熟度判断

- 这个场景没有像物流那样统一的广义部署口径，但固定实验室自动化已是成熟预算品类。
- Opentrons 2026 披露其全球网络已有 `10,000+` 套机器人，覆盖 `79+` 国家、全美 top-20 研究型大学和全球前 `15` 大药企中的 `14` 家。
- 因此固定实验平台大致可看作 `M4-M5`，而能在人类实验室自由操作设备的移动操作/人形仍是 `M1-M2`。
- 详见 [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]。

## 标杆案例与产业判断

- Opentrons 代表 `开放平台 + 大规模网络化部署` 路线，非常适合做 AI for Science 数据底座。
- CMU AI Science Foundry 代表的是更前沿的“可编程 cloud lab”方向。
- 这个场景对具身智能极有价值，因为它要求机器人在高约束、高精度环境中稳定执行复杂流程。
- 但要注意，实验室真正成熟的是 `专用自动化`，不是 `通用实验员机器人`。

## 机会判断

这是 A 级前沿场景。它的价值不只是节省人工，而是提高实验吞吐、减少实验偏差，并形成 `hypothesis -> experiment -> data -> model` 闭环。最值得跟的是 cloud lab、自驱动实验室和能操作人类实验室设备的移动操作机器人。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[20_Research/21_Theses/前沿机器人应用场景机会｜专题]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [CMU AI Science Foundry](https://ai-science-foundry.cmu.edu/)
- [Opentrons and NVIDIA](https://opentrons.com/archives/news/opentrons-accelerates-the-enablement-of-ai-based-laboratory-robotics-with-nvidia)
- [Opentrons homepage](https://opentrons.com/)

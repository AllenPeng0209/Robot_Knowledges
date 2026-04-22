---
type: company
status: active
name_cn: Polyborg AI
name_en: Polyborg AI
category: robot-data-factory
country: Unknown
sector_focus: [physical-ai, manipulation-data, dataset-qa]
importance: medium
listed: false
tickers: []
aliases: [Polyborg]
tags: [company, robotics, data-engine, manipulation]
updated: 2026-04-10
summary: Polyborg AI 定位为 Physical AI 的真实世界数据引擎，主打 overhead + egocentric video、gripper telemetry、trajectory signal、QA/versioning 和训练可用数据交付。
---

# Polyborg AI｜公司

## 公司定位

Polyborg AI 是面向 Physical AI 的 real-world data engine。它主打机器人 manipulation 数据，交付 overhead + egocentric video、gripper state、end-effector trajectory、failure labels、retry counts 和 schema manifest。

## 为什么重要

- 它直接切中机器人 manipulation 数据短缺，而不是泛泛做视觉标注。
- 官网强调 dataset drop 包含 train/val split、metadata、camera calibration、failure labels 和 retry counts，说明其数据观接近训练闭环。
- 它把 capture kit 部署到客户 facility，用真实 workflow 采集数据，这比纯实验室示教更接近 deployment。

## 核心产品与路线

- Real-world manipulation dataset drops。
- Capture kits 和 facility data collection。
- Multimodal annotation and QA。
- Schema manifest 和 versioned dataset release。
- Teleop training data 和 held-out eval sets。

## 商业模式

- `Facility capture project`：把校准好的 capture kits 部署到客户工位。
- `Dataset drop`：按任务或批次交付带版本号的数据包。
- `Pilot -> production`：先用客户任务定义验证数据质量，再扩展到多工位/多任务。
- `QA / versioning service`：通过 failure labels、retry counts、train/val splits 和 calibration files 提高数据可用性。

## 能力拆解

- `采集`：overhead + egocentric video，配合 gripper state 和 end-effector trajectory。
- `QA`：human QA pass/fail、failure labels、retry counts。
- `格式`：schema manifest 和 common dataloader compatibility。
- `场景`：warehouse picking、packaging、kitting、returns/sortation、humanoid manipulation。

## 优势

- 直接服务 robot learning，而不是只做图像标注。
- 失败标签和 retry counts 是高价值字段。
- 部署到真实 facility 采集，可能更贴近客户生产环境。
- 对客户来说，比自建整套采集/QA pipeline 更快。

## 短板

- 公开客户和真实模型提升指标不足。
- 官网列出的 episodes、QA pass 等数字应视为自述，需要外部验证。
- 如果客户不愿意让第三方进入 facility，部署模式会受限。
- 目前更偏 manipulation / workcell，是否能覆盖 humanoid long-horizon task 仍待验证。

## 关键观察

Polyborg 的价值不在数据量数字，而在它是否能成为客户真实工作流中的持续数据供应层。若能绑定 failure labeling 和 held-out eval set，商业价值会明显高于普通采集。

## 待验证问题

- 是否支持 LeRobot / RLDS / HDF5 / MCAP 等明确格式。
- 客户是否复购连续 dataset drops。
- 是否有模型训练前后 success rate 对比。
- 是否能采集触觉、力控或更高自由度灵巧手数据。

## 相关页面

- [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人数据公司商业模式与机会｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]

## 主要来源

- [Polyborg AI](https://polyborg.ai/)


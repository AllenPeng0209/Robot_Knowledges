---
type: company
status: active
name_cn: Dexterity
name_en: Dexterity
category: startup
country: US
sector_focus: [warehouse-robotics, industrial-ai, logistics-automation, physical-ai]
listed: false
tickers: []
aliases: [Dexterity AI, Mech, Foresight]
tags: [company, robotics, dexterity, warehouse, physical-ai]
importance: high
updated: 2026-04-11
summary: Dexterity 是全球 warehouse / industrial AI robotics 里最值得跟踪的 benchmark 之一，关键不在 humanoid 叙事，而在它是否把最难的箱体处理任务做成了生产级 Physical AI 系统。
---

# Dexterity｜公司

## 公司定位

- Dexterity 的核心定位不是通用 humanoid 公司，而是面向仓储、物流和工业现场的 `Physical AI + 机器人系统` 公司。
- 它卖的不只是单台机器人，而是 `world model + skill orchestration + 机器人本体 + enterprise deployment` 的全栈能力。
- 从官网和产品叙事看，Dexterity 更接近 `warehouse / industrial AI robotics`，而不是消费级或家庭机器人路线。

## 代表产品

- `Foresight`：Dexterity 的 world model，用于物理世界建模、预测和可解释决策。
- `Mech`：Dexterity 在 2025 年发布的 industrial superhumanoid，双臂安装在 rover 底盘上，面向高强度工业任务。
- `应用系统`：围绕 truck loading / unloading、palletizing / depalletizing、parcel singulation、order picking 等任务提供应用级部署。

## 主要场景

- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/01_Warehouse_Fulfillment/仓储拣选与箱体处理 Warehouse Manipulation｜场景]]
- [[10_Wiki/13_Sectors/仓储机器人 Warehouse Robotics｜赛道]]
- 车厢装卸、包裹分流、箱体码垛 / 拆垛、低成本货架拣选、brownfield warehouse 改造。

## 商业化状态 / 公开部署证据

### 官方确认

- `2026-03-03`
  - Dexterity 官方博客披露，`Foresight` 已基于 `100M+ autonomous actions in production` 训练，且这些数据来自 `enterprise logistics operations`，不是仿真或实验室数据。
- `2025-03-17`
  - Dexterity 官方发布 `Mech`，并明确写到其面向 industrial / enterprise customers，首发应用是 `truck loading`，后续会通过新应用扩展到更多任务。
- `2025-10-22`
  - Dexterity 官方披露，Sagawa Express 已批准 `Mech` 在东京 `X Frontier` relay center 进行 `onsite operational validation`，并写明 onsite use 自 `2025-05` 开始。
  - 同文写到，Sagawa、Sumitomo 与 Dexterity 计划在完成验证后向更多 relay centers 扩展。
- `2026-03-18`
  - Dexterity 在新闻稿中写到，FedEx 在 `2026 Investor Day` 上讨论未来几年把 trailer loading / unloading 扩展到 `several U.S. hubs` 的意图。
- Dexterity 官网当前公开表述还包括：
  - `100M+ autonomous decisions in production`
  - `0 safety incidents`
  - 机器人在大型物流客户现场跑 `full shifts`

### 推断 / 判断

- 可以判断 Dexterity 已明显跨过 `纯 demo / 纯 lab validation` 阶段，因为官方给出了生产环境动作量、命名客户和现场验证信息。
- 但不能把它写成 Amazon 级别的大规模 operator。`公开披露的客户数量、站点数量、活跃机器人数量` 仍然有限。
- `Sagawa 的 first commercial launch` 和 `FedEx 的扩展意图` 很强，但它们更像高价值 benchmark deployment 证据，而不是已经全面放量的规模交付证据。

## 为什么它是 benchmark

- Dexterity 证明了一条很重要的路径：`最先能商业化的，不一定是最像人的机器人，而是最能稳定解决高痛点工业任务的系统。`
- 它的 benchmark 价值在于把 `世界模型、可解释性、安全、双臂操作、brownfield 集成` 压进真实物流 KPI，而不是停留在一段看起来很强的视频。
- 对整个行业来说，Dexterity 是观察 `Physical AI 是否真的能在 hard manipulation 上跑出生产价值` 的高质量样本。

## 对长城的启发

- 对长城最直接的启发不是“做 humanoid”，而是 `先抓最痛、最脏、最累、最难招工的箱体处理任务`。
- 如果长城要在工厂物流、备件仓、整车出入库等环节落机器人，Dexterity 的方法论值得学：
  - 先围绕明确 KPI 的任务做产品，而不是围绕抽象通用能力做故事。
  - 让模型 `可解释、可追责、可运维`，因为工业客户不会接受纯黑盒。
  - 优先适配 brownfield 现场，而不是假设客户会为机器人重建流程。
- `轮式双臂 + 强感知 + world model` 在很多工业场景里，可能比双足 humanoid 更现实。

## 待验证问题

- 100M+ autonomous actions 对应的 `活跃客户数、活跃站点数、活跃机器人数` 分别是多少。
- `Mech` 在真实现场的 intervention rate、维护成本、单位工时替代效率如何。
- 日本 `1000+ Mech` 的交付目标最终会兑现到什么节奏。
- Dexterity 是否能把仓储物流能力稳定迁移到更广泛的制造业场景。

## 相关页面

- [[10_Wiki/13_Sectors/仓储机器人 Warehouse Robotics｜赛道]]
- [[10_Wiki/13_Sectors/工业机器人 Industrial Robot｜赛道]]
- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/01_Warehouse_Fulfillment/仓储拣选与箱体处理 Warehouse Manipulation｜场景]]
- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/长城汽车机器人合作伙伴评估与尽调｜专题]]

## 主要来源

- [Introducing Foresight](https://dexterity.ai/blog/foresight)
- [Meet the Mech](https://www.dexterity.ai/blog/meet-the-mech)
- [Mech Begins Truck Loading Operational Validation with Sagawa Express](https://www.dexterity.ai/blog/mech-sagawa-express-x-relay)
- [Dexterity's World Model, Foresight, Unlocks Full Potential on NVIDIA Hardware; Showcased at FedEx Investor Day](https://www.prnewswire.com/news-releases/dexteritys-world-model-foresight-unlocks-full-potential-on-nvidia-hardware-showcased-at-fedex-investor-day-302717084.html)
- [Dexterity Homepage](https://dexterity.ai/)

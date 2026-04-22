---
type: company
status: active
name_cn: Boston Dynamics
name_en: Boston Dynamics
category: robot-oem
country: US
sector_focus: [humanoid, quadruped-robotics, warehouse-automation, robot-ops]
listed: false
tickers: []
aliases: [BD, 波士顿动力]
tags: [company, robotics, humanoid, quadruped, warehouse-automation]
importance: high
updated: 2026-04-11
summary: Boston Dynamics 是全球最强的“机器人产品化 + 机器人运维软件 + 交付服务” benchmark 之一，真正该学的不只是 Atlas，而是 Spot、Stretch、Orbit 组成的完整工业化体系。
---

# Boston Dynamics｜公司

## 公司定位

- Boston Dynamics 不是单一的人形机器人公司，而是少数已经把 `机器人本体 + 运维软件 + 场景方案 + 客户成功` 做成产品体系的全球机器人公司。
- 它同时覆盖 `工业巡检`、`仓储自动化` 和 `企业级 humanoid`，是观察“从炫技机器人到企业级机器人产品”最重要的 benchmark。

## 代表产品

- `Spot`：四足移动机器人，主打工业巡检、危险环境检查、远程调查和数字孪生数据采集。
- `Stretch`：仓储与物流机器人，主打集装箱卸货、箱体搬运与 case handling。
- `Atlas`：面向企业 material handling 的 humanoid 平台，当前仍处于早期客户导入阶段。
- `Orbit`：Boston Dynamics 的 fleet management 与数据分析软件，用来做任务调度、远程操作、异常告警、历史分析与系统集成。

## 主要场景

- [[10_Wiki/18_Scenarios/04_Energy_Field_Inspection/01_Industrial_Inspection/工业巡检与危险环境维护 Industrial Inspection｜场景]]
- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/01_Warehouse_Fulfillment/仓储拣选与箱体处理 Warehouse Manipulation｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/02_General_Line-side/制造业线边操作 Line-side Operations｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/汽车制造机器人应用 Automotive Manufacturing Robotics｜场景]]

## 商业化状态 / 公开部署证据

- `Spot / Stretch` 已明显跨过 demo 阶段，Boston Dynamics 官网长期公开工业与物流客户案例。
- 官方 `Spot at POSCO` 案例写明，POSCO 用 Spot 和 Orbit 做远程巡检、任务调度、实时数据管理，并计划逐步扩展 inspection points。
- 官方 `Stretch at DHL`、`Stretch at Otto Group` 案例说明 Stretch 已进入真实物流运营流程，而不是只做展会演示。
- `Orbit` 已是独立的软件产品，官网明确支持 fleet management、mission scheduling、remote operation、API / webhook 集成与 enterprise dashboards。
- `Atlas` 则要分开看。官方 Atlas 页面写明：
  - 已在 Hyundai 客户设施内进行真实 sequencing tasks 的 field testing。
  - 当前仍是 select early adopters 路线，处于从 field testing 走向 wider deployments 的早期阶段。
- 结论：`Boston Dynamics 的成熟商业化来自 Spot / Stretch / Orbit，不是来自 Atlas 已经大规模量产。`

## 为什么它是 benchmark

- 它证明机器人竞争不是只看单台本体，而是看 `本体 + 软件 + 集成 + 服务` 是否能一起卖。
- 它是少数真正把 `robot ops` 做成显性产品层的公司，Orbit 很关键，因为它把 fleet、任务、数据和 business system 串起来了。
- 它同时拥有 `成熟商用产品` 与 `前沿 humanoid`，所以特别适合拿来区分什么是“已商业化能力”，什么还是“前沿但未完全兑现的能力”。

## 对长城的启发

- 如果长城要布局机器人，真正该 benchmark 的不是 Atlas 的视频，而是 `Spot / Stretch / Orbit` 这种可交付体系。
- 对车厂来说，Boston Dynamics 最值得学的是：
  - 先把高 ROI 场景产品化。
  - 再把 fleet software、service、training、support 做成标准能力。
  - 最后才把 humanoid 纳入同一企业软件和运维体系。
- 长城如果做 humanoid，也不该只盯“像不像人”，而要直接问：
  - 能不能进现有工位。
  - 能不能接 MES / WMS / EAM。
  - 能不能做远程运维、任务编排和故障闭环。

## 待验证问题

- Atlas 从 Hyundai 早期 field testing 走向更广泛部署的节奏。
- Atlas 的 unit economics、服务成本与维护频率何时能接近企业接受区间。
- Boston Dynamics 能否把 Spot / Stretch 已验证的交付能力平滑迁移到 Atlas。

## 相关页面

- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[10_Wiki/13_Sectors/工业机器人 Industrial Robot｜赛道]]
- [[10_Wiki/13_Sectors/仓储机器人 Warehouse Robotics｜赛道]]
- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/车厂机器人应用案例地图｜专题]]

## 主要来源

- [Boston Dynamics Atlas](https://bostondynamics.com/atlas/)
- [Boston Dynamics Spot](https://bostondynamics.com/products/spot/)
- [Boston Dynamics Orbit](https://bostondynamics.com/products/orbit/)
- [Spot at POSCO](https://bostondynamics.com/case-studies/spot-at-posco/)
- [Stretch at DHL](https://bostondynamics.com/case-studies/stretch-at-dhl/)
- [Stretch at Otto Group](https://bostondynamics.com/case-studies/stretch-enhances-logistics-maintenance-at-otto-group/)


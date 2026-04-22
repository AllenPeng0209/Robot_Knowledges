---
type: scenario
status: active
domain: robotics
sector_focus: [logistics, recycling, industrial-automation]
buyer: [waste-management-company, mrf-operator, municipality]
robot_form: [sorting-robot, conveyor-picking-system, vision-guided-manipulator]
maturity: deployed-sorting-scaling
importance: high
tags: [scenario, robotics, recycling, waste]
updated: 2026-04-16
summary: 废弃物分拣与回收是一个典型的高脏高累高危险场景，AI 视觉加抓取分拣已经进入真实 MRF 设施；它既是具身感知与抓取的高价值训练场，也是极少数能直接用 throughput 和 contamination 证明 ROI 的场景。
sector: logistics-retail-facility
subsector: waste-recycling
task_primitives: [sorting, picking, contamination-detection, quality-control]
environment: [industrial-indoor, dirty, conveyor-based, high-throughput]
budget_owner: [waste-management, facility-operations, municipality]
deployment_maturity: [sorting-m3-m4]
roi_driver: [labor-savings, throughput, purity, contamination-reduction]
data_flywheel_strength: high
safety_complexity: medium
related_players: [amp-robotics, glacier, everestlabs]
---

# 废弃物分拣与回收 Waste Recycling Robotics｜场景

## 场景定义

机器人在 MRF、回收中心和废弃物处理设施中执行材质识别、抓取分拣、污染物剔除、品质控制和末端回收流分类。

## 为什么有需求

- 这是典型的脏、累、危险工位，人员流动率高。
- 输送线节拍固定、任务高频，天然适合机器视觉 + picking。
- 回收行业对 `纯度、throughput、人工替代、污染率` 有直接 KPI，因此 ROI 很容易量化。
- 场景虽然不性感，但非常接近 deployment 级机器人商业化。

## 机器人做什么

- 识别纸、塑料、金属、纸箱、PET、HDPE 和污染物。
- 在输送线高速抓取目标物体。
- 去除 contaminant，提升回收流纯度。
- 对分拣结果做质量抽检和数据记录。
- 与后端打包、压缩和工厂调度系统协同。

## 适合什么机器人形态

- `视觉引导固定抓取系统`：当前最现实的主形态。
- `conveyor-side robotic picker`：与现有分拣线耦合度最高。
- `移动操作机器人`：短期不是主形态，但未来可进入上料、料箱切换和维护任务。
- `人形机器人`：在此场景没有明显形态优势，除非进入杂乱后场和 maintenance。

## 典型任务流与替代动作

- 典型任务流通常是 `物料上带 -> 视觉识别 -> 抓取分拣 -> 投放到对应流 -> 记录产线数据 -> 人工复核异常`。
- 最容易先替代的是 `重复高频的材质抓取` 和 `污染物剔除`。
- 真正值钱的是把人从危险工位移开，同时提升可售回收料纯度。
- 这个场景不是“通用家庭抓取”的 proxy，而是 `industrial dirty manipulation` 的独立高价值路线。

## 数据需求

- 多材质视觉样本、传送带速度、抓取成功率和 missed pick。
- 材质标签、污染标签、混流情况和 downstream purity 数据。
- 班次、产线状态、维护日志和异常停线原因。

## 落地门槛

- 物体形态脏乱、重叠、破碎、反光、污染都会提高识别难度。
- 设备必须长期在粉尘、振动和连续运行环境下稳定工作。
- 客户看的是 `throughput` 和 `uptime`，而不是研究指标。
- 一旦误抓或漏抓累积，经济性会快速变差。

## 买方、预算与 ROI

- 真实买方通常是 `waste management company`、`MRF operator`、`municipality-backed facility operator`。
- 预算来源是 `人工替代`、`回收纯度提升`、`产线 throughput 提升` 和 `安全改善`。
- 关键 KPI 包括 `picks per minute`、`capture rate`、`purity`、`contamination reduction`、`uptime`。
- 这是少数能把机器人价值直接写进运营报表的场景。

## 市场规模与成熟度判断

- 没有像仓储机器人那样统一口径的权威销量数据，但实际 buyer 密度和 ROI 明确。
- 公开案例已经证明 AI sorting system 不再停留在 pilot。
- 因此更适合把该场景理解为 `M3-M4`：部署和复制都已经成立，但行业渗透率仍远未见顶。

## 标杆案例与产业判断

- AMP 的 fully integrated facility 信号很关键，说明机器人已从单工位设备升级为设施级设计变量。
- Glacier 等新玩家代表更轻、更模块化、更易复制的分拣路线。
- 这是一个很容易被低估的“deployment-rich 场景”：不像 humanoid 那么热，但比很多热门场景更接近现金流。
- 对具身抓取研究来说，这里还是一个高价值真实世界 hard-case 矿场。

## 机会判断

这是 A 级场景。对机器人公司来说，它比大多数公共空间服务机器人更务实；对知识库来说，它能补上 `dirty industrial manipulation` 这一块空白。

## 相关页面

- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/01_Warehouse_Fulfillment/仓储拣选与箱体处理 Warehouse Manipulation｜场景]]
- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/03_Facility_Operations/商业清洁与设施运营 Facility Operations｜场景]]
- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[20_Research/21_Theses/机器人应用场景缺口与下一批新增清单｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [AMP first-of-its-kind facility featuring fully integrated AI automation](https://www.amprobotics.com/articles/first-of-its-kind-facility-featuring-fully-integra)
- [WM sustainability report highlighting robotics in recycling operations](https://sustainability.wm.com/downloads/WM_2022_SR.pdf)

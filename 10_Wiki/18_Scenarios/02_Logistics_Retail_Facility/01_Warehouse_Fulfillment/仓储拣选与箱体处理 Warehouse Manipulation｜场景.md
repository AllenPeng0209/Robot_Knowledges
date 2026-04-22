---
type: scenario
status: active
domain: robotics
sector_focus: [mobile-manipulation, warehouse-robotics, humanoid]
buyer: [3pl, ecommerce, retail-distribution, fulfillment-center]
robot_form: [amr-arm, humanoid, picking-system]
maturity: early-deployment
importance: high
tags: [scenario, robotics, warehouse, manipulation]
updated: 2026-04-11
summary: 仓储拣选与箱体处理是移动操作和人形机器人的核心前沿机会，重点不只是会 pick，而是把 WMS、触觉抓取、异常恢复和旺季 SLA 做成闭环。
sector: logistics-retail-facility
subsector: warehouse-fulfillment
task_primitives: [pick-place, tote-transfer, depalletizing, replenishment, exception-recovery]
environment: [warehouse-indoor, semi-structured, high-throughput]
budget_owner: [warehouse-ops, automation-engineering, wms-it]
deployment_maturity: [amr-m5, picking-system-m4, humanoid-m2]
roi_driver: [throughput, labor-substitution, damage-reduction, peak-scaling]
data_flywheel_strength: high
safety_complexity: medium
related_players: [amazon-robotics, agility-robotics, dexterity, hai-robotics]
---

# 仓储拣选与箱体处理 Warehouse Manipulation｜场景

## 场景定义

机器人在仓库和履约中心执行拣选、上架、stow、tote transfer、cart-to-conveyor、de-palletizing、replenishment 和异常货物处理。

## 为什么有需求

- IFR 2025 服务机器人数据中，运输与物流是专业服务机器人最大应用类，2024 年样本供应商销量超过 102,900 台。
- 物流客户已经接受 AMR、货到人、分拣和仓储软件，下一步瓶颈是拿取、放置和处理不规则 SKU。
- Amazon Vulcan 显示，触觉/力反馈和物理数据正在进入真实仓储操作，目标是解决高处、低处和人体工学差的拣选上架任务。
- GXO 与 Agility Robotics 的 Digit 商业部署说明 humanoid RaaS 正在仓储任务中被测试。

## 机器人做什么

- 从 tote、bin、shelf 中 pick item。
- 把商品 stow 到格口、料箱或货架。
- 把 tote 从 AMR、cart 或货架转移到 conveyor。
- 拆垛、码垛、纸箱搬运。
- 处理高处、低处、弯腰、重复伸手的任务。
- 在失败时请求人类接管或重新规划。

## 适合什么机器人形态

- `AMR + arm`：仓储移动操作的主流形态，成本和工程可控。
- `人形机器人`：适合现有仓库为人类设计、需要双臂或类人通道适配的任务。
- `固定拣选系统`：适合 SKU 结构稳定、货流密集的固定工位。
- `专用 depalletizing robot`：适合箱体形态标准、吞吐量要求高的区域。

## 典型任务流与替代动作

- 典型任务流通常是 `接收波次/工单 -> 导航到库位 -> 感知 bin/tote 状态 -> 抓取/放置 -> 转运到下一节点 -> 失败重试或请求接管 -> WMS 回写`。
- 最先成立的动作不是全品类自由拣选，而是 `tote transfer`、`de-palletizing`、`cart-to-conveyor`、`high/low pick`、`单箱搬运`。
- 仓储里真正难的不是导航，而是 `长尾 SKU`、`软包/反光/透明物体`、`共抓`、`挤压空间里的取放`。
- 如果机器人不能稳定处理异常，它就只能是展示设备，无法进真实峰值运营。

## 数据需求

- SKU 图像、尺寸、重量、材质、易碎性、包装变形。
- 抓取点、放置空间、force feedback、失败原因。
- bin state before / after、co-extraction、遮挡和滑落案例。
- 人机协作接管、异常商品、库存差异。
- 与 WMS / OMS / conveyor / AMR fleet 的事件日志。

## 落地门槛

- 长尾 SKU、透明/反光/软包装和不规则包装。
- 吞吐量必须接近人工或系统整体节拍。
- 商品损坏、错拣、漏拣和 inventory accuracy 要可量化。
- 与现有仓储系统集成复杂。
- 旺季弹性、维护 SLA 和多站点复制能力决定采购。

## 买方、预算与 ROI

- 真实买方通常是 `仓储运营负责人 + 自动化工程 + IT/WMS 团队 + 财务`，在 3PL 体系里还会涉及客户 SLA。
- 预算来自 `自动化 CAPEX`、`旺季劳动力替代`、`安全/工伤`、`吞吐能力提升` 和 `空间效率`。
- 关键 KPI 是 `units per hour`、`pick/stow accuracy`、`损坏率`、`人工接管率`、`旺季可扩容性`、`payback period`。
- 在真实仓储里，机器人不是单机生意，而是 `硬件 + 软件 + 站点运维 + 运营承诺` 的组合交付。

## 市场规模与成熟度判断

- 运输与物流是当前专业服务机器人里最强的真实大类，2024 年样本销量超过 `102,900` 台。
- Amazon 2025 年披露其运营网络已部署第 `1,000,000` 台机器人，覆盖 `300+` 设施，说明大规模 robot-native fulfillment 已经存在。
- 仓储 AMR / GTP 已是 `M5`，固定 picking / depalletizing 在部分子场景是 `M4`，humanoid / generalized mobile manipulation 仍在 `M2`。
- 详见 [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]。

## 标杆案例与产业判断

- Amazon 代表的是 `大规模内生系统路线`：机器人不是一个设备，而是整个 fulfillment OS 的一部分。
- Agility Robotics 与 GXO 代表 `RaaS + 指定任务` 路线，更适合对外复制。
- [[10_Wiki/12_Players/08_Service_Logistics_Operators/GreyOrange｜公司]] 代表的是 `warehouse control plane / orchestration layer`，提醒你仓储机器人竞争不只是本体竞争。
- [[10_Wiki/12_Players/08_Service_Logistics_Operators/Hai Robotics｜公司]] 代表的是 `ACR / case-handling / high-density ASRS`，提醒你很多 ROI 最清晰的仓储任务并不需要 humanoid。
- 这一赛道的优胜者大概率不是最会 demo 的公司，而是能把 `SKU 长尾、失败恢复、系统集成、旺季稳定性` 做扎实的公司。
- 仓储场景会持续向制造、零售后场和医院物流外溢，因为它训练的就是通用的 `move + pick + place + recover` 能力。

## 机会判断

这是 S 级场景。它比家庭更结构化，比纯工业更长尾，正好是 physical AI 的价值区间。最值得找的公司不是只会 pick 的公司，而是能把 `视觉 + 触觉 + WMS + failure recovery + RaaS` 连成部署闭环的公司。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[10_Wiki/13_Sectors/仓储机器人 Warehouse Robotics｜赛道]]
- [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]
- [[10_Wiki/12_Players/08_Service_Logistics_Operators/GreyOrange｜公司]]
- [[10_Wiki/12_Players/08_Service_Logistics_Operators/Hai Robotics｜公司]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[20_Research/21_Theses/机器人需求侧外部环境｜专题]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [IFR World Robotics 2025 Service Robots Executive Summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2025_Service_Robots.pdf)
- [Amazon launches a new AI foundation model to power its robotic fleet and deploys its 1 millionth robot](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model)
- [Amazon Vulcan](https://www.aboutamazon.com/news/operations/amazon-vulcan-robot-pick-stow-touch)
- [Agility Robotics Digit at GXO](https://www.agilityrobotics.com/videos/digits-first-day-of-work-at-gxo)

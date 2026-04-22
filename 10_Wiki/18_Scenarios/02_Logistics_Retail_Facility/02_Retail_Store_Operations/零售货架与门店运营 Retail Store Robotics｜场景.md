---
type: scenario
status: active
domain: robotics
sector_focus: [service-robotics, mobile-manipulation, retail]
buyer: [grocery, supermarket, big-box-retail, apparel-retail]
robot_form: [shelf-scanning-robot, mobile-manipulator, service-robot]
maturity: scan-deployed-action-frontier
importance: medium
tags: [scenario, robotics, retail, store-operations]
updated: 2026-04-11
summary: 零售机器人已在货架扫描和库存数字化上验证价值，下一阶段真正的分水岭是能不能从 scan 走到 action，把补货、fronting 和门店执行做成标准产品。
sector: logistics-retail-facility
subsector: retail-store-operations
task_primitives: [shelf-scanning, price-checking, fronting, restocking, task-generation]
environment: [retail-indoor, customer-facing, high-variability]
budget_owner: [store-ops, merchandising, retail-it]
deployment_maturity: [scan-intelligence-m3-m4, action-robot-m1-m2]
roi_driver: [on-shelf-availability, price-accuracy, labor-savings, promo-compliance]
data_flywheel_strength: medium
safety_complexity: medium
related_players: [simbe, brain-corp, sanctuary-ai]
---

# 零售货架与门店运营 Retail Store Robotics｜场景

## 场景定义

机器人在超市、会员店、便利店、家装店和服饰门店执行货架扫描、库存盘点、价格/促销检查、缺货提醒、planogram 合规检查，并逐步扩展到补货、整理和 fronting。

## 为什么有需求

- 线下零售的痛点是库存不准、缺货、价格错误、促销执行差和员工时间被低价值巡店任务占用。
- Simbe 等公司已经把“门店数字化”做成成熟产品，证明门店愿意为准确货架数据付费。
- 前沿机会不是再造一个扫描机器人，而是让机器人从发现问题走向执行动作。

## 机器人做什么

- 多次巡店，扫描 SKU、价格、货位、缺货和摆放。
- 给门店员工生成 prioritized task list。
- 自动补货、拉面、fronting、整理错位商品。
- 与电商拣货、门店库存和供应商协同系统连接。
- 未来可做夜间补货、冷柜检查和高频促销执行。

## 适合什么机器人形态

- `货架扫描机器人`：成熟度最高，主要价值是数据。
- `移动操作机器人`：前沿机会，补齐从 scan 到 action。
- `人形机器人`：只有在门店不改造、任务多样且要操作人类货架时才有意义。

## 典型任务流与替代动作

- 典型任务流通常是 `巡店扫描 -> 识别缺货/错价/错位 -> 生成任务优先级 -> 员工或机器人执行 -> 复扫闭环`。
- 当前最稳的产品是 `发现问题`，比如缺货、价格、planogram、促销执行。
- 下一步才是 `执行动作`，包括 fronting、补货、拉面、冷柜整理、夜间巡店补齐。
- 零售机器人如果只会扫描，价值更像 SaaS + 机器人；如果能稳定补货，才会真正变成 labor technology。

## 数据需求

- SKU 图像、货架位置、planogram、价格标签、促销信息。
- shelf state before / after，缺货、错位、遮挡、过期、损坏。
- 员工处理任务的反馈和耗时。
- 补货动作、抓取失败、商品滑落、顾客干扰。

## 落地门槛

- 门店人流复杂，机器人必须安全避障。
- 商品外观和包装变化频繁。
- 货架操作需要较细致的 grasping 和 placement。
- 线下零售毛利薄，机器人必须证明节省人工或提升销售。
- 很多门店更愿意先买数据系统，不一定马上买操作机器人。

## 买方、预算与 ROI

- 买方通常是 `store operations`、`merchandising`、`retail IT` 和区域门店管理。
- 预算来源主要是 `缺货损失`、`人工巡店成本`、`促销执行损失` 和 `库存准确率提升`。
- 关键 KPI 是 `on-shelf availability`、`price accuracy`、`promotion compliance`、`scan frequency`、`每店每周节省工时`。
- 零售场景里，很多采购先接受“机器人带来更好数据”，再接受“机器人直接做动作”。

## 市场规模与成熟度判断

- 这个场景目前没有统一权威销量分类，更适合用 `已部署门店数`、`多国复制` 和 `客户扩店` 来判断。
- Simbe 披露 Tally 已在 `10` 个国家、近 `5` 打领先零售商中运行；Harmons 在 `5` 店 pilot 后扩到 `17` 店，并公布高毛利高周转品类缺货下降 `20%`。
- 因此 `scan intelligence` 已达到 `M3-M4`，而真正的 `action robot` 仍大致处于 `M1-M2`。
- 详见 [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]。

## 标杆案例与产业判断

- Simbe 代表的是 `store intelligence` 路线，真正价值来自多次巡店和结构化门店数据。
- 零售门店的下一波，不是更酷的机器人外形，而是把 `门店 ground truth` 直接转成执行动作。
- 这个场景很适合移动操作和人形练能力，但不适合拿来做第一阶段高估值叙事，因为毛利和采购逻辑都更保守。
- 如果一家公司能打通 `scan -> tasking -> restock/fronting -> re-scan`，它会比纯扫描更接近 PMF。

## 机会判断

这是 A- 级前沿机会。短期最稳的是 `retail intelligence`，中期机会是 `retail action robot`。如果一家公司能把缺货检测、补货执行和电商履约效率打通，就会比单纯扫描更有价值。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[10_Wiki/13_Sectors/服务机器人 Service Robot｜赛道]]
- [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]
- [[20_Research/21_Theses/前沿机器人应用场景机会｜专题]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [Simbe celebrates 10 years of Tally](https://www.simberobotics.com/resources/insights/celebrating-10-years-of-tally-s-global-impact)
- [Harmons deploys Tally across 17 locations](https://www.simberobotics.com/about/newsroom/harmons-deploys-simbe-s-tally-inventory-robot-in-stores-following-pilot-success)
- [IFR World Robotics 2025 Service Robots Executive Summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2025_Service_Robots.pdf)

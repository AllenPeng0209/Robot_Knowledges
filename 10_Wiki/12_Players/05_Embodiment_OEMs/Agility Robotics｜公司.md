---
type: company
status: active
name_cn: Agility Robotics
name_en: Agility Robotics
category: robot-oem
country: US
sector_focus: [humanoid, logistics-automation, manufacturing-automation, robot-ops]
listed: false
tickers: []
aliases: [Agility, Digit]
tags: [company, robotics, humanoid, digit, logistics]
importance: high
updated: 2026-04-11
summary: Agility Robotics 是当前全球 humanoid 里最接近“商业部署样本”的公司之一，关键不是它讲通用，而是它最早把 Digit 推进了 RaaS、仓储和车厂真实运营。
---

# Agility Robotics｜公司

## 公司定位

- Agility Robotics 是以 `Digit + Agility Arc + RoboFab` 为核心的人形机器人公司，定位非常明确：做进入既有人类工作场所的 work robot。
- 它不是先讲家庭或泛化终局，而是优先切 `物流 / 制造` 里重复、缺工、对 ergonomics 敏感的任务。

## 代表产品

- `Digit`：双足 humanoid，面向物流与制造中的物料搬运、tote handling、线边物流支持等任务。
- `Agility Arc`：云端部署与 fleet management 平台，用于机器人管理、任务编排和系统连接。
- `RoboFab`：位于俄勒冈 Salem 的人形机器人工厂，是 Agility 的量产抓手。

## 主要场景

- [[10_Wiki/18_Scenarios/02_Logistics_Retail_Facility/01_Warehouse_Fulfillment/仓储拣选与箱体处理 Warehouse Manipulation｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/02_General_Line-side/制造业线边操作 Line-side Operations｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/汽车制造机器人应用 Automotive Manufacturing Robotics｜场景]]

## 商业化状态 / 公开部署证据

- `GXO` 是 Agility 最关键的已证实商业化节点。
  - 2024-06-27，Agility 与 GXO 公告称签署 multi-year agreement，明确写为 humanoid 的首个 formal commercial deployment 与首个 RaaS deployment。
  - Agility 后续官方文章披露，Digit 已在 GXO 真实仓内常态工作，并在 commercial deployment 中搬运超过 `100,000 totes`。
- `Mercado Libre`
  - 2025-12-10，官方宣布商业协议，计划将 Digit 导入其德州设施，并探索拉美仓储网络的后续 use cases。
- `Toyota Motor Manufacturing Canada`
  - 2026-02-19，Agility 官方宣布在成功 pilot 后签署商业协议，计划在制造、供应链与物流操作中部署 Digit。
- `RoboFab`
  - 官方披露 RoboFab 峰值可达 `10,000 robots / year`，代表其量产逻辑已从实验室样机阶段进入工厂化阶段。
- 需要区分：
  - `已证实`：GXO 商业部署、Mercado Libre 商业协议、Toyota Canada 商业协议、RoboFab 量产设施。
  - `仍待验证`：这些部署是否会快速扩成大规模、多站点、多工种复制。

## 为什么它是 benchmark

- 它是 humanoid 里最明确从 `pilot -> commercial agreement -> RaaS -> factory scale-up` 连起来的公司之一。
- 它的路线非常现实：先做 constrained workflow，不把“通用”写成“什么都能做”。
- 它把 `安全、认证、可部署性、工厂化` 放在与模型同等重要的位置，这比只看 demo 更接近产业真相。

## 对长城的启发

- 车厂如果要做 humanoid，Agility 是最应该重点 benchmark 的对象之一，因为它已经公开进入汽车制造场景。
- 最值得学的不是“Digit 长什么样”，而是它的方法：
  - 先切 `tote / 箱体 / 物料流` 这种高频、重复、低语义复杂度任务。
  - 用 `RaaS + 场景集成 + Agility Arc` 做交付闭环。
  - 再逐步扩展到更多制造与物流任务。
- 对长城来说，真正要问的是：
  - 哪些线边物流任务能先变成 `Digit-like` 场景。
  - 是否要同步建设自己的 `robot ops / 调度 / 站点集成` 层。
  - 是否要先跑 `商用协议 + 限定工位`，而不是一开始追求全厂泛化。

## 待验证问题

- GXO 之外的多客户复制速度。
- Toyota / Mercado Libre 的部署规模和持续工时。
- Digit 在更复杂制造节拍下的稳定性、intervention rate 和维护成本。

## 相关页面

- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[10_Wiki/13_Sectors/仓储机器人 Warehouse Robotics｜赛道]]
- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/判断车厂是否真正入局机器人｜专题]]
- [[20_Research/21_Theses/长城汽车机器人场景组合与优先级｜专题]]

## 主要来源

- [Humanoid Solutions | Agility](https://www.agilityrobotics.com/products)
- [Digit Deployed at GXO in Historic Humanoid RAAS Agreement](https://www.agilityrobotics.com/content/digit-deployed-at-gxo-in-historic-humanoid-raas-agreement)
- [GXO Signs Industry-First Multi-Year Agreement with Agility Robotics](https://www.agilityrobotics.com/content/gxo-signs-industry-first-multi-year-agreement-with-agility-robotics)
- [Mercado Libre and Agility Robotics Announce Commercial Agreement](https://www.agilityrobotics.com/content/mercado-libre-and-agility-robotics-announce-commercial-agreement)
- [Agility Robotics Announces Commercial Agreement with Toyota Motor Manufacturing Canada](https://www.agilityrobotics.com/content/agility-robotics-announces-commercial-agreement-with-toyota-motor-manufacturing-canada)
- [Opening RoboFab: World’s First Factory for Humanoid Robots](https://www.agilityrobotics.com/content/opening-robofab-worlds-first-factory-for-humanoid-robots)


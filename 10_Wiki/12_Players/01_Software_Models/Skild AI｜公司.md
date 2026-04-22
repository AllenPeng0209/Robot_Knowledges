---
type: company
status: active
name_cn: Skild AI
name_en: Skild AI
category: startup
country: US
sector_focus: [robot-foundation-model, robot-policy, embodied-ai, teleoperation, general-purpose-robotics]
listed: false
tickers: []
aliases: [Skild, Skild Brain, omni-bodied brain]
tags: [company, robotics, foundation-model, policy, embodied-ai]
importance: high
updated: 2026-04-11
summary: Skild AI 是机器人 foundation model / omni-bodied policy 路线的代表公司之一，强在跨本体泛化和数据飞轮叙事，但公开可验证的规模化 deployment 仍明显少于其合作与融资声量。
---

# Skild AI｜公司

## 公司定位

- Skild AI 的定位不是本体厂，而是 `robot foundation model / omni-bodied policy` 公司。
- 它的核心主张是：一套脑可以覆盖 `quadruped / humanoid / tabletop arm / mobile manipulator` 等不同本体，而不是为每个机器人单独做一套控制栈。
- 它更像 `policy layer` 和 `data flywheel company`，而不是已经证明大规模交付的机器人 OEM。

## 为什么重要

- Skild 是当前最典型的 `one brain, many bodies` 路线样本之一，适合判断机器人基础模型是否真的能跨本体复用。
- 它把 `model、simulation、teleoperation、real-world deployment` 绑成一个闭环，这比只做 demo 的公司更接近产业化逻辑。
- 它的公开合作对象包含 `ABB Robotics、Universal Robots、NVIDIA、Foxconn`，说明这条路线已经开始进入工业伙伴协同阶段。
- 但它的公开证据仍以 `合作公告 + 公司自述 + demo/试点` 为主，离可审计的大规模 deployment 还有距离。

## 模型 / 技术路线

- Skild Brain 是其核心模型名，官方表述为 `omni-bodied` robot foundation model。
- 其公开技术路线可以拆成三层：
  - `高层 policy`：处理任务理解、导航、操作策略。
  - `低层 policy`：把高层指令转成 joint angles / motor torques。
  - `部署适配`：通过 fine-tuning 和 distillation 适配具体本体与现场需求。
- 官网和博客强调它并不把自己限定在某一种机器人形态上，而是做可以迁移到更多任务和更多 body form 的统一模型。

## 数据与训练

- 官方公开强调三类主要数据源：
  - `internet videos`，用于大规模预训练和语义迁移。
  - `large-scale simulation`，用于生成物理经验和提升 sim-to-real。
  - `teleoperation / real-world deployments`，用于 post-training 和现场适配。
- Skild 还公开强调从 human videos 学习，并把这视为解决 robotics data shortage 的核心方式之一。
- NVIDIA case study 里，Skild 公开把 `Isaac Lab / Isaac Sim / Cosmos` 当作训练和合成数据的重要底座。
- 这条路线的关键不是单点算法，而是 `数据来源多样化 + 可持续追加部署数据` 的飞轮。

## 商业化与合作证据

### 研究前沿

- 2025-07 的公司博客把它描述为 `general-purpose robotic brain`，强调可跨 robots 和 tasks 泛化。
- 2026-03 的公司博客进一步把路线推进到 `ABB Robotics、Universal Robots、MiR、NVIDIA、Foxconn` 的工业合作组合。
- 2026-03 的 NVIDIA case study 继续把 Skild 放在 `omni-bodied intelligence through simulation` 的前沿位置。

### 合作信号

- Skild 官网和博客公开写到其目标应用包括 `security/inspection`、`mobile manipulation`、`autonomous packing`。
- 2026-01 的 Series C 博客公开宣布 `1.4B` 融资，并写到战略投资者包括 `NVIDIA / Jeff Bezos / LG / Schneider Electric / CommonSpirit / Salesforce Ventures` 等。
- 2026-03 的合作公告称将与 ABB / UR / MiR 协同，把 Skild Brain 推向工业机器人产品组合与生产环境。

### 真实 deployment 证据

- 公开可验证的真实 deployment 证据仍有限，主要是公司对外披露的 `production environments`、`factory lines` 和 `partner deployments`。
- 目前更像是 `合作进入生产场景`，而不是已经有大量第三方可独立核实的多客户 fleet 证据。
- 对这家公司应保持的态度是：`技术前沿强，部署证据仍在累积`。

## 对长城 / 车厂的启发

- Skild 对长城最有价值的地方不是采购，而是 benchmark `模型抽象层` 和 `多本体数据层`。
- 如果长城未来要同时覆盖 `工厂、仓储、巡检、家庭/服务` 等不同 body form，Skild 的路线值得用来评估：
  - 一套 policy 是否能跨本体复用。
  - 数据接口和安全边界是否足够清晰。
  - 现场部署数据能否持续回流训练。
- 但短期内它不应被当成“成熟可交付供应商”，更适合当作 `策略公司 / model layer` 参考。

## 关键风险与待验证

- `跨本体泛化` 的真实稳定性，是否能在更多现场保持。
- `真实客户数量、站点数量、活跃工时、intervention rate` 是否有更独立的公开验证。
- 数据飞轮是否会被少数合作伙伴绑定，导致外部复用能力不足。
- 工业伙伴合作是否只是试点，还是已经进入可复制的商业部署。

## 相关页面

- [[10_Wiki/13_Sectors/具身智能 Embodied AI｜概念]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/GR00T｜方法]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人大模型合作战略｜专题]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人数据公司商业模式与机会｜专题]]

## 主要来源

- [Skild AI](https://www.skild.ai/)
- [Building the general-purpose robotic brain](https://www.skild.ai/blogs/building-the-general-purpose-robotic-brain)
- [Announcing Series C](https://www.skild.ai/blogs/series-c)
- [The Reindustrial Revolution: Partnering with ABB Robotics, Universal Robots, and NVIDIA](https://www.skild.ai/blogs/reindustrial-revolution)
- [Skild AI: Pioneering Omni-Bodied Intelligence Through Simulation](https://www.nvidia.com/en-us/case-studies/skild-ai/)

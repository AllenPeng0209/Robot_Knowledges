---
type: company
status: active
name_cn: Physical Intelligence
name_en: Physical Intelligence
category: startup
country: US
sector_focus: [robot-foundation-model, vla, robot-policy, embodied-ai, teleoperation]
listed: false
tickers: []
aliases: [PI, π, pi0, pi0.5, pi0.6, openpi]
tags: [company, robotics, foundation-model, vla, policy, embodied-ai]
importance: high
updated: 2026-04-11
summary: Physical Intelligence 是当前最清晰的 robot foundation model / VLA / policy company benchmark 之一，优势在模型路线、开源节奏和 partner case studies，但它仍不是已被大规模 deployment 证明的整机厂。
---

# Physical Intelligence｜公司

## 公司定位

- Physical Intelligence 的定位是 `robot foundation model / VLA / policy` 公司，不是本体厂。
- 它想做的是一个可复用的 `physical intelligence layer`，让第三方机器人像接 API 一样接入基础动作智能。
- 它比很多机器人公司更接近 `模型公司`，而不是 `硬件公司`。

## 为什么重要

- PI 是当前最值得长期跟踪的 `general-purpose robot policy` benchmark 之一。
- 它把 `VLM backbone + action head + fine-tuning + online RL` 这条线讲得最清楚，也最像一个可持续迭代的研究到产品平台。
- 它的公开策略不是单点 demo，而是持续发布 `π0 / π0.5 / π0.6 / π*0.6` 等模型与方法，并尝试把模型开放给外部开发者和合作伙伴。
- 它的重要性在于：如果机器人基础模型要形成产业平台，PI 是最接近“机器人版 API layer”的公开样本。

## 模型 / 技术路线

- `π0` 是其第一代 generalist policy，核心是把视觉、语言和动作统一到一个可微调的控制模型中。
- `π0.5` 继续推进 open-world generalization。
- `π*0.6` 和 2026 年的 RL work 更强调 `learn from experience`、在线强化学习和精细操作阶段的快速适配。
- 2026-03 的 `Precise Manipulation with Efficient Online RL` 进一步把 `RL token` 做成一个轻量接口，让局部精细阶段可以快速用少量数据适配。

## 数据与训练

- `π0` 官方明确写到使用：
  - `Internet-scale vision-language pre-pretraining`
  - `Open X-Embodiment / OXE`
  - `own multi-robot datasets`
- `openpi` 公开释放了 `π0` 的代码和权重，并写明可在 `ALOHA`、`DROID` 等平台上做微调和评测。
- 官方还明确说过，某些场景用 `1 到 20 小时` 数据就能完成任务微调，这说明它非常重视 `small-to-medium data fine-tuning`。
- 2026 年的技术更新继续强调 `long-term memory`、`online RL` 和 `human-in-the-loop correction`。

## 商业化与合作证据

### 研究前沿

- 2024-10 的 `π0` 是很清晰的 foundation policy 前沿样本。
- 2025-02 的 `openpi` 把模型、权重和部分推理/微调能力开放出来，形成了更像平台的技术外溢。
- 2026-03 的在线 RL 结果说明 PI 正在把 `model + adaptation` 往更细粒度、更可部署的方向推进。

### 合作信号

- 官方 `The Physical Intelligence Layer` 明确写到其在与公司合作，把模型接到真实机器人硬件上。
- 该文点名了两个非常重要的合作案例：
  - `Weave`：家用洗衣折叠机器人，视频来自真实 laundromat 和 customer site。
  - `Ultra`：工业 AI robots，在美国真实仓库里执行 order packaging。
- PI 官方还明确说过，其模型会随着 partner 数据继续改进，并且会继续与更多 partners 合作。

### 真实 deployment 证据

- `Weave` 和 `Ultra` 的公开材料显示，PI 的模型已经进入真实客户站点和 live deployment 场景。
- 但要注意：这些是 `partner deployment`，不是 PI 自己以整机厂身份交付的 fleet。
- 目前公开可核实的证据更接近 `模型已进入真实现场`，而不是 `PI 自身已大规模商业化出货`。

## 对长城 / 车厂的启发

- PI 最适合作为长城的 `policy layer benchmark`，不是整机供应商 benchmark。
- 如果长城要和模型公司合作，PI 提供了三个关键问题框架：
  - 车厂的 episode data 是否能用于 fine-tune。
  - 数据权属、可迁移性和 on-prem 安全边界怎么设。
  - 模型层和 safety / control / orchestration 层怎么拆分。
- 它也提醒车厂：`VLA / policy` 很强，不代表可以直接替代整套控制系统；真正落地还要依赖任务分解、运动规划、全身控制和安全层。

## 关键风险与待验证

- `π0 / π0.5 / π*0.6` 的泛化能力，是否能在更复杂的汽车与工业任务里稳定复现。
- 真实客户站点的数量、持续运行时长、intervention rate 是否有更充分的外部验证。
- open-source 与商业化之间的边界是否足够清晰，是否会影响车厂合作时的数据权属谈判。
- 这条路线能否从 `research frontier` 真正转成 `reliable deployment product`。

## 相关页面

- [[10_Wiki/13_Sectors/具身智能 Embodied AI｜概念]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/Pi0 Pi05｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/GR00T｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人大模型合作战略｜专题]]

## 主要来源

- [Physical Intelligence](https://www.physicalintelligence.company/)
- [π0: Our First Generalist Policy](https://www.physicalintelligence.company/blog/pi0)
- [Open Sourcing π0](https://www.physicalintelligence.company/blog/openpi)
- [The Physical Intelligence Layer](https://www.pi.website/blog/partner?v=1)
- [Precise Manipulation with Efficient Online RL](https://physicalintelligence.company/research/rlt)

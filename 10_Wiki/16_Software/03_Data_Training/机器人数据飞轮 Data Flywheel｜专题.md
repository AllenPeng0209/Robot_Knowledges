---
type: concept
subtype: topic
status: active
name_cn: 机器人数据飞轮
name_en: Robot Data Flywheel
aliases: [Data Flywheel, Robot Data Flywheel]
tags: [concept, robotics, data, flywheel]
importance: high
updated: 2026-04-14
summary: 机器人数据飞轮不是一句口号，而是把任务部署、数据回流、QA、训练、评估和灰度发布压成闭环的能力系统；真正的壁垒来自飞轮转速和飞轮质量，而不只是数据量。
---

# 机器人数据飞轮 Data Flywheel｜专题

## 定义

机器人数据飞轮是把 `部署任务 -> 数据回流 -> QA -> 训练/后训练 -> 评估 -> 新版本上线 -> 新任务数据` 串成持续改进闭环的系统。

## 为什么重要

- 机器人算法不会因为多看几篇论文就变强。
- 真正的策略提升来自持续回流的真实数据和高质量部署反馈。
- 因此，数据飞轮比单次 dataset、单次 demo、单次发布会更接近长期壁垒。

## 一个真实飞轮至少包含六段

1. `任务部署`
   机器人真的进入工厂、仓库、园区、家庭或实验室。

2. `数据回流`
   回来的是 episode、日志、失败、恢复、接管和环境变化。

3. `数据 QA`
   没有 QA，回流只是原始素材，不是可训练资产。

4. `训练与后训练`
   包括 IL、DAgger、offline RL、world model 和策略微调。

5. `评估`
   必须知道模型到底在哪些场景变强、哪些变弱。

6. `灰度发布`
   让新策略进入部分站点、小流量或小任务集合继续验证。

## 产业上最关键的区别

- `有数据` 不等于 `有数据飞轮`。
- `能采数据` 不等于 `能把数据转成成功率提升`。
- `有 fleet` 也不等于 `飞轮能转起来`。

真正的飞轮要看：
- 数据是否持续回流
- QA 是否稳定
- 模型是否真的提升
- 更新是否能安全上线

## 哪些数据最有价值

- failure / recovery
- intervention
- rare event
- 新物体 / 新工位 / 新布局
- rollout 前后差异数据

普通成功轨迹会逐步商品化，难点数据才会形成飞轮壁垒。

## 当前最值得观察的样本

- RoboCat 证明了模型本身也可以成为数据生成器，构成自改进回路。
- AutoRT 证明了多机器人 orchestration 能显著扩大 “in-the-wild” 数据。
- Amazon DeepFleet 证明了 fleet 层面的数据和模型更新可以直接转成运营效率。
- AGIBOT WORLD 和 Unitree 代表中国 OEM 正在把真实采集、数字孪生和开放训练框架压成自有飞轮。

## 为什么很多公司飞轮转不起来

- 没有真实 deployment
- 没有稳定 QA
- 没有统一数据格式
- 没有回放和 incident review
- 没有版本治理
- 没有明确 KPI

这种情况下，所谓飞轮通常只是“采了很多视频”。

## 对长城的含义

- 长城如果要把机器人做成长期能力，所有试点都必须嵌入数据飞轮，而不是只做 PoC。
- 每个站点都要能回答：
  - 哪些数据回来了
  - 哪些任务提升了
  - 哪些失败反复出现
  - 新版本是否更好

## 相关页面

- [[10_Wiki/16_Software/02_Learning_Methods/Fleet Learning 与 Online Adaptation｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/DAgger Dataset Aggregation｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/强化学习 Reinforcement Learning｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人数据闭环与试点KPI｜专题]]

## 主要来源

- [RoboCat: A Self-Improving Foundation Agent for Robotic Manipulation](https://deepmind.google/research/publications/35829/)
- [RoboCat: A self-improving robotic agent | Google DeepMind](https://deepmind.google/discover/blog/robocat-a-self-improving-robotic-agent)
- [AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents](https://deepmind.google/research/publications/48151/)
- [Amazon launches a new AI foundation model to power its robotic fleet and deploys its 1 millionth robot](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model)
- [AGIBOT WORLD 2026](https://www.agibot.com/article/231/detail/54.html)
- [Unitree UnifoLM-WMA-0](https://github.com/unitreerobotics/unifolm-world-model-action)

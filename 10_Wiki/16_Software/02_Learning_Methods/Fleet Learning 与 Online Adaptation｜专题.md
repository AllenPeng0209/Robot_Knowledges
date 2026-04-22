---
type: concept
subtype: topic
status: active
name_cn: Fleet Learning 与 Online Adaptation
name_en: Fleet Learning and Online Adaptation
aliases: [Fleet Learning, Online Adaptation]
tags: [concept, robotics, software, fleet-learning, online-adaptation]
importance: high
updated: 2026-04-14
summary: Fleet learning 是把多台机器人运行、回放、人工接管和新模型灰度发布串成持续学习系统；online adaptation 则是让策略在新场景和新扰动下持续变得更稳的关键环节。
---

# Fleet Learning 与 Online Adaptation｜专题

## 定义

Fleet learning 指多台机器人共享数据、共享回放、共享模型更新和共享部署经验。Online adaptation 指机器人在部署后，利用新数据、新干预和新环境反馈持续提升策略表现。

## 为什么重要

- 单机 demo 不能形成长期壁垒。
- 真正的产业壁垒来自 `多站点、多机器人、多任务` 的持续学习能力。
- 部署越多，回来的失败样本、接管日志和场景覆盖就越多。

这就是为什么 robot ops 和数据引擎最终会合流。

## Fleet learning 的四层结构

### 1. 运行数据层

- 机器人运行日志
- 任务结果
- 失败/恢复片段
- 人工接管记录

### 2. 回放与诊断层

- replay
- incident review
- telemetry
- observability

### 3. 策略改进层

- corrective data
- DAgger / intervention learning
- offline RL / fine-tuning
- 世界模型与仿真补数

### 4. 部署层

- canary rollout
- OTA
- version gating
- site acceptance

## 它不等于什么

- 不等于“所有机器人实时在线训练”。
- 不等于“在客户现场直接乱试新策略”。
- 不等于“有云平台就叫 fleet learning”。

真正的 fleet learning 必须把 `数据 -> 诊断 -> 策略改进 -> 安全部署` 闭成一圈。

## 最关键的数据

- intervention 片段
- failure / recovery 片段
- rare event
- 新场景 / 新布局 / 新物体
- rollout 前后 A/B 差异

这些数据通常比普通成功轨迹更值钱。

## 为什么 online adaptation 难

- 需要安全闸门。
- 需要版本治理。
- 需要可回滚。
- 需要明确定义“哪些更新允许进生产”。

所以 online adaptation 更多是 `deployment governance` 问题，而不只是训练问题。

## 产业上的现实样本

- Google DeepMind AutoRT 展示了如何用 foundation models 协调多台机器人收集更广的真实世界 episode。
- Fleet-DAgger 展示了如何把有限 supervisor 分配给一支机器人队伍，扩展 corrective data 收集。
- Amazon DeepFleet 证明了 fleet 数据本身就能转化成运营效率，即便它不是 manipulation policy 学习。

## 对长城的含义

- 长城如果后面在工厂、园区、越野和工业户外同时跑多台机器人，必须尽早搭建 fleet learning 视角。
- 要从第一天记录：
  - site
  - 任务成功率
  - intervention
  - 恢复方式
  - 版本号
  - 回滚记录

没有这些，后面不会形成真实在线改进能力。

## 相关页面

- [[10_Wiki/16_Software/02_Learning_Methods/DAgger Dataset Aggregation｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/强化学习 Reinforcement Learning｜方法]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据飞轮 Data Flywheel｜专题]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人 Robot Ops 与 Observability 玩家调查｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人数据闭环与试点KPI｜专题]]

## 主要来源

- [AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents](https://deepmind.google/research/publications/48151/)
- [Shaping the future of advanced robotics | Google DeepMind](https://deepmind.google/discover/blog/shaping-the-future-of-advanced-robotics/)
- [Fleet-DAgger: Interactive Robot Fleet Learning with Scalable Human Supervision](https://proceedings.mlr.press/v205/hoque23a/hoque23a.pdf)
- [Amazon launches a new AI foundation model to power its robotic fleet and deploys its 1 millionth robot](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model)

---
type: concept
subtype: method
status: active
name_cn: DAgger
name_en: Dataset Aggregation
aliases: [DAgger, Dataset Aggregation]
tags: [concept, robotics, software, imitation-learning, dagger]
importance: high
updated: 2026-04-14
summary: DAgger 是把行为克隆从离线示教推进到“边跑边纠正”的关键方法，核心价值不在算法名字，而在它把人工纠正、失败状态和 on-policy 数据重新拉回训练闭环。
---

# DAgger Dataset Aggregation｜方法

## 定义

DAgger 是一种 interactive imitation learning 方法。它先用已有示教训练初始策略，再让机器人自己执行策略，把机器人真正跑到的状态重新交给专家打标签，然后把这些新数据回灌训练。

## 为什么重要

- 纯行为克隆最大的问题是 `covariate shift`。
- 机器人一旦偏离专家轨迹，就会进入训练数据没覆盖过的状态。
- DAgger 的价值，就是把这些真实偏离状态重新拉回数据集。

对机器人来说，这通常比“再多采一些完美示教”更有价值，因为 deployment 里真正致命的往往是偏离、恢复和异常中断。

## 核心机制

1. 先用专家示教训练初始策略。
2. 让当前策略执行任务。
3. 记录机器人真正访问到的状态。
4. 由人类专家或更强 supervisor 在这些状态上给出纠正动作。
5. 把新数据聚合回原数据集，重新训练策略。

关键点不是“重训”，而是 `on-policy correction`。

## 它解决什么问题

- 行为克隆在训练分布外快速崩掉的问题。
- 机器人需要恢复动作、重试动作和边界处理的问题。
- 仅靠离线 demonstration 无法覆盖真实 deployment 偏差的问题。

## 在机器人里的实际变体

- `HG-DAgger / intervention learning`
  人类只在危险或明显错误时介入。

- `ThriftyDAgger`
  只在新颖或高风险状态请求干预，降低人工成本。

- `Fleet-DAgger`
  把多台机器人、有限 supervisor 和队列化纠正放进同一系统，接近真实 robot ops。

## 什么时候该用

- 已经有基础 demonstration，但一上真机成功率明显下滑。
- 任务长时序、容易漂移、容易偏离，比如线边操作、抓放、整理、导航接操作。
- 需要把人工接管和恢复动作变成训练资产。

## 不该神化的地方

- DAgger 不是免费午餐，它把问题从“采 demonstration”变成“如何高质量采 corrective data”。
- 如果没有稳定 supervisor、回放工具和安全闸门，DAgger 很容易把噪声纠正写回数据。
- 对高风险场景，必须和 [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]、回放、远程接管一起看。

## 对数据层的含义

- DAgger 会显著提高失败状态、恢复状态和 intervention 状态的价值。
- 这也是为什么 [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]] 是部署级机器人最该保存的数据。
- 只保留成功轨迹的数据工厂，很难支撑 DAgger 式持续改进。

## 对长城的含义

- 长城如果做工厂与工业户外机器人，不要只记录成功任务，要单独沉淀 `人工接管 -> 纠正动作 -> 二次成功` 这一类 episode。
- 这类数据最适合后续做 DAgger、fleet learning 和 operator assist policy 改进。

## 相关页面

- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/强化学习 Reinforcement Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/Fleet Learning 与 Online Adaptation｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据飞轮 Data Flywheel｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]

## 主要来源

- [A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning](https://arxiv.org/abs/1011.0686)
- [On-Policy Robot Imitation Learning from a Converging Supervisor](https://proceedings.mlr.press/v100/balakrishna20a.html)
- [ThriftyDAgger: Budget-Aware Novelty and Risk Gating for Interactive Imitation Learning](https://proceedings.mlr.press/v164/hoque22a.html)
- [Fleet-DAgger: Interactive Robot Fleet Learning with Scalable Human Supervision](https://proceedings.mlr.press/v205/hoque23a/hoque23a.pdf)

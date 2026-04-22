---
type: thesis
status: active
confidence: high
importance: high
tags: [thesis, robotics, mlops, dataops, rollout]
updated: 2026-04-14
summary: 机器人 MLOps 不是普通 AI MLOps 的照搬，而是 dataset versioning、experiment tracking、model registry、offline gate、canary、rollback、config drift 和 fleet SLA 的组合系统。
---

# 机器人 MLOps、DataOps 与发布治理｜专题

## 问题

机器人从训练、评测到上线，到底需要什么样的 MLOps / DataOps 系统，才能让模型和配置像 serious software 一样被治理。

## 一句话判断

机器人 MLOps 的真正难点，不在训练本身，而在 `版本、数据、评测、发布、回滚、站点差异和事件追溯` 的统一治理。

## 机器人版 MLOps 至少要有八层

| 层级 | 主要职责 |
| --- | --- |
| Data catalog | 数据集、episode、schema、标定文件、来源管理 |
| Dataset versioning | 每次训练到底用了哪批数据 |
| Experiment tracking | 参数、结果、评测和环境留痕 |
| Model registry | 哪个模型可上线、在哪些场地可用 |
| Offline gate | 离线评测不过不能上线 |
| Canary / rollout | 小流量发布、扩量、回滚 |
| Config / map governance | 地图、阈值、工位配置版本治理 |
| Incident feedback | 线上问题回流训练和规则系统 |

## 为什么机器人比普通 SaaS 更难

- 上线对象不只是代码，还有：
  - 模型
  - 配置
  - 地图
  - 传感器标定
  - skill package
  - safety threshold
- 而且每个站点都有自己的环境差异。

## 关键治理原则

### 1. 数据和模型必须一一对应

- 任何一次上线，都应该能回答：
  - 用了哪版数据
  - 哪版训练代码
  - 哪版配置
  - 哪版地图

### 2. 评测必须前置

- 机器人不能只靠“看起来没问题”上线。
- offline gate、canary、rollback 和 safety gate 都必须在同一治理链上。

### 3. 配置漂移和站点漂移要单独治理

- 许多现场问题不是模型变差，而是：
  - 站点光照变了
  - 工位布局变了
  - 相机位置动了
  - 配置被人工改了

## 对长城最重要的判断

- 长城最该自建的不是某个训练框架，而是统一的 rollout governance：
  - dataset / model / config / map registry
  - offline gate
  - canary and rollback
  - incident-linked retraining

## 相关页面

- [[10_Wiki/16_Software/03_Data_Training/机器人数据飞轮 Data Flywheel｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人离线评测 Offline Eval｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人在线评测、Canary 与 Rollback｜专题]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/16_Software/01_Foundation_Models/具身大模型训练与推理栈 Embodied Model Training Inference｜专题]]

## 主要来源

- [MLflow model registry](https://mlflow.org/docs/latest/ml/model-registry/)
- [Weights & Biases artifacts](https://docs.wandb.ai/guides/core/artifacts/)
- [Viam OTA deployment](https://docs.viam.com/manage/software/deploy-software/)

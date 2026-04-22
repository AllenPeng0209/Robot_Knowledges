---
type: concept
subtype: topic
status: active
name_cn: 机器人数据格式
name_en: Robot Data Formats
aliases: [RLDS, LeRobot, Open X-Embodiment, OpenX, Robot Dataset Format]
tags: [concept, robotics, data, dataset-format, lerobot, rlds]
importance: high
updated: 2026-04-10
summary: RLDS、LeRobot 和 Open X-Embodiment 代表机器人数据标准化的不同层次，核心不是格式之争，而是能否把 episode、sensor stream、action 和 metadata 稳定接入训练闭环。
---

# 机器人数据格式 RLDS LeRobot OpenX｜专题

## 定义

机器人数据格式是把真实世界 episode 组织成可训练、可检索、可评估数据资产的规则。它通常要描述 observation、action、reward/success、metadata、task label、episode boundary 和 sensor stream。

## 为什么重要

- 没有标准格式，数据无法跨模型、跨任务、跨公司复用。
- 机器人数据比纯图像数据复杂，因为它同时包含传感器、动作、状态、时间和任务语义。
- 格式标准决定了数据是否能进入 ACT、Diffusion Policy、Pi0 / Pi05、GR00T 等训练流程。
- 对产业来说，格式层越标准，数据公司和整机厂之间越容易交易和协作。

## RLDS

RLDS 是 Google Research 提出的 Reinforcement Learning Datasets 格式，核心结构是 episode 和 step。一个 episode 包含连续 steps，每个 step 可以包含 observation、action、reward、discount、is_first、is_last、is_terminal 等字段。

RLDS 的价值在于它给机器人和强化学习数据提供了通用 episode 语义，但它本身不解决所有机器人视频、多相机和大规模存储问题。

## LeRobot

LeRobot 是 Hugging Face 推动的开源机器人学习工具链。LeRobotDataset v3.0 明确把 tabular data、visual data 和 metadata 分开组织：低维状态和动作进入 Parquet，多相机视频进入 MP4，schema、stats、task、episode offsets 进入 metadata。

这对机器人产业很重要，因为它把“录制数据、上传 Hub、训练策略、流式加载、格式迁移”放到同一生态里。

## Open X-Embodiment

Open X-Embodiment 是跨实验室、跨本体、跨任务的机器人数据集合和模型训练项目。它的重要性不在于提供某一个最终格式，而在于证明跨机器人数据可以训练更通用的 RT-X 类模型，并暴露出 action space、camera setup、task annotation 和 embodiment mismatch 的难题。

## Unitree raw JSON -> LeRobot

宇树公开的 `unitree_lerobot` 提供了一个产业样本：先通过 XR teleoperation 录制原始 episode，目录包含 audios、colors、depths 和 data.json，再转换成 LeRobot 格式，用于 ACT、Diffusion Policy、Pi0 / Pi05、GR00T 等训练验证。

这个流程说明整机厂正在把自有本体数据接入开源训练生态。

## 格式选择原则

- 如果目标是通用 episode 语义，先理解 RLDS。
- 如果目标是开源训练和 Hugging Face 生态，优先跟 LeRobot 对齐。
- 如果目标是跨本体基础模型研究，需要理解 Open X-Embodiment 的数据异构性。
- 如果目标是公司内部数据引擎，需要定义自己的 canonical schema，再做 RLDS / LeRobot / OpenX export。

## 最小 canonical schema

- `episode_id`
- `task_id`
- `task_text`
- `robot_id`
- `embodiment`
- `sensor_config`
- `observation`
- `state`
- `action`
- `timestamp`
- `success`
- `failure_type`
- `intervention`
- `metadata`
- `source_format`
- `converted_format`

## 核心指标

- 格式转换成功率
- episode boundary 准确性
- 多相机和动作时间对齐
- metadata 完整性
- 训练加载速度
- 数据版本可追溯性
- 跨模型复用程度

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，格式标准化决定人形机器人数据能否跨硬件版本复用。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，格式必须同时表达移动、操作、环境状态和任务成功。
- 工业机器人数据格式更容易结构化，家庭服务数据格式更需要自然语言和场景 metadata。

## 相关页面

- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]

## 主要来源

- [RLDS GitHub](https://github.com/google-research/rlds)
- [LeRobotDataset v3.0](https://huggingface.co/docs/lerobot/lerobot-dataset-v3)
- [Open X-Embodiment](https://robotics-transformer-x.github.io/)
- [Unitree unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot)


---
type: concept
subtype: topic
status: active
name_cn: 机器人数据质量与 QA
name_en: Robot Data Quality and QA
aliases: [Robot Data QA, Data Quality, Dataset QA, Human-in-the-loop QA]
tags: [concept, robotics, data, qa, dataset]
importance: high
updated: 2026-04-10
summary: 机器人数据 QA 是把遥操作轨迹变成可训练资产的关键工序，核心检查对象包括同步、校准、标签、失败恢复、格式一致性和训练可用性。
---

# 机器人数据质量与 QA｜专题

## 定义

机器人数据质量与 QA 是围绕 episode、trajectory、sensor stream 和 task label 的质量控制体系。它的目标不是让数据“看起来干净”，而是保证数据能稳定进入训练、评估和部署闭环。

## 为什么重要

- 机器人策略训练对脏数据非常敏感，时间戳错位、动作抖动、相机标定错误都可能直接降低成功率。
- 高质量数据不只是成功轨迹，还包括失败、恢复、人工干预和边界条件。
- 数据 QA 是数据生产公司、OEM 自建数据工厂和开源训练框架之间最容易形成壁垒的环节。
- 对投资和产业判断来说，谁拥有标准化 QA 流程，谁更可能从“采数据团队”升级成“数据引擎公司”。

## QA 分层

- `采集层 QA`：检查相机、深度、力/触觉、IMU、关节状态、末端位姿、语音或文本指令是否同步。
- `episode 层 QA`：检查 episode 是否完整、是否有明确起止、是否包含成功/失败/中断原因。
- `任务层 QA`：检查任务描述、子任务边界、目标物体、环境条件和操作步骤是否一致。
- `格式层 QA`：检查数据是否能稳定转换到 LeRobot、RLDS、Open-X 或公司内部 schema。
- `训练层 QA`：检查数据进入 DataLoader 后是否有缺帧、shape mismatch、归一化异常和动作尺度错误。
- `评估层 QA`：检查 train/val/test 切分是否泄漏，评估集是否覆盖真实部署难例。

## 关键指标

- 时间戳漂移和帧丢失率
- 多相机与动作状态同步误差
- 标定误差和坐标系一致性
- episode 完整率
- 成功/失败/恢复标签准确率
- 训练加载成功率
- 数据版本可追溯性
- 同一任务不同操作员之间的一致性

## 数据 QA 的标准流程

1. 采集前定义任务、传感器、动作空间和成功标准。
2. 采集中实时检查同步、帧率、网络延迟和遥操作质量。
3. 采集后自动跑格式校验、缺帧检测、轨迹平滑度检测和异常动作检测。
4. 人工复核失败、中断、恢复、碰撞、物体滑落等关键片段。
5. 转换成训练格式后跑 smoke training 和 replay visualization。
6. 每次模型训练后反向记录哪些数据片段贡献了失败或改进。

## 技术路线分歧

- 一类团队把 QA 当标注外包，主要做视觉框、分割和人工审核。
- 一类团队把 QA 当机器人训练基础设施，关注 episode schema、动作同步、失败标签和训练可用性。
- 后者更接近 embodied AI 的长期壁垒，因为机器人数据最终要通过 policy success rate 验证。

## 产业链玩家

- Scale AI 代表更广义的数据标注、3D/LiDAR、human-in-the-loop QA 基础设施。
- OBayData、Polyborg AI 这类公司更贴近机器人真实世界 episode、格式交付和 QA 工作流。
- AGIBOT 和 Unitree 代表 OEM 自建数据闭环，QA 直接服务自己的模型训练。
- LeRobot v3 把 Parquet、MP4、metadata、stats 和 episode offsets 标准化，降低了格式层 QA 的工程摩擦。

## 成本与瓶颈

- QA 成本会随传感器数量、任务复杂度和本体自由度上升。
- 人形机器人比桌面机械臂更难 QA，因为全身动作、手部操作、视觉、平衡和接触都在同一 episode 中耦合。
- 纯人工 QA 不可扩展，纯自动 QA 又容易漏掉语义错误；长期需要自动规则、模型审核和人工抽检结合。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，数据 QA 是从 demo 走向部署的基础设施。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，QA 要同时覆盖导航、抓取、环境交互和任务完成。
- 工业机器人数据 QA 更容易标准化，但开放家庭/服务场景的 QA 难度更高，也更有壁垒。

## 相关页面

- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]
- [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]]

## 主要来源

- [LeRobotDataset v3.0](https://huggingface.co/docs/lerobot/lerobot-dataset-v3)
- [Scale AI](https://scale.com/)
- [AGIBOT WORLD 2026](https://www.agibot.com/article/231/detail/54.html)
- [Unitree unitree_lerobot](https://github.com/unitreerobotics/unitree_lerobot)


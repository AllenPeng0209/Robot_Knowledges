---
type: company
status: active
name_cn: OBayData
name_en: OBayData
category: robot-data-factory
country: Hong Kong / United States / China
sector_focus: [embodied-ai, teleoperation, egocentric-data, dataset-qa]
importance: high
listed: false
tickers: []
aliases: [New Oriental Bay, New Oriental Bay Ltd.]
tags: [company, robotics, data-engine, teleoperation]
updated: 2026-04-10
summary: OBayData 是面向 agentic AI、embodied robotics 和 foundation model 的训练数据公司，核心卖点是 APAC 真实场景执行、格式原生交付和专家驱动 QA。
---

# OBayData｜公司

## 公司定位

OBayData 是机器人和 agentic AI 训练数据公司，面向 embodied AI 提供 egocentric video、UMI gripper data、teleoperation recordings、hand pose + SLAM trajectories 等数据产品。它自称不转售公开数据，而是按客户模型需求 co-design、collect、validate、deliver。

## 为什么重要

- 它是少数公开把 LeRobot、RLDS、MCap、HDF5、Zarr 等格式写进 robotics data 交付的公司。
- 其定位不是单纯标注公司，而是“从任务规格到数据交付”的 full-stack data pipeline。
- APAC 真实场景执行能力可能成为成本和场景覆盖优势，尤其是酒店、工厂、厨房、仓储。
- 它覆盖 agentic trajectories 和 physical AI，两类数据都可能成为未来机器人 VLA / agent policy 训练入口。

## 核心产品与路线

- Egocentric human demonstration data。
- UMI / teleop robotic data。
- Hand pose + SLAM trajectories。
- Agentic trajectories 和 eval benchmark。
- LeRobot / RLDS / HDF5 / Zarr / HuggingFace 格式交付。

## 商业模式

- `Co-design data project`：与客户 ML 团队定义 task spec、annotation schema、quality rubric 和 acceptance criteria。
- `Pilot batch`：小批量数据验证模型反馈，再扩到 production volume。
- `Custom data delivery`：按客户 native format 交付，而不是只给通用标注结果。
- `Expert network`：用机器人、软件、医学、金融等 domain experts 替代普通 crowd workers。
- `Secure delivery`：通过 NDA、DPA、PII redaction、S3-compatible export 和 IP assignment 服务企业客户。

## 能力拆解

- `真实采集`：酒店、工厂、厨房、仓储等真实环境。
- `格式能力`：LeRobot、RLDS、MCap、HDF5、Zarr。
- `QA 能力`：自动校验 + 人类专家复核。
- `专家网络`：公开称有 200+ domain experts 和 30+ university partners。
- `合规交付`：美国实体、香港总部、APAC 执行和企业合同框架。

## 优势

- 直接贴近机器人训练格式，降低客户二次清洗成本。
- 真实场景数据比纯模拟数据更适合接触、遮挡、光照和人类行为复杂的任务。
- 可同时服务 embodied AI、agentic AI 和 foundation model 数据需求。
- 如果能形成复购型数据项目，商业模式比一次性 dataset 更健康。

## 短板

- 公开资料主要来自公司官网，需要客户案例和模型提升指标进一步验证。
- 自称支持 NVIDIA NeMo、LeRobot、GR00T 等，不应等同于官方战略合作。
- APAC 跨境数据交付需要持续关注隐私、出口合规和客户数据安全。
- 如果 OEM 自建数据工厂，OBayData 可能更多服务冷启动和非核心任务。

## 关键观察

OBayData 的机会在于成为 `robotics data pipeline contractor`，而不是简单数据标注供应商。它最值得验证的是：数据是否真的能直接进入客户训练栈并提升模型指标。

## 待验证问题

- 是否有公开 robotics 客户或匿名 success metric。
- 每个 pilot batch 的平均交付周期和通过 QA 的有效 episode 成本。
- 失败/恢复/干预数据是否系统记录。
- 是否能支持真实机器人 teleop，而不只是 UMI 或人类第一视角示教。

## 相关页面

- [[10_Wiki/11_Maps/机器人数据生产公司地图｜地图]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人数据公司商业模式与机会｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据格式 RLDS LeRobot OpenX｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]

## 主要来源

- [OBayData](https://www.obaydata.com/)


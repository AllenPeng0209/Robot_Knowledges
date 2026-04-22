---
type: thesis
status: active
confidence: medium
time_horizon: 2-5年
importance: high
tags: [thesis, robotics, humanoid, bom]
updated: 2026-04-10
summary: 人形机器人的 BOM 压力主要集中在关节、传动、手部、算力、电池、位置反馈和连接可靠性，真正决定降本速度的是设计简化、良率、测试与量产。
---

# 人形机器人 BOM 与成本结构｜专题

## 问题

人形机器人的成本主要压在哪些模块，哪些环节是降本关键，又会如何反过来决定价值分配和可部署性。

## 结论

- 当前人形 BOM 的主成本池通常仍在关节与传动，其次是手部、算力、电池、结构件与传感器，而不是大模型本身。
- 决定降本斜率的关键不是“多聪明”，而是“同样性能下能否减少零件数、提高良率、简化装配和降低维护”。
- 能同时做硬件垂直整合、软件调优和制造爬坡的玩家，最有机会先把单位经济性跑顺。

## 2026-04-10 补充：执行器与手部是上游第一价值池

Schaeffler 2026 humanoid 官方材料给出一个可用的 BOM 拆解框架：rotary actuator integration 约 25%，linear actuator integration 约 30%，dexterous hand 约 20%，AI-chip & computing 超过 10%。不同整机设计会不同，但这个框架足以说明 [[10_Wiki/15_Hardware/机器人关节模组 Robot Joint Module｜系统]]、[[10_Wiki/15_Hardware/行星滚柱丝杠 Planetary Roller Screw｜零部件]]、[[10_Wiki/15_Hardware/无框力矩电机 Frameless Torque Motor｜零部件]]、[[10_Wiki/15_Hardware/力矩传感器 Torque Sensor｜零部件]]、[[10_Wiki/15_Hardware/编码器与位置反馈 Encoder｜零部件]] 和 [[10_Wiki/15_Hardware/连接器与线束 Connectivity｜零部件]] 是上游第一价值池和可靠性底座。

对 [[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]] 供应链来说，不能把网传名单当事实；应按 [[20_Research/21_Theses/特斯拉 Optimus 供应链深度调查｜专题]] 的证据等级处理。当前可以确认的是 Tesla 的量产设计和供应链 readiness，不能确认具体中国供应商已被定点。

## 论据

- **BOM 结构**：
  关节模组是核心成本池，而 [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]] 里又叠加了电机、驱动、编码器和 [[10_Wiki/15_Hardware/谐波减速器 Harmonic Reducer｜零部件]] 等传动部件。再往上看，[[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]] 是高弹性能力项，但也常是高争议成本项。
- **上中下游结构**：
  上游是零部件、材料、算力板卡和软件基础设施；中游是整机设计、关节集成、标定与制造；下游是部署、维护和运营。BOM 虽然发生在硬件层，但最终决定的是整机交付价和下游 TCO。
- **瓶颈不是单一价格，而是系统复杂度**：
  关节数量越多、自由度越高、标定越复杂，良率和维护就越差。很多时候拖慢部署的不是单件贵，而是整机装配、热管理、线束和可靠性验证成本太高。
- **软件能影响 TCO，但很难直接改写 BOM**：
  [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]、[[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]] 和 [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]] 更像是放大硬件效率、降低集成摩擦和维护成本的工具，而不是直接替代关键物料。
- **玩家差异会首先反映在成本结构上**：
  [[10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司]] 更值得看降本和产品化速度，[[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]] 更值得看垂直整合和制造外溢，[[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]] 则更偏系统叙事与平台协同。

## 反论据

- 如果准直驱、无减速器或更高集成度关节快速成熟，现有传动成本结构可能被重写。
- 如果下游场景价值足够高，当前偏高的 BOM 也可能被接受，尤其在替代稀缺人工的工位。
- 如果通用模型显著降低人工示教与运维成本，软件层在总拥有成本中的占比会更快上升。

## 我当前判断

- 未来一段时间，人形先卷的不是“最像人”，而是“谁能把高频能力做进更低 BOM”。
- 灵巧手、超高自由度和高端感知会继续是能力上限的来源，但不是所有场景的首要采购理由。
- 从投资和产业链角度看，BOM 视角比 demo 视角更能解释谁有希望先跑出真实交付。

## 什么会让我改观

- 有玩家证明高自由度手部和复杂上肢结构在多个场景里带来显著商业回报。
- 关节、减速器和驱动快速商品化，导致硬件差异缩小而软件差异放大。
- 量产数据表明本体维护成本下降速度快于预期，BOM 不再是主要约束。

## 相关页面

- [[10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题]]
- [[10_Wiki/11_Maps/机器人硬件总纲｜地图]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]
- [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]]
- [[10_Wiki/15_Hardware/机器人关节模组 Robot Joint Module｜系统]]
- [[10_Wiki/15_Hardware/谐波减速器 Harmonic Reducer｜零部件]]
- [[10_Wiki/15_Hardware/行星滚柱丝杠 Planetary Roller Screw｜零部件]]
- [[10_Wiki/15_Hardware/无框力矩电机 Frameless Torque Motor｜零部件]]
- [[10_Wiki/15_Hardware/力矩传感器 Torque Sensor｜零部件]]
- [[10_Wiki/15_Hardware/编码器与位置反馈 Encoder｜零部件]]
- [[10_Wiki/15_Hardware/连接器与线束 Connectivity｜零部件]]
- [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]]
- [[10_Wiki/11_Maps/机器人零部件与上游供应链地图｜地图]]
- [[20_Research/21_Theses/特斯拉 Optimus 供应链深度调查｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]]
- [[10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司]]

## 主要来源

- 当前以整机公开资料、产品页和产业链判断为主，待后续补充更多拆机和 BOM 细分数据。
- [Schaeffler: Humanoids at Schaeffler](https://www.schaeffler.com/remotemedien/media/_shared_media_rwd/08_investor_relations/presentations/20260205_humanoids_at_schaeffler.pdf)
- [[10_Wiki/11_Maps/机器人硬件总纲｜地图]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]

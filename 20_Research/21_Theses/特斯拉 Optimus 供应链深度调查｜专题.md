---
type: thesis
status: active
confidence: medium
time_horizon: 0-5年
importance: high
tags: [thesis, tesla, optimus, robotics, supply-chain, components]
updated: 2026-04-10
summary: Tesla Optimus 供应链目前不能按网传名单直接确认，应拆成 Tesla 官方确认的量产节奏、上游公司官方确认的机器人能力、以及市场强线索三层；真正最值钱的是执行器、传动、传感器、手部和量产测试体系。
---

# 特斯拉 Optimus 供应链深度调查｜专题

## 问题

Tesla Optimus 如果进入量产，会拉动哪些上游零部件；哪些公司最可能受益；哪些信息已被官方材料支持，哪些只是市场传闻；长城汽车布局机器人时该怎么借鉴。

## 一句话判断

Optimus 供应链不能按“网传 Tesla 供应商名单”理解。正确方法是看三层：Tesla 官方确认的量产节点与垂直整合方向，上游公司官方披露的机器人零部件能力，以及产业研究反复指向但未被定点公告确认的强线索。

## Tesla 官方确认了什么

Tesla Q4/FY 2025 update 中，和 Optimus 供应链直接相关的信息是：

- Tesla 将自身定位从硬件车企转向 `physical AI company`。
- Tesla 表示 autonomous vehicles 和 humanoid robots 的方法类似，都是系统层面识别限制因素，并用 batteries、power electronics、inverters、software、AI silicon 等 bespoke and scalable solutions 优化成本、功能、效率和安全。
- Tesla 披露 California Optimus 产线处于 construction。
- Tesla 计划在 Q1 2026 展示 Optimus Gen 3，称其包含从 2.5 版升级而来的最新手部设计。
- Tesla 称 Gen 3 是 first design meant for mass production。
- Tesla 称首条 production line 准备中，包括 supply chain readiness；计划 2026 年底前 start of production，远期规划年产能 100 万台。

重要边界：

- Tesla 没有公开 Optimus 完整 BOM。
- Tesla 没有公开 Optimus 供应商名单。
- Tesla 没有公开各关键零件的定点供应商、份额、价格和交付节奏。

## Optimus BOM 拆解框架

| 模块 | 子零件 | 可能价值 | Tesla 供应链状态 |
| --- | --- | --- | --- |
| 旋转执行器 | 无框力矩电机、减速器、编码器、驱动器、轴承、力矩传感器 | 高 | Tesla 自研设计概率高；外部上游供应商未公开 |
| 线性执行器 | 行星滚柱丝杠、轴承、力/位移传感器、电机、伺服驱动 | 高 | 被市场重点追踪；供应商未被 Tesla 官方确认 |
| 灵巧手 | 微型电机、微型丝杠、腱绳、触觉、指关节、手腕/前臂传动 | 高 | Tesla 官方确认 Gen 3 有最新 hand design；供应链未公开 |
| 传感器 | 视觉、IMU、编码器、力/力矩、触觉 | 中高 | Tesla 强视觉路线，但接触任务仍需要力觉/触觉 |
| 结构件 | 机身、壳体、腿足结构、足部减震、线束、连接器 | 中 | 车身/汽车 Tier 1 能力可迁移，供应商未公开 |
| 算力/主控 | AI silicon、MCU、边缘推理、通信 | 中高 | Tesla 自研能力最强，外部供应商机会相对小 |
| 电池/电源 | 电池包、BMS、热管理、线束 | 中 | Tesla 电池/电源垂直整合强，外部机会在局部材料和组件 |
| 制造测试 | 装配线、寿命测试、标定、质量检测、MES | 高但常被低估 | Tesla 自建产线强，但设备/工装仍可能外采 |

## 供应链证据矩阵

| 公司 | 供应链位置 | 证据等级 | 已确认事实 | Tesla 关系判断 |
| --- | --- | --- | --- | --- |
| Tesla internal | 整机、AI silicon、软件、主控、产线、系统集成 | A | 官方披露 vertical integration、Optimus 产线 construction、Gen 3 mass production design | 已确认核心系统主导方 |
| [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/三花智控 Sanhua｜公司]] | electromechanical actuators、热管理、汽车 Tier 1 | B/C | 年报披露 bionic robotics electromechanical actuators 全系列 R&D、样品和海外产能部署 | 强候选，但 Tesla Optimus 定点未确认 |
| [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/拓普集团 Tuopu｜公司]] | linear/rotary actuator、结构件、传感器、足部减震 | B/C | 官网披露 Robot Actuator Division，产品包括 linear actuator system、rotary actuator system、mechanical arm system | 强候选，但 Optimus 定点未确认 |
| [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/绿的谐波 Leaderdrive｜公司]] | 谐波减速器、旋转关节、行星滚柱丝杠、一体化直线关节 | B/C | 年报披露移动机器人旋转关节、线性执行器、行星滚柱丝杠研发 | 关键上游候选，Tesla 定点未确认 |
| [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/五洲新春 Wuzhou Xinchun｜公司]] | 轴承、行星滚柱丝杠、微型滚珠丝杠 | B/C | 年报披露重点建设滚珠丝杠、行星滚柱丝杠产线，并提示销售占比小、行业早期 | 丝杠候选，Tesla 定点未确认 |
| [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]] | bearings、linear/rotary actuators、sensors、dexterous hand、制造工业化 | A/B | 官方 humanoid presentation 披露完整 motion portfolio、sample orders、serial order、BOM 相关能力 | 全球上游强玩家，Tesla 是否采购未确认 |
| [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/Harmonic Drive｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/Nabtesco｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/双环传动 Shuanghuan｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/中大力德 Zhongda Leader｜公司]] | 谐波、RV、精密减速器、齿轮 | B/C | 工业机器人长期上游强者或国产精密传动候选 | Optimus 是否使用未确认 |
| [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/Rollvis｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/Ewellix｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/THK｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/北特科技 Beite｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/贝斯特 Best Precision｜公司]] | 行星滚柱丝杠、线性运动部件 | B/C | 高端丝杠传统供应商和国产丝杠新进入者 | Optimus 是否使用未确认 |
| [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鸣志电器 MOONS｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/江苏雷利 Leili｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鼎智科技 DINGS Motion｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/步科股份 Kinco｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/雷赛智能 Leadshine｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/Maxon｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/Faulhaber｜公司]] / [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/Kollmorgen｜公司]] | 微型电机、空心杯电机、无框电机、伺服驱动 | B/C | 灵巧手、小型执行器和旋转关节相关能力 | 是否进入 Optimus 未确认 |
| [[10_Wiki/12_Players/13_Components_Sensing_Perception/Bota Systems｜公司]] / [[10_Wiki/12_Players/13_Components_Sensing_Perception/ATI Industrial Automation｜公司]] / [[10_Wiki/12_Players/13_Components_Sensing_Perception/柯力传感 Keli Sensing｜公司]] / [[10_Wiki/12_Players/13_Components_Sensing_Perception/Renishaw｜公司]] / [[10_Wiki/12_Players/13_Components_Sensing_Perception/Heidenhain｜公司]] / [[10_Wiki/12_Players/13_Components_Sensing_Perception/Tamagawa Seiki｜公司]] | 力/力矩、编码器、resolver、IMU | B/C | 力觉、位置反馈和关节诊断能力 | 是否进入 Optimus 未确认 |
| [[10_Wiki/12_Players/14_Components_Structure_Connectivity/TE Connectivity｜公司]] / [[10_Wiki/12_Players/14_Components_Structure_Connectivity/Molex｜公司]] / [[10_Wiki/12_Players/14_Components_Structure_Connectivity/Amphenol｜公司]] | 连接器、线束、自动充电接口 | B | 机器人连接器和严苛环境连接能力 | 是否进入 Optimus 未确认 |

## 为什么执行器是核心

Schaeffler 2026 humanoid presentation 给出一个很有价值的 BOM 视角：rotary actuator integration 约 25%，linear actuator integration 约 30%，dexterous hand 约 20%，AI-chip & computing 超过 10%。即使不同整机设计存在差异，这个框架仍说明上游最该盯的是执行器、传动、手部和传感器。

执行器拆开看：

- `旋转执行器`：encoder、servo drive、frameless torque motor、reducer、bearing、torque sensor。
- `线性执行器`：bearing、encoder、force sensor、frameless torque motor、planetary roller screw、servo drive。
- `灵巧手`：coreless motor、encoder、mini screw、tactile sensor、tendon。

这也解释了为什么汽车 Tier 1 会积极进入机器人：汽车底盘、制动、转向、热管理和电驱的工程能力，与机器人执行器在制造、质量、全球供应和成本控制上高度相似。

## Optimus 可能的供应链结构

### 1. Tesla 自研/主导层

Tesla 最可能自己掌握：

- 整机 architecture。
- AI model / robot policy / perception。
- 主控与 AI silicon。
- 软件、数据闭环和仿真训练。
- 关键执行器设计规范。
- 生产线、测试标准和质量体系。

原因：Tesla 官方反复强调 vertical integration 和 system-level design；如果 Optimus 是长期战略品类，核心接口和关键算法不太可能外包。

### 2. 外部上游能力层

Tesla 即便自研，也需要外部供应链提供：

- 精密加工和批量零件。
- 电机、磁材、轴承、丝杠、传感器、连接器。
- 注塑、压铸、结构件、线束。
- 工装、测试设备和自动化线部分能力。

核心问题不是“谁会不会供 Tesla”，而是“谁能按 Tesla 的成本、良率、交期和跨国供应链要求供货”。

### 3. 多供和本土化层

Tesla Q1 2025 update 在电池材料处提到降低供应风险、关键部件来自至少两个国家的思路。推断到 Optimus，如果量产目标成立，Tesla 大概率也会要求：

- 关键件多供应商。
- 中美/北美/墨西哥/亚洲多地供应。
- 产能先行与快速切换。
- 供应商能配合频繁设计迭代。

这是汽车 Tier 1 比纯机器人零件厂更有优势的地方。

## 最值得跟的上游环节

### 线性执行器与行星滚柱丝杠

为什么重要：

- 膝、肘、踝、部分手臂和腿部动作可能需要大推力、紧凑、长寿命的直线运动。
- 行星滚柱丝杠适合高负载、高精度和抗冲击，但制造一致性难。

核心公司：

- [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/五洲新春 Wuzhou Xinchun｜公司]]
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/绿的谐波 Leaderdrive｜公司]]
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/北特科技 Beite｜公司]]
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/贝斯特 Best Precision｜公司]]
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/Rollvis｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/Ewellix｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/THK｜公司]]。

跟踪指标：

- 样品收入还是量产收入。
- 月产能、良率、寿命测试小时。
- 是否有主机厂定点。
- 是否能做微型丝杠和大负载滚柱丝杠两条线。

### 旋转执行器与减速器

为什么重要：

- 肩、髋、腕、颈、手臂旋转关节需要高扭矩密度、低回差和轻量化。
- 谐波、行星、摆线、准直驱路线都可能在不同部位共存。

核心公司：

- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/绿的谐波 Leaderdrive｜公司]]
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/Harmonic Drive｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/Nabtesco｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/双环传动 Shuanghuan｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/中大力德 Zhongda Leader｜公司]]。

跟踪指标：

- 是否从单独减速器升级为一体化关节。
- 是否能集成电机、编码器、传感器和驱动。
- 冲击寿命、温升和噪声。

### 灵巧手

为什么重要：

- Tesla 官方强调 Gen 3 会包括最新手部设计。
- 手部是从搬运大件进入工具操作、小件处理和通用操作的门槛。

核心公司：

- Tesla internal、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/拓普集团 Tuopu｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/五洲新春 Wuzhou Xinchun｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鸣志电器 MOONS｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/江苏雷利 Leili｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鼎智科技 DINGS Motion｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/雷赛智能 Leadshine｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/兆威机电 Zhaowei｜公司]]、Shadow Robot、DexHand 相关创业公司。

跟踪指标：

- 自由度不等于能力，必须看指尖力、触觉、耐用性、维修成本和真实任务成功率。
- 需要判断是腱绳驱动、微型丝杠、微型电机还是欠驱结构。

### 力/力矩/触觉传感器

为什么重要：

- 操作任务不是只靠视觉；插接、拧紧、搬运、接触式质检都需要力反馈。
- 如果低成本力觉/触觉不能量产，机器人很难可靠进入复杂工位。

核心公司：

- [[10_Wiki/12_Players/13_Components_Sensing_Perception/Bota Systems｜公司]]、[[10_Wiki/12_Players/13_Components_Sensing_Perception/ATI Industrial Automation｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]、[[10_Wiki/12_Players/13_Components_Sensing_Perception/柯力传感 Keli Sensing｜公司]]、[[10_Wiki/12_Players/13_Components_Sensing_Perception/Renishaw｜公司]]、[[10_Wiki/12_Players/13_Components_Sensing_Perception/Heidenhain｜公司]]、[[10_Wiki/12_Players/13_Components_Sensing_Perception/Tamagawa Seiki｜公司]]、XELA Robotics、Touchlab。

跟踪指标：

- 量程、精度、漂移、抗冲击、体积、成本。
- 是否能承受工厂粉尘、油污、冲击和长期振动。

## 对长城汽车的启发

长城不应该只问“谁是 Tesla 供应商”，而应该建立自己的 robot supply-chain intelligence：

- `部件级 benchmark`：同一关节任务对比三花/拓普/绿的谐波/舍弗勒/本体厂自研模组。
- `供应链二供策略`：每个关键零件至少要求主供应商说明二供、替代路线和交付风险。
- `寿命验证`：不是看 demo，而是看关节循环次数、冲击测试、温升、密封、尘水油环境。
- `维修件成本`：机器人商业化后，备件价格和更换时间会直接决定 TCO。
- `接口锁定`：长城应控制 vehicle-robot interface、factory-robot interface 和 episode data，而不是被某个本体或关节模组锁死。
- `投资/合作方向`：如果要战略投资，上游优先级应高于普通整机 demo 公司，尤其是力觉、丝杠、关节测试、robot ops 和备件体系。

## 风险与反论据

- Tesla 可能高度自研，外部供应商价值小于市场预期。
- 上游公司“送样”不等于定点，“定点”不等于量产，“量产”不等于高利润。
- 人形机器人出货如果低于预期，提前扩产的供应商会面临产能利用率风险。
- 部分 A 股机器人供应链叙事受市场情绪影响大，必须回到收入占比、订单、客户、毛利和产能利用率。
- 如果整机设计路线改变，例如少用行星滚柱丝杠或减少高自由度手部，当前供应链投资逻辑会被重写。

## 需要继续跟踪

- Tesla Gen 3 实物发布后的关节、手部、线性/旋转执行器设计变化。
- Tesla 2026 年底 start of production 是否按期，以及是否披露供应链 readiness 细节。
- 三花、拓普、绿的谐波、五洲新春是否出现机器人业务收入单独披露、客户定点、量产交付和海外产能。
- 供应商是否明确披露进入北美 humanoid customer，而不是只说“客户送样”。
- 若 Tesla 真的走 100 万台远期产能，哪些部件必须从手工装配变成自动化产线。

## 相关页面

- [[10_Wiki/11_Maps/机器人零部件与上游供应链地图｜地图]]
- [[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]]
- [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]]
- [[10_Wiki/15_Hardware/机器人关节模组 Robot Joint Module｜系统]]
- [[10_Wiki/15_Hardware/行星滚柱丝杠 Planetary Roller Screw｜零部件]]
- [[10_Wiki/15_Hardware/编码器与位置反馈 Encoder｜零部件]]
- [[10_Wiki/15_Hardware/连接器与线束 Connectivity｜零部件]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人自研合作边界｜专题]]
- [[20_Research/21_Theses/长城汽车机器人合作伙伴评估与尽调｜专题]]

## 主要来源

- [Tesla Q1 2025 Update](https://ir.tesla.com/_flysystem/s3/sec/000162828025018851/tsla-20250422-gen.pdf)
- [Tesla Q4 and FY 2025 Update](https://ir.tesla.com/_flysystem/s3/sec/000162828026003837/tsla-20260128-gen.pdf)
- [Schaeffler: Humanoids at Schaeffler](https://www.schaeffler.com/remotemedien/media/_shared_media_rwd/08_investor_relations/presentations/20260205_humanoids_at_schaeffler.pdf)
- [Sanhua 2024 Annual Report](https://www.zjshc.com/upload/img/2025-05/683960f6eef82.pdf)
- [Tuopu Group Profile](https://www.tuopu.com/en/about-us/)
- [Tuopu Group Management](https://www.tuopu.com/en/about/management/)
- [Leaderdrive 2024 Annual Report](https://www.100est.com/res/financial-report/r2024/SH688017_202504291664583528.pdf)
- [Wuzhou Xinchun 2024 Annual Report](https://www.100est.com/res/financial-report/r2024/SH603667_202504281664010405.pdf)
- [北特机器人核心部件研发产业化基地项目开工](https://data.ks.gov.cn/kss/tpxw/202503/7c82a7d3dd4545c5b1964cc22249d90a.shtml)
- [贝斯特 2024 年年度报告](https://www.100est.com/res/financial-report/r2024/SZ300580_202504201659434804.pdf)
- [Rollvis RV / HRV Planetary Roller Screws](https://rollvis.com/rv-planetary-roller-screws/)
- [Ewellix Planetary Roller Screws](https://www.ewellix.com/zh-hans/products-zh-hans/ball-and-roller-screws/roller-screws/planetary-roller-screws)
- [Kollmorgen robot-ready frameless servo motors](https://www.kollmorgen.com/en-us/newsroom/press-releases/2022/kollmorgen-introduces-new-generation-robot-ready-frameless-servo-motors)
- [Renishaw PAL Robotics encoder case](https://www.renishaw.com/tw/pal-robotics-integrates-magnetic-encoder-technology-into-robots-to-achieve-balance--43036)
- [TE Connectivity iREX 2025](https://www.te.com/en/about-te/events/irex-2025.html)

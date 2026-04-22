---
type: thesis
status: active
confidence: medium
time_horizon: 3-10年
importance: high
tags: [thesis, gwm, vla, world-model, autonomous-driving, cockpit, robotics, physical-ai]
updated: 2026-04-22
summary: 长城应把 VLA+世界模型定位为贯通自动驾驶、机器人和座舱的统一技术底座：短期先做分层架构与数据闭环，中期形成统一任务模型和世界模型平台，长期演进为车-机器人-空间一体化的 physical AI 系统。
---

# 长城汽车VLA+世界模型技术战略（自动驾驶×机器人×座舱）｜专题

## 问题

长城汽车未来 3-10 年应该如何规划 `VLA + 世界模型`，并把它从单点算法能力升级为贯通 `自动驾驶 + 机器人 + 座舱` 的核心技术路线。

## 一句话判断

长城不应该把 VLA+世界模型理解成“再做一个更大的模型”，而应该理解成 `统一任务理解、环境预测、动作生成和安全约束的 physical AI 技术底座`。短期先把智驾、座舱、机器人三条线的语义层、数据层和评测层打通；中期形成统一任务模型和统一世界模型；长期才有机会收敛成真正的 `车-机器人-空间一体化基础模型`。

## 技术定义：什么叫“理解生成一体化大模型”

在长城语境里，所谓“理解生成一体化大模型”不只是聊天大模型，也不只是机器人 VLA。它至少包括四层能力：

- `理解`：看懂环境、理解用户意图、理解空间与物体关系。
- `预测`：预判接下来会发生什么，也就是世界模型能力。
- `生成`：生成轨迹、动作、工具调用、对话回复、任务计划与报告。
- `执行`：把生成结果映射到车、座舱、机器人等不同执行器。

对应到三个业务域：

| 领域 | 输入 | 生成什么 | 本质 |
| --- | --- | --- | --- |
| 自动驾驶 | 车外传感器、导航、驾驶上下文 | 轨迹、行为决策、风险处置 | `驾驶执行智能` |
| 座舱 | 语音、视觉、车内状态、用户偏好 | 交互、Agent 调用、车控编排 | `交互与服务智能` |
| 机器人 | 视觉、语言指令、机器人状态、任务上下文 | 动作序列、操作策略、巡检报告 | `具身执行智能` |

从这个角度看，`VLA` 解决的是“如何把理解映射为动作”，`世界模型` 解决的是“动作之后世界会怎样变化”，二者一起才构成未来 physical AI 的核心。

## 3-10年VLA+世界模型专业技术路线迭代规划

### 总体路线

| 阶段 | 时间 | 核心目标 | 技术关键词 | 长城应形成的能力 |
| --- | --- | --- | --- | --- |
| 第一阶段：分域可用化 | 2026-2028 | 让智驾、座舱、机器人分别跑出真实可用闭环 | SEE 端到端、Cockpit Agent、Robot VLA pilot、数据闭环、评测体系 | `多模型编排能力`、统一数据 schema、统一 eval、统一 safety gating |
| 第二阶段：统一平台化 | 2028-2031 | 从三套系统走向一套任务模型和一套世界模型平台 | Unified task model、world model、仿真合成数据、memory、工具调用 | `跨域任务理解`、跨域知识迁移、场景复用、端云协同 |
| 第三阶段：一体化基础模型 | 2031-2035 | 形成车-机器人-空间协同的 physical AI 系统 | world foundation model、跨 embodiment policy、车作为移动智能节点 | `统一语义世界底座`、车机-机器人协同、全球化部署与运营平台 |

### 三阶段具体迭代重点

#### 第一阶段：2026-2028，先把三条线做“真闭环”

重点不是追求一个统一超级模型，而是先做三件事：

- 把 `自动驾驶` 从端到端感知-规划进一步升级为“端到端 + 场景世界建模 + 安全监督”的架构。
- 把 `座舱` 从语音助手升级为可调用工具、带记忆、能多轮确认任务边界的 `Cockpit Agent`。
- 把 `机器人` 从 demo 驱动升级为带 episode logging、接管记录和仿真评测的 `VLA pilot system`。

这一阶段最关键的交付不是参数规模，而是：

- 一套跨智驾/座舱/机器人的 `事件与任务数据 schema`。
- 一套统一的 `offline eval + shadow eval + canary 发布` 机制。
- 一套统一的 `安全边界模型`：谁能建议、谁能规划、谁能直接执行。

#### 第二阶段：2028-2031，建立统一任务模型和统一世界模型

如果第一阶段跑通，第二阶段长城就不该再维持三套彼此割裂的 AI 系统，而应开始收敛：

- `统一任务模型`：让“用户说一句话”可以被翻译成车端动作、座舱服务或机器人任务。
- `统一世界模型`：把车外道路、车内乘员、工厂工位、户外营地这些环境都纳入统一语义预测层。
- `统一 memory`：用户习惯、设备状态、车辆状态、机器人历史任务、失败经验可以跨域复用。
- `统一 agent runtime`：同一套调度框架调用车控、座舱工具、机器人技能、云端知识库。

这一阶段会决定长城能否从“用了很多 AI”升级为“真的拥有自己的 AI 操作系统”。

#### 第三阶段：2031-2035，从智能车走向 vehicle-robot system

长期看，长城最有差异化的不是纯城市通勤智能体，而是：

- 越野车、皮卡、SUV 作为 `移动能源 + 通信 + 传感 + 算力平台`
- 机器狗、人形、移动操作设备作为 `外部执行器`
- 座舱和移动终端作为 `人机协同入口`

如果做到这一步，长城的竞争单位将不再是单辆车，而是：

> `车 + 座舱 + 机器人 + 云端任务系统` 的完整产品体系。

## 全球市场技术路线发展现状及趋势分析

### 当前现状

过去两年，全球相关路线已经从“多模态理解”进入“理解 + 预测 + 动作”的新阶段。

### 1. 机器人路线正从 VLM 走向 VLA + 世界模型

- 2025 年 3 月 12 日，Google DeepMind 发布 `Gemini Robotics` 与 `Gemini Robotics-ER`，开始把多模态理解直接推进到机器人控制。
- 2025 年 6 月 24 日，Google DeepMind 又发布 `Gemini Robotics On-Device`，强调本地运行、低时延、弱网络环境和少样本适配。
- 2025 年 3 月 18 日，NVIDIA 发布 `Isaac GR00T N1`，明确把 robot foundation model、仿真、合成数据和数据飞轮打包成基础设施。
- 2025 年 9 月 29 日，NVIDIA 把 `GR00T N1.6 + Cosmos world foundation models + Newton physics engine` 组合起来，路线更加清晰：`VLA + 世界模型 + 仿真 + 数据引擎` 已经成为主流。
- 2026 年 3 月 16 日，NVIDIA 继续推进 `Cosmos 3`，把 synthetic world generation、vision reasoning 和 action simulation 进一步整合。

这意味着全球主流方向已经不是“单个机器人模型”，而是：

`基础模型 + 世界模型 + 仿真平台 + 合成数据 + 评测系统 + 端侧部署`

### 2. 智能驾驶路线正从端到端走向 foundation model 化

- Tesla 在 2025 年 4 月 22 日 Q1 更新中继续强调 vision-only 与 end-to-end neural network 路线，并把 Robotaxi 与 Optimus 视为同一 AI/robotics 主线。
- Tesla 在 2025 年 7 月 23 日 Q2 更新中确认 Austin Robotaxi 已在 2025 年 6 月落地，说明车端模型已经从“辅助驾驶产品”进入“运营型 autonomy service”。
- 蔚来 2025 年把 `NIO World Model` 和 `NADArch 2.0` 放到量产架构中，表明车端开始显式引入世界模型叙事。
- 理想在 2025 年明确提出 `MindVLA / VLA Driver`，说明中国头部新势力已经不再只讲 E2E，而是开始讲 `Vision-Language-Action`。

这说明未来车端路线的竞争，不只是“有没有 NOA”，而是：

- 有没有统一世界表示。
- 有没有更强的任务理解和自然交互。
- 有没有跨停车、地库、城区、园区和低速作业的一体化能力。

### 3. 座舱路线正从语音助手走向 Agent

座舱的大趋势也在变化：

- 理想在 2025 年把 `Li Xiang Tong Xue` 从语音助手升级为 `Li Xiang Tong Xue Agent`，并打通几乎全部车内工具调用。
- Tesla 已经把 `Grok` 引入车内，开始让座舱从命令词系统走向更自然的 AI companion。
- 长城自己的 `Coffee Agent` 已完成生成式人工智能服务备案，且已明确强调数据、算法、算力底座和量产上车。

趋势很明确：

- 未来座舱不是单点技能堆叠，而是 `可记忆、可调用工具、可跨设备协同` 的车内智能体。
- 座舱不再只是 HMI，而是整个车-机器人系统的 `任务入口` 和 `安全确认入口`。

### 4. 车厂开始把 humanoid / mobile robot 放进真实制造体系

- 2025 年 3 月 18 日，Mercedes-Benz 宣布把 AI、MO360 生产体系和 Apptronik humanoid 结合，开始在制造体系中系统性导入 humanoid。
- 2026 年 3 月 9 日，BMW 宣布在 Leipzig 工厂推进 humanoid pilot，明确把工厂视作 `physical AI` 的试验场。
- 长城在 2025 年 4 月 9 日与宇树科技达成战略合作，方向覆盖机器人技术研发、智能制造升级和智能整车创新。

这意味着机器人对车厂来说不再只是采购设备，而是：

- 制造数字化的下一层。
- 智能车技术外溢的新载体。
- 新的产品与场景创新入口。

### 趋势判断

未来 3-10 年，这条路线会出现六个确定性趋势：

1. `从理解模型走向执行模型`：模型要对真实动作负责，而不是只负责回答问题。
2. `从单模型走向系统栈`：真正的壁垒不在单个模型，而在世界模型、数据引擎、仿真和安全约束组成的整套系统。
3. `从云上能力走向端云协同`：低时延、隐私、弱网络和功能安全要求会推动更多能力下沉到车端和机器人端。
4. `从单域智能走向跨域智能`：智驾、座舱、机器人会共享语义层、任务层和记忆层。
5. `从 demo 走向 KPI 驱动`：成功率、接管率、长尾失败率、MTBF、部署成本会比模型榜单更重要。
6. `从软件功能竞争走向 physical AI 平台竞争`：谁掌握数据闭环、评测标准和执行入口，谁就更可能拿到平台主导权。

## 核心竞企技术战略及路线规划

### 车企样本

| 公司 | 当前路线 | 核心优势 | 对长城的启示 |
| --- | --- | --- | --- |
| Tesla | `FSD / Robotaxi + Optimus + 车内 Grok`，把车辆 autonomy、机器人和 AI 基础设施放在同一主线上 | 全球海量车队数据、端到端能力、强训练基础设施、机器人与车辆共享 AI 叙事 | 长城不能只把智驾和机器人当两个部门项目，而要把它们放进一套 AI 基础设施里看 |
| 理想汽车 | `MindVLA / VLA Driver + MindGPT + Li Xiang Tong Xue Agent + Li Halo OS` | 座舱 Agent、智驾 VLA、车内工具调用一体化推进，产品化节奏快 | 长城最需要警惕的是被理想在“车内智能体 + 智驾语义层”上拉开差距 |
| 小鹏 | `AI Tech Tree + Turing 芯片 + Robotaxi + IRON humanoid`，把车、飞行器、机器人放进统一 AI 技术树 | 自研芯片、车端感知与机器人共用视觉和算力叙事、physical AI 外延强 | 长城需要明确自己的跨 embodiment 战略，不然会被小鹏占据“未来 mobility AI 平台”心智 |
| 蔚来 | `NIO World Model + NADArch 2.0 + 跨域电子电气架构` | 世界模型叙事清晰，量产架构与座舱/驾控一体化趋势更明显 | 长城需要尽快把 SEE 从单纯智驾模型升级到世界建模平台叙事 |
| Mercedes-Benz / BMW | 生产系统 + AI + humanoid 导入工厂 | 先把 manufacturing 变成真实 physical AI testbed | 长城的工厂是最现实的首个训练场，不能把机器人只停在展示或营销层面 |

### 平台型竞争者与潜在上游控制者

| 平台方 | 路线 | 风险 |
| --- | --- | --- |
| Google DeepMind | Gemini Robotics、Gemini Robotics-ER、On-Device，向 robot foundation model 和本地化部署推进 | 如果上游模型公司掌握了任务理解和策略接口，车厂容易退化成场景方和数据提供方 |
| NVIDIA | GR00T、Cosmos、Newton、Isaac、合成数据与仿真全栈 | 如果长城缺少自有数据 schema、eval 和 orchestration，容易被锁进上游基础设施定义的工作流 |

### 对竞企路线的总体判断

核心竞企已经越来越像两类玩家：

- `整车 AI 平台玩家`：Tesla、理想、小鹏、蔚来
- `physical AI 基础设施玩家`：Google、NVIDIA

真正危险的不是某一家模型更强，而是：

> 如果长城没有自己的任务编排层、数据闭环层和安全控制层，就会在下一轮竞争中失去技术主导权。

## 长城VLA+世界模型技术路线迭代规划

### 长城当前基础

截至 2026 年 4 月，长城已经具备三块基础：

- `自动驾驶基础`：SEE 端到端智驾大模型、Coffee Pilot Ultra、新一代 AI 数据智能体系、九州超算中心。
- `座舱基础`：Coffee OS 3、Coffee Agent、量产上车经验、手车互联和生态接口。
- `机器人基础`：与宇树科技战略合作，切入机器人技术研发、智能制造升级和智能整车创新。

这说明长城已经具备做这条路线的起点，但问题在于三条线现在更像并列能力，还不是一个统一系统。

### 建议的总架构

长城应采用 `统一语义底座 + 分域执行模型 + 硬安全约束` 的路线，而不是一开始就追求纯单模型端到端。

#### 建议的六层架构

| 层级 | 做什么 | 长城是否必须掌握 |
| --- | --- | --- |
| 统一多模态感知层 | 车外、车内、机器人环境感知；语言、视频、状态输入统一表征 | 必须 |
| 统一任务模型层 | 把用户意图、车辆任务、机器人任务转成标准任务图 | 必须 |
| 统一世界模型层 | 预测车外交通、车内状态、工厂/户外环境变化 | 必须 |
| 分域策略层 | 智驾 policy、座舱 agent policy、机器人 VLA / policy | 可自研 + 合作 |
| 安全监督层 | 权限、边界、规则、异常回退、人工接管 | 必须 |
| 数据与评测层 | 数据采集、标注、仿真、eval、发布治理、回放系统 | 必须 |

#### 一个更适合长城的表述

不是 `一个大模型管一切`，而是：

```text
用户/任务输入
  -> GWM Unified Task Model
  -> GWM World Model
  -> Domain Policy
     -> 驾驶执行器
     -> 座舱工具链
     -> 机器人执行器
  -> Safety Supervisor
  -> Episode Logger / Eval / Retraining
```

### 分领域技术路线建议

#### 1. 自动驾驶：从 SEE 端到端走向世界模型增强

建议路径：

- 2026-2027：以 SEE 为核心，补齐 `场景预测、行为解释、长尾 OOD 识别、安全回退`。
- 2027-2029：把无图 NOA、地库、园区、越野低速场景逐步纳入统一任务空间。
- 2029-2031：将车端世界模型与车内 Agent 打通，让智驾不仅能开，还能解释、确认、协同。
- 2031 以后：探索车-机器人协同作业，例如车辆停靠后调度外部机器人执行探路、搬运、巡检。

#### 2. 座舱：从语音助手走向任务型 Agent

建议路径：

- 2026-2027：把 Coffee Agent 从对话能力升级为 `车控工具调用 + 用户记忆 + 任务确认`。
- 2027-2029：让座舱成为车-机器人任务总控台，支持多设备、多执行体协同。
- 2029-2031：引入个性化 memory、跨车跨设备身份和偏好迁移。
- 2031 以后：让座舱从 HMI 升级为 `统一任务入口`，连接车辆、机器人、营地/工厂设备与云端知识系统。

#### 3. 机器人：从合作 demo 走向 vehicle-robot system

建议路径：

- 2026-2027：先围绕工厂巡检、越野探路、装备运输、线边取放做可度量 pilot。
- 2027-2029：形成机器人 episode 数据、teleop 数据、仿真数据三类数据源。
- 2029-2031：把机器人 VLA 接入统一任务模型和统一世界模型，而不是形成独立烟囱。
- 2031 以后：围绕越野车、皮卡、商用车和海外工业场景，发展车-机器人协同产品。

### 组织与合作边界建议

#### 长城必须自己掌握的部分

- 统一任务模型与 orchestration。
- 世界模型训练所需的数据 schema 与数据权属。
- 安全监督层和发布治理。
- 统一评测体系。
- 关键场景定义、产品定义和 KPI 体系。

#### 可以合作的部分

- 通用多模态基础模型。
- 部分 VLA / robot foundation model。
- 仿真基础设施与训练工具链。
- 机器人本体和部分控制器。

#### 不应外包的部分

- 不应让外部模型商掌握长城的任务编排主入口。
- 不应让外部平台默认复用长城工厂、车辆和用户原始数据。
- 不应让通用 LLM 直接跨过安全监督层下发物理动作。

### 战略取舍

| 问题 | 建议 |
| --- | --- |
| 是否马上追求单一超级模型 | 不建议，先做分层架构和统一数据闭环 |
| 是否优先做机器人本体 | 不建议，先把长城最有优势的 `车+场景+数据` 抓住 |
| 是否先在工厂落地 | 必须，工厂是最可控、最能形成真实数据闭环的第一战场 |
| 是否把座舱放进主战略 | 必须，座舱是未来车-机器人系统的人机协同入口 |
| 是否自研世界模型 | 应分阶段推进，先做场景级世界模型和数据引擎，再逐步收敛 |

## 下一步工作计划

### 未来 90 天

1. 定义长城 `自动驾驶 + 座舱 + 机器人` 的统一任务树和统一数据 schema。
2. 建立竞企技术雷达，固定跟踪 Tesla、理想、小鹏、蔚来、NVIDIA、Google DeepMind、Mercedes-Benz、BMW。
3. 设计统一评测集：
   - 智驾看安全接管率、长尾场景通过率、地库/园区连续任务成功率。
   - 座舱看任务完成率、多轮确认准确率、工具调用成功率。
   - 机器人看任务成功率、人工接管率、MTBF、episode 采集质量。
4. 明确 3 个第一批 pilot：
   - `车端`：SEE + world model 的长尾风险预测验证。
   - `座舱端`：Coffee Agent 工具调用和个性化 memory 验证。
   - `机器人端`：工厂巡检或越野探路 VLA 闭环验证。

### 未来 6-12 个月

1. 建立 `GWM Physical AI PMO`，统一智驾、座舱、机器人项目的技术语言和 KPI。
2. 建立统一 `episode logger + replay + eval` 平台。
3. 跑完一轮合作伙伴 benchmark，覆盖大模型、VLA、仿真、机器人本体和安全供应商。
4. 形成长城自己的 `技术自研 / 合作 / 采购边界图`。
5. 输出第一版 `2026-2028 技术路线图 + 预算 + 组织方案`。

## 给长城的核心结论

长城在这条路线上的最优解，不是复制 Tesla，也不是简单采购机器人或接入一个通用大模型，而是：

> 以智能车为数据入口，以工厂为训练场，以座舱为任务入口，以机器人为外部执行器，建立长城自己的 `统一任务模型 + 世界模型 + 安全控制 + 数据闭环`。

如果这条路线跑通，长城未来竞争的就不只是智能驾驶，而是 `vehicle-robot system`。

## 相关页面

- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人大模型合作战略｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人数据闭环与试点KPI｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人能力建设清单｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人自研合作边界｜专题]]
- [[20_Research/21_Theses/长城汽车机器人布局战略｜专题]]
- [[10_Wiki/12_Players/11_Automakers/长城汽车 GWM｜公司]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]

## 主要来源

- [Google DeepMind: Gemini Robotics brings AI into the physical world](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)
- [Google DeepMind: Gemini Robotics On-Device](https://deepmind.google/blog/gemini-robotics-on-device-brings-ai-to-local-robotic-devices/)
- [NVIDIA: Isaac GR00T N1](https://investor.nvidia.com/news/press-release-details/2025/NVIDIA-Announces-Isaac-GR00T-N1--the-Worlds-First-Open-Humanoid-Robot-Foundation-Model--and-Simulation-Frameworks-to-Speed-Robot-Development/default.aspx)
- [NVIDIA: Open models, Newton, GR00T N1.6 and Cosmos](https://investor.nvidia.com/news/press-release-details/2025/NVIDIA-Accelerates-Robotics-Research-and-Development-With-New-Open-Models-and-Simulation-Libraries/default.aspx)
- [NVIDIA: Cosmos 3 and production-scale physical AI](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-and-Global-Robotics-Leaders-Take-Physical-AI-to-the-Real-World/default.aspx)
- [Tesla Q1 2025 Update](https://ir.tesla.com/_flysystem/s3/sec/000162828025018851/tsla-20250422-gen.pdf)
- [Tesla Q2 2025 Update](https://ir.tesla.com/_flysystem/s3/sec/000162828025035738/tsla-20250723-gen.pdf)
- [Tesla AI & Robotics](https://www.tesla.com/AI)
- [Tesla Grok support](https://www.tesla.com/support/grok)
- [Li Auto March 2025 Delivery Update](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-march-2025-delivery-update/)
- [Li Auto Q1 2025 Results](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-announces-unaudited-first-quarter-2025-financial)
- [Li Auto launches Li i8](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-launches-li-i8-six-seat-battery-electric-family-suv/)
- [XPENG AI Tech Tree strategy upgrade](https://www.globenewswire.com/news-release/2025/04/15/3062074/0/en/XPENG-Unveils-AI-Tech-Tree-Strategy-Upgrade-to-Reshape-Future-Mobility-Launches-2025-Flagship-X9.html)
- [XPENG VLA 2.0 / IRON / Robotaxi](https://www.xpeng.com/pressroom/news/019a56f54fe99a2a0a8d8a0282e402b7)
- [NIO ET5 / ET5T based on NIO World Model](https://www.nio.com/news/20250525001)
- [NIO 2024 Annual Report](https://ir.nio.com/system/files-encrypted/nasdaq_kms/assets/2025/04/09/0-38-33/Annual%20Report%202024.pdf)
- [长城汽车与宇树科技达成战略合作](https://www.gwm.com.cn/news/3403667.html)
- [长城汽车 Coffee Agent 大模型通过生成式人工智能服务备案](https://www.gwm.com.cn/news/3403575.html)
- [Mercedes-Benz AI and humanoid robots in production](https://group.mercedes-benz.com/company/production/procuction-network/mbdfc-humanoid-robots.html)
- [BMW humanoid robot pilot in Plant Leipzig](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)

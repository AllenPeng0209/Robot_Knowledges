---
type: thesis
status: active
confidence: medium
time_horizon: 3-10年
importance: high
tags: [thesis, gwm, vla, world-model, autonomous-driving, cockpit, robotics, physical-ai, deep-research]
updated: 2026-04-22
summary: 基于官方资料对“理解生成一体化大模型”进行深度补强，覆盖技术定义、全球趋势、核心竞企、长城现状与下一步工作计划，重点补齐自动驾驶、座舱与机器人三条线的统一底座判断。
---

# 长城汽车理解生成一体化大模型深度研究（VLA+世界模型×自动驾驶×座舱×机器人）｜专题

## 研究问题

围绕以下五个事项，补一版比当前知识库更扎实的一手资料底稿：

1. 理解生成一体化大模型技术路线迭代规划
2. 全球市场技术路线发展现状及趋势分析
3. 核心竞企技术战略及路线规划
4. 长城 VLA+世界模型技术路线迭代规划
5. 下一步工作计划

## 使用说明

- 本页优先记录 `公开事实`，主要来自公司官网、年报、投资者关系材料、技术发布会官方页面。
- 带有 `我的判断` 的部分，是基于公开资料做的推论，不等同于公司已经正式对外宣布。
- 这页是 `研究底稿`，适合后续继续拆成董事长汇报、PPT 页面、竞企对比表和内部路线图。

## 核心结论

当前最重要的变化，不是又出现了一个更大的模型，而是全球主流玩家正在把 `理解、预测、生成、执行` 收敛为一套 `physical AI` 系统栈。对长城来说，这件事已经不只是智能驾驶，也不只是机器人，而是 `自动驾驶 + 座舱 + 机器人` 三条线是否能共享统一任务模型、统一世界模型、统一数据闭环和统一安全控制权的问题。

我当前的判断是：

- `第一`，行业已经从“多模态理解”走向“理解 + 预测 + 动作”的阶段，VLA 和世界模型正在从研究概念走向产品架构。
- `第二`，中国头部对手已经不再只讲 NOA 或座舱语音，而是开始公开讲 `VLA / world model / agent / physical AI`。
- `第三`，长城已经有进入这条路线的起点，但还缺一版更清晰的 `统一技术叙事 + 统一系统架构 + 统一项目机制`。

---

## 理解生成一体化大模型技术路线迭代规划

## 公开事实

### 1. 这条路线的核心，不再是单纯“多模态理解”

- `2025-03-12`，Google DeepMind 发布 `Gemini Robotics` 与 `Gemini Robotics-ER`。官方把 Gemini Robotics 定义为 `vision-language-action model`，把 `动作` 作为新的输出模态；同时用 Gemini Robotics-ER 强化空间推理、状态估计、规划和代码生成能力，显示机器人路线正从“看懂世界”走向“直接作用于世界”。（[官方](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)）
- `2025-06-24`，Google DeepMind 又发布 `Gemini Robotics On-Device`，官方强调其可 `本地运行`、`低时延`、`弱网络可用`，并可通过 `50-100 条示教` 快速适配新任务。这说明具身模型开始从云上 demo 走向端侧部署与小样本适配。（[官方](https://deepmind.google/blog/gemini-robotics-on-device-brings-ai-to-local-robotic-devices/)）
- `2025-09-29`，NVIDIA 发布 `GR00T N1.6 + Newton + Cosmos Reason` 的组合，已经不再单讲机器人 foundation model，而是把 `推理 VLM + VLA + physics engine + simulation + synthetic data` 作为一套完整研发栈推出。（[官方](https://investor.nvidia.com/news/press-release-details/2025/NVIDIA-Accelerates-Robotics-Research-and-Development-With-New-Open-Models-and-Simulation-Libraries/default.aspx)）
- `2026-01-05` 和 `2026-03-18`，NVIDIA 又连续发布 `Cosmos world models`、`Isaac Lab-Arena`、`OSMO`、`Cosmos 3`、`GR00T N2` 等能力，进一步明确世界模型、评测和边云训练编排已经成为 physical AI 的必要组成，而不是可选项。（[官方1](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Releases-New-Physical-AI-Models-as-Global-Partners-Unveil-Next-Generation-Robots/default.aspx)；[官方2](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-and-Global-Robotics-Leaders-Take-Physical-AI-to-the-Real-World/default.aspx)）

### 2. 车端路线也在向“理解 + 预测 + 动作”收敛

- Tesla 官方 AI 页面明确写出，公司在 `vehicles, robots and more` 上大规模开发 autonomy，并认为基于 `vision and planning` 的先进 AI 路线，是 Full Self-Driving 与双足机器人等通用解法的基础。Tesla 还把 `Neural Networks、Autonomy Algorithms、Code Foundations、Evaluation Infrastructure` 放在同一套体系里，说明它的核心并不是单一功能，而是一整套基础设施。（[官方](https://www.tesla.com/AI)）
- Tesla `2025 Q2 Update` 中明确写出：`Q2 2025 was a seminal point ... becoming a leader in AI, robotics and related services`，并确认 Austin Robotaxi 已于 `2025年6月` 启动。这个表述很重要，因为 Tesla 已经把车辆 autonomy 与 AI、机器人放进同一条公司级主线。（[官方](https://www.tesla.com/sites/default/files/downloads/TSLA-Q2-2025-Update.pdf)）
- 理想汽车在 `2025-05-29` Q1 业绩材料里，把 `VLA Driver` 明确定义为下一代 ADAS 架构，强调其整合 `spatial, linguistic, and behavioral intelligence`；在 `2025-07-29` 理想 i8 发布材料里，又进一步写明该模型具备 `understanding, reasoning, memory, and communication capabilities`，并通过强化学习持续演进。同时，`理想同学` 已从语音助手升级为 `Li Xiang Tong Xue Agent`，并具备工具调用和个性化记忆能力。（[官方1](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-announces-unaudited-first-quarter-2025-financial)；[官方2](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-launches-li-i8-six-seat-battery-electric-family-suv/)）
- 小鹏在 `2025 AI Day` 官方材料里发布 `VLA 2.0`，明确表示该模型既是 `action generative model`，也是 `physical world model for understanding and prediction`，并强调它可跨域驱动 `AI cars, humanoid robots, and flying cars`。这已经不是传统智驾表述，而是完整的 physical AI 平台表述。（[官方](https://www.xpeng.com/pressroom/news/019a56f54fe99a2a0a8d8a0282e402b7)）
- 蔚来在 `2024 Annual Report` 中披露 `NIO WorldModel (NWM)` 为 `multivariable autoregressive generative model`，并称 `NADArch 2.0` 由 NWM 赋能；同时强调 `SkyOS` 打通 `assisted and intelligent driving, digital cockpit, and vehicle control`。这意味着蔚来正在沿着“世界模型 + 全域 OS”的路线走，而不只是智能驾驶单域优化。（[官方](https://ir.nio.com/system/files-encrypted/nasdaq_kms/assets/2025/04/09/0-38-33/Annual%20Report%202024.pdf)）
- 小米汽车官网辅助驾驶页面已明确把 `Xiaomi MiMo-Embodied` 定义为“打通自动驾驶与具身机器人的基座模型”，并说明 `XLA` 架构具备多模态信息获取、场景认知和行为推理能力。这是中国车厂里少见的、把自动驾驶与具身机器人技术同源写得这么直白的官方表述。（[官方](https://www.xiaomiev.com/pilot)）
- 长城在 `2025 广州车展` 官方新闻里，已经首次公开 `VLA辅助驾驶大模型`，并给出四个价值定义：`听得懂指令、看见“看不见”的危险、会思考推理、可托付信任`，同时宣布下一代辅助驾驶系统 `CP Master` 将率先应用于魏牌新能源车型。（[官方](https://www.gwm.com.cn/news/3403819.html)）

### 3. 座舱路线也正在 agent 化

- 理想在 i8 发布页明确写出，`MindGPT-powered Li Xiang Tong Xue` 已从 `voice assistant` 进化为 `Li Xiang Tong Xue Agent`，可以独立调用工具、处理复杂任务并具备个性化记忆。（[官方](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-launches-li-i8-six-seat-battery-electric-family-suv/)）
- 华为在 `2025-04-22` 乾崑智能技术大会官方发布页中，正式发布 `ADS 4` 与 `HarmonySpace 5`，并明确提到鸿蒙座舱采用 `MoLA（Mixture of Large Model Agent）` 架构，把通用大模型能力与多场景 AI 能力整合。这说明座舱大模型路线正在从“语音助手”演进到“混合 Agent 架构”。（[官方发布页](https://auto.huawei.com/cn/news/2025/huawei-qiankun-intelligent-technology-launch/index.html)）
- 长城 `Coffee OS 3` 官方技术分享会材料里写明，Coffee OS 3 以 `AI智慧空间` 为理念，引入了 `Coffee GPT`，并把座舱定义为能持续学习和进化的“智慧伙伴”；`2024-11-29` 的 Coffee Agent 备案材料又明确了长城已经形成 `数据 + 算法 + 算力` 三位一体 AI 底座，且大模型产品已 `量产上车`。（[官方1](https://www.gwm.com.cn/news/3403366.html)；[官方2](https://www.gwm.com.cn/news/3403575.html)）

## 我的判断

我认为“理解生成一体化大模型”在未来 3-10 年会沿着三步走：

1. `第一步：理解型多模态模型`
   重点是能看、能听、能说、能识别空间关系，但对物理执行后果的建模还弱。
2. `第二步：VLA + 世界模型`
   模型不仅能理解，还能生成动作，并预测动作后的后果，开始进入真实执行闭环。
3. `第三步：统一任务模型 + 统一世界模型`
   自动驾驶、座舱、机器人共享语义层、任务层、记忆层和安全层，最终形成统一 physical AI 底座。

对长城来说，真正该抓的不是“再接一个大模型”，而是把 `理解、预测、生成、执行` 变成统一可发布、可评测、可部署的系统能力。

---

## 全球市场技术路线发展现状及趋势分析

## 公开事实

### 1. 全球路线已经从“模型能力竞争”转向“系统栈竞争”

- Google DeepMind 现在提供的不只是单个机器人模型，而是 `Gemini Robotics + ER + On-Device + SDK + simulator` 的组合。（[官方](https://deepmind.google/blog/gemini-robotics-on-device-brings-ai-to-local-robotic-devices/)）
- NVIDIA 现在提供的也不只是 robot foundation model，而是 `world models + reasoning VLM + VLA + physics engine + simulation + orchestration + benchmarks` 的全栈。（[官方1](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Releases-New-Physical-AI-Models-as-Global-Partners-Unveil-Next-Generation-Robots/default.aspx)；[官方2](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-and-Global-Robotics-Leaders-Take-Physical-AI-to-the-Real-World/default.aspx)）
- Tesla 官方 AI 页面把 `Autonomy Algorithms` 和 `Evaluation Infrastructure` 与 FSD 芯片、神经网络并列展示，说明车端最强玩家已经把 `训练、评测、部署、硬件、算法` 当成一个整体来建设。（[官方](https://www.tesla.com/AI)）

### 2. 自动驾驶、座舱、机器人开始共享底层能力

- 蔚来把 `SkyOS` 定义为覆盖 `驾驶、座舱、车控` 的全域 OS，并让 `NIO WorldModel` 为驾控体系赋能。（[官方](https://ir.nio.com/system/files-encrypted/nasdaq_kms/assets/2025/04/09/0-38-33/Annual%20Report%202024.pdf)）
- 理想的公开表述里，`VLA Driver` 和 `Li Xiang Tong Xue Agent` 分别代表车端执行智能与座舱智能体，两者已经被放入统一的智能化升级叙事中。（[官方](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-launches-li-i8-six-seat-battery-electric-family-suv/)）
- 小米直接把 `MiMo-Embodied` 定义为打通自动驾驶与具身机器人的基座模型。（[官方](https://www.xiaomiev.com/pilot)）
- 小鹏则更激进，直接把 `AI cars、Robotaxi、humanoid robots、flying cars` 放在同一个 `Physical AI` 技术树下。（[官方](https://www.xpeng.com/pressroom/news/019a56f54fe99a2a0a8d8a0282e402b7)）

### 3. 世界模型正在从研究名词变成产品级叙事

- NIO 公开使用 `WorldModel` 命名下一代智驾生成式模型。（[官方](https://ir.nio.com/system/files-encrypted/nasdaq_kms/assets/2025/04/09/0-38-33/Annual%20Report%202024.pdf)）
- XPeng 公开宣称其 `VLA 2.0` 同时是 `physical world model for understanding and prediction`。（[官方](https://www.xpeng.com/pressroom/news/019a56f54fe99a2a0a8d8a0282e402b7)）
- NVIDIA 则把 `Cosmos Predict / Transfer / Cosmos 3` 明确作为 `world models` 推向 physical AI 开发者。（[官方](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Releases-New-Physical-AI-Models-as-Global-Partners-Unveil-Next-Generation-Robots/default.aspx)）

### 4. 车厂把工厂作为 physical AI 试验场已经成为显性趋势

- Mercedes-Benz 官方已明确在生产体系里测试 Apptronik 的 Apollo humanoid，并对 Apptronik 进行投资，说明其不是简单试点，而是战略下注。（[官方](https://group.mercedes-benz.com/company/production/procuction-network/mbdfc-humanoid-robots.html)）
- BMW 在 `2026-03-09` 官方长文里，不仅宣布 Leipzig 工厂导入 humanoid pilot，更明确提出 `physical AI`、`shared platform` 和 `Centre of Competence for Physical AI in Production`，把工厂作为真实验证场。（[官方](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)）
- 长城 `2025-04-09` 与宇树科技的合作公告，也明确把机器人场景从 `生产线智能巡检` 延伸到 `车载服务机器人`，说明长城已经开始把制造和整车场景同时纳入考量。（[官方](https://www.gwm.com.cn/news/3403667.html)）

## 我的判断

未来 3-10 年，这个赛道大概率会出现七个稳定趋势：

1. `从感知走向执行`：谁能真正让模型安全落到真实动作，谁才进入下一阶段。
2. `从单模型走向系统栈`：世界模型、评测、仿真、数据闭环、部署工具链缺一不可。
3. `从云端能力走向端云协同`：低时延、本地隐私、弱网络要求会推动更多端侧部署。
4. `从单域智能走向跨域智能`：智驾、座舱、机器人会共享越来越多的语义与任务能力。
5. `从辅助功能走向操作系统`：AI 不再只是功能，而会成为整车和机器人系统的调度层。
6. `从榜单竞争走向 KPI 竞争`：接管率、长尾通过率、部署效率、MTBF、仿真覆盖更重要。
7. `从单车竞争走向 vehicle-robot system`：未来竞争单元不再只是智能汽车，而是 `车 + 座舱 + 机器人 + 云`。

---

## 核心竞企技术战略及路线规划

## 整车 AI 平台玩家

### Tesla

公开事实：

- Tesla 官方把 `vehicles, robots and more` 放进同一个 AI & Robotics 页面。
- `2025 Q2 Update` 明确把公司定位从电动车和储能领导者，扩展为 `AI, robotics and related services` 领导者，并确认 `2025年6月` Robotaxi 在 Austin 启动。（[官方1](https://www.tesla.com/AI)；[官方2](https://www.tesla.com/sites/default/files/downloads/TSLA-Q2-2025-Update.pdf)）

我的判断：

- Tesla 的核心不是单项功能领先，而是 `车队数据 + 自研芯片 + 评测体系 + 机器人` 的统一叙事。
- 对长城的启示是：不能把智驾和机器人当成两个分散项目，否则很难形成技术复利。

### 理想汽车

公开事实：

- 理想已经明确提出 `VLA Driver` 是下一代 ADAS 架构。
- 理想同学已升级为 `Agent`，具备工具调用与个性化记忆。
- 理想在官方材料里反复强调数据、算法、算力、工程能力与强化学习闭环。（[官方1](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-announces-unaudited-first-quarter-2025-financial)；[官方2](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-launches-li-i8-six-seat-battery-electric-family-suv/)）

我的判断：

- 理想是当前中国车企里把 `智驾 VLA + 座舱 Agent + 私有 OS` 讲得最完整的整车平台玩家之一。
- 对长城最直接的压力，不只是产品竞争，而是 `用户会逐渐习惯一辆车拥有可理解、可对话、可记忆、可执行的司机级智能体`。

### 小鹏汽车

公开事实：

- 小鹏把自己定位从智能车公司升级为 `global embodied intelligence company`。
- `VLA 2.0` 被定义为同时具备 `action generation` 与 `physical world understanding/prediction` 的模型。
- 小鹏明确把 AI 车、Robotaxi、人形机器人和飞行汽车放进统一技术树。（[官方](https://www.xpeng.com/pressroom/news/019a56f54fe99a2a0a8d8a0282e402b7)）

我的判断：

- 小鹏是国内整车企业里 physical AI 叙事最激进的样本之一。
- 对长城的压力在于：小鹏正在抢占“未来 mobility AI 平台公司”的认知位置。

### 蔚来

公开事实：

- 蔚来已公开 `NIO WorldModel`、`NADArch 2.0`、`SkyOS` 和自研智驾芯片 `NX9031`。
- SkyOS 的官方定位已经跨越驾驶、座舱和车控三大域。（[官方](https://ir.nio.com/system/files-encrypted/nasdaq_kms/assets/2025/04/09/0-38-33/Annual%20Report%202024.pdf)）

我的判断：

- 蔚来的优势不在营销声量，而在 `全域 OS + 世界模型 + 自研芯片` 这条更偏工程化、平台化的路线。
- 对长城的启示是：如果没有统一操作系统和统一世界表示，长期会被平台型对手甩开。

### 小米汽车

公开事实：

- 小米官网已把 `MiMo-Embodied` 公开定义为“打通自动驾驶与具身机器人的基座模型”。
- `XLA` 已被定义为具备多模态获取、场景认知与行为推理能力的认知大模型架构。（[官方](https://www.xiaomiev.com/pilot)）

我的判断：

- 小米的危险不在当前机器人部署成熟度，而在它已经在官方层面把自动驾驶和具身智能技术同源化。
- 如果小米后续把消费电子、端侧 AI、车和机器人继续打通，速度可能会很快。

## 生态 / 平台型竞争者

### Google DeepMind

公开事实：

- 重点不在造车，而在定义下一代机器人基础模型和 embodied reasoning 接口。
- 已把 `VLA + embodied reasoning + on-device + SDK + simulator` 组合成开发框架。（[官方1](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)；[官方2](https://deepmind.google/blog/gemini-robotics-on-device-brings-ai-to-local-robotic-devices/)）

我的判断：

- Google 更像是 `robot foundation model 标准制定者`，而不是直接的整车竞争者。
- 风险在于，如果上游模型接口被锁住，车厂容易退化为数据和场景提供方。

### NVIDIA

公开事实：

- NVIDIA 已经把自己从“算力供应商”升级为 `physical AI 基础设施平台`，覆盖模型、world models、simulation、benchmark、edge compute 和 orchestration。（[官方1](https://investor.nvidia.com/news/press-release-details/2025/NVIDIA-Accelerates-Robotics-Research-and-Development-With-New-Open-Models-and-Simulation-Libraries/default.aspx)；[官方2](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Releases-New-Physical-AI-Models-as-Global-Partners-Unveil-Next-Generation-Robots/default.aspx)）

我的判断：

- NVIDIA 的真正目标不是做某一台机器人，而是定义机器人研发工作流。
- 对长城的风险不是“不用 NVIDIA 就落后”，而是如果没有自己的数据 schema、eval 和 orchestration，就会被迫沿着上游定义的流程工作。

## 总体判断

今天的核心竞企，已经不是传统意义上的“几家整车厂做智驾竞赛”，而是两类玩家同时存在：

- `整车 AI 平台玩家`：Tesla、理想、小鹏、蔚来、小米
- `physical AI 基础设施玩家`：Google DeepMind、NVIDIA

长城最大的战略风险不是某个功能晚一年，而是：

> 如果没有形成自己的统一任务模型、统一世界模型、统一数据闭环和统一安全控制层，就会在下一轮平台竞争里失去主导权。

---

## 长城VLA+世界模型技术路线迭代规划

## 公开事实

### 1. 长城已经具备三块重要基础

- `自动驾驶基础`：
  - 年报明确写出，长城已建立 `端到端智驾大模型 SEE`、`新一代 AI 数据智能体系` 和 `九州超算中心`，并推出 `Coffee Pilot Ultra`。（[年报摘要](https://res.gwm.com.cn/2025/03/30/1847201_131_c101.pdf)）
  - `2024-11-15` 官方新闻进一步写明，长城全场景 NOA 全国开城，且已在 `算法、数据、算力` 三个维度建立优势。（[官方](https://www.gwm.com.cn/news/3403542.html)）
- `座舱基础`：
  - `Coffee OS 3` 官方技术分享会明确写出其为全栈自研第三代智慧空间系统，以 `AI智慧空间` 为产品理念，并引入 `Coffee GPT` 作为智慧伙伴。（[官方](https://www.gwm.com.cn/news/3403366.html)）
  - `Coffee Agent` 已在 `2024-11-29` 完成生成式 AI 服务备案，且官方强调其已量产上车，背后具备 `数据 + 算法 + 算力` AI 底座。（[官方](https://www.gwm.com.cn/news/3403575.html)）
- `机器人基础`：
  - `2025-04-09`，长城与宇树科技战略合作，方向覆盖 `机器人技术研发、智能制造升级、智能整车创新`，并明确提到场景从 `生产线智能巡检` 延伸到 `车载服务机器人`。（[官方](https://www.gwm.com.cn/news/3403667.html)）

### 2. 长城的公开技术叙事正在往 VLA 迈

- `2025 广州车展`，长城已明确公开 `VLA辅助驾驶大模型`，并宣告其将支撑新一代 `CP Master` 辅助驾驶系统。（[官方](https://www.gwm.com.cn/news/3403819.html)）
- 这比此前的 `SEE 端到端` 叙事更进一步，说明长城已经开始从“端到端智驾模型”往“更具理解、推理与交互能力的辅助驾驶大模型”迁移。

## 我的判断

### 1. 长城的真实起点并不低

长城现在不是“从零开始”，而是已经有：

- 车端：SEE + Coffee Pilot Ultra + 九州超算中心
- 座舱：Coffee OS 3 + Coffee Agent
- 机器人：宇树合作 + 工厂与车载双场景入口

问题不在有没有点状能力，而在这些能力现在更像并列条线，还没有形成统一系统。

### 2. 长城最适合的路线，不是直接追求单一超级模型

我认为长城最合理的架构是：

`统一语义底座 + 分域执行模型 + 硬安全约束`

具体应包括六层：

1. `统一多模态感知层`
   统一车外、车内、机器人环境输入与状态表征。
2. `统一任务模型层`
   把自然语言意图、驾驶任务、座舱请求、机器人任务映射为标准任务图。
3. `统一世界模型层`
   预测交通、乘员状态、工位变化、户外环境、任务后果。
4. `分域策略层`
   智驾 policy、座舱 agent policy、机器人 VLA / policy。
5. `安全监督层`
   规则、权限、异常回退、人工接管、责任边界。
6. `数据与评测层`
   日志采集、回放、离线评测、仿真、canary、发布治理。

### 3. 长城与头部竞企相比，还差三样明确能力

第一，`统一叙事` 不够强。
现在长城公开口径里，智驾、座舱、机器人都有点，但还没有被统一表达为一套 `physical AI` 主线。

第二，`统一操作系统层` 不够清晰。
蔚来已经有 SkyOS 叙事，理想已经有 VLA Driver + Agent + Halo OS 叙事，小鹏则已经有 physical AI 技术树。长城这层还需要更明确。

第三，`统一项目机制` 还没看到公开信号。
如果没有横跨智驾、座舱、机器人、制造、数据、EHS 的统一 PMO，很容易各线分别优化，最后做不成系统复利。

### 4. 我建议的长城三阶段路线

#### 2026-2028：分域可用化

- 智驾：在 SEE 基础上补齐 `场景预测、风险识别、世界建模、安全回退`
- 座舱：把 Coffee Agent 升级为 `任务型 Agent`
- 机器人：做工厂巡检、越野探路、装备运输等真实 pilot
- 共性底座：统一数据 schema、episode logger、offline eval、shadow eval、safety gating

#### 2028-2031：统一平台化

- 建立 `统一任务模型`
- 建立 `统一世界模型`
- 建立 `统一 memory`
- 建立 `统一 agent runtime`

#### 2031-2035：一体化基础模型

- 形成 `车-机器人-空间协同`
- 让车成为移动能源、算力和通信节点
- 让机器人成为外部执行器
- 让座舱成为统一任务入口
- 逐步形成 `vehicle-robot system`

### 5. 哪些能力必须自己掌握

- 统一任务模型与编排层
- 世界模型所需数据 schema 与数据权属
- 统一评测体系与发布治理
- 安全监督层
- 关键场景定义与 KPI 体系

### 6. 哪些能力可以合作

- 通用大模型底座
- 部分 VLA / robot foundation model
- 仿真工具链与 synthetic data 平台
- 机器人本体与部分执行器

### 7. 哪些能力不该外包

- 任务编排主入口
- 安全控制权
- 原始关键数据权属
- 统一 eval 与 rollout gate

---

## 下一步工作计划

## 未来 30 天：先把资料和定义补完整

1. 完成知识库缺口页：
   - 理想汽车｜公司
   - 蔚来汽车｜公司
   - 华为乾崑 / 鸿蒙座舱｜公司或系统页
   - 小米 MiMo-Embodied / XLA｜系统页
2. 建立 `长城 VLA+世界模型来源池`，只收官方资料、年报、IR 页面和技术大会材料。
3. 做一版 `竞企对比矩阵`：
   - 模型路线
   - 世界模型
   - 座舱 Agent
   - 机器人布局
   - 芯片 / 超算 / 数据闭环

## 未来 90 天：从研究进入试点定义

1. 定义长城 `自动驾驶 + 座舱 + 机器人` 统一任务树。
2. 定义统一数据 schema：
   - 任务输入
   - 环境状态
   - 动作输出
   - 接管事件
   - 安全事件
   - 任务结果
3. 设计统一评测集：
   - 智驾：长尾风险通过率、人工接管率、连续任务成功率
   - 座舱：任务完成率、多轮确认准确率、工具调用成功率
   - 机器人：任务成功率、接管率、MTBF、episode 质量
4. 选定三个首批 pilot：
   - 车端：SEE + world model 长尾风险预测
   - 座舱端：Coffee Agent 工具调用和记忆
   - 机器人端：工厂巡检或越野探路 VLA 闭环

## 未来 6-12 个月：形成组织和预算动作

1. 设立 `GWM Physical AI PMO` 或等价机制。
2. 跑完一轮合作伙伴 benchmark：
   - 通用大模型
   - VLA / robot foundation model
   - 仿真 / synthetic data
   - 机器人本体
   - 安全 / teleop / eval 工具
3. 输出第一版 `2026-2028 技术路线图 + 预算方案 + 组织方案`。
4. 形成董事长会可拍板的三件事：
   - 是否立项统一任务模型与统一评测平台
   - 是否批准三端联合 pilot
   - 是否批准跨智驾、座舱、机器人的小型核心团队

## 当前知识库下一批仍值得补的空白

- 本轮已补：
  - `整车 AI 平台玩家对比总表`
  - `长城与核心竞企统一对比矩阵`
  - `长城统一任务模型 / 统一世界模型架构草图`
- 建议下一批继续补：
  - `对比矩阵评分版`，把各玩家按统一维度做轻量量化评分。
  - `2026-2028 路线预算与组织机制页`，便于直接上会。
  - `长城三端联合 pilot 设计页`，把场景、KPI、负责人和里程碑写清。

## 相关页面

- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车VLA+世界模型技术战略（自动驾驶×机器人×座舱）｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人大模型合作战略｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人数据闭环与试点KPI｜专题]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[10_Wiki/12_Players/11_Automakers/长城汽车 GWM｜公司]]
- [[10_Wiki/11_Maps/整车 AI 平台玩家对比总表｜地图]]
- [[10_Wiki/12_Players/11_Automakers/理想汽车 Li Auto｜公司]]
- [[10_Wiki/12_Players/11_Automakers/蔚来汽车 NIO｜公司]]
- [[10_Wiki/12_Players/11_Automakers/小鹏汽车 XPeng｜公司]]
- [[10_Wiki/12_Players/11_Automakers/小米汽车 Xiaomi EV｜公司]]
- [[10_Wiki/12_Players/04_Public_Platforms/华为乾崑 HUAWEI ADS HarmonySpace｜公司]]
- [[10_Wiki/16_Software/01_Foundation_Models/小米 MiMo-Embodied 与 XLA｜方法]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城与核心竞企统一对比矩阵（VLA+世界模型+Agent+OS+机器人）｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城统一任务模型与统一世界模型架构草图（自动驾驶×座舱×机器人）｜专题]]

## 主要来源

- [Google DeepMind: Gemini Robotics](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)
- [Google DeepMind: Gemini Robotics On-Device](https://deepmind.google/blog/gemini-robotics-on-device-brings-ai-to-local-robotic-devices/)
- [NVIDIA: New open models and simulation libraries](https://investor.nvidia.com/news/press-release-details/2025/NVIDIA-Accelerates-Robotics-Research-and-Development-With-New-Open-Models-and-Simulation-Libraries/default.aspx)
- [NVIDIA: New physical AI models and robot ecosystem](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Releases-New-Physical-AI-Models-as-Global-Partners-Unveil-Next-Generation-Robots/default.aspx)
- [NVIDIA: Physical AI to the real world](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-and-Global-Robotics-Leaders-Take-Physical-AI-to-the-Real-World/default.aspx)
- [Tesla AI & Robotics](https://www.tesla.com/AI)
- [Tesla Q2 2025 Update](https://www.tesla.com/sites/default/files/downloads/TSLA-Q2-2025-Update.pdf)
- [Li Auto Q1 2025 Results](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-announces-unaudited-first-quarter-2025-financial)
- [Li Auto launches Li i8](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-launches-li-i8-six-seat-battery-electric-family-suv/)
- [XPENG AI Day 2025 / VLA 2.0](https://www.xpeng.com/pressroom/news/019a56f54fe99a2a0a8d8a0282e402b7)
- [NIO 2024 Annual Report](https://ir.nio.com/system/files-encrypted/nasdaq_kms/assets/2025/04/09/0-38-33/Annual%20Report%202024.pdf)
- [NIO New ET5 / ET5T on NWM architecture](https://www.nio.com/news/20250525001)
- [小米汽车：Xiaomi MiMo-Embodied / XLA](https://www.xiaomiev.com/pilot)
- [华为乾崑智能技术大会：ADS 4 / HarmonySpace 5](https://auto.huawei.com/cn/news/2025/huawei-qiankun-intelligent-technology-launch/index.html)
- [长城汽车 2024 年年报摘要 PDF](https://res.gwm.com.cn/2025/03/30/1847201_131_c101.pdf)
- [长城汽车 Coffee OS 3](https://www.gwm.com.cn/news/3403366.html)
- [长城汽车与智源合作推进 AI 大模型](https://www.gwm.com.cn/news/3403430.html)
- [长城汽车 Coffee Agent 备案](https://www.gwm.com.cn/news/3403575.html)
- [长城汽车广州车展：VLA 辅助驾驶大模型](https://www.gwm.com.cn/news/3403819.html)
- [长城汽车全场景 NOA 全国开城](https://www.gwm.com.cn/news/3403542.html)
- [长城汽车与宇树科技达成战略合作](https://www.gwm.com.cn/news/3403667.html)
- [BMW Group: Humanoid robots in Plant Leipzig](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)
- [Mercedes-Benz: Apollo humanoid in production](https://group.mercedes-benz.com/company/production/procuction-network/mbdfc-humanoid-robots.html)

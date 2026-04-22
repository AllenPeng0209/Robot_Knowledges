---
type: topic
status: active
tags: [software, robotics, embodied-models, vla, inference]
updated: 2026-04-14
summary: 把具身大模型真正拆成 pretrain、post-train、action tokenization、memory、long-horizon planning 和 inference runtime 六层，避免把所有能力都压成一个“VLA 模型”。
---

# 具身大模型训练与推理栈 Embodied Model Training Inference｜专题

## 这页回答什么

具身大模型到底由哪些软件层组成，`VLA / world model / action tokenization / memory / long-horizon planning / edge-cloud split` 各自负责什么，以及谁更像 pretrain 公司、谁更像 post-train 公司、谁更像 inference runtime 提供方。

## 核心结论

- 具身大模型不是单层能力，而是一条 `pretrain -> post-train -> runtime` 生产线。
- 当前最容易被高估的是 pretrain 叙事，最容易被低估的是 `post-train data recipe` 和 `inference runtime`。
- 真正进入 deployment 以后，决定上限的往往不是模型大小，而是 `动作接口、记忆机制、任务分解和边云切分`。

## 六层拆解

| 层级 | 主要职责 | 典型问题 |
| --- | --- | --- |
| Pretrain | 多模态表征、语言对齐、视觉语义、动作先验 | 预训练语料是否足够接近机器人任务 |
| Post-train | 真机示教、纠正数据、场景微调、策略蒸馏 | 如何把通用能力压成场景可交付能力 |
| Action tokenization | 动作离散化、chunking、低层控制接口 | 高层 token 如何稳定落到控制频率 |
| Memory | 场景状态、任务历史、失败上下文、检索 | 跨 episode 和记忆回放怎么设计 |
| Long-horizon planning | 子任务拆解、技能调用、恢复策略 | 长任务如何防漂移、如何重试 |
| Inference runtime | edge-cloud split、batching、回退、监控 | 哪些推理必须本地，哪些可放云端 |

## 1. Pretrain 真正在学什么

- pretrain 更像建立 `视觉-语言-动作` 的共享表征和泛化先验。
- 这一层主要消化 `互联网视觉语料、机器人演示数据、仿真数据、多本体动作记录`。
- 对机器人而言，pretrain 的价值不是直接替代控制，而是降低新任务冷启动成本。

## 2. Post-train 为什么才是部署级壁垒

- post-train 负责把通用模型压成 `工位、物料、节拍、风险边界` 可接受的策略。
- 它通常包含 `场景 demonstration`、`failure/recovery`、`teleop correction`、`offline RL / preference shaping`。
- 对车厂和工业客户来说，post-train 比 pretrain 更接近真实价值，因为它决定良率、恢复率和上线速度。

## 3. Action tokenization 不只是动作编码

- action tokenization 决定大模型输出如何映射到 `末端位姿、速度、力矩、关节目标、技能调用`。
- 如果 token 太粗，策略表达力不够；如果 token 太细，推理与控制之间会不稳定。
- `ACT`、chunked action、skill token、subgoal token 都是在解决这个接口问题。

## 4. Memory 的真实作用

- 机器人 memory 不只是聊天上下文，而是 `任务状态 + 物体状态 + 空间状态 + 失败历史 + 人工接管记录`。
- 对长任务来说，memory 决定机器人能否知道“我做到哪一步了”“刚才为什么失败”“下一步该恢复哪一段”。
- memory 设计如果不和 log/replay/eval 打通，就很难形成可运维系统。

## 5. Long-horizon planning 不能只交给单一 VLA

- 长任务通常需要 `任务分解 -> 技能选择 -> 执行监控 -> 异常恢复 -> 回到主任务`。
- 这意味着 VLA 往往只是 planner 或 policy 的一部分，而不是完整执行栈。
- 在工业和仓储里，更现实的路线通常是 `模型 + skill runtime + task planner + recovery policy`。

## 6. Inference runtime 决定能否上线

- edge-cloud split 要先按时延和安全划分：
  - `本地必须跑`：控制闭环、安全 supervisor、关键感知、避障、接管。
  - `可边缘跑`：视觉理解、抓取点生成、短时任务规划。
  - `可云端跑`：大上下文规划、离线分析、批量回放、再训练。
- 对 deployment 而言，runtime 还要处理 `量化、回退、模型版本、健康检查、canary、rollback`。

## 谁更像哪一层玩家

| 玩家 | 更强层级 | 当前判断 |
| --- | --- | --- |
| [[10_Wiki/12_Players/01_Software_Models/Google DeepMind｜公司]] | pretrain + planner | 强在闭源大脑 benchmark 和 embodied reasoning |
| [[10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司]] | pretrain + runtime + sim infra | 强在模型、仿真和推理基础设施一体化 |
| [[10_Wiki/12_Players/01_Software_Models/Physical Intelligence｜公司]] | policy / post-train | 强在 robot policy recipe 和 action interface |
| [[10_Wiki/12_Players/01_Software_Models/Skild AI｜公司]] | pretrain + omni-bodied policy | 强在跨本体 foundation policy 叙事 |
| [[10_Wiki/12_Players/01_Software_Models/Hugging Face｜公司]] | open training stack | 强在开放生态、模型分发、LeRobot 工具链 |

## 对长城最重要的判断

- 长城不该把问题定义成“选哪家 VLA”，而该拆成：
  - 谁提供 pretrain benchmark
  - 谁帮助做场景 post-train
  - 谁负责 runtime 与 rollout
- 如果没有自己的 `action interface`、`memory schema`、`eval gate` 和 `runtime rollback`，外部大模型再强也很难稳定进厂。

## 相关页面

- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/ACT Action Chunking Transformer｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/Pi0 Pi05｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/GR00T｜方法]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人实时控制与边缘推理 Runtime｜系统]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人技能运行时与任务编排 Skill Runtime｜系统]]
- [[20_Research/21_Theses/02_Software_Governance/机器人 MLOps、DataOps 与发布治理｜专题]]

## 主要来源

- [Gemini Robotics](https://deepmind.google/technologies/gemini-robotics/)
- [Gemini Robotics brings AI into the physical world](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)
- [NVIDIA GR00T N1 announcement](https://nvidianews.nvidia.com/_gallery/download_pdf/67d9c5383d6332d0d0bc9af4/)
- [Physical Intelligence](https://www.physicalintelligence.company/)
- [LeRobot docs](https://huggingface.co/docs/lerobot/index)

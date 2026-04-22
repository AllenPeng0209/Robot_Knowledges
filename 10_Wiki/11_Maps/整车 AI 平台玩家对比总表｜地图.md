---
type: map
status: active
domain: automotive-ai
focus: [automakers, vla, world-model, cockpit-agent, vehicle-os, robotics, physical-ai]
aliases: [Automotive AI Platform Comparison Map]
tags: [map, automotive-ai, vla, world-model, agent, china, global]
updated: 2026-04-22
summary: 面向长城汽车技术战略研究的整车 AI 平台对比总表，统一梳理国内外关键玩家在驾驶模型、世界模型、座舱 Agent、OS 平台与机器人连接上的差异。
---

# 整车 AI 平台玩家对比总表｜地图

## 这页回答什么

如果后续要持续讨论 `理解生成一体化大模型`，这页回答的是一个基础问题：`行业里到底谁已经在按“整车 AI 平台”而不是“单点功能”推进`，以及这些玩家各自押注的路线有什么根本差异。

## 一句话判断

行业并没有收敛到一条统一路线，而是已经分化成六种典型打法：

- `车+机器人全栈 physical AI`：Tesla、小鹏
- `VLA Driver + 座舱 Agent + 车载 OS`：理想
- `世界模型 + 全域 OS + 自研芯片`：蔚来
- `自动驾驶与具身机器人同源基座模型`：小米
- `智驾 + 座舱 + 车控 + 车云平台输出`：华为乾崑
- `已有拼图但尚未完全收敛为统一平台`：长城

## 核心导航

- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车理解生成一体化大模型深度研究（VLA+世界模型×自动驾驶×座舱×机器人）｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城与核心竞企统一对比矩阵（VLA+世界模型+Agent+OS+机器人）｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城统一任务模型与统一世界模型架构草图（自动驾驶×座舱×机器人）｜专题]]
- [[10_Wiki/12_Players/11_Automakers/长城汽车 GWM｜公司]]
- [[10_Wiki/12_Players/11_Automakers/理想汽车 Li Auto｜公司]]
- [[10_Wiki/12_Players/11_Automakers/小鹏汽车 XPeng｜公司]]
- [[10_Wiki/12_Players/11_Automakers/蔚来汽车 NIO｜公司]]
- [[10_Wiki/12_Players/11_Automakers/小米汽车 Xiaomi EV｜公司]]
- [[10_Wiki/12_Players/04_Public_Platforms/华为乾崑 HUAWEI ADS HarmonySpace｜公司]]
- [[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]]
- [[10_Wiki/12_Players/01_Software_Models/Google DeepMind｜公司]]
- [[10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/小米 MiMo-Embodied 与 XLA｜方法]]

## 中国核心玩家总表

| 玩家 | 公开主轴 | 驾驶侧路线 | 座舱侧路线 | 机器人/具身连接 | 底座/平台 | 当前阶段 | 我的判断 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [[10_Wiki/12_Players/11_Automakers/长城汽车 GWM｜公司]] | `VLA 辅助驾驶 + Coffee GPT/Agent + 宇树合作` | 已公开 `VLA辅助驾驶大模型` 与 `CP Master` | `Coffee OS 3`、`Coffee GPT`、`Coffee Agent` 备案 | 与宇树合作，覆盖 `越野车+机器狗`、智造升级、服务机器人 | `Coffee OS` + 智驾栈 + 合作生态 | 已有多块拼图，但缺统一对外总图 | `有基础、有场景，但还不是完整整车 AI 平台叙事` |
| [[10_Wiki/12_Players/11_Automakers/理想汽车 Li Auto｜公司]] | `VLA Driver + Li Xiang Tong Xue Agent + Li Halo OS` | `MindVLA / VLA Driver` | `Li Xiang Tong Xue Agent` | 机器人公开路线弱 | `Li Halo OS` | 对车端最完整 | `中国车企里整车 AI 平台叙事最完整的样本之一` |
| [[10_Wiki/12_Players/11_Automakers/小鹏汽车 XPeng｜公司]] | `VLA 2.0 + physical world model + IRON` | `VLA 2.0` | 座舱不是当前主叙事重点 | `IRON`、工厂实训、量产基地 | `图灵芯片 + physical AI 技术树` | 最激进的车厂 physical AI 路线 | `最像把智能车公司外扩成机器人公司` |
| [[10_Wiki/12_Players/11_Automakers/蔚来汽车 NIO｜公司]] | `NIO WorldModel + SkyOS + NX9031` | `NWM + NADArch 2.0` | 通过 `SkyOS` 统一数字座舱 | 机器人公开路线不强 | `SkyOS + NX9031` | 平台化推进最系统 | `世界模型工程化和全域 OS 路线最值得研究` |
| [[10_Wiki/12_Players/11_Automakers/小米汽车 Xiaomi EV｜公司]] | `MiMo-Embodied + XLA` | `XLA` | 有动态语音控车与认知推理，但未形成独立座舱 Agent 主叙事 | 自动驾驶与具身机器人同源，已有工厂试训信号 | `MiMo-Embodied` 具身基座模型 | 基座强、部署早期 | `同源化方向很关键，但量产落地节奏仍早期` |
| [[10_Wiki/12_Players/04_Public_Platforms/华为乾崑 HUAWEI ADS HarmonySpace｜公司]] | `ADS 4 + HarmonySpace 5 + XMC + 车云` | `ADS 4`，采用 `世界引擎 + 世界行为模型` | `HarmonySpace 5 + MoLA` | 非机器人 OEM，但具备跨车型平台输出能力 | `智驾 + 座舱 + 车控 + 车云` | 平台方案成熟度高 | `不是整车厂，但对 OEM 自研平台形成直接压力` |

## 全球基准玩家

这些公司不一定和中国车企处于同一产业角色，但它们定义了行业基线。

| 玩家 | 角色 | 关键公开路线 | 对长城的参考价值 |
| --- | --- | --- | --- |
| [[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]] | 车厂全栈 physical AI 标杆 | `vehicles, robots and more`；车辆 autonomy 与机器人放在同一条 AI 主线 | 看 `车厂如何把自动驾驶、制造、机器人压成同一条公司级主线` |
| [[10_Wiki/12_Players/01_Software_Models/Google DeepMind｜公司]] | 机器人大脑平台 | `Gemini Robotics / ER / On-Device / SDK` | 看 `VLA、端侧部署、安全 benchmark` 的前沿上限 |
| [[10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司]] | physical AI 基础设施平台 | `GR00T + Cosmos world models + Isaac + Newton` | 看 `世界模型、仿真、评测、训练编排` 如何产品化 |

## 路线分型

| 类型 | 代表玩家 | 核心特征 | 对长城的启示 |
| --- | --- | --- | --- |
| 车端体验收敛型 | 理想 | 把驾驶、座舱、OS 收敛成统一用户体验平台 | 长城必须把智驾和座舱从“两条产品线”讲成“一套智能平台” |
| 工程平台收敛型 | 蔚来 | 强调 `世界模型 + OS + 芯片 + 架构` | 长城不能只讲功能，必须补平台层和系统层 |
| physical AI 扩张型 | 小鹏、Tesla | 从自动驾驶外扩到 humanoid/robotics | 长城应借鉴统一技术树，但不必照抄整机路线 |
| 同源基座模型型 | 小米 | 自动驾驶与具身智能共享基座模型 | 长城应更早明确 `车-机器人技术同源` 的方法论 |
| 平台输出型 | 华为乾崑 | 把智驾、座舱、车控、车云对外平台化 | 长城若不形成自有平台，未来会被平台方案商直接对比 |
| 拼图待收敛型 | 长城 | 智驾、座舱、机器人各有起点，但尚未统一 | 当前最重要任务不是补单点功能，而是补统一架构与统一叙事 |

## 对长城最关键的结论

- `第一`，长城现在最缺的不是某个单点模型，而是 `能同时统领智驾、座舱、机器人` 的公开技术主轴。
- `第二`，长城不需要一开始复制 Tesla 或小鹏的整机路线，但必须尽快建立 `统一任务模型 + 统一世界模型 + 统一 Agent Runtime` 的平台框架。
- `第三`，如果长城继续分条线推进，用户会把它拿去分别对比理想、蔚来、华为、小鹏；如果长城能收敛成一套平台，它才有资格按“整车 AI 平台”参与竞争。

## 相关页面

- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车VLA+世界模型技术战略（自动驾驶×机器人×座舱）｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车理解生成一体化大模型深度研究（VLA+世界模型×自动驾驶×座舱×机器人）｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城与核心竞企统一对比矩阵（VLA+世界模型+Agent+OS+机器人）｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城统一任务模型与统一世界模型架构草图（自动驾驶×座舱×机器人）｜专题]]

## 主要来源

- [长城汽车：VLA辅助驾驶大模型](https://www.gwm.com.cn/news/3403819.html)
- [长城汽车：Coffee OS 3](https://www.gwm.com.cn/news/3403366.html)
- [长城汽车：Coffee Agent 备案](https://www.gwm.com.cn/news/3403575.html)
- [长城汽车：与宇树科技达成战略合作](https://www.gwm.com.cn/news/3403667.html)
- [Li Auto Q1 2025 Results](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-announces-unaudited-first-quarter-2025-financial)
- [Li Auto launches Li i8](https://ir.lixiang.com/zh-hans/news-releases/news-release-details/li-auto-inc-launches-li-i8-six-seat-battery-electric-family-suv/)
- [XPENG AI Day 2025 / VLA 2.0](https://www.xpeng.com/pressroom/news/019a56f54fe99a2a0a8d8a0282e402b7)
- [NIO 2024 Annual Report](https://ir.nio.com/system/files-encrypted/nasdaq_kms/assets/2025/04/09/0-38-33/Annual%20Report%202024.pdf)
- [NIO New ET5 / ET5T Launch](https://www.nio.com/news/20250525001)
- [小米汽车：Xiaomi MiMo-Embodied / XLA](https://www.xiaomiev.com/pilot)
- [华为乾崑智能技术大会：ADS 4 / HarmonySpace 5 / XMC](https://auto.huawei.com/cn/news/2025/huawei-qiankun-intelligent-technology-launch/index.html)
- [Tesla AI & Robotics](https://www.tesla.com/AI)
- [Google DeepMind: Gemini Robotics](https://deepmind.google/blog/gemini-robotics-brings-ai-into-the-physical-world/)
- [NVIDIA: New physical AI models and robot ecosystem](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Releases-New-Physical-AI-Models-as-Global-Partners-Unveil-Next-Generation-Robots/default.aspx)

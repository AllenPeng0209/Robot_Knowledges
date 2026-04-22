---
type: thesis
status: active
confidence: medium
time_horizon: 2-5年
tags: [thesis, robotics, deployment, commercialization]
importance: high
updated: 2026-04-09
summary: 机器人行业最难的不是做出一次性 demo，而是把系统稳定地跑进现场、班次和单位经济性里。
---

# 从 Demo 到 Deployment｜专题

## 问题

- 为什么机器人行业经常 demo 很强，但真正部署很慢？

## 结论

- 核心目标是可靠、可重复部署；成本/性能比、产品化速度和工具链重要，是因为它们能降低这种可重复部署的门槛。

## 论据

- [[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]] 说明强模型叙事必须接受真实工位、工时和故障率的检验。
- [[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]] 说明即便拥有制造和 AI 优势，也仍要回答内部部署规模和稳定性。
- [[10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司]] 说明更低价格、更快产品化和更广装机扩散，是 deployment thesis 的另一面：先让 adoption 发生，再看使用深度能否继续抬升。
- [[10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司]] 说明部署难题也依赖仿真、训练和工具链，基础设施不是旁观者。
- 机器人一旦进入现场，决策标准就会从“会不会”切换成“能不能持续跑、出了问题谁修、回本多久”。

## 反论据

- 模型能力、仿真和硬件成本都在快速改善，部署拐点可能比市场预期来得更快。
- 某些受限场景其实不需要通用智能，只要把任务边界收窄，部署难度会显著下降。
- 如果客户愿意为缺工、危险工位和品牌展示付费，早期部署也可能先跑通局部经济性。

## 我当前判断

- 接下来两三年，机器人行业最值钱的不是“最惊艳 demo”，而是“能稳定跑完整个班次”的样本。
- 所以我更看重部署时长、重复工位数量、维护负担、多站点复制，以及降本后 adoption 能否明显放大，而不是单次能力上限。

## 什么会让我改观

- 出现跨季度、跨场景、低人工介入的多站点部署案例，我会明显上调行业兑现速度判断。
- 如果统一模型在长时任务与异常恢复上持续突破，demo 与 deployment 的距离会缩短。
- 如果硬件成本继续快速下行，同时产品化速度带来更大装机扩散，很多过去算不过账的场景会突然成立。

## 相关页面

- [[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]]
- [[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]]
- [[10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司]]
- [[10_Wiki/12_Players/01_Software_Models/NVIDIA｜公司]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[20_Research/21_Theses/车厂入局机器人逻辑｜专题]]
- [[20_Research/21_Theses/大厂入局机器人逻辑｜专题]]

## 主要来源

- [Figure at BMW, November 19, 2025](https://www.figure.ai/news/production-at-bmw)
- [Tesla Q1 2025 Update Letter, April 22, 2025](https://ir.tesla.com/_flysystem/s3/sec/000162828025018851/tsla-20250422-gen.pdf)
- [Unitree G1 Product Page](https://www.unitree.com/en/g1)
- [NVIDIA Project GR00T and Isaac Robotics Platform, March 18, 2024](https://nvidianews.nvidia.com/news/foundation-model-isaac-robotics-platform)

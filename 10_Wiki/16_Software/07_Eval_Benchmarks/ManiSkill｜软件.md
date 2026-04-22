---
type: concept
subtype: software
status: active
name_cn: ManiSkill
name_en: ManiSkill
aliases: [ManiSkill benchmark]
tags: [concept, robotics, software, benchmark, simulation, maniskill]
importance: high
updated: 2026-04-14
summary: ManiSkill 是机器人 manipulation benchmark 里最值得长期跟踪的开源平台之一，优势不只是仿真，而是标准任务集、高吞吐基线、数据采集、domain randomization 和 sim2real 工具被放进同一工作流。
---

# ManiSkill｜软件

## 定义

ManiSkill 是面向机器人 manipulation 与相关任务的开源平台，兼具 `仿真环境 + benchmark suite + baseline + data collection + sim2real tools` 属性。

## 为什么重要

- 很多机器人团队会说“我们在 manipulation 上更强”，但没有统一 benchmark。
- ManiSkill 的价值就在于把不同难度、不同任务类型和不同输入模态放进一个公开比较框架里。
- 它是少数同时兼顾 `训练、benchmark、数据采集、domain randomization、sim2real` 的开源项目。

## 它最强的地方

### 1. 标准 benchmark 任务集

- 官方基线文档明确给出 standard benchmark。
- 包括 small set 和 large set，两类都支持 state-based 和 visual-based 设置。
- 这让研究团队和工程团队都能在同一套任务上比较。

### 2. 任务覆盖面广

- 官方说明 benchmark 涵盖 dextrous manipulation、table-top manipulation、mobile manipulation、locomotion 等不同问题。
- 这意味着它不是只测单一抓取动作。

### 3. 高吞吐 + baseline

- 官方不仅给环境，还给 tested baselines 和结果链接。
- 这让 ManiSkill 更像 benchmark harness，而不是只有 simulator。

### 4. 数据采集与 sim2real 工具

- 最新文档把 data collection、domain randomization、Sim2Real tools 都放进 user guide。
- 这说明 ManiSkill 正在向 `benchmark + data + transfer` 一体化发展。

## 最适合什么

- manipulation policy baseline
- mobile manipulation 研究对比
- 公开 benchmark 复现
- data generation 与 early-stage sim2real

## 主要边界

- 它更适合研究、实验和内部 benchmark，不是完整 deployment OS。
- 它不能替代 [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]] 里的治理制度。
- 也不替代工业 test lab 和现场 SAT。

## 对长城的意义

- 如果长城要建立 manipulation / mobile manipulation 的内部标准 benchmark，ManiSkill 非常适合做第一层对照组。
- 最适合拿它做：
  - 算法基线
  - 回归测试
  - sim2real 前置筛选
- 但长城仍应叠加 `车间镜像任务 + OOD 料件集 + continuous-run regression`。

## 相关页面

- [[10_Wiki/16_Software/07_Eval_Benchmarks/机器人评测与 Benchmark 工具栈｜专题]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/机器人训练框架 Training Frameworks｜专题]]
- [[10_Wiki/16_Software/04_Frameworks_Simulation/机器人仿真平台 Simulation Platforms｜专题]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/机器人连续运行、OOD 与场景基准｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人评测制度工程｜专题]]

## 主要来源

- [ManiSkill Documentation](https://maniskill.readthedocs.io/en/latest/)
- [ManiSkill Baselines](https://maniskill.readthedocs.io/en/latest/user_guide/reinforcement_learning/baselines.html)
- [ManiSkill Data Collection](https://maniskill.readthedocs.io/en/latest/user_guide/data_collection/index.html)

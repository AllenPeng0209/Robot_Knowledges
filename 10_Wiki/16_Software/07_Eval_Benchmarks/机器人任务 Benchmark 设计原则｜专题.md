---
type: concept
subtype: topic
status: active
name_cn: 机器人任务 Benchmark 设计原则
name_en: Robot Task Benchmark Design Principles
aliases: [benchmark design principles, task benchmark card]
tags: [concept, robotics, benchmark, design-principles]
importance: medium
updated: 2026-04-14
summary: 好 benchmark 的核心不是任务名，而是任务边界、输入约束、重试口径、teleop 口径、场景分布和日志可追溯性被定义清楚。
---

# 机器人任务 Benchmark 设计原则｜专题

## 这页回答什么

如果你要自己设计机器人任务 benchmark，怎样设计才不会沦为“各讲各的 demo”。

## 核心结论

一个可用的机器人 benchmark，至少要同时定义清楚：

- task boundary
- input distribution
- success / retry / teleop 口径
- time budget
- safety boundary
- log / replay requirement

## 七条设计原则

### 1. 用任务单元，不用模型名

- benchmark 的主索引应该是任务卡，而不是某个模型版本或供应商名。

### 2. 明确成功口径

- 至少区分：
  - 首次成功率
  - 含自主重试成功率
  - 含 teleop 最终完成率

### 3. 明确分布

- 必须说明样本里有哪些：
  - SKU / 物体
  - lighting
  - 工装
  - 起始位姿
  - 地图变化

### 4. 明确时间预算

- 工业和商业场景都必须把 cycle time 放进 benchmark。

### 5. 明确恢复逻辑

- benchmark 不该只看失败，而要看失败后如何恢复。

### 6. 强制日志与 replay

- 没有原始日志和 replay，benchmark 结果很难真正复核。

### 7. 场景要能复刻

- apparatus、工装、站位和初始化流程都应该尽量标准化。

## 推荐的 benchmark card 字段

- task name
- task objective
- start condition
- stop condition
- allowed retries
- teleop policy
- time budget
- safety constraints
- sensor set
- input distribution
- output metrics
- log / replay package id

## 对长城的意义

- 长城后面做供应商比较时，最重要的不是多复杂的 dashboard，而是先有统一 benchmark card。
- 只要 benchmark card 固定，后面不管是宇树、优必选、移动操作 partner 还是内部团队，都能在一张表上比较。

## 相关页面

- [[10_Wiki/16_Software/07_Eval_Benchmarks/机器人评测与 Benchmark 工具栈｜专题]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/NIST 机器人标准测试方法｜专题]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/机器人连续运行、OOD 与场景基准｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人评测制度工程｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人场站验收 SAT 与试点准入｜专题]]

## 主要来源

- [NIST Standard Test Methods for Response Robots](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots)
- [NIST Perception Performance of Robotic Systems](https://www.nist.gov/programs-projects/perception-performance-robotic-systems)
- [ManiSkill Baselines](https://maniskill.readthedocs.io/en/latest/user_guide/reinforcement_learning/baselines.html)

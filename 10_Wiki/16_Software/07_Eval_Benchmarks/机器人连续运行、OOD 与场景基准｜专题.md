---
type: concept
subtype: topic
status: active
name_cn: 机器人连续运行、OOD 与场景基准
name_en: Robot Endurance, OOD and Scenario Benchmarks
aliases: [continuous-run benchmark, OOD benchmark, scenario benchmark]
tags: [concept, robotics, benchmark, endurance, ood, scenario]
importance: high
updated: 2026-04-14
summary: 真正接近 deployment 的 benchmark 不能只测单回合成功率，还必须把连续运行、分布漂移、异常恢复和场景镜像纳入同一套场景基准。
---

# 机器人连续运行、OOD 与场景基准｜专题

## 定义

这页关注的是最接近 deployment 的 benchmark 维度：

- 连续运行
- OOD
- 场景镜像
- 异常恢复
- 人工接管负担

它们通常不会在单次公开视频里暴露，却最影响是否能上线。

## 为什么重要

- 单回合成功率太容易被“最有利条件”美化。
- 机器人现场失败往往来自 lighting、sensor drift、不同 SKU、地图变化、网络波动和热稳定性。
- 所以 serious benchmark 必须往 `多回合、多小时、多分布` 方向走。

## 四个最关键的 deployment benchmark 维度

### 1. continuous-run

- 看的是 8 小时、24 小时、7 天运行后是否还稳定。
- 核心指标包括：
  - robot-hours
  - intervention / 100 robot-hours
  - 平均恢复时间
  - 版本回归后 endurance 变化

### 2. OOD

- 重点不是抽象“泛化”，而是具体变化：
  - 新物体 / 新 SKU
  - 反光 / 黑色 / 透明 / 柔性件
  - 地面变化、遮挡、灯光变化
  - 地图更新、门禁状态、电梯等待

### 3. scenario benchmark

- 应该把场景单位固定成 task card，而不是视频片段。
- 比如：
  - 箱体抓取
  - 工位上下料
  - 抽屉/柜门操作
  - 线边配送
  - 返航充电

### 4. teleop-assisted autonomy

- deployment 里不能把 teleop 藏进总成功率。
- 需要单独统计：
  - teleop 次数
  - teleop 时长
  - teleop 后恢复为 autonomy 的比例
  - 回流为训练数据的比例

## 一句话判断

- `公开 benchmark` 更擅长比算法。
- `continuous-run + OOD + scenario benchmark` 才更擅长比 deployment readiness。

## 对长城的意义

- 长城如果要做供应商比较，不能只要一张 task success 表。
- 至少要再叠三层：
  - `site mirror scene set`
  - `OOD material set`
  - `continuous-run regression set`
- 这三层一旦固定下来，评测就从“演示判断”升级成“产品判断”。

## 相关页面

- [[10_Wiki/16_Software/07_Eval_Benchmarks/机器人评测与 Benchmark 工具栈｜专题]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/机器人任务 Benchmark 设计原则｜专题]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/ManiSkill｜软件]]
- [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人评测制度工程｜专题]]

## 主要来源

- [NIST Perception Performance of Robotic Systems](https://www.nist.gov/programs-projects/perception-performance-robotic-systems)
- [NIST Performance of Human-Robot Interaction](https://www.nist.gov/programs-projects/performance-human-robot-interaction)
- [ManiSkill Baselines](https://maniskill.readthedocs.io/en/latest/user_guide/reinforcement_learning/baselines.html)

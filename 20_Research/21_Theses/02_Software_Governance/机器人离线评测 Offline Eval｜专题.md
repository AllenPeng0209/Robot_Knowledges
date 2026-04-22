---
type: thesis
status: active
confidence: high
time_horizon: 1-3年
importance: high
tags: [thesis, robotics, offline-eval, evaluation, benchmark]
updated: 2026-04-14
summary: 机器人离线评测的作用，不是证明系统已经可部署，而是用可复现数据集、回放和标准任务先过滤掉明显不合格的感知、策略和规划版本。
---

# 机器人离线评测 Offline Eval｜专题

## 问题

机器人在真正进入 test lab、试点站点和客户现场前，应该先用什么离线评测方法，把明显不成熟的模型和策略挡在外面。

## 一句话判断

`offline eval` 是部署前的第一道闸门，但不是最后一道证明。它最适合回答三件事：

- 这个版本有没有明显退化
- 这个版本在已知数据分布里是否稳定
- 这个版本值不值得进入更贵的真机和现场测试

它不适合单独回答“这个机器人已经能商业化上线”。

## 离线评测到底在评什么

| 层级 | 评测对象 | 典型输入 | 典型输出 |
| --- | --- | --- | --- |
| 感知离线评测 | detection、segmentation、pose、tracking | 图像、点云、IMU、标注集 | 识别精度、漏检率、延迟 |
| 策略离线评测 | IL policy、VLA policy、offline RL policy | episode、state-action 序列、回放数据 | success proxy、loss、OOD 退化 |
| 规划离线评测 | motion planner、grasp planner、task planner | 地图、障碍、任务脚本 | 可行率、碰撞率、规划时间 |
| 安全离线评测 | safety supervisor、guardrail、limit checker | 事件日志、回放、异常注入 | 误报、漏报、触发延迟 |
| 运维离线评测 | rollout config、任务模板、任务编排 | replay、事件流、配置版本 | 配置冲突率、异常恢复路径覆盖 |

## 为什么这层仍然不可省

- 真机时间最贵，现场风险最高，offline eval 是最低成本的第一轮筛选。
- 多模型、多版本并行时，没有离线评测，团队很容易只凭 demo 视频做判断。
- 对长城这类车厂，离线评测还能把供应商版本先放到统一门槛上，避免一上站点才发现基础问题。

## 一个可执行的 offline eval 栈

### 1. 数据集评测

- 用标准任务集、回放包和失败片段做固定测试集。
- 强制区分：
  - `train / val / test`
  - `site-held-out`
  - `object-held-out`
  - `failure-heavy split`
- 对车厂内部，至少应额外保留：
  - 新工位
  - 新物料
  - 夜班/逆光/反光
  - dirty sensor

### 2. 回放评测 replay eval

- 对 perception、task logic、safety events，回放往往比重新跑真机更快。
- 必须评：
  - 事件检测是否稳定
  - replay 中的任务判断是否与当时现场一致
  - 新版本是否修复老问题、又引入新问题

### 3. 策略评测

- 对模仿学习、VLA、offline RL，不要只看一个 aggregate score。
- 更有价值的是：
  - 首动作正确率
  - 子任务完成率
  - 长 horizon rollout 成功 proxy
  - failure mode 分布
  - intervention-sensitive 场景表现

### 4. 安全规则评测

- safety supervisor 也应该先离线跑事件集。
- 重点看：
  - protective stop 触发是否及时
  - 明显危险动作是否被 gate 住
  - 误报是否高到影响节拍

## 离线评测最常见的四个坑

### 1. 数据泄漏

- 同一站点、同一物体、同一路径被切进 train 和 test，会让成绩虚高。
- 机器人比通用视觉更容易数据泄漏，因为 episode 高度相关。

### 2. 用 proxy 代替真实任务

- loss 下降不等于任务更稳。
- 一些 policy 在离线指标上更好，但上线后恢复能力更差。

### 3. 忽略长尾失败

- 离线评测如果只看平均值，会遮住最贵的尾部事故。
- 更应该额外统计：
  - rare event set
  - recovery set
  - teleop before/after set

### 4. 把 offline eval 当上线许可

- offline eval 只能证明“值得进下一关”。
- 不能替代：
  - 真机 endurance
  - site acceptance
  - online canary

## 当前值得参考的外部方法

- `NIST` 的价值在于把 perception、manipulation、HRI 拆成可重复的 test methods、metrics 和 datasets。
- `Benchmarking Offline RL on Real-Robot Hardware` 的价值在于提醒行业：离线指标和真机表现并不天然一致，必须看真实硬件表现。
- `FurnitureBench` 这类 benchmark 的价值，是把长时序 manipulation 从单帧感知问题提升为多步任务问题。

## 我建议长城内部怎么做

### 建一个四层 offline eval gate

1. `P0 感知 gate`
   - 不过关不准进真机
2. `P1 回放 gate`
   - 老故障不能复发
3. `P2 任务 gate`
   - 关键子任务指标不退化
4. `P3 风险 gate`
   - 安全误触发和漏触发都在阈值内

### 每次版本评审必须回答

- 相比上一版，哪个任务更好了
- 哪些场景退化了
- 是否只在 seen site 里更好
- 哪些 failure case 仍未解决
- 为什么值得进 canary

## 和其他页面的关系

- `offline eval` 负责前置筛选。
- `online eval / canary / rollback` 负责真实 deployment 观测。
- `safety gating` 负责上线时的动作边界。
- `SAT` 负责客户现场最终交付判定。

这四层缺一不可。

## 相关页面

- [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人在线评测、Canary 与 Rollback｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人安全闸门 Safety Gating｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人场站验收 SAT 与试点准入｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/DAgger Dataset Aggregation｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/强化学习 Reinforcement Learning｜方法]]
- [[10_Wiki/16_Software/02_Learning_Methods/Fleet Learning 与 Online Adaptation｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据飞轮 Data Flywheel｜专题]]

## 主要来源

- [NIST Perception Performance of Robotic Systems](https://www.nist.gov/programs-projects/perception-performance-robotic-systems)
- [Performance of Human-Robot Interaction | NIST](https://www.nist.gov/programs-projects/performance-human-robot-interaction)
- [Benchmarking Offline Reinforcement Learning on Real-Robot Hardware](https://arxiv.org/abs/2307.15690)
- [FurnitureBench: Reproducible Real-World Benchmark for Long-Horizon Complex Manipulation](https://arxiv.org/abs/2305.12821)

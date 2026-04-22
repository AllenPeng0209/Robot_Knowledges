---
type: thesis
status: active
confidence: high
time_horizon: 1-3年
importance: high
tags: [thesis, robotics, benchmark, evaluation, testing, test-lab, deployment]
updated: 2026-04-14
summary: 机器人行业下一阶段的分水岭，不是谁 demo 最惊艳，而是谁拥有把任务成功率、安全、恢复、长时运行、OOD、在线 rollout 和场站验收统一进同一套评测体系的能力。
---

# 机器人 benchmark、eval 与 test lab｜专题

## 问题

如果要判断一个机器人系统到底是 `会演示`，还是 `能部署`，应该用什么 benchmark、eval 和 test lab 体系来做判断。

## 一句话判断

机器人行业不存在一个万能 leaderboard。真正有效的评测体系必须同时覆盖：

- `任务成功率`
- `安全`
- `恢复能力`
- `连续运行`
- `OOD`
- `场站验收`
- `teleop-assisted autonomy`

谁把这七层做成统一语言，谁就更接近 deployment 时代的真正壁垒。

## 为什么这层现在变成关键分水岭

- 机器人行业已经不缺漂亮 demo，缺的是不同厂商之间可比较、可复现、可验收的能力口径。
- 如果没有统一 eval，所有人都会拿最有利的场景、最短的片段、最熟悉的工位来讲故事。
- 对采购方、集成方和车厂来说，真正要的不是“最强案例”，而是 `在我的场景里，连续跑多久、失误多少次、出事怎么停、故障多久恢复`。

## 评测不能只做一层

| 层级 | 目标 | 典型问题 |
| --- | --- | --- |
| 离线模型评测 | 看感知 / 策略 / 规划的离线指标 | 离线高分不代表上线稳定 |
| 单任务工位评测 | 看一个动作能否稳定完成 | 容易忽略连续运行与异常恢复 |
| 集成系统评测 | 看感知、控制、算力、通信串起来是否稳定 | 最容易暴露时间同步和资源争用问题 |
| 长时 endurance 测试 | 看跨班次、跨天运行能力 | 是 demo 和 deployment 最大分水岭 |
| 场站验收 SAT | 看能否在真实站点交付 | 是采购和上线的最终关口 |
| 线上持续评估 | 看现场 drift、长尾异常和版本回归 | 决定是否能持续 scale |

## 评测拆分导航

- [[20_Research/21_Theses/02_Software_Governance/机器人离线评测 Offline Eval｜专题]]：解决“哪个版本值得进真机和站点”
- [[20_Research/21_Theses/02_Software_Governance/机器人在线评测、Canary 与 Rollback｜专题]]：解决“上线后怎么小流量验证、扩量和止损”
- [[20_Research/21_Theses/02_Software_Governance/机器人安全闸门 Safety Gating｜专题]]：解决“运行时如何把危险动作挡在事故前”
- [[20_Research/21_Theses/02_Software_Governance/机器人场站验收 SAT 与试点准入｜专题]]：解决“站点为什么签收，为什么复购”

## 七个必须覆盖的维度

### 1. 任务成功率

- 不能只统计“是否完成”，还要看：
  - `首轮成功率`
  - `含一次自主重试后的成功率`
  - `含 teleop 干预后的最终完成率`
  - `单位时间产出`
- 对装配、抓取、搬运、巡检等任务，要明确 task boundary，不然不同团队的成功率没有可比性。
- 典型误区是只报最优场景的平均值，而不报分布、尾部失败模式和 SKU / 物体变化后的衰减。

### 2. 安全

- 安全不是单独做认证部门的事，而应进入日常 eval。
- 最少要覆盖：
  - `protective stop / emergency stop` 触发频次
  - 误报与漏报
  - 接触前减速、接触后停机与 safe state
  - 失联、掉电、算力过载、传感器故障时的降级策略
- 工业与服务机器人要分别对照 `ISO 10218-1:2025`、`ISO 10218-2:2025` 和正在更新的 `ISO/FDIS 13482` 去看。

### 3. 恢复能力

- 很多机器人不是败在“第一次失败”，而是败在“失败一次以后就要靠现场工程师手工恢复”。
- 所以要单独评：
  - `自主恢复率`
  - `远程人工恢复率`
  - `平均恢复时间`
  - `恢复后是否继续完成原任务`
- 恢复能力越强，`人机比` 和服务成本越低。

### 4. 连续运行

- 机器人必须从单次成功切到 `班次级`、`周级` 指标。
- 关键看：
  - `连续运行小时数`
  - `每 100 robot-hours 的 fault / intervention 次数`
  - `MTBF / MTTR`
  - 热稳定、漂移、标定衰减、网络抖动影响
- 真正接近 deployment 的团队，都会把 endurance test 当成主战场，而不是补充项。

### 5. OOD

- OOD 在机器人里不是学术附加题，而是现场常态。
- 需要主动设计场景去测：
  - 新物体 / 新 SKU
  - 反光、透明、黑色、柔性物体
  - 光照变化、地面污染、局部遮挡
  - 地图变化、临时障碍、网络波动
  - 传感器偏移、相机污损、时间同步异常
- 如果 OOD 不单独测，现场一旦换物料、换地面、换灯光，成功率会突然断崖。

### 6. 场站验收

- 场站验收不是形式流程，而是机器人商业化里最关键的转折点。
- 一个像样的 SAT 至少要覆盖：
  - 安装、标定、地图/工装/站点配置
  - 安全联锁、e-stop、网络与权限检查
  - 任务跑通阈值、连续运行阈值、异常恢复阈值
  - 责任边界、日志留存、回退方案
- NIST / ASTM 的方法论价值很大，因为它强调 `低成本可复制 test apparatus + 标准化任务 + 可量化 performance data`。

### 7. Teleop-assisted autonomy

- 这层必须单独列，不应该被藏在“总成功率”里。
- 关键指标包括：
  - `每 100 robot-hours 的 teleop 分钟数`
  - `每 100 任务需要的 teleop 次数`
  - teleop 后恢复到 autonomy 的比例
  - teleop 数据是否结构化回流训练
- 我更建议把机器人 autonomy 分成三档：
  - `A0 纯人工`
  - `A1-A3 需要不同程度远程介入`
  - `A4+ 大多数任务可自主完成`
- 这样更符合商业现实，也更适合长城做阶段性 KPI。

## Test lab 应该怎么搭

### 我建议的五层 test lab

1. `模块实验台`
   - 单独测相机、LiDAR、tactile、IMU、执行器、算力板、网络
2. `标准任务工位`
   - 抓取、插接、搬运、开关门、上料、下料、补货、巡检点位
3. `长时 endurance 环境`
   - 连续 8 小时、24 小时、7 天稳定性
4. `场站数字镜像`
   - 尽量复刻车间、仓库、园区的真实环境变化
5. `试点现场闭环`
   - 把每一次故障和干预都回流成下轮测试用例

### 评测原则

- 用 `任务单元` 而不是用“模型代号”做主索引。
- 用 `分布` 而不是单个平均值。
- 所有通过率都要写清楚是否包含重试与 teleop。
- 所有安全指标都要能追溯到日志、视频、事件和版本号。

## 权威标准与方法论参考

- `NIST` 的价值在于把机器人能力拆成可重复测试的方法和工装，并明确服务 `evaluation、procurement、training、acceptance testing`。
- `ASTM E2853/E3310` 这类方法提醒我们：评测的不只是机器人，还包括 `remote operator proficiency` 和人机系统整体表现。
- `ISO 10218-1/2:2025` 把安全从“机器人本体”扩展到“机器人应用与 robot cell 集成”。
- `ISO/FDIS 13482` 则更接近未来服务机器人和职业服务场景的人机接触安全框架。

## 我当前判断

- 未来两三年，机器人公司的真正差距会越来越体现在 `eval discipline`，而不是单次 demo 上限。
- `site acceptance + endurance + teleop-assisted autonomy` 会成为比公开视频更有信息量的三个信号。
- 采购方和车厂如果没有自己的统一 scorecard，最后一定会被供应商各自的话术牵着走。

## 对长城的启发

- 长城应该尽快建立一套 `跨供应商、跨本体、跨场景` 的统一评测卡，而不是让每家合作伙伴自己定义成功。
- 这套卡最少要包含：
  - 任务成功率
  - 安全事件
  - 恢复时间
  - 连续运行
  - OOD 压测
  - 场站验收
  - teleop 指标
- 长城的 test lab 不该只服务研发，还要服务 `采购、试点上线、事故复盘、供应商淘汰和下一轮招标`。
- 早期最该盯的不是“零 teleop”，而是 `teleop 分钟数下降速度` 和 `远程恢复后继续完成任务的比例`。
- 如果长城未来要管理多家机器人伙伴，这套 eval 体系本身就会成为平台话语权。

## 相关页面

- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人离线评测 Offline Eval｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人在线评测、Canary 与 Rollback｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人安全闸门 Safety Gating｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人场站验收 SAT 与试点准入｜专题]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/机器人评测与 Benchmark 工具栈｜专题]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/NIST 机器人标准测试方法｜专题]]
- [[10_Wiki/16_Software/07_Eval_Benchmarks/ManiSkill｜软件]]
- [[20_Research/21_Theses/机器人标准安全合规与责任｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人数据闭环与试点KPI｜专题]]
- [[20_Research/21_Theses/长城汽车机器人布局战略｜专题]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]
- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人感知栈：3D视觉、LiDAR、tactile、IMU｜系统]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/15_Hardware/机器人算力与芯片 SoC、GPU、MCU、Edge AI｜硬件]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]

## 主要来源

- [NIST Standard Test Methods for Response Robots](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots)
- [NIST Robotics Test Facility](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots/nists-robotics-test)
- [ASTM E2853/E2853M-22 Search Tasks](https://www.astm.org/e2853_e2853m-22.html)
- [ASTM E3310/E3310M-22 Remote Operator Proficiency](https://www.astm.org/e3310_e3310m-22.html)
- [ISO 10218-1:2025 Industrial Robots](https://www.iso.org/standard/73933.html)
- [ISO 10218-2:2025 Industrial Robot Applications and Robot Cells](https://www.iso.org/standard/73934.html)
- [ISO/FDIS 13482 Service Robots](https://www.iso.org/standard/83498.html)
- [NIST Perception Performance of Robotic Systems](https://www.nist.gov/programs-projects/perception-performance-robotic-systems)
- [Formant Teleoperation](https://formant.io/resources/learn/learn-teleoperation/)

---
type: thesis
status: active
confidence: high
time_horizon: 1-3年
importance: high
tags: [thesis, robotics, online-eval, canary, rollback, deployment]
updated: 2026-04-14
summary: 机器人真正的上线评测，不是一次 FAT 通过，而是把 online eval、canary rollout、rollback、版本审计和 teleop 指标压成持续 deployment 治理体系。
---

# 机器人在线评测、Canary 与 Rollback｜专题

## 问题

机器人版本进入真实站点以后，应该怎么做在线评测、灰度发布和回滚，才能既持续改进，又不把现场刷挂。

## 一句话判断

机器人上线后的核心问题不是“能不能更新”，而是“能不能只在小范围安全更新，出现回归后立刻止损”。  
所以 `online eval + canary + rollback` 本质上不是 DevOps 附属件，而是 deployment 成败主轴。

## 为什么机器人比普通软件更需要这层

- 机器人升级的不只是 UI，而是动作策略、传感器驱动、地图、控制参数和安全阈值。
- 一次错误更新，代价可能是：
  - 产线停线
  - 设备碰撞
  - 人员风险
  - 多站点一起回退
- 因此机器人 rollout 一定比 Web 产品更保守、更审计化。

## 我建议的上线治理链

1. `offline eval`
2. `bench / 真机 regression`
3. `小流量 canary`
4. `受控站点扩量`
5. `全站点 rollout`
6. `持续 online eval`
7. `异常时快速 rollback`

如果缺少其中任一环，规模越大，事故越难收。

## 在线评测到底看什么

| 指标层 | 关键指标 | 为什么重要 |
| --- | --- | --- |
| 任务层 | 首次成功率、最终完成率、单位时间产出 | 决定业务价值 |
| 干预层 | 每 100 robot-hours 的 teleop 分钟数、干预次数 | 决定真实 autonomy 水位 |
| 恢复层 | MTTR、自主恢复率、远程恢复率 | 决定服务成本 |
| 安全层 | protective stop、e-stop、near-miss、误报漏报 | 决定是否能继续上线 |
| 系统层 | CPU、网络、相机掉流、定位抖动、bag 异常 | 决定问题定位速度 |
| 运营层 | 工单数、现场派工数、版本退回次数 | 决定 deployment economics |

## Canary 应该怎么做

### 最小原则

- 先限定 `少量机器人`
- 再限定 `少量站点`
- 再限定 `少量任务类型`
- 最后才扩大版本范围

### 典型 canary 维度

- 按机器人批次
- 按站点
- 按班次
- 按任务模板
- 按模型版本 / 配置版本

### 进入下一阶段的条件

- 成功率不低于基线
- teleop 不上升
- 安全事件不恶化
- 无新增高严重度故障

## Rollback 不该被当成失败，而是标配

- 没有 rollback 的 rollout，不是真正的 rollout，只是碰运气。
- 机器人 rollback 至少要覆盖：
  - 控制程序
  - 感知模型
  - 任务配置
  - 地图和站点参数
  - 安全阈值

### 何时必须回滚

- 任务成功率快速下滑
- teleop 负担显著上升
- 安全误触发或漏触发增加
- 现场出现无法解释的新型异常
- 多台机器人出现相同 regression

## 这层最容易被低估的指标

### 1. Teleop minutes per 100 robot-hours

- 这比“总成功率”更接近真实商业化。
- 因为它直接对应远程劳动力成本。

### 2. Incident recurrence

- 同一 bug 是否反复出现，比单次故障更有信息量。

### 3. Version churn

- 如果版本频繁 rollback，说明上线治理不成熟。

### 4. Canary-to-full rollout latency

- 从 canary 到大规模扩张需要多久，本身就是成熟度指标。

## 官方体系给出的信号

- `Viam` 官方文档明确把 OTA package deployment 和 fleet management 作为量产管理能力的一部分。  
  我据此判断：机器人行业已经把 “远程部署 + 版本管理” 前置到产品层，而不是现场工程师临时操作。
- `Canonical Robotics` 把 observability 组件单列出来，说明机器人规模化运维必须依赖统一 metrics、logging、monitoring 体系。
- `Formant` 和 `InOrbit` 的官方材料都把 mission performance、robot health、teleoperation 和 incident analysis 作为 ops 控制平面的一部分。

## 对长城的直接启发

- 长城如果后续同时管理厂内机器人和对外商业项目，必须有统一 rollout policy。
- 至少要定义：
  - 哪些更新可远程推
  - 哪些更新必须在维护窗口
  - 多少台 canary 才能扩量
  - 什么信号触发自动回滚
  - 谁有权限批准 rollback

## 一个实用的长城版上线闸门

| 闸门 | 通过条件 | 不通过动作 |
| --- | --- | --- |
| G0 离线 | offline eval 过线 | 退回训练/规则修订 |
| G1 真机 | bench regression 过线 | 修复后重跑 |
| G2 Canary | 小流量站点稳定 | 停止扩量 |
| G3 扩量 | 多站点可复制 | 暂缓全量 |
| G4 稳态 | 连续运行与工单成本可控 | 重新评估商业化节奏 |

## 相关页面

- [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人离线评测 Offline Eval｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人安全闸门 Safety Gating｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人场站验收 SAT 与试点准入｜专题]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/16_Software/02_Learning_Methods/Fleet Learning 与 Online Adaptation｜专题]]
- [[20_Research/21_Theses/机器人 deployment 可靠性：MTBF、MTTR、备件与售后｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人数据闭环与试点KPI｜专题]]

## 主要来源

- [Deploy software packages to machines (OTA) | Viam](https://docs.viam.com/manage/software/deploy-software/)
- [Viam Fleet Management](https://www.viam.com/product/fleet)
- [Canonical Robotics Observability Components](https://canonical-robotics.readthedocs-hosted.com/en/latest/explanations/observability/components-explanations/)
- [Formant Teleoperation Overview](https://formant.io/resources/learn/learn-teleoperation/)
- [InOrbit RobOps Copilot](https://www.inorbit.ai/robopscopilot)

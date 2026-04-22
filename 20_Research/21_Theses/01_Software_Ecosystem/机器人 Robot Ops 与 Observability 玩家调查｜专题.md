---
type: thesis
status: active
confidence: medium
time_horizon: 0-3年
importance: high
tags: [thesis, robotics, robot-ops, observability, fleet-management, teleoperation]
updated: 2026-04-11
summary: robot ops / observability 玩家不能混看。Foxglove、Formant、InOrbit、Viam、Freedom Robotics 分别代表 multimodal observability、operations platform、enterprise orchestration、engineering platform 与 support-first tooling 五种不同路线。
---

# 机器人 Robot Ops 与 Observability 玩家调查｜专题

## 问题

Foxglove、Formant、InOrbit、Viam、Freedom Robotics 这类公司到底在卖什么，它们分别处在哪一层，长城应该怎么理解和使用这条赛道。

## 一句话判断

这类公司看起来都在做 “fleet management / observability / robot ops”，但实际上分成五类完全不同的路线：

- `multimodal observability`：[[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Foxglove｜公司]]
- `operations platform`：[[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]]
- `enterprise orchestration`：[[10_Wiki/12_Players/02_Software_Runtime_RobotOps/InOrbit｜公司]]
- `engineering platform`：[[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Viam｜公司]]
- `support-first tooling`：[[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Freedom Robotics｜公司]]

如果不先把层次拆开，就会把开发工具、运营平台、调度中枢和远程支持工具混成一类。

## 先把这条赛道拆开

| 类型 | 核心问题 | 代表玩家 | 真正卖什么 |
| --- | --- | --- | --- |
| Multimodal observability | 我到底看到了什么、哪里出错了 | [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Foxglove｜公司]] | 数据采集、索引、回放、协作分析 |
| Robot ops platform | 多站点机器人怎么持续运营 | [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]] | fleet management、teleop、analytics、ops workflow |
| Enterprise orchestration | 机器人如何接进业务执行系统 | [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/InOrbit｜公司]] | missions、orchestration、业务系统集成、空间级控制 |
| Engineering platform | 开发到量产能否用同一平台 | [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Viam｜公司]] | SDK、硬件抽象、fleet、OTA、canary、rollbacks |
| Support-first tooling | 一线支持和故障恢复怎么做快 | [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Freedom Robotics｜公司]] | alerts、WebRTC teleop、replay、remote SSH、API control |
| Open standard / interoperability | 多品牌系统怎么互通 | Open-RMF | 标准与互联，不是公司产品 |

## 关键结论

### 1. Foxglove 不是调度平台

- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Foxglove｜公司]] 的核心是 `see what the robot sees`。
- 它最强的是 multimodal data、MCAP、shared layouts、incident replay。
- 适合研发、现场支持、供应商协作和数据分析。

### 2. Formant 更像 robot operations OS

- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]] 更像 `operations workbench`。
- 它把 fleet、teleop、analytics、incident review 和 customer operations 串起来。
- 更适合已经开始面对 `多站点 + 客户 SLA + 人机协同支持` 的团队。

### 3. InOrbit 更偏业务编排

- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/InOrbit｜公司]] 的重点不是只看机器人，而是看 `空间里的业务有没有完成`。
- 它特别适合仓储、园区、设施这类需要 `WMS / ERP / WES / robots / workers` 一起协同的场景。
- 这条路线最像未来的 `warehouse OS / facility OS`。

### 4. Viam 是 broader platform，不是纯 RobOps

- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Viam｜公司]] 更接近“像写软件一样写机器人”。
- 它的 fleet 和 OTA 很重要，但核心价值更偏 architecture，而不是 operations center。
- 对长城更像平台架构 benchmark，而不是 RobOps 采购 shortlist 的第一名。

### 5. Freedom Robotics 强在现场支持工具

- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Freedom Robotics｜公司]] 的优势是 `alerts + WebRTC teleop + replay + remote SSH`。
- 它提醒我们，robot ops 不是只有高层 orchestration，一线故障恢复工具也极其关键。

## 决策维度

| 维度 | Foxglove | Formant | InOrbit | Viam | Freedom Robotics |
| --- | --- | --- | --- | --- | --- |
| 研发调试 | 强 | 中 | 中 | 强 | 中 |
| 现场 observability | 很强 | 强 | 强 | 中 | 强 |
| Fleet management | 弱到中 | 强 | 强 | 中到强 | 中 |
| Teleoperation | 弱 | 强 | 中到强 | 中 | 强 |
| Mission orchestration | 弱 | 中 | 很强 | 中 | 弱到中 |
| OTA / versioning | 弱 | 中 | 中 | 很强 | 中 |
| 多品牌业务集成 | 弱 | 中 | 强 | 中 | 弱 |
| 适合作为长城长期自建 benchmark | 很强 | 很强 | 很强 | 很强 | 中到强 |

## 长城应该怎么用这条赛道

### 短期

- 先定义 `GWM Robot Ops 最小闭环`：
  - 设备注册
  - 版本治理
  - 告警
  - 远程接管
  - replay
  - 工单
  - 站点 KPI

### 中期

- 不要试图一家平台全包。
- 更合理的组合往往是：
  - `Foxglove` 做 observability / replay
  - `Formant / InOrbit` 做 ops / orchestration benchmark
  - `Viam` 做 platform architecture benchmark
  - `Freedom` 做 support tooling benchmark

### 长期

- 长城最终必须自己掌握：
  - robot identity 与 permissions
  - OTA / rollback
  - incident workflow
  - teleop 记录与数据回流
  - 与 MES / WMS / ERP / CRM / aftersales 系统的集成

## 风险与 caveats

- 这条赛道很多平台都会互相扩边界，分类不是绝对静态。
- 同一个客户可能会同时买两层：一个做 observability，一个做 ops。
- 现在很多公开材料是功能叙事，不是统一可审计的部署规模数据，所以不能轻易给出“谁绝对领先”的结论。

## 我的建议

- 对长城来说，这条线不该被当成工具采购问题，而该被当成 `未来要不要自建控制平面` 的前置研究。
- 如果目标是成为 serious robot operator，就必须把这类公司全研究透，因为它们代表的就是 `机器人规模化的控制平面形态`。

## 相关页面

- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]]
- [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人能力建设清单｜专题]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Foxglove｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/InOrbit｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Viam｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Freedom Robotics｜公司]]

## 主要来源

- [Foxglove homepage](https://foxglove.dev/homepage)
- [Why robotics companies choose Foxglove](https://foxglove.dev/why-foxglove.html)
- [Formant platform](https://formant.io/product/platform/)
- [What is Robot Operations?](https://formant.io/resources/learn/learn-robot-operations/)
- [InOrbit homepage](https://www.inorbit.ai/)
- [InOrbit FAQ](https://www.inorbit.ai/faq)
- [Viam homepage](https://www.viam.com/)
- [Viam fleet](https://www.viam.com/product/fleet)
- [Freedom Robotics Developer Hub](https://docs.freedomrobotics.ai/)
- [Open-RMF](https://www.open-rmf.org/)

---
type: thesis
status: active
confidence: medium
time_horizon: 0-3年
importance: high
tags: [thesis, robotics, deployment, reliability, service, mtbf, mttr]
updated: 2026-04-11
summary: 机器人 deployment 的成败往往不取决于峰值能力，而取决于 mission availability；现场真正买的是“能持续跑完整个班次并且出问题能快速恢复”的能力。
---

# 机器人 deployment 可靠性：MTBF、MTTR、备件与售后｜专题

## 问题

为什么很多机器人 demo 很强，但一进现场就被可靠性、停机恢复、备件和售后打回原形；作为买方，又该如何定义 `MTBF`、`MTTR`、可用率和服务责任。

## 一句话判断

机器人 deployment 真正卖的不是单次任务成功，而是 `mission availability`。在大多数现场，`MTTR 比 MTBF 更先杀死项目`，因为客户无法接受“机器人理论上不常坏，但一坏就要等三天”。没有 `故障分级 + 备件分层 + 远程诊断 + 本地服务 + 日志闭环`，就没有 deployment。

## 先把指标讲清楚

| 指标 | 含义 | 买方真正该怎么用 |
| --- | --- | --- |
| `MTBF (Mean Time Between Failures)` | 平均故障间隔 | 看趋势，不要盲信单一宣传数字 |
| `MTTR (Mean Time To Repair)` | 从故障发生到恢复服务的平均时间 | 这是现场感知最强的指标 |
| `Availability / Uptime` | 可用时间占比 | 要按班次、工位、站点分别看 |
| `First Time Fix Rate` | 一次上门修复率 | 决定售后效率和停机长度 |
| `Remote Resolution Rate` | 远程解决比例 | 决定服务能不能 scale |
| `Intervention Rate` | 每班/每 100 小时人工干预次数 | 反映“隐性 babysitting 成本” |
| `Spare Fill Rate` | 关键备件在 SLA 内满足比例 | 决定恢复速度 |
| `Change Failure Rate` | 软件/参数更新导致故障的比例 | 决定能否稳定 OTA/升级 |

## 可靠性不是一个指标，而是四层栈

| 层级 | 关注点 | 典型失效 |
| --- | --- | --- |
| 部件可靠性 | 电机、减速器、线束、编码器、电池、传感器 | 过热、磨损、断线、漂移、供电不稳 |
| 系统可靠性 | 机电、感知、控制、导航、抓取和网络联动 | 定位丢失、碰撞误报、抓取失败、接口超时 |
| 任务可靠性 | 指定任务是否在班次里持续完成 | 异常恢复差、长尾工况掉线、人工接管频繁 |
| 服务可靠性 | 出问题后能否被快速恢复 | 无备件、无本地工程师、日志不可用、责任不清 |

很多厂商喜欢谈第一层和第二层，客户真正付钱的是第三层和第四层。

## 给 deployment 用的可靠性闸门

### 建议闸门

| 阶段 | 该看的不是“有没有成功”，而是 | 过线标准建议 |
| --- | --- | --- |
| 实验室验证 | 任务重复性、错误码清晰度、日志完整性 | 可复现、可回放、可定位根因 |
| 现场 pilot | 单班可用率、人工干预密度、远程恢复比例 | 能稳定跑班次，不依赖研发驻场 |
| 站点量产 | MTTR、关键备件命中率、一次修复率 | 出问题 24 小时内有恢复路径 |
| 多站点 rollout | 服务半径、区域备件、版本治理 | 不因站点增加而线性增加服务成本 |

这些不是行业统一标准，而是买方 deployment 闸门。没有这些闸门，`“已部署”` 这个词没有意义。

## 备件与售后必须分层设计

### 备件分层

| 分层 | 典型部件 | 应放在哪里 | 目标恢复节奏 |
| --- | --- | --- | --- |
| A 类停线件 | 控制器、电池包、关键传感器、驱动器、工控机 | 现场或区域仓 | 4-24 小时 |
| B 类关键件 | 线束、相机、夹爪模组、轮组、IMU、通信模组 | 区域仓 | 24-72 小时 |
| C 类常规耗材 | 防护件、紧固件、易损小件、滤网 | 现场 | 班组自维护 |

### 售后分层

| 层级 | 谁负责 | 负责什么 |
| --- | --- | --- |
| L1 现场操作员 | 班组 / 线长 / 仓管 | 启停、清洁、简单复位、日检 |
| L2 厂内维护 | 设备 / 机修 / ITOT | 更换模组、基础校准、网络与工位恢复 |
| L3 区域服务 | OEM / SI 本地工程师 | 故障分析、复杂更换、软件回滚、安全复验 |
| L4 研发支持 | OEM 核心工程团队 | 根因分析、设计修正、版本修复 |

如果一个项目默认所有问题都直接打到 L4，这个项目不可能 scale。

## 真实 deployment 常死在哪

1. `只看 MTBF，不看 MTTR`。故障少，但恢复慢，客户同样受不了。
2. `没有 fault taxonomy`。所有异常都叫“系统问题”，没人知道该谁修。
3. `没有远程可观测性`。日志不全，现场无法复盘，故障只能猜。
4. `没有 A/B/C 级备件策略`。每次坏了都从总部调件。
5. `没有 change control`。每次升级都在现场重新冒险。
6. `现场培训不足`。其实能本地修的故障也被升级成 OEM 事件。
7. `IT 和安全边界没打通`。远程诊断、远程回滚做不了。
8. `把“需要人工接管”当作小问题`。对客户来说，持续 babysitting 就等于没自动化。

## 可靠性合同里必须写什么

| 合同模块 | 最低要求 |
| --- | --- |
| SLA | 响应时间、远程介入时间、到场时间、恢复时间 |
| 日志 | 原始日志、事件码、版本号、参数变更、录像/轨迹留存 |
| 备件 | 关键件清单、库存位置、补货时间、loaner/换机机制 |
| 版本治理 | 变更审批、回滚方案、灰度范围、验证责任 |
| 培训 | L1/L2 培训对象、频率、认证和交接文件 |
| FRACAS | `Failure Reporting, Analysis, and Corrective Action System` 闭环机制 |
| 责任边界 | OEM、SI、客户现场、IT、EHS 各自负责什么 |

## 长城汽车应该怎么定义“deployment-ready”

### 长城版可靠性审查表

| 维度 | 必问问题 | 红线 |
| --- | --- | --- |
| 可观测性 | 是否能拿到原始日志、健康度、事件码、版本记录 | 只给黑箱 dashboard |
| 远程能力 | 多大比例故障能远程恢复 | 必须全部到场才能修 |
| 备件 | A 类件是否前置到厂区或区域仓 | 所有件都中央仓 |
| 培训 | 厂内是否能承接 L1/L2 | 只能靠 OEM 驻场 |
| 安全 | 故障后是否有安全降级和回切路径 | 失效后只能停摆 |
| 版本 | 升级是否可灰度、可回滚、可审计 | 现场直接热更新 |

### 我对长城的直接建议

- 采购人形/移动操作，不要把 `成功率` 当唯一 KPI，必须同步签 `可观测性 + MTTR + 备件 + 培训`。
- 车厂内所有 deployment 先做 `故障码字典` 和 `统一日志 schema`，不然后续多供应商根本无法管理。
- 现场至少要有 `A 类停线件` 区域前置和 `L2 维护能力`，否则任何“量产部署”都是假象。
- 供应商如果不能给出版本回滚和 change control 机制，不适合直接进产线。
- 第二站点 rollout 前，必须先通过 `30-60-90 天稳定运行复盘`，而不是凭第一站点展示效果扩张。

## 为什么 reliability 会决定复购

客户复购通常不是因为机器人“看起来聪明”，而是因为它满足了下面三件事：

1. `不需要高频 babysitting`
2. `出问题有人接住`
3. `升级后变好，而不是变得更不稳定`

一旦这三件事成立，unit economics 才会从纸面 ROI 变成真实复购。

## 相关页面

- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/机器人 RaaS、TCO 与 unit economics｜专题]]
- [[20_Research/21_Theses/机器人采购、渠道、系统集成与招投标｜专题]]
- [[20_Research/21_Theses/机器人 Buyer、预算方与验收链｜专题]]
- [[20_Research/21_Theses/长城汽车机器人合作伙伴评估与尽调｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [Universal Robots: UR Care Service Plan](https://www.universal-robots.com/services/service-plan/)
- [Universal Robots: Product Notification for UR Care Service Plans](https://www.universal-robots.com/articles/ur/documentation/product-notification-ur-care-service-plans/)
- [FANUC Zero Down Time (ZDT)](https://www.fanucamerica.com/home/products-services/robots/fanuc-zdt-zero-down-time)
- [FANUC 2025 company profile: predictive analytics and maintenance](https://www.fanucamerica.com/docs/default-source/default-document-library/2025-fanuc-america-company-profile.pdf)
- [OMRON catalog page listing Robot Care pamphlet](https://www.omron-ap.com/products/family/3521/download/catalog.html)
- [OMRON Robotic Services](https://www.omron-ap.com/service-support/robotic-services/)
- [Siemens guided safety acceptance test](https://press.siemens.com/global/en/pressrelease/guided-safety-acceptance-test-sinamics-frequency-converters-easy-machine-validation)
- [A3 Standards & Certifications](https://www.automate.org/a3/standards-and-certifications)
- [NIST Performance Assessment Framework for Robotic Systems](https://www.nist.gov/programs-projects/performance-assessment-framework-robotic-systems)
- [NIST Test Methods for the Evaluation of Manufacturing Mobile Manipulator Safety](https://www.nist.gov/publications/test-methods-evaluation-manufacturing-mobile-manipulator-safety)
- [BMW Group: First humanoid robot introduced in Plant Leipzig](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)
- [Diligent Robotics: 1 million deliveries across fleet](https://www.diligentrobots.com/blog/not-a-pilot-not-a-prototypediligent-robotics-hits-1-million-humanoid-deliveriesnbspacross-fleetnbspsupportingnbsphealthcare-customers)

---
type: thesis
status: active
confidence: medium
time_horizon: 1-5年
importance: high
tags: [thesis, robotics, raas, tco, unit-economics, commercialization]
updated: 2026-04-11
summary: 机器人商业化不能先问“机器多少钱”，而要先问“谁承担停机、维护、升级和需求波动风险”；RaaS 只有在场景边界清楚、服务网络成立、续约成立时才是好模式。
---

# 机器人 RaaS、TCO 与 unit economics｜专题

## 问题

机器人到底该卖硬件、卖项目、卖订阅，还是卖 `RaaS (Robots as a Service)`；客户又该如何看 `TCO (Total Cost of Ownership)` 和单位经济性，而不是只看采购价。

## 一句话判断

RaaS 不是融资技巧，而是 `把 CapEx、残值、维护、升级、停机和需求波动风险从客户资产负债表转移到供应商运营能力上`。它适合需求波动大、客户自动化经验弱、服务可标准化的场景；不适合一开始就把所有高节拍、强定制、强安全责任的人形/移动操作项目都包装成订阅。

## 先把商业模式分清

| 模式 | 客户怎么付钱 | 供应商承担什么 | 最适合的场景 | 最大风险 |
| --- | --- | --- | --- | --- |
| 设备直销 `CapEx sale` | 一次性设备款 + 年度维保 | 交付、保修、部分售后 | 稳定产线、长期固定工位、节拍清楚的工业场景 | 客户前期资本开支大，扩容慢 |
| 融资租赁 / 经营租赁 | 月度或季度租金 | 资产融资、部分维护 | 传统工业自动化、财务想平滑现金流 | 容易把“租赁”误当“持续服务” |
| 项目制 turnkey | 里程碑付款 | 集成、调试、验收 | 医院物流、工厂专机、复杂改造 | 交付后价值链断裂，难复购 |
| `RaaS` 固定订阅 | 月费 / 年费 / 按站点付费 | 设备、软件、维保、升级、支持 | 仓储 AMR、零售货架扫描、清洁、安防、医院配送 | 供应商需要自己扛 uptime、备件和续约压力 |
| `Usage-based RaaS` | 按小时、按件、按任务、按 throughput 付费 | 设备、服务、部分产能风险 | end-of-line、搬运、拣选、波峰波谷明显的场景 | 数据口径和争议多，容易在对账时失控 |
| Hybrid | 基础订阅 + 超额使用 / 绩效奖金 | 共享一部分产能和效果风险 | 早期移动操作、人形试点、车厂内部创新部署 | 合同复杂，验收和责任边界容易模糊 |

## RaaS 什么时候真有价值

### RaaS 成立的四个前提

1. `任务边界收窄`：供应商知道自己在卖什么，不是“通用机器人”，而是箱体搬运、盘点、配送、上下料、拣选中的某一类任务。
2. `远程运维成立`：多数问题能远程诊断、升级、回滚或指导客户排障，而不是每次都派工程师飞过去。
3. `备件和换机机制成立`：坏了以后不是“等研发修”，而是可预测地恢复服务。
4. `续约价值可量化`：客户能看到 labor saving、throughput、quality、safety、service level 的持续改善。

只要这四点缺一，RaaS 很容易退化成“供应商替客户垫资做 PoC”。

## TCO 不能只算机器人价格

### TCO 成本栈

| 成本层 | 典型内容 | 采购时最常漏掉什么 |
| --- | --- | --- |
| 设备或订阅成本 | robot、本体、控制器、fleet license、月费/年费 | 只看月费，忽略最低合同期和扩容条款 |
| 集成成本 | 末端夹具、对接产线/WMS/MES/ERP、接口开发、仿真、调试 | 低估 IT/OT、WMS、消防、门禁、网络改造 |
| 安全与现场改造 | 围栏、激光、门禁、标识、地面、工装、验证 | 误以为“协作/移动”就几乎没有安全成本 |
| 运营成本 | 现场管理员、operator、维护技师、清洁、校准、培训 | 忽略 babysitting 和班组长时间成本 |
| 服务与备件 | SLA、预防性维护、关键备件、loaner、换机 | 把售后写成“尽力支持”而不是合同义务 |
| 停机损失 | missed picks、停线、返工、延误、人工回切 | 最常被完全漏掉，但经常是最大隐性成本 |
| 软件与数据成本 | cloud、日志、分析、地图更新、模型升级 | 试点免费，量产后才发现 recurring software fee 很重 |
| 退出与替换成本 | 拆除、切换供应商、数据迁移、培训重做 | 没有 source code / data access 就很难替换 |

### 单位经济性公式

`单位经济性 = 年度创造价值 - 年度完全成本`

其中：

- `年度创造价值` 包括节省人工、减少加班/外包、提升产出、降低报废/缺货/缺陷、减少事故和保险成本、提高服务水平。
- `年度完全成本` 必须包括订阅费或折旧、集成摊销、维护、备件、停机、运营 babysitting、IT/安全、升级和退出成本。

很多 pilot 死掉，不是因为机器人“不工作”，而是因为只算了 `labor replacement`，没算 `integration + downtime + service`。

## 不同场景应该怎么选商业模式

| 场景 | 更适合的商业模式 | 原因 | 不建议一开始怎么卖 |
| --- | --- | --- | --- |
| 汽车焊装、喷涂、稳定高节拍上下料 | 设备直销或 turnkey | 工位稳定、利用率高、生命周期长 | 不要硬包装成纯 RaaS |
| 厂内物流、milk run、AMR 运输 | RaaS 或 Hybrid | 峰谷波动明显，站点复制快 | 不要只卖裸硬件 |
| 仓储拣选、货到人、季节波峰 | RaaS | 客户需要按季扩缩，Opex 更容易批 | 不要签死过长容量锁定 |
| 医院 last-mile 配送 | turnkey + 订阅维保 | 采购看重服务连续性和合规 | 不要只卖 demo 机器人 |
| 零售货架扫描 / 门店运营 | RaaS | 多店 rollout、总部统一预算、店端弱维护 | 不要把门店当单店项目做 |
| 人形 / 移动操作早期线边试点 | milestone-based Hybrid | 任务不稳定，需要 staged acceptance | 不要直接承诺多年固定订阅 + 全风险 SLA |

## RaaS 与直购的决策框架

| 判断问题 | 倾向 RaaS | 倾向直购 |
| --- | --- | --- |
| 需求波动大吗 | 是 | 否 |
| 客户缺自动化和维护团队吗 | 是 | 否 |
| 场景可标准化复制吗 | 是 | 否 |
| 任务对 uptime 敏感，但可通过备机/人工回切缓解吗 | 是 | 否 |
| 设备寿命长、利用率高、工位稳定吗 | 否 | 是 |
| 客户能否自己吃下集成和维护能力 | 否 | 是 |

## 为什么机器人 pilot 常死在 unit economics

1. `算的是替代人数，不是替代总成本`。夜班、培训、流失、返工、质量和停机常被漏掉。
2. `省钱的人和花钱的人不是同一个部门`。生产受益，预算却在 IT、创新或行政。
3. `试点看单点最优，量产看班次最差`。单次 demo 成功率没有意义，班次最低表现才有意义。
4. `把一次性工程成本假装成平台能力`。每新站点都要重做集成，就没有 scale economics。
5. `没有把 downtime 定价`。真正杀死续约的经常不是订阅费，而是每次停机后的现场损失。
6. `服务网络没准备好`。供应商能卖 100 台，不代表能维护 100 台。
7. `扩容条款写死`。客户旺季想临时加容量，供应商做不到；或者淡季想降容量，合同不允许。
8. `数据与接口锁死`。客户换供应商的成本过高，反而让采购在第二单时更保守。

## 给长城汽车机器人的可操作框架

### 长城内部算账模板

| 模块 | 长城要问的核心问题 | 结论用法 |
| --- | --- | --- |
| 痛点 | 这是缺人、危险、质量、节拍还是柔性问题 | 决定是否值得自动化 |
| 利用率 | 两班/三班稳定吗，还是波峰波谷明显 | 决定用直购还是 RaaS |
| 可复制性 | 是单工位特例，还是 10 个厂都能复制 | 决定是否能形成平台投资 |
| 停机代价 | 一旦失效，是人工回切还是整线受损 | 决定 SLA 和备机策略 |
| 现场能力 | 厂内有没有维护、IT/OT、EHS 能接住 | 决定是否能自己买设备 |
| 数据价值 | 现场数据能否反哺模型和调度优化 | 决定是否值得做长期合作 |

### 我对长城的直接建议

- `稳定高节拍工位` 优先做直购或 turnkey，不要为了“新”而强行上 RaaS。
- `厂内物流、园区巡检、仓储、非关键 last-mile` 可以优先用 RaaS 或 Hybrid，先买服务连续性。
- `人形/移动操作` 在 2026-2027 阶段更适合 `里程碑合同 + staged acceptance + 有上限的服务责任`，不要直接签“像 SaaS 一样”的长期订阅。
- 所有项目都要建立统一 TCO 模板，至少覆盖 `设备/订阅、集成、安全、运维、停机、备件、退出` 七层。
- 第二单以前，不要只看 demo 和单次 ROI，要看 `续约率、扩站速度、单位站点服务成本、关键备件周转`。

## 长城版签约闸门

| Gate | 必须过的判断 | 过不了意味着什么 |
| --- | --- | --- |
| G1 场景闸门 | 任务边界明确，替代对象明确 | 先别采购 |
| G2 经济闸门 | 有完整 TCO，不只看 labor saving | 容易变成形象工程 |
| G3 运维闸门 | 有 SLA、备件、回切方案、日志接口 | 续约概率低 |
| G4 复制闸门 | 至少能复制到第二站点 | 只是一次性项目 |
| G5 数据闸门 | 数据和接口归属明确 | 平台能力拿不回来 |

## 相关页面

- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/机器人 deployment 可靠性：MTBF、MTTR、备件与售后｜专题]]
- [[20_Research/21_Theses/机器人采购、渠道、系统集成与招投标｜专题]]
- [[20_Research/21_Theses/机器人 Buyer、预算方与验收链｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]
- [[20_Research/21_Theses/机器人需求侧外部环境｜专题]]
- [[20_Research/21_Theses/长城汽车机器人合作伙伴评估与尽调｜专题]]

## 主要来源

- [IFR World Robotics 2025 Service Robots Executive Summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2025_Service_Robots.pdf)
- [Locus Robotics: Why Locus / Robots-as-a-Service](https://locusrobotics.com/why-locus/)
- [Locus Robotics: What Is RaaS?](https://locusrobotics.com/blog/what-is-raas-in-the-warehouse)
- [Locus Robotics: RaaS, service, support, and integration](https://locusrobotics.com/blog/raas-delivering-productivity-and-savings-with-compliance)
- [Formic: What Is Full Service Automation?](https://formic.co/what-is-robots-as-a-service-raas)
- [Formic: Getting Started with Full Service Automation](https://formic.co/getting-started-with-robots-as-a-service-raas)
- [Formic 2025 milestones: 200k production hours](https://www.businesswire.com/news/home/20250107359801/en/Formic-Continues-To-Accelerate-Robot-Usage-Growth-in-2024-with-200k-Production-Hours-Celebrates-with-First-Automation-Community-Event)
- [Formic financing update: repeat customers and renewal rate](https://www.businesswire.com/news/home/20240625420772/en/Formic-Raises-%2427.4-Million-to-Bring-Automation-to-More-Manufacturers)
- [A3 Robotics ROI Calculator](https://www.automate.org/robotics-roi-calculator)
- [Universal Robots: UR Care Service Plan](https://www.universal-robots.com/services/service-plan/)


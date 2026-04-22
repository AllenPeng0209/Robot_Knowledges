---
type: thesis
status: active
confidence: medium
time_horizon: 0-3年
importance: high
tags: [thesis, robotics, buyer, budgeting, acceptance, deployment]
updated: 2026-04-11
summary: 机器人不是卖给“公司”，而是卖给一条跨业务、预算、EHS、IT、维护和采购的验收链；pilot 最常死在预算与受益方错位，以及现场没有形成 rollout coalition。
---

# 机器人 Buyer、预算方与验收链｜专题

## 问题

机器人项目到底是谁在买、谁批预算、谁验收、谁决定续约；为什么很多项目技术上能跑，但在组织里过不去，或者 pilot 做完无法形成复购。

## 一句话判断

机器人从来不是卖给一个人，而是卖给一条 `Buyer chain`：`痛点拥有者 + 预算方 + 现场运营 + EHS/IT/质量 + 维护 + 采购 + 财务`。如果这个链条不闭合，pilot 就会死在“看起来有价值，但没人能真正签字扩大部署”。

## 先把 Buyer chain 画出来

| 角色 | 典型部门 | 真正关心什么 |
| --- | --- | --- |
| 痛点拥有者 | 生产、仓运营、护理物流、门店运营、安防 | 缺人、效率、质量、安全、时效 |
| 预算方 | 制造工程、运营、行政、创新、EHS、IT | 这笔钱从哪里出、算谁的 KPI |
| 现场运营方 | 工厂班组、仓主管、护理物流主管、店长 | 是否好用、会不会添麻烦 |
| 审批方 | EHS、质量、IT/OT、信息安全、合规 | 安全、网络、日志、权限、审计 |
| 维护方 | 设备、机修、工程、设施、IT | 出问题谁接、怎么恢复 |
| 采购 / 财务 | 采购、法务、财务 | 合同、价格、付款、风险、折旧/Opex |
| rollout sponsor | 集团制造、总部运营、网络规划 | 通过后能否复制到更多站点 |

只要缺 `rollout sponsor`，试点就很容易停留在单点案例。

## 不同场景，预算方完全不同

| 场景 | 首要 buyer | 预算通常在哪 | 验收最终谁点头 |
| --- | --- | --- | --- |
| 汽车制造线边、人形上下料 | 制造工程 / 工厂长 | 制造 CAPEX、自动化改造、技改 | 生产、设备、EHS、质量 |
| 厂内物流 / 仓储 AMR | 仓运营 / IE / 自动化 | 运营 OPEX 或自动化 CAPEX | 仓运营、IT/WMS、维护 |
| 医院配送机器人 | 行政运营 / 物流 / 药房 | 行政运营、设施、专项创新预算 | 运营、IT、感染控制、护理/药房 |
| 零售货架扫描 / 门店机器人 | 总部运营 / Merchandising | 门店运营预算、总部数字化预算 | 总部运营 + 区域门店网络 |
| 园区巡检 / 安防机器人 | EHS / Facilities / Security | 安防服务预算、设施预算、专项预算 | EHS、安防、IT、设施 |

所以，机器人公司最常见的误判之一，是以为“有需求的人”就是“有预算的人”。

## 预算类型决定成交速度

| 预算类型 | 特征 | 最适合卖什么 |
| --- | --- | --- |
| 创新试点预算 | 快、额度小、容错高 | 早期 demo、探索性 pilot |
| 制造 CAPEX | 慢、严格、重验证 | 固定工位、长期稳定节拍场景 |
| 运营 OPEX | 更适合订阅和服务 | RaaS、配送、门店、巡检、清洁 |
| 安全 / 合规预算 | ROI 不只看省钱，还看风险规避 | 危险场景、巡检、安防 |
| IT / 数字化预算 | 重接口、数据和平台 | fleet、调度、观测、数据平台 |

真正能扩张的项目，往往会从 `创新预算` 起步，但很快切换到 `运营或制造常规预算`。切不过去，项目就会停在样板间。

## 验收链不是一个节点，而是一个流程

### 五段式验收链

| 阶段 | 要证明什么 | 关键人 |
| --- | --- | --- |
| 机会确认 | 这个痛点值得机器人来解决 | 痛点拥有者、预算方 |
| 付费 pilot | 机器人确实能在现场完成任务 | 现场运营、EHS、IT、维护 |
| 生产 pilot | 能连续跑班次、异常可恢复 | 现场运营、维护、质量 |
| 站点 rollout | 这个站点可以扩大数量 | 工厂长 / DC 负责人 / 院区运营 |
| 网络 rollout | 可以复制到其他厂/仓/院/门店 | 集团制造 / 总部运营 / 网络规划 |

大多数机器人项目卡在第三段到第四段之间，因为第一笔钱是创新预算，第二笔钱就要动常规预算和组织流程了。

## 为什么 pilot 常死

1. `痛点方和预算方不是同一个人`。现场喜欢，但财务看不到预算归属。
2. `创新部门主导，运营部门未接盘`。试点结束后没人负责。
3. `EHS/IT/质量太晚介入`。技术能跑，但正式上线被卡。
4. `没有前后对比基线`。节拍、缺货率、配送时效、人工干预没有基准数据。
5. `维护团队没有被训练`。一离开供应商驻场，项目就掉线。
6. `站点成立，但网络不成立`。第二站点要重新讲一遍故事。
7. `收益分散，成本集中`。一个部门花钱，另一个部门受益，预算很难批。
8. `验收标准只写“好不好用”`，没有写可用率、恢复、SLA 和稳定期。

## 复购是怎么形成的

### 复购飞轮

| 步骤 | 需要什么 |
| --- | --- |
| 先证明单点任务有效 | 有可量化 KPI，不是观感 |
| 再证明连续运营成立 | 可用率、MTTR、人工接管、班次表现 |
| 再证明组织可接住 | EHS、IT、维护、采购都愿意签字 |
| 再证明模板化复制 | 接口、培训、服务、报价可复用 |
| 最后进入网络 rollout | 总部 sponsor 接手，形成年度预算 |

没有 `template`，就没有真正的复购，只有一堆重复 PoC。

## 从官方案例看 Buyer chain 的样子

### 制造

- BMW 在 Leipzig 和 Spartanburg 的人形试点，重点不是“摆一台人形”，而是把机器人逐步接入现有生产系统、标准接口和修订后的安全概念里，同时让员工参与任务适配。

### 物流

- Amazon 的机器人体系由运营和工程共同主导，最终落到更快交付、更低成本和更安全的运营指标上，而不是单纯的 robotics KPI。

### 医疗

- [[10_Wiki/12_Players/08_Service_Logistics_Operators/Diligent Robotics｜公司|Diligent]] 与 [[10_Wiki/12_Players/08_Service_Logistics_Operators/Swisslog｜公司|Swisslog]] 的合作说明，医院买的不是单台机器人，而是能接进医院物流体系的 turnkey last-mile solution；这类 buyer chain 必然包含运营、IT、感染控制和设施团队。

### 零售

- SpartanNash 从初始部署走向过半自营门店扩张，说明 retail buyer chain 的核心不是单店店长，而是总部运营和网络级 rollout owner。

## 长城汽车该怎么搭 Buyer chain

### 长城版角色模板

| 角色 | 长城内建议 owner |
| --- | --- |
| 痛点 owner | 工厂生产负责人 / 仓运营负责人 / 园区运营负责人 |
| 预算 owner | 制造工程 / 物流自动化 / 行政设施 / 安全专项 |
| 验收 owner | 现场运营 + 设备维护双 owner |
| 风险 owner | EHS + IT/OT + 信息安全 |
| rollout owner | 集团制造或供应链数字化负责人 |

### 我对长城的直接建议

- 所有 pilot 在立项时就必须写清：`如果通过，谁来出第二笔钱、谁来接第二站点`。
- 不要让创新团队单独主导到最后，必须在立项时把 `现场运营 + 维护 + EHS + IT + 采购` 拉进来。
- 验收必须同时覆盖 `任务 KPI + 稳定运行 KPI + 恢复 KPI`，否则现场永远认为“能跑但不敢用”。
- 对人形和移动操作，先卖给 `制造工程 / 物流自动化`，而不是卖给品牌、公关或单纯创新展示预算。
- 所有试点都要强制做 `before/after baseline`，没有基线就不允许讨论复购。

## 一张能直接拿去开会的判断表

| 判断问题 | 是 | 否 |
| --- | --- | --- |
| 痛点 owner 是否明确 | 可进入 pilot | 先不要立项 |
| 第二笔预算 owner 是否明确 | pilot 有扩张可能 | 容易变成 showcase |
| EHS/IT/维护是否 day 0 进场 | 可做正式 deployment | 上线风险极高 |
| 是否有 rollout sponsor | 有复购机会 | 多半停在单点 |
| 是否建立了 baseline 和验收指标 | 可以真实算 ROI | 只能讲故事 |

## 相关页面

- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/机器人需求侧外部环境｜专题]]
- [[20_Research/21_Theses/机器人 RaaS、TCO 与 unit economics｜专题]]
- [[20_Research/21_Theses/机器人 deployment 可靠性：MTBF、MTTR、备件与售后｜专题]]
- [[20_Research/21_Theses/机器人采购、渠道、系统集成与招投标｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [Amazon launches a new AI foundation model to power its robotic fleet and deploys its 1 millionth robot](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model)
- [Amazon introduces new robotics solutions](https://www.aboutamazon.com/news/operations/amazon-introduces-new-robotics-solutions)
- [BMW Group: First humanoid robot introduced in Plant Leipzig](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)
- [Diligent Robotics: 1 million deliveries across fleet](https://www.diligentrobots.com/blog/not-a-pilot-not-a-prototypediligent-robotics-hits-1-million-humanoid-deliveriesnbspacross-fleetnbspsupportingnbsphealthcare-customers)
- [Swisslog Healthcare Partners with Diligent Robotics](https://www.diligentrobots.com/blog/swisslog-healthcare-partners-with-diligent-robotics-to-enhance-hospital-logistics)
- [Simbe: SpartanNash expands Store Intelligence](https://www.simberobotics.com/resources/insights/spartannash-fuels-tremendous-results-with-simbe-technology)
- [Simbe: SpartanNash case study](https://www.simberobotics.com/resources/customer-stories/spartannash-case-study)
- [Formic: Getting Started with Full Service Automation](https://formic.co/getting-started-with-robots-as-a-service-raas)
- [Formic financing update: repeat customers and renewal rate](https://www.businesswire.com/news/home/20240625420772/en/Formic-Raises-%2427.4-Million-to-Bring-Automation-to-More-Manufacturers)

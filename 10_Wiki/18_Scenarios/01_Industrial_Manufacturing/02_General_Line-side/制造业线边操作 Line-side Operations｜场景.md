---
type: scenario
status: active
domain: robotics
sector_focus: [humanoid, mobile-manipulation, manufacturing]
buyer: [automotive-oem, electronics-manufacturer, contract-manufacturer]
robot_form: [humanoid, mobile-manipulator, collaborative-arm]
maturity: pilot-to-early-deployment
importance: high
tags: [scenario, robotics, manufacturing, humanoid]
updated: 2026-04-11
summary: 制造业线边操作是人形机器人和移动操作机器人最值得优先验证的早期场景，关键不是“会不会完整装配”，而是能否把取、放、搬、扫、补、交接这类工位碎片动作做成节拍内稳定能力。
sector: industrial-manufacturing
subsector: general-line-side
task_primitives: [pick-place, kitting, replenishment, scanning, fixture-placement]
environment: [factory-indoor, semi-structured, human-shared]
budget_owner: [factory-ops, manufacturing-engineering, ehs]
deployment_maturity: [fixed-automation-m5, mobile-manipulation-m2-m3]
roi_driver: [ergonomics, labor-substitution, flexibility, takt-support]
data_flywheel_strength: high
safety_complexity: high
related_players: [sanctuary-ai, agility-robotics, jabil, magna]
---

# 制造业线边操作 Line-side Operations｜场景

## 场景定义

机器人在汽车、电子、机器人本体制造和合同制造产线附近执行线边任务，包括零部件搬运、上下料、kitting、sorting、inspection、fixture placement、sub-assembly、线边配送和工位补给。

## 为什么有需求

- 制造业已有自动化预算、工艺流程、质量指标和安全管理体系。
- 线边任务重复、低创造性、容易造成弯腰和搬运疲劳，适合从人体工学和效率角度解释 ROI。
- 传统工业机器人适合固定工位，AMR 适合搬运，前沿机会在“移动后再操作”的最后一米。
- BMW、[[10_Wiki/12_Players/19_Manufacturing_Test_Equipment/Jabil｜公司]]、[[10_Wiki/12_Players/17_System_Integrators_Service/Magna｜公司]] 等公开案例说明，车厂和合同制造商已经在真实生产环境测试 humanoid / physical AI。

## 机器人做什么

- 把物料从料箱取出并放到工装或产线位置。
- 按工单完成 kitting 和分拣。
- 搬运小型零部件或半成品。
- 扫码、拍照、检测、确认批次。
- 放置 fixture、辅助 sub-assembly。
- 在多个工位之间移动，补齐传统固定机械臂覆盖不到的空隙。

## 适合什么机器人形态

- `人形机器人`：适合已有工位按人类尺寸设计、暂时不想大改产线的场景。
- `移动操作机器人`：适合仓内到线边、线边到工位的移动 + 抓取任务。
- `协作机械臂 + AMR`：如果任务不需要腿足或类人双臂，通常更便宜。
- `专机`：如果任务极高频且固定，专机仍可能比通用机器人更优。

## 典型任务流与替代动作

- 典型任务流通常是 `接收工单/缺料信号 -> 去料架或周转箱 -> 识别件号和数量 -> 抓取/配套 -> 送到工位 -> 摆放/扫码确认 -> 回收空箱或异常件`。
- 最先被替代的不是主线高难装配，而是 `弯腰取件`、`短距离搬运`、`料箱转运`、`扫码确认`、`工装放置`、`空箱回收` 这些碎片动作。
- 如果机器人要跨工位工作，关键能力不是单次抓取成功，而是 `工位切换 + 任务恢复 + 与 MES/SPS 信号对齐`。
- 真正能规模化的产品通常不是“一个通用大脑”，而是 `一组可复用 workcell library + 现场部署 SOP + 远程接管工具链`。

## 数据需求

- 工位视觉数据、零件 pose、料箱状态、条码和工单数据。
- demonstration episodes：抓取、定位、放置、插入、扫码、异常处理。
- failure / recovery：抓取失败、零件滑落、料箱空、目标遮挡、工装偏移。
- 人类工人接管日志和安全停机日志。
- 生产节拍、质量缺陷、返工和停线原因。

## 落地门槛

- 安全隔离、碰撞风险和员工接受度。
- 产线节拍要求，机器人不能拖慢主线。
- 与 MES、WMS、工单、扫码和质量系统集成。
- 现场 5G/Wi-Fi 覆盖、网络延迟和安全策略。
- 维护、充电、换电和故障响应必须适配生产制度。

## 买方、预算与 ROI

- 真实买方通常不是单一部门，而是 `工厂运营 + 制造工程 + 自动化 + EHS/安全` 的联合决策。
- 预算主要来自 `自动化改造`、`人体工学改善`、`夜班/缺工补位` 和 `柔性产线升级`，不一定单独列作“人形机器人预算”。
- 关键 KPI 不是炫技，而是 `节拍达成率`、`非增值步行时间`、`工伤/疲劳风险`、`补位弹性`、`首检合格率`。
- 线边场景最常见的 ROI 叙事是：减少搬运和等待、减小波峰波谷、提升多车型切换柔性，而不是一次性彻底替代整岗。

## 市场规模与成熟度判断

- 这个场景没有独立权威市场分类，当前更适合用 `工业自动化预算池` 和 `车厂/制造业真实试点密度` 来判断。
- 固定自动化在类似任务中是 `M5`，AMR 补给是 `M4`，但 humanoid / mobile manipulation 仍处于 `M2-M3`。
- 真正跨过早期门槛的标志不是 demo 视频，而是 `同一客户多工位复制` 或 `同一方案跨工厂复用`。
- 详见 [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]。

## 标杆案例与产业判断

- BMW 在 Leipzig 和 Spartanburg 把 humanoid 放进真实生产验证，说明顶级 OEM 已经把其视作产线工具，而不是纯品牌秀。
- [[10_Wiki/12_Players/19_Manufacturing_Test_Equipment/Jabil｜公司|Jabil]] 与 Apptronik 的合作说明，EMS/合同制造也是重要切入点，因为它们比整车厂更强调柔性制造和多客户复用。
- [[10_Wiki/12_Players/17_System_Integrators_Service/Magna｜公司|Magna]] 与 Sanctuary AI 的合作更像“制造需求 + 汽车 Tier 1 工业化能力”的结合，值得长期跟踪。
- 这一赛道最后的护城河不会只是本体，而是 `工位包、系统集成、远程运维、安全认证、客户复购` 的组合。

## 机会判断

这是人形机器人和 mobile manipulation 最值得优先研究的 S 级场景。原因是它同时具备预算、数据、任务重复、部署可复制和高价值客户。真正的竞争壁垒会来自 `产线部署 SOP + 工位数据 + 安全认证 + 客户复购`，不是单个 demo。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/汽车制造机器人应用 Automotive Manufacturing Robotics｜场景]]
- [[20_Research/21_Theses/前沿机器人应用场景机会｜专题]]
- [[20_Research/21_Theses/车厂机器人应用案例地图｜专题]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]
- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [BMW Group humanoid robot in production](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)
- [Jabil and Apptronik Apollo collaboration](https://investors.jabil.com/news/news-details/2025/Apptronik-and-Jabil-Collaborate-to-Scale-Production-of-Apollo-Humanoid-Robots-and-Deploy-in-Manufacturing-Operations/default.aspx)
- [Sanctuary AI and Magna automotive manufacturing collaboration](https://www.sanctuary.ai/blog/sanctuary-ai-expands-general-purpose-robot-footprint-in-automotive-manufacturing-industry)

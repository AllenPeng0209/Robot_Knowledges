---
type: scenario
status: active
domain: robotics
sector_focus: [automotive, humanoid, mobile-manipulation, industrial-robotics]
buyer: [automotive-oem, tier1-supplier, battery-factory, contract-manufacturer]
robot_form: [industrial-robot, amr, humanoid, mobile-manipulator, quadruped]
maturity: mature-to-frontier
importance: high
tags: [scenario, robotics, automotive, manufacturing]
updated: 2026-04-16
summary: 汽车制造已经形成固定工业工作站、协作工位自动化、厂内物流机器人、移动操作/人形、巡检质检安全五层 robot stack；新机会集中在线边物流、last-meter pick-place、quality assist 和移动巡检。
sector: industrial-manufacturing
subsector: automotive
task_primitives: [pick-place, kitting, line-feeding, quality-inspection, intralogistics]
environment: [factory-indoor, structured, high-safety]
budget_owner: [manufacturing-ops, automation-engineering, plant-management]
deployment_maturity: [industrial-robot-m5, amr-m4, humanoid-m2-m3]
roi_driver: [throughput, ergonomics, flexibility, quality]
data_flywheel_strength: high
safety_complexity: high
related_players: [figure-ai, apptronik, ubtech, amazon-robotics]
---

# 汽车制造机器人应用 Automotive Manufacturing Robotics｜场景

## 场景定义

机器人进入汽车制造全流程，包括冲压、焊装、涂装、总装、电池/电驱装配、厂内物流、质量检测、设备巡检、返修和成品车物流。这里既包含成熟工业机器人，也包含新一代 AMR、四足、人形机器人和移动操作机器人。

## 一句话判断

汽车工厂不是单一机器人场景，而是 `五层 robot stack` 的叠加场：固定工业工作站已经高度成熟，真正的新机会集中在 `工位级柔性自动化 + 厂内物流 + mobile manipulation/humanoid + 移动巡检质检`。

## 车厂内部机器人的五层结构

| 层 | 主要形态 | 主要任务 | 成熟度 |
| --- | --- | --- | --- |
| 1 | 固定工业工作站 | 焊装、喷涂、涂胶、标准 handling、电池/动力总成 cell | 很成熟 |
| 2 | 协作工位自动化 | screw、点胶、机台上下料、轻型装配 | 成熟 |
| 3 | 厂内物流机器人 | SPS、满空箱、rack、sequencing、line-side delivery | 很成熟 |
| 4 | 移动操作与人形 | fixture loading、kitting、line-side pick-place、quality assist | 前沿试点 |
| 5 | 巡检质检安全 | 夜间巡检、热成像、读表、移动质量检查 | 增长期 |

## 子场景页

- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/01_Fixed_Robotic_Cells/固定工业机器人工作站 Automotive Robotic Cells｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/02_Cobots_Workstations/协作机器人与工位级自动化 Automotive Cobots｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/03_Intralogistics_Mobile/厂内物流机器人 Automotive Intralogistics Robots｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/04_Mobile_Manipulation_Humanoid/移动操作与人形机器人 Automotive Mobile Manipulation｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/05_Inspection_Maintenance_Safety/巡检、质检与安全机器人 Automotive Inspection Safety｜场景]]

## 为什么车厂是机器人第一大训练场

- 汽车工厂流程稳定、节拍清楚、质量指标明确，适合用 KPI 衡量机器人。
- 大量岗位是重复、搬运、取放、扫描、检查、拧紧、插接、补给和异常处理。
- 车厂有真实预算、安全体系、MES/WMS/LES 数据系统和工程团队。
- 新能源车引入电池、电驱、热管理和高压系统，让总装和部件装配重新洗牌。
- 人形机器人、移动操作机器人可以先在车厂内部试点，再向其他制造业外溢。

## 汽车制造流程与机器人机会

| 制程                  | 已成熟自动化                     | 新机会                           | 适合机器人形态               |
| ------------------- | -------------------------- | ----------------------------- | --------------------- |
| 冲压 Stamping         | 上下料、码垛、搬运、模具周边自动化          | 模具检查、料架整理、异常件分拣               | 固定工业工作站、AMR、视觉检测      |
| 焊装 Body Shop        | 点焊、弧焊、涂胶、夹具搬运              | 板件取放、fixture loading、柔性补料     | 固定工业工作站、移动操作/人形       |
| 涂装 Paint Shop       | 喷涂、烘烤、部分涂胶                 | 遮蔽、擦拭、打磨、漆面缺陷复检和返修            | 固定工业工作站、移动检测          |
| 总装 Final Assembly   | 部分拧紧、玻璃/轮胎/座椅助力安装          | kitting、线边补给、插件、卡扣、标牌、灯具、内饰小件 | 协作机器人、厂内物流机器人、移动操作/人形 |
| 电池 Battery          | cell/module handling、涂胶、测试 | busbar、线束、热管理件、箱盖、密封复检        | 固定工业工作站、协作机器人、移动操作    |
| 电驱 Powertrain       | 机加工上下料、测试、压装               | 机台上下料、零件转运、连接器插接、质检           | 固定工业工作站、协作机器人、移动操作    |
| 厂内物流 Intralogistics | AGV、AMR、自动叉车、输送线           | 从“运到线边”升级为“拿取并放到工位”           | 厂内物流机器人、移动操作/人形       |
| 质量检测 Quality        | 机器视觉、三坐标、激光扫描              | 移动巡检、gap/flush、标牌/车灯/内饰多点检测   | 巡检质检安全机器人、移动操作/人形     |
| 设备巡检 Maintenance    | 固定传感、SCADA、点检系统            | 读表、热成像、漏液/异响/气味检测、夜间巡检        | 四足、AMR、移动巡检机器人        |
| 成品物流 Yard           | 传统人工驾驶、扫描、贴标               | 自动挪车、充电、外观检查、装车前复核            | 自动驾驶、移动机器人、视觉系统       |

## 新一代机器人最先替代的动作

优先级最高的不是复杂装配，而是这些动作：

- `取`：从料架、料箱、tote、SPS 货架中取件。
- `放`：把零件放入夹具、工装、料盘、传送线或车身指定位置。
- `搬`：短距离搬运中小件、周转箱、空料架、工具和耗材。
- `扫`：扫码、拍照、识别件号、确认 batch 和工单。
- `查`：看缺陷、看是否装错、看间隙、看标签、看灯具/徽标位置。
- `送`：把 kitted parts、totes、耗材送到线边。
- `回`：把空箱、空料架、不良品和工具送回指定点。
- `接管`：在 AMR、输送线、固定机械臂之间做最后一米交接。
- `补位`：在工人请假、夜班、临时节拍变化时补一个重复工位。

## 车厂为什么需要人形或移动操作

| 原因 | 解释 |
| --- | --- |
| 现有工位按人设计 | 货架高度、通道宽度、工装位置、按钮、门、电梯都适配人类 |
| 不想大改产线 | 固定工业机器人需要围栏、夹具和重新布局，人形/移动操作可先低改造试点 |
| 总装长尾多 | 小批量、多车型、个性化配置让专机自动化 ROI 变差 |
| 线边物流仍有人 | AMR 解决移动，但从料架拿件、放到工装、扫码确认仍大量人工 |
| 数据价值高 | 车厂能记录节拍、失败、质量、设备状态和人工干预，适合训练策略 |

## 当前不适合过早替代的动作

- 高节拍、强安全风险、失败会停线的主线核心动作。
- 高复杂度线束铺设和软物体整理。
- 内饰深腔操作、需要触觉判断和复杂姿态切换的动作。
- 非标准返修、故障诊断和经验型问题处理。
- 需要大量跨部门沟通、质量判断和工艺变更决策的岗位。

## 机会判断

汽车制造是 S 级场景，但需要拆开看：

- `成熟自动化`：焊接、喷涂、固定搬运、部分涂胶，机会更多在集成、国产替代和效率优化。
- `正在放量`：AMR/AGV、自动叉车、线边补给、智能物流，这是最先规模化的新增机器人层。
- `前沿试点`：人形/移动操作做板件上料、kitting、inspection、line-side delivery、fixture placement。
- `长期高价值`：总装多工位通用操作、线束、内饰、返修和多车型柔性装配。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[20_Research/21_Theses/车厂内机器人全景与分层图谱｜专题]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/01_Fixed_Robotic_Cells/固定工业机器人工作站 Automotive Robotic Cells｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/02_Cobots_Workstations/协作机器人与工位级自动化 Automotive Cobots｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/03_Intralogistics_Mobile/厂内物流机器人 Automotive Intralogistics Robots｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/04_Mobile_Manipulation_Humanoid/移动操作与人形机器人 Automotive Mobile Manipulation｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/05_Inspection_Maintenance_Safety/巡检、质检与安全机器人 Automotive Inspection Safety｜场景]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/02_General_Line-side/制造业线边操作 Line-side Operations｜场景]]
- [[20_Research/21_Theses/车厂机器人应用案例地图｜专题]]
- [[20_Research/21_Theses/汽车工人工种与机器人替代动作矩阵｜专题]]
- [[20_Research/21_Theses/车厂入局机器人逻辑｜专题]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [BMW Group: First humanoid robot introduced in Plant Leipzig](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)
- [BMW Group: Successful test of humanoid robots at Plant Spartanburg](https://www.press.bmwgroup.com/usa/article/detail/T0444268EN_US/successful-test-of-humanoid-robots-at-bmw-group-plant-spartanburg)
- [Figure: F.02 Contributed to the Production of 30,000 Cars at BMW](https://www.figure.ai/news/production-at-bmw)
- [Apptronik and Mercedes-Benz commercial agreement](https://apptronik.com/news-collection/apptronik-and-mercedes-benz-enter-commercial-agreement)
- [Jabil and Apptronik manufacturing collaboration](https://investors.jabil.com/news/news-details/2025/Apptronik-and-Jabil-Collaborate-to-Scale-Production-of-Apollo-Humanoid-Robots-and-Deploy-in-Manufacturing-Operations/default.aspx)
- [UBTECH humanoid application solutions](https://www.ubtrobot.com/en/Humanoid/solutions/)
- [ForwardX: Chery deploys 98 AMRs](https://www.forwardx.com/chery-deploys-98-forwardx-amrs-in-kaifeng-factorys-final-assembly-workshop/)
- [ABB: Transform automotive manufacturing with speed and intelligence](https://library.e.abb.com/public/6ec767247a844908923e9701f805834c/9AKK108471A7893_en_A_Transform%20automotive%20manufacturing%20with%20speed%20and%20intelligence.pdf?x-sign=OQkeJQdUlpRsGd4%2BAc%2B1ffMN7O0Gzeyc%2FMQSnBfu8dYMKitMaCDc9CCICu4CkoS%2F)
- [KUKA: 1,700 robots are building the ID.3 and ID.4 in Zwickau](https://www.kuka.com/en-de/company/press/news/2020/09/1%2C700-kuka-robots-at-vw)
- [BMW and OMRON Case Study](https://robotics.omron.com/wp-content/uploads/2025/08/BMW-and-OMRON-Case-Study-LD-AMR_ES.pdf)
- [BLS: Assemblers and Fabricators](https://www.bls.gov/ooh/production/assemblers-and-fabricators.htm)
- [O*NET: Team Assemblers](https://www.onetonline.org/link/summary/51-2092.00)

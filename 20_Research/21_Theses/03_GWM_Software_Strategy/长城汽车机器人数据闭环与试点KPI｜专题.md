---
type: thesis
status: active
confidence: medium
time_horizon: 0-3年
importance: high
tags: [thesis, robotics, gwm, data-engine, kpi]
updated: 2026-04-14
summary: 长城汽车机器人试点必须从第一天记录任务、失败、接管、安全、车辆状态和客户反馈，否则只能得到 demo，无法形成机器人业务壁垒。
---

# 长城汽车机器人数据闭环与试点KPI｜专题

## 问题

长城汽车机器人布局如何避免“做了很多 demo，但没有沉淀能力”，把试点变成可复用数据、产品和运营能力。

## 一句话判断

每一个机器人试点都必须变成一个 `episode data factory`。没有任务数据、失败数据、远程接管和安全日志，就无法判断 ROI，也无法训练下一代能力。

## 统一数据结构

每条机器人任务 episode 至少包含：

- `场景`：工厂、越野、矿区、救援、经销商。
- `任务`：巡检、跟随、运输、探路、取放、扫码。
- `机器人型号`：Unitree B2、Go2、人形、AMR 等。
- `车辆型号`：坦克、皮卡、商用车、试验车。
- `环境`：天气、地形、光照、温度、人流、障碍物。
- `传感器`：相机、LiDAR、热成像、气体、IMU、GPS/RTK。
- `动作轨迹`：速度、步态、路径、姿态、载荷。
- `任务结果`：成功、失败、部分成功、人工接管。
- `失败原因`：感知、规划、运动、通信、电量、机械、用户误用。
- `恢复方式`：自主恢复、远程接管、现场人工、任务取消。
- `安全事件`：跌倒、碰撞、近失事件、危险改装、用户越界。
- `客户反馈`：是否愿意继续使用、是否愿意付费。

## 三类试点 KPI

### 工厂机器人 KPI

| KPI | 含义 |
| --- | --- |
| runtime hours | 累计运行小时 |
| task success rate | 任务成功率 |
| intervention rate | 每小时人工接管次数 |
| incident rate | 每小时安全事件 |
| coverage | 巡检点位或工位覆盖率 |
| cycle time | 单任务用时 |
| downtime | 停机时间 |
| defect detection precision / recall | 缺陷检测准确率和召回率 |
| labor saved | 节省工时 |
| line impact | 是否影响主线节拍 |

### 越野车+机器狗 KPI

| KPI | 含义 |
| --- | --- |
| deploy time | 从车辆取出/自动下车到任务开始的时间 |
| dock success rate | 上下车/固定/充电成功率 |
| follow success rate | 跟随车辆或人员成功率 |
| payload delivered | 搬运重量和距离 |
| terrain pass rate | 泥地、沙地、石地、坡道、台阶通过率 |
| battery endurance | 实际任务续航 |
| comms uptime | 车-机器人通信稳定性 |
| user task completion | 用户下达任务完成率 |
| willingness to pay | 用户付费意愿 |
| damage / maintenance cost | 损坏和维护成本 |

### 工业户外客户 KPI

| KPI | 含义 |
| --- | --- |
| inspection route completion | 巡检路线完成率 |
| anomaly detection | 异常检测数量和准确率 |
| human exposure reduction | 减少人员进入危险区域次数 |
| response time | 发现异常到生成工单时间 |
| operation cost per mission | 单次任务成本 |
| customer renewal intent | 客户续约意愿 |
| compliance acceptance | 客户安全/合规验收 |

## Stage Gate

| 阶段 | 通过条件 | 不通过处理 |
| --- | --- | --- |
| Lab demo | 能稳定完成基本动作 | 不进入客户/工厂 |
| Controlled pilot | 100 小时运行、无重大安全事件 | 重做任务定义或硬件配置 |
| Internal deployment | 500 小时运行、成功率和接管率达到目标 | 缩小任务范围 |
| Customer pilot | 客户愿意连续使用并提供反馈 | 不做产品化 |
| Limited product | 明确定价、交付、售后、保险、责任边界 | 继续作为研发项目 |

## 数据权属原则

- 长城工厂数据归长城。
- 车+机器人用户数据必须有明确授权。
- 与宇树共研的数据要明确训练权、复用权、商业使用权。
- B 端客户现场数据必须区分原始数据、脱敏数据、模型改进数据。
- 所有视频、位置和人员相关数据需要隐私策略。

## 你必须建立的看板

- 机器人任务看板。
- 工厂 ROI 看板。
- 安全事件看板。
- 远程接管看板。
- 用户使用看板。
- 车辆-机器人通信看板。
- 供应商质量看板。
- 场景复用看板。

## 相关页面

- [[10_Wiki/11_Maps/长城汽车机器人布局总图｜地图]]
- [[20_Research/21_Theses/长城汽车机器人场景组合与优先级｜专题]]
- [[10_Wiki/11_Maps/机器人数据引擎｜地图]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据飞轮 Data Flywheel｜专题]]
- [[10_Wiki/16_Software/02_Learning_Methods/Fleet Learning 与 Online Adaptation｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/失败轨迹与恢复轨迹｜专题]]
- [[10_Wiki/16_Software/03_Data_Training/机器人数据质量与 QA｜专题]]

## 主要来源

- [长城汽车官网：长城汽车与宇树科技达成战略合作](https://www.gwm.com.cn/news/3403667.html)
- [BMW Group: Successful test of humanoid robots at Plant Spartanburg](https://www.press.bmwgroup.com/usa/article/detail/T0444268EN_US/successful-test-of-humanoid-robots-at-bmw-group-plant-spartanburg)
- [Figure: F.02 Contributed to the Production of 30,000 Cars at BMW](https://www.figure.ai/news/production-at-bmw)
- [Unitree B2](https://www.unitree.com/b2/)

---
type: concept
subtype: system
status: active
name_cn: 机器人关节模组
name_en: Robot Joint Module
aliases: [Joint Module, Actuator Module, Robot Actuator]
tags: [concept, robotics, hardware, actuator, joint]
importance: high
updated: 2026-04-10
summary: 机器人关节模组是把电机、传动、编码器、力/力矩传感器、驱动器和结构件集成为可量产运动单元的系统，是人形机器人 BOM、可靠性和供应链价值最集中的环节。
---

# 机器人关节模组 Robot Joint Module｜系统

## 定义

机器人关节模组是整机运动的标准化单元，通常集成电机、减速器或丝杠、轴承、编码器、力/力矩传感器、伺服驱动、散热和结构安装界面。

## 为什么重要

- 它是 [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]] 从零件走向量产模块的形态。
- 人形机器人自由度多，关节模组数量大，一致性、寿命和良率直接决定整机爬坡。
- 上游供应商从“卖单个零件”升级到“卖关节模组”，价值捕获能力会明显上升。

## 两类主流关节

| 类型 | 组成 | 典型位置 | 关键指标 |
| --- | --- | --- | --- |
| 旋转关节 | [[10_Wiki/15_Hardware/无框力矩电机 Frameless Torque Motor｜零部件]]、减速器、编码器、轴承、[[10_Wiki/15_Hardware/力矩传感器 Torque Sensor｜零部件]]、驱动器 | 肩、髋、腕、颈、肘部旋转 | 扭矩密度、回差、回驱性、效率、冲击寿命 |
| 线性关节 | 电机、[[10_Wiki/15_Hardware/行星滚柱丝杠 Planetary Roller Screw｜零部件]]、轴承、力传感器、编码器、驱动器 | 膝、踝、肘、部分腿臂结构 | 推力密度、寿命、噪声、摩擦、自锁、定位精度 |

## 供应链玩家

- [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/三花智控 Sanhua｜公司]]：仿生机器人机电执行器，能力确认，Tesla 定点未确认。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/拓普集团 Tuopu｜公司]]：Robot Actuator Division，覆盖 linear actuator system 和 rotary actuator system。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/绿的谐波 Leaderdrive｜公司]]：从谐波减速器向旋转关节、线性执行器、行星滚柱丝杠延伸。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]：完整 motion portfolio，覆盖 bearings、linear/rotary actuators、sensors 和智能执行器。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鸣志电器 MOONS｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/江苏雷利 Leili｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鼎智科技 DINGS Motion｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/步科股份 Kinco｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/雷赛智能 Leadshine｜公司]]：电机、微型驱动、伺服与灵巧手组件观察池。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/北特科技 Beite｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/贝斯特 Best Precision｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/Rollvis｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/Ewellix｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/THK｜公司]]：线性执行器与丝杠 benchmark。
- [[10_Wiki/12_Players/13_Components_Sensing_Perception/Renishaw｜公司]]、[[10_Wiki/12_Players/13_Components_Sensing_Perception/Heidenhain｜公司]]、[[10_Wiki/12_Players/13_Components_Sensing_Perception/Tamagawa Seiki｜公司]]：关节位置反馈与二次编码器 benchmark。
- [[10_Wiki/12_Players/14_Components_Structure_Connectivity/TE Connectivity｜公司]]、[[10_Wiki/12_Players/14_Components_Structure_Connectivity/Molex｜公司]]、[[10_Wiki/12_Players/14_Components_Structure_Connectivity/Amphenol｜公司]]：连接器、线束和自动充电接口可靠性观察池。

## 成本与瓶颈

- 关节模组不是把零件拼起来，而是要解决装配公差、热、线束、密封、润滑、冲击和长期漂移。
- 量产瓶颈往往是测试和标定，不是单颗样品性能。
- 真正有价值的供应商要能给出寿命曲线、失效模式、备件策略和批量一致性数据。

## 对长城的判断

长城如果评估本体伙伴，应要求对方披露：

- 每类关节模组的主供应商和二供。
- 寿命测试、冲击测试、粉尘/水/油环境测试。
- 维修更换时间和备件价格。
- 关节日志是否能进入长城 episode schema。
- 供应商是否允许长城做部件级 benchmark。

## 相关页面

- [[10_Wiki/11_Maps/机器人零部件与上游供应链地图｜地图]]
- [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]]
- [[10_Wiki/15_Hardware/行星滚柱丝杠 Planetary Roller Screw｜零部件]]
- [[10_Wiki/15_Hardware/无框力矩电机 Frameless Torque Motor｜零部件]]
- [[10_Wiki/15_Hardware/力矩传感器 Torque Sensor｜零部件]]
- [[10_Wiki/15_Hardware/编码器与位置反馈 Encoder｜零部件]]
- [[10_Wiki/15_Hardware/连接器与线束 Connectivity｜零部件]]
- [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]]

## 主要来源

- [Schaeffler: Humanoids at Schaeffler](https://www.schaeffler.com/remotemedien/media/_shared_media_rwd/08_investor_relations/presentations/20260205_humanoids_at_schaeffler.pdf)
- [Leaderdrive 2024 Annual Report](https://www.100est.com/res/financial-report/r2024/SH688017_202504291664583528.pdf)

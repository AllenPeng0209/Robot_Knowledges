---
type: concept
subtype: system
status: active
name_cn: 灵巧手
name_en: Dexterous Hand
aliases: [Dexterous Hand]
tags: [concept, robotics, hardware, dexterous-hand]
importance: medium
updated: 2026-04-10
summary: 灵巧手代表人形操作能力的上限方向，但它同时放大了微电机、微型传动、触觉、控制和数据采集复杂度，因此价值高、争议也大。
---

# 灵巧手 Dexterous Hand｜系统

## 定义

灵巧手是具备多指、多自由度和较强抓取适应性的机器人末端操作系统，目标是逼近人手在抓、捏、拧、拨、插等动作上的通用性。

## 为什么重要

- 它决定机器人能否从“拿起大件”走向“处理复杂小件和工具”。
- 对通用人形叙事来说，灵巧手是最能展示上限的部位之一。
- 但它也最容易把系统推向高成本、高复杂度和低可靠性的另一端。

## 技术原理

- 核心是多指运动学、传动方案、触觉反馈和抓取控制的协同。
- 常见方案包括腱绳驱动、齿轮传动、欠驱结构和更高集成度的小型关节模组。
- 真正可用的灵巧手，不只要能动，还要能与 [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]、[[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]] 和感知模型配合。

## 核心指标

- 自由度数量与可执行抓取类型
- 指尖力控能力、重复精度和响应速度
- 触觉/力觉感知能力
- 重量、体积、耐用性和维护频率
- 单手成本、装配复杂度和标定成本

## 技术路线分歧

- 高自由度拟人手最强于能力上限，但成本和控制复杂度也最高。
- 欠驱手、任务型夹爪或可更换末端执行器更容易部署，但通用性不足。
- 市场最大的分歧不在“能不能做出来”，而在“是否值得在当前阶段优先部署”。

## 产业链玩家

- 上游是小型执行器、传动件、触觉传感器与材料方案。
- 中游是手部模组、控制系统和整机集成团队。
- 从整机路线看，[[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]]、[[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]]、[[10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司]] 都在尝试用不同成本结构处理这个问题。
- 小型电机和驱动重点看 [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鸣志电器 MOONS｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/江苏雷利 Leili｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/鼎智科技 DINGS Motion｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/雷赛智能 Leadshine｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/Maxon｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/Faulhaber｜公司]]。
- 微型传动和手部模组重点看 [[10_Wiki/12_Players/12_Components_Actuation_Drive/01_Motors_Drives/兆威机电 Zhaowei｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/五洲新春 Wuzhou Xinchun｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/03_Screw_Linear_Actuators/舍弗勒 Schaeffler｜公司]]。
- 触觉/力觉重点看 [[10_Wiki/12_Players/13_Components_Sensing_Perception/Bota Systems｜公司]]、[[10_Wiki/12_Players/13_Components_Sensing_Perception/ATI Industrial Automation｜公司]]、XELA Robotics、Touchlab、Tekscan。

## 成本与瓶颈

- 灵巧手的最大问题不是“贵”，而是贵了之后未必立刻换来更高 deployability。
- 瓶颈包括高自由度带来的控制难度、示教与数据采集成本、耐用性和维护复杂度。
- 所以它既是能力 upside，也是最典型的“hype 很强、量产和部署更慢”的模块。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]] 来说，灵巧手决定操作上限，但未必决定第一波商业化。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]] 来说，很多场景先用更简单末端执行器就足够。
- 它与 [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]] 的泛化能力、[[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]] 的任务分解能力高度耦合。

## 相关页面

- [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]]
- [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]]
- [[10_Wiki/15_Hardware/无框力矩电机 Frameless Torque Motor｜零部件]]
- [[10_Wiki/15_Hardware/力矩传感器 Torque Sensor｜零部件]]
- [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]

## 主要来源

- 当前以公开产品演示和系统架构判断为主，待后续补充更多手部模组、触觉方案和成本拆解资料。
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]

---
type: concept
subtype: software
status: active
name_cn: 全身控制
name_en: Whole-Body Control
aliases: [Whole-Body Control, WBC]
tags: [concept, robotics, software, whole-body-control]
importance: high
updated: 2026-04-09
summary: 全身控制是把多关节、多接触和多任务约束统一起来的核心控制层，对人形和移动操作系统尤其关键。
---

# 全身控制 Whole-Body Control｜软件

## 定义

全身控制是面向多自由度机器人，把平衡、接触、姿态、末端任务和力矩约束统一求解的控制方法与软件层。

## 为什么重要

- 对人形机器人来说，没有全身控制，就很难同时处理站立、行走、抓取和抗扰动。
- 对移动操作系统来说，它决定底盘和机械臂能否协同，而不是各管各的。
- 这是机器人从“单一关节控制”迈向“整机协调控制”的分水岭。
- 放到经济层面看，全身控制更像是把硬件性能兑现成可部署能力的关键软件层: 它本身不太直接拿走 BOM 价值，但会强烈影响良率、维护成本和整机 TCO，见 [[10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题]] 与 [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]]。

## 技术原理

- 常见做法是基于动力学模型、逆动力学、任务优先级和约束优化来求解关节目标或力矩。
- 系统需要同时考虑接触约束、重心、稳定性和任务目标。
- 在实际工程里，它通常接收 [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]] 的目标，并依赖 [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]] 的带宽和一致性来兑现控制效果。

## 核心指标

- 姿态与末端跟踪误差
- 抗扰动能力与恢复时间
- 接触稳定性和滑移控制
- 控制频率、计算延迟和鲁棒性
- 能耗、热负载与硬件磨损影响

## 技术路线分歧

- 模型驱动的层级控制依然是主流，因为可解释、可约束、便于安全治理。
- 学习式控制或残差学习能改善复杂工况，但难点在稳定性证明和可维护性。
- 工程上的真实分歧常常不是“用不用学习”，而是“学习介入到哪一层才不破坏系统可靠性”。

## 产业链玩家

- 这一层很少独立卖成标准品，更多是整机厂和顶级系统团队的核心能力。
- [[10_Wiki/12_Players/11_Automakers/特斯拉 Optimus｜公司]]、[[10_Wiki/12_Players/05_Embodiment_OEMs/Figure AI｜公司]]、[[10_Wiki/12_Players/05_Embodiment_OEMs/宇树科技 Unitree｜公司]] 的系统差异，最终都会反映到这一层。
- 平台方和工具链生态会提供接口、仿真与开发支持，但真正的性能壁垒通常留在整机内部。

## 成本与瓶颈

- 主要成本不在软件本身，而在建模、标定、仿真验证和持续调参。
- 最大瓶颈是模型误差、接触不确定性、硬件一致性和实时性。
- 这也是为什么全身控制对 deployability 的影响很大，但外部很难从 demo 直接看穿。
- 也因此，这一层通常通过降低摔倒、停机、过热和维护频率来创造价值；只有少数做成整机平台能力的团队，才能把这种控制优势转成更高毛利。

## 与主轴赛道的关系

- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]，它是把走路和操作揉成一个系统的核心层。
- 对 [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]，它是底盘-机械臂协同和动态任务稳定性的关键。
- 它与 [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]、[[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]、[[10_Wiki/15_Hardware/执行器 Actuator｜硬件]] 紧密耦合。

## 相关页面

- [[10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题]]
- [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]]
- [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
- [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]
- [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]]
- [[10_Wiki/15_Hardware/谐波减速器 Harmonic Reducer｜零部件]]
- [[10_Wiki/15_Hardware/灵巧手 Dexterous Hand｜系统]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]

## 主要来源

- 当前以机器人控制架构常识和整机系统判断为主，待后续补充更具体的控制论文与工程实现资料。
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]

---
type: concept
subtype: component
status: active
name_cn: 谐波减速器
name_en: Harmonic Reducer
aliases: [Harmonic Reducer]
tags: [concept, robotics, hardware, reducer]
importance: high
updated: 2026-04-09
summary: 谐波减速器是高精度机器人关节的关键传动件，优势在紧凑和低回差，难点在寿命、耐冲击、成本和供应商集中度。
---

# 谐波减速器 Harmonic Reducer｜零部件

## 定义

谐波减速器是一种利用柔轮弹性变形实现高减速比和高精度传动的机械部件，常见于机器人关节、机械臂和高精度伺服系统。

## 为什么重要

- 它让机器人在有限体积里获得更高可用力矩和更低回差。
- 对很多关节方案来说，减速器直接决定定位精度、重复精度和运动手感。
- 供应商集中、工艺要求高，使它长期处在价值链的关键卡点位置。

## 技术原理

- 谐波减速器通常由波发生器、柔轮和刚轮组成。
- 通过波发生器让柔轮产生弹性变形，形成少齿差啮合，从而得到高减速比。
- 它的优势是体积紧凑、回差低，但代价是柔轮疲劳、冲击耐受和寿命管理更难。

## 核心指标

- 回差、重复精度和扭转刚度
- 减速比、额定输出力矩和效率
- 寿命、耐冲击性和磨损速度
- 重量、尺寸和装配一致性
- 单价、交期和批量良率

## 技术路线分歧

- 谐波路线适合追求高精度和紧凑结构，但在高冲击、长寿命场景下不一定占优。
- 行星、摆线或 RV 等路线在刚性和寿命上可能更有优势，但尺寸、重量或系统适配不同。
- 如果执行器向准直驱或直接驱动发展，对高比减速器的依赖会下降，但短期内还难全面替代。

## 产业链玩家

- 上游核心是高精密齿形加工、材料和轴承工艺能力。
- 中游是减速器制造商与关节模组厂，再向下进入 [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]] 和整机系统。
- 对 [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]] 来说，供应商集中意味着一旦产能、寿命或价格卡住，整机节奏就会受影响。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/Harmonic Drive｜公司]] 是谐波/strain wave gear 全球 benchmark。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/绿的谐波 Leaderdrive｜公司]] 是国产谐波减速器和关节模组观察对象。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/双环传动 Shuanghuan｜公司]]、[[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/中大力德 Zhongda Leader｜公司]] 代表国产精密齿轮、减速器和机电一体化延伸路径。
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/Nabtesco｜公司]] 主要是 RV/精密减速器 benchmark，不应简单归为谐波，但在人形机器人高冲击关节路线对比中很有参考价值。

## 成本与瓶颈

- 这类部件贵，不只是因为材料，而是因为精加工、寿命验证和一致性都难。
- 瓶颈通常体现在磨损、疲劳、冲击工况和长期保持精度上，而不是单次 demo 能否运转。
- 对投资和供应链判断来说，谐波减速器的重要性在于它既影响 BOM，也影响维护与可靠性。

## 与主轴赛道的关系

- 它是 [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]] 里的关键成本项之一。
- 它与 [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]] 一起决定人形和机械臂关节的精度与可制造性。
- 其上限会直接影响 [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]] 能否把理论控制效果落到真实硬件上。

## 相关页面

- [[10_Wiki/14_Value_Chain/机器人价值分配 Value Capture｜专题]]
- [[10_Wiki/14_Value_Chain/人形机器人 BOM 与成本结构｜专题]]
- [[10_Wiki/15_Hardware/执行器 Actuator｜硬件]]
- [[10_Wiki/16_Software/05_Runtime_Control/全身控制 Whole-Body Control｜软件]]
- [[10_Wiki/13_Sectors/工业机器人 Industrial Robot｜赛道]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/Harmonic Drive｜公司]]
- [[10_Wiki/12_Players/12_Components_Actuation_Drive/02_Reducers_Transmission/Nabtesco｜公司]]

## 主要来源

- 当前以机器人传动部件常识框架和产业链判断为主，待后续补充具体厂商、价格和寿命数据。
- [[10_Wiki/11_Maps/机器人产业链总图｜地图]]
- [Harmonic Drive technology](https://harmonicdrive.de/en/technology/)
- [Nabtesco Robot Precision Reduction Gears](https://www.nabtesco.com/en/products/robot/)

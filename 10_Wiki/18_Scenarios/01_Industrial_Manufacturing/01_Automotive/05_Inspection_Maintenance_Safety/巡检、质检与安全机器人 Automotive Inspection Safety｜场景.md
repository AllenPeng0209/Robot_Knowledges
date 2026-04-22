---
type: scenario
status: active
domain: robotics
sector_focus: [inspection, quadruped, mobile-inspection, automotive]
buyer: [quality, maintenance, ehs, plant-management]
robot_form: [quadruped, amr, mobile-inspection-robot, humanoid]
maturity: growth
importance: high
tags: [scenario, robotics, automotive, inspection, quadruped]
updated: 2026-04-16
summary: 车厂里的巡检、质检与安全机器人主要做移动视觉检测、夜间点检、热成像、读表、异常告警和危险区域巡逻，是当前比 humanoid 总装更稳的落地方向。
---

# 巡检、质检与安全机器人 Automotive Inspection Safety｜场景

## 场景定义

这里指在汽车工厂内部进行 `quality inspection、equipment patrol、EHS safety service、异常发现与工单回流` 的移动机器人系统。

## 一句话判断

如果车厂想先买“看得见价值、又不碰主线节拍”的机器人，巡检与质检通常比 humanoid 装配更稳。

## 主要任务

- 读表、热成像、漏液、异响检查
- 电柜、电机、轴承和管路夜间巡检
- gap/flush、标签、车灯、徽标、外观缺陷辅助检测
- 危险区域代人巡逻
- 工单生成与异常闭环

## 主要形态

| 形态 | 最适合任务 |
| --- | --- |
| 四足机器人 | 楼梯、障碍、非规则地面、危险区域巡检 |
| AMR/移动检测车 | 规则通道、多点视觉扫描、厂房巡检 |
| 人形/移动操作 | 需要扫码、按按钮、开门、补充简单交互的移动质检 |

## 当前公开案例

- Hyundai/Kia 与 Boston Dynamics 的工厂安全服务机器人路线，说明四足先从安全巡检进入车厂。
- UBTECH 已在 NIO、FAW-Volkswagen Qingdao 等样本里把 humanoid 用于质量检测类任务。
- BMW 把 physical AI center、标准接口和 IT/data model 纳入工厂体系，也意味着未来移动质检会更系统化。

## 为什么这层值得优先做

- 风险相对可控，不容易因为一次失败直接停整条主线。
- KPI 清晰：覆盖率、异常发现率、人工替代率、夜班巡检时长、工单闭环时间。
- 与车厂已有 CMMS、EHS、MES/quality systems 容易打通。

## 对长城的意义

- 这是长城最适合优先自建内部试点的车厂机器人层之一。
- 机器狗、AMR 巡检车和移动视觉质检都可用现有工厂先做 benchmark。
- 真正关键不是机器人外形，而是 `异常闭环、工单系统、teleop 接管、数据留存`。

## 相关页面

- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/汽车制造机器人应用 Automotive Manufacturing Robotics｜场景]]
- [[10_Wiki/13_Sectors/四足机器人 Quadruped Robot｜赛道]]
- [[20_Research/21_Theses/车厂内机器人全景与分层图谱｜专题]]
- [[20_Research/21_Theses/车厂机器人应用案例地图｜专题]]

## 主要来源

- [Hyundai: Factory Safety Service Robot with Boston Dynamics](https://www.hyundai.news/eu/articles/press-releases/factory-safety-service-robot-boston-dynamics.html)
- [Boston Dynamics Orbit](https://dev.bostondynamics.com/docs/concepts/orbit/about_orbit)
- [UBTECH Humanoid Industrial Application Solutions](https://www.ubtrobot.com/en/Humanoid/solutions/)
- [BMW Group: First humanoid robot introduced in Plant Leipzig](https://www.bmwgroup.com/en/news/general/2026/humanoid-robot-in-leipzig.html)

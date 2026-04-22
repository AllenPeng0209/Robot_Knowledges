---
type: scenario
status: active
domain: robotics
sector_focus: [cobot, automotive, workstation-automation]
buyer: [process-engineering, plant-improvement, quality, maintenance]
robot_form: [cobot, workstation-arm]
maturity: mature-to-growth
importance: high
tags: [scenario, robotics, automotive, cobot]
updated: 2026-04-16
summary: 协作机器人在车厂更像工位级柔性自动化层，重点覆盖拧紧、点胶、测试上下料、轻型装配和人体工学差但节拍没那么极限的工序。
---

# 协作机器人与工位级自动化 Automotive Cobots｜场景

## 场景定义

这里指部署在单个工位、机台或小型单元里的 cobot/workstation robot。它们通常不追求 body shop 那种极限节拍，而是追求 `部署快、换线快、围栏少、对人工工位改造小`。

## 一句话判断

协作机器人是车厂从传统工业臂走向柔性操作的过渡层，也是判断 humanoid 是否真有优势的直接 benchmark。

## 典型任务

- screw-bolt tightening
- dispensing / gluing / sealing
- machine tending
- 小件上料与下料
- 电气测试、工装测试、EOL 辅助
- 轻型 pick-place
- 与人工并行的重复动作补位

## 为什么车厂会买 cobot

- 某些工位节拍不值得上完整机器人岛。
- 新车型导入、工艺调整、工位改造更频繁。
- 很多痛点来自人体工学差和重复劳损，而不是完全无人化。
- 质量和一致性比速度更重要的轻型任务，cobot 更合适。

## 与工业臂、人形的边界

| 形态 | 最强项 | 最弱项 |
| --- | --- | --- |
| 工业臂 | 高负载、高节拍、重工位 | 柔性差、改造重 |
| 协作机器人 | 工位级柔性、导入快、安全包友好 | 速度和负载有限 |
| 人形/移动操作 | 适配人类工位、跨工位移动 | 可靠性和成本还没过关 |

## 适合优先自动化的工位

- 电驱和电池的小型测试/上料工位。
- 轻型点胶、标签、贴附、扫码。
- 仪表台、车门、饰件的局部 screw/press 操作。
- 品质辅助检查前后的重复搬运。

## 对长城的意义

- 协作机器人不是旁枝，而是车厂最容易快速出结果的柔性自动化层。
- 如果一个任务用 cobot 已经能低成本跑通，就不该强行上 humanoid。
- 长城内部最好把 `cobot ROI` 当作 humanoid/mobile manipulation 的最低对照线。

## 相关页面

- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/汽车制造机器人应用 Automotive Manufacturing Robotics｜场景]]
- [[10_Wiki/13_Sectors/协作机器人 Collaborative Robot｜赛道]]
- [[20_Research/21_Theses/车厂内机器人全景与分层图谱｜专题]]
- [[20_Research/21_Theses/汽车工人工种与机器人替代动作矩阵｜专题]]

## 主要来源

- [Universal Robots e-Series brochure](https://www.universal-robots.com/media/1802609/it-e-series_brochure_.pdf)
- [KUKA: 1,700 robots are building the ID.3 and ID.4 in Zwickau](https://www.kuka.com/en-de/company/press/news/2020/09/1%2C700-kuka-robots-at-vw)
- [HYUNDAI WIA Sustainability Report](https://www.hyundai-wia.com/upload/download/2022_Sustainability_En.pdf)

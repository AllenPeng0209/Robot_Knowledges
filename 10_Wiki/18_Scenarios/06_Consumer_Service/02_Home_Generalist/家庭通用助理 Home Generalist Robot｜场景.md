---
type: scenario
status: active
domain: robotics
sector_focus: [humanoid, service-robotics, home-robotics]
buyer: [consumer, elderly-care-family, smart-home-platform]
robot_form: [humanoid, wheeled-dual-arm, smart-home-robot]
maturity: long-term-frontier
importance: medium
tags: [scenario, robotics, home-robot, humanoid]
updated: 2026-04-11
summary: 家庭通用助理是长期最大想象空间之一，但短期落地难度高；真正值得看的不是“会不会做家务”，而是哪些细分任务先能被做成安全、低价、低维护的消费产品。
sector: consumer-service
subsector: home-generalist
task_primitives: [fetch-carry, tidying, monitoring, smart-home-control, companionship]
environment: [home-indoor, unstructured, privacy-sensitive]
budget_owner: [consumer, family-caregiver, smart-home-platform]
deployment_maturity: [single-task-home-m5, generalist-home-m0-m1]
roi_driver: [convenience, care-support, retention, serviceability]
data_flywheel_strength: high
safety_complexity: high
related_players: [1x, samsung-ballie, matic]
---

# 家庭通用助理 Home Generalist Robot｜场景

## 场景定义

机器人在家庭中执行整理、取物、清洁、洗衣、陪伴、提醒、看护、简单烹饪、老人辅助和智能家居控制等任务。

## 为什么有需求

- 老龄化、独居、护理成本上升和家务负担构成长期需求。
- 消费者已经接受扫地机器人和智能家居，但通用物理助理仍未成熟。
- 人形机器人叙事最容易指向家庭，但家庭是最复杂、最非结构化、最难服务的场景之一。

## 机器人做什么

- 取水、拿药、拿遥控器、递物。
- 简单整理桌面、捡地面物品、收玩具。
- 洗衣流程中的搬运、分类、折叠部分任务。
- 老人提醒、跌倒检测、远程看护。
- 与家电联动：洗衣机、洗碗机、门锁、灯光、空调。

## 适合什么机器人形态

- `轮式双臂机器人`：比双足人形更可能先进入家庭，因为稳定、续航和成本更可控。
- `人形机器人`：长期有适配人类空间的优势，但安全和成本压力大。
- `家电生态机器人`：可能以智能家电组合形式出现，而不是单体通用机器人。

## 典型任务流与替代动作

- 家庭任务通常不是单一步骤，而是 `感知物品 -> 导航到目标点 -> 抓取/递送 -> 与家电或人互动 -> 处理异常和偏好变化`。
- 最容易先产品化的是 `拿取指定物品`、`桌面/地面简单收纳`、`提醒与看护`、`家电联动`。
- 难点不在于会做一件事，而在于每个家庭布局、物品、规矩、隐私边界都不同。
- 家庭场景里，任何一次失败都会直接伤害用户信任，因此容错空间比 B2B 场景小得多。

## 数据需求

- 多样家庭布局、物品、光照、宠物、儿童和杂物。
- 家务 demonstration、失败、恢复、偏好和用户反馈。
- 隐私敏感视频、语音、家庭成员行为数据。
- 家电 API、房间地图、物品位置记忆。

## 落地门槛

- 消费者价格敏感，硬件必须极低成本且高可靠。
- 家庭隐私和安全要求极高。
- 任务长尾极其复杂，失败容忍度低。
- 售后、维修、安装和用户教育成本高。
- 机器人需要与家电、门、电梯、楼梯、宠物和儿童共存。

## 买方、预算与 ROI

- 家庭不是企业采购，买方通常是 `消费者本人`、`养老家庭`、`智能家居平台`。
- ROI 不能只算人工替代，更常见的是 `便利性`、`安全感`、`老人独居支持`、`情绪价值`。
- 这意味着消费级机器人必须像家电一样稳定、便宜、低维护，而不是像工业设备那样靠现场服务支撑。
- 真正成熟之前，家庭 generalist 很难承接高客单价和高维护模式。

## 市场规模与成熟度判断

- IFR 2024 消费级服务机器人销量约 `20.1 million` 台，其中 `97%` 仍是 domestic single-purpose。
- `care-at-home` 机器人销量仅约 `536` 台，这说明家庭 generalist 和养老通用助理距离拐点还很远。
- 因此家庭单任务机器人可看作 `M5`，家庭通用助理基本仍在 `M0-M1`。
- 详见 [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]。

## 标杆案例与产业判断

- 家庭真正跑通的仍然是扫地、割草、安防摄像头和家电联动，不是通用 humanoid。
- 这一场景极适合做长期技术愿景，但不适合做近三年资源配置主轴。
- 最现实的路线不是直接卖“家用人形保姆”，而是从 B2B 半结构化场景先把移动、取放、异常恢复和成本降下来。
- 如果未来进入家庭，轮式双臂与家电生态整合，可能比双足人形更早商业化。

## 机会判断

这是 C+ 短期、S 长期场景。现在不应把它作为第一商业化判断标准，而应把它当作技术远景。更务实的路径是从家庭外的半结构化 B2B 场景积累动作能力和成本下降，再逐步进入家庭。

## 相关页面

- [[10_Wiki/11_Maps/机器人应用场景机会地图｜地图]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[10_Wiki/13_Sectors/服务机器人 Service Robot｜赛道]]
- [[20_Research/21_Theses/前沿机器人应用场景机会｜专题]]
- [[20_Research/21_Theses/机器人应用场景市场规模与成熟度矩阵｜专题]]
- [[20_Research/21_Theses/机器人应用场景任务拆解与落地门槛｜专题]]

## 主要来源

- [IFR World Robotics 2025 Service Robots Executive Summary](https://ifr.org/img/worldrobotics/Executive_Summary_WR_2025_Service_Robots.pdf)

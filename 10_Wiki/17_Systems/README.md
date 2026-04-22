# 17_Systems Folder Guide

## 当前子目录

- `01_Core_Architecture`
  - 放总览型系统架构页
- `02_Perception_Navigation_Manipulation`
  - 放感知、定位、导航、操作这类机器人能力闭环页
- `03_Runtime_Integration`
  - 放中间件、技能运行时、工业软件集成、实时 runtime 这类运行与接口层
- `04_RobotOps_Orchestration`
  - 放 fleet management、多机器人编排、设施级控制平面
- `05_Safety_Security`
  - 放网络安全、设备信任和系统安全边界
- `06_Facility_Interfaces`
  - 放 elevator、door、charging、VDA 5050、facility API 这类设施接口层

## 放置原则

- 如果问题是“机器人某个能力栈由哪些模块组成”，优先放 `17_Systems`
- 如果问题是“某个算法/框架/软件工具是什么”，优先放 `16_Software`
- 如果问题是“某种系统能力该怎么采购、评估、治理、商业化”，优先放 `20_Research`

## 当前与 16_Software 的边界

- `16_Software` 偏 `方法、框架、软件工具`
- `17_Systems` 偏 `系统分层、接口、运行边界、部署结构`

## 维护规则

- 不要把 `MES/WMS/PLC`、`MLOps`、`network security` 这类系统主题塞回 `16_Software`
- 新增 durable page 后，记得同步更新：
  - `[[10_Wiki/11_Maps/机器人软件栈总纲｜地图]]`
  - `[[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]`
  - `[[00_System/Index]]`
  - `[[00_System/Log]]`

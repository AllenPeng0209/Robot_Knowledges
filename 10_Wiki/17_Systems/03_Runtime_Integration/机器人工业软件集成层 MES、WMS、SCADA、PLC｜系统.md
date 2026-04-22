---
type: system
status: active
tags: [system, robotics, mes, wms, scada, plc, opcua, ethercat]
updated: 2026-04-14
summary: 机器人在工厂里真正要对接的是 MES、WMS、SCADA、PLC、OPC UA、EtherCAT 与权限系统，这层决定车厂 deployment 能否从 demo 变成正式产线能力。
---

# 机器人工业软件集成层 MES、WMS、SCADA、PLC｜系统

## 这页回答什么

机器人进入工厂后，软件上到底要和哪些工业系统对接，以及为什么 `MES / WMS / SCADA / PLC / OPC UA / EtherCAT / 权限系统` 才是车厂 deployment 的硬门槛。

## 核心结论

- 进工厂最难的往往不是模型，而是工业软件集成。
- 机器人必须同时理解 `工单、物料、工位状态、互锁、报警、权限、审计`，否则只能停留在孤岛 demo。
- 对车厂而言，这一层比大多数算法争论更重要，因为它直接决定能否进正式生产体系。

## 这层的真实对象

| 系统 | 主要职责 | 机器人需要什么 |
| --- | --- | --- |
| MES | 工单、工序、追溯、节拍 | 接任务、回写状态、异常报工 |
| WMS / WES | 库位、库存、波次、搬运任务 | 取放任务、库位确认、库存回写 |
| SCADA / HMI | 现场监控、报警、历史数据 | 状态透传、报警联动、人工确认 |
| PLC | 设备互锁、动作握手、急停逻辑 | 安全握手、工位 ready/busy、I/O 信号 |
| OPC UA | 跨系统互联标准接口 | 结构化变量和事件交互 |
| EtherCAT | 实时工业总线 | 控制周期、驱动和 I/O 时序 |
| IAM / 权限系统 | 账号、角色、审计 | 谁能派任务、谁能接管、谁能 OTA |

## 为什么这层最容易被低估

- 因为它不酷，但所有 serious deployment 都绕不开。
- 很多机器人项目失败，不是动作做不出来，而是：
  - 工单系统对不上
  - 工位握手没打通
  - 报警没人接
  - 权限边界不清
  - 追溯与审计不合规

## 车厂里最常见的四类接口

### 1. 工单与任务接口

- 机器人要知道 `什么时候去做、做哪一单、做完回哪条记录`。
- 这通常意味着与 MES / WMS 的 API 或消息总线深度联动。

### 2. 工位握手接口

- 机器人在工位上执行前后，必须和 PLC / 设备控制器交换状态：
  - ready
  - busy
  - fault
  - safe-to-enter
  - cycle-complete

### 3. 安全与权限接口

- 远程接管、参数修改、版本发布都必须纳入权限系统和审计体系。
- 对车厂而言，这一层不能停留在机器人厂商自己的后台。

### 4. 历史记录与追溯接口

- 机器人动作如果不能回写 traceability system，后续质量问题、返修与责任界定会非常困难。

## 对长城最重要的判断

- 长城如果做机器人，最该提前固化的是 `station contract`：
  - 机器人从哪些系统接任务
  - 完成后向哪些系统回写
  - 异常时由谁接管、写入哪个工单系统
  - 设备互锁和急停如何跨系统传播

## 相关页面

- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人技能运行时与任务编排 Skill Runtime｜系统]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人实时控制与边缘推理 Runtime｜系统]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/多机器人与设施级编排 Multi-Robot Orchestration｜系统]]
- [[20_Research/21_Theses/02_Software_Governance/业界如何补齐机器人 deployment 缺口｜专题]]
- [[20_Research/21_Theses/机器人采购、渠道、系统集成与招投标｜专题]]
- [[20_Research/21_Theses/机器人 Buyer、预算方与验收链｜专题]]

## 主要来源

- [OPC UA overview](https://opcfoundation.org/about/opc-technologies/opc-ua/)
- [EtherCAT Technology](https://www.ethercat.org/en/technology.html)
- [Siemens Opcenter](https://plm.sw.siemens.com/en-US/opcenter/)
- [Ignition by Inductive Automation](https://www.inductiveautomation.com/ignition)
- [Beckhoff TwinCAT](https://www.beckhoff.com/en-en/products/automation/twincat/)

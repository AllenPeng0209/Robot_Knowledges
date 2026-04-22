---
type: thesis
status: active
confidence: high
time_horizon: 1-3年
importance: high
tags: [thesis, robotics, SAT, acceptance, pilot, deployment]
updated: 2026-04-14
summary: 机器人商业化真正的转折点，不是实验室通过，而是能否在真实站点通过 SAT、稳定运行期和试点准入闸门，把技术能力转成可验收交付。
---

# 机器人场站验收 SAT 与试点准入｜专题

## 问题

机器人项目从实验室走到客户现场，究竟应该如何设计 `SAT (Site Acceptance Test)`、试点准入和稳定运行期，避免“安装即验收”的假交付。

## 一句话判断

真正的机器人交付，不是设备进场，而是 `FAT 通过 + SAT 通过 + 稳定运行期通过 + 版本治理清楚`。  
如果没有 SAT 和试点准入，绝大多数项目最后都会卡在“技术看起来能跑，但客户不愿签收”。

## FAT、SAT、稳定期分别解决什么

| 阶段 | 目标 | 典型验证内容 |
| --- | --- | --- |
| FAT | 在出厂/实验室证明系统基本可工作 | 单任务、功能、安全联锁、接口连通 |
| SAT | 在真实站点证明系统接得上环境 | 网络、路径、门禁、电梯、WMS/MES、地面、工装、人流 |
| 稳定运行期 | 在真实运营节奏中证明能持续跑 | 连续运行、故障恢复、班次表现、工单和服务响应 |

## 为什么很多项目死在 SAT

- 实验室地图和现场地图不一样
- 光照、反光、地面、坡度、噪声差异巨大
- 客户 IT、权限、门禁、电梯没打通
- 操作员培训不到位
- 供应商只准备了 demo route，没有准备异常场景
- 付款条件没有把稳定期写进合同

## 一个像样的 SAT 至少要测什么

### 1. 现场环境接入

- 网络
- 权限
- API / WMS / MES / 门禁 / 电梯
- 地图和安全区

### 2. 任务跑通

- 关键任务是否能端到端完成
- 与真实班次和真实节拍是否兼容

### 3. 安全复验

- e-stop
- protective stop
- 共享区域减速
- 人员和设备协同边界

### 4. 异常恢复

- 卡住后能否恢复
- 失联后能否回退
- 远程支持是否有效

### 5. 证据留存

- 版本号
- 日志
- 视频/回放
- 验收脚本
- 故障和处置记录

## 试点准入不该只看技术，还要看组织条件

| 准入项 | 为什么关键 |
| --- | --- |
| 现场 owner 是否明确 | 没 owner 就没人推动整改 |
| IT / 安全边界是否打通 | 没有远程诊断和回滚，试点很难跑 |
| 操作员是否受训 | 很多失败来自流程和协作而不是算法 |
| 维护窗口是否预留 | 没有维护窗口，现场不愿配合升级 |
| KPI 是否统一 | OEM、SI、客户各说各话会拖死项目 |

## 我建议的 SAT KPI

- 关键任务首次成功率
- 关键任务最终完成率
- 每班次 intervention 次数
- 每 100 robot-hours 故障数
- MTTR
- 安全事件数
- 连续稳定运行小时数

这些指标最好在合同前就写入。

## 试点准入最容易漏掉的三个闸门

### 1. 变更管理闸门

- 现场改参数、改地图、改任务逻辑必须留痕。

### 2. 回退闸门

- 验收期内一旦出现 regression，必须能快速回到上个稳定版本。

### 3. 退出机制

- 如果达不到 KPI，谁负责整改、谁承担额外成本、何时终止试点，要预先写明。

## 对长城尤其重要的地方

- 长城内部试点不能用“老板觉得不错”作为通过标准，必须用统一 SAT 表单。
- 对外合作也不能让每家供应商自定义验收语言。
- 更务实的做法是分成三张表：
  - `站点准入表`
  - `SAT 验收表`
  - `稳定运行期评分表`

## 为什么 SAT 应该和评测体系连起来

- `offline eval` 决定谁能进站
- `online eval` 决定谁能扩量
- `safety gating` 决定出问题时怎么止损
- `SAT` 决定客户是否签收、是否复购

如果这几层没有统一 scorecard，项目会在采购、研发、现场服务之间来回扯皮。

## 相关页面

- [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人离线评测 Offline Eval｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人在线评测、Canary 与 Rollback｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人安全闸门 Safety Gating｜专题]]
- [[20_Research/21_Theses/机器人采购、渠道、系统集成与招投标｜专题]]
- [[20_Research/21_Theses/机器人 Buyer、预算方与验收链｜专题]]
- [[20_Research/21_Theses/机器人 deployment 可靠性：MTBF、MTTR、备件与售后｜专题]]

## 主要来源

- [Standard Test Methods for Response Robots | NIST](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots)
- [NIST Robotics Test Facility](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots/nists-robotics-test)
- [ASTM E3310/E3310M-22 Remote Operator Proficiency](https://www.astm.org/e3310_e3310m-22.html)
- [Deploy software packages to machines (OTA) | Viam](https://docs.viam.com/manage/software/deploy-software/)

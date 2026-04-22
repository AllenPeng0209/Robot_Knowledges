---
type: scenario
status: active
domain: robotics
sector_focus: [mobile-manipulation, humanoid, automotive]
buyer: [advanced-manufacturing, innovation, manufacturing-engineering]
robot_form: [mobile-manipulator, humanoid]
maturity: frontier
importance: very-high
tags: [scenario, robotics, automotive, humanoid, mobile-manipulation]
updated: 2026-04-16
summary: 移动操作与人形机器人在车厂最现实的切入点不是复杂总装，而是夹具上料、kitting、线边取放、部件配送、质检辅助和现有人类工位上的低改造操作。
---

# 移动操作与人形机器人 Automotive Mobile Manipulation｜场景

## 场景定义

这里指 `AMR+机械臂` 和 `humanoid` 进入汽车工厂，在原本按人设计的工位上完成跨工位移动、取放、配送、上料和轻操作任务。

## 一句话判断

车厂里的人形机器人不是先去抢焊接喷涂，而是先去抢 `最后一米取放 + 夹具上料 + kitting + 轻质检 + 简单工艺动作`。

## 当前最现实的任务

- 从 bin / shelf 取件
- 把板件或小件放到 fixture
- kitted totes delivery 后的最后一米取放
- emblem / label / 简单附着
- fluid filling / adhesive application 的局部动作
- 线边扫码、拍照、质量辅助确认
- 轻型 screw-bolt tightening

## 为什么车厂愿意试

- 现有工位是按人设计的，不想大改产线。
- 很多长尾工位太碎，不值得上完整专机。
- 车厂有足够多的重复动作和数据闭环可做训练。
- 这类机器人可以跨多个工位复用，理论上比专机更 flexible。

## 当前公开案例

| 公司/车厂 | 任务 | 说明 |
| --- | --- | --- |
| Figure x BMW | sheet-metal parts 取放到 welding fixture | 目前最清晰的 body shop humanoid 样本 |
| Apptronik x Mercedes-Benz | assembly kit delivery、components handling、low-skill repetitive work | 从制造物流与辅助任务切入 |
| UBTECH x NIO/BYD/吉利/东风柳汽/一汽大众等 | quality inspection、fluid filling、emblem application、parcel-tote handling | 中国车厂多站点实训网络 |
| Toyota Auto Body x LexxPluss | mobile manipulator 路线 | 更接近务实的 AMR+arm 方案 |

## 与其他机器人层的关系

- 它接在 `厂内物流机器人` 之后，补齐最后一米。
- 它不会替代固定工业臂的高节拍工位。
- 它与 cobot 竞争轻操作任务，但胜在可移动和更适合现有人工工位。

## 当前主要门槛

- success rate 和 intervention rate 仍不稳定。
- 需要更强的现场校准、恢复策略和 teleop backstop。
- 周期时间常常还比人工和专机差。
- 采购语言还没有 AMR/工业臂成熟。

## 对长城的意义

- 这层最适合做 `pilot + data flywheel`，不适合一开始当主线产能设备。
- 真正的价值在于通过汽车工厂建立 episode、异常恢复和 multi-station deployment 能力。
- 长城如果要做这层，应该优先选 `line-side pick-place、kitting handoff、quality assist` 这种可接管、可量化、可复用任务。

## 相关页面

- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/汽车制造机器人应用 Automotive Manufacturing Robotics｜场景]]
- [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]]
- [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]]
- [[20_Research/21_Theses/车厂内机器人全景与分层图谱｜专题]]
- [[20_Research/21_Theses/车厂机器人应用案例地图｜专题]]

## 主要来源

- [Figure: Production at BMW](https://www.figure.ai/news/production-at-bmw)
- [BMW Group: Successful test of humanoid robots at Plant Spartanburg](https://www.press.bmwgroup.com/usa/article/detail/T0444268EN_US/successful-test-of-humanoid-robots-at-bmw-group-plant-spartanburg)
- [Apptronik and Mercedes-Benz commercial agreement](https://apptronik.com/news-collection/apptronik-and-mercedes-benz-enter-commercial-agreement)
- [UBTECH Humanoid Industrial Application Solutions](https://www.ubtrobot.com/en/Humanoid/solutions/)
- [LexxPluss Product Portfolio](https://lexxpluss.com/wp-content/uploads/dlm_uploads/2024/05/LexxPluss_Product-Portfolio_2024.pdf)

---
type: scenario
status: active
domain: robotics
sector_focus: [amr, agv, autonomous-forklift, automotive-logistics]
buyer: [intralogistics, plant-ops, smart-factory, manufacturing]
robot_form: [amr, agv, autonomous-forklift, tugger]
maturity: high
importance: very-high
tags: [scenario, robotics, automotive, amr, agv]
updated: 2026-04-16
summary: 厂内物流机器人是车厂里当前最成熟、最容易规模化复制的新一层机器人，重点覆盖 full rack delivery、SPS、空箱回收、sequencing transfer、自动叉取和线边补料。
---

# 厂内物流机器人 Automotive Intralogistics Robots｜场景

## 场景定义

这里包括车厂里的 AMR、AGV、自动叉车、牵引车和混合调度系统。它们负责把物料从 supermarket、仓储、缓存区和工位之间稳定地搬起来。

## 一句话判断

如果问今天车厂里哪一层“新机器人”最容易规模化复制，答案不是 humanoid，而是 `厂内物流机器人`。

## 典型任务

- full rack delivery
- empty rack return
- sequencing transfer
- SPS / kitting transport
- line-side replenishment
- pallet / tote transfer
- milk run
- 工位间 buffer 搬运

## 为什么这层最先放量

- 任务边界清晰，成功率和节拍容易量化。
- 与 MES、LES、WMS、PDA 和物料呼叫系统容易打通。
- 即便失败，也相对容易人工接管，不像主线核心装配会直接停线。
- 多数车厂本来就有物流改善预算和智能工厂项目预算。

## 主要子类

| 子类 | 典型任务 | 备注 |
| --- | --- | --- |
| AMR | tote/rack 配送、线边补给 | 最常见 |
| AGV | 固定路线料车与 sequencing | 老工厂仍大量存在 |
| 自动叉车 | pallet、重料架搬运 | 对工位接口要求高 |
| Tugger | 多车编组牵引 | 适合固定物流回路 |

## 当前产业信号

- 奇瑞已经在总装和焊装/总装场景部署大规模 AMR。
- BMW 与 OMRON 这类案例说明，车厂会为特定工艺定制移动底盘，而不是只买通用车。
- 这层未来的竞争重点不只在车体，而在调度、接口、站点复制和异常恢复。

## 对 humanoid / mobile manipulation 的关系

- AMR/AGV 先解决“把料运到线边”。
- mobile manipulator / humanoid 再补“从线边拿件、扫码、放到工位”的最后一米。
- 这两层不是替代关系，而是典型前后栈关系。

## 对长城的意义

- 这是最适合先做内部 ROI 样板的车厂机器人层。
- 长城即便长期想做 humanoid，也应该先把 `factory intralogistics control plane` 搞明白。
- 真正的难点不是导航，而是 `LES/MES/WMS 接口 + 节拍响应 + 空满箱流转 + 人工接管 SOP`。

## 相关页面

- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/汽车制造机器人应用 Automotive Manufacturing Robotics｜场景]]
- [[10_Wiki/13_Sectors/移动机器人 AMR AGV｜赛道]]
- [[20_Research/21_Theses/车厂内机器人全景与分层图谱｜专题]]
- [[20_Research/21_Theses/车厂机器人应用案例地图｜专题]]

## 主要来源

- [ForwardX: Chery deploys 98 AMRs in Kaifeng Factory’s Final Assembly Workshop](https://www.forwardx.com/chery-deploys-98-forwardx-amrs-in-kaifeng-factorys-final-assembly-workshop/)
- [ForwardX: Chery Dalian 435 AMRs](https://www.forwardx.com/case/auto-final-assembly-chery-dalian-435-amrs/)
- [BMW and OMRON Case Study](https://robotics.omron.com/wp-content/uploads/2025/08/BMW-and-OMRON-Case-Study-LD-AMR_ES.pdf)
- [Toyota UK parts delivery robot](https://mag.toyota.co.uk/tmuks-25-objects-20-parts-delivery-robot/)

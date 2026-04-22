---
type: concept
subtype: software
status: active
name_cn: Open-RMF Fleet Adapter
name_en: Open-RMF Fleet Adapter
aliases: [OpenRMF Fleet Adapter, RMF adapter]
tags: [concept, robotics, software, openrmf, fleet-adapter, orchestration]
importance: medium
updated: 2026-04-14
summary: Open-RMF fleet adapter 是把具体机器人车队接入设施级编排系统的关键开发层，重点不在单机控制，而在任务队列、资源调度和楼宇接口协同。
---

# Open-RMF Fleet Adapter｜软件

## 定义

Open-RMF fleet adapter 指的是把具体机器人 fleet 接入 Open-RMF 编排体系的开发层。它的目标不是替代车队本身的导航或控制，而是把 fleet 暴露成可调度、可协调、可和楼宇系统对接的资源。

## 为什么重要

- 多机器人系统真正难的，不是每台机器人会走，而是 `一起走时不打架、能等电梯、能过门禁、能排队充电`。
- OpenRMF 官方把 task queuing、conflict-free resource scheduling、fleet adapter utilities 直接放在 overview 里。
- 这说明它更像设施级 orchestration SDK，而不是单机 autonomy stack。

## 它最强的地方

### 1. fleet abstraction

- fleet adapter 的本质，是把不同 OEM 的机器人转成统一调度接口。
- 对医院、园区、仓储和楼宇场景，这层非常关键。

### 2. 设施接口协同

- OpenRMF 官方文档直接把 robot fleet integration、door integration 列成一级入口。
- 这说明它从一开始就把机器人放在 `building workflow` 而不是单机世界里理解。

### 3. centralized scheduling

- OpenRMF 核心 packages 的职责就是任务排队和无冲突资源调度。
- 这比单车路径规划更接近真实 deployment 的难点。

## 最适合什么

- 医院物流
- 商业楼宇配送
- 园区多机器人协同
- 需要电梯 / 门禁 / 楼层切换的设施级场景

## 主要边界

- 它不替代每家 fleet 的本地导航与控制。
- 它也不是完整的 ops SaaS 平台。
- 更不是低延迟 safety runtime。

它最准确的定位是 `facility orchestration integration layer`。

## 对长城的意义

- 如果长城后续不只做单机，而是做园区/工厂/楼宇多机器人协同，fleet adapter 思维必须提前建立。
- 最该标准化的是：
  - fleet capability contract
  - mission API
  - elevator / door / charging adapter contract
  - failure / exception handoff
- 这层标准化越早，未来越不容易被单一 OEM 锁死。

## 相关页面

- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/机器人开发工具与 SDK｜专题]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/多机器人与设施级编排 Multi-Robot Orchestration｜系统]]
- [[10_Wiki/17_Systems/06_Facility_Interfaces/README]]
- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/Nav2｜软件]]
- [[10_Wiki/16_Software/06_Developer_Tools_SDKs/BehaviorTree.CPP｜软件]]

## 主要来源

- [OpenRMF](https://openrmf.readthedocs.io/en/latest/)

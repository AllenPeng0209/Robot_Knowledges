---
type: company
status: active
name_cn: Viam
name_en: Viam
category: robotics-platform
country: US
sector_focus: [robotics-platform, fleet-management, ota, developer-platform, hardware-abstraction]
listed: false
tickers: []
aliases: [Viam platform, Viam fleet, Viam registry]
tags: [company, robotics, platform, fleet-management, ota]
importance: medium
updated: 2026-04-11
summary: Viam 不是纯粹的 robot ops 公司，而是更广义的 robotics engineering platform；它的重要性在于把开发、部署、fleet management、OTA 和硬件抽象放到同一平台里。
---

# Viam｜公司

## 一句话判断

- Viam 更像 `robotics engineering platform`，不是纯 RobOps 平台。
- 它的核心价值在于：让机器人像软件一样开发、部署、升级和管理。

## 公司定位

- Viam 官方强调 `build, deploy, and manage robotics applications` 的全生命周期。
- 相比 [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]]、[[10_Wiki/12_Players/02_Software_Runtime_RobotOps/InOrbit｜公司]] 这类 RobOps 公司，Viam 更偏 `developer platform + hardware abstraction + cloud-managed lifecycle`。
- 它对 robot ops 的价值，更多来自 `fleet management + OTA + remote access + canary rollbacks`。

## 为什么重要

- 很多机器人公司真正的痛点不是监控，而是 `原型代码和量产代码完全不是一套`。
- Viam 的路线试图解决这个问题：从 prototype 到 fleet，不要重写栈。
- 对长城这类未来可能自建部分平台能力的团队，Viam 更像 architecture benchmark。

## 产品与能力

### 1. 硬件抽象与 SDK

- 多语言 SDK。
- Hardware 抽象为统一 API。
- Registry 提供 drivers 和 ML models。

### 2. Fleet management

- 云端管理机器群。
- 提供 monitoring、access control、collaboration 和 cloud API。

### 3. OTA 与安全版本治理

- 官方主站明确写到 `OTA updates for software and ML models`。
- 支持 `canary testing and rollbacks`，这是很关键的软件定义设备能力。

### 4. 远程接入与控制

- 不依赖传统 VPN 的 remote access。
- 更适合做远程开发、现场诊断和多站点软件迭代。

## 商业化与部署证据

- Viam 官方主站强调其平台可从 `first prototype` 扩展到 `global fleet`。
- 官方案例 `RoboDeck` 公开说明其使用 Viam 做 `cloud observability、fleet management` 和跨地点访问控制。
- 官方 Robotics 行业页明确把 `reduce R&D costs、integrate AI fast、scale safely` 作为其核心价值主张。

## 对长城 / 车厂的启发

- Viam 不一定是长城最该直接采购的平台，但它非常值得拿来 benchmark 两件事：
  - `开发平台与运维平台是否要从 day 1 就统一`
  - `OTA / model rollout / rollback` 是否要被视为一等产品能力
- 如果长城以后既要自己写部分控制逻辑，又要管理多种设备和边缘软件，Viam 的架构思路很有参考价值。

## 关键风险与待验证

- 平台边界很宽，是否会在真正的大规模 RobOps 场景里输给更专用的平台。
- 在高安全、强合规工业场景下，私有化和企业治理能力是否足够强。
- 对只想要 RobOps 的客户，Viam 是否显得过重。

## 相关页面

- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人 Robot Ops 与 Observability 玩家调查｜专题]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/InOrbit｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Foxglove｜公司]]

## 主要来源

- [Viam homepage](https://www.viam.com/)
- [About Viam](https://www.viam.com/about)
- [Viam platform overview](https://www.viam.com/product/platform-overview)
- [Viam fleet](https://www.viam.com/product/fleet)
- [Viam robotics industry page](https://www.viam.com/industries/robotics)
- [RoboDeck customer story](https://www.viam.com/customers/robodeck-automated-deck-maintenance)

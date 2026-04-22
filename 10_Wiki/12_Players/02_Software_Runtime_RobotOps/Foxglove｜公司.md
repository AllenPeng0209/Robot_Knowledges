---
type: company
status: active
name_cn: Foxglove
name_en: Foxglove
category: robot-observability-platform
country: US
sector_focus: [robotics-observability, multimodal-data, developer-tooling, mcap, data-management]
listed: false
tickers: []
aliases: [Foxglove Studio, Foxglove Agent, MCAP, Foxglove SDK]
tags: [company, robotics, observability, developer-tools, mcap]
importance: high
updated: 2026-04-11
summary: Foxglove 是机器人 observability 赛道里最强的 developer-first 平台样本之一，核心价值不是调度和 teleop，而是把 multimodal robotics data 的记录、索引、回放、可视化和协作分析做成统一工作台。
---

# Foxglove｜公司

## 一句话判断

- Foxglove 是 `robotics observability / multimodal data` 赛道的核心 benchmark，不是 robot ops 指挥平台，也不是本体厂。
- 它真正卖的是 `看清楚机器人在想什么、看到什么、做了什么` 的能力，而不是 mission dispatch。

## 公司定位

- Foxglove 官方把自己定义为 `the observability stack for Physical AI`。
- 它的核心问题意识很明确：机器人团队不是缺一个 dashboard，而是缺一套能统一处理 `images、video、point clouds、time series、logs、bags、schemas` 的数据工作台。
- 与 [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]]、[[10_Wiki/12_Players/02_Software_Runtime_RobotOps/InOrbit｜公司]] 相比，Foxglove 更偏 `工程开发、调试、数据回放、incident analysis`，而不是现场调度和运营编排。

## 为什么重要

- 机器人进入真实部署后，最先崩的往往不是模型，而是 `你根本不知道现场发生了什么`。
- Foxglove 的意义在于把 `数据可见性` 前置为产品能力，而不是工程师临时拼脚本。
- 这类平台会直接影响 `debug speed、customer support、field triage、incident review、training data retrieval`。

## 产品与能力

### 1. 可视化与回放

- 统一查看 `3D、camera、plots、logs、raw messages`。
- 支持时间同步回放和共享 layout。
- 适合研发、现场支持和客户成功团队用同一份事实排障。

### 2. 数据记录与管理

- `Foxglove Agent` 运行在机器人侧，处理边缘数据导入与上传。
- `Foxglove SDK` 统一 live visualization、logging 和 remote monitoring 接入。
- `MCAP` 是 Foxglove 生态的重要底层格式，强调 long-term compatibility 和 multimodal durability。

### 3. 协作与项目管理

- `Projects`、shared layouts、annotations、data provenance 能把 incident review 做成团队协作流程。
- `Edge Sites` 和本地存储前置能力，适合弱网、现场带宽差和需要局部留存数据的部署环境。

## 商业化与部署证据

### 平台信号

- Foxglove 官方写明其平台已被 `thousands of robotics engineers` 使用，并服务 `hundreds of robotics companies`。
- 这说明它已经越过单一 ROS 工具阶段，进入了更广的 robotics developer platform 阶段。

### 客户与案例

- `COCO` 官方案例写明，Foxglove 帮助其把 incident resolution 从小时级压到秒级，并减少开发工具数量。
- `Chef Robotics` 官方案例写明，其使用 Foxglove 后调试时间从小时降到分钟，development cycles 最高缩短 `40%`。
- `Simbe` 官方案例写明，其替代了多种内部工具，并让 field event 调查和回放协作更顺畅。
- `Polymath Robotics`、`Reframe Systems`、`Tangram Vision` 等案例都强调同一件事：Foxglove 的价值在 `更快定位问题 + 更强客户可解释性`。

### 安全与企业化

- Foxglove 2022 年宣布通过 `SOC 2 Type II`。
- 对工业和车厂客户，这一点很关键，因为 observability 平台本质上会接触大量现场和产品数据。

## 对长城 / 车厂的启发

- 长城如果要建 robot ops，不应该只想“怎么管机器人”，还要先解决“怎么把机器人现场数据看清楚”。
- Foxglove 最适合做：
  - `研发调试工作台`
  - `现场 incident replay`
  - `供应商与内部团队共享排障界面`
  - `多模态数据回放和标签化分析`
- 它不适合作为长城唯一的 RobOps 平台，但非常适合作为 `observability layer` 基础设施。

## 关键风险与待验证

- Foxglove 能否从 developer tool 持续扩展到 enterprise-wide data platform，而不损失产品聚焦。
- 它在 mission dispatch、teleop、customer success workflow 这些更偏运营的环节上，会不会被更强的 RobOps 平台压制。
- 对长城这类客户，数据留存、权限、边缘部署和私有化要求是否都能满足。

## 相关页面

- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/11_Maps/机器人软件栈总纲｜地图]]
- [[20_Research/21_Theses/01_Software_Ecosystem/机器人 Robot Ops 与 Observability 玩家调查｜专题]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Formant｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/InOrbit｜公司]]
- [[10_Wiki/12_Players/02_Software_Runtime_RobotOps/Viam｜公司]]

## 主要来源

- [Foxglove homepage](https://foxglove.dev/homepage)
- [Why robotics companies choose Foxglove](https://foxglove.dev/why-foxglove.html)
- [About Foxglove](https://foxglove.dev/about)
- [Foxglove 2.0: Unifying Robotics Observability](https://foxglove.dev/blog/foxglove-2-0-unifying-robotics-observability.html)
- [Announcing the Foxglove SDK](https://foxglove.dev/blog/announcing-the-foxglove-sdk)
- [MCAP and the Foxglove SDK](https://foxglove.dev/blog/mcap-and-the-foxglove-sdk-record-once-read-forever)
- [COCO customer story](https://foxglove.dev/customer-stories/coco)
- [Chef Robotics customer story](https://foxglove.dev/customer-stories/chef-robotics.html)
- [Simbe customer story](https://foxglove.dev/customer-stories/simbe)
- [Foxglove Receives SOC 2 Certification](https://foxglove.dev/blog/foxglove-receives-soc2-certification)

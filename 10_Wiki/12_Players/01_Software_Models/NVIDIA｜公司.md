---
type: company
status: active
name_cn: NVIDIA
name_en: NVIDIA
category: infrastructure
country: US
sector_focus: [robotics infrastructure, simulation, edge ai]
listed: true
tickers: [NVDA]
aliases: [英伟达, NVIDIA Corporation]
tags: [company, robotics, infrastructure, nvidia]
importance: high
updated: 2026-04-09
summary: NVIDIA 在机器人里最重要的不是做本体，而是把训练、仿真、推理和开发者生态做成底层基础设施。
---

# NVIDIA｜公司

## 公司定位

- NVIDIA 在机器人链条里的角色更像“卖铲子的人”，而不是最终的机器人品牌商。
- 它把算力、仿真、训练框架、边缘计算和开发工具打成一个平台层。

## 为什么重要

- 当机器人生态还高度分散时，基础设施层往往比单一本体更容易受益。
- 如果越来越多公司用相似的训练、仿真和部署工具链，NVIDIA 在机器人里复制 AI 基础设施优势的概率就会提高。

## 核心产品与路线

- 训练侧：DGX 与 GPU 集群。
- 仿真侧：Omniverse、Isaac Sim、Isaac Lab。
- 部署侧：Isaac ROS、Jetson、Jetson Thor。
- 模型侧：Project GR00T 等机器人基础模型与参考工作流。

## 能力拆解

- 算力：训练与推理硬件几乎是行业默认选项之一。
- 软件：Isaac 系列让开发者从仿真、数据生成到部署形成相对统一的工作流。
- 生态：开发者、研究机构和机器人公司都更容易围绕它构建兼容方案。
- 参考架构：它不一定交付机器人，但能定义很多公司的开发基线。

## 优势

- 横向覆盖广，能同时服务多条机器人路线而不是押单一玩家。
- 机器人公司越多、迭代越快，对其算力和仿真栈的依赖通常越深。
- 一旦工具链形成事实标准，迁移成本会越来越高。

## 短板

- 它不直接拥有现场部署、售后和最终单位经济性的闭环。
- 仿真与基础模型再强，也替代不了真实场景中的集成、维护与安全责任。
- 如果开源工具链或客户自研比例上升，平台层的锁定力会被削弱。

## 关键观察

- NVIDIA 的上限不主要来自“哪台机器人卖得最好”，而来自“多少家公司都得用它来训练和部署”。
- 所以它是 [[20_Research/21_Theses/大厂入局机器人逻辑｜专题]] 里最强的基础设施样本，而不是本体样本。
- 它也强化了 [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]] 的一个判断：部署难不只卡在模型，还卡在仿真、数据生成和工程工具链。

## 待验证问题

- Isaac/Omniverse/GR00T 是否会真正成为主流机器人开发基线，而不是营销层标准答案。
- Jetson Thor 等边缘计算路线，能否在真实机器人部署里形成广泛采用。
- 平台层价值最终会体现在软件订阅、硬件出货，还是生态控制力。

## 相关页面

- [[10_Wiki/11_Maps/机器人软件栈总纲｜地图]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]
- [[20_Research/21_Theses/大厂入局机器人逻辑｜专题]]
- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]

## 主要来源

- [NVIDIA Project GR00T and Isaac Robotics Platform, March 18, 2024](https://nvidianews.nvidia.com/news/foundation-model-isaac-robotics-platform)
- [NVIDIA CES 2025 Highlights Deck](https://images.nvidia.com/aem-dam/en-zz/Solutions/events/ces/CES_2025_Highlights_Deck.pdf)

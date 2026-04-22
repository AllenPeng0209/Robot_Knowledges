# 16_Software Folder Guide

## 当前子目录

- `01_Foundation_Models`
  - 放具身大模型、foundation policy、VLA、world model、训练与推理总栈
- `02_Learning_Methods`
  - 放模仿学习、RL、DAgger、diffusion policy、online adaptation 这类学习方法
- `03_Data_Training`
  - 放数据格式、数据质量、失败/恢复、数据飞轮等训练数据工程主题
- `04_Frameworks_Simulation`
  - 放训练框架、仿真平台、synthetic data、sim content pipeline
- `05_Runtime_Control`
  - 放 ROS 2、teleoperation、shared autonomy、motion planning、whole-body control 这类执行与运行时主题
- `06_Developer_Tools_SDKs`
  - 放 MoveIt、BehaviorTree.CPP、Nav2、Isaac ROS、Open-RMF adapter 这类开发工具和 SDK
- `07_Eval_Benchmarks`
  - 放稳定的 benchmark、公开 test method 和 eval suite

## 放置原则

- 如果主题更偏 `方法 / 框架 / 软件工具`，优先放 `16_Software`
- 如果主题更偏 `跨模块系统架构 / 工业集成 / 设施编排 / 网络安全 / runtime architecture`，优先放 `17_Systems`
- 如果主题更偏 `时效性判断 / 商业判断 / 采购判断 / 争议判断`，优先放 `20_Research`

## 维护规则

- 新增软件页时，优先先判断它属于哪条 software supply chain：
  - `模型`
  - `学习`
  - `数据`
  - `框架仿真`
  - `运行控制`
  - `开发工具`
  - `benchmark`
- 不要把系统页硬塞回 `16_Software`
- 新增 durable page 后，记得同步更新：
  - `[[10_Wiki/11_Maps/机器人软件栈总纲｜地图]]`
  - `[[00_System/Index]]`
  - `[[00_System/Log]]`

# Log

- [2026-04-17] wiki-llm-v2-rules-update | 按 Rohit 的 LLM Wiki v2 思路升级 Schema、lint checklist，并新增规则更新说明
- [2026-04-17] schema-single-file-simplification | 将 Schema 收敛为单文件版，保留 Karpathy 主骨架并合并必要增强规则

- [2026-04-16] automotive-robot-stack-deepening | 继续细拆车厂内部机器人 stack，新增固定工作站、cobot、厂内物流、mobile manipulation/humanoid、inspection safety 五层

## [2026-04-09] init | 创建机器人产业认知操作系统实施计划

- 初始化实施计划
- 明确目录骨架、模板体系、地图页与首批核心知识页的启动范围
- 确立系统页、知识页与运营页并行初始化的实施顺序

## [2026-04-09] scaffold | 创建目录骨架与系统文件

- 创建 `00_System`、`10_Wiki`、`20_Research`、`30_Operations`、`40_Outputs` 等主目录骨架
- 新建 `MOC_Robotics`、`Schema`、`Index`、`Log` 等系统页
- 补齐 Company、Concept、Map、Thesis、Ingest Record 模板文件

## [2026-04-09] pages | 初始化地图页、赛道页与核心知识页

- 创建机器人产业全景图、产业链总图、玩家地图、硬件总纲、软件栈总纲等地图页
- 创建具身智能、人形机器人、仓储机器人、移动操作、工业机器人、服务机器人等赛道页
- 初始化玩家、价值链、硬件、软件、系统与研究专题的首批核心知识页

## [2026-04-09] ops | 初始化 ingest、query、lint 操作页

- 创建 `Source_Ingests`、`Question_Pipeline`、`Output_Pipeline` 三个流程目录及其 `README`
- 创建 `Weekly/Wiki_Lint_Checklist.md` 作为知识库巡检清单

## [2026-04-09] cleanup | 补齐控制面导航并修正日志表述

- 在 `Index` 顶部补充 Schema、Log 与 operations 流程页的直达导航
- 在 `Log` 中补记质量修正，统一索引与时间线的事实性表述

## [2026-04-09] algorithm-data | 新增算法与数据引擎知识轴

- 创建 `机器人数据引擎` 与 `机器人数据生产公司地图` 两个地图页
- 创建 `遥操作`、`模仿学习` 两个方法页，并接入软件栈导航
- 创建 `宇树算法与数据栈` 公司专题，补齐宇树公开算法与数据闭环分析

## [2026-04-10] algorithm-data-deepening | 深化算法与数据生产知识轴

- 新增 `ACT`、`Diffusion Policy`、`Pi0 / Pi05`、`GR00T`、`World Model` 五个算法范式页
- 新增 `机器人数据格式`、`数据质量与 QA`、`失败轨迹与恢复轨迹`、`合成数据与数字孪生` 四个数据工程专题
- 新增 `AGIBOT`、`Noitom Robotics`、`Scale AI`、`DataMesh Robotics` 四个数据生产相关玩家页
- 更新数据引擎地图、数据生产公司地图、软件栈总纲、玩家地图与 Index 的交叉链接

## [2026-04-10] data-company-business | 整理机器人数据公司商业模式与机会

- 新增 `机器人数据公司商业模式与机会` 研究专题，拆解数据公司分层、商业模式、战略合作、机会点、风险与尽调指标
- 新增 `OBayData`、`Polyborg AI`、`Nexdata`、`Humanola`、`Sentientx`、`Bota Systems` 六个数据采集相关玩家页
- 更新 `机器人数据生产公司地图`，补充分层、商业模式入口和外部观察清单
- 更新 `机器人玩家地图` 与 `Index`，接入新增公司页和研究专题

## [2026-04-10] external-environment | 新增政策、合规、需求与供应链环境层

- 新增 `机器人外部环境总图`，把国家政策、地缘出口管制、标准合规、需求侧、资本市场和供应链纳入主知识架构
- 新增 `机器人国家政策与地缘环境`、`机器人标准安全合规与责任`、`机器人需求侧外部环境`、`机器人资本市场与供应链环境` 四个研究专题
- 新增 `机器人外部环境监控清单`，定义每周追踪政策、法规、融资、供应链、安全事故和部署案例的处理格式
- 更新 `MOC_Robotics`、`Index` 与 `机器人产业全景图`，接入外部环境导航层

## [2026-04-10] application-scenarios | 深化需求侧与前沿应用场景

- 新增 `机器人应用场景机会地图`，按需求强度、任务结构、部署难度和数据飞轮梳理具体场景
- 新增 `前沿机器人应用场景机会` 研究专题，形成第一梯队、第二梯队和长期场景判断
- 新增制造线边、仓储拣选、零售门店、医院物流、工业巡检、商业清洁、实验室自动化、餐饮后厨、农业精准作业、家庭通用助理、远程机器人劳动力 11 个场景页
- 更新 `Schema`、`MOC_Robotics`、`Index`、`机器人产业全景图`、`机器人外部环境总图` 和 `机器人需求侧外部环境`，接入场景层

## [2026-04-10] automotive-robotics | 深化车厂机器人案例与工种动作矩阵

- 新增 `汽车制造机器人应用` 场景页，拆解冲压、焊装、涂装、总装、电池、电驱、物流、质检、巡检和成品物流中的机器人机会
- 新增 `车厂机器人应用案例地图` 专题，汇总 BMW/Figure、BMW/Hexagon AEON、Mercedes/Apptronik、Hyundai/Boston Dynamics、Tesla Optimus、Toyota/LexxPluss、UBTECH 中国车厂、Chery/ForwardX、Magna/Sanctuary、Jabil/Apptronik 等公开案例
- 新增 `汽车工人工种与机器人替代动作矩阵` 专题，按物料、kitting、焊装上料、总装、线束、电池、电驱、质检、涂装返修、巡检、叉车/牵引、包装发运和返修拆解可替代动作
- 更新 `车厂入局机器人逻辑`、`制造业线边操作`、`机器人应用场景机会地图`、`机器人需求侧外部环境` 与 `Index`，接入车厂应用层

## [2026-04-10] gwm-robotics | 补充长城汽车入局机器人判断

- 新增 `长城汽车 GWM` 玩家页，记录长城汽车与宇树科技战略合作、具身智能底层技术、车+机器人场景和整车智造升级方向
- 新增 `越野车加机器狗` 场景页，拆解车辆作为机器人补能、通信、运输和任务中枢的潜在路线
- 新增 `判断车厂是否真正入局机器人` 专题，用 L0-L5 分层区分传统自动化、智能制造、合作试点、车+机器人产品化、自研本体和平台化输出
- 更新 `机器人玩家地图`、`机器人应用场景机会地图`、`车厂机器人应用案例地图`、`车厂入局机器人逻辑` 与 `Index`，接入长城汽车样本

## [2026-04-10] gwm-robotics-strategy | 建立长城汽车机器人负责人工作台

- 新增 `长城汽车机器人布局总图`，作为长城机器人战略、场景、能力、合作、数据和运营的总入口
- 新增 `长城汽车机器人布局战略`、`长城汽车机器人场景组合与优先级`、`长城汽车机器人能力建设清单`、`长城汽车机器人自研合作边界`、`长城汽车机器人数据闭环与试点KPI` 五个专题页
- 新增 `长城汽车机器人战略周报模板` 和 `长城汽车机器人90天行动清单` 两个运营页，用于周度情报同步和 90 天试点推进
- 更新 `长城汽车 GWM`、`MOC_Robotics`、`Index` 与 `机器人玩家地图`，接入长城汽车机器人负责人工作台

## [2026-04-10] gwm-ecosystem-partners | 深化生态伙伴与大模型合作战略

- 新增 `长城汽车机器人生态伙伴地图`，按本体、大模型/VLA、仿真数据、传感器载荷、云算力、场景客户和系统集成分层梳理伙伴生态
- 新增 `长城汽车机器人生态合作伙伴战略`，明确长城应作为 vehicle-robot platform orchestrator，而不是供应商渠道或 demo 集成方
- 新增 `长城汽车机器人大模型合作战略`，拆解 LLM/VLM/VLA/world model/safety supervisor/edge model 分层和大模型合作边界
- 新增 `长城汽车机器人合作伙伴评估与尽调` 与 `长城汽车机器人生态伙伴尽调模板`，定义评分表、尽调问题、合同条款和红线
- 更新 `长城汽车机器人布局总图`、`长城汽车 GWM`、`长城汽车机器人自研合作边界`、`MOC_Robotics` 与 `Index`，接入生态伙伴层

## [2026-04-10] daily-run | 手动执行机器人产业日报更新

- 新增 `2026-04-10 机器人产业日报`，汇总 Google Gemini Robotics、NVIDIA GR00T/Cosmos/LeRobot、Qwen3-VL/Qwen3-Omni、Physical Intelligence π0 和长城生态伙伴策略判断
- 更新 `长城汽车机器人生态伙伴地图`，新增伙伴短名单 v0.1，并把 NVIDIA 来源更新为 2026 physical AI 模型与 GR00T N1.6 官方发布
- 更新 `长城汽车机器人大模型合作战略`，补充 2026-04-10 更新判断、大模型 RFP 任务、NVIDIA 仿真基础设施和模型合作红线
- 更新 `长城汽车机器人生态合作伙伴战略`，补充当前生态优先动作

## [2026-04-10] daily-run-continued | 继续补充车厂案例、政策与玩家页

- 新增 `优必选 UBTECH` 与 `Apptronik` 玩家页，分别沉淀中国多车厂 humanoid 实训网络和海外 Apollo/Mercedes/Jabil 制造样本
- 更新 `车厂机器人应用案例地图`，补充 BMW Physical AI Center、Figure/BMW KPI、UBTECH 多车厂案例和 Apptronik manufacturing logistics 判断
- 更新 `长城汽车机器人布局战略`，提出轻量版 `GWM Physical AI Center` 组织建议
- 更新 `机器人国家政策与地缘环境`，补充《“人工智能+制造”专项行动实施意见》和全国人形机器人与具身智能标准化技术委员会成立信号
- 新增 `Daily 更新规则`，明确每日更新不是新闻剪贴，而是事实、判断、页面沉淀和 wikilink 校验流程

## [2026-04-10] upstream-supply-chain | 深化机器人零部件与 Tesla Optimus 供应链

- 新增 `机器人零部件与上游供应链地图`，按执行器、传动、电机、传感器、灵巧手、结构件、算力、电池和制造设备梳理上游供应链
- 新增 `特斯拉 Optimus 供应链深度调查`，按官方确认、公司能力确认、市场强线索和未证实传闻四级处理 Tesla 供应链信息
- 新增 `机器人关节模组`、`行星滚柱丝杠`、`无框力矩电机`、`力矩传感器` 四个硬件页
- 新增 `三花智控`、`拓普集团`、`绿的谐波`、`舍弗勒`、`五洲新春` 五个上游供应商页
- 更新 `特斯拉 Optimus`、`人形机器人 BOM 与成本结构`、`机器人硬件总纲`、`Daily`、`MOC` 和 `Index`，接入供应链层

## [2026-04-10] upstream-supply-chain-continued | 持续扩展关键零组件玩家

- 新增 `编码器与位置反馈`、`连接器与线束` 两个硬件页，补齐关节反馈和量产可靠性底座
- 新增北特科技、贝斯特、鼎智科技、步科股份、雷赛智能、汇川技术、THK、Ewellix、Rollvis、Faulhaber、Kollmorgen、Renishaw、Heidenhain、Tamagawa Seiki、TE Connectivity、Molex、Amphenol 等关键零组件玩家页

## [2026-04-11] scenarios-deepening | 深化全部应用场景页与落地门槛总表

- 新增 `机器人应用场景任务拆解与落地门槛` 专题，把 13 个主要场景放到同一张 deployment 表里，拆解首个可卖任务、预算方、KPI、扩张路径和最大门槛
- 系统性重写 `10_Wiki/18_Scenarios` 下 13 个场景页，统一补齐任务流、替代动作、买方与 ROI、市场规模与成熟度、标杆案例与产业判断
- 更新 `机器人应用场景机会地图`、`机器人应用场景市场规模与成熟度矩阵`、`2026-04-11 机器人产业日报`、`Index` 与 `Log`，把场景深挖入口接回主导航
- 更新 `机器人零部件与上游供应链地图`，把丝杠/线性传动、电机/驱动、减速器/齿轮、力觉/位置反馈、连接器/线束按已建页接入
- 更新 `机器人硬件总纲`、`机器人玩家地图`、`Index`、`特斯拉 Optimus 供应链深度调查`、`Daily` 和相关硬件页

## [2026-04-11] china-startup-supply-chain | 深化国内头部机器人初创供应链

- 新增 `国内头部机器人初创供应链调查`，把智元、星海图、宇树、优必选按量产整机编排型、开发者平台型、成本扩散型和场景网络型四类拆解
- 新增 `星海图 Galaxea AI` 玩家页，沉淀 R1 / R1 Pro / R1 Lite、EDP、遥操作和端到端具身模型路线
- 重写 `智元机器人 AGIBOT` 玩家页，补充三大生产基地、5000 台量产节点、G2 汽车零部件场景和供应链伙伴证据矩阵
- 新增 `蓝思科技`、`宁波华翔`、`富临精工` 三个伙伴页，补齐精密制造平台、汽车 Tier 1 总装协同和机器人电关节模组层
- 更新 `机器人玩家地图`、`机器人零部件与上游供应链地图`、`机器人资本市场与供应链环境`、`Index` 和 `Daily`，接入国内头部初创供应链主线

## [2026-04-11] china-startup-supply-chain-continued | 继续深挖国内头部初创第二梯队

- 新增 `银河通用 Galbot`、`星动纪元 RobotEra`、`乐聚机器人 Leju Robotics`、`傅利叶 Fourier` 四个本体/平台样本页，补齐场景 JV、高性能全栈、训练中心协同和核心部件自研四种关键变体
- 新增 `天奇股份`、`东方精工` 两个制造/集成伙伴页，补齐汽车装备集成商与通用制造部署平台两类隐藏关键角色
- 更新 `国内头部机器人初创供应链调查`，把研究框架从四大主型扩展为“四大主型 + 四个关键变体”
- 更新 `机器人玩家地图`、`机器人零部件与上游供应链地图`、`Index` 和 `2026-04-11 机器人产业日报`，接入第二梯队及其制造伙伴网络

## [2026-04-11] manufacturing-collab-layer | 深化制造协同层与精密结构件伙伴

- 新增 `均普智能`、`均胜电子`、`领益智造`、`长盈精密` 四个公司页，分别覆盖工业场景集成、机器人 Tier1、硬件总成服务和超精密零部件四类制造协同角色
- 新增 `机器人制造协同与精密结构件伙伴调查` 专题，单独抽出机器人产业最容易被低估的制造协同层
- 更新 `机器人玩家地图`、`机器人零部件与上游供应链地图`、`长城汽车机器人生态伙伴地图`、`长城汽车机器人合作伙伴评估与尽调`、`Index` 与 `Daily`，把制造协同层接回长城工作台

## [2026-04-11] scenario-market-maturity | 深化应用场景、机器人种类、市场规模与成熟度矩阵

- 新增 `机器人应用场景市场规模与成熟度矩阵` 专题，把应用场景、机器人种类、市场规模 proxy 和成熟度放到统一框架中比较
- 更新 `机器人应用场景机会地图` 与 `前沿机器人应用场景机会`，补上“最大市场不等于最佳具身切入点”的判断
- 更新 `Index`、`2026-04-11 机器人产业日报` 与 `Log`，把场景市场/成熟度维度接回主知识库

## [2026-04-11] knowledge-gaps-filled | 补齐地理、商业化、系统运维与全球 benchmark 层

- 新增 `中国 / 美国 / 欧洲 / 日本韩国` 四个 geography operating system 页面，把国家层从政策总论升级为独立知识层
- 新增 `RaaS / TCO`、`Buyer / 预算方 / 验收链`、`采购 / 渠道 / SI / 招投标`、`MTBF / MTTR / 备件与售后` 四个 deployment economics 专题
- 新增 `机器人感知栈`、`机器人算力与芯片`、`robot ops`、`benchmark / eval / test lab` 四个系统与评测页，补齐 scale layer
- 新增 `Boston Dynamics`、`Agility Robotics`、`Sanctuary AI`、`ANYbotics`、`Diligent Robotics`、`Simbe`、`Amazon Robotics`、`Opentrons` 八个全球 benchmark 玩家页
- 更新 `Index`、`MOC_Robotics`、`机器人产业全景图`、`机器人外部环境总图`、`机器人玩家地图`、`机器人软件栈总纲`、`机器人硬件总纲`、`机器人系统架构总览` 和 `2026-04-11 机器人产业日报`，把新增骨架接回主导航

## [2026-04-11] geography-benchmark-wave-2 | 补齐第二层 geography 与全球 benchmark 玩家

- 新增 `东南亚 / 中东 / 德国 / 新加坡` 四个 geography 页面，把 geography 层从大国 operating system 延伸到 rollout belt、主权资本市场和高标准验证场
- 新增 `Dexterity`、`1X`、`Brain Corp`、`Swisslog`、`Exotec`、`Locus Robotics`、`Geekplus Geek+`、`NEURA Robotics` 八个全球 benchmark 玩家页，补齐 warehouse operator、autonomy platform、系统集成、consumer humanoid narrative 和德国工业叙事样本
- 更新 `Index`、`MOC_Robotics`、`机器人产业全景图`、`机器人外部环境总图`、`机器人玩家地图`、`仓储机器人`、`商业清洁与设施运营`、`医院物流与护理辅助`、`机器人 Buyer、预算方与验收链` 和 `2026-04-11 机器人产业日报`，把第二波样本接回导航和专题交叉引用

## [2026-04-11] geography-benchmark-wave-3 | 补齐单国 geography 与 warehouse/model benchmark

- 新增 `沙特 / 阿联酋 / 印度 / 拉丁美洲` 四个 geography 页面，把 geography 层进一步细化到主权资本市场、regional hub、近岸制造和成本敏感 adoption 市场
- 新增 `GreyOrange`、`Hai Robotics`、`Skild AI`、`Physical Intelligence` 四个玩家页，补齐仓储 control plane、ACR/ASRS 系统和 robot foundation policy 两条关键知识轴
- 更新 `Index`、`MOC_Robotics`、`机器人产业全景图`、`机器人外部环境总图`、`机器人玩家地图`、`仓储机器人`、`移动操作`、`仓储拣选与箱体处理`、`美国机器人产业 operating system`、`长城汽车机器人大模型合作战略`、`长城汽车机器人生态伙伴地图`、`长城汽车机器人生态合作伙伴战略`、`机器人数据公司商业模式与机会` 和 `2026-04-11 机器人产业日报`

## [2026-04-11] robot-ops-observability | 补齐 robot ops / observability 玩家层

- 新增 `Foxglove`、`Formant`、`InOrbit`、`Viam`、`Freedom Robotics` 五个玩家页，分别沉淀 multimodal observability、ops platform、enterprise orchestration、engineering platform 和 support-first tooling 五种路线
- 新增 `机器人 Robot Ops 与 Observability 玩家调查` 专题，把这条赛道从模糊工具集合拆成独立知识轴
- 更新 `Index`、`MOC_Robotics`、`机器人玩家地图`、`机器人软件栈总纲`、`机器人 fleet management、OTA、observability 与 robot ops`、`长城汽车机器人生态伙伴地图`、`机器人数据引擎`、`机器人数据生产公司地图`、`机器人数据公司商业模式与机会` 和 `2026-04-11 机器人产业日报`

## [2026-04-11] china-key-intel | 补齐中国关键情报、细分类玩家与平台层

- 新增 `中国机器人关键情报与细分类玩家` 专题，把中国主线压缩成政策、城市带、公共平台、成熟 deployment、制造协同和八层玩家网络的统一判断框架
- 新增 `中国机器人玩家细分类地图`，把中国玩家固定拆成公共平台、本体 OEM、模型系统、工业四足、成熟商服、制造协同、零部件平台和数据基础设施八层
- 新增 `北京人形机器人创新中心`、`逐际动力`、`魔法原子`、`智平方`、`云深处科技`、`普渡机器人`、`擎朗智能` 七个中国关键玩家页，补齐公共平台、模型系统、成熟 deployment 和工业四足层
- 更新 `中国机器人产业 operating system`、`Index`、`MOC_Robotics`、`机器人玩家地图`、`机器人产业全景图`、`机器人外部环境总图` 和 `2026-04-11 机器人产业日报`，把中国主线接回主导航与日报层

## [2026-04-11] china-industrial-platforms | 深挖中国成熟工业平台与五城项目库

- 新增 `中国五城机器人项目平台与场景库` 专题，把北京、上海、深圳、苏州、杭州五条城市带分别拆成项目抓手、平台抓手和场景抓手
- 新增 `中国机器人上市公司与成熟工业平台观察池` 专题，把上市工业机器人平台、协作机器人平台和成熟全球化样本单独抽成长期观察池
- 新增 `埃斯顿`、`埃夫特`、`新松机器人`、`越疆`、`节卡机器人`、`遨博智能` 六个公司页，补齐工业机器人平台、协作机器人平台和 cobot-to-embodied 过渡层
- 更新 `中国机器人关键情报与细分类玩家`、`中国机器人玩家细分类地图`、`中国机器人产业 operating system`、`Index`、`MOC_Robotics`、`机器人玩家地图`、`机器人产业全景图`、`机器人外部环境总图` 和 `2026-04-11 机器人产业日报`

## [2026-04-11] china-city-os-and-components | 深挖中国五城单城 OS 与上市零部件层

- 新增 `北京 / 上海 / 深圳 / 苏州 / 杭州 机器人 operating system` 五个单城页，把五城从总论拆成可单独使用的城市节点
- 新增 `中国机器人上市零部件与运动控制观察池` 专题，把运动控制、传动、汽车 Tier1 跨界执行器和传感/视觉四层单独抽出
- 更新 `中国机器人产业 operating system`、`中国五城机器人项目平台与场景库`、`中国机器人上市公司与成熟工业平台观察池`、`中国机器人关键情报与细分类玩家`、`中国机器人玩家细分类地图`、`Index`、`MOC_Robotics`、`机器人产业全景图`、`机器人外部环境总图` 和 `2026-04-11 机器人产业日报`

## [2026-04-14] algo-data-gaps-filled | 补齐算法与数据中间层骨架

- 新增 `DAgger`、`强化学习`、`Sim2Real 与 Domain Randomization`、`Fleet Learning 与 Online Adaptation`、`机器人数据飞轮` 五个算法/数据页
- 更新 `机器人数据引擎`、`机器人软件栈总纲`、`机器人数据公司商业模式与机会`、`长城汽车机器人数据闭环与试点KPI`、`Index`
- 新增 `2026-04-14 机器人产业日报`，把算法与数据层的关键结论、来源和更新页单独落到当天日报

## [2026-04-14] eval-stack-deepening | 把评测层拆成四个运行闸门

- 新增 `机器人离线评测 Offline Eval`、`机器人在线评测、Canary 与 Rollback`、`机器人安全闸门 Safety Gating`、`机器人场站验收 SAT 与试点准入` 四个专题页
- 更新 `机器人 benchmark、eval 与 test lab`，把总论进一步拆成离线筛选、上线治理、运行时安全和现场验收四层
- 更新 `机器人 fleet management、OTA、observability 与 robot ops`、`机器人软件栈总纲`、`Index` 与 `2026-04-14 机器人产业日报`，把评测栈接回主导航和 deployment 叙事

## [2026-04-14] training-sim-middleware-deepening | 补齐训练框架、仿真平台与中间件栈

- 新增 `机器人训练框架 Training Frameworks`、`LeRobot`、`Isaac Lab`、`robomimic` 四个训练基础设施页面
- 新增 `机器人仿真平台 Simulation Platforms`、`Isaac Sim`、`MuJoCo`、`Gazebo Sim` 四个仿真基础设施页面
- 新增 `机器人中间件 Middleware 与通信栈`，把 ROS 2、DDS、Zenoh、micro-ROS 和 Open-RMF 放入同一分层通信框架
- 更新 `ROS 2`、`机器人软件栈总纲`、`机器人系统架构总览`、`Index` 和 `2026-04-14 机器人产业日报`，把基础设施层接回主软件骨架

## [2026-04-16] offroad-scenarios-deepening | 继续细拆越野、林业、应急与农业子场景

- 新增 `林业、重造林与野外作业`、`应急救援与公共安全越野机器人` 两个 off-road 场景页，补齐越野机器人在 wildland 与 emergency 侧的 buyer、任务与 deployment 逻辑
- 将农业场景从单页细拆为 `果园与葡萄园运输`、`除草、喷药与自主拖拉机`、`采收辅助与采摘机器人` 三个子场景页，避免把农业 autonomy、harvest assist 和 harvesting 混成一个市场
- 更新 `农业精准作业` 作为 cluster 总览页，并回接 `机器人应用场景目录`、`机器人应用场景机会地图`、`机器人场景机器人样本库`、`越野机器人与车厂机器人关键赛道`、`长城汽车机器人场景组合与优先级`、`机器人应用场景缺口与下一批新增清单`、`农业机器人`、`Index`、`MOC_Robotics` 和 `2026-04-16 机器人产业日报`

## [2026-04-15] top-conference-papers | 补齐具身智能顶会论文 source layer 与产业启示

- 新增 `02_Sources/Papers/README`，把 `Papers` 目录从空壳变成可维护的 source layer
- 新增 `具身智能顶会论文索引（2023-2025）`，按 `VLA / foundation policy`、`数据 / cross-embodiment`、`模仿学习 / dexterity / mobile manipulation`、`长时程推理 / planning` 四条主线整理高信号论文与官方链接
- 新增 `具身智能顶会论文与产业启示`，把 2023-2025 顶会论文压缩成对行业和长城汽车最有用的判断
- 更新 `Index`、`MOC_Robotics` 与 `2026-04-15 机器人产业日报`，把论文 source layer 和判断页接回主导航

## [2026-04-15] industry-deployment-playbook | 深挖业界如何补齐 deployment 缺口

- 新增 `业界如何补齐机器人 deployment 缺口`，把工业集成、RobotOps、cyber 与 reliability 的业界实战做法压缩成四层 playbook
- 用 `VDA 5050 / Open-RMF / Intrinsic Flowstate / Boston Dynamics Orbit / InOrbit / Formant / Viam / Ubuntu Core / ANYbotics / Diligent` 等官方资料补齐“学术没有讲透、但企业必须会做”的 deployment operating system
- 更新 `Index`、`MOC_Robotics` 与 `2026-04-15 机器人产业日报`，把这层业界做法接回主导航与当天判断

## [2026-04-16] sector-taxonomy-expansion | 重构全行业机器人 sector taxonomy

- 新增 `机器人赛道总图`，把 sector 结构正式拆成 `平台/本体赛道` 与 `终端行业赛道` 两层，并明确 `具身智能` 是概念层而非 sector
- 新增 `协作机器人`、`移动机器人 AMR AGV`、`四足机器人`、`无人机与空中机器人`、`海洋与水下机器人`、`医疗与手术机器人`、`巡检安防与公共安全机器人`、`农业机器人`、`建筑矿业与基础设施机器人`、`实验室与生命科学自动化`、`家庭与消费机器人`、`国防与应急机器人` 十二个缺失赛道页
- 更新 `工业机器人`、`仓储机器人`、`服务机器人`、`移动操作`、`人形机器人`、`具身智能` 六个旧页，把旧的混合分类改成统一 taxonomy
- 更新 `机器人产业全景图`、`Index`、`MOC_Robotics`、`13_Sectors/README` 与 `2026-04-16 机器人产业日报`，把全行业 sector 结构接回主导航

## [2026-04-16] scenario-gap-expansion | 补齐 18_Scenarios 的第一批高价值缺口

- 新增 `机器人应用场景缺口与下一批新增清单` 专题，把当前场景层的结构性缺口压缩成一张优先级路线图
- 新增 `药房自动化与院内发药`、`养老与康养机器人`、`废弃物分拣与回收`、`机场地服与行李处理`、`冷链、生鲜与杂货履约`、`电网、太阳能与风电运维` 六个场景页
- 更新 `18_Scenarios/README`、`机器人应用场景机会地图`、`机器人场景机器人样本库`、`Index`、`MOC_Robotics` 与 `2026-04-16 机器人产业日报`，把新增场景接回主导航和样本库

## [2026-04-16] offroad-vehicle-robotics | 补齐越野机器人与车厂相关关键赛道

- 新增 `车-机器人协同 Vehicle-Robot System` 赛道页，把 vehicle-adjacent robotics 从泛化户外叙事中单独抽出
- 新增 `港口与码头场站`、`矿山无人运输与矿区巡检`、`建筑工地与重型场站机器人` 三个场景页，补齐 serious off-road / low-speed autonomy 场景
- 新增 `越野机器人与车厂机器人关键赛道` 专题，把长城视角下最值得持续研究的户外机器人赛道压成一张判断页
- 更新 `机器人赛道总图`、`13_Sectors/README`、`18_Scenarios/README`、`机器人应用场景机会地图`、`机器人场景机器人样本库`、`长城汽车机器人场景组合与优先级`、`Index`、`MOC_Robotics` 与 `2026-04-16 机器人产业日报`

## [2026-04-14] developer-tools-benchmarks-deepening | 深化 SDK 与 benchmark 工具栈

- 新增 `机器人开发工具与 SDK` 总纲，并补齐 `MoveIt`、`BehaviorTree.CPP`、`Nav2`、`Isaac ROS`、`MCAP 与 rosbag2 Replay Toolchain`、`Open-RMF Fleet Adapter` 六个开发工具/SDK 页面
- 新增 `机器人评测与 Benchmark 工具栈` 总纲，并补齐 `ManiSkill`、`NIST 机器人标准测试方法`、`机器人连续运行、OOD 与场景基准`、`机器人任务 Benchmark 设计原则` 四个 benchmark 页面
- 更新 `机器人软件栈总纲`、`机器人软件生态玩家地图`、`Index`、`训练框架`、`仿真平台`、`ROS 2`、`导航栈`、`Skill Runtime`、`软件生态调查`、`benchmark、eval 与 test lab`、`软件待研究清单` 和 `2026-04-14 机器人产业日报`，把两层新目录真正接回主导航与旧知识页

## [2026-04-14] software-runtime-stack-deepening | 补齐纯软件运行与集成层

- 新增 `具身大模型训练与推理栈`、`定位建图导航栈`、`操作软件栈`、`技能运行时与任务编排`、`工业软件集成层`、`实时控制与边缘推理 runtime` 六个核心软件/系统页
- 新增 `Shared Autonomy 与 Teleoperation Control Plane`、`仿真内容生产管线`、`多机器人与设施级编排`、`网络安全与设备信任` 四个 deployment 关键系统页
- 新增 `机器人 MLOps、DataOps 与发布治理`、`机器人评测制度工程`、`机器人数据治理、数据权属与共享协议`、`机器人软件商业模式与采购模式` 四个研究专题
- 更新 `机器人软件栈总纲`、`机器人软件生态玩家地图`、`机器人软件生态与大脑小脑玩家调查`、`机器人系统架构总览`、`机器人 fleet management、OTA、observability 与 robot ops`、`MOC_Robotics`、`Index` 和 `2026-04-14 机器人产业日报`，把运行、集成、发布、安全和商业模式接回主导航

## [2026-04-14] software-folder-reorg | 重组 16_Software 子目录

- 把 `16_Software` 从单层平铺重组为 `01_Foundation_Models`、`02_Learning_Methods`、`03_Data_Training`、`04_Frameworks_Simulation`、`05_Runtime_Control` 五个子目录
- 批量移动 31 个软件页面并同步修正全库 wikilink，避免路径变化造成断链
- 新增 `10_Wiki/16_Software/README.md` 作为软件目录放置规则说明
- 更新 `机器人软件栈总纲`，按新的五层目录重排子主题导航

## [2026-04-14] software-knowledge-structure-reorg | 继续重组软件相关系统、玩家与研究目录

- 把 `17_Systems` 重组为 `01_Core_Architecture`、`02_Perception_Navigation_Manipulation`、`03_Runtime_Integration`、`04_RobotOps_Orchestration`、`05_Safety_Security` 五个子目录
- 把 `12_Players` 里的软件相关公司单独抽成 `01_Software_Models`、`02_Software_Runtime_RobotOps`、`03_Software_Simulation_Data` 三组
- 把 `21_Theses` 里的软件相关研究专题单独归档到 `01_Software_Ecosystem`、`02_Software_Governance`
- 批量移动 47 个软件相关页面并同步修正全库 wikilink
- 新增 `10_Wiki/17_Systems/README.md` 与 `20_Research/21_Theses/README.md`，明确后续软件知识该如何继续归档

## [2026-04-14] software-folders-wave-2 | 继续补齐软件相关 folder 骨架

- 在 `16_Software` 新增 `06_Developer_Tools_SDKs` 与 `07_Eval_Benchmarks` 两个预留层，并通过 README 固定边界
- 在 `17_Systems` 新增 `06_Facility_Interfaces`，预留 elevator、door、charging、VDA5050、facility API 等设施接口知识层
- 在 `21_Theses` 新增 `03_GWM_Software_Strategy`，并把 `长城汽车机器人大模型合作战略`、`长城汽车机器人数据闭环与试点KPI`、`长城汽车机器人能力建设清单`、`长城汽车机器人自研合作边界` 迁入该目录
- 在 `30_Operations` 新增 `Software_Intel`，补充软件情报 README 和 `软件待研究清单`
- 更新 `16_Software/README`、`17_Systems/README`、`21_Theses/README`、`Index`、`MOC_Robotics`

## [2026-04-14] software-ecosystem-players | 补齐机器人软件生态玩家层

- 新增 `机器人软件生态玩家地图` 与 `机器人软件生态与大脑小脑玩家调查`，把软件生态拆成大脑、小脑、平台中间件、仿真、测评和数据六层
- 新增 `Google DeepMind`、`Hugging Face`、`Intrinsic`、`PickNik`、`Realtime Robotics`、`Duality AI`、`eProsima`、`ZettaScale` 八个公司页
- 更新 `机器人玩家地图`、`Index` 与 `2026-04-14 机器人产业日报`，把软件玩家层接回全局地图和日报

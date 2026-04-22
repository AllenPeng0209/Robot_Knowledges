---
type: company
status: active
name_cn: 优必选
name_en: UBTECH Robotics
category: robot-oem
country: China
sector_focus: [humanoid, industrial-robotics, automotive-manufacturing]
listed: true
tickers: [9880.HK]
aliases: [UBTECH, UBT Robot, 优必选科技]
tags: [company, robotics, humanoid, china, automotive]
importance: high
updated: 2026-04-10
summary: UBTECH 是中国人形机器人进入汽车制造场景最密集的公开样本之一，Walker 系列已围绕搬运、SPS 分拣、质量检查、螺栓拧紧、贴标/车标、玻璃胶等任务对接多家车厂。
---

# 优必选 UBTECH｜公司

## 一句话判断

UBTECH 当前最值得跟踪的不是单个 Walker demo，而是它是否能把 `多车厂实训网络` 转化成真实班次、可复购订单和可迁移的工业任务库。

## 为什么重要

- 它是少数公开披露进入多家汽车制造场景的人形机器人公司。
- 官方工业解决方案明确把任务拆成 parcel handling、SPS sorting、quality inspection、screw-bolt tightening、part assembly、process material handling。
- 其公开案例覆盖 BYD、NIO、Geely / Zeekr、Dongfeng Liuzhou、FAW-Volkswagen Qingdao 等汽车链条样本。
- 对 [[10_Wiki/12_Players/11_Automakers/长城汽车 GWM｜公司]] 而言，UBTECH 适合作为中国 humanoid 工厂任务 benchmark，而不是一开始就作为排他本体伙伴。

## 工业任务能力

官方方案中，Walker S 系列面向工业场景的任务包括：

- 托盘、输送线和料架之间的自主导航与搬运。
- SPS 分拣，在指定位置取放多类零部件。
- 移动产线上的视觉质量检查。
- 使用电动螺丝刀进行车门或部件拧紧。
- 贴车标、固件配置、标签打印。
- 玻璃胶等工艺材料自动化作业。

这些任务与 [[20_Research/21_Theses/汽车工人工种与机器人替代动作矩阵｜专题]] 中的高优先级动作高度重合。

## 汽车场景公开案例

| 车厂/场景 | 公开任务 | 判断 |
| --- | --- | --- |
| BYD | Walker S1 进入工厂执行搬运，并与 AMR/AGV 和智能制造管理系统协同 | 重点看 humanoid + 物流系统 + MES/WMS 的协同能力 |
| NIO | Walker S 进入 F2 总装工位，进行汽车装配与质量检测协作 | 代表 humanoid 进入新能源车总装线 |
| Geely / Zeekr | Walker S Lite 在 Zeekr 智能仓做 parcel-tote handling 训练 | 代表仓储/线边物流与操作任务结合 |
| Dongfeng Liuzhou | Walker S 进行 inspection、fluid filling、car emblem application | 任务从搬运扩展到加注和贴附 |
| FAW-Volkswagen Qingdao | Walker S Lite 进入质量检查任务 | 代表合资车厂打开训练场景 |

## 对长城的合作价值

- `工厂 benchmark`：拿 UBTECH 的汽车工厂任务库，对比宇树/智元/移动操作方案在同一工位上的 success rate、intervention rate、cycle time。
- `任务拆解参考`：把 Walker 已公开任务改写成长城工厂试点任务包，例如线边取放、质量拍照、标签贴附、简易螺栓、料箱搬运。
- `生态备选`：保留为 humanoid 第二供应商或专项任务供应商，避免长城本体层单点依赖。
- `数据谈判样本`：用其多车厂训练经验反推合同中必须要求 episode 原始数据、失败轨迹、接管日志和任务迁移评估。

## 风险与待验证

- 公开资料多为实训/应用案例，仍需确认真实班次、部署小时、复购订单和停线风险。
- 质量检查、拧紧、贴标等任务的准确率和节拍是否能满足长城量产线要求，需要现场数据验证。
- 人形机器人是否比协作臂、AMR、移动操作机器人更经济，需要按工位重新算 ROI。
- 如果伙伴不开放原始日志，长城只能买到“机器人服务”，不能形成自己的数据壁垒。

## 相关页面

- [[10_Wiki/11_Maps/机器人玩家地图｜地图]]
- [[20_Research/21_Theses/车厂机器人应用案例地图｜专题]]
- [[10_Wiki/18_Scenarios/01_Industrial_Manufacturing/01_Automotive/汽车制造机器人应用 Automotive Manufacturing Robotics｜场景]]
- [[20_Research/21_Theses/长城汽车机器人生态合作伙伴战略｜专题]]
- [[10_Wiki/11_Maps/长城汽车机器人生态伙伴地图｜地图]]

## 主要来源

- [UBTECH Humanoid Robot Industrial Application Solution](https://www.ubtrobot.com/en/Humanoid/solutions/)
- [UBTECH Walker S1](https://www.ubtrobot.com/en/humanoid/products/walker-s1)

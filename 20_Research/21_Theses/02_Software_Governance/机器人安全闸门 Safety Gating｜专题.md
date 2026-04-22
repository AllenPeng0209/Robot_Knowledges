---
type: thesis
status: active
confidence: high
time_horizon: 1-5年
importance: high
tags: [thesis, robotics, safety, safety-gating, runtime-safety]
updated: 2026-04-14
summary: 机器人安全闸门不是认证文件的替代物，而是把速度、力、空间、任务、传感器健康和远程接管权限实时限制在可控边界内的运行时安全系统。
---

# 机器人安全闸门 Safety Gating｜专题

## 问题

机器人在真实环境里，除了靠标准和认证，还应该依靠什么运行时机制，把危险动作挡在事故之前。

## 一句话判断

`safety gating` 是 deployment 级机器人必备的运行时保险丝。  
它的职责不是证明“绝对安全”，而是在模型、传感器、网络和执行器都可能出错的现实里，尽量把错误限制在可恢复、可审计、可停机的边界内。

## Safety gating 不等于什么

- 不等于一次性的风险评估文档
- 不等于 emergency stop 按钮
- 不等于“模型不要犯错”的理想化假设

真正的 safety gating 必须持续在线，实时监测并随时接管。

## 一个可操作的安全闸门栈

| 层级 | 核心机制 | 目标 |
| --- | --- | --- |
| 几何闸门 | 安全区、禁入区、速度区 | 防止进入错误空间 |
| 动力学闸门 | 力矩、速度、加速度、接触阈值 | 防止撞击和夹伤 |
| 任务闸门 | 哪些任务允许执行、哪些必须拒绝 | 防止越权动作 |
| 传感器健康闸门 | 相机掉流、时间同步、LiDAR 污损、IMU 漂移 | 防止盲飞 |
| 系统健康闸门 | 算力过载、网络失联、控制循环抖动 | 防止系统性失控 |
| 权限闸门 | 谁能接管、谁能推版本、谁能解锁 | 防止人为误操作 |

## 为什么这一层在具身智能时代更重要

- 传统工业机器人主要在受控环境里运行，边界较清楚。
- 人形机器人和移动操作机器人更常面对：
  - 与人近距离接触
  - 新任务
  - 非结构化物体
  - 移动底盘和机械臂的复合风险
- 这意味着安全不能只靠离线工程设定，还需要 runtime gating。

## 四类最关键的闸门逻辑

### 1. 进入动作前的 pre-action gate

- 任务是否允许
- 目标位置是否可信
- 当前环境是否满足执行条件

### 2. 动作中的 runtime gate

- 速度是否超阈值
- 接触力是否异常
- 人是否进入共享空间
- 传感器是否失去可信度

### 3. 异常后的 degrade gate

- 进入降速模式
- 切换到 safe pose
- 停止当前任务
- 请求 teleop 或人工复位

### 4. 恢复前的 recovery gate

- 未经过检查不得自动恢复满速
- 要求重新确认地图、抓取目标、周边人员状态

## 这层最容易被忽略的变量

- `sensor trust`：不是“有相机就行”，而是相机当前是否值得信。
- `mode confusion`：机器人以为自己在自主模式，操作员以为在远程接管模式。
- `partial failure`：系统没有彻底崩，但某个模块已经 silently degraded。
- `human expectation mismatch`：机器人动作虽然没超阈值，但人类难以预测，仍会造成风险。

## 官方与标准给出的强信号

- `ISO 10218-1:2025` 和 `ISO 10218-2:2025` 把安全要求分别落到机器人本体与应用/robot cell 集成层，说明安全不能只看单机。
- `ISO/FDIS 13482` 明确把 personal/professional service robots 的 physical human-robot contact 和 functional safety 纳入安全要求，说明服务和人机接触场景的 gating 会越来越前置。
- `NIST` 的 HRI 项目持续强调 trust、safety、interfaces、human-aware metrics，说明未来协作场景的评测和安全会更强绑定。
- `AutoRT` 的官方说明明确采用 layered safety protocols，包括 joint force threshold、human line-of-sight supervision 和 physical deactivation switch。  
  这说明即便是最前沿 foundation-model robotics，也没有跳过经典安全层。

## 我建议长城的安全闸门先做什么

### 先定五个最小 runtime gate

1. 人员接近减速/停机
2. 关节力异常停机
3. 传感器健康异常降级
4. 远程接管权限和审计
5. 版本更新后自动进入保守模式

### 再定三类必须留痕事件

- protective stop
- teleop takeover
- recovery after stop

如果这些事件没有统一日志，事故复盘和供应商责任界定都会失真。

## Safety gating 也应进入评测卡

不要把安全只放在合规部门。评测卡里应单独统计：

- 每 100 robot-hours 的安全触发次数
- 误报和漏报
- 安全触发后的恢复时间
- 是否出现未经授权的动作执行

## 相关页面

- [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人离线评测 Offline Eval｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人在线评测、Canary 与 Rollback｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人场站验收 SAT 与试点准入｜专题]]
- [[20_Research/21_Theses/机器人标准安全合规与责任｜专题]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]
- [[10_Wiki/17_Systems/02_Perception_Navigation_Manipulation/机器人感知栈：3D视觉、LiDAR、tactile、IMU｜系统]]

## 主要来源

- [ISO 10218-1:2025 Industrial Robots](https://www.iso.org/standard/73933.html)
- [ISO 10218-2:2025 Industrial Robot Applications and Robot Cells](https://www.iso.org/standard/73934.html)
- [ISO/FDIS 13482 Service Robots](https://www.iso.org/standard/83498.html)
- [Performance of Human-Robot Interaction | NIST](https://www.nist.gov/programs-projects/performance-human-robot-interaction)
- [Shaping the future of advanced robotics | Google DeepMind](https://deepmind.google/blog/shaping-the-future-of-advanced-robotics/)

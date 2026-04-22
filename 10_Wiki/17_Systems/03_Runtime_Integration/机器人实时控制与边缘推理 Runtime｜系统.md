---
type: system
status: active
tags: [system, robotics, realtime, runtime, edge-ai, inference]
updated: 2026-04-14
summary: 把机器人运行时拆成硬实时控制、软实时感知、边缘推理和云端分析四层，说明 PREEMPT_RT、DDS QoS、RTOS、TensorRT、ONNX Runtime、Triton 与 failover 的真实分工。
---

# 机器人实时控制与边缘推理 Runtime｜系统

## 这页回答什么

机器人为什么必须区分 `硬实时控制`、`软实时感知`、`边缘 AI 推理` 和 `云端分析`，以及 PREEMPT_RT、DDS QoS、RTOS、TensorRT、ONNX Runtime、Triton 各自解决什么问题。

## 核心结论

- 机器人 runtime 最大的误区，是把所有软件都当成“普通应用”。
- 真正部署时，至少要分四层：`servo loop`、`perception loop`、`AI inference`、`cloud analytics`。
- 这层如果没有明确的时延预算、回退机制和故障隔离，再强的模型也很容易在现场失稳。

## 四层运行时

| 层级 | 时延要求 | 典型对象 |
| --- | --- | --- |
| 硬实时控制 | 亚毫秒到几毫秒 | 关节控制、驱动、急停、限位 |
| 软实时感知 | 几十毫秒 | 相机、LiDAR、定位、避障 |
| 边缘推理 | 十几到几百毫秒 | 视觉理解、抓取点、短时规划 |
| 云端分析 | 秒级到分钟级 | 大上下文规划、回放、训练、报告 |

## 关键技术块

### 1. PREEMPT_RT / RTOS

- 负责把 Linux 或嵌入式控制系统变成可预测时延环境。
- 对腿足控制、机械臂 servo、驱动与安全回路尤其关键。

### 2. DDS QoS

- QoS 决定机器人消息系统在 `可靠性、时效性、历史深度、deadline、liveliness` 上怎么折中。
- 这会直接影响控制指令、状态广播、传感器流和远程监控的行为。

### 3. 边缘推理引擎

- `TensorRT` 更偏 NVIDIA 体系下的高性能推理优化。
- `ONNX Runtime` 更偏跨平台执行与统一模型格式。
- `Triton` 更偏服务化推理与模型仓库管理。

### 4. Failover / degradation

- 机器人 runtime 必须预设降级路径：
  - 模型超时怎么办
  - 相机掉流怎么办
  - GPU 过载怎么办
  - 云端不可达怎么办
- 没有 degrade / fallback，就谈不上 serious deployment。

## 为什么 edge-cloud split 是产品决策

- 控制、安全、避障、接管不能依赖公网。
- 大上下文 reasoning、日志分析、批量调度可以更靠近云。
- 所以边云切分不是“技术细节”，而是产品和安全边界的定义。

## 对长城最重要的判断

- 长城最该明确三件事：
  - 哪些模型必须 edge-only
  - 哪些服务允许 edge-first + cloud assist
  - 哪些分析可以 purely cloud
- 这是 runtime architecture 的核心，而不是上线后再补。

## 相关页面

- [[10_Wiki/15_Hardware/机器人算力与芯片 SoC、GPU、MCU、Edge AI｜硬件]]
- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人中间件 Middleware 与通信栈｜系统]]
- [[10_Wiki/17_Systems/05_Safety_Security/机器人网络安全与设备信任 Cybersecurity｜系统]]
- [[10_Wiki/16_Software/01_Foundation_Models/具身大模型训练与推理栈 Embodied Model Training Inference｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/机器人 MLOps、DataOps 与发布治理｜专题]]

## 主要来源

- [Linux kernel real-time docs](https://docs.kernel.org/admin-guide/real-time/index.html)
- [ROS 2 QoS settings](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Quality-of-Service-Settings.html)
- [micro-ROS features](https://micro.ros.org/docs/overview/features/)
- [TensorRT architecture overview](https://docs.nvidia.com/deeplearning/tensorrt/latest/architecture/architecture-overview.html)
- [ONNX Runtime docs](https://onnxruntime.ai/docs/)
- [Triton Inference Server docs](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/)

---
type: system
status: active
tags: [system, robotics, perception, vision, lidar, tactile, imu]
updated: 2026-04-11
summary: 机器人感知栈不是简单堆传感器，而是围绕几何理解、定位、接触反馈、时间同步和安全冗余做系统分工，直接决定具身智能与移动操作的部署上限。
---

# 机器人感知栈：3D视觉、LiDAR、tactile、IMU｜系统

## 这页回答什么

在具身智能 / [[10_Wiki/13_Sectors/人形机器人 Humanoid Robot｜赛道]] / [[10_Wiki/13_Sectors/移动操作 Mobile Manipulation｜赛道]] 里，`3D视觉`、`LiDAR`、`tactile`、`IMU` 各自负责什么，如何组合成可部署感知栈，以及它们怎样影响真实场地的通过率、安全性和维护成本。

## 核心结论

- 感知栈不是单一传感器竞赛，而是 `几何感知 + 语义理解 + 运动估计 + 近接触反馈 + 时间同步` 的系统工程。
- `3D视觉` 更接近 manipulation 与 humanoid 的主轴，`LiDAR` 更接近导航、安全冗余和户外/弱纹理场景，`tactile` 是灵巧操作与恢复能力的关键补丁，`IMU` 是定位、平衡和异常检测的底层保险。
- 真实 deployment 里最容易让机器人失效的，往往不是平均精度不够，而是 `反光/透明物体、遮挡、黑色表面、粉尘雨雾、震动、外参漂移、时间戳不同步、接触瞬间失手`。

## 感知栈怎么分层

| 层级 | 主要模块 | 核心任务 | 为什么重要 |
| --- | --- | --- | --- |
| 远场环境感知 | 3D视觉、LiDAR | 建图、避障、目标检测、free-space 估计 | 决定机器人能否稳定看见环境 |
| 中场定位与语义 | visual odometry、语义分割、occupancy mapping | 路径规划、动态障碍识别、人机共处 | 决定机器人在动态环境里的鲁棒性 |
| 近场操作感知 | wrist camera、tactile、力矩/力反馈 | 抓取、插接、滑移检测、接触修正 | 决定“最后几厘米”能不能成功 |
| 本体感知 | IMU、编码器、关节状态 | 姿态估计、平衡、跌倒检测、运动补偿 | 决定 locomotion 和长时稳定性 |
| 系统支撑 | 时间同步、标定、外参管理、数据记录 | 传感器融合、可复现调试 | 决定现场问题能否被快速定位与修复 |

## 四类核心模块

### 1. 3D视觉

- 3D视觉是当前具身智能和移动操作最关键的感知入口，因为它同时承接 `目标识别、深度估计、视觉定位、语义分割、抓取前对准`。
- 对 humanoid 和 mobile manipulation 来说，camera-first 路线的最大优势是信息密度高、成本更友好、与 [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]、[[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]、[[10_Wiki/16_Software/02_Learning_Methods/模仿学习 Imitation Learning｜方法]] 更容易对接。
- 当前更成熟的工业/移动机器人组合，通常不是“单颗 RGB 相机”，而是 `多目 stereo / RGBD / wrist cam / 头部视角` 的组合。
- 代表性供给层包括 [[10_Wiki/12_Players/15_Payload_Inspection_Safety/Stereolabs｜公司|Stereolabs]]、Intel RealSense、[[10_Wiki/12_Players/13_Components_Sensing_Perception/奥比中光 Orbbec｜公司|Orbbec]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/Zivid｜公司|Zivid]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/Photoneo｜公司|Photoneo]]；平台层则更多被 NVIDIA Isaac ROS / Perceptor 这类 reference stack 吸附。
- 成熟度判断：`导航级 3D 视觉` 已到 `M4-M5`，`复杂 manipulation 级 3D 视觉` 仍是 `M2-M3`。

### 2. LiDAR

- LiDAR 的优势不在“语义最强”，而在 `稳定几何、全天候鲁棒性、远距障碍物与 free-space 边界`。
- 它在 AMR、仓储、室外巡检、越野车加机器狗、园区配送、弱纹理环境里仍然很重要，尤其是当视觉受到逆光、灰尘、夜间、反光地面影响时。
- 对 humanoid 来说，LiDAR 未必是每一代都必须搭载的常驻主传感器，但在早期部署、室外场景和安全冗余上依然有很高价值。
- 代表性玩家包括 [[10_Wiki/12_Players/15_Payload_Inspection_Safety/Ouster｜公司|Ouster]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/禾赛科技 Hesai｜公司|Hesai]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/速腾聚创 RoboSense｜公司|RoboSense]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/SICK｜公司|SICK]]、Luminar；但更关键的是整机厂如何把 LiDAR 融入 map、costmap、relocalization 与 safety stack。
- 成熟度判断：`导航 / 避障 / 巡检级 LiDAR` 已到 `M5`，`与上肢操作深度耦合` 仍主要是补充角色。

### 3. tactile

- tactile 是这轮机器人里最容易被低估、但对 manipulation 最关键的感知层之一。
- 没有 tactile，机器人抓到物体以后往往只知道“命令已经发出”，却不知道 `是否接触到、是否滑移、接触面是否稳定、插接是否到位`。
- tactile 的真正价值不只是提高手指灵敏度，而是显著改善 `抓取恢复、接触安全、插接/装配、柔性物体处理、teleop 数据质量`。
- 代表性玩家包括 GelSight、DIGIT 生态、SynTouch、部分灵巧手厂商的自研触觉方案。
- 成熟度判断：`高分辨率触觉传感器` 技术上可用，但整机大规模量产和标准化接口仍在 `M1-M2`。

### 4. IMU

- IMU 是所有机器人里最不性感、但最不能省的感知模块。
- 对轮式、四足和 humanoid 来说，IMU 直接关系到 `姿态估计、惯导补偿、短时定位、跌倒检测、步态稳定、碰撞与震动识别`。
- 在复杂地面、斜坡、上下坡、急停、颠簸和视觉漂移场景里，IMU 往往是系统恢复和安全停机的重要依据。
- 代表性玩家包括 Bosch Sensortec、Analog Devices、TDK InvenSense、STMicroelectronics。
- 成熟度判断：`器件级` 已经非常成熟，真正拉开差距的是 `融合算法、安装位置、标定流程、震动隔离和故障诊断`。

## 关键玩家与产业分工

| 层级 | 代表玩家 | 当前产业位置 |
| --- | --- | --- |
| 感知参考架构 | NVIDIA Isaac Perceptor | 把多相机、VSLAM、语义分割、voxel map 串成可运行 reference architecture |
| 3D视觉硬件 | [[10_Wiki/12_Players/15_Payload_Inspection_Safety/Stereolabs｜公司|Stereolabs]]、Intel RealSense、[[10_Wiki/12_Players/13_Components_Sensing_Perception/奥比中光 Orbbec｜公司|Orbbec]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/Zivid｜公司|Zivid]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/Photoneo｜公司|Photoneo]] | 提供 stereo / RGBD / industrial vision 入口 |
| LiDAR | [[10_Wiki/12_Players/15_Payload_Inspection_Safety/Ouster｜公司|Ouster]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/禾赛科技 Hesai｜公司|Hesai]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/速腾聚创 RoboSense｜公司|RoboSense]]、[[10_Wiki/12_Players/15_Payload_Inspection_Safety/SICK｜公司|SICK]] | 强在导航、巡检、安全冗余和户外稳定性 |
| tactile | GelSight、DIGIT 生态、SynTouch | 强在精细接触、滑移检测与灵巧操作 |
| IMU | Bosch Sensortec、ADI、TDK、ST | 强在姿态估计、震动鲁棒性和惯导补偿 |

## 成熟度与产业判断

- `3D视觉` 是当前最重要的主轴，因为它直接连接数据采集、端到端模型和视觉抓取，但也是最容易在真实现场被 lighting 和 material properties 打脸的一层。
- `LiDAR` 不是“过时传感器”，而是最成熟的几何安全层；在越野、户外、粉尘、长距离感知里，它仍是 deployment 价值很高的冗余件。
- `tactile` 是未来三年人形和移动操作从 demo 跨进稳定工位的关键变量之一，但现在更适合集中在 `高价值、高失败成本` 的工序先做，而不是全面铺开。
- `IMU` 的成本低、成熟度高，但如果时间同步、外参与融合不好，整个系统仍然会漂、抖、误报。

## 对 deployment 的影响

- 感知栈会直接决定机器人能否在 `整班次` 里稳定运行，而不是只跑一段短 demo。
- 3D视觉与 LiDAR 的取舍，会影响整机 `BOM、算力、热设计、外壳布置、线束、标定与售后复杂度`。
- tactile 会影响机器人在长尾接触任务里的 `恢复率`，这对 [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]] 和 [[20_Research/21_Theses/03_GWM_Software_Strategy/长城汽车机器人数据闭环与试点KPI｜专题]] 很关键。
- IMU 与编码器、轮速、视觉里程计的融合质量，会直接影响 `重定位时间、protective stop 频率、跌倒与误停机率`。
- 如果没有统一的时间同步、标定和 bag 记录流程，现场问题几乎无法复盘，后续也很难喂给 [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]]。

## 对长城的启发

- 长城不应该追求“一套感知栈打所有场景”，而应该至少分成三类 SKU：`工厂室内`、`仓储与半室外`、`越野车加机器狗 / 户外巡检`。
- 对工厂与仓储，优先采用 `camera-first + 可选 LiDAR 冗余` 更现实，因为它与具身模型和抓取数据闭环更一致。
- 对户外巡检、园区与越野场景，LiDAR 仍然应该是安全和鲁棒性的关键件，而不是纯视觉信仰测试。
- tactile 最适合先打 `插接、拧紧、拾取易滑物、柔性件、箱体与工装接触` 这类高失败成本动作，不适合一开始全身铺开。
- 感知层最该先建的是 `统一时间同步、标定版本管理、传感器健康监测、现场 bag 采集规范`，而不是先卷最贵传感器。

## 相关页面

- [[10_Wiki/11_Maps/机器人软件栈总纲｜地图]]
- [[10_Wiki/11_Maps/机器人硬件总纲｜地图]]
- [[10_Wiki/17_Systems/01_Core_Architecture/机器人系统架构总览｜系统]]
- [[10_Wiki/15_Hardware/机器人算力与芯片 SoC、GPU、MCU、Edge AI｜硬件]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/16_Software/05_Runtime_Control/ROS 2｜软件]]
- [[10_Wiki/16_Software/05_Runtime_Control/运动规划 Motion Planning｜软件]]
- [[10_Wiki/16_Software/01_Foundation_Models/世界模型 World Model｜方法]]
- [[10_Wiki/16_Software/01_Foundation_Models/VLA Vision-Language-Action｜方法]]
- [[10_Wiki/16_Software/05_Runtime_Control/遥操作 Teleoperation｜方法]]
- [[20_Research/21_Theses/02_Software_Governance/机器人 benchmark、eval 与 test lab｜专题]]
- [[20_Research/21_Theses/机器人标准安全合规与责任｜专题]]
- [[20_Research/21_Theses/从 Demo 到 Deployment｜专题]]

## 主要来源

- [NVIDIA Isaac Perceptor Reference Architecture](https://nvidia-isaac-ros.github.io/v/release-3.2/reference_workflows/isaac_perceptor/reference_architecture.html)
- [NVIDIA Isaac Perceptor Technical Details](https://nvidia-isaac-ros.github.io/v/release-3.2/reference_workflows/isaac_perceptor/technical_details.html)
- [NIST Perception Performance of Robotic Systems](https://www.nist.gov/programs-projects/perception-performance-robotic-systems)
- [Stereolabs ZED X Series](https://www.stereolabs.com/products/zed-x)
- [Ouster Robotics and Drones](https://www.ouster.com/industries/robotics-and-drones)
- [GelSight Mini](https://www.gelsight.com/gelsightmini/)
- [Bosch Sensortec IMUs Overview](https://www.bosch-sensortec.com/products/motion-sensors/imus/)

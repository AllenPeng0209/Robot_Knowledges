---
type: system
status: active
tags: [system, robotics, cybersecurity, sbom, secure-boot, zero-trust]
updated: 2026-04-14
summary: 机器人网络安全不是 IT 附属项，而是设备身份、secure boot、OTA 签名、DDS/ROS 2 安全、SBOM 和零信任接入共同组成的 deployment 底座。
---

# 机器人网络安全与设备信任 Cybersecurity｜系统

## 这页回答什么

机器人真正上线以后，软件和系统层要怎么保证 `身份认证 / secure boot / OTA signing / SBOM / 零信任接入 / ROS 2 / DDS 安全`，以及为什么这层不能最后补。

## 核心结论

- 机器人一旦可联网、可远程接管、可 OTA，它就是 cyber-physical system，不是普通终端。
- 安全边界至少要覆盖：`设备是谁、能跑什么、谁能改、改了能否追溯`。
- 对车厂和工业现场，这层的成熟度会越来越直接影响采购与准入。

## 最小安全栈

| 模块 | 主要职责 |
| --- | --- |
| Device identity | 设备身份证书、认证、密钥轮换 |
| Secure boot | 确保启动链可信 |
| OTA signing | 确保升级包来源和完整性 |
| Transport security | ROS 2 / DDS 加密、访问控制 |
| SBOM | 知道系统里到底装了哪些组件 |
| Zero-trust access | 远程接入按最小权限和审计执行 |

## 为什么机器人更难

- 它既有 IT 面，也有 OT 面。
- 既要保护云端和 API，也要保护现场设备、控制器、工位和远程接管通道。
- 一次错误 OTA 或未授权接管，后果可能是停线和安全事故，不只是数据泄漏。

## 重点风险面

- 未授权的 teleop / shell / OTA
- 供应链依赖不可见，漏洞难追踪
- 多品牌设备接入后权限边界混乱
- 开发、测试、生产环境混用

## 对长城最重要的判断

- 长城如果要把机器人真正纳入工厂系统，就不能接受“机器人厂商自带后台即安全边界”。
- 最低要求应该包括：
  - 设备身份接入企业 IAM
  - OTA 包签名与审计
  - SBOM 和漏洞追踪
  - 远程接管留痕
  - 工厂网络分区和零信任入口

## 相关页面

- [[10_Wiki/17_Systems/03_Runtime_Integration/机器人实时控制与边缘推理 Runtime｜系统]]
- [[10_Wiki/17_Systems/04_RobotOps_Orchestration/机器人 fleet management、OTA、observability 与 robot ops｜系统]]
- [[10_Wiki/16_Software/05_Runtime_Control/Shared Autonomy 与 Teleoperation Control Plane｜专题]]
- [[20_Research/21_Theses/02_Software_Governance/业界如何补齐机器人 deployment 缺口｜专题]]
- [[20_Research/21_Theses/机器人标准安全合规与责任｜专题]]

## 主要来源

- [ROS 2 security tutorial](https://docs.ros.org/en/rolling/Tutorials/Advanced/Security/Introducing-ros2-security.html)
- [Fast DDS security](https://fast-dds.docs.eprosima.com/en/latest/fastdds/security/security.html)
- [Ubuntu Core secure boot](https://documentation.ubuntu.com/core/explanation/secure-boot/)
- [Ubuntu Core full disk encryption](https://documentation.ubuntu.com/core/explanation/full-disk-encryption/)
- [CISA SBOM FAQ](https://www.cisa.gov/sites/default/files/2024-07/SBOM%20FAQ%202024.pdf)

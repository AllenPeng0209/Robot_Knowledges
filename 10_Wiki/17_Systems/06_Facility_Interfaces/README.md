# 06_Facility_Interfaces

## 这一层放什么

放机器人与楼宇、园区、仓储、工厂设施的接口层，不只是软件 API，还包括设施适配器和互联标准。

## 未来适合放进来的主题

- elevator adapter
- door / access control adapter
- charging / docking interface
- VDA 5050
- facility API
- fleet API
- OPC UA adapter

## 与其他目录的边界

- 偏 `多机器人调度逻辑` 的，放 `04_RobotOps_Orchestration`
- 偏 `具体设施接口与适配器` 的，放这里

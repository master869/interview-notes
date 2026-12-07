# FallSentry 无摄像头跌倒监测系统

[返回经历索引](../README.md) · [项目展示网站](https://ese5180.github.io/f26-t03-smart-space-intelligence/)

**时间** 2026.09—2026.12 · **课程** ESE 5180 · **个人工作** Speaker 节点开发与上板验证

## 1. 项目目标

用毫米波雷达识别房间里的人体姿态。Hub 判断有人在地面持续未起身后，先通过扬声器询问是否需要帮助，再根据回应和持续时间决定是否发出告警。灯带负责夜间路径照明和现场状态提示。

## 2. 系统结构

```mermaid
flowchart LR
    Radar[雷达节点] -->|BLE 目标与点云| Gateway[网关]
    Speaker[语音节点] <-->|BLE 双向音频| Gateway
    Light[灯光节点] <-->|BLE 灯效指令与应答| Gateway
    Gateway <-->|局域网 Wi-Fi 与 TCP| Hub[电脑上的 Hub]
    Gateway -->|HTTPS 上传诊断数据| Memfault[Memfault 云平台]
```

| 模块 | 硬件与职责 |
| --- | --- |
| **Radar 节点** | TI IWRL6432BOOST 在雷达端生成点云和目标轨迹。XIAO nRF52840 通过 UART 接收并解析这些数据，再通过 BLE 发给网关。 |
| **Speaker 节点** | XIAO nRF52840 Sense 通过板载 PDM 麦克风采集音频，也通过 I²S 把播放数据送给 MAX98357A 功放和扬声器。节点与网关支持 BLE 双向音频，最终演示使用 USB 串口直连运行 Hub 的电脑。 |
| **Light 节点** | XIAO nRF52840 Sense 接收 BLE 灯效指令，驱动 WS2812B 灯带并向网关返回应答。 |
| **Gateway 网关** | nRF7002 DK 上的 nRF5340 运行 Zephyr 应用并作为 BLE Central 连接各节点，nRF7002 提供 Wi-Fi。网关经局域网 TCP 把节点数据转发给 Hub，也把 Hub 的指令送往对应节点。 |
| **Hub 上位机** | 在本地电脑上处理目标轨迹和点云，判断姿态并管理问询和告警流程。Hub 也负责处理语音输入、生成播放内容以及选择灯效。 |
| **Memfault** | 接收网关通过 HTTPS 上传的设备诊断数据，用于查看网关的运行状态、重启和崩溃记录。 |

## 3. 一次跌倒问询的数据流

1. 雷达在本地生成点云与目标轨迹，经 `UART → Radar XIAO → BLE → Gateway → Wi-Fi/TCP` 到达 Hub。
2. Hub 根据点云高度和轨迹变化判断地面姿态并开始计时。达到问询条件后，Hub 通知 Speaker 播放提示语，同时经网关控制灯带。
3. Speaker 采集人的回应并把音频送回 Hub。Hub 根据回应和持续时间决定结束问询或发出告警。

参考 [项目演示](https://ese5180.github.io/f26-t03-smart-space-intelligence/demo.html)、[固件与节点](https://ese5180.github.io/f26-t03-smart-space-intelligence/firmware.html) 和 [Hub 软件](https://ese5180.github.io/f26-t03-smart-space-intelligence/hub.html)。

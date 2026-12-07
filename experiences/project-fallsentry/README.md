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

## 4. 网关诊断与云端 OTA

### Memfault 在项目中的作用

Memfault 是嵌入式设备的云端诊断与固件发布平台。网关中的 Memfault SDK 负责收集并上传运行指标、重启原因和崩溃转储。团队在云端按设备和固件版本查看记录，也可以给网关所在的设备组发布新固件。雷达点云和目标坐标由局域网里的 Hub 处理，网关发给 Memfault 的雷达相关指标是帧数、含轨迹的帧数等聚合计数。

- **上报时机。** 网关拿到 IPv4 地址约 60 秒后首次上报，之后每小时批量上传。也能用网关 USB Shell 的 `s2i upload`，或在 Hub 的 Software 页面点击 **Send report**，立即触发上报。
- **崩溃记录。** 网关把故障时的寄存器和出错线程的栈保存到内部 Flash 的 48 KiB coredump 分区。设备重启并恢复联网后，在下一次上报时上传。云端用同一构建的 `zephyr.elf` 和 Build ID 把地址解析成函数和源码行。
- **固件发布。** 网关通常在上报后调用 `memfault_zephyr_fota_start()` 检查新版本。有更新时，下载线程通过 HTTPS 把签名镜像写入外部 Flash 的备用槽。重启后，MCUboot 校验镜像并试运行，应用检查通过后确认新镜像。

### HTTP、HTTPS 和固件签名

HTTP 定义请求和响应的语义。HTTPS 在 TLS 保护下传输 HTTP 数据，客户端通过 TLS 握手认证服务器，通信内容获得加密和完整性保护。这个项目里，网关通过 Wi-Fi 联网，用 HTTPS 上报诊断数据和下载镜像。TLS 证书校验认证连接的服务器，MCUboot 的固件签名校验认证即将启动的镜像，两项检查发生在不同阶段。 [HTTP 规范 §4.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-4.2.2)

### 故障案例　OTA 下载线程栈溢出

| 阶段 | 现象、定位和处理 |
| --- | --- |
| 触发 | 2026 年 11 月 2 日，网关运行 `0.3.5`，开始从 Memfault 下载首版 `0.3.6`。每次尝试约 3 秒后发生栈溢出并重启。网关重连 Wi-Fi 后，在约 60 秒后的首次上报时再次发现同一版本并尝试下载，形成约 80 秒一轮的循环。团队撤下这次发布以终止循环。 |
| 定位 | Memfault 记录到 `0.3.5` 的六次 **Stack Overflow** 重启和对应的 coredump。修复提交记载，下载线程在 TLS 握手期间调用 `oberon_rsa_verify_hash` 校验下载服务器的 RSA 证书时，耗尽了自己的 4 KiB 栈。`0.3.5` 的 ELF 未保留，所以云端的这六份堆栈记录没有解析出函数名。 |
| 修复栈空间 | 在 `g2.conf` 将 `CONFIG_DOWNLOADER_STACK_SIZE` 从 `4096` 改为 `8192` 字节。8 KiB 参考了执行 TLS 握手的上传线程已有的栈配置。两条线程各用自己的栈。 |
| 避免快速重启循环 | 在 `services.c` 读取上次重启原因。如果上次属于意外重启，网关仍会进行启动后的首次诊断上报，但跳过这一次 OTA 版本检查，正常调度下等到下一次每小时上报再检查。 |
| 验证 | 先通过 Hub 的蓝牙更新通道安装带修复的 `0.3.6`，再通过 Wi-Fi 下载 `0.3.7`。网关日志显示 `0.3.7` 启动，且 `Image confirmation result: 0`，确认修复后的下载、重启和镜像确认流程走通。 |

**面试答法。** 团队在给网关做云端 OTA 时，发现设备开始下载后反复重启。Memfault 记录了六次栈溢出，项目排查定位到 TLS 握手中的服务器证书校验用完了下载线程的 4 KiB 栈。团队把栈调到 8 KiB，同时跳过意外重启后的首次版本检查，降低持续重启的频率。恢复时先用蓝牙装上修复版本，再用 Wi-Fi 下载下一版并从启动日志确认升级成功。

### 对应源码

| 文件 | 可以核对的内容 |
| --- | --- |
| [`g2.conf`](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/g2.conf) | Memfault、coredump 和 OTA 下载线程的配置 |
| [`src/services.c`](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/services.c) | `upload_worker`、版本检查和意外重启处理 |
| [`app.overlay`](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/app.overlay) | coredump 的 Flash 分区 |
| [`src/main.c`](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/main.c) | 启动后的镜像确认 |

参考 [项目 OTA 发布记录](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/README.md#ota-releases-with-version-information)、[崩溃转储记录](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/README.md#coredumps) 和 [修复提交 `f9f9aae`](https://github.com/ese5180/f26-t03-smart-space-intelligence/commit/f9f9aaed57f4f44b0517bf81d76f16517e3d2bf9)。

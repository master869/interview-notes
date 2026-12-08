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

## 5. 网关固件启动、硬件分工与 Zephyr 调度

### 上电后如何进入网关 `main()`

网关以 `nrf7002dk/nrf5340/cpuapp` 为应用构建目标。Hub 的完整构建使用 `g2.conf` 和 `ble.conf`，并由 sysbuild 构建应用核镜像、MCUboot 和网络核的 `hci_ipc` 镜像。

```mermaid
flowchart TD
    Power["上电或复位"] --> Boot["应用核运行 MCUboot"]
    Boot --> Swap{"有待处理的镜像交换？"}
    Swap -->|有| Handle["处理待安装镜像或回滚"]
    Swap -->|无| Check["校验主槽镜像"]
    Handle --> Check
    Check -->|通过| Reset["跳到应用的复位入口"]
    Check -->|无有效镜像| Recovery["进入串口恢复"]
    Reset --> Prep["准备 C 运行环境和中断向量表"]
    Prep --> Kernel["初始化 Zephyr 内核，切到主线程"]
    Kernel --> Init["主线程完成剩余的系统初始化"]
    Init --> Main["主线程调用网关 main()"]
```

MCUboot 在应用核上选镜像、处理交换、验证签名，再用应用向量表中的初始栈指针和复位入口交接执行。应用从 `z_arm_reset` 进入 `z_prep_c()`，设置中断向量表、清零 `.bss`、初始化 `.data`。随后 `z_cstart()` 准备调度器、主线程和 idle 线程，切到主线程执行 `bg_thread_main()`。这个线程完成 `POST_KERNEL` 和 `APPLICATION` 等初始化，再调用项目的 `main()`。

### nRF5340 双核和 nRF7002 怎么分工

```mermaid
flowchart TD
    Radar["雷达节点 XIAO"] -->|BLE 空口| Net
    subgraph NRF5340 ["nRF5340 双核 SoC"]
        Net["网络核：BLE Controller"] -->|HCI over IPC| App["应用核：GATT、网关业务、TCP/IP"]
    end
    App -->|QSPI| WiFi["nRF7002：Wi-Fi MAC 和 PHY"]
    App -->|SPI| Flash["MX25R64：OTA 备用槽和交换区"]
    WiFi -->|经 Wi-Fi 路由器| Hub["电脑端 Hub"]
```

| 部件 | 在项目中的职责 |
| --- | --- |
| **nRF5340 应用核 `cpuapp`** | 运行网关 `main()`、5 个业务线程、BLE Host 和 GATT、Wi-Fi 驱动、Zephyr TCP/IP 和 TLS。处理 BLE 帧、向 Hub 转发数据，也把 Hub 的指令送向各节点。 |
| **nRF5340 网络核 `cpunet`** | 运行单独的 `hci_ipc` 镜像，负责 BLE Controller、链路层时序和无线收发。应用核与网络核通过共享内存传递 HCI 命令、事件和数据，并用硬件 mailbox 通知对方。 |
| **nRF7002 Wi-Fi 芯片** | 负责 802.11 MAC 和 PHY，通过 QSPI 与应用核交换命令和数据。芯片使用 ROM 固件，主控驱动在 Wi-Fi 芯片上电时把随应用镜像编译的补丁加载到芯片的补丁内存。 |

应用核的内部 Flash 保存 MCUboot 和正在运行的主槽 `slot0`，也存放设置和崩溃转储。外部 **MX25R64** 是独立的 8 MiB SPI NOR，项目在其中划出 `slot1` 和交换区。云端 OTA 写入的是应用核镜像。若新镜像带了新版 Wi-Fi 驱动补丁，应用初始化 Wi-Fi 时会加载它。BLE 网络核的镜像在这条 OTA 流程里继续使用原来的版本。

参考 [Nordic nRF7002 架构](https://docs.nordicsemi.com/r/bundle/ps_nrf7002/page/chapters/product_overview/doc/prod_overview.html) 和 [Wi-Fi 固件补丁机制](https://docs.nordicsemi.com/r/bundle/ps_nrf7002/page/chapters/functional/doc/sw_patch.html)。

### `main()`、业务线程和系统线程如何调度

这里的 `main()` 由 Zephyr 的主线程调用，进入函数时内核已经能够调度。它先检查外部 Flash 的 `slot1`，启动 180 秒硬件看门狗，再通过 `s2i_services_start()` 初始化蓝牙、加载设置、注册网络事件回调，并启动各业务线程。五个线程创建时使用 `K_NO_WAIT`，创建后即可成为就绪线程。

`main` 默认优先级是 `0`，业务线程用 `7` 或 `8`。Zephyr 优先级数字越小，优先级越高，调度器在就绪线程中选取优先级最高的线程。`main()` 执行到第一次 `k_sleep(K_SECONDS(10))` 时会阻塞，其他线程就能运行。睡眠到期后，`main` 重新就绪，获得 CPU 后从 `k_sleep()` 返回的位置继续。一次开机只从 `main()` 入口进入一次，函数末尾的 `while (true)` 会持续执行。

如果当前是试运行镜像，主线程在启动服务并确认备用槽可用后，最多等待 5 分钟让 Hub 确认当前版本和 Build ID。传输线程收到匹配的 `KEEP_IMAGE` 后设置标志，主线程每秒醒来检查一次。试运行成功就调用 `boot_write_img_confirmed()`，未确认就重启以触发 MCUboot 回滚。正常运行时，主线程约每 10 秒报告存活状态，检查 Wi-Fi worker 最近是否推进，以及上一轮提交给系统工作队列的探测有没有完成，两项满足才喂狗。

| 项目线程 | 优先级 | 栈 | 等待和职责 |
| --- | ---: | ---: | --- |
| `s2i_wifi` | 7 | 8 KiB | 等连接信号量或定时超时，负责用保存的凭据连 Wi-Fi、检查连通性、重连和配置射频共存。 |
| `s2i_upload` | 8 | 8 KiB | 等 `upload_requested` 信号量，负责 HTTPS 诊断上报，也在符合条件时检查云端版本。 |
| `s2i_transport` | 7 | 4 KiB | 用 `zsock_poll()` 等 socket 事件，单次最多 20 ms，每轮再用 `K_NO_WAIT` 取 `frames`。负责校验帧和序号、转发给 Hub 并接收控制指令。TCP `7402` 为主通道，UDP `7401` 提供兼容。 |
| `s2i_ble_control` | 7 | 4 KiB | 等 `events` 队列，负责扫描、连接、交换 MTU、发现 GATT 服务、订阅通知和断线恢复。 |
| `s2i_audio_down` | 7 | 1.5 KiB | 等 `audio_down` 队列，把 Hub 的下行音频通过 GATT Write Without Response 发到音频节点。 |

- **就绪与切换。** 信号量和消息队列让等待中的线程变为就绪，实际切换由调度器决定。以诊断为例，`sysworkq` 到时执行 `upload_tick()`，用 `k_sem_give()` 唤醒 `s2i_upload`，上传线程获得 CPU 后再执行 HTTPS 请求。
- **系统线程。** 应用核上还有 Zephyr 创建的主线程、idle、系统工作队列和网络、蓝牙等线程。多个 `k_work` 处理函数共用 `sysworkq` 和它的栈。业务线程各有自己的栈。没有其他就绪线程时，内核运行 idle。
- **BLE 与 Wi-Fi 的交接。** Wi-Fi 关联后启动 DHCP。取到 IPv4 地址后，传输线程开启 TCP 监听，BLE 接收模块可以开始自动扫描。收到 GATT 通知时，回调把帧复制到有上限的 `frames` 队列。传输线程下一轮取出帧，做格式和序号检查，再转发给 Hub 进行跌倒判定。
- **上传与下载的栈。** `s2i_upload` 启动时就创建。发现云端有新镜像并启动 FOTA 时，SDK 初始化独立的 `downloader` 线程，负责 HTTPS 下载并写入 `slot1`。两条线程分别使用自己的 8 KiB 栈。
- **查栈空间。** `g2.conf` 可查主线程、系统工作队列和 downloader 等显式配置。项目线程在 C 代码里用 `K_THREAD_STACK_DEFINE()` 定义栈。构建后的 `zephyr/.config` 可查合并后的 Kconfig 值，`zephyr.map` 可查链接进镜像的静态栈对象，开发板上的 Thread Analyzer 可测给定场景下的实际栈使用峰值。

与小狗项目的 FreeRTOS 启动方式对照，FreeRTOS 应用通常在 `main()` 中创建任务，再启动调度器。Zephyr 先启动内核，再由主线程执行 `main()`。这个网关把启动检查和周期性看门狗逻辑放在主线程里，业务线程在主线程阻塞期间照常调度。

源码阅读顺序为网关的 `firmware/gateway/src/main.c`、`services.c`、`ble_receiver.c` 和 `transport.c`。Flash 布局见 `firmware/gateway/app.overlay`，网络核镜像的构建配置见 `firmware/gateway/sysbuild-g2.conf`。

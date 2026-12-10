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

### 两个 Zephyr 调度器如何协作

应用核和网络核各自运行一份 Zephyr，每个核都有自己的内核状态、就绪队列和线程栈。应用核的 `main` 优先级为 `0`，网络核的 `HCI ipc TX` 为 `-9`，这两个数字分别在各自的调度器中使用。应用核的 `main()` 调用 `k_sleep()` 后，应用核会选别的就绪线程，网络核可以同时继续处理 BLE。

1. **启动网络核。** 应用核进入网关 `main()` 后启动服务，调用 `bt_enable(NULL)`。HCI 驱动解除网络核的 `Force-OFF`，网络核从自己的内部 Flash 启动，初始化自己的 Zephyr，再运行 SDK 的 `hci_ipc` 的 `main()`。
2. **等 IPC 就绪。** 网络核初始化 BLE Controller 并注册 IPC endpoint。应用核的 HCI 驱动在 `k_sem_take()` 等待 endpoint 绑定，绑定回调释放信号量后，应用核继续初始化。
3. **收发 BLE 数据。** 例如发起扫描时，应用核的 BLE Host 通过共享 RAM 把 HCI 命令交给网络核，用硬件 mailbox 提醒对端。网络核的 Controller 执行扫描并把结果送回应用核，接收方由自己的调度器安排后续处理。

[网关启动蓝牙](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/services.c#L1333) · [SDK 释放网络核](https://github.com/nrfconnect/sdk-zephyr/blob/ncs-v3.4.0/drivers/bluetooth/hci/nrf53_support.c#L29) · [应用核等待绑定](https://github.com/nrfconnect/sdk-zephyr/blob/ncs-v3.4.0/drivers/bluetooth/hci/ipc.c#L320) · [网络核入口](https://github.com/nrfconnect/sdk-zephyr/blob/ncs-v3.4.0/samples/bluetooth/hci_ipc/src/main.c#L373)

### 一次构建如何生成并烧录三份镜像

| 镜像 | 代码来源 | 完整烧录时的目标 |
| --- | --- | --- |
| MCUboot，Hub 中叫 `boot.hex` | SDK 的 MCUboot，负责启动、验签和镜像交换 | 应用核内部 Flash，起点 `0x00000000` |
| 网关应用 `zephyr.signed.hex` | 项目的 `main.c` 和业务线程，加上应用核的 Zephyr、BLE Host、TCP/IP 和 Wi-Fi 驱动 | 应用核内部 Flash 的 `slot0`，当前 `app.overlay` 起点 `0x00010000` |
| `hci_ipc`，Hub 中叫 `radio.hex` | SDK 的网络核应用，包含自己的 `main()`、Zephyr、IPC 和 BLE Controller | 网络核内部 Flash，起点 `0x01000000` |

1. **Sysbuild 决定编译什么。** 网关的 `CMakeLists.txt` 把项目源码加入应用核目标。`sysbuild-g2.conf` 中的 `SB_CONFIG_NETCORE_HCI_IPC=y` 告诉 Sysbuild 用 `nrf7002dk/nrf5340/cpunet` 单独编译 SDK 的 `hci_ipc`。构建目录的 `domains.yaml` 会列出网关应用、MCUboot 和 `hci_ipc` 三个构建目标。 [网关编译目标](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/CMakeLists.txt) · [网络核构建配置](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/sysbuild-g2.conf) · [SDK 添加网络核目标](https://github.com/nrfconnect/sdk-nrf/blob/v3.4.0/sysbuild/netcore.cmake#L8)
2. **链接器决定程序放在哪些地址。** `app.overlay` 中的 `reg = <0x10000 0xe0000>` 定义了应用核 `slot0` 相对 Flash 起点的偏移和分区大小。板级设备树用 `zephyr,code-partition = &slot0_partition` 选中这个分区，生成的 `linker.cmd` 用它的起点作为 Flash 的 `ORIGIN`，再为向量表、`.text` 和其他段分配地址。网络核单独链接，使用自己的 Flash 起点 `0x01000000`。 [应用分区](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/app.overlay#L12) · [板级设备树的代码分区](https://github.com/nrfconnect/sdk-zephyr/blob/ncs-v3.4.0/boards/nordic/nrf7002dk/nrf7002dk_nrf5340_cpuapp.dts#L16) · [Zephyr 链接脚本](https://github.com/nrfconnect/sdk-zephyr/blob/ncs-v3.4.0/include/zephyr/arch/arm/cortex_m/scripts/linker.ld#L76)
3. **烧录工具按目标核和 HEX 地址写入。** Hub 做完整烧录时用 `nrfutil device program --core network` 写 `radio.hex`，用 `--core application` 写 `boot.hex` 和 `zephyr.signed.hex`。HEX 文件包含地址记录，烧录器据此把各段字节写到对应位置。 [Hub 完整烧录代码](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/software/hub/s2i_hub/workshop.py#L772)

**旧构建实测。** 本机保留的旧构建中，MCUboot、应用签名镜像和 `hci_ipc` 的 HEX 首个数据地址分别是 `0x00000000`、`0x00020000` 和 `0x01000000`。旧版应用从 `0x00020000` 开始为镜像头预留 `0x200` 字节，应用向量表从 `0x00020200` 开始。当前 overlay 把 `slot0` 起点移到 `0x00010000`，沿用相同镜像头配置重新构建时，向量表会落到 `0x00010200`。MCUboot 启动应用时根据镜像头长度找到向量表，再读取初始栈指针和复位入口。 [Zephyr 的镜像头预留配置](https://github.com/nrfconnect/sdk-zephyr/blob/ncs-v3.4.0/Kconfig.zephyr#L161)

## 6. OTA 镜像的签名与加密

签名保证**发布来源和内容完整性**。MCUboot 用它判断候选镜像是否由团队授权、签名后的内容是否被改动。加密保护**固件正文的机密性**，覆盖 BLE 传输和镜像暂存在外部 Flash `slot1` 的阶段。

| 操作 | 构建电脑 | 网关 MCUboot |
| --- | --- | --- |
| ECDSA P-256 签名与验签 | 用团队的签名私钥签发镜像 | 用编入 bootloader 的团队签名公钥验签 |
| ECIES P-256 封装与解封 | 用网关对应的加密公钥封装本次镜像的 AES 密钥 | 用预先装入的解密私钥取回 AES 密钥 |
| AES-CTR 加密与解密 | 每份加密镜像随机生成一把 AES 密钥，用它加密固件正文 | 用取回的同一把 AES 密钥逐块解密正文 |

### 签名与验签

1. **首次部署。** 团队预先生成一对签名密钥。私钥留在构建端供后续发布使用，公钥随 MCUboot 烧录到应用核的内部 Flash。
2. **构建更新。** `imgtool` 对镜像头、明文正文和受保护的元数据计算 SHA-256 摘要，用签名私钥生成 ECDSA 签名，再把摘要和签名写到镜像末尾的 TLV 元数据区。
3. **启动时验签。** MCUboot 根据候选镜像的内容重新计算摘要，并用内置公钥验证它与镜像所附的签名。把 V2 改成另一份固件后，即使重新计算并替换摘要，原签名也验不过。用另一个私钥签出来的镜像同样无法通过团队公钥的验证。

[项目签名配置](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/sysbuild.conf) · [imgtool 生成签名和 TLV](https://github.com/nrfconnect/sdk-mcuboot/blob/ncs-v3.4.0/scripts/imgtool/image.py#L782)

### 加密与解密

1. **构建时加密。** `imgtool` 先对明文镜像签名，再随机生成 AES 密钥，用 AES-CTR 加密固件正文。ECIES 使用网关加密公钥和构建时生成的临时密钥对来封装这把 AES 密钥。加密镜像的 TLV 携带临时公钥、封装后的 AES 密钥和认证标签。
2. **BLE 传输。** Hub 有加密版时优先选用 `zephyr.signed.encrypted.bin`。旧版应用通过 MCUmgr 接收分块，把收到的镜像写进外部 Flash 的 `slot1`。镜像头和 TLV 保持可读，固件正文以密文保存。
3. **重启后解密和安装。** MCUboot 用解密私钥及镜像携带的临时公钥恢复封装所需的共享秘密、校验认证标签并取回 AES 密钥。随后逐块解密正文、计算摘要并验签。通过后才交换槽位。使用 `swap-scratch` 时，V2 从交换区搬入内部 Flash 的 `slot0` 时解密，应用核从主槽启动明文 V2。V2 通过启动检查并获得 Hub 确认后保留。

[项目构建的两套密钥](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/software/hub/s2i_hub/workshop.py#L579-L605) · [Hub 选择加密镜像](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/software/hub/s2i_hub/ota.py#L178-L184) · [MCUboot 加密镜像和交换流程](https://github.com/nrfconnect/sdk-mcuboot/blob/ncs-v3.4.0/docs/encrypted_images.md#upgrade-process)

**面试答法。** 团队用签名私钥给明文固件签名，再用随机 AES 密钥加密正文，用网关的加密公钥封装 AES 密钥。Hub 把包发到外部 Flash 的备用槽。重启时，MCUboot 用解密私钥取回 AES 密钥，解密后用团队的签名公钥验签，验证通过才安装并试运行。拿到网关加密公钥的人可以制作能被解开的包，安装仍要求有效的团队签名。

### BLE 上传、换槽与回滚

Hub 通过 BLE 连接网关的 MCUmgr SMP 服务，读取镜像状态，分块上传签名镜像，并根据网关返回的 `off` 继续发送。上传完成后，Hub 用镜像哈希标记 `slot1` 中的镜像供下次启动试运行，然后请求重启。 [Hub 上传、标记和重启](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/software/hub/s2i_hub/ota.py#L415-L440)

| Flash | 分区 | 偏移 | 大小 | 用途 |
| --- | --- | ---: | ---: | --- |
| 应用核内部 Flash | `boot_partition` | `0x00000` | 64 KiB | MCUboot |
| 应用核内部 Flash | `slot0` | `0x10000` | 896 KiB | 当前启动的应用镜像 |
| 外部 SPI NOR | `slot1` | `0x00000` | 896 KiB | 上传时存新镜像，换槽后存旧镜像 |
| 外部 SPI NOR | `scratch` | `0xE0000` | 4 KiB | 按扇区交换时的临时区 |

`swap-scratch` 用三步交换每批扇区。先把新版从 `slot1` 暂存到 `scratch`，再把旧版从 `slot0` 搬到 `slot1`，最后把新版搬进 `slot0`。MCUboot 在 Flash 中记录交换进度，复位后可接着处理。试运行的新版启动后检查 Flash 和服务，并等待 Hub 对当前版本和 Build ID 发回 `KEEP_IMAGE`，最长等待 5 分钟。确认通过后，应用调用 `boot_write_img_confirmed()`。检查失败时应用主动重启，卡死无法喂狗时由 180 秒硬件看门狗触发复位。MCUboot 在下一次启动时按未确认的试运行状态把旧镜像换回 `slot0`。 [Flash 分区定义](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/app.overlay#L12-L52) · [MCUboot 交换状态记录](https://github.com/nrfconnect/sdk-mcuboot/blob/ncs-v3.4.0/docs/design.md#swap-status) · [应用确认与回滚入口](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/main.c#L97-L139)

## 7. BLE 广播、GATT 服务与雷达数据帧

### 从广播到连接

雷达 XIAO 的传统可连接广播 `ADV_IND` 载荷格式为 `6 B 广播者地址 + 最多 31 B 广播数据`。广播数据由多个 `Length | Type | Data` 结构组成，`Length` 只数后面的 `Type + Data`。项目的 `ad[]` 包含 Flags（`02 01 06`，占 3 B）和 128-bit Radar Service UUID（字段以 `11 07` 开头，整项占 18 B），共 21 B。`sd[]` 在单独的 Scan Response 里放完整名称 `S2I-Radar`，占 11 B。网关解析广播里的服务 UUID，匹配节点后再用广播者地址发起连接。 [雷达广播数组](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/radar_node/src/ble_svc.c#L256-L263) · [网关扫描回调](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/ble_receiver.c#L433-L457)

| BLE 链路 | 连接角色 | GATT 角色和用途 |
| --- | --- | --- |
| 网关与雷达、灯光、音频节点 | 网关是 Central，节点是 Peripheral | 网关作为 GATT Client 找到服务，订阅通知或写入命令 |
| 电脑 Hub 与网关 | 电脑是 Central，网关是 Peripheral | 网关作为 GATT Server 提供 MCUmgr SMP 服务，接收固件和管理命令 |

同一个网关可以在不同 BLE 连接上同时承担这两种角色。Central 发起连接，业务数据可以沿连接双向传输。 [网关双角色与 SMP 配置](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/g2.conf#L91-L119)

### 项目的自定义 GATT 服务

三个节点使用同一个 UUID 后缀 `-760d-4b95-a9c4-790ade7bd708`。表中列出服务 UUID 的前 8 位。

| 服务 | UUID 前缀 | 特征和操作 |
| --- | --- | --- |
| Radar Service | `68d50001` | `Targets`（Notify）推送目标轨迹，`Status`（Read / Notify）提供节点状态，`Points`（Notify）分片推送点云 |
| Light Service | `68d51001` | `Command`（Write）接收灯效命令，`ACK`（Notify）回报执行结果 |
| Audio Service | `68d52001` | `Audio Up`（Notify）上传麦克风和状态，`Audio Down`（Write Without Response）接收音频和控制命令 |

GATT 用服务、特征和描述符组织设备的属性表。以 `Targets` 为例，特征声明记录 UUID、操作属性和值的 Handle，特征值代表目标数据，CCC 描述符保存客户端的订阅配置。网关向 **CCC Handle** 写入 `0x0001` 开启 Notify，XIAO 的 `targets_ccc_changed()` 据此启动雷达。之后每条 Notify 携带 **Targets Value Handle** 和目标帧，网关按该 Handle 把通知交给对应的接收回调。 [共享 UUID 定义](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/common/s2i_ble.h#L19-L38) · [雷达服务与 CCC](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/radar_node/src/ble_svc.c#L60-L105) · [网关订阅参数](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/ble_receiver.c#L484-L501)

### 一帧雷达数据怎么到达 Hub

```mermaid
sequenceDiagram
    participant TI as TI 雷达板
    participant X as 雷达 XIAO
    participant G as 网关
    participant H as 电脑 Hub
    X-->>G: 广播 Radar Service UUID
    G->>X: 连接、交换 ATT MTU、发现特征
    G->>X: 读取并订阅 Status
    G->>X: 写 Targets 的 CCC
    X->>TI: 启动雷达采集
    loop 每个目标帧
        TI->>X: UART 发送雷达数据
        X->>G: GATT Notify 推送 Targets
        G->>G: 入队并校验长度、ID 和序号
        G->>H: Wi-Fi TCP 转发给 Hub
    end
```

下面是一条带一个目标的 **ATT Notify**，共 **25 B**。示例中 Value Handle 为 `0x0025`，发送序号为 42，TI 帧号为 100，目标 ID 为 7，坐标为 `(1000, 2000, 1200) mm`，速度为零。字段的多字节整数按小端排列。实际发送时，协议栈在 ATT 消息外加上 L2CAP 和 BLE 链路层的封装。

| ATT 偏移 | 大小 | 示例字节 | 字段和用途 |
| ---: | ---: | --- | --- |
| 0 | 1 B | `1B` | ATT 操作码，表示 Notify |
| 1–2 | 2 B | `25 00` | Targets Value Handle，标识通知对应的特征值 |
| 3 | 1 B | `01` | Targets 格式版本 |
| 4 | 1 B | `00` | 数据来源，`0` 表示实时雷达 |
| 5–6 | 2 B | `2A 00` | XIAO 发送序号，供网关检查顺序和缺帧 |
| 7–10 | 4 B | `64 00 00 00` | TI 雷达帧号 |
| 11 | 1 B | `01` | 后面有 1 条记录 |
| 12 | 1 B | `07` | Track ID |
| 13–18 | 6 B | `E8 03 D0 07 B0 04` | `x/y/z`，每项 2 B，单位 mm |
| 19–24 | 6 B | `00 00 00 00 00 00` | `vx/vy/vz`，每项 2 B，单位 mm/s |

**容量。** ATT MTU 是单条 ATT 消息的字节上限。协商到 `247 B` 后，扣掉 Notify 的 `1 B Opcode + 2 B Value Handle`，最多可传 `244 B` 的业务数据。`Targets` 的 9 B 帧头和每条 13 B 记录定长，整帧长度随条目数变化。按字节预算最多可放 18 条，项目格式限定为 12 条。当前雷达配置允许 6 条轨迹，每条可附 1 条用同样格式编码的运动摘要，正好占 12 条记录。最大目标帧 `9 + 12 × 13 = 165 B`，所以网关要求雷达连接的实际 ATT MTU 至少为 `168 B`。DLE 控制的是下层链路 PDU 的数据长度。该方向协商到 `251 B` 时，`247 B ATT + 4 B L2CAP 头` 可以由一个链路层数据 PDU 承载。 [目标帧与最低 MTU](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/common/s2i_ble.h#L93-L121) · [六条轨迹的测试背景](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/radar_node/src/radar_cfg.h#L9-L19) · [ATT MTU 定义](https://github.com/nrfconnect/sdk-zephyr/blob/ncs-v3.4.0/include/zephyr/bluetooth/gatt.h#L1663-L1671)

### 网关状态机与联调故障

- **连接状态机。** BLE 回调把事件放进队列，由 `s2i_ble_control` 线程推进扫描、连接、MTU 交换、服务发现、读取状态和订阅。断线后清理旧连接，至少等待 2 秒再重新扫描和连接。雷达通知走单独的 `frames` 队列，传输线程校验并转发。 [状态推进](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/ble_receiver.c#L726-L818) · [断线清理](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/ble_receiver.c#L584-L596) · [通知回调](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/ble_receiver.c#L285-L304)
- **BLE `0x08` 断连。** 雷达链路短时衰落、手机传固件时出现 HCI `Connection Timeout`。项目把 Peripheral 的首选监督超时从约 420 ms 调到 4 s，并在网关的连接参数回调中把过短的请求调到 4 s 下限。配置值 `400` 的单位是 10 ms。链路能容忍更长的短时失联，真正断线的判定也可能更晚。 [雷达超时配置](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/radar_node/prj.conf#L25-L27) · [网关升级链路参数](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/g2.conf#L105-L111) · [参数回调](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/services.c#L452-L478)

#### Wi-Fi 掉线后，网关仍以为自己已联网

**定位。** 台架人为断开 Wi-Fi 后，Hub 停止收数据，网关却迟迟没有重连。旧代码依赖 `NET_EVENT_WIFI_DISCONNECT_RESULT` 清除 `wifi_joined`。如果在密钥交换或重新关联期间只收到连接失败事件，或者没收到断线事件，`wifi_joined` 就会留在 1，重连 worker 每次都会误判为已联网并跳过连接。 [故障记录](https://github.com/ese5180/f26-t03-smart-space-intelligence/commit/ad456bcd8d1a1cae14688f15e0e097c39bb79491)

**修复。** 保留断线事件处理，同时每 5 秒检查一次接口状态。以 Zephyr 接口的 `dormant` 标志为线索，确认掉线后进入统一的 `wifi_lost()` 路径。清除 `wifi_joined` 和 `network_ready`，停止旧 DHCP，通知传输模块链路已断，再安排重连。网关重新关联并拿到 IPv4 后，传输模块恢复，Hub 可以重新连上。 [接口状态检查](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/services.c#L838-L861) · [掉线处理](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/services.c#L518-L555)

**验证。** 台架人为断链 12 次，修复版 12 次均自动恢复，Hub 约 17 秒重新连上。旧版在同样的漏报场景中无法自动恢复。 [台架结果](https://github.com/ese5180/f26-t03-smart-space-intelligence/commit/ad456bcd8d1a1cae14688f15e0e097c39bb79491)

#### Wi-Fi 已自动恢复，旧重试又把连接断开

**定位。** 另一轮台架测试中，底层约 4 秒就自动重新关联了。应用在掉线时安排的 5 秒重试仍待执行，到点又发起一次连接，导致刚恢复的关联断开，并可能再安排一次重试。 [故障记录](https://github.com/ese5180/f26-t03-smart-space-intelligence/commit/82c87781bcda23d8c7ba634b760f49f274dc7f55)

**修复。** 关联成功的回调取消待执行的重试 `wifi_work`。如果 worker 已经被调度，它也会先检查 `wifi_joined`，发现已关联就跳过这次连接操作。复测时，链路掉线一次后恢复，随后保持连接。 [成功回调](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/services.c#L518-L555) · [重试 worker](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/main/firmware/gateway/src/services.c#L1070-L1106) · [修复与复测](https://github.com/ese5180/f26-t03-smart-space-intelligence/commit/82c87781bcda23d8c7ba634b760f49f274dc7f55)

## 8. 雷达节点

TI IWRL6432BOOST 在雷达端处理回波，生成点云和带 ID 的目标轨迹，再通过 UART 把 TI 格式的数据发给 XIAO nRF52840 Sense。XIAO 运行 Zephyr，负责配置雷达、解析串口帧、提取目标并编码成 BLE `Targets`。网关检查数据并通过 Wi-Fi/TCP 转发，电脑上的 Hub 根据目标和点云高度判断姿态并运行跌倒问询规则。 [节点入口](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/main.c#L1-L7) · [项目中的处理分工](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/README.md#L47-L56)

### 上电与 TI 雷达配置

XIAO 初始化雷达控制和 BLE 后开始广播。网关订阅 `Targets` 时，`targets_ccc_changed()` 调用 `radar_ctrl_start()`，通知雷达线程开始采集。配置命令以 ASCII 文本保存在 `radar_cfg_lines[]` 中，正常复位后以 `115200 baud` 下发。

1. 先发 `sensorStop 0`，确认雷达 CLI 可用。如果 XIAO 重启且雷达还留在上一次的高速配置，也会探测 `500000 baud`。
2. 逐条下发 TI 配置，每条等到 `Done` 才继续。默认的 `frameCfg` 每 **100 ms** 启动一帧，`trackingCfg` 允许 **6 条轨迹**。`channelCfg` 和 `chirpTimingCfg` 配置天线与扫频，`cfarCfg` 和 `aoaFovCfg` 配置检测门槛与视场，`guiMonitor` 选择输出的数据。
3. 发送 `baudRate 500000`，再把 XIAO 的 UARTE 切到同一速率，并发一条命令验证通信。清理残留的 CLI 数据和初始化拼帧器后，发送 `sensorStart 0 0 0 0`。雷达随后输出二进制帧。

`baud` 表示每秒的符号数。普通 8N1 UART 每字节在线上占 **10 位**（1 位起始 + 8 位数据 + 1 位停止），所以 `115200` 和 `500000` 的理论数据吞吐分别为 **11,520 B/s** 和 **50,000 B/s**。以一帧 2000 B 为例，发送时间从约 174 ms 降到 40 ms，给采集和处理留出时间。500 kbaud 在 TI 端可用 `40 MHz ÷ 16 ÷ 5` 得到，XIAO 端也能精确设置。 [TI 命令与波特率](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/radar_cfg.h#L5-L7) · [配置命令表](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/radar_cfg.h#L88-L123) · [同步、切速与启动](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/radar_ctrl.c#L389-L471) · [默认帧周期](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/Kconfig#L91-L98)

### 异步 DMA、8 KiB 环形缓冲与 TLV 解析

| 环节 | 在 XIAO 上怎么做 |
| --- | --- |
| UARTE / EasyDMA | `uart_rx_enable()` 启动异步接收，EasyDMA 把收到的字节写进 RAM 中轮换使用的两块 **256 B** 缓冲。驱动通过 `UART_RX_BUF_REQUEST` 请求下一块。 |
| UART 回调 | `UART_RX_RDY` 提供 `buf`、`offset` 和 `len`。回调用 `ring_buf_put()` 把新收到的字节复制进 **8192 B 环形缓冲 `rx_ring`**，再释放 `rx_sem`。 |
| 雷达线程 | 醒来后按字节顺序从环形缓冲读数据，交给拼帧器。环形缓冲让 DMA 可以继续轮换，后运行的解析线程仍能读到已经接收的数据。 |
| 溢出恢复 | 缓冲写不下时记录丢字节的位置，让拼帧器识别数据中断，从后续帧重新同步。 |

`rx_ring` 由 `RING_BUF_DECLARE(rx_ring, 8192)` 定义。DMA 缓冲只是每次接收的一段字节，一段数据可能只有半个帧头，也可能跨过两帧的边界。 [缓冲区定义](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/radar_ctrl.c#L43-L52) · [接收回调](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/radar_ctrl.c#L123-L169) · [线程取数据](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/radar_ctrl.c#L570-L603)

**先拼出整帧。** TI UART 帧有 **40 B 帧头**，前 **8 B** 是 Magic Word `02 01 04 03 06 05 08 07`，后面包括整帧长度、帧号和 TLV 数量。拼帧器从字节流中找 Magic Word，验证帧头，并按整帧长度等待剩余字节。UART 的起始位帮助硬件定位**一个字节**，Magic Word 帮助软件定位**一帧雷达数据**。 [TI 帧格式](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/ti_frame.h#L1-L37) · [拼帧逻辑](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/ti_frame.c#L180-L232)

**再读取 TLV。** TI 的每块数据由 **4 B Type + 4 B Length + Length 字节的 Value** 组成，字段按小端读取。举例，Type 为 `308`、Length 为 `224` 时，这一块有 `224 ÷ 112 = 2` 条轨迹。XIAO 从每条 112 B 的 TI 记录取出 ID、`x/y/z` 和 `vx/vy/vz`，将位置和速度转为整数 mm 和 mm/s，再用每条 **13 B** 的格式编码。点云（`301`）和运行统计（`306`）按各自的格式读取。BLE `Targets` 的容量和 ATT 封装见[上一节的例子](#一帧雷达数据怎么到达-hub)。 [TLV 解析与边界检查](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/ti_frame.c#L420-L481) · [Targets 编码与通知](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/ble_svc.c#L153-L191)

### XIAO 固件线程与 Zephyr 调度

节点代码把 radar 控制和 BLE 发送做成两个独立线程。Zephyr 创建的 `main` 线程运行初始化和后续的监控循环，内核也负责调度系统工作队列、BLE 协议栈相关线程和 idle 线程。

| 线程 | 优先级 | 栈大小 | 职责与等待方式 |
| --- | ---: | ---: | --- |
| `main` | 默认 `0` | 2 KiB | 初始化看门狗、雷达控制和 BLE。之后每约 200 ms 醒来检查雷达线程、按条件喂狗并检查 USB 刷机触发，每 5 s 打印统计。 |
| `radar` | `5` | 4 KiB | 由 `radar_ctrl_init()` 调用 `k_thread_create()` 创建。空闲时等 `wake_sem`，开始测量后等 `rx_sem`，负责雷达启停、配置、串口拼帧和 TLV 解析。 |
| `ble_sender` | `6` | 3 KiB | 由 `K_THREAD_DEFINE` 定义。阻塞等待 `targets_q`，取出一帧结果后编码并调用 `bt_gatt_notify()`。 |

[主线程](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/main.c#L39-L79) · [栈配置](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/prj.conf#L31-L35) · [雷达线程与启动信号量](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/radar_ctrl.c#L687-L725) · [BLE 发送线程](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/ble_svc.c#L199-L227)

```mermaid
flowchart TD
    CCC["网关订阅 Targets"] --> W["释放 wake_sem"]
    W --> R["radar 线程启动雷达"]
    R --> U["TI 雷达发送 UART 字节"]
    U --> D["UART 回调写入 rx_ring"]
    D --> S["释放 rx_sem"]
    S --> P["radar 线程拼帧并解析"]
    P --> Q["四帧消息队列 targets_q"]
    Q --> B["ble_sender 发送 Notify"]
    Q -->|已满| O["丢弃最旧一帧"]
```

信号量和消息队列让等待中的线程变为就绪，Zephyr 再按优先级调度。`radar` 与 `ble_sender` 同时就绪时，`5` 的优先级高于 `6`，解析线程也能在 BLE 等发送缓冲时继续读取 UART。广播及重试、每秒状态 Notify、连接后 10 s 未订阅时的检查由 `sysworkq` 执行。其中状态 Notify 需要客户端订阅。 [队列设计](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/ble_svc.c#L117-L125) · [状态与广播工作项](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/ble_svc.c#L240-L285) · [订阅超时](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/radar_node/src/ble_svc.c#L289-L331) · [超时配置](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/common/s2i_ble.h#L79)

**端到端验证。** 默认帧周期 100 ms 对应约 10 帧/s。项目台架记录为 Hub 在 60 s 内收到 **602 帧**（约 **10.03 帧/s**），覆盖雷达 UART、BLE、网关和 Wi-Fi 的整条链路。 [台架记录](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/README.md#L644-L654)

## 9. 音频节点（Audio Node）

团队版 `firmware/audio_node` 运行在 **XIAO nRF52840 Sense** 上。板载 PDM 麦克风采集声音，XIAO 通过 I²S 把语音或本地生成的提示音送到 MAX98357A，再由功放驱动扬声器。电脑 Hub 负责回声消除、判断一句话何时结束、识别语音和生成回复。团队版沿用了个人 `xiao_audio_node` 原型的 PDM 采集、USB 配置和 I²S 播放基础，随后接入 Hub 的双向语音和 BLE 网关链路。 [原型集成记录](https://github.com/ese5180/f26-t03-smart-space-intelligence/commit/e4ed5cb) · [I²S 接线](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/app.overlay#L1-L14) · [Hub 处理分工](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/README.md#L990-L1005)

### 最终演示链路与两套协议

**最终演示的音频上下行都走 USB CDC ACM 虚拟串口直连 Hub**，演示设置为 `port: usb`。BLE 双向音频也实现并完成了联调，路径为 **XIAO ↔ BLE ↔ 网关 ↔ Wi-Fi ↔ Hub**。无线音频实测偶有断续，演示因此选用 USB。雷达节点仍通过 BLE 向网关发送数据，再由网关经 Wi-Fi 转给 Hub。 [最终演示记录](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/README.md#L978-L994)

| 链路 | 麦克风上行 | 语音和控制下行 |
| --- | --- | --- |
| USB CDC ACM | `S2I Audio Link` 在 Hub 打开端口并置 DTR 后按 **100 ms** 发原始 PCM。`S2I Audio Log` 是单独的日志口 | 同一个音频口接收 PCM、结束、停止、音量和本地提示音等命令 |
| BLE GATT | 网关订阅 `Audio Up` 的 CCC 后，节点用 Notify 发 **20 ms** ADPCM 帧及状态 | 网关向 `Audio Down` 写入 ADPCM 或控制命令，使用 Write Without Response |

**USB 帧格式。** 上行麦克风帧由 `A5 5A` 同步字、2 B 序号、2 B 样本数、2 B 标志、PCM 和 2 B CRC 构成。下行帧以 `5A A5` 开头，后跟 2 B 序号、2 B 载荷长度、2 B 命令类型、载荷和 2 B CRC。字段按小端编码，CRC-16/CCITT-FALSE 覆盖同步字之后、CRC 之前的字段。 [USB 双串口](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/usb_device.c#L4-L11) · [USB 帧定义](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/audio_link.h#L5-L14) · [GATT 服务定义](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/ble_audio.c#L145-L165)

### 连续录音与边采边传

`main()` 调用 `capture(mic)`，先通过 Zephyr DMIC API 配置 **16 kHz、16 bit、单声道**，再用 `dmic_trigger(..., DMIC_TRIGGER_START)` 启动。正常录音时，`capture()` 留在自己的循环里，每次 `dmic_read()` 返回一块 **100 ms PCM**，即 **1600 个采样、3200 B**。驱动在 8 块固定大小的内存池中交付 PCM，处理完就用 `k_mem_slab_free()` 归还。

| 代码 | 等待的含义 |
| --- | --- |
| `dmic_read(..., READ_TIMEOUT_MS)` | 最长等 1000 ms 获取下一块。数据一准备好就返回，线程等待期间 PDM 外设继续采样，CPU 可以调度其他线程 |
| `capture(mic)` 返回后的 `k_msleep(1000)` | 采集配置、启动或读取出错后，等待 1 s 再重试。故障期间正常采集会中断 |

连续 3 秒的声音相当于 **30 个 100 ms 块**的数据量。节点分块上传，Hub 根据陆续收到的音频判断一句话何时结束。 [采样参数与内存池](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/main.c#L29-L38) · [采集启动、读取与重试](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/main.c#L69-L169) · [Hub 断句](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/README.md#L996-L1003)

**BLE 编码与门控。** 每个 100 ms 采集块切成 **5 个 20 ms 帧**。每帧 320 个样本，原始 PCM 为 640 B，IMA ADPCM 每样本 4 位，压缩后为 **160 B + 7 B 帧头 = 167 B**。每帧带初始预测值和步长索引，后续帧可以独立解码。默认用 **300–3400 Hz** 频段能量与动态噪声底比较，高出约 **8 dB** 时开始上传，维持门槛为 **4 dB**。开口时带上之前缓存的约 **0.5 s**，变安静后再继续约 **0.8 s**。扬声器响时带播放标记继续传音频，便于 Hub 做回声消除和识别打断。 [BLE 帧格式](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/common/s2i_ble.h#L44-L70) · [门控参数与实现](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/ble_audio.c#L29-L49) · [上行编码](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/ble_audio.c#L249-L343)

### Zephyr 线程和缓冲区怎么协作

| 应用线程 | 优先级 | 栈 | 工作与等待方式 |
| --- | ---: | ---: | --- |
| `main` | 默认 `0` | 2 KiB | 初始化并运行麦克风采集，等待 `dmic_read()` 交付 PCM。处理采集块并按周期上报状态，根据播放线程的心跳决定是否喂狗 |
| `speaker` | `4` | 2 KiB | 等 `wake` 信号量或 50 ms 超时。够预缓冲门槛时开始流式播放，也能本地合成提示音和警报。每次向 I²S 提交一块数据 |
| `audio_up` | `7` | 1.5 KiB | 用 `k_msgq_get(..., K_FOREVER)` 等 `up_q`。取出麦克风帧或状态帧，再调用 `bt_gatt_notify()` |

`speaker` 和 `audio_up` 由应用通过 `k_thread_create()` 创建。`main` 等待采样时，Zephyr 可以调度其他就绪线程。BLE 下行和 USB CDC ACM 收发由协议栈或驱动回调处理。播放状态变化时，`status_work` 交由 `sysworkq` 上报。 [线程栈配置](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/prj.conf#L46-L53) · [播放线程创建](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/speaker.c#L509-L541) · [BLE 发送线程](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/ble_audio.c#L486-L499) · [状态工作项](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/audio_link.c#L150-L161)

```mermaid
flowchart TD
    M["main 采集 PCM"] --> U["USB 发送环形缓冲"]
    M --> Q["ADPCM 帧写入 up_q"]
    Q --> B["audio_up 发送 Notify"]
    U --> H["电脑 Hub"]
    B --> G["网关中继"]
    G --> H
    H -->|USB PCM| D["USB 接收回调"]
    H -->|经网关下发 ADPCM| R["BLE 接收回调解码"]
    D --> S["写入 stream_ring，释放 wake"]
    R --> S
    S --> P["speaker 经 I²S 播放"]
```

- **`up_q` 是 BLE 上行消息队列。** 最多排 **40 条**，存已经打包的音频和状态。采集线程用 `k_msgq_put(..., K_NO_WAIT)` 入队，有帧时等待中的 `audio_up` 变为就绪。队列满时普通音频帧可以丢弃并计数，状态帧会尝试腾出一个位置，以免 Hub 把节点误判为离线。USB 采用独立的 **16 KiB `tx_ring`**，由 CDC ACM 发送回调取出。 [上行入队](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/ble_audio.c#L283-L297) · [状态帧入队](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/ble_audio.c#L351-L371) · [USB 发送缓冲](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/audio_link.c#L29-L75)
- **`stream_ring` 是 32 KiB 播放环形缓冲。** USB 下行回调组帧并校验 CRC，BLE 下行回调把 ADPCM 解成 PCM。两边都调用 `speaker_stream()` 把 PCM 放进同一缓冲，解锁后再 `k_sem_give(&wake)`。一般积攒 **300 ms** 后开始播，提前收到流结束时也能播不足 300 ms 的短语音。 [USB 下行](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/audio_link.c#L178-L238) · [BLE 下行](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/ble_audio.c#L90-L138) · [播放门槛与写入](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/speaker.c#L390-L452)
- **`lock` 保护 PCM、环形缓冲的位置和共享播放状态，`wake` 通知线程有数据或命令。** 例如，播放线程正在取 PCM 时，USB 或 BLE 回调可能收到 `STOP` 并清空缓冲。读到一半插入重置会使本次读取的索引失效。用同一把自旋锁让读取、写入和重置各自完整执行。重采样、等待和 I²S 写入在锁外。 [锁内读取](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/speaker.c#L244-L279) · [停止并清空缓冲](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/speaker.c#L470-L479)

### 联调中遇到的两个问题

- **语音播放欠载。** 经网关播放时，120 ms 起播预缓冲下，一段 6 s 语音在前 3 s 出现 14 次欠载。团队把起播门槛提高到 300 ms，给音频包到达时间的波动留出余量。播放时若 PCM 不够填一块，固件补零，并在流仍活跃时计入欠载。 [联调记录与门槛](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/speaker.c#L53-L61) · [播放欠载处理](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/firmware/audio_node/src/speaker.c#L258-L275)
- **长警报播放中误触发看门狗。** 旧代码只在播放线程外层循环更新心跳，长时间警报期间心跳过期，采集线程因此停止喂狗。修复后每次提交一个 I²S 块时也会刷新心跳。 [心跳修复](https://github.com/ese5180/f26-t03-smart-space-intelligence/commit/8224d1f7f0fabea9587c00dbf0d66ca9bbe63e93)

## 10. Hub 本地 AI 语音助手

Audio Node 负责采集和播放，Windows PC 上的 **Python Hub** 负责语音识别、意图处理与回复合成。最终演示通过 USB CDC ACM 双向传输 PCM，也保留经 BLE 网关转发的链路。识别、语言模型和语音合成都在 Hub 本机运行。项目网站把助手的流程分为 Listen、Understand、Answer。 [网站语音助手](https://ese5180.github.io/f26-t03-smart-space-intelligence/hub.html#voice-title) · [现场演示](https://ese5180.github.io/f26-t03-smart-space-intelligence/demo.html)

### 从麦克风到扬声器

```mermaid
flowchart TD
    N["Audio Node 上传 PCM"] --> W["Python 语音子进程"]
    W --> V["唤醒词与语音断句"]
    V --> A["ASR 生成文字"]
    A --> R{"Hub 规则能否处理？"}
    R -->|能| S["按规则处理"]
    R -->|需进一步理解| L["本地 Qwen3.5 理解或回复"]
    S --> C["Hub 执行动作并组织回复"]
    L --> C
    C --> T["TTS 生成 PCM 或读取缓存"]
    T --> P["Audio Node 播放"]
```

| 阶段 | 项目实现 |
| --- | --- |
| **接收 PCM** | `VoiceService` 在演示配置下选择 `NodeLink`。它读取 USB 串口、解析帧并把麦克风 PCM 交给 Hub。无线模式用 `GatewayLink` 接入网关，并把收到的 ADPCM 解码成 PCM |
| **唤醒、断句、回声处理** | Hub 把音频交给 Python 语音子进程 `worker.py`。用 sherpa-onnx 的 **Zipformer 中英唤醒词模型**识别“你好小i”或“Hi S2I”，用 **Silero VAD** 判断语音边界。扬声器播音时，Hub 将即将播放的 PCM 作为参考送给 **WebRTC AEC3**，减弱麦克风录到的自身声音，并继续监听唤醒或打断 |
| **语音转文字（ASR）** | Worker 将 16 kHz、有符号 16 位小端 PCM 转为归一化的浮点波形，识别后把文字和语言等信息发回 Hub。最终演示记录使用 **Qwen3-ASR-0.6B int8** 在 CPU 上识别。代码也支持 GPU 版和 **SenseVoice Small** 备选 |
| **理解与决策** | Hub 先看规则能否处理，例如明确的求助、平安回应或常见控制指令。未覆盖的请求在启用模型时，可交给本地 **Qwen3.5-4B** 做意图判断、使用房间信息和对话历史组织回复 |
| **文字转语音（TTS）** | 常用问询和回复提前合成并缓存，动态回复可用 **Qwen3-TTS** 生成。最终演示记录的自然语音模型是 **1.7B CustomVoice**，代码提供 **Kokoro-82M** CPU 路径。合成音频转成 16 kHz、16 位单声道 PCM，分块发回 Audio Node 播放。USB 传 PCM，无线路径下发前由 Hub 编码成 ADPCM |

语音子进程由 `WorkerClient` 启动，使用本机回环连接收发 PCM、识别结果和合成片段。网页是 Hub 的配置与展示界面，模型加载和推理由 PC 上的后端进程负责。 [USB 与网关链路选择](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/service.py#L295-L321) · [语音子进程](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/worker_client.py#L327-L375) · [麦克风与回声参考](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/service.py#L541-L559) · [ASR 模型选择与转写](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/worker.py#L448-L491) · [识别结果回传](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/worker.py#L669-L688) · [回复合成与分块回放](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/service.py#L743-L790) · [无线下行编码](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/gateway_link.py#L199-L213)

### 为什么可以讲成本地语音 Agent

Hub 可以结合当前房间状态和近期对话理解后续要求。语言模型通过本机兼容 OpenAI 的 `/v1/chat/completions` 接口接收转写文本及上下文，按 JSON Schema 返回 `intent`、设备参数和要播报的 `say`。Hub 再校验颜色、亮度等字段，通过已定义的逻辑执行动作。比如识别到改灯请求，`VoiceService.lights()` 更新灯光场景，随后播报结果。遇到跌倒问询，固定规则优先判断明确求助和“我没事”。模糊情况可以让模型辅助理解，结束问询仍依据 Hub 的规则与状态。 [模型请求与结果校验](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/brain.py#L158-L219) · [房间状态与对话历史](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/service.py#L838-L876) · [灯光动作](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/service.py#L975-L1004) · [跌倒问询判定](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/assistant.py#L1873-L1910)

### 本地部署与资源管理

- **推理后端。** Windows 安装包自带 Python、语音模型、**Qwen3.5-4B（Q4_K_M GGUF）**与 llama.cpp 的 `llama-server`。Hub 按需启动模型服务，监听在 `127.0.0.1`。开发配置也支持连接本机 LM Studio。项目网站的完整安装包内已包含模型，安装后可以在本机完成语音推理。 [Windows 安装包说明](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/README.md#L13-L17) · [本机服务启动代码](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/llamaserver.py#L277-L296) · [后端选择](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/service.py#L501-L510)
- **延迟和资源。** 常用短句优先用缓存，动态语音按生成进度交给播放链路。性能模式让模型保持加载，节能模式按需唤起、空闲后释放显存。网站记录了 RTX 5080 Laptop GPU 上五轮演示，播报期间观察到的**整卡显存峰值为 5,129 MiB**，约一分钟空闲后降到约 **754 MiB**。这是演示机器整卡的观测值。 [缓存与分块回复](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/service.py#L743-L790) · [模型加载策略](https://github.com/ese5180/f26-t03-smart-space-intelligence/blob/4fe4069e02b9b76b587ba534e6d3541fa2f3950b/software/hub/s2i_hub/voice/service.py#L327-L347) · [网站显存实测](https://ese5180.github.io/f26-t03-smart-space-intelligence/hub.html#voice-title)

面试时可把贡献接起来讲：“我负责 Audio Node 的麦克风采集、音频传输和 I²S 回放验证。团队在电脑 Hub 上接入本地语音模型，把我这边送上来的 PCM 转写成文字，先用规则处理求助等关键事件，再让本地千问理解其他请求。Hub 能把识别出的灯光意图变成真正的设备动作，也能把回复合成 PCM 发回扬声器。”



# BeagleY-AI 手册：AI、Python 与硬件项目实用指南


## 第一章 • 简介

### 1.1 BeagleY-AI 单板计算机 (SBC)

BeagleY-AI 是一款低成本、开源且功能强大的 64 位四核单板计算机，配备 GPU、DSP 以及视觉/深度学习 AI 加速器，专为开发者和创客设计。它由 BeagleBoard.org 基金会开发，旨在满足专业开发者和教育环境的需求。它价格实惠、易于使用，消除了创新的障碍。开发者可以不受限制地深入探索课程或将实际应用推向极限。

有关 BeagleY-AI 的更多信息，包括详细规格、文档和入门资源，请访问官方网站 beagleboard.org。

该板由 Debian Linux 操作系统控制，其中包含一个内置开发环境。这使得 AI 应用程序能够在专用的 4 TOPS 协处理器上无缝运行，同时使用 800 MHz 微控制器处理实时 I/O 任务。

BeagleY-AI 基于德州仪器 AM67A Arm 架构视觉处理器。它具有一个 1.4 GHz 的四核 64 位 Arm® Cortex®-A53 CPU 子系统、两个通用 C7x DSP（每个具有矩阵乘法加速器 (MMA)，可提供 4 TOPS）、用于低延迟 I/O 和控制的 Arm Cortex-R5 子系统、一个 50 GFLOP GPU、视频和视觉加速器以及其他专用处理能力。

在本章中，你将了解 BeagleY-AI 板的基本特性和硬件细节。并与流行的 Raspberry Pi 5 计算机进行了比较，两者具有非常相似的板布局和功能。在本书的其余章节中，你将学习如何安装操作系统、如何远程访问 BeagleY-AI 板、如何创建在板上运行的 Python 程序，以及如何使用 GPIO、SPI、UART、I²C 等外设端口创建纯软件和基于硬件的项目。

### 1.2 BeagleY-AI 特性

该板具有以下特性：

| 特性 | 描述 |
| :--- | :--- |
| 处理器 | 德州仪器 AM67A，四核 64 位 Arm® Cortex®-A53 @1.4 GHz，多核包括 Arm/GPU 处理器、DSP 和视觉/深度学习加速器 |
| 内存 | 4GB LPDDR4 |
| Wi-Fi | Beagleboard BM3301, 802.11ax |
| 蓝牙 | 低功耗蓝牙 5.4 (BLE) |
| USB 端口 | 4 个 USB 3.0 端口 (5Gbps 共享) + 支持设备模式的 USB 2.0 Type-C 端口 |
| 以太网 | 千兆以太网，支持 PoE+（需要单独的 PoE HAT） |
| 摄像头/显示器 | 2 个 4 通道 MIPI 摄像头连接器（一个连接器复用 DSI 功能） |
| 显示输出 | 1 个 HDMI 显示器，1 个 OLDI 显示器，1 个 DSI MIPI 显示器 |
| 实时时钟 (RTC) | 支持外部纽扣电池以在断电时保持时间 |
| 调试 UART | 1 个 3 针调试 UART |
| 电源 | 通过 USB-C 的 5 V/3 A 直流电源 |
| 电源按钮 | 包含开/关 |
| PCIe 接口 | PCI-Express® Gen3 x 1 接口，用于快速外设（需要单独的 M.2 HAT 或其他适配器） |
| 扩展连接器 | 40 针排针 |
| 风扇连接器 | 1 个 4 针风扇连接器，支持 PWM 控制和风扇转速测量 |
| 存储 | microSD 卡插槽，支持 UHS-1 |
| Tag Connect | 1 个 JTAG，1 个外部 PMIC 编程端口 |

表 1.1：BeagleY-AI 特性

AM67A 可扩展处理器系列基于演进的 Jacinto™ 7 架构，面向智能视觉摄像头和通用计算应用。AM67A 处理器系列专为工厂自动化、楼宇自动化、人机界面、安防系统、测试与测量、机器人、工业 PC 和其他市场中广泛的成本敏感型高性能计算应用而设计。

有关 AM67A 处理器的更多信息，请访问：https://www.ti.com/product/AM67A

### 1.3 BeagleY-AI 板组件布局

**正面视图**

图 1.1 显示了板正面的组件。从板的右上角开始向左移动，我们可以看到以下组件：

- 4 针外部风扇连接器
- AM67A 处理器
- 40 针扩展排针
- 4 GB LPDDR4 内存
- BM3301 WiFi (802.1ax) + BLE (v5.4)
- BM3301 天线
- PCIe 端口 (Gen 3)
- 电源开/关按钮
- 双色 LED
- 电源管理 IC
- USB-C 电源和 USB-2 端口
- microHDMI 显示器端口
- 3 针 UART 调试端口
- 4 通道 MIPI CSI 连接器
- 4 通道 MIPI DSI/CSI 连接器
- 以太网供电端口 (PoE)
- 千兆以太网端口
- 2 个 USB-3 (5 Gbps) 端口
- 2 个 USB-3 (5 Gbps) 端口

![](img/639a9ec763462a511fb3f632bf5f740d_12_0.png)

**背面视图**

图 1.2 显示了板背面的组件，包括以下内容：

- JTAG SoC 调试连接器
- JTAG PMIC 调试连接器
- OLDI 显示器连接器
- microSD 卡适配器

![](img/639a9ec763462a511fb3f632bf5f740d_13_0.png)

图 1.2 BeagleY-AI 背面视图。

### 1.4 与 Raspberry Pi 5 的比较

图 1.3 显示了 BeagleY-AI 板和 Raspberry Pi 5 板的正面视图。两块板在尺寸和大多数组件布局上看起来完全相同。表 1.2 显示了 BeagleY-AI 和 Raspberry Pi 5 的比较。

![](img/639a9ec763462a511fb3f632bf5f740d_13_1.png)

图 1.3 BeagleY-AI 和 Raspberry Pi 5。

| 特性 | BeagleY-AI | Raspberry Pi 5 |
| :--- | :--- | :--- |
| CPU | AM67A, 四核 64 位, Cortex-A53 1.4GHz | BCM2712, 四核 64 位 Cortex-A76 2.4GHz |
| 内存 | 4GB | 2GB, 4GB, 8GB |
| R5 核心 | 有 | 无 |
| microHDMI | 1 | 2 |
| USB-3 端口 (5Gbps) | 4 | 2 |
| USB-2 端口 (480Mbps) | 1 | 2 |
| 显示支持 | 3x (1x HDMI, 1x OLDI, 1x DSI) | 2x HDMI |
| 图形处理单元 | IMG-BXS-4-64 | Videocore VII |
| 双 C7x DSP 带矩阵乘法累加器 (4 TOPS), NPU | 1 | |
| CSI/DSI 端口 | 1 | 0 |
| 视频编码/解码 | 1 | 无 |
| CSI 端口 | 2 | 2 |
| 风扇连接器 | 1 | 1 |
| UART 连接器 | 1 | 1 |
| PCIe 端口 | 1 | 1 |
| microSD 卡插槽 | 1 | 1 |
| 40 针 GPIO 排针 | 1 | 1 |
| 以太网端口 (千兆) | 1 | 1 |
| 电源按钮 | 1 | 1 |
| WiFi + BLE | 1 | 1 |

表 1.2 BeagleY-AI 和 Raspberry Pi 5 的比较

### 1.5 优缺点

**优点：**

- **AI 性能**：双 C7x DSP 和 MMA 提供高达 4 TOPS 的性能，使其非常适合深度学习任务。
- **连接性**：配备 USB 3.0、千兆以太网、Wi-Fi 6 和蓝牙 5.4，该板为各种应用提供了良好的支持。
- **可扩展性**：PCIe Gen3 x1 连接器和 40 针 GPIO 排针提供了显著的自定义选项。
- **开源硬件**：用户可以访问和修改所有硬件设计文件，促进创新和适应。
- **工业级组件**：使用德州仪器硬件确保了可靠性和长期支持，使其适用于开发和部署。

**缺点：**

- **CPU 性能**：1.4 GHz 四核 Cortex-A53 与较新的 SBC 相比表现平平。
- **内存限制**：4 GB LPDDR4 内存可能不足以满足所有应用。
- **软件缺口**：一些 AI 功能和工具未得到完全支持，限制了该板的开箱即用能力。
- **热量管理**：该板在负载下运行时会发热，虽然它是无风扇的，但一些用户可能更喜欢主动冷却。

## 第二章 • 安装操作系统

### 2.1 概述

在使用 BeagleY-AI SBC 板之前，必须在 microSD 卡上安装兼容的操作系统。在本章中，你将学习如何在空白 microSD 卡上安装 BeagleY-AI Debian 操作系统。本章还提供了如何远程访问该板的详细信息。

### 2.2 操作系统的安装

在安装操作系统之前，请确保你拥有以下物品：

- 5 V 3 A 电源
- 32 GB microSD 卡
- 启动镜像（操作系统软件镜像）

#### 使用 bb-imager

你可以使用 bb-imager 将操作系统安装到 SD 卡上。步骤如下：

- 从以下链接下载并安装适用于你操作系统的 bb-imager：[https://beagley-ai.beagleboard.io/bb-imager/](https://beagley-ai.beagleboard.io/bb-imager/)
- 点击启动 bb-imager。你应该会看到一个类似于图 2.1 所示的屏幕。

![](img/639a9ec763462a511fb3f632bf5f740d_16_0.png)

图 2.1 bb-imager 屏幕。

- 选择 **BeagleY-AI** 作为设备（图 2.2）

## 第2章 • 安装操作系统

![](img/639a9ec763462a511fb3f632bf5f740d_17_0.png)

图 2.2 输入详细信息。

- 如图 2.3 所示，选择操作系统为 **BeagleY-AI Debian XFCE（推荐）**。

![](img/639a9ec763462a511fb3f632bf5f740d_17_1.png)

图 2.3 选择操作系统。

- 选择你的 SD 卡存储，然后点击 **下一步**。
- 点击 **编辑设置**，输入你选择的用户名、密码、Wi-Fi SSID、Wi-Fi 密码和时区（图 2.4）。

![](img/639a9ec763462a511fb3f632bf5f740d_18_0.png)

图 2.4 编辑设置。

- 点击 **服务**，确保 **启用 SSH** 和 **使用密码认证** 已被勾选。
- 点击 **保存**，然后在 **是否要应用操作系统自定义设置？** 屏幕上点击 **是**。
- 点击 **是** 以确认 SD 卡上的所有现有数据将被删除，并继续将操作系统镜像写入 SD 卡。等待写入和验证过程完成。
- 从 PC 上取下 microSD 卡适配器，并将 microSD 卡插入 BeagleY-AI 上的插槽，如图 2.5 所示。
- 将显示器连接到 BeagleY-AI 板的 micro HDMI 端口。
- 将键盘和鼠标连接到 USB-3 端口。
- 将 5V 3A 电源连接到 BeagleY-AI 的 USB-C 电源端口。
- 图 2.11 展示了一个典型的带显示器的设置。

![](img/639a9ec763462a511fb3f632bf5f740d_19_0.png)

图 2.5 典型设置（BeagleBoard.org）。

- 过一会儿，你应该会看到绿色的 LED 心跳灯和如图 2.6 所示的 GUI 桌面。请注意，这可能需要几分钟时间。

### 2.3 连接到 Wi-Fi

按照以下步骤连接到 Wi-Fi 网络：

- 点击屏幕右上角的无线图标。
- 将显示 Wi-Fi 网络列表。
- 点击 **连接** 以连接到你的网络并输入密码。
- 点击 **提交**（图 2.6）。

![](img/639a9ec763462a511fb3f632bf5f740d_20_0.png)

图 2.6 点击提交。

- 短暂等待后，你的 BeagleY-AI 将连接到你的 Wi-Fi。点击 **关闭** 退出窗口。你应该会看到 Wi-Fi 图标变为绿色，表示连接成功。

你可以按如下方式显示连接的 IP 地址：

- 点击 **应用程序**，然后点击 **终端模拟器**。
- 在终端中，输入以下命令：

    sudo ifconfig

- 你应该会在 wlan0 下看到你的 IP 地址。在作者的设置中，IP 地址是 192.168.1.127（见图 2.7）。

![](img/639a9ec763462a511fb3f632bf5f740d_21_0.png)

图 2.7 命令 ifconfig（显示了部分内容）。

### 2.4 从 PC 访问你的 BeagleY-AI 控制台 – PuTTY 程序

在许多应用中，你可能希望通过 Wi-Fi 链接从 PC 访问你的 BeagleY-AI。这可以使用 PC 上的终端模拟器程序来完成。作者为此使用流行的 PuTTY。你可以从以下网站下载 PuTTY：

https://www.putty.org

- PuTTY 是一个独立程序，无需安装。只需双击即可运行。你应该会看到如图 2.8 所示的 PuTTY 启动屏幕。

![](img/639a9ec763462a511fb3f632bf5f740d_22_0.png)

图 2.8 PuTTY 启动屏幕。

- 确保连接类型为 SSH，并输入你的 BeagleY-AI 的 IP 地址。你可以通过输入前面所示的命令 **ifconfig** 来获取 IP 地址。
- 输入 IP 地址并选择 **SSH** 后，在 PuTTY 中点击 **打开**。
- 首次运行 PuTTY 时，你可能会收到安全消息。点击 **是** 接受此安全警报。
- 然后系统会提示你输入 BeagleY-AI 的用户名和密码（这些是在安装操作系统时在 **sysconf.txt** 文件中输入的）。你现在可以通过 PC 输入所有基于控制台的命令。图 2.9 显示了使用默认屏幕设置的 PuTTY 屏幕。

![](img/639a9ec763462a511fb3f632bf5f740d_23_0.png)

图 2.9 使用默认设置的 PuTTY 屏幕。

- 要更改密码，请输入以下命令：

    passwd

- 要重启 BeagleY-AI，请输入以下命令：

    sudo reboot

- 要关闭 BeagleY-AI，请输入以下命令。切勿通过拔掉电源线来关机，因为这可能导致文件损坏或丢失：

    sudo shutdown -h now

#### 2.4.1 配置 PuTTY

默认情况下，**PuTTY** 屏幕背景为黑色，前景字符为白色。作者更喜欢白色背景和黑色前景字符，并将字体大小设置为 12 点加粗。建议你保存设置，以便下次使用 PuTTY 时可用。按照以下步骤配置 PuTTY 以获得所需的设置：

- 重启 PuTTY。
- 选择 **SSH** 并输入树莓派的 IP 地址。
- 在 **窗口** 下点击 **颜色**。
- 将 **默认前景** 和 **默认加粗前景** 颜色设置为黑色（红:0，绿:0，蓝:0）。
- 将 **默认背景** 和 **默认加粗背景** 设置为白色（红:255，绿:255，蓝:255）。
- 将 **光标文本** 和 **光标颜色** 设置为黑色（红:0，绿:0，蓝:0）。
- 在 **窗口** 下选择 **外观**，并在 **字体设置** 中点击 **更改**。将字体设置为 **加粗 12**。
- 选择 **会话**，为会话命名（例如 MyZero），然后点击 **保存**。
- 点击 **打开** 以使用保存的配置打开 **PuTTY** 会话。
- 下次重新启动 **PuTTY** 时，选择保存的会话并点击 **加载**，然后点击 **打开**，即可使用保存的配置启动会话。

图 2.10 显示了白色背景上黑色加粗字符的 PuTTY 屏幕。在此示例中，PuTTY 会话被命名为 beagle。

![](img/639a9ec763462a511fb3f632bf5f740d_24_0.png)

*图 2.10 白色背景和黑色字符的 PuTTY 屏幕。*

### 2.5 BeagleY-AI CPU 温度

没有散热片的情况下，BeagleY-AI 在空闲时通常会升温到约 58 - 60°C。当 4 个核心在复杂操作中运行时，CPU 温度可能接近 70°C。建议使用散热片或主动冷却器（如树莓派 5 主动冷却器）来帮助降低设备温度，尤其是在 CPU 密集型任务期间。

可以通过输入以下命令来显示 CPU 温度。如下例所示，温度单位为毫摄氏度。在这种情况下，CPU 温度是在板子启动后不久测量的，为 48.819°C：

```
beagle@beagle:~ $ cat /sys/devices/virtual/thermal/thermal_zone[0-2]/temp

47697
48146
48819
beagle@beagle:~ $
```

## 第3章 • 使用控制台命令

### 3.1 概述

BeagleY-AI 基于 Linux 操作系统的某个版本，Linux 是当今最流行的操作系统之一。Linux 与其他操作系统（如 Windows 和 UNIX）有相似之处，是一个基于 UNIX 的开源系统，自 1991 年以来由多家公司协作开发。总的来说，Linux 比某些其他操作系统（如 Windows）更难管理，但提供了更多的灵活性和配置选项。Linux 操作系统有几个流行的版本，如 Debian、Ubuntu、Red Hat、Fedora 等。

Linux 命令是基于文本的。在本章中，你将了解一些有用的 Linux 命令，并了解如何使用这些命令来管理你的 BeagleY-AI。

控制台命令可以使用 PuTTY 终端模拟器输入（如前一章所述），也可以使用 GUI 桌面中的终端模拟器应用程序输入。

### 3.2 命令提示符

假设你的用户名是 **beagle**，登录 BeagleY-AI 后，你将看到以下提示符，系统在此等待你输入命令：

```
beagle@beagle: ~$
```

这里，~ 字符表示你当前在默认目录中。

### 3.3 有用的控制台命令

在本节中，你将学习一些有用的控制台命令，并为每个命令提供示例。**在本章中，为清晰起见，用户输入的命令以粗体显示。** 同样，重要的是提醒你，所有命令都必须以 Enter 键结束。

#### 3.3.1 系统和用户信息

这些命令很有用，因为它们提供有关系统的信息。命令 **cat /proc/cpuinfo** 显示有关处理器的信息（命令 **cat** 显示文件的内容，在此示例中，它显示 **/proc/cpuinfo** 文件的内容）。图 3.1 显示了一个示例显示，这里只显示了部分内容。

#### 3.3.2 一些有用的命令

Beagle-Y AI 手册

```
beagle@beagle:~$ cat /proc/cpuinfo
processor	: 0
BogoMIPS	: 400.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 1
BogoMIPS	: 400.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 2
BogoMIPS	: 400.00
Features	: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer	: 0x41
CPU architecture: 8
CPU variant	: 0x0
CPU part	: 0xd03
CPU revision	: 4

processor	: 3
```

图 3.1 命令：`cat /proc/cpuinfo`（显示了部分内容）。

命令 **uname -s** 显示操作系统内核名称，即 Linux。命令 **uname -a** 显示关于内核和操作系统的完整详细信息。示例如图 3.2 所示。

```
beagle@beagle:~$ uname -a
Linux beagle 6.1.83-ti-arm64-r63 #1bookworm SMP PREEMPT_DYNAMIC Wed Jul 10 23:0:56 UTC 2024 aarch64 GNU/Linux
beagle@beagle:~$ █
```

图 3.2 命令：**uname -a**。

命令 **cat /proc/meminfo** 显示 BeagleY-AI 上的内存信息，例如命令执行时的总内存和可用内存。图 3.3 显示了一个示例，此处仅显示了部分内容。

```
beagle@beagle:~$ cat /proc/meminfo
MemTotal:        3883876 kB
MemFree:         2566148 kB
MemAvailable:    3027204 kB
Buffers:           30508 kB
Cached:           540800 kB
SwapCached:            0 kB
Active:          1034332 kB
Inactive:          96644 kB
Active(anon):     561736 kB
Inactive(anon):        0 kB
Active(file):     472596 kB
Inactive(file):    96644 kB
Unevictable:          64 kB
Mlocked:              64 kB
SwapTotal:       4194300 kB
SwapFree:        4194300 kB
Zswap:                0 kB
Zswapped:             0 kB
Dirty:                8 kB
Writeback:             0 kB
AnonPages:        544692 kB
Mapped:           293488 kB
Shmem:              2060 kB
KReclaimable:      47144 kB
Slab:              93992 kB
SReclaimable:      47144 kB
SUnreclaim:        46848 kB
```

图 3.3 命令：cat /proc/meminfo（显示了部分内容）。

命令 **whoami** 显示当前用户的名称。在此例中，显示当前用户为 **beagle**。

可以使用命令 **useradd** 向你的 BeagleY-AI 添加新用户。在图 3.5 的示例中，添加了一个名为 **Jane** 的用户。可以使用 **passwd** 命令后跟用户名来为新用户设置密码。在图 3.4 中，用户 Jane 的密码被设置为 **mypassword**（出于安全原因未显示）。请注意，**useradd** 和 **passwd** 命令都需要特权，因此在这些命令前必须输入关键字 **sudo**。请注意，**-m** 选项会为新用户创建一个主目录。

```
beagle@beagle:~$ sudo useradd -m Jane
beagle@beagle:~$ sudo passwd Jane
New password:
Retype new password:
passwd: password updated successfully
beagle@beagle:~$ █
```

图 3.4 命令：useradd 和 passwd。

你可以通过指定用户名和密码来登录新用户账户。你可以输入命令 **exit** 从新账户注销。

命令 **sudo apt-get upgrade** 用于升级系统上的所有软件包。

要显示默认主目录，请输入：

```
beagle@beagle: ~$ pwd
/home/beagle
beagle@beagle: ~$
```

要显示目录结构，请输入命令 **ls /**（图 3.5）：

```
beagle@beagle:~$ ls /
bin   data  etc   lib         media  opt   root  sbin  sys  usr
boot  dev   home  lost+found  mnt    proc  run   srv   tmp  var
beagle@beagle:~$
```

*图 3.5 目录中的文件。*

要显示工作目录中的子目录和文件，请输入 **ls**（图 3.6）

```
beagle@beagle:~$ ls
Desktop    Downloads  Pictures  Templates  led.py
Documents  Music      Public    Videos
beagle@beagle:~$
```

*图 3.6 主目录中的文件。*

请注意，子目录显示为蓝色，文件显示为黑色。

命令 **ls** 可以接受多个参数。下面给出一些示例。

以单行显示子目录和文件（图 3.7）。

```
beagle@beagle:~$ ls -1
Desktop
Documents
Downloads
Music
Pictures
Public
Templates
Videos
led.py
beagle@beagle:~$
```

*图 3.7 单行显示文件。*

要显示文件类型，请输入命令 **ls -F**。请注意，目录名称后有一个 "/"，可执行文件名称后有一个 "*" 字符：

要列出以逗号分隔的文件名，请输入命令 **ls -m**。

你可以混合使用参数，如图 3.8 所示。

```
beagle@beagle:~$ ls -m -F
Desktop/, Documents/, Downloads/, Music/, Pictures/, Public/, Templates/, Videos/, led.py
beagle@beagle:~$ █
```

图 3.8 混合使用参数。

使用命令 **mkdir** 后跟子目录名称来创建子目录。

命令 **find** 用于搜索文件，并输出包含该文件的所有目录列表。例如，命令 **find / -name myfile.txt** 在默认文件夹中搜索文件 **myfile.txt**。

##### 文件权限

与 **ls** 命令一起使用的一个重要参数是 **-l**（小写字母 l），它显示文件权限（图 3.9）、文件大小以及最后修改时间。在下面的示例中，每一行对应一个目录或文件。从右向左读，目录或文件的名称在右侧。目录或文件的创建日期在其名称的左侧。接下来是大小，以字节为单位。每行开头的字符表示权限，即谁被允许使用或修改该文件或目录。

```
beagle@beagle:~$ ls -l
total 36
drwxr-xr-x 2 beagle beagle 4096 Sep  4 08:56 Desktop
drwxr-xr-x 2 beagle beagle 4096 Sep  4 08:56 Documents
drwxr-xr-x 2 beagle beagle 4096 Sep  4 08:56 Downloads
drwxr-xr-x 2 beagle beagle 4096 Sep  4 08:56 Music
drwxr-xr-x 2 beagle beagle 4096 Sep  4 08:56 Pictures
drwxr-xr-x 2 beagle beagle 4096 Sep  4 08:56 Public
drwxr-xr-x 2 beagle beagle 4096 Sep  4 08:56 Templates
drwxr-xr-x 2 beagle beagle 4096 Sep  4 08:56 Videos
-rw-r--r-- 1 beagle beagle  119 Oct  9 22:52 led.py
beagle@beagle:~$ █
```

图 3.9 命令 **ls -l**。

权限分为 3 类：

- 用户（或所有者、创建者）可以做什么——称为 **user**。
- 组所有者（同一组中的成员）可以做什么——**group**。
- 其他所有人可以做什么——称为 **world**。

在图 3.9 的示例中，第一个单词 **beagle** 显示了文件（或目录）的用户是谁，第二个单词 **beagle** 显示了拥有该文件的组名。在此示例中，用户和组名都是 **beagle**。

可以通过将字符分解为四个部分来分析权限：文件类型、用户、组和其他人。文件的第一个字符是 "-"，目录的第一个字符是 "d"。接下来是用户、组和其他人的权限。权限如下：

- 读权限 (r)：打开和读取文件或列出目录的权限。
- 写权限 (w)：修改文件，或在目录中删除或创建文件的权限。
- 执行权限 (x)：执行文件（适用于可执行文件）或进入目录的权限。

三个字母 **rwx** 作为一个组使用；如果没有分配权限，则使用 "-" 字符。

例如，考虑 **Music** 目录，其权限代码如下：

```
drwxr-xr-x 翻译为：

d:          这是一个目录。
rwx:        用户（所有者）可以读、写和执行。
r-x:        组可以读和执行，但不能写（例如，创建或删除）。
r-x:        其他人（所有人）可以读和执行，但不能写。
```

**chmod** 命令用于更改文件权限。在详细介绍如何更改权限之前，让我们先看看 **chmod** 中有哪些可用于更改文件权限的参数。

可用于更改文件权限的参数如下。我们可以使用这些参数来添加/删除权限或显式设置权限。重要的是要认识到，如果我们显式设置权限，那么命令中任何未指定的权限都将被撤销：

```
u:          用户（或所有者）
g:          组
o:          其他（其他人）
a:          所有

+:          添加
-:          移除
=:          设置

r:          读
w:          写
x:          执行
```

要更改文件的权限，我们输入 **chmod** 命令，后跟字母 **u,g,o** 或 **a** 来选择用户对象，再跟 +,- 或 = 来选择更改类型，最后跟上文件名。在此示例中，为了演示，在主目录下创建了一个名为 **led.py** 的文件。**led.py** 文件具有用户的读写权限。

我们将更改权限，使用户对此文件没有读取权限：

```
beagle@beagle: ~$ chmod u-r led.py
beagle@beagle: ~$ ls -lh
```

结果如图 3.10 所示。

```
beagle@beagle:~$ chmod u-r led.py
beagle@beagle:~$
beagle@beagle:~$ ls -lh
total 36K
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Desktop
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Documents
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Downloads
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Music
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Pictures
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Public
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Templates
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Videos
--w-r--r-- 1 beagle beagle  119 Oct  9 22:52 led.py
beagle@beagle:~$ █
```

*图 3.10 **led.py** 的文件权限。*

请注意，如果您现在尝试使用 **cat** 命令显示文件 **led.py** 的内容，您将收到错误消息：

```
beagle@beagle: ~$ cat led.py
cat: led.py: Permission denied
beagle@beagle: ~$
```

可以使用以下命令移除文件的所有权限（图 3.11）：

```
pi@raspberrypi: ~$ chmod a= led.py
```

```
beagle@beagle:~$ chmod a= led.py
beagle@beagle:~$ ls -lh
total 36K
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Desktop
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Documents
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Downloads
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Music
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Pictures
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Public
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Templates
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Videos
---------- 1 beagle beagle  119 Oct  9 22:52 led.py
beagle@beagle:~$ █
```

*图 3.11 移除所有权限。*

在下面的示例中，为文件 **led.py** 赋予了 **rwx** 用户权限：

```
beagle@beagle: ~$ chmod u+rwx led.py
```

图 3.12 显示了文件 led.py 的新权限。

```
beagle@beagle:~$ chmod u+rwx led.py
beagle@beagle:~$ ls -lh
total 36K
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Desktop
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Documents
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Downloads
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Music
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Pictures
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Public
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Templates
drwxr-xr-x 2 beagle beagle 4.0K Sep  4 08:56 Videos
-rwx------ 1 beagle beagle  119 Oct  9 22:52 led.py
beagle@beagle:~$
```

*图 3.12 文件 **led.py** 的新权限。*

要更改工作目录，使用命令 **cd**。在下面的示例中，我们将工作目录更改为 **Music**：

```
beagle@beagle: ~$ cd /home/pi/Music
beagle@beagle: ~/Music $
```

要返回上一级目录，即返回到默认工作目录：

```
beagle@beagle: ~/Music $ cd ..
beagle: ~$
```

要将工作目录更改为 **Music**，您也可以输入命令：

```
beagle@beagle: ~$ cd ~/Music
beagle@beagle: ~/Music $
```

要返回默认工作目录，您可以输入：

```
beagle@beagle: ~/Music $ cd ~
beagle@beagle: ~$
```

要查找有关文件的更多信息，可以使用 **file** 命令。例如：

```
beagle@beagle: ~$ file led.py
led.py: Python script,  ASCII text executable
beagle@beagle: ~$
```

要显示有关如何使用命令的信息，可以使用 **man** 命令。图 3.13 显示了获取有关使用 **mkdir** 命令帮助的示例。按 **q** 退出 man 菜单。

![](img/639a9ec763462a511fb3f632bf5f740d_34_0.png)

*图 3.13 mkdir 命令帮助（显示了部分内容）。*

##### 帮助

命令 **man** 通常提供有关如何使用命令的多页信息。您可以输入 **q** 退出 **man** 命令并返回到操作系统提示符。

命令 **less** 可用于一次显示一页长列表。使用上下箭头键，我们可以在页面之间移动。下面给出一个示例。输入 **q** 退出：

```
beagle@beagle: ~$ man ls | less
<显示有关使用 ls 命令的帮助>
beagle@beagle: ~$
```

##### 日期和时间

要显示当前日期和时间，使用 **date** 命令。例如：

```
beagle@beagle: ~$ date
Thu Oct 10 10:01:20 UTC 2024
beagle@beagle: ~$
```

##### 复制文件

要复制文件，使用 **cp** 命令。在下面的示例中，创建了文件 **led.py** 的副本，并将新文件命名为 **test.txt**：

```
beagle@beagle: ~$ cp led.py test.py
beagle@beagle: ~$
```

##### 通配符

您可以使用通配符来选择具有相似特征的多个文件，例如具有相同文件扩展名的文件。字符 * 用于匹配任意数量的字符。类似地，字符 ? 用于匹配任意单个字符。在下面的示例中，列出了所有扩展名为 .txt 的文件：

```
beagle@beagle: ~$ ls *.py
led.py  test.py
beagle@beagle: ~$
```

通配符 [a-z] 可用于匹配指定字符范围内的任何单个字符。下面给出一个示例，它匹配任何以字母 o、p、q、r、s 或 t 开头且扩展名为 .py 的文件：

```
beagle@beagle: ~$ ls [o-t]*.py
test.py
beagle@beagle: ~$
```

##### 重命名文件

您可以使用 mv 命令重命名文件。在下面的示例中，文件 test.py 的名称更改为 test2.py：

```
beagle@beagle: ~$ mv test.py test2.py
beagle@beagle: ~$
```

##### 删除文件

命令 rm 可用于移除（删除）文件。在下面的示例中，删除了文件 test2.txt：

```
beagle@beagle: ~$ rm test2.py
beagle@beagle: ~$
```

参数 -v 可用于在移除文件时显示消息。此外，参数 -i 在移除文件前会请求确认。通常，这两个参数一起使用为 -vi。下面给出一个示例：

```
beagle@beagle: ~$ rm -vi test2.py
rm: remove regular file 'test2.py'? y
removed 'test2.py'
beagle@beagle: ~$
```

##### 文件排序

命令 sort 以升序显示文件的内容。此命令的一般格式为：

```
sort <options> <filename>
```

有效选项为：

| 选项 | 描述 |
| -u | 从输出中移除重复项 |
| -r | 以降序对输出进行排序 |
| -o | 将排序后的输出写入文件 |

##### 字数统计

命令 **wc** <filename> 显示文件中的字数。

##### 文件差异

命令 **diff** <file1> <file2> 逐行显示两个文件之间的差异。

##### 移除目录

可以使用 **rmdir** 命令移除目录：

```
beagle@beagle: ~$ rmdir Music
beagle@beagle: ~$
```

##### 重定向输出

大于号 > 可用于将命令的输出重定向到文件。例如，我们可以将 **ls** 命令的输出重定向到名为 **lstest.txt** 的文件：

```
beagle@beagle: ~$ ls > lstest.txt
beagle@beagle: ~$
```

命令 **cat** 可用于显示文件的内容：

```
beagle@beagle: ~$ cat led.py
This is a file
This is line 2
beagle@beagle: ~$
```

使用两个大于号 >> 会将内容添加到文件末尾。

##### 写入屏幕或文件

命令 **echo** 可用于写入屏幕。如果数字和运算符包含在两个括号内，并以 $ 字符开头，则可用于执行简单的数学运算：

```
beagle@beagle: ~$ echo $((5*6))
30
beagle@beagle: ~$
```

命令 echo 也可用于将一行文本写入文件。下面显示了一个示例：

##### 匹配字符串

命令 **grep** 可用于在文件中匹配字符串。下面给出一个示例，假设文件 `lin.dat` 包含一行文本。请注意，匹配的单词以粗体显示：

```
beagle@beagle: ~$ grep line lin.dat
a **line** of text
beagle@beagle: ~$
```

##### Head 和 Tail 命令

命令 **head** 可用于显示文件的前 10 行。该命令的格式如下：

```
beagle@beagle: ~$ head led.py
....................................
....................................
beagle@beagle: ~$
```

类似地，命令 **tail** 用于显示文件的最后 10 行。该命令的格式如下：

```
beagle@beagle: ~$ tail led.py
....................................
....................................
beagle@beagle: ~$
```

命令 **which** 显示可执行程序的位置。例如，可以按如下方式查找 Python 程序的位置：

```
beagle@beagle: ~$ which python
/usr/bin/python
beagle@beagle: ~$
```

##### 超级用户命令

某些命令是特权命令，只有授权用户才能使用。在命令开头插入单词 **sudo**，可以让我们无需以授权用户身份登录即可使用该命令。

##### 我的 BeagleY-AI 上安装了哪些软件

要查明系统上安装了哪些软件，请输入以下命令。你应该会看到几页的显示内容（图 3.14）。

```
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/half-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name                              Version
+++-=================================-=================================-
ii  acl                               2.3.1-3
ii  adduser                           3.134
ii  adwaita-icon-theme                43-1
ii  adwaita-qt:arm64                  1.4.2-3
ii  alsa-utils                        1.2.8-1
ii  apparmor                          3.0.8-3
ii  appstream                         0.16.1-2
ii  apt                               2.6.1
ii  apt-file                          3.3
ii  apt-utils                         2.6.1
ii  aspell                            0.60.8-4+b1
ii  aspell-en                         2020.12.07-0-1
ii  at-spi2-common                    2.46.0-5
ii  at-spi2-core                      2.46.0-5
ii  avahi-daemon                      0.8-10
lines 1-20
```

图 3.14 已安装的软件（显示了部分内容）。

你也可以使用命令 **dpkg** 配合选项 **-s** 来查明某个特定软件包是否已安装在系统上。

如果软件未安装，你会收到类似以下的消息（假设我们正在检查名为 **bbgd** 的软件包是否已安装）：

```
beagle@beagle: ~$ dpkg -s bbgd
dpkg-query: package 'bbgd' is not installed and no information is available
............................................................................
............................................................................
beagle@beagle: ~$
```

#### 3.3.3 BeagleY-AI 上的资源监控

系统监控是管理 BeagleY-AI 使用情况的重要主题。最有用的系统监控命令之一是 **top** 命令，它显示系统资源的当前使用情况，并显示哪些进程正在运行以及它们消耗了多少内存和 CPU 时间。

图 3.15 显示了通过输入以下命令获得的典型系统资源显示（仅显示了部分内容，输入 **q** 退出）：

```
beagle@beagle: ~$ top
beagle@beagle: ~$
```

![](img/639a9ec763462a511fb3f632bf5f740d_39_0.png)

图 3.15 典型的系统资源显示（显示了部分内容）。

图 3.15 中的一些要点总结如下（针对显示的第 1 至 5 行）：

- 系统中总共有 188 个进程。
- 当前，只有一个进程正在运行，187 个进程处于睡眠状态，0 个进程已停止。
- 用户应用程序 (us) 的 CPU 使用百分比为 0.1%。
- 系统应用程序 (sy) 的 CPU 使用百分比为 0.2%。
- 没有需要更高或更低优先级的进程 (ni)。
- 没有进程在等待 I/O 完成 (wa)。
- 没有进程在等待硬件中断 (hi)。
- 没有进程在等待软件中断 (si)。
- 没有为虚拟机监控程序保留的时间 (st)。
- 总可用内存为 3792 字节，其中 866 字节正在使用，2284 字节空闲，797 字节被缓冲区/缓存使用。
- 第 5 行显示了交换空间的使用情况。

进程表给出了加载到系统中的所有进程的以下信息：

- PID：进程 ID 号
- USER：进程的所有者
- PR：进程的优先级
- NI：进程的 nice 值
- VIRT：进程使用的虚拟内存量
- RES：常驻内存的大小
- SHR：进程正在使用的共享内存
- S：进程状态（睡眠、运行、僵尸）
- %CPU：消耗的 CPU 百分比
- %MEM：使用的 RAM 百分比
- TIME+：任务使用的总 CPU 时间
- COMMAND：命令的实际名称

命令 **htop** 与 **top** 命令类似，只是它具有更多功能且更用户友好。

命令 **ps** 可用于列出当前用户使用的所有进程：

```
beagle@beagle: ~$ ps
PID     TTY      TIME CMD
1842    pts/0    00:00:00 bash
3255    pts/0    00:00:00 ps
beagle@beagle
```

命令 **ps -ef** 提供了更多关于系统中运行进程的信息。

##### 终止进程

终止（或停止）进程有许多选项。可以通过指定其 PID 并使用以下命令来终止进程：

```
beagle@beagle: ~$ kill -9 <PID>
```

##### 磁盘（microSD 卡）使用情况

磁盘空闲命令 **df** 可用于显示磁盘使用统计信息。图 3.16 显示了一个示例。选项 **-h** 以人类可读的形式显示。

```
beagle@beagle:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        25G  6.4G   18G  28% /
devtmpfs        1.5G     0  1.5G   0% /dev
tmpfs           1.9G     0  1.9G   0% /dev/shm
tmpfs           759M  1.5M  758M   1% /run
tmpfs           5.0M  8.0K  5.0M   1% /run/lock
/dev/mmcblk1p1  253M   57M  196M  23% /boot/firmware
tmpfs           380M   60K  380M   1% /run/user/1000
beagle@beagle:~$ █
```

*图 3.16 命令：**df -h***

命令 **free** 显示已使用的内存量和可用内存量。

#### 3.3.4 关机

虽然你可以在完成使用 BeagleY-AI 后断开电源，但不建议这样做，因为系统上运行着许多进程，有可能损坏文件系统。最好以有序的方式关闭系统。

以下命令将停止所有进程，确保文件系统安全，然后安全地关闭系统：

```
beagle@beagle: ~$ sudo halt
```

以下命令停止然后重新启动系统：

```
beagle@beagle: ~$ sudo reboot
```

也可以通过输入以下命令来关闭系统并在一段时间后重新启动。如果需要，可以选择显示关机消息：

```
beagle@beagle: ~$ shutdown -r <time> <message>
```

例如，要在凌晨 1:55 关机，请输入：

```
beagle@beagle: ~$ sudo shutdown -h 01:55
```

或输入以下命令立即关机：

```
beagle@beagle: ~$ sudo shutdown now
```

系统将立即关闭电源！

#### 3.3.5 网络

一些有用的网络命令是：

**ifconfig**：检查你的树莓派的 IP 地址。

**iwconfig**：检查 BeagleY-AI 正在使用哪个网络。图 3.17 显示了一个示例。这里，使用的 Wi-Fi 适配器的 SSID 是 BTHub5-6SPN。

```
beagle@beagle:~$ iwconfig
lo         no wireless extensions.

dummy0     no wireless extensions.

eth0       no wireless extensions.

wlan0      IEEE 802.11  ESSID:"BTHub5-6SPN"
           Mode:Managed  Frequency:2.437 GHz  Access Point: B8:BE:F4:AF:57:9C
           Bit Rate=65 Mb/s   Tx-Power=20 dBm
           Retry short limit:7   RTS thr:off   Fragment thr:off
           Power Management:off
           Link Quality=69/70  Signal level=-41 dBm
           Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
           Tx excessive retries:10  Invalid misc:16   Missed beacon:0

SoftAp0    IEEE 802.11  Mode:Master
           Retry short limit:7   RTS thr:off   Fragment thr:off
           Power Management:off

usb0       no wireless extensions.
```

图 3.17 命令 **iwconfig**

**ping**：用于测试网络设备的可用性。示例如图3.18所示。

```
beagle@beagle:~$ ping 192.168.1.127
PING 192.168.1.127 (192.168.1.127) 56(84) bytes of data.
64 bytes from 192.168.1.127: icmp_seq=1 ttl=64 time=0.273 ms
64 bytes from 192.168.1.127: icmp_seq=2 ttl=64 time=0.177 ms
64 bytes from 192.168.1.127: icmp_seq=3 ttl=64 time=0.179 ms
64 bytes from 192.168.1.127: icmp_seq=4 ttl=64 time=0.175 ms
64 bytes from 192.168.1.127: icmp_seq=5 ttl=64 time=0.163 ms
64 bytes from 192.168.1.127: icmp_seq=6 ttl=64 time=0.145 ms
^C
--- 192.168.1.127 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5112ms
rtt min/avg/max/mdev = 0.145/0.185/0.273/0.040 ms
```

*图3.18 命令 **ping***

**wget**：此命令用于从网络下载文件，并将文件保存在当前目录中。

**hostname – I**：显示IP地址。

**iwctl device list**：列出已连接的无线设备（你应该会看到wlan0被列出）。

**iwctl station wlan0 get-networks**：列出可用的Wi-Fi网络（图3.19）。

```
beagle@beagle:~$ iwctl station wlan0 get-networks
                                Available networks
--------------------------------------------------------------------------------
    Network name                Security              Signal
--------------------------------------------------------------------------------
  > BTHub5-6SPN                 psk                   ****
    DIRECT-1F-HP Laser 150nw     psk                   ****
    EE WiFi                      open                  ****
    World Machine                psk                   ****
    The Hotal                    psk                   ****
    BT-X5F9ZQ                    psk                   ****
    Hi Spencer                   psk                   ****
    TP-Link_46F1                 psk                   ****
    BT-HXAGHX                    psk                   ****
    ASUS_XD5                     psk                   ****
beagle@beagle:~$ █
```

*图3.19 可用网络列表。*

**iwctl station wlan0 show**：检查wlan0状态

#### 3.3.6 系统信息和其他有用命令

命令 **uname** 用于显示系统信息。此命令有以下选项：

| -a | 显示所有系统信息 |
| -s | 显示内核名称 |
| -n | 打印网络节点主机名 |
| -r | 打印内核版本号 |
| -v | 打印内核版本详细信息 |
| -m | 打印系统硬件名称 |
| -p | 打印处理器类型 |
| -i | 打印硬件平台类型 |
| -o | 打印操作系统类型 |

如果你执行了许多命令并想再次使用其中一些，但记不起命令名称，可以使用命令 **history**。示例如图3.20所示。要从历史记录中执行一个命令，请输入 ! 后跟命令编号。

```
beagle@beagle:~$ history
    1  nano x.y
    2  y
    3  ls
    4  python
    5  ifconfig
    6  sudo apt-get install tightvncserver
    7  tightvncserver
    8  hostname -I
    9  vncserver
   10  chmod +x home/debian/xstartup
   11  ls ~/vnc
   12  ls ~/.vnc
   13  ls ~/.vnc/xstartup
   14  chmod +x ~/.vnc/xstartup
   15  cat ~/.vnc/xstartup
   16  sudo apt-get install dbus-x11
   17  ls ~/.vnc/xstartup
   18  ls ~/.vnc/xstartup/
   19  cp ~/.vnc/xstartup ~/.vnc/xstartup2
```

*图3.20 history命令。*

命令 **clear** 也很有用，用于清屏。

要安装一个软件包，请使用命令：**sudo apt install <package_name>**

**&** 运算符允许你在后台运行任何命令，这样你就可以将终端用于其他任务。此运算符必须添加到命令的末尾。

**&&** 运算符允许你同时运行两个或多个命令。例如：command1 **&&** command2

## 第4章 • GUI桌面应用程序

### 4.1 概述

在本章中，你将学习如何使用一些重要的GUI桌面应用程序。假设你已将显示器、键盘和鼠标连接到你的BeagleY-AI。

### 4.2 GUI桌面

图4.1显示了GUI桌面。左上角是应用程序图标。屏幕左侧有回收站、文件系统和主目录的图标。右上角有Wi-Fi图标、扬声器图标、日期和时间以及计算机名称。屏幕底部有几个用于快速访问的图标，例如终端模拟器、文件管理器、Web浏览器、应用程序查找器和主目录图标。

![](img/639a9ec763462a511fb3f632bf5f740d_44_0.png)

图4.1 GUI桌面。

#### 4.2.1 应用程序菜单

图4.2显示了应用程序菜单下的项目。

![](img/639a9ec763462a511fb3f632bf5f740d_45_0.png)

图4.2 应用程序菜单下的项目。

##### 终端模拟器

此应用程序用于向你的BeagleY-AI输入控制台命令。该窗口类似于使用Putty时打开的窗口。图4.4显示了终端模拟器应用程序窗口。

![](img/639a9ec763462a511fb3f632bf5f740d_45_1.png)

图4.4 终端模拟器应用程序窗口。

##### 文件管理器

这是一个图形化的文件管理器应用程序（图4.5）。你可以打开文件和文件夹、删除文件、创建文件夹、放大和缩小，以及许多其他文件处理选项。

![](img/639a9ec763462a511fb3f632bf5f740d_46_0.png)

图4.5 文件管理器应用程序窗口。

##### 邮件阅读器

此应用程序可用于阅读你的邮件。

##### Web浏览器

单击此应用程序以启动Web浏览器。

##### 设置

此菜单项包含许多应用程序（见图4.6）。通过此菜单，你可以更改显示设置、配置颜色配置文件、配置键盘、配置电源管理器、设置日期和时间、设置用户和组，以及许多其他应用程序。下面描述一些重要的应用程序：

**桌面：** 使用此应用程序可以更改壁纸、更改桌面颜色、更改图标大小等。图4.7显示了桌面应用程序窗口。

**显示：** 使用此应用程序可以配置显示设置，例如分辨率、缩放、刷新率、旋转等。图4.8显示了显示应用程序窗口。

# Beagle-Y AI 书籍

![](img/639a9ec763462a511fb3f632bf5f740d_47_0.png)

图4.6 设置菜单应用程序。

![](img/639a9ec763462a511fb3f632bf5f740d_47_1.png)

图4.7 桌面应用程序窗口。

![](img/639a9ec763462a511fb3f632bf5f740d_48_0.png)

图4.8 显示应用程序窗口。

**iwgtk**：这是Wi-Fi配置应用程序，所有可用网络都列在图4.9中。从该图中你可以看到，作者的BeagleY-AI连接到一个名为BTHub5-6SPN的网络。

![](img/639a9ec763462a511fb3f632bf5f740d_48_1.png)

图4.9 可用的Wi-Fi网络。

**键盘**：这是一个非常有用的应用程序，使你能够更改键盘设置，例如按键重复速度、光标类型、定义键盘快捷键和键盘布局。图4.10显示了键盘应用程序窗口。

![](img/639a9ec763462a511fb3f632bf5f740d_49_0.png)

图4.10 键盘应用程序窗口。

**鼠标和触摸板：** 此应用程序使你能够通过指定鼠标类型、鼠标按钮配置（左手或右手）、鼠标指针速度、鼠标双击时间等来配置鼠标。

**电源管理器：** 使用此应用程序，你可以配置电源按钮选项、系统睡眠模式（挂起或休眠）、给定时间后屏幕变暗、显示亮度控制和安全设置。图4.11显示了电源管理器应用程序窗口。

![](img/639a9ec763462a511fb3f632bf5f740d_49_1.png)

图4.11 电源管理器应用程序窗口。

**打印设置**：使用此应用程序，你可以为你的BeagleY-AI配置打印机。

**PulseAudio音量控制**：此应用程序使你能够设置音量控制、配置录制和播放、指定输入设备等。

**可移动驱动器和媒体**：使用此应用程序可以挂载可移动设备、配置CD和DVD、播放CD和DVD、配置数码相机输入，以及配置在连接键盘、鼠标或平板电脑时运行程序。图4.12显示了应用程序窗口。

![](img/639a9ec763462a511fb3f632bf5f740d_50_0.png)

*图4.12 应用程序窗口。*

**会话和启动**：此应用程序用于配置登录和注销会话、自动启动应用程序配置、当前和已保存的会话，以及管理远程应用程序等。

**设置编辑器**：使用此应用程序可以配置各种显示和键盘选项。

**时间和日期**：使用此应用程序配置当前日期和时间。图4.13显示了应用程序窗口。

Beagle-Y AI 手册

![](img/639a9ec763462a511fb3f632bf5f740d_51_0.png)

图 4.13 日期和时间应用窗口。

**用户设置：** 此选项允许您在系统上添加或删除用户。图 4.14 显示了应用窗口。在此示例中，系统上注册了 3 个用户：Jane、John 和 Beagle User (beagle)。

![](img/639a9ec763462a511fb3f632bf5f740d_51_1.png)

图 4.14 用户设置应用窗口。

**窗口管理器：** 使用此应用程序配置窗口设置，例如标题字体、标题对齐方式、按钮布局、键盘快捷键、窗口焦点以及各种其他基于窗口的选项。

**Xfce 终端设置：** 使用此应用程序，您可以配置终端首选项、显示工具栏和菜单栏、显示窗口边框、颜色、快捷键选项、鼠标指针选项等等。

### 附件

此菜单项包含多个应用程序（图 4.15）。本节将介绍一些常用的应用程序。

**应用程序查找器**：使用此应用程序在系统中定位应用程序。

**Barrier**：使用此应用程序在您桌面上的多台计算机之间共享鼠标和键盘。

![](img/639a9ec763462a511fb3f632bf5f740d_52_0.png)

*图 4.15 附件菜单选项。*

**批量重命名**：使用此应用程序，您可以重命名多个文件。

**截图**：此应用程序使您能够截取屏幕截图。您可以指定捕获整个屏幕、活动窗口或选定区域。如果需要，您可以在捕获屏幕前指定延迟。

**VIM**：这是一个文本编辑器，您可以用它来创建程序文件或任何其他文本文件。

### 开发

**Thonny**：这是 Thonny 集成开发环境 (IDE) 和一个文本编辑器，可用于开发 Python 程序。您可以创建一个 Python 程序，将其下载到 BeagleY-AI，然后运行它。我们将在后面的章节中介绍如何使用 Thonny。图 4.16 显示了 Thonny 屏幕。

![](img/639a9ec763462a511fb3f632bf5f740d_53_0.png)

图 4.16 Thonny 屏幕。

### 互联网

此菜单选项包含以下应用程序。使用 Chrome 或 Firefox 访问互联网：

- Chrome 网页浏览器
- Firefox ESR
- Firefox Nightly

### 多媒体

**PulseAudio 音量控制**：如前所述，此应用程序允许您配置音频的录制和播放，以及音频输入和输出端口。

### 系统

此菜单包含图 4.17 所示的应用程序。下面将介绍此菜单中一些常用的应用程序。

![](img/639a9ec763462a511fb3f632bf5f740d_54_0.png)

图 4.17 系统应用程序窗口。

**htop**：此应用程序显示系统上正在运行的任务。示例如图 4.18 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_54_1.png)

图 4.18 htop 命令显示。

**打印设置**：如前所述，使用此选项为系统配置打印机。

### 注销

此菜单包含以下应用程序（图 4.19）：

- 注销
- 重启
- 关机
- 挂起
- 休眠
- 混合睡眠
- 切换用户

![](img/639a9ec763462a511fb3f632bf5f740d_55_0.png)

图 4.19 注销窗口。

## 第 5 章 • 在控制台模式下使用文本编辑器

### 5.1 概述

文本编辑器用于创建或修改文本文件的内容。Linux 操作系统有许多可用的文本编辑器。一些流行的有 nano、vim、vi、Thonny、gedit 等等。在本章中，我们将介绍其中一些文本编辑器，并展示如何使用它们。

### 5.2 nano 文本编辑器

通过输入单词 **nano**，后跟您希望创建或修改的文件名来启动 **nano** 文本编辑器。下面的示例展示了如何创建一个名为 **first.txt** 的新文件：

```
beagle@beagle: ~ $ nano first.txt
```

您应该会看到如图 5.1 所示的编辑器屏幕。要编辑的文件名写在屏幕顶部的中间部分。屏幕底部的消息 **New File** 表明这是一个新创建的文件。屏幕底部的快捷键用于执行各种编辑功能。这些快捷键通过按 Ctrl 键和另一个键来访问。下面列出了一些有用的快捷键：

- **Ctrl+W**：搜索单词
- **Ctrl+V**：移动到下一页
- **Ctrl+Y**：移动到上一页
- **Ctrl+K**：剪切当前行文本
- **Ctrl+R**：读取文件
- **Ctrl+U**：粘贴您之前剪切的文本
- **Ctrl+J**：两端对齐
- **Ctrl+\\**：搜索并替换文本
- **Ctrl+C**：显示当前列和行位置
- **Ctrl+G**：获取有关使用 nano 的详细帮助
- **Ctrl+-**：转到指定的行和列位置
- **Ctrl+O**：保存（写出）当前打开的文件
- **Ctrl+X**：退出 nano

![](img/639a9ec763462a511fb3f632bf5f740d_57_0.png)

图 5.1 nano 文本编辑器屏幕。

现在，如图 5.2 所示输入以下文本：

nano 是一个简单而强大的文本编辑器。
这个简单的文本示例演示了如何使用 nano。
这是示例的最后一行。

![](img/639a9ec763462a511fb3f632bf5f740d_57_1.png)

图 5.2 示例文本。

现在通过以下步骤演示 **nano** 的使用：

**步骤 1：** 通过移动光标转到文件的开头。

**步骤 2：** 按 **Ctrl+W**，然后在屏幕左下角打开的窗口中输入 **simple** 来查找单词 **simple**。按 Enter 键。光标将定位在单词 **simple** 上（见图 5.3）。

![](img/639a9ec763462a511fb3f632bf5f740d_58_0.png)

图 5.3 搜索单词 **simple**。

**步骤 3：** 将光标放在该行的任意位置，然后按 Ctrl+K 剪切第一行。第一行将消失，如图 5.4 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_58_1.png)

图 5.4 剪切第一行。

**步骤 4：** 将剪切的行粘贴到第一行之后。将光标放在第二行，然后按 **Ctrl+U**（见图 5.5）。

![](img/639a9ec763462a511fb3f632bf5f740d_58_2.png)

图 5.5 粘贴之前剪切的行。

**步骤 5：** 将光标放在第一行单词 **simple** 的开头。输入 **Ctrl+C**。该单词的行和列位置将显示在屏幕底部（见图 5.6）。

![](img/639a9ec763462a511fb3f632bf5f740d_59_0.png)

图 5.6 显示单词的行和列位置。

**步骤 6：** 按 **Ctrl+G** 显示帮助页面，如图 5.7 所示。请注意，显示内容有很多页，您可以通过按 **Ctrl+Y** 跳转到下一页，或通过按 **Ctrl+V** 跳转到上一页。按 **Ctrl+X** 退出帮助页面。

![](img/639a9ec763462a511fb3f632bf5f740d_59_1.png)

图 5.7 显示帮助页面。

**步骤 7：** 按 **Ctrl+-** 并输入行号和列号为 2 和 5，然后按 Enter 键，将光标移动到第 2 行，第 5 列（见图 5.8）。

![](img/639a9ec763462a511fb3f632bf5f740d_60_0.png)

图 5.8 移动到第 2 行，第 5 列。

**步骤 8：** 将单词 **example** 替换为单词 **file**。按 **Ctrl+\\** 并输入第一个单词为 **example**（见图 5.9）。按 Enter，然后输入替换词为 **file**。按 Enter 并通过输入 y 接受更改。

![](img/639a9ec763462a511fb3f632bf5f740d_60_1.png)

图 5.9 替换文本。

**步骤 9：** 保存更改。按 **Ctrl+X** 退出文件。输入 **Y** 接受保存，然后输入要写入的文件名，或者直接按 Enter 写入现有文件（本例中为 **first.txt**）。文件将保存在您当前的工作目录中。

**步骤 10：** 显示文件内容：

```
beagle@beagle: ~ $ cat first.txt
This simple text file demonstrates how to use nano.
Nano is a simple and yet powerful text editor
This is the last line of the example.
```

```
beagle@beagle: ~ $
```

总之，**nano** 是一个简单而强大的文本编辑器，允许我们创建新的文本文件或编辑现有文件。

### 5.3 vi 文本编辑器

**vi** 文本编辑器已经存在多年，它一直是 Unix 操作系统的默认文本编辑器。**vi** 编辑器是一个功能齐全、强大的文本编辑器，可用于执行许多不同的任务。使用 **vi** 的唯一问题是它不是非常用户友好，学习可能需要一些时间。在本节中，我们将介绍此编辑器的基本功能，并展示如何在简单的编辑应用程序中使用它。

请注意，您不能在 **vi** 编辑器中使用键盘方向键。下面列出了一些有用的 **vi** 编辑器命令：

- ZZ：保存更改并退出 vi
- :wq：保存更改并退出 vi
- :q!：不保存更改直接退出
- h：将光标向左移动（向后）
- j：将光标向下移动
- k：将光标向上移动
- l：将光标向右移动（空格键）
- $：移动到当前行的最后一列
- 0：将光标移动到当前行的第一列
- w：将光标移动到下一个单词的开头
- b：将光标移动到上一个单词的开头
- H：将光标移动到屏幕顶部
- M：将光标移动到屏幕中间
- L：将光标移动到屏幕底部
- G：移动到文件的最后一行
- nG：移动到第 n 行
- r：用键入的下一个字符替换光标下的字符
- i：在光标前插入
- a：在光标后追加
- A：在行尾追加
- x：删除光标下的字符
- dd：删除光标下的行
- dw：删除光标下的单词

+   / 向前搜索一个单词
? 向后搜索一个单词
:s 在当前行搜索并替换一个单词

通过输入 **vi** 后跟要创建或修改的文件名来启动 **vi** 文本编辑器。在此示例中，假设要创建一个名为 **myfile.txt** 的新文件：

```
beagle@beagle: ~ $ vi myfile.txt
```

你应该会看到如图 5.10 所示的 **vi** 文本编辑器屏幕。正在编辑的文件名显示在屏幕底部。

![](img/639a9ec763462a511fb3f632bf5f740d_62_0.png)

**vi** 编辑器与大多数其他文本编辑器的不同之处在于，无法直接在编辑器窗口内开始输入。编辑此文件的步骤如下：

**步骤 1：** **vi** 编辑器有不同的模式，你必须处于插入模式才能向窗口写入内容。按 **i** 键进入插入模式。然后输入以下文本（见图 5.11）：

> vi 文本编辑器是一个非常强大的文本编辑器。
但使用这个编辑器并不容易。
本练习应帮助你理解基本命令。

![](img/639a9ec763462a511fb3f632bf5f740d_63_0.png)

图 5.11 输入文本。

**步骤 2：** 要退出插入模式，请按 **ESC** 键。要保存文件，请输入字符 **:w**。保存更改后，你可以通过输入 **:q** 退出编辑器。或者，你可以输入 **ZZ**（注意大写）来保存并退出。如果你对文件进行了更改并尝试在不保存的情况下退出，你会收到错误消息。如果你想在不保存更改的情况下退出，只需输入 **:q!**

**步骤 3：** 确保你处于命令模式，然后输入字符 / 后跟一个单词，以在文本中搜索该单词。例如，输入 **/editor** 以在文本中搜索单词 **editor**（见图 5.12）。

![](img/639a9ec763462a511fb3f632bf5f740d_63_1.png)

图 5.12 搜索文本。

**步骤 4：** 在单词 **editor** 前插入单词 **is**。输入 **i** 后跟 **is** 和空格，然后按 ESC 键结束插入模式。

**步骤 5：** 按 **l** 键将光标向右移动。类似地，按 **h** 键将光标向左移动。按 **j** 键将光标向下移动（到第二行）。

**步骤 6：** 搜索单词 **this** 并将其删除。输入 **/this** 后跟回车键。输入 **dw** 以删除该单词。

**步骤 7：** 输入 **dd** 删除光标所在的第二行。

**步骤 8：** 搜索单词 **help** 并将其替换为单词 **guide**。转到包含单词 help 的行。输入 **/help**，然后输入 **:s/help/guide/**

**步骤 9：** 你可以在当前行以外的任何行搜索并替换单词。在此示例中，将光标定位在第一行。将第二行中的单词 **basic** 更改为 **BASIC**。输入：

```
:1,2s/basic/BASIC/
```

注意，你可以通过用逗号分隔来指定行范围。在此示例中，搜索从第 1 行开始，到第 2 行结束。

### 5.4 使用 Thonny

Thonny 不仅仅是一个简单的文本编辑器。它是一个**集成开发环境 (IDE)**，可用于编写程序，然后将其上传到你的 BeagleY-AI（见图 4.16）。

#### 5.4.1 Thonny IDE

从 GUI 桌面的 **Development** 菜单下启动 Thonny IDE。

屏幕由两部分组成：上半部分是你编写程序的地方，下半部分是 shell，可以在其中编写小型交互式 Python 程序代码。这部分主要用于测试小型代码。

上半部分包含以下菜单项：

**File：** 单击以创建新程序（或文本文件）、打开现有程序、保存程序或打印程序。

**Edit：** 单击以剪切、复制、粘贴、选择以及查找和替换文件中的文本或字符。

**View：** 单击以查看文件、堆、异常、程序树、堆栈、变量、程序参数、聚焦编辑器以及更改字体大小。

**Run：** 单击以配置 Python 解释器、运行程序、调试程序以及发送 EOF/软重启。

**Tools**：单击以管理包、打开系统 shell、打开 Thonny 文件夹以及管理插件。

**Help**：单击以显示帮助内容、版本历史、报告问题以及关于 Thonny。

在使用 Thonny IDE 编写程序并将其上传到你的 BeagleY-AI 之前，必须对其进行配置。详细信息将在后面的章节中给出。

### 5.5 gedit 文本编辑器

gedit 文本编辑器是某些 Linux 系统中的默认编辑器，它易于使用，同时提供许多选项。要在 BeagleY-AI 上使用 gedit，你需要先安装它。输入以下命令安装 gedit：

```
sudo apt install gedit
```

#### 5.5.1 使用 gedit

例如，让我们创建一个名为 test.dat 的简单文本文件，包含 3 行。输入以下命令启动 gedit：

```
gedit test.dat
```

将弹出一个新屏幕，等待你输入文本（或程序）。输入以下行（图 5.13）：

```
this is line 1
this is line 2
this is line 3
```

你可以使用“保存”按钮旁边的三个按钮执行以下操作：

- 保存创建的文件
- 在文件中查找文本
- 在文件中查找并替换文本
- 转到指定行
- 检查拼写（在 Tools 中）
- 设置语言（在 Tools 中）
- 文档统计信息（在 Tools 中）
- 显示行号（在 Preferences 中）
- 显示状态栏（在 Preferences 中）
- 文本换行（在 Preferences 中）
- 高亮显示文本（在 Preferences 中）
- 键盘快捷键
- 帮助

单击 **Save** 保存你的文本文件。

## 第 5 章 • 在控制台模式下使用文本编辑器

![](img/639a9ec763462a511fb3f632bf5f740d_66_0.png)

图 5.13 使用 gedit 的文本文件。

## 第 6 章 • 创建和运行 Python 程序

### 6.1 概述

可以使用多种集成开发环境 (IDE) 为 BeagleY-AI 编程。Visual Studio (VS) 包括对 36 种编程语言的支持，包括 C++、C#、BASIC 等。它还通过 Python 开发和数据科学工作负载以及免费的 Python Tools for Visual Studio 扩展为 Python 提供开源支持。

你将使用 Python 编程语言为你的 BeagleY-AI 计算机编程。值得在你的 BeagleY-AI 计算机上查看一个简单 Python 程序的创建和运行。在本章中，消息 **Hello From BeagleY-AI** 将显示在你的 PC 屏幕上。

如下所述，有三种方法可以在你的 BeagleY-AI 上创建和运行 Python 程序。

### 6.2 方法 1 – 在控制台模式下从命令提示符交互式运行

在此方法中，你将通过 PC 使用 SSH 登录到你的 BeagleY-AI，或在 GUI 桌面模式下启动终端模拟器。在这里，你将交互式地创建和运行 Python 程序。此方法非常适合小型程序。步骤如下：

- 使用 SSH 登录到你的 BeagleY-AI 或启动终端模拟器。
- 在命令提示符处，输入 **python**。你应该会看到 Python 命令模式，由三个字符 **>>>** 标识。
- 输入程序：

    python
    print("Hello From BeagleY-AI")
    

- 文本将交互式显示在屏幕上，如图 6.1 所示。请注意，在撰写本书时，Python 版本为：3.11.2。

```
beagle@beagle:~$ python
Python 3.11.2 (main, Aug 26 2024, 07:20:54) [GCC 12.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello from BeagleY-AI")
Hello from BeagleY-AI
>>> 
```

*图 6.1 交互式运行程序。*

- 输入 **Ctrl+z** 退出程序。

### 6.3 方法 2 – 在控制台模式下创建 Python 文件

在此方法中，你将像以前一样使用 SSH 登录到你的 BeagleY-AI，或在 GUI 桌面模式下启动终端模拟器，然后创建一个 Python 文件。Python 文件只是一个扩展名为 **.py** 的文本文件。你可以使用文本编辑器，例如 **nano** 文本编辑器来创建你的文件。在此示例中，使用 **nano** 文本编辑器创建一个名为 **hello.py** 的文件。图

## 6.2 方法二 – 在控制台模式下创建 Python 文件

图 6.2 展示了文件 **hello.py** 的内容。该图还展示了如何在 Python 下运行该文件。请注意，程序是通过输入以下命令来运行的：

```
python hello.py
```

```
beagle@beagle:~$ cat hello.py
print("Hello From BeagleY-AI")

beagle@beagle:~$ python hello.py
Hello From BeagleY-AI
beagle@beagle:~$ █
```

*图 6.2 创建并运行 Python 文件。*

### 6.4 方法三 – 在 GUI 桌面模式下创建 Python 文件

在此方法中，你将使用 Thonny IDE 来创建和运行你的程序。Thonny IDE 在用于编写程序并将其上传到你的 BeagleY-AI 之前，必须先进行配置。点击屏幕右下角以选择你的处理器类型，并选择 **Local Python 3**。现在你就可以编写你的程序了。

**步骤如下：**

- 在屏幕的上半部分输入以下代码：

    ```python
    print("Hello From BeagleY-AI")
    ```

- 点击 **File** -> **Save**，并以 **hello.py** 为名保存。
- 点击 **Run** 图标（顶部的绿色菜单按钮）来运行程序。程序的输出将显示在屏幕底部，如图 6.3 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_69_0.png)

*图 6.3 运行程序（显示了部分界面）。*

你可以在交互模式下运行小型程序，方法是在屏幕下半部分称为 **Shell** 的区域输入代码。结果将立即显示在 **shell** 窗口下方。

### 6.5 选择哪种方法？

方法的选择取决于程序的大小和复杂性。小型程序可以在不创建程序文件的情况下以交互方式运行。较大的程序可以创建为 Python 文件，然后可以在控制台模式或 Thonny IDE 下的桌面 GUI 模式下运行。在 Thonny IDE 下运行的优势在于，编写代码时会自动修正代码缩进。在本书中，Thonny IDE 用于小型程序，而 nano 编辑器用于较大的程序以创建程序文件。

## 第 7 章 • Python 编程与简单程序

### 7.1 概述

Python 是一种解释型、交互式、面向对象的编程语言。它由 Guido van Rossum 于 20 世纪 80 年代在荷兰国家数学与计算机科学研究所开发。它源自许多其他语言，包括 C、C++、Modula-3、Smalltalk 和 Unix shell。该语言现在由该研究所的一个团队维护。

Python 是交互式的，这意味着你可以发出命令并立即看到结果，而无需编译命令。它是解释型的，这意味着运行前不需要预编译。

Python 支持面向对象的编程技术。它是一种对初学者友好的语言，易于学习和维护。初学者可以在相对较短的时间内轻松学习编程。Python 支持大量的函数库，这使其功能非常强大。该语言是可移植的，意味着它可以在多个不同的流行平台上运行。

在本章和下一章中，你将学习 BeagleY-AI 计算机上 Python 编程语言的细节，并了解如何使用这种语言编写程序。书中给出了许多示例程序，以展示电子工程师如何使用 Python 来辅助他们的计算。

### 7.2 变量名

Python 变量名区分大小写，可以以字母 **A** 到 **Z** 或 **a** 到 **z** 或下划线字符 "_" 开头，后跟更多字母或数字 0 到 9。下面给出了一些有效和无效的变量名示例：

```
SUM - 有效
Sum - 有效
SU m - 有效
_total - 有效
Cnt5 - 有效
8tot - 无效
%int - 无效
&xyz - 无效
My_Number - 有效
@loop - 无效
_Account - 有效
```

请注意，变量 **total**、**Total**、**TOTAL**、**ToTaL** 或 **toTAL** 都是不同的。

### 7.3 保留字

有一些词是 Python 解释器保留使用的，因此程序员不能将其用作变量名。下面列出了这些保留字。

请注意，所有保留字都包含小写字母：

- and
- assert
- break
- class
- continue
- def
- del
- elif
- else
- except
- exec
- finally
- for
- from
- global
- if
- import
- in
- is
- lambda
- not
- or
- pass
- print
- raise
- return
- try
- while
- with
- yield

### 7.4 注释

Python 中的注释行以井号 "#" 开头。# 号之后的所有字符都会被 Python 解释器忽略。下面是一个注释行的示例：

```
# This is a comment line
```

注释也可以插入在语句之后：

```
Sum = 0                # Another comment
```

### 7.5 行续接

行续接字符 "\" 可用于将语句续接到下一行。下面是一个示例：

```
Sum = a +\
    b +\
    c
```

这等同于：

```
Sum = a + b + c
```

### 7.6 空行

不包含任何语句的行会被 Python 解释器忽略。

### 7.7 一行多条语句

允许在单行中包含多条语句，只需用分号字符分隔语句即可。下面是一个示例：

```
cnt = 5; sum = 0; tot = 20;
```

### 7.8 缩进

在大多数编程语言中，代码块通过在块的开头和结尾使用大括号来标识，或者通过使用适当的语句（例如 END、WEND 或 ENDIF）来标识块的结束。在 Python 中，没有大括号或语句来表示块的开始和结束。相反，代码块通过行缩进来标识。块内的所有语句必须缩进相同的量。用于缩进块的实际空格数并不重要，只要块中的所有语句使用相同数量的空格即可。

下面是一个有效的代码块（现阶段不用担心代码的功能）：

```
if j == 5:
    a = a + 1
    b = a + 2
else:
    a = 0
    b = 0
```

以下代码块无效，因为缩进不正确：

```
if j == 5:
    a = a + 1
  b = a + 2
else:
    a = 0
      b = 0
```

### 7.9 Python 数据类型

Python 支持以下数据类型：

- 数字
- 字符串
- 列表
- 字典
- 元组
- 集合
- 文件

### 7.10 数字

Python 支持以下数值变量类型：

- **int** - 有符号整数
- **long** - 长整数
- **float** - 浮点实数
- 复数

数字可以用十进制、八进制、二进制或十六进制表示。长整数用大写字母 **L** 表示。

下面是一些数字示例：

#### 整数

- 100 - 十进制
- -67 - 十进制
- 500 - 十进制
- 0x20 - 十六进制
- 0b10000001 - 二进制
- 0o2377 - 八进制
- 202334567L - 长十进制
- 0x3AEEFAE - 十六进制

#### 浮点数

- 2.355
- 23.780
- -45.6
- 1.298
- 24.45E4

#### 复数

- 24.4+2.6j
- 0.78-4.2j
- 23.7j

我们可以将数值赋给变量。当值被赋给变量时，这些变量对象就被创建了：

```
sum = 28
a = 0
```

我们可以使用 **del** 语句删除一个变量对象：

```
del sum, a
```

我们可以同时给多个变量赋值：

```
w = x = y = z = 0
```

类似地，我们可以有如下形式的语句：

```
w, x, y = 3, 5, 8
```

这等同于：

```
w = 3
x = 5
y = 8
```

我们可以对数字执行以下数学运算：

#### 表达式运算符

- + 加法
- - 减法
- * 乘法
- / 除法
- >> 右移
- << 左移
- ** 幂（指数运算）
- % 取余

#### 位运算符

- | 按位或
- & 按位与
- ^ 按位异或
- ~ 按位取反

#### 一些数学函数

- pow(x, y) 等同于 x**y
- abs(x) x 的绝对值
- round(x, n) 将 x 四舍五入到小数点后 n 位
- floor(x) 不大于 x 的最大整数
- int(x) 将 x 转换为整数
- hex(x) 整数 x 的十六进制等价形式
- bin(x) 整数 x 的二进制等价形式
- exp(x) x 的指数
- factorial(n) 数字 n 的阶乘
- ceil(x) 不小于 x 的最小整数
- log(x) x 的自然对数（以 2 为底）
- log10(x) x 的对数（以 10 为底）

#### 一些数学实用库

- random 随机数库
- math 数学库

图 7.1 到图 7.3 展示了在 Python 中使用数字的示例。语句 **import** 用于将库导入到 Python 程序中。**math** 库包含大量的数学函数，例如对数函数、三角函数、平方

### 7.11 字符串

在 Python 中，字符串通过将字符括在一对单引号或双引号之间来声明。下面是一个示例：

```
myname = "James Booth"
```

我们可以通过提取字符、连接两个字符串、将一个字符串赋值给另一个字符串等方式来操作字符串。一些常用的字符串操作如图 7.4 和图 7.5 所示。

```
>>> name = "John"
>>> surname = "Adams"
>>> full_name = name + surname
>>> print(full_name)
JohnAdams
>>> initial = name[0]
>>> print(initial)
J
>>> initials = name[0] + surname[0]
>>> print(initials)
JA
>>> print(name[0:3])
Joh
>>> print(name[:2])
Jo
>>> print(name[2:])
hn
>>> print(name*2)
JohnJohn
>>> print(name[0:2] + surname[2:4] + "end")
Joamend
>>> print(name + " " + surname)
John Adams
>>> print(len(name))
4
```
图 7.4 字符串操作。

```
>>> name = "Smith"
>>> print(name[-1])
h
>>> print(name[-2])
t
>>> print(name.find('i'))
2
>>> name.replace('i', 'k')
'Smkth'
>>> numbers = "111,222,333,444,555"
>>> numbers.split(',')
['111', '222', '333', '444', '555']
>>> name
'Smith'
>>> name[0] = 's'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
>>> name = 's' + name[1:]
>>> name
'smith'
```
图 7.5 字符串操作。

请注意，在字符串切片操作中可以使用第三个索引作为步长。步长会加到第一个偏移量上，直到达到第二个偏移量，并提取该位置的字符。在下面的示例中，提取了位置 0、2、4 和 6 的字符：

```
>>> a = "computer"
>>> b = a[0:7:2]
>>> print(b)
cmue
```

#### 7.11.1 字符串函数

Python 支持大量的字符串函数。下面列出了一些常用的字符串函数：

- capitalize() 将字符串的第一个字母改为大写，其余所有字符改为小写。
- count(str,beg,end) 查找 **str** 在字符串中出现的次数。应指定起始和结束位置。
- find(str,beg,end) 确定 **str** 是否出现在字符串中。应指定起始和结束位置。如果找到 **str**，则返回其索引，否则返回 **-1**。
- len(string) 返回字符串的长度。
- isalpha() 如果字符串包含所有字母数字字符，则返回 **True**。
- isalnum() 如果字符串包含字母和数字字符，则返回 **True**。
- isdigit() 如果字符串包含所有数字，则返回 **True**。
- islower() 如果字符串包含所有小写字母，则返回 **True**。
- isupper() 如果字符串包含所有大写字母，则返回 **True**。
- lower() 将所有大写字符转换为小写。
- upper() 将所有小写字符转换为大写。
- lstrip() 删除所有前导空格。
- rstrip() 删除所有尾随空格。
- swapcase() 更改所有字母的大小写。

图 7.6 展示了使用部分字符串函数的示例。

```
>>> a = "computer"
>>> b = a.capitalize()
>>> print(b)
Computer
>>> print(a.count('p', 0, len(a)))
1
>>> print(a.find('p', 0, len(a)))
3
>>> print(len(a))
8
>>> b = a.upper()
>>> print(b)
COMPUTER
>>> a.isalpha()
True
>>> a.isdigit()
False
>>> b = a.swapcase()
>>> print(b)
COMPUTER
```
*图 7.6 使用字符串函数。*

#### 7.11.2 转义序列

转义序列是特殊的非打印字符，用于生成换行、制表符、换页、回车等功能。转义序列以字符 "" 开头。下面列出了常用的转义序列：

- \n 换行
- \a 响铃
- \b 退格
- \f 换页
- \r 回车
- \t 水平制表符
- \v 垂直制表符
- \xhh 具有十六进制值 hh 的字符

例如，以下语句将显示字母 a 后跟两个换行符：

```
print("a\n\n")
```

### 7.12 Print 语句

print 语句是最常用的语句之一。它在屏幕上显示文本或数字。文本通过用引号括起来显示。数字数据只需输入变量名即可显示。要显示的数据用圆括号括起来。文本和数字数据可以在显示输出中混合使用，并且可以使用格式化字符声明要显示的变量类型。下面列出了常用的格式化字符：

- %c 字符
- %s 字符串
- %d 有符号整数
- %u 无符号整数
- %x 小写十六进制数
- %X 大写十六进制数
- %f 浮点数
- %E 指数表示法

图 7.7 展示了使用 print 语句的一些示例。

```
>>> first, last = 1, 100
>>> print("First = %d Last = %d" % (first, last))
First = 1 Last = 100
>>>
>>> name, age = "John", 21
>>> print("Name = %s Age = %d" % (name, age))
Name = John Age = 21
>>>
>>> a = 2.345
>>> print("a is %E" % (a))
a is 2.345000E+00
>>>
>>> a, b = 5, 10
>>> print("a is %d\n b is %d" % (a, b))
a is 5
 b is 10
>>>
>>> a = 100
>>> print("%X" % (a))
64
```
图 7.7 使用 print 语句。

### 7.13 列表变量

列表变量是用逗号分隔并用方括号括起来的变量。列表中的变量可以是不同的类型。可以使用方括号索引列表中的所需项来访问列表的内容。索引从 0 开始。与字符串一样，"*" 字符可用于重复，"+" 字符可用于连接。下面给出一些示例：

```
mylist = ['John', 'Adam', 230, 12.25, 'Peter', 89]
second = [30, 23]

s = mylist[0]           # s = 'John'
s = mylist[2]           # s = 230
s = mylist[2:4]         # s = 230, 12.25
s = mylist[3:]          # s = 12.25, 'Peter', 89
s = mylist * 2          # s = 'John', 'Adam', 230, 12.25, 'Peter', 89, 'John',
                        #     'Adam', 230, 12.25, 'Peter', 89
s = mylist + second     # s = 'John', 'Adam', 230, 12.25, 'Peter', 89, 30, 23
```

可以通过向所需索引位置赋新值来修改列表的内容。例如，我们可以将列表 **mylist** 的第二个元素从 230 更改为 100，如下所示：

```
mylist[2] = 100
```

Python 不允许引用列表中不存在的项目。例如，以下语句会给出错误消息：

```
mylist[200]
```

列表可以嵌套以形成二维矩阵。下面是一个示例：

```
M = [[1, 2, 3],
     [4, 5, 6],
     [7, 8, 9]]
```

嵌套列表的索引从 [0][0] 开始。例如，可以按如下方式访问第 1 行的元素：

```
>>> M[1]            # 第 1 行的元素
[4, 5, 6]

>>> M[1][1]         # 第 1 行，第 1 列的元素
5
```

语句 **L = [ ]** 创建一个名为 **L** 的空列表。

#### 7.13.1 列表函数

Python 语言支持大量的列表函数。下面列出了一些常用的列表函数：

- del([i:j])          删除从 i 到 j-1 的元素
- list.append(x)      将一个项目追加到列表末尾
- list.extend([x,y,z]) 向列表添加多个项目
- cmp(L1,L2)          比较列表 L1 和 L2 的元素

## 7.13 列表函数

- `len(L)` 返回列表 `L` 的长度。
- `max(L)` 返回具有最大值的元素。
- `min(L)` 返回具有最小值的元素。
- `list.count(x)` 返回 `x` 在列表中出现的次数。
- `list.index(x)` 返回 `x` 第一次出现的位置。
- `list.insert(i, x)` 在列表的位置 `i` 插入 `x`。
- `list.remove(x)` 从列表中移除指定索引的元素。
- `list.reverse()` 反转列表。
- `list.sort()` 对列表进行排序。
- `list.pop()` 删除并返回最后一个元素。

图 7.8 展示了使用 print 语句的一些示例。

```python
>>> lst = ['A', 'B', 'C', 'D', 'E']
>>> del(lst[2])
>>> print(lst)
['A', 'B', 'D', 'E']
>>> del(lst[1:3])
>>> print(lst)
['A', 'E']
>>> lst.append('Z')
>>> print(lst)
['A', 'E', 'Z']
>>> lst.extend(['a', 'b', 'c'])
>>> print(lst)
['A', 'E', 'Z', 'a', 'b', 'c']
>>> print(lst.index('a'))
3
>>> print(lst.reverse())
None
>>> print(lst)
['c', 'b', 'a', 'Z', 'E', 'A']
>>> lst.sort()
>>> print(lst)
['A', 'E', 'Z', 'a', 'b', 'c']
>>> print(len(lst))
6
```

图 7.8 使用列表函数。

### 7.14 元组变量

元组与列表类似，但其内容不可更改，即它们是只读的。此外，元组变量用圆括号（小括号）括起来。下面给出一些示例：

```python
mytuple = ['John', 'Adam', 230, 12.25, 'Peter', 89]

second = [30, 23]

s = mytuple[0]          # s = 'John'
s = mytuple[2]          # s = 230
s = mytuple[2:4]        # s = 230, 12.25
s = mytuple[3:]         # s = 12.25, 'Peter', 89
s = mytuple * 2         # s = 'John', 'Adam', 230, 12.25, 'Peter', 89, 'John',
                        # 'Adam', 230, 12.25, 'Peter', 89
s = mytuple + second    # s = 'John', 'Adam', 230, 12.25, 'Peter', 89, 30, 23
```

以下语句无效，因为我们无法更改元组的内容：

```python
mytuple[2] = 200
```

### 7.15 字典变量

字典类似于带有键和值的哈希表。每个键与其值之间用冒号分隔，各项之间用逗号分隔，整个内容用花括号括起来。字典中的键必须是数字、字符串或元组数据类型。值可以是任何数据类型。下面给出一个示例：

```python
mydict = {'Name': 'John', 'Surname': 'Adams', 'Age': 25}
s = mydict['Name']           # s = 'John'
s = mydict['Age']            # s = 25
s = mydict.keys()            # s = ['Age', 'Surname', 'Name']
s = mydict.values()          # s = [125, 'Adams', 'John']
```

#### 7.15.1 字典函数

Python 语言支持大量字典函数。下面列出一些常用的字典函数：

- `cmp(d1, d2)` 比较两个字典 `d1` 和 `d2`。
- `len()` 返回字典中的项目数量。
- `del(d[key])` 从字典中删除一个项目。
- `d.clear()` 从字典中移除所有项目。
- `d.keys()` 返回字典键的列表。
- `d.values()` 返回字典值的列表。

图 7.9 展示了使用 print 语句的一些示例。

```python
>>> d = {'A':1, 'B':2, 'C':3, 'D':4}
>>> print(len(d))
4
>>> print(d.keys())
['A', 'C', 'B', 'D']
>>> print(d.values())
[1, 3, 2, 4]
>>> del(d['C'])
>>> print(d)
{'A': 1, 'B': 2, 'D': 4}
>>> d.clear()
>>> print(d)
{}
```

图 7.9 使用字典函数。

### 7.16 键盘输入

Python 提供了以下函数用于从键盘读取数据：

- `input()` 提供带提示的读取。从键盘输入的数据作为字符串返回。

图 7.10 展示了使用键盘输入函数的示例。请注意，该函数返回的是字符串。因此，如果输入的是数字数据，则在用于数学运算之前应将其转换为数字数据类型。

```python
>>> name = input("Enter your name: ")
Enter your name: John Smith
>>> a = input("Enter a number: ")
Enter a number: 5
>>> b = input("Enter another number: ")
Enter another number: 4
>>> c = int(a) + int(b)
>>> print(c)
9
>>> a = int(input("Enter a number: "))
Enter a number: 2
>>> b = int(input("Enter another number: "))
Enter another number: 4
>>> c = a * b
>>> print(c)
8
>>> 
```

图 7.10 键盘输入示例。

### 7.17 比较运算符

有效的 Python 比较运算符有：

- `==` 检查两个操作数是否相等。
- `!=` 检查两个操作数是否不相等。
- `>` 检查左操作数是否大于右操作数。
- `<` 检查左操作数是否小于右操作数。
- `>=` 检查左操作数是否大于或等于右操作数。
- `<=` 检查左操作数是否小于或等于右操作数。

### 7.18 逻辑运算符

有效的 Python 逻辑运算符有：

- `and` 两个操作数的逻辑与。
- `or` 两个操作数的逻辑或。
- `not` 操作数的逻辑非。

### 7.19 赋值运算符

- `=` 赋值运算符。
- `+=` 复合加法运算符。
- `-=` 复合减法运算符。
- `*=` 复合乘法运算符。
- `/=` 复合除法运算符。

### 7.20 流程控制

在正常的程序流程中，语句按顺序依次执行。流程控制语句用于做出决策，并根据这些决策的结果改变执行顺序。

Python 编程语言支持以下流程控制语句：

- `if`
- `if-else`
- `elif`
- `for`
- `while`
- `break`
- `continue`
- `pass`

#### 7.20.1 if、if..else 和 elif

if 语句的一般格式为：

```
if expression: statement
或
if expression:
    语句 1
    语句 2
else:
    语句 1
    语句 2
```

请注意 **if** 块内部的缩进使用，以及 **if** 和 **else** 语句末尾的冒号字符。

if 语句的一个使用示例如下：

```python
if a == 5: print('a is 5')
```

如果 if 后面只有一条语句，可以写在同一行。如果有多条语句，则所有语句必须写在下一行，并保持相同数量的缩进。下面给出一个示例：

```python
if a == 100:
    x = 0
    y = 0
else:
    x = 1
    y = 10
```

**elif** 语句用于在 **if** 块中检查不同的条件。下面给出一个示例：

```python
if a > 10:
    b = 0
    c = 0
elif a == 10:
    b = 2
    c = 4
```

请注意，if 语句可以嵌套，如下例所示：

```python
if a == 100:
    c = 0
    k = 1
    if b == 10:
        c = 20
        m = 1
else:
    c = 23
```

#### 7.20.2 for 语句

for 语句用于在程序中创建循环（迭代）。该语句的一般格式为：

```
for variable in sequence:
    statements
```

这里，首先对序列进行求值，序列中的第一个项目被赋值给变量，然后执行语句。接着第二个项目被赋值给变量，并执行语句。此过程持续进行，直到序列中没有更多项目。for 语句的一个使用示例如下所示：

```python
for letter in "COMPUTER":
    print(letter)
```

屏幕上将显示以下内容：

```
C
O
M
P
U
T
E
R
```

**for** 语句通常用于在程序中创建循环。**range** 语句表示变量的范围，如下例所示：

```python
for cnt in range(0, 5):
    print(cnt)
```

屏幕上将显示以下内容：

```
0
1
2
3
4
```

请注意，range 的上限值比指定值小一，即在上面的示例中，范围是从 0 到 4，而不是到 5。

使用 range 语句时，我们可以在最后一个参数中指定步长。在下面的示例中，步长为 5，列表取值为 0, 5, 10, 15, 20, 25：

```python
list(range(0, 30, 5))
```

如果需要，**for** 语句可以嵌套。

#### 7.20.3 while 语句

**while** 语句也可用于在程序中创建循环（迭代）。该语句的一般格式为：

```
while expression:
    statements
```

当表达式求值为 True 时，执行语句。下面给出一个示例：

```python
cnt = 0
while cnt < 5:
    print(cnt)
    cnt = cnt + 1
```

程序的输出如下：

```
0
1
2
3
4
```

#### 7.20.4 continue 语句

请注意，属于 **while** 语句的代码块必须缩进。确保在循环内部修改表达式非常重要，否则会形成无限循环，如下例所示：

```
cnt = 0
while cnt < 5:
    print(cnt)
```

**continue** 语句用于 **for** 和 **while** 循环中，该语句会跳过循环中所有剩余的语句，并返回到循环的开始。下面给出一个示例。在此示例中，print 语句不会显示数字 3：

```
cnt = 0
while cnt < 5:
    cnt = cnt + 1
    if cnt == 3:
        continue
    print(cnt)
```

此示例的输出如下：

```
1
2
4
5
```

#### 7.20.5 break 语句

**break** 语句用于 **for** 和 **while** 循环中，该语句会终止循环，程序继续执行下一条语句。下面给出一个示例：

```
cnt = 0
while cnt < 5:
    cnt = cnt + 1
    if cnt == 3:
        break
    print(cnt)
```

此示例的输出将是：

```
1
2
```

#### 7.20.6 pass 语句

当语法上需要一条语句，但又不想执行任何命令或代码时，可以使用 **pass** 语句。**pass** 语句是一个空操作，执行时什么也不会发生。下面给出一个示例：

```
for letter in 'COMPUTER':
    if letter == 'P':
        pass
        print('Passed')
    print(letter)
```

此程序的输出是：

```
C
O
M
Passed
P
U
T
E
R
```

我们已经介绍了 Python 编程语言的基本语句。现在，我们将运用目前所学的知识来开发示例程序。

### 7.21 示例 1 – 4 色环电阻色环识别器

在此示例中，用户输入一个 4 色环电阻的三种颜色，程序计算并显示该电阻的阻值（单位：欧姆）。电阻的容差不会显示。

**背景信息**：电阻值通过以下色环代码识别：

- 黑色：0
- 棕色：1
- 红色：2
- 橙色：3
- 黄色：4
- 绿色：5
- 蓝色：6
- 紫色：7
- 灰色：8
- 白色：9

前两种颜色决定阻值的前两位数字，最后一种颜色决定乘数。例如，**红红红** 对应 22 x 10² = 2200 欧姆。

程序清单：图 7.11 显示了程序清单（程序：resistor.py）。程序开始时，创建了一个名为 `colors` 的列表，用于存储有效的电阻颜色。然后显示一个标题，并创建一个 `while` 循环，只要字符串变量 `yn` 等于 `y`，循环就会运行。在循环内部，程序使用 `input` 函数从键盘读取三种颜色，并将它们作为字符串存储在变量 `FirstColor`、`SecondColor` 和 `ThirdColor` 中。然后将这些字符串转换为小写，以便与列表框中列出的值兼容。接着，使用 `colors.index` 形式的函数调用查找这些颜色在列表中的索引值。请记住，索引值从 0 开始。例如，如果用户输入 `red`，则对应的索引值将是 2。然后通过将第一个颜色数字乘以 10 并加上第二个颜色数字来计算电阻值。然后将结果乘以第三个颜色索引的 10 的幂。最终结果显示在屏幕上。程序随后询问用户是否要继续。如果答案是 `y`，则程序返回到开头，否则程序终止。

```
#========================================
#           RESISTOR COLOR CODES
#           -------------------
#
# The user enters the three colors of a resistor
# and the program calculates and displays the value
# of the resistor in Ohms
#
# Program: resistor.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#========================================
colors = ['black','brown','red','orange','yellow','green',
'blue','violet','grey','white']

print("RESISTOR VALUE CALCULATOR")
print("=========================")
yn = "y"

while yn == 'y':
    FirstColor = input("Enter First Color: ")
    SecondColor = input("Enter Second Color: ")
    ThirdColor = input("Enter Third Color: ")
#
# Convert to lowercase
#
    FirstColor = FirstColor.lower()
    SecondColor = SecondColor.lower()
    ThirdColor = ThirdColor.lower()
#
# Find the values of colors
#
    FirstValue = colors.index(FirstColor)
    SecondValue = colors.index(SecondColor)
    ThirdValue = colors.index(ThirdColor)
#
# Now calculate the value of the resistor
#
    Resistor = 10 * FirstValue  + SecondValue
    Resistor = Resistor * (10 ** ThirdValue)
    print("Resistance = %d Ohms" % (Resistor))
#
# Ask for more
#
    yn = input("\nDo you want to continue?: ")
    yn = yn.lower()
```

图 7.11 程序清单。

该程序是使用 **nano** 文本编辑器创建的，然后通过在命令行中输入以下命令来运行：

```
beagle@beagle:~ $ python resistor.py
```

图 7.12 显示了程序的典型运行情况。

![](img/639a9ec763462a511fb3f632bf5f740d_90_0.png)

图 7.12 程序的典型运行情况。

您也可以使用 Thonny IDE 编写并运行该程序。

### 7.22 示例 2 – 串联或并联电阻

此程序计算多个串联或并联连接的电阻的总阻值。用户指定连接方式是串联还是并联。此外，程序开始时还会指定使用的电阻数量。

**背景信息**：当多个电阻串联时，总电阻等于每个电阻阻值之和。当电阻并联时，总电阻的倒数等于每个电阻阻值倒数之和。

程序清单：图 7.13 显示了程序清单（程序：**serpal.py**）。程序开始时显示一个标题，然后程序进入一个 **while** 循环。在此循环内，提示用户输入电路中的电阻数量以及它们是串联还是并联连接。函数 **str** 将数字转换为其等效的字符串（例如，数字 5 被转换为字符串 "5"）。如果连接方式是 **串联**（mode 等于 's'），程序从键盘接受每个电阻的值，并通过求和每个电阻的阻值来计算总电阻。另一方面，如果连接方式是 **并联**（mode 等于 'p'），程序从键盘接受每个电阻的值，并将每个电阻值的倒数加到总和中。输入所有电阻值后，程序计算并显示总电阻。

```
#==================================================
#           RESISTORS IN SERIES OR PARALLEL
#           -------------------------------
#
# This program calculates the total resistance of
# serial or parallel connected resistors
#
# Program: serpal.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#==================================================
print("RESISTORS IN SERIES OR PARALLEL")
print("==============================")
yn = "y"

while yn == 'y':
    N = int(input("\nHow many resistors are there?: "))
    mode = input("Are the resistors series (s) or parallel (p)?: ")
    mode = mode.lower()
    #
    # Read the resistor values and calculate the total
    #
    resistor = 0.0

    if mode == 's':
        for n in range(0,N):
            s = "Enter resistor " + str(n+1) + " value in Ohms: "
            r = int(input(s))
            resistor = resistor + r
        print("Total resistance = %d Ohms" %(resistor))

    elif mode == 'p':
        for n in range(0,N):
            s = "Enter resistor " + str(n+1) + " value in Ohms: "
            r = float(input(s))
            resistor = resistor + 1 / r
        print("Total resistance = %.2f Ohms" %(1 / resistor))
#
# Check if the user wants to exit
#
    yn = input("\nDo you want to continue?: ")
    yn = yn.lower()
```

图 7.13 程序清单。

图 7.14 显示了程序的典型运行情况。

```
beagle@beagle:~$ python serpal.py
RESISTORS IN SERIES OR PARALLEL
=================================

How many resistors are there?: 2
Are the resistors series (s) or parallel (p)?: s
Enter resistor 1 value in Ohms: 22
Enter resistor 2 value in Ohms: 33
Total resistance = 55 Ohms

Do you want to continue?: y

How many resistors are there?: 2
Are the resistors series (s) or parallel (p)?: p
Enter resistor 1 value in Ohms: 10
Enter resistor 2 value in Ohms: 10
Total resistance = 5.00 Ohms

Do you want to continue?: n
beagle@beagle:~$
```

图 7.14 程序的典型运行情况。

### 7.23 示例 3 - 电阻分压器

**描述：** 本案例研究计算电阻分压器电路中的电阻值。

**背景信息：** 电阻分压器电路由两个电阻组成。这些电路用于将电压降低到所需值。图 7.15 显示了一个典型的电阻分压器电路。其中，Vin 和 Vo 分别是输入和输出电压。R1 和 R2 是用于将电压从 Vin 降低到 Vo 的电阻对。可以使用大量的电阻对来获得所需的输出电压。选择大电阻会从电路中吸取较小的电流，而选择小电阻则会吸取较大的电流。在此设计中，用户指定 Vin、Vo 和 R2。程序计算将电压降低到所需水平所需的 R1 值。此外，程序还会显示使用所选物理电阻时的输出电压。

## 7.23 电阻分压器

输出电压由以下公式给出：

Vo = Vin × R2 / (R1 + R2)

由此可得 R1 的计算公式：

R1 = (Vin – Vo) × R2 / Vo

上述公式用于在已知 Vin、Vo 和 R2 的情况下，计算所需的 R1 值。

**程序清单：** 图 7.16 展示了程序清单（程序：**divider.py**）。程序开始时会显示一个标题。然后，程序从键盘读取 Vin、Vo 和 R2 的值。程序计算 R1 并显示 R1 和 R2 的值。接着，程序会要求用户输入一个选定的 R1 物理值。根据选定的 R1 值，程序会显示 Vin、Vo、R1 和 R2，并询问用户结果是否可接受。如果对此问题的回答是 **y**，程序将终止。另一方面，如果回答是 **n**，则用户可以选择再次尝试。

```python
#==================================================
#           RESISTIVE POTENTIAL DIVIDER
#           -------------------------
#
# This is a resistive potential divider circuit program.
# The program calculates the resistance values that will
# lower the input voltage to the desired value
#
# Program: divider.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#==================================================
print("RESISTIVE POTENTIAL DIVIDER")
print("============================")
R1flag = 1
R2flag = 0

while R1flag == 1:
    Vin = float(input("\nInput voltage (Volts): "))
    Vo = float(input("Desired output voltage (Volts): "))
    R2 = float(input("Enter R2 (in Ohms): "))
    #
    # Calculate R1
    #
    R1 = R2 * (Vin - Vo) / Vo
    print("\nR1 = %3.2f Ohms R2 = %3.2f Ohms" %(R1, R2))
    #
    # Read chosen physical R1 and display actual Vo
    #
    NewR1 = float(input("\nEnter chosen R1 (Ohms): "))

    #
    # Display and print the output voltage with chosen R1
    #
    print("\nWith the chosen R1,the results are:")
    Vo = R2 * Vin / (NewR1 + R2)
    print("R1 = %3.2F R2 = %3.2f Vin = %3.2f Vo = %3.3f" %(NewR1,R2,Vin,Vo))
    #
    # Check if happy with the values ?
    #
    happy = input("\nAre you happy with the values? ")
    happy = happy.lower()
    if happy == 'y':
        break
    else:
        mode = input("Do you want to try again? ")
        mode = mode.lower()
        if mode == 'y':
            R1flag = 1
        else:
            R1flag = 0
            break
```

图 7.16 程序清单。

图 7.17 展示了程序的典型运行情况。

```
beagle@beagle:~$ python divider.py
RESISTIVE POTENTIAL DIVIDER
===========================

Input voltage (Volts): 12
Desired output voltage (Volts): 5
Enter R2 (in Ohms): 1000

R1 = 1400.00 Ohms R2 = 1000.00 Ohms

Enter chosen R1 (Ohms): 1400

With the chosen R1,the results are:
R1 = 1400.00 R2 = 1000.00 Vin = 12.00 Vo = 5.000

Are you happy with the values? y
beagle@beagle:~$
```

图 7.17 程序的典型运行。

### 7.24 三角函数

Python 支持大量的三角函数。三角函数的参数必须以弧度为单位。在使用这些函数之前，必须将 **math** 库导入程序：

- sin(x) 三角正弦
- cos(x) 三角余弦
- tan(x) 三角正切
- asin(x) 三角反正弦
- atan(x) 三角反正切
- atan2(y, x) 三角 atan(y/x)
- degrees(x) 将角度转换为弧度
- radians(x) 将弧度转换为角度

图 7.18 给出了一些使用三角函数的示例。

```python
>>> import math
>>> print(math.radians(45))
0.785398163397
>>> print(math.degrees(1))
57.2957795131
>>> print(math.sin(math.radians(30)))
0.5
>>> print(math.cos(math.radians(60)))
0.5
>>> print(math.degrees(math.asin(0.5)))
30.0
```

图 7.18 三角函数示例。

### 7.25 用户自定义函数

函数就像是程序中的小程序。我们可以使用函数将复杂的程序分解成几个易于管理的部分，每个部分都可以实现为一个函数。函数使我们能够重用程序的某些部分。例如，我们可以创建一个函数来计算一个数的立方根，然后从程序的不同部分调用这个函数。使用函数的另一个优点是它们使程序更易于维护和更新。

我们创建的函数可以从程序中的任何地方调用。函数有自己的变量和自己的命令。正如我们在本章前面部分所看到的，Python 有大量内置函数用于各种操作，如算术、三角函数、字符串操作等。用户自定义函数由程序员创建。在本节中，我们将探讨如何在程序中创建和使用函数。

用户自定义函数包含以下部分：

- 函数以关键字 **def** 开头，后跟函数名和圆括号，然后是冒号。
- 函数的输入参数必须放在函数定义开头的括号内。
- 函数体必须在左侧缩进相同数量的空格。
- 函数的第一行可以包含一个可选的文本消息，用于描述函数的功能。
- 函数必须以 return 语句结束。

下面是一个名为 **Mult** 的示例函数。该函数首先接受两个数字 first 和 second 作为参数，将它们相乘，并返回结果：

```python
def Mult(first, second):
    "This is a simple multiplication function"
    result = first * second
    return result
```

通过指定函数名并将任何参数括在括号中，可以从主程序调用函数。例如，要调用上述函数将数字 5 和 3 相乘并将结果存储在名为 a 的变量中，我们在程序中包含以下语句：

```python
a = Mult(5, 3)
```

我们也可以通过指定关键字参数来调用函数。即：

```python
a = Mult(first = 5, second = 3)
```

图 7.19 在 Python 程序中展示了上述示例。

```python
>>> def Mult(first, second):
...     "This is a simple multiplication function"
...     result = first * second
...     return result
...
>>> a = Mult(5, 3)
>>> print(a)
15
```

图 7.19 创建和调用函数。

图 7.20 展示了另一个示例。在这个例子中，函数显示作为参数传递的字符串。请注意，此函数没有返回任何数据。

```python
>>> def Prnt(strng):
...     print(strng)
...     return
...
>>> Prnt("Hello there")
Hello there
```

图 7.20 显示字符串的函数。

函数中使用的变量是该函数的局部变量。因此，例如，如果有两个同名的变量，一个在函数内部，另一个在函数外部，更改函数内部的变量不会改变外部的变量。函数外部的变量称为**全局**变量，而函数内部的变量称为**局部**变量。参见图 7.21 的示例，其中变量 **res** 的内容在函数外部没有被更改。

```python
>>> def Mult(first, second):
...     res = first * second
...     return res
...
>>> res = 2
>>> a = Mult(3, 8)
>>> print(a)
24
```

图 7.21 函数中的变量是局部的。

全局变量的规则如下：

- 全局变量是在函数定义之外的程序顶部赋值的变量。
- 全局名称必须仅在函数内部赋值时才声明。
- 全局名称可以在函数内部引用而无需声明。

因此，通过在函数外部声明一个变量，同时在函数内部使用 global 关键字声明它，我们可以在函数内部更改其内容。下面的例子说明了全局变量的用法：

```python
cnt = 10
def tstfunc():
    global cnt
    cnt = 200

tstfunc()
print(cnt)
```

如上所述，如果全局变量的值在函数内部没有被更改，则无需将其定义为全局变量。在以下代码中，无需在函数内部将 **x** 定义为全局变量：

```python
x = 10
y = 4

def tst():
    global y
    y = x + 2
```

需要注意的是，函数调用中的变量是**按值传递**的。这意味着参数的值不能在函数内部更改。图 7.22 展示了一个示例。在这个例子中，请注意变量 **cnt** 的值在函数调用内部没有被更改。

```python
>>> cnt = 2
>>> def Mult(first, second):
...     cnt = 5
...     return(first * second)
...
>>> a = Mult(5, 6)
>>> print(a)
30
>>> print(cnt)
2
```

图 7.22 变量按值传递。

函数通常只向调用程序返回一个项目。在某些应用中，我们可能希望向调用程序返回多个项目。这可以通过返回一个元组，然后在主程序中解包它来轻松完成。图 7.23 展示了一个示例。在这个例子中，函数 **MyFunc** 被声明为有两个参数。参数相加并存储在一个名为 **sum** 的局部变量中。同样，参数的差值存储在变量 **diff** 中。函数将 **sum** 和 **diff** 作为元组返回。调用的主程序解包返回的数据并将其存储在变量 **x** 和 **y** 中。

### 7.26 示例

**示例 4**
编写一个程序，从键盘读取一个以度为单位的角度，并显示该角度的三角正弦值。重复此过程，直到用户停止程序。

**解答 4**
所需的程序清单和示例输出如图 7.24 所示（程序：**trig.py**）。用户输入的角度被转换为浮点数并存储在变量 `angle` 中。然后显示该角度的三角正弦值。程序持续运行，直到用户在提示 **Any more?** 后输入 **n**。

![](img/639a9ec763462a511fb3f632bf5f740d_99_0.png)

图 7.24 程序清单。

此程序是使用 Thonny IDE 创建和运行的。

**示例 5**
修改示例 4 中的程序，使用户可以在正弦、余弦和正切之间进行选择。

#### 解答 5

修改后的程序清单和示例输出如图 7.25 和图 7.26 所示（程序：**trigall.py**）。程序为用户提供一个包含四个选项的菜单：正弦、余弦、正切和退出。从键盘读取角度并将其转换为弧度。然后程序计算三角函数值并将其显示在屏幕上。此过程重复进行，直到用户选择 **exit** 选项。

```
#-----------------------------------------------
#       TRIGONOMETRIC SINE,COSINE,TANGENT PROGRAM
#       =========================================
#
# This program reads an angle from the keyboard
# and displays its trigonometric sine, cosine, or
# tangent depending on user choice. The angle is
# read in degrees,converted into radians and then
# the required trigonometric function is calculated
#
# Author: Dogan Ibrahim
# File   : trigall.py
# Date   : October, 2024
#-----------------------------------------------
import math

choice = '1'
while choice != '0':
    print("Trigonometric Sine, Cosine, or Tangent")
    print("========================================\n")
    print("1. Sine")
    print("2. Cosine")
    print("3. Tangent")
    print("0. Exit")
    choice = input("Enter choice: ")

    if choice != '0':
        angle = float(input("Enter angle in degrees: "))
        r = math.radians(angle)
        if choice == '1':
            s = math.sin(r)
            strng = "sine"
        elif choice == '2':
            s = math.cos(r)
            strng = "cosine"
        elif choice == '3':
            s = math.tan(r)
            strng = "tangent"
        print(strng + " of %3.2f degrees is: %f\n" %(angle, s))
print("End of program")
```

图 7.25 修改后的程序清单。

```
beagle@beagle:~$ python trigall.py
Trigonometric Sine, Cosine, or Tangent
========================================

1. Sine
2. Cosine
3. Tangent
0. Exit
Enter choice: 2
Enter angle in degrees: 60
cosine of 60.00 degrees is: 0.500000

Trigonometric Sine, Cosine, or Tangent
========================================

1. Sine
2. Cosine
3. Tangent
0. Exit
Enter choice: 0
End of program
beagle@beagle:~$
```

图 7.26 示例输出。

此程序是使用 **nano** 文本编辑器创建的，然后使用以下命令运行：

```
beagle@beagle:~ $ python trigall.py
```

#### 示例 6

编写一个程序，将 0º 到 90º 之间以 5º 为步长的角度的三角正弦值制表。

#### 解答 6

所需的程序清单如图 7.27 所示（程序：**sinetable.py**）。在显示标题后，使用 `for` 语句创建一个循环。变量 `angle` 以 5 为步长从 0 取值到 90（包含）。计算并显示三角正弦值。

```
#--------------------------------------------------
#       TRIGONOMETRIC SINE TABLE
#       ========================
#
# This program tabulates the trigonometric sine of
# angles from 0 to 90 degrees in steps of 5 degreess
#
# Author: Dogan Ibrahim
# File   : sinetable.py
# Date   : October, 2024
#--------------------------------------------------
import math

print("TABLE OF TRIGONOMETRIC SINE")
print("============================\n")
print("  ANGLE      SINE")
for angle in range(0, 95, 5):
    r = math.radians(angle)
    s = math.sin(r)
    print(" %d      %f" % (angle, s))

print("End of program")
```

图 7.27 程序清单。

程序的一个示例运行如图 7.28 所示。

```
beagle@beagle:~$ python sinetable.py
TABLE OF TRIGONOMETRIC SINE
============================

ANGLE      SINE
  0      0.000000
  5      0.087156
 10      0.173648
 15      0.258819
 20      0.342020
 25      0.422618
 30      0.500000
 35      0.573576
 40      0.642788
 45      0.707107
 50      0.766044
 55      0.819152
 60      0.866025
 65      0.906308
 70      0.939693
 75      0.965926
 80      0.984808
 85      0.996195
 90      1.000000
End of program
```

图 7.28 程序示例运行。

#### 示例 7

编写一个程序，从键盘读取米数。将其转换为码和英寸并显示结果。

#### 解答 7

所需的程序清单和示例输出分别如图 7.29 和图 7.30 所示（程序：**conv.py**）。在显示标题后，使用 **input** 语句从键盘读取米数。然后通过分别乘以 1.0936 和 39.370 将该值转换为码和英寸。结果显示在屏幕上。

```
#--------------------------------------------------
#                  CONVERSION PROGRAM
#                  ==================
#
# This program reads meters from the keyboard and
# converts and displays in yards and inches
#
# Author: Dogan Ibrahim
# File   : conv.py
# Date   : October, 2024
#--------------------------------------------------
print("Convert meters into yards and inches")
print("========================================")
meters = float(input("Enter meters: "))
yards = 1.0936 * meters
inches = 39.370 * meters
print("%f meters = %f yards, %f inches" %(meters, yards, inches))
print("End of program")
```

图 7.29 程序清单。

```
beagle@beagle:~$ python conv.py
Convert meters into yards and inches
========================================
Enter meters: 20
20.000000 meters = 21.872000 yards, 787.400000 inches
End of program
beagle@beagle:~$
```

图 7.30 示例输出。

#### 示例 8

重复示例 7，但在一个名为 **Conv** 的函数中进行转换。展示如何从主程序调用此函数。

#### 解答 8

所需的程序清单如图 7.31 所示（程序：**convfunc.py**）。函数 **Conv** 在程序开头声明。要转换为码和英寸的米数作为参数传递给该函数。函数以元组形式返回码和英寸。主程序从键盘读取米数并调用函数 `Conv`。结果显示在屏幕上。

```
#--------------------------------------------------
#                  CONVERSION PROGRAM
#                  ==================
#
# This program reads metres from the keyboard and
# converts and displays in yards and inches
#
# Author: Dogan Ibrahim
# File   : convfunc.py
# Date   : October, 2024
#--------------------------------------------------
def Conv(m):
    "Convert metres into yards and inches"
    y = 1.0936 * m
    i = 39.370 * m
    return y, i

print("Convert metres into yards and inches")
print("========================================")
metres = float(input("Enter metres: "))
yards, inches = Conv(metres)
print("%f metres = %f yards, %f inches" %(metres, yards, inches))
print("End of program")
```

图 7.31 程序清单。

#### 示例 9

编写一个名为 **Cyl** 的函数，根据给定的半径和高度计算圆柱体的面积和体积。在主程序中使用此函数。

#### 解答 9

圆柱体的面积和体积由以下公式给出：

面积 = 2πrh
体积 = πr²h

所需的程序清单和示例输出分别如图 7.32 和图 7.33 所示（程序：**cylinder.py**）。圆柱体的半径和高度作为参数传递给一个函数，该函数计算圆柱体的面积和体积，并将结果返回给主程序，然后在屏幕上显示。

#### 转换程序

本程序读取圆柱体的半径和高度，计算并显示其表面积和体积。

作者：Dogan Ibrahim
文件：cylinder.py
日期：2024年10月

```python
import math

def Cyl(r, h):
    "Area and volume of a cylinder"
    area = 2 * math.pi * r * h
    volume = math.pi * r * r * h
    return area, volume

print("Area and Volume of a Cylinder")
print("=============================")
radius = float(input("Enter the radius: "))
height = float(input("Enter the height: "))
A, V = Cyl(radius, height)
print("Area = %f Volume = %f" %(A, V))
print("End of program")
```

图 7.32 程序清单。

```
beagle@beagle:~$ python cylinder.py
Area and Volume of a Cylinder
=============================
Enter the radius: 25
Enter the height: 12
Area = 1884.955592 Volume = 23561.944902
End of program
beagle@beagle:~$
```

图 7.33 示例输出。

#### 示例 10

编写一个计算器程序，对从键盘接收的两个数执行加、减、乘、除四种基本数学运算。

#### 解决方案 10

所需的程序清单如图 7.34 所示（程序：**calc.py**）。从键盘接收两个数并存储在变量 **n1** 和 **n2** 中。然后，接收所需的数学运算并执行。结果存储在变量 **result** 中，并显示在屏幕上。用户可以选择终止程序。

```python
#--------------------------------------------------
#           CALCULATOR PROGRAM
#           ==================
#
# This is a simple calculator program that can
# carry out 4 basic arithmetic operations
#
# Author: Dogan Ibrahim
# File   : calc.py
# Date   : October, 2024
#--------------------------------------------------
any = 'y'
while any == 'y':
    print("\nCalculator Program")
    print("==================")

    n1 = float(input("Enter first number: "))
    n2 = float(input("Enter second number: "))
    op = input("Enter operation (+-*/): ")

    if op =="+":
        result = n1 + n2
    elif op == "-":
        result = n1 - n2
    elif op == "*":
        result = n1 * n2
    elif op == "/":
        result = n1 / n2
    print("Result = %f" %(result))
    any = input("\nAny more (yn): ")
```

图 7.34 程序清单。

程序的一个运行示例如图 7.35 所示。

图 7.35 示例输出。

#### 示例 11

编写一个程序来模拟掷双骰子。即每次运行时显示两个1到6之间的随机数。

#### 解决方案 11

所需的程序清单和示例输出如图 7.36 所示（程序：**dice.py**）。这里，随机数生成器 **randint** 用于在按下回车键时生成1到6之间的随机数。当输入字母 **X** 时，程序终止。

图 7.36 程序清单和示例输出。

#### 示例 12

编写一个程序，使用函数计算并显示以下形状的面积：正方形、长方形、三角形、圆形和圆柱体。所需的边长应从键盘接收。

#### 解决方案 12

程序中要使用的形状面积如下：

**正方形：** 边长 = a
**长方形：** 边长 = a, b
**三角形：** 底边 = b, 高 = h
**圆形：** 半径 = r
**圆柱体：** 半径 = r, 高 = h

print("图形的面积")
print("================\n")
print("是什么图形？：")

shape = input("正方形 (s)\n长方形(r)\n圆形(c)\n\n三角形(t)\n圆柱体(y)： ")

shape = shape.lower()
if shape == 's':
    a = float(input("输入正方形的边长： "))
    area = Square(a)
    s = "正方形"
elif shape == 'r':
    a = float(input("输入长方形的一条边长： "))
    b = float(input("输入长方形的另一条边长： "))
    area = Rectangle(a, b)
    s = "长方形"
elif shape == 'c':
    radius = float(input("输入圆的半径： "))
    area = Circle(radius)
    s = "圆形"
elif shape == 't':
    base = float(input("输入三角形的底边： "))
    height = float(input("输入三角形的高： "))
    area = Triangle(base, height)
    s = "三角形"
elif shape == 'y':
    radius = float(input("输入圆柱体的半径： "))
    height = float(input("输入圆柱体的高： "))
    area = Cylinder(radius, height)
    s = "圆柱体"

print("%s的面积是 %f" %(s, area))

图 7.37 程序清单。

程序的一个运行示例如图 7.38 所示。

```
beagle@beagle:~$ python areas.py
AREAS OF SHAPES
================

What is the shape?:
Square (s)
Rectangle(r)
Circle(c)
Triangle(t)
Cylinder(y): r
Enter one side of the rectangle: 12
Enter other side of the rectangle: 3
Area of Rectangle is 36.000000
beagle@beagle:~$ █
```

图 7.38 示例输出。

### 7.27 递归函数

递归函数是直接或间接调用自身的函数，Python 支持此类函数。虽然递归函数是一个高级主题，但图 7.39 给出了一个示例来说明此类函数的原理。这个递归函数实现了阶乘运算。对递归函数的详细分析超出了本书的范围。

```
>>> def factorial(n):
...     if n == 1:
...         return 1
...     else:
...         return n * factorial(n-1)
...
>>> factorial(4)
24
>>> factorial(6)
720
>>> █
```

图 7.39 递归阶乘函数。

### 7.28 异常

我们的程序中可能存在重大错误，例如除以零、文件权限错误等。通常，当 Python 遇到此类错误时，它无法处理它们，程序就会崩溃。

一种有序处理此类错误并避免崩溃的方法是在我们的程序中使用异常处理。基本方法是，每当发生错误时，程序检测到该错误并采取适当措施处理错误，然后继续正常执行。如果我们希望有序地终止正在运行的程序，例如当程序被用户异步终止（例如，通过按 Ctrl+C 键）时关闭任何输入输出操作，异常处理也很有用。

语句 **try** 和 **except** 用于处理我们程序中意外的错误或终止。异常处理的一般格式如下：

```
try:
    Normal program statements
    Normal program statements
except condition 1:
    if condition 1 type error occurs then execute this block of code
        ................
        ................
except condition 2:
    if condition 2 type error occurs then execute this block of code
        ................
        ................
else:
    if there are no errors detected then execute this block of code
        ................
        ................
```

我们可以使用不带条件的 except 语句来处理任何类型的异常。一些常用的异常包括：

- **exception EOFError：** 读取数据时到达文件末尾条件
- **exception ImportError：** import 语句无法加载模块
- **exception IndexError：** 序列下标超出范围
- **exception KeyError：** 在现有键集中找不到字典键
- **exception KeyboardInterrupt：** 用户按下中断键（通常是 Ctrl+C 或 Delete 键）
- **exception MemoryError：** 操作内存不足
- **exception OverflowError：** 算术运算导致溢出
- **exception RuntimeError：** 检测到不属于任何其他类别的错误
- **exception ValueError：** 操作或函数接收到类型正确但值不合适的参数
- **exception ZeroDivisionError：** 发生除以零错误

下面给出了一些在程序中使用异常的示例。

#### 示例 13

编写一个程序等待来自键盘的输入。当在键盘上按下 **Ctrl+C** 键时，有序地终止程序。

#### 解决方案 13

图 7.40 显示了程序清单（程序：**except1.py**）。此程序中使用了异常 **KeyboardInterrupt**。当在键盘上按下 **Ctrl+C** 组合键时，会显示消息 **End of Program**。

```
#==================================================
#       KeyboardInterrupt EXCEPTION
#
# This program detects the keyboard entry Ctrl+C and
# the program is terminated orderly after the message
# End of Program is displayed
#
# Author : Dogan Ibrahim
# File   : except1.py
# Date   : October, 2024
#==================================================
try:
    mode = input("Enter Ctrl+C to terminate the program: ")
except KeyboardInterrupt:
    print("\nEnd of Program")
```

图 7.40 程序清单。

#### 示例 14

编写一个程序检测除以零，并在检测到此异常时显示消息 **Divide by Zero**。

#### 解决方案 14

图 7.41 显示了程序清单（程序：**except2.py**）。在此示例中，程序被迫将一个数字除以零，这被检测为异常，当发生这种情况时程序会显示一条消息。

```
#==================================================
#       ZeroDivisionError EXCEPTION
#
# This program detects when a number is divided by zero
# and generates an exception to display a message
#
# Author : Dogan Ibrahim
# File   : except2.py
# Date   : July, 2024
#==================================================
print("Divide by zero exception")

try:
    s = 10 / 0
except ZeroDivisionError:
    print("Divide by Zero")
```

图 7.41 程序清单。

当程序运行时，它会显示以下消息：

```
Divide by zero exception
Divide by Zero
```

### 7.29 try/finally 异常

语句 **finally** 可以在异常处理中使用。Try/finally 组合指定了一种异常，其中以 finally 开头的块在退出时总是被执行，无论 try 块中是否发生异常。下面给出一个示例：

**示例 15**
编写一个程序查找 **KeyboardInterrupt** 异常，如果未发生异常，则显示消息 **Exception not occurred**。

**解决方案 15**
图 7.42 显示了程序清单（程序：**except3.py**）。无论是否发生异常，**finally** 内的块都会被执行。

```
#==================================================
#           try/finally In EXCEPTION
#
# This program detects the keyboard entry Ctrl+C and
# displays the message Keyboard Interrupt if interrupt
# occurs. Message Continue is displayed regardless of
# whether an exception occurred
#
# Author : Dogan Ibrahim
# File   : except3.py
# Date   : July, 2024
#==================================================
try:
    mode = raw_input("Enter Ctrl+C to terminate the program: ")
except KeyboardInterrupt:
    print("\nKeyboard Interrupt")
finally:
    print("\nContinue")
```

图 7.42 程序清单。

当程序运行时，会显示以下内容

```
Enter Ctrl+C to terminate the program:
```

输入 Ctrl+C 后：

```
Keyboard Interrupt
```

### 7.30 日期和时间

在某些应用中，可能需要获取当前日期和时间。Python 支持许多获取当前日期和时间的函数。在使用这些函数之前，必须导入模块 **time**。一些常用的日期和时间函数如下：

- time.localtime() 以以下格式返回当前日期和时间：
  - time.struct_time(tm_year=2013, tm_mon=12, tm_mday=18, tm_hour=12, tm_min=45, tm_sec=3, tm_wday=2, tm_yday=352, tm_isdst=0)
- time.asctime() 以标准可读格式返回日期和时间
- time.clock() 以秒为单位返回当前 CPU 时间
- time.ctime() 返回当前日期和时间
- time.time() 以秒为单位返回自纪元以来的当前时间
- time.sleep(x) 将调用程序挂起 x 秒

图 7.43 给出了一些示例。

```
>>> import time
>>> print(time.localtime())
time.struct_time(tm_year=2023, tm_mon=10, tm_mday=6, tm_hour=14, tm_min=31, tm_sec=0, tm_wday=4, tm_yday=279, tm_isdst=1)
>>>
>>> print(time.asctime())
Fri Oct  6 14:31:05 2023
>>>
>>> print(time.ctime())
Fri Oct  6 14:31:15 2023
>>>
>>> print(time.time())
1696599083.4537978
>>>
```

图 7.43 示例日期和时间函数。

**datetime**模块也可用于日期和时间函数。必须导入此模块才能使用这些函数。图7.44展示了一些**date**函数的示例。

```
>>> from datetime import date
>>> print(date.today())
2023-10-06
>>>
>>> print(date.today().year)
2023
>>>
>>> print(date.today().month)
10
>>>
>>> print(date.today().day)
6
>>>
```

图7.44 使用datetime日期函数的示例。

**strftime(format)**函数非常有用，因为它可用于格式化日期和时间字符串。图7.45给出了一些使用此函数的示例。

```
>>> from datetime import datetime
>>> print(datetime.now().strftime("%Y:%m"))
2023:10
>>>
>>> print(datetime.now().strftime("%H:%M:%S"))
14:41:08
>>>
>>> print(datetime.now().strftime("%d:%m:%Y"))
06:10:2023
>>>
>>> print(datetime.now().strftime("%d:%m:%Y_%H:%M:%S"))
06:10:2023_14:42:07
>>>
```

图7.45 使用strftime的示例。

### 7.31 创建自己的模块

在某些应用中，我们可能希望创建自己的Python模块并将其导入到我们的程序中。Python模块就是.py程序文件。编写模块就像编写任何其他Python程序一样。模块可以包含函数、类和变量。

下面展示了一个名为**msg.py**的简单模块：

```
def hello():
    print("Hello there!")
```

我们现在可以将此模块导入到我们的Python程序中。下面展示了一个名为**myprog.py**的示例程序：

```
import msg
msg.hello()
```

运行程序：**python myprog.py**将显示以下输出：

```
Hello there!
```

我们也可以修改程序**myprog.py**，然后按如下方式导入并调用模块：

```
from msg import hello
hello()
```

我们可以在模块中使用变量，如下所示：

#### msg.py

```
def hello():
    print("Hello there!")

name = "Jones"
```

#### myprog.py

```
import msg
msg.hello()
print(msg.name)
```

程序将显示：

```
Hello there!
Jones
```

可以为模块创建别名。以下代码展示了这一点：

#### myprog.py

```
import msg as tst
tst.hello()
```

将显示输出：

```
Hello there!
```

下面给出一个计算数字立方的示例模块。

#### 示例16

编写一个模块，计算传递给它的整数的立方。展示如何在程序中导入和使用此模块。

#### 解答16

图7.46展示了模块清单（程序：**cubeno.py**）。**cubeno.py**中的**cube**函数以数字作为其参数。计算并返回该数字的立方。图7.47展示了程序（程序：**myprog.py**）。例如，当数字为3时，程序的输出为：

3的立方是：27

```
def cube(N):
    r = N * N * N
    return r
```

图7.46 程序cubeno.py清单。

```
import cubeno
n= 3
res = cubeno.cube(n)
print("Cube of %d is: %d" %(n,res))
```

图7.47 程序myprog.py。

**模块搜索路径**：当要导入模块时，Python按给定顺序查看以下文件夹：

- 调用模块的文件夹（调用主程序所在的位置）
- PYTHONPATH环境变量中包含的目录列表。
- Python安装时配置的、与安装相关的目录列表

可以通过交互式输入以下命令来显示Python的搜索路径：

```
>>> import sys
>>> sys.path
```

作者计算机上的显示如图7.48所示。

```
beagle@beagle:~$ python
Python 3.11.2 (main, Aug 26 2024, 07:20:54) [GCC 12.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import sys
>>> sys.path
['', '/usr/lib/python311.zip', '/usr/lib/python3.11', '/usr/lib/python3.11/lib-dynload', '/usr/local/lib/python3.11/dist-packages', '/usr/lib/python3/dist-packages']
>>> 
```

图7.48 Python路径显示。

为确保Python能找到你的模块，你可以执行以下操作之一：

- 将模块程序文件放在主程序所在的文件夹中。
- 修改PYTHONPATH环境变量，使其包含模块程序所在的文件夹。
- 将模块程序放在PYTHONPATH已包含的某个文件夹中。

## 第8章 • BeagleY-AI LED项目

### 8.1 概述

本章介绍BeagleY-AI硬件接口以及在简单项目中使用LED。BeagleY-AI通过其GPIO（通用输入输出）端口连接器连接到外部电子电路和设备。这是一个2.54毫米、40针的扩展排针，排列成2x20的条带，如图8.1所示。I/O端口编号为GPIOnn。

![](img/639a9ec763462a511fb3f632bf5f740d_119_0.png)

### 8.2 BeagleY-AI GPIO引脚定义

当GPIO连接器位于电路板的远端时，从连接器左侧开始的引脚编号为1、3、5、7等，而顶部的引脚编号为2、4、6、8等（图8.2）。

![](img/639a9ec763462a511fb3f632bf5f740d_120_0.png)

图8.2 GPIO引脚编号。

GPIO提供26个通用双向I/O引脚。其中一些引脚具有多种功能。例如，GPIO10是一个通用I/O引脚，与SPI MOSI和SPI0共享。

提供两个电源输出：+3.3 V和+5.0 V。GPIO引脚在+3.3 V逻辑电平下工作（不同于许多其他在+5 V下工作的计算机电路）。一个引脚可以是输入或输出。配置为输出时，引脚电压为0 V（逻辑0）或+3.3 V（逻辑1）。BeagleY-AI通常使用外部电源（例如，市电适配器）以+5 V输出运行。3.3 V输出引脚可提供高达16 mA的电流。所有输出引脚的总电流不应超过51 mA的限制。将外部设备连接到GPIO引脚时应小心，因为抽取过大电流或短路引脚很容易损坏你的BeagleY-AI。5 V引脚可提供的电流量取决于许多因素，例如设备本身所需的电流、USB外设消耗的电流、摄像头电流、微型HDMI端口电流等。

配置为输入时，高于+1.7 V的电压将被视为逻辑1，低于+1.7 V的电压将被视为逻辑0。应注意不要向任何I/O引脚提供大于+3.3 V的电压，因为高电压很容易损坏你的BeagleY-AI板，因为没有过压保护电路。

### 8.3 项目1 – 闪烁LED

**描述：** 这可能是你可以用BeagleY-AI设计的最简单的硬件项目。在这个项目中，你将把一个LED连接到BeagleY-AI的一个端口，然后以每秒一次的速率闪烁LED。该项目的目的是展示如何编写一个简单的Python程序，然后从文件中运行。该项目还展示了如何将LED连接到BeagleY-AI GPIO引脚。此外，该项目展示了如何使用GPIO库来配置和设置GPIO引脚为逻辑0或1。

**框图：** 项目的框图如图8.3所示。

![](img/639a9ec763462a511fb3f632bf5f740d_121_0.png)

*图8.3 项目的框图。*

**电路图：** 项目的电路图如图8.4所示。一个小型低电流LED通过一个限流电阻连接到BeagleY-AI的端口引脚GPIO17（引脚11）。限流电阻的值计算如下：

GPIO引脚的输出高电平为3.3 V。LED两端的电压约为1.8 V。流过LED的电流取决于所用LED的类型和所需的亮度。假设我们使用的是一个小型LED，我们可以假设LED的正向电流约为3 mA。那么，限流电阻的值为：

R = (3.3 V – 1.8 V) / 3 mA = 500 Ω。我们可以选择一个470 Ω的电阻。

在图8.4中，LED以电流源模式工作，其中GPIO引脚的高电平输出驱动LED。LED也可以以电流灌入模式工作，其中LED的另一端连接到+3.3 V电源而不是地。在电流灌入模式下，当GPIO引脚处于逻辑低电平时，LED点亮。

![](img/639a9ec763462a511fb3f632bf5f740d_122_0.png)

**构建：** 该项目在面包板上构建，如图8.5所示。使用跳线将LED连接到GPIO端口。注意，LED的短边必须接地。

![](img/639a9ec763462a511fb3f632bf5f740d_122_1.png)

**程序清单：** I/O编程所需的libgpiod库应该已经安装在默认镜像中，如果未安装，请使用以下命令安装：sudo apt-get install python3-libgpiod

该程序名为 **led.py**，其代码清单如图 8.6 所示。程序使用 **nano** 文本编辑器编写。在程序开头，导入了 **gpiod** 和 **time** 库。然后，将 **LED** 连接到 GPIO 端口 17，并将其配置为输出，默认值为 0，即程序开始时 LED 处于关闭状态。接着形成一个无限 **while** 循环，在循环中 LED 被开启和关闭，每次输出之间有一秒的延迟。函数 **set_value()** 用于将 GPIO 引脚的值设置为 0 或 1。

```
#-------------------------------------------------------
#
#                   闪烁 LED
#                   ===========
#
# 在本项目中，一个小型 LED 连接到 BeagleY-AI 的 GPIO017。
# 程序每秒闪烁一次 LED。
#
# 程序: led.py
# 日期: 2024年10月
# 作者: Dogan Ibrahim
#-------------------------------------------------------
import gpiod                                    # 导入 gpiod
import time                                     # 导入 time 库

led = gpiod.find_line('GPIO017')
led.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

while True:
    led.set_value(1)                            # 开启 LED
    time.sleep(1)                               # 等待 1 秒
    led.set_value(0)                            # 关闭 LED
    time.sleep(1)                               # 等待 1 秒
```

图 8.6 项目的程序清单。

程序从控制台模式运行如下：

```
beagle@beagle: ~ $ python led.py
```

如果您希望从 GUI 桌面环境运行程序，应使用 Thonny IDE。如果程序尚未在您的默认目录中，请输入程序。点击 **Run** 运行程序。您应该看到 LED 每秒闪烁一次。要终止程序，请点击 **STOP** 按钮关闭屏幕。

> 注意：您可以使用 **winSCP** 文件复制程序（可从互联网免费获取）将程序从您的 BeagleY-AI 主目录复制到您的 PC。

### 8.4 项目 2 – 交替闪烁 LED

**描述：** 本项目与前一个类似，但这里使用了两个 LED，它们每秒交替闪烁。本项目的目标是展示如何将多个 LED 连接到 BeagleY-AI。

**框图：** 项目的框图如图 8.7 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_124_0.png)

**电路图：** 项目的电路图如图 8.8 所示。两个小型 LED 通过限流电阻连接到 BeagleY-AI 的端口引脚 GPIO17（引脚 11）和 GPIO27（引脚 13）。

![](img/639a9ec763462a511fb3f632bf5f740d_125_0.png)

图 8.8 项目的电路图。

**程序清单：** 程序名为 **alternate.py**，其代码清单如图 8.9 所示。程序使用 **nano** 文本编辑器编写。在程序开头，**led1** 和 **led2** 分别连接到 GPIO 端口 17 和 27，并配置为输出。程序的其余部分在 **while** 循环中无限执行，其中 LED 交替开启和关闭，每次输出之间有一秒的延迟。输入 Ctrl+C 可终止程序。

```
#-----------------------------------------------------------------------
#
#                   闪烁 LED
#                   ============
#
# 在本项目中，两个小型 LED 连接到 BeagleY-AI 的 GPIO17 和
# GPIO27。程序每秒交替闪烁 LED。
#
# 程序: alternate.py
# 日期: 2024年10月
# 作者: Dogan Ibrahim
#-----------------------------------------------------------------------
import gpiod                                # 导入 gpiod
import time                                 # 导入 time 库

led1 = gpiod.find_line('GPIO17')
led2 = gpiod.find_line('GPIO27')
led1.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
led2.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

while True:
    led1.set_value(1)                       # 开启 led1
    led2.set_value(0)                       # 关闭 led2
    time.sleep(1)                           # 等待 1 秒
    led1.set_value(0)                       # 关闭 led1
    led2.set_value(1)                       # 开启 led2
    time.sleep(1)                           # 等待 1 秒
```

图 8.9 项目的程序清单。

### 8.5 项目 3 – 使用 8 个 LED 进行二进制计数

**描述：** 在本项目中，8 个 LED 连接到 BeagleY-AI 的 GPIO 引脚。LED 每秒以二进制方式递增计数。本项目的目标是展示如何将 8 个 LED 连接到 GPIO 引脚。此外，该项目还展示了如何将 LED 组合为一个 8 位端口，并将其作为一个端口进行控制。

**框图：** 项目的框图如图 8.10 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_126_0.png)

**电路图：** 项目的电路图如图 8.11 所示。LED 通过 470 欧姆限流电阻连接到 8 个 GPIO 引脚。以下 8 个 GPIO 引脚被组合为一个 8 位端口，其中 GPIO2 配置为最低有效位（LSB），GPIO9 配置为最高有效位（MSB）：

| | MSB | | | | | | | LSB |
|---|---|---|---|---|---|---|---|---|
| GPIO: | 9 | 10 | 22 | 27 | 17 | 4 | 3 | 2 |
| 引脚号: | 21 | 19 | 15 | 13 | 11 | 7 | 5 | 3 |

![](img/639a9ec763462a511fb3f632bf5f740d_127_0.png)

图 8.11 项目的电路图。

**构建：** 项目在面包板上构建，如图 8.12 所示。请注意，在本项目中，一个 **T-Cobbler**（图 8.13）通过排线连接到 BeagleY-AI 的 40 引脚 GPIO 排针。排线的另一端使用 T 型连接器，插入面包板。这种设置使得连接到 BeagleY-AI 排针非常容易，尤其是在需要进行大量连接时。GPIO 引脚名称写在 T-cobbler 上，便于访问。

![](img/639a9ec763462a511fb3f632bf5f740d_128_0.png)

图 8.12 在面包板上构建项目。

![](img/639a9ec763462a511fb3f632bf5f740d_128_1.png)

图 8.13 T-Cobbler。

**程序清单：** 程序名为 **LEDCNT.py**，其代码清单如图 8.14 所示。程序使用 **nano** 文本编辑器编写。在程序开头，LED 连接到 GPIO 端口并配置为输出。在主程序内部，形成一个无限循环，在此循环内，LED 以二进制方式递增计数。

变量 **cnt** 用作计数器。函数 **Port_Output** 用于控制 LED。该函数可以接受 0 到 255 的整数，并使用内置函数 **bin** 将输入数字（x）转换为二进制。然后，从输出字符串 **b** 中移除前导字符 "0b"（**bin** 函数在转换后的字符串开头插入字符 "0b"）。之后，通过插入前导 0 将转换后的字符串 **b** 补足为 8 个字符。然后，该字符串从最低有效位（GPIO2）位置开始，逐位发送到端口。结果是 8 个 LED 以二进制方式递增计数。

```
#-------------------------------------------------------------------
#
#                   二进制递增计数 LED
#                   =====================
#
# 在本项目中，8 个 LED 连接到以下 GPIO 引脚：
#
# 9 10 22 27 17 4 3 2
#
# 程序将这些 LED 组合为一个 8 位端口，然后 LED 以二进制方式
# 递增计数，每次输出之间有一秒延迟。
#
# 程序: LEDCNT.py
# 日期: 2024年10月
# 作者: Dogan Ibrahim
#-------------------------------------------------------------------
import gpiod                          # 导入 gpiod
import time                           # 导入 time

#
# LED 连接
#
PORT = [0] * 8
PORT[0] = gpiod.find_line('GPIO9')
PORT[1] = gpiod.find_line('GPIO10')
PORT[2] = gpiod.find_line('GPIO22')
PORT[3] = gpiod.find_line('GPIO27')
PORT[4] = gpiod.find_line('GPIO17')
PORT[5] = gpiod.find_line('GPIO4')
PORT[6] = gpiod.find_line('GPIO3')
PORT[7] = gpiod.find_line('GPIO2')

PORT[0].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
PORT[1].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
PORT[2].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
PORT[3].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
```

## 8.5 项目3 – 二进制递增计数LED

**描述：** 在本项目中，8个LED连接到BeagleY-AI的GPIO引脚。LED以二进制方式递增计数，每次输出之间有一秒的延迟。

项目的方框图和电路图分别与图8.10和图8.11相同。

**程序清单：** 程序名为**LEDCNT.py**，其清单如图8.14所示。该程序使用**nano**文本编辑器编写。程序开头导入了**gpiod**和**time**模块。然后，定义了一个名为**PORT**的列表，包含8个元素。在主程序内部，创建了一个无限循环，在此循环中，变量**cnt**作为函数**Port_Output**的参数。与生成数字对应的二进制模式被发送到端口，从而将LED**点亮**或**熄灭**。每次输出后，变量**cnt**递增1。当**cnt**达到255时，它被重置为0。

```python
PORT[4].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
PORT[5].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
PORT[6].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
PORT[7].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

#
# 此函数将8位数据（0到255）发送到PORT
#
def Port_Output(x):
    b = bin(x)                     # 转换为二进制
    b = b.replace("0b", "")        # 移除前导"0b"
    diff = 8 - len(b)              # 计算长度
    for i in range (0, diff):
        b = "0" + b                # 插入前导0

    for i in range (0, 8):
        if b[i] == "1":
            PORT[i].set_value(1)   # 位开启
        else:
            PORT[i].set_value(0)   # 位关闭
    return
#
# 主程序循环。每秒以二进制方式递增计数
#
cnt = 0

while True:
    Port_Output(cnt)               # 将cnt发送到端口
    time.sleep(1)                  # 等待1秒
    cnt = cnt + 1                  # 递增cnt
    if cnt > 255:
        cnt = 0
```

图8.14 程序清单。

**推荐修改：** 修改程序，使LED每两秒递减计数。

## 修改后的程序

图8.14所示的程序可以通过将LED端口号存储在列表中进行修改，使其更加友好。修改后的程序**LEDCNT2.py**如图8.15所示。在此版本中，LED端口号存储在列表**LED**中。**PORT**被定义为一个包含8个元素的列表。在函数**Configure()**内部，LED被链接到GPIO端口并配置为输出。然后，像以前一样使用函数**Port_Output**将端口数据发送到LED。

```python
#-----------------------------------------------------------------------
#
#                   二进制递增计数LED
#                   =====================
#
# 在本项目中，8个LED连接到以下GPIO引脚：
#
# 9 10 22 27 17 4 3 2
#
# 程序将这些LED分组为一个8位端口，然后LED以二进制方式递增计数，
# 每次输出之间有一秒的延迟。
#
# 在此版本的程序中，LED被分组为一个8位端口
#
# 程序：LEDCNT2.py
# 日期：2024年10月
# 作者：Dogan Ibrahim
#-----------------------------------------------------------------------
import gpiod                          # 导入gpiod
import time                           # 导入time

LED = [9, 10, 22, 27, 17, 4, 3, 2]
PORT = [0] * 8
#
# 此函数初始化端口
#
def Configure():
    for i in range(8):
        PORT[i] = gpiod.find_line('GPIO'+str(LED[i]))
        PORT[i].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

#
# 此函数将8位数据（0到255）发送到PORT
#
def Port_Output(x):
    b = bin(x)                        # 转换为二进制
    b = b.replace("0b", "")           # 移除前导"0b"
    diff = 8 - len(b)                 # 计算长度
    for i in range (0, diff):
        b = "0" + b                   # 插入前导0

    for i in range (0, 8):
        if b[i] == "1":
            PORT[i].set_value(1)          # 位开启
        else:
            PORT[i].set_value(0)          # 位关闭
    return
#
# 主程序循环。每秒以二进制方式递增计数
#
cnt = 0
Configure()

while True:
    Port_Output(cnt)              # 将cnt发送到端口
    time.sleep(1)                 # 等待1秒
    cnt = cnt + 1                 # 递增cnt
    if cnt > 255:
        cnt = 0
```

图8.15 修改后的程序。

### 8.6 项目4 – 圣诞灯（随机闪烁的8个LED）

**描述：** 在本项目中，8个LED连接到BeagleY-AI的GPIO引脚，与项目3相同。LED每0.5秒随机闪烁一次，就像花哨的圣诞灯一样。本项目的目的是展示如何生成1到255之间的随机数。

项目的方框图和电路图分别与图8.10和图8.11相同。

**程序清单：** 程序名为**xmas.py**，其清单如图8.16所示。该程序使用**nano**文本编辑器编写。程序开头导入了**random**模块和其他所需模块。然后，创建了一个无限循环，在此循环中，生成一个1到255之间的随机数，并将此数字作为函数**Port_Output**的参数。与生成数字对应的二进制模式被发送到端口，从而以随机方式将LED**点亮**或**熄灭**。

```python
#--------------------------------------------------
#
#              圣诞灯
#              ================
#
# 在本项目中，8个LED连接到以下GPIO引脚：
#
# 9 10 22 27 17 4 3 2
#
# 程序将这些LED分组为一个8位端口。LED在生成1-255的随机数后随机开启和关闭
#
# 程序：xmas.py
# 日期：2024年10月
# 作者：Dogan Ibrahim
#---------------------------------------------------------------
import gpiod                          # 导入gpiod
import time                           # 导入time
import random                         # 导入random

LED = [9, 10, 22, 27, 17, 4, 3, 2]
PORT = [0] * 8
#
# 此函数初始化端口
#
def Configure():
    for i in range(8):
        PORT[i] = gpiod.find_line('GPIO'+str(LED[i]))
        PORT[i].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

#
# 此函数将8位数据（0到255）发送到PORT
#
def Port_Output(x):
    b = bin(x)                        # 转换为二进制
    b = b.replace("0b", "")           # 移除前导"0b"
    diff = 8 - len(b)                 # 计算长度
    for i in range (0, diff):
        b = "0" + b                   # 插入前导0

    for i in range (0, 8):
        if b[i] == "1":
            PORT[i].set_value(1)      # 位开启
        else:
            PORT[i].set_value(0)      # 位关闭
    return
#
# 主程序循环
#

Configure()

while True:
    numbr = random.randint(1, 255)    # 生成随机数
    Port_Output(numbr)                # 将cnt发送到端口
    time.sleep(0.5)                   # 等待0.5秒
```

图8.16 程序清单。

**推荐修改：** 修改程序，使10个LED可以连接到BeagleY-AI板并随机闪烁。

### 8.7 项目5 – 追逐LED

**描述：** 在本项目中，8个LED连接到BeagleY-AI的GPIO引脚，与上一个项目相同。如图8.17所示，LED从最低有效位（LSB）到最高有效位（MSB）旋转（相互追逐），每次输出之间有一秒的延迟。

![](img/639a9ec763462a511fb3f632bf5f740d_134_0.png)

项目的方框图和电路图分别与图8.10和图8.11相同。

**程序清单：** 程序名为**rotate.py**，其清单如图8.18所示。该程序使用**nano**文本编辑器编写。在主程序内部，创建了一个无限循环，在此循环中，变量**rot**作为**Port_Output**函数的参数。此变量在每次迭代中左移，因此LED的**点亮**顺序是从左到右（从LSB到MSB）。每次输出之间插入一秒的延迟。

```python
#--------------------------------------------------
#
#              旋转LED
#              =============
#
# 在本项目中，8个LED连接到以下GPIO引脚：
#
# 9 10 22 27 17 4 3 2
#
# 程序将这些LED分组为一个8位端口。LED开启和关闭，就像它们在相互追逐一样
#
# 程序：rotate.py
# 日期：2024年10月
# 作者：Dogan Ibrahim
#-----------------------------------------------------------------------
import gpiod                                    # 导入gpiod
import time                                     # 导入time

LED = [9, 10, 22, 27, 17, 4, 3, 2]
PORT = [0] * 8
#
# 此函数初始化端口
#
def Configure():
    for i in range(8):
        PORT[i] = gpiod.find_line('GPIO'+str(LED[i]))
        PORT[i].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

#
# 此函数将8位数据（0到255）发送到PORT
#
def Port_Output(x):
    b = bin(x)                                  # 转换为二进制
    b = b.replace("0b", "")                     # 移除前导"0b"
    diff = 8 - len(b)                           # 计算长度
    for i in range (0, diff):
        b = "0" + b                             # 插入前导0

    for i in range (0, 8):
        if b[i] == "1":
            PORT[i].set_value(1)                # 位开启
        else:
            PORT[i].set_value(0)                # 位关闭
    return
#
# 主程序循环
#

Configure()
rot = 1

while True:
    Port_Output(rot)                            # 将rot发送到端口
    time.sleep(1)                               # 等待1秒
    rot = rot << 1                              # 旋转rot
    if rot > 128:                               # 如果到达末尾
        rot = 1
```

图8.18 程序清单。

### 8.8 项目6 – 使用按钮开关控制LED旋转

**描述：** 在本项目中，8个LED连接到BeagleY-AI的GPIO引脚，连接方式与上一个项目相同。此外，一个按钮开关连接到其中一个GPIO端口。当按钮未按下时，LED沿一个方向旋转；当按钮按下时，则沿相反方向旋转。在任何时刻，只有一个LED处于**点亮**状态。每次输出之间插入一秒的延迟。本项目旨在展示如何将按钮开关连接到GPIO引脚。

**框图：** 项目的框图如图8.19所示。

![](img/639a9ec763462a511fb3f632bf5f740d_136_0.png)

**电路图：** 项目的电路图如图8.20所示。LED通过470欧姆限流电阻连接到8个GPIO引脚，与之前的项目相同。按钮开关连接到BeagleY-AI的GPIO11（引脚23）。按钮开关通过一个10K和一个1K电阻连接。当开关未按下时，输入为逻辑1。当开关按下时，输入变为逻辑0。注意，这里使用1K电阻是为了安全，以防输入通道被错误配置为输出。如果发生这种情况，没有电阻的话，输出会短路，可能损坏BeagleY-AI硬件。

![](img/639a9ec763462a511fb3f632bf5f740d_137_0.png)

图8.20 项目的电路图。

**构建：** 项目在面包板上构建，如图8.21所示。

![](img/639a9ec763462a511fb3f632bf5f740d_137_1.png)

图8.21 在面包板上构建的项目。

**程序清单：** 程序名为**buttonled.py**，清单如图8.22所示。该程序使用**nano**文本编辑器编写。LED的分配与上一个项目相同。按钮分配到端口GPIO11并配置为输入。创建一个**while**循环以无限执行，在此循环内，变量**rot**用作**Port_Output**函数的参数。如果按钮未按下，则**rot**右移，LED**点亮**序列从左到右（从最高有效位到最低有效位）。另一方面，如果按钮按下，则LED**点亮**序列从右到左（从最低有效位到最高有效位）。每次输出之间插入一秒的延迟。

```
#
#                 ROTATING LEDs WITH PUSH BUTTON
#                 ============================
#
# In this project 8 LEDs are connected to the following
# GPIO pins:
#
# 9 10 22 27 17 4 3 2
#
# In addition, a push button switch is connected to GPIO11.
# Normally the button is at logic 1 and goes to 0 when pressed.
# The LEDs rotate in one direction and when the button is pressed
# the direction of rotation is reversed. One second delay is inserted
#
# Program: buttonled.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#---------------------------------------------------------------
import gpiod                     # import gpiod
import time                      # import time

LED = [9, 10, 22, 27, 17, 4, 3, 2]
PORT = [0] * 8
#
# This function initializes the ports
#
def Configure():
    for i in range(8):
        PORT[i] = gpiod.find_line('GPIO'+str(LED[i]))
        PORT[i].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

#
# Configure the button as input
#
button = gpiod.find_line('GPIO11')
button.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
```

```
#
# This function sends 8-bit data (0 to 255) to the PORT
#
def Port_Output(x):
    b = bin(x)                     # convert into binary
    b = b.replace("0b", "")        # remove leading "0b"
    diff = 8 - len(b)              # find the length
    for i in range (0, diff):
        b = "0" + b                # insert leading 0s

    for i in range (0, 8):
        if b[i] == "1":
            PORT[i].set_value(1)   # bit ON
        else:
            PORT[i].set_value(0)   # bit OFF
    return
#
# Main program loop
#

Configure()
rot = 1

while True:
    Port_Output(rot)               # send rot to port
    time.sleep(1)                  # wait 1 second
    if button.get_value()== 0:     # button=0 when pressed
        rot = rot << 1             # rotate left
        if rot > 128:
            rot = 1
    else:
        rot = rot >> 1             # rotate right
        if rot == 0:
            rot = 128
```

图8.22 程序清单。

请注意，可以在输入端口上启用内部上拉电阻。

### 8.9 项目7 – 使用LED或蜂鸣器的莫尔斯电码练习器

**描述：** 在本项目中，一个LED或蜂鸣器连接到BeagleY-AI的GPIO17（引脚11）。用户从键盘输入文本。然后，蜂鸣器被**打开**和**关闭**，以莫尔斯电码发出文本的字母。

**电路图：** 项目的电路图如图8.23所示，其中一个有源蜂鸣器连接到BeagleY-AI的GPIO11。

![](img/639a9ec763462a511fb3f632bf5f740d_140_0.png)

图8.23 项目的电路图。

**莫尔斯电码：** 在莫尔斯电码中，每个字母由点和划组成。图8.24显示了英文字母表中所有字母的莫尔斯电码（此表可以通过添加数字和标点符号的莫尔斯电码来扩展）。以下规则适用于点和划的时序：

- 点的持续时间被取为单位时间，它决定了传输速度。通常，传输速度以每分钟单词数（wpm）表示。基于莫尔斯电码的通信所需的标准最低速度是12 wpm。
- 划的持续时间是3个单位时间。
- 每个点和划之间的时间是一个单位时间。
- 字母之间的时间是3个单位时间。
- 单词之间的时间是7个单位时间。

单位时间（以毫秒为单位）使用以下公式计算：

```
Time (ms) = 1200/wpm
```

在本项目中，莫尔斯电码以10 wpm的速度模拟。因此，单位时间取为1200/10 = 120毫秒。

| 字母 | 莫尔斯电码 |
| :--- | :--- |
| A | .- |
| B | -... |
| C | -.-. |
| D | -.. |
| E | . |
| F | ..-. |
| G | --. |
| H | .... |
| I | .. |
| J | .--- |
| K | -.- |
| L | .-.. |
| M | -- |
| N | -. |
| O | --- |
| P | .--. |
| Q | --.- |
| R | .-. |
| S | ... |
| T | - |
| U | ..- |
| V | ...- |
| W | .-- |
| X | -..- |
| Y | -.-- |
| Z | --.. |

图8.24 英文字母的莫尔斯电码。

**程序清单：** 程序名为**morse.py**，清单如图8.25所示。莫尔斯电码字母表存储在列表**Morse_Code**中。函数**DO_DOT**实现一个持续时间为一个单位时间的单点。函数**DO_DASH**实现一个持续时间为3个单位时间的单划。函数**DO_SPACE**实现一个持续时间为7个单位时间的空格字符。程序的其余部分在一个循环中执行，从键盘读取文本，然后蜂鸣器以代表该文本莫尔斯电码的方式发声。如果用户输入文本**QUIT**，程序终止。

你应该从命令模式运行程序，如下所示：

```
beagle@beagle:~ $ python morse.py
```

```
#-----------------------------------------------------------------------
#
#                   MORSE CODE EXERCISER
#                   ===================
#
# This project can be used to learn the Morse code. A buzzer is
# connected to GPIO17 of the BeagleY-AI.
#
# The program reads a text from the keyboard and then sounds the
# buzzer to simulate sending or receiving the Morse code of this
# text.
#
# In this project the Morse code speed is assumed to be 10 wpm,
# but can easily be changed by changing the parameter wpm.
#
# File  : morse.py
# Date  : October, 2024
# Author: Dogan Ibrahim
#---------------------------------------------------------------
import gpiod
import time

Buzzer = gpiod.find_line('GPIO17')
Buzzer.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

words_per_minute = 10                # define words per min
wpm = 1200/words_per_minute           # unit time in milliseconds
unit_time = wpm / 1000

Morse_Code = {
    'A': '.-',
    'B': '-...',
    'C': '-.-.',
    'D': '-..',
    'E': '.',
    'F': '..-.',
    'G': '--.',
    'H': '....',
    'I': '..',
    'J': '.---',
    'K': '-.-',
    'L': '.-..',
    'M': '--',
    'N': '-.',
    'O': '---',
    'P': '.--.',
    'Q': '--.-',
    'R': '.-.',
    'S': '...',
    'T': '-',
    'U': '..-',
    'V': '...-',
    'W': '.--',
    'X': '-..-',
    'Y': '-.--',
    'Z': '--..'
}

#
# This function sends a DOT (unit time)
```

### 8.10 项目 8 – 电子骰子

**描述：** 在本项目中，7个LED被排列成骰子面的形状，并使用一个按钮开关。当按下按钮时，LED会**点亮**以显示1到6的数字，就像真实的骰子一样。显示会在3秒后**熄灭**，为下一次游戏做好准备。本项目的目标是展示如何用7个LED构建一个骰子。

**框图：** 项目的框图如图8.26所示。

![](img/639a9ec763462a511fb3f632bf5f740d_144_0.png)

图8.27显示了为显示6个骰子数字而需要**点亮**的LED。

![](img/639a9ec763462a511fb3f632bf5f740d_144_1.png)

**电路图：** 项目的电路图如图8.28所示。这里，8个GPIO引脚被组合在一起形成一个端口。以下引脚用于LED（有7个LED，但使用了8个端口引脚，形成一个字节，其中最高位未使用）：

位 7 6 5 4 3 2 1 0
GPIO: 9 10 22 27 17 4 3 2

![](img/639a9ec763462a511fb3f632bf5f740d_145_0.png)

按钮开关连接到GPIO端口引脚GPIO11。

表8.1给出了骰子数字与为模仿真实骰子面而需要**点亮**的相应LED之间的关系。例如，要显示数字1（即只有中间的LED**点亮**），你需要点亮LED D3。同样，要显示数字4，你需要**点亮**D0、D2、D4和D6。

| 所需数字 | 需要点亮的LED |
| :--- | :--- |
| 1 | D3 |
| 2 | D0, D6 |
| 3 | D0, D3, D6 |
| 4 | D0, D2, D4, D6 |
| 5 | D0, D2, D3, D4, D6 |
| 6 | D0, D1, D2, D4, D5, D6 |

*表8.1 骰子数字与需要点亮的LED*

所需数字与为点亮正确LED而发送到端口的数据之间的关系如表8.2所示。例如，要显示骰子数字2，你需要向端口发送十六进制数0x41。同样，要显示数字5，我们需要向端口发送十六进制数0x5D，依此类推。

| 所需数字 | 端口数据（十六进制） |
|---|---|
| 1 | 0x08 |
| 2 | 0x41 |
| 3 | 0x49 |
| 4 | 0x55 |
| 5 | 0x5D |
| 6 | 0x77 |

*表8.2 所需数字与端口数据*

**程序清单：** 程序名为**dice.py**，清单如图8.29所示。对应每个骰子数字发送到LED的位模式以十六进制格式存储在一个名为DICE_NO的列表中（见表8.2）。GPIO 1被配置为按钮引脚，按钮开关连接到此引脚以模拟“投掷”骰子。主程序等待按钮被按下。然后，生成一个1到6之间的随机数并存储在变量**n**中。找到对应此数字的位模式并发送到函数**Port_Output**，以便点亮所需的LED来表示骰子数字。此过程在3秒延迟后重复。

```
#-----------------------------------------------------------------------
#
#           ELECTRONIC DICE WITH LEDs
#           ========================
#
# This is an electronic dice project. A button is connected to
# GPIO11 of the BeagleY-AI. A random number is generated between
# 1 and 6 when the button is pressed. The dice number is displayed
# on 7 LEDs configured as the faces of a dice.
#
# Program: dice.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#-----------------------------------------------------------------------
import gpiod                     # import gpiod
import time                      # import time
import random                    # import random

DICE_NO = [0, 0x08, 0x41, 0x49, 0x55, 0x5D, 0x77]
LED = [9, 10, 22, 27, 17, 4, 3, 2]
PORT = [0] * 8

#
# This function initializes the ports
#
def Configure():
    for i in range(8):
        PORT[i] = gpiod.find_line('GPIO'+str(LED[i]))
        PORT[i].request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

#
# Configure the button as input
#
button = gpiod.find_line('GPIO11')
button.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)

#
# This function sends 8-bit data (0 to 255) to the PORT
#
def Port_Output(x):
    b = bin(x)                     # convert into binary
    b = b.replace("0b", "")        # remove leading "0b"
    diff = 8 - len(b)              # find the length
    for i in range (0, diff):
        b = "0" + b                # insert leading 0s

    for i in range (0, 8):
        if b[i] == "1":
            PORT[i].set_value(1)   # bit ON
        else:
            PORT[i].set_value(0)   # bit OFF
    return
#
# Main program loop
#

Configure()

while True:
    if button.get_value() == 0:    # if button is pressed
        n = random.randint(1, 6)   # generate random no
#       print(n)                   # display it
        pattern=DICE_NO[n]         # get the pattern
        Port_Output(pattern)       # display the pattern
        time.sleep(3)              # wait 3 seconds
        Port_Output(0)             # clear display
```

图8.29 项目的程序清单。

### 8.11 项目 9 – 改变LED闪烁速率

**描述：** 在本项目中，一个LED和两个按钮连接到BeagleY-AI板。通常，LED每秒闪烁一次。按下**更快**按钮会增加闪烁速率。同样，按下**更慢**按钮会降低闪烁速率。本项目的目标是展示如何将多个按钮连接到BeagleY-AI板。

**框图：** 项目的框图如图8.30所示。

![](img/639a9ec763462a511fb3f632bf5f740d_148_0.png)

*图8.30 项目的框图。*

**电路图：** 项目的电路图如图8.31所示。这里，LED连接到GPIO17，**更快**按钮连接到GPIO9，**更慢**按钮连接到GPIO11。按钮状态为逻辑1，按下时变为逻辑0。

![](img/639a9ec763462a511fb3f632bf5f740d_149_0.png)

图8.31 电路图。

**程序清单：** 程序名为**sfled.py**，清单如图8.32所示。在程序开始时，识别LED和按钮端口。LED被配置为输出，两个按钮被配置为输入。程序的其余部分在循环中运行。这里，按下**更快**按钮通过将延迟减少0.2秒来增加闪烁速率，按下**更慢**按钮通过将延迟增加0.2秒来降低闪烁速率。

```
#-----------------------------------------------------------------------
#
#           VARYING LED FLASHING RATE
#           ========================
#
# In this project an LED and two buttons named Faster and Slower
# are connected to the BeagleY-AI. Normally the LED flashes every
# second. Pressing Faster increases the flashing rate. Similarly,
# pressing Slower decreases the flashing rate.
#
# Program: sfled.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#-----------------------------------------------------------------------
import gpiod                                    # import gpiod
```

import time                     # 导入时间模块

LED = gpiod.find_line('GPIO17')
LED.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

Faster = gpiod.find_line('GPIO09')
Slower = gpiod.find_line('GPIO11')
Faster.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
Slower.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)

#
# 主程序循环
#
dl = 1                          # 默认延迟

while True:
    LED.set_value(1)            # LED 点亮
    time.sleep(dl)              # 延迟
    LED.set_value(0)            # LED 熄灭
    time.sleep(dl)              # 延迟
    if Faster.get_value() == 0: # 请求加速
        dl = dl - 0.2           # 减小延迟
        if dl <= 0:
            dl = 0.1
    if Slower.get_value() == 0: # 请求减速
        dl = dl + 0.2           # 增加延迟

图 8.32 程序清单。

**测试：** 保持 **Faster** 按钮按下，你应该会看到 LED 闪烁得更快。同样，保持 **Slower** 按钮按下，LED 应该闪烁得更慢。

## 第 9 章 • 使用 I²C LCD

### 9.1 概述

I2C（也称为 I²C）总线在基于微控制器的项目中很常用。在本章中，你将了解该总线在 BeagleY-AI 上的使用。本章还提供了一些其他有趣的项目。目的是让读者熟悉 I²C 总线库函数，并展示如何在实际项目中使用它们。在查看项目细节之前，有必要先了解 I²C 总线的基本原理。

### 9.2 I²C 总线

I²C 总线是最常用的微控制器通信协议之一，用于与传感器和执行器等外部设备通信。I²C 总线是单主多从总线，它可以在标准模式（100 Kbit/s）、全速模式（400 Kbit/s）、快速模式（1 Mbit/s）和高速模式（3.2 Mbit/s）下运行。该总线由两根开漏线组成，并通过电阻上拉：

**SDA**：数据线
**SCL**：时钟线

图 9.1 显示了一个具有一主三从的 I²C 总线结构。

![](img/639a9ec763462a511fb3f632bf5f740d_151_0.png)

由于 I²C 总线仅基于两根线，因此必须有一种方法来寻址同一总线上的单个从设备。为此，协议规定每个从设备为给定总线提供一个唯一的从地址。该地址通常为 7 位宽。当总线空闲时，两根线均为**高电平**。总线上的所有通信都由主设备发起和完成，主设备最初发送一个**起始**位，并通过发送一个**停止**位来完成一次事务。这会提醒所有从设备总线上有数据传输，所有从设备都会监听总线。在**起始**位之后，会发送 7 位的唯一从地址。总线上的每个从设备都有自己的地址，这确保了在任何时刻只有被寻址的从设备在总线上通信，以避免任何冲突。最后发送的位是**读/写（R/W）**位，如果该位为 **0**，表示主设备希望向总线写入（例如，写入从设备的寄存器）；如果该位为 **1**，表示主设备希望从总线读取（例如，从从设备的寄存器读取）。数据在总线上发送时，**MSB**（最高有效位）在前。每个字节之后都会有一个**应答（ACK）**位，该位允许接收方向发送方发出信号，表示该字节已成功接收，从而可以发送另一个字节。**ACK 位**在第 9 个时钟脉冲时发送。

I²C 总线上的通信过程大致如下：

- 主设备在总线上发送它想要通信的从设备的地址。
- LSB 是 R/W 位，它确定数据传输的方向，即从**主设备到从设备（R/W = 0）**，或从**从设备到主设备（R/W = 1）**。
- 发送所需的字节，每个字节之间穿插一个 ACK 位，直到出现停止条件。

根据所使用的从设备类型，某些事务可能需要单独的事务。例如，从 I²C 兼容内存设备读取数据的步骤如下：

- 主设备通过在总线上发送从地址，以写入模式（R/W = 0）启动事务。
- 然后发送要检索的内存位置，作为两个字节（假设是 64Kbit 内存）。
- 主设备发送 STOP 条件以结束事务。
- 主设备通过在总线上发送从地址，以读取模式（R/W = 1）启动新事务。
- 主设备从内存中读取数据。如果以顺序格式读取内存，则会读取多个字节。
- 主设备在总线上设置停止条件。

### 9.3 BeagleY-AI 的 I²C 引脚

BeagleY-AI 的 I²C 端口位于以下 GPIO 引脚：

```
GPIO2  SDA1  引脚 3
GPIO3  SCL1  引脚 5

GPIO25 SDA4  引脚 22
GPIO22 SCL4  引脚 15
```

GPIO0 和 GPIO1 上也有 I²C 引脚，但这些引脚与板上的其他模块共享，不建议将它们用作 I2C。

I²C 引脚到 +3.3 V 使用了 2.2 kΩ 上拉电阻。请注意，由于 I²C 引脚上拉至 +3.3 V，而 BeagleY-AI 引脚不兼容 +5 V，因此如果 I²C LCD 在 +5 V 下工作，则需要使用电压电平转换电路。

### 9.4 项目 1 – 使用 I²C LCD – 秒计数器

**描述：** 在本项目中，一个 I²C 类型的 LCD 连接到 BeagleY-AI。程序以秒为单位计数并在 LCD 上显示。本项目的目标是展示如何在项目中使用 I²C 类型的 LCD。

**I²C LCD**
I²C LCD 有 4 个引脚：GND、+V、SDA 和 SCL。SDA 可以连接到 GPIO2 引脚，SCL 连接到 GPIO 3 引脚。显示器的 +V 引脚应连接到 BeagleY-AI 的 +5 V（引脚 2）。BeagleY-AI GPIO 引脚不兼容 +5 V，但 I²C LCD 在 +5V 下工作，其 SDA 和 SCL 引脚上拉至 +5 V。将 LCD 直接连接到 BeagleY-AI 并不是一个好主意，因为它可能会损坏其 I/O 电路。这里有几种解决方案。一种方案是移除 LCD 模块上的 I²C 上拉电阻。另一种选择是使用在 +3.3 V 下工作的 LCD。还有一种解决方案是使用双向 +3.3 V 到 +5 V 逻辑电平转换芯片。在本项目中，你将使用 TXS0102 双向逻辑电平转换芯片，如图 9.2 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_153_0.png)

**框图：** 图 9.3 显示了项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_154_0.png)

图 9.3 框图。

**电路图：** 电路图如图 9.4 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_154_1.png)

图 9.4 项目的电路图。

图 9.5 显示了基于 I²C 的 LCD 的正面和背面。请注意，LCD 背面安装了一个小板来控制 I²C 接口。LCD 的对比度通过安装在此板上的小电位器进行调节。此板上提供了一个跳线，用于在需要时禁用背光。

![](img/639a9ec763462a511fb3f632bf5f740d_154_2.png)

图 9.5 基于 I²C 的 LCD（正面和背面视图）

Beagle-Y AI 书籍

**程序清单：** 在开发程序之前，请确保你拥有最新版本的 i2c 工具和 smbus。输入以下命令：

```
beagle@beagle:~ $ sudo apt-get install i2c-tools
beagle@beagle:~ $ sudo apt-get install python3-smbus
```

按照图 9.4 所示将 LCD 连接到你的 BeagleY-AI。然后，输入以下命令以确保你的 BeagleY-AI 检测到 LCD：

```
beagle@beagle:~ $ sudo i2cdetect -r -y 1
```

你应该会看到一个类似于下表的表格。表格中的数字表示 LCD 已被正确识别，并且 LCD 的 I²C 从地址显示在表格中。在此示例中，LCD 地址为 27：

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | a | b | c | d | e | f |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00: | | | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 10: | | | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 20: | -- | -- | -- | -- | -- | -- | -- | 27 | -- | -- | -- | -- | -- | -- | -- | -- |
| 30: | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 40: | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 50: | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 60: | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 70: | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |

你现在应该安装一个 I²C LCD 库，以便向 LCD 发送命令和数据。有许多适用于 I²C 类型 LCD 的 Python 库。这里选择的是 Dave Hylands 在 GitHub 上的库。该库的安装方法如下：

- 转到以下网页链接：
  [https://github.com/dhylands/python_lcd/tree/master/lcd](https://github.com/dhylands/python_lcd/tree/master/lcd)
- 使用 WinSCP 将以下文件复制到你的主目录 **/home/beagle**：
  i2c_lcd.py
  lcd_api.py
- 检查文件是否已成功复制。你应该会看到文件列在命令中：
  beagle@beagle: ~ $ ls

你现在可以编写程序了。图 9.6 显示了程序清单（**lcd.py**）。在程序开头，LCD 驱动库 **lcd_api** 和 **i2c_lcd** 被导入到程序中。标题 SECONDS COUNTER 显示在顶行（第 1 行），并且

• 156

### 9.5 项目2 – 使用I²C LCD – 显示时间

**描述：** 在本项目中，一个I²C类型的LCD按照与前一个项目相同的方式连接到BeagleY-AI。程序在LCD上显示当前时间。

方框图和电路图分别如图9.3和图9.4所示。

**程序清单：** 图9.8展示了程序清单（**LCDtime.py**）。在程序开始时，**time**、**datetime**和**I2C LCD**模块被导入程序。LCD被清屏，然后程序进入一个循环。在这个循环内部，使用**strftime()**函数提取当前时间，然后按照以下格式每秒在LCD的顶行显示当前时间：

hh:mm:ss

```
#           I2C LCD TIME DISPLAY
#           =====================
#
# This program displays the current time on the LCD.
#
# Program: LCDtime.py
# Date    : October 2024
# Author  : Dogan Ibrahim
#---------------------------------------------------
from time import sleep
from datetime import datetime
from lcd_api import LcdApi
from i2c_lcd import I2cLcd

I2C_ADDR = 0x27
I2C_NUM_ROWS = 2
I2C_NUM_COLS = 16

mylcd = I2cLcd(1,I2C_ADDR,I2C_NUM_ROWS,I2C_NUM_COLS)
mylcd.clear()                    # clear LCD

while True:                      # infinite loop
    now = datetime.now()
    time = now.strftime("%H:%M:%S")
    mylcd.move_to(0,0)
    mylcd.putstr(str(time))
    sleep(1)                     # wait one second
    mylcd.clear()
```
图9.8 程序清单。

图9.9展示了显示效果。

![](img/639a9ec763462a511fb3f632bf5f740d_159_0.png)
图9.9 LCD显示。

### 9.6 项目3 – 使用I²C LCD – 显示BeagleY-AI的IP地址

**描述：** 在本项目中，一个I²C类型的LCD按照与前几个项目相同的方式连接到BeagleY-AI。BeagleY-AI的IP地址显示在LCD的顶行。

方框图和电路图分别如图9.3和图9.4所示。

**程序清单：** 图9.10展示了程序清单（**LCDip.py**）。IP地址是通过使用**hostname**命令的**-I**选项提取的。然后按照以下格式将IP地址显示在LCD上：

192.168.3.196

```
#--------------------------------------------------
#
#           I2C LCD IP DISPLAY
#           ==================
# This program displays the IP address on the LCD.
#
# Program: LCDip.py
# Date    : October 2024
# Author  : Dogan Ibrahim
#-----------------------------------------------------------------------
from time import sleep
from subprocess import check_output
from lcd_api import LcdApi
from i2c_lcd import I2cLcd

I2C_ADDR = 0x27
I2C_NUM_ROWS = 2
I2C_NUM_COLS = 16

mylcd = I2cLcd(1,I2C_ADDR,I2C_NUM_ROWS,I2C_NUM_COLS)
mylcd.clear()

ip = check_output(["hostname", "-I"],encoding="utf-8").split()[0]
mylcd.putstr(str(ip))

while True:
    pass
```
图9.10 程序清单。

### 9.7 项目4 – 反应计时器 – 输出到屏幕

**描述：** 这是一个反应计时器项目。用户在看到LED亮起时立即按下按钮。测量从看到灯光到按下按钮之间的时间延迟，并将其显示在屏幕上。然后LED熄灭，该过程在1到10秒的随机延迟后重复。本项目的目的是展示如何读取时间以及如何设计一个简单的反应计时器项目。

**方框图：** 图9.11展示了项目的方框图。

![](img/639a9ec763462a511fb3f632bf5f740d_160_0.png)

**电路图：** 项目的电路图非常简单，由一个LED和一个按钮开关组成。LED和按钮分别连接到GPIO17和GPIO27。按钮使用两个电阻连接，如图9.12所示。

![](img/639a9ec763462a511fb3f632bf5f740d_161_0.png)
*图9.12 项目的电路图。*

**程序清单**：程序名为**reaction.py**，其清单如图9.13所示。在程序开始时，导入了random库和其他使用的库。程序在一个循环中运行，当LED**开启**时立即记录系统时间。程序等待用户按下按钮，并在该时刻再次读取系统时间。第二次时间和第一次时间的差值作为用户的反应时间显示。此过程在1到10秒的随机延迟后重复。请注意，浮点函数**time.time()**返回自纪元以来的秒数时间。

```
#--------------------------------------------------
#
#           REACTION TIMER
#           =============
#
# This is a reaction timer program. The user presses a button
# as soon as he/she see a light. The time between seeing the
# light and pressing the button is measured and is displayed
# in milliseconds as the reaction time of the user. The light
# comes ON after a random number of seconds between 1 and 10
# seconds.
#
# Program: reaction.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#--------------------------------------------------
import time
import random
import gpiod
import time

button = gpiod.find_line('GPIO27')
led = gpiod.find_line('GPIO17')
led.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
button.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)

# Start of main program
#
while True:
    T = random.randint(1, 10)              # generate random no
    time.sleep(T)
    led.set_value(1)                       # LED ON
    start_time = time.time()               # start time
    while(button.get_value() == 1):        # wait until pressed
        pass
    end_time = time.time()
    diff_time = 1000.0*(end_time - start_time)
    diff_int = int(diff_time)
    print("Reaction time=%d ms" %diff_int)
    led.set_value(0)                       # LED OFF
    time.sleep(3)                          # wait 3 seconds
```
图9.13 程序清单。

一个示例输出如图9.14所示。

```
beagle@beagle:~$ python reaction.py
Reaction time=678 ms
Reaction time=2242 ms
Reaction time=4076 ms
Reaction time=387 ms
```
图9.14 示例输出。

### 9.8 项目5 – 反应计时器 – 输出到LCD

**描述：** 本项目与前一个非常相似，但这里的输出被发送到LCD而不是屏幕。与之前一样，用户在看到LED亮起时立即按下按钮。测量从看到灯光到按下按钮之间的时间延迟，并将其显示在LCD上。然后LED熄灭，该过程在1到10秒的随机延迟后重复。

**方框图：** 图9.15展示了项目的方框图。

### 9.9 项目6 – 自动黄昏灯

**描述：** 在本项目中，使用光敏电阻（LDR）来感知黑暗，当环境光强度低于所需水平时，继电器被激活。可以将例如灯具连接到继电器上，使其在黄昏时自动**开启**。本项目的目标是展示如何在BeagleY-AI项目中使用LDR，以及如何连接和激活继电器。

**框图：** 图9.18展示了项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_165_0.png)

*图9.18 项目的框图。*

**电路图：** 如图9.19所示，项目的电路图很简单，它由一个LDR、一个10千欧电位器和一个继电器组成。LDR连接到GPIO4，继电器连接到GPIO17。

LDR的电阻随着光照水平的下降而增加。典型LDR的响应特性如图9.20所示。LDR被连接成一个电阻分压电路。LDR两端的电压随着光照水平的下降而增加。在黑暗时，逻辑0将被发送到BeagleY-AI，这将激活继电器。在光照条件下，逻辑1将被发送到BeagleY-AI，这将停用继电器。可以调节电位器，使继电器在所需的光照水平下被激活。这个过程需要一些试错。

![](img/639a9ec763462a511fb3f632bf5f740d_166_0.png)

图9.19 项目的电路图。

![](img/639a9ec763462a511fb3f632bf5f740d_166_1.png)

图9.20 典型LDR的响应特性。

**程序清单：** 图9.21展示了程序清单（程序：**dusklight.py**）。LDR是输入，继电器是输出。程序检测其GPIO4引脚的电压，如果为逻辑0（即黑暗），则停用继电器，否则激活继电器。电位器可用于调整所需的光照触发水平。

```
#--------------------------------------------------
#
#              DUSK LIGHT
#              =========
#
# In this project a light dependent resistor (LDR) is used to
# detect the ambient light level. When the light level falls
# below the required value, a relay is activated which turns
# ON the lights.
#
# The potentiometer can be used to adjust the triggering
# light level of the project.
#
# Program: dusklight.py
# Date   : October, 2024
# Author : Dogan Ibrahim
#------------------------------------------------------------
import gpiod

LDR = gpiod.find_line('GPIO4')
LDR.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
RELAY = gpiod.find_line('GPIO17')
RELAY.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

RELAY.set_value(0)                # RELAY OFF

while True:
    if LDR.get_value() == 0:
        RELAY.set_value(1)        # At logic 0 (dark)
    else:
        RELAY.set_value(0)        # At logic 1 (light)
```

图9.21 程序清单。

### 9.10 项目7 – 超声波距离测量

**描述：** 本项目使用一对超声波发射器/接收器来测量传感器前方的距离。距离显示在屏幕上。该项目的目标是展示如何将超声波传感器连接到BeagleY-AI，以及如何使用这些传感器测量距离。

**框图：** 图9.22展示了项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_167_0.png)

图9.22 项目的框图。

**电路图：** 使用超声波传感器来感知传感器前方的距离。超声波传感器的输出为+5 V，因此与BeagleY-AI的输入不兼容。使用电阻分压电路将电压降低到+3.3 V。分压电阻输出端的电压为：

Vo = 5 V × 2 K / (2 K + 1 K) = 3.3 V

在本项目中，使用了HC-SR04型超声波发射器/接收器模块（见图9.23）。这些模块具有以下规格：

- 工作电压（电流）：5 V (2 mA)
- 检测距离：2 cm – 450 cm
- 输入触发信号：10 us TTL
- 传感器角度：不超过15度

传感器模块具有以下引脚：
Vcc：+V电源
Trig：触发输入
Echo：回波输出
Gnd：电源地

![](img/639a9ec763462a511fb3f632bf5f740d_168_0.png)

*图9.23 超声波发射器/接收器模块。*

超声波传感器模块的工作原理如下：

- 向模块发送一个10 us的触发脉冲
- 然后模块发送八个40 kHz的方波信号，并自动检测返回的（回波）脉冲信号
- 如果返回了回波信号，则记录接收该信号的时间
- 到物体的距离计算如下：

到物体的距离（米） = （接收回波的时间（秒） × 声速） / 2

声速为343 m/s，或0.0343 cm/μs

因此，

到物体的距离（厘米） = （接收回波的时间（µs）） × 0.0343 / 2

或，

到物体的距离（厘米） = （接收回波的时间（µs）） × 0.01715

图9.24展示了超声波传感器模块的工作原理。例如，如果接收回波的时间为294微秒，则到物体的距离计算如下：

到物体的距离（厘米） = 294 × 0.01715 = 5.04 cm

![](img/639a9ec763462a511fb3f632bf5f740d_169_0.png)

图9.25展示了项目的电路图。传感器的trig和echo引脚分别连接到GPIO4和GPIO17。超声波传感器的echo输出通过一个电阻分压电路连接到BeagleY-AI，以将电压水平降低到+3.3 V。

![](img/639a9ec763462a511fb3f632bf5f740d_169_1.png)

**程序清单：** 图9.26展示了程序清单（**ultrasonic.py**）。程序开始时定义了**echo**和**trigger**引脚。函数**GetDistance()**计算到障碍物的距离，并在四舍五入到小数点后两位后返回给主程序。程序发送一个10毫秒的触发脉冲，并等待接收到回波信号。经过的时间乘以17150来计算以厘米为单位的距离。程序的其余部分在一个循环中运行，持续测量距离并显示在屏幕上。图9.41展示了程序的一个输出示例。

```python
#-----------------------------------------------------------------------
#
#               超声波距离传感器
#               =========================
#
# 本程序使用HC-SR04型超声波发射器/接收器
# 来测量传感器前方障碍物的距离。
# 测量的距离显示在屏幕上。
#
# 程序：ultrasonic.py
# 日期：2024年10月
# 作者：Dogan Ibrahim
#-----------------------------------------------------------------------
import gpiod
import time

trigger = gpiod.find_line('GPIO04')
echo = gpiod.find_line('GPIO17')
trigger.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
echo.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)

#
# 此函数计算距离
#
def GetDistance(trig, echo):
    trig.set_value(0)                   # trig=0
    time.sleep(0.08)                    # 等待传感器稳定
    trig.set_value(1)                   # 发送触发信号
    time.sleep(0.00001)                 # 等待10毫秒
    trig.set_value(0)                   # trig=0

    while echo.get_value() == 0:
        start_time = time.time()

    while echo.get_value() == 1:
        end_time = time.time()

    pulse_width = end_time - start_time  # 计算经过的时间
    distance = pulse_width * 17150      # 计算距离
    distance = round(distance, 2)        # 四舍五入
    return distance

while True:
    obstacle = GetDistance(trigger, echo)
    print("距离 (cm)=", obstacle)
    time.sleep(1)
```

图9.26 程序清单。

```
beagle@beagle:~$ python ultrasonic.py
距离 (cm)= 161.36
距离 (cm)= 161.38
距离 (cm)= 161.4
距离 (cm)= 161.77
距离 (cm)= 7.73
距离 (cm)= 7.85
距离 (cm)= 5.69
距离 (cm)= 16.59
距离 (cm)= 17.73
距离 (cm)= 21.63
距离 (cm)= 25.22
距离 (cm)= 21.43
距离 (cm)= 25.71
距离 (cm)= 108.42
距离 (cm)= 206.82
```

图9.27 输出示例。

### 9.11 项目8 – 汽车倒车雷达

**描述：** 这是一个倒车雷达项目，旨在帮助人们安全、轻松地停车。一对超声波发射器/接收器传感器安装在车辆的前后，用于感知与物体的距离，如果传感器离前方物体太近，一个有源蜂鸣器会响起。在本项目中，安全距离假定为10厘米。

**框图：** 图9.28展示了项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_171_0.png)

**电路图：** 图9.29展示了电路图。前超声波传感器的**trig**和**echo**引脚分别连接到GPIO4和GPIO17，与上一个项目相同。同样，后超声波传感器的**trig**和**echo**引脚分别连接到GPIO27和GPIO22。超声波传感器的回波输出通过电阻分压器连接到BeagleY-AI，以将电压电平降至+3.3V。有源蜂鸣器连接到BeagleY-AI的GPIO10。

![](img/639a9ec763462a511fb3f632bf5f740d_172_0.png)

*图9.29 项目的电路图。*

**程序清单：** 图9.30展示了程序清单（程序**parking.py**）。程序开始时定义了触发和回波引脚。触发引脚配置为输出，回波引脚配置为输入。如果任一传感器到物体的距离小于或等于**Allowed_Distance**（设置为10厘米），则蜂鸣器会响起，表示车辆离物体（无论是前方还是后方）太近。

```python
#---------------------------------------------------------------
#                       倒车雷达
#                       ================
#
# 这是一个倒车雷达项目。超声波发射器/接收器
# 传感器安装在车辆的前后。此外，
# 一个有源蜂鸣器连接到BeagleY-AI。程序感知
# 车辆前后方的物体，并在车辆离物体太近时
# 使蜂鸣器响起。在本项目中，距离小于
# 10厘米被认为太近。
#
# 文件：parking.py
# 日期：2024年10月
# 作者：Dogan Ibrahim
#------------------------------------------------------------
import time
import gpiod

Buzzer = gpiod.find_line('GPIO10')
forwardecho = gpiod.find_line('GPIO17')
rearecho = gpiod.find_line('GPIO22')
forwardtrig = gpiod.find_line('GPIO04')
reartrig = gpiod.find_line('GPIO27')

Buzzer.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
forwardtrig.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
reartrig.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
forwardecho.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
rearecho.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)

#
# 计算到障碍物的距离
#
def Get_Distance(trig, echo):
    trig.set_value(0)
    time.sleep(0.08)
    trig.set_value(1)
    time.sleep(0.00001)
    trig.set_value(0)

    while echo.get_value() == 0:
        start_time = time.time()

    while echo.get_value() == 1:
        end_time = time.time()

    pulse_width = end_time - start_time
    distance = pulse_width * 17150
    return distance

Allowed_Distance = 10                    # 允许距离10厘米

Buzzer.set_value(0)                      # 蜂鸣器关闭

# obstacle_f 和 obstacle_r 分别是到前方和后方障碍物的距离
#
while True:
    obstacle_f = Get_Distance(forwardtrig, forwardecho)
    obstacle_r = Get_Distance(reartrig, rearecho)
    if obstacle_f <= Allowed_Distance or obstacle_r <= Allowed_Distance:
        Buzzer.set_value(1)
    else:
        Buzzer.set_value(0)
```

图9.30 程序清单。

## 第10章 • 使用Python和BeagleY-AI绘制图表

### 10.1 概述

在本章中，你将学习如何使用Python编程语言绘制图表。此外，还提供了绘制简单电子电路图表的示例和项目。

### 10.2 Matplotlib图表绘制库

Matplotlib是一个Python绘图库，用于创建二维图表。在使用此包之前，必须使用以下命令在你的Raspberry Pi 5上安装它：

```
beagle@beagle:~ $ sudo apt-get install python3-matplotlib
```

在使用Matplotlib之前，必须在程序开头导入matplotlib模块。使用以下语句：

```python
import matplotlib.pyplot as plt
```

学习如何使用Matplotlib最简单的方法可能是查看一个示例。

请注意，图表只能在GUI桌面模式下绘制。在控制台模式下使用Thonny或终端模拟器编写你的程序。

#### 示例1

编写一个程序，绘制一条通过以下(x, y)点的折线图：

```
x: 2 4 6 8
y: 4 8 12 16
```

#### 解答1

所需的程序清单如图10.1所示（程序：**graph1.py**）。这个程序非常简单。函数调用**plt.plot**使用指定的x和y值绘制图表。当执行语句**plt.show()**时，图表显示在GUI桌面上。该程序是在GUI桌面的控制台模式下编写的。

```
beagle@beagle:~ $ python graph1.py
```

```python
#----------------------------------------
#           简单折线图
#           ================
#
# 本程序绘制一条通过以下点的折线图：
#
# x = 2 4 6 8
```

#### 示例 2

编写一个程序，绘制从 0 到 2π 的正弦曲线。

#### 解答 2

在绘图之前，你必须使用 **NumPy** 数组来存储数据点。图 10.4 展示了程序清单（程序：**graph2.py**）。

```python
#--------------------------------------------------
#           SINE GRAPH
#           =========
#
# This program draws a sine graph from 0 to 2pi
#
# Author: Dogan Ibrahim
# File   : graph2.py
# Date   : October, 2023
#--------------------------------------------------
import matplotlib.pyplot as plt
import numpy as np

#
# Calculate the data points in np
#
x = np.arange(0, 2 * np.pi, 0.1)
y = np.sin(x)

#
# Now plot the graph
#
plt.plot(x, y)
plt.xlabel("X values")
plt.ylabel("Sin(X)")
plt.title("Sine Wave")
plt.grid(True)
plt.show()
```

图 10.4 程序清单。

程序绘制的图形如图 10.5 所示。

图 10.5 程序绘制的图形。

#### 示例 3

绘制以下函数在 x 从 0 到 4 变化时的图形：

y = 2x² + 3x + 2

#### 解答 3

图 10.6 展示了程序清单（程序：**graph3.py**）。在计算出 x 和 y 值后，图形绘制如图 10.7 所示。

```python
#--------------------------------------------------
#           Function Graph
#           =============
#
# This program draws a graph of the function:
#
#   y = 2x2 + 3x + 2 from x=0 to x = 4
#
# Author: Dogan Ibrahim
# File   : graph3.py
# Date   : October, 2023
#--------------------------------------------------
import matplotlib.pyplot as plt
import numpy as np

#
# Calculate the data points in np
#
x = np.arange(0, 4, 0.1)
y = [(2 * i * i + 3 * i + 2) for i in x]

#
# Now plot the graph
#
plt.plot(x, y)
plt.xlabel("X values")
plt.ylabel("Y values")
plt.title("y=2x2 + 3x + 2")
plt.grid(True)
plt.show()
```

图 10.6 程序清单。

图 10.7 程序绘制的图形。

#### 示例 4

这是一个在同一坐标轴上绘制两个图形的示例。编写一个程序，绘制以下两个函数在 x 从 0 到 3 变化时的图形：

y = x² + 2
y = x² + 4

#### 解答 4

图 10.8 展示了程序清单（程序：**graph4.py**）。在计算出 x 和 y 值后，图形绘制如图 10.9 所示。

```python
#--------------------------------------------------
#           Function Graph
#           =============
#
# This program draws a graph of the functions:
#
#   y = x2 + 2
#   y = x2 + 4 from x=0 to x = 3
#
# Author: Dogan Ibrahim
# File   : graph4.py
# Date   : October, 2023
#--------------------------------------------------
import matplotlib.pyplot as plt
import numpy as np

#
# Calculate the data points in np
#
x = np.arange(0, 3, 0.1)
y1 = [(i * i + 2) for i in x]
y2 = [(i * i + 4) for i in x]

#
# Now plot the graph
#
plt.plot(x, y1, linestyle='solid')
plt.plot(x, y2, linestyle='dashed')
plt.xlabel("X values")
plt.ylabel("Y values")
plt.title("y=x2+2 and y=x2+4")
plt.grid(True)
plt.show()
```

图 10.8 程序清单。

图 10.9 程序绘制的图形。

为了在多图绘制中区分各个图形，你可以使用不同的颜色或不同的线型来绘制每个图形。以下是一些示例：

```python
plt.plot(x, y1, color='blue')
plt.plot(x, y2, color='green')
```

或者

```python
plt.plot(x, y1, linestyle='solid')
plt.plot(x, y2, linestyle='dashed')
```

图 10.10 展示了图 10.9 中使用不同线型绘制的图形。

图 10.10 使用不同的线型。

#### 示例 5

在这个示例中，你将使用图例来识别多图绘制中的多个图形。要绘制的函数与前一个示例中给出的相同。

#### 解答 5

图 10.11 展示了程序清单（程序：**graph5.py**）。**label** 参数用于标识两个图形。此外，必须指定语句 **plt.legend()** 来绘制图例。

```python
#-----------------------------------------------
#           Function Graph
#           =============
#
# This program draws a graph of the functions:
#
#   y = x2 + 2
#   y = x2 + 4 from x=0 to x = 3
#
# In this program the graphs are identified
#
# Author: Dogan Ibrahim
# File   : graph5.py
# Date   : October, 2023
#-----------------------------------------------
import matplotlib.pyplot as plt
import numpy as np

#
# Calculate the data points in np
#
x = np.arange(0, 3, 0.1)
y1 = [(i * i + 2) for i in x]
y2 = [(i * i + 4) for i in x]

#
# Now plot the graph
#
plt.plot(x, y1, linestyle='solid', label='x2+2')
plt.plot(x, y2, linestyle='dashed', label='x2+4')
plt.xlabel("X values")
plt.ylabel("Y values")
plt.title("y=x2+2 and y=x2+4")
plt.grid(True)
plt.legend()
plt.show()
```

图 10.11 程序清单。

图 10.12 展示了程序绘制的图形。

图 10.12 程序绘制的图形。

#### 示例 6

编写一个程序，为以下数据绘制饼图：

France = 15%, Germany = 20%, Italy = 20%, UK = 45%

#### 解答 6

图 10.13 展示了程序清单（程序：**graph6.py**）。饼图以相等的纵横比绘制，使其成为一个圆形。

```python
#--------------------------------------------------
#              Pie Chart
#              =========
#
# This program draws a pie chart for the data:
#
#   France=15%, Germany=20%,Italy=20%,UK=45%
#
# Author: Dogan Ibrahim
# File   : graph6.py
# Date   : October, 2023
#--------------------------------------------------
import matplotlib.pyplot as plt
import numpy as np

labels = "France", "Germany", "Italy", "UK"
sizes = [15, 20, 20, 45]

x, chrt = plt.subplots()
chrt.pie(sizes, labels=labels)
chrt.axis('equal')
plt.show()
```

图 10.13 程序清单。

程序绘制的饼图如图 10.14 所示。

图 10.14 程序绘制的饼图。

我们可以通过指定要突出的部分来突出显示饼图的某些部分。例如，要突出我们示例中的第四项，我们可以使用以下语句：

```python
Explode = (0, 0, 0, 0.1)            # specify the amount to be exploded
```

突出显示的程度由我们指定的值决定。此外，可以使用以下语句将每个部分的百分比写入饼图元素内部：

```python
autopct='%1.1f%%'                   # specify 1 digit after the decimal point
```

如果需要，饼图的部分可以添加阴影以赋予其 3D 效果。这可以使用以下语句完成：

```python
shadow=True
```

图 10.15（程序：**graph7.py**）中展示的程序利用了上述功能，生成的饼图如图 10.16 所示。

```python
#---------------------------------------
#                   Pie Chart
#                   =========
#
# This program draws a pie chart for the data:
#
#   France=15%, Germany=20%,Italy=20%,UK=45%
#
# Part UK is exploded in this graph. Also, the
```

#### 示例 7

编写一个程序，为以下数据绘制条形图：

France = 10, Italy = 8, Germany = 6, UK = 2

#### 解答 7

图 10.17 展示了程序清单（程序：**graph8.py**）。在为每个条形指定了数值后，条形图即被绘制出来。

```python
#----------------------------------------------
#              Bar Chart
#              =========
#
# This program draws a bar chart for the data:
#   France=10, Italy=8,Germany=6,UK=2
#
# Author: Dogan Ibrahim
# File   : graph8.py
# Date   : October, 2023
#----------------------------------------------
import matplotlib.pyplot as plt
import numpy as np

labels = ("France", "Germany", "Italy", "UK")
pos = np.arange(len(labels))
values = [10, 8, 6, 2]

plt.bar(pos, values, align='center',alpha=0.5)
plt.xticks(pos, labels)
plt.ylabel('MB/s')
plt.title('Internet Speed')
plt.show()
```

图 10.17 程序清单。

图 10.18 展示了程序绘制的图形。

![](img/639a9ec763462a511fb3f632bf5f740d_189_0.png)

图 10.18 程序绘制的图形。

你可以通过将语句 `plt.bar` 替换为 `plt.barh` 来绘制水平条形图。

### 10.3 项目 1 – RC 暂态电路分析 - 充电

**描述：** 本项目旨在通过绘制时间响应来分析充电 RC 暂态电路。

**背景信息：** RC 电路广泛应用于许多无线电和通信电路中。一个典型的 RC 暂态电路由一个电阻与一个电容串联组成，如图 10.19 所示。当开关闭合时，电容两端的电压以时间常数 T = RC 呈指数上升。

![](img/639a9ec763462a511fb3f632bf5f740d_189_1.png)

图 10.19 充电 RC 电路。

用数学公式表示，假设电容初始时已放电，当开关闭合时，电容两端的电压上升由以下公式给出：

$Vc = Vin(1 - e^{-t/RC})$

初始时，电容两端电压为 0V，在稳态下，电容两端电压等于 Vin。时间常数是输出电压上升到其最终值约 63.2% 所需的时间。

**程序清单：** 图 10.20 展示了程序清单（程序：**RCrise.py**）。在显示标题后，程序从键盘读取输入电压 Vin 以及电阻和电容的值。然后，程序计算时间常数 **T=RC**，显示时间常数，并绘制电路的时间响应。图形绘制时，时间值（x 轴）从 0 变化到 6T，并取 50 个点来绘制图形。时间常数也写在图形上的点（时间常数，Vin / 2）处。水平轴单位为秒，垂直轴单位为伏特。

```python
#--------------------------------------------------
#              RC TRANSIENT RESPONSE
#              ====================
#
# This program reads the R and C values and then
# calculates and displays the time constant. Also,
# the time response of the circuit is drawn
#
# Author: Dogan Ibrahim
# File   : RCrise.py
# Date   : October, 2024
#--------------------------------------------------
import matplotlib.pyplot as plt
import numpy as np
import math

print("RC Transient Response")
print("=====================")

#
# Read Vin, R and C
#
Vin = float(input("Enter Vin in Volts: "))
R = float(input("Enter R in Ohms: "))
C = float(input("Enter C in microfarads: "))
C = C / 1000000.0

#
# Calculate and display time constant
#
T = R * C
F = 6.0 * T
N = F / 50.0
print("Time constant = %f seconds" %(T))

#
# Now plot the time response
#
x = np.arange(0, F, N)
y = [(Vin * (1.0 - math.exp(-i/T))) for i in x]

plt.plot(x, y)
plt.xlabel("Time (s)")
plt.ylabel("Capacitor Volts")
plt.title("RC Response")
plt.grid(True)
TC = "T="+str(T)+"s"
plt.text(T, Vin/2, TC)
plt.show()
```

图 10.20 程序清单。

图 10.21 展示了程序显示的一个示例图形。在此示例中，使用了以下输入值（见图 10.22）：

- Vin = 10 伏特
- R = 100 欧姆
- C = 10 微法拉

计算得到的时间常数为 0.1 秒。

![](img/639a9ec763462a511fb3f632bf5f740d_191_0.png)

图 10.21 程序绘制的图形。

![](img/639a9ec763462a511fb3f632bf5f740d_192_0.png)

图 10.22 示例程序的输入值。

### 10.4 项目 2 – RC 暂态电路分析 - 放电

**描述：** 本案例研究旨在通过绘制时间响应来分析放电 RC 暂态电路。

**背景信息：** 在本案例研究中，使用了如图 10.23 所示的 RC 电路。我们假设在开关 s1 闭合后电容已完全充电。然后我们闭合开关 s2，使电容通过电阻 R 放电。电容两端电压的时间响应由以下公式给出：

$Vc = Vo e^{-t/RC}$ (10.2)

其中 Vo 是 s2 闭合前电容两端的初始电压（通常与 Vin 相同）。同样，T=RC 被称为电路的时间常数。

![](img/639a9ec763462a511fb3f632bf5f740d_192_1.png)

图 10.23 放电 RC 电路。

**程序清单：** 图 10.24 展示了程序清单（程序：**RCfall.py**）。在显示标题后，程序从键盘读取电容两端的初始电压（Vo）以及电阻和电容的值。然后，程序计算时间常数 **T=RC**，显示时间常数，并绘制电路的时间响应。图形绘制时，时间值（x 轴）从 0 变化到 6T，并取 50 个点来绘制图形。时间常数也写在图形上的点（时间常数，Vo / 2）处。水平轴单位为秒，垂直轴单位为伏特。

```python
#--------------------------------------------------
#              RC TRANSIENT RESPONSE
#              ====================
#
# This program reads the R and C values and then
# calculates and displays the time constant. Also,
# the time response of the circuit is drawn as the
# capacitor is discharged
#
# Author: Dogan Ibrahim
# File   : RCfall.py
# Date   : October, 2024
#--------------------------------------------------
import matplotlib.pyplot as plt
import numpy as np
import math

print("RC Transient Response")
print("====================")

#
# Read Vo, R and C
#
Vo = float(input("Enter Initial Capacitor Voltage in Volts: "))
R = float(input("Enter R in Ohms: "))
C = float(input("Enter C in microfarads: "))
C = C / 1000000.0

#
# Calculate and display time constant
#
T = R * C
F = 6.0 * T
N = F / 50.0
print("Time constant = %f seconds" %(T))

#
# Now plot the time response
#
x = np.arange(0, F, N)
y = [(Vo * (math.exp(-i/T))) for i in x]

plt.plot(x, y)
plt.xlabel("Time (s)")
plt.ylabel("Capacitor Volts")
plt.title("RC Response")
plt.grid(True)
TC = "T="+str(T)+"s"
plt.text(T, Vo/2, TC)
plt.show()
```

图 10.24 程序清单。

图 10.25 展示了程序显示的一个示例图形。在此程序中，使用了以下输入值（见图 10.26）：

- 初始电容电压 = 10 伏特
- R = 1000 欧姆
- C = 100 微法拉

计算得到的时间常数为 0.1 秒。

![](img/639a9ec763462a511fb3f632bf5f740d_194_0.png)

图 10.25 程序绘制的图形。

![](img/639a9ec763462a511fb3f632bf5f740d_194_1.png)

图 10.26 示例程序的输入值。

### 10.5 暂态 RL 电路

暂态电阻-电感电路的时间响应与 RC 电路类似。当电路连接到值为 Vin 的直流电源时，电路中的电流呈指数上升，由以下公式给出：

$$i = \frac{Vin}{R} \left(1 - e^{-Rt/L}\right)$$

其中，Vin 单位为伏特，R 单位为欧姆，L 单位为亨利，t 单位为秒。该电路的时间常数为 T = L/R。

当电流达到其稳态值后，断开直流电源并短接引线会导致电路中的电流呈指数衰减，其计算公式如下：

$$i = \frac{V_o}{R} e^{-Rt/L}$$

(10.4)

其中，Vo 是电感两端的初始电压。

RL 电路的暂态响应与 RC 电路的暂态响应类似，因此本书不再进一步讨论。

### 10.6 项目 3 – RCL 暂态电路分析

**描述：** 本案例研究通过绘制二阶串联 RLC 电路的时间响应，来分析其暂态响应。

**背景信息：** RLC 电路（图 10.27）是一个二阶系统，当在其端子上施加直流电压时，根据元件值的不同，它可以有三种工作模式。

![](img/639a9ec763462a511fb3f632bf5f740d_195_0.png)

图 10.27 RLC 电路。

**欠阻尼模式：** 当满足以下条件时，即为此模式：

$$R < 2\sqrt{\frac{L}{C}}$$

(10.5)

当直流电压施加到电路时，电路中的电流由以下公式给出：

$$i(t) = \frac{V_{in}}{W L \sqrt{1-\xi^2}} e^{-\xi W t} \sin\left(W t \sqrt{1-\xi^2}\right)$$

(10.6)

其中：

$W = \frac{1}{\sqrt{LC}}$ 且 $\xi = \frac{R}{2} \sqrt{\frac{C}{L}} < 1$ (10.7)

**临界阻尼模式：** 在此工作模式下，满足以下条件：

$R = 2 \sqrt{\frac{L}{C}}$ (10.8)

当直流电压施加到电路时，电路中的电流由以下公式给出：

$i(t) = \frac{Vin}{L} t e^{-Wt}$ (10.9)

其中：

$W = \frac{1}{\sqrt{LC}}$ 且 $\xi = \frac{R}{2} \sqrt{\frac{C}{L}} = 1$ (10.10)

**过阻尼模式：** 在此工作模式下，满足以下条件：

$R > 2 \sqrt{\frac{L}{C}}$ (10.11)

当直流电压施加到电路时，电路中的电流由以下公式给出：

$i(t) = \frac{Vin}{WL\sqrt{\xi^2-1}} e^{-\xi Wt} \sinh(Wt\sqrt{\xi^2-1})$ (10.12)

其中：

$W = \frac{1}{\sqrt{LC}}$ 且 $\xi = \frac{R}{2} \sqrt{\frac{C}{L}} > 1$ (10.13)

**程序清单：** 图 10.28 显示了程序清单（程序：**RLC.py**）。程序开始时显示一个标题，然后读取输入电压、电阻、电容和电感的值，并分别存储在变量 Vin、R、C 和 L 中。接着，程序根据 $\xi$ 的值确定电路将工作在何种模式。然后，使用三个函数（每个模式一个）来计算并绘制电路的暂态响应。电路的模式显示在图表上坐标 (3T, 0) 处，其中 T = 2n/W。在所有图表中，使用 80 个点来绘制从 0 到 6T 的点。

```
#--------------------------------------------------
#           RLC TRANSIENT RESPONSE
#           ====================
#
# This program reads the R,L,C values and then
# calculates and displays the transient response
#
# Author: Dogan Ibrahim
# File   : RLC.py
# Date   : October, 2024
#--------------------------------------------------
import matplotlib.pyplot as plt
import numpy as np
import math
global x, y, z

def critically_damped():
    global x,y
    x = np.arange(0, F, N)
    y = [Vin*((1/L) * i * math.exp(-i*w)) for i in x]

def underdamped():
    global x,y,z
    x = np.arange(0, F, N)
    zeta = math.sqrt(1 - z*z)
    y = [Vin*(1/(w*L*zeta)*(math.exp(-z*w*i))*math.sin(w*i*zeta)) for i in x]

def overdamped():
    global x,y,z
    x = np.arange(0, F, N)
    y = [Vin*(1/(w*L*(math.sqrt(z*z-1))))*(math.exp(-z*w*i))*\nmath.sinh(w*i*math.sqrt(z*z-1)) for i in x]


print("RLC Transient Response")
print("========================")

#
# Read Vin, R,C and L
#
Vin = float(input("Enter Vin in Volts: "))
R = float(input("Enter R in Ohms: "))
C = float(input("Enter C in microfarads: "))
C = C / 1000000.0
L = float(input("Enter L in millihenries: "))
L = L / 1000.0
w = math.sqrt(1/(L * C))
z = (R/2) * math.sqrt(C / L)
T = (2.0 * math.pi) / w
F = 6 * T
N = F / 80.0

#
# Find the mode of operation
#
mode = R - 2.0 * math.sqrt(L / C)
if abs(mode) < 0.01:
    case = 2
    md = "Critically Damped"
    critically_damped()
elif mode < 0:
    case = 1
    md = "Underdamped"
    underdamped()
elif mode > 0:
    case = 3
    md = "Overdamped"
    overdamped()

#
# Now plot the time response
#
plt.plot(x, y)
plt.xlabel("Time (s)")
plt.ylabel("Current")
plt.title("RLC Response")
plt.grid(True)
plt.text(3*T,0, md)
plt.show()
```

图 10.28 程序清单。

图 10.29 显示了使用以下值的程序典型运行结果：

- Vin = 10 伏特
- R = 10 欧姆
- C = 100 微法拉
- L = 200 微亨利

![](img/639a9ec763462a511fb3f632bf5f740d_199_0.png)

图 10.29 电路的响应。

### 10.7 项目 4 – 温度、压力和湿度测量 – 在屏幕上显示

**描述：** 在本项目中，使用 BME280 传感器模块读取环境温度、压力和湿度，并将读数显示在屏幕上。

**框图：** 图 10.30 显示了项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_199_1.png)

图 10.30 项目的框图。

#### BME280 传感器模块

BME280 模块（图 10.31）是一种低成本传感器，用于测量环境温度、大气压力和湿度。该模块通过 I²C（或 SPI）总线接口工作，具有 SDA、SCL、Vin 和 GND 引脚。该模块的基本规格如下：

- 工作电压：1.2 至 3.6 V
- 接口：I²C 或 SPI
- 电流消耗：1.8 µA
- 湿度传感器响应时间：1 秒
- 湿度传感器精度：±3%
- 压力传感器范围：300 至 1100 hPa
- 温度范围：-40 至 +85ºC

![](img/639a9ec763462a511fb3f632bf5f740d_200_0.png)

*图 10.31 BME280 传感器模块。*

**电路图：** 项目电路图如图 10.32 所示。模块连接到 BeagleY-AI 的 SDA（引脚 3）和 SCL（引脚 5）引脚。+3.3 V 电源从引脚 1 提供。

![](img/639a9ec763462a511fb3f632bf5f740d_200_1.png)

*图 10.32 项目的电路图。*

BME280 的默认地址是 0x76。电路搭建完成后，可以通过输入以下命令来确认（图 10.33）：

```
i2cdetect -r-y 1
```

![](img/639a9ec763462a511fb3f632bf5f740d_201_0.png)

**程序清单：** 图 10.34 显示了程序清单（**bme280.py**）。在运行程序之前，需要加载 BME280 库。步骤如下（忽略警告信息）：

- git clone https://github.com/MarcoAndreaBuchmann/bme280pi.git
- cd bme280pi
- sudo python3 setup.py install

传感器库可以按如下方式导入到你的 Python 程序中：

```
from bme280pi import Sensor
sensor = Sensor()
```

在程序开始时，如上所述导入 BME280 传感器库，并指定传感器地址。在主程序循环内，每 5 秒读取一次温度、大气压力和湿度，并将其显示在屏幕上。

```
#-----------------------------------------------------------------------
#           TEMPERATURE,ATMOSPHERIC PRESSURE AND HUMIDITY
#           ==========================================
#
# This program reads the ambient temperature, atmospheric
# pressure, and humidity using a BME280 sensor module. The
# readings are dislayed on the screen every 5 seconds
#
# Program: bme280.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#-----------------------------------------------------------------------
from time import sleep
from bme280pi import Sensor
sensor = Sensor(address = 0x76)

while True:                                    # infinite loop
    data = sensor.get_data()                   # get sensor data
    temperature = data['temperature']          # temperature
    pressure = data['pressure']                # pressure
    humidity = data['humidity']                # humidity
    print("Temperature = %5.2f C" %temperature)
    print("Pressure = %d hPa" %pressure)
    print("Humidity = %d" %humidity)
    print("")
    sleep(5)
```

图 10.34 程序清单。

图 10.35 显示了程序的示例输出。

```
beagle@beagle:~$ python bme280.py
Temperature = 21.84 C
Pressure = 1016 hPa
Humidity = 0

Temperature = 21.83 C
Pressure = 1015 hPa
Humidity = 0

Temperature = 22.47 C
Pressure = 1015 hPa
Humidity = 0

Temperature = 23.33 C
Pressure = 1015 hPa
Humidity = 0
```

图 10.35 程序输出。

### 10.8 项目 5 – 温度、压力和湿度测量 – 绘制数据

**描述：** 本项目与前一个项目非常相似，但此处数据绘制在 GUI 桌面上。

项目的框图和电路图与图 10.30 和图 10.32 相同。

**程序清单：** 图 10.36 显示了程序清单（**bme280plot.py**）。传感器数据收集 60 秒，其中温度、压力和湿度分别存储在 **t[]**、**p[]** 和 **h[]** 中。时间（以秒为单位）存储在 **tim[]** 中。程序运行时，会显示消息 **Collecting data...**。收集的数据如图 10.37 所示进行绘制。请注意，您可以使用屏幕底部的水平箭头工具调整图表在屏幕上的位置。

# 绘制温度、气压和湿度
# ================================================
#
# 本程序使用BME280传感器模块读取环境温度、气压和湿度，并将读数绘制在桌面上。
#
# 程序：bme280plot.py
# 日期：2024年10月
# 作者：Dogan Ibrahim
#-----------------------------------------------------------------------
from time import sleep
from bme280pi import Sensor
import matplotlib.pyplot as plt

sensor = Sensor(address = 0x76)

p = [0]*60
t=[0]*60
h=[0]*60
data = [0]*60
tim=[0]*60
print("正在收集数据...")

for i in range(60):
    data=sensor.get_data()
    tim[i]=i
    p[i] =int(data['pressure'])
    t[i] = int(data['temperature'])
    h[i] = int(data['humidity'])
    sleep(0.1)

plt.figure()
plt.subplot(2, 2, 1)
plt.plot(tim,t)
plt.title("温度 (C)")
plt.grid()

plt.subplot(2, 2, 2)
plt.plot(tim,p)
plt.title("气压 (hPa)")
plt.grid()

plt.subplot(2, 2, 3)
plt.plot(tim,h)
plt.title("相对湿度 (%)")
plt.grid()
plt.show()

图 10.36 程序清单。

![](img/639a9ec763462a511fb3f632bf5f740d_204_0.png)

图 10.37 程序输出示例。

## 第11章 • 使用4 x 4键盘

### 11.1 概述

键盘是向基于微控制器的系统输入数据的有用设备。在用户需要输入数据或做出选择的便携式应用中，它们尤其有用。在本章中，你将学习如何在BeagleY-AI项目中使用4x4键盘。

### 11.2 项目1 – 使用4x4键盘

**描述：** 这是一个4x4键盘程序。程序读取用户按下的键，并在屏幕上显示其代码。该项目的目的是展示如何在BeagleY-AI项目中使用4x4键盘。

**4x4键盘：** 基于微控制器的项目可以使用多种类型的键盘。在本项目中，使用了一个4x4键盘（见图11.1）。该键盘有数字0到9的按键，以及字母A、B、C、D、*和#。键盘通过8根线与处理器连接，标记为R1到R4（代表行）和C1到C4（代表列）（见图11.2）。

![](img/639a9ec763462a511fb3f632bf5f740d_205_0.png)

图 11.1 4x4键盘。

![](img/639a9ec763462a511fb3f632bf5f740d_206_0.png)

键盘的操作非常简单：列被配置为输入，并且全部设置为高电平，而行被配置为输出。通过列扫描来识别被按下的键。在此过程中，一行被强制拉低，而其他行保持高电平。然后，扫描每一列的状态，如果发现某一列为低电平，则该列与该行的交点就是被按下的键。此过程对所有行重复进行。

**框图：** 图11.3显示了框图。

![](img/639a9ec763462a511fb3f632bf5f740d_206_1.png)

**电路图：** 项目的电路图如图11.4所示。4x4键盘连接到BeagleY-AI的以下GPIO引脚。列引脚通过外部10千欧电阻上拉至+3.3V：

| 键盘引脚 | BeagleY-AI引脚 |
| :--- | :--- |
| R1 | GPIO 4 |
| R2 | GPIO17 |
| R3 | GPIO27 |
| R4 | GPIO22 |
| C1 | GPIO10 |
| C2 | GPIO9 |
| C3 | GPIO11 |
| C4 | GPIO5 |

![](img/639a9ec763462a511fb3f632bf5f740d_207_0.png)

*图 11.4 电路图。*

图11.5显示了项目中使用的4x4键盘的引脚配置。

![](img/639a9ec763462a511fb3f632bf5f740d_208_0.png)

图 11.5 4x4键盘的引脚配置。

**程序清单：** 图11.6显示了程序清单（程序：**keypad.py**）。在程序开始时，配置了列和行引脚。行被配置为输出，列被配置为输入。所有行最初都设置为高电平。函数**GetChar()**等待按键被按下，然后将按键返回给调用代码。此函数调用函数**ReadRow()**。**ReadRow()**接受两个参数：行号和该行上的键盘字符。它扫描列，如果某一列处于低电平状态，则函数返回该列对应的键盘字符。然后程序调用**GetChar()**并在屏幕上显示被按下的键。

```
#-----------------------------------------------------------------------
#
#               4 x 4 键盘
#               ============
#
# 本程序将一个4 x 4键盘连接到BeagleY-AI。
# 程序在屏幕上显示被按下的键
#
# 程序：keypad.py
# 日期：2024年10月
# 作者：Dogan Ibrahim
#-----------------------------------------------------------------------
import gpiod
from time import sleep

#
# 行引脚
#
ROW1 = gpiod.find_line('GPIO4')
ROW2 = gpiod.find_line('GPIO17')
ROW3 = gpiod.find_line('GPIO27')
ROW4 = gpiod.find_line('GPIO22')

#
# 列引脚
#
COL1 = gpiod.find_line('GPIO10')
COL2 = gpiod.find_line('GPIO9')
COL3 = gpiod.find_line('GPIO11')
COL4 = gpiod.find_line('GPIO5')

#
# 行配置为输出
#
ROW1.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
ROW2.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
ROW3.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
ROW4.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

ROW1.set_value(1)
ROW2.set_value(1)
ROW3.set_value(1)
ROW4.set_value(1)

#
# 列配置为输入（硬件上拉高电平）
#
COL1.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
COL2.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
COL3.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
COL4.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)

#
# 此函数将一行设置为0，然后找出
# 哪一列的键被按下
#
def ReadRow(line, char):
    x = 'E'
    line.set_value(0)
    if COL1.get_value() == 0:
        x = char[0]
    if COL2.get_value() == 0:
        x = char[1]
    if COL3.get_value() == 0:
        x = char[2]
    if COL4.get_value() == 0:
        x = char[3]
    line.set_value(1)
    return x

#
# 此函数等待键盘上的字符被按下
#
def GetChar():
    r = 'E'
    while r == 'E':
        a = ReadRow(ROW1, ["1","2","3","A"])
        b = ReadRow(ROW2, ["4","5","6","B"])
        c = ReadRow(ROW3, ["7","8","9","C"])
        d = ReadRow(ROW4, ["*","0","#","D"])
        if  a != 'E':
            r = a
        elif b !='E':
            r = b
        elif c != 'E':
            r = c
        elif d != 'E':
            r = d
        sleep(0.1)
    return r

c = GetChar()                # 等待按键
print (c)                    # 显示被按下的键
```

图 11.6 程序清单。

## 在程序中导入键盘函数

将键盘函数导入到一个文件中比每次使用时都重新编写它们要容易得多。这可以通过将所有函数收集到一个单独的文件中，然后在Python程序的开头导入该文件来实现。图11.7显示了一个名为**keypadfuncs.py**的程序，它可以导入到你的程序中。此文件必须放置在你的默认目录（/home/beagle）中。请注意，键盘的行和列必须连接到与本项目中相同的BeagleY-AI GPIO引脚。

```
#-----------------------------------------------------------------------
#
#                   4 x 4 键盘
#                   =============
#
# 本程序将一个4 x 4键盘连接到BeagleY-AI。
# 程序在屏幕上显示被按下的键
#
# 程序：keypad.py
# 日期：2024年10月
# 作者：Dogan Ibrahim
#-----------------------------------------------------------------------
import gpiod
from time import sleep

#
# 行引脚
#
ROW1 = gpiod.find_line('GPIO4')
ROW2 = gpiod.find_line('GPIO17')
ROW3 = gpiod.find_line('GPIO27')
ROW4 = gpiod.find_line('GPIO22')

#
# 列引脚
#
COL1 = gpiod.find_line('GPIO10')
COL2 = gpiod.find_line('GPIO9')
COL3 = gpiod.find_line('GPIO11')
COL4 = gpiod.find_line('GPIO5')

#
# 行配置为输出
#
ROW1.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
ROW2.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
ROW3.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)
ROW4.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

ROW1.set_value(1)
ROW2.set_value(1)
ROW3.set_value(1)
ROW4.set_value(1)

#
# 列配置为输入（硬件上拉高电平）
#
COL1.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
COL2.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
COL3.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)
COL4.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_IN)

#
# 此函数将一行设置为0，然后找出
# 哪一列的键被按下
#
def ReadRow(line, char):
    x = 'E'
    line.set_value(0)
    if COL1.get_value() == 0:
        x = char[0]
    if COL2.get_value() == 0:
        x = char[1]
    if COL3.get_value() == 0:
        x = char[2]
    if COL4.get_value() == 0:
        x = char[3]
    line.set_value(1)
    return x

#
# 此函数等待键盘上的字符被按下
#
def GetChar():
    r = 'E'
    while r == 'E':
        a = ReadRow(ROW1, ["1","2","3","A"])
        b = ReadRow(ROW2, ["4","5","6","B"])
        c = ReadRow(ROW3, ["7","8","9","C"])
        d = ReadRow(ROW4, ["*","0","#","D"])
        if  a != 'E':
            r = a
        elif b !='E':
            r = b
        elif c != 'E':
            r = c
        elif d != 'E':
            r = d
        sleep(0.1)
    return r

c = GetChar()                # 等待按键
print (c)                    # 显示被按下的键
```

### 11.3 项目2 – 带键盘和LCD的电子密码锁

**描述：** 这是一个电子锁项目，使用继电器来开门。程序中设置了一个4位数的密码。用户必须输入正确的密码才能开门。

**框图：** 图11.9展示了该项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_213_0.png)

*图11.9 框图。*

**电路图：** 电路图如图11.10所示。LCD的连接方式与之前的LCD项目相同。键盘的连接方式与前一个项目相同。一个继电器连接到BeagleY-AI的GPIO21（引脚40）。

![](img/639a9ec763462a511fb3f632bf5f740d_214_0.png)

*图11.10 电路图。*

**程序清单：** 图11.11展示了程序清单（**lock.py**）。程序开始时初始化LCD。密码被设置为“1357”。然后程序显示**Code:**，并等待用户输入正确的密码。如果输入了正确的密码，将显示消息**Door Opened**，继电器开启20秒。这段时间后，继电器关闭。如果输入了错误的密码，将显示消息**Error**持续5秒，并要求用户重新输入正确的密码。

```python
#--------------------------------------------------
#
#           KEYPAD OPERATED LOCK
#           ====================
#
# In this program a door (or a safe) is opened via a relay.
# The user is required to enter the correct secret code for
# the door to open. Once opened the door stays open for 20 secs
#
# Program: lock.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#--------------------------------------------------
import gpiod
from time import sleep
from lcd_api import LcdApi
from i2c_lcd import I2cLcd
from keypadfuncs import GetChar

Relay = gpiod.find_line('GPIO21')
Relay.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

Relay.set_value(0)

I2C_ADDR = 0x27
I2C_NUM_ROWS = 2
I2C_NUM_COLS = 16

mylcd = I2cLcd(1, I2C_ADDR, I2C_NUM_ROWS, I2C_NUM_COLS)
mylcd.clear()

Codea = "1"
Codeb = "3"
Codec = "5"
Coded = "7"

while True:
    mylcd.move_to(0, 0)
    mylcd.putstr("Code: ")
    a = GetChar()
    b = GetChar()
    c = GetChar()
    d = GetChar()

    if (a == Codea and b == Codeb and c == Codec and d == Coded):
        mylcd.clear()
        mylcd.putstr("Door Opened")
        Relay.set_value(1)
        sleep(20)
        Relay.set_value(0)
        mylcd.clear()
```

*图11.11 程序清单。*

**建议修改：** 修改图11.11中的程序，使得如果连续3次输入错误密码，锁将禁用10分钟。

## 第12章 • I²C、SPI总线和PWM项目

### 12.1 概述

I²C和SPI总线是微控制器系统中使用的两种非常重要的外设总线。微控制器应用中的大多数传感器都基于使用其中一种总线。在本章中，你将学习如何在一些简单的项目中将这些总线与BeagleY-AI一起使用。

### 12.2 项目1 - I²C端口扩展器

**描述：** 本节给出了一个简单的项目，以展示如何在程序中使用I²C功能。在这个项目中，使用I²C总线兼容的端口扩展器芯片（MCP23017）为BeagleY-AI提供额外的16个I/O端口。这在需要大量I/O端口的应用中非常有用。在这个项目中，一个LED连接到MCP23017的端口引脚GPA0（引脚21），LED每秒闪烁一次以验证程序的操作。LED串联一个470欧姆的限流电阻。

**目标：** 本项目旨在展示如何在BeagleY-AI项目中使用I²C总线。

**框图：** 项目的框图如图12.1所示。

![](img/639a9ec763462a511fb3f632bf5f740d_216_0.png)

*图12.1 项目的框图。*

#### MCP23017

MCP23017是一款28引脚芯片，具有以下特性。引脚配置如图12.2所示：

- 16个双向I/O端口
- I2C总线上最高1.7 MHz的操作速度
- 中断功能
- 外部复位输入
- 低待机电流
- +1.8 V至+5.5 V工作电压
- 3个地址引脚，因此I2C总线上最多可使用8个设备
- 28引脚DIL封装

![](img/639a9ec763462a511fb3f632bf5f740d_217_0.png)

引脚描述见表12.1。

| 引脚 | 描述 |
|---|---|
| GPA0-GPA7 | 端口A引脚 |
| GPB0-GPB7 | 端口B引脚 |
| VDD | 电源 |
| VSS | 接地 |
| SDA | I2C数据引脚 |
| SCL | I2C时钟引脚 |
| RESET | 复位引脚 |
| A0-A2 | I2C地址引脚 |

*表12.1 MCP23017引脚描述*

MCP23017使用引脚A0到A2进行寻址。表12.2显示了地址选择。在这个项目中，地址引脚接地，因此芯片的地址是0x20。芯片地址是7位宽，最低位根据我们是希望从芯片读取数据还是向芯片写入数据而分别设置为1或0。由于在这个项目中，我们将向MCP23017写入数据，最低位应为0，使得芯片字节地址（也称为**设备操作码**）为0x40。

| A2 | A1 | A0 | 地址 |
|---|---|---|---|
| 0 | 0 | 0 | 0x40 |
| 0 | 0 | 1 | 0x21 |
| 0 | 1 | 0 | 0x22 |
| 0 | 1 | 1 | 0x23 |
| 1 | 0 | 0 | 0x24 |
| 1 | 0 | 1 | 0x25 |
| 1 | 1 | 0 | 0x26 |
| 1 | 1 | 1 | 0x27 |

*表12.2 MCP23017的地址选择*

MCP23017芯片有8个内部寄存器，可以配置其操作。该设备可以通过配置位IOCON.BANK以16位模式或两个8位模式运行。上电时，该位被清零，默认选择两个8位模式。

端口引脚的I/O方向由寄存器IODIRA（地址0x00）和IODIRB（地址0x01）控制。将这些寄存器中的位清零会将相应的端口引脚设置为输出。类似地，将这些寄存器中的位置1会将相应的端口引脚设置为输入。GPIOA和GPIOB寄存器地址分别为0x12和0x13。如图12.3所示。

![](img/639a9ec763462a511fb3f632bf5f740d_218_0.png)

**电路图：** 图12.4展示了项目的电路图。注意，端口扩展器的I²C引脚连接到BeagleY-AI的GPIO2（SDA）和GPIO3（SCL）引脚。LED连接到MCP23017的端口引脚GPA0（引脚21）。MCP23017的地址选择位全部接地。

![](img/639a9ec763462a511fb3f632bf5f740d_218_1.png)

更多关于MCP23017芯片的信息可从数据手册中获取：

http://docs-europe.electrocomponents.com/webdocs/137e/0900766b8137eed4.pdf

**程序清单：** 图12.5展示了程序清单（程序：**MCP23017**）。在程序开始时，GPIOA被配置为输出。然后，创建一个无限循环，LED在每次输出之间延迟一秒后开启和关闭。函数**bus.write_byte_data()**向指定的I²C设备地址和指定的寄存器地址写入一个字节。

```python
#=============================================================
#                   PORT EXPANDER
#                   ============
#
# In this project a MCP23017 type port expander chip is used to
# provide 16 additional I/O ports to the BeagleY-AI. As an example,
# an LED is connected to the chip and the LED is flashed every second
# with one second delay between each output
#
# Author: Dogan Ibrahim
# File   : MCP23017.py
# Date   : November 2024
#=============================================================
import smbus
import time

bus = smbus.SMBus(1)                    # Using i2c bus1
addr = 0x20                             # MCP23017 address
MCP_GPIOA_REG = 0x12                    # MCP23017 GPIOA address
MCP_IODIRA_REG = 0

bus.write_byte_data(addr,MCP_IODIRA_REG,0)    # Configure as output

while True:
    bus.write_byte_data(addr,MCP_GPIOA_REG,1)  # LED ON
    time.sleep(1)
    bus.write_byte_data(addr, MCP_GPIOA_REG,0) # LED OFF
    time.sleep(1)
```

*图12.5 程序清单。*

### 12.3 项目2 - SPI ADC - 电压表

**描述：** 这是一个电压表项目。由于BeagleY-AI没有板载模数转换器（ADC），本项目使用了一个外部ADC芯片（MCP3002）。待测电压被施加到ADC上，其值显示在屏幕上。

**框图：** 图12.6展示了框图。

![](img/639a9ec763462a511fb3f632bf5f740d_220_0.png)

*图12.6 框图。*

#### 12.3.1 SPI总线

MCP3002 ADC芯片通过SPI总线工作。在本节中总结SPI总线的操作是有用的。

SPI总线是一种常用的协议，用于将传感器和许多其他设备连接到微控制器。SPI总线是一种主从类型的总线协议。在此协议中，一个设备（微控制器）被指定为主设备，一个或多个其他设备（通常是传感器）被指定为从设备。在最小总线配置中，有一个主设备和一个从设备。主设备与从设备建立通信，并控制总线上的所有活动。

图12.7展示了一个具有一个主设备和3个从设备的SPI示例。SPI总线使用3个信号：时钟（SCK）、数据输入（SDI）和数据输出（SDO）。主设备的SDO连接到从设备的SDI，从设备的SDO连接到主设备的SDI。主设备生成SCK信号以启用总线上的数据传输。在每个时钟脉冲中，一位数据从主设备传输到从设备，或从从设备传输到主设备。通信仅在主设备和从设备之间进行，从设备之间不能相互通信。重要的是要注意，任何时候只能有一个从设备处于活动状态，因为没有机制可以同时识别多个从设备。因此，从设备具有使能线（例如，片选（CS）或芯片使能（CE）），通常由主设备控制。主设备与多个从设备之间的典型通信如下：

- 主设备使能从设备1
- 主设备发送SCK信号以读取或写入数据到从设备1
- 主设备禁用从设备1并使能从设备2
- 主设备发送SCK信号以读取或写入数据到从设备2
- 根据需要继续上述过程

![](img/639a9ec763462a511fb3f632bf5f740d_221_0.png)

SPI信号名称也称为MISO（主设备输入，从设备输出）和MOSI（主设备输出，从设备输入）。时钟信号SCK也称为SCLK，CS也称为SSEL或CE。在本章的SPI项目中，开发套件是主设备，一个或多个从设备可以连接到总线。通过SPI总线的事务通过使能SCK线开始。然后主设备将SSEL线置为低电平，以便开始数据传输。数据传输涉及两个寄存器，一个在主设备中，一个在从设备中。数据从主设备移出到从设备，最高有效位（MSB）在前。如果要传输更多数据，则重复该过程。当主设备停止发送时钟脉冲并取消选择从设备时，数据交换完成。

主设备和从设备必须就线路上的时钟极性和相位达成一致，这被称为SPI总线模式。这两个设置分别命名为时钟极性（CPOL）和时钟相位（CPHA）。CPOL和CPHA可以具有以下值：

| CPOL | 时钟有效状态 |
| :--- | :--- |
| 0 | 时钟初始为低电平 |
| 1 | 时钟初始为高电平 |

| CPHA | 数据采样边沿 |
| :--- | :--- |
| 0 | 数据在时钟上升沿采样 |
| 1 | 数据在时钟下降沿采样 |

当 CPOL = 0 时，时钟的有效状态为 1，空闲状态为 0。对于 CPHA = 0，数据在时钟的上升沿被采样，在下降沿被移出。对于 CPHA = 1，数据在时钟的下降沿被采样，在上升沿被移出。

当 CPOL = 1 时，时钟的有效状态为 0，空闲状态为 1。对于 CPHA = 0，数据在时钟的下降沿被采样，在上升沿被输出。对于 CPHA = 1，数据在时钟的上升沿被采样，在下降沿被移出。

BeagleY-AI SPI 总线引脚如下：

- MOSI GPIO10
- MISO GPIO9
- SCLK GPIO11
- CE0 GPIO8

**电路图：** 本项目使用双 MCP3002 ADC 芯片为 BeagleY-AI 提供模拟输入能力。该芯片具有以下特性：

- 10 位分辨率（0 到 1023 量化级别）
- 片上采样保持
- SPI 总线兼容
- 宽工作电压（+2.7 V 至 +5.5 V）
- 75 Ksps 采样率
- 5 nA 待机电流，50 µA 工作电流

MCP3002 是一款逐次逼近型 10 位 ADC，带有片上采样保持放大器。该器件可通过编程配置为差分输入对或双路单端输入。该器件采用 8 引脚封装。图 12.8 显示了 MCP3002 的引脚配置。

![](img/639a9ec763462a511fb3f632bf5f740d_222_0.png)

引脚定义如下：

- Vdd/Vref：电源和参考电压输入
- CH0：通道 0 模拟输入
- CH1：通道 1 模拟输入
- CLK：SPI 时钟输入
- DIN：SPI 串行数据输入
- DOUT：SPI 串行数据输出
- CS/SHDN：片选/关断输入

在本项目中，电源电压和参考电压均设置为 +3.3 V。因此，数字输出码由下式给出：

数字输出码 = 1024 x Vin / 3.3

或，数字输出码 = 310.30 x Vin

每个量化级别对应 3300 mV/1024 = 3.22 mV。因此，例如，输入数据 "00 0000001" 对应 3.22 mV，"00 0000010" 对应 6.44 mV，依此类推。

MCP3002 ADC 有两个配置位：SGL/DIFF 和 ODD/SIGN。这些位位于符号位之后，用于选择输入通道配置。SGL/DIFF 用于选择单端或伪差分模式。ODD/SIGN 位在单端模式下选择使用哪个通道，在伪差分模式下用于确定极性。在本项目中，我们使用通道 0 (CH0) 的单端模式。根据 MCP3002 数据手册，SGL/DIFF 和 ODD/SIGN 必须分别设置为 1 和 0。

图 12.9 显示了项目的电路图，其中待测电压直接施加到 ADC 的 CH0 输入。

![](img/639a9ec763462a511fb3f632bf5f740d_223_0.png)

图 12.9 项目电路图。

**程序清单**：必须在你的 BeagleY-AI 上安装 spidev，定义 SPI overlay，并授予 spidev 权限：

- beagle@beagle:~ $ sudo apt-get install python3-spidev
- 编辑文件 /boot/firmware/extlinux/extlinux.conf 并添加以下行：
    fdt overlays /overlays/k3-am67a-beagley-ai-spidev0.dtbo
- beagle@beagle:~ $ sudo nano /boot/firmware/extlinux/extlinux.conf
- 按 Ctrl+X，然后按 Y 保存并退出编辑器
- 重启你的 BeagleY-AI
    beagle@beagle:~ $ sudo reboot
- 授予 spidev 权限
    beagle@beagle:~ $ sudo chmod ugo+rwx /dev/spidev*

> **注意：** Overlays 位于目录：/boot/firmware/overlays，应添加到文件：/boot/firmware/extlinux/extlinux.conf。

图 12.10 显示了程序清单（**voltmeter.py**）。函数 **get_adc_data** 用于读取模拟数据，其中通道号 (channel_no) 在函数参数中指定为 0 或 1。注意，我们必须向芯片发送起始位，后跟 SGL/DIFF 和 ODD/SIGN 位，以及 MSBF 位。

建议在起始位之前在输入线上发送前导零。这在使用必须一次发送 8 位的基于微控制器的系统时经常这样做。

可以将以下数据作为字节发送到 ADC（SGL/DIFF = 1 且 ODD/SIGN = channel_no），并带有前导零以获得更稳定的时钟周期。通用数据格式为：

```
0000 000S DCM0 0000 0000 0000
```

其中，S = 起始位，D = SGL/DIFF 位，C = ODD/SIGN 位，M = MSBF 位

对于通道 0：0000 0001 1000 0000 0000 0000 (0x01, 0x80, 0x00)

对于通道 1：0000 0001 1100 0000 0000 0000 (0x01, 0xC0, 0x00)

注意，第二个字节可以通过将通道号加 2（使其变为 2 或 3）然后如上所示左移 6 位来发送，从而得到 0x80 或 0xC0。

芯片返回 24 位数据（3 字节），我们必须从这 24 位数据中提取正确的 10 位 ADC 数据。24 位数据采用以下格式（"X" 表示无关位）：

```
XXXX XXXX XXXX DDDD DDDD DDXX
```

假设返回的数据存储在 24 位变量 ADC 中，我们有：

ADC[0] = "XXXX XXXX"
ADC[1] = "XXXX DDDD"
ADC[2] = "DDDD DDXX"

因此，我们可以通过以下操作提取 10 位 ADC 数据：

(ADC[2] >> 2)，因此，低字节 = "00DD DDDD"

以及

(ADC[1] & 15) << 6)，因此，高字节 = "DD DD00 0000"

将低字节和高字节相加，我们得到 10 位转换后的 ADC 数据为：

DD DDDD DDDD

在图 12.10 程序的开头，创建了一个 SPI 实例。函数 **get_adc_data** 从传感器芯片 MCP3002 读取温度，并返回一个介于 0 和 1023 之间的数字值。然后将该值转换为毫伏并在屏幕上显示。图 12.11 显示了项目的一个示例输出，其中输入 CH0 连接到 GND 或 +3.3 V。

```python
#-------------------------------------------------------
#                   VOLTMETER
#                   =========
#
# This is a voltmeter project. The voltage to be measured is applied
# to CH0 input of the MCP3002 ADC. The measured voltage is displayed
# on the screen using a print statement
#
# Program: voltmeter.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#-------------------------------------------------------
import spidev
from time import sleep

#
# Create SPI instance and open the SPI bus
#
spi = spidev.SpiDev()
spi.open(0,0)                # we are using CE0 for CS
spi.max_speed_hz = 4000

#
# This function returns the ADC data read from the MCP3002
#
def get_adc_data(channel_no):
    ADC = spi.xfer2([1, (2 + channel_no) << 6, 0])
    rcv = ((ADC[1] & 15) << 6) + (ADC[2] >> 2)
    return rcv

#
# Start of main program. Read the input voltage and display in mv
#
while True:
    adc = get_adc_data(0)
    mV = adc * 3300.0 / 1023.0        # convert to mV
    print("Voltage = %5.2f mV" %mV)   # display voltage in mV
    sleep(1)                          # wait one second
```

图 12.10 程序清单。

![](img/639a9ec763462a511fb3f632bf5f740d_226_0.png)

图 12.11 程序示例输出。

### 12.4 项目 3 – 电压表 – 输出到 LCD

**描述：** 本项目与上一个项目基本相同，但此处测量的电压显示在 LCD 上。

**框图：** 图 12.12 显示了框图。

![](img/639a9ec763462a511fb3f632bf5f740d_227_0.png)

图 12.12 框图。

**电路图：** 项目的电路图如图 12.13 所示。LCD 和 MCP3002 的连接方式与之前的项目相同。

![](img/639a9ec763462a511fb3f632bf5f740d_227_1.png)

图 12.13 项目电路图。

**程序清单：** 图 12.14 显示了程序清单（**LCDvolt.py**）。该程序与图 12.10 中的程序基本相同，但此处输出发送到 LCD 而不是在屏幕上显示。数据以以下格式显示：

nnnn mV

```python
#---------------------------------------------------------------
#                   VOLTMETER WITH LCD DISPLAY
#                   ========================
#
# This is a voltmeter project. The voltage to be measured is applied
# to CH0 input of the MCP3002 ADC. The measured voltage is displayed
# on the LCD
#
# Program: LCDvolt.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#---------------------------------------------------------------
```

import spidev
from lcd_api import LcdApi
from i2c_lcd import I2cLcd
from time import sleep

#
# 创建 SPI 实例并打开 SPI 总线
#
spi = spidev.SpiDev()
spi.open(0,0)                    # 我们使用 CE0 作为片选
spi.max_speed_hz = 4000

I2C_ADDR = 0x27
I2C_NUM_ROWS = 2
I2C_NUM_COLS = 16

mylcd = I2cLcd(1,I2C_ADDR,I2C_NUM_ROWS,I2C_NUM_COLS)
mylcd.clear()

#
# 此函数返回从 MCP3002 读取的 ADC 数据
#
def get_adc_data(channel_no):
    ADC = spi.xfer2([1, (2 + channel_no) << 6, 0])
    rcv = ((ADC[1] & 15) << 6) + (ADC[2] >> 2)
    return rcv

#
# 主程序开始。读取电压并显示
#
while True:
    adc = get_adc_data(0)
    mV = adc * 3300.0 / 1023.0    # 转换为毫伏
    disp = str(mV)[:4] + " mV"
    mylcd.move_to(0,0)
    mylcd.putstr(disp)
    sleep(2)
    mylcd.clear()

图 12.14 程序清单。

### 12.5 项目 4 – 模拟温度传感器温度计 – 输出到屏幕

**描述：** 在本项目中，使用模拟温度传感器芯片测量环境温度，然后每秒在屏幕上显示一次。温度通过外部 ADC 读取，与上一个项目类似。本项目的目标是展示如何使用模拟温度传感器芯片读取环境温度并在显示器上显示。

**框图：** 图 12.15 显示了该项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_229_0.png)

*图 12.15 项目框图。*

**电路图：** 本项目使用双 MCP3002 ADC 芯片为 BeagleY-AI 提供模拟输入功能。图 12.16 显示了该项目的电路图。一个 TMP36DZ 型模拟温度传感器芯片连接到 ADC 的 CH0 通道。TMP36DZ 是一个 3 引脚的小型传感器芯片，引脚为：Vs、GND 和 Vo。Vs 连接到 +3.3 V，GND 连接到系统地，Vo 是模拟输出电压。摄氏温度由以下公式给出：

温度 = (Vo – 500) / 10

其中，Vo 是传感器输出电压，单位为毫伏。

ADC 的 CS、Dout、CLK 和 Din 引脚分别连接到 BeagleY-AI 的 SPI 引脚 CE0、MISO、SCLK 和 MOSI。

![](img/639a9ec763462a511fb3f632bf5f740d_230_0.png)

图 12.16 项目电路图。

**程序清单：** 图 12.17 显示了 BeagleY-AI Python 程序清单（程序：**tmp36.py**）。函数 **get_adc_data** 用于读取模拟数据，其中通道号（channel_no）在函数参数中指定为 0 或 1。函数 **get_adc_data** 从传感器芯片 MCP3002 读取温度，并返回一个介于 0 和 1023 之间的数字值。然后将该值转换为毫伏，减去 500，再将结果除以 10，即可得到摄氏温度。温度每秒在显示器上显示一次。

```
#---------------------------------------------------------------
#                   模拟温度测量
#                   =========================
#
# 这是一个温度计项目。使用 ADC 读取环境温度，
# 然后每秒在屏幕上显示一次
#
# 程序: tmp36.py
# 日期  : 2024年10月
# 作者  : Dogan Ibrahim
#---------------------------------------------------------------
import spidev
from time import sleep

#
# 创建 SPI 实例并打开 SPI 总线
#
spi = spidev.SpiDev()
spi.open(0,0)                # 我们使用 CE0 作为片选
spi.max_speed_hz = 4000

#
# 此函数返回从 MCP3002 读取的 ADC 数据
#
def get_adc_data(channel_no):
    ADC = spi.xfer2([1, (2 + channel_no) << 6, 0])
    rcv = ((ADC[1] & 15) << 6) + (ADC[2] >> 2)
    return rcv

#
# 主程序开始。读取模拟电压并显示
#
while True:
    adc = get_adc_data(0)
    mV = adc * 3300.0 / 1023.0              # 转换为毫伏
    Temperature = (mV - 500) / 10.0
    print("Temperature = %5.2f C" %Temperature)
    sleep(1)                                # 等待一秒
```

图 12.17 Python 程序清单。

显示器上的典型显示如图 12.18 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_231_0.png)

图 12.18 典型显示。

### 12.6 项目 5 – 模拟温度传感器温度计 – 输出到 LCD

**描述：** 本项目与上一个类似，但此处温度显示在 LCD 上。

**框图：** 图 12.19 显示了该项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_232_0.png)

图 12.19 框图。

**电路图：** 项目的电路图如图 12.20 所示。ADC 和传感器芯片的连接方式与上一个项目相同。

![](img/639a9ec763462a511fb3f632bf5f740d_232_1.png)

图 12.20 电路图

**程序清单：** 图 12.21 显示了程序清单（**LCDtmp36.py**）。该程序与上一个非常相似，但此处温度显示在 LCD 上。

```
#---------------------------------------------------------------
#           模拟温度测量 - 输出到 LCD
#           =========================================
#
# 这是一个温度计项目。使用 ADC 读取环境温度，
# 然后显示在 LCD 上
#
# 程序: LCDtmp36.py
# 日期  : 2024年10月
# 作者  : Dogan Ibrahim
#---------------------------------------------------------------
import spidev
from time import sleep
from lcd_api import LcdApi
from i2c_lcd import I2cLcd

I2C_ADDR = 0x27
I2C_NUM_ROWS = 2
I2C_NUM_COLS = 16

mylcd = I2cLcd(1,I2C_ADDR, I2C_NUM_ROWS,I2C_NUM_COLS)
mylcd.clear()

#
# 创建 SPI 实例并打开 SPI 总线
#
spi = spidev.SpiDev()
spi.open(0,0)                       # 我们使用 CE0 作为片选
spi.max_speed_hz = 4000

#
# 此函数返回从 MCP3002 读取的 ADC 数据
#
def get_adc_data(channel_no):
    ADC = spi.xfer2([1, (2 + channel_no) << 6, 0])
    rcv = ((ADC[1] & 15) << 6) + (ADC[2] >> 2)
    return rcv

#
# 主程序开始。读取模拟温度，转换为摄氏度，
# 并每秒在显示器上显示一次
#
while True:
    adc = get_adc_data(0)
    mV = adc * 3300.0 / 1023.0       # 转换为毫伏
    Temperature = (mV - 500) / 10.0
    T = str(Temperature)[:5] + " C"
    mylcd.move_to(0,0)
    mylcd.putstr(T)
    sleep(5)                         # 等待一秒
    mylcd.clear()
```

图 12.21 程序清单。

如果遇到权限错误，请运行以下命令：

```
beagle@beagle:~ $ sudo chmod ugo+rwx /dev/spidev*
```

### 12.7 使用数模转换器 (DAC)

数模转换器 (DAC) 是一种将数字信号转换为模拟信号的电子电路。它们通常用于音乐播放器，将数字数据转换为模拟音频信号。它们也用于移动电话、电视和数字音频处理系统。波形发生器在许多电子通信应用中非常重要。在本章中，你将通过使用外部 DAC 芯片和编程 BeagleY-AI 来开发生成方波、正弦波、三角波、阶梯波等波形的项目。你将使用 Microchip 公司流行的 MCP4921 DAC 芯片。

#### 12.7.1 MCP4921 DAC

在使用 MCP4921 之前，有必要详细了解一下它的特性和操作。MCP4921 是一个 12 位 DAC，通过 SPI 总线接口工作。图 12.22 显示了该芯片的引脚布局。基本特性包括：

- 12 位操作
- 20 MHz 时钟支持
- 4.5 µs 建立时间
- 外部电压基准输入
- 单位或 2 倍增益控制
- 1 倍或 2 倍增益
- 2.7 V 至 5.5 V 供电电压
- -40ºC 至 +125ºC 温度范围

![](img/639a9ec763462a511fb3f632bf5f740d_234_0.png)

引脚描述如下：

- Vdd：电源电压
- CS：片选（低电平有效）
- SCK：SPI 时钟
- SDI：SPI 数据输入
- LDAC：用于将输入寄存器数据传输到输出（低电平有效）
- Vref：基准输入电压
- Vout：模拟输出
- Vss：电源地

在本章的项目中，你将以增益为1来操作MCP4921。因此，在参考电压为3.3V且使用12位转换数据的情况下，DAC的LSB分辨率将是3300 mV / 4096 = 0.8 mV。

## SPI总线

如前一章所述，串行外设接口（SPI）总线由两根数据线和一根时钟线组成。此外，在多从机系统中，使用片选（CE或CS）连接来选择从机。所使用的线路如下：

**MOSI（或SDI）：** 主出从入。此信号由主机输出并输入到从机。

**MISO：** 主入从出。此信号由从机输出并输入到主机。

**SCLK（或SCK）：** 时钟，由主机控制。

**CE（或CS）：** 片选（从机选择）。

以下是BeagleY-AI上的SPI总线引脚：

| GPIO引脚 | SPI | 物理引脚号 |
| :--- | :--- | :--- |
| GPIO 10 | MOSI (SPI0) | 19 |
| GPIO 9 | MISO (SPI0) | 21 |
| GPIO 11 | SCLK (SPI0) | 23 |
| GPIO 8 | CE0 (SPI0) | 24 |

#### 12.7.2 项目6 - 生成峰值电压最高可达+3.3V的方波信号

**描述：** 在本项目中，你将使用DAC生成频率为1kHz的方波信号，所需的输出电压为2V峰值。

**框图：** 图12.23显示了该项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_235_0.png)

**电路图：** 项目的电路图如图12.24所示。DAC的输出连接到PSCGU250型数字示波器。

![](img/639a9ec763462a511fb3f632bf5f740d_236_0.png)

图12.24 项目的电路图

**程序清单**：数据以2字节写入DAC。低字节指定数字输入数据的D0:D8。高字节由以下位组成：

- D8:D11：数字输入数据的D8:D11位
- SHDN：1：激活（输出可用），0：关闭设备
- GA：输出增益控制。0：2倍增益，1：1倍增益
- BUF：0：无缓冲输入，1：有缓冲输入
- A/B：0：写入DACa，1：写入DACb（MCP4921仅支持DACa）

在正常操作中，我们将发送12位（D0:D11）输入数据的高字节（D8:D11），并将D12和D13位设置为1，以确保设备处于激活状态且增益设置为1倍。然后，我们将发送数据的低字节（D0:D7）。这意味着在发送到DAC之前，应在高字节上加上0x30。

图12.25显示了程序清单（程序：**squaredac.py**）。GPIO26用作**CS**引脚。变量**frequency**设置为1000，这是所需的频率。函数DAC将12位输入数据发送到DAC。此函数由两部分组成。在第一部分中，如上所述，在加上0x30后发送高字节。函数**xfer2**用于将数据发送到DAC。在函数的第二部分中，提取低字节并发送到DAC。请注意，我们本可以使用同一个**xfer2**函数同时发送高字节和低字节，如下所示：

```
highbyte = (data >> 8) & 0x0F
highbyte = highbyte + 0x30

lowbyte = data & 0xFF

xfer2([highbyte, lowbyte])
```

变量**ONvalue**设置为2000*4095/3300，这是对应于2000mV（即2V，请记住DAC是12位的，有4095个步进，参考电压设置为3300 mV）的数字值。**OFFvalue**设置为0V。通常，开启和关闭时间之间的延迟应等于**halfperiod**。然而，实验发现DAC例程大约需要0.2毫秒（0.0002秒），这会影响周期，从而影响输出波形的频率。因此，从**halfperiod**中减去0.0002。

```
#-----------------------------------------------------------------------
#                   生成方波波形
#                   ========================
#
# 此程序生成频率为1kHz的方波波形。
# 在此程序中，使用MC4921 DAC芯片将输出
# 峰值电压设置为2V
#
# 作者：Dogan Ibrahim
# 文件   : squaredac.py
# 日期   : 2024年10月
#-----------------------------------------------------------------------
from time import sleep
import gpiod
import spidev                                    # 导入SPI

CS = gpiod.find_line('GPIO26')
CS.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=1)

spi = spidev.SpiDev()
spi.open(0, 0)                                  # 总线=0，设备=0
spi.max_speed_hz = 3900000

CS.set_value(1)                                 # 禁用CS

frequency = 1000                                # 所需频率
period = 1 / frequency                          # 信号周期
halfperiod = period / 2                          # 半周期

#
# 此函数实现DAC。"data"中的数据被发送
# 到DAC
#
def DAC(data):
    CS.set_value(0)                              # 启用CS
#
# 发送高字节
#
    temp = (data >> 8) & 0x0F # 获取高字节
    temp = temp + 0x30 # 与0x30进行或运算
    spi.xfer2([temp]) # 发送到DAC
#
# 发送低字节
#
    temp = data & 0xFF # 获取低字节
    spi.xfer2([temp]) # 发送到DAC

    CS.set_value(1) # 禁用CS

try:
    ONvalue = int(2000*4095/3300) # 2V输出
    OFFvalue = 0

    while True:
        DAC(ONvalue) # 发送到DAC
        sleep(halfperiod - 0.0002) # 等待
        DAC(OFFvalue) # 发送到DAC
        sleep(halfperiod - 0.0002) # 等待

except KeyboardInterrupt:
    pass
```

图12.25 程序清单。

图12.26显示了程序生成的输出波形。请注意，输出峰值电压如预期的那样为2V。

Beagle-Y AI手册

![](img/639a9ec763462a511fb3f632bf5f740d_239_0.png)

图12.26 输出波形。

#### 12.7.3 项目7 - 生成锯齿波信号

**描述：** 在本项目中，你将使用DAC生成具有以下规格的锯齿波信号：

- 峰值电压：3.3 V
- 步进宽度：1 ms
- 步进数：6

项目的框图和电路图与图12.23和图12.24相同。

**程序清单：** 图12.27显示了程序清单（程序：**sawtooth.py**）。该程序与图12.25中给出的程序非常相似。

```
# 生成锯齿波波形
# =========================
#
# 此程序生成具有6个步进的锯齿波波形，每个
# 步进宽度为1ms
#
# 作者：Dogan Ibrahim
# 文件 : sawtooth.py
# 日期 : 2024年10月
#---------------------------------------------------------------
from time import sleep # 导入time
import spidev
import gpiod

CS = gpiod.find_line('GPIO26')
CS.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=1)

spi = spidev.SpiDev()
spi.open(0, 0)                  # 总线=0，设备=0
spi.max_speed_hz = 3900000

CS.set_value(1)                 # 禁用CS

#
# 此函数实现DAC。"data"中的数据被发送
# 到DAC
#
def DAC(data):
    CS.set_value(0)             # 启用CS
    #
    # 发送高字节
    #
    temp = (data >> 8) & 0x0F   # 获取高字节
    temp = temp + 0x30          # 与0x30进行或运算
    spi.xfer2([temp])          # 发送到DAC
    #
    # 发送低字节
    #
    temp = data & 0xFF          # 获取低字节
    spi.xfer2([temp])          # 发送到DAC

    CS.set_value(1)             # 禁用CS

try:
    while True:                 # 永久执行
        i = 0
        while i < 1.1:
            DACValue = int(i*4095)  # 要发送的值
            DAC(DACValue)           # 发送到DAC
            sleep(0.0007)           # 等待
            i = i + 0.2

except KeyboardInterrupt:
    pass
```

图12.27 程序清单。

从示波器获取的输出波形示例如图12.28所示。请注意，时间延迟必须通过实验进行调整以获得正确的时序。

![](img/639a9ec763462a511fb3f632bf5f740d_241_0.png)

图12.28 输出波形示例。

#### 12.7.4 项目8 - 生成三角波信号

**描述：** 在本项目中，我们将使用DAC生成三角波信号。

项目的框图和电路图与图12.23和图12.24相同。

**程序清单：** 图12.29显示了程序清单（程序：**triangle.py**）。该程序与图12.27中给出的程序非常相似。

```
#---------------------------------------------------------------
#                   生成三角波波形
#                   ========================
#
# 此程序生成三角波波形
#
# 作者：Dogan Ibrahim
# 文件   : triangle.py
# 日期   : 2024年10月
#---------------------------------------------------------------
import gpiod
from time import sleep                    # 导入time
import spidev                             # 导入SPI
```

#### 12.7.5 项目9 - 生成任意波形信号

**描述：** 在本项目中，你将使用DAC生成任意波形。波形的一个周期形状将被绘制出来，并提取波形在不同点的值，加载到一个查找表中。程序将在适当的时间输出数据点，以生成所需的波形。

要生成的波形一个周期的形状如图12.31所示。注意，该波形的周期为20毫秒。

![](img/639a9ec763462a511fb3f632bf5f740d_244_0.png)

波形取以下值：

| 时间 (毫秒) | 幅度 (伏) | 时间 (毫秒) | 幅度 (伏) |
|---|---|---|---|
| 0 | 0 | 11 | 3.00 |
| 1 | 0.375 | 12 | 3.00 |
| 2 | 0.75 | 13 | 2.625 |
| 3 | 1.125 | 14 | 2.25 |
| 4 | 1.50 | 15 | 1.875 |
| 5 | 1.875 | 16 | 1.50 |
| 6 | 2.25 | 17 | 1.125 |
| 7 | 2.625 | 18 | 0.75 |
| 8 | 3.00 | 19 | 0.375 |
| 9 | 3.00 | 20 | 0 |
| 10 | 3.00 | | |

项目的方框图和电路图如图12.23和图12.24所示。

**程序清单：** 图12.32显示了程序清单（程序：**arbit.py**）。波形的采样点存储在一个名为**wave**的列表中。变量**sample**索引该列表，并将采样值发送到DAC。每个采样点的时间指定为1毫秒。通过实验发现，由于DAC例程中的延迟，0.8毫秒的延迟给出了正确的结果。

```
#-----------------------------------------------------------------------
#                       GENERATE ARBITARY WAVEFORM
#                       =========================
#
# This program generates an arbitrary waveform whose sample points
# are defined in the program
#
# Author: Dogan Ibrahim
# File  : arbit.py
# Date  : October, 2024
#---------------------------------------------------------------
import gpiod
from time import sleep                     # Import time
import spidev                              # Import SPI

CS = gpiod.find_line('GPIO26')
CS.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=1)

spi = spidev.SpiDev()
spi.open(0, 0)                            # Bus=0, device=0
spi.max_speed_hz=3900000

CS.set_value(1)                           # Disable CS
sample = 0

#
# Waveform sample points
#
wave = [0,0.375,0.75,1.125,1.5,1.875,2.25,2.625,3,3,3,3,3,
2.625,2.25,1.875,1.5,1.125,0.75,0.375,0]

#
# This function implements the DAC. The data in "data" is sent
# to the DAC
#
def DAC(data):
    CS.set_value(0)                       # Enable CS
#
# Send HIGH byte
#
    temp = (data >> 8) & 0x0F             # Get upper byte
    temp = temp + 0x30                    # OR with 0x30
    spi.xfer2([temp])                    # Send to DAC

    temp = data & 0xFF
    spi.xfer2([temp])

    CS.set_value(1)                       # Disable CS

try:
    while True:
        DACValue = int(wave[sample]*4095/3.3) # Value  to send
        DAC(DACValue)                         # Send to DAC
        sample = sample + 1                   # Inc sample index
        sleep(0.0008)                # Wait
        if sample == 20:              # If 20 samps
            sample = 0

except KeyboardInterrupt:
    pass
```

图12.32 程序清单。

从示波器上获取的输出波形示例如图12.33所示。

![](img/639a9ec763462a511fb3f632bf5f740d_246_0.png)

图12.33 输出波形示例。

#### 12.7.6 项目10 - 生成正弦波信号

**描述：** 在本项目中，我们将使用DAC，利用内置的三角函数**sin**函数生成低频正弦波。生成的正弦波幅度为1.5伏，频率为100赫兹（周期=10毫秒），偏移量为1.5伏。

项目的方框图和电路图如图12.23和图12.24所示。

**程序清单：** 要生成的正弦波频率为100赫兹。该波的周期为10毫秒或10,000微秒。如果我们假设正弦波由100个采样点组成，那么每个采样点应以10,000/100 = 100微秒的间隔输出。采样值将使用Python的三角函数**sin**函数计算。

**sin**函数的格式为：
$$\sin\left(\frac{2\pi \times count}{T}\right)$$

其中，T是波形的周期，等于100个采样点。因此，正弦波被分成100个采样点，每个采样点以100微秒的间隔输出。上述公式可以重写为：
$$\sin(0.0628 \times count)$$

要求波形的幅度为1.5伏。在参考电压为+3.3伏和12位DAC转换器（0到4095量化级）的情况下，1.5伏等于1.5*4095/3.3，即1861.3（即幅度）。因此，我们将在每个采样点将正弦函数乘以幅度，得到：
$$1861.3 \times \sin(0.0628 \times count)$$

本项目中使用的D/A转换器是单极性的，不能输出负值。因此，需要在正弦波上添加一个偏移量，将其平移，使其始终为正。偏移量应大于正弦波最大负值的绝对值，当上述**sin**函数等于1.5时，该绝对值为1861.3。在本项目中，我们添加1.5伏的偏移量，这对应于DAC输出端的十进制值1861.3（即偏移量）。因此，在每个采样点，我们将计算并输出以下值到DAC：
$$1861.3 + 1861.2 \times \sin(0.0628 \times count)$$

正弦波形一个周期的值在程序循环外部使用以下语句获得。列表**sins**包含波形的所有100个正弦值。在程序循环外部计算这些值的原因是为了最小化计算**sin**函数的时间：

```
for i in range(100):
    sins[i] = int(offset + amplitude * sin(R*i))
```

其中，R设置为0.0628。

图12.34显示了程序清单（程序：**sine.py**）。程序的大部分与其他波形生成程序类似。在程序循环内部，正弦波的采样点在每个采样时间发送到DAC。

```
#-----------------------------------------------------------------------
#                   GENERATE SINE WAVEFORM
#                   =====================
#
# This program generates sine waveform with a period of 10ms. Both
# the amplitude and the offset of the waveform are set to 1.5V
#
# Author: Dogan Ibrahim
# File   : sine.py
# Date   : October, 2024
#-----------------------------------------------------------------------
import gpiod
from time import sleep                    # Import time
import spidev                             # Import SPI
import math                               # Import math

CS = gpiod.find_line('GPIO26')
CS.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=1)

spi = spidev.SpiDev()
spi.open(0, 0)                           # Bus=0, device=0
spi.max_speed_hz = 3900000

CS.set_value(1)                          # Disable CS

sample = 0
T = 100
R = 0.0628
amplitude = 1861.3
offset = 1861.3
sins = [None]*101

#
# This function implements the DAC. The data in "data" is sent
# to the DAC
#
def DAC(data):
    CS.set_value(0)                      # Enable CS
#
# Send HIGH byte
#
    temp = (data >> 8) & 0x0F            # Get upper byte
    temp = temp + 0x30                   # OR with 0x30
    spi.xfer2([temp])                   # Send to DAC
#
# Send LOW byte
#
    temp = data & 0xFF                   # Get lower byte
    spi.xfer2([temp])                   # Send to DAC

    CS.set_value(1)                      # Disable CS

#
# Calculate sine values
#
for i in range(100):
    sins[i] = int(offset + amplitude * math.sin(R*i))

try:
    while True:
        DACValue = sins[sample]          # Value to send
        DAC(DACValue)                    # Send to DAC
        sample = sample + 1              # Inc sample index
        sleep(0.0001)                    # Wait
        if sample == 100:                # If 100 samps
            sample = 0

except KeyboardInterrupt:
    pass
```

图12.34 程序清单。

从示波器上获取的输出波形示例如图12.35所示。

![](img/639a9ec763462a511fb3f632bf5f740d_248_0.png)

图12.35 输出波形示例。

#### 12.7.7 项目 11 – SPI 端口扩展器

**描述：** 本项目与本章前面给出的端口扩展器项目非常相似。在那个项目中，使用了 I²C 兼容芯片 MCP23017。在本项目中，使用 SPI 总线兼容的端口扩展器芯片 MCP23S17，为 BeagleY-AI 额外提供 16 个 I/O 端口。MCP23S17 的操作与 MCP23017 相同，只是 MCP23S17 使用 SPI 总线。在本项目中，一个 LED 连接到 MCP23S17 端口引脚 GPA0，LED 每秒闪烁一次，与基于 I²C 的项目相同。LED 串联一个 470 欧姆的限流电阻。

**框图：** 项目的框图与图 12.1 相同，但 MCP23017 芯片被替换为 MCP23S17。

##### MCP23S17

MCP23S17 是一款 28 引脚芯片，具有以下特性。引脚配置如图 12.36 所示，与 MCP23017 的引脚配置相同，但使用 SPI 引脚代替 I2C 引脚：

- 16 个双向 I/O 端口
- I2C 总线上最高 1.7 MHz 操作
- 中断功能
- 外部复位输入
- 低待机电流
- +1.8 V 至 +5.5 V 操作电压
- 3 个地址引脚，因此 SPI 总线上最多可使用 8 个设备
- 28 引脚 DIL 封装

引脚描述见表 12.3。

| 引脚 | 描述 |
|---|---|
| GPA0-GPA7 | 端口 A 引脚 |
| GPB0-GPB7 | 端口 B 引脚 |
| VDD | 电源 |
| VSS | 接地 |
| SI | SPI MOSI 数据引脚 |
| SCK | SPI 时钟引脚 |
| SO | SPI MISO 数据引脚 |
| CS | SPI SSEL 片选引脚 |
| A0-A2 | I2C 地址引脚 |
| RESET | 复位引脚 |
| INTA | 中断引脚 |
| INTB | 中断引脚 |

*表 12.3 MCP23S17 引脚描述*

MCP23S17 是一个 SPI 从设备。从地址包含四个高位固定位（0100）和三个用户定义的硬件地址位（引脚 A2、A1 和 A0），读/写位填充控制字节。这些地址位由控制寄存器 IOCON.HAEN 启用/禁用。默认情况下，用户地址位在上电时被禁用（即 IOCON.HAEN = 0），且 A2 = A1 = A0 = 0，芯片地址为 0x40。因此，我们可以通过将一个 CS 位连接到 CE0，另一个连接到 CE1，并使用 0x40 寻址两个芯片，从而在 SPI0 上使用两个 MCP23S17 芯片。通过将 HAEN 位设置为 1，我们可以在多个基于 MCP23S17 的应用（例如超过 2 个）中，通过相应连接 A2、A1 和 A0 来更改设备地址。可以连接 16 个这样的芯片（8 个连接到 CE0，8 个连接到 CE1），对应 16x16 = 256 个 I/O 端口。图 12.37 和图 12.38 显示了寻址格式。即使禁用，地址引脚也应外部偏置。

与 MCP23017 类似，MCP23S17 芯片有 8 个内部寄存器，可配置其操作。通过配置位 IOCON.BANK，设备可以在 16 位模式或两个 8 位模式下运行。上电时，该位被清除，默认选择两个 8 位模式。

端口引脚的 I/O 方向由寄存器 IODIRA（地址 0x00）和 IODIRB（地址 0x01）控制。将这些寄存器中的位清零为 0 会使相应的端口引脚成为输出。类似地，将这些寄存器中的位置 1 会使相应的端口引脚成为输入。GPIOA 和 GPIOB 寄存器地址分别为 0x12 和 0x13。如图 12.39 所示。

有关 MCP23S17 芯片的更多信息，可以从 Microchip Inc. 的数据手册中获取，网址如下：

http://ww1.microchip.com/downloads/en/DeviceDoc/20001952C.pdf

**电路图：** 图 12.40 显示了项目的电路图。CS 单独控制，在本项目中，GPIO26 用作 CS 引脚。

图 12.40 项目的电路图。

**程序清单：** 图 12.41 显示了程序清单（程序：**MCP23S17**）。MCP23S17 芯片的编程如下（注意并非所有 SPI 设备都需要设备地址）：

- 发送设备地址（本项目中为 0x40）
- 发送寄存器地址
- 发送寄存器数据

首先，我们必须将 I/O 方向寄存器 **IODIRA** 编程为 0，以使 PORTA 引脚为输出。该寄存器地址为 0x0。然后，我们应该编程 PORTA 的第 0 位（引脚 GPIOA），LED 连接在此处。寄存器 **GPIOA** 的地址为 0x12。

在程序开始时，定义了 BeagleY-AI 和 MCP23S17 之间的 SPI 接口信号。然后定义了 MCP23S17 所需的地址和 **CS** 连接，并且 CS 初始设置为 1，以禁用 MCP23S17 芯片命令模式（CS 必须单独控制）。

函数 **Configure** 将 PORTA 配置为输出。函数 **Send** 将数据发送到指定的端口寄存器（**RegAddr**），以使所需的引脚处于逻辑 1 或 0。数据为 0 或 1。当为 1 时，LED 点亮；当为 0 时，LED 熄灭。主程序在循环中运行，并每秒调用函数 **Send** 以闪烁 LED。

```
#-----------------------------------------------------------------------
#                   SPI BUS PORT EXPANDER
#                   ====================
#
# In this project the SPI bus compatible MCP23S17 chip is used
# to add 16 more ports to BeagleY-AI SBC. An LED is connected
# to pin GPA0 of the expander and the LED is flashed every
# second
#
# Author: Dogan Ibrahim
# File   : MCP23S17.py
# Date   : October 2024
#-----------------------------------------------------------------------
import spidev
import gpiod
from time import sleep

CS = gpiod.find_line('GPIO26')
CS.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=1)

Device_Address = 0x40                    # MCP23S17 SPI address
spi = spidev.SpiDev()
spi.open(0, 0)                           # Bus=0, device=0
spi.max_speed_hz = 3900000

CS.set_value(1)
MCP_GPIOA = 0x12
MCP_IODIRA = 0                           # MCP IODIRA address

#
# This function configures PORTA as output
#
def Configure():
    buff = [0, 0, 0]
    buff[0] = Device_Address
    buff[1] = MCP_IODIRA
    buff[2] = 0
    CS.set_value(0)
    spi.writebytes([buff[0],buff[1],buff[2]])
    CS.set_value(1)

#
# This function sends data to register RegAddr
#
def Send(RegAddr, data):
    buff = [0, 0, 0]
    buff[0] = Device_Address
    buff[1] = RegAddr
    buff[2] = data
    CS.set_value(0)
    spi.writebytes([buff[0],buff[1],buff[2]])
    CS.set_value(1)

Configure()
#
# Main program flashes the LED every second
#
while True:
    Send(MCP_GPIOA, 1)              # LED ON
    sleep(1)                        # 1 second delay
    Send(MCP_GPIOA, 0)              # LED OFF
    sleep(1)                        # 1 second delay
```

图 12.41 程序清单。

### 12.8 脉宽调制 (PWM)

脉宽调制 (PWM) 是一种常用的技术，用于使用数字波形控制输送到模拟负载的功率。虽然可以使用模拟电压（和电流）来控制输送的功率，但它们有几个缺点。控制大型模拟负载需要大的电压和电流，这些电压和电流无法使用标准模拟电路和 DAC 轻松获得。精密模拟电路可能笨重、庞大且昂贵，并且对噪声敏感。通过使用 PWM 技术，通过快速开关电源电压来控制馈送到负载的电压（和电流）的平均值。电源开启时间越长，提供给负载的电压越高。

图 12.42 显示了一个典型的 PWM 波形，它本质上是一个重复的正脉冲。该波形具有周期（**T**）、开启时间（**T<sub>ON</sub>**）和关闭时间（**T – T<sub>ON</sub>**）。提供给负载的电压的最小值和最大值分别为 0 和 V<sub>p</sub>。PWM 开关频率通常设置得非常高（通常在几 kHz 的量级），以免影响被供电的负载。PWM 的主要优点是负载运行效率高，因为开关器件中的功率损耗非常低。当开关开启时，开关两端实际上没有电压降；当开关关闭时，没有电流供应给负载。

#### 12.8.1 BeagleY-AI 的 PWM 通道

BeagleY-AI 在以下 GPIO 端口上具有硬件 PWM 通道：

- PWM0-A：GPIO5，GPIO15
- PWM0-B：GPIO12，GPIO14
- PWM1-A：GPIO6，GPIO21
- PWM1-B：GPIO13，GPIO20

本节将给出使用 PWM 的示例项目。

#### 12.8.2 项目 12 – 生成 1000Hz、50% 占空比的 PWM 波形

**描述：** 在本项目中，我们将使用 GPIO20（引脚 38，或 hat-38）生成一个频率为 1000 Hz、占空比为 50% 的 PWM 波形。本项目的目的是展示如何使用 PWM 功能。

要启用 PWM 引脚，我们必须在文件中包含 PWM overlay：**/boot/firmware/extlinux/extlinux.conf**。运行以下命令查看 overlay 列表（图 12.44）：

```
beagle@beagle:~ $ ls /boot/firmware/overlays/ | grep beagley-ai-pwm
k3-am67a-beagley-ai-pwm-ecap0-gpio12.dtbo
k3-am67a-beagley-ai-pwm-ecap1-gpio16.dtbo
k3-am67a-beagley-ai-pwm-ecap1-gpio21.dtbo
k3-am67a-beagley-ai-pwm-ecap2-gpio17.dtbo
k3-am67a-beagley-ai-pwm-ecap2-gpio18.dtbo
k3-am67a-beagley-ai-pwm-epwm0-gpio12.dtbo
k3-am67a-beagley-ai-pwm-epwm0-gpio14.dtbo
k3-am67a-beagley-ai-pwm-epwm0-gpio15-gpio12.dtbo
k3-am67a-beagley-ai-pwm-epwm0-gpio15-gpio14.dtbo
k3-am67a-beagley-ai-pwm-epwm0-gpio15.dtbo
k3-am67a-beagley-ai-pwm-epwm0-gpio5-gpio12.dtbo
k3-am67a-beagley-ai-pwm-epwm0-gpio5-gpio14.dtbo
k3-am67a-beagley-ai-pwm-epwm0-gpio5.dtbo
k3-am67a-beagley-ai-pwm-epwm1-gpio13.dtbo
k3-am67a-beagley-ai-pwm-epwm1-gpio20.dtbo
k3-am67a-beagley-ai-pwm-epwm1-gpio21-gpio13.dtbo
k3-am67a-beagley-ai-pwm-epwm1-gpio21-gpio20.dtbo
k3-am67a-beagley-ai-pwm-epwm1-gpio21.dtbo
k3-am67a-beagley-ai-pwm-epwm1-gpio6-gpio13.dtbo
k3-am67a-beagley-ai-pwm-epwm1-gpio6-gpio20.dtbo
k3-am67a-beagley-ai-pwm-epwm1-gpio6.dtbo
beagle@beagle:~$
```

图 12.44 PWM overlay 列表。

选择适用于 GPIO20 的 overlay，即 **k3-am67a-beagley-ai-pwm-epwm1-gpio20.dtbo**

- beagle@beagle:~ $ **sudo nano /boot/firmware/extlinux/extlinux.conf**

    转到文件末尾并输入：

    fdtoverlays /overlays/k3-am67a-beagley-ai-pwm-epwm1-gpio20.dtbo

- 按 **Ctrl+X**，然后按 **Y** 保存并退出。图 12.45 显示了文件末尾的内容。

```
fdtdir /
fdt /ti/k3-am67a-beagley-ai.dtb
#fdtoverlays /overlays/k3-am67a-beagley-ai-spidev0.dtbo
#initrd /initrd.img

fdtoverlays /overlays/k3-am67a-beagley-ai-pwm-epwm1-gpio20.dtbo
initrd /initrd.img
```

图 12.45 包含 overlay 文件。

- 重启你的 BeagleY-AI

    beagle@beagle:~ $ **sudo reboot**

- 运行以下命令以确保 pwm overlay 已加载（参见图 12.46）

    beagle@beagle:~ $ **sudo beagle-version | grep UBOOT**

```
beagle@beagle:~$ sudo beagle-version | grep UBOOT
UBOOT: Booted Device-Tree:[k3-am67a-beagley-ai.dts]
UBOOT: Loaded Overlay:[k3-am67a-beagley-ai-pwm-epwm1-gpio20.kernel]
beagle@beagle:~$ █
```

图 12.46 检查 overlay。

- 将引脚 GPIO38 (hat-38) 导出为 pwm

```
beagle@beagle@~ $ sudo beagle-pwm-export --pin hat-38
```

**程序清单：** 图 12.47 显示了程序清单（程序：**PWM1.py**）。周期和占空比必须以纳秒为单位指定，其中占空比是开启时间（以纳秒为单位）。对于 1000 Hz 的信号，周期为 1 ms，即 1,000,000 ns。对于 50% 的占空比，开启时间必须为 500,000 ns。图 12.48 显示了示波器上生成的波形。此处，水平轴为 500 μs/格，垂直轴为 2 V/格。显然，生成波形的周期为 1 ms（频率 = 1000 Hz），占空比为 50%，幅度约为 3.3 V。

```
#-------------------------------------------------------------------
#
#                   PWM EXAMPLE
#                   ===========
#
# This is a PWM example where a 1000Hz square wave signal is
# generated with a 50% duty cycle on pin GPIO20 of the BeagleY-AI
#
# Program: PWM1.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#-------------------------------------------------------------------

def write_file(path, value):
    f = open(path, 'w')
    f.write(str(value))
    f.close()

write_file("/dev/hat/pwm/GPIO20/period",1000000)
write_file("/dev/hat/pwm/GPIO20/duty_cycle", 500000)
write_file("/dev/hat/pwm/GPIO20/enable", 1)

while True:
    pass
```

图 12.47 程序：**PWM1.py**。

图 12.48 生成的 PWM 波形。

#### 12.8.3 项目 13 – 改变 LED 的亮度

**描述**：在本项目中，一个 LED 通过一个 470 欧姆的限流电阻连接到 GPIO20 端口。程序通过调整发送到 LED 的 PWM 电压的占空比来改变 LED 的亮度。本项目的目的是展示如何在项目中使用 PWM。

**程序清单**：图 12.49 显示了程序清单（程序：**LEDfade.py**）。频率设置为 1000 Hz，以确保 LED 光保持稳定（即不闪烁）。当占空比从 0% 逐步增加到 100% 时，LED 亮度逐渐增加。

```
#---------------------------------------------------
#
#                   PWM FADE LED
#                   =============
#
# This is a PWM example where an LED is connected to GPIO20
# and this port is configured as PWM port. The frequency of PWM
# is set to 1000 Hz but the duty cycle is changed from 0% to 100%
#
# Program: LEDfade.py
# Date    : October, 2024
# Author  : Dogan Ibrahim
#---------------------------------------------------

import time

def write_file(path, value):
    f = open(path, 'w')
    f.write(str(value))
    f.close()

write_file("/dev/hat/pwm/GPIO20/period",1000000)
write_file("/dev/hat/pwm/GPIO20/duty_cycle", 500000)
write_file("/dev/hat/pwm/GPIO20/enable", 1)

i = 0
while True:
    write_file("/dev/hat/pwm/GPIO20/duty_cycle", i)
    time.sleep(0.4)
    i = i + 80000
    if i > 1000000:
        i = 0
```

图 12.49 程序清单。

将引脚 GPIO38 (hat-38) 导出为 pwm

```
beagle@beagle@~ $ sudo beagle-pwm-export --pin hat-38
```

#### 12.8.4 项目 14 – 驱蚊器

**描述：** 驱蚊器的概念非常简单。频率高于 20 kHz 的声音被称为超声波。人类只能听到频率范围在 20 Hz 到 20 kHz 之间的声音。众所周知，各种动物和昆虫可以听到超声波。雄性蚊子发出的声音频率在 20 kHz 到 40 kHz 之间。繁殖后，雌性蚊子倾向于避开雄性蚊子，因此，它们也倾向于避开超声波。大多数驱蚊器通过超声波换能器产生 40 kHz 的超声波。在本项目中，我们使用 BeagleY-AI 产生 40 kHz 的超声波。

**电路图：** 图 12.50 显示了电路图。基本上，使用一个超声波换能器，通过一个晶体管开关连接到 BeagleY-AI 的 GPIO20 引脚。

### 13.1 概述

BeagleY-AI 的三大主要特性是其 Wi-Fi、蓝牙通信和 AI 能力。BeagleY-AI 配备了双频 2.4GHz IEEE802.11ax 无线局域网模块和低功耗蓝牙 (BLE) 5.4。如果没有这些内置功能，你通常需要使用外部的网络硬件通信模块来通过互联网进行通信。网络通信使用 UDP 或 TCP 协议处理。在本章中，你将学习如何使用板载 Wi-Fi 模块，通过 UDP 和 TCP 协议编写 Python 程序。

### 13.2 UDP 和 TCP

通过 Wi-Fi 链路进行通信采用客户端和服务器的形式，并使用套接字来发送和接收数据包。服务器端通常等待来自客户端的连接，一旦建立连接，就可以开始双向通信。通过 Wi-Fi 链路发送和接收数据包主要使用两种协议：UDP 和 TCP。TCP 是一种基于连接的协议，它保证数据包的交付。数据包被赋予序列号，并且会确认所有数据包的接收，以避免它们以错误的顺序到达。由于这种确认机制，TCP 通常较慢，但它很可靠，因为它保证了数据包的交付。另一方面，UDP 不是基于连接的。数据包没有序列号，因此无法保证数据包会到达目的地，或者它们可能以错误的顺序到达。UDP 的开销比 TCP 小，因此速度更快。表 13.1 列出了 TCP 和 UDP 协议之间的一些差异。

| TCP | UDP |
|---|---|
| 数据包有序列号，并且每个数据包的交付都会被确认 | 没有交付确认 |
| 慢 | 快 |
| 无数据包丢失 | 数据包可能丢失 |
| 开销大 | 开销小 |
| 需要更多资源 | 需要更少资源 |
| 基于连接 | 非基于连接 |
| 不适合多播 | 具有多播能力 |
| 编程更困难 | 编程更容易 |
| 示例：HTTP、HTTPS、FTP | 示例：DNS、DHCP、电脑游戏 |

表 13.1 TCP 和 UDP 数据包通信。

#### 13.2.1 UDP 通信

图 13.1 显示了通过 Wi-Fi 链路的 UDP 通信：

**服务器**

1. 创建一个 UDP 套接字
2. 将套接字绑定到服务器地址
3. 等待来自客户端的数据报包到达
4. 处理数据报包
5. 向客户端发送回复，或关闭套接字
6. 返回步骤 3（如果未关闭）

**客户端**

1. 创建一个 UDP 套接字（并可选地绑定）
2. 向服务器发送消息
3. 等待接收来自服务器的响应
4. 处理回复
5. 返回步骤 2，或关闭套接字

#### 13.2.2 TCP 通信

图 13.2 显示了通过 Wi-Fi 链路的 TCP 通信：

**服务器**

1. 创建一个 TCP 套接字
2. 将套接字绑定到服务器地址
3. 监听连接
4. 接受连接
5. 等待来自客户端的数据报包到达
6. 处理数据报包
7. 向客户端发送回复，或关闭套接字
8. 返回步骤 3（如果未关闭）

**客户端**

1. 创建一个 TCP 套接字
2. 连接到服务器
3. 向服务器发送消息
4. 等待接收来自服务器的响应
5. 处理回复
6. 返回步骤 2，或关闭套接字

### 13.3 项目 1 – 使用 TCP 向智能手机发送文本消息

**描述：** 在本项目中，与一台 Android 智能手机建立基于 TCP/IP 的通信。程序从键盘读取文本消息并将其发送到智能手机。本项目的目标是展示如何与 Android 智能手机建立 TCP/IP 通信。

**背景信息：** 端口号范围从 0 到 65535。0 到 1023 的数字是保留的，称为知名端口。例如，端口 23 是 Telnet 端口，端口 25 是 SMTP 端口等。在本节中，你将在程序中使用端口号 1500。在此示例中，BeagleY-AI 是服务器节点，智能手机是客户端节点。

**框图：** 图 13.3 显示了项目框图，其中 BeagleY-AI 和智能手机通过 Wi-Fi 路由器进行通信。

图 13.3 项目框图。

**程序清单：** 在本项目中，BeagleY-AI 是服务器。图 13.4 显示了程序清单 (tcpserver.py)。在程序开始时，创建了一个 TCP/IP 套接字 (sock. SOCK_STREAM)，然后将其绑定到端口 1500。程序监听连接。请注意，服务器可以监听多个客户端，但一次只能与一个客户端通信。当客户端发起连接时，服务器接受该连接。然后服务器从键盘读取一条消息，并通过 Wi-Fi 链路将其发送给客户端。请注意，`setsockopt()` 语句确保程序可以再次使用，而无需等待 30 秒的套接字超时。

```python
#==========================================================
#       SEND TEXT MESSAGES USING TCP/IP
#       ================================
#
# This is the TCP/IP server program. It receives text messages
# from the keyboard and sends to an Android smart phone over
# a Wi-Fi link
#
# Author: Dogan Ibrahim
# File   : tcpserver.py
# Date   : October, 2024
#==================================================

import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
sock.bind(("192.168.1.127", 1500))
sock.listen(1)
client, addr = sock.accept()            # accept connection
print("Connected to client: ", addr)    # connected message

yn = 'y'

while yn == 'y':
    msg = input("Enter your message: ")    # read a message
    msg = msg + "\n"
    client.send(msg.encode('utf-8'))        # send the message

    yn = input("Send more messages?: ")
    yn = yn.lower()

print("\nClosing connection to client")
sock.close()
```

图 13.4 程序清单。

#### 测试

如果 BeagleY-AI 上的防火墙正在运行，你应该停止它。输入以下命令检查防火墙状态：

```
beagle@beagle:~ $ sudo ufw status
```

如果防火墙正在运行，你应该使用以下命令禁用它：

```
beagle@beagle:~ $ sudo ufw disable
```

互联网上有许多免费的 TCP 应用程序可供智能手机使用。在本项目中，Android 智能手机上使用的是 **TCP Client by JOY S.R.L.** 应用程序。该应用程序可在 **Play Store** 中免费获取（见图 13.5）。

### 13.4 项目2 – 使用TCP与智能手机进行双向通信

**描述：** 此项目与前一个类似，但这里在BeagleY-AI和智能手机之间建立了双向通信。

项目的框图与图13.3相同。

**程序清单：** 图13.9展示了程序清单（**tcp2way.py**）。这里使用了与前一个项目相同的端口1500。程序已修改为可从智能手机发送和接收消息。套接字函数 **recv(byte count)** 通过TCP/IP链路向连接的节点发送消息。

```
#=================================================================
#       SEND/RECEIVE TEXT MESSAGES USING TCP/IP
#       ======================================
#
# This is the TCP/IP server program. It receives text messages
# from the keyboard and sends to an Android smart phone over
# a Wi-Fi link
#
# Author: Dogan Ibrahim
# File   : tcp2way.py
# Date   : October, 2024
#=================================================================
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
sock.bind(("192.168.1.127", 1500))
sock.listen(1)

client, addr = sock.accept()                # accept connection
print("Connected to client: ", addr)        # connected message

yn = 'y'

try:
    while yn == 'y':
        msg = input("Enter your message: ")     # read a message
        msg = msg +"\n"
        client.send(msg.encode('utf-8'))        # send the message

        msg = client.recv(1024)
        print("Received message: ")
        print(msg.decode('utf-8'))

        yn = input("Send more messages?: ")
        yn = yn.lower()

except KeyboardInterrupt:
    print("\nClosing connection to client")
    sock.close()
```
图13.9 程序清单。

#### 测试

你将使用如图13.5所示的Android应用。启动BeagleY-AI服务器程序，然后在智能手机和BeagleY-AI之间交换消息。示例通信如图13.10所示。在此示例中，BeagleY-AI发送消息 **Message from BEAGLEY-AI**。作为回应，Android智能手机发送消息 **message from ANDROID**。

![](img/639a9ec763462a511fb3f632bf5f740d_272_0.png)

图13.10 BeagleY-AI与Android应用之间的通信示例。

### 13.5 项目3 – 使用TCP与PC通信

**描述：** 在此项目中，在BeagleY-AI和运行Python的PC之间建立了基于TCP/IP的通信。在BeagleY-AI和PC之间交换消息。此项目的目标是展示如何与PC建立TCP/IP通信。

**背景信息：** 在此项目中，BeagleY-AI是服务器，PC是客户端。双方的程序均使用Python编程语言开发。PC上使用Python 3.11。如果你的PC上没有Python，可以从以下网站安装：

[https://www.python.org/downloads/](https://www.python.org/downloads/)

**框图：** 图13.11展示了框图。

![](img/639a9ec763462a511fb3f632bf5f740d_273_0.png)

**BeagleY-AI程序清单：** BeagleY-AI程序清单如图13.12（tcppc.py）所示。该程序与图13.9中给出的程序非常相似，即程序：**tcp2way.py**。你应该通过输入 **Ctrl+C** 来终止程序。

```
#============================================================
#       SEND/RECEIVE TEXT MESSAGES USING TCP/IP
#       =====================================
#
# This is the TCP/IP server program. It communicates with a PC
# running TCP/IP on the same port
#
# Author: Dogan Ibrahim
# File   : tcppc.py
# Date   : October, 2024
#============================================================
import socket
import time

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
sock.bind(("192.168.1.127", 1500))
sock.listen(1)

client, addr = sock.accept()                # accept connection
print("Connected to client: ", addr)        # connected message

try:
    while True:
        msg = input("Enter your message: ")  # read a message
        msg = msg +"\n"
        client.send(msg.encode('utf-8'))          # send the message

        msg = client.recv(1024)
        print("Received message: ", msg.decode('utf-8'))

except KeyboardInterrupt:
    print("\nClosing connection to client")
    sock.close()
    time.sleep(1)
```
图13.12 BeagleY-AI程序清单。

**PC程序清单：** PC程序清单如图13.13（**client.py**）所示。该程序创建一个套接字并连接到服务器。然后，在客户端和服务器之间交换消息。

```
#=================================================
#              TCP/IP CLIENT
#              ============
#
# This is the client program on the PC. The program exchanges
# messages with the server on the BeagleY-AI
#
# Author: Dogan Ibrahim
# File   : client.py
# Date   : October, 2023
#=================================================
import socket
import time
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
sock.connect(("192.168.1.127", 1500))

try:
    while True:
        msg = sock.recv(1024)
        print("Received message: ", msg.decode('utf-8'))
        data = input("Enter message to send: ")
        sock.send(data.encode('utf-8'))

except KeyboardInterrupt:
    print("Closing connection to server")
    sock.close()
    time.sleep(1)
```
图13.13 PC程序清单。

运行程序的步骤如下：

- 在BeagleY-AI上运行服务器程序
- 在PC上运行客户端程序
- 根据需要编写消息

**注意：** 你可能会发现退出程序后无法再次运行。这是因为套接字会保持打开状态约30秒，并且可能会显示 **Address is already in use** 的错误消息。你可以使用以下命令检查端口状态：

```
pi@raspberrypi:~ $ netstat -n | grep 5000
```

如果显示包含文本 **ESTABLISHED**，则表示套接字未正确关闭，你将需要重启BeagleY-AI才能再次运行程序。另一方面，如果你看到带有 **TIME_WAIT** 的消息，则应等待约30秒后再重新启动程序。

### 13.6 项目4 – 使用TCP从智能手机控制连接到BeagleY-AI的LED

**描述：** 在此项目中，一个LED连接到BeagleY-AI。通过从Android智能手机分别发送On和Off命令来打开和关闭LED。此项目的目标是展示如何通过Wi-Fi链路使用TCP/IP协议发送命令，从Android智能手机远程控制连接到BeagleY-AI的LED。在此项目中，BeagleY-AI是服务器，智能手机是客户端。

**框图：** 图13.14展示了项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_275_0.png)

LED通过一个470欧姆的限流电阻连接到端口引脚GPIO21（引脚40）。

**程序清单：** 图13.15展示了程序清单（程序：**serverled.py**）。与之前的程序一样，创建了一个套接字并使用端口1500。LED被分配到GPIO引脚21，并在程序开始时关闭。服务器等待客户端的连接，然后接受连接并显示消息**已连接**。接着，它等待接收来自客户端的命令。如果命令是**On**，则LED被打开。另一方面，如果命令是**Off**，则LED被关闭。发送命令**X**将终止服务器连接并退出程序。

```python
#=================================================================
#                   从智能手机控制LED
#                   =========================
#
# 在此程序中，使用TCP/IP，其中BeagleY-AI作为服务器，
# 智能手机作为客户端。一个LED连接到BeagleY-AI
# GPIO21，并从智能手机进行控制
#
# 作者：Dogan Ibrahim
# 文件   : serverled.py
# 日期   : 2024年11月
#=================================================================
import socket
import gpiod
from time import sleep

led = gpiod.find_line('GPIO21')
led.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

led.set_value(0)

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
sock.bind(("192.168.1.127", 1500))    # BeagleY-AI IP
sock.listen(1)
client, addr = sock.accept()
print("Connected")

data = [' '] * 10

while data != b'X\n':                # 终止？
    data = client.recv(1024)
    if data == b'ON\n':              # ON
        led.set_value(1)
    elif data == b'OFF\n':           # OFF
        led.set_value(0)

sock.close()
sleep(1)
```

图13.15 程序清单。

该程序可以使用项目1中使用的Android应用**TCP客户端**（图13.5）进行测试。启动服务器程序，然后启动客户端。图13.16显示了发送**On**命令以打开LED。

![](img/639a9ec763462a511fb3f632bf5f740d_277_0.png)

图13.16 发送以打开/关闭LED的命令。

**建议：** 本项目中的LED可以替换为，例如，继电器，并通过Wi-Fi远程控制电气设备。

### 13.7 项目5 – 使用UDP向智能手机发送文本消息

**描述：** 在本项目中，与Android智能手机建立了基于UDP的通信。程序从键盘读取文本消息并将其发送到智能手机。本项目的目标是展示如何与Android智能手机建立UDP通信。

框图与图13.3相同。

**程序清单：** 在本项目中，BeagleY-AI是服务器，智能手机是客户端。图13.17展示了程序清单（**udpserver.py**）。在程序开始时，创建了一个UDP套接字（**sock.SOCK_DGRAM**），然后绑定到端口1500。服务器程序随后读取从智能手机发送的文本消息并将其显示在屏幕上。BeagleY-AI发送的消息显示在智能手机上。

```python
#=============================================================
#       使用UDP发送文本消息
#       ===========================
#
# 这是在BeagleY-AI上运行的UDP服务器程序。
# 该程序与Android智能手机交换文本消息
#
# 作者：Dogan Ibrahim
# 文件  : udpserver.py
# 日期  : 2024年10月
#==================================================
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("192.168.1.127", 1500))

try:
    while True:
        print()
        print("Waiting for messages")
        data, addr = sock.recvfrom(1024)
        print(addr)
        print("Received msg:", data.decode('utf-8'))
        msg = input("Message to send: ")
        sock.sendto(msg.encode('utf-8'), addr)
        print("Message sent")

except KeyboardInterrupt:
    print("\nClosing connection to client")
    sock.close()
```

*图13.17 程序清单。*

有许多免费的UDP应用程序可用于Android和iOS智能手机。在本项目中，使用了*Stervs*的Android智能手机应用**TCP UDP Server & Client**（图13.18）。

![](img/639a9ec763462a511fb3f632bf5f740d_278_0.png)

*图13.18 UDP应用。*

测试程序的步骤如下：

- 在BeagleY-AI上启动服务器程序：

    beagle@beagle:~ $ **python udpserver.py**

- 启动智能手机应用，点击屏幕底部的**Create client**。设置**Server-IP**和**Port**号，然后点击箭头运行它（图13.19）。

![](img/639a9ec763462a511fb3f632bf5f740d_279_0.png)

*图13.19 配置UDP应用。*

- 点击三条线打开一个屏幕，在手机应用上写一条消息，然后点击**SEND**。例如，发送了消息**Hello from Android**（图13.20）。

- 在BeagleY-AI上写一条消息，该消息将显示在智能手机上。例如，发送了**Hello from BeagleY-AI**（图13.20）。

- 在BeagleY-AI上输入**Ctrl+C**以关闭套接字

```
beagle@beagle:~$ python udpserver.py

Waiting for messages
('192.168.1.247', 34118)
Received msg: Hello from Android
Message to send: Hello from BeagleY-AI
Message sent

Waiting for messages
```

![](img/639a9ec763462a511fb3f632bf5f740d_280_0.png)

*图13.20 发送和接收消息。*

### 13.8 项目6 – 使用UDP从智能手机控制连接到BeagleY-AI的LED

**描述：** 在本项目中，LED通过一个470欧姆的限流电阻连接到BeagleY-AI端口引脚GPIO21（引脚40）。通过从Android智能手机分别发送命令**On**和**Off**来打开和关闭LED。本项目的目标是展示如何通过Wi-Fi链路使用UDP协议发送命令，从智能手机控制BeagleY-AI上的LED。这里，BeagleY-AI是服务器，智能手机是客户端。

LED可以轻松替换为继电器，例如，从智能手机控制电器。

**程序清单：** 图13.21展示了程序清单（**udpled.py**）。与之前的程序一样，创建了一个套接字，服务器等待接收来自客户端的命令以控制LED。如果命令是**On**，则LED被打开。另一方面，如果命令是**Off**，则LED被关闭。命令**X**终止服务器程序。

```python
#==================================================
#       从智能手机控制LED
#       =========================
#
# 在此程序中，使用UDP，其中BeagleY-AI作为服务器
# 智能手机作为客户端。一个LED连接到服务器
# 并从智能手机进行控制
#
# 作者：Dogan Ibrahim
# 文件   : udpled.py
# 日期   : 2024年10月
#==================================================
import socket
import gpiod
from time import sleep

led = gpiod.find_line('GPIO21')
led.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT, default_val=0)

led.set_value(0)

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("192.168.1.127", 1500))            # 绑定到Zero 2 W IP,端口

data = [' '] * 10
while data != b'X':
    data, addr = sock.recvfrom(1024)
    if data == b'ON':                         # ON命令
        led.set_value(1)                      # LED开
    elif data == b'OFF':                      # OFF命令
        led.set_value(0)                      # LED关

sock.close()
sleep(1)
```

图13.21 程序清单。

该程序可以使用图13.18中使用的**UDP Sender/Receiver**应用进行测试。

测试程序的步骤如下：

- 在BeagleY-AI上构建带有LED的电路。

- 在BeagleY-AI上启动服务器程序：

    beagle@beagle:~ $ python udpled.py

### 13.9 通过Wi-Fi与树莓派Pico W通信

树莓派Pico W（此后简称Pico）是一款低成本的6美元微控制器模块，基于RP2040微控制器芯片，采用双核Cortex-M0+处理器，并内置Wi-Fi模块。图13.22展示了Pico硬件模块的正面视图，它本质上是一块小型电路板。电路板中央是微小的7 x 7毫米RP2040微控制器芯片，封装在QFN-56外壳中。在电路板的两个边缘，有40个金色的带孔GPIO（通用输入输出）公针。你应该将引脚焊接到这些孔中，以便轻松地与电路板进行外部连接。这些孔从电路板左上角的1号开始编号，向下递增，直到右上角的40号。该电路板兼容面包板（即0.1英寸引脚间距），焊接引脚后，可以将电路板插入面包板，方便使用跳线连接到GPIO引脚。在这些孔旁边，你会看到凸起的圆形切口，可以在不安装任何物理引脚的情况下，直接插在其他模块的顶部。

![](img/639a9ec763462a511fb3f632bf5f740d_282_0.png)

在电路板的一个边缘，有一个用于为电路板供电和编程的micro-USB B端口。USB端口旁边是一个板载用户LED，可在程序开发期间使用。这个LED旁边有一个名为BOOTSEL的按钮，用于微控制器的编程，我们将在后续章节中看到。处理器芯片旁边有三个孔，可用于外部连接。这些孔用于使用串行线调试（SWD）调试你的程序。在电路板的另一个边缘是单频段2.4 GHz Wi-Fi模块（802.11n）。Wi-Fi模块旁边是板载天线。

你会注意到电路板背面有以下类型的字母和数字：

- GND - 电源地（数字地）
- AGND - 电源地（模拟地）
- 3V3 - +3.3 V电源（输出）
- GP0 – GP22 - 数字GPIO
- GP26_A0 – GP28_A2 - 模拟输入
- ADC_VREF - ADC参考电压
- TP1 – TP6 - 测试点
- SWDIO, GND, SWCLK - 调试接口
- RUN - 默认RUN引脚。连接低电平以复位RP2040
- 3V3_EN - 此引脚默认启用+3.3 V电源。将此引脚连接到低电平可禁用+3.3 V
- VSYS - 系统输入电压（1.8 V至5.5 V），由板载SMPS用于为电路板生成+3.3 V电源
- VBUS - micro-USB输入电压（+5 V）

一些GPIO引脚用于电路板内部功能。这些是：

- GP29（输入）- 用于ADC模式（ADC3）以测量VSYS/3
- GP24（输入）- VBUS检测 - 如果VBUS存在则为高电平，否则为低电平
- GP23（输出）- 控制板载SMPS节能引脚

Pico硬件模块的规格如下：

- 32位RP2040 Cortex-M0+双核处理器，运行频率133 MHz
- 2 MB Q-SPI闪存
- 264KB SRAM内存
- 26个GPIO（+3.3 V兼容）
- 3个12位ADC引脚
- 片上加速浮点库
- 板载单频段英飞凌CYW43439无线芯片，2.4 GHz无线接口（802.11b/g/n）和蓝牙5.2（撰写本文时不支持）
- 串行线调试（SWD）端口
- Micro-USB端口（USB 1.1）用于供电（+5 V）和数据（编程）
- 2个UART，2个I2C，2个SPI总线接口
- 16个PWM通道
- 1个定时器（带4个闹钟），1个实时时钟
- 板载温度传感器
- GPIO0上的板载LED，由43439模块控制
- 铸造模块，允许直接焊接到载板上
- 8个可编程IO（PIO）状态机，用于自定义外设支持
- MicroPython，C，C++编程
- 通过USB使用大容量存储进行拖放编程

Pico GPIO硬件兼容+3.3 V，因此在将外部输入设备连接到GPIO引脚时，切勿超过此电压。如果需要将具有+5 V输出的设备连接到Pico GPIO引脚，则必须使用+5 V到+3.3 V逻辑转换电路或电阻分压电路。

Pico可以使用MicroPython或C/C++语言进行编程。假设读者拥有安装了MicroPython的Pico开发板。如果读者熟悉使用Thonny与Pico，也会很有帮助。作者撰写的一本名为**树莓派Pico W**的优秀书籍可在Elektor网站上找到，感兴趣的读者应购买此书以开发基于Pico的项目。

图13.23展示了Pico的引脚配置。

![](img/639a9ec763462a511fb3f632bf5f740d_284_0.png)

#### 13.9.1 项目7 – BeagleY-AI与树莓派Pico W通信 – 通过Wi-Fi控制继电器

**描述：** 在此项目中，你有一个BeagleY-AI和一个树莓派Pico W。一个按钮连接到Pico，一个+3.3 V继电器连接到BeagleY-AI。按下Pico上的按钮会通过Wi-Fi向BeagleY-AI发送命令以激活继电器。继电器保持激活状态5秒。在此项目中，BeagleY-AI和Pico使用UDP协议通信，其中BeagleY-AI是服务器，Pico是客户端。

**框图：** 图13.24展示了该项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_285_0.png)

*图13.24 项目框图。*

**电路图：** 项目的电路图如图13.25所示，按钮和继电器分别连接到Pico和BeagleY-AI。

![](img/639a9ec763462a511fb3f632bf5f740d_285_1.png)

*图13.25 项目电路图。*

**Pico程序清单：** 图13.26展示了Pico程序清单（**picoudp.py**）。在程序开始时，LED被分配到端口GP2并关闭。调用函数**Connect()**连接到本地Wi-Fi。然后，创建一个套接字，端口号为2000，IP地址为192.168.1.21。当按钮被按下时，程序向BeagleY-AI发送1，以便可以打开LED。此过程在1秒延迟后重复。

```
#--------------------------------------------------
#       RASPBERRY PI PICO W - BEAGLEY-AI COMMS
#       ======================================
#
# In this project a pushbutton is connected to GP2 of PICO W.
# Pressing the button sends a command to BeagleY-AI to
# activate a relay. UDP protocol is used in this project.
#
# Author: Dogan Ibrahim
# File   : picoudp.py
# Date   : October, 2024
#--------------------------------------------------
from machine import Pin
import network
import socket
import utime
global wlan

BUTTON = Pin(2, Pin.IN)                     # Button at GP2

#
# This function attempts to connect to Wi-Fi
#
def connect():
    global wlan
    wlan = network.WLAN(network.STA_IF)
    while wlan.isconnected() == False:
        print("Waiting to be connected")
        wlan.active(True)
        wlan.connect("TP-Link_6138_EXT", "24844604")
        utime.sleep(5)

connect()
print("Connected")
UDP_PORT = 1500                             # Port used
UDP_IP = "192.168.1.21"                     # Zero 2W IP
cmd = b"1"                                  # Cmd to turn ON
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
    while BUTTON.value() == 1:          # Not pressed
        pass
    while BUTTON.value() == 0:          # Not released
        pass
    sock.sendto(cmd, (UDP_IP, UDP_PORT))  # Send cmd
    print("Command sent")              # Message
    utime.sleep(1)                     # Wait 1 sec
```

*图13.26 树莓派Pico W程序清单（picoudp.py）。*

**BeagleY-AI程序清单：** 图13.27展示了BeagleY-AI程序清单（**Beagleudp.py**）。在程序开始时，导入所使用的库，并在端口GPIO2配置继电器并使其停用。然后，创建一个套接字，程序使用BeagleY-AI的IP地址绑定到它。程序随后等待接收来自Pico的命令。接收到的命令存储在变量**data**中，如果是1，则继电器激活5秒。时间结束后，继电器停用，程序重复等待命令。

```
#=============================================================
#       RASPBERRY PI PICO W - BEAGLEY-AI COMMS
#       ================================
#
# This is the UDP server program running on BeagleY-AI.
# The program receives a command from PICO W and activates a
# relay connected to GPIO2 for 5 seconds.
#
# Author: Dogan Ibrahim
# File   : Beagleudp.py
# Date   : October, 2024
#=============================================================
import gpiod
import socket
from time import sleep

RELAY = gpiod.find_line('GPIO2')
RELAY.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("192.168.1.127", 1500))

try:
    while True:
        data, addr = sock.recvfrom(1024)   # Get command
        if data == b'1':                   # Command is 1?
            RELAY.set_value(1)             # Activate Relay
```

sleep(5)                    # 5秒延迟
RELAY.set_value(0)          # 关闭继电器

except KeyboardInterrupt:  # 键盘中断
    print("\n正在关闭与客户端的连接")
    sock.close()
```

图 13.27 BeagleY-AI 程序清单（Beagleudp.py）。

#### 测试项目

测试项目的步骤如下：

- 在 BeagleY-AI 上运行服务器：

    beagle@beagle: ~$ **python Beagleudp.py**

- 在 Thonny 中点击绿色运行按钮来运行 Pico 程序。当 Pico 连接到本地路由器时，你应该会看到 **Connected** 消息。

- 按下 Pico 上的按钮。Pico 终端上将显示 **Command sent** 消息。一个数据包将被发送到 BeagleY-AI，后者将打开 LED 灯 5 秒。

- 输入 **Ctrl+C** 来终止程序。

### 13.10 项目 8 - 在云端存储环境温度和大气压力数据

**描述**：在本项目中，环境温度和大气压力被读取并存储在云端。本项目使用了一个 BME280 型传感器模块（参见第 10.7 章）。

**框图**：项目的框图如图 13.28 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_289_0.png)

图 13.28 项目的框图。

**电路图：** 图 13.29 显示了电路图。BME280 的 SCL 和 SDA 引脚分别连接到 BeagleY-AI 的 SDA（引脚 3）和 SCL（引脚 5）。传感器由 +3.3 V 供电。

![](img/639a9ec763462a511fb3f632bf5f740d_289_1.png)

图 13.29 项目的电路图。

#### 云端

有几种云服务可用于存储数据（例如，**SparkFun**、**ThingSpeak**、**Cloudino**、**Bluemix** 等）。本项目使用 **ThingSpeak**。这是一个免费的云服务，可以使用简单的 HTTP 请求来存储和检索传感器数据。在使用 ThingSpeak 之前，我们必须从其网站创建一个账户，然后登录该账户。

访问 ThingSpeak 网站：

https://thingspeak.com/

点击 **Get Started For Free**，如果你还没有账户，请创建一个。然后，你应该通过点击 **New Channel** 来创建一个新通道。按照图 13.30 所示填写表格。将应用程序命名为 **BeagleY-AI**，提供描述，并创建两个名为 **Atmospheric Pressure** 和 **Temperature** 的 **字段**。如果你愿意，也可以选择填写其他项目。

![](img/639a9ec763462a511fb3f632bf5f740d_290_0.png)

*图 13.30 创建新通道（仅显示表格的一部分）。*

点击表格底部的 **Save Channel**。你的通道现在已准备好使用你的数据。你现在将看到以下名称的标签页。你可以点击这些标签页查看内容，以便在需要时进行更正：

- **Private View:** 此标签页显示有关你通道的私有信息，只有你能看到。
- **Public View:** 如果你的通道是公开的，使用此标签页来显示选定的字段和通道可视化。
- **Channel Settings:** 此标签页显示你在创建时设置的所有通道选项。你可以从此标签页编辑、清除或删除通道。
- **API Keys:** 此标签页显示你的通道 API 密钥。使用这些密钥来读取和写入你的通道。
- **Data Import/Export:** 此标签页使你能够导入和导出通道数据。

你应该点击 **API Keys** 标签页，并将你唯一的 **Write API** 和 **Read API** 密钥以及唯一的 **Channel ID** 保存在安全的地方，因为我们的程序中将需要使用它们。本项目中的 API 密钥和通道 ID 如图 13.31 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_291_0.png)

此外，选择 **Public View** 并导航到 **Sharing**。你可以选择 **Share channel view with everyone** 选项，以便每个人都可以远程访问你的数据。

**程序清单：** 在这个程序中，你将使用第 10.7 章中描述的 BME280 库。安装库的步骤在此不再重复。

构建电路后，你应该检查以确保 BeagleY-AI 检测到 BME280。输入以下命令：

```
beagle@beagle:~ $ sudo i2cdetect -r -y 1
```

你应该会看到 BME280 芯片的硬件地址显示为 76（参见图 13.32）。

![](img/639a9ec763462a511fb3f632bf5f740d_292_0.png)

图 13.33 显示了程序清单（**Cloud.py**）。在程序开头，导入了使用的库。定义了 ThingSpeak **Write Key** 和 **Host Address**。主程序循环以 **while** 语句开始。在此循环内，提取 **ThingSpeak** 网站的 IP 地址，并在端口 80 上连接到该站点。然后，从 BMP280 模块获取大气压力和温度读数，并将其包含在 **path** 语句中。**sock.send** 语句向 **ThingSpeak** 站点发送一个 HTTP GET 请求，并上传压力和温度值。此过程每 30 秒重复一次。

图 13.34 显示了 **ThingSpeak** 绘制的压力和温度数据。可以点击图表选项来更改图表的各种参数。例如，图 13.35 显示了压力以柱状图形式显示。在图 13.36 中，压力以阶梯图形式显示。图 13.37 为压力图添加了标题和 X 轴标签。图 13.38 显示了以时钟格式显示的当前温度（点击 **Add Widgets** 可进行此类显示）。

因为通道被保存为公开，所以你可以通过网络浏览器查看图表（参见图 13.39），只需输入通道 ID 即可。在本项目中，通过网络浏览器查看数据图表的链接是（此链接仅在程序运行时可用）：

https://api.thingspeak.com/channels/2696815

我们还可以通过点击 **Export recent data** 以 CSV 格式导出部分或全部字段，以便可以使用外部统计包（如 Excel）进行分析。

```
#-----------------------------------------------------------------------
#       云端的大气压力和温度
#       =============================================
#
# 环境温度和压力传感器 BME280 连接到 BeagleY-AI。
# 该项目读取温度和大气压力并发送到云端，可以从任何地方访问。
# 此外，温度和压力的变化可以在云端绘制图表。
#
#
# 该程序使用 ThingSpeak 云服务
#
# 作者：Dogan Ibrahim
# 文件：Cloud.py
# 日期：2024年10月
#-----------------------------------------------------------------------
import socket
from time import sleep
from bme280pi import Sensor

sensor = Sensor(address = 0x76)

APIKEY = "KQB94MJG765GKA3K"            # ThingSpeak API 密钥
host = "api.thingspeak.com"             # ThingSpeak 主机

#
# 将数据发送到 ThingSpeak。此函数每 30 秒将温度和湿度数据发送到云端。
#
while True:
    sock = socket.socket()
    addr = socket.getaddrinfo("api.thingspeak.com",80)[0][-1]
    sock.connect(addr)
    data = sensor.get_data()
    p = data['pressure']                # 压力，单位为 hPa
    t = data['temperature']             # 温度，单位为摄氏度
    path = "api_key="+APIKEY+"&field1="+str(p)+"&field2="+str(t)
    sock.send(bytes("GET /update?%s HTTP/1.0\r\nHost: %s\r\n"
%(path,host),"utf8"))
    sleep(5)
    sock.close()
    sleep(25)
```

图 13.33 程序清单。

![](img/639a9ec763462a511fb3f632bf5f740d_294_0.png)

图 13.34 绘制压力和温度。

![](img/639a9ec763462a511fb3f632bf5f740d_294_1.png)

图 13.35 以柱状图形式显示温度。

![](img/639a9ec763462a511fb3f632bf5f740d_294_2.png)

图 13.36 以阶梯图形式显示压力。

![](img/639a9ec763462a511fb3f632bf5f740d_295_0.png)

图 13.37 添加标题和 X 轴标签。

![](img/639a9ec763462a511fb3f632bf5f740d_295_1.png)

图 13.38 以时钟格式显示当前温度。

![](img/639a9ec763462a511fb3f632bf5f740d_295_2.png)

图 13.39 从网站显示图表。

• 296

### 13.11 使用 Flask 创建 Web 服务器，从互联网控制 BeagleY-AI GPIO 端口

Flask 是一个用 Python 编写的简单微框架，专为 Python 设计。它是免费的，可用于在 BeagleY-AI 及其同系列设备上创建 Web 服务器，以通过互联网控制其 GPIO 端口。Flask 的一大优点是它不需要特殊的工具或库，也没有数据库或任何其他第三方库。

Flask 应该已经可以在你的 BeagleY-AI 的 Python 环境中使用，但如果尚未安装，可以使用以下命令进行安装：

```
beagle@beagle:~ $ sudo apt-get install python3-flask
```

在你的 BeagleY-AI 上创建一个新文件夹，并将所有与 Flask 相关的文档存储在那里，这是一个好主意。让我们在默认目录 **/home/beagle** 下创建一个名为 **MyFlask** 的文件夹：

```
beagle@beagle:~ $ mkdir MyFlask
```

将 MyFlask 设为你的默认目录：

```
beagle@beagle:~ $ cd MyFlask
```

我们现在准备好使用 Flask 创建我们的第一个 Web 服务器应用程序了。要在你的 BeagleY-AI 单板计算机上测试 Flask，请使用 **nano** 文本编辑器创建一个名为 **flasktest.py** 的文件，并在其中输入以下内容：

```
from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
    return 'Hello from Flask'

if __name__ == '__main__':
    app.run(debug=True, port=8080, host='0.0.0.0')
```

现在，运行上述程序：

```
beagle@beagle:~ $ sudo python flasktest.py
```

你应该会看到类似图 13.40 所示的消息。

```
beagle@beagle:~/MyFlask$ sudo python flasktest.py
 * Serving Flask app 'flasktest'
 * Debug mode: on
WARNING: This is a development server. Do not use it in
Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8080
 * Running on http://192.168.1.127:8080
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 587-204-632
```

图 13.40 Flask 消息。

现在，从连接到同一 Wi-Fi 路由器的计算机上打开一个 Web 浏览器（例如 **Google Chrome**），并输入你的 BeagleY-AI 的 IP 地址，后跟 :8080 作为端口号。在本例中，使用 192.168.1.127:8080。你应该会看到 **Hello from Flask** 消息出现在网页上，如图 13.41 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_297_0.png)

图 13.41 网页上的消息。

我们现在可以创建一个 HTML 页面，并从 Python 程序传递变量。在 **MyFlask** 下创建一个名为 **templates** 的文件夹，进入 **templates** 目录，并使用 **nano** 文本编辑器创建一个名为 **index.html** 的文件，内容如下（注意，双花括号内的变量将从 Python 程序接收传递的数据）：

```
<head>
    <title>{{ title }}</title>
</head>
<body>
    <h1>Hello from Flask</h1>
    <h2>The time on the server is: {{ time }}</h2>
</body>
```

我们现在将修改 **MyFlask** 目录下的 **flasktest.py** 程序，如下所示：

```
from flask import Flask, render_template
import time

app = Flask(__name__)

@app.route('/')

def index():
    now = time.ctime()
    DataToPass = {
        'title' : "TESTING FLASK",
        'time': now
    }
    return render_template('index.html', **DataToPass)

if __name__ == '__main__':
    app.run(debug=True, port=80, host='0.0.0.0')  # listen on port 80
```

当前日期和时间通过函数调用 **time.ctime()** 获取，结果存储在变量 now 中。然后，创建一个名为 **DataToPass** 的字典，并将 title 和 time 的值存储在此字典中。这些值将被传递到由 index.html 定义的网页中双花括号内的项目。当函数返回时，字典中的变量通过字典传递给 Web 浏览器。

现在，使用命令 **sudo python flasktest.py** 运行程序 **flasktest.py**。转到 Web 浏览器，输入你的 BeagleY-AI 的 IP 地址，后跟 :8080 端口号（例如，对于作者的计算机：192.168.1.127:8080）。你应该会看到类似图 13.42 所示的显示。

![](img/639a9ec763462a511fb3f632bf5f740d_298_0.png)

既然我们已经学会了如何从 Python 程序向网页传递变量，我们就可以从网页监控 GPIO 引脚的状态或控制 GPIO 引脚了。

### 13.12 项目 9 – Web 服务器 - 使用 Flask 控制连接到 BeagleY-AI 的 LED

**描述：** 在本项目中，一个 LED 通过一个 470 欧姆的限流电阻连接到 BeagleY-AI 的 GPIO21 端口。LED 通过使用 Flask 的远程网页进行开启或关闭。本项目的目的是展示如何使用 Flask 控制连接到 BeagleY-AI 的 LED。

**HTML 模板程序清单：** 文件夹 **/home/beagle/MyFlask/templates** 中的 HTML 模板 **index.html** 很简单，它包含一个 **标题** 和两个按钮：**开** 和 **关**。**标题** 位于双花括号内，因此它期望从 Python 接收传递的数据。定义了两个按钮，分别称为 **LED ON** 和 **LED OFF**，颜色分别为绿色和红色，**LED ON** 按钮的引用为 **/LED/on**，**LED OFF** 的引用为 **/LED/off**。图 13.43 显示了程序清单。

```
<head>
    <title>{{ title }}</title>
</head>

<body>
    <h3>
        <a href="/LED/on"><button type="button"><font color="green">LED ON</button>
    </a>
        <a href="/LED/off"><button type="button"><font color="red">LED OFF</button>
    </a>
    </h3>
</body>
```

*图 13.43 HTML 模板程序清单。*

**BeagleY-AI 程序清单：** 图 13.44 显示了 BeagleY-AI 上文件夹 **/home/beagle/MyFlask** 中的 Python 程序清单（程序：**flasktest.py**）。该程序具有前面所示的基本 Flask 类型模板，并添加了一些额外的代码。端口引脚 GPIO21 被配置为输出，并在程序开始时关闭 LED。要传递给 **index.html** 的 **标题** 被命名为 **LED CONTROL**，函数 **index** 用于传递此字符串。注意，创建了另一个 **app.route**，其参数为 **device** 和 **action**。在此示例中，**device** 是 **LED**，其操作是 **on** 和 **off**。函数 **action** 检查 **device**，如果是 **LED**，则将 **actuator** 设置为 **LED**。对于每个执行器，我们必须有一个操作。如果 **action** 是 **on**，则 LED 被 **开启**。否则，如果 **action** 是 **off**，则 LED 被 **关闭**。

```
#==================================================
#              CONTROLLING LED FROM WEB PAGE
#              =========================
#
# This program turns the LED ON or OFF from a web browser
# activated from any computer on the same Wi-Fi router as
# the BeagleY-AI. The LED is controlled by clicking buttons
# when the web page is started.
#
# Author: Dogan Ibrahim
# File   : flasktest.py
# Date   : November, 2024
#========================================================
from flask import Flask,render_template
import gpiod
import time

app=Flask(__name__)

#
# Define GPIO21 as output and turn OFF LED at beginning
#
LED = gpiod.find_line('GPIO21')
LED.request(consumer='beagle',type=gpiod.LINE_REQ_DIR_OUT,default_val=0)

@app.route('/')
def index():
    DataToPass = {
        'title': "LED CONTROL"
    }
    return render_template('index.html', **DataToPass)

@app.route("/<device>/<action>")
def action(device, action):
    if device == "LED":
        actuator = LED

    if action == "on":
        actuator.set_value(1)
    if action == "off":
        actuator.set_value(0)
    return render_template('index.html')

if __name__ == '__main__':
    app.run(debug=False, port=8080,host='0.0.0.0')
```

图 13.44 程序：flasktest.py。

要运行程序，你应该遵循以下步骤：

- 通过限流电阻将 LED 连接到 GPIO21
- 运行程序 **flasktest.py**

```
beagle@beagle:~/MyFlask $ python flasktest.py
```

从连接到同一 Wi-Fi 路由器的计算机上激活 Web 浏览器，并输入你的 BeagleY-AI 的 IP 地址。如图 13.45 所示，你应该会看到两个用于控制 LED 的按钮。点击按钮会相应地开启或关闭 LED。

![](img/639a9ec763462a511fb3f632bf5f740d_301_0.png)

图 13.45 从网页控制 LED。

图 13.46 显示了程序的典型运行情况。

```
beagle@beagle:~/MyFlask$ python flasktest.py
 * Serving Flask app 'flasktest'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deplo
Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:8080
 * Running on http://192.168.1.127:8080
Press CTRL+C to quit
192.168.1.131 - - [24/Oct/2024 14:58:23] "GET / HTTP/1.1" 200 -
192.168.1.131 - - [24/Oct/2024 14:58:25] "GET /LED/on HTTP/1.1" 200 -
192.168.1.131 - - [24/Oct/2024 14:58:27] "GET /LED/off HTTP/1.1" 200 -
192.168.1.131 - - [24/Oct/2024 14:58:29] "GET /LED/on HTTP/1.1" 200 -
192.168.1.131 - - [24/Oct/2024 15:48:18] "GET /LED/off HTTP/1.1" 200 -
```

图 13.46 程序运行情况。

通过输入 **Ctrl+C** 终止你的程序。

## 第14章 • 使用串行通信

### 14.1 概述

串行通信是一种通过有线方式快速可靠地远距离发送数据的简单方法。数据是逐位传输的，而非并行传输，这降低了布线成本，并且串行格式发送受电气噪声的影响较小。串行通信可以通过软件实现，也可以使用UART芯片实现。使用UART芯片的优势在于通信速度可以非常高。基于UART的系统也易于处理错误检测。最常用的串行通信方法基于RS232标准。在该标准中，数据以位串行格式，通过单根线路从发送设备传输到接收设备，传输速度是预先指定的，也称为波特率，即每秒发送/接收的比特数。典型的波特率有4800、9600、19200、38400等。

RS232串行通信是一种异步数据传输形式，它使用专用硬件逐字符发送数据，无需时钟信号支持。每个字符前都有一个起始位、七个或八个数据位、一个可选的奇偶校验位和一个或多个停止位。最常用的格式是八个数据位、无奇偶校验位和一个停止位。因此，一个数据帧由10位组成。在波特率为9600时，每秒可以传输和接收960个字符。最低有效数据位首先传输，最高有效位最后传输。在大多数异步串行通信系统中，使用奇偶校验位来检测传输中的单位错误。奇偶校验的概念非常简单。奇偶校验位可以是奇校验、偶校验或无校验。在奇校验传输中，传输的1的个数是奇数。如果个数是偶数，则添加一个1作为最后一位，使总数为奇数。偶校验则相反，传输的1的个数是偶数。如果个数不是偶数，则添加一个1作为最后一位，使其为偶数。

在标准RS232通信中，逻辑高电平定义为-12V，逻辑0电平为+12V。图14.1展示了字符**A**（ASCII二进制模式0010 0001）如何通过串行线路传输/接收。线路通常在-12V时处于空闲状态。起始位首先通过线路从高电平变为低电平来发送。然后从最低有效位开始发送八个数据位。最后，通过将线路从低电平拉高来发送停止位。

![](img/639a9ec763462a511fb3f632bf5f740d_302_0.png)

在串行连接中，最少使用三根线进行通信：发送（TX）、接收（RX）和地线（GND）。一些高速串行通信系统使用额外的控制信号进行同步，例如CTS（清除发送）、DTR（数据终端就绪）等。一些系统使用软件同步技术，其中使用特殊字符（XOFF）告诉发送方停止发送，使用另一个字符（XON）告诉发送方重新开始传输。RS232设备使用两种类型的连接器相互连接：9针连接器和25针连接器。表14.1显示了每种类型连接器的TX、RX和GND引脚。

| 9针连接器 | |
|---|---|
| 引脚 | 功能 |
| 2 | 发送（TX） |
| 3 | 接收（RX） |
| 5 | 地线（GND） |

| 25针连接器 | |
|---|---|
| 引脚 | 功能 |
| 2 | 发送（TX） |
| 3 | 接收（RX） |
| 7 | 地线（GND） |

*表14.1 RS232串行通信所需的最小引脚。*

如上所述，RS232电压电平为±12V。另一方面，大多数微控制器输入输出端口在0至+5V或0至+3.3V电压电平下工作。因此，在将微控制器连接到RS232兼容设备之前，必须进行电压电平转换。因此，微控制器的输出信号必须转换为±12V，而来自RS232设备的输入必须转换为0至+5V或0至+3.3V，然后才能连接到微控制器。这种电压转换通常使用特殊的RS232电压转换芯片完成。一种流行的芯片是MAX232。这是一款流行的双路转换芯片，需要几个外部电容器才能工作。

如今，串行通信使用标准TTL或CMOS逻辑电平，而不是±12V，其中逻辑1通常大于+3V，逻辑0约为0V。当电压高于+3.3V时，串行线路处于空闲状态。起始位在线路从高电平到低电平的跳变时被识别，即从较高电压跳变到0V。支持相同逻辑电平的两个串行设备可以轻松地相互连接。基本上，TX和RX引脚应该交叉连接，地线引脚应直接相互连接。

### 14.2 USB – TTL 串行转换模块

USB–TTL串行模块用于通过USB端口将PC连接到其他设备（例如BeagleY-AI、Arduino Uno、Raspberry Pi等）。图14.2展示了作者使用的USB-TTL转换模块。该模块的一端是USB连接器，另一端是用于与通过串口与PC通信的设备进行连接的排针。模块上的一个跳线选择串口电压电平为+5V或+3.3V。在我们的应用中，您应该设置跳线以选择+3.3V。模块另一侧的排针具有以下引脚名称：

+5V（输出）
+3.3V（输出）
TXD（模块的串行输出）
RXD（模块的串行输入）
GND（地线引脚）

![](img/639a9ec763462a511fb3f632bf5f740d_304_0.png)

图14.2 USB-TTL串行转换模块。

在典型应用中，您应该按照图14.3所示在PC和外部设备之间进行连接。

![](img/639a9ec763462a511fb3f632bf5f740d_304_1.png)

图14.3 USB-TTL转换模块连接。

当USB-TTL转换模块连接到PC时，会自动创建一个名为**COMx**的串口，其中x是端口号。端口号可以在PC的**设备管理器**屏幕中的端口（COM和LPT）下找到。在作者图14.4的应用中，串口号是COM4。当我们想通过串口与PC通信时，端口号很重要。

![](img/639a9ec763462a511fb3f632bf5f740d_305_0.png)

图14.4 串口号。

### 14.3 BeagleY-AI与PC通过串口通信 – 测试硬件和软件配置

在本示例中，我们将使用BeagleY-AI板的串口引脚8和10。引脚8是TXD引脚，而引脚10是BeagleY-AI串口**/dev/ttyAMA0**的RXD引脚。

在使用BeagleY-AI上的串口之前，我们必须在文件**/boot/firmware/extlinux/extlinux.conf**中加载ttyAMA0覆盖层。运行以下命令查看覆盖层列表：

```
beagle@beagle:~ $ ls /boot/firmware/overlays/
```

选择ttyAMA0的覆盖层，即**k3-am67a-beagley-ai-uart-ttyama0.dtbo**。步骤如下：

- beagle@beagle:~ $ sudo nano /boot/firmware/extlinux/extlinux.conf

  转到文件末尾并输入：
  **fdtoverlays /overlays/k3-am67a-beagley-ai-uart-ttyAMA0.dtbo**

- 输入**Ctrl+X**，然后输入**Y**以保存并退出。图14.5显示了文件的末尾。

```
label microSD (default)
    kernel /Image
    append console=ttyS2,115200n8 root=/dev/mmcblk1p3 ro rootfstype=ext4 rootwait net.ifnames=0 quiet
    fdt /
    fdt /ti/k3-am67a-beagley-ai.dtb

    fdtoverlays /overlays/k3-am67a-beagley-ai-uart-ttyAMA0.dtbo

    #initrd /initrd.img
```

图14.5 添加串口覆盖层文件。

- 重启您的BeagleY-AI

```
beagle@beagle:~ $ sudo reboot
```

- 输入以下命令以确保串口覆盖层已加载（参见图14.6）

```
beagle@beagle:~ $ sudo beagle-version | grep UBOOT
```

```
beagle@beagle:~$
beagle@beagle:~$ sudo beagle-version | grep UBOOT
UBOOT: Booted Device-Tree: [k3-am67a-beagley-ai.dts]
UBOOT: Loaded Overlay: [k3-am67a-beagley-ai-uart-ttyama0.kernel]
beagle@beagle:~$
```

图14.6 检查串口覆盖层。

- 按照图14.7所示连接电路，并将USB-TTL转换模块插入PC的USB端口。确保如前所述在PC上创建了COM端口。

![](img/639a9ec763462a511fb3f632bf5f740d_306_0.png)

- 在BeagleY-AI的GUI桌面上启动终端模拟器（或从PC启动对BeagleY-AI的远程SSH访问）

- 在PC上启动终端模拟器程序（例如Putty、Tera Term等）。本示例使用Putty程序。

- 按照图14.8所示配置Putty屏幕，选择串行，速度9600，串行线为COM4（这在您的PC上可能不同）。建议配置Putty屏幕设置，例如，使用白色背景和黑色字母。

### 14.4 项目一 – BeagleY-AI – 通过串口实现PC双向通信 – 使用Python

**描述：** 在本项目中，我们创建了一个Python程序，用于在BeagleY-AI和PC之间建立双向通信。在PC的Putty屏幕上输入的字符，会显示在运行该程序的BeagleY-AI终端模拟器屏幕上。

**框图：** 图14.10展示了项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_308_0.png)

*图14.10 框图。*

电路图与图14.7相同。

**程序清单：** 对于本项目，你应该使用一个特定版本的Putty，该版本允许在要发送的数据末尾添加CR+LF。此版本可从以下网站获取。打开zip文件并运行Putty，无需安装。选择 **终端 -> 键盘**，并将 **回车键设置为CR+LF**，如图14.11所示。

https://www.grzegorz.net/pliki/putty-crlf.zip

![](img/639a9ec763462a511fb3f632bf5f740d_308_1.png)

*图14.11 将回车键设置为CR LF。*

图14.12展示了程序清单（程序：**serial1.py**）。程序开头导入了serial和time库。以9600波特率打开串口/dev/ttyAMA0。函数**write()**向串口发送数据，而函数**readline()**读取以回车符（CR）和换行符（LF）结尾的一行数据。

在此程序中，串口速度设置为9600，这是串口/dev/ttyAMA0的默认速度。速度、数据位数等可以通过以下语句进行更改（此处将速度设置为115200）：

```
ser = serial.Serial(
    port='/dev/ttyAMA0',
    baudrate = 115200,
    parity=serial.PARITY_NONE,
    stopbits=serial.STOPBITS_ONE,
    bytesize=serial.EIGHTBITS,
    timeout=1
)
```

```
#=============================================================
#                   与PC的串行通信
#                   ========================
#
# 本程序与PC建立双向串行通信
#
# 作者：Dogan Ibrahim
# 文件：serial1.py
# 日期：2024年11月
#=============================================================
import serial
from time import sleep

md = "Y"

ser = serial.Serial ("/dev/ttyAMA0", 9600)           # 打开串口

while md == "Y":
    ser.write("Send data to BeagleY-AI: ".encode())
    received_data = ser.readline()                    # 读取数据
    print (received_data.decode())                    # 打印接收到的数据
    md = input("More data ? ")                        # 继续？
    md = md.upper()
ser.write("End of communication...".encode())         # 结束
```

图14.12 程序清单。

图14.13展示了BeagleY-AI与PC之间通信的一个示例。

![](img/639a9ec763462a511fb3f632bf5f740d_310_0.png)

### 14.5 读取地理坐标 – 使用GPS

在某些情况下，尤其是在移动工作时，我们可能想知道我们所在位置的地理坐标（例如，纬度和经度）。GPS接收器从GPS卫星接收地理数据，并提供关于用户在地球上位置的精确信息。这些卫星在约20,000公里的高度绕地球运行，每天完成两次完整的轨道运行。为了确定其位置，接收器必须与至少3颗卫星进行通信。因此，如果接收器没有清晰的天空视野，可能无法确定其在地球上的位置。在某些应用中，会使用外部天线，以便即使从GPS卫星接收到微弱信号也能工作。

GPS接收器发出的数据是文本格式，被称为NMEA语句。每个NMEA语句以$字符开头，语句中的值用逗号分隔。GPS接收器返回的一些NMEA语句如下：

- $GPGLL：此语句返回本地地理纬度和经度。
- $GPRMC：此语句返回本地地理纬度和经度、速度、航迹角、日期、时间和磁偏角。
- $GPVTG：此语句返回真航迹、磁航迹和地面速度。
- $GPGGA：此语句返回本地地理纬度和经度、时间、定位质量、跟踪的卫星数量、水平位置精度因子、海拔高度、大地水准面高度和DGPS数据。
- $GPGSV：有4个以此前缀开头的语句。这些语句返回可见卫星数量、卫星编号、仰角、方位角和信噪比。

#### 14.5.1 项目二 – 在显示器上显示地理坐标

**描述：** 在本项目中，使用了GPS Click板（www.mikroe.com）。这是一个小型GPS接收器（见图14.14），基于LEA-6S型GPS。该板使用+3.3V供电，提供两种输出类型：I²C或串行输出。在本项目中，使用默认的串行输出，工作在9600波特率。为了改善室内使用或在可能没有清晰天空视野的地方的接收效果，可以为该板连接外部动态天线。

![](img/639a9ec763462a511fb3f632bf5f740d_311_0.png)

图14.14 GPS Click板。

图14.15展示了GPS Click板每秒输出的NMEA语句的完整列表。

```
$GPGLL,5127.3917,N,00003.13141,E,10534.00,A,A=67
$GPRMC,05305.00,A,5127.35909,,0003.13148,E,0.030,,270919,,,A=7E
$GPVTG,,T,,M,0.030,N,0.055,K,A=20
$GPGGA,105305.00,5127.35909,N,00003.13148,E,1,09,1.18,46.5,M,45.4,M,,*66
$GPGSA,A,3,01,32,08,28,18,03,22,14,11,,,,2.12,1.18,1.76*06
$GPGSV,4,1,13,01,,7,304,40,03,40,224,31,08,38,165,32,10,05,054,*77
$GPGSV,4,2,13,11,83,217,3,14,39,094,24,17,17,314,22,18,73,091,41*76
$GPGSV,4,3,13,22,63,219,33,24,1,002,,27,05,150,,28,30,284,28*7F
$GPGSV,4,4,13,32,063,35*4E
```

图14.15 GPS Click板输出的NMEA语句

GPS Click板是一个2x8引脚的双列直插模块，其引脚配置如下（引脚1是模块的左上角引脚）：

- 1：无连接
- 2：复位
- 3：无连接
- 4：无连接
- 5：无连接
- 6：无连接
- 7：+3.3V
- 8：GND
- 9：GND
- 10：无连接
- 11：SDA
- 12：SCL
- 13：RX
- 14：TX
- 15：无连接
- 16：无连接

在串行操作中，只需要以下引脚：+3.3V、GND、TX。在本项目中，由于在室内使用，为GPS Click板连接了外部动态天线。

$GPGLL是常用的NMEA语句之一，本项目使用此语句来提取站点的地理坐标。该语句输出如下：

```
$GPGLL,5127.37032,N,00003.12782,E,221918.00,A,A*61
```

此语句中的字段可以解码如下：

- GLL：地理位置、纬度和经度
- 5127.37032：纬度 51度，27.3702分。北纬
- 00003.12782：经度 0度，3.12782分。东经
- 221918：定位时间为UTC时间22:19:18
- A：数据有效（或V表示无效）
- *61：校验和数据

请注意，字段之间用逗号分隔。数据的有效性由数据中的字母**A**或**V**表示，其中A表示数据有效，V表示数据无效。

**框图：** 图14.16展示了项目的框图。

![](img/639a9ec763462a511fb3f632bf5f740d_312_0.png)

图14.16 项目的框图。

**电路图：** 项目的电路图如图14.17所示。GPS Click板的UART TX引脚（引脚14）连接到BeagleY-AI的串行RXD输入（引脚10）。GPS Click板由BeagleY-AI的+3.3V电源供电。

![](img/639a9ec763462a511fb3f632bf5f740d_313_0.png)

图14.17 项目的电路图

你可以通过在BeagleY-AI上安装PuTTY终端仿真软件来显示GPS Click板发送的所有GPS NMEA语句。输入以下命令：

```
beagle@beagle:~ $ sudo apt-get install putty -y
```

安装的软件将在GUI桌面下的应用程序 -> 互联网 -> PuTTY SSH客户端中可用。启动该应用程序，并如图14.18所示填写详细信息。

![](img/639a9ec763462a511fb3f632bf5f740d_313_1.png)

图14.18 Putty详细信息。

点击“打开”以启动终端仿真软件。图14.19展示了从GPS Click板接收到的NMEA语句的显示示例。

## 第14章 • 使用串行通信

在本项目中，我们从NMEA语句 `$GPGLL` 中提取经纬度，且不使用任何库。

**程序清单：** 图14.20展示了程序清单（程序：**gps.py**）。程序开头导入了以下库：

- time
- serial

变量 **port** 被赋值为 **/dev/ttyAMA0**，这是树莓派4的串行端口名称。函数 **Get_GPS()** 接收一行NMEA语句，并查找字符串 **$GPGLL**。当检测到该字符串时，该行语句会使用内置函数 **split(",")** 按逗号分隔成多个部分，并存储在 **sdata** 中。如果第6个字段是字符 **V**，则假定该语句无效（例如，没有卫星信号），并显示文本 **NO DATA**。否则，从字段1和2中提取纬度及其方向，分别存储在变量 **lat** 和 **latdir** 中。从字段3和4中提取经度及其方向，分别存储在变量 **lon** 和 **londir** 中。

纬度以 **ddmm.mmmmmD** 的格式接收，对应 **dd** 度 **mm.mmmmm** 分，方向 **D** 为 **N** 或 **S**。类似地，经度以 **dddmm.mmmmmD** 的格式接收，其中 **D** 为 **E** 或 **W**。主程序将度和分分开，并在屏幕上显示。纬度显示格式为：**dd mm.mmmmm D**，经度显示格式为：**ddd mm.mmmmm D**。

```
#-----------------------------------------------------------------------
#                   地理坐标
#                   -----------------------
#
# 在本项目中，一个GPS接收模块（GPS CLICK）连接到
# BeagleY-AI的串行输入。程序显示接收器位置的
# 纬度和经度
#
# 作者：Dogan Ibrahim
# 文件：gps.py
# 日期：2024年10月
#-----------------------------------------------------------------------
import time                                # 导入time库
import serial                              # 导入serial
port = "/dev/ttyAMA0"                     # 串行端口
lat=latdir=lon=londir = "0"

#
# 此函数从NMEA语句 $GPGLL 中接收并提取纬度和经度
#
def Get_GPS(data):
    global lat,latdir,lon,londir
    dat = data.decode('utf-8')
    if dat[0:6] == "$GPGLL":
        sdata = dat.split(",")             # 分割数据
        if sdata[6] == "V":               # 数据有效？
            print("NO DATA")              # 无数据
            return
        lat = sdata[1]                     # 获取纬度
        latdir = sdata[2]                  # 纬度方向
        lon = sdata[3]                     # 获取经度
        londir = sdata[4]                  # 经度方向
        return

#
# 接收GPS坐标并显示在屏幕上
#
ser = serial.Serial(port,baudrate=9600,timeout=0.5)

try:

    while True:
        data = ser.readline()              # 读取一行
        Get_GPS(data)                      # 解码

        deg = lat[0:2]
        min = lat[2:]
        latitude = str(deg) + " " + str(min) + " " + str(latdir)

        deg = lon[0:3]
        min = lon[3:]
        longitude = str(deg) + " " + str(min) + " " + str(londir)

        print("纬度 : ", latitude)
        print("经度: ", longitude)
        print("")

        time.sleep(1)                    # 等待1秒

except KeyboardInterrupt:        # 检测到Ctrl+C
    ser.close()                  # 关闭串行端口
    print("程序结束")            # 程序结束
```
图14.20 程序：gps.py。

屏幕上的显示示例如图14.21所示。

图14.21 地理坐标显示示例。

#### 14.5.2 项目3 – 在LCD上显示地理坐标

**描述：** 本项目与前一个类似，不同之处在于地理坐标显示在I²C LCD上。

**框图：** 图14.22展示了项目的框图。

*图14.22 框图。*

**电路图：** 电路图与图14.17类似，但此处额外将LCD与电压转换器模块一起添加到电路中。

*图14.23 电路图。*

**程序清单：** 图14.24展示了程序清单（程序：**gpslcd.py**）。该程序与图14.20中的程序非常相似，不同之处在于此处初始化了LCD，并将纬度和经度数据显示在LCD上。

```
#-----------------------------------------------------------------------
#           LCD上的地理坐标
#           -------------------------------
#
# 在本项目中，一个GPS接收模块（GPS CLICK）连接到
# BeagleY-AI SBC的串行输入RXD。此外，还连接了一个
# I2C LCD。程序在LCD上显示接收器位置的
# 纬度和经度
#
# 作者：Dogan Ibrahim
# 文件：gpslcd.py
# 日期：2024年11月
#-----------------------------------------------------------------------
import smbus
from lcd_api import LcdApi
from i2c_lcd import I2cLcd
import time                    # 导入time库
import serial                  # 导入serial

I2C_ADDR = 0x27
I2C_NUM_ROWS = 2
I2C_NUM_COLS = 16

mylcd = I2cLcd(1,I2C_ADDR,I2C_NUM_ROWS,I2C_NUM_COLS)
mylcd.clear()

port = "/dev/ttyAMA0"          # 串行端口
lat=latdir=lon=londir = "0"

#
# 此函数从NMEA语句 $GPGLL 中接收并提取纬度和经度
#
def Get_GPS(data):
    global lat,latdir,lon,londir
    dat = data.decode('utf-8')
    if dat[0:6] == "$GPGLL":
        sdata = dat.split(",")          # 分割数据
        if sdata[6] == "V":             # 数据有效？
            mylcd.clear()               # 清除LCD
            mylcd.move_to(0, 0)         # 移动到0,0
            mylcd.putstr("NO DATA")     # 无数据
            return
        lat = sdata[1]                   # 获取纬度
        latdir = sdata[2]                # 纬度方向
        lon = sdata[3]                   # 获取经度
        londir = sdata[4]                # 经度方向
        return

#
# 接收GPS坐标并显示在LCD上
#
ser = serial.Serial(port,baudrate=9600,timeout=0.5)

try:

    while True:
        data = ser.readline()           # 读取一行
        Get_GPS(data)                   # 解码

        deg = lat[0:2]
        min = lat[2:]
        latitude = str(deg) + " " + str(min) + " " + str(latdir)

        deg = lon[0:3]
        min = lon[3:]
        longitude = str(deg) + " " + str(min) + " " + str(londir)

        mylcd.clear()
        mylcd.move_to(0, 0)
        mylcd.putstr(latitude)          # 显示纬度
        mylcd.move_to(0, 1)
        mylcd.putstr(longitude)         # 显示经度
        time.sleep(1)                   # 等待1秒

except KeyboardInterrupt:              # 检测到Ctrl+C
    ser.close()                        # 关闭串行端口
    print("程序结束")                  # 程序结束
```
图14.24 程序清单。

显示示例如图14.25所示。

图14.25 显示示例。

#### 14.5.3 项目4 – BeagleY-AI – 树莓派4通过串行链路通信

**描述：** 在本项目中，使用了一个BeagleY-AI和一个树莓派4。树莓派4向BeagleY-AI发送一个随机数。作为回应，BeagleY-AI将该数字加一并发送回树莓派4，然后在显示器上显示。本项目的目的是展示两台计算机如何通过串行链路进行通信。

**框图：** 图14.26展示了项目的框图。

*图14.26 框图。*

**电路图：** 树莓派4和BeagleY-AI之间的连接非常简单。如图14.27所示，两台计算机的TXD和RXD引脚是交叉连接的。

*图14.27 电路图。*

树莓派4计算机有两个内置的硬件UART：一个PL011和一个mini UART。它们使用不同的硬件模块实现，因此特性略有不同。由于两者都是3.3V设备，在连接到其他串行通信线路时必须格外小心。在配备无线/蓝牙模块的树莓派（例如树莓派3、Zero W、4等）上，PL011 UART默认连接到蓝牙模块，而mini UART是主UART，Linux控制台位于其上。在所有其他型号中，PL011用作主UART。默认情况下，**/dev/ttyS0** 指的是mini UART，**/dev/ttyAMA0** 指的是PL011。Linux控制台使用主UART，具体取决于所使用的树莓派型号。此外，如果启用，**/dev/****serial0** 指的是主 UART（如果已启用），如果已启用，**/dev/serial1** 指的是次级 UART。

默认情况下，主 UART (serial0) 被分配给 Linux 控制台。要将串口用于其他目的，必须更改此默认配置。在启动时，**systemd** 会检查 Linux 内核命令行中的任何控制台条目，并将使用其中定义的控制台。要停止此行为，需要从命令行中移除串口控制台设置。这可以通过使用 **raspi-config** 工具轻松完成，选择选项 **3**（接口选项），然后选择 **I6**（串口），并选择 **否**。退出 **raspi-config** 并重启你的树莓派。现在你应该能够访问串口了。完成操作后，别忘了重新启用控制台设置。

对于树莓派 3 和 4，串口（**/dev/ttyS0**）被路由到 GPIO 排针上的 GPIO14 (TXD) 和 GPIO15 (RXD)。早于树莓派 3 的型号使用此端口进行蓝牙通信。在本项目中，我们使用的是树莓派 4，其串口为：**/dev/ttyS0**。如果你使用的是早于 3 型的型号，请使用名为 **/dev/ttyAMA0** 的串口。

**树莓派 4 程序：** 图 14.28 显示了树莓派程序（程序：**RPsender.py**）。在程序开始时，导入了 **serial** 库，并将串口线 **/dev/ttySerial0** 初始化为以 9600 波特率工作。程序生成一个 1 到 1000 之间的随机整数，并通过串口链路将其发送给 BeagleY-AI。然后，它等待接收来自 BeagleY-AI 的递增数字，并在监视器上显示该数字。程序会询问用户是否继续。如果答案是 **y**（或 **Y**），则过程继续。否则，程序在向 BeagleY-AI 发送 "0" 后终止，这也会导致 BeagleY-AI 程序终止。

```
#=================================================================
#           BEAGLEY-AI - RASPBERRY PI 4 COMMUNICATION
#           =========================================
#
# In this program Raspberry Pi 4 sends a random integer number to
# BeagleY-AI. This number is incremented by one and sent back to
# Raspberry Pi 4 where it is displayed
#
# Author: Dogan Ibrahim
# File   : RPsender.py
# Date   : November 2024
#=================================================================
import time
import serial
import random

port = "/dev/ttyS0"
ser = serial.Serial(port, baudrate=9600)
chk = "Y"

while chk == "Y":
    rnd = random.randint(1, 1000)                    # random no
    print("Number sent to BeagleY-AI is: ", rnd)     # display msg
    ser.write(str(rnd).encode())                     # send the msg
    ser.write("\r\n".encode())                       # CR+LF

    resp = ser.readline()                            # read back
    respstr = resp.decode()                          # decode
    num = int(respstr)                               # conv to int
    print("Number received from BeagleY-AI is: ", num)  # display

    chk = input("\nContinue?: ")                     # More?
    chk = chk.upper()

ser.write("0".encode())
ser.write("\r\n".encode())
time.sleep(2)
ser.close()
```
图 14.28 树莓派 4 程序。

**BeagleY-AI 程序：** 图 14.29 显示了 BeagleY-AI 程序（程序：Beaglercv.py）。在程序开始时，导入了 **serial** 库，并将串口线 **/dev/ttyAMA0** 初始化为以 9600 波特率工作。然后，程序等待接收来自树莓派 4 的数字。接收到的数字加一后发送回树莓派 4。如果从树莓派 4 接收到 "0"，程序终止。

```
#------------------------------------------------------------
#
#           BEAGLEY-AI - RASPBERRY PI 4 COMMUNICATION
#           ========================================
#
# In this project BeagleY-AI receives a random number from
# Raspberry Pi4, increments the number by 1 and sends it back
# to Raspberry Pi 4
#
# Program: Beaglercv.py
# Date    : November 2024
# Author  : Dogan Ibrahim
#------------------------------------------------------------
import serial

port = "/dev/ttyAMA0"
ser = serial.Serial(port,baudrate=9600)

num = ""

while True:
    num = ser.readline()              # get the number
    num = num.decode()                # decode
    numv = int(num)                   # conv to integer
    if numv == 0:                     # to exit
        break
    numv = numv + 1                   # increment
    ser.write(str(numv).encode())     # send to BeagleY-AI
    ser.write("\r\n".encode())

ser.close()
```
图 14.29 BeagleY-AI 程序。

#### 测试

- 启动 BeagleY-AI 程序，该程序应阻塞，等待接收来自树莓派 4 的数字。
- 启动树莓派 4 程序。生成的随机整数和 BeagleY-AI 发送的递增数字将显示在监视器上。
- 输入 **y**（或 **Y**）以继续运行程序，否则输入任何其他字符以终止两个程序。
- 图 14.30 显示了树莓派 4 程序的示例运行（假设 BeagleY-AI 程序已经启动）。

```
pi@pi:~ $ python RPsender.py
Number sent to BeagleY-AI is:  655
Number received from BeagleY-AI is:  656

Continue?: y
Number sent to BeagleY-AI is:  924
Number received from BeagleY-AI is:  925

Continue?: y
Number sent to BeagleY-AI is:  295
Number received from BeagleY-AI is:  296

Continue?: y
Number sent to BeagleY-AI is:  408
Number received from BeagleY-AI is:  409

Continue?: n
pi@pi:~ $
```
图 14.30 树莓派 4 程序的示例运行。

## 第 15 章 • 实时时钟 (RTC)

### 15.1 概述

实时时钟 (RTC) 提供精确可靠的时间保持，这对于从简单计时到复杂调度和安全操作的各种应用都非常有益。

没有 RTC，计算机必须依赖于可能通过网络时间协议 (NTP) 等方式从互联网获取日期和时间信息。然而，在许多情况下，像 BeagleY-AI 这样的单板计算机可能没有持续或可靠的网络连接。在这种情况下，RTC 允许板卡即使在网络连接中断或板卡长时间断电的情况下也能保持时间。幸运的是，BeagleY-AI 内置了 DS1340 类型的板载 RTC 用于计时。

RTC 对于以下应用很有用：

- 保持准确的时间和日期
- 为应用程序和事件添加时间戳
- 在指定时间准确调度任务
- 与其他设备进行网络同步

### 15.2 硬件

BeagleY-AI 板上提供了一个小型 1.00 mm 间距、2 针 JST SH 连接器，用于连接纽扣电池（图 15.1），以使 RTC 即使在板卡断电时也能保持时间。

![](img/639a9ec763462a511fb3f632bf5f740d_324_0.png)

### 15.3 设置 RTC 时间

在读取 RTC 时间之前，应将其设置为当前时间。可以使用以下命令准确设置 RTC 时间。此处，日期设置为 2024 年 10 月 15 日，时间设置为 10:46:00：

```
beagle@beagle:~ $ sudo hwclock --set --date "2024-10-15 22:22:22"
```

有两种不同格式的不同时间：

- 系统时间，可以使用 **date** 命令显示
- RTC 时间，可以使用 **sudo hwclock** 命令显示

示例如下：

```
beagle@beagle:~ $ date
Tue Oct 15 09:46:26 UTC 2024
beagle@beagle:~ $ sudo hwclock
2024-10-15 10:47:56.279-31+00:00
```

我们可以使用以下 date 命令将两种时间设置为相同的格式：

```
beagle@beagle:~ $ date +%Y-%m-%d '%H:%M:%S.%N%:z
2024-10-15 10:09:49.749529714+00:00
beagle@beagle:~ $ sudo hwclock
2024-10-15 10:09:57.807556+00:00
```

请注意，两个时间读数可能略有不同。环境条件可能导致电子设备略微失步并引起漂移。RTC 是精确的设备，采用各种方法来尽可能减小漂移，例如通过补偿温度变化。

要同步系统时钟，请输入命令：

```
beagle@beagle:~ $ sudo hwclock –systohc
```

现在，让我们快速连续地显示系统时间和 RTC 时间。你应该会看到两者之间可能有大约一秒的差异。这是因为查询和显示 RTC 时钟可能需要大约一秒钟。

## 第16章 • 使用BeagleY-AI进行人工智能（AI）

### 16.1 概述

尽管BeagleY-AI可以作为通用单板计算机使用，但它是专为人工智能应用而开发的。其处理器采用德州仪器AM67A四核Cortex-A53，主频1.4GHz，并配备一个运行在800MHz的ARM Cortex-R5F处理器用于处理通用任务。该处理器集成了2个C7x DSP模块和一个矩阵乘法加速器（MMA），增强了AI性能，使该板适用于基于AI的应用。每个C7x DSP提供2 TOPS的算力，因此总共提供4 TOPS的处理能力。此外，还提供了一个图形加速器，提供50GFlops的算力，用于AI应用所需的视频和多任务操作。

由于BeagleY-AI是一款新产品，目前利用该板的基于AI的项目还很少。在本章中，我们将开发一个使用TensorFlow Lite进行物体检测的AI项目。其他使用BeagleY-AI的基于AI的项目链接可以在本章的不同部分找到。

### 16.2 BeagleY-AI详细硬件规格

在研究其在AI项目中的应用之前，了解一下BeagleY-AI的详细硬件规格是很有趣的。为此，你应该安装inxi应用程序：

```
beagle@beagle:~ $ sudo apt install inxi
```

只需输入`inxi -F`即可运行该程序。图16.1显示了输出结果，其中列出了CPU、内存、磁盘、音频、网络等详细信息。

```
beagle@beagle:~$ inxi -F
System:
  Host: beagle Kernel: 6.1.83-ti-arm64-r63 arch: aarch64 bits: 64
    Console: pty pts/0 Distro: Debian GNU/Linux 12 (bookworm)
Machine:
  Type: ARM System: BeagleBoard.org BeagleY-AI details: N/A
CPU:
  Info: quad core model: N/A variant: cortex-a53 bits: 64 type: MCP cache:
    L2: 512 KiB
  Speed: N/A min/max: N/A cores: No per core speed data found.
Graphics:
  Device-1: hdmi-connector driver: display_connector v: N/A
  Device-2: am62p-pvr driver: N/A
  Device-3: am62p-pvr driver: N/A
  Display: x11 server: X.org v: 1.21.1.7 driver: X: loaded: N/A
    unloaded: fbdev,modesetting gpu: display_connector note: X driver n/a
    tty: 80x24 resolution: 1680x1050
  API: OpenGL Message: GL data unavailable in console. Try -G --display
Audio:
  Device-1: hdmi-connector driver: display_connector
  Device-2: simple-audio-card driver: asoc_simple_card
  API: ALSA v: k6.1.83-ti-arm64-r63 status: kernel-api
  Server-1: PipeWire v: 1.0.5 status: active
Network:
  Message: No ARM data found for this feature.
  IF-ID-1: docker0 state: down mac: 02:42:b8:ba:c9:0d
  IF-ID-2: dummy0 state: down mac: b2:1d:1f:ea:8f:94
  IF-ID-3: eth0 state: down mac: c0:d6:0a:f9:cd:86
  IF-ID-4: SoftAp0 state: down mac: 12:ca:bf:d9:e9:b3
  IF-ID-5: usb0 state: down mac: 1c:ba:8c:a2:ed:6b
  IF-ID-6: usb1 state: down mac: 1c:ba:8c:a2:ed:6d
  IF-ID-7: wlan0 state: up mac: 10:ca:bf:d9:e9:b2
Drives:
  Local Storage: total: 29.54 GiB used: 7.44 GiB (25.2%)
  ID-1: /dev/mmcblk1 vendor: Lexar model: LX32G size: 29.54 GiB
Partition:
  ID-1: / size: 24.79 GiB used: 7.38 GiB (29.8%) fs: ext4 dev: /dev/mmcblk1p3
Swap:
  ID-1: swap-1 type: partition size: 4 GiB used: 0 KiB (0.0%)
    dev: /dev/mmcblk1p2
Sensors:
  System Temperatures: cpu: N/A mobo: N/A
  Fan Speeds (RPM): cpu: 0
Info:
  Processes: 190 Uptime: 7m Memory: 3.7 GiB used: 852.3 MiB (22.5%)
  Init: systemd target: graphical (5) Shell: Bash inxi: 3.3.26
beagle@beagle:~$
```

图16.1 详细硬件规格。

### 16.3 项目1 - BeagleY-AI TensorFlow Lite物体检测

本项目描述了如何在BeagleY-AI平台上使用TensorFlow Lite设置和运行物体检测模型。完整的硬件和软件细节，以及所需软件的逐步安装说明，请参阅以下网站：

https://docs.beagleboard.org/boards/beagley/ai/demos/beagley-ai-object-detection-tutorial.html#

以及

https://www.cnx-software.com/2024/10/13/beagley-ai-review-sbc-debian-12-tensorflow-lite-ai-demos/

本项目需要以下物品：

- Beagle-Y AI开发板
- USB网络摄像头。作者使用了一款全高清1080P、1200万像素、F/#2.0、F:4.8mm的AUSDOM网络摄像头，但其他网络摄像头也应该可以工作。
- 连接到你的Beagle-Y AI的GUI桌面
- 连接到你的Beagle-Y AI的互联网连接，用于安装所需软件

开发本项目的步骤如下（为清晰起见，用户输入的字符以粗体显示）：

- 在桌面GUI上打开一个终端会话
- 使用Miniforge/Mambaforge 24.3.0.0安装Conda的轻量级版本：

  ```
  wget https://github.com/conda-forge/miniforge/releases/download/24.3.0-0/Mambaforge-24.3.0-0-Linux-aarch64.sh
  bash Mambaforge-24.3.0-0-Linux-aarch64.sh
  ```

- 接受Conda许可协议
- 通过输入以下命令检查Conda是否已成功安装：

  ```
  conda --version
  ```

  你应该看到版本号显示为：`conda 24.3.0`
- 创建一个Python 3.9的虚拟环境：

  ```
  conda create --name myenv python=3.9
  ```

- 激活虚拟环境：

  ```
  conda activate myenv
  ```

- 安装所需的Python包：

  ```
  pip install https://github.com/google-coral/pycoral/releases/download/v2.0.0/tflite_runtime-2.5.0.post1-cp39-cp39-linux_aarch64.whl
  pip install numpy==1.26.4
  pip install opencv-python
  pip install tflite-runtime
  ```

- 为物体识别模型创建一个目录：

  ```
  mkdir object-recognition
  cd object-recognition
  ```

- 下载预训练模型并解压到目录**TFLite_model**：

  ```
  wget https://storage.googleapis.com/download.tensorflow.org/models/tflite/coco_ssd_mobilenet_v1_1.0_quant_2018_06_29.zip
  unzip coco_ssd_mobilenet_v1_1.0_quant_2018_06_29.zip -d TFLite_model
  ```

- 将USB网络摄像头连接到BeagleY-AI的一个USB端口，并输入以下命令查找你的视频驱动程序：

  ```
  ls -l /dev | grep video
  ```

在作者的应用中，此命令的结果如图16.2所示，视频驱动程序编号为0。

```
(base) beagle@beagle:~/object-recognition$ ls -l /dev | grep video
crw-rw---- 1 root video 29, 0 Dec 21 16:56 fb0
crw-rw----+ 1 root video 235, 0 Dec 21 16:56 media0
crw-rw----+ 1 root video 81, 0 Dec 21 16:56 video0
crw-rw----+ 1 root video 81, 1 Dec 21 16:56 video1
crw-rw----+ 1 root video 81, 2 Dec 20 21:58 video2
crw-rw----+ 1 root video 81, 3 Dec 20 21:58 video3
crw-rw----+ 1 root video 81, 4 Dec 20 21:58 video4
```

图16.2 网络摄像头视频驱动程序

- 使用nano文本编辑器创建一个名为**object-detection.py**的文件，并将图16.3所示的程序复制到此文件中。**注意：此程序是从以下网站复制的：**

  https://docs.beagleboard.org/boards/beagleai/demos/beagleai-object-detection-tutorial.html#

  ```
  nano object-detection.py
  ```

输入**Ctrl+X**，然后输入**Y**以保存并退出nano文本编辑器。

```python
import os
import argparse
import cv2
import numpy as np
import time
from threading import Thread
import importlib.util
from typing import List
import sys
from tflite_runtime.interpreter import Interpreter, load_delegate

video_driver_id = 3

class VideoStream:
    """Handles video streaming from the webcam."""
    def __init__(self, resolution=(640, 480), framerate=30):
        self.stream = cv2.VideoCapture(video_driver_id)
        self.stream.set(cv2.CAP_PROP_FOURCC, cv2.VideoWriter_fourcc(*'MJPG'))
        self.stream.set(3, resolution[0])
        self.stream.set(4, resolution[1])
        self.grabbed, self.frame = self.stream.read()
        self.stopped = False

    def start(self):
        """Starts the thread that reads frames from the video stream."""
        Thread(target=self.update, args=()).start()
        return self

    def update(self):
        """Continuously updates the frame from the video stream."""
        while True:
            if self.stopped:
                self.stream.release()
                return
            self.grabbed, self.frame = self.stream.read()

    def read(self):
        """Returns the most recent frame."""
        return self.frame

    def stop(self):
        """Stops the video stream and closes resources."""
        self.stopped = True

def load_labels(labelmap_path: str) -> List[str]:
    """Loads labels from a label map file."""
    try:
        with open(labelmap_path, 'r') as f:
            labels = [line.strip() for line in f.readlines()]
        if labels[0] == '???':
            labels.pop(0)
        return labels
```

```python
except IOError as e:
    print(f"Error reading label map file: {e}")
    sys.exit()

def main():
    # 参数解析
    parser = argparse.ArgumentParser()
    parser.add_argument('--modeldir', required=True, help='包含.tflite文件的文件夹')
    parser.add_argument('--graph', default='detect.tflite', help='.tflite文件的名称')
    parser.add_argument('--labels', default='labelmap.txt', help='标签映射文件的名称')
    parser.add_argument('--threshold', default='0.5', help='最低置信度阈值')
    parser.add_argument('--resolution', default='1280x720', help='期望的摄像头分辨率')
    args = parser.parse_args()

    # 配置
    model_path = os.path.join(os.getcwd(), args.modeldir, args.graph)
    labelmap_path = os.path.join(os.getcwd(), args.modeldir, args.labels)
    min_conf_threshold = float(args.threshold)
    resW, resH = map(int, args.resolution.split('x'))

    # 加载标签和解释器
    labels = load_labels(labelmap_path)
    interpreter = Interpreter(model_path=model_path)
    interpreter.allocate_tensors()

    # 获取模型详情
    input_details = interpreter.get_input_details()
    output_details = interpreter.get_output_details()
    height, width = input_details[0]['shape'][1:3]
    floating_model = (input_details[0]['dtype'] == np.float32)

    outname = output_details[0]['name']
    boxes_idx, classes_idx, scores_idx = (1, 3, 0) if 'StatefulPartitionedCall' in outname else (0, 1, 2)

    # 初始化视频流
    videostream = VideoStream(resolution=(resW, resH), framerate=30).start()
    time.sleep(1)

    frame_rate_calc = 1
    freq = cv2.getTickFrequency()

    while True:
        t1 = cv2.getTickCount()
        frame = videostream.read()
        frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        frame_resized = cv2.resize(frame_rgb, (width, height))
        input_data = np.expand_dims(frame_resized, axis=0)

        if floating_model:
            input_data = (np.float32(input_data) - 127.5) / 127.5

        interpreter.set_tensor(input_details[0]['index'], input_data)
        interpreter.invoke()

        boxes = interpreter.get_tensor(output_details[boxes_idx]['index'])[0]
        classes = interpreter.get_tensor(output_details[classes_idx]['index'])[0]
        scores = interpreter.get_tensor(output_details[scores_idx]['index'])[0]

        for i in range(len(scores)):
            if min_conf_threshold < scores[i] <= 1.0:
                ymin, xmin, ymax, xmax = [int(coord) for coord in (boxes[i] * [resH, resW, resH, resW])]
                cv2.rectangle(frame, (xmin, ymin), (xmax, ymax), (10, 255, 0), 2)
                object_name = labels[int(classes[i])]
                label = f'{object_name}: {int(scores[i] * 100)}%'
                labelSize, baseLine = cv2.getTextSize(label, cv2.FONT_HERSHEY_SIMPLEX, 0.7, 2)
                label_ymin = max(ymin, labelSize[1] + 10)
                cv2.rectangle(frame, (xmin, label_ymin - labelSize[1] - 10), (xmin + labelSize[0], label_ymin + baseLine - 10), (255, 255, 255), cv2.FILLED)
                cv2.putText(frame, label, (xmin, label_ymin - 7), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (0, 0, 0), 2)

        cv2.putText(frame, f'FPS: {frame_rate_calc:.2f}', (30, 50), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 255, 0), 2, cv2.LINE_AA)
        cv2.imshow('Object detector', frame)

        t2 = cv2.getTickCount()
        time1 = (t2 - t1) / freq
        frame_rate_calc = 1 / time1

        if cv2.waitKey(1) == ord('q'):
            break

    cv2.destroyAllWindows()
    videostream.stop()

if __name__ == "__main__":
    main()
```

图 16.3 程序：object-detection.py

-   请确保根据您的视频驱动程序，在文件 **object-detection.py** 中更改视频驱动程序 ID。此处，视频驱动程序 ID 设置为 0。
-   在 GUI 桌面模式下，输入以下命令运行程序：

    ```
    (base) beagle@beagle:~/object-recognition$ python3 object_detection.py --modeldir=TFLite_model
    ```

-   移动摄像头以聚焦于一个物体，您应该会在屏幕左上角看到物体识别结果。图 16.4 展示了识别键盘的示例。图 16.5 展示了识别笔记本电脑的另一个示例。

![](img/639a9ec763462a511fb3f632bf5f740d_333_0.png)

图 16.4 识别键盘

![](img/639a9ec763462a511fb3f632bf5f740d_334_0.png)

图 16.5 识别笔记本电脑

在此项目中，BeagleY-AI 仅显示 3 FPS 的帧率。一些用户建议使用德州仪器深度学习库在 BeagleY-AI 上进行更快的处理。

### 16.4 BeagleY-AI ChatGPT

此项目使用 BeagleY-AI 的语音输入和语音输出功能。该项目采用 ReSpeaker Lite 作为音频输入和输出设备，实现与 ChatGPT 和语音转文本转换服务的交互。完整的项目详情可在以下网站获取：

https://wiki.seeedstudio.com/respeaker_lite_beagley-ai_chatgpt/

此项目所需的硬件为：

-   BeagleY-AI
-   ReSpeaker Lite USB-2 –麦克风阵列

该项目基于 Python 编程，程序实现了一个监听唤醒词的语音助手。该词被转换为文本，使用 GPT-4 生成响应。然后将响应转换为语音并播放给用户。如果程序三次未能识别命令，它将返回监听模式，直到再次检测到唤醒词。完整的项目详情，包括 Python 程序，均在上述网站中给出。

### 16.5 BeagleY-AI 智能助手

这是一个智能语音助手项目，该项目响应人提出的提示。项目中使用了 OpenAI。完整的硬件和软件项目详情在以下网站中给出：

https://medium.com/@s-kodiganti/designing-a-smart-assistant-with-beagley-ai-139d0451cd15

项目所需如下：

-   BeagleY-AI
-   Google AIY 语音套件
-   USB 麦克风
-   USB 显示器+键盘+鼠标
-   OpenAI 开发者账户

### 16.6 BeagleY-AI 机器人技术

这是一个 YouTube 视频，展示了 BeagleY-AI 在机器人技术中的应用。视频中展示了一个带有吸盘和外部气管的机械臂。在此项目中，您将一个物体放入盒子中心，它会检测该物体，将其拾起并放置到相应的盒子中。

此项目的完整详情可在以下 YouTube 网站获取：

https://www.youtube.com/shorts/wcF1PEYnZWk

### 16.7 BeagleY-AI 机器学习

此 YouTube 视频展示了 BeagleY-AI 在机器学习中的应用。项目详情可在以下 YouTube 网站获取：

https://www.youtube.com/watch?v=rPUL7HnFPDI

## 第 17 章 • 有用网站

更多信息、项目、教程和文档可在 Beagleboard 论坛网站上获取。读者可以在以下网站搜索各种硬件和软件相关项目：

openbeagle.org

本章列出了一些有用的网站，以帮助读者获取更多关于使用 BeagleY-AI 的信息。

-   https://forum.beagleboard.org/
-   https://www.beagleboard.org/collaborate
-   https://www.beagleboard.org/boards/beagley-ai
-   https://www.ti.com/tool/BEAGLEY-AI
-   https://www.elektor.com/products/beagley-ai-sbc-with-gpu-dsp-and-ai-accelerators?srltid=AfmBOooUO2Nc38wi62qUJwZXDP7l21Nznru-9LY2hDUOhFJ8XVbluzd5R
-   https://docs.beagle.cc/books/beaglebone-cookbook/index.html
-   https://community.element14.com/products/devtools/single-board-computers/next-genbeaglebone/b/blog/posts/beaglebone-control-stepper-motors-with-pru---part-5-it-works
-   https://www.hackster.io/cw-earley/simple-bluetooth-device-detection-0d2469#schematics
-   https://docs.beagle.cc/boards/beagley/ai/demos/beagley-ai-using-i2c-oled-display.html
-   https://docs.beagleboard.org/boards/beagley/ai/demos/beagley-ai-using-i2c-oled-display.html
-   https://www.youtube.com/watch?v=SaIpz00lE84
-   https://medium.com/@s-kodiganti/designing-a-smart-assistant-with-beagley-ai-139d0451cd15
-   https://www.cnx-software.com/2024/10/13/beagley-ai-review-sbc-debian-12-tensorflow-lite-ai-demos/
```

## 索引

- A
  - AM67A 12
  - API 密钥 291
- B
  - 二进制计数 127
  - 空行 72
  - 蓝牙 11
  - BM3301 11
  - BME280 200
- C
  - 摄像头 12
  - LED追逐效果 135
  - chmod 32
  - 命令提示符 27
  - 注释 72
  - 控制台命令 27
  - 流程控制 85
  - CPU温度 25
  - CSI端口 15
- D
  - DAC 235
  - 调试UART 12
  - 字典变量 83
  - 显示支持 15
  - 距离测量 168
  - dpkg 39
  - 黄昏灯光 166
- E
  - 电子骰子 145
  - 转义序列 79
  - 异常 111
- F
  - 风扇接口 12, 15
  - 文件权限 31
  - Flask 297
- G
  - gedit 66
  - GPIO接口 120
  - GPS 312
- H
  - head 38
- I
  - 缩进 73
  - IP地址 21
- J
  - JTAG 12, 13
- K
  - 键盘输入 83
  - 键盘矩阵 206
- L
  - LCD 152
  - 续行符 72
  - 列表变量 80
  - 注销 56
- M
  - MCP23017 217
  - MCP3002 221
  - MCP4921 235
  - MCP23S17 251
- N
  - nano 57
- P
  - 引脚定义 120
  - ping 43
  - 绘制图表 176
  - 端口扩展器 251
  - 电源按钮 12
  - 电源管理器 5
  - PuTTY 22
  - pwd 30
  - PWM 217
- R
  - R5核心 14
  - 反应计时器 161
  - 旋转LED 137
  - RTC 12, 325
- S
  - SCL 152
  - 截图 53
  - SDA 152
  - 安全锁 214
  - 串行通信 303
  - shutdown 41
  - sort 36
  - SPI总线 217
  - SSH 19
  - 字符串 77
- T
  - tail 38
  - TCP 266
  - 终端模拟器 21, 46
  - ThingSpeak 291
  - Thonny 53, 65
  - TMP36DZ 230
  - top 39
  - TOPS 11
  - 三角函数 96
  - 元组变量 82
- U
  - UDP 266
  - uname 28
  - 用户自定义函数 96
  - 用户设置 52
- V
  - 电压表 220
- W
  - Web服务器 300
  - WiFi 11, 265
  - 通配符 36

## BeagleY-AI 手册

AI、Python与硬件项目实用指南

欢迎开启您的BeagleY-AI之旅！这款紧凑、强大且价格亲民的单板计算机非常适合开发者和爱好者。凭借其**专用的4 TOPS AI协处理器**和**1.4GHz四核Cortex-A53 CPU**，BeagleY-AI能够胜任**AI应用**和实时I/O任务。它搭载**德州仪器AM67A处理器**，提供DSP、3D图形单元和视频加速器。

本手册包含超过50个实践项目，涵盖广泛的主题——从使用LED和传感器的基础电路到AI驱动的项目。每个项目均使用Python 3编写，并包含详细解释和完整程序清单以指导您。无论您是初学者还是进阶者，都可以直接按照这些项目操作，或根据自己的创意想法进行修改。

### 您将实践的项目

以下是本手册中一些精彩项目的预览：

- **基于LED或蜂鸣器的莫尔斯电码练习器**
  输入一条信息，看着它通过LED或蜂鸣器将您的文字翻译成莫尔斯电码而变得生动起来。
- **超声波距离测量**
  使用超声波传感器测量距离，并实时显示结果。
- **环境数据显示与可视化**
  从BME280传感器收集温度、气压和湿度读数，并在图形界面上显示或绘制图表。
- **SPI – 带ADC的电压表**
  学习如何使用外部ADC测量电压，并在您的BeagleY-AI上显示结果。
- **GPS坐标显示**
  使用GPS模块跟踪您的位置，并在屏幕上查看地理坐标。
- **BeagleY-AI与树莓派4通信**
  探索如何让您的BeagleY-AI和树莓派通过串行链路进行通信并交换数据。
- **基于TensorFlow Lite的AI目标检测**
  在BeagleY-AI平台上设置并运行使用TensorFlow Lite的目标检测模型，提供完整的硬件和软件细节。

Elektor International Media
www.elektor.com
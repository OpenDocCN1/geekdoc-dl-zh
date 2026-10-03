
将模块程序文件放在主程序所在的文件夹中。

修改`PYTHONPATH`环境变量，使其包含模块程序所在的文件夹。

将模块程序放在`PYTHONPATH`已包含的某个文件夹中。

## 第8章 • BeagleY-AI LED项目

### 8.1 概述

本章介绍BeagleY-AI硬件接口以及在简单项目中使用LED。BeagleY-AI通过其GPIO（通用输入输出）端口连接器连接到外部电子电路和设备。这是一个2.54毫米、40针的扩展排针，排列成2x20的条带，如图8.1所示。I/O端口编号为`GPIOnn`。

![](img/639a9ec763462a511fb3f632bf5f740d_119_0.png)

### 8.2 BeagleY-AI GPIO引脚定义

当GPIO连接器位于电路板的远端时，从连接器左侧开始的引脚编号为1、3、5、7等，而顶部的引脚编号为2、4、6、8等（图8.2）。

![](img/639a9ec763462a511fb3f632bf5f740d_120_0.png)

图8.2 GPIO引脚编号。

GPIO提供26个通用双向I/O引脚。其中一些引脚具有多种功能。例如，`GPIO10`是一个通用I/O引脚，与SPI MOSI和`SPI0`共享。

提供两个电源输出：+3.3 V和+5.0 V。GPIO引脚在+3.3 V逻辑电平下工作（不同于许多其他在+5 V下工作的计算机电路）。一个引脚可以是输入或输出。配置为输出时，引脚电压为0 V（逻辑0）或+3.3 V（逻辑1）。BeagleY-AI通常使用外部电源（例如，市电适配器）以+5 V输出运行。3.3 V输出引脚可提供高达16 mA的电流。所有输出引脚的总电流不应超过51 mA的限制。将外部设备连接到GPIO引脚时应小心，因为抽取过大电流或短路引脚很容易损坏你的BeagleY-AI。5 V引脚可提供的电流量取决于许多因素，例如设备本身所需的电流、USB外设消耗的电流、摄像头电流、微型HDMI端口电流等。

配置为输入时，高于+1.7 V的电压将被视为逻辑1，低于+1.7 V的电压将被视为逻辑0。应注意不要向任何I/O引脚提供大于+3.3 V的电压，因为高电压很容易损坏你的BeagleY-AI板，因为没有过压保护电路。

### 8.3 项目1 – 闪烁LED

**描述：** 这可能是你可以用BeagleY-AI设计的最简单的硬件项目。在这个项目中，你将把一个LED连接到BeagleY-AI的一个端口，然后以每秒一次的速率闪烁LED。该项目的目的是展示如何编写一个简单的Python程序，然后从文件中运行。该项目还展示了如何将LED连接到BeagleY-AI GPIO引脚。此外，该项目展示了如何使用GPIO库来配置和设置GPIO引脚为逻辑0或1。

**框图：** 项目的框图如图8.3所示。

![](img/639a9ec763462a511fb3f632bf5f740d_121_0.png)

*图8.3 项目的框图。*

**电路图：** 项目的电路图如图8.4所示。一个小型低电流LED通过一个限流电阻连接到BeagleY-AI的端口引脚`GPIO17`（引脚11）。限流电阻的值计算如下：

GPIO引脚的输出高电平为3.3 V。LED两端的电压约为1.8 V。流过LED的电流取决于所用LED的类型和所需的亮度。假设我们使用的是一个小型LED，我们可以假设LED的正向电流约为3 mA。那么，限流电阻的值为：

`R = (3.3 V – 1.8 V) / 3 mA = 500 Ω`。我们可以选择一个470 Ω的电阻。

在图8.4中，LED以电流源模式工作，其中GPIO引脚的高电平输出驱动LED。LED也可以以电流灌入模式工作，其中LED的另一端连接到+3.3 V电源而不是地。在电流灌入模式下，当GPIO引脚处于逻辑低电平时，LED点亮。

![](img/639a9ec763462a511fb3f632bf5f740d_122_0.png)

**构建：** 该项目在面包板上构建，如图8.5所示。使用跳线将LED连接到GPIO端口。注意，LED的短边必须接地。

![](img/639a9ec763462a511fb3f632bf5f740d_122_1.png)

**程序清单：** I/O编程所需的`libgpiod`库应该已经安装在默认镜像中，如果未安装，请使用以下命令安装：`sudo apt-get install python3-libgpiod`

该程序名为`led.py`，其代码清单如图 8.6 所示。程序使用`nano`文本编辑器编写。在程序开头，导入了`gpiod`和`time`库。然后，将`LED`连接到 GPIO 端口 17，并将其配置为输出，默认值为 0，即程序开始时 LED 处于关闭状态。接着形成一个无限`while`循环，在循环中 LED 被开启和关闭，每次输出之间有一秒的延迟。函数`set_value()`用于将 GPIO 引脚的值设置为 0 或 1。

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

如果您希望从 GUI 桌面环境运行程序，应使用 Thonny IDE。如果程序尚未在您的默认目录中，请输入程序。点击`Run`运行程序。您应该看到 LED 每秒闪烁一次。要终止程序，请点击`STOP`按钮关闭屏幕。

> 注意：您可以使用`winSCP`文件复制程序（可从互联网免费获取）将程序从您的 BeagleY-AI 主目录复制到您的 PC。

### 8.4 项目 2 – 交替闪烁 LED

**描述：** 本项目与前一个类似，但这里使用了两个 LED，它们每秒交替闪烁。本项目的目标是展示如何将多个 LED 连接到 BeagleY-AI。

**框图：** 项目的框图如图 8.7 所示。

![](img/639a9ec763462a511fb3f632bf5f740d_124_0.png)

**电路图：** 项目的电路图如图 8.8 所示。两个小型 LED 通过限流电阻连接到 BeagleY-AI 的端口引脚`GPIO17`（引脚 11）和`GPIO27`（引脚 13）。

![](img/639a9ec763462a511fb3f632bf5f740d_125_0.png)

图 8.8 项目的电路图。

**程序清单：** 程序名为`alternate.py`，其代码清单如图 8.9 所示。程序使用`nano`文本编辑器编写。在程序开头，`led1`和`led2`分别连接到 GPIO 端口 17 和 27，并配置为输出。程序的其余部分在`while`循环中无限执行，其中 LED 交替开启和关闭，每次输出之间有一秒的延迟。输入 Ctrl+C 可终止程序。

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

**电路图：** 项目的电路图如图 8.11 所示。LED 通过 470 欧姆限流电阻连接到 8 个 GPIO 引脚。以下 8 个 GPIO 引脚被组合为一个 8 位端口，其中`GPIO2`配置为最低有效位（LSB），`GPIO9`配置为最高有效位（MSB）：

| | MSB | | | | | | | LSB |
|---|---|---|---|---|---|---|---|---|
| GPIO: | 9 | 10 | 22 | 27 | 17 | 4 | 3 | 2 |
| 引脚号: | 21 | 19 | 15 | 13 | 11 | 7 | 5 | 3 |

![](img/639a9ec763462a511fb3f632bf5f740d_127_0.png)

图 8.11 项目的电路图。

**构建：** 项目在面包板上构建，如图 8.12 所示。请注意，在本项目中，一个`T-Cobbler`（图 8.13）通过排线连接到 BeagleY-AI 的 40 引脚 GPIO 排针。排线的另一端使用 T 型连接器，插入面包板。这种设置使得连接到 BeagleY-AI 排针非常容易，尤其是在需要进行大量连接时。GPIO 引脚名称写在 T-cobbler 上，便于访问。

![](img/639a9ec763462a511fb3f632bf5f740d_128_0.png)

图 8.12 在面包板上构建项目。

![](img/639a9ec763462a511fb3f632bf5f740d_128_1.png)

图 8.13 T-Cobbler。

**程序清单：** 程序名为`LEDCNT.py`，其代码清单如图 8.14 所示。程序使用`nano`文本编辑器编写。在程序开头，LED 连接到 GPIO 端口并配置为输出。在主程序内部，形成一个无限循环，在此循环内，LED 以二进制方式递增计数。

变量`cnt`用作计数器。函数`Port_Output`用于控制 LED。该函数可以接受 0 到 255 的整数，并使用内置函数`bin`将输入数字（`x`）转换为二进制。然后，从输出字符串`b`中移除前导字符`"0b"`（`bin`函数在转换后的字符串开头插入字符`"0b"`）。之后，通过插入前导 0 将转换后的字符串`b`补足为 8 个字符。然后，该字符串从最低有效位（`GPIO2`）位置开始，逐位发送到端口。结果是 8 个 LED 以二进制方式递增计数。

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

**程序清单：** 程序名为`LEDCNT.py`，其清单如图8.14所示。该程序使用`nano`文本编辑器编写。程序开头导入了`gpiod`和`time`模块。然后，定义了一个名为`PORT`的列表，包含8个元素。在主程序内部，创建了一个无限循环，在此循环中，变量`cnt`作为函数`Port_Output`的参数。与生成数字对应的二进制模式被发送到端口，从而将LED**点亮**或**熄灭**。每次输出后，变量`cnt`递增1。当`cnt`达到255时，它被重置为0。


# 电路图

图12.4展示了项目的电路图。注意，端口扩展器的I²C引脚连接到BeagleY-AI的GPIO2（SDA）和GPIO3（SCL）引脚。LED连接到MCP23017的端口引脚GPA0（引脚21）。MCP23017的地址选择位全部接地。

![](img/639a9ec763462a511fb3f632bf5f740d_218_1.png)

更多关于MCP23017芯片的信息可从数据手册中获取：

http://docs-europe.electrocomponents.com/webdocs/137e/0900766b8137eed4.pdf

# 程序清单

图12.5展示了程序清单（程序：`MCP23017`）。在程序开始时，GPIOA被配置为输出。然后，创建一个无限循环，LED在每次输出之间延迟一秒后开启和关闭。函数`bus.write_byte_data()`向指定的I²C设备地址和指定的寄存器地址写入一个字节。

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

## 12.3 项目2 - SPI ADC - 电压表

### 描述

这是一个电压表项目。由于BeagleY-AI没有板载模数转换器（ADC），本项目使用了一个外部ADC芯片（MCP3002）。待测电压被施加到ADC上，其值显示在屏幕上。

### 框图

图12.6展示了框图。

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

当`CPOL = 0`时，时钟的有效状态为1，空闲状态为0。对于`CPHA = 0`，数据在时钟的上升沿被采样，在下降沿被移出。对于`CPHA = 1`，数据在时钟的下降沿被采样，在上升沿被移出。

当`CPOL = 1`时，时钟的有效状态为0，空闲状态为1。对于`CPHA = 0`，数据在时钟的下降沿被采样，在上升沿被输出。对于`CPHA = 1`，数据在时钟的上升沿被采样，在下降沿被移出。

BeagleY-AI SPI总线引脚如下：

- MOSI GPIO10
- MISO GPIO9
- SCLK GPIO11
- CE0 GPIO8

### 电路图

本项目使用双MCP3002 ADC芯片为BeagleY-AI提供模拟输入能力。该芯片具有以下特性：

- 10位分辨率（0到1023量化级别）
- 片上采样保持
- SPI总线兼容
- 宽工作电压（+2.7 V至+5.5 V）
- 75 Ksps采样率
- 5 nA待机电流，50 µA工作电流

MCP3002是一款逐次逼近型10位ADC，带有片上采样保持放大器。该器件可通过编程配置为差分输入对或双路单端输入。该器件采用8引脚封装。图12.8显示了MCP3002的引脚配置。

![](img/639a9ec763462a511fb3f632bf5f740d_222_0.png)

引脚定义如下：

- Vdd/Vref：电源和参考电压输入
- CH0：通道0模拟输入
- CH1：通道1模拟输入
- CLK：SPI时钟输入
- DIN：SPI串行数据输入
- DOUT：SPI串行数据输出
- CS/SHDN：片选/关断输入

在本项目中，电源电压和参考电压均设置为+3.3 V。因此，数字输出码由下式给出：

数字输出码 = 1024 x Vin / 3.3

或，数字输出码 = 310.30 x Vin

每个量化级别对应3300 mV/1024 = 3.22 mV。因此，例如，输入数据`"00 0000001"`对应3.22 mV，`"00 0000010"`对应6.44 mV，依此类推。

MCP3002 ADC有两个配置位：SGL/DIFF和ODD/SIGN。这些位位于符号位之后，用于选择输入通道配置。SGL/DIFF用于选择单端或伪差分模式。ODD/SIGN位在单端模式下选择使用哪个通道，在伪差分模式下用于确定极性。在本项目中，我们使用通道0 (CH0)的单端模式。根据MCP3002数据手册，SGL/DIFF和ODD/SIGN必须分别设置为1和0。

图12.9显示了项目的电路图，其中待测电压直接施加到ADC的CH0输入。

![](img/639a9ec763462a511fb3f632bf5f740d_223_0.png)

图12.9 项目电路图。

### 程序清单

必须在你的BeagleY-AI上安装`spidev`，定义SPI overlay，并授予`spidev`权限：

- `beagle@beagle:~ $ sudo apt-get install python3-spidev`
- 编辑文件`/boot/firmware/extlinux/extlinux.conf`并添加以下行：

    `fdt overlays /overlays/k3-am67a-beagley-ai-spidev0.dtbo`

- `beagle@beagle:~ $ sudo nano /boot/firmware/extlinux/extlinux.conf`
- 按`Ctrl+X`，然后按`Y`保存并退出编辑器
- 重启你的BeagleY-AI

    `beagle@beagle:~ $ sudo reboot`

- 授予`spidev`权限

    `beagle@beagle:~ $ sudo chmod ugo+rwx /dev/spidev*`

> **注意：** Overlays位于目录：`/boot/firmware/overlays`，应添加到文件：`/boot/firmware/extlinux/extlinux.conf`。

图12.10显示了程序清单（`voltmeter.py`）。函数`get_adc_data`用于读取模拟数据，其中通道号 (`channel_no`)在函数参数中指定为0或1。注意，我们必须向芯片发送起始位，后跟SGL/DIFF和ODD/SIGN位，以及MSBF位。

建议在起始位之前在输入线上发送前导零。这在使用必须一次发送8位的基于微控制器的系统时经常这样做。

可以将以下数据作为字节发送到ADC（SGL/DIFF = 1且ODD/SIGN = channel_no），并带有前导零以获得更稳定的时钟周期。通用数据格式为：

```
0000 000S DCM0 0000 0000 0000
```

其中，S = 起始位，D = SGL/DIFF位，C = ODD/SIGN位，M = MSBF位

对于通道0：`0000 0001 1000 0000 0000 0000` (`0x01`, `0x80`, `0x00`)

对于通道1：`0000 0001 1100 0000 0000 0000` (`0x01`, `0xC0`, `0x00`)

注意，第二个字节可以通过将通道号加2（使其变为2或3）然后如上所示左移6位来发送，从而得到`0x80`或`0xC0`。

芯片返回24位数据（3字节），我们必须从这24位数据中提取正确的10位ADC数据。24位数据采用以下格式（"X"表示无关位）：

```
XXXX XXXX XXXX DDDD DDDD DDXX
```

假设返回的数据存储在24位变量ADC中，我们有：

`ADC[0]` = "XXXX XXXX"

`ADC[1]` = "XXXX DDDD"

`ADC[2]` = "DDDD DDXX"

因此，我们可以通过以下操作提取10位ADC数据：

`(ADC[2] >> 2)`，因此，低字节 = "00DD DDDD"

以及

`(ADC[1] & 15) << 6)`，因此，高字节 = "DD DD00 0000"

将低字节和高字节相加，我们得到10位转换后的ADC数据为：

DD DDDD DDDD

在图12.10程序的开头，创建了一个SPI实例。函数`get_adc_data`从传感器芯片MCP3002读取温度，并返回一个介于0和1023之间的数字值。然后将该值转换为毫伏并在屏幕上显示。图12.11显示了项目的一个示例输出，其中输入CH0连接到GND或+3.3 V。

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

图12.10 程序清单。

![](img/639a9ec763462a511fb3f632bf5f740d_226_0.png)

图12.11 程序示例输出。

## 12.4 项目3 – 电压表 – 输出到LCD

### 描述

本项目与上一个项目基本相同，但此处测量的电压显示在LCD上。

### 框图

图12.12显示了框图。

![](img/639a9ec763462a511fb3f632bf5f740d_227_0.png)

图12.12 框图。

### 电路图

项目的电路图如图12.13所示。LCD和MCP3002的连接方式与之前的项目相同。

![](img/639a9ec763462a511fb3f632bf5f740d_227_1.png)

图12.13 项目电路图。

### 程序清单

图12.14显示了程序清单（`LCDvolt.py`）。该程序与图12.10中的程序基本相同，但此处输出发送到LCD而不是在屏幕上显示。数据以以下格式显示：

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

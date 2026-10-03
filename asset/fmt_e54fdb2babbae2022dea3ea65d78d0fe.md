
**描述：** 在本项目中，你将使用DAC生成具有以下规格的锯齿波信号：

- 峰值电压：3.3 V
- 步进宽度：1 ms
- 步进数：6

项目的框图和电路图与图12.23和图12.24相同。

**程序清单：** 图12.27显示了程序清单（程序：`sawtooth.py`）。该程序与图12.25中给出的程序非常相似。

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

## 12.7.4 项目8 - 生成三角波信号

**描述：** 在本项目中，我们将使用DAC生成三角波信号。

项目的框图和电路图与图12.23和图12.24相同。

**程序清单：** 图12.29显示了程序清单（程序：`triangle.py`）。该程序与图12.27中给出的程序非常相似。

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

## 12.7.5 项目9 - 生成任意波形信号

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

**程序清单：** 图12.32显示了程序清单（程序：`arbit.py`）。波形的采样点存储在一个名为`wave`的列表中。变量`sample`索引该列表，并将采样值发送到DAC。每个采样点的时间指定为1毫秒。通过实验发现，由于DAC例程中的延迟，0.8毫秒的延迟给出了正确的结果。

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

## 12.7.6 项目10 - 生成正弦波信号

**描述：** 在本项目中，我们将使用DAC，利用内置的三角函数`sin`函数生成低频正弦波。生成的正弦波幅度为1.5伏，频率为100赫兹（周期=10毫秒），偏移量为1.5伏。

项目的方框图和电路图如图12.23和图12.24所示。

**程序清单：** 要生成的正弦波频率为100赫兹。该波的周期为10毫秒或10,000微秒。如果我们假设正弦波由100个采样点组成，那么每个采样点应以10,000/100 = 100微秒的间隔输出。采样值将使用Python的三角函数`sin`函数计算。

`sin`函数的格式为：

$$\sin\left(\frac{2\pi \times count}{T}\right)$$

其中，T是波形的周期，等于100个采样点。因此，正弦波被分成100个采样点，每个采样点以100微秒的间隔输出。上述公式可以重写为：

$$\sin(0.0628 \times count)$$

要求波形的幅度为1.5伏。在参考电压为+3.3伏和12位DAC转换器（0到4095量化级）的情况下，1.5伏等于1.5*4095/3.3，即1861.3（即幅度）。因此，我们将在每个采样点将正弦函数乘以幅度，得到：

$$1861.3 \times \sin(0.0628 \times count)$$

本项目中使用的D/A转换器是单极性的，不能输出负值。因此，需要在正弦波上添加一个偏移量，将其平移，使其始终为正。偏移量应大于正弦波最大负值的绝对值，当上述`sin`函数等于1.5时，该绝对值为1861.3。在本项目中，我们添加1.5伏的偏移量，这对应于DAC输出端的十进制值1861.3（即偏移量）。因此，在每个采样点，我们将计算并输出以下值到DAC：

$$1861.3 + 1861.2 \times \sin(0.0628 \times count)$$

正弦波形一个周期的值在程序循环外部使用以下语句获得。列表`sins`包含波形的所有100个正弦值。在程序循环外部计算这些值的原因是为了最小化计算`sin`函数的时间：

```
for i in range(100):
    sins[i] = int(offset + amplitude * sin(R*i))
```

其中，R设置为0.0628。

图12.34显示了程序清单（程序：`sine.py`）。程序的大部分与其他波形生成程序类似。在程序循环内部，正弦波的采样点在每个采样时间发送到DAC。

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

## 12.7.7 项目 11 – SPI 端口扩展器

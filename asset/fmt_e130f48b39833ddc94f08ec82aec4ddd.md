

# OpenCV–将视频流传输到网络浏览器/HTML 页面

> 原文：<https://pyimagesearch.com/2019/09/02/opencv-stream-video-to-web-browser-html-page/>

最后更新于 2021 年 7 月 9 日。

在本教程中，您将学习如何使用 OpenCV 通过 Flask 和 Python 将视频从网络摄像头传输到 web 浏览器/HTML 页面。

你的车被偷过吗？

我的在周末被偷了。让我告诉你，我很生气。

我不能透露太多细节，因为这是一项正在进行的刑事调查，但我可以告诉你的是:

大约六个月前，我和妻子从康涅狄格州的诺沃克搬到了宾夕法尼亚州的费城。我有一辆车，不常开，但还是留着以备不时之需。

在我们附近很难找到停车位，所以我需要一个停车库。

我听说有一个车库，就注册了，并开始把车停在那里。

快进到刚刚过去的这个星期天。

我和妻子来到停车场取车。我们正准备去马里兰看望我的父母，吃些青蟹(马里兰以螃蟹闻名)。

我走向我的车，取下盖子。

我立刻被弄糊涂了——这不是我的车。

***# $&@哪里是我的车？***

短短几分钟后，我意识到了现实——我的车被偷了。

在过去的一周里，我关于即将出版的《计算机视觉的树莓派》 的工作被中断了——我一直在与停车场的所有者、费城警察局和我车上的 GPS 跟踪服务合作，以找出发生了什么。

在事情解决之前，我不能公开透露任何细节，但让我告诉你，有一大堆文件、警察报告、律师信和保险索赔需要我去处理。

我*希望*这个问题在下个月得到解决——我讨厌分心，尤其是让我远离我最喜欢做的事情的分心——教授计算机视觉和深度学习*。*

我成功地利用我的挫折激发了一篇新的与安全相关的计算机视觉博文。

在这篇文章中，我们将学习如何使用 Flask 和 OpenCV 将视频流式传输到网络浏览器。

您将能够在不到 5 分钟的时间内**在 Raspberry Pi 上部署该系统:**

*   只需安装所需的软件包/软件并启动脚本。
*   然后打开你的电脑/智能手机浏览器，导航到 URL/IP 地址观看视频(并确保你的东西没有被盗)。

没有什么比一点视频证据更能抓贼了。

当我继续和警察、保险等做文书工作的时候，你可以开始用树莓派相机武装自己，在你生活和工作的任何地方捕捉坏人。

**要了解如何使用 OpenCV 和 Flask 将视频流式传输到网页浏览器 HTML 页面，*请继续阅读！***

*   【2021 年 7 月更新:新增两个章节。第一部分提供了使用 Django 作为 Flask web 框架的替代方案的建议。第二部分讨论使用 ImageZMQ 通过网络从多个摄像机源向单个中央服务器传输实时视频。

## OpenCV–将视频流传输到网络浏览器/HTML 页面

在本教程中，我们将从讨论 Flask 开始，这是 Python 编程语言的一个微型 web 框架。

我们将学习运动检测的基本原理，以便将其应用到我们的项目中。我们将通过背景减法器来实现运动检测。

从那里，我们将结合 Flask 和 OpenCV，使我们能够:

1.  从 RPi 摄像头模块或 USB 网络摄像头访问帧。
2.  处理帧并应用任意算法(这里我们将使用背景减除/运动检测，但是你也可以应用图像分类、对象检测等。).
3.  将结果流式传输到网页/网络浏览器。

**此外，我们将要讨论的代码将能够支持多个客户端**(即，多个人/网络浏览器/标签同时访问流)，这是你在网上找到的绝大多数例子都无法处理的。

将所有这些部件放在一起，家庭监控系统就能够执行运动检测，然后将视频结果传输到您的网络浏览器。

我们开始吧！

### Flask web 框架

在这一节中，我们将简要讨论 Flask web 框架以及如何在您的系统上安装它。

Flask 是一个流行的用 Python 编程语言编写的微型 web 框架。

与 [Django](https://www.djangoproject.com/) 一起，Flask 是使用 Python 构建 web 应用程序时最常见的 web 框架之一。

然而，与 Django 不同，Flask 是非常轻量级的，这使得它非常容易构建基本的 web 应用程序。

正如我们将在本节中看到的，我们只需要少量代码来促进 Flask 的实时视频流——其余代码要么涉及(1) OpenCV 和访问我们的视频流，要么(2)确保我们的代码是线程安全的，可以处理多个客户端。

如果您需要在机器上安装 Flask，只需以下命令即可:

```py
$ pip install flask
```

现在，继续安装 NumPy、OpenCV 和 imutils:

```py
$ pip install numpy
$ pip install opencv-contrib-python
$ pip install imutils
```

***注:**如果你想完整安装 OpenCV，包括“非自由”(专利)算法，请务必[从源代码](https://pyimagesearch.com/opencv-tutorials-resources-guides/)编译 OpenCV。*

### 项目结构

在我们继续之前，让我们看一下项目的目录结构:

```py
$ tree --dirsfirst
.
├── pyimagesearch
│   ├── motion_detection
│   │   ├── __init__.py
│   │   └── singlemotiondetector.py
│   └── __init__.py
├── templates
│   └── index.html
└── webstreaming.py

3 directories, 5 files
```

为了执行背景减除和运动检测，我们将实现一个名为`SingleMotionDetector`的类——这个类将存在于`pyimagesearch`的`motion_detection`子模块中的`singlemotiondetector.py`文件中。

`webstreaming.py`文件将使用 OpenCV 访问我们的网络摄像头，通过`SingleMotionDetector`执行运动检测，然后通过 Flask web 框架将输出帧提供给我们的网络浏览器。

为了让我们的 web 浏览器有所显示，我们需要用 HTML 填充`index.html`的内容来提供视频提要。我们只需要插入一些基本的 HTML 标记——Flask 将为我们处理将视频流发送到我们的浏览器。

### 实现基本的运动检测器

[![](img/b0baa4f793ff027323e0269b18a3835d.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/opencv_stream_video_flask_browser_video_surveillance_result_03.png)

**Figure 2:** Video surveillance with Raspberry Pi, OpenCV, Flask and web streaming. By use of background subtraction for motion detection, we have detected motion where I am moving in my chair.

我们的运动检测器算法将通过 ***背景减法*** 的形式来检测运动。

大多数背景减除算法的工作原理是:

1.  累加前 *N* 帧的加权平均值
2.  取当前帧并将其从帧的加权平均值中减去
3.  对减法的输出进行阈值处理，以突出像素值有显著差异的区域(“白色”用于前景，“黑色”用于背景)
4.  应用诸如腐蚀和膨胀的基本图像处理技术来去除噪声
5.  利用轮廓检测提取包含运动的区域

我们的运动检测实现将存在于`singlemotiondetector.py`中的`SingleMotionDetector`类中。

我们称之为“单个运动检测器”,因为算法本身只对寻找单个最大的运动区域感兴趣。

我们可以很容易地扩展这种方法来处理多个运动区域。

让我们继续**实现运动检测器。**

打开`singlemotiondetector.py`文件并插入以下代码:

```py
# import the necessary packages
import numpy as np
import imutils
import cv2

class SingleMotionDetector:
    def __init__(self, accumWeight=0.5):
        # store the accumulated weight factor
        self.accumWeight = accumWeight

        # initialize the background model
        self.bg = None
```

2-4 号线处理我们所需的进口。

所有这些都是相当标准的，包括用于数字处理的 NumPy、`imutils`用于我们的便利函数，以及`cv2`用于我们的 OpenCV 绑定。

然后我们在**的第 6 行**定义我们的`SingleMotionDetector`类。该类接受一个可选参数`accumWeight`，它是用于我们的累计加权平均值的因子。

`accumWeight`越大，*越小*背景(`bg`)将在累加加权平均值时被考虑在内。

相反地，*越小* `accumWeight`越大，*越大*背景`bg`在计算平均值时会被考虑。

均匀地设置背景和前景的`accumWeight=0.5`权重*——我经常推荐这作为一个起点值(然后你可以根据你自己的实验来调整)。*

接下来，让我们定义`update`方法，它将接受一个输入帧并计算加权平均值:

```py
    def update(self, image):
        # if the background model is None, initialize it
        if self.bg is None:
            self.bg = image.copy().astype("float")
            return

        # update the background model by accumulating the weighted
        # average
        cv2.accumulateWeighted(image, self.bg, self.accumWeight)
```

在我们的`bg`帧是`None`(暗示`update`从未被调用过)的情况下，我们简单的存储`bg`帧(**第 15-18 行**)。

否则，我们计算输入`frame`、现有背景`bg`和我们相应的`accumWeight`因子之间的加权平均值。

给定我们的背景`bg`，我们现在可以通过`detect`方法应用运动检测:

```py
    def detect(self, image, tVal=25):
        # compute the absolute difference between the background model
        # and the image passed in, then threshold the delta image
        delta = cv2.absdiff(self.bg.astype("uint8"), image)
        thresh = cv2.threshold(delta, tVal, 255, cv2.THRESH_BINARY)[1]

        # perform a series of erosions and dilations to remove small
        # blobs
        thresh = cv2.erode(thresh, None, iterations=2)
        thresh = cv2.dilate(thresh, None, iterations=2)
```

`detect`方法需要一个参数和一个可选参数:

*   `image`:将应用运动检测的输入帧/图像。
*   `tVal`:用于标记特定像素是否为“运动”的阈值。

给定我们的输入`image`，我们计算`image`和`bg` ( **第 27 行**)之间的绝对差值。

任何具有差异`> tVal`的像素位置被设置为 *255* (白色；前景)，否则它们被设置为 *0* (黑色；背景)(**第 28 行**)。

执行一系列腐蚀和扩张以去除噪声和小的局部运动区域，否则这些区域会被认为是假阳性的(可能是由于光的反射或快速变化)。

下一步是应用轮廓检测来提取任何运动区域:

```py
        # find contours in the thresholded image and initialize the
        # minimum and maximum bounding box regions for motion
        cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL,
            cv2.CHAIN_APPROX_SIMPLE)
        cnts = imutils.grab_contours(cnts)
        (minX, minY) = (np.inf, np.inf)
        (maxX, maxY) = (-np.inf, -np.inf)
```

**第 37-39 行**在我们的`thresh`图像上执行轮廓检测。

然后，我们初始化两组簿记变量，以跟踪包含任何运动的位置(**行 40 和 41** )。这些变量将形成“边界框”，它将告诉我们运动发生的位置。

最后一步是填充这些变量(当然，前提是帧中存在运动):

```py
        # if no contours were found, return None
        if len(cnts) == 0:
            return None

        # otherwise, loop over the contours
        for c in cnts:
            # compute the bounding box of the contour and use it to
            # update the minimum and maximum bounding box regions
            (x, y, w, h) = cv2.boundingRect(c)
            (minX, minY) = (min(minX, x), min(minY, y))
            (maxX, maxY) = (max(maxX, x + w), max(maxY, y + h))

        # otherwise, return a tuple of the thresholded image along
        # with bounding box
        return (thresh, (minX, minY, maxX, maxY))
```

在第 43-45 行上，我们检查轮廓列表是否为空。

如果是这样的话，那么在帧中没有发现运动，我们可以安全地忽略它。

否则，运动*在帧中不存在*，所以我们需要开始在轮廓上循环(**线 48** )。

对于每个轮廓，我们计算边界框，然后更新我们的簿记变量(**第 47-53 行**)，找到最小和最大 *(x，y)*-所有运动发生的坐标。

最后，我们将边界框的位置返回给调用函数。

### 结合 OpenCV 和 Flask

[![](img/ad0387d809aca917be7c0b3612549cf0.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/opencv_stream_video_flask_browser_flask_and_opencv.png)

**Figure 3:** OpenCV and Flask (a Python micro web framework) make the perfect pair for web streaming and video surveillance projects involving the Raspberry Pi and similar hardware.

让我们继续将 OpenCV 和 Flask 结合起来，将视频流中的帧(在 Raspberry Pi 上运行)提供给 web 浏览器。

打开项目结构中的`webstreaming.py`文件，插入以下代码:

```py
# import the necessary packages
from pyimagesearch.motion_detection import SingleMotionDetector
from imutils.video import VideoStream
from flask import Response
from flask import Flask
from flask import render_template
import threading
import argparse
import datetime
import imutils
import time
import cv2
```

**第 2-12 行**处理我们所需的进口:

*   **第 2 行**导入了我们上面实现的`SingleMotionDetector`类。
*   `VideoStream`类( **Line 3** )将使我们能够访问我们的 Raspberry Pi 相机模块或 USB 网络摄像头。
*   **第 4-6 行**处理导入我们需要的 Flask 包——我们将使用这些包来渲染我们的`index.html`模板并提供给客户。
*   **第 7 行**导入了`threading`库，以确保我们可以支持并发性(即多个客户端、web 浏览器和标签同时存在)。

让我们继续执行一些初始化:


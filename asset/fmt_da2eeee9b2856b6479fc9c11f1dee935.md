
[![](img/3126c2c1989b4bf1078546601f664ea7.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/pi_ncs_objectdetection_vm_movidius_sdk_installed.jpg)

**Figure 8:** The Movidius SDK has been successfully installed on our Ubuntu 16.04 VM.

**虚拟机用户:** 现在安装已经完成，这是**拍摄另一个快照**的好时机，这样我们可以在将来需要时恢复。你可以按照上面同样的方法再拍一张快照（我把我的命名为*“SDK installed”*）。请记住，快照要求主机上有足够的磁盘空间。

#### 将 NCS 连接到 USB 端口并验证连通性

*此步骤应在您的台式机/笔记本电脑上执行。*

**非虚拟机用户:** 您可以跳过这一步，因为您可能不会遇到任何 USB 问题。相反，插入 NCS 并滚动到*“测试 SDK”*。

首先，将您的 NCS 连接到笔记本电脑或台式机上的物理 USB 端口。

***注:*** 鉴于我的 Mac 有雷电 3 / USB-C 端口，我最初插上了苹果的 USB-C 数字 AV 多端口适配器，它有一个 USB-A 和 HDMI 端口。这不管用。相反，我选择使用一个简单的适配器，而不是 USB 集线器。基本上，如果您正在使用 VM，您应该尝试消除对任何额外的必需驱动程序的需求。

然后，我们需要让虚拟机可以访问 U 盘。因为我们已经安装了**访客插件**和**扩展包**，所以我们可以从 VirtualBox 菜单中完成这项工作。在虚拟机菜单栏中，点击*“设备 > USB > Movidius Ltd. Movidius MA2X5X”*（或一个类似名称的设备）。*Movidius* 旁边可能已经有一个复选标记，表示它已连接到虚拟机。

在虚拟机中打开一个终端。您可以运行以下命令来验证操作系统是否知道 USB 设备：

```py
$ dmesg
```

您应该看到，通过读取最近的 3 或 4 条日志消息，可以识别出 Movidius，如下所示：

[![](img/e2d240e58540ca4f4547f1d343291d8c.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/pi_ncs_objectdetection_vm_usb_dmesg.jpg)

**Figure 9:** Running the `dmesg` command in a terminal allows us to see that the Movidius NCS is associated with the OS.

如果您看到了 Movidius 设备，那么是时候测试安装了。

#### 测试 SDK

*此步骤应在您的台式机/笔记本电脑上执行。*

既然已经安装了 SDK，您可以通过运行预构建的示例来测试安装：

```py
$ cd ~/workspace/ncsdk
$ make examples
```

这可能需要大约五分钟的时间来运行，您将会看到大量的输出（上面的块中没有显示）。

如果您在所有示例运行时没有看到错误消息，这是好消息。您会注意到 Makefile 已经执行了代码，从 Github 下载模型和权重，并从那里运行 `mvNCCompile`。我们将在下一节学习 `mvNCCompile`。我对 Movidius 团队在 Makefiles 中所做的努力印象深刻。

另一项检查（这与我们上周对 Pi 进行的检查相同）：

```py
$ cd ~/workspace/ncsdk/examples/apps
$ make all
$ cd hello_ncs_py
$ python hello_ncs.py
Hello NCS! Device opened normally.
Goodbye NCS! Device closed normally.
NCS device working.
```

该测试确保到 API 的链接和到 NCS 的连接正常工作。

如果你没有遇到太多麻烦就走到了这一步，那么恭喜你！

### 从您自己的 Caffe 模型生成 Movidius 图形文件

***弃用声明:*** 本文使用 Movidius SDK 和 APIv1/APIv2，API v1/API v2 现已被 Intel 的 OpenVINO 软件取代，用于使用 Movidius NCS。在[这篇 PyImageSearch 文章](https://pyimagesearch.com/2019/04/08/openvino-opencv-and-movidius-ncs-on-the-raspberry-pi/)中了解更多关于 OpenVINO 的信息。

*此步骤应在您的台式机/笔记本电脑上执行。*

借助英特尔的 SDK，生成图形文件变得非常容易。在某些情况下，您实际上可以使用 Pi 来计算图形。其他时候，你需要一台内存更大的机器来完成任务。

我想和你分享一个主要工具：`mvNCCompile`。

这个命令行工具同时支持 TensorFlow 和 Caffe。我希望 Keras 将来能得到英特尔的支持。

对于 Caffe，命令行参数采用以下格式（TensorFlow 用户应参考类似的[文档](https://movidius.github.io/ncsdk/tools/compile.html)）：

```py
$ mvNCCompile network.prototxt -w network.caffemodel \
	-s MaxNumberOfShaves -in InputNodeName -on OutputNodeName \
	-is InputWidth InputHeight -o OutputGraphFilename
```

让我们回顾一下论点：

*   `network.prototxt`：网络文件的路径/文件名
*   `-w network.caffemodel`：Caffe model 文件的路径/文件名
*   `-s MaxNumberOfShaves`：SHAVEs（1、2、4、8 或 12）用于网络层（我想默认是 12，但是文档不清楚）
*   `-in InputNodeName`：您可以选择指定一个特定的输入层（它将匹配 prototxt 文件中的名称）
*   `-on OutputNodeName`：默认情况下，网络通过输出张量进行处理，该选项允许用户选择网络中的替代端点
*   `-is InputWidth InputHeight`：输入形状非常重要，应该与您的网络设计相匹配
*   `-o OutputGraphFilename`：如果没有指定文件/路径，默认为当前工作目录中非常模糊的文件名`graph`

批量参数在哪里？

NCS 的批次大小始终为 1，颜色通道的数量假定为 3。

如果您以正确的格式向`mvNCCompile`提供命令行参数，并插入 NCS，那么您将很快拥有一个图形文件。

有一点需要注意（至少从我目前使用 Caffe 文件的经验来看）。`mvNCCompile`工具要求 prototxt 采用特定的格式。

**你可能需要修改你的 prototxt** 来让`mvNCCompile`工具工作。如果你有困难，[Movidius 论坛](https://ncsforum.movidius.com/)也许可以指导你。

今天，我们将使用经过 Caffe 培训的 MobileNet 单次检测器（SSD）。GitHub 用户 [chuanqui305](https://github.com/chuanqi305/MobileNet-SSD) 因在 MS-COCO 数据集上训练模型而获得积分。谢谢川 qui305！

我已经在 ***【下载】*** 部分提供了川奎 305 的文件。要编译图形，您应该执行以下命令：

```py
$ mvNCCompile models/MobileNetSSD_deploy.prototxt \
	-w models/MobileNetSSD_deploy.caffemodel \
	-s 12 -is 300 300 -o graphs/mobilenetgraph
mvNCCompile v02.00, Copyright @ Movidius Ltd 2016

/usr/local/bin/ncsdk/Controllers/FileIO.py:52: UserWarning: You are using a large type. Consider reducing your data sizes for best performance
  "Consider reducing your data sizes for best performance\033[0m")
```

你应该期待版权信息和可能的附加信息，或者像我上面遇到的警告。我毫不费力地忽略了警告。

### 使用英特尔 Movidius 神经计算棒进行物体检测

***弃用声明:*** 本文使用 Movidius SDK 和 APIv1/APIv2，API v1/API v2 现已被 Intel 的 OpenVINO 软件取代，用于使用 Movidius NCS。在[这篇 PyImageSearch 文章](https://pyimagesearch.com/2019/04/08/openvino-opencv-and-movidius-ncs-on-the-raspberry-pi/)中了解更多关于 OpenVINO 的信息。

可以在您的台式机/笔记本电脑或您的 Pi 上编写此代码，但是您应该在下一节中在您的 Pi 上运行它。

让我们写一个实时对象检测脚本。该脚本与我们在[上一篇文章](https://pyimagesearch.com/2017/10/16/raspberry-pi-deep-learning-object-detection-with-opencv/)中构建的非 NCS 版本非常接近。

你可以在这篇博文的 ***【下载】*** 部分找到今天的脚本和相关文件。如果您想继续学习，我建议您下载源代码和模型文件。

下载完文件后，打开`ncs_realtime_objectdetection.py`：

```py
# import the necessary packages
from mvnc import mvncapi as mvnc
from imutils.video import VideoStream
from imutils.video import FPS
import argparse
import numpy as np
import time
import cv2
```

我们在第 2-8 行**中导入我们的包，注意到`mvncapi`，它是 Movidius NCS Python API 包。**

从这里开始，我们将执行初始化：

```py
# initialize the list of class labels our network was trained to
# detect, then generate a set of bounding box colors for each class
CLASSES = ["background", "aeroplane", "bicycle", "bird",
	"boat", "bottle", "bus", "car", "cat", "chair", "cow",
	"diningtable", "dog", "horse", "motorbike", "person",
	"pottedplant", "sheep", "sofa", "train", "tvmonitor"]
COLORS = np.random.uniform(0, 255, size=(len(CLASSES), 3))

# frame dimensions should be sqaure
PREPROCESS_DIMS = (300, 300)
DISPLAY_DIMS = (900, 900)

# calculate the multiplier needed to scale the bounding boxes
DISP_MULTIPLIER = DISPLAY_DIMS[0] // PREPROCESS_DIMS[0]
```

我们的类标签和相关的随机颜色（每个类标签一种随机颜色）在第 12-16 行初始化。

我们的 MobileNet SSD 需要 300×300 的尺寸，但我们将以 900×900 显示视频流，以便更好地显示输出（**第 19 行和第 20 行**）。

因为我们正在改变图像的尺寸，我们需要计算标量值来缩放我们的对象检测框（**第 23 行**）。

从这里我们将定义一个`preprocess_image`函数：

```py
def preprocess_image(input_image):
	# preprocess the image
	preprocessed = cv2.resize(input_image, PREPROCESS_DIMS)
	preprocessed = preprocessed - 127.5
	preprocessed = preprocessed * 0.007843
	preprocessed = preprocessed.astype(np.float16)

	# return the image to the calling function
	return preprocessed
```

该预处理功能中的操作是特定于我们的 MobileNet SSD 模型的。我们调整大小，执行均值减法，缩放图像，并将其转换为`float16`格式（**第 27-30 行**）。

然后我们将`preprocessed`图像返回给调用函数（**第 33 行**）。

要了解更多关于深度学习的预处理，一定要参考我的书，*[用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)*。

从这里我们将定义一个`predict`函数：

```py
def predict(image, graph):
	# preprocess the image
	image = preprocess_image(image)

	# send the image to the NCS and run a forward pass to grab the
	# network predictions
	graph.LoadTensor(image, None)
	(output, _) = graph.GetResult()

	# grab the number of valid object predictions from the output,
	# then initialize the list of predictions
	num_valid_boxes = output[0]
	predictions = []
```

这个`predict`功能适用于 Movidius NC 的用户，它主要基于 [Movidius NC 应用程序 Zoo GitHub 示例](https://github.com/movidius/ncappzoo/tree/master/caffe/SSD_MobileNet)——我做了一些小的修改。

该函数需要一个`image`和一个`graph`对象（我们将在后面实例化）。

首先我们预处理图像（**第 37 行**）。

从那里，我们利用 NCS 向前通过神经网络，同时获取预测（**第 41 和 42 行**）。

然后我们提取有效对象预测的数量（`num_valid_boxes`）并初始化我们的`predictions`列表（**第 46 和 47 行**）。

从这里开始，让我们遍历有效的结果：

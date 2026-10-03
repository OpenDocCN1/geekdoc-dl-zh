
# 基于局部二值模式和 OpenCV 的人脸识别

> 原文：<https://pyimagesearch.com/2021/05/03/face-recognition-with-local-binary-patterns-lbps-and-opencv/>

在本教程中，您将学习如何使用本地二进制模式（LBPs）、OpenCV 和`cv2.face.LBPHFaceRecognizer_create`函数来执行人脸识别。

在我们之前的教程中，我们讨论了人脸识别的[基础，包括：](https://pyimagesearch.com/2021/05/01/what-is-face-recognition/)

- 人脸检测和人脸识别的区别
- 人脸识别算法如何工作
- 经典人脸识别方法和基于深度学习的人脸识别器的区别

今天我们将首次尝试通过局部二进制模式算法实现人脸识别。本教程结束时，你将能够实现你的第一个人脸识别系统。

**要了解如何使用 LBPs 和 OpenCV 进行人脸识别，** ***继续阅读。***

## 采用局部二值模式（LBPs）和 OpenCV 的人脸识别

在本教程的第一部分，我们将讨论人脸识别算法的 LBPs，包括它是如何工作的。

然后，我们将配置我们的开发环境，并检查我们的项目目录结构。

然后，我将向您展示如何使用 OpenCV 实现 LBPs 进行人脸识别。

### 局部二进制模式（LBPs）用于人脸识别算法

我们今天在这里讨论的人脸识别算法首先是由 Ahonen 等人在他们 2004 年的出版物上提出的，[*用本地二进制模式进行人脸识别*](https://link.springer.com/chapter/10.1007/978-3-540-24670-1_36)。

在这一节中，我们将对算法进行概述。正如你将看到的，这其实很简单。

给定数据集中的人脸，算法的第一步是将人脸分成 *7×7* 个大小相等的单元：

然后，对于这些细胞中的每一个，我们计算一个[局部二进制模式](https://pyimagesearch.com/2015/12/07/local-binary-patterns-with-python-opencv/)直方图。

根据定义，直方图丢弃了关于模式如何彼此相邻的所有空间信息。然而，通过计算每个细胞的直方图，我们实际上能够对空间信息的级别进行编码，例如眼睛、鼻子、嘴等。否则我们就不会有。

这种空间编码还允许我们对来自每个单元*的结果直方图进行不同的加权*，从而为面部的更多区别特征提供更强的辨别能力：

在这里，我们可以看到原始人脸图像被分成 *7×7* 个细胞（*左*）。然后，在右边的*，我们可以看到每个单元格的加权方案：*

- 白色细胞（如眼睛）的 LBP 直方图的权重是其他细胞的 4 倍。这仅仅意味着我们从白细胞区域提取 LBP 直方图，并将它们乘以 4（考虑直方图的任何缩放/归一化）。
- 浅灰色细胞（嘴和耳朵）多贡献 2 倍。
- 深灰色细胞（内颊和前额）仅贡献 1 倍。
- 最后，黑色细胞，如鼻子和外颊，完全被忽略，并被加权为 0x。

这些加权值是 Ahonen 等人通过在他们的训练、验证和测试数据分割之上运行超参数调整算法而实验发现的。

最后，加权的 *7×7* LBP 直方图连接在一起形成最终的特征向量。

使用![\chi^{2}](img/dea0bac5ece00bdd51051fcc94abb71f.png "\chi^{2}")完成面部识别

distance and a nearest neighbor classifier：

- 一张脸被呈现给系统
- LBP 以与训练数据相同的方式被提取、加权和连接
- 用![\chi^{2}](img/dea0bac5ece00bdd51051fcc94abb71f.png "\chi^{2}")距离进行 k-NN（用 *k=1*）在训练数据中寻找最近的人脸。
- 与脸部关联的人的名字以最小的![\chi^{2}](img/dea0bac5ece00bdd51051fcc94abb71f.png "\chi^{2}")距离被选为最终分类

如你所见，LBPs 人脸识别算法非常简单！提取局部二进制模式并不是一项具有挑战性的任务——扩展提取方法来计算 *7×7 = 49* 个单元的直方图是足够简单的。

**在我们结束这一部分之前，重要的是要注意，LBPs 人脸识别算法还有一个额外的好处，即当新的人脸被引入到数据集中时，它可以更新。**

其他流行的算法，如特征脸，要求所有要识别的人脸在训练时出现。这意味着如果一个新的人脸被添加到数据集中，整个特征脸分类器必须被重新训练，这在计算上是相当密集的。

相反，LBPs for face recognition 算法可以简单地插入新的人脸样本，而根本不需要重新训练——这在处理人脸数据集时是一个明显的优势，因为在人脸数据集上，人们经常被添加或删除。

### 配置您的开发环境

要了解如何使用本地二进制模式进行人脸识别，您需要在计算机上安装 OpenCV：

幸运的是，OpenCV 可以通过 pip 安装：

```py
$ pip install opencv-contrib-python
$ pip install scikit-image
```

**如果你需要帮助为 OpenCV 配置开发环境，我*强烈推荐*阅读我的** [***pip 安装 OpenCV* 指南**](https://pyimagesearch.com/2018/09/19/pip-install-opencv/)——它将在几分钟内让你启动并运行。

### 在配置开发环境时遇到了问题？

说了这么多，你是：

- 时间紧迫？
- 了解你雇主的行政锁定系统？
- 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
- **准备好在您的 Windows、macOS 或 Linux 系统上运行代码*****？***

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是** ***预先配置的*** **，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

### 加州理工学院人脸数据集

加州理工学院人脸挑战赛是人脸识别算法的基准数据集。总的来说，该数据集由大约 27 个不同的人的 450 幅图像组成。每个对象都是在各种照明条件、背景场景和面部表情下拍摄的，如图 4 中的**所示。**

本教程的总体目标是应用 Eigenfaces 人脸识别算法来识别加州理工学院人脸数据集中的每个主题。

***注意：我已经在与本教程相关的“下载”中包含了加州理工学院人脸数据集的一个稍微修改的版本。*** *稍加修改的版本包括一个更容易解析的目录结构，每个主题都有假名，这使得更容易评估我们的人脸识别系统的准确性。同样，您* ***不需要*** *从加州理工学院的服务器上下载加州理工学院人脸数据集——只需使用与本指南相关的“下载”即可*

### 项目结构

在我们可以用本地二进制模式实现人脸识别之前，让我们先回顾一下我们的项目目录结构。

首先访问本教程的 ***“下载”*** 部分，以检索源代码、预训练的人脸检测器和示例加州理工学院人脸数据集：

```py
$ tree --dirsfirst --filelimit 20
.
├── caltech_faces [26 entries exceeds filelimit, not opening dir]
├── face_detector
│   ├── deploy.prototxt
│   └── res10_300x300_ssd_iter_140000.caffemodel
├── pyimagesearch
│   ├── __init__.py
│   └── faces.py
└── lbp_face_reco.py

4 directories, 7 files
```

`face_detector`目录包含我们的[基于 OpenCV 深度学习的人脸检测器](https://pyimagesearch.com/2018/02/26/face-detection-with-opencv-and-deep-learning/)。该检测器既快速又准确，能够在没有 GPU 的情况下实时运行。

我们将对`caltech_faces`数据集中的每张图像应用人脸检测器模型。该目录中有一个子目录，包含我们想要识别的每个人的图像：

```py
$ ls -l caltech_faces/
abraham
alberta
allen
carmen
conrad
cynthia
darrell
flyod
frank
glen
gloria
jacques
judy
julie
kathleen
kenneth
lewis
mae
phil
raymond
rick
ronald
sherry
tiffany
willie
winston

$ ls -l caltech_faces/abraham/*.jpg
caltech_faces/abraham/image_0022.jpg
caltech_faces/abraham/image_0023.jpg
caltech_faces/abraham/image_0024.jpg
...
caltech_faces/abraham/image_0041.jpg
```

如你所见，我们为每个想要识别的人准备了多张图片。这些图像将作为我们的训练数据，以便我们的 LBP 人脸识别器可以了解每个人的长相。

从那里，我们今天要回顾两个 Python 脚本。

第一个是`faces.py`，位于`pyimagesearch`模块中。该文件包含两个函数：

1. 将我们的人脸检测器应用于给定的图像，返回人脸的边界框坐标
2. `load_face_dataset`：循环浏览`caltech_faces`中的所有图像，并对每个图像应用`detect_faces`功能

最后，`lbp_face_reco.py`将所有的片段粘在一起，形成我们最终的局部二值模式人脸识别实现。

### 创建我们的人脸检测器

正如我们在[人脸识别简介指南](https://pyimagesearch.com/2021/05/01/what-is-face-recognition/)中了解到的，在执行人脸识别之前，我们需要：

1. 检测图像/视频流中人脸的存在
2. 提取感兴趣区域（ROI），即人脸本身

一旦我们有了面部 ROI，我们就可以应用我们的面部识别算法来从个人的面部学习辨别模式。一旦训练完成，我们实际上就可以在图像和视频中识别人了。

让我们学习如何应用 OpenCV 人脸检测器来检测图像中的人脸。打开`pyimagesearch`模块中的`faces.py`文件，让我们开始工作：

```py
# import the necessary packages
from imutils import paths
import numpy as np
import cv2
import os
```

我们从第 2-5 行的**开始，开始我们需要的 Python 包。我们将需要`imutils`的`paths`子模块来获取驻留在磁盘上的所有加州理工学院人脸图像的路径。`cv2`导入提供了我们的 OpenCV 绑定。**

现在让我们定义`detect_faces`函数：

```py
def detect_faces(net, image, minConfidence=0.5):
	# grab the dimensions of the image and then construct a blob
	# from it
	(h, w) = image.shape[:2]
	blob = cv2.dnn.blobFromImage(image, 1.0, (300, 300),
		(104.0, 177.0, 123.0))
```

该方法接受三个参数：

1. `net`：我们用于人脸检测的深度神经网络
2. `image`：我们要对其应用人脸检测的图像
3. `minConfidence`：正面人脸检测的最小置信度——概率小于该值的检测将作为假阳性结果丢弃

从那里，我们获取输入`image`的空间维度，并构建一个`blob`，以便它可以通过我们的深度神经网络传递。

随着`blob`的创建，我们将其设置为面部检测器的输入并执行推断：

```py
	# pass the blob through the network to obtain the face detections,
	# then initialize a list to store the predicted bounding boxes
	net.setInput(blob)
	detections = net.forward()
	boxes = []
```

我们还初始化了一个列表`boxes`来存储应用人脸检测后的边界框坐标。

说到这里，现在让我们循环我们的`detections`并填充`boxes`列表：

```py
	# loop over the detections
	for i in range(0, detections.shape[2]):
		# extract the confidence (i.e., probability) associated with
		# the detection
		confidence = detections[0, 0, i, 2]

		# filter out weak detections by ensuring the confidence is
		# greater than the minimum confidence
		if confidence > minConfidence:
			# compute the (x, y)-coordinates of the bounding box for
			# the object
			box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
			(startX, startY, endX, endY) = box.astype("int")

			# update our bounding box results list
			boxes.append((startX, startY, endX, endY))

	# return the face detection bounding boxes
	return boxes
```

**21 线**循环所有`detections`，而**24 线**提取当前检测的`confidence`。

**第 28 行**通过丢弃任何具有小于`minConfidence`的`confidence`的面部检测来过滤弱/假阳性检测。

从那里，我们提取人脸检测的边界框坐标，缩放它们，并更新我们的边界`boxes`列表（**第 31-35 行**）。

最终的边界框返回到第 38 行**的调用函数。**

***注：*** *如果需要更详细的复习 OpenCV 的深度学习人脸检测器，一定要参考我的关于* [*用 OpenCV 进行人脸检测和深度学习*](https://pyimagesearch.com/2018/02/26/face-detection-with-opencv-and-deep-learning/) *的指南。那篇文章更详细地介绍了人脸检测器的工作原理，会让你对它有更深的理解。*

### 加载加州理工学院人脸数据集

实现了人脸检测辅助函数之后，我们可以开始实现第二个辅助实用程序`load_face_dataset`。

该职能部门负责：

1. 遍历加州理工学院人脸数据集中的所有图像
2. 计算每个人的示例图像数量
3. 对于训练数据，排除任何少于 *N* 张面孔的个体（否则我们会遇到类别不平衡的问题）
4. 应用我们的`detect_faces`函数
5. 提取每个单独的人脸 ROI
6. 将面部 ROI 和类别标签（即人名）返回给调用函数

让我们现在就开始实现`load_face_dataset`。再次打开`pyimagesearch`模块中的`faces.py`文件，并在文件底部添加以下代码：

```py
def load_face_dataset(inputPath, net, minConfidence=0.5,
	minSamples=15):
	# grab the paths to all images in our input directory, extract
	# the name of the person (i.e., class label) from the directory
	# structure, and count the number of example images we have per
	# face
	imagePaths = list(paths.list_images(inputPath))
	names = [p.split(os.path.sep)[-2] for p in imagePaths]
	(names, counts) = np.unique(names, return_counts=True)
	names = names.tolist()
```

我们的`load_face_dataset`函数接受四个参数：

1. `inputPath`：我们想要在其上训练 LBP 人脸识别器的输入数据集的人脸（在这种情况下，是`caltech_faces`目录）
2. `net`：我们的 OpenCV 深度学习人脸检测器网络
3. `minConfidence`：用于过滤弱/假阳性检测的人脸检测的最小概率/置信度
4. `minSamples`：每个人所需的最少图像数量

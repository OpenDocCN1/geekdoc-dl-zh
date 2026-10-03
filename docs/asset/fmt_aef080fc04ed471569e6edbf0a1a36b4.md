
**注：** 要了解更多 OpenCV 绘图函数，一定要花点时间上我的 [OpenCV 教程](https://pyimagesearch.com/2018/07/19/opencv-tutorial-a-guide-to-learn-opencv/)。

最后，**行 49** 将我们像素化的脸`image`返回给调用者。

### 用 OpenCV 实现图像中的人脸模糊

现在我们已经实现了两种面部模糊方法，让我们学习如何使用 OpenCV 和 Python 将它们应用于模糊图像中的面部。

打开项目结构中的`blur_face.py`文件，并插入以下代码：

```py
# import the necessary packages
from pyimagesearch.face_blurring import anonymize_face_pixelate
from pyimagesearch.face_blurring import anonymize_face_simple
import numpy as np
import argparse
import cv2
import os

# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
	help="path to input image")
ap.add_argument("-f", "--face", required=True,
	help="path to face detector model directory")
ap.add_argument("-m", "--method", type=str, default="simple",
	choices=["simple", "pixelated"],
	help="face blurring/anonymizing method")
ap.add_argument("-b", "--blocks", type=int, default=20,
	help="# of blocks for the pixelated blurring method")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
args = vars(ap.parse_args())
```

我们最值得注意的导入是前面两个部分的面部像素化和面部模糊功能（**第 2 行和第 3 行**）。

我们的脚本接受五个[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)，其中前两个是必需的：

- `--image`：包含人脸的输入图像的路径
- `--face`：人脸检测器型号目录的路径
- `--method`：使用此标志可以选择`simple`模糊或`pixelated`方法。默认方法是简单方法
- `--blocks`：对于像素化人脸匿名，您必须提供想要使用的块数，或者您可以保留默认的`20`
- `--confidence`：过滤弱脸检测的最小概率默认设置为 50%

给定我们的命令行参数，我们现在准备执行面部检测：

```py
# load our serialized face detector model from disk
print("[INFO] loading face detector model...")
prototxtPath = os.path.sep.join([args["face"], "deploy.prototxt"])
weightsPath = os.path.sep.join([args["face"],
	"res10_300x300_ssd_iter_140000.caffemodel"])
net = cv2.dnn.readNet(prototxtPath, weightsPath)

# load the input image from disk, clone it, and grab the image spatial
# dimensions
image = cv2.imread(args["image"])
orig = image.copy()
(h, w) = image.shape[:2]

# construct a blob from the image
blob = cv2.dnn.blobFromImage(image, 1.0, (300, 300),
	(104.0, 177.0, 123.0))

# pass the blob through the network and obtain the face detections
print("[INFO] computing face detections...")
net.setInput(blob)
detections = net.forward()
```

首先，我们加载基于 Caffe 的人脸检测器模型（**第 26-29 行**）。

然后，我们加载并预处理我们的输入`--image`，为推理生成一个`blob`（**第 33-39 行**）。阅读我的 *[OpenCV 的 blobFromImage 如何工作](https://pyimagesearch.com/2017/11/06/deep-learning-opencvs-blobfromimage-works/)* 教程，了解**第 38 行和第 39 行**函数调用背后的“为什么”和“如何”。

深度学习人脸检测推理（**步骤#1**）发生在**第 43 和 44 行**。

接下来，我们将开始遍历`detections`：

```py
# loop over the detections
for i in range(0, detections.shape[2]):
	# extract the confidence (i.e., probability) associated with the
	# detection
	confidence = detections[0, 0, i, 2]

	# filter out weak detections by ensuring the confidence is greater
	# than the minimum confidence
	if confidence > args["confidence"]:
		# compute the (x, y)-coordinates of the bounding box for the
		# object
		box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
		(startX, startY, endX, endY) = box.astype("int")

		# extract the face ROI
		face = image[startY:endY, startX:endX]
```

这里，我们循环检测并检查置信度，确保它满足最小阈值（**第 47-54 行**）。

假设如此，我们然后通过**行 57-61** 提取脸部 ROI（**步骤#2**）。

然后我们将匿名化这张脸（**步骤#3**）：

```py
		# check to see if we are applying the "simple" face blurring
		# method
		if args["method"] == "simple":
			face = anonymize_face_simple(face, factor=3.0)

		# otherwise, we must be applying the "pixelated" face
		# anonymization method
		else:
			face = anonymize_face_pixelate(face,
				blocks=args["blocks"])

		# store the blurred face in the output image
		image[startY:endY, startX:endX] = face
```

根据`--method`，我们将执行简单的模糊或像素化来匿名化`face`（**第 65-72 行**）。

**第 4 步**需要用我们匿名的`face` ROI（**第 75 行**）覆盖`image`中的原始人脸 ROI。

**然后对输入`--image`中的所有人脸重复步骤#2-#4**，直到我们准备好显示结果：

```py
# display the original image and the output image with the blurred
# face(s) side by side
output = np.hstack([orig, image])
cv2.imshow("Output", output)
cv2.waitKey(0)
```

作为总结，原始图像和修改后的图像并排显示，直到按下一个键（**行 79-81**）。

### 图像中的面部模糊和匿名结果

让我们现在把我们的面部模糊和匿名化的方法工作。

继续使用本教程的 ***“下载”*** 部分下载源代码、示例图像和预训练的 OpenCV 人脸检测器。

从那里，打开一个终端，并执行以下命令：

```py
$ python blur_face.py --image examples/adrian.jpg --face face_detector
[INFO] loading face detector model...
[INFO] computing face detections...
```

![](img/949aeabed876259ccc0610dd8ee46a04.png)

**Figure 9：** *左：* 我的照片。 *右：* 我的脸已使用 OpenCV 和 Python 通过高斯方法模糊。

在左边的*，*你可以看到原始的输入图像（即我），而右边的*显示我的脸已经用**高斯模糊方法**模糊了——如果没有看到原始图像，你不会知道那是我（我猜除了纹身）。*

让我们尝试另一个图像，这一次应用**像素化模糊技术**：

```py
$ python blur_face.py --image examples/tom_king.jpg --face face_detector --method pixelated
[INFO] loading face detector model...
[INFO] computing face detections...
```

![](img/987d35d3e70a031078a85d3d5c87c2e0.png)

**Figure 10：** Tom King 的脸已使用 OpenCV 和 Python 进行像素化；您可以调整块设置，直到您对匿名级别感到满意。 （[图片来源](https://en.wikipedia.org/wiki/Tom_King_(writer))）

在左边的*，*我们有汤姆·金的原始输入图像，他是我最喜欢的漫画作家之一。

然后，在右边的*，我们有像素化模糊方法的输出——没有看到原始图像，你将不知道图像中是谁的脸。*

### 用 OpenCV 实现实时视频中的人脸模糊

我们之前的例子只处理了图像中人脸的模糊和匿名化— **但是如果我们想将人脸模糊和匿名化应用到实时视频流中呢？**

这可能吗？

当然是了！

打开项目结构中的`blur_face_video.py`文件，让我们学习如何使用 OpenCV 在实时视频中模糊人脸：

```py
# import the necessary packages
from pyimagesearch.face_blurring import anonymize_face_pixelate
from pyimagesearch.face_blurring import anonymize_face_simple
from imutils.video import VideoStream
import numpy as np
import argparse
import imutils
import time
import cv2
import os

# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-f", "--face", required=True,
	help="path to face detector model directory")
ap.add_argument("-m", "--method", type=str, default="simple",
	choices=["simple", "pixelated"],
	help="face blurring/anonymizing method")
ap.add_argument("-b", "--blocks", type=int, default=20,
	help="# of blocks for the pixelated blurring method")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
args = vars(ap.parse_args())
```

我们从 2-10 号线的**进口开始。对于视频中的人脸识别，我们将使用[我的 imutils 包](https://github.com/jrosebr1/imutils)（**Line 4**）中的`VideoStream` API。**

我们的[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)与之前的相同（**第 13-23 行**）。

然后，我们将加载我们的面部检测器并初始化我们的视频流：

```py
# load our serialized face detector model from disk
print("[INFO] loading face detector model...")
prototxtPath = os.path.sep.join([args["face"], "deploy.prototxt"])
weightsPath = os.path.sep.join([args["face"],
	"res10_300x300_ssd_iter_140000.caffemodel"])
net = cv2.dnn.readNet(prototxtPath, weightsPath)

# initialize the video stream and allow the camera sensor to warm up
print("[INFO] starting video stream...")
vs = VideoStream(src=0).start()
time.sleep(2.0)
```

我们的视频流访问我们计算机的网络摄像头（**Line 34**）。

然后，我们将继续循环流中的帧，并执行**步骤#1** —面部检测：

```py
# loop over the frames from the video stream
while True:
	# grab the frame from the threaded video stream and resize it
	# to have a maximum width of 400 pixels
	frame = vs.read()
	frame = imutils.resize(frame, width=400)

	# grab the dimensions of the frame and then construct a blob
	# from it
	(h, w) = frame.shape[:2]
	blob = cv2.dnn.blobFromImage(frame, 1.0, (300, 300),
		(104.0, 177.0, 123.0))

	# pass the blob through the network and obtain the face detections
	net.setInput(blob)
	detections = net.forward()
```

一旦检测到人脸，我们将确保它们满足最低置信度阈值：

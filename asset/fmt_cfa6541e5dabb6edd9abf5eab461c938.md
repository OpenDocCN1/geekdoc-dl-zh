
# 基于 OpenCV 的年龄检测：从静态图像到实时视频流

## 引言

在本文中，我们将深入探讨如何使用 OpenCV 和深度学习进行年龄检测。我们将从静态图像开始，然后扩展到实时视频流。整个过程将涉及人脸检测、年龄分类以及结果的可视化。

## 静态图像中的年龄检测

### 代码实现

首先，让我们来看一下静态图像年龄检测的核心代码。以下代码片段展示了如何在检测到的人脸上执行年龄预测：

```py
# loop over the detections
for i in range(0, detections.shape[2]):
	# extract the confidence (i.e., probability) associated with the
	# prediction
	confidence = detections[0, 0, i, 2]

	# filter out weak detections by ensuring the confidence is
	# greater than the minimum confidence
	if confidence > args["confidence"]:
		# compute the (x, y)-coordinates of the bounding box for the
		# object
		box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
		(startX, startY, endX, endY) = box.astype("int")

		# extract the ROI of the face and then construct a blob from
		# *only* the face ROI
		face = image[startY:endY, startX:endX]
		faceBlob = cv2.dnn.blobFromImage(face, 1.0, (227, 227),
			(78.4263377603, 87.7689143744, 114.895847746),
			swapRB=False)
```

当我们在`detections`上循环时，我们过滤掉弱的`confidence`面（**线 51-55**）。

对于满足最低置信度标准的人脸，我们提取 ROI 坐标（**第 58-63 行**）。在这一点上，我们从图像中截取了一小部分，只包含一张脸。我们继续通过**行 64-66** 从这个 ROI（即`faceBlob`）创建一个斑点。

现在我们将**执行年龄检测**：

```py
		# make predictions on the age and find the age bucket with
		# the largest corresponding probability
		ageNet.setInput(faceBlob)
		preds = ageNet.forward()
		i = preds[0].argmax()
		age = AGE_BUCKETS[i]
		ageConfidence = preds[0][i]

		# display the predicted age to our terminal
		text = "{}: {:.2f}%".format(age, ageConfidence * 100)
		print("[INFO] {}".format(text))

		# draw the bounding box of the face along with the associated
		# predicted age
		y = startY - 10 if startY - 10 > 10 else startY + 10
		cv2.rectangle(image, (startX, startY), (endX, endY),
			(0, 0, 255), 2)
		cv2.putText(image, text, (startX, y),
			cv2.FONT_HERSHEY_SIMPLEX, 0.45, (0, 0, 255), 2)

# display the output image
cv2.imshow("Image", image)
cv2.waitKey(0)
```

使用我们的面部斑点，我们进行年龄预测（**第 70-74 行**），产生`age`桶和`ageConfidence`。我们使用这些数据点以及面部 ROI 的坐标来注释原始输入`--image`（**行 77-86**）并显示结果（**行 89 和 90**）。

在下一部分，我们将分析我们的结果。

### OpenCV 年龄检测结果

让我们将 OpenCV 年龄检测器投入使用。

首先使用本教程的 **“下载”** 部分下载源代码、预训练的年龄检测器模型和示例图像。

从那里，打开一个终端，并执行以下命令：

```py
$ python detect_age.py --image images/adrian.png --face face_detector --age age_detector
[INFO] loading face detector model...
[INFO] loading age detector model...
[INFO] computing face detections...
[INFO] (25-32): 57.51%
```

![](img/850bbca41f708d58484f51a3b82017c7.png)

**Figure 5:** Age detection with OpenCV has correctly identified me in this photo of me when I was 30 years old.

在这里，你可以看到我们的 OpenCV 年龄检测器以 57.51% 的置信度预测我的年龄为 25-32 岁——事实上，年龄检测器是*正确的*（拍摄那张照片时我 30 岁）。

让我们再举一个例子，这个著名的演员之一，尼尔·帕特里克·哈里斯小时候：

```py
$ python detect_age.py --image images/neil_patrick_harris.png --face face_detector --age age_detector
[INFO] loading face detector model...
[INFO] loading age detector model...
[INFO] computing face detections...
[INFO] (8-12): 85.72%
```

![](img/f0facf96081ce363cfbf87726b919522.png)

**Figure 6:** Age prediction with OpenCV results in a high confidence that Neil Patrick Harris was 8-12 years old when this photo was taken.

我们的年龄预测又一次正确了——这张照片拍摄时，尼尔·帕特里克·哈里斯看起来肯定在 8-12 岁年龄段。

让我们尝试另一个图像；这张照片是我最喜欢的演员之一，臭名昭著的塞缪尔·L·杰克逊：

```py
$ python detect_age.py --image images/samuel_l_jackson.png --face face_detector --age age_detector
[INFO] loading face detector model...
[INFO] loading age detector model...
[INFO] computing face detections...
[INFO] (48-53): 69.38%
```

![](img/6f988736f7000df499d3eb1cc7a26e1a.png)

**Figure 7:** Deep learning age prediction with OpenCV isn’t always accurate, as is evident in this photo of Samuel L. Jackson. Age prediction is subjective for humans just as it is for software.

在这里，我们的 OpenCV 年龄检测器*不正确*——塞缪尔·L·杰克逊大约 71 岁，这使得我们的年龄预测相差大约 18 岁。

也就是说，看看这张照片——杰克逊先生看起来真的有 71 岁吗？

我猜是 50 年代末到 60 年代初。至少在我看来，他肯定不像一个 70 出头的人。

但这恰恰证明了我在这篇文章前面的观点：

视觉年龄预测的过程很困难，当计算机或人试图猜测某人的年龄时，我会认为这是主观的。

为了评估一个年龄探测器，你不能依赖这个人的实际年龄。相反，你需要测量*预测的*年龄和*感知的*年龄之间的准确度。

## 为实时视频流实施 OpenCV 年龄检测器

此时，我们可以在静态图像中执行年龄检测，但实时视频流呢？

我们也能做到吗？

你打赌我们能。我们的视频脚本与我们的图像脚本非常接近。不同的是，我们需要建立一个视频流，并在循环中对每一帧进行年龄检测。这篇综述将集中在视频特性上，所以请务必根据需要参考上面的演练。

要看视频中如何进行年龄识别，先来看看`detect_age_video.py`。

```py
# import the necessary packages
from imutils.video import VideoStream
import numpy as np
import argparse
import imutils
import time
import cv2
import os
```

我们有三个新的导入：（1）`VideoStream`、（2）`imutils`和（3）`time`。每一个导入都允许我们为我们的视频流设置和使用网络摄像头。

我决定定义一个方便的函数来接受一个`frame`，定位人脸，预测年龄。通过将检测和预测逻辑放在这里，我们的帧处理循环将变得不那么臃肿（您也可以将此功能卸载到一个单独的文件中）。现在让我们深入了解一下这个实用程序：

```py
def detect_and_predict_age(frame, faceNet, ageNet, minConf=0.5):
	# define the list of age buckets our age detector will predict
	AGE_BUCKETS = ["(0-2)", "(4-6)", "(8-12)", "(15-20)", "(25-32)",
		"(38-43)", "(48-53)", "(60-100)"]

	# initialize our results list
	results = []

	# grab the dimensions of the frame and then construct a blob
	# from it
	(h, w) = frame.shape[:2]
	blob = cv2.dnn.blobFromImage(frame, 1.0, (300, 300),
		(104.0, 177.0, 123.0))

	# pass the blob through the network and obtain the face detections
	faceNet.setInput(blob)
	detections = faceNet.forward()
```

我们的`detect_and_predict_age`助手函数接受以下参数：

*   来自网络摄像头视频流的单帧图像

*   `faceNet`：初始化的深度学习人脸检测器

*   `ageNet`：我们初始化的深度学习年龄分类器

*   `minConf`：过滤弱脸检测的置信度阈值

这些参数与我们的单一图像年龄检测器脚本的命令行参数相似。

再次，我们的`AGE_BUCKETS`被定义（**第 12 行和第 13 行**）。

然后我们初始化一个空列表来保存人脸定位和年龄检测的`results`。

**20-26 行**处理**进行人脸检测**。

接下来，我们将处理每个`detections`：

```py
	# loop over the detections
	for i in range(0, detections.shape[2]):
		# extract the confidence (i.e., probability) associated with
		# the prediction
		confidence = detections[0, 0, i, 2]

		# filter out weak detections by ensuring the confidence is
		# greater than the minimum confidence
		if confidence > minConf:
			# compute the (x, y)-coordinates of the bounding box for
			# the object
			box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
			(startX, startY, endX, endY) = box.astype("int")

			# extract the ROI of the face
			face = frame[startY:endY, startX:endX]

			# ensure the face ROI is sufficiently large
			if face.shape[0] < 20 or face.shape[1] < 20:
				continue
```

你应该认识到**第 29-43 行**——它们在`detections`上循环，确保高`confidence`，并提取一个`face` ROI。

**第 46 行和第 47 行**是新的——它们确保人脸 ROI 在我们的流中足够大，原因有二：

*   首先，我们要过滤掉帧中的假阳性人脸检测。

*   第二，年龄分类结果对于远离相机的面部（即，可察觉的小）将是不准确的。

为了完成我们的助手工具，我们将**执行年龄识别**并返回我们的结果：

```py
			# construct a blob from *just* the face ROI
			faceBlob = cv2.dnn.blobFromImage(face, 1.0, (227, 227),
				(78.4263377603, 87.7689143744, 114.895847746),
				swapRB=False)

			# make predictions on the age and find the age bucket with
			# the largest corresponding probability
			ageNet.setInput(faceBlob)
			preds = ageNet.forward()
			i = preds[0].argmax()
			age = AGE_BUCKETS[i]
			ageConfidence = preds[0][i]

			# construct a dictionary consisting of both the face
			# bounding box location along with the age prediction,
			# then update our results list
			d = {
				"loc": (startX, startY, endX, endY),
				"age": (age, ageConfidence)
			}
			results.append(d)

	# return our results to the calling function
	return results
```

这里我们预测人脸年龄，提取`age`桶和`ageConfidence`（**第 56-60 行**）。

**第 65-68 行**在字典中安排人脸定位和预测年龄。检测处理循环的最后一步是将字典添加到`results`列表中（**第 69 行**）。

一旦所有的`detections`都被处理并且任何的`results`都准备好了，我们就把结果`return`给调用者。

定义了我们的助手函数后，现在我们可以继续处理视频流了。但是首先，我们需要定义命令行参数：

```py
# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-f", "--face", required=True,
	help="path to face detector model directory")
ap.add_argument("-a", "--age", required=True,
	help="path to age detector model directory")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
args = vars(ap.parse_args())
```

我们的脚本需要三个[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

*   `--face`：我们预训练的人脸检测器模型目录的路径

*   `--age`：我们预先培训的年龄检测器型号目录

*   `--confidence`：过滤弱检测的最小概率阈值

从这里，我们将加载我们的模型并初始化我们的视频流。

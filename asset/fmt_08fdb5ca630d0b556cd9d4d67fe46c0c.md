
首先，我们将在第 2-7 行中导入我们需要的包。值得注意的是，我们正在导入`NumPy`和`OpenCV`。大多数 Python 安装都附带了其他东西。

```py
# import the necessary packages
import numpy as np
import argparse
import random
import time
import cv2
import os
```

从那里，我们将解析我们的[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

```py
# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", required=True,
	help="path to input image")
ap.add_argument("-m", "--mask-rcnn", required=True,
	help="base path to mask-rcnn directory")
ap.add_argument("-v", "--visualize", type=int, default=0,
	help="whether or not we are going to visualize each instance")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
ap.add_argument("-t", "--threshold", type=float, default=0.3,
	help="minimum threshold for pixel-wise mask segmentation")
args = vars(ap.parse_args())
```

我们的脚本要求命令行参数标志和参数在运行时在我们的终端中传递。我们的参数在第 10-21 行被解析，其中下面的前两个是必需的，其余的是可选的：

* `--image`：我们输入图像的路径。
* `--mask-rnn`：屏蔽 R-CNN 文件的基路径。
* `--visualize`（可选）：正值表示我们希望在屏幕上直观地看到我们是如何提取被屏蔽的区域的。无论哪种方式，我们都将在屏幕上显示最终输出。
* `--confidence`（可选）：您可以覆盖`0.5`的概率值，用于过滤弱检测。
* `--threshold`（可选）：我们将为图像中的每个物体创建一个二元遮罩，这个阈值将帮助我们过滤掉弱遮罩预测。我发现缺省值`0.3`工作得很好。

现在我们的命令行参数存储在`args`字典中，让我们加载标签和颜色：

```py
# load the COCO class labels our Mask R-CNN was trained on
labelsPath = os.path.sep.join([args["mask_rcnn"],
	"object_detection_classes_coco.txt"])
LABELS = open(labelsPath).read().strip().split("\n")

# load the set of colors that will be used when visualizing a given
# instance segmentation
colorsPath = os.path.sep.join([args["mask_rcnn"], "colors.txt"])
COLORS = open(colorsPath).read().strip().split("\n")
COLORS = [np.array(c.split(",")).astype("int") for c in COLORS]
COLORS = np.array(COLORS, dtype="uint8")
```

**第 24-26 行**加载 COCO 对象类`LABELS`。今天的面具 R-CNN 能够识别 90 类，包括人，车辆，标志，动物，日常用品，运动装备，厨房用品，食物，等等！我鼓励您查看`object_detection_classes_coco.txt`来了解可用的课程。

从那里，我们从 path 加载`COLORS`，执行几个数组转换操作（**第 30-33 行**）。

让我们加载我们的模型：

```py
# derive the paths to the Mask R-CNN weights and model configuration
weightsPath = os.path.sep.join([args["mask_rcnn"],
	"frozen_inference_graph.pb"])
configPath = os.path.sep.join([args["mask_rcnn"],
	"mask_rcnn_inception_v2_coco_2018_01_28.pbtxt"])

# load our Mask R-CNN trained on the COCO dataset (90 classes)
# from disk
print("[INFO] loading Mask R-CNN from disk...")
net = cv2.dnn.readNetFromTensorflow(weightsPath, configPath)
```

首先，我们构建我们的权重和配置路径（**第 36-39 行**），然后通过这些路径加载模型（**第 44 行**）。

在下一个模块中，我们将通过 Mask R-CNN 神经网络加载并传递一幅图像：

```py
# load our input image and grab its spatial dimensions
image = cv2.imread(args["image"])
(H, W) = image.shape[:2]

# construct a blob from the input image and then perform a forward
# pass of the Mask R-CNN, giving us (1) the bounding box coordinates
# of the objects in the image along with (2) the pixel-wise segmentation
# for each specific object
blob = cv2.dnn.blobFromImage(image, swapRB=True, crop=False)
net.setInput(blob)
start = time.time()
(boxes, masks) = net.forward(["detection_out_final", "detection_masks"])
end = time.time()

# show timing information and volume information on Mask R-CNN
print("[INFO] Mask R-CNN took {:.6f} seconds".format(end - start))
print("[INFO] boxes shape: {}".format(boxes.shape))
print("[INFO] masks shape: {}".format(masks.shape))
```

在这里我们：

* 加载输入`image`并提取尺寸用于稍后的缩放目的（**第 47 和 48 行**）。
* 通过`cv2.dnn.blobFromImage`（**线 54**）构建一个`blob`。你可以在我的[之前的教程](https://pyimagesearch.com/2017/11/06/deep-learning-opencvs-blobfromimage-works/)中了解为什么以及如何使用这个功能。
* 在收集时间戳（**第 55-58 行**）的同时，执行`blob`到`net`的正向传递。结果包含在两个重要的变量中：`boxes`和`masks`。

既然我们已经在图像上执行了掩膜 R-CNN 的正向传递，我们将想要过滤+可视化我们的结果。这正是下一个 for 循环要完成的任务。它很长，所以我把它分成*五个代码块*，从这里开始：

```py
# loop over the number of detected objects
for i in range(0, boxes.shape[2]):
	# extract the class ID of the detection along with the confidence
	# (i.e., probability) associated with the prediction
	classID = int(boxes[0, 0, i, 1])
	confidence = boxes[0, 0, i, 2]

	# filter out weak predictions by ensuring the detected probability
	# is greater than the minimum probability
	if confidence > args["confidence"]:
		# clone our original image so we can draw on it
		clone = image.copy()

		# scale the bounding box coordinates back relative to the
		# size of the image and then compute the width and the height
		# of the bounding box
		box = boxes[0, 0, i, 3:7] * np.array([W, H, W, H])
		(startX, startY, endX, endY) = box.astype("int")
		boxW = endX - startX
		boxH = endY - startY
```

在这个模块中，我们开始我们的过滤/可视化循环（**行 66**）。

我们继续提取特定检测对象的`classID`和`confidence`（**行 69 和 70**）。

从那里，我们通过比较`confidence`和命令行参数`confidence`的值来过滤弱预测，确保我们超过它（**第 74 行**）。

假设是这样的话，我们将继续制作图像的`clone`（**第 76 行**）。我们以后会需要这张图片。

然后我们缩放我们对象的边界框并计算框的尺寸（**行 81-84**）。

图像分割要求我们找到物体所在的所有像素。因此，我们将在对象的顶部放置一个透明的覆盖层，以观察我们的算法执行得有多好。为了做到这一点，我们将计算一个掩码：

```py
		# extract the pixel-wise segmentation for the object, resize
		# the mask such that it's the same dimensions of the bounding
		# box, and then finally threshold to create a *binary* mask
		mask = masks[i, classID]
		mask = cv2.resize(mask, (boxW, boxH),
			interpolation=cv2.INTER_NEAREST)
		mask = (mask > args["threshold"])

		# extract the ROI of the image
		roi = clone[startY:endY, startX:endX]
```

在**第 89-91 行**，我们提取对象的像素分割，并将其调整到原始图像尺寸。最后，我们对`mask`进行阈值处理，使其成为二进制数组/图像（**第 92 行**）。

我们还提取目标所在的感兴趣区域（**行 95**）。

在帖子后面的**图 8** 中可以看到`mask`和`roi`。

为了方便起见，如果通过命令行参数设置了`--visualize`标志，则下一个块实现了对`mask`、`roi`和分段`instance`的可视化：

```py
		# check to see if are going to visualize how to extract the
		# masked region itself
		if args["visualize"] > 0:
			# convert the mask from a boolean to an integer mask with
			# to values: 0 or 255, then apply the mask
			visMask = (mask * 255).astype("uint8")
			instance = cv2.bitwise_and(roi, roi, mask=visMask)

			# show the extracted ROI, the mask, along with the
			# segmented instance
			cv2.imshow("ROI", roi)
			cv2.imshow("Mask", visMask)
			cv2.imshow("Segmented", instance)
```

在这一部分中，我们：

* 查看我们是否应该可视化 ROI、遮罩和分段实例（**第 99 行**）。
* 将我们的遮罩从布尔值转换为整数，其中值*“0”*表示背景，*“255”*表示前景（**第 102 行**）。
* 执行逐位屏蔽，仅可视化实例本身（**第 103 行**）。
* 显示所有三幅图像（**第 107-109 行**）。

同样，只有通过可选的[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)设置了`--visualize`标志，这些可视化图像才会显示（默认情况下，这些图像不会显示）。

现在让我们继续视觉化：

```py
		# now, extract *only* the masked region of the ROI by passing
		# in the boolean mask array as our slice condition
		roi = roi[mask]

		# randomly select a color that will be used to visualize this
		# particular instance segmentation then create a transparent
		# overlay by blending the randomly selected color with the ROI
		color = random.choice(COLORS)
		blended = ((0.4 * color) + (0.6 * roi)).astype("uint8")

		# store the blended ROI in the original image
		clone[startY:endY, startX:endX][mask] = blended
```

**第 113 行**通过传递布尔掩模阵列作为切片条件，仅提取*ROI 的掩模区域*。

然后我们将随机选择六个`COLORS`中的一个来应用我们的透明覆盖在物体上（**第 118 行**）。

随后，我们将我们的蒙版区域与`roi`（**第 119 行**）混合，然后将这个`blended`区域放到`clone`图像中（**第 122 行**）。

最后，我们将在图像上绘制矩形和文本类标签+置信度值，并显示结果！

```py
		# draw the bounding box of the instance on the image
		color = [int(c) for c in color]
		cv2.rectangle(clone, (startX, startY), (endX, endY), color, 2)

		# draw the predicted label and associated probability of the
		# instance segmentation on the image
		text = "{}: {:.4f}".format(LABELS[classID], confidence)
		cv2.putText(clone, text, (startX, startY - 5),
			cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 2)

		# show the output image
		cv2.imshow("Output", clone)
		cv2.waitKey(0)
```

最后，我们：

* 在对象周围画一个彩色边框（**第 125 行和第 126 行**）。
* 构建我们的类标签+置信度`text`，并在边界框上方绘制`text`（**第 130-132 行**）。
* 显示图像，直到按下任意键（**行 135 和 136**）。

让我们试试我们的面具 R-CNN 代码吧！

确保您已经使用教程的 ***【下载】*** 部分下载了源代码、经过训练的掩码 R-CNN 和示例图像。从那里，打开您的终端并执行以下命令：

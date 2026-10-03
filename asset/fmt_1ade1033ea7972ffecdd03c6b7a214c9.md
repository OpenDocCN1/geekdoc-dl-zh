
[![](img/7fbfff3fd89981d4877040799d12eee6.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/opencv_saliency_spectral_boat.jpg)

**Figure 5:** Static spectral saliency with OpenCV on a picture of a boat.

细粒度:

[![](img/ee39be706c4e8280a19d7d7670ca0600.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/opencv_saliency_finegrained_boat.jpg)

**Figure 6:** Static fine grained saliency of a boat image (*top-right*) and binary threshold of the saliency map (*bottom*).

最后，让我们在三个足球运动员的图片上尝试光谱和细粒度静态显著性方法:

```py
$ python static_saliency.py --image images/players.jpg
```

这是光谱显著性的输出:

[![](img/42a19890d9b0e1eb7c9880a373344d17.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/opencv_saliency_spectral_players.jpg)

**Figure 7:** A photo of three players undergoes static spectral saliency with OpenCV.

以及细粒度的显著性检测:

[![](img/c9e921718620cbcddd069c1a55bff608.png)](https://pyimagesearch.com/wp-content/uploads/2018/07/opencv_saliency_finegrained_players.jpg)

**Figure 8:** Three soccer players are highlighted in a saliency map created with OpenCV. This time a fine grained approach was used (*top-right*). Then, a binary threshold of the saliency map was computed which would be useful as a part of a contour detection pipeline (*bottom*).

### 客体显著性

OpenCV 包括一个目标显著性检测器—*[. BING:二值化赋范梯度用于 300fps 的目标估计](https://mmcheng.net/bing/)* ，Cheng 等人(2014)。

与 OpenCV 中其他实现完全独立的显著性检测器不同，BING 显著性检测器需要九个独立的模型文件，用于各种窗口大小、颜色空间和数学运算。

这九个模型文件加在一起非常小(~10KB)并且速度极快，这使得 BING 成为显著性检测的一个极好的方法。

要了解如何使用 OpenCV 的 objectness 显著性检测器，请打开`objectness_saliency.py`并插入以下代码:

```py
# import the necessary packages
import numpy as np
import argparse
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-m", "--model", required=True,
	help="path to BING objectness saliency model")
ap.add_argument("-i", "--image", required=True,
	help="path to input image")
ap.add_argument("-n", "--max-detections", type=int, default=10,
	help="maximum # of detections to examine")
args = vars(ap.parse_args())

# load the input image
image = cv2.imread(args["image"])
```

在**2-4 行**，我们导入我们需要的包。对于这个脚本，我们将使用 NumPy、`argparse`和 OpenCV。

从那里我们解析第 7-14 行**的三个命令行参数:**

*   `--model`:BING 客体显著性模型的路径。

*   `--image`:我们的输入图像路径。

*   `--max-detections`:检测的最大数量，默认设置为`10`。

接下来，我们将我们的`image`加载到内存中(**第 17 行**)。

让我们计算对象显著性:

```py
# initialize OpenCV's objectness saliency detector and set the path
# to the input model files
saliency = cv2.saliency.ObjectnessBING_create()
saliency.setTrainingPath(args["model"])

# compute the bounding box predictions used to indicate saliency
(success, saliencyMap) = saliency.computeSaliency(image)
numDetections = saliencyMap.shape[0]
```

在**线 21** 上，我们初始化目标`saliency`探测器，然后在**线 22** 上建立训练路径。

给定这两个动作，我们现在可以计算第 25 行**上的对象`saliencyMap`。**

可用显著性检测的数量可以通过检查返回的 NumPy 数组的形状来获得(**行 26** )。

现在，让我们循环查看每个检测(直到我们设置的最大值):

```py
# loop over the detections
for i in range(0, min(numDetections, args["max_detections"])):
	# extract the bounding box coordinates
	(startX, startY, endX, endY) = saliencyMap[i].flatten()

	# randomly generate a color for the object and draw it on the image
	output = image.copy()
	color = np.random.randint(0, 255, size=(3,))
	color = [int(c) for c in color]
	cv2.rectangle(output, (startX, startY), (endX, endY), color, 2)

	# show the output image
	cv2.imshow("Image", output)
	cv2.waitKey(0)
```

在**第 29 行**上，我们开始循环检测，直到我们的命令行`args`字典中包含的最大检测计数。

在循环内部，我们首先提取边界框坐标(**行 31** )。

然后我们`copy`图像用于显示目的(**第 34 行**)，接着分配一个随机的`color`给边界框(**第 35-36 行**)。

要查看 OpenCV 的 objectness 显著性检测器，请务必下载源代码+示例图像，然后执行以下命令:

```py
$ python objectness_saliency.py --model objectness_trained_model 
	--image images/barcelona.jpg
```

[![](img/2399091ee0f6c38cf4b0487a66b19d4f.png)](https://s3-us-west-2.amazonaws.com/static.pyimagesearch.com/saliency-detection/opencv_saliency_objectness.gif)

**Figure 9:** The objectness saliency detector (BING method) with OpenCV produces a total of 10 object region proposals as shown in the animation.

在这里，你可以看到物体显著性方法很好地提出了输入图像中莱昂内尔·梅西和路易斯·绍雷兹站在/跪在球场上的区域。

你可以想象将这些提议的边界框区域中的每一个都传递到分类器或对象检测器中以进行进一步的预测——最好的是，这种方法在计算上比穷尽性地应用一系列[图像金字塔](https://pyimagesearch.com/2015/03/16/image-pyramids-with-python-and-opencv/)和[滑动窗口](https://pyimagesearch.com/2015/03/23/sliding-windows-for-object-detection-with-python-and-opencv/)更加高效。

### 运动显著性

最终的 OpenCV 显著性检测器来自于王和杜德克在 2014 年发表的 [*一种快速自调整背景差分算法*](https://ieeexplore.ieee.org/document/6910012/) 。

该算法设计用于视频馈送，其中在视频馈送中移动的对象被认为是显著的。

打开`motion_saliency.py`并插入以下代码:

```py
# import the necessary packages
from imutils.video import VideoStream
import imutils
import time
import cv2

# initialize the motion saliency object and start the video stream
saliency = None
vs = VideoStream(src=0).start()
time.sleep(2.0)
```

在这个脚本中，我们将直接使用我们的网络摄像头，所以我们首先从**行 2** 上的 [imutils](https://github.com/jrosebr1/imutils/blob/master/imutils/video/videostream.py) 导入`VideoStream`类。我们还将`imutils`本身、`time`，以及 OpenCV ( **第 3-5 行**)。

既然我们的导入已经完成，我们将初始化我们的运动显著性对象，并开始线程化的`VideoStream`对象(**第 9 行**)。

从这里，我们将开始循环并在每个周期的顶部捕获一帧:

```py
# loop over frames from the video file stream
while True:
	# grab the frame from the threaded video stream and resize it
	# to 500px (to speedup processing)
	frame = vs.read()
	frame = imutils.resize(frame, width=500)

	# if our saliency object is None, we need to instantiate it
	if saliency is None:
		saliency = cv2.saliency.MotionSaliencyBinWangApr2014_create()
		saliency.setImagesize(frame.shape[1], frame.shape[0])
		saliency.init()
```

在**的第 16 行**我们抓取一个`frame`，然后在**的第 17 行**调整它的大小。减小`frame`的尺寸将允许环路内的图像处理和计算机视觉技术运行得更快。需要处理的数据越少，我们的管道就能运行得越快。

**第 20-23 行**实例化 OpenCV 的 motion `saliency`对象，如果它还没有建立的话。对于这个脚本，我们使用的是 Wang 方法，因为它的构造函数名副其实。

接下来，我们将计算显著图并显示我们的结果:

```py
	# convert the input frame to grayscale and compute the saliency
	# map based on the motion model
	gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
	(success, saliencyMap) = saliency.computeSaliency(gray)
	saliencyMap = (saliencyMap * 255).astype("uint8")

	# display the image to our screen
	cv2.imshow("Frame", frame)
	cv2.imshow("Map", saliencyMap)
	key = cv2.waitKey(1) & 0xFF

	# if the `q` key was pressed, break from the loop
	if key == ord("q"):
		break

# do a bit of cleanup
cv2.destroyAllWindows()
vs.stop()
```

我们将`frame`转换为灰度(**第 27 行**)，随后计算我们的`saliencyMap` ( **第 28 行**)——王方法需要灰度帧。

由于`saliencyMap`包含范围*【0，1】*中的浮点值，我们缩放到范围*【0，255】*，并确保该值是无符号的 8 位整数(**第 29 行**)。

从那里，我们在第 32 和 33 行的**上显示原始的`frame`和`saliencyMap`。**

然后我们检查是否按下了 quit 键(“q”)，如果是，我们就退出循环并清理(**第 34-42 行**)。否则，我们将继续处理并在屏幕上显示显著图。

要执行运动显著性脚本，请输入以下命令:

```py
$ python motion_saliency.py
```

下面我录制了一个 OpenCV 的运动显著性算法的示例演示:

<https://www.youtube.com/embed/tBaKusWUp3s?feature=oembed>

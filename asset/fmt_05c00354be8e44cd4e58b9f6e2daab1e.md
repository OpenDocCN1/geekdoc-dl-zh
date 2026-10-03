
# 视频流初始化与帧处理

首先，我们初始化视频流和输出视频文件的指针，然后启动 FPS 计时器：

```py
# initialize the video stream and pointer to output video file, then
# start the FPS timer
print("[INFO] accessing video stream...")
vs = cv2.VideoCapture(args["input"] if args["input"] else 0)
writer = None
fps = FPS().start()
```

接下来，我们循环处理视频流中的每一帧：

```py
# loop over the frames from the video stream
while True:
	# read the next frame from the file
	(grabbed, frame) = vs.read()

	# if the frame was not grabbed, then we have reached the end
	# of the stream
	if not grabbed:
		break

	# resize the frame, grab the frame dimensions, and convert it to
	# a blob
	frame = imutils.resize(frame, width=400)
	(h, w) = frame.shape[:2]
	blob = cv2.dnn.blobFromImage(frame, 0.007843, (300, 300), 127.5)

	# pass the blob through the network and obtain the detections and
	# predictions
	net.setInput(blob)
	detections = net.forward()

	# loop over the detections
	for i in np.arange(0, detections.shape[2]):
		# extract the confidence (i.e., probability) associated with
		# the prediction
		confidence = detections[0, 0, i, 2]

		# filter out weak detections by ensuring the `confidence` is
		# greater than the minimum confidence
		if confidence > args["confidence"]:
			# extract the index of the class label from the
			# `detections`, then compute the (x, y)-coordinates of
			# the bounding box for the object
			idx = int(detections[0, 0, i, 1])
			box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
			(startX, startY, endX, endY) = box.astype("int")

			# draw the prediction on the frame
			label = "{}: {:.2f}%".format(CLASSES[idx],
				confidence * 100)
			cv2.rectangle(frame, (startX, startY), (endX, endY),
				COLORS[idx], 2)
			y = startY - 15 if startY - 15 > 15 else startY + 15
			cv2.putText(frame, label, (startX, y),
				cv2.FONT_HERSHEY_SIMPLEX, 0.5, COLORS[idx], 2)
```

在这里，我们访问视频流。请注意，该代码旨在兼容视频文件和实时视频流，这就是为什么我选择不使用我的[线程视频流类](https://pyimagesearch.com/2015/12/21/increasing-webcam-fps-with-python-and-opencv/)。

在帧上循环时，我们执行以下操作：

- 读取和预处理输入帧。
- 从帧构造一个[斑点](https://pyimagesearch.com/2017/11/06/deep-learning-opencvs-blobfromimage-works/)。
- 使用单次检测器和我们的 GPU 检测物体（如果设置了`--use-gpu`标志）。
- 过滤对象，仅允许高`--confidence`对象通过。
- 注释边界框、类别标签和概率。如果你需要复习 OpenCV 绘图基础知识，一定要参考我的 *[OpenCV 教程：学习 OpenCV](https://pyimagesearch.com/2018/07/19/opencv-tutorial-a-guide-to-learn-opencv/)* 指南。

最后，我们总结一下：

```py
	# check to see if the output frame should be displayed to our
	# screen
	if args["display"] > 0:
		# show the output frame
		cv2.imshow("Frame", frame)
		key = cv2.waitKey(1) & 0xFF

		# if the `q` key was pressed, break from the loop
		if key == ord("q"):
			break

	# if an output video file path has been supplied and the video
	# writer has not been initialized, do so now
	if args["output"] != "" and writer is None:
		# initialize our video writer
		fourcc = cv2.VideoWriter_fourcc(*"MJPG")
		writer = cv2.VideoWriter(args["output"], fourcc, 30,
			(frame.shape[1], frame.shape[0]), True)

	# if the video writer is not None, write the frame to the output
	# video file
	if writer is not None:
		writer.write(frame)

	# update the FPS counter
	fps.update()

# stop the timer and display FPS information
fps.stop()
print("[INFO] elasped time: {:.2f}".format(fps.elapsed()))
print("[INFO] approx. FPS: {:.2f}".format(fps.fps()))
```

在剩余的行中，我们执行以下操作：

- 如果需要，显示带注释的视频帧。
- 如果我们正在显示，捕捉按键。
- 将带注释的输出帧写入磁盘上的视频文件。
- 更新、计算和打印 FPS 统计数据。

伟大的工作开发您的 SSD + OpenCV + CUDA 脚本。在接下来的部分中，我们将使用 GPU 和 CPU 来分析结果。

## 单发探测器：OpenCV 的 `dnn` 模块和 NVIDIA GPU 将物体探测速度提高了 211%

要查看我们的单次检测器，请确保使用本教程的 ***“下载”*** 部分下载（1）源代码和（2）与 OpenCV 的 `dnn` 模块兼容的预训练模型。

从那里，执行下面的命令，通过在我们的 **CPU** 上运行它，为我们的 SSD 获得一个*基线*：

```py
$ python ssd_object_detection.py \
	--prototxt MobileNetSSD_deploy.prototxt \
	--model MobileNetSSD_deploy.caffemodel \
	--input ../example_videos/guitar.mp4 \
	--output ../output_videos/ssd_guitar.avi \
	--display 0
[INFO] accessing video stream...
[INFO] elasped time: 11.69
[INFO] approx. FPS: 21.13
```

这里我们在 CPU 上获得了 **~21 FPS**，这对于一个物体探测器来说是相当不错的！

为了看到探测器*真的飞起来*，让我们提供 `--use-gpu 1` 命令行参数，**指示 OpenCV 将 `dnn` 计算推送到我们的 NVIDIA Tesla V100 GPU**：

```py
$ python ssd_object_detection.py \
	--prototxt MobileNetSSD_deploy.prototxt \
	--model MobileNetSSD_deploy.caffemodel \
	--input ../example_videos/guitar.mp4 \
	--output ../output_videos/ssd_guitar.avi \
	--display 0 \
	--use-gpu 1
[INFO] setting preferable backend and target to CUDA...
[INFO] accessing video stream...
[INFO] elasped time: 3.75
[INFO] approx. FPS: 65.90
```

使用我们的 NVIDIA GPU，我们现在达到了 **~66 FPS**，这将我们的每秒帧数吞吐率提高了超过 ***211%***！正如视频演示所示，我们的固态硬盘相当精确。

***注：*** 正如 [Yashas](https://pyimagesearch.com/2020/02/10/opencv-dnn-with-nvidia-gpus-1549-faster-yolo-ssd-and-mask-r-cnn/#comment-716709) 的评论所述，MobileNet SSD 的性能可能会很差，因为 cuDNN 没有针对所有 NVIDA GPUs 上的深度卷积进行优化的内核。如果您看到您的 GPU 结果类似于您的 CPU 结果，这可能是问题所在。

## 为 OpenCV 的支持 NVIDIA GPU/CUDA 的 `dnn` 模块实现 YOLO 对象检测

[![](img/0d895d16f40ded55f3b354a767d76cc0.png)](https://pyimagesearch.com/wp-content/uploads/2018/11/yolo_design.jpg)

**Figure 3:** YOLO is touted as being one of the fastest object detection architectures. In this section, we’ll use Python + OpenCV + CUDA to perform even faster YOLO deep learning inference using an NVIDIA GPU.

虽然 YOLO 肯定是速度最快的基于深度学习的物体检测器之一，但 OpenCV 包含的 YOLO 模型绝对不是——在 CPU 上，YOLO 努力打破 3 FPS。

**因此，如果你打算在 OpenCV 的 `dnn` 模块中使用 YOLO，*你最好使用 GPU*。**

让我们看看如何将 YOLO 物体检测器（`yolo_object_detection.py`）与 OpenCV 的支持 CUDA 的 `dnn` 模块一起使用：

```py
# import the necessary packages
from imutils.video import FPS
import numpy as np
import argparse
import cv2
import os

# construct the argument parse and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-y", "--yolo", required=True,
	help="base path to YOLO directory")
ap.add_argument("-i", "--input", type=str, default="",
	help="path to (optional) input video file")
ap.add_argument("-o", "--output", type=str, default="",
	help="path to (optional) output video file")
ap.add_argument("-d", "--display", type=int, default=1,
	help="whether or not output frame should be displayed")
ap.add_argument("-c", "--confidence", type=float, default=0.5,
	help="minimum probability to filter weak detections")
ap.add_argument("-t", "--threshold", type=float, default=0.3,
	help="threshold when applyong non-maxima suppression")
ap.add_argument("-u", "--use-gpu", type=bool, default=0,
	help="boolean indicating if CUDA GPU should be used")
args = vars(ap.parse_args())
```

我们的导入几乎与我们之前的脚本相同，只是进行了一次交换。在这个脚本中，我们不需要 `imutils`，但是我们需要 Python 的 `os` 模块用于文件 I/O。

让我们回顾一下我们的[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

- `--yolo`：预训练的 YOLO 模型目录的基本路径。
- `--input`：我们输入的视频文件的*可选的*路径。如果没有提供，默认情况下将使用您的第一台摄像机。
- `--output`：我们输出视频文件的*可选*路径。
- `--display`：*可选的*布尔标志，指示我们是否将输出帧用于 OpenCV GUI 窗口。显示帧会消耗 CPU 周期，因此对于真正的基准测试，您可能希望关闭显示（默认情况下是打开的）。
- `--confidence`：过滤弱检测的最小概率阈值。默认情况下，该值设置为 50%；但是，如果您愿意，您可以覆盖它。
- `--threshold`：[非极大值抑制](https://pyimagesearch.com/2014/11/17/non-maximum-suppression-object-detection-python/)（NMS）阈值默认设置为 30%。
- `--use-gpu`：一个布尔值，表示是否应该使用 CUDA GPU。默认情况下，该值为 `False`（即关闭）。**如果您希望您的支持 NVIDIA CUDA 的 GPU 通过 OpenCV** 用于对象检测，您需要向该参数传递一个 `1` 值。

接下来，我们将加载我们的类标签并分配随机颜色：

```py
# load the COCO class labels our YOLO model was trained on
labelsPath = os.path.sep.join([args["yolo"], "coco.names"])
LABELS = open(labelsPath).read().strip().split("\n")

# initialize a list of colors to represent each possible class label
np.random.seed(42)
COLORS = np.random.randint(0, 255, size=(len(LABELS), 3),
	dtype="uint8")
```

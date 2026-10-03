
# 利用 OpenCV 实现实时视频流中的增强现实

准备好使用 OpenCV 在实时视频流中执行增强现实了吗？

首先使用本教程的 **【下载】** 部分下载源代码和示例视频。

从那里，打开一个终端，并执行以下命令：

```py
$ python opencv_ar_video.py --input videos/jp_trailer_short.mp4
[INFO] initializing marker detector...
[INFO] accessing video stream...
[INFO] starting video stream...
```

## 代码实现

```py
# load the ArUCo dictionary and grab the ArUCo parameters
print("[INFO] initializing marker detector...")
arucoDict = cv2.aruco.Dictionary_get(cv2.aruco.DICT_ARUCO_ORIGINAL)
arucoParams = cv2.aruco.DetectorParameters_create()

# initialize the video file stream
print("[INFO] accessing video stream...")
vf = cv2.VideoCapture(args["input"])

# initialize a queue to maintain the next frame from the video stream
Q = deque(maxlen=128)

# we need to have a frame in our queue to start our augmented reality
# pipeline, so read the next frame from our video file source and add
# it to our queue
(grabbed, source) = vf.read()
Q.appendleft(source)

# initialize the video stream and allow the camera sensor to warm up
print("[INFO] starting video stream...")
vs = VideoStream(src=0).start()
time.sleep(2.0)
```

```py
# loop over the frames from the video stream
while len(Q) > 0:
	# grab the frame from our video stream and resize it
	frame = vs.read()
	frame = imutils.resize(frame, width=600)

	# attempt to find the ArUCo markers in the frame, and provided
	# they are found, take the current source image and warp it onto
	# input frame using our augmented reality technique
	warped = find_and_warp(
		frame, source,
		cornerIDs=(923, 1001, 241, 1007),
		arucoDict=arucoDict,
		arucoParams=arucoParams,
		useCache=args["cache"] > 0)
```

```py
	# if the warped frame is not None, then we know (1) we found the
	# four ArUCo markers and (2) the perspective warp was successfully
	# applied
	if warped is not None:
		# set the frame to the output augment reality frame and then
		# grab the next video file frame from our queue
		frame = warped
		source = Q.popleft()

	# for speed/efficiency, we can use a queue to keep the next video
	# frame queue ready for us -- the trick is to ensure the queue is
	# always (or nearly full)
	if len(Q) != Q.maxlen:
		# read the next frame from the video file stream
		(grabbed, nextFrame) = vf.read()

		# if the frame was read (meaning we are not at the end of the
		# video file stream), add the frame to our queue
		if grabbed:
			Q.append(nextFrame)
```

```py
	# show the output frame
	cv2.imshow("Frame", frame)
	key = cv2.waitKey(1) & 0xFF

	# if the `q` key was pressed, break from the loop
	if key == ord("q"):
		break

# do a bit of cleanup
cv2.destroyAllWindows()
vs.stop()
```

## 运行结果

正如您从我的输出中看到的，我们是：

1. 从*读取帧*我的相机传感器以及*侏罗纪公园*驻留在磁盘上的预告片视频
2. 检测卡上的 ArUco 标签
3. 应用透视扭曲将视频帧从*侏罗纪公园*预告片转换到我的相机捕捉的真实世界环境中

此外，请注意，我们的增强现实应用程序是实时运行的！

但是，有一点问题…

**注意在输出帧中出现了*相当多的闪烁*——*为什么会这样？***

原因是 ArUco 标记检测并不完全“稳定”在一些帧中，所有四个标记都被检测到，而在其他帧中，它们没有被检测到。

一个理想的解决方案是确保所有四个标记都被检测到，但这并不是在所有情况下都能保证。

相反，我们可以依靠参考点缓存：

```py
$ python opencv_ar_video.py --input videos/jp_trailer_short.mp4 --cache 1
[INFO] initializing marker detector...
[INFO] accessing video stream...
[INFO] starting video stream...
```

使用参考点缓存，你现在可以看到我们的结果稍微好一点。当四个 ArUco 标记在*当前*帧中未被检测到时，我们退回到它们在*先前*帧中的位置，在那里四个标记都被检测到。

另一个潜在的解决方案是利用光流来帮助参考点跟踪（但这个主题超出了本教程的范围）。

## 总结

在本教程中，您学习了如何使用 OpenCV 执行实时增强现实。

使用 OpenCV，我们能够访问我们的网络摄像头，[检测 ArUco 标签](https://pyimagesearch.com/2020/12/21/detecting-aruco-markers-with-opencv-and-python/)，然后将输入图像/帧转换到我们的场景中，*，所有这些都是实时运行的！*

**然而，这种增强现实方法的最大缺点之一是它*要求*我们使用标记/基准，如 ArUco 标签、AprilTags 等。**

有一个活跃的增强现实研究领域叫做**无标记增强现实**。

有了无标记增强现实，我们*不需要*事先知道真实世界的环境，比如*有*驻留在我们视频流中的特定标记或物体。

无标记增强现实带来了更加美丽、身临其境的体验；然而，大多数无标记增强现实系统需要平坦的纹理/区域才能工作。

此外，无标记增强现实需要*明显*更复杂和计算成本更高的算法。

我们将在 PyImageSearch 博客的未来一组教程中介绍无标记增强现实。

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中输入您的电子邮件地址！***

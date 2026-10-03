
现在剩下的就是：

```py
# show the input image, source image, output of our augmented reality
cv2.imshow("Input", image)
cv2.imshow("Source", source)
cv2.imshow("OpenCV AR Output", output)
cv2.waitKey(0)
```

这三幅图像将显示在我们的屏幕上，直到点击 OpenCV 打开的一个窗口并按下键盘上的一个键。

## OpenCV 增强现实结果

我们现在已经准备好用 OpenCV 执行增强现实了！首先使用本教程的【下载】部分下载源代码和示例图像。

从那里，打开一个终端，并执行以下命令：

```py
$ python opencv_ar_image.py --image examples/input_01.jpg \
	--source sources/squirrel.jpg
[INFO] loading input image and source image...
[INFO] detecting markers...
[INFO] constructing augmented reality visualization...
```

在右边你可以看到我们松鼠的源图像。这个源图像将被转换成左边的场景（通过增强现实）。

左图像包含一个输入颜色校正卡，带有我们的`opencv_ar_image.py`脚本检测到的 ArUco 标记（即标记/基准标签）。

找到标记后，我们应用一个变换，将源图像扭曲到输入中，从而生成输出（底部）。

请注意松鼠图像是如何被转换到颜色校正卡本身上的，完美地保持了纵横比、比例、视角等。颜色校正卡。

让我们尝试另一个例子，这个例子使用不同的源和输入图像：

```py
$ python opencv_ar_image.py --image examples/input_02.jpg \
	--source sources/antelope_canyon.jpg 
[INFO] loading input image and source image...
[INFO] detecting markers...
[INFO] constructing augmented reality visualization...
```

在右边（图 12）我们有一张几年前我在亚利桑那州佩奇探索羚羊峡谷的照片。

左边的图像包含我们的输入图像，其中我们的输入源图像将被应用于构建增强现实场景。

我们的 Python 脚本能够检测四个 ArUco 标签标记，然后应用转换，从而在底部生成图像。

同样，请注意源图像是如何完美地转换为输入图像的，同时保持了输入图像的比例、纵横比以及最重要的视角。

让我们看最后一个例子：

```py
$ python opencv_ar_image.py --image examples/input_03.jpg \
	--source sources/jp.jpg 
[INFO] loading input image and source image...
[INFO] detecting markers...
[INFO] constructing augmented reality visualization...
```

图 13 显示了我们的结果。

这次我们有了一张我最喜欢的电影《侏罗纪公园》的源图（右）。

然后，我们检测输入图像（左）中的 AprilTag 标记，然后应用变换来构建我们的增强现实图像（下图）。

下周，您将学习如何实时执行相同的技术，从而创建更无缝、更有趣、更身临其境的增强现实体验。

## 学分

用于执行透视扭曲和遮罩的代码受到了 [Satya Mallick 在 LearnOpenCV 的实现](https://www.learnopencv.com/augmented-reality-using-aruco-markers-in-opencv-c-python/)的启发。我将它们的实现作为参考，然后对其进行了修改，以适用于我的示例图像，并在代码和文章中提供了额外的细节和注释。如果你有兴趣，可以看看萨提亚的文章。

## 总结

在本教程中，您学习了使用 OpenCV 增强现实的基础知识。

然而，为了构建一个真正的增强现实体验，我们需要创建一个更加身临其境的环境，一个利用实时视频流的环境。

事实上，这正是我们下周要讨论的内容！

要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！

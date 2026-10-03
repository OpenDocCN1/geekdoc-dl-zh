
```py
# in a similar fashion, we can crop the top-right, bottom-right, and
# bottom-left corners of the image and then display them to our
# screen
tr = image[0:cY, cX:w]
br = image[cY:h, cX:w]
bl = image[cY:h, 0:cX]
cv2.imshow("Top-Right Corner", tr)
cv2.imshow("Bottom-Right Corner", br)
cv2.imshow("Bottom-Left Corner", bl)
```

与上面的例子类似，行 44 提取图像右上角，行 45 提取右下角，行 46 左下角。

最后，图像的所有四个角都显示在屏幕上的第 47-49 行上，就像这样：

![](img/496b70c6c51f3370c1a61842a61c5e28.png)

**Figure 9:** Using array slicing to extract the four corners of an image with OpenCV.

理解 NumPy 数组切片是一项非常重要的技能，作为一名计算机视觉从业者，您将会反复使用这项技能。如果你不熟悉 NumPy 数组切片，我建议你花几分钟时间阅读一下关于 NumPy 索引、数组和切片的基础知识。

我们要做的最后一项任务是使用数组切片来改变像素区域的颜色：

```py
# set the top-left corner of the original image to be green
image[0:cY, 0:cX] = (0, 255, 0)

# Show our updated image
cv2.imshow("Updated", image)
cv2.waitKey(0)
```

在第 52 行的上，你可以看到我们再次访问图像左上角；但是，这一次，我们将这个区域的值设置为`(0, 255, 0)`（绿色）。

第 55 行和第 56 行显示了我们工作的结果：

![](img/9874148b646b23a8cda0f59e02dc0d61.png)

**Figure 10:** Setting the *top-left* corner of the image to be "green."

### OpenCV 像素获取和设置结果

现在让我们学习如何使用 OpenCV 获取和设置单个像素值！

确保您已经使用了本教程的 **【下载】** 部分来访问源代码和示例图像。

从那里，您可以执行以下命令：

```py
$ python opencv_getting_setting.py --image adrian.png 
Pixel at (0, 0) - Red: 233, Green: 240, Blue: 246 
Pixel at (50, 20) - Red: 229, Green: 238, Blue: 245 
Pixel at (50, 20) - Red: 255, Green: 0, Blue: 0
```

一旦我们的脚本开始运行，您应该看到一些输出打印到您的控制台。

第一行输出告诉我们，位于`(0, 0)`的像素的值为`R = 233`、`G = 240`、`B = 246`。所有三个通道的桶几乎都是白色的，表明像素非常亮。

接下来的两行输出显示，我们已经成功地将位于`(50, 20)`的像素更改为红色，而不是（几乎）白色。

您可以参考"使用 OpenCV 获取和设置像素"部分的图像和截图，了解我们图像处理流程中每个步骤的图像可视化。

## 总结

在本教程中，您学习了如何使用 OpenCV 获取和设置像素值。

您还了解了像素（图像的构建块）以及 OpenCV 使用的图像坐标系。

不像你在基础代数中学习的坐标系，原点表示为`(0, 0)`，在*左下角*，图像的原点实际上位于图像左上角。

随着`x`-值的增加，我们进一步向图像的右侧移动。随着`y`-值的增加，我们进一步向下图像。

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！**

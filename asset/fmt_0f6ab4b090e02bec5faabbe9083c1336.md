
```py
# loop over a sample of our training pairs
for i in np.random.choice(np.arange(0, len(pairTrain)), size=(49,)):
	# grab the current image pair and label
	imageA = pairTrain[i][0]
	imageB = pairTrain[i][1]
	label = labelTrain[i]

	# to make it easier to visualize the pairs and their positive or
	# negative annotations, we're going to "pad" the pair with four
	# pixels along the top, bottom, and right borders, respectively
	output = np.zeros((36, 60), dtype="uint8")
	pair = np.hstack([imageA, imageB])
	output[4:32, 0:56] = pair

	# set the text label for the pair along with what color we are
	# going to draw the pair in (green for a "positive" pair and
	# red for a "negative" pair)
	text = "neg" if label[0] == 0 else "pos"
	color = (0, 0, 255) if label[0] == 0 else (0, 255, 0)

	# create a 3-channel RGB image from the grayscale pair, resize
	# it from 60x36 to 96x51 (so we can better see it), and then
	# draw what type of pair it is on the image
	vis = cv2.merge([output] * 3)
	vis = cv2.resize(vis, (96, 51), interpolation=cv2.INTER_LINEAR)
	cv2.putText(vis, text, (2, 12), cv2.FONT_HERSHEY_SIMPLEX, 0.75,
		color, 2)

	# add the pair visualization to our list of output images
	images.append(vis)
```

这里的最后一步是构建我们的蒙太奇并将其显示到我们的屏幕上：

```py
# construct the montage for the images
montage = build_montages(images, (96, 51), (7, 7))[0]

# show the output montage
cv2.imshow("Siamese Image Pairs", montage)
cv2.waitKey(0)
```

第 94 行构建了一个 *7×7* 的蒙太奇，其中蒙太奇中的每个图像是 *96×51* 像素。

输出的连体图像对可视化显示在我们屏幕的第 97 和 98 行。

### 连体网络图像对生成结果

我们现在准备运行我们的暹罗网络图像对生成脚本。确保使用本教程的 ***【下载】*** 部分下载源代码。

从那里，打开一个终端，并执行以下命令：

```py
$ python build_siamese_pairs.py
[INFO] loading MNIST dataset...
[INFO] preparing positive and negative pairs...
```

**图 5** 显示了我们的图像对生成脚本的输出。对于每一对图像，我们的脚本都将它们标记为*正对*（绿色）或*负对*（红色）。

例如，位于第一行第一列的对是一个*正对*，因为两个数字都是 9。

然而，位于第一行第三列的数字对是一个*负对*，因为一个数字是“2”，而另一个是“0”。

在训练过程中，我们的暹罗网络将学习如何区分这两个数字。

一旦您了解如何以这种方式训练暹罗网络，您就可以替换 MNIST 数字数据集，并包含您自己的任何需要验证的数据集，包括：

*   **人脸识别：** 给定两张包含人脸的独立图像，确定两张照片中的*是否是同一个人*。

*   **签名验证：** 当呈现两个签名时，确定其中一个是否是伪造的。

*   **处方药丸识别：** 给定两种处方药丸，确定它们是相同的药物还是不同的药物。

暹罗网络使所有这些应用成为可能— **下周我将向你展示如何训练你的第一个暹罗网络！**

## 总结

在本教程中，您学习了如何使用 Python 编程语言为暹罗网络构建影像对。

我们的图像对生成实现是*库不可知的*，这意味着无论你的底层深度学习库是 Keras、TensorFlow、PyTorch 等，你都可以使用这个代码*。

图像对生成是暹罗网络的一个基本方面。一个连体网络需要了解 ***同一类*【正对】** 的两个图像和 ***不同类*【负对】** 的两个图像的区别。

在训练过程中，我们可以更新我们网络的权重，这样它就可以区分相同类别的两幅图像和不同类别的两幅图像。

这听起来像是一个复杂的训练过程，但是正如我们下周将会看到的，它实际上是非常简单的（当然，一旦有人向你解释了它！）。

敬请关注下周的培训暹罗网络教程，你不会想错过它。

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中输入您的电子邮件地址！***

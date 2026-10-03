
```py
# loop over the unique labels returned by the Watershed
# algorithm
for label in np.unique(labels):
	# if the label is zero, we are examining the 'background'
	# so simply ignore it
	if label == 0:
		continue

	# otherwise, allocate memory for the label region and draw
	# it on the mask
	mask = np.zeros(gray.shape, dtype="uint8")
	mask[labels == label] = 255

	# detect contours in the mask and grab the largest one
	cnts = cv2.findContours(mask.copy(), cv2.RETR_EXTERNAL,
		cv2.CHAIN_APPROX_SIMPLE)
	cnts = imutils.grab_contours(cnts)
	c = max(cnts, key=cv2.contourArea)

	# draw a circle enclosing the object
	((x, y), r) = cv2.minEnclosingCircle(c)
	cv2.circle(image, (int(x), int(y)), int(r), (0, 255, 0), 2)
	cv2.putText(image, "#{}".format(label), (int(x) - 10, int(y)),
		cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

# show the output image
cv2.imshow("Output", image)
cv2.waitKey(0)
```

在**第 44 行**我们开始循环每个独特的`labels`。如果`label`是零，那么我们正在检查“背景成分”，所以我们简单地忽略它。

否则，**行 52 和 53** 为我们的`mask`分配内存，并将属于当前标签的像素设置为 *255* (白色)。我们可以在下面的*右侧*看到一个这样的遮罩示例:

[![Figure 6: An example mask where we are detecting and extracting only a single object from the image.](img/2cd1e57f4e5e2231738cd26c743828a8.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/watershed_single_object.jpg)

**Figure 6:** An example mask where we are detecting and extracting only a single object from the image.

在**线 56-59** 上，我们检测`mask`中的轮廓并提取最大的一个——该轮廓将代表图像中给定对象的轮廓/边界。

最后，给定物体的轮廓，我们需要做的就是在第 62-65 行上画出围绕物体的圆圈边界。我们还可以计算对象的边界框，应用位运算，并提取每个单独的对象。

最后，**行 68 和 69** 向我们的屏幕显示输出图像:

[![Figure 7: The final output of our watershed algorithm -- we have been able to cleanly detect and draw the boundaries of each coin in the image, even though their edges are touching.](img/da43831cdbee1dfcf84aee9abeea1544.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/watershed_output_coins_01.jpg)

**Figure 7:** The final output of our watershed algorithm — we have been able to cleanly detect and draw the boundaries of each coin in the image, even though their edges are touching.

正如你所看到的，我们已经成功地检测到图像中的所有九个硬币。此外，我们还能够清晰地画出每枚硬币周围的边界。这与使用简单阈值和轮廓检测的先前示例形成鲜明对比，在先前示例中，仅*两个*对象被(不正确地)检测到。

## 将分水岭算法应用于图像

既然我们的`watershed.py`脚本已经完成，让我们将它应用到更多的图像并研究结果:

```py
$ python watershed.py --image images/coins_02.png
```

[![Figure 8: Again, we are able to cleanly segment each of the coins in the image.](img/1d51f8ce03a93c03a72d967b9d51944b.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/watershed_output_coins_021.jpg)

**Figure 8:** Again, we are able to cleanly segment each of the coins in the image.

让我们尝试另一个图像，这次是重叠的硬币:

```py
$ python watershed.py --image images/coins_03.png
```

[![Figure 9: The watershed algorithm is able to segment the overlapping coins from each other.](img/0c0635872f8afdad88cab6f7035427af.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/watershed_output_coins_03.jpg)

**Figure 9:** The watershed algorithm is able to segment the overlapping coins from each other.

在下图中，我决定将分水岭算法应用于药丸计数任务:

```py
$ python watershed.py --image images/pills_01.png
```

[![Figure 10: We are able to correctly count the number of pills in the image.](img/44cf9bce25be9c2e20c0c655c48e3a97.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/watershed_output_pills_01.jpg)

**Figure 10:** We are able to correctly count the number of pills in the image.

这张图片也是如此:

```py
$ python watershed.py --image images/pills_02.png
```

[![Figure 11: Applying the watershed algorithm with OpenCV to count the number of pills in an image.](img/105982cca0533774b478b1282c13de1d.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/watershed_output_pills_02.jpg)

**Figure 11:** Applying the watershed algorithm with OpenCV to count the number of pills in an image.

## 摘要

在这篇博文中，我们学习了如何应用分水岭算法，这是一种经典的分割算法，用于检测和提取图像中*接触*和/或*重叠的对象。*

为了应用分水岭算法，我们需要定义与我们图像中的物体相对应的*标记*。这些标记可以是用户定义的，或者我们可以应用图像处理技术(如阈值处理)来为我们找到标记。当应用分水岭算法时，获得准确的标记是绝对关键的。

给定我们的标记，我们可以计算欧几里德距离变换并将距离图传递给分水岭函数本身，该函数在距离图中“淹没”山谷，从初始标记开始并向外移动。在分割过程中，水的“池”相遇的地方可以被认为是边界线。

分水岭算法的输出是一组标签，其中每个标签对应于图像中的一个唯一对象。从那里开始，我们需要做的就是分别遍历每个标签并提取每个对象。

无论如何，我希望你喜欢这篇文章！请务必下载代码并尝试一下。尝试使用各种参数，特别是`peak_local_max`函数的`min_distance`参数。请注意改变该参数的值会如何改变输出图像。

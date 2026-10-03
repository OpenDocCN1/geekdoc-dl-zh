
[![Figure 13: Compared to Figure 12 above, the amount of blur in this image is substantially reduced.](img/c74bf220723b4fa85f3763d1b2ae2c9a.png)](https://pyimagesearch.com/wp-content/uploads/2015/09/detecting_blur_result_010.jpg)

**Figure 13:** Compared to Figure 12 above, the amount of blur in this image is substantially reduced.

[![Figure 14: Again, this image is correctly marked as not being "blurred".](img/a1576fcc81788c5a35e563cf31e2a1ed.png)](https://pyimagesearch.com/wp-content/uploads/2015/09/detecting_blur_result_011.jpg)

**Figure 14:** Again, this image is correctly marked as not being “blurred”.

[![Figure 15: Lastly, we end our example by using blur detection in OpenCV to mark this image as "blurry".](img/61998e5abd5ba4cef69b83223874785a.png)](https://pyimagesearch.com/wp-content/uploads/2015/09/detecting_blur_result_012.jpg)

**Figure 15:** Lastly, we end our example by using blur detection in OpenCV to mark this image as “blurry”.

## 摘要

在这篇博文中，我们学习了如何使用 OpenCV 和 Python 执行模糊检测。

我们实现了拉普拉斯方法的方差，给我们一个浮点值来表示图像的“模糊度”。这种方法快速、简单且易于应用，我们只需将输入图像与拉普拉斯算子进行卷积，然后计算方差。如果方差低于预定义的阈值，我们将图像标记为“模糊”。

值得注意的是，`threshold` 是正确调优的一个关键参数，您通常需要在每个数据集的基础上对其进行调优。太小的值，您会意外地将图像标记为模糊，而实际上它们并不模糊。如果阈值太大，您会将图像标记为不模糊，而实际上它们是模糊的。

请务必使用本文底部的表格下载代码，并尝试一下！

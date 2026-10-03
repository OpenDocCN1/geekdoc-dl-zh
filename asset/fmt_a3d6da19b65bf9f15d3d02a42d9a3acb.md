
最后，在*右侧*我们的原始输入图像上覆盖了色彩可视化效果——该图像使我们能够更容易地识别图像中色彩最丰富/最不丰富的区域。

下面这张照片是我在波士顿的照片，站在标志性的`Citgo`标志前俯瞰肯莫尔广场：

```
$ python colorful_regions.py --image images/example_02.jpg
```

[![](img/645b958f3cde7640690d5d802f83f62e.png)](https://pyimagesearch.com/wp-content/uploads/2017/06/example_output_02.jpg)

**Figure 2:** Using superpixels, we can first segment our image, and then compute a colorfulness score for each region.

在这里，我们可以看到图像中色彩最淡的区域位于底部，阴影遮挡了人行道的大部分。更丰富多彩的地区可以发现对标志和天空本身。

最后，这里有一张来自彩虹点的照片，彩虹点是[布莱斯峡谷的最高海拔](https://en.wikipedia.org/wiki/Bryce_Canyon_National_Park)：

```
$ python colorful_regions.py --image images/example_03.jpg
```

[![](img/534c737515d36f95da81a804e801c4c5.png)](https://pyimagesearch.com/wp-content/uploads/2017/06/example_output_03.jpg)

**Figure 3:** Labeling individual superpixels in an image based on how “colorful” each region is.

请注意，我的黑色连帽衫和短裤是图像中最不鲜艳的区域，而照片中央的天空和树叶是最鲜艳的区域。

## 摘要

在今天的博文中，我们学习了如何使用`SLIC`分割算法来计算输入图像的超像素。

然后，我们访问每个单独的超像素，并应用我们的色彩度量。

每个区域的色彩分数被组合成一个遮罩，显示出输入图像的*色彩最丰富的*和*色彩最不丰富的*区域。

有了这种计算，我们能够以两种方式可视化每个区域的色彩：

1. 通过检查原始的`vis`面具。
2. 创建一个透明的覆盖图，将`vis`放在原始图像的上面。

在实践中，我们可以使用这种技术来设定蒙版的阈值，只提取*最/最不鲜艳的区域*。

为了在`PyImageSearch`上发布未来教程时得到通知，请务必在下表中输入您的电子邮件地址！

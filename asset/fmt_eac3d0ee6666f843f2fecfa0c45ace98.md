
如果您转而编译了用于 Python 2.7 的`OpenCV`，您可以使用这些命令将您的`cv2.so`文件符号链接到`cv`虚拟环境:

```
$ cd ~/.virtualenvs/cv/lib/python2.7/site-packages/
$ ln -s /usr/local/lib/python2.7/site-packages/cv2.so cv2.so
```

### 步骤 7:测试您的优化的 OpenCV + Raspberry Pi 安装

作为快速检查，访问`cv`虚拟环境，启动 Python shell 并尝试导入 OpenCV 库:

```
$ source ~/.profile
$ workon cv
$ python
>>> import cv2
>>> cv2.__version__
'3.4.7'
>>>
```

恭喜您！您刚刚在您的 Raspberry Pi 3 上安装了优化的 OpenCV 3.3。

### 那么，这些优化有多好呢？

阅读完本教程后，你可能会好奇这些 OpenCV + Raspberry Pi 优化有多好。

鉴于我们刚刚针对浮点运算进行了优化，一个很好的测试将是在 Raspberry Pi 上运行预先训练好的深度神经网络，[类似于我们上周所做的](https://pyimagesearch.com/2017/10/02/deep-learning-on-the-raspberry-pi-with-opencv/)。

继续使用这篇博文的【下载】部分来下载我们预先训练好的卷积神经网络+示例图像+分类脚本。

从那里，启动一个 shell 并执行以下命令:

```
$ python pi_deep_learning.py --prototxt models/bvlc_googlenet.prototxt \
	--model models/bvlc_googlenet.caffemodel --labels synset_words.txt \
	--image images/barbershop.png
[INFO] loading model...
[INFO] classification took 0.87173 seconds
[INFO] 1\. label: barbershop, probability: 0.78055
[INFO] 2\. label: barber chair, probability: 0.2194
[INFO] 3\. label: rocking chair, probability: 3.4663e-05
[INFO] 4\. label: restaurant, probability: 3.7258e-06
[INFO] 5\. label: hair spray, probability: 1.4715e-06
```

[![](img/4b0a39bc20f29b324385d5cadcb33a2b.png)](https://pyimagesearch.com/wp-content/uploads/2017/10/optimizing_opencv_googlenet_barbershop.png)

**Figure 4:** Running an image of a *“barbershop”* through GoogLeNet on the Raspberry Pi 3 with an optimized install of OpenCV 3.3 achieves a 48.82% speedup.

在这里你可以看到 GoogLeNet 将我们的图像分类在`0.87 秒`，比上周的 1.7 秒有了海量`48.82%`的提升。

让我们试试 SqueezeNet:

```
$ python pi_deep_learning.py --prototxt models/squeezenet_v1.0.prototxt \
	--model models/squeezenet_v1.0.caffemodel --labels synset_words.txt \
	--image images/barbershop.png
[INFO] loading model...
[INFO] classification took 0.4777 seconds
[INFO] 1\. label: barbershop, probability: 0.80578
[INFO] 2\. label: barber chair, probability: 0.15124
[INFO] 3\. label: half track, probability: 0.0052872
[INFO] 4\. label: restaurant, probability: 0.0040124
[INFO] 5\. label: desktop computer, probability: 0.0033352
```

[![](img/558620690af4a7a4154d3848fe0736a8.png)](https://pyimagesearch.com/wp-content/uploads/2017/10/optimizing_opencv_squeezenet_barbershop.png)

**Figure 5:** Squeezenet on the Raspberry Pi 3 also achieves performance gains using our optimized install of OpenCV 3.3.

在这里我们可以看到，SqueezeNet 在`0.47 秒`内正确地对输入图像进行了分类，与上周的 0.9 秒(47.78%)相比又是一个巨大的进步。

根据我们的结果，很明显我们的 OpenCV 优化已经产生了显著的影响。

## 摘要

在今天的博文中，您了解了如何在 Raspberry Pi 上优化 OpenCV 安装。

这些优化来自于更新我们的 CMake 命令，以包括 NEON 和 VFPV3。当[对 OpenCV](https://www.theimpossiblecode.com/blog/build-faster-opencv-raspberry-pi3/) 进行基准测试时，这导致的速度提高了大约 30%。然而，当严格应用于 OpenCV 3 中的新`dnn`模块时，我们看到增加了超过`48%`。

希望你喜欢这个教程，喜欢你优化的 OpenCV + Raspberry Pi！

## 但是在你走之前……

请务必在我的博客上查看其他 [Raspberry Pi 帖子，并且考虑在下面的表格中输入您的电子邮件地址，以便在未来深度学习/Raspberry Pi 帖子在 PyImageSearch 上发布时得到通知。](https://pyimagesearch.com/tag/raspberry-pi/)

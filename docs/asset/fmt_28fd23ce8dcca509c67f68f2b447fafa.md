
# Figure 7: Detecting facial landmarks on an image using dlib on the Raspberry Pi.

*趣闻：上图是我在大学期间的照片——那时我还留着头发呢！*

不幸的是，从我的测试来看，`Raspberry Pi 3`的速度不够快，无法实时执行面部标志检测。在我的实验中，在轮询视频流的下一帧，然后应用面部标志预测之间有一个*显著滞后*，即使在使用[线程视频流以获得最佳性能](https://pyimagesearch.com/2016/01/04/unifying-picamera-and-cv2-videocapture-into-a-single-class-with-opencv/)时也是如此。其原因是因为面部检测过程*极其缓慢*。

请记住，`Raspberry Pi 3`处理器的运行频率仅为`1.2Ghz`，而我的 Mac（很可能是你的机器）上的处理器运行频率为`3.1GHz`（或类似）。这是一个巨大的速度提升。

加速`dlib`的面部标志预测器的方法可以在这里找到——我将在未来的博客文章中回顾它们，并附带 Python 实现，以帮助我们在 `Raspberry Pi` 上获得实时面部标志预测性能。

## 摘要

在今天的博文中，我们学习了如何在 `Raspberry Pi` 上编译和安装带有 Python 绑定的`dlib`。

为了在 `Raspberry Pi` 上正确安装`dlib`，我们必须采取一些与内存使用相关的预防措施，包括：

1. 增加我们系统可用的交换容量。
2. 将我们的 `Raspberry Pi` 引导到*终端*而不是*桌面*。
3. 减少分配给 GPU 的内存，并将其分配给主内存。

通过执行这三个步骤，我们能够回收足够的内存来在我们的 `Raspberry Pi` 上安装`dlib`。然而，现在我们遇到了一个问题，Pi 对于实时面部标志预测来说不够快。我们将在以后的教程中讨论如何加速面部标志预测。

最后，我想提一下，下周的教程是关于驾驶机动车时的***睡意检测***，这是 `PyImageSearch` 上一篇被大量引用的博文：

![](img/a54487aeb85d8dc8086bd8c4408b9cf6.png)

**Figure 8:** A preview of next week’s tutorial on drowsiness detection while driving a motor vehicle.

我非常兴奋能够演示如何从头开始构建一个睡意检测器，所以为了确保当*不能错过*的博文发布时，你会得到通知，*请务必在下面的表格中输入你的电子邮件地址！*

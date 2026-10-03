
# OpenCV 平滑和模糊

> 原文：<https://pyimagesearch.com/2021/04/28/opencv-smoothing-and-blurring/>

在本教程中，您将学习如何使用 OpenCV 进行平滑和模糊处理。

我们将涵盖以下模糊操作：

- 简单模糊（`cv2.blur`）
- 加权高斯模糊（`cv2.GaussianBlur`）
- 中值滤波（`cv2.medianBlur`）
- 双侧模糊（`cv2.bilateralFilter`）

在本教程结束时，你将能够自信地将 OpenCV 的模糊功能应用到你自己的图像中。

要学习如何用 OpenCV 执行平滑和模糊，**继续阅读**。

## OpenCV 平滑和模糊

我很确定我们都知道模糊是什么。从视觉上来说，这就是当你的相机拍摄一张失焦的照片时会发生的情况。图像中较清晰的区域会丢失细节。这里的目标是使用低通滤波器来减少图像中的噪声和细节。

实际上，这意味着图像中的每个像素都与其周围的像素亮度混合在一起。这种邻域像素的“混合”成为我们的模糊像素。

虽然这种效果在我们的照片中通常是不需要的，但实际上在执行图像处理任务时，**非常有用**。其实平滑模糊是*计算机视觉和图像处理中最常见的预处理步骤*之一。

例如，我们可以看到在 PyImageSearch 博客上构建[简单文档扫描仪](https://pyimagesearch.com/2014/09/01/build-kick-ass-mobile-document-scanner-just-5-minutes/)时应用了模糊。当测量从一个物体到我们的相机的[距离](https://pyimagesearch.com/2015/01/19/find-distance-camera-objectmarker-using-python-opencv/)时，我们也应用平滑来帮助我们找到我们的标记。在这两个例子中，图像中较小的细节被平滑掉了，我们得到了图像更多的结构方面。

正如我们将在这一系列教程中看到的，如果图像首先被平滑或模糊，许多图像处理和计算机视觉功能，如阈值处理和边缘检测，会表现得更好。

### 为什么平滑和模糊是如此重要的预处理操作？

平滑和模糊是计算机视觉和图像处理中最重要的预处理步骤之一。通过在应用诸如[边缘检测](https://pyimagesearch.com/2021/05/12/opencv-edge-detection-cv2-canny/)或[阈值](https://pyimagesearch.com/2021/04/28/opencv-thresholding-cv2-threshold/)等技术之前平滑图像，我们能够减少高频内容的数量，例如噪声和边缘（即图像的“细节”）。

虽然这听起来可能有违直觉，但通过减少图像中的细节，我们可以更容易地找到我们感兴趣的对象。

此外，这使我们能够专注于图像中更大的结构对象。

在本课的剩余部分，我们将讨论您在自己的项目中经常使用的四个主要平滑和模糊选项：

- 简单平均模糊
- 高斯模糊
- 中值滤波
- 双边过滤

让我们开始吧。

### 配置您的开发环境

要遵循这个指南，您需要在您的系统上安装 OpenCV 库。

幸运的是，OpenCV 可以通过 pip 安装：

```py
$ pip install opencv-contrib-python
```

**如果你需要帮助为 OpenCV 配置开发环境，我强烈推荐阅读我的** [**pip 安装 OpenCV 指南**](https://pyimagesearch.com/2018/09/19/pip-install-opencv/)——它将在几分钟内让你启动并运行。

### 在配置开发环境时遇到了问题？

说了这么多，你是：

- 时间紧迫？
- 了解你雇主的行政锁定系统？
- 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
- 准备好在您的 Windows、macOS 或 Linux 系统上运行代码了吗？

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是预先配置的，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

### 项目结构

在我们学习如何用 OpenCV 应用模糊之前，让我们先回顾一下我们的项目目录结构。

首先访问本教程的 **“下载”** 部分，检索源代码和示例图像：

```py
$ tree . --dirsfirst
.
├── adrian.png
├── bilateral.py
└── blurring.py

0 directories, 3 files
```

我们的第一个脚本，`blurring.py`，将向您展示如何使用 OpenCV 将平均模糊、高斯模糊和中值模糊应用于图像（`adrian.png`）。

第二个 Python 脚本`bilateral.py`，将演示如何使用 OpenCV 对我们的输入图像应用双边模糊。

### 平均模糊（`cv2.blur`）

我们要探索的第一个模糊方法是平均。

平均滤镜的功能与您想象的完全一样，即获取中心像素周围的像素区域，对所有这些像素进行平均，并用平均值替换中心像素。

通过取像素周围区域的平均值，我们对其进行平滑，并用其局部邻域的值替换它。这使我们能够简单地依靠平均值来减少噪声和细节层次。

还记得我们讨论过的[内核和卷积](https://pyimagesearch.com/2016/07/25/convolutions-with-opencv-and-python/)吗？事实证明，我们不仅可以将内核用于边缘检测和梯度，还可以用于平均！

为了完成我们的平均模糊，我们实际上会用一个`M \times N`的归一化滤波器来卷积我们的图像，其中`M`和`N`都是**奇数整数**。

对于输入图像中的每个像素，这个内核将从左到右、从上到下滑动。然后，位于内核中心的像素（因此我们必须使用奇数，否则就不会有真正的“中心”）被设置为周围所有其他像素的平均。

让我们继续定义一个`3 \times 3`的平均内核，它可以用 3 像素半径来模糊中心像素：

```
K = 1/9 * [[1, 1, 1],
           [1, 1, 1],
           [1, 1, 1]]
```

注意内核矩阵的每一项是如何被**均匀加权的**——**我们给内核中的所有像素以相等的权重。**另一种方法是给像素不同的权重，其中离中心像素越远的像素对平均值的贡献越小；我们将在本课的**高斯模糊**部分讨论这种平滑方法。

我们也可以定义一个`5 \times 5`的平均内核：

```
K = 1/25 * [[1, 1, 1, 1, 1],
            [1, 1, 1, 1, 1],
            [1, 1, 1, 1, 1],
            [1, 1, 1, 1, 1],
            [1, 1, 1, 1, 1]]
```

这个内核考虑了更多的平均像素，并且会使图像比`3 \times 3`内核更加模糊，因为内核覆盖了图像更多的区域。

因此，这给我们带来了一个重要的规则：**随着内核大小的增加，图像模糊的程度也会增加。**

简单地说：你的平滑内核越大，你的图像看起来就越模糊。

为了研究这个概念，让我们探索一些代码。打开项目目录结构中的`blurring.py`文件，让我们开始工作：

```py
# import the necessary packages
import argparse
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--image", type=str, default="adrian.png",
	help="path to input image")
args = vars(ap.parse_args())
```

**第 2 行和第 3 行**导入我们需要的包，而**第 6-9 行**解析我们的命令行参数。

我们只需要一个参数`--image`，它是我们希望对其应用平滑和模糊的磁盘上的输入图像的路径。默认情况下，我们将这个参数设置为`adrian.png`。

现在让我们从磁盘加载输入图像：

```py
# load the image, display it to our screen, and initialize a list of
# kernel sizes (so we can evaluate the relationship between kernel
# size and amount of blurring)
image = cv2.imread(args["image"])
cv2.imshow("Original", image)
kernelSizes = [(3, 3), (9, 9), (15, 15)]

# loop over the kernel sizes
for (kX, kY) in kernelSizes:
	# apply an "average" blur to the image using the current kernel
	# size
	blurred = cv2.blur(image, (kX, kY))
	cv2.imshow("Average ({}, {})".format(kX, kY), blurred)
	cv2.waitKey(0)
```

**第 14 行和第 15 行**从磁盘加载我们的输入`image`并显示到我们的屏幕上。

然后，我们在**第 16 行**上定义了一个`kernelSizes`列表——这些内核的大小逐渐增加，这样我们就可以直观地看到内核大小对输出图像的影响。

从那里，我们开始在第 19 行**上循环每个内核大小。**

为了平均模糊图像，我们使用`cv2.blur`函数。这个函数需要两个参数：我们想要模糊的图像和内核的大小。

正如第 22-24 行所示，我们通过增加内核大小来模糊我们的图像。我们的内核变得越大，我们的图像就越模糊。

当您运行该脚本时，您将在应用`cv2.blur`函数后收到以下输出：

在左上角，我们有我们的原始输入图像。在右上角，我们用`3 \times 3`内核对其进行了模糊处理。图像在这一点上只是稍微模糊，唯一明显的模糊区域是面部区域。然而，当我们达到`9 \times 9`和`15 \times 15`的内核大小时，图像变得几乎无法识别。

同样，随着内核大小的增加，你的图像会变得越来越模糊。这很容易导致图像中重要结构物体的边缘丢失。在开发自己的计算机视觉应用时，选择合适的平滑量是非常关键的。

虽然平均平滑很容易理解，但它也对内核区域内的每个像素进行了平均加权——这样做很容易使我们的图像过度模糊，并错过重要的边缘。我们可以通过应用高斯模糊来解决这个问题。

### 高斯模糊（`cv2.GaussianBlur`）

接下来，我们将回顾高斯模糊。**高斯模糊**类似于平均模糊，但我们现在使用的不是简单的平均值，而是加权平均值，其中靠近中心像素的邻域像素对平均值的贡献更大。

顾名思义，高斯平滑用于去除近似遵循高斯分布的噪声。

最终结果是，我们的图像不那么模糊，但比使用上一节讨论的平均方法更“自然模糊”。此外，基于这种加权，与平均平滑相比，我们将能够在图像中保留更多的边缘。

就像平均模糊一样，高斯平滑也使用`M \times N`的内核，其中`M`和`N`都是奇数整数。

然而，由于我们是根据像素与中心像素的距离来加权像素，所以我们需要一个等式来构造我们的内核。一个方向上的高斯函数的等式为：

```
G(x) = (1 / sqrt(2 * pi * sigma)) * e^(-x^2 / (2 * sigma^2))
```

然后，将这个方程扩展到两个方向就变得很简单了，一个方向是 x 轴，另一个方向是 y 轴：

```
G(x, y) = (1 / (2 * pi * sigma)) * e^(-(x^2 + y^2) / (2 * sigma^2))
```

其中`x`和`y`是到内核水平和垂直中心的距离，`sigma`是高斯内核的标准差。

同样，正如我们将在下面的代码中看到的，当我们的内核大小增加时，应用于输出图像的模糊量也会增加。然而，与简单的平均平滑相比，模糊会显得更加“自然”，并且会更好地保留图像中的边缘：

```py
# close all windows to cleanup the screen
cv2.destroyAllWindows()
cv2.imshow("Original", image)

# loop over the kernel sizes again
for (kX, kY) in kernelSizes:
	# apply a "Gaussian" blur to the image
	blurred = cv2.GaussianBlur(image, (kX, kY), 0)
	cv2.imshow("Gaussian ({}, {})".format(kX, kY), blurred)
	cv2.waitKey(0)
```

**第 27 行和第 28 行**简单地关闭所有打开的窗口，显示我们的原始图像作为参考点。

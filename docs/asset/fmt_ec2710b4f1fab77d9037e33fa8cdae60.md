
# 训练自定义 dlib 形状预测器

> 原文：<https://pyimagesearch.com/2019/12/16/training-a-custom-dlib-shape-predictor/>

在本教程中，您将学习如何训练您自己的自定义 dlib 形状预测器。然后，您将学习如何使用经过培训的 dlib 形状预测器，并使用它来预测输入图像和实时视频流上的地标。

今天开始一个全新的两部分系列**用 dlib:** 训练自定义形状预测器

1. **第 1 部分:**训练自定义 dlib 形状预测器（今天的教程）
2. **第 2 部分:**调整 dlib 形状预测超参数以平衡速度、精度和模型大小（下周的教程）

**形状预测器**，也称为**标志预测器**，用于预测给定“形状”的关键 *(x，y)*-坐标。

最常见、最著名的形状预测器是 dlib 的面部标志预测器，用于定位个人面部结构，包括：

* 眼睛
* 眉毛
* 鼻子
* 嘴唇/嘴
* 下颌的轮廓

面部标志用于[面部对齐](https://pyimagesearch.com/2017/05/22/face-alignment-with-opencv-and-python/)（一种提高面部识别准确性的方法），建立一个[“睡意检测器”来检测疲劳、困倦的驾驶员](https://pyimagesearch.com/2017/05/08/drowsiness-detection-opencv/)，面部交换，虚拟改造应用，*等等。*

然而，仅仅因为面部标志是最流行的形状预测器，并不意味着我们不能训练一个形状预测器来定位图像中的其他形状！

例如，您可以使用形状预测器来：

* 在构建基于[计算机视觉的文档扫描仪](https://pyimagesearch.com/2014/09/01/build-kick-ass-mobile-document-scanner-just-5-minutes/)时自动定位一张纸的四个角。
* 检测人体的关键、结构关节（脚、膝、肘等）。
* 构建 AR/VR 应用时，将指尖本地化。

今天，我们将更详细地探讨形状预测器，包括如何使用 dlib 库训练您自己的自定义形状预测器。

**要学习如何训练自己的 dlib 形状预测器，*继续阅读！***

## 调整自定义 dlib 形状预测器

在本教程的第一部分，我们将简要讨论什么是形状/标志预测器，以及如何使用它们来预测结构对象上的特定位置。

从那里，我们将回顾 iBUG 300-W 数据集，这是一个用于训练形状预测器的常见数据集，形状预测器用于定位人脸上的特定位置（即，**面部标志**）。

然后，我将向您展示如何训练您自己的自定义 dlib 形状预测器，从而得到一个可以平衡速度、准确性和模型大小的模型。

最后，我们将测试我们的形状预测器，并将其应用于一组输入图像/视频流，证明我们的形状预测器能够实时运行。

我们将讨论后续步骤来结束本教程。

### 什么是形状/地标预测？

**Figure 1:** Training a custom dlib shape predictor on facial landmarks（[image source](http://www.csc.kth.se/~vahidk/face_ert.html)）。

形状/标志预测器用于在输入“形状”上定位特定的 *(x，y)*-坐标。术语“形状”是任意的，**但是它被认为是*结构性的。***

结构形状的例子包括：

* 表面
* 手
* 手指
* 脚趾
* 等等。

例如，脸有各种不同的形状和大小，它们都有共同的结构特征——眼睛在鼻子上面，鼻子在嘴巴上面，等等。

**形状/标志预测器的目标是利用这种结构知识，并给出足够的训练数据，*学习如何自动预测这些结构的位置。***

### 形状/地标预测器如何工作？

**Figure 2:** How do shape/landmark predictors work? The dlib library implements a shape predictor algorithm with an ensemble of regression trees approach using the method described by [Kazemi and Sullivan in their 2014 CVPR paper](http://www.csc.kth.se/~vahidk/face_ert.html)（[image source](https://databricks.com/blog/2015/01/21/random-forests-and-boosting-in-mllib.html)）。

有多种形状预测算法。具体使用哪一种取决于：

* 您正在处理 2D 或 3D 数据
* 你需要利用深度学习
* 或者，如果传统的计算机视觉和机器学习算法就足够了

dlib 库中实现的形状预测器算法来自卡泽米和沙利文 2014 年的 CVPR 论文，*[用回归树集合进行 1 毫秒人脸对齐](http://www.csc.kth.se/~vahidk/face_ert.html)。*

为了估计界标位置，算法：

* 检查一组稀疏的输入像素强度（即输入模型的“特征”）
* 将特征传递到回归树集合（ERT）中
* 细化预测位置，通过一系列回归变量提高准确性

最终的结果是一个可以超实时运行的形状预测器！

关于里程碑式预测内部运作的更多细节，请务必参考卡泽米和沙利文 2014 年的出版物。

### iBUG 300-W 数据集

**Figure 3:** In this tutorial we will use the iBUG 300-W face landmark dataset to learn how to train a custom dlib shape predictor.

为了训练我们的自定义 dlib 形状预测器，我们将利用 [iBUG 300-W 数据集](https://ibug.doc.ic.ac.uk/resources/300-W/)（但是有一点变化）。

iBUG-300W 的目标是训练一个形状预测器，能够定位每个单独的面部结构，包括眼睛、眉毛、鼻子、嘴和下颌线。

数据集本身由 68 对整数值组成— **这些值是上面图 2 中描绘的面部结构的 *(x，y)*—坐标。**

为了创建 iBUG-300W 数据集，研究人员手工并费力地在总共 7764 张图像上标注了 68 个坐标中的每个。

在 iBUG-300W 上训练的模型可以预测这 68 个 *(x，y)*-坐标对中的每一个的位置，并且因此可以定位面部上的每一个位置。

这一切都很好……

但是如果我们想训练一个形状预测器来定位眼睛呢？

我们如何着手做那件事？

### 平衡形状预测模型的速度和精度

**Figure 4:** We will train a custom dlib shape/landmark predictor to recognize just eyes in this tutorial.

**让我们假设一下，你想训练一个定制的形状预测器来定位*仅仅是*眼睛的位置。**

我们有两种选择来完成这项任务：

1. 利用 dlib 的*预先训练好的*面部标志检测器来定位*所有*面部结构，然后丢弃除眼睛以外的所有定位*。*
2. 训练我们自己的*自定义* dlib 路标预测器，它返回*仅仅是*眼睛的位置。

在某些情况下，你也许能够摆脱第一种选择；然而，这里有两个问题，即关于你的**模型速度**和你的**模型尺寸。**

**模型速度：**即使你只对地标预测的*子集*感兴趣，你的模型*仍然负责*预测整个*地标集*。你不能只告诉你的模型*“哦，嘿，只要给我那些位置，不要计算其余的。”事情并不是这样的——这是一种“全有或全无”的计算。*

**模型大小：**由于你的模型需要知道如何预测*所有被训练的*地标位置，因此它需要存储关于如何预测这些位置的量化信息。它需要存储的信息越多，你的模型就越大。

**把你的 shape predictor 模型尺寸想象成一张购物清单**——在 20 件商品的清单中，你可能只需要*鸡蛋和一加仑牛奶*，但是如果你去商店，你将会购买*清单上的所有*商品，因为这是你的家人希望你做的！

模型大小也是这样。

您的模型并不“关心”您只真正“需要”地标预测的子集；它被训练来预测所有这些，所以你会得到所有的回报！

**如果你只需要特定地标的*子集*，你应该考虑训练你自己的定制形状预测器**——你最终会得到一个既*更小*又*更快的模型。*

**在今天的教程中，我们将训练一个定制的 dlib 形状预测器来定位来自 iBUG 300-W 数据集中的*眼睛位置*。**

这种模型可以用在虚拟改造应用程序中，用于只涂眼线笔/睫毛膏或 T2 或 T3。它可以用在 T4 睡意检测器中，用于检测汽车方向盘后疲劳的司机。

### 配置您的 dlib 开发环境

为了完成今天的教程，您需要一个安装了以下软件包的虚拟环境：

* dlib
* OpenCV
* imutils

幸运的是，这些包都是 pip 可安装的，但是有一些先决条件，包括虚拟环境。有关其他信息，请务必遵循以下两个指南：

* **[*【安装 dlib（简易、完整指南）*](https://pyimagesearch.com/2018/01/22/install-dlib-easy-complete-guide/)**
* **[*pip 安装 opencv*](https://pyimagesearch.com/2018/09/19/pip-install-opencv/)**

pip 安装命令包括：

```py
$ workon <env-name>
$ pip install dlib
$ pip install opencv-contrib-python
$ pip install imutils
```

一旦你按照我的 [dlib](https://pyimagesearch.com/2018/01/22/install-dlib-easy-complete-guide/) 或 [OpenCV](https://pyimagesearch.com/2018/09/19/pip-install-opencv/) 安装指南安装了`virtualenv`和`virtualenvwrapper`，那么`workon`命令就变得可用。

### 下载 iBUG 300-W 数据集

在我们深入本教程之前，**现在花点时间下载 iBUG 300-W 数据集（~1.7GB）：**

[http://dlib.net/files/data/ibug_300W_large_face_landmark_dataset.tar.gz](http://dlib.net/files/data/ibug_300W_large_face_landmark_dataset.tar.gz)

你可能还想使用这篇博文的 ***【下载】*** 部分来下载源代码。

我建议将 iBug 300W 数据集放入与本教程下载相关的 zip 文件中，如下所示：

```py
$ unzip custom-dlib-shape-predictor.zip
...
$ cd custom-dlib-shape-predictor
$ mv ~/Downloads/ibug_300W_large_face_landmark_dataset.tar.gz .
$ tar -xvf ibug_300W_large_face_landmark_dataset.tar.gz
...
```

或者（即，不点击上面的超链接），在您的终端中使用`wget`直接下载数据集：

```py
$ unzip custom-dlib-shape-predictor.zip
...
$ cd custom-dlib-shape-predictor
$ wget http://dlib.net/files/data/ibug_300W_large_face_landmark_dataset.tar.gz
$ tar -xvf ibug_300W_large_face_landmark_dataset.tar.gz
...
```

从这里开始，您可以跟随教程的其余部分。

### 项目结构

假设您已经遵循了上一节中的说明，您的项目目录现在组织如下：

```py
$ tree --dirsfirst --filelimit 10
.
├── ibug_300W_large_face_landmark_dataset
│   ├── afw [1011 entries]
│   ├── helen
│   │   ├── testset [990 entries]
│   │   └── trainset [6000 entries]
│   ├── ibug [405 entries]
│   ├── image_metadata_stylesheet.xsl
│   ├── labels_ibug_300W.xml
│   ├── labels_ibug_300W_test.xml
│   ├── labels_ibug_300W_train.xml
│   └── lfpw
│       ├── testset [672 entries]
│       └── trainset [2433 entries]
├── ibug_300W_large_face_landmark_dataset.tar.gz
├── eye_predictor.dat
├── parse_xml.py
├── train_shape_predictor.py
├── evaluate_shape_predictor.py
└── predict_eyes.py

9 directories, 10 files
```

iBug 300-W 数据集在`ibug_300W_large_face_landmark_dataset/`目录中提取。我们将按此顺序回顾以下 Python 脚本：

1. `parse_xml.py`：解析训练/测试 XML 数据集文件以获得**只看得见的**地标坐标。
2. `train_shape_predictor.py`：接受解析后的 XML 文件，用 dlib 训练我们的形状预测器。
3. `evaluate_shape_predictor.py`：计算我们定制的形状预测器的平均误差（MAE）。
4. `predict_eyes.py`：使用我们定制的 dlib 形状预测器进行形状预测，该预测器经过训练，仅识别眼睛标志。

在下一节中，我们将从检查输入 XML 文件开始。

### 了解 iBUG-300W XML 文件结构

我们将使用 iBUG-300W 来训练我们的形状预测器；然而，我们有一个小问题：

iBUG-300W 为数据集中的所有面部结构（即眉毛、眼睛、鼻子、嘴和下颌线）提供 *(x，y)*-坐标对***…***

**…然而，我们想在*只训练眼睛的形状预测器！***

那我们怎么做？

我们会找到另一个不包含我们不关心的面部结构的数据集吗？

手动打开训练文件并删除我们不需要的面部结构的坐标对？

干脆放弃，拿着我们的球，回家？

**当然不是！**

我们是程序员和工程师——我们所需要的只是一些基本的文件解析，以创建一个新的训练文件，该文件只包括眼睛坐标。

为了理解我们如何做到这一点，让我们首先通过检查`labels_ibug_300W_train.xml`训练文件来考虑如何在 iBUG-300W 数据集中注释面部标志：

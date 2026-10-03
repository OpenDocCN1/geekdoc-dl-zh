

# 使用 Keras、TensorFlow 和深度学习的 R-CNN 对象检测

> 原文：<https://pyimagesearch.com/2020/07/13/r-cnn-object-detection-with-keras-tensorflow-and-deep-learning/>

在本教程中，您将学习如何使用 Keras、TensorFlow 和深度学习来构建 R-CNN 对象检测器。

**今天的教程是我们关于深度学习和物体检测的 4 部分系列的最后一部分：**

- **第一部分：** *[用 Keras、TensorFlow、OpenCV](https://pyimagesearch.com/2020/06/22/turning-any-cnn-image-classifier-into-an-object-detector-with-keras-tensorflow-and-opencv/)* 把任何 CNN 图像分类器变成物体检测器
- **第二部分：** *[OpenCV 选择性搜索对象检测](https://pyimagesearch.com/2020/06/29/opencv-selective-search-for-object-detection/)*
- **第三部分：** *[用 OpenCV、Keras 和 TensorFlow](https://pyimagesearch.com/2020/07/06/region-proposal-object-detection-with-opencv-keras-and-tensorflow/)* 进行物体检测的区域建议
- **第四部分：** *用 Keras 和 TensorFlow 进行 R-CNN 物体检测*（今日教程）

上周，您学习了如何使用区域建议和选择性搜索来取代图像金字塔和滑动窗口的传统计算机视觉对象检测管道：

1. 使用选择性搜索，我们生成了候选区域（称为“建议”），这些区域中的*可能会包含一个感兴趣的对象。*
2. 这些提议被传递给预先训练好的 CNN，以获得实际的分类。
3. 然后，我们通过应用置信度过滤和非极大值抑制来处理结果。

**我们的方法运行得很好，但也带来了一些问题：**

> 如果我们想在我们自己的定制数据集上训练一个对象检测网络会怎么样？
>
> 我们如何使用选择性搜索来训练网络？
>
> 使用选择性搜索将如何改变我们的物体检测推理脚本？

事实上，这些问题与 Girshick 等人在他们开创性的深度学习对象检测论文 *[丰富的特征层次用于精确的对象检测和语义分割](https://arxiv.org/abs/1311.2524)* 中不得不考虑的问题相同。

这些问题都将在今天的教程中得到回答——当你读完它时，你将拥有一个功能完整的 R-CNN，类似于 Girshick 等人实现的那个（但被简化了）！

**要了解如何使用 Keras 和 TensorFlow 构建 R-CNN 对象检测器，*继续阅读。***

## 使用 Keras、TensorFlow 和深度学习的 R-CNN 对象检测

今天关于使用 Keras 和 TensorFlow 构建 R-CNN 对象检测器的教程是我们关于深度学习对象检测器系列中最长的教程。

我建议你相应地安排好你的时间——你可能需要 40 到 60 分钟来完整地阅读这篇教程。慢慢来，因为博文中有许多细节和细微差别（不要害怕阅读教程 2-3 遍，以确保你完全理解它）。

我们将从讨论使用 Keras 和 TensorFlow 实现 R-CNN 对象检测器所需的步骤开始我们的教程。

从那里，我们将回顾我们今天在这里使用的示例对象检测数据集。

接下来，我们将实现我们的配置文件以及一个助手实用函数，该函数用于通过 Union（IoU）上的[交集来计算对象检测精度](https://pyimagesearch.com/2016/11/07/intersection-over-union-iou-for-object-detection/)。

然后，我们将通过应用选择性搜索来构建我们的对象检测数据集。

选择性搜索，以及一点后处理逻辑，将使我们能够识别输入图像中的区域，这些区域中*包含*而*不包含*潜在的感兴趣对象。

我们将这些区域用作我们的训练数据，微调 MobileNet（在 ImageNet 上预先训练）来分类和识别我们数据集中的对象。

最后，我们将实现一个 Python 脚本，通过对输入图像应用选择性搜索，对选择性搜索生成的区域建议进行分类，然后将输出的 R-CNN 对象检测结果显示到我们的屏幕上，该脚本可用于推断/预测。

我们开始吧！

### 使用 Keras 和 TensorFlow 实现 R-CNN 对象检测器的步骤

实现 R-CNN 对象检测器是一个有点复杂的多步骤过程。

**如果您还没有，请确保您已经阅读了本系列之前的教程，以确保您已经掌握了适当的知识和先决条件：**

1. *[用 Keras、TensorFlow、OpenCV](https://pyimagesearch.com/2020/06/22/turning-any-cnn-image-classifier-into-an-object-detector-with-keras-tensorflow-and-opencv/)* 把任何 CNN 图像分类器变成物体检测器
2. *OpenCV 选择性搜索对象检测*
3. *[使用 OpenCV、Keras 和 TensorFlow](https://pyimagesearch.com/2020/07/06/region-proposal-object-detection-with-opencv-keras-and-tensorflow/)* 进行对象检测的区域建议

我假设你对选择性搜索是如何工作的，如何在对象检测管道中使用区域建议，以及如何微调网络有一定的了解。

也就是说，下面你可以看到我们实施 R-CNN 目标检测器的 6 个步骤：

1. **步骤 #1：** 使用选择性搜索建立对象检测数据集
2. **步骤 #2：** 微调用于对象检测的分类网络（最初在 ImageNet 上训练）
3. **步骤 #3：** 创建一个对象检测推理脚本，该脚本利用选择性搜索来建议*可能*包含我们想要检测的对象的区域
4. **步骤 #4：** 使用我们的微调网络对通过选择性搜索提出的每个区域进行分类
5. **步骤 #5：** 应用非最大值抑制来抑制弱的重叠边界框
6. **步骤 #6：** 返回最终的物体检测结果

正如我前面已经提到的，本教程很复杂，涵盖了许多细微的细节。

**因此，如果您需要反复查看以确保您理解我们的 R-CNN 对象检测实现，请不要对自己太苛刻。**

记住这一点，让我们继续审查我们的 R-CNN 项目结构。

### 我们的目标检测数据集

如图 2 所示，我们将训练一个 R-CNN 物体检测器来检测输入图像中的浣熊。

这个数据集包含 **200 张图像**和 **217 只浣熊**（一些图像包含不止一只浣熊）。

这个数据集最初是由受人尊敬的数据科学家 Dat Tran 策划的。

浣熊数据集的 GitHub 存储库可以在这里找到；然而，**为了方便起见，我将数据集包含在与本教程相关的*“下载”*中。**

如果您还没有，请确保使用这篇博客文章的 ***“下载”*** 部分来下载浣熊数据集和 Python 源代码，以便您能够完成本教程的其余部分。

### 配置您的开发环境

要针对本教程配置您的系统，我建议您遵循以下任一教程：

- [*如何在 Ubuntu 上安装 TensorFlow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)
- [*如何在 macOS 上安装 TensorFlow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)

这两个教程都将帮助您在一个方便的 Python 虚拟环境中，用这篇博文所需的所有软件来配置您的系统。

请注意 [PyImageSearch 不推荐也不支持 CV/DL 项目](https://pyimagesearch.com/faqs/single-faq/can-you-help-me-do-___-on-windows/)的窗口。

### 项目结构

如果您还没有，请使用 ***“下载”*** 部分来获取今天教程的代码和数据集。

在里面，您会发现以下内容：

```py
$ tree --dirsfirst --filelimit 10
.
├── dataset
│   ├── no_raccoon [2200 entries]
│   └── raccoon [1560 entries]
├── images
│   ├── raccoon_01.jpg
│   ├── raccoon_02.jpg
│   └── raccoon_03.jpg
├── pyimagesearch
│   ├── __init__.py
│   ├── config.py
│   ├── iou.py
│   └── nms.py
├── raccoons
│   ├── annotations [200 entries]
│   └── images [200 entries]
├── build_dataset.py
├── detect_object_rcnn.py
├── fine_tune_rcnn.py
├── label_encoder.pickle
├── plot.png
└── raccoon_detector.h5

8 directories, 13 files
```

### 实现我们的对象检测配置文件

在我们深入项目之前，让我们首先实现一个存储关键常量和设置的配置文件，我们将在多个 Python 脚本中使用它。

打开`pyimagesearch`模块中的`config.py`文件，插入以下代码：

```py
# import the necessary packages
import os

# define the base path to the *original* input dataset and then use
# the base path to derive the image and annotations directories
ORIG_BASE_PATH = "raccoons"
ORIG_IMAGES = os.path.sep.join([ORIG_BASE_PATH, "images"])
ORIG_ANNOTS = os.path.sep.join([ORIG_BASE_PATH, "annotations"])
```

我们首先在第 6-8 行定义到原始浣熊数据集图像和对象检测注释（即，边界框信息）的路径。

接下来，我们定义即将构建的数据集的路径：

```py
# define the base path to the *new* dataset after running our dataset
# builder scripts and then use the base path to derive the paths to
# our output class label directories
BASE_PATH = "dataset"
POSITVE_PATH = os.path.sep.join([BASE_PATH, "raccoon"])
NEGATIVE_PATH = os.path.sep.join([BASE_PATH, "no_raccoon"])
```

```py
# define the number of max proposals used when running selective
# search for (1) gathering training data and (2) performing inference
MAX_PROPOSALS = 2000
MAX_PROPOSALS_INFER = 200
```

然后设置构建数据集时要使用的正负区域的最大数量：

```py
# define the maximum number of positive and negative images to be
# generated from each image
MAX_POSITIVE = 30
MAX_NEGATIVE = 10
```

最后，我们总结了特定于模型的常数：

```py
# initialize the input dimensions to the network
INPUT_DIMS = (224, 224)

# define the path to the output model and label binarizer
MODEL_PATH = "raccoon_detector.h5"
ENCODER_PATH = "label_encoder.pickle"

# define the minimum probability required for a positive prediction
# (used to filter out false-positive predictions)
MIN_PROBA = 0.99
```

第 28 行为我们的分类网络（MobileNet，在 ImageNet 上预先训练）设置输入空间维度。

然后我们定义输出文件路径到我们的浣熊分类器和标签编码器（第 31 和 32 行）。

在推断过程中（用于滤除假阳性检测）阳性预测所需的最小概率在第 36 行上设置为 99%。

### 用并集交集（IoU）测量目标检测精度

为了衡量我们的对象检测器在预测边界框方面做得有多好，我们将使用并集上的交集（IoU）度量。

IoU 方法计算*预测*边界框和*地面实况*边界框之间重叠面积与联合面积的比率：

检查这个等式，可以看到交集除以并集就是一个简单的比率：

- 在分子中，我们计算预测边界框和真实边界框之间的重叠区域的**面积**。
- 分母是并集的**面积**，或者更简单地说，是由预测边界框和真实边界框*包围的区域。*
- 将重叠的面积除以并集的面积得到我们的最终分数—*交并比*（因此得名）。

我们将使用 IoU 来衡量对象检测的准确性，包括给定的选择性搜索建议与真实边界框的重叠程度（这在我们为训练数据生成正面和负面示例时非常有用）。

如果你有兴趣了解更多关于 IoU 的知识，一定要参考我的教程，*[交集超过并集（IoU）用于对象检测](https://pyimagesearch.com/2016/11/07/intersection-over-union-iou-for-object-detection/)*。

否则，现在让我们简要回顾一下我们的 IoU 实现——打开`pyimagesearch`目录中的`iou.py`文件，并插入以下代码：

```py
def compute_iou(boxA, boxB):
    # determine the (x, y)-coordinates of the intersection rectangle
    xA = max(boxA[0], boxB[0])
    yA = max(boxA[1], boxB[1])
    xB = min(boxA[2], boxB[2])
    yB = min(boxA[3], boxB[3])

    # compute the area of intersection rectangle
    interArea = max(0, xB - xA + 1) * max(0, yB - yA + 1)

    # compute the area of both the prediction and ground-truth
    # rectangles
    boxAArea = (boxA[2] - boxA[0] + 1) * (boxA[3] - boxA[1] + 1)
    boxBArea = (boxB[2] - boxB[0] + 1) * (boxB[3] - boxB[1] + 1)

    # compute the intersection over union by taking the intersection
    # area and dividing it by the sum of prediction + ground-truth
    # areas - the intersection area
    iou = interArea / float(boxAArea + boxBArea - interArea)

    # return the intersection over union value
    return iou
```

`compute_iou`函数接受两个参数`boxA`和`boxB`，这两个参数是我们试图计算联合交集（IoU）的基础事实和预测边界框。就我们的计算而言，参数的顺序并不重要。

在里面，我们开始计算右上角和左下角的 *(x, y)*——边界框的坐标（第 3-6 行）。

使用边界框坐标，我们计算边界框的交集（重叠区域）（第 9 行）。这个值是 IoU 公式的*分子*。

为了确定*分母*，我们需要导出预测边界框和真实边界框的面积（第 13 行和第 14 行）。

然后通过将交集面积（*分子*）除以两个边界框的并集面积（*分母*），小心减去交集面积（否则交集面积将被加倍计算），可以在第 19 行上计算交集。

第 22 行返回 IoU 结果。

### 实现我们的对象检测数据集构建器脚本

在我们可以创建我们的 R-CNN 对象检测器之前，**我们首先需要构建我们的数据集**，完成我们今天教程的六个步骤列表中的**步骤 #1**。

**我们的** `build_dataset.py` **剧本将：**

1. 接受我们的输入`raccoons`数据集
2. 遍历数据集中的所有图像
   - 2a. 加载给定的输入图像
   - 2b. 加载并解析输入图像中任何浣熊的边界框坐标


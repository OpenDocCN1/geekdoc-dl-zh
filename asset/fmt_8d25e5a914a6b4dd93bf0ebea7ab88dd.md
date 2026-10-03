
# 目标识别模型

## R-CNN

`R-CNN` 是将 CNN 成功应用于目标检测、目标定位和目标分割问题的首批大型应用之一，由 Ross Girshick 等人在论文²中描述。他们提出的 `R-CNN` 模型包含以下模块：

- **`Region proposal`**：这是第一个模块，生成并提取与类别无关的区域提议。例如：候选边界框。
- **`Feature extractor`**：这是第二个模块，顾名思义，它从每个候选区域中提取特征。例如：使用深度 CNN。
- **`Classifier`**：这是第三个模块，顾名思义，它将特征分类为已知类别之一。例如：线性支持向量机分类器模型。

该模型的架构取自上述论文，总结如下：

![](img/Figure-10.6.jpg)

`Figure 10.6:` R-CNN 模型架构

## Fast R-CNN

`Fast R-CNN` 由 Ross Girshick 在 2015 年的论文³《Fast R-CNN》中提出，作为对 `R-CNN` 以下局限性的扩展：

- `R-CNN` 涉及三个独立模型的准备和操作，因此该技术的训练过程是多阶段流水线。
- `R-CNN` 中的训练成本高昂，因为在每张图像的众多区域提议上训练深度卷积神经网络非常缓慢。
- `R-CNN` 中的目标检测速度缓慢，因为在众多区域提议上使用深度卷积神经网络进行预测非常缓慢。

该模型的架构取自上述论文，总结如下：

![](img/Figure-10.7.jpg)

`Figure 10.7:` Fast R-CNN 模型架构

正如我们在 Fast R-CNN 架构图中所见，该模型以一组区域提议的照片作为输入。这组区域提议随后通过一个深度 CNN 传递，这里使用预训练的 CNN（例如 `VGG-16`）来提取特征。这个深度 CNN 的末端是一个自定义层，用于提取给定输入候选区域的特定特征。这个自定义层被称为**感兴趣区域（Region-of-Interest, RoI）**池化。在此之后，全连接层解释 CNN 的输出，并将其分叉为两个输出。一个输出通过 `SoftMax` 层用于类别预测，另一个输出则与线性输出一起用于边界框。对于给定照片中的每个感兴趣区域，整个过程会重复多次。

## Faster R-CNN

`Faster R-CNN` 由 Shaoqing Ren 等人于 2016 年在一篇题为 "Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks" 的论文⁴中提出，其训练和检测速度均有提升。他们提出的 `Faster R-CNN` 模型包含以下模块：

- **区域提议网络（Region Proposal Network）**：这是第一个模块，包含用于提议区域以及考虑区域内目标类型的 CNN。
- **Fast R-CNN**：这是第二个模块，顾名思义，它使用 CNN 从提议区域中提取特征，并可以输出边界框以及类别标签。

第一个模块，即区域提议网络，充当第二个模块（即 Fast R-CNN 网络）的注意力机制。该模型的架构摘自上述论文，总结如下：

![](img/Figure-10.8.jpg)

**图 10.8：** Faster R-CNN 模型架构

### YOLO 模型家族

YOLO 方法家族是另一种流行的目标识别模型家族，由 Joseph Redmon 等人开发。它代表 `You Only Look Once`（你只看一眼）。YOLO 模型家族实现了实时目标检测，因此比 R-CNN 模型快得多。YOLO 模型家族包括 YOLO、YOLOv2 和 YOLOv3 等技术。让我们逐一了解：

**YOLO：** YOLO 模型是将 CNN 应用于目标检测问题最快速且最成功的应用之一，由 Joseph Redmon 等人在论文⁵中描述。YOLO 方法采用端到端训练的单一神经网络。训练后的神经网络以照片作为输入，直接预测边界框及其类别标签。这种技术相对较快，运行速度为每秒 45 帧，最高可达每秒 155 帧。与 R-CNN 相比，该技术的缺点之一是它的预测误差较低，即存在更多的定位误差。

YOLO 模型的工作方式是将输入图像分割成网格单元。每个单元负责预测一个边界框及其类别标签。如果边界框的中心落在该单元内，则进行此预测。例如，一幅图像可能被划分为 7×7 的网格。如果网格中的每个单元预测 2 个边界框，则输出将为 94 个提议的边界框预测。YOLO 模型所做预测的总结摘自上述论文，如下所示：

![](img/Figure-10.9.jpg)

**图 10.9：** YOLO 所做预测的总结

**YOLOv2 和 YOLOv3**：为了进一步提升 YOLO 模型的性能，Joseph Redmon 和 Ali Farhadi 在他们题为 `YOLO9000: Better, Faster, Stronger` 的论文⁶中提出了 YOLOv2 模型。该模型被称为 YOLOv2，但由于它并行地在两个目标识别数据集上训练，并且能够预测 9000 个目标类别，因此得名 `YOLO9000`。它使用了批归一化、高分辨率输入图像、锚框（如 Faster R-CNN 中所用）以及具有实用形状和大小的预定义边界框。

以下是上述论文中预测边界框位置和形状时所选用的表示方法的示例：

![](img/Figure-10.10.jpg)

**图 10.10：** 预测边界框位置和形状时所选用的表示方法示例

YOLOv3 模型有一些相当小的改进。它由 Joseph Redmon 和 Ali Farhadi 在他们题为 `YOLOv3: An Incremental Improvement` 的论文⁷中提出。

# 使用 Python 中的 CNN 进行图像分类

在这里，我们将使用 Python 编程语言创建一个基于 CNN 的图像分类器。该图像分类器用于区分输入图像属于哪个类别或类别。为此，我们将使用 Keras 深度学习库，这是一个高级神经网络 API，用 Python 编写，能够在 TensorFlow、CNTK 或 Theano 之上运行。你可以在 [`keras.io/`](https://keras.io/) 了解更多关于 Keras 的信息。要在你的计算机系统上安装 Keras，请使用以下命令：

```
pip install keras
```

如果使用 `conda` 安装，命令如下：

```
conda install –c conda-forge keras
```

为了训练和测试图像数据集，我们将使用猫狗数据集，你可以从 [`www.kaggle.com/c/dogs-vs-cats/data`](https://www.kaggle.com/c/dogs-vs-cats/data) 下载。

```
# 导入所需的库和包。
from keras.models import Sequential
from keras.layers import Conv2D
from keras.layers import MaxPooling2D
from keras.layers import Flatten
from keras.layers import Dense
from keras.layers import Activation
```

```
# 使用 keras 的 Sequential 类初始化 CNN。
Image_Classifier = Sequential()
```

```
# 添加第一个卷积层。
Image_Classifier.add(Conv2D(filters=32,kernel_size=(3, 3), input_shape = (64, 64, 3), activation = 'relu'))
```

让我们理解之前在卷积层中传递的参数的作用：

- `filters`：表示特征检测器的数量。
- `kernel_size`：表示特征检测器的形状。例如，`(3, 3)` 代表一个矩阵。
- `input_shape`：将标准化输入图像的大小。
- `activation`：表示用于引入非线性的激活函数。这里我们将使用 ReLU 激活函数。

```
# 添加池化层。
Image_classifier.add(MaxPooling2D(pool_size = (2, 2)))
```

参数 `pool_size` 表示池化窗口的形状：

```
# 添加展平层，将数据转换为 1 维数组。
Image_classifier.add(Flatten())
```

```
# 添加全连接层，包含两个层：隐藏层和输出层。
Img_classifier.add(Dense(units = 128, activation = 'relu'))
Img_classifier.add(Dense(units = 1, activation = 'sigmoid'))
```

参数 `units` 表示层中的节点数：

```
# 编译我们的分类器。
Image_classifier.compile(optimizer = 'adam', loss = 'binary_crossentropy', metrics = ['accuracy'])
```

各参数的详细信息如下：

- `Optimizer`：用于降低由交叉熵计算的成本，交叉熵是衡量两个概率分布之间差异的指标。
- `Loss`：用于计算误差。
- `Metrics`：用于表示模型的效率。

```
# 使用 ImageDataGenerator 对图像进行重新缩放。
from keras.preprocessing.image import ImageDataGenerator
train_datagen = ImageDataGenerator(rescale = 1./255,shear_range = distorted, zoom_range = 0.2,horizontal_flip = True)
test_datagen = ImageDataGenerator(rescale = 1./255)
```

各参数的详细信息如下：

- `rescale`：表示重缩放因子。`rescale`参数的默认值为 none。如果值为 none 或 `0`，则不会进行重缩放；否则，数据将乘以参数中提供的值。
- `shear_range`：表示剪切强度。
- `zoom_range`：表示输入图像随机缩放的取值范围。

```
# 现在将 CNN 拟合到图像上，让分类器直接从图像所在目录的名称中识别标签。
training_set = train_datagen.flow_from_directory('D:/Dataset/train',target_size = (64, 64),batch_size = 32,class_mode = 'binary')
```

```
test_set = test_datagen.flow_from_directory('D:/Dataset/test',target_size = (64, 64),batch_size =32,class_mode = 'binary')
```

各参数的详细说明如下：

- `directory`：给出`training_set`和`test_set`的位置。
- `target_size`：表示所有输入图像将被调整到的尺寸。
- `Batch_size`：表示数据批次的大小。其默认值为 `32`。
- `Class_mode`：该参数将决定返回的标签数组类型。

```
# 训练并评估我们的分类器。
Image_classifier.fit_generator(training_set,steps_per_epoch = 4000,epochs = 15,validation_data = test_set,validation_steps = 10)
```

各参数的详细说明如下：

- `training_set`：顾名思义，表示用于训练神经网络的序列。
- `Steps_per_epoch`：该参数表示总步数。
- `epochs`：表示神经网络预测的完整周期。
- `validation_data`：顾名思义，该参数表示用于测试神经网络的序列。
- `validation_steps`：顾名思义，该参数表示从`validation_data`中产生的总步数。

```
# 通过向分类器提供测试图像来进行新的预测。
import numpy as np
```

```
from keras.preprocessing import image
```

```
test_image = image.load_img('{File file path to image}', target_size = (64, 64))
```

```
test_image = image.img_to_array(test_image)
```

```
test_image = np.expand_dims(test_image, axis = 0)
```

```
result = Image_classifier.predict(test_image)
```

```
training_set.class_indices
```

```
if result[0][0] == 1:
```

```
prediction = 'dog'
```

```
else:
```

```
prediction = 'cat'
```

```
print(prediction)
```

## 结论

在本章中，我们学习了深度学习的基础知识以及卷积神经网络（CNN），后者是最流行的深度神经网络之一。我们还使用 Python 编程语言构建了基于 CNN 的图像分类器。

我们了解到 CNN 与普通神经网络的区别在于层类型以及它们处理输入数据的方式。普通神经网络忽略输入数据的结构，在将数据输入网络进行最终处理之前，将所有输入数据转换为一维数据。而 CNN 架构在处理过程中会考虑图像的二维结构。CNN 架构的设计使其能够提取图像特有的属性。我们还学习了 CNN 的架构及其各层。从实现的角度来看，我们学习了如何使用 CNN 在 Python 编程语言中构建图像分类器。

## 习题

1. 什么是深度学习？它与机器学习有何不同？
2. 什么是卷积神经网络（CNN）？请详细解释。
3. CNN 架构中使用了哪些不同的层？
4. 卷积层在 CNN 中的作用是什么？同时解释步幅（stride）和填充（padding）的作用。
5. 哪种激活函数用于在 CNN 中增加非线性？它是如何工作的？
6. 如何使用 Python 编程语言构建基于 CNN 的图像分类器？

______________________________

1 [`arxiv.org/abs/1409.0575`](https://arxiv.org/abs/1409.0575)
2 [`arxiv.org/abs/1311.2524`](https://arxiv.org/abs/1311.2524)
3 [`arxiv.org/abs/1504.08083`](https://arxiv.org/abs/1504.08083)
4 [`arxiv.org/abs/1506.01497`](https://arxiv.org/abs/1506.01497)
5 [`arxiv.org/abs/1506.02640`](https://arxiv.org/abs/1506.02640)
6 [`arxiv.org/abs/1612.08242`](https://arxiv.org/abs/1612.08242)
7 [`arxiv.org/abs/1804.02767`](https://arxiv.org/abs/1804.02767)

# 索引

## A

声学建模 169

激活函数

关于 185

leaky ReLU 激活函数 188

线性激活函数 185

非线性激活函数 186

自适应矩估计（Adam）

关于 193

优点 193

缺点 194

自适应权重神经网络 190

调整后的 R 平方（R2） 89, 90

智能体

关于 10, 216

使用 Python 构建 220

类型 13

智能体环境

关于 16

完全的，与不完全的对比 17

确定性的，与随机的对比 17

离散的，与连续的对比 17

完全可观测的，与部分可观测的对比 17

单智能体的，与多智能体的对比 18

静态的，与动态的对比 17

智能体术语 216

凝聚层次聚类算法 107

凝聚层次聚类

树状图的作用 108

AI 智能体

关于 10

结构 12

AI 应用

使用 Python 构建 18-20

AI 应用，库

Caffe 19

Keras 19

Matplotlib 19

NLTK 19

Pandas 19

Scikit-learn 19

TensorFlow 19

AI 环境 10

ANN 框架

隐藏层 190

输入层 189

输出层 190

应用行业，人工智能（AI）

汽车 8

数字营销 8

电子商务 8

教育 7

医疗保健 7

通用人工智能（AGI）

关于 214

优势 215

人工智能（AI）

关于 2, 18, 169

应用行业 7

概念 3, 4

学习 9

需求 2, 3

## B

词袋（`BoW`）模型 51, 145

基于层次结构的平衡迭代规约聚类（`BIRCH`） 95

伯努利朴素贝叶斯 51

二元标签

用于实现朴素贝叶斯分类器 52, 53

生物神经元

关于 182

轴突 183

树突 183

胞体 183

突触 183

生物神经元网络（`BNN`） 188

`BoW` 算法

用 Python 实现 148

必要性 146-148

## C

出租车共享服务特征 9

CentOS

安装 `Python3` 23

分块 142, 143

类条件独立性 51

分类 74-76

分类器

准确率评估 80

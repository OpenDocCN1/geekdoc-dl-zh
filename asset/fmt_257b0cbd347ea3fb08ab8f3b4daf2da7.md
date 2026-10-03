

# Keras：多重输入和混合数据

> 原文：<https://pyimagesearch.com/2019/02/04/keras-multiple-inputs-and-mixed-data/>

最后更新于 2021 年 7 月 8 日。

在本教程中，您将学习如何使用 Keras 处理多输入和混合数据。您将学习如何定义一个能够接受多种输入的 Keras 架构，包括数字、分类和图像数据。然后，我们将在这种混合数据上训练单个端到端网络。

**今天是我们关于 Keras 和回归的三部分系列的最后一部分：**

1. [带 Keras 的基本回归](https://pyimagesearch.com/2019/01/21/regression-with-keras/)
2. [为回归预测训练一个 Keras CNN](https://pyimagesearch.com/2019/01/28/keras-regression-and-cnns/)
3. Keras 的多输入和混合数据（今日文章）

在这一系列的文章中，我们在*房价预测*的背景下探索了回归预测。我们使用的房价数据集不仅包括**数字和分类数据**，还包括**图像数据**——我们称多种类型的数据为**混合数据**，因为我们的模型需要能够接受多种输入（不属于同一类型）并对这些输入进行预测。

在本教程的剩余部分，您将学习如何：

1. 定义一个 Keras 模型，能够同时接受多个输入，包括数字、分类和图像数据。
2. 在**混合数据输入**上训练端到端 Keras 模型。
3. 使用多输入评估我们的模型。

**要了解有关 Keras 的多输入和混合数据的更多信息，请继续阅读！**

*【2021 年 7 月更新：添加了与一次性编码分类数据相关的问题以及学习嵌入如何帮助解决该问题的章节，尤其是在多输入网络场景中工作时的。*

## Keras：多重输入和混合数据

***2020-06-12 更新：**此博文现已兼容 TensorFlow 2+！*

在本教程的第一部分，我们将简要回顾一下混合数据的概念，以及 Keras 如何接受多个输入。从那里，我们将审查我们的房价数据集和这个项目的目录结构。

接下来，我将向您展示如何：

1. 从磁盘加载数值、分类和图像数据。
2. 对数据进行预处理，以便我们可以在此基础上训练一个网络。
3. 准备混合数据，以便将其应用于多输入 Keras 网络。

一旦我们的数据准备好了，您将学习**如何定义和训练一个多输入 Keras 模型**，该模型在一个单一的端到端网络中接受多种类型的输入数据。

最后，我们将在测试集上评估我们的多输入和混合数据模型，并将结果与我们在本系列中以前的文章进行比较。

### 什么是混合数据？

在机器学习中，混合数据是指具有多种类型的独立数据的概念。例如，让我们假设我们是在一家医院工作的机器学习工程师，开发一个能够对病人的健康状况进行分类的系统。

对于给定的患者，我们会有多种类型的输入数据，包括：

1. **数值/连续值**，如年龄、心率、血压
2. **分类值**，包括性别和种族
3. **图像数据**，如任何核磁共振、x 光等。

所有这些值构成不同的数据类型；然而，我们的机器学习模型必须能够摄取这种“混合数据”，并对其进行（准确的）预测。

当处理多种数据形式时，您会在机器学习文献中看到术语“混合数据”。开发能够处理混合数据的机器学习系统极具挑战性，因为每种数据类型可能需要单独的预处理步骤，包括缩放、归一化和特征工程。

处理混合数据仍然是一个非常开放的研究领域，并且通常在很大程度上依赖于特定的任务/最终目标。在今天的教程中，我们将使用混合数据来帮助您了解与之相关的一些挑战。

### Keras 如何接受多个输入？

Keras 能够通过其**功能 API**处理多个输入（甚至[多个输出](https://pyimagesearch.com/2018/06/04/keras-multiple-outputs-and-multiple-losses/)）。

了解更多关于 [*使用 TensorFlow 2.0 创建 Keras 模型的 3 种方法（顺序、函数和模型子类化）*](https://pyimagesearch.com/2019/10/28/3-ways-to-create-a-keras-model-with-tensorflow-2-0-sequential-functional-and-model-subclassing/) 。

与顺序 API（您几乎肯定已经通过`Sequential`类使用过）相反，函数 API 可用于定义更复杂的非顺序模型，包括：

* 多输入模型
* 多输出模型
* 多输入多输出的模型
* 有向无环图
* 具有共享层的模型

**例如，我们可以将简单的序列神经网络定义为：**

```py
model = Sequential()
model.add(Dense(8, input_shape=(10,), activation="relu"))
model.add(Dense(4, activation="relu"))
model.add(Dense(1, activation="linear"))
```

该网络是一个简单的前馈神经网络，有 10 个输入，第一个隐层有 8 个节点，第二个隐层有 4 个节点，最后一个输出层用于回归。

**我们可以使用函数 API 定义样本神经网络：**

```py
inputs = Input(shape=(10,))
x = Dense(8, activation="relu")(inputs)
x = Dense(4, activation="relu")(x)
x = Dense(1, activation="linear")(x)
model = Model(inputs, x)
```

注意我们不再依赖于`Sequential`类。

**要了解 Keras 函数 API 的强大功能，请考虑下面的代码，我们在其中创建了一个接受多个输入的模型：**

```py
# define two sets of inputs
inputA = Input(shape=(32,))
inputB = Input(shape=(128,))

# the first branch operates on the first input
x = Dense(8, activation="relu")(inputA)
x = Dense(4, activation="relu")(x)
x = Model(inputs=inputA, outputs=x)

# the second branch opreates on the second input
y = Dense(64, activation="relu")(inputB)
y = Dense(32, activation="relu")(y)
y = Dense(4, activation="relu")(y)
y = Model(inputs=inputB, outputs=y)

# combine the output of the two branches
combined = concatenate([x.output, y.output])

# apply a FC layer and then a regression prediction on the
# combined outputs
z = Dense(2, activation="relu")(combined)
z = Dense(1, activation="linear")(z)

# our model will accept the inputs of the two branches and
# then output a single value
model = Model(inputs=[x.input, y.input], outputs=z)
```

在这里，您可以看到我们为 Keras 神经网络定义了两个输入：

1. `inputA`：32 维
2. `inputB`：128 维

**第 21-23 行**使用 Keras 的功能 API 定义了一个简单的`32-8-4`网络。类似地，**第 26-29 行**定义了一个`128-64-32-4`网络。

然后*将`x`和`y`的输出在**第 32 行**上组合*。`x`和`y`的输出都是四维的，所以一旦我们把它们连接起来，我们就有了一个 8 维的向量。

然后我们在第 36 行和第 37 行应用两个完全连接的层。第一层有 2 个节点，随后是 ReLU 激活，而第二层只有一个线性激活的节点（即我们的回归预测）。

构建多输入模型的最后一步是定义一个`Model`对象，它：

1. 接受我们的两个`inputs`
2. 将`outputs`定义为最后一组 FC 层（即`z`）

如果您要使用 Keras 来可视化模型架构，它将如下所示：

[![](img/2db6dbbfa09f8e5875c3d7be8af5c633.png)](https://pyimagesearch.com/wp-content/uploads/2019/02/keras_multi_input_arch.png)

**Figure 3：** This model has two input branches that ultimately merge and produce one output. The Keras functional API allows for this type of architecture and others you can dream up.

注意我们的模型有两个不同的分支。第一个分支接受我们的 128 维输入，而第二个分支接受 32 维输入。这些分支相互独立运行，直到它们被连接在一起。从那里，从网络输出单个值。

在本教程的剩余部分，您将学习如何使用 Keras 创建多个输入网络。

### 房价数据集

[![](img/fefe37e8acce63d2c2659d64434396e1.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/keras_regression_dataset.png)

**Figure 4：** The House Prices dataset consists of both numerical/categorical data and image data. Using Keras, we’ll build a model supporting the multiple inputs and mixed data types. The result will be a Keras regression model which predicts the price/value of houses.

在这一系列帖子中，我们一直使用 Ahmed 和 Moustafa 2016 年论文中的房价数据集，[*从视觉和文本特征进行房价估计*](https://github.com/emanhamed/Houses-dataset)。

该数据集包括数据集中 535 个示例房屋中每个房屋的**数字/分类数据**以及**图像数据**。

**数字和分类属性包括：**

1. 卧室数量
2. 浴室数量
3. 面积（即平方英尺）
4. 邮政区码

**也为每个房屋提供总共四幅图像：**

1. 卧室
2. 浴室
3. 厨房
4. 房子的正面图

在本系列的第一篇文章中，您了解了如何在数字和分类数据上训练一个 Keras 回归网络。然后，上周，你学习了如何用 Keras CNN 进行回归。

**今天，我们将使用 Keras 处理多个输入和混合数据。**我们将接受数字/分类数据以及我们的图像数据到网络。将定义网络的两个分支来处理每种类型的数据。这些分支将在最后合并，以获得我们最终的房价预测。通过这种方式，我们将能够利用 Keras 来处理多个输入和混合数据。

### 获取房价数据集

要获取今天这篇文章的源代码，请使用**“下载”**部分。获得 zip 文件后，导航到下载该文件的位置，并将其解压缩：

```py
$ cd path/to/zip
$ unzip keras-multi-input.zip
$ cd keras-multi-input
```

在那里，您可以通过以下方式下载房价数据集：

```py
$ git clone https://github.com/emanhamed/Houses-dataset
```

房价数据集现在应该在`keras-multi-input`目录中，这是我们在这个项目中使用的目录。

### 配置您的开发环境

要针对本教程配置您的系统，我建议您遵循以下任一教程：

* [*如何在 Ubuntu 上安装 TensorFlow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/)
* [*如何在 macOS 上安装 TensorFlow 2.0*](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos/)

这两个教程都将帮助您在一个方便的 Python 虚拟环境中，用这篇博文所需的所有软件来配置您的系统。

请注意 [PyImageSearch 不推荐也不支持 CV/DL 项目的窗口](https://pyimagesearch.com/faqs/single-faq/can-you-help-me-do-___-on-windows/)。

### 项目结构

让我们看看今天的项目是如何组织的：

```py
$ tree --dirsfirst --filelimit 10
.
├── Houses-dataset
│   ├── Houses\ Dataset [2141 entries]
│   └── README.md
├── pyimagesearch
│   ├── __init__.py
│   ├── datasets.py
│   └── models.py
└── mixed_training.py

3 directories, 5 files
```

`Houses-dataset`文件夹包含我们在本系列中使用的房价数据集。当我们准备好运行`mixed_training.py`脚本时，您只需要提供一个路径作为数据集的[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)（我将在结果部分向您展示这是如何完成的）。

今天我们将回顾三个 Python 脚本：

* `pyimagesearch/datasets.py`：处理数字/分类数据以及图像数据的加载和预处理。过去两周我们已经回顾了这个脚本，但今天我将再次向您演示。
* `pyimagesearch/models.py`：包含我们的多层感知器（MLP）和卷积神经网络（CNN）。这些组件是我们的多输入混合数据模型的输入分支。上周我们回顾了这个脚本，今天我们也将简要回顾一下。
* `mixed_training.py`：我们的训练脚本将使用`pyimagesearch`模块便利函数来加载+分割数据，并将两个分支连接到我们的网络+添加头。然后，它将训练和评估模型。

### 加载数值和分类数据

[![](img/868aa5a7b8ccb25c27c3bf6465d7c701.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/keras_regression_pandas.png)

**Figure 5：** We use pandas, a Python package, to read CSV housing data.

我们在我们的 [Keras regression post](https://pyimagesearch.com/2019/01/28/keras-regression-and-cnns/) 中讨论了如何加载房价数据集的数值和分类数据，但是为了完整起见，我们今天将在这里回顾一下代码（不太详细）。如果你想要代码的详细浏览，请务必参考[之前的帖子](https://pyimagesearch.com/2019/01/28/keras-regression-and-cnns/)。

打开`datasets.py`文件并插入以下代码：


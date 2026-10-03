
![formula](img/equ-0624.png)![formula](img/equ-0625.png)![formula](img/equ-0626.png)![formula](img/equ-0627.png)![formula](img/equ-0628.png)![formula](img/equ-0629.png)![formula](img/equ-0630.png)![formula](img/equ-0631.png)![formula](img/equ-0632.png)

想象 ![inline image](img/equ-0633.png) 的图像是一条水平线——函数始终具有相同的值，图像没有斜率。换句话说，斜率始终为零。这说明了第一条法则。当你画出图像并观察斜率时，第二条法则以及其他法则就会变得清晰。我们在此冒昧地使用这些法则和符号 ![inline image](img/equ-0634.png) 进行求导，而不再进一步证明。如果你想做一些研究或查阅教科书，关键词“微分学”和“求导法则”会对你有所帮助。

### B.2.4 链式法则示例

第五条法则被称为链式法则，它并不直观，这就是为什么我们为你提供了这个例子：

![formula](img/equ-0635.png)

![formula](img/equ-0636.png)

因此，我们可以将 ![inline image](img/equ-0637.png) 写成如下形式：

![formula](img/equ-0638.png)

到目前为止，一切顺利，但现在是求导：

![formula](img/equ-0639.png)

我们在第 6 章中还有另一个例子，其中使用了以下误差函数：

![formula](img/equ-0640.png)

为了创建关于权重的第一个导数，我们必须进行替换 ![inline image](img/equ-0641.png) 以进行计算。结果如下：

![formula](img/equ-0642.png)

关于权重的最小误差是通过应用链式法则确定的：

![formula](img/equ-0643.png)

因此，我们通过两个例子演示了链式法则，正如我们刚刚看到的，它在反向传播算法的计算中也起着作用。

## B.3 Sigmoid 函数的导数

在第 6 章中，我们简洁地指出，Sigmoid 函数 ![inline image](img/equ-0645.png) 的一阶导数 ![inline image](img/equ-0644.png) 如下：

![formula](img/equ-0646.png)

既然我们已经熟悉了微分学的一些规则，让我们尝试证明这个陈述，但首先我们需要稍微重塑一下 Sigmoid 函数：

![formula](img/equ-0647.png)

现在，我们使用法则 R6（商法则）根据所有数学规则对 Sigmoid 函数进行求导：

![formula](img/equ-0648.png)

给定以下值：

![formula](img/equ-0649.png)

结果如下：

![formula](img/equ-0650.png)

让我们再看一下 Sigmoid 函数的一阶导数，![inline image](img/formel-15_141.png)：

![formula](img/equ-0652.png)

我们计算出的导数是否符合该性质？让我们看看：

![formula](img/equ-0653.png)

我们变换上一个公式的右侧部分：

![formula](img/equ-0654.png)

事实上，它们是相同的！现在数学家会说：quod erat demonstrandum，简称 q.e.d.（证毕）。

## B.4 关键陈述

尽管本书的主要重点当然是实践方面，但了解我们所使用的网络的属性仍然很有趣。因此，我们汇编了一些通用陈述，这些陈述也经过了数学证明（用数学家的语言来说：一些定理）。

### B.4.1 感知器收敛定理

Frank Rosenblatt 于 1959 年提出的收敛定理（参见 B.7 节）指出，对于每个线性可分的数据记录，感知器学习规则保证在有限步骤内找到一个解。

### B.4.2 函数逼近

粗略地说，安德烈·尼古拉耶维奇·柯尔莫哥洛夫在 1957 年证明，一个具有多个变量的函数可以由许多单变量函数的线性组合来表示。

乔治·琴本科在 1989 年将该定理应用于我们的人工神经网络背景（参见第 B.7 节），因此，一个具有足够大隐藏层（使用 sigmoid 激活函数）和输出层的网络基本上足以逼近任何函数。

库尔特·霍尼克、麦克斯韦·斯廷库姆和哈尔伯·怀特（参见第 B.7 节）提供了进一步的有趣阅读材料，他们表明多层网络是通用逼近器。这意味着，只要提供足够的隐藏神经元，任何来自大型函数类的函数都可以以任意精度逼近。

## B.5 符号表示

所有这些如何书写？答案在表 B.2 中提供，本书将遵循此表。

| 数学对象 |
| --- |
| ![formula](img/equ-0655.png) | 标量值 = 一个数字 |
| ![formula](img/equ-0656.png) | 第 k 个向量 x 或 w 的列表示法（列向量） |
| ![formula](img/equ-0657.png) | 第 k 个向量 x 在第 i 个位置的向量分量 |
| ![formula](img/equ-0658.png) | 输入向量的转置，即行表示法（行向量） |
| ![formula](img/equ-0659.png) | 权重向量的转置（行向量） |
| ![formula](img/equ-0660.png) | 矩阵 |
| ![formula](img/equ-0661.png) | 转置矩阵：对角线上的值镜像，即 ![inline image](img/equ-0662.png) 变为 ![inline image](img/equ-0663.png) |
| ![formula](img/equ-0664.png) | 函数：为值 x 计算一个值的计算规则 |
| ![formula](img/equ-0665.png) | 求和符号 |
| ![formula](img/formel-b_160.png) | 加权和，从 0 到 n 计数，即 ![inline image](img/equ-0667.png) |
| ![formula](img/equ-0668.png) | 学习率：控制学习过程中变化程度的值 |
| ![formula](img/equ-0669.png) | 阈值：决定何时发生变化的值 |
| **对 ANN 的意义** |
| ![formula](img/equ-0670.png) | 输入矩阵：训练数据 |
| ![formula](img/equ-0671.png) | 输入向量：来自训练数据的一条数据记录 |
| ![formula](img/equ-0672.png) | 权重向量 |
| ![formula](img/equ-0673.png) 甚至 ![formula](img/equ-0674.png) 或 ![formula](img/equ-0675.png) 甚至 ![formula](img/equ-0676.png) | 从节点 i 到节点 j 的权重。索引序列为 ij 或 ji |
| ![formula](img/equ-0677.png) | 期望输出向量（训练数据） |
| ![formula](img/equ-0678.png) | 计算输出向量（神经网络的） |
| ![formula](img/equ-0679.png) | 权重矩阵 |
| ![formula](img/equ-0680.png), ![formula](img/equ-0681.png), ![formula](img/equ-0682.png) | 阶跃函数 |
| ![inline image](img/equ-0683.png) (![inline image](img/equ-0684.png)) | Sigmoid 函数 |
| **一些希腊字母** |
| ![formula](img/equ-0685.png) | Alpha |
| ![formula](img/equ-0686.png) | Beta |
| ![formula](img/equ-0687.png) | Gamma |
| ![formula](img/equ-0688.png) | Delta |
| ![formula](img/equ-0689.png) | Epsilon |
| ![formula](img/equ-0690.png) | Eta |

**表 B.2** 符号表示：枯燥，但必要！

## B.6 总结

在本附录中，我们尽可能温和地处理了数学的某些方面（希望你同意），并详细地审视了它们。主题的选择由 ANN 理论决定。分析和代数是使用特定方面的主要领域。来自分析的微分学是确定网络学习过程中权重变化的合适手段。计算本身是使用代数中的矩阵计算实现的。最后，我们没有错过至少提及弗兰克·罗森布拉特的感知器收敛定理和安德烈·N·柯尔莫哥洛夫的函数逼近定理的机会。

## B.7 延伸阅读

*   乔治·琴本科的《通过 Sigmoid 函数的叠加进行逼近》（1989 年，[`cognitivemedium.com/magic_paper/assets/Cybenko.pdf`](http://cognitivemedium.com/magic_paper/assets/Cybenko.pdf)）
*   库尔特·霍尼克、麦克斯韦·斯廷库姆和哈尔伯·怀特的《多层前馈网络是通用逼近器》（1989 年，[www.cs.cmu.edu/~epxing/Class/10715/reading/Kornick_et_al.pdf](http://www.cs.cmu.edu/~epxing/Class/10715/reading/Kornick_et_al.pdf)）
*   弗兰克·罗森布拉特的《感知器中的两个统计可分性定理》（1959 年，[`aitopics.org/download/classics:254C7499`](https://aitopics.org/download/classics:254C7499)）

# C TensorFlow 2 和 Keras

TensorFlow(er Power)

AI 领域主要参与者公开提供编程库，对其快速发展做出了重大贡献。特别是，谷歌通过一个名为 TensorFlow 的完整程序库生态系统做出了贡献，在这个领域做了很多工作，使得几乎每个人都可以使用 AI 并处理神经网络（尤其是在阅读本书之后）。以下部分介绍了理解该生态系统的一些重要元素。

## C.1 TensorFlow 2 简介

TensorFlow 的含义随着版本 2 而改变。在版本 1 中，它还只是一个程序库的名称，而现在 TensorFlow 是整个库生态系统的总称，这些库负责训练、存储和部署。你可以在图 C.1 中找到概览。

![TensorFlow 生态系统](img/img-fC.1.html)

**图 C.1** TensorFlow 生态系统

### TensorFlow 术语混淆

现在有些令人困惑的是，TensorFlow 既可以指 Python 库，也可以指整个生态系统。我们将通常使用 TensorFlow 来指代 Python 核心库，而当我们指代生态系统时，我们将写作 TensorFlow 生态系统。

对于训练阶段，已经创建了一些函数，这些函数便于处理数据（`tf.data`），大大简化了网络架构和参数的创建（集成了 Keras 库），并允许更好地控制计算资源（分布式策略）。此外，一个已经经过测试的工具 TensorBoard 被用来分析和控制训练过程和训练精度。现在对构建的网络结构（包括训练好的权重）的存储提供了更好的支持，并且你可以使用通过 TensorFlow Hub 提供的预训练网络用于自己的目的。

如果你想在生产系统中使用训练好的模型，TensorFlow 生态系统在这里也有很多提供：在云端（TensorFlow Serving）、用于移动设备（TensorFlow Lite）以及用于基于 Web 的应用程序（TensorFlow JS）。

TensorFlow 的核心库是专门为数据密集型和计算密集型机器学习（ML）任务设计的。TensorFlow 背后的基本思想是将计算操作和数据流可视化为图。这使你可以立即看到哪些任务可以并行运行，即可以在不同的 CPU、GPU、TPU 或网络中的分布式计算机上同时执行。尽管 TensorFlow 是一个 Python 库，但图遍历的计算是用非常高效的 C++ 模块执行的。

这个可扩展的程序库可用于实现具有数百万参数的巨大神经网络，以处理高度复杂的任务。你突然拥有了一个工具，使得许多神经网络的想法变得可行——这些想法以前由于数据量或计算能力不足而无法实现。

开发 TensorFlow 背后的公司是谷歌，它正在将 TensorFlow 生态系统作为开源系统提供给公众。TensorFlow 核心库有两个版本：

*   `tensorflow` 仅使用计算机的 CPU。
*   `tensorflow-gpu` 使用计算机的 CPU 和 GPU。

CPU 版本安装起来要容易得多，并且完全满足我们的需求。不过，以下方框中的信息介绍了如何获取 GPU 资源。

### 没有 GPU？

许多有志于构建神经网络的人会自己组装 GPU 机器。你可以通过 Google 搜索找到关于此的优秀教程。GPU 代表图形处理单元，通常是一块具有高度并行计算单元的显卡，能够实现快速的屏幕显示和变化，例如计算机游戏所需的那种。GPU 也非常适合机器学习任务。

然而，使用亚马逊 AWS（[`aws.amazon.com`](https://aws.amazon.com)）的托管服务或谷歌云机器学习服务（[`cloud.google.com/ml`](https://cloud.google.com/ml)）要容易得多，这些服务在一定的计算和数据限制内可免费用于实验。谷歌在 [`colab.research.google.com`](https://colab.research.google.com) 提供了一个支持 GPU 或 TPU 的 Jupyter Notebook 环境，对 GPU 的使用时长有轻微限制。虽然 GPU 最初是为图形显示开发的，后来被“误用”于机器学习，但张量处理单元（TPU）是谷歌专门为机器学习开发的，与 TensorFlow 生态系统完美配合。

专用的 GPU 机器（也称为本地解决方案）需要相对较高的初始投资，几乎没有上限。然而，之后你可以随心所欲地进行实验，而无需考虑使用 GPU 的成本。云解决方案则按时间计算 GPU 使用量。理想的策略是在本地解决方案上进行实验和程序开发，而在处理大量数据和需要更多计算资源时使用云解决方案。

## C.2 TensorFlow 2 的特性

TensorFlow 生态系统提供了许多使其更具吸引力的选项。我们将在此简要描述它们。

### C.2.1 即时执行

与 1.10 至 1.18 版本（我们将简称为 1.10+）相比，TensorFlow 2 最大且最重要的变化之一是引入了即时执行。没有即时执行，必须首先创建一个计算图，然后在第二步中在会话中执行。在清单 C.1 中，TensorFlow 2 库中的即时执行被禁用，因此对应于 TensorFlow 1.10+ 版本的代码。

```python
import tensorflow as tf
from tensorflow.python.framework.ops import disable_eager_execution, enable_eager_execution
disable_eager_execution()

a = tf.constant(1)
b = tf.constant(2)
c = tf.Variable()
d = a + b
print(c) 
```

```
# Output:
Tensor("add_1:0", shape=(), dtype=int32) 
```

**清单 C.1** 没有即时执行的 TensorFlow（对应于 TensorFlow 版本 1.10+）

因此，这里没有进行任何计算，只创建了计算图，并在 `print` 命令中指定了输出张量的形式。让我们在清单 C.2 中再次运行相同的代码，但这次激活即时执行。此时需要提及的是，你应该在一个单独的 Jupyter Notebook 中再次运行此清单，因为即时执行必须在启动时关闭或开启，并且之后无法为正在运行的 Jupyter 内核更改。我们不必单独激活即时执行，因为在 TensorFlow 2 中这通常是自动的，但我们使用 `tf.executing_eagerly()` 函数来检查它。

```python
import tensorflow as tf

a = tf.constant(1)
b = tf.constant(2)
c = tf.Variable(5)
d = tf.multiply(a,c)+b

print("Is Eager Execution switched on? {}".format(tf.executing_eagerly()))
print(d) 
```

```
# Output:
Is Eager Execution switched on? True
tf.Tensor(7, shape=(), dtype=int32) 
```

**清单 C.2** 带有即时执行的 TensorFlow（在版本 2 中默认开启）

你可以立即看到，这里不仅显示了输出张量，还显示了计算结果——7。

### C.2.2 多 GPU 管理

TensorFlow 自然使用 GPU 资源；然而，当一台机器中存在多个 GPU 时，这些资源并不总是得到最佳利用。通过 `MirroredStrategy()` 模块，TensorFlow 生态系统现在提供了一种更好地支持在多个 GPU 上进行同步分布式训练的方法。

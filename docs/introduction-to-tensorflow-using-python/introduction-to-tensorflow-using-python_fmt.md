

# Python TensorFlow 入门指南

## 我写给你的说明

嘿！感谢你花时间阅读这本精彩的书。我是 Soam Desai，如果书封上的名字还不太明显的话，我就是本书的作者。本书面向具有一些基础编码知识的初学者；不过，即使你没有任何编码经验，也可以跟着学并了解一些知识。本书将引导你完成整个流程。我仍然记得自己刚开始学习 TensorFlow 以及更广泛的 AI 时的情景。当时很难，现在依然如此。概念很抽象，你需要对多元微积分和线性代数有深入的理解才能领悟其中的一些概念。只有在我上了那些课程之后，我才对这些概念有了更深的理解。但本书不会是这样。我已经简化了主题，以便高中生，甚至有雄心壮志的初中生都能理解。我们将主要关注 TensorFlow 的编码方面，并通过我古怪的类比和幽默感，让概念更容易理解。话说这么多，希望你喜欢本书，并务必坚持下去！

> 注意：*TensorFlow、TensorFlow 标志以及任何相关标识是 Google Inc. 的商标。'Python 高级图标：Flaticon.com'。封面设计使用了 Flaticon.com 的资源。

## 深度学习

什么是深度学习？这是如今到处都在说的一个流行词。硅谷的每一个新创公司似乎都在做与“深度学习”或人工智能相关的事情。嗯，深度学习是指用数据训练一个多层神经网络，使网络最终做出与人类相似、甚至更优的决策。如果这听起来很复杂，请继续读下去。如下图所示，该网络由许多神经元组成，这就是“神经网络”这个短语的由来。每个神经元本身只是一个函数。它接收输入，并将输出传递给下一个神经元。

![](img/f1918ddc7083a414b6aa3594d88704d8_5_0.png)

我想你可以说，科学家们喜欢给东西起花哨的名字。神经网络之所以得名，唯一的原因是我们的大脑中的神经元执行着类似的功能（尽管我们的大脑不是用计算机代码工作的）。归根结底，神经网络只是一堆相互连接的函数；然而，这些函数能做一些非常强大的事情。

深度学习已被许多人用于做一些非常有趣的事情。其中一些最著名的应用包括自动驾驶汽车、面部识别、创作音乐等等！深度学习之所以如此有用，是因为它所操作的网络可以选择哪些输入数据最有用。深度学习本身可以识别哪些输入是有用的，哪些是无用的，而不是由人类来决定向网络输入什么数据。深度学习已经改变了我们的世界，并且在不久的将来会以更大的程度改变它。

## 什么是 TensorFlow？

![](img/f1918ddc7083a414b6aa3594d88704d8_7_0.png)

首先，因为我包含了 TensorFlow 标志，所以必须从法律上声明：“TensorFlow、TensorFlow 标志以及任何相关标识是 Google Inc. 的商标”。这一点说清楚了，现在让我们来谈谈 TensorFlow 是什么。TensorFlow 官网将 TensorFlow 定义为一个“端到端的开源机器学习平台。它拥有一个全面、灵活的工具、库和社区资源生态系统，让研究人员能够推动机器学习的最前沿，开发者可以轻松构建和部署机器学习驱动的应用程序”。我喜欢把它想象成一个工具箱，我们可以利用里面的工具来创造更好的东西。我们不需要重新发明轮子，因为轮子已经给我们了，我们将要制造一辆汽车！虽然网站将其定义为一个平台，但我将称其为一个库。编码库在编程世界中非常普遍，它们只是一些代码文件，你可以将它们添加到现有代码中以执行更多任务。如上所述，这就是 TensorFlow 最基础的层面。它给了我们可用于编写程序的代码。TensorFlow 已被全球许多专业人士使用，是迄今为止最受欢迎的深度学习/机器学习库。它由 Google Brain 团队于 2015 年发明，此后其受欢迎程度与日俱增。该库有多种不同编程语言的版本，但我们将使用 Python 库，因为我们将使用 Python（我稍后会解释原因）。虽然我们不会做任何最前沿的工作，但我们将深入 TensorFlow 的基础知识，并且在这个过程中肯定会有一些乐趣。等到你完成第一个项目就知道了。

## Python，那是什么？

![](img/f1918ddc7083a414b6aa3594d88704d8_10_0.png)

Python 是一种蟒蛇，属于蟒科……哦，等等，搞错了 Python 的类型。我们实际要找的是 Python 编程语言。维基百科将 Python 定义为：“Python 是一种[解释型、高级](https://en.wikipedia.org/wiki/Interpreted_language)且[通用的编程语言](https://en.wikipedia.org/wiki/General-purpose_programming_language)。由[吉多·范罗苏姆](https://en.wikipedia.org/wiki/Guido_van_Rossum)创建，并于 1991 年首次发布”。这对我们来说真正意味着的是，Python 可以用更少的代码执行命令，并且比其他语言更容易理解。就个人而言，Python 是我最喜欢的语言，因为它读写起来如此“简单”。它也非常适合初学者，这就是我们将在本书中使用它的原因。尽管 Python 很棒，但它确实有一些缺点，但根据我们要做的事情，这些缺点不会影响我们。缺点是与其他语言相比，Python 运行较慢。因为它非常高级，即易于编写和理解，所以运行速度较慢。它逐行执行代码，而不是像其他语言那样先编译再运行。你需要知道的是，Python 是一种很棒的编程语言，我希望你在未来的使用中更多地使用它！在本书中，我们将主要关注 Python 的深度学习方面，这就是为什么我建议你通过另一本书或像 Coursera 这样的在线学习平台进一步学习 Python 的基础知识。虽然本书不是必须要求，但我强烈推荐你这样做。

## 设置

现在你已经了解了所有工具和深度学习是什么，我们大概要进入最糟糕的部分了：设置。在接下来的页面中，我包含了一份指南，说明我们将需要什么来成功运行和创建我们酷炫的项目。有一个更简单的设置方法，基本上已经设置好了。这个更简单的方法就是 Google Collab。Google Collab 是一个云端在线代码编辑器。我强烈推荐你使用 Google Collab。它包含了我们需要的一切，包括所有的库。就个人而言，我将使用 Google Collab；但是，如果你希望在本地计算机上操作，我也包含了这份指南。如果你想跳到 Google Collab 部分，请翻到**第 18 页**，否则请继续阅读。

所有项目的代码可以在以下地址找到：

[https://drive.google.com/drive/folders/1zGusp=sharing](https://drive.google.com/drive/folders/1zGusp=sharing)

### 下载 Python

在我们的设置中，第一件事就是安装 Python。我们不会直接安装常规版本的 Python，而是安装 Anaconda。别担心，我不是在开另一个蛇的玩笑。Anaconda 是一个软件，它预先打包了许多我们将要使用的库，并且也包含了 Python。Anaconda 在数据科学/机器学习社区中被广泛使用，这就是为什么推荐它的原因。

首先，访问此链接：

### Anaconda 安装

然后，向下滚动一点，直到您看到“Download”按钮：

![](img/f1918ddc7083a414b6aa3594d88704d8_15_0.png)

点击“Download”按钮，您将转到一个类似这样的界面：

![](img/f1918ddc7083a414b6aa3594d88704d8_16_0.png)

为您使用的操作系统选择合适的安装程序（很可能是64位版本）。然后，按照安装步骤操作。如果您在此部分需要帮助，请访问 https://docs.anaconda.com/anaconda/install/。安装过程可能需要一段时间。Anaconda 安装完成后，您可以打开 Anaconda Navigator，界面如下所示：

![](img/f1918ddc7083a414b6aa3594d88704d8_17_0.png)

现在 Anaconda 已安装，我们需要下载所需的库。

首先，点击 CMD.exe Prompt 上的 launch。它是左上角的图标。我使用的是 Windows 电脑，所以如果您使用 Mac，图标可能略有不同。执行此操作后，您应该会得到一个终端界面。

![](img/f1918ddc7083a414b6aa3594d88704d8_17_1.png)

我们需要下载的库是：

- 1. pathlib
- 2. matplotlib
- 3. numpy
- 4. seaborn
- 5. Ipython
- 6. pandas

我们可以通过输入“conda install”后跟包名来逐一安装这些库。请确保在需要时正确使用大写字母。例如，如果我要下载 matplotlib，我会这样输入：

![](img/f1918ddc7083a414b6aa3594d88704d8_18_0.png)

按下回车后，您将进入一个类似这样的界面：

![](img/f1918ddc7083a414b6aa3594d88704d8_19_0.png)

输入“y”并按回车。对每个库重复此过程。

现在我们需要安装 TensorFlow。如果您注意到了，TensorFlow 并未包含在我们之前需要的库中。这是因为它有特殊的安装说明。您需要在命令行中输入的安装 TensorFlow 的命令是：

首先输入：“conda create -n tf tensorflow”并回车。在提示时输入“y”。

恭喜！您现在已经下载了 TensorFlow 和 Python 所需的所有库和软件。如果由于任何原因您无法正确下载这些库，请查看下面的页面，其中详细介绍了如何设置 Google Colab。正如我之前所说，我推荐使用 Google Colab。如果您遇到任何与代码本身无关的问题，我建议您切换到 Google Colab。

在 Anaconda 中打开文件是通过 Jupyter Notebook 实现的。它是中间的图标。

![](img/f1918ddc7083a414b6aa3594d88704d8_20_0.png)

点击 launch 后，您的浏览器会打开一个新标签页：

![](img/f1918ddc7083a414b6aa3594d88704d8_21_0.png)

您需要点击右上角的“new”，然后点击“python3”。

![](img/f1918ddc7083a414b6aa3594d88704d8_21_1.png)

执行此操作后，您将得到以下界面：

![](img/f1918ddc7083a414b6aa3594d88704d8_22_0.png)

现在您已经准备就绪，这就是您的编码环境。

要测试此编码环境是否运行，请输入：

```
print("hello world")
```

然后按“Shift + Enter”。这将运行您的代码，也是您将来运行代码块的方式。输出应该是“hello world”这个词。`print` 函数的作用是将您括号和引号内的任何内容输出。

### Google Colab 设置

![](img/f1918ddc7083a414b6aa3594d88704d8_23_0.png)

Google Colab 是编程世界的 Google Drive。它将您的代码保存在云端，因此您几乎可以从任何地方访问它。Colab 预装了我们将使用的所有库，这非常好！它还有另一个主要优势。它附带了一个您可以访问的在线 GPU。GPU 代表图形处理单元，它的作用是允许比 CPU（中央处理单元）更快的计算。

通常，深度学习代码在计算机的 CPU 上运行，因为大多数人没有强大的 GPU。但是，如果您在 Google Colab 中运行代码，这就不重要了。您将可以访问在线 GPU，因此您的代码将运行得很快。

在设置过程中我们需要做的第一件事是访问以下链接：[https://colab.research.google.com/notebooks/basic_features_overview.ipynb](https://colab.research.google.com/notebooks/basic_features_overview.ipynb)

![](img/f1918ddc7083a414b6aa3594d88704d8_24_0.png)

我们需要做的第一件事是登录。确保您已创建 Google 帐户，然后点击右上角的蓝色“Sign in”按钮。

登录后，您应该会返回到之前的界面。恭喜！您已经完成了。

为确保一切正常，请运行以下命令：

```
print("hello world")
```

您应该会得到类似以下的输出：

![](img/f1918ddc7083a414b6aa3594d88704d8_25_0.png)

您的文件会自动保存，但如果您想稍后找到它，请确保将文件重命名为您能记住的名称。恭喜，您已经学习了 Google Colab 的基础知识并完成了设置！我们现在将进入有趣的部分。

本书内容改编和修改自 tensorflow.org。它采用 [Creative Commons License 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。代码已改编和修改，并采用 [Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0) 许可。

## 项目 1：服装图像分类

![](img/f1918ddc7083a414b6aa3594d88704d8_26_0.png)

（由 Zalando 提供，MIT 许可）

TensorFlow 最基本的用途之一是图像分类。图像分类的作用是接收一张图片作为输入，并尝试“猜测”图像是什么或不是什么。这种猜测当然是基于对图像的分析。例如，在本项目中，我们的程序将尝试对不同的服装项目进行分类。然而，它不会随机进行。随着项目的进行，我将解释程序的每个部分的作用。此项目和其他项目的代码可以在 Google Colab 存储库中找到（[https://colab.research.google.com/drive/1H1vVHJusp=sharing](https://colab.research.google.com/drive/1H1vVHJusp=sharing)），如果您想查看完整的代码。部分代码改编自 TensorFlow 团队。

首先在 Google Colab 上打开一个新项目。我们需要做的第一件事是导入我们的库。我们需要导入库的原因是我们的程序默认无法访问库中的代码。通过导入库，我们让程序可以访问这些代码。我们可以使用简单的“import”语句后跟库名来导入。我们将要使用的三个库是 tensorflow、numpy 和 matplotlib。在 Colab 中输入以下内容：

```python
import tensorflow as tf
import numpy as np
import matplotlib.pyplot as plt
```

确保不要有任何奇怪的空格，否则会弄乱 Python。要运行此代码并导入库，您可以按“Shift + Enter”或按单元格左上角的播放按钮。对于接下来的代码，您可以继续在包含先前代码的当前单元格中输入，或者您可以单击左上角的“+code”按钮创建一个新单元格。这主要是为了组织目的。

**导入数据：** 我们接下来需要做的是导入我们的服装数据集，并为训练和测试数据设置模型。我们将要导入的数据集包含超过 60,000 张不同的图片，称为 fashion_mnist 数据集。数据集中有 10 种不同类型的服装，每种服装项目被分配一个数字（按顺序 0-9）：T恤/上衣、裤子、套头衫、连衣裙、外套、凉鞋、衬衫、运动鞋、短靴。

模型使用训练数据进行学习，然后在测试数据上检查其结果。我们可以使用以下命令执行此操作：

```python
fashion_mnist = tf.keras.datasets.fashion_mnist
(train_images, train_labels), (test_images, test_labels) = fashion_mnist.load_data()
```

变量 `fashion_mnist` 保存了所有不同类型服装图像的数据。

**数据检查：** 我们已经导入了数据，但它看起来怎么样？每张图片是 28 像素乘 28 像素，我们在训练集中导入了 60,000 张图片，在测试集中导入了 10,000 张。我们可以使用以下代码检查训练集的大小：

```python
train_images.shape
```

如您所见，您得到 `(60000,28,28)`，这意味着训练集中有 60,000 张图片，每张图片的尺寸是 28 x 28。

我们可以对测试数据和数据类型进行相同的操作：

```
test_images.shape
```

如你所见，输出为 `(10000,28,28)`，这意味着测试集中有 10,000 张图片，每张图片的尺寸为 28x28 像素。

**类别名称：** 现在我们需要设置模型将识别的不同服装类型。我们可以通过一系列类别名称来实现。请输入以下内容：

```
class_names = ['Tshirt/top', 'Trouser',
'Pullover', 'Dress','Coat','Sandal', 'Shirt',
'Sneaker', 'Bag', 'Ankle boot']
```

**数据预处理：** 既然我们已经导入并设置好了数据，现在需要在训练前预处理数据。预处理数据的原因是数据集中有大量图片。每张图片的值表示为 0-255 之间的数值。如果保留所有图片的这些大数值，训练模型将花费极长时间。为此，我们通过将所有图像数据除以 255 来进行预处理。请输入以下代码：

```
train_images = train_images / 255.0
test_images = test_images / 255.0
```

我们可以通过输入以下代码查看数据的变化（无需担心复杂的代码）：



```
plt.figure(figsize=(10,10))
for i in range(25):
    plt.subplot(5,5,i+1)
    plt.xticks([])
    plt.yticks([])
    plt.grid(False)
    plt.imshow(train_images[i], cmap=plt.cm.binary)
    plt.xlabel(class_names[train_labels[i]])
    plt.show()
```

## 构建模型

现在我们将开始实际构建模型。请输入以下代码：

```
model = tf.keras.Sequential([
    tf.keras.layers.Flatten(input_shape=(28, 28)),
    tf.keras.layers.Dense(128, activation='relu'),
    tf.keras.layers.Dense(10)
])
```

这里我们正在构建一个序列模型。`Flatten`命令的作用是将28x28的图像转换为一维数组，即784个像素值。图像中的像素不再排列成28x28的方阵，而是排成一行。

两个`Dense`层函数用于生成神经网络的各层。每层之间相互连接。第一个`Dense`层创建第一层网络，包含128个"神经元"。这里使用的激活函数`relu`目前不需要深入学习，但激活函数的作用是将模型训练得到的值转换为更实际的输出。

## 编译模型

在训练模型之前，需要添加一些功能以确保训练顺利进行。

- **损失函数**：损失函数用于衡量训练结果的准确性。我们希望最小化损失函数的输出值，因为这表示训练在正确预测方面表现更好。
- **优化器**：损失函数输出一个值后，我们需要确保模型能根据训练结果更新以变得更加准确。优化器就负责为模型完成这个任务。
- **指标**：指标帮助我们追踪模型的准确程度。我们将使用简单的准确率分数。

现在我们将实现上一页的步骤。请输入以下代码：

```
model.compile(optimizer='adam',loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),metrics=['accuracy'])
```

这是模型的编译命令。这里使用的优化器是`adam`。机器学习术语通常有些特别，这就是一个例子。Adam是一种非常有效的优化器，尤其当我们的数据集非常多样或"嘈杂"时。在时尚数据集中，有许多不同类型的服装，因此被认为是"嘈杂"的。

使用的损失函数`SparseCategoricalCrossentropy`在有超过2个标签时效果很好。在我们的案例中，有10个不同的标签，代表10种不同的服装类型。

最后一部分指定了模型的评估指标，即前面讨论的准确率分数。

## 训练简介

虽然我们已经设置了模型的基本功能，但它还无法执行任何操作！模型尚未训练，目前就像一块石头一样"愚笨"。在这个阶段，我们将训练模型来识别服装。为此，我们将使用之前的训练数据集。训练步骤将在下一页展示。

训练步骤：

1. **数据输入模型**：模型需要数据进行训练。幸运的是，我们已经有了之前创建的`train_images`和`train_labels`数组形式的数据。
2. **建立关联**：模型通过将训练图像与训练标签匹配来学习。例如，它学会识别看起来像T恤的图像应该获得"T恤"标签。
3. **进行预测**：模型学会将特定标签与特定图像关联后，我们给它测试数据，模型会尝试预测`test_images`数组中的图像是什么。
4. **验证**：模型对`test_images`数据集中的图像标签进行"猜测"后，需要验证结果以便在下一次迭代中改进自己。

## 训练模型

为了训练模型，我们将使用名为`fit`的内置函数。

在我们的场景中，"调用"或使用该函数需要以下命令：

```
model.fit(train_images, train_labels, epochs=10)
```

该命令的作用是对整个数据集执行步骤1-2，共进行10个周期（epochs）或10次完整训练。

## 准确率评估

模型训练完成后，我们需要评估其准确程度，以了解模型运行效果如何。我们可以通过以下代码实现：

```
test_loss, test_acc = model.evaluate(test_images, test_labels, verbose=2)
print('\Test accuracy:', test_acc)
```

`test_loss`变量衡量模型的损失，而`test_acc`衡量模型的准确率。如果你注意到，末尾有一个名为`verbose`的变量，其值设置为2。它的作用是显示更多关于我们训练过程的信息。我们很快会用到这些信息。

启用详细输出的结果应该类似这样（可能不完全相同）：

```
313/313 - 0s - loss: 0.3328 - accuracy: 0.8828
```

```
Test accuracy: 0.8827999830245972
```

如果你注意到，测试准确率略低于整体准确率。这种情况是由一种称为**过拟合**的现象引起的。当模型在特定数据集上训练过度，导致在面对新数据集时表现不佳时，就会发生过拟合。在这个案例中，测试数据集是全新的，由于模型在训练数据上过拟合，因此在测试数据上表现较差。

我们稍后会再讨论过拟合，但现在不必太担心，因为过拟合只略微影响了我们的模型。记住，测试准确率只是*略低于*整体准确率。

## 进行预测

现在我们可以回到模型的话题。到目前为止，我们已经构建了模型、编译了它、训练了它、评估了它的准确率，那么接下来呢？现在让模型对测试数据进行预测。首先，我们需要规范化数据。我们可以通过以下代码实现：

```
probability_model = tf.keras.Sequential([model,
tf.keras.layers.Softmax()])
```

`softmax`函数将模型的输出转换为概率。我们的模型会对数据集中每张图像可能是什么进行预测，然而，它对物品的判断不是100%确定，因此它会估计图像属于每个特定标签的概率。例如，它可能猜测一张鞋子的图像有91%的概率是鞋子。

`softmax`函数将模型的线性输出转换为向量化版本，以便模型能更快处理数据。

`Sequential`函数获取模型的输出，并将其组合到概率模型的一个层中。

现在我们可以开始对测试图像进行预测。我们将利用之前代码构建的概率模型。我们可以通过以下代码实现：

```
predictions = probability_model.predict(test_images)
```

现在我们已经对每张测试图像做出了预测，可以看看模型认为每张图像的内容了。要查看第一张图像的预测，可以使用以下代码（数组从0开始计数，而不是1）：

```
predictions[0]
```

输出结果如下所示：

```
array([2.1600704e-06, 1.0047487e-09, 1.3012021e-08, 4.4011692e-09, 8.2753353e-08, 3.9328373e-04, 9.4819529e-07, 6.2794294e-03, 3.7604739e-08, 9.9332410e-01], dtype=float32)
```

要查看模型认为图像1是什么（即置信度最高的百分比），我们可以使用以下命令：

```
np.argmax(predictions[0])
```

我们得到输出为9，这意味着模型认为图像1是一只脚踝靴。

## 验证预测

既然模型已经对其认为每张图像的内容做出了预测，我们可以验证其是否正确。我们将使用可视化表示以便于理解。使用以下代码设置我们的可视化工具（即使你不理解它也没关系，但我建议你从代码仓库中获取此代码）：

```
def plot_image(i, predictions_array, true_label, img):
    true_label, img = true_label[i], img[i]
    plt.grid(False)
    plt.xticks([])
    plt.yticks([])
    plt.imshow(img, cmap=plt.cm.binary)
    predicted_label = np.argmax(predictions_array)
    if predicted_label == true_label:
        color = 'blue'
    else:
        color = 'red'
    plt.xlabel("{} {:2.0f}%".format(class_names[predicted_label], 100*np.max(predictions_array)), color=color)

def plot_value_array(i, predictions_array, true_label):
    true_label = true_label[i]
    plt.grid(False)
    plt.xticks(range(10))
    plt.yticks([])
    thisplot = plt.bar(range(10), predictions_array, color="#777777")
    plt.ylim([0, 1])
    predicted_label = np.argmax(predictions_array)
    thisplot[predicted_label].set_color('red')
    thisplot[true_label].set_color('blue')
```

这些函数基本上做的就是绘制图像以及模型认为其置信度的结果。如果有蓝色条，表示预测正确。如果有红色条，表示预测错误。

我们现在可以看看预测的结果是什么样的。使用我们上面定义的函数，我们可以执行以下操作来查看第一张图像的样子：

```
i = 0
plt.figure(figsize=(6,3))
plt.subplot(1,2,1)
plot_image(i, predictions[i], test_labels, test_images)
plt.subplot(1,2,2)
plot_value_array(i, predictions[i], test_labels)
plt.show()
```

![image1](img/f1918ddc7083a414b6aa3594d88704d8_41_0.png)

![image2](img/f1918ddc7083a414b6aa3594d88704d8_41_1.png)

预测正确，所以条形是蓝色的。请记住，你的准确率可能看起来略有不同。让我们看看一个错误的预测是什么样的：

```
i = 12
plt.figure(figsize=(6,3))
plt.subplot(1,2,1)
plot_image(i, predictions[i], test_labels, test_images)
plt.subplot(1,2,2)
plot_value_array(i, predictions[i], test_labels)
plt.show()
```

![image3](img/f1918ddc7083a414b6aa3594d88704d8_42_0.png)

因为预测不正确，所以有一个红色条。蓝色条代表模型对正确标签的置信度。因为它的置信度低于红色条，所以红色条被选作图像的标签。

既然我们已经看过了正确和错误标签的样子，让我们绘制几张图像看看它们是什么样的。我们可以使用以下代码来实现：

```
num_rows = 5
num_cols = 3
num_images = num_rows*num_cols
plt.figure(figsize=(2*2*num_cols, 2*num_rows))
for i in range(num_images):
    plt.subplot(num_rows, 2*num_cols, 2*i+1)
    plot_image(i, predictions[i], test_labels, test_images)
    plt.subplot(num_rows, 2*num_cols, 2*i+2)
    plot_value_array(i, predictions[i], test_labels)
plt.tight_layout()
plt.show()
```

![image4](img/f1918ddc7083a414b6aa3594d88704d8_43_0.png)

上面的图像代表了代码的输出。正如我们在代码中指定的那样，它是一个3 x 5的图像。这种可视化表示帮助我们更好地理解模型是如何对每张图像进行分类的。

嗯，恭喜你！你刚刚完成了你的第一个项目：图像分类。**你**做到了这一点。你创建了一个模型，该模型利用训练数据来改进自身，然后你使用测试数据来查看模型的工作效果如何，甚至直观地观察了结果。正如我父亲喜欢说的，这仅仅是冰山一角。我们将继续进行更令人兴奋的项目。对于项目2，我们将把重点转向不同形式的数据。

## 项目2：基础文本分类

![image5](img/f1918ddc7083a414b6aa3594d88704d8_45_0.png)

- “这是一部**非常棒**的电影！”

我们将要进行的第二个项目是基础文本分类。它将以电影评论的形式出现！我们将获取一个纯文本电影评论的数据集，并将其分类为好或坏。本质上，我们是在对评论进行情感分析。这次将是二分类（好/坏）。这与项目1的多分类不同。二分类用于各种机器学习问题，例如试图将垃圾邮件与真实邮件区分开来。我们将研究这些词语，并训练一个分类器，该分类器能够识别评论的倾向。我们将使用的数据集来自IMDb。与项目1一样，项目2的代码也可以在Google Collab仓库中找到。

https://colab.research.google.com/drive/1M7iC69qe2Si1dzp3kqODINMRv?usp=sharing

### 导入库

我们要做的第一件事是导入我们需要的库。我们可以使用以下代码来实现：

```
import matplotlib.pyplot as plt
import os
import re
import shutil
import string
import tensorflow as tf

from tensorflow.keras import layers
from tensorflow.keras import losses
from tensorflow.keras import preprocessing
from tensorflow.keras.layers.experimental.preprocessing import TextVectorization
```

### 导入数据

我们接下来需要做的是导入我们将用于训练的数据。该数据集总共包含50,000条电影评论，但我们将把它分成两部分用于训练和测试。25,000条评论将用于训练，25,000条评论将用于测试。当训练集等于测试集时，该数据集被称为平衡数据集。与项目1的数据集不同，我们将在这里使用的数据集不是内置于TensorFlow库中的。相反，我们将从斯坦福AI网站在线下载它。代码在下一页。

```
url = "https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz"
dataset = tf.keras.utils.get_file("aclImdb_v1", url,
                                   untar=True, cache_dir='.', cache_subdir="")
dataset_dir = os.path.join(os.path.dirname(dataset), 'aclImdb')
```

数据的文件名为`aclImdb_v1`。我们在这里进行的另一个操作是进行一些文件管理。`os.path.join`将`aclImdb_v1`文件连接到数据集路径的末尾。

现在，我们将处理一些文件，以便更熟悉数据集中的内容以及如何使用它。

首先，我们可以使用以下命令查看目录中的内容：

```
os.listdir(dataset_dir)
```

如你所见，目录中有5个文件（`['train', 'imdbEr.txt', 'imdb.vocab', 'README', 'test']`）。

以下命令创建一个指向训练目录的路径，第二个命令列出该目录中的文件。

```
train_dir = os.path.join(dataset_dir, 'train')
os.listdir(train_dir)
```

输出结果如下所示：

```
['urls_neg.txt',
 'pos',
 'unsup',
 'unsupBow.feat',
 'labeledBow.feat',
 'urls_unsup.txt',
 'urls_pos.txt',
 'neg']
```

`pos`和`neg`目录分别包含以文本文件形式存在的正面和负面评论。

让我们快速查看一下其中一个文本文件的样子。我们可以使用以下命令来实现：

```
sample_file = os.path.join(train_dir, 'pos/412_8.txt')
with open(sample_file) as f:
    print(f.read())
```

运行命令后，你应该会看到类似这样的内容：

> 我喜欢这部电影，因为它讲述了一个关于在完全不同的世界——南极洲——生活的非常有趣的故事。苏珊·萨兰登是一位如此优秀的演员，她将平淡的剧本塑造成了一个有趣而强大的角色。

### 加载数据

既然我们已经导入了数据，我们需要对其进行准备，以便我们可以用它来训练和测试。我们将使用`text_dataset_from_directory`命令来实现这一点，该命令会将我们从`pos`和`neg`目录中的文本数据转换为数据集。`text_dataset_from_directory`需要以下格式的目录结构：

```
main_directory/
```



### 为训练准备数据集

现在我们将对数据执行三项操作：标准化、分词和向量化。这些术语听起来可能有些晦涩，但它们的含义其实很简单。

标准化是预处理文本的过程。如果你注意到之前的内容，当我们打印出一些样本时，文本中有一些多余的字符，例如 `<br />`。这是因为文本是从 IMDB 在线获取的，该文本使用 HTML 格式，而 HTML 是一种不同的语言。

`TextVectorization` 层中有一个默认的标准化器，但它无法处理多余的 HTML 代码，因此我们将使用自定义标准化器来预处理数据。

```python
def custom_standardization(input_data):
    lowercase = tf.strings.lower(input_data)
    stripped_html = tf.strings.regex_replace(lowercase, '<br />', ' ')
    return tf.strings.regex_replace(stripped_html,
                                    '[%s]' % re.escape(string.punctuation),
                                    '')
```

这个标准化器会移除所有不必要的字符，并将所有内容转换为小写。

接下来我们要执行的另外两个操作是分词和向量化。分词是将字符串分割成标记（token）的过程。例如，将一个句子（字符串）分割成单个单词（标记）就是分词。向量化则将标记转换为数值，以便可以输入模型。

现在，我们将创建一个 `TextVectorization` 层，该层将一次性完成文本的标准化、分词和向量化。我们将 `output_mode` 设置为 `int`，这样每个标记都会得到一个唯一的整数。

我们将使用之前定义的自定义标准化操作。我们还将设置一些常量参数。我们设置 `max_features` 为 10,000，`sequence_length` 为 250。`max_features` 限制了模型可以考虑的特征数量，而 `sequence_length` 则限制了输入模型进行训练的序列的总长度。

```python
max_features = 10000
sequence_length = 250

vectorize_layer = layers.TextVectorization(
    standardize=custom_standardization,
    max_tokens=max_features,
    output_mode='int',
    output_sequence_length=sequence_length)
```

接下来，我们将调用 `adapt` 方法，它会将预处理层拟合到数据集上。这将使模型为每个字符串建立一个到整数的索引。

这可以通过以下代码完成：

```python
train_text = raw_train_ds.map(lambda x, y: x)
vectorize_layer.adapt(train_text)
```

现在我们已经“适配”了数据，让我们通过创建一个函数并使用它来看看结果。我们可以用以下代码创建这个函数：

```python
def vectorize_text(text, label):
  text = tf.expand_dims(text, -1)
  return vectorize_layer(text), label
```

现在我们可以使用以下代码来可视化一些样本：

```python
text_batch, label_batch = next(iter(raw_train_ds))
first_review, first_label = text_batch[0], label_batch[0]
print("Review", first_review)
print("Label", raw_train_ds.class_names[first_label])
print("Vectorized review", vectorize_text(first_review, first_label))
```

较长的输出显示，每个标记（字符串）都已被相应的整数替换。你可以通过调用 `get_vocabulary()` 命令来查看每个整数代表什么。你可以用以下代码完成此操作：

```python
print("1287 ---> ",vectorize_layer.get_vocabulary()[1287])
print(" 313 ---> ",vectorize_layer.get_vocabulary()[313])
print('Vocabulary size: {}'.format(len(vectorize_layer.get_vocabulary())))
```

输出如下所示：

```
1287 ---> silent
313 ---> night
Vocabulary size: 10000
```

在训练模型之前的最后一步，我们将把之前创建的 `TextVectorization` 层应用于我们的数据。我们可以用以下代码来完成：

```python
train_ds = raw_train_ds.map(vectorize_text)
val_ds = raw_val_ds.map(vectorize_text)
test_ds = raw_test_ds.map(vectorize_text)
```

### 配置数据集以提升性能

处理如此大量的数据时，会出现性能问题。为了最大限度地减少瓶颈，我们需要先做几件事。

`.cache()` 函数会在数据加载后将其保留在内存中。这减少了数据集加载的瓶颈。我们不会深入探讨内存的存储方式，因为这不是我们项目的主要关注点，但需要知道此函数在数据集加载时能提高效率。

`.prefetch()` 函数可以将数据预处理与模型执行重叠，从而加快训练速度。

我们可以使用以下代码对数据应用前面提到的两个函数：

```python
AUTOTUNE = tf.data.AUTOTUNE

train_ds = train_ds.cache().prefetch(buffer_size=AUTOTUNE)
val_ds = val_ds.cache().prefetch(buffer_size=AUTOTUNE)
test_ds = test_ds.cache().prefetch(buffer_size=AUTOTUNE)
```

### 创建模型

在完成前面的所有步骤后，我们终于可以创建模型了！

我们可以使用以下代码完成：

```python
embedding_dim = 16

model = tf.keras.Sequential([
layers.Embedding(max_features + 1, embedding_dim),
layers.Dropout(0.2),
layers.GlobalAveragePooling1D(),
layers.Dropout(0.2),
layers.Dense(1)])
model.summary()
```

模型会经历一系列步骤，这些步骤将在下一页中解释。

顺序步骤：

1. **嵌入层**：此层获取我们为每个词元分配的整数，并查找每个词的嵌入向量。这些向量在模型训练过程中学习。向量为输出数组增加了额外维度。向量的维度为（批次，序列，嵌入维度）。

2. **Dropout层**：Dropout层会随机将输入值设置为0。这通过向模型中“抛入干扰”来防止过拟合，使其不会过度适应训练样本。在本例中，其设置为0.2。

3. **全局平均池化1D**：此层通过对所有样本取平均，为每个样本返回相同大小的输出向量。这样，尽管训练样本的长度可能不同，但模型能够以相同方式处理所有样本。

4. **稠密层**：输出向量随后通过稠密层。稠密层与其前所有层的神经元相连，因此得名。它确保每一层都从上一层接收输入。稠密层只有一个输出节点。

### 损失函数和优化器

模型需要损失函数和优化器来改进自身。在对样本进行训练后，模型需要一种基于所学内容改进自身的方法。这可以通过损失函数和优化器实现。

我们的问题是一个二元分类问题。这意味着在对评论进行分类时，模型会输出每个评论是正面还是负面的概率。由于我们的模型是二元分类且输出概率，我们将使用 `losses.BinaryCrossentropy` 损失函数。我们将使用的优化器是 `adam`。Adam 将帮助根据损失函数的输出来改变模型以改进它。

我们可以使用以下代码应用损失函数和优化器：

```python
model.compile(loss=losses.BinaryCrossentropy(from_logits=True),
             optimizer='adam',
             metrics=tf.metrics.BinaryAccuracy(threshold=0.0))
```

### 训练模型

既然我们已经设置好了模型，我们就可以开始训练它。我们可以使用以下代码进行训练：

```python
epochs = 10
history = model.fit(
train_ds,
validation_data=val_ds,
epochs=epochs)
```

我们将 `epochs` 设置为10，因此模型将训练10次迭代。我们输入了之前创建的文件。`train_ds` 是训练数据，而 `val_ds` 是验证数据。

输出将类似这样：

```
Epoch 1/10
625/625 [==============================] - 3s 4ms/step - loss: 0.6633 - binary_accuracy: 0.6982 - val_loss: 0.6142 - val_binary_accuracy: 0.7726
Epoch 2/10
625/625 [==============================] - 2s 3ms/step - loss: 0.5479 - binary_accuracy: 0.8020 - val_loss: 0.4978 - val_binary_accuracy: 0.8230
...
Epoch 9/10
625/625 [==============================] - 2s 3ms/step - loss: 0.2457 - binary_accuracy: 0.9103 - val_loss: 0.2961 - val_binary_accuracy: 0.8778
Epoch 10/10
625/625 [==============================] - 2s 3ms/step - loss: 0.2318 - binary_accuracy: 0.9166 - val_loss: 0.2915 - val_binary_accuracy: 0.8784
```

（为了节省空间，省略了中间几个epoch的输出）

### 评估模型

既然我们已经训练了模型，让我们看看它的表现如何。评估模型时，我们将得到两个值。一个是损失，它是一个代表误差的数字。数字越低越好，因为这意味着误差越小。另一个是准确率，它代表模型在分类电影评论时的表现。

我们可以使用以下代码评估我们的模型：

```python
loss, accuracy = model.evaluate(test_ds)

print("Loss: ", loss)
print("Accuracy: ", accuracy)
```

输出将类似这样：

```
Loss: 0.30995428562164307
Accuracy: 0.8739200234413147
```

仅仅经过一点训练，当我们的模型试图识别正面和负面评论时，就达到了87.39%的准确率。

如果你增加epoch的数量，模型将达到更高的准确率；然而，训练需要更长的时间。这是即使是更大的模型也需要权衡的地方。由于模型庞大以及科学家或工程师处理的数据量巨大，训练一个模型有时需要数天或数周。他们必须在训练时间与模型效率之间进行优化。

### 准确率随时间变化图

我们现在将创建一个图表，展示模型准确率随时间的变化情况。这有助于直观地理解模型运行时发生的事情。

为了绘制模型运行时的数据图表，我们需要一种访问数据的方法。这些数据存储在我们之前执行 `model.fit()` 时创建的 History 对象中。

输入以下代码来设置 history 对象：

```python
history_dict = history.history
history_dict.keys()
```

输出应如下所示：

```
dict_keys(['loss', 'binary_accuracy', 'val_loss', 'val_binary_accuracy'])
```

如果你注意到，训练期间总共监控了四个指标。

我们可以使用以下代码绘制损失图：

```python
acc = history_dict['binary_accuracy']
val_acc = history_dict['val_binary_accuracy']
loss = history_dict['loss']
val_loss = history_dict['val_loss']
epochs = range(1, len(acc) + 1)
plt.plot(epochs, loss, 'bo', label='Training loss')
plt.plot(epochs, val_loss, 'b', label='Validation loss')
plt.title('Training and validation loss')
plt.xlabel('Epochs')
plt.ylabel('Loss')
plt.legend()
plt.show()
```

输出如下：

![](img/f1918ddc7083a414b6aa3594d88704d8_69_0.png)

如你所见，随着模型训练的深入，训练损失降低了。这意味着我们的模型随着时间的推移和每个epoch的结束而得到改进。

现在，我们需要可视化准确率随时间的变化。我们可以使用以下代码完成：

```python
plt.plot(epochs, acc, 'bo', label='Training acc')
plt.plot(epochs, val_acc, 'b', label='Validation acc')
plt.title('Training and validation accuracy')
plt.xlabel('Epochs')
plt.ylabel('Accuracy')
plt.legend(loc='lower right')
plt.show()
```

输出如下：

![](img/f1918ddc7083a414b6aa3594d88704d8_70_0.png)

训练准确率在每个epoch后都有所增加，这意味着我们的模型变得更好了。我们希望训练准确率增加，训练损失减少。在每个epoch之后，这些值的变化幅度会减小。例如，在开始时，训练准确率大幅增加，但在后续的每个epoch后趋于平稳。训练损失也是如此。它在开始时急剧下降，但随后随着时间的推移，下降速度变慢。

验证损失和准确率的趋势与训练损失和准确率略有不同。当训练损失持续下降时，验证损失触底。同样，当训练准确率仍在上升时，验证准确率达到峰值。这意味着模型出现了过拟合，因为它在训练数据上的表现优于在验证数据（新数据）上的表现。

在这种情况下，一种停止过拟合的方法是在验证准确率达到峰值时停止训练。这可以防止模型训练过度并持续在训练数据上过拟合。一个简单的方法是实现 `tf.keras.callbacks.EarlyStopping` 回调函数。

不过，我们暂时不会深入探讨这个问题。

### 导出模型

我们的模型已经完成了！与其让其闲置，我们可以将其保存下来，用于未来的数据。现在，我们将着手保存和导出模型。

在导出模型之前，我们需要做一些修改。在构建模型时，我们在数据传入模型之前使用了一个`TextVectorization`层。但是，如果我们现在就以当前形式导出并使用模型，数据将不会经过`TextVectorization`层。为了解决这个问题，我们需要将`TextVectorization`层放入模型中。为此，我们将创建一个与旧模型完全相同的新模型，只是它包含了`TextVectorization`层。

我们可以通过以下代码实现这一点：

```python
export_model = tf.keras.Sequential([
  vectorize_layer,
  model,
  layers.Activation('sigmoid')
])

export_model.compile(
    loss=losses.BinaryCrossentropy(from_logits=False),
    optimizer="adam", metrics=['accuracy']
)

loss, accuracy = export_model.evaluate(raw_test_ds)
print(accuracy)
```

现在我们已经导出了这个新且改进的模型，我们可以实际使用它了！

使用模型只需输入：

```python
export_model.fit()
```

我们需要一些示例来使用模型，那么让我们创建一些。

我们可以通过以下代码实现：

```python
examples = [
    "The movie was awesome",
    "The movie was good",
    "The movie was terrible..."
]
```

现在，我们只需输入以下内容：

```python
export_model.predict(examples)
```

我们的输出应该类似于：

```
array([[0.58980715],
       [0.54284245],
       [0.3705216]], dtype=float32)
```

再次恭喜！项目2已经完成。你从互联网上获取了一个数据集（IMDB电影评论）并下载到你的程序中。

然后你构建并训练了一个模型，通过情感分析来识别正面和负面评论。

现在我们将继续进行项目3。



## 项目3：使用TensorFlow Hub进行文本分类

![](img/f1918ddc7083a414b6aa3594d88704d8_75_0.png)

“这是一部**非常棒**的电影！”

真的是这样吗？

项目2涉及如何进行基本的文本分类，它包含了许多步骤。在项目3中，我们将进行一个略微不同的、更高级的版本，它需要的步骤更少，效果更好。我们将通过使用TensorFlow Hub来实现这一点。

[TensorFlow Hub](https://www.tensorflow.org/hub) 是一个机器学习模型的存储库。它对我们的目标极其有用，因为我们将使用一个专为文本分类设计的机器学习模型。网站上还有大量其他资源，所以请去看看吧！

我们将再次通过二元分类进行情感分析，那么让我们开始吧！这个项目的代码可以在以下地址找到：[https://colab.research.google.com/drive/1i_tJiSZXRKyvE_?usp=sharing](https://colab.research.google.com/drive/1i_tJiSZXRKyvE_?usp=sharing)

让我们首先导入所需的库：

```
import os
import numpy as np
import tensorflow as tf
import tensorflow_hub as hub
import tensorflow_datasets as tfds
```

如你所见，我们正在将TensorFlow Hub以及其他一些东西导入到我们的代码中以供使用。

### 导入我们的IMDB数据

```
train_data, validation_data, test_data = tfds.load(
    name="imdb_reviews",
    split=('train[:60%]', 'train[60%:]', 'test'),
    as_supervised=True)
```

如你所见，我们的数据被分开了。训练数据已被分成60/40的比例，分别用于训练和验证。

让我们尝试理解一些我们导入的数据。我们可以通过以下代码查看前10个示例：

```
train_examples_batch, train_labels_batch = next(iter(train_data.batch(10)))
train_examples_batch
```

输出应该类似于这样（为了节省空间，只包含了前几个示例）：

```
<tf.Tensor: shape=(10,), dtype=string, numpy=
array([b"This was an absolutely terrible movie. Don't be
lured in by Christopher Walken or Michael Ironside. Both
are great actors, but this must simply be their worst role in
history. Even their great acting could not redeem this movie's
ridiculous storyline. This movie is an early nineties US
propaganda piece. The most pathetic scenes were those when
the Columbian rebels were making their cases for
revolutions. Maria Conchita Alonso appeared phony, and her
pseudo-love affair with Walken was nothing but a pathetic
emotional plug in a movie that was devoid of any real
meaning. I am disappointed that there are movies like this,
ruining actor's like Christopher Walken's good name. I could
barely sit through it.",

b'I have been known to fall asleep during films, but this is usually due to a combination of things including, really tired, being warm and comfortable on the sette and having just eaten a lot. However on this occasion I fell asleep because the film was rubbish. The plot development was constant. Constantly slow and boring. Things seemed to happen, but with no explanation of what was causing them or why. I admit, I may have missed part of the film, but i watched the majority of it and everything just seemed to happen of its own accord without any real concern for anything else. I cant recommend this film at all.'

b'Mann photographs the Alberta Rocky Mountains in a superb fashion, and Jimmy Stewart and Walter Brennan give enjoyable performances as they always seem to do. <br /><br />But come on Hollywood - a Mountie telling the people of Dawson City, Yukon to elect themselves a marshal (yes a marshal!) and to enforce the law themselves, then gunfighters battling it out on the streets for control of the town? <br /><br />Nothing even remotely resembling that happened on the Canadian side of the border during the Klondike gold rush. Mr. Mann and company appear to have mistaken Dawson City for Deadwood, the Canadian North for the American Wild West.<br /><br />Canadian viewers be prepared for a Reefer Madness type of enjoyable howl with this ludicrous plot, or, to shake your head in disgust.'
```

如你所见，数据是原始的、未经编辑的，仍然包含所有多余的字符，不过，我们稍后会处理这些问题。现在，我们专注于数据的格式以及它是如何被标记的。

事实上，我们可以通过以下代码查看前10个标签：

```
train_labels_batch
```

输出如下：

```
<tf.Tensor: shape=(10,), dtype=int64, numpy=array([0, 0, 0, 1, 1, 1, 0, 0, 0, 0])>
```

每个电影评论都附带了0或1。0表示负面电影评论，1表示正面电影评论。

### 构建模型

现在我们将开始构建模型，这比上次要容易一些。在构建模型时，我们需要考虑几件事：

1. 如何表示数据
2. 模型将使用多少层
3. 我们希望模型有多大

因为我们的数据全是文本，一种我们可以向模型表示数据的方法是使用嵌入向量。嵌入向量从我们的句子中提取单词，并将相似的单词归在一起。这种方法为我们提供了几个好处：

1. 我们不必担心文本预处理，因为嵌入消除了预处理的需要。
2. 得益于先前的训练。嵌入层已经经过预先训练，因为它是从TensorFlow Hub获取的。这为我们节省了时间，因为我们不必自己进行训练。
3. 嵌入层使得所有数据大小相同，这样模型在处理大量数据时训练起来更容易。

在这个项目中，我们将使用来自TensorFlow Hub的一个**预训练文本嵌入模型**，名为[google/nnlm-en-dim50/2](https://tfhub.dev/google/nnlm-en-dim50/2)。

TensorFlow Hub上还有其他几个文本嵌入模型，但我们将坚持使用这一个。

让我们创建嵌入层。我们可以通过以下代码实现：

```
embedding = "https://tfhub.dev/google/nnlm-en-dim50/2"
hub_layer = hub.KerasLayer(embedding, input_shape=[],
                           dtype=tf.string, trainable=True)
hub_layer(train_examples_batch[:3])
```

输出应该类似于这样（为了节省空间，已截断）：

```
<tf.Tensor: shape=(3, 50), dtype=float32, numpy=
array([[ 0.5423195 , -0.0119017 ,  0.06337538,
0.06862972, -0.16776837,
-0.10581174, 0.16865303, -0.04998824,
-0.31148055, 0.07910346,
0.15442263, 0.01488662, 0.03930153, 0.1977271,
-0.12215476,
-0.04120981, -0.2704109,
-0.21922152, 0.26517662, -0.80739075,
0.25833532, -0.3100421, 0.28683215, 0.1943387,
-0.29036492,
0.03862849, -0.7844411, -0.0479324, 0.4110299,
-0.36388892,
-0.58034706, 0.30269456, 0.3630897,
-0.15227164, -0.44391504,
0.19462997, 0.19528408, 0.05666234, 0.2890704,
-0.28468323,
-0.00531206, 0.0571938, -0.3201318,
-0.04418665, -0.08550783,
```

现在我们用以下代码构建完整的模型：

```
model = tf.keras.Sequential()
model.add(hub_layer)
model.add(tf.keras.layers.Dense(16, activation='relu'))
model.add(tf.keras.layers.Dense(1))

model.summary()
```

输出如下所示：

模型："sequential"

| 层（类型） | 输出形状 | 参数数量 |
| --- | --- | --- |
| keras_layer (KerasLayer) | (None, 50) | 48190600 |
| dense (Dense) | (None, 16) | 816 |
| dense_1 (Dense) | (None, 1) | 17 |

总参数：48,191,433
可训练参数：48,191,433
不可训练参数：0

在代码中，第一层是来自TensorFlow Hub的预训练保存模型，用于将字符串映射为嵌入向量。我们使用的预训练模型会将每个句子拆分为词元，然后嵌入每个词元，最后将它们全部组合在一起。我们得到的向量大小为：

样本数 X 嵌入维度。

从嵌入层生成的输出向量是一个固定向量，然后通过一个包含16个隐藏单元或节点的密集连接层。

最后一层也是密集连接的，并通过单个节点输出。

**损失函数和优化器：** 模型已经构建，但它仍然需要损失函数和优化器来随时间改进。因为这是一个二元分类问题，我们将为模型使用二元交叉熵损失函数。

有几种损失函数可以使用，但最适合二元分类的可能是二元交叉熵。

我们可以用以下代码定义损失函数：

```
model.compile(optimizer='adam',
    loss=tf.keras.losses.BinaryCrossentropy(from_logits=True),
    metrics=['accuracy'])
```

**训练模型：** 我们将用10个epoch或迭代来训练模型，批量大小为512，这意味着每个epoch将向模型传入512个样本。

我们可以用以下代码训练模型：

```
history = model.fit(train_data.shuffle(10000).batch(512),
            epochs=10,
            validation_data=validation_data.batch(512),
            verbose=1)
```

输出将类似于：

```
Epoch 1/10
30/30 [==============================] - 4s 69ms/step - loss: 0.6458 - accuracy: 0.5411 - val_loss: 0.5995 - val_accuracy: 0.5900
Epoch 2/10
30/30 [==============================] - 4s 100ms/step - loss: 0.5359 - accuracy: 0.6899 - val_loss: 0.4956 - val_accuracy: 0.7347
Epoch 3/10
30/30 [==============================] - 3s 66ms/step - loss: 0.4049 - accuracy: 0.8167 - val_loss: 0.3975 - val_accuracy: 0.8207
Epoch 4/10
30/30 [==============================] - 3s 70ms/step - loss: 0.2929 - accuracy: 0.8873 - val_loss: 0.3465 - val_accuracy: 0.8527
Epoch 5/10
30/30 [==============================] - 3s 66ms/step - loss: 0.2158 - accuracy: 0.9233 - val_loss: 0.3199 - val_accuracy: 0.8576
Epoch 6/10
30/30 [==============================] - 3s 67ms/step - loss: 0.1602 - accuracy: 0.9487 - val_loss: 0.3097 - val_accuracy: 0.8625
Epoch 7/10
30/30 [==============================] - 3s 67ms/step - loss: 0.1176 - accuracy: 0.9656 - val_loss: 0.3083 - val_accuracy: 0.8681
Epoch 8/10
30/30 [==============================] - 3s 64ms/step - loss: 0.0864 - accuracy: 0.9779 - val_loss: 0.3140 - val_accuracy: 0.8671
Epoch 9/10
30/30 [==============================] - 3s 68ms/step - loss: 0.0627 - accuracy: 0.9875 - val_loss: 0.3216 - val_accuracy: 0.8692
Epoch 10/10
30/30 [==============================] - 3s 66ms/step - loss: 0.0457 - accuracy: 0.9922 - val_loss: 0.3329 - val_accuracy: 0.8688
```

**评估模型：** 我们现在可以看看模型的表现如何。我们可以根据我们得到的两个值来评估：准确率和损失。

要评估模型，我们可以输入以下代码：

```
results = model.evaluate(test_data.batch(512),
verbose=2)

for name, value in zip(model.metrics_names, results):
    print("%s: %.3f" % (name, value))
```

输出如下所示：

```
49/49 - 2s - loss: 0.3597 - accuracy: 0.8541
loss: 0.360
accuracy: 0.854
```

仅经过少量训练，模型就获得了超过85%的准确率。这当然是在很少训练的情况下完成的。我们只进行了10次迭代。如果模型训练更多，准确率可以达到95%。

项目3现在完成了，它比项目2简单得多。我们使用了现有代码来加速项目。在开发领域，很多代码都是通过库、代码仓库等方式重用的。一切都在于重用、减少和回收。

## 项目4：预测燃油效率



![](img/f1918ddc7083a414b6aa3594d88704d8_88_0.png)

回归的目标是根据先前数据预测输入的值。在我们的例子中，我们将预测汽车的燃油效率。我们将使用 Auto MPG 数据集来训练模型。该数据集包含来自 1970 年代和 1980 年代的汽车数据。我们将向模型提供许多不同的汽车特征，例如气缸数、马力、重量等，模型将负责输出汽车的燃油效率（MPG）。我们将在下一页开始。这个项目的代码可以在以下地址找到：[https://colab.research.google.com/drive/1IIZns8?usp=sharing](https://colab.research.google.com/drive/1IIZns8?usp=sharing)

```
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns
np.set_printoptions(precision=3, suppress=True)
```

我们将首先导入库。如果你注意到，这次有新的库。那就是 Seaborn 库和 pandas 库。Seaborn 库是一个数据可视化库，与 matplotlib 配合使用。Pandas 库有助于更好地构建和管理我们的数据。

最后一条命令`np.set_printoptions`使 numpy 的输出更易于阅读。

接下来，我们将导入 tensorflow：

```
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras import layers
```

**下载数据：** 我们需要做的第一件事是下载数据。我们将从 UC Irvine 网站下载 Auto MPG 数据集。我们可以用以下代码完成：

```
url = 'http://archive.ics.uci.edu/ml/machine-learning-databases/auto-mpg/auto-mpg.data'
column_names = ['MPG', 'Cylinders', 'Displacement', 'Horsepower', 'Weight', 'Acceleration', 'Model Year', 'Origin']
```

```
raw_dataset = pd.read_csv(url, names=column_names,
    na_values='?', comment='\t',
    sep=' ', skipinitialspace=True)
```

我们已经设置了列名，这些是将输入模型进行训练的信息。

接下来我们需要做的是创建数据集。我们可以用以下代码完成：

```
dataset = raw_dataset.copy()
dataset.tail()
```

### 清洗数据：

数据集中包含一些未知值，因此我们可以用以下代码进行清洗：

```
dataset.isna().sum()
```

输出如下所示：

| 特征 | 计数 |
| --- | --- |
| MPG | 0 |
| Cylinders | 0 |
| Displacement | 0 |
| Horsepower | 6 |
| Weight | 0 |
| Acceleration | 0 |
| Model Year | 0 |
| Origin | 0 |

dtype: int64

为了简单起见，我们将删除一行，你可以用以下代码完成：

```
dataset = dataset.dropna()
```

`Origin`（来源）类别不是数值，因此我们需要为数据集中的每个原产国编码数值。我们可以用以下代码完成：

```
dataset['Origin'] = dataset['Origin'].map({1: 'USA', 2: 'Europe', 3: 'Japan'})
```

正如你所见，每个国家被赋予一个唯一的数字。例如，美国是 1。

通过以下代码，我们可以快速查看上述操作的结果：

```
dataset = pd.get_dummies(dataset, columns=['Origin'],
prefix='', prefix_sep='')
dataset.tail()
```

输出结果如下所示（由于单行表格无法在一页内显示，因此被拆分为两个表格）：

| MPG | Cylinders | Displacement | H... |
|---|---|---|---|
| 27.0 | 4 | 140.0 | 8... |
| 44.0 | 4 | 97.0 | 5... |
| 32.0 | 4 | 135.0 | 8... |
| 28.0 | 4 | 120.0 | 7... |
| 31.0 | 4 | 119.0 | 8... |

| Europe | Japan | USA |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 0 | 0 |

### 将数据划分为训练集和测试集：

现在，我们将数据分为两类。训练集用于训练模型，测试集则在最后用于评估。

我们可以通过以下代码完成此操作：

```
train_dataset = dataset.sample(frac=0.8, random_state=0)
test_dataset = dataset.drop(train_dataset.index)
```

### 查看数据：

我们可以通过以下代码查看数据的大致情况：

```
sns.pairplot(train_dataset[['MPG', 'Cylinders',
'Displacement', 'Weight']], diag_kind='kde')
```

![](img/f1918ddc7083a414b6aa3594d88704d8_95_0.png)

如图所示，所有数据都已可视化在不同的图表中。

我们也可以通过以下代码查看总体统计数据：

```
train_dataset.describe().transpose()
```

输出结果如下：

| | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| MPG | 314.0 | 23.310510 | 7.728652 | 10.0 | 17.00 | 22.0 | 28.95 | 46.6 |
| Cylinders | 314.0 | 5.477707 | 1.699788 | 3.0 | 4.00 | 4.0 | 8.00 | 8.0 |
| Displacement | 314.0 | 195.318471 | 104.331589 | 68.0 | 105.50 | 151.0 | 265.75 | 455.0 |
| Horsepower | 314.0 | 104.869427 | 38.096214 | 46.0 | 76.25 | 94.5 | 128.00 | 225.0 |
| Weight | 314.0 | 2990.251592 | 843.898596 | 1649.0 | 2256.50 | 2822.5 | 3608.00 | 5140.0 |
| Acceleration | 314.0 | 15.559236 | 2.789230 | 8.0 | 13.80 | 15.5 | 17.20 | 24.8 |
| Model Year | 314.0 | 75.898089 | 3.675642 | 70.0 | 73.00 | 76.0 | 79.00 | 82.0 |
| Europe | 314.0 | 0.178344 | 0.383413 | 0.0 | 0.00 | 0.0 | 0.00 | 1.0 |
| Japan | 314.0 | 0.197452 | 0.398712 | 0.0 | 0.00 | 0.0 | 0.00 | 1.0 |
| USA | 314.0 | 0.624204 | 0.485101 | 0.0 | 0.00 | 1.0 | 1.00 | 1.0 |

### 从特征中分离标签：

我们正在将标签与特征分开，因为标签是模型将要训练预测的目标值。我们可以通过以下代码完成此操作：

```
train_features = train_dataset.copy()
test_features = test_dataset.copy()

train_labels = train_features.pop('MPG')
test_labels = test_features.pop('MPG')
```

### 归一化：

在归一化数据之前，我们先来看看数据在取值范围上的差异。我们可以通过以下代码实现：

```
train_dataset.describe().transpose()[['mean', 'std']]
```

输出结果如下：

| | mean | std |
|---|---|---|
| MPG | 23.310510 | 7.728652 |
| Cylinders | 5.477707 | 1.699788 |
| Displacement | 195.318471 | 104.331589 |
| Horsepower | 104.869427 | 38.096214 |
| Weight | 2990.251592 | 843.898596 |
| Acceleration | 15.559236 | 2.799230 |
| Model Year | 75.898089 | 3.675642 |
| Europe | 0.178344 | 0.383413 |
| Japan | 0.197452 | 0.398712 |
| USA | 0.624204 | 0.485101 |

我们需要对数据进行归一化，这样不同量纲的数据就不会对模型产生不同的影响。如果数值处于不同的尺度，当它们被相乘以计算权重时，权重将会完全错误，因此我们必须对数据进行归一化。

我们可以使用 TensorFlow 内置的归一化器轻松完成此操作。我们可以通过以下代码实现：

```
normalizer = tf.keras.layers.Normalization(axis=-1)
```

现在我们已经为数据构建了归一化器，我们需要将其应用于训练数据。我们可以通过以下代码实现：

```
normalizer.adapt(np.array(train_features))
```

我们可以通过以下代码可视化这一变化：

```
print(normalizer.mean.numpy())
```

输出结果如下：

```
[[
  5.478 195.318 104.869 2990.252 15.559 75.898 0.178 0.197
  0.624]]
```

如你所见，数据已经过变换和归一化处理。

我们可以通过以下代码查看所做的更改：

```
first = np.array(train_features[:1])

with np.printoptions(precision=2, suppress=True):
    print('First example:', first)
    print()
    print('Normalized:', normalizer(first).numpy())
```

输出结果如下：

```
First example:
[[  4.  90.  75. 2125.  14.5  74.   0.   0.   1. ]]
Normalized: [[-0.87 -1.01 -0.79 -1.03 -0.38 -0.52 -0.47 -0.5  0.78]]
```

### 线性回归：

我们将使用线性回归来寻找变量与 MPG（每加仑英里数）之间的模式和关联。首先，我们将从单变量线性回归开始。

我们将尝试从马力（Horsepower）来预测 MPG。

这需要经过两个步骤：

- 1. 使用`tf.keras.layers.Normalization`对马力向量进行归一化。
- 2. 使用线性变换 (`y = mx+b`) 通过线性层产生一个输出。我们将使用`tf.keras.layers.dense`来实现。

我们可以通过`input_shape`参数设置输入数量。首先，我们将使用 numpy 为马力创建一个数组。

然后使用我们之前讨论过的归一化步骤。

我们可以通过以下代码实现：

```
horsepower = np.array(train_features['Horsepower'])
horsepower_normalizer = layers.Normalization(input_shape=[1,], axis=None)
horsepower_normalizer.adapt(horsepower)
```

现在我们也可以构建 Keras 序贯模型。

这可以通过以下代码完成：

```
horsepower_model = tf.keras.Sequential([
  horsepower_normalizer,
  layers.Dense(units=1)
])
horsepower_model.summary()
```

输出结果如下：

```
Model: "sequential"
_________________________________________________________________
 Layer (type)                Output Shape              Param #   
=================================================================
 normalization_1 (Normalizat (None, 1)                 3         
 dense (Dense)               (None, 1)                 2         
=================================================================
Total params: 5
Trainable params: 2
Non-trainable params: 3
_________________________________________________________________
Total params: 5
Trainable params: 2
Non-trainable params: 3
```

如前所述，该模型将从马力预测 MPG。我们可以使用前 10 个马力数据点来训练模型，代码如下：

```
horsepower_model.predict(horsepower[:10])
```

输出结果如下：

```
array([[ 0.383],
       [ 0.216],
       [-0.707],
       [ 0.537],
       [ 0.486],
       [ 0.191],
       [ 0.576],
       [ 0.486],
       [ 0.127],
       [ 0.216]], dtype=float32)
```

模型构建完成后，我们需要设置训练过程并配置损失函数和优化器。

我们可以通过以下代码实现：

```
horsepower_model.compile(
    optimizer=tf.optimizers.Adam(learning_rate=0.1),
    loss='mean_absolute_error')
```

配置好训练过程后，我们可以训练模型 100 个周期，代码如下：

```
%%time
history = horsepower_model.fit(
    train_features['Horsepower'],
    train_labels,
    epochs=100,
    # Suppress logging.
    verbose=0,
    # Calculate validation results on 20% of the training data.
    validation_split = 0.2)
```

输出结果如下：

```
CPU times: user 3.73 s, sys: 738 ms, total: 4.47 s
Wall time: 2.84 s
```

我们可以通过以下代码可视化训练模型的进展：

```
hist = pd.DataFrame(history.history)
hist['epoch'] = history.epoch
hist.tail()
```

| loss | val_loss | epoch |
|---|---|---|
| 3.806118 | 4.191990 | 95 |
| 3.804530 | 4.188096 | 96 |
| 3.802698 | 4.211971 | 97 |
| 3.805086 | 4.203719 | 98 |
| 3.803676 | 4.188722 | 99 |

我们可以通过以下代码绘制训练模型的进展：

```
def plot_loss(history):
  plt.plot(history.history['loss'], label='loss')
  plt.plot(history.history['val_loss'], label='val_loss')
  plt.ylim([0, 10])
  plt.xlabel('Epoch')
  plt.ylabel('Error [MPG]')
  plt.legend()
  plt.grid(True)
```

```
plot_loss(history)
```

输出结果如下：

### 多输入线性回归



# 多输入线性回归

多输入线性回归与单输入线性回归有些相似。我们仍然可以使用基本的`y = mx+b`公式，但此时`m`将是一个矩阵，`b`将是一个向量。

我们将再次使用线性回归的两步系统。第一层是我们之前创建的归一化层。我们可以使用以下代码来实现它：

我们可以使用以下代码来收集训练结果：

```python
test_results = {}

test_results['horsepower_model'] = horsepower_model.evaluate(
    test_features['Horsepower'],
    test_labels, verbose=0)
```

因为我们现在处理的是单变量线性回归，所以可视化模型的预测要容易得多。

我们可以使用以下代码来实现这一点：

```python
x = tf.linspace(0.0, 250, 251)
y = horsepower_model.predict(x)
```

```python
def plot_horsepower(x, y):
  plt.scatter(train_features['Horsepower'], train_labels,
              label='Data')
  plt.plot(x, y, color='k', label='Predictions')
  plt.xlabel('Horsepower')
  plt.ylabel('MPG')
  plt.legend()
```

```python
plot_horsepower(x,y)
```

输出如下所示：

![](img/f1918ddc7083a414b6aa3594d88704d8_107_0.png)

如图所示，线性回归已被应用于预测`MPG`的数据。

如果我们使用`model.predict`来预测值，对于每个样本我们只能得到1个输出。我们可以通过以下代码看到这一点：

```python
linear_model.predict(train_features[:10])
```

输出如下所示：

```
array([[-1.466],
       [-0.577],
       [ 0.188],
       [-0.129],
       [ 1.447],
       [ 0.326],
       [ 1.413],
       [ 0.319],
       [-0.425],
       [ 0.177]], dtype=float32)
```

当我们想要使用我们的模型时，模型的权重将已经内置在其中。我们可以使用以下代码来查看它们：

```python
linear_model.layers[1].kernel
```

输出如下所示：

```
<tf.Variable 'dense_1/kernel:0' shape=(9, 1)
dtype=float32, numpy=
array([[ 0.569],
       [ 0.291],
       [-0.539],
       [ 0.373],
       [-0.113],
       [ 0.52 ],
       [-0.011],
       [ 0.625],
       [-0.239]], dtype=float32)>
```

我们可以使用以下代码来训练我们的多输入模型：

```python
linear_model.compile(
optimizer=tf.optimizers.Adam(learning_rate=0.1),
loss='mean_absolute_error')
```

```python
%%time
history = linear_model.fit(
    train_features,
    train_labels,
    epochs=100,
    # 抑制日志记录。
    verbose=0,
    # 在20%的训练数据上计算验证结果。
    validation_split = 0.2)
```

输出如下所示：

```
CPU times: user 3.96 s, sys: 721 ms, total: 4.68 s
Wall time: 2.95 s
```

因为我们使用了多个输入，而不仅仅是单一的马力输入，所以多输入模型的损失将小得多，因为模型有更多数据可供使用。我们可以使用以下代码来可视化损失：

```python
plot_loss(history)
```

输出如下所示：

![](img/f1918ddc7083a414b6aa3594d88704d8_111_0.png)

我们可以使用以下代码来收集我们的数据以备后用：

```python
test_results['linear_model'] = linear_model.evaluate(test_features, test_labels, verbose=0)
```

# 使用深度神经网络（DNN）进行回归

我们将通过深度神经网络（DNN）进一步推进我们的回归。

之前，我们进行了单输入和多输入线性回归。虽然这很好，但由于并非所有数据点都是线性的，所以损失相当高。我们将通过DNN采用更好的回归方法。

我们将构建单输入和多输入DNN。

因为DNN更复杂，我们将会有更多的层：

- 像之前一样的归一化层
- 两个非线性的隐藏层
- 一个线性的单输出层

我们将要创建的两个模型使用相同的编译器，因此我们可以使用以下代码来构建它：

```python
def build_and_compile_model(norm):
    model = keras.Sequential([
        norm,
        layers.Dense(64, activation='relu'),
        layers.Dense(64, activation='relu'),
        layers.Dense(1)
    ])

    model.compile(loss='mean_absolute_error',
                  optimizer=tf.keras.optimizers.Adam(0.001))
    return model
```

## 单输入DNN

现在，我们将创建我们的单输入DNN。

就像我们创建的单输入线性模型一样，我们将使用马力作为输入。

我们可以使用以下代码来实现这一点：

```python
dnn_horsepower_model =
build_and_compile_model(horsepower_normalizer)
```

它的参数比以前多，因此我们可以使用以下代码来查看其中一些参数：

```python
dnn_horsepower_model.summary()
```

模型: "sequential_2"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| normalization_1 (归一化层) | (None, 1) | 3 |
| dense_2 (全连接层) | (None, 64) | 128 |
| dense_3 (全连接层) | (None, 64) | 4160 |
| dense_4 (全连接层) | (None, 1) | 65 |

总参数: 4,356  
可训练参数: 4,353  
不可训练参数: 3

现在我们将使用以下代码来训练我们的模型：

```python
%%time
history = dnn_horsepower_model.fit(
    train_features['Horsepower'],
    train_labels,
    validation_split=0.2,
    verbose=0, epochs=100)
```

输出如下所示：

```
CPU times: user 4.2 s, sys: 683 ms, total: 4.88 s
Wall time: 3.24 s
```

我们可以使用以下代码来观察损失：

```python
plot_loss(history)
```

输出如下所示：

![](img/f1918ddc7083a414b6aa3594d88704d8_115_0.png)

损失比线性模型的损失小，但只小了一点。

现在让我们绘制函数的预测。我们可以使用以下代码来实现这一点：

```python
x = tf.linspace(0.0, 250, 251)
y = dnn_horsepower_model.predict(x)
```

```python
plot_horsepower(x, y)
```

输出如下所示：

![](img/f1918ddc7083a414b6aa3594d88704d8_116_0.png)

该模型利用了非线性的特性，如你所见，它比线性模型更好地匹配了数据。

我们可以再次收集数据以备后用：

```python
test_results['dnn_horsepower_model'] = dnn_horsepower_model.evaluate(
    test_features['Horsepower'], test_labels,
    verbose=0)
```

## 使用DNN和多输入的回归

我们现在将重复之前的操作，但使用多输入。

我们可以使用以下代码来构建模型：

```python
dnn_model = build_and_compile_model(normalizer)
dnn_model.summary()
```

输出如下所示：

模型: "sequential_3"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| normalization (归一化层) | (None, 19) | 19 |
| dense_5 (全连接层) | (None, 64) | 640 |
| dense_6 (全连接层) | (None, 64) | 4160 |
| dense_7 (全连接层) | (None, 1) | 65 |

总参数: 4,884  
可训练参数: 4,865  
不可训练参数: 19

我们可以使用以下代码来训练我们的模型：

```python
%%time
history = dnn_model.fit(
    train_features,
    train_labels,
    validation_split=0.2,
    verbose=0, epochs=100)
```

输出如下所示：

```
CPU times: user 4.1 s, sys: 723 ms, total: 4.82 s
Wall time: 3.13 s
```

现在我们可以使用以下代码来查看损失：

```python
plot_loss(history)
```

输出如下所示：

![](img/f1918ddc7083a414b6aa3594d88704d8_118_0.png)

损失甚至比之前更小，这意味着多输入比我们之前的尝试更好地帮助训练了模型。

我们可以再次使用以下代码来收集测试结果：

```python
test_results['dnn_model'] =
dnn_model.evaluate(test_features, test_labels, verbose=0)
```

我们可以使用以下代码来查看测试集的性能：

```python
pd.DataFrame(test_results, index=['Mean absolute error [MPG]']).T
```

输出如下所示：

| | 平均绝对误差 [MPG] |
| :--- | :--- |
| **horsepower_model** | 3.638800 |
| **linear_model** | 2.522141 |
| **dnn_horsepower_model** | 2.884843 |
| **dnn_model** | 1.734838 |

现在我们可以使用以下代码在测试集上进行预测：

```python
test_predictions = dnn_model.predict(test_features).flatten()

a = plt.axes(aspect='equal')
plt.scatter(test_labels, test_predictions)
plt.xlabel('True Values [MPG]')
plt.ylabel('Predictions [MPG]')
lims = [0, 50]
plt.xlim(lims)
plt.ylim(lims)
_ = plt.plot(lims, lims)
```

输出如下所示：

这个模型的表现似乎相当不错。我们可以通过以下代码来检查误差分布情况：

```python
error = test_predictions - test_labels
plt.hist(error, bins=25)
plt.xlabel('Prediction Error [MPG]')
_ = plt.ylabel('Count')
```

输出结果如下所示：

![](img/f1918ddc7083a414b6aa3594d88704d8_121_0.png)

既然模型运行良好，我们可以用以下代码将其保存以备后用：

```python
dnn_model.save('dnn_model')
```

如果现在我们用以下代码重新加载该模型，会得到完全相同的结果：

```python
reloaded = tf.keras.models.load_model('dnn_model')

test_results['reloaded'] = reloaded.evaluate(
    test_features, test_labels, verbose=0)
```

```python
pd.DataFrame(test_results, index=['Mean absolute error [MPG]']).T
```

输出结果如下所示：

| 模型 | 平均绝对误差 [MPG] |
|---|---|
| horsepower_model | 3.636316 |
| linear_model | 2.443556 |
| dnn_horsepower_model | 2.970807 |
| dnn_model | 1.722730 |
| reloaded | 1.722730 |

至此，我们的最后一个项目——项目4，就结束了！

# 结语/后续项目

你已经完成了4个项目，掌握了机器学习的基础知识。在编程过程中经历了诸多曲折之后，你坚持了下来，最终到达了终点！

我祝愿你作为程序员和科学家的前路一帆风顺。为了帮助你进一步拓展知识，我附上了一些可以访问的链接。这些都不是我开发的资源，而是我发现有用的第三方资料。

- Coursera TensorFlow 实践专业证书课程：  
  https://www.coursera.org/professional-certificates/tensorflow-in-practice

- Replit.com - 一个类似于 Google Colab 的在线编程平台，支持多种编程语言  
  https://replit.com/

## Codecademy 机器学习课程

[https://www.codecademy.com/catalog/subject/machine-learning](https://www.codecademy.com/catalog/subject/machine-learning)

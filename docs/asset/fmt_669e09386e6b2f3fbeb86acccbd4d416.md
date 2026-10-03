
```python
weights = {
    'w1': tf.Variable(tf.truncated_normal([n_input, n_hidden1], stddev=0.1)),
    'w2': tf.Variable(tf.truncated_normal([n_hidden1, n_hidden2], stddev=0.1)),
    'w3': tf.Variable(tf.truncated_normal([n_hidden2, n_hidden3], stddev=0.1)),
    'out': tf.Variable(tf.truncated_normal([n_hidden3, n_output], stddev=0.1)),
}
```

我们给偏置一个常数值，只是一个很小的值，以确保在初始阶段，我们的张量能够被激活。这样，它们就会对传播过程有所贡献。我们将偏置和权重张量都存储在字典对象中，只是为了更方便地访问它们。

使用此代码定义你的偏置：

对于偏置，我们使用一个小的常数值，以确保张量在初始阶段被激活，从而对传播过程有所贡献。权重和偏置张量存储在字典对象中，以便于访问。将此代码添加到你的文件中以定义偏置：

`main.py`

```python
biases = {
    'b1': tf.Variable(tf.constant(0.1, shape=[n_hidden1])),
    'b2': tf.Variable(tf.constant(0.1, shape=[n_hidden2])),
    'b3': tf.Variable(tf.constant(0.1, shape=[n_hidden3])),
    'out': tf.Variable(tf.constant(0.1, shape=[n_output]))
}
```

现在我们可以设置网络层了。这需要我们定义用于张量操作的运算。将以下代码添加到你的文件中：

`main.py`

```python
layer_1 = tf.add(tf.matmul(X, weights['w1']), biases['b1'])
layer_2 = tf.add(tf.matmul(layer_1, weights['w2']), biases['b2'])
layer_3 = tf.add(tf.matmul(layer_2, weights['w3']), biases['b3'])
layer_drop = tf.nn.dropout(layer_3, keep_prob)
output_layer = tf.matmul(layer_3, weights['out']) + biases['out']
```

所有隐藏层都对前一层的输出和当前层的权重执行矩阵乘法。然后将偏置加到这些值上。当我们到达最后一个隐藏层时，会应用一个 dropout 操作，使用`keep_prob`的值 0.5。

现在我们来到最后一步。我们需要为优化定义一个损失函数，也许在这种情况下最常见的是交叉熵损失函数，也称为对数损失。这将量化预测值和标签之间的差异，即两个概率分布之间的差异。绝对最好的分类是交叉熵为 0，损失被完全最小化。

我们还需要最小化损失函数，这是通过优化算法完成的。最常见的方法是梯度下降优化，通常用于寻找函数的（局部）最小值。它通过迭代地沿着梯度下降或负方向逐步移动来实现这一点。TensorFlow 中已经有不少这样的算法，但我们将使用 Adam 优化器。

Adam 优化器使用动量来扩展梯度下降，通过计算梯度的（指数）加权平均值来加速过程，然后在进行调整时应用它。

将此代码添加到你的文件中：

`main.py`

```python
cross_entropy = tf.reduce_mean(
    tf.nn.softmax_cross_entropy_with_logits(
        labels=Y, logits=output_layer
        ))
train_step = tf.train.AdamOptimizer(1e-4).minimize(cross_entropy)
```

网络已经定义好了，我们使用 TensorFlow 构建了它。接下来，我们希望通过给它一些数据来训练这个图，然后测试它是否学到了任何东西。

### 第五步 —— 训练和测试

训练我们的网络需要将训练数据集输入到图中，并优化损失函数。在每次训练图像批次的迭代中，网络会更新参数，减少损失以获得更准确的预测。

测试网络需要将测试数据通过我们新训练的图，跟踪做出了多少正确的预测，以便计算最终的准确性。

在开始训练之前，我们需要定义我们想要用来评估准确性的方法。这样做将能够在整个训练过程中的小批量图像上打印准确性。这将让我们跟踪从第一次到最后一次迭代的损失减少和准确性提高。我们还可以看到是否运行了足够的迭代次数，以给我们最一致、最优的准确性结果。

以下是实现此功能的代码：

`main.py`

```python
correct_pred = tf.equal(tf.argmax(output_layer, 1), tf.argmax(Y, 1))
accuracy = tf.reduce_mean(tf.cast(correct_pred, tf.float32))
```

这里，`correct_pred`使用`arg_max`函数来比较正确预测的图像。它通过观察预测值（`output_layer`）和标签（`Y`），使用`=`函数将结果作为布尔列表返回。然后，将列表转换为浮点数，我们通过计算平均值得到准确性分数。

现在可以初始化一个会话来运行这个图。在这里，我们将训练样本输入到我们的网络中，等待训练完成，然后将测试样本通过（希望已经）训练好的图。

以下代码为你完成此操作：

`main.py`

```python
init = tf.global_variables_initializer()
sess = tf.Session()
sess.run(init)
```

训练深度学习网络的主要功能是损失函数优化。我们希望最小化预测值和真实图像标签之间的差异。这个过程有四个步骤，在定义的一系列迭代中重复进行。这些步骤是：

1.  值通过网络进行前向传播。

2.  计算损失

3.  值通过网络进行反向传播

4.  更新参数

在训练过程的每一步，都会对参数进行微小的调整，以减少下一步的损失。随着网络的学习，损失应该会明显减少，最终，我们将能够停止训练并开始在测试数据上测试模型。

应将以下代码添加到你的文件中：

`main.py`

```python
### 在小批量上训练
for i in range(n_iterations):
    batch_x, batch_y = mnist.train.next_batch(batch_size)
    sess.run(train_step, feed_dict={
        X: batch_x, Y: batch_y, keep_prob: dropout
        })
    # 打印损失和准确性（每个小批量）
    if i % 100 == 0:
        minibatch_loss, minibatch_accuracy = sess.run(
            [cross_entropy, accuracy],
            feed_dict={X: batch_x, Y: batch_y, keep_prob: 1.0}
            )
        print(
            "Iteration",
            str(i),
            "\t| Loss =",
            str(minibatch_loss),
            "\t| Accuracy =",
            str(minibatch_accuracy)
            )
```

小批量被输入到网络中，在每一步的 100 次迭代后，会打印每个小批量的损失和准确性。我们不期望在这个阶段看到损失的减少和准确性的提高，因为这些值是针对每个批次的，而不是整个模型。使用小批量是因为它比用每张单独的图像输入网络更快。我们希望训练过程尽可能快，让网络在更新参数之前看到尽可能多的样本。

训练完成后，可以使用测试数据运行会话。我们对`keep_prob`使用 1.0 的 dropout 率，因为这确保了每个测试单元都是活跃的。

以下是代码：

`main.py`

```python
### 测试模型
sess.run(accuracy, feed_dict={X: mnist.test.images, Y: mnist.test.labels, keep_prob: 1.0})
```

```python
test_accuracy = sess.run(accuracy, feed_dict={X: mnist.test.images, Y: mnist.test.labels, keep_prob: 1.0})
print("\nAccuracy on test set:", test_accuracy)
```

现在我们可以运行程序，看看神经网络在识别图像中手写数字方面的准确率如何。保存你的`main.py`文件，然后在终端中运行以下命令来执行脚本：

```
python main.py
```

你应该会看到类似下面的输出，尽管结果可能略有不同：

```
Iteration 0     | Loss = 3.67079    | Accuracy = 0.140625
Iteration 100   | Loss = 0.492122   | Accuracy = 0.84375
Iteration 200   | Loss = 0.421595   | Accuracy = 0.882812
Iteration 300   | Loss = 0.307726   | Accuracy = 0.921875
Iteration 400   | Loss = 0.392948   | Accuracy = 0.882812
Iteration 500   | Loss = 0.371461   | Accuracy = 0.90625
Iteration 600   | Loss = 0.378425   | Accuracy = 0.882812
Iteration 700   | Loss = 0.338605   | Accuracy = 0.914062
Iteration 800   | Loss = 0.379697   | Accuracy = 0.875
Iteration 900   | Loss = 0.444303   | Accuracy = 0.90625
Accuracy on test set: 0.9206
```

我们的模型准确率是 92%。如果我们想提高这个准确率，或者想了解更多关于超参数调整如何影响模型，我们可以改变学习率、批处理大小、dropout 阈值以及迭代次数。我们还可以改变隐藏层的单元数量，以观察其对模型准确率的影响。

那么，让我们通过使用一张自己的图片来看看模型是否真的有效。你有两个选择——使用`curl`下载一张测试图片（见下面的命令），或者使用图形编辑器创建一张自己的手写数字图片。如果你选择后者，图片必须是 28x28 像素。如果你想下载图片，请使用`curl`：

```
curl -O https://raw.githubusercontent.com/do-community/tensorflow-digit-recognition/master/test_img.png
```

打开你的编辑器并打开`main.py`。在文件顶部添加以下代码，以便导入处理图片所需的库：

`main.py`

```python
import numpy as np
from PIL import Image
...
```

转到文件末尾，添加以下代码以导入你的测试图片：

`main.py`

```python
...
img = np.invert(Image.open("test_img.png").convert('L')).ravel()
```

`Image`库有一个`open`函数，它将你的图片加载为一个 4 维数组。该数组包含 Alpha 透明度和三个颜色通道（RGB）。这与我们之前使用 TensorFlow 读取数据集时的表示方式不同，因此需要做一些额外的工作。

`convert`函数被赋予了一个`L`参数；我们使用这个函数将表示简化为单个灰度通道。然后将其存储为 numpy 数组，并使用`np.invert`进行反转。我们这样做是因为我们当前的矩阵使用 0 表示黑色，1 表示白色。我们需要它反过来。最后，通过调用`ravel`将数组展平。

现在我们的数据结构正确了，让我们运行一个会话并输入单张图片来测试模型。下面的代码测试图片并打印出结果标签：

`main.py`

```python
...
prediction = sess.run(tf.argmax(output_layer, 1), feed_dict={X: [img]})
print ("Prediction for test image:", np.squeeze(prediction))
```

我们对预测结果调用了`np.squeeze`，以便从数组中返回一个整数，例如，从`[2]`变为`2`。输出显示模型将该图像预测为 2。

尝试一下这个网络，用书写潦草的数字、那些与其他数字非常相似的数字来测试它，看看你的模型表现如何，或者表现不佳。

做得好！如果你实际操作了，你就构建了一个神经网络，并在 MNIST 数据集上训练它来分类图像。它达到了 92%的准确率，所以你在自己的图像上测试了它。现在你知道如何做了，可以在自己的数据上尝试，或者从互联网上查找并下载其他流行的数据集。

在我们的最后一章中，我们将探讨如何尽可能保持你的深度学习模型无 bug。

## 第九章：如何保持你的深度学习模型无 bug

![](img/Image00002.jpg)

传统上，在软件工程中，如果你的程序出现 bug，它会崩溃。是的，用户觉得这非常烦人，但开发者却欢迎它。为什么？这样他们就可以更深入地查看错误，看看哪里出了问题。

在深度学习中，我们偶尔确实会看到错误，但在大多数情况下，程序只会崩溃，而且没有任何明确的原因。我们可以进行手动调试，但大多数时候，当深度学习模型崩溃时，是因为糟糕的输出预测。更糟糕的是，当我们的模型表现不佳时，我们通常看不到问题所在，不知道它为什么失败，甚至不知道模型何时失败。

大多数深度学习从业者最头疼的问题之一是他们花在调试和调整模型上的时间——信不信由你，大约占他们 80%到 90%的时间。剩下的 10%到 20%的时间用于推导方程、实现功能和构建模型。

事实上，从业者中一个普遍的看法是，他们花 80-90%的时间调试和调整模型，只有 10-20%的时间用于推导数学方程和实现功能。

假设你有一篇研究论文，你想复现一个结果。然而，你的结果差得多，你可能想知道为什么你的模型表现比你想复现的论文差这么多。

这里可能有几个因素在起作用：

*   **实现错误** – 深度学习模型中的许多错误是不可见的

*   **超参数选择** – 这些也可能导致性能下降，因为深度学习模型对它们很敏感。即使是权重初始化和学习率的微小变化也会产生巨大差异。

*   **数据/模型匹配** – 如果你使用例如 ImageNet 数据预训练模型，然后尝试用自动驾驶汽车的图像来拟合它，你可能会遇到问题，因为后者不容易学习。

*   **数据集构建** – 甚至可能归结于你的数据集是如何构建的。如果你没有使用足够的样本，或者你的标签有噪声、类别不平衡，甚至使用不同的分布将数据集划分为训练集和测试集，都会对模型的性能产生负面影响。

那么，如何防止你的模型达到这个阶段呢？我们将探讨五个步骤，帮助你尽可能保持模型无 bug。

### 第一步——保持简单

尤其是在开始时。如果你的工作流程太复杂，排查问题会困难得多。

从简单开始需要你考虑几件事。首先，你需要知道如何选择一个好但简单的架构。这些架构易于实现，并且至少能让你在解决任务时少引入一些 bug。

选择正确的架构是深度学习中最困难但也是最重要的部分之一，至少对初学者来说是这样。论文不断发表，所有论文都声称在某些问题上达到了最先进水平。这些往往会变得非常复杂。

如果你想从模型中获得最佳性能，选择正确的架构是一个挑战。但是，当你开始一个新问题时，遵循一些简单的规则来选择正确的架构是非常简单的：

*   如果你使用图像数据，首先使用类似于`LeNet`的架构。随着你的代码库成熟，考虑使用类似于`ResNet`的架构。

*   如果你使用序列数据，使用具有单个隐藏层的`LSTM`、经典或时间卷积，或者层和卷积的组合。一旦你的问题成熟，那么你可以考虑使用基于注意力或类似于`WaveNet`的模型。

如果你的问题属于其他类型，可以从使用单隐藏层的全连接神经网络开始。随着问题的复杂化，你可以转向更高级的网络结构。

现实情况是，大多数时候，你的输入数据将是上述多种模态的组合。那么，我们如何处理多种输入模态？如何将它们输入网络？你可以尝试以下三个步骤：

1.  第一步是将各个模态映射到一个更低维度的特征空间。例如，你可以将图像通过卷积神经网络处理，将文本通过 LSTM 处理。

2.  接下来，需要将网络输出展平。这样，模型的每个输入都对应一个向量。然后将这些输入向量拼接起来。

3.  最后，将拼接后的输入通过一个或多个全连接层传递到输出层。

选择正确的、简单的架构只是第一步；你还需要在开始时设置正确的超参数默认值。以下是一些建议：

*   `Adam`优化器 – `3e-4`是学习率的“神奇”值

*   `ReLU`激活函数 – 最适合卷积和全连接模型，或者如果你使用`LSTM`模型，则使用`Tanh`激活函数

*   `HE`初始化 – 如果你使用`ReLU`激活函数；或者，如果你使用`Tanh`函数，则使用`Glorot`初始化

接下来，输入数据必须进行归一化。这意味着需要减去均值并除以方差。对于图像，例如，可以通过除以`255`将值缩放到`[0, 1]`或`[-0.5, 0.5]`。

最后，尝试简化实际问题。如果你正在处理一个具有海量数据和类别的复杂问题，请考虑：

*   仅使用一个小的训练集，比如`10,000`个样本

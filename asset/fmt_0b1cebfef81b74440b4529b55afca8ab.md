
# 深入研究 TensorBoard：示例教程

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/tensorboard-tutorial>

有一个常见的商业说法是**你不能改进你没有测量的东西**。机器学习也是如此。有各种工具可以衡量深度学习模型的性能：Neptune AI、MLflow、Weights and Biases、Guild AI，仅举几个例子。在这篇文章中，我们将重点介绍 **TensorFlow 的**开源**可视化工具包 [TensorBoard](https://web.archive.org/web/20221207172226/https://www.tensorflow.org/tensorboard)**。

该工具使您能够跟踪各种指标，如训练集或验证集的准确性和日志丢失。正如我们将在这篇文章中看到的，TensorBoard 提供了几个我们可以在机器学习实验中使用的工具。这个工具也很容易使用。

以下是我们将在本文中涉及的一些内容：

*   在 TensorBoard 中可视化图像
*   在张量板上检查**模型重量和偏差**
*   可视化**模型的架构**
*   将**混淆矩阵**的图像发送到 TensorBoard
*   **剖析**您的应用程序，以便查看其**性能**
*   使用**张量板**与 **Keras**、**PyTorch** 和 **XGBoost**

我们开始吧。

## 如何使用 TensorBoard

本节将重点帮助您了解如何在您的机器学习工作流程中使用 TensorBoard。

### 如何安装张量板

在开始使用 TensorBoard 之前，您必须通过 pip 或 conda 安装它：

```py
pip install tensorboard
conda install -c conda-forge tensorboard
```

### 使用 TensorBoard 搭配 Jupyter 笔记本和 Google Colab

安装 TensorBoard 后，您现在可以将它加载到您的笔记本中。请注意，你可以在 **Jupyter 笔记本**或**谷歌的 Colab** 中使用它。

```py
%load_ext tensorboard
```

一旦完成，你必须设置一个**日志目录**。这是 TensorBoard 存放所有日志的地方。它将从这些日志中读取数据，以显示各种可视化效果。

```py
log_folder = 'logs'
```

如果你想重新加载 **TensorBoard 扩展**，下面的命令将会变魔术——没有双关语。

```py
%reload_ext tensorboard
```

您可能希望清除当前日志，以便可以将新日志写入该文件夹。你可以通过在 **Google Colab** 上运行这个命令来实现：

```py
!rm -rf /logs/
```

在 Jupyter 笔记本上：

```py
rm -rf logs
```

如果您正在运行多个**实验**，您可能想要存储所有日志，以便您可以比较它们的结果。这可以通过创建带有时间戳的**日志**来实现。为此，请使用下面的命令：

```py
import datetime
log_folder = "logs/fit/" + datetime.datetime.now().strftime("%Y%m%d-%H%M%S")
```

### 如何运行 TensorBoard

运行 Tensorboard 只需要一行代码。在本节中，您将看到如何做到这一点。

现在让我们看一个例子，在这个例子中，您将使用 TensorBoard 来可视化模型指标。为此，您需要构建一个简单的图像分类模型。

```py
import tensorflow as tf

mnist = tf.keras.datasets.mnist
(X_train, y_train), (X_test, y_test) = mnist.load_data()
X_train, X_test = X_train / 255.0, X_test / 255.0

model = tf.keras.models.Sequential([
   tf.keras.layers.Flatten(input_shape=(28, 28)),
   tf.keras.layers.Dense(512, activation='relu'),
   tf.keras.layers.Dropout(0.2),
   tf.keras.layers.Dense(10, activation='softmax')])

model.compile(optimizer='sgd',
   loss='sparse_categorical_crossentropy',
   metrics=['accuracy'])
```

接下来，加载 **TensorBoard 笔记本扩展**并创建一个指向**日志文件夹**的变量。

```py
%load_ext tensorboard
log_folder = 'logs'
```

### 如何使用 TensorBoard 回调

下一步是在模型的拟合方法中指定 TensorBoard 回调。为了做到这一点，你首先要导入 **TensorBoard 回调**。

该回调负责记录事件，例如**激活直方图**、**度量概要图**、**剖析图**和**训练图可视化图**。

```py
from tensorflow.keras.callbacks import TensorBoard
```

准备就绪后，您现在可以创建 **TensorBoard 回调**并使用 `log_dir` 指定日志目录。TensorBoard 回调还接受其他参数：

*   `histogram_freq` 是计算模型层的激活和权重直方图的频率。将此项设置为 0 意味着将不计算直方图。为了实现这一点，您必须设置**验证数据**或**验证分割**。
*   `write_graph` 指示图形是否将在 TensorBoard 中可视化。
*   `write_images` 设置为 true 时，模型权重在 TensorBoard 中显示为图像。
*   `update_freq` 决定如何将**损失**和**指标**写入 TensorBoard。如果设置为整数，比如 100，则每 100 批记录一次损耗和指标。当设置为批处理时，损失和指标在每次批处理后设置。当设置为纪元时，它们在每个纪元后被写入。
*   `profile_batch` 决定要评测哪些批次。默认情况下，会分析第二批。例如，您也可以设置为从 5 到 10，以分析批次 5 到 10，即 `profile_batch='5,10'`。将 `profile_batch` 设置为 0 将禁用分析。
*   `embeddings_freq` 嵌入层可视化的频率。将此项设置为零意味着嵌入不会被可视化。

```py
callbacks = [TensorBoard(log_dir=log_folder,
                         histogram_freq=1,
                         write_graph=True,
                         write_images=True,
                         update_freq='epoch',
                         profile_batch=2,
                         embeddings_freq=1)]
```

下一项是拟合模型并传入**回调**。

```py
model.fit(X_train, y_train,
          epochs=10,
          validation_split=0.2,
          callbacks=callbacks)
```

### 如何启动冲浪板

如果您通过 pip 安装了 TensorBoard，您可以通过命令行启动它：

```py
tensorboard --logdir=log
```

在笔记本电脑上，您可以使用以下方式启动它：

```py
%tensorboard --logdir={log_folder}
```

TensorBoard 也可通过以下网址通过**浏览器**获得：

```py
http://localhost:6006
```

### 远程运行 TensorBoard

在远程服务器上工作时，可以使用 SSH 隧道将远程服务器的端口转发到本地机器的端口（在本例中是端口 6006）。这看起来是这样的：

```py
ssh -L 6006:127.0.0.1:6006 your_user_name@my_server_ip
```

有了它，你就可以用正常的方式运行 TensorBoard 了。

请记住，您在 tensorboard 命令中指定的端口（默认为 6006）应该与 ssh 隧道中的端口相同。

```py
tensorboard --logdir=/tmp --port=6006
```

**注意：**如果您使用默认端口 6006，您可以丢弃 `--port=6006`。您将能够在本地计算机上看到 TensorBoard，但 TensorBoard 实际上是在远程服务器上运行的。

## 张量板仪表板

现在让我们看看 TensorBoard 上的各个选项卡。

### 张量板标量

**[标量](https://web.archive.org/web/20221207172226/https://www.tensorflow.org/tensorboard/scalars_and_keras)** 选项卡显示了各时期的损耗和指标变化。它可用于跟踪其他标量值，如学习率和训练速度。

### 张量板图像

这个仪表盘有显示重量的 **[图像](https://web.archive.org/web/20221207172226/https://www.tensorflow.org/tensorboard/image_summaries)**。调整滑块显示不同时期的权重。

### 张量图

此选项卡显示模型的层。您可以使用它来检查模型的架构是否符合预期。

### 张量板分布

“分布”选项卡显示张量的分布。例如，在下面的密集层中，您可以看到每个时期的权重和偏差分布。

### 张量板直方图

**直方图**显示了张量随时间的分布。例如，查看下面的 `dense_1`，您可以看到**偏差**在每个时期的分布。

## 使用 TensorBoard 投影仪

您可以使用 **TensorBoard 的投影仪**来可视化任何**矢量表示**，例如文字**嵌入**和[**图像**](https://web.archive.org/web/20221207172226/https://medium.com/@kumon/visualizing-image-feature-vectors-through-tensorboard-b850ce1be7f1)。

单词嵌入是捕获它们的语义关系的单词的数字表示。投影仪帮助你看到这些图像。你可以在**非活动**下拉列表中找到它。

## 使用 TensorBoard 绘制训练示例

您可以使用 **TensorFlow 图像摘要 API** 来可视化训练图像。这在处理像这样的图像数据时特别有用。

现在，为图像创建一个新的日志目录，如下所示：

```py
logdir = "logs/train_data/"
```

下一步是创建一个**文件写入器**，并将其指向这个目录。

```py
file_writer = tf.summary.create_file_writer(logdir)
```

在本文开始时（在“如何运行 TensorBoard”一节中），您指定图像形状为 28 x 28。在将图像写入 TensorBoard 之前对其进行整形时，这是非常重要的信息。您还需要将通道指定为 1，因为图像是灰度的。然后，使用 `file_writer` 将图像写入 TensorBoard。

在本例中，索引为 10 到 30 的图像将被写入 TensorBoard。

```py
import numpy as np

with file_writer.as_default():
    images = np.reshape(X_train[10:30], (-1, 28, 28, 1))
    tf.summary.image("20 Digits", images, max_outputs=25, step=0)
```

## 在 TensorBoard 中可视化图像

除了可视化图像张量，您还可以在 TensorBoard 中可视化实际图像。为了说明这一点，您需要使用 Matplotlib 将 MNIST 张量转换为图像。之后，您需要使用 `tf.summary.image` 在 Tensorboard 中绘制图像。

从清除日志开始，或者您可以使用带有时间戳的日志文件夹。之后，指定日志目录并创建一个 `tf.summary.create_file_writer`，用于将图像写入 TensorBoard：

```py
!rm -rf logs
```

```py
import io
import matplotlib.pyplot as plt

class_names = ['Zero','One','Two','Three','Four','Five','Six','Seven','Eight','Nine']
logdir = "logs/plots/"
file_writer = tf.summary.create_file_writer(logdir)
```

接下来，创建一个包含图像的网格。在这种情况下，网格将容纳 36 位数字。

```py
def image_grid():
    figure = plt.figure(figsize=(12,8))

    for i in range(36):
        plt.subplot(6, 6, i + 1)
        plt.xlabel(class_names[y_train[i]])
        plt.xticks([])
        plt.yticks([])
        plt.grid(False)
        plt.imshow(X_train[i], cmap=plt.cm.coolwarm)

    return figure

figure = image_grid()
```

现在将这些数字转换成一个单独的图像，在张量板上可视化。

```py
def plot_to_image(figure):
    buf = io.BytesIO()
    plt.savefig(buf, format='png')
    plt.close(figure)
    buf.seek(0)

    digit = tf.image.decode_png(buf.getvalue(), channels=4)
    digit = tf.expand_dims(digit, 0)

    return digit
```

下一步是使用 writer 和 `plot_to_image` 在 TensorBoard 上显示图像。

```py
with file_writer.as_default():
    tf.summary.image("MNIST Digits", plot_to_image(figure), step=0)
```

```py
%tensorboard --logdir logs/plots
```

## 将混淆矩阵记录到张量板上

使用相同的示例，您可以记录所有时期的混淆矩阵。首先，定义一个函数，该函数将返回一个 Matplotlib 图，其中保存着**混淆矩阵**。

```py
import itertools

def plot_confusion_matrix(cm, class_names):
    figure = plt.figure(figsize=(8, 8))
    plt.imshow(cm, interpolation='nearest', cmap=plt.cm.Accent)
    plt.title("Confusion matrix")
    plt.colorbar()
    tick_marks = np.arange(len(class_names))
    plt.xticks(tick_marks, class_names, rotation=45)
    plt.yticks(tick_marks, class_names)

    cm = np.around(cm.astype('float') / cm.sum(axis=1)[:, np.newaxis], decimals=2)
    threshold = cm.max() / 2.

    for i, j in itertools.product(range(cm.shape[0]), range(cm.shape[1])):
        color = "white" if cm[i, j] > threshold else "black"
        plt.text(j, i, cm[i, j], horizontalalignment="center", color=color)

    plt.tight_layout()
    plt.ylabel('True label')
    plt.xlabel('Predicted label')

    return figure
```

接下来，清除以前的日志，为混淆矩阵定义日志目录，并创建一个写入日志文件夹的 writer 变量。

```py
!rm -rf logs
```

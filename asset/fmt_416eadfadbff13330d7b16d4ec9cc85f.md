
```python
indices = [i for i in range(0, len(trainX))]

def encode_class(value):
    x = np.zeros((10))
    x[value] = 1
    return x

def decode_class(value):
    return np.where(value == 1)[0][0]

def get_random_noise(batch_size, noise_size):
    random_values = np.random.randn(batch_size * noise_size)
    random_noise_batches = np.reshape(random_values, (batch_size, noise_size))
    class_names = []
    for i in range(batch_size):
        class_name = np.random.choice([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], size=1)
        class_names.append(encode_class(class_name))
    class_names = np.array(class_names)
    return random_noise_batches, class_names

def get_fake_samples(generator_network, batch_size, noise_size, class_name=-1):
    random_noise_batches, _ = get_random_noise(batch_size, noise_size)
    if class_name == -1:
        class_names = []
        for i in range(batch_size):
            class_name = np.random.choice([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], size=1)
            class_names.append(encode_class(class_name))
        class_names = np.array(class_names)
    else:
        class_names = []
        for i in range(batch_size):
            class_names.append(encode_class(class_name))
        class_names = np.array(class_names)
    fake_samples = generator_network.predict_on_batch([random_noise_batches, class_names])
    return [fake_samples, class_names]

def get_real_samples(batch_size, class_names=-1):
    if class_names == -1:
        random_indices = np.random.choice(indices, size=batch_size)
        class_names = []
        for ind in random_indices:
            class_names.append(encode_class(trainY[ind]))
    else:
        random_indices = []
        for cls in class_names:
            ind = np.random.choice(np.where(trainY == cls), size=1)
            random_indices.append(ind)
    real_images = trainX[np.array(random_indices), :]
    return [real_images, class_names]

def show_generator_results(generator_network):
    for k in range(10):
        fake_samples = get_fake_samples(generator_network, 10, noise_size, k)
        plt.figure(figsize=(10, 6))
        for j in range(9):
            i = j
            plt.subplot(990 + 1 + j)
            plt.imshow(fake_samples[0][i, :, :, -1], cmap='gray_r')
            # plt.title(decode_class(fake_samples[1][i]))
            plt.axis('off')
        plt.show()
    return
```

我们现在可以继续开始训练模型了。

## 步骤 8：训练 CGAN

在这一步，我们将编写 CGAN 模型的训练迭代循环。我们计划训练模型 `500` 个周期，批次大小为 `100`，类别输入大小为 `10`，噪声向量大小为 `100`。在每次迭代中，我们将首先使用混合了真样本和假样本的批次以及类别输入来更新判别器网络的权重。然后，我们将冻结判别器权重，并仅使用假样本以及类别输入来更新生成器权重。与传统的 GAN 一样，在更新生成器权重时，我们将传递假样本的反转标签（`1` 而不是 `0`），以使判别器相信这些是真实样本并计算损失值。

以下 Python 代码实现了我们 CGAN 模型的训练循环：

```python
epochs = 500
batch_size = 100
steps = 500
noise_size = 100

tensorflow.config.run_functions_eagerly(True)

for i in range(0, epochs):
    if (i % 5 == 0):
        op = show_generator_results(generator_network)
        # print (op)

    for j in range(steps):
        fake_samples = get_fake_samples(generator_network, batch_size // 2, noise_size)
        real_samples = get_real_samples(batch_size=batch_size // 2)

        fake_y = np.zeros((batch_size // 2, 1))
        real_y = np.ones((batch_size // 2, 1))

        input_batch_part1 = np.vstack((fake_samples[0], real_samples[0]))
        input_batch_part2 = np.vstack((fake_samples[1], real_samples[1]))
        input_batch_final = [input_batch_part1, input_batch_part2]
        output_labels = np.vstack((fake_y, real_y))

        # 更新判别器权重
        discriminator_network.trainable = True
        loss_d = discriminator_network.train_on_batch(input_batch_final, output_labels)

        noise_batches, class_values = get_random_noise(batch_size, noise_size)
        gan_input = [noise_batches, class_values]

        # 使判别器相信这些是真实样本，并计算损失以训练生成器
        gan_output = np.ones((batch_size))

        # 更新生成器权重
        discriminator_network.trainable = False
        loss_g = gan_model.train_on_batch(gan_input, gan_output)

        if j % 50 == 0:
            print("Epoch:%.0f, Step:%.0f, D-Loss:%.3f, D-Acc:%.3f, G-Loss:%.3f" % (i, j, loss_d[0], loss_d[1] * 100, loss_g))
```

以下是我们的模型在每 `50^(th)` 步的训练日志：

```text
Out [8]: Epoch:0, Step:0, D-Loss:0.907, D-Acc:24.000, G-Loss:0.707
Epoch:0, Step:50, D-Loss:0.149, D-Acc:96.000, G-Loss:4.448
Epoch:0, Step:100, D-Loss:0.050, D-Acc:99.000, G-Loss:4.502
Epoch:0, Step:150, D-Loss:0.167, D-Acc:94.000, G-Loss:3.893
Epoch:0, Step:200, D-Loss:0.047, D-Acc:99.000, G-Loss:4.180
Epoch:0, Step:250, D-Loss:0.126, D-Acc:95.000, G-Loss:6.380
Epoch:0, Step:300, D-Loss:0.095, D-Acc:97.000, G-Loss:6.760
Epoch:0, Step:350, D-Loss:0.151, D-Acc:94.000, G-Loss:5.525
Epoch:0, Step:400, D-Loss:0.131, D-Acc:97.000, G-Loss:4.646
Epoch:0, Step:450, D-Loss:0.231, D-Acc:93.000, G-Loss:4.047
Epoch:1, Step:0, D-Loss:0.230, D-Acc:91.000, G-Loss:3.654
. . .
. . .
. . .
. . .
Epoch:29, Step:150, D-Loss:0.301, D-Acc:85.000, G-Loss:3.745
Epoch:29, Step:200, D-Loss:0.220, D-Acc:94.000, G-Loss:0.921
Epoch:29, Step:250, D-Loss:0.217, D-Acc:93.000, G-Loss:5.268
Epoch:29, Step:300, D-Loss:0.275, D-Acc:89.000, G-Loss:5.769
Epoch:29, Step:350, D-Loss:0.230, D-Acc:84.000, G-Loss:4.726
Epoch:29, Step:400, D-Loss:0.193, D-Acc:91.000, G-Loss:0.288
Epoch:29, Step:450, D-Loss:0.261, D-Acc:88.000, G-Loss:2.102
```

––––––––

![image](img/scene_break.png)

我们的模型训练现已完成。让我们来看看结果。

## 步骤 9：结果

图 6.9 展示了不同训练轮次下生成器的结果。我们可以看到，即使只训练了 5 个轮次，模型就开始学习生成数字。在第 15 个轮次时，结果开始看起来比较真实。在第 30 个轮次时，结果看起来非常清晰和真实。这里需要注意的重要一点是，每一行都在生成特定类别的数字图像。这只有在使用类别输入变量的情况下才有可能实现。更多信息请查看本书 Github 仓库中的 Jupyter Notebook。

![image](img/image150.png)

图 6.9：通过 CGAN 模型生成的手写数字图像

我们刚刚看到，CGAN 能够生成高质量的、类别可控的结果。训练过程也非常快，即使只训练了 5 个轮次，我们就开始看到良好的结果。

现在让我们来实现 SGAN 模型。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# 用于 Fashion MNIST 的半监督或 SGAN

![image](img/chapter_title_below.png)

## 目标

在本实验中，我们将在 Fashion MNIST 数据集上训练一个 SGAN 模型并验证其结果。

本实验包含以下步骤：

*   导入有用的库
*   下载并展示数据
*   数据归一化
*   定义生成器模型
*   定义判别器模型
*   定义组合模型：SGAN
*   实用函数
*   训练 SGAN
*   结果

让我们开始吧。

## 步骤 1：导入有用的库

打开一个带有 python 内核的 Jupyter Notebook，并在一个单元格中导入有用的 python 包。在本实验中，我们将使用 `numpy` 进行数据操作，`matplotlib` 绘制图像和图表，以及 TensorFlow2 来实现模型架构。

查看以下导入库的代码片段：

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from tqdm import tqdm_notebook
%matplotlib inline
import tensorflow
print(tensorflow.__version__)
```

现在让我们下载数据集。

### 步骤 2：下载并展示数据

在这一步，我们将下载 MNIST 手写数字数据集并展示一些样本。以下 python 代码加载数据并绘制了一些样本：

```python
from tensorflow.keras.datasets import fashion_mnist, mnist
(trainX, trainY), (testX, testY) = fashion_mnist.load_data()
print('Training data shapes: X=%s, y=%s' % (trainX.shape, trainY.shape))
print('Testing data shapes: X=%s, y=%s' % (testX.shape, testY.shape))
```

––––––––

![image](img/scene_break.png)

```python
for k in range(9):
    plt.figure(figsize=(10, 7))
    for j in range(9):
        i = np.random.randint(0, 10000)
        plt.subplot(990 + 1 + j)
        plt.imshow(trainX[i], cmap='gray_r')
        # plt.title(trainY[i])
        plt.axis('off')
    plt.show()
```

图 6.10 展示了数据集中的一些样本。Fashion MNIST 数据集包含 60k 张训练图像和 10k 张测试图像，尺寸为 28 x 28，每个样本都是灰度图像，并带有一个表示类别值的标签。

![image](img/image123.png)

图 6.10：Fashion MNIST 数据集的一些样本

现在让我们为模型准备数据集。

### 步骤 3：数据归一化

在这一步，我们将为模型准备数据集。我们将首先对每张图像的像素值进行归一化，通过减去 127.5 并除以 127.5，将其限制在 `[-1, 1]` 范围内。我们还将为每张图像添加一个通道维度，这是卷积神经网络层所期望的。

以下 python 代码片段为模型准备数据集：

```python
trainX = [(image - 127.5) / 127.5 for image in trainX]
testX = [(image - 127.5) / 127.5 for image in testX]
trainX = np.reshape(trainX, (60000, 28, 28, 1))
testX = np.reshape(testX, (10000, 28, 28, 1))
print(trainX.shape, testX.shape, trainY.shape, testY.shape)
```

最终数据集的形状如下：

```text
(60000, 28, 28, 1) (10000, 28, 28, 1) (60000,) (10000,)
```

我们的数据集现在准备好了。现在让我们定义模型。

## 步骤 4：定义生成器模型

在这一步，我们将定义生成器网络。在我们的设置中，生成器接受一个大小为 100 的随机噪声向量作为输入。这个输入向量首先被重塑为一个三维向量，然后通过多层 `Conv2DTranspose`、`ReLU` 激活和动量值为 0.8 的 `Batch Normalization`。最后一层使用 `tanh` 激活函数，将生成图像的像素值限制在 `[-1, 1]` 范围内，与我们的训练数据集类似。

以下 python 代码实现了生成器网络：

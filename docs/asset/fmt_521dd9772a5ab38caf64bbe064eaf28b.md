
```python
epochs = 500
batch_size = 64
steps = 500
noise_size = 100

for i in range(0, epochs):
    if (i%1 == 0):
        op = show_generator_results(generator_network)
        #print (op)
    for j in range(steps):
        # With Number of Critics=5
        for _ in range(5):
            fake_samples = get_fake_samples(generator_network, batch_size//2, noise_size)
            real_samples = get_real_samples(batch_size=batch_size//2)
            fake_y = np.ones((batch_size//2, 1))
            real_y = -1 * np.ones((batch_size//2, 1))
            # Updating Critic weights
            critic_network.trainable=True
            loss_c_real = critic_network.train_on_batch(real_samples, real_y)
            loss_c_fake = critic_network.train_on_batch(fake_samples, fake_y)
            loss_c = np.add(loss_c_real, loss_c_fake)/2.0
            # Clip critic weights
            for l in critic_network.layers:
                weights = l.get_weights()
                weights = [np.clip(w, -0.01, 0.01) for w in weights]
                l.set_weights(weights)
            if False:
                print ("C_real_loss: %.3f, C_fake_loss: %.3f, C_loss: %.3f"%(loss_c_real[0], loss_c_fake[0], loss_c[0]))
        noise_batches = get_random_noise(batch_size, noise_size)
        wgan_input = noise_batches
        # Make the Discriminator belive that these are real samples and calculate loss to train the generator
        wgan_output = -1 * np.ones((batch_size, 1))
        # Updating Generator weights
        critic_network.trainable=False
        loss_g = wgan_model.train_on_batch(wgan_input, wgan_output)
        if j%50 == 0:
            print ("Epoch:%.0f, Step:%.0f, C-Loss:%.6f, G-Loss:%.6f"%(i,j,loss_c[0] ,loss_g))
```

以下是训练日志：

```
Out [9]: Epoch:0, Step:0, C-Loss:0.000156, G-Loss:-0.000021
Epoch:0, Step:50, C-Loss:-0.005784, G-Loss:-0.002175
Epoch:0, Step:100, C-Loss:0.000427, G-Loss:-0.001326
Epoch:0, Step:150, C-Loss:0.000180, G-Loss:-0.000154
Epoch:0, Step:200, C-Loss:-0.000305, G-Loss:-0.000005
Epoch:0, Step:250, C-Loss:0.000056, G-Loss:-0.000116
Epoch:0, Step:300, C-Loss:0.000084, G-Loss:-0.000012
Epoch:0, Step:350, C-Loss:0.000041, G-Loss:-0.000040
Epoch:0, Step:400, C-Loss:0.000042, G-Loss:-0.000031
Epoch:0, Step:450, C-Loss:0.000030, G-Loss:0.000044
.  .  .  .  .
.  .  .  .  .
.  .  .  .  .
.  .  .  .  .
.  .  .  .  .
Epoch:40, Step:0, C-Loss:0.000033, G-Loss:0.001238
Epoch:40, Step:50, C-Loss:0.000022, G-Loss:0.001640
Epoch:40, Step:100, C-Loss:-0.000004, G-Loss:0.001384
Epoch:40, Step:150, C-Loss:0.000045, G-Loss:0.001990
Epoch:40, Step:200, C-Loss:-0.000280, G-Loss:0.002620
Epoch:40, Step:250, C-Loss:-0.000134, G-Loss:0.002226
Epoch:40, Step:300, C-Loss:-0.000143, G-Loss:0.002225
Epoch:40, Step:350, C-Loss:0.000007, G-Loss:0.001512
Epoch:40, Step:400, C-Loss:0.000020, G-Loss:0.001927
Epoch:40, Step:450, C-Loss:0.000034, G-Loss:0.001545
```

我们现在已经成功训练了 WGAN 模型，让我们来看看结果。

## 第 10 步：结果

图 7.3 展示了我们的 WGAN 生成器网络的结果。我们可以看到，网络学习速度非常快，在训练仅 5 个周期后就开始生成结果。然而，结果的质量并不十分理想。但这里的关键点在于，通过使用 Wasserstein 损失函数，我们使训练过程变得非常平滑和稳定。

![image](img/image075.png)

图 7.3：使用 WGAN 生成的手写数字图像

接下来，我们将学习 LSGAN。

---

![image](img/scene_break.png)

## 1. 什么是最小二乘 GAN（LSGAN）？

生成对抗网络，简称 GAN，在生成图像、音乐等内容方面取得了巨大成功。传统 GAN 的一个问题是，它们在判别器网络中使用 sigmoid 交叉熵作为损失函数，这可能导致训练过程中出现梯度消失问题。

最小二乘生成对抗网络，简称 LSGAN，正是为了解决这个问题而开发的。LSGAN 为判别器采用了最小二乘损失函数，最小化该损失函数等同于最小化皮尔逊散度。

与传统 GAN 相比，LSGAN 具有以下两个主要优势：

*   LSGAN 在训练过程中是稳定的，因为这种新的损失函数解决了潜在的梯度消失问题。

*   生成的图像质量相比常规 GAN 有显著提升。

最小二乘生成对抗网络，简称 LSGAN，是生成对抗网络的一个变体，由 Xudong Mao 等人在其 2016 年题为《最小二乘生成对抗网络》的论文中提出。在他们的实验中，他们声称 LSGAN 在训练过程中相当稳定，并且与传统 GAN 相比，能生成更高质量的图像。我们很快将在实验阶段验证这一点。现在，让我们来看看 LSGAN 的实现细节。

## 2. LSGAN 的实现细节

LSGAN 的实现相当直接，它使用最小二乘或均方误差（MSE）损失函数（L2 损失）来优化模型。判别器网络的输出层必须使用线性激活函数。真实图像以目标值 1 输入，假图像以目标值 0 输入。作者还建议在生成器和判别器网络中都使用类似 VGG 的架构，如图 7.4 所示。

![image](img/image061.png)

图 7.4：论文中提出的 LSGAN 生成器（左）和判别器（右）架构

现在，让我们看看论文中展示的一些令人印象深刻的 LSGAN 结果。

## 3.2 LSGAN 的结果

论文中的实验声称，LSGAN 能够生成比常规 GAN 更高质量的图像。其次，当数据集中的类别数量很多时，LSGAN 也表现良好。例如：LSGAN 在包含 3740 个类别的手写汉字数据集上表现相当出色。

图 7.5 展示了在 LSUN-卧室数据集上，深度卷积 GAN（DCGAN）与 LSGAN 的结果对比。我们可以清楚地看到，与 DCGAN 和基于能量的 GAN（EBGAN）生成的卧室图像相比，LSGAN 生成的图像质量更好、更逼真。

![image](img/image161.png)

图 7.5：LSGAN 结果（上），与 DCGAN（中）和 EBGAN（下）在 LSUN 上的对比

现在我们已经对最小二乘生成对抗网络（LSGAN）有了很好的理解，我们应该有信心亲自尝试一下。现在，让我们从头开始构建一个 LSGAN，并在 MNIST 手写数字数据集上训练它。

本技能中展示的代码示例可以从以下 Github 位置下载：

[`github.com/kartikgill/The-GAN-Book/tree/main/Skill-07`](https://github.com/kartikgill/The-GAN-Book/tree/main/Skill-07)

让我们开始吧。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# 用于 MNIST 手写数字的 LSGAN

![image](img/chapter_title_below.png)

## 目标

在本实验中，我们将在 MNIST 手写数字数据集上实现并训练 LSGAN。

本实验包含以下步骤：

*   导入库

*   下载并显示数据

*   数据归一化

*   定义生成器网络

*   定义判别器网络

*   定义组合模型：LS-GAN

*   定义实用函数

*   训练 LS-GAN

*   结果

让我们开始吧。

## 步骤 1：导入库

打开一个带有 Python 内核的 Jupyter Notebook，并在一个单元格中导入有用的 Python 包。在本实验中，我们将使用‘numpy’进行数据操作，‘matplotlib’绘制图像和图表，以及 TensorFlow2 来实现模型架构。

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

Out [1]: 2.4.1

现在让我们下载数据集。

## 步骤 2：下载并显示数据

在这一步，我们将下载并显示 MNIST 手写数字数据集。以下 Python 代码加载数据并绘制一些样本作为参考：

```python
from tensorflow.keras.datasets import fashion_mnist, mnist
(trainX, trainY), (testX, testY) = mnist.load_data()
print('Training data shapes: X=%s, y=%s' % (trainX.shape, trainY.shape))
print('Testing data shapes: X=%s, y=%s' % (testX.shape, testY.shape))
```

---

![image](img/scene_break.png)

```python
for k in range(9):
    plt.figure(figsize=(10, 7))
    for j in range(9):
        i = np.random.randint(0, 10000)
        plt.subplot(990 + 1 + j)
        plt.imshow(trainX[i], cmap='gray_r')
        #plt.title(trainY[i])
        plt.axis('off')
    plt.show()
```

图 7.6 展示了数据集中的一些样本。MNIST 手写数字数据集包含 60k 张训练图像和 10k 张测试图像，尺寸为 28 x 28，每张图像都是灰度图，并带有表示数字类别的标签值。

Out [2]:

![image](img/image095.png)

图 7.6：MNIST 手写数字数据集中的几个样本

让我们为模型准备数据。

### 步骤 3：数据归一化

在这一步，我们将为模型准备数据集。我们将首先对每张图像的像素值进行归一化，通过减去 127.5 并除以 127.5，将其限制在[-1, 1]范围内。我们还将为每张图像添加一个通道维度，这是卷积神经网络层所期望的。

以下 Python 代码片段为模型准备数据集：

```python
trainX = [(image-127.5)/127.5 for image in trainX]
testX = [(image-127.5)/127.5 for image in testX]
trainX = np.reshape(trainX, (60000, 28, 28, 1))
testX = np.reshape(testX, (10000, 28, 28, 1))
print(trainX.shape, testX.shape, trainY.shape, testY.shape)
```

Out [3]: (60000, 28, 28, 1) (10000, 28, 28, 1) (60000,) (10000,)

---

![image](img/scene_break.png)

我们的数据集现在准备好了。现在让我们定义模型架构。

---

![image](img/scene_break.png)

## 步骤 4：定义生成器网络

尽管 LSGAN 论文建议为生成器和判别器网络都使用类似 VGG 的架构。但我们将保持简单，使用一个小型而简单的架构。在我们的设置中，生成器网络接受一个大小为 100 的噪声向量作为输入，然后将其通过多层`Dense`、`LeakyReLU`激活和动量值为 0.8 的`BatchNormalization`。最后一层使用‘tanh’激活函数，输出被重塑为三维向量以表示生成的图像。

以下 Python 代码实现了我们 LSGAN 模型的生成器网络：

```python
random_input = tensorflow.keras.layers.Input(shape = 100)
x = tensorflow.keras.layers.Dense(256)(random_input)
x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
```

`x = tensorflow.keras.layers.Dense(512)(x)`

`x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)`

`x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)`

`x = tensorflow.keras.layers.Dense(1024)(x)`

`x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)`

`x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)`

`x = tensorflow.keras.layers.Dense(28*28*1, activation='tanh')(x)`

`generated_image = tensorflow.keras.layers.Reshape((28, 28, 1))(x)`

`generator_network = tensorflow.keras.models.Model(inputs=random_input, outputs=generated_image)`

`generator_network.summary()`

以下是生成器网络的概要。它大约有 150 万个可训练参数。

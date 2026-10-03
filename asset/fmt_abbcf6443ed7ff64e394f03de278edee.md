
```
Model: "model_2"
__________________________________________________________________________________________________
Layer (type)                 Output Shape              Param #   Connected to
==================================================================================================
input_2 (InputLayer)         [(None, 256, 256, 3)]     0
__________________________________________________________________________________________________
model (Functional)           (None, 256, 256, 3)       54419459  input_2[0][0]
__________________________________________________________________________________________________
model_1 (Functional)         (None, 16, 16, 1)         2769601   input_2[0][0]
                                                                 model[0][0]
==================================================================================================
Total params: 57,189,060
Trainable params: 54,419,459
Non-trainable params: 2,769,601
__________________________________________________________________________________________________
```

我们的 Pix2Pix GAN 设置现已准备就绪。接下来，让我们着手训练部分。

## 第 7 步：定义实用函数

在这一步中，我们将定义一些实用函数，以帮助我们获取训练设置所需的数据。具体来说，我们将定义以下实用函数：生成生成器输出、获取由成对输入和输出样本组成的随机批次数据，以及一个用于显示生成器模型结果与从测试数据集中随机选择图像的真实转换版本的函数。请注意，生成数据批次的函数还会将所有图像的像素值归一化到网络所期望的 `[-1, 1]` 范围内。

请参阅以下 Python 代码中的实用函数：

```python
def get_predictions(input_sample, generator_network):
    input_sample = np.expand_dims(input_sample, axis=0)
    output_sample = generator_network.predict_on_batch(input_sample)
    return output_sample

def get_generated_samples(generator_network, maps_input):
    generated_samples = generator_network.predict_on_batch(maps_input)
    return generated_samples

def get_map_samples(batch_size):
    random_files = np.random.choice(train_files, size=batch_size)
    maps_input = []
    maps_output = []
    for file in random_files:
        map = cv2.imread(file)
        map = cv2.cvtColor(map, cv2.COLOR_BGR2RGB)
        map1 = map[:, :map.shape[1]//2]
        map2 = map[:, map.shape[1]//2:]
        map1 = cv2.resize(map1, (256, 256))
        map2 = cv2.resize(map2, (256, 256))
        maps_input.append((map1-127.5)/127.5)
        maps_output.append((map2-127.5)/127.5)
    maps_input = np.array(maps_input)
    maps_output = np.array(maps_output)
    return maps_input, maps_output

def show_generator_results(generator_network):
    maps = []
    for j in range(3):
        file = np.random.choice(test_files)
        map = cv2.imread(file)
        map = cv2.cvtColor(map, cv2.COLOR_BGR2RGB)
        maps.append(map)
    print ('Input Images')
    plt.figure(figsize=(13, 13))
    for j, map in enumerate(maps):
        map1 = map[:, :map.shape[1]//2]
        map1 = cv2.resize(map1, (256, 256))
        plt.subplot(330 + 1 + j)
        plt.imshow(map1)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
    print ('Predicted Output Images')
    plt.figure(figsize=(13, 13))
    for j, map in enumerate(maps):
        map1 = map[:, :map.shape[1]//2]
        map1 = cv2.resize(map1, (256, 256))
        map1 = (map1-127.5)/127.5
        output = get_predictions(map1, generator_network)[0]
        output = (output+1.0)/2.0
        plt.subplot(330 + 1 + j)
        plt.imshow(output)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
    print ('Real Output Images')
    plt.figure(figsize=(13, 13))
    for j, map in enumerate(maps):
        map2 = map[:, map.shape[1]//2:]
        map2 = cv2.resize(map2, (256, 256))
        plt.subplot(330 + 1 + j)
        plt.imshow(map2)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
```

我们现在已完全准备好开始训练模型。

## 第 8 步：训练 Pix2Pix

在这一步中，我们将为 Pix2Pix GAN 编写训练迭代循环。在每个训练步骤中，我们将首先使用两批独立的真实翻译输出和假翻译输出来更新判别器网络的权重。建议在独立的批次上分别训练判别器处理真实样本和假样本。判别器的输出是一个大小为 `16 x 16 x 1` 的图块，并与一个类似大小的图块进行比较。真实图像的图块填充为 `1`，而假图像的图块填充为 `0`。然后，我们冻结判别器网络的权重，并通过传递一批输入图像、输出图像和一个真实图像图块（填充为 `1`）来更新生成器网络的权重。这里，我们传递一个真实图像图块是为了让判别器相信这是输入图像的真实翻译，并计算损失值。

以下 Python 代码定义了 Pix2Pix GAN 的训练设置：

```python
epochs = 500
batch_size = 1
steps = 1096

for i in range(0, epochs):
    if (i%5 == 0):
        show_generator_results(generator_network)
    for j in range(steps):
        maps_input, maps_output = get_map_samples(batch_size=batch_size)
        generated_maps_output = get_generated_samples(generator_network, maps_input)
        fake_patch = np.zeros((batch_size, 16, 16, 1))
        real_patch = np.ones((batch_size, 16, 16, 1))
        # Updating Discriminator weights
        discriminator_network.trainable=True
        loss_d1 = discriminator_network.train_on_batch(\
            [maps_input, maps_output], real_patch)
        loss_d2 = discriminator_network.train_on_batch([maps_input,\
            generated_maps_output], fake_patch)
        loss_d = (np.add(loss_d1, loss_d2))/2.0
        maps_input, maps_output = get_map_samples(batch_size=batch_size)
        # Make the Discriminator belive that these are real
        #samples and calculate loss to train the generator
        real_patch = np.ones((batch_size, 16, 16, 1))
        # Updating Generator weights
        discriminator_network.trainable=False
        loss_g, _, _ = pix2pix.train_on_batch(maps_input, \
            [real_patch, maps_output])
        if j%100 == 0:
            print ("Epoch:%.0f, Step:%.0f, D-Loss:%.3f, D-Acc:%.3f,\
            G-Loss:%.3f"%(i,j,loss_d[0],loss_d[1]*100,loss_g))
```

以下是训练日志：

输出：

```
Epoch:0, Step:0, D-Loss:4.919, D-Acc:47.070, G-Loss:76.036
Epoch:0, Step:100, D-Loss:0.392, D-Acc:45.312, G-Loss:12.424
Epoch:0, Step:200, D-Loss:0.241, D-Acc:71.094, G-Loss:8.243
Epoch:0, Step:300, D-Loss:0.718, D-Acc:73.633, G-Loss:8.938
Epoch:0, Step:400, D-Loss:0.188, D-Acc:74.609, G-Loss:21.487
Epoch:0, Step:500, D-Loss:0.135, D-Acc:89.062, G-Loss:8.117
Epoch:0, Step:600, D-Loss:0.097, D-Acc:88.086, G-Loss:9.455
Epoch:0, Step:700, D-Loss:0.377, D-Acc:54.297, G-Loss:10.299
Epoch:0, Step:800, D-Loss:0.029, D-Acc:99.805, G-Loss:14.020
Epoch:0, Step:900, D-Loss:0.137, D-Acc:84.961, G-Loss:19.451
Epoch:0, Step:1000, D-Loss:0.131, D-Acc:83.789, G-Loss:8.633
Epoch:1, Step:0, D-Loss:0.510, D-Acc:52.734, G-Loss:13.977
.  .  .  .  .  .  .  .  .
.  .  .  .  .  .  .  .  .
.  .  .  .  .  .  .  .  .
.  .  .  .  .  .  .  .  .
```

我们的 Pix2Pix GAN 网络相当庞大，训练速度非常慢。因此，我们只训练了非常少的步骤。现在，让我们来看一些结果。

## 步骤 9：结果

在这一步中，我们将查看 Pix2Pix GAN 模型生成的一些翻译结果。我们可以利用 `show_generator_results` 函数来检查生成器在一些随机测试图像上的结果。参见以下代码：

```python
for i in range(5):
    show_generator_results(generator_network)
```

输出：

![一张包含日历的图片，自动生成描述](img/image160.png)

图 8.6：Pix2Pix GAN 在地图数据集上的结果。（上）输入源图像。（中）由 Pix2Pix 生成器翻译的图像，以及（下）图像的真实翻译版本。

图 8.6 展示了 Pix2Pix GAN 生成器的结果。顶行代表我们传递给模型的输入域图像。中间行显示了我们 Pix2Pix GAN 的生成器输出。底行显示了输入图像的真实翻译（来自第二个域）。我们可以清楚地看到，生成器网络能够将源域图像转换为目标域图像。由于这是一个非常大的模型，训练确实非常慢。因此，我们只训练了非常少的步骤。尽管如此，我们仍然可以看到结果开始变得相当不错。

我们刚刚了解了 Pix2Pix GAN 在图像到图像翻译任务上的能力。但是，这个模型需要配对的训练数据。现在，让我们尝试使用 Cycle GAN 模型，它适用于非配对数据。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# 用于苹果到橙子翻译的 Cycle GAN

![image](img/chapter_title_below.png)

## 目标

在本实验中，我们将实现并训练一个 Cycle GAN 模型，并验证其在非配对图像到图像翻译上的结果。

本实验包含以下步骤：

*   导入库

*   下载并解压数据

*   查看一些样本

*   定义生成器网络

*   定义判别器网络

*   定义 Cycle-GAN

*   定义实用函数

*   训练 Cycle-GAN

*   结果

让我们开始吧。

## 步骤 1：导入库

打开一个带有 Python 内核的 Jupyter Notebook，并在一个单元格中导入有用的 Python 包。在本实验中，我们将使用 `numpy` 进行数据操作，`matplotlib` 绘制图像和图表，以及 TensorFlow2 来实现后续的模型架构。

查看以下导入库的代码片段：

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from tqdm import tqdm_notebook
%matplotlib inline
import tensorflow
print (tensorflow.__version__)
```

输出：`2.4.0`

现在让我们获取数据。

## 步骤 2：下载并解压数据

在这一步中，我们将首先从以下 Python 代码片段中给出的 URL 下载 Apple2Orange 数据集。Apple2Orange 是一个公开可用的数据集，由 Cycle GAN 论文的作者发布。

以下代码片段首先解压数据集，然后将训练集和测试集的文件名读入四个列表，两个用于苹果，两个用于橙子：

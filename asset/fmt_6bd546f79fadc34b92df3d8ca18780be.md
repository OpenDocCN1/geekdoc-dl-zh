
## Q11.9. 什么是欺诈检测？

## Q11.10. 什么是KerasClassifier？

## Q11.11. 什么是KerasRegressor？

## Q11.12. 什么是SQL数据库？

## Q11.13. 什么是NoSQL数据库？

## Q11.14. 什么是不可变数据库？

# 第12章 高级人工智能计算

> “人工智能既非善也非恶。它是一种工具。它是我们可以使用的一种技术。”
> 
> —奥伦·埃齐奥尼（美国计算机科学家）

## 章节大纲

- 12.1 引言
- 12.2 基于图形处理单元的人工智能
- 12.3 基于张量处理单元的人工智能
- 12.4 基于智能处理单元的人工智能
- 12.5 基于云计算的人工智能
- 12.6 基于Web的人工智能
- 12.7 代码打包
- 12.8 基于边缘计算的人工智能（树莓派、谷歌TPU套件）
- 12.9 创建移动人工智能应用
- 12.10 量子人工智能
- 12.11 总结
- 12.12 章节复习题

## 12.1 引言

人工智能算法通常计算密集且资源消耗大；因此，它们通常运行在图形处理单元（GPU）和张量处理单元（TPU）上。GPU和TPU硬件通常价格昂贵；因此，通过Google Colab和Kaggle等在线平台利用GPU和TPU功能非常流行。

除了在本地计算机、笔记本电脑或台式机上运行人工智能算法外，人工智能算法也越来越多地在远程服务器上运行；这被称为*云计算*，或云人工智能。当它们在嵌入式设备（如树莓派、微控制器或您的手机）上运行时，这被称为*边缘计算*，或边缘人工智能。

由于物联网（IoT）的快速发展，云人工智能和边缘人工智能正受到越来越多的关注。

在本章中，我们将首先介绍基于GPU和TPU的人工智能，然后介绍云人工智能；我们还将展示如何开发基于Web的人工智能应用。我们还将涵盖使用Kubernetes（K8s）和Docker打包您的AI代码、理解边缘人工智能、开发移动人工智能应用，最后了解量子人工智能。

## 12.2 基于图形处理单元的人工智能

GPU是一种电子图形加速卡，这个术语由Nvidia推广。与设计用于执行通用计算和顺序计算任务的CPU不同，GPU设计用于并行处理大块数据。图12.1展示了CPU和GPU架构之间的关键区别，其中GPU拥有大量的算术逻辑单元（ALU）。GPU最初是为游戏设计的，用于快速处理图像，现在由于其大规模并行数据处理能力，正越来越多地用于人工智能。可以说，GPU点燃了全球范围内的人工智能热潮，并已成为现代超级计算基础设施的关键组成部分。

![](img/0af3630b4fb74ae50fd5239700832216_647_0.png)

以下展示了Nvidia网站上其最新的GeForce RTX 3080 GPU。

```
https://www.nvidia.com/en-gb/geforce/graphics-cards/30-series/rtx-3080/
```

图12.2展示了用于选择AI计算服务器和GPU的Dive to Deep Learning (D2L)网站。从图表中可以看出，性价比最高的是Nvidia GTX 9XX系列，其次是GTX 10XX系列、RTX 20XX系列。Titan系列性能最佳，但也是最昂贵的选择。

![](img/0af3630b4fb74ae50fd5239700832216_648_0.png)

**图12.2：** 用于服务器和GPU选择的D2L网站

（来源：https://d2l.ai/chapter_appendix-tools-for-deep-learning/selecting-servers-gpus.html）

根据以下文章，每美元GPU性能最佳的是最新的Nvidia GeForce RTX 3080（10GB）：

```
https://timdettmers.com/2020/09/07/which-gpu-for-deep-learning/
```

要在本地计算机上使用GPU，您需要遵循以下步骤：

1. 下载并安装Nvidia GPU驱动程序。

   `https://www.nvidia.com/Download/index.aspx`

2. 下载并安装Nvidia CUDA工具包。

   `https://developer.nvidia.com/cuda-toolkit`

3. 下载并安装GPU并安装cuDNN库。

   `https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html`

4. 安装TensorFlow-GPU库。

   `https://www.tensorflow.org/install/gpu`

安装后，您可以运行示例12.1中显示的代码来测试GPU是否适用于TensorFlow、Keras或PyTorch。示例12.1展示了一个简单的GPU测试示例。

```
# 示例 12.1 GPUTest.py
# 使用GPU检查TensorFlow
from tensorflow.python.client import device_lib
print(device_lib.list_local_devices())

# 使用GPU检查Keras
from keras import backend as K
print(K. _get_available_gpus())

#使用GPU检查PyTorch
import torch
print(torch.cuda.is_available())
print(torch.cuda.get_device_name())
```

从Web浏览器登录您的Google Colab账户或Kaggle账户，运行上述代码，并评论结果。

有关GPU用于AI计算的更多详情，请参阅以下内容：

- `https://developer.nvidia.com/deep-learning`
- `https://www.quora.com/What-is-currently-the-best-GPU-for-deep-learning`
- `https://lambdalabs.com/blog/choosing-a-gpu-for-deep-learning/`
- `https://www.tomshardware.com/uk/reviews/gpu-buying-guide,5844.html`

以下展示了使用TensorFlow与GPU的Google Colab Notebook示例。

`https://colab.research.google.com/notebooks/gpu.ipynb`

示例12.2展示了一个简单的GPU测试示例，它不仅显示了您计算机上的GPU是什么，还显示了在GPU和CPU上运行简单的MNIST数据分类代码所需的时间。

```
# 示例 12.2 GPUTest2.ipynb
#import tensorflow and print the version
import tensorflow as tf
print(tf.__version__)

#Display GPU info
device_name = tf.test.gpu_device_name()
if device_name != '/device:GPU:0':
    raise SystemError('GPU device not found')
print('Found GPU at: {}'.format(device_name))

import time
def current_milli_time():
    return round(time.time() * 1000)

#Test MNIST data on GPU
t0 = current_milli_time()
mnist=tf.keras.datasets.mnist
(x_train, y_train), (x_test, y_test) = mnist.load_data()
x_train, x_test = x_train / 255.0, x_test/255.0
with tf.device('/GPU:0'):
    model=tf.keras.models.Sequential([
        tf.keras.layers.Flatten(input_shape=(28,28)),
        tf.keras.layers.Dense(512, activation=tf.nn.relu),
        tf.keras.layers.Dropout(0.2),
        tf.keras.layers.Dense(10, activation=tf.nn.softmax)
    ])
    model.compile(optimizer='adam',
                  loss='sparse_categorical_crossentropy')
    #           metices=['accuracy'])
    model.fit(x_train, y_train, epochs=5)
    model.evaluate(x_test, y_test)
    dt = current_milli_time() - t0
    print("time: ",dt)

    #Test MNIST data on CPU
    t0 = current_milli_time()
    with tf.device('/CPU:0'):
        model=tf.keras.models.Sequential([
            tf.keras.layers.Flatten(input_shape=(28,28)),
            tf.keras.layers.Dense(512, activation=tf.nn.relu),
            tf.keras.layers.Dropout(0.2),
            tf.keras.layers.Dense(10, activation=tf.nn.softmax)
        ])
        model.compile(optimizer='adam',
                      loss='sparse_categorical_crossentropy')
        model.fit(x_train, y_train, epochs=5)
        model.evaluate(x_test, y_test)
        dt = current_milli_time() - t0
        print("time: ",dt)

from tensorflow.python.client import device_lib
device_lib.list_local_devices()
```

### 练习 12.2

从Web浏览器登录您的Google Colab账户或Kaggle账户，运行上述代码，并评论结果。

## 12.3 基于张量处理单元的人工智能

TPU是谷歌开发的一种新型硬件，专为AI计算而设计。它专门为张量运算而设计。在AI计算中，张量是一个多维对象，描述了与向量空间相关的代数对象集合之间的多线性关系。图12.3展示了标量、向量、矩阵和张量之间的区别。

![](img/0af3630b4fb74ae50fd5239700832216_651_0.png)

图12.4展示了TPU架构的Google Cloud网站。

![](img/0af3630b4fb74ae50fd5239700832216_651_1.png)

以下展示了在Colab中使用TPU的Google Colab Notebook示例。它使用一个花卉分类示例来展示如何在Google Colab中使用TPU进行模型训练以及执行分类。

`https://colab.research.google.com/notebooks/tpu.ipynb`

示例12.3展示了一个简单的TPU测试示例，它首先初始化TPU，显示TPU信息，然后在TPU和CPU上执行简单的矩阵计算。您需要将此代码上传到您的Google Colab以运行它。

```
# 示例 12.3 TPU Test
#import tensorflow and print the version
import tensorflow as tf
print(tf.__version__)

#Display TPU info
resolver = tf.distribute.cluster_resolver.TPUClusterResolver(tpu='')
tf.config.experimental_connect_to_cluster(resolver)
# This is the TPU initialization code that has to be at the beginning.
tf.tpu.experimental.initialize_tpu_system(resolver)
print("All devices: ", tf.config.list_logical_devices('TPU'))

import time
def current_milli_time():
    return round(time.time() * 1000)

#Test Matrix calculation on TPU
t0 = current_milli_time()
a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
with tf.device('/TPU:0'):
    c = tf.matmul(a, b)
print("c device: ", c.device)
print(c)
dt = current_milli_time() - t0
print("TPU time: ",dt)

#Test calculation on CPU
t0 = current_milli_time()
a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
with tf.device('/CPU:0'):
    c = tf.matmul(a, b)
print("c device: ", c.device)
print(c)
```

### 练习 12.3

从网页浏览器登录你的 Google Colab 账户，运行之前的代码，并对结果进行评论。

有关 TPU 的更多信息，请查看以下内容：

`https://www.kdnuggets.com/2019/03/train-keras-model-20x-faster-tpu-free.html`

以下是 CPU、GPU 和 TPU 的快速比较：

**性能**

- CPU 每个周期可以处理数十个操作。
- GPU 每个周期可以处理数万个操作。
- TPU 每个周期最多可以处理 128,000 个操作。

**用途**

- CPU 是为解决通用计算问题而设计的处理器。其缓存和内存也针对通用编程问题进行了优化。
- GPU 是为加速图形渲染而设计的处理器。它也已被用于机器学习模型的训练和推理。
- TPU 是为加速使用 TensorFlow 开发的深度学习任务而设计的处理器。它不适用于通用编程。

**AI 计算**

- CPU 在 RNN 上实现了最高的每秒浮点运算次数（FLOPS）利用率，并且由于其大内存容量，支持最大的模型。
- GPU 针对需要大量并行数据的深度学习模型训练进行了优化，这得益于其并行计算能力。
- TPU 针对大批量处理和 CNN 进行了高度优化，具有最高的训练吞吐量。

**制造商**

- CPU：Intel、AMD、Qualcomm、NVIDIA、IBM、Samsung、Hewlett-Packard、VIA、Atmel 等众多厂商
- GPU：NVIDIA、AMD、Broadcom Limited、Imagination Technologies (PowerVR)
- TPU：Google

## 12.4 使用智能处理单元的 AI

如第 1 章所述，智能处理单元（IPU）是一种新型的人工智能计算基础设施，由总部位于英国布里斯托尔的 Graphcore 公司开发。IPU 展现出了优于传统 GPU 的性能，并且更具成本效益。它特别适用于自然语言处理和计算机视觉。

Graphcore 的入门级产品是 IPU-Machine: IPU-M2000。它采用强大的 Colossus MK2 IPU 构建，在纤薄的 1U 刀片中集成了 1 petaFLOP 的 AI 计算能力和高达 526GB 的交换内存。

**IPU-Machine: IPU-M2000** `https://www.graphcore.ai/products/mk2/ipu-m2000-ipu-pod4`

还有更先进的产品，例如 IPU-POD16，它基本上是预配置的四 petaFLOPS AI 系统，以及 IPU-POD64，这是一个 16 petaFLOPS AI 系统。详情请参见以下链接：

- `https://www.graphcore.ai/products/mk2/ipu-pod16`
- `https://www.graphcore.ai/products/mk2/ipu-pod64`

Graphcore 提供名为 Graphcloud 的基于云的 AI 计算服务，这是一个安全的、基于云的商业机器学习（ML）平台，运行在由 Cirrascale 与 Graphcore 合作托管的 Graphcore MK2 IPU-POD 系统上，可供全球客户使用。

**Graphcloud** `https://www.graphcore.ai/graphcloud`

Graphcore 还运营一个学术计划，旨在支持教授、研究人员、首席研究员和研究生使用 IPU 进行研究和发表成果，或将其用于课程或教学中。

- Graphcore 学术计划：

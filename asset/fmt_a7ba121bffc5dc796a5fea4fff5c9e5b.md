
# 什么是 GPU？

## 设备列表

```python
from tensorflow.python.client import device_lib
device_lib.list_local_devices()
```

考虑 Colab 笔记本电脑时，将提供四种设备。这些是 CPU、GPU、XLA_CPU 和 XLA_GPU。这里的列表中显示了四个设备。其中两个是排除 CPU 和 GPU 的一个概念。

正如 TensorFlow 的文档中提到的，XLA 代表“加速线性代数”，TensorFlow 相对较新的优化编译器可以通过将过去的多个 CUDA 内核合并为一个[13](https://stackoverflow.com/questions/52943489/what-is-xla-gpu-and-xla-cpu-for-tensorflow)来进一步加快我们的 ML 模型的 GPU 操作。

```python
import tensorflow as tf
try:
    tf.device('/job:localhost/replica:0/task:0/device:GPU:1')
except RuntimeError as e:
    print(e)
```

如果设备 1 的物理 GPU 不存在，我们建议尝试下面的代码。为了学习所用设备的名称，测试 GPU 将在它是 GPU 时运行。

```python
import tensorflow as tf
tf.test.gpu_device_name()
```

有时会测试模型训练来检查 GPU 的运行速度。通过加载 MNIST 数据集中的数据，卷积网络在特定图层上运行。

```python
import tensorflow as tf
mnist = tf.keras.datasets.fashion_mnist
(training_images, training_labels), (test_images, test_labels) = mnist.load_data()
training_images = training_images / 255.0
test_images = test_images / 255.0
model = tf.keras.models.Sequential([
    tf.keras.layers.Flatten(),
    tf.keras.layers.Dense(128, activation=tf.nn.relu),
    tf.keras.layers.Dense(10, activation=tf.nn.softmax)
])
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
model.fit(training_images, training_labels, epochs=5)
test_loss = model.evaluate(test_images, test_labels)
```

在这里，随着数据数量的增加，问题变得更加复杂，训练之间的差异会变得更大。因为在这个示例代码行中没有非常大的数据集，所以在处理数据时，CPU 和 GPU 之间没有太大的区别。但是在处理大数据的时候会有明显的区别。

```python
import tensorflow as tf
sess = tf.Session(config=tf.ConfigProto(log_device_placement=True))
```

与最近被频繁提及的 Keras 框架 TensorFlow 一起，TensorFlow 现在被用作`tf.keras`。这是应该在深度学习环境中使用的框架。

```bash
pip install keras==2.2.5
```

## 一段时间内 CPU 和 GPU 带宽的比较

> 带宽是指 GPU 与其关联系统之间的外部带宽。它是对连接两者的总线上的数据传输速度的度量（例如，PCIe 或 Thunderbolt）。带宽不是指 GPU 内部的带宽，是衡量 GPU 内部组件之间数据传输速度的指标[7](https://developer.apple.com/documentation/metal/gpu_selection_in_macos/understanding_gpu_bandwidth)[9](https://en.wikipedia.org/wiki/Memory_bandwidth)。

在深度学习过程中训练模型时，CPU 使用了太多内存。原则上，在处理大型数据集时会遇到这种情况。但是在看 GPU 的时候，在训练模型的时候，在用名为 **VRAM** 的内存处理的同时，CPU 剩余的内存会分配给其他任务。因此，即使在复杂的问题中，该过程也可以用很少的循环来完成。

![](img/ab5bcf1288e1338f45bdac9e4b45063a.png)

GPU 与 CPU 性能[Res](https://www.researchgate.net/publication/270222593_To_Use_or_Not_to_Use_Graphics_Processing_Units_for_Pattern_Matching_Algorithms)[2]

高端 NVIDIA GPUs 拥有比任何 CPU 都宽得多的总线和更高的内存时钟频率。最大内存带宽是从处理器的半导体内存中读取数据或向其中存储数据的最大速率（GB/s）。

英特尔酷睿 X 系列处理器的理论最大内存带宽可通过以下方法计算得出：将内存频率（两倍数据速率后的一半 x 2）、宽度字节数和处理器支持的通道数相乘[2](https://www.intel.com/content/www/us/en/products/docs/processors/what-is-a-gpu.html)。

> 例如：
>
> 对于 DDR4 2933，某些 core-x 系列支持的内存为（1466.67 X 2）X 8（字节数宽度）X 4（通道数）= 93866.88 MB/s 带宽，或 94GB/s[Res](https://forums.developer.nvidia.com/t/why-gpu-has-large-memory-bandwidth-than-cpu/10294)[2](https://www.intel.com/content/www/us/en/products/docs/processors/what-is-a-gpu.html)[3]。

由于许多系统变量，如软件工作负载和系统电源状态，内存带宽可能低于预期。

> 高端 NVIDIA GPUs 比任何 CPU 都有更宽的总线和更高的内存时钟速度。考虑到具有最高内存带宽的英特尔酷睿 i7 处理器，它似乎具有 192 位宽的内存总线和高达 800 MHz 的内存速度（有效地）。最快的 NVIDIA GPU 是 GTX 285[Res](https://forums.developer.nvidia.com/t/why-gpu-has-large-memory-bandwidth-than-cpu/10294)[3]。

**披露：** 作为亚马逊的合作伙伴，朝向 AI 可能会从本帖中链接的合格购买中获得一小笔佣金（买家无需额外付费）。如有反馈、问题或疑虑，请发送电子邮件至 pub@towardsai.net。

**免责声明：** 本文所表达的观点均为作者个人观点，不代表与作者（直接或间接）相关的任何公司的观点。这项工作并不打算成为最终产品，而是当前思想的反映，同时也是讨论和改进的催化剂。

**除非另有说明，所有图片均来自作者。**

经由[发布**走向 AI**](https://towardsai.net/)

## 资源

[什么是 GPU？—谷歌联合实验室](https://colab.research.google.com/drive/1FU2P9XDqdX5jB3PR7P6CYLKcUzSK_yl-?usp=sharing)

[什么是 GPU？|走向人工智能教程](https://github.com/towardsai/tutorials/tree/master/what-is-a-gpu)

[用于深度学习、机器学习和数据科学的最佳笔记本电脑](https://pub.towardsai.net/best-laptops-for-machine-learning-deep-learning-data-science-ml-f55602197593)

[使用 Python 进行深度学习](https://amzn.to/2PMJLda)

[深度神经网络的有效处理（计算机体系结构综合讲座）](https://amzn.to/3etZlVk)

[2020 年选择深度学习的最佳 GPU](https://lambdalabs.com/blog/choosing-a-gpu-for-deep-learning/)

坦巴维塔、Vajira & Ragel、罗山 & Elkaduwe、达卡。(2014).使用或不使用：用于模式匹配算法的图形处理单元，[https://www.researchgate.net/publication/270222593_To_Use_or_Not_to_Use_Graphics_Processing_Units_for_Pattern_Matching_Algorithms](https://www.researchgate.net/publication/270222593_To_Use_or_Not_to_Use_Graphics_Processing_Units_for_Pattern_Matching_Algorithms)

[为什么 GPU 比 CPU 内存带宽大？](https://forums.developer.nvidia.com/t/why-gpu-has-large-memory-bandwidth-than-cpu/10294)

[在 Windows | TensorFlow 上从源代码构建](https://www.tensorflow.org/install/source_windows)

## 参考

[1]“图形处理单元”。2021.En.Wikipedia.Org。https://en.wikipedia.org/wiki/Graphics_processing_unit.

[2]“什么是 GPU？图形处理单元定义”。2021.英特尔。https://www.intel.com/content/www/us/en/products/docs/processors/what-is-a-gpu.html.

[3]“神经网络从零开始，详细介绍 Python 代码和数学— I”。2021.走向 AI。https://pub.towardsai.net/building-neural-networks-from-scratch-with-python-code-and-math-in-detail-i-536fae5d7bbf.

[4]来自维基百科，自由百科，https://en.wikipedia.org/wiki/Central_processing_unit.

[5]“什么是 DPU？|英伟达博客”。2020.NVIDIA 官方博客。https://blogs.nvidia.com/blog/2020/05/20/whats-a-dpu-data-processing-unit/.

[6]“CPU Vs GPU：有什么区别？”。2009.NVIDIA 官方博客。https://blogs.nvidia.com/blog/2009/12/16/whats-the-difference-between-a-cpu-and-a-gpu/.

[7]《苹果开发者文档》。2021.Developer.Apple.Com。https://developer.apple.com/documentation/metal/gpu_selection_in_macos/understanding_gpu_bandwidth.

[8]《PyTorch》。2021.En.Wikipedia.Org。https://en.wikipedia.org/wiki/PyTorch.

[9]来自维基百科，自由百科，https://en.wikipedia.org/wiki/Memory_bandwidth.

[10]来自维基百科，自由的百科全书，https://en.wikipedia.org/wiki/TensorFlow.

[11]来自维基百科，自由的百科全书，https://en.wikipedia.org/wiki/Keras.

[12]《算法语录（46 条语录）》。2021.Goodreads.Com。https://www.goodreads.com/quotes/tag/algorithms.

[13]张量流，什么。2018.“什么是 Tensorflow 的 XLA_GPU 和 XLA_CPU”。堆栈溢出。https://stackoverflow.com/questions/52943489/what-is-xla-gpu-and-xla-cpu-for-tensorflow.

**元数据：** {什么是 GPU } {什么是 GPU } {深度学习需要 GPU 吗？} {GPU 和深度学习} { GPU 与 CPU } {并行} {并行计算} {图形处理单元} {图形处理单元讲解}

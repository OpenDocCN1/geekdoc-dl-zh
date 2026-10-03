
# 监督对抗自动编码器

在这一部分，我们比前面的架构更进一步，尝试在潜在代码`z`中加入某种结构。特别是，我们希望该架构能够在完全监控的情况下将类信息与跟踪风格分离开来。为此，我们将之前的架构扩展到下图中的架构。我们将潜在维度分为两部分：第一部分`z`类似于我们在上一个例子中的维度；隐藏代码的第二部分现在是一个 [one-hot vector](https://www.quora.com/What-is-one-hot-encoding-and-when-is-it-used-in-data-science) `y`表示输入到自动编码器的数字的身份。

![aae_semi](img/a0245559b1205faeb90519ac04f628de.png)Supervised Adversarial Autoencoder architecture.

在此设置中，解码器使用一键向量`y`和隐藏代码`z`来重建原始图像。编码器的任务是将样式信息编码到`z`中。在下图中，我们可以看到用 10，000 个带标签的 MNIST 样本训练该架构的结果。该图示出了重建的图像，其中，对于每一行，隐藏代码`z`被固定为特定值，并且类标签`y`的范围从 0 到 9。有效地跨列保持样式。

![disentanglement1](img/e2412de14260c7e613050b70fb7ec3dc.png)Image reconstruction by exploring the latent code `y` while keeping `z` fixed from left to right.

## 半监督方法

作为最后一个实验，我们寻找一种替代方案，以便在只有少量标记信息样本的情况下获得类似的解缠结果。我们可以修改之前的架构，使得 AAE 产生一个由向量`y`（使用 Softmax 表示类别或标签）和连续潜在变量`z`（使用线性层）拼接而成的潜在代码。由于我们希望向量`y`表现为一个 one-hot 向量，我们通过使用第二个对抗网络（判别器为`D_cat`）来强制其遵循分类分布。编码器现在是`q(z, y|x)`。解码器同时使用类标签和连续隐藏代码来重建图像。

![aae002](img/92688a03342da25af18c4ddddc0a7e8d.png)Semi-supervised Adeversarial Autoencoder architecture.

未标记数据通过改进编码器基于重构损失创建隐藏代码的方式以及改进不需要标记信息的发生器和鉴别器网络，对训练过程有所贡献。

![disen](img/6f801aee1978e9a4af82fb14d4c862c5.png)Disentanglement with semi supervised approach.

值得注意的是，现在，我们不仅可以生成具有较少标记信息的图像，而且还可以通过查看潜在代码`y`并挑选具有最高值的图像来对没有标记的图像进行分类。在当前设置下，使用 100 个标记样本和 47，000 个未标记样本，分类损失约为 3%。

## 关于 GPU 培训

最后，我们在 Paperspace 平台的两个不同的 GPU 和 CPU 上对最后一个算法的训练时间做了一个简短的比较。尽管这种架构并不十分复杂，并且由几个线性层组成，但当利用 GPU 加速时，训练时间的改进是巨大的。使用 Nvidia Quadro M4000，500 epochs 训练时间从 CPU 的近 4 小时减少到约 9 分钟，在 Nvidia Quadro P5000 中进一步减少到 6 分钟。

![tt](img/05d7e2a0df30940ed4042223a57dc557.png)Training time with and without GPU acceleration

## 更多材料

* [什么是可变自动编码器](https://jaan.io/what-is-variational-autoencoder-vae-tutorial)(教程)
* [自动编码变分贝叶斯](https://arxiv.org/abs/1312.6114)(原文)
* [对抗性自动编码器](https://arxiv.org/abs/1511.05644)(原文)
* [建造能想象和推理的机器：深度生成模型的原理和应用](http://videolectures.net/deeplearning2016_mohamed_generative_models/)(视频讲座)

要开始使用您自己的 ML-in-a-box 设置，[在此注册。](https://www.paperspace.com/account/signup?utm-campaign=pytorchblog)


## 图 8-6. 反向扩散过程 `p[θ].(x[t−1]|x[t])` 试图撤销前向扩散过程产生的噪声

反向扩散过程与变分自编码器的解码器有许多相似之处。在这两者中，我们都旨在使用神经网络将随机噪声转换为有意义的输出。扩散模型与 VAE 之间的区别在于，在 VAE 中，前向过程（将图像转换为噪声）是模型的一部分（即它是可学习的），而在扩散模型中，它是无参数的。

因此，应用与变分自编码器相同的损失函数是有意义的。原始的 DDPM 论文推导出了该损失函数的精确形式，并表明它可以通过训练一个网络 `ϵ[θ]` 来预测在时间步 `t` 添加到给定图像 `x[0]` 的噪声 `ϵ` 来进行优化。

换句话说，我们采样一张图像 `x[0]`，并通过 `t` 个加噪步骤对其进行变换，得到图像 `x[t] = sqrt(ᾱ[t]) * x[0] + sqrt(1 - ᾱ[t]) * ϵ`。我们将这张新图像和加噪率 `ᾱ[t]` 提供给神经网络，并要求它预测 `ϵ`，针对预测值 `ϵθ` 和真实值 `ϵ` 之间的平方误差进行梯度下降。

我们将在下一节中查看神经网络的结构。值得注意的是，扩散模型实际上维护了网络的两个副本：一个用于通过梯度下降进行主动训练，另一个（EMA 网络）是主动训练网络在先前训练步骤中权重的指数移动平均（EMA）。EMA 网络不易受到训练过程中短期波动和尖峰的影响，使其比主动训练网络更稳健，更适合生成。因此，每当我们想从网络生成输出时，我们都会使用 EMA 网络。

模型的训练过程如图 8-7 所示。

![](img/gdl2_0807.png)

## 图 8-7. 去噪扩散模型的训练过程（来源：[Ho et al., 2020](https://arxiv.org/abs/2006.11239)）

在 Keras 中，我们可以按照示例 8-5 所示来编写这个训练步骤。

### 示例 8-5. Keras 扩散模型的 `train_step` 函数

```
class DiffusionModel(models.Model):
    def __init__(self):
        super().__init__()
        self.normalizer = layers.Normalization()
        self.network = unet
        self.ema_network = models.clone_model(self.network)
        self.diffusion_schedule = cosine_diffusion_schedule

    ...

    def denoise(self, noisy_images, noise_rates, signal_rates, training):
        if training:
            network = self.network
        else:
            network = self.ema_network
        pred_noises = network(
            [noisy_images, noise_rates**2], training=training
        )
        pred_images = (noisy_images - noise_rates * pred_noises) / signal_rates

        return pred_noises, pred_images

    def train_step(self, images):
        images = self.normalizer(images, training=True) 
        noises = tf.random.normal(shape=tf.shape(images)) 
        batch_size = tf.shape(images)[0]
        diffusion_times = tf.random.uniform(
            shape=(batch_size, 1, 1, 1), minval=0.0, maxval=1.0
        ) 
        noise_rates, signal_rates = self.cosine_diffusion_schedule(
            diffusion_times
        ) 
        noisy_images = signal_rates * images + noise_rates * noises 
        with tf.GradientTape() as tape:
            pred_noises, pred_images = self.denoise(
                noisy_images, noise_rates, signal_rates, training=True
            ) 
            noise_loss = self.loss(noises, pred_noises)  
        gradients = tape.gradient(noise_loss, self.network.trainable_weights)
        self.optimizer.apply_gradients(
            zip(gradients, self.network.trainable_weights)
        ) 
        self.noise_loss_tracker.update_state(noise_loss)

        for weight, ema_weight in zip(
            self.network.weights, self.ema_network.weights
        ):
            ema_weight.assign(0.999 * ema_weight + (1 - 0.999) * weight) 

        return {m.name: m.result() for m in self.metrics}

    ...
```

![1](img/#ch08.xhtml_co_diffusion_models_CO4-1)

我们首先对一批图像进行归一化，使其具有零均值和单位方差。

![2](img/#ch08.xhtml_co_diffusion_models_CO4-2)

接下来，我们采样噪声以匹配输入图像的形状。

![3](img/#ch08.xhtml_co_diffusion_models_CO4-3)

我们还采样随机的扩散时间…

![4](img/#ch08.xhtml_co_diffusion_models_CO4-4)

…并使用这些时间根据余弦扩散调度生成噪声率和信号率。

![5](img/#ch08.xhtml_co_diffusion_models_CO4-5)

然后，我们将信号和噪声权重应用于输入图像，以生成带噪图像。

![6](img/#ch08.xhtml_co_diffusion_models_CO4-6)

接下来，我们通过让网络预测噪声，然后使用提供的 `noise_rates` 和 `signal_rates` 来撤销加噪操作，从而对带噪图像进行去噪。

![7](img/#ch08.xhtml_co_diffusion_models_CO4-7)

然后，我们可以计算预测噪声与真实噪声之间的损失（平均绝对误差）…

![8](img/#ch08.xhtml_co_diffusion_models_CO4-8)

…并针对此损失函数执行梯度下降步骤。

![9](img/#ch08.xhtml_co_diffusion_models_CO4-9)

在梯度步骤之后，EMA 网络权重会更新为现有 EMA 权重和已训练网络权重的加权平均值。

## U-Net 去噪模型

既然我们已经了解了需要构建的神经网络类型（一种预测添加到给定图像上的噪声的网络），我们就可以看看使其成为可能的架构了。

DDPM 论文的作者使用了一种称为 *U-Net* 的架构。该网络的示意图如图 8-8 所示，明确显示了张量通过网络时的形状。

![](img/gdl2_0808.png)

## 图 8-8. U-Net 架构图

与变分自编码器类似，U-Net 由两部分组成：下采样部分，输入图像在空间上被压缩但在通道上被扩展；上采样部分，表示在空间上被扩展，同时通道数减少。然而，与 VAE 不同的是，网络的上采样和下采样部分中具有相同空间形状的层之间还存在 *跳跃连接*。VAE 是顺序的；数据从输入到输出，一层接一层地流经网络。U-Net 则不同，因为跳跃连接允许信息绕过网络的部分区域，直接流向后面的层。

当我们希望输出与输入具有相同的形状时，U-Net 特别有用。在我们的扩散模型示例中，我们希望预测添加到图像上的噪声，其形状与图像本身完全相同，因此 U-Net 是网络架构的自然选择。

首先，让我们看看在 Keras 中构建这个 U-Net 的代码，如示例 8-6 所示。

### 示例 8-6. Keras 中的 U-Net 模型

```
noisy_images = layers.Input(shape=(64, 64, 3)) 
x = layers.Conv2D(32, kernel_size=1)(noisy_images) 

noise_variances = layers.Input(shape=(1, 1, 1)) 
noise_embedding = layers.Lambda(sinusoidal_embedding)(noise_variances) 
noise_embedding = layers.UpSampling2D(size=64, interpolation="nearest")(
    noise_embedding
) 

x = layers.Concatenate()([x, noise_embedding]) 

skips = [] 

x = DownBlock(32, block_depth = 2)([x, skips]) 
x = DownBlock(64, block_depth = 2)([x, skips])
x = DownBlock(96, block_depth = 2)([x, skips])

x = ResidualBlock(128)(x) 
x = ResidualBlock(128)(x)

x = UpBlock(96, block_depth = 2)([x, skips]) 
x = UpBlock(64, block_depth = 2)([x, skips])
x = UpBlock(32, block_depth = 2)([x, skips])

x = layers.Conv2D(3, kernel_size=1, kernel_initializer="zeros")(x) 

unet = models.Model([noisy_images, noise_variances], x, name="unet") 
```

![1](img/#ch08.xhtml_co_diffusion_models_CO5-1)

U-Net 的第一个输入是我们希望去噪的图像。

![2](img/#ch08.xhtml_co_diffusion_models_CO5-2)

该图像通过一个 `Conv2D` 层以增加通道数。

![3](img/#ch08.xhtml_co_diffusion_models_CO5-3)

U-Net 的第二个输入是噪声方差（一个标量）。

![4](img/#ch08.xhtml_co_diffusion_models_CO5-4)

这使用正弦嵌入进行编码。

![5](img/#ch08.xhtml_co_diffusion_models_CO5-5)

该嵌入在空间维度上被复制，以匹配输入图像的大小。

![6](img/#ch08.xhtml_co_diffusion_models_CO5-6)

两个输入流在通道维度上被连接。

![7](img/#ch08.xhtml_co_diffusion_models_CO5-7)

`skips` 列表将保存我们希望连接到下游 `UpBlock` 层的 `DownBlock` 层的输出。

![8](img/#ch08.xhtml_co_diffusion_models_CO5-8)

张量通过一系列 `DownBlock` 层，这些层减小图像大小，同时增加通道数。

![9](img/#ch08.xhtml_co_diffusion_models_CO5-9)

然后，张量通过两个 `ResidualBlock` 层，这些层保持图像大小和通道数不变。

![10](img/#ch08.xhtml_co_diffusion_models_CO5-10)

接下来，张量通过一系列 `UpBlock` 层，这些层增加图像大小，同时减少通道数。跳跃连接整合了来自早期 `DownBlock` 层的输出。

![11](img/#ch08.xhtml_co_diffusion_models_CO5-11)

最终的 `Conv2D` 层将通道数减少到三个（RGB）。

![12](img/#ch08.xhtml_co_diffusion_models_CO5-12)

U-Net 是一个 Keras `Model`，它以带噪图像和噪声方差作为输入，并输出预测的噪声图。

要详细理解 U-Net，我们需要探讨四个更多概念：噪声方差的正弦嵌入、`ResidualBlock`、`DownBlock` 和 `UpBlock`。

### 正弦嵌入

*正弦嵌入* 最早由 Vaswani 等人的一篇论文提出。^(6) 我们将使用 Mildenhall 等人题为“NeRF：将场景表示为用于视图合成的神经辐射场”的论文中所采用的该原始思想的改编版本。^(7)

其思想是，我们希望能够将一个标量值（噪声方差）转换为一个独特的高维向量，该向量能够提供更复杂的表示，以供网络下游使用。原始论文使用此思想将句子中单词的离散位置编码为向量；NeRF 论文将此思想扩展到连续值。

具体来说，一个标量值 *x* 按以下方程进行编码：

*γ*(*x*) = (sin(2πe^(0f)*x*), ⋯, sin(2πe^((L−1)f))*x*), cos(2πe^(0f)*x*), ⋯, cos(2πe^((L−1)f)*x*))

其中我们选择 *L* = 16 作为所需噪声嵌入长度的一半，`f = ln(1000) / (L - 1)` 作为频率的最大缩放因子。

这产生了如图 8-9 所示的嵌入模式。

![](img/gdl2_0809.png)

## 图 8-9. 噪声方差从 0 到 1 的正弦嵌入模式

我们可以如示例 8-7 所示编写此正弦嵌入函数。这将单个噪声方差标量值转换为长度为 32 的向量。

### 示例 8-7. 编码噪声方差的 `sinusoidal_embedding` 函数

```python
def sinusoidal_embedding(x):
    frequencies = tf.exp(
        tf.linspace(
            tf.math.log(1.0),
            tf.math.log(1000.0),
            16,
        )
    )
    angular_speeds = 2.0 * math.pi * frequencies
    embeddings = tf.concat(
        [tf.sin(angular_speeds * x), tf.cos(angular_speeds * x)], axis=3
    )
    return embeddings
```

### ResidualBlock

`DownBlock` 和 `UpBlock` 都包含 `ResidualBlock` 层，所以让我们从这些开始。我们在构建 PixelCNN 的第 5 章中已经探讨过残差块，但为了完整性，我们将在此回顾一下。

*残差块* 是一组层，包含一个跳跃连接，将输入添加到输出。残差块帮助我们构建更深的网络，这些网络可以学习更复杂的模式，而不会像梯度消失和退化问题那样严重。梯度消失问题是指随着网络变深，通过更深层传播的梯度变得非常小，因此学习非常缓慢。退化问题是指随着神经网络变深，它们不一定比其较浅的对应网络更准确——准确率似乎在某个深度达到饱和，然后迅速下降。

# 退化

退化问题有些违反直觉，但在实践中观察到，因为较深的层必须至少学习恒等映射，这并非易事——特别是考虑到较深网络面临的其他问题，例如梯度消失问题。

解决方案最早由 He 等人在 2015 年的 ResNet 论文中提出，^(8) 非常简单。通过在主要加权层周围包含一个跳跃连接 *高速公路*，该块可以选择绕过复杂的权重更新，而简单地传递恒等映射。这允许网络在不牺牲梯度大小或网络准确性的情况下训练到很深的深度。

`ResidualBlock` 的示意图如图 8-10 所示。请注意，在某些残差块中，我们还在跳跃连接上包含一个额外的内核大小为 1 的 `Conv2D` 层，以使通道数与块的其余部分保持一致。

![](img/gdl2_0810.png)

## 图 8-10. U-Net 中的 `ResidualBlock`

我们可以如示例 8-8 所示在 Keras 中编写 `ResidualBlock`。

### 示例 8-8. U-Net 中 `ResidualBlock` 的代码

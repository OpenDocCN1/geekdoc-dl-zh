
前面图像的像素值是归一化的。在上述代码中，第 4 行，我们在绘制之前对生成的图像进行反归一化。绘制的图像如图 13.9 所示：

![](img/Figure_13.9.png)

图 13.9：生成的图像

上图所示的所有图像都是由 DCGAN 模型生成的，在实际数据集中并不存在。

## 变分自编码器

VAE 是一类生成模型，在深度学习领域获得了广泛关注。它们为学习复杂数据分布的潜在表示提供了强大的框架，并在包括图像生成、异常检测和数据压缩在内的各个领域找到了应用。

在深入了解 VAE 之前，让我们首先理解传统自编码器的基础知识。自编码器是一种神经网络，经过训练以学习输入数据的压缩表示，通常通过编码器-解码器架构实现。编码器将输入数据映射到低维潜在空间，而解码器从这个潜在表示重建原始输入。自编码器主要用于降维和数据压缩，以及去噪和异常检测。参见图 13.10：

![](img/Figure_13.10.png)

图 13.10：VAE 架构

虽然传统自编码器在学习有用的潜在表示方面很有效，但它们缺乏对生成过程的控制。换句话说，它们不是为建模数据的底层概率分布而设计的。这一局限性使得生成新样本或在潜在空间中进行有意义的插值变得困难。

VAE 通过将概率建模引入自编码器框架来解决这一局限性。通过将潜在空间建模为概率分布，VAE 提供了一种强大的工具，用于生成遵循与训练数据相同分布的新数据点。VAE 在不同领域找到了众多应用：

- VAE 可以通过从潜在空间采样来生成新样本。这种能力对于生成逼真的图像、音乐或文本特别有用。
- VAE 可以学习正常数据的分布，使它们能够识别与该分布显著偏离的异常样本。
- 通过在不完整数据上训练并重建缺失部分，VAE 可以填补数据集中的缺失值，使它们对数据预处理任务很有价值。
- VAE 可以从不同领域学习共享的潜在表示，实现领域之间的知识迁移，并促进图像风格迁移等任务。

### 架构

VAE 的架构由编码器、解码器和损失函数组成。让我们详细检查每个组件：

- **编码器**：编码器接收输入数据并将其映射到潜在空间。它通常由几个隐藏层组成，这些层逐步减少输入维度，直到达到所需的潜在空间大小。对于图像数据，我们可以使用卷积层。编码器的输出是多元高斯分布或正态分布的均值和方差参数，这些参数描述了潜在表示。
- **解码器**：解码器从潜在空间中获取样本，并将其映射回原始数据空间。与编码器类似，它通常包含多个层，这些层逐渐增加维度，直到与原始输入维度匹配。对于图像数据，我们可以使用转置卷积进行上采样。解码器的输出是输入的重建版本。
- **损失函数**：VAE 中使用的损失函数由两个部分组成：重建损失和正则化项。重建损失衡量输入和解码器输出之间的差异，鼓励准确重建。正则化项通过惩罚偏离该分布的情况，确保潜在空间遵循期望的分布（通常是单位高斯分布）。

VAE 提供了一种有理论依据的概率框架，但可能会生成模糊的样本。

### 训练变分自编码器

训练 VAE 涉及优化编码器和解码器的参数，以准确重建输入数据，同时确保潜在空间符合期望的概率分布。训练过程可以总结如下：

1. 采样：给定一个输入样本，从编码器输出（均值和方差）定义的分布中采样一个潜在向量。
2. 重建：将采样的潜在向量输入解码器，解码器重建输入数据。
3. 损失计算：通过比较解码器输出与原始输入来计算重建损失。此外，正则化项会对偏离期望分布的情况进行惩罚。
4. 反向传播：计算损失函数关于模型参数的梯度，并使用优化算法（如`Adam`）更新编码器和解码器的权重。

训练过程持续进行若干次迭代或轮次，直到模型收敛，最终得到一个能够生成有意义的潜在表示并产生高质量重建结果的编码器-解码器对。

## 构建变分自编码器模型

在本节中，我们将使用 TensorFlow 2 构建一个 VAE 模型。首先，我们将加载 Fashion MNIST 数据，进行一些预处理，并以与之前 DCGAN 相同的方式从中创建数据集。请参考以下代码：

```
import numpy as np
import matplotlib.pyplot as plt
import tensorflow as tf

(train_images, train_labels), (test_images, test_labels) = tf.keras.datasets.fashion_mnist.load_data()

train_images = np.expand_dims(train_images, -1).astype('float32')
test_images = np.expand_dims(test_images[:20], -1).astype('float32')

train_images = train_images/255.0
test_images = test_images/255.0

BUFFER_SIZE = 60000
BATCH_SIZE = 128
train_dataset = tf.data.Dataset.from_tensor_slices(train_images).shuffle(BUFFER_SIZE).batch(BATCH_SIZE).prefetch(1)
```

如上述代码所示，这次我们保留了测试图像，以便后续作为输入进行重建。在第 8 行中，我们只保留了测试数据中的 20 个样本用于重建。我们还可以注意到，与 DCGAN 不同，这里我们通过将像素值除以 255 进行了归一化，因为在 VAE 中我们不会使用`tanh`激活函数。

编码器定义在以下代码中：

```
latent_space_dim = 16
def create_encoder():
  inputs = tf.keras.layers.Input(shape=(28,28,1))

  x = tf.keras.layers.Conv2D(32, (3,3), padding="same")(inputs)
  x = tf.keras.layers.BatchNormalization()(x)
  x = tf.keras.layers.LeakyReLU()(x)

  x = tf.keras.layers.Conv2D(64, (3,3), padding="same", strides=2)(x)
  x = tf.keras.layers.BatchNormalization()(x)
  x = tf.keras.layers.LeakyReLU()(x)

  x = tf.keras.layers.Conv2D(64, (3,3), padding="same", strides=2)(x)
  x = tf.keras.layers.BatchNormalization()(x)
  x = tf.keras.layers.LeakyReLU()(x)

  x = tf.keras.layers.Conv2D(64, (3,3), padding="same")(x)
  x = tf.keras.layers.BatchNormalization()(x)
  x = tf.keras.layers.LeakyReLU()(x)

  x = tf.keras.layers.Flatten()(x)

  mean = tf.keras.layers.Dense(units=latent_space_dim)(x)
  log_var = tf.keras.layers.Dense(units=latent_space_dim)(x)

  def sampling(mean_log_var):
    mean, log_var = mean_log_var
    epsilon = tf.random.normal(shape=tf.shape(mean))
    random_sample = mean + tf.math.exp(log_var/2) * epsilon
    return random_sample

  outputs = tf.keras.layers.Lambda(sampling)([mean, log_var])

  model = tf.keras.Model(inputs=inputs, outputs=[mean, log_var, outputs])
  return model
```

如上述代码所示，在第 1 行中，我们首先定义了潜在空间的维度。编码器是一个典型的卷积神经网络（CNN），其区别在于输出端有一个采样操作。我们使用`tf.keras.layers.Flatten()`将最后一个卷积层的输出展平，将二维特征图转换为一维向量。然后，我们添加了两个全连接层来估计潜在空间分布的`mean`（均值）和`log`方差。

我们定义了`sampling`函数来执行 VAE 重参数化技巧所需的采样操作。它以`mean`（均值）和`log`方差作为输入，并返回来自潜在空间的随机样本。这是通过从均值为 0、方差为 1 的正态分布中采样，将其乘以 log 方差一半的指数，然后加到均值上来实现的。`outputs`层使用`tf.keras.layers.Lambda()`创建，它将任意表达式包装为 Layer 对象。该层调用`sampling`函数，并以`mean`和`log_var`作为输入。该层表示采样的潜在空间值。模型返回`mean`（均值）、`log`方差和采样结果作为输出。

现在让我们在以下代码中定义解码器：

```
def create_decoder():
  inputs = tf.keras.layers.Input(shape=(latent_space_dim))
  x = tf.keras.layers.Dense(units=7*7*64)(inputs)
  x = tf.keras.layers.Reshape((7,7,64))(x)
  x = tf.keras.layers.Conv2DTranspose(64, (3, 3), padding="same")(x)
  x = tf.keras.layers.BatchNormalization()(x)
  x = tf.keras.layers.LeakyReLU()(x)

  x = tf.keras.layers.Conv2DTranspose(64, (3, 3), padding="same", strides=2)(x)
  x = tf.keras.layers.BatchNormalization()(x)
  x = tf.keras.layers.LeakyReLU()(x)

  x = tf.keras.layers.Conv2DTranspose(64, (3, 3), padding="same", strides=2)(x)
  x = tf.keras.layers.BatchNormalization()(x)
  x = tf.keras.layers.LeakyReLU()(x)

  x = tf.keras.layers.Conv2DTranspose(1, (3, 3), padding="same")(x)
  outputs = tf.keras.layers.LeakyReLU()(x )
  model = tf.keras.Model(inputs=inputs, outputs=outputs)
  return model
```

如上述代码所示，解码器与之前讨论的 GAN 的生成器部分类似。我们使用转置卷积将潜在向量上采样为更高分辨率的类图像输出。

我们现在可以创建编码器和解码器模型，并为它们定义优化器。请参考以下代码：

```
encoder_model = create_encoder()
decoder_model = create_decoder()
optimizer_enc = tf.keras.optimizers.Adam(learning_rate=5e-4)
optimizer_dec = tf.keras.optimizers.Adam(learning_rate=5e-4)
```

现在我们将定义 VAE 的损失函数。VAE 损失函数是两个损失的和：重建损失和 Kullback-Leibler（KL）散度。重建损失就是输入编码器的真实图像与解码器重建的图像之间的差异。它用于增加生成输出与输入数据相似的可能性。KL 散度衡量一个概率分布与另一个概率分布之间的差异。如果两个分布相同，KL 散度为 0。在这里，KL 散度是一个正则化项，它促使学习到的潜在分布接近标准正态分布。请参考以下代码：

```
def vae_loss(y_true, y_pred, mean, log_var):
  reconstruction_loss = tf.math.reduce_mean(tf.math.reduce_sum(tf.keras.losses.binary_crossentropy(y_true, y_pred), axis=(1, 2)))
  kl_loss = -0.5 * (1 + log_var - tf.math.square(mean) - tf.math.exp(log_var))
  kl_loss = tf.math.reduce_mean(tf.math.reduce_sum(kl_loss, axis=1))
  return (reconstruction_loss + kl_loss)
```

在上述代码中，我们通过计算实际图像（`y_true`）与重建图像（`y_pred`）之间的二元交叉熵损失来计算重建损失。我们将逐元素的二元交叉熵损失沿维度`(1, 2)`求和，这两个维度对应输入图像的高度和宽度维度，然后计算批次中重建损失的均值。

接着，我们计算了学习到的潜在分布与标准正态分布之间的 KL 散度。我们还将`kl_loss`沿轴 1 求和，然后计算批次平均值。该函数返回重建损失与`kl_loss`的总和。我们现在可以开始训练过程，如下所示：

```
1. EPOCHS=50

2. for epoch in range(EPOCHS):

3.   print(epoch)

4.   for image_batch in train_dataset:

5. with tf.GradientTape() as enc_tape, tf.GradientTape() as dec_tape:

6.   mean, log_var, enc_outputs = encoder_model(image_batch)

7.   reconstruction = decoder_model(enc_outputs)

8.   total_loss = vae_loss(image_batch, reconstruction, mean, log_var)

9.  

10. gradients_enc = enc_tape.gradient(total_loss, encoder_model.trainable_variables)

11. gradients_dec = dec_tape.gradient(total_loss, decoder_model.trainable_variables)

12.  

13. optimizer_enc.apply_gradients(zip(gradients_enc, encoder_model.trainable_variables))

14. optimizer_dec.apply_gradients(zip(gradients_dec, decoder_model.trainable_variables))
```

上述代码中的训练过程与之前执行的 DCGAN 模型非常相似。如第 6 行所定义，编码器模型返回`mean`、`log`方差和采样结果作为输出。第 7 行将采样结果或潜在空间输入到解码器模型中。在这种情况下，我们使用了`vae_loss()`函数。

训练完成后，我们可以将测试图像输入编码器模型以生成潜在空间。然后，我们可以将该潜在表示传递给解码器模型以获得重建图像。参考以下代码：

```
1. mean, log_var, enc_outputs = encoder_model(test_images, training=False)

2. reconst = decoder_model(enc_outputs, training=False)
```

我们可以按如下方式绘制重建图像：

```
1. fig = plt.figure(figsize=(4, 4))

2. for i in range(20):

3.   ax = fig.add_subplot(5, 4, i+1)

4.   ax.axis('off')

5.   ax.imshow(reconst[i, :,:,0]*255.0, cmap = 'gray')
```

重建图像如图 13.11 所示：

![](img/Figure_13.11.png)

图 13.11：重建图像

可以使用以下代码显示实际测试图像：

```
1. fig = plt.figure(figsize=(4, 4))

2. for i in range(20):

3.   ax = fig.add_subplot(5, 4, i+1)

4.   ax.axis('off')

5.   ax.imshow(test_images[i, :,:,0]*255, cmap = 'gray')
```

测试图像如图 13.12 所示：

![](img/Figure_13.12.png)

图 13.12：实际测试图像

通过比较上面的最后两幅图，我们可以注意到 VAE 的一个常见挑战是它们倾向于生成模糊图像。这种模糊性源于 VAE 目标函数的性质和潜在变量采样过程。我们可以尝试使用更深或更宽的神经网络，或应用后处理技术（如锐化滤波器或去噪算法）来增强生成图像的视觉质量。

需要注意的是，虽然 VAE 可能会生成模糊图像，但它们仍然提供了有价值的特性，例如学习可解释的潜在表示和执行受控的潜在空间操作的能力。

## 结论

本章全面概述了构建 GAN 模型。我们探讨了 GAN 中涉及的关键组件和概念，并讨论了训练 GAN 以生成逼真高质量图像的过程。

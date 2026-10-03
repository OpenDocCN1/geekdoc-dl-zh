
使用（尚未训练的）判别器将生成的图像分类为真实或伪造。该模型将被训练为对真实图像输出正值，对伪造图像输出负值。

```python
discriminator = make_discriminator_model()
decision = discriminator(generated_image)
print (decision)
```

```python
tf.Tensor([[0.0003284]], shape=(1, 1), dtype=float32)
```

## 18.4 定义损失和优化器

为两个模型定义损失函数和优化器。

```python
# This method returns a helper function to compute cross_entropy loss
cross_entropy = tf.keras.losses.BinaryCrossentropy(from_logits=True)
```

### 18.4.1 判别器损失

此方法量化判别器区分真实图像和伪造图像的能力。它将判别器对真实图像的预测与一个全1数组进行比较，将判别器对伪造（生成）图像的预测与一个全0数组进行比较。

```python
def discriminator_loss(real_output, fake_output):
    real_loss = cross_entropy(tf.ones_like(real_output), real_output)
    fake_loss = cross_entropy(tf.zeros_like(fake_output), fake_output)
    total_loss = real_loss + fake_loss
    return total_loss
```

### 18.4.2 生成器损失

生成器的损失量化了它欺骗判别器的能力。直观地说，如果生成器表现良好，判别器会将伪造图像分类为真实（或1）。在这里，我们将判别器对生成图像的决策与一个全1数组进行比较。

```python
def generator_loss(fake_output):
    return cross_entropy(tf.ones_like(fake_output), fake_output)
```

判别器和生成器的优化器是不同的，因为我们将分别训练两个网络。

```python
generator_optimizer = tf.keras.optimizers.Adam(1e-4)
discriminator_optimizer = tf.keras.optimizers.Adam(1e-4)
```

## 18.5 保存检查点

本笔记本还演示了如何保存和恢复模型，这在长时间运行的训练任务被中断时会很有帮助。

```python
checkpoint_dir = './training_checkpoints'
checkpoint_prefix = os.path.join(checkpoint_dir, "ckpt")
checkpoint = tf.train.Checkpoint(generator_optimizer=generator_optimizer,
                                 discriminator_optimizer=discriminator_optimizer,
                                 generator=generator,
                                 discriminator=discriminator)
```

## 18.6 定义训练循环

```python
EPOCHS = 50
noise_dim = 100
num_examples_to_generate = 16

# 我们将重复使用这个种子（这样更容易）
# 在动画 GIF 中可视化进度）
seed = tf.random.normal([num_examples_to_generate, noise_dim])
```

训练循环从生成器接收一个随机种子作为输入开始。该种子用于生成一张图像。然后，判别器用于对真实图像（从训练集中抽取）和假图像（由生成器生成）进行分类。计算每个模型的损失，并使用梯度来更新生成器和判别器。

```python
# 注意 `tf.function` 的使用
# 此注解会导致函数被“编译”。
@tf.function
def train_step(images):
    noise = tf.random.normal([BATCH_SIZE, noise_dim])

    with tf.GradientTape() as gen_tape, tf.GradientTape() as disc_tape:
        generated_images = generator(noise, training=True)

        real_output = discriminator(images, training=True)
        fake_output = discriminator(generated_images, training=True)

        gen_loss = generator_loss(fake_output)
        disc_loss = discriminator_loss(real_output, fake_output)

    gradients_of_generator = gen_tape.gradient(gen_loss, generator.trainable_variables)
    gradients_of_discriminator = disc_tape.gradient(disc_loss, discriminator.trainable_variables)

    generator_optimizer.apply_gradients(zip(gradients_of_generator, generator.trainable_variables))
    discriminator_optimizer.apply_gradients(zip(gradients_of_discriminator, discriminator.trainable_variables))
```

```python
def train(dataset, epochs):
    for epoch in range(epochs):
        start = time.time()

        for image_batch in dataset:
            train_step(image_batch)

        # 在训练过程中为 GIF 生成图像
        display.clear_output(wait=True)
        generate_and_save_images(generator,
                                epoch + 1,
                                seed)

        # 每 15 个 epoch 保存一次模型
        if (epoch + 1) % 15 == 0:
            checkpoint.save(file_prefix = checkpoint_prefix)

        print ('Time for epoch {} is {} sec'.format(epoch + 1,
                                                    time.time()-start))

    # 在最后一个 epoch 之后生成
    display.clear_output(wait=True)
    generate_and_save_images(generator,
                            epochs,
                            seed)
```

生成并保存图像。

```python
def generate_and_save_images(model, epoch, test_input):
    # 注意 `training` 被设置为 False。
    # 这样所有层都以推理模式运行（批归一化）。
    predictions = model(test_input, training=False)

    fig = plt.figure(figsize=(4,4))

    for i in range(predictions.shape[0]):
        plt.subplot(4, 4, i+1)
        plt.imshow(predictions[i, :, :, 0] * 127.5 + 127.5, cmap='gray')
        plt.axis('off')

    plt.savefig('image_at_epoch_{:04d}.png'.format(epoch))
    plt.show()
```

### 18.6.1 训练模型

调用上面定义的 `train()` 方法来同时训练生成器和判别器。请注意，训练 GAN 可能比较棘手。重要的是生成器和判别器不要相互压制（例如，它们的训练速率应相似）。

在训练开始时，生成的图像看起来像随机噪声。随着训练的进行，生成的数字将看起来越来越真实。大约 50 个 epoch 后，它们类似于 MNIST 数字。在 Colab 的默认设置下，这可能需要大约一分钟/epoch。

```python
train(train_dataset, EPOCHS)
```

![](img/fe95169249cfa7d2485028a094921a0b_297_0.png)

恢复最新的检查点。

```python
checkpoint.restore(tf.train.latest_checkpoint(checkpoint_dir))
```

```
<tensorflow.python.training.tracking.util.CheckpointLoadStatus at 0x7f2729bc3128>
```

### 18.6.2 创建 GIF

```python
# 使用 epoch 号显示单个图像
def display_image(epoch_no):
  return PIL.Image.open('image_at_epoch_{:04d}.png'.format(epoch_no))
```

```python
display_image(EPOCHS)
```

![](img/fe95169249cfa7d2485028a094921a0b_298_0.png)

使用 imageio 使用训练期间保存的图像创建动画 gif。

```python
anim_file = 'dcgan.gif'

with imageio.get_writer(anim_file, mode='I') as writer:
    filenames = glob.glob('image*.png')
    filenames = sorted(filenames)
    for filename in filenames:
        image = imageio.imread(filename)
        writer.append_data(image)
    image = imageio.imread(filename)
    writer.append_data(image)
```

```python
import tensorflow_docs.vis.embed as embed
embed.embed_file(anim_file)
```

```
<IPython.core.display.HTML object>
```

## 最终输出

Epoch 0:

![](img/fe95169249cfa7d2485028a094921a0b_299_0.png)

Epoch 10:

![](img/fe95169249cfa7d2485028a094921a0b_300_0.png)

Epoch 30:

![](img/fe95169249cfa7d2485028a094921a0b_300_1.png)

Epoch 50:

![](img/fe95169249cfa7d2485028a094921a0b_301_0.png)

注意，在大约 40 个 epoch 后，模型学会了如何生成数字。

# 第 19 章

神经风格迁移

**摘要** 神经风格迁移接收一张内容图像和一张风格图像，将它们混合在一起，使得输出图像看起来像内容图像，但以参考图像的风格进行“绘制”。这可以通过使用先前训练好的网络中存在的特征和定义明确的损失函数来实现。定义了一个风格损失来表示图像在风格上与参考图像的接近程度。定义了内容损失以确保原始图像的重要特征得以保留。

**学习成果：**

- 熟悉神经风格迁移。

- 生成风格和内容表示。

- 执行风格迁移。

- 通过正则化减少高频伪影。

本教程使用深度学习将一张图像以另一张图像的风格进行合成（是否曾希望你能像毕加索或梵高那样绘画？）。这被称为*神经风格迁移*，该技术在《艺术风格的神经算法》（Gatys 等人）中概述。

注意：本教程演示了原始的风格迁移算法。它优化图像内容以适应特定风格。现代方法训练模型直接生成风格化图像（类似于 cycleGAN）。这种方法快得多（最高可达 1000 倍）。

有关风格迁移的简单应用，请查看此[教程](https://www.tensorflow.org/tutorials/generative/style_transfer)，了解如何使用来自 [TensorFlow Hub](https://www.tensorflow.org/hub) 的预训练[任意图像风格化模型](https://tfhub.dev/google/arbitrary-image-stylization/v1/256/2)，或如何使用 [TensorFlow Lite](https://www.tensorflow.org/lite/models/style_transfer/overview) 的风格迁移模型。

神经风格迁移是一种优化技术，用于获取两张图像——一张*内容*图像和一张*风格参考*图像（例如著名画家的艺术作品）——并将它们混合在一起，使得输出图像看起来像内容图像，但以风格参考图像的风格进行“绘制”。

这是通过优化输出图像以匹配内容图像的内容统计信息和风格参考图像的风格统计信息来实现的。这些统计信息是使用卷积网络从图像中提取的。

例如，让我们取一张这只狗的图像和瓦西里·康定斯基的《构成第七号》：

黄拉布拉多犬，来自维基共享资源，作者 Elf。许可 CC BY-SA 3.0

现在，如果康定斯基决定专门用这种风格画这只狗的图片，它会是什么样子？像这样？

## 19.1 设置

### 19.1.1 导入和配置模块

```python
import os
import tensorflow as tf
# 从 tensorflow_hub 加载压缩模型
os.environ['TFHUB_MODEL_LOAD_FORMAT'] = 'COMPRESSED'
```

```python
import IPython.display as display

import matplotlib.pyplot as plt
import matplotlib as mpl
mpl.rcParams['figure.figsize'] = (12,12)
mpl.rcParams['axes.grid'] = False

import numpy as np
import PIL.Image
import time
import functools
```

```python
def tensor_to_image(tensor):
  tensor = tensor*255
  tensor = np.array(tensor, dtype=np.uint8)
  if np.ndim(tensor)>3:
    assert tensor.shape[0] == 1
    tensor = tensor[0]
  return PIL.Image.fromarray(tensor)
```

下载图像并选择一张风格图像和一张内容图像：

```python
content_path = tf.keras.utils.get_file('YellowLabradorLooking_new.jpg', 'https://storage.googleapis.com/download.tensorflow.org/example_images/YellowLabradorLooking_new.jpg')
style_path = tf.keras.utils.get_file('kandinsky5.jpg','https://storage.googleapis.com/download.tensorflow.org/example_images/Vassily_Kandinsky%2C_1913_-_Composition_7.jpg')
```

## 19.2 可视化输入

定义一个函数来加载图像，并将其最大尺寸限制为512像素。


在这一步，我们将定义生成器网络。在我们的设置中，生成器接受两个输入：一个大小为 100 的随机噪声向量和一个大小为 10 的类别输入。然后将这些输入连接并重塑为一个三维向量，然后通过多层 `Conv2DTranspose`、`ReLU` 激活和动量值为 0.8 的 `Batch Normalization`。最后一层使用 `'tanh'` 激活函数，将生成图像的像素值限制在 `[-1, 1]` 范围内，类似于我们的训练数据集。

以下 Python 代码实现了生成器网络：

```python
random_input = tensorflow.keras.layers.Input(shape = 100)
class_input = tensorflow.keras.layers.Input(shape = 10)
x1 = tensorflow.keras.layers.Dense(128)(random_input)
#Class Input
x2 = tensorflow.keras.layers.Dense(32)(class_input)
x = tensorflow.keras.layers.Concatenate()([x1, x2])
x = tensorflow.keras.layers.Dense(5*5*64)(x)
x = tensorflow.keras.layers.Activation('relu')(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
x = tensorflow.keras.layers.Reshape((5, 5, 64))(x)
x = tensorflow.keras.layers.Conv2DTranspose(filters=128, kernel_size=(3,3), strides=2)(x)
x = tensorflow.keras.layers.Activation('relu')(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
x = tensorflow.keras.layers.Conv2DTranspose(filters=128, kernel_size=(3,3), strides=2)(x)
x = tensorflow.keras.layers.Activation('relu')(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
```

`x = tensorflow.keras.layers.Conv2DTranspose(filters=128, kernel_size=(3,3))(x)`

`x = tensorflow.keras.layers.Activation('relu')(x)`

![image](img/scene_break.png)

`x = tensorflow.keras.layers.Conv2DTranspose(filters=1, kernel_size=(4,4))(x)`

`generated_image = tensorflow.keras.layers.Activation('tanh')(x)`

`generator_network = tensorflow.keras.models.Model(inputs=[random_input, class_input], outputs=generated_image)`

`generator_network.summary()`

以下是生成器网络的摘要。它大约有 65 万个可训练参数：

```
Out [4]: Model: "model"
__________________________________________________________________________________________________
Layer (type)                 Output Shape              Param #   Connected to
==================================================================================================
input_1 (InputLayer)         [(None, 100)]             0
__________________________________________________________________________________________________
input_2 (InputLayer)         [(None, 10)]              0
__________________________________________________________________________________________________
dense (Dense)                (None, 128)               12928     input_1[0][0]
__________________________________________________________________________________________________
dense_1 (Dense)              (None, 32)                352       input_2[0][0]
__________________________________________________________________________________________________
concatenate (Concatenate)    (None, 160)               0         dense[0][0]
                                                                  dense_1[0][0]
__________________________________________________________________________________________________
dense_2 (Dense)              (None, 1600)              257600    concatenate[0][0]
__________________________________________________________________________________________________
activation (Activation)      (None, 1600)              0         dense_2[0][0]
__________________________________________________________________________________________________
batch_normalization (BatchNorma (None, 1600)            6400      activation[0][0]
__________________________________________________________________________________________________
reshape (Reshape)            (None, 5, 5, 64)          0         batch_normalization[0][0]
__________________________________________________________________________________________________
conv2d_transpose (Conv2DTranspo (None, 11, 11, 128)    73856     reshape[0][0]
__________________________________________________________________________________________________
activation_1 (Activation)    (None, 11, 11, 128)       0         conv2d_transpose[0][0]
__________________________________________________________________________________________________
batch_normalization_1 (BatchNor (None, 11, 11, 128)    512       activation_1[0][0]
__________________________________________________________________________________________________
conv2d_transpose_1 (Conv2DTrans (None, 23, 23, 128)    147584    batch_normalization_1[0][0]
__________________________________________________________________________________________________
activation_2 (Activation)    (None, 23, 23, 128)       0         conv2d_transpose_1[0][0]
__________________________________________________________________________________________________
batch_normalization_2 (BatchNor (None, 23, 23, 128)    512       activation_2[0][0]
__________________________________________________________________________________________________
conv2d_transpose_2 (Conv2DTrans (None, 25, 25, 128)    147584    batch_normalization_2[0][0]
__________________________________________________________________________________________________
activation_3 (Activation)    (None, 25, 25, 128)       0         conv2d_transpose_2[0][0]
__________________________________________________________________________________________________
conv2d_transpose_3 (Conv2DTrans (None, 28, 28, 1)      2049      activation_3[0][0]
__________________________________________________________________________________________________
activation_4 (Activation)    (None, 28, 28, 1)         0         conv2d_transpose_3[0][0]
==================================================================================================
Total params: 649,377
Trainable params: 645,665
Non-trainable params: 3,712
__________________________________________________________________
```

现在，我们来定义判别器网络。

## 步骤 5：定义判别器模型

在这一步，我们将为实验定义判别器网络。在我们的设置中，判别器网络接受一个大小为 `28 x 28 x 1` 的图像作为输入。输入图像随后通过多层 `Conv2D`、`LeakyReLU` 激活和动量值为 0.8 的 `Batch normalization`。判别器网络有两个输出头：一个有效性输出，用于将图像分类为真实或伪造；另一个用于预测类别。类别输出的最后一层有 10 个神经元（类似于生成器网络的 10 个类别输入），并使用 `softmax` 激活函数为控制向量输出生成多类别概率。

以下 Python 代码实现了判别器网络：

```python
image_input = tensorflow.keras.layers.Input(shape=(28, 28, 1))
x = tensorflow.keras.layers.Conv2D(filters=128, kernel_size=(3,3), strides=2)(image_input)
x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
x = tensorflow.keras.layers.Conv2D(filters=128, kernel_size=(3,3), strides=2)(x)
x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
x = tensorflow.keras.layers.Conv2D(filters=128, kernel_size=(3,3))(x)
x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
x = tensorflow.keras.layers.Conv2D(filters=128, kernel_size=(4,4))(x)
x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
features = tensorflow.keras.layers.Flatten()(x)
d_out1 = tensorflow.keras.layers.Dense(1)(features)
real_vs_fake_output = tensorflow.keras.layers.Activation('sigmoid')(d_out1)
d_out2 = tensorflow.keras.layers.Dense(10)(features)
class_output = tensorflow.keras.layers.Activation('softmax')(d_out2)
discriminator_network = tensorflow.keras.models.Model(inputs=image_input, outputs=[real_vs_fake_output, class_output])
discriminator_network.summary()
```

以下是判别器网络的摘要。它大约有 56 万个可训练参数。

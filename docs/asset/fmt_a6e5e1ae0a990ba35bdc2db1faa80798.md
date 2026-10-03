
`concatenate_2` (`Concatenate`) `(None, 8, 8, 256)` `0` `batch_normalization_8[0][0]`

`batch_normalization_3[0][0]`

`conv2d_transpose_3` (`Conv2DTranspose`) `(None, 16, 16, 128)` `524416` `concatenate_2[0][0]`

`activation_4` (`Activation`) `(None, 16, 16, 128)` `0` `conv2d_transpose_3[0][0]`

`batch_normalization_9` (`BatchNormalization`) `(None, 16, 16, 128)` `512` `activation_4[0][0]`

`concatenate_3` (`Concatenate`) `(None, 16, 16, 256)` `0` `batch_normalization_9[0][0]`

`batch_normalization_2[0][0]`

`conv2d_transpose_4` (`Conv2DTranspose`) `(None, 32, 32, 64)` `262208` `concatenate_3[0][0]`

`activation_5` (`Activation`) `(None, 32, 32, 64)` `0` `conv2d_transpose_4[0][0]`

`batch_normalization_10` (`BatchNormalization`) `(None, 32, 32, 64)` `256` `activation_5[0][0]`

`concatenate_4` (`Concatenate`) `(None, 32, 32, 128)` `0` `batch_normalization_10[0][0]`

`batch_normalization_1[0][0]`

`conv2d_transpose_5` (`Conv2DTranspose`) `(None, 64, 64, 64)` `131136` `concatenate_4[0][0]`

`activation_6` (`Activation`) `(None, 64, 64, 64)` `0` `conv2d_transpose_5[0][0]`

`batch_normalization_11` (`BatchNormalization`) `(None, 64, 64, 64)` `256` `activation_6[0][0]`

`concatenate_5` (`Concatenate`) `(None, 64, 64, 128)` `0` `batch_normalization_11[0][0]`

`batch_normalization[0][0]`

`conv2d_transpose_6` (`Conv2DTranspose`) `(None, 128, 128, 64)` `131136` `concatenate_5[0][0]`

`activation_7` (`Activation`) `(None, 128, 128, 64)` `0` `conv2d_transpose_6[0][0]`

`batch_normalization_12` (`BatchNormalization`) `(None, 128, 128, 64)` `256` `activation_7[0][0]`

`concatenate_6` (`Concatenate`) `(None, 128, 128, 128)` `0` `batch_normalization_12[0][0]`

`leaky_re_lu[0][0]`

`conv2d_transpose_7` (`Conv2DTranspose`) `(None, 256, 256, 3)` `6147` `concatenate_6[0][0]`

`activation_8` (`Activation`) `(None, 256, 256, 3)` `0` `conv2d_transpose_7[0][0]`

总参数量：3,684,099

可训练参数量：3,681,411

不可训练参数量：2,688

![image](img/scene_break.png)

我们的生成器网络已经准备就绪。接下来，让我们为 Pix2Pix GAN 定义判别器网络。

## 步骤 5：定义判别器网络

在本步骤中，我们将为 Pix2Pix GAN 设置定义判别器网络。在我们的设置中，判别器网络接受两张图像作为输入：源域图像和目标域图像。在我们的案例中，第一张图像的尺寸为：`256 x 256 x 1`（因为它是黑白图像），第二张图像的尺寸为：`256 x 256 x 3`（因为这是转换后的彩色版本）。网络的第一层使用拼接层将这两张输入图像组合起来，然后通过多层步长为 `2` 的 `Conv2D`、`LeakyReLU` 激活函数（alpha 值为 `0.2`）以及 `BatchNormalization` 层（第一层除外，动量值为 `0.8`）。我们判别器网络的最终输出是一个大小为 `16 x 16 x 1` 的图像块，因为它遵循 Patch GAN 架构（如本技能前面所讨论的）。

以下 Python 代码片段定义了我们的 Pix2Pix GAN 的判别器网络：

```python
def my_conv_layer(input_layer, filters, bn=True):
    x = tensorflow.keras.layers.Conv2D(filters, kernel_size=(4,4), strides=(2,2), padding='same')(input_layer)
    x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
    if bn:
        x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
    return x

source_image_input = tensorflow.keras.layers.Input(shape=(256, 256, 1))
target_image_input = tensorflow.keras.layers.Input(shape=(256, 256, 3))

combined = tensorflow.keras.layers.Concatenate(axis=-1)([source_image_input, target_image_input])

x = my_conv_layer(combined, 64, bn=False)#64
x = my_conv_layer(x, 64)#128
x = my_conv_layer(x, 128)#256
x = my_conv_layer(x, 256)#512

patch_features = tensorflow.keras.layers.Conv2D(1, kernel_size=(4,4), strides=(1,1), padding='same')(x)

discriminator_network = tensorflow.keras.models.Model(inputs=[source_image_input, target_image_input], outputs=patch_features)

print (discriminator_network.summary())

adam_optimizer = tensorflow.keras.optimizers.Adam(learning_rate=0.0002, beta_1=0.5)
discriminator_network.compile(loss='mse', optimizer=adam_optimizer, metrics=['accuracy'])
```

以下是 Patch GAN 判别器网络的概览。它大约有 73 万个可训练参数：

### 输出

```
Model: "model_2"
__________________________________________________________________________________________________
Layer (type)                    Output Shape         Param #         Connected to
==================================================================================================
input_4 (InputLayer)            [(None, 256, 256, 1)] 0
__________________________________________________________________________________________________
input_5 (InputLayer)            [(None, 256, 256, 3)] 0
__________________________________________________________________________________________________
concatenate_8 (Concatenate)     (None, 256, 256, 4)  0               input_4[0][0]
                                                                      input_5[0][0]
__________________________________________________________________________________________________
conv2d_13 (Conv2D)              (None, 128, 128, 64) 4160            concatenate_8[0][0]
__________________________________________________________________________________________________
leaky_re_lu_11 (LeakyReLU)     (None, 128, 128, 64) 0               conv2d_13[0][0]
__________________________________________________________________________________________________
conv2d_14 (Conv2D)              (None, 64, 64, 64)   65600           leaky_re_lu_11[0][0]
__________________________________________________________________________________________________
leaky_re_lu_12 (LeakyReLU)     (None, 64, 64, 64)   0               conv2d_14[0][0]
__________________________________________________________________________________________________
batch_normalization_16 (BatchNormalization) (None, 64, 64, 64) 256 leaky_re_lu_12[0][0]
__________________________________________________________________________________________________
conv2d_15 (Conv2D)              (None, 32, 32, 128)  131200          batch_normalization_16[0][0]
__________________________________________________________________________________________________
leaky_re_lu_13 (LeakyReLU)     (None, 32, 32, 128)  0               conv2d_15[0][0]
```

## 第 6 步：定义 Pix2Pix GAN

Pix2Pix GAN 模型是先前定义的生成器网络和判别器网络的组合。在此，我们通过将生成器网络的输出与源输入图像一起作为输入传递给判别器网络，来组合这两个模型。在组合设置中，判别器网络的权重保持冻结，因为此组合设置的目标仅是更新生成器网络的权重。然而，梯度首先流经冻结的判别器网络，然后更新生成器权重。

最终的 Pix2Pix GAN 有两个输出：来自 Patch GAN 判别器的有效性输出（真实与虚假），以及生成器网络的输出。生成器网络的输出将用于与真实转换图像计算逐像素损失。对于 Patch GAN 输出，我们可以使用“均方误差”作为损失函数或 L2 损失；对于转换输出，我们将使用“平均绝对误差”或 L1 损失。转换输出具有更高的优先级，因此其损失权重为 100。

以下 Python 代码定义了 Pix2Pix GAN 设置并编译了模型：

```python
discriminator_network.trainable=False

g_output = generator_network(source_image_input)

d_output = discriminator_network([source_image_input, g_output])

pix2pix = tensorflow.keras.models.Model(inputs=source_image_input, outputs=[d_output, g_output])

pix2pix.summary()

# Compiling Model

pix2pix.compile(loss=['mse', 'mae'], optimizer=adam_optimizer, loss_weights=[1, 100])
```

以下是 Pix2Pix GAN 的摘要：

```
Model: "model_3"

__________________________________________________________________________________________________

Layer (type)  Output Shape  Param #  Connected to  

==================================================================================================

input_4 (InputLayer)  [(None, 256, 256, 1) 0  

__________________________________________________________________________________________________

model (Functional)  (None, 256, 256, 3)  3684099  input_4[0][0]  

__________________________________________________________________________________________________

model_2 (Functional)  (None, 16, 16, 1)  731393  input_4[0][0]  

model[0][0]  

==================================================================================================

Total params: 4,415,492

Trainable params: 3,681,411

Non-trainable params: 734,081

__________________________________________________________________________________________________
```

我们的 Pix2Pix GAN 设置现已就绪。现在让我们开始训练部分。

## 第 7 步：定义实用函数

在此步骤中，我们将定义一些实用函数，这些函数将帮助我们获取训练设置的数据。具体来说，我们将定义用于以下目的的实用函数：生成生成器输出、获取由成对输入和输出样本组成的随机批次数据，以及一个函数用于显示生成器模型的结果以及从测试数据集中随机选择图像的真实转换版本。请注意，生成数据集批次的函数还将所有图像的像素值归一化到网络所期望的[-1, 1]范围内。

请参阅以下 Python 代码中的实用函数：

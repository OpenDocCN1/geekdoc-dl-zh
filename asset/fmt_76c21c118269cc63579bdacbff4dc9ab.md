
```python
random_input = tensorflow.keras.layers.Input(shape = 100)
x = tensorflow.keras.layers.Dense(5*5*64)(random_input)
x = tensorflow.keras.layers.Activation('relu')(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
x = tensorflow.keras.layers.Reshape((5, 5, 64))(x)
x = tensorflow.keras.layers.Conv2DTranspose(filters=128, kernel_size=(3,3), strides=2)(x)
x = tensorflow.keras.layers.Activation('relu')(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
x = tensorflow.keras.layers.Conv2DTranspose(filters=128, kernel_size=(3,3), strides=2)(x)
x = tensorflow.keras.layers.Activation('relu')(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
x = tensorflow.keras.layers.Conv2DTranspose(filters=128, kernel_size=(3,3))(x)
x = tensorflow.keras.layers.Activation('relu')(x)
x = tensorflow.keras.layers.Conv2DTranspose(filters=1, kernel_size=(4,4))(x)
generated_image = tensorflow.keras.layers.Activation('tanh')(x)
generator_network = tensorflow.keras.models.Model(inputs=random_input, outputs=generated_image)
generator_network.summary()
```

以下是生成器网络的摘要。它有大约 530k 个可训练参数：

```
Out [4]: Model: "model"
_________________________________________________________________
Layer (type)  Output Shape  Param #
=================================================================
input_1 (InputLayer)  [(None, 100)]  0
_________________________________________________________________
dense (Dense)  (None, 1600)  161600
_________________________________________________________________
activation (Activation)  (None, 1600)  0
_________________________________________________________________
batch_normalization (BatchNo (None, 1600)  6400
_________________________________________________________________
reshape (Reshape)  (None, 5, 5, 64)  0
_________________________________________________________________
conv2d_transpose (Conv2DTran (None, 11, 11, 128)  73856
```

## 步骤 5：定义判别器模型

在本步骤中，我们将为实验定义判别器网络。在我们的设置中，判别器网络接受一个大小为 `28 x 28 x 1` 的图像作为输入。输入图像随后经过多层 `Conv2D`、`LeakyReLU` 激活和动量值为 `0.8` 的 `BatchNormalization` 处理。判别器网络有两个输出层：一个用于将图像分类为真实或伪造，另一个用于预测输出的类别。类别输出层有 `11` 个神经元（`10` 个对应 `10` 个类别，额外一个用于生成的或伪造的图像类别），并使用 `softmax` 激活函数来生成多类别概率。

以下 Python 代码实现了判别器架构：

```python
image_input = tensorflow.keras.layers.Input(shape=(28, 28, 1))
x = tensorflow.keras.layers.Conv2D(filters=128, kernel_size=(3,3), strides=2)(image_input)
x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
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
d_out2 = tensorflow.keras.layers.Dense(11)(features)
class_output = tensorflow.keras.layers.Activation('softmax')(d_out2)
discriminator_network = tensorflow.keras.models.Model(inputs=image_input, outputs=[real_vs_fake_output, class_output])
discriminator_network.summary()
```

以下是判别器网络的摘要。它大约有 `56` 万个可训练参数。

```
Model: "model_1"
__________________________________________________________________________________________________
Layer (type)                    Output Shape         Param #     Connected to
==================================================================================================
input_2 (InputLayer)            [(None, 28, 28, 1)] 0
__________________________________________________________________________________________________
conv2d (Conv2D)                 (None, 13, 13, 128) 1280        input_2[0][0]
__________________________________________________________________________________________________
leaky_re_lu (LeakyReLU)         (None, 13, 13, 128) 0           conv2d[0][0]
__________________________________________________________________________________________________
batch_normalization_3 (BatchNor (None, 13, 13, 128) 512         leaky_re_lu[0][0]
__________________________________________________________________________________________________
conv2d_1 (Conv2D)               (None, 6, 6, 128)   147584      batch_normalization_3[0][0]
__________________________________________________________________________________________________
leaky_re_lu_1 (LeakyReLU)       (None, 6, 6, 128)   0           conv2d_1[0][0]
__________________________________________________________________________________________________
batch_normalization_4 (BatchNor (None, 6, 6, 128)   512         leaky_re_lu_1[0][0]
__________________________________________________________________________________________________
conv2d_2 (Conv2D)               (None, 4, 4, 128)   147584      batch_normalization_4[0][0]
__________________________________________________________________________________________________
leaky_re_lu_2 (LeakyReLU)       (None, 4, 4, 128)   0           conv2d_2[0][0]
__________________________________________________________________________________________________
batch_normalization_5 (BatchNor (None, 4, 4, 128)   512         leaky_re_lu_2[0][0]
__________________________________________________________________________________________________
conv2d_3 (Conv2D)               (None, 1, 1, 128)   262272      batch_normalization_5[0][0]
__________________________________________________________________________________________________
leaky_re_lu_3 (LeakyReLU)       (None, 1, 1, 128)   0           conv2d_3[0][0]
__________________________________________________________________________________________________
batch_normalization_6 (BatchNor (None, 1, 1, 128)   512         leaky_re_lu_3[0][0]
__________________________________________________________________________________________________
flatten (Flatten)               (None, 128)          0           batch_normalization_6[0][0]
__________________________________________________________________________________________________
dense_1 (Dense)                 (None, 1)            129         flatten[0][0]
__________________________________________________________________________________________________
dense_2 (Dense)                 (None, 11)           1419        flatten[0][0]
__________________________________________________________________________________________________
activation_5 (Activation)       (None, 1)            0           dense_1[0][0]
__________________________________________________________________________________________________
activation_6 (Activation)       (None, 11)           0           dense_2[0][0]
==================================================================================================
Total params: 562,316
Trainable params: 561,292
Non-trainable params: 1,024
__________________________________________________________________________________________________
```

由于我们的判别器网络有两个输出，我们需要两个损失函数，每个输出层一个。由于类别输出层执行多类别分类，我们将使用 `'categorical_crossentropy'` 作为损失函数。对于图像有效性输出，我们将使用 `'binary_crossentropy'` 损失。我们将使用学习率为 `0.0001`、`beta_1` 值为 `0.5` 的 `Adam` 优化器来更新判别器网络的权重。

以下 Python 代码片段编译了判别器网络：

```python
adam_optimizer = tensorflow.keras.optimizers.Adam(learning_rate=0.0001, beta_1=0.5)
discriminator_network.compile(loss=['binary_crossentropy', 'categorical_crossentropy'], optimizer=adam_optimizer,
                              metrics=['accuracy'], loss_weights=[0.5, 0.5])
```

## 步骤 6：定义组合模型：SGAN

现在让我们定义组合的 GAN 设置。

在这一步中，我们将通过将生成器网络的输出传递给一个冻结的判别器网络，来定义组合的 SGAN 模型。请注意，在组合模型中，我们只使用判别器网络的一个与图像有效性（真与假）相关的输出。我们将忽略类别输出，因为它们在生成器网络的情况下没有意义。

以下 Python 代码定义了组合的 SGAN 模型：

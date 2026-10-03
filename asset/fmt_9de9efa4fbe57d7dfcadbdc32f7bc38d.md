
`activation_7` (`Activation`) (`None, 64, 64, 256`) `0` `instance_normalization_11[0][0]`

`reflection_padding2d_10` (`Reflec`) (`None, 66, 66, 256`) `0` `activation_7[0][0]`

`conv2d_12` (`Conv2D`) (`None, 64, 64, 256`) `590080` `reflection_padding2d_10[0][0]`

`instance_normalization_12` (`Inst`) (`None, 64, 64, 256`) `512` `conv2d_12[0][0]`

`add_4` (`Add`) (`None, 64, 64, 256`) `0` `instance_normalization_12[0][0]` `add_3[0][0]`

`reflection_padding2d_11` (`Reflec`) (`None, 66, 66, 256`) `0` `add_4[0][0]`

`conv2d_13` (`Conv2D`) (`None, 64, 64, 256`) `590080` `reflection_padding2d_11[0][0]`

`instance_normalization_13` (`Inst`) (`None, 64, 64, 256`) `512` `conv2d_13[0][0]`

`activation_8` (`Activation`) (`None, 64, 64, 256`) `0` `instance_normalization_13[0][0]`

`reflection_padding2d_12` (`Reflec`) (`None, 66, 66, 256`) `0` `activation_8[0][0]`

`conv2d_14` (`Conv2D`) (`None, 64, 64, 256`) `590080` `reflection_padding2d_12[0][0]`

`instance_normalization_14` (`Inst`) (`None, 64, 64, 256`) `512` `conv2d_14[0][0]`

`add_5` (`Add`) (`None, 64, 64, 256`) `0` `instance_normalization_14[0][0]` `add_4[0][0]`

`reflection_padding2d_13` (`Reflec`) (`None, 66, 66, 256`) `0` `add_5[0][0]`

`conv2d_15` (`Conv2D`) (`None, 64, 64, 256`) `590080` `reflection_padding2d_13[0][0]`

`instance_normalization_15` (`Inst`) (`None, 64, 64, 256`) `512` `conv2d_15[0][0]`

`activation_9` (`Activation`) (`None, 64, 64, 256`) `0` `instance_normalization_15[0][0]`

`reflection_padding2d_14` (`Reflec`) (`None, 66, 66, 256`) `0` `activation_9[0][0]`

`conv2d_16` (`Conv2D`) (`None, 64, 64, 256`) `590080` `reflection_padding2d_14[0][0]`

`instance_normalization_16` (`Inst`) (`None, 64, 64, 256`) `512` `conv2d_16[0][0]`

`add_6` (`Add`) (`None, 64, 64, 256`) `0` `instance_normalization_16[0][0]` `add_5[0][0]`

`reflection_padding2d_15` (`Reflec`) (`None, 66, 66, 256`) `0` `add_6[0][0]`

`conv2d_17` (`Conv2D`) (`None, 64, 64, 256`) `590080` `reflection_padding2d_15[0][0]`

`instance_normalization_17` (`Inst`) (`None, 64, 64, 256`) `512` `conv2d_17[0][0]`

`activation_10` (`Activation`) (`None, 64, 64, 256`) `0` `instance_normalization_17[0][0]`

`reflection_padding2d_16` (`Reflec`) (`None, 66, 66, 256`) `0` `activation_10[0][0]`

`conv2d_18` (`Conv2D`) (`None, 64, 64, 256`) `590080` `reflection_padding2d_16[0][0]`

`instance_normalization_18` (`Inst`) (`None, 64, 64, 256`) `512` `conv2d_18[0][0]`

`add_7` (`Add`) (`None, 64, 64, 256`) `0` `instance_normalization_18[0][0]` `add_6[0][0]`

`reflection_padding2d_17` (`Reflec`) (`None, 66, 66, 256`) `0` `add_7[0][0]`

`conv2d_19` (`Conv2D`) (`None, 64, 64, 256`) `590080` `reflection_padding2d_17[0][0]`

`instance_normalization_19` (`Inst`) (`None, 64, 64, 256`) `512` `conv2d_19[0][0]`

`activation_11` (`Activation`) (`None, 64, 64, 256`) `0` `instance_normalization_19[0][0]`

`reflection_padding2d_18` (`Reflec`) (`None, 66, 66, 256`) `0` `activation_11[0][0]`

## 步骤 5：定义判别器网络

在本步骤中，我们将为 Cycle GAN 设置定义判别器网络。在我们的设置中，判别器网络接受一个大小为 `256 x 256 x 3` 的图像作为输入（即转换后的图像）。该输入图像随后通过多层步长为 2 的 `Conv2D`、alpha 值为 0.2 的 `LeakyReLU` 激活函数以及一个 `InstanceNormalization` 层（第一层除外）。我们的判别器网络的最终输出是一个大小为 `32 x 32 x 1` 的图像块，因为它遵循 Patch GAN 架构（正如本技能前面所讨论的）。

在我们的 Cycle GAN 设置中，我们需要两个完全相同的判别器；每个域一个。判别器网络 A 将验证域 A 的转换版本，而判别器网络 B 将验证域 B 的转换版本。由于两个判别器都基于 Patch GAN，我们可以使用 `均方误差 (mse)` 损失函数来编译它们。

以下 Python 代码片段定义了我们 Cycle GAN 设置的判别器并编译了它们：

```python
def my_conv_layer(input_layer, filters, strides, bn=True):
    x = tensorflow.keras.layers.Conv2D(filters, \
                                       kernel_size=(4,4), strides=strides, \
                                       padding='same', kernel_initializer=\
                                       kernel_init)(input_layer)
    x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
    if bn:
        x = tfa.layers.InstanceNormalization()(x)
    return x

def make_discriminator():
    target_image_input = tensorflow.keras.layers.Input(shape=(256, 256, 3))
    x = my_conv_layer(target_image_input, 64, (2,2), bn=False)
    x = my_conv_layer(x, 128, (2,2))
    x = my_conv_layer(x, 256, (2,2))
    x = my_conv_layer(x, 512, (1,1))
    patch_features = tensorflow.keras.layers.Conv2D(1,\
                                                    kernel_size=(4,4), padding='same')(x)
    return target_image_input, patch_features
```

![image](img/scene_break.png)

```python
target_image_input, patch_features = make_discriminator()
discriminator_network_A = tensorflow.keras.models.Model(\
    inputs=target_image_input, outputs=patch_features)

target_image_input, patch_features = make_discriminator()
discriminator_network_B = tensorflow.keras.models.Model(\
    inputs=target_image_input, outputs=patch_features)

print (discriminator_network_A.summary())

adam_optimizer = tensorflow.keras.optimizers.Adam(learning_rate=0.0002, beta_1=0.5)

discriminator_network_A.compile(loss='mse', \
                                optimizer=adam_optimizer, metrics=['accuracy'])
discriminator_network_B.compile(loss='mse', \
                                optimizer=adam_optimizer, metrics=['accuracy'])
```

以下是其中一个判别器网络的摘要：

**输出：**

```
Model: "model_2"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
input_3 (InputLayer)         [(None, 256, 256, 3)]     0         
_________________________________________________________________
conv2d_44 (Conv2D)           (None, 128, 128, 64)      3136      
_________________________________________________________________
leaky_re_lu (LeakyReLU)      (None, 128, 128, 64)      0         
_________________________________________________________________
conv2d_45 (Conv2D)           (None, 64, 64, 128)       131200    
_________________________________________________________________
leaky_re_lu_1 (LeakyReLU)    (None, 64, 64, 128)       0         
_________________________________________________________________
instance_normalization_48 (I (None, 64, 64, 128)       256       
_________________________________________________________________
conv2d_46 (Conv2D)           (None, 32, 32, 256)       524544    
_________________________________________________________________
leaky_re_lu_2 (LeakyReLU)    (None, 32, 32, 256)       0         
_________________________________________________________________
instance_normalization_49 (I (None, 32, 32, 256)       512       
_________________________________________________________________
conv2d_47 (Conv2D)           (None, 32, 32, 512)       2097664   
_________________________________________________________________
leaky_re_lu_3 (LeakyReLU)    (None, 32, 32, 512)       0         
_________________________________________________________________
instance_normalization_50 (I (None, 32, 32, 512)       1024      
_________________________________________________________________
conv2d_48 (Conv2D)           (None, 32, 32, 1)         8193      
=================================================================
Total params: 2,766,529
Trainable params: 2,766,529
Non-trainable params: 0
_________________________________________________________________
None
```

判别器现已准备就绪。接下来，我们来定义最终的 Cycle GAN。

## 步骤 6：定义 Cycle-GAN

在本步骤中，我们将定义最终的组合 Cycle GAN 架构。组合的 Cycle GAN 模型是四个模型的组合：两个生成器网络和两个判别器网络。

生成器网络 `AB` 将图像从域 A 转换到域 B，而判别器 `B` 验证这些转换后的图像。类似地，生成器 `BA` 将图像从域 B 转换到域 A，而判别器 `A` 验证转换后的图像。判别器网络基于 Patch GAN，因此它们基本上验证给定图像是给定域的真实表示还是虚假表示。

在组合模型中：两个判别器网络都保持冻结，因为组合模型的理念是仅使用冻结的判别器作为梯度提供者来更新生成器网络的权重。组合的 Cycle GAN 模型有 6 个输出：两个有效性输出（每个域一个）、两个循环一致性输出（每个域一个）和两个身份输出（每个域一个）。有效性输出来自判别器网络，指示真实与虚假的反馈。

循环一致性输出由两个生成器共同生成。其思想很简单：来自域 A 的一张源图像使用生成器 `AB` 转换为域 B，然后将转换后的域 B 图像传入生成器 `BA`，并将其转换回域 A。现在，根据循环一致性，这张经过双重转换、现在代表域 A 的图像，应该与同样属于域 A 的原始源图像完全相似。以类似的方式，也对域 B 进行循环一致性检查。

身份输出背后的思想也很简单。我们知道生成器 `AB` 将图像从域 A 转换为域 B。但是，如果向其提供一张已经属于域 B 的图像作为输入，它应该输出相同的图像。同样，也可以对生成器 `BA` 验证身份。

对于这六个输出，模型需要 6 个损失函数。它对有效性输出使用 `mse` 损失，对图像比较输出使用 `mae` 损失。有效性损失、循环一致性损失和身份损失的损失权重分别为 1、10 和 5。

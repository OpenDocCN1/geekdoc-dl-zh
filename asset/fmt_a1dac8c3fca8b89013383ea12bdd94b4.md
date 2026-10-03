
```python
x = custom_d_block(x, 128, 1, True)
x = custom_d_block(x, 128, 2, True)
x = custom_d_block(x, 256, 1, True)
x = custom_d_block(x, 256, 2, True)
x = custom_d_block(x, 512, 1, True)
x = custom_d_block(x, 512, 2, True)
x = tensorflow.keras.layers.Dense(1024)(x)
x = tensorflow.keras.layers.LeakyReLU(alpha=0.2)(x)
real_vs_fake_patch = tensorflow.keras.layers.Dense(1, activation='sigmoid')(x)
discriminator_network = tensorflow.keras.models.Model(inputs=high_quality_input, outputs=real_vs_fake_patch)
print(discriminator_network.summary())
adam_optimizer = tensorflow.keras.optimizers.Adam(learning_rate=0.0002, beta_1=0.5)
discriminator_network.compile(loss='mse', optimizer=adam_optimizer, metrics=['accuracy'])
```

以下是判别器网络的摘要。它大约有 500 万个可训练参数：

```
Model: "model_1"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
input_2 (InputLayer)         [(None, 256, 256, 3)]     0         
_________________________________________________________________
conv2d_37 (Conv2D)           (None, 256, 256, 64)      1792      
_________________________________________________________________
leaky_re_lu (LeakyReLU)      (None, 256, 256, 64)      0         
_________________________________________________________________
conv2d_38 (Conv2D)           (None, 128, 128, 64)      36928     
_________________________________________________________________
leaky_re_lu_1 (LeakyReLU)    (None, 128, 128, 64)      0         
_________________________________________________________________
instance_normalization_16 (I (None, 128, 128, 64)      128       
_________________________________________________________________
conv2d_39 (Conv2D)           (None, 128, 128, 128)     73856     
_________________________________________________________________
leaky_re_lu_2 (LeakyReLU)    (None, 128, 128, 128)     0         
_________________________________________________________________
instance_normalization_17 (I (None, 128, 128, 128)     256       
_________________________________________________________________
conv2d_40 (Conv2D)           (None, 64, 64, 128)       147584    
_________________________________________________________________
leaky_re_lu_3 (LeakyReLU)    (None, 64, 64, 128)       0         
_________________________________________________________________
instance_normalization_18 (I (None, 64, 64, 128)       256       
_________________________________________________________________
conv2d_41 (Conv2D)           (None, 64, 64, 256)       295168    
_________________________________________________________________
leaky_re_lu_4 (LeakyReLU)    (None, 64, 64, 256)       0         
_________________________________________________________________
instance_normalization_19 (I (None, 64, 64, 256)       512       
_________________________________________________________________
conv2d_42 (Conv2D)           (None, 32, 32, 256)       590080    
_________________________________________________________________
leaky_re_lu_5 (LeakyReLU)    (None, 32, 32, 256)       0         
_________________________________________________________________
instance_normalization_20 (I (None, 32, 32, 256)       512       
_________________________________________________________________
conv2d_43 (Conv2D)           (None, 32, 32, 512)       1180160   
_________________________________________________________________
leaky_re_lu_6 (LeakyReLU)    (None, 32, 32, 512)       0         
_________________________________________________________________
instance_normalization_21 (I (None, 32, 32, 512)       1024      
_________________________________________________________________
conv2d_44 (Conv2D)           (None, 16, 16, 512)       2359808   
_________________________________________________________________
leaky_re_lu_7 (LeakyReLU)    (None, 16, 16, 512)       0         
_________________________________________________________________
instance_normalization_22 (I (None, 16, 16, 512)       1024      
_________________________________________________________________
dense (Dense)                (None, 16, 16, 1024)      525312    
_________________________________________________________________
leaky_re_lu_8 (LeakyReLU)    (None, 16, 16, 1024)      0         
_________________________________________________________________
dense_1 (Dense)              (None, 16, 16, 1)         1025      
=================================================================
Total params: 5,215,425
Trainable params: 5,215,425
Non-trainable params: 0
_________________________________________________________________
None
```

我们的判别器网络现在已经准备就绪。接下来，让我们下载一个预训练的 VGG 网络权重，用于内容损失计算。

## 步骤 6：加载预训练的 VGG 特征

在这一步中，我们将加载一个预训练的`VGG19`网络。我们只会加载模型的一些中间权重，用于特征计算。这个预训练的 VGG 将帮助我们比较生成的高分辨率图像与真实高分辨率图像的内容。这种比较将确保生成器网络生成的高分辨率图像没有丢失任何有用信息。

以下 Python 代码为特征创建准备了预训练的`VGG19`网络：

```python
image_input = tensorflow.keras.layers.Input(shape=(256, 256, 3))
pre_trained_vgg = tensorflow.keras.applications.vgg19.VGG19(weights='imagenet', input_shape=(256, 256, 3), include_top=False)
pre_trained_vgg_model = tensorflow.keras.models.Model(inputs=pre_trained_vgg.input, outputs=pre_trained_vgg.get_layer('block3_conv4').output)
pre_trained_image_feautures = pre_trained_vgg_model(image_input)
custom_vgg = tensorflow.keras.models.Model(inputs=image_input, outputs=pre_trained_image_feautures)
```

现在，让我们定义组合的 SRGAN 模型。

## 步骤 7：定义 SR-GAN

在这一步中，我们将组合生成器和判别器网络，以获得最终的 SRGAN 架构。组合的 SRGAN 模型有两个输出：一个来自判别器网络的有效性输出，以及生成器网络生成的高分辨率图像的 VGG 特征输出。这个设置将有两个输入：一个是生成器将转换为高分辨率的低分辨率图像，另一个是 VGG 网络将用于比较特征的同一图像的真实高分辨率版本。在这个组合设置中，判别器网络和预训练的 VGG 网络保持冻结，因为这里的想法是只更新生成器网络的权重。

我们可以对有效性输出使用`binary_crossentropy`损失，对内容损失使用`mean_squared_error`损失。如原始论文所建议，损失权重分别设置为 0.001 和 1。

以下 Python 代码定义并编译了最终的 SRGAN 设置：

```python
low_quality_image = tensorflow.keras.layers.Input(shape=(64, 64, 3))
high_quality_input = tensorflow.keras.layers.Input(shape=(256, 256, 3))
fake_high_quality_image = generator_network(low_quality_image)
discriminator_network.trainable=False
custom_vgg.trainable=False
d_output = discriminator_network(fake_high_quality_image)
fake_high_quality_features = custom_vgg(fake_high_quality_image)
sr_gan = tensorflow.keras.models.Model(inputs=[low_quality_image, high_quality_input], outputs=[d_output, fake_high_quality_features])
print(sr_gan.summary())
# Compiling Models
sr_gan.compile(loss=['binary_crossentropy', 'mse'], loss_weights=[0.001, 1], optimizer=adam_optimizer)
```

以下是组合的 SRGAN 模型的摘要：

```
Model: "model_4"
__________________________________________________________________________________________________
Layer (type)                 Output Shape              Param #     Connected to                  
==================================================================================================
input_5 (InputLayer)         [(None, 64, 64, 3)]       0                                           
__________________________________________________________________________________________________
model (Functional)           (None, 256, 256, 3)       2040643     input_5[0][0]                 
__________________________________________________________________________________________________
```

## 步骤 8：定义实用函数

在此步骤中，我们将定义一些实用函数，以辅助网络的训练过程。首先，我们将定义一个函数来生成训练数据批次。每个训练批次将包含同一图像的低分辨率版本和高分辨率版本。我们将利用 OpenCV 库为我们的高分辨率图像创建低分辨率版本（`64 x 64 x 3`）。此外，我们将所有训练图像的像素值归一化到 `[-1, 1]` 的范围内。除此之外，我们还将定义一个实用函数，用于绘制生成器网络的结果，并与低分辨率输入图像和实际高分辨率图像进行对比。

以下 Python 代码定义了我们设置的实用函数：

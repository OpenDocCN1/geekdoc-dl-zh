
```py
X_input = Input(shape=(512,512,3))

# Stage 1
X = Conv2D(64, (3, 3), name='conv1', padding="same", kernel_initializer=glorot_uniform(seed=0))(X_input)
X = BatchNormalization(axis=3, name='bn_conv1')(X)
X = Activation('relu')(X)
X = MaxPooling2D((2, 2), strides=(2, 2))(X)
print(X.shape)

# First Convolutional Block

c1 = convolutional_block(kernel=3,  filters=[4,4,8], stride=2)(X)
print("C1 Shape = ", c1.shape)

I11 = identity_block()(c1)
print("I11 Shape = ", I11.shape)

# Second Convolutional Block

c2 = convolutional_block(kernel=3,  filters=[8,8,16], stride=2)(I11)
print("C2 Shape = ", c2.shape)

I21 = identity_block(kernel=3,  filters=[8,8,16])(c2)
print("I21 Shape = ", I21.shape)

I22 = identity_block(kernel=3,  filters=[8,8,16])(I21)
print("I22 Shape = ", I22.shape)

# Third Convolutional Block

c3 = convolutional_block(kernel=3,  filters=[16,16,32], stride=1)(I22)
print("C3 Shape = ", c3.shape)

I31 = identity_block(kernel=3,  filters=[16,16,32])(c3)
print("I31 Shape = ", I31.shape)

I32 = identity_block(kernel=3,  filters=[16,16,32])(I31)
print("I32 Shape = ", I32.shape)

I33 = identity_block(kernel=3,  filters=[16,16,32])(I32)
print("I33 Shape = ", I33.shape)

# Fourth Convolutional Block

c4 = convolutional_block(kernel=3,  filters=[32,32,64], stride=1)(I33)
print("C3 Shape = ", c4.shape)

I41 = identity_block(kernel=3,  filters=[32,32,64])(c4)
print("I41 Shape = ", I41.shape)

I42 = identity_block(kernel=3,  filters=[32,32,64])(I41)
print("I42 Shape = ", I42.shape)

I43 = identity_block(kernel=3,  filters=[32,32,64])(I42)
print("I43 Shape = ", I43.shape)

I44 = identity_block(kernel=3,  filters=[32,32,64])(I42)
print("I44 Shape = ", I44.shape)

# Global Flow

input_dim = I44.shape[1]
output_dim = I44.shape[2]
channels = I44.shape[-1]

GF1 = global_flow(input_dim, output_dim, channels)(I44)
print("Global Flow Shape = ", GF1.shape)

# Context Flow 1 

Y = [I44, GF1]
CF1 = context_flow()(Y)
print("CF1 shape = ", CF1.shape)

# Context Flow 2

Z = [I44, CF1]
CF2 = context_flow()(Y)
print("CF2 shape = ", CF2.shape)

# Context Flow 3

W = [I44, CF1]
CF3 = context_flow()(W)
print("CF3 shape = ", CF3.shape)

# FSM Module 

out = Add()([GF1, CF1, CF2, CF3])
print("Sum of Everything = ", out.shape)
fsm1 = fsm()(out)
print("Shape of FSM = ", fsm1.shape)

# AGCN Module

agcn1 = agcn()(c1)
print("Shape of AGCN = ", agcn1.shape)

# Concatinating FSM and AGCN

concat = Concatenate()([fsm1, agcn1])
print("Concatinated Shape = ", concat.shape)

# Final Convolutional Block

final_conv = Conv2D(filters=21, kernel_size=(1,1), strides=(1,1), padding="same")(concat)
print("Final Convolution Shape = ", final_conv.shape)

# Upsample

up_samp = UpSampling2D((4,4), interpolation="bilinear")(final_conv)
print("Final Shape = ", up_samp.shape)

# Activation

output = Activation("softmax")(up_samp)
print("Final Shape = ", output.shape)
```

### 输出:

```py
(None, 256, 256, 64)
C1 Shape =  (None, 128, 128, 8)
I11 Shape =  (None, 128, 128, 8)
C2 Shape =  (None, 64, 64, 16)
I21 Shape =  (None, 64, 64, 16)
I22 Shape =  (None, 64, 64, 16)
C3 Shape =  (None, 64, 64, 32)
I31 Shape =  (None, 64, 64, 32)
I32 Shape =  (None, 64, 64, 32)
I33 Shape =  (None, 64, 64, 32)
C3 Shape =  (None, 64, 64, 64)
I41 Shape =  (None, 64, 64, 64)
I42 Shape =  (None, 64, 64, 64)
I43 Shape =  (None, 64, 64, 64)
I44 Shape =  (None, 64, 64, 64)
Global Flow Shape =  (None, 64, 64, 64)
CF1 shape =  (None, 64, 64, 64)
CF2 shape =  (None, 64, 64, 64)
CF3 shape =  (None, 64, 64, 64)
Sum of Everything =  (None, 64, 64, 64)
Shape of FSM =  (None, 128, 128, 32)
Shape of AGCN =  (None, 128, 128, 32)
Concatinated Shape =  (None, 128, 128, 64)
Final Convolution Shape =  (None, 128, 128, 21)
Final Shape =  (None, 512, 512, 21)
Final Shape =  (None, 512, 512, 21) 
```

本文还附有 CANet 模型图。如果您有任何困惑，请随时查看。

---

### 完成构建:

现在，我们已经通过从零开始定义每个元素，在我们自己的定制方法的帮助下，从零开始成功地构建了 CANet 模型的完整架构，我们可以自由地在任何类型的数据集上保存、加载和利用这个保存的模型。您需要找出适当的方法来相应地加载数据。这方面的一个例子可以参考上一篇关于 U-Net 的文章。我们在 Keras 深度学习框架中的 `Sequence` 类的帮助下解决了一个示例项目。我们也可以使用数据生成器来加载数据。下面是一个关于如何利用构建的 CANet 架构的示例代码。您将加载模型，调用计算所需的分数，定义优化器，编译，最后，在特定任务上训练(适应)模型。

```py
model = Model(inputs = X_input, outputs = output)

import segmentation_models as sm
from segmentation_models.metrics import iou_score

optim = tf.keras.optimizers.Adam(0.0001)

focal_loss = sm.losses.cce_dice_loss

model.compile(optim, focal_loss, metrics=[iou_score])

history = model.fit(train_dataloader, 
                    validation_data=test_dataloader,
                    epochs=5,
                    callbacks=callbacks1)
```

在我的项目对数据集进行计算后，我能够获得以下 IoU 分数。模型的 IoU 和模型损耗的图形表示如下所示。重复一下，这张图来自我在道路分段数据集上解决的一个示例项目。您可以选择自己在不同类型的数据集上进行实验。

![](img/8553656a6f6c1a2bf6f59ead037fa8e7.png)

Screenshot By Author

下面显示的图像是相应输入图像的最终图像分割输出之一。正如我们可以注意到的，它在分割过程中做得相当不错。

![](img/aa589799da1748a905b4aaf19573e9b5.png)

Screenshot By Author

如果您对使用 CANet 构建令人惊叹的独特图像分割项目感兴趣，有大量选项可供您实施。举个例子，你可以通过下面的 [GitHub](https://github.com/monk-boop/CANet-on-Indian-Driving-Dataset/blob/master/CANet.ipynb) 链接查看一个类似的项目。有乐趣探索和构建独特的项目，你自己与这个建筑的建设！

---

## 结论:

![Hopeful Horizons](img/6f44d41dff508a5e01773ac574baeed2.png)

Photo by [Dawid Zawiła](https://unsplash.com/@davealmine?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit) / [Unsplash](https://unsplash.com/?utm_source=ghost&utm_medium=referral&utm_campaign=api-credit)

计算机视觉和深度学习现在正处于最高峰。随着这些领域的巨大进步，它们卓越的应用和能力几乎可以完成任何一度被认为机器不可能完成的任务，这是值得称赞的。一个与其他任务相比具有同等重要意义的任务是图像分割问题。虽然 2015 年设计和推出的 U-Net 架构能够实现高质量的结果并赢得众多奖项，但自那以来，我们已经取得了进一步的进步。对这个模型进行了许多再创造、修改和创新。我们在本文中讨论和理解的这种方法就是链式上下文聚合网络(CANet)模型的架构。

在本文中，我们了解了 CANet 的概念以及设计过程中的众多元素。我们总是简要研究 CANet 模型中的一些重要主题，并简要了解损失函数的各个方面，即骰子损失和 IoU 分数。在这些部分之后，我们继续构建 CANet 架构的整体复杂架构。我们探索了构成这个模型的各种实体。这些包括具有卷积网络的输入层、卷积块、身份块、全局流和上下文流、特征选择块和自适应全局卷积网络(AGCN)。最后，我们验证了整个架构的所有适当形状。然后，我们查看了一个示例项目输出，它显示了 CANet 模型在图像分割任务中可以产生的出色结果。

在这个架构和上一篇文章中讨论的 U-Net 模型的帮助下，您可以完成很多任务。强烈建议您尝试使用这两种体系结构的大量项目，看看它们的性能。在接下来的文章中，我们将讨论图像标题和 DCGANs 的主题。在那之前，继续编码，玩得开心！

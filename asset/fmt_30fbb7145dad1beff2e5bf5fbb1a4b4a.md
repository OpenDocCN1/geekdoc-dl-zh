
图 9.3 显示了数据集中的一些样本图像。第一行显示低分辨率版本，而第二行显示相同样本的高分辨率版本。

```python
import cv2
files = np.random.choice(train, size=4)
print ("Low quality Samples")
for k in range(1):
    plt.figure(figsize=(15, 15))
    for j, file in enumerate(files):
        img = cv2.imread(file)
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        img = cv2.resize(img, (64, 64))
        plt.subplot(440 + 1 + j)
        plt.imshow(img)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
print ("-"*100)
print ("Real High quality version")
for k in range(1):
    plt.figure(figsize=(15, 15))
    for j, file in enumerate(files):
        img = cv2.imread(file)
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        img = cv2.resize(img, (256, 256))
        plt.subplot(440 + 1 + j)
        plt.imshow(img)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
```

输出：

![A collage of people Description automatically generated with low confidence](img/image145.png)

图 9.3：用于 SRGAN 的人脸数据集中的几个样本。

现在定义模型架构。

## 步骤 4：定义生成器网络

在此步骤中，我们将为 SRGAN 设置定义生成器网络架构。如 SRGAN 论文所建议，我们将为生成器网络设计一个类似 ResNet 的架构，并带有跳跃连接。

### SRGAN 生成器网络

在我们的设置中，生成器网络接受一个大小为 `64 x 64 x 3` 的图像作为输入（低分辨率图像），并将其通过多层步长卷积（用于下采样）、动量为 `0.8` 的批归一化、ReLU 激活、实例归一化，最后通过一个加法层创建跳跃连接（参见以下 Python 代码）。最终层将特征向量转换为大小为 `256 x 256 x 3` 的输出图像（高分辨率图像），并使用 `tanh` 激活层将转换后图像的像素值限制在 `[-1, 1]` 范围内。

以下 Python 代码定义了我们 SRGAN 设置的生成器网络：

```python
import tensorflow_addons as tfa

def custom_resnet_block(input_layer, filters, \
upsample=False, resnet=True):
    x = input_layer
    if resnet==True:
        x = tensorflow.keras.layers.Conv2D(filters, \
        kernel_size=3, strides=1, padding='same')(x)
        x = tensorflow.keras.layers.Activation('relu')(x)
        x = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(x)
        x = tensorflow.keras.layers.Conv2D(filters,\
        kernel_size=3, strides=1, padding='same')(x)
        x = tfa.layers.InstanceNormalization()(x)
        # Skip Connection
        x = tensorflow.keras.layers.Add()([x, input_layer])
    if upsample==True:
        x = tensorflow.keras.layers.UpSampling2D(size=2)(x)
        x = tensorflow.keras.layers.Conv2D(filters, \
        kernel_size=3, strides=1, padding='same')(x)
        x = tensorflow.keras.layers.Activation('relu')(x)
    return x

low_quality_image = tensorflow.keras.layers.Input(shape=(64, 64, 3))
first = tensorflow.keras.layers.Conv2D(64, kernel_size=9,\
strides=1, padding='same')(low_quality_image)
first = tensorflow.keras.layers.Activation('relu')(first)
x = custom_resnet_block(first, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
x = custom_resnet_block(x, 64, False)
y = tensorflow.keras.layers.Conv2D(64, \
kernel_size=3, strides=1, padding='same')(x)
y = tensorflow.keras.layers.BatchNormalization(momentum=0.8)(y)
y = tensorflow.keras.layers.Add()([y, first])
z = custom_resnet_block(y, 256, True, False)
z = custom_resnet_block(z, 256, True, False)
z = tensorflow.keras.layers.Conv2D(3, kernel_size=9,\
strides=1, padding='same')(z)
high_quality_image = tensorflow.keras.layers.Activation('tanh')(z)
generator_network = tensorflow.keras.models.Model(\
inputs=low_quality_image, outputs=high_quality_image)
print (generator_network.summary())
```

以下是生成器网络的摘要。它大约有 200 万个可训练参数。

输出：

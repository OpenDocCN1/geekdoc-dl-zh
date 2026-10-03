
“6”和“0”在显著特征上比“6”和“1”要“接近”得多——它们都有一个循环，可以相对容易地从一个连续转换到另一个 [4](https://www.assemblyai.com/blog/variational-autoencoders-for-dummies/#footnotes) 。因此，我们的解码图像**可以合理地解释为 6 或 0**。事实上，如果您仔细观察，您会发现 6 和 0 共享的曲线在解码图像中很强(红色轮廓)，而 0 独有的曲线(蓝色轮廓)和 6 独有的曲线(绿色轮廓)较弱。

![](img/e8118f2a66edb4f8a7950f4b2824a912.png)

鉴于 6 和 0 有许多共同的显著特征，**损失仍然相对较小，**即使该图像可以合理地解释为 6 或 0。

因此，潜在空间的这个一般区域将开始代表六和零，因为它们具有相似的特征。在代表“纯”6 和“纯”0 的潜在空间点之间(即明显是 6 的形状，不能被解释为 0，反之亦然)，变分自动编码器将学习将中间点映射到图像，这些图像可以*合理地*被解释为“6”或“0”。中间点的解码产生从一个形状到另一个形状的连续变换的快照。

我们最终将得到一个局部补丁，如下图所示，其中这些变换是可以直接观察到的:

![](img/25387ba53ccc7d94f5c80249ad58020a.png)

### 表征其余的潜在空间

在整个潜在空间的训练期间，将对每个图像重复上述过程。看起来不像 6 或 0 的图像会被推开，但**会以同样的方式与相似的图像**聚集在一起。下面我们看到一个代表 9 和 7 的补丁，一个代表 8 和 1 的补丁。

![](img/424b321f3a160319fa6a6895181d0a52.png)

当我们在整个数据集上继续这个过程时，我们将观察*全球*组织。我们在上面看到了在*局部*面片上的良好行为是如何出现的，但是这些局部面片必须以在每一点都“工作”的方式修补在一起，这意味着特征区域之间的**连续过渡。因此，我们得到了潜在空间中任意两点之间的路径，沿着该路径在它们的特征之间具有连续的过渡。**

下面你可以看到一个连接 8 和 6 的路径的例子。路径上的许多点创建了令人信服的数据，包括看起来像五、三和二的图像:

![](img/c8b0a433937659021673ebeb1dca73ff.png)

我们想再一次强调，我们的潜在空间被描述为一个*特色*景观，**而不是**作为一个*数字*景观。解码器甚至不知道“数字”是什么，因为 MNIST 数据集中的标签信息从未出现在训练过程中，但解码器仍然可以*创建令人信服的数字图像。因此，我们可以得到如下图，其中每个显著特征与一个特定的轨迹相关联:**

![](img/2d11482065168a9f00f808fccd4c5c7a.png)

这些位点中的一些已经在图像中突出显示。让我们描述一下与每个位点相关的显著特征:

* 红色=纯连通回路
* 蓝色=用线连接的回路
* 绿色=多个开环
* 紫色=角形
* 橙色=纯垂直线
* 黄色=倾斜线，部分打开

记住，上面的网格是我们二维潜空间的一个**直接解码**。在我们的训练数据集中，没有一个网格中的数字图像是直接可见的——它们只是 VAE 学习的数据集中显著特征的代表。

## 用 Keras 构建变分自动编码器

现在我们从概念上理解了变分自动编码器的工作原理，让我们动手用 Keras 构建一个变分自动编码器吧！我们将使用 [**时尚 MNIST 数据集**](https://github.com/zalandoresearch/fashion-mnist) ，而不是使用数字，它有不同服装项目的 28 乘 28 灰度图像。

### 设置

首先，一些进口让我们开始。

```
import tensorflow as tf
import tensorflow_probability as tfp
import numpy as np
import matplotlib.pyplot as plt
```

让我们使用 TensorFlow 内置的`fashion_mnist`数据集导入数据。我们展示了一个示例图像，在本例中是一只靴子，以了解图像的样子。

```
(train_images, _), (test_images, _) = tf.keras.datasets.fashion_mnist.load_data()
plt.imshow(train_images[0, ::], cmap='gray_r')
plt.show()
```

![](img/ac5f685fe5857170f62f66fa7adf2b9c.png)

我们用伯努利分布对每个像素建模。回想一下，伯努利分布等价于 n=1 的二项式分布，并且它模拟了具有二元结果的实验的单一实现。在这种情况下，随机变量𝝌的值对应于像素是“开”还是“关”。也就是说，𝝌=0 表示全白像素(像素强度= 255)，1 表示全黑像素(像素强度=0)。请注意，上面的颜色映射是颠倒的，所以如果像素值看起来颠倒了，请不要混淆。

我们**将我们的像素值**缩放到范围【0，1】内，然后**用** **0.5** 的**阈值将它们二值化**，之后我们显示上面二值化后的示例图像。

最后，我们初始化一些相关变量，并从数据中创建数据集对象。dataset 对象将数据打乱，并将其分段成批

```
def preprocess_images(images):
    images = images.reshape(images.shape[0], 28, 28, 1) / 255.
    return np.where(images > .5, 1.0, 0.0).astype('float32')

train_images = preprocess_images(train_images)
test_images = preprocess_images(test_images)
plt.axis('off')
plt.tight_layout()

train_size = train_images.shape[0]
batch_size = 32
test_size = test_images.shape[0]

train_dataset = (tf.data.Dataset.from_tensor_slices(train_images)
                 .shuffle(train_size).batch(batch_size))
test_dataset = (tf.data.Dataset.from_tensor_slices(test_images)
                .shuffle(test_size).batch(batch_size))
```

![](img/ba75485f0842fe84e9e44bad4fb737d2.png)

### 定义可变自动编码器

#### 编码器网络

现在我们可以继续定义 Keras 变分自动编码器模型本身。首先，我们定义编码网络，它是一个简单的具有 ReLU 激活的卷积层序列。注意，最终卷积**没有**激活。具有卷积层的 VAEs 有时被称为“CVAEs”——卷积变分自动编码器。

我们网络的最后一层是一个密集层，它的编码是我们潜在空间的两倍。记住，我们是映射到**参数**来定义我们潜在空间的分布，而不是*到*潜在空间本身。对于这些分布，我们使用具有对角对数协方差矩阵的高斯分布。因此，我们的编码器的输出必须产生用于这种分布的参数，即具有相同潜在空间维度的**均值向量**，以及具有相同潜在空间维度的**对数** **方差向量**(其表示对数协方差矩阵的对角线)。

```
class CVAE(tf.keras.Model):
    def __init__(self, latent_dim):
        super(CVAE, self).__init__()
        self.latent_dim = latent_dim
        self.encoder = tf.keras.Sequential([
            tf.keras.layers.InputLayer(input_shape=(28, 28, 1)),
            tf.keras.layers.Conv2D(filters=32, kernel_size=3, strides=(2, 2), activation='relu'),
            tf.keras.layers.Conv2D(filters=64, kernel_size=3, strides=(2, 2), activation='relu'),
            tf.keras.layers.Flatten(),
            tf.keras.layers.Dense(latent_dim * 2)
        ])
```

#### 解码器网络

接下来是定义我们的解码器网络。与用于分类网络的完全连接到 softmax 序列不同，我们的解码器网络有效地反映了编码器网络。自动编码器具有令人愉快的对称性——编码器学习映射到潜在空间的函数 *f* ;解码器学习从潜在空间映射回原始空间的反函数 *f-1* 。`Conv2DTranspose`层提供可学习的上采样来反转卷积层。

```
self.decoder = tf.keras.Sequential([
    tf.keras.layers.InputLayer(input_shape=(latent_dim,)),
    tf.keras.layers.Dense(units=7*7*32, activation=tf.nn.relu),
    tf.keras.layers.Reshape(target_shape=(7, 7, 32)),
    tf.keras.layers.Conv2DTranspose(filters=64, kernel_size=3, strides=2, padding='same', activation='relu'),
    tf.keras.layers.Conv2DTranspose(filters=32, kernel_size=3, strides=2, padding='same', activation='relu'),
    tf.keras.layers.Conv2DTranspose(filters=1, kernel_size=3, strides=1, padding='same')
])
```

#### 正向传递函数

变分自动编码器的训练不像自动编码器那样简单，在变分自动编码器中，我们通过网络传递输入，获得重建损失，并通过网络反向传播损失。变化的自动编码器需要更复杂的训练过程。这从向前传球开始，我们现在来定义一下。

##### 编码功能

要对图像进行编码，我们只需将图像通过编码器，但要注意我们会将输出分成两部分。回想一下上面的内容，我们正在将输入编码到一个向量中，该向量的维度是潜在空间维度的两倍，因为我们正在映射到定义了如何从潜在空间中采样进行解码的 T2 参数。

在操作上，这些参数向量的定义发生在这里——我们**将我们的输出分成两个向量**，每个向量具有相同的潜在空间维度。第一个向量表示我们的多元高斯在潜在空间中的平均值，第二个向量表示同一高斯的对角对数协方差矩阵的方差。

```
def encode(self, x):
    mean, logvar = tf.split(self.encoder(x), num_or_size_splits=2, axis=1)
    return mean, logvar
```

##### 重新参数化函数

回想一下，我们不是直接对编码输入*进行解码*，而是使用编码来定义*我们如何从潜在空间中采样*。相反，我们解码潜在空间中的一个点，该点是根据由我们的编码网络输出的参数定义的分布随机采样的。人们可能想简单地使用`tf.random.normal()`来采样这样一个点；但是请记住，我们正在训练我们的模型，这意味着我们需要执行反向投影。这是有问题的，因为 *backprop 不能流过随机进程*，所以我们必须实现所谓的**重新参数化技巧**:

我们定义了另一个随机变量，它在我们的均值和对数方差向量中是**确定的。它将这两个向量作为参数，但它通过对数方差向量与一个向量的 Hadamard 乘积来保持随机性，该向量的分量是从标准正态分布中独立采样的。这个技巧允许我们在采样中保持随机性，同时*仍然允许反向脉冲流过我们的网络*，这样我们就可以训练我们的网络。Backprop 不能流过产生 Hadamard 乘积中使用的随机向量的过程，但这无关紧要，因为我们不需要训练这个过程。**

```
def reparameterize(self, mean, logvar):
    eps = tf.random.normal(shape=mean.shape)
    return eps * tf.exp(logvar * .5) + mean
```

##### 解码功能

给定一个潜在空间点，**解码就像通过解码器网络**传递该点一样简单。我们允许选择直接输出逻辑或其 sigmoid。默认情况下，出于数值稳定性的考虑，我们*而不是*使用 sigmoid，这将在后面强调。

```
def decode(self, z, apply_sigmoid=False):
    logits = self.decoder(z)
    if apply_sigmoid:
        probs = tf.sigmoid(logits)
        return probs
    return logits
```

##### 抽样函数

给定分布的重新参数化采样，采样函数只对输入进行解码。如果没有提供这样的输入，它将在从标准正态分布中采样的潜在空间中随机输入 100 个点。

用`@tf.function`修饰该函数是为了将函数转换成图形以便更快地执行。

```
@tf.function
def sample(self, z=None):
    if z is None:
        z = tf.random.normal(shape=(100, self.latent_dim))
    return self.decode(z, apply_sigmoid=True)
```

### 损失计算

我们已经定义了我们的变分自动编码器及其前向传递。为了让网络学习，我们现在必须定义它的损失函数。当训练变分自动编码器时，规范目标是**最大化证据下限**，这是观察给定数据的一组潜在变量的概率的下限。也就是说，它是逼近后验分布的优化标准。

![](img/6c735e5bd6bd590021ee899bf4450aca.png)

Equation from [Source](https://www.tensorflow.org/tutorials/generative/cvae)

实际上，只计算了 ELBO 的单样本蒙特卡罗估计:

![](img/89733d6922d8a9c50fc0207789fef378.png)

Equation from [Source](https://www.tensorflow.org/tutorials/generative/cvae)

我们首先定义一个辅助函数，即标准对数正态分布的概率分布函数，它将用于最终的损失计算。

```
def log_normal_pdf(sample, mean, logvar, raxis=1):
    log2pi = tf.math.log(2. * np.pi)
    return tf.reduce_sum(
        -.5 * ((sample - mean) ** 2. * tf.exp(-logvar) + logvar + log2pi),
        axis=raxis)
```

现在我们定义我们的损失函数，它包含以下步骤:

1. **通过编码计算图像的分布参数**
2. 通过使用重新参数化技巧，使用这些参数从潜在空间以反向传播兼容的方式进行采样
3. **计算输入图像和解码图像之间的** **二值交叉熵**
4. 计算**条件分布**、**先验潜在分布**(建模为单位高斯)和**近似后验分布**的值。
5. **算出了**T2【埃尔博】的
6. **否定 ELBO** 并返回

你可能想知道我们为什么退回 ELBO 的*负数*。我们这样做是因为我们试图*最大化*ELBO，但是梯度下降通过*最小化*损失函数来工作。因此，我们不试图将梯度*实现为*分，而是简单地翻转符号并正常进行，注意稍后要校正符号翻转。

最后，我们注意到`tf.nn.sigmoid_cross_entropy_with_logits()`用于数值稳定性，这就是为什么我们计算逻辑并且在解码时不通过 sigmoid 传递它们

```
def compute_loss(model, x):
    mean, logvar = model.encode(x)
    z = model.reparameterize(mean, logvar)
    x_logit = model.decode(z)
    cross_ent = tf.nn.sigmoid_cross_entropy_with_logits(logits=x_logit, labels=x)
    logpx_z = -tf.reduce_sum(cross_ent, axis=[1, 2, 3])
    logpz = log_normal_pdf(z, 0., 0.)
    logqz_x = log_normal_pdf(z, mean, logvar)
    return -tf.reduce_mean(logpx_z + logpz - logqz_x)
```

### 训练步骤

最后，我们以通常的方式定义我们的训练步骤。我们在`GradientTape`上计算损失，反推计算梯度，然后在给定梯度的情况下使用优化器执行一个步骤。同样，我们将这个方法装饰成一个用于加速的`tf.function`。

```
@tf.function
def train_step(model, x, optimizer):
    """执行一个训练步，返回损失。
    该函数计算损失和梯度，并使用后者来
    更新模型的参数。
    """
    with tf.GradientTape() as tape:
        loss = compute_loss(model, x)
    gradients = tape.gradient(loss, model.trainable_variables)
    optimizer.apply_gradients(zip(gradients, model.trainable_variables))
```

### 培养

#### 设置

我们已经完成了对 Keras variable auto encoder 及其方法的定义，所以我们可以继续训练了。我们选择我们的潜在空间的维度为 2，这样我们就可以像上面那样可视化潜在空间。我们将 epochs 的数量设置为 10，并实例化我们的模型。

```
latent_dim = 2
epochs = 10
model = CVAE(latent_dim)
```

#### 绘图功能

下面的绘图功能允许我们跟踪学习过程中潜在空间的特征。函数**获取潜在空间中的点网格，并将它们通过解码器，以生成生成图像**的景观。通过这种方式，我们可以观察潜在空间中的不同区域如何演变以表示特征，以及这些特征区域如何分布在整个空间中，它们之间有连续的过渡。

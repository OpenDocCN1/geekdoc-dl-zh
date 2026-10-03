
## 模型结构

以下是判别器网络的模型摘要：

```
Out [5]: Model: "model_1"
__________________________________________________________________________________________________
Layer (type)                 Output Shape              Param #   Connected to
==================================================================================================
input_3 (InputLayer)         [(None, 28, 28, 1)]       0
__________________________________________________________________________________________________
conv2d (Conv2D)              (None, 13, 13, 128)       1280      input_3[0][0]
__________________________________________________________________________________________________
leaky_re_lu (LeakyReLU)      (None, 13, 13, 128)       0         conv2d[0][0]
__________________________________________________________________________________________________
conv2d_1 (Conv2D)            (None, 6, 6, 128)         147584    leaky_re_lu[0][0]
__________________________________________________________________________________________________
leaky_re_lu_1 (LeakyReLU)    (None, 6, 6, 128)         0         conv2d_1[0][0]
__________________________________________________________________________________________________
batch_normalization_3 (BatchNor (None, 6, 6, 128)      512       leaky_re_lu_1[0][0]
__________________________________________________________________________________________________
conv2d_2 (Conv2D)            (None, 4, 4, 128)         147584    batch_normalization_3[0][0]
__________________________________________________________________________________________________
leaky_re_lu_2 (LeakyReLU)    (None, 4, 4, 128)         0         conv2d_2[0][0]
__________________________________________________________________________________________________
```

`batch_normalization_4` (`BatchNor`) (None, 4, 4, 128) 512 `leaky_re_lu_2[0][0]`

__________________________________________________________________________________________________

`conv2d_3` (`Conv2D`) (None, 1, 1, 128) 262272 `batch_normalization_4[0][0]`

__________________________________________________________________________________________________

`leaky_re_lu_3` (`LeakyReLU`) (None, 1, 1, 128) 0 `conv2d_3[0][0]`

__________________________________________________________________________________________________

`batch_normalization_5` (`BatchNor`) (None, 1, 1, 128) 512 `leaky_re_lu_3[0][0]`

__________________________________________________________________________________________________

`flatten` (`Flatten`) (None, 128) 0 `batch_normalization_5[0][0]`

__________________________________________________________________________________________________

`dense_3` (`Dense`) (None, 1) 129 `flatten[0][0]`

__________________________________________________________________________________________________

`dense_4` (`Dense`) (None, 10) 1290 `flatten[0][0]`

__________________________________________________________________________________________________

`activation_5` (`Activation`) (None, 1) 0 `dense_3[0][0]`

__________________________________________________________________________________________________

`activation_6` (`Activation`) (None, 10) 0 `dense_4[0][0]`

==================================================================================================

总参数量：561,675

可训练参数量：560,907

不可训练参数量：768

__________________________________________________________________________________________________

None

由于判别器网络有两个输出头，我们需要两个损失函数来编译这个模型。对于图像有效性输出（真/假），我们将使用`binary_crossentropy`损失，因为它是一个二分类问题。对于类别输出，我们将使用`categorical_crossentropy`损失，因为它是一个多分类问题。每个损失函数的权重均为 0.5。

以下 Python 代码编译了判别器网络：

```python
adam_optimizer = tensorflow.keras.optimizers.Adam(learning_rate=0.0001, beta_1=0.5)

discriminator_network.compile(loss=['binary_crossentropy', 'categorical_crossentropy'], optimizer=adam_optimizer, metrics=['accuracy'], loss_weights=[0.5, 0.5])
```

现在让我们定义组合模型。

## 第 6 步：定义组合模型：ACGAN

组合的 ACGAN 模型接受两个输入：一个随机噪声向量和一个类别输入向量。这些输入首先被传入生成器网络。生成器网络的输出随后被传入判别器网络。判别器网络的输出也是组合 ACGAN 模型的输出。在这个组合模型设置中，判别器网络的权重被冻结。

以下 Python 代码定义了组合的 ACGAN 模型：

```python
discriminator_network.trainable=False

g_output = generator_network([random_input, class_input])

d_output = discriminator_network(g_output)

ac_gan_model = tensorflow.keras.models.Model(inputs = [random_input, class_input], outputs=d_output)

ac_gan_model.summary()
```

以下是组合 ACGAN 模型的摘要：

```
Out [6]: Model: "model_2"
__________________________________________________________________________________________________
层 (类型) 输出形状 参数数量 连接到
==================================================================================================
input_1 (InputLayer)         [(None, 100)]             0
__________________________________________________________________________________________________
input_2 (InputLayer)         [(None, 10)]              0
__________________________________________________________________________________________________
model (Functional)           (None, 28, 28, 1)         649377    input_1[0][0]
                                                                 input_2[0][0]
__________________________________________________________________________________________________
model_1 (Functional)         [(None, 1), (None, 1)]    561675    model[0][0]
==================================================================================================
总参数量：1,211,052
可训练参数量：645,665
不可训练参数量：565,387
__________________________________________________________________________________________________
```

我们现在可以使用与判别器网络类似的参数来编译组合的 ACGAN 模型。

以下 Python 代码编译了 ACGAN：

```python
ac_gan_model.compile(loss=['binary_crossentropy', 'categorical_crossentropy'], optimizer=adam_optimizer)
```

我们的数据集和模型现在都已设置好。让我们开始处理训练部分。

## 第 7 步：实用函数

在这一步，我们将定义一些实用函数，这些函数将帮助我们为模型训练创建数据批次。具体来说，我们将定义以下实用函数：生成带有随机类别输入的随机噪声输入批次、生成带有随机类别输入的假样本批次，以及生成带有真实类别标签的真实样本批次。除此之外，我们还将定义一个用于绘制生成器模型结果的实用函数。

以下 Python 代码实现了训练所需的实用函数：

```python
indices = [i for i in range(0, len(trainX))]

def encode_class_input(value):
    x = np.zeros((10))
    x[value]=1
    return x

def decode_class_input(value):
    return np.where(value==1)[0][0]

def get_random_noise(batch_size, noise_size):
    random_values = np.random.randn(batch_size*noise_size)
    random_noise_batches = np.reshape(random_values, (batch_size, noise_size))
    class_inputs = []
    for i in range(batch_size):
        class_input = np.random.choice([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], size=1)
        class_inputs.append(encode_class_input(class_input))
    class_inputs = np.array(class_inputs)
    return random_noise_batches, class_inputs

def get_fake_samples(generator_network, batch_size, noise_size):
    random_noise_batches, class_inputs= get_random_noise(batch_size, noise_size)
    fake_samples = generator_network.predict_on_batch([random_noise_batches, class_inputs])
    return fake_samples, class_inputs

def get_real_samples(batch_size):
    random_indices = np.random.choice(indices, size=batch_size)
    real_images = trainX[np.array(random_indices),:]
    real_classes = np.array([encode_class_input(x) for x in trainY[np.array(random_indices),]])
    return real_images, real_classes

def show_generator_results(generator_network):
    for k in range(10):
        random_noise_batches, _ = get_random_noise(10, noise_size)
        class_inputs = []
        for bs in range(10):
            class_inputs.append(encode_class_input(k))
        class_inputs = np.array(class_inputs)
        fake_samples = generator_network.predict_on_batch([random_noise_batches, class_inputs])
        plt.figure(figsize=(9, 6))
        for j in range(9):
            i = j
            plt.subplot(990 + 1 + j)
            plt.imshow(fake_samples[i,:,:,-1], cmap='gray_r')
            plt.axis('off')
            #plt.title(decode_class_input(class_inputs[i]))
        plt.show()
    return
```

我们现在已准备好开始训练我们的 ACGAN 模型。

## 第 8 步：训练 ACGAN

在这一步，我们将编写 ACGAN 模型的训练迭代循环。我们计划训练模型 500 个周期，批次大小为 100，噪声向量大小为 100，类别输入大小为 10。在每次迭代中，我们将首先使用混合了真实和假样本以及类别标签的批次来更新判别器网络的权重。然后，我们将冻结判别器权重，并使用噪声输入和随机类别输入来更新 info GAN 的权重。与传统 GAN 一样，在更新生成器权重时，我们将传递假样本的反转标签（用 1 代替 0），以使判别器相信这些是真实样本并计算损失值。

以下 Python 代码实现了我们 ACGAN 模型的训练循环：

```python
epochs = 500
batch_size = 100
steps = 500
noise_size = 100
```

## 技巧 7：更优的损失函数

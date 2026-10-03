
## 第 6 步：定义 Wasserstein 损失

现在我们的判别器网络已经准备就绪。让我们定义 Wasserstein 损失函数。

在这一步中，我们将 Wasserstein 损失函数定义为一个自定义损失函数，然后编译判别器网络。

以下 Python 代码定义了自定义的 Wasserstein 损失函数：

```python
# custom loss function
def wasserstein_loss(y_true, y_pred):
    return tensorflow.keras.backend.mean(y_true * y_pred)
```

我们现在可以使用 Wasserstein 损失来编译判别器网络。我们将使用`RMSprop`优化器，学习率设为`0.00005`（如论文中建议的那样）来更新判别器网络的权重。

以下 Python 代码编译了判别器网络：

```python
RMSprop_optimizer = tensorflow.keras.optimizers.RMSprop(lr=0.00005)
critic_network.compile(loss=wasserstein_loss, optimizer=RMSprop_optimizer, metrics=['accuracy'])
```

## 第 7 步：定义组合模型：WGAN

现在让我们定义组合的 WGAN 模型。

我们可以通过简单地将生成器网络的输出作为判别器网络的输入来定义组合的 WGAN 模型。请注意，在这个组合的 WGAN 设置中，判别器的权重是保持冻结的。

以下 Python 代码片段定义了组合的 WGAN 模型：

```python
critic_network.trainable=False
g_output = generator_network(random_input)
c_output = critic_network(g_output)
wgan_model = tensorflow.keras.models.Model(inputs = random_input, outputs = c_output)
wgan_model.summary()
```

以下是组合 WGAN 模型的摘要：

```
Out [7]: Model: "model_2"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
input_1 (InputLayer)         [(None, 100)]             0         
_________________________________________________________________
model (Functional)           (None, 28, 28, 1)         1079297   
_________________________________________________________________
model_1 (Functional)         (None, 1)                 523393    
=================================================================
Total params: 1,602,690
Trainable params: 1,078,785
Non-trainable params: 523,905
_________________________________________________________________
```

我们现在可以使用与判别器网络类似的参数来编译组合的 WGAN 模型。以下 Python 代码编译了 WGAN：

```python
wgan_model.compile(loss=wasserstein_loss, optimizer=RMSprop_optimizer)
```

我们的模型架构现在已经准备就绪。现在让我们开始处理训练部分。

## 第 8 步：定义实用函数

在这一步中，我们将定义一些实用函数，这些函数将帮助我们为模型训练创建数据批次。具体来说，我们将定义以下实用函数：生成随机噪声输入批次、生成假样本批次和生成真实样本批次。除此之外，我们还将定义一个用于绘制生成器模型结果的实用函数。

以下 Python 代码实现了训练所需的实用函数：

```python
indices = [i for i in range(0, len(trainX))]

def get_random_noise(batch_size, noise_size):
    random_values = np.random.randn(batch_size*noise_size)
    random_noise_batches = np.reshape(random_values, (batch_size, noise_size))
    return random_noise_batches

def get_fake_samples(generator_network, batch_size, noise_size):
    random_noise_batches = get_random_noise(batch_size, noise_size)
    fake_samples = generator_network.predict_on_batch(random_noise_batches)
    return fake_samples

def get_real_samples(batch_size):
    random_indices = np.random.choice(indices, size=batch_size)
    real_images = trainX[np.array(random_indices),:]
    return real_images

def show_generator_results(generator_network):
    for k in range(7):
        plt.figure(figsize=(9, 6))
        random_noise_batches = get_random_noise(7, noise_size)
        fake_samples = generator_network.predict_on_batch(random_noise_batches)
        for j in range(7):
            i = j
            plt.subplot(770 + 1 + j)
            plt.imshow(((fake_samples[i,:,:,-1])/2.0)+0.5, cmap='gray_r')
            plt.axis('off')
        plt.show()
    return
```

我们现在准备好开始训练 WGAN 模型了。

## 第 9 步：训练 WGAN

在这一步中，我们将编写 WGAN 模型的训练迭代循环。我们计划训练模型`500`个周期，批次大小为`64`，噪声向量大小为`100`。在每次迭代中，我们将首先使用真实样本和假样本的混合批次来更新判别器网络的权重。请注意，我们将更频繁地训练判别器，因此对于生成器网络的每次权重更新，我们将更新判别器权重`5`次。在每次梯度更新之后，我们将按照本技能前面讨论的那样，将判别器权重裁剪到`[-1, 1]`范围内。然后，我们将冻结判别器权重，并使用噪声输入更新生成器网络的权重。与传统的 GAN 一样，在更新生成器权重时，我们将传递假样本的反转标签（`-1`而不是`+1`），以使判别器相信这些是真实样本并计算损失值。

以下 Python 代码实现了 WGAN 模型的训练循环：

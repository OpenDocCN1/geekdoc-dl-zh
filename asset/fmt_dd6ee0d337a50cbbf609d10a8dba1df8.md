
![](img/885d87e9cbb51164026920c589da7cf5_298_2.png)

![](img/885d87e9cbb51164026920c589da7cf5_298_3.png)

![](img/885d87e9cbb51164026920c589da7cf5_298_4.png)

![](img/885d87e9cbb51164026920c589da7cf5_298_5.png)

**图 10.21：** 使用RMSProp优化器进行模型训练。

癫痫警告（快速闪烁的颜色）

![](img/885d87e9cbb51164026920c589da7cf5_298_6.png)

**动画 10.21：** [https://nnfs.io/pun](https://nnfs.io/pun)

结果并非最佳，但我们可以稍微调整超参数：

```
optimizer = Optimizer_RMSprop(learning_rate=0.02, decay=1e-5, rho=0.999)
```

```
>>>
epoch: 0, acc: 0.360, loss: 1.099, lr: 0.02
epoch: 100, acc: 0.467, loss: 1.014, lr: 0.01998021958261321
epoch: 200, acc: 0.530, loss: 0.959, lr: 0.019960279044701046
...
epoch: 600, acc: 0.623, loss: 0.762, lr: 0.019880913329158343
...
epoch: 1000, acc: 0.710, loss: 0.634, lr: 0.019802176259170884
...
epoch: 1800, acc: 0.810, loss: 0.475, lr: 0.01964655841412981
...
epoch: 3800, acc: 0.850, loss: 0.351, lr: 0.01926800836231563
...
epoch: 6200, acc: 0.870, loss: 0.286, lr: 0.018832569044906263
...
epoch: 6600, acc: 0.903, loss: 0.262, lr: 0.018761902081633034
...
epoch: 7100, acc: 0.900, loss: 0.274, lr: 0.018674310684506857
...
epoch: 9500, acc: 0.890, loss: 0.244, lr: 0.018265006986365174
epoch: 9600, acc: 0.893, loss: 0.241, lr: 0.018248341681949654
epoch: 9700, acc: 0.743, loss: 0.794, lr: 0.018231706761228456
epoch: 9800, acc: 0.917, loss: 0.213, lr: 0.018215102141185255
epoch: 9900, acc: 0.907, loss: 0.225, lr: 0.018198527739105907
epoch: 10000, acc: 0.910, loss: 0.221, lr: 0.018181983472577025
```

![](img/885d87e9cbb51164026920c589da7cf5_300_0.png)

**图 10.22：** 使用RMSProp优化器（调优后）进行模型训练。

癫痫警告（快速闪烁的颜色）

![](img/885d87e9cbb51164026920c589da7cf5_300_1.png)

**动画 10.22：** [https://nnfs.io/not](https://nnfs.io/not)

结果相当不错，接近带动量的SGD，但不如后者。我们还有最后一个针对随机梯度下降的改进需要介绍。

## Adam

**Adam**，是**Adaptive Momentum**（自适应动量）的缩写，是目前使用最广泛的优化器，它建立在RMSProp之上，并重新加入了来自SGD的动量概念。这意味着，我们不是直接应用当前梯度，而是像在带动量的SGD优化器中那样应用动量，然后像在RMSProp中那样，使用缓存为每个权重应用自适应学习率。

Adam优化器还额外添加了一个偏差校正机制。不要将其与层的偏置混淆。偏差校正机制应用于缓存和动量，以补偿它们在初始步骤中预热之前的初始零值。为了实现这种校正，动量和缓存都除以 $1-beta^{step}$。随着步数增加，$beta^{step}$ 趋近于 $0$（一个分数的幂次随指数增加而减小），使得整个表达式在初始步骤中是一个分数，并随着训练的进行趋近于 $1$。例如，$beta 1$（要应用的动量分数）默认为0.9。这意味着，在第一步中，校正值等于：

$1 - 0.9^1 = 1 - 0.9 = 0.1$

随着训练进行，步数增加：

$1 - \lim_{step \to \infty} 0.9^{step} = 1 - 0 = 1$

同样的情况也适用于缓存和 $beta 2$ —— 在这种情况下，起始值是0.001，也趋近于 $1$。这些值分别除以动量和缓存。除以一个分数会使它们成倍增大，在初始阶段显著加速训练，直到两者在多个初始步骤中预热。我们之前也提到，这两个偏差校正系数随着训练的进行都趋近于 $1$，使参数更新在后续训练步骤中恢复到典型值。为了获得参数更新，我们将缩放后的动量除以缩放后的平方根缓存。

Adam优化器的代码基于RMSProp优化器。它添加了从SGD中看到的缓存以及 $beta 1$ 超参数。接下来，它为动量和缓存都引入了偏差校正机制。我们还修改了参数更新的计算方式——使用校正后的动量和校正后的缓存，而不是梯度和缓存。以下代码之后列出了从RMSProp所做的全部更改：

```
### Adam优化器
class Optimizer_Adam:

    # 初始化优化器 - 设置参数
    def __init__(self, learning_rate=0.001, decay=0., epsilon=1e-7,
                 beta_1=0.9, beta_2=0.999):
        self.learning_rate = learning_rate
        self.current_learning_rate = learning_rate
        self.decay = decay
        self.iterations = 0
        self.epsilon = epsilon
        self.beta_1 = beta_1
        self.beta_2 = beta_2

    # 在任何参数更新之前调用一次
    def pre_update_params(self):
        if self.decay:
            self.current_learning_rate = self.learning_rate * \
                (1. / (1. + self.decay * self.iterations))

    # 更新参数
    def update_params(self, layer):

        # 如果层不包含缓存数组，则用零填充创建它们
        if not hasattr(layer, 'weight_cache'):
            layer.weight_momentums = np.zeros_like(layer.weights)
            layer.weight_cache = np.zeros_like(layer.weights)
            layer.bias_momentums = np.zeros_like(layer.biases)
            layer.bias_cache = np.zeros_like(layer.biases)

        # 使用当前梯度更新动量
        layer.weight_momentums = self.beta_1 * \
                                layer.weight_momentums + \
                                (1 - self.beta_1) * layer.dweights
        layer.bias_momentums = self.beta_1 * \
                               layer.bias_momentums + \
                               (1 - self.beta_1) * layer.dbiases
        # 获取校正后的动量
        # self.iteration在第一次遍历时为0
        # 我们需要从1开始
        weight_momentums_corrected = layer.weight_momentums / \
            (1 - self.beta_1 ** (self.iterations + 1))
        bias_momentums_corrected = layer.bias_momentums / \
            (1 - self.beta_1 ** (self.iterations + 1))
        # 使用当前梯度的平方更新缓存
        layer.weight_cache = self.beta_2 * layer.weight_cache + \
            (1 - self.beta_2) * layer.dweights**2
        layer.bias_cache = self.beta_2 * layer.bias_cache + \
            (1 - self.beta_2) * layer.dbiases**2
        # 获取校正后的缓存
        weight_cache_corrected = layer.weight_cache / \
            (1 - self.beta_2 ** (self.iterations + 1))
        bias_cache_corrected = layer.bias_cache / \
            (1 - self.beta_2 ** (self.iterations + 1))

        # 原始SGD参数更新 + 归一化
        # 使用平方根缓存
        layer.weights += -self.current_learning_rate * \
                        weight_momentums_corrected / \
                        (np.sqrt(weight_cache_corrected) +
                         self.epsilon)
        layer.biases += -self.current_learning_rate * \
                       bias_momentums_corrected / \
                       (np.sqrt(bias_cache_corrected) +
                        self.epsilon)

    # 在任何参数更新之后调用一次
    def post_update_params(self):
        self.iterations += 1
```

从复制RMSProp类代码所做的更改如下：

- 1. 将类从 `Optimizer_RMSprop` 重命名为 `Optimizer_Adam`

- 2. 在 `__init__` 中将超参数和属性 `rho` 重命名为 `beta_2`

- 3. 在 `__init__` 中添加了 `beta_1` 超参数和属性

- 4. 在 `update_params()` 中添加了 `momentum` 数组的创建

- 5. 添加了 `momentum` 计算

- 6. 在 `update_params` 的缓存计算代码中，将 `self.rho` 重命名为 `self.beta_2`

- 7. 添加了 `*_corrected` 变量作为校正后的动量和权重

- 8. 在参数更新中，用校正后的值数组和动量数组替换了 `layer.dweights`、`layer.dbiases`、`layer.weight_cache` 和 `layer.bias_cache`

回到我们的主要神经网络代码。我们现在可以将优化器设置为Adam，运行代码，看看这些更改带来了什么影响：

```
optimizer = Optimizer_Adam(learning_rate=0.02, decay=1e-5)
```

使用默认设置，我们得到：

```
>>>
epoch: 0, acc: 0.360, loss: 1.099, lr: 0.02
epoch: 100, acc: 0.683, loss: 0.772, lr: 0.01998021958261321
epoch: 200, acc: 0.793, loss: 0.560, lr: 0.019960279044701046
epoch: 300, acc: 0.850, loss: 0.458, lr: 0.019940378268975763
epoch: 400, acc: 0.873, loss: 0.374, lr: 0.01992051713662487
```

epoch: 500, acc: 0.897, loss: 0.321, lr: 0.01990069552930875

epoch: 600, acc: 0.893, loss: 0.286, lr: 0.019880913329158343

epoch: 700, acc: 0.900, loss: 0.260, lr: 0.019861170418772778

...

epoch: 1700, acc: 0.930, loss: 0.164, lr: 0.019665876753950384

...

epoch: 2600, acc: 0.950, loss: 0.132, lr: 0.019493367381748363

...

epoch: 9900, acc: 0.967, loss: 0.078, lr: 0.018198527739105907

epoch: 10000, acc: 0.963, loss: 0.079, lr: 0.018181983472577025

![](img/885d87e9cbb51164026920c589da7cf5_304_0.png)

**图 10.23：** 使用 Adam 优化器进行模型训练。

癫痫警告（快速闪烁的颜色）

![](img/885d87e9cbb51164026920c589da7cf5_304_1.png)

**动画 10.23：** [https://nnfs.io/you](https://nnfs.io/you)

这是目前最好的结果，但让我们将学习率调高一点，设为 0.05，并将衰减率改为 5e-7：

```python
optimizer = Optimizer_Adam(learning_rate=0.05, decay=5e-7)
```

在这种情况下，损失和准确率略有改善，最终结果如下：

```
>>>
epoch: 0, acc: 0.360, loss: 1.099, lr: 0.05
epoch: 100, acc: 0.713, loss: 0.684, lr: 0.04999752512250644
epoch: 200, acc: 0.827, loss: 0.511, lr: 0.04999502549496326
...
epoch: 700, acc: 0.907, loss: 0.264, lr: 0.049982531105378675
epoch: 800, acc: 0.897, loss: 0.278, lr: 0.04998003297682575
epoch: 900, acc: 0.923, loss: 0.230, lr: 0.049977535097973466
...
epoch: 2000, acc: 0.930, loss: 0.170, lr: 0.04995007490013731
...
epoch: 3300, acc: 0.950, loss: 0.136, lr: 0.04991766081847992
...
epoch: 7800, acc: 0.973, loss: 0.089, lr: 0.04980578235171948
epoch: 7900, acc: 0.970, loss: 0.089, lr: 0.04980330185930667
epoch: 8000, acc: 0.980, loss: 0.088, lr: 0.04980082161395499
...
epoch: 9900, acc: 0.983, loss: 0.074, lr: 0.049753743844839965
epoch: 10000, acc: 0.983, loss: 0.074, lr: 0.04975126853296942
```

![](img/885d87e9cbb51164026920c589da7cf5_305_0.png)

**图 10.24：** 使用 Adam 优化器（已调优）进行模型训练。

癫痫警告（快速闪烁的颜色）

![](img/885d87e9cbb51164026920c589da7cf5_306_0.png)

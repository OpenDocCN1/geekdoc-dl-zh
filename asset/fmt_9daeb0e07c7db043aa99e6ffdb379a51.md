
# 步骤 3：数据预处理

实现这些先决条件后，我们便可以对数据进行标准化处理。在此，我们将数据标准化为均值为零、单位标准差。这是一个常见的预处理步骤，将使我们的模型更容易找到正确的权重组合：

```python
def get_mean_std_x_y(x, y):
    # 计算输入和目标变量的均值和标准差
    std_X_train = np.std(x, 0)
    std_X_train[std_X_train == 0] = 1
    mean_X_train = np.mean(x, 0)
    std_y_train = np.std(y)
    if std_y_train == 0.0:
        std_y_train = 1.0
    mean_y_train = np.mean(y)
    return mean_X_train, mean_y_train, std_X_train, std_y_train

def normalize(x, y, output_shape):
    # 使用计算出的均值和标准差来标准化输入和目标变量
    x = ensure_input(x, tf.float32, x.shape[1])
    y = ensure_output(y, tf.float32, output_shape)
    mean_X_train, mean_y_train, std_X_train, std_y_train = get_mean_std_x_y(x, y)
    x = (x - np.full(x.shape, mean_X_train)) / np.full(x.shape, std_X_train)
    y = (y - mean_y_train) / std_y_train
    return x, y

# 在我们的数据上运行标准化函数
x, y = normalize(X_train, y_train, 1)
```

# 步骤 4：定义我们的模型类

我们现在可以开始定义我们的模型。该模型将由三层构成：两个 ReLU 层和一个线性层。我们使用 Keras 的 `Layer` 来定义各层。该层的代码较长，我们将分几个小节来介绍。

首先，我们继承 `Layer` 类来创建自己的 `PBPLayer`，并定义 `__init__` 方法。我们的初始化方法设置了层的单元数：

```python
from tensorflow.keras.initializers import HeNormal

# 一个用于处理 PBP 层的类
class PBPLayer(tf.keras.layers.Layer):
    def __init__(self, units: int, dtype=tf.float32, *args, **kwargs):
        super().__init__(dtype=tf.as_dtype(dtype), *args, **kwargs)
        self.units = units
        ...
```

然后，我们创建一个 `build()` 方法来定义层的权重。正如我们在上一节所讨论的，PBP 既包含均值权重也包含方差权重。由于一个简单的 MLP 由一个乘法分量（即权重）和一个偏置组成，我们将权重和偏置都拆分为均值和方差变量：

```python
...
def build(self, input_shape):
    input_shape = tensor_shape.TensorShape(input_shape)
    last_dim = tensor_shape.dimension_value(input_shape[-1])
    self.input_spec = tf.keras.layers.InputSpec(
        min_ndim=2, axes={-1: last_dim}
    )
    self.inv_sqrtV1 = tf.cast(
        1.0 / tf.math.sqrt(1.0 * last_dim + 1), dtype=self.dtype
    )
    self.inv_V1 = tf.math.square(self.inv_sqrtV1)

    over_gamma = ReciprocalGammaInitializer(6.0, 6.0)
    self.weights_m = self.add_weight(
        "weights_mean", shape=[last_dim, self.units],
        initializer=HeNormal(), dtype=self.dtype, trainable=True,
    )
    self.weights_v = self.add_weight(
        "weights_variance", shape=[last_dim, self.units],
        initializer=over_gamma, dtype=self.dtype, trainable=True,
    )
    self.bias_m = self.add_weight(
        "bias_mean", shape=[self.units],
        initializer=HeNormal(), dtype=self.dtype, trainable=True,
    )
    self.bias_v = self.add_weight(
        "bias_variance", shape=[self.units],
        initializer=over_gamma, dtype=self.dtype, trainable=True,
    )
    self.Normal = tfp.distributions.Normal(
        loc=tf.constant(0.0, dtype=self.dtype),
        scale=tf.constant(1.0, dtype=self.dtype),
    )
    self.built = True
    ...
```

`weights_m` 和 `weights_v` 变量分别是我们的均值权重和方差权重，构成了 PBP 模型的核心。我们将在介绍模型拟合函数时继续定义 `PBPLayer`。目前，我们可以继承此类来创建我们的 ReLU 层：

```python
class PBPReLULayer(PBPLayer):
    @tf.function
    def call(self, x: tf.Tensor):
        """计算确定性输出"""
        # x 的形状为 [batch, prev_units]
        x = super().call(x)
        z = tf.maximum(x, tf.zeros_like(x))  # [batch, units]
        return z

    @tf.function
    def predict(self, previous_mean: tf.Tensor, previous_variance: tf.Tensor):
        ma, va = super().predict(previous_mean, previous_variance)
        mb, vb = get_bias_mean_variance(ma, va, self.Normal)
        return mb, vb
```

可以看到，我们重写了两个函数：`call()` 和 `predict()`。`call()` 函数调用常规的线性 `call()` 函数，然后应用我们在*第 3 章*中看到的 ReLU 最大化操作。`predict()` 函数调用常规的 `predict()` 函数，但还会调用一个新函数 `get_bias_mean_variance()`。该函数以数值稳定的方式计算我们偏置的均值和方差，如下所示：

```python
def get_bias_mean_variance(ma, va, normal):
    variance_sqrt = tf.math.sqrt(tf.maximum(va, tf.zeros_like(va)))
    alpha = safe_div(ma, variance_sqrt)
    alpha_inv = safe_div(tf.constant(1.0, dtype=alpha.dtype), alpha)
    alpha_cdf = normal.cdf(alpha)
    gamma = tf.where(
        alpha < -30,
        -alpha + alpha_inv * (-1 + 2 * tf.math.square(alpha_inv)),
        safe_div(normal.prob(-alpha), alpha_cdf),
    )
    vp = ma + variance_sqrt * gamma
    bias_mean = alpha_cdf * vp
    bias_variance = bias_mean * vp * normal.cdf(-alpha) + alpha_cdf * va * (
        1 - gamma * (gamma + alpha)
    )
    return bias_mean, bias_variance
```

层的定义完成后，我们可以构建网络。首先创建一个包含网络中所有层的列表：

```python
units = [50, 50, 1]
layers = []
last_shape = X_train.shape[1]

for unit in units[:-1]:
    layer = PBPReluLayer(unit)
    layer.build(last_shape)
    layers.append(layer)
    last_shape = unit
layer = PBPLayer(units[-1])
layer.build(last_shape)
layers.append(layer)
```

然后，我们创建一个 `PBP` 类，其中包含模型的 `fit()` 和 `predict()` 函数，类似于使用 Keras 的 `tf.keras.Model` 类定义的模型。接下来，我们将看到一些重要变量；在此进行说明：

- `alpha` 和 `beta`：这些是伽马分布的参数。
- `Gamma`：一个 `tfp.distributions.Gamma()` 类的实例，用于伽马分布，它是 PBP 精度参数 λ 的超先验。
- `layers`：该变量指定模型中的层数。
- `Normal`：此处我们实例化一个 `tfp.distributions.Normal()` 类的实例，该类实现了高斯概率分布（在这种情况下，均值为 0，标准差为 1）。

```python
class PBP:
    def __init__(
        self,
        layers: List[tf.keras.layers.Layer],
        dtype: Union[tf.dtypes.DType, np.dtype, str] = tf.float32
    ):
        self.alpha = tf.Variable(6.0, trainable=True, dtype=dtype)
        self.beta = tf.Variable(6.0, trainable=True, dtype=dtype)
        self.layers = layers
        self.Normal = tfp.distributions.Normal(
            loc=tf.constant(0.0, dtype=dtype),
            scale=tf.constant(1.0, dtype=dtype),
        )
        self.Gamma = tfp.distributions.Gamma(
            concentration=self.alpha, rate=self.beta
        )

    def fit(self, x, y, batch_size: int = 16, n_epochs: int = 1):
        data = tf.data.Dataset.from_tensor_slices((x, y)).batch(batch_size)
        for epoch_index in range(n_epochs):
            print(f"{epoch_index=}")
            for x_batch, y_batch in data:
                diff_square, v, v0 = self.update_gradients(x_batch, y_batch)
                alpha, beta = update_alpha_beta(
                    self.alpha, self.beta, diff_square, v, v0
                )
                self.alpha.assign(alpha)
                self.beta.assign(beta)

    @tf.function
    def predict(self, x: tf.Tensor):
        m, v = x, tf.zeros_like(x)
```

# 步骤 7：使用模型进行推理

现在我们已经有了拟合好的模型，让我们看看它在测试集上的表现如何。首先，我们对测试集进行归一化：

```python
# 计算均值和标准差
mean_X_train, mean_y_train, std_X_train, std_y_train = get_mean_std_x_y(
    X_train, y_train
)

# 归一化输入
X_test = (X_test - np.full(X_test.shape, mean_X_train)) / np.full(X_test.shape, std_X_train)

# 确保输入形状正确
X_test = ensure_input(X_test, tf.float32, X_test.shape[1])
```

然后我们获取模型的预测值：均值和方差：

```python
m, v = model.predict(X_test)
```

接着我们对这些值进行后处理，确保它们具有正确的形状，并且处于原始输入数据的范围内：

# 5.8 总结

在本章中，我们学习了两种基础且原理完善的贝叶斯深度学习模型。BBB 向我们展示了如何利用变分推断从权重空间中高效采样并生成输出分布，而 PBP 则证明了*无需*采样即可获得预测不确定性。这使得 PBP 在计算效率上优于 BBB，但每个模型都有其优缺点。

就 BBB 而言，虽然其计算效率低于 PBP，但它更具适应性（尤其是在 TensorFlow 提供的变分层工具支持下）。我们可以相对轻松地将其应用于各种不同的深度神经网络架构。其代价在于推理和训练阶段都需要进行采样：我们需要执行多次前向传播才能获得输出分布。


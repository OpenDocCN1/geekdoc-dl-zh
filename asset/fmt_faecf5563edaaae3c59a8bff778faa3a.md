
# Sigmoid 激活函数

```python
class Activation_Sigmoid:

    # 前向传播
    def forward(self, inputs, training):
        # 保存输入并计算/保存 sigmoid 函数的输出
        self.inputs = inputs
        self.output = 1 / (1 + np.exp(-inputs))

    # 反向传播
    def backward(self, dvalues):
        # 导数 - 根据 sigmoid 函数的输出计算
        self.dinputs = dvalues * (1 - self.output) * self.output

    # 计算输出的预测值
    def predictions(self, outputs):
        return (outputs > 0.5) * 1
```

# 线性激活函数

```python
class Activation_Linear:

    # 前向传播
    def forward(self, inputs, training):
        # 仅保存数值
        self.inputs = inputs
        self.output = inputs

    # 反向传播
    def backward(self, dvalues):
        # 导数为 1，1 * dvalues = dvalues - 链式法则
        self.dinputs = dvalues.copy()

    # 计算输出的预测值
    def predictions(self, outputs):
        return outputs
```

# SGD 优化器

```python
class Optimizer_SGD:

    # 初始化优化器 - 设置参数，
    # 此优化器的默认学习率为 1.
    def __init__(self, learning_rate=1., decay=0., momentum=0.):
        self.learning_rate = learning_rate
        self.current_learning_rate = learning_rate
        self.decay = decay
        self.iterations = 0
        self.momentum = momentum

    # 在任何参数更新前调用一次
    def pre_update_params(self):
        if self.decay:
            self.current_learning_rate = self.learning_rate * \
                (1. / (1. + self.decay * self.iterations))

    # 更新参数
    def update_params(self, layer):

        # 如果我们使用动量
        if self.momentum:

            # 如果层不包含动量数组，则创建它们
            # 并用零填充
            if not hasattr(layer, 'weight_momentums'):
                layer.weight_momentums = np.zeros_like(layer.weights)
                # 如果权重没有动量数组
                # 偏差的数组也还不存在。
                layer.bias_momentums = np.zeros_like(layer.biases)

            # 使用动量构建权重更新 - 取之前的
            # 更新乘以保留因子，并使用当前梯度更新
            weight_updates = \
                self.momentum * layer.weight_momentums - \
                self.current_learning_rate * layer.dweights
            layer.weight_momentums = weight_updates

            # 构建偏差更新
            bias_updates = \
                self.momentum * layer.bias_momentums - \
                self.current_learning_rate * layer.dbiases
            layer.bias_momentums = bias_updates

        # 原始 SGD 更新（在动量更新之前）
        else:
            weight_updates = -self.current_learning_rate * \
                             layer.dweights
            bias_updates = -self.current_learning_rate * \
                           layer.dbiases

        # 使用原始或动量更新来更新权重和偏差
        layer.weights += weight_updates
        layer.biases += bias_updates

    # 在任何参数更新后调用一次
    def post_update_params(self):
        self.iterations += 1
```

# Adagrad 优化器

```python
class Optimizer_Adagrad:

    # 初始化优化器 - 设置参数
    def __init__(self, learning_rate=1., decay=0., epsilon=1e-7):
        self.learning_rate = learning_rate
        self.current_learning_rate = learning_rate
        self.decay = decay
        self.iterations = 0
        self.epsilon = epsilon

    # 在任何参数更新前调用一次
    def pre_update_params(self):
        if self.decay:
            self.current_learning_rate = self.learning_rate * \
                (1. / (1. + self.decay * self.iterations))

    # 更新参数
    def update_params(self, layer):

        # 如果层不包含缓存数组，
        # 则创建它们并用零填充
        if not hasattr(layer, 'weight_cache'):
            layer.weight_cache = np.zeros_like(layer.weights)
            layer.bias_cache = np.zeros_like(layer.biases)

        # 使用当前梯度的平方更新缓存
        layer.weight_cache += layer.dweights**2
        layer.bias_cache += layer.dbiases**2

        # 原始 SGD 参数更新 + 使用平方根缓存进行归一化
        layer.weights += -self.current_learning_rate * \
                        layer.dweights / \
                        (np.sqrt(layer.weight_cache) + self.epsilon)
        layer.biases += -self.current_learning_rate * \
                       layer.dbiases / \
                       (np.sqrt(layer.bias_cache) + self.epsilon)

    # 在任何参数更新后调用一次
    def post_update_params(self):
        self.iterations += 1
```

# RMSprop 优化器

```python
class Optimizer_RMSprop:

    # 初始化优化器 - 设置参数
    def __init__(self, learning_rate=0.001, decay=0., epsilon=1e-7,
                 rho=0.9):
        self.learning_rate = learning_rate
        self.current_learning_rate = learning_rate
        self.decay = decay
        self.iterations = 0
        self.epsilon = epsilon
        self.rho = rho

    # 在任何参数更新前调用一次
    def pre_update_params(self):
        if self.decay:
            self.current_learning_rate = self.learning_rate * \
                (1. / (1. + self.decay * self.iterations))

    # 更新参数
    def update_params(self, layer):

        # 如果层不包含缓存数组，
        # 则创建它们并用零填充
        if not hasattr(layer, 'weight_cache'):
            layer.weight_cache = np.zeros_like(layer.weights)
            layer.bias_cache = np.zeros_like(layer.biases)

        # 使用当前梯度的平方更新缓存
        layer.weight_cache = self.rho * layer.weight_cache + \
            (1 - self.rho) * layer.dweights**2
        layer.bias_cache = self.rho * layer.bias_cache + \
            (1 - self.rho) * layer.dbiases**2

        # 原始 SGD 参数更新 + 使用平方根缓存进行归一化
        layer.weights += -self.current_learning_rate * \
                        layer.dweights / \
                        (np.sqrt(layer.weight_cache) + self.epsilon)
        layer.biases += -self.current_learning_rate * \
                       layer.dbiases / \
                       (np.sqrt(layer.bias_cache) + self.epsilon)

    # 在任何参数更新后调用一次
    def post_update_params(self):
        self.iterations += 1
```

# Adam 优化器

```python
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

    # 在任何参数更新前调用一次
    def pre_update_params(self):
        if self.decay:
            self.current_learning_rate = self.learning_rate * \
                (1. / (1. + self.decay * self.iterations))

    # 更新参数
    def update_params(self, layer):

        # 如果层不包含缓存数组，
        # 则创建它们并用零填充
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

        # 获取修正后的动量
        # self.iteration 在第一次传递时为 0
        # 我们需要从 1 开始
        weight_momentums_corrected = layer.weight_momentums / \
            (1 - self.beta_1 ** (self.iterations + 1))
        bias_momentums_corrected = layer.bias_momentums / \
            (1 - self.beta_1 ** (self.iterations + 1))

        # 使用当前梯度的平方更新缓存
        layer.weight_cache = self.beta_2 * layer.weight_cache + \
            (1 - self.beta_2) * layer.dweights**2
        layer.bias_cache = self.beta_2 * layer.bias_cache + \
            (1 - self.beta_2) * layer.dbiases**2

        # 获取修正后的缓存
        weight_cache_corrected = layer.weight_cache / \
            (1 - self.beta_2 ** (self.iterations + 1))
        bias_cache_corrected = layer.bias_cache / \
            (1 - self.beta_2 ** (self.iterations + 1))

        # 原始 SGD 参数更新 + 使用平方根缓存进行归一化
        layer.weights += -self.current_learning_rate * \
            weight_momentums_corrected / \
            (np.sqrt(weight_cache_corrected) + \
            self.epsilon)
        layer.biases += -self.current_learning_rate * \
            bias_momentums_corrected / \
            (np.sqrt(bias_cache_corrected) + \
            self.epsilon)

    # 在任何参数更新后调用一次
    def post_update_params(self):
        self.iterations += 1
```

# 通用损失类

```python
class Loss:

    # 正则化损失计算
    def regularization_loss(self):

        # 默认值为0
        regularization_loss = 0

        # 计算正则化损失
        # 遍历所有可训练层
        for layer in self.trainable_layers:

            # L1 正则化 - 权重
            # 仅当因子大于0时计算
            if layer.weight_regularizer_l1 > 0:
                regularization_loss += layer.weight_regularizer_l1 * \
                                      np.sum(np.abs(layer.weights))

            # L2 正则化 - 权重
            if layer.weight_regularizer_l2 > 0:
                regularization_loss += layer.weight_regularizer_l2 * \
                                      np.sum(layer.weights * \
                                             layer.weights)

            # L1 正则化 - 偏置
            # 仅当因子大于0时计算
            if layer.bias_regularizer_l1 > 0:
                regularization_loss += layer.bias_regularizer_l1 * \
                                      np.sum(np.abs(layer.biases))

            # L2 正则化 - 偏置
            if layer.bias_regularizer_l2 > 0:
                regularization_loss += layer.bias_regularizer_l2 * \
                                      np.sum(layer.biases * \
                                             layer.biases)

        return regularization_loss

    # 设置/记录可训练层
    def remember_trainable_layers(self, trainable_layers):
        self.trainable_layers = trainable_layers

    # 计算数据损失和正则化损失
    # 给定模型输出和真实值
    def calculate(self, output, y, *, include_regularization=False):

        # 计算样本损失
        sample_losses = self.forward(output, y)

        # 计算平均损失
        data_loss = np.mean(sample_losses)

        # 累加损失总和与样本数量
        self.accumulated_sum += np.sum(sample_losses)
        self.accumulated_count += len(sample_losses)

        # 如果只计算数据损失 - 直接返回
        if not include_regularization:
            return data_loss

        # 返回数据损失和正则化损失
        return data_loss, self.regularization_loss()

    # 计算累积损失
    def calculate_accumulated(self, *, include_regularization=False):

        # 计算平均损失
        data_loss = self.accumulated_sum / self.accumulated_count

        # 如果只计算数据损失 - 直接返回
        if not include_regularization:
            return data_loss

        # 返回数据损失和正则化损失
        return data_loss, self.regularization_loss()

    # 重置累积损失的变量
    def new_pass(self):
        self.accumulated_sum = 0
        self.accumulated_count = 0
```

# 交叉熵损失

```python
class Loss_CategoricalCrossentropy(Loss):

    # 前向传播
    def forward(self, y_pred, y_true):

        # 批次中的样本数量
        samples = len(y_pred)

        # 裁剪数据以防止除以0
        # 双边裁剪以避免将均值拉向任何特定值
        y_pred_clipped = np.clip(y_pred, 1e-7, 1 - 1e-7)

        # 目标值的概率 -
        # 仅适用于类别标签
        if len(y_true.shape) == 1:
            correct_confidences = y_pred_clipped[
                range(samples),
                y_true
            ]

        # 掩码值 - 仅适用于独热编码标签
        elif len(y_true.shape) == 2:
            correct_confidences = np.sum(
                y_pred_clipped * y_true,
                axis=1
            )

        # 损失
        negative_log_likelihoods = -np.log(correct_confidences)
        return negative_log_likelihoods

    # 反向传播
    def backward(self, dvalues, y_true):

        # 样本数量
        samples = len(dvalues)
        # 每个样本中的标签数量
        # 我们使用第一个样本来计数
        labels = len(dvalues[0])

        # 如果标签是稀疏的，将它们转换为独热向量
        if len(y_true.shape) == 1:
            y_true = np.eye(labels)[y_true]

        # 计算梯度
        self.dinputs = -y_true / dvalues
        # 归一化梯度
        self.dinputs = self.dinputs / samples
```

# 第22章 - 预测 - 用Python从零构建神经网络

## Softmax分类器 - 结合Softmax激活函数和交叉熵损失以加速反向传播步骤

```python
class Activation_Softmax_Loss_CategoricalCrossentropy():

    # 反向传播
    def backward(self, dvalues, y_true):

        # 样本数量
        samples = len(dvalues)

        # 如果标签是独热编码的，
        # 将它们转换为离散值
        if len(y_true.shape) == 2:
            y_true = np.argmax(y_true, axis=1)

        # 复制以便安全修改
        self.dinputs = dvalues.copy()
        # 计算梯度
        self.dinputs[range(samples), y_true] -= 1
        # 归一化梯度
        self.dinputs = self.dinputs / samples
```

## 二元交叉熵损失

```python
class Loss_BinaryCrossentropy(Loss):

    # 前向传播
    def forward(self, y_pred, y_true):

        # 裁剪数据以防止除以0
        # 双边裁剪以避免将均值拉向任何特定值
        y_pred_clipped = np.clip(y_pred, 1e-7, 1 - 1e-7)

        # 计算逐样本损失
        sample_losses = -(y_true * np.log(y_pred_clipped) +
                          (1 - y_true) * np.log(1 - y_pred_clipped))
        sample_losses = np.mean(sample_losses, axis=-1)

        # 返回损失
        return sample_losses

    # 反向传播
    def backward(self, dvalues, y_true):

        # 样本数量
        samples = len(dvalues)
        # 每个样本中的输出数量
        # 我们使用第一个样本来计数
        outputs = len(dvalues[0])

        # 裁剪数据以防止除以0
        # 双边裁剪以避免将均值拉向任何特定值
        clipped_dvalues = np.clip(dvalues, 1e-7, 1 - 1e-7)

        # 计算梯度
        self.dinputs = -(y_true / clipped_dvalues -
                         (1 - y_true) / (1 - clipped_dvalues)) / outputs
        # 归一化梯度
        self.dinputs = self.dinputs / samples
```

## 均方误差损失

```python
class Loss_MeanSquaredError(Loss):  # L2 损失

    # 前向传播
    def forward(self, y_pred, y_true):

        # 计算损失
        sample_losses = np.mean((y_true - y_pred)**2, axis=-1)

        # 返回损失
        return sample_losses

    # 反向传播
    def backward(self, dvalues, y_true):

        # 样本数量
        samples = len(dvalues)
        # 每个样本中的输出数量
        # 我们使用第一个样本来计数
        outputs = len(dvalues[0])

        # 值的梯度
        self.dinputs = -2 * (y_true - dvalues) / outputs
        # 归一化梯度
        self.dinputs = self.dinputs / samples
```

## 平均绝对误差损失

```python
class Loss_MeanAbsoluteError(Loss):  # L1 损失

    def forward(self, y_pred, y_true):

        # 计算损失
        sample_losses = np.mean(np.abs(y_true - y_pred), axis=-1)

        # 返回损失
        return sample_losses

    # 反向传播
    def backward(self, dvalues, y_true):

        # 样本数量
        samples = len(dvalues)
        # 每个样本中的输出数量
        # 我们使用第一个样本来计数
        outputs = len(dvalues[0])

        # 计算梯度
        self.dinputs = np.sign(y_true - dvalues) / outputs
        # 归一化梯度
        self.dinputs = self.dinputs / samples
```

## 通用准确率类

```python
class Accuracy:

    # 计算准确率
    # 给定预测值和真实值
    def calculate(self, predictions, y):

        # 获取比较结果
        comparisons = self.compare(predictions, y)

        # 计算准确率
        accuracy = np.mean(comparisons)

        # 累加匹配值总和与样本数量
        self.accumulated_sum += np.sum(comparisons)
        self.accumulated_count += len(comparisons)

        # 返回准确率
        return accuracy

    # 计算累积准确率
    def calculate_accumulated(self):

        # 计算准确率
        accuracy = self.accumulated_sum / self.accumulated_count

        # 返回数据损失和正则化损失
        return accuracy

    # 重置累积准确率的变量
    def new_pass(self):
        self.accumulated_sum = 0
        self.accumulated_count = 0
```

# 第22章 - 预测 - 从零开始用Python构建神经网络

```python
```

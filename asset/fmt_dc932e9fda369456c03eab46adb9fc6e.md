
## 通用损失类

```python
class Loss:

    # 正则化损失计算
    def regularization_loss(self):

        # 默认为 0
        regularization_loss = 0

        # 计算正则化损失
        # 遍历所有可训练层
        for layer in self.trainable_layers:

            # L1 正则化 - 权重
            # 仅当因子大于 0 时计算
            if layer.weight_regularizer_l1 > 0:
                regularization_loss += layer.weight_regularizer_l1 * \
                                      np.sum(np.abs(layer.weights))

            # L2 正则化 - 权重
            if layer.weight_regularizer_l2 > 0:
                regularization_loss += layer.weight_regularizer_l2 * \
                                      np.sum(layer.weights * \
                                             layer.weights)

            # L1 正则化 - 偏置
            # 仅当因子大于 0 时计算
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

    # 根据模型输出和真实值计算数据损失和正则化损失
    def calculate(self, output, y, *, include_regularization=False):

        # 计算样本损失
        sample_losses = self.forward(output, y)

        # 计算平均损失
        data_loss = np.mean(sample_losses)

        # 累加损失总和和样本计数
        self.accumulated_sum += np.sum(sample_losses)
        self.accumulated_count += len(sample_losses)

        # 如果只需要数据损失 - 直接返回
        if not include_regularization:
            return data_loss

        # 返回数据损失和正则化损失
        return data_loss, self.regularization_loss()

    # 计算累积损失
    def calculate_accumulated(self, *, include_regularization=False):

        # 计算平均损失
        data_loss = self.accumulated_sum / self.accumulated_count

        # 如果只需要数据损失 - 直接返回
        if not include_regularization:
            return data_loss

        # 返回数据损失和正则化损失
        return data_loss, self.regularization_loss()

    # 重置累积损失的变量
    def new_pass(self):
        self.accumulated_sum = 0
        self.accumulated_count = 0
```

现在，我们将为 `Accuracy` 类实现相同的功能：

## 通用准确率类

```python
class Accuracy:

    # 根据预测值和真实值计算准确率
    def calculate(self, predictions, y):

        # 获取比较结果
        comparisons = self.compare(predictions, y)

        # 计算准确率
        accuracy = np.mean(comparisons)

        # 累加匹配值的总和和样本计数
        self.accumulated_sum += np.sum(comparisons)
        self.accumulated_count += len(comparisons)

        # 返回准确率
        return accuracy

    # 计算累积准确率
    def calculate_accumulated(self):

        # 计算准确率
        accuracy = self.accumulated_sum / self.accumulated_count

        # 返回准确率
        return accuracy

    # 重置累积准确率的变量
    def new_pass(self):
        self.accumulated_sum = 0
        self.accumulated_count = 0
```

在这里，我们在 `calculate` 方法中添加了设置 `accumulated_sum` 和 `accumulated_count` 属性，用于计算训练轮准确率；添加了一个新的 `calculate_accumulated` 方法来返回此准确率；最后添加了一个 `new_pass` 方法来重置 `accumulated_sum` 和 `accumulated_count` 的值，我们将在每个训练轮开始时使用它。

现在，我们将修改 `Model` 类的 `train` 方法。首先，我们将添加一个名为 `batch_size` 的新参数：

```python
def train(self, X, y, *, epochs=1, batch_size=None,
          print_every=1, validation_data=None):
```

我们将此参数默认为 `None`，这意味着使用整个数据集作为一批。在这种情况下，每个训练轮将进行 1 步训练，该步骤包括将所有数据一次性输入网络。

```python
# 如果未设置批大小，则使用默认值
train_steps = 1

# 如果传递了验证数据，
# 也设置验证的默认步数
if validation_data is not None:
    validation_steps = 1

    # 为了更好的可读性
    X_val, y_val = validation_data
```

如前所述，大多数“真实世界”的数据集需要的批大小小于所有样本的数量。我们将使用之前描述的方法来处理：将所有样本的数量除以批大小，然后加 1 以包含未形成完整批次的剩余样本（我们将对训练数据和验证数据都这样做）：

```python
# 计算步数
if batch_size is not None:
    train_steps = len(X) // batch_size
    # 除法会向下取整。如果有一些剩余数据，
    # 但不是一个完整的批次，这将不会包含它
    # 加 1 以包含这个不完整的批次
    if train_steps * batch_size < len(X):
        train_steps += 1

    if validation_data is not None:
        validation_steps = len(X_val) // batch_size
        # 除法会向下取整。如果有一些剩余数据，
        # 但不是一个完整的批次，这将不会包含它
        # 加 1 以包含这个不完整的批次
        if validation_steps * batch_size < len(X_val):
            validation_steps += 1
```

接下来，从顶部开始，我们将修改遍历训练轮的循环，以打印训练轮编号，然后重置累积的训练轮损失和准确率值。然后，在此内部，我们将添加一个新的循环来遍历训练轮中的步数。

```python
# 打印训练轮编号
print(f'epoch: {epoch}')

# 重置损失和准确率对象中的累积值
self.loss.new_pass()
self.accuracy.new_pass()
```

### 遍历步骤

```python
for step in range(train_steps):
```

在每个步骤中，我们需要获取用于训练的**批次**数据——如果 `batch_size` 参数仍为默认值 `None`，则使用完整数据集；否则使用大小为 `batch_size` 的数据切片：

```python
# 如果未设置批次大小 -
# 使用单步和完整数据集进行训练
if batch_size is None:
    batch_X = X
    batch_y = y
# 否则切分一个批次
else:
    batch_X = X[step*batch_size:(step+1)*batch_size]
    batch_y = y[step*batch_size:(step+1)*batch_size]
```

对于每个批次，我们进行拟合并打印信息，类似于按轮次拟合的方式。现在的区别在于我们使用 `batch_X` 代替 `X`，使用 `batch_y` 代替 `y`。另一个变化是用于打印摘要的 `if` 语句将考虑步骤而非轮次：

```python
# 执行前向传播
output = self.forward(batch_X, training=True)

# 计算损失
data_loss, regularization_loss = \
    self.loss.calculate(output, batch_y,
                        include_regularization=True)
loss = data_loss + regularization_loss

# 获取预测并计算准确率
predictions = self.output_layer_activation.predictions(
    output)
accuracy = self.accuracy.calculate(predictions,
                                  batch_y)

# 执行反向传播
self.backward(output, batch_y)

# 优化（更新参数）
self.optimizer.pre_update_params()
for layer in self.trainable_layers:
    self.optimizer.update_params(layer)
self.optimizer.post_update_params()

# 打印摘要
if not step % print_every or step == train_steps - 1:
    print(f'step: {step}, ' +
          f'acc: {accuracy:.3f}, ' +
          f'loss: {loss:.3f} (' +
          f'data_loss: {data_loss:.3f}, ' +
          f'reg_loss: {regularization_loss:.3f}), ' +
          f'lr: {self.optimizer.current_learning_rate}')
```

然后我们希望按轮次打印准确率和损失等信息：

```python
# 获取并打印轮次损失和准确率
epoch_data_loss, epoch_regularization_loss = \
    self.loss.calculate_accumulated(
        include_regularization=True)
epoch_loss = epoch_data_loss + epoch_regularization_loss
epoch_accuracy = self.accuracy.calculate_accumulated()

print(f'training, ' +
    f'acc: {epoch_accuracy:.3f}, ' +
    f'loss: {epoch_loss:.3f} (' +
    f'data_loss: {epoch_data_loss:.3f}, ' +
    f'reg_loss: {epoch_regularization_loss:.3f}), ' +
    f'lr: {self.optimizer.current_learning_rate}')
```

如果设置了批次大小，验证数据很可能大于该批次大小，因此我们也需要为验证数据添加批处理：

```python
# 如果存在验证数据
if validation_data is not None:
    # 重置损失和准确率对象中的累积值
    self.loss.new_pass()
    self.accuracy.new_pass()

    # 遍历步骤
    for step in range(validation_steps):
        # 如果未设置批次大小 -
        # 使用单步和完整数据集进行训练
        if batch_size is None:
            batch_X = X_val
            batch_y = y_val
        # 否则切分一个批次
        else:
            batch_X = X_val[
                step*batch_size:(step+1)*batch_size
            ]
            batch_y = y_val[
                step*batch_size:(step+1)*batch_size
            ]

        # 执行前向传播
        output = self.forward(batch_X, training=False)

        # 计算损失
        self.loss.calculate(output, batch_y)

        # 获取预测并计算准确率
        predictions = self.output_layer_activation.predictions(
            output
        )
        self.accuracy.calculate(predictions, batch_y)

    # 获取并打印验证损失和准确率
    validation_loss = self.loss.calculate_accumulated()
    validation_accuracy = self.accuracy.calculate_accumulated()

    print(f'validation, ' +
          f'acc: {validation_accuracy:.3f}, ' +
          f'loss: {validation_loss:.3f}')
```

与我们当前的代码库相比，我们添加了对损失和准确率对象的 `new_pass` 方法的调用，该方法重置了训练步骤中累积的值。接下来，我们引入了批次（一个遍历步骤的循环），并移除了从损失计算中捕获返回值（在验证期间我们不关心批次损失，只关心最终的整体损失）。最后的步骤是添加对整体验证损失的处理，并将 `X_val` 替换为 `batch_X`，将 `y_val` 替换为 `batch_y`，以匹配对训练代码所做的更改。

这构成了 `Model` 类的完整 `train` 方法：

```python
# 训练模型
def train(self, X, y, *, epochs=1, batch_size=None,
```

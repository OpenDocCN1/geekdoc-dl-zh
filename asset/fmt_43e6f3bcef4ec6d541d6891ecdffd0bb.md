
## 通用损失类

```python
class Loss:
    ...
    # 设置/记住可训练层
    def remember_trainable_layers(self, trainable_layers):
        self.trainable_layers = trainable_layers

    # 计算数据损失和正则化损失
    # 给定模型输出和真实值
    def calculate(self, output, y):

        # 计算样本损失
        sample_losses = self.forward(output, y)

        # 计算平均损失
        data_loss = np.mean(sample_losses)

        # 返回数据损失和正则化损失
        return data_loss, self.regularization_loss()
```

通用`Loss`类中的`remember_trainable_layers`方法“告诉”损失对象`Model`对象中哪些层是可训练的。`calculate`方法被修改为在单次调用中也返回`self.regularization_loss()`。`regularization_loss`方法目前需要一个层对象，但通过在`remember_trainable_layers`方法中设置`self.trainable_layers`属性，我们现在可以遍历可训练层来计算整个模型的正则化损失，而不是一次计算一层：

```python
class Loss:
    ...
    # 正则化损失计算
    def regularization_loss(self):

        # 默认为0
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
```

为了计算准确率，我们需要预测值。到目前为止，预测所需的代码取决于模型的类型。对于softmax分类器，我们执行`np.argmax()`，但对于回归，由于输出层使用了线性激活函数，预测就是直接输出。理想情况下，我们会有一个预测方法，为我们的模型选择合适的方法。为此，我们将在每个激活函数类中添加一个`predictions`方法：

```python
### Softmax 激活
class Activation_Softmax:
    ...
    # 计算输出的预测值
    def predictions(self, outputs):
        return np.argmax(outputs, axis=1)

### Sigmoid 激活
class Activation_Sigmoid:
    ...
    # 计算输出的预测值
    def predictions(self, outputs):
        return (outputs > 0.5) * 1

## 线性激活
class Activation_Linear:
    ...
    # 计算输出的预测值
    def predictions(self, outputs):
        return outputs
```

`predictions`函数内部进行的所有计算与前面章节中针对相应模型执行的计算相同。虽然我们不打算将ReLU激活函数用于输出层的激活函数，但为了完整性，我们在此包含它：

```python
### ReLU 激活
class Activation_ReLU:
    ...
    # 计算输出的预测值
    def predictions(self, outputs):
        return outputs
```

我们仍然需要在`Model`对象中设置对最后一层激活函数的引用。稍后我们可以调用`predictions`方法，该方法将返回根据输出计算出的预测值。我们将在`Model`类的`finalize`方法中设置此引用：

```python
### 模型类
class Model:
    ...
    def finalize(self):
        ...
        # 最后一层 - 下一个对象是损失
        # 同时，我们保存对最后一个对象的引用
        # 其输出即为模型的输出
        else:
            self.layers[i].prev = self.layers[i-1]
            self.layers[i].next = self.loss
            self.output_layer_activation = self.layers[i]
```

就像不同的预测方法一样，我们计算准确率的方式也不同。我们将以类似于特定损失类对象实现的方式来实现这一点——我们将创建特定的准确率类及其对象，并将它们与模型关联起来。

首先，我们将编写一个通用的`Accuracy`类，目前只包含一个方法`calculate`，该方法返回根据比较结果计算出的准确率。我们已经添加了一个对`self.compare`方法的调用，该方法目前还不存在，但我们很快将在继承自这个`Accuracy`类的其他类中创建它。目前，只需知道它将返回一个由`True`和`False`值组成的列表，指示预测是否与真实值匹配。接下来，我们计算平均值（将`True`视为1，`False`视为0）并将其作为准确率返回。

## 通用精度类

```python
class Accuracy:

    # Calculates an accuracy
    # given predictions and ground truth values
    def calculate(self, predictions, y):

        # Get comparison results
        comparisons = self.compare(predictions, y)

        # Calculate an accuracy
        accuracy = np.mean(comparisons)

        # Return accuracy
        return accuracy
```

接下来，我们可以使用这个通用的`Accuracy`类，继承它，然后为特定类型的模型进一步构建。通常，这些类中的每一个都将包含两个方法：`init`（不要与 Python 类的`__init__`方法混淆）用于从模型对象内部进行初始化，以及`compare`用于执行比较计算。对于回归问题，`init`方法将计算一个精度值，这与我们之前为回归模型编写并在训练循环之前运行的代码相同。`compare`方法将包含我们在训练循环本身中实现的实际比较代码，该代码使用`self.precision`。请注意，除非通过将`reinit`参数设置为`True`强制重新计算，否则初始化不会重新计算精度。这允许多种用例，包括独立设置`self.precision`、在需要时调用`init`（例如，在模型创建期间从外部调用），甚至多次调用它（这很快就会派上用场）：

```python
### Accuracy calculation for regression model
class Accuracy_Regression(Accuracy):

    def __init__(self):
        # Create precision property
        self.precision = None

    # Calculates precision value
    # based on passed in ground truth
    def init(self, y, reinit=False):
        if self.precision is None or reinit:
            self.precision = np.std(y) / 250

    # Compares predictions to the ground truth values
    def compare(self, predictions, y):
        return np.absolute(predictions - y) < self.precision
```

然后，我们可以像设置损失和优化器一样，在`Model`类的`set`方法中设置精度对象：

```python
### Model class
class Model:
    ...
    # Set loss, optimizer and accuracy
    def set(self, *, loss, optimizer, accuracy):
        self.loss = loss
        self.optimizer = optimizer
        self.accuracy = accuracy
```

然后，我们终于可以在完成前向传播的代码之后，将损失和精度计算添加到我们的模型中。请注意，我们还在`train`方法的开头使用`self.accuracy.init(y)`初始化了精度，如前所述，该方法可以被多次调用。对于回归精度，这将在第一次调用时触发一次精度计算。实现了损失和精度计算的`train`方法代码：

```python
### Model class
class Model:
    ...
    # Train the model
    def train(self, X, y, *, epochs=1, print_every=1):

        # Initialize accuracy object
        self.accuracy.init(y)

        # Main training loop
        for epoch in range(1, epochs+1):

            # Perform the forward pass
            output = self.forward(X)

            # Calculate loss
            data_loss, regularization_loss = \
                self.loss.calculate(output, y)
            loss = data_loss + regularization_loss

            # Get predictions and calculate an accuracy
            predictions = self.output_layer_activation.predictions(
                output)
            accuracy = self.accuracy.calculate(predictions, y)
```

最后，我们将添加对之前创建的方法`remember_trainable_layers`的调用，传入`Loss`类的对象，我们将在`finalize`方法中完成此操作（`self.loss.remember_trainable_layers(self.trainable_layers)`）。到目前为止完整的模型类代码：

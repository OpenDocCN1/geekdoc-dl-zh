
### 使用传入的数据集评估模型

```
def evaluate(self, X_val, y_val, *, batch_size=None):
```

此方法接收样本（`X_val`）、目标输出（`y_val`）和一个可选的批处理大小。首先，我们根据数据的长度和`batch_size`参数计算步数。这与`train`方法中的计算方式相同：

### 如果未设置批处理大小，则使用默认值

```
validation_steps = 1
```

### 计算步数

```
if batch_size is not None:
    validation_steps = len(X_val) // batch_size
    # 除法会向下取整。如果有一些剩余数据，
    # 但不是一个完整的批次，这将不会包含它
    # 添加`1`以包含这个不完整的小批次
    if validation_steps * batch_size < len(X_val):
        validation_steps += 1
```

然后，我们将从`Model`类的`train`方法中移动一段代码：

### Model类

```
class Model:
    ...
    def train(self, X, y, *, epochs=1, batch_size=None,
              print_every=1, validation_data=None):
        ...
        ...
        # 如果存在验证数据
        if validation_data is not None:
            # 重置损失和准确率对象中累积的值
            self.loss.new_pass()
            self.accuracy.new_pass()
            # 遍历步数
            for step in range(validation_steps):
                # 如果未设置批处理大小 -
                # 使用一步和完整数据集进行训练
                if batch_size is None:
                    batch_X = X_val
                    batch_y = y_val
                # 否则切片一个批次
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
            # 打印摘要
            print(f'validation, ' +
                  f'acc: {validation_accuracy:.3f}, ' +
                  f'loss: {validation_loss:.3f}')
```

我们将把这段代码，连同计算步数和重置累积损失和准确率的代码部分，移动到`evaluate`方法中，使其变为：

### 使用传入的数据集评估模型

```
def evaluate(self, X_val, y_val, *, batch_size=None):
    # 如果未设置批处理大小，则使用默认值
    validation_steps = 1
    # 计算步数
    if batch_size is not None:
        validation_steps = len(X_val) // batch_size
        # 除法会向下取整。如果有一些剩余数据，
        # 但不是一个完整的批次，这将不会包含它
        # 添加`1`以包含这个不完整的小批次
        if validation_steps * batch_size < len(X_val):
            validation_steps += 1
    # 重置损失和准确率对象中累积的值
    self.loss.new_pass()
    self.accuracy.new_pass()
    # 遍历步数
    for step in range(validation_steps):
        # 如果未设置批处理大小 -
        # 使用一步和完整数据集进行训练
        if batch_size is None:
            batch_X = X_val
            batch_y = y_val
        # 否则切片一个批次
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
            output)
        self.accuracy.calculate(predictions, batch_y)
    # 获取并打印验证损失和准确率
    validation_loss = self.loss.calculate_accumulated()
    validation_accuracy = self.accuracy.calculate_accumulated()
    # 打印摘要
    print(f'validation, ' +
          f'acc: {validation_accuracy:.3f}, ' +
          f'loss: {validation_loss:.3f}')
```

现在，在`Model`类的`train`方法中，原来那段代码所在的位置，我们可以调用新的`evaluate`方法：

### Model类

```
class Model:
    ...
    def train(self, X, y, *, epochs=1, batch_size=None,
              print_every=1, validation_data=None):
        ...
            ...
            # 如果存在验证数据
            if validation_data is not None:
```

### 评估模型：

```
self.evaluate(*validation_data,
              batch_size=batch_size)
```

如果你对`*validation_data`部分感到困惑，这个星号被称为**星号表达式**，它会将`validation_data`列表解包为单个值。下面是一个简单的示例来说明其工作原理：

```
a = (1, 2)

def test(n1, n2):
    print(n1, n2)

test(*a)
```

```
>>>
1 2
```

现在我们有了这个独立的`evaluate`方法，就可以在任何时候评估模型——无论是在训练过程中还是按需进行，只需传入验证或测试数据即可。首先，我们将像往常一样创建并训练一个模型：

### 创建数据集

```
X, y, X_test, y_test = create_data_mnist('fashion_mnist_images')
```

### 打乱训练数据集

```
keys = np.array(range(X.shape[0]))
np.random.shuffle(keys)
X = X[keys]
y = y[keys]
```

### 缩放和重塑样本

```
X = (X.reshape(X.shape[0], -1).astype(np.float32) - 127.5) / 127.5
X_test = (X_test.reshape(X_test.shape[0], -1).astype(np.float32) - 127.5) / 127.5
```

### 实例化模型

```
model = Model()
```

### 添加层

```
model.add(Layer_Dense(X.shape[1], 128))
model.add(Activation_ReLU())
model.add(Layer_Dense(128, 128))
model.add(Activation_ReLU())
model.add(Layer_Dense(128, 10))
model.add(Activation_Softmax())
```

### 设置损失、优化器和准确率对象

```
model.set(
    loss=Loss_CategoricalCrossentropy(),
    optimizer=Optimizer_Adam(decay=1e-3),
    accuracy=Accuracy_Categorical()
)
```

### 完成模型构建

```
model.finalize()
```

### 训练模型

```
model.train(X, y, validation_data=(X_test, y_test),
            epochs=10, batch_size=128, print_every=100)
```

然后我们可以添加评估代码。目前，除了用于验证的数据外，我们没有任何特定的测试数据，但我们可以暂时使用这些数据来测试此方法：

```
model.evaluate(X_test, y_test)
```

运行此代码，我们得到：

```
>>>
...
epoch: 10
step: 0, acc: 0.891, loss: 0.263 (data_loss: 0.263, reg_loss: 0.000), lr: 0.0001915341888527102
step: 100, acc: 0.883, loss: 0.257 (data_loss: 0.257, reg_loss: 0.000), lr: 0.00018793459875963167
step: 200, acc: 0.922, loss: 0.227 (data_loss: 0.227, reg_loss: 0.000), lr: 0.00018446781036709093
step: 300, acc: 0.898, loss: 0.282 (data_loss: 0.282, reg_loss: 0.000), lr: 0.00018112660749864155
step: 400, acc: 0.914, loss: 0.299 (data_loss: 0.299, reg_loss: 0.000), lr: 0.00017790428749332856
step: 468, acc: 0.917, loss: 0.192 (data_loss: 0.192, reg_loss: 0.000), lr: 0.00017577781683951485
training, acc: 0.894, loss: 0.291 (data_loss: 0.291, reg_loss: 0.000), lr: 0.00017577781683951485
validation, acc: 0.874, loss: 0.354
validation, acc: 0.874, loss: 0.354
```

验证准确率和损失在末尾重复了两次并显示相同的值，这是因为我们在训练过程中进行了验证，并在之后立即对相同的数据进行了评估。你通常会训练模型，调整其超参数，然后重新训练，如此反复，使用传入训练方法的训练和验证数据。然后，当你找到表现似乎最好的模型和超参数时，你将在测试数据上使用该模型，并在未来用于生产环境中的预测。

接下来，我们也可以在训练数据上运行评估：

```
model.evaluate(X, y)
```

运行此代码会打印：

```
>>>
validation, acc: 0.895, loss: 0.285
```

这里的“验证”意味着我们评估了模型，但我们使用的是训练数据。我们将此结果与刚刚在该数据上进行的训练结果进行比较：

```
training, acc: 0.894, loss: 0.291 (data_loss: 0.291, reg_loss: 0.000), lr: 0.00017577781683951485
```

你可能会注意到，尽管使用了相同的数据集，准确率和损失值之间仍存在一些差异。这种差异源于模型打印的是在训练周期内累积的准确率和损失，而模型仍在学习中；因此，平均准确率和损失与在最后一个训练周期后运行的训练数据评估结果不同。**在训练过程结束时对训练数据运行评估将返回最终的准确率和损失。**

在下一章中，我们将添加保存和加载模型的能力；我们还将构建一种检索和设置模型参数的方法。

![](img/885d87e9cbb51164026920c589da7cf5_598_0.png)

**补充材料：** [https://nnfs.io/ch20](https://nnfs.io/ch20)
本章代码、更多资源以及本章的勘误。

# 第 21 章

## 保存和加载模型及其参数

## 检索参数

在某些情况下，我们希望更仔细地查看模型参数，以检查是否存在死亡或爆炸的神经元。为了检索这些参数，我们将遍历可训练层，获取它们的参数，并将它们放入一个列表中。我们这里唯一的可训练层类型是*Dense*层。让我们为`Layer_Dense`类添加一个检索参数的方法：

### Dense Layer

```
class Layer_Dense:
    ...
    # 检索层参数
    def get_parameters(self):
        return self.weights, self.biases
```

在`Model`类中，我们将添加`get_parameters`方法，该方法将遍历模型的可训练层，运行它们的`get_parameters`方法，并将返回的权重和偏置附加到一个列表中：

### Model class

```
class Model:
    ...
    # 检索并返回可训练层的参数
    def get_parameters(self):
        # 创建一个参数列表
        parameters = []
        # 遍历可训练层并获取它们的参数
        for layer in self.trainable_layers:
            parameters.append(layer.get_parameters())
        # 返回列表
        return parameters
```

现在，在训练模型之后，我们可以通过运行以下命令来获取参数：

```
parameters = model.get_parameters()
```

例如：

### 创建数据集

```
X, y, X_test, y_test = create_data_mnist('fashion_mnist_images')
```

### 打乱训练数据集

```
keys = np.array(range(X.shape[0]))
np.random.shuffle(keys)
X = X[keys]
y = y[keys]
```

### 缩放和重塑样本

```
X = (X.reshape(X.shape[0], -1).astype(np.float32) - 127.5) / 127.5
```

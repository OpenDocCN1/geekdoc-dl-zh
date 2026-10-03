
### 分类模型的准确率计算

```python
class Accuracy_Categorical(Accuracy):

    # 无需初始化
    def init(self, y):
        pass

    # 将预测值与真实值进行比较
    def compare(self, predictions, y):
        if len(y.shape) == 2:
            y = np.argmax(y, axis=1)
        return predictions == y
```

### 回归模型的准确率计算

```python
class Accuracy_Regression(Accuracy):

    def __init__(self):
        # 创建精度属性
        self.precision = None

    # 根据传入的真实值
    # 计算精度值
    def init(self, y, reinit=False):
        if self.precision is None or reinit:
            self.precision = np.std(y) / 250

    # 将预测值与真实值进行比较
    def compare(self, predictions, y):
        return np.absolute(predictions - y) < self.precision
```

### 模型类

```python
class Model:

    def __init__(self):
        # 创建网络对象列表
        self.layers = []
        # Softmax分类器的输出对象
        self.softmax_classifier_output = None

    # 向模型添加对象
    def add(self, layer):
        self.layers.append(layer)

    # 设置损失函数、优化器和准确率计算
    def set(self, *, loss, optimizer, accuracy):
        self.loss = loss
        self.optimizer = optimizer
        self.accuracy = accuracy

    # 完成模型构建
    def finalize(self):

        # 创建并设置输入层
        self.input_layer = Layer_Input()

        # 统计所有对象数量
        layer_count = len(self.layers)

        # 初始化包含可训练层的列表：
        self.trainable_layers = []

        # 遍历对象
        for i in range(layer_count):

            # 如果是第一层，
            # 前一层对象就是输入层
            if i == 0:
                self.layers[i].prev = self.input_layer
                self.layers[i].next = self.layers[i+1]

            # 除第一层和最后一层外的所有层
            elif i < layer_count - 1:
                self.layers[i].prev = self.layers[i-1]
                self.layers[i].next = self.layers[i+1]

            # 最后一层 - 下一个对象是损失函数
            # 同时保存最后一个对象的引用
            # 其输出即为模型的输出
            else:
                self.layers[i].prev = self.layers[i-1]
                self.layers[i].next = self.loss
                self.output_layer_activation = self.layers[i]

            # 如果层包含名为"weights"的属性，
            # 则它是一个可训练层 -
            # 将其添加到可训练层列表中
            # 我们不需要检查偏置项 -
            # 检查权重就足够了
            if hasattr(self.layers[i], 'weights'):
                self.trainable_layers.append(self.layers[i])

        # 使用可训练层更新损失对象
        self.loss.remember_trainable_layers(
            self.trainable_layers
        )

        # 如果输出激活函数是Softmax且
        # 损失函数是分类交叉熵，
        # 则创建一个组合激活函数
        # 和损失函数的对象，其中包含
        # 更快的梯度计算
        if isinstance(self.layers[-1], Activation_Softmax) and \
            isinstance(self.loss, Loss_CategoricalCrossentropy):
            # 创建组合激活函数
            # 和损失函数的对象
            self.softmax_classifier_output = \
                Activation_Softmax_Loss_CategoricalCrossentropy()

    # 训练模型
    def train(self, X, y, *, epochs=1, batch_size=None,
              print_every=1, validation_data=None):

        # 初始化准确率计算对象
        self.accuracy.init(y)

        # 如果未设置批大小，则使用默认值
        train_steps = 1

        # 如果传入了验证数据，
        # 同时设置验证的默认步数
        if validation_data is not None:
            validation_steps = 1

            # 为了更好的可读性
            X_val, y_val = validation_data

        # 计算步数
        if batch_size is not None:
            train_steps = len(X) // batch_size
            # 除法会向下取整。如果有剩余数据
            # 但不足一个完整批次，这将不会包含它
            # 加上`1`以包含这个不完整的批次
            if train_steps * batch_size < len(X):
                train_steps += 1

            if validation_data is not None:
                validation_steps = len(X_val) // batch_size
                # 除法会向下取整。如果有剩余数据
                # 但不足一个完整批次，这将不会包含它
                # 加上`1`以包含这个不完整的批次
                if validation_steps * batch_size < len(X_val):
                    validation_steps += 1

        # 主训练循环
        for epoch in range(1, epochs+1):

            # 打印轮次编号
            print(f'epoch: {epoch}')

            # 重置损失和准确率对象中的累积值
            self.loss.new_pass()
            self.accuracy.new_pass()

            # 遍历步数
            for step in range(train_steps):

                # 如果未设置批大小 -
                # 使用一步和完整数据集进行训练
                if batch_size is None:
                    batch_X = X
                    batch_y = y

                # 否则切片一个批次
                else:
                    batch_X = X[step*batch_size:(step+1)*batch_size]
                    batch_y = y[step*batch_size:(step+1)*batch_size]

                # 执行前向传播
                output = self.forward(batch_X, training=True)

                # 计算损失
                data_loss, regularization_loss = \
                    self.loss.calculate(output, batch_y,
                                       include_regularization=True)
                loss = data_loss + regularization_loss

                # 获取预测值并计算准确率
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

            # 如果有验证数据
            if validation_data is not None:

                # 重置损失和准确率对象中的累积值
                self.loss.new_pass()
                self.accuracy.new_pass()

                # 遍历步数
                for step in range(validation_steps):

                    # 如果未设置批大小 -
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

                    # 获取预测值并计算准确率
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

    # 执行前向传播
    def forward(self, X, training):

        # 在输入层上调用前向方法
        # 这将设置"prev"对象中第一层所期望的输出属性
        self.input_layer.forward(X, training)

        # 在链中的每个对象上调用前向方法
        # 将前一个对象的输出作为参数传递
        for layer in self.layers:
            layer.forward(layer.prev.output, training)

        # "layer"现在是列表中的最后一个对象，
        # 返回其输出
        return layer.output
```

### 执行反向传播

```python
def backward(self, output, y):

    # 如果是softmax分类器
    if self.softmax_classifier_output is not None:
        # 首先调用组合激活/损失函数的
        # backward方法
        # 这将设置dinputs属性
        self.softmax_classifier_output.backward(output, y)

        # 由于我们不会调用最后一层（即Softmax激活层）
        # 的backward方法
        # 因为我们使用了组合的激活/损失函数对象，
        # 所以让我们在这个对象中设置dinputs
        self.layers[-1].dinputs = \
            self.softmax_classifier_output.dinputs

        # 以反向顺序遍历除最后一层外的所有对象，
        # 并将dinputs作为参数传递，
        # 调用backward方法
        for layer in reversed(self.layers[:-1]):
            layer.backward(layer.next.dinputs)

        return

    # 首先调用损失函数的backward方法
    # 这将设置dinputs属性，最后一层
    # 稍后将尝试访问该属性
    self.loss.backward(output, y)

    # 以反向顺序遍历所有对象，
    # 并将dinputs作为参数传递，
    # 调用backward方法
    for layer in reversed(self.layers):
        layer.backward(layer.next.dinputs)
```

### 加载MNIST数据集

```python
def load_mnist_dataset(dataset, path):

    # 扫描所有目录并创建标签列表
    labels = os.listdir(os.path.join(path, dataset))

    # 创建样本和标签的列表
    X = []
    y = []

    # 对于每个标签文件夹
    for label in labels:
        # 并且对于给定文件夹中的每个图像
        for file in os.listdir(os.path.join(path, dataset, label)):
            # 读取图像
            image = cv2.imread(
                os.path.join(path, dataset, label, file),
                cv2.IMREAD_UNCHANGED)

            # 将其及其标签添加到列表中
            X.append(image)
            y.append(label)

    # 将数据转换为适当的numpy数组并返回
    return np.array(X), np.array(y).astype('uint8')
```

### MNIST数据集（训练集 + 测试集）

```python
def create_data_mnist(path):

    # 分别加载两个数据集
    X, y = load_mnist_dataset('train', path)
    X_test, y_test = load_mnist_dataset('test', path)

    # 并返回所有数据
    return X, y, X_test, y_test
```

### 创建数据集

```python
X, y, X_test, y_test = create_data_mnist('fashion_mnist_images')
```

### 打乱训练数据集

```python
keys = np.array(range(X.shape[0]))
np.random.shuffle(keys)
X = X[keys]
y = y[keys]
```

### 缩放和重塑样本

```python
X = (X.reshape(X.shape[0], -1).astype(np.float32) - 127.5) / 127.5
X_test = (X_test.reshape(X_test.shape[0], -1).astype(np.float32) - 127.5) / 127.5
```

### 实例化模型

```python
model = Model()
```

### 添加层

```python
model.add(Layer_Dense(X.shape[1], 128))
model.add(Activation_ReLU())
model.add(Layer_Dense(128, 128))
model.add(Activation_ReLU())
model.add(Layer_Dense(128, 10))
model.add(Activation_Softmax())
```

### 设置损失函数、优化器和准确率对象

```python
model.set(
    loss=Loss_CategoricalCrossentropy(),
    optimizer=Optimizer_Adam(decay=1e-4),
    accuracy=Accuracy_Categorical()
)
```

### 完成模型构建

```python
model.finalize()
```

### 训练模型

```python
model.train(X, y, validation_data=(X_test, y_test),
            epochs=10, batch_size=128, print_every=100)
```

![](img/885d87e9cbb51164026920c589da7cf5_591_0.png)

**补充材料：** [https://nnfs.io/ch19](https://nnfs.io/ch19)
本章的代码、更多资源和勘误。

# 第20章

## 模型评估

在第11章《测试或样本外数据》中，我们介绍了验证数据和测试数据之间的区别。到目前为止，我们的模型在训练过程中进行了验证，但目前还没有很好的方法来对数据进行测试或执行预测。首先，我们将向`Model`类添加一个新的`evaluate`方法：

```python
```

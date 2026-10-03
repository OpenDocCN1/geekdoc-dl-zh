
```python
model = tf.keras.Sequential([
    tf.keras.layers.Conv2D(32, kernel_size=(3, 3),
        activation='relu',
        kernel_initializer='glorot_uniform', padding='same',
        input_shape=(32, 32, 3)),
    tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
    tf.keras.layers.Conv2D(64, kernel_size=(3, 3),
        activation='relu',
        kernel_initializer='glorot_uniform', padding='same'),
    tf.keras.layers.MaxPooling2D(pool_size=(2, 2)),
    tf.keras.layers.Flatten(),
    tf.keras.layers.Dense(256,
        activation='relu', kernel_initializer='glorot_uniform'),
    tf.keras.layers.Dense(10, activation='softmax',
        name='custom_class')
])
model.build([None, 32, 32, 3])
```

现在，编译模型以确保其设置正确：

```python
model.compile(
    loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
    optimizer='adam',
    metrics=['accuracy'])
```

接下来，指定 TensorFlow 在每个检查点保存模型的文件夹名称。通常，你会多次重新运行训练程序，你可能会发现每次创建一个唯一的文件夹名称很繁琐。一种简单且常用的方法是在模型名称后附加一个时间戳：

```python
MODEL_NAME = 'myCIFAR10-{}'.format(datetime.now().strftime("%Y%m%d-%H%M%S"))
print(MODEL_NAME)
```

前面的命令生成一个类似 `myCIFAR10-20210123-212138` 的名称。你可以将此名称用于检查点目录：

```python
checkpoint_dir = './' + MODEL_NAME
checkpoint_prefix = os.path.join(checkpoint_dir, "ckpt-{epoch}")
print(checkpoint_prefix)
```

前面的命令指定目录路径为 `./myCIFAR10-20210123-212138/ckpt-{epoch}`。此目录位于当前目录的下一级。`{epoch}` 将在训练期间被编码为训练周期编号。现在定义 `myCheckPoint` 对象：

```python
myCheckPoint = tf.keras.callbacks.ModelCheckpoint(
    filepath=checkpoint_prefix,
    monitor='val_accuracy',
    mode='max')
```

在这里，你指定了 TensorFlow 在每个训练周期保存模型的文件路径。你还将其设置为监控验证准确率。

当你使用回调启动训练过程时，回调将期望一个 Python 列表。因此，让我们将 `myCheckPoint` 对象放入一个 Python 列表中：

```python
myCallbacks = [
    myCheckPoint
]
```

现在启动训练过程。此命令将整个模型训练历史记录分配给对象 `hist`，它是一个 Python 字典：

```python
hist = model.fit(
    train_dataset,
    epochs=12,
    steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS,
    callbacks=myCallbacks).history
```

你可以使用命令 `hist['val_accuracy']` 查看从第一个训练周期到最后一个训练周期的交叉验证准确率。显示内容应如下所示：

```
[0.47200000286102295,
 0.5680000185966492,
 0.6000000238418579,
 0.5899999737739563,
 0.6119999885559082,
 0.6019999880926514,
 0.6100000143051147,
 0.6380000114440918,
 0.6100000143051147,
 0.5699999928474426,
 0.5619999766349792,
 0.5960000157356262]
```

在这种情况下，交叉验证准确率在几个训练周期内有所提高，然后逐渐下降。这种下降是过拟合的典型迹象。这里最好的模型是具有最高验证准确率（数组中的最高值）的模型。要确定其在数组中的位置（或索引），请使用以下代码：

```python
max_value = max(hist['val_accuracy'])
max_index = hist['val_accuracy'].index(max_value)
print('Best epoch: ', max_index + 1)
```

记得在 `max_index` 上加 1，因为训练周期从 1 开始，而不是从 0 开始（与 NumPy 数组索引不同）。输出为：

```
Best epoch: 8
```

接下来，通过在你的 Jupyter Notebook 单元格中运行以下 Linux 命令来查看检查点目录：

```bash
!ls -lrt ./cifar10_training_checkpoints
```

你将看到此目录的内容（如图 7-1 所示）：

```
total 48
drwxr-xr-x 4 root root 4096 Jan 14 01:56 ckpt_1
drwxr-xr-x 4 root root 4096 Jan 14 01:56 ckpt_2
drwxr-xr-x 4 root root 4096 Jan 14 01:56 ckpt_3
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_4
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_5
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_6
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_7
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_8
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_9
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_10
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_11
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_12
```

图 7-1. 在每个检查点保存的模型

你可以重新运行此命令并指定一个特定的目录，以查看特定训练周期构建的模型（如图 7-2 所示）：

```bash
!ls -lrt ./cifar10_training_checkpoints/ckpt_8
```

```
total 136
drwxr-xr-x 2 root root 4096 Jan 14 01:57 variables
drwxr-xr-x 2 root root 4096 Jan 14 01:57 assets
-rw-r--r-- 1 root root 127273 Jan 14 01:57 saved_model.pb
```

图 7-2. 在检查点 8 保存的模型文件

到目前为止，你已经了解了如何使用 `CheckPoint` 在每个训练周期保存模型。如果你希望只保存最佳模型，请指定 `save_best_only = True`：

```python
best_only_checkpoint_dir = './best_only_cifar10_training_checkpoints'
best_only_checkpoint_prefix = os.path.join(best_only_checkpoint_dir, "ckpt_{epoch}")
bestCheckPoint = tf.keras.callbacks.ModelCheckpoint(
    filepath=best_only_checkpoint_prefix,
    monitor='val_accuracy',
    mode='max',
    save_best_only=True)
```

然后将 `bestCheckPoint` 放入回调列表中：

```python
bestCallbacks = [
    bestCheckPoint
]
```

之后，你可以启动训练过程：

```python
best_hist = model.fit(
    train_dataset,
    epochs=12,
    steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS,
    callbacks=bestCallbacks).history
```

在这次训练中，`bestCallbacks` 不会保存所有检查点，而是仅在模型的验证准确率优于前一个 epoch 时才保存模型。`save_best_only` 选项让你在第一个 epoch 之后，*仅*在你选择的模型指标（由 `monitor` 指定）有增量改进时才保存检查点，这样最后保存的检查点就是最佳模型。

要查看你保存的内容，请在 Jupyter Notebook 单元格中运行以下命令：

```bash
!ls -lrt ./best_only_cifar10_training_checkpoints
```

验证准确率有增量改进的已保存模型如图 7-3 所示。

```
total 12
drwxr-xr-x 4 root root 4096 Jan 14 01:57 ckpt_1
drwxr-xr-x 4 root root 4096 Jan 14 01:58 ckpt_3
drwxr-xr-x 4 root root 4096 Jan 14 01:58 ckpt_9
```

图 7-3. 将 `save_best_only` 设置为 True 时保存的模型

第一个 epoch 的模型总是会被保存。在第三个 epoch，模型在验证准确率上有所提升，因此第三个检查点模型被保存。训练继续进行。在第九个 epoch，验证准确率再次提升，因此第九个检查点模型是最后一个被保存的目录。训练持续到第 12 个 epoch，期间验证准确率没有进一步的增量改进。这意味着第九个检查点目录包含了具有最佳验证准确率的模型。

现在你已经熟悉了 `ModelCheckpoint`，让我们来研究另一个回调对象：`EarlyStopping`。

### EarlyStopping

`EarlyStopping` 回调对象使你能够在训练达到最终 epoch 之前停止训练过程。通常，如果模型没有改进，你会这样做以节省训练时间。

该对象允许你指定一个模型指标——例如验证准确率——并在所有 epoch 中进行监控。如果指定的指标在一定数量的 epoch 后没有改善，训练将停止。

要定义一个 `EarlyStopping` 对象，请使用以下命令：

```python
myEarlyStop = tf.keras.callbacks.EarlyStopping(
    monitor='val_accuracy',
    patience=4)
```

在这种情况下，你在每个 epoch 监控验证准确率。你将 `patience` 参数设置为 4，这意味着如果验证准确率在四个 epoch 内没有改善，训练将停止。

#### 提示

要了解更多自定义提前停止的方法，请参阅 [TensorFlow 2 文档](https://www.tensorflow.org/)。

要在回调中使用 `ModelCheckpoint` 对象实现提前停止，你需要将其放入一个列表中：

```python
myCallbacks = [
    myCheckPoint,
    myEarlyStop
]
```

训练过程相同，但你需要指定 `callbacks=myCallbacks`：

```python
hist = model.fit(
    train_dataset,
    epochs=20,
    steps_per_epoch=STEPS_PER_EPOCH,
    validation_data=validation_dataset,
    validation_steps=VALIDATION_STEPS,
    callbacks=myCallbacks).history
```

一旦你启动上述训练命令，输出应类似于图 7-4。

![](img/65a89c7922a35e12a25eb7e7a4621cca_154_0.png)

图 7-4. 训练过程中的提前停止

在图 7-4 所示的训练中，最佳验证准确率出现在第 15 个 epoch，值为 0.7220。在接下来的四个 epoch 中，验证准确率没有超过该值，因此训练在第 19 个 epoch 后停止。

## 总结

虽然 `ModelCheckpoint` 类允许你设置条件或节奏在训练期间保存模型，但 `EarlyStopping` 类允许你在模型对你选择的指标没有显示出改进时提前终止训练。这些类被指定在一个 Python 列表中，该列表作为回调传递给训练过程。

还有许多其他函数可用于监控训练进度（参见 `tf.keras.callbacks.Callback` 和 Keras Callbacks API），但 `ModelCheckpoint` 和 `EarlyStopping` 是最常用的两个。

本章的其余部分将深入探讨名为 TensorBoard 的流行回调类，它提供了训练进度和结果的可视化表示。

## TensorBoard

如果你希望可视化你的模型和训练过程，TensorBoard 是适合你的工具。TensorBoard 提供了模型参数和指标从训练开始到结束如何演变的可视化表示。它通常用于跟踪训练周期中的模型准确率。它还可以让你看到每个模型层中权重和偏差的演变。就像 `ModelCheckpoint` 和 `EarlyStopping` 一样，TensorBoard 通过回调模块应用于训练过程。你创建一个代表 TensorBoard 的对象，然后将该对象作为回调列表的成员传递。

让我们尝试构建一个对 CIFAR-10 图像进行分类的模型。像往常一样，首先导入库，加载 CIFAR-10 图像，并将像素值归一化到 0 到 1 的范围：

```python
import tensorflow as tf
from tensorflow.keras import datasets, layers, models
import numpy as np
import matplotlib.pyplot as plt
import os
from datetime import datetime

(train_images, train_labels), (test_images, test_labels) = datasets.cifar10.load_data()
train_images, test_images = train_images / 255.0, test_images / 255.0
```

定义你的纯文本标签：

```python
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
               'deer', 'dog', 'frog', 'horse', 'ship', 'truck']
```

现在将图像转换为数据集：

```python
validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500], test_labels[:500]))
test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:], test_labels[500:]))
train_dataset = tf.data.Dataset.from_tensor_slices(
    (train_images, train_labels))
```

然后确定训练、验证和测试分区的数据大小：

```python
train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)

validation_dataset_size = len(list(validation_dataset.as_numpy_iterator()))
print('Validation data sample size: ', validation_dataset_size)

test_dataset_size = len(list(test_dataset.as_numpy_iterator()))
print('Test data sample size: ', test_dataset_size)
```

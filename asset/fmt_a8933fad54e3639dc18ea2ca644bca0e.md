
使用自定义训练循环，你将失去`fit`函数的便利性；相反，你必须编写代码来协调训练过程。假设你想监控一个 epoch 内模型参数每个步骤的准确性。你可以重用第 111 页“构建模型”中的模型对象（`model`）。

## 创建循环的元素

首先，创建优化器和损失函数对象：

```
optimizer = tf.keras.optimizers.SGD(
    learning_rate=0.1,
    momentum=0.9)
loss_fn = tf.keras.losses.SparseCategoricalCrossentropy(
    from_logits=True)
```

然后创建表示模型指标的对象：

```
train_acc_metric = tf.keras.metrics.SparseCategoricalAccuracy()
val_acc_metric = tf.keras.metrics.SparseCategoricalAccuracy()
```

此代码创建了两个用于模型准确性的对象：一个用于训练数据，一个用于验证数据。使用`SparseCategoricalAccuracy`函数是因为输出是一个计算预测与标签匹配频率的指标。

然后，对于训练，你需要创建一个函数：

```
@tf.function
def train_step(train_data, train_label):
    with tf.GradientTape() as tape:
        logits = model(train_data, training=True)
        loss_value = loss_fn(train_label, logits)
    grads = tape.gradient(loss_value, model.trainable_weights)
    optimizer.apply_gradients(zip(grads, model.trainable_weights))
    train_acc_metric.update_state(train_label, logits)
    return loss_value
```

在前面的代码中，`@tf.function`是一个 Python 装饰器，它将一个以张量作为输入的函数转换。它有助于加速函数的执行。此函数还包括一个新对象`tf.GradientTape`。在此作用域内，TensorFlow 执行

## 在自定义训练循环中整合各元素

现在你已经掌握了所有组件，可以开始创建自定义训练循环了。以下是通用流程：

1. 使用`for`循环遍历每个训练周期（epoch）。
2. 在每个周期内，使用另一个`for`循环遍历数据集中的每个批次（batch）。
3. 在每个批次中，开启一个`GradientTape`对象作用域。
4. 在该作用域内，计算损失函数。
5. 在作用域外，获取模型权重的梯度。
6. 使用优化器根据梯度值更新模型权重。

以下是自定义训练循环的代码片段：

```python
import time

epochs = 2
for epoch in range(epochs):
    print("\nStarting epoch %d" % (epoch,))
    start_time = time.time()

    # Iterate dataset batches
    for step, (x_batch_train, y_batch_train) in enumerate(train_dataset):
        loss_value = train_step(x_batch_train, y_batch_train)

        # In every 100 batches, log results.
        if step % 100 == 0:
            print(
                "Training loss (for one batch) at step %d: %.4f"
                % (step, float(loss_value))
            )
    print("Sample processed so far: %d samples" %
          ((step + 1) * TRAIN_BATCH_SIZE))

    # Show accuracy metrics after each epoch is completed
    train_accuracy = train_acc_metric.result()
    print("Training accuracy over epoch: %.4f" %
          (float(train_accuracy),))

    # Reset training metrics before next epoch starts
    train_acc_metric.reset_states()

    # Test with validation data at end of each epoch
    for x_batch_val, y_batch_val in validation_dataset:
        test_step(x_batch_val, y_batch_val)

    val_accuracy = val_acc_metric.result()
    val_acc_metric.reset_states()
    print("Validation accuracy: %.4f" % (float(val_accuracy),))
    print("Time taken: %.2fs" % (time.time() - start_time))
```

图 6-8 展示了自定义训练循环执行的典型输出。

```
Starting epoch 0
Training loss (for one batch) at step 0: 1.7271
Sample processed so far: 200 samples
Training loss (for one batch) at step 100: 1.7481
Sample processed so far: 20200 samples
Training loss (for one batch) at step 200: 1.7973
Sample processed so far: 40200 samples
Training accuracy over epoch: 0.6968
Validation accuracy: 0.6200
Time taken: 78.21s

Starting epoch 1
Training loss (for one batch) at step 0: 1.7332
Sample processed so far: 200 samples
Training loss (for one batch) at step 100: 1.7569
Sample processed so far: 20200 samples
Training loss (for one batch) at step 200: 1.7648
Sample processed so far: 40200 samples
Training accuracy over epoch: 0.7028
Validation accuracy: 0.6240
Time taken: 77.63s
```

图 6-8. 执行自定义训练循环的输出

如你所见，在每处理完 200 个样本的批次后，训练循环会计算并显示损失函数的值，让你能微观地观察训练过程内部的情况。如果你需要这种可见性，构建自己的自定义训练循环就能提供。只需知道，这比使用`fit`函数便捷的内置训练循环需要付出多得多的努力。

## 总结

在本章中，你学习了如何在 TensorFlow 中使用符号式（symbolic）和命令式（imperative）API 构建深度学习模型。通常，两者都能实现相同的架构，尤其是当数据从输入到输出呈直线流动时（即没有反馈或多输入）。你可能会看到使用命令式 API 实现的具有复杂架构和定制化实现的模型。请选择适合你情况、便捷性和可读性的 API。

无论你选择哪种方式，你都将使用内置的`fit`函数以相同的方式训练模型。`fit`函数执行内置训练循环，让你无需担心如何实际编排训练过程。诸如计算损失函数、将模型输出与真实标签进行比较以及使用梯度值更新模型参数等细节，都会在幕后为你完成。你将看到的是每个周期结束时的结果：模型在训练数据和交叉验证数据上的准确率。

如果你需要微观地观察周期内部的情况，例如模型在每个训练数据批次上的准确率，那么你需要编写自己的训练循环，这是一个相当费力的过程。

在下一章中，你将看到模型训练过程中提供的其他选项，它们提供了更大的灵活性，而无需经历自定义训练循环的复杂编码过程。

# 第 7 章

## 监控训练过程

在上一章中，你学习了如何启动模型训练过程。在本章中，我们将讨论训练过程本身。

我在本书中使用了相当直接的例子来帮助你掌握每个概念。然而，当你在 TensorFlow 中运行真实的训练过程时，情况可能会更复杂。例如，当问题出现时，你需要思考如何确定模型是否对训练数据*过拟合*。（过拟合发生在模型学习并记忆训练数据及其噪声过于深入，以至于对其学习新数据的能力产生负面影响时。）如果是这样，你需要设置交叉验证。如果不是，你可以采取措施防止过拟合。

训练过程中经常出现的其他问题包括：

- 在训练过程中，我应该多久保存一次模型？
- 在过拟合发生之前，我应该如何确定哪个周期给出了最佳模型？
- 如何跟踪模型性能？
- 如果模型没有改善或过拟合，我可以停止训练吗？
- 有没有办法可视化模型训练过程？

TensorFlow 提供了一种非常简单的方法来解决这些问题：回调函数（callback functions）。在本章中，你将学习如何在监控训练过程时快速使用回调函数。本章前半部分讨论`ModelCheckpoint`和`EarlyStopping`，后半部分重点介绍`TensorBoard`，并展示几种调用`TensorBoard`并将其用于可视化的技巧。

## 回调对象

TensorFlow *回调对象*是一个可以执行`tf.keras`提供的一组内置函数的对象。当训练过程中发生某些事件时，回调对象将执行特定的代码或函数。

使用回调是可选的，因此你不需要实现任何回调对象来训练模型。我们将介绍三个最常用的类：`ModelCheckpoint`、`EarlyStopping`和`TensorBoard`。¹

### ModelCheckpoint

`ModelCheckpoint`类使你能够在训练过程中定期保存模型。默认情况下，在每个训练周期结束时，模型权重和偏置会被最终确定并保存为权重文件。通常，当你启动训练过程时，模型会从该周期的训练数据中学习并更新权重和偏置，这些权重和偏置会保存在你开始训练过程前指定的目录中。然而，有时你可能希望仅在模型满足特定条件时才保存它。

> ¹ 另外两个常见且有用的函数（此处未涵盖）是`LearningRateScheduler`和`CSVLogger`。

相较于前一个训练周期有所改进，因此最后保存的模型始终是最佳模型。为此，你可以使用`ModelCheckpoint`类。在本节中，你将看到如何在模型训练过程中利用这个类。

让我们使用第6章中用过的 CIFAR-10 图像分类数据集来尝试一下。和往常一样，我们首先导入必要的库，然后读取 CIFAR-10 数据：

```python
import tensorflow as tf
from tensorflow.keras import datasets, layers, models
import numpy as np
import matplotlib.pylab as plt
import os
from datetime import datetime

(train_images, train_labels), (test_images, test_labels) = datasets.cifar10.load_data()
```

首先，将图像中的像素值归一化到 0 到 1 的范围内：

```python
train_images, test_images = train_images / 255.0, test_images / 255.0
```

此数据集中的图像标签由整数组成。使用 NumPy 命令验证这一点：

```python
np.unique(train_labels)
```

这显示的值为：

```
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], dtype=uint8)
```

现在你可以将这些整数映射到纯文本标签。这里的标签（由 Alex Krizhevsky、Vinod Nair 和 Geoffrey Hinton 提供）按字母顺序排列。因此，airplane 映射到`train_labels`中的值 0，而 truck 映射到 9：

```python
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
               'deer', 'dog', 'frog', 'horse', 'ship', 'truck']
```

由于`test_images`有一个单独的分区，因此从`test_images`中提取前 500 张图像用于交叉验证，并将其命名为`validation_images`。你将使用剩余的图像进行测试。

为了更有效地利用计算资源，将`test_images`图像和标签从其原生 NumPy 数组格式转换为数据集格式：

```python
validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500], test_labels[:500]))

test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:], test_labels[500:]))

train_dataset = tf.data.Dataset.from_tensor_slices(
    (train_images, train_labels))
```

执行这些命令后，你应该拥有三个数据集中的所有图像：一个训练数据集（`train_dataset`）、一个验证数据集（`validation_dataset`）和一个测试数据集（`test_dataset`）。

了解这些数据集的大小会很有帮助。要查找 TensorFlow 数据集的样本大小，请将其转换为列表，然后使用`len`函数查找列表的长度：

```python
train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)

validation_dataset_size = len(list(validation_dataset.as_numpy_iterator()))
print('Validation data sample size: ', validation_dataset_size)

test_dataset_size = len(list(test_dataset.as_numpy_iterator()))
print('Test data sample size: ', test_dataset_size)
```

你可以预期得到以下结果：

```
Training data sample size:  50000
Validation data sample size:  500
Test data sample size:  9500
```

接下来，对三个数据集进行打乱和批处理：

```python
TRAIN_BATCH_SIZE = 128
train_dataset = train_dataset.shuffle(50000).batch(
    TRAIN_BATCH_SIZE,
    drop_remainder=True)

validation_dataset = validation_dataset.batch(validation_dataset_size)
test_dataset = test_dataset.batch(test_dataset_size)
```

请注意，`train_dataset`将被分成多个批次。每个批次将包含`TRAIN_BATCH_SIZE`个样本（在本例中为 128）。每个训练批次在训练过程中被馈送到模型，以实现对权重和偏置的增量更新。无需为验证和测试创建多个批次。这些将作为一个批次使用，但仅用于记录指标和测试的目的。

接下来，指定更新权重和进行验证的频率：

```python
STEPS_PER_EPOCH = train_dataset_size // TRAIN_BATCH_SIZE
VALIDATION_STEPS = 1
```

前面的代码意味着，在模型看到由`STEPS_PER_EPOCH`指定的训练数据批次数量后，就该使用验证数据集（作为一个批次）来测试模型了。

为此，你将首先定义模型架构：

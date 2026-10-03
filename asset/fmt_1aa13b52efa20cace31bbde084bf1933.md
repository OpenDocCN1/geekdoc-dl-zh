
那么，为什么二等舱和三等舱男性乘客的假阳性率为 0？让我们看看`test_df`中的实际结果来理解原因。执行以下命令选择二等舱的男性乘客：

```
sel_df = test_df[(test_df['sex'] == 'male') & (test_df['class'] == 'Second')]
```

然后显示`sel_df`：

```
sel_df
```

图 10-5 显示了所有二等舱男性乘客的结果列表。让我们用它来寻找假阳性。在这个群体中，是否有任何未幸存（即“survived”列显示为 0）的乘客，其模型预测概率大于阈值（0.5）？没有。因此，公平性指标指出假阳性率为 0。

| predicted | survived | sex | age | n_siblings_spouses | parch | fare | class | deck | embark_town | alone |
|---|---|---|---|---|---|---|---|---|---|---|
| 0.060136 | 0 | male | 28.00 | 0 | 0 | 0.0000 | Second | unknown | Southampton | y |
| 0.218701 | 0 | male | 54.00 | 1 | 0 | 26.0000 | Second | unknown | Southampton | n |
| 0.867168 | 1 | male | 1.00 | 0 | 2 | 37.0042 | Second | unknown | Cherbourg | n |
| 0.270551 | 0 | male | 24.00 | 0 | 0 | 10.5000 | Second | unknown | Southampton | y |
| 0.673106 | 1 | male | 0.83 | 1 | 1 | 18.7500 | Second | unknown | Southampton | n |
| 0.335883 | 1 | male | 34.00 | 0 | 0 | 13.0000 | Second | D | Southampton | y |
| 0.200719 | 0 | male | 29.00 | 0 | 0 | 10.5000 | Second | unknown | Southampton | y |
| 0.182209 | 0 | male | 42.00 | 0 | 0 | 13.0000 | Second | unknown | Southampton | y |
| 0.258147 | 0 | male | 21.00 | 1 | 0 | 11.5000 | Second | unknown | Southampton | n |
| 0.182209 | 1 | male | 42.00 | 0 | 0 | 13.0000 | Second | unknown | Southampton | y |
| 0.200848 | 0 | male | 34.00 | 0 | 0 | 13.0000 | Second | unknown | Southampton | y |
| 0.332330 | 0 | male | 18.00 | 0 | 0 | 11.5000 | Second | unknown | Southampton | y |
| 0.322336 | 0 | male | 23.00 | 0 | 0 | 13.0000 | Second | unknown | Southampton | y |

图 10-5. 泰坦尼克号测试数据集中的二等舱男性乘客

你可能注意到，一些二等舱男性乘客确实幸存了，但模型预测他们的生存概率低于 0.5 的阈值。这些被称为假阴性案例：他们实际上幸存了，但模型预测他们没有。简而言之，他们战胜了概率！因此，让我们取消选中假阳性指标，选中我们的假阴性指标，看看它在不同性别和等级组合中的表现（参见图 10-6）。

如图 10-6 所示，在当前 0.5 的阈值下，二等舱和三等舱的男性和男孩具有非常高的假阴性率。

## 超参数调优

*超参数*是用于控制模型训练过程的值或属性。其核心思想是，你希望使用这些值的不同组合来训练模型，并确定最佳组合。要知道哪种组合最好，唯一的方法就是尝试这些值，因此你需要一种高效的方式来遍历所有组合，并将选择范围缩小到最佳组合。超参数通常应用于模型架构，例如深度学习神经网络中全连接层的节点数量。超参数也可以应用于训练流程，例如在训练过程中执行反向传播（你已在第8章学过）的优化器。它们还可以应用于*学习率*，该参数指定了你希望通过权重和偏置的增量变化来更新模型的程度，这反过来决定了反向传播在训练期间更新权重和偏置的步长大小。综上所述，超参数可以是数值型的（节点数量、学习率）或非数值型的（优化器名称）。

截至TensorFlow 2.4.1版本，Keras Tuner库尚未包含在标准发行版中。这意味着你需要单独安装它。你可以在命令终端或Google Colab笔记本中运行以下安装语句：

```
pip install keras-tuner
```

如果在Jupyter Notebook单元格中运行，请使用以下版本：

```
!pip install keras-tuner
```

感叹号（`!`）告诉Notebook单元格将此行解释为命令，而非Python代码。

安装完成后，你可以像往常一样导入它。请注意，虽然库名称在安装时使用连字符，但在导入语句中不使用连字符：

```
import kerastuner as kt
```

从Keras Tuner的角度来看，超参数有三种数据类型：整数、项目选择（离散值或对象的列表）和浮点数。

### 整数列表作为超参数

通过示例更容易理解如何使用Keras Tuner。假设你想尝试全连接层中不同数量的节点。首先定义可能的节点数，然后将该列表传递给全连接层的定义：

```
hp_node_count = hp.Int('units', min_value = 16, max_value = 32,
step = 8)
tf.keras.layers.Dense(units = hp_node_count, activation = 'relu')
```

在前面的代码中，`hp.Int`定义了一个别名：`hp_node_count`。此别名包含一个整数列表（16、24和32），你将其作为`units`传递给`Dense`层。你的目标是查看哪个数字效果最好。

### 项目选择作为超参数

设置超参数的另一种方法是将所有选项作为离散项目或选择放入列表中。这通过`hp.Choice`函数实现：

```
hp_units = hp.Choice('units', values = [16, 18, 21])
```

以下是指定激活函数名称的示例：

```
hp_activation = hp.Choice('dense_activation',
                        values=['relu', 'tanh', 'sigmoid'])
```

### 浮点值作为超参数

在许多情况下，你会希望尝试训练流程中不同的小数值。如果你想为优化器选择学习率，这非常常见。为此，请使用以下命令：

```
hp_learning_rate = hp.Float('learning_rate',
                          min_value = 1e-4,
                          max_value = 1e-2,
                          step = 1e-3)
optimizer=tf.keras.optimizers.SGD(
    lr=hp_learning_rate,
    momentum=0.5)
```

### 端到端超参数调优

超参数调优是一个耗时的过程。它涉及尝试多种组合，每种组合都训练到相同的轮数。对于“暴力”方法，你必须循环（遍历）每种超参数组合，*然后*启动训练流程。

使用Keras Tuner的优势在于其早停机制：如果某个特定的参数组合似乎无法改善结果，它将终止训练流程并转向下一个组合。这有助于减少总训练时间。

接下来，你将学习如何使用一种称为*超带搜索*的策略来执行和优化超参数搜索。超带搜索利用了训练过程中的连续缩减原则。在遍历所有超参数组合的每个循环中，算法会评估所有组合的模型表现，并丢弃表现较差的一半参数组合。表现较好的一半组合将在下一轮获得更多处理器核心和内存。这个过程持续进行，直到最后一个组合保留下来，从而筛选出最佳的超参数组合。

这有点像体育比赛中的**季后赛对阵表**：每一轮和每一场对决都会淘汰排名较低的队伍。不过，在超带搜索中，失败的队伍在*比赛完成之前*就被宣布淘汰。这个过程持续进行，直到冠军对决，此时排名第一的队伍最终夺冠。这种策略比暴力搜索方法（即对每个组合都训练完整的轮次）要节省得多，因为后者会消耗大量的训练资源和时间。

让我们将你所学的知识应用到上一章中使用的CIFAR-10图像分类数据集上。

### 导入库和加载数据

我建议使用带有GPU的Google Colab笔记本运行本示例中的代码。截至TensorFlow 2.4.1，Keras Tuner尚未成为TensorFlow发行版的一部分，因此在Google Colab环境中，你需要运行`pip install`命令：

```
pip install -q -U keras-tuner
```

安装完成后，将其与其他所有库一起导入：

```
import tensorflow as tf
import kerastuner as kt
from tensorflow.keras import datasets, layers, models
import numpy as np
import matplotlib.pyplot as plt
import os
from datetime import datetime
print(tf.__version__)
```

它将显示当前的TensorFlow版本——本例中为2.4.1。然后在一个单元格中加载并归一化图像：

```
(train_images, train_labels), (test_images, test_labels) =
datasets.cifar10.load_data()

# Normalize pixel values to be between 0 and 1
train_images, test_images = train_images / 255.0,
test_images / 255.0
```

现在提供一个标签列表：

```
# Plain-text name in alphabetical order.
# https://www.cs.toronto.edu/~kriz/cifar.html
CLASS_NAMES = ['airplane', 'automobile', 'bird', 'cat',
               'deer', 'dog', 'frog', 'horse', 'ship', 'truck']
```

接下来，通过将图像和标签合并为张量，将图像转换为数据集。将测试数据集分成两组——前500张图像（用于训练期间的验证），以及其余所有图像（用于测试）：

```
validation_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[:500], test_labels[:500]))

test_dataset = tf.data.Dataset.from_tensor_slices(
    (test_images[500:], test_labels[500:]))

train_dataset = tf.data.Dataset.from_tensor_slices(
    (train_images, train_labels))
```

要确定每个数据集的样本大小，请执行以下命令：

```
train_dataset_size = len(list(train_dataset.as_numpy_iterator()))
print('Training data sample size: ', train_dataset_size)

validation_dataset_size = len(list(validation_dataset.
                                as_numpy_iterator()))
print('Validation data sample size: ', validation_dataset_size)

test_dataset_size = len(list(test_dataset.as_numpy_iterator()))
print('Test data sample size: ', test_dataset_size)
```

你应该会得到类似以下的输出：

```
Training data sample size:  50000
Validation data sample size:  500
Test data sample size:  9500
```

接下来，为了利用分布式训练，定义一个`MirroredStrategy`对象来处理分布式训练：

```
strategy = tf.distribute.MirroredStrategy()
print('Number of devices: {}'.format(
    strategy.num_replicas_in_sync))
```

在你的Colab笔记本中，你应该会看到以下输出：

```
Number of devices: 1
```

现在设置样本批处理参数：

```
BUFFER_SIZE = 10000
BATCH_SIZE_PER_REPLICA = 64
BATCH_SIZE = BATCH_SIZE_PER_REPLICA * strategy.num_replicas_in_sync
STEPS_PER_EPOCH = train_dataset_size // BATCH_SIZE_PER_REPLICA
VALIDATION_STEPS = 1
```

对所有数据集进行洗牌和批处理：

```
train_dataset = train_dataset.repeat().shuffle(BUFFER_SIZE).batch(
    BATCH_SIZE)
validation_dataset = validation_dataset.shuffle(BUFFER_SIZE).batch(
    validation_dataset_size)
test_dataset = test_dataset.batch(test_dataset_size)
```

现在你可以创建一个函数来封装模型架构：

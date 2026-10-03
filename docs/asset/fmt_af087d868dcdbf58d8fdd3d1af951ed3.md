
![](img/f1918ddc7083a414b6aa3594d88704d8_88_0.png)

回归的目标是根据先前数据预测输入的值。在我们的例子中，我们将预测汽车的燃油效率。我们将使用 Auto MPG 数据集来训练模型。该数据集包含来自 1970 年代和 1980 年代的汽车数据。我们将向模型提供许多不同的汽车特征，例如气缸数、马力、重量等，模型将负责输出汽车的燃油效率（MPG）。我们将在下一页开始。这个项目的代码可以在以下地址找到：[https://colab.research.google.com/drive/1IIZns8?usp=sharing](https://colab.research.google.com/drive/1IIZns8?usp=sharing)

```
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns
np.set_printoptions(precision=3, suppress=True)
```

我们将首先导入库。如果你注意到，这次有新的库。那就是 Seaborn 库和 pandas 库。Seaborn 库是一个数据可视化库，与 matplotlib 配合使用。Pandas 库有助于更好地构建和管理我们的数据。

最后一条命令`np.set_printoptions`使 numpy 的输出更易于阅读。

接下来，我们将导入 tensorflow：

```
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras import layers
```

**下载数据：** 我们需要做的第一件事是下载数据。我们将从 UC Irvine 网站下载 Auto MPG 数据集。我们可以用以下代码完成：

```
url = 'http://archive.ics.uci.edu/ml/machine-learning-databases/auto-mpg/auto-mpg.data'
column_names = ['MPG', 'Cylinders', 'Displacement', 'Horsepower', 'Weight', 'Acceleration', 'Model Year', 'Origin']
```

```
raw_dataset = pd.read_csv(url, names=column_names,
    na_values='?', comment='\t',
    sep=' ', skipinitialspace=True)
```

我们已经设置了列名，这些是将输入模型进行训练的信息。

接下来我们需要做的是创建数据集。我们可以用以下代码完成：

```
dataset = raw_dataset.copy()
dataset.tail()
```

### 清洗数据：

数据集中包含一些未知值，因此我们可以用以下代码进行清洗：

```
dataset.isna().sum()
```

输出如下所示：

| 特征 | 计数 |
| --- | --- |
| MPG | 0 |
| Cylinders | 0 |
| Displacement | 0 |
| Horsepower | 6 |
| Weight | 0 |
| Acceleration | 0 |
| Model Year | 0 |
| Origin | 0 |

dtype: int64

为了简单起见，我们将删除一行，你可以用以下代码完成：

```
dataset = dataset.dropna()
```

`Origin`（来源）类别不是数值，因此我们需要为数据集中的每个原产国编码数值。我们可以用以下代码完成：

```
dataset['Origin'] = dataset['Origin'].map({1: 'USA', 2: 'Europe', 3: 'Japan'})
```

正如你所见，每个国家被赋予一个唯一的数字。例如，美国是 1。

通过以下代码，我们可以快速查看上述操作的结果：

```
dataset = pd.get_dummies(dataset, columns=['Origin'],
prefix='', prefix_sep='')
dataset.tail()
```

输出结果如下所示（由于单行表格无法在一页内显示，因此被拆分为两个表格）：

| MPG | Cylinders | Displacement | H... |
|---|---|---|---|
| 27.0 | 4 | 140.0 | 8... |
| 44.0 | 4 | 97.0 | 5... |
| 32.0 | 4 | 135.0 | 8... |
| 28.0 | 4 | 120.0 | 7... |
| 31.0 | 4 | 119.0 | 8... |

| Europe | Japan | USA |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 0 | 0 |

### 将数据划分为训练集和测试集：

现在，我们将数据分为两类。训练集用于训练模型，测试集则在最后用于评估。

我们可以通过以下代码完成此操作：

```
train_dataset = dataset.sample(frac=0.8, random_state=0)
test_dataset = dataset.drop(train_dataset.index)
```

### 查看数据：

我们可以通过以下代码查看数据的大致情况：

```
sns.pairplot(train_dataset[['MPG', 'Cylinders',
'Displacement', 'Weight']], diag_kind='kde')
```

![](img/f1918ddc7083a414b6aa3594d88704d8_95_0.png)

如图所示，所有数据都已可视化在不同的图表中。

我们也可以通过以下代码查看总体统计数据：

```
train_dataset.describe().transpose()
```

输出结果如下：

| | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| MPG | 314.0 | 23.310510 | 7.728652 | 10.0 | 17.00 | 22.0 | 28.95 | 46.6 |
| Cylinders | 314.0 | 5.477707 | 1.699788 | 3.0 | 4.00 | 4.0 | 8.00 | 8.0 |
| Displacement | 314.0 | 195.318471 | 104.331589 | 68.0 | 105.50 | 151.0 | 265.75 | 455.0 |
| Horsepower | 314.0 | 104.869427 | 38.096214 | 46.0 | 76.25 | 94.5 | 128.00 | 225.0 |
| Weight | 314.0 | 2990.251592 | 843.898596 | 1649.0 | 2256.50 | 2822.5 | 3608.00 | 5140.0 |
| Acceleration | 314.0 | 15.559236 | 2.789230 | 8.0 | 13.80 | 15.5 | 17.20 | 24.8 |
| Model Year | 314.0 | 75.898089 | 3.675642 | 70.0 | 73.00 | 76.0 | 79.00 | 82.0 |
| Europe | 314.0 | 0.178344 | 0.383413 | 0.0 | 0.00 | 0.0 | 0.00 | 1.0 |
| Japan | 314.0 | 0.197452 | 0.398712 | 0.0 | 0.00 | 0.0 | 0.00 | 1.0 |
| USA | 314.0 | 0.624204 | 0.485101 | 0.0 | 0.00 | 1.0 | 1.00 | 1.0 |

### 从特征中分离标签：

我们正在将标签与特征分开，因为标签是模型将要训练预测的目标值。我们可以通过以下代码完成此操作：

```
train_features = train_dataset.copy()
test_features = test_dataset.copy()

train_labels = train_features.pop('MPG')
test_labels = test_features.pop('MPG')
```

### 归一化：

在归一化数据之前，我们先来看看数据在取值范围上的差异。我们可以通过以下代码实现：

```
train_dataset.describe().transpose()[['mean', 'std']]
```

输出结果如下：

| | mean | std |
|---|---|---|
| MPG | 23.310510 | 7.728652 |
| Cylinders | 5.477707 | 1.699788 |
| Displacement | 195.318471 | 104.331589 |
| Horsepower | 104.869427 | 38.096214 |
| Weight | 2990.251592 | 843.898596 |
| Acceleration | 15.559236 | 2.799230 |
| Model Year | 75.898089 | 3.675642 |
| Europe | 0.178344 | 0.383413 |
| Japan | 0.197452 | 0.398712 |
| USA | 0.624204 | 0.485101 |

我们需要对数据进行归一化，这样不同量纲的数据就不会对模型产生不同的影响。如果数值处于不同的尺度，当它们被相乘以计算权重时，权重将会完全错误，因此我们必须对数据进行归一化。

我们可以使用 TensorFlow 内置的归一化器轻松完成此操作。我们可以通过以下代码实现：

```
normalizer = tf.keras.layers.Normalization(axis=-1)
```

现在我们已经为数据构建了归一化器，我们需要将其应用于训练数据。我们可以通过以下代码实现：

```
normalizer.adapt(np.array(train_features))
```

我们可以通过以下代码可视化这一变化：

```
print(normalizer.mean.numpy())
```

输出结果如下：

```
[[
  5.478 195.318 104.869 2990.252 15.559 75.898 0.178 0.197
  0.624]]
```

如你所见，数据已经过变换和归一化处理。

我们可以通过以下代码查看所做的更改：

```
first = np.array(train_features[:1])

with np.printoptions(precision=2, suppress=True):
    print('First example:', first)
    print()
    print('Normalized:', normalizer(first).numpy())
```

输出结果如下：

```
First example:
[[  4.  90.  75. 2125.  14.5  74.   0.   0.   1. ]]
Normalized: [[-0.87 -1.01 -0.79 -1.03 -0.38 -0.52 -0.47 -0.5  0.78]]
```

### 线性回归：

我们将使用线性回归来寻找变量与 MPG（每加仑英里数）之间的模式和关联。首先，我们将从单变量线性回归开始。

我们将尝试从马力（Horsepower）来预测 MPG。

这需要经过两个步骤：

- 1. 使用`tf.keras.layers.Normalization`对马力向量进行归一化。
- 2. 使用线性变换 (`y = mx+b`) 通过线性层产生一个输出。我们将使用`tf.keras.layers.dense`来实现。

我们可以通过`input_shape`参数设置输入数量。首先，我们将使用 numpy 为马力创建一个数组。

然后使用我们之前讨论过的归一化步骤。

我们可以通过以下代码实现：

```
horsepower = np.array(train_features['Horsepower'])
horsepower_normalizer = layers.Normalization(input_shape=[1,], axis=None)
horsepower_normalizer.adapt(horsepower)
```

现在我们也可以构建 Keras 序贯模型。

这可以通过以下代码完成：

```
horsepower_model = tf.keras.Sequential([
  horsepower_normalizer,
  layers.Dense(units=1)
])
horsepower_model.summary()
```

输出结果如下：

```
Model: "sequential"
_________________________________________________________________
 Layer (type)                Output Shape              Param #   
=================================================================
 normalization_1 (Normalizat (None, 1)                 3         
 dense (Dense)               (None, 1)                 2         
=================================================================
Total params: 5
Trainable params: 2
Non-trainable params: 3
_________________________________________________________________
Total params: 5
Trainable params: 2
Non-trainable params: 3
```

如前所述，该模型将从马力预测 MPG。我们可以使用前 10 个马力数据点来训练模型，代码如下：

```
horsepower_model.predict(horsepower[:10])
```

输出结果如下：

```
array([[ 0.383],
       [ 0.216],
       [-0.707],
       [ 0.537],
       [ 0.486],
       [ 0.191],
       [ 0.576],
       [ 0.486],
       [ 0.127],
       [ 0.216]], dtype=float32)
```

模型构建完成后，我们需要设置训练过程并配置损失函数和优化器。

我们可以通过以下代码实现：

```
horsepower_model.compile(
    optimizer=tf.optimizers.Adam(learning_rate=0.1),
    loss='mean_absolute_error')
```

配置好训练过程后，我们可以训练模型 100 个周期，代码如下：

```
%%time
history = horsepower_model.fit(
    train_features['Horsepower'],
    train_labels,
    epochs=100,
    # Suppress logging.
    verbose=0,
    # Calculate validation results on 20% of the training data.
    validation_split = 0.2)
```

输出结果如下：

```
CPU times: user 3.73 s, sys: 738 ms, total: 4.47 s
Wall time: 2.84 s
```

我们可以通过以下代码可视化训练模型的进展：

```
hist = pd.DataFrame(history.history)
hist['epoch'] = history.epoch
hist.tail()
```

| loss | val_loss | epoch |
|---|---|---|
| 3.806118 | 4.191990 | 95 |
| 3.804530 | 4.188096 | 96 |
| 3.802698 | 4.211971 | 97 |
| 3.805086 | 4.203719 | 98 |
| 3.803676 | 4.188722 | 99 |

我们可以通过以下代码绘制训练模型的进展：

```
def plot_loss(history):
  plt.plot(history.history['loss'], label='loss')
  plt.plot(history.history['val_loss'], label='val_loss')
  plt.ylim([0, 10])
  plt.xlabel('Epoch')
  plt.ylabel('Error [MPG]')
  plt.legend()
  plt.grid(True)
```

```
plot_loss(history)
```

输出结果如下：

### 多输入线性回归

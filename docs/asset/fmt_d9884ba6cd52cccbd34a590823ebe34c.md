
原始的 Dropout 论文建议随机丢弃网络中 50% 的单元，并对所有层应用 Dropout。输入层不应使用相同的 Dropout 概率，因为这意味着我们丢弃了网络 50% 的输入信息，这会使模型更难收敛。在实践中，你可以尝试不同的 Dropout 概率，以找到适合你的特定数据集和模型的 Dropout 率；这是另一个你可以优化的超参数。Dropout 通常在线上可找到的所有标准神经网络库中都作为一个独立层提供。你通常在激活函数之后添加它：

```python
from tensorflow.keras import Sequential
from tensorflow.keras.layers import Flatten, Conv2D, MaxPooling2D, Dropout, Dense

model = Sequential([
    Conv2D(32, (3,3), activation="relu", input_shape=(28, 28, 1)),
    MaxPooling2D((2,2)),
    Dropout(0.2),
    Conv2D(64, (3,3), activation="relu"),
    MaxPooling2D((2,2)),
    Dropout(0.5),
    Flatten(),
    Dense(64, activation="relu"),
    Dropout(0.5),
    Dense(10)
])
```

现在我们已经回顾了 Dropout 的常规应用，让我们看看如何将其用于贝叶斯推断。

## 6.2.1 使用 Dropout 进行近似贝叶斯推断

传统 Dropout 方法在测试时通过关闭 Dropout 来使网络的预测具有确定性。然而，我们也可以利用 Dropout 的随机性。这被称为**蒙特卡洛（MC）Dropout**，其思想如下：

1. 我们在测试时使用 Dropout。
2. 我们不是只运行一次推理，而是运行多次（例如，30-100 次）。
3. 然后，我们对这些预测取平均值，以获得不确定性估计。

为什么这样做有益？正如我们之前所说，使用 Dropout 会迫使模型学习完成其任务的不同方式。因此，当我们在推理期间保持 Dropout 启用时，我们使用的是略有不同的网络，它们都通过模型中略有不同的路径处理输入。这种多样性在我们想要获得一个校准良好的不确定性分数时很有帮助，我们将在下一节讨论深度集成的概念时看到这一点。我们的网络现在不再对每个输入预测一个点估计值（单个值），而是生成一个值的分布（由多次前向传播组成）。我们可以使用这个分布来计算与每个输入数据点相关的均值和方差，如*图 6.1*所示。

我们也可以从贝叶斯角度解释 MC dropout。使用这些略有不同的带 dropout 网络，可以视为从所有可能模型的分布中采样：即我们网络所有参数（或权重）的后验分布：

$$\theta_t \sim P(\theta|D)$$ (6.2)

这里，$\theta_t$ 是一种 dropout 配置，而 $\sim$ 表示从我们的后验分布 $P(\theta|D)$ 中抽取的一个样本。这样一来，MC dropout 就等价于一种近似贝叶斯推断的形式，类似于我们在*第5章*中见到的方法。

既然我们已经了解了 MC dropout 的工作原理，接下来就在 TensorFlow 中实现它。

## 6.2.2 实现 MC dropout

假设我们已经使用本章第一个实践练习中描述的卷积架构训练了一个模型。现在我们可以通过设置 `training=True` 在推断时使用 dropout：

```python
def mc_dropout_inference(
  imgs: np.ndarray,
  nb_inference: int,
  model: Sequential
) -> np.ndarray:
    """
    Run inference nb_inference times with random dropout enabled
    (training=True)
    """
    preds = []
    for _ in range(nb_inference):
        preds.append(model(imgs, training=True))
    return tf.nn.softmax(preds, axis=-1).numpy()
```

```python
predictions = mc_dropout_inference(test_images, 50, model)
```

这使我们能够获得模型每次预测的均值和方差。预测变量 `predictions` 的每一行包含与每个输入相关的、通过连续前向传播得到的预测结果。根据这些预测，我们可以计算均值和方差，如下所示：

```python
predictive_mean = np.mean(predictions, axis=0)
predictive_variance = np.var(predictions, axis=0)
```

和所有神经网络一样，贝叶斯神经网络也需要通过超参数进行一定程度的微调。对于 MC dropout，以下三个超参数尤为重要：

- **Dropout 层数**：有多少层（在我们的 `Sequential` 对象中）将使用 dropout，以及这些是哪些层。
- **Dropout 比率**：节点被丢弃的可能性。
- **MC dropout 采样次数**：MC dropout 特有的新超参数。此处显示为 `nb_inference`，它定义了在推断时从 MC dropout 网络中采样的次数。

现在我们已经看到了如何以新的方式使用 MC dropout，它为我们提供了一种简单直观的方法，利用熟悉的工具来计算贝叶斯不确定性。但这并不是我们唯一可用的方法。在下一节中，我们将看到如何将集成方法应用于神经网络；这为近似 BNNs 提供了另一种直接的途径。

## 6.3 使用集成进行模型不确定性估计

本节将向你介绍深度集成：一种使用深度网络集成来获得贝叶斯不确定性估计的流行方法。

### 6.3.1 介绍集成方法

机器学习中的一个常见策略是将几个单一模型组合成一个模型委员会。学习这种模型组合的过程称为**集成学习**，由此产生的模型委员会被称为集成。集成学习涉及两个主要组成部分：首先，需要训练不同的单一模型。有各种策略可以从相同的训练数据中获得不同的模型：模型可以在数据的不同子集上训练，我们可以训练不同的模型类型或具有不同架构的模型，或者我们可以用不同的超参数初始化相同的模型类型。其次，需要组合不同单一模型的输出。组合单一模型预测的常见策略是简单地取其平均值，或在所有集成成员之间取多数投票。更高级的策略是取加权平均，或者如果有更多可用的训练数据，则学习一个额外的模型来组合集成成员的不同预测。

集成在机器学习中非常受欢迎，因为它们倾向于通过最小化意外选择性能不佳模型的风险来提高预测性能。事实上，集成的性能至少与任何单一模型一样好。此外，如果集成成员之间的预测有足够的多样性，集成的性能将优于单一模型。这里的多样性意味着不同的集成成员在给定的数据样本上犯不同的错误。例如，如果某些集成成员将狗的图像误分类为“猫”，但大多数集成成员做出了正确的预测（“狗”），那么组合的集成输出仍然是正确的（“狗”）。更一般地说，只要每个单一模型的准确率都大于50%，并且模型做出独立的错误，那么随着我们添加越来越多的集成成员，集成的预测性能将接近100%的准确率。

除了提高预测性能外，我们还可以利用集成成员之间的一致性（或不一致性）来获得不确定性估计以及集成的预测。例如，在图像分类的背景下，如果几乎所有的集成成员都预测该图像显示的是狗，那么我们可以说集成以高置信度（或低不确定性）预测了“狗”。相反，如果不同集成成员的预测存在显著分歧，那么我们将观察到高不确定性，其表现为集成成员输出之间的显著方差，这告诉我们预测的置信度较低。

现在我们已经具备了集成的基础知识，值得强调的是，我们在前一节探讨的 MC dropout 也可以被视为一种集成方法。当我们在推断时启用 dropout 时，我们实际上每次都在用一个略有不同的（子）网络进行推断。这些不同子网络的组合可以被视为一个不同模型的委员会，因此是一个集成。这一观察结果促使 Google 团队探索从 DNNs 创建集成的替代方法，从而发现了深度集成（Lakshminarayan 等，2016），这将在下一节介绍。

### 6.3.2 介绍深度集成

深度集成背后的主要思想很简单：训练几个不同的 DNN 模型，然后通过平均来组合它们的预测，以提高模型性能，并利用这些模型预测之间的一致性来获得预测不确定性的估计。

更正式地说，假设我们有一些训练数据 $\mathbf{X}$，其中 $X \in \mathbb{R}^D$，以及对应的目标标签 $\mathbf{y}$。例如，在图像分类中，训练数据将是图像，目标标签将是整数，表示相应图像中显示的哪个对象类别，因此 $y \in \{1, ..., K\}$，其中 $K$ 是类别总数。训练单个神经网络意味着我们对标签建模概率预测分布 $p_{\theta}(y|x)$ 并优化 $\theta$，即神经网络的参数。对于深度集成，我们训练 $\mathbf{M}$ 个神经网络，其参数可以描述为 $\{\theta_m\}_{m=1}^M$，其中每个 $\theta_m$ 使用 $\mathbf{X}$ 和 $\mathbf{y}$ 独立优化（意味着我们在相同的数据上独立训练每个神经网络）。深度集成成员的预测通过平均进行组合，使用 $p(y|x) = M^{-1} \sum_{m=1}^M p_{\theta_m}(y|x, \theta_m)$。

*图6.2* 说明了深度集成背后的思想。这里，我们训练了 $M = 3$ 个不同的前馈神经网络。注意，每个网络都有自己独特的网络权重集，这由连接网络节点的边的粗细变化表示。这三个网络中的每一个都将输出自己的预测分数，如绿色节点所示，我们通过平均来组合这些分数。

### 6.3.3 实现深度集成

以下代码示例展示了如何使用随机权重初始化策略来训练深度集成，以获得不同的集成成员。

#### 步骤 1：导入库

我们首先导入相关包，并在此代码示例中将集成数量设置为 3：

```python
import tensorflow as tf
import numpy as np
import matplotlib.pyplot as plt

ENSEMBLE_MEMBERS = 3
```

#### 步骤 2：获取数据

然后我们下载 MNIST Fashion 数据集，这是一个包含十种不同服装物品图像的数据集：

```python
# download data set
fashion_mnist = tf.keras.datasets.fashion_mnist
# split in train and test, images and labels
(train_images, train_labels), (test_images, test_labels) = fashion_mnist.load_data()

# set class names
CLASS_NAMES = ['T-shirt', 'Trouser', 'Pullover', 'Dress', 'Coat',
              'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']
```

#### 步骤 3：构建我们的集成模型

接下来，我们创建一个辅助函数来定义我们的模型。如你所见，我们使用了一个简单的图像分类器结构，它由两个卷积层组成，每个卷积层后跟一个最大池化操作，以及几个全连接层：

```python
def build_model():
    # we build a forward neural network with tf.keras.Sequential
    model = tf.keras.Sequential([
        # we define two convolutional layers followed by a max-pooling operation each
        tf.keras.layers.Conv2D(filters=32, kernel_size=(5,5), padding='same',
                               activation='relu', input_shape=(28, 28, 1)),
        tf.keras.layers.MaxPool2D(strides=2),
        tf.keras.layers.Conv2D(filters=48, kernel_size=(5,5), padding='valid',
                               activation='relu'),
        tf.keras.layers.MaxPool2D(strides=2),
        # we flatten the matrix output into a vector
        tf.keras.layers.Flatten(),
        # we apply three fully-connected layers
        tf.keras.layers.Dense(256, activation='relu'),
        tf.keras.layers.Dense(84, activation='relu'),
        tf.keras.layers.Dense(10)
    ])

    return model
```

我们还创建了另一个辅助函数来为我们编译模型，使用 Adam 作为优化器和分类交叉熵损失：

```python
def compile_model(model):
    model.compile(optimizer='adam',
                  loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
                  metrics=['accuracy'])
    return model
```

#### 步骤 4：训练

然后我们在相同的数据集上训练三个不同的网络。由于网络权重是随机初始化的，这将导致三个不同的模型。你会看到训练准确率在模型之间略有不同：

```python
deep_ensemble = []
for ind in range(ENSEMBLE_MEMBERS):
    model = build_model()
    model = compile_model(model)
    print(f"Train model {ind:02}")
    model.fit(train_images, train_labels, epochs=10)
    deep_ensemble.append(model)
```

#### 步骤 5：推理

然后我们可以执行推理，并获得每个模型对测试集中所有图像的预测。我们还可以取三个模型预测的平均值，这将为每张图像提供一个预测向量：

```python
# get logit predictions for all three models for images in the test split
ensemble_logit_predictions = [model(test_images) for model in deep_ensemble]
# convert logit predictions to softmax
ensemble_softmax_predictions = [
    tf.nn.softmax(logits, axis=-1) for logits in ensemble_logit_predictions]

# take mean across models, this will result in one prediction vector per image
ensemble_predictions = tf.reduce_mean(ensemble_softmax_predictions, axis=0)
```

就是这样。我们已经训练了一个网络集成并执行了推理。鉴于我们现在每张图像有多个预测，我们也可以查看三个模型不一致的图像。

例如，让我们找到分歧最大的图像并将其可视化：

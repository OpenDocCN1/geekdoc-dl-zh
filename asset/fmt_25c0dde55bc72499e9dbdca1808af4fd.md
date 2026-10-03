
对于无监督学习，缺乏标签意味着数据本身必须包含足够的内在结构，以便模型能够发现有意义的模式。高维数据集在基因组学或图像处理等领域很常见，这可能具有挑战性。这就是**主成分分析**或**自编码器**等技术发挥作用的地方，它们通过降低数据的复杂性，使模型能够专注于最重要的特征。

## 神经网络如何适应和优化

随着神经网络处理数据，它们不断调整内部参数，如**权重**和**偏置**，以改进其预测。目标是最小化误差或**损失**，这由**代价函数**来衡量。在监督学习中，代价函数将网络的输出与正确标签进行比较，提供关于预测偏差的反馈。例如，**均方误差**是回归任务中常用的代价函数，其中网络预测连续值。

在无监督学习中，代价函数通常侧重于最小化重构误差或增强聚类性能。例如，在**k均值聚类**中，目标是减少数据点与其所属簇质心之间的距离。

随着网络学习，它使用**梯度下降**等算法来优化权重和偏置，从而做出更好的预测。学习过程通常是迭代的，模型在多个训练周期或**轮次**中逐步提升性能。以下是一个简单的Python示例，展示了网络在训练过程中如何调整权重：

```python
import numpy as np

# Simple example of weight adjustment in supervised learning
def sigmoid(x):
    return 1 / (1 + np.exp(-x))

# Training data: inputs and corresponding labels
inputs = np.array([[0, 0], [0, 1], [1, 0], [1, 1]])
labels = np.array([[0], [1], [1], [0]]) # XOR problem

# Initialize weights randomly
weights = np.random.rand(2, 1)
learning_rate = 0.1

# Training loop (for simplicity, just a few iterations)
for epoch in range(1000):
    # Forward pass: calculate output
    weighted_sum = np.dot(inputs, weights)
    predictions = sigmoid(weighted_sum)

    # Calculate error (using Mean Squared Error)
    error = labels - predictions
    adjustments = error * (predictions * (1 - predictions))

    # Backward pass: adjust weights
    weights += np.dot(inputs.T, adjustments) * learning_rate

print("Trained weights:", weights)
```

**输出：**

```
Trained weights: [[-1.67801318e-05]
[ 1.68348850e-05]]
```

这段代码代表了一个简单的学习循环，其中权重通过XOR问题进行更新。虽然这个例子很基础，但它反映了神经网络如何通过调整参数来逐步改进。

以下是代码和输出的分解说明：

1. **Sigmoid函数**：该函数将输入映射到0到1之间的值，这有助于二元分类任务。
2. **训练数据**：输入是2位二进制输入的四种可能组合，标签对应一个XOR门。XOR门在只有一个输入为1时输出1。
3. **权重初始化**：权重是随机初始化的。这些权重将在训练过程中进行调整。
4. **训练循环**：
   - **前向传播**：计算输入的加权和，并应用sigmoid函数得到预测值。
   - **误差计算**：使用预测输出与实际标签之间的差异来计算误差。
   - **反向传播**：根据误差和sigmoid函数的导数计算调整量，并相应地更新权重。

**输出**：经过1,000次迭代后，最终训练好的权重为：

```
Trained weights: [[-1.67801318e-05]
[ 1.68348850e-05]]
```

这些值非常小，接近于零。这表明学习率可能太低，或者迭代次数不足以让单层感知器解决XOR问题。由于XOR问题不是线性可分的，像这样简单的感知器在没有额外层（即多层感知器）的情况下无法完全解决它。

## 与深度学习的关联

**监督学习**和**无监督学习**等学习范式对于塑造深度学习架构的功能至关重要。这些方法指导着神经网络处理和学习数据的方式，影响着从训练效率到它们能解决的问题类型等方方面面。让我们深入探讨一下为什么这些范式在深度学习领域如此重要。

### 学习范式在深度学习架构中的重要性

在深度学习中，目标通常是训练能够处理极其庞大和复杂数据集的模型。无论是用于识别图像、理解自然语言，还是预测趋势，深度学习模型都严重依赖学习范式来从海量信息中发现有意义的模式。

**监督学习**在准确性至关重要的任务中扮演着核心角色。例如，在人脸识别或医学图像分析等应用中，模型从数百万张带标签的图像中学习。通过这样做，它可以识别关键特征——比如扫描中的肿瘤或一个人独特的面部结构。深度学习模型在这些大型带标签数据集上表现出色，使它们能够捕捉到浅层模型可能错过的细微模式。

另一方面，**无监督学习**在标记数据稀缺或不可用的情况下变得非常宝贵。在**异常检测**或客户细分等场景中，深度学习模型可以在没有明确指导的情况下探索数据的内部结构。例如，**自编码器**和**变分自编码器（VAEs）[详细解释见第7章]**是无监督深度学习模型，可以将数据压缩到更低维度然后重建，通常用于发现图像或基因序列等高维数据中的模式。

### 深度学习应用中的监督学习与无监督学习

通过比较**监督学习**和**无监督学习**在深度学习中的典型应用，可以突出它们之间的差异：

- **监督学习**：常用于分类任务。例如，一个在数千张带标签图像上训练的卷积神经网络（CNN）可以高精度地对新图像进行分类。这种方法非常适合需要精确预测且有大量带标签数据可用的任务。一个例子是Google Photos，它使用监督深度学习来自动标记和分类图像。
- **无监督学习**：用于目标是探索数据隐藏结构的任务。一个很好的例子是**聚类算法**应用于无监督模型中的文本数据，其中相似的文档根据其内容被分组在一起，而不需要任何标签。**生成对抗网络（GANs）**可以创建逼真的图像，也是无监督模型。GANs通过学习数据分布并生成新样本来运作，这推动了图像合成、风格迁移甚至视频生成的进步。

为了提供一个实际视角，这里有一个简短的Python示例，展示了一个使用简单神经网络对手写数字进行分类的**监督学习**任务：

```python
from keras.datasets import mnist
from keras.models import Sequential
from keras.layers import Dense, Flatten

# Load MNIST dataset
(train_images, train_labels), (test_images, test_labels) = mnist.load_data()

# Preprocess the data
train_images = train_images / 255.0
test_images = test_images / 255.0

# Build the model
model = Sequential([
    Flatten(input_shape=(28, 28)),
    Dense(128, activation='relu'),
    Dense(10, activation='softmax')
])

# Compile and train the model
model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])
model.fit(train_images, train_labels, epochs=5)

# Evaluate the model
test_loss, test_acc = model.evaluate(test_images, test_labels)
print(f"Test accuracy: {test_acc}")
```

**输出：**

```
Epoch 1/5
1875/1875 ----------------------------- 5s 2ms/step - accuracy: 0.8724 - loss: 0.4416
Epoch 2/5
1875/1875 ----------------------------- 4s 2ms/step - accuracy: 0.9633 - loss: 0.1229
...............
Test accuracy: 0.9758999943733215
313/313 ----------------------------- 0s 1ms/step
```

### 代码概述

此脚本使用Keras在MNIST手写数字数据集上训练神经网络：

1. **数据准备**：加载并归一化MNIST图像。
2. **模型定义**：创建一个包含Flatten、Dense（ReLU）和Dense（softmax）层的Sequential模型。
3. **训练**：使用Adam优化器和稀疏分类交叉熵损失编译模型，然后训练5个轮次。
4. **评估**：测试模型，在测试集上达到97.59%的准确率。
5. **可视化**：绘制测试图像及其真实标签和预测标签。

### 输出

- **训练准确率**：在5个轮次内从87.24%上升到98.68%。
- **测试准确率**：97.59%。

### 可视化模型预测

为了进一步说明训练模型的性能，我们可视化了一些测试图像及其真实标签和预测标签。这种可视化有助于理解模型对新的、未见过的数据的泛化能力，并为报告的准确性指标提供直观感受。

下面，您将看到来自MNIST数据集的一组测试图像。对于每张图像，都显示了实际数字（真实标签）和神经网络预测的数字。这使我们能够直观地检查模型的性能，并查看它对不同手写数字的分类准确度。

这展示了有效的数字分类和高模型性能。

![](img/714732890329c867504574a15cef7c26_387_0.png)

**图 3.1.1：来自MNIST数据集的测试图像。** 附有其真实标签和神经网络做出的预测。每张图像都展示了模型准确分类手写数字的能力，反映了前面报告的性能指标。

相比之下，这里有一个使用**K-means聚类**进行**无监督学习**的简单示例，它在没有任何标签的情况下对相似的数据点进行分组：

```python
from sklearn.datasets import load_iris
from sklearn.cluster import KMeans
import matplotlib.pyplot as plt

# Load the Iris dataset
data = load_iris()
X = data.data

# Apply K-Means clustering
kmeans = KMeans(n_clusters=3)
kmeans.fit(X)

# Visualize the clusters
plt.scatter(X[:, 0], X[:, 1], c=kmeans.labels_, cmap='rainbow')
plt.title('K-Means Clustering on Iris Dataset')
plt.xlabel('Feature 1')
plt.ylabel('Feature 2')
plt.show()
```

### 代码概述

此脚本对鸢尾花数据集执行K-Means聚类：

1. **数据加载**：加载鸢尾花数据集。
2. **K-Means聚类**：对数据应用具有3个簇的K-Means。
3. **可视化**：绘制前两个特征的散点图，颜色由簇标签决定。

**输出：**

散点图显示了K-Means算法如何将鸢尾花样本聚类为三组，每个点根据其分配的簇进行着色。

![](img/714732890329c867504574a15cef7c26_389_0.png)

**图 3.1.2：K-Means聚类在鸢尾花数据集上的结果散点图。** 该图可视化了算法如何根据数据集的前两个特征将样本分组为三个簇。

## 3.1.2 监督学习

### 定义与解释

**监督学习**是许多机器学习模型和神经网络的基石。在这种方法中，模型在**带标签的数据集**上进行训练，这意味着每个训练样本都与一个正确的输出配对。这种方法通过使用这些输入-输出对来引导学习过程，帮助模型理解如何将输入映射到期望的输出。

### 理解监督学习

在监督学习中，用于训练的数据集由输入数据和相应的正确标签组成。该数据集中的每个示例都包含一个特征向量（输入）和一个标签（输出）。例如，如果您正在训练一个模型来识别手写数字，那么每个数字图像（输入）都将与其代表的实际数字（标签）配对。模型通过将其预测与这些标签进行比较并调整其参数以减少预测与实际标签之间的差异来学习。

以下是监督学习工作原理的分解：

1. **训练数据**：模型被提供一组输入数据和相应的标签。例如，在一个房价数据集中，特征可能包括卧室数量、房屋大小和位置，而标签是房屋的实际价格。
2. **模型训练**：模型使用这些数据来学习输入和输出之间的关系。它从初始参数开始，做出预测，然后将这些预测与实际标签进行比较。差异或误差用于调整参数。
3. **误差最小化**：目标是使模型预测与真实标签之间的误差最小化。这通常使用梯度下降等优化技术来完成，这些技术会逐渐调整模型参数以减少误差。

### 输入-输出对

在监督学习中，输入和输出之间的关系至关重要。每个输入都与一个特定的输出相关联，该输出充当学习过程的指南。例如：

- 在**分类任务**中，例如识别一封电子邮件是否是垃圾邮件，每封电子邮件（输入）都有一个标签，指示是垃圾邮件还是非垃圾邮件。模型根据这些标签学习对电子邮件进行分类。
- 在**回归任务**中，例如预测房价，每个输入（房屋特征）都与一个连续输出（价格）配对。模型学习根据提供的特征预测价格。

这是一个使用监督学习进行分类任务的简单Python示例，使用了著名的鸢尾花数据集。该数据集包括花朵的特征及其物种：

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

# Load the Iris dataset
data = load_iris()
X = data.data
y = data.target

# Split the data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

# Standardize the features
scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)

# Train a logistic regression model
model = LogisticRegression()
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate the model
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.2f}")
```

**输出：**

```
Accuracy: 1.00
```

该代码在鸢尾花数据集上训练一个逻辑回归模型，步骤如下：

1. **加载数据**：导入鸢尾花数据集并将其拆分为训练集和测试集。
2. **特征缩放**：标准化特征以获得更好的模型性能。
3. **训练模型**：将逻辑回归模型拟合到训练数据。
4. **评估模型**：在测试集上进行预测并计算准确率。

**输出：Accuracy: 1.00**

- **解释**：该模型在测试集上达到了100%的准确率，表明预测完美。这种高准确率表明模型非常有效，但建议进行进一步验证以确保其稳健性。

为了可视化鸢尾花数据集的特征及其对应的物种，您可以创建一个配对图或散点图，显示不同物种在特征空间中的分布情况。以下是使用Seaborn和Matplotlib可视化这些特征的方法：

### 可视化代码

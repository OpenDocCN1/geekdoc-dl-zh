
# 使用 NumPy 实现梯度下降与反向传播

## 一、梯度下降算法示例

以下是一个使用 Python 和 NumPy 实现的基本梯度下降算法，旨在优化线性回归上下文中的权重。

```python
import numpy as np

# Define the loss function (mean squared error for simplicity)
def loss_function(y_true, y_pred):
    return np.mean((y_true - y_pred) ** 2)

# Gradient descent function
def gradient_descent(X, y, weights, learning_rate, epochs):
    for epoch in range(epochs):
        # Make predictions
        y_pred = X.dot(weights)

        # Calculate the gradient
        gradient = -2 * X.T.dot(y - y_pred) / len(y)

        # Update the weights
        weights -= learning_rate * gradient

        # Optional: print loss for every 100 epochs
        if epoch % 100 == 0:
            print(f"Epoch {epoch}: Loss = {loss_function(y, y_pred)}")

    return weights

# Example usage
X = np.array([[1, 1], [1, 2], [2, 2], [2, 3]]) # Sample input features
y = np.array([1, 2, 2, 3]) # Sample true outputs
weights = np.zeros(X.shape[1]) # Initialize weights

learning_rate = 0.01
epochs = 1000

# Call the gradient descent function
optimal_weights = gradient_descent(X, y, weights, learning_rate, epochs)
print("Optimal Weights:", optimal_weights)
```

### 输出

代码的输出提供了训练过程中指定轮次的损失值：

```
Epoch 0: Loss = 4.5
Epoch 100: Loss = 0.02359774667972756
Epoch 200: Loss = 0.015835023180406988
Epoch 300: Loss = 0.010625928082591926
Epoch 400: Loss = 0.0071304188399371905
Epoch 500: Loss = 0.004784793614049119
Epoch 600: Loss = 0.003210786132339889
Epoch 700: Loss = 0.0021545647355313974
Epoch 800: Loss = 0.0014457983211147542
Epoch 900: Loss = 0.000970187969229263
Optimal Weights: [0.0650232 0.95197551]
```

### 代码解析

此代码片段演示了一个使用 NumPy 实现的基本梯度下降算法，旨在优化线性回归上下文中的权重。

第一部分定义了损失函数，该函数计算真实输出值与模型所做预测之间的均方误差。此函数对于评估模型性能至关重要，因为它量化了预测值与实际值之间的差异。

接下来，定义了`gradient_descent`函数，它接受输入特征、真实输出值、初始权重、学习率和训练轮次作为参数。在此函数中，通过计算输入特征和权重的点积来进行预测。然后计算梯度，它代表了调整权重以最小化损失所需的方向和幅度。权重通过减去学习率与梯度的乘积来更新，有效地将它们向减少误差的方向移动。

提供了一个示例数据集，由简单的输入特征和相应的真实输出组成。权重初始化为零，学习率设置为较小的`0.01`，算法总共迭代`1000`个轮次。然后使用这些参数调用`gradient_descent`函数，训练后得到优化后的权重。

在整个训练过程中，代码可选地每`100`个轮次打印一次损失值，使我们能够观察损失如何随时间减少，这表明模型正在学习。最终输出显示了通过梯度下降过程调整后的最优权重。

总之，此示例说明了梯度下降如何在优化线性回归模型的权重方面运作，强调了进行预测、计算梯度和更新权重以最小化误差的过程。它是机器学习中的一个基础概念，展示了模型如何从数据中学习。

## 二、反向传播中的偏导数：理解权重调整

当我们探索**反向传播**的数学基础时，理解**偏导数**在调整神经网络权重中的作用至关重要。本质上，偏导数提供了一种衡量每个权重对网络整体误差贡献多少的方法。这种理解对于在训练过程中进行明智的调整至关重要。

### 偏导数的概念

**偏导数**衡量一个变量的微小变化如何影响一个函数，同时保持其他变量不变。在反向传播的上下文中，我们希望理解权重（`w`）的微小变化如何影响损失函数（`L`）。这种关系的数学表示为：$\partial L/\partial w$。此符号表示损失函数`L`相对于权重`w`的偏导数。简单来说，它告诉我们当我们稍微调整权重`w`时，损失如何变化。通过计算网络中每个权重的这些偏导数，反向传播可以有效地更新权重以最小化整体误差。

### 为什么偏导数很重要

计算偏导数至关重要，因为它告知神经网络如何调整其权重。$\partial L/\partial w$的正值表示增加权重将导致损失增加，而负值则表明增加权重将减少损失。这些信息对于在训练过程中优化权重至关重要。

### 实际示例：一个简单的神经网络

让我们考虑一个神经网络的基本示例来说明偏导数的重要性。假设我们有一个神经网络，包含一个输入`x`、一个权重`w`和一个简单的线性激活函数。输出`y`可以表示为：**y=wx**

为了本示例的目的，让我们将损失函数`L`定义为真实值`y_true`和预测值`y`之间的均方误差：

$$L = \frac{1}{2}(y_{true} - y)^2$$

现在，我们可以计算损失函数相对于权重`w`的偏导数：

$$\frac{\partial L}{\partial w} = \frac{\partial L}{\partial y} \cdot \frac{\partial y}{\partial w}$$

首先，我们计算$\frac{\partial L}{\partial y}$：

$$\frac{\partial L}{\partial y} = -(y_{true} - y)$$

结合这些结果，我们得到：

$$\frac{\partial L}{\partial w} = -(y_{true} - y) \cdot x$$

这个偏导数提供了关于如何在反向传播过程中调整权重`w`的重要信息。

### 代码示例：计算偏导数

以下是一个 Python 代码片段，演示如何使用 NumPy 为简单的神经网络计算偏导数：

```python
import numpy as np

# Define the mean squared error loss function
def loss_function(y_true, y_pred):
    return 0.5 * np.mean((y_true - y_pred) ** 2)

# Function to compute predictions
def predict(X, weights):
```

#### 输出

当你运行代码时，输出结果为：

```
Partial Derivatives: [-2.33333333]
```

#### 代码解析

这段代码演示了如何使用 NumPy 实现一个简单的线性回归模型，重点在于计算均方误差损失及其梯度。**loss_function**定义了均方误差（MSE）损失函数，用于量化真实值与预测值之间的差异。

**predict**函数通过计算输入特征`X`与权重之间的点积来生成预测。**compute_partial_derivatives**函数则计算训练过程中更新权重所需的梯度。它首先获取预测值，然后确定真实输出与预测值之间的误差。梯度（即偏导数）被计算为输入特征与误差的点积的负平均值。

在示例中，输入特征`X`包含三个样本，对应的真实输出为`y`。初始权重设置为`0.5`。调用**compute_partial_derivatives**后，打印出的梯度结果约为`[-2.33]`。该值指示了在训练过程中为最小化损失而更新权重的方向和幅度，突显了梯度下降在调整模型参数以提高准确性方面的有效性。

![](img/714732890329c867504574a15cef7c26_658_0.png)

**图 3.4.3：偏导数与损失函数关系的可视化表示。** 该图说明了损失（`L`）如何随权重（`w`）变化。浅绿色曲线代表损失函数，任意给定点的斜率表示偏导数$\partial L/\partial w$的值。橙色箭头展示了陡峭的斜率如何意味着权重的微小调整可能导致损失的显著变化，为反向传播过程中的权重调整提供了关键信息。

以下是损失函数背景下偏导数的可视化图示：

- **x 轴**代表**权重（w）**，**y 轴**代表**损失（L）**。
- 浅绿色曲线说明了**损失函数**。
- **橙色箭头**表示曲线上不同点的斜率，代表偏导数$\partial L/\partial w$的值。
- 附带的文字显示了这些点处偏导数的近似值。当斜率陡峭时，表明权重的微小变化将显著影响损失，从而指导反向传播过程中的调整。

总而言之，偏导数在反向传播中扮演着关键角色，它计算每个权重对整体误差的贡献。这一数学工具使神经网络能够做出明智的调整，最终提升其性能。

理解和计算偏导数是从事**神经网络**和**深度学习**领域工作的基本技能。通过掌握这一概念，研究人员和专业人士可以开发出更有效的模型，从而在各种应用中取得更好的成果。

## 三、误差在层间的传播

反向传播最引人入胜的方面之一是它如何将误差通过网络的多个层进行传播。这个逐步的过程确保了网络中的每个权重都根据其对误差的贡献进行调整。

1. **计算损失**：在前向传播之后，使用损失函数计算损失，该函数量化了预测输出与实际输出之间的差异。
2. **反向传播**：从输出层开始，计算误差，然后使用链式法则将其传播回每一层。对于每一层，计算损失相对于权重和偏置的梯度。
3. **权重更新**：然后使用计算出的梯度更新权重。这一调整应用于每一层，确保每个权重都根据其对输出误差的影响进行调优。

以下是误差如何在两层网络中传播的简单可视化表示：

![](img/714732890329c867504574a15cef7c26_660_0.png)

**图 3.4.4：两层神经网络中误差传播的可视化。** 该图显示了前向传播过程中输入通过每一层的流程（黑色箭头）以及反向传播过程中梯度的流程（黄色箭头）。梯度从输出层开始逐层计算，帮助网络调整其权重以减少预测误差。

在此图中，向前移动的箭头代表前馈过程，而向上的箭头代表梯度的反向流动，这有助于更新每一层的权重。

### 代码片段示例

以下是一个简化的 Python 示例，演示了如何在多层神经网络中应用反向传播：

```python
import numpy as np

# Sigmoid function and its derivative
def sigmoid(x):
    return 1 / (1 + np.exp(-x))

def sigmoid_derivative(x):
    return x * (1 - x)

# Initialize input and output
inputs = np.array([[0, 0], [0, 1], [1, 0], [1, 1]])
outputs = np.array([[0], [1], [1], [0]])

# Initialize weights for two layers
weights_input_hidden = np.random.rand(2, 2) # 2 input, 2 hidden
weights_hidden_output = np.random.rand(2, 1) # 2 hidden, 1 output

# Learning rate
learning_rate = 0.1

# Training loop
for epoch in range(10000):
    # Forward pass
    hidden_layer_input = np.dot(inputs, weights_input_hidden)
    hidden_layer_output = sigmoid(hidden_layer_input)
    output_layer_input = np.dot(hidden_layer_output, weights_hidden_output)
    predicted_output = sigmoid(output_layer_input)
    # Calculate error
    error = outputs - predicted_output
    # Backward pass
    d_predicted_output = error * sigmoid_derivative(predicted_output)
    error_hidden_layer = d_predicted_output.dot(weights_hidden_output.T)
    d_hidden_layer = error_hidden_layer * sigmoid_derivative(hidden_layer_output)
    # Update weights
    weights_hidden_output += hidden_layer_output.T.dot(d_predicted_output) * learning_rate
    weights_input_hidden += inputs.T.dot(d_hidden_layer) * learning_rate

print("Trained weights (hidden to output):")
print(weights_hidden_output)
print("Trained weights (input to hidden):")
print(weights_input_hidden)
```

输出：

```
Trained weights (hidden to output):
[[-12.35409427]
 [  9.57406203]]
Trained weights (input to hidden):
[[0.78914982 5.64034279]
 [0.78943824 5.6603983 ]]
```

### 代码解析

这段代码使用 NumPy 实现了一个简单的前馈神经网络来解决 XOR 问题。该网络由一个输入层、一个隐藏层和一个输出层组成，使用了**sigmoid**激活函数。

**sigmoid**函数计算神经元的输出，而**sigmoid_derivative**计算其导数，这对于反向传播非常重要。

最初，为 XOR 函数定义了输入和输出数据，其中输入代表两个二进制输入，输出代表相应的预期输出。为输入层与隐藏层之间以及隐藏层与输出层之间的连接随机初始化了权重。

在训练循环中（运行`10,000`个周期），网络执行以下步骤：

1. **前向传播**：输入通过隐藏层处理，然后通过输出层处理，使用 sigmoid 函数生成预测。
2. **误差计算**：计算预期输出与预测输出之间的差异以确定误差。
3. **反向传播**：误差通过网络反向传播。计算梯度，并使用学习率相应地更新权重。

最后，打印出隐藏层到输出层以及输入层到隐藏层连接的训练后权重。输出显示了显著的权重调整，隐藏层到输出层的权重约为`[-12.35]`和`[9.57]`，而输入层到隐藏层的权重约为`[[0.79, 5.64], [0.79, 5.66]]`。这展示了神经网络如何学习调整其参数，以最小化XOR问题的误差。

### 洞察

- **隐藏层到输出层的权重**幅值较大，尤其是负值，这表明输出层存在陡峭的激活。
- **输入层到隐藏层的权重**更为适中，但确保了网络能够通过隐藏层正确映射输入，从而解决XOR问题。

总而言之，反向传播的数学基础对于理解神经网络如何从错误中学习至关重要。通过使用链式法则、梯度下降和偏导数，反向传播能够高效地调整网络权重，通过跨层的系统性误差传播来减少误差。这一过程使神经网络能够有效学习，使其成为深度学习领域的强大工具。随着我们继续这段旅程，请记住，每一个数学概念都是构建更复杂、更有效的神经网络模型的垫脚石。

## 四、反向传播实战：使用Python的分步流程

反向传播是训练神经网络的过程。它是一种根据预测过程中产生的误差来更新神经网络权重的方法。理解这一过程对于在图像识别、自然语言处理等多种应用中有效利用神经网络至关重要。

### 前向传播：将输入传递通过网络

在前向传播阶段，输入通过网络处理以生成输出。具体过程如下：

1. **输入层**：第一步是将特征值输入网络。每个输入节点代表数据的一个独特特征。
2. **隐藏层**：当数据从输入层移动到隐藏层时，会经历变换。每个神经元计算其输入的加权和，应用激活函数，并将结果传递到下一层。激活函数引入了非线性，使网络能够学习复杂的模式。常见的激活函数包括：
   - **Sigmoid**：将输出映射到0到1之间的范围。
   - **ReLU（修正线性单元）**：如果输入为正，则直接输出输入值；否则输出零。
   - **Tanh**：将输出映射到-1到1之间的范围，在隐藏层中通常比sigmoid更受青睐。
3. **输出层**：最后一层生成预测结果。这里激活函数的选择取决于任务：
   - 对于二元分类，通常使用sigmoid函数。

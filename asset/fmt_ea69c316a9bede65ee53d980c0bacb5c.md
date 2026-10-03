
# 导入所需库

```
import numpy as np
```

# 定义输入特征

```
input_features = np.array([[0,0],[0,1],[1,0],[1,1]])
print (input_features.shape)
print (input_features)
```

# 定义目标输出

```
target_output = np.array([[0,1,1,1]])
```

# 将目标输出重塑为向量

```
target_output = target_output.reshape(4,1)
print(target_output.shape)
print (target_output)
```

# 定义权重

```
weights = np.array([[0.1],[0.2]])
print(weights.shape)
print (weights)
```

# 偏置权重

```
bias = 0.3
```

# 学习率

```
lr = 0.05
```

# Sigmoid 函数

```
def sigmoid(x):
    return 1/(1+np.exp(-x))
```

# Sigmoid 函数的导数

```
def sigmoid_der(x):
    return sigmoid(x)*(1-sigmoid(x))
```

# 神经网络的主要逻辑

# 运行我们的代码 10000 次

```
for epoch in range(10000):
    inputs = input_features
    # 前馈输入
    in_o = np.dot(inputs, weights) + bias
    # 前馈输出
    out_o = sigmoid(in_o)
    # 反向传播
    # 计算误差
    error = out_o - target_output
    # 应用公式
    x = error.sum()
    print(x)
    # 计算导数
    derror_douto = error
    douto_dino = sigmoid_der(out_o)
    # 乘以各个导数
    deriv = derror_douto * douto_dino
    # 乘以第三个导数
    # 求输入特征的转置
    inputs = input_features.T
    deriv_final = np.dot(inputs, deriv)
    # 更新权重值
    weights -= lr * deriv_final
    # 更新偏置权重值
    for i in deriv:
        bias -= lr * i
```

# 检查权重和偏置的最终值

```
print (weights)
print (bias)
```

# 输入

```
single_point = np.array([1,0])
```

# 第 1 步

```
result1 = np.dot(single_point, weights) + bias
```

# 第 2 步

```
result2 = sigmoid(result1)
```

# 打印最终结果

```
print(result2)
```

# 输入

```
single_point = np.array([1,1])
```

# 第 1 步

```
result1 = np.dot(single_point, weights) + bias
```

# 第 2 步

```
result2 = sigmoid(result1)
```

# 打印最终结果

```
print(result2)
```

# 输入

```
single_point = np.array([0,0])
```

# 第 1 步

```
result1 = np.dot(single_point, weights) + bias
```

# 第 2 步

```
result2 = sigmoid(result1)
```

# 打印最终结果

```
print(result2)
```

**在 Google Colab 上发布：**

[## 谷歌联合实验室

### 神经网络在 Python 中的实现 — https://towardsai.net/neural-networks-with-python

colab.research.google.com](https://colab.research.google.com/drive/16PsMib3ejn_TmV7D339nm6qdik9tWs6P#scrollTo=TfbSw80eVNCS&line=6&uniqifier=1)

# 为什么我们要加入偏见？

假设我们有输入值 `(0，0)`，输入节点和权重的乘积之和总是为零。在这种情况下，无论我们如何训练我们的模型，输出将始终为零。为了解决这个问题并做出可靠的预测，我们使用了偏差项。简而言之，我们可以说，偏置项是构成一个健壮的神经网络所必需的。

因此，**`bias` 的值如何影响我们 `sigmoid` 函数的形状？** 我们用一些例子来形象化一下。

为了改变 s 形曲线的陡度，我们可以相应地调整权重。

例如：

![](img/1e65086e978f0413d22b1ed409774d56.png)

图 89：Python 代码类似于我们实现的没有偏差值的神经网络

![](img/cd3a9ee85a881aed09d9863aecda3418.png)

图 90：我们神经网络的数据可视化

从输出中，我们可以很快注意到，对于负值，`sigmoid` 函数的输出将≤0.5。此外，对于正值，输出将大于 0.5。

从图中（红色曲线），你可以看到，如果我们减少权重的值，它会减少陡度的值，如果我们增加权重的值（绿色曲线），它会增加陡度的值。然而，对于所有三条曲线，如果输入为负，输出将始终≤0.5。对于正数，输出总是大于 0.5。

## 如果我们想改变这种模式呢？

对于这种情况，我们使用偏差值。

![](img/a6313468da379eb14866b37a502d4b2c.png)

图 91：

![](img/a634f59e5907399eeb822e8dc1e53318.png)

图 92：

从输出中，我们可以注意到，我们可以移动 x 轴上的曲线，这有助于我们改变上一个示例中显示的模式。

## 总结：

![](img/7ddc461a8667efd927b4e4fd45442edd.png)

图 93：模式变化的移位曲线阈值总结

在神经网络中：

*   我们可以将偏差视为激活的阈值。
*   偏差增加了模型的灵活性
*   偏差值允许我们向右或向左移动激活功能。
*   当输入全为零 `(0，0)` 时，偏置值最有用。

让我们试着用之前看到的同一个例子来理解它。然而，这里我们不打算添加偏差值。模型训练完成后，我们将尝试预测 `(0，0)` 的值。理想情况下，应该接近于零。现在让我们看看下面的例子。

# 没有偏置值的实现：

## a. 导入所需库：

![](img/1ae16b24647613cdc91a82a8cf8c669f.png)

图 94：用 Python 导入 `NumPy`

## b. 输入特征：

![](img/680b2d73bfb52b9066f08a0f52f7b2f0.png)

图 95：用 Python 定义我们的输入特征

## c. 目标产量：

![](img/46d17a8737e51ea5b77c1b1658a6bb8e.png)

图 96：定义我们的目标输出，并将我们的目标输出整形为一个向量

## d. 定义输入权重：

![](img/054442fa268819b9f145b4386582c6a8.png)

图 97：定义我们的输入权重

## e. 定义学习率：

![](img/4918b8eb3edad1a1186893da05814ede.png)

图 98：定义我们的神经网络的学习率

## f. 激活功能：

![](img/6173a222e5825dc626cb5ca1dcb96f95.png)

图 99：定义我们的 `sigmoid` 函数

## g. `sigmoid` 函数的导数：

![](img/713f9565f60f235ed9b3a7382a47f963.png)

图 100：对我们的 `sigmoid` 函数进行求导

## h. 训练我们模型的主要逻辑：

请注意，我们不会在任何地方使用偏差值。

![](img/2aadc2df44288d483154129ac5de621a.png)

图 101：注意我们不会在神经网络实现中使用偏见

## i. 预测：

**(1，0) 的预测：**

目标产量 = 1

![](img/03196dce46bd7d2cf36d68641a7b102a.png)

图 102：处理目标产量 = 1 的近似预测

从预测的输出我们可以看到它接近 1。

**(0，0) 的预测：**

目标输出 = 0

![](img/1059533f7cf84f1347fcc01af1e0b4af.png)

图 103：处理目标产量 = 0 的近似预测

这里我们可以看到它离 0 很远。所以我们可以说我们的模型没能预测到它。这就是添加偏差值的原因。

**(1，1) 的内部控制预测：**

目标产量 = 1

![](img/729502fb1943d7b70c13c97494050c47.png)

图 104：处理目标产量 = 1 的近似预测

我们可以看到它接近 1。

# 将所有这些放在一起：

```
# 导入所需库：
import numpy as np

# 定义输入特征：
input_features = np.array([[0,0],[0,1],[1,0],[1,1]])
print (input_features.shape)
print (input_features)

# 定义目标输出：
target_output = np.array([[0,1,1,1]])

# 将目标输出重塑为向量：
target_output = target_output.reshape(4,1)
print(target_output.shape)
print (target_output)

# 定义权重：
weights = np.array([[0.1],[0.2]])
print(weights.shape)
print (weights)

# 定义学习率：
lr = 0.05

# Sigmoid 函数：
def sigmoid(x):
    return 1/(1+np.exp(-x))

# Sigmoid 函数的导数：
def sigmoid_der(x):
    return sigmoid(x)*(1-sigmoid(x))

# 神经网络的主要逻辑：
# 运行我们的代码 10000 次：
for epoch in range(10000):
    inputs = input_features
    # 前馈输入：
    pred_in = np.dot(inputs, weights)
    # 前馈输出：
    pred_out = sigmoid(pred_in)
    # 反向传播
    # 计算误差
    error = pred_out — target_output
    x = error.sum()
    # 应用公式：
    print(x)
    # 计算导数：
    dcost_dpred = error
    dpred_dz = sigmoid_der(pred_out)
    # 乘以各个导数：
    z_delta = dcost_dpred * dpred_dz
    # 乘以第三个导数：
    inputs = input_features.T
    weights -= lr * np.dot(inputs, z_delta)

# 输入：
single_point = np.array([1,0])
# 第 1 步：
result1 = np.dot(single_point, weights)
# 第 2 步：
result2 = sigmoid(result1)
# 打印最终结果
print(result2)

# 输入：
single_point = np.array([0,0])
# 第 1 步：
result1 = np.dot(single_point, weights)
# 第 2 步：
result2 = sigmoid(result1)
# 打印最终结果
print(result2)

# 输入：
single_point = np.array([1,1])
# 第 1 步：
result1 = np.dot(single_point, weights)
# 第 2 步：
result2 = sigmoid(result1)
# 打印最终结果
print(result2)
```

**在 Google Colab 上发布：**

[## 谷歌联合实验室

### 神经网络在 Python 中的实现无偏向值 — https://towardsai.net/neural-networks-with-python

colab.research.google.com](https://colab.research.google.com/drive/16PsMib3ejn_TmV7D339nm6qdik9tWs6P#scrollTo=YrRCooGFcb0f&line=51&uniqifier=1)

> 📚查看[机器学习算法的概述](https://towardsai.net/machine-learning-algorithms)，为初学者提供 Python 代码示例📚

# 案例研究：用 Python 语言的神经网络预测病毒收缩

![](img/1ec8aff106a52436289c22632f61781a.png)

图 105：感知器

## 数据集：

![](img/421081089bbca3b7c3ad02e2689f2087.png)

图 106：我们案例研究的数据集

对于这个例子，我们的目标是根据给定的输入特征预测一个人是否对病毒呈阳性。这里 1 代表“是”，0 代表“否”。

> 让我们编码：

## a. 导入所需的库：

![](img/13704c0aee9c969a187f310322aaf454.png)

图 107：用 Python 导入 `NumPy`

来源：图片由作者创作。

## b. 输入特性：

![](img/d7328483f4247f61bcd4cf90c17f2f4a.png)

图 108：定义我们的输入特征

## c. 目标输出：

![](img/a162ec1197d0eb829767cade9e4e5ccf.png)

图 108：定义我们的目标输出

## d. 定义权重：

![](img/9d3a05af9a6412cd39828c2e8ae1b724.png)

图 109：定义我们的权重

## e. 偏差值和学习率：

![](img/8e0d545eca3365fe678168e48df67d90.png)

图 110：定义我们的偏差值和学习率

## f. 乙状结肠功能：

![](img/32ab89cc773b65cb48e7dd5f1f03d1e0.png)

图 111：应用 `sigmoid` 函数

## g. `sigmoid` 函数的导数：

![](img/cf1bb998df0ed3503e6953571317c359.png)

图 112：和以前一样，我们导出了 `sigmoid` 函数

## h. 培训模型的主要逻辑：

![](img/e28bfd59a0b9a1e10d890fbf7726a970.png)

图 113：我们案例研究的训练模型的主要逻辑

## i. 预测：

**例如，受检者呈病毒阳性。**

![](img/654e91e041ff8866b770bb351effd20b.png)


`derror_douto = output_op - target_output`

![](img/359b7ac743fcb550754f858258c060b8.png)

图 39：一阶导数矩阵表示。

**g.b.** 二阶导数的矩阵表示。矩阵大小（4*1）。

`dout_dino = sigmoid_der(input_op)`

![](img/1e62914efde1a47ba92d2f521581b742.png)

图 40：二阶导数矩阵表示。

**g.c.** 三阶导数的矩阵表示。矩阵大小（4*3）。

`dino_dwo = output_hidden`

![](img/63fb41e3404b6943519a3db5d184cfb7.png)

图 41：三阶导数矩阵表示。

**g.d.** 矩阵表示`dino_dwo`的转置。矩阵大小（3*4）。

![](img/7e978c2220aec5812be5546fc639d3d0.png)

图 42：我们的变量`dino_dwo`的矩阵表示，细节见实现。

**g.e.** 现在，我们要找到输出权重的最终矩阵。关于这一步的详细解释，请查阅[我们之前的教程](https://medium.com/towards-artificial-intelligence/building-neural-networks-from-scratch-with-python-code-and-math-in-detail-i-536fae5d7bbf#24ec)。矩阵大小为（3*1），与`output_weight`矩阵相同。

![](img/1af86167360be9d9a029eec05a0bfa27.png)

图 43：输出权重的最终矩阵。

因此，我们成功地找到了导数值。接下来，我们借助梯度下降算法相应地更新权重值。

尽管如此，我们还必须找到阶段 2 的导数。让我们首先找到它，然后我们将在最后更新两层的权重。

## 第二阶段：更新隐藏层中的权重

因为我们已经讨论了我们是如何导出导数值的，我们将会看到每个导数值的矩阵表示，以便更好地理解它。我们的目标是找到隐藏层的权重矩阵，大小为（2*3）。

**h.a.** 一阶导数的矩阵表示。

`derror_dino = derror_douto * douto_dino`

![](img/8df23f933c7558bc3961b456e08666c5.png)

图 44：一阶导数的矩阵表示。

**h.b.** 二阶导数的矩阵表示。

`dino_douth = weight_output`

![](img/d8967dcc6bfb496c017bd1819c938009.png)

图 45：二阶导数的矩阵表示。

**h.c.** 三阶导数的矩阵表示。

`derror_douth = np.dot(derror_dino, dino_douth.T)`

![](img/ab16a26c993e5b26418b7a586352252e.png)

图 46：三阶导数的矩阵表示。

**h.d.** 四阶导数的矩阵表示。

`douth_dinh = sigmoid_der(input_hidden)`

![](img/725f78535c3ec46838c42a9ff4388e89.png)

图 47：四阶导数的矩阵表示。

**h.e.** 五阶导数的矩阵表示。

`dinh_dwh = input_features`

![](img/9fa3b41ffab7ea48147c14bed33c6181.png)

图 48：五阶导数的矩阵表示。

**h.f.** 六阶导数的矩阵表示。

`derror_dwh = np.dot(dinh_dwh.T, douth_dinh * derror_douth)`

![](img/b3b6bded7bab33983c829990bfad8181.png)

图 49：六阶导数的矩阵表示。

请注意，我们的目标是找到一个大小为（2*3）的隐藏权重矩阵。此外，我们成功地找到了它。

**h.g.** 更新重量值：

我们将使用梯度下降算法来更新这些值。它需要三个参数。

1. 原重量：我们已经有了。
2. 学习率（LR）：我们将其赋值为 0.05。
3. 导数：在上一步中找到。

### 梯度下降算法

![](img/5e654ce682541e6529ec8fefa23e25dd.png)

图 50：梯度下降算法的公式

因为我们已经有了所有的参数值，所以这将是一个简单的操作。首先，我们更新输出层的权重值，然后更新隐藏层的权重值。

**一、最终重量值：**

下面，我们显示了两个图层的更新权重值——我们的预测基于这些值。

![](img/e63bcacdd130fd9e82d4c9f0e9a0b6ec.png)

图 51：显示最终的隐藏层权重值。

![](img/dc9209e2e570f8f67b6e9672fd69d94e.png)

图 52：显示最终的输出层权重值。

**j. 做预测：**

**j.a.** 预测为（1，1）。

目标产量 = 1

解释：

首先，我们将获取想要预测输出的输入值。“结果 1”变量存储输入变量和隐藏层权重的点积值。我们通过应用 sigmoid 函数获得输出，结果存储在`result2`变量中。这就是输出图层的输入要素。我们通过将输入要素乘以输出图层权重来计算输出图层的输入。为了找到最终的输出值，我们取它的 sigmoid 值。

![](img/9a63fb14cfdd0ae4a0b220f02f4a8f6f.png)

图 53：打印目标输出 = 1 的结果。

请注意，预测的输出非常接近 1。所以我们成功地做出了准确的预测。

**j.b.** 预测为（0，0）。

目标输出 = 0

![](img/64bc94edbd992e242ebda88b97af1b73.png)

图 54：打印目标输出 = 0 的结果。

请注意，预测的输出非常接近 0，这表明我们的模型的成功率。

**k. 最终误差值：**

经过 200,000 次迭代后，我们得到了最终的误差值——误差越低，模型的精度越高。

![](img/197d5bfb9a78c225e248195d6384459f.png)

图 55：显示 200,000 次迭代后的最终误差值。

如上图，我们可以看到误差值是 0.0000000189。该值是经过 200,000 次迭代后预测的最终误差值。

## 将所有这些放在一起

```
# Import required libraries :
import numpy as np

# Define input features :
input_features = np.array([[0,0],[0,1],[1,0],[1,1]])
print (input_features.shape)
print (input_features)

# Define target output :
target_output = np.array([[0,1,1,1]])

# Reshaping our target output into vector :
target_output = target_output.reshape(4,1)
print(target_output.shape)
print (target_output)

# Define weights :
# 6 for hidden layer
# 3 for output layer
# 9 total
weight_hidden = np.array([[0.1,0.2,0.3],
 [0.4,0.5,0.6]])
weight_output = np.array([[0.7],[0.8],[0.9]])

# Learning Rate :
lr = 0.05

# Sigmoid function :
def sigmoid(x):
 return 1/(1+np.exp(-x))

# Derivative of sigmoid function :
def sigmoid_der(x):
 return sigmoid(x)*(1-sigmoid(x))

for epoch in range(200000):
 # Input for hidden layer :
 input_hidden = np.dot(input_features, weight_hidden)

 # Output from hidden layer :
 output_hidden = sigmoid(input_hidden)

 # Input for output layer :
 input_op = np.dot(output_hidden, weight_output)

 # Output from output layer :
 output_op = sigmoid(input_op)

 #==========================================================
 # Phase1

 # Calculating Mean Squared Error :
 error_out = ((1 / 2) * (np.power((output_op — target_output), 2)))
 print(error_out.sum())

 # Derivatives for phase 1 :
 derror_douto = output_op — target_output
 douto_dino = sigmoid_der(input_op) 
 dino_dwo = output_hidden
 derror_dwo = np.dot(dino_dwo.T, derror_douto * douto_dino)

 #===========================================================
 # Phase 2 
 # derror_w1 = derror_douth * douth_dinh * dinh_dw1
 # derror_douth = derror_dino * dino_outh

 # Derivatives for phase 2 :
 derror_dino = derror_douto * douto_dino
 dino_douth = weight_output
 derror_douth = np.dot(derror_dino , dino_douth.T)
 douth_dinh = sigmoid_der(input_hidden) 
 dinh_dwh = input_features
 derror_wh = np.dot(dinh_dwh.T, douth_dinh * derror_douth)

 # Update Weights
 weight_hidden -= lr * derror_wh
 weight_output -= lr * derror_dwo

# Final hidden layer weight values :
print (weight_hidden)

# Final output layer weight values :
print (weight_output)

# Predictions :

#Taking inputs :
single_point = np.array([1,1])
#1st step :
result1 = np.dot(single_point, weight_hidden) 
#2nd step :
result2 = sigmoid(result1)
#3rd step :
result3 = np.dot(result2,weight_output)
#4th step :
result4 = sigmoid(result3)
print(result4)

#=================================================
#Taking inputs :
single_point = np.array([0,0])
#1st step :
result1 = np.dot(single_point, weight_hidden) 
#2nd step :
result2 = sigmoid(result1)
#3rd step :
result3 = np.dot(result2,weight_output)
#4th step :
result4 = sigmoid(result3)
print(result4)

#=====================================================
#Taking inputs :
single_point = np.array([1,0])
#1st step :
result1 = np.dot(single_point, weight_hidden) 
#2nd step :
result2 = sigmoid(result1)
#3rd step :
result3 = np.dot(result2,weight_output)
#4th step :
result4 = sigmoid(result3)
print(result4)
```

下面，请注意，我们在本例中使用的数据是线性可分的，这意味着通过一条线，我们可以对值为 1 的输出和值为 0 的输出进行分类。

![](img/9e82099bd80f9ccc58687f65f47d2123.png)

图 56：图表显示数据是线性可分的，允许用 1 值或 0 值对输出进行分类。

## 在 Google Colab 上推出

[谷歌联合实验室——用 Python II 构建神经网络](https://colab.research.google.com/drive/1Q4hIQRkabKxZXQPgNaQzYYJocSPlSE-B?usp=sharing)

# 5. 与单层神经网络的比较

注意，我们在这里没有使用偏差值。现在让我们快速地看一下对于相同的输入特征和目标值没有隐藏层的神经网络。我们要做的是找出最终的错误率，并进行比较。由于我们在[之前的教程](https://medium.com/towards-artificial-intelligence/building-neural-networks-from-scratch-with-python-code-and-math-in-detail-i-536fae5d7bbf#0ea5)中已经实现了代码，为此，我们打算快速分析一下。[ [2](https://towardsai.net/neural-networks-with-python) ]

以下代码的最终错误值是：

![](img/839359b48adc9fe90712f55c03177c7c.png)

图 57：显示最终误差值。

正如我们可以看到的，与我们在使用隐藏层的神经网络实现中发现的错误相比，错误值太高了，这是在神经网络中使用隐藏层的主要原因之一。

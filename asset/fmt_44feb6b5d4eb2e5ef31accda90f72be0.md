
```python
import numpy

def sigmoid(sop):
    return 1.0/(1+numpy.exp(-1*sop))

def error(predicted, target):
    return numpy.power(predicted-target, 2)

def error_predicted_deriv(predicted, target):
    return 2*(predicted-target)

def activation_sop_deriv(sop):
    return sigmoid(sop)*(1.0-sigmoid(sop))

def sop_w_deriv(x):
    return x

def update_w(w, grad, learning_rate):
    return w - learning_rate*grad

x1=0.1
x2=0.4
target = 0.3
learning_rate = 0.1
w1=numpy.random.rand()
w2=numpy.random.rand()
print("Initial W : ", w1, w2)

### 前向传播
y = w1*x1 + w2*x2
predicted = sigmoid(y)
err = error(predicted, target)

### 反向传播
g1 = error_predicted_deriv(predicted, target)

g2 = activation_sop_deriv(predicted)

g3w1 = sop_w_deriv(x1)
g3w2 = sop_w_deriv(x2)

gradw1 = g3w1*g2*g1
gradw2 = g3w2*g2*g1

w1 = update_w(w1, gradw1, learning_rate)
w2 = update_w(w2, gradw2, learning_rate)

print(predicted)
```

## 代码更改

与第3章中的实现相比，有3个主要区别，可以总结如下：

- 1. 输入和权重初始化
- 2. SOP计算
- 3. 导数计算

第3章讨论的例子只使用单个输入，因此只有一个变量`x1`用于该输入。对于`x1`，有一个与之关联的权重`w1`。本章的例子有2个输入，而不是只有一个，因此创建了两个变量`x1`和`x2`来保存这2个输入。有两个变量来保存2个输入的权重，这些变量是`w1`和`w2`。请记住，权重是使用`numpy.random.rand()`随机初始化的。要处理2个权重，该函数被调用了2次。以下代码列出了准备输入和权重所必需的实现部分。请注意，目标和学习率没有必要的更改。

```python
x1=0.1
x2=0.4
w1=numpy.random.rand()
w2=numpy.random.rand()
```

第二个变化已经讨论过，但再提一下也无妨。在前向传播中，SOP被计算为每个输入与其关联权重的乘积之和。因为有2个输入和2个权重，所以它现在根据下一个公式计算。

```
SOP = X_1 W1 + X_2 W_2
```

用于构建前向传播的代码部分如下。

```python
### 前向传播
y = w1*x1 + w2*x2
predicted = sigmoid(y)
err = error(predicted, target)
```

第三个变化是关于反向传播，即计算SOP相对于两个权重的导数。在第3章中，只有一个权重，因此只计算了一个导数，即SOP相对于权重的导数。在这个例子中，有2个权重，因此计算了2个导数，每个权重一个。为了继续，这里是实现反向传播的代码。

```python
### 反向传播
g1 = error_predicted_deriv(predicted, target)

g2 = activation_sop_deriv(predicted)

g3w1 = sop_w_deriv(x1)
g3w2 = sop_w_deriv(x2)

gradw1 = g3w1*g2*g1
gradw2 = g3w2*g2*g1

w1 = update_w(w1, gradw1, learning_rate)
w2 = update_w(w2, gradw2, learning_rate)
```

变量`g3w1`计算SOP到`w1`的导数，变量`g3w2`计算SOP到`w2`的导数。用于更新每个权重的梯度在`gradw1`和`gradw2`这两个变量中计算。最后，需要两次调用`update_w()`函数来更新两个权重。

此时，已经讨论了使第3章中的实现适用于2个输入的必要更改。下一节将通过进入一个循环，多次更新权重，直到达到一个良好的状态，来训练ANN。

## 训练ANN

前面的代码只适用于1次迭代。使用循环，代码会重复多次迭代，在这些迭代中，权重可以被更新到更好的值，以减少误差。以下是新的代码。

```python
import numpy

def sigmoid(sop):
    return 1.0/(1+numpy.exp(-1*sop))

def error(predicted, target):
    return numpy.power(predicted-target, 2)

def error_predicted_deriv(predicted, target):
    return 2*(predicted-target)

def activation_sop_deriv(sop):
    return sigmoid(sop)*(1.0-sigmoid(sop))
```

```python
def sop_w_deriv(x):
    return x

def update_w(w, grad, learning_rate):
    return w - learning_rate*grad

x1=0.1
x2=0.4
target = 0.3
learning_rate = 0.1
w1=numpy.random.rand()
w2=numpy.random.rand()
print("Initial W : ", w1, w2)

for k in range(80000):
    # Forward Pass
    y = w1*x1 + w2*x2
    predicted = sigmoid(y)
    err = error(predicted, target)

    # Backward Pass
    g1 = error_predicted_deriv(predicted, target)

    g2 = activation_sop_deriv(predicted)

    g3w1 = sop_w_deriv(x1)
    g3w2 = sop_w_deriv(x2)

    gradw1 = g3w1*g2*g1
    gradw2 = g3w2*g2*g1

    w1 = update_w(w1, gradw1, learning_rate)
    w2 = update_w(w2, gradw2, learning_rate)

    print(predicted)
```

图4.2展示了人工神经网络的预测值如何逐步变化，直到达到期望输出值0.3。在大约5000次迭代后，网络能够做出正确的预测。请记住，改变学习率可能会增加或减少达到期望输出所需的迭代次数。图4.3展示了误差如何随迭代次数变化。在5000次迭代后，误差为0.0。至此，一个用于处理2个输入的人工神经网络已在前向和后向（梯度下降）传递中得到实现。在下一节中，将扩展之前的实现，使算法能够处理10个输入。之后，将构建一个能处理任意数量输入的人工神经网络。

![](img/7cb7430374f31195cd5213ade532fcf7_61_0.png)

**图 4.2** 对于[图 4.1](Fig. 4.1)中的人工神经网络架构，网络预测值随迭代次数的变化。

![](img/7cb7430374f31195cd5213ade532fcf7_61_1.png)

**图 4.3** 对于[图 4.1](Fig. 4.1)中的人工神经网络架构，网络误差随迭代次数的变化。

# 具有10个输入和1个输出的人工神经网络

具有10个输入和1个输出的网络架构在图4.4中以图形方式表示。有10个输入，`X1`到`X10`，以及10个权重，`W1`到`W10`。每个输入`Xi`都有其对应的权重`Wi`。为此类架构构建人工神经网络的算法与前面的示例类似，只是使用10个输入而非2个。

类似于实现具有2个输入的人工神经网络所做的3处更改，需要进行一些更改才能使其适用于10个输入。第一个更改是准备初始权重。因为有10个输入，所以会有10个权重，每个输入对应一个权重。其实现只需重复代码行即可。

第二个更改是在前向传递中计算SOP。因为有10个输入和10个权重，SOP是10个输入`Xi`与其对应权重`Wi`乘积之和。SOP将根据以下公式计算。

![](img/7cb7430374f31195cd5213ade532fcf7_62_0.png)

图 4.4 具有10个输入和1个输出的人工神经网络架构。

$$SOP = W_1X_1 + W_2X_2 + W_3X_3 + W_4X_4 + W_5X_5 + W_6X_6 + W_7X_7 + W_8X_8 + W_9X_9 + W_{10}X_{10}$$

关于后向传递，将会有10个导数链，每个用于生成10个权重中每一个的梯度。需要计算的导数链总结在以下公式中。它们的实现不过是重复一些代码行。

很明显，前2个导数对所有权重都是固定的，但最后一个导数（SOP对权重）会因每个权重而异。

$$\frac{dError}{dW_1} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_1}$$

$$\frac{dError}{dW_2} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_2}$$

$$\frac{dError}{dW_3} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_3}$$

$$\frac{dError}{dW_4} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_4}$$

$$\frac{dError}{dW_5} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_5}$$

$$\frac{dError}{dW_6} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_6}$$

$$\frac{dError}{dW_7} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_7}$$

$$\frac{dError}{dW_8} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_8}$$

$$\frac{dError}{dW_9} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_9}$$

$$\frac{dError}{dW_{10}} = \frac{dError}{dPredicted} \cdot \frac{dPredicted}{dSOP} \cdot \frac{dSOP}{dW_{10}}$$

适用于任意权重的通用导数链由以下公式给出。只需将`i`替换为权重的索引即可。

$$\frac{dError}{dW_i} = \frac{dError}{dPredicted} \frac{dPredicted}{dSOP} \frac{dSOP}{dW_i}$$

在仅有2个输入的示例中，只有2个权重，因此存在以下情况：

- 1. 用于指定2个输入中每一个值的2行代码。
- 2. 用于初始化2个权重的2行代码。
- 3. 通过求和2个输入与2个权重之间的乘积来计算`SOP`。
- 4. 用于计算`SOP`对2个权重导数的2行代码。
- 5. 用于计算2个权重梯度的2行代码。
- 6. 用于更新2个权重的2行代码。

在此示例中，10行代码将替代这2行代码，因此将存在以下情况：

- 1. 用于指定10个输入值的10行代码。
- 2. 用于初始化10个权重的10行代码。
- 3. 通过求和10个输入与10个权重之间的乘积来计算`SOP`。
- 4. 用于计算`SOP`对10个权重导数的10行代码。
- 5. 用于计算10个权重梯度的10行代码。
- 6. 用于更新10个权重的10行代码。

以下列出了在前向和后向传递中实现具有10个输入的人工神经网络的代码：

```python
import numpy

def sigmoid(sop):
    return 1.0/(1+numpy.exp(-1*sop))

def error(predicted, target):
    return numpy.power(predicted-target, 2)

def error_predicted_deriv(predicted, target):
    return 2*(predicted-target)

def sigmoid_sop_deriv(sop):
    return sigmoid(sop)*(1.0-sigmoid(sop))

def sop_w_deriv(x):
    return x

def update_w(w, grad, learning_rate):
    return w - learning_rate*grad

x1=0.1
x2=0.4
x3=4.1
x4=4.3
x5=1.8
x6=2.0
x7=0.01
x8=0.9
x9=3.8
x10=1.6

target = 0.3
learning_rate = 0.01

w1=numpy.random.rand()
w2=numpy.random.rand()
w3=numpy.random.rand()
w4=numpy.random.rand()
w5=numpy.random.rand()
w6=numpy.random.rand()
w7=numpy.random.rand()
w8=numpy.random.rand()
w9=numpy.random.rand()
w10=numpy.random.rand()

print("Initial W : ", w1, w2, w3, w4, w5, w6, w7, w8, w9, w10)

### Forward Pass
y = w1*x1 + w2*x2 + w3*x3 + w4*x4 + w5*x5 + w6*x6 + w7*x7 + w8*x8 + w9*x9 + w10*x10
predicted = sigmoid(y)
err = error(predicted, target)

### Backward Pass
g1 = error_predicted_deriv(predicted, target)
g2 = sigmoid_sop_deriv(y)

g3w1 = sop_w_deriv(x1)
g3w2 = sop_w_deriv(x2)
g3w3 = sop_w_deriv(x3)
g3w4 = sop_w_deriv(x4)
g3w5 = sop_w_deriv(x5)
g3w6 = sop_w_deriv(x6)
g3w7 = sop_w_deriv(x7)
g3w8 = sop_w_deriv(x8)
g3w9 = sop_w_deriv(x9)
g3w10 = sop_w_deriv(x10)

gradw1 = g3w1*g2*g1
gradw2 = g3w2*g2*g1
gradw3 = g3w3*g2*g1
gradw4 = g3w4*g2*g1
gradw5 = g3w5*g2*g1
gradw6 = g3w6*g2*g1
gradw7 = g3w7*g2*g1
gradw8 = g3w8*g2*g1
gradw9 = g3w9*g2*g1
gradw10 = g3w10*g2*g1

w1 = update_w(w1, gradw1, learning_rate)
w2 = update_w(w2, gradw2, learning_rate)
w3 = update_w(w3, gradw3, learning_rate)
w4 = update_w(w4, gradw4, learning_rate)
w5 = update_w(w5, gradw5, learning_rate)
w6 = update_w(w6, gradw6, learning_rate)
w7 = update_w(w7, gradw7, learning_rate)
w8 = update_w(w8, gradw8, learning_rate)
w9 = update_w(w9, gradw9, learning_rate)
w10 = update_w(w10, gradw10, learning_rate)

print(predicted)
```

负责准备10个输入的部分如下所示。请注意，输出和学习率无需更改。它们的值可以保持不变，也可以选择其他值。

需要注意的是，每增加一个新的输入，就需要添加一个新的变量。特别是当有数百甚至数千个输入时，这会非常繁琐。你能想象如何更好地组织这些内容吗？这将在后面的章节中讨论。

```python
x1 = 0.1
x2 = 0.4
x3 = 4.1
x4 = 4.3
x5 = 1.8
x6 = 2.0
```


它是一个高级神经网络 API，有助于广泛使用深度学习和人工智能。它运行在多个底层库之上，包括`TensorFlow`、`Theano`等。`Keras`代码是可移植的；我们可以在`Keras`中实现一个神经网络，使用`Theano`或`TensorFlow`作为后端，而无需更改代码。

### 实现

在这个深度学习实现中，我们的目标是预测某家银行的客户流失或流失数据——哪些客户可能离开该银行服务。使用的数据集相对较小，包含10000行和14列。我们使用Anaconda发行版，以及`Theano`、`TensorFlow`和`Keras`等框架。`Keras`构建在`Tensorflow`和`Theano`之上，它们作为其后端运行。

#### 人工神经网络

##### 安装Theano

```
pip install --upgrade theano
```

##### 安装Tensorflow

```
pip install –upgrade tensorflow
```

##### 安装Keras

```
pip install --upgrade keras
```

#### 步骤1：数据预处理

```python
# 导入库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# 导入数据库
dataset = pd.read_csv('Churn_Modelling.csv')
```

#### 步骤2

我们创建数据集特征和目标变量的矩阵，目标变量是第14列，标记为“Exited”。

数据的初始外观如下所示——

```python
X = dataset.iloc[:, 3:13].values
Y = dataset.iloc[:, 13].values
```

`X`

输出

![步骤输出](img/Image00017.jpg)

#### 步骤3

`Y`

输出

```
array([1, 0, 1, ..., 1, 1, 0], dtype = int64)
```

#### 步骤4

我们通过编码字符串变量来简化分析。我们使用`ScikitLearn`函数`LabelEncoder`自动将列中的不同标签编码为0到`n_classes-1`之间的值。

```python
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

labelencoder_X_1 = LabelEncoder()
X[:,1] = labelencoder_X_1.fit_transform(X[:,1])

labelencoder_X_2 = LabelEncoder()
X[:, 2] = labelencoder_X_2.fit_transform(X[:, 2])
```

`X`

输出

![步骤4输出](img/Image00018.jpg)

在上面的输出中，国家名称被替换为0、1和2；而男性和女性被替换为0和1。

#### 步骤5：标记编码数据

我们使用相同的`ScikitLearn`库和另一个名为`OneHotEncoder`的函数，只需传递列号即可创建虚拟变量。

```python
onehotencoder = OneHotEncoder(categorical_features = [1])
X = onehotencoder.fit_transform(X).toarray()
X = X[:, 1:]
```

`X`

现在，前2列代表国家，第4列代表性别。

输出

![步骤5输出](img/Image00019.jpg)

我们总是将数据分为训练和测试部分；我们在训练数据上训练模型，然后在测试数据上检查模型的准确性，这有助于评估模型的效率。

#### 步骤6

我们使用`ScikitLearn`的`train_test_split`函数将数据分为训练集和测试集。我们将训练与测试的分割比例保持为80:20。

```python
# 将数据集分为训练集和测试集
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2)
```

一些变量的值以千为单位，而另一些变量的值以十或个为单位。我们对数据进行缩放，使其更具代表性。

#### 步骤7

在此代码中，我们使用`StandardScaler`函数来拟合和转换训练数据。我们标准化缩放，以便使用相同的拟合方法来转换/缩放测试数据。

```python
# 特征缩放
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)
```

输出

![步骤7输出](img/Image00020.jpg)

数据现在已正确缩放。最后，我们完成了数据预处理。现在，我们将开始构建模型。

#### 步骤8

我们在这里导入所需的模块。我们需要`Sequential`模块来初始化神经网络，以及`dense`模块来添加隐藏层。

```python
# 导入Keras库和包
import keras
from keras.models import Sequential
from keras.layers import Dense
```

#### 步骤9

我们将模型命名为`Classifier`，因为我们的目标是分类客户流失。然后我们使用`Sequential`模块进行初始化。

```python
# 初始化神经网络
classifier = Sequential()
```

#### 步骤10

我们使用`dense`函数逐个添加隐藏层。在下面的代码中，我们将看到许多参数。

我们的第一个参数是`output_dim`。它是添加到此层的节点数。`init`是随机梯度下降的初始化。在神经网络中，我们为每个节点分配权重。在初始化时，权重应接近零，我们使用`uniform`函数随机初始化权重。`input_dim`参数仅在第一层需要，因为模型不知道我们输入变量的数量。这里输入变量的总数是11。在第二层，模型自动从第一隐藏层知道输入变量的数量。

执行以下代码行以添加输入层和第一个隐藏层——

```python
classifier.add(Dense(units = 6, kernel_initializer = 'uniform', activation = 'relu', input_dim = 11))
```

执行以下代码行以添加第二个隐藏层——

```python
classifier.add(Dense(units = 6, kernel_initializer = 'uniform', activation = 'relu'))
```

执行以下代码行以添加输出层——

```python
classifier.add(Dense(units = 1, kernel_initializer = 'uniform', activation = 'sigmoid'))
```

#### 步骤11：编译ANN

到目前为止，我们已经向分类器添加了多个层。现在我们将使用`compile`方法编译它们。最终编译中添加的参数控制整个神经网络。

因此，我们需要在此步骤中小心。

以下是参数的简要说明。

第一个参数是`Optimizer`。这是用于找到最优权重集的算法。该算法称为`随机梯度下降(SGD)`。这里我们使用几种类型中的一种，称为“Adam优化器”。`SGD`依赖于损失，因此我们的第二个参数是损失。如果我们的因变量是二元的，我们使用称为`binary_crossentropy`的对数损失函数，如果我们的因变量在输出中有两个以上的类别，那么我们使用`categorical_crossentropy`。我们希望基于`accuracy`提高神经网络的性能，因此我们添加`metrics`作为准确性。

```python
# 编译神经网络
classifier.compile(optimizer = 'adam', loss = 'binary_crossentropy', metrics = ['accuracy'])
```

#### 步骤12

此步骤需要执行许多代码。

##### 将ANN拟合到训练集

我们现在在训练数据上训练模型。我们使用`fit`方法来拟合模型。我们还优化权重以提高模型效率。为此，我们必须更新权重。`Batch size`是我们更新权重之后的观测数。`Epoch`是迭代的总次数。批量大小和时期的值是通过试错法选择的。

```python
classifier.fit(X_train, y_train, batch_size = 10, epochs = 50)
```

##### 进行预测和评估模型

```python
# 预测测试集结果
y_pred = classifier.predict(X_test)
y_pred = (y_pred > 0.5)
```

# 预测单个新观测值

```python
# 预测单个新观测值
"""我们的目标是预测具有以下数据的客户是否会离开银行：
地理：西班牙
信用评分：500
性别：女性
年龄：40
任期：3
余额：50000
产品数量：2
拥有信用卡：是
是活跃会员：是
```

#### 步骤13：预测测试集结果

预测结果将为您提供客户离开公司的概率。我们将该概率转换为二进制0和1。

```python
# 预测测试集结果
y_pred = classifier.predict(X_test)
y_pred = (y_pred > 0.5)

new_prediction = classifier.predict(sc.transform(np.array([[0.0, 0, 500, 1, 40, 3, 50000, 2, 1, 1, 40000]])))
new_prediction = (new_prediction > 0.5)
```

#### 步骤14

这是最后一步，我们评估模型性能。我们已经有了原始结果，因此可以构建混淆矩阵来检查模型的准确性。

##### 制作混淆矩阵

```python
from sklearn.metrics import confusion_matrix
cm = confusion_matrix(y_test, y_pred)
print (cm)
```

输出

```
loss: 0.3384 acc: 0.8605
[ [1541 54]
[230 175] ]
```

从混淆矩阵中，可以计算出我们模型的准确性——

`Accuracy = (1541 + 175) / 2000 = 0.858`

我们达到了85.8%的准确率，这很好。

### 前向传播算法

在本节中，我们将学习如何编写代码来为简单的神经网络执行前向传播（预测）——

![前向传播算法](img/Image00021.jpg)

每个数据点都是一个客户。第一个输入是他们有多少个账户，第二个输入是他们有多少个孩子。该模型将预测用户在未来一年内进行多少次交易。

输入数据预加载为`input_data`，权重在一个名为`weights`的字典中。隐藏层中第一个节点的权重数组在`weights['node_0']`中，第二个节点的权重数组在`weights['node_1']`中。

馈入输出节点的权重在`weights`中可用。

#### 修正线性激活函数

“激活函数”是在每个节点上工作的函数。它将节点的输入转换为某种输出。

修正线性激活函数（称为`ReLU`）在高性能网络中被广泛使用。此函数接受单个数字作为输入，如果输入为负则返回0，如果输入为正则返回输入作为输出。

以下是一些示例——

# ReLU函数与神经网络前向传播

## ReLU函数定义

*   `relu(4) = 4`

*   `relu(-2) = 0`

我们填充`relu()`函数的定义：

*   我们使用`max()`函数来计算`relu()`的输出值。

*   我们将`relu()`函数应用于`node_0_input`以计算`node_0_output`。

*   我们将`relu()`函数应用于`node_1_input`以计算`node_1_output`。

```python
import numpy as np

input_data = np.array([-1, 2])
weights = {
    'node_0': np.array([3, 3]),
    'node_1': np.array([1, 5]),
    'output': np.array([2, -1])
}

node_0_input = (input_data * weights['node_0']).sum()
node_0_output = np.tanh(node_0_input)

node_1_input = (input_data * weights['node_1']).sum()
node_1_output = np.tanh(node_1_input)

hidden_layer_output = np.array(node_0_output, node_1_output)
output = (hidden_layer_output * weights['output']).sum()
print(output)

def relu(input):
    '''Define your relu activation function here'''
    # Calculate the value for the output of the relu function: output
    output = max(input, 0)
    # Return the value just calculated
    return output

# Calculate node 0 value: node_0_output
node_0_input = (input_data * weights['node_0']).sum()
node_0_output = relu(node_0_input)

# Calculate node 1 value: node_1_output
node_1_input = (input_data * weights['node_1']).sum()
node_1_output = relu(node_1_input)

# Put node values into array: hidden_layer_outputs
hidden_layer_outputs = np.array([node_0_output, node_1_output])

# Calculate model output (do not apply relu)
model_output = (hidden_layer_outputs * weights['output']).sum()
print(model_output)
```

输出：

```
0.9950547536867305
-3
```

### 将网络应用于多个观测值/数据行

在本节中，我们将学习如何定义一个名为`predict_with_network()`的函数。该函数将为多个数据观测值生成预测，这些观测值取自上述网络作为`input_data`。使用了上述网络中给出的权重。`relu()`函数定义也被使用。

让我们定义一个名为`predict_with_network()`的函数，它接受两个参数 - `input_data_row`和`weights` - 并从网络返回一个预测作为输出。

我们计算每个节点的输入和输出值，将它们存储为：`node_0_input`、`node_0_output`、`node_1_input`和`node_1_output`。

要计算节点的输入值，我们将相关的数组相乘并计算它们的和。

要计算节点的输出值，我们将`relu()`函数应用于节点的输入值。我们使用一个`for`循环来遍历`input_data`：

我们还使用我们的`predict_with_network()`为`input_data`的每一行 - `input_data_row` - 生成预测。我们还将每个预测附加到`results`。


并将所有值求和。得到的值将传递到下一层，直到到达输出层。

当给神经网络一个输入时，它会返回一个输出。在第一次尝试时，它无法自己得到正确的输出（除非运气好），这就是为什么在学习阶段，每个输入都带有其标签，说明神经网络应该猜出什么输出。如果选择正确，当前的参数将被保留，并给出下一个输入。然而，如果得到的输出与标签不匹配，权重就会被改变。这些是学习阶段唯一可以改变的变量。这个过程可以想象成多个按钮，每次输入猜错时，这些按钮都会被调整到不同的可能性。为了确定修改哪个权重更好，会执行一个称为“反向传播”的特定过程。

以下是在Python中创建一个简单神经网络的代码：

```python
model.add(Dense(64, input_dim=Y_position, activation='relu'))
```

以下代码告诉Python向神经网络添加一层包含64个神经元的层。我们可以通过添加更多神经元层来堆叠模型，或者简单地增加神经元的数量。这可以看作是增加大脑中的“神经元”数量，从而提高学习能力。

```python
#Model 5: neural network
print("Neural Network")
print("============================")
model = Sequential()
model.add(Dense(64, input_dim=Y_POSITION, activation='relu'))
model.add(Dense(64, activation='relu'))
model.add(Dropout(0.2))
model.add(Dense(1, activation='relu'))
# Compile mode
# https://www.tensorflow.org/guide/keras/train_and_evaluate
model.compile(loss='MSE', optimizer='Adamax', metrics=['accuracy'])
# Fit the model
model.fit(X_train, y_train, epochs=300, batch_size=5, verbose=0)
# evaluate the model
predictions5 = model.predict(X_train)
RMSE_train5 = mean_squared_error(y_train, predictions5)
print("Neural Network TrainSet: RMSE {}".format(RMSE_train5))
print("========================================")
predictions5 = model.predict(X_test)
RMSE_test5 = mean_squared_error(y_test, predictions5)
print("Neural Network TestSet: RMSE {}".format(RMSE_test5))
print("========================================")
```

```
Neural Network
========================================
Neural Network TrainSet: RMSE 0.02496122448979592
========================================
Neural Network TestSet: RMSE 0.032824
========================================
```

## 2.5 提升回归性能

### 2.5.1 箱线图

箱线图是一种基于五数概括（“最小值”、第一四分位数(Q1)、中位数、第三四分位数(Q3)和“最大值”）来显示数据分布的标准方式，如图2.5所示。它告诉你关于异常值的信息及其数值。它还可以告诉你数据是否对称、数据分组有多紧密，以及数据是否存在偏斜以及偏斜程度。

![](img/7fe4c7494eebae2dfeaabc0a979afc60_32_0.png)

![](img/7fe4c7494eebae2dfeaabc0a979afc60_33_0.png)

图2.6 箱线图示例 [2]

图2.6展示了箱线图如何表示正态分布中的值：

如图所示，箱线图是可视化数据集的好方法。现在，让我们尝试使用箱线图来移除异常值。这可以使用`pandas`数据框轻松实现。但请注意，数据集必须是数值型的才能这样做。

箱线图代码：

```python
import seaborn as sns
import pandas as pd
boxplot = df.boxplot()
```

![](img/7fe4c7494eebae2dfeaabc0a979afc60_34_0.png)

如图2.7所示，第0列中存在异常值，这些值是极大或极小的值。这会使我们的数据集产生偏斜。数据集中存在异常值的一个后果是，我们的模型无法学习到正确的参数。因此，这会导致预测效果变差。

### 2.5.2 移除异常值

以下代码移除了超过第99百分位数的异常值。结果如图2.8所示。

```python
quantile99 = df.iloc[:,0].quantile(0.99)
df1 = df[df.iloc[:,0] < quantile99]
df1.boxplot()
```

接下来，让我们对低于第1百分位数的值应用此操作。

```python
quantile1 = df.iloc[:,0].quantile(0.01)
quantile99 = df.iloc[:,0].quantile(0.99)
df2 = df[(df.iloc[:,0] > quantile1) & (df.iloc[:,0] < quantile99)]
df2.boxplot()
```

如图2.9所示，我们已成功从数据中移除了第99百分位数的异常值。

### 2.5.3 移除缺失值

要删除所有包含`NaN`值的行，你可以使用：

```python
df.dropna()
```

```python
df1 = df1.dropna()
```

### 2.5.4 特征重要性

除了数据清洗，我们还可以应用我们认为重要的变量。一种方法是通过随机森林树的特征重要性。在许多用例中，拥有一个准确且可解释的模型同样重要。通常，除了想知道模型的房价预测结果外，我们还想知道为什么预测值如此高或如此低，以及哪些特征对预测结果影响最大。另一个例子可能是预测客户流失——拥有一个能成功预测哪些客户容易流失的模型固然很好，但识别出哪些变量很重要，可以帮助我们及早发现问题，甚至可能改进产品或服务。

了解机器学习模型指示的特征重要性可以从多个方面使你受益，例如：

- 1. 通过更好地理解模型的逻辑，你不仅可以验证其正确性，还可以通过只关注重要变量来改进模型。

- 2. 上述方法可用于变量选择——你可以移除那些不那么显著的`x`变量，并在更短的训练时间内获得相似或更好的性能。

- 3. 在某些业务场景中，为了可解释性而牺牲一些准确性是合理的。例如，当银行拒绝贷款申请时，它必须有一个决策依据，这个依据也可以向客户展示。

我们可以使用以下代码获取特征重要性：

```python
importances = RF.feature_importances_
```

然后，我们可以对特征重要性进行排序以进行排名和索引。

```python
indices = numpy.argsort(importances)[::-1]
```

```python
import numpy
RF = model3
importances = RF.feature_importances_
std = numpy.std([tree.feature_importances_ for tree in RF.estimators_],axis=0)
indices = numpy.argsort(importances)[::-1]

# 打印特征排名
print("Feature ranking:")

for f in range(X.shape[1]):
    print("%d. feature (Column index) %s (%f)" % (f + 1, indices[f], importances[indices[f]]))
```

```
Feature ranking:
1. feature (Column index) 3 (0.346682)
2. feature (Column index) 1 (0.217437)
3. feature (Column index) 0 (0.174081)
4. feature (Column index) 4 (0.172636)
5. feature (Column index) 2 (0.089163)
```

让我们使用前3个特征重新训练另一个模型。在这里，我们训练模型的时间更短，但由于特征减少，RMSE并未受到影响。

```python
indices_top3 = indices[:3]
print(indices_top3)
dataset=df
df = pd.DataFrame(df)

Y_position = 5
TOP_N_FEATURE = 3

X = dataset.iloc[:,indices_top3]
Y = dataset.iloc[:,Y_position]
# 创建模型
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20, random_state=2020)
```

```python
#模型1：线性回归

model1 = linear_model.LinearRegression()
model1.fit(X_train, y_train)
y_pred_train1 = model1.predict(X_train)
print("Regression")
print("============================")
RMSE_train1 = mean_squared_error(y_train,y_pred_train1)

print("Regression TrainSet: RMSE {}".format(RMSE_train1))
print("============================")
y_pred1 = model1.predict(X_test)
RMSE_test1 = mean_squared_error(y_test,y_pred1)
print("Regression Testset: RMSE {}".format(RMSE_test1))
print("============================")
```

```
[3 1 0]
Regression
============================
Regression TrainSet: RMSE 0.0027952079052752685
============================
Regression Testset: RMSE 0.004341758028139643
============================
```

### 练习

我们将使用此数据集[1]：

https://www.kaggle.com/datasets/ashydv/advertising-dataset

广告数据集包含产品的销售量（以千为单位）以及在电视、广播和报纸上的广告支出（以千美元为单位）。

在这个练习中，尝试根据分配给各种广告媒介的广告预算来预测产生的销售量。

在这里，你可以通过创建、测试和调整各种回归模型的性能，将所学知识付诸实践。

```python
import pandas as pd
df = pd.read_csv('advertising.csv')
df.head()
```

| TV | Radio | Newspaper | Sales |
|---|---|---|---|
| 0 | 230.1 | 37.8 | 69.2 | 22.1 |
| 1 | 44.5 | 39.3 | 45.1 | 10.4 |
| 2 | 17.2 | 45.9 | 69.3 | 12.0 |
| 3 | 151.5 | 41.3 | 58.5 | 16.5 |
| 4 | 180.8 | 10.8 | 58.4 | 17.9 |

### 参考文献

- 1. Ashish (2019) Advertising dataset. https://www.kaggle.com/datasets/ashydv/advertising-dataset

- 2. Galarnyk M (2019) Understanding boxplots - KDnuggets. In: KDnuggets. https://www.kdnuggets.com/understanding-boxplots.html. Accessed 27 Apr 2023

- 3. Nicholson C (2023) Decision tree. In: Pathmind. http://wiki.pathmind.com/decision-tree. Accessed 27 Apr 2023

- 4. Stanford University (2013) Unsupervised feature learning and deep learning tutorial. In: Unsupervised Feature Learning and Deep Learning Tutorial. http://ufldl.stanford.edu/tutorial/supervised/MultiLayerNeuralNetworks/. Accessed 27 Apr 2023

- 5. Vigen T (2013) Spurious correlations. In: Spurious Correlations. http://tylervigen.com/spurious-correlations. Accessed 27 Apr 2023

# 第3章

## 分类

学习成果

- 了解分类与回归的区别。能够区分分类和回归问题。

- 学习并应用使用`sklearn`和`keras`进行分类任务的基本模型。

- 学习数据处理技术以获得更好的分类结果。

我们之前学习了回归。现在，让我们来看看分类。从根本上说，分类是关于预测标签，而回归是关于预测数量。

分类预测建模是近似一个从输入变量（`X`）到离散输出变量（`y`）的映射函数（`f`）的任务。输出变量通常被称为标签或类别。映射函数预测给定观测值的类别或类别。

例如，一封电子邮件文本可以被分类为属于两个类别之一：“垃圾邮件”和“非垃圾邮件”。分类可以具有实值或离散输入变量。

以下是不同类型的分类问题：

- 具有两个类别的问题通常称为二类或二元分类问题。

- 具有两个以上类别的问题通常称为多类分类问题。

- 一个样本被分配多个类别的问题称为多标签分类问题。

分类模型通常预测一个连续值作为给定样本属于每个输出类别的概率。这些概率可以被解释为给定样本属于每个类别的可能性或置信度。预测概率可以通过选择具有最高概率的类别标签转换为类别值。

例如，一封特定的电子邮件文本可能被分配为“垃圾邮件”的概率为0.1，为“非垃圾邮件”的概率为0.9。我们可以通过选择“非垃圾邮件”标签（因为它具有最高的预测可能性）将这些概率转换为类别标签。

有许多方法可以评估分类预测模型的能力，但最常见的方法可能是计算分类准确率。

分类准确率是正确分类的样本占所有预测的百分比。

例如，如果一个分类预测模型进行了5次预测，其中3次正确，2次错误，那么仅基于这些预测的模型分类准确率将是：

```
accuracy = correct predictions / total predictions * 100
accuracy = 3 / 5 * 100
accuracy = 60%
```

能够学习分类预测模型的算法称为分类算法。

数据集：“Diabetes (Edited).csv”

你可以从这个链接获取数据集 https://www.dropbox.com/s/ggxo241uog06yhj/Diabetes%20%28Edited%29.csv?dl=0

此外，你可以在`google colab`中运行以下代码来下载数据集：

```
!wget https://www.dropbox.com/s/ggxo241uog06yhj/Diabetes%20%28Edited%29.csv?dl=0 -O --quiet "Diabetes (Edited).csv"
```

```python
from keras.models import Sequential
from keras.layers import Dense, Dropout
from sklearn.metrics import classification_report, confusion_matrix
from sklearn.model_selection import train_test_split
import numpy
from sklearn import linear_model
from sklearn import preprocessing
from sklearn import tree
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
import pandas as pd
import csv
```

使用`TensorFlow`后端。

首先，我们将处理数据预处理。对于数值数据，通常我们通过缩放来进行预处理。在我们的示例中，我们应用了标准缩放器，这是一种流行的预处理技术。

标准化是一种通过移除每个特征的均值来使数据中心化，然后通过除以（非常量）特征的标准差来进行缩放的变换。数据标准化后，均值将为零，标准差为一。

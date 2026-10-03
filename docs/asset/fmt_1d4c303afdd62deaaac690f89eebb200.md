
`preds = gnb.predict(test)`
`print(preds)`

```
[1 0 0 1 1 0 0 0 1 1 1 0 1 0 1 0 1 1 1 0 1 1 0 1 1 1 1
1 1
 0 1 1 1 1 1 1 0 1 0 1 1 0 1 1 1 1 1 1 1 0 0 1 1 1 1
1 0
 0 1 1 0 0 1 1 1 0 0 1 1 0 0 1 0 1 1 1 1 1 1 0 1 1 0 0
0 0
 0 1 1 1 1 1 1 1 1 0 0 1 0 0 1 0 0 1 1 1 0 1 1 0 1 1 0
0 0
 1 1 1 0 0 1 1 0 1 0 0 1 1 0 0 0 1 1 1 0 1 1 0 0 1 0 1
1 0
 1 0 0 1 1 1 1 1 1 1 0 0 1 1 1 1 1 1 1 1 1 1 1 0 1 1
1 0
 1 1 0 1 1 1 1 1 1 0 0 0 1 1 0 1 0 1 1 1 1 0 1 1 0 1 1
1 0]
```

```
1 0 0 1 1 1 1 1 1 1 0 1 1 1 1 1 0 1 0 0 1 1 0 1]
```

上述一系列的 0 和 1 是肿瘤类别（即恶性和良性）的预测值。

现在，通过比较两个数组，即 `test_labels` 和 `preds`，我们可以找出模型的准确率。我们将使用 `accuracy_score()` 函数来确定准确率。考虑以下命令：

```
from sklearn.metrics import accuracy_score
print(accuracy_score(test_labels,preds))
0.951754385965
```

结果显示，朴素贝叶斯分类器的准确率为 95.17%。

以上就是基于朴素贝叶斯高斯模型的机器学习分类器。

## 支持向量机 (SVM)

基本上，支持向量机 (SVM) 是一种监督机器学习算法，可用于回归和分类。SVM 的主要概念是将每个数据项绘制为 n 维空间中的一个点，其中每个特征的值是特定坐标的值。这里的 n 将是我们拥有的特征数量。以下是理解 SVM 概念的简单图形表示：

![](img/005cf0931d5d016c13cb097d61f0b6db_56_0.png)

在上图中，我们有两个特征。因此，我们首先需要在二维空间中绘制这两个变量，其中每个点有两个坐标，称为支持向量。这条线将数据分成两个不同的分类组。这条线将是分类器。

在这里，我们将使用 scikit-learn 和 iris 数据集来构建一个 SVM 分类器。Scikit-learn 库有 `sklearn.svm` 模块，并提供 `sklearn.svm.svc` 用于分类。下面展示了基于 4 个特征预测鸢尾花植物类别的 SVM 分类器。

## 数据集

我们将使用 iris 数据集，该数据集包含 3 个类别，每个类别有 50 个实例，其中每个类别指一种鸢尾花植物。每个实例有四个特征，即花萼长度、花萼宽度、花瓣长度和花瓣宽度。下面展示了基于 4 个特征预测鸢尾花植物类别的 SVM 分类器。

## 核函数

这是 SVM 使用的一种技术。基本上，这些是接受低维输入空间并将其转换为更高维空间的函数。它将不可分问题转换为可分问题。核函数可以是线性、多项式、rbf 和 sigmoid 中的任何一种。在这个例子中，我们将使用线性核。

现在让我们导入以下包：

```
import pandas as pd
import numpy as np
from sklearn import svm, datasets
import matplotlib.pyplot as plt
```

现在，加载输入数据：

```
iris = datasets.load_iris()
```

我们取前两个特征：

```
X = iris.data[:, :2]
y = iris.target
```

我们将使用原始数据绘制支持向量机边界。我们创建一个网格来进行绘制。

```
x_min, x_max = X[:, 0].min() - 1, X[:, 0].max() + 1
y_min, y_max = X[:, 1].min() - 1, X[:, 1].max() + 1
h = (x_max / x_min)/100
xx, yy = np.meshgrid(np.arange(x_min, x_max, h),
np.arange(y_min, y_max, h))
X_plot = np.c_[xx.ravel(), yy.ravel()]
```

我们需要给出正则化参数的值。

```
C = 1.0
```

我们需要创建 SVM 分类器对象。

```
svc_classifier = svm.SVC(kernel='linear',
C=C, decision_function_shape = 'ovr').fit(X, y)
Z = svc_classifier.predict(X_plot)
Z = Z.reshape(xx.shape)
plt.figure(figsize = (15, 5))
plt.subplot(121)
plt.contourf(xx, yy, Z, cmap = plt.cm.tab10, alpha = 0.3)
plt.scatter(X[:, 0], X[:, 1], c = y, cmap = plt.cm.Set1)
plt.xlabel('Sepal length')
plt.ylabel('Sepal width')
plt.xlim(xx.min(), xx.max())
plt.title('SVC with linear kernel')
```

![](img/005cf0931d5d016c13cb097d61f0b6db_58_0.png)

## 逻辑回归

基本上，逻辑回归模型是监督分类算法家族的成员之一。逻辑回归通过使用逻辑函数估计概率来衡量因变量和自变量之间的关系。

在这里，如果我们谈论因变量和自变量，那么因变量是我们要预测的目标类变量，而另一方面，自变量是我们用来预测目标类的特征。

在逻辑回归中，估计概率意味着预测事件发生的可能性。例如，店主希望预测进入商店的顾客是否会购买游戏机（例如）。顾客会有很多特征——性别、年龄等，店主会观察这些特征来预测发生的可能性，即购买游戏机的可能性。逻辑函数是用于构建具有各种参数的函数的 S 形曲线。

## 先决条件

在使用逻辑回归构建分类器之前，我们需要在系统上安装 Tkinter 包。可以从 https://docs.python.org/2/library/tkinter.html 安装。

现在，借助下面给出的代码，我们可以使用逻辑回归创建一个分类器：

首先，我们将导入一些包：

```
import numpy as np
from sklearn import linear_model
import matplotlib.pyplot as plt
```

现在，我们需要定义样本数据，可以按照以下方式完成：

```
X = np.array([[2, 4.8], [2.9, 4.7], [2.5, 5], [3.2,
5.5], [6, 5], [7.6, 4],
[3.2, 0.9], [2.9, 1.9],[2.4, 3.5], [0.5,
3.4], [1, 4], [0.9, 5.9]])
y = np.array([0, 0, 0, 1, 1, 1, 2, 2, 2, 3, 3, 3])
```

接下来，我们需要创建逻辑回归分类器，可以按照以下方式完成：

```
Classifier_LR = linear_model.LogisticRegression(solver
= 'liblinear', C = 75)
```

最后但同样重要的是，我们需要训练这个分类器：

```
Classifier_LR.fit(X, y)
```

现在，我们如何可视化输出？可以通过创建一个名为 `Logistic_visualize()` 的函数来完成：

```
def Logistic_visualize(Classifier_LR, X, y):
    min_x, max_x = X[:, 0].min() - 1.0, X[:, 0].max() +
1.0
    min_y, max_y = X[:, 1].min() - 1.0, X[:, 1].max() +
1.0
```

在上面的代码行中，我们定义了用于网格图的最小和最大值 X 和 Y。此外，我们将定义绘制网格图的步长。

```
mesh_step_size = 0.02
```

让我们如下定义 X 和 Y 值的网格图：

```
x_vals, y_vals = np.meshgrid(np.arange(min_x, max_x,
mesh_step_size),
np.arange(min_y, max_y,
mesh_step_size))
```

借助以下代码，我们可以在网格图上运行分类器：

```
output = classifier.predict(np.c_[x_vals.ravel(),
y_vals.ravel()])
output = output.reshape(x_vals.shape)
plt.figure()
plt.pcolormesh(x_vals, y_vals, output, cmap =
plt.cm.gray)

plt.scatter(X[:, 0], X[:, 1], c = y, s = 75, edgecolors
= 'black',
linewidth=1, cmap = plt.cm.Paired)
```

以下代码行将指定绘图的边界：

```
plt.xlim(x_vals.min(), x_vals.max())
plt.ylim(y_vals.min(), y_vals.max())
plt.xticks((np.arange(int(X[:, 0].min() - 1), int(X[:, 0].max() + 1), 1.0)))
plt.yticks((np.arange(int(X[:, 1].min() - 1), int(X[:, 1].max() + 1), 1.0)))
plt.show()
```

现在，运行代码后，我们将得到以下输出，逻辑回归分类器：

![](img/005cf0931d5d016c13cb097d61f0b6db_62_0.png)

## 决策树分类器

决策树本质上是一个二叉树流程图，其中每个节点根据某个特征变量分割一组观测值。

在这里，我们正在构建一个决策树分类器来预测男性或女性。我们将使用一个非常小的数据集，包含 19 个样本。这些样本将包含两个特征——'身高'和'头发长度'。

## 先决条件

要构建以下分类器，我们需要安装 `pydotplus` 和 `graphviz`。基本上，graphviz 是一个使用 dot 文件绘制图形的工具，而 `pydotplus` 是 Graphviz 的 Dot 语言的一个模块。它可以通过包管理器或 pip 安装。

现在，我们可以借助以下 Python 代码构建决策树分类器：

首先，让我们如下导入一些重要的库：

```
import pydotplus
from sklearn import tree
from sklearn.datasets import load_iris
from sklearn.metrics import classification_report
from sklearn import cross_validation
import collections
```

现在，我们需要如下提供数据集：

```
X =
[[165,19],[175,32],[136,35],[174,65],[141,28],[176,15],
[131,32],
[166,6],[128,32],[179,10],[136,34],[186,2],[126,25],[17
6,28],[112,38],
[169,9],[171,36],[116,25],[196,25]]
```

```
Y = 
['Man','Woman','Woman','Man','Woman','Man','Woman','Man','Woman',
'Man','Woman','Man','Woman','Woman','Woman','Man','Woman','Woman','Man']
data_feature_names = ['height','length of hair']

X_train, X_test, Y_train, Y_test = 
cross_validation.train_test_split
(X, Y, test_size=0.40, random_state=5)
```

提供数据集后，我们需要拟合模型，可以如下进行：

```
clf = tree.DecisionTreeClassifier()
clf = clf.fit(X,Y)
```

可以借助以下 Python 代码进行预测：

```
prediction = clf.predict([[133,37]])
print(prediction)
```

我们可以借助以下 Python 代码可视化决策树：

```
dot_data = tree.export_graphviz(clf,feature_names = 
data_feature_names,
                    out_file = None,filled = True,rounded = 
True)
graph = pydotplus.graph_from_dot_data(dot_data)
colors = ('orange', 'yellow')
edges = collections.defaultdict(list)

for edge in graph.get_edge_list():
    edges[edge.get_source()].append(int(edge.get_destination()))

for edge in edges: edges[edge].sort()

for i in range(2):dest = graph.get_node(str(edges[edge][i]))[0]
    dest.set_fillcolor(colors[i])
    graph.write_png('Decisiontree16.png')
```

它将为上述代码给出预测结果 `['Woman']` 并创建以下决策树：

![](img/005cf0931d5d016c13cb097d61f0b6db_66_0.png)

我们可以更改预测中的特征值来测试它。

## 随机森林分类器

众所周知，集成方法是将机器学习模型组合成更强大的机器学习模型的方法。随机森林，作为决策树的集合，是其中之一。它优于单个决策树，因为在保留预测能力的同时，它可以通过平均结果来减少过拟合。在这里，我们将在 scikit learn 癌症数据集上实现随机森林模型。

导入必要的包：

```
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.datasets import load_breast_cancer
cancer = load_breast_cancer()
import matplotlib.pyplot as plt
import numpy as np
```

现在，我们需要如下提供数据集：

```
cancer = load_breast_cancer()
X_train, X_test, y_train,
y_test = train_test_split(cancer.data, cancer.target,
random_state = 0)
```

提供数据集后，我们需要拟合模型，可以如下进行：

```
forest = RandomForestClassifier(n_estimators = 50,
random_state = 0)
forest.fit(X_train,y_train)
```

现在，获取训练集和测试集的准确率：如果我们增加估计器的数量，那么测试集的准确率也会提高。

```
print('Accuracy on the training
subset:({:.3f})',format(forest.score(X_train,y_train)))
print('Accuracy on the training
subset:({:.3f})',format(forest.score(X_test,y_test)))
```

## 输出

Accuracy on the training subset:(:.3f) 1.0

Accuracy on the training subset:(:.3f)

0.965034965034965

现在，像决策树一样，随机森林具有 `feature_importance` 模块，它比决策树能更好地展示特征权重。它可以如下绘制和可视化：

```
n_features = cancer.data.shape[1]

plt.barh(range(n_features),forest.feature_importances_,
align='center')

plt.yticks(np.arange(n_features),cancer.feature_names)

plt.xlabel('Feature Importance')

plt.ylabel('Feature')

plt.show()
```

![](img/005cf0931d5d016c13cb097d61f0b6db_68_0.png)

## 分类器的性能

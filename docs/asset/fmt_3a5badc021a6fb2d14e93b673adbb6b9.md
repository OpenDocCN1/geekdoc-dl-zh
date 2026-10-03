
# 支持向量机（SVM）

支持向量机（SVM）是最著名的监督学习算法。你总是从SVM开始学习机器学习。SVM算法可用于分类和回归问题。它由弗拉基米尔·纳乌莫维奇·瓦普尼克及其同事于20世纪90年代在AT&T贝尔实验室开发。它是基于统计学习框架的最稳健的预测方法之一。

图3.1展示了使用SVM解决两类分类问题的一个简单示例。你可以想象这两组数据是两种类型的花，水平轴和垂直轴是花瓣的长度和宽度值。SVM将在此数据上进行训练，并创建一个超平面来分隔这两组数据。在这种情况下，超平面是一条直线。SVM调整超平面的位置，以最大化到两组数据的间隔。间隔上的数据点称为`支持向量`。这是一个简单的二维线性分类问题。SVM也可以处理三维非线性分类问题，在这种情况下，超平面可能是一个平面或更复杂的曲面。

![图3.1：支持向量机，包含两组数据点、超平面（实线）、间隔（两条虚线之间）和支持向量（虚线上的圈出点）](img/0af3630b4fb74ae50fd5239700832216_90_0.png)

**图3.1：** 支持向量机，包含两组数据点、超平面（实线）、间隔（两条虚线之间）和支持向量（虚线上的圈出点）

以下是一个有趣的SVM教程，解释了SVM的工作原理以及如何在Scikit-Learn中使用SVM：

```
https://www.datacamp.com/community/tutorials/svm-classification-scikit-learn-python
```

现在让我们看一些Python SVM分类示例。在本章中，我们将使用Scikit-Learn库进行分类。你可以通过在命令行输入`pip install scikit-learn`来安装该库，如第2章所示。

## 示例 3.1：基于身高、体重和鞋码的SVM性别分类

示例 3.1 展示了一个基于身高、体重和鞋码的简单 SVM 性别分类示例。它首先使用 `from sklearn import svm` 导入 SVM 库。它使用一个名为 `x` 的数组来存储四组以厘米为单位的身高、以公斤为单位的体重和以英国尺码为单位的鞋码的值，并使用一个名为 `y` 的数组来存储四组已知的性别，0 代表男性，1 代表女性。然后，它训练 SVM 分类器，并对给定的身高、体重和鞋码 `[[160, 60, 7]]` 进行预测。

```python
#Example 3.1 Python SVM Classifications
from sklearn import svm
X = [[170, 70, 10], [180, 80,12], [170, 65, 8],[160, 55, 7]]
#Height [cm], Weight [kg], Shoesize [UK]
y = [0, 0, 1, 1]    #Gender, 0: Male, 1: Female
clf = svm.SVC()
clf.fit(X, y)
#Predict
p = clf.predict([[160, 60, 7]])
print(p)
```

运行代码后，你将得到以下输出；这里的 `[1]` 表示是女性：

```
[1]
```

**练习 3.1：** 修改示例 3.1 中的 Python 程序，使用六个 `X` 和 `y` 的样本。

## 鸢尾花数据集

鸢尾花数据集可能是分类问题中最广泛使用的示例。图 3.2 展示了三种不同类型的鸢尾花——变色鸢尾、山鸢尾和维吉尼亚鸢尾的照片，以及花萼和花瓣的位置。

**变色鸢尾及其花萼和花瓣的位置**

**山鸢尾**

(来源: https://upload.wikimedia.org/wikipedia/commons/7/70/Iris_setosa_var._setosa_%282594194341%29.jpg)

**维吉尼亚鸢尾**

(来源: https://en.wikipedia.org/wiki/Iris_virginica#/media/File:Iris_virginica_2.jpg)

![](img/0af3630b4fb74ae50fd5239700832216_92_0.png)

变色鸢尾及其花萼和花瓣的位置

(修改自来源: https://commons.wikimedia.org/wiki/File:Iris_versicolor_3.jpg)

![](img/0af3630b4fb74ae50fd5239700832216_92_1.png)

山鸢尾

(来源: https://upload.wikimedia.org/wikipedia/commons/7/7f/iris_setosa_var_setosa_%282594194341%29.jpg)

![](img/0af3630b4fb74ae50fd5239700832216_92_2.png)

维吉尼亚鸢尾

(来源: https://en.wikipedia.org/wiki/Iris_virginica#/media/File:Iris_virginica_2.jpg)

**图 3.2：** 三种不同类型的鸢尾花示例，变色鸢尾（上）、山鸢尾（中）和维吉尼亚鸢尾（下），以及花萼和花瓣的位置（修改自来源: https://commons.wikimedia.org/wiki/File:Iris_versicolor_3.jpg）

更多详情，请参阅以下关于鸢尾花和机器学习的有趣文章：

https://medium.com/analytics-vidhya/exploration-of-iris-dataset-using-scikit-learn-part-1-8ac5604937f8

## 示例 3.2：使用Scikit-Learn鸢尾花数据集的SVM分类

示例 3.2 展示了一个使用 Scikit-Learn 自带的鸢尾花数据集的 SVM 分类示例。它使用 `datasets.load_iris()` 加载鸢尾花数据集。

```python
#Example 3.2 Python SVM Iris Classifications
from sklearn import svm, datasets
iris = datasets.load_iris()
# Take the first two features: Sepal length and Sepal width
X = iris.data[:, :2]
y = iris.target #0: Setosa, 1: Versicolour, 2:Virginica
print(y)
clf = svm.SVC()
clf.fit(X, y)
#Predict the flower for a given Sepal length and width
p = clf.predict([[5.4, 3.2]])
print(p)
```

**练习 3.2：** 修改示例 3.2 中的 Python 程序，使其使用第三和第四个特征（花瓣长度和宽度）作为 `X`。将结果与示例 3.2 进行比较。

## 示例 3.3：从CSV文件读取数据的SVM分类

在机器学习中，数据通常以 CSV 格式保存。示例 3.3 展示了一个使用 `pd.read_csv()` 函数从名为 `iris.csv` 的 CSV 文件读取鸢尾花数据集的 SVM 分类示例。

```python
#Example 3.3 Python SVM Iris CSV Classifications
from sklearn import svm, datasets
import pandas as pd
df = pd.read_csv('iris.csv')
X = df.values[:,:2]
s = df['species']
d = dict([(y,x) for x,y in enumerate(sorted(set(s)))])
y = [d[x] for x in s]
clf = svm.SVC()
clf.fit(X, y)
#Predict the flower for a given Sepal length and width
p = clf.predict([[5.4, 3.2]])
print(p)
```

许多人在网上分享了他们的 CSV 数据集，例如 GitHub.com。你可以使用 `pd.read_csv()` 函数从 URL 读取数据，就像从本地文件读取一样。

## 示例 3.4：从URL读取数据的SVM分类

示例 3.4 展示了一个 SVM 分类示例，从 URL 读取鸢尾花数据集中的 CSV 文件。`pd.read_csv()` 函数读取的数据存储在一个名为 `df` 的变量中，该变量是 Pandas 的 dataframe 格式。dataframe 格式中有几个有用的函数。

- `df.shape` 包含有关数据大小、行数和列数的信息。
- `df.head(10)` 显示数据的前五行。默认情况下，`df.head()` 显示数据的前五行。
- `df.tail(10)` 显示数据的后五行。默认情况下，`df.tail()` 显示数据的后五行。
- `df.describe` 显示数据的摘要。
- `df.isna()` 或 `df.isnull()` 是一个显示非数字 (NAN) 或缺失数字的函数。`df.isna().sum()` 显示每列中 NAN 或缺失数字的数量。`df.isna().sum().sum()` 显示数据中 NAN 或缺失数字的总数。
- `df.dropna()` 移除 NAN。
- `df.groupby('species').size()` 显示每个物种的数量。
- `df.hist()` 绘制数据的直方图。
- `scatter_matrix()` 绘制数据的散点矩阵图。
- `pyplot.show()` 显示绘图。

### 示例 3.4 SVM4.PY 程序

```python
#Example 3.4 Python SVM Iris URL Classifications
from sklearn import svm, datasets
import pandas as pd
from matplotlib import pyplot
from pandas.plotting import scatter_matrix

df = pd.read_csv('https://gist.githubusercontent.com/curran/a08a1080b88344b0c8a7/raw/0e7a9b0a5d22642a06d3d5b9bcbad9890c8ee534/iris.csv')

print(df.shape)
print(df.head(10))
print(df.tail(10))
print(df.describe())
#count NAN
print(df.isna().sum().sum())
#drop NAN values
df = df.dropna()

print(df.groupby('species').size())
# histograms
df.hist()
pyplot.show()
# scatter plot matrix
scatter_matrix(df)
pyplot.show()

X = df.values[:,:2]
s = df['species']
d = dict([(y,x) for x,y in enumerate(sorted(set(s)))])
y = [d[x] for x in s]

clf = svm.SVC()
clf.fit(X, y)
#Predict the flower for a given Sepal length and width
p = clf.predict([[5.4, 3.2]])
print(p)
```

以下是上述程序的输出。这显示了数据的形状，150 行和 5 列。

```
(150, 5)
```

这显示了数据的前 10 行：

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |
| 5 | 5.4 | 3.9 | 1.7 | 0.4 | setosa |
| 6 | 4.6 | 3.4 | 1.4 | 0.3 | setosa |
| 7 | 5.0 | 3.4 | 1.5 | 0.2 | setosa |
| 8 | 4.4 | 2.9 | 1.4 | 0.2 | setosa |
| 9 | 4.9 | 3.1 | 1.5 | 0.1 | setosa |

这显示了数据的后 10 行：

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 140 | 6.7 | 3.1 | 5.6 | 2.4 | virginica |
| 141 | 6.9 | 3.1 | 5.1 | 2.3 | virginica |
| 142 | 5.8 | 2.7 | 5.1 | 1.9 | virginica |
| 143 | 6.8 | 3.2 | 5.9 | 2.3 | virginica |
| 144 | 6.7 | 3.3 | 5.7 | 2.5 | virginica |
| 145 | 6.7 | 3.0 | 5.2 | 2.3 | virginica |
| 146 | 6.3 | 2.5 | 5.0 | 1.9 | virginica |
| 147 | 6.5 | 3.0 | 5.2 | 2.0 | virginica |
| 148 | 6.2 | 3.4 | 5.4 | 2.3 | virginica |
| 149 | 5.9 | 3.0 | 5.1 | 1.8 | virginica |

这显示了数据的描述：

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| count | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| mean | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| std | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| min | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| max | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

这显示了具有 NAN 值的行数：

```
0
```

这显示了不同物种的行数：

```
species
setosa        50
versicolor    50
virginica     50
```

这显示了给定输入 (`[[5.4, 3.2]]`) 的预测结果（setosa）：

```
dtype: int64
[0]
```

图 3.3 展示了上述程序的直方图（上）和矩阵散点图（下）。在直方图中，y 轴显示样本数量，x 轴显示花萼长度、花萼宽度、花瓣长度和花瓣宽度的值。矩阵散点图显示了数据点在四个特征（花萼长度、花萼宽度、花瓣长度和花瓣宽度）两两对比下的二维散点图矩阵。这很有用，因为它提供了所有数据点在所有特征方面的概览，使你可以轻松地看到哪两个特征能更好地分离数据。例如，花瓣长度与花萼宽度的散点图将点分成两组的分离度最大，而在花瓣宽度与花萼长度的散点图中，一组数据在角落处聚集在一起。

在矩阵的对角线上，由于是同一特征与同一特征对比，因此显示的是该特征的直方图。

## 第二部分 ■ 机器学习与深度学习

![](img/0af3630b4fb74ae50fd5239700832216_97_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_97_1.png)

**图 3.3：** 示例 3.4 的直方图（上）和矩阵图（下）

## 练习 3.3

修改示例 3.4 中的 Python 程序，使其将所有数据点的前两个特征（花萼长度和花萼宽度）绘制为散点图。

## 乳腺癌数据集

乳腺癌数据集是另一个用于分类问题的流行数据集。示例 3.5 展示了如何使用 `load_breast_cancer()` 函数从 Scikit-Learn 库加载乳腺癌数据，然后在屏幕上打印特征名称、数据和目标名称。

### 示例 3.5 CANCER.PY 程序

```
#Example 3.5 Breast Cancer Data
from sklearn.datasets import load_breast_cancer

cancer = load_breast_cancer()
print(cancer['feature_names'])
print(cancer['data'])
print(cancer.target_names)
```

以下是乳腺癌数据集特征名称的输出。这里的每个特征都是一种测量类型，例如半径、大小、纹理、平滑度等。

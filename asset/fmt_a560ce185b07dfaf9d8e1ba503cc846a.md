
# 支持向量机（SVM）

## 线性 SVM 示例

首先，导入必要的包并生成一个线性可分的样本数据集：

```python
#Importing necessary packages
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import seaborn as sns; sns.set()

#Generating sample dataset having linearly separable data
from sklearn.datasets.samples_generator import make_blobs
X_data, y_data = make_blobs(n_samples=500, centers=2, random_state=0, cluster_std=0.30)
plt.scatter(X_data[:, 0], X_data[:, 1], c=y_data, s=30, cmap='winter');
```

![](img/Figure-2.11.jpg)

**图 2.11：** 具有线性可分数据的样本数据集

上述输出是一个包含 500 个样本和 2 个聚类的样本数据集。

接下来，实现判别式分类，即将各个类别从彼此中划分出来：

```python
# Implementing discriminative classification i.e. Dividing the classes from each other
xfit = np.linspace(-1, 3.5)
plt.scatter(X_data[:, 0], X_data[:, 1], c=y_data, s=30, cmap='winter')
for m, b in [(1, 0.65), (0.5, 1.6), (-0.2, 2.9)]:
    plt.plot(xfit, m * xfit + b, '-k')
plt.xlim(-1, 3.5);
```

![](img/Figure-2.12.jpg)

**图 2.12：** 判别式分类

为了找到最大间隔超平面（`MMH`），我们在每条线周围绘制一定宽度的间隔，直到最近的点：

```python
# In order to find MMH, drawing a margin of some width, up to the nearest point, around each line
xfit = np.linspace(-1, 3.5)
plt.scatter(X_data[:, 0], X_data[:, 1], c=y_data, s=30, cmap='winter')
for m, b, d in [(1, 0.65, 0.33), (0.5, 1.6, 0.55), (-0.2, 2.9, 0.2)]:
    yfit = m * xfit + b
    plt.plot(xfit, yfit, '-k')
    plt.fill_between(xfit, yfit - d, yfit + d, edgecolor='none', color='#AAAAAA', alpha=0.4)
plt.xlim(-1, 3.5);
```

![](img/Figure-2.13.jpg)

**图 2.13：** 具有一定宽度间隔的判别式分类

现在，训练算法。调用`SVC`类的`fit`方法：

```python
#Training the algorithm. Calling fit method of SVC class
from sklearn.svm import SVC # "Support vector classifier"
model = SVC(kernel='linear')
model.fit(X_data, y_data)

#Plotting the decision function for 2-dimensional SVC
def decision_function(model, ax=None, plot_support=True):
    if ax is None:
        ax = plt.gca()
    xlim = ax.get_xlim()
    ylim = ax.get_ylim()
    x = np.linspace(xlim[0], xlim[1], 30)
    y = np.linspace(ylim[0], ylim[1], 30)
    Y, X = np.meshgrid(y, x)
    xy = np.vstack([X.ravel(), Y.ravel()]).T
    P = model.decision_function(xy).reshape(X.shape)
    ax.contour(X, Y, P, colors='k',
               levels=[-1, 0, 1], alpha=0.5,
               linestyles=['--', '-', '--'])
    if plot_support:
        ax.scatter(model.support_vectors_[:, 0],
                   model.support_vectors_[:, 1],
                   s=400, linewidth=2, facecolors='none');
    ax.set_xlim(xlim)
    ax.set_ylim(ylim)

plt.scatter(X_data[:, 0], X_data[:, 1], c=y_data, s=30, cmap='winter')
decision_function(model);
```

![](img/Figure-2.14.jpg)

**图 2.14：** 二维 SVC 的决策函数

获取支持向量点：

```python
# Getting the support vectors points
model.support_vectors_
```

```
array([[1.2591839, 3.48188418],
       [1.62869156, 1.49705048],
       [2.19960206, 1.72547019]])
```

## 核 SVM

在前面的示例中，我们实现了用于寻找线性可分数据决策边界的`SVM`。但是，对于非线性可分数据，前面的`SVM`算法无法使用。为此，我们需要使用一种称为核`SVM`的改进版`SVM`。在下面的实现示例中，我们将在鸢尾花数据集上使用不同的核函数：多项式核、`Radial Basis Function`（`RBF`，径向基函数）核和 sigmoid 核。

### 在 Python 中实现核 SVM

首先，导入必要的包并加载鸢尾花数据集：

```python
#Importing necessary packages
from sklearn import datasets # scikit-learn dataset library
from sklearn.model_selection import train_test_split # train_test_split function

#Loading iris-flower dataset
iris_flower = datasets.load_iris()

# Printing the names of the features
print ("Features: ", iris_flower.feature_names)

# Printing the label type of flowers
print ("Labels: ", iris_flower.target_names)

# Printing data shape
iris_flower.data.shape

# Printing the iris-flower data features (top 10 records)
print (iris_flower.data[0:10])

# Printing the iris-flower labels (0:setosa, 1:versicolor, 2:virginica)
print (iris_flower.target)

# Splitting iris-dataset into training set and test set
X_train, X_test, y_train, y_test = train_test_split(iris_flower.data, iris_flower.target, test_size=0.3,random_state=115) # 70% data for training and 30% data for testing purpose
```

使用多项式核训练算法：

```python
# Training the algorithm by using SVC class fit method. Here we are using Polynomial kernel
from sklearn.svm import SVC
svm_K_classifier = SVC(kernel='poly', degree=8)
svm_K_classifier.fit(X_train, y_train)

#Predicting the response for testing dataset
y_pred = svm_K_classifier.predict(X_test)

# Importing the scikit-learn classification_report and confusion_matrix module for evaluating the algorithm
from sklearn.metrics import classification_report, confusion_matrix
print('Confusion Matrix:\n', confusion_matrix(y_test,y_pred))
print('Classification Report:\n',classification_report(y_test,y_pred))
```

我们将得到上述 Python 程序的以下输出：

**输出：**

```
Confusion Matrix:
[[18  0  0]
 [ 0 10  0]
 [ 0  3 14]]

Classification Report:
              precision    recall  f1-score   support

           0       1.00      1.00      1.00        18
           1       0.77      1.00      0.87        10
           2       1.00      0.82      0.90        17

    accuracy                           0.93        45
   macro avg       0.92      0.94      0.92        45
weighted avg       0.95      0.93      0.93        45
```

同样，我们可以使用`Radial Basis Function`（`RBF`）核来训练算法：

```python
# Training the algorithm by using SVC class fit method. Here we are using rbf kernel
from sklearn.svm import SVC
svm_K_classifier = SVC(kernel='rbf')
svm_K_classifier.fit(X_train, y_train)

#Predicting the response for testing dataset
y_pred = svm_K_classifier.predict(X_test)

# Importing the scikit-learn classification_report and confusion_matrix module for evaluating the algorithm
from sklearn.metrics import classification_report, confusion_matrix
print('Confusion Matrix:\n', confusion_matrix(y_test,y_pred))
print('Classification Report:\n',classification_report(y_test,y_pred))
```

我们将得到上述 Python 程序的以下输出：

**输出：**

```
Confusion Matrix:
[[18  0  0]
 [ 0 10  0]
 [ 0  2 15]]

Classification Report:
              precision    recall  f1-score   support

           0       1.00      1.00      1.00        18
           1       0.83      1.00      0.91        10
           2       1.00      0.88      0.94        17

    accuracy                           0.96        45
   macro avg       0.94      0.96      0.95        45
weighted avg       0.96      0.96      0.96        45
```

现在，使用 Sigmoid 核函数训练算法：

```python
# Training the algorithm by using SVC class fit method. Here we are using sigmoid kernel
from sklearn.svm import SVC
svm_K_classifier = SVC(kernel='sigmoid')
svm_K_classifier.fit(X_train, y_train)

#Predicting the response for testing dataset
y_pred = svm_K_classifier.predict(X_test)

# Importing the scikit-learn classification_report and confusion_matrix module for evaluating the algorithm
from sklearn.metrics import classification_report, confusion_matrix
print('Confusion Matrix:\n', confusion_matrix(y_test,y_pred))
print('Classification Report:\n',classification_report(y_test,y_pred))
```

我们将得到上述 Python 程序的以下输出：

**输出：**

```
Confusion Matrix:
[[0 18 0]
 [0 10 0]
 [0 17 0]]

Classification Report:
              precision    recall  f1-score   support

           0       0.00      0.00      0.00        18
           1       0.22      1.00      0.36        10
           2       0.00      0.00      0.00        17

    accuracy                           0.22        45
   macro avg       0.07      0.33      0.12        45
weighted avg       0.05      0.22      0.08        45
```

## k-近邻算法（kNN）

这是一种用于分类和回归的监督式机器学习算法，但主要用于分类。为了预测新数据点的值，`KNN`使用特征相似性。新数据点将被赋予一个值，该值基于它与训练集中点的匹配程度。让我们通过以下步骤来理解其工作原理：

1. 首先，我们需要向`KNN`提供数据集，即训练数据和测试数据。
2. 其次，我们必须提供`k`的值（可以是任何整数），即`KNN`算法的最近数据点。
3. 最后，对于测试数据中的每个点，`KNN`算法将执行以下计算：
   1. 它计算测试数据与训练数据每一行之间的距离。它可以使用任何方法，欧几里得距离、曼哈顿距离或汉明距离。但通常使用欧几里得函数。让我们理解这些距离：
      - **欧几里得距离**：它计算两个实值向量之间的距离。我们通常用它来计算具有数值（浮点或整数值）的两行数据之间的距离。以下是计算欧几里得距离的公式：

        ![](img/c02eq-2.jpg)

        其中：
        - `r` 和 `s` 是欧几里得 `n` 空间中的两个点。
        - `s[i]` 和 `r[i]` 是欧几里得向量。
        - `n` 表示 `n` 空间。

      - **汉明距离**：它计算两个二进制向量之间的距离。当我们对分类数据列使用独热编码时，通常会找到二进制字符串。在独热编码中，移除整数变量，并为每个唯一的整数值添加一个新的二进制变量。例如，如果某一列有 `Length`、`Width` 和 `Breadth` 等类别。我们可以将每个示例独热编码为每个列对应一位的位串，如下所示：
        - `Length = [1, 0, 0]`
        - `Width = [0, 1, 0]`

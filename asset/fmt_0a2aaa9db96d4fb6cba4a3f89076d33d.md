
```py
from numpy import where
from numpy import unique
from sklearn.datasets import make_classification
from sklearn.cluster import DBSCAN
import matplotlib.pyplot as plot

train_data, _ = make_classification(n_samples=1000,
                                       n_features=2,
                                       n_informative=2,
                                       n_redundant=0,
                                       n_clusters_per_class=1,
                                       random_state=4)

dbscan_model = DBSCAN(eps=0.25, min_samples=9)

dbscan_model.fit(train_data)

dbscan_res = dbscan_model.fit_predict(train_data)

dbscan_clstrs = unique(dbscan_res)

for dbscan_clstr in dbscan_clstrs:

    index = where(dbscan_res == dbscan_clstr)

    plot.scatter(train_data[index, 0], train_data[index, 1])

plot.show()
```

![DBSCAN clustering results](img/9d82bb11bde525c6d85acf3030ce9df0.png)

*Clusters obtained by DBSCAN Cluster Algorithm*

### 基于分布的聚类算法

与统计学密切相关的聚类模型是基于分布模型的。集群**可以被定义为属于相同分布**的对象。这种方法非常类似于通过从分布中随机抽取对象来生成人工数据集。

虽然这些方法的理论方面相当不错，但这些模型都存在[过度拟合](/web/20221206013350/https://neptune.ai/blog/overfitting-vs-underfitting-in-machine-learning)的问题。

#### 高斯混合模型

高斯混合模型( **GMM** )是一种基于分布的聚类类型。这些聚类方法假设数据由分布组成，例如高斯分布。在下图中，基于分布的算法将数据聚类成三个[高斯分布](https://web.archive.org/web/20221206013350/https://en.wikipedia.org/wiki/Normal_distribution)。随着与分布的距离增加，该点属于该分布的概率降低。

GMM 可以像 K-Means 一样用来寻找聚类。一个点属于分布中心的概率随着离分布中心的距离增加而减小。下图中的条带显示概率降低。由于 GMM 包含了一个概率模型，我们也可以找到概率集群分配。当您不知道数据的分布类型时，您应该使用不同的算法。

![Distribution-based clustering algorithm](img/b32c88ecc5e8dec8201ddb1a58910888.png)

*Example of distribution-based clustering | [Source](https://web.archive.org/web/20221206013350/https://developers.google.com/machine-learning/clustering/clustering-algorithms)*

让我们看看 GMM 是如何计算概率并将其分配给数据点的:

*   一个 GM 是由几个 Gaussianss 组成的函数，每个 Gaussian 由 `k ∈ {1，…，K}` 标识，其中 `K` 是聚类的个数。混合物中的每个高斯 `K` 由以下参数组成:

    *   定义其中心的平均值 `μ`。

    *   定义其宽度的协方差 `σ`。

    *   定义高斯函数大小的混合概率。

这些参数可以在下图中看到:

为了找到协方差、均值、方差和聚类权重，GMM 使用了期望最大化技术。

假设我们需要分配 `K` 个聚类，即 `K` 个高斯分布，平均值和协方差值分别为 `μ1，μ2，..μk` 和 `σ1，σ2，..σk`，还有一个参数 `πI`，代表分布密度。

为了定义高斯分布，我们需要找到这些参数的值。我们已经决定了聚类的数量，并指定了平均值、协方差和密度的值。接下来是期望步骤和最大化步骤，你可以在这个[帖子](https://web.archive.org/web/20221206013350/https://www.linkedin.com/pulse/gaussian-mixture-models-clustering-machine-learning-cheruku/)中查看。

**GMM 的优势**

*   GMM 相对于 K-Means 的一个优点是，K-Means 不考虑[方差](https://web.archive.org/web/20221206013350/https://en.wikipedia.org/wiki/Variance)(这里，方差是指钟形曲线的宽度)，GMM 返回数据点属于 `K` 个聚类中每个聚类的概率。

*   在重叠聚类的情况下，所有上述聚类算法都不能将其识别为一个聚类。

*   GMM 使用概率方法，并为属于聚类的每个数据点提供概率。

**GMM 的劣势**

*   如果分布的数量很大或者数据集包含较少的观察数据点，混合模型在计算上是昂贵的。

*   它需要大型数据集，并且很难估计聚类的数量。

现在让我们看看 GMM 是如何对数据进行聚类的。下面的代码帮助您:

*   创建数据，

*   将数据拟合到“高斯混合”模型，

*   找到分配给聚类的数据点，

*   获取唯一的集群，以及

*   如下图所示绘制聚类图。

```py
from numpy import where
from numpy import unique
from sklearn.datasets import make_classification
from sklearn.mixture import GaussianMixture
import matplotlib.pyplot as plot

train_data, _ = make_classification(n_samples=1200,
                                       n_features=3,
                                       n_informative=2,
                                       n_redundant=0,
                                       n_clusters_per_class=1,
                                       random_state=4)

gaussian_mdl = GaussianMixture(n_components=3)

gaussian_mdl.fit(train_data)

gaussian_res = gaussian_mdl.fit_predict(train_data)

gaussian_clstr = unique(dbscan_res)

for gaussian_cluser in gaussian_clstr:

    index = where(gaussian_res == gaussian_cluser)

    plot.scatter(train_data[index, 0], train_data[index, 1])

plot.show()
```

![Gaussian mixture model results](img/a2a71662bce729ed989e3a3c8cf6f1a3.png)

*Clusters obtained by Gaussian Mixture Model Algorithm*

## 聚类在不同领域的应用

可以应用集群的一些领域有:

*   **营销**:客户细分发现。

*   **图书馆**:根据主题和信息对不同的书籍进行聚类。

*   **生物学**:不同种类的植物和动物之间的分类。

*   **城市规划**:根据区位分析房屋价值。

*   **文档分析**:各种研究数据和文档可以按照一定的相似性进行分组。标注大数据真的很难。在这些情况下，聚类有助于对文本进行聚类&并将其分成不同的类别。像 LDA 这样的无监督技术在这些情况下也有利于在大型语料库中发现隐藏的主题。

## 无监督建模方法的问题

以下是您在应用聚类技术时可能会遇到的一些问题:

*   结果可能不太准确，因为数据没有提前标注，输入数据也未知。

*   该算法的学习阶段可能需要很长时间，因为它会计算和分析所有可能性。

*   在没有任何先验知识的情况下，模型从原始数据中学习。

*   随着功能数量的增加，复杂性也会增加。

*   一些涉及实时数据的项目可能需要持续向模型提供数据，从而导致耗时且不准确的结果。

## 选择聚类算法时要考虑的因素

现在让我们来看看选择聚类算法时要考虑的一些因素:

*   选择聚类分析算法，使其能够很好地适应数据集。并非所有的聚类算法都可以有效地扩展。机器学习中的数据集可以有数百万个例子。

*   许多聚类算法通过计算所有样本对之间的相似性来工作。运行时间随着样本数 `n` 的增加而增加，在复杂度符号中表示为 `O(n^2)`。`O(n^2)` 当例子数以百万计时不实用。这里重点关注的是 K-Means 算法，其复杂度为 `O(n)`，这意味着该算法与 `n` 成线性比例关系。

## Python 中集群的不同实际用例

### 1.客户细分

我们将使用客户[数据](https://web.archive.org/web/20221206013350/https://github.com/AravindR7/Clustering-Algorithms/blob/main/Customers.csv)来看看这个算法是如何工作的。此示例旨在将客户分成几个组，并决定如何将客户分组，以增加客户价值和公司收入。这个用例通常被称为[客户细分](https://web.archive.org/web/20221206013350/https://searchcustomerexperience.techtarget.com/definition/customer-segmentation)。

数据中的一些特征是客户 ID、性别、年龄、收入(以千美元为单位)以及基于消费行为和性质的客户消费分数。

安装依赖项:

```py
!pip install numpy pandas plotly seaborn scikit-learn
```

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plot
import seaborn as sns
import plotly.express as pxp
import plotly.graph_objs as gph
from sklearn import metrics
from sklearn.metrics import silhouette_score
from sklearn.cluster import KMeans

data = pd.read_csv('Customers.csv')
data.head()
```

![](img/f94cd3d1c60904b94a7e5cf57330c4ea.png)

让我们从删除聚类过程中不需要的列开始。

```py
data.drop('CustomerID', axis=1, inplace=True)
```

我们可以检查数据中列的分布，以了解数据在各个列中的分布情况。

```py
plot.figure(figsize = (22, 10))
plotnum = 1

for cols in ['Age', 'AnnualIncome', 'SpendingScore']:
    if plotnum <= 3:
        axs = plot.subplot(1, 3, plotnum)
        sns.distplot(data[cols])

    plotnum += 1

plot.tight_layout()
plot.show()
```

现在，让我们创建一个条形图来检查特定年龄组的客户分布。您还可以应用同样的方法来可视化客户数量与支出分数的关系，以及基于年收入的客户数量。

```py
age_55above = data.Age[data.Age >= 55]
age_46_55 = data.Age[(data.Age >= 46) & (data.Age <= 55)]
age_36_45 = data.Age[(data.Age >= 36) & (data.Age <= 45)]
age_26_35 = data.Age[(data.Age >= 26) & (data.Age <= 35)]
age_18_25 = data.Age[(data.Age >= 18) & (data.Age <= 25)]
```

```py
x_age_ax = ['18-25', '26-35', '36-45', '46-55', '55+']
y_age_ax = [len(age_18_25.values), len(age_26_35.values), len(age_36_45.values), len(age_46_55.values),
     len(age_55above.values)]

pxp.bar(data_frame = data, x = x_age_ax, y = y_age_ax, color = x_age_ax,
       title = 'Count of customers per age group')
```

![Clustering algorithms - customer segmentation](img/21b988b67e72e56bb8a88e9229c1057f.png)

*Result: Bar plot showing the distribution of customers in a particular age group*

聚类最关键的一个方面是选择正确的 `K` 值。随机选择 `K` 可能不是一个好的选择。我们将使用肘法和轮廓评分来选择 `k` 值。

在我们的例子中，从下面的图表来看，通过肘方法找到的 `K` 的最佳值是 4。我们希望最大化聚类的数量，并限制每个数据点成为其聚类质心的情况。

```py
x_input = data.loc[:, ['Age', 'SpendingScore']].values
wcss = []
for k in range(1, 12):
    k_means = KMeans(n_clusters=k, init='k-means++')
    k_means.fit(x_input)
    wcss.append(k_means.inertia_)

plot.figure(figsize=(15,8))

plot.plot(range(1, 12), wcss, linewidth=2, marker='8')
plot.title('Elbow methodn', fontsize=18)
plot.xlabel('K')
plot.ylabel('WCSS')
plot.show()
```

让我们检查一下这个特殊实现的轮廓系数是怎样的。

```py
from sklearn.metrics import silhouette_score
label = k_means.predict(x_input)

print(f' Silhouette Score(n=4): {silhouette_score(x_input,
label)}')
```

![](img/bb7fb0f887c108fd4db8a9005adceb82.png)

从下面的年龄与花费的对比图中，你可以看到一些集群没有很好的分离。簇之间的簇内距离几乎不显著，这就是为什么 `n=4` 的 SC 是 0.40，这是更小的。尝试不同的 `K` 值以找到最佳的聚类数。

```py
k_means=KMeans(n_clusters=4)
labels=k_means.fit_predict(x_input)
print(k_means.cluster_centers_)
```

![](img/2a6dfb877ab018010cb5c2c05007e234.png)

现在，让我们绘制一个图表来检查这些聚类是如何从数据中形成的。

```py
plot.figure(figsize = (16, 10))
plot.scatter(x_input[:, 0], x_input[:, 1], c =
k_means.labels_, s = 105)
plot.scatter(k_means.cluster_centers_[:, 0],k_means.cluster_centers_[:, 1], color = 'red', s = 250)
plot.title('Customers clustersn', fontsize = 20)
plot.xlabel('Age')
plot.ylabel('Spending Score')
plot.show()
```

红点表示星团中心。

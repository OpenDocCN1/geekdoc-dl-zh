
```py
def detect_anomalies(forecast):
   forecasted = forecast[['ds','trend', 'yhat', 'yhat_lower', 'yhat_upper', 'fact']].copy()
forecasted['anomaly'] = 0
   forecasted.loc[forecasted['fact'] > forecasted['yhat_upper'], 'anomaly'] = 1
   forecasted.loc[forecasted['fact'] < forecasted['yhat_lower'], 'anomaly'] = -1

   forecasted['importance'] = 0
   forecasted.loc[forecasted['anomaly'] ==1, 'importance'] = \
       (forecasted['fact'] - forecasted['yhat_upper'])/forecast['fact']
   forecasted.loc[forecasted['anomaly'] ==-1, 'importance'] = \
       (forecasted['yhat_lower'] - forecasted['fact'])/forecast['fact']

   return forecasted
pred = detect_anomalies(pred)
```

最后，我们只需要绘制上述预测并可视化异常。

**利弊**

该算法很好地处理了不同的季节性参数，如每月或每年，并且它对所有时间序列指标都有本地支持。

如果仔细观察，与隔离林算法相比，该算法可以很好地处理边缘情况。

**缺点**

由于这种技术是基于预测的，它将在有限的数据场景中挣扎。在有限的数据中预测的质量会降低，异常检测的准确性也会降低。

## 基于聚类的异常检测

到目前为止，我们已经将`IsolationForest`算法视为我们的无监督异常检测方法。现在，我们将研究另一种无人监管的技术：聚类！

这种方法非常简单。落在定义的聚类之外的数据实例可能会被标记为异常。我们将使用 k-means 聚类，因为为什么不呢！

为了直观起见，我们将使用一个不同的数据集，该数据集对应于具有一个或多个基于时间的变量的多变量时间序列。数据集将是在这里找到的数据集的子集（列/特征是相同的）。

*数据集描述：数据包含购物和购买信息以及价格竞争力信息。*

现在为了处理 k-means，首先我们需要知道我们将要处理的聚类的数量。*肘法*在这方面非常有效。

*Elbow 方法是聚类数与解释的方差/目标/得分的关系图*

为了实现这一点，我们将使用 scikit-learn 的 K-means 实现。

```py
data = df[['price_usd', 'srch_booking_window', 'srch_saturday_night_bool']]
n_cluster = range(1, 20)
kmeans = [KMeans(n_clusters=i).fit(data) for i in n_cluster]
scores = [kmeans[i].score(data) for i in range(len(kmeans))]
fig, ax = plt.subplots(figsize=(10,6))
ax.plot(n_cluster, scores)
plt.xlabel('Number of Clusters')
plt.ylabel('Score')
plt.title('Elbow Curve')
plt.show();
```

从上面的肘形曲线中，我们看到该图在 10 个聚类之后变得平稳，这意味着更多聚类的增加并不能解释我们的相关变量中更多的变化；在这种情况下，价格为美元。

我们设置`n_clusters=10`，在生成 k-means 输出时，使用该数据来绘制 3D 聚类。

**现在我们需要找出**要保留的组件（特性）的数量。

```py
data = df[['price_usd', 'srch_booking_window', 'srch_saturday_night_bool']]
X = data.values
X_std = StandardScaler().fit_transform(X)

mean_vec = np.mean(X_std, axis=0)
cov_mat = np.cov(X_std.T)
eig_vals, eig_vecs = np.linalg.eig(cov_mat)

eig_pairs = [ (np.abs(eig_vals[i]),eig_vecs[:,i]) for i in range(len(eig_vals))]
eig_pairs.sort(key = lambda x: x[0], reverse= True)

tot = sum(eig_vals)
var_exp = [(i/tot)*100 for i in sorted(eig_vals, reverse=True)] 
cum_var_exp = np.cumsum(var_exp) 
plt.figure(figsize=(10, 5))
plt.bar(range(len(var_exp)), var_exp, alpha=0.3, align='center', label='individual explained variance', color = 'y')
plt.step(range(len(cum_var_exp)), cum_var_exp, where='mid',label='cumulative explained variance')
plt.ylabel('Explained variance ratio')
plt.xlabel('Principal components')
plt.legend(loc='best')
plt.show();
```

![Anomaly detection components](img/6c3a1e14bfb129399c2de24c61da6e74.png)

我们看到第一个因素解释了将近 50%的差异。第二个成分解释了 30%以上。但是，请注意，几乎没有一个组件是真正可以忽略的。前两个组件包含 80%以上的信息。因此，我们将设置`n_components=2`。

基于聚类的异常检测的基本假设是，如果我们对数据进行聚类，正常数据将属于聚类，而异常将不属于任何聚类，或者属于小聚类。

**我们使用以下步骤来发现并可视化异常：**

*   计算每个点与其最近质心之间的距离。最大的距离被认为是异常。

*   类似于`IsolationForest`算法，我们使用`outliers_fraction`向算法提供关于数据集中出现的离群值的比例的信息。这在很大程度上是一个超参数，需要点击/尝试或网格搜索来设置正确——作为一个开始数字，让我们估计，离群值分数=0.1

*   使用离群值分数计算离群值的数量。

*   将阈值设置为这些异常值的最小距离。

*   `anomaly1`的异常结果包含上述方法簇（0：正常，1：异常）。

*   使用集群视图可视化异常。

*   用时序视图可视化异常。

```py
def getDistanceByPoint(data, model):
   distance = pd.Series()
   for i in range(0,len(data)):
       Xa = np.array(data.loc[i])
       Xb = model.cluster_centers_[model.labels_[i]-1]
       distance.at[i]=np.linalg.norm(Xa-Xb)
   return distance
outliers_fraction = 0.1

distance = getDistanceByPoint(data, kmeans[9])
number_of_outliers = int(outliers_fraction*len(distance))
threshold = distance.nlargest(number_of_outliers).min()

df['anomaly1'] = (distance >= threshold).astype(int)
fig, ax = plt.subplots(figsize=(10,6))
colors = {0:'blue', 1:'red'}
ax.scatter(df['principal_feature1'], df['principal_feature2'], c=df["anomaly1"].apply(lambda x: colors[x]))
plt.xlabel('principal feature1')
plt.ylabel('principal feature2')
plt.show();
```

**现在，为了查看现实世界特征的异常**，我们处理上一步创建的数据帧。

```py
df = df.sort_values('date_time')
fig, ax = plt.subplots(figsize=(10,6))
a = df.loc[df['anomaly1'] == 1, ['date_time', 'price_usd']] 
ax.plot(pd.to_datetime(df['date_time']), df['price_usd'], color='k',label='Normal')
ax.scatter(pd.to_datetime(a['date_time']),a['price_usd'], color='red', label='Anomaly')
ax.xaxis_date()
plt.xlabel('Date Time')
plt.ylabel('price in USD')
plt.legend()
fig.autofmt_xdate()
plt.show()
```

这种方法能够很好地封装峰，当然也有一些遗漏。这个问题的一部分可能是`outlier_fraction`没有处理很多值。

**利弊**

这种技术的最大优势类似于其他无监督技术，即您可以引入任意多的随机变量或特征来制作更复杂的模型。

**缺点**

缺点是越来越多的特性会很快影响你的计算性能。除此之外，还有更多的超参数需要调整和获得正确的结果，因此在性能方面总是有很大的模型差异。

## 自动编码器

没有深度学习就谈不上数据技术！因此，让我们讨论使用**自动编码器**的异常检测。

自动编码器是一种无监督的技术，它在通过不同的维度提取其特征的同时重新创建输入数据。因此，换句话说，如果我们使用来自自动编码器的数据的潜在表示，它对应于*维度缩减*。

### 为什么我们要应用降维来发现异常值？

如果我们降低维度，会不会丢失一些信息，包括离群值？答案是，一旦确定了主要模式，离群值就显现出来了。许多基于距离的技术（例如 KNNs）在计算整个特征空间中每个数据点的距离时会遭遇维数灾难。必须减少高维度。

有趣的是，在降维的过程中，离群值被识别出来。我们可以说离群点检测是降维的副产品。

自动编码器是一种无监督的发现异常的方法。

### 为什么选择自动编码器？

有许多有用的工具，如主成分分析（PCA），用于检测异常值。为什么我们需要自动编码器？原因是 PCA 用线性代数来变换。相反，自动编码器技术可以利用其非线性激活功能和多层来执行非线性变换。用自动编码器训练几个层比用 PCA 训练一个巨大的变换更有效。因此，当数据问题本质上是复杂的和非线性的时，自动编码器技术显示了它们的优点。

### 建立模型

我们可以使用 Tensorflow 或 Pytorch 等流行的框架来实现自动编码器，但为了简单起见，我们将使用一个名为 PyOD 的 python 模块，它使用用户的少量输入在内部构建自动编码器。

对于数据部分，让我们使用 PyOD 的实用函数`generate_data()`来生成 25 个变量、500 个观察值和 10%的异常值。

```py
import numpy as np
import pandas as pd
from pyod.models.auto_encoder import AutoEncoder
from pyod.utils.data import generate_data
contamination = 0.1  
n_train = 500  
n_test = 500  
n_features = 25 
X_train, y_train, X_test, y_test = generate_data(
   n_train=n_train, n_test=n_test,
   n_features= n_features,
   contamination=contamination,random_state=1234)
X_train = pd.DataFrame(X_train)
X_test = pd.DataFrame(X_test)
```

当您进行无监督学习时，标准化预测值总是一个安全的步骤，如下所示：

```py
from sklearn.preprocessing import StandardScaler
X_train = StandardScaler().fit_transform(X_train)
X_train = pd.DataFrame(X_train)
X_test = StandardScaler().fit_transform(X_test)
X_test = pd.DataFrame(X_test)
```

为了更好地理解数据的样子，让我们使用主成分分析法将数据降维，并相应地绘图。

```py
from sklearn.decomposition import PCA
pca = PCA(2)
x_pca = pca.fit_transform(X_train)
x_pca = pd.DataFrame(x_pca)
x_pca.columns=['PC1','PC2']
cdict = {0: 'red', 1: 'blue'}

import matplotlib.pyplot as plt
plt.scatter(X_train[0], X_train[1], c=y_train, alpha=1)
plt.title('Scatter plot')
plt.xlabel('x')
plt.ylabel('y')
plt.show()
```

聚集在一起的黑点是典型的观察值，而黄点是异常值。

### 模型设定

*   `[25, 2, 2, 25]`。输入层和输出层各有 25 个神经元。有两个隐藏层，每个都有两个神经元。

**步骤 1——构建您的模型**

```py
clf = AutoEncoder(hidden_neurons =[25, 2, 2, 25])
clf.fit(X_train)
```

**步骤 2——确定切割点**

让我们应用训练好的模型 *Clf* 来预测测试数据中每个观察值的异常分数。我们如何定义离群值？异常值是指远离其他点的点，因此异常值分数由距离定义。PyOD 函数。`decision_function()`计算每个数据点的距离或异常值。

```py
y_train_scores = clf.decision_scores_

y_test_scores = clf.decision_function(X_test)  
y_test_scores = pd.Series(y_test_scores)

import matplotlib.pyplot as plt
plt.hist(y_test_scores, bins='auto') 
plt.title("Histogram for Model Clf1 Anomaly Scores")
plt.show()
```

如果我们使用直方图通过异常分数来计算频率，我们会看到高分数对应于低频率——异常值的证据。我们选择 4.0 作为分界点，那些`>=4.0`的为异常值。

**步骤 3 —按集群获取汇总统计数据**

让我们将那些异常分数低于 4.0 的观察值分配到聚类 0，将那些高于 4.0 的观察值分配到聚类 1。同样，让我们使用。`groupby()`。该模型已经识别了 50 个异常值（未示出）。

```py
df_test = X_test.copy()
df_test['score'] = y_test_scores
df_test['cluster'] = np.where(df_test['score']<4, 0, 1)
df_test['cluster'].value_counts()
df_test.groupby('cluster').mean()
```

以下输出显示了每个聚类中的平均变量值。分类“1”（异常分类）的值与分类“0”（正常分类）的值大不相同。“得分”值显示了这些观察到的其他人的平均距离。高“分”意味着观察远离常态。

![Anomaly detection cluster](img/1775737de6bdfbb797a8a0b9c5ce007b.png)

这样，我们可以很好地区分和标记典型基准面和异常。

**利弊**

*   自动编码器可以轻松处理高维数据。

*   由于其非线性行为，它可以在高维数据集中发现复杂的模式。

**缺点**

*   由于这是一种基于深度学习的策略，如果数据较少，它将特别困难。

*   如果网络深度增加，在处理大数据时，计算成本将会飙升。

到目前为止，我们已经看到了如何检测和识别异常。但是真正的问题出现在找到他们之后。现在怎么办？我们该怎么办？

让我们讨论一些您可以在您的场景中应用的要点。

## 如何处理异常情况？

检测之后，一个大问题是如何处理我们识别出的东西。有许多方法来处理新发现的信息。我将根据我的经验列出其中的一些来帮助你解决这个问题。

### 理解业务案例

异常几乎总是为你的问题提供新的信息和视角。股票价格突然上涨？这肯定是有原因的，就像我们在 Gamestop 看到的那样，疫情可能是另一个原因。因此，了解峰值背后的原因可以帮助你以有效的方式解决问题。

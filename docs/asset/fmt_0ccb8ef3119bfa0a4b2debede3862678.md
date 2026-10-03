
到目前为止，在本章中，我们在拟合模型时，在更新规则中使用了恒定的学习率。这种学习率的值对最终结果有相当大的影响。较低的学习率会使下降收敛缓慢，而较高的学习率可能会越过最小值。寻找最优值的一种可能方法是在数据集的一部分上使用不同的学习率进行收敛实验。通常的做法是将 `$\alpha$` 值在 0.1 到 `$10⁵$` 之间变化，并观察损失函数随训练周期的变化。

优化梯度下降的另一种方法是使用随训练周期变化的自适应学习率。此类优化器包括 Momentum (Qian 1999)、RMSProp (Hinton 2012)、Adam (Kingma and Ba 2014) 和 NAdam (Dozat 2016)。我们在此考察 Momentum 和 RMSProp 优化器：

### 7.10.1 Momentum

Qian (1999) 注意到，当损失曲面是一个狭长的山谷时，下降轨迹会在山脊之间振荡，这使得下降过程特别缓慢。他提出重新定义更新规则，以便能够抵消振荡并实现更直接的下降。

他在更新项 `$$\alpha \nabla _{\mathbf {w}} L(\mathbf {w})$$` 中添加了一个表示累积过去梯度的动量。新的更新项为：

```
$$\displaystyle \begin{aligned} \begin{array}{lcll} \varDelta_{k}& = & \rho \varDelta_{k-1} + \alpha \nabla_{\mathbf{w}} L({\mathbf{w}}_{k}) & \text{if }k > 0, \end{array} \end{aligned}$$
```

其中 `$$\rho $$` 是动量参数，例如 0.9，其初始化为：

```
$$\displaystyle \begin{aligned} \begin{array}{lcll} \varDelta_{0}& = & \alpha \nabla_{\mathbf{w}} L({\mathbf{w}}_{0}). \end{array} \end{aligned}$$
```

动量更新规则变为：

```
$$\displaystyle \begin{aligned} \begin{array}{lcl} {\mathbf{w}}_{k + 1} &=& {\mathbf{w}}_{k} - \varDelta_{k}. \end{array} \end{aligned}$$
```

### 7.10.2 RMSprop

RMSprop 从应用于损失函数的梯度下降更新规则开始，正如我们在第 7.5 节中定义的那样：

```
$$\displaystyle \begin{aligned} {\mathbf{w}}_{k + 1} = {\mathbf{w}}_k - \alpha_k \nabla L ({\mathbf{w}}_k), \end{aligned}$$
```

但它将常数 `$$\alpha $$` 除以梯度的平方的移动平均。

梯度的平方是一个标量，其在第 *k* 步的值为 `$$\nabla L ({\mathbf {w}}_k)²$$`。移动平均是梯度平方和先前移动平均的加权平均值。让我们用 *ms* 表示这个移动平均。我们有：

```
$$\displaystyle \begin{aligned} ms_{k} = \rho ms_{k-1} + (1 - \rho) \nabla L ({\mathbf{w}}_k)², \end{aligned}$$
```

以及以下更新规则：

```
$$\displaystyle \begin{aligned} {\mathbf{w}}_{k + 1} = {\mathbf{w}}_k - \frac{\alpha}{\sqrt{ms_{k}}} \nabla L ({\mathbf{w}}_k). \end{aligned}$$
```

在他的幻灯片中，Hinton (2012) 使用了 `$$\rho $$` 值为 0.9。

最后，Adam 和 NAdam 也是自适应学习率。从 RMSprop 开始，Adam 在更新规则中用其移动平均替换了梯度。NAdam 进一步修改了 Adam，并为梯度添加了动量。Adam 和 NAdam 通常比 RMSprop 表现出更好的收敛性。它们还降低了对小批量大小的敏感性。

## 7.11 使用 Scikit-Learn 编程实现逻辑回归

在本节中，我们将使用 scikit-learn 工具包将逻辑回归应用于我们的小型 *Salammbô* 数据集。我们已经在第 6.​4 节中使用了 scikit-learn，并且我们看到其基本的数值表示是 NumPy 数组（第 5 章，*Python 数值计算*）。我们将以 NumPy 格式加载和格式化数据集，拟合模型，预测类别，并使用 scikit-learn API 评估性能。

### 7.11.1 表示数据集

表 7.1 中数据集的所有特征值都是数值型的，以 NumPy 数组格式创建 `X` 和 `y` 很直接。由于这是一个非常小的数据集，我们可以手动完成。我们只需要决定一个表示类别的约定：我们将 0 分配给英语，1 分配给法语。我们使用 `np.array()` 和值列表作为参数来创建数组：

```python
import numpy as np
X = np.array(
    [[35680, 2217], [42514, 2761], [15162, 990], [35298, 2274],
     [29800, 1865], [40255, 2606], [74532, 4805], [37464, 2396],
     [31030, 1993], [24843, 1627], [36172, 2375], [39552, 2560],
     [72545, 4597], [75352, 4871], [18031, 1119], [36961, 2503],
     [43621, 2992], [15694, 1042], [36231, 2487], [29945, 2014],
     [40588, 2805], [75255, 5062], [37709, 2643], [30899, 2126],
     [25486, 1784], [37497, 2641], [40398, 2766], [74105, 5047],
     [76725, 5312], [18317, 1215]
    ])
y = np.array(
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
     1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1])
```

### 7.11.2 数据缩放

在本章的程序中，我们将直接使用 *X* 值。然而，一个常见的做法是缩放它们，使其范围从 0 到 1 或从 -1 到 +1。这将显著提高梯度下降的稳定性。我们将在下一章（第 8.​5.​1 节）以及相应的 scikit-learn 函数中看到这些技术。

### 7.11.3 从文件加载数据集

在大多数应用中，数据集会更大，我们将不得不从文件中加载它。有许多可能的格式和加载器应用程序。这里我们给出两个例子，使用制表符分隔值（TSV）和 svmlight。

#### 使用 Pandas 加载 TSV 文件

在第 4.​3 节中，我们已经使用了 TSV 格式和 pandas。对于我们的数据集，TSV 文件将包含三列，分别包含字符数、A 的数量和类别：

```
35680 2217 0
42514 2761 0
15162 990 0
...
36961 2503 1
43621 2992 1
15694 1042 1
...
```

我们使用以下语句将数据集加载到 pandas DataFrame 中：

```python
import pandas as pd
dataset_pd = pd.read_csv('../salammbo/salammbo_a_binary.tsv',
                         sep='\t',
                         names=['cnt_chars', 'cnt_a', 'class'])
```

然后我们使用以下代码将其转换为 numpy 数组：

```python
X = dataset_pd.to_numpy()[:, :2]
y = dataset_pd.to_numpy()[:, 2]
```

#### Svmlight 格式

svmlight 是一种较旧的格式，但仍然广泛用于分发数值数据集。每一行的结构如下：

```
<class-label> <feature-idx>:<value> <feature-idx>:<value> ...
```

对于表 7.1 中的数据集，对应的文件包含以下行：

```
0 1:35680 2:2217
0 1:42514 2:2761
0 1:15162 2:990
...
1 1:36961 2:2503
1 1:43621 2:2992
1 1:15694 2:1042
...
```

当特征值为 0 时，我们不需要存储它。这意味着 svmlight 非常适合数据稀疏的情况。

我们使用这段代码加载数据集：

```python
from sklearn.datasets import load_svmlight_file
X, y = load_svmlight_file(file)
```

### 7.11.4 使用 Scikit-Learn 拟合模型

一旦我们准备好 NumPy 数组中的数据集，我们就选择并拟合一个模型，这里是使用默认参数的逻辑回归，使用以下代码：

```python
from sklearn.linear_model import LogisticRegression
classifier = linear_model.LogisticRegression()
classifier.fit(X, y)
```

根据数据集的大小，模型可能需要一段时间来训练。这里它是瞬时的。当拟合完成后，我们可以预测新观测值的类别：

```python
classifier.predict([X[-1]])                    # 1
classifier.predict(np.array([[35680, 2217]]))  # 0
```

下一条指令将模型重新应用于整个训练集：

```python
y_predicted = classifier.predict(X)
```

它预测的类别与我们在这个集合中的类别完全一致：

```
[0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1]
```

更彻底的评估将使用测试集或交叉验证。这正是我们将在第 7.12 节中做的，但首先让我们检查一下模型。

### 7.11.5 逻辑回归模型

我们在第 7.9 节中看到，逻辑斯谛曲线对预测的概率进行建模：我们通过 `predict_proba()` 获取它们，该函数返回两个值：`$P(0|\mathbf {x})$` 和 `$P(1|\mathbf {x})$`：

```python
classifier.predict_proba([X[2]])  # [[0.9913024, 0.0086976]]
classifier.predict_proba([X[-1]]) # [[0.0180183, 0.9819817]]
```

模型本身由一个权重向量 `$(w_1, w_2)$` 和一个截距 `$w_0$` 组成，分别对应 `coef_` 和 `intercept_`：

```python
classifier.coef_        # [[-0.03372363  0.51169867]]
```

以及

```python
classifier.intercept_   # [-4.51879339e-05]
```

预测一个类别的概率，就是将逻辑斯谛函数应用于点积 `$\mathbf {w} \cdot \mathbf {x}$`。为此，我们分别创建权重向量和特征向量 `$\mathbf {w} = (w_0, w_1, w_2)$` 和 `$\mathbf {x} = (1, x_1, x_2)$`，这里以 `X[-1]` 为例：

```python
w = np.append(classifier.intercept_, classifier.coef_)
x = np.append([1.0], X[-1])
```

然后我们应用逻辑斯谛函数：

```python
1/(1 + np.exp(-w @ x))    # 0.9819817031873619
```

其返回值与 `predict_proba` 的结果相同。

请注意，由于初始权重向量是随机初始化的，两次拟合实验的模型参数可能会有所不同。这意味着本书中展示的结果和图表在你自己的实验中肯定会略有不同。

### 7.11.6 损失

在第 7.9.1 节中，我们看到由以下公式定义的二元交叉熵损失

```
$$

\displaystyle \begin{aligned} BCELoss(\hat{\mathbf{y}}, \mathbf{y}) = -\frac{1}{q}\sum_{i=1}^{q} y_i\ln\hat{y}_i + (1-y_i)\ln(1-\hat{y}_i) \end{aligned}

$$
```

使我们能够拟合模型。这可能看起来很抽象，那么给定一个模型和一个数据集，我们如何具体计算它呢？

在该方程中，每一对 `$(\hat {y}_i, y_i)$` 代表一个观测值，其中 `$y_i$` 是类别，`$\hat {y}_i$` 是它属于类别 1 的概率。`$y_i$` 的值是 0 或 1，而 `$\hat {y}_i$` 是一个介于 0 到 1 之间的数，例如：

*   第三个观测值 `X[2]` 属于类别 0，我们有

```
$$

\displaystyle \begin{aligned} (\hat{y}_2, y_2) = (0.0086976, 0); \end{aligned}

$$
```

*   最后一个观测值 `X[-1]` 属于类别 1，我们有

```
$$

\displaystyle \begin{aligned} (\hat{y}_{29}, y_{29}) = (0.9819817, 1). \end{aligned}

$$
```

我们将这些值代入方程，以获得 `X[2]` 和 `X[-1]` 的损失：

```
$$

\displaystyle \begin{aligned} \begin{array}{lcl} BCELoss(\hat{y}_2, y_2) &=& - 0 \cdot \ln(0.0086976) - (1 - 0) \cdot \ln(1 - 0.0086976),\\ &=& -\ln(0.9913024),\\ &=& 0.0087,\\ BCELoss(\hat{y}_{29}, y_{29}) &=-1 \cdot \ln( 0.9819817) - (1 -1) \ln(1 - 0.9819817),\\ &=& -\ln(0.9819817),\\ &=& 0.0182.\\ \end{array} \end{aligned}

$$
```

要将此方程应用于完整数据集，我们使用以下代码提取类别 1 的概率：

```python
classifier.predict_proba(X)[:, 1]
```

并通过循环计算损失：

```python
-np.mean(np.log([y_hat if y_obs else 1 - y_hat
                 for y_obs, y_hat in
                 zip(y, classifier.predict_proba(X)[:, 1])]))        # 0.00206177
```

scikit-learn 有一个专用的内置函数用于此目的，在常规编程中，我们可能更倾向于使用它：

```python
from sklearn import metrics
metrics.log_loss(y, classifier.predict_proba(X))        # 0.00206177
```

### 7.11.7 比较交叉熵与平方误差

在第 7.3 节的线性回归算法中，我们使用了由平方误差之和或均值（MSE）组成的损失，而在逻辑斯谛回归中，我们使用了二元交叉熵和概率的对数。二元交叉熵是我们决定在第 7.9.1 节中达到最大似然的结果。

事实上，我们也可以通过预测概率与真实类别值（0 或 1）之间的距离来衡量预测损失。图 7.7 显示了相对于类别 1 的这些损失，并比较了定义为

```
$$

\displaystyle \begin{aligned} BCELoss(\hat{y}) = -\log{\hat{y}} \end{aligned}

$$
```

![](img/116925_3_En_7_Fig7_HTML.png)

一条折线图显示了两条线的下降趋势。这两条线从正 y 轴上的不同点开始下降，并在 x 轴上的同一点相交。

图 7.7

比较蓝色的逻辑斯谛损失和红色的平方误差损失

蓝色的二元交叉熵损失与红色的平方误差损失

```
$$

\displaystyle \begin{aligned} MSELoss(\hat{y}) = (1 - \hat{y})²\. \end{aligned}

$$
```

在我们之前的例子上计算平方误差，我们将得到：

```
$$

\displaystyle \begin{aligned} \begin{array}{lcl} MSELoss(\hat{y}_2, y_2) &=&(0 - 0.0086976)²,\\ &=& 7.56 \cdot 10^{-5},\\ MSELoss(\hat{y}_{29}, y_{29}) &=&(1 - 0.9819817)²,\\ &=& 3.25 \cdot 10^{-4}.\\ \end{array} \end{aligned}

$$
```

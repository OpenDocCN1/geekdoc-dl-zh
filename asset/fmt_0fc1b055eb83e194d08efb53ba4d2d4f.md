
过滤方法需要评估每个特征和目标之间的统计关系。虽然听起来很简单，但事情远比看起来简单。有许多统计方法来衡量两个变量之间的关系。为了知道在特定情况下选择哪一个，我们需要回想一下我们的第一个 STATS101 类，并复习一下[数据测量级别](https://web.archive.org/web/20220926085303/https://towardsdatascience.com/data-measurement-levels-dfa9a4564176)。

### 数据测量级别

简而言之，变量的测量水平描述了数据的真实含义以及对这些数据有意义的数学运算的类型。有四种测量级别：标称、顺序、间隔和比率。

![Tabel with data measurement levels](img/7d462ef3b5813eb586b71af6884a8d7a.png)

*Data measurement levels | [Source](https://web.archive.org/web/20220926085303/https://towardsdatascience.com/data-measurement-levels-dfa9a4564176)*

- 标称特征，例如颜色（“红”、“绿”或“蓝”）在值之间没有排序；他们只是根据这些观察结果对进行分组。
- 序数特征，如教育水平（“初级”、“中级”、“高级”）表示顺序，但不是特定水平之间的差异（我们不能说“初级”和“中级”之间的差异与“中级”和“高级”之间的差异相同）。
- 间隔要素（如以摄氏度为单位的温度）保持间隔相等（25 度和 20 度之间的差异与 30 度和 25 度之间的差异相同）。
- 最后，比率特征，如以美元表示的价格，以有意义的零为特征，这允许我们计算两个数据点之间的比率：我们可以说 4 美元是 2 美元的两倍。

为了选择正确的统计工具来度量两个变量之间的关系，我们需要考虑它们的度量水平。

### 测量各种数据类型的相关性

当我们比较的两个变量，即特征和目标，都是区间或比率时，我们可以使用最流行的相关性度量：皮尔逊相关性，也称为**皮尔逊相关性**。

这很好，但是皮尔逊相关性有两个缺点：它假设两个变量都是正态分布的，并且它只测量它们之间的线性相关性。当相关性是非线性时，皮尔逊的 `r` 不会检测到它，即使它真的很强。

你可能听说过由 Alberto Cairo 编译的 Datasaurus 数据集。它由 13 对变量组成，每个变量都具有相同的非常弱的皮尔逊相关性 -0.06。一旦我们把它们标绘出来，就很快变得显而易见，这些对实际上有很强的相关性，尽管是以非线性的方式。

![The Datasaurus dataset](img/4d0f5f906b8eec14eebabfdd7de023e7.png)

*The Datasaurus dataset by Alberto Cairo | [Source](https://web.archive.org/web/20220926085303/https://www.autodesk.com/research/publications/same-stats-different-graphs)*

当预期非线性关系时，应考虑皮尔逊相关性的替代方法之一。最受欢迎的两个是：

1. **斯皮尔曼秩相关（斯皮尔曼ρ）**

对于比率/区间变量，Spearman 秩相关是 Pearson 相关的替代方法。顾名思义，它只查看等级值，即它根据变量中特定数据点的相对位置来比较两个变量。它能够捕捉非线性关系，但没有免费的午餐：由于只考虑排名而不是确切的数据点，我们丢失了一些信息。

2. **肯德尔秩相关（Kendall Tau）**

另一种基于等级的相关性度量是肯德尔等级相关性。它在精神上类似于 Spearman 的相关性，但表述方式略有不同（Kendall 的计算基于一致和不一致的值对，与 Spearman 基于偏差的计算相反）。肯德尔通常被认为对数据中的异常值更稳健。

如果至少有一个被比较的变量是有序类型，Spearman 或 Kendall 等级相关是可行的。由于序数数据只包含关于等级的信息，所以它们都是完美的匹配，而皮尔逊的线性相关性用处不大。

另一种情况是两个变量都是名义变量。在这种情况下，我们可以从几个不同的相关性度量中进行选择：

- **Cramer 的 V**，它将两个变量之间的关联捕捉到一个从零（无关联）到一（一个变量完全由另一个变量决定）的数字中。
- **卡方统计**通常用于检验两个变量之间的相关性。缺乏依赖性意味着特定的特性没有用。
- **互信息**衡量两个变量之间相互依赖程度的指标，旨在量化从一个变量中提取的关于另一个变量的信息量。

选哪个？没有放之四海而皆准的答案。通常，每种方法都有一些优点和缺点。众所周知，克拉默的 V 字高估了该协会的实力。互信息作为一种非参数方法，需要更大的数据样本来产生可靠的结果。最后，卡方检验不能提供关系强度的信息，而只能提供关系是否存在的信息。

我们已经讨论了这样的场景，其中我们比较的两个变量都是区间或比率，当它们中至少有一个是序数时，以及当我们比较两个名义变量时。最后可能遇到的是比较一个名义变量和一个非名义变量。

在这种情况下，两种最广泛使用的相关性度量是：

- **ANOVA F-score**，当一个变量是连续的而另一个是名义变量时的卡方当量。
- **点-双列相关**一种专门用于评估二进制变量和连续变量之间关系的相关性度量。

再说一次，没有灵丹妙药。F 分数只捕捉线性关系，而点-双列相关作出一些强正态性假设，在实践中可能不成立，破坏了它的结果。

说了这么多，在特定情况下应该选择哪种方法呢？下表有望在这个问题上提供一些指导。

| 变量 1 | 变量 2 | 方法 | 评论 |
| --- | --- | --- | --- |
| 区间/比率 | 区间/比率 | 皮尔逊相关 | 仅捕捉线性关系，假设正态性 |
| 区间/比率 | 区间/比率 | 斯皮尔曼秩相关 | 当预期非线性关系时 |
| 区间/比率 | 区间/比率 | 肯德尔秩相关 | 类似于 Rho，但对异常值更稳健 |
| 名义 | 名义 | Cramer 的 V | 可能高估相关强度 |
| 名义 | 名义 | 卡方统计 | 没有相关强度的信息 |
| 名义 | 名义 | 互信息 | 需要许多数据样本。 |
| 名义 | 区间/比率 /序数 | ANOVA F-score | 仅捕捉线性关系 |
| 名义 | 区间/比率 /序数 | 点-双列相关 | 做出强正态假设 |

*不同方法的比较*

## 不要俘虏：博鲁塔不需要人类的参与

说到特性选择，不能不提到 Boruta。回到 2010 年，当[第一次以 R 包的形式发布](https://web.archive.org/web/20220926085303/https://www.jstatsoft.org/article/view/v036i11)时，它作为一种革命性的特征选择算法迅速成名。

### 为什么博鲁塔是游戏规则的改变者？

到目前为止，我们讨论的所有其他方法都需要人类做出任意的决定。无监督方法需要我们为特征移除设置方差或 VIF 阈值。包装器要求我们决定想要保留的特性的数量。过滤器需要我们选择相关度和要保留的特征数量。嵌入式方法让我们选择正则化强度。博鲁塔不需要这些。

Boruta 是一个简单但统计优雅的算法。它使用来自随机森林模型的特征重要性度量来选择特征的最佳子集，并且它通过引入两个聪明的想法来做到这一点。

1. 首先，特性的重要性分数不能相互比较。相反，每个特征的重要性与其随机化版本的重要性相竞争。为了实现这一点，Boruta 随机排列每个特征来构建它的“影子”版本。

然后，在整个特征集上训练随机森林，包括新的阴影特征。阴影特征中的最大特征重要性用作阈值。在最初的特征中，只有那些重要性高于这个阈值的特征得分。换句话说，只有比随机向量更重要的特征才会被加分。

这个过程反复重复多次。由于每次随机排列不同，阈值也不同，因此不同的特征可能得分。经过多次迭代后，每个原始特征都有一些指向其名称的点。

2. 最后一步是根据每个特性的得分来决定是保留还是丢弃它。博鲁塔的两个聪明想法中的另一个出现了：我们可以使用[二项式分布](https://web.archive.org/web/20220926085303/https://towardsdatascience.com/6-useful-probability-distributions-with-applications-to-data-science-problems-2c0bee7cef28)来模拟分数。

每一次迭代都被认为是一次独立的试验。如果该特性在给定的迭代中得了分，它就是一个保留它的投票；如果没有，那就投票决定放弃它。先验地，我们不知道某个特征是否重要，所以该特征得分的预期试验百分比是 50%。因此，我们可以用 `p=0.5` 的二项式分布来模拟分数。如果我们的特征得分明显高于这个次数，它就被认为是重要的并被保留。如果得分次数少得多，它就被认为不重要并被丢弃。如果它在大约 50%的试验中得分，它的状态是未解决的，但是为了保守起见，我们可以保留它。

例如，如果我们让 Boruta 运行 100 次试验，那么每个特性的预期得分将是 50。如果它接近零，我们丢弃它，如果它接近 100，我们保留它。

[![Graph with example of Boruta](img/34fdefbb1e87d557628561b9c6aa7c28.png)](https://web.archive.org/web/20220926085303/https://i0.wp.com/neptune.ai/wp-content/uploads/feature-selection-methods-4.png?ssl=1)

*Boruta example | Source: author*

Boruta 在许多 Kaggle 比赛中已经证明非常成功，总是值得尝试。它还被成功地用于[预测建筑供暖的能耗](https://web.archive.org/web/20220926085303/https://www.mdpi.com/1996-1073/14/10/2779)或[预测空气污染](https://web.archive.org/web/20220926085303/https://www.researchgate.net/publication/353955153_An_application_of_Machine_learning_with_Boruta_Feature_selection_to_Improve_NO2_pollution_prediction)。

有一个非常直观的 Python 包来实现 Boruta，名为 [BorutaPy](https://web.archive.org/web/20220926085303/https://github.com/scikit-learn-contrib/boruta_py)（现在是 scikit-learn-contrib 的一部分）。这个包的 GitHub readme 演示了用 Boruta 运行特性选择是多么容易。

## 选择哪种特征选择方法？为自己构建一个投票选择器

我们已经讨论了许多不同的特征选择方法。他们每个人都有自己的优点和缺点，做出自己的假设，并以不同的方式得出结论。选哪个？还是我们必须选择？在许多情况下，将所有这些不同的方法组合在一起会使最终的特性选择器比它的每个子部分都更强大。

### 灵感

一种方法是受集合决策树的启发。在这类模型中，包括随机森林和许多流行的梯度提升算法，人们训练多个不同的模型，并让它们对最终预测进行投票。本着类似的精神，我们可以为自己构建一个投票选择器。

想法很简单：实现我们已经讨论过的几个特性选择方法。您的选择可能会受到您的时间、计算资源和数据测量水平的影响。只要你能负担得起，就尽可能多的运行不同的方法。然后，对于每个特征，写下建议将该特征保留在数据集中的选择方法的百分比。如果超过 50%的方法投票支持保留该特性，那么就保留它——否则，就放弃它。

这种方法背后的思想是，虽然一些方法可能由于其固有的偏见而对一些特征做出错误的判断，但是方法的集合应该正确地得到有用的特征集。让我们看看在实践中如何实现！

### 实施

让我们构建一个简单的投票选择器，它集成了三种不同的特性选择方法：

1. 一种基于皮尔逊相关的滤波方法。
2. 一种基于多重共线性的无监督方法。
3. 一个包装器，递归特征消除。

让我们看看这样一个投票选择器可能是什么样子。

进行进口。

```py
from itertools import compress

import pandas as pd
from sklearn.feature_selection import RFE, r_regression, SelectKBest
from sklearn.svm import SVR
from statsmodels.stats.outliers_influence import variance_inflation_factor
```

接下来，我们的 `VotingSelector` 类在 `init` 构造函数之上包含四个方法。其中三个实现了我们想要集成的三种特征选择技术：

1. `_select_pearson()` 进行皮尔逊相关滤波
2. `_select_vif()` 用于基于方差膨胀因子的无监督方法
3. `_select_rbf()` 用于 rbf 包装器

这些方法中的每一种都将特征矩阵 `X` 和目标 `y` 作为输入。基于 VIF 的方法不会使用目标，但是我们仍然使用这个参数来保持所有方法的接口一致，这样我们可以方便地在以后的循环中调用它们。除此之外，每个方法都接受一个关键字参数字典，我们将使用它来传递依赖于方法的参数。解析完输入后，每个方法调用我们之前讨论过的适当的 `sklearn` 或 `statsmodels` 函数，返回要保留的特性名称列表。

投票魔术发生在 `select()` 方法中。在这里，我们简单地迭代三个选择方法，对于每个特征，我们记录它是否应该根据这个方法被保留（1）或丢弃（0）。最后，我们对这些投票取平均值。对于每个特性，如果这个平均值大于投票阈值 0.5（这意味着三个方法中至少有两个投票保留了一个特性），我们就保留它。

这是整个类的代码。

```py
class VotingSelector():
   def __init__(self):
       self.selectors = {
           "pearson": self._select_pearson,
           "vif": self._select_vif,
           "rfe": self._select_rfe,
       }
       self.votes = None

 @staticmethod
   def _select_pearson(X, y, **kwargs):
       selector = SelectKBest(r_regression, k=kwargs.get("n_features_to_select", 5)).fit(X, y)
       return selector.get_feature_names_out()

 @staticmethod
   def _select_vif(X, y, **kwargs):
       return [
           X.columns[feature_index]
           for feature_index in range(len(X.columns))
           if variance_inflation_factor(X.values, feature_index) <= kwargs.get("vif_threshold", 10)
       ]

 @staticmethod
   def _select_rfe(X, y, **kwargs):
       svr = SVR(kernel="linear")
       rfe = RFE(svr, n_features_to_select=kwargs.get("n_features_to_select", 5))
       rfe.fit(X, y)
       return rfe.get_feature_names_out()

   def select(self, X, y, voting_threshold=0.5, **kwargs):
       votes = []
       for selector_name, selector_method in self.selectors.items():
           features_to_keep = selector_method(X, y, **kwargs)
           votes.append(
               pd.DataFrame([int(feature in features_to_keep) for feature in X.columns]).T
           )
       self.votes = pd.concat(votes)
       self.votes.columns = X.columns
       self.votes.index = self.selectors.keys()
       features_to_keep = list(compress(X.columns, self.votes.mean(axis=0) > voting_threshold))
       return X[features_to_keep]
```

让我们看看它在实践中的效果。我们将加载 scikit-learn 内置的臭名昭著的波士顿住房数据。

```py
from sklearn.datasets import load_boston
boston = load_boston()
X = pd.DataFrame(boston["data"], columns=boston["feature_names"])
y = boston["target"]
```

现在，运行特征选择就像这样简单：


它会告诉您，对于给定百分比的最高得分预测，您的模型比随机模型好多少。

### 如何计算

```py
from scikitplot.metrics import plot_lift_curve

fig, ax = plt.subplots()
plot_lift_curve(y_true, y_pred, ax=ax)

run["images/lift_curve"].upload(neptune.types.File.as_image(fig))
```

### 看起来怎么样

因此，对于前 10% 的预测，我们的模型比随机模型好 10 倍以上，对于 20% 的预测，比随机模型好 4 倍以上，以此类推。

### 何时使用

* 每当您希望选择最有希望的客户或交易作为目标，并且希望使用您的模型进行排序时。
* 它可以很好地补充 `ROC AUC` 分数，`ROC AUC` 分数衡量模型的排名/排序性能。

## 23. Kolmogorov-Smirnov plot

`KS` 图有助于评估正类和负类预测分布之间的分离。

为了创建它，您需要：

* 根据预测得分对您的观察结果进行排序，
* 对于排序数据集（深度）的每个截止点 `[0.0, 1.0]`，计算该深度中真阳性和真阴性的比例，
* 在 `Y` 轴上绘制这些分数，正（深度）/正（所有）、负（深度）/负（所有），在 `X` 轴上绘制数据集深度。

因此，它的工作原理类似于累积收益图，但它不是只看正类，而是看正类和负类之间的分离。

Riaz Khan 的这篇[文章对 KS 图和 KS 统计数据进行了很好的解释](https://web.archive.org/web/20221226161840/http://rstudio-pubs-static.s3.amazonaws.com/303414_fb0a43efb0d7433983fdc9adcf87317f.html)。

### 如何计算

```py
from scikitplot.metrics import plot_ks_statistic

fig, ax = plt.subplots()
plot_ks_statistic(y_true, y_pred, ax=ax)

run["images/kolmogorov-smirnov"].upload(neptune.File.as_image(fig))
```

### 看起来怎么样

因此，我们可以看到，最大的差异是在顶部预测的 `0.034` 的分界点。在这个阈值之后，随着我们增加顶部预测的百分比，它会以适中的速度下降。在 `0.8` 左右，情况变得非常糟糕。因此，即使最佳间隔是 `0.034`，我们也可以将它推得更高一点，以获得更积极的分类观察。

## 24. 科尔莫戈罗夫-斯米尔诺夫统计量

如果我们想要绘制 `KS` 图并获得一个可以用作度量的数字，我们可以查看 `KS` 图中的所有阈值（数据集临界值），并找到真阳性和真阴性观察值的分布之间的距离（间隔）最大的阈值。

如果存在一个阈值，对于该阈值，上面的所有观察值都是真的正，下面的所有观察值都是真的负，则我们得到完美的 `KS` 统计值 `1.0`。

### 如何计算

```py
from scikitplot.helpers import binary_ks_curve

res = binary_ks_curve(y_true, y_pred_pos)
ks_stat = res[3]

run["logs/ks_statistic"] = ks_stat
```

### 模型在此指标中的得分情况

通过使用 `KS` 统计数据作为衡量标准，我们能够将 `BIN-101` 列为最佳模型，我们确实希望它是“真正”最佳模型。

### 何时使用

* 当你的问题是对最相关的观察进行排序/优先排序，并且你同样关心积极和消极的类别时。
* 它可以很好地补充 `ROC AUC` 分数，`ROC AUC` 分数衡量模型的排名/排序性能。

## 最后的想法

在这篇博文中，您了解了各种分类指标和性能图表。

我们复习了度量的定义和解释，学习了如何计算它们，并讨论了何时使用它们。

希望有了这些知识，您将完全有能力在未来的项目中处理与度量相关的问题。

![](img/9244906320bb3a7b4063de3b23b8f4a8.png)

为了帮助您最大限度地利用这篇博文中的信息，我准备了：

看看下面这些吧！

## 记录功能

您可以**记录我们为您的机器学习项目覆盖的所有指标和性能图表**，并使用我们的 [Python 客户端](https://web.archive.org/web/20221226161840/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display)在 Neptune 中探索它们。

```py
pip install neptune-client
```

```py
import neptune.new as neptune

run = neptune.init(...)

run["logs/score"] = score
```

* 探索应用中的一切：

访问 Neptune [docs](https://web.archive.org/web/20221226161840/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display) 查看您可以在应用程序中记录和显示的内容。

## 二进制分类指标清单

我们已经为您创建了一个不错的备忘单，它将我在这篇博文中浏览的所有内容都放在一个几页长、易于理解的文档中，您可以在需要任何二进制分类指标相关的内容时打印和使用它。

#### 获取您的二元分类指标清单

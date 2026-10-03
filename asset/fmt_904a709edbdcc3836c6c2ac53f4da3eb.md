
因此，**如果你更关心正类，那么使用 PR AUC** 是一个更好的选择，它对正类的改进更敏感。一个常见的场景是高度不平衡的数据集，其中我们想要找到的肯定类的比例很小（就像在欺诈检测中一样）。我强烈推荐看一下这个 kaggle 内核，以便对不平衡数据集的 ROC AUC 与 PR AUC 进行更长时间的讨论。

**如果你同样关心正负类**或者你的数据集相当平衡，那么使用 **ROC AUC** 是个好主意。

让我们比较这两个指标的实验：

他们对模型的排名相似，但如果你看看实验 [BIN-100](https://web.archive.org/web/20230215020452/https://ui.neptune.ai/neptune-ml/binary-classification-metrics/e/BIN-100/logs) 和 [BIN 102](https://web.archive.org/web/20230215020452/https://ui.neptune.ai/neptune-ml/binary-classification-metrics/e/BIN-102/logs) ，就会发现略有不同。

然而，以平均精确度（PR AUC）计算的改善更大且更清晰。我们从 0.69 到 0.87，同时 ROC AUC 从 0.92 到 0.97。因为摇摆不定 AUC 可能会给人一种非常高性能的错误感觉，而实际上你的模型可能做得不太好。

## F1 得分与 ROC AUC

F1 分数和 ROC AUC 之间的一个很大的区别是，第一个以预测的类为输入，第二个以预测的分数为输入。因此，**对于 F1 分数，您需要选择一个阈值**，将您的观察结果分配给这些类别。通常，如果选择得当，您可以提高模型性能很多。

因此，**如果你关心排名预测**，不需要它们是正确校准的概率，并且你的数据集**不是严重不平衡的**，那么我会选择 **ROC AUC**。

**如果你的数据集严重不平衡**和/或你主要关心正面类，我会考虑使用 **F1 分数**，或精确召回曲线和 **PR AUC**。使用 F1（或 Fbeta）的另一个原因是这些指标更容易解释并与业务利益相关者沟通。

让我们来看看实验结果，以获得更多的见解：

实验在 F1 分数（*阈值=0.5*）和 ROC AUC 上排名相同。但是，F1 值较低，最差和最佳模型之间的差异较大。对于 ROC AUC 评分，值越大，差异越小。特别有意思的是[实验 BIN-98](https://web.archive.org/web/20230215020452/https://ui.neptune.ai/neptune-ml/binary-classification-metrics/e/BIN-98/logs) ，F1 分 0.45，ROC AUC 0.92。其原因是 0.5 的阈值对于一个尚未训练的模型（只有 10 棵树）来说是一个非常糟糕的选择。如果将 F1 值设置为 0.24，则 F1 值为 0.63，如下所示：

如果你想很容易地为每个实验记录这些图，我在这篇文章的结尾附上一个记录助手。

![f1 score by threshold](img/e18baaa6500b600ce5bbd3e39bc4c4e3.png)

*F1 score by threshold*

![](img/8a71967c2a3ed34299dc79e420df5234.png)

## 最后的想法

在这篇博文中，你已经**了解了用于评估二元分类模型的几种常见的指标**。

我们已经讨论了它们是如何定义的，如何解释和计算它们，以及何时应该考虑使用它们。

最后，**我们** **在一个实际问题上比较了那些评估指标**，并讨论了一些你可能面临的典型决策。

有了这些知识，你就有了为下一个二元分类问题选择一个好的评估指标的设备！

**奖金：**

### 为了让事情变得简单一点，我准备了：

看看下面这些吧！

## 记录功能

您可以**记录我们为您的机器学习项目覆盖的所有度量和性能图表**，并使用我们的 [Python 客户端](https://web.archive.org/web/20230215020452/https://docs.neptune.ai/usage/)和[集成](https://web.archive.org/web/20230215020452/https://docs.neptune.ai/integrations/)在 Neptune 中探索它们（在下面的示例中，我使用 [Neptune-LightGBM 集成](https://web.archive.org/web/20230215020452/https://docs.neptune.ai/integrations/lightgbm/)）。

```
pip install neptune-client neptune-lightgbm
```

```
Import neptune.new as neptune

run = neptune.init(...)
neptune_callback = NeptuneCallback(run=run)

gbm = lgb.train(
       params,
       lgb_train,
       callbacks=[neptune_callback],
)

custom_score = ...

run["logs/custom_score"] = custom_score
```

您可以将不同种类的元数据记录到 Neptune，包括指标、图表、参数、图像等等。[查看文档](https://web.archive.org/web/20230215020452/https://docs.neptune.ai/logging/what_you_can_log/)了解更多信息。

## 二进制分类指标清单

我们已经为您创建了一个不错的备忘单，它将我在这篇博文中浏览的所有内容都放在一个几页长、易于理解的文档中，您可以在需要任何二进制分类指标相关的内容时打印和使用它。

### 获取您的二元分类指标清单

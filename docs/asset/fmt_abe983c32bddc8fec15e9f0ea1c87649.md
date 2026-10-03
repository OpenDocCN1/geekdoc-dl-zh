
# 如何处理不平衡的分类和回归数据

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/how-to-deal-with-imbalanced-classification-and-regression-data>

**数据不平衡**是现实世界中普遍存在的固有现象。数据通常表现为带有长尾的偏态分布。然而，目前使用的大多数机器学习算法是围绕每个目标类别（分类）均匀分布的假设设计的。

另一方面，我们不能忘记，许多任务涉及连续的目标，甚至无限的值（回归），其中不存在类之间的硬边界（即年龄预测、深度估计等）。

![Data imbalance](img/3d25d0efdf78b6935f03a101d75a769f.png)

*Data imbalance | Source: Author*

在本文中，我将向您介绍如何处理分类和回归任务中的不平衡数据，并讨论在这种情况下您可以对每个任务使用的性能度量。

从不平衡数据中学习有 3 种主要方法：

## 1 数据方法

*   2 算法方法
*   3 混合（系综）方法
*   不平衡分类数据

## SMOTE 不平衡分类是一个被充分探索和理解的主题。

在实际应用中，我们面临许多挑战，我们只有不均匀的数据表示，其中**少数类**通常是更重要的一个，因此我们需要一些方法来提高其识别率。这个问题对预测建模提出了严峻的挑战，因为学习算法将偏向于**多数阶级**。

我们生活中的重要日常任务，如防止恶意攻击、检测威胁生命的疾病或处理监控系统中的罕见情况，都面临着从 1:1000 到 1:5000 的极端类别不平衡，人们必须设计能够调整和克服这种极端偏差的智能系统。

如何处理不平衡的数据集-数据方法

### 它专注于修改训练集，使其适合标准的学习算法。这可以通过平衡数据集的分布来实现，数据集可以两种方式分类：

![How would you handle an imbalanced dataset?](img/067b15bcf3d8bb37c77d128380ddd3ec.png)

*How would you handle an imbalanced dataset? | [Source](https://web.archive.org/web/20220926103213/https://medium.com/sfu-cspmp/winning-against-imbalanced-datasets-14809437aa62)*

过采样

*   欠采样
*   1.过采样

#### 在这种方法中，我们综合了来自少数民族的新例子。

有几种方法可用于对典型分类问题中使用的数据集进行过采样。但最常见的数据扩充技术被称为**合成少数过采样技术**或简称为 **SMOTE**。

顾名思义，SMOTE 创建的是“合成”的例子，而不是带有替换的过采样。具体来说，SMOTE 的工作方式如下。它从随机选择一个少数类实例开始，并随机找到它的 *k* 个最近的少数类邻居。然后，在连接特征空间中的两个示例的线上随机选择的点处创建合成示例。

![Scatter plot of the class distribution before and after SMOTE](img/6ebceb746ad0ca93242995f316f2c568.png)

*Scatter plot of the class distribution before and after SMOTE | [Source](https://web.archive.org/web/20220926103213/https://colab.research.google.com/drive/10gViloq5Wet40P1fod2MxYYCo8ou4Yg1#scrollTo=mp8WOh3Zj9wS)*

当被添加到训练集时，为少数类创建的来自 SMOTE 的合成示例平衡了类分布，并使分类器创建更大和更不具体的决策区域，帮助分类器更好地概括并减轻过拟合，而不是创建更小和更具体的区域，这将使模型过拟合多数类。

这种方法受数据扩充技术的启发，该技术在手写字符识别中证明是成功的，其中旋转和倾斜等操作是干扰训练数据的自然方式。

现在，我们来看看 SMOTE 的表现。

从混淆矩阵中，我们可以注意到一些事情：

![Confusion matrix of classifiers trained on data synthetic examples and tested on the imbalanced test set](img/5a792380c4cf6ef14ae2d352e15cabb1.png)

*Confusion matrix of classifiers trained on data synthetic examples and tested on the imbalanced test set | [Source](https://web.archive.org/web/20220926103213/https://colab.research.google.com/drive/10gViloq5Wet40P1fod2MxYYCo8ou4Yg1#scrollTo=mp8WOh3Zj9wS)*

在合成例子上训练的分类器概括得很好。

*   分类器很好地识别少数类（真正的否定）。
*   与欠采样相比，它们的假阳性更少。
*   优势

##### 它改善了由随机过采样引起的过拟合，因为生成的是合成样本，而不是现有样本的副本。

*   没有信息丢失。
*   很简单。
*   不足之处

##### 在生成合成示例时，SMOTE 不考虑可能来自其他类的相邻示例。这可能会增加类别的重叠，并会引入额外的噪声。

*   SMOTE 对于高维数据不是很实用。
*   2.欠采样

#### 在这种方法中，我们减少了来自**多数类**的样本数量，以匹配**少数类**的样本数量。

这可以通过几种方式实现：

![Scatter plot of the class distribution before and after applying NearMiss-2](img/bd4828b73b39612c096f3b09de606c5f.png)

*Scatter plot of the class distribution before and after applying NearMiss-2 | [S](https://web.archive.org/web/20220926103213/https://colab.research.google.com/drive/10gViloq5Wet40P1fod2MxYYCo8ou4Yg1#scrollTo=mp8WOh3Zj9wS)[ource](https://web.archive.org/web/20220926103213/https://colab.research.google.com/drive/10gViloq5Wet40P1fod2MxYYCo8ou4Yg1#scrollTo=mp8WOh3Zj9wS)*

**随机抽样器**：从多数类中随机选取几个样本，是平衡数据最简单快捷的方法。

1.  **NearMiss**：通过实现 [3 种不同的试探法](https://web.archive.org/web/20220926103213/https://imbalanced-learn.org/stable/under_sampling.html#mathematical-formulation)，给选中的样本添加一些常识性的规则，但在本文中，我们将只关注其中一种。
2.  **NearMiss-2** 与三个最远的少数类实例具有最小平均距离的多数类实例。
    *   从混淆矩阵中，我们可以注意到一些事情：

![Confusion matrix of classifiers trained on undersampled examples and tested on the imbalanced test set](img/de6fed2d388a58c898a969a4a02e844c.png)

*Confusion matrix of classifiers trained on undersampled examples and tested on the imbalanced test set | [Source](https://web.archive.org/web/20220926103213/https://colab.research.google.com/drive/10gViloq5Wet40P1fod2MxYYCo8ou4Yg1#scrollTo=mp8WOh3Zj9wS)*

在识别多数类（真正值）时，欠采样与过采样相比表现不佳。但除此之外，它比过采样更好地识别少数类，并且具有更少的假阴性。

*   优势

##### 数据科学家可以平衡数据集，并降低他们的分析或机器学习算法偏向大多数的风险。因为如果不进行重采样，科学家可能会得出所谓的准确性悖论，即他们运行的分类模型具有 90% 的准确性。然而，仔细观察，他们会发现结果在很大程度上属于多数阶级。

*   更少的存储需求和更好的分析运行时间。更少的数据意味着您或您的企业需要更少的存储和时间来获得有价值的见解。
*   不足之处

##### 移除足够多的多数样本以使多数类的大小与少数类的大小相同或相似会导致大量数据丢失。

*   所选的多数类样本可能会有偏差，这意味着它可能无法准确代表真实世界，并且分析结果可能不准确。因此，它会导致分类器在真实的看不见的数据上表现不佳。
*   由于这些缺点，一些科学家可能更喜欢过采样。它不会导致任何信息丢失，并且在某些情况下，可能比欠采样执行得更好。但是过采样也不是完美的。因为过采样通常涉及复制少数事件，所以会导致过拟合。

“SMOTE 和欠采样的组合比普通欠采样的性能更好。”

> *“The combination of SMOTE and under-sampling performs better than plain under-sampling.”*
>
> [SMOTE：合成少数过采样技术](https://web.archive.org/web/20220926103213/https://arxiv.org/abs/1106.1813)，2011
>
> 为了平衡这些问题，某些情况下可能需要将过采样和欠采样结合起来，以获得最逼真的数据集和准确的结果。

如何处理不平衡数据——算法方法

### 这种方法集中于修改现有的模型，以减轻它们对多数群体的偏见。这需要对修改的学习算法有很好的洞察力，并精确识别其在学习偏斜分布的表示时失败的原因。

![Algorithm approach – best models for imbalanced classification](img/266585408ab633ac0df87704e44e6107.png)

*Algorithm approach – best models for imbalanced classification | [Source](https://web.archive.org/web/20220926103213/https://medium.com/analytics-vidhya/what-precision-recall-f1-score-and-accuracy-can-tell-you-fe1eab1ada5a)*

最流行的技术是成本敏感方法（**加权学习者**）。在这里，给定的模型被修改，以纳入不同的惩罚为每一组考虑的例子。换句话说，**我们使用焦点损失，在我们的成本函数中，我们将较高的权重分配给少数类，这将惩罚模型对少数类的错误分类，同时减少多数类的权重，使模型更加关注代表性不足的类**。从而提高了它在学习过程中的重要性。

另一个有趣的算法级解决方案是应用**单类学习或单类分类（简称 OCC）**，专注于目标群体，创建数据描述。通过这种方式，我们消除了对任何群体的偏见，因为我们只关注一组对象。

OCC 在不平衡分类问题中是有用的，因为它提供了异常值和异常检测的技术。它通过对多数类数据（也称为正例）拟合模型，并预测新数据是属于多数类还是属于少数类（也称为负例），这意味着它是异常值/异常值。

OCC 问题通常是实际的分类任务，其中多数类数据很容易获得，但少数类数据很难、很昂贵，甚至不可能收集，即引擎工作、欺诈交易、计算机系统的入侵检测等等。

如何处理不平衡数据——混合方法

### 杂交是一种利用单个组件优势的方法。在处理不平衡分类数据时，一些工作提出了混合采样和代价敏感学习。换句话说，结合**数据**和**算法**的水平接近。这种**两阶段训练的想法，即将**数据级解决方案与算法级解决方案（即分类器集成）合并，从而产生健壮和高效的学习器，非常受欢迎。

它首先通过应用数据级方法来工作。如您所知，数据级方法通过使用过采样或欠采样来修改训练集，以平衡多数类和少数类之间的类分布。

![Example scheme of the hybrid approach](img/1d35478e262dca26513718aedca43c8e.png)

*Example scheme of the hybrid approach | [Source](https://web.archive.org/web/20220926103213/https://link.springer.com/article/10.1007/s42979-020-0119-4)*

然后，使用具有平衡类别分布的预处理数据来训练分类器集成，换句话说，训练多个分类器的集合，从该集合中导出新的分类器，该新的分类器比任何组成分类器执行得更好。因此，创建一个健壮而有效的学习器，它继承了数据级和算法级方法的优点，同时减少了它们的缺点。

从混淆矩阵中，我们可以注意到一些事情：

![Confusion matrix of hybrid classifiers trained and tested on the imbalanced test set](img/8a479d829f268a9c0baf594b0a6beece.png)

*Confusion matrix of hybrid classifiers trained and tested on the imbalanced test set | [Source](https://web.archive.org/web/20220926103213/https://colab.research.google.com/drive/10gViloq5Wet40P1fod2MxYYCo8ou4Yg1#scrollTo=mp8WOh3Zj9wS)*

当涉及到识别多数类时，混合分类器比欠采样执行得更好

*   并且，在识别少数类时，几乎与欠采样和过采样一样好。
*   基本上是两全其美！

不平衡分类的性能度量

### 在这一节中，我们回顾了在处理不平衡分类数据时常用的性能指标及其有效性。

混淆矩阵

*   ROC 和 AUC
*   精确召回
*   f 分数
*   1.混淆矩阵

#### 对于二进制分类问题，**混淆矩阵**定义了性能测量的基础。大多数性能指标都来自混淆矩阵，即准确度、误分类率、精确度和召回率。

然而，当数据不平衡时，**精度是不合适的。因为该模型可以通过准确预测多数类而对少数类表现不佳来实现更高的准确性，在大多数情况下，少数类是我们最关心的类。**

2.ROC 和 AUC 不平衡数据

#### 为了适应少数类别，提出了接收机工作特性（ROC）曲线作为真阳性（TP）率和假阳性（FP）率之间权衡范围的度量。另一个重要的性能指标是曲线下面积（AUC），这是一个常用的性能指标，用于在单个得分中总结 ROC 曲线。此外，AUC 不偏向于模型在多数或少数类上的表现，这使得这种方法在处理不平衡数据时更合适。

![ROC and AUC imbalanced data](img/dd4efe53f9f2c3b24ebb3d460962b601.png)

*ROC and AUC imbalanced data | [Source](https://web.archive.org/web/20220926103213/https://i.ytimg.com/vi/afQ_DyKMxUo/maxresdefault.jpg)*

3.精确度和召回率

#### 从混淆矩阵中，我们还可以推导出**精度和**召回性能指标。

精度对于类不平衡是很重要的，它不受类不平衡的影响，因为它的计算中不包括真负数的数量。

精度和召回率的一个缺点是，与精度一样，在这两者之间可能会有一些不平衡，我们希望提高少数类的 TP，然而，FP 的数量也可以增加。

4.f 分数

#### 为了平衡查全率和查准率，即提高查全率，同时保持较低的查准率，建议将 **F 值**作为查准率和查全率的调和平均值。

由于 F-score 同等地加权、精确和回忆，并且平衡了这两个问题，它不太可能偏向多数或少数类。[【2】](https://web.archive.org/web/20220926103213/https://docs.google.com/document/d/1jlcYg_zmBwEJJOP79bV4PfcftpclGzEEvS20TjgOcBY/edit#heading=h.ubjlh9z2r0v)

在我为您准备的 Colab 笔记本中，用 3 个不平衡分类方法代码示例检查[这个实验。](https://web.archive.org/web/20220926103213/https://colab.research.google.com/drive/10gViloq5Wet40P1fod2MxYYCo8ou4Yg1?usp=sharing)

不平衡回归数据

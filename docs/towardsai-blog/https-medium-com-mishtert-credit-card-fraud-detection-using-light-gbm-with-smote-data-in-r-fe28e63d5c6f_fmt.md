
# R 中的信用卡欺诈检测：最佳 AUC 得分为 99.2%

> 原文：<https://pub.towardsai.net/https-medium-com-mishtert-credit-card-fraud-detection-using-light-gbm-with-smote-data-in-r-fe28e63d5c6f?source=collection_archive---------2----------------------->

![](img/941fb420259dfc6fcaf6e54a28865a87.png)

## 欺诈 | 异常检测

## 轻型 GBM 模型 & 不平衡数据集中的合成数据点

![](img/d65760a17d0863026aa079af5beb0193.png)

## 什么是轻 GBM

Light GBM 是一个高性能的梯度推进（GBDT、GBRT、GBM 或 MART）框架，用于分类、机器学习和排名相关的任务。

轻型 GBM 纵向生长树，而其他算法横向生长树。

![](img/ad50ec9e41d1a929f5fcf69d32ebb176.png)

轻型 GBM

Light GBM 按叶生长树，而其他算法按层生长。具有最大 delta 损失的叶子生长。通过生长相同的叶子，逐叶算法可以比逐层算法减少更多的损失。

Light GBM 因其速度而受到关注（Light GBM 中的 Light 这个名称意味着速度），并且已知使用**低内存**和**专注于准确性**以及**支持 GPU 学习**。

> **优点：**
> - 训练速度更快，效率更高
> - 低内存使用率
> - 更高的精确度
> - 并行和 GPU 学习支持
> - 轻松处理大规模数据

一般来说，不建议对小数据集使用轻量级 GBM，因为担心过度拟合。

在本文中，SMOTE 数据集上的 Light GBM 用于探索 AUC 相对于原始不平衡数据集如何提高。

## 关于数据

本例使用的数据来自 [**Kaggle — 信用卡欺诈检测**](https://www.kaggle.com/mlg-ulb/creditcardfraud)

数据集包含欧洲持卡人在 2013 年 9 月的信用卡交易。该数据集显示了两天内发生的交易，其中 284,807 笔交易中有 492 笔欺诈。

数据集高度不平衡，正类（欺诈）占所有交易的 0.172%。

它只包含作为 PCA 变换结果的数字输入变量。不幸的是，由于保密问题，原始特征和更多关于数据的背景信息没有提供。

`V1`、`V2`……`V28` 是通过 PCA 获得的主要成分，唯一没有通过 PCA 转化的特征是“时间”和“数量”。特征“时间”包含数据集中每个事务和第一个事务之间经过的秒数。

特征“金额”是交易金额，该特征可用于依赖于示例的成本敏感学习。特征“类别”是响应变量，在欺诈的情况下取值 1，否则取值 0。

## 模型的准确性

鉴于类别不平衡率，建议使用精确度-召回曲线下的面积（AUPRC）来测量精确度。混淆矩阵精度对于不平衡分类没有意义。出于解释的目的，我在本文中捕获了 AUC。

## 加载库和读取数据

```
library(tidyverse) # metapackage with lots of helpful functions
library(lightgbm) # loading LightGBM
library(pROC) # to use with AUC
library(smotefamily) #create SMOTE dataset
library(RColorBrewer)#used for chart
library(scales) #used for chart
```

阅读数据和快速检查表明，数据是不平衡的，99%以上的数据被标记为非欺诈，而<1% 被标记为欺诈交易。

![](img/dfdcf925f25fefbf83613a96816728cd.png)

~99.83% 非欺诈交易

由于数据已被匿名化，并且不包含任何可解释的特征，除了时间（交易之间经过的时间，在我看来无法有意义地使用）、金额和类别之外，没有进行太多的 EDA。

因此决定直接进入模型训练，并使用测试集进行预测。

首先，使用原始不平衡数据训练和测试模型，以了解其性能。

## Light GBM 原始数据参数

> 参数调整或 Light GBM 的整套可用参数在此不讨论，因为这不在本文范围内

选择“auc”作为度量标准，因为混淆矩阵可能不是该数据集准确性的正确度量。

![](img/e0ce34977b85e8243fda90c3f0c36173.png)

通过简单的参数调整，我们能够获得 97.99% 的 AUC，并选择了 13 个重要特征。

![](img/6d7086d8c8af451ea5de618a9a1f8f53.png)

97.99% AUC，13 个特征被选中

## 合成少数类过采样技术（SMOTE）

SMOTE 是一种以平衡方式增加数据集中案例数量的统计技术。该模块通过从您作为输入提供的现有少数案例生成新实例来工作。新手可以阅读[这里](http://rikunert.com/SMOTE_explained)更好地理解。

![](img/6c94b98a0445682d9fdaacb0a4ac3d3b.png)

图片来自：[Advantages-SMOTE-Black-red-and-blue-dots-indicate-major-class-samples-minority.png](https://www.researchgate.net/publication/276039577/figure/fig1/AS:612936859000832@1523146943418/Advantages-of-SMOTE-Black-red-and-blue-dots-indicate-majority-class-samples-minority.png)

## 使用 SMOTE 技术创建数据

![](img/219b7029d759fec20a7f4bfda684c163.png)

在上图中，代码的第一行表示，我们预计非欺诈交易数据占总交易的 65%，其余 35% 为欺诈交易。

生成新的合成数据点后，数据集包含约 35% 标记为欺诈的交易。实施 SMOTE 后，可以看到在实际欺诈交易附近生成了更多的合成数据。如果您已经看到了上面的代码行，我们选择了 `K=5`，这将解释新数据点集中在原始数据点周围的原因。

## 左：原始数据 | 右：SMOTE 数据

基于 SMOTE 数据的轻量级 GBM 参数和模型训练

![](img/60e393fceac0b2087f670cec45c6cd2e.png) ![](img/2665343d991dfa2af1a1bb905c1eafe7.png)

参数调整与用于提高 AUC 的原始数据略有不同。

## “结果是 AUC 为 98.21%，最佳得分为 99.2%，7 个特征被捕获为重要特征，而原始数据为 13 个特征。”

![](img/2cd0f5360f2b2ccc517ba76cd2e1236a.png)

特征重要性比较

![](img/75ba976f6e63a189cfc92cccec78b2f2.png)

> 左：原始数据 | 右：SMOTE 数据

## AUC、迭代和最佳分数的比较

![](img/045d849ac0d369b4ecc11c4f669f3100.png) ![](img/f1537f25fb3db42769f6b64faa00c4f1.png)

SMOTE 数据的最佳 AUC 评分为 99.2%，而原始数据为 98.2%。

## 比较 AUC、迭代次数和最佳分数

> SMOTE 数据的最佳 AUC 评分为 99.2%，而原始数据为 98.2%。

![](img/11cad025fa10d95c91b7060f231e7ccd.png)

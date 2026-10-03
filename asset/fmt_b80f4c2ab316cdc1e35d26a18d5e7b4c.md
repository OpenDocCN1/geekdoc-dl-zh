
# 特征选择方法

互信息解决了相关性带来的问题。它有效地捕捉了给定变量之间的任何非线性关系。这有助于我们消除与目标变量没有显著关系的特征，帮助我们加强预测模型。互信息背后的思想是信息增益。它提出了这样一个问题：一个变量能从另一个变量中提取多少信息？或者，使用另一个变量可以跟踪一个变量的多少移动（增加或减少）？

对于相同的关系，正弦波和线性，互信息得分如下：

![](img/62cadb4db7c312c0ae944328eb72d1ee.png)

*Mutual information scores*

互信息正确地暗示了强正弦波关系，使得它在捕捉关于非线性关系的信息时更有能力。正弦关系的互信息是`0.781`，而相同关系的相关性是`-0.389`。

## 卡方检验

这是一种统计工具或测试，可用于分类特征组，在频率分布的帮助下评估关联或相关的可能性。

## 多元选择

也称为包装方法，多变量选择技术每次选取一组特征，并测试该组预测目标变量的能力。

**正向选择：** 这种方法从最少数量的特征开始，测量集合在预测时的表现。每次迭代，它都会添加另一个变量，这个变量是根据最佳性能（与所有其他变量相比）选择的。所有集合中具有最佳性能的集合被最终确定为特征集合。

**后向淘汰：** 类似于前向选择，只是方向相反。向后消除从所有可能的特性开始，并在每次迭代中测量性能，消除无关的变量，或者与特性集配对时性能很差的变量。

与向前选择相比，向后淘汰通常是首选方法。这是因为在正向选择中，抑制效应会碍事。当一个变量只有在另一个变量保持不变的情况下才能得到最佳利用时，就会出现抑制效应。换句话说，对于新添加的特征，集合中已存在的特征可能变得不重要。为了避免这种情况，可以使用`p`值，尽管这是一个有点争议的统计工具。

**递归特征消除：** 类似于向后消除，但它用递归方法代替了迭代方法。这是一个贪婪的优化算法，与一个模型一起寻找优化的特性集。

**线性判别分析（LDA）：** 帮助您找到特征的线性组合，将两个或多个类别的分类变量分开。

**ANOVA：** 又名“方差分析”，类似于`LDA`，但使用一个或多个分类特征和一个连续目标。这是一个统计测试，测试不同组的平均值是否相似。

**嵌入式方法：** 一些机器学习模型自带内置的特征选择方法。它们被设计为根据特征在预测目标方面的性能对特征应用系数。表现不佳的变量的系数非常低或为零，这就（几乎）完全将它们从学习方程中忽略了。嵌入方法的例子是岭和套索模型，它们是回归问题中使用的线性模型。

## 摘要

至此，我们已经完成了本指南的所有内容。请注意，这里提到的每一步都有几个副主题，值得他们自己的文章。我们探索的步骤和技术是最常用和最流行的工作方法。

完成数据预处理后，可以将数据分为训练集、测试集和验证集，用于模型拟合和模型预测阶段。感谢阅读，祝你的模特好运！

### 资源/参考链接

1. [外推和内插](https://web.archive.org/web/20221206194718/http://dept.harpercollege.edu/chemistry/chm/100/dgodambe/thedisk/labtech/data7.htm)

2. [统计学介绍：平均值、中位数和众数](https://web.archive.org/web/20221206194718/https://365datascience.com/tutorials/statistics-tutorials/mean-median-and-mode/)

3. [梯度下降](https://web.archive.org/web/20221206194718/https://machinelearningmastery.com/gradient-descent-for-machine-learning/)

4. [类别编码器的类型](https://web.archive.org/web/20221206194718/https://towardsdatascience.com/how-to-encode-categorical-data-d44dde313131)

5. [关联类型](https://web.archive.org/web/20221206194718/https://www.statisticssolutions.com/correlation-pearson-kendall-spearman/)

6. [相互信息](https://web.archive.org/web/20221206194718/https://machinelearningmastery.com/information-gain-and-mutual-information/)

7. [单变量与多变量分析](https://web.archive.org/web/20221206194718/https://www.geeksforgeeks.org/univariate-bivariate-and-multivariate-data-and-its-analysis/)

8. [特征选择方法](https://web.archive.org/web/20221206194718/https://www.analyticsvidhya.com/blog/2016/12/introduction-to-feature-selection-methods-with-an-example-or-how-to-select-the-right-variables/)

9. [线性判别分析](https://web.archive.org/web/20221206194718/https://machinelearningmastery.com/linear-discriminant-analysis-for-machine-learning/)


[medium.com](https://medium.com/towards-artificial-intelligence/use-of-decision-trees-and-random-forest-in-machine-learning-1e35e737b638)

请务必查看我的上述帖子，以深入了解**混淆矩阵**和**分类报告**。

## 1. 混淆矩阵

![](img/e5284d297c86e2f2d9fd745b24eb15db.png)

基于上述归一化的混淆矩阵，朴素贝叶斯分类器表现良好，预测了高百分比的真实标签。

## 2. 分类报告和错误度量

![](img/3ea647792c2348b708435ebf3e3bb9fa.png)

**分类报告**显示了基于每个类别的主要分类度量的表示，并给出了对分类器行为的更深层次的直觉，而不是全局准确性。这些指标是根据真阳性和假阳性以及真阴性和假阴性来定义的。

需要注意的一个重要方面是“教育”类别的分数。获得了 1.00 的精确度分数，这相当于被分类为阳性的所有实例的 100% 分数。然而，0.4 的不良回忆分数（< 0.5）被获得，同时 f1 分数略高于平均水平，为 0.57。这表明**对于所有实际上为阳性的实例，低百分比实际上被正确分类**。对于数据集中 25 个实际出现的“教育”文章的低支持，也许在“教育”类别中训练更多的文章将有助于提高分数。

![](img/68496eb2752fa482aea503b230506f58.png)

**在全球基础上**，我们还通过将测试标签与预测标签进行比较，计算了各种**误差指标**，如准确度、精确度、召回率和 f1 分数。总体而言，朴素贝叶斯分类器获得的分数远高于基线 0.5。

## 已训练模型的部署

![](img/24ba95fd233c2bfe1af8b947a81f102e.png)

### 主题名称预测

使用训练好的模型，让我们请求用户输入新的文本。

下面的例子接收一个新的文本，并调用上面定义的函数对标签进行预处理和预测。

![](img/25cd7a6733713dc769c168e39558a284.png)![](img/4e286dd456016abde0a522fe980ba9c3.png)![](img/32a60b7a3cdf319d21ecb3dc49508d49.png)

### 更多示例新闻片段的结果

![](img/bfc4ad1b3d1d8659ae561f67f767ef2d.png)![](img/10166ed73cdf2d760e70ec8f604c5c3e.png)![](img/40f3940c708ba483cd1a630c183bc03b.png)

## 结论

LDA 的建模目标已经成功实现。对于主题和术语的评估，从新的语料库中获得最佳的主题数量。这样，**就能够确定各种主题类别，并解开隐藏的主题结构**。

此外，朴素贝叶斯分类器的使用再次被证明适用于文本分类。在大量数据用于训练的情况下，基于对结果的评估，主题建模和文本分类的结果是令人满意的。

通过使用从互联网上提取的各种新闻片段测试训练好的模型，**结果被证明是积极的，并且在主题标签应该是什么的预期之内**。

## 参考

1. [世界的数字化：从边缘到核心](https://www.seagate.com/files/www-content/our-story/trends/files/idc-seagate-dataage-whitepaper.pdf)
2. [什么是文本挖掘、文本分析和自然语言处理](https://www.linguamatics.com/what-text-mining-text-analytics-and-natural-language-processing)
3. [通过文本挖掘从非结构化数据中发掘洞察力](https://www.peakindicators.com/blog/unlocking-insights-from-unstructured-data-with-text-mining)
4. [如何用 Python 清理机器学习的文本](https://machinelearningmastery.com/clean-text-machine-learning-python/)
5. [LDAvis：一种可视化和解释主题的方法](https://www.aclweb.org/anthology/W14-3110.pdf)
6. [文本分类算法综述](https://arxiv.org/abs/1904.08067)

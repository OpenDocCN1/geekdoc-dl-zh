
```py
import matplotlib.pyplot as plt
import seaborn as sns

%matplotlib inline
sns.barplot(x=feature_imp, y=feature_imp[:10].index)
plt.xlabel('Feature Importance Score')
plt.ylabel('Features')
plt.title("Visualizing Important Features")
plt.legend()
plt.show() 
```

![](img/caa9dbefd826980a2baa3256af1434dc.png)

Features vs Feature Importance Score

## 优点和缺点

虽然随机森林可用于分类和回归，但它在以下方面优于其他算法：

- 这是一种稳健且通用的算法。
- 它可用于处理给定数据中缺失的值。
- 它可以用来解决无监督的最大似然问题。
- 理解算法是一件轻而易举的事。
- 默认超参数用于给出良好的预测。
- 解决了过拟合问题。
- 它可以用作特征选择工具。
- 它能很好地处理高维数据。

一些不利因素伴随着优势：

- 这在计算上是昂贵的。
- 这很难解释。
- 大量的树木需要大量的时间。
- 创建预测通常很慢。

## 总结和结论

Random Forest 的简单性、多样性、健壮性和可靠性胜过其他可用的算法。通过调整超参数和选择关键特征，它为提高模型的精度提供了很大的空间。

本文从描述决策树如何经常充当绊脚石，以及随机森林分类器如何拯救开始。继续，差异和实时应用的探索。后来，通过同时探索其中的数学味道，伪代码被分解成不同的阶段。在下一节中，我们将介绍实际的编码经验。

还有很多，随机森林是解决机器学习可解决问题的一种方式。

### 参考

[https://towards data science . com/understanding-random-forest-58381 e 0602d 2](https://towardsdatascience.com/understanding-random-forest-58381e0602d2)

[https://synced review . com/2017/10/24/how-random-forest-algorithm-works-in-machine-learning/](https://syncedreview.com/2017/10/24/how-random-forest-algorithm-works-in-machine-learning/)

[https://builtin.com/data-science/random-forest-algorithm](https://builtin.com/data-science/random-forest-algorithm)

[https://www . data camp . com/community/tutorials/random-forests-classifier-python](https://www.datacamp.com/community/tutorials/random-forests-classifier-python)

[https://en.wikipedia.org/wiki/Random_forest](https://en.wikipedia.org/wiki/Random_forest)

[https://en.wikipedia.org/wiki/Out-of-bag_error](https://en.wikipedia.org/wiki/Out-of-bag_error)

[https://sci kit-learn . org/stable/modules/generated/sk learn . ensemble . randomforestclassifier . html](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)

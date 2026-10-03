
我们已经根据花瓣的亮度（颜色）和花瓣的大小绘制了每一幅花的图像（这是一个任意的例子，所以请原谅我的不正式）。

我们可以清楚地看到图像是一朵向日葵，但是如果我们的新图像与一朵三色堇和两朵向日葵的距离相等，`k-NN` 会怎么想？

嗯，`k-NN` 将检查三个最近的邻居（`k=3`），因为向日葵有两票，三色紫罗兰有一票，所以向日葵类将被选中。

**要将 `k-NN` 投入使用，请确保您已经使用了本教程的“下载”部分来下载源代码和示例数据集。**

从那里，打开一个终端并执行以下命令：

```py
$ python classify_iris.py 
[INFO] loading data...
[INFO] using 'knn' model
[INFO] evaluating...
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        15
  versicolor       0.92      0.92      0.92        12
   virginica       0.91      0.91      0.91        11

   micro avg       0.95      0.95      0.95        38
   macro avg       0.94      0.94      0.94        38
```

这里你可以看到 `k-NN` 在 `Iris` 数据集上获得了 95% 的准确率，这是一个不错的开始！

让我们来看看我们的 3 场景数据集：

```py
python classify_images.py --model knn
[INFO] extracting image features...
[INFO] using 'knn' model
[INFO] evaluating...
              precision    recall  f1-score   support

       coast       0.84      0.68      0.75       105
      forest       0.78      0.77      0.77        78
     highway       0.56      0.78      0.65        54

   micro avg       0.73      0.73      0.73       237
   macro avg       0.72      0.74      0.72       237
weighted avg       0.75      0.73      0.73       237
```

在 3 场景数据集上，`k-NN` 算法获得了 **75% 的准确率**。

特别是，`k-NN` 正在努力识别“高速公路”类（约 56% 的准确率）。

在本教程的剩余部分，我们将探索提高图像分类精度的方法。

关于 `k-最近邻` 算法如何工作的更多信息，请务必[参考这篇文章](https://pyimagesearch.com/2016/08/08/k-nn-classifier-for-image-classification/)。

### 朴素贝叶斯

[![](img/ea06864d48e52d17a1e19d384cc8b6d0.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/python_ml_naivebayes.jpg)

**Figure 7:** The Naïve Bayes machine learning algorithm is based upon Bayes’ theorem ([source](https://chrisalbon.com/machine_learning/naive_bayes/naive_bayes_classifier_from_scratch/)).

在 `k-NN` 之后，朴素贝叶斯通常是从业者将研究的第一个真正的机器学习算法。

该算法本身自 20 世纪 50 年代以来就已经存在，并经常用于为未来的实验获取基线（特别是在与文本检索相关的领域）。

朴素贝叶斯算法由于贝叶斯定理而成为可能（**图 7**）。

本质上，朴素贝叶斯将分类表述为一种预期概率。

给定我们的输入数据，`D`，我们寻求计算给定类别的概率，`C`。

形式上，这变成了`P(C | D)`。

为了实际计算概率，我们计算图 7 的分子（忽略分母）。

该表达式可以解释为：

1. 计算给定类的输入数据的概率（例如，给定的花是具有 4.9 厘米萼片长度的鸢尾的概率）
2. 然后乘以我们在整个数据群体中遇到该类的概率（例如，甚至首先遇到*鸢尾 Setosa* 类的概率）

让我们继续将朴素贝叶斯算法应用于虹膜数据集：

```py
$ python classify_iris.py --model naive_bayes
[INFO] loading data...
[INFO] using 'naive_bayes' model
[INFO] evaluating...
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        15
  versicolor       1.00      0.92      0.96        12
   virginica       0.92      1.00      0.96        11

   micro avg       0.97      0.97      0.97        38
   macro avg       0.97      0.97      0.97        38
weighted avg       0.98      0.97      0.97        38
```

我们现在达到了 98% 的准确率，比 `k-NN` 算法有了显著的提高！

现在，让我们将朴素贝叶斯应用于 3 场景数据集进行图像分类：

```py
$ python classify_images.py --model naive_bayes
[INFO] extracting image features...
[INFO] using 'naive_bayes' model
[INFO] evaluating...
              precision    recall  f1-score   support

       coast       0.69      0.40      0.50        88
      forest       0.68      0.82      0.74        84
     highway       0.61      0.78      0.68        65

   micro avg       0.65      0.65      0.65       237
   macro avg       0.66      0.67      0.64       237
weighted avg       0.66      0.65      0.64       237
```

啊哦！

看起来我们在这里只获得了 66% 的准确率。

这是否意味着 `k-NN` 比朴素贝叶斯更好，我们应该总是使用 `k-NN` 进行图像分类？

没那么快。

我们在这里可以说的是，对于这个*特定项目*和*这个特定的提取特征集*，`k-NN` 机器学习算法*优于*朴素贝叶斯。

我们*不能*说 `k-NN` 比朴素贝叶斯好，我们应该总是用 `k-NN` 代替。

认为一种机器学习算法总是比另一种更好是我看到许多新的机器学习从业者陷入的一个陷阱——不要犯这个错误。

有关朴素贝叶斯机器学习算法的更多信息，请务必参考这篇[优秀文章](https://becominghuman.ai/naive-bayes-theorem-d8854a41ea08)。

### 逻辑回归

[![](img/155c1a2ea1bd7e1038b3a42cb5d5c989.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/python_ml_logistic_regression.png)

**图 8:** 逻辑回归是一种基于逻辑函数始终在`[0，1]`范围内的机器学习算法。类似于线性回归，但是基于不同的函数，每个机器学习和 Python 爱好者都需要知道逻辑回归（[来源](https://www.datacamp.com/community/tutorials/understanding-logistic-regression-python)）。

我们要探索的下一个机器学习算法是逻辑回归。

逻辑回归是一种监督分类算法，通常用于预测类别标签的*概率*（逻辑回归算法的输出总是在`[0，1]`范围内）。

逻辑回归在机器学习中被大量使用，并且是任何机器学习从业者在其 Python 工具箱中需要逻辑回归的算法。

让我们将逻辑回归应用于 `Iris` 数据集：

```py
$ python classify_iris.py --model logit
[INFO] loading data...
[INFO] using 'logit' model
[INFO] evaluating...
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        15
  versicolor       1.00      0.92      0.96        12
   virginica       0.92      1.00      0.96        11

   micro avg       0.97      0.97      0.97        38
   macro avg       0.97      0.97      0.97        38
weighted avg       0.98      0.97      0.97        38
```

在这里我们能够获得 98% 的分类准确率！

此外，请注意，`Setosa` 和 `Versicolor` 类的分类 100% 正确！

现在让我们将逻辑回归应用于图像分类的任务：

```py
$ python classify_images.py --model logit
[INFO] extracting image features...
[INFO] using 'logit' model
[INFO] evaluating...
              precision    recall  f1-score   support

       coast       0.67      0.67      0.67        92
      forest       0.79      0.82      0.80        82
     highway       0.61      0.57      0.59        63

   micro avg       0.70      0.70      0.70       237
   macro avg       0.69      0.69      0.69       237
weighted avg       0.69      0.70      0.69       237
```

逻辑回归在这里的表现略好于朴素贝叶斯，获得了 69% 的准确率，但是为了击败 `k-NN`，我们需要一个更强大的 Python 机器学习算法。

### 支持向量机

[![](img/fa30577cee33b393f9fceec1e5f524a1.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/python_ml_svm.png)

**Figure 9:** Python machine learning practitioners will often apply Support Vector Machines (SVMs) to their problems. SVMs are based on the concept of a hyperplane and the perpendicular distance to it as shown in 2-dimensions (the hyperplane concept applies to higher dimensions as well).

支持向量机（SVM）是非常强大的机器学习算法，能够通过*内核技巧*学习非线性数据集上的分离超平面。

如果一组数据点在一个`N`维空间中不是线性可分的，我们可以*将它们*投影到一个更高维度——也许在这个更高维度的空间中，数据点*是*线性可分的。

支持向量机的问题是，调整 `SVM` 上的旋钮以使其正常工作可能是一件痛苦的事情，尤其是对于新的 Python 机器学习实践者来说。

使用支持向量机时，通常需要对数据集进行*多次*实验来确定：

1. 适当的核类型（线性、多项式、径向基函数等。）
2. 内核函数的任何参数（例如多项式的次数）

如果一开始，你的 `SVM` 没有获得合理的精度，你会想回去调整内核和相关参数——调整 `SVM` 的这些旋钮对于获得一个好的机器学习模型至关重要。也就是说，让我们将 `SVM` 应用于虹膜数据集：

```py
$ python classify_iris.py --model svm
[INFO] loading data...
[INFO] using 'svm' model
[INFO] evaluating...
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        15
  versicolor       1.00      0.92      0.96        12
   virginica       0.92      1.00      0.96        11

   micro avg       0.97      0.97      0.97        38
   macro avg       0.97      0.97      0.97        38
weighted avg       0.98      0.97      0.97        38
```

就像逻辑回归一样，我们的 `SVM` 获得了 **98% 的准确率** —为了在 `SVM` 的虹膜数据集上获得 100% 的准确率，我们需要进一步调整内核的参数。

让我们将 `SVM` 应用于 3 场景数据集：

```py
$ python classify_images.py --model svm
[INFO] extracting image features...
[INFO] using 'svm' model
[INFO] evaluating...
              precision    recall  f1-score   support

       coast       0.84      0.76      0.80        92
      forest       0.86      0.93      0.89        84
     highway       0.78      0.80      0.79        61

   micro avg       0.83      0.83      0.83       237
   macro avg       0.83      0.83      0.83       237
```

**哇，83% 的准确率！**

这是迄今为止我们看到的最好的精确度！

显然，如果调整得当，支持向量机非常适合非线性可分数据集。

### 决策树

[![](img/5cb171d419ccc2b18a9409fe6c2b8146.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/python_ml_decision_trees.png)

**Figure 10:** The concept of Decision Trees for machine learning classification can easily be explained with this figure. Given a feature vector and “set of questions” the bottom leaf represents the class. As you can see we’ll either “Go to the movies” or “Go to the beach”. There are two leaves for “Go to the movies” (nearly all complex decision trees will have multiple paths to arrive at the same conclusion with some shortcutting others).

决策树背后的基本思想是将分类分解成关于我们的特征向量中每个条目的一组选择。

我们从树根开始，然后向下进行到树叶，在树叶中进行实际的分类。

与许多机器学习算法不同，例如可能表现为“黑盒”学习算法（其中做出决策的路线可能很难解释和理解），决策树可以非常直观——我们实际上可以*可视化*并且*解释*树正在做出的选择，然后遵循适当的路径进行分类。


我们将使用`sklearn`来创建这些模型，并通过观察它们在留出测试集上的表现来进行比较。这将提供一个使用`sklearn`的概览，并帮助你建立关于各种模型相对性能的直觉。我们将使用三个数据集：鸢尾花数据集（包括原始版本和增强版本）；乳腺癌数据集；以及MNIST手写数字数据集的向量形式。

## 鸢尾花数据集实验

我们将从鸢尾花数据集开始，该数据集有四个连续特征（花萼长度、花萼宽度、花瓣长度和花瓣宽度的测量值）和三个类别（代表三种鸢尾花物种）。该数据集有150个样本，每个类别50个。在第2章中，我们对该数据集应用了PCA增强，因此我们将处理两个版本：原始的150个样本和增强后的1200个训练样本。两者都可以使用相同的测试集。

我们将使用`sklearn`来实现第3章中的模型版本：最近质心、k-NN、朴素贝叶斯、决策树、随机森林和SVM。我们将很快看到`sklearn`工具包的强大和优雅之处，因为所有模型的测试代码几乎完全相同；只有实例化的类发生了变化。

## 测试经典模型

我们初始测试的代码在清单4-1中。

```python
iris_experiments.py
import numpy as np
from sklearn.neighbors import NearestCentroid, KNeighborsClassifier
from sklearn.naive_bayes import GaussianNB, MultinomialNB
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.svm import SVC

def run(x_train, y_train, x_test, y_test, clf):
    clf.fit(x_train, y_train)
    print("    predictions  :", clf.predict(x_test))
    print("    actual labels:", y_test)
    print("    score = %0.4f" % clf.score(x_test, y_test))
    print()

def main():
    x = np.load("../data/iris/iris_features.npy")
    y = np.load("../data/iris/iris_labels.npy")
    N = 120
    x_train = x[:N]; x_test = x[N:]
    y_train = y[:N]; y_test = y[N:]
    xa_train=np.load("../data/iris/iris_train_features_augmented.npy")
    ya_train=np.load("../data/iris/iris_train_labels_augmented.npy")
    xa_test =np.load("../data/iris/iris_test_features_augmented.npy")
    ya_test =np.load("../data/iris/iris_test_labels_augmented.npy")

    print("Nearest centroid:")
    run(x_train, y_train, x_test, y_test, NearestCentroid())
    print("k-NN classifier (k=3):")
    run(x_train, y_train, x_test, y_test,
        KNeighborsClassifier(n_neighbors=3))
    print("Naive Bayes classifier (Gaussian):")
    run(x_train, y_train, x_test, y_test, GaussianNB())
    print("Naive Bayes classifier (Multinomial):")
    run(x_train, y_train, x_test, y_test, MultinomialNB())
    print("Decision tree classifier:")
    run(x_train, y_train, x_test, y_test, DecisionTreeClassifier())
    print("Random forest classifier (estimators=5):")
    run(xa_train, ya_train, xa_test, ya_test,
        RandomForestClassifier(n_estimators=5))
    print("SVM (linear, C=1.0):")
    run(xa_train, ya_train, xa_test, ya_test, SVC(kernel="linear", C=1.0))
    print("SVM (RBF, C=1.0, gamma=0.25):")
    run(xa_train, ya_train, xa_test, ya_test,
        SVC(kernel="rbf", C=1.0, gamma=0.25))
    print("SVM (RBF, C=1.0, gamma=0.001, augmented)")
    run(xa_train, ya_train, xa_test, ya_test,
        SVC(kernel="rbf", C=1.0, gamma=0.001))
    print("SVM (RBF, C=1.0, gamma=0.001, original)")
    run(x_train, y_train, x_test, y_test,
        SVC(kernel="rbf", C=1.0, gamma=0.001))
```

清单4-1：使用鸢尾花数据集的经典模型

首先，我们导入必要的类和模块。注意每个类代表一种单一类型的模型（分类器）。对于朴素贝叶斯分类器，我们使用了两个版本：高斯版本`GaussianNB`，因为特征是连续值；以及多项式版本`MultinomialNB`用于离散情况，以说明为不适用于我们正在处理的数据集选择模型的效果。由于`sklearn`为其分类器提供了统一的接口，我们可以通过使用相同的函数来训练和测试任何特定的分类器来简化这个过程。这个函数就是`run`。我们传入训练特征（`x_train`）和标签（`y_train`），以及测试特征和标签（`x_test`, `y_test`）。我们还传入特定的分类器对象（`clf`）。

在`run`函数内部，我们通过使用训练数据样本和标签调用`fit`方法来将模型拟合到数据上。这是训练步骤。模型训练完成后，我们可以通过使用留出的测试数据调用`predict`方法来测试其表现。此方法返回测试数据中每个样本的预测类别标签。我们从原始的150个样本中留出了30个，因此`predict`返回一个包含30个类别标签分配的向量，我们将其打印出来。接下来，我们打印实际的测试标签，以便我们可以直观地将其与预测结果进行比较。最后，我们使用`score`方法，通过使用已知的测试标签（`y_test`）来计算分类器在测试数据（`x_test`）上的整体准确率。

准确率以0到1之间的分数表示。如果每个测试样本都被赋予了错误的标签，准确率将是0。即使是随机猜测也会比这做得更好，因此返回值为0意味着出了问题。由于鸢尾花数据集有三个类别，我们期望一个随机猜测类别的分类器大约有三分之一的时间是正确的，并返回一个接近0.3333的值。我们按如下方式计算实际分数：

$$score = N_c / (N_c + N_w)$$

这里$N_c$是预测类别正确的测试样本数量；即与`y_test`中的类别标签匹配的数量。$N_w$是预测类别与实际类别标签不匹配的测试样本数量。

高斯核在特定训练点周围形成一个“钟形曲线”，较小的值会扩展训练样本的影响范围。通常，我们使用网格搜索来优化$C$，如果使用RBF核，则还包括$\gamma$，以找到性能最佳的模型。

总结一下，支持向量机使用通过核函数映射的训练数据，来优化一个超平面的方向和位置，使得该超平面与训练数据的支持向量之间产生最大间隔。用户需要选择核函数以及相关的参数，如$C$和$\gamma$，以便模型能最好地拟合训练数据。

在深度学习出现之前，SVM在20世纪90年代和21世纪初主导了机器学习领域。这是因为它们训练效率高，不需要大量的计算资源就能取得成功。然而，自从深度学习出现以来，SVM在某种程度上已经失宠，因为强大的计算机使得神经网络能够完成以前在计算资源有限的情况下无法完成的任务。尽管如此，SVM仍有一席之地。一种早期流行的深度学习方法是使用在特定数据集上训练的大型神经网络作为预处理器，然后在另一个数据集上使用SVM，该SVM在神经网络的输出（减去顶层）上进行训练。

## 总结

本章介绍了六种最常见的经典机器学习模型：最近质心、$k$-NN、朴素贝叶斯、决策树、随机森林和SVM。这些模型已经使用了几十年，如果它们所支持的最佳条件存在，它们仍然具有相关性。有时，经典模型仍然是正确的选择。经验丰富的机器学习从业者会知道何时回归经典。

在下一章中，我们将通过`sklearn`使用这些模型中的每一个来进行实验，这将帮助你建立关于模型工作原理以及何时使用它们的直觉。

既然我们已经有了训练和测试每个分类器的方法，现在需要加载数据集，并通过创建不同的分类器对象并将它们传递给`run`函数来运行一系列实验。回到`main`函数内部，我们首先加载原始的鸢尾花数据集，并将其分为训练集和测试集。我们还加载了在第2章中创建的增强版鸢尾花数据集。设计上，两个测试集是相同的，因此无论我们使用哪个训练集，测试集都是一样的。这简化了我们的比较。

然后我们定义并执行最近质心分类器。输出如下：

```
Nearest centroid:
  predictions  :[011202120211112202201101102211]
  actual labels:[011202120211112202201101102211]
  score = 1.0000
```

我们移除了空格以便于直观比较预测和实际的类别标签。如果发生错误，对应的值（0-2）在两行中将不匹配。分数也显示出来了。在这种情况下，它是1.0，这告诉我们分类器在留出的测试集上的预测是完美的。这并不奇怪；鸢尾花数据集是一个简单的数据集。由于鸢尾花数据集在第2章创建时是随机化的，你可能会得到不同的总体分数。然而，除非你的随机化特别不走运，否则你应该会得到一个很高的测试分数。

根据你在第3章学到的知识，如果最近质心分类器在测试数据上是完美的，我们应该预期所有其他更复杂的模型同样会是完美的。这里通常情况确实如此，但正如我们将看到的，对模型类型或模型超参数值的粗心选择，即使是从更复杂的模型中，也会导致性能不佳。

再看一下代码清单4-1，我们通过将`GaussianNB`的一个实例传递给`run`来训练一个高斯朴素贝叶斯分类器。这个分类器也是完美的，返回的分数为1.0。这是在朴素贝叶斯分类器中使用连续值的正确方式。如果我们使用离散情况，即使我们有连续特征，会发生什么？这就是`MultinomialNB`分类器，它假设特征是从一个离散的可能值集合中选择的。对于鸢尾花数据集，我们可以定义这样一个分类器，因为特征值是非负的。然而，由于特征不是离散的，这个模型并不完美，返回如下结果：

```
Naive Bayes classifier (Multinomial):
  predictions  :[011202220211112202202101102221]
  actual labels:[011202120211112202201101102211]
  score = 0.8667
```

这里我们看到分类器在我们的测试样本上只有86.7%的准确率。如果我们需要离散计数来计算概率，为什么这种方法在这种情况下仍然有效？答案在`sklearn`的`MultinomialNB`分类器源代码中很明显。计算每个类别特征频率的方法使用了`np.dot`，因此即使特征值是连续的，输出也将是一个有效的数字，尽管不是整数。尽管如此，还是出现了错误，所以我们应该小心为实际处理的数据选择正确的分类器类型。

我们在代码清单4-1中训练的下一个模型是决策树。这个分类器在这个数据集上是完美的，接下来训练的随机森林也是如此。注意，随机森林使用了五个估计器，这意味着创建并训练了五个随机树；各个输出之间的投票决定了最终的类别标签。还要注意，随机森林是在增强的鸢尾花数据集`xa_train`上训练的，因为未增强的数据集中训练样本数量有限。

然后我们在增强数据集上训练了几个SVM分类器。回想一下，SVM有两个我们控制的参数：间隔常数C和高斯核使用的gamma。

第一个是线性SVM，这意味着我们需要一个间隔常数（C）的值。我们将C定义为1.0，这是`sklearn`的默认值。这个分类器在测试数据上是完美的，接下来使用高斯核的分类器也是如此，我们也将γ设置为0.25。`SVC`类默认gamma为`auto`，这将γ设置为1/n，其中n是特征的数量。对于鸢尾花数据集，n=4，所以γ=0.25。

接下来，我们训练一个具有非常小γ的模型。分类器在测试数据上仍然是完美的。最后，我们训练相同类型的SVM，但使用原始训练数据而不是增强训练数据。这个分类器并不完美：

```
SVM (RBF, C=1.0, gamma=0.001, original)
predictions  :[0222020202222222022022022022220]
actual labels:[011202120211112202201101102211]
score = 0.5667
```

事实上，它相当糟糕。它从未预测类别1，只有56.7%的时间是正确的。这表明数据增强是有价值的，因为它将一个糟糕的分类器变成了一个不错的分类器——至少从我们使用的小测试集来看是这样！

## 实现一个最近质心分类器

如果我们被困在一个荒岛上，无法使用`sklearn`，我们还能为鸢尾花数据集快速构建一个合适的分类器吗？答案是肯定的，如代码清单4-2所示。

```python
iris_centroids.py
import numpy as np

def centroids(x, y):
    c0 = x[np.where(y == 0)].mean(axis=0)
    c1 = x[np.where(y == 1)].mean(axis=0)
    c2 = x[np.where(y == 2)].mean(axis=0)
    return [c0, c1, c2]

def predict(c0, c1, c2, x):
    p = np.zeros(x.shape[0], dtype="uint8")
    for i in range(x.shape[0]):
        d = [((c0-x[i])**2).sum(),
             ((c1-x[i])**2).sum(),
             ((c2-x[i])**2).sum()]
        p[i] = np.argmin(d)
    return p

def main():
    x = np.load("../data/iris/iris_features.npy")
    y = np.load("../data/iris/iris_labels.npy")
    N = 120
    x_train = x[:N]; x_test = x[N:]
    y_train = y[:N]; y_test = y[N:]
    c0, c1, c2 = centroids(x_train, y_train)
    p = predict(c0, c1, c2, x_test)
    nc = len(np.where(p == y_test)[0])
    nw = len(np.where(p != y_test)[0])
    acc = float(nc) / (float(nc)+float(nw))
    print("predicted:", p)
    print("actual   :", y_test)
    print("test accuracy = %0.4f" % acc)
```

代码清单4-2：一个用于鸢尾花数据集的快速简易最近质心分类器

我们像之前一样加载鸢尾花数据并将其分为训练集和测试集。`centroids`函数返回三个类别的质心。我们通过计算每个所需类别训练样本的每个特征的平均值来计算这些质心。训练这个模型只需要这些。如果我们比较返回的质心与前面训练的`NearestCentroid`分类器中的质心（参见`centroids_`成员变量），我们会得到完全相同的值。

使用分类器很简单，如`predict`所示。首先，我们定义预测向量，每个测试样本（x）一个。循环定义了`d`，即从当前测试样本`x[i]`到三个类别质心的欧几里得距离向量。`d`中最小距离的索引就是预测的类别标签（`p[i]`）。

让我们更详细地解析`d`。我们将`d`设置为一个包含三个值的列表，即从质心到当前测试样本的距离。下面的表达式有点密集：

```
((c0-x[i])**2).sum()
```

短语`c0-x[i]`返回一个包含四个数字的向量——四个是因为我们有四个特征。这些是类别0的质心与测试样本特征值之间的差值。这个量被平方，即对四个值中的每一个进行平方。这个平方向量被逐元素求和，以返回距离度量。

严格来说，我们缺少最后一步。`c0`和`x[i]`之间的实际距离是这个值的平方根。由于我们只是寻找到每个质心的最小距离，我们不需要计算平方根。无论我们是否对所有值取平方根，最小值仍然是最小值。运行这段代码产生的输出与我们之前看到的最近质心分类器的输出相同，这是令人鼓舞的。

鸢尾花数据集非常简单，所以即使我们看到对模型类型和超参数的粗心选择会给我们带来麻烦，我们也不应该对模型的出色表现感到惊讶。现在让我们看一个具有更多特征的更大数据集，一个不是作为玩具设计的数据集。

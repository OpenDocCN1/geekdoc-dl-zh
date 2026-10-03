
$$\min_{w,b} \frac{1}{2} w^T w \text{ s.t. } y_k[w^T x_k + b] \geq 1, \quad k = 1, \dots, N$$

还有另一种方式可以将约束也合并起来书写上述方程，它被称为**拉格朗日函数**。以下方程是我们为优化支持向量机而求解的。

$$L(w, b; a) = \frac{1}{2} w^T w - \sum_{k=1}^{N} a_k \{y_k [w^T x_k + b] - 1\}$$

$$a_k \ge 0 \text{ 被称为拉格朗日乘子，其中 } k = 1, ..., N$$

让我们来讨论一下前面的优化问题；这是一个我们试图最小化（权重和偏置）以使某些量最大化的优化问题。这是一个**最小化最大化（MIN(MAX)）**问题，我们试图最小化`W`（转置）和`W`的乘积，同时满足`Y_k [W^T X_k + b] >= 1`。

现在是时候定义**支持向量**了。所有那些值大于0的数据点被称为支持向量。支持向量是那些靠近决策边界并决定分离超平面方向的数据点。

我们前面的方程有两个待求解的变量：权重矩阵`W`和`α`。为了计算它们，我们使用一种称为[**序列最小优化（SMO）[18]**](https://example.com)的技术；该算法基于坐标上升算法（有点类似于梯度下降，但它以逐步方式最小化函数）。SMO所做的就是，它取`α`的配对并优化它们以达到全局最小值。

前面方程的解由拉格朗日函数的鞍点给出：

$$f(x) = \begin{cases} \frac{\partial L}{\partial w} = 0 \text{ 得出 } \rightarrow w = \sum_{k=1}^{N} a_k y_k x_k \\ \frac{\partial L}{\partial b} = 0 \text{ 得出 } \rightarrow \sum_{k=1}^{N} a_k y_k \ge 0 \end{cases}$$

**得到的分类器：**

$$y(x) = \text{sign}[\sum_{k=1}^{N} a_k y_k^T x + b]$$

一旦计算出`α`，我们通过对拉格朗日函数关于权重和偏置求偏导数来求解拉格朗日函数。偏导数表明，权重矩阵`W`是拉格朗日乘子、类别标签和数据点的乘积。第二个微分告诉我们，`拉格朗日乘子 * 类别标签`的线性组合应该始终为`0`。

拉格朗日方程表明，对于高维数据来说这会很糟糕，因为我们必须将每个数据点与整个权重矩阵相乘。而且，对于应用核函数，因为它需要首先应用于每个数据点`X`，这些点将被放入拉格朗日函数中。即使使用5阶多项式也会导致每个数据点产生`5!`个特征，这将导致巨大的时间复杂度。我们将得到所有可能的`X^5 + X^4 + X^5X^4X^3 + \dots`组合，在我们的情况下这将是巨大的。

如果你不理解支持向量机背后的数学，不用担心；这里的目标不是把它变成一本数学书，而是让你感受一下即使是像支持向量机这样简单的东西看起来是什么样的。

### 对偶形式

现在，让我们看看对偶形式下的相同优化。以下是支持向量机对偶形式的方程：

$$\max_{\alpha} Q(\alpha) = -\frac{1}{2} \sum_{k,l=1}^{N} y_k y_l x_k^T x_l \alpha_k \alpha_l + \sum_{k=1}^{N} \alpha_k$$

满足：

$$\sum_{k=1}^{N} \alpha_k y_k = 0 \quad \alpha_k \geq 0, \quad k = 1, \dots, N$$

前面的方程是一个**最大化（MAX）**问题；没有权重甚至间隔的项；那么这两个怎么会解决同一个问题呢？这个优化看起来与原始形式完全不同。现在如何确保两个优化解决的是同一个问题？为此，我们必须满足所谓的**KKT**条件。满足这些条件确保了`MAX(MIN) = MIN(MAX)`；如果不满足KKT，我们有`MAX(MIN) <= MIN(MAX)`。在我们的情况下如何满足KKT条件？我们在此之后获得的约束条件通过求偏导数来满足这个优化问题的KKT条件。

让我们理解前面的拉格朗日方程；它是每个数据点与所有其他数据点的乘积，然后是它们各自的拉格朗日乘子和类别标签。对于前面的方程，我们对权重和偏置求偏导数，首先得到两个条件：`拉格朗日乘子() * 类别标签()`的线性组合为`0`，其次，所有拉格朗日乘子要么为`0`，要么大于`0`。我们可以看到为什么这对大数据集不合适，因为我们必须进行`N*(N-1)`次乘法来解决前面的优化问题。解决这个优化后，我们将得到与原始形式相同的解。

在对偶形式中，我们可以轻松地应用核函数；它被称为核技巧而不是核方法是有原因的，这可以从下面的方程中理解。我们不计算高阶映射；我们计算点积，然后对该特定点进行高阶映射。

核技巧是机器学习中用于将非线性问题转化为线性问题的一种方法。它在支持向量机（SVM）等算法中特别有用，这些算法在高维空间中可能更有效。核技巧的关键思想是隐式地将输入数据映射到高维空间，在那里它变得线性可分，而无需实际执行计算代价高昂的变换。

为了说明核技巧的概念，我们首先需要解释什么是核函数。简单来说，核是一个在高维空间中计算点积的函数，而无需显式地创建映射，无需实际进入那个高维空间。

让我们用一个例子来理解这个概念：

$\varphi(\mathbf{a})' \cdot \varphi(\mathbf{b}) = (a_1^2 \sqrt{2} a_1 a_2 \ a_2^2)(b_1^2 \sqrt{2} b_1 b_2 \ b_2^2) = a_1^2 b_1^2 + 2 a_1 b_1 a_2 b_2 + a_2^2 b_2^2$

我们看到，在前面的方程中，最终形式看起来像简单的`(a+b)^2`。所以，我们可以定义一个二次核，并在不计算诸如`a_1^2, b_1^2, \sqrt{2} a_1 a_2, \sqrt{2} b_1 b_2`等项的情况下得到相同的结果。

$(a_1 b_1 + a_2 b_2)^2 = \left( \left( \begin{pmatrix} a_1 \\ a_2 \end{pmatrix} \right)' \cdot \left( \begin{pmatrix} b_1 \\ b_2 \end{pmatrix} \right) \right)^2 = (\mathbf{a}' \cdot \mathbf{b})$

现在我们可以看到，我们用更少的计算得到了与前面方程相同的结果，这就是核技巧的美妙之处。

**注意：** 支持向量机对偶形式可以使用不同类型的核，如RBF、多项式等。以下是来自Scikit-Learn官方文档的一个示例，展示了使用不同核的支持向量机对偶形式，并给出了不同的决策边界。

```python
import matplotlib.pyplot as plt
from sklearn import svm, datasets
from sklearn.inspection import DecisionBoundaryDisplay

##### import some data to play with
iris = datasets.load_iris()
##### Take the first two features. We could avoid this by using a two-dim dataset
X = iris.data[:, :2]
y = iris.target

##### we create an instance of SVM and fit out data. We do not scale our
##### data since we want to plot the support vectors
C = 1.0 # SVM regularization parameter
models = (
    svm.SVC(kernel="linear", C=C),
    svm.LinearSVC(C=C, max_iter=10000),
    svm.SVC(kernel="rbf", gamma=0.7, C=C),
    svm.SVC(kernel="poly", degree=3, gamma="auto", C=C),
)
models = (clf.fit(X, y) for clf in models)
##### title for the plots
titles = (
    "SVC with linear kernel",
    "LinearSVC (linear kernel)",
    "SVC with RBF kernel",
    "SVC with polynomial (degree 3) kernel",
)
##### Set-up 2x2 grid for plotting.
fig, sub = plt.subplots(2, 2)
plt.subplots_adjust(wspace=0.4, hspace=0.4)
X0, X1 = X[:, 0], X[:, 1]
for clf, title, ax in zip(models, titles, sub.flatten()):
    disp = DecisionBoundaryDisplay.from_estimator(
        clf,
        X,
        response_method="predict",
        cmap=plt.cm.coolwarm,
        alpha=0.8,
        ax=ax,
        xlabel=iris.feature_names[0],
        ylabel=iris.feature_names[1],
    )
    ax.scatter(X0, X1, c=y, cmap=plt.cm.coolwarm, s=20,
               edgecolors="k")
    ax.set_xticks(())
    ax.set_yticks(())
    ax.set_title(title)
plt.show()
```

![](img/a74c502d637ffa0739af34172e89dd9f_185_0.png)

**图 5.18：** *展示不同核函数决策边界的支持向量机*

请注意，还有许多其他优化你应该了解，逻辑回归的优化非常有趣，但我们不会在这里涵盖所有内容。

逻辑回归优化：[https://medium.com/aiguys/beautiful-maths-behind-logistic-regression-optimization-6cefd3ec1c91](https://medium.com/aiguys/beautiful-maths-behind-logistic-regression-optimization-6cefd3ec1c91) [19]

## 结论

本章作为基础支柱，涵盖了构建对人工智能全面理解所需的所有基本数学概念。它首先探索降维技术，其中将考察三种关键算法——PCA、T-SNE和自编码器。接下来，重点转向无监督学习，阐明K-Means、层次聚类和DBSCAN等聚类算法。随后，将广泛讨论半监督学习方法，并简要介绍自监督学习方法。本章进一步深入探讨版本空间理论，全面定义概念学习过程。最后，通过SVM原始形式阐述优化的数学基础，以此结束本章。

总而言之，本章为理解构建完整AI框架所必需的数学原理奠定了基石。它涵盖了降维技术、基于聚类算法的无监督学习、对半监督学习的深入见解、自监督学习的介绍、版本空间理论，以及通过SVM原始形式探索优化数学。通过吸收这些概念，读者将牢固掌握支撑AI的基础数学方面。

数学部分到此为止；现在是时候从零开始构建这些系统了。因此，下一章将涉及神经网络组件的实际实现。

> “问题不在于智能机器能否拥有任何情感，而在于没有情感的机器能否具有智能。”——马文·明斯基

https://github.com/OrangeAVA/Ultimate-Neural-Network-Programming-with-Python

# 第6章

## 从零开始构建深度神经网络

关于神经网络（NN）理论的闲聊到此结束；是时候从理论转向实践，理解从零开始构建一个简单神经网络的真实复杂性了。在本章中，我们将从零开始构建一切，以更好地理解神经网络所有组件的工作原理。从零开始实现神经网络，对于理解和修改最先进的架构将产生深远影响。

## 结构

本章涵盖以下主题：

-   不使用任何库，对神经元和简单神经元层进行编码
-   理解张量、数组、列表、矩阵及其操作
-   使用NumPy编写简单的神经网络
-   添加损失函数并计算准确率

## 编码神经元

在前面的章节中，我们已经定义了神经元；让我们从零开始用Python构建它。

### 单个神经元

让我们从简单开始，理解单个神经元的行为；例如，我们将采用一个具有三个输入的神经元。在神经网络中初始化参数时，我们通常从随机分配的权重和设置为零的偏置开始。这种方法背后的原理将在我们深入学习时变得清晰。网络的输入可能来自实际的训练数据，也可能来自网络中前一层神经元的输出。

这些输入中的每一个都需要一个关联的权重。输入代表馈送到我们模型中的数据，以生成预期的输出，而权重是我们稍后为达到这些结果而调整的变量。权重和偏置是模型中在训练阶段会改变的值（尽管目前我们将偏置保持为1）。权重和偏置的值是“训练”出来的，意味着它们通过迭代过程进行调整，影响模型是否能正确运行。最初，我们将为权重分配任意值。

假设第一个输入（索引为0），值为1，分配的权重为0.2，第二个输入的权重为0.8，第三个输入的权重为-0.5。我们的输入和权重列表现在应该反映这些值。

```python
inputs = [1, 2, 3]
weights = [0.2, 0.8, -0.5]
bias = 1
```

我们的单个神经元将每个输入乘以该输入的权重，然后加上偏置。神经元所做的就是获取输入的一部分，其中这些部分（权重）是可调参数，然后加上另一个可调参数——偏置，最后输出结果。

```python
output = (inputs[0]*weights[0] + inputs[1]*weights[1] + inputs[2]*weights[2] + bias)
print(output)

#Output: 1.3
```

![](img/a74c502d637ffa0739af34172e89dd9f_189_0.png)

**图6.1：单个神经元**

### 神经元层

单个神经元用处不大。现在让我们考虑一层神经元。在一个合适的神经网络中，你会看到多个这样的层；层数很容易超过100。假设我们有一个场景，一层中有三个神经元和四个输入：

```python
inputs = [1, 2, 4, 2.5]
weights1 = [0.1, 0.8, -0.5, 1.1]
weights2 = [0.5, -0.1, 0.6, -0.5]
weights3 = [-0.46, -0.27, 0.17, 0.8]
bias1 = 1
bias2 = 2
bias3 = 0.5
outputs = [
    # 神经元1:
    inputs[0]*weights1[0] +
    inputs[1]*weights1[1] +
    inputs[2]*weights1[2] +
    inputs[3]*weights1[3] + bias1,
    # 神经元2:
    inputs[0]*weights2[0] +
    inputs[1]*weights2[1] +
    inputs[2]*weights2[2] +
    inputs[3]*weights2[3] + bias2,
    # 神经元3:
    inputs[0]*weights3[0] +
    inputs[1]*weights3[1] +
    inputs[2]*weights3[2] +
    inputs[3]*weights3[3] + bias3
]

print(outputs)

#### Output: [3.45, 3.4499999999999997, 2.18]
```

![](img/a74c502d637ffa0739af34172e89dd9f_190_0.png)

**图6.2：** *神经元层*

在前面的代码中，三个神经元由三组权重和偏置定义。每个神经元连接到相同的输入，但每个神经元对输入应用不同的权重和偏置。这种架构是一个**全连接神经网络**，其中当前层的每个神经元都与前一层的每个神经元相连。虽然这是一种常见的神经网络类型，但重要的是要注意，并非所有连接都需要是全连接的。

我们已经展示了包含少量神经元的单层代码。然而，如果我们用当前方法为更多神经元编码多层，将会变得具有挑战性。相反，我们可以使用循环来处理动态大小的输入和层。通过将单独的权重变量转换为列表，我们可以迭代它们，并用循环替换硬编码操作，使代码更灵活。

### 让我们利用for循环的力量：

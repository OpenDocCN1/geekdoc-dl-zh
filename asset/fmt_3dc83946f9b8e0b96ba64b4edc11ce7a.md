

# 使用 Python 教程的机器学习(ML) 101 的梯度下降

> 原文：<https://pub.towardsai.net/gradient-descent-algorithm-for-machine-learning-python-tutorial-ml-9ded189ec556?source=collection_archive---------0----------------------->

![](img/e2a7647ef05fb5b66e38c508ec20a49e.png)

非标准化 sin(x)函数的三维线框图。来源：维基媒体知识共享[ [1](https://commons.wikimedia.org/wiki/File:MATLAB_mesh_sinc3D.svg) ]

## [数据科学](https://towardsai.net/p/category/data-science)，[编辑](https://towardsai.net/p/category/editorial)，[编程](https://towardsai.net/p/category/programming)

## 使用 Python 深入研究机器学习(ML)的梯度下降算法的教程

最后更新，2021 年 1 月 7 日

**作者：**萨妮娅·帕维斯，[罗伯托·伊里翁多](https://mktg.best/vguzs)

**本教程的代码可在**[**Github**](https://github.com/towardsai/tutorials/tree/master/gradient_descent_tutorial)**上获得，其完整实现也可在**[**Google Colab**](https://colab.research.google.com/drive/1bSHQVqbVD7ZqDHfyDy03dSWCdYmrUYmF?usp=sharing)**上获得。**

> *🤖走向 AI 是一个讨论人工智能、数据科学、数据可视化、深度学习、机器学习、NLP、计算机视觉、相关新闻、机器人、自动驾驶汽车、编程、技术等的社区！* [***加入我们***](https://towardsai.net/backers) *🤖*

# 目录

* [什么是梯度下降？](#dbf9)
* [成本函数](#d0c8)
* [渐变](#7fd3)
* [Python 实现](#32ea)
* [学习率](#b7a5)
* [收敛](#183b)
* [凸函数](#1c83)
* [批量梯度下降](#2f3c)
* [随机梯度下降](http://30cb)
* [小批量梯度下降](#340b)
* [结论](#340b)
* [资源](#a6ee)
* [参考文献](#93c5)

> 📚查看我们的[卷积神经网络](https://towardsai.net/p/deep-learning/convolutional-neural-networks-cnns-tutorial-with-python-417c29f0403f)教程。📚

# 什么是梯度下降？

![](img/396deb5630e1e57de393cb4d8c5e085d.png)

图 1：渐变下降图 | 来源：维基媒体知识共享[ [3](https://commons.wikimedia.org/wiki/File:Gradient_descent.gif) ]

**梯度下降**是神经网络[ [7](https://www.researchgate.net/publication/221653420_Large-scale_matrix_factorization_with_distributed_stochastic_gradient_descent) ]、数据科学、优化和机器学习任务中最常用的机器学习算法之一。梯度下降算法及其变体几乎可以在每个机器学习模型中找到。

梯度下降是一种在机器学习模型中调整参数的流行优化方法。它的目标是应用优化来找到最小或最小的误差值。它主要用于更新模型的参数，在这种情况下，参数是指回归中的系数和神经网络中的权重。

**梯度**是一个向量值函数，它描述了一个函数图形的切线斜率，指向该函数最显著的增长率的方向。它是一个导数，表示一个成本函数[ [6](http://sites.science.oregonstate.edu/math/home/programs/undergrad/CalculusQuestStudyGuides/vcalc/grad/grad.html) ]的倾斜度或斜率。

例如：

> 假设约翰在山顶上，他的目标是到达底田，但约翰是盲人，看不到底线。他将如何解决这个问题？

为了解决这个问题，他将采取小步骤，并向更高的倾斜方向移动，通过一次移动一步来反复应用这些步骤，直到他最终到达山脚。

梯度下降的执行方式与示例中提到的方式相同。它的主要目的是到达山的最低点。

![](img/c09a2d60b7e336420c12860eeff66625.png)

图 2：梯度下降可视化。[ [2](https://ithelp.ithome.com.tw/articles/10218912)

为了深入了解梯度下降，必须详细了解以下主题：

* 价值函数
* 成本函数的最小化
* 最小值和最大值
* 凸函数
* 梯度
* 停止条件
* 学习率

# 价值函数

成本函数衡量机器学习算法对分配数据的性能。它量化了预测值和期望值之间的误差，并以单个实数的形式模拟它。从根本上说，它衡量的是由算法造成的预测误差。它显示了给定数据集的预测值和实际值之间的差异。如果成本函数具有较低的值，则模型可以具有更好的预测能力。成本函数的一个优秀值是零— **我们使用梯度下降算法来最小化成本函数**。

这些是机器学习中使用的重要成本函数：

* 均方误差
* 对数损失或交叉熵
* KL-散度

**均方差方程：**

![](img/88e81dc91d348cbb50289336015c4c25.png)

图 3：均方误差方程

其中：

![](img/598bad802de6beca591696903e6df727.png)

图 4：均方误差方程的条件。

均方误差用于机器学习中的回归算法。

Python 代码示例：

```
def sum_of_squares(v):
    val = sum(item ** 2 for item in v)
```

**对数损失或交叉熵方程：**

![](img/b34639410bd4e95a7e1a72a8ac11a5d4.png)

图 5：对数损失或交叉熵的等式。

在分类问题中使用了代价函数 log loss 或交叉熵。

## 成本函数与梯度下降的关系

成本函数是最小化的情况。成本函数可以是训练集的误差平方和。梯度下降法是一种求多元函数最小值的方法[ [8](https://towardsdatascience.com/minimizing-the-cost-function-gradient-descent-a5dd6b5350e1) ]，可以用来最小化代价函数。综上所述，如果**成本函数**是 **K** 变量的函数，那么**梯度**就是代表成本增长最快方向的**长度-K** 向量。

例如：

假设存在回归模型将被应用于二元分类的情况。总是期望以高精度和最小的误差或损失来执行模型。

所以，线性方程→ **y= mx + c** 中，一般都是计算参数值 **m** 和 **c** 。期望最小的误差或损失，这就是所谓的成本函数或损失函数。

寻找损失最小的参数值 **m** 和 **c** 总是具有挑战性。在这种情况下，**梯度下降**算法进入画面。本质上，它有助于模型找到损失最小的点。这就是为什么它与成本函数有密切的关系。

# 梯度

直线的坡度表示直线有多陡[ [17](https://www.mathsisfun.com/gradient.html) ]。

梯度方程：

![](img/dd53954c5e5e79f344c89df6e0452d13.png)

图 6：梯度的方程式。

![](img/495e2174f59483acdcb0b74041aeb9ae.png)

图 7：渐变图。

与梯度相关的几点：

* 向上为正，向下为负
* 从左边开始，穿过右边是积极的。

设 `e1, e2, ..., ed` 2 Rd 是一组特定的单位向量，使得 `ei = (0, 0, ..., 0, 1, 0, ..., 0)` 其中对于 `ei`，1 在第 I 个坐标中。

![](img/01d75f9a322fe47011fc1c273f1d65a1.png)

图 8：梯度的方程式。

梯度下降是机器学习中用于估计模型参数的常用优化算法。根据微积分，这是一个纯偏导数，给出了函数增加最快的输入方向。

![](img/22eabacbfc0d64dc0c3e4e8b824328f1.png)

图 9：使用梯度下降寻找最小值。

基本上，为了最大化一个函数，算法选择一个随机的起点，测量梯度，在梯度的方向上迈出一小步，然后用新的起点重复。类似地，通过在相反的方向上采取小的步骤，功能被最小化。我们基于其初始值来计算成本函数，并且参数估计在各个步骤上被细化，使得成本函数最终暗示最小值。

**梯度下降算法**：

![](img/7b5d03ac666f08dc160f108fe528534a.png)

图 10：梯度下降算法。

![](img/90aeaf108bdd4d96240c5c5f575aaaac.png)

图 11：渐变步骤。

![](img/1b16e47ff544cc40ec7489fb1b0ca5c6.png)

图 12：成本函数最小化过程。[ [9](https://www.mygreatlearning.com/blog/understanding-learning-rate-in-machine-learning/)

梯度下降方程：

![](img/15bb10bc18e3d1390b1c0b0e8c166895.png)

图 13：梯度下降算法的等式。

首先，这个公式告诉我们它需要去的下一个位置，也就是最陡的下降方向。

```
#Pseudocode
train(θ) = (1/2m) Σ( hθ(x(i)) - y^(i))^2Repeat {
 θj = θj – (learning-rate/m) * Σ( hθ(x^(i)) - y^(i))xj^(i)
    For every j = 0 … n 
}
```

在这种情况下：

**xj^(i)** 是 **i^th** 训练示例的第 j 个特征。接下来，我们重复直到它达到收敛：

1. 给定梯度，计算参数随学习率的变化。
2. 用新的参数值重新计算新的梯度。
3. 重复步骤 1。

有三种**常见的梯度下降类型**：

* **批量梯度下降**
* **随机梯度下降**
* **小批量梯度下降**

# 用 Numpy 实现梯度下降的 Python 实现：

导入所有必需的包：

```
import pandas as pdimport numpy as npimport matplotlib.pyplot as plt%matplotlib inline
```

从 CSV 读取数据：

```
column_names = ['Population', 'Profit']df = pd.read_csv('/content/data.txt', header=None, names=column_names)df.head()
```

![](img/93b7df1d4a0fd210f76a036daeb430a0.png)

图 14：数据输出。

获取 X 和 Y 的值：

```
df.insert(0, 'Theta0', 1)cols = df.shape[1]X = df.iloc[:,0:cols-1]Y = df.iloc[:,cols-1:cols]theta = np.matrix(np.array([0]*X.shape[1]))X = np.matrix(X.values)Y = np.matrix(Y.values)
```

绘制数据：

```
df.plot(kind='scatter', x='Population', y='Profit', figsize=(12,8))
```

![](img/9cc501e2cdd40b311afd1404a8fa202c.png)

图 15：数据的绘制。

计算 RSS 的方法：

```
def calculate_RSS(X, y, theta):  
    inner = np.power(((X * theta.T) - y), 2)
    return np.sum(inner) / (2 * len(X))
```

计算梯度下降的方法：

```
def gradientDescent(X, Y, theta, alpha, iters):  
    t = np.matrix(np.zeros(theta.shape))
    parameters = int(theta.ravel().shape[1])
    cost = np.zeros(iters)

    for i in range(iters):
        error = (X * theta.T) - Y    for j in range(parameters):
         term = np.multiply(error, X[:,j])
         t[0,j] = theta[0,j] - ((alpha / len(X)) * np.sum(term))     theta = t
     cost[i] = calculate_RSS(X, Y, theta)     return theta, cost
```

不应用梯度下降计算误差：

```
error = calculate_RSS(X, Y, theta)error
```

![](img/e07fc679bf5b636f22dd4c89e06f191b.png)

图 16：没有应用梯度下降的错误。

通过应用梯度下降计算误差：

```
g, cost = gradientDescent(X, Y, theta, 0.01, 1000)g
```

![](img/9b58d45581ac8de216792e46949affb8.png)

图 17：误差矩阵。

应用梯度下降后计算误差：

```
error = calculate_RSS(X, Y, g)error
```

![](img/ac1f12ba7e489946cabd5e8dc8f2b713.png)

图 18：应用梯度下降后的错误。

数据绘图：

```
x = np.linspace(df.Population.min(), df.Population.max(), 100)f = g[0, 0] + (g[0, 1] * x)fig, ax = plt.subplots(figsize=(12,8))ax.plot(x, f, 'r', label='Prediction')ax.scatter(df.Population, df.Profit, label='Traning Data')ax.legend(loc=2)ax.set_xlabel('Population')ax.set_ylabel('Profit')ax.set_title('Predicted Profit vs. Population Size')
```

![](img/b2ca18848d992495bb2a0b7dd0f45f0c.png)

图 19：数据的绘制。

# 学习率

学习速率是一个超参数，用于控制算法更新参数估计值或学习参数值[ [9](https://www.mygreatlearning.com/blog/understanding-learning-rate-in-machine-learning/) ]的速率。它主要是优化算法中的一个调整参数，并在向最小损失函数移动时确定每次迭代的步长。它用于缩放梯度下降过程中参数更新的幅度。它将梯度乘以一个数字（学习率或步长）来确定下一个点。

示例：

有一个**大小**为 **4.2** 和**学习速率**为 **0.01** 的梯度，然后**梯度下降算法**将选取下一个点，距离上一个点 **0.042** 。

理解**局部最大值**和**局部最小值概念**对于详细理解学习率概念至关重要。

# 局部极大

一个函数 **f(x)** 在 **x = a** 处有一个局部最大值，如果 **f(a)** 的值比 **f(x)** 在 **x=a** 的一个小邻域内的所有值都重要。因此，在下面所示的数学等式中：

> ***f(a)>f(a-h)*** 和 ***f(a)>f(a+h)***。其中，***h>0***，则***称为局部最大值的点。***

从根本上说，局部最大值是景观中大于其每个相邻状态的峰值位置。

![](img/4ecb266329c4ce639fdaa9bdf7954a32.png)

图 20：局部最大值。

# 局部极小

如果在 **x = a** 处的函数值小于在 **x = a** 的相邻点处的函数值，则函数 **f(x)** 在 **x = a** 处具有局部最小值。因此，在下面所示的数学等式中：

> ***f(a)<f(a-h)*** 和 ***f (a) < f (a + h)***。其中 ***h>0***，则 a 称为局部最小值的点。

![](img/e8932a41c71e773e0a4edac1e19f6ace.png)

图 21：局部最大值和局部最小值 | 来源：维基百科[ [4](https://en.wikipedia.org/wiki/Maxima_and_minima#/media/File:Extrema_example_original.svg) ]，许可证 [GFDPL 1.2](http://www.gnu.org/licenses/old-licenses/fdl-1.2.html)

# 学习速度的重要性


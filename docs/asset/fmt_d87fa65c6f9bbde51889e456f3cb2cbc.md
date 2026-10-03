
继续代码，我们将所有`x`值保存在单维 NumPy 数组`x`中，所有结果保存在单维数组`y`中。为了执行相同的操作，我们将取`x[0]`和`y[0]`作为第一个点，然后取`x[1]`和`y[1]`作为第二个点。现在我们可以计算它们之间的斜率：

```
print((y[1]-y[0]) / (x[1]-x[0]))
```

```
>>>
2.0
```

这条直线的斜率为 2 并不奇怪。我们可以说`x`对`y`的影响程度的度量是 2。我们可以用同样的方法计算任何线性函数的斜率，包括那些不那么明显的线性函数。

那么像`f(x)=2x^2`这样的非线性函数呢？

```
def f(x):
    return 2*x**2
```

这个函数创建的图像不是一条直线：

![](img/885d87e9cbb51164026920c589da7cf5_138_0.png)

**图 7.02：** 抛物线函数`y=2x²`的近似图像

我们能否测量这条曲线的斜率？取决于我们选择哪两个点，测量到的斜率会有所不同：

```python
y = f(x)  # Calculate function outputs for new function

print(x)
print(y)
```

```
>>>
[0 1 2 3 4]
[ 0  2  8 18 32]
```

现在来看第一对点：

```python
print((y[1]-y[0]) / (x[1]-x[0]))
```

```
>>>
2
```

再看另一对：

```python
print((y[3]-y[2]) / (x[3]-x[2]))
```

```
>>>
10
```

![](img/885d87e9cbb51164026920c589da7cf5_139_0.png)

**图 7.03：** 抛物线函数示例切线的近似

![](img/885d87e9cbb51164026920c589da7cf5_140_0.png)

**动画 7.03：** [https://nnfs.io/bro](https://nnfs.io/bro)

我们如何衡量在这个非线性函数中`x`对`y`的影响呢？微积分提出，我们测量函数在`x`（某个特定输入值）处的**切线**斜率，这给出了**瞬时斜率**（该点的斜率），也就是**导数**。**切线**是通过在曲线上绘制两个“无限接近”的点之间的直线而创建的，但这条曲线在求导点必须是可微的。这意味着它必须是连续且光滑的（我们无法计算一个可以描述为“尖角”的点的斜率，因为它包含无限多的斜率）。然后，由于这是一条曲线，没有单一的斜率。斜率取决于我们测量它的位置。举一个直接的例子，我们可以通过使用这个点和另一个同样在`x`处但加上一个非常小的增量（例如`0.0001`）的点来近似函数在`x`处的导数。这个数字是一个常见的选择，因为它不会引入太大的误差（在估计导数时），也不会导致整个表达式在数值上不稳定（`Δx`可能会由于浮点数精度而舍入为 0）。这让我们可以像之前一样执行相同的斜率计算，但使用两个非常接近的点，从而得到`x`处斜率的良好近似：

```python
p2_delta = 0.0001

x1 = 1
x2 = x1 + p2_delta  # add delta

y1 = f(x1)  # result at the derivation point
y2 = f(x2)  # result at the other, close point

approximate_derivative = (y2-y1)/(x2-x1)
print(approximate_derivative)
```

```
>>>
4.0001999999987845
```

正如我们即将了解到的，`2x²`在`x=1`处的导数应该恰好是 4。我们看到的差异（~4.0002）来自于计算切线所使用的方法。我们选择了一个足够小的增量来尽可能准确地近似导数，但又足够大以避免舍入误差。详细来说，一个无限小的增量值将近似出准确的导数；然而，增量值需要在数值上稳定，这意味着我们的增量不能超过 Python 浮点精度的限制（不能太小，因为它可能会被舍入为 0，而我们知道，除以 0 是“非法的”）。因此，我们的解决方案受限于在估计导数和保持数值稳定性之间，从而引入了这个微小但可见的误差。

## 数值导数

这种计算导数的方法称为**数值微分**——使用两个*无限*接近的点来计算切线的斜率，或者像代码解决方案中那样——计算由两个“足够接近”的点构成的切线的斜率。我们可以通过以下内容直观地理解为什么我们在两个接近的点上执行此操作：

![](img/885d87e9cbb51164026920c589da7cf5_141_0.png)

**图 7.04：** 为什么我们想使用两个足够接近的点——大增量导致不准确。

![](img/885d87e9cbb51164026920c589da7cf5_142_0.png)

**图 7.05：** 为什么我们想使用两个足够接近的点——非常小的增量带来准确性。

![](img/885d87e9cbb51164026920c589da7cf5_142_1.png)

**动画 7.04-7.05：** [https://nnfs.io/cat](https://nnfs.io/cat)

我们可以看到，这两个点彼此越接近，切线看起来就越正确。

继续讨论**数值微分**，让我们可视化切线以及它们如何根据我们计算的位置而变化。首先，我们将使用 Numpy 的`arange()`使这个函数的图形更精细，允许我们以更小的步长进行绘图。`np.arange()`函数接受`start`、`stop`和`step`参数，允许我们取步长的分数，例如每次`0.001`：

```python
import matplotlib.pyplot as plt
import numpy as np

def f(x):
    return 2*x**2

### np.arange(start, stop, step) to give us smoother line
x = np.arange(0, 5, 0.001)
y = f(x)
```

```python
plt.plot(x, y)
plt.show()
```

![](img/885d87e9cbb51164026920c589da7cf5_143_0.png)

为了绘制这些切线，我们将推导出某点处切线的函数，并在该点处绘制切线。直线的函数是`y = mx+b`。其中`m`是斜率或我们已经计算出的`approximate_derivative`。而`x`是输入，这留下了`b`，即 y 轴截距，供我们计算。斜率保持不变，但目前，你可以使用 y 轴截距来“移动”直线向上或向下。我们已经知道`x`和`m`，但`b`仍然未知。为了图示的目的，我们假设`m=1`，看看它到底意味着什么：

![](img/885d87e9cbb51164026920c589da7cf5_143_1.png)

![](img/885d87e9cbb51164026920c589da7cf5_144_0.png)

**动画 7.07：** [https://nnfs.io/but](https://nnfs.io/but)

要计算`b`，公式是`b = y - mx`：

`y = mx + b`

`y - mx = b`

`b = y - mx`

到目前为止，我们使用了两个点——我们想要计算导数的点和它“足够接近”的点来计算导数的近似值。现在，根据上面`b`的方程、导数的近似值以及同一个“足够接近”的点（具体来说是它的`x`和`y`坐标），我们可以将它们代入方程，得到求导点处切线的 y 轴截距。使用代码：

```python
b = y2 - approximate_derivative*x2
```

将所有内容整合在一起：

```python
import matplotlib.pyplot as plt
import numpy as np

def f(x):
    return 2*x**2

### np.arange(start, stop, step) to give us smoother line
x = np.arange(0, 5, 0.001)
y = f(x)

plt.plot(x, y)
```

```python
### The point and the "close enough" point
p2_delta = 0.0001
x1 = 2
x2 = x1+p2_delta

y1 = f(x1)
y2 = f(x2)

print((x1, y1), (x2, y2))

### Derivative approximation and y-intercept for the tangent line
approximate_derivative = (y2-y1)/(x2-x1)
b = y2 - approximate_derivative*x2

### We put the tangent line calculation into a function so we can call
### it multiple times for different values of x
### approximate_derivative and b are constant for given function
### thus calculated once above this function
def tangent_line(x):
    return approximate_derivative*x + b

### plotting the tangent line
### +/- 0.9 to draw the tangent line on our graph
### then we calculate the y for given x using the tangent line function
### Matplotlib will draw a line for us through these points
to_plot = [x1-0.9, x1, x1+0.9]
plt.plot(to_plot, [tangent_line(i) for i in to_plot])

print('Approximate derivative for f(x)',
      f'where x = {x1} is {approximate_derivative}')

plt.show()
```

```
>>>
(2, 8) (2.0001, 8.000800020000002)
Approximate derivative for f(x) where x = 2 is 8.000199999998785
```

![](img/885d87e9cbb51164026920c589da7cf5_146_0.png)

**图 7.08：** 函数`f(x)`在`x=2`处的近似导数图

橙色线是函数`f(x) = 2x^2`在`x=2`处的近似切线。我们为什么关心这个？你很快就会发现，我们只关心这条切线的*斜率*，但可视化和理解**切线**都非常重要。我们关心切线的斜率，因为它告诉我们`x`在特定点对该函数的*影响*，这被称为**瞬时变化率**。我们将使用这个概念来确定在给定样本的情况下，特定权重或偏置对整体损失函数的影响。目前，对于不同的`x`值，我们可以观察对函数产生的影响。我们可以继续之前的代码，查看不同输入（`x`）的切线——我们将一部分代码放在一个循环中，遍历示例`x`值，并绘制多条切线：

```python
import matplotlib.pyplot as plt
import numpy as np

def f(x):
    return 2*x**2

### np.arange(start, stop, step) to give us a smoother curve
x = np.array(np.arange(0,5,0.001))
y = f(x)

plt.plot(x, y)

colors = ['k','g','r','b','c']

def approximate_tangent_line(x, approximate_derivative):
    return (approximate_derivative*x) + b
```

```python
for i in range(5):

    p2_delta = 0.0001

    x1 = i

    x2 = x1+p2_delta

    y1 = f(x1)

    y2 = f(x2)

    print((x1, y1), (x2, y2))

    approximate_derivative = (y2-y1)/(x2-x1)

    b = y2-(approximate_derivative*x2)

    to_plot = [x1-0.9, x1, x1+0.9]

    plt.scatter(x1, y1, c=colors[i])

    plt.plot([point for point in to_plot],

             [approximate_tangent_line(point, approximate_derivative)

              for point in to_plot],

             c=colors[i])

    print('Approximate derivative for f(x)',

          f'where x = {x1} is {approximate_derivative}')

plt.show()
```

```
>>>
(0, 0) (0.0001, 2e-08)
Approximate derivative for f(x) where x = 0 is 0.00019999999999999998
(1, 2) (1.0001, 2.00040002)
Approximate derivative for f(x) where x = 1 is 4.0001999999987845
(2, 8) (2.0001, 8.000800020000002)
Approximate derivative for f(x) where x = 2 is 8.000199999998785
(3, 18) (3.0001, 18.001200020000002)
Approximate derivative for f(x) where x = 3 is 12.000199999998785
(4, 32) (4.0001, 32.00160002)
Approximate derivative for f(x) where x = 4 is 16.000200000016548
```

![](img/885d87e9cbb51164026920c589da7cf5_148_0.png)

对于这个简单的函数`f(x) = 2x^2`，我们通过这种方式近似导数（即切线的斜率）并没有付出很高的代价，并且得到了一个足够接近我们需求的值。

问题在于，我们神经网络中*实际*使用的函数并没有这么简单。损失函数包含了所有的层、权重和偏置——它是一个在多维空间中运行的、绝对庞大的函数！使用**数值微分**计算导数需要为单次参数更新执行多次前向传播（我们将在第10章讨论参数更新）。我们需要执行一次前向传播作为参考，然后将单个参数更新一个增量值，再次通过模型执行前向传播以查看损失值的变化。接下来，我们需要计算**导数**，并恢复我们为这次计算所做的参数更改。我们必须对每个权重和偏置以及每个样本重复此过程，这将非常耗时。我们也可以将这种方法视为暴力计算导数。重申一下，由于我们快速介绍了许多术语，**导数**是接受单个参数作为输入的函数的**切线**的**斜率**。我们将利用这种能力来计算损失函数在每个权重和偏置点处的斜率——这引出了多元函数，即接受多个参数的函数，这是下一章的主题——偏导数。

## 解析导数

现在我们对导数*是什么*、如何计算数值（也称为通用）导数以及为什么它不是我们的好方法有了更好的理解，我们可以继续讨论**解析导数**，这是我们将在代码中实现的导数的实际解决方案。

在数学中，有两种通用的问题解决方法：**数值**方法和**解析**方法。数值解法涉及通过计算得出一个数字来找到解决方案，就像上面使用`approximate_derivative`的方法。数值解也是一种近似。另一方面，解析方法提供了精确且在计算上快得多的解决方案。然而，正如我们将很快了解到的，识别给定函数导数的解析解的复杂性各不相同，而数值方法永远不会变得更复杂——它总是用两个输入调用两次方法来计算某点的近似导数。一些解析解相当明显，一些可以用简单的规则计算，一些复杂的函数可以分解成更简单的部分，并使用所谓的**链式法则**进行计算。我们可以利用已经证明的某些函数的导数解，而其他函数——比如我们的损失函数——可以通过上述方法的组合来解决。

要使用解析方法计算函数的导数，我们可以将它们分解成简单的、基本的函数，找到这些函数的导数，然后应用**链式法则**（我们很快会解释）来获得完整的导数。为了开始建立直觉，让我们从简单的函数及其各自的导数开始。

一个简单常数函数的导数：

`f(x) = 1` → `d/dx f(x) = d/dx 1 = 0`

`f(x) = 1`

`f'(x) = d/dx 1`

`f'(x) = 0`

**图 7.10：** 常数函数的导数——计算步骤。

![](img/885d87e9cbb51164026920c589da7cf5_150_0.png)

**动画 7.10：** [https://nnfs.io/cow](https://nnfs.io/cow)

在计算函数的导数时，请记住导数可以解释为斜率。在这个例子中，该函数的结果是一条水平线，因为对于任何`x`，输出值都是 1：

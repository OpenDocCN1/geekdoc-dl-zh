
以下代码块计算了美国CPI同比值的自相关性：

```python
# 创建数据框并下载CPI数据
cpi = pdr.DataReader('CPIAUCSL', 'fred', start_date, end_date)
# 将美国CPI转换为同比指标
cpi = cpi.pct_change(periods = 12, axis = 0) * 100
cpi = cpi.dropna()
# 将数据框转换为序列结构
cpi = cpi.iloc[:,0]
# 计算滞后为1的自相关性
print('Correlation with a lag of 1 = ', round(cpi.autocorr(lag = 1), 2))
# 计算滞后为6的自相关性
print('Correlation with a lag of 6 = ', round(cpi.autocorr(lag = 6), 2))
# 计算滞后为12的自相关性
print('Correlation with a lag of 12 = ', round(cpi.autocorr(lag = 12), 2))
```

## 平稳性的概念

滞后12期意味着每个数据值都会与12个周期前的数据进行比较，然后计算相关性度量。代码的输出如下：

```
Correlation with a lag of 1 = 0.97
Correlation with a lag of 6 = 0.65
Correlation with a lag of 12 = 0.17
```

现在，在进入下一节之前，让我们回到信息论，讨论一个能够捕捉非线性关系的有趣相关系数。

*最大信息系数* (MIC) 是一种非参数度量，用于衡量两个变量之间的关联性，旨在处理大规模和复杂数据。它通常被视为比传统相关性度量（如皮尔逊相关系数和斯皮尔曼秩相关系数）更稳健的替代方法。该方法由David N. Reshef等人²提出，使用了你在第2章中见过的信息论概念。

MIC通过计算列联表中对变量间关系提供最大信息量的单元格数量，来衡量两个变量之间关联的强度。MIC值范围从0到1，值越高表示关联性越强。它可以处理高维数据，并能识别变量之间的非线性关系。

然而，它是无方向性的，这意味着接近1的值仅表明两个变量之间存在强相关性；它们并不说明这种相关性是正相关还是负相关。换言之，在将每个变量的范围划分为一组区间后，计算每个区间内两个变量之间的互信息。然后，使用所有区间中的最大互信息值来估计两个变量之间关联的强度。

让我们来看一个实际的例子，展示MIC在检测非线性关系方面的强大能力。以下示例模拟了两个波形序列（正弦和余弦）。直观上看图3-17，两者之间似乎存在滞后-超前关系。

> 2 David N. Reshef et al., "Detecting Novel Associations in Large Data Sets," *Science* 334, no. 6062 (December 2011): 1518-24.

![](img/a1e5c5d79eba2ed48be421425cf1555d_84_0.png)

图3-17. 展示非线性关系形式的两个波形序列

以下Python代码片段创建了这两个时间序列并绘制了图3-17：

```python
# Importing the required libraries
import numpy as np
import matplotlib.pyplot as plt
# Setting the range of the data
data_range = np.arange(0, 30, 0.1)
# Creating the sine and the cosine waves
sine = np.sin(data_range)
cosine = np.cos(data_range)
# Plotting
plt.plot(sine, color = 'black', label = 'Sine Function')
plt.plot(cosine, color = 'grey', linestyle = 'dashed',
         label = 'Cosine Function')
plt.grid()
plt.legend()
```

现在的任务是计算三种相关性度量并分析其结果。为简化起见，本节将省略代码，代码将在第6章中提供，因为首先需要理解一些Python知识。结果如下：

相关性 | 皮尔逊: 0.035

相关性 | 斯皮尔曼: 0.027

相关性 | MIC: 0.602

让我们解读结果：

- *皮尔逊相关系数*：注意这里完全没有显示出任何类型的相关性，因为它忽略了非线性关联。

- *斯皮尔曼秩相关系数*：这里情况相同，相关性极其微弱。

- *MIC*：该度量返回了0.60的强相关性，这更接近实际情况。似乎MIC表明两个波形之间存在强相关性，尽管是非线性的。

如果使用得当，MIC在经济分析、金融分析甚至寻找交易信号方面都很有用。非线性关系在此类复杂领域中比比皆是，能够检测到它们可能提供相当大的优势。

![](img/a1e5c5d79eba2ed48be421425cf1555d_85_0.png)

本节的关键要点如下：

- 相关性是用于计算变量之间线性关系程度的度量。它是一个介于-1.0和1.0之间的数值，-1.0表示变量之间存在强负相关关系，1.0表示存在强正相关关系。

- 主要有两种类型的相关性：斯皮尔曼秩相关和皮尔逊相关。两者各有优势和局限性。

- 自相关是变量与其自身滞后值之间的相关性。例如，如果沃尔玛股票收益率的自相关为正，则表明存在趋势形态。

- 当使用正确的工具时，相关性度量也可以指代非线性关系，例如MIC。

## 平稳性的概念

平稳性是统计分析和机器学习中的一个关键概念。*平稳性*是指时间序列的统计特征（均值、方差等）随时间保持不变。换句话说，在绘制随时间变化的数据图时，检测不到明显的趋势。

不同的学习模型依赖于数据平稳性，因为这是统计建模的基础之一，主要是为了简化问题。在金融领域，价格时间序列不是平稳的，因为它们表现出趋势且方差（波动率）在变化。请看[图3-18](figure)，看看你能否检测到趋势。你会说这个时间序列是平稳的吗？

![](img/a1e5c5d79eba2ed48be421425cf1555d_86_0.png)

图3-18. 随时间变化均值的模拟数据

答案自然是否定的，因为明显的上升趋势正在进行中。这种状态对于统计分析和机器学习来说是不理想的。幸运的是，你可以对时间序列应用一些变换使其平稳。但首先，让我们看看如何用数学方法检查平稳性，因为视觉方法并不能证明什么。处理数据平稳性问题的正确方法是遵循以下步骤：

1. 使用本节将介绍的不同统计检验来检查平稳性。

2. 如果检验显示数据平稳，则可以准备将数据用于算法。如果检验显示数据不平稳，则必须进行步骤3。

3. 用每个值减去其前一个值（对值进行差分）。

4. 使用相同的检验对新的变换数据重新检查平稳性。

5. 如果检验显示数据平稳，则说明你已成功变换数据。否则，重复变换并再次检查，直到获得平稳数据。

![](img/a1e5c5d79eba2ed48be421425cf1555d_86_1.png)

上升或下降的时间序列在整个时间过程中均值和方差会发生变化，因此很可能是非平稳的。也有例外情况，你稍后会了解原因。

请记住，平稳性的目标是在整个时间过程中保持稳定且恒定的均值和方差。因此，当你看图3-19时，你能推断出什么？

![](img/a1e5c5d79eba2ed48be421425cf1555d_87_0.png)

图3-19. 在整个时间过程中均值在零附近波动的模拟数据

从视觉上看，数据似乎没有趋势，而且看起来在稳定均值附近波动，并伴有稳定的方差。第一印象是数据是平稳的。当然，这必须通过统计检验来证明。

第一个也是最基本的检验是*增广迪基-富勒* (ADF) 检验。它使用假设检验来检验平稳性。

ADF检验在数据中寻找单位根。*单位根*是非平稳数据的一种属性，在时间序列分析的背景下，它指的是随机过程的一个特征，即该序列的根等于1。简单来说，这意味着它的统计属性（如均值和方差）会随时间变化。以下是你需要了解的：

- 零假设假设存在单位根。这意味着，如果你试图证明数据是平稳的，你希望拒绝零假设（如第25页“抽样与假设检验”中所述）。

- 因此，备择假设是单位根不存在且数据平稳。

- 从检验中获得的p值必须小于所选的显著性水平（在大多数情况下为5%）。

让我们测试一下美国CPI同比数据的平稳性。以下代码片段使用ADF检验来检查平稳性：

```python
# Importing the required library
from statsmodels.tsa.stattools import adfuller
# Applying the ADF test on the CPI data
print('p-value: %f' % adfuller(cpi)[1])
```

代码的输出如下：

p-value: 0.0152

假设显著性水平为5%，似乎可以接受同比数据是平稳的（但是，如果你想更严格，使用1%的显著性水平，那么p值表明数据是非平稳的）。无论如何，即使看图表也会让你感到困惑。请记住，在图3-11中，美国CPI的年度变化看起来是稳定的，但并不像平稳数据。这就是为什么需要使用数值和统计检验。

现在，让我们将代码应用于美国CPI的原始数据，而不是使用同比变化。以下是代码：

```python
# Creating a dataframe and downloading the CPI data
cpi = pdr.DataReader('CPIAUCSL', 'fred', start_date, end_date)
# Applying the ADF test on the CPI data
print('p-value: %f' % adfuller(cpi)[1])
```

代码的输出如下：

p-value: 0.999

显然，p值大于所有显著性水平，这意味着时间序列是非平稳的。让我们总结一下这些结果：

- 对于美国CPI数据的同比变化，使用5%的显著性水平似乎可以拒绝原假设。数据集被假定为平稳的。

- 对于美国CPI数据的原始值，使用5%的显著性水平似乎无法拒绝原假设。数据集被假定为非平稳的。

当你绘制美国CPI数据的原始值时，这一点变得显而易见，如图3-20所示。

![ ](img/a1e5c5d79eba2ed48be421425cf1555d_89_0.png)

*图3-20. 美国CPI数据的绝对值，显示出明显的趋势性*

你必须了解的另一个检验是*Kwiatkowski-Phillips-Schmidt-Shin*（KPSS）检验，这也是一种统计检验，旨在确定时间序列是平稳的还是非平稳的。然而，KPSS检验可以检测趋势时间序列的平稳性，这使其成为一个强大的工具。

趋势时间序列实际上在具有稳定均值的条件下可以是平稳的。

![ ](img/a1e5c5d79eba2ed48be421425cf1555d_89_1.png)

ADF检验的原假设主张非平稳性，备择假设主张平稳性。KPSS检验的原假设主张平稳性，备择假设主张非平稳性。

在分析通胀数据之前，让我们看看趋势时间序列如何能够是平稳的。请记住，平稳性是指均值和标准差稳定，因此如果你有一个统计特性稳定的、逐渐上升或下降的时间序列，它可能是平稳的。下一个代码片段模拟一个正弦波，然后添加一点趋势：

```python
# Importing the required libraries
import numpy as np
import matplotlib.pyplot as plt
# Creating the first time series using sine waves
length = np.pi * 2 * 5
sinewave = np.sin(np.arange(0, length, length / 1000))
# Creating the second time series using trending sine waves
sinewave_ascending = np.sin(np.arange(0, length, length / 1000))
```

```python
# Defining the trend variable
a = 0.01
# Looping to add a trend factor
for i in range(len(sinewave_ascending)):
    sinewave_ascending[i] = a + sinewave_ascending[i]
    a = 0.01 + a
```

绘制这两个序列，如图3-21所示，显示趋势正弦波看起来是稳定的。但让我们通过统计检验来证明这一点。

![ ](img/a1e5c5d79eba2ed48be421425cf1555d_90_0.png)

图3-21是使用以下代码生成的（确保你已经使用之前的代码块定义了序列）：

```python
# Plotting the series
plt.plot(sinewave, label = 'Sine Wave', color = 'black')
plt.plot(sinewave_ascending, label = 'Ascending Sine Wave',
        color = 'grey')
plt.grid()
plt.legend()
plt.show()
```

让我们尝试对这两个序列进行ADF检验，看看结果如何：

```python
# ADF testing | Normal sine wave
print('p-value: %f' % adfuller(sinewave)[1])
# ADF testing | Ascending sine wave
print('p-value: %f' % adfuller(sinewave_ascending)[1])
```

输出如下：

```python
p-value: 0.000000 # For the sine wave
p-value: 0.989341 # For the ascending sine wave
```

显然，ADF检验与趋势市场不能平稳的观点一致。但KPSS检验呢？以下代码使用KPSS检验对相同的数据进行平稳性检验：

```python
# Importing the KPSS library
from statsmodels.tsa.stattools import kpss
# KPSS testing | Normal sine wave
print('p-value: %f' % kpss(sinewave)[1])
# KPSS testing | Ascending sine wave
print('p-value: %f' % kpss(sinewave_ascending)[1])
# KPSS testing while taking into account the trend | Ascending sine wave
print('p-value: %f' % kpss(sinewave_ascending, regression = 'ct')[1])
```

> 'ct'参数用于检查数据集是否在趋势周围是平稳的。默认情况下，该参数是'c'，用于检查数据是否在常数周围平稳。

输出如下：

```python
p-value: 0.10 # For the sine wave
p-value: 0.01 # For the ascending sine wave without trend consideration
p-value: 0.10 # For the ascending sine wave with trend consideration
```

请记住，KPSS检验的原假设是数据是平稳的；因此，如果p值大于显著性水平，则认为数据是平稳的，因为无法拒绝原假设。

当考虑趋势时，KPSS统计量表明上升的正弦波是一个平稳时间序列。这是你如何在趋势时间序列中找到平稳数据的一个基本例子。

让我们测试一下美国CPI同比数据的平稳性。以下代码片段使用KPSS检验来检查平稳性：

```python
# Applying the KPSS (no trend consideration) test on the CPI data
print('p-value: %f' % kpss(cpi)[1])
# Applying the KPSS (with trend consideration) test on the CPI data
print('p-value: %f' % kpss(cpi, regression = 'ct')[1])
```

代码的输出如下：

```python
p-value: 0.010000 # without trend consideration
p-value: 0.010000 # with trend consideration
```

似乎KPSS检验的结果与ADF检验的结果相矛盾。这种情况有时会发生，差分可能会解决这个问题（请记住，同比数据已经是CPI绝对值的一阶差分时间序列，但某些时间序列可能需要多次差分才能变得平稳，这也取决于差分周期）。在这种情况下，最安全的解决方案是再次转换数据。

在结束本节关于平稳性的讨论之前，让我们讨论一个你将在第9章中看到的复杂话题。转换数据可能会导致不寻常的记忆损失问题。Marcos López de Prado在其著作《金融机器学习的进展》（Wiley）中提出了一种称为*分数差分*的技术，旨在使数据平稳同时保留一些记忆。

当一个非平稳时间序列通过差分变为平稳时，就会发生记忆丢失，这是对值之间的自相关性大大降低的另一种说法，从而移除了趋势成分和资产的DNA。差分的阶数和原始序列中自相关结构的持久性决定了发生多少记忆丢失。

![ ](img/a1e5c5d79eba2ed48be421425cf1555d_92_0.png)

本节的关键要点如下：

- 平稳性是指均值和方差随时间保持稳定的概念。这是一个理想的特征，因为大多数机器学习模型都依赖于它。

- 金融价格时间序列很可能是非平稳的，需要一阶差分才能变得平稳并准备好进行统计建模。有些甚至可能需要二阶变换才能变得平稳。

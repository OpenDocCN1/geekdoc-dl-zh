
# 相关性分析

## 皮尔逊相关系数

下表展示了美国CPI（`CPIAUCSL`）与英国CPI（`GBRCPIALLMINMEI`）之间的皮尔逊相关系数：

| | CPIAUCSL | GBRCPIALLMINMEI |
|---|---|---|
| CPIAUCSL | 1.000000 | 0.732164 |
| GBRCPIALLMINMEI | 0.732164 | 1.000000 |

两者之间的相关性高达0.73。这符合预期。皮尔逊相关性通常用于具有比例变化且呈正态分布的变量。

## 斯皮尔曼等级相关

*斯皮尔曼等级相关*是一种非参数等级相关，用于衡量变量之间关系的强度。它适用于不遵循正态分布的变量。

> 请记住，金融收益率并非正态分布，但为了简化处理，有时会这样假设。

与皮尔逊相关不同，斯皮尔曼等级相关考虑的是值的顺序，而非实际值。要计算斯皮尔曼等级相关，请遵循以下步骤：

1. 对每个变量的值进行排序。具体做法是，用1代替最小的变量值，用数据集的长度代替最大的数值。
2. 计算等级差。在数学上，等级差用即将出现的数学公式中的字母`d`表示。然后，计算它们的平方差。
3. 将你在步骤2中计算出的平方差求和。
4. 使用以下公式计算斯皮尔曼等级相关：

$$\rho = 1 - \frac{6\sum_{i=1}^{n} d_i^2}{n^3 - n}$$

与皮尔逊相关一样，斯皮尔曼等级相关的取值范围也是从-1.00到1.00，解释方式相同。强正相关通常高于0.70，而强负相关通常低于-0.70。

以下代码块计算了这两个时间序列的斯皮尔曼等级相关系数：

```python
# Calculating Spearman's rank correlation
combined_cpi_data.corr(method = 'spearman')
```

输出结果如下：

| | CPIAUCSL | GBRCPIALLMINMEI |
|---|---|---|
| CPIAUCSL | 1.000000 | 0.472526 |
| GBRCPIALLMINMEI | 0.472526 | 1.000000 |

在得到这个差异结果后，让我们来回答一个非常重要的问题：为什么这两种度量方式差异如此之大？

首先需要记住的是它们衡量的是什么。皮尔逊相关衡量的是变量之间的线性关系（趋势），而斯皮尔曼等级相关衡量的是单调趋势。*单调*一词指的是同向变动，但变动速率或幅度不一定完全相同。此外，斯皮尔曼等级相关将数据转换为序数类型（通过排序），而皮尔逊相关则使用实际值。

## 自相关

*自相关*（也称为*序列相关*）是一种统计方法，用于考察一个给定时间序列与其滞后版本之间的关系。它通常用于通过数据中的模式（如季节性或趋势）来预测未来值。因此，自相关是当前值与先前值之间的关系——例如，将每天的微软股价与前一天进行比较，看是否存在可辨别的相关性。从算法上讲，这可以如表3-2所示。

**表3-2. 滞后值**

| t | t-1 |
|---|---|
| $ 1.25 | $ 1.65 |
| $ 1.77 | $ 1.25 |
| $ 1.78 | $ 1.77 |
| $ 1.25 | $ 1.78 |
| $ 1.90 | $ 1.25 |

每一行代表一个时间段。列`t`是当前价格，列`t-1`是放在代表当前行的前一个价格。在创建机器学习模型以理解每个时间步（行）的当前值与先前值之间的关系时，会这样做。

正自相关经常出现在趋势性资产中，并与持续性（趋势跟踪）的概念相关。负自相关则出现在区间震荡市场中，并与反持续性（均值回归）的概念相关。

> 不同时间序列（例如，英伟达和甲骨文股票）之间的短期相关性度量通常使用价格的收益率（如差值）而非实际价格来计算。然而，也可以直接利用价格来识别长期趋势。

以下代码块计算了美国CPI同比值的自相关性：

```python
# Creating a dataframe and downloading the CPI data
cpi = pdr.DataReader('CPIAUCSL', 'fred', start_date, end_date)
# Transforming the US CPI into a year-on-year measure
cpi = cpi.pct_change(periods = 12, axis = 0) * 100
cpi = cpi.dropna()
# Transforming the data frame to a series structure
cpi = cpi.iloc[:,0]
# Calculating autocorrelation with a lag of 1
print('Correlation with a lag of 1 = ', round(cpi.autocorr(lag = 1), 2))
# Calculating autocorrelation with a lag of 6
print('Correlation with a lag of 6 = ', round(cpi.autocorr(lag = 6), 2))
# Calculating autocorrelation with a lag of 12
print('Correlation with a lag of 12 = ', round(cpi.autocorr(lag = 12), 2))
```

¹ 以及其他方法，但这两种是最流行的表示方式。

滞后12意味着每个数据值都与12个周期前的数据进行比较，然后计算相关性度量。代码的输出如下：

```
Correlation with a lag of 1 = 0.97
Correlation with a lag of 6 = 0.65
Correlation with a lag of 12 = 0.17
```

## 最大信息系数（MIC）

现在，在进入下一节之前，让我们回到信息论，讨论一个能够捕捉非线性关系的有趣相关系数。

*最大信息系数*（MIC）是一种非参数度量，用于衡量两个变量之间的关联性，旨在处理大规模和复杂的数据。它通常被视为比传统相关性度量（如皮尔逊相关系数和斯皮尔曼等级相关系数）更稳健的替代方案。MIC由David N. Reshef等人²提出，使用了你在第2章中看到的信息论概念。

MIC通过计算列联表中对变量间关系提供最大信息量的单元格数量，来衡量两个变量之间关联的强度。MIC值范围从0到1，值越高表示关联性越强。它可以处理高维数据，并能识别变量之间的非线性关系。

然而，它是无方向性的，这意味着接近1的值仅表明两个变量之间存在强相关性；它们并不说明这种相关性是正向还是负向。换句话说，在将每个变量的范围划分为一组区间后，计算每个区间内两个变量之间的互信息。然后，使用所有区间中的最大互信息值来估计两个变量之间关联的强度。

让我们看一个实际例子，展示MIC在检测非线性关系方面的强大能力。以下示例模拟了两个波形序列（正弦和余弦）。直观地看图3-17，似乎两者之间存在一种滞后-领先关系。

> ² David N. Reshef et al., "Detecting Novel Associations in Large Data Sets," *Science* 334, no. 6062 (December 2011): 1518-24.

![](img/a1e5c5d79eba2ed48be421425cf1555d_84_0.png)

**图3-17. 显示非线性关系的两个波形序列**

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

现在的工作是计算三种相关性度量并分析其结果。为简单起见，本节将省略代码，并在第6章中分享，因为首先需要理解一些Python知识。结果如下：

```
Correlation | Pearson:  0.035
Correlation | Spearman:  0.027
Correlation | MIC: 0.602
```

让我们解读结果：

- *皮尔逊相关系数*：注意这里没有任何类型的相关性，因为它忽略了非线性关联。
- *斯皮尔曼等级相关系数*：情况相同，相关性极弱。
- *MIC*：该度量返回了两者之间0.60的强关系，这更接近现实。似乎MIC表明两个波形之间存在强关系，尽管是非线性的。

如果使用得当，MIC在经济分析、金融分析甚至寻找交易信号方面都很有用。非线性关系在这些复杂领域中大量存在，能够检测到它们可能会提供相当大的优势。

![](img/a1e5c5d79eba2ed48be421425cf1555d_85_0.png)

本节的关键要点如下：

- 相关性是用于计算变量之间线性关系程度的度量。它是一个介于-1.0和1.0之间的数字，-1.0表示变量之间存在强负相关关系，1.0表示存在强正相关关系。
- 相关性主要有两种类型：斯皮尔曼等级相关系数和皮尔逊相关系数。两者都有其优势和局限性。
- 自相关是变量与其自身滞后值之间的相关性。例如，如果沃尔玛股票收益率的自相关为正，则表示存在趋势性结构。
- 当使用正确的工具时，相关性度量也可以指代非线性关系，例如MIC。

# 平稳性的概念

平稳性是统计分析和机器学习中的一个关键概念。*平稳性*是指时间序列的统计特征（均值、方差等）随时间保持不变。换句话说，在绘制数据随时间变化的图表时，没有可察觉的趋势。

不同的学习模型依赖于数据的平稳性，因为它是统计建模的基础之一，这主要是为了简化问题。在金融领域，价格时间序列不是平稳的，因为它们显示出具有不同方差（波动率）的趋势。看看图3-18，看看你是否能检测到趋势。你会说这个时间序列是平稳的吗？

![](img/a1e5c5d79eba2ed48be421425cf1555d_86_0.png)

**图3-18. 均值随时间变化的模拟数据**

自然，答案是否定的，因为一个明显的上升趋势正在进行中。这种状态对于统计分析和机器学习是不理想的。幸运的是，你可以对时间序列应用一些变换使其平稳。但首先，让我们看看如何用数学方法检查平稳性，因为视觉方法无法证明任何东西。处理数据平稳性问题的正确方法是遵循以下步骤：

1. 使用本节将介绍的不同统计检验来检查平稳性。
2. 如果检验显示数据平稳，你就可以将数据用于算法。如果检验显示数据不平稳，你必须进行步骤3。
3. 用每个值减去它前面的值（对值进行差分）。
4. 使用相同的检验对新的转换数据重新检查平稳性。
5. 如果检验显示数据平稳，那么你已经成功转换了数据。否则，重复转换并再次检查，直到获得平稳数据。

> 上升或下降的时间序列在时间上具有变化的均值和方差，因此很可能是非平稳的。也有例外情况，你稍后会看到原因。

记住，平稳性的目标是稳定且恒定的均值和方差随时间保持不变。因此，当你看图3-19时，你能推断出什么？

![](img/a1e5c5d79eba2ed48be421425cf1555d_87_0.png)

**图3-19. 均值在零附近波动的模拟数据**

从视觉上看，数据似乎没有趋势，并且看起来围绕一个稳定的均值波动，其方差也稳定。第一印象是数据是平稳的。当然，这必须通过统计检验来证明。

## 增广迪基-富勒（ADF）检验

第一个也是最基本的检验是*增广迪基-富勒*（ADF）检验。它使用假设检验来检验平稳性。

ADF检验在数据中寻找单位根。*单位根*是非平稳数据的一个属性，在时间序列分析的背景下，它指的是随机过程的一个特征，其中序列有一个等于1的根。简单来说，这意味着其统计特性（如均值和方差）随时间变化。以下是你需要知道的：

- 原假设假设存在单位根。这意味着，如果你试图证明数据是平稳的，你就是在寻找拒绝原假设的理由（如第25页“抽样与假设检验”中所述）。
- 因此，备择假设是不存在单位根且数据平稳。
- 从检验中获得的p值必须小于所选的显著性水平（在大多数情况下为5%）。

让我们对美国CPI同比数据进行平稳性检验。以下代码片段使用ADF检验来检查平稳性：

```python
# 导入所需库
from statsmodels.tsa.stattools import adfuller
# 对CPI数据应用ADF检验
print('p-value: %f' % adfuller(cpi)[1])
```

代码的输出如下：

```
p-value: 0.0152
```

假设显著性水平为5%，似乎可以接受同比数据是平稳的（然而，如果你想更严格并使用1%的显著性水平，那么p值表明数据是非平稳的）。无论如何，即使查看图表也会让你感到困惑。请记住，在图3-11中，美国CPI的年度变化看起来是稳定的，但不像平稳数据。这就是为什么需要使用数值和统计检验。

现在，让我们将代码应用于原始的美国CPI数据，而不是取同比变化。代码如下：

```python
# 创建一个数据框并下载CPI数据
cpi = pdr.DataReader('CPIAUCSL', 'fred', start_date, end_date)
# 对CPI数据应用ADF检验
print('p-value: %f' % adfuller(cpi)[1])
```

代码的输出如下：

```
p-value: 0.999
```

显然，p值大于所有显著性水平，这意味着时间序列是非平稳的。让我们总结一下这些结果：

- 对于美国CPI数据的同比变化，使用5%的显著性水平似乎可以拒绝原假设。该数据集被认为是平稳的。
- 对于美国CPI数据的原始值，使用5%的显著性水平似乎无法拒绝原假设。该数据集被认为是非平稳的。

当你绘制美国CPI数据的原始值时，这一点变得显而易见，如图3-20所示。

![](img/a1e5c5d79eba2ed48be421425cf1555d_89_0.png)

**图3-20. 美国CPI数据的绝对值，显示出明显的趋势性**

## Kwiatkowski-Phillips-Schmidt-Shin（KPSS）检验

你必须了解的另一个检验是*Kwiatkowski-Phillips-Schmidt-Shin*（KPSS）检验，这也是一种统计检验，旨在确定时间序列是平稳的还是非平稳的。然而，KPSS检验可以检测趋势时间序列中的平稳性，这使其成为一个强大的工具。

趋势时间序列实际上可以是平稳的，条件是它们具有稳定的均值。

> ADF检验的原假设认为是非平稳的，备择假设认为是平稳的。KPSS检验的原假设认为是平稳的，备择假设认为是非平稳的。

在分析通胀数据之前，让我们看看趋势时间序列如何可以是平稳的。请记住，平稳性指的是稳定的均值和标准差，因此，如果你有一个逐渐上升或下降的时间序列，并且具有稳定的统计特性，那么它可能是平稳的。下一个代码片段模拟一个正弦波，然后为其添加一点趋势：

```python
# 导入所需库
import numpy as np
import matplotlib.pyplot as plt
# 使用正弦波创建第一个时间序列
length = np.pi * 2 * 5
sinewave = np.sin(np.arange(0, length, length / 1000))
# 使用趋势正弦波创建第二个时间序列
sinewave_ascending = np.sin(np.arange(0, length, length / 1000))
# 定义趋势变量
a = 0.01
# 循环添加趋势因子
for i in range(len(sinewave_ascending)):
    sinewave_ascending[i] = a + sinewave_ascending[i]
    a = 0.01 + a
```

绘制这两个序列，如图3-21所示，表明趋势正弦波似乎是稳定的。但让我们通过统计检验来证明这一点。

![](img/a1e5c5d79eba2ed48be421425cf1555d_90_0.png)

图3-21是使用以下代码生成的（确保你已经使用前面的代码块定义了序列）：

```python
# 绘制序列
plt.plot(sinewave, label = 'Sine Wave', color = 'black')
plt.plot(sinewave_ascending, label = 'Ascending Sine Wave',
         color = 'grey')
plt.grid()
plt.legend()
plt.show()
```

让我们对两个序列都尝试ADF检验，看看结果如何：

```python
# ADF检验 | 普通正弦波
print('p-value: %f' % adfuller(sinewave)[1])
# ADF检验 | 上升正弦波
print('p-value: %f' % adfuller(sinewave_ascending)[1])
```

输出如下：

```
p-value: 0.000000 # 对于正弦波
p-value: 0.989341 # 对于上升正弦波
```

显然，ADF检验与趋势市场不能是平稳的观点一致。但KPSS检验呢？以下代码使用KPSS检验对相同的数据进行平稳性检查：

```python
# 导入KPSS库
from statsmodels.tsa.stattools import kpss
# KPSS检验 | 普通正弦波
print('p-value: %f' % kpss(sinewave)[1])
# KPSS检验 | 上升正弦波
print('p-value: %f' % kpss(sinewave_ascending)[1])
# 考虑趋势的KPSS检验 | 上升正弦波
print('p-value: %f' % kpss(sinewave_ascending, regression = 'ct')[1])
'''
'ct'参数用于检查数据集是否在趋势附近平稳。
默认情况下，该参数是'c'，用于检查数据是否在常数附近平稳。
'''
```

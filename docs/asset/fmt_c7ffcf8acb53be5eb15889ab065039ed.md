
给定 ADF 统计量（差分后）：`−3.614042461855659`，让我们考虑 1%、5%和 10%显著性水平下的典型临界值：

* 1%: `−3.496`
* 5%: `−2.890`
* 10%: `−2.582`

由于值`−3.614`小于上述所有临界值，差分时间序列在 1%、5%和 10%的显著性水平下均通过了 ADF 检验，这意味着它是平稳的（图 4.6 和 4.7）。

![图表绘制了带有波动的下降趋势，从高值开始并随时间逐渐下降。](img/c04f006.png)

图 4.6 执行分数差分之前的原始非平稳时间序列。

![图表绘制了围绕恒定均值随机波动的差分时间序列。它没有明显的趋势。](img/c04f007.png)

图 4.7 对原始非平稳时间序列执行分数差分后得到的平稳时间序列。

### 使用 Engle-Granger 检验识别协整时间序列

如果两个或多个非平稳时间序列具有平稳的线性组合，则它们是协整的，这表明存在稳定的长期均衡关系。

Engle-Granger 检验是一种广泛使用的协整检验方法，它允许交易者识别表现出均值回归行为的资产对，然后押注于两个资产的相对运动而非其绝对价格。

让我们用一个两个协整非平稳序列的例子来说明这一点（图 4.8）。

```python
import numpy as np
import pandas as pd
from statsmodels.tsa.stattools import adfuller, coint
import matplotlib.pyplot as plt

# Generate synthetic time series data
np.random.seed(42)
n = 100
time = np.arange(n)
# Simulate two non-stationary series (random walks)
asset1 = np.cumsum(np.random.randn(n)) + 41
asset2 = asset1 + np.random.randn(n)

# Create a DataFrame
data = pd.DataFrame({'asset1': asset1, 'asset2': asset2})

# Function to perform ADF test
def adf_test(series, name):
    result = adfuller(series)
    print(f'ADF Statistic for {name}: {result[0]}')
    print(f'p-value for {name}: {result[1]}')
    for key, value in result[4].items():
        print(f'Critical Value {key}: {value}')
    print('\n')

# Step 1: Test each series for stationarity
print("ADF Test for asset1:")
adf_test(data['asset1'], 'asset1')
print("ADF Test for asset2:")
adf_test(data['asset2'], 'asset2')

# Step 2: Perform the Engle-Granger cointegration test
score, pvalue, _ = coint(data['asset1'], data['asset2'])

print(f'Engle-Granger Cointegration Test score: {score}')
print(f'Engle-Granger Cointegration Test p-value: {pvalue}\n')

# Step 3: Visualize the series and their spread
data['spread'] = data['asset1'] - data['asset2']

plt.figure(figsize=(14, 7))
plt.subplot(2, 1, 1)
plt.plot(data['asset1'], label='Asset 1')
plt.plot(data['asset2'], label='Asset 2')
plt.legend()
plt.title('Non-Stationary Time Series')

plt.subplot(2, 1, 2)
plt.plot(data['spread'], label='Spread (Asset 1 - Asset 2)')
plt.legend()
plt.title('Spread (Should be Stationary)')
plt.tight_layout()
plt.show()

# Step 4: Test the spread for stationarity
print("ADF Test for spread:")
adf_test(data['spread'], 'spread')
```

输出结果（图 4.8）如下：

```
ADF Test for asset1:
ADF Statistic for asset1: –1.3583317659819
p-value for asset1: 0.6020814791099095
Critical Value 1%: –3.498198082189098
Critical Value 5%: –2.891208211860468
Critical Value 10%: –2.5825959973472097

ADF Test for asset2:
ADF Statistic for asset2: –1.642378142665797
p-value for asset2: 0.4610184160167067
Critical Value 1%: –3.5019123847798657
Critical Value 5%: –2.892815255482889
Critical Value 10%: –2.583453861475781

Engle-Granger Cointegration Test score: –10.546923889518597
Engle-Granger Cointegration Test p-value: 1.0672395686754609e-17

ADF Test for spread:
ADF Statistic for spread: –10.875458876565842
p-value for spread: 1.3352313844030579e-19
Critical Value 1%: –3.498198082189098
Critical Value 5%: –2.891208211860468
Critical Value 10%: –2.5825959973472097
```

![两张图。图 1，两个具有相似上升和下降趋势的非平稳资产。图 2 围绕一致的振荡波动。](img/c04f008.png)

图 4.8 两个协整的非平稳资产具有平稳的价差。

要根据增广迪基-富勒检验统计量判断时间序列是否平稳，我们需要将 ADF 统计量与临界值进行比较，并检查 p 值。

临界值如下：

* 临界值 1%: `−3.4996365338407074`
* 临界值 5%: `−2.8918307730370025`
* 临界值 10%: `−2.5829283377617176`

假设 ADF 统计量小于临界值。在这种情况下，我们拒绝原假设（原假设是两个序列不协整），并得出时间序列是协整的结论。

对于`asset1`，ADF 统计量为`−1.3583317659819`（大于 1%、5%和 10%的所有临界值），这意味着它肯定是非平稳的；对于`asset2`，ADF 统计量为`−1.642378142665797`（大于 1%、5%和 10%的所有临界值），同样表明是非平稳的；而`spread`的 ADF 统计量为`−10.875458876565842`，表明序列是协整的。总之，虽然单个资产是非平稳的，但它们的`spread`是平稳的，适合进行配对交易。

让我们用`spread`的 p 值`1.3352313844030579e-19`来解释`p 值`的概念。假设原假设为真，`p 值`是获得至少与观察结果一样极端的结果的概率。`p 值`低于 0.05 表明有强有力的证据反对原假设，因此我们拒绝原假设。在这个例子中，数据表明序列是协整的。如果`p 值`大于 0.05，我们则无法拒绝原假设；对于协整而言，这意味着时间序列不是协整的。

此外，`Hurst 系数`（一个衡量时间序列长期记忆性质的指标，范围从 0 到 1）可以为协整时间序列的性质提供进一步的见解：

* H < 0.5：时间序列表现出均值回归行为；也就是说，虽然时间序列可以波动，但它们最终会回归到其长期平均值。
* H = 0.5：时间序列没有长期记忆，行为类似于随机游走。
* H > 0.5：时间序列遵循强烈的同向趋势。

`spread`的`Hurst 系数`显著小于 0.5，表明存在强劲的均值回归，非常适合配对交易（一种市场中性策略，涉及两种协整证券，对表现不佳的资产做多，对表现优异的资产做空，期望从它们向均衡点收敛中获利）。

让我们用一个简单的两个协整时间序列的例子来说明`Hurst 系数`——请注意，我们已移除所有非正值来计算 Hurst 指数值——这是必要的，因为指数的计算依赖于对数（图 4.9）。

## 协整分析与特征选择

### 协整分析

```python
import numpy as np
import pandas as pd
from statsmodels.tsa.stattools import adfuller, coint
import matplotlib.pyplot as plt
from hurst import compute_Hc

# Generate synthetic cointegrated time series data
np.random.seed(42)
n = 1000  # Number of data points
time = np.arange(n)

# Generate a common stochastic trend
trend = np.cumsum(np.random.randn(n))

# Create two cointegrated series with added noise
asset1 = trend + 0.3 * np.random.randn(n)
asset2 = trend + 0.1 * np.random.randn(n)

# Create a DataFrame
data = pd.DataFrame({'asset1': asset1, 'asset2': asset2})

# Function to perform ADF test
def adf_test(series, name):
    result = adfuller(series)
    print(f'ADF Statistic for {name}: {result[0]}')
    print(f'p-value for {name}: {result[1]}')
    for key, value in result[4].items():
        print(f'Critical Value {key}: {value}')
    print('\n')

# Test each series for stationarity
print("ADF Test for asset1:")
adf_test(data['asset1'], 'asset1')
print("ADF Test for asset2:")
adf_test(data['asset2'], 'asset2')

# Perform the Engle-Granger cointegration test
score, pvalue, _ = coint(data['asset1'], data['asset2'])

print(f'Engle-Granger Cointegration Test score: {score}')
print(f'Engle-Granger Cointegration Test p-value: {pvalue}\n')

# Calculate the spread
data['spread'] = data['asset1'] - data['asset2']

# Step 4: Test the spread for stationarity
print("ADF Test for spread:")
adf_test(data['spread'], 'spread')

# Remove zero and negative values in the spread for Hurst calculation
spread_non_zero = data['spread'][data['spread'] > 0]
if len(spread_non_zero) < len(data['spread']):
    print("Warning: Non-positive values in spread were removed for Hurst calculation.")

# Ensure spread_non_zero is not empty and does not contain invalid values
if len(spread_non_zero) > 0 and (spread_non_zero <= 0).sum() == 0:
    # Calculate the Hurst exponent of the spread
    H, c, data_hurst = compute_Hc(spread_non_zero, kind='price', simplified=True)
    print(f'Hurst Exponent for spread: {H}')

    # Visualize the series and their spread
    plt.figure(figsize=(14, 7))
    plt.subplot(2, 1, 1)
    plt.plot(data['asset1'], label='Asset 1')
    plt.plot(data['asset2'], label='Asset 2')
    plt.legend()
    plt.title('Cointegrated Time Series')

    plt.subplot(2, 1, 2)
    plt.plot(data['spread'], label='Spread (Asset 1 - Asset 2)')
    plt.legend()
    plt.title('Spread (Should be Stationary)')
    plt.tight_layout()
    plt.show()
else:
    print("Error: Spread contains invalid values or is empty after removing non-positive values.")
```

输出结果如下（图 4.9）

```
ADF Test for asset1:
ADF Statistic for asset1: –0.9841906190427494
p-value for asset1: 0.7589866498633684
Critical Value 1%: –3.4369193380671
Critical Value 5%: –2.864440383452517
Critical Value 10%: –2.56831430323573

ADF Test for asset2:
ADF Statistic for asset2: –1.0039798833431093
p-value for asset2: 0.7518099637843659
Critical Value 1%: –3.4369127451400474
Critical Value 5%: –2.864437475834273
Critical Value 10%: –2.568312754566378

Engle-Granger Cointegration Test score: –31.604955223815125
Engle-Granger Cointegration Test p-value: 0.0

ADF Test for spread:
ADF Statistic for spread: –31.570817098575255
p-value for spread: 0.0
Critical Value 1%: –3.4369127451400474
Critical Value 5%: –2.864437475834273
Critical Value 10%: –2.568312754566378

Warning: Non-positive values in spread were removed for Hurst calculation.
Hurst Exponent for spread: 0.3099860341085018
```

![两张图。图 1，两个具有上升趋势的协整资产。图 2，平稳的价差围绕固定均值持续波动。](img/c04f009.png)

图 4.9 两个协整资产及其平稳价差。

赫斯特指数为 0.3，表明这些资产非常适合进行配对交易。

### 特征选择

特征选择的主要目标是通过消除不相关特征，识别出对模型预测能力贡献最大的最相关特征，这也有助于减少过拟合并提高模型的可解释性。

让我们探讨四种关键的特征选择方法：相关性分析、特征重要性分析、特征自动识别以及使用主成分分析（PCA）进行降维。

#### 相关性分析

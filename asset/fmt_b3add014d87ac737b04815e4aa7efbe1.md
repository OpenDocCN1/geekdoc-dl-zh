
结果显示，看跌期权对冲的表现不如止损市价单。算法 1：固定百分比止损产生了更优的结果。改进策略的方法有很多，这些实现应作为你研究的起点。

## 示例 9—机器学习交易配对选择

| 预测 | 预处理可能的配对聚类 |
| --- | --- |
| 技术 | 主成分分析，配对聚类 |
| 资产类别 | 美国股票 |
| 难度 | 中等偏难 |
| 类型 | 研究笔记本 |
| 源代码 | [qnt.co/book-example9](http://qnt.co/book-example9) |

### 摘要

我们使用主成分分析将资产的标准化收益率转换为其主成分。然后，我们使用 OPTICS 聚类算法对资产进行聚类，运行协整检验，并计算赫斯特指数以衡量均值回归。最后，我们计算配对的半衰期和 12 个月内的价差穿越次数。

### 动机

在金融领域，**主成分分析**对于识别驱动资产价格变动的潜在因素至关重要。在股票收益率的背景下，前三个主成分可以解释如下：

1. 第一主成分（PC1）—市场因子：第一主成分捕捉了股票收益率数据中最显著的方差。由于大多数股票倾向于随大盘波动，这个主成分通常被解释为反映整体市场趋势的市场因子。
2. 第二主成分（PC2）—行业/板块因子：第二主成分捕捉了最显著的方差，通常被解释为反映行业或板块特定因素。
3. 第三主成分（PC3）—风格/规模因子：第三主成分解释了前两个主成分未捕捉到的方差，可以被解释为捕捉由于投资风格（成长型与价值型股票）或公司规模（小盘股与大盘股）差异而产生的变化的风格/规模因子。

一旦资产被转换为其主成分，我们就采用**OPTICS 聚类算法**将具有相似特征的资产分组。通过将相似的资产分组，我们可以识别出表现出可比行为的潜在配对或群体，这对于配对交易非常有价值。

测试**协整**对于识别尽管存在短期价格偏差但共享长期均衡关系的资产对至关重要。**赫斯特指数**衡量时间序列回归其均值或表现出趋势行为的倾向。通过结合协整和赫斯特指数，我们可以严格测试并确认资产对的均值回归特性。

最后，我们计算配对的**半衰期**和 12 个月内的**价差穿越次数**。配对的半衰期衡量两个协整资产之间的价差回归其均值的速度。较短的半衰期意味着更快的均值回归，这对于交易是理想的，因为它允许更频繁和可靠的盈利机会。价差穿越次数表示配对之间的价差穿越其均值的频率。更高的价差穿越次数意味着更频繁的交易机会，使得该配对对于均值回归策略具有吸引力。

### 实现见解

在这个示例中，基于 MLFinLab 的博客文章（[qnt.co/book-hudson-pairs](http://qnt.co/book-hudson-pairs)），我们使用机器学习来帮助我们发现用于配对交易策略的候选股票对。

**步骤 1：计算所考虑资产的每日收益率。**

我们首先选择在单个交易日（2024 年 1 月 3 日）交易的所有资产。我们收集所有资产 3 年的历史收盘价（大约从 2022 年 1 月到 2024 年）。我们删除历史数据中包含`NaN`值的资产，最终剩下 927 个资产。从收盘价序列中，我们计算每个资产的每日收益率。

```python
qb = QuantBook()
end_date = datetime(2024, 1, 3)

universe_history = qb.universe_history(
    qb.universe.etf('IWB'), end_date - timedelta(1), end_date
)
symbols = [fundamental.symbol for fundamental in universe_history.iloc[0]]

prices = qb.history(
    symbols, end_date - timedelta(3 * 365), end_date, Resolution.DAILY
)['close'].unstack(0).dropna(axis=1)
daily_returns = prices.pct_change().dropna()
```

**步骤 2：标准化每日收益率。**

然后我们标准化每日收益率，为进行主成分分析做准备。

```python
from sklearn.preprocessing import StandardScaler
standardized_returns = StandardScaler().fit_transform(daily_returns)
```

**步骤 3：运行主成分分析。**

我们应用主成分分析将数据集的维度降低到三个主成分。

```python
from sklearn.decomposition import PCA
pca = PCA(n_components=3, random_state=0)
pca.fit(standardized_returns)
```

**步骤 4：将主成分加载到数据框中。**

我们将主成分加载到数据框中，以显示每个资产对每个主成分的暴露度。

```python
factor_exposures = pd.DataFrame(
    index=[f"component_{i}" for i in range(pca.components_.shape[0])],
    columns=daily_returns.columns,
    data=pca.components).T
```

让我们展示结果（图 6.30 和 6.31）：

**步骤 5：使用 OPTICS 算法将资产组织成簇。**

我们使用 OPTICS 聚类算法，根据资产的三维因子暴露度将其组织成簇（图 6.32）。

```python
from sklearn.cluster import OPTICS

clustering = OPTICS().fit(factor_exposures)

# Display the results.
group_by_cluster_id = {
    cluster_id: factor_exposures.iloc[
        [i for i, x in enumerate(clustering.labels_) if x == cluster_id]
    ]
    for cluster_id in sorted(set(clustering.labels_))
}

go.Figure(
    [
        go.Scatter3d(
            x=group['component_0'], y=group['component_1'],
            z=group['component_2'], mode='markers',
            marker=dict(size=3), text=group.index,
            name=f"Group {cluster_id}" if cluster_id >= 0 else "Noisy group",
            visible=True if cluster_id >= 0 else 'legendonly'
        )
        for cluster_id, group in group_by_cluster_id.items()
    ],
    dict(
        scene=dict(
            xaxis_title='X', yaxis_title='Y', zaxis_title='Z',
            camera=dict(eye=dict(x=1.752, y=1.25, z=1.25))
        ),
        title='3D Representation of Assets<br><sup>The coordinates represent '
            + 'the contribution the asset has to each component</sup>', height=600, width=900
    )
).show()

# Drop noisy samples.
labels = clustering.labels_[clustering.labels_ != -1]
print(
    f"Out of {len(clustering.labels_)} assets, OPTICS found {len(labels)}",
    f"non-noisy samples and organized them into {len(set(labels))} groups."
)
```

输出：

```
Out of 927 assets, OPTICS found 347 non-noisy samples and organized them into 44 groups.
```

![三维散点图展示了资产在三个主成分上的表示，不同颜色的资产分组代表不同的特征或表现。](img/c06f032.png)

图 6.32 三维空间中的资产表示，按组簇进行颜色编码。

**步骤 6：识别潜在的交易对。**

将资产分到不同的组后，我们现在在每个组内寻找候选交易对。在每个组内，我们分析其资产的所有可能组合。（每对交易对包含来自同一组的两个资产。）

如果一个交易对满足以下四个测试，我们就会选择它：

1. 该交易对的成分资产具有协整关系。
2. 该交易对价差的赫斯特指数表现出均值回归特性。
3. 该交易对的价差在合理的时间范围内发散和收敛。
4. 该交易对的价差足够频繁地回归均值。

让我们详细讨论每个测试。

#### 测试 6.1：该交易对的成分资产具有协整关系。

为此，我们进行恩格尔-格兰杰检验（每次检验交换自变量），并选择检验统计量最低（即最显著）且其 p 值 <= 1%的检验结果。

```python
from arch.unitroot.cointegration import engle_granger

# …
cointegration_test_results = [
    engle_granger(prices[symbol_a], prices[symbol_b]),
    engle_granger(prices[symbol_b], prices[symbol_a])
]
cointegration_test_result = sorted(cointegration_test_results, key=lambda x: x.stat)[0]
if cointegration_test_result.pvalue > 0.01:
    test_results.loc[test_results_index[0], 'count'] += 1
    continue # Test failed: This pair is not cointegrated
```

恩格尔-格兰杰检验是一种计量经济学方法，用于检验两个非平稳时间序列之间的协整关系。

该检验遵循两个关键步骤。首先，假设两个非平稳变量是 I(1)过程，我们估计它们的长期线性关系。其次，对第一步回归的残差进行平稳性检验；如果残差是平稳的，那么这两个时间序列之间的关系就是稳定且长期的。

#### 测试 6.2：该交易对价差的赫斯特指数表现出均值回归特性。

为此，我们使用前一个回归检验得到的对冲比率计算价差，计算赫斯特指数，并确保其 < 0.5。

```python
spread = prices[cointegration_test_result.cointegrating_vector.index[0]] + cointegration_test_result.cointegrating_vector.values[1] * prices[cointegration_test_result.cointegrating_vector.index[1]]
H, _, _ = compute_Hc(spread, kind='price', simplified=False)
if H >= 0.5:
    test_results.loc[test_results_index[1], 'count'] += 1
    continue # Test failed: The spread doesn't lean towards mean-reverting
```

赫斯特指数（`H`）是衡量时间序列长期记忆性（即时间序列均值回归程度）的统计指标：

* `H < 0.5`：时间序列在上涨或下跌后倾向于回归其平均值（均值回归）。
* `H == 0.5`：时间序列的未来值将倾向于独立于过去的轨迹。
* `H > 0.5`：时间序列的未来值将强化时间序列的趋势——时间序列具有强烈的单调性——递增的时间序列将继续递增，而递减的时间序列将倾向于继续递减。

#### 测试 6.3：该交易对的价差在合理的时间范围内发散和收敛。

为此，我们计算价差的半衰期（即价差回归均值的预期时间），并确保“1 天 < 半衰期 < 1 年”。

```python
lagged_spread = np.roll(spread, 1)
lagged_spread[0] = 0
spread_delta = spread - lagged_spread
spread_delta.iloc[0] = 0

# run OLS regression to find the regression coefficient
model = OLS(spread_delta, add_constant(lagged_spread))
beta = model.fit().params.iloc[1]
half_life = -np.log(2) / beta
if not (1 < half_life < 252):
    test_results.loc[test_results_index[2], 'count'] += 1
    continue # Test failed: Half-life not between 1 day and 1 year
```

#### 测试 6.4：该交易对的价差足够频繁地回归均值。

为此，我们检查价差是否平均每年至少穿越均值 12 次，或总共穿越 36 次。

```python
mean_value = spread.mean()
crossings = (spread > mean_value) & (spread.shift(1) <= mean_value) | (spread < mean_value) & (spread.shift(1) >= mean_value)
num_crossings = crossings.sum()
if num_crossings < 3*12: # 3 年中的 36 个月
    test_results.loc[test_results_index[3], 'count'] += 1
    continue # 测试失败：价差未能每年至少穿越均值 12 次
```

一旦满足所有这些条件，我们便绘制结果，展示测试的配对数量、四项测试的结果以及最终检测到的配对（图 6.33）。

测试的配对数量：1357。

|  | 计数 | 测试占比 | 累计测试占比 |
| --- | --- | --- | --- |
| 协整检验失败 | 1315 | 0.9690 | 0.9690 |
| 赫斯特检验失败 | 1112 | 0.0088 | 0.9778 |
| 半衰期检验失败 | 1110 | 0.0000 | 0.9778 |
| 均值穿越检验失败 | 1110 | 0.0000 | 0.9778 |

图 6.33 配对检测过程的输出。

检测到的配对数量：30。

然后我们绘制每个配对的价格及其价差。这有助于直观地确认它们是适合交易的良好配对（图 6.34）。

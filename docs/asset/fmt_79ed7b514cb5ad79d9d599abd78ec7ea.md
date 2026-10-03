
# 第7章（续）

## 特定测试运行分析

在`In [51]`中，我们获取对冲环境中投资组合的最大`e`值，并将其赋值给变量`n`：

```
In [51]: n = max(hedgingagent.env.portfolios['e'])
        n -= 1
```

在`In [52]`中，我们筛选出`e`等于`n`的投资组合子集，并对其`p&l[$]`列进行描述性统计：

```
In [52]: hedgingagent.env.portfolios[
            hedgingagent.env.portfolios['e'] == n]['p&l[$]'].describe()
Out[52]: count    503.000000
        mean        -0.013716
        std          0.183946
        min         -0.883232
        25%         -0.093197
        50%         -0.000380
        75%          0.068762
        max          0.639175
        Name: p&l[$], dtype: float64
```

在`In [53]`中，我们提取该子集中第一行的`K`、`r`和`sigma`参数：

```
In [53]: p = hedgingagent.env.portfolios[
            hedgingagent.env.portfolios['e'] == n].iloc[0][
            ['K', 'r', 'sigma']]
```

在`In [54]`中，我们构建一个包含这些参数的标题字符串：

```
In [54]: title = f"CALL | K={p['K']:.1f} | r={p['r']} | sigma={p['sigma']}"
```

在`In [55]`中，我们绘制该子集前100行的`phi`、`C`和`St`列，并设置标题和样式：

```
In [55]: hedgingagent.env.portfolios[
            hedgingagent.env.portfolios['e'] == n][
            ['phi', 'C', 'St']].iloc[:100].plot(
            secondary_y='St', title=title, style=['r-', 'b--', 'g:'], lw=1)
        plt.xlabel('time step')
        plt.ylabel('value');
```

1. 选择一次特定的测试运行
2. 计算该次运行的统计数据

![](img/01065ef05b3a9e58bade4428417683bf_138_0.png)

图7-8. 期权与复制组合价值对比

图7-9展示了该次特定测试运行的复制误差直方图：

```
In [56]: hedgingagent.env.portfolios[
            hedgingagent.env.portfolios['e'] == n]['p&l[$]'].hist(
            bins=35, color='blue')
        plt.title(title)
        plt.xlabel('P&L')
        plt.ylabel('frequency');
```

![](img/01065ef05b3a9e58bade4428417683bf_139_0.png)

图7-9. 复制误差直方图

## 结论

动态对冲和期权复制是数学金融中用于期权及其他衍生品定价和风险管理的关键方法。通常，这些方法的实施依赖于一个特定的金融模型，该模型将相关的模型（市场）参数与所讨论的衍生品价值联系起来。本章表明，DQL作为一种算法，可以通过与一个仅提供一组简洁参数和数值、但不提供金融模型或期权实际delta信息的对冲环境进行交互，学习到几乎完美的复制策略。

虽然前面的章节侧重于离散动作空间，但本章中的对冲问题代表了一个最优控制问题，因为要选择的动作是一个可以在0到1之间取任何值的股票头寸。为此，DQL智能体的深度神经网络在给定对冲环境的特定状态下，预测特定复制组合的总奖励。智能体选择具有最高预测总奖励的动作。在本章的对冲问题中，智能体最小化总惩罚，该惩罚由智能体策略在各个步骤中产生的复制误差驱动。

总而言之，对冲智能体以非常出色的方式学习了动态期权复制。观察到的复制误差相当小，且平均接近于零。

## 参考文献

- Baxter, Martin, and Andrew Rennie. *Financial Calculus: An Introduction to Derivative Pricing*. Cambridge, UK: Cambridge University Press, 1996.
- Black, Fischer, and Myron Scholes. “The Pricing of Options and Corporate Liabilities.” *Journal of Political Economy* 81, no. 3 (May–June, 1973): 637–654.
- Duffie, Darrell. “Black, Merton and Scholes: Their Central Contributions to Economics.” *The Scandinavian Journal of Economics* 100, no. 2 (June 1998): 411–423.
- Hilpisch, Yves. *Derivatives Analytics with Python: Data Analysis, Models, Simulation, Calibration, and Hedging*. Chichester, MA: Wiley Finance, 2015.
- Merton, Robert C. “Theory of Rational Option Pricing.” *Bell Journal of Economics and Management Science* 4, no. 1 (Spring 1973): 141–183.
- Taleb, Nassim Nicholas. *Dynamic Hedging: Managing Vanilla and Exotic Options*. New York: Wiley, 1997.
- Timmermann, Allan, and Clive W. J. Granger. “Efficient Market Hypothesis and Forecasting.” *International Journal of Forecasting* 20, no. 1 (January–March, 2004): 15–27.

## BSM (1973) 公式

以下Python代码实现了第106页“Delta对冲”中介绍的BSM73欧式看涨期权定价公式：

```python
#
# Valuation of European call options
# in Black-Scholes-Merton (1973) model
#
# (c) Dr. Yves J. Hilpisch
# Reinforcement Learning for Finance
#

from math import log, sqrt, exp
from scipy import stats

def bsm_call_value(St, K, T, t, r, sigma):
    ''' Valuation of European call option in BSM model.
    Analytical formula.

    Parameters
    ==========
    St: float
        stock/index level at date/time t
    K: float
        fixed strike price
    T: float
        maturity date/time (in year fractions)
    t: float
        current data/time
    r: float
        constant risk-free short rate
    sigma: float
        volatility factor in diffusion term

    Returns
    =======
    value: float
        present value of the European call option
    '''
    St = float(St)
    d1 = (log(St / K) + (r + 0.5 * sigma ** 2) * (T - t)) / (sigma * sqrt(T - t))
    d2 = (log(St / K) + (r - 0.5 * sigma ** 2) * (T - t)) / (sigma * sqrt(T - t))
    # stats.norm.cdf --> cumulative distribution function
    #                 for normal distribution
    value = (St * stats.norm.cdf(d1, 0, 1) -
             K * exp(-r * (T - t)) * stats.norm.cdf(d2, 0, 1))
    return value
```

# 第8章

## 动态资产配置

> 职业赌徒必须拥有优势，他们谈论“资金管理”。这指的是如何从有利的投注机会中实现最大利润这个棘手且至关重要的问题。你可以是世界上最伟大的扑克玩家、西洋双陆棋玩家或让分专家，但如果你不能管理好你的资金，你最终会破产。可悲的事实是，几乎每个赌博的人长期来看都会破产。

—Poundstone (2010)

> 过去二十年，世界经济以每年超过3%的可观速度增长。然而，它已被财富增长甩在了身后。2000年至2020年间，总财富从160万亿美元（相当于全球产出的四倍）增长到510万亿美元（相当于产出的六倍）。

—The Economist (2023)

资产配置的挑战是金融领域的一个主要问题，个人和机构必须投资的巨额资金凸显了这一点。这也是随着Markowitz (1952)关于“投资组合选择”的开创性工作而引发金融量化革命的问题。在这篇论文中，Markowitz提出了一种纯粹的统计方法来构建投资组合，与公司及其股票的基本分析相比。

虽然该领域的早期工作侧重于在不同资产之间分配资金的*静态*或非重复问题，但处理资产配置更现实的方式是其*动态*或重复形式。与算法交易和动态对冲一样，*动态资产配置*是一个非常适合第3章介绍的动态规划一般框架的问题。因此，它也是一个可以使用深度Q学习来解决以获得近似数值解的问题。Merton (1969)的论文是关于连续时间模型中动态资产配置的早期工作，其中不确定性由通过几何布朗运动建模。他运用动态规划和贝尔曼原理，推导了几种特殊情况下的最优解，包括一个简单的两资产案例，以及一个更贴近现实的、具有无限期界的多资产案例。

本章探讨了动态资产配置的三种情况。第一种情况将在下一节介绍，涉及两种可供投资的资产：一种风险资产和一种无风险资产。第146页的“两资产案例”讨论了两种风险资产的情况。在此基础上，第154页的“三资产案例”在投资组合中加入了第三种风险资产。从三种资产推广到四种或更多资产是顺理成章的。最后，第160页的“等权重投资组合”将三资产案例的结果与等权重投资组合的表现进行了比较。

## 两基金分离

*两基金分离*的概念可追溯至马科维茨（1952）。该理论指出，在均衡状态和某些假设下，金融市场投资者将持有无风险资产与风险市场投资组合的组合——仅此而已。市场投资组合位于可实现的风险-收益组合集的有效前沿上。*有效前沿*代表了在给定风险水平下能提供最大预期收益的所有投资组合。在实际应用中，不可直接投资的市场投资组合通常用广泛的股票市场指数（如标普500指数）来近似。在风险-收益空间中，连接无风险资产与市场投资组合的直线通常被称为*资本市场线*。关于此及相关主题的更多细节，另见科普兰、韦斯顿和沙斯特里（2005）的第5章。

基于一些简单的数值假设，以下Python代码直观地展示了资本市场线。首先实现常规的导入和自定义设置：

```
In [1]: import math
        import random
        import numpy as np
        import pandas as pd
        from scipy import stats
        from pylab import plt, mpl

In [2]: plt.style.use('seaborn-v0_8')
        mpl.rcParams['figure.dpi'] = 300
        mpl.rcParams['savefig.dpi'] = 300
        mpl.rcParams['font.family'] = 'serif'
        np.set_printoptions(suppress=True)
        pd.set_option('display.float_format', lambda x: '%.3f' % x)
```

图8-1展示了资本市场线的示意图。在不允许卖空的情况下，投资者可以实现连接无风险资产（三角形）与市场投资组合（粗点）的直线上的任何风险-收益组合。如果允许卖空，市场投资组合右侧的组合也是可实现的。这些投资组合代表了市场投资组合的*杠杆头寸*——每个此类头寸都是无风险资产的空头头寸与超过可投资资本100%的市场投资组合多头头寸的组合。总而言之，资本市场线体现了金融学的一个基本概念：在其他条件相同的情况下，愿意承担更多风险的投资者可以*预期*获得更高的投资回报：

```
In [3]: r = 0.025 ❶
        beta = 0.2 ❷
        sigma = 0.375 ❸
        mu = r + beta * sigma ❹
        mu
Out[3]: 0.1

In [4]: vol = np.linspace(0, 0.5) ❺
        ret = r + beta * vol ❺

In [5]: fig, ax = plt.subplots()
        plt.plot(vol, ret, 'b', label='capital market line (CML)')
        plt.plot(0, r, 'g^', label='riskless asset')
        plt.plot(sigma, mu, 'ro', label='market portfolio')
        plt.xlabel('volatility/risk')
        plt.ylabel('expected return')
        ax.set_xticks((0, sigma))
        ax.set_xticklabels((0, '$\sigma$',))
        ax.set_yticks((0, r, mu))
        ax.set_yticklabels((0, '$r$', '$\mu$'))
        plt.ylim(0, 0.15)
        plt.legend();
```

- ❶ 无风险资产的收益率
- ❷ 资本市场线的斜率
- ❸ 市场投资组合的波动率
- ❹ 市场投资组合的预期收益率
- ❺ 待绘制的风险-收益组合

![](img/01065ef05b3a9e58bade4428417683bf_145_0.png)

图8-1. 资本市场线

![](img/01065ef05b3a9e58bade4428417683bf_145_1.png)

## 60/40 投资组合

资产管理行业和学术界数十年来一直推崇一种流行的投资策略，即所谓的60/40投资组合，它将投资组合的60%配置于股票，40%配置于债券。尽管债券通常并非无风险，但其理念与两基金分离相似。在股票投资组合中加入风险较低的债券，可以降低该投资组合的整体风险，同时通过更大比例配置股票来保留股票市场的长期上涨潜力。人们也经常观察到，债券价格与股票价格呈负相关，这可以进一步降低投资组合的风险。这些特点对中等风险偏好的投资者尤其具有吸引力。然而，例如在2022年，这类投资组合表现不佳，主要受利率快速上升的驱动。更多背景和细节，请参阅奇泽姆（2023）的评论，其中也展示了跨越数十年的业绩数据。

接下来，将训练一个深度Q学习智能体来投资于这两种资产。无风险资产仅产生固定收益。风险资产则按照默顿（1969）、布莱克和斯科尔斯（1973）以及默顿（1973）的方法，建模为几何布朗运动。本节的方法与第7章使用的方法类似。因此，接下来逐步开发的“投资”环境类似于“对冲”环境。与之前一样，使用了两个辅助类。智能体可以从单位区间内选择风险资产的头寸。值为0表示不投资于风险资产，值为1表示100%投资于风险资产。投资于风险资产的头寸与1或100%之间的差额，则投资于无风险资产：

```
In [6]: class observation_space:
        def __init__(self, n):
            self.shape = (n,)

In [7]: class action_space:
        def __init__(self, n):
            self.n = n

        def seed(self, seed):
            random.seed(seed)

        def sample(self):
            return random.random() ❶
```

- ❶ 从单位区间内采样一个随机动作（股票投资）

与动态对冲案例一样，“投资”环境接受多个参数作为几何布朗运动模拟的输入。它还跟踪初始余额和最近两个投资组合价值：

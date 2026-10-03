
# 蒙特卡洛模拟环境

(c) Dr. Yves J. Hilpisch  
金融强化学习

```python
import math
import random
import numpy as np
import pandas as pd
from numpy.random import default_rng
```

```python
rng = default_rng()

class ActionSpace:
    def sample(self):
        return random.randint(0, 1)

class Simulation:
    def __init__(self, symbol, feature, n_features,
                 start, end, periods,
                 min_accuracy=0.525, x0=100,
                 kappa=1, theta=100, sigma=0.2,
                 normalize=True, new=False):
        self.symbol = symbol
        self.feature = feature
        self.n_features = n_features
        self.start = start
        self.end = end
        self.periods = periods
        self.x0 = x0
        self.kappa = kappa
        self.theta = theta
        self.sigma = sigma
        self.min_accuracy = min_accuracy
        self.normalize = normalize
        self.new = new
        self.action_space = ActionSpace()
        self._simulate_data()
        self._prepare_data()

    def _simulate_data(self):
        index = pd.date_range(start=self.start,
                              end=self.end, periods=self.periods)
        s = [self.x0]
        dt = (index[-1] - index[0]).days / 365 / self.periods
        for t in range(1, len(index)):
            s_ = (s[t - 1] + self.kappa * (self.theta - s[t - 1]) * dt +
                  s[t - 1] * self.sigma * math.sqrt(dt) * random.gauss(0, 1))
            s.append(s_)

        self.data = pd.DataFrame(s, columns=[self.symbol], index=index)

    def _prepare_data(self):
        self.data['r'] = np.log(self.data / self.data.shift(1))
        self.data.dropna(inplace=True)
        if self.normalize:
            self.mu = self.data.mean()
            self.std = self.data.std()
            self.data_ = (self.data - self.mu) / self.std
        else:
            self.data_ = self.data.copy()
        self.data['d'] = np.where(self.data['r'] > 0, 1, 0)
        self.data['d'] = self.data['d'].astype(int)

    def _get_state(self):
        return self.data_[self.feature].iloc[self.bar -
                                           self.n_features:self.bar]

    def seed(self, seed):
        random.seed(seed)
        np.random.seed(seed)
        tf.random.set_random_seed(seed)

    def reset(self):
        if self.new:
            self._simulate_data()
            self._prepare_data()
        self.treward = 0
        self.accuracy = 0
        self.bar = self.n_features
        state = self._get_state()
        return state.values, {}

    def step(self, action):
        if action == self.data['d'].iloc[self.bar]:
            correct = True
        else:
            correct = False
        reward = 1 if correct else 0
        self.treward += reward
        self.bar += 1
        self.accuracy = self.treward / (self.bar - self.n_features)
        if self.bar >= len(self.data):
            done = True
        elif reward == 1:
            done = False
        elif (self.accuracy < self.min_accuracy and
              self.bar > self.n_features + 15):
            done = True
        else:
            done = False
        next_state = self.data_[self.feature].iloc[
            self.bar - self.n_features:self.bar].values
        return next_state, reward, done, False, {}
```

## 第7章

## 动态对冲

> 在布莱克-斯科尔斯模型出现之前，期权市场稀疏且交易清淡。如今，它们已成为规模最大、最活跃的证券市场之一。许多人将这一变化归功于布莱克-斯科尔斯模型，因为它为估值提供了一个基准，并且（通过套利论证）提供了一种复制或对冲期权头寸的方法。

—Duffie (1998)

第6章使用深度Q学习（DQL）来学习如何战胜市场，即学习如何以优于基准策略（例如，简单地做多金融工具）的方式，在金融工具中建立多头和空头头寸。这可以被解释为试图证明*有效市场假说*（EMH）是错误的。简单来说，所谓的弱式有效市场假说认为，市场观察到的价格反映了所有公开可用的信息。Timmermann 和 Granger (2004) 提供了对 EMH 的现代视角和定义。

在期权定价——或者更广泛地说，在衍生品定价中——人们通常采取的观点是市场总是正确的，并且可以利用市场观察到的信息来为那些价格可能无法直接观察到的衍生工具进行估值。换句话说，人们相信市场是有效的，并且 EMH 成立。这反过来又为强有力的套利定价论证奠定了基础：如果两种金融工具在未来产生完全相同的收益，那么它们必须具有相同的价格。例如，一个由股票和债券头寸组成的投资组合，如果其未来收益与该股票的欧式看涨期权相同——根据这一论证——那么它必须具有相同的市场价格。

数学金融研究人员提出了不同的模型，这些模型利用 EMH 和套利论证来推导衍生工具的价值。本章重点介绍 Black 和 Scholes (1973) 以及 Merton (1973) 的开创性工作，此后我们将它们统称为 BSM73。在此背景下，也请参考 Duffie (1998) 的综述论文。

下一节将介绍该模型的主要元素，讨论 Delta 对冲和期权复制，并通过数值示例说明如何通过动态交易一种风险资产和一种无风险资产（例如，一只股票和一只债券）来实现期权复制。在此背景下，*动态对冲*、*Delta 对冲*、*动态复制*和*期权复制*可以互换使用，尽管在实践中它们的目标和实现方式可能存在差异。Taleb (1996) 深入探讨了动态对冲的理论和实践方面。第115页的“对冲环境”构建了一个适合模拟期权动态复制的金融环境。第121页的“对冲主体”调整了第100页`DQLAgent`类中的 DQL 主体，使得生成的`HedgingAgent`类能够在 BSM73 模型中学习期权复制。该主体仅通过观察模型参数的一个子集和期权价格来学习欧式看涨期权的动态复制。正如本书通篇所常见的，该主体对模型本身没有任何知识（即，它进行“无模型”学习），它也不知道 Delta 是什么，或者 Delta 如何被推导和使用。

## Delta 对冲

本节讨论 BSM73 的开创性期权定价模型以及如何实现 Delta 对冲。BSM73 模型基于几何布朗运动（GBM）。GBM 是一个描述连续时间内随机量演变的过程。由此产生的价格服从对数正态分布，而由此产生的收益率服从正态分布。

BSM73 模型假设有两种可交易资产：一种风险资产和一种无风险资产。在 BSM73 中，GBM 描述了风险资产（如股票或股票指数）的随机演变。GBM 的随机微分方程（SDE）如下：

$$dS_t = \mu S_t dt + \sigma S_t dZ_t$$

各变量含义如下：$S_t$ 是时间 $t$ 的指数水平，$\mu$ 是常数漂移因子，$\sigma$ 是 $S$ 的常数波动率（= 收益率的标准差），$Z_t$ 是标准的算术布朗运动（或维纳过程）。

通常，假设 $S_0$ 为一个固定的初始值作为初始边界条件。在风险中性定价背景下，常数漂移因子 $\mu$ 被常数无风险短期利率 $r$ 替代，从而得到以下描述风险资产边际收益演变的替代 SDE：

$$\frac{dS_t}{S_t} = rdt + \sigma dZ_t$$

这说明了边际收益的正态分布。给定某个初始值 $B_0$，无风险资产（如债券或货币市场账户）的收益过程是确定性的：

$$\frac{dB_t}{B_t} = e^{rt}$$

在这个版本的 BSM73 模型中，不假设支付股息，因此风险资产通常被视为股票指数或类似的、不支付任何股息的金融工具。¹

现在考虑一个欧式看涨期权，其标的为风险资产，固定行权价为 $K$，固定到期日为 $T$。期权在到期时的收益 $h_T$ 由以下等式给出：

$$h_T = \max(S_T - K, 0)$$

一方面，这种期权赋予持有者在到期时以行权价购买风险资产的权利。只要到期时 $S_T > K$ 成立，这就有利可图。另一方面，期权持有者没有义务这样做。换句话说，期权持有者在到期时要么实现正收益，要么实现零收益作为固定最低值——即期权到期时一文不值。可以证明，期权在时间 $t$ 的无套利价值由以下解析公式给出：

$$C_t^{BSM\ 73}(S_t, K, T, t, r, \sigma) = S_t N(d_1) - e^{-r(T-t)} K N(d_2)$$

其中

$$N(d) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{d} e^{-\frac{1}{2}x^2} dx$$

$$d_1 = \frac{\log \frac{S_t}{K} + \left(r + \frac{\sigma^2}{2}\right)(T - t)}{\sigma \sqrt{T - t}}$$

$$d_2 = \frac{\log \frac{S_t}{K} + \left(r - \frac{\sigma^2}{2}\right)(T - t)}{\sigma \sqrt{T - t}}$$

¹ 例如，许多快速增长的科技公司也有不支付任何股息的历史。

Baxter 和 Rennie (1996) 提供了关于 BSM73 模型以及如何通过套利推理推导定价公式的更多细节。它还解释了连续时间定价模型所需的随机微积分方法。Hilpisch (2015) 详细介绍了与此类期权定价模型相关的数值方法，例如蒙特卡洛模拟 (MCS)，及其在 Python 中的实现。第 127 页的“BSM (1973) 公式”展示了实现 BSM73 欧式看涨期权定价公式的 Python 模块。一旦模型参数确定，其应用就非常直接。首先，实现常规导入：

```python
import math
import random
import numpy as np
import pandas as pd
from scipy import stats
from pylab import plt, mpl

plt.style.use('seaborn-v0_8')
mpl.rcParams['figure.dpi'] = 300
mpl.rcParams['savefig.dpi'] = 300
mpl.rcParams['font.family'] = 'serif'
np.set_printoptions(suppress=True)
```

其次，实现 BSM73 的`bsm_call_value()`估值函数的导入和应用：

```python
from bsm73 import bsm_call_value

S0 = 100  # ①
K = 100   # ②
T = 1.    # ③
t = 0.    # ④
r = 0.05  # ⑤
sigma = 0.2  # ⑥

bsm_call_value(S0, K, T, t, r, sigma)
# Out[5]: 10.450583572185565
```

- ① 初始股票价格
- ② 期权的执行价格
- ③ 到期日（以年为单位）
- ④ 当前日期（以年为单位）
- ⑤ 恒定的无风险短期利率
- ⑥ 恒定的波动率因子

简单来说，推导 BSM73 公式所体现的欧式看涨期权的无套利价值有两个论据：

*动态对冲*

你可以通过持续交易标的金融工具来对冲欧式期权的价格风险，使整体风险变为零。在均衡状态下，期权和对冲头寸的组合必须产生无风险利率，因为其构造本身就是无风险的。

*期权复制*

你可以建立一个由风险资产和无风险资产头寸组成的复制组合。该组合持续再平衡，使其价值在任何时间点都等于欧式期权的价值。根据套利推理，期权的价值和复制组合的价值在任何时间都必须相等。

这两个论据代表了同一枚硬币的两面。它们的核心都利用了所谓的期权 *delta*。期权的 delta 衡量的是期权价值相对于其衍生价值的风险资产价格的边际变化。形式上，期权的 delta 或 $\Delta$ 定义为期权估值公式对标的资产价格的一阶偏导数：

$$\Delta \equiv \frac{\partial C}{\partial S}$$

对于 BSM73 模型，给定参数 $K, T, r, \sigma$，可得：

$$\Delta_t^{BSM\ 73} \equiv \frac{\partial C_t^{BSM\ 73}}{\partial S_t} = \mathbf{N}(d_1)$$

这个推导适用于基于单一单位金融工具的欧式看涨期权。根据构造，投资 $\Delta_t^{BSM\ 73} \cdot S_t$ 于标的工具，在极短的时间内显示出与期权相同的盈亏 (P&L)。类似地，当做空这样一个头寸，即 $-\Delta_t^{BSM\ 73} \cdot S_t$ 时，期权价值的变化在短期内会被对冲头寸所抵消。

![](img/01065ef05b3a9e58bade4428417683bf_123_0.png)

## 连续时间与离散时间

本节描述的 Delta 对冲和期权复制基于连续时间的金融模型。这意味着假设交易者能够在相关时间区间的每个瞬间进行交易。因此，理论上的 delta 对冲和期权的动态复制将导致无限次交易。这仅在理论上可能，因为技术限制禁止以光速进行交易。类似地，非零交易成本将导致无限的对冲和复制成本，也使得连续交易变得不可能。Taleb (1996) 总结道：“金融市场中或许最大的误解在于 delta 的定义和含义。每个操作者本能地知道，连续时间的对冲永远不可能实现。”因此，在实际应用中，delta 对冲和动态期权复制需要在离散的时间点上实施。然而，两个时间点之间的时间间隔不应太大，否则对冲和复制误差会增加。

在此背景下，给定欧式看涨期权在某个时间点 $t$ 的复制组合 $\varphi_t$ 由以下公式给出：

$$\varphi_t = sS_t + bB_t$$

其中

$$s = \Delta_t^{BSM\ 73}$$

$$b = C_t^{BSM\ 73} - sS_t$$

这种方法可以基于 GBM 的 MCS 在离散时间中轻松说明。GBM 的精确离散化——即对于越来越小的时间区间收敛于相应连续时间过程的离散化——由欧拉离散化方案给出。假设 $t$ 取自等距时间点的离散集合，$t \in \{0, \Delta, 2\Delta, ..., T\}$，则连续市场模型的以下差分方程成立：

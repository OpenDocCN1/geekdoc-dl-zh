
$$\frac{\Delta S_t}{S_t} = \exp\left(\left(r - \frac{\sigma^2}{2}\right)\Delta t + \sigma\sqrt{\Delta t}z_t\right)$$

$$\frac{\Delta B_t}{B_t} = e^{r\Delta t}$$

这里，$\Delta t$ 是两个时间点之间的固定间隔，$\Delta X_t = X_t - X_{t-\Delta t}$ 是资产 $X$ 价格的绝对变化，$z_t$ 是标准正态分布的随机变量。

以下 Python 函数实现了 GBM 的 MCS。图 7-1 显示了生成的过程：

```python
random.seed(1000)

def simulate_gbm(S0, T, r, sigma, steps=100):
    gbm = [S0]
    dt = T / steps
    for t in range(1, steps + 1):
        st = gbm[-1] * math.exp((r - sigma ** 2 / 2) * dt
                                + sigma * math.sqrt(dt) * random.gauss(0, 1))
        gbm.append(st)
    return gbm

gbm = simulate_gbm(S0, T, r, sigma)

plt.plot(gbm, lw=1.0, c='b')
plt.xlabel('time step')
plt.ylabel('stock price');
```

![](img/01065ef05b3a9e58bade4428417683bf_124_0.png)

图 7-1. BSM73 模型的模拟价格过程

值得注意的是，基于单一单位标的金融工具的欧式看涨期权的 $\Delta^{BSM\ 73}$ 仅取值在 0 到 1 之间。图 7-2 显示了对于大量不同标的资产价格的这一情况：

```python
def bsm_delta(St, K, T, t, r, sigma):
    d1 = ((math.log(St / K) + (r + 0.5 * sigma ** 2) * (T - t)) /
          (sigma * math.sqrt(T - t)))
    return stats.norm.cdf(d1, 0, 1)

S_ = range(40, 181, 4)

d = [bsm_delta(s, K, T, 0, r, sigma) for s in S_]

plt.plot(S_, d, lw=1.0, c='b')
plt.xlabel('stock price')
plt.ylabel('delta');
```

![](img/01065ef05b3a9e58bade4428417683bf_125_0.png)

图 7-2. BSM73 模型中期权的 Delta

有了 $\Delta_t^{BSM73}$ 的函数，BSM73 模型中的组合复制可以在离散时间中模拟如下。图 7-3 显示了期权价值和复制组合价值随时间的变化。复制看起来几乎是完美的：

```python
dt = T / (len(gbm) - 1)

bond = [math.exp(r * i * dt) for i in range(len(gbm))]

def option_replication():
    res = pd.DataFrame()
    for i in range(len(gbm) - 1):
        C = bsm_call_value(gbm[i], K, T, i * dt, r, sigma)
        if i == 0:
            s = bsm_delta(gbm[i], K, T, i * dt, r, sigma)  # ❶
            b = (C - s * gbm[i]) / bond[i]  # ❷
```

## 离散时间中的复制

在像BSM73模型这样的金融市场沙盒环境中，即使是在离散时间下，欧式看涨期权的动态复制也表现得相当出色。通过使相关时间区间的离散化更加精细，可以很容易地降低平均对冲误差。在实践中，会出现额外的风险因素，例如波动率的变化，而在BSM73模型中波动率被假设为常数。此外，考虑到每笔交易都会产生非零的交易成本，投资组合的再平衡频率也存在限制。

## 对冲环境

整个Delta对冲方法——或者更准确地说，使用期权的Delta进行动态期权复制——如第106页“Delta对冲”所述——依赖于了解并利用BSM73模型的细节及其推导出的欧式看涨期权价值和Delta的解析公式。在此背景下应用DQL（深度Q学习）的理念是，仅基于*可观测的市场参数*和来自复制误差的*反馈*——即*惩罚*——来学习最优的复制策略。

本节开发了一个适合该任务的对冲环境。与第6章开发的环境相比，第一个主要区别是动作空间从离散变为连续。智能体需要选择一个在0到1之间、可以取其间任何值的欧式看涨期权标的金融工具头寸。例如，这已经体现在`action_space`类的`.sample()`方法中：

```python
In [22]: class observation_space:
            def __init__(self, n):
                self.shape = (n,)

In [23]: class action_space:
            def __init__(self, n):
                self.n = n
            def seed(self, seed):
                random.seed(seed)
            def sample(self):
                return random.random() ❶
```

❶ 从单位区间中采样一个随机浮点数

代表智能体交互环境的`Hedging`类主要接收BSM73模型的参数作为输入：

```python
In [24]: class Hedging:
            def __init__(self, S0, K_, T, r_, sigma_, steps):
                self.initial_value = S0
                self.strike_ = K_ ①
                self.maturity = T
                self.short_rate_ = r_ ①
                self.volatility_ = sigma_ ①
                self.steps = steps
                self.observation_space = observation_space(8)
                self.osn = self.observation_space.shape[0]
                self.action_space = action_space(1)
                self._simulate_data()
                self.portfolios = pd.DataFrame()
                self.episode = 0
```

① 这些参数可以作为包含多个值的可迭代对象传递。

`Hedging`类实现了基于欧拉离散化方案的几何布朗运动（GBM）的蒙特卡洛模拟（MCS）。在此背景下，执行价、短期利率和波动率的参数值是随机选择的：

```python
In [25]: class Hedging(Hedging):
            def _simulate_data(self):
                s = [self.initial_value]
                self.strike = random.choice(self.strike_) ①
                self.short_rate = random.choice(self.short_rate_) ①
                self.volatility = random.choice(self.volatility_) ①
                self.dt = self.maturity / self.steps
                for t in range(1, self.steps + 1):
                    st = s[t - 1] * math.exp(
                        ((self.short_rate - self.volatility ** 2 / 2) * self.dt +
                         self.volatility * math.sqrt(self.dt) *
                         random.gauss(0, 1))) ②
                    s.append(st)
                self.data = pd.DataFrame(s, columns=['index'])
                self.data['bond'] = np.exp(self.short_rate *
                                           np.arange(len(self.data)) * self.dt)
```

① 随机选择参数值

② 实现欧拉离散化方案

环境的状态由八个不同的、市场可观测或已知的参数给出：

- 标的资产的当前价格

- 债券的当前价格

- 期权的到期时间

- 根据BSM73计算的期权价值

- 期权的执行价格

- 相关的短期利率

- 智能体选择的股票头寸

- 根据期权价值和股票头寸推导出的债券头寸

```python
In [26]: class Hedging(Hedging):
            def _get_state(self):
                St = self.data['index'].iloc[self.bar]
                Bt = self.data['bond'].iloc[self.bar]
                ttm = self.maturity - self.bar * self.dt
                if ttm > 0:
                    Ct = bsm_call_value(St, self.strike,
                                        self.maturity, self.bar * self.dt,
                                        self.short_rate, self.volatility)
                else:
                    Ct = max(St - self.strike, 0)
                return np.array([St, Bt, ttm, Ct, self.strike, self.short_rate,
                                 self.stock, self.bond]), {}
            def seed(self, seed=None):
                if seed is not None:
                    random.seed(seed)
            def reset(self):
                self.bar = 0
                self.bond = 0
                self.stock = 0
                self.treward = 0
                self.episode += 1
                self._simulate_data()
                self.state, _ = self._get_state()
                return self.state, _
```

`.step()`方法一如既往地是环境的核心。在这里，它区分了初始动作和所有后续动作。奖励是根据复制投资组合在该步骤产生的盈亏（P&L）计算的。所有相关数据点都被收集起来，用于强化学习（RL）智能体训练后的进一步分析：

```python
In [27]: class Hedging(Hedging):
            def step(self, action):
                if self.bar == 0:
                    reward = 0
                    self.bar += 1
                    self.stock = float(action)
                    self.bond = ((self.state[3] - self.stock * self.state[0]) /
                                 self.state[1])
                    self.new_state, _ = self._get_state()
                else:
                    self.bar += 1
                    self.new_state, _ = self._get_state()
                    phi_value = (self.stock * self.new_state[0] +
                                 self.bond * self.new_state[1])
                    pl = phi_value - self.new_state[3]
                    df = pd.DataFrame({'e': self.episode, 's': self.stock,
```

```python
    V = s * gbm[i] + b * bond[i] ③
    s = bsm_delta(gbm[i], K, T, i * dt, r, sigma) ④
    b = (C - s * gbm[i]) / bond[i] ⑤
    df = pd.DataFrame({'St': gbm[i], 'C': C, 'V': V,
                       's': s, 'b': b}, index=[0]) ⑥
    res = pd.concat((res, df), ignore_index=True) ⑥
return res
```

```python
In [17]: res = option_replication()
```

```python
In [18]: res[['C', 'V']].plot(style=['b', 'r--'], lw=1)
    plt.xlabel('time step')
    plt.ylabel('value');
```

- ① 推导风险资产的初始头寸

- ② 对无风险资产执行相同操作

- ③ 根据先前建立的复制投资组合计算收益

- ④ 更新风险资产的头寸

- ⑤ 对无风险资产执行相同操作

- ⑥ 将所有相关参数和值收集到DataFrame对象中

![](img/01065ef05b3a9e58bade4428417683bf_126_0.png)

图7-3. 期权价值与复制投资组合价值随时间的变化

为了帮助您更深入地了解复制效果的好坏，图7-4展示了复制过程的盈亏值。同时计算了平均绝对误差（MAE）和均方误差（MSE）。它们证实了离散时间复制方法效果相当好。影响复制精度的主要参数是用于离散化的步数。这个数字越高——即离散化越精细——通常结果越好。结果也取决于假设的波动率，但该参数在整个过程中保持不变：

```python
In [19]: (res['V'] - res['C']).mean()
Out[19]: -0.0009828178536543022

In [20]: ((res['V'] - res['C']) ** 2).mean()
Out[20]: 0.003755015460265298

In [21]: (res['V'] - res['C']).hist(bins=35, color='b')
        plt.xlabel('P&L')
        plt.ylabel('frequency');
```

- 1. 计算MAE

- 2. 计算MSE

![](img/01065ef05b3a9e58bade4428417683bf_127_0.png)

![](img/01065ef05b3a9e58bade4428417683bf_128_0.png)

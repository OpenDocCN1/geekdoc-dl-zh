
# 金融特征与交易代理

## 环境类定义

```python
In [19]: class ActionSpace:
            def sample(self):
                return random.randint(0, 1)

In [20]: class Trading:
            def __init__(self, symbol, features, window, lags,
                       start, end, periods,
                       x0=100, kappa=1, theta=100, sigma=0.2,
                       leverage=1, min_accuracy=0.5, min_performance=0.85,
                       mu=None, std=None,
                       new=True, normalize=True):
                self.symbol = symbol
                self.features = features
                self.n_features = len(features)
                self.window = window
                self.lags = lags
                self.start = start
                self.end = end
                self.periods = periods
                self.x0 = x0
                self.kappa = kappa
                self.theta = theta
                self.sigma = sigma
                self.leverage = leverage ①
                self.min_accuracy = min_accuracy ②
                self.min_performance = min_performance ③
                self.start = start
                self.end = end
                self.mu = mu
                self.std = std
                self.new = new
                self.normalize = normalize
                self.action_space = ActionSpace()
                self._simulate_data()
                self._prepare_data()
```

- ① 定义杠杆属性（默认为1）
- ② 定义最低预测准确率
- ③ 定义以总表现衡量的最低表现

## 数据模拟

时间序列数据的模拟再次实现为具有比例波动率的离散Vasicek（1977）模型（Brennan-Schwartz过程）：

```python
In [21]: class Trading(Trading):
            def _simulate_data(self):
                index = pd.date_range(start=self.start,
                                     end=self.end, periods=self.periods)
                s = [self.x0]
                dt = (index[-1] - index[0]).days / 365 / self.periods
                for t in range(1, len(index)):
                    s_ = (s[t - 1] + self.kappa * (self.theta - s[t - 1]) * dt
                          + s[t - 1] * self.sigma * math.sqrt(dt) *
                          random.gauss(0, 1))
                    s.append(s_)
                self.data = pd.DataFrame(s, columns=[self.symbol], index=index)
```

## 数据准备

数据准备是新的`Trading`类与原始`Simulation`类最大的不同之处。除了推导对数收益率并基于市场方向外，该类还向可用特征集中添加了几个典型的金融统计数据。其中包括简单移动平均线（SMA）、价格与SMA之间的滚动差值（DEL）、价格的滚动最小值和最大值（MIN, MAX）以及作为滚动平均收益率的动量（MOM）：

```python
In [22]: class Trading(Trading):
            def _prepare_data(self):
                self.data['r'] = np.log(self.data / self.data.shift(1))
                self.data.dropna(inplace=True)
                # additional features
                if self.window > 0:
                    self.data['SMA'] = self.data[
                        self.symbol].rolling(self.window).mean()
                    self.data['DEL'] = self.data[
                        self.symbol] - self.data['SMA']
                    self.data['MIN'] = self.data[
                        self.symbol].rolling(self.window).min()
                    self.data['MAX'] = self.data[
                        self.symbol].rolling(self.window).max()
                    self.data['MOM'] = self.data['r'].rolling(
                        self.window).mean()
                    # add more features here
                    self.data.dropna(inplace=True)
                if self.normalize:
                    if self.mu is None or self.std is None:
                        self.mu = self.data.mean()
                        self.std = self.data.std()
                    self.data_ = (self.data - self.mu) / self.std
                else:
                    self.data_ = self.data.copy()
                self.data['d'] = np.where(self.data['r'] > 0, 1, 0)
                self.data['d'] = self.data['d'].astype(int)
```

- 1. 价格的SMA
- 2. 当前价格与SMA之间的DEL
- 3. 价格的滚动MIN
- 4. 价格的滚动MAX
- 5. 作为对数收益率滚动均值的MOM

## 添加金融特征

`Trading`类创建并使用了分析金融价格图表的交易者和投资者常用的多个金融特征。然而，还有更多此类特征可供添加到环境类中。¹ 根据用例，这可能会显著提高DQL智能体的学习和表现。虽然国际象棋环境的状态在任何时间点都是明确给定的，但金融市场状态的定义通常需要研究、建模工作和测试，才能通过RL取得令人满意的结果。

以下三个方法来自`Simulation`类：

```python
In [23]: class Trading(Trading):
            def _get_state(self):
                return self.data_[self.features].iloc[self.bar -
                                                    self.lags:self.bar]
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
                self.actions = list()
                self.returns = list()
                self.performance = 1
                self.bar = self.lags
                state = self._get_state()
                return state.values, {}
```

`.step()`方法的主要区别在于它检查了所需的最低表现。这与准确率检查一样，有一个特定数量K线宽的宽限期：

```python
In [24]: class Trading(Trading):
            def step(self, action):
                correct = action == self.data['d'].iloc[self.bar]
                ret = self.data['r'].iloc[self.bar] * self.leverage
                reward_ = 1 if correct else 0
                pl = abs(ret) if correct else -abs(ret) ①
                reward = reward_
```

> ¹ 例如，`pandas-ta`包提供了一种高效的方法，可以将典型的金融指标（特征）添加到给定的金融时间序列中。

## 交易代理

与第100页“DQLAgent类”中的`DQLAgent`类相比，只需更改DNN模型架构以适应多特征。更具体地说，输入层被调整为适应具有多个滞后期的多特征：

```python
class TradingAgent(DQLAgent):
    def _create_model(self, hu, lr):
        self.model = Sequential()
        self.model.add(Dense(hu, input_dim=
            self.env.lags * self.env.n_features,
            activation='relu'))
        self.model.add(Flatten())
        self.model.add(Dense(hu, activation='relu'))
        self.model.add(Dense(2, activation='linear'))
        self.model.compile(loss='mse',
            optimizer=opt(learning_rate=lr))
```

❶ 输入层允许多个滞后期和多个特征。
❷ 此层将来自输入层的数据进行扁平化处理。

## 基准测试

至此，算法交易的设置完成。为了创建一个基准来比较算法交易代理的性能，以下代码实例化了`Trading`对象，并在没有任何预先训练的情况下生成测试结果。为此，使用DNN初始化的随机权重来生成交易预测。由于环境配置使得模拟价格过程的长期均值（`theta`）远低于初始价格（`x0`），因此所有模拟价格过程的平均价值都显著下降。随机代理在所有测试运行中都实现了负性能。图6-4显示了实现的性能直方图。总体净性能为负：

```python
random.seed(100)
tf.random.set_seed(100)
```

```python
trading = Trading(symbol, ['r', 'DEL', 'MOM'], window=10, lags=8,
    start='2024-1-1', end='2026-1-1', periods=2 * 252,
    x0=100, kappa=2, theta=50, sigma=0.1,
    leverage=1, min_accuracy=0.5, min_performance=0.85,
    new=True, normalize=True)
```

```python
tradingagent = TradingAgent(trading.symbol, trading.features,
    trading.n_features, trading, hu=24, lr=0.0001)
```

```python
%%time
tradingagent.test(100, min_accuracy=0.0,
    min_performance=0.0,
    verbose=True, full=False)
total reward= 486 | accuracy=0.447 | performance=0.662
CPU times: user 20.8 s, sys: 2.72 s, total: 23.6 s
Wall time: 20.3 s
```

```python
random_performances = tradingagent.performances ❶
```

```python
sum(random_performances) / len(random_performances) ❷
Out[37]: 0.7349392873819823
```

```python
plt.hist(random_performances, bins=50, color='b')
plt.xlabel('gross performance')
plt.ylabel('frequency');
```

- ❶ 存储随机DQL代理实现的性能
- ❷ 计算随机DQL代理的平均总性能

![](img/01065ef05b3a9e58bade4428417683bf_109_0.png)

图6-4. 测试性能直方图（随机FQL代理）

## 训练与评估

以下代码训练`TradingAgent`并相应地更新神经网络中的权重。代理学习到模拟时间序列平均而言是下降的，并采取更多空头头寸以从价格下跌中获利。这种方法产生了显著的正平均性能，说明了训练后的代理优于简单的随机代理。训练后的代理从未亏损。图6-5显示了与随机代理相比实现的性能直方图：

```python
%time tradingagent.learn(500)
episode= 500 | treward= 280.00 | max= 295.00
CPU times: user 58.3 s, sys: 7.56 s, total: 1min 5s
Wall time: 56.2 s
```

```python
%%time
tradingagent.test(50, min_accuracy=0.0,
                 min_performance=0.0,
                 verbose=True, full=False)
total reward= 486 | accuracy=0.549 | performance=1.582
CPU times: user 10.6 s, sys: 1.34 s, total: 11.9 s
Wall time: 10.4 s
```

```python
sum(tradingagent.performances) / len(tradingagent.performances)
Out[41]: 1.6505126231620155
```

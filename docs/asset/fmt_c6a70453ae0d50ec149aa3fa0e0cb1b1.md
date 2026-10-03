
# 深度 Q 学习

```
In [23]: class DQLAgent(DQLAgent):
             def learn(self, episodes):
                 for e in range(1, episodes + 1):
                     state, _ = self.env.reset()  
                     state = np.reshape(state, [1, 4])  
                     for f in range(1, 5000):
                         action = self.act(state)  
                         next_state, reward, done, trunc, _ = self.env.step(action)  
                         next_state = np.reshape(next_state, [1, 4])  
                         self.memory.append(
                             [state, action, next_state, reward, done])  
                         state = next_state  
                         if done or trunc:
                             self.trewards.append(f)  
                             self.max_treward = max(self.max_treward, f)  
                             templ = f'episode={e:4d} | treward={f:4d}'
                             templ += f' | max={self.max_treward:4d}'
                             print(templ, end='\r')
                             break
                     if len(self.memory) > self.batch_size:
                         self.replay()  
                 print()
```

![1](img/#ch02.html_co_deep_q_learning_CO7-1)

环境被重置。

![2](img/#ch02.html_co_deep_q_learning_CO7-2)

状态对象被重塑。^(5)

![3](img/#ch02.html_co_deep_q_learning_CO7-3)

根据当前状态，通过`.act()`方法选择一个动作。

![4](img/#ch02.html_co_deep_q_learning_CO7-4)

收集相关数据点用于回放。

![5](img/#ch02.html_co_deep_q_learning_CO7-7)

`state`变量更新为当前状态。

![6](img/#ch02.html_co_deep_q_learning_CO7-8)

一旦终止，收集总奖励。

![7](img/#ch02.html_co_deep_q_learning_CO7-9)

如有必要，更新最大总奖励。

![8](img/#ch02.html_co_deep_q_learning_CO7-10)

只要有足够的过去经验，就启动回放。

通过以下 Python 代码，该类得以完成。它实现了`.test()`方法，允许在不进行探索的情况下测试智能体。

```
In [24]: class DQLAgent(DQLAgent):
             def test(self, episodes):
                 for e in range(1, episodes + 1):
                     state, _ = self.env.reset()
                     state = np.reshape(state, [1, 4])
                     for f in range(1, 5001):
                         action = np.argmax(self.model.predict(state)[0])  
                         state, reward, done, trunc, _ = self.env.step(action)
                         state = np.reshape(state, [1, 4])
                         if done or trunc:
                             print(f, end=' ')
                             break
```

![1](img/#ch02.html_co_deep_q_learning_CO8-1)

在测试时，只选择根据最优策略的动作。

以完整`DQLAgent` Python 类形式呈现的 DQL 智能体可以与`CartPole`环境交互，以提高其玩游戏的能力——这通过所获得的奖励来衡量。

```
In [25]: agent = DQLAgent()

In [26]: %time agent.learn(1500)
         episode=1500 | treward= 224 | max= 500
         CPU times: user 1min 52s, sys: 21.7 s, total: 2min 14s
         Wall time: 1min 46s

In [27]: agent.epsilon
Out[27]: 0.09997053357470892

In [28]: agent.test(15)
         500 373 326 500 348 303 500 330 392 304 250 389 249 204 500
```

乍一看，很明显 DQL 智能体始终以巨大优势超越随机智能体。因此，运气不可能是其成功的原因。另一方面，如果没有额外的背景信息，我们无法判断该智能体是平庸的、良好的还是非常优秀的。

在`CartPole`环境的文档中，你会发现总奖励的阈值是 475。这意味着任何高于 475 的值都被认为是好的。默认情况下，环境在 500 步时被截断，这意味着达到该水平被认为是游戏的“成功”。然而，游戏可以玩超过 500 步/奖励，这可能会使 DQL 智能体的训练更有效率。

## Q-Learning 与监督学习

DQL 的核心是一个类似于监督学习中常用和常见的深度神经网络。在此背景下，这两种机器学习方法的主要区别是什么？

首先，两种方法的*目标*不同。关于 DQL，目标是学习一个*最优动作策略*，以最大化总奖励（或最小化总惩罚，例如）。另一方面，监督学习旨在学习特征和标签之间的*映射*。

其次，在 DQL 中，*数据*是通过交互以*顺序方式*生成的。数据的顺序通常很重要，就像国际象棋中的走法顺序很重要一样。在监督学习中，数据集通常以（专家）标记数据集的形式预先给出，而且顺序通常根本不重要。从这个意义上说，监督学习基于*一组给定的正确示例*，而 DQL 需要通过逐步交互来生成适当的数据集。

第三，在 DQL 中，*反馈通常是延迟的*，给定现在采取的动作。一个玩 DQL 游戏的智能体可能要等到很多步之后才知道当前动作是否最大化了奖励。然而，该算法通过回放和更新深度神经网络，确保延迟的反馈在时间上反向传播。在监督学习中，所有相关示例都预先存在，并且*立即反馈*可用，以判断算法是否正确地学习了特征和标签之间的映射。

总而言之，尽管深度神经网络（DNN）可能是深度 Q 学习（DQL）和监督学习的核心，但它们在目标、所使用的数据以及学习所依据的反馈方面存在根本性的差异。

## 结论

经济学和金融学中的决策问题多种多样。其中最重要的类型之一是动态规划。本章沿着不同的二元特征（如离散或连续的动作空间）对决策问题进行分类，并介绍了动态规划作为解决离散时间动态决策问题的重要算法。

深度 Q 学习基于一个简单的游戏——来自`gymnasium` Python 环境的`CartPole`——进行了形式化和说明。这方面的主要目标是说明与适合强化学习的环境进行基于 API 的交互，以及以独立 Python 类的形式实现一个 DQL 智能体。

下一章将开发一个简单的金融环境，模拟`CartPole`环境的行为，以便本章的 DQL 智能体可以学习玩一个金融预测游戏。

## 参考文献

本章引用的文章和书籍：

*   Duffie, Darrell (1988): *Security Markets: Stochastic Models*. Academic Press, Boston.

*   Duffie, Darrell (2001): *Dynamic Asset Pricing Theory*. 3rd ed., Princeton University Press, Princeton.

*   Li, Yuxi (2018): “Deep Reinforcement Learning: An Overview.” [*https://doi.org/10.48550/arXiv.1701.07274*](https://doi.org/10.48550/arXiv.1701.07274).

*   Sargent, Thomas and John Stucharski (2023): *Dynamic Programming*. [*https://dp.quantecon.org/*](https://dp.quantecon.org/).

*   Stucharski, John (2009): *Economic Dynamics—​Theory and Computation*. MIT Press, Cambridge and London.

*   Sundaram, Rangarajan (1996): *A First Course in Optimization Theory*. Cambridge University Press, Cambridge.

*   Watkins, Christopher (1989): *Learning from Delayed Rewards*. Ph.D. thesis, University of Cambridge.

*   Watkins, Christopher and Peter Dayan (1992): “Q-Learning.” *Machine Learning*, Vol. 8, 279-282.

^(1) 参见 DeepMind 的[博客文章](https://deepmind.com/blog/article/deep-reinforcement-learning)。

^(2) 例如，重复规则防止了无限期棋局的可能性。如果某个局面至少重复三次，玩家可以要求和棋。

^(3) 本节内容大致遵循 Sundaram (1996, ch. 11)。

^(4) `deque`对象类似于`list`对象，但只有最大元素数量限制。一旦达到上限并添加新元素，第一个元素就会被丢弃。从这个意义上说，它实现了一个“先进先出”的队列。在建模 DQL 智能体记忆的背景下，`deque`对象模拟了人脑对近期经历记忆更清晰的特点。这种方法也防止了使用基于可能更差策略的旧经历进行回放。

^(5) 这是 TensorFlow 在仅基于单个样本更新 DNN 时的技术要求。

# 第 3 章 金融 Q 学习

> 当今的算法交易程序相对简单，对人工智能的使用有限。这种情况肯定会改变。
>
> Murray Shanahan (2015)

上一章表明，DQL 智能体可以学会很好地玩`CartPole`游戏。那么金融应用呢？正如本章所示，该智能体也可以学会玩一个关于预测金融市场未来走势的金融游戏。为此，本章实现了一个模拟`CartPole`环境行为的金融环境，并基于此金融环境训练上一章的 DQL 智能体。

本章相当简短，但它说明了一个重要观点：在适当的环境下，DQL 可以应用于金融问题，其方式与应用于游戏和其他领域基本相同。“金融环境”逐步开发了模拟`CartPole`类行为的`Finance`类。“DQL 智能体”对“以 CartPole 为例”中的`DQLAgent`类进行了轻微调整。这些调整是为了反映新的背景。DQL 智能体可以学会预测未来的市场走势，其准确率显著高于 50%的基线准确率。“类比失效之处”最后讨论了与游戏环境（如`CartPole`游戏）相比，该建模方法和`Finance`类的主要问题。

## 金融环境

接下来要实现的金融环境的想法是一个预测游戏。该环境使用静态的历史金融时间序列数据来生成环境状态和 DQL 智能体需要预测的值。状态由四个浮点数给出，代表时间序列中最近的四个数据点——例如归一化的价格或收益率值。需要预测的值是 0 或 1。这里，0 表示金融时间序列值下降到较低水平（“市场下跌”），1 表示时间序列值上升到较高水平（“市场上涨”）。

首先，以下 Python 类实现了`env.action_space`对象的行为，用于生成随机动作。DQL 智能体在探索过程中依赖此功能：

```
In [1]: import os
        import random

In [2]: random.seed(100)
        os.environ['PYTHONHASHSEED'] = '0'

In [3]: class ActionSpace:
            def sample(self):
                return random.randint(0, 1)

In [4]: action_space = ActionSpace()

In [5]: [action_space.sample() for _ in range(10)]
Out[5]: [0, 1, 1, 0, 1, 1, 1, 0, 0, 0]
```

本章核心的`Finance`类实现了前述预测游戏的想法。它从定义重要参数和对象开始：

```
In [6]: import numpy as np
        import pandas as pd

In [7]: class Finance:
            url = 'https://certificate.tpq.io/rl4finance.csv'  
            def __init__(self, symbol, feature, min_accuracy=0.485, n_features=4):
                self.symbol = symbol  
                self.feature = feature  
                self.n_features = n_features  
                self.action_space = ActionSpace()  
                self.min_accuracy = min_accuracy  
                self._get_data()  
                self._prepare_data()  
            def _get_data(self):
                self.raw = pd.read_csv(self.url,
                        index_col=0, parse_dates=True) 
```

![1](img/#ch03.html_co_financial_q_learning_CO1-1)

要使用的数据集的 URL（可以替换）。

![2](img/#ch03.html_co_financial_q_learning_CO1-2)

用于预测游戏的时间序列的代码。

![3](img/#ch03.html_co_financial_q_learning_CO1-3)

用于定义环境状态的特征类型。

![4](img/#ch03.html_co_financial_q_learning_CO1-4)

提供给智能体的特征值数量。

![5](img/#ch03.html_co_financial_q_learning_CO1-5)

用于随机动作采样的`ActionSpace`对象。

![6](img/#ch03.html_co_financial_q_learning_CO1-6)

智能体继续进行预测游戏所需的最低预测准确率。

![7](img/#ch03.html_co_financial_q_learning_CO1-7)

从远程源检索金融时间序列数据。

![8](img/#ch03.html_co_financial_q_learning_CO1-8)

数据准备的方法调用。

本类中使用的数据集允许选择以下金融工具：

## DQL 代理

AAPL.O | 苹果股票

MSFT.O | 微软股票

INTC.O | 英特尔股票

AMZN.O | 亚马逊股票

GS.N   | 高盛股票

SPY    | SPDR 标普 500 ETF 信托

.SPX   | 标普 500 指数

.VIX   | VIX 波动率指数

EUR=   | 欧元/美元汇率

XAU=   | 黄金价格

GDX    | VanEck Vectors 黄金矿业 ETF

GLD    | SPDR 黄金信托

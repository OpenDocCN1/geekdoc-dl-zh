
![](img/cover.png)

# 金融强化学习

作者：Yves J. Hilpisch

版权所有 © 2025 Yves J. Hilpisch。保留所有权利。

印刷于美国。

由 O’Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly 图书可用于教育、商业或销售推广。大多数图书也提供在线版本（[`oreilly.com`](https://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 corporate@oreilly.com。

*   组稿编辑：Michelle Smith
*   开发编辑：Corbin Collins
*   制作编辑：Gregory Hyman
*   内页设计：David Futato
*   封面设计：Karen Montgomery
*   插图：Kate Dullea
*   2024 年 11 月：第一版

# 早期发布修订历史

*   2024-03-27：首次发布

发布详情请参见 [`www.oreilly.com/catalog/errata.csp?isbn=9781098169145`](https://www.oreilly.com/catalog/errata.csp?isbn=9781098169145)。

O’Reilly 标志是 O’Reilly Media, Inc. 的注册商标。*《金融强化学习》*、封面图片及相关商业外观是 O’Reilly Media, Inc. 的商标。

本书所表达的观点为作者个人观点，不代表出版商观点。尽管出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-16914-5

[LSI]

# 简要目录（*尚未最终确定*）

第 1 章：通过交互学习（已发布）

第 2 章：深度 Q 学习（已发布）

第 3 章：金融 Q 学习（已发布）

第 4 章：模拟数据（已发布）

第 5 章：生成数据（已发布）

*第 6 章：算法交易（未发布）*

*第 7 章：动态对冲（未发布）*

*第 8 章：动态资产配置（未发布）*

# 第一部分：基础

本书第一部分涵盖强化学习的基础知识并提供背景信息。共包含三章：

*   第 1 章 通过四个主要示例聚焦于通过交互学习：概率匹配、贝叶斯更新、强化学习（RL）和深度 Q 学习（DQL）。
*   第 2 章 介绍动态规划（DP）的概念，并讨论 DQL 作为求解 DP 问题近似解的一种方法。主要主题是通过采取一系列行动并迭代更新最优策略，推导出最大化给定目标函数的最优策略。DQL 基于`gymnasium` Python 包中的`CartPole`游戏进行说明。
*   第 3 章 开发了第一个金融环境，允许第 2 章中的 DQL 智能体学习一个金融预测游戏。尽管该环境在形式上复制了`CartPole`的应用程序编程接口（API），但它仍缺少一些成功应用 RL 的重要特征。

# 第 1 章：通过交互学习

> 当我们思考学习的本质时，通过与环境互动来学习的想法可能是我们首先想到的。
>
> Sutton and Barto (2018)

对于人类和动物来说，*学习*几乎和呼吸一样基础。它是一种持续发生且大多数时候是无意识的过程。学习有不同的形式。对于本书涵盖的主题而言，最重要的一种学习形式是基于*与环境互动*。

与环境互动为学习者——或下文的*智能体*——提供反馈，可用于更新其知识或精炼技能。在本书中，我们主要关注学习关于环境的可量化事实，例如下注获胜的几率或某个行动产生的奖励。

“贝叶斯学习”讨论了作为通过交互学习示例的贝叶斯学习。“强化学习”介绍了通过强化学习实现的人工智能突破。它还描述了强化学习的主要组成部分。“深度 Q 学习”解释了深度 Q 学习的两个主要特征，这是本书后续内容中最重要的算法。

## 贝叶斯学习

两个简单的例子可以说明通过与环境互动来学习：抛掷一枚有偏见的硬币和投掷一个有偏见的骰子。这些例子基于这样一个想法：一个智能体反复对有偏结果的赌博下注——并记住所有结果——可以逐次学习赌博的偏差，从而学习下注的最优策略。从这个意义上说，该想法利用了贝叶斯更新。贝叶斯定理和贝叶斯更新可以追溯到 18 世纪（参见 Bayes and Price (1763)）。Downey (2021) 中有关于贝叶斯统计的现代且基于 Python 的讨论。

### 抛掷有偏硬币

假设一个简单的游戏：对抛掷有偏硬币的结果下注。作为基准，首先考虑一枚无偏硬币的特殊情况。允许智能体免费对抛币结果下注。例如，一个智能体可能随机选择正面或反面下注。如果智能体获胜，奖励为 1 美元，否则没有奖励。智能体的目标是最大化总奖励。以下 Python 代码模拟了多个序列，每个序列包含 100 次下注：

```
In [1]: import numpy as np
        from numpy.random import default_rng
        rng = default_rng(seed=100)

In [2]: ssp = [1, 0]  

In [3]: asp = [1, 0]  

In [4]: def epoch():
            tr = 0
            for _ in range(100):
                a = rng.choice(asp)  
                s = rng.choice(ssp)  
                if a == s:
                    tr += 1  
            return tr

In [5]: rl = np.array([epoch() for _ in range(250)])  
        rl[:10]
Out[5]: array([56, 47, 48, 55, 55, 51, 54, 43, 55, 40])

In [6]: rl.mean()  
Out[6]: 49.968
```

![1](img/#ch01.html_co_the_basics_CO1-1)

状态空间，`1`代表正面，`0`代表反面。

![2](img/#ch01.html_co_the_basics_CO1-2)

动作空间，`1`代表押注正面，`0`代表押注反面。

![3](img/#ch01.html_co_the_basics_CO1-3)

随机下注。

![4](img/#ch01.html_co_the_basics_CO1-4)

随机抛币。

![5](img/#ch01.html_co_the_basics_CO1-5)

获胜下注的奖励。

![6](img/#ch01.html_co_the_basics_CO1-6)

多个下注序列的模拟。

![7](img/#ch01.html_co_the_basics_CO1-7)

平均总奖励。

在这个基准案例中，平均总奖励接近 50。仅押注正面或反面也可能达到相同的结果。

现在假设硬币是有偏的，80%的抛币结果为正面。仅押注正面，100 次下注的平均总奖励约为 80。仅押注反面，平均总奖励约为 20。那么随机下注策略呢？以下 Python 代码模拟了这种情况：




```
In [7]: ssp = [1, 1, 1, 1, 0]  

In [8]: asp = [1, 0]  

In [9]: def epoch():
            tr = 0
            for _ in range(100):
                a = rng.choice(asp)
                s = rng.choice(ssp)
                if a == s:
                    tr += 1
            return tr

In [10]: rl = np.array([epoch() for _ in range(250)])
         rl[:10]
Out[10]: array([53, 56, 40, 55, 53, 49, 43, 45, 50, 51])

In [11]: rl.mean()
Out[11]: 49.924
```

![1](img/#ch01.html_co_the_basics_CO2-1)

有偏的状态空间。

![2](img/#ch01.html_co_the_basics_CO2-2)

与之前相同的行为空间。

尽管硬币现在高度有偏，但随机投注策略的平均总奖励与基准情况大致相同。这听起来可能有违直觉。然而，预期胜率由 `0.8 ⋅ 0.5 + 0.2 ⋅ 0.5 = 0.5` 给出。换句话说，当押注正面时胜率为 80%，当押注反面时胜率为 20%。综合来看，平均总奖励与之前相同。因此，在没有学习的情况下，智能体无法利用这种偏差。

另一方面，学习型智能体可以通过基于其观察到的先前结果来制定投注策略，从而获得优势。为此，只需记录所有观察到的结果，并从所有先前结果的集合中随机选择即可。在这种情况下，偏差体现在智能体随机押注正面与反面的次数上。接下来的 Python 代码说明了这种简单的学习策略：

```
In [12]: ssp = [1, 1, 1, 1, 0]

In [13]: def epoch(n):
             tr = 0
             asp = [0, 1]  
             for _ in range(n):
                 a = rng.choice(asp)
                 s = rng.choice(ssp)
                 if a == s:
                     tr += 1
                 asp.append(s)  
             return tr

In [14]: rl = np.array([epoch(100) for _ in range(250)])
         rl[:10]
Out[14]: array([71, 65, 67, 69, 68, 72, 68, 68, 77, 73])

In [15]: rl.mean()
Out[15]: 66.78
```

![1](img/#ch01.html_co_the_basics_CO3-1)

初始行为空间。

![2](img/#ch01.html_co_the_basics_CO3-2)

根据观察到的结果更新行为空间。

通过记忆和学习，智能体实现了约 66.8 的平均总奖励——相比没有学习的随机策略有了显著提升。这接近于 `(0.8² + 0.2²) ⋅ 100 = 68` 的期望值。

这种策略虽然不是最优的，但在涉及人类的实验中经常被观察到——也许有些令人惊讶的是，在动物中也是如此。它被称为*概率匹配*。

## 概率匹配

Koehler 和 James (2014) 报告了分析概率匹配、效用最大化和其他类型决策策略的研究结果。^(1) 这些研究总共包括 1,557 名大学生。^(2) 研究人员发现，概率匹配是最常被选择的策略，或者与效用最大化策略并列第二。

研究人员还发现，效用最大化策略通常由“认知能力最强的参与者”选择。他们通过学术能力倾向测试（SAT）分数、数学经验综合分数和所修大学统计学课程数量来近似评估认知能力。

正如决策中常见的情况，人类可能需要正式的培训和经验，才能克服那些感觉自然的冲动和行为，以达到最优结果。

另一方面，智能体可以通过简单地押注从过去结果中得出的最可能结果来做得更好。以下 Python 代码实现了这种策略。

```
In [16]: from collections import Counter

In [17]: ssp = [1, 1, 1, 1, 0]

In [18]: def epoch(n):
             tr = 0
             asp = [0, 1]  
             for _ in range(n):
                 c = Counter(asp)  
                 a = c.most_common()[0][0]  
                 s = rng.choice(ssp)
                 if a == s:
                     tr += 1
                 asp.append(s)  
             return tr

In [19]: rl = np.array([epoch(100) for _ in range(250)])
         rl[:10]
Out[19]: array([81, 70, 74, 77, 82, 74, 81, 80, 77, 78])

In [20]: rl.mean()
Out[20]: 78.828
```

![1](img/#ch01.html_co_the_basics_CO4-1)

初始行为空间。

![2](img/#ch01.html_co_the_basics_CO4-2)

行为空间元素的频率。

![3](img/#ch01.html_co_the_basics_CO4-3)

选择频率最高的行为。

![4](img/#ch01.html_co_the_basics_CO4-4)

根据观察到的结果更新行为空间。

在这种情况下，赌徒实现了 78.5 的平均总奖励，接近 80 的理论最优值。在此背景下，这种策略似乎是最优的。

### 掷有偏骰子

再举一个例子，考虑一个有偏的骰子。对于这个骰子，结果“4”出现的概率是六面骰子其他任何数字的五倍。以下 Python 代码模拟了 600 次押注骰子结果的序列，其中正确的押注奖励 1 美元，否则没有奖励。

```
In [21]: ssp = [1, 2, 3, 4, 4, 4, 4, 4, 5, 6]  

In [22]: asp = [1, 2, 3, 4, 5, 6]  

In [23]: def epoch():
             tr = 0
             for _ in range(600):
                 a = rng.choice(asp)
                 s = rng.choice(ssp)
                 if a == s:
                     tr += 1
             return tr

In [24]: rl = np.array([epoch() for _ in range(250)])
         rl[:10]
Out[24]: array([ 92,  96, 106,  99,  96, 107, 101, 106,  92, 117])

In [25]: rl.mean()
Out[25]: 101.22
```

![1](img/#ch01.html_co_the_basics_CO5-1)

有偏的状态空间。

![2](img/#ch01.html_co_the_basics_CO5-2)

未知的行为空间。

没有学习的情况下，随机投注策略的平均总奖励约为 100。如果拥有关于有偏骰子的完美信息，智能体可以期望约 300 的平均总奖励，因为它将在 600 次押注中赢得约 50%。

通过概率匹配，智能体不会达到完美的结果——就像有偏硬币的情况一样。然而，如以下 Python 代码所示，智能体可以将平均总奖励提高 75% 以上：

```
In [26]: def epoch():
             tr = 0
             asp = [1, 2, 3, 4, 5, 6]  
             for _ in range(600):
                 a = rng.choice(asp)
                 s = rng.choice(ssp)
                 if a == s:
                     tr += 1
                 asp.append(s)  
             return tr

In [27]: rl = np.array([epoch() for _ in range(250)])
         rl[:10]
Out[27]: array([182, 174, 162, 157, 184, 167, 190, 208, 171, 153])

In [28]: rl.mean()
Out[28]: 176.296
```

![1](img/#ch01.html_co_the_basics_CO6-1)

初始行为空间。

![2](img/#ch01.html_co_the_basics_CO6-2)

更新行为空间。

平均总奖励增加到约 177，这与该策略的期望值 `(0.5² + 0.1² ⋅ 5) ⋅ 600 = 180` 相差不远。

与有偏硬币投掷游戏一样，智能体再次可以通过简单地选择更新后行为空间中频率最高的行为来做得更好，以下 Python 代码证实了这一点。299 的平均总奖励非常接近 300 的理论最大值：

```
In [29]: def epoch():
             tr = 0
             asp = [1, 2, 3, 4, 5, 6]  
             for _ in range(600):
                 c = Counter(asp)  
                 a = c.most_common()[0][0]  
                 s = rng.choice(ssp)
                 if a == s:
                     tr += 1
                 asp.append(s)  
             return tr

In [30]: rl = np.array([epoch() for _ in range(250)])
         rl[:10]
Out[30]: array([305, 288, 312, 306, 318, 302, 304, 311, 313, 281])

In [31]: rl.mean()
Out[31]: 297.204
```




![1](img/#ch01.html_co_the_basics_CO7-1)

初始动作空间。

![2](img/#ch01.html_co_the_basics_CO7-2)

动作空间元素的频率。

![3](img/#ch01.html_co_the_basics_CO7-3)

选择频率最高的动作。

![4](img/#ch01.html_co_the_basics_CO7-4)

根据观察到的结果更新动作空间。

### 贝叶斯更新

前几小节中的 Python 代码和模拟方法提供了一种简单的方式来实现智能体通过玩一个可能有偏的游戏进行学习。换句话说，通过与下注环境交互，智能体可以更新其对相关概率的估计。

因此，该过程可以解释为概率的*贝叶斯更新*——例如，用于找出一枚硬币的偏差。^(3) 以下讨论基于抛硬币游戏来阐述这一见解。

假设正面（`h`）的概率为 *P*(*h*) = *α*，则反面（`t`）的概率相应为 *P*(*t*) = 1 − *α*。假设硬币抛掷是独立同分布的（i.i.d），服从二项分布。假设一次实验得到 *f*[*h*] 次正面和 *f*[*t*] 次反面。在这种情况下，我们得到 *P*(*E*|*α*) = *α*^(*f*[*h*]) ⋅ (1 − *α*)^(*f*[*t*]) 作为实验得出假设观察结果的概率。*E* 代表观察到 *f*[*h*] 次正面和 *f*[*t*] 次反面的事件。

根据实验结果推导 *α* 适当值的一种方法是*最大似然估计*（MLE）。MLE 的目标是找到一个使 *P*(*E*|*α*) 最大化的值 *α*。需要解决的问题如下：

$$\begin{matrix} \alpha^{MLE} & = & {\underset{\alpha}{\arg\!\max}P\left( E \middle| \alpha \right)} \\ & = & {\underset{\alpha}{\arg\!\max}\ln P\left( E \middle| \alpha \right)} \\ & = & {\underset{\alpha}{\arg\!\max}\ln\left( \alpha^{f_{h}} \cdot (1 - \alpha)^{f_{t}} \right)} \\ & = & {\underset{\alpha}{\arg\!\max}f_{h}\ln\alpha + f_{t}\ln(1 - \alpha)} \end{matrix}$$

为此，通过对 *α* 求一阶导数并令其等于零来推导最优估计量：

$$\begin{matrix} {\frac{d}{d\alpha}P\left( E \middle| \alpha \right)} & = & 0 \\ {f_{h}\frac{d}{d\alpha}\ln\alpha + f_{t}\frac{d}{d\alpha}\ln(1 - \alpha)} & = & 0 \\ {\frac{f_{h}}{\alpha} - \frac{f_{t}}{1 - \alpha}} & = & 0 \end{matrix}$$

简单的推导得出以下最大似然估计量：

$$\alpha^{MLE} = \frac{f_{h}}{f_{h} + f_{t}}$$

*α*^(*M**L**E*) 是实验中正面次数占总抛掷次数的频率。这就是通过模拟方法，即通过智能体连续下注硬币抛掷结果并记住先前结果，逐次抛掷所学到的东西。

换句话说，智能体已经逐步地、逐次下注地实现了贝叶斯更新，在足够多次下注后，得到一个接近 *α*^(*M**L**E*) 的数值估计量 *α̂*，即 *α̂* ≈ *α*^(*M**L**E*)。

## 强化学习

强化学习（RL）是一种机器学习（ML）算法，它依赖于智能体与环境的交互。这一方面类似于智能体玩一个可能有偏的游戏并学习相关概率。然而，RL 算法更为通用和强大，因为智能体可以从高维输入中学习以完成复杂任务。

虽然学习模式——*交互*或*试错*——与其他 ML 方法不同，但目标却是相同的。Mitchell (1997) 将 ML 定义如下：

> 一个计算机程序被称为从经验 *E* 中学习，是针对某类任务 *T* 和性能度量 *P* 而言的，如果它在任务 *T* 上的性能（由 *P* 衡量）随着经验 *E* 而提高。

> 

> Mitchell (1997)

本节提供一些关于 RL 的通用背景，而下一章将介绍更多技术细节。Sutton 和 Barto (2018) 对 RL 方法和算法进行了全面概述。在高层次上，他们这样描述 RL：

> 强化学习是关于如何从交互中学习行为以实现目标。强化学习智能体及其环境在一系列离散的时间步长上进行交互。

## 强化学习

大多数关于 ML 的书籍都侧重于监督和无监督学习算法，但 RL 是最接近人类和动物学习方式的学习方法。即通过与环境的反复交互，并接收正面（强化）或负面（惩罚）反馈。这种序列化方法比从通常数量非常大的标记或未标记示例中同时学习更接近人类学习。

### 主要突破

在人工智能（AI）研究和实践中，过去十年中有两类算法经历了迅猛发展：*深度神经网络*（DNNs）和*强化学习*（RL）。^(4) 虽然 DNNs 在许多不同应用领域取得了成功，但它们在现代 RL 算法（如 *Q-learning*）中也扮演着不可或缺的角色。^(5)

Gerrish (2018) 的著作记述了近几十年来 AI 的几个主要成功故事——有时也包括失败。在几乎所有这些故事中，DNNs 都扮演着核心角色，而 RL 算法有时也是故事的核心部分。这些成功包括在超人水平上玩 Atari 2600 游戏、国际象棋和围棋。下文将对此进行讨论。

关于 RL，特别是 Q-learning，[DeepMind](https://deepmind.com) 公司取得了几项值得注意的突破。在 Mnih 等人 (2013) 和 Mnih 等人 (2015) 的报告中，该公司描述了一个所谓的深度 Q-learning（DQL）智能体如何通过与游戏 API 交互，学会在超人水平上玩 Atari 2600 游戏机^(6) 游戏。Bellemare 等人 (2013) 对这个用于训练 RL 智能体的流行 API 进行了概述。

虽然掌握 Atari 游戏对 RL 智能体来说令人印象深刻，并受到 AI 研究者和复古游戏玩家社区的共同庆祝，但关于流行棋盘游戏（如围棋和国际象棋）的突破获得了最高的公众关注和钦佩。

2014 年，研究员兼哲学家 Nick Bostrom 在他的畅销书《超级智能》中预测，AI 研究人员可能还需要 10 年时间才能开发出在超人水平上玩围棋的 AI 智能体：

> 近年来，围棋程序的改进速度约为每年 1 段。如果这种改进速度持续下去，它们可能在大约十年内击败人类世界冠军。

然而，DeepMind 的研究人员成功地利用了为玩 Atari 游戏而开发的 DQL 技术，并提出了一个名为 AlphaGo 的 DQL 智能体，该智能体于 2015 年首次击败了欧洲围棋冠军，随后在 2016 年初甚至击败了世界冠军。^(7) 详细信息记录在 Silver 等人 (2017) 中。他们总结道：

> 人工智能的一个长期目标是开发一种算法，能够从零开始学习，在具有挑战性的领域达到超人水平。最近，AlphaGo 成为第一个在围棋游戏中击败世界冠军的程序。AlphaGo 中的树搜索使用深度神经网络来评估局面和选择走法。这些神经网络通过监督学习（从人类专家走法中学习）和强化学习（从自我对弈中学习）进行训练。



DeepMind 成功地将 AlphaGo 的方法（主要依赖 DQL 智能体通过大量自我对弈来学习）推广到了国际象棋和将棋这两种棋类游戏。DeepMind 将这种通用智能体命名为 AlphaZero。AlphaZero 最令人印象深刻的地方在于，仅需几小时的自我对弈训练，它不仅能达到超人类水平，还能超越任何其他计算机引擎，例如[Stockfish](https://stockfishchess.org/)。Silver 等人（2018）的论文提供了详细信息并总结道：

> 在本文中，我们将这种方法推广为一个单一的 AlphaZero 算法，该算法能在许多具有挑战性的游戏中达到超人类水平。从随机对弈开始，除了游戏规则外不提供任何领域知识，AlphaZero 令人信服地击败了国际象棋和将棋（日本象棋）以及围棋的世界冠军程序。

该论文还提供了以下训练时长：

> 国际象棋训练持续了约 9 小时，将棋约 12 小时，围棋约 13 天……​

AlphaZero 在国际象棋上对 Stockfish 的统治力，不仅因其短暂的训练时间而引人注目，也因其每秒仅评估少得多的棋局位置而令人惊叹：

> AlphaZero 在国际象棋和将棋中每秒仅搜索 60,000 个位置，而 Stockfish 则搜索 6000 万个……​

人们倾向于将此归因于 AlphaZero 获得了某种形式的战术和战略智能，而 Stockfish 则主要依赖暴力计算。

## 强化学习与深度学习

本小节概述的 AI 突破依赖于强化学习（RL）和深度学习（DL）的结合。虽然 DL 可以应用于许多场景，例如标准的监督和无监督学习情况，而无需 RL，但 RL 在当今通常只能借助 DL 和深度神经网络（DNNs）来应用。

### 主要构建模块

要精确指出为什么 DQL 算法在许多计算机科学家和 AI 研究人员几十年来都难以攻克的领域如此成功，并非易事。然而，描述 RL 和 DQL 算法的主要构建模块则相对直接。

它通常始于一个*环境*。这可以是一个玩 Atari 游戏的 API，一个下国际象棋的环境，或一个用于室内或室外地图导航的环境。如今，有许多这样的环境可用于高效地入门 RL。其中最受欢迎的之一是 Gymnasium 环境。^(8) 在[Github](https://github.com/Farama-Foundation/Gymnasium)页面上，你可以读到：

> Gymnasium 是一个开源的 Python 库，用于开发和比较强化学习算法，它提供了一个标准 API 用于学习算法和环境之间的通信，以及一套符合该 API 的标准环境。

在任何给定时刻，环境都由一个*状态*来表征。状态总结了智能体在与环境交互时作为输入接收的所有相关信息，有时也包括无关信息。就国际象棋而言，包含所有相关棋子的棋盘局面就代表了这样一个状态。有时需要额外的输入，例如是否已经易手。对于 Atari 游戏，屏幕的像素和当前得分可以代表环境的状态。

在此上下文中，*智能体*包含了 RL 算法中与环境交互并从这些交互中学习的所有元素。在 Atari 游戏的上下文中，智能体可能代表一个玩游戏的玩家。在国际象棋的上下文中，它可以是执白或执黑的玩家。

智能体可以从一个通常有限的允许动作集合中选择一个*动作*。在 Atari 游戏中，向左或向右移动可能是允许的动作。在国际象棋中，规则集规定了允许动作的数量和类型。

给定智能体的动作，环境的状态会更新。这样一次更新通常称为一个*步*。步的概念足够通用，可以涵盖两个步之间异构和同构的时间间隔。例如，在 Atari 游戏中，通过相当短的、同构的时间间隔（“游戏时钟”）来模拟与游戏环境的实时交互，而国际象棋选手在决定下一步棋（采取下一个动作）所需的时间上则相当灵活。

根据智能体选择的动作，会获得一个*奖励*或*惩罚*。对于 Atari 游戏，得分是典型的奖励。在国际象棋中，情况往往更为微妙，因为必须对当前棋盘局面进行评估。评估的改善代表奖励，而评估的恶化则代表惩罚。

在 RL 中，假设智能体最大化一个*目标函数*。对于 Atari 游戏，这可以简单地是获得的分数，即游戏过程中收集的分数总和。换句话说，就是追求新的“最高分”。在下国际象棋时，目标是将对手将死，这可以用棋盘局面的无限评估分数来表示。

*策略*定义了智能体在给定环境的特定状态下采取哪个动作。这是通过为所有可能的状态和动作组合分配值——技术上是浮点数——来实现的。然后，通过查找当前状态和可能动作集合中可能的最高值来选择最优动作。给定 Atari 游戏中的某个状态（由构成当前场景的所有像素表示），策略可能指定智能体选择“向右移动”作为最优动作。在国际象棋中，给定一个特定的棋盘局面，策略可能指定将白王从 c1 移动到 b1。

一个*回合*是从环境的初始状态到成功达成或观察到失败的一系列步骤的集合。在 Atari 游戏中，这意味着从游戏开始到智能体失去所有“生命”——或者可能达到了游戏的最终目标。在国际象棋中，一个回合代表一整局游戏，直到分出胜负或和棋。

总之，RL 算法具有以下构建模块：

*   环境

*   状态

*   智能体

*   动作

*   步

*   奖励

*   目标

*   策略

*   回合

## 环境建模

那句著名的引言“事情应该尽可能简单，但不能过于简单”，通常归功于阿尔伯特·爱因斯坦，可以作为设计强化学习环境及其 API 的指导原则。就像在科学模型的背景下一样，环境应该捕捉其要涵盖现象的所有相关方面，并摒弃那些无关紧要的方面。有时，基于这种方法可以做出巨大的简化。而在其他时候，环境必须代表手头的完整问题。例如，下国际象棋时，包含所有棋子的完整棋盘局面是相关的。

## 深度 Q 学习

所谓的深度 Q 学习（DQL）算法有何特点？首先，QL 是 RL 的一种特殊形式。从这个意义上说，RL 算法的所有主要构建模块也适用于 QL 算法。DQL 算法有两个具体特点。

首先，DQL 算法评估智能体动作的*即时*奖励和*延迟*奖励。延迟奖励是通过评估采取该动作后展开的状态来估计的。对展开状态的评估是在假设未来所有动作都将被最优选择的前提下进行的。



在国际象棋中，显然仅仅评估下一步棋是远远不够的。更必要的是向前看几步，并评估可能随之产生的不同选择。一般来说，国际象棋新手很难向前看两三步。而另一方面，国际象棋特级大师可以向前看多达 20 到 30 步，正如一些人所主张的那样。^(9)

其次，DQL 算法使用深度神经网络来近似、学习和更新最优策略。对于强化学习中大多数有趣的环境，状态和可能动作到价值的映射过于复杂，无法通过表格或数学函数等方式明确建模。深度神经网络以其出色的近似能力而闻名，并提供了所需的全部灵活性，以适应环境可能传递给 DQL 智能体的几乎任何类型的状态。

再次以国际象棋为例，据估计，包括非法走法在内，有超过 10¹⁰⁰种可能的走法。相比之下，宇宙中原子数量的估计值为 10⁸⁰。仅考虑合法走法，也有大约 10⁴⁰种可能的走法，这仍然是一个相当大的数字：

```
In [32]: cm = 10 ** 40
         print(f'{cm:,}')
         10,000,000,000,000,000,000,000,000,000,000,000,000,000
```

这表明，在几乎所有有趣的强化学习案例中，只有对最优策略进行*近似*才是可行的。

## 结论

本章重点讨论*通过与环境互动进行学习*。这是一种在人类和动物身上都能观察到的自然现象。简单的例子展示了一个智能体如何通过反复押注赌博结果来学习概率，从而实现贝叶斯更新。对于本书而言，强化学习算法是最重要的。本章讨论了与强化学习及其构建模块相关的突破。DQL 作为一种特殊的强化学习算法，其特点在于不仅考虑即时奖励，还考虑采取行动带来的延迟奖励。此外，最优策略通常由深度神经网络近似。后续章节将更详细地介绍 DQL 算法并广泛使用它。

## 参考文献

本章引用的文章和书籍：

*   Bayes, Thomas and Richard Price (1763): “An Essay towards Solving a Problem in the Doctrine of Chances. By the Late Rev. Mr. Bayes, F.R.S. Communicated by Mr. Price, in a Letter to John Canton, A.M. F.R.S” *Philosophical Transactions of the Royal Society of London*, Vol. 53, 370–418.

*   Bellemare, Marc et al. (2013): “The Arcade Learning Environment: An Evaluation Platform for General Agents.” *Journal of Artificial Intelligence Research*, Vol. 47, 253–279.

*   Bostrom, Nick (2014): *Superintelligence—​Paths, Dangers, Strategies*. Oxford University Press, Oxford.

*   Downey, Allen (2021): *Think Bayes*. 2nd. ed., O’Reilly Media, Sebastopol.

*   Gerrish, Sean (2018): *How Smart Machines Think*. MIT Press, Cambridge.

*   Goodfellow, Ian, Yoshua Bengio, and Aaron Courville (2016): *Deep Learning*. MIT Press, Cambridge, [*http://deeplearningbook.org*](http://deeplearningbook.org).

*   Hanel, Paul, Katia Vione (2016): “Do Student Samples Provide an Accurate Estimate of the General Public?” PLoS ONE, Vol. 11, No. 12.

*   Mitchell, Tom (1997): *Machine Learning*. McGraw-Hill, New York.

*   Mnih, Volodymyr et al. (2013): “Playing Atari with Deep Reinforcement Learning” [*https://doi.org/10.48550/arXiv.1312.5602*](https://doi.org/10.48550/arXiv.1312.5602).

*   Mnih, Volodymyr et al. (2015): “Human-Level Control through Deep Reinforcement Learning” *Nature*, Vol. 518, 529–533.

*   Rachev, Svetlozar et al. (2008): *Bayesian Methods in Finance*. John Wiley & Sons, Hoboken.

*   Silver, David et al. (2017): “Mastering the Game of Go without Human Knowledge.” *Nature*, Vol. 550, 354–359.

*   Silver, David et al. (2018): “A General Reinforcement Learning Algorithm that Masters Chess, Shogi and Go through Self-Play”. *Science*, Vol. 362, Issue 6419, 1140-1144.

*   Sutton, Richard and Andrew Barto (2018): *Reinforcement Learning: An Introduction*. 2nd ed., The MIT Press, Cambridge and London.

*   Watkins, Christopher (1989): *Learning from Delayed Rewards*. Ph.D. thesis, University of Cambridge.

*   Watkins, Christopher and Peter Dayan (1992): “Q-Learning.” *Machine Learning*, Vol. 8, 279-282.

*   West, Richard and Keith Stanovich (2003): “Is Probability Matching Smart? Associations Between Probabilistic Choices and Cognitive Ability.” *Memory & Cognition*, Vol. 31, No. 2, 243-251.

^(1) 效用最大化是一个经济学原理，它描述了智能体在给定其偏好、约束（如收入或预算）和可用选项的情况下，选择最佳可用选项以实现最高满意度或效用的过程。

^(2) 现代心理学更像是一门特别关注大学生而非普遍人类的学科。例如，Hanel 和 Vione (2016) 得出结论：“总之，我们的结果表明，从学生推广到普通公众可能存在问题……，因为学生与普通公众的差异大多是随机的。”

^(3) 关于金融中贝叶斯方法的全面概述，请参阅 Rachev 等人 (2008)。

^(4) Goodfellow 等人 (2016) 的著作对深度神经网络进行了全面论述。

^(5) 例如，参见 Watkins (1989) 和 Watkins 与 Dayan (1992) 的开创性著作。

^(6) 有关该游戏机的详细历史，请参阅 [Wikipedia 文章](https://en.wikipedia.org/wiki/Atari_2600)。

^(7) 公众对这一成就的兴趣，例如体现在关于 AlphaGo 的 [YouTube 纪录片](https://youtu.be/WXuK6gekU1Y) 截至 2023 年 11 月已超过 3400 万次的观看量上。

^(8) Gymnasium 项目是 OpenAI 原始 Gym 项目的一个分支，后者已停止支持和维护。

^(9) 这当然取决于当前的棋盘局面。开局、中局和残局之间存在差异。

# 第 2 章. 深度 Q 学习

> 像人类一样，我们的智能体通过自主学习来实现成功的策略，从而获得最大的长期回报。这种仅通过奖励或惩罚进行试错学习的范式被称为强化学习 (RL)。^(1)
>
> DeepMind (2016)

上一章介绍了深度 Q 学习 (DQL) 作为人工智能 (AI) 中通过与环境互动进行学习的主要算法。本章提供了关于 DQL 算法的更多细节。它使用 `gymnasium` [Python 包](https://github.com/Farama-Foundation/Gymnasium) 中的 `CartPole` 环境来说明与游戏环境的基于 API 的交互。它还将 DQL 智能体实现为一个独立的 Python 类，作为后续应用于金融环境的 DQL 智能体的蓝图。

然而，在将重点转向 DQL 之前，本章讨论了经济学和金融学中的一般决策问题。动态规划被引入作为动态决策问题的解决方案机制。这为 DQL 算法的应用提供了背景，因为它们可以被视为动态规划问题的近似解。




"决策问题"根据不同的特征对经济学和金融学中的决策问题进行分类。"动态规划"聚焦于一种特殊的决策问题，即所谓的有限期马尔可夫动态规划问题。"Q-Learning"概述了 Q 学习的主要元素，并解释了深度神经网络在此背景下的作用。最后，"以 CartPole 为例"通过使用`CartPole`游戏 API 和一个实现为 Python 类的 DQL 智能体，阐述了一个 DQL 的设置。

## 决策问题

在经济学和金融学中，*优化*及相关技术扮演着核心角色。几乎可以说，金融无非就是将优化技术系统性地应用于金融领域中出现的问题。金融中的优化问题可以区分为不同类型。主要的区分标准如下：

离散与连续动作空间

通过优化选择的数量或动作可以来自一组有限的、离散的选项（*最优选择*），也可以来自一组无限的、连续的选项（*最优控制*）。

静态与动态问题

有些问题是一次性的优化问题——这些通常被称为*静态*问题。其他问题的特点是随时间推移的一系列通常数量庞大的、相互关联的优化问题——这些被称为*动态*问题。

有限与无限期界

动态优化问题可以有*有限*或*无限*的期界。下棋通常具有有限期界。^(2) 为一个家族多代人进行的遗产规划可以被视为一个具有无限期界的决策问题。气候政策可能是另一个例子。

离散与连续时间

一些动态问题只需要在不同时间点进行*离散决策*和优化。下棋又是一个很好的例子。其他动态问题则需要*连续决策*和优化。驾驶汽车或驾驶飞机就是司机或飞行员需要持续确保做出适当决策的例子。

鉴于第 1 章中讨论的例子，对一枚有偏硬币的结果下注是一个具有离散动作空间的静态问题。尽管这样的下注可以重复多次，但最优下注策略与之前的下注以及下一次下注无关。另一方面，下棋是一个动态问题——具有有限期界——因为玩家需要做出一系列相互依赖的最优决策。当前的棋盘位置取决于玩家（和对手）之前的走法。未来的走法选项（动作空间）取决于玩家当前选择的走法。

总之，由于两种情况下的动作空间都是有限的，硬币下注是一个离散的静态优化问题，而下棋则是一个具有有限期界的离散动态优化问题。

## 动态规划

一种重要的动态优化问题是*有限期马尔可夫动态规划问题*（FHMDP）。一个 FHMDP 可以由以下元组形式化描述^(3)：

{*S*, *A*, *T*, (*r*[*t*], *f*[*t*], *Φ*[*t*])[*t* = 0]^(*T*)}

*S*是问题的*状态空间*，其通用元素为*s*。*A*是问题的*动作空间*，其通用元素为*a*。*T*是一个正整数，代表问题的*有限期界*。

对于每个需要选择动作的时间点，*t* ∈ {0, 1, ⋯, *T*}，有两个相关的函数和一个相关的关系。*奖励函数*将状态和动作映射到一个实数值的奖励。如果一个智能体在时间*t*处于状态*s*[*t*]时选择动作*a*[*t*]，他们将获得奖励*r*[*t*]：

*r*[*t*] : *S* × *A* → ℝ

*转移函数*将状态和动作映射到另一个状态。该函数模拟了在采取动作*a*[*t*]时，从状态*s*[*t*]到状态*s*[*t* + 1]的步骤：

*f*[*t*] : *S* × *A* → *S*

最后，*可行动作关系*将状态映射到可行的动作。给定一个状态*s*[*t*]，该关系定义了该状态的所有可行动作{*a*[*t*]¹, *a*[*t*]², ⋯}：

*Φ*[*t*] : *S* → *P*(*A*)

智能体的目标是选择一个在每个时间点采取动作的计划，以最大化模型期界内各期奖励之和。换句话说，智能体需要解决以下优化问题：

$$\max\limits_{a_{t},t \in {\{ 0,1,\cdots,T\}}}\sum\limits_{t = 1}^{T}r_{t}\left( s_{t},a_{t} \right)$$

约束条件为

$$\left\{ \begin{array}{llc} s_{0} & = & {s \in S} \\ s_{t} & = & {f_{t - 1}\left( s_{t - 1},a_{t - 1} \right),t = 1,\cdots,T} \\ a_{t} & \in & {\Phi_{t}\left( s_{t} \right),t = 1,\cdots,T} \end{array} \right.$$

在此上下文中，*马尔可夫*意味着什么？它意味着转移函数仅依赖于当前状态和当前采取的动作，而*不*依赖于所有状态和动作的完整历史。形式上，以下等式成立。

*s*[*t*] = *f**t* − 1 = *f**t* − 1

在此上下文中，还需要区分转移函数是*确定性*还是*随机性*的 FHMDP 问题。对于国际象棋，很明显转移函数是确定性的。另一方面，典型的电脑游戏和赌场提供的所有游戏通常都具有随机元素，因此具有随机转移函数。如果转移函数是随机的，通常称为*随机动态规划*。

马尔可夫*策略* *σ*是一个应急计划，它指定了在观察到状态*s*时应采取哪个动作*a*。对于 FHMDP，这意味着*σ* : *S* → *A*，且*σ**t* ∈ *Φ**t*。这给出了所有*可行策略*的集合，*σ* ∈ *Σ*。

一个可行策略*σ*的*总奖励*表示为

$$W\left( s_{0},\sigma \right) = \sum\limits_{t = 1}^{T}r_{t}\left( s_{t},\sigma_{t} \right)$$

*值函数* *V* : *S* → ℝ则定义为所有可行策略总奖励的上确界：

$$V\left( s_{0} \right) = \sup\limits_{\sigma \in \Sigma}W\left( s_{0},\sigma \right)$$

对于一个最优策略*σ*^*，必须满足以下条件：

*W*(*s*[0], *σ*^*) = *V*(*s*[0]), *s*[0] ∈ *S*

因此，面临 FHMDP 的智能体的问题也可以被解释为寻找具有上述特征的最优策略。如果存在一个最优策略*σ*^*，可以证明值函数通常满足所谓的*贝尔曼方程*：

$$V_{t}\left( s_{t} \right) = \max\limits_{a \in \Phi_{t}{(s_{t})}}\left( {r_{t}\left( s_{t},a \right) + V_{t + 1}\left( {f_{t}\left( s_{t},a \right)} \right)} \right)$$

换句话说，一个涉及对潜在数量无限大的可行动作组合进行同时优化的动态决策问题，可以分解为一系列静态的、单步的优化问题。例如，Duffie (1988, 182) 总结道：

> 在多期优化问题中，选择所有时期动作的问题可以分解为一系列单期问题。在每个时期，只需选择一个动作，使该时期的奖励与下一期重新开始问题的价值之和最大化。

在经典和现代经济金融理论中，可以找到大量的 FHMDP 问题，例如：

*   随时间推移的最优增长，

*   随时间推移的最优消费-储蓄，

*   随时间推移的最优投资组合配置，

*   期权和衍生品的动态对冲，或

*   算法交易中的最优执行策略。




通常，这些问题需要被建模为具有*随机*转移函数的 FHMDP 问题。这是因为大多数金融量，如商品价格、利率、股票价格，都是不确定且随机的。

特别是，当动态规划涉及连续时间建模和随机转移函数时——这在经济学和金融学中很常见——数学要求相当高。它们涉及，除其他外，度量空间分析、测度论概率和随机微积分。关于马尔可夫金融模型中随机动态规划的入门，可参考 Duffie (1988)关于离散时间情况的著作，以及 Duffie (2001)关于连续时间情况的著作。关于确定性和随机动态规划所需数学技术的全面综述及许多经济学示例，请参阅 Stucharski (2009)的著作。Sargent 和 Stucharski (2023)的著作也涵盖了动态规划，并附有 Julia 和 Python 代码示例。

## Q-Learning

即使运用最复杂的数学技术，经济学、金融学和其他领域的许多有趣 FHMDP 问题也无法解析求解。在这种情况下，能够近似最优解的数值方法通常是唯一可行的选择。这些数值方法中包括*Q-learning* (QL)，这是一种主要的强化学习（RL）技术（另见"Deep Q-Learning"）。

Watkins (1989)和 Watkins 与 Dayan (1992)是关于现代 QL 的开创性著作。Watkins (1989)在其博士论文开头写道：

> 本论文将提出一种从奖励和惩罚中学习的通用计算方法，该方法可应用于动物学习研究的广泛场景，以及许多其他类型的学习问题。

在 Watkins 和 Dayan (1992)中，作者这样描述该算法：

> Q-learning (Watkins, 1989)是一种无模型强化学习形式。它也可以被视为一种异步动态规划（DP）方法。它使智能体能够通过体验行动的后果，学习在马尔可夫域中采取最优行动，而无需构建域的映射。……​

> 

> [一]个智能体在特定状态下尝试一个行动，并根据其获得的即时奖励或惩罚以及对其所到达状态价值的估计来评估其后果。通过在所有状态下反复尝试所有行动，它学习哪些行动在长期折扣奖励的评判下总体上是最好的。Q-learning 是一种原始的（Watkins, 1989）学习形式，但正因如此，它可以作为更复杂装置的基础。

考虑一个如上一节所述的 FHMDP。

`{*S*, *A*, *T*, (*r*[*t*], *f*[*t*], *Φ*[*t*])[*t* = 0]^(*T*)}]`

在此上下文中，QL 中的*Q*代表一个动作策略，它为每个状态`s[t] ∈ S`和可行动作`a[t] ∈ A`分配一个数值。该数值由执行动作`a[t]`的即时奖励和折扣延迟奖励组成——给定在后续状态中采取的最优动作`a[t + 1]^*`。形式上，可以写成（注意与奖励函数的相似性）：

`Q : S × A → ℝ`

那么，令`γ ∈ (0, 1]`为折扣因子，*Q*具有以下函数形式：

$$Q\left( {s_{t},a_{t}} \right) = r_{t}\left( {s_{t},a_{t}} \right) + \gamma \cdot \max\limits_{a}Q\left( {s_{t + 1},a} \right)$$

通常，最优动作策略*Q*无法以解析形式指定，即无法以表格或数学函数的形式给出。因此，QL 通常依赖于最优策略*Q*的近似表示。

如果使用深度神经网络（DNN）进行表示，通常称之为*deep Q-learning* (DQL)。在某种程度上，在 DQL 中使用 DNN 可能显得有些随意。然而，存在强有力的数学结果——例如*通用近似定理*——表明了 DNN 强大的近似能力。[Wikipedia](https://en.wikipedia.org/wiki/Universal_approximation_theorem)在此上下文中总结道：

> 在人工神经网络的数学理论中，通用近似定理指出，一个具有单个隐藏层且包含有限数量神经元的前馈网络可以近似连续函数……​ 因此，该定理表明，简单的神经网络在给定适当参数时可以表示各种有趣的函数；然而，它并未涉及这些参数的算法可学习性。

与一般的 RL 一样，QL 基于智能体与环境的交互，并通过奖励和惩罚从随之而来的经验中学习。QL 智能体基于两个不同的原则采取行动：

利用

这指的是 QL 智能体在当前最优策略*Q*下采取的行动。

探索

这指的是 QL 智能体采取的随机行动。目的是探索当前最优策略规定之外的随机行动及其相关价值。

通常，QL 智能体应遵循`ϵ-greedy`策略。在这方面，参数`ϵ`定义了智能体依赖探索与利用的比例。在 QL 智能体的训练过程中，`ϵ`通常被假定随着训练单元数量的增加而减少。

在 DQL 中，策略*Q*——即 DNN——通过所谓的*经验回放*定期更新。对于回放，智能体必须存储过去的经验（状态、行动、奖励、下一状态等），并通常使用来自记忆经验的相对较小的批次来重新训练 DNN。在极限情况下——这是想法和“希望”——DNN 能足够好地近似问题的最优策略。在大多数情况下，最优策略根本无法实现，因为手头的问题过于复杂——就像国际象棋有 10⁴⁰种可能的走法一样。

## 用于近似的 DNN

在 Q-learning 智能体中使用 DNN 并非随意。最优动作策略*Q*的表示（近似）通常是一项艰巨的任务。DNN 具有强大的近似能力，这解释了它们为何经常被用作 Q-learning 智能体的“大脑”。

## CartPole 示例

Python 的`gymnasium`包提供了几个适合训练 RL 智能体的环境（API）。`CartPole`是一个相对简单的游戏，要求智能体通过向左或向右推动小车来平衡小车上的杆子。本节说明该游戏的 API（即环境），并展示如何在 Python 中实现一个能够学会完美玩游戏的 DQL 智能体。

### 游戏环境

`gymnasium`包的安装如下：

```
pip install gymnasium
```

关于`CartPole`游戏的详细信息，请参见*[`gymnasium.farama.org`](https://gymnasium.farama.org/environments/classic_control/cart_pole/)*。第一步是创建一个环境对象：

```
In [1]: import gymnasium as gym

In [2]: env = gym.make('CartPole-v1')
```

该对象允许通过简单的方法调用进行交互。例如，它允许我们查看有多少可行的动作（*动作空间*），采样随机动作，或获取有关状态描述（*观察空间*）的更多信息：

```
In [3]: env.action_space
Out[3]: Discrete(2)

In [4]: env.action_space.n  
Out[4]: 2

In [5]: [env.action_space.sample() for _ in range(10)]  
Out[5]: [1, 0, 1, 0, 0, 0, 0, 0, 0, 0]

In [6]: env.observation_space
Out[6]: Box([-4.8000002e+00 -3.4028235e+38 -4.1887903e-01 -3.4028235e+38],
         [4.8000002e+00 3.4028235e+38 4.1887903e-01 3.4028235e+38], (4,),
         float32)

In [7]: env.observation_space.shape  
Out[7]: (4,)
```

![1](img/#ch02.html_co_deep_q_learning_CO1-1)



存在两个可能的动作：`0` 和 `1`。

![2](img/#ch02.html_co_deep_q_learning_CO1-3)

状态由四个参数描述。

环境允许智能体执行以下两个动作之一：

*   `0`：将小车向左推。

*   `1`：将小车向右推。

环境通过四个物理参数来建模游戏状态：

1.  小车位置

2.  小车速度

3.  杆角度

4.  杆角速度

图 2-1 展示了 `CartPole` 游戏状态的可视化表示。

![cartpole game](img/cartpole_game.png)

###### 图 2-1. CartPole 游戏

要开始游戏，首先需要重置环境，默认会得到一个随机的初始状态。每个动作都会使环境向前推进到下一个状态：

```
In [8]: env.reset(seed=100)  
        # cart position, cart velocity, pole angle, pole angular velocity
Out[8]: (array([ 0.03349816,  0.0096554 , -0.02111368, -0.04570484],
         dtype=float32),
         {})

In [9]: env.step(0)  
Out[9]: (array([ 0.03369127, -0.18515752, -0.02202777,  0.24024247],
         dtype=float32),
         1.0,
         False,
         False,
         {})

In [10]: env.step(1)  
Out[10]: (array([ 0.02998812,  0.01027205, -0.01722292, -0.05930644],
          dtype=float32),
          1.0,
          False,
          False,
          {})
```

![1](img/#ch02.html_co_deep_q_learning_CO2-1)

重置环境，使用 `seed` 值作为随机数生成器的种子。

![2](img/#ch02.html_co_deep_q_learning_CO2-2)

通过执行两个动作之一，使环境向前推进一步。

返回的元组包含以下数据：

*   新状态

*   奖励

*   终止标志

*   截断标志

*   附加数据

游戏可以一直进行，直到“终止标志”返回 `True`。每一步，智能体都会获得 1 的奖励。步数越多，总奖励越高。强化学习智能体的目标是最大化总奖励，或者达到某个最小奖励值，例如。

### 随机智能体

实现一个只执行随机动作的智能体非常简单。不能指望该智能体平均能获得很高的总奖励。然而，偶尔这样的智能体可能会走运。

以下 Python 代码实现了一个随机智能体，并收集了大量游戏的结果：

```
In [11]: class RandomAgent:
             def __init__(self):
                 self.env = gym.make('CartPole-v1')
             def play(self, episodes=1):
                 self.trewards = list()
                 for e in range(episodes):
                     self.env.reset()
                     for step in range(1, 100):
                         a = self.env.action_space.sample()
                         state, reward, done, trunc, info = self.env.step(a)
                         if done:
                             self.trewards.append(step)
                             break

In [12]: ra = RandomAgent()

In [13]: ra.play(15)

In [14]: ra.trewards
Out[14]: [18, 28, 17, 25, 16, 41, 21, 19, 22, 9, 11, 13, 15, 14, 11]

In [15]: round(sum(ra.trewards) / len(ra.trewards), 2)  
Out[15]: 18.67
```

![1](img/#ch02.html_co_deep_q_learning_CO3-1)

随机智能体的平均奖励。

结果表明，随机智能体存活时间并不长。总奖励可能略高于 20 或低于 20。在极少数情况下，可能会观察到相对较高的总奖励——例如接近 50（称为 *幸运一击*）。

### DQL 智能体

本小节将分步实现一个 DQL 智能体。这有助于更详细地讨论构成智能体的各个元素。这种方法似乎是合理的，因为这个 DQL 智能体将作为应用于金融问题的 DQL 智能体的蓝图。

首先，以下 Python 代码执行所有必要的导入并自定义 TensorFlow。

```
In [16]: import os
         import random
         import warnings
         import numpy as np
         import tensorflow as tf
         from tensorflow import keras
         from collections import deque
         from keras.layers import Dense
         from keras.models import Sequential

In [17]: warnings.simplefilter('ignore')
         os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'
         os.environ['PYTHONHASHSEED'] = '0'

In [18]: from tensorflow.python.framework.ops import disable_eager_execution
         disable_eager_execution()  

In [19]: opt = keras.optimizers.legacy.Adam(learning_rate=0.0001)  

In [20]: random.seed(100)
         tf.random.set_seed(100)
```

![1](img/#ch02.html_co_deep_q_learning_CO4-1)

加速神经网络的训练。

![2](img/#ch02.html_co_deep_q_learning_CO4-2)

定义用于训练的优化器。

以下 Python 代码展示了 `DQLAgent` 类的初始部分。其中定义了主要参数，并实例化了用于表示最优动作策略的深度神经网络。

```
In [21]: class DQLAgent:
             def __init__(self):
                 self.epsilon = 1.0  
                 self.epsilon_decay = 0.9975  
                 self.epsilon_min = 0.1  
                 self.memory = deque(maxlen=2000)  
                 self.batch_size = 32  
                 self.gamma = 0.9  
                 self.trewards = list()  
                 self.max_treward = 0  
                 self._create_model()  
                 self.env = gym.make('CartPole-v1')  
             def _create_model(self):
                 self.model = Sequential()
                 self.model.add(Dense(24, activation='relu', input_dim=4))
                 self.model.add(Dense(24, activation='relu'))
                 self.model.add(Dense(2, activation='linear'))
                 self.model.compile(loss='mse', optimizer=opt)
```

![1](img/#ch02.html_co_deep_q_learning_CO5-1)

用于实现探索的初始比率 `epsilon`。

![2](img/#ch02.html_co_deep_q_learning_CO5-2)

`epsilon` 的衰减因子。

![3](img/#ch02.html_co_deep_q_learning_CO5-3)

`epsilon` 的最小值。

![4](img/#ch02.html_co_deep_q_learning_CO5-4)

用于收集过往经验的 `deque` 对象。^(4)

![5](img/#ch02.html_co_deep_q_learning_CO5-5)

用于经验回放的经验数量。

![6](img/#ch02.html_co_deep_q_learning_CO5-6)

用于折扣未来奖励的因子。

![7](img/#ch02.html_co_deep_q_learning_CO5-7)

用于收集总奖励的 `list` 对象。

![8](img/#ch02.html_co_deep_q_learning_CO5-8)

用于存储已达到的最大总奖励的参数。

![9](img/#ch02.html_co_deep_q_learning_CO5-9)

启动深度神经网络的实例化。

![10](img/#ch02.html_co_deep_q_learning_CO5-10)

实例化 `CartPole` 环境。

`DQLAgent` 类的下一部分实现了 `.act()` 和 `.replay()` 方法，用于根据过往经验选择动作并更新深度神经网络（最优动作策略）。



```
In [22]: class DQLAgent(DQLAgent):
             def act(self, state):
                 if random.random() < self.epsilon:
                     return self.env.action_space.sample()  
                 return np.argmax(self.model.predict(state)[0])  
             def replay(self):
                 batch = random.sample(self.memory, self.batch_size)  
                 for state, action, next_state, reward, done in batch:
                     if not done:
                         reward += self.gamma * np.amax(
                             self.model.predict(next_state)[0])  
                     target = self.model.predict(state)  
                     target[0, action] = reward  
                     self.model.fit(state, target, epochs=2, verbose=False)  
                 if self.epsilon > self.epsilon_min:
                     self.epsilon *= self.epsilon_decay 
```

![1](img/#ch02.html_co_deep_q_learning_CO6-1)

选择一个随机动作。

![2](img/#ch02.html_co_deep_q_learning_CO6-2)

根据（当前的）最优策略选择一个动作。

![3](img/#ch02.html_co_deep_q_learning_CO6-3)

随机选择一批过去的经验进行回放。

![4](img/#ch02.html_co_deep_q_learning_CO6-4)

结合即时奖励和折扣后的未来奖励。

![5](img/#ch02.html_co_deep_q_learning_CO6-5)

生成状态-动作对的值。

![6](img/#ch02.html_co_deep_q_learning_CO6-6)

更新相关状态-动作对的值。

![7](img/#ch02.html_co_deep_q_learning_CO6-7)

训练/更新深度神经网络以考虑更新后的值。

![8](img/#ch02.html_co_deep_q_learning_CO6-8)

按 `epsilon_decay` 因子减小 `epsilon`。

现在，实现 `DQLAgent` 类核心部分的主要元素已经具备：`.learn()` 方法控制智能体与环境的交互以及最优策略的更新。它还生成打印输出以监控智能体的学习过程。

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

根据当前状态，通过 `.act()` 方法选择一个动作。

![4](img/#ch02.html_co_deep_q_learning_CO7-4)

收集相关数据点用于回放。

![5](img/#ch02.html_co_deep_q_learning_CO7-7)

`state` 变量更新为当前状态。

![6](img/#ch02.html_co_deep_q_learning_CO7-8)

一旦终止，收集总奖励。

![7](img/#ch02.html_co_deep_q_learning_CO7-9)

如有必要，更新最大总奖励。

![8](img/#ch02.html_co_deep_q_learning_CO7-10)

只要有足够的过去经验，就启动回放。

通过以下 Python 代码，该类得以完成。它实现了 `.test()` 方法，允许在不进行探索的情况下测试智能体。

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

以完整 `DQLAgent` Python 类形式呈现的 DQL 智能体可以与 `CartPole` 环境交互，以提高其玩游戏的能力——这通过所获得的奖励来衡量。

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

在 `CartPole` 环境的文档中，你会发现总奖励的阈值是 475。这意味着任何高于 475 的值都被认为是好的。默认情况下，环境在 500 步时被截断，这意味着达到该水平被认为是游戏的“成功”。然而，游戏可以玩超过 500 步/奖励，这可能会使 DQL 智能体的训练更有效率。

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

`Finance` 类的一个关键方法是为状态描述（特征）和预测本身（标签）准备数据。状态数据以归一化形式提供，这已知可以提高深度神经网络的性能。从实现中可以明显看出，金融时间序列数据是以静态、非随机的方式使用的。当环境重置到初始状态时，它总是相同的初始状态。

```python
In [8]: class Finance(Finance):
            def _prepare_data(self):
                self.data = pd.DataFrame(self.raw[self.symbol]).dropna()  
                self.data['r'] = np.log(self.data / self.data.shift(1))  
                self.data['d'] = np.where(self.data['r'] > 0, 1, 0)  
                self.data.dropna(inplace=True)  
                self.data_ = (self.data - self.data.mean()) / self.data.std()  
            def reset(self):
                self.bar = self.n_features  
                self.treward = 0  
                state = self.data_[self.feature].iloc[
                    self.bar - self.n_features:self.bar].values  
                return state, {}
```

![1](img/#ch03.html_co_financial_q_learning_CO2-1)

从 `DataFrame` 对象中选择相关的时间序列数据。

![2](img/#ch03.html_co_financial_q_learning_CO2-2)

从价格时间序列生成对数收益率时间序列。

![3](img/#ch03.html_co_financial_q_learning_CO2-3)

从对数收益率生成待预测的二元方向数据。

![4](img/#ch03.html_co_financial_q_learning_CO2-4)

删除 `DataFrame` 对象中所有包含 `NaN`（“非数字”）值的行。

![5](img/#ch03.html_co_financial_q_learning_CO2-5)

对数据应用高斯归一化。

![6](img/#ch03.html_co_financial_q_learning_CO2-6)

将当前柱（时间序列中的位置）设置为特征值的数量。

![7](img/#ch03.html_co_financial_q_learning_CO2-7)

将总奖励值重置为零。

![8](img/#ch03.html_co_financial_q_learning_CO2-8)

生成方法要返回的初始状态对象。

以下 Python 代码最终实现了 `.step()` 方法，该方法将环境从一个状态移动到下一个状态，或发出游戏终止的信号。一个关键思想是检查代理当前的预测准确性，并将其与最低要求的准确性进行比较。目的是避免代理仅仅继续参与，即使其当前性能远低于，例如，随机代理的性能。

```python
In [9]: class Finance(Finance):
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
                elif (self.accuracy < self.min_accuracy) and (self.bar > 15):  
                    done = True
                else:
                    done = False
                next_state = self.data_[self.feature].iloc[
                    self.bar - self.n_features:self.bar].values  
                return next_state, reward, done, False, {}
```

![1](img/#ch03.html_co_financial_q_learning_CO3-1)

检查预测（“动作”）是否正确。

![2](img/#ch03.html_co_financial_q_learning_CO3-2)

根据正确性分配 `+1` 或 `0` 的奖励。

![3](img/#ch03.html_co_financial_q_learning_CO3-3)

相应地增加总奖励。

![4](img/#ch03.html_co_financial_q_learning_CO3-4)

增加柱值以在时间序列上向前移动环境。

![5](img/#ch03.html_co_financial_q_learning_CO3-5)

计算当前准确性。

![6](img/#ch03.html_co_financial_q_learning_CO3-6)

检查是否已到达数据集的末尾。

![7](img/#ch03.html_co_financial_q_learning_CO3-7)

检查预测是否正确。

![8](img/#ch03.html_co_financial_q_learning_CO3-8)

检查当前准确性是否高于最低要求的准确性。

![9](img/#ch03.html_co_financial_q_learning_CO3-9)

生成方法要返回的下一个状态对象。

这完成了 `Finance` 类，并允许基于该类实例化对象，如以下 Python 代码所示。该代码还列出了所用金融数据集中可用的符号。它进一步说明，可以使用归一化价格或对数收益率数据来描述环境的状态。

```python
In [10]: fin = Finance(symbol='EUR=', feature='EUR=')  

In [11]: list(fin.raw.columns)  
Out[11]: ['AAPL.O',
          'MSFT.O',
          'INTC.O',
          'AMZN.O',
          'GS.N',
          '.SPX',
          '.VIX',
          'SPY',
          'EUR=',
          'XAU=',
          'GDX',
          'GLD']

In [12]: fin.reset()
         # 四个滞后的、归一化的价格点
Out[12]: (array([2.74844931, 2.64643904, 2.69560062, 2.68085214]), {})

In [13]: fin.action_space.sample()
Out[13]: 1

In [14]: fin.step(fin.action_space.sample())
Out[14]: (array([2.64643904, 2.69560062, 2.68085214, 2.63046153]), 0, False,
          False, {})

In [15]: fin = Finance('EUR=', 'r')  

In [16]: fin.reset()
         # 四个滞后的、归一化的对数收益率
Out[16]: (array([-1.19130476, -1.21344494,  0.61099805, -0.16094865]), {})
```

![1](img/#ch03.html_co_financial_q_learning_CO4-1)

指定特征类型为*归一化价格*。

![2](img/#ch03.html_co_financial_q_learning_CO4-2)

显示所用数据集中可用的符号。

![3](img/#ch03.html_co_financial_q_learning_CO4-3)

指定特征类型为*归一化收益率*。

为了说明与 `Finance` 环境的交互，可以再次考虑一个随机代理。代理获得的总奖励当然相当低。平均略高于 20。这需要与数据集的长度进行比较，该数据集有超过 2,500 个数据点。换句话说，总奖励可以达到 2,500 或更高。

```python
In [17]: class RandomAgent:
             def __init__(self):
                 self.env = Finance('EUR=', 'r')
             def play(self, episodes=1):
                 self.trewards = list()
                 for e in range(episodes):
                     self.env.reset()
                     for step in range(1, 100):
                         a = self.env.action_space.sample()
                         state, reward, done, trunc, info = self.env.step(a)
                         if done:
                             self.trewards.append(step)
                             break

In [18]: ra = RandomAgent()

In [19]: ra.play(15)

In [20]: ra.trewards
Out[20]: [17, 13, 17, 12, 12, 12, 13, 23, 31, 13, 12, 15]

In [21]: round(sum(ra.trewards) / len(ra.trewards), 2)  
Out[21]: 15.83

In [22]: len(fin.data)  
Out[22]: 2607
```

![1](img/#ch03.html_co_financial_q_learning_CO5-1)

随机代理的平均奖励。

![2](img/#ch03.html_co_financial_q_learning_CO5-2)

数据集的长度，大致等于最大总奖励。



借助`Finance`环境，让 DQL 智能体（来自"The DQL Agent"的`DQLAgent`类）玩金融预测游戏变得非常简单。

以下 Python 代码处理了所需的导入和配置。

```
In [23]: import os
         import random
         import warnings
         import numpy as np
         import tensorflow as tf
         from tensorflow import keras
         from collections import deque
         from keras.layers import Dense
         from keras.models import Sequential

In [24]: warnings.simplefilter('ignore')
         os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'

In [25]: from tensorflow.python.framework.ops import disable_eager_execution
         disable_eager_execution()

In [26]: opt = keras.optimizers.legacy.Adam(learning_rate=0.0001)
```

为了完整性，以下代码展示了`DQLAgent`类的全貌。它基本上与"The DQL Agent"中的代码相同，只是针对本章的上下文做了一些微小调整。

```
In [27]: class DQLAgent:
             def __init__(self, symbol, feature, min_accuracy, n_features=4):
                 self.epsilon = 1.0
                 self.epsilon_decay = 0.9975
                 self.epsilon_min = 0.1
                 self.memory = deque(maxlen=2000)
                 self.batch_size = 32
                 self.gamma = 0.5
                 self.trewards = list()
                 self.max_treward = 0
                 self.n_features = n_features
                 self._create_model()
                 self.env = Finance(symbol, feature,
                             min_accuracy, n_features)  
             def _create_model(self):
                 self.model = Sequential()
                 self.model.add(Dense(24, activation='relu',
                                      input_dim=self.n_features))
                 self.model.add(Dense(24, activation='relu'))
                 self.model.add(Dense(2, activation='linear'))
                 self.model.compile(loss='mse', optimizer=opt)
             def act(self, state):
                 if random.random() < self.epsilon:
                     return self.env.action_space.sample()
                 return np.argmax(self.model.predict(state)[0])
             def replay(self):
                 batch = random.sample(self.memory, self.batch_size)
                 for state, action, next_state, reward, done in batch:
                     if not done:
                         reward += self.gamma * np.amax(
                             self.model.predict(next_state)[0])
                     target = self.model.predict(state)
                     target[0, action] = reward
                     self.model.fit(state, target, epochs=1, verbose=False)
                 if self.epsilon > self.epsilon_min:
                     self.epsilon *= self.epsilon_decay
             def learn(self, episodes):
                 for e in range(1, episodes + 1):
                     state, _ = self.env.reset()
                     state = np.reshape(state, [1, self.n_features])
                     for f in range(1, 5000):
                         action = self.act(state)
                         next_state, reward, done, trunc, _ = self.env.step(action)
                         next_state = np.reshape(next_state, [1, self.n_features])
                         self.memory.append(
                             [state, action, next_state, reward, done])
                         state = next_state
                         if done:
                             self.trewards.append(f)
                             self.max_treward = max(self.max_treward, f)
                             templ = f'episode={e:4d} | treward={f:4d}'
                             templ += f' | max={self.max_treward:4d}'
                             print(templ, end='\r')
                             break
                     if len(self.memory) > self.batch_size:
                         self.replay()
                 print()
             def test(self, episodes):
                 ma = self.env.min_accuracy  
                 self.env.min_accuracy = 0.5  
                 for e in range(1, episodes + 1):
                     state, _ = self.env.reset()
                     state = np.reshape(state, [1, self.n_features])
                     for f in range(1, 5001):
                         action = np.argmax(self.model.predict(state)[0])
                         state, reward, done, trunc, _ = self.env.step(action)
                         state = np.reshape(state, [1, self.n_features])
                         if done:
                             print(f'total reward={f} | accuracy={self.env.accuracy:.3f}')
                             break
                 self.env.min_accuracy = ma 
```

![1](img/#ch03.html_co_financial_q_learning_CO6-1)

将`Finance`环境对象定义为类属性。

![2](img/#ch03.html_co_financial_q_learning_CO6-2)

捕获并重置`Finance`环境的原始最小准确率。

![3](img/#ch03.html_co_financial_q_learning_CO6-3)

为测试目的重新定义最小准确率。

如以下 Python 代码所示，`DQLAgent`学会了以显著高于 50%的准确率预测下一个市场走势。

```
In [28]: random.seed(250)
         tf.random.set_seed(250)

In [29]: agent = DQLAgent('EUR=', 'r', 0.495, 4)

In [30]: %time agent.learn(250)
         episode= 250 | treward=  12 | max=2603
         CPU times: user 18.6 s, sys: 3.15 s, total: 21.8 s
         Wall time: 18.2 s

In [31]: agent.test(5)  
         total reward=2603 | accuracy=0.525
         total reward=2603 | accuracy=0.525
         total reward=2603 | accuracy=0.525
         total reward=2603 | accuracy=0.525
         total reward=2603 | accuracy=0.525
```

![1](img/#ch03.html_co_financial_q_learning_CO7-1)

给定静态数据集，测试结果完全相同。

## 类比失效之处

如"Finance Environment"中介绍的`Finance`环境有一个主要目标：精确复制`CartPole`环境的 API。这个目标相对容易实现，使得上一章的 DQL 智能体能够学习金融预测游戏。这本身就是一个成就和洞见：DQL 智能体可以学习玩不同的游戏——甚至大量的游戏。

然而，`Finance`环境带来了两个主要的、相互交织的缺点：数据有限和行动无影响。本节将详细讨论它们。

### 数据有限

第一个缺点是该环境基于一个静态的、确定性的数据集。每当环境重置时，它都从相同的初始状态开始，并且无论 DQL 智能体的行动（预测）如何，之后都逐步经历相同的状态。

这与`CartPole`环境形成鲜明对比，后者默认生成随机初始状态。给定随机初始状态，之后整个后续状态序列可以被视为随机状态序列，因为给定新的随机初始状态，它们总是不同的。

这里需要注意的是，从一个状态到另一个状态的转换是确定性的。然而，由于初始状态是随机的，所有状态序列都会不同。在某种意义上，整个状态序列的随机性继承自初始状态。



使用静态数据集会严重限制训练数据。尽管该数据集包含超过 2,500 个数据点，但它仅仅是*一个*数据集。这种情况就好比一个强化学习智能体仅基于一局历史棋局来学习下棋，而这局棋它可以反复研究。这也类似于一个学生想要准备即将到来的数学考试，却只有一道数学题可供学习和练习。数据不足不仅是强化学习中的问题，显然也是机器学习和深度学习普遍面临的问题。

这里还应阐述另一个观点。即使向训练数据集中添加其他历史金融时间序列，或者使用历史日内数据而非日终数据，"金融数据有限"的问题依然存在。虽然可能不像在`Finance`环境中那样严重，但该问题仍将扮演重要角色。

## 数据不足

深度 Q 学习智能体的成功或失败往往取决于大量甚至无限数据的可用性。例如，在下棋等棋盘游戏时，可用数据（积累的经验）实际上是无限的，因为智能体可以与自己对弈非常多次。而金融数据本身在定义上就是有限的。

## 无影响

在使用深度 Q 学习智能体的强化学习中，通常假设或期望环境的下一个状态至少在一定程度上取决于智能体选择的动作。在国际象棋中，下一个棋盘局面显然取决于玩家或试图学习该游戏的深度 Q 学习智能体的走法。在`CartPole`环境中，智能体通过向左或向右推动小车，影响下一个状态的所有四个参数——小车位置、小车速度、杆子角度、角速度。

在《因果之书》中，作者解释了基于三个层次可以学习和表述因果关系。第一层是可观察、处理和分析的数据。例如，这可能揭示两个相关量之间的相关性。但正如常被指出的，相关性不一定意味着因果关系。

要更深入地理解什么可能真正*导致*某个现象或观察结果，通常需要另外两个层次。第二层是关于*干预*。在现实世界中，通常可以预期某个动作会产生一定影响。例如，无论我是否定期锻炼，都应该对我的体重和健康状况的演变产生影响。这类似于`CartPole`环境，其中每个动作都有直接影响。

对于`Finance`环境，下一个状态完全独立于深度 Q 学习智能体的预测（动作）。在这种情况下，这可能是可以接受的，因为毕竟，深度 Q 学习智能体（或人类分析师）的预测对欧元/美元汇率或苹果公司股价的演变能有什么影响呢？在金融领域，通常假设智能体是"无穷小的"，因此无法通过交易或其他金融决策影响金融市场。

当然，在现实中，大型金融机构往往对金融市场有显著影响，例如在执行大额订单或大宗交易时。在这种情况下，动作的反馈效应对于学习最优执行策略等问题将高度相关。

再往上一层，回顾强化学习的核心，也应该清楚动作的后果应该扮演重要角色。否则，如果动作的后果没有效果，"强化"如何发生呢？这种情况类似于一个学生无论数学考试得 A 还是 D，都从父母那里得到相同的反馈。关于动作后果对人类和动物的作用的全面讨论，请参见施奈德（2012）的《后果的科学》一书。

第三层是关于反事实。这意味着智能体具备想象环境的假设状态，并假设性地模拟假设动作可能产生的影响的能力。正如本书所讨论的，这可能不能完全期望一个深度 Q 学习智能体做到。这可能是需要通用人工智能（AGI）才能实现的事情。^(1) 在更简单的层面上，可以将模拟一个最优的假设未来动作解释为提出一个反事实。然而，深度 Q 学习智能体不会对它未曾经历过的可能状态进行假设。

## 无影响

在本书中，通常假设深度 Q 学习智能体的动作对下一个状态没有直接影响。给定一个状态，无论智能体选择哪个动作，下一个状态都会向智能体揭示。这适用于静态历史数据集，或在第二部分中基于添加噪声、利用模拟技术或生成对抗网络生成的数据集。

## 结论

本章开发了一个简单的金融环境，允许上一章的深度 Q 学习智能体（经过一些小调整）学习一个金融预测游戏。该环境基于真实的历史金融价格数据。深度 Q 学习智能体学会了以显著高于 50%基线水平的准确率预测市场（所选金融工具的价格）的未来走势。

虽然本章开发的金融环境模仿了`CartPole`环境提供的 API 的主要元素，但它缺少两个重要元素：训练数据集仅限于单个静态时间序列，且深度 Q 学习智能体的动作不影响环境的状态。

第二部分重点关注金融数据有限这一主要问题，并介绍了数据增强方法，这些方法允许生成基本上无限数量的金融时间序列。

## 参考文献

本章引用的书籍：

*   Hilpisch, Yves (2020): *Artificial Intelligence for Finance: A Python-based Guide.* O’Reilly Media.

*   Pearl, Judea and Dana Mackkenzie (2018): *The Book of Why: The New Science of Cause and Effect.* Penguin Science.

*   Shanahan, Murray (2015): *The Technological Singularity*. MIT Press, Cambridge & London.

*   Schneider, Susan (2012). *The Science of Consequences: How They Affect Genes, Change the Brain, and Impact Our World*. Prometheus Books, Amherst.

^(1) 关于不同类型人工智能的定义，例如，参见 Hilpisch (2020, ch. 2)。

# 第二部分：数据增强

本书的第二部分涵盖了为金融深度 Q 学习生成数据的概念和方法：

*   第 4 章实现了基于蒙特卡洛模拟的数据生成方法。一种方法是向现有金融时间序列添加白噪声。另一种是基于金融模型（随机微分方程）模拟金融时间序列数据。

*   第 5 章展示了如何使用来自人工智能（AI），或更具体地说来自深度学习（DL）的生成对抗网络（GANs），生成与目标金融时间序列一致且在统计上无法区分的金融时间序列数据。这样的目标时间序列可以是公司股票（例如苹果公司股票）的历史价格序列，或历史外汇报价（例如欧元/美元汇率）。

# 第 4 章：模拟数据

> 常有人说数据是新的石油，但这个类比并不完全正确。石油是有限的资源，必须开采和提炼，而数据是无限的资源，不断生成和提炼。



> Halevy 等人 (2009)

上一章介绍的金融环境的一个主要缺点是，它默认依赖于单一的历史金融时间序列。这是一个过于有限的数据集，无法用于训练深度 Q 学习（DQL）智能体。这就像用一局棋来训练 AI，并期望它在所有棋局中都表现出色。

本章介绍了基于模拟的方法，以扩充用于训练 DQL 智能体的可用数据。第一种方法，如“带噪声的时间序列数据”中所述，是在静态金融时间序列上添加随机噪声。尽管普遍认为金融时间数据本身已经包含噪声——与信息驱动的价格变动或收益率相比——但其思想是在大量“相似”的时间序列上训练智能体，希望它能学会区分信息与噪声。

第二种方法，在“模拟时间序列数据”中讨论，是在特定约束和假设下通过模拟生成金融时间序列数据。通常，假设时间序列的动态遵循一个随机微分方程。然后，在给定离散化方案和适当边界条件的情况下模拟时间序列。这是计算金融中用于金融衍生品定价或管理金融风险的核心数值方法之一。

本章讨论的两种数据增强方法，都使得为强化学习生成无限量的训练、验证和测试数据成为可能。

## 带噪声的时间序列数据

本节调整了“金融环境”中的第一个`Finance`环境，以向原始金融时间序列添加白噪声（即正态分布的数据）。首先，是动作空间的辅助类：

```
In [1]: class ActionSpace:
            def sample(self):
                return random.randint(0, 1)
```

新的`NoisyData`环境类与原始的`Finance`类相比，只需要少量调整。在以下 Python 代码中，初始化方法中添加了两个参数：

```
In [2]: import numpy as np
        import pandas as pd
        from numpy.random import default_rng  

In [3]: rng = default_rng(seed=100)  

In [4]: class NoisyData:
            url = 'https://certificate.tpq.io/findata.csv'
            def __init__(self, symbol, feature, n_features=4,
                         min_accuracy=0.485, noise=True,
                         noise_std=0.001):
                self.symbol = symbol
                self.feature = feature
                self.n_features = n_features
                self.noise = noise  
                self.noise_std = noise_std  
                self.action_space = ActionSpace()
                self.min_accuracy = min_accuracy
                self._get_data()
                self._prepare_data()
            def _get_data(self):
                self.raw = pd.read_csv(self.url,
                        index_col=0, parse_dates=True)
```

![1](img/#ch04.html_co_data_augmentation_CO1-1)

导入并初始化随机数生成器。

![2](img/#ch04.html_co_data_augmentation_CO1-3)

指定是否添加噪声的标志。

![3](img/#ch04.html_co_data_augmentation_CO1-4)

调整数据时使用的噪声水平；以价格水平的百分比给出。

Python 类代码的以下部分是最重要的部分。它是在原始时间序列数据上添加噪声的地方：

```
In [5]: class NoisyData(NoisyData):
            def _prepare_data(self):
                self.data = pd.DataFrame(self.raw[self.symbol]).dropna()
                if self.noise:
                    std = self.data.mean() * self.noise_std  
                    self.data[self.symbol] = (self.data[self.symbol] +
                        rng.normal(0, std, len(self.data)))  
                self.data['r'] = np.log(self.data / self.data.shift(1))
                self.data['d'] = np.where(self.data['r'] > 0, 1, 0)
                self.data.dropna(inplace=True)
                ma, mi = self.data.max(), self.data.min()  
                self.data_ = (self.data - mi) / (ma - mi)  
            def reset(self):
                if self.noise:
                    self._prepare_data()  
                self.bar = self.n_features
                self.treward = 0
                state = self.data_[self.feature].iloc[
                    self.bar - self.n_features:self.bar].values
                return state, {}
```

![1](img/#ch04.html_co_data_augmentation_CO2-1)

噪声的标准差以绝对值计算。

![2](img/#ch04.html_co_data_augmentation_CO2-2)

白噪声被添加到时间序列数据中。

![3](img/#ch04.html_co_data_augmentation_CO2-3)

特征数据通过最小-最大缩放进行归一化。

![4](img/#ch04.html_co_data_augmentation_CO2-5)

生成了一个新的带噪声的时间序列数据集。

## 信息与噪声

通常认为，金融时间序列数据本身已经包含了一定程度的噪声。[Investopedia](https://www.investopedia.com/terms/n/noise.asp)将噪声定义如下：“噪声是指混淆或错误呈现真实潜在趋势的信息或活动。”在本节中，我们接受给定的历史价格序列，并主动向其添加噪声。其思想是让 DQL 智能体学习历史数据集中体现的基本价格和/或收益率趋势。

Python 类的最后一部分，`.step()`方法，可以保持不变：

```
In [6]: class NoisyData(NoisyData):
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

每次重置金融环境时，都会通过向原始时间序列添加噪声来创建一个新的时间序列。以下 Python 代码对此进行了数值说明：

```
In [7]: fin = NoisyData(symbol='EUR=', feature='EUR=',
                        noise=True, noise_std=0.005)

In [8]: fin.reset()  
Out[8]: (array([0.79295659, 0.81097879, 0.78840972, 0.80597193]), {})

In [9]: fin.reset()  
Out[9]: (array([0.80642276, 0.77840938, 0.80096369, 0.76938581]), {})

In [10]: fin = NoisyData('EUR=', 'r', n_features=4,
                         noise=True, noise_std=0.005)

In [11]: fin.reset()  
Out[11]: (array([0.54198375, 0.30674865, 0.45688528, 0.52884033]), {})

In [12]: fin.reset()  
Out[12]: (array([0.37967631, 0.40190291, 0.49196183, 0.47536065]), {})
```

![1](img/#ch04.html_co_data_augmentation_CO3-1)

归一化价格数据的不同初始状态。

![2](img/#ch04.html_co_data_augmentation_CO3-3)

归一化收益率数据的不同初始状态。

最后，以下代码可视化了几个带噪声的时间序列数据集（参见图 4-1）：



```
In [13]: from pylab import plt, mpl
         plt.style.use('seaborn-v0_8')
         mpl.rcParams['figure.dpi'] = 300
         mpl.rcParams['savefig.dpi'] = 300
         mpl.rcParams['font.family'] = 'serif'

In [14]: import warnings
         warnings.simplefilter('ignore')

In [15]: for _ in range(5):
             fin.reset()
             fin.data[fin.symbol].loc['2022-7-1':].plot(lw=0.75, c='b')
```

![图 04 01](img/figure_04_01.png)

###### 图 4-1\. 半年的含噪声时间序列数据

使用新型环境，DQL 智能体——参见 Python 类`DQLAgent` Python 类——现在可以在每个训练周期使用新的、含噪声的数据集进行训练。如以下 Python 代码所示，该智能体能够很好地学习区分信息（原始走势）和噪声成分：

```
In [16]: %run dqlagent.py

In [17]: os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'

In [18]: agent = DQLAgent(fin.symbol, fin.feature, fin.n_features, fin)

In [19]: %time agent.learn(250)
         episode= 250 | treward=   8.00 | max=1441.00
         CPU times: user 27.3 s, sys: 3.92 s, total: 31.2 s
         Wall time: 26.9 s

In [20]: agent.test(5)
         total reward=2604 | accuracy=0.601
         total reward=2604 | accuracy=0.590
         total reward=2604 | accuracy=0.597
         total reward=2604 | accuracy=0.593
         total reward=2604 | accuracy=0.617
```

## 模拟时间序列数据

在“含噪声时间序列数据”中，历史金融时间序列通过添加白噪声进行调整。本节将在适当假设下模拟金融时间序列本身。两种方法的共同点在于，它们都允许生成无限多条不同的路径。然而，本节使用的*蒙特卡洛模拟*（MCS）方法通常会产生截然不同的路径，这些路径仅在平均意义上才表现出期望的特性，例如特定的漂移或特定的波动率。

接下来，将模拟一个基于 Vasicek（1977）的随机过程。该模型最初用于模拟利率的随机演变，它允许模拟具有趋势或均值回归特性的金融时间序列。Vasicek 模型通过以下随机微分方程^(1)描述：

*d**x*[*t*] = *κ*(*θ* − *x*[*t*])*d**t* + *σ**x*[*t*]*d**Z*[*t*]

此类过程也称为*Ornstein-Uhlenbeck*（OU）过程。变量和参数的含义如下：*x*[*t*]是日期*t*时的过程水平，*κ*是均值回归因子，*θ*是过程的长期均值，*σ*是*Z*[*t*]的常数波动率参数，其中*Z*[*t*]是标准布朗运动。

对于模拟，使用简单的欧拉离散化方案（其中*s* = *t* − *Δ**t*，*z*[*t*]为标准正态分布）：

$$x_{t} = x_{s} + \kappa\left( \theta - x_{s} \right)\Delta t + x_{s}\sigma\sqrt{\Delta t}z_{t}$$

`Simulation`类实现了一个依赖于上述 OU 过程模拟的金融环境。以下 Python 代码展示了该类的初始化部分：

```
In [21]: class Simulation:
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
```

![1](img/#ch04.html_co_data_augmentation_CO4-1)

模拟的开始日期。

![2](img/#ch04.html_co_data_augmentation_CO4-2)

模拟的结束日期。

![3](img/#ch04.html_co_data_augmentation_CO4-3)

要模拟的期数。

![4](img/#ch04.html_co_data_augmentation_CO4-4)

用于模拟的 OU 模型参数。

![5](img/#ch04.html_co_data_augmentation_CO4-8)

继续所需的最低准确率。

![6](img/#ch04.html_co_data_augmentation_CO4-9)

指示是否对数据进行归一化的参数。

![7](img/#ch04.html_co_data_augmentation_CO4-10)

指示是否为每个训练周期启动新模拟的参数。

以下 Python 代码展示了该类的核心方法。它实现了 OU 过程的 MCS：

```
In [22]: import math
         class Simulation(Simulation):
             def _simulate_data(self):
                 index = pd.date_range(start=self.start,
                             end=self.end, periods=self.periods)
                 x = [self.x0]  
                 dt = (index[-1] - index[0]).days / 365 / self.periods  
                 for t in range(1, len(index)):
                     x_ = (x[t - 1] + self.kappa * (self.theta - x[t - 1]) * dt +
                           x[t - 1] * self.sigma * math.sqrt(dt) * random.gauss(0, 1))  
                     x.append(x_)  

                 self.data = pd.DataFrame(x, columns=[self.symbol], index=index) 
```

![1](img/#ch04.html_co_data_augmentation_CO5-1)

过程的初始值（边界条件）。

![2](img/#ch04.html_co_data_augmentation_CO5-2)

给定一年时间范围和步数后的时间间隔长度。

![3](img/#ch04.html_co_data_augmentation_CO5-3)

模拟本身的欧拉离散化方案。

![4](img/#ch04.html_co_data_augmentation_CO5-4)

模拟值被追加到`list`对象中。

![5](img/#ch04.html_co_data_augmentation_CO5-5)

模拟过程被转换为`DataFrame`对象。

数据准备由以下代码完成：

```
In [23]: class Simulation(Simulation):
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
```

![1](img/#ch04.html_co_data_augmentation_CO6-1)

推导模拟过程的对数收益率。

![2](img/#ch04.html_co_data_augmentation_CO6-2)

对数据应用高斯归一化。

![3](img/#ch04.html_co_data_augmentation_CO6-5)

从对数收益率推导方向值。

以下方法是辅助方法，例如允许你重置环境：



```
In [24]: class Simulation(Simulation):
             def _get_state(self):
                 return self.data_[self.feature].iloc[self.bar -
                                         self.n_features:self.bar]  
             def seed(self, seed):
                 random.seed(seed)  
                 tf.random.set_seed(seed)  
             def reset(self):
                 self.treward = 0
                 self.accuracy = 0
                 self.bar = self.n_features
                 if self.new:
                     self._simulate_data()
                     self._prepare_data()
                 state = self._get_state()
                 return state.values, {}
```

![1](img/#ch04.html_co_data_augmentation_CO7-1)

返回当前的特征值集合。

![2](img/#ch04.html_co_data_augmentation_CO7-2)

为不同的随机数生成器设定种子。

最终方法 `.step()` 与 `NoisyData` 类中的相同：

```
In [25]: class Simulation(Simulation):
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
                 elif (self.accuracy < self.min_accuracy and self.bar > 25):
                     done = True
                 else:
                     done = False
                 next_state = self.data_[self.feature].iloc[
                     self.bar - self.n_features:self.bar].values
                 return next_state, reward, done, False, {}
```

通过完整的 `Simulation` 类，可以模拟不同的过程。下一个代码片段使用了三组不同的参数：

*   *基准*：无波动性或趋势（长期均值 > 初始值）

*   *趋势*：有波动性和趋势（长期均值 > 初始值）

*   *均值回归*：有波动性和均值回归（长期均值 = 初始值）

图 4-2 以图形方式展示了模拟过程。

```
In [26]: sym = 'EUR='

In [27]: env_base = Simulation(sym, sym, 5, start='2024-1-1', end='2025-1-1',
                          periods=252, x0=1, kappa=1, theta=1.1, sigma=0.0,
                          normalize=True)  
         env_base.seed(100)

In [28]: env_trend = Simulation(sym, sym, 5, start='2024-1-1', end='2025-1-1',
                          periods=252, x0=1, kappa=1, theta=2, sigma=0.1,
                          normalize=True)  
         env_trend.seed(100)

In [29]: env_mrev = Simulation(sym, sym, 5, start='2024-1-1', end='2025-1-1',
                          periods=252, x0=1, kappa=1, theta=1, sigma=0.1,
                          normalize=True)  
         env_mrev.seed(100)

In [30]: env_mrev.data[sym].iloc[:3]
Out[30]: 2024-01-02 10:59:45.657370517    1.004236
         2024-01-03 21:59:31.314741035    1.009752
         2024-01-05 08:59:16.972111553    1.011010
         Name: EUR=, dtype: float64

In [31]: env_base.data[sym].plot(figsize=(10, 6), label='baseline', style='r')
         env_trend.data[sym].plot(label='trend', style='b:')
         env_mrev.data[sym].plot(label='mean-reversion', style='g--')
         plt.legend();
```

![1](img/#ch04.html_co_data_augmentation_CO8-1)

*基准*情形。

![2](img/#ch04.html_co_data_augmentation_CO8-2)

*趋势*情形。

![3](img/#ch04.html_co_data_augmentation_CO8-3)

*均值回归*情形。

![figure 04 02](img/figure_04_02.png)

###### 图 4-2\. 模拟的 OU 过程^(2)

## 模型参数选择

Vasicek (1977) 模型为模拟具有不同特征的随机过程提供了一定程度的灵活性。然而，在实际应用中，参数不会被任意选择，而是通过优化方法从市场观测数据中推导出来。这个过程通常被称为*模型校准*，在计算金融领域有着悠久的传统。更多细节请参见 Hilpisch (2015)。

默认情况下，重置 `Simulation` 环境会生成一个新的模拟 OU 过程，如图 4-3 所示。

```
In [32]: sim = Simulation(sym, 'r', 4, start='2024-1-1', end='2028-1-1',
                          periods=2 * 252, min_accuracy=0.485, x0=1,
                          kappa=2, theta=2, sigma=0.15,
                          normalize=True, new=True)
         sim.seed(100)

In [33]: for _ in range(10):
             sim.reset()
             sim.data[sym].plot(figsize=(10, 6), lw=1.0, c='b');
```

![figure 04 03](img/figure_04_03.png)

###### 图 4-3\. 多个模拟的、具有趋势的 OU 过程

来自 “`DQLAgent` Python 类” 的 `DQLAgent` 与此环境协同工作的方式，与上一节中与 `NoisyData` 环境协同工作的方式相同。以下示例使用了之前为 `Simulation` 环境设置的参数化，这是一个趋势情形。智能体学习预测未来方向性运动的效果相当好：

```
In [34]: agent = DQLAgent(sim.symbol, sim.feature, sim.n_features, sim, lr=0.0001)

In [35]: %time agent.learn(500)
         episode= 500 | treward= 265.00 | max= 286.00
         CPU times: user 42.1 s, sys: 5.87 s, total: 47.9 s
         Wall time: 40.1 s

In [36]: agent.test(5)
         total reward= 499 | accuracy=0.547
         total reward= 499 | accuracy=0.515
         total reward= 499 | accuracy=0.561
         total reward= 499 | accuracy=0.533
         total reward= 499 | accuracy=0.549
```

下一个示例假设了一个均值回归情形，其中 `DQLAgent` 无法像之前那样很好地预测未来的方向性运动。似乎学习趋势比从模拟的均值回归过程中学习要容易一些：

```
In [37]: sim = Simulation(sym, 'r', 4, start='2024-1-1', end='2028-1-1',
                          periods=2 * 252, min_accuracy=0.6, x0=1,
                          kappa=1.25, theta=1, sigma=0.15,
                          normalize=True, new=True)
         sim.seed(100)

In [38]: agent = DQLAgent(sim.symbol, sim.feature, sim.n_features, sim, lr=0.0001)

In [39]: %time agent.learn(500)
         episode= 500 | treward=  12.00 | max=  70.00
         CPU times: user 17.8 s, sys: 2.66 s, total: 20.4 s
         Wall time: 16.3 s

In [40]: agent.test(5)
         total reward= 499 | accuracy=0.487
         total reward= 499 | accuracy=0.495
         total reward= 499 | accuracy=0.511
         total reward= 499 | accuracy=0.487
         total reward= 499 | accuracy=0.449
```

## 结论

原则上，向历史金融时间序列添加白噪声可以生成无限数量的数据集来训练 DQL 智能体。通过改变噪声程度，即标准差，调整后的时间序列数据可能接近或非常不同于原始时间序列。因此，对于 DQL 智能体来说，学习区分信息与添加的噪声可以变得更容易或更困难。

在计算机在行业中广泛应用之前很久，模拟方法就被引入了金融领域。Boyle (1977) 被认为是这方面的开创性文章。Glasserman (2004) 全面概述了金融领域的 MCS 技术。

使用 MCS 模拟 OU 过程可以模拟趋势和均值回归过程。典型的时间序列趋势金融数据是股票指数水平或个股价格。典型的均值回归金融时间序列是汇率或商品价格。



在本章中，模拟的参数被假设为“凭空设定”。在更现实的情境中，可以通过例如将 Vasicek（1977）模型校准到流动性较好的期权价格来找到合适的参数值——这是计算金融领域一个历史悠久的方法。^(3)

本章的示例表明，`DQLAgent`比学习均值回复型时间序列更容易学习趋势型时间序列。下一章将把注意力转向基于神经网络生成合成时间序列数据的生成式方法。

## 参考文献

本章引用的书籍和文章：

*   Boyle, Phelim (1977): “Options: A Monte Carlo Approach.” *Journal of Financial Economics*, Vol. 4, No. 4, pp. 322–338.

*   Glasserman, Paul (2004): *Monte Carlo Methods in Financial Engineering*. Springer, New York.

*   Halevy, Alon, Peter Norvig, and Fernando Preira (2009): “The Unreasonable Effectiveness of Data.” *IEEE Intelligent Systems*, March/April, 9-12.

*   Hilpisch, Yves (2018) *Python for Finance—​Mastering Data-Driven Finance.* 2nd ed., O’Reilly, Sebastopol et al.

*   Hilpisch, Yves (2015): *Derivatives Analytics with Python*. Wiley Finance, Chichester.

*   Vasicek, Oldrich (1977). “An equilibrium characterization of the term structure.” *Journal of Financial Economics*, Vol. 5, No. 2, 177–188.

## `DQLAgent` Python 类

以下 Python 代码来自`dqlagent.py`模块，包含本章使用的`DQLAgent`类：

```python
#
## Deep Q-Learning Agent
#
## (c) Dr. Yves J. Hilpisch
## Reinforcement Learning for Finance
#

import os
import random
import warnings
import numpy as np
import tensorflow as tf
from tensorflow import keras
from collections import deque
from keras.layers import Dense, Flatten
from keras.models import Sequential

warnings.simplefilter('ignore')
os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'

from tensorflow.python.framework.ops import disable_eager_execution
disable_eager_execution()

opt = keras.optimizers.legacy.Adam

class DQLAgent:
    def __init__(self, symbol, feature, n_features, env, hu=24, lr=0.001):
        self.epsilon = 1.0
        self.epsilon_decay = 0.9975
        self.epsilon_min = 0.1
        self.memory = list()
        self.batch_size = 32
        self.gamma = 0.5
        self.trewards = deque(maxlen=2000)
        self.max_treward = -np.inf
        self.n_features = n_features
        self.env = env
        self.episodes = 0
        self._create_model(hu, lr)

    def _create_model(self, hu, lr):
        self.model = Sequential()
        self.model.add(Dense(hu, activation='relu',
                             input_dim=self.n_features))
        self.model.add(Dense(hu, activation='relu'))
        self.model.add(Dense(2, activation='linear'))
        self.model.compile(loss='mse', optimizer=opt(learning_rate=lr))

    def _reshape(self, state):
        #if state.ndim == 1:
        #    return np.reshape(state, [1, self.n_features])
        #else:
        #    return np.array(state.flatten())
        state = state.flatten()
        return np.reshape(state, [1, len(state)])

    def act(self, state):
        if random.random() < self.epsilon:
            return self.env.action_space.sample()
        return np.argmax(self.model.predict(state)[0])

    def replay(self):
        batch = random.sample(self.memory, self.batch_size)
        for state, action, next_state, reward, done in batch:
            if not done:
                reward += self.gamma * np.amax(
                    self.model.predict(next_state)[0])
                target = self.model.predict(state)
                target[0, action] = reward
                self.model.fit(state, target, epochs=1, verbose=False)
        if self.epsilon > self.epsilon_min:
            self.epsilon *= self.epsilon_decay

    def learn(self, episodes):
        for e in range(1, episodes + 1):
            self.episodes += 1
            state, _ = self.env.reset()
            state = self._reshape(state)
            treward = 0
            for f in range(1, 5000):
                action = self.act(state)
                next_state, reward, done, trunc, _ = self.env.step(action)
                treward += reward
                next_state = self._reshape(next_state)
                self.memory.append(
                    [state, action, next_state, reward, done])
                state = next_state 
                if done:
                    self.trewards.append(treward)
                    self.max_treward = max(self.max_treward, treward)
                    templ = f'episode={e:4d} | treward={treward:7.2f}'
                    templ += f' | max={self.max_treward:7.2f}'
                    print(templ, end='\r')
                    break
            if len(self.memory) > self.batch_size:
                self.replay()
        print()

    def test(self, episodes, min_accuracy=0.0,
             min_performance=0.0, verbose=True,
             full=True):
        ma = self.env.min_accuracy
        self.env.min_accuracy = min_accuracy
        if hasattr(self.env, 'min_performance'):
            mp = self.env.min_performance
            self.env.min_performance = min_performance
            self.performances = list()
        for e in range(1, episodes + 1):
            state, _ = self.env.reset()
            state = self._reshape(state)
            for f in range(1, 5001):
                action = np.argmax(self.model.predict(state)[0])
                state, reward, done, trunc, _ = self.env.step(action)
                state = self._reshape(state)
                if done:
                    templ = f'total reward={f:4d} | '
                    templ += f'accuracy={self.env.accuracy:.3f}'
                    if hasattr(self.env, 'min_performance'):
                        self.performances.append(self.env.performance)
                        templ += f' | performance={self.env.performance:.3f}'
                    if verbose:
                        if full:
                            print(templ)
                        else:
                            print(templ, end='\r')
                    break
        self.env.min_accuracy = ma
        if hasattr(self.env, 'min_performance'):
            self.env.min_performance = mp
        print()
```

^(1) 关于使用 Python 进行蒙特卡洛模拟的更多细节，请参见 Hilpisch (2018)的第 12 章。

^(2) 细心的观察者会注意到，这三个过程并非完全从一开始。这是由于在计算对数收益率和清理`DataFrame`对象后，初始值会“丢失”。

^(3) 关于金融模型校准的详细信息、数值技术和 Python 代码示例，请参见 Hilpisch (2015)。

# 第 5 章 生成数据

> 在提出的*对抗网络*框架中，生成模型与一个对手（判别模型）进行对抗：判别模型学习判断一个样本是来自模型分布还是数据分布。生成模型可以被看作类似于一个伪造者团队，试图制造假币并在不被发现的情况下使用；而判别模型则类似于警察，试图检测假币。这场游戏中的竞争推动两个团队改进他们的方法，直到伪造品与真品无法区分。

> 

> Goodfellow et al. (2014)



在其开创性论文中，Goodfellow 等人（2014）介绍了*生成对抗网络*（GANs），该网络依赖于所谓的*生成器*和*判别器*。生成器在给定的数据集上进行训练。其目的是生成在“性质”上相似的数据，即在统计意义上与原始数据集相似。判别器则被训练用于区分来自原始数据集的样本和由生成器生成的样本。目标是训练生成器，使得判别器无法再区分原始样本和生成样本。

尽管这种方法初听起来可能相对简单，但在其发表后，已经出现了大量突破性的应用。如今，GANs 可以创建图像、绘画、卡通、文本、诗歌、歌曲、计算机代码，甚至视频，这些内容几乎或完全无法与人类作品区分开来。仅在 2022 年至 2024 年间，就发布了如此多的 GANs——包括开源和商业版本——以至于无法提供详尽的列表。

GANs 也可用于创建合成时间序列数据，这些数据反过来可用于训练强化学习代理。类似于第 4 章中的噪声数据和蒙特卡洛模拟方法，GANs 可以生成理论上无限的合成时间序列集合。

本章内容安排如下。“简单示例”部分展示了基于确定性函数生成的数据训练 GAN 的过程。“金融示例”部分则基于金融工具的历史收益率数据训练 GAN。生成器的目标是生成合成收益率数据，在最佳情况下，这些数据对于判别器来说与真实收益率数据无法区分。此外，还应用了 Kolmogorow-Smirnow 统计检验，以说明合成收益率数据对于传统统计检验来说也可以与真实数据无法区分。

## 简单示例

本节处理由确定性数学函数生成的数据。首先，是一些典型的 Python 导入和配置：

```
In [1]: import os
        import numpy as np
        import pandas as pd
        from pylab import plt, mpl

In [2]: import tensorflow as tf
        from tensorflow.keras.models import Sequential
        from tensorflow.keras.layers import Dense
        from tensorflow.keras.optimizers import Adam
        from sklearn.preprocessing import StandardScaler

In [3]: plt.style.use('seaborn-v0_8')
        mpl.rcParams['figure.dpi'] = 300
        mpl.rcParams['savefig.dpi'] = 300
        mpl.rcParams['font.family'] = 'serif'
        os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'
```

其次，原始数据从一个简单的数学函数生成并进行归一化。图 5-1 以线条形式展示了这两个数据集。

```
In [4]: x = np.linspace(-2, 2, 500)  

In [5]: def f(x):
            return x ** 3  

In [6]: y = f(x)  

In [7]: scaler = StandardScaler()  

In [8]: y_ = scaler.fit_transform(y.reshape(-1, 1))  

In [9]: plt.plot(x, y, 'r', lw=1.0, label='real data')
        plt.plot(x, y_, 'b--', lw=1.0, label='normalized data')
        plt.legend();
```

![1](img/#ch05.html_co_generated_data_CO1-1)

生成给定区间的输入值。

![2](img/#ch05.html_co_generated_data_CO1-2)

定义数学函数（三次单项式）。

![3](img/#ch05.html_co_generated_data_CO1-3)

生成输出值。

![4](img/#ch05.html_co_generated_data_CO1-4)

使用高斯归一化对数据进行归一化。

![figure 05 01](img/figure_05_01.png)

###### 图 5-1\. 真实数据（实线），归一化数据（虚线）

以下 Python 代码创建了 GAN 的第一个组件：*生成器*。它是一个用于估计的简单、标准的密集神经网络（DNN）：

```
In [10]: def create_generator(hu=32):
             model = Sequential()
             model.add(Dense(hu, activation='relu', input_dim=1))
             model.add(Dense(hu, activation='relu'))
             model.add(Dense(1, activation='linear'))
             return model
```

GAN 的第二个组件是*判别器*，它通过以下 Python 函数创建。该模型同样是一个简单、标准的 DNN——但这次是用于二元分类：

```
In [11]: def create_discriminator(hu=32):
             model = Sequential()
             model.add(Dense(hu, activation='relu', input_dim=1))
             model.add(Dense(hu, activation='relu'))
             model.add(Dense(1, activation='sigmoid'))
             model.compile(loss='binary_crossentropy', optimizer=Adam(),
                           metrics=['accuracy'])
             return model
```

GAN 通过将生成器和判别器模型作为输入参数来创建。对于 GAN，判别器被设置为“不可训练”——只有生成器在 GAN 中被训练：

```
In [12]: def create_gan(generator, discriminator, lr=0.001):
             discriminator.trainable = False  
             model = Sequential()
             model.add(generator)  
             model.add(discriminator)  
             model.compile(loss='binary_crossentropy',
                           optimizer=Adam(learning_rate=lr))
             return model

In [13]: generator = create_generator()  
         discriminator = create_discriminator()  
         gan = create_gan(generator, discriminator, 0.0001) 
```

![1](img/#ch05.html_co_generated_data_CO2-1)

判别器模型不被训练。

![2](img/#ch05.html_co_generated_data_CO2-2)

生成器模型首先被添加到 GAN 中。

![3](img/#ch05.html_co_generated_data_CO2-3)

判别器模型其次被添加到 GAN 中。

![4](img/#ch05.html_co_generated_data_CO2-4)

三个模型按顺序创建。

三个模型创建完毕后，就可以开始训练模型了。以下 Python 代码在多个 epoch 上训练模型，每个 epoch 使用随机采样的给定大小的批次：

```
In [14]: from numpy.random import default_rng

In [15]: rng = default_rng(seed=100)

In [16]: def train_models(y_, epochs, batch_size):
             for epoch in range(epochs):
                 # Generate synthetic data
                 noise = rng.normal(0, 1, (batch_size, 1))  
                 synthetic_data = generator.predict(noise, verbose=False)  

                 # Train discriminator
                 real_data = y_[rng.integers(0, len(y_), batch_size)]  
                 discriminator.train_on_batch(real_data, np.ones(batch_size))  
                 discriminator.train_on_batch(synthetic_data,
                                              np.zeros(batch_size))  

                 # Train generator
                 noise = rng.normal(0, 1, (batch_size, 1))  
                 gan.train_on_batch(noise, np.ones(batch_size))  

                 # Print progress
                 if epoch % 1000 == 0:
                     print(f'Epoch: {epoch}')
             return real_data, synthetic_data

In [17]: %%time
         real_data, synthetic_data = train_models(y_, epochs=5001, batch_size=32)
         Epoch: 0
         Epoch: 1000
         Epoch: 2000
         Epoch: 3000
         Epoch: 4000
         Epoch: 5000
         CPU times: user 1min 47s, sys: 10.9 s, total: 1min 58s
         Wall time: 1min 49s
```

![1](img/#ch05.html_co_generated_data_CO3-1)

生成标准正态分布的噪声……

![2](img/#ch05.html_co_generated_data_CO3-2)

……作为生成器的输入以创建合成数据。

![3](img/#ch05.html_co_generated_data_CO3-3)

从真实数据集中随机采样数据。

![4](img/#ch05.html_co_generated_data_CO3-4)

在真实数据样本上训练判别器（标签为 1）。



![5](img/#ch05.html_co_generated_data_CO3-5)

在合成数据样本上训练判别器（标签为 0）。

![6](img/#ch05.html_co_generated_data_CO3-6)

生成标准正态分布的噪声……

![7](img/#ch05.html_co_generated_data_CO3-7)

……作为生成器训练的输入。

图 5-2 展示了训练过程中的最后一个真实数据和合成数据样本。这些就是判别器所面对的数据集。仅凭肉眼观察，很难分辨这些数据集是否来自真实数据。这正是生成器所追求的目标：

```
In [18]: plt.plot(real_data, 'r', lw=1.0, label='real data (last batch)')
         plt.plot(synthetic_data, 'b:', lw=1.0, label='synthetic data (last batch)')
         plt.legend();
```

![figure 05 02](img/figure_05_02.png)

###### 图 5-2. 归一化的真实与合成数据样本

更深入的分析可以揭示 GAN 生成的合成数据集与来自数学函数的真实数据相比的统计特性。

为此，以下 Python 代码生成了多个与真实数据集长度相同的合成数据集。一些描述性统计量，如最小值、均值和最大值，可以揭示合成数据集与真实数据集的相似性。此外，数据的归一化被逆转。我们可以看到，真实数据集和合成数据集的描述性统计量差异不大：

```
In [19]: data = pd.DataFrame({'real': y}, index=x)

In [20]: N = 5  
         for i in range(N):
             noise = rng.normal(0, 1, (len(y), 1))
             synthetic_data = generator.predict(noise, verbose=False)
             data[f'synth_{i:02d}'] = scaler.inverse_transform(synthetic_data)

In [21]: data.describe().round(3)
Out[21]:           real  synth_00  synth_01  synth_02  synth_03  synth_04
         count  500.000   500.000   500.000   500.000   500.000   500.000
         mean    -0.000    -0.110    -0.107    -0.311    -0.142    -0.128
         std      3.045     2.768     2.888     2.776     2.898     3.016
         min     -8.000   -12.046   -11.748   -10.252   -10.033    -8.818
         25%     -1.000    -0.890    -1.035    -1.241    -1.119    -1.193
         50%     -0.000    -0.031    -0.035    -0.048    -0.046    -0.041
         75%      1.000     0.862     0.884     0.546     0.731     0.746
         max      8.000     9.616    11.951     8.266     7.449     9.399
```

![1](img/#ch05.html_co_generated_data_CO4-1)

生成了五个完整长度的合成数据集。

真实数据集是由一个*单调递增*函数生成的。因此，以下可视化展示了排序后的真实数据集和合成生成的数据集，即按升序从最小值到最大值排列。如图 5-3 所示，排序后的合成数据很好地捕捉了真实数据的基本形状。它在 0 附近表现得尤其好。在区间的左右两端则表现不佳。数据集的相似性通过第一个合成数据集相对较低的均方误差（MSE）得以体现。

```
In [22]: ((data.apply(np.sort)['real'] -
           data.apply(np.sort)['synth_00']) ** 2).mean()  
Out[22]: 0.22622928664937703

In [23]: data.apply(np.sort).plot(style=['r'] + N * ['b--'], lw=1, legend=False);
```

![1](img/#ch05.html_co_generated_data_CO5-1)

给定真实数据集，排序后的第一个合成数据集的 MSE。

![figure 05 03](img/figure_05_03.png)

###### 图 5-3. 真实数据（实线）与排序后的合成数据集（虚线）

## 金融示例

本节将“简单示例”中的 GAN 方法应用于金融收益率数据。生成器的目标是生成判别器无法与真实收益率数据区分开的合成收益率数据。Python 代码基本相同。

首先，获取金融数据并计算对数收益率并进行归一化：

```
In [24]: raw = pd.read_csv('https://certificate.tpq.io/rl4finance.csv',
                          index_col=0, parse_dates=True).dropna()  

In [25]: rets = raw['GLD'].iloc[-2 * 252:]  
         rets = np.log((rets / rets.shift(1)).dropna())  
         rets = rets.values  

In [26]: scaler = StandardScaler()  

In [27]: rets_ = scaler.fit_transform(rets.reshape(-1, 1)) 
```

![1](img/#ch05.html_co_generated_data_CO6-1)

从远程源获取金融数据集。

![2](img/#ch05.html_co_generated_data_CO6-2)

为给定的代码选择价格数据的子集。

![3](img/#ch05.html_co_generated_data_CO6-3)

从价格数据计算对数收益率。

![4](img/#ch05.html_co_generated_data_CO6-4)

将`pandas Series`对象转换为`numpy ndarray`对象。

![5](img/#ch05.html_co_generated_data_CO6-5)

对对数收益率应用高斯归一化。

其次，创建三个模型：生成器、判别器和 GAN 本身：

```
In [28]: rng = default_rng(100)
         tf.random.set_seed(100)

In [29]: generator = create_generator(hu=24)
         discriminator = create_discriminator(hu=24)
         gan = create_gan(generator, discriminator, lr=0.0001)
```

第三，训练模型：

```
In [30]: %time rd, sd = train_models(y_=rets_, epochs=5001, batch_size=32)
         Epoch: 0
         Epoch: 1000
         Epoch: 2000
         Epoch: 3000
         Epoch: 4000
         Epoch: 5000
         CPU times: user 1min 44s, sys: 10.6 s, total: 1min 55s
         Wall time: 1min 45s
```

第四，生成合成数据。图 5-4 展示了真实对数收益率和一个合成数据集以供比较：

```
In [31]: data = pd.DataFrame({'real': rets})

In [32]: N = 25

In [33]: for i in range(N):
             noise = np.random.normal(0, 1, (len(rets_), 1))  
             synthetic_data = generator.predict(noise, verbose=False)  
             data[f'synth_{i:02d}'] = scaler.inverse_transform(synthetic_data)  

In [34]: res = data.describe().round(4)  
         res.iloc[:, :5]  
Out[34]:            real  synth_00  synth_01  synth_02  synth_03
         count  503.0000  503.0000  503.0000  503.0000  503.0000
         mean     0.0002    0.0003    0.0007   -0.0001    0.0003
         std      0.0090    0.0088    0.0082    0.0084    0.0084
         min     -0.0302   -0.0269   -0.0385   -0.0277   -0.0246
         25%     -0.0052   -0.0052   -0.0044   -0.0054   -0.0046
         50%      0.0003   -0.0004    0.0007    0.0001    0.0008
         75%      0.0054    0.0059    0.0062    0.0045    0.0051
         max      0.0316    0.0263    0.0275    0.0321    0.0306

In [35]: data.iloc[:, :2].plot(style=['r', 'b--', 'b--'], lw=1, alpha=0.7);
```

![1](img/#ch05.html_co_generated_data_CO7-1)

生成随机合成数据。

![2](img/#ch05.html_co_generated_data_CO7-3)

逆转换数据并存储。

![3](img/#ch05.html_co_generated_data_CO7-4)

显示真实和合成数据的描述性统计。

![figure 05 04](img/figure_05_04.png)

###### 图 5-4. 真实与合成对数收益率

以下 Python 代码基于直方图比较了真实和合成对数收益率（参见图 5-5）。直方图显示出高度的相似性：

```
In [36]: data['real'].plot(kind='hist', bins=50, label='real',
                           color='r', alpha=0.7)
         data['synth_00'].plot(kind='hist', bins=50, alpha=0.7,
                           label='synthetic', color='b', sharex=True)
         plt.legend();
```

![figure 05 05](img/figure_05_05.png)



###### 图 5-5. 真实与合成对数收益率的直方图

图 5-6 提供了另一种比较，这次是基于真实与合成对数收益率的经验累积分布函数（CDF）：

```
In [37]: plt.plot(np.sort(data['real']), 'r', lw=1.0, label='real')
         plt.plot(np.sort(data['synth_00']), 'b--', lw=1.0, label='synthetic')
         plt.legend();
```

![figure 05 06](img/figure_05_06.png)

###### 图 5-6. 真实与合成对数收益率的累积分布函数

最后，以下 Python 代码可视化了累积真实总收益率以及若干合成累积对数收益率时间序列。真实金融时间序列看起来像是由 GAN 生成的。如果没有视觉上的高亮标记，它确实可能与其他过程无法区分（参见图 5-7）。

```
In [38]: sn = N
         data.iloc[:, 1:sn + 1].cumsum().apply(np.exp).plot(
             style='b--', lw=0.7, legend=False)
         data.iloc[:, 1:sn + 1].mean(axis=1).cumsum().apply(
             np.exp).plot(style='g', lw=2)
         data['real'].cumsum().apply(np.exp).plot(style='r', lw=2);
```

![figure 05 07](img/figure_05_07.png)

###### 图 5-7. 真实与合成累积对数收益率序列

## 柯尔莫哥洛夫-斯米尔诺夫检验

[柯尔莫哥洛夫-斯米尔诺夫（KS）检验](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test)是一种统计检验，用于回答以下问题：“给定的数据样本来自给定分布的可能性有多大？”。^(1) 这一描述非常适用于本章的情况。已知一个金融工具历史收益率的频率分布，这是一切的起点。基于这些历史收益率训练了一个 GAN。然后，GAN 生成多个合成收益率样本。问题是——应用 KS 检验——一个给定的合成样本来自历史观测收益率原始分布的可能性有多大？换句话说，生成器不仅能欺骗判别器，还能欺骗 KS 检验吗？

以下 Python 代码对合成生成的数据样本实施了 KS 检验。结果显示，在所有情况下，KS 检验都表明样本很可能来自原始分布。图 5-8 显示了 KS 检验 *p*−值的频率分布。所有 *p*−值都高于 0.05 的阈值（垂直线）——在许多情况下，这些值显著大于阈值。GAN 似乎在欺骗 KS 检验以表明合成样本来自原始分布方面做得非常出色。

```
In [39]: from scipy import stats

In [40]: pvs = list()
         for i in range(N):
             pvs.append(stats.kstest(data[f'synth_{i:02d}'], data['real']).pvalue)
         pvs = np.array(pvs)

In [41]: np.sort((pvs > 0.05).astype(int))
Out[41]: array([1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
          1,
                1, 1, 1])

In [44]: sum(np.sort(pvs > 0.05)) / N
Out[44]: 1.0

In [43]: plt.hist(pvs, bins=100)
         plt.axvline(0.05, color='r');
```

![figure 05 08](img/figure_05_08.png)

###### 图 5-8. KS 检验 *p*−值的直方图

## GAN 的威力

使用 GAN 方法生成合成时间序列数据似乎是一个极好的方法。可视化通常无法让人类观察者区分真实数据和合成数据。深度神经网络（DNN），即判别器，也无法正确区分这些数据集。此外，正如本节所示，传统且广泛使用的统计检验也无法正确区分真实数据和合成数据。因此，对于强化学习（RL）项目，GAN 似乎提供了一种选择，可以生成理论上无限多的合成数据集，这些数据集具备目标原始数据集的所有特性。

## 结论

神经网络可以被训练来生成与真实金融数据相似，甚至无法区分的数据。本章介绍了基于从确定性数学函数生成的简单样本数据的 GAN。然后展示了如何将相同的 GAN 架构应用于真实金融时间序列的对数收益率。结果是获得了理论上无限数量的生成金融时间序列，可用于强化学习或其他金融应用。Creswell 等人（2017）提供了 GAN 的早期概述，而 Eckerli 和 Osterrieder（2021）则特别针对金融领域的 GAN 进行了概述。

乍一看，GAN 似乎与第 4 章的蒙特卡洛模拟方法非常相似。然而，存在重大差异。蒙特卡洛模拟通常依赖于相对简单、简约的数学模型。可以选择几个参数来反映待模拟真实金融时间序列的某些统计事实。其中一种方法是将模型参数校准到待模拟价格序列的金融工具的流动性交易期权价格上。^(2)

另一方面，GAN 学习的是待合成生成的对数收益率的完整分布。生成器 DNN 的训练是在与判别器 DNN 的竞争中进行的，因此生成器在模仿历史分布方面变得越来越好。同时，判别器在区分真实样本和合成对数收益率样本方面也得到改进。两个 DNN 都有望在训练过程中得到改进，以整体上取得良好结果。

下一部分及后续章节将讨论 DQL 算法在典型动态金融问题中的应用。它们利用本部分介绍的方法，为 DQL 智能体的训练和测试提供尽可能多的数据样本。

## 参考文献

本章引用的书籍和文章：

*   Ecerkli, Florian and Joerg Osterrieder (2021): “Generative Adversarial Networks in Finance: An Overview.” [*https://ssrn.com/abstract=3864965*](https://ssrn.com/abstract=3864965).

*   Creswell, Antonia et al. (2017): “Generative Adversarial Networks: An Overview.” [*https://arxiv.org/abs/1710.07035*](https://arxiv.org/abs/1710.07035).

*   Goodfellow, Ian et al. (2014): “Generative Adversarial Nets.” [*https://arxiv.org/abs/1406.2661*](https://arxiv.org/abs/1406.2661).

*   Hilpisch, Yves (2015): *Derivatives Analytics with Python—​Data Analysis, Models, Simulation, Calibration and Hedging.* John Wiley & Sons, Chichester.

*   Kolmogorov, Andrey (1933): “Sulla Determinazione Empirica di una Legge di Distribuzione.” *Giornale dell’Istituto Italiano degli Attuari*, Vol. 4, 83–91.

^(1) KS 检验可追溯到 Kolmogorov 早在 1933 年发表的开创性论文。

^(2) Hilpisch (2015) 提供了在期权定价和对冲背景下，用于蒙特卡洛模拟的随机模型校准的详细信息。

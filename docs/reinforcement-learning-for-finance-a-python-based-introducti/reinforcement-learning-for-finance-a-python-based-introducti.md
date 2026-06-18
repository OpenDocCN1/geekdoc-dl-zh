

# Python 金融强化学习入门指南


> “《金融强化学习》是任何渴望学习并应用强化学习于现实金融领域的人不可或缺的资源。本书巧妙地弥合了理论与实践之间的鸿沟，提供了清晰的解释和详细的Python代码。对于希望在这一前沿领域深化和提升技术专长的学生、学者和从业者来说，这是一本必读之作。”

伊维利娜·波波娃
德克萨斯州立大学金融学教授

强化学习（RL）已在人工智能领域取得了多项突破。仅深度Q学习（DQL）算法的应用，就帮助人们开发出了在街机游戏和棋盘游戏中达到超人类水平的智能体。近年来，强化学习、DQL以及类似方法在金融研究相关的出版物中日益流行。

本书是最早探索将强化学习方法应用于金融领域的著作之一。

作者伊夫·希尔皮施是The Python Quants的创始人兼首席执行官，他以简洁的方式为你提供了所需的背景知识。机器学习从业者、金融交易员、投资组合经理、策略师和分析师将重点关注这些算法以独立Python代码形式的实现，以及它们在重要金融问题上的应用。

本书涵盖：

- 强化学习
- 深度Q学习
- 演员-评论家算法
- 这些算法的Python实现
- 如何将这些算法应用于算法交易、动态对冲和动态资产配置等金融问题

本书是该主题的理想参考书。你会阅读它一次，根据你的需求或想法修改示例，并在处理金融强化学习时随时参考它。

伊夫·希尔皮施博士是The Python Quants的创始人兼首席执行官，该组织专注于利用开源技术进行金融数据科学、人工智能、资产管理、算法交易和计算金融。他还是Python金融证书（CPF）项目的主任。

# 前言

> 告诉我，我会忘记。教导我，我会记住。让我参与，我会学习。
—本杰明·富兰克林

强化学习（RL）已在人工智能领域实现了多项突破。RL的关键算法之一是深度Q学习（DQL），它可应用于大量动态决策问题。流行的例子包括街机游戏和棋盘游戏（如围棋），在这些游戏中，RL和DQL算法在许多情况下已达到超人类水平。尽管专家们曾认为此类壮举在未来几十年内都不可能实现，但这常常成为现实。

金融是一门理论与实践紧密相连的学科。理论进展通常能迅速应用于实践领域。金融中的许多问题都是动态决策问题，例如随时间推移的资产最优配置。因此，一方面，将DQL应用于金融问题在理论上很有趣。另一方面，在金融市场中应用此类算法通常也相当容易和直接——通常在经过一些彻底测试之后。

近年来，金融研究中关于将RL、DQL及相关方法应用于金融的出版物数量大幅增长。然而，对于那些寻求这一激动人心领域应用入门的人来说，几乎没有以书籍形式存在的资源——除了纯理论著作。本书填补了这一空白，它以简洁的方式提供所需的背景知识，并专注于以独立Python代码形式实现这些算法，以及将其应用于重要的金融问题。

## 目标读者

本书旨在作为一本简洁的、基于Python的入门指南，介绍应用于金融领域的RL和DQL的主要思想和要素。它应该对学生和学者，以及寻求现有金融替代方案的从业者都有用。

理论与算法。本书假定读者具备Python编程语言、面向对象编程以及数据科学和机器学习中常用的主要Python包（如NumPy、pandas、matplotlib、scikit-learn和TensorFlow）的基础知识。

## 本书概览

本书包含以下章节：

*第1章*
第一章侧重于通过与四个主要示例的交互进行学习：概率匹配、贝叶斯更新、强化学习（RL）和深度Q学习（DQL）。

*第2章*
第二章介绍了动态规划（DP）的概念，并将DQL讨论为求解DP问题近似解的一种方法。主要主题是通过执行一系列动作并迭代更新最优策略，来推导最大化给定目标函数的最优策略。本章基于一个DQL智能体进行说明，该智能体学习玩来自Gymnasium Python包的*CartPole*游戏。

*第3章*
第三章构建了第一个金融环境，允许第二章中的DQL智能体学习一个金融预测游戏。尽管该环境在形式上复制了*CartPole*游戏的API，但它缺少一些成功应用强化学习所需的重要特征。

*第4章*
第四章关于基于蒙特卡洛模拟（MCS）方法的数据增强，讨论了向历史数据添加噪声以及模拟随机过程。

*第5章*
第五章介绍了生成对抗网络（GANs），用于合成生成时间序列数据，这些数据具有与训练GAN的历史时间序列数据相似的统计特征。

*第6章*
基于第三章的示例，本章将DQL应用于基于预测下一个价格变动方向的算法交易问题。

## 第7章

第七章关于在Black-Scholes-Merton（1973）模型中学习欧式期权的最优动态对冲策略。换句话说，目标是期权的Delta对冲或动态复制。

# 第8章

本章将DQL应用于资产管理中的三个经典示例：一个风险资产和一个无风险资产、两个风险资产以及三个风险资产。问题在于如何动态分配资金到可用资产，以最大化利润目标或风险调整后收益（夏普比率）。

# 第9章

第九章关于股票大额头寸的最优清算。在给定的风险厌恶水平下，需要最小化总执行成本。此用例与其他用例的不同之处在于，所有动作通过一个额外的约束紧密相连。本章还介绍了一种额外的强化学习算法，即演员-评论家（actor-critic）实现。

## 第10章

本书的最后一章提供了一些总结性评述，并概述了如何改进书中介绍的示例。

## 关于本书中的代码

本书中的代码主要使用TensorFlow 2.13开发。读者可以直接在*The Python Quants' Quant Platform*上运行代码，无需额外安装——只需免费注册即可。该平台允许读者轻松执行代码并重现书中呈现的结果。代码也可下载到本地运行。计划未来进行更新，例如支持更新的TensorFlow版本。此外，Quant平台提供用户论坛访问权限，读者可以在其中提问并获得与本书所有主题相关的支持。

## 本书中使用的约定

本书使用以下排版约定：

*斜体*
表示新术语、URL、电子邮件地址、文件名和文件扩展名。

等宽字体
用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**等宽粗体**
显示用户应按字面意思输入的命令或其他文本。

*等宽斜体*
显示应替换为用户提供的值或由上下文确定的值的文本。

![](img/01065ef05b3a9e58bade4428417683bf_11_0.png)

此元素表示提示或建议。

![](img/01065ef05b3a9e58bade4428417683bf_11_1.png)

此元素表示一般说明。

![](img/01065ef05b3a9e58bade4428417683bf_11_2.png)

此元素表示警告或注意事项。

## 使用代码示例

补充材料（代码示例、练习等）可在 [https://rl4f.pqp.io](https://rl4f.pqp.io) 下载。

如果您对使用代码示例有技术问题或遇到问题，请发送电子邮件至 [bookquestions@oreilly.com](mailto:bookquestions@oreilly.com)。

本书旨在帮助您完成工作。通常，如果本书提供了示例代码，您可以在程序和文档中使用它。除非您要复制代码的大部分，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发O'Reilly书籍中的示例确实需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量的示例代码纳入产品文档确实需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和ISBN。例如，本书的署名应为“*Reinforcement Learning for Finance* by Yves Hilpisch (O’Reilly). Copyright 2025 Yves Hilpisch, 978-1-098-16914-5。”

如果您觉得您对代码示例的使用超出了合理使用或上述许可范围，请随时通过 *permissions@oreilly.com* 联系我们。

## O’Reilly在线学习

40多年来，*O’Reilly Media* 一直提供技术和商业培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O’Reilly的在线学习平台为您提供按需访问的直播培训课程、深入的学习路径、交互式编码环境以及来自O’Reilly和200多家其他出版商的大量文本和视频。欲了解更多信息，请访问 *http://oreilly.com*。

## 如何联系我们

请将有关本书的评论和问题寄给出版商：

O’Reilly Media, Inc.
1005 Gravenstein Highway North
Sebastopol, CA 95472
800-889-8969 (in the United States or Canada)
707-827-7019 (international or local)
707-829-0104 (fax)
*support@oreilly.com*
*https://oreilly.com/about/contact.html*

我们有一个本书的网页，上面列出了勘误、示例和任何其他信息。您可以通过 *https://oreil.ly/RL-for-finance* 访问此页面。

有关我们书籍和课程的新闻和信息，请访问 *https://oreilly.com*。

在LinkedIn上找到我们：*https://linkedin.com/company/oreilly-media*

在YouTube上观看我们：*https://youtube.com/oreillymedia*

## 致谢

本书的内容通过一系列在线网络研讨会、[CPF项目](https://example.com)内的课程以及在欧洲和美国各地会议上的研讨会逐步发展而来。我衷心感谢所有参与者，他们宝贵的反馈帮助塑造了本书的最终版本。

特别感谢Ivilina Popova博士，她对金融部分和全书提出了富有洞察力的反馈。她的贡献对于完善内容至关重要。我也感谢整个O’Reilly团队的专业精神和持续支持。他们的建设性意见和深思熟虑的建议使手稿得到了显著改进。

本书献给Sandra和Henry。献给Sandra，感谢她在这段旅程中坚定不移的爱与支持。献给Henry，希望这部作品能激励他学习数据科学和人工智能，并激发他的学习热情。

## 第一部分
基础篇

本书第一部分涵盖强化学习的基础知识并提供背景信息。共包含三章：

-   第1章聚焦于通过交互进行学习，介绍了四个主要示例：概率匹配、贝叶斯更新、强化学习（RL）和深度Q学习（DQL）。
-   第2章介绍了动态规划（DP）的概念，并将DQL作为求解DP问题近似解的一种方法进行讨论。其主要主题是通过执行一系列动作并迭代更新最优策略，来推导最大化给定目标函数的最优策略。DQL的说明基于Gymnasium Python包中的CartPole游戏。
-   第3章构建了一个初步的金融环境，允许第2章中的DQL智能体学习一个金融预测游戏。尽管该环境在形式上复制了CartPole的API，但它缺少一些成功应用RL所需的重要特性。

## 第1章
通过交互学习

> 当我们思考学习的本质时，通过与环境互动来学习的想法可能是我们最先想到的。
—Sutton and Barto (2018)

对于人类和动物而言，*学习*几乎和呼吸一样基础。它是一种持续发生且大多无意识的过程。学习有不同的形式。对于本书涵盖的主题而言，最重要的一种学习形式是基于*与环境的互动*。

与环境的互动为学习者——或下文所称的*智能体*——提供了反馈，这些反馈可用于更新其知识或精炼技能。在本书中，我们主要关注学习关于环境的可量化事实，例如赢得赌注的概率或某个动作产生的奖励。

下一节将讨论贝叶斯学习，作为通过交互进行学习的一个例子。第11页的“强化学习”介绍了通过RL实现的人工智能突破。它还描述了RL的主要构建模块。第16页的“深度Q学习”解释了DQL的两个主要特征，DQL是本书后续部分最重要的算法。

### 贝叶斯学习

两个例子说明了通过与环境互动进行学习：抛掷一枚有偏硬币和投掷一个有偏骰子。这些例子基于这样一个想法：一个智能体反复对有偏赌博的结果下注（并记住所有结果），可以逐次学习赌博的偏差，从而学习下注的最优策略。从这个意义上说，该想法利用了贝叶斯更新。贝叶斯定理和贝叶斯更新可以追溯到18世纪（Bayes and Price 1763）。关于贝叶斯统计的现代Python讨论可参见Downey (2021)。

### 抛掷有偏硬币

假设一个简单的游戏：对抛掷有偏硬币的结果下注。作为基准，首先考虑无偏硬币的特殊情况。允许智能体免费对抛币结果下注。例如，一个智能体可以随机选择正面或反面下注。如果智能体获胜，奖励为1美元；如果失败，则没有奖励。智能体的目标是最大化总奖励。以下Python代码模拟了多个序列，每个序列包含100次下注：

```
In [1]: import numpy as np
       from numpy.random import default_rng
       rng = default_rng(seed=100)

In [2]: ssp = [1, 0] ①

In [3]: asp = [1, 0] ②

In [4]: def epoch():
           tr = 0
           for _ in range(100):
               a = rng.choice(asp) ③
               s = rng.choice(ssp) ④
               if a == s:
                   tr += 1 ⑤
           return tr

In [5]: rl = np.array([epoch() for _ in range(250)]) ⑥
       rl[:10]
Out[5]: array([56, 47, 48, 55, 55, 51, 54, 43, 55, 40])

In [6]: rl.mean() ⑦
Out[6]: 49.968
```

① 状态空间，1代表正面，0代表反面
② 动作空间，1代表押注正面，0代表押注反面
③ 随机下注
④ 随机抛币
⑤ 赢得下注的奖励
⑥ 模拟多个下注序列
⑦ 平均总奖励

在这个基准案例中，平均总奖励接近50。仅押注正面或仅押注反面也可能达到相同的结果。

现在假设硬币是有偏的，正面在80%的抛币中出现。仅押注正面，100次下注的平均总奖励约为80美元。仅押注反面，平均总奖励约为20美元。但随机下注策略呢？以下Python代码模拟了这种情况：

```
In [7]: ssp = [1, 1, 1, 1, 0]  ❶

In [8]: asp = [1, 0]  ❷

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

❶ 有偏的状态空间
❷ 与之前相同的动作空间

尽管现在硬币高度有偏，但随机下注策略的平均总奖励与基准案例大致相同。这听起来可能违反直觉。然而，预期胜率由 0.8·0.5 + 0.2·0.5 = 0.5 给出。换句话说，当押注正面时，胜率为80%；当押注反面时，胜率为20%。综合来看，平均总奖励与之前相同。因此，如果不学习，智能体无法利用这种偏差。

另一方面，一个学习型智能体可以通过基于其观察到的先前结果来制定下注策略，从而获得优势。为此，只需记录所有观察到的结果，并从所有先前结果的集合中随机选择即可。在这种情况下，偏差体现在智能体随机押注正面与反面的次数上。接下来的Python代码说明了这种简单的学习策略：

```
In [12]: ssp = [1, 1, 1, 1, 0]

In [13]: def epoch(n):
            tr = 0
            asp = [0, 1]  ❶
            for _ in range(n):
                a = rng.choice(asp)
                s = rng.choice(ssp)
                if a == s:
                    tr += 1
                asp.append(s) ②
            return tr
```

```
In [14]: rl = np.array([epoch(100) for _ in range(250)])
        rl[:10]
Out[14]: array([71, 65, 67, 69, 68, 72, 68, 68, 77, 73])
```

```
In [15]: rl.mean()
Out[15]: 66.78
```

❶ 初始动作空间
② 用观察到的结果更新动作空间

通过记忆和学习，智能体实现了约66.80美元的平均总奖励——相比不学习的随机策略有了显著改进。这接近于 $(0.8^2 + 0.2^2) \cdot 100 = 68$ 的期望值。

这种策略虽然不是最优的，但在涉及人类的实验中经常被观察到——也许有些令人惊讶的是，在动物中也是如此。它被称为*概率匹配*。

另一方面，智能体可以通过简单地押注从过去结果推导出的最可能结果来做得更好。以下Python代码实现了这种策略：

```
In [16]: from collections import Counter

In [17]: ssp = [1, 1, 1, 1, 0]

In [18]: def epoch(n):
            tr = 0
            asp = [0, 1] ①
            for _ in range(n):
                c = Counter(asp) ②
                a = c.most_common()[0][0] ③
                s = rng.choice(ssp)
                if a == s:
                    tr += 1
                asp.append(s) ④
            return tr
```

```
In [19]: rl = np.array([epoch(100) for _ in range(250)])
        rl[:10]
Out[19]: array([81, 70, 74, 77, 82, 74, 81, 80, 77, 78])
```

```
In [20]: rl.mean()
Out[20]: 78.828
```

① 初始动作空间
② 动作空间元素的频率
③ 选择频率最高的动作
④ 用观察到的结果更新动作空间

在这种情况下，赌徒实现了78.50美元的平均总奖励，接近80美元的理论最优值。在此背景下，这种策略似乎是最优的。

![](img/01065ef05b3a9e58bade4428417683bf_20_0.png)

### 概率匹配

Koehler and James (2014) 报告了分析概率匹配、效用最大化和其他类型决策策略的研究结果。¹ 这些研究共涉及1,557名大学生。² 研究人员发现，概率匹配是最常被选择的策略，或者与效用最大化策略并列第二。

研究人员还发现，效用最大化策略通常由“认知能力最强的参与者”选择。他们通过学术能力倾向测试（SAT）分数、数学经验综合分数和所修大学统计课程数量来近似认知能力。

正如决策中常见的情况，人类可能需要正式的培训和经验，才能克服那些感觉自然但并非最优的冲动和行为，以达到最佳结果。

### 投掷有偏骰子

作为另一个例子，考虑一个有偏骰子。对于这个骰子，结果为4的概率应是六面骰子上任何其他数字的五倍。以下Python代码模拟了对骰子结果进行600次下注的序列，其中赢得下注奖励1美元，输掉下注则没有奖励：

> 1 效用最大化是一个经济学原理，它描述了智能体在给定其偏好、约束（如收入或预算）和可用选项的情况下，选择最佳可用选项以实现最高满意度或效用的过程。

> 2 现代心理学是一门特别关注大学生而非普遍人类的学科。例如，Hanel and Vione (2016) 得出结论，“总之，我们的结果表明，从学生推广到公众可能存在问题……因为学生与公众的差异大多是随机的。”

In [21]: ssp = [1, 2, 3, 4, 4, 4, 4, 4, 5, 6] ❶

In [22]: asp = [1, 2, 3, 4, 5, 6] ❷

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

❶ 有偏的状态空间

❷ 无信息的动作空间

在没有学习的情况下，随机下注策略的平均总奖励约为100。如果对有偏的骰子有完美的信息，智能体可以期望获得约300的平均总奖励，因为它将在600次下注中赢得约50%。

通过概率匹配，智能体不会达到完美的结果——就像有偏的硬币情况一样。然而，智能体可以将平均总奖励提高75%以上，如下方的Python代码所示：

In [26]: def epoch():
            tr = 0
            asp = [1, 2, 3, 4, 5, 6] ❶
            for _ in range(600):
                a = rng.choice(asp)
                s = rng.choice(ssp)
                if a == s:
                    tr += 1
                asp.append(s) ❷
            return tr

In [27]: rl = np.array([epoch() for _ in range(250)])
         rl[:10]
Out[27]: array([182, 174, 162, 157, 184, 167, 190, 208, 171, 153])

In [28]: rl.mean()
Out[28]: 176.296

❶ 初始动作空间
❷ 动作空间的更新

平均总奖励增加到约176，这与该策略的期望值$(0.5^2 + 0.1^2 \cdot 5) \cdot 600 = 180$相差不远。

与有偏的硬币投掷游戏一样，智能体再次可以通过简单地选择更新后的动作空间中频率最高的动作来做得更好，如下方的Python代码所证实。平均总奖励297非常接近理论最大值300：

In [29]: def epoch():
        tr = 0
        asp = [1, 2, 3, 4, 5, 6] ❶
        for _ in range(600):
            c = Counter(asp) ❷
            a = c.most_common()[0][0] ❸
            s = rng.choice(ssp)
            if a == s:
                tr += 1
            asp.append(s) ❹
        return tr

In [30]: rl = np.array([epoch() for _ in range(250)])
        rl[:10]
Out[30]: array([305, 288, 312, 306, 318, 302, 304, 311, 313, 281])

In [31]: rl.mean()
Out[31]: 297.204

❶ 初始动作空间。
❷ 动作空间元素的频率。
❸ 选择频率最高的动作。
❹ 根据观察到的结果更新动作空间。

## 贝叶斯更新

前面小节中的Python代码和模拟方法为实现智能体通过玩一个可能有偏的游戏进行学习提供了一种简单的方式。换句话说，通过与下注环境的交互，智能体可以更新其对相关概率的估计。

因此，该过程可以解释为概率的*贝叶斯更新*——例如，以找出硬币的偏差。³ 以下讨论基于硬币投掷游戏来阐述这一见解。

假设正面（h）的概率为$P(h) = \alpha$，相应地反面（t）的概率为$P(t) = 1 - \alpha$。假设硬币投掷是根据二项分布独立同分布（IID）的。假设一个实验产生了$f_h$次正面和$f_t$次反面。此外，假设二项系数由以下公式给出：

$$B = \binom{f_h + f_t}{f_h}$$

在这种情况下，我们得到$P(E \mid \alpha) = B \cdot \alpha^{f_h} \cdot (1 - \alpha)^{f_t}$作为实验产生假设观察结果的概率。$E$代表观察到$f_h$次正面和$f_t$次反面的事件。

根据实验结果推导$\alpha$的合适值的一种方法是*最大似然估计*（MLE）。MLE的目标是找到一个使$P(E \mid \alpha)$最大化的值$\alpha$。需要解决的问题如下：

$$\begin{aligned} \alpha^{MLE} &= \underset{\alpha}{\arg\max} P(E \mid \alpha) \\ &= \underset{\alpha}{\arg\max} \ln P(E \mid \alpha) \\ &= \underset{\alpha}{\arg\max} \ln \left(B \cdot \alpha^{f_h} \cdot (1 - \alpha)^{f_t}\right) \\ &= \underset{\alpha}{\arg\max} \ln B + f_h \ln \alpha + f_t \ln (1 - \alpha) \end{aligned}$$

由此，通过对$\alpha$求一阶导数并令其等于零来推导最优估计量：

$$\begin{aligned} \frac{d}{d\alpha} P(E \mid \alpha) &= 0 \\ f_h \frac{d}{d\alpha} \ln \alpha + f_t \frac{d}{d\alpha} \ln (1 - \alpha) &= 0 \\ \frac{f_h}{\alpha} - \frac{f_t}{1 - \alpha} &= 0 \end{aligned}$$

> 3 关于金融中贝叶斯方法的全面概述，请参见Rachev等人（2008年）。

简单的推导得出以下最大似然估计量：

$$\alpha^{MLE} = \frac{f_h}{f_h + f_t}$$

$\alpha^{MLE}$是实验中正面次数除以总投掷次数的频率。这就是通过模拟方法逐次投掷学习到的，也就是说，通过一个智能体连续下注硬币投掷的结果并记住之前的结果。

换句话说，智能体已经逐步地、逐次下注地实现了贝叶斯更新，在足够多的下注后，得到了一个接近$\alpha^{MLE}$的数值估计量$\hat{\alpha}$，即$\hat{\alpha} \approx \alpha^{MLE}$。

## 强化学习

强化学习（RL）是一种机器学习（ML）算法，它依赖于智能体与环境的交互。这一方面类似于智能体玩一个可能有偏的游戏并学习相关概率。然而，RL算法更通用且能力更强，因为智能体可以从高维输入中学习以完成复杂任务。

虽然学习模式——*交互*或*试错*——不同于其他ML方法，但目标仍然是相同的。Mitchell（1997）将ML定义如下：

> 如果一个计算机程序在任务$T$上的性能（由$P$衡量）随着经验$E$而提高，则称该程序从经验$E$中学习，针对某类任务$T$和性能度量$P$。

![](img/01065ef05b3a9e58bade4428417683bf_24_0.png)

## 强化学习

大多数关于ML的书籍都侧重于监督和无监督学习算法，但RL是最接近人类和动物学习方式的学习方法：即通过与环境的反复交互并接收正面（强化）或负面（惩罚）反馈。这种序列化方法比从通常数量非常大的标记或未标记示例中同时学习更接近人类学习。

本节提供一些关于RL的一般背景，而下一章将介绍更多技术细节。Sutton和Barto（2018）提供了RL方法和算法的全面概述。在高层次上，他们这样描述RL：

强化学习是关于从交互中学习如何行动以实现目标。强化学习智能体及其环境在一系列离散的时间步长上进行交互。

## 主要突破

在人工智能研究和实践中，过去10年中有两类算法经历了迅猛发展：*深度神经网络*（DNNs）和*强化学习*。<sup>4</sup> 虽然DNNs在许多不同的应用领域取得了自己的成功故事，但它们也在现代RL算法中扮演着不可或缺的角色，例如*Q学习*（QL）。<sup>5</sup>

Gerrish（2018）的书讲述了近几十年来人工智能的几个主要成功故事——有时也是失败。在几乎所有这些故事中，DNNs都扮演着核心角色，而RL算法有时也是故事的核心部分。这些成功包括在Atari 2600游戏、国际象棋和围棋中达到超人水平的人工智能。下文将对此进行讨论。

关于RL，特别是Q学习，[DeepMind](https://deepmind.com/)公司取得了几个值得注意的突破。在Mnih等人（2013年）和Mnih等人（2015年）的报告中，该公司描述了一个所谓的深度Q学习（DQL）智能体如何通过与游戏API交互来学习玩Atari 2600游戏机<sup>6</sup>游戏，并达到超人水平。Bellemare等人（2013年）概述了这个用于训练RL智能体的流行API。

虽然掌握Atari游戏对RL智能体来说令人印象深刻，并受到AI研究人员和复古游戏玩家社区的庆祝，但关于流行棋盘游戏（如围棋和国际象棋）的突破获得了最高的公众关注和钦佩。

2014年，研究员和哲学家Nick Bostrom在他广受欢迎的书《超级智能》中预测，AI研究人员可能还需要10年才能开发出一个在围棋上达到超人水平的AI智能体：

> 围棋程序近年来以大约每年1段的速率在进步。如果这种进步速度持续下去，它们可能在大约十年内击败人类世界冠军。

然而，DeepMind的研究人员成功地利用了为玩Atari游戏而开发的DQL技术，并提出了一个名为AlphaGo的DQL智能体，该智能体在2015年首次击败了欧洲围棋冠军，甚至击败了

<sup>4</sup> Goodfellow等人（2016）的书对深度神经网络进行了全面的论述。

<sup>5</sup> 例如，参见Watkins（1989）和Watkins与Dayan（1992）的开创性著作。

<sup>6</sup> 有关该游戏机的详细历史，请参见[维基百科文章](https://en.wikipedia.org/wiki/Atari_2600)。

2016年初的世界冠军。⁷ 详细信息记录在Silver等人（2017年）的论文中。他们总结道：

> 人工智能的一个长期目标是开发一种算法，使其能够从零开始学习，在具有挑战性的领域达到超越人类的水平。最近，AlphaGo成为首个在围棋比赛中击败世界冠军的程序。AlphaGo中的树搜索利用深度神经网络评估局面并选择走法。这些神经网络通过监督学习（从人类专家走法中学习）和强化学习（通过自我对弈）进行训练。

DeepMind能够将AlphaGo的方法（主要依赖DQL智能体通过大量自我对弈游戏进行训练）推广到国际象棋和将棋等棋类游戏。DeepMind将这种通用智能体称为AlphaZero。AlphaZero最令人印象深刻之处在于，它仅通过九小时的国际象棋自我对弈训练，不仅达到了超越人类的水平，而且远超Stockfish等其他任何计算机引擎。Silver等人（2018年）的论文提供了详细信息并总结道：

> 在本文中，我们将这种方法推广为单一的AlphaZero算法，该算法能在许多具有挑战性的游戏中达到超越人类的水平。从随机对弈开始，除了游戏规则外不提供任何领域知识，AlphaZero在国际象棋、将棋（日本象棋）以及围棋中，都令人信服地击败了世界冠军程序。

该论文还提供了以下训练时间：

> 国际象棋训练持续约9小时，将棋12小时，围棋13天……

AlphaZero在国际象棋中对Stockfish的统治地位不仅因其短暂的训练时间而引人注目，还因为AlphaZero每秒评估的局面数量远少于Stockfish：

> AlphaZero在国际象棋和将棋中每秒仅搜索60,000个局面，而Stockfish则搜索6,000万个……

人们倾向于将此归因于AlphaZero获得了某种形式的战术和战略智能，而Stockfish则主要依赖暴力计算。

## 强化学习与深度学习

本小节概述的AI突破依赖于强化学习和深度学习的结合。虽然深度学习可以在许多场景中独立于强化学习应用，例如标准的监督学习和无监督学习情况，但当今的强化学习几乎完全依赖于深度学习和深度神经网络。

## 主要构建模块

要精确指出为什么DQL算法在许多计算机科学家和AI研究人员数十年来都难以攻克的领域如此成功，并非易事。然而，描述强化学习和DQL算法的主要构建模块则相对直接。

通常从一个*环境*开始。这可以是玩Atari游戏的API、下国际象棋的环境，或是在室内或室外地图导航的环境。如今，有许多这样的环境可用于高效入门强化学习。其中最受欢迎的是Gymnasium环境。⁸ 在其Github页面上，你可以看到以下描述：

> Gymnasium是一个开源的Python库，通过提供一个标准API来连接学习算法和环境，以及一套符合该API的标准环境，用于开发和比较强化学习算法。

在任何给定时刻，环境都由一个*状态*表征。状态总结了智能体在与环境交互时作为输入接收的所有相关信息，有时也包括无关信息。就国际象棋而言，所有相关棋子的棋盘位置就代表了这样一个状态。有时需要额外的输入；例如，是否已经易手。对于Atari游戏，屏幕上的像素和当前分数可以代表环境的状态。

此处的*智能体*涵盖了强化学习算法中与环境交互并从这些交互中学习的所有元素。在Atari游戏的语境中，智能体可能代表一个玩游戏的玩家。在国际象棋的语境中，它可以是执白或执黑的玩家。

智能体可以从一个通常有限的允许动作集合中选择一个*动作*。在Atari游戏中，向左或向右移动可能是允许的动作。在国际象棋中，规则集规定了允许动作的数量和类型。

给定智能体的动作，环境的状态会更新。这样一次更新通常称为一个*步*。步的概念足够通用，可以涵盖两个步之间异构和同构的时间间隔。例如，在Atari游戏中，通过相当短的、同构的时间间隔（在“游戏时钟”上）模拟与游戏环境的实时交互，而国际象棋选手在决定下一步棋（执行下一个动作）所需时间方面则有相当大的灵活性。

根据智能体选择的动作，会获得一个*奖励或惩罚*。对于Atari游戏，分数是典型的奖励。在国际象棋中，情况往往更为微妙，因为必须对当前棋子的棋盘位置进行评估。评估结果的改善代表奖励，而评估结果的恶化则代表惩罚。

在强化学习中，假设智能体最大化一个*目标函数*。在Atari游戏中，这可以简单地是最大化获得的分数，即游戏过程中收集的分数总和。换句话说，就是追求新的“最高分”。在国际象棋中，则是将死对手，例如通过棋盘位置的无限评估分数来表示。

*策略*定义了智能体在给定环境的特定状态下采取哪个动作。这是通过为所有可能的状态和动作组合分配值——技术上是浮点数——来实现的。然后通过查找当前状态和可能动作集合中的最高值来选择最优动作。在Atari游戏中，给定由构成当前场景的所有像素表示的特定状态，策略可能指定智能体选择“向右移动”作为最优动作。在国际象棋中，给定一个特定的棋盘位置，策略可能指定将白王从c1移动到b1。

一个*回合*是从环境的初始状态到成功达成或观察到失败的一系列步骤。在Atari游戏中，这意味着从游戏开始到智能体失去所有“生命”或达成游戏最终目标。在国际象棋中，一个回合代表一整局游戏，直到分出胜负或和棋。

总之，强化学习算法具有以下构建模块：

- 环境
- 状态
- 智能体
- 动作
- 步
- 奖励
- 目标
- 策略
- 回合

## 环境建模

那句通常归于阿尔伯特·爱因斯坦的名言“事情应该尽可能简单，但不能过于简单”，可以作为设计强化学习环境及其API的指导原则。就像在科学模型的语境中一样，环境应捕捉其要涵盖现象的所有相关方面，并摒弃那些无关的方面。有时，基于这种方法可以做出巨大的简化。而在其他时候，环境必须代表手头的完整问题。例如，在下国际象棋时，所有棋子的棋盘位置都是相关的。

## 深度Q学习

深度Q学习算法有何特点？首先，QL是强化学习的一种特殊形式。从这个意义上说，强化学习算法的所有主要构建模块也适用于QL算法。DQL算法有两个具体特征。

首先，DQL算法评估智能体动作的*即时*奖励和*延迟*奖励。延迟奖励是通过评估执行该动作后展开的状态来估计的。对展开状态的评估是在假设未来所有动作都最优选择的前提下进行的。

在国际象棋中，显然仅仅评估下一步棋是远远不够的。更需要向前看几步，并评估可能随之产生的不同选择。通常，国际象棋新手很难只向前看两三步。而另一方面，有人认为国际象棋大师可以向前看多达20到30步。⁹

其次，DQL算法使用深度神经网络来近似、学习和更新最优策略。对于强化学习中大多数有趣的环境，将状态和可能动作映射到值的过程过于复杂，无法通过表格或数学函数等方式明确建模。然而，众所周知，深度神经网络具有出色的近似能力，并提供了所需的全部灵活性，以适应环境可能传达给DQL智能体的几乎任何类型的状态。

再次以国际象棋为例，据估计，包括非法走法在内，可能的走法超过10¹⁰⁰种。相比之下，宇宙中原子数量的估计值是10⁸⁰。仅计算合法走法，也有大约10⁴⁰种可能的走法，这仍然是一个相当大的数字：

⁹ 这当然取决于当前的棋盘位置。开局、中局和残局之间存在差异。

In [32]: cm = 10 ** 40
        print(f'{cm:,}')
10,000,000,000,000,000,000,000,000,000,000,000,000

这表明，在几乎所有有趣的强化学习案例中，只有对最优策略的*近似*才是可行的。

## 结论

本章聚焦于通过与环境*交互学习*。这是在人类和动物身上都能观察到的自然现象。简单的例子展示了一个智能体如何通过反复对赌博结果下注来学习概率，从而实现贝叶斯更新。对于本书而言，强化学习算法是最重要的。本章讨论了与强化学习相关的突破及其构建模块。深度Q学习作为一种特殊的强化学习算法，其特点在于不仅考虑即时奖励，还考虑采取行动带来的延迟奖励。此外，最优策略通常由深度神经网络来近似。后续章节将更详细地介绍深度Q学习算法并广泛使用它。

## 参考文献

- Bayes, Thomas, and Richard Price. “An Essay Towards Solving a Problem in the Doctrine of Chances. By the Late Rev. Mr. Bayes, F.R.S. Communicated by Mr. Price, in a Letter to John Canton, A.M.F.R.S.” *Philosophical Transactions of the Royal Society of London* 53 (1763): 370–418.
- Bellemare, Marc et al. “The Arcade Learning Environment: An Evaluation Platform for General Agents.” *Journal of Artificial Intelligence Research* 47, no. 1 (July 2012): 253–279.
- Bostrom, Nick. *Superintelligence: Paths, Dangers, Strategies*. Oxford, UK: Oxford University Press, 2014.
- Downey, Allen B. *Think Bayes: Bayesian Statistics in Python*. 2nd. ed. Sebastopol, CA: O’Reilly, 2021.
- Gerrish, Sean. *How Smart Machines Think*. Cambridge, MA: MIT Press, 2018.
- Goodfellow, Ian, Yoshua Bengio, and Aaron Courville. *Deep Learning*. Cambridge, MA: MIT Press, 2016.
- Hanel, Paul H. P., and Katia C. Vione. “Do Student Samples Provide an Accurate Estimate of the General Public?” *PLoS One* 11, no. 12 (2016).
- Mitchell, Tom. *Machine Learning*. New York, McGraw-Hill, 1997.
- Mnih, Volodymyr et al. “Playing Atari with Deep Reinforcement Learning”. December 19, 2013.
- Mnih, Volodymyr et al. “Human-Level Control Through Deep Reinforcement Learning.” *Nature* 518 (2015): 529–533.
- Rachev, Svetlozar et al. *Bayesian Methods in Finance*. Hoboken, NJ: John Wiley & Sons, 2008.
- Silver, David et al. “A General Reinforcement Learning Algorithm that Masters Chess, Shogi, and Go Through Self-Play.” *Science* 362, no. 6419 (2018): 1140–1144.
- Silver, David et al. “Mastering the Game of Go Without Human Knowledge.” *Nature* 550 (2017): 354–359.
- Sutton, Richard S., and Andrew G. Barto. *Reinforcement Learning: An Introduction*. 2nd ed. Cambridge and London: MIT Press, 2018.
- Watkins, Christopher. “Learning from Delayed Rewards.” PhD diss., University of Cambridge, 1989.
- Watkins, Christopher, and Peter Dayan. “Q-Learning.” *Machine Learning* 8 (1992): 279-282.
- West, Richard F., and Keith E. Stanovich. “Is Probability Matching Smart? Associations Between Probabilistic Choices and Cognitive Ability.” *Memory & Cognition* 31, no. 2 (March 2003): 243–251.

# 第2章
## 深度Q学习

> 像人类一样，我们的智能体通过自主学习来获得成功的策略，从而实现最大的长期回报。这种仅通过奖励或惩罚进行试错学习的范式，被称为强化学习（RL）。¹
—DeepMind (2016)

上一章介绍了深度Q学习（DQL）作为人工智能中一种通过与环境交互进行学习的主要算法。本章将提供更多关于DQL算法的细节。它使用Gymnasium Python包中的CartPole环境来说明如何通过API与游戏环境进行交互。同时，它还将实现一个DQL智能体，将其封装为一个独立的Python类，作为后续应用于金融环境的DQL智能体的蓝图。

然而，在将重点转向DQL之前，本章将讨论经济学和金融学中的一般决策问题。动态规划被引入作为解决动态决策问题的机制。这为DQL算法的应用提供了背景，因为DQL算法可以被视为动态规划问题的近似解法。

第20页的“决策问题”根据不同的特征对经济学和金融学中的决策问题进行了分类。第21页的“动态规划”聚焦于一种特殊类型的决策问题：所谓的有限视界马尔可夫动态规划问题。第24页的“Q学习”概述了Q学习的主要元素，并解释了深度神经网络在此背景下的作用。最后，第26页的“CartPole示例”通过使用CartPole游戏API和一个实现为Python类的DQL智能体，说明了DQL的设置。

## 决策问题

在经济学和金融学中，*优化*及相关技术扮演着核心角色。几乎可以说，金融无非是将优化技术系统性地应用于金融领域中出现的问题。金融中的优化问题可以区分为不同类型。主要的区分标准如下：

*离散与连续动作空间*
通过优化选择的数量或动作可以来自一个有限的、离散的选项集合（*最优选择*），或者来自一个无限的、连续的选项集合（*最优控制*）。

*静态与动态问题*
有些问题是一次性的优化问题——这些通常被称为*静态*问题。其他问题的特点是在时间上存在大量连续且相互关联的优化问题——这些被称为*动态*问题。

*有限与无限视界*
动态优化问题可以有*有限*或*无限*的视界。下棋通常具有有限视界。² 为一个家族多代人进行的遗产规划可以被视为一个具有无限视界的决策问题。气候政策可能是另一个例子。

*离散与连续时间*
一些动态问题只需要在不同时间点进行*离散决策*和优化。下棋又是一个很好的例子。其他动态问题则需要*连续决策*和优化。驾驶汽车或驾驶飞机就是司机或飞行员需要持续确保做出适当决策的例子。

鉴于第1章讨论的例子，对抛掷一枚有偏硬币的结果下注是一个具有离散动作空间的静态问题。尽管这样的下注可以重复多次，但最优下注策略与之前的下注以及下一次下注无关。另一方面，下棋是一个动态问题——具有有限视界——因为玩家需要做出一系列相互依赖的最优决策。玩家棋子在棋盘上的当前位置取决于玩家（和对手）之前的走法。未来的走法选项（在动作空间中）取决于玩家当前选择的走法。

² 例如，重复规则防止了无限期棋局的可能性。如果棋子最终三次出现在相同的棋盘位置（即相同的方格），玩家可以要求和棋。

总之，由于两种情况下的动作空间都是有限的，硬币投掷下注是一个离散的静态优化问题，而下棋则是一个具有有限视界的离散动态优化问题。

## 动态规划

一种重要的动态优化问题是*有限视界马尔可夫动态规划问题*（FHMDP）。一个FHMDP可以由以下元组形式化描述：³

```
{S, A, T, (r_t, f_t, Φ_t)_{t=0}^T}
```

*S*是问题的*状态空间*，其通用元素为*s*。*A*是问题的*动作空间*，其通用元素为*a*。*T*是一个正整数，代表问题的*有限视界*。

对于每个需要选择动作的时间点*t* ∈ {0,1,...,T}，有两个相关的函数和一个相关的关系。*奖励函数*将状态和动作映射到一个实数值的奖励。如果智能体在时间*t*处于状态*s_t*时选择动作*a_t*，它将获得奖励*r_t*：

```
r_t : S × A → ℝ
```

*转移函数*将状态和动作映射到另一个状态。该函数模拟了在采取动作*a_t*时，从状态*s_t*到状态*s_{t+1}*的步骤：

```
f_t : S × A → S
```

最后，*可行动作关系*将状态映射到可行的动作。给定一个状态*s_t*，该关系定义了该状态的所有可行动作{a_t^1, a_t^2, ...}：

```
Φ_t : S → P(A)
```

智能体的目标是选择一个在每个时间点采取动作的计划，以最大化模型视界内各期奖励的总和。换句话说，智能体需要解决以下优化问题：$$\max_{a_t \in [0,1,...,T]} \sum_{t=1}^T r_t(s_t, a_t)$$

约束条件为

$$\begin{cases} s_0 = & s \in S \\ s_t = & f_{t-1}(s_{t-1}, a_{t-1}), t = 1,...,T \\ a_t \in & \Phi_t(s_t), t = 1,...,T \end{cases}$$

在此上下文中，*马尔可夫性*是什么意思？它意味着转移函数仅依赖于当前状态和当前采取的动作，而*不*依赖于所有状态和动作的完整历史。形式上，以下等式成立：

$$s_t = f_{t-1}(s_{t-1}, a_{t-1}) = f_{t-1}(s_{t-1}, s_{t-2}, ...; a_{t-1}, a_{t-2}, ...)$$

在此上下文中，还需要区分转移函数是*确定性*还是*随机性*的FHMDP问题。对于国际象棋，转移函数显然是确定性的。另一方面，典型的电脑游戏和赌场提供的所有游戏通常具有随机元素，因此具有随机转移函数。如果转移函数是随机的，通常称为*随机动态规划*。

马尔可夫*策略* $\sigma$ 是一个应急计划，它指定了在观察到状态 $s$ 时应采取哪个动作 $a$。对于FHMDP，这意味着 $\sigma : S \rightarrow A$，其中 $\sigma_t(s_t) \in \Phi_t(s_t)$。这给出了所有*可行策略*的集合，$\sigma \in \Sigma$。

可行策略 $\sigma$ 的*总奖励*由以下方程表示：

$$W(s_0, \sigma) = \sum_{t=1}^T r_t(s_t, \sigma_t)$$

*值函数* $V : S \rightarrow \mathbb{R}$ 然后定义为所有可行策略总奖励的上确界：

$$V(s_0) = \sup_{\sigma \in \Sigma} W(s_0, \sigma)$$

对于最优策略 $\sigma^*$，必须满足以下条件：

$$W(s_0, \sigma^*) = V(s_0), s_0 \in S$$

面临FHMDP的智能体的问题也可以解释为寻找具有前述特征的最优策略。如果存在最优策略 $\sigma^*$，可以证明值函数通常满足所谓的*贝尔曼方程*：

$$V_t(s_t) = \max_{a \in \Phi_t(s_t)} (r_t(s_t, a) + V_{t+1}(f_t(s_t, a)))$$

换句话说，涉及对可能无限多可行动作组合进行同时优化的动态决策问题，可以分解为一系列静态的、单步优化问题。例如，Duffie (1988, p. 182) 总结道：

> 在多期优化问题中，选择所有时期动作的问题可以分解为一系列单期问题。在每个时期，只需选择一个动作，使该时期的奖励与下一期重新开始问题的价值之和最大化。

在古典和现代经济金融理论中，可以找到大量FHMDP问题，例如：

- 随时间推移的最优增长
- 随时间推移的最优消费和储蓄
- 随时间推移的最优投资组合配置
- 期权和衍生品的动态对冲
- 算法交易中的最优执行策略

通常，这些问题需要建模为具有*随机*转移函数的FHMDP问题。这是因为大多数金融量，如商品价格、利率和股票价格，都是不确定和随机的。

特别是，当动态规划涉及连续时间建模和随机转移函数时——这在经济学和金融学中很常见——数学要求相当高。它们涉及度量空间分析、测度论概率和随机微积分等。关于马尔可夫金融模型中随机动态规划的介绍，离散时间情况请参考Duffie (1988)，连续时间情况请参考Duffie (2001)。关于确定性和随机动态规划所需数学技术的全面回顾以及许多经济实例，请参阅Stachurski (2009)的著作。Sargent和Stachurski (2023)的著作也涵盖了动态规划，并附有Julia和Python代码示例。

## Q-Learning

即使使用最复杂的数学技术，经济学、金融学和其他领域的许多有趣FHMDP问题也无法解析求解。在这种情况下，使用能够近似最优解的数值方法通常是唯一可行的选择。在这些数值方法中，*Q-learning* (QL) 是我们使用的一种主要强化学习技术（另见第16页的“Deep Q-Learning”）。

Watkins (1989) 和 Watkins and Dayan (1992) 是关于现代QL的开创性工作。Watkins (1989) 在其博士论文开头写道：

> 本论文将提出一种从奖励和惩罚中学习的通用计算方法，该方法可应用于动物学习研究的广泛情境，以及许多其他类型的学习问题。

在Watkins and Dayan (1992)中，作者这样描述该算法：

> Q-learning (Watkins, 1989) 是一种无模型强化学习形式。它也可以被视为一种异步动态规划 (DP) 方法。它使智能体能够通过体验动作的后果来学习在马尔可夫域中采取最优行动，而无需构建域的映射……

智能体在特定状态尝试一个动作，并根据其获得的即时奖励或惩罚以及对其所到达状态价值的估计来评估其后果。通过在所有状态中反复尝试所有动作，它学习哪些动作在长期折扣奖励的评判下总体上是最好的。Q-learning是一种原始的 (Watkins, 1989) 学习形式，但正因如此，它可以作为更复杂装置的基础。

考虑如上一节所述的FHMDP：

$\{S, A, T, (r_t, f_t, \Phi_t)_{t=0}^T\}$

在此上下文中，QL中的Q代表一个动作策略，它为每个状态 $s_t \in S$ 和可行动作 $a_t \in A$ 分配一个数值。该数值由采取动作 $a_t$ 的即时奖励和在后续状态采取最优动作 $a_{t+1}^*$ 时的折扣延迟奖励组成。形式上，可以写成如下（注意与奖励函数的相似性）：

$Q : S \times A \rightarrow \mathbb{R}$

然后，令 $\gamma \in (0, 1]$ 为折扣因子，Q具有以下函数形式：

$Q(s_t, a_t) = r_t(s_t, a_t) + \gamma \cdot \max_a Q(s_{t+1}, a)$

通常，最优动作策略Q无法以解析形式指定，即无法以表格或数学函数的形式给出。因此，QL通常依赖于最优策略Q的近似表示。

如果使用深度神经网络 (DNN) 进行表示，通常称为*深度Q-learning* (DQL)。在某种程度上，在DQL中使用DNN可能看起来有些随意。然而，有强有力的数学结果——例如*通用近似定理*——表明了DNN强大的近似能力。维基百科在此上下文中总结道：

> 在人工神经网络的数学理论中，通用近似定理指出，一个具有单个隐藏层且包含有限数量神经元的前馈网络可以近似连续函数……因此，该定理指出，简单的神经网络在给定适当参数时可以表示各种有趣的函数；然而，它并未涉及这些参数的算法可学习性。

与一般的强化学习一样，QL基于智能体与环境的交互，并通过奖励和惩罚从随之而来的经验中学习。QL智能体基于两个不同的原则采取行动：

*利用*
这指的是QL智能体在当前最优策略Q下采取的行动。

*探索*
这指的是QL智能体采取的随机行动。目的是探索当前最优策略规定之外的随机行动及其相关价值。

通常，QL智能体应遵循 *ε-greedy* 策略。在这方面，参数 *ε* 定义了智能体依赖探索与利用的比例。在QL智能体的训练过程中，*ε* 通常被假定为随着训练单元数量的增加而减少。

在DQL中，策略Q——即DNN——通过所谓的*经验回放*定期更新。对于回放，智能体必须存储过去的经验（状态、动作、奖励、下一个状态等），并通常使用从记忆经验中提取的相对较小的批次来重新训练DNN。在极限情况下——即想法和“希望”——DNN能足够好地近似问题的最优策略。在大多数情况下，最优策略根本无法实现，因为手头的问题过于复杂——例如国际象棋有 $10^{40}$ 种可能的走法。

## 用于近似的深度神经网络

在Q学习智能体中使用深度神经网络并非随意之举。最优动作策略Q的表示（近似）通常是一项艰巨的任务。深度神经网络具有强大的近似能力，这解释了它们为何常被用作Q学习智能体的“大脑”。

## 以CartPole为例

Python的Gymnasium包提供了多个适合训练强化学习智能体的环境（API）。*CartPole*是一个相对简单的游戏，要求智能体通过向左或向右推动小车来保持杆子平衡。本节将介绍该游戏的API（即环境），并展示如何在Python中实现一个能够学会玩好该游戏的DQL智能体。

## 游戏环境

Gymnasium包的安装方式如下：

```
pip install gymnasium
```

关于*CartPole*游戏的详细信息，请参阅[Gymnasium文档](https://gymnasium.farama.org/)。准备开始游戏的第一步是创建一个环境对象：

```
In [1]: import gymnasium as gym

In [2]: env = gym.make('CartPole-v1')
```

该对象允许通过简单的方法调用进行交互。例如，它允许我们查看有多少可行的动作（在动作空间中）、采样随机动作，或获取有关状态描述（在观察空间中）的更多信息：

```
In [3]: env.action_space
Out[3]: Discrete(2)

In [4]: env.action_space.n ❶
Out[4]: 2

In [5]: [env.action_space.sample() for _ in range(10)] ❶
Out[5]: [1, 0, 1, 0, 0, 0, 0, 0, 0, 0]

In [6]: env.observation_space
Out[6]: Box([-4.8000002e+00 -3.4028235e+38 -4.1887903e-01 -3.4028235e+38],
           [4.8000002e+00 3.4028235e+38 4.1887903e-01 3.4028235e+38], (4,),
           float32)

In [7]: env.observation_space.shape ❷
Out[7]: (4,)
```

❶ 两个动作，0和1，是可能的。

❷ 状态由四个参数描述。

环境允许智能体执行两个动作之一：

- 0：将小车向左推。
- 1：将小车向右推。

环境通过四个物理参数对游戏状态进行建模：

- 小车位置
- 小车速度
- 杆子角度
- 杆子角速度

图2-1展示了*CartPole*游戏状态的可视化表示。

![](img/01065ef05b3a9e58bade4428417683bf_40_0.png)

图2-1. CartPole游戏

要玩游戏，首先需要重置环境，默认情况下会进入一个随机的初始状态。每个动作都会使环境向前推进一步，进入下一个状态：

```
In [8]: env.reset(seed=100) ❶
       # 小车位置，小车速度，杆子角度，杆子角速度
Out[8]: (array([ 0.03349816,  0.0096554 , -0.02111368, -0.04570484],
       dtype=float32),
       {})
```

```
In [9]: env.step(0) ❷
Out[9]: (array([ 0.03369127, -0.18515752, -0.02202777,  0.24024247],
        dtype=float32),
        1.0,
        False,
        False,
        {})

In [10]: env.step(1) ❷
Out[10]: (array([ 0.02998812,  0.01027205, -0.01722292, -0.05930644],
         dtype=float32),
         1.0,
         False,
         False,
         {})
```

❶ 重置环境，使用一个种子值用于随机数生成器

❷ 通过执行两个动作之一，使环境向前推进一步

返回的元组包含以下数据：

- 新状态
- 奖励
- 终止标志
- 截断标志
- 附加数据

游戏可以一直进行，直到“终止标志”返回True。每一步，智能体都会获得1的奖励。步数越多，总奖励越高。强化学习智能体的目标是最大化总奖励，或者例如达到一个最低的总奖励。

## 随机智能体

实现一个只采取随机动作的智能体是直接了当的。不能期望该智能体平均能获得很高的总奖励。然而，偶尔这样的智能体可能会走运。

以下Python代码实现了一个随机智能体，并收集了大量游戏的结果：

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
```

```
In [12]: ra = RandomAgent()

In [13]: ra.play(15)

In [14]: ra.trewards
Out[14]: [18, 28, 17, 25, 16, 41, 21, 19, 22, 9, 11, 13, 15, 14, 11]

In [15]: round(sum(ra.trewards) / len(ra.trewards), 2)
Out[15]: 18.67
```

随机智能体的平均奖励

结果表明，随机智能体存活时间不长。总奖励可能在20左右。在极少数情况下，可能会观察到相对较高的总奖励——例如接近50（称为*幸运一击*）。

## DQL智能体

本小节将分多个步骤实现一个DQL智能体。这允许更详细地讨论构成智能体的各个元素。这种方法似乎是合理的，因为这个DQL智能体将作为应用于金融问题的DQL智能体的蓝图。

首先，以下Python代码执行所有必要的导入并自定义TensorFlow：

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
```

```
In [19]: opt = keras.optimizers.legacy.Adam(learning_rate=0.0001)
```

```
In [20]: random.seed(100)
        tf.random.set_seed(100)
```

❶ 加速神经网络的训练

❷ 定义用于训练的优化器

以下Python代码展示了DQLAgent类的初始部分。其中定义了主要参数，并实例化了用于表示最优动作策略的深度神经网络：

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

❶ 用于实现探索的初始比率epsilon

❷ epsilon的衰减因子

❸ epsilon的最小值

❹ 用于收集过去经验的deque对象

> ❹ deque对象类似于list对象，但具有最大元素数量限制。一旦达到最大数量并添加新元素，第一个元素就会被丢弃。从这个意义上说，deque对象实现了一个“先进先出”队列。在建模DQL智能体记忆的上下文中，deque对象模拟了人类大脑更好地记住近期经验而非旧经验的特点。这种方法也防止了使用基于可能更差策略的旧经验进行回放。

❺ 用于回放的经验数量

❻ 折扣未来奖励的因子

❼ 用于收集总奖励的列表对象

❽ 用于存储已达到的最大总奖励的参数

❾ 启动深度神经网络的实例化

❿ 实例化CartPole环境

DQLAgent类的下一部分实现了`.act()`和`.replay()`方法，用于根据过去的经验选择动作和更新深度神经网络（最优动作策略）：

```
In [22]: class DQLAgent(DQLAgent):
            def act(self, state):
                if random.random() < self.epsilon:
                    return self.env.action_space.sample() ❶
                return np.argmax(self.model.predict(state)[0]) ❷
            def replay(self):
                batch = random.sample(self.memory, self.batch_size) ❸
                for state, action, next_state, reward, done in batch:
                    if not done:
                        reward += self.gamma * np.amax(
                            self.model.predict(next_state)[0]) ❹
                    target = self.model.predict(state) ❺
                    target[0, action] = reward ❻
                    self.model.fit(state, target, epochs=2, verbose=False) ❼
                if self.epsilon > self.epsilon_min:
                    self.epsilon *= self.epsilon_decay ❽
```

❶ 选择一个随机动作

❷ 根据（当前）最优策略选择一个动作

❸ 随机选择一批过去的经验进行回放

❹ 结合即时奖励和折扣的未来奖励

❺ 生成状态-动作对的值

❻ 更新相关状态-动作对的值

❼ 训练/更新深度神经网络以考虑更新后的值

## 通过 epsilon_decay 因子减少 epsilon

实现 DQLAgent 类核心部分的主要元素已经就绪：即 `.learn()` 方法，它控制智能体与环境的交互以及最优策略的更新。该方法还会生成打印输出以监控智能体的学习过程：

```python
In [23]: class DQLAgent(DQLAgent):
            def learn(self, episodes):
                for e in range(1, episodes + 1):
                    state, _ = self.env.reset() ①
                    state = np.reshape(state, [1, 4]) ②
                    for f in range(1, 5000):
                        action = self.act(state) ③
                        next_state, reward, done, trunc, _ = \
                            self.env.step(action) ④
                        next_state = np.reshape(next_state, [1, 4]) ②
                        self.memory.append(
                            [state, action, next_state, reward, done]) ④
                        state = next_state ⑤
                        if done or trunc:
                            self.trewards.append(f) ⑥
                            self.max_treward = max(self.max_treward, f) ⑦
                            templ = f'episode={e:4d} | treward={f:4d}'
                            templ += f' | max={self.max_treward:4d}'
                            print(templ, end='\r')
                            break
                    if len(self.memory) > self.batch_size:
                        self.replay() ⑧
                print()
```

1.  环境被重置。
2.  状态对象被重塑。⁵
3.  根据当前状态，按照 `.act()` 方法选择一个动作。
4.  收集用于回放的相关数据点。
5.  状态变量更新为当前状态。
6.  一旦终止，收集总奖励。
7.  如有必要，更新最大总奖励。

⁵ 这是 TensorFlow 在仅基于单个样本更新 DNN 时的技术要求。

8.  一旦有足够的过往经验，就启动回放。

通过以下 Python 代码，该类得以完成。它实现了 `.test()` 方法，允许在不进行探索的情况下测试智能体：

```python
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

9.  测试时，仅根据最优策略选择动作。

以完整 DQLAgent Python 类形式呈现的 DQL 智能体可以与 CartPole 环境交互，以提高其玩游戏的能力——这通过所获得的奖励来衡量：

```python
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

乍一看，很明显 DQL 智能体始终以巨大优势超越随机智能体。因此，运气不可能在起作用。另一方面，如果没有额外的背景信息，我们无法判断该智能体是平庸的、良好的还是非常优秀的。

在 CartPole 环境的文档中，你会发现总奖励的阈值是 475。这意味着任何高于 475 的值都被认为是好的。默认情况下，环境在 500 步时被截断，这意味着达到该水平被认为是游戏的“成功”。然而，游戏可以超过 500 步/奖励进行，这可能会使 DQL 智能体的训练更有效率。

## Q-Learning 与监督学习

DQL 的核心是一个类似于监督学习中常用和常见的 DNN。在此背景下，这两种机器学习（ML）方法的主要区别是什么？

首先，两种方法的*目标*不同。在 DQL 中，目标是学习一个*最优动作策略*，以最大化总奖励（或最小化总惩罚，例如）。另一方面，监督学习旨在学习特征和标签之间的*映射*。

其次，在 DQL 中，*数据*是通过交互以*顺序方式*生成的。数据的顺序通常很重要，就像国际象棋中棋步的顺序很重要一样。在监督学习中，数据集通常以（专家）标记数据集的形式预先给出，顺序通常根本不重要。从这个意义上说，监督学习基于*一组给定的正确示例*，而 DQL 需要通过逐步交互生成适当的数据集。

第三，在 DQL 中，*反馈通常是延迟的*，给定现在采取的动作。一个玩 DQL 游戏的智能体可能要等到很多步之后才知道当前动作是否最大化了奖励。然而，该算法通过回放和更新 DNN，确保延迟的反馈能够及时反向传播。在监督学习中，所有相关示例都是预先存在的，并且*立即反馈*算法是否正确地获得了特征和标签之间的映射。

总之，尽管 DNN 可能是 DQL 和监督学习的核心，但这两种方法在目标、使用的数据以及学习所基于的反馈方面存在根本性的差异。

## 结论

经济学和金融学中的决策问题多种多样。最重要的类型之一是动态规划。本章根据不同的二元特征（如离散或连续动作空间）对决策问题进行分类，并介绍了动态规划作为解决离散时间动态决策问题的重要算法。

深度 Q-learning 基于一个简单的游戏——来自 Gymnasium Python 环境的 *CartPole*——进行了形式化和说明。本章在这方面的主要目标是说明与适合强化学习的环境进行基于 API 的交互，以及以自包含 Python 类的形式实现 DQL 智能体。

下一章将开发一个简单的金融环境，模拟 *CartPole* 环境的行为，以便本章的 DQL 智能体可以学习玩一个金融预测游戏。

## 参考文献

- Duffie, Darrell. *Security Markets: Stochastic Models*. Boston, MA: Academic Press, 1988.
- Duffie, Darrell. *Dynamic Asset Pricing Theory*. 3rd ed. Princeton: Princeton University Press, 2001.
- Li, Yuxi. “Deep Reinforcement Learning: An Overview”. January 25, 2017.
- Sargent, Thomas J., and John Stachurski. *Dynamic Programming*. Self-published online, 2024.
- Stachurski, John. *Economic Dynamics: Theory and Computation*. Cambridge and London: MIT Press, 2009.
- Sundaram, Rangarajan K. *A First Course in Optimization Theory*. Cambridge, UK: Cambridge University Press, 1996.
- Watkins, Christopher. “Learning from Delayed Rewards.” PhD diss., University of Cambridge, 1989.
- Watkins, Christopher and Peter Dayan. “Q-Learning.” *Machine Learning* 8, (1992): 279-292.

# 第三章
## 金融 Q-Learning

> 今天的算法交易程序相对简单，对 AI 的使用有限。这种情况肯定会改变。
—Murray Shanahan (2015)

上一章表明，深度 Q-learning (DQL) 智能体可以学会很好地玩 *CartPole* 游戏。那么金融应用呢？正如本章所示，该智能体也可以学会玩一个关于预测金融市场未来走势的金融游戏。为此，本章实现了一个模拟 CartPole 环境行为的金融环境，并根据金融环境的要求训练上一章的 DQL 智能体。

本章内容简短，但它说明了一个重要的观点：在适当的环境下，DQL 可以应用于金融问题，其方式与应用于游戏和其他领域基本相同。第 37 页的“金融环境”逐步开发了模拟 CartPole 类行为的 Finance 类。第 43 页的“DQL 智能体”对第 26 页“CartPole 示例”中的 DQLAgent 类进行了轻微调整。这些调整是为了反映新的背景。DQL 智能体可以学会预测未来的市场走势，其准确率显著高于 50% 的基线准确率。第 45 页的“类比失效之处”最后讨论了与游戏环境（如 *CartPole* 游戏）相比，该建模方法和 Finance 类的主要问题。

## 金融环境

本节的目标是实现一个作为预测游戏的金融环境。该环境使用静态的历史金融时间序列数据来生成环境的状态以及 DQL 智能体需要预测的值。状态由由四个浮点数表示，这四个数代表时间序列中最近的四个数据点——例如归一化的价格或收益率值。要预测的值是0或1。这里，0表示金融时间序列值下降到较低水平（“市场下跌”），1表示时间序列值上升到较高水平（“市场上扬”）。

首先，以下Python类实现了`env.action_space`对象的行为，用于生成随机动作。DQL智能体在探索过程中依赖此功能：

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

本章核心的`Finance`类实现了前述预测游戏的理念。它从定义重要参数和对象开始：

```
In [6]: import numpy as np
        import pandas as pd

In [7]: class Finance:
            url = 'https://certificate.tpq.io/rl4finance.csv' ①
            def __init__(self, symbol, feature,
                         min_accuracy=0.485, n_features=4):
                self.symbol = symbol ②
                self.feature = feature ③
                self.n_features = n_features ④
                self.action_space = ActionSpace() ⑤
                self.min_accuracy = min_accuracy ⑥
                self._get_data() ⑦
                self._prepare_data() ⑧
            def _get_data(self):
                self.raw = pd.read_csv(self.url,
                                       index_col=0, parse_dates=True) ⑦
```

- ① 要使用的数据集的URL（可替换）
- ② 用于预测游戏的时间序列的代码
- ③ 用于定义环境状态的特征类型
- ④ 提供给智能体的特征值数量
- ⑤ 用于随机动作采样的`ActionSpace`对象
- ⑥ 智能体继续预测游戏所需的最低预测准确率
- ⑦ 从远程源检索金融时间序列数据
- ⑧ 数据准备的方法调用

此类中使用的数据集允许选择以下金融工具：

| 代码 | 描述 |
| :--- | :--- |
| AAPL.O | 苹果公司股票 |
| MSFT.O | 微软公司股票 |
| INTC.O | 英特尔公司股票 |
| AMZN.O | 亚马逊公司股票 |
| GS.N | 高盛集团股票 |
| SPY | SPDR标普500指数ETF信托 |
| .SPX | 标普500指数 |
| .VIX | VIX波动率指数 |
| EUR= | 欧元/美元汇率 |
| XAU= | 黄金价格 |
| GDX | VanEck Vectors黄金矿业ETF |
| GLD | SPDR黄金信托 |

`Finance`类的一个关键方法是为状态描述（特征）和预测本身（标签）准备数据。状态数据以归一化形式提供，这已知可以提高深度神经网络（DNN）的性能。从实现中可以明显看出，金融时间序列数据是以静态、非随机的方式使用的。当环境重置到初始状态时，它总是相同的初始状态：

```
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

- 1. 从DataFrame对象中选择相关的时间序列数据
- 2. 从价格时间序列生成对数收益率时间序列
- 3. 从对数收益率生成要预测的二元方向数据
- 4. 删除DataFrame对象中所有包含NaN（“非数字”）值的行
- 5. 对数据应用高斯归一化
- 6. 将当前柱（时间序列中的位置）设置为特征值数量的值
- 7. 将总奖励值重置为零
- 8. 生成要由该方法返回的初始状态对象

以下Python代码最终实现了`.step()`方法，该方法将环境从一个状态移动到下一个状态，或发出游戏终止的信号。一个关键思想是检查智能体的当前预测准确率，并将其与最低要求准确率进行比较。目的是避免智能体仅仅继续参与，即使其当前表现远差于，例如，随机智能体的表现：

```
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

- 1. 检查预测（“动作”）是否正确。
- 2. 根据正确性分配+1或0的奖励。
- 3. 相应地增加总奖励。
- 4. 增加柱值以使环境在时间序列上向前移动。
- 5. 计算当前准确率。
- 6. 检查是否已到达数据集的末尾。
- 7. 检查预测是否正确。
- 8. 检查当前准确率是否高于最低要求准确率。
- 9. 生成要由该方法返回的下一个状态对象。

这完成了`Finance`类，并允许基于该类实例化对象，如以下Python代码所示。该代码还列出了所用金融数据集中可用的代码。它进一步说明，可以使用归一化价格或对数收益率数据来描述环境的状态：

```
In [10]: fin = Finance(symbol='EUR=', feature='EUR=') ❶

In [11]: list(fin.raw.columns) ❷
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
```

```
In [15]: fin = Finance('EUR=', 'r')  ③

In [16]: fin.reset()
        # 四个滞后的、归一化的对数收益率
Out[16]: (array([-1.19130476, -1.21344494,  0.61099805, -0.16094865]), {})
```

- ① 指定特征类型为*归一化价格*
- ② 显示所用数据集中可用的代码
- ③ 指定特征类型为*归一化收益率*

为了说明与`Finance`环境的交互，可以再次考虑一个随机智能体。该智能体获得的总奖励当然相当低。平均低于20。这需要与数据集的长度进行比较，该数据集有超过2,500个数据点。换句话说，总奖励可能达到2,500或更高：

```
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

In [21]: round(sum(ra.trewards) / len(ra.trewards), 2)  ①
Out[21]: 15.83

In [22]: len(fin.data)  ②
Out[22]: 2607
```

- ① 随机智能体的平均奖励
- ② 数据集的长度，大致等于最大总奖励

## DQL 智能体

配备了金融环境后，让 DQL 智能体（即第 29 页“DQL 智能体”中的 DQLAgent 类）玩金融预测游戏就变得非常直接。

以下 Python 代码处理了所需的导入和配置：

```python
import os
import random
import warnings
import numpy as np
import tensorflow as tf
from tensorflow import keras
from collections import deque
from keras.layers import Dense
from keras.models import Sequential

warnings.simplefilter('ignore')
os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'

from tensorflow.python.framework.ops import disable_eager_execution
disable_eager_execution()

opt = keras.optimizers.legacy.Adam(learning_rate=0.0001)
```

为完整起见，以下代码展示了 DQLAgent 类的全貌。它基本上与第 29 页“DQL 智能体”中的代码相同，只是针对本章的上下文做了一些微小调整：

```python
class DQLAgent:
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
                next_state, reward, done, trunc, _ = \
                    self.env.step(action)
                next_state = np.reshape(next_state,
                                       [1, self.n_features])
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
        ma = self.env.min_accuracy ②
        self.env.min_accuracy = 0.5 ③
        for e in range(1, episodes + 1):
            state, _ = self.env.reset()
            state = np.reshape(state, [1, self.n_features])
            for f in range(1, 5001):
                action = np.argmax(self.model.predict(state)[0])
                state, reward, done, trunc, _ = self.env.step(action)
                state = np.reshape(state, [1, self.n_features])
                if done:
                    tmpl = f'total reward={f} | '
                    tmpl += f'accuracy={self.env.accuracy:.3f}'
                    print(tmpl)
                    break
        self.env.min_accuracy = ma
```

1.  将金融环境对象定义为实例属性。
2.  捕获并重置金融环境的原始最小准确率。
3.  为测试目的重新定义最小准确率。

如下方 Python 代码所示，DQL 智能体学会了预测下一个市场走势，其准确率显著高于 50%：

```python
random.seed(250)
tf.random.set_seed(250)

agent = DQLAgent('EUR=', 'r', 0.495, 4)

%time agent.learn(250)
# Output:
# episode= 250 | treward= 12 | max=2603
# CPU times: user 18.6 s, sys: 3.15 s, total: 21.8 s
# Wall time: 18.2 s

agent.test(5)
# Output:
# total reward=2603 | accuracy=0.525
# total reward=2603 | accuracy=0.525
# total reward=2603 | accuracy=0.525
# total reward=2603 | accuracy=0.525
# total reward=2603 | accuracy=0.525
```

1.  由于数据集是静态的，测试结果完全相同。

## 类比失效之处

第 37 页“金融环境”中介绍的金融环境有一个主要目标：精确复制 CartPole 环境的 API。这个目标相对容易实现，使得上一章的 DQL 智能体能够学习金融预测游戏。这本身就是一个成就和洞见：一个 DQL 智能体可以学会玩不同的游戏——甚至是大量的游戏。

然而，金融环境带来了两个主要且相互交织的缺点：数据有限和行动无影响。本节将详细讨论它们。

## 数据有限

第一个缺点是，该环境基于一个静态的、确定性的数据集。每当环境重置时，它都从相同的初始状态开始，并且无论 DQL 智能体的行动（预测）如何，都会逐步经历相同的状态。这与 CartPole 环境形成鲜明对比，后者默认生成随机的初始状态。给定随机的初始状态，由于每次新的随机初始状态都不同，因此随后的整个状态序列都可以被视为一系列随机状态。

这里需要注意的是，从一个状态到另一个状态的转换是确定性的。然而，由于初始状态是随机的，所有状态序列都会有所不同。在某种意义上，整个状态序列的随机性继承自初始状态。

使用静态数据集严重限制了训练数据。尽管数据集有超过 2,500 个数据点，但它只是*一个*数据集。这种情况就像一个强化学习（RL）智能体仅基于一局历史棋局来学习下棋，并且可以反复研究这一局。这也类似于一个学生只有一道数学题可供学习，就为即将到来的数学考试做准备。数据太少不仅是强化学习中的问题，显然也是机器学习和深度学习中的普遍问题。

这里还应该概述另一个想法。即使向训练数据集中添加其他历史金融时间序列，或者使用，例如，历史日内数据而不是日终数据，金融数据有限的问题仍然存在。它可能不像在金融环境的背景下那么严重，但这个问题仍然扮演着重要角色。

![](img/01065ef05b3a9e58bade4428417683bf_59_0.png)

## 数据太少

DQL 智能体的成功或失败通常取决于大量甚至无限数据的可用性。例如，在下棋等棋盘游戏中，可用的数据（积累的经验）实际上是无限的，因为智能体可以与自己进行大量的对弈。而金融数据本身就受到定义的限制。

## 无影响

在使用 DQL 智能体的强化学习中，通常假设或期望环境的下一个状态至少在某种程度上取决于智能体选择的行动。在国际象棋中，下一个棋盘位置显然取决于玩家或试图学习该游戏的 DQL 智能体的走法。在 *CartPole* 中，智能体通过将小车向左或向右推，影响下一个状态的所有四个参数——小车位置、小车速度、杆角度和角速度。

在《因果之书》中，Pearl 和 Mackenzie（2018）解释说，有三个层次可以用来学习和表述因果关系。第一层是可以观察、处理和分析的数据。例如，分析数据可能

## 无影响

本书通常假设 DQL 智能体的动作对下一个状态没有直接影响。给定一个状态，无论智能体选择哪个动作，下一个状态都会向智能体揭示。这适用于静态历史数据集，或第二部分中基于添加噪声、利用模拟技术或使用生成对抗网络生成的数据集。

## 结论

本章开发了一个简单的金融环境，使上一章的 DQL 智能体（经过一些微调）能够学习一个金融预测游戏。该环境基于真实的历史金融价格数据。DQL 智能体学会了预测市场（所选金融工具的价格）的未来走势，其准确率显著高于 50% 的基线水平。

虽然本章开发的金融环境模仿了 CartPole 环境提供的 API 的主要元素，但它缺少两个重要元素：训练数据集仅限于单个静态时间序列，且 DQL 智能体的动作不会影响环境的状态。

第二部分重点关注有限金融数据这一主要问题，并介绍了数据增强方法，使您能够生成基本上无限数量的金融时间序列。

## 参考文献

- Hilpisch, Yves. *Artificial Intelligence in Finance: A Python-Based Guide*. Sebastopol, CA: O'Reilly, 2020.
- Pearl, Judea, and Dana Mackenzie. *The Book of Why: The New Science of Cause and Effect*. New York: Basic Books, 2018.
- Shanahan, Murray. *The Technological Singularity*. Cambridge and London: MIT Press, 2015.
- Schneider, Susan M. *The Science of Consequences: How They Affect Genes, Change the Brain, and Impact Our World*. Amherst, MA: Prometheus Books, 2012.

# 第二部分

## 数据增强

本书第二部分涵盖了为金融深度 Q 学习生成数据的概念和方法：

- 第 4 章实现了基于蒙特卡洛模拟（MCS）的数据生成方法。一种方法是向现有金融时间序列添加白噪声。另一种方法是基于金融模型（随机微分方程）模拟金融时间序列数据。
- 第 5 章展示了如何使用来自 AI，或更具体地说，来自深度学习（DL）的生成对抗网络（GAN）来生成与目标金融时间序列一致且在统计上无法区分的金融时间序列数据。这样的目标时间序列可以是公司股票（例如苹果股票）的历史收益率序列，或历史外汇报价（例如欧元/美元汇率）。

# 第 4 章
## 模拟数据

> 常有人说数据是新的石油，但这个类比并不完全正确。石油是有限的资源，必须开采和提炼，而数据是无限的资源，不断生成和提炼。
—Halevy 等人 (2009)

上一章介绍的金融环境的一个主要缺点是，它默认依赖于单个历史金融时间序列。这是一个过于有限的数据集，无法用于训练深度 Q 学习（DQL）智能体。这就像用一局国际象棋来训练 AI，并期望它在国际象棋方面整体表现出色。

本章介绍了基于模拟的方法来增强可用于训练 DQL 智能体的数据。第一种方法，如第 52 页“带噪声的时间序列数据”中所述，是向静态金融时间序列添加随机噪声。尽管普遍认为金融时间序列数据通常已经包含噪声——与由信息引起的价格变动或收益率相比——但其想法是在大量相似的时间序列上训练智能体，希望它能学会区分信息和噪声。

第二种方法，在第 56 页“模拟时间序列数据”中讨论，是在某些约束和假设下通过模拟生成金融时间序列数据。通常，假设时间序列的动态遵循随机微分方程。然后，在给定离散化方案和适当边界条件的情况下模拟时间序列。这是计算金融中用于为金融衍生品定价或管理金融风险的核心数值方法之一（参见 Glasserman [2004]）。

本章讨论的两种数据增强方法都使得为强化学习生成无限量的训练、验证和测试数据成为可能。

## 带噪声的时间序列数据

本节调整了第 37 页“金融环境”中的第一个金融环境，以向原始金融时间序列添加白噪声，即正态分布数据。首先，为动作空间添加辅助类：

```
In [1]: class ActionSpace:
            def sample(self):
                return random.randint(0, 1)
```

新的 NoisyData 环境类与原始 Finance 类相比只需要少量调整。在下面的 Python 代码中，初始化方法添加了两个参数：

```
In [2]: import numpy as np
        import pandas as pd
        from numpy.random import default_rng ❶

In [3]: rng = default_rng(seed=100) ❶

In [4]: class NoisyData:
        url = 'https://certificate.tpq.io/findata.csv'
        def __init__(self, symbol, feature, n_features=4,
                    min_accuracy=0.485, noise=True,
                    noise_std=0.001):
            self.symbol = symbol
            self.feature = feature
            self.n_features = n_features
            self.noise = noise ❷
            self.noise_std = noise_std ❸
            self.action_space = ActionSpace()
            self.min_accuracy = min_accuracy
            self._get_data()
            self._prepare_data()
        def _get_data(self):
            self.raw = pd.read_csv(self.url,
                                   index_col=0, parse_dates=True)
```

❶ 导入并初始化随机数生成器。
❷ 指定是否添加噪声的标志。
❸ 调整数据时使用的噪声水平；应以价格水平的百分比给出。

Python 类代码的下一部分是最重要的部分。这是向原始时间序列数据添加噪声的地方：

```
In [5]: class NoisyData(NoisyData):
            def _prepare_data(self):
                self.data = pd.DataFrame(self.raw[self.symbol]).dropna()
```

## 信息与噪声

通常，人们认为金融时间序列数据本身已包含一定量的噪声。Investopedia 对噪声的定义如下：“噪声指的是混淆或错误呈现真实潜在趋势的信息或活动。”在本节中，我们将历史价格序列视为给定数据，并主动向其添加噪声。其核心思想是让深度 Q 学习（DQL）智能体从历史数据集中学习基础价格和/或收益趋势。

Python 类的最后一部分，即 `.step()` 方法，可以保持不变：

```python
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

每次重置金融环境时，都会通过向原始时间序列添加噪声来创建一个新的时间序列。以下 Python 代码以数值方式说明了这一点：

```python
In [7]: fin = NoisyData(symbol='EUR=', feature='EUR=',
                       noise=True, noise_std=0.005)

In [8]: fin.reset() ❶
Out[8]: (array([0.79295659, 0.81097879, 0.78840972, 0.80597193]), {})

In [9]: fin.reset() ❶
Out[9]: (array([0.80642276, 0.77840938, 0.80096369, 0.76938581]), {})

In [10]: fin = NoisyData('EUR=', 'r', n_features=4,
                        noise=True, noise_std=0.005)

In [11]: fin.reset() ❷
Out[11]: (array([0.54198375, 0.30674865, 0.45688528, 0.52884033]), {})

In [12]: fin.reset() ❷
Out[12]: (array([0.37967631, 0.40190291, 0.49196183, 0.47536065]), {})
```

- ❶ 归一化价格数据的不同初始状态
- ❷ 归一化收益数据的不同初始状态

最后，以下代码可视化了几个带噪声的时间序列数据集（见图 4-1）：

```python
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

图 4-1. 半年的带噪声时间序列数据

使用这种新型环境，DQL 智能体——参见第 64 页“DQLAgent Python 类”中的 Python 类——现在可以在每个训练回合（episode）使用一个新的、带噪声的数据集进行训练。如以下 Python 代码所示，该智能体能够很好地学习区分信息（原始走势）和噪声成分：

```python
In [16]: %run dqlagent.py

In [17]: os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'

In [18]: agent = DQLAgent(fin.symbol, fin.feature, fin.n_features, fin)

In [19]: %time agent.learn(250)
episode= 250 | treward= 8.00 | max=1441.00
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

在第 52 页的“带噪声的时间序列数据”中，通过向历史金融时间序列添加白噪声来对其进行调整。而本节则是在适当假设下直接模拟金融时间序列本身。这两种方法的共同点在于，它们都允许生成无限多条不同的路径。然而，本节使用的*蒙特卡洛模拟*（MCS）方法通常会产生截然不同的路径，这些路径仅在平均意义上才表现出期望的特性——例如特定的漂移或波动率。

接下来，我们将模拟一个基于 Vasicek (1977) 的随机过程。该模型最初用于模拟利率的随机演变，它允许模拟具有趋势性或均值回归特性的金融时间序列。具有比例波动率的 Vasicek 模型通过以下随机微分方程描述：¹

$$dx_t = \kappa(\theta - x_t)dt + \sigma x_t dZ_t$$

各变量和参数的含义如下：$x_t$ 是日期 $t$ 的过程水平，$\kappa$ 是均值回归因子，$\theta$ 是过程的长期均值，$\sigma$ 是 $Z_t$ 的恒定波动率参数，其中 $Z_t$ 是标准布朗运动。

对于模拟，我们使用 Euler-Maruyama 离散化方案（其中 $s = t - \Delta t$，$z_t$ 为标准正态分布）：

$$x_t = x_s + \kappa(\theta - x_s)\Delta t + \sigma x_s \sqrt{\Delta t} z_t$$

`Simulation` 类实现了一个依赖于前述随机过程模拟的金融环境。以下 Python 代码展示了该类的初始化部分：

```python
In [21]: class Simulation:
            def __init__(self, symbol, feature, n_features,
                         start, end, periods,
                         min_accuracy=0.525, x0=100,
                         kappa=1, theta=100, sigma=0.2,
                         normalize=True, new=False):
                self.symbol = symbol
                self.feature = feature
                self.n_features = n_features
                self.start = start ①
                self.end = end ②
                self.periods = periods ③
                self.x0 = x0 ④
                self.kappa = kappa ④
                self.theta = theta ④
                self.sigma = sigma ④
                self.min_accuracy = min_accuracy ⑤
                self.normalize = normalize ⑥
                self.new = new ⑦
                self.action_space = ActionSpace()
                self._simulate_data()
                self._prepare_data()
```

- ① 模拟的开始日期
- ② 模拟的结束日期
- ③ 要模拟的期数
- ④ 模拟的模型参数
- ⑤ 继续训练所需的最低准确率
- ⑥ 指示是否对数据进行归一化的参数
- ⑦ 指示是否为每个回合启动新模拟的参数

以下 Python 代码展示了该类的核心方法。它实现了随机过程的 MCS：

```python
In [22]: import math
        class Simulation(Simulation):
            def _simulate_data(self):
                index = pd.date_range(start=self.start,
                                     end=self.end, periods=self.periods)
                x = [self.x0] ①
                dt = (index[-1] - index[0]).days / 365 / self.periods ②
                for t in range(1, len(index)):
                    x_ = (x[t - 1] + self.kappa * (self.theta - x[t - 1]) * dt
                          + x[t - 1] * self.sigma * math.sqrt(dt) *
                          random.gauss(0, 1)) ③
                    x.append(x_) ④
                self.data = pd.DataFrame(x, columns=[self.symbol],
                                         index=index) ⑤
```

- ① 过程的初始值（边界条件）。
- ② 给定一年时间范围和步数后的时间间隔长度。

¹ 有关使用 Python 进行 MCS 的更多细节，请参见 Hilpisch (2018) 的第 12 章。具有比例波动率的 Vasicek 模型也称为 *Brennan-Schwartz* 模型。它可追溯至 Brennan 和 Schwartz (1980) 的论文。

+   3. 用于模拟本身的欧拉-丸山离散化方案。
4. 将模拟值追加到列表对象中。
5. 将模拟过程转换为DataFrame对象。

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

+   1. 推导模拟过程的对数收益率
2. 对数据应用高斯标准化
3. 从对数收益率推导方向值

以下方法是辅助方法，例如允许你重置环境：

```
In [24]: class Simulation(Simulation):
            def _get_state(self):
                return self.data_[self.feature].iloc[self.bar - self.n_features:self.bar]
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

+   1. 返回当前的特征值集合
2. 为不同的随机数生成器固定种子

最终方法`.step()`与`NoisyData`类相同：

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

通过完整的`Simulation`类，可以模拟不同的过程。下一个代码片段使用了三组不同的参数：

**基线**
无波动性和趋势（长期均值 > 初始值）

**趋势**
有波动性和趋势（长期均值 > 初始值）

**均值回归**
有波动性和均值回归（长期均值 = 初始值）

图4-2以图形方式展示了模拟过程：

```
In [26]: sym = 'EUR='

In [27]: env_base = Simulation(sym, sym, 5, start='2024-1-1', end='2025-1-1',
                            periods=252, x0=1, kappa=1, theta=1.1, sigma=0.0,
                            normalize=True) ①
        env_base.seed(100)

In [28]: env_trend = Simulation(sym, sym, 5, start='2024-1-1', end='2025-1-1',
                            periods=252, x0=1, kappa=1, theta=2, sigma=0.1,
                            normalize=True) ②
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

+   1. 基线情况
2. 趋势情况
3. 均值回归情况

![](img/01065ef05b3a9e58bade4428417683bf_73_0.png)

图4-2. 模拟过程²

² 细心的观察者会注意到，这三个过程在图上的起始点并不完全相同。这是因为在计算对数收益率和清理DataFrame对象后，初始值“丢失”了。

## 模型参数选择

Vasicek (1977) 模型为模拟具有不同特征的随机过程提供了一定程度的灵活性。然而，在实际应用中，参数不会被任意选择，而是通过优化方法从市场观测数据中推导出来。这个过程通常被称为*模型校准*，在计算金融领域有着悠久的传统。更多细节请参见Hilpisch (2015)。

默认情况下，重置`Simulation`环境会生成一个新的模拟过程，如图4-3所示：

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

![](img/01065ef05b3a9e58bade4428417683bf_74_0.png)

图4-3. 多个模拟的、有趋势的过程

来自第64页“DQLAgent Python类”的`DQLAgent`与此环境的交互方式与上一节中与`NoisyData`环境的交互方式相同。以下示例使用了之前为`Simulation`环境设置的参数，这是一个趋势案例。智能体学习得相当好，能够预测未来的方向性运动：

```
In [34]: agent = DQLAgent(sim.symbol, sim.feature,
                sim.n_features, sim, lr=0.0001)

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

下一个示例假设了一个均值回归的情况，其中DQLAgent无法像之前那样很好地预测未来的方向性运动。似乎学习趋势可能比从模拟的均值回归过程中学习更容易：

```
In [37]: sim = Simulation(sym, 'r', 4, start='2024-1-1', end='2028-1-1',
                periods=2 * 252, min_accuracy=0.6, x0=1,
                kappa=1.25, theta=1, sigma=0.15,
                normalize=True, new=True)
        sim.seed(100)

In [38]: agent = DQLAgent(sim.symbol, sim.feature,
                sim.n_features, sim, lr=0.0001)

In [39]: %time agent.learn(500)
        episode= 500 | treward= 12.00 | max= 70.00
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

原则上，向历史金融时间序列添加白噪声可以生成无限数量的数据集来训练DQL智能体。改变噪声程度（即标准差）可能会使调整后的时间序列数据接近或非常不同于原始时间序列。反过来，这可能会使

## 参考文献

-   Boyle, Phelim P. “期权：一种蒙特卡洛方法。” *《金融经济学杂志》* 4, no. 3 (1977): 323–338.
-   Brennan, M. J., and E. S. Schwartz. “债券定价的均衡模型与市场效率检验。” *《金融与定量分析杂志》*, 15, no. 3 (1980): 361–372.
-   Glasserman, Paul. *《金融工程中的蒙特卡洛方法》*. 纽约: Springer, 2004.
-   Halevy, Alon, Peter Norvig, and Fernando Preira. “数据的不合理有效性。” *《IEEE智能系统》* 24, no. 2 (2009年5月): 8–12.
-   Hilpisch, Yves. *《Python衍生品分析：数据分析、建模、模拟、校准与对冲》*. Chichester, MA: Wiley Finance, 2015.
-   Hilpisch, Yves. *《Python金融：掌握数据驱动金融》*. 第2版. Sebastopol, CA: O’Reilly, 2018.
-   Vasicek, Oldrich. “期限结构的均衡特征。” *《金融经济学杂志》* 5, no. 2 (1977年11月): 177–188.

3 关于金融模型校准背景下的详细信息、数值技术和Python代码示例，请参见 Hilpisch (2015)。

## DQLAgent Python 类

以下Python代码来自 dqlagent.py 模块，包含本章使用的 DQLAgent 类：

```python
#
# Deep Q-Learning Agent
#
# (c) Dr. Yves J. Hilpisch
# Reinforcement Learning for Finance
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
        self.memory = deque(maxlen=2000)
        self.batch_size = 32
        self.gamma = 0.5
        self.trewards = list()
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
                self.f = f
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
                    templ = f'episode={self.episodes:4d} | '
                    templ += f'treward={treward:7.3f}'
                    templ += f' | max={self.max_treward:7.3f}'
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

# 第五章
生成数据

> 在提出的*对抗网络*框架中，生成模型与一个对手——判别模型——相互博弈：判别模型学习判断一个样本是来自模型分布还是数据分布。生成模型可以被看作类似于一个伪造者团队，试图制造假币并在不被发现的情况下使用；而判别模型则类似于警察，试图检测假币。这场游戏中的竞争推动两个团队不断改进他们的方法，直到伪造品与真品无法区分。
—Goodfellow 等人 (2014)

在其开创性论文中，Goodfellow 等人 (2014) 介绍了*生成对抗网络*（GANs），它依赖于所谓的*生成器*和*判别器*。生成器在给定的数据集上进行训练。其目的是生成在“性质”上（即在统计意义上）与原始数据集相似的数据。判别器则被训练用于区分来自原始数据集的样本和由生成器生成的样本。目标是训练生成器，使其产生的样本无法被判别器与原始样本区分开来。

尽管这种方法初听起来可能相对简单，但自其发表以来，已经出现了大量突破性的应用。如今，GANs 可以创建图像、绘画、卡通、文本、诗歌、歌曲、计算机代码，甚至视频，这些内容几乎无法区分，甚至不可能与人类作品区分开来。仅在2022年至2024年间，就发布了如此多的GANs——包括开源和商业的——以至于无法提供详尽的列表。

GANs 也可用于创建合成时间序列数据，这些数据又可用于训练强化学习智能体。类似于第4章中的噪声数据和蒙特卡洛模拟（MCS）方法，GANs 可以生成理论上无限集合的合成时间序列。

本章内容安排如下。第68页的“简单示例”展示了如何基于确定性函数生成的数据来训练一个GAN。第73页的“金融示例”则基于金融工具的历史收益率数据来训练GAN。生成器的目标是生成合成收益率数据，理想情况下，判别器无法将其与真实收益率数据区分开来。此外，还应用了Kolmogorov-Smirnov（KS）统计检验，以说明合成收益率数据在传统统计检验中也可能与真实数据无法区分。

## 简单示例

本节处理由确定性数学函数生成的数据。首先，是一些典型的Python导入和配置：

```
In [1]: import os
        import numpy as np
        import pandas as pd
        from pylab import plt, mpl

In [2]: import tensorflow as tf
        from tensorflow.keras.models import Sequential
        from tensorflow.keras.layers import Dense
        from tensorflow.keras.optimizers.legacy import Adam
        from sklearn.preprocessing import StandardScaler

In [3]: plt.style.use('seaborn-v0_8')
        mpl.rcParams['figure.dpi'] = 300
        mpl.rcParams['savefig.dpi'] = 300
        mpl.rcParams['font.family'] = 'serif'
        os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'
```

其次，原始数据由一个简单的数学函数生成并进行归一化处理。图5-1以折线图形式展示了这两个数据集：

```
In [4]: x = np.linspace(-2, 2, 500) ①

In [5]: def f(x):
            return x ** 3 ②

In [6]: y = f(x) ③

In [7]: scaler = StandardScaler() ④

In [8]: y_ = scaler.fit_transform(y.reshape(-1, 1)) ④

In [9]: plt.plot(x, y, 'r', lw=1.0,
                label='real data')
        plt.plot(x, y_, 'b--', lw=1.0,
                label='normalized data')
        plt.legend();
```

1.  生成给定区间的输入值
2.  定义数学函数（一个三次单项式）
3.  生成输出值
4.  使用高斯归一化对数据进行标准化

![](img/01065ef05b3a9e58bade4428417683bf_82_0.png)

图5-1. 真实数据（实线）；归一化数据（虚线）

以下Python代码创建了GAN的第一个组件：*生成器*。它是一个用于估计的简单、标准的深度神经网络（DNN）：

```
In [10]: def create_generator(hu=32):
            model = Sequential()
            model.add(Dense(hu, activation='relu', input_dim=1))
            model.add(Dense(hu, activation='relu'))
            model.add(Dense(1, activation='linear'))
            return model
```

GAN的第二个组件是*判别器*，它通过以下Python函数创建。该模型同样是一个简单、标准的DNN——但这次是用于二元分类：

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

GAN的创建是将生成器和判别器模型作为以下函数的输入参数。对于GAN，判别器被设置为“不可训练”——只有生成器在GAN中被训练：

```
In [12]: def create_gan(generator, discriminator, lr=0.001):
            discriminator.trainable = False ❶
            model = Sequential()
            model.add(generator) ❷
            model.add(discriminator) ❸
            model.compile(loss='binary_crossentropy',
                         optimizer=Adam(learning_rate=lr))
            return model
```

```
In [13]: generator = create_generator() ❹
        discriminator = create_discriminator() ❹
        gan = create_gan(generator, discriminator, 0.0001) ❹
```

❶ 判别器模型不被训练。
❷ 生成器模型首先被添加到GAN中。
❸ 判别器模型其次被添加到GAN中。
❹ 三个模型按顺序创建。

三个模型创建完毕后，就可以开始训练模型了。以下Python代码在多个训练周期（epoch）上训练模型，每个周期使用随机采样的给定大小的批次（batch）：

```
In [14]: from numpy.random import default_rng

In [15]: rng = default_rng(seed=100)

In [16]: def train_models(y_, epochs, batch_size):
            for epoch in range(epochs):
                # 生成合成数据
                noise = rng.normal(0, 1, (batch_size, 1)) ❶
                synthetic_data = generator.predict(noise, verbose=False) ❷

                # 训练判别器
                real_data = y_[rng.integers(0, len(y_), batch_size)] ❸
                discriminator.train_on_batch(real_data, np.ones(batch_size)) ❹
                discriminator.train_on_batch(synthetic_data,
                                           np.zeros(batch_size)) ❺

                # 训练生成器
                noise = rng.normal(0, 1, (batch_size, 1))
                gan.train_on_batch(noise, np.ones(batch_size))

                # 打印进度
                if epoch % 1000 == 0:
                    print(f'Epoch: {epoch}')
            return real_data, synthetic_data
```

```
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

1.  生成标准正态分布的噪声...
2.  ...作为生成器的输入以创建合成数据
3.  从真实数据集中随机采样数据
4.  在真实数据样本上训练判别器（标签为1）
5.  在合成数据样本上训练判别器（标签为0）
6.  生成标准正态分布的噪声...
7.  ...作为训练生成器的输入

图5-2展示了训练过程中的最后一批真实数据和合成数据样本。这些是判别器所面对的数据集。仅凭视觉检查，很难判断这些数据集是否来自真实数据。正确做出这种判断正是判别器所努力追求的目标：

```
In [18]: plt.plot(real_data, 'r', lw=1.0,
            label='real data (last batch)')
        plt.plot(synthetic_data, 'b:', lw=1.0,
         label='synthetic data (last batch)')
        plt.legend();
```

![](img/01065ef05b3a9e58bade4428417683bf_85_0.png)

图5-2. 归一化的真实和合成数据样本

更深入的分析可以揭示GAN生成的合成数据集与来自数学函数的真实数据相比的统计特性。

为此，以下Python代码生成了几个与真实数据集长度相同的合成数据集。一些描述性统计量——如最小值、均值和最大值——可以说明合成数据集与真实数据集的相似性。此外，数据的归一化被逆转。我们可以看到，真实数据集和合成数据集的描述性统计量差异并不太大：

```
In [19]: data = pd.DataFrame({'real': y}, index=x)

In [20]: N = 5
        for i in range(N):
            noise = rng.normal(0, 1, (len(y), 1))
            synthetic_data = generator.predict(noise, verbose=False)
            data[f'synth_{i:02d}'] = scaler.inverse_transform(synthetic_data)

In [21]: data.describe().round(3)
Out[21]:
         real  synth_00  synth_01  synth_02  synth_03  synth_04
count  500.000   500.000   500.000   500.000   500.000   500.000
mean   -0.000    -0.110    -0.107    -0.311    -0.142    -0.128
std     3.045     2.768     2.888     2.776     2.898     3.016
min    -8.000   -12.046   -11.748   -10.252   -10.033    -8.818
25%    -1.000    -0.890    -1.035    -1.241    -1.119    -1.193
50%    -0.000    -0.031    -0.035    -0.048    -0.046    -0.041
75%     1.000     0.862     0.884     0.546     0.731     0.746
max     8.000     9.616    11.951     8.266     7.449     9.399
```

生成了五个完整长度的合成数据集。

真实数据集是由一个*单调递增*函数生成的。因此，以下可视化展示了真实数据集和合成生成的数据集，按值从小到大升序排列。如图5-3所示，排序后的合成数据很好地捕捉了真实数据的基本形状。它在0附近表现得尤其好。在区间的左右极限处则表现不佳。数据集的相似性通过第一个合成数据集相对较低的均方误差（MSE）得以体现：

```
In [22]: ((data.apply(np.sort)['real'] -
            data.apply(np.sort)['synth_00']) ** 2).mean()
Out[22]: 0.22622928664937703

In [23]: data.apply(np.sort).plot(style=['r'] + N * ['b--'], lw=1, legend=False);
```

给定真实数据集，排序后的第一个合成数据集的MSE

![](img/01065ef05b3a9e58bade4428417683bf_86_0.png)

## 金融示例

本节将第68页“简单示例”中的GAN方法应用于金融收益率数据。生成器的目标是生成判别器无法与真实收益率数据区分开的合成收益率数据。Python代码基本相同。

首先，获取金融数据并计算对数收益率，然后进行归一化处理：

```python
In [24]: raw = pd.read_csv('https://certificate.tpq.io/rl4finance.csv',
                  index_col=0, parse_dates=True).dropna()

In [25]: rets = raw['GLD'].iloc[-2 * 252:]
         rets = np.log((rets / rets.shift(1)).dropna())
         rets = rets.values

In [26]: scaler = StandardScaler()

In [27]: rets_ = scaler.fit_transform(rets.reshape(-1, 1))
```

1.  从远程源获取金融数据集
2.  为给定的标的选取价格数据的子集
3.  根据价格数据计算对数收益率
4.  将 pandas Series 对象转换为 numpy ndarray 对象
5.  对对数收益率应用高斯归一化

其次，创建三个模型：生成器、判别器和 GAN 本身：

```python
In [28]: rng = default_rng(100)
         tf.random.set_seed(100)

In [29]: generator = create_generator(hu=24)
         discriminator = create_discriminator(hu=24)
         gan = create_gan(generator, discriminator, lr=0.0001)
```

第三，训练模型：

```python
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

第四，生成合成数据。图 5-4 展示了真实的对数收益率和一组合成数据以供比较：

```python
In [31]: data = pd.DataFrame({'real': rets})

In [32]: N = 25

In [33]: for i in range(N):
            noise = np.random.normal(0, 1, (len(rets_), 1))
            synthetic_data = generator.predict(noise, verbose=False)
            data[f'synth_{i:02d}'] = scaler.inverse_transform(synthetic_data)

In [34]: res = data.describe().round(4)
         res.iloc[:, :5]
```

Out[34]:

| | real | synth_00 | synth_01 | synth_02 | synth_03 |
|---|---|---|---|---|---|
| count | 503.0000 | 503.0000 | 503.0000 | 503.0000 | 503.0000 |
| mean | 0.0002 | 0.0003 | 0.0007 | -0.0001 | 0.0003 |
| std | 0.0090 | 0.0088 | 0.0082 | 0.0084 | 0.0084 |
| min | -0.0302 | -0.0269 | -0.0385 | -0.0277 | -0.0246 |
| 25% | -0.0052 | -0.0052 | -0.0044 | -0.0054 | -0.0046 |
| 50% | 0.0003 | -0.0004 | 0.0007 | 0.0001 | 0.0008 |
| 75% | 0.0054 | 0.0059 | 0.0062 | 0.0045 | 0.0051 |
| max | 0.0316 | 0.0263 | 0.0275 | 0.0321 | 0.0306 |

```python
In [35]: data.iloc[:, :2].plot(style=['r', 'b--', 'b--'], lw=1, alpha=0.7);
```

1.  生成随机合成数据
2.  对数据进行逆变换并存储
3.  显示真实数据和合成数据的描述性统计

![](img/01065ef05b3a9e58bade4428417683bf_88_0.png)

图 5-4. 真实与合成的对数收益率

以下 Python 代码基于直方图比较真实和合成的对数收益率（见图 5-5）。直方图显示出高度的相似性：

```python
In [36]: data['real'].plot(kind='hist', bins=50, label='real',
                     color='r', alpha=0.7)
        data['synth_00'].plot(kind='hist', bins=50, alpha=0.7,
                     label='synthetic', color='b', sharex=True)
        plt.legend();
```

![](img/01065ef05b3a9e58bade4428417683bf_89_0.png)

图 5-5. 真实与合成对数收益率的直方图

图 5-6 提供了另一种比较，这次是基于真实和合成对数收益率的经验累积分布函数（CDF）：

```python
In [37]: plt.plot(np.sort(data['real']), 'r', lw=1.0, label='real')
        plt.plot(np.sort(data['synth_00']), 'b--', lw=1.0, label='synthetic')
        plt.legend();
```

![](img/01065ef05b3a9e58bade4428417683bf_90_0.png)

图 5-6. 真实与合成对数收益率的 CDF

最后，以下 Python 代码可视化了累积的真实总收益率以及若干合成的累积对数收益率时间序列。真实金融时间序列看起来就像是由 GAN 生成的。如果没有视觉上的高亮标记，真实金融时间序列确实可能与其他过程无法区分（见图 5-7）：

```python
In [38]: sn = N
        data.iloc[:, 1:sn + 1].cumsum().apply(np.exp).plot(
            style='b--', lw=0.7, legend=False)
        data.iloc[:, 1:sn + 1].mean(axis=1).cumsum().apply(
            np.exp).plot(style='g', lw=2)
        data['real'].cumsum().apply(np.exp).plot(style='r', lw=2);
```

![](img/01065ef05b3a9e58bade4428417683bf_91_0.png)

图 5-7. 真实与合成的累积对数收益率序列

## Kolmogorov-Smirnov 检验

Kolmogorov-Smirnov（KS）检验是一种统计检验，用于回答以下问题：一个给定的数据样本来自某个给定分布的可能性有多大？¹ 这种检验非常适用于本章的情境。已知一个金融工具历史收益率的频率分布，这是一切的起点。基于这些历史收益率训练一个 GAN。然后，GAN 会合成生成多个收益率样本。问题是，应用 KS 检验，一个给定的合成样本来自历史观测收益率原始分布的可能性有多大？换句话说，生成器不仅能欺骗判别器，还能欺骗 KS 检验吗？

以下 Python 代码对合成生成的数据样本实施了 KS 检验。结果显示，在所有情况下，KS 检验都表明样本很可能来自原始分布。图 5-8 展示了 KS 检验 p 值的频率分布。所有 p 值都高于 0.05 的阈值（见垂直线）——在许多情况下，这些值显著大于阈值。GAN 似乎成功地欺骗了 KS 检验，使其认为合成样本来自原始分布：

¹ KS 检验可追溯至 Kolmogorov 于 1933 年发表的开创性论文。

```python
In [39]: from scipy import stats

In [40]: pvs = list()
        for i in range(N):
            pvs.append(stats.kstest(data[f'synth_{i:02d}'],
                                    data['real']).pvalue)
        pvs = np.array(pvs)

In [41]: np.sort((pvs > 0.05).astype(int))
Out[41]: array([1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
       1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1])

In [44]: sum(np.sort(pvs > 0.05)) / N
Out[44]: 1.0

In [43]: plt.hist(pvs, bins=100)
        plt.axvline(0.05, color='r');
```

![](img/01065ef05b3a9e58bade4428417683bf_92_0.png)

图 5-8. KS 检验 p 值的直方图

![](img/01065ef05b3a9e58bade4428417683bf_93_0.png)

## GAN 的威力

使用 GAN 方法生成合成时间序列数据似乎是一个极好的选择。可视化通常无法让人类观察者区分真实数据和合成数据。深度神经网络（DNN），即判别器，也无法正确区分数据集。此外，正如本节所示，传统且广泛使用的统计检验也未能正确区分真实数据和合成数据。对于强化学习（RL）项目，GAN 似乎提供了一种选择，可以生成理论上无限多的合成数据集，这些数据集具备原始目标数据集的所有特性。

## 结论

神经网络可以被训练来生成与真实金融数据相似甚至无法区分的数据。本章介绍了基于从确定性数学函数生成的简单样本数据的 GAN。然后展示了如何将相同的 GAN 架构应用于真实金融时间序列的对数收益率。其结果是获得了理论上无限数量的生成金融时间序列，可用于 RL 或其他金融应用。Creswell 等人（2017）提供了 GAN 的早期概述，而 Eckerli 和 Osterrieder（2021）则特别针对金融领域的 GAN 进行了阐述。

乍一看，GAN 似乎在做与第 4 章的 MCS 方法非常相似的事情。然而，两者存在重大差异。MCS 通常依赖于相对简单、简约的数学模型。可以选择几个参数来反映待模拟真实金融时间序列的某些统计事实。一种这样的方法是将模型参数校准到待模拟价格序列的金融工具的流动性交易期权价格上。²

另一方面，GAN 学习的是待合成生成的对数收益率的完整分布。生成器 DNN 的训练是在与判别器 DNN 的竞争中进行的，因此生成器在模仿历史分布方面变得越来越好。同时，判别器在区分真实样本和合成的对数收益率样本方面也变得越来越好。两个 DNN 都有望在训练过程中改进，以整体上取得良好效果。

下一部分及后续章节将关于深度 Q 学习（DQL）算法在典型动态金融问题中的应用。它们利用了

² Hilpisch（2015）详细介绍了在期权定价和对冲背景下，用于 MCS 的随机模型的校准。

## 参考文献

- Creswell, Antonia 等. “生成对抗网络：概述”. 2017年10月19日.
- Eckerli, Florian, 和 Joerg Osterrieder. “金融领域的生成对抗网络：概述”. 2021年6月11日.
- Goodfellow, Ian 等. “生成对抗网络”. 2014年6月10日.
- Hilpisch, Yves. *基于Python的衍生品分析：数据分析、模型、模拟、校准与对冲*. Chichester, MA: Wiley Finance, 2015.
- Kolmogorov, Andrey N. “论经验确定分布律.” *Giornale dell’Istituto Italiano degli Attuari* 4 (1933): 83–91.

## 第三部分

## 金融应用

本书的第三部分将前两部分介绍的算法和技术应用于经典的金融问题：

- 第6章将深度Q学习应用于单一金融工具的算法交易。它建立在第3章讨论的预测博弈基础上。本章使用蒙特卡洛模拟数据来训练一个名为TradingAgent的金融Q学习智能体。该FQL智能体的目标是通过做多和做空单一金融工具来最大化利润。
- 第7章使用DQL来学习如何对冲，或者更准确地说，复制Black-Scholes-Merton（1973）期权定价开创性模型中的欧式看涨期权。HedgingAgent能够仅通过使用市场可观察数据来学习适当的对冲策略。例如，智能体知道标的资产的当前价格、到期时间和当前期权价格。
- 第8章将强化学习应用于投资管理中的三个经典问题。第一个问题是确定风险资产和无风险资产之间的最优配置，通常称为两基金分离。第二个问题侧重于寻找两个负相关风险资产之间的最优配置。第三个问题将其扩展到三个风险资产之间的最优配置。本章开发的InvestingAgent在两种和三种资产情况下生成的夏普比率始终超过单个风险资产。
- 第9章解决了在多个交易日内以成本效益方式清算大量股票头寸的挑战。ExecutionAgent在考虑永久市场冲击成本、临时市场冲击成本和执行风险（这些是此背景下通常需要考虑的因素）的同时，学习近似最优的清算轨迹。本章引入了一种*演员-评论家算法*，作为前几章使用的DQL算法的替代方案。本章的问题还有一点不同，即每个动作（交易）都通过一个同时适用于所有动作的额外约束与其他每个动作相关联。

## 第6章
## 算法交易

> 自动化股票交易系统被主要投资机构广泛使用。其中一些系统仅仅是自动化执行人类基金经理发出的特定买卖订单的方式，而另一些则追求复杂的交易策略，以适应不断变化的市场条件。
—Bostrom (2014)

高盛等金融巨头和许多最大的对冲基金都在启用人工智能驱动的系统，这些系统能够预见市场趋势并做出比人类更好的交易。
—Maney (2017)

在第3章中，深度Q学习智能体学习预测金融工具价格走势的未来方向。我们称之为*金融预测博弈*。将预测博弈解释为DQL智能体学习在金融市场中进行算法交易是一个自然的进展。对上涨走势的预测可以被解释为对感兴趣的金融工具采取多头头寸。类似地，对下跌走势的预测被解释为空头头寸。随着时间的推移，预测也可能意味着保持当前头寸不变。

除了将预测博弈重新解释为算法交易外，还需要实现金融方面。在金融工具中持有多头或空头头寸会导致该头寸产生正或负的回报。因此，为了评估算法交易DQL智能体的金融表现，必须将其头寸与这些头寸的回报联系起来，特别是评估智能体的累计盈亏。

本章内容安排如下。第86页的“预测博弈 revisited”回顾了第3章的预测博弈以及那里开发的Finance环境。它还使用了第56页“模拟时间序列数据”中的Simulation环境，用任意数量的模拟时间序列替换了Finance类中的单个固定历史时间序列。第89页的“交易环境”介绍了一个交易环境，该环境模拟金融工具价格的演变，其思路与第56页的“模拟时间序列数据”类似。该环境允许在价格本身和对数收益率之外选择额外的金融特征。第94页的“交易智能体”在模拟数据上训练名为TradingAgent的金融Q学习智能体，并测试训练后智能体与随机投资智能体相比的金融表现。

### 预测博弈 revisited

本节回顾第3章的金融预测博弈。为简化说明，Finance环境从一个Python模块导入（参见第98页的“Finance环境”），DQLAgent类也是如此（参见第100页的“DQLAgent类”）。DQLAgent类在多个实例中进行了修改。主要目标是让原始的DQLAgent类作为一个特例，同时允许多个特征而不仅仅是一个。首先，执行常规导入：

```
In [1]: import math
        import random
        import numpy as np
        import pandas as pd
        from pylab import plt, mpl

In [2]: plt.style.use('seaborn-v0_8')
        mpl.rcParams['figure.dpi'] = 300
        mpl.rcParams['savefig.dpi'] = 300
        mpl.rcParams['font.family'] = 'serif'
        np.set_printoptions(suppress=True)
```

以下Python代码导入Finance类并可视化所选符号的价格时间序列（参见图6-1）：

```
In [3]: from finance import *

In [4]: finance = Finance('GLD', 'r', min_accuracy=47.5,
                        n_features=8)

In [5]: finance.data[finance.symbol].plot(title=finance.symbol,
                                        lw=1.0, c='b');
```

![](img/01065ef05b3a9e58bade4428417683bf_100_0.png)

图6-1. 历史金融时间序列数据

Finance环境对象实例化后，DQL智能体就可以开始工作了。以下Python代码训练智能体并实施少量测试。在测试期间，假设最小阈值准确度为0，以便智能体总能达到数据的末尾。达到的准确度没有变化，因为数据集是固定的，智能体只利用其神经网络中体现的已获得知识：

```
In [6]: from dqlagent import *

In [7]: random.seed(100)
        tf.random.set_seed(100)

In [8]: dqlagent = DQLAgent(finance.symbol, finance.feature,
                          finance.n_features, finance, lr=0.0001)

In [9]: %time dqlagent.learn(500)
        episode= 500 | treward= 8.00 | max= 12.00
        CPU times: user 14.5 s, sys: 1.96 s, total: 16.4 s
        Wall time: 13.2 s

In [10]: dqlagent.test(3)
         total reward=2507 | accuracy=0.516
         total reward=2507 | accuracy=0.516
         total reward=2507 | accuracy=0.516
```

同一个DQL智能体默认也可以与第56页“模拟时间序列数据”中的Simulation环境交互。该类从另一个Python模块导入（参见第102页的“Simulation环境”）。选择的参数化导致了一个负趋势的时间序列，如图6-2所示：

```
In [11]: from simulation import Simulation

In [12]: random.seed(500)

In [13]: simulation = Simulation('SYMBOL', 'r', 4, '2025-1-1', '2027-1-1',
                               2 * 252, min_accuracy=0.5, x0=1, kappa=1,
                               theta=0.75, sigma=0.1, new=True, normalize=True)

In [14]: for _ in range(5):
             simulation.reset()
             simulation.data[simulation.symbol].plot(title=simulation.symbol,
                                                    lw=1.0, c='b');
```

![](img/01065ef05b3a9e58bade4428417683bf_101_0.png)

图6-2. 模拟的、有趋势的金融时间序列数据

这一次，DQL智能体在每个学习阶段都会面临一个新的、模拟的时间序列。测试运行也是如此，因此每次运行的准确度都会变化：

```
In [15]: random.seed(100)
         tf.random.set_seed(100)

In [16]: agent = DQLAgent(simulation.symbol, simulation.feature,
                          simulation.n_features, simulation)
```

## 交易环境

第56页的“模拟时间序列数据”介绍了蒙特卡洛模拟（MCS）作为一种生成理论上无限多具有特定特征（如趋势性或均值回归）的不同时间序列的方法。上一节在此类模拟时间序列数据的背景下，回顾了第3章设定的预测博弈情境。

本节开发了一个新的但类似的环境，利用MCS方法并从模拟数据中推导出多个金融特征。该环境允许智能体检索多个此类特征，并指定滞后数量作为环境状态。这种方法显著丰富了环境状态（与第56页“模拟时间序列数据”中的`Simulation`类相比），以提高DQL智能体的预测能力。

为了保持简单并与第3章实现的强化学习（RL）方法一致，DQL智能体应像以前一样，在两个可能的动作中选择一个。它们被解释为对价格被模拟的金融工具采取多头头寸或空头头寸。

以下Python代码提供了`Trading`类的初始化方法。该类要求预测的最低准确率和训练期间的最低财务表现。它还允许使用杠杆，因为这在例如外汇（FX）交易中很典型：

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

`.step()`方法的主要区别在于它检查了所需的最低表现。这与准确率检查一样，有一个特定数量K线的宽限期：

```python
In [24]: class Trading(Trading):
            def step(self, action):
                correct = action == self.data['d'].iloc[self.bar]
                ret = self.data['r'].iloc[self.bar] * self.leverage
                reward_ = 1 if correct else 0
                pl = abs(ret) if correct else -abs(ret) ①
                reward = reward_
```

> ¹ 例如，pandas-ta包提供了一种高效的方法，可以将典型的金融指标（特征）添加到给定的金融时间序列中。

## 交易代理

与第100页“DQLAgent类”中的DQLAgent类相比，只需更改DNN模型架构以适应多特征。更具体地说，输入层被调整为适应具有多个滞后期的多特征：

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

至此，算法交易的设置完成。为了创建一个基准来比较算法交易代理的性能，以下代码实例化了Trading对象，并在没有任何预先训练的情况下生成测试结果。为此，使用DNN初始化的随机权重来生成交易预测。由于环境配置使得模拟价格过程的长期均值（theta）远低于初始价格（x0），因此所有模拟价格过程的平均价值都显著下降。随机代理在所有测试运行中都实现了负性能。图6-4显示了实现的性能直方图。总体净性能为负：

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

以下代码训练TradingAgent并相应地更新神经网络中的权重。代理学习到模拟时间序列平均而言是下降的，并采取更多空头头寸以从价格下跌中获利。这种方法产生了显著的正平均性能，说明了训练后的代理优于简单的随机代理。训练后的代理从未亏损。图6-5显示了与随机代理相比实现的性能直方图：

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

```python
plt.hist(random_performances, bins=30,
    color='b', label='random (left)')
plt.hist(tradingagent.performances, bins=30,
    color='r', label='trained(right)')
plt.xlabel('gross performance')
plt.ylabel('frequency')
plt.legend();
```

![](img/01065ef05b3a9e58bade4428417683bf_110_0.png)

图6-5. 测试性能直方图（训练后与随机FQL代理对比）

## 结论

本章讨论了用于算法交易的深度Q学习。其设置与第3章讨论的金融预测游戏相似，这就是为什么它被作为第三部分的第一个金融应用来介绍。

本章使用了一个继承自第100页“DQLAgent类”中DQLAgent类的TradingAgent类，这不仅与本书前面介绍的环境保持一致，还允许更丰富的状态空间，具有多特征和多个滞后期。适应多特征所需的唯一调整是关于神经网络的输入层。交易环境基于第56页“模拟时间序列数据”中介绍的蒙特卡洛模拟方法构建，并添加了交易智能体可选择的多种金融特征。

第94页的“交易智能体”展示了交易智能体能够轻松学习到模拟价格过程随时间下降的规律，并且其表现远超随机智能体。

Hilpisch (2020) 在算法交易背景下提供了关于深度Q学习的更多细节。该书不仅展示了如何通过向量化和基于事件的回测来评估深度Q学习智能体的性能，还介绍了如何通过API接入交易平台来部署训练好的深度Q学习智能体进行实时算法交易。

下一章将重点探讨将深度Q学习应用于学习如何动态复制（或进行德尔塔对冲）欧式看涨期权的问题。

## 参考文献

- Bostrom, Nick. *超级智能：路径、危险与策略*. 英国牛津：牛津大学出版社，2014.
- Hilpisch, Yves. *人工智能在金融中的应用：基于Python的指南*. 美国加利福尼亚州塞瓦斯托波尔：O’Reilly，2020.
- Maney, Kevin. “高盛被解雇：人工智能将如何改变华尔街.” *新闻周刊*，2017年2月26日.
- Vasicek, Oldrich. “期限结构的均衡特征.” *金融经济学杂志* 5, no. 2 (1977年11月): 177–188.

## 金融环境

Python模块 `finance.py` 提供了第3章中的 `Finance` 类：

```python
#
# 基于历史数据的金融环境
#
# (c) Dr. Yves J. Hilpisch
# 金融强化学习
#

import random
import numpy as np
import pandas as pd


class ActionSpace:
    def sample(self):
        return random.randint(0, 1)


class Finance:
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

## DQLAgent 类

Python模块 `dqlagent.py` 提供了第3章中的 `DQLAgent` 类。此处展示的版本实现了一些调整和泛化，例如允许使用多个特征而不仅仅是一个。其他更改较小，通常属于技术性质：

```python
#
# 深度Q学习智能体
#
# (c) Dr. Yves J. Hilpisch
# 金融强化学习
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
        self.memory = deque(maxlen=2000)
        self.batch_size = 32
        self.gamma = 0.5
        self.trewards = list()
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
                self.f = f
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
                    templ = f'episode={self.episodes:4d} | '
                    templ += f'treward={treward:7.3f}'
                    templ += f' | max={self.max_treward:7.3f}'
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

## 模拟环境

Python模块 `simulation.py` 提供了第56页“模拟时间序列数据”中的 `Simulation` 类：

```python
#
# 蒙特卡洛模拟环境
#
# (c) Dr. Yves J. Hilpisch
# 金融强化学习
#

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

下一节将介绍该模型的主要元素，讨论 Delta 对冲和期权复制，并通过数值示例说明如何通过动态交易一种风险资产和一种无风险资产（例如，一只股票和一只债券）来实现期权复制。在此背景下，*动态对冲*、*Delta 对冲*、*动态复制*和*期权复制*可以互换使用，尽管在实践中它们的目标和实现方式可能存在差异。Taleb (1996) 深入探讨了动态对冲的理论和实践方面。第115页的“对冲环境”构建了一个适合模拟期权动态复制的金融环境。第121页的“对冲主体”调整了第100页“DQLAgent 类”中的 DQL 主体，使得生成的 HedgingAgent 类能够在 BSM73 模型中学习期权复制。该主体仅通过观察模型参数的一个子集和期权价格来学习欧式看涨期权的动态复制。正如本书通篇所常见的，该主体对模型本身没有任何知识（即，它进行“无模型”学习），它也不知道 Delta 是什么，或者 Delta 如何被推导和使用。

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

其次，实现 BSM73 的 `bsm_call_value()` 估值函数的导入和应用：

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

```python
        'b': self.bond, 'phi': phi_value,
        'C': self.new_state[3], 'p&l[$]': pl,
        'p&l[%]': pl / max(self.new_state[3],
                          1e-4) * 100,
        'St': self.new_state[0],
        'Bt': self.new_state[1],
        'K': self.strike, 'r': self.short_rate,
        'sigma': self.volatility},
        index=[0]) ❻
    self.portfolios = pd.concat((self.portfolios, df),
                                ignore_index=True) ❻
    reward = -(phi_value - self.new_state[3]) ** 2 ❼
    self.stock = float(action) ❷
    self.bond = ((self.new_state[3] -
                  self.stock * self.new_state[0]) /
                 self.new_state[1]) ❸
    if self.bar == len(self.data) - 1: ❽
        done = True
    else:
        done = False
    self.state = self.new_state
    return self.state, float(reward), done, False, {}
```

- ❶ 初始动作被单独处理。
- ❷ 更新复制组合的股票头寸。
- ❸ 计算并更新债券头寸。
- ❹ 计算复制组合的收益。
- ❺ 根据复制组合收益和期权价值推导出盈亏。
- ❻ 将环境的数据点收集到一个DataFrame对象中。
- ❼ 基于盈亏的平方（即复制组合与看涨期权价值之差的平方）推导出奖励。
- ❽ 对冲持续进行，直到到期前一步。

以下Python代码实例化了一个对冲环境对象，并展示了风险资产的第一个模拟价格路径（见图7-5）：

```python
In [28]: S0 = 100.

In [29]: hedging = Hedging(S0=S0,
                          K=np.array([0.9, 0.95, 1., 1.05, 1.10]) * S0,
                          T=1.0, r_=[0, 0.01, 0.05],
                          sigma_=[0.1, 0.15, 0.2], steps=2 * 252)

In [30]: hedging.seed(750)

In [31]: hedging._simulate_data()
        (hedging.data / hedging.data.iloc[0]).plot(
            lw=1.0, style=['r--', 'b-.'])
        plt.xlabel('time step')
        plt.ylabel('price');
```

![](img/01065ef05b3a9e58bade4428417683bf_132_0.png)

图7-5. 风险资产和无风险资产的标准化价格路径

对冲环境实例化后，可以轻松展示随机对冲智能体的性能。随机对冲智能体从单位区间内均匀采样复制组合的股票头寸。通常，组合收益会显著偏离期权价值（见图7-6）。此外，组合收益可能呈现显著的负值，而这在期权价值的定义中是被排除的。

```python
In [32]: hedging.reset()
        for _ in range(hedging.steps - 1):
            hedging.step(hedging.action_space.sample())

In [33]: hedging.portfolios.head().round(4)
Out[33]:    e      s       b     phi       C  p&l[$]  p&l[%]       St  Bt  K  r  sigma
0   1  0.2678 -22.4876  3.8871  3.7649  0.1222  3.2447  98.4880  1.0  110.0  0  0.2
1   1  0.5623 -51.6103  4.7116  4.3306  0.3809  8.7957  100.1716  1.0  110.0  0  0.2
2   1  0.5996 -55.7307  4.3350  4.3258  0.0092  0.2131  100.1789  1.0  110.0  0  0.2
3   1  0.8360 -79.4251  4.7708  4.5103  0.2605  5.7760  100.7111  1.0  110.0  0  0.2
4   1  0.0274   1.7478  4.5084  4.4776  0.0308  0.6877  100.6422  1.0  110.0  0  0.2
```

```python
In [34]: hedging.portfolios[['C', 'phi']].plot(
            style=['r--', 'b-'], lw=1, alpha=0.7)
        plt.xlabel('time step')
        plt.ylabel('value');
```

![](img/01065ef05b3a9e58bade4428417683bf_133_0.png)

图7-6. 期权价值（C）和随机复制组合收益（phi）

图7-7展示了随机复制策略的绝对盈亏直方图：

```python
In [35]: hedging.portfolios['p&l[$]'].apply(abs).sum()
Out[35]: 133.4348359335141

In [36]: hedging.portfolios['p&l[$]'].hist(bins=35, color='b')
        plt.xlabel('P&L')
        plt.ylabel('frequency');
```

![](img/01065ef05b3a9e58bade4428417683bf_134_0.png)

图7-7. 随机复制策略的盈亏直方图

## 对冲智能体

本节开发一个深度Q学习智能体，它通过与对冲环境的交互来学习如何*动态复制*一个欧式看涨期权。相对于第100页“DQLAgent类”中的DQLAgent，需要进行几项修改。一个主要的改变是，智能体必须从无限多个选项中选择一个动作。这通常被称为*最优控制问题*。一个动作代表0到1之间的一个值，这与BSM73模型中期权的delta值可能范围一致。

以下代码继承自第100页“DQLAgent类”中的DQLAgent类。第一个主要改变是，输出层现在只产生一个浮点值。它根据深度神经网络（DNN），在给定环境状态以及由股票和债券头寸组成的组合的情况下，给出折现的总奖励：

```python
In [37]: from dqlagent import *

In [38]: random.seed(100)
        tf.random.set_seed(100)

In [39]: opt = keras.optimizers.legacy.Adam

In [40]: class HedgingAgent(DQLAgent):
            def _create_model(self, hu, lr):
                self.model = Sequential()
                self.model.add(Dense(hu, input_dim=self.n_features,
                                    activation='relu'))
                self.model.add(Dense(hu, activation='relu'))
                self.model.add(Dense(1, activation='linear'))
                self.model.compile(loss='mse',
                                   optimizer=opt(learning_rate=lr))
```

单值线性输出层

下一个主要改变是选择最优动作。这是通过一个优化过程来实现的。简单来说，智能体选择能使DNN预测的总奖励最大化的股票头寸：

```python
In [41]: from scipy.optimize import minimize

In [42]: class HedgingAgent(HedgingAgent):
            def opt_action(self, state):
                bnds = [(0, 1)]
                def f(state, x):
                    s = state.copy()
                    s[0, 6] = x
                    s[0, 7] = ((s[0, 3] - x * s[0, 0]) / s[0, 1])
                    return self.model.predict(s)[0, 0]
                try:
                    action = minimize(lambda x: -f(state, x), 0.5,
                                     bounds=bnds, method='Powell',
                                     )['x'][0]
                except:
                    action = self.env.stock
                return action

            def act(self, state):
                if random.random() <= self.epsilon:
                    return self.env.action_space.sample()
                action = self.opt_action(state)
                return action
```

待选动作（股票头寸）的边界。

函数f给出给定状态-动作对的总奖励。

优化过程针对可能的动作（delta值，即股票头寸）进行。

债券头寸由当前期权价值和股票头寸价值推导得出。

神经网络预测在给定状态下采取某个动作的总奖励并返回。

6 优化过程最小化函数f返回的负值（即最大化其值）。

7 获取用于利用的最优动作（股票头寸）。

在经验回放期间，智能体基于给定状态的最优动作推导出折现的延迟奖励：

```python
In [43]: class HedgingAgent(HedgingAgent):
            def replay(self):
                batch = random.sample(self.memory, self.batch_size)
                for state, action, next_state, reward, done in batch:
                    target = reward
                    if not done:
                        ns = next_state.copy()
                        action = self.opt_action(ns) ①
                        ns[0, 6] = action ②
                        ns[0, 7] = ((ns[0, 3] -
                            action * ns[0, 0]) / ns[0, 1]) ③
                        target += (self.gamma *
                            self.model.predict(ns)[0, 0]) ④
                    self.model.fit(state, np.array([target]), epochs=1,
                                   verbose=False)
                if self.epsilon > self.epsilon_min:
                    self.epsilon *= self.epsilon_decay
```

① 获取下一个状态的最优动作。

② 相应地更新下一个状态数组以反映最优股票头寸。

③ 同时更新由此产生的债券头寸。

④ 预测折现的延迟奖励。

最后，以下Python代码实现了一个简化的.test()方法，该方法同样依赖于优化过程，根据DNN的预测选择最优动作。该智能体的训练计算量相当大，这反映在相对较少的回合数却需要较长的运行时间上：

```python
In [44]: class HedgingAgent(HedgingAgent):
            def test(self, episodes, verbose=True):
                for e in range(1, episodes + 1):
                    state, _ = self.env.reset()
                    state = self._reshape(state)
                    treward = 0
                    for _ in range(1, len(self.env.data) + 1):
                        action = self.opt_action(state)
                        state, reward, done, trunc, _ = self.env.step(action)
                        state = self._reshape(state)
                        treward += reward
```

if done:
    templ = f'total penalty={treward:4.2f}'
    if verbose:
        print(templ)
    break

In [45]: random.seed(100)
        np.random.seed(100)
        tf.random.set_seed(100)

In [46]: hedgingagent = HedgingAgent('SYM', feature=None, n_features=8,
                                env=hedging, hu=128, lr=0.0001)

In [47]: episodes = 250

In [48]: %time hedgingagent.learn(episodes)
        episode= 250 | treward=-15.000 | max= -7.8044
        CPU times: user 14min 53s, sys: 3min 1s, total: 17min 54s
        Wall time: 14min 54s

In [49]: hedgingagent.epsilon
Out[49]: 0.5348427211156283

考虑到该智能体对BSM73模型或该模型中欧式看涨期权的delta一无所知，其表现相当不错。在许多情况下，智能体构建出几乎完美的复制组合，导致非常小的复制误差。平均复制误差也接近于零。图7-8展示了股票价格、欧式看涨期权价值以及对冲智能体构建的复制组合价值的演变过程。该图仅显示了某次特定测试运行中总数据点的一个子集：

In [50]: %time hedgingagent.test(10)
        total penalty=-10.61
        total penalty=-9.11
        total penalty=-1.26
        total penalty=-4.90
        total penalty=-2.79
        total penalty=-7.03
        total penalty=-7.55
        total penalty=-3.15
        total penalty=-17.08
        total penalty=-19.22
        CPU times: user 1min 33s, sys: 15.1 s, total: 1min 48s
        Wall time: 1min 30s

In [51]: n = max(hedgingagent.env.portfolios['e'])
        n -= 1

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

In [53]: p = hedgingagent.env.portfolios[
            hedgingagent.env.portfolios['e'] == n].iloc[0][
            ['K', 'r', 'sigma']]

In [54]: title = f"CALL | K={p['K']:.1f} | r={p['r']} | sigma={p['sigma']}"

In [55]: hedgingagent.env.portfolios[
            hedgingagent.env.portfolios['e'] == n][
            ['phi', 'C', 'St']].iloc[:100].plot(
            secondary_y='St', title=title, style=['r-', 'b--', 'g:'], lw=1)
        plt.xlabel('time step')
        plt.ylabel('value');

1. 选择一次特定的测试运行
2. 计算该次运行的统计数据

![](img/01065ef05b3a9e58bade4428417683bf_138_0.png)

图7-8. 期权与复制组合价值对比

图7-9展示了该次特定测试运行的复制误差直方图：

In [56]: hedgingagent.env.portfolios[
            hedgingagent.env.portfolios['e'] == n]['p&l[$]'].hist(
            bins=35, color='blue')
        plt.title(title)
        plt.xlabel('P&L')
        plt.ylabel('frequency');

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

```
In [8]: class Investing:
        def __init__(self, S0, T, r_, mu_, sigma_, steps, amount):
            self.initial_value = S0
            self.maturity = T
            self.short_rate_ = r_ ❶
            self.index_drift_ = mu_ ❶
            self.volatility_ = sigma_ ❶
            self.steps = steps
            self.initial_balance = amount ❷
            self.portfolio_value = amount ❸
            self.portfolio_value_new = amount ❹
            self.observation_space = observation_space(4)
            self.osn = self.observation_space.shape[0]
            self.action_space = action_space(1)
            self._generate_data()
            self.portfolios = pd.DataFrame()
            self.episode = 0
```

- ❶ 这些参数可以作为包含多个值的可迭代对象传入。
- ❷ 存储初始投资额。
- ❸ 初始化当前投资组合价值。
- ❹ 初始化新的投资组合价值。

下一个方法模拟风险资产的路径，并计算无风险资产的值：

```
In [9]: class Investing(Investing):
        def _generate_data(self):
            s = [self.initial_value]
            self.short_rate = random.choice(self.short_rate_)
            self.index_drift = random.choice(self.index_drift_)
            self.volatility = random.choice(self.volatility_)
            self.dt = self.maturity / self.steps
            for t in range(1, self.steps + 1):
                st = s[t - 1] * math.exp(((self.index_drift -
                    self.volatility ** 2 / 2) * self.dt +
                    self.volatility * math.sqrt(
                        self.dt) * random.gauss(0, 1))
                )
                s.append(st)
            self.data = pd.DataFrame(s, columns=['Xt'])
            self.data['Yt'] = self.initial_value * np.exp(
                self.short_rate * np.arange(len(self.data)) * self.dt)
```

- ❶ 随机选择参数值
- ❷ 模拟风险资产路径
- ❸ 计算无风险资产值

与对冲环境相比，以下方法仅需进行微小调整：

```
In [10]: class Investing(Investing):
         def _get_state(self):
             Xt = self.data['Xt'].iloc[self.bar]
             Yt = self.data['Yt'].iloc[self.bar]
             return np.array([Xt, Yt, self.xt, self.yt]), {}

         def seed(self, seed=None):
             if seed is not None:
                 random.seed(seed)

         def reset(self):
             self.bar = 0
```

self.xt = 0
self.yt = 0
self.treward = 0
self.portfolio_value = self.initial_balance
self.portfolio_value_new = self.initial_balance
self.episode += 1
self._generate_data()
self.state, _ = self._get_state()
return self.state, _

通过最后两个方法，投资环境的Python类就完成了。`.add_results()` 方法允许收集所有回合和步骤的相关数据点。这简化了学习和测试阶段之后对结果的进一步分析：

```python
In [11]: class Investing(Investing):
    def add_results(self, pl):
        df = pd.DataFrame({'e': self.episode, 'xt': self.xt,
                           'yt': self.yt, 'pv': self.portfolio_value,
                           'pv_new': self.portfolio_value_new, 'p&l[$]': pl,
                           'p&l[%]': pl / self.portfolio_value_new,
                           'Xt': self.state[0], 'Yt': self.state[1],
                           'Xt_new': self.new_state[0],
                           'Yt_new': self.new_state[1],
                           'r': self.short_rate, 'mu': self.index_drift,
                           'sigma': self.volatility}, index=[0])
        self.portfolios = pd.concat((self.portfolios, df),
                                   ignore_index=True)

    def step(self, action):
        self.bar += 1
        self.new_state, _ = self._get_state()
        if self.bar == 1: ①
            self.xt = action ②
            self.yt = (1 - action) ③
            pl = 0.
            reward = 0.
            self.add_results(pl)
        else:
            self.portfolio_value_new = (
                self.xt * self.portfolio_value *
                self.new_state[0] / self.state[0] +
                self.yt * self.portfolio_value *
                self.new_state[1] / self.state[1]) ④
            pl = self.portfolio_value_new - self.portfolio_value ⑤
            self.xt = action ⑥
            self.yt = (1 - action) ⑦
            self.add_results(pl) ⑧
            reward = pl ⑨
            self.portfolio_value = self.portfolio_value_new ⑩
        if self.bar == len(self.data) - 1:
            done = True
        else:
            done = False
            self.state = self.new_state
        return self.state, reward, done, False, {}
```

1.  初始动作被单独处理。
2.  设置风险资产的头寸。
3.  设置无风险资产的头寸。
4.  根据先前的资产配置计算新的投资组合价值。
5.  以绝对值计算盈亏。
6.  更新风险资产的头寸。
7.  更新无风险资产的头寸。
8.  将结果添加到DataFrame中。
9.  将奖励设置为盈亏。
10. 更新投资组合价值。

接下来，考虑以下环境的参数化，包括为随机数生成器设置的固定种子值。图8-2显示了两种资产价值的演变过程。这里，两种资产的初始值都设置为1：

```python
In [12]: S0 = 1.

In [13]: investing = Investing(S0=S0, T=1.0, r_=[0.05], mu_=[0.3],
                            sigma_=[0.35], steps=252, amount=1)

In [14]: investing.seed(750)

In [15]: investing._generate_data()

In [16]: investing.data.plot(style=['g--', 'b:'], lw=1.0)
         plt.xlabel('time step')
         plt.ylabel('price');
```

![](img/01065ef05b3a9e58bade4428417683bf_150_0.png)

图8-2. 无风险资产和风险资产的价值路径

以下Python代码让一个随机智能体与环境交互。图8-3显示了投资组合价值相对于无风险资产和风险资产价值路径的表现。考虑到智能体的随机配置以及风险资产的整体负表现，在图中所示的情况下，随机策略的表现优于无风险资产和风险资产：

```python
In [17]: investing.reset()
Out[17]: (array([1., 1., 0., 0.]), {})

In [18]: for _ in range(investing.steps - 1):
            investing.step(investing.action_space.sample())

In [19]: investing.portfolios.head().round(3)
Out[19]:    e    xt    yt    pv  pv_new  p&l[$]  p&l[%]    Xt    Yt  Xt_new
0  1  0.587  0.413  1.000   1.000   0.000   0.000  1.000  1.000   0.979
1  1  0.001  0.999  1.000   1.009   0.009   0.008  0.979  1.000   0.994
2  1  0.838  0.162  1.009   1.009   0.000   0.000  0.994  1.000   0.973
3  1  0.981  0.019  1.009   0.998  -0.011  -0.011  0.973  1.001   0.961
4  1  0.167  0.833  0.998   0.978  -0.020  -0.020  0.961  1.001   0.941

      Yt_new     r    mu  sigma
0   1.000  0.050  0.300  0.350
1   1.000  0.050  0.300  0.350
2   1.001  0.050  0.300  0.350
3   1.001  0.050  0.300  0.350
4   1.001  0.050  0.300  0.350
```

```python
In [20]: investing.portfolios[['Xt', 'Yt', 'pv']].plot(
        title='PORTFOLIO VALUE | RANDOM AGENT',
        style=['g--', 'b:', 'r-'], lw=1)
plt.xlabel('time step')
plt.ylabel('value');
```

![](img/01065ef05b3a9e58bade4428417683bf_151_0.png)

图8-3. 随机智能体的投资组合价值

与上一章类似，`InvestingAgent` 类继承自第100页“DQLAgent类”中介绍的 `DQLAgent` 类。神经网络以代表环境状态和资产配置的四个值作为输入——风险资产的价值、无风险资产的价值、风险资产的头寸以及无风险资产的头寸。它输出一个浮点值。该输出代表在给定环境状态和资产配置下的预期奖励：

```python
In [21]: from dqlagent import *

In [22]: opt = keras.optimizers.legacy.Adam

In [23]: class InvestingAgent(DQLAgent):
        def _create_model(self, hu, lr):
            self.model = Sequential()
            self.model.add(Dense(hu, input_dim=self.n_features,
                                activation='relu'))
            self.model.add(Dense(hu, activation='relu'))
            self.model.add(Dense(1, activation='linear'))
            self.model.compile(loss='mse',
                              optimizer=opt(learning_rate=lr))
```

### ❶ 线性浮点值输出

与动态对冲的情况类似，最优动作是通过数值优化得出的。`.opt_action()` 方法给出能产生最大预期奖励的风险资产配置。根据定义，无风险资产的配置随之确定：

```python
In [24]: from scipy.optimize import minimize

In [25]: class InvestingAgent(InvestingAgent):
            def opt_action(self, state):
                bnds = [(0, 1)] ❶
                def f(state, x): ❷
                    s = state.copy()
                    s[0, self.xp] = x ❸
                    s[0, self.yp] = 1 - x ❹
                    return self.model.predict(s)[0, 0] ❺
                action = minimize(lambda x: -f(state, x), 0.5,
                                 bounds=bnds, method='Nelder-Mead',
                                 )['x'][0] ❻
                return action

            def act(self, state):
                if random.random() <= self.epsilon:
                    return self.env.action_space.sample()
                action = self.opt_action(state) ❼
                return action
```

- ❶ 风险资产配置的边界
- ❷ 要最大化的函数 f()
- ❸ 将风险资产配置设置为输入值 x
- ❹ 将无风险资产配置设置为 1 - x
- ❺ 从神经网络预测预期奖励
- ❻ 通过最小化 -f() 来最大化预期奖励
- ❼ 调用 `.opt_action()` 方法。

类似地，`.replay()` 方法基于风险资产的配置来预测未来的预期奖励：

```python
In [26]: class InvestingAgent(InvestingAgent):
            def replay(self):
                batch = random.sample(self.memory, self.batch_size)
                for state, action, next_state, reward, done in batch:
                    ns = next_state.copy()
                    target = reward
                    if not done:
                        action = self.opt_action(ns) ①
                        ns[0, self.xp] = action ②
                        ns[0, self.yp] = 1 - action ③
                        target += (self.gamma *
                            self.model.predict(ns)[0, 0]) ④
                    self.model.fit(state, np.array([target]),
                                   epochs=1, verbose=False)
                if self.epsilon > self.epsilon_min:
                    self.epsilon *= self.epsilon_decay
```

- ① 生成作为风险资产配置的最优动作。
- ② 更新风险资产的配置。
- ③ 更新无风险资产的配置。
- ④ 计算并添加折现后的延迟奖励。

最后，以下Python代码调整了 `.testing()` 方法以反映新的设置。主要变化是调用 `.opt_action()` 方法来获取风险资产的最优资产配置：

```python
In [27]: class InvestingAgent(InvestingAgent):
            def test(self, episodes, verbose=True):
                for e in range(1, episodes + 1):
                    state, _ = self.env.reset()
                    state = self._reshape(state)
                    treward = 0
                    for _ in range(1, len(self.env.data) + 1):
                        action = self.opt_action(state)
                        state, reward, done, trunc, _ = self.env.step(action)
                        state = self._reshape(state)
                        treward += reward
                        if done:
                            templ = f'episode={e} | '
                            templ += f'total reward={treward:4.2f}'
                            if verbose:
                                print(templ, end='\r')
                            break
```

现在考虑一个投资环境，其中短期利率、预期收益（漂移）和风险资产的波动率均被初始化为多个值。投资智能体在大量随机选择的参数组合模拟中进行训练：

```python
In [28]: def set_seeds(seed=500):
            random.seed(seed)
            np.random.seed(seed)
            tf.random.set_seed(seed)

In [29]: set_seeds()

In [30]: investing = Investing(S0=S0, T=1.0, r_=[0, 0.025, 0.05],
            mu_=[0.05, 0.1, 0.15],
            sigma_=[0.1, 0.2, 0.3], steps=252, amount=1)

In [31]: agent = InvestingAgent('2FS', feature=None, n_features=4,
            env=investing, hu=128, lr=0.00025)

In [32]: agent.xp = 2 ①
            agent.yp = 3 ②

In [33]: episodes = 64

In [34]: %time agent.learn(episodes)
            episode= 64 | treward= 0.272 | max= 0.326
            CPU times: user 29.9 s, sys: 4.6 s, total: 34.5 s
            Wall time: 29.5 s

In [35]: agent.epsilon
Out[35]: 0.8519730927255319
```

- ① 设置风险资产的索引位置
- ② 设置无风险资产的索引位置

然后，对智能体进行多次测试运行。对于单次测试运行，图8-4展示了在智能体所选资产配置下，投资组合价值的演变过程：

```python
In [36]: agent.env.portfolios = pd.DataFrame()

In [37]: %time agent.test(10)
            CPU times: user 20.3 s, sys: 3.13 s, total: 23.4 s
            Wall time: 19.9 s

In [38]: n = max(agent.env.portfolios['e']) ①

In [39]: res = agent.env.portfolios[agent.env.portfolios['e'] == n]
            res.head()

Out[39]:     e    xt    yt    pv  pv_new  p&l[$]  p&l[%]    Xt    Yt  Xt_new
```

| e | xt | yt | pv | pv_new | p&l[$] | p&l[%] | Xt | Yt | Xt_new |
|---|---|---|---|---|---|---|---|---|---|
| 2268 | 74 | 0.564 | 0.436 | 1.000 | 1.000 | 0.000 | 0.000 | 1.000 | 1.000 | 1.002 |
| 2269 | 74 | 0.565 | 0.435 | 1.000 | 0.999 | -0.001 | -0.001 | 1.002 | 1.000 | 1.001 |
| 2270 | 74 | 0.564 | 0.436 | 0.999 | 1.007 | 0.008 | 0.007 | 1.001 | 1.000 | 1.014 |
| 2271 | 74 | 0.570 | 0.430 | 1.007 | 1.010 | 0.003 | 0.003 | 1.014 | 1.001 | 1.019 |
| 2272 | 74 | 0.572 | 0.428 | 1.010 | 1.016 | 0.006 | 0.006 | 1.019 | 1.001 | 1.029 |

| Yt_new | r | mu | sigma |
|---|---|---|---|
| 1.000 | 0.050 | 0.150 | 0.100 |
| 1.000 | 0.050 | 0.150 | 0.100 |
| 1.001 | 0.050 | 0.150 | 0.100 |
| 1.001 | 0.050 | 0.150 | 0.100 |
| 1.001 | 0.050 | 0.150 | 0.100 |

```python
In [40]: p = res.iloc[0][['r', 'mu', 'sigma']]

In [41]: t = f"r={p['r']} | mu={p['mu']} | sigma={p['sigma']}"

In [42]: res[['Xt', 'Yt', 'pv']].plot(
            title='PORTFOLIO VALUE | ' + t,
            style=['g--', 'b:', 'r-'], lw=1)
plt.xlabel('time step')
plt.ylabel('value');
```

选择最终测试运行

![](img/01065ef05b3a9e58bade4428417683bf_155_0.png)

图8-4. *投资智能体*的投资组合价值

在此背景下研究一些统计数据很有趣。在这个特定的测试运行中，智能体几乎精确地动态实现了60/40策略（见图8-5）。虽然智能体策略的回报介于无风险资产和风险资产的回报之间，但智能体60/40策略所产生的夏普比率高于风险资产的夏普比率：¹

```python
In [43]: rets = res[['Xt', 'Yt', 'pv']].pct_change(
            ).mean() / agent.env.dt ❶
rets
Out[43]: Xt    0.110
         Yt    0.050
         pv    0.081
         dtype: float64

In [44]: stds = res[['Xt', 'Yt', 'pv']].pct_change(
            ).std() / math.sqrt(agent.env.dt) ❷
stds
Out[44]: Xt    0.102
         Yt    0.000
         pv    0.060
         dtype: float64

In [45]: rets[['Xt', 'pv']] / stds[['Xt', 'pv']] ❸
Out[45]: Xt    1.079
         pv    1.365
         dtype: float64

In [46]: res['xt'].mean() ❹
Out[46]: 0.5845191592261907

In [47]: res['xt'].std() ❺
Out[47]: 0.010688881672664631

In [48]: res['xt'].plot(title='RISKY ALLOCATION | ' + t,
            lw=1.0, c='b')
         plt.ylim(res['xt'].min() - 0.1, res['xt'].max() + 0.1)
         plt.xlabel('time step');
```

- ❶ 计算年化平均回报
- ❷ 计算年化波动率
- ❸ 推导夏普比率
- ❹ 平均风险资产配置
- ❺ 该配置的标准差

> ¹ 鉴于无风险资产的风险为零，其夏普比率未定义（无穷大）。因此，夏普比率不能用作奖励。智能体将学会主要（或完全）投资于无风险资产，以确保获得大额（无限）奖励。

![](img/01065ef05b3a9e58bade4428417683bf_157_0.png)

图8-5. 风险资产的动态配置（百分比）

以下展示了与风险资产配置（xt）相关的若干统计数据。基本上，无论漂移和风险参数如何，风险资产配置平均在55%左右，最大值约为66%：

```python
In [49]: agent.env.portfolios.groupby('mu')['xt'].describe()
Out[49]: 
          count      mean       std       min       25%       50%       75%       max
mu                                                                                   
0.050   504.000  0.561  0.040  0.392  0.558  0.565  0.577  0.633
0.100  1008.000  0.547  0.088  0.394  0.419  0.583  0.615  0.661
0.150  1008.000  0.561  0.054  0.390  0.555  0.572  0.588  0.635
```

```python
In [50]: agent.env.portfolios.groupby('sigma')['xt'].describe()
Out[50]: 
          count      mean       std       min       25%       50%       75%       max
sigma                                                                                 
0.100  1260.000  0.593  0.026  0.550  0.574  0.588  0.614  0.659
0.200   756.000  0.540  0.060  0.390  0.547  0.559  0.570  0.633
0.300   504.000  0.484  0.083  0.394  0.406  0.419  0.557  0.661
```

类似地，以下数据提供了投资组合价值随时间变化的相同统计数据。除了风险因子最高的情况外，投资组合平均价值均高于1。总体而言，可以说对于不同的参数值，它们的平均变化并不大：

```python
In [51]: agent.env.portfolios.groupby('mu')['pv_new'].describe()
Out[51]: 
          count      mean       std       min       25%       50%       75%       max
mu                                                                                   
0.050    504.000  1.016  0.033  0.948  0.994  1.010  1.036  1.114
0.100   1008.000  1.013  0.087  0.846  0.929  1.025  1.078  1.196
0.150   1008.000  1.022  0.037  0.926  0.997  1.018  1.055  1.099
```

```python
In [52]: agent.env.portfolios.groupby('sigma')['pv_new'].describe()
Out[52]: 
          count      mean       std       min       25%       50%       75%       max
sigma                                                                                 
0.100   1260.000  1.054  0.044  0.986  1.019  1.046  1.076  1.196
0.200    756.000  1.003  0.034  0.926  0.980  0.999  1.021  1.114
0.300    504.000  0.947  0.061  0.846  0.904  0.929  0.980  1.138
```

作为本节的结束，对测试运行的另一项分析进一步揭示了智能体的行为方式。当资产价格上涨时，智能体会增加对风险资产的敞口。当价格下跌时，它则采取相反的操作。然而，风险资产配置始终保持在55%到约60%之间。这种策略可以称为*正反馈策略*（见图8-6）。智能体实现了远高于无风险回报且低于风险资产回报的业绩：

```python
In [53]: n = max(agent.env.portfolios['e'])

In [54]: res = agent.env.portfolios[agent.env.portfolios['e'] == n]

In [55]: p = res.iloc[0][['r', 'mu', 'sigma']]

In [56]: t = f"r={p['r']} | mu={p['mu']} | sigma={p['sigma']}"

In [57]: ax = res[['Xt', 'Yt', 'pv', 'xt']].plot(
             title='PORTFOLIO VALUE | ' + t,
             style=['g--', 'b:', 'r-', 'm-.'], lw=1,
             secondary_y='xt'
         )
```

选择测试运行

![](img/01065ef05b3a9e58bade4428417683bf_159_0.png)

图8-6. 投资组合价值与风险资产的动态配置

## 两种资产的情况

上一节的分析可以很容易地调整以包含*两种风险资产*。本节基于多种不同金融工具的真实历史数据。分析侧重于标普500股票指数和VIX波动率指数的数据。已知这两个指数的时间序列具有高度负相关性。已知保持这两种资产比例随时间不变的投资策略，相对于涉及这两种资产的其他投资策略，能产生更优的回报。此类策略被称为*恒定比例投资策略*。这类策略使用动态投资组合再平衡，以保持投资于每种证券的比例大致处于相同水平，例如60%投资于标普500，40%投资于VIX。²

² 更多详情和基于Python代码的示例计算，请参见Hilpisch (2017, 第4章)。该书中的示例使用EURO STOXX股票指数代替标普500，使用VSTOXX波动率指数代替VIX。

## 策略实施

本节做出一个简化假设，即标普500指数和VIX指数都是可交易资产。在实践中，情况并非如此；需要依赖此类指数的其他金融工具。例如，可以使用基于标普500指数的交易所交易基金作为股票指数的代理。也可以使用该指数的期货或期权。同样，可以使用基于VIX的期货和期权作为波动率指数的代理。在使用期货和期权时，这涉及到许多与实施相关的主题——例如衍生品头寸的展期——这些在本节中被忽略。其他简化假设，例如零交易成本，也被隐含地做出。

尽管与上一节相比，需要对投资环境进行一些调整，但这些调整都很直接，应该容易理解。新的`Investing`类允许选择两种风险资产。为此，从原始数据集中随机选择一个连续的子集。数据集本身与第3章中用于`Finance`环境类的数据集相同：

```python
In [58]: class Investing(Investing):
            def __init__(self, asset_one='.SPX', asset_two='.VIX',
                         steps=252, amount=1):
                self.asset_one = asset_one
                self.asset_two = asset_two
                self.steps = steps
                self.initial_balance = amount
                self.portfolio_value = amount
                self.portfolio_value_new = amount
                self.observation_space = observation_space(5)
                self.osn = self.observation_space.shape[0]
                self.action_space = action_space(1)
                self.retrieved = False
                self._generate_data()
                self.portfolios = pd.DataFrame()
                self.episode = 0

            def _generate_data(self):
                if self.retrieved:
                    pass
                else:
                    url = 'https://certificate.tpq.io/rl4finance.csv' ❶
                    self.raw = pd.read_csv(url, index_col=0,
                                           parse_dates=True).dropna() ❶
                    self.retrieved = True
                self.data = pd.DataFrame()
                self.data['Xt'] = self.raw[self.asset_one]
                self.data['Yt'] = self.raw[self.asset_two]
                s = random.randint(self.steps, len(self.data)) ❷
                self.data = self.data.iloc[s-self.steps:s]
                self.data = self.data / self.data.iloc[0]
```

- ❶ 检索历史日终价格数据
- ❷ 绘制一个随机整数，用于选择数据的子集
- 从原始数据中选择随机子集
- 将数据归一化，以1作为初始值

以下两个方法主要反映了为考虑给定状态的*日期*而需要的更改：

```python
In [59]: class Investing(Investing):
    def _get_state(self):
        Xt = self.data['Xt'].iloc[self.bar]
        Yt = self.data['Yt'].iloc[self.bar]
        self.date = self.data.index[self.bar]
        return np.array([Xt, Yt, Xt - Yt, self.xt, self.yt]), {}

    def add_results(self, pl):
        df = pd.DataFrame({
            'e': self.episode, 'date': self.date,
            'xt': self.xt, 'yt': self.yt,
            'pv': self.portfolio_value,
            'pv_new': self.portfolio_value_new, 'p&l[$]': pl,
            'p&l[%]': pl / self.portfolio_value_new * 100,
            'Xt': self.state[0], 'Yt': self.state[1],
            'Xt_new': self.new_state[0],
            'Yt_new': self.new_state[1],
        }, index=[0])
        self.portfolios = pd.concat((self.portfolios, df),
                                   ignore_index=True)
```

- 将状态的日期存储在实例属性中
- 将资产价格的差异添加到状态变量集中
- 将状态的日期保存在DataFrame对象中

一个主要变化涉及智能体获得的奖励。新的`Investing`环境不再返回绝对盈亏，而是提供基于*夏普比率*的奖励。夏普比率的计算方式是，将已实现的年化收益率除以固定窗口长度上的年化滚动波动率。如果不做进一步调整，智能体会提出在两种风险资产配置方面波动性很高的投资策略。这通常是不可取的，因为它会导致实践中高昂的交易成本等问题。因此，从已实现的夏普比率中减去一个惩罚项，该惩罚项基于与先前配置的偏差。³ 这激励智能体倾向于较小的配置变化。这也为资产配置过程引入了一种*正则化*形式：

```python
In [60]: class Investing(Investing):
            def step(self, action):
                self.bar += 1
                self.new_state, info = self._get_state()
                if self.bar == 1:
                    self.xt = action
                    self.yt = (1 - action)
                    pl = 0.
                    reward = 0.
                    self.add_results(pl)
                else:
                    self.portfolio_value_new = (
                        self.xt * self.portfolio_value *
                        self.new_state[0] / self.state[0] +
                        self.yt * self.portfolio_value *
                        self.new_state[1] / self.state[1])
                    pl = self.portfolio_value_new - self.portfolio_value
                    pen = (self.xt - action) ** 2 ❶
                    self.xt = action
                    self.yt = (1 - action)
                    self.add_results(pl)
                    ret = self.portfolios['p&l[%]'].iloc[-1] / 100 * 252 ❷
                    vol = self.portfolios['p&l[%]'].rolling(
                        20, min_periods=1).std().iloc[-1] * math.sqrt(252) ❸
                    sharpe = ret / vol ❹
                    reward = sharpe - pen ❺
                    self.portfolio_value = self.portfolio_value_new
                if self.bar == len(self.data) - 1:
                    done = True
                else:
                    done = False
                self.state = self.new_state
                return self.state, reward, done, False, {}
```

- ❶ 惩罚项是先前配置与新配置之间差异的平方
- ❷ 从先前状态到新状态的已实现年化盈亏
- ❸ 截至新状态的固定时间窗口上的滚动年化波动率
- ❹ 从先前状态到新状态实现的夏普比率
- ❺ 奖励是夏普比率与惩罚项之差

> ³ 在更一般的情况下，惩罚也可能来自交易成本、市场冲击或其他市场微观结构因素。

以下Python代码实例化一个环境对象，并绘制标普500和VIX指数的随机选择、归一化子集。图8-7很好地说明了这两个时间序列之间的高度负相关性：

```python
In [61]: days = 2 * 252

In [62]: investing = Investing(steps=days)

In [63]: investing.data.head()
Out[63]:
            Xt    Yt
Date
2018-05-10 1.000 1.000
2018-05-11 1.002 0.956
2018-05-14 1.003 0.977
2018-05-15 0.996 1.106
2018-05-16 1.000 1.014

In [64]: investing.data.corr()
Out[64]:
          Xt    Yt
Xt  1.000 -0.457
Yt -0.457  1.000

In [65]: investing.data.plot(secondary_y='Yt',
                             style=['b', 'g--'], lw=1);
```

计算两个时间序列之间的相关性

图8-7. 标普500和VIX的归一化指数水平

`InvestingAgent`类无需进行任何调整。以下代码基于新的`Investing`环境训练智能体：

```python
In [66]: set_seeds()

In [67]: investing = Investing(steps=days)

In [68]: agent = InvestingAgent('2AC', feature=None, n_features=5,
                             env=investing, hu=48, lr=0.0005)

In [69]: agent.xp = 3  ①
        agent.yp = 4  ②

In [70]: episodes = 250

In [71]: %time agent.learn(episodes)
        episode= 250 | treward=-42.749 | max=-38.6463
        CPU times: user 8min 36s, sys: 1min 46s, total: 10min 22s
        Wall time: 9min 27s

In [72]: agent.epsilon
Out[72]: 0.5348427211156283
```

- ① 设置第一种风险资产的索引位置
- ② 设置第二种风险资产的索引位置

以下Python代码进行几次测试运行。它还提供了第一种风险资产配置的高级统计信息：

```python
In [73]: agent.env.portfolios = pd.DataFrame()

In [74]: %time agent.test(10)
        CPU times: user 42.8 s, sys: 5.84 s, total: 48.7 s
        Wall time: 42 s

In [75]: agent.env.portfolios['xt'].describe()
Out[75]: count    5030.000
        mean       0.433
        std        0.084
        min        0.000
        25%        0.389
        50%        0.428
        75%        0.498
        max        0.676
        Name: xt, dtype: float64
```

对特定测试案例的更深入分析揭示了智能体投资策略的更多细节。在所选的特定案例中，该策略在投资期内平均保持配置相对恒定，如图8-8所示。

然而，根据两种风险资产的相对表现，也存在更大规模的再平衡：

```python
In [76]: n = max(agent.env.portfolios['e']) - 3

In [77]: res = agent.env.portfolios[
               agent.env.portfolios['e'] == n].set_index('date')

In [78]: res['xt'].plot(lw=1, c='b')
         plt.ylim(res['xt'].min() - 0.1, res['xt'].max() + 0.1)
         plt.ylabel('allocation (asset 1)');
```

![](img/01065ef05b3a9e58bade4428417683bf_165_0.png)

图 8-8. 第一种风险资产的配置

在所选的特定案例中，智能体的策略不仅大幅跑赢了两种风险资产，还实现了最高的夏普比率。图 8-9 展示了智能体策略与两种风险资产的业绩对比：

```python
In [79]: res[['Xt', 'Yt', 'pv']].iloc[-1]
Out[79]: Xt    1.065
         Yt    0.983
         pv    2.022
         Name: 2016-11-18 00:00:00, dtype: float64

In [80]: r = np.log(res[['Xt', 'Yt', 'pv']] /
                   res[['Xt', 'Yt', 'pv']].shift(1))

In [81]: rets = np.exp(r.mean() * 252) - 1
         rets
Out[81]: Xt    0.032
         Yt   -0.009
         pv    0.424
         dtype: float64
```

```python
In [82]: stds = r.std() * math.sqrt(252)
        stds
Out[82]: Xt    0.146
         Yt    1.338
         pv    0.670
         dtype: float64
```

```python
In [83]: rets / stds
Out[83]: Xt    0.221
         Yt   -0.006
         pv    0.633
         dtype: float64
```

```python
In [84]: res[['Xt', 'Yt', 'pv']].plot(
            title='PORTFOLIO VALUE',
            style=['g--', 'b:', 'r-'],
            lw=1, grid=True)
        plt.ylabel('value');
```

![](img/01065ef05b3a9e58bade4428417683bf_166_0.png)

图 8-9. 资产价格与投资组合价值随时间的变化

在所有测试运行中，智能体的策略在整个投资期内都跑赢了两种资产：

```python
In [85]: values = agent.env.portfolios.groupby('e')[
            ['Xt', 'Yt', 'pv_new']].last()
        values.tail()
Out[85]:
        Xt    Yt  pv_new
e
256 1.285 1.067  1.998
257 1.065 0.983  1.971
258 1.301 1.138  2.558
259 1.196 1.103  2.175
260 1.389 1.373  2.672

In [86]: values.mean()
Out[86]: Xt        1.233
         Yt        1.077
         pv_new    2.187
         dtype: float64

In [87]: ((values['pv_new'] > values['Xt']) &
         (values['pv_new'] > values['Yt'])).value_counts()
Out[87]: True    10
         Name: count, dtype: int64
```

## 三资产案例

本节讨论一个涉及*三种风险资产*的投资案例。这是一个马克维茨（Markowitz, 1952）在静态设定下（即仅考虑两个时间点）已经分析过的案例。与之前一样，本节的设定是动态的，基于历史数据，在训练和测试期间为每个情节（episode）随机选择一个连续的样本。

本节的代码以 Python 脚本的形式呈现在第 162 页的“三资产代码”中。从某种意义上说，该代码是前两节代码的总结。当然，它也包含了必要的调整，以反映新增的资产。基于此代码，进一步推广到 *n* > 3 种资产并不太困难。

给定第 162 页“三资产代码”中的 Python 代码，该设定是高效的。只需执行该脚本：

```python
In [1]: %run assetallocation.py
```

对于 Investing 环境的实例化，需要三个股票代码。图 8-10 显示了这些股票代码时间序列数据的一个随机子集：

```python
In [2]: days = 2 * 252

In [3]: random.seed(100)

In [4]: # 1 = X, 2 = Y, 3 = Z
        investing = Investing('.SPX', '.VIX', 'XAU=', steps=days)

In [5]: investing.data.plot(lw=1, style=['g--', 'b:', 'm-.'])
        plt.ylabel('price');
```

![](img/01065ef05b3a9e58bade4428417683bf_168_0.png)

图 8-10. 三种风险资产的随机连续价格样本

以下 Python 代码实现了 InvestingAgent 的训练阶段：

```python
In [6]: random.seed(100)
        np.random.seed(100)
        tf.random.set_seed(100)

In [7]: agent = InvestingAgent('3AC', feature=None, n_features=6,
                               env=investing, hu=128, lr=0.00025)

In [8]: episodes = 64

In [9]: %time agent.learn(episodes)
        episode= 64 | treward= 2.201 | max= 7.745
        CPU times: user 1min 7s, sys: 9.85 s, total: 1min 17s
        Wall time: 1min 19s

In [10]: agent.epsilon
Out[10]: 0.8519730927255319
```

在测试运行中，InvestingAgent 实现的平均最终投资组合价值远高于任何一种风险资产的最终价值。这是通过平均将最大部分配置给第一种资产，而将最小部分配置给第三种资产来实现的：

```python
In [11]: agent.env.portfolios = pd.DataFrame()

In [12]: %time agent.test(10)
         episode=10 | total reward=8.24
         CPU times: user 52.9 s, sys: 7.34 s, total: 1min
         Wall time: 53.1 s
```

```python
In [13]: agent.env.portfolios.groupby('e')[
            ['xt', 'yt', 'zt']].mean().mean()
Out[13]: xt    0.572418
         yt    0.341007
         zt    0.086576
         dtype: float64
```

```python
In [14]: agent.env.portfolios.groupby('e')[
            ['Xt', 'Yt', 'Zt', 'pv']].last().mean()
Out[14]: Xt    1.184271
         Yt    1.303997
         Zt    1.219622
         pv    2.927294
         dtype: float64
```

InvestingAgent 类推导最优动作的方法包含一个惩罚项，用于惩罚偏离先前投资组合头寸的行为。这避免了相对较大的动态头寸调整，如图 8-11 所示的特定测试运行。然而，虽然智能体从一个几乎等权重的投资组合开始，但它会根据资产价格的演变迅速调整配置：

```python
In [15]: def get_r(n):
            r = agent.env.portfolios[
                agent.env.portfolios['e'] == n
            ].set_index('date')
            return r
```

```python
In [16]: n = min(agent.env.portfolios['e']) + 1
         n
Out[16]: 66
```

```python
In [17]: r = get_r(n)
```

```python
In [18]: r[['xt', 'yt', 'zt']].mean()
Out[18]: xt    0.518429
         yt    0.375992
         zt    0.105579
         dtype: float64
```

```python
In [19]: r[['xt', 'yt', 'zt']].std()
Out[19]: xt    0.089908
         yt    0.127021
         zt    0.147788
         dtype: float64
```

```python
In [20]: r[['xt', 'yt', 'zt']].plot(
            title='ALLOCATIONS [%]',
            style=['g--', 'b:', 'm-.'],
            lw=1, grid=True)
        plt.ylabel('allocation');
```

![](img/01065ef05b3a9e58bade4428417683bf_170_0.png)

图 8-11. 三种风险资产的动态配置

对于该测试运行，图 8-12 显示了智能体投资组合与三种风险资产相比的业绩随时间的变化。在这种情况下，智能体的动态投资策略不仅实现了最高的回报，而且以巨大优势实现了最高的夏普比率：

```python
In [21]: cols = ['Xt', 'Yt', 'Zt', 'pv']

In [22]: sub = r[cols]

In [23]: rets = sub.iloc[-1] / sub.iloc[0] - 1
        rets
Out[23]: Xt    0.504887
         Yt    0.052514
         Zt    0.484728
         pv    2.670451
         dtype: float64

In [24]: stds = sub.pct_change().std() * math.sqrt(252)
         stds
Out[24]: Xt    0.261492
         Yt    1.475499
         Zt    0.167226
         pv    0.529418
         dtype: float64
```

```python
In [25]: rets / stds
Out[25]: Xt    1.930792
        Yt    0.035591
        Zt    2.898632
        pv    5.044123
        dtype: float64
```

```python
In [26]: sub.plot(style=['g--', 'b:', 'm-.', 'r-'], lw=1)
        plt.ylabel('value');
```

![](img/01065ef05b3a9e58bade4428417683bf_171_0.png)

图 8-12. 智能体投资组合的业绩对比

智能体获得的奖励基于其逐步实现的夏普比率。这奖励了更高的回报，并惩罚了更高的风险。因此，观察所有测试运行中实现的夏普比率与三种风险资产的对比也很有趣。数字不言自明：智能体的配置平均实现了比每种单一资产高得多的夏普比率：

```python
In [27]: sharpe = pd.DataFrame()

In [28]: def calculate_sr():
            for n in set(investing.portfolios['e']):
                r = get_r(n)
                sub = r[cols]
                rets = sub.iloc[-1] / sub.iloc[0] - 1
                stds = sub.pct_change().std() * math.sqrt(252)
                sharpe[n] = rets / stds

In [29]: calculate_sr()
```

In [30]: sharpe.round(2)
Out[30]:
        65    66    67    68    69    70    71    72    73    74
Xt  1.69  1.93 -0.01  0.41  0.16  1.34  0.30  1.31  1.52  0.53
Yt  0.29  0.04 -0.13 -0.05 -0.14  0.31  0.76 -0.11  0.21  0.80
Zt  2.78  2.90  0.86 -0.21  0.51  0.71  2.13  1.12  1.19  3.24
pv  6.55  5.04  2.08  1.11  2.32  3.67  7.09  2.80  3.76  7.84

In [31]: sharpe.mean(axis=1)
Out[31]:
Xt    0.917560
Yt    0.197753
Zt    1.523657
pv    4.225037
dtype: float64

观察到的超额表现*平均而言*也转化为每一次测试运行中的超额表现。该智能体在每一次测试运行中都实现了比任何三种风险资产更高的夏普比率：

In [32]: ((sharpe.loc['pv'] > sharpe.loc['Xt']) &
        (sharpe.loc['pv'] > sharpe.loc['Yt']) &
        (sharpe.loc['pv'] > sharpe.loc['Zt'])).value_counts()
Out[32]:
True    10
Name: count, dtype: int64

![](img/01065ef05b3a9e58bade4428417683bf_172_0.png)

## 简化的建模

本章中的方法和实现确实相当简化。例如，环境状态仅包含待投资资产的当前价格、可能的价格差异以及当前的配置。从这个意义上说，假设风险资产价格的演变是一个马尔可夫过程——只有当前价格与未来的演变相关，而与价格历史无关。

再举一个例子，对于现实世界的应用来说，两种或三种资产通常也太少。然而，所呈现的投资案例是投资组合理论文献中的经典且重要的例子。

此外，本章的分析假设交易成本为零。正如本章中的几个图表所示，智能体的动态再配置基本上每个交易日都在发生，这将导致相当高的交易成本。然而，这种假设与第7章中的分析是一致的。

当然，所有这些都可以以相对直接的方式进行调整、丰富和增强。

## 等权重投资组合

众所周知，对于大多数主动和动态的资产配置方法来说，等权重投资组合是一个难以超越的基准。这在上一节的情况下同样成立。以下Python代码将`.opt_action()`方法替换为一个简单的方法，该方法仅返回等权重向量 $(\frac{1}{3}, \frac{1}{3}, \frac{1}{3})$。与单个资产相比，就夏普比率而言，平均结果非常好。在十次测试运行中，等权重投资组合有六次击败了最佳风险资产。最简单的分散化类型似乎确实具有良好的特性，而无需利用任何类型的信息或分析：

In [33]: agent.opt_action = lambda state: np.ones(3) / 3

In [34]: agent.env.portfolios = pd.DataFrame()

In [35]: %time agent.test(10)
episode=10 | total reward=4.75
CPU times: user 1.98 s, sys: 47.7 ms, total: 2.03 s
Wall time: 3.53 s

In [36]: sharpe = pd.DataFrame()

In [37]: calculate_sr()

In [38]: sharpe.round(2)
Out[38]:
        75    76    77    78    79    80    81    82    83    84
Xt  1.35  0.41  2.73  1.10  0.38  3.46  1.35  0.81  0.61  1.84
Yt  0.06  0.20 -0.08  0.62 -0.02 -0.18  0.06 -0.05  0.75 -0.16
Zt  1.23 -0.44  0.37  1.52 -0.16 -0.87  1.23 -0.72  4.86  1.30
pv  1.67  1.52  1.32  2.52  1.25  0.96  1.67  1.27  3.77  1.76

In [39]: sharpe.mean(axis=1)
Out[39]:
Xt    1.402960
Yt    0.121449
Zt    0.830933
pv    1.769955
dtype: float64

In [40]: ((sharpe.loc['pv'] > sharpe.loc['Xt']) &
          (sharpe.loc['pv'] > sharpe.loc['Yt']) &
          (sharpe.loc['pv'] > sharpe.loc['Zt'])).value_counts()
Out[40]:
True     6
False    4
Name: count, dtype: int64

## 结论

动态资产配置是另一个可以用强化学习（RL）和深度Q学习（DQL）方法解决的金融问题。本章涵盖了三个不同的、典型的用例：

- 一种风险资产和一种无风险资产
- 两种风险资产
- 三种风险资产

一种流行的投资策略是60/40投资组合，即将60%投资于风险资产（如股票指数），40%投资于风险较低的资产（如政府或公司债券）。第130页“两基金分离”中的示例几乎完全恢复了这种策略，因为InvestingAgent的风险配置通常徘徊在60%左右。

第146页“两资产案例”用另一种风险资产取代了无风险资产。所选择的资产，即标普500股票指数和VIX，已知具有高度负相关性。这通常意味着分散化会带来丰厚的回报。与单个资产相比，该智能体的动态资产配置策略的结果通常是更高的绝对回报和更高的夏普比率。

第154页“三资产案例”中提出的三资产案例是两资产案例的推广。这种投资案例的静态形式在Markowitz（1952）关于现代投资组合理论的开创性论文中进行了分析。在实施的10次测试运行中，该智能体的动态策略在夏普比率方面有10次优于三种单个资产中的任何一种。

## 参考文献

- Black, Fischer, and Myron Scholes. “The Pricing of Options and Corporate Liabilities.” *Journal of Political Economy* 81, no. 3 (May–June, 1973): 637–654.
- Chisholm, Denise. “Three Key Catalysts for the 60/40 Strategy”. *Commentary*, Fidelity Investments, 2023.
- Copeland, Thomas E., J. Fred Weston, and Kuldeep Shastri. *Financial Theory and Corporate Policy*. 4th ed. Reading MA: Pearson Addison Wesley, 2005.
- *Economist*. “The $100trn Battle for the World’s Wealthiest People.” September 5, 2023.
- Markowitz, Harry. “Portfolio Selection.” *Journal of Finance* 7, no. 1 (March 1952): 77–91.
- Merton, Robert C. “Lifetime Portfolio Selection Under Uncertainty: The Continuous-Time Case.” *The Review of Economics and Statistics* 51, no. 3 (August 1969): 247–257.
- Merton, Robert C. “Theory of Rational Option Pricing.” *Bell Journal of Economics and Management Science* 4, no. 1 (Spring 1973): 141–183.
- Poundstone, William. *Fortune’s Formula: The Untold Story of the Scientific Betting System That Beat the Casinos and Wall Street*. New York: Hill and Wang, 2006.

## 三资产代码

以下Python代码提供了三资产投资案例的两个主要类：Investing和Investing Agent：

```python
#
# Investing Environment and Agent
# Three Asset Case
#
# (c) Dr. Yves J. Hilpisch
# Reinforcement Learning for Finance
#

import os
import math
import random
import numpy as np
import pandas as pd
from scipy import stats
from pylab import plt, mpl
from scipy.optimize import minimize

from dqlagent import *

plt.style.use('seaborn-v0_8')
mpl.rcParams['figure.dpi'] = 300
mpl.rcParams['savefig.dpi'] = 300
mpl.rcParams['font.family'] = 'serif'
np.set_printoptions(suppress=True)

opt = keras.optimizers.legacy.Adam

os.environ['PYTHONHASHSEED'] = '0'
os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'

class observation_space:
    def __init__(self, n):
        self.shape = (n,)

class action_space:
    def __init__(self, n):
        self.n = n
    def seed(self, seed):
        random.seed(seed)
    def sample(self):
        rn = np.random.random(3)
        return rn / rn.sum()

class Investing:
    def __init__(self, asset_one, asset_two, asset_three,
                 steps=252, amount=1):
        self.asset_one = asset_one
        self.asset_two = asset_two
        self.asset_three = asset_three
        self.steps = steps
        self.initial_balance = amount
        self.portfolio_value = amount
        self.portfolio_value_new = amount
        self.observation_space = observation_space(4)
        self.osn = self.observation_space.shape[0]
        self.action_space = action_space(3)
        self.retrieved = 0
        self._generate_data()
        self.portfolios = pd.DataFrame()
        self.episode = 0

    def _generate_data(self):
        if self.retrieved:
            pass
        else:
            url = 'https://certificate.tpq.io/rl4finance.csv'
            self.raw = pd.read_csv(url, index_col=0, parse_dates=True).dropna()
            self.retrieved
        self.data = pd.DataFrame()
        self.data['X'] = self.raw[self.asset_one]
        self.data['Y'] = self.raw[self.asset_two]
        self.data['Z'] = self.raw[self.asset_three]
        s = random.randint(self.steps, len(self.data))
        self.data = self.data.iloc[s-self.steps:s]
        self.data = self.data / self.data.iloc[0]

    def _get_state(self):
        Xt = self.data['X'].iloc[self.bar]
        Yt = self.data['Y'].iloc[self.bar]
        Zt = self.data['Z'].iloc[self.bar]
        date = self.data.index[self.bar]
        return np.array(
            [Xt, Yt, Zt, self.xt, self.yt, self.zt]
            ), {'date': date}
```

def seed(self, seed=None):
    if seed is not None:
        random.seed(seed)

def reset(self):
    self.xt = 0
    self.yt = 0
    self.zt = 0
    self.bar = 0
    self.treward = 0
    self.portfolio_value = self.initial_balance
    self.portfolio_value_new = self.initial_balance
    self.episode += 1
    self._generate_data()
    self.state, info = self._get_state()
    return self.state, info

def add_results(self, pl):
    df = pd.DataFrame({
        'e': self.episode, 'date': self.date,
        'xt': self.xt, 'yt': self.yt, 'zt': self.zt,
        'pv': self.portfolio_value,
        'pv_new': self.portfolio_value_new, 'p&l[$]': pl,
        'p&l[%]': pl / self.portfolio_value_new * 100,
        'Xt': self.state[0], 'Yt': self.state[1],
        'Zt': self.state[2], 'Xt_new': self.new_state[0],
        'Yt_new': self.new_state[1],
        'Zt_new': self.new_state[2],
    }, index=[0])
    self.portfolios = pd.concat((self.portfolios, df), ignore_index=True)

def step(self, action):
    self.bar += 1
    self.new_state, info = self._get_state()
    self.date = info['date']
    if self.bar == 1:
        self.xt = action[0]
        self.yt = action[1]
        self.zt = action[2]
        pl = 0.
        reward = 0.
        self.add_results(pl)
    else:
        self.portfolio_value_new = (
            self.xt * self.portfolio_value *
                self.new_state[0] / self.state[0] +
            self.yt * self.portfolio_value *
                self.new_state[1] / self.state[1] +
            self.zt * self.portfolio_value *
                self.new_state[2] / self.state[2]
        )
        pl = self.portfolio_value_new - self.portfolio_value
        self.xt = action[0]
        self.yt = action[1]
        self.zt = action[2]
        self.add_results(pl)
        ret = self.portfolios['p&l[%]'].iloc[-1] / 100 * 252
        vol = self.portfolios['p&l[%]'].rolling(
            20, min_periods=1).std().iloc[-1] * math.sqrt(252)
        sharpe = ret / vol
        reward = sharpe
        self.portfolio_value = self.portfolio_value_new
        if self.bar == len(self.data) - 1:
            done = True
        else:
            done = False
        self.state = self.new_state
        return self.state, reward, done, False, {}

class InvestingAgent(DQLAgent):
    def _create_model(self, hu, lr):
        self.model = Sequential()
        self.model.add(Dense(hu, input_dim=self.n_features,
                            activation='relu'))
        self.model.add(Dense(hu, activation='relu'))
        self.model.add(Dense(1, activation='linear'))
        self.model.compile(loss='mse',
                          optimizer=opt(learning_rate=lr))

    def opt_action(self, state):
        bnds = 3 * [(0, 1)]
        cons = [{'type': 'eq', 'fun': lambda x: x.sum() - 1}]
        def f(state, x):
            s = state.copy()
            s[0, 3] = x[0]
            s[0, 4] = x[1]
            s[0, 5] = x[2]
            pen = np.mean((state[0, 3:] - x) ** 2)
            return self.model.predict(s)[0, 0] - pen
        try:
            state = self._reshape(state)
            self.action = minimize(lambda x: -f(state, x),
                                  3 * [1 / 3],
                                  bounds=bnds,
                                  constraints=cons,
                                  options={
                                      'eps': 1e-4,
                                  },
                                  method='SLSQP'
                                  )['x']
        except:
            print(state)
        return self.action

    def act(self, state):
        if random.random() <= self.epsilon:
            return self.env.action_space.sample()
        action = self.opt_action(state)
        return action

    def replay(self):
        batch = random.sample(self.memory, self.batch_size)
        for state, action, next_state, reward, done in batch:
            target = reward
            if not done:
                ns = next_state.copy()
                action = self.opt_action(ns)
                ns[0, 3:] = action
                target += self.gamma * self.model.predict(ns)[0, 0]
            self.model.fit(state, np.array([target]), epochs=1,
                           verbose=False)
        if self.epsilon > self.epsilon_min:
            self.epsilon *= self.epsilon_decay

    def test(self, episodes, verbose=True):
        for e in range(1, episodes + 1):
            state, _ = self.env.reset()
            state = self._reshape(state)
            treward = 0
            for _ in range(1, len(self.env.data) + 1):
                action = self.opt_action(state)
                state, reward, done, trunc, _ = self.env.step(action)
                state = self._reshape(state)
                treward += reward
                if done:
                    templ = f'episode={e} | '
                    templ += f'total reward={treward:4.2f}'
                    if verbose:
                        print(templ, end='\r')
                    break
            print()

# 第9章
## 最优执行

> 自2007-2008年金融危机以来，量化金融发生了很大变化。除了衍生品定价、投资组合管理和风险管理等经典主题外，还涌现出大量新的子领域，新一代研究人员对系统性风险、市场影响建模、交易对手风险、高频交易、最优执行等充满热情。
—Guéant (2016)

传统金融理论通常假设，由于单个市场参与者的行为相对于所有市场参与者的总体而言非常小，因此其行为不会对市场或价格产生任何影响。到目前为止，第三部分的所有应用都属于这一类别：无论代理采取何种行动，交易资产的价格都不受影响。

然而，在现实中，交易相对少量的股票可能会对该股票的价格产生影响。当大型买方机构（如对冲基金）或大型中介机构（如投资银行）交易大量股票时，这种情况更为明显。在这种情况下，交易者面临的权衡是：快速执行可能对价格产生较大影响，而较慢执行对价格影响较小，但由于市场价格的自然波动，会导致价格风险。

根据假设，这种权衡在第6-8章中并不存在。第7章讨论的Black-Scholes-Merton (1973)等模型中的典型假设是*完全流动的市场*或*无限小的代理*。¹ 如果在该模型中，市场流动性不完善，且动态对冲代理拥有不可忽略的市场份额，那么欧式看跌期权和看涨期权的价格就不是Black-Scholes-Merton推导出的价格，而是由于动态对冲对标的资产市场价格的影响而更高。

本章讨论的是在多个交易日内进行大型*大宗交易*的最优执行。此类任务非常适合动态规划的一般框架。本章基于Almgren和Chriss (1999)的模型——简称AC99。AC99模型是首批考虑与清算股票或多只股票大额头寸相关的不同类型成本的模型之一。本章结构如下：第168页的“模型”描述了模型本身，并提供了在单一交易资产遵循随机游走情况下的闭式解。第170页的“模型实现”在Python中实现了该模型，并说明了主要模型参数不同组合的影响。第176页的“执行环境”基于AC99模型开发了一个用于连续执行大宗交易的环境。第181页的“执行代理”讨论了在AC99模型中学习最优执行大宗交易的执行代理。

## 模型

传统金融理论假设，在时间$t$持有股票头寸的价值由股数$X$乘以该时间的股价$S_t$给出。然而，在实践中，由于市场流动性不足，清算股票大额头寸可能是不可能的，或者可能显著压低价格以吸引更多买家。² 因此，股票大额头寸的*清算价值*通常远低于$X \cdot S_t$。

更现实的是，AC99模型假设大宗股票的清算在多个交易日$t = 0,1,2,...,T$内执行，每天仅清算部分数量$x_0,x_1,...,x_T$，且$\sum_i x_i = X$。在其基本形式中，AC99模型假设单只股票遵循随机游走，$dS_t = \sigma dZ_t$，其中$Z_t$是布朗运动，$S_0$是固定的。³

此外，该模型假设与此类清算相关的*执行成本*有三个来源。第一个是*永久影响*，影响因子为$\gamma$。它与交易的股数成线性关系，定义如下：

永久影响 = $\gamma \sum_{t=1}^{T} x_t$

> 2 大型战略投资者清算头寸可能产生的*负面信号*也可能对价格产生其他负面影响。

> 3 与AC99的原始假设相反，假设该过程是无漂移的。考虑到通常只假设相对较少的交易日，这似乎是合理的。

执行成本的第二个来源是*临时冲击*，其临时冲击因子为 $\eta$。设 $\Delta t$ 为两个交易日之间的时间间隔，则临时冲击由以下公式给出：

$$\text{临时冲击} = \eta \sum_{t=1}^{T} \left( \frac{x_t}{\Delta t} \right)^2 \Delta t$$

执行成本的第三个来源是*执行风险*，其中 $\lambda$ 是执行代理的风险厌恶因子，$\sigma$ 是股票的波动率因子：

$$\text{执行风险} = \lambda \sigma^2 \sum_{t=1}^{T} \left( \frac{X - \sum_{i=1}^{t-1} x_i}{\Delta t} \right)^2 \Delta t$$

总执行成本如下所示：

$$\begin{aligned} \text{TEC} &= \text{永久冲击} + \text{临时冲击} + \text{执行风险} \\ &= \gamma \sum_{t=1}^{T} x_t + \eta \sum_{t=1}^{T} \left( \frac{x_t}{\Delta t} \right)^2 \Delta t + \lambda \sigma^2 \sum_{t=1}^{T} \left( \frac{X - \sum_{i=1}^{t-1} x_i}{\Delta t} \right)^2 \Delta t \end{aligned}$$

因此，AC99模型中的动态优化问题变为：

$$\min_{x_t, t \in \{0, 1, ..., T\}} \text{TEC}$$

约束条件为

$$\sum_{t=0}^{T} x_t = X$$

可以证明，使用变分法或动态规划，在AC99模型的基本形式中，最优交易轨迹满足以下微分方程：

$$\frac{d^2 x}{dt^2} - \frac{\lambda \sigma^2}{\eta} x = 0$$

可以进一步证明，该微分方程的通解由以下公式给出：

$$x_t = A \cosh (\kappa(T - t)) + B \sinh (\kappa(T - t))$$

其中，$\kappa = \sqrt{\frac{\lambda \sigma^2}{\eta}}$，$A,B$ 是由边界条件确定的常数。

应用边界条件 $x_0 = X$ 和 $x_T = 0$，可以得到直到时间 $t$ 需要清算的最优数量 $x_t^*$ 的具体解：

$$x_t^* = \frac{X \sinh(\kappa(T - t))}{\sinh(\kappa T)}$$

有关AC99模型及其增强版本的更多细节，请参阅 Almgren and Chriss (1999), Almgren and Chriss (2000), and Guéant (2016)。

从实际角度来看，主要模型参数的估计显然至关重要。可以使用以下经验方法进行估计：

- $\gamma$：永久市场冲击参数可以通过对导致价格变化的交易量进行股票价格变化的回归来估计。也可以使用更具体的市场微观结构模型，例如 Kyle (1985) 及其后续模型。
- $\eta$：临时市场冲击参数可以通过分析日内或高频数据来估计，以衡量单笔交易对市场价格的影响。此外，可以分析订单簿动态，以更深入地了解不同订单簿深度在此背景下的作用。
- $\lambda$：可以使用基于效用的分析来估计风险厌恶因子。也可以对AC99模型进行回测和校准，以找到一个 $\lambda$ 值，使模型的预测与实际交易数据最吻合。

在下一节中，我们假设模型的两种不同参数组合。唯一变化的参数是风险厌恶因子 $\lambda$，因为它显著影响最优清算策略。

## 模型实现

根据第168页“模型”部分的背景知识，以下实现及其变量定义和命名约定应该很容易理解。首先，我们实现导入：

```python
import math
import random
import numpy as np
import pandas as pd
from pylab import plt, mpl

from pprint import pprint
```

```python
plt.style.use('seaborn-v0_8')
mpl.rcParams['figure.dpi'] = 300
mpl.rcParams['savefig.dpi'] = 300
mpl.rcParams['font.family'] = 'serif'
np.set_printoptions(suppress=True)
```

其次，我们实现初始化：

```python
class AlmgrenChriss:
    def __init__(self, T, N, S0, sigma, X, gamma, eta, lamb):
        self.T = T
        self.N = N
        self.dt = T / N
        self.S0 = S0
        self.sigma = sigma
        self.X = X
        self.gamma = gamma
        self.eta = eta
        self.lamb = lamb
```

第三，我们实现最优执行策略和交易轨迹。如图9-1所示，较高的风险厌恶会导致初始执行速度更快，而不是较低的风险厌恶。当 $\lambda$ 较高时，代理首先从总头寸中清算较大量的股票，然后随时间减少数量。在 $\lambda$ 较低的情况下，代理几乎每天交易相等的数量。然而，最终两种策略都完全清算了原始头寸：

```python
class AlmgrenChriss(AlmgrenChriss):
    def optimal_execution(self):
        kappa = np.sqrt(self.lamb * self.sigma ** 2 / self.eta)
        t = np.linspace(0, self.T, self.N + 1)
        xt_sum = (self.X * np.sinh(kappa * (self.T - t)) /
                 np.sinh(kappa * self.T))
        xt = -np.diff(xt_sum, prepend=0)
        xt[0] = 0
        return t, xt
```

```python
T = 10  # 1
N = 10  # 2
S0 = 1  # 3
sigma = 0.15  # 4
X = 1  # 5
gamma = 0.1  # 6
eta = 0.1  # 7
lamb_high = 0.2  # 8
lamb_low = 0.0001  # 8
```

```python
ac = AlmgrenChriss(T, N, S0, sigma, X, gamma, eta, lamb_high)
```

```python
t, xth = ac.optimal_execution()
```

```python
t
```

```
array([ 0.,  1.,  2.,  3.,  4.,  5.,  6.,  7.,  8.,  9., 10.])
```

```python
xth.round(3)
```

```
array([0.   , 0.197, 0.161, 0.132, 0.109, 0.091, 0.077, 0.067, 0.059,
       0.054, 0.052])
```

```python
ac.lamb = lamb_low
```

```python
t, xtl = ac.optimal_execution()
xtl.round(3)
```

```
array([0. , 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1])
```

```python
plt.plot(t, ac.X - xth.cumsum(), 'r', lw=1,
        label='high $\lambda$ (position)')
plt.plot(t, xth, 'rs', markersize=4,
        label='high $\lambda$ (trade)')
plt.plot(t, ac.X- xtl.cumsum(), 'b--', lw=1,
        label='low $\lambda$ (position)')
plt.plot(t, xtl, 'bo', markersize=4,
        label='low $\lambda$ (trade)')
plt.xlabel('trading day')
plt.ylabel('shares (normalized to 1)')
plt.legend();
```

1. 以交易日为单位的时间范围
2. 交易日数量
3. 初始股票价格（归一化为1）
4. 股票价格的波动率（相当高）
5. 待清算的总头寸（归一化为1）
6. 永久冲击因子
7. 临时冲击因子
8. 代理的*高*和*低*风险厌恶因子
9. *高*风险厌恶的交易轨迹
10. *低*风险厌恶的交易轨迹

![高和低风险厌恶（λ）的最优执行](img/01065ef05b3a9e58bade4428417683bf_186_0.png)

图9-1. 高和低风险厌恶（λ）的最优执行

第四，我们实现股票价格过程的模拟。为了在整个过程中展示有意义的效果，考虑到蒙特卡洛模拟（MCS）中随机数的抽取，波动率因子被设置得相当高：

```python
from numpy.random import default_rng
```

```python
class AlmgrenChriss(AlmgrenChriss):
    def simulate_stock_price(self, xt, seed=None):
        rng = default_rng(seed=seed)
        S = np.zeros(self.N + 1)  # 1
        S[0] = self.S0  # 1
        P = np.zeros(self.N + 1)  # 2
        P[0] = self.S0  # 2
        for t in range(1, self.N + 1):
            dZ = rng.normal(0, np.sqrt(self.dt))
            S[t] = S[t - 1] + sigma * dZ  # 1
            P[t] = S[t] - self.gamma * xt[:t + 1].sum()  # 2
        return S, P
```

1. 模拟的股票价格路径
2. 针对永久冲击调整后的股票价格路径

以下示例说明了高和低风险厌恶对股票价格随时间变化的影响。与低 $\lambda$ 相比，高 $\lambda$ 时股票在早期受到的影响更大。这是合理的，因为较高的风险厌恶会导致早期卖出更大的数量。图9-2直观地说明了这些影响：

## 参数值

本节选择的参数值相对极端，例如股票价格的波动率——考虑到时间范围仅为几天。这样做是为了在模拟以及例如改变风险厌恶参数时产生明显的效果。在实际应用中，所有参数都应仔细校准以符合市场现实。

添加到 `AlmgrenChriss` 类的最终方法用于计算单个成本因子和总执行成本。正如数字所示，高风险厌恶导致高总执行成本，而低风险厌恶则降低了所有类别的成本。永久影响成本几乎相当。临时影响成本在高 λ 情况下略高，因为计算公式中存在二次项。然而，最大的差异体现在执行风险上。由于计算公式中 λ 因子高得多，该数值要高得多：

```python
In [25]: class AlmgrenChriss(AlmgrenChriss):
            def calculate_costs(self, xt):
                temporary_cost = np.sum(self.eta *
                                      (xt / self.dt) ** 2 * self.dt)
                permanent_cost = np.sum(self.gamma * np.cumsum(xt) * xt)
                execution_risk = self.lamb * self.sigma ** 2 * np.sum(
                    (np.cumsum(xt[::-1])[::-1] / self.dt) ** 2 * self.dt)
                TEC = temporary_cost + permanent_cost + execution_risk
                return temporary_cost, permanent_cost, execution_risk, TEC
```

```python
In [26]: ac = AlmgrenChriss(T, N, S0, sigma, X, gamma, eta, lamb_high)
```

```python
In [27]: t, xth = ac.optimal_execution()
```

```python
In [28]: tc, pc, er, TEC = ac.calculate_costs(xth)
```

```python
In [29]: print(f'lambda = {ac.lamb}')
         print(f'temporary cost = {tc:7.4f}')
         print(f'permanent cost = {pc:7.4f}')
         print(f'execution risk = {er:7.4f}')
         print(f'total ex. cost = {TEC:7.4f}')
```

lambda = 0.2
temporary cost = 0.0122
permanent cost = 0.0561
execution risk = 0.0165
total ex. cost = 0.0848

```python
In [30]: ac.lamb = lamb_low
```

```python
In [31]: t, xtl = ac.optimal_execution()
```

```python
In [32]: tc, pc, er, TEC = ac.calculate_costs(xtl)
```

```python
In [33]: print(f'lambda = {ac.lamb}')
        print(f'temporary cost = {tc:7.4f}')
        print(f'permanent cost = {pc:7.4f}')
        print(f'execution risk = {er:7.4f}')
        print(f'total ex. cost = {TEC:7.4f}')
lambda = 0.0001
temporary cost =  0.0100
permanent cost =  0.0550
execution risk =  0.0000
total ex. cost =  0.0650
```

❶ *高*风险厌恶（$\lambda$）的总执行成本
❷ *低*风险厌恶（$\lambda$）的总执行成本

### 风险厌恶的重要性

一个有些极端的类比可以进一步说明风险厌恶在 AC99 模型中的作用。假设你所在的大楼里发生了一场小火灾。如果你极其厌恶风险，你会跑出大楼并呼叫消防员。与此同时，火势在大楼内进一步蔓延，随着时间的推移损坏越来越多的家具。如果你没那么厌恶风险，你会保持冷静，寻找灭火器，试图控制火势，并减少大楼内的潜在损失。与此同时，你仍然可以呼叫消防员，他们一到就能完全控制火势。第二种情况下的损失比第一种情况小得多，但有受伤甚至更糟的风险。

类似的故事也可以用来描述一家需要流动性的商店。商店经理可以决定在一天内以 80% 的折扣甩卖所有产品（进行*清仓甩卖*），或者他们可以决定在更长的销售期内平均打折 40%。

在 AC99 模型中，根据经验法则，对于风险中性代理（即完全不厌恶风险的代理），单个交易日的交易量是相等的。另一方面，风险厌恶代理希望尽早摆脱较大数量的头寸，但代价是（高得多的）执行成本。

下一节将实现一个基于 AC99 模型的执行环境。

## 执行环境

对于 `Execution` 类，参数和属性与 `AlmgrenChriss` 类相同，但增加了一个用于表示交易期数的参数：

```python
In [34]: class Execution:
            def __init__(self, T, N, sigma, X, gamma, eta, lamb):
                self.T = T
                self.N = N
                self.dt = T / N
                self.sigma = sigma
                self.X = X
                self.gamma = gamma
                self.eta = eta
                self.lamb = lamb
                self.episode = 0
```

执行环境的状态由完整的清算轨迹、剩余股数、已过时间（百分比）和当前交易（动作）给出：

```python
In [35]: class Execution(Execution):
    def _get_state(self):
        s = np.array([self.X_, self.bar / self.N])
        state = np.hstack((self.xt, s))
        return state, {}
    def reset(self):
        self.bar = 0
        self.treward = 0
        self.episode += 1
        self.X_ = self.X
        self.xt = np.zeros(self.N + 1)
        self.tec = pd.DataFrame(
            {'pc': 0, 'tc': 0, 'er': 0}, index=[0])
        return self._get_state()
```

- 剩余股数
- 已过时间（百分比）
- 完整的状态数组对象
- 交易轨迹对象
- 用于存储成本的 DataFrame 对象

`.step()` 方法的主要任务是计算和存储单个成本组成部分和总执行成本。当交易期结束时仍有剩余股数时，还会对总执行成本添加一个大的惩罚项：

```python
In [36]: class Execution(Execution):
    def step(self, action):
        self.bar += 1
        self.xt[self.bar] = action
        self.X_ -= action
        pc = np.sum(self.gamma *
                   np.cumsum(self.xt) * self.xt)
        tc = np.sum(self.eta *
                    (self.xt / self.dt) ** 2 * self.dt)
        er = self.lamb * self.sigma ** 2 * np.sum(
            (np.cumsum(self.xt[::-1])[::-1] / self.dt) ** 2
            * self.dt)
        df = pd.DataFrame({'pc': tc, 'tc': pc, 'er': er},
                           index=[0])
        self.tec = pd.concat((self.tec, df))
        cost = self.tec.diff().fillna(0).iloc[-1]
        tec = cost.sum()
        self.state, _ = self._get_state()
        pen = 0
        if self.bar < self.N:
            if self.X_ <= 0.0001:
                done = True
            else:
                done = False
        elif self.bar == self.N:
            pen = abs(self.X_) * 10
            done = True
        return self.state, -(tec + pen), done, False, {}
```

- 添加当前交易（动作）。
- 调整剩余股数。
- 计算并存储成本。
- 对未清算的股数添加惩罚。

以下代码展示了基于简单清算策略与环境的交互。假设代理几乎是风险中性的（低 λ）。第一个示例在第一个交易日完全清算头寸。因此，总执行成本处于其可能的最高水平。第二个示例在第一个交易日清算 50%，在第二个交易日清算 50%。总清算成本要低得多。第三个示例以 10 笔等额交易清算头寸，这给出了之前计算出的最小总执行成本：

```python
In [37]: execution = Execution(T, N, sigma, X, gamma, eta, lamb_low)

In [38]: execution.reset()
        execution.step(1.0)
Out[38]: (array([0., 1., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.,
        0.1]),
        -0.2000045,
        True,
        False,
        {})

In [39]: execution.reset()
Out[39]: (array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 1., 0.]), {})
```

## 随机代理

本节实现了一个用于与执行环境交互的随机代理。当前问题需要比仅仅独立抽取几个随机数更专业的方法。一个主要要求是，单个交易日的随机数——即随机交易——的总和必须为一。为此，可以使用狄利克雷分布，该分布在 `numpy.random` 子包中实现（参见 Dirichlet）。它允许抽取多个随机数，这些数根据定义总和为一。

以下示例展示了低风险厌恶和高风险厌恶下的随机清算轨迹的 TEC：

```
In [43]: execution = Execution(T, N, sigma, X, gamma, eta, lamb_low) ①

In [44]: rng = default_rng(seed=100)
```

```
In [45]: def gen_rn():
            alpha = np.ones(N)
            rn = rng.dirichlet(alpha)
            rn = np.insert(rn, 0, 0)
            return rn
```

```
In [46]: rn = gen_rn()
        rn
Out[46]: array([0.        , 0.15895546, 0.12542041, 0.07457818, 0.00209012,
       0.08708588, 0.02557811, 0.05065022, 0.23502973, 0.16044992,
       0.08016197])
```

```
In [47]: rn.sum()
Out[47]: 1.0000000000000002
```

```
In [48]: def execute_trades():
            for _ in range(5):
                execution.reset()
                rn = gen_rn()
                for i in range(1, 11):
                    execution.step(rn[i])
                tec = execution.tec.iloc[-1].sum()
                print(f'TEC = {tec:.3f}')
```

```
In [49]: execute_trades()
        TEC = 0.072
        TEC = 0.078
        TEC = 0.081
        TEC = 0.071
        TEC = 0.099
```

```
In [50]: execution = Execution(T, N, sigma, X, gamma, eta, lamb_high)
```

```
In [51]: execute_trades()
        TEC = 0.105
        TEC = 0.103
        TEC = 0.097
        TEC = 0.097
        TEC = 0.093
```

- 1. 低风险厌恶的执行环境。
- 2. 抽取随机的、狄利克雷分布的数字。
- 3. 在开头添加一个零作为第一个值。
- 4. 一组随机数的样本。
- 5. 它们如预期般总和为一。
- 6. 执行随机交易。
- 7. 产生的 TEC 高于最小 TEC。
- 8. *高*风险厌恶的执行环境。
- 9. 同样，TEC 高于最小 TEC。

## 执行代理

最优执行的基本设置似乎与第 7 章的动态对冲和第 8 章的资产配置相似。毕竟，代理在每次行动中应该选择一个浮点数。然而，最优执行问题的不同之处在于，每次行动都受剩余股数的上限约束，并且交易期内的所有行动总和必须为一。

前几章中相当简单的算法实现在本章的背景下效果不佳。以前，每个行动基本上独立于其他行动。而在这里，情况并非如此。可行行动的集合以及第十个交易日的最优交易，例如，会受到之前所有交易日所采取行动的影响。

因此，本节介绍了一种用于强化学习的*演员-评论家算法*。虽然这类算法与深度 Q 学习算法共享许多特征，但它们被认为构成了自己的算法类别。演员-评论家算法具有以下主要元素：

*演员或行动策略*
演员——由行动策略表示，而行动策略又建模为深度神经网络——根据环境状态选择一个行动。

*评论家或价值函数*
评论家——由价值函数表示——将某个状态映射到一个值，通常值越高越好。

在实现中，三个主要步骤被重复执行：

- 1. 演员根据给定的状态及其策略选择一个行动。
- 2. 基于评论家的价值函数，评论家通过比较新状态的预测值与实际获得的奖励以及先前状态的估计值，对这些行动提供反馈。
- 3. 演员使用反馈来更新其策略，以增加预期奖励。

在此背景下，重要的是反馈主要基于演员的行动是优于预期还是劣于预期。评论家也根据观察到的奖励和新状态的估计值来更新其策略。

![](img/01065ef05b3a9e58bade4428417683bf_195_0.png)

## 算法差异

在前两章中，DQL 代理仅使用一个策略 Q 将状态和行动同时映射到单个值 $(s,a) \mapsto Q(s,a)$。改变行动会改变值，这允许通过优化过程找到使给定状态价值最大化的行动。这种方法在 DQL 中通常称为*基于价值的方法*。使用演员-评论家算法，则分离为两个主要元素：行动策略 A，将状态映射到行动 $s \mapsto A(s)$；以及价值函数 Q，将状态映射到值 $s \mapsto Q(s)$。

以下 Python 代码实现了这样一个演员-评论家算法。总体而言，该实现与之前 DQL 代理的实现仍然非常相似。首先，它实现了初始化部分：

```
In [52]: from dqlagent import *

In [53]: random.seed(100)
        tf.random.set_seed(100)

In [54]: opt = keras.optimizers.legacy.Adam

In [55]: class ExecutionAgent(DQLAgent):
        def __init__(self, symbol, feature, n_features, env,
                    hu=24, lr=0.0001, rng='equal'):
            self.epsilon = 1.0
            self.epsilon_decay = 0.9975
            self.epsilon_min = 0.1
            self.memory = deque(maxlen=2000)
            self.batch_size = 32
            self.eta = 1.0
            self.trewards = list()
            self.max_treward = -np.inf
            self.n_features = n_features
            self.env = env
            self.episodes = 0
            self.rng = rng
            self._generate_rn() ①
            self.actor = self._create_model(hu, lr, 'sigmoid') ②
            self.critic = self._create_model(hu, lr, 'linear') ③
```

- 1. 生成第一组随机数
- 2. 为*演员*创建深度神经网络
- 3. 为*评论家*创建深度神经网络

其次，代码实现了为探索期间要执行的随机交易生成适当的随机数。该实现确保可以抽取具有不同特征的随机数集：

```
In [56]: class ExecutionAgent(ExecutionAgent):
            def _generate_rn(self):
                if self.rng == 'equal':
                    alpha = np.ones(self.env.N) ❶
                elif self.rng == 'decreasing':
                    alpha = range(self.env.N, 0, -1) ❷
                else:
                    alpha = rng.random(self.env.N) ❸
                rn = rng.dirichlet(alpha)
                self.rn = np.insert(rn, 0, 0)
```

- ❶ 值相等的数组
- ❷ 值递减的数组
- ❸ 纯随机值的数组

第三，代码实现了为演员和评论家创建深度神经网络。该实现允许你为两个深度神经网络选择合适的激活函数。对于演员，sigmoid 函数是合适的，因为演员应该选择一个介于 0 和 1 之间的行动。对于评论家，线性函数是合适的：

```
In [57]: class ExecutionAgent(ExecutionAgent):
            def _create_model(self, hu, lr, out_activation):
                model = Sequential()
                model.add(Dense(hu, input_dim=self.n_features,
                               activation='relu'))
                model.add(Dense(hu, activation='relu'))
                model.add(Dense(1, activation=out_activation))
                model.compile(loss='mse', optimizer=opt(learning_rate=lr))
                return model
```

第四，代码实现了 `.act()` 方法。在这里，代理应该在相对较多的回合中完全依赖探索。这为代理提供了足够的经验，然后它才依赖其行动策略和价值函数：

```
In [58]: class ExecutionAgent(ExecutionAgent):
            def act(self, state):
                if random.random() <= self.epsilon or self.episodes < 250: ❶
                    return min(self.rn[self.f], state[0, -2]) ❷
                else:
                    action = self.actor.predict(state)[0, 0] ❸
                return action
```

## 结论

大额交易的最优执行是理论金融和（尤其是）实践金融中的一个重要问题。在现实中，即使相对较小的交易也可能显著影响价格——这与许多假设市场完全流动的金融模型相悖。因此，出售大量股票头寸可能对股价产生重大影响。另一方面，将清算分散在更长时间内会引入市场价格风险——即价格可能独立于清算行为而发生不利变动。对于风险中性代理而言，后一种风险并不特别重要。然而，对于风险厌恶型代理而言，它却至关重要。由此产生的问题是一个动态优化问题，代理的目标是在给定风险厌恶水平下最小化总交易成本。

因此，在AC99模型中，风险中性代理的最优执行策略表现为在假设的交易天数内进行等量交易。相比之下，风险厌恶型代理的最优策略是在初期卖出更多股份，后期卖出更少股份，因为这降低了由市场价格变动带来的风险。通过对执行代理进行适当引导，提供不同类型（平均递减或更均衡）的随机数/动作，代理能够很好地学习最优执行轨迹。

本章中的执行代理基于演员-评论家算法建模。它与前几章基于价值的DQL代理有一些相似之处，但也存在重大差异。DQL代理使用单个网络为给定状态生成最优动作，而演员-评论家代理则使用一个网络用于最优动作策略（演员），另一个网络用于价值函数（评论家），两者相互交互。这种架构类似于生成对抗网络（GAN）中两个网络相互交互以生成合成数据（参见第5章）。使用该算法，执行代理可以制定出涵盖多个相互关联动作的最优策略。这与之前的问题形成对比，在那些问题中代理的动作主要相互独立，当前动作与历史或未来动作没有直接联系。

## 松散连接与紧密连接的动作

第6-8章考虑的金融问题在某种程度上可以比作对重复、有偏硬币抛掷游戏结果的下注。问题在于采取随时间推移能带来最大奖励的动作。但所采取的动作既不基于过去的动作，也不基于未来的动作——仅基于当前状态。

本章考虑的最优执行问题更像是一个棋局，当前走法至少部分依赖于过去的走法，也依赖于潜在的未来走法。对于最优执行问题，有一个主要约束是所有采取的动作需要加总等于原始头寸。这使得所有动作彼此紧密连接。

## 参考文献

- Almgren, Robert, and Neil Chriss. “Value Under Liquidation”. *Risk* 12 (December 1999).
- Almgren, Robert, and Neil Chriss. “Optimal Execution of Portfolio Transactions.” *Risk* 3 (2001): 5–40.
- Guéant, Olivier. *The Financial Mathematics of Market Liquidity: From Optimal Execution to Market Making*. Boca Raton, FL: CRC Press, 2016.
- Hilpisch, Yves. “Dynamic Hedging, Positive Feedback, and General Equilibrium”. PhD diss., Saarland University, 2001.
- Kyle, Albert S. “Continuous Auctions and Insider Trading.” *Econometrica* 53, no. 6 (November 1985): 1315–1335.

# 第十章
结语

> 时间与不确定性是影响金融经济行为的核心要素。正是它们相互作用的复杂性，为金融研究带来了智识上的挑战与兴奋。要恰当地分析这种相互作用的影响，往往需要精密的分析工具。
—默顿（1990）

强化学习（RL）无疑已成为机器学习（ML）乃至整个人工智能领域中一种核心且重要的算法与方法。其基本算法思想存在许多不同的变体，相关概述可参见萨顿和巴托（2018）的著作。本书主要聚焦于深度Q学习（DQL）。DQL的基本思想是，智能体学习一个最优动作策略，该策略为每个可行的状态-动作组合赋予一个价值。价值越高，意味着在给定状态下该动作越好。本书第9章还提供了一个简单的演员-评论家算法示例。在这种情况下，智能体的最优动作策略与价值函数是分离的。这些算法的核心是深度神经网络（DNN），用于近似最优动作策略，对于演员-评论家算法，也用于近似价值函数。

第一部分介绍了DQL的基础知识，并提供了初步的简单应用。金融作为一个领域，其特点是数据可用性有限。例如，某只股票的历史价格时间序列在某个时间点是给定且固定的。这与许多其他领域形成对比，在那些领域中，可以主动生成大量数据以充分训练RL算法。这方面的典型例子是棋盘游戏。RL算法可以与环境互动，例如，与另一个引擎甚至与自身对弈数百万局国际象棋，从而以任意且理论上无限的方式增加经验集。

第二部分解决了这个问题，并介绍了通过蒙特卡洛模拟（MCS）和生成对抗网络（GAN）等方法来丰富可用金融数据的方法。MCS在金融中的应用历史悠久，可追溯至20世纪70年代。金融的许多子领域，如衍生品分析和风险管理，都受益于这种灵活而强大的数值方法。另一方面，GAN是一种相当近期的创新，它允许生成合成金融数据集，这些数据集与真实金融数据集共享统计特性，以至于从统计角度来看无法区分。GAN的核心也依赖于DNN。

第三部分将DQL应用于金融中的重要动态优化问题：算法交易、期权的动态对冲、动态资产配置和最优执行。在算法交易的背景下，DQL被简化为智能体只需决定对金融工具做多还是做空的情境。换句话说，智能体只有两个动作可供选择。另一方面，动态对冲和动态资产配置是最优控制问题，智能体在每个步骤原则上都有无限的可行动作集。因此，通常需要额外的优化程序来得出最优动作。

DQL在设计上考虑了动作的即时奖励和未来最优动作的折现延迟奖励。根据贝尔曼原理，这确保了随时间推移的动作策略能带来近似最优的结果。第9章的例子有些特殊，因为所有动作都通过一个约束紧密相连，而其他应用则不然。因此，在这种背景下引入了演员-评论家算法，因为它通常比标准的DQL方法能更好地处理此类问题。

本书的整体方法是实用的。这意味着理论仅以最低限度呈现，甚至完全省略。这也意味着实现保持简洁明了，以帮助读者专注于关键问题和算法方面。然而，这也意味着有许多机会可以使实现更加现实，即更接近金融现实，并在智能体方面更加复杂。希望读者能将提供的实现作为起点和框架，并加入自己的想法和改进。

关于应用，书中呈现的环境并未在所有设置中都利用第二部分介绍的所有数据增强方法。例如，本书在应用部分没有使用GAN，而是使用了更简单的方法，如固定的历史数据或MCS。然而，用替代方法替换不同环境的数据生成部分，或者甚至设计完全不同的环境，都是直接了当的。此外，环境的MCS部分通常仅使用简单的基准模型进行模拟，如几何布朗运动。更复杂和现实的模型，如跳跃扩散或随机波动率模型，可以轻松地替代使用。此外，环境在几个方面假设了“完美”市场。例如，忽略了交易成本，并普遍假设了完美的市场流动性。在这方面，第9章再次是例外，因为它明确模拟了执行成本和市场影响。

另一方面，智能体也可以以更强大的方式实现。所呈现的实现通常依赖于相当基础的部分，例如用于最优策略的DNN。状态的建模也是如此，它主要定义了环境与智能体之间的交互。所呈现的实现生成了一个非常简单、简约的状态对象，仅包含少量变量。在这方面调整环境和智能体也相当直接，并且通常会带来智能体性能的提升。

动态优化问题在金融领域有着悠久的历史，并在许多领域扮演着重要角色。例如，默顿（1990）的著作以连续时间模型的形式汇集了该主题的早期工作。RL、DQL和类似的算法丰富了金融学者和从业者已有的工具集。在许多情况下，RL允许应用并（近似）解决其他方法可能无法解决的金融动态优化问题。因此，可以预期RL将在未来的金融教育、研究以及现实世界应用中发挥日益重要的作用。

## 参考文献

- 默顿，罗伯特·C. 《连续时间金融》。霍博肯，新泽西州：威利-布莱克威尔，1990年。
- 萨顿，理查德，与安德鲁·G·巴托。《强化学习：导论》。第二版。剑桥与伦敦：麻省理工学院出版社，2018年。

## 索引

### 符号

- .act() 方法，31，183
- .add_results() 方法，135
- .learn() 方法，32
- .opt_action() 方法，139，160
- .replay() 方法，31，184
- .sample() 方法，115
- .step() 方法，40，53，59，117，177
- .test() 方法，33，123，184
- 60/40 投资组合，132
- ε-贪婪策略，25

### A

- AC99 模型，168
- 准确性
    - 检查，40
    - 最低要求，39，90
- .act() 方法，31，183
- 动作策略，181
- 动作空间
    - 离散与连续，20，110
    - 在动态规划中，21
- 动作，14
- 演员-评论家算法，181，184，187
- .add_results() 方法，135
- 对抗网络框架，67
- 智能体（另见 DQL 智能体）
    - 术语定义，3
    - 金融Q学习（FQL）智能体，86
    - 对冲智能体，121-126
    - 学习型与非学习型，5
    - 更强大的实现，191
    - 在强化学习中的角色，14
    - 超人类游戏表现，12
- AI驱动的交易策略，85
- 算法交易
    - DQLAgent 类，100-102
    - Finance 环境，98-100
    - 概述，85，97
    - 预测游戏类比，86-89
    - Simulation 环境，102
    - 交易智能体，94-97
    - 交易环境，89-94
- Almgren 和 Chriss（1999）模型，168
- AlphaGo DQL 智能体，12
- AlphaZero 智能体，13
- 近似，17，25
- 资产配置（见动态资产配置）
- 异步动态规划（DP），24
- 自动化股票交易系统，85

### B

- 基线参数，59
- 贝叶斯学习
    - 贝叶斯更新，9
    - 有偏硬币投掷，4-7，20
    - 有偏骰子投掷，7-9
    - 概念，3
- 贝叶斯更新，9
- 贝尔曼方程，23，130
- 有偏硬币投掷，4-7，20
- 有偏骰子投掷，7-9
- 布莱克-斯科尔斯-默顿（1973）
    - BSM73 公式，127

BSM73模型，106-115
二基金分离，133
大宗交易，168（另见最优执行）

## C

资本市场线（CML），130

CartPole示例
- 应用于金融环境，37-45
- DQL智能体，29-33
- 游戏环境，26-28
- 游戏解释，26
- 随机智能体，28

因果关系，46

累积分布函数（CDF），76

国际象棋
- AI的成功对弈，12
- 算法构建模块，14
- AlphaZero与Stockfish智能体，13
- 对弈中的决策问题，20
- 环境的确定性状态，92
- 确定性转移函数，22
- 静态数据集的缺点，46，51
- 构建因果关系，46
- 松散与紧密连接的动作，188
- 建模环境，16
- 评估的走法数量，16
- 可能的走法数量，25
- Q学习与监督学习，34
- 自我对弈DQL智能体，13，46
- 所需训练时间，13

CML（资本市场线），130

代码示例，获取与使用，x

抛硬币，有偏，4-7，20

评论与问题，xi

后果，47

恒定比例投资组合，146

连续动作空间，20，110

连续决策，20，110

连续时间建模，23

连续时间模型，191

反事实，47

累积分布函数（CDF），76

## D

数据（另见时间序列数据）
- 带噪声的时间序列数据，52-55
- 静态和确定性数据集，45
- 数据过少，46，51

数据增强（见生成数据；模拟数据）

决策问题，20

决策策略，7

决策，离散与连续，20，110

深度学习（DL），14，46，49

深度神经网络（DNNs）
- 使用归一化数据，39
- 在深度Q学习中的作用，16，25
- 在强化学习中的作用，12

深度Q学习（DQL）
- 算法特性，16
- CartPole示例，26-33
- 决策问题，20
- 动态规划，21-23
- 基本思想，189
- 概述，34
- Q学习，24-26
- Q学习与监督学习，34
- 超人类游戏对弈，12

DeepMind，12

延迟反馈，34

延迟奖励，16

Delta对冲，106-115

期权的Delta值，109

衍生品定价，105

确定性数据集，45

确定性转移函数，22

掷骰子，有偏，7-9

狄利克雷分布，179

离散动作空间，20，110

离散决策，20

离散化，56，110

判别器，67，69，80

DL（深度学习），14，46，49

DNNs（见深度神经网络）

DP（动态规划），21-23

DQL（见深度Q学习）

DQL智能体
- 对弈不同游戏的能力，45
- CartPole示例，29-33
- 金融Q学习，43-45
- 缺乏假设能力，47
- 对状态缺乏影响，48
- 指导动作的原则，25
- 自我对弈，13

DQLAgent Python类，30，61，64，100-102，121

动态资产配置
- 挑战，129
- 等权重投资组合，160
- 概述，161
- 三资产案例，154-159
- 三资产代码，162
- 两资产案例，146-153
- 二基金分离，130-145

动态对冲
- BSM73公式，127
- Delta对冲实现，106-115
- 对冲智能体，121-126
- 对冲环境，115-120
- 与期权复制的对比，109
- 概述，105，126

动态优化，191

动态问题，20

动态规划（DP），21-23

动态复制，106，121，129

## E

有效前沿，130

有效市场假说（EMH），105

环境
- 基础知识，14
- 金融环境，37-42，45-48，98-100
- Gymnasium环境，14，26
- 对冲环境，115-120
- 与环境交互，3
- 投资环境，133
- 建模环境，16，159
- NoisyData环境，52
- 模拟环境，102

回合，15

等权重投资组合，160

欧拉离散化方案，110

欧拉-丸山离散化方案，56

执行（见最优执行）

执行成本，168

执行风险，169

利用原则，25

探索原则，25

## F

快速执行，167

可行动作对应，21

可行策略，22

反馈，34，115，145，181

有限视界马尔可夫动态规划问题（FHMDP），21-23

金融环境
- 缺点，45-48
- Finance类，98-100
- 实现，37-42

金融应用（见算法交易；动态资产配置；动态对冲；最优执行）

金融预测游戏，85

金融Q学习
- 应用CartPole示例，37
- CartPole应用失败，45-48
- DQL智能体，43-45
- 金融环境，37-42
- 概述，48

金融Q学习（FQL）智能体，86

金融时间序列数据，73-77

有限视界
- 在动态规划中，21
- 与无限视界对比，20

有限视界马尔可夫动态规划问题（FHMDP），21-23

抛售，176

## G

游戏对弈能力，12-14

GANs（见生成对抗网络）

高斯归一化，69

生成数据
- 替代方案，190
- 基础知识，67
- 金融示例，73-77
- Kolmogorov-Smirnov（KS）检验，78
- 概述，80
- 序列数据生成，34
- 简单示例，68-73

生成对抗网络（GANs）
- 应用，67
- 介绍，67
- 与MCS方法对比，80
- 能力，80

生成器，67，69，80

几何布朗运动（GBM），106，111，133

Gymnasium环境，14，26

GBM实现，111

与生成对抗网络对比，80

模拟金融时间序列数据，56-62

## H

对冲（见动态对冲）

对冲智能体，121-126

对冲环境，115-120

视界，有限与无限，20

假设的未来动作，47

## N

添加噪声，52-62

带噪声的时间序列数据，52-55

NoisyData环境，52

归一化价格，42

归一化收益率，42

## I

即时反馈，34

即时奖励，16

影响因子，168

无限视界，20

无穷小智能体，167

与环境交互，3

交互（见通过交互学习）

干预，47

投资环境，133

InvestingAgent类，138，151，162

## O

目标函数，15

目标，34

可观察市场参数，115

最优选择，20

最优控制问题，20，121

最优执行
- 基础知识，167
- 执行智能体，181-186
- 执行环境，176-179
- 模型，168-170
- 模型实现，170-176
- 概述，187
- 随机智能体，179

最优策略
- 推导，15，22，24，34
- 可行策略，22
- 马尔可夫策略，22
- 更新，16，25

优化，20，191

优化过程，122

期权定价，105

期权复制，106，109

.opt_action()方法，139，160

## K

Kolmogorov-Smirnov（KS）检验，68，78

## L

.learn()方法，32

通过交互学习，3，11，17（另见贝叶斯学习；强化学习）

杠杆头寸，131

多头头寸，85

松散连接的动作，188

幸运一击，29

## M

映射，34

马尔可夫，22

最大似然估计（MLE），10

MCS（见蒙特卡洛模拟）

均值回归参数，59，62

Merton（1973）模型，105，133

模型校准，61

无模型强化学习，24

建模环境，16，159

单调递增函数，73

蒙特卡洛模拟（MCS）
- 向数据集添加白噪声，52-55

## P

惩罚，15，115

完全流动性市场，167

永久影响，168

策略（见最优策略）

策略σ，22

投资组合
- 60/40投资组合，132
- 等权重，160

正反馈策略，145

预测准确性
- 检查，40
- 最低要求，39，90

概率匹配，7

问题，静态与动态，20

## Q

Q学习，24-26，34（另见深度Q学习）

问题与评论，xi

## R

正则化，149

强化学习（RL）
- 算法特性，15
- 基础知识，11
- 书籍概述，viii，189
- 数据增强
    - 生成数据，67-81
    - 模拟数据，51-55
- 深度Q学习，19-35
- 术语定义，19
- 金融应用
    - 算法交易，85-96
    - 动态资产配置，129-161
    - 动态对冲，105-127
    - 侧重实现，vii，190
    - 最优执行，167-188
- 金融Q学习，37-48
- 主要突破，12-14
- 主要构建模块，14-16
- 流行应用，vii
- 与深度学习的关系，14

回放，25

.replay()方法，31，184

复制误差，115，124

奖励函数，21

奖励，15-16，22

风险厌恶，176

风险调整后收益（夏普比率），143，148-153，158-161

RL（见强化学习）

## S

.sample()方法，115

自我对弈DQL智能体，13

序列数据生成，34

夏普比率（风险调整后收益），143，148-153，158-161

空头头寸，85

简化建模，159

模拟数据
- 基础知识，51
- 带噪声的时间序列数据，52-55
- 概述，62
- 时间序列数据，56-62

Simulation类，56

模拟环境，102

60/40投资组合，132

较慢执行，167

状态，14，191

状态空间，21

静态数据集，45

静态问题，20

.step()方法，40，53，59，117，177

步骤，15

随机微分方程（SDE），106

随机动态规划，22

随机过程，56

随机转移函数，23

自动化股票交易系统，85（另见算法交易）

Stockfish计算机引擎，13

监督学习，34

合成时间序列数据，67

## T

目标受众，vii

总执行成本（TEC），169

临时影响，169

.test()方法，33，123，184

三资产动态配置
- 代码，162
- 投资案例，154-159

紧密连接的动作，188

时间序列数据
- 金融，73-77
- 带噪声，52-55
- 模拟，56-62
- 合成，67

总执行成本（TEC），169

总奖励，22

交易（见算法交易）

交易轨迹，171

TradingAgent类，86，96

transition function, 21
trend parameter, 59
trial-and-error learning, 11
two-asset dynamic allocation, 146-154
two-fund separation, 130-146

value under liquidation, 168
value-based methods, 182
Vasicek (1977), 56
visualizations, 80
VIX volatility index, 146

## U

universal approximation theorem, 25
utility maximization, 7

## W

white noise, adding, 52-55

## V

value function, 22, 181

## 关于作者

**Yves J. Hilpisch 博士**是 [The Python Quants](https://the-python-quants.com/) 的创始人兼首席执行官，该组织是专注于金融数据科学、人工智能、资产管理、算法交易和计算金融开源技术的领先机构。他指导 [Python 金融证书 (CPF) 项目](https://certificate.tpq.io/)，这是该领域开创性的教育计划。

他也是以下[书籍](https://hilpisch.com/books.html)的作者：

- *Python 金融衍生品分析* (Wiley, 2015)
- *上市波动率与方差衍生品* (Wiley, 2017)
- *Python 金融编程* (O’Reilly, 2018)
- *Python 算法交易* (O’Reilly, 2020)
- *金融人工智能* (O’Reilly, 2020)
- *Python 金融理论* (O’Reilly, 2021)

Yves 是 [DX Analytics](https://dx-analytics.com/) 的创建者，这是一个用于衍生品和风险分析的强大金融分析库。他定期在伦敦和纽约等全球金融中心组织专注于量化金融和算法交易的 Python 与 AI 交流会、会议和训练营。他的思想领导力已通过在美国、欧洲和亚洲主要技术会议上的主旨演讲得到认可。

## 版权页

*Reinforcement Learning for Finance* 封面上的动物是杂色蜘蛛猴（*Ateles hybridus*）。这些极度濒危的猴子生活在哥伦比亚北部和委内瑞拉北部的森林中。

杂色蜘蛛猴大部分是棕色的，腹部和前额有白色斑块。像所有蜘蛛猴一样，它们有一条能抓握物体的卷尾。尾巴长约 30 英寸，非常灵活——蜘蛛猴可以用尾巴悬挂整个身体的重量。它们有四根弯曲的手指，没有拇指。这些适应性使它们能够在树与树之间摆荡，而无需回到地面。它们只是偶尔下到森林地面喝水。它们主要吃水果，也以树叶、种子和昆虫为食。

杂色蜘蛛猴的 IUCN 保护状况是极度濒危。这是由于栖息地破碎化、狩猎以及该物种的低繁殖率造成的。目前估计总种群数量为 3,000 只猴子。O'Reilly 封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由 Karen Montgomery 绘制，基于 Lydekker 的 *Royal Natural History* 中的一幅古董线刻版画。系列设计由 Edie Freedman、Ellie Volckhausen 和 Karen Montgomery 完成。封面字体是 Gilroy Semibold 和 Guardian Sans。正文字体是 Adobe Minion Pro；标题字体是 Adobe Myriad Condensed；代码字体是 Dalton Maag 的 Ubuntu Mono。


# 机器学习(ML)与人工智能(AI)——关键区别

> 原文：<https://pub.towardsai.net/differences-between-ai-and-machine-learning-and-why-it-matters-1255b182fc6?source=collection_archive---------0----------------------->

![](img/7495f3dbb7ed160495e5c0cd57cc777b.png)

机器学习开放许可—图片鸣谢:[物联网世界今日](https://www.iotworldtoday.com)

## [人工智能](https://towardsai.net/p/category/artificial-intelligence)，[机器学习](https://towardsai.net/p/category/machine-learning)

不幸的是，一些科技组织正在欺骗客户，他们声称将在他们的技术上使用机器学习(ML)和人工智能(AI)，而不清楚他们产品的限制。

2018 年 10 月 15 日，作者[罗伯托·伊里翁多](https://mktg.best/vguzs) —最后更新:2021 年 10 月 31 日

[](https://sponsors.towardsai.net/) [## 帮助将人工智能和技术初创公司扩展到企业|走向人工智能

### 《走向人工智能》每月通过我们的定制软件为数百万科技读者提供服务。我们拥有成千上万的人工智能和…

sponsors.towardsai.net](https://sponsors.towardsai.net/) 

最近，发布了一份关于声称在其产品和服务中使用人工智能的公司滥用人工智能的报告。据[the Verge](https://www.theverge.com)[[29](https://www.theverge.com/2019/3/5/18251326/ai-startups-europe-fake-40-percent-mmc-report)]报道，声称使用 AI 的欧洲创业公司中，有 40%并没有使用该技术。去年， [TechTalks](https://bdtechtalks.com) 也偶然发现了一些公司的这种滥用，这些公司声称使用机器学习和先进的人工智能来收集和检查数以千计的用户数据，以增强用户对他们产品和服务的体验。

不幸的是，关于什么是真正的人工智能，什么是机器学习，公众和媒体仍然很混乱[[44](https://www.theguardian.com/technology/2018/jul/25/ai-artificial-intelligence-social-media-bots-wrong)]。这些术语经常被用作同义词。在其他情况下，这些被用作离散、平行的进步，而其他人则利用这一趋势来制造宣传和刺激，以增加销售和收入[[2](https://bdtechtalks.com/2018/10/08/artificial-intelligence-vs-machine-learning/)][[31](https://www.businesswire.com/news/home/20190129005560/en/Top-Sales-Marketing-Priorities-2019-AI-Big)][[32](https://www.forbes.com/sites/jonmarkman/2019/02/26/artificial-intelligence-beats-the-hype-with-stunning-growth/#2741e2d51f15)][[45](https://ixtenso.com/technology/retailers-moved-from-ai-hype-to-reality-in-2018.html)]。

> 📚查看我们对[最佳机器学习书籍](https://towardsai.net/p/machine-learning/best-machine-learning-books-free-and-paid-ml-book-recommendations-40c9ab30b0c)的编辑推荐。📚

下面我们来看看人工智能和机器学习之间的一些主要区别。

# 什么是机器学习？

![](img/2679ef7061021bf1bc5431697be5a3ce.png)

什么是机器学习|汤姆·m·米切尔，机器学习，麦格劳·希尔，1997 [ [18](http://www.cs.cmu.edu/afs/cs.cmu.edu/user/mitchell/ftp/mlbook.html) ]

引用 CMU 计算机科学学院临时院长、卡耐基梅隆大学机器学习系教授兼前系主任 Tom M. Mitchell 的话[:](http://www.cs.cmu.edu/~tom/)

> 一个科学领域最好由它所研究的中心问题来定义。机器学习领域试图回答这个问题：

> “我们怎样才能建立能够随着经验自动改进的计算机系统，支配所有学习过程的基本法则是什么？[ [1](http://www.cs.cmu.edu/~tom/pubs/MachineLearning.pdf) ]"

[机器学习](https://mld.ai/mldcmu) (ML)是人工智能的一个分支，正如计算机科学家和机器学习先驱[[19](https://www.nae.edu/30398.aspx)Tom m . Mitchell 所定义的：“**机器学习是研究计算机算法，让计算机程序通过经验自动改进。**"[[18](http://www.cs.cmu.edu/afs/cs.cmu.edu/user/mitchell/ftp/mlbook.html)——ML 是我们期望实现 AI 的方式之一。机器学习依赖于通过检查和比较数据来处理从小到大的数据集，以找到共同的模式并探索细微差别。

[](https://contribute.towardsai.net/) [## 为迈向人工智能做出贡献

### 感谢您对发布《走向人工智能》感兴趣。请填写以下表格，我们会尽快回复…

contribute.towardsai.net](https://contribute.towardsai.net/) 

例如，如果你为一个机器学习模型提供许多你喜欢的歌曲，以及它们相应的音频统计数据(舞蹈能力、工具性、节奏或流派)。然后，它应该能够自动化(取决于所使用的监督机器学习模型)并生成一个推荐系统[ [43](https://en.wikipedia.org/wiki/Recommender_system) ]，以便向你推荐你将来会喜欢的音乐(有很高的概率)，就像网飞、Spotify 和其他公司所做的那样[[20](https://towardsdatascience.com/spotifys-this-is-playlists-the-ultimate-song-analysis-for-50-mainstream-artists-c569e41f8118)][[21](https://en.wikipedia.org/wiki/Recommender_system)][[22](https://medium.com/the-graph/how-recommender-systems-make-their-suggestions-da6658029b76)]。

举个简单的例子，如果你加载一个机器学习程序，它有一个相当大的 x 射线照片数据集以及它们的描述(症状、要考虑的项目等)，它应该有能力在以后帮助(或者自动化)x 射线照片的数据分析。机器学习模型查看不同数据集中的每张图片，并找到在带有可比较指示的标签的图片中找到的共同模式。此外，(假设我们对图像使用可接受的 ML 算法)，当您用新图片加载模型时，它会将其参数与之前收集的示例进行比较，以揭示图片包含之前分析过的任何指示的可能性。

![](img/a26c8d2158903a368a789906c37cc581.png)

监督学习(分类/回归)|非监督学习(聚类)|学分:西部数据[【13】](https://blog.westerndigital.com/machine-learning-pipeline-object-storage/)

我们之前的例子中的机器学习类型，称为“**监督学习**”，监督学习算法试图对目标预测输出和输入特征之间的关系和依赖关系进行建模，以便我们可以根据这些关系预测新数据的输出值，这些关系是从以前的数据集[【15】](https://medium.com/datadriveninvestor/the-50-best-public-datasets-for-machine-learning-d80e9f030279)中学习的。

**无监督学习**，另一种类型的机器学习，是机器学习算法家族，主要用于模式检测和描述性建模。这些算法在数据上没有输出类别或标签(模型使用未标记的数据进行训练)。

![](img/6673baafb62bc05c194ebc4850eac85b.png)

强化学习|学分:[你应该知道的 ML 算法类型作者:David Fumo【3】](https://towardsdatascience.com/types-of-machine-learning-algorithms-you-should-know-953a08248861)

**强化学习**，第三种流行的机器学习类型，旨在使用从与其环境的交互中收集的观察结果来采取行动，以最大化回报或最小化风险。在这种情况下，强化学习算法(称为代理)使用迭代不断地从其环境中学习。强化学习的一个很好的例子就是计算机达到了超人的状态，在电脑游戏上打败了人类[【3】](https://openai.com/five/)。

机器学习可能会令人眼花缭乱，尤其是它的高级子分支，即深度学习和各种类型的神经网络。无论如何，它是“神奇的”(计算学习理论)[【16】](http://www.learningtheory.org/)，不管公众是否有时在观察其内部工作时有问题。虽然有些人倾向于将深度学习和神经网络与人类大脑的工作方式进行比较，但这两者之间有着本质的区别[[2](https://bdtechtalks.com/2018/10/08/artificial-intelligence-vs-machine-learning/)][【4】](https://www.quora.com/What-is-the-difference-between-Neural-Networks-and-Deep-Learning)[[46](https://www.imaginea.com/sites/deep-learning-human-brain-inspiration-not-imitation/)]。

# 什么是人工智能(AI)？

![](img/ded1c4966ec7421b146c876d3014091a.png)

人工智能堆栈，由卡内基梅隆大学计算机科学学院教授兼院长安德鲁·摩尔解释| Youtube[【14】](https://youtu.be/r-zXI-DltT8)

另一方面，人工智能的范围很广。卡耐基梅隆大学计算机科学学院前院长安德鲁·摩尔(Andrew Moore)说：“人工智能是一门科学和工程，它让计算机以我们认为需要人类智能的方式运行，直到最近。”

这是用一句话来定义人工智能的好方法；然而，它仍然显示了这个领域是多么广阔和模糊。五十年前，国际象棋程序被认为是人工智能的一种形式，因为博弈论和游戏策略是只有人脑才能完成的能力。如今，国际象棋游戏已经变得无趣和过时，因为它是几乎每台电脑操作系统的一部分。所以“直到最近”是随时间而进步的东西[ [36](https://www.youtube.com/watch?v=HH-FPH0vpVE) ]。

CMU 大学助理教授兼研究员扎卡里·利普顿(Zachary Lipton)澄清了大约正确的说法[【7】](http://approximatelycorrect.com/2018/06/05/ai-ml-ai-swirling-nomenclature-slurried-thought/)，人工智能这个术语“是有抱负的，是一个基于人类拥有而机器没有的能力的移动目标。”人工智能还包括我们所知道的相当多的技术进步。机器学习只是其中之一。人工智能以前的工作利用了不同的技术。例如，1997 年击败世界国际象棋冠军的人工智能“深蓝”使用了一种叫做“树搜索算法”[【8】](http://how2examples.com/artificial-intelligence/tree-search)的方法来评估每一轮的数百万步棋[2](https://bdtechtalks.com/2018/10/08/artificial-intelligence-vs-machine-learning/)[37](https://pdfs.semanticscholar.org/211d/7268093b4dfce8201e8da321201c6cd349ef.pdf)[52](https://www.nytimes.com/2017/10/22/technology/artificial-intelligence-experts-salaries.html)[53](http://stanford.edu/~cpiech/cs221/apps/deepBlue.html)。

![](img/1915173594d8df360ace2bd0bf5c117e.png)

[使用深度优先搜索解决八皇后难题的示例|人工智能简介|。how 2 示例](http://how2examples.com/artificial-intelligence/tree-search)

正如我们今天所知，人工智能的象征是 Google Home、Siri 和 Alexa 的人机交互小工具，以及支持网飞、亚马逊和 YouTube 的机器学习视频预测系统。这些技术进步逐渐成为我们日常生活中必不可少的东西。他们是聪明的助手，增强了我们作为人类和专业人士的能力——让我们更有效率。

与机器学习相反，AI 是一个移动的目标[ [51](https://www.nytimes.com/2017/10/22/technology/artificial-intelligence-experts-salaries.html) ]，随着其相关技术进步的进一步发展，其定义也随之变化[【7】](http://approximatelycorrect.com/2018/06/05/ai-ml-ai-swirling-nomenclature-slurried-thought/)。可能，在几十年内，今天的创新人工智能进步应该被认为是乏味的，就像翻盖手机现在对我们来说一样。

# 为什么科技公司倾向于交替使用 AI 和 ML？

![](img/f89962b13e05d6d03416fcbf67b898b1.png)

“…我们想要的是一台能够从经验中学习的机器。”~艾伦·图灵

“人工智能”这个术语是在 1956 年由一群研究人员创造的，其中包括艾伦·纽厄尔和司马贺。此后，艾所在的行业经历了多次波动。在最初的几十年里，围绕这个行业有很多炒作，许多科学家一致认为人类级别的人工智能指日可待。然而，未交付的断言导致了公众对该行业的普遍觉醒，并导致了人工智能的冬天，这一时期对该领域的资金和兴趣大幅下降[[2](https://bdtechtalks.com/2018/10/08/artificial-intelligence-vs-machine-learning/)[[38](https://pha.berkeley.edu/2018/12/01/is-winter-coming-artificial-intelligence-in-healthcare/)][[39](https://en.wikipedia.org/wiki/AI_winter)][[48](https://www.actuaries.digital/2018/09/05/history-of-ai-winters/)]。

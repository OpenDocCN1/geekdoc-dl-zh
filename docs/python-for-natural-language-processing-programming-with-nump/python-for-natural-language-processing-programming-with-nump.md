
# Python 自然语言处理：NumPy、scikit-learn、Keras 和 PyTorch 编程指南


# 认知技术

**主编**
丹尼尔·松塔格，德国人工智能研究中心（DFKI），萨尔布吕肯，萨尔兰州，德国

本系列丛书现已被汤森路透图书引文索引和Scopus收录！

认知技术（CT）系列致力于及时出版高质量的稿件，推动基于人工智能、图像处理与理解、自然语言处理、机器学习和人机交互的认知技术与系统的发展。

它汇集了这一多学科主题所有领域的最新进展，涵盖从理论、算法到各种重要应用。目标读者包括计算机科学、计算机工程、认知科学、电气工程、数据科学及相关领域的研究学生和研究人员，他们寻求一种便捷的方式来追踪认知技术基础、方法论和关键应用的最新发现。

该系列为所有认知技术主题提供了一个出版和交流平台，包括但不限于以下最新示例：

- 交互式机器学习、交互式深度学习、机器教学
- 可解释性（XAI）、透明度、AI的鲁棒性和可信AI
- 知识表示、自动推理、多智能体系统
- 常识建模、基于上下文的解释、混合认知技术
- 以人为中心的设计、社会技术系统、人机交互、认知机器人学
- 小数据集学习、终身学习、元认知与内省
- 智能决策支持系统、预测系统和预警系统
- 特定的交叉主题，如计算可持续性中的CT、商业应用中的CT以及移动机器人系统中的CT

该系列包括专著、入门和高级教材、前沿论文集和手册。此外，它支持开放获取模式出版。

皮埃尔·M·纽格斯

# 第三版前言

自本书上一版以来，许多事情发生了变化。在自然语言处理的所有领域，进展都令人惊叹。最近的文本生成成就甚至引发了超越传统学术圈的媒体兴趣。文本处理已成为更为主流的工业工具，无数公司现在都在某种程度上使用它。因此，有必要对本书进行修订，以适应这一最新发展。

与前两版一样，本书的意图是让读者接触自然语言处理中使用的理论，以及对理解概念至关重要的编程示例。尽管机器学习在前几版中已经存在，但它现在更加突出，并取代了许多早期的文本处理技术。机器学习依赖于我们无法假设读者具备的数学原理。结合处理模块的新方法也出现了，Python成为该领域的主导编程语言。这使得完全重写本书变得更加不可或缺，以替换编程语言，介绍机器学习的数学背景，描述新的架构，并相应地更新所有编程部分。

在各章节中，读者将熟悉新的主题、数学模型以及可供实验的程序。许多新技术建立在文本可用性的基础上。使用Python笔记本，读者将加载小型语料库、格式化文本、通过执行代码片段应用模型、逐步发现理论部分、可能修改代码或参数，并通过用户与机器之间的持续交互来遍历理论和具体问题。我们努力保持所有数据规模和硬件要求合理，以便用户可以在大多数机器上即时或至少快速地看到大多数实验的结果。

所有这些程序都以Python笔记本的形式提供在GitHub仓库中：[https://github.com/pnugues/pnlp](https://github.com/pnugues/pnlp)。我们希望读者会喜欢它们，并且它们能激发修改和改进代码的想法。笔记本是一个奇妙的工具，使得测试假设变得如此简单和引人入胜。理想情况下，它们将激励读者提出新的算法，并希望得到比我们更好的结果。虽然本书旨在作为一本教科书，但与前两版不同，我们没有在章节末尾包含练习，因为我们觉得笔记本本身就是练习。

没有前言是不带致谢的，我想感谢我在本书两版之间指导的博士候选人，感谢我们一起进行的所有富有启发性的讨论和工作；按时间顺序：彼得·埃克斯纳、丹尼斯·梅德韦德、哈坎·琼森和马库斯·克朗。我还要感谢马伊·斯滕马克和约翰·劳瑟·波斯巴克指出最后草稿中的拼写错误或错误，以及再次感谢马库斯对一些程序的建议。

最后说说我自己：2016年8月15日是我生命中不幸的一天，一家装修公司的员工在没有适当警告、信号或确保工作场所安全的情况下，拆除了我办公室的窗户。这导致我内耳受损和严重的耳鸣。这极大地延迟了本版的出版。只有我妻子夏洛特的帮助，以及我的孩子安德烈亚斯和路易丝的关心，才帮助我克服了这种令人发狂的状况。我希望有一天研究能找到治愈它的方法（Wang et al., 2019）。

隆德，瑞典
2024年1月

皮埃尔·M·纽格斯

# 第二版序言

从2006年到2014年，这八年在计算机科学领域是一段非常漫长的时光。我在第一版序言中描述的趋势不仅得到了证实，而且加速发展。为了反映这一点，我对本书中介绍的技术进行了全面修订：我重新设计或更新了所有章节，引入了两个新章节，最值得注意的是，我大幅扩展了使用机器学习技术的部分。为了腾出空间，我删除了一些较不重要的算法。这使我得以将本书的篇幅控制在约700页。程序和配套幻灯片可从本书网站 http://ilppp.cs.lth.se/ 获取。

本书对应于隆德大学开设的一门自然语言处理课程。我感谢所有选修这门课程的学生，他们通过评论和提问帮助我完成了这本新书的编写。好奇的读者可以访问课程网站 http://cs.lth.se/EDAN20/，了解我们如何在教学环境中使用本书。

我要感谢第一版的众多读者，他们给予了我反馈或指出了错误；感谢第一版和第二版的匿名文字编辑；感谢 Richard Johansson 和 Michael Covington 的建议；也感谢我在此期间指导的博士生 Peter Exner 的热情。特别感谢 Springer 出版社的编辑 Ronan Nugent，感谢他细致的审阅和文字编辑，以及他在风格和内容方面给予的建议。

这篇序言若不提及那些已经离世的人，便不算完整——我的姑妈 Madeleine 和我的父亲 Pierre。没有一天我不在想念你们。

隆德，瑞典
2014年4月

Pierre M. Nugues

# 第一版序言

在过去的20年里，自然语言处理和计算语言学已经相当成熟。这一进展主要得益于文本和语音数据的爆炸式增长，以及自动处理这些数据的需求。可用数据的急剧增长催生了新概念和新方法的设计或改进，使其能够从少数实验室原型扩展到数十亿人使用的成熟应用。与此同时，机器的速度和容量也提升了一个数量级，使我们能够在合理的时间内处理千兆字节的数据和数十亿个单词，以前所未有的方式训练、测试、再训练和再测试算法。尽管完全专注于语言处理的系统仍然稀少，但现在已有大量应用在某种程度上嵌入了语言处理技术。

行业趋势以及用户对能够处理文本数据的信息系统的需求，使得语言处理成为许多计算机科学学生的新要求。这使得教科书的读者群从主要是研究人员或研究生，转向更广泛的公众，从专家阅读转向实用主义和应用编程。然而，自然语言处理技术并非完全稳定。它们包含从成熟常规到快速变化的混合体。这使得新书的出版既是一个机遇，也是一个挑战。

本书试图迎接这一挑战，并找到恰当的平衡。它采用实践导向的方法。一个基本观察是，许多学生难以从用伪代码描述的算法过渡到可运行的程序。我尽力弥合这一差距，为学生提供程序和现成的解决方案。本书包含读者可以学习、运行、修改并再次运行的真实代码。我选择用两种语言编写示例，以便算法易于理解和编码：Perl 和 Prolog。

自然语言处理近期改进的主要驱动力之一是文本资源和标注数据的增加。互联网和持续不断的数字化带来的海量文本，促使许多从业者从理论导向的“扶手椅语言学家”转变为狂热的经验主义者。本书也尽力关注这一趋势，强调语料库、标注和标注语料库的重要性。它还试图超越仅限英语的范畴，展示另外两种语言的示例，即法语和德语。

本书是为一个季度或学期的课程设计和编写的。在隆德，我曾在 EDA171 课程中使用它，当时它还是讲义的形式。它有一个配套网站，提供幻灯片、程序、勘误、额外章节和互联网链接：[http://www.cs.lth.se/~pierre/ilppp/](http://www.cs.lth.se/~pierre/ilppp/)。所有计算机程序都应使用 Perl（可从 [www.perl.com](http://www.perl.com) 获取）或 Prolog 运行。尽管我只用 [www.swi-prolog.org](http://www.swi-prolog.org) 提供的 SWI Prolog 测试过这些程序，但任何符合 ISO 参考标准的 Prolog 都应该适用。

在过去10年里，许多人帮助我逐步完成了这本书。我深深感谢我的同事以及我在卡昂、诺丁汉、斯塔福德、康斯坦茨和现在隆德课堂上的学生们。没有他们，这本书就不可能存在。我特别要感谢我指导过的博士生，按时间顺序是：Pierre-Olivier El Guedj、Christophe Godéreaux、Dominique Dutoit 和 Richard Johansson。

最后，我的致谢若不提及我最珍视、赋予我生命意义的人们，便不算完整：我的妻子 Charlotte，以及我的孩子 Andreas 和 Louise。

隆德，瑞典
2006年1月

Pierre M. Nugues


## 第1章
语言处理概述

![](img/39cfff310d50245d61f3d39d37c665c1_24_0.png)

> Γνῶθι σεαυτόν
> ‘认识你自己’
> 德尔斐阿波罗神庙入口铭文

语言是人类认知能力的体现。我们每天通过听和说，或读和写，在对话中使用它。它可能是我们首选的交流和互动方式。如此难以企及，以至于建模、复制和机械化这种人类能力，自计算机科学诞生之初就一直是一个梦想。理想情况下，自然语言处理将使计算机能够理解文本或语音，并据此与人类进行交互。

自动理解或翻译文本，以及与人工智能对话助手交谈，是巨大的技术挑战。然而，尽管尚未达到完美，但每天都在一步步接近。即使我们错过了斯坦利·库布里克在2001年对会说话的电子生物的预测，语言处理和理解技术已经取得了从非常有前景到近乎完美的成果。对这些技术的描述是本书的主题。

### 1.1 语言处理的应用

语言处理或许通过描述要达到的结果比通过技术的分析定义更容易理解。理想情况下，语言处理将使计算机能够分析大量文本并理解它们；以书面或口头方式与我们交流；无论通过键盘还是语音输入，都能捕捉我们的话语

### 1.2 评估应用

与其他计算机程序不同，语言处理技术的结果很少能达到100%的成功率。它们的性能仅以统计术语来评估。当语言处理技术在一定的精确度以上运行，并且成本可接受时，它们就变得成熟且可用。

我们列出的所有应用都取得了快速进展。然而，由于评估指标和条件可能不同，有时很难准确量化。这促使了多个评估网站和基准测试套件的创建，在这些平台上，给定一个任务，用户可以上传他们的结果，并立即使用统一的指标看到他们的分数。著名的评估基准包括用于文本分类的GLUE（Wang et al. 2018），用于问答的SQuAD（Rajpurkar et al. 2016, 2018），以及用于通用机器学习的Kaggle<sup>1</sup>。

竞争者通常在一个排行榜上展示，该排行榜有时每天都在变化。这使得跟踪最新技术变得困难，因为它可能在一夜之间发生变化；我们转而参考这些网站。其他更传统的评估包括机器翻译研讨会（WMT）和自然语言学习会议（CoNLL）的共享任务。

<sup>1</sup> https://www.kaggle.com/competitions.

### 1.3 为什么语音和语言处理如此困难

到目前为止，对于我们提到的应用，机器获得的结果与人类的表现相比非常出色。然而，在大多数层面上，语言处理很少能达到100%的理想分数。在经常阻碍机器达到这一数字的障碍中，有两个在任何层面上都会反复出现：歧义和缺乏完美的模型。

#### 1.3.1 歧义

歧义是语言处理中的一个主要障碍，它可能是最重要的障碍。尽管作为人类，我们大多数时候没有意识到它，但歧义在语言中无处不在，并困扰着自动分析的任何阶段。McMahon和Smith（1996）用句子

The boys eat the sandwiches.

生动地说明了语音识别中的歧义。

使用国际音标（IPA）符号，这句话的完美音位转录将是：

[ˈðɔɪz ˈɔɪrˈiːt ˈðɔs ˈændwɪdʒɪz]，

这显示了在单词解码阶段有八种其他可能的读法：

- The boy seat the sandwiches.
- The boy seat this and which is.
- The boys eat this and which is.
- The buoys eat the sandwiches.
- The buoys eat this and which is.
- The boys eat the sand which is.
- The buoys seat this and which is.

这包括奇怪的句子

The buoys eat the sand which is.

历史上，解决歧义的一种方法是结合词汇、句法和语义技术。在McMahon和Smith给出的例子中，八种可能的解释中有五种是不合语法的。这些用星号标记。进一步的句法分析可以丢弃它们。文本——语料库——可以捕捉语法和语义模式，以及常识。不太可能的替代方案<boys eat sand>和<buoys eat sand>在语料库中极不可能出现，现代语言模型会将它们排除。

#### 1.3.2 模型及其实施

自然语言处理通常从选择或开发一个形式化模型及其算法实现开始。在任何科学学科中，好的模型都很难设计。语言尤其如此。语言与人类的思想和理解紧密相连，在某些情况下，这些模型还涉及对人类心智的研究。这在一定程度上说明了语言描述和表示的复杂性。

NLP领域见证了许多理论和模型的出现。不幸的是，其中很少有足够精细的模型能够有效地涵盖和描述语言。一些模型也具有误导性。这在一定程度上解释了早期语言处理尝试的失败。此外，许多当前或潜在的模型需要巨大的计算能力。能够支持其在大规模语料库上实施的处理器和存储，直到最近才广泛可用。

然而，在过去的二十年里，模型已经成熟，数据变得可用，计算能力也变得廉价。尽管模型和实现很少是完美的，但它们现在使我们能够获得几年前无法想象的卓越结果。大多数模型使用一套有限的技术，这些技术涉及概率论、统计学和机器学习，我们将在本书中探讨。

### 1.4 我们将涵盖的领域

在本书中，我们将涵盖最近的模型和架构，这些模型和架构在自然语言处理的近期进展中发挥了重要作用。每一章都致力于一个特定的主题，我们将将其与应用程序联系起来，并用Python程序进行说明。由于交互对于分析算法或代码的行为至关重要，所有程序都以笔记本的形式提供，读者可以在其中运行不同的部分、修改它们、查看结果，并最终理解它们。

本书不要求对Python有深入的了解。第2章《Python之旅》介绍了这门语言，特别针对文本处理。这将使我们能够接触到实现算法所需的所有数据结构和编程构造。

大量的文本集合构成了自然语言处理的原材料。第3章《语料库处理工具》作为Python介绍的后续，

本章介绍正则表达式，这是一种简单高效的文本处理工具。我们将学习如何在Python中使用正则表达式匹配文本模式并进行转换。本章还将回顾近似字符串匹配的技术。

互联网是多语言的，不同语言使用不同的文字系统。第4章*编码与标注方案*介绍了Unicode——一种编码几乎所有现有字符的标准，以及Unicode正则表达式。编码后，大多数文本不仅包含字符序列，还以标记形式嵌入结构。本章概述了这些标记以及从互联网收集语料库并解析其标记的基础技术。

机器学习是本书使用的主要技术。第5章*Python数值计算*介绍了NumPy数组和PyTorch张量——Python中表示和处理数值数据的基础结构。本章还回顾了向量和矩阵的数学运算及其Python实现方法。

第6章*信息论与机器学习主题*探讨信息论的基本概念，如熵和困惑度。我们将运用这些概念、一个小数据集和scikit-learn机器学习工具包，创建第一个基于决策树的分类器。

逻辑回归是一种线性分类技术，也是许多机器学习系统的基础组件。第7章*线性与逻辑回归*介绍了逻辑回归以及梯度下降——一种将逻辑回归模型参数拟合到数据集的技术。我们将再次使用scikit-learn训练逻辑回归分类器，通过字符计数判断文本语言。

逻辑回归是有效但基础的技术。第8章*神经网络*描述了如何通过堆叠更多层和函数来扩展它，构建前馈神经网络。本章还介绍了反向传播算法——一种将梯度下降应用于多层网络的技术。我们将使用Keras和PyTorch训练新的神经网络来分类文本。

在前面的章节中，我们没有使用“词”的概念。第9章*词频统计与索引*介绍了如何使用正则表达式或分类器将文本分割为词和句子，解释了如何统计文本词频并为文本集合建立词索引。最后概述了使用词频向量的文档表示方法，并在新的PyTorch模型中应用该表示进行文本分类。

基于前一章的词频统计，第10章*词序列*引入了词序列、N元语法和语言模型。通过程序演示如何推导序列概率并平滑分布，最终使用这些概率自动生成文本序列。

在前两章中，我们将词表示为字符串或布尔向量。第11章*稠密向量表示*介绍了将词转换为相对较小的数值向量（即稠密表示）的技术。我们特别探讨了主成分分析以及神经网络替代方案GloVe和CBOW。本章包含实践这些技术的程序，以及使用稠密表示替代词或字符输入的新分类器。

本书重点在于机器学习技术。第12章*词性、词类与形态学*暂时跳出该领域，介绍如何用传统语法概念分析词汇。它引入了词类概念——即具有相似句法或语义属性的词所属的语言范畴，介绍了主要标注标准以及通过形态分析将词分解为句法或语义元素的方法。

基于语素分解，第13章*子词分割*描述了纯统计方法。这些方法利用字符对计数和语言模型，从大型语料库中推导有限的子词词汇表。本章包含实现字节对编码、WordPiece和单语子词算法的程序。

第14章*词性与序列标注*介绍了多种神经网络架构，用于为文本中的词标注词性。从前馈网络开始，我们将在标注数据集上训练模型并应用于文本；接着探讨更适合句子序列特性的循环网络。每种架构都配有程序示例。应用方面，我们将进行词性标注，以及识别句子中的人名、国名或组织名。

继前馈网络和循环网络之后，Transformer架构是第三种网络类型。第15章*自注意力与Transformer*从注意力核心概念入手剖析Transformer架构，通过PyTorch小程序展示其构建模块供读者实验。本章最后实现了基于Transformer编码器的序列标注和分类器。

Transformer具有存储海量信息的能力。第16章*预训练编码器：BERT语言模型*描述了如何在超大规模原始语料库上预训练Transformer编码器，通过词关联调整参数。随后介绍了如何微调参数以应用于分类、序列标注和问答等任务。

Transformer最初由编码器和解码器两部分组成。第17章*序列到序列架构：编码器-解码器与解码器*描述了这种完整结构，并通过PyTorch机器翻译程序进行具体演示。为保证可行性，我们用字符替代词输入，使读者能在普通笔记本电脑上训练模型。尽管结构简单，却能产生令人惊喜的效果。本章最后单独介绍解码器及其在文本生成、对话和问答中的应用。

### 1.5 延伸阅读

互联网已成为教学和技术参考的主要来源：在线课程、数字图书馆、通用参考资源、语料库和软件资源，以及各类注册库和门户网站。维基百科包含机器学习和自然语言处理中使用的概念与理论的定义和综述文章。

许多程序以开源形式提供，涵盖语音合成与识别、语言模型、形态分析、句法分析、Transformer等。spaCy库²是Python的开源自然语言处理工具包，包含许多训练和应用模型的组件。自然语言工具包（NLTK）³是另一套宝贵的开源Python程序、数据集和教程，配套书籍为Bird等人（2009）所著的《Python自然语言处理》。在机器学习方面，scikit-learn工具包⁴（Pedregosa等人，2011）是一套易于使用的通用机器学习算法集，拥有优秀的文档和教程。

这三个工具包（spaCy、NLTK和scikit-learn）的源代码均可在GitHub获取，值得至少部分阅读。通过阅读代码，可以了解程序设计思路、文件结构和最佳编码实践。除这些工具包外，GitHub拥有海量开源代码，当需要理解算法或模型时，搜索GitHub可能帮你找到珍贵资源。

由于该领域持续发展，阅读科学论文对跟踪变化至关重要。ACL文库⁵是重要的起点，它收录了ACL主办的期刊和会议论文，这些论文经过同行评审，通常具有可靠性。

与几年前科学出版的关键区别在于传播速度和持续基准测试的出现。许多作者在取得新发现或超越特定应用领域最新成果时，会立即发表论文并稍后提交会议。arXiv⁶是此类论文的主要开放获取库。

² https://spacy.io/.
³ https://www.nltk.org/.
⁴ https://scikit-learn.org/.
⁵ https://aclanthology.org/.
⁶ https://arxiv.org/.

## 第二章
Python 导览

> 学至于行之而止矣
> 知之不若行之
> 见之不若知之
> 闻之不若见之
> 不闻不若闻之

这句中国古训有时被归于荀子，英文中通常简译为：
*我听到了，我忘记了；我看到了，我记住了；我做了，我理解了。*

### 2.1 为什么选择 Python？

Python 已成为最流行的脚本语言。Perl、Ruby 或 Lua 也具有类似的特性和目标，拥有活跃的开发者社区，并在特定领域有所应用。然而，它们都无法与 Python 的普及性和通用性相提并论。Python 严谨的设计、简洁的语法、易用性以及海量的可用库，使其成为近 70% 美国大学用于教授计算机科学的首选语言（Guo 2014）。这使得 Python 在自然语言处理领域成为不可或缺的工具。

在本书的早期版本中，我们使用了 Perl，因为它具有丰富的正则表达式和 Unicode 支持；这些特性至今仍无出其右。后来 Python 也采纳了这些特性，使得 Perl 在这些领域的领先优势不再那么显著。而 Python 所传达的编程风格，既简约又优雅，最终占据了上风。本章旨在为具备一定编程知识的读者快速介绍 Python 的语法。

© 作者，经 Springer Nature Switzerland AG 2024 独家许可
P. M. Nugues, *Python for Natural Language Processing*, Cognitive Technologies,
https://doi.org/10.1007/978-3-031-57549-5_2

Python 有两个主要版本：Python 2 和 Python 3。在本书中，我们只使用 Python 3，因为 Python 2 对 Unicode 的支持不够完善。此外，对于一个问题，通常有多种解决方法。在各种可能的代码结构中，有些更符合 Python 的精神。van Rossum 等人（2013）撰写了一份关于 Pythonic 编码风格的指南，我们在本书中尽量遵循该指南。

### 2.2 读取、求值、打印循环

安装完成后，我们可以从终端或集成开发环境（IDE）启动 Python。Python 使用一个循环来读取用户的语句、求值并打印结果（REPL）。Python 使用一个提示符 `>>>` 来表示它已准备好接受命令。下面是一个示例，我们创建变量并为其赋值（数字和字符串），然后执行一些算术运算：

```
$ python
>>> a = 1  # We create variable a and assign it with 1
>>> b = 2  # We create b and assign it with 2
>>> b + 1  # We add 1 to b
3  # And Python returns the result
>>> c = a / (b + 1)  # We carry out a computation and assign it to c
>>> c  # We print c
0.3333333333333333
>>> text = 'Result:'  # We create text and assign it with a string
>>> print(text, c)  # And we print both text and c
Result: 0.3333333333333333
>>> quit()
$
```

我们也可以将这些语句写入一个文件，例如 **first.py**：

```
# A first program
a = 1
b = 2
c = a / (b + 1)
text = 'Result:'
print(text, c)
```

然后通过输入以下命令来执行它：

```
$ python first.py
Result: 0.3333333333333333
```

### 2.3 入门程序

与所有结构化语言一样，Python 程序由代码块组成，即连续的语句体与控制语句。在 Python 中，这些代码块通过相同的缩进来定义：我们通过在上一行的基础上增加四个空格的缩进来创建一个新代码块。当代码块结束时，我们减少相同数量的空格来表示结束。

下面的程序使用一个循环来打印列表中的数字。循环以 **for** 和 **in** 语句开始，并以冒号结束。在此语句之后，我们增加四个空格的缩进来定义循环体：即该循环执行的语句。当代码块结束时，我们取消缩进：

```
for i in [1, 2, 3, 4, 5, 6]:
    print(i)
print('Done')
```

下一个程序引入了 **if** 和 **else** 语句（同样以冒号结束）以及取模运算符 `%`，用于打印奇数和偶数：

```
for i in [1, 2, 3, 4, 5, 6]:
    if i % 2 == 0:
        print('Even:', i)
    else:
        print('Odd:', i)
print('Done')
```

图 2.1 展示了 Python 中的常用运算符。

### 2.4 字符串

Python 中的字符串是用匹配的单引号、双引号或三引号括起来的字符或符号序列，例如 'my string'、"my string" 和 """my string"""。我们使用三引号来创建跨越多行的字符串，例如：

```
iliad_opening = """Sing, O goddess, the anger of Achilles son of
Peleus, that brought countless ills upon the Achaeans."""
```

其中字符串被存储在变量 **iliad_opening** 中。

在上面的例子中，字符串在 *of* 和 *Peleus* 之间包含了一个换行符 '\n' 来断行。相反，如果我们想保留空白字符，只是让文本换行以适应我们的文本编辑器，我们将使用反斜杠续行符 `\`，如下所示：

```
python
iliad_opening2 = 'Sing, O goddess, the anger of Achilles son of \nPeus, that brought countless ills upon the Achaeans.'
```

其中换行符被忽略，`iliad_opening2` 等同于单行字符串。之后我们可以使用任何类型的引号。

#### 2.4.1 字符串索引

我们使用方括号中的索引来访问字符串中的字符，索引从 0 开始：

```
python
alphabet = 'abcdefghijklmnopqrstuvwxyz'
alphabet[0]          # 'a'
alphabet[1]          # 'b'
alphabet[25]         # 'z'
```

我们可以使用负索引，它从字符串的末尾开始计数：

```
python
alphabet[-1]         # the last character of a string: 'z'
alphabet[-2]         # the second last: 'y'
alphabet[-26]        # 'a'
```

超出字符串范围的索引，例如 `alphabet[27]`，将引发索引错误。

字符串的长度由 `len()` 函数给出：

```
python
len(alphabet)        # 26
```

这个长度没有限制；只要我们的机器有足够的内存，我们就可以使用字符串来存储整个语料库。

一旦创建，字符串就是不可变的，我们不能更改其内容：

```
alphabet[0] = 'b'    # throws an error
```

#### 2.4.2 字符串操作和函数

字符串附带一组内置运算符和函数。我们使用 `+` 和 `*` 来连接和重复字符串，例如：

```
'abc' + 'def'    # 'abcdef'
'abc' * 3        # 'abcabcabc'
```

`join()` 函数是 `+` 的一种替代方式。它通过一个字符串调用，并以一个列表作为参数：`str.join(list)`。它将列表的元素与调用字符串（可能为空）连接起来，调用字符串位于元素之间：

```
''.join(['abc', 'def', 'ghi'])   # equivalent to a +:
                                # 'abcdefghi'
' '.join(['abc', 'def', 'ghi'])  # places a space between the
                                # elements: 'abc def ghi'
', '.join(['abc', 'def', 'ghi']) # 'abc, def, ghi'
```

我们使用 `str.upper()` 将字符串设置为大写，使用 `str.lower()` 设置为小写：

```
accented_e = 'ééééé'
accented_e.upper()    # 'ÉÉÉÉÉ'
accented_E = 'ÉÉÉÉÉ'
accented_E.lower()    # 'ééééé'
```

我们使用 `str.find()` 和 `str.replace()` 在字符串中搜索和替换子字符串。`str.find()` 返回子字符串第一次出现的索引，如果未找到则返回 -1，而 `replace()` 替换所有出现的子字符串并返回一个新字符串：

```
alphabet.find('def')          # 3
alphabet.find('é')            # -1
alphabet.replace('abc', 'αβγ') # 'αβγdefghijklmnopqrstuvwxyz'
```

我们可以使用 `for in` 循环遍历字符串的字符，并提取所有元音字母，例如：

```
text_vowels = ''
for c in iliad_opening:
    if c in 'aeiou':
        text_vowels = text_vowels + c
print(text_vowels)  # 'ioeeaeoieoeeeuaououeiouoeaea'
```

| 类别 | 运算符 | 描述 |
| :--- | :--- | :--- |
| **一元运算符** | `not` | 逻辑非 |
| | `~` | 按位取反 |
| | `+` 和 `-` | 算术正号和负号 |
| **算术运算符** | `*`, `/`, `**` | 乘法、除法和幂运算 |
| | `//` 和 `%` | 整除和取模 |
| | `+` 和 `-` | 加法和减法 |
| **字符串运算符** | `+` | 字符串连接 |
| **比较运算符** | `>` 和 `<` | 大于和小于 |
| | `>=` 和 `<=` | 大于等于和小于等于 |
| | `==` 和 `!=` | 等于和不等于 |
| **逻辑运算符** | `and` | 逻辑与 |
| | `or` | 逻辑或 |
| **移位运算符** | `<<` 和 `>>` | 左移和右移 |
| **按位运算符** | `&`, `|`, `^` | 按位与、或、异或 |

图 2.1 主要 Python 运算符总结

### 2.4 字符串

我们可以将语句：

```
text_vowels = text_vowels + c
```

简写为：

```
text_vowels += c
```

所有算术运算符（-=、*=、/=、**= 和 %=）也适用此简写。

#### 2.4.3 切片

我们可以使用**切片**提取字符串的子串：切片是由起始索引和结束索引定义的范围 `[start:end]`，切片将包含从索引 **start** 到索引 **end** – 1 的所有字符：

```
alphabet[0:3]    # alphabet 的前三个字母：'abc'
alphabet[:3]      # 等同于 alphabet[0:3]
alphabet[3:6]     # 从索引 3 到索引 5 的子串：'def'
alphabet[-3:]     # alphabet 的最后三个字母：'xyz'
alphabet[10:-10]  # 'klmnop'
alphabet[:]       # 所有字母：'a...z'
```

由于结束索引不包含在切片中，

```
alphabet[:i] + alphabet[i:]
```

无论 `i` 的值是多少，结果始终等于原始字符串。

除了起始和结束索引，我们还可以使用语法 `[start:end:step]` 添加步长。步长为 2 时，我们提取每隔一个字母：

```
alphabet[0::2]   # acegikmoqzuwy
```

#### 2.4.4 特殊字符

Python 会按字面意思解释字符串中的字符，引号和反斜杠除外。为了创建包含这两个字符的字符串，Python 定义了两个*转义序列*：`\'` 表示引号，`\` 表示反斜杠，例如：

```
'Python\'s strings'   # "Python's strings"
```

此表达式创建字符串 *Python's strings*；反斜杠转义字符告诉 Python 按字面意思读取引号，而不是将其解释为字符串结束分隔符。

表 2.1 Python 中的转义序列

| 序列 | 描述 | 序列 | 描述 |
| :--- | :--- | :--- | :--- |
| \t | 制表符 | \100 | 八进制 ASCII，三位数字，此处为 @ |
| \n | 换行符 | \x40 | 十六进制 ASCII，两位数字，此处为 @ |
| \r | 回车符 | \N{COMMERCIAL AT} | Unicode 名称，此处为 @ |
| \f | 换页符 | \u0152 | Unicode 码位，16 位，此处为 Œ |
| \b | 退格符 | \U00000152 | Unicode 码位，32 位，此处为 Œ |
| \a | 响铃符 | | |
| \' | 单引号 | | |
| " | 双引号 | | |
| \ | 反斜杠 | | |

我们也可以在双引号分隔的字符串内使用字面单引号，例如：

```
"Python's strings"    # "Python's strings"
```

Python 会解释某些反斜杠序列，如 `\n` 或 `\t`。例如，`\n` 被解释为换行符，`\t` 被解释为制表符。表 2.1 列出了转义序列及其含义。

表 2.1 的右列列出了使用 ASCII 和 Unicode 标准表示字符的数值表示。`\N{name}`、`\uxxxx` 和 `\Uxxxxxxxx` 序列使我们能够通过 Unicode 名称（分别为 `\N{LATIN CAPITAL LETTER O WITH DIAERESIS}` 和 `\N{LATIN CAPITAL LIGATURE OE}`）或码位（`\u00D6` 和 `\u0152`）来指定任何字符，如 Ö 和 Œ。我们将在第 4 章 *编码与注解方案* 中回顾 ASCII 和 Unicode 方案。我们还可以使用 `\ooo` 八进制和 `\xhh` 十六进制序列：

```
'\N{COMMERCIAL AT}'    # '@'
'\x40'                 # '@'
'\100'                 # '@'
'\u0152'                # 'Œ'
```

如果我们想将反斜杠视为普通字符，可以在字符串前添加 `r` 前缀（原始字符串），例如：

```
r'\N{COMMERCIAL AT}'    # '\N{COMMERCIAL AT}'
r'\x40'                 # '\x40'
r'\100'                 # '\100'
r'\u0152'                # '\u0152'
```

这些原始字符串对于编写正则表达式很有用；参见第 3.4 节。

#### 2.4.5 格式化字符串

Python 可以在字符串中插入变量。此过程称为格式化，使用 `str.format()` 函数。变量在字符串中的位置由花括号 `{}` 指定，它们将按 `format()` 中参数的相同顺序被替换，例如：

```
begin = 'my'
'{} string {}'.format(begin, 'is empty')
# 'my string is empty'
```

`format()` 有许多选项，例如通过索引重新排序参数：

```
begin = 'my'
'{1} string {0}'.format('is empty', begin)
# 'my string is empty'
```

如果输入字符串包含花括号，我们通过加倍来转义它们：`{{` 表示字面 `{`，`}}` 表示 `}`。

### 2.5 数据标识与类型

Python 使用对象来建模数据。这意味着我们到目前为止使用的所有变量都引用对象。每个 Python 对象都有一个标识、一个值和一个类型来对其进行分类。标识是一个在运行时创建对象时分配给对象的唯一数字，因此没有歧义。类型定义了我们可以对该对象应用哪些操作。

我们使用 `id()` 函数返回对象标识，使用 `type()` 返回其类型。12 的值、标识和类型分别是：

```
12              # 12
id(12)          # 140390267284112
type(12)        # <class 'int'>
```

当我们将对象赋值给 `a`（或将 Python 对象 12 赋予名称 `a`）时，我们得到相同的标识：

```
a = 12
id(a)           # 140390267284112
type(a)         # <class 'int'>
```

标识值是唯一的，但它将取决于程序运行的机器。

除了整数 `int`，基本类型还包括：

- 浮点数 `float`。
- 布尔类型 `bool`，其值为 `True` 和 `False`；
- None 类型，其唯一成员为 **None** 值，等同于 C 或 Java 中的 null；

一些示例：

```
type(12.0)          # <class 'float'>
type(True)          # <class 'bool'>
type(1 < 2)         # <class 'bool'>
type(None)          # <class 'NoneType'>
```

我们还看到了由 Unicode 字符序列组成的 **str** 字符串数据类型：

```
id('12')             # 140388663362928
type('12')           # <class 'str'>

alphabet             # 'abcdefghijklmnopqrstuvwxyz'
id(alphabet)         # 140389733251552
type(alphabet)       # <class 'str'>
```

Python 支持使用类型名称作为函数（如 **int()** 或 **str()**）进行类型转换。当转换不可能时，Python 会抛出错误：

```
int('12')            # 12
str(12)              # '12'
int('12.0')          # ValueError
int(alphabet)        # ValueError
int(True)            # 1
int(False)           # 0
bool(7)              # True
bool(0)              # False
bool(None)           # False
```

与其他编程语言一样，布尔值 **True** 和 **False** 在其他类型中有同义词：

**False：** int: 0, float: 0.0, 在 none 类型中, None。空数据结构通常是 False 的同义词，如空字符串 (str) '' 和空列表 []。

**True：** 其他所有值。

### 2.6 数据结构

#### 2.6.1 列表

Python 中的列表是可以容纳任意数量、任意类型元素的数据结构。与字符串类似，每个元素都有一个位置，我们可以使用位置索引读取数据。我们也可以将数据写入特定索引，当元素被追加、插入或删除时，列表会自动增长或收缩。Python 无需程序员干预即可管理内存。

以下是一些列表示例：

```
list1 = []           # 一个空列表
list1 = list()       # 创建空列表的另一种方式
list2 = [1, 2, 3]    # 包含 1、2 和 3 的列表
```

及其 Python 类型：

```
type(list2)          # <class 'list'>
```

读取或写入列表某个位置的值是通过其索引（从 0 开始）在方括号中完成的。如果读取或赋值给一个不存在的位置，Python 会返回索引错误：

```
list2[1]             # 2
list2[1] = 8
list2                # [1, 8, 3]
list2[4]             # 索引错误
```

列表可以包含不同类型的元素：

```
var1 = 3.14
var2 = 'my string'
list3 = [1, var1, 'Prolog', var2]
list3                # [1, 3.14, 'Prolog', 'my string']
```

与字符串一样，我们可以使用切片从列表中提取子列表。语法相同，但与字符串不同的是，我们也可以将列表赋值给切片：

```
list3[1:3]           # [3.14, 'Prolog']
list3[1:3] = [2.72, 'Perl', 'Python']
list3                # [1, 2.72, 'Perl', 'Python', 'my string']
```

我们可以创建列表的列表：

```
list4 = [list2, list3]
    # [[1, 8, 3], [1, 2.72, 'Perl', 'Python', 'my string']]
```

其中我们通过方括号中的一系列索引访问内部列表的元素：

```
list4[0][1]          # 8
list4[1][3]          # 'Python'
```

我们也可以将整个列表赋值给一个变量，或将列表赋值给变量列表，例如：

```
list5 = list2
[v1, v2, v3] = list5
```

其中 `list5` 和 `list2` 引用同一个列表，而 `v1`、`v2`、`v3` 分别包含 1、8 和 3。

#### 2.6.2 列表复制

语句 `list5 = list2` 创建了一个与 `list2` 指向同一列表的变量。实际上，`list5` 和 `list2` 是同一对象的两个名称。要创建一个列表的新浅拷贝，我们需要使用 `list.copy()`。例如

```
list6 = list2.copy()
```

创建了一个与 `list2` 初始内容相同的新列表。
我们可以通过这个简单的例子来理解 `copy()` 的工作原理：

```
list2                # [1, 8, 3]
list5                # [1, 8, 3] 与 list2 相同
id(list2)            # 140388791294656
id(list5)            # 140388791294656 与 list2 相同

list6 = list2.copy() # [1, 8, 3] 使用 list2 的内容初始化
id(list6)            # 140389740778688 新的标识
```

此时，`list2` 和 `list6` 仅仅是相等，而 `list2` 和 `list5` 是同一对象。我们使用 `==` 检查相等性，使用 `is` 检查同一性：

```
list2 == list5        # True
list2 == list6        # True

list2 is list5        # True
list2 is list6        # False
```

在后续影响 `list2` 的操作中，`list6` 将完全独立：

```
list2[1] = 2          # [1, 2, 3]

list2                 # [1, 2, 3]
list5                 # [1, 2, 3] 与 list2 相同
list6                 # [1, 8, 3] 独立的列表
```

请注意，`copy()` 不会复制列表的内部对象，只复制标识：

```
id(list2)             # 140388791294656
id(list4.copy()[0])   # 140388791294656
```

这意味着如果我们修改 `list2` 的内容，`list4` 的浅拷贝也会随之改变。
要创建一个列表的深拷贝，或递归拷贝，我们需要使用 `copy.deepcopy()`：

```
import copy

id(copy.deepcopy(list4)[0])  # 140460465905280
```

现在深拷贝与原始对象完全独立，`list4` 的第一个元素不再与 `list2` 相关。

#### 2.6.3 内置列表操作和函数

列表具有内置的运算符和函数。与字符串类似，我们可以使用 + 和 * 运算符来连接和重复列表：

```
list2                    # [1, 2, 3]
list3[:-1]               # [1, 2.72, 'Perl', 'Python']
[1, 2, 3] + ['a', 'b']   # [1, 2, 3, 'a', 'b']
list2[:2] + list3[2:-1]  # [1, 2, 'Perl', 'Python']
list2 * 2                # [1, 2, 3, 1, 2, 3]
[0.0] * 4                # 初始化一个包含四个 0.0 的列表
                         # [0.0, 0.0, 0.0, 0.0]
```

除了运算符，列表还包含以下函数：

- `list.extend(elements)` 用作为参数传递的 `elements` 的元素扩展列表；
- `list.append(element)` 将 `element` 追加到列表末尾；
- `list.insert(idx, element)` 在索引 `idx` 处插入 `element`；
- `list.remove(value)` 移除第一个出现的 `value`；
- `list.pop(i)`，移除索引 `i` 处的元素并返回其值；如果没有索引，`list.pop()` 取列表中的最后一个元素；
- `del list[i]`，一个同样移除索引 `i` 处元素的语句。此外，`del` 可以移除切片、清空整个列表或删除 `list` 变量；
- `len()`，一个返回 `list` 长度的函数；
- `list.sort()` 对列表进行排序；
- `sorted()` 一个返回排序后列表的函数。

几个例子：

```
list2                    # [1, 2, 3]
len(list2)               # 3
list2.extend([4, 5])     # [1, 2, 3, 4, 5]
list2.append(6)          # [1, 2, 3, 4, 5, 6]
list2.append([7, 8])     # [1, 2, 3, 4, 5, 6, [7, 8]]
list2.pop(-1)            # [1, 2, 3, 4, 5, 6]
list2.remove(1)          # [2, 3, 4, 5, 6]
list2.insert(0, 'a')     # ['a', 2, 3, 4, 5, 6]
```

要了解与某个类型相关的所有函数，我们可以使用 `dir()`，例如：

```
dir(list)
```

或

```
dir(str)
```

要获取关于特定类型或函数的帮助，我们可以使用 `help`，例如：

```
help(list)
```

和

```
help(list.append)
```

或阅读在线文档。

#### 2.6.4 元组

元组是用括号括起来的序列。它们与列表非常相似，只是它们是不可变的。一旦创建，我们使用与列表相同的表示法来访问元组的元素，包括切片。

```
tuple1 = ()          # 一个空元组
tuple1 = tuple()     # 创建空元组的另一种方式
tuple2 = (1, 2, 3, 4)
tuple2[3]             # 4
tuple2[1:4]           # (2, 3, 4)
tuple2[3] = 8         # 类型错误：元组是不可变的
```

括号括起一个项目可能会产生歧义，例如 (1)，因为它已经表示一个算术表达式。这就是为什么单元素元组需要一个尾随逗号：

```
type((1))    # <class 'int'>
             # 对应于整数 1 的算术表达式
type((1,))   # <class 'tuple'>
             # 由一个项目组成的元组：整数 1
```

我们可以将列表转换为元组，将元组转换为列表：

```
list7 = ['a', 'b', 'c']
tuple3 = tuple(list7) # 转换为元组：('a', 'b', 'c')
type(tuple3)          # <class 'tuple'>
list8 = list(tuple2)  # [1, 2, 3, 4]
tuple([1])            # (1,)
                      # 转换为单元素元组
list((1,))            # [1]
                      # 转换为单元素列表
```

元组可以包含不同类型的元素。如果内部元素是可变的，我们可以更改其值，例如：

```
tuple4 = (tuple2, list7) # ((1, 2, 3, 4), ['a', 'b', 'c'])
tuple4[0]                # (1, 2, 3, 4),
tuple4[1]                # ['a', 'b', 'c']
tuple4[0][2]             # 3
tuple4[1][1]             # 'b'
tuple4[1][1] = 'β'       # ((1, 2, 3, 4), ['a', 'β', 'c'])
```

#### 2.6.5 集合

集合是没有重复项的集合。我们使用花括号括起来的序列创建一个集合，或使用 `set()` 函数创建一个空集合：

```
set1 = set()                    # 一个空集合
set2 = {'a', 'b', 'c', 'c', 'b'} # {'a', 'b', 'c'}
type(set2)                       # <class 'set'>
```

然后我们可以使用 `add()` 和 `remove()` 函数添加和移除元素：

```
set2.add('d')                    # {'a', 'b', 'c', 'd'}
set2.remove('a')                 # {'b', 'c', 'd'}
```

集合对于提取列表或字符串的唯一元素很有用，例如：

```
list9 = ['a', 'b', 'c', 'c', 'b']
set3 = set(list9)                # {'a', 'b', 'c'}
iliad_chars = set(iliad_opening.lower())
    # iliad_opening 字符串的唯一字符集合
```

集合是无序的。我们可以使用 `sorted()` 创建它们的排序列表，例如：

```
>>> sorted(iliad_chars)
['\n', ' ', ',', '.', 'a', 'b', 'c', 'd', 'e', 'f',
 'g', 'h', 'i', 'l', 'n', 'o', 'p', 'r', 's', 't', 'u']
```

#### 2.6.6 内置集合函数

集合方法包括经典的集合操作：

- `set1.intersection(set2, ...)`
- `set1.union(set2, ...)`
- `set1.difference(set2, ...)`
- `set1.symmetric_difference(set2)`
- `set1.issuperset(set2)`
- `set1.issubset(set2)`

对于交集和并集操作，我们可以使用 `&` 和 `|` 运算符代替。
几个例子：

```
set2.intersection(set3)         # {'c', 'b'}
set2 & set3                     # {'c', 'b'}
set2.union(set3)                # {'d', 'b', 'a', 'c'}
set2 | set3                     # {'d', 'b', 'a', 'c'}
set2.symmetric_difference(set3) # {'a', 'd'}
set2.issubset(set3)             # False
iliad_chars.intersection(set(alphabet))
    # iliad 字符串中是字母的字符：
    # {'a', 's', 'g', 'p', 'u', 'h', 'c', 'l', 'i',
    #  'd', 'o', 'e', 'b', 't', 'f', 'r', 'n'}
```

#### 2.6.7 字典

字典是一种集合，其中的值通过键而不是像列表或元组中那样的有序位置来索引。计算文本中的单词是自然语言处理中非常常见的操作，正如我们将在本书其余部分看到的那样。字典是最适合执行此操作的数据结构，我们使用键来存储单词，使用值来存储计数。

我们通过分配一组初始键值对（可能为空）来创建字典，其中键和值用冒号分隔，然后使用与列表相同的语法添加键和值。语句：

```
wordcount = {}           # 我们创建一个空字典
wordcount = dict()       # 创建字典的另一种方式
wordcount['a'] = 21      # 键 'a' 的值为 21
wordcount['And'] = 10    # 'And' 的值为 10
wordcount['the'] = 18
```

创建了字典 **wordcount** 并添加了三个键：**a**、**And**、**the**，它们的值分别为 21、10 和 18。

我们使用表示法 **wordcount** 来引用整个字典。

```
wordcount                # {'the': 18, 'a': 21, 'And': 10}
type(wordcount)          # <class 'dict'>
```

键的顺序在运行时未定义，我们不能依赖它。

结果字典的值可以通过其键使用与列表相同的语法访问：

```
wordcount['a']           # 21
wordcount['And']         # 10
```

当为字典条目分配值时，该条目即被创建。其存在性可以使用 **in** 布尔函数测试：

```
'And' in wordcount       # True
'is' in wordcount        # False
```

就像列表的索引一样，键必须存在才能访问它，否则会产生错误：

```
wordcount['is']          # 键错误
```

要在不冒错误风险的情况下访问字典中的键，我们可以使用 **get()** 函数，如果键未定义，它有一个默认值：

- `get('And')` 返回键的值，如果未定义则返回 **None**；
- `get('is', val)` 返回键的值，如果未定义则返回 **val**。

例如：

```
wordcount.get('And')     # 10
wordcount.get('is', 0)   # 0
wordcount.get('is')      # None
```

另一种避免键错误的方法是用 `defaultdict(default)` 替换 `dict()`。`default` 通常是 `str`、`int`、`list` 或 `dict` 等类型。如果 `defaultdict` 对象访问一个不存在的键，它会使用默认值创建该键，即该类型 `False` 的布尔同义词，对于我们示例中的类型，分别是：`''`、`0`、`[]` 和 `{}`。

```python
from collections import defaultdict

missing_proof = defaultdict(int)
missing_proof['the']    # 0
```

#### 2.6.8 内置字典函数

字典有一组内置函数。最有用的是：

- `keys()` 返回字典的键；
- `values()` 返回字典的值；
- `items()` 返回字典的键值对。

几个例子：

```python
wordcount.keys()       # dict_keys(['the', 'a', 'And'])
wordcount.values()     # dict_values([18, 21, 10])
wordcount.items()      # dict_items([('the', 18), ('a', 21),
                        # ('And', 10)])
```

键可以是字符串、数字或不可变结构。可变键，如列表，将生成错误：

```python
my_dict = {}
my_dict[('And', 'the')] = 3  # 正确，我们使用元组
my_dict[['And', 'the']] = 3  # 类型错误：
                              # unhashable type: 'list'
```

#### 2.6.9 统计文本中的字母

让我们以一个统计文本字母的程序作为结束。我们使用 `for in` 语句扫描以小写字母设置的 `iliad_opening` 文本；如果当前字母在字典中，我们增加其频率，如果之前未见过，则将其设置为 1。
完整的程序是：

```python
letter_count = {}
for letter in iliad_opening.lower():
    if letter in alphabet:
        if letter in letter_count:
            letter_count[letter] += 1
        else:
            letter_count[letter] = 1
```

结果如下：

```python
>>> letter_count
{'g': 4, 's': 10, 'o': 8, 'u': 4, 'h': 6, 'c': 3, 'l': 6,
'a': 6, 't': 6, 'd': 2, 'e': 9, 'b': 1, 'p': 2, 'f': 2,
'r': 2, 'n': 6, 'i': 3}
```

要按字母顺序打印结果，我们提取键；对它们进行排序；并打印键值对。我们通过这个循环完成所有这些操作：

```python
for letter in sorted(letter_count.keys()):
    print(letter, letter_count[letter])
```

运行结果如下：

```
a 6
b 1
c 3
d 2
e 9
...
```

默认情况下，**sorted()** 按字母顺序对元素进行排序。如果我们想按频率对字母排序，可以使用 **sorted()** 的 **key** 参数：**key** 指定一个函数，其结果用于比较元素。在我们的例子中，我们想比较频率，即字典的值。我们看到我们使用 get 方法提取这些值，这里是 **letter_count.get**，因此我们将其赋值给 **key**。

使用 **get**，字母将按从最不频繁到最频繁的顺序排序。如果我们想反转此顺序，我们使用第三个参数 **reverse**，这是一个布尔值，我们将其设置为 **True**。

最后，我们的新循环：

```python
for letter in sorted(letter_count.keys(),
                     key=letter_count.get, reverse=True):
    print(letter, letter_count[letter])
```

产生以下输出：

```
s 10
e 9
o 8
t 6
h 6
...
```

### 2.7 控制结构

在 Python 中，控制流语句包括条件语句、循环、异常和函数。这些语句由两部分组成：头部和代码块。头部以 `if`、`for` 或 `while` 等关键字开头，以冒号结束。代码块由头部控制的语句序列组成；我们已经看到代码块中的语句必须缩进四个字符。

此时，我们可能想知道如何将表达式分成多行，例如为了提高长列表或长算术运算的可读性。答案是利用圆括号、方括号或花括号。括号或方括号内的语句等同于一个逻辑行，即使它包含换行符。

#### 2.7.1 条件语句

Python 使用 `if`、`elif` 和 `else` 语句表达条件，如：

```python
digits = '0123456789'
punctuation = '.,;:?!'

char = '.'
if char in alphabet:
    print('Letter')
elif char in digits:
    print('Number')
elif char in punctuation:
    print('Punctuation')
else:
    print('Other')
```

这将打印 `Punctuation`。

#### 2.7.2 for 循环

Python 中的 `for in` 循环遍历序列（如字符串或列表）的元素。这与 Perl、C 或 Java 等语言不同，这些语言中典型的 `for` 迭代是针对数字的。如果我们需要创建这样的循环，Python 有 `range(start, stop, step)` 函数，它返回一个数字序列。只需要一个参数：`stop`。变量 `start` 和 `step` 将默认为 0 和 1。

下一个程序生成从 0 到 99 的整数并计算它们的和：

```python
sum = 0
for i in range(100):
    sum += i
print(sum)   # 从 0 到 99 的整数之和：4950
             # 使用内置的 sum() 函数，
             # sum(range(100)) 将产生相同的结果。
```

`range()` 的行为类似于列表，但随着列表长度增长，`range()` 将使用恒定的内存。尽管如此，我们可以将范围转换为列表：

```python
list10 = list(range(5))     # [0, 1, 2, 3, 4]
```

我们已经看到如何使用 `range()` 遍历列表和索引。如果我们想同时遍历两者，可以使用 `enumerate()` 函数。`enumerate()` 接受一个序列作为参数，并返回一个 `(index, element)` 对的序列，其中 `element` 是序列的一个元素，`index` 是其索引。
我们可以使用 `enumerate()` 通过以下程序获取字母表中的字母及其索引：

```python
for idx, letter in enumerate(alphabet):
    print(idx, letter)
```

打印结果如下：

```
0 a
1 b
2 c
3 d
4 e
5 f
...
```

注意 `idx` 和 `letter` 的并行赋值。
最后，与 C 等其他语言不同，在 Python 中我们不能在 `for` 循环内更改迭代变量。例如，循环：

```python
for i in list10:
    if i == 0:
        i = 10
```

不会改变 `list10` 列表：

```python
list10   # [0, 1, 2, 3, 4]
```

#### 2.7.3 while 循环

`while` 循环是 `for` 的替代方案，尽管在 Python 程序中不太常见。只要条件为真，此循环就执行一个语句块。我们可以使用 while 重新表述第 2.7.2 节中的计数 for 循环：

```python
sum, i = 0, 0
while i < 100:
    sum += i
    i += 1
print(sum)
```

另一种可能的结构是使用无限循环和 break 语句退出循环：

```python
sum, i = 0, 0
while True:
    sum += i
    i += 1
    if i >= 100:
        break
print(sum)
```

请注意，不能在 while 语句的条件中赋值变量。

#### 2.7.4 异常

Python 有一种处理错误的机制，使它们不会停止程序。它使用 try 和 except 关键字。我们在第 2.5 节中看到，将字母表和 '12.0' 字符串转换为整数会打印错误并退出程序。我们可以使用 try/except 结构安全地处理它：

```python
try:
    int(alphabet)
    int('12.0')
except:
    pass
print('Cleared the exception!')
```

其中 pass 是一个空语句，用作 except 块的占位符。也可以，而且更好，告诉 except 捕获特定的异常，如：

```python
try:
    int(alphabet)
    int('12.0')
except ValueError:
    print('Caught a value error!')
except TypeError:
    print('Caught a type error!')
```

打印结果如下：

```
Caught a value error!
```

### 2.8 函数

我们使用 `def` 关键字在 Python 中定义函数，并使用 `return` 返回结果。在第 2.6.7 节中，我们编写了一个统计文本字母的小程序。让我们从中创建一个函数，它接受任何文本而不是 `iliad_opening`。我们还添加一个布尔值 `lc` 来设置文本是否为小写：

```python
def count_letters(text, lc):
    letter_count = {}
    if lc:
        text = text.lower()
    for letter in text:
        if letter.lower() in alphabet:
            if letter in letter_count:
                letter_count[letter] += 1
            else:
                letter_count[letter] = 1
    return letter_count
```

我们使用两个参数调用该函数：

```python
count_letters(iliad_opening, True)
```

如果大多数调用使用具有特定值的参数，我们可以使用以下表示法将其用作默认值：

```python
def count_letters(text, lc=True):
```

在这种情况下，使用单个参数调用 `count_letters(iliad_opening)` 将等同于：

```python
count_letters(iliad_opening, True)
```

函数具有 `function` 类型：

```python
type(count_letters)        # <class 'function'>
```

### 2.9 函数文档

#### 2.9.1 文档字符串

编写大型程序时，用注释记录代码至关重要。对于函数，Python 有一个特定的文档字符串，称为 `docstring`：位于函数名下方的字符串，通常包含函数的描述、其参数以及函数返回的内容，如：

```python
def count_letters(text, lc=True):
    """
    统计文本中的字母
```

#### 2.9.2 类型注解

记录函数的第二种方式是为其提供一个*签名*，即像 Java 或 C 语言那样，用类型标注其参数和返回值。然而，与这些语言不同的是，解释器不会检查这些类型。它们是可选的，仅仅是为了帮助程序员更轻松地理解和使用函数。我们将此注解添加在函数的第一行。

以 `count_letter()` 为例，它有两个参数 `text` 和 `lc`。我们用冒号后跟其类型（分别是字符串和布尔值：`str` 和 `bool`）来注解它们。函数返回 `letter_count`，这是一个以字符串为键、整数为值的字典。这种类型的语法是 `dict[str, int]`。我们将此注解插入到参数列表和冒号之间，并在前面加上一个箭头：

```
def count_letters(text: str, lc=True: bool) -> dict[str, int]:
    """
    Count the letters in a text
    Arguments:
        text: input text
        lc: lowercase. If true, sets the characters
            in lowercase
    Returns: The letter counts
    """
    ...
```

类型注解在 Python 中相对较新，仍然是一个不断发展的特性。我们不会详尽地描述它，因为其阐述可能既冗长又复杂。相反，当它能阐明代码时，我们将在示例中使用它。

类型注解以及文档字符串也适用于我们将在本章后面看到的类和模块。

### 2.10 推导式与生成器

#### 2.10.1 推导式

推导式是循环的一种替代方案，是一种简洁的语法表示法，用于创建列表、集合或字典。

Norvig (2007) 给出了一个优雅使用列表推导式的例子，他用 21 行 Python 代码编写了一个令人愉快的拼写检查器。为了验证一个单词是否拼写正确，拼写检查器会在字典中查找它。如果一个单词不在字典中，并且可能是拼写错误，拼写检查器会生成候选的更正，例如通过删除该单词的一个字符，希望能在字典中找到匹配项。详见本书第 3.7 节。

给定一个输入单词，我们可以通过两个步骤生成所有单字符删除的结果：首先，我们将单词分成两部分；然后删除第二部分的第一个字母。我们可以用两个推导式来编写这个操作，其语法接近于集合论中的集合推导式。首先，我们生成分割：

```
splits = [(word[:i], word[i:]) for i in range(len(word) + 1)]
```

其中我们遍历字符索引序列，并创建由前缀和剩余部分组成的对。

如果输入单词是 *acress*，**splits** 中的结果列表是：

```
[('', 'acress'), ('a', 'cress'), ('ac', 'ress'),
('acr', 'ess'), ('acre', 'ss'), ('acres', 's'), ('acress', '')]
```

然后，我们应用删除操作，将前缀与去除了第一个字符的剩余部分连接起来。我们检查剩余部分是否为空列表：

```
deletes = [a + b[1:] for a, b in splits if b]
```

**deletes** 中的结果是：

```
['cress', 'aress', 'acess', 'acrss', 'acres', 'acres']
```

其中 *cress* 和 *acres* 是字典中的单词。

推导式等同于循环。第一个推导式等同于：

```
splits = []
for i in range(len(word) + 1):
    splits.append((word[:i], word[i:]))
```

第二个推导式等同于：

```
deletes = []
for a, b in splits:
    if b:
        deletes.append(a + b[1:])
```

我们可以通过将外层的方括号替换为花括号 `{}` 来以同样的方式创建集合和字典推导式。

#### 2.10.2 生成器

列表推导式存储在内存中。如果列表很大，可能会超出计算机的容量。生成器则按需生成元素，可以处理更长的序列。

生成器的语法与列表推导式相同，只是我们将方括号替换为圆括号：

```
splits_generator = ((word[:i], word[i:])
                    for i in range(len(word) + 1))
```

我们可以像遍历列表一样遍历这个生成器。语句：

```
for i in splits_generator: print(i)
```

输出：

```
('', 'acress')
('a', 'cress')
('ac', 'ress')
('acr', 'ess')
('acre', 'ss')
('acres', 's')
('acress', '')
```

然而，这种迭代只能进行一次。我们需要重新创建生成器才能再次遍历序列。

最后，我们也可以使用函数来创建生成器。为此，我们将 `return` 关键字替换为 `yield`，如函数：

```
def splits_generator_function():
    for i in range(len(word) + 1):
        yield (word[:i], word[i:])
```

该函数返回一个与前面相同的生成器：

```
splits_generator = splits_generator_function()
```

#### 2.10.3 迭代器

我们刚刚看到，生成器只能迭代一次。Python 中具有此特性的对象称为迭代器。我们可以将迭代器想象成一个打开的文件（一个数据流），我们按顺序读取元素，直到到达文件末尾且没有更多数据可用。

我们可以使用 `iter()` 函数从某些现有对象（如字符串、列表或元组）创建迭代器，并使用 `next()` 函数返回下一个项目，如：

```
my_iterator = iter('abc')

next(my_iterator)    # a
next(my_iterator)    # b
next(my_iterator)    # c
```

这个 `next()` 函数序列等同于一个 `for` 循环。当我们到达末尾且没有更多项目时，Python 会引发一个 `StopIteration` 异常：

```
next(my_iterator)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration
```

如果我们想再次使用这个迭代器，必须重新创建它。
迭代器是非常高效的设备，因为 `next()` 只在内存中加载一个项目，同时，对于初学者来说可能不如列表直观。

#### 2.10.4 zip

现在让我们研究一个有用的迭代器：`zip()`。首先，我们创建三个字符串，分别包含拉丁字母、希腊字母和俄语西里尔字母：

```
latin_alphabet = 'abcdefghijklmnopqrstuvwxyz'
len(latin_alphabet)          # 26
greek_alphabet = 'αβγδεζηθικλμνξοπρστυφχψω'
len(greek_alphabet)          # 24
cyrillic_alphabet = 'абвгдеёжзийклмнопрстуфхцчшщъыьэюя'
len(cyrillic_alphabet)       # 33
```

`zip()` 将字符串、列表或元组编织在一起，创建一个元组的迭代器，其中每个元组包含具有相同索引的项目：`latin_alphabet[0]` 和 `greek_alphabet[0]`，`latin_alphabet[1]` 和 `greek_alphabet[1]`，依此类推。如果字符串大小不同，`zip()` 将在最短的那个处停止。
以下代码将 `zip()` 应用于我们字母表的前三个字母：

```
la_gr = zip(latin_alphabet[:3], greek_alphabet[:3])
la_gr_cy = zip(latin_alphabet[:3], greek_alphabet[:3],
              cyrillic_alphabet[:3])
```

并创建两个包含元组的迭代器：

```
la_gr # ('a', 'α'), ('b', 'β'), ('c', 'γ')
la_gr_cy # ('a', 'α', 'а'), ('b', 'β', 'б'), ('c', 'γ', 'в')
```

创建后，我们像第一个示例中那样使用 `next()` 访问项目：

```
next(la_gr)   # ('a', 'α')
next(la_gr)   # ('b', 'β')
next(la_gr)   # ('c', 'γ')
```

直到到达末尾：

```
...
next(la_gr)   #StopIteration
```

要多次遍历迭代器，要么每次重新创建它，要么将其转换为列表，如：

```
la_gr_cy_list = list(la_gr_cy)
la_gr_cy_list
    # [('a', 'α', 'а'), ('b', 'β', 'б'), ('c', 'γ', 'в')]
la_gr_cy_list
    # [('a', 'α', 'а'), ('b', 'β', 'б'), ('c', 'γ', 'в')]
```

我们必须意识到，列表转换会遍历迭代器的整个序列，如果我们尝试第二次转换 `la_gr_cy`，我们只会得到一个空列表：

```
list(la_gr_cy)   # []
```

要恢复原始的字母表列表，我们可以使用 `zip(*)` 反函数：

```
la_gr_cy = zip(latin_alphabet[:3], greek_alphabet[:3],
               cyrillic_alphabet[:3])
    # ('a', 'α', 'а'), ('b', 'β', 'б'), ('c', 'γ', 'в')
zip(*la_gr_cy)
    # ('a', 'b', 'c'), ('α', 'β', 'γ'), ('а', 'б', 'в')
```

我们可以使用这个 `zip(*)` 迭代器来高效地转置一个列表的列表，即将输入中索引为 [i][j] 的每个项目移动到输出中的索引 [j][i]。这个操作类似于我们将在第 5.5.8 节看到的矩阵转置。

```
la_gr_cy_list
    # [('a', 'α', 'а'), ('b', 'β', 'б'), ('c', 'γ', 'в')]

list(zip(*la_gr_cy_list))
    # [('a', 'b', 'c'), ('α', 'β', 'γ'), ('а', 'б', 'в')]
```

### 2.11 模块

Python 附带了一组非常庞大的库，称为模块，例如包含一组数学函数的 `math` 模块。我们使用 `import` 关键字加载模块，并使用模块名作为前缀来使用其函数。

后跟一个点：

```python
import math
math.sqrt(2)            # 1.4142135623730951
math.sin(math.pi/2)     # 1.0
math.log(8, 2)          # 3.0
type(math)              # <class 'module'>
```

我们可以使用 `as` 关键字为模块创建一个别名：

```python
import statistics as stats
stats.mean([1, 2, 3, 4, 5])   # 3.0
stats.stdev([1, 2, 3, 4, 5])  # 1.5811388300841898
```

模块就是文件，其名称是带有 `.py` 后缀的模块名。要导入一个文件，Python 首先搜索标准库，然后是当前文件夹中的文件，最后是 `PYTHONPATH` 中的文件。

当 Python 导入一个模块时，它会执行其中的语句，就像我们运行：

```bash
$ python module.py
```

如果我们希望在从命令行运行程序和导入程序时有不同的执行方式，就需要包含这个条件：

```python
if __name__ == '__main__':
    print("Running the program")
    # 其他语句
else:
    print("Importing the program")
    # 其他语句
```

第一个成员在程序从命令行运行时执行，第二个成员在导入时执行。

### 2.12 安装模块

Python 自带一个标准模块库，如 `math`。尽管它很全面，但我们将在接下来的章节中使用不属于标准发行版的外部库，例如第 4 章《编码与注释方案》中的 `regex` 模块。我们可以使用 Python 包管理器 `pip` 来安装我们需要的模块。`pip` 会从 Python 包索引（PyPI）中检索它们并为我们获取。

要安装 `regex`，我们只需运行命令：

```bash
$ pip install regex
```

或

```bash
$ python -m pip install regex
```

如果我们想升级一个已安装的模块，我们运行：

```bash
$ python -m pip install --upgrade regex
```

另一个选择是使用预装了包的 Python 发行版，如 Anaconda (https://www.anaconda.com/products/individual)。然而，即使 Anaconda 有很多包，它也可能不包括某些特定程序所需的一些模块。那时我们就必须自己安装它们。

### 2.13 基本文件输入/输出

Python 有一组内置的输入/输出函数来读写文件：`open()`、`read()`、`write()` 和 `close()`。在运行下面的代码之前，你需要一个文件。要跟随示例操作，请从麻省理工学院（MIT）古典学系下载荷马的《伊利亚特》和《奥德赛》：https://classics.mit.edu/ 并将它们存储在你的计算机上。

以下几行代码打开并读取包含荷马《伊利亚特》的 `iliad.txt` 文件：

```python
try:
    f_iliad = open('iliad.mb.txt', 'r', encoding='utf-8')
    iliad_txt = f_iliad.read()
    f_iliad.close()
except:
    pass
```

其中 `open()` 以只读模式 `r` 打开一个文件并返回一个文件对象；`read()` 读取文件的全部内容并返回一个字符串；`close()` 关闭文件对象；在上面的代码中，我们使用了一个 try-except 块，以防文件不存在或无法读取。

很容易忘记关闭文件。`with` 语句是在代码块结束后自动关闭文件的简写。在下面的代码中，我们使用 `count_letter()` 计算文本中的字母数，并将结果存储在 `iliad_stats.txt` 文件中：`open()` 使用写入模式 `w` 创建一个新文件，`write()` 将结果作为字符串写入。

```python
iliad_stats = count_letters(iliad_txt)
with open('iliad_stats.txt', 'w') as f:
    f.write(str(iliad_stats))
    # 我们自动关闭文件
```

除了这些基础函数，Python 还有用于读写各种文件格式的模块。

### 2.14 从互联网收集语料库

在上一节中，我们使用了从麻省理工学院古典学系手动下载并存储在本地 `iliad.txt` 文件中的荷马《伊利亚特》。实际上，使用 Python 的 `requests` 模块自动完成要容易得多。古典时期的文本很容易获得。例如，除了荷马，麻省理工学院还维护了一个包含 400 多部希腊和拉丁作家作品的语料库，这些作品都已翻译成英文。使用下面的代码，我们将从这个语料库中收集五篇文本：荷马的《伊利亚特》和《奥德赛》，以及维吉尔的《牧歌集》、《农事诗》和《埃涅阿斯纪》，并将它们存储在我们的计算机上。

为此，我们首先创建一个包含它们网络地址的字典：

```python
classics_url = {
    'iliad':'http://classics.mit.edu/Homer/iliad.mb.txt',
    'odyssey':'http://classics.mit.edu/Homer/odyssey.mb.txt',
    'eclogue':'http://classics.mit.edu/Virgil/eclogue.mb.txt',
    'georgics':'http://classics.mit.edu/Virgil/georgics.mb.txt',
    'aeneid':'http://classics.mit.edu/Virgil/aeneid.mb.txt'}
```

然后我们使用 `requests` 模块和 `get()` 方法下载文本。我们通过 `text` 变量访问文本内容。我们将语料库存储在一个字典中，其中键是标题，值是文本：

```python
import requests

classics = {}
for key in classics_url:
    classics[key] = requests.get(classics_url[key]).text
```

所有来自麻省理工学院的文本在开头和结尾都包含不应计入统计的许可信息。文本本身被包含在两条虚线之间。我们使用正则表达式和 `re.search()` 函数提取它。我们将在第 3 章《语料库处理工具》中详细描述它们。现在，我们只需运行这段代码：

```python
import regex as re

for key in classics:
    classics[key] = re.search(r'^-+$(.+)^-+$',
                              classics[key],
                              re.M | re.S).group(1)

classics['iliad'][:50]
# '\n\nBOOK II\n\nNow the other gods and the armed warrio'
```

我们现在可以将语料库保存在我们的机器上。第一种可能性是将内容写入文本文件：

```python
with open('iliad.txt', 'w') as f_il, \
     open('odyssey.txt', 'w') as f_od:
    f_il.write(classics['iliad'])
    f_od.write(classics['odyssey'])
```

然而，这不会保留字典结构，更好的方法是使用 JavaScript 对象表示法（JSON），这是一种方便的数据格式，类似于 Python 字典，可以保留结构。这里，我们将语料库输出到 classics.json 文件中：

```python
import json

with open('classics.json', 'w') as f:
    json.dump(classics, f)
```

我们可以随后用这些指令重新加载此文件：

```python
with open('classics.json', 'r') as f:
    classics = json.loads(f.read())
```

### 2.15 记忆函数与装饰器

#### 2.15.1 记忆函数

记忆函数是记住结果而不是重新计算它的函数。这个过程也称为 *记忆化*。斐波那契数列就是一个例子，记忆函数可以显著提高执行速度。

斐波那契数列由以下关系定义：

$F(n) = F(n - 1) + F(n - 2)$

其中 $F(1) = F(2) = 1$。

一个朴素的 Python 实现很简单：

```python
def fibonacci(n):
    if n == 1: return 1
    elif n == 2: return 1
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)
```

然而，这个函数有昂贵的双重递归，我们可以通过将结果存储在字典中来大幅改进。这个存储 `f_numbers` 将节省指数级的重复计算：

```python
f_numbers = {}

def fibonacci2(n):
    if n == 1: return 1
    elif n == 2: return 1
    elif n in f_numbers:
        return f_numbers[n]
    else:
        f_numbers[n] = fibonacci2(n - 1) + fibonacci2(n - 2)
        return f_numbers[n]
```

#### 2.15.2 装饰器

Python 装饰器是简化记忆函数编写的语法符号（它们也可用于其他目的）。
装饰器需要一个通用的记忆函数来缓存已经计算过的结果。让我们定义它：

```python
def memo_function(f):
    cache = {}

    def memo(x):
        if x in cache:
            return cache[x]
        else:
            cache[x] = f(x)
            return cache[x]

    return memo
```

使用这个记忆函数，我们可以用以下语句重新定义 `fibonacci()`：

```python
fibonacci = memo_function(fibonacci)
```

这导致 `memo()` 被赋值给 `fibonacci()` 函数。当我们调用 `fibonacci()` 时，我们实际上调用的是 `memo()`，它会查找缓存或调用原始的 `fibonacci()` 函数。
一个细节可能令人困惑：新函数是如何知道 `cache()` 变量及其初始化以及 `f` 参数（原始的 `fibonacci()` 函数）的值的？这是因为 Python 实现了一种闭包机制，使内部函数可以访问其外部函数的局部变量。
现在说说装饰器：Python 为记忆函数提供了一种简写法；我们不必写：

```python
fibonacci = memo_function(fibonacci)
```

我们只需在 `fibonacci()` 之前用 `@memo_function` 这一行来装饰它：

```python
@memo_function
def fibonacci(n):
    ...
```

### 2.16 面向对象编程

尽管初看并不明显，Python 是一种面向对象的语言，其中所有语言实体都是继承自某个类的对象：例如，字符串的 `str` 类。每个类都有一组方法，我们使用 `object.method()` 表示法来调用它们。

#### 2.16.1 类与对象

我们使用 `class` 关键字来定义自己的类。在第 2.8 节中，我们编写了一个 `count_letters()` 函数，该函数基本上应用于文本。现在让我们用一个 `Text` 类来体现这一点，并将这个函数封装为该类的一个方法。此外，我们为 `Text` 类赋予四个变量：内容、长度和字母计数（这些将特定于每个对象），以及一个所有对象共享的 `alphabet` 字符串。我们说 `alphabet` 是一个类变量，而 `content`、`length` 和 `letter_count` 是实例变量。

我们通过将函数作为代码块插入类中来封装它。在这些方法中，有一个方法，即 `constructor`（构造函数），在创建对象时被调用。它的名称是 `__init__()`。不幸的是，Python 中的这种表示法不像该语言的其他部分那样直观，我们需要在方法以及实例变量中添加一个额外的 `self` 参数。这个 `self` 关键字表示对象本身。我们使用 `__init__()` 为 `content`、`length` 和 `letter_count` 变量赋初始值。

最终，我们得到了这个类：

```
class Text:
    """Text class to hold and process text"""

    alphabet = 'abcdefghijklmnopqrstuvwxyz'

    def __init__(self, text: str = None):
        """The constructor called when an object
        is created"""

        self.content = text
        self.length = len(text)
        self.letter_counts = {}

    def count_letters(self, lc: bool = True) -> dict[str, int]:
        """Function to count the letters of a text"""

        letter_counts = {}
        if lc:
            text = self.content.lower()
        else:
            text = self.content
        for letter in text:
            if letter.lower() in self.alphabet:
                if letter in letter_counts:
                    letter_counts[letter] += 1
                else:
                    letter_counts[letter] = 1
        self.letter_counts = letter_counts
        return letter_counts
```

一个类的类型是 `type`：

```
type(Text)           # <class 'type'>
```

我们使用 `Text(init_value)` 语法来创建新对象：

```
txt = Text(iliad_opening)
```

一个对象的类型就是它的类：

```
type(txt)            # <class '__main__.Text'>
```

我们使用这种表示法来访问实例变量：

```
txt.length           # 100
```

我们以相同的方式创建和赋值新的实例变量：

```
txt.my_var = 'a'     # a new instance variable with value 'a'
txt.content = classics['iliad']
                     # txt.content is now the value of the dictionary
```

我们使用相同的表示法来调用方法：

```
txt.count_letters()  # return the letter counts of txt.content
```

最后，我们为类及其方法添加了 **docstrings**（文档字符串）和签名。我们使用 `.__doc__` 变量来访问文档字符串，例如：

```
Text.__doc__         # 'Text class to hold and process text'
Text.count_letters.__doc__
                     # 'Function to count the letters of a text'
```

或者使用 `help()` 函数。

#### 2.16.2 子类化

使用类，我们可以构建一个层次结构，其中子类将从其父类（超类）继承方法。

让我们创建一个 **Word** 类，将其定义为 **Text** 的子类。每个单词都有一个类型，称为词性，例如动词、名词、代词、形容词等。让我们将这个词性作为实例变量 **part_of_speech** 添加，并添加一个 **annotate()** 函数来为单词分配其词性。我们得到新的类：

```
class Word(Text):
    def __init__(self, word: str = None):
        super().__init__(word)
        self.part_of_speech = None

    def annotate(self, part_of_speech: str):
        self.part_of_speech = part_of_speech
```

其中 `super().__init__(word)` 函数将调用 **Text** 的构造函数。

然后我们可以创建一个新单词：

```
word = Word('Muse')
```

它继承了 Text 的实例变量：

```
word.length # 4
```

以及方法：

```
word.count_letters(lc=False)
# {'M': 1, 'u': 1, 's': 1, 'e': 1}
```

我们也可以调用 Word 特有的方法：

```
word.annotate('Noun')
```

并得到：

```
word.part_of_speech # Noun
```

#### 2.16.3 使用 Counter 类进行计数

我们创建的 Text 类在 Python 中有一个内置的等效类：Counter。它是 dict 的一个子类，具有计数功能，可以应用于任何可迭代对象：字符串、列表、元组等。我们通过将可迭代对象作为参数传递来创建一个计数器：

```
from collections import Counter

char_cnts = Counter(odyssey_opening)
char_cnts
# Counter({' ': 15,
#          'e': 9,
#          's': 9,
#          ...
#          '.': 1})
```

它返回一个 Counter 对象，这里是 char_cnts，其中键是字符串的字符或列表的项，值是计数。Counter 拥有字典的所有方法以及一些其他方法。我们特别有 `most_common(n)` 返回 n 个最常见的项，以及 `total()` 返回值的总和：

```
char_cnts.most_common(3) # [(' ', 15), ('e', 9), ('s', 9)]
char_cnts.total() # 100
```

访问一个不存在的键会返回 0，但是，与 defaultdict 不同，它不会创建该键：

```
char_cnts['z'] # 0
'z' in char_cnts # False
```

### 2.17 函数式编程

Python 通过 map 和 reduce 函数提供了一些函数式编程机制。

#### 2.17.1 map()

map() 使我们能够将一个函数应用于可迭代对象的所有元素，例如一个列表。map() 的第一个参数是要应用的函数，第二个参数是可迭代对象。map() 返回一个迭代器。

让我们使用 map() 来计算一系列文本的长度，在我们的例子中，是《伊利亚特》和《奥德赛》的第一句话。我们将 len() 应用于字符串列表，并将结果迭代器转换为列表以打印它。

```
odyssey_opening = """Tell me, O Muse, of that many-sided hero who traveled far and wide after he had sacked the famous town of Troy."""

text_lengths = map(len, [iliad_opening, odyssey_opening])
list(text_lengths)    # [100, 111]
```

#### 2.17.2 Lambda 表达式

现在让我们假设我们有一个文件列表而不是字符串，这里是 iliad.txt 和 odyssey.txt。要处理这个列表，我们可以将 map() 中的 len() 替换为一个读取文件并计算其长度的函数：

```
def file_length(file: str) -> int:
    return len(open(file).read())
```

对于这样一个简短的函数，lambda 表达式可以更紧凑地完成这项工作。lambda 是一个匿名函数，用 lambda 关键字表示，后跟函数参数、冒号和返回的表达式。要计算文件的长度，我们编写 lambda：

```
lambda file: len(open(file).read())
```

并将其应用于我们的文件列表：

```
files = ['iliad.txt', 'odyssey.txt']
text_lengths = map(lambda x: len(open(x).read()), files)
list(text_lengths)                # [807485, 610483]
```

我们可以使用元组返回多个值。如果我们想同时保留文本及其长度，形式为一对：(text, length)，我们只需编写：

```
text_lengths = (
    map(lambda x: (open(x).read(), len(open(x).read())),
        files))
text_lengths = list(text_lengths)
[text_lengths[0][1], text_lengths[1][1]]  # [807485, 610483]
```

在前面的代码片段中，我们不得不读取文本两次：在配对的第一个元素中和在第二个元素中。我们可以使用两次 map() 调用代替：一次读取文件，第二次计算长度。结果如下：

```
text_lengths = (
    map(lambda x: (x, len(x)),
        map(lambda x: open(x).read(), files)))
text_lengths = list(text_lengths)
[text_lengths[0][1], text_lengths[1][1]]  # [807485, 610483]
```

#### 2.17.3 reduce()

reduce() 是 map() 的补充，它将一个操作应用于序列的元素对。我们可以使用 reduce() 和加法来计算我们文件集的总字符数。我们将其表述为一个 lambda 表达式：

```
lambda x, y: x[1] + y[1]
```

以对连续元素求和，其中每个文件的长度是配对中的第二个元素；第一个是文本。
reduce() 是 functools 模块的一部分，我们必须导入它。生成的代码是：

```
import functools

char_count = functools.reduce(
    lambda x, y: x[1] + y[1],
    map(lambda x: (x, len(x)),
        map(lambda x: open(x).read(), files)))
char_count    # 1417968
```

#### 2.17.4 filter()

filter() 是第三个函数，我们可以用它来保留可迭代对象中满足条件的元素。filter() 有两个参数：一个函数（可能是 lambda）和一个可迭代对象。它返回可迭代对象中函数为真的元素。
作为 filter() 函数的一个例子，让我们编写一段代码来提取并计算文本中的小写元音字母。

我们首先需要一个lambda函数，当字符x是元音时返回true：

```
lambda x : x in 'aeiou'
```

将其应用于**iliad_opening**字符串，以获取其中所有元音：

```
''.join(filter(lambda x : x in 'aeiou', iliad_opening))
    # ioeeaeoieooeeuaououeioueaea
```

我们可以将相同的代码应用于整个文件：

```
''.join(filter(lambda x: x in 'aeiou',
                open('iliad.txt').read()))
```

并使用**map()**轻松地将提取扩展到文件列表：

```
map(lambda y:
    ''.join(filter(lambda x: x in 'aeiou',
                    open(y).read())),
    files)
```

最后，我们使用**len()**来统计两个文件中的元音数量，并通过第二个**map()**应用：

```
list(map(len,
         map(lambda y:
             ''.join(filter(lambda x: x in 'aeiou',
                             open(y).read())),
         files)))  # [230624, 176061]
```

### 2.18 延伸阅读

Python已经变得非常流行，有许多优秀的书籍或教程可以补充本介绍。[Python.org](https://www.python.org)是Python软件基金会的官方网站，可以找到最新的Python版本、文档、教程、新闻等。它还包含大量指向Python资源的链接。Python的一个优势是它拥有大量的库或模块。Anaconda是一个包含其中许多库的Python发行版<sup>1</sup>。

Python自带一个名为IDLE的集成开发环境（IDE），可以满足基本需求。PyCharm是一个更精致的代码编辑器，界面美观。它有一个免费的社区版<sup>2</sup>。Visual Studio Code是另一个开发环境。IPython是一个交互式计算平台，程序员可以在其中以笔记本的形式混合代码和文本。

关于Python的教学资源数量惊人，从入门介绍到非常详细或面向特定领域的文档应有尽有。Matthes (2019)、Kong等人 (2020) 和Lutz (2013) 的著作是这种多样性的三个例子，其中Lutz的著作虽然较旧但很有价值。还有许多来自大学、教育机构、公司或个人的免费高质量在线课程。

最后，本章的题记启发了整本书。不过其出处存在争议。相关讨论请参见Andrew Huang的博客文章<sup>3</sup>：

> 追溯“我听到，我忘记；我看到，我记住；我做，我理解”的起源——可能错误地归因于孔子。

<sup>1</sup> https://www.anaconda.com/download/
<sup>2</sup> https://www.jetbrains.com/pycharm/
<sup>3</sup> https://drandrewhuang.wordpress.com/2021/05/24/tracing-the-origins-of-i-hear-and-i-forget-i-see-and-i-remember-i-do-and-i-understand-probably-wrongly-attributed-to-confucius/

## 第三章
### 语料库处理工具

![](img/39cfff310d50245d61f3d39d37c665c1_70_0.png)

A. a. a. Je. I.a. [A, a, a,] domine deus, ecce nescio loqui.
XIII.b. [A, a, a, domine deus,] prophete dicunt eis.
Eze. III.d. [A, a, a,] domine deus ecce anima mea non est
XXI.a. [A, a, a,] domine deus.
Joel I.c. [A, a, a,] diei.
Aaron exo. III.c [Aaron...] egredietur in occursum
VII.a. [Aaron frater tuus] erit propheta tuus.
XVII.d. [Aaron autem et] Hur sustentabant manus.
XXIII.d. habetis Aaron et Hur vobiscum.
...
摘自《武加大译本》第三部索引的开头几行。
为清晰起见，缩写已拼写完整。
法国国家图书馆。拉丁文手稿515。十三世纪。

### 3.1 语料库

语料库（复数形式为corpora）是以电子机器可读格式存储的文本或语音集合。几十年前，超过一百万词的大型电子语料库很少见、昂贵，或者根本无法获得。目前，大量文本可以在世界多种语言中获取。它们可以轻松地从各种来源收集，尤其是互联网，大多数程序员都能接触到数十亿词的语料库。

表3.1 当代文本和《创世记》中最常用词列表。根据Crystal (1997)

| | 英语 | 法语 | 德语 |
|---|---|---|---|
| 当代连续文本集合中最常用的词 | the<br>of<br>to<br>in<br>and | de<br>le (冠词)<br>la (冠词)<br>et<br>les | der<br>die<br>und<br>in<br>des |
| 《创世记》中最常用的词 | and<br>the<br>of<br>his<br>he | et<br>de<br>la<br>à<br>il | und<br>die<br>der<br>da<br>er |

#### 3.1.1 语料库的类型

一些语料库专注于特定体裁：法律、科学、小说、新闻广播、电子通信，或电话通话和对话的转录。另一些则试图收集更广泛的连续文本。从单一来源（例如科学杂志）收集的文本可能偏向于某些日常生活中不出现的特定词汇。表3.1比较了《创世记》和当代连续文本集合中最常用的词。它给出了这种差异的一个例子。因此，选择纳入语料库的文件必须多样化，以全面准确地调查语言使用情况。这个过程被称为语料库平衡。

平衡语料库是一项困难且成本高昂的任务。它需要从广泛的来源收集数据：小说、报纸、技术文献和通俗文学。平衡语料库也扩展到口语数据。宾夕法尼亚大学的语言数据联盟（LDC）和欧洲语言资源协会（ELRA）等组织分发书面和口语语料库集合。它们包含杂志、法律、英语、法语、德语、西班牙语、中文、阿拉伯语的平行文本、电话通话、广播等样本。

除了原始文本，一些语料库是经过标注的。它们的每个文档、段落、句子，可能还有单词，都用语义类别或语言标签进行标注，例如段落的情感或单词的词性。标注可以手动或半自动完成。口语语料库包含口语对话的转录。这种转录可能与语音信号对齐，有时还包括韵律标注：停顿、重音等。标注标签、段落和句子边界、词性、句法或语义类别遵循各种标准，这些标准被称为标记语言。

在标注语料库中，句法分析语料库值得特别提及。它们是句子句法结构的集合。生成句法分析语料库通常需要一个语言学家团队来安排单词的依存结构或对语料库的成分进行括号标注。标注语料库需要大量的手工劳动，因此比原始文本更昂贵。句法分析语料库涉及更多的文书工作，通常规模要小得多。通用依存关系（de Marneffe等人，2021）是一个被广泛引用的多语言句法分析语料库示例。

关于标注语料库的最后一点：在测试中，我们将自动方法与手动标注（通常称为黄金标准）进行基准比较。我们将假设手动标注是完美的，尽管在实践中并非如此。即使是质量最好的手工标注语料库也会出现一些错误，而且标注者之间可能意见不一。一致性的范围取决于标注任务。对于相对明确定义的词性，标注者间的一致性通常很高。在确定词义时，一致性较低，因为标注者可能有不同的解释。这种标注者间的一致性定义了人类表现的上限。它是合理评估自动方法获得的结果及其改进潜力的有用指标。

#### 3.1.2 语料库与词典编纂

词典和字典旨在提供单词列表，为读者提供词义和含义，并概述其用法。词典的主要目的与词汇语义学相关。词典编纂学是构建词典和编写词典的科学。它广泛使用电子语料库。

词典的基本数据是单词列表。这样的列表可以手动或自动从语料库中提取。然后，词典编纂者编写单词定义并选择说明单词的引文。由于大多数情况下，当前的含义对读者来说是显而易见的，一丝不苟的词典编纂者倾向于收集反映罕见用法的例子——引文。计算机化的语料库可以帮助词典编纂者避免这个陷阱，通过提取所有例证单词的引文。经验丰富的词典编纂者将选择最具代表性的例子，更相关地反映语言。他/她将优先考虑并描述更常见的用法，并可能搁置其他用法。

寻找引文涉及采样给定单词周围的文本片段。此外，通过查找重复出现的词对或最频繁的邻居，可以更精确地衡量单词的上下文。第一个过程产生索引行，第二个过程产生搭配。

**索引行**是文本中所有单词或最重要单词的字母顺序索引，其中每个单词都与包含该单词的段落的完整列表相关联。段落可以以该单词开头，或以该单词为中心，并在其前后围绕有限数量的单词（表3.2和本章开头）。此外，索引行具有引用系统，将每个段落连接到其出现的书籍、章节、页码、段落或诗节。

#### 3.1.3 语料库作为知识来源

20世纪90年代初，基于计算机的语料库分析彻底革新了语言学的经验研究方法。它帮助设计并实现了本书中介绍的许多技术。正如我们在词典部分所见，语料库分析帮助词典编纂者获取词汇知识并描述语言用法。更广泛地说，语料库使我们能够试验工具，并在真实数据上检验理论和模型。对于大多数语言分析程序而言，收集相关的文本语料库是衡量性能、定义规范和构建模型的必要步骤。让我们看几个例子：

**衡量性能。** 标注语料库是衡量系统性能的关键工具。人工标注作为参考，用于与自动分析的结果进行比较。程序员可以据此确定算法或模型的准确性和鲁棒性，并通过将其应用于各种文本来观察其扩展性。

**定义规范。** 用户与机器之间的对话语料库对于开发交互式口语系统也至关重要。该语料库通常通过真实用户与模拟机器回答的人之间的模拟对话来收集。通过与合理数量的用户重复此类实验，我们可以获得一个文本集，涵盖机器可能从潜在用户那里接收到的内容。这样就更容易确定应用程序的词汇，精确了解词频，并知道句子的平均长度。此外，对话语料库使分析人员能够理解用户对机器的期望以及他们如何与之交互。

**学习参数。** 标注语料库的第三个目的是作为从头创建模型的信息源。使用统计或机器学习技术，标注语料库使我们能够训练模型参数，并识别出对性能影响最大的参数。

**从原始语料库中学习。** 我们看到，原始语料库可以帮助我们识别一个词最常用的用法。即使没有标注，它们也能让我们学习模型。一种常见的训练程序是教模型猜测句子中缺失的词或预测一个词序列之后的词。这些语言模型，如果源自足够大的语料库，最终将捕捉到词语的语义。

总之，无论是否经过标注，语料库都是自然语言处理的原始材料。它们是模型可以从中推导语言规则并封装人类知识的仓库。

### 3.2 有限状态自动机

#### 3.2.1 描述

我们对语料库最常做的操作是搜索单词或短语。为了方便，搜索必须超越固定的字符串。我们可能想搜索一个单词或其复数形式、由大写或小写字母组成的字符串、包含数字的表达式等。这可以通过使用有限状态自动机（FSA）来实现，我们现在就来介绍它。FSA是处理文本的灵活工具，也是搜索字符串最恰当的方式之一。

FSA理论在计算机科学初期被设计为抽象计算机器的模型。它形成了一个定义明确的形式体系，经过了几代程序员的测试和使用。FSA源于一个简单的思想。它们是接受（识别）或拒绝输入字符流的设备。FSA在速度和内存占用方面非常高效。除了文本搜索，它们还有许多其他应用：形态学解析、词性标注和语音处理。

图3.1显示了一个具有三个状态（编号从0到2）的自动机，其中状态$q_0$称为起始状态，$q_2$是终止状态。一个自动机有一个起始状态和任意数量的终止状态（用双圈表示）。状态之间的弧线表示可能的转换。每条弧线都有一个标签，表示该转换接受或生成相应的字符。

自动机以如下方式接受输入字符串：它从初始状态开始，沿着弧线字符与字符串第一个字符匹配的转换进行，消耗相应的字符串字符，并到达目标状态。然后它用字符串的第二个字符进行第二次转换，并以此方式继续，直到它到达某个终止状态且没有剩余字符。图3.1中的自动机接受或生成诸如：*ac, abc, abbc, abbbc, abbbbbbbbbbbbbc* 等字符串。如果自动机未能到达终止状态，则该字符串被拒绝。

表3.2 《约翰福音》中 *miracle* 的语境索引。英文文本：詹姆斯国王版本；法文文本：奥古斯丁·克朗庞；德文文本：路德圣经

| 语言 | 语境索引 |
| :--- | :--- |
| 英文 | now. This beginning of miracles did Jesus in Cana of Galilee, when they saw the miracles which he did. But Jesus said, For no man can do these miracles that thou doest, except God be with him. This is again the second miracle that Jesus did, when he was come out of Judaea into Galilee, because they saw his miracles which he did on them that believed not. |
| 法文 | Galilée, le premier des miracles que fit Jésus, et il manifesta sa gloire; et beaucoup voyant les miracles qu'il faisait, crurent en lui. Personne ne saurait faire les miracles que vous faites, si Dieu n'est avec lui. Ce fut le second miracle que fit Jésus en revenant de Judée en Galilée, parce qu'elle voyait les miracles qu'il opérait sur ceux qui ne croyaient pas. |
| 德文 | zu Kana in Galiläen. Das ist das erste Zeichen, das Jesus tat, geschehen in Galiläa, und er offenbarte seine Herrlichkeit; und seine Jünger glaubten an ihn. Was zeigst du uns für ein Zeichen, daß du dies tun darfst? Unser Vater hat die Manna gegessen in der Wüste, wie geschrieben steht: Brot vom Himmel gab er ihnen zu essen. Jesus sprach zu ihnen: Wahrlich, wahrlich, ich sage euch, nicht Mose hat euch das Brot vom Himmel gegeben, sondern mein Vater gibt euch das wahre Brot vom Himmel. Denn das Brot Gottes ist das, das vom Himmel herabkommt und gibt der Welt das Leben. Da sprachen sie zu ihm: Herr, gib uns allezeit dieses Brot. Jesus aber sprach zu ihnen: Ich bin das Brot des Lebens; wer zu mir kommt, den wird nicht hungern, und wer an mich glaubt, den wird nimmermehr dürsten. Aber ich habe euch gesagt, daß ihr mich auch gesehen habt und glaubt nicht. Alles, was mir der Vater gibt, das wird zu mir kommen; und ich werde nicht hinausstoßen, wer zu mir kommt. Denn ich bin vom Himmel herabgekommen, nicht um meinen Willen zu tun, sondern den Willen dessen, der mich gesandt hat. Und das ist der Wille dessen, der mich gesandt hat, daß ich nichts verliere von allem, was er mir gegeben hat, sondern daß ich es auferwecke am jüngsten Tage. Denn das ist der Wille meines Vaters, daß, wer den Sohn sieht und glaubt an ihn, habe das ewige Leben; und ich werde ihn auferwecken am jüngsten Tage. Da murrten die Juden über ihn, weil er gesagt hatte: Ich bin das Brot, das vom Himmel herabgekommen ist, und sprachen: Ist das nicht Jesus, der Sohn Josefs, dessen Vater und Mutter wir kennen? Wie sagt er denn: Ich bin vom Himmel herabgekommen? Jesus antwortete und sprach zu ihnen: Murret nicht untereinander. Niemand kann zu mir kommen, es sei denn, daß ihn ziehe der Vater, der mich gesandt hat; und ich werde ihn auferwecken am jüngsten Tage. Es steht geschrieben bei den Propheten: Und sie werden alle von Gott gelehrt sein. Jeder, der vom Vater gehört hat und gelernt hat, der kommt zu mir. Nicht als ob jemand den Vater gesehen hätte, außer dem, der von Gott ist; der hat den Vater gesehen. Wahrlich, wahrlich, ich sage euch, wer glaubt, der hat das ewige Leben. Ich bin das Brot des Lebens. Eure Väter haben in der Wüste das Manna gegessen und sind gestorben. Das ist das Brot, das vom Himmel herabkommt, daß, wer davon isst, nicht sterbe. Ich bin das lebendige Brot, das vom Himmel herabgekommen ist. Wer von diesem Brot isst, der wird leben in Ewigkeit. Und das Brot, das ich geben werde, ist mein Fleisch, das ich geben werde für das Leben der Welt. Da stritten die Juden untereinander und sprachen: Wie kann er uns sein Fleisch zu essen geben? Jesus sprach zu ihnen: Wahrlich, wahrlich, ich sage euch, so ihr nicht esset das Fleisch des Menschensohnes und trinket sein Blut, so habt ihr kein Leben in euch. Wer mein Fleisch isst und trinket mein Blut, der hat das ewige Leben, und ich werde ihn auferwecken am jüngsten Tage. Denn mein Fleisch ist die wahre Speise, und mein Blut ist der wahre Trank. Wer mein Fleisch isst und trinket mein Blut, der bleibt in mir und ich in ihm. Wie mich gesandt hat der lebendige Vater und ich lebe durch den Vater, so auch, wer mich isst, der wird leben durch mich. Das ist das Brot, das vom Himmel herabgekommen ist, nicht wie eure Väter gegessen haben und sind gestorben. Wer dieses Brot isst, der wird leben in Ewigkeit. Dieses sagte er in der Synagoge, als er lehrte in Kafarnaum. Viele nun seiner Jünger, als sie das hörten, sprachen: Das ist eine harte Rede; wer kann sie hören? Jesus aber wußte bei sich selbst, daß seine Jünger darüber murrten, und sprach zu ihnen: Das ärgert euch? Was nun, wenn ihr seht den Menschensohn aufsteigen dahin, wo er zuvor war? Der Geist ist es, der lebendig macht; das Fleisch ist nichts nütze. Die Worte, die ich zu euch geredet habe, sind Geist und sind Leben. Aber es sind etliche unter euch, die glauben nicht. Denn Jesus wußte von Anfang an, wer die waren, die nicht glaubten, und wer es war, der ihn verriet. Und er sprach: Darum habe ich zu euch gesagt: Niemand kann zu mir kommen, es sei denn, daß es ihm gegeben sei von meinem Vater. Aus diesem haben sich viele seiner Jünger gewandt und wandelten nicht mehr mit ihm. Da sprach Jesus zu den Zwölfen: Wollt ihr auch weggehen? Simon Petrus antwortete ihm: Herr, zu wem sollen wir gehen? Du hast Worte des ewigen Lebens. Und wir haben geglaubt und erkannt, daß du bist der Heilige Gottes. Jesus antwortete ihnen: Habe ich nicht euch Zwölf auserwählt? Und einer von euch ist ein Teufel. Er redete aber von Judas, dem Sohn des Simon Iskariot; denn dieser sollte ihn verraten, und er war einer von den Zwölfen. |

语境索引表最早是为古代和宗教研究制作的。圣舍的休在13世纪主持编写了第一部圣经语境索引。它包含约11,800个词，从*A*, *a*, *a.*到*Zorobabel*，以及130,000个参考条目（Rouse and Rouse, 1974）。其他更精细的语境索引考虑了词的形态或将词分组为语义主题。d'Arc (1970) 为圣经研究制作了这样一个语境索引的例子。

语境索引是研究用法模式和编写定义的强大工具。它还提供了关于动词与介词、形容词与名词、重复表达或常见句法形式之间某些偏好的证据。这些组合被称为**搭配**。Church and Mercer (1993) 引用了一个关于 *strong* 和 *powerful* 特殊搭配的显著例子。虽然 *strong* 和 *powerful* 的定义相似，但它们出现在不同的语境中，如表3.3所示。

表3.3 比较 *strong* 和 *powerful*。德语词 *eng* 和 *schmal*（'窄'）是近义词，但搭配词不同

| | 英文 | 法文 | 德文 |
| :--- | :--- | :--- | :--- |
| 你会说 | *Strong tea* | *Thé fort* | *Schmales Gesicht* |
| | *Powerful computer* | *Ordinateur puissant* | *Enge Kleidung* |
| 你不会说 | *Strong computer* | *Thé puissant* | *Schmale Kleidung* |
| | *Powerful tea* | *Ordinateur fort* | *Enges Gesicht* |

表3.4 从美联社语料库收集的 *strong* 和 *powerful* 的词语偏好。列中的数字表示与词 *w* 的搭配出现次数。引自 Church and Mercer (1993)

| 偏好 *strong* 而非 *powerful* | | | 偏好 *powerful* 而非 *strong* | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *strong w* | *powerful w* | *w* | *strong w* | *powerful w* | *w* |
| 161 | 0 | *showing* | 1 | 32 | *than* |
| 175 | 2 | *support* | 1 | 32 | *figure* |
| 106 | 0 | *defense* | 3 | 31 | *minority* |
| ... | | | | | |

表3.4显示了 *strong* 和 *powerful* 的更多搭配。这些词语偏好无法用理性定义来解释，但可以在语料库中观察到。各种统计测试可以衡量词对的强度，我们可以从语料库中自动提取它们。

### 3.2 有限状态自动机

图 3.1 一个有限状态自动机

![](img/39cfff310d50245d61f3d39d37c665c1_76_0.png)

图 3.2 一个带有 ε-转换的有限状态自动机

![](img/39cfff310d50245d61f3d39d37c665c1_76_1.png)

状态，要么是因为输入字符串中没有更多字符，要么是因为它陷入了非终结状态，它就会拒绝该字符串。

举个例子，让我们看看自动机如何接受字符串 *abbc* 并拒绝 *abbcb*。输入 *abbc* 被呈现给起始状态 *q*₀。字符串的第一个字符与出弧的字符匹配。自动机消耗字符 *a* 并移动到状态 *q*₁。剩余的字符串是 *bbc*。然后，自动机在状态 *q*₁ 上循环两次并消耗 *bb*。得到的字符串是字符 *c*。最后，自动机消耗 *c* 并到达状态 *q*₂，即终结状态。相反，自动机不接受字符串 *abbcb*。它移动到状态 *q*₀、*q*₁ 和 *q*₂，并消耗 *abbc*。剩余的字符串是字母 *b*。由于没有匹配符号的出弧，自动机卡在状态 *q*₂ 并拒绝该字符串。

自动机可能包含从一个状态到另一个状态的 ε-转换。在这种情况下，自动机在不消耗输入字符串任何字符的情况下进行转换。图 3.2 中的自动机接受字符串 *a*、*ab*、*abb* 等，以及 *ac*、*abc*、*abbc* 等。

#### 3.2.2 有限状态自动机的数学定义

FSA 有一个形式化定义。一个 FSA 由五个组件 (*Q*, Σ, *q*₀, *F*, δ) 组成，其中：

1.  *Q* 是一个有限的状态集合。
2.  Σ 是一个有限的符号或字符集合：输入字母表。
3.  *q*₀ 是起始状态，*q*₀ ∈ *Q*。
4.  *F* 是终结状态集合，*F* ⊆ *Q*。
5.  δ 是转换函数 *Q* × Σ → *Q*，其中 δ(*q*, *i*) 返回当自动机处于状态 *q* 并消耗输入符号 *i* 时所移动到的状态。

定义图 3.1 中自动机的五元组是 *Q* = {*q*₀, *q*₁, *q*₂}, Σ = {*a*, *b*, *c*}, *F* = {*q*₂}, 以及 δ = {δ(*q*₀, *a*) = *q*₁, δ(*q*₁, *b*) = *q*₁, δ(*q*₁, *c*) = *q*₂}。表 3.5 中的状态转换表是 δ 函数的另一种表示。

**表 3.5** 一个状态转换表，其中 ∅ 表示不存在或不可能的转换

| 状态/输入 | a | b | c |
| :--- | :--- | :--- | :--- |
| $q_0$ | $q_1$ | ∅ | ∅ |
| $q_1$ | ∅ | $q_1$ | $q_2$ |
| $q_2$ | ∅ | ∅ | ∅ |

**图 3.3** 一个非确定性自动机

![](img/39cfff310d50245d61f3d39d37c665c1_77_0.png)

#### 3.2.3 确定性与非确定性自动机

图 3.1 中的自动机被称为确定性（DFSA），因为给定一个状态和一个输入，只有一个可能的目标状态。相反，非确定性自动机（NFSA）具有可以选择的状态：路径不是预先确定的。

图 3.3 展示了一个 NFSA 的例子，它接受字符串 *ab*、*abb*、*abbb*、*abbbb* 等。以 *abb* 作为输入，自动机消耗字母 *a* 到达状态 $q_1$。然后，它在两个状态之间有一个选择。自动机可以移动到状态 $q_2$ 或者停留在状态 $q_1$。如果它首先移动到状态 $q_2$，将剩下一个字符，自动机将会失败。正确的路径是在 $q_1$ 上循环，然后移动到 $q_2$。ε-转换也会导致自动机具有非确定性，如图 3.2 所示，其中任何到达状态 $q_1$ 的字符串也可以到达状态 $q_2$。

处理非确定性的一个可能策略是使用回溯。当自动机在两个或多个状态之间有选择时，它选择其中一个并记住它做出决定的状态：选择点。如果随后失败，自动机回溯到选择点并选择另一个状态前往。在我们图 3.3 的例子中，如果自动机首先带着字符串 *bb* 移动到状态 $q_2$，它最终会进入一个没有出转换的状态。它将不得不回溯并选择状态 $q_1$。

#### 3.2.4 从非确定性自动机构建确定性自动机

尽管令人惊讶，但可以将任何非确定性自动机转换为等效的确定性自动机。我们在此概述确定性算法的非正式描述。有关此算法的完整描述，请参阅 Hopcroft 等人 (2007)。

表 3.6 图 3.3 所示非确定性自动机的状态转换表

| 状态/输入 | a | b |
|---|---|---|
| $q_0$ | $q_1$ | $\emptyset$ |
| $q_1$ | $\emptyset$ | $q_1, q_2$ |
| $q_2$ | $\emptyset$ | $\emptyset$ |

表 3.7 图 3.3 中确定化自动机的状态转换表

| 状态/输入 | a | b |
|---|---|---|
| $\emptyset$ | $\emptyset$ | $\emptyset$ |
| $\{q_0\}$ | $\{q_1\}$ | $\emptyset$ |
| $\{q_1\}$ | $\emptyset$ | $\{q_1, q_2\}$ |
| $\{q_2\}$ | $\emptyset$ | $\emptyset$ |
| $\{q_0, q_1\}$ | $\{q_1\}$ | $\{q_1, q_2\}$ |
| $\{q_0, q_2\}$ | $\{q_1\}$ | $\emptyset$ |
| $\{q_1, q_2\}$ | $\emptyset$ | $\{q_1, q_2\}$ |
| $\{q_0, q_1, q_2\}$ | $\{q_1\}$ | $\{q_1, q_2\}$ |

该算法从一个 NFSA $(Q_N, \Sigma, q_0, F_N, \delta_N)$ 开始，并构建一个等效的 DFSA $(Q_D, \Sigma, \{q_0\}, F_D, \delta_D)$，其中：

-   $Q_D$ 是 $Q_N$ 所有可能状态子集的集合。它被称为幂集。图 3.3 中自动机的状态集是 $Q_N = \{q_0, q_1, q_2\}$。对应的集合的集合是 $Q_D = \{\emptyset, \{q_0\}, \{q_1\}, \{q_2\}, \{q_0, q_1\}, \{q_0, q_2\}, \{q_1, q_2\}, \{q_0, q_1, q_2\}\}$。如果 $Q_N$ 有 $n$ 个状态，$Q_D$ 将有 $2^n$ 个状态。通常，这些状态中有许多是不可达的，将被丢弃。
-   $F_D$ 是包含至少一个 $Q_D$ 中终结状态的集合的集合。在我们的例子中，$F_D = \{\{q_2\}, \{q_0, q_2\}, \{q_1, q_2\}, \{q_0, q_1, q_2\}\}$。
-   对于每个集合 $S \subset Q_N$ 和每个输入符号 $a$，$\delta_D(S, a) = \bigcup_{s \in S} \delta_N(s, a)$。表 3.6 中的状态转换表表示图 3.3 中的自动机。表 3.7 表示其确定化版本。

#### 3.2.5 使用有限状态自动机搜索字符串

在文本中搜索字符串的出现对应于使用自动机识别它们，其中字符串字符标记转换序列。然而，自动机必须跳过文本开头、出现之间以及结尾的块。因此，自动机由一个接受搜索字符串的核心和处理剩余部分的循环组成。再次考虑图 3.1 中的自动机，并修改它以在文本中搜索字符串 $ac$、$abc$、$abbc$、$abbbc$ 等。我们添加两个循环：一个在开头，另一个用于返回并重新开始搜索（图 3.4）。

![](img/39cfff310d50245d61f3d39d37c665c1_79_0.png)

图 3.4 搜索字符串 *ac*、*abc*、*abbc*、*abbbc* 等。

![](img/39cfff310d50245d61f3d39d37c665c1_79_1.png)

图 3.5 一个用于在文本中搜索字符串 *ac*、*abc*、*abbc*、*abbbc* 等的自动机

这样做，我们构建了一个 NFSA，最好将其转换为 DFSA。Hopcroft 等人 (2007) 描述了此类自动机的数学特性以及为给定搜索模式集自动构建自动机的算法。他们特别指出，生成的 DFSA 具有与相应 NFSA 完全相同数量的状态。我们提供一个非正式的解决方案来确定图 3.4 中自动机的转换。

如果输入文本不以 *a* 开头，自动机必须消耗开头的字符并在起始状态上循环，直到找到一个。图 3.5 用从状态 0 到状态 1 标记为 *a* 的出转换以及其余字符的循环来表示这一点。$\Sigma - a$ 表示除 *a* 外的有限符号集。从状态 1 开始，如果文本继续是 *b* 或 *c*，自动机将继续。如果是 *a*，前面的 *a* 不是字符串的开头，但仍然有机会，因为它可以重新开始。这对应于状态 1 上的第二个循环。否则，如果下一个字符属于集合 $\Sigma - \{a, b, c\}$，自动机将返回到状态 0。如果自动机到达状态 2，则成功识别字符串。然后它返回到状态 0 并重新开始搜索，除非下一个字符是 *a*，对于这种情况，它可以直接前往状态 1。

### 3.2 有限状态自动机

![](img/39cfff310d50245d61f3d39d37c665c1_80_0.png)

图 3.6 自动机 A（左）和 B（右）

![](img/39cfff310d50245d61f3d39d37c665c1_80_1.png)

图 3.7 两个自动机的并集：A ∪ B

#### 3.2.6 有限状态自动机上的操作

FSA 可以通过一组操作进行组合。最有用的是并集、连接和闭包。

两个自动机 A 和 B 的并集或和接受或生成 A 的所有字符串和 B 的所有字符串。它表示为 A ∪ B。我们通过添加一个新的初始状态来获得它，该状态通过 ε-转换（图 3.7）连接到 A 和 B 的初始状态（图 3.6）。

A 和 B 的连接或乘积接受所有由两个字符串连接而成的字符串，其中第一个字符串被 A 接受，第二个字符串被 B 接受。它表示为 A.B。我们通过使用 ε-转换将 A 的所有最终状态连接到 B 的初始状态来获得结果自动机（图 3.8）。

自动机 A 的迭代或 Kleene 闭包接受其任意数量字符串的连接以及空字符串。它表示为 A*，其中 A* = {ε} ∪ A ∪ A.A ∪ A.A.A ∪ A.A.A.A ∪ . . . 。我们通过使用 ε-转换将 A 的最终状态连接到其初始状态并添加一个新的初始状态来获得结果自动机，如图 3.9 所示。新的初始状态使我们能够获得空字符串。

![](img/39cfff310d50245d61f3d39d37c665c1_81_0.png)

图 3.8 两个自动机的连接：A.B

![](img/39cfff310d50245d61f3d39d37c665c1_81_1.png)

图 3.9 A 的闭包

符号 Σ* 表示由字母表 Σ 生成的所有可能字符串的无限集合。其他重要的操作包括：

- 两个自动机 A ∩ B 的交集，接受所有同时被 A 和 B 接受的字符串。如果 A = (Σ, Q1, q1, F1, δ1) 且 B = (Σ, Q2, q2, F2, δ2)，则结果自动机通过状态的笛卡尔积 (Σ, Q1 × Q2, ⟨q1, q2⟩, F1 × F2, δ3) 获得，其中转换函数 δ3(⟨s1, s2⟩, i) = {(t1, t2) | t1 ∈ δ1(s1, i) ∧ t2 ∈ δ2(s2, i)}。
- 两个自动机 A − B 的差集，接受所有被 A 接受但不被 B 接受的字符串。
- 自动机 A 在 Σ* 中的补集，接受所有不被 A 接受的字符串。它表示为 Ā，其中 Ā = Σ* − A。
- 自动机 A 的反转，接受所有被 A 接受的字符串的反转字符串。

当两个自动机接受或生成完全相同的字符串集合时，它们被称为等价的。有用的等价变换可以优化计算速度或内存需求。它们包括：

- ε-消除，将初始自动机转换为没有 ε-转换的等价自动机；
- 确定化，将非确定性自动机转换为确定性自动机；
- 最小化，在等价的自动机中确定具有最少状态数的那个。

优化算法超出了本书的范围。Hopcroft 等人（2007）以及 Roche 和 Schabes（1997）对此进行了详细描述。

### 3.3 正则表达式

图 3.1 中的自动机生成或接受由一个 *a*、零个或多个 *b* 和一个 *c* 组成的字符串。我们可以使用紧凑的表示法来表示这个字符串集合：`ab*c`，其中星号表示前一个字符的任意数量。这种表示法称为正则表达式或 regex。正则表达式是描述文本中搜索模式的强大工具。尽管它们的表示法不同，但正则表达式总是可以以自动机的形式实现，反之亦然。然而，正则表达式更容易使用。

正则表达式由字面字符（即普通文本字符，如 `abc`）和元字符（如具有特殊含义的 `*`）组成。正则表达式的最简单形式是字面字符序列：字母、数字、空格或标点符号。正则表达式 `regular` 和 `Prolog` 分别匹配文本中包含的字符串 *regular* 或 *Prolog*。表 3.8 显示了使用字面字符进行模式匹配的示例。正则表达式区分大小写，并根据所使用的正则表达式语言匹配字符串的第一个实例或其在文本中的所有实例。

目前有十几种主要的正则表达式方言可自由使用。它们的共同祖先是 `grep`，它代表全局/正则表达式/打印。`grep` 及其现代版本 `egrep` 是一个标准的 Unix 工具，它打印出文件中包含给定模式的所有行。`grep` 用户界面符合 Unix 命令行风格。它由命令名（此处为 `grep`）、选项和参数组成。第一个参数是用单直引号分隔的正则表达式。接下来的参数是要搜索模式的文件：

```
grep 'regular expression' file1 file2 ... filen
```

Unix 命令：

```
grep 'abc' myFile
```

表 3.8 简单模式和匹配结果示例

| 模式 | 字符串 |
| :--- | :--- |
| `regular` | "A section on regular expressions" |
| `Prolog` | "The Prolog language" |
| `the` | "The book of the life" |

打印文件 myFile 中包含字符串 *abc* 的所有行，而

```
grep 'ab*c' myFile1 myFile2
```

打印文件 myFile1 和 myFile2 中包含字符串 *ac*、*abc*、*abbc*、*abbbc* 等的所有行。

grep 产生了相当大的影响，大多数编程语言，包括 Perl、Python、Java 和 C#，都有一个正则表达式库。所有正则表达式变体——或风格——都遵循类似的语法，但存在一些差异，这阻碍了通用兼容性。

在接下来的章节中，我们将使用 Perl 定义的语法。由于其对正则表达式的内置支持和简单性，Perl 立即被公认为脚本语言领域的真正创新，并被数百万程序员采用。可能是 Perl 使正则表达式成为主流编程技术，作为回报，这解释了为什么 Perl 正则表达式语法成为一种 *事实上的* 标准，启发了大多数现代正则表达式风格，包括 Python 的风格。遵循 Perl 的正则表达式集合也称为 *Perl 兼容正则表达式* (PCRE)。

#### 3.3.1 重复元字符

我们看到元字符 * 表示零个或多个字符的重复，如 ab*c。其他描述重复的字符是问号 ?、加号 + 和范围量词 {n,m}，它们匹配指定的出现范围（图 3.10）。星号也称为闭包运算符或 Kleene 星。

| 元字符 | 描述 | 示例 |
| :--- | :--- | :--- |
| * | 匹配前一个字符的任意次出现——零次或多次 | ac*e 匹配字符串 ae、ace、acce、accce 等，如 "The aerial acceleration alerted the ace pilot" |
| ? | 匹配前一个字符的至多一次出现——零次或一次 | ac?e 匹配 ae 和 ace，如 "The aerial acceleration alerted the ace pilot" |
| + | 匹配前一个字符的一次或多次出现 | ac+e 匹配 ace、acce、accce 等，如 "The aerial acceleration alerted the ace pilot" |
| {n} | 精确匹配前一个字符的 *n* 次出现 | ac{2}e 匹配 acce，如 "The aerial acceleration alerted the ace pilot" |
| {n,} | 匹配前一个字符的 *n* 次或更多次出现 | ac{2,}e 匹配 acce、accce 等。 |
| {n,m} | 匹配前一个字符的 *n* 到 *m* 次出现 | ac{2,4}e 匹配 acce、accce 和 acccce。 |

图 3.10 重复元字符（量词）

#### 3.3.2 点元字符

点 . 也是一个元字符，匹配字母表中除换行符外的任何字符的一次出现。例如，a.e 匹配句子中的字符串 *ale* 和 *ace*：

> The aerial acceleration alerted the ace pilot

以及 *age*、*ape*、*are*、*ate*、*awe*、*axe* 或 *aae*、*aAe*、*abe*、*aBe*、*a1e* 等。我们可以在表达式 .* 中组合点和星，以匹配任何字符字符串，直到遇到换行符。

#### 3.3.3 转义字符

如果要搜索的模式包含一个也是元字符的字符，例如“?”，我们需要使用反斜杠 \ 在其前面指示正则表达式引擎。我们看到 abc? 匹配 *ab* 和 *abc*。表达式 abc\? 匹配字符串 *abc?*。同样，abc\. 匹配字符串 *abc.*，而 a\*bc 匹配 *a*bc*。

我们称反斜杠为转义字符。它将元字符转换为字面符号。我们也可以说我们用反斜杠“引用”一个元字符。在 Python 中，我们必须对以下字符使用反斜杠转义：

```
. ^ $ * + ? { } [ ] \ | ( )
```

以按字面意思搜索它们。

事实上，反斜杠并非总是必要的，因为有时 Python 可以从上下文中猜测一个字符具有字面含义。花括号就是这种情况，Python 在表达式 {n}、{n,} 和 {n,m} 之外将其解释为字面量。无论如何，使用反斜杠转义以避免歧义总是更安全的。

#### 3.3.4 最长匹配

图 3.10 中重复元字符的描述有时会使字符串匹配变得模糊，例如字符串 aabbc 和正则表达式 a+b*，它可能有六种可能的匹配：*a*、*aa*、*ab*、*aab*、*abb* 和 *aabb*。事实上，匹配算法使用两条所有正则表达式语言通用的规则：

1. 它们在字符串中尽早匹配。
2. 它们匹配尽可能多的字符。

因此，a+b* 匹配 *aabb*，这是最长的可能匹配。重复元字符的匹配策略被称为贪婪。

#### 3.3.5 字符类

我们之前看到，点号 `.` 代表字母表中的任意字符。我们也可以定义更小的子集或**类**。方括号 `[...]` 中的字符列表可以匹配列表中的任意字符。表达式 `[abc]` 表示匹配 `a`、`b` 或 `c` 中的任意一个；`[ABCDEFGHIJKLMNOPQRSTUVWXYZ]` 表示匹配一个大写的无重音字母；`[0123456789]` 表示匹配一个数字。我们可以将字符类、字面字符和元字符组合起来，例如表达式 `[0123456789]+` 和 `[0123456789]+\.[0123456789]+`，它们分别匹配整数和小数。

字符类对于搜索有拼写差异的模式非常有用，例如 `[Cc]omputer [Ss]cience`，它可以匹配以下四种不同的字符串：

- Computer Science
- Computer science
- computer Science
- computer science

##### 否定字符类

我们可以使用脱字符 `^` 作为方括号内的第一个符号来定义字符类的补集，即不属于该类的字符。例如：

- 表达式 `[^a]` 表示匹配任何不是 *a* 的字符；
- `[^0123456789]` 表示匹配任何不是数字的字符；
- `[^ABCD]+` 表示匹配任何不包含 *A*、*B*、*C* 或 *D* 的字符串。

这类字符类也称为否定字符类。

##### 字符范围

在方括号内，我们还可以使用连字符 `-` 来指定范围。例如：

- 表达式 `[1-4]` 表示匹配数字 *1*、*2*、*3* 或 *4* 中的任意一个，而 `a[1-4]b` 可以匹配 *a1b*、*a2b*、*a3c* 和 *a4b*。
- 表达式 `[a-zàâäéèêëïîôùûüÿç]` 匹配法语和德语中任何带重音或不带重音的小写字母。

##### 元字符

在字符类内部，连字符是一个表示范围的元字符。如果我们想将其作为普通字符进行搜索并包含在类中，需要用反斜杠进行转义，像这样：`\-`。表达式 `[1\-4]` 表示匹配字符 `1`、`-` 或 `4` 中的任意一个。

除了连字符，字符类中使用的其他元字符还有：右方括号 `]`、反斜杠 `\`、脱字符 `^` 和美元符号 `$`。对于脱字符，需要转义才能在字符类中被视为普通字符。然而，当它们处于明确的位置时，即使没有转义符号，Python 也能正确解释。例如，如果脱字符不是左括号后的第一个字符，Python 会将其识别为普通字符。表达式 `[a^b]` 匹配 `a`、`^` 或 `b` 中的任意一个。

##### 预定义字符类

大多数正则表达式引擎（如 Perl、Java、POSIX）都有预定义的字符类。表 3.10 列出了在 Python 程序中可能遇到的一些。有些类被所有正则表达式变体采用，而有些则更具体。它们的定义也可能不同。例如，`\w+` 在 Python 中会匹配带重音的字母，但在 Perl 或 Java 中则不会。如有疑问，请参考相应文档。

Python 的正则表达式模块还使用 `\p{class}` 结构定义了作为属性的类，用于匹配类中的符号，以及 `\P{class}` 用于匹配不在类中的符号。Python 使用 Unicode 标准定义的类别来命名这些属性或类，我们将在第 4 章《编码与标注方案》中进行回顾。作为一条规则，你应该始终优先使用 Unicode 类。它们在不同编程语言中会产生相同的结果，并且能让你更轻松地处理非拉丁文字。

**表 3.10** 一些预定义字符类及其在 Perl 中的定义（引自 Wall 等人，2000 年）。这些类在 Python 的正则表达式模块中也可用。但请注意，`\w` 类的内容在 Python 中有所不同，因为它包含了带重音的字符。始终优先使用带有 `\p{...}` 表示法的 Unicode 类，我们将在第 4 章《编码与标注方案》中看到。

| 表达式 | 描述 | 等价形式 |
| :--- | :--- | :--- |
| \w | 任何单词字符：字母、数字或下划线 | [a-zA-Z0-9_] |
| \W | 任何非单词字符 | [^\w] |
| \s | 任何空白字符：空格、制表符、换行符、回车符或换页符 | [ \t\n\r\f] |
| \S | 任何非空白字符 | [^\s] |
| \d | 任何数字 | [0-9] |
| \D | 任何非数字 | [^0-9] |
| \p{L} | 任何 Unicode 字母。包括带重音的字母 | |
| \P{L} | 任何 Unicode 非字母 | |
| \p{Ll} | 任何 Unicode 小写字母。包括带重音的字母 | |
| \p{Lu} | 任何 Unicode 大写字母。包括带重音的字母 | |
| \p{N} | 任何 Unicode 数字 | |
| \p{P} | 任何 Unicode 标点符号 | |

**表 3.11** Python 中匹配不可打印字符的一些元字符。

| 元字符 | 描述 | 示例 |
| :--- | :--- | :--- |
| ^ | 匹配字符串的开头 | ^ab*c 匹配 ac、abc、abbc、abbbc 等，当它们位于字符串开头时 |
| $ | 匹配字符串的结尾 | ab?c$ 匹配 ac 和 abc，当它们位于字符串结尾时 |
| \b | 匹配单词边界 | \babc 匹配 abcd 但不匹配 dabc<br>bcd\b 匹配 abcd 但不匹配 abcde |

#### 3.3.6 不可打印符号或位置

一些元字符匹配位置和不可打印符号。位置或**锚点**允许我们搜索具有特定位置的模式。它们分别使用脱字符 `^` 和美元符号 `$` 来编码字符串的开始和结束。

表达式 `^Chapter` 匹配以 *Chapter* 开头的字符串，`[0-9]+$` 匹配以数字结尾的字符串。我们可以将两者组合成 `^Chapter [0-9]+$`，它匹配仅由 *Chapter* 一词和一个数字组成的字符串，例如 *Chapter 3*。

命令行逐行读取文件

```
egrep '^[aeiou]+$' file
```

并匹配 *file* 中仅包含元音的行。

类似地，在 Python 中，锚点 `\b` 匹配单词边界。表达式 `\bace` 匹配 *aces* 和 *acetylene* 但不匹配 *place*。相反，`ace\b` 匹配 *place* 但不匹配 *aces* 或 *acetylene*。表达式 `\bact\b` 精确匹配单词 *act*，而不匹配 *react* 或 *acted*。表 3.11 总结了锚点和一些不可打印字符。

从表 3.11 和 2.1 中，你可能已经注意到元字符 `\b` 有两种不同的含义：在正则表达式中表示单词边界，或在 Python 字符串中表示退格符。事实上，它的解释取决于上下文：在字符类中它是退格符；否则，它匹配单词边界。

#### 3.3.7 并集与布尔运算符

我们已经回顾了编写正则表达式的基本结构。一个强大的特性是，我们还可以像处理自动机一样，使用运算符组合表达式。用数学术语来说，我们说它们定义了一种代数。用一个更简单的类比来说，这意味着我们可以像处理算术表达式一样排列正则表达式。例如，这意味着重复元字符 `*` 或 `+` 不仅可以应用于前一个字符，还可以应用于前一个正则表达式。这极大地简化了复杂表达式的设计，使其非常灵活。

在某些情况下，贪婪策略并不合适。为了在网页中显示句子
They match **as early** and **as many** characters as they can.
并将两个短语设置为粗体，我们需要特定的标签，我们将它们插入源文件中。使用网页语言 HTML，该句子可能被标注为

```
They match <b>as early</b> and <b>as many</b> characters as
they can.
```

其中 `<b>` 和 `</b>` 分别标记粗体短语的开始和结束。（我们将在第 4 章《编码与标注方案》中更详细地了解标注框架。）

一个用于搜索和提取粗体短语的正则表达式可能是：

```
<b>.*</b>
```

不幸的是，将此正则表达式应用于该句子将匹配一个单一的字符串：

```
<b>as early</b> and <b>as many</b>
```

这不是我们想要的。事实上，这并不奇怪。正如我们所看到的，正则表达式引擎会尽可能早地匹配，即从第一个 `<b>` 开始，并尽可能多地匹配字符直到第二个 `</b>`。

一个可能的解决方案是修改重复元字符的行为，使其变得“懒惰”。它们将随后消耗尽可能少的字符。我们通过在重复元字符后附加一个问号来创建其懒惰变体（表 3.9）。正则表达式

```
<b>.*?</b>
```

将匹配两个预期的字符串，

```
<b>as early</b> and <b>as many</b>.
```

**表 3.9** 懒惰元字符。

| 元字符 | 描述 |
| :--- | :--- |
| `*?` | 匹配前一个字符的任意次出现——零次或多次 |
| `??` | 匹配前一个字符的至多一次出现——零次或一次 |
| `+?` | 匹配前一个字符的一次或多次出现 |
| `{n}?` | 精确匹配前一个字符的 *n* 次出现 |
| `{n,}?` | 匹配前一个字符的 *n* 次或更多次出现 |
| `{n,m}?` | 匹配前一个字符的 *n* 到 *m* 次出现 |

正则表达式语言使用三种主要运算符。其中两种我们已经熟悉。第一种是克林星号或闭包，用 `*` 表示。第二种是连接运算，通常不显式表示。它隐含在像 `abc` 这样的字符串中，即字符 `a`、`b` 和 `c` 的连接。要连接单词 `computer`、一个空格符号和 `science`，我们只需将它们写成一行：`computer science`。

第三种运算是并集，用 `|` 表示。表达式 `a|b` 表示 `a` 或 `b`。我们看到正则表达式 `[Cc]omputer [Ss]cience` 可以匹配四个字符串。我们可以使用并集运算符重写一个等价的表达式：`Computer Science|Computer science|computer Science|computer science`。并集也称为交替，因为相应的表达式可以匹配其中任何一个选项，这里是四个。

#### 3.3.8 运算符组合与优先级

正则表达式和运算符使用括号进行分组。如果我们省略括号，表达式将遵循优先级和结合性规则。表达式 `a|bc` 匹配字符串 `a` 和 `bc`，因为连接运算符的优先级高于并集。换句话说，连接比并集更紧密地绑定字符。如果我们想要一个匹配字符串 `ac` 和 `bc` 的表达式，我们需要括号 `(a|b)c`。

让我们检查另一个优先级的例子。我们使用四个字符串的并集重写了表达式 `[Cc]omputer [Ss]cience`。由于表达式之间的差异仅在于首字母，我们可以尝试将这个并集修改为更紧凑的形式。字符类 `[Cc]` 等同于交替 `C|c`，匹配 `C` 或 `c`。一个尝试性的表达式可能是 `C|c omputer S|science`。但它不会匹配所需的字符串；由于运算符优先级，它会找到 `C`、`computer S` 或 `science` 的出现。我们需要括号来分组交替 `(C|c)omputer (S|s)ciene`，从而匹配四个预期的字符串。

三种主要运算符并集、连接和闭包的优先级顺序如下：

1.  闭包和其他重复运算符（最高）；
2.  连接、行和词边界；
3.  并集（最低）。

这意味着 `abc*` 描述集合 `ab`、`abc`、`abcc`、`abccc` 等。要重复模式 `abc`，我们需要括号；表达式 `(abc)*` 对应于 `abc`、`abcabc`、`abcabcabc` 等。

### 3.4 使用正则表达式编程

我们看到正则表达式是定义和搜索文本中模式的工具。如果我们想用它们进行更精细的文本处理，如翻译字符、替换单词或计数，我们需要将它们整合到一个成熟的编程语言中。我们现在以及下一章将描述 Python 中的正则表达式实现。

两个主要的正则表达式操作是匹配和替换。它们通常使用 Perl 正则表达式表示法进行简写，其中：

-   `m/pattern/` 结构表示使用正则表达式 `pattern` 进行匹配操作。
-   `s/pattern/replacement/` 结构是替换操作。此语句匹配 `pattern` 的第一次出现，并将其替换为 `replacement` 字符串。
-   我们可以在 `m//` 和 `s///` 结构的最后一个 `/` 之后添加一系列修饰符。例如，如果我们想替换模式的所有出现，我们使用 `g` 修饰符，其中 `g` 代表全局：`s/pattern/replacement/g`。

Python 有两个由 `re` 和 `regex` 模块提供的正则表达式引擎。第一个是标准引擎，而第二个具有扩展的 Unicode 功能。在 Unicode 之外，它们具有相似的属性，并且大致可以互换。由于 Unicode 在自然语言处理中无处不在，我们将使用 `regex`，语句如下：

```
import regex as re
```

#### 3.4.1 匹配

##### `m/pattern/` 运算符

匹配操作 `m/pattern/` 使用 `re.search()` 函数执行，该函数有两个参数：要搜索的模式 `pattern` 和一个字符串。它返回字符串中第一个匹配的对象，如果没有匹配则返回 `None`。

下一个程序将 `m/ac*e/` 应用于字符串 *The aerial acceleration alerted the ace pilot*，如图 3.10 所示：

```
import regex as re

line = 'The aerial acceleration alerted the ace pilot'
match = re.search('ac*e', line)
match    # <regex.Match object; span=(4, 6), match='ae'>
```

并找到一个从索引 4 到 6 的匹配对象，值为 `ae`。

我们使用 `group()` 方法访问匹配的模式：
`match.group()` # ae

##### m/pattern/g 运算符

`re.search()` 函数在第一次匹配后停止。如果我们想实现 `m/pattern/g`，找到所有匹配并将其作为字符串列表返回，我们使用 `findall()` 代替：
`match_list = re.findall('ac*e', line)` # ['ae', 'acce', 'ace']
或者使用 `finditer()` 迭代器返回所有匹配对象：
`match_iter = re.finditer('ac*e', line)`
`list(match_iter)`
# [<regex.Match object; span=(4, 6), match='ae'>,
# <regex.Match object; span=(11, 15), match='acce'>,
# <regex.Match object; span=(36, 39), match='ace'>]

#### 3.4.2 一个简化的 grep 程序

在第 3.3 节中，我们使用 `grep` 命令读取文件、搜索表达式并打印找到它的行。我们现在将编写一个 minigrep 程序，使用作为参数给出的模式（例如 `ac*e`）来复制此功能。从 Unix 终端，我们将使用以下命令运行 Python 程序：
`python 03_minigrep.py 'ac*e' <file_name`
我们使用循环读取行，并使用 `re.search()` 函数实现 `m/pattern/`：
`import regex as re`
`import sys`
`pattern = sys.argv[1]`
`for line in sys.stdin:`
`    if re.search(pattern, line): # m/pattern/`
`        print('-> ' + line, end='')`
该程序首先从命令行参数 `sys.argv[1]` 中提取要匹配的模式。然后循环从标准输入 `sys.stdin` 读取，并将输入中的当前行分配给 `line` 变量。`for` 语句读取所有行，直到遇到文件结束。`re.search()` 在 `line` 中搜索模式并返回第一个匹配的对象，如果没有匹配则返回 `None`。`if` 语句告诉程序在输入包含模式时打印输入。

#### 3.4.3 匹配修饰符

`re.search()` 函数支持一组标志作为第三个参数，用于修改匹配操作。这些标志等同于 Perl 的 `m/pattern/modifiers`。查找模式所有出现的 `re.findall()` 和 `re.finditer()` 具有与 `re.search()` 相同的标志。我们看到它们等同于 PCRE 框架中的 `m/pattern/g`（全局）修饰符。

有用的修饰符包括：

-   不区分大小写：`i`。指令 `m/pattern/i` 在目标字符串中搜索 `pattern`，无论其大小写。在 Python 中，这对应于标志：`re.I`。
-   多行：`m`（Python 中为 `re.M`）。默认情况下，锚点 `^` 和 `$` 匹配输入字符串的开头和结尾。指令 `m/pattern/m` 将输入字符串视为由换行符分隔的多行，其中锚点 `^` 和 `$` 匹配字符串中任何行的开头和结尾。
-   单行：`s`（Python 中为 `re.S`）。通常，点符号 `.` 不匹配换行符。`s` 修饰符使指令 `m/pattern/s` 中的点匹配任何字符，包括换行符。

修饰符可以按任何顺序分组，例如 `m/pattern/im`，或 `m/pattern/sm`，其中 `pattern` 中的点匹配任何字符，锚点 `^` 和 `$` 仅匹配换行符之后和之前。

在 Python 中，修饰符（称为标志）指定为由竖线 `|` 分隔的序列。

下一个程序将模式 `m/^S/g` 和 `m/^s/g` 应用于文本：如果 `S` 或 `s` 开始一个字符串，则打印它们。

```
iliad_opening = """Sing, O goddess, the anger of Achilles
son of Peleus, that brought countless ills upon the Achaeans.
""".strip()

re.findall('^S', iliad_opening)  # m/^S/g
                          # ['S']
re.findall('^s', iliad_opening)  # m/^s/g
                          # []
```

只有 `S` 开始字符串。第二个 `findall()` 返回一个空列表。我们现在添加不区分大小写的修饰符：

```
re.findall('^s', iliad_opening, re.I)  # m/^s/ig
                          # ['S']
```

我们再次匹配 `S`，但不是 `s`，因为它开始一行，而不是字符串。为了同时匹配两者，我们添加多行修饰符：

```
re.findall('^s', iliad_opening, re.I | re.M)  # m/^s/img
                          # ['S', 's']
```

我们现在匹配 `S` 和 `s`。

我们可以使用 `finditer()` 迭代器来替代 `findall()`：

```
match_list = re.finditer('s', iliad_opening, re.I | re.M)
list(match_list)
# [<regex.Match object; span=(0, 1), match='S'>,
#  <regex.Match object; span=(40, 41), match='s'>]
```

#### 3.4.4 替换

Python 使用 `re.sub()` 函数来替换模式。它有三个参数：`pattern`（模式）、`replacement`（替换内容）和 `string`（要进行替换的字符串）。它返回一个新字符串，默认情况下，它会将 `string` 中所有匹配 `pattern` 的内容替换为 `replacement`。此外，第四个参数 `count` 指定最大替换次数，第五个参数 `flags` 指定匹配修饰符。

我们将编写一个程序，将 `iliad_opening` 中所有出现的 `es+` 替换为 `EZ`。这对应于 `s/es+/EZ/g` 操作：

```
re.sub('es+', 'EZ', iliad_opening)
# Sing, O goddEZ, the anger of AchillEZ
# son of Peleus, that brought countlEZ ills upon ...
```

如果我们只想替换第一次出现的内容，则使用以下语句：

```
# 替换第一次出现的内容
line = re.sub('es+', 'EZ', iliad_opening, 1) # s/es+/EZ/
```

#### 3.4.5 反向引用

有时保留对匹配模式或其部分的引用很有用。例如，再次使用句子 *The aerial acceleration alerted the ace pilot* 和模式 `ac+e`，我们有：

```
re.search('ac+e', line)
# <regex.Match object; span=(11, 15), match='acce'>
```

然而，我们事先不知道 `c+` 模式会匹配多少个 `c` 字母。为了告诉 Python 记住它，我们在这个模式周围加上括号。这被称为捕获组：它创建一个缓冲区来保存该模式，我们通过序列 `\1` 来引用它。我们通过匹配对象的 `group(1)` 方法访问其值：

```
match = re.search('a(c+)e', line)
match.group(1)    # 'cc'
```

在当前的 `regex` 实现中，我们最多可以创建 99 个捕获组。当 Python 遇到左括号时，它会分配一个新的缓冲区，并通过引用 `\1`、`\2`、`\3` 等来引用它。第一对括号对应于 \1，第二对对应于 \2，第三对对应于 \3，依此类推。一旦模式被应用，`\<digit>` 引用将通过 group(<digit>) 返回：

```
match_object.group(1)
match_object.group(2)
match_object.group(3)
```

等等。
让我们将初始模式从 ac+e 改为 .c+e。为了记住点号匹配的内容的值，我们也给它加上括号，同时给 c+ 加上括号，我们得到：

```
match = re.search('(.) (c+)e', line)
match.group(1)    # 'a'
match.group(2)    # 'cc'
```

#### 3.4.6 模式中的反向引用

我们甚至可以在模式中使用反向引用。例如，假设我们想要找到三个相同字符的序列，这对应于匹配一个字符并检查接下来的两个字符是否与第一个字符相同。

指令 `m/(.)\1\1/` 匹配这样的序列。与上一节一样，我们调用返回的匹配对象的 `group(1)` 方法来获取缓冲区中的值。让我们将其应用于 `acceleration` 字符串（注意三个 c）：

```
match = re.search(r'(.)\1\1', 'acceleration')
match.group(1)    # 'c'
```

#### 3.4.7 原始字符串

在 `r'(.)\1\1'` 模式中，我们添加了 `r` 前缀，表示它是一个原始字符串。这是为了防止 Python 将 `'\1'` 解释为字符的八进制值。

总的来说，Python 的正则表达式语法遵循 Perl 的语法。然而，Python 中的转义字符 `\`（在第 2.4.4 节中描述）与 Perl 正则表达式中第 3.3.3 节的转义元字符含义不同。将 Perl 的语法移植到 Python 正则表达式中导致了 Python 文档中称为“反斜杠瘟疫”的混淆。为了补救这一点，并稍微简化一下，原始字符串告诉 Python 将字符串解释为 Perl 正则表达式。

以下是 Python 解释不带和带 `r` 前缀字符串的几个示例：

```
'\1'      # 字符代码 '\x01' (ASCII)
'\141'    # 字符代码 'a'
r'\1'     # '\1'
r'\141'   # '\141'
```

#### 3.4.8 Python 转义序列

除了正则表达式转义序列外，我们还可以使用表 2.1 中定义的 Python 转义序列来匹配不可打印或数字编码的字符。

例如，使用 Unicode 数字类的正则表达式

```
m/\p{N}+\t\p{N}+/
```

匹配由制表符分隔的两个整数。应用于字符串 *Frequencies: 100 200 300* 的等效 Python 代码产生：

```
re.search(r'\p{N}+\t\p{N}+', 'Frequencies: 100 200 300')
# <regex.Match object; span=(13, 20), match='100\t200'>
```

#### 3.4.9 反向引用与替换

我们最终可以在替换中使用反向引用。例如，让我们编写一个程序来提取像这样的短语中的货币表达式：

We'll buy it for $72.40

下面的正则表达式匹配以美元符号开头的金额，并在整数部分和小数部分周围加上括号：

```
m/\$ *([0-9]+)\.?([0-9]*)/
```

我们在 Python 中使用 `group()` 提取这两个部分：

```
price = "We'll buy it for $72.40"
match = re.search(r'\$ *([0-9]+)\.?([0-9]*)', price)
match.group()          # '$72.40' 整个匹配
match.group(1)         # '72' 第一组
match.group(2)         # '40' 第二组
```

我们可以在替换中直接使用这些反向引用。下一个指令匹配以美元符号表示的小数金额，并在替换字符串中用单词 *dollars* 和 *cents* 替换它们：

```
s/\$ *([0-9]+)\.?([0-9]*)/\1 dollars and \2 cents/g
```

在 Python 中：

```
price = "We'll buy it for $72.40"
re.sub(r'\$ *([0-9]+)\.?([0-9]*)',
       r'\1 dollars and \2 cents', price)
# We'll buy it for 72 dollars and 40 cents
```

#### 3.4.10 匹配对象

我们在第 3.4.1 节中看到，`search()` 操作的结果是匹配对象。我们使用它们的 `group()` 方法来返回匹配的组，其中：

- `match_object.group()` 或 `match_object.group(0)` 返回整个匹配；
- `match_object.group(n)` 返回第 n 个带括号的子组。

此外，`match_object.groups()` 返回一个包含所有组的元组，而 `match_object.string` 实例变量包含输入字符串。

```
price = "We'll buy it for $72.40"
match = re.search(r'\$ *([0-9]+)\.?([0-9]*)', price)
match.string            # We'll buy it for $72.40
match.groups()          # ('72', '40')
```

我们使用以下函数提取匹配子字符串的位置：

```
match_object.start([group])
match_object.end([group])
```

其中 `[group]` 是组编号，0 或无参数表示整个匹配的子字符串。我们可以将它们与切片一起使用，以提取匹配模式之前和之后的字符串，如本程序所示：

```
odyssey_opening = """Tell me, O muse, of that ingenious hero
    who travelled far and wide after he had sacked
    the famous town of Troy.""".strip()

match = re.search(',.*,', odyssey_opening, re.S)
odyssey_opening[0:match.start()]            # 'Tell me'
odyssey_opening[match.start():match.end()]  # ', O muse,'
odyssey_opening[match.end():]    # 'of that ingenious hero
                                #  who travelled far and wide after he had sacked
                                #  the famous town of Troy.'
```

#### 3.4.11 可参数化的正则表达式

我们经常需要从参数创建正则表达式，就像第 3.4.2 节中的 minigrep 程序一样。这对应于一个返回正则表达式的函数。对于 minigrep，该函数很简单，因为它直接使用模式。让我们看一个更复杂的例子，使用一个模式来匹配字符串左右两侧一定数量的字符：

```
'.{0,width}string.{0,width}'
```

其中 `string` 和 `width` 是函数参数，例如：

```
string = 'my string'
width = 20
```

为了解决这个问题，我们可以使用 `str.format()`（参见第 2.4.5 节）。在我们的例子中，函数

```
def make_regex(string, width):
    return ('.{{0,{width}}}{string}.{{0,{width}}}'
            .format(string=string, width=width))
```

将变量替换为它们的值，产生

```
'.{0,20}my string.{0,20}'
```

它匹配字符串 *my string*，左右各有 0 到 20 个字符。注意，我们通过加倍花括号来转义字面花括号。

如果 *string* 包含元字符，例如 *my string.* 中的点，我们需要转义它们，如：`my string\.`。否则，点将匹配任何字符。我们可以使用 `re.escape(string)` 自动完成此操作，如：

```
string = 'my string.'
re.escape(string)
# 'my\ string\.'
```

注意 `re.escape()` 也会转义空格。

我们将这一行添加到函数中，以便转义元字符：

```
def make_regex(string, width):
    string = re.escape(string)
    return ('.{{0,{width}}}{string}.{{0,{width}}}'
            .format(string=string, width=width))
```

将此正则表达式应用于 *Odyssey*，字符串为 *Penelope*，得到：

```
pattern = make_regex('Penelope', 15)
re.search(pattern, odyssey, re.S).group()
# ' of his\nmother Penelope, who persist i'
```

### 3.5 查找语料库索引

在语料库中查找单词、表达式或更一般地任何字符串的索引，使用 Python 很容易获得。在我们的程序中，我们将语料库表示为一个大的字符串，而索引查找将简单地包括将我们搜索的模式作为整个列表的子字符串进行匹配。因此，无需考虑语料库的结构，即它是由空格、单词、句子还是段落组成的。

为了方便输入索引行参数——文件名、搜索模式以及索引行的跨度大小——我们将设计一个Python程序，使其能够从命令行读取这些参数，如下所示：

```
python concordance.py corpus.txt pattern 15
```

这些参数由操作系统以列表形式传递给Python。
现在，让我们编写一个受Cooper（1999）启发的索引行程序。我们在命令行中使用三个参数：文件名、搜索模式和跨度大小。Python读取它们并将其存储在一个名为`sys.argv[1:]`的保留列表中。我们将这些参数分别赋值给`file_name`、`pattern`和`width`。

我们使用`open()`函数打开文件，读取所有文本并将其赋值给`text`变量。如果`open()`失败，程序将使用`except`退出，并打印一条消息通知我们无法打开文件。

除了单个单词，我们可能还想搜索短语的索引行，例如*the Achaeans*。根据文本格式，短语中的单词可能在同一行，也可能分布在两行文本中，如下所示：

```
I see that the Achaeans are subject to you in great
multitudes.
...
the banks of the river Sangarius; I was their ally,
and with them when the Amazons, peers of men, came up
against them, but even they were not so many as the
Achaeans."
```

Python字符串`'the Achaeans'`与文本中该短语的第一次出现匹配，但与第二次出现不匹配，因为这两个单词被换行符分隔了。
有两种方法可以解决这个问题：

1.  我们可以修改`pattern`（要搜索的短语），使其能够跨换行符、制表符或空格序列进行匹配。为此，我们将`pattern`中的空格序列替换为通用的空白字符类：`s/ +/\s+/g`。
2.  第二种可能性是规范化文本`text`，将文本中的换行符和所有类型的空白符替换为标准空格：
    `s/\s+/ /g`。

两种解决方案都能处理标记换行符的多种约定，其中最常用的两种是Unix和Windows分别采用的`\n`和`\r\n`。此外，文本规范化使得格式化索引行输出和打印结果更加容易。在我们的程序中，我们将保留这两条指令，尽管它们有些冗余。

最后，我们编写一个正则表达式来搜索模式。为了在`text`中找到所有索引行，我们使用一个`for`循环和`re.finditer()`方法，该方法以迭代器的形式返回所有匹配对象。我们使用匹配对象的起始和结束索引来提取并打印左右上下文。

```
import re
import sys
[file_name, pattern, width] = sys.argv[1:]
width = int(width)
try:
    text = open(file_name).read()
except:
    print('Could not open file', file_name)
    exit(0)

# spaces match tabs and newlines
pattern = re.sub(' ', r'\s+', pattern)
# line breaks and blank sequences are replaced by spaces
text = re.sub(r'\s+', ' ', text)

for match in re.finditer(pattern, text):
    print(text[match.start() - width:match.end() + width])
```

现在让我们运行命令：

```
python concordance.py odyssey.txt Penelope 25
```

he suitors of his mother Penelope, who persist in eating u
ace dying out yet, while Penelope has such a fine son as y
laid upon the Achaeans. Penelope, daughter of Icarius, he
blood of Ulysses and of Penelope in your veins I see no l
his long-suffering wife Penelope, and his son Telemachus,
ngs. It was not long ere Penelope came to know what the su
he threshold of her room Penelope said: "Medon, what have

### 3.6 前瞻与后顾

`finditer()`函数与`findall()`一样，从左到右扫描文本并找到所有不重叠的匹配项。如果我们用以下模式匹配一个字符串及其左右上下文：

```
'.{0,20}my string.{0,20}'
```

搜索将从匹配项的结束索引处重新开始（参见第3.4.10节）。

这种不重叠匹配意味着，当两个`my string`出现之间的间隔小于右上下文宽度`width`时，它将跳过第二个匹配项。在下面的摘录中，*Hector*的两次出现相隔六个字符：

> Meanwhile great Ajax kept on trying to drive a spear into *Hector*, but *Hector* was so skilful that he held his broad shoulders well under cover of his ox-hide shield, ever on the look-out for the whizzing of the arrows and the heavy thud of the spears.

使用上述正则表达式和宽度为20个字符搜索*Hector*将错过第二次出现。下面的代码：

```
lookahead_text = 'Meanwhile great Ajax...'
pattern = make_regex(string, width)

for match in re.finditer(pattern, lookahead_text):
    print(match.group())
```

输出：
    drive a spear into Hector, but Hector was so
但没有第二个匹配项。

为了显示这两行，我们需要一种特殊的匹配，称为**前瞻**，它告诉正则表达式向右匹配*width*个字符，但不推进结束索引。这种前瞻匹配由`(?>=...)`结构表示。

我们需要的正则表达式是：
    `(.{0,20}Hector(?>=.{0,20}))`

然而，反向引用不会捕获前瞻部分，我们需要通过在结构内用括号将其括起来来创建一个特定的捕获组以便访问它：
    `.{0,20}Hector(?>=(.{0,20}))`

对应于匹配对象的左侧部分存储在`group(0)`中，而右侧的前瞻部分存储在`group(1)`中。

类似地，如果我们想提取左上下文，我们需要一个后顾结构，语法为：`(?><=...)`。最终，这得到正则表达式：
    `la_pattern = '(?><=(.{0,20}))Hector(?>=(.{0,20}))'`

并运行循环：

```
for match in re.finditer(la_pattern, lookahead_text):
    print(match.group(1), match.group(0), match.group(2))
```

我们现在得到这两行：
    drive a spear into Hector , but Hector was so
    ar into Hector, but Hector was so skilful that

### 3.7 近似字符串匹配

到目前为止，我们一直使用正则表达式来匹配精确的模式。然而，在许多应用中，例如拼写检查器，我们需要扩展匹配范围以搜索一组相关的模式或字符串。在本节中，我们将回顾执行近似或不精确字符串匹配的技术。

#### 3.7.1 编辑操作

创建一组相关字符串的常用方法是应用一系列编辑操作，将源字符串*s*转换为目标字符串*t*。这些操作从左到右执行，使用两个指针标记两个字符串中下一个要编辑的字符的位置：

-   复制操作是最简单的。它将源字符串的当前字符复制到目标字符串。显然，重复复制操作会产生相等的源字符串和目标字符串。
-   替换将源字符串中的一个字符替换为目标字符串中的一个新字符。源字符串和目标字符串中的指针都增加一。
-   插入在目标字符串中插入一个新字符。目标字符串中的指针增加一，但源字符串中的指针不变。
-   删除删除目标字符串中的当前字符，即当前字符不被复制到目标字符串中。源字符串中的指针增加一，但目标字符串中的指针不变。
-   反转（或转置）复制源字符串的两个相邻字符并在目标字符串中交换它们的位置。指针增加两个字符。

Kernighan等人（1990）用拼写错误的单词*acress*及其可能的更正（表3.12）说明了这些操作。他们从更正的角度命名了这些转换，而不是从拼写错误的角度。

**表3.12** 排版错误（拼写错误）和更正。字符串相差一个操作。更正是源，拼写错误是目标。除非另有说明，其他操作只是复制。摘自Kernighan等人（1990）

| 拼写错误（目标） | 更正（源） | 源 | 目标 | 位置 | 操作 |
|---|---|---|---|---|---|
| acress | actress | - | t | 2 | 删除 |
| acress | cress | a | - | 0 | 插入 |
| acress | caress | ac | ca | 0 | 转置 |
| acress | access | r | c | 2 | 替换 |
| acress | across | e | o | 3 | 替换 |
| acress | acres | s | - | 4 | 插入 |
| acress | acres | s | - | 5 | 插入 |

#### 3.7.2 用于拼写检查的编辑操作

拼写检查器识别文本中拼写错误或未知的单词。它们是无处不在的工具，我们现在几乎在所有文字处理器、消息应用程序、编辑器等中都能找到。拼写检查器从一个预定义的正确单词词汇表（或词典）开始，从左到右扫描单词，在词典中查找它们，并为词汇表之外的单词（假定是拼写错误）建议更正。

给定一个拼写错误，拼写检查器会从其词汇表中找到在编辑距离上接近的单词。为此，它们通常对拼写错误的单词应用编辑操作，以找到词汇表中编辑距离最小的单词。

拼写错误会生成一组新的字符串，称为“编辑词”。然后，他们在词典中查找这些编辑词，丢弃未知的词，并将剩余的词作为可能的更正建议提供给用户。

如果我们只允许对长度为 $n$ 的源字符串进行一次编辑操作，并且考虑一个包含26个无重音字母的字母表，那么删除操作将生成 $n$ 个新字符串；插入操作生成 $(n + 1) \times 26$ 个字符串；替换操作生成 $n \times 25$ 个；而转置操作生成 $n - 1$ 个新字符串。在接下来的章节中，我们将探讨如何在Python中生成这些候选词。

在Python中生成更正候选词很容易。我们在此提出一个由Norvig (2007)$^1$ 实现的方案，它使用了列表推导式：每个编辑操作对应一个推导式：删除、转置、替换和插入。`edits1()` 函数首先在所有可能的位置分割输入（即未知单词），然后对分割后的列表应用这些操作。描述见第2.10节。最后，`set()` 函数返回一个唯一候选词的列表。

```
alphabet = 'abcdefghijklmnopqrstuvwxyz'

def edits1(word):
    splits = [(word[:i], word[i:])
              for i in range(len(word) + 1)]
    deletes = [a + b[1:] for a, b in splits if b]
    transposes = [a + b[1] + b[0] + b[2:]
                  for a, b in splits if len(b) > 1]
    replaces = [a + c + b[1:]
                for a, b in splits for c in alphabet if b]
    inserts = [a + c + b for a, b in splits for c in alphabet]
    return set(deletes + transposes + replaces + inserts)
```

对 *acress* 应用 `edits1()` 会返回一个包含336个唯一候选词的列表，其中包括表3.12中的词典单词以及超过330个其他字符串，例如：*aeress*、*hacress*、*acrecs*、*acrehss*、*acwress*、*acrses* 等。

那么，我们如何从完整的编辑词集合中提取可接受的单词呢？在他的程序中，Norvig (2007) 使用了一个包含100万单词的语料库来构建词汇表（执行此操作的程序见第9.4.2节）；候选词会在这个词典中查找以找到可能的更正。当存在多个有效候选词时，Norvig (2007) 根据他在语料库中观察到的频率对它们进行排序。

对于 *acress*，编辑操作产生了以下五个可能的更正，其中数字是单词在语料库中的频率：

{'caress':4, 'across':223, 'access':57, 'acres':37, 'actress':8}

拼写检查器建议 *across* 作为更正，因为它是频率最高的单词。我们还注意到 *cress* 不在列表中，因为这个词不在语料库中。

如果 `edits1()` 没有生成任何已知单词，我们可以将其重新应用于编辑词列表。研究表明，大多数拼写错误可以通过少于两次编辑操作来纠正（Norvig, 2007）。

#### 3.7.3 最小编辑距离

与编辑操作互补，编辑距离衡量字符串之间的相似性。它们为每个编辑操作分配一个成本，通常复制操作为0，删除和插入操作为1。替换和转置操作都对应一次插入和一次删除。由此我们可以推断，它们各自的成本为2。编辑距离表示源字符串与目标字符串之间的距离：距离越低，字符串越接近。

给定一组编辑操作，最小编辑距离是将源字符串转换为目标字符串所需成本最小的操作序列。如果我们限制操作为复制/替换、插入和删除，我们可以使用一个表格来表示编辑操作，其中表格中某个位置的距离是从已计算的相邻位置的距离推导出来的。这由以下公式表示：

$$edit\_distance(i, j) = \min \begin{pmatrix} edit\_distance(i - 1, j) + del\_cost \\ edit\_distance(i - 1, j - 1) + subst\_cost \\ edit\_distance(i, j - 1) + ins\_cost \end{pmatrix}.$$

第一行和第一列的边界条件对应于一系列删除和插入操作。它们定义为 $edit\_distance(i, 0) = i$ 和 $edit\_distance(0, j) = j$。

我们通过从字符串开头（左下角）开始遍历表格来计算单元格的值，并向上和向右移动，从已知值的单元格填充相邻单元格。图3.11中的箭头代表三种编辑操作，表3.13显示了将 *language* 转换为 *lineage* 的距离。最小编辑距离的值为5，显示在表格的右上角。

最小编辑距离算法是**动态规划**技术的一部分。它们的原理相对简单。它们使用表格来表示数据，并通过组合子问题的解决方案来解决特定点的问题。动态规划是一个通用术语，涵盖了一系列在优化中广泛使用的方法。

![](img/39cfff310d50245d61f3d39d37c665c1_103_0.png)

#### 3.7.4 在Python中计算最小编辑距离

要在Python中实现最小编辑距离，我们使用 `len()` 计算源字符串和目标字符串的长度，将表格创建为列表的列表，初始化第一行和第一列，并使用编辑距离方程填充表格：

```
[source, target] = ('language', 'lineage')

length_s = len(source) + 1
length_t = len(target) + 1

# Initialize first row and column
table = [None] * length_s

for i in range(length_s):
    table[i] = [None] * length_t
    table[i][0] = i
for j in range(length_t):
    table[0][j] = j

# Fills the table. Start index of rows and columns is 1
for i in range(1, length_s):
    for j in range(1, length_t):
        # Is it a copy or a substitution?
        cost = 0 if source[i - 1] == target[j - 1] else 2
        # Computes the minimum
        minimum = table[i - 1][j - 1] + cost
        if minimum > table[i][j - 1] + 1:
            minimum = table[i][j - 1] + 1
        if minimum > table[i - 1][j] + 1:
            minimum = table[i - 1][j] + 1
        table[i][j] = minimum

print('Minimum distance: ', table[length_s - 1][length_t - 1])
```

表3.13 *language* 和 *lineage* 之间的距离。最终距离由表格右上角的粗体值给出：5

| | Start | l | a | n | g | u | a | g | e |
|---|---|---|---|---|---|---|---|---|---|
| Start | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| l | 1 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| i | 2 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| n | 3 | 2 | 3 | 2 | 3 | 4 | 5 | 6 | 7 |
| e | 4 | 3 | 4 | 3 | 4 | 5 | 6 | 7 | 6 |
| a | 5 | 4 | 3 | 4 | 5 | 6 | 5 | 6 | 7 |
| g | 6 | 5 | 4 | 5 | 4 | 5 | 6 | 5 | 6 |
| e | 7 | 6 | 5 | 6 | 5 | 6 | 7 | 6 | **5** |

#### 3.7.5 搜索编辑路径

一旦我们填充了表格，我们就可以搜索对应于最小编辑距离的操作序列。这样的序列也称为**对齐**。图3.12展示了两个例子。

一种常用的技术是考虑表3.13中的每个单元格，并存储所有使我们能够填充它的相邻单元格的坐标。例如，程序填充了坐标为(8, 7)、包含5（table[8][7]）的最后一个单元格，使用了单元格(7, 6)的内容。存储可以是一个并行表格，其中每个单元格包含紧邻前一个位置（回溯指针）的坐标。从最后一个单元格向下遍历到左下角单元格(0, 0)，我们从一个相邻单元格遍历到另一个相邻单元格，以恢复所有对齐路径。这个程序留作练习。

### 3.8 延伸阅读

现在语料库很容易获取。诸如语言数据联盟、ELRA或大规模的Common Crawl等组织收集并分发多种语言的文本。尽管引用不多，但Busa (1974, 1996) 是第一个大型计算机化语料库 *Index Thomisticus* 的作者，这是圣托马斯·阿奎那著作的完整版本。该语料库完全进行了词形还原，可在线获取。² FranText也是一个著名的早期语料库，包含超过1亿个单词。它帮助编写了 *Trésor de la langue française*（Imbs and Quemada, 1971–1994），这是一部全面的法语词典。其他早期语料库包括Bank of English，它为 *Collins COBUILD Dictionary*（Sinclair, 1987）做出了贡献。

语料库索引在当今的作用远不止词典编纂。谷歌、必应和其他网络搜索引擎可以被视为现代的化身。

² https://www.corpusthomisticum.org/.

### 3.8 延伸阅读

语料库索引工具返回文档中引用短语或词语所在的小段落——即片段。十三世纪创建首批索引的多明我会修士们，肯定未曾预见到他们这项智慧结晶的未来，以及它每天将承载的数十亿次搜索。关于早期经文索引的历史，可参见 Rouse 和 Rouse (1974)。

本章的代码示例使我们能够在语料库中搜索字符串和模式。对于海量文本，更实际的应用是先对所有词语建立索引，然后用户才能进行搜索。我们将在第 9 章《*词语计数与索引*》中看到这项技术。

文本和语料库分析是研究的活跃领域。Kaeding (1897) 和 Estoup (1912)（后者在 Petruszewycz (1973) 中被引用）是二十世纪之交该领域的先驱，他们使用语料库对速记术中的字母和词频进行了系统研究。矛盾的是，计算机科学家进行的自然语言处理在很大程度上忽略了语料库，直到 1990 年代，他们才重新发现了人文学科中常规使用的技术。简史可参见 Zampolli (2003) 和 Busa (2009)。

Roche 和 Schabes (1997, 第 1 章) 是对自动机理论简洁而清晰的介绍。然而，它大量使用了数学符号。Hopcroft 等人 (2007) 是关于自动机和正则表达式的标准且全面的教科书。Friedl (2006) 是面向编程技术和应用的正则表达式的详尽阐述。Goyvaerts 和 Levithan (2012) 是另一本关于同一主题的好书，并附有一个非常完整的网站。³ 最后，*Regular Expression 101* 网站⁴ 提供了一个优秀的工具，可以直观地实验正则表达式。

尽管自动机的概念是十九世纪一些数学理论（如马尔可夫、哥德尔或图灵的理论）的基础，但 Kleene (1956) 是第一个给出形式化定义的人。他还证明了正则表达式与有限状态自动机之间的等价性。Thompson (1968) 是第一个实现广泛使用的、嵌入正则表达式工具的编辑器的人：Global/Regular Expression/Print，即众所周知的 *grep*。

互联网上有几种可用的有限状态自动机工具包。Perl 兼容正则表达式 (PCRE)⁵ 库是一个开源函数集，实现了 Perl 正则表达式语法。它由 Philip Hazel 用 C 语言编写。有限状态自动机工具包⁶ (van Noord and Gerdemann, 2001) 是一个用于操作正则表达式、自动机和转换器的 Prolog 包。OpenFst 库⁷ (Mohri et al., 2000; Allauzen et al., 2007) 是另一套工具。两者都包含有理运算——并集、连接、闭包、反转——以及等价变换——ε-消除、确定化和最小化。

³ https://www.regular-expressions.info/.
⁴ https://regex101.com/.
⁵ https://www.pcre.org/.
⁶ https://www.let.rug.nl/~vannoord/Fsa/.
⁷ https://www.openfst.org/.

## 第 4 章
### 编码与标注方案

αὐτὰρ ὁ πάση
Ἑλλάδι φωνήεντα καὶ ἔμφρονα δῶρα κομίζων
γλώσσης ὄργανα τεῦξεν ὁμόθροος, συμφέος δὲ
ἁρμονίης στοιχηδὸν ἐς ἄξυγα σύζυγα μίξας
γραπτὸν ἀσιγήτοιο τύπον τορνώσατο σιγῆς,
πάτρια θεσπεσίης δεδαημένος ὄργια τέχνης.

Nonnus Panopolitanus, *Dionysiaca*, Book IV, verses 261–265. Fifth century.

> *但卡德摩斯[来自腓尼基的西顿]为整个希腊带来了声音与思想的礼物；他制造了模仿舌头声音的工具，他将元音和辅音混合成和谐的连贯音序。于是他塑造了一个无声的、刻有文字的沉默模型；因为他已习得了祖国崇高艺术的奥秘。*

译者 W. H. D. Rouse. Loeb Classical Library.

在最基本的层面上，计算机只理解二进制数字和数字。语料库以及任何计算机化的文本都必须转换为数字格式才能被机器读取。从其美国早期历史中，计算机继承了为英语设计的编码格式。最著名的是**美国信息交换标准代码** (ASCII)。尽管 ASCII 在英语中已确立，但将其适配到其他语言导致了笨拙的演变和许多变体。它最终（暂时地？）以 Unicode 结束，这是一个与 ASCII 兼容并旨在覆盖世界上所有文字的通用方案。

我们在第 3 章《*语料库处理工具*》中看到，一些语料库包含语言信息以补充原始文本。这些信息通过描述大量结构的标注来传达。它们的范围从句子或单词的二元标注，到文本组织（如标题、段落和句子），再到包括语法数据或句法结构等语义信息。与字符编码相比，目前还没有任何标注方案达到可以声称是标准的水平。

在本章中，我们将研究两种标注数据的方法：表格和图形。表格由行和列组成，其中一行存储一个观察结果（如一个句子或一个单词）及其在不同列中的属性。第二种方法更复杂，它以括号（也称为标记）的形式将标注嵌入文本中，最终定义一个图形结构。为了创建这些图形，我们将使用**可扩展标记语言 (XML)**，这是一种定义标注的语言，具有共享的标记语法。XML 本身不是一种标注语言。它是一种使用户能够在特定框架内定义标注的方案。

在本章中，我们将介绍最有用的字符编码方案，了解如何加载和写入表格数据集，并回顾 XML 的基础知识。我们将研究时间与日期的标准化表示以及如何对不同语言的单词进行排序等相关主题。最后，我们将创建一个小程序，从互联网收集文档并解析其 XML 结构。

### 4.1 字符集

#### 4.1.1 表示字符

单词，至少在欧洲语言中，由字符组成。在进行任何进一步的数字处理之前，有必要构建一个编码方案，将语言的字符或符号库映射到数值——整数。博多码是最古老的电码之一。它使用五位，因此能够表示 $2^5 = 32$ 个字符：拉丁字母和一些控制命令，如回车和响铃。ASCII 码使用七位。它可以表示 $2^7 = 128$ 个符号，正整数值范围从 0 到 127。字符使用从 32 到 126 的连续位置。范围 [0..31] 和 127 的值对应于控制字符，例如用于数据传输（表 4.1）。

ASCII 最初是为英语创建的。它无法处理其他带有重音字母（如 é、à）或其他变音符号（如 ø 和 ä）的欧洲语言，更不用说不使用拉丁字母的语言了。表 4.2 显示了法语和德语中使用的、被 ASCII 忽略的字符。大多数计算机过去使用八位字节——八位字——来表示字符，而 ASCII 是

表 4.1 ASCII 字符集排列成一个由 6 行 16 列组成的表格。我们通过将字符所在行的第一个数字与列的数字相加来获得其 ASCII 码。例如，A 的十进制码是 64 + 1 = 65，e 的码是 96 + 5 = 101

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 32 | | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | / |
| 48 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ? |
| 64 | @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
| 80 | P | Q | R | S | T | U | V | W | X | Y | Z | [ | \ | ] | ^ | _ |
| 96 | ` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o |
| 112 | p | q | r | s | t | u | v | w | x | y | z | { | | } | ~ | |

## 表 4.2 法语和德语特有的字符

| | 法语 | 德语 |
|---|---|---|
| 小写 | à â æ ç é è ê ë î ï ô œ ù û ü ÿ | ä ö ü ß |
| 大写 | À Â Æ Ç É È Ê Ë Î Ï Ô Œ Ù Û Ü Ý | Ä Ö Ü |

## 表 4.3 ISO Latin 1 字符集 (ISO-8859-1)，涵盖大多数西欧语言字符

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 160 | | ¡ | ¢ | £ | ¤ | ¥ | ¦ | § | ¨ | © | ª | « | ¬ | ­ | ® | ¯ |
| 176 | ° | ± | ² | ³ | ´ | µ | ¶ | · | ¸ | ¹ | º | » | ¼ | ½ | ¾ | ¿ |
| 192 | À | Á | Â | Ã | Ä | Å | Æ | Ç | È | É | Ê | Ë | Ì | Í | Î | Ï |
| 208 | Ð | Ñ | Ò | Ó | Ô | Õ | Ö | × | Ø | Ù | Ú | Û | Ü | Ý | Þ | ß |
| 224 | à | á | â | ã | ä | å | æ | ç | è | é | ê | ë | ì | í | î | ï |
| 240 | ð | ñ | ò | ó | ô | õ | ö | ÷ | ø | ù | ú | û | ü | ý | þ | ÿ |

## 表 4.4 ISO Latin 9 字符集 (ISO-8859-15)，用字符 œ, Œ, Š, š, Ž, ž, Ÿ 和 € 替换了 Latin 1 中的罕见符号。此表仅显示与 Latin 1 不同的行

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 160 | | ¡ | ¢ | £ | € | ¥ | Š | § | š | © | ª | « | ¬ | ­ | ® | ¯ |
| 176 | ° | ± | ² | ³ | Ž | µ | ¶ | · | ž | ¹ | º | » | Œ | œ | Ÿ | ¿ |

通过扩展第八位（未占用位）到 [18..255] 的值范围（2⁸ = 256）。不幸的是，这些扩展并未标准化，并且依赖于操作系统。例如，同一个字符 è，在 Windows、Macintosh 和 Unix 操作系统中可能有不同的编码。

ISO Latin 1 字符集 (ISO-8859-1) 是一个试图统一西欧字符编码的标准（表 4.3）。不幸的是，Latin 1 设计不佳，遗漏了诸如法语 Œ、œ，德语引号 „，或荷兰语 ij、IJ 等字符。Windows 和 macOS 等操作系统使用了它的变体，并不得不补充缺失的字符。后来，ISO Latin 9 (ISO-8859-15) 更新了 Latin 1（表 4.4）。它恢复了被遗忘的法语和芬兰语字符，并添加了欧元货币符号 €。

#### 4.1.2 Unicode

虽然 ASCII 非常流行，但其 128 个位置无法支持世界上大多数语言的字符。因此，一组公司组成了一个联盟来创建一种新的、通用的编码方案：Unicode。Unicode 很快取代了旧的编码方案，Windows、macOS 和 Python 现在都采用了它，同时有时确保向后兼容性。

Unicode 的最初目标是定义所有其他字符集（ASCII、Latin 1 等）的超集，以表示世界上所有的语言。Unicode 联盟制作了欧洲、亚洲、非洲和近东语言的大多数字母表和文字的字符表，并为字符分配了数值。Unicode 从一个 16 位代码开始，最多可表示 65,000 个字符。该代码随后扩展到 32 位，值范围从 0 到十六进制的 10FFFF。Unicode 代码空间占据了 32 位中的 24 位，对应 1,114,112 个有效字符的容量。

标准化的 Unicode 字符集称为通用字符集 (UCS)。它分为几个平面，其中基本多语言平面 (BMP) 包含所有常用字符，但一些中文表意文字除外。BMP 中的字符适合 2 字节代码 (UCS-2)。正如我们所见，4 字节代码 (UCS-4) 可以表示超过一百万个字符。它涵盖了所有 UCS-2 字符和罕见字符：历史文字、一些数学符号、私有字符等。

Unicode 通过码位和名称来标识每个字符或符号。码位由 U+ 前缀和一个十六进制数字组成，从 U+0000 开始，例如：

```
U+0041 LATIN CAPITAL LETTER A
U+0042 LATIN CAPITAL LETTER B
U+0043 LATIN CAPITAL LETTER C

...

U+0391 GREEK CAPITAL LETTER ALPHA
U+0392 GREEK CAPITAL LETTER BETA
U+0393 GREEK CAPITAL LETTER GAMMA
```

我们使用 `ord()` 和 `chr()` 函数分别获取字符的码位和码位对应的字符：

```
ord('C'), ord('Γ')    # (67, 915)
hex(67), hex(915)    # ('0x43', '0x393')
chr(67), chr(915)    # ('C', 'Γ')
```

Unicode 将同一文字的字符分组在连续的代码块中。它们从字母文字开始：拉丁文、希腊文、西里尔文、希伯来文、阿拉伯文、印度文等，然后是符号区域，以及亚洲表意文字或字母表。中文、日文和韩文 (CJK) 使用的表意文字被统一以避免重复。表 4.5 显示了文字分配。分配给亚洲文字的空间占据了表格的大部分。

## 表 4.5 通用字符集的 Unicode 子范围分配（简化版）

| 代码 | 名称 | 代码 | 名称 |
|---|---|---|---|
| 0000 | 基本拉丁文 | 1400 | 统一加拿大原住民音节文字 |
| 0080 | Latin-1 补充 | 1680 | 欧甘文 |
| 0100 | 拉丁文扩展-A | 16A0 | 如尼文 |
| 0180 | 拉丁文扩展-B | 1780 | 高棉文 |
| 0250 | IPA 扩展 | 1800 | 蒙古文 |
| 02B0 | 间隔修饰字母 | 1E00 | 拉丁文扩展附加 |
| 0300 | 组合变音符号 | 1F00 | 希腊文扩展 |
| 0370 | 希腊文和科普特文 | 2000 | 通用标点符号 |
| 0400 | 西里尔文 | 2800 | 盲文图案 |
| 0500 | 西里尔文补充 | 2E80 | CJK 部首补充 |
| 0530 | 亚美尼亚文 | 2F00 | 康熙部首 |
| 0590 | 希伯来文 | 3000 | CJK 符号和标点 |
| 0600 | 阿拉伯文 | 3040 | 平假名 |
| 0700 | 叙利亚文 | 30A0 | 片假名 |
| 0750 | 阿拉伯文补充 | 3100 | 注音符号 |
| 0780 | 塔纳文 | 3130 | 韩文兼容字母 |
| 07C0 | NKo 文 | 3190 | 汉文训读 |
| 0800 | 撒马利亚文 | 31A0 | 注音符号扩展 |
| 0900 | 天城文 | 3200 | 带圈 CJK 字母和月份 |
| 0980 | 孟加拉文 | 3300 | CJK 兼容 |
| 0A00 | 古木基文 | 3400 | CJK 统一表意文字扩展 A |
| 0A80 | 古吉拉特文 | 4E00 | CJK 统一表意文字 |
| 0B00 | 奥里亚文 | A000 | 彝文音节 |
| 0B80 | 泰米尔文 | A490 | 彝文部首 |
| 0C00 | 泰卢固文 | AC00 | 韩语音节 |
| 0C80 | 卡纳达文 | D800 | 高位代理项 |
| 0D00 | 马拉雅拉姆文 | E000 | 私用区 |
| 0D80 | 僧伽罗文 | F900 | CJK 兼容表意文字 |
| 0E00 | 泰文 | 10000 | 线形文字 B 音节文字 |
| 0E80 | 老挝文 | 10140 | 古希腊数字 |
| 0F00 | 藏文 | 10190 | 古代符号 |
| 1000 | 缅甸文 | 10300 | 古意大利文 |
| 10A0 | 格鲁吉亚文 | 10900 | 腓尼基文 |
| 1100 | 韩文字母 | 10920 | 吕底亚文 |
| 1200 | 埃塞俄比亚文 | 12000 | 楔形文字 |
| 13A0 | 切罗基文 | 100000 | 补充私用区-B |

#### 4.1.3 字符组合与规范化

Unicode 允许从一个基本字符和一个或多个变音符号组合成带重音的字符。法语 *Ê* 或斯堪的纳维亚语 *Å* 就是这种情况。这两个字符都有一个单一的码位：

```
U+00CA LATIN CAPITAL LETTER E WITH CIRCUMFLEX
U+00C5 LATIN CAPITAL LETTER A WITH RING ABOVE
```

它们也可以定义为两个按键的序列：E + ^ 和 A + °，分别对应于

```
U+0045 LATIN CAPITAL LETTER E
U+0302 COMBINING CIRCUMFLEX ACCENT
```

和

```
U+0041 LATIN CAPITAL LETTER A
U+030A COMBINING RING ABOVE
```

生成的图形符号称为字素。字素是一个“自然”字符或符号。它可能对应于单个码位，如 *E* 或 *A*，或由组合产生，如 *Ê* 或 *Å*。

这可能使两个字符的比较变得困难：我们看到 E + ^ 和 *Ê* 具有相同的渲染效果，但我们如何从它们的 Unicode 编码确定它们是相等的呢？从视觉上看，这两个字母是相同的：

```
e_1 = '\N{LATIN CAPITAL LETTER E WITH CIRCUMFLEX}' # 'Ê'
e_2 = '\N{LATIN CAPITAL LETTER E}\N{COMBINING CIRCUMFLEX ACCENT}' # 'Ê'
```

但码位是不同的：

```
e_1 == e_2 # False
```

因为我们有：

```
[hex(ord(cp)) for cp in e_1] # ['0xca']
[hex(ord(cp)) for cp in e_2] # ['0x45', '0x302']
```

为了解决这个问题，Unicode 标准定义了规范化过程，将字符分解为规范的码位序列，然后再组合起来。这称为规范化形式分解 (NFD) 和组合 (NFC)。例如，*Ê* 将被分解为 U+0045 + U+0302，因此等于 E 和 ^。我们使用

```
unicodedata.normalize(form, unistr)
```

函数来执行此操作。对于 *form*，我们使用 'NFD' 将字符串分解为规范序列：

```
[hex(ord(cp)) for cp in unicodedata.normalize('NFD', e_1)]
    # ['0x45', '0x302']
[hex(ord(cp)) for cp in unicodedata.normalize('NFD', e_2)]
    # ['0x45', '0x302']
```

并使用 'NFC' 进行分解与重组：

```python
[hex(ord(cp)) for cp in unicodedata.normalize('NFC', e_2)]
# ['0xca']
```

这也会使两个外观相似的字符——长度单位埃（Å，码位 U+212B）与瑞典字母 Å——变得等价。由于分解过程始终遵循相同的固定顺序，我们便能够比较字符串。

```python
unicodedata.normalize('NFC', e_1) == unicodedata.normalize('NFC', e_2)
# True
```

除了 NFD 和 NFC，Unicode 还引入了兼容性概念，即兼容性分解（NFKD）和兼容性重组（NFKC）。fi 连字（U+FB01）就是一个例子，NFKD 会将其分解为 U+0066 + U+0069，使其等同于两个字母的序列：fi。这次我们可以使用相同的 `normalize()` 函数，但参数改为 'NFKC' 和 'NFKD'。

#### 4.1.4 Unicode 字符属性

Unicode 为每个码位关联了一系列属性。这些属性定义在 Unicode 字符数据库中，包括码位的名称（字符名称）、其所谓的通用类别（是字母、数字、标点、符号、标记还是其他）、其文字名称（例如拉丁文或阿拉伯文）以及其码位区块（The Unicode Consortium 2012）。

每个属性都有一组可能的值。表 4.6 展示了通用类别的这组值，其中每个值由一个或两个字母组成。第一个字母是主类，第二个是其子类。例如，L 对应字母，Lu 对应大写字母；Ll 对应小写字母，而 N 对应数字，Nd 对应十进制数字。

在 Python 中，我们使用以下方式提取字符名称和类别：

```python
unicodedata.name('Γ')    # 'GREEK CAPITAL LETTER GAMMA'
unicodedata.category('Γ') # 'Lu'
```

我们可以在 Python 正则表达式中使用这些 Unicode 属性，按名称搜索字符、类别、区块和文字。不过，我们需要导入 `regex` 模块，而不是标准的 `re`。我们使用 `\N{name}` 结构匹配特定码位，其中 `name` 是码位的名称，或者使用其十六进制 `\uxxxx` 代码（见表 2.1），例如：

- `\N{LATIN CAPITAL LETTER E WITH CIRCUMFLEX}` 和 `\u00CA` 匹配 Ê，以及
- `\N{GREEK CAPITAL LETTER GAMMA}` 和 `\u0393` 匹配 Γ。

我们使用第 3.3.5 节介绍的 `\p{property}` 结构匹配区块、类别和文字中的码位，或使用其补集 `\P{property}` 匹配不具有该属性的码位：

对于区块，我们通过将 `property` 替换为表 4.5 中的区块名称来构建 Python 正则表达式。Python 还要求添加 `In` 前缀，并将空格替换为下划线，例如 `InBasic_Latin` 或 `InLatin_Extended-A`。
例如，`\p{InGreek_and_Coptic}` 匹配希腊文和科普特文区块（Unicode 范围为 [0370..03FF]）中的码位。这大致对应于希腊字符。然而，该区块中的一些码位未被分配，另一些则是科普特字符。

对于通用类别，我们使用表 4.6 中的长名称或短名称，例如 `Letter` 或 `Lu`。例如，`\p{Currency_Symbol}` 匹配货币符号，`\p{L}` 匹配所有非字母字符。

对于文字，我们使用表 4.7 中的名称。该正则表达式将匹配属于该文字的所有码位，即使它们分散在不同的区块中。
例如，正则表达式 `\p{Greek}` 匹配希腊文和科普特文、希腊文扩展和古希腊数字区块（分别为 [0370..03FF]、[1F00..1FFF] 和 [10140..1018F]）中的希腊字符，忽略这些区块中未分配的码位以及可能属于其他文字（此处为科普特文）的字符。

实际上，下面的三条指令分别匹配由 ASCII 字符、希腊文和科普特文区块中的字符以及希腊字符组成的行：

```python
import regex as re

alphabet = 'αβγδεζηθικλμνξοπρστυφχψω'
match = re.search(r'^\p{InBasic_Latin}+$', alphabet)
match    # None
match = re.search(r'^\p{InGreek_and_Coptic}+$', alphabet)
match    # matches alphabet
match = re.search(r'^\p{Greek}+$', alphabet)
match    # matches alphabet
```

或者匹配特定的 Unicode 字符：

```python
match = re.search(r'\N{GREEK SMALL LETTER ALPHA}', alphabet)
match    # matches 'α'
match = re.search('α', alphabet)
match    # matches 'α'
```

除了类别、区块和文字，Unicode 还创建了属性，以提供与 POSIX 正则表达式等效的类。例如，

- `\p{space}` 或 `\p{Whitespace}` 等同于 `\s`；
- `\p{digit}` 等同于 `\d`。

使用 Python 的 `regex` 模块，我们可以将这些 Unicode 属性与第 3.3.5 节中定义的类一起使用。例如，类 `[\p{N}\p{L}]` 对应于数字和字母的集合。

### 4.1 字符集

93

表 4.6 通用类别的值及其短名称和长名称。左列列出了主类，右列列出了子类。根据 The Unicode Consortium (2012)

| 主类 | | 子类 | |
|---|---|---|---|
| 短名称 | 长名称 | 短名称 | 长名称 |
| L | Letter | Lu | Uppercase_Letter |
| | | Ll | Lowercase_Letter |
| | | Lt | Titlecase_Letter |
| | | Lm | Modifier_Letter |
| | | Lo | Other_Letter |
| M | Mark | Mn | Nonspacing_Mark |
| | | Mc | Spacing_Mark |
| | | Me | Enclosing_Mark |
| N | Number | Nd | Decimal_Number |
| | | Nl | Letter_Number |
| | | No | Other_Number |
| P | Punctuation | Pc | Connector_Punctuation |
| | | Pd | Dash_Punctuation |
| | | Ps | Open_Punctuation |
| | | Pe | Close_Punctuation |
| | | Pi | Initial_Punctuation |
| | | Pf | Final_Punctuation |
| | | Po | Other_Punctuation |
| S | Symbol | Sm | Math_Symbol |
| | | Sc | Currency_Symbol |
| | | Sk | Modifier_Symbol |
| | | So | Other_Symbol |
| Z | Separator | Zs | Space_Separator |
| | | Zl | Line_Separator |
| | | Zp | Paragraph_Separator |
| C | Control | Cc | Control |
| | | Cf | Format |
| | | Cs | Surrogate |
| | | Co | Private_Use |
| | | Cn | Unassigned |

表 4.7 Unicode 文字名称

| Arabic | Armenian | Avestan | Balinese | Bamum | Bengali | Bopomofo | Braille | Buginese | Buhid |
|---|---|---|---|---|---|---|---|---|---|
| Canadian_Aboriginal | Carian | Cham | Cherokee | Common | Coptic | Cuneiform | Cypriot | Cyrillic | Deseret |
| Devanagari | Egyptian_Hieroglyphs | Ethiopic | Georgian | Glagolitic | Gothic | Greek | Gujarati | Gurmukhi | Han |
| Hangul | Hanunoo | Hebrew | Hiragana | Imperial_Aramaic | Inherited | Inscriptional_Pahlavi | Inscriptional_Parthian | Javanese | Kaithi |
| Kannada | Katakana | Kayah_Li | Kharoshthi | Khmer | Lao | Latin | Lepcha | Limbu | Linear_B |
| Lisu | Lycian | Lydian | Malayalam | Meetei_Mayek | Mongolian | Myanmar | New_Tai_Lue | Nko | Ogham |
| Ol_Chiki | Old_Italic | Old_Persian | Old_South_Arabian | Old_Turkic | Oriya | Osmanya | Phags_Pa | Phoenician | Rejang |
| Runic | Samaritan | Saurashtra | Shavian | Sinhala | Sundanese | Syloti_Nagri | Syriac | Tagalog | Tagbanwa |
| Tai_Le | Tai_Tham | Tai_Viet | Tamil | Telugu | Thaana | Thai | Tibetan | Tifinagh | Ugaritic |
| Vai | Yi |

#### 4.1.5 Unicode 编码方案

Unicode 提供了三种主要的不同编码方案：UTF-8、UTF-16 和 UTF-32。UTF 方案——Unicode 转换格式——分别以 8 位、16 位或 32 位为单位对相同数据进行编码，并且可以在它们之间无损转换。

UTF-16 是 Unicode 起步时（16 位）的原始编码方案。它使用固定的 16 位（2 字节）单位直接编码大多数字符。码元对应于其码位的序列，使用预组合字符，例如 *FÊTE* 中的 *É*

```
0046 00CA 0054 0045
```

或者像 FE^TE 中那样将其分解为 E+^

```
0046 0045 0302 0054 0045
```

根据操作系统，16 位代码如 U+00CA 可以按最高字节在前（00CA）或在后（CA00）的方式存储。为了识别操作系统如何排列文件的字节顺序，可以在文件开头插入一个 *字节顺序标记*（BOM），一个虚拟字符标签。UTF-16 使用码位 U+FEFF 来指示存储是使用大端序（代码的“大”部分先存储，即 FEFF）还是小端序（FFFE）。

UTF-8 是一种可变长度编码。它将 ASCII 代码字符 U+0000 到 U+007F 映射到其字节值 00 到 7F。然后它继承了 ASCII 的遗产。U+007F 到 U+FFFF 范围内的所有其他字符都编码为两个或更多字节的序列。表 4.8 展示了 32 位字符码点到 8 位单元的映射原理。

让我们用 UTF-8 编码 *FÊTE*。字母 *F*、*T* 和 *E* 在 U-00000000—U-0000007F 范围内。它们的数值代码在 ASCII 和 UTF-8 中完全相同。*É* 的码位是 U+00CA，在 U-00000080 – U-000000FF 范围内。其二进制表示为 0000 0000 **1100 1010**。UTF-8 使用 00CA 的最右边 11 位。前五个带下划线的位与前缀 110 一起

### 4.2 区域设置与词序

表 4.8 展示了根据 UTF-8 编码，32 位字符码点到 8 位单元的映射。xxx 对应于字符码点中使用的最右侧位值。

| 范围 | 编码 |
|---|---|
| U-0000–U-007F | 0xxxxxxx |
| U-0080–U-07FF | 110xxxxx 10xxxxxx |
| U-0800–U-FFFF | 1110xxxx 10xxxxxx 10xxxxxx |
| U-010000–U-10FFFF | 11110xxx 10xxxxxx 10xxxxxx 10xxxxxx |

形成八位字节 1100 0011，对应于十六进制的 c3。接下来的七个**粗体**位以 10 为前缀，形成八位字节 **1000 1010** 或十六进制的 8A。字母 *Ê* 随后被编码为 1100 0011 1000 1010 或 UTF-8 中的 c3 8A。因此，单词 FÊTE 和码点 U+0046 U+00CA U+0054 U+0045 被编码为

```
46 C3 8A 54 45
```

UTF-32 通过其码值精确表示码点。还有一个问题：UTF-16 如何表示 U+FFFF 以上的码点？答案是：它使用两个代理位置，由一个高代理（范围 U+DC00 .. U+DFFF）和一个低代理（范围 U+D800 .. U+DBFF）组成。这之所以可行，是因为 Unicode 联盟不打算分配 U+10FFFF 以外的字符。使用这两个代理，U+10000 到 U+10FFFF 之间的字符可以从 UTF-32 转换为 UTF-16，反之亦然。

最后，Unicode 编码方案的存储需求当然不同，并且取决于语言。英语文本在 ASCII 和 UTF-8 中的大小大致相同。在 UTF-16 中，文本大小将加倍，在 UTF-32 中将是原始大小的四倍，因为所有字符都占用四个字节。

西欧语言的文本在 UTF-8 中会比在 ASCII 中更大，因为有重音字符：非重音字符占用一个八位字节，而重音字符占用两个。因此，确切的大小将取决于重音字符的比例。在 UTF-16 中，文本大小将是其 ASCII 大小的两倍。代理空间中的字符占用 4 个字节，但它们非常罕见，不应增加存储需求。因此，对于大多数欧洲语言，UTF-8 更紧凑。其他语言则不然。中文或印度语字符在 UTF-8 中平均占用三个字节，而在 UTF-16 中只占用两个字节。

#### 4.2.1 时间、数值信息和有序词的呈现

除了使用不同的字符集外，语言通常对时间、日期、数字或电话号码有特定的呈现方式，即使它们仅限于数字。大多数非英语的欧洲语言会写 $\pi = 3, 14159$ 而不是 $\pi = 3.14159$。在同一语言内部，不同的社区可能有不同的呈现惯例。美国英语日期 February 24, 2003，在英国会写成 24 February 2003 或 February 24th, 2003。在美国会缩写为 2/24/03，在英国为 24/02/2003，在瑞典为 2003/02/24。一些社区可能仅限于某个行政部门或公司，例如美国的军队，其书写时间和日期的方式与社会其他部分不同。

国际标准化组织（ISO）已将语言和社区的标识标准化为 **区域设置**。每个区域设置使用一组规则，定义日期、时间、数字、货币的格式，以及如何**排序**——排列字符串。区域设置由三个参数定义：语言、区域和变体，变体对应于受限社区使用的更具体惯例。表 4.9 显示了英语、法语和德语的一些区域设置示例。

区域设置最重要的特征之一是排序组件，它定义了如何比较和排列字符串。实际上，基本的排序算法使用预定义的比较运算符（如 Python 中的不等式谓词 <）来考虑 ASCII 或 Unicode 值。它们使用字符的数值排名来确定词典顺序。

这些基本的排序过程不会按照经典的词典顺序排列单词。在 ASCII 和 Unicode 中，小写字母的码值大于大写字母。因此，基本算法会将 *above* 排在 *Zambia* 之后，这对大多数用户来说会相当误导。

当前英语、法语和德语词典使用不同的惯例。当字符串仅大小写不同时，小写字母排在大写字母之前。表 4.10 显示了一些字符串的排序结果。

**表 4.9 区域设置示例**

| 区域设置 | 语言 | 区域 | 变体 |
| :--- | :--- | :--- | :--- |
| 英语（美国） | en | US | |
| 英语（英国） | en | GB | |
| 法语（法国） | fr | FR | |
| 法语（加拿大） | fr | CA | |
| 德语（德国） | de | DE | |
| 德语（奥地利） | de | AT | |

**表 4.10 使用 ASCII 码比较和词典顺序进行排序**

| ASCII 顺序 | 词典顺序 |
| :--- | :--- |
| ABC | abc |
| Abc | Abc |
| Def | ABC |
| aBf | aBf |
| abc | def |
| def | Def |

基本的排序算法可能足以满足某些应用程序。然而，大多数情况下，当有序词呈现给用户时，这是不可接受的。对于重音字符，结果会更加混乱，因为它们在扩展 ASCII 表中的位置完全是随机的。

此外，单词的词典排序因语言而异。法语和英语词典将重音字母视为非重音字母进行排序，除非两个字符串仅重音不同。瑞典词典将字母 Å、Ä 和 Ö 视为字母表中的独立符号，并将它们排在 Z 之后。德语词典有两个排序标准。它们将重音字母视为单个字符或非重音字母对进行处理。在后一种情况下，Ä、Ö、Ü 和 ß 分别被视为 AE、OE、UE 和 ss。

#### 4.2.2 Unicode 排序算法

Unicode 联盟定义了一种排序算法（Whistler and Scherer 2023），它考虑了词典排序中的不同实践和文化。它可以参数化以覆盖大多数语言和惯例。它使用三个差异级别来比较字符串。我们概述它们在欧洲语言和拉丁文字中的特征：

- 第一级考虑基本字符之间的差异，例如 A 和 B 之间。
- 如果第一级没有差异，第二级考虑字符上的重音。
- 最后，第三级考虑字符之间的大小写差异。

这些级别特征是通用的，但不是普遍的。重音在许多语言中是次要差异，但我们看到瑞典将重音字母作为独立字母排序，因此在 A 和 Å 或 o 和 Ö 之间设置了主要差异。根据语言的不同，级别可能具有其他特征。

为了处理第一级，Unicode 排序算法定义了字母类，这些类汇集了大小写变体、重音和非重音形式。因此，我们有有序集合：{a, A, á, Á, à, À, 等} < {b, B} < {c, C, é, É, ê, Ê, Ç, ç, 等} < {e, E, é, É, è, È, ê, Ê, ë, Ë, 等} < …。

如果两个字符串在第一级相等，第二级考虑重音字母。重音字母排在其非重音对应字母之后。第一个重音是锐音（´），然后是重音（`）、扬抑音（^）和分音符（¨）。因此，字母 E 的重音实例，包括小写和大写，顺序为：{e, E} << {é, É} << {è, È} << {ê, Ê} << {ë, Ë}，其中 << 表示第二级的差异。在英语和大多数语言中，第二级的比较是从单词的左到右进行的。在法语中，是从右到左进行的，即从单词的末尾到开头。

表 4.11 带重音单词的词典顺序。注意法语中第二级比较的顺序是相反的

| 英语 | 法语 |
|---|---|
| *Péché* | *pêche* |
| *PÉCHÉ* | *pêche* |
| *pèche* | *Pêche* |
| *pêche* | *Péché* |
| *Pêche* | *PÉCHÉ* |
| *péché* | *péché* |
| *Péché* | *Pêché* |
| *pécher* | *pécher* |
| *pêcher* | *pêcher* |

类似地，如果第一级和第二级没有差异，第三级考虑字母的大小写。小写字母排在大写字母之前，即 {a} <<< {A}，其中 <<< 表示第三级的差异。

表 4.11 显示了法语和英语中 *pêcher* ‘桃树’ 和 *Péché* ‘罪’ 的词典顺序，以及动词 *pécher* ‘犯罪’ 和 *pêcher* ‘钓鱼’ 的各种变位形式。该顺序考虑了三个级别以及法语中第二级比较的相反方向。德语对这些重音采用英语排序规则。

在比较之前，一些字符会被扩展或收缩。在法语中，字母 *Œ* 和 *Æ* 被视为两个不同字母的对：*OE* 和 *AE*。在传统德语中，用于电话簿时，*Ä*、*Ö*、*Ü* 和 *ß* 被扩展为 *AE*、*OE*、*UE* 和 *ss*，然后作为与相应字母对的重音差异进行排序。在传统西班牙语中，*Ch* 被收缩为一个字母，排在 *Cz* 和 *D* 之间。

排序算法的实现（Whistler and Scherer 2023）首先将字符映射到排序元素，这些元素有三个数值字段来表示三个不同的比较级别。每个字符都有在排序元素表中定义的恒定数值字段。映射可能需要初步扩展，如 *œ* 和 *æ* 扩展为 *ae* 和 *oe*，或收缩。然后，算法为每个字符串形成其字符的排序元素序列。它通过重新排列字符串的元素并根据级别连接字段来创建排序键：首先是字符串的第一字段，然后是第二字段，最后是第三字段。最后，算法使用二进制比较来比较两个排序键，该比较应用于第一级，在相等的情况下应用于第二级，如果第一级和第二级没有差异，则应用于第三级。

#### 4.2.3 使用 Python 进行排序

大多数操作系统都有区域设置参数，以便根据用户的语言或文化规则呈现信息。在 Python 程序中，我们获取此区域设置

### 4.2 区域设置与词序

通过以下语句获取值：

```python
import locale

locale.getlocale()                     # ('en_US', 'UTF-8')
locale.getlocale(locale.LC_CTYPE)      # ('en_US', 'UTF-8')
```

这里表明机器使用 UTF-8 编码，并将按照美国英语规则处理字符。这些参数遵循 POSIX 标准，该标准按类别组织：

- LC_COLLATE 定义字符串的排序方式；
- LC_TIME 定义时间的格式化方式；
- LC_NUMERIC 定义数字的格式化方式；
- LC_MONETARY 定义货币值的格式化方式，等等。

每个类别可以指定特定的语言。通常，我们为所有类别使用同一种语言。我们使用 `setlocale()` 设置新的区域设置。如果想更改所有参数值，可以使用 `LC_ALL`，例如：

```python
locale.setlocale(locale.LC_ALL, 'fr_FR.UTF-8')    # 'fr_FR.UTF-8'
locale.setlocale(locale.LC_COLLATE)                # 'fr_FR.UTF-8'
```

请注意，Python 仅从操作系统中提取这些参数，默认情况下这些设置遵循存储在 LANG 中的语言变量。

利用这些参数，Python 可以按特定语言格式化时间、货币等。这里我们将重点讨论字符串排序。

默认情况下，Python 的 `sorted()` 函数遵循 Unicode 表中的码点顺序：

```python
accented = 'aäeéAÄEÉ'
sorted(accented)    # ['A', 'E', 'a', 'e', 'Ä', 'É', 'ä', 'é']
```

其中 E 在 a 之前。要按区域设置排序，我们将 `key` 设置为 `locale.strxfrm`，该函数会转换字符串，使其能够使用 Unicode 排序算法进行比较。使用此键，我们通常会得到常规的词典顺序：

```python
sorted(accented, key=locale.strxfrm)
                    # ['a', 'A', 'ä', 'Ä', 'e', 'E', 'é', 'É']
```

其中 a 在 E 之前。

不幸的是，`locale` 模块在不同操作系统上的实现不同。例如，macOS 打印的结果与 Linux 不同。这就是为什么最好使用 Unicode 国际组件（ICU），它是 Unicode 标准的一部分。ICU 包含用于处理 Unicode 文本（包括排序）的 Java 和 C++ 类。它有一个对应的 Python 模块叫做 `icu`。

以下语句从法语区域设置创建一个 ICU 排序器，并将其用作排序字母的键。这在所有操作系统或编程语言上都能产生正确的顺序：

```python
import icu

collator = icu.Collator.createInstance(icu.Locale('fr_FR.UTF8'))
sorted(accented, key=collator.getSortKey)
# ['a', 'A', 'ä', 'Ä', 'e', 'E', 'é', 'É']
```

ICU 是一个非常完整的组件集，包括排序、数字、日期和时间的格式化、Unicode 编码转换等。其描述超出了本书的范围。更多详情请参阅其文档 https://icu.unicode.org/。

### 4.3 表格格式

许多数据集以由行和列组成的表格数据形式提供。在这种表中，一行代表一个样本或观测值，列包含该样本的参数。在分类任务（如情感分析、垃圾邮件检测或两个句子的语义等价性）中构建模型通常依赖于表格数据集。

表格数据集包括产品或电影评论（每行包含评论文本及其标签，例如正面、中性或负面）、电子邮件（包含邮件文本以及是否为垃圾邮件）或问题对（以及它们是否等价）。表格数据集也可能包含单词的词性及其语法特征的标注，我们将在第 12 章《词汇、词性与形态学》中看到。

在本节中，我们将考虑 Quora 问题对数据集（QQP）（Iyer 等人，2017），因为它在加载之前不需要任何预处理。QQP 有超过 40 万个标注样本和六列，分别给出问题对的索引、第一个问题的索引、第二个问题的索引、问题 1 和问题 2 的文本，以及问题是否重复。表 4.12 显示了此类对的示例。

表 4.12 Quora 问题对数据集摘录。引自 Iyer 等人（2017）

| Id | Qid1 | Qid2 | Question1 | Question2 | Is_duplicate |
|---|---|---|---|---|---|
| 447 | 895 | 896 | What are natural numbers? | What is a least natural number? | 0 |
| 1518 | 3037 | 3038 | Which pizzas are the most popularly ordered pizzas on Domino's menu? | How many calories does a Dominos pizza have? | 0 |
| 3272 | 6542 | 6543 | How do you start a bakery? | How one can start a bakery business? | 1 |
| 3362 | 6722 | 6723 | Should I learn python or Java first | If I had to choose between Java and Python, what should I choose to learn first? | 1 |

QQP 可从互联网获取。我们可以下载它并从本地文件读取。相反，我们像第 2.14 节中处理经典语料库那样，直接从服务器加载它。我们使用 `requests` 模块打开连接：

```python
import csv
import requests

qqp_url = 'https://qim.fs.quoracdn.net/quora_duplicate_questions.tsv'
col_names = ['id', 'qid1', 'qid2', 'question1', 'question2',
             'is_duplicate']

qqp_reader = csv.DictReader(
    requests.get(qqp_url).text.splitlines(),
    delimiter='\t')
```

我们遍历行序列并从中创建一个列表。列表项是字典，其中键是列名，值是读取器从行中提取的内容：

```python
>>> qqp_dataset = [row for row in qqp_reader]
>>> qqp_dataset[447]
{'id': '447',
 'qid1': '892',
 'qid2': '893',
 'question1': 'What are natural numbers?',
 'question2': 'What is a least natural number?',
 'is_duplicate': '0'}
```

`csv` 模块还有一个写入器类 `csv.DictWriter()`，具有 `writeheader()` 和 `writerow()` 方法，用于写入表头和行：

```python
with open('qqp.tsv', 'w') as qqp_tsv:
    writer = csv.DictWriter(qqp_tsv, fieldnames=col_names)
    writer.writeheader()
    for row in qqp_dataset:
        writer.writerow(row)
```

#### 4.3.2 Pandas

Pandas 模块（McKinney 2010）是一个非常全面的套件，用于处理表格数据以及时间序列。它可以将表存储在 DataFrame 数据结构中，并使用类似于数据库的函数进行组合和查询。我们使用语句 `pandas.read_csv(filepath, sep='\t')` 创建一个读取器，其中 `filepath` 是文件名或文件对象。与 `csv` 一样，它使用第一行来命名列。否则，我们需要添加 `names` 参数。

我们应该能够直接从数据集 URL 创建 DataFrame，但不幸的是，QQP 服务器不允许 Pandas 请求。因此，我们像处理 `csv` 一样使用 `requests` 模块，但必须使用 `StringIO` 从数据集字符串创建内存文件：

```python
import pandas as pd

qqp_pandas = pd.read_csv(
    StringIO(requests.get(qqp_url).text),
    sep='\t')
```

我们使用整数位置切片方法 `iloc[]` 提取行：

```python
>>> qqp_pandas.iloc[447]
id                                447
qid1                              892
qid2                              893
question1     What are natural numbers?
question2    What is a least natural number?
is_duplicate                          0
```

并使用 `to_dict('records')` 方法导出字典：

```python
>>> qqp_pandas.iloc.to_dict('records')[447]
{'id': 447,
 'qid1': 892,
 'qid2': 893,
 'question1': 'What are natural numbers?',
 'question2': 'What is a least natural number?',
 'is_duplicate': 0}
```

我们使用 `to_csv` 方法将 DataFrame 保存到文件：

```python
qqp_pandas.to_csv('qqp_pd.tsv')
```

最后，我们也可以像第 2.14 节那样，将记录（构成数据集的字典列表）保存为 JSON 对象：

```python
import json

with open('qqp.json', 'w') as f:
    json.dump(qqp_pandas.to_dict('records'), f)
```

表 4.13 LaTeX 和 HTML 中的一些格式化标签

| 语言 | 斜体文本 | 新段落 | 带重音字母 é |
| :--- | :--- | :--- | :--- |
| LaTeX | {\it text in italics} | \cr | \'{e} |
| HTML | <i>text in italics</i> | <br/> | &eacute; |

### 4.4 标记语言

在表格数据集中，我们通过将注释写在特定的列中，将其与原始文本分离开来。有时，这并不十分方便，例如当我们想要描述句子中一个词或一系列词的属性时。一种更直观的做法是将词语的注释以标签集的形式嵌入文本中，这也被称为标记语言。语料库标记语言与 Microsoft Word 或 LaTeX 等标准文字处理软件的标记语言类似。它们由插入文本中的标签组成，这些标签用于请求执行某些操作，例如开始一个新段落，或将短语设置为斜体或粗体字符。ISO/IEC (2016) 的 Office Open XML 和 Knuth (1986) 设计的 (La)TeX 格式是广泛使用的标记语言（表 4.13）。

虽然 TeX 是由一个人创建，然后由一个用户组（TUG）维护的，但 Office Open XML 已被采纳为国际标准。当前许多标准的一个共同点是，它们都源于标准通用标记语言（SGML）。SGML 本可能失败并成为一个被遗忘的国际倡议。但是，互联网和万维网使用了超文本标记语言（HTML），这是 SGML 的一种特定实现，从而确保了它的传承。在接下来的章节中，我们将介绍**可扩展标记语言**（XML），它建立在确保了 HTML 成功的简单性之上，并将其扩展以处理任何类型的数据。

#### 4.4.1 XML 概述

XML 是一种定义文档结构化方式的标记语言。XML 可以包含逻辑标记和表现标记。逻辑标记描述文档的结构和组织，例如标题、章节以及章节内的段落。表现标记描述文本外观，允许用户将句子设置为斜体或粗体，或插入分页符。与其他标记语言（如 HTML）不同，XML 没有预定义的标签集。程序员需要定义这些标签及其含义。

XML 将结构指令的定义与内容（即数据）分离开来。结构指令通常在文档类型定义（DTD）中描述，DTD 对一类 XML 文档进行建模。DTD 对应于特定的标签集，使用户能够标记文本。DTD 列出了合法的标签及其与其他标签的关系，例如，定义什么是章节并验证其是否包含标题。在 DTD 定义的编码方案中，有：

- 可扩展超文本标记语言（XHTML），它是 HTML 的一种简洁的 XML 实现，用于对互联网网页进行建模；
- 文本编码倡议（TEI），被一些学术项目用于编码文本，特别是文学作品；
- DocBook，被出版商和开源项目用于制作书籍和技术文档。

DTD 由三种类型的组件组成，称为元素、属性和实体。DTD 和 XML 文档的注释包含在 `<!--` 和 `-->` 标签之间。

##### 元素

元素是 XML 文档的逻辑单元。它们由周围的标签分隔。一个包含在尖括号中的开始标签位于元素内容之前，一个结束标签终止它。结束标签与开始标签相同，但带有 `/` 前缀。XML 标签必须平衡，这意味着每个开始标签后面必须跟一个结束标签。这是一个受 DocBook 规范启发的简单 XML 文档示例：

```
<!-- My first XML document -->
<book>
  <title>Language Processing Cookbook</title>
  <author>Pierre Cagné</author>
  <!-- Image to show on the cover -->
  <img></img>
  <text>Here comes the text!</text>
</book>
```

其中 `<book>` 和 `</book>` 是合法标签，分别表示书的开始和结束，`<title>` 和 `</title>` 表示标题的开始和结束。**空元素**，如图像 `<img></img>`，可以简写为 `<img/>`。与 HTML 不同，XML 标签区分大小写：`<TITLE>` 和 `<title>` 定义不同的元素。
我们可以用解析树来可视化 XML 文档的结构，如图 4.1 所示，对应于我们的第一个 XML 文档。

##### 属性

一个元素可以有属性，即附加到元素的一组属性。让我们补充我们的 **book** 示例，使 `<title>` 元素具有一个对齐方式，其可能值为左对齐、右对齐或居中，以及一个字符样式，可从下划线、粗体或斜体中选择。我们还要指出 `<img>` 从哪里获取图像文件。DTD（如果存在）会指定这些元素的可能属性以及实际属性值将从中选择的值列表。元素的实际属性以名称-值对的形式在元素开始标签中提供。

让我们将对齐和样式属性命名为 `align` 和 `style`，并将其设置为粗体字符和居中，并将 `img` 元素的图像文件名存储在 `src` 属性中。XML 文档中的标记将如下所示：

```
xml
<title align="center" style="bold">
    Language Processing Cookbook
</title>
<author>Pierre Cagné</author>
<img src="pierre.jpg"/>
```

##### 实体

最后，实体是指向特定数据的名称。它可以是一个带重音的字符、符号、字符串，也可以是文本或图像文件。程序员在 DTD 中声明或定义引用实体的变量，然后在 XML 文档中使用它们。在解析过程中，解析器会将这些名称替换为它们对应的内容。

实体有两种类型：通用实体和参数实体。通用实体，或简称实体，在 DTD 中声明并在 XML 文档中使用。参数实体仅在 DTD 中使用。这两种类型的实体对应于两种不同的上下文。它们的声明和引用方式不同。

在 XML 文档中引用实体时，需要将其名称包含在起始分隔符 `&` 和结束分隔符 `;` 之间，例如 `&EntityName;`。当 XML 解析器遇到此引用时，会将其替换为 `EntityName` 的内容。

XML 识别一组预定义或隐式定义的实体，这些实体不需要在 DTD 中声明。这些实体用于编码特殊字符或带重音的字符。它们可以分为两组。第一组由五个预定义实体组成（表 4.14）。它们对应于 XML 标准使用的字符，这些字符不能直接在文档中使用。第二组称为数字字符实体，用于插入非 ASCII 符号或字符。

表 4.14 XML 的预定义实体

| 符号 | 实体编码 | 含义 |
| :--- | :--- | :--- |
| < | &lt; | 小于 |
| > | &gt; | 大于 |
| & | &amp; | 和号 |
| " | &quot; | 引号 |
| ' | &apos; | 撇号 |

字符引用由 Unicode 十六进制数字组成，用 `&#x` 和 `;` 分隔，例如 `&#xe9;` 表示 É，`&#xA9;` 表示 ©。

#### 4.4.2 XML 与数据库

虽然我们引入 XML 是为了注释语料库和叙述性文档，但许多应用程序使用它来存储和交换结构化数据，如记录、数据库或配置文件。事实上，使用 XML 以属性名和值的集合形式创建表格数据很容易：我们只需要定义元素来标记名称（或键）和值。这样的结构称为字典，如下所示：

```
<dict>
    <key>language</key> <value>German</value>
    <key>currency</key> <value>euro</value>
</dict>
```

XML 一经创建，就因其简单性、可移植性以及解析器的广泛可用性，在程序开发者中获得了极大的普及。人们发现使用 XML 比创建自己的解决方案更容易。

### 4.5 从网络收集语料库

虽然收集语料库曾经是一项相对繁琐的操作，但网络的出现使其变得轻而易举。网络现在是无数文档的宿主，这些文档只等着被获取，这个过程也称为*网络爬取*。

#### 4.5.1 使用 Python 爬取文档

Python 有一组模块，使程序员能够根据给定的地址（URL）下载网页内容。要获取关于亚里士多德的维基百科页面，我们只需一个3行的程序：

```python
import requests

url_en = 'https://en.wikipedia.org/wiki/Aristotle'
html_doc = requests.get(url_en).text
```

其中我们使用了`requests`模块，`get()`函数来打开并读取页面，以及`text`属性来访问HTML文档。

打印`html_doc`变量会显示带有所有标记的页面：

```html
<!DOCTYPE html>
<html lang="en" dir="ltr" class="client-nojs">
<head>
<meta charset="UTF-8"/>
<title>Aristotle - Wikipedia, the free encyclopedia</title>
...
```

#### 4.5.2 HTML

HTML与XML类似，具有特定的元素，例如`<title>`用于标记标题，`<body>`用于页面主体，`<h1>`、`<h2>`、...、`<h6>`用于从最高级到最低级的标题，`<p>`用于段落等。尽管现在情况已非如此，但HTML过去是通过DTD（文档类型定义）来定义的。

HTML最重要的特性之一是能够通过超链接定义指向网络上任何页面的链接。我们使用`<a>`元素（锚点）及其`href`属性来创建这样的超链接，如下所示：

```html
<a href="https://en.wikisource.org/wiki/Author:Aristotle">
    Wikisource</a>
```

其中，起始和结束`<a>`标签内的文本，*Wikisource*，将在页面上显示为蓝色，并且对用户交互敏感。在维基百科的语境中，这种蓝色文本被称为标签，或者用网络术语来说，是一个锚点。如果用户点击它，他/她将被转移到存储在`href`属性中的页面：[https://en.wikisource.org/wiki/Author:Aristotle](https://en.wikisource.org/wiki/Author:Aristotle)。这部分被称为链接或目标。在我们的例子中，它将指向Wikisource，一个免费文本库，这里具体指向亚里士多德作品的英文翻译。

#### 4.5.3 解析HTML

在我们将语言处理组件应用于从网络收集的页面之前，我们需要解析其HTML结构并提取数据。为此，我们将使用Beautiful Soup，一个非常流行的HTML解析器（[https://www.crummy.com/software/BeautifulSoup/](https://www.crummy.com/software/BeautifulSoup/)）。

与上一节一样，我们使用requests模块获取文档。然后我们用Beautiful Soup解析它，需要指定使用哪个HTML解析器。在下面的代码中，我们使用标准的Python解析器html.parser：

```python
import bs4
import requests

url_en = 'https://en.wikipedia.org/wiki/Aristotle'
html_doc = requests.get(url_en).text
parse_tree = bs4.BeautifulSoup(html_doc, 'html.parser')
```

`parse_tree`变量包含已解析的HTML文档，我们可以从中访问其元素及其属性。我们通过`parse_tree`的`title`属性（`parse_tree.title`）访问标题及其标记，并通过`parse_tree.title.text`访问标题内容：

```python
parse_tree.title
# <title>Aristotle - Wikipedia, the free encyclopedia</title>
parse_tree.title.text
# Aristotle - Wikipedia, the free encyclopedia
```

第一个标题h1对应于文章的标题，

```python
parse_tree.h1.text
# Aristotle
```

而h2标题包含其副标题。我们使用`find_all()`方法访问副标题列表：

```python
headings = parse_tree.find_all('h2')
[heading.text for heading in headings]
# ['Contents', 'Life', 'Thought', 'Loss and preservation of
his works', 'Legacy', 'List of works', 'Eponyms', 'See also',
'Notes and references', 'Further reading', 'External links',
'Navigation menu']
```

最后，我们可以用这个语句轻松地从网页中找到所有链接和标签：

```python
links = parse_tree.find_all('a', href=True)
```

其中我们收集所有具有`href`属性的锚点。然后，我们创建标签列表：

```python
[link.text for link in links]
```

以及使用`get()`方法创建链接列表：

```python
[link.get('href') for link in links]
```

如果没有链接，这将返回`None`。或者，我们可以用字典表示法查找链接：

```python
[link['href'] for link in links]
```

如果没有链接，这将引发`KeyError`。这不应该发生，因为我们在收集链接时指定了`href=True`。

网络地址（URL）可以是绝对地址，即包含主机名的完整地址，如[https://en.wikipedia.org/wiki/Aristotle](https://en.wikipedia.org/wiki/Aristotle)，也可以是相对于起始页的相对地址，仅包含文件名，如`/wiki/Organon`。如果我们需要访问后者，我们需要从相对地址创建一个绝对地址，[https://en.wikipedia.org/wiki/Organon](https://en.wikipedia.org/wiki/Organon)。我们可以使用`urljoin()`函数和这个程序来实现：

```python
from urllib.parse import urljoin

url_en = 'https://en.wikipedia.org/wiki/Aristotle'
...
[urljoin(url_en, link['href']) for link in links]
# 绝对地址列表
```

### 4.6 延伸阅读

许多操作系统，如Windows、macOS和Unix，或编程语言已经采用了Unicode，并考虑了计算机的语言参数。基本的词汇方法，如日期和货币格式化、单词排序和索引，现在在操作系统级别得到支持。操作系统或编程语言提供了工具箱和例程，你可以在应用程序中使用。

Unicode联盟发布了描述标准各个方面的书籍、规范和技术报告。*《Unicode标准》*（Unicode联盟 2022）是最全面的文档，而Whistler和Scherer（2023）详细描述了Unicode排序算法。这两份文档都可以从Unicode网站<sup>1</sup>以电子格式获取。Unicode联盟还维护着一个公开且最新的字符数据库<sup>2</sup>。IBM在Java和C++中实现了一个大型的Unicode组件库，这些组件作为开源软件提供<sup>3</sup>。

Pandas是存储、操作和分析表格数据的便捷工具。它具有许多统计和数据库功能，使其可与商业电子表格相媲美。这解释了为什么它在Python和机器学习社区中变得流行。Pandas的创建者McKinney（2022）写了一本关于它的书，这是一个极好的参考。网上也有许多Pandas教程。

<sup>1</sup> [https://home.unicode.org/](https://home.unicode.org/)
<sup>2</sup> [https://www.unicode.org/ucd/](https://www.unicode.org/ucd/)
<sup>3</sup> [https://icu.unicode.org/](https://icu.unicode.org/)

HTML和XML标记标准在不断发展。它们的规范可从万维网联盟⁴获取。大多数编程语言都有HTML和XML解析器。Beautiful Soup是Python中最流行的一个，并且有优秀的文档⁵。最后，关于XML的一个好参考是*《Learning XML》*（Ray 2003）。

⁴ https://www.w3.org/

⁵ https://www.crummy.com/software/BeautifulSoup/

## 第5章
用于数值计算的Python

![](img/39cfff310d50245d61f3d39d37c665c1_133_0.png)

> 微积分！
> 莱布尼茨的格言

机器学习现在对于自然语言处理至关重要。这个领域使用数学模型，其中向量和矩阵运算是创建或简单使用算法的基本工具。Python的一个引人注目的特性是其数值模块NumPy，它极大地简化了数值计算。使用它，向量加法或矩阵乘法只需一行语句即可完成。PyTorch是另一个线性代数工具库，配备了额外的机器学习功能，我们将在本书中广泛使用。

在本章中，我们将回顾基本的NumPy数据结构、运算符和函数，以及PyTorch的相应内容。我们将在一个文本语料库上进行说明，我们将计算字符数并应用算术运算和线性函数。在第2.6.7节中，我们使用了字典。使用这种数据结构，我们可以定义函数来缩放计数或跨语料库的所有文本求和。我们将看到，使用NumPy数组或PyTorch张量可以更轻松地完成这些操作。首先，我们将用向量表示文本，用矩阵表示数据集。然后，我们将使用该矩阵来计算文本之间的成对相似度。

除了Python模块，我们还将参考它们的底层数学模型：向量空间。我希望这将有助于理解本章的更广泛背景。然而，这并不能替代一门严肃的线性代数课程，如果需要，读者可以借助该主题的优秀教程来补充他们的知识。

### 5.1 数据集

在本章中，我们将使用第2.14节收集的经典文本来举例说明数学运算。首先，我们将文本存储在一个列表的列表中：

```
titles = ['iliad', 'odyssey', 'eclogue', 'georgics', 'aeneid']

texts = []
for title in titles:
    texts += [classics[title]]
```

使用第2.16节中的`Text`类，我们计算字符数：

```
cnt_dicts = []
for text in texts:
    cnt_dicts += [Text(text).count_letters()]
```

然后我们从存储在列表中的字典中提取计数：

```
cnt_lists = []
for cnt_dict in cnt_dicts:
    cnt_lists += [list(map(lambda x: cnt_dict.get(x, 0),
                           alphabet))]

cnt_lists[0][:3]    # [51016, 8938, 11558]
```

表5.1显示了前十个字母的计数。

### 5.2 向量

向量、矩阵，以及更一般的张量，是统计和机器学习中的基本数学对象。我们将用它们来表示、存储和处理数据集。它们对应的数据结构是NumPy数组或PyTorch张量。我们从向量开始，向量是$n$个数字的元组，例如2、3或26。我们称这些数字为向量坐标。

表5.1 数据集文本中前十个字母表字母的计数

| 标题 | a | b | c | d | e | f | g | h | i | j |
|---|---|---|---|---|---|---|---|---|---|---|
| 伊利亚特 | 51,016 | 8938 | 11,558 | 28,331 | 77,461 | 16,114 | 12,595 | 50,192 | 38,149 | 1624 |
| 奥德赛 | 37,627 | 6595 | 8580 | 20,736 | 59,777 | 10,449 | 9803 | 34,785 | 28,793 | 424 |
| 牧歌 | 2716 | 577 | 722 | 1440 | 4363 | 846 | 806 | 2508 | 2250 | 22 |
| 农事诗 | 6841 | 1618 | 2016 | 4027 | 12,110 | 2424 | 2147 | 6987 | 6035 | 59 |
| 埃涅阿斯纪 | 36,675 | 6867 | 10,023 | 23,862 | 55,367 | 11,618 | 9606 | 33,055 | 30,576 | 907 |

#### 5.2.1 表示计数

使用NumPy，我们用`array()`类为语料库中的每个文本创建字母计数向量。输入是一个列表，输出是一个数组对象，如下所示：

```
import numpy as np

np.array([2, 3])           # array([2, 3])
np.array([1, 2, 3])        # array([1, 2, 3])
```

对于我们语料库中的文本，我们有：

```
iliad_cnt = np.array(cnt_lists[0])
odyssey_cnt = np.array(cnt_lists[1])
eclogue_cnt = np.array(cnt_lists[2])
georgics_cnt = np.array(cnt_lists[3])
aeneid_cnt = np.array(cnt_lists[4])

odyssey_cnt   # array([37627,  6595,  8580, 20736, ...])
```

#### 5.2.2 数据类型

与Python列表不同，NumPy数组的所有元素都具有相同的数据类型以优化计算，例如64位整数、32位浮点数或布尔值。此类型存储在`dtype`属性中，这里是64位整数：

```
odyssey_cnt.dtype   # dtype('int64')
```

我们在创建对象时可以选择性地将其作为参数给出：

```
np.array([1, 2, 3], dtype='float64')
# array([1.0, 2.0, 3.0])

np.array([0, 1, 2, 3], dtype='bool')
# array([False,  True,  True,  True])
```

否则，NumPy将尝试从元组中的数字推断它：

```
np.array([1, 2, 3]).dtype
# dtype('int64')
```

NumPy和PyTorch中都有许多数值数据类型，这里不可能全部描述。读者应参考文档。

#### 5.2.3 向量的大小

`shape`属性给出了向量的坐标数，也称为向量空间的维度，这里是26，即字母表中的字母数：

```
odyssey_cnt.shape   # (26,)
```

#### 5.2.4 索引和切片

我们使用索引和切片表示法在NumPy中访问向量坐标，读取或写入，就像Python列表一样。索引从0开始，遵循大多数编程语言，与从1开始的数学惯例相反。

```
vector = np.array([1, 2, 3, 4])
vector[1]   # 2
vector[:1]  # array([1])
vector[1:3] # array([2, 3])
```

#### 5.2.5 运算

我们可以对NumPy数组使用算术运算：加法、减法和标量乘法：

```
np.array([1, 2, 3]) + np.array([4, 5, 6])
# array([5, 7, 9])

3 * np.array([1, 2, 3])
# array([3, 6, 9])
```

使用我们的数据集，我们计算荷马作品的字符计数、它们的差值等：

```
iliad_cnt + odyssey_cnt     # array([88643,  15533,  20138, ...])
iliad_cnt - odyssey_cnt     # array([13389,   2343,   2978, ...])
iliad_cnt - 2 * odyssey_cnt # array([-24238,  -4252,      ...])
```

#### 5.2.6 与列表的比较

尽管加法和乘法中使用的符号看起来非常直观，但我们必须确保将它们应用于正确的数据结构。如果我们尝试将它们与Python列表一起使用，这将导致连接：

```
[1, 2, 3] + [4, 5, 6]
# [1, 2, 3, 4, 5, 6]

3 * [1, 2, 3]
# [1, 2, 3, 1, 2, 3, 1, 2, 3]
```

#### 5.2.7 PyTorch

PyTorch的语法与NumPy非常相似。我们这里只概述主要区别。

##### PyTorch张量

NumPy数组的等价物在PyTorch中称为张量。与NumPy一样，我们从列表创建它们，但这次使用`tensor()`类：

```
import torch

torch.tensor([2, 3])      # tensor([2, 3])
torch.tensor([1, 2, 3])  # tensor([1, 2, 3])
```

对于我们数据集中的一个文本：

```
iliad_cnt_pt = torch.tensor(cnt_lists[0])
iliad_cnt_pt  # tensor([51016, 8938, 11558, ...])
```

##### PyTorch数据类型

数据类型也与NumPy相似：

```
torch.tensor([1, 2, 3]).dtype
# torch.int64

torch.tensor([1, 2, 3], dtype=torch.float64)
# tensor([1., 2., 3.], dtype=torch.float64)

torch.tensor([0, 1, 2, 3], dtype=torch.bool)
# tensor([False, True, True, True])
```

##### PyTorch中的大小

PyTorch使用`size()`方法获取坐标数：

```
iliad_cnt_pt.size()
# torch.Size([26])
```

##### PyTorch中的索引

表示法与NumPy相同，只是标量也是张量。

```
vector = torch.tensor([1, 2, 3, 4])
vector[1]   # tensor(2)
vector[:1]  # tensor([1])
vector[1:3] # tensor([2, 3])
```

##### NumPy/PyTorch转换

我们可以将NumPy数组转换为PyTorch张量：

```
np_array = np.array([1, 2, 3])
tensor = torch.from_numpy(np_array)
# tensor([1, 2, 3])
```

其中两个变量共享相同的内存，反之亦然：

```
tensor = torch.tensor([1, 2, 3])
np_array = tensor.numpy()
# array([1, 2, 3])
```

##### PyTorch设备

PyTorch和NumPy之间的一个显著区别是，我们可以使用`device`参数指定执行计算的处理器。默认设备是中央处理单元（CPU），但使用图形处理单元（GPU）计算要快得多。有多种GPU制造商具有不同的编程接口。最流行的是Nvidia公司的计算统一设备架构（CUDA）。这是机器学习中的事实标准。金属性能着色器（MPS）是苹果公司的竞争对手。

我们通过`device`属性访问张量设备。默认情况下，张量在CPU上创建：

```
tensor = torch.tensor([1, 2, 3])
tensor.device
# tensor([1, 2, 3], device='cpu')
```

我们通过以下代码块检查机器上是否有可用的CUDA或MPS设备：

```
torch.cuda.is_available()
# False

torch.backends.mps.is_available()
# True
```

我们使用此代码块设置设备，如果GPU不可用，则回退到CPU：

```
if torch.cuda.is_available():
    device = torch.device('cuda')
elif torch.backends.mps.is_available():
    device = torch.device('mps')
else:
    device = torch.device('cpu')

device # device(type='mps')
```

我们使用以下命令在特定设备上创建张量：

```
tensor = torch.tensor([1, 2, 3], device=device)
```

```
tensor
# tensor([1, 2, 3], device='mps:0')
```

我们使用`to()`方法将张量移动到设备。通过这些语句，我们在CPU上创建一个张量并将其移动到GPU：

```
tensor = torch.tensor([1, 2, 3]) # 在CPU上
tensor.to(device)                # 如果可用，则在GPU上
# tensor([1, 2, 3], device='mps:0')
```

#### 5.2.8 数学背景：向量空间

我们刚才所做的可以用数学中的向量空间来建模。在本节中，我们定义术语并指定一些概念。向量空间是一组称为向量的元素。向量空间具有固定的维度$n$，向量表示为$\mathbb{R}^n$元组，例如：

- 如果$n = 2$，$\mathbb{R}^2$向量如$(2, 3)$，
- 如果$n = 3$，$\mathbb{R}^3$向量如$(1, 2, 3)$，
- 更一般地，$\mathbb{R}^n$中的$n$维向量：$(1, 2, 3, 4, \dots)$，

在我们的例子中，我们使用了26维向量来按字母顺序排列存储文本的字符计数。

一个$n$维向量空间有两个称为：

1. 两个向量的加法，记为$+$；
2. 向量与标量（实数）的乘法，用点“$\cdot$”表示。

设$\mathbf{u}$和$\mathbf{v}$是两个向量：

$$\mathbf{u} = (u_1, u_2, \dots, u_n),$$
$$\mathbf{v} = (v_1, v_2, \dots, v_n),$$

$\lambda$是一个标量。运算的结果是：

1. 加法：$\mathbf{u} + \mathbf{v}$，一个向量：$(u_1 + v_1, u_2 + v_2, \dots, u_n + v_n)$；
2. 标量乘法：$\lambda \cdot \mathbf{u}$，一个向量。我们通常省略点：$(\lambda u_1, \lambda u_2, \dots, \lambda u_n)$。

我们看到它们在NumPy和PyTorch中有直接的实现。

### 5.3 NumPy函数

NumPy拥有本书中我们需要的所有基本数学函数。当输入值是数组时，NumPy函数应用于每个单独的元素。我们说这些函数是**向量化**的。数学函数的例子包括平方根和余弦函数。我们设定小数点后三位的精度：

```
np.set_printoptions(precision=3)
```

然后应用这些函数：

```
np.sqrt(iliad_cnt)
    # array([225.867,  94.541, 107.508, ...])
np.cos(iliad_cnt)
    # array([-0.948, -0.986, -0.997,  0.993, ...])
```

这与仅适用于单个数字（而非数字列表）的Python函数形成对比。以下语句：

```
math.sqrt(iliad_cnt)  # TypeError
```

会抛出类型错误。
不过，我们可以使用`np.vectorize()`将Python函数向量化：

```
np_sqrt = np.vectorize(math.sqrt)
np_sqrt(iliad_cnt)
    # array([225.867,  94.541, 107.508, ...])
```

Python的`sum()`函数返回列表中各项的和。NumPy将返回数组中所有元素的和：

```
np.sum(odyssey_cnt)  # 472937
```

利用这个和，我们可以计算字母的相对频率，首先从计数向量开始，可以表示为标量与向量的乘积，λv，其中λ是和的倒数，v是计数向量：

```
iliad_dist = (1/np.sum(iliad_cnt)) * iliad_cnt
odyssey_dist = (1/np.sum(odyssey_cnt)) * odyssey_cnt
```

或者表示为除法：

```
iliad_cnt / np.sum(iliad_cnt)
    # array([0.081, 0.014, 0.018, 0.045, ...])
odyssey_cnt / np.sum(odyssey_cnt)
    # array([0.08 , 0.014, 0.018, 0.044, ...])
```

除了`np.vectorize()`之外，PyTorch也有类似的功能，本节将跳过不讲。

### 5.4 点积

两个等长向量 **u** = (u₁, u₂, ..., uₙ) 和 **v** = (v₁, v₂, ..., vₙ) 的点积定义为 **u** · **v** = Σᵢ uᵢvᵢ。对应的NumPy函数是`np.dot()`或中缀运算符`@`：

```
np.dot(np.array([1, 2, 3]), np.array([4, 5, 6])) # 32
np.array([1, 2, 3]) @ np.array([4, 5, 6])         # 32
```

现在让我们将其应用于从*伊利亚特*和*奥德赛*中提取的两个字母频率向量：

```
np.dot(iliad_dist, odyssey_dist)
# 0.06581149298284382
```

或者使用`@`：

```
iliad_dist @ odyssey_dist
# 0.06581149298284382
```

#### 5.4.1 向量的欧几里得范数

一个向量与自身的点积定义了欧几里得向量空间中的一个度量。它的平方根称为范数：

$||\mathbf{u}|| = \sqrt{\mathbf{u} \cdot \mathbf{u}}$

它对应于向量的大小（长度）。

- 在NumPy中，我们使用`np.linalg.norm()`函数来计算它：

  ```
  np.linalg.norm(np.array([1, 2, 3]))
  # 3.74
  ```

- 在PyTorch中，只需使用`torch.linalg.vector_norm()`：

  ```
  torch.linalg.vector_norm(torch.tensor([1.0, 2.0, 3.0]))
  # tensor(3.74)
  ```

#### 5.4.2 两个向量的余弦

最后，利用前面章节的运算符和函数，我们可以计算两个向量之间夹角的广义余弦。我们将把它应用于文档或单词的数值表示。这是一个我们将经常用来量化它们相似性的属性。给定两个向量$\mathbf{u}$和$\mathbf{v}$，它们夹角的余弦定义为它们的点积除以它们范数的乘积：

$\cos(\widehat{\mathbf{u}, \mathbf{v}}) = \frac{\mathbf{u} \cdot \mathbf{v}}{||\mathbf{u}|| \cdot ||\mathbf{v}||}$

现在我们将这个方程应用于代表*伊利亚特*和*奥德赛*的两个字母频率向量，得到余弦值：

```
(iliad_dist @ odyssey_dist) / (
    np.linalg.norm(iliad_dist) *
    np.linalg.norm(odyssey_dist))
# 0.9990787113863588
```

余弦值为1对应于零夹角。0.999的值意味着这两部作品的字母分布非常接近。

#### 5.4.3 数学中的点积

在数学中，点积是一种双线性形式，它将两个向量映射到一个标量：

$\mathbb{R}^n \times \mathbb{R}^n \rightarrow \mathbb{R}$

$f(\mathbf{u}, \mathbf{v}) = z$。

给定两个向量$\mathbf{u}$和$\mathbf{v}$，其中：

$\mathbf{u} = (u_1, u_2, \ldots, u_n)$,
$\mathbf{v} = (v_1, v_2, \ldots, v_n)$,

它定义为

$\mathbf{u} \cdot \mathbf{v} = \sum_i u_i v_i$。

当向量空间中加入这种乘积时，我们就得到了一个欧几里得向量空间。

#### 5.4.4 逐元素乘积

我们还可以定义一种逐元素乘积，称为哈达玛积：

$\mathbf{u} \odot \mathbf{v} = (u_1 v_1, u_2 v_2, \ldots, u_n v_n)$。

哈达玛积不是向量空间的一部分，但它是一种方便的操作。

在NumPy和PyTorch中，逐元素乘积运算符是`*`：

```
np.array([1, 2, 3]) * np.array([4, 5, 6])
# array([ 4, 10, 18])
```

它不应与点积$\bullet$混淆。

### 5.5 矩阵

在统计学中，数据传统上排列在表格中，其中行代表观测值或对象，列代表特定属性的值。在表5.1中，每行与一个特定的文本或文档相关联，并且给定一行，各列显示字母计数。这是本书遵循的数据集格式。

跳过表5.1中的第一列和给出文本和字母名称的第一行，我们得到一个具有统一数值数据类型的矩形表格，称为**矩阵**。当与数据集关联时，我们通常将其表示为$X$：

$$X = \begin{bmatrix} 51016 & 8938 & 11558 & 28331 & 77461 & 16114 & 12595 & 50192 & 38149 & 1624 \\ 37627 & 6595 & 8580 & 20736 & 59777 & 10449 & 9803 & 34785 & 28793 & 424 \\ 2716 & 577 & 722 & 1440 & 4363 & 846 & 806 & 2508 & 2250 & 22 \\ 6841 & 1618 & 2016 & 4027 & 12110 & 2424 & 2147 & 6987 & 6035 & 59 \\ 36675 & 6867 & 10023 & 23862 & 55367 & 11618 & 9606 & 33055 & 30576 & 907 \end{bmatrix}$$

#### 5.5.1 NumPy中的矩阵

类似于向量，我们从计数的列表的列表创建一个矩阵，这次包含整个数据集：

```
hv_cnts = np.array(cnt_lists)

hv_cnts  # array([[51016,  8938, 11558, ...],
         #        [37627,  6595,  8580, ...], ...])
```

与向量一样，数据类型是从输入数字推断出来的，是一个64位整数：

```
hv_cnts.dtype  # dtype('int64')
```

而形状，这次给出了矩阵的大小，这里是$5 \times 26$，因为我们有5个文本，由26个字母的计数表示：

```
hv_cnts.shape  # (5, 26)
```

#### 5.5.2 索引和切片

与向量一样，我们使用索引来读取或赋值数组中的元素，例如：

```
iliad_cnt[2]  # 11558
hv_cnts[1, 2]  # 8580
```

切片运算符使我们能够提取数组的部分：

```
hv_cnts[:, 2]    # array([11558,  8580,   722,  2016, 10023])
hv_cnts[1, :]    # array([37627,  6595,  8580, 20736, ...])
hv_cnts[1, :2]   # array([37627,  6595])
hv_cnts[3, 2:4]  # array([2016, 4027])
hv_cnts[3:, 2:4] # array([[ 2016,  4027],
                  #        [10023, 23862]])
```

切片也可以被赋值。

#### 5.5.3 张量的阶和维度

要访问向量中的一个元素，我们需要一个索引；对于矩阵，我们需要两个索引。更一般地，我们通过索引的数量来表征多维数组或张量。这个数量称为张量的阶，其中每个索引对应于数组的一个轴。在NumPy中，轴从0开始编号。对于矩阵，轴0对应于沿行的垂直轴，而轴1是沿列的水平轴。

请注意，阶、秩和维度之间经常存在混淆。阶通常被（不恰当地）称为秩。在NumPy中，数组的索引数量称为维数，存储在`ndim`属性中：

```
odyssey_cnt.ndim    # 1
hv_cnts.ndim        # 2
```

因此，矩阵是一个二维数组。

在数学中，矩阵的大小是（行数，列数）这一对数。它们被称为矩阵的维度。我们已经看到NumPy将其称为形状。

#### 5.5.4 标量加法和乘法

与向量一样，我们将两个大小相同的矩阵相加，例如大小为(2, 2)的矩阵：

$$A = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix}; B = \begin{bmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{bmatrix}$$

通过将相同位置的元素相加：

$$A + B = \begin{bmatrix} a_{11} + b_{11} & a_{12} + b_{12} \\ a_{21} + b_{21} & a_{22} + b_{22} \end{bmatrix},$$

例如：

$$\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} + \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix} = \begin{bmatrix} 6 & 8 \\ 10 & 12 \end{bmatrix}.$$

我们将矩阵乘以标量，即乘以每个元素：

$$\lambda A = \begin{bmatrix} \lambda a_{11} & \lambda a_{12} \\ \lambda a_{21} & \lambda a_{22} \end{bmatrix},$$

例如：

$$0.5 \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 0.5 & 1 \\ 1.5 & 2 \end{bmatrix}.$$

这两种运算在 NumPy 中都有直接的实现：

```
np.array([[1, 2], [3, 4]]) + np.array([[5, 6], [7, 8]])
# array([[ 6,  8],
#        [10, 12]])

0.5 * np.array([[1, 2], [3, 4]])
# array([[0.5, 1. ],
#        [1.5, 2. ]])
```

以下是使用我们数据集的另一个示例：

```
hv_cnts - 2 * hv_cnts  # array([[-51016,  -8938, -11558, ...],
#        [-37627,  -6595,  -8580, ...], ...])
```

#### 5.5.5 PyTorch 中的矩阵

在 PyTorch 中，我们使用与 NumPy 类似的语法创建矩阵：

```
hv_cnts_pt = torch.tensor(cnt_lists)
hv_cnts_pt  # tensor([[51016,  8938, 11558, ...],
#        [37627,  6595,  8580, ...], ...])
```

我们通过以下方式获取数据类型：

```
hv_cnts_pt.dtype        # torch.int64
```

维度数（阶）：

```
hv_cnts_pt.dim()        # 2
```

大小：

```
hv_cnts_pt.size()       # torch.Size([5, 26])
```

以及特定维度的大小，使用 `dim` 参数名：

```
hv_cnts_pt.size(dim=0)    # 5
hv_cnts_pt.size(dim=1)    # 26
```

与其他 Python 索引一样，我们可以使用负数，-1 表示最后一个维度：

```
hv_cnts_pt.size(dim=-1)   # 26
```

#### 5.5.6 矩阵创建函数

NumPy 和 PyTorch 都提供了创建具有特定初始值的 (m, n) 大小矩阵的函数，例如：

-   用零填充：`np.zeros((m,n))` 和 `torch.zeros((m,n))`；
-   用一填充：`np.ones((m,n))` 和 `torch.ones((m,n))`；
-   用均匀分布的随机值填充：`np.random.rand(m, n)` 和 `torch.rand(m, n)`；
-   用正态分布的随机值填充：`np.random.randn(m, n)` 和 `torch.randn(m, n)`。

我们使用 `np.eye(n)` 和 `torch.eye(n)` 创建对角线为一、其他位置为零的单位方阵。

#### 5.5.7 应用函数

与向量一样，我们可以将 NumPy 和 PyTorch 函数（如平方根或余弦）应用于矩阵的所有元素。我们也可以选择性地将它们应用于特定维度，例如，按列计算总和以获得整个语料库中某个字母的计数，或按行计算总和以获得文本中字母的总数。为此，我们必须在 NumPy 中指定 `axis` 参数的值，0 表示沿行方向，因此给出每列的总和，1 表示沿列方向，给出每行的总和：

```
np.sum(hv_cnts)            # 1705964
np.sum(hv_cnts, axis=0)    # array([ 134875,  24595,  32899, ...])
np.sum(hv_cnts, axis=1)    # array([629980, 472937,  36313,  96739,
        469995])
```

在 PyTorch 中，我们使用 `dim` 参数：

```
torch.sum(hv_cnts_pt)            # tensor(1705964)
torch.sum(hv_cnts_pt, dim=0)     # tensor([ 134875,  24595,  32899, ...])
torch.sum(hv_cnts_pt, dim=1)     # tensor([629980, 472937,  36313,  96739,
        469995])
```

#### 5.5.8 转置和重塑数组

矩阵的转置是一个操作，我们交换元素的索引。$X = [x_{ij}]$ 的转置记为 $X^T = [y_{ij}]$，其中 $y_{ij} = x_{ji}$。我们在 NumPy 或 PyTorch 中通过添加 `T` 后缀来转置矩阵：

```
hv_cnts.T  # array([[51016, 37627,  2716,  6841, 36675],
       [ 8938,  6595,   577,  1618,  6867],
       [11558,  8580,   722,  2016, 10023],
       ...]])
```

请注意，NumPy 向量（一阶张量）的转置是同一个向量。`iliad_cnt` 的转置：

```
iliad_cnt.T  # array([51016,  8938, 11558,...])
```

与 `iliad_cnt` 相同。
在程序中转置 NumPy 向量可能是一个设计错误。在 PyTorch 中，对维度不为 2 的张量执行此操作已被弃用，并会打印警告（在未来版本中将抛出错误）。
向量的视觉表示，如行或列，例如：

$\mathbf{x} = [x_1, x_2, \dots, x_n]$ 和 $\mathbf{y} = \begin{bmatrix} y_1 \\ y_2 \\ \dots \\ y_n \end{bmatrix}$，

从数值角度来看是等价的。如果我们想区分它们，我们必须创建行向量或列向量，它们实际上是矩阵，我们需要在 NumPy 和 PyTorch 中明确说明这一点。我们使用这些索引创建单行矩阵（$1 \times n$ 矩阵）或单列矩阵（$n \times 1$ 矩阵）：

$\mathbf{x} = [x_{1,1}, x_{1,2}, \dots, x_{1,n}]$ 和 $\mathbf{y} = \begin{bmatrix} y_{1,1} \\ y_{2,1} \\ \dots \\ y_{n,1} \end{bmatrix}$。

我们的行或列向量的元素现在有两个索引，我们可以转置它们。行向量的转置是列向量，反之亦然。
我们通过将其包装在列表中来创建行向量：

```
np.array([iliad_cnt])  # array([[51016,  8938, 11558, ...]])
np.array([iliad_cnt]).shape  # (1, 26)
```

然后我们通过转置行向量来创建列向量：

```
np.array([iliad_cnt]).T  # array([[51016],
       [ 8938],
       [11558], ...])
```

我们也可以使用 `reshape` 并指定新的形状参数来改变向量或矩阵的形状，例如：

```
iliad_cnt.reshape(1, 26)
```

以创建行向量，或者让 NumPy 用 -1 猜测缺失的维度：

```
iliad_cnt.reshape(1, -1)   # array([[51016,  8938, 11558, ...]])
```

我们类似地创建列向量：

```
iliad_cnt.reshape(-1, 1)   # array([[51016],
        [ 8938],
        [11558], ...])
```

#### 5.5.9 使用 PyTorch 重塑

在 PyTorch 中，我们可以像在 NumPy 中一样使用 `reshape()` 方法，以及

```
torch.unsqueeze(tensor, dim)
```

它将在指定的 `dim` 索引处添加一个维度。例如，当 `dim` 值为 0 时，元素 $x_i$ 变为 $x_{0,i}$：

```
torch.unsqueeze(torch.tensor([1, 2, 3]), 0)
# tensor([[1, 2, 3]])
```

当 `dim` 值为 1 时，$x_i$ 变为 $x_{i,0}$：

```
torch.unsqueeze(torch.tensor([1, 2, 3]), 1)
# tensor([[1],
        [2],
        [3]])
```

除了 `unsqueeze()` 和 `reshape()`，PyTorch 还有第三个函数来改变张量的大小：`view()`。`view()` 与 `reshape()` 具有相同的参数，并且几乎是同义词。在少数情况下，由于 PyTorch 的实现方式，它的行为有所不同。

在物理内存层面，PyTorch 将张量元素存储在块中，并根据张量大小读取这些元素。`view()` 返回一个具有新大小的张量，告诉 PyTorch 必须如何读取元素。数据将保持不变。它只改变了从内存中读取的方式。要应用 `view()`，块必须是连续的，否则它将失败。`reshape()` 总是返回一个张量。如果块是连续的，它与输入张量共享数据；如果不连续，则克隆它。通常使用 `reshape()` 更安全。

#### 5.5.10 广播

到目前为止，我们已经看到我们可以加减两个大小相等的矩阵，并将矩阵乘以或除以一个标量。NumPy 定义了额外的规则来处理不同大小矩阵的加法和逐元素乘法。这些规则会自动复制某些元素，使矩阵大小相等，然后应用操作。这被称为**广播**。

在本节中，我们将把广播应用于我们的数据集。虽然我们只使用少数规则，但其余规则遵循相同的原则，并且非常直观。然而，有些情况可能比较棘手，如果需要，我们建议读者参考完整文档。

在第 5.3 节中，我们使用了标量乘法（或除法）来计算文本中的字母分布。我们将为数据集复制此操作。这将涉及两个矩阵：存储在 `hv_cnts` 矩阵中的文本中字母的计数，以及包含每个文本字母总和的列向量。

使用广播，列向量与矩阵相乘的结果是：

![](img/39cfff310d50245d61f3d39d37c665c1_149_0.png)

其中 NumPy 通过复制向量的元素来扩展向量，使其与矩阵大小匹配。然后应用逐元素乘法。算术运算符可以是加法、减法或除法。

我们在上一节中计算了计数总和，NumPy 返回了一个行向量。要将除法应用于行，我们需要将这些总和转换为列向量：

```
np.array([np.sum(hv_cnts, axis=1)]).T  # array([[629980],
       [472937],
       [ 36313],
       [ 96739],
       [469995]])
```

然后我们可以计算相对频率：

```
hv_dist = hv_cnts / np.array([np.sum(hv_cnts, axis=1)]).T
# array([[0.081, 0.014, 0.018, ...],
#        [0.08 , 0.014, 0.018, ...],
#        [0.075, 0.016, 0.02 , ...], ...]])
```

与向量类似，当我们对相同大小的张量应用逐元素乘积时，我们称之为**哈达玛积**：

$$\begin{bmatrix} x_{1,1} & x_{1,2} & x_{1,3} & x_{1,4} & \dots \\ x_{2,1} & x_{2,2} & x_{2,3} & x_{2,4} & \dots \\ x_{3,1} & x_{3,2} & x_{3,3} & x_{3,4} & \dots \\ x_{4,1} & x_{4,2} & x_{4,3} & x_{4,4} & \dots \\ x_{5,1} & x_{5,2} & x_{5,3} & x_{5,4} & \dots \end{bmatrix} \odot \begin{bmatrix} y_{1,1} & y_{1,2} & y_{1,3} & y_{1,4} & \dots \\ y_{2,1} & y_{2,2} & y_{2,3} & y_{2,4} & \dots \\ y_{3,1} & y_{3,2} & y_{3,3} & y_{3,4} & \dots \\ y_{4,1} & y_{4,2} & y_{4,3} & y_{4,4} & \dots \\ y_{5,1} & y_{5,2} & y_{5,3} & y_{5,4} & \dots \end{bmatrix} = \begin{bmatrix} x_{1,1}y_{1,1} & x_{1,2}y_{1,2} & x_{1,3}y_{1,3} & x_{1,4}y_{1,4} & \dots \\ x_{2,1}y_{2,1} & x_{2,2}y_{2,2} & x_{2,3}y_{2,3} & x_{2,4}y_{2,4} & \dots \\ x_{3,1}y_{3,1} & x_{3,2}y_{3,2} & x_{3,3}y_{3,3} & x_{3,4}y_{3,4} & \dots \\ x_{4,1}y_{4,1} & x_{4,2}y_{4,2} & x_{4,3}y_{4,3} & x_{4,4}y_{4,4} & \dots \\ x_{5,1}y_{5,1} & x_{5,2}y_{5,2} & x_{5,3}y_{5,3} & x_{5,4}y_{5,4} & \dots \end{bmatrix},$$

例如：

```
hv_dist * hv_dist
# array([[6.558e-03, 2.013e-04, 3.366e-04, ...],
#        [6.330e-03, 1.945e-04, 3.291e-04, ...],
#        [5.594e-03, 2.525e-04, 3.953e-04, ...], ...]])
```

### 5.6 矩阵乘积

#### 5.6.1 矩阵-向量乘法

矩阵 $X$ 与向量 $\mathbf{y}$ 的乘法是机器学习中的常见操作。这个乘积 $X\mathbf{y}$ 是矩阵各行与向量的点积序列，结果是一个向量：

$$X\mathbf{y} = \begin{bmatrix} X_{1,\cdot} \cdot \mathbf{y} \\ X_{2,\cdot} \cdot \mathbf{y} \\ \dots \\ X_{n,\cdot} \cdot \mathbf{y} \end{bmatrix},$$

其中 $X_{i,\cdot}$ 表示矩阵 $X$ 的第 $i^{\text{th}}$ 行。

最简单的情况是，如果 $X$ 只有一行，我们就是将一个行向量与一个向量相乘。结果将是一个一维向量：

$$X\mathbf{y} = [x_{1,1}, x_{1,2}, \dots, x_{1,n}] \begin{bmatrix} y_1 \\ y_2 \\ \dots \\ y_n \end{bmatrix} = [\sum_{i=1}^n x_{1,i} y_i].$$

在 NumPy 中，矩阵-向量乘法，以及更一般的矩阵乘法，使用中缀运算符 @。对于*《伊利亚特》*和*《奥德赛》*，结果如下：

```
hv_dist[0, :].reshape(1, -1) @ hv_dist[1, :]
# array([0.066])
```

其中我们将第一个向量重塑为行向量。
再次注意，坐标值等于向量的点积：

```
np.dot(hv_dist[0, :], hv_dist[1, :])
```

或

```
hv_dist[0, :] @ hv_dist[1, :]
```

#### 5.6.2 矩阵乘法

两个大小为 $(n, p)$ 和 $(p, q)$ 的矩阵 $X$ 和 $Y$ 的乘法是矩阵-向量乘法对 $Y$ 所有列的推广。它是一个大小为 $(n, q)$ 的矩阵，定义为：

$$XY = \begin{bmatrix} X_1 \cdot Y_{.1} & X_1 \cdot Y_{.2} & \dots & X_1 \cdot Y_{.q} \\ X_2 \cdot Y_{.1} & X_2 \cdot Y_{.2} & \dots & X_2 \cdot Y_{.q} \\ \dots & \dots & \dots & \dots \\ X_n \cdot Y_{.1} & X_n \cdot Y_{.2} & \dots & X_n \cdot Y_{.q} \end{bmatrix},$$

其中 $Y_{.i}$ 表示矩阵 $Y$ 的第 $i^{\text{th}}$ 列。
我们在 NumPy 和 PyTorch 中使用中缀运算符 @ 计算矩阵乘积：
`X @ Y`。

#### 5.6.3 计算余弦值

我们现在将计算 `hv_dist` 矩阵中所有代表作品的向量对（即矩阵的行）的余弦值。为此，我们将首先计算所有向量对的点积 $\mathbf{x} \cdot \mathbf{y}$，然后计算范数 $\|\mathbf{x}\|$ 和 $\|\mathbf{y}\|$，范数的乘积 $\|\mathbf{x}\| \cdot \|\mathbf{y}\|$，最后计算余弦值 $\frac{\mathbf{x} \cdot \mathbf{y}}{\|\mathbf{x}\| \cdot \|\mathbf{y}\|}$。

1.  矩阵 X 所有行的点积 x · y 就是 XXᵀ：

```
hv_dot = hv_dist @ hv_dist.T
# array([[0.066, 0.066, 0.065, 0.066, 0.065],
#        [0.066, 0.066, 0.065, 0.066, 0.065],
#        [0.065, 0.065, 0.064, 0.065, 0.064],
#        [0.066, 0.066, 0.065, 0.066, 0.065],
#        [0.065, 0.065, 0.064, 0.065, 0.065]])
```

2.  对于向量范数 ||x|| 和 ||y||，我们可以使用 `np.linalg.norm()`。这里我们将使用基本运算分解计算过程。我们将应用哈达玛积 X ⊙ X 得到坐标的平方，然后沿行求和，最后开平方根：

```
hv_norm = np.sqrt(np.sum(hv_dist * hv_dist, axis=1))
# array([0.257, 0.257, 0.253, 0.257, 0.255])
```

3.  我们将范数的乘积 ||x|| · ||y|| 计算为列向量与行向量的矩阵乘积，如下所示：

![](img/39cfff310d50245d61f3d39d37c665c1_152_0.png)

在 NumPy 中，这对应于：

```
hv_norm_pairs = hv_norm.reshape(-1, 1) @ hv_norm.reshape(1, -1)
# array([[0.066, 0.066, 0.065, 0.066, 0.065],
#        [0.066, 0.066, 0.065, 0.066, 0.065],
#        [0.065, 0.065, 0.064, 0.065, 0.064],
#        [0.066, 0.066, 0.065, 0.066, 0.065],
#        [0.065, 0.065, 0.064, 0.065, 0.065]])
```

4.  我们现在几乎完成了余弦值的计算。我们只需要将矩阵元素除以范数乘积，即 x · y / (||x|| · ||y||)：

```
hv_cos = hv_dot / hv_norm_pairs
# array([[1.   , 0.999, 0.997, 0.996, 0.995],
#        [0.999, 1.   , 0.997, 0.995, 0.994],
#        [0.997, 0.997, 1.   , 0.996, 0.995],
#        [0.996, 0.995, 0.996, 1.   , 0.998],
#        [0.995, 0.994, 0.995, 0.998, 1.   ]])
```

对于所有向量对，我们得到的余弦值都接近 1，因此角度接近 0。这表明字母分布非常相似。对于荷马的作品尤其如此。

### 5.7 矩阵的基础数学背景

在本节中，我们将结合 NumPy 示例快速回顾矩阵的数学背景。

#### 5.7.1 线性映射与仿射映射

矩阵-向量乘法对应于一个线性映射。如果我们在该乘法上加上一个向量，那么我们就得到了一个仿射映射。两者都是两个向量空间之间的函数。以下是最简单的映射形式：

- 线性映射（函数）

$$
\mathbb{R} \rightarrow \mathbb{R} \\
x \rightarrow f(x) = ax
$$

- 仿射映射（函数）

$$
\mathbb{R} \rightarrow \mathbb{R} \\
x \rightarrow f(x) = ax + b
$$

线性映射由以下性质定义：

$$
f(x + y) = f(x) + f(y) \\
f(\lambda x) = \lambda f(x)
$$

#### 5.7.2 线性函数与向量

我们可以将线性函数扩展到向量，例如这里使用 $\mathbb{R}^2$ 向量坐标的线性组合：

$$
\mathbb{R}^2 \rightarrow \mathbb{R}^2 \\
\mathbf{x} \rightarrow f(\mathbf{x}) = \mathbf{y} \\
\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} \rightarrow \begin{bmatrix} a_{11}x_1 + a_{12}x_2 \\ a_{21}x_1 + a_{22}x_2 \end{bmatrix} = \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} \\
\mathbf{x} \rightarrow A\mathbf{x} = \mathbf{y}
$$

用矩阵表示，我们有：

$$\mathbf{Ax} = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} a_{11}x_1 + a_{12}x_2 \\ a_{21}x_1 + a_{22}x_2 \end{bmatrix} = \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} = \mathbf{y}$$

这是 $\mathbf{x}$ 与矩阵每一行的点积。等价的仿射映射是：

$$\mathbf{x} \rightarrow A\mathbf{x} + \mathbf{b}$$
$$\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} \rightarrow \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} + \begin{bmatrix} b_1 \\ b_2 \end{bmatrix}$$

#### 5.7.3 矩阵示例

让我们为线性系统赋予具体数值：

$$a_{11}x_1 + a_{12}x_2 = y_1$$
$$a_{21}x_1 + a_{22}x_2 = y_2$$

例如：

$$1 \times x_1 + 2 \times x_2 = y_1$$
$$3 \times x_1 + 4 \times x_2 = y_2$$

我们用矩阵表示为：

$$\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \begin{bmatrix} 5 \\ 6 \end{bmatrix} = \begin{bmatrix} 17 \\ 39 \end{bmatrix}$$

在 NumPy 中，这对应于：

```
A = np.array([[1, 2],
             [3, 4]])
A @ np.array([5, 6])
# array([17, 39])
```

#### 5.7.4 转置

我们已经看到，矩阵 $A = [a_{i,j}]$ 的转置定义为 $A^\top = [a_{j,i}]$。这是关于对角线翻转后的矩阵。

我们有这个重要的性质：

$(AB)^T = B^T A^T$。

在 NumPy 中用一个例子来说明：

```
A = np.array([[1, 2],
              [3, 4]])

B = np.array([[5, 6],
              [7, 8]])

A.T
# array([[1, 3],
#        [2, 4]])

(A @ B).T
# array([[19, 43],
#        [22, 50]])

B.T @ A.T
# array([[19, 43],
#        [22, 50]])
```

#### 5.7.5 矩阵与旋转

为了结束本节，让我们来看看向量旋转。从代数课程中，我们知道可以使用矩阵来计算角度为 $\theta$ 的旋转。对于二维向量，旋转矩阵是：

$R_{\theta} = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$。

我们创建一个角度为 $\pi/4$ 的 NumPy 旋转矩阵：

```
theta_45 = np.pi / 4
rot_mat_45 = np.array([[np.cos(theta_45), -np.sin(theta_45)],
                       [np.sin(theta_45), np.cos(theta_45)]])
# array([[ 0.707, -0.707],
#        [ 0.707,  0.707]])
```

然后我们使用以下语句将向量 (1, 1) 旋转此角度：

```
rot_mat_45 @ np.array([1, 1])
# array([1.110e-16, 1.414e+00])
```

NumPy 产生了一个舍入误差，因为精确值是：

$\begin{bmatrix} \frac{\sqrt{2}}{2} & -\frac{\sqrt{2}}{2} \\ \frac{\sqrt{2}}{2} & \frac{\sqrt{2}}{2} \end{bmatrix} \begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 0 \\ \sqrt{2} \end{bmatrix}$

#### 5.7.6 函数复合

两个函数 $f$ 和 $g$ 的复合是将 $g$ 应用于变量 $x$，然后将 $f$ 应用于 $g(x)$。它表示为：

$(f \circ g)(x) = f(g(x))$

线性映射的复合等于它们的矩阵乘积：

$M_{(f \circ g)} = M_f M_g$。

正如我们所见，我们通过计算 $M_f$ 与 $M_g$ 的每一列的乘积来计算 $M_{(f \circ g)}$。

在 NumPy 和 PyTorch 中，矩阵乘积的运算符是 @。

```
M_fg = M_f @ M_g
```

#### 5.7.7 应用于旋转

一系列旋转，例如先旋转 $\pi/6$ 再旋转 $\pi/4$，就是一个函数复合。它的矩阵就是各个旋转矩阵的乘积：

$R_{\theta_1} R_{\theta_2} = R_{\theta_1 + \theta_2}$，

这里 $R_{\pi/4} R_{\pi/6} = R_{5\pi/12}$。在 NumPy 中，这个乘积只需一行代码：

```
theta_30 = np.pi / 6
rot_mat_30 = np.array([[np.cos(theta_30), -np.sin(theta_30)],
                      [np.sin(theta_30), np.cos(theta_30)]])

rot_mat_45 @ rot_mat_30
# array([[ 0.259, -0.966],
#        [ 0.966,  0.259]])
```

#### 5.7.8 逆函数

函数 $f$ 的逆函数 $g$ 定义为：

$\forall x, (f \circ g)(x) = (g \circ f)(x) = x$。

它表示为：

$$g = f^{-1}.$$

矩阵的表示法是：

$$MM^{-1} = M^{-1}M = I,$$

其中 $I$ 是对角线为 1 的单位矩阵。

#### 5.7.9 在 NumPy 和 PyTorch 中求逆矩阵

在 NumPy 中，我们有函数

```
np.linalg.inv(rot_mat_30)
```

```
# array([[ 0.8660254,  0.5       ],
       [-0.5       ,  0.8660254]])
```

来求逆矩阵。我们验证其乘积（几乎）得到一个单位矩阵：

```
np.linalg.inv(rot_mat_30) @ rot_mat_30
```

```
# array([[1.00000000e+00, 0.00000000e+00],
       [5.55111512e-17, 1.00000000e+00]])
```

在 PyTorch 中，函数是：

```
torch.linalg.inv(torch.from_numpy(rot_mat_30))
```

### 5.8 应用于神经网络

神经网络在自然语言处理以及更广泛的机器学习领域已经变得非常流行。虽然它们的灵感似乎来自大脑神经元，但具体的计算机实现使用的是矩阵。在本节中，我们将概述神经网络与本章内容之间的联系。在第 8 章《神经网络》中，我们将更深入地探讨神经网络。

图 5.1 展示了一个简单的神经网络，它由一个包含三个数值或节点的输入层、一个包含四个节点的隐藏层、第二个包含两个节点的隐藏层和一个输出节点组成。信息通过加权连接从一层传递到另一层。在给定的层中，每个节点接收来自前一层输入节点的加权和。这恰好是一个矩阵-向量乘法，其中我们将权重存储为矩阵元素。

记 $\mathbf{x} = (x_1, x_2, x_3)$ 为输入向量，$\mathbf{a}^{(1)} = (a_1^{(1)}, a_2^{(1)}, a_3^{(1)}, a_4^{(1)})$ 为第一隐藏层的向量，我们将第一步的计算建模为一个仿射变换：

$$\mathbf{a}^{(1)} = W^{(1)}\mathbf{x} + \mathbf{b}^{(1)}.$$

在神经网络中，第一层的矩阵元素 $W^{(1)}$ 称为权重，而截距，这里即 $\mathbf{b}^{(1)}$，称为偏置。注意在图 5.1 中，我们没有包含偏置。在本节的其余部分，为了简化说明，我们将暂时忽略它们。

#### 5.8.1 矩阵与数据集

从左到右的层序列：

$$\mathbf{x} \rightarrow W^{(1)} \rightarrow W^{(2)} \rightarrow W^{(3)}$$

对应于从右到左的矩阵乘法：

$$W^{(3)}W^{(2)}W^{(1)}\mathbf{x}.$$

如果顺序相同，从 $\mathbf{x}$ 开始，然后依次链接 $W^{(1)}$、$W^{(2)}$ 和 $W^{(3)}$，可能更直观，这就是为什么神经网络会转置矩阵。

将 x 输入表示为列向量（单列矩阵），第一网络层由矩阵 $W^{(1)}$ 表示，我们有：

$(W^{(1)}\mathbf{x})^\top = \mathbf{x}^\top W^{(1)\top}$。

$\mathbf{x}^\top$ 现在是一个行向量（单行矩阵）。这对应于我们在第 4.3 节中看到的表格数据集的格式，其中观测值（样本）按行排列。我们将整个数据集记为 $X$，并以相同的运算顺序计算矩阵乘积：$XW^\top$。对于图 5.1 中的网络，我们有三个矩阵，得到：

$XW^{(1)\top}W^{(2)\top}W^{(3)\top} = \hat{\mathbf{y}}$。

其中 $\hat{\mathbf{y}}$ 表示输出向量。

注意，矩阵乘以向量 $W\mathbf{x}$ 是一个有效的运算，并且等于 $\mathbf{x}W^\top$。

#### 5.8.2 矩阵与 PyTorch：单层

我们现在可以验证 PyTorch 遵循这种结构。我们使用 Linear 类创建一个层函数，参数是矩阵的大小。为了简单起见，我们将偏置设为零。

```
layer1 = torch.nn.Linear(3, 4, bias=False)
```

权重是随机初始化的，我们通过 weight 属性访问它们：

```
layer1.weight
# tensor([[ 0.2472, -0.4360,  0.0955],
        [-0.4775, -0.2369,  0.0147],
        [ 0.2489,  0.3770,  0.2392],
        [-0.1870, -0.0463, -0.2020]])
```

注意，这些数值每次运行都会不同。

我们创建一个输入向量：

```
x = torch.tensor([1.0, 2.0, 3.0])
```

并通过将 x 传递给 layer1() 函数，或使用矩阵乘法 $W^{(1)}\mathbf{x}$ 或 $\mathbf{x}W^{(1)\top}$ 来检查输出。由于 x 是一个向量，我们不转置它：

```
layer1(x)
# tensor([-0.3382, -0.9072,  1.7203, -0.8855])

layer1.weight @ x
# tensor([-0.3382, -0.9072,  1.7203, -0.8855])

x @ layer1.weight.T
# tensor([-0.3382, -0.9072,  1.7203, -0.8855])
```

#### 5.8.3 多层

在图 5.1 中，我们有三层：

```
layer1 = torch.nn.Linear(3, 4, bias=False)
layer2 = torch.nn.Linear(4, 2, bias=False)
layer3 = torch.nn.Linear(2, 1, bias=False)
```

我们验证函数复合的输出与矩阵乘法的输出相同：

```
layer3(layer2(layer1(x)))
# tensor([0.3210])

x @ layer1.weight.T @ layer2.weight.T @ layer3.weight.T
# tensor([0.3210])
```

### 5.9 自动微分

PyTorch 和 NumPy 的一个区别是，PyTorch 张量（即这里的标量、向量或矩阵）存储了转换它们的函数记录，以便自动计算梯度。没有它，我们就无法找到解决问题的最优网络参数。我们将在第 7 章《*线性与逻辑回归*》中详细阐述这一点，但在此之前，让我们看看如何从 PyTorch 张量中提取梯度。

作为一个例子，让我们考虑一条三维曲线：

$$z = x^2 + xy + y^2$$

在 Python 中的实现很直接：

```
def f(x, y):
    return x**2 + x * y + y**2
```

它的梯度由偏导数给出：

$$\frac{\partial z}{\partial x} = 2x + y,$$
$$\frac{\partial z}{\partial y} = x + 2y$$

在 (3, 4) 处手动计算梯度得到：

$$\nabla f(3, 4) = (2 \times 3 + 4, 3 + 2 \times 4),$$
$$= (10, 11).$$

让我们创建两个张量来保存输入。我们指定我们希望记录应用于这些张量的函数，使用 `requires_grad`。这将使 PyTorch 能够计算梯度：

```python
x = torch.tensor(3.0, requires_grad=True)
y = torch.tensor(4.0, requires_grad=True)
```

我们计算该点处的函数值：

```python
z = f(x, y)
# tensor(37., grad_fn=<AddBackward0>)
```

PyTorch 会构建一个包含所有参与张量计算的函数的图。在神经网络术语中，这被称为前向传播。我们使用 `grad_fn` 提取创建该变量的最后一个函数，例如对于 `z`：

```python
z.grad_fn
# <AddBackward0 at 0x1a2a66fb0>
```

从这个函数开始，我们可以使用 `next_functions` 从末端遍历计算图到输入，例如对于最后一个节点：

```python
z.grad_fn.next_functions
# ((<AddBackward0 at 0x1a2a65780>, 0),
#  (<PowBackward0 at 0x1a2a66cb0>, 0))
```

然后递归进行。

PyTorch 使用其 autograd 引擎，通过导数链式法则来计算梯度。利用记录的操作，它从末端节点开始，使用 `backward()` 函数反向计算梯度：

```python
z.backward()
```

这样我们就可以得到相对于输入变量的梯度值：

```python
x.grad, y.grad
# (tensor(10.), tensor(11.))
```

我们可以使用 `torch_viz` 模块及其 `make_dot()` 函数来可视化张量的计算图：

```python
from torchviz import make_dot

make_dot(z, params={'x': x, 'y': y, 'z': z}, show_attrs=True)
```

图 5.2 展示了 `z = f(x, y)` 函数的计算图。

### 5.10 延伸阅读

线性代数是一个非常庞大的领域，有无数种语言的参考文献。任何入门书籍，只要包含关于矩阵的良好章节，可能都足以让你深入这个主题。

关于编程部分，有一些很好的 NumPy 入门书籍，例如其创建者所著的 *《NumPy 指南》*（Oliphant 2015）。关于 PyTorch 的书籍则不如 NumPy 的多。*《使用 PyTorch 进行深度学习》*（Stevens 等，2020）由将 Torch 初始实现从 Lua 移植到 Python 的开发者们撰写，全面描述了其特性。

![](img/39cfff310d50245d61f3d39d37c665c1_162_0.png)

**图 5.2** PyTorch 计算图：从上往下第一行的灰色块对应 $xy$ (MulBackward) 和 $x^2$ (PowBackward)，第二行对应 $y^2$ (PowBackward) 和 $xy + x^2$ (AddBackward)，第三行对应 $y^2 + (xy + x^2)$ (AddBackward)

NumPy，尤其是 PyTorch，都在不断演进。书籍可能很快过时，找到关键实现细节的最佳地方是在线文档：[numpy.org](https://numpy.org) 和 [pytorch.org](https://pytorch.org)。两者都非常出色且及时更新。此外，PyTorch 的教程也非常优秀。

我们在第 5.2.7 节介绍的图形处理单元（GPU）可以显著加速数学计算。它们使得开发大规模机器学习模型成为可能。不幸的是，它们也非常昂贵。在本书中，我们假设读者只能使用一台中端笔记本电脑，因此我们开发的所有程序都可以在仅使用 CPU 的机器上运行。希望了解更多关于 GPU API 的读者可以参考 PyTorch 文档，特别是 `torch.cuda` 包的文档。¹

¹ https://pytorch.org/docs/stable/notes/cuda.html.

## 第 6 章
信息论与机器学习主题

机器学习技术现在在自然语言处理的大多数领域都起着关键作用。在实际应用中，我们经常需要确定一个对象或观察结果的类别，例如文本所使用的语言或一个词的词性。我们将看到如何从语料库中推导出数学模型，以便自动检测一段文字是法语还是英语，或者判断一个词是名词还是动词。

在本章中，我们将回顾机器学习的基本概念和算法。我们将从熵开始，它是信息论和机器学习中无处不在的函数。熵将使我们能够从带注释的数据集中自动构建决策树，或者评估分类器。决策树是决定新数据或新观察结果类别的简单工具，易于理解，同时相当高效。

在接下来的章节中，我们将看到另一类使用线性模型的机器学习算法：逻辑回归和神经网络。

### 6.1 编码与信息论

信息论是编码设计的基础。克劳德·香农可能通过一篇开创性的文章（1948）开创了这个领域，他在其中定义了一种信息度量：**熵**。在本节中，我们将介绍信息论的基本概念：熵、最优编码、交叉熵和**困惑度**。熵是衡量符号序列平均信息量的一个非常通用的度量，我们将探讨它如何帮助我们设计高效的编码。

#### 6.1.1 熵

信息论将文本建模为符号序列。设 $x_1, x_2, \dots, x_N$ 是表示字符的 $N$ 个离散符号集合。一个符号的**信息量**定义为

$$I(x_i) = -\log_2 P(x_i) = \log_2 \frac{1}{P(x_i)},$$

并以比特为单位。当符号具有相等的概率时，它们被称为等概率的，并且

$$P(x_1) = P(x_2) = \dots = P(x_N) = \frac{1}{N}.$$

那么 $x_i$ 的信息量就是 $I(x_i) = \log_2 N$。
信息量对应于编码该符号集合所需的比特数。假设字母表由 26 个不带重音的等概率字符和空格组成，其信息量为 $\log_2(26 + 1) = 4.75$，这意味着需要 5 个比特来编码它。如果我们加上 16 个带重音的字符、大写字母、11 个标点符号 $[, . ; : ? ! " - ( ) ']$ 和空格，我们需要 $(26 + 16) \times 2 + 12 = 96$ 个符号。它们的信息量是 $\log_2 96 = 6.58$，可以用 7 个比特编码。
信息量假设符号具有相等的概率。这在现实中很少见。因此，这个度量可以使用熵的概念来改进，熵是平均信息量，定义为：

$$H(X) = -\sum_{x \in X} P(x) \log_2 P(x),$$

其中 $X$ 是一个离散变量集上的随机变量，$P(x) = P(X = x), x \in X$，并约定 $0 \log_2 0 = 0$。当符号等概率时，$H(X) = \log_2 N$。这也对应于熵值的上界，对于任何随机变量，我们有不等式 $H(X) \le \log_2 N$。
为了评估印刷法语的熵，我们计算了古斯塔夫·福楼拜小说《萨朗宝》中可打印法语字符的频率。表 6.1 显示了 26 个不带重音的字母、16 个带重音或特殊字母以及空格（空格）的频率。
仅限于表 6.1 中字符的文本的熵定义为：

$$H(X) = -\sum_{x \in X} P(x) \log_2 P(x).$$
$$= -P(A) \log_2 P(A) - P(B) \log_2 P(B) - P(C) \log_2 P(C) - \dots$$
$$\quad -P(Z) \log_2 P(Z) - P(\hat{A}) \log_2 P(\hat{A}) - P(\hat{A}) \log_2 P(\hat{A}) - \dots$$
$$\quad -P(\ddot{U}) \log_2 P(\ddot{U}) - P(\ddot{Y}) \log_2 P(\ddot{Y}) - P(blanks) \log_2 P(blanks).$$

表 6.1 古斯塔夫·福楼拜的法语小说《萨朗宝》中的字母频率。文本已规范化为大写字母。该表未显示标点符号或数字的频率

| 字母 | 频率 | 字母 | 频率 | 字母 | 频率 | 字母 | 频率 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A | 42, 439 | L | 30, 960 | W | 1 | Ê | 6 |
| B | 5757 | M | 13, 090 | X | 2206 | Î | 277 |
| C | 14, 202 | N | 32, 911 | Y | 1232 | Ï | 66 |
| D | 18, 907 | O | 22, 647 | Z | 413 | Ô | 397 |
| E | 71, 186 | P | 13, 161 | À | 1884 | Œ | 96 |
| F | 4993 | Q | 3964 | Á | 605 | Ù | 179 |
| G | 5148 | R | 33, 555 | Æ | 9 | Ú | 213 |
| H | 5293 | S | 46, 753 | Ç | 452 | Ü | 0 |
| I | 33, 627 | T | 35, 084 | É | 7709 | Ÿ | 0 |
| J | 1220 | U | 29, 268 | È | 2002 | 空格 | 103, 496 |
| K | 92 | V | 6916 | Ê | 898 | 总计： | 593, 314 |

如果我们区分大小写字母，并且包括标点符号、数字和所有其他可打印字符——ASCII ≥ 32——那么古斯塔夫·福楼拜的法语小说《萨朗宝》的熵是 $H(X) = 4.370$。

#### 6.1.2 Python 实现

熵的计算在 Python 中很容易。作为输入，我们将使用一个字符串。我们首先规范化文本，使其更易于阅读并手动检查计算。为此，我们将 `\s` 类中的所有空格替换为一个空格。然后我们移除所有 ASCII 码低于 32 的字符。我们称这个函数为 `normalize()`：

```python
def normalize(corpus: str, upper: bool = False) -> str:
    corpus = re.sub(r'\s', ' ', corpus)
    corpus = re.sub(r'[\x00-\x1F]', '', corpus)
    if upper:
        corpus = corpus.upper()
    return corpus
```

一旦文本被规范化，我们使用第 2.16.3 节中的 `Counter` 类计算频率，并将它们除以字符总数以获得相对频率：

```python
def rel_freqs(corpus: str) -> dict[str, float]:
    counts = Counter(corpus)
    total = counts.total()
    return {key: val/total
            for key, val in counts.items()}
```

最后，利用相对频率，我们计算熵：

```python
def entropy(rel_freqs: dict[str, float]) -> float:
    entropy = 0.0
    for char in rel_freqs:
        entropy -= rel_freqs[char] * log2(rel_freqs[char])
    return entropy
```

我们将这三个函数应用于法语小说《*萨朗波*》。我们将文本存储在 `corpus` 字符串中，并得到：

```python
>>> corpus = normalize(corpus)
>>> freqs = rel_freqs(corpus)
>>> entropy(freqs)
0.370
```

#### 6.1.3 霍夫曼编码

法语字符集的信息内容小于等概率符号所需的 7 位。虽然这并未提供编码算法的线索，但它表明理论上可以实现更高效的编码。这正是我们现在要探讨的霍夫曼编码，它是一种通用且简单的构建此类编码的方法。

霍夫曼编码使用可变长度的码元。让我们简化问题，仅使用八个符号 *A*、*B*、*C*、*D*、*E*、*F*、*G* 和 *H*，其计数频率如表 6.2 所示。

等概率符号的信息内容为 log₂ 8 = 3 位。表 6.3 展示了一种使用固定长度码元的可能编码。

霍夫曼编码的思想是用短码值编码高频符号，用较长的码元编码低频符号。这也是莫尔斯电码的思想，它为字母 *E* 分配一个信号：.，为字母 *X* 分配四个信号：-..-。

第一步是使用频率计数构建一棵霍夫曼树。符号及其频率是树的叶子节点。我们从叶子节点递归地向根节点生长树。我们将频率最低的两个符号合并到一个新节点，并用它们频率之和标注该节点。在图 6.1 中，这个新节点对应字母 *F* 和 *G*，组合频率为 4993 + 5148 = 10,141（图 6.2）。第二次迭代合并 B 和 H（图 6.3）；第三次迭代合并 (F, G) 和 (B, H)（图 6.4），依此类推（图 6.5、6.6、6.7 和 6.8）。

表 6.2 符号的频率计数

| | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| 频率 | 42,439 | 5757 | 14,202 | 18,907 | 71,186 | 4993 | 5148 | 5293 |
| 概率 | 0.25 | 0.03 | 0.08 | 0.11 | 0.42 | 0.03 | 0.03 | 0.03 |

表 6.3 符号在 3 位上的一种可能编码

| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |

算法的第二步通过为左分支分配 0、为右分支分配 1 来生成霍夫曼码（表 6.4）。

表 6.4 霍夫曼码

| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| 10 | 11100 | 1100 | 1101 | 0 | 11111 | 11110 | 11101 |

平均位数是符号的加权长度。如果我们根据表 6.2 中的数据计算，它对应于：

0.25 × 2 位 + 0.03 × 5 位 + 0.08 × 4 位 + 0.11 × 4 位 + 0.42 × 1 位 + 0.03 × 5 位 + 0.03 × 5 位 + 0.03 × 5 位 = 2.35

我们可以根据表 6.2 中的计数计算熵。它由以下表达式定义：

-(42439/167925 log₂ 42439/167925 + 5757/167925 log₂ 5757/167925 + 14202/167925 log₂ 14202/167925 + 18907/167925 log₂ 18907/167925 + 71186/167925 log₂ 71186/167925 + 4993/167925 log₂ 4993/167925 + 5148/167925 log₂ 5148/167925 + 5293/167925 log₂ 5293/167925) = 2.31

我们可以看到，尽管霍夫曼码将平均位数从 3 减少到 2.35，但它并未达到熵定义的极限，在我们的例子中，该极限是 2.31。

#### 6.1.4 交叉熵

现在让我们比较《*萨朗波*》两个部分之间的字母频率，然后比较《*萨朗波*》与另一篇法语文本或英语文本之间的字母频率。符号概率肯定会不同。直观地说，同一部小说两个部分的分布可能很接近，而《*萨朗波*》与另一篇二十一世纪的法语文本的分布会相距更远，与英语文本的分布则会更远。这就是交叉熵的思想，它比较两个概率分布。

在交叉熵公式中，一个分布被称为模型。它对应于概率训练所基于的数据。我们将其命名为 $M$，其分布为 $M(x_1), M(x_2), \dots, M(x_N)$。另一个分布 $P$ 对应于测试数据：$P(x_1), P(x_2), \dots, P(x_N)$。$M$ 在 $P$ 上的交叉熵定义为：

$$H(P, M) = -\sum_{x \in X} P(x) \log_2 M(x).$$

交叉熵量化了分布面对模型时的平均意外程度。对于任何其他分布 $M$，我们有不等式 $H(P) \leq H(P, M)$，当且仅当对所有 $i$ 都有 $M(x_i) = P(x_i)$ 时等号成立。这个差值，也称为 Kullback 和 Leibler (1951) 散度，

$$D_{KL}(P||M) = H(P, M) - H(P)$$

是模型相关性的度量：交叉熵越接近，模型越好。

为了观察福楼拜小说的概率分布在其他文本上的表现如何，我们在《*萨朗波*》的前十四章上训练了一个模型，并将其应用于《*萨朗波*》的最后一章（第 15 章）、维克多·雨果的《*巴黎圣母院*》（均为法语）以及乔治·奥威尔的《*一九八四*》（英语）。

在交叉熵的定义中，求和是在 $M$ 和 $P$ 中的符号集合 $X$ 上进行的。然而，我们的一些测试文本包含《*萨朗波*》训练集中没有的字符。例如，《*巴黎圣母院*》包含希腊字母，而《*萨朗波*》只有拉丁字符。对于这些希腊字母，$M(x) = 0$，并且由于 $-\log_2 0$ 是无穷大，这将导致交叉熵无穷大。在实际情况下，我们应该避免这种情况，并找到处理未知符号的方法。我们将在第 10 章《*词序列*》中讨论如何平滑分布的技术。在这个实验中，我们将 $X$ 限制为训练集中出现的符号。

表 6.5 熵是在测试集上测量的，交叉熵是以古斯塔夫·福楼拜《*萨朗波*》的第 1–14 章作为模型测量的

| | 训练/测试 | 熵 $H(P)$ | 交叉熵 $H(P|M)$ | 差值 $H(P, M) - H(P)$ |
|---|---|---|---|---|
| *萨朗波*，第 1–14 章 | 训练集 ($M$) | 4.37168 | 4.37168 | 0.00000 |
| *萨朗波*，第 15 章 | 测试集 ($P$) | 4.31338 | 4.32544 | 0.01206 |
| *巴黎圣母院* | 测试集 ($P$) | 4.42285 | 4.44187 | 0.01889 |
| *一九八四* | 测试集 ($P$) | 4.34982 | 4.79617 | 0.44635 |

表 6.6 文本的困惑度和交叉困惑度，以古斯塔夫·福楼拜《*萨朗波*》的第 1–14 章作为模型测量

| | 训练/测试 | 困惑度 | 交叉困惑度 |
|---|---|---|---|
| *萨朗波*，第 1–14 章 | 训练集 | 20.70 | 20.70 |
| *萨朗波*，第 15 章 | 测试集 | 19.88 | 20.05 |
| *巴黎圣母院* | 测试集 | 21.45 | 21.73 |
| *一九八四* | 测试集 | 20.39 | 27.78 |

使用这种简化，表 6.5 中的数据符合我们的直觉。它们表明，《*萨朗波*》的前几章是《*萨朗波*》最后一章的更好模型，优于《*巴黎圣母院*》，甚至优于《*一九八四*》。

#### 6.1.5 困惑度和交叉困惑度

困惑度是信息的一种替代度量，主要由语音处理社区使用。困惑度简单地定义为 $2^{H(X)}$。交叉困惑度类似地定义为 $2^{H(P,M)}$。

尽管困惑度没有给熵带来任何新东西，但它以不同的方式呈现信息。困惑度反映了随机变量的平均选择数。它相当于一个假想的等概率符号集的大小，这可能更容易理解。

表 6.6 显示了相同文本的困惑度和交叉困惑度，以古斯塔夫·福楼拜《*萨朗波*》的第 1–14 章作为模型测量。

### 6.2 熵与决策树

决策树是将对象分类到一组类别的有用工具。在本节中，我们描述它们是什么，并了解熵如何帮助我们从一组数据中自动学习——或归纳——决策树。该算法

### 6.2 熵与决策树

表 6.7 一个包含两类对象的数据集：$P$ 和 $N$。此处对象为天气观测数据。引自 Quinlan (1986)

| 对象 | 天气 | 温度 | 湿度 | 有风 | 类别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 晴朗 | 炎热 | 高 | 否 | $N$ |
| 2 | 晴朗 | 炎热 | 高 | 是 | $N$ |
| 3 | 多云 | 炎热 | 高 | 否 | $P$ |
| 4 | 下雨 | 温和 | 高 | 否 | $P$ |
| 5 | 下雨 | 凉爽 | 正常 | 否 | $P$ |
| 6 | 下雨 | 凉爽 | 正常 | 是 | $N$ |
| 7 | 多云 | 凉爽 | 正常 | 是 | $P$ |
| 8 | 晴朗 | 温和 | 高 | 否 | $N$ |
| 9 | 晴朗 | 凉爽 | 正常 | 否 | $P$ |
| 10 | 下雨 | 温和 | 正常 | 否 | $P$ |
| 11 | 晴朗 | 温和 | 正常 | 是 | $P$ |
| 12 | 多云 | 温和 | 高 | 是 | $P$ |
| 13 | 多云 | 炎热 | 正常 | 否 | $P$ |
| 14 | 下雨 | 温和 | 高 | 是 | $N$ |

类似于逆哈夫曼编码，是最简单的机器学习技术之一。

#### 6.2.1 一个玩具数据集

机器学习处理的是对象或观测值的集合，称为**数据集**，其中每个对象由一组属性 $SA$ 定义。每个属性都有一组可能的值，称为属性域。表 6.7（引自 Quinlan 1986）展示了一个包含 14 个天气观测值的小型数据集，每个观测值由四个属性描述：

$SA = \{天气, 温度, 湿度, 有风\}$。

这些属性的域分别为：

- $dom(天气) = \{晴朗, 多云, 下雨\}$，
- $dom(温度) = \{炎热, 温和, 凉爽\}$，
- $dom(湿度) = \{正常, 高\}$，
- $dom(有风) = \{是, 否\}$。

每个观测值属于一个类别，在此数据集中为 $P$ 或 $N$，分别对应适合打网球的日子（$P$）和不适合的日子（$N$）。

机器学习算法主要可分为两类：监督分类和无监督分类。在监督机器学习中，每个对象都属于一个预定义的类别，此处为 $P$ 和 $N$。这正是我们在归纳决策树时将使用的技术，我们将从训练集（此处为图 6.7 中的示例）自动创建一棵树。一旦树被归纳出来，它就能够预测训练集之外示例的类别。

机器学习技术使得构建分类数据的模型成为可能，例如带标注的语料库，而无需费力地手动解释这种组织或分类背后的规则。由于海量数据的可用性，它们在语言处理的所有领域都变得极其流行。它们现在在大多数自然语言处理应用和任务中都发挥着关键作用，包括文本分类、词性标注、组检测、命名实体识别或翻译，我们将在本书的后续章节中进行描述。

#### 6.2.2 决策树

决策树是一种用于分类对象的工具，例如表 6.7 中的对象。树的节点表示对象属性上的条件，一个节点的分支数与其对应属性的取值数量相同。一个对象从树的根节点开始，其属性值由树节点从根向下测试，直到到达叶子节点。叶子节点返回一个决策，即对象的类别或属于某个类别的概率。

图 6.9 展示了一棵决策树，它正确地分类了表 6.7 中的所有对象（Quinlan 1986）。

![](img/39cfff310d50245d61f3d39d37c665c1_173_0.png)

图 6.9 一棵对表 6.7 中对象进行分类的决策树。每个节点代表一个属性，并显示了类别 P 和 N 中的对象数量。在过程开始时，集合中有九个 P 类对象和五个 N 类对象。分类是通过测试每个对象在节点中的属性值，直到到达一个叶子节点，其中所有对象都属于同一个类别，P 或 N。引自 Quinlan (1986)

#### 6.2.3 自动归纳决策树

可以设计出许多能够成功分类表 6.7 中对象的树。图 6.9 中的树很有趣，因为它很高效：只需最少的测试次数就能做出决策。

可以使用熵度量，从一组属于互斥类别的示例中归纳出一棵高效的决策树。我们将使用包含 $p$ 个正例和 $n$ 个负例的两个类别来描述归纳算法，尽管它可以推广到任意数量的类别。如前所述，每个示例由一个有限的属性集 $SA$ 定义。

在树的根节点，条件（即属性）必须是最具区分性的，也就是说，其分支应能聚集最多的正例，而其他分支聚集负例。一个理想的根属性会创建一个划分，其子集仅包含正例或负例。这样，只需一次测试就能做出决策。ID3（Quinlan 1986）算法利用了这一思想和熵来选择最佳属性作为根节点。一旦确定了根节点，初始集合就会根据根属性值对应的分支条件被分割成子集。然后，算法递归地确定后续节点的属性。

ID3 将属性的信息增益定义为决策前后熵的差值。它衡量了属性的分离能力：增益越大，属性越好。在根节点，集合的熵是恒定的。如前所述（第 6.1.1 节），对于一个包含 $p$ 个正例和 $n$ 个负例的两类集合 $X = \{P, N\}$，其熵为：

$$H(X) = -\frac{p}{p+n} \log_2 \frac{p}{p+n} - \frac{n}{p+n} \log_2 \frac{n}{p+n}.$$

图 6.10 展示了这个二元熵函数，其中 $x = \frac{p}{p+n}$，$x$ 的范围从 0 到 1。该函数在 $x = 0.5$ 时达到最大值 1，此时 $p = n$，集合中正例和负例数量相等；在 $x = 0$ 和 $x = 1$ 时达到最小值 0，此时 $p = 0$ 或 $n = 0$，集合中的示例全为正例或全为负例。

一个具有 $v$ 个可能值 $\{A_1, A_2, \dots, A_v\}$ 的属性 $A$ 会将集合划分为 $v$ 个子集，其中每个子集 $X_i$ 对应 $A$ 的一个值，并包含 $p_i$ 个正例和 $n_i$ 个负例。子集的熵为 $H(X_i)$，由 $A$ 创建的划分的熵的加权平均值为：

$$E(A) = \sum_{i=1}^{v} \frac{p_i + n_i}{p + n} H(X_i).$$

信息增益定义为 $Gain(A) = H(X) - E(A)$（或 $H_{\text{before}} - H_{\text{after}}$）。如果一个属性创建的子集包含的示例全为正例或全为负例，我们将获得最大可能的增益。在这种情况下，根节点下方节点的熵将为 0。

图 6.10 二元熵函数：$-x \log_2 x - (1-x) \log_2 (1-x)$

![](img/39cfff310d50245d61f3d39d37c665c1_175_0.png)

对于图 6.9 中的树，让我们计算属性“天气”的信息增益。完整数据集的熵为（表 6.7）：

$H(X) = -\frac{9}{14} \log_2 \frac{9}{14} - \frac{5}{14} \log_2 \frac{5}{14} = 0.940$。

“天气”有三个值：晴朗、多云和下雨。这些值创建的相应子集包含的对象为：

- 晴朗：{1, 2, 8, 9, 11}，两个正例和三个负例，
- 多云：{3, 7, 12, 13}，全部为正例，
- 下雨：{4, 5, 6, 10, 14}，三个正例和两个负例，

它们的熵分别为：

晴朗：$H(X_1) = -\frac{2}{5} \log_2 \frac{2}{5} - \frac{3}{5} \log_2 \frac{3}{5} = 0.971$。
多云：$H(X_2) = 0$。
下雨：$H(X_3) = -\frac{3}{5} \log_2 \frac{3}{5} - \frac{2}{5} \log_2 \frac{2}{5} = 0.971$。

因此

$E(\text{天气}) = \frac{5}{14} H(X_1) + \frac{4}{14} H(X_2) + \frac{5}{14} H(X_3) = 0.694$。

那么 Gain(天气) 为 $0.940 - 0.694 = 0.246$，这是四个属性中最高的。Gain(温度)、Gain(湿度) 和 Gain(有风) 的计算方法类似。

构建决策树的算法很简单。信息增益在数据集的所有属性上进行计算，选择增益最高的属性：

$$A = \arg \max_{a \in SA} H(X) - E(a).$$

作为树的根节点。然后，数据集被划分为 $v$ 个子集 $\{N_1, \dots, N_v\}$，其中 $N_i$ 中对象的 $A$ 值为 $A_i$，并在根节点下为每个子集创建一个对应的节点。这个过程对树的每个节点及其包含的子集递归地重复进行，直到节点中的所有对象都为正或为负。对于一个包含 $N$ 个实例、每个实例有 $M$ 个属性的训练集，Quinlan (1986) 证明了 ID3 生成决策树的复杂度为 $O(NM)$。

#### 6.2.4 数值属性

ID3 仅处理分类属性。在 ID3 的后续工作中，Quinlan (1993, p. 25) 提出了一种简单的技术来处理数值或连续属性，并为相应的节点找到二元划分。每个划分由一个阈值定义，其中第一部分是小于该阈值的值，第二部分是大于该阈值的值。对于每个连续属性，算法的概要如下：

1.  首先，对数据集中观察到的值进行排序。值的数量是有限的：$\{v_1, v_2, \dots, v_m\}$；
2.  然后，对于所有连续值对 $v_i$ 和 $v_{i+1}$，计算由此产生的划分 $\{v_1, v_2, \dots, v_i\}$ 和 $\{v_{i+1}, \dots, v_m\}$ 的增益，并确定使增益最大化的值对 $(v_{i_{max}}, v_{i_{max}+1})$。Quinlan (1993) 建议将中点作为阈值：

$$\frac{v_{i_{max}} + v_{i_{max}+1}}{2}.$$

### 6.3 将分类值编码为数值特征

表 6.7 中的数据集使用了分类——或名义、符号——属性。虽然我们可以将 ID3 应用于此数据集，但大多数分类方法，包括其他决策树方法，都需要数值特征作为输入。对于所有这些分类器，我们需要在使用它们之前将分类属性转换为数值向量。

表 6.8 表 6.7 中分类值的数值向量表示

| 对象 | 天气 | | | 温度 | | | 湿度 | | 有风 | | 类别 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | 晴朗 | 多云 | 下雨 | 炎热 | 温和 | 凉爽 | 高 | 正常 | 是 | 否 | |
| 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | N |
| 2 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | N |
| 3 | 0 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | P |
| 4 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 1 | P |
| 5 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | P |
| 6 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | N |
| 7 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | P |
| 8 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 1 | N |
| 9 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | P |
| 10 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | P |
| 11 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | P |
| 12 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | P |
| 13 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | P |
| 14 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | N |

经典的方法是将每个属性域——一个属性允许或观察到的值的集合——表示为一个二进制数字向量 (Suits 1957)。让我们以表 6.7 中的 *天气* 属性为例说明：

- *天气* 有三个可能的值：{晴朗, 多云, 下雨}。其数值表示是一个三维向量 (x1, x2, x3)，其轴分别对应 *晴朗*、*多云* 和 *下雨*。
- 为了反映属性的值，我们将对应的坐标设为 1，其他坐标设为 0。这对应于一个单位向量。使用表 6.7 中的示例，名称-值对 [*天气* = *晴朗*] 将被编码为 (1, 0, 0)，[*天气* = *多云*] 编码为 (0, 1, 0)，[*天气* = *下雨*] 编码为 (0, 0, 1)。

对于给定的属性，向量的维度将由其可能值的数量定义，每个向量坐标将与属性的一个可能值相关联。

到目前为止，每个属性我们都有一个单位向量。为了表示一个完整的对象，我们最终将所有这些向量连接成一个更大的向量来表征该对象。表 6.8 显示了使用二进制值向量对数据集进行的完整转换。

这种类型的编码通常称为 **独热编码**。该技术也被称为 *虚拟变量* 或 *指示函数*。

如果一个属性从一开始就是数值型的，则不需要转换。

### 6.4 编程：使用 Scikit-Learn 诱导决策树

scikit-learn (Pedregosa et al. 2011) 是一个流行且全面的机器学习库，我们将在本书中使用它。它提供了大量的监督和无监督算法。例如，`sklearn.tree` 模块有一个 `DecisionTreeClassifier`，而 `sklearn.linear_model` 包含感知器和逻辑回归，`sklearn.svm` 提供支持向量机算法。

分类器使用两个主要函数：`fit()` 用于训练模型，`predict()` 用于预测类别。在 scikit-learn 文档中，函数采用一种表示法，其中：

- **x** 表示描述一个观测值的特征向量（预测变量），**X** 表示数据集的特征矩阵；
- **y** 表示一个观测值的类别（或响应、目标），**y** 表示整个数据集的类别向量。

**X** 和 **y** 都必须是 NumPy 数组格式，参见第 5 章 *Python 数值计算*，scikit-learn 是基于此构建的。

#### 6.4.1 分类数据的转换

scikit-learn 的分类器使用数值算法，我们不能将其应用于表 6.7 中的分类数据，其中 **X** 和 **y** 对应于：

```
X = 
\begin{bmatrix}
Sunny & Hot & High & False \nSunny & Hot & High & True \nOvercast & Hot & High & False \nRain & Mild & High & False \nRain & Cool & Normal & False \nRain & Cool & Normal & True \nOvercast & Cool & Normal & True \nSunny & Mild & High & False \nSunny & Cool & Normal & False \nRain & Mild & Normal & False \nSunny & Mild & Normal & True \nOvercast & Mild & High & True \nOvercast & Hot & Normal & False \nRain & Mild & High & True
\end{bmatrix}
; y = 
\begin{bmatrix}
N \nN \nP \nP \nP \nN \nP \nN \nP \nP \nP \nP \nP \nN
\end{bmatrix}
```

我们需要首先将此数据集转换为二进制向量，如第 6.3 节所述。这可以使用 DictVectorizer 类来完成，该类将表示观测值的字典列表转换为向量。

让我们首先读取数据集，假设文件由逗号分隔的值（CSV）组成。如第 4.3 节，我们使用 csv 模块库和 DictReader()，它从数据集创建一个字典列表。列名在 fieldnames 参数中给出：

```
import csv

column_names = ['outlook', 'temperature', 'humidity',
                'windy', 'play']
dataset = list(csv.DictReader(open('weather-nominal.csv'),
                            fieldnames=column_names))
```

我们从 dataset 创建 X_dict 和 y_symbols 表，其中我们使用深拷贝来保留数据集：

```
import copy

def extract_Xy(dataset, class_name):
    X_dict = copy.deepcopy(dataset)
    y_symbols = [obs.pop(class_name, None) for obs in X_dict]
    return X_dict, y_symbols

X_dict, y = extract_Xy(dataset, 'play')
```

现在我们所有的数据都在两个独立的表中。我们需要将 X_dict 转换为数值矩阵，我们使用 DictVectorizer 来执行此操作：

```
from sklearn.feature_extraction import DictVectorizer

vec = DictVectorizer(sparse=False) # Should be true
X = vec.fit_transform(X_dict)
```

返回：

```
array([[ 1.,  0.,  0.,  0.,  1.,  0.,  1.,  0.,  1.,  0.],
       [ 1.,  0.,  0.,  0.,  1.,  0.,  1.,  0.,  0.,  1.],
       [ 1.,  0.,  1.,  0.,  0.,  0.,  1.,  0.,  1.,  0.],
       [ 1.,  0.,  0.,  1.,  0.,  0.,  0.,  1.,  1.,  0.],
       [ 0.,  1.,  0.,  1.,  0.,  1.,  0.,  0.,  1.,  0.],
       [ 0.,  1.,  0.,  1.,  0.,  1.,  0.,  0.,  0.,  1.],
       [ 0.,  1.,  1.,  0.,  0.,  1.,  0.,  0.,  0.,  1.],
       [ 1.,  0.,  0.,  0.,  1.,  0.,  0.,  1.,  1.,  0.],
       [ 0.,  1.,  0.,  0.,  1.,  1.,  0.,  0.,  1.,  0.],
       [ 0.,  1.,  0.,  1.,  0.,  0.,  0.,  1.,  1.,  0.],
       [ 0.,  1.,  0.,  0.,  1.,  0.,  0.,  1.,  0.,  1.],
       [ 1.,  0.,  1.,  0.,  0.,  0.,  0.,  1.,  0.,  1.],
       [ 0.,  1.,  1.,  0.,  0.,  0.,  1.,  0.,  1.,  0.],
       [ 1.,  0.,  0.,  1.,  0.,  0.,  0.,  1.,  0.,  1.]])
```

这与表 6.8 非常相似。我们将 sparse 参数设置为 False 以便能够可视化矩阵。在大多数情况下，应将其设置为 True 以节省内存空间。

然后我们可以使用任何 scikit-learn 分类器来训练模型并预测类别。

#### 6.4.2 使用 Scikit-Learn 生成决策树

scikit-learn 没有实现 ID3 算法。取而代之的是，scikit-learn 的 `DecisionTreeClassifier` 提供了 CART（Breiman 等人，1984）的一个版本，这是一种类似的算法，并输出二叉决策树。

我们使用以下代码行来拟合一个模型，这里是一个以第 6.2.3 节定义的熵为标准的决策树：

```
classifier = tree.DecisionTreeClassifier(criterion='entropy')
classifier.fit(X, y)
```

模型训练完成后，我们就可以将其应用于新的观测数据。下面的指令只是将其重新应用于训练集：

```
y_predicted = classifier.predict(X)
```

它预测的类别与我们在这个集合中的类别完全一致：

```
array(['no', 'no', 'yes', 'yes', 'yes', 'no', 'yes', 'no',
       'yes', 'yes', 'yes', 'yes', 'yes', 'no'], dtype='<U3')
```

#### 6.4.3 评估模型

在我们之前的实验中，我们在同一个数据集上训练和测试了模型。这不是一个好的做法：一个仅仅记住了数据的模型也能达到完美的准确率。由于我们希望能够泛化到训练集之外的新数据，标准的评估程序是在一个独立且未见过的测试集上估计性能。当我们只有一个集合时，如表 7.1 所示，我们可以将其划分为两个子集：训练集和测试集（或留出数据）。划分比例可以是 90% 的数据用于训练集，10% 用于测试集，或者 80-20。

除了训练集和测试集，我们通常还需要一个验证集，也称为开发集。创建一个模型通常需要多次使用不同参数的训练运行以及同样多次的评估。正如我们所看到的，我们应该只在最终评估时使用一次测试集，否则就有选择算法参数的风险，例如第 6.4.2 节决策树中的标准，这些参数可能对该测试集是最优的。验证集是一个辅助测试集，它将帮助我们选择模型，而不触及测试集。

对于像我们这样的小数据集，特定的测试集可能会导致结果与使用另一个测试集时有很大不同。交叉验证，或称 N 折交叉验证，是一种减轻这种偏差的技术。交叉验证不使用单个测试集，而是使用多个称为“折”的划分。在五折交叉验证中，评估是在从数据集中随机抽样的五个不同测试集上进行的。在每一折中，数据集的其余部分用作训练集。图 6.11 展示了一个五折交叉验证过程，我们将数据集划分为五个大小相等的子集。在每一折中，其中一个子集是测试集（红色），其余的是训练集（灰色）。然后使用不同的测试集重复评估五次，最终结果是这五次不同折的结果的平均值。

折数取决于数据集的大小和手头的计算资源：5 和 10 是常见的值。在极端情况下，留一交叉验证的折数与观测值的数量一样多。在每一折中，训练集由除一个观测值外的所有观测值组成，该观测值被用作测试集。

scikit-learn 内置了交叉验证函数。下面的代码展示了一个五折交叉验证的示例，其分数对应于准确率：

```
from sklearn.model_selection import cross_val_score

scores = cross_val_score(classifier, X, y, cv=5,
                        scoring='accuracy')
print('Score', scores.mean())
```

在这次运行中，我们得到了 0.7 的分数。请注意，这个数字可能会因 scikit-learn 划分数据集的方式而异。

准确率，即正确分类的观测数，虽然非常直观，但并不总是评估模型性能的好方法。例如，考虑一个由 99% 正观测和 1% 负观测组成的数据集。一个总是选择正类的懒惰分类器将有 99% 的准确率。我们将在第 7 章“线性与逻辑回归”中看到更精细的评估分类结果的指标。

### 6.5 延伸阅读

信息论涵盖了许多书籍，通常需要良好的数学背景。Manning 和 Schütze（1999，第 2 章）提供了一个简短且可读的介绍，面向自然语言处理。

机器学习技术现在在自然语言处理的所有领域都无处不在。ID3 以易于理解的决策树形式输出分类器。它是一个简单且稳健的算法。在某些应用案例中可能就足够了。其他基于决策树的更复杂的算法，如随机森林（Ho 1995）和梯度提升（Friedman 2001），具有更好的性能。它们更复杂，其介绍超出了本书的范围。

许多机器学习工具包都包含生成决策树的程序。我们使用了 scikit-learn（Pedregosa 等人，2011）来格式化数据、生成树并评估其性能。scikit-learn 有优秀的文档，其所有代码都是开源的。¹ R 是另一套统计和机器学习函数²，包括基于决策树的分类算法。R 使用自己的脚本语言。Weka（Witten 和 Frank 2005；Hall 等人，2009）是另一个机器学习算法集合，其中实现了 ID3，这次是用 Java 编写的。³

¹ https://scikit-learn.org/.
² https://www.r-project.org/.
³ https://www.cs.waikato.ac.nz/ml/weka/.

## 第 7 章
线性与逻辑回归

> J’ay même trouvé une chose estonnante, c’est qu’on peut representer par les Nombres, toutes sortes de veritez et consequences. [ … ] tous les raisonnemens se pourroient determiner à la façon des nombres, et mêmes à l’égard de ceux où les circonstances données, ou *data*, ne suffisent pas à la determination de la question, on pourroit neantmoins determiner mathematiquement le degré de la probabilite.

“我甚至发现了一件令人惊讶的事情，那就是我们可以用数字来表示各种真理和推论[……]所有的推理都可以用数字的方式来确定，甚至对于那些给定情况或*数据*不足以确定问题的情况，我们仍然可以在数学上确定概率的程度。”

G. W. 莱布尼茨，《*Projet et essais pour avancer l’art d’inventer*》，1688–1690，版本 A VI 4 A，第 963–964 页。翻译：谷歌翻译。

在本章中，我们将继续描述线性回归和线性分类器中最流行的两种：感知机和逻辑回归。我们将特别概述正确使用这些技术所需的数学背景和符号。除了作为独立技术使用外，逻辑回归也是大多数现代神经网络的核心组成部分。

### 7.1 线性分类器

决策树是设计分类器的简单而高效的工具。结合信息增益，它们使我们能够从一组示例中生成最优树，并处理诸如*sunny*、*hot*和*high*之类的名义值。

线性分类器是另一组具有相同目的的技术。与决策树一样，它们产生一个函数，将一组对象划分为两个或多个类别。然而，这一次，对象将由一个数值参数向量表示。在接下来的几节中，我们将在一个 $n$ 维空间中研究线性分类方法，其中向量空间的维度等于用于表征对象的参数数量。

### 7.2 选择数据集

为了说明二维空间中的线性分类，我们将再次使用《*Salammbô*》的原始法语版本和英语翻译版本，并尝试自动预测版本的语言。作为参数，我们将使用每章中的字母计数：有多少个 $A$、$B$、$C$ 等。字母的分布在两种语言中是不同的，例如，$W$ 在英语中相当常见，而在法语中则很少见。这使得使用分布模型作为识别文本语言的基本方法成为可能。

尽管一个更现实的语言猜测器会使用字母表中的所有字母，但我们将将其限制为 $A$。我们将计算 15 章中每一章的总字符数和 $A$ 的频率，并尝试从数据中推导出一个模型。表 7.1 显示了法语和英语中的这些计数。

**表 7.1** 《*Salammbô*》各章中 $A$ 在英语和法语中的频率。字母已规范化为大写，并删除了重复空格

| 章节 | 法语 # 字符数 | 法语 # A | 英语 # 字符数 | 英语 # A |
| :--- | :--- | :--- | :--- | :--- |
| 第 1 章 | 36,961 | 2503 | 35,680 | 2217 |
| 第 2 章 | 43,621 | 2992 | 42,514 | 2761 |
| 第 3 章 | 15,694 | 1042 | 15,162 | 990 |
| 第 4 章 | 36,231 | 2487 | 35,298 | 2274 |
| 第 5 章 | 29,945 | 2014 | 29,800 | 1865 |
| 第 6 章 | 40,588 | 2805 | 40,255 | 2606 |
| 第 7 章 | 75,255 | 5062 | 74,532 | 4805 |
| 第 8 章 | 37,709 | 2643 | 37,464 | 2396 |
| 第 9 章 | 30,899 | 2126 | 31,030 | 1993 |
| 第 10 章 | 25,486 | 1784 | 24,843 | 1627 |
| 第 11 章 | 37,497 | 2641 | 36,172 | 2375 |
| 第 12 章 | 40,398 | 2766 | 39,552 | 2560 |
| 第 13 章 | 74,105 | 5047 | 72,545 | 4597 |
| 第 14 章 | 76,725 | 5312 | 75,352 | 4871 |
| 第 15 章 | 18,317 | 1215 | 18,031 | 1119 |
| 总计 | 619,431 | 42,439 | 608,230 | 39,056 |

### 7.3 线性回归

在我们尝试区分法语和英语之前，让我们先研究如何对单一语言中的字母分布进行建模。

图7.1展示了表7.1中数据的绘图，其中每个点代表15个章节中某一章的字母计数。x轴对应章节中的字母总数，y轴对应字母A的计数。从图中我们可以看到，两种语言的点都可以相当精确地拟合到两条直线上。这个拟合过程被称为线性回归，其直线方程由下式给出：

$$y = mx + b.$$

为了确定系数$m$和$b$，我们将最小化由$q$个观测值集合$\{(x_i, y_i)|i = 1..q\}$给出的点分布与由集合$\{(x_i, f(x_i))|i = 1..q \text{ and } f(x_i) = mx_i + b\}$给出的完美线性排列之间的拟合误差。在我们的数据集中，我们有来自《萨朗波》每章的15个观测值，因此$q = 15$。

![《萨朗波》15章中字母A的频率y与总字符数x的关系图。方块对应英文版本，三角形对应法文原版](img/39cfff310d50245d61f3d39d37c665c1_185_0.png)

**图7.1** 《萨朗波》15章中字母$A$的频率$y$与总字符数$x$的关系图。方块对应英文版本，*三角形*对应法文原版

![应用于《萨朗波》英文版15章的SSE(m, b)图](img/39cfff310d50245d61f3d39d37c665c1_186_0.png)

**图7.2** 应用于《萨朗波》英文版15章的$SSE(m, b)$图

#### 7.3.1 最小二乘法

最小二乘法可能是用于建模拟合误差并估计$m$和$b$的最常用技术。这个误差，或称为**损失函数**，被定义为所有$q$个点上的平方误差之和（SSE）（Legendre 1805）：

$$SSE(m, b) = \sum_{i=1}^{q} (f(x_i) - y_i)^2,$$
$$= \sum_{i=1}^{q} (mx_i + b - y_i)^2.$$

理想情况下，所有点都会对齐，这个和将为零。在实践中这很少发生，我们退而求其次，寻找一个最小化它的近似解。

图7.2展示了应用于《萨朗波》英文版15章的$SSE(m, b)$图。使用对数刻度，该曲面在$m$介于0.6和0.8之间、$b$接近0的某处显示出一个明显的最小值。现在让我们精确计算这些值。

根据微分学，我们知道当$SSE(m, b)$对$m$和$b$的偏导数为零时，我们达到最小值：

$$\frac{\partial SSE(m, b)}{\partial m} = \sum_{i=1}^{q} \frac{\partial}{\partial m}(mx_i + b - y_i)^2 = 2 \sum_{i=1}^{q} x_i(mx_i + b - y_i) = 0,$$
$$\frac{\partial SSE(m, b)}{\partial b} = \sum_{i=1}^{q} \frac{\partial}{\partial b}(mx_i + b - y_i)^2 = 2 \sum_{i=1}^{q} (mx_i + b - y_i) = 0.$$

于是我们得到：

$$m = \frac{\sum_{i=1}^{q} x_i y_i - q \bar{x} \bar{y}}{\sum_{i=1}^{q} x_i^2 - q \bar{x}^2} \quad \text{and} \quad b = \bar{y} - m \bar{x},$$

其中

$$\bar{x} = \frac{1}{q} \sum_{i=1}^{q} x_i \quad \text{and} \quad \bar{y} = \frac{1}{q} \sum_{i=1}^{q} y_i.$$

使用这些公式，我们找到了法语和英语的两条回归线：

法语：$y = 0.0683x + 8.7253$
英语：$y = 0.0643x - 3.5972$

#### 7.3.2 最小绝对偏差

作为最小二乘法的替代损失函数，我们可以最小化绝对误差之和（SAE）（Boscovich 1770, Livre V, note）：

$$SAE(m, b) = \sum_{i=1}^{q} |f(x_i) - y_i|.$$

相应的最小值称为最小绝对偏差（LAD）。求解此最小值的方法使用线性规划。它们的描述超出了本书的范围。

### 7.4 $n$维空间中的表示法

到目前为止，我们已经用两个参数表述了回归问题：字母计数和字母A的计数。在大多数实际情况下，我们将拥有一个大得多的参数集。为了描述适用于任意数量参数的算法，我们需要将我们的表示法扩展到一般的$n$维空间。现在让我们引入它。

在$n$维空间中，将线性回归描述为一种预测技术可能更容易：给定以特征向量形式输入的参数，预测输出值。在《萨朗波》的例子中，输入将是一个章节中的字母数，输出是字母A的数量。

在像表7.1所示的典型数据集中，我们有：

**输入参数：** 这些参数描述了我们将用于预测输出的观测值。它们也被称为**特征向量**或预测变量，我们将其表示为$(1, x_1, x_2, \dots, x_{n-1})$或$\mathbf{x}$。在NumPy和PyTorch中，我们将它们表示为行向量；参见第5.5.8节。第一个参数设置为1是为了考虑截距并使计算更容易。在《萨朗波》的例子中，这对应于一个章节中的字母数，例如：法语第1章中的$(1, 36,961)$。为了表示整个数据集，我们使用一个矩阵$X$，其中每一行对应一个观测值。

**输出值：** 每个输出，也称为响应或目标，代表对一个特征向量的回答，我们将其表示为$y$（当我们观测到它时）或$\hat{y}$（当我们使用回归线预测它时）。在《萨朗波》的法语版中，第1章的字母A计数是$y = 2503$，使用回归线预测的值是$\hat{y} = 0.0683 \times 36,961 + 8.7253 = 2533.22$。我们使用一个向量$\mathbf{y}$来表示数据集中的所有输出。

**平方误差：** 平方误差是预测值与观测值之间的平方差，$(\hat{y} - y)^2$。在《萨朗波》中，第1章的平方误差是$(2533.22 - 2503)^2 = 30.22^2 = 913.26$。

正如我们所看到的，为了计算回归线，最小二乘法最小化了所有观测值（这里是所有章节）的平方误差之和。它在二维空间中由其系数$m$和$b$定义。在$n$维空间中，我们有：

**权重向量：** 当$n > 2$时，回归线的等价物是一个超平面，其系数向量表示为$(w_0, w_1, w_2, \dots, w_{n-1})$或$\mathbf{w}$。这些系数通常被称为权重。当$n = 2$时，它们对应于$(b, m)$。在《萨朗波》中，法语的权重向量将是$(8.7253, 0.0683)$，英语的是$(-3.5972, 0.0643)$。

**截距：** 这是权重向量的第一个权重$w_0$。当$n = 2$时，它对应于$b$。

超平面方程由权重与特征变量的点积给出。它定义为：

$$y = \mathbf{w} \cdot \mathbf{x} = \sum_{i=0}^{n-1} w_i x_i,$$

其中$\mathbf{w} = (w_0, w_1, w_2, \dots, w_{n-1})$，$\mathbf{x} = (x_0, x_1, x_2, \dots, x_{n-1})$，且$x_0 = 1$。使用矩阵表示法，数据集$X$中所有观测值的预测值$\hat{\mathbf{y}}$由乘积给出：

$$\hat{\mathbf{y}} = X\mathbf{w}.$$

对于法语数据集，完整的矩阵和向量是：

$$X = \begin{bmatrix} 1 & 36961 \\ 1 & 43621 \\ 1 & 15694 \\ 1 & 36231 \\ 1 & 29945 \\ 1 & 40588 \\ 1 & 75255 \\ 1 & 37709 \\ 1 & 30899 \\ 1 & 25486 \\ 1 & 37497 \\ 1 & 40398 \\ 1 & 74105 \\ 1 & 76725 \\ 1 & 18317 \end{bmatrix} ; \mathbf{w} = \begin{bmatrix} 8.7253 \\ 0.0683 \end{bmatrix} ; \hat{\mathbf{y}} = \begin{bmatrix} 2533.22 \\ 2988.11 \\ 1080.65 \\ 2483.36 \\ 2054.02 \\ 2780.95 \\ 5148.76 \\ 2584.31 \\ 2119.18 \\ 1749.46 \\ 2569.83 \\ 2767.97 \\ 5070.21 \\ 5249.16 \\ 1259.81 \end{bmatrix} ; \mathbf{y} = \begin{bmatrix} 2503 \\ 2992 \\ 1042 \\ 2487 \\ 2014 \\ 2805 \\ 5062 \\ 2643 \\ 2126 \\ 1784 \\ 2641 \\ 2766 \\ 5047 \\ 5312 \\ 1215 \end{bmatrix} ;$$

$$\mathbf{se} = \begin{bmatrix} 913.26 \\ 15.14 \\ 1493.86 \\ 13.25 \\ 1601.31 \\ 578.40 \\ 7527.51 \\ 3444.53 \\ 46.57 \\ 1193.04 \\ 5065.18 \\ 38920 \\ 538.909 \\ 3948.29 \\ 2007.53 \end{bmatrix} .$$

### 7.5 梯度下降

使用偏导数，我们已经能够找到回归线的解析解。现在我们将介绍梯度下降，这是一种通用的优化方法，它使用一系列连续的近似值。我们将应用这种技术来解决最小二乘问题以及我们将在下一节看到的分类问题。

#### 7.5.1 数学描述

梯度下降法（Cauchy 1847）是一种寻找函数全局或局部最小值的数值方法：

$$y = f(w_0, w_1, w_2, \dots, w_n),$$
$$= f(\mathbf{w}),$$

即使在没有解析解的情况下也能使用。

如图7.2所示，平方误差和存在一个最小值。这是最小二乘法的一个普遍性质，而梯度下降的思想就是通过一系列点（$\mathbf{w}_k$）的序列来推导连续近似，这里代表权重向量，以找到这个最小值。在每次迭代中，当前点将向最小值方向移动一步。对于函数$f$，这意味着我们将有以下不等式：

$$f(\mathbf{w}_1) > f(\mathbf{w}_2) > \dots > f(\mathbf{w}_k) > f(\mathbf{w}_{k+1}) > \dots > min.$$

现在给定一个点，一个初始权重向量$\mathbf{w}$，我们如何找到迭代的下一个点？梯度下降的步长通常很小，我们可以通过$\mathbf{w} + \mathbf{v}$来定义$\mathbf{w}$邻域内的点，其中$\mathbf{v}$是$\mathbb{R}^n$中的一个向量，且$\|\mathbf{v}\|$很小。因此，梯度下降的问题可以重新表述为：给定$\mathbf{x}$，找到$\mathbf{v}$使得$f(\mathbf{w}) > f(\mathbf{w} + \mathbf{v})$。

由于$\|\mathbf{v}\|$很小，我们可以使用一阶泰勒展开来近似$f(\mathbf{w} + \mathbf{v})$：

$$f(\mathbf{w} + \mathbf{v}) \approx f(\mathbf{w}) + \mathbf{v} \cdot \nabla f(\mathbf{w}),$$

其中$f$的梯度，记为$\nabla f(\mathbf{w})$，定义为：

$$\nabla f(w_0, w_1, w_2, \dots, w_n) = \left( \frac{\partial f}{\partial w_0}, \frac{\partial f}{\partial w_1}, \frac{\partial f}{\partial w_2}, \dots, \frac{\partial f}{\partial w_n} \right),$$

它是一个对应于最陡斜率的方向向量。

当我们选择$\mathbf{v}$与$\nabla f(\mathbf{w})$共线时，我们得到最速下降：

$$\mathbf{v} = -\alpha \nabla f(\mathbf{w}), \text{ 其中 } \alpha > 0.$$

于是我们有：

$$f(\mathbf{w} - \alpha \nabla f(\mathbf{w})) \approx f(\mathbf{w}) - \alpha \|\nabla f(\mathbf{w})\|^2,$$

从而得到不等式：

$$f(\mathbf{w}) > f(\mathbf{w} - \alpha \nabla f(\mathbf{w})).$$

这个不等式使我们能够写出两个连续步骤之间的递推关系：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \alpha_k \nabla f(\mathbf{w}_k)$$

并找到一个通向最小值的步长序列，其中$\alpha_k$是一个小的正数，称为步长或学习率。这个数可以在整个下降过程中保持不变，也可以在每一步改变。当梯度变为零时，下降收敛。如果学习率在迭代过程中减小或自适应于梯度值，这种收敛通常会更快。实际上，当$||\nabla f(\mathbf{w})||$小于预定义的阈值、不再减小或达到最大迭代次数时，我们终止下降。

与最速下降对称地，当

$$\mathbf{v} = \alpha \nabla f(\mathbf{w})$$

时，我们得到最速上升。

当函数表示我们要最小化的损失时，例如平方误差和，我们将其记为$L(\mathbf{w})$或$Loss(\mathbf{w})$并应用下降法。当它是一个需要最大化的量时，我们将其记为$\ell(\mathbf{w})$并应用上升法。

#### 7.5.2 梯度下降与线性回归

对于一个数据集$DS$，我们通过使用上述递推关系在曲面上行走，找到平方误差和的最小值以及回归方程的系数。让我们先在二维空间中计算梯度，然后将其推广到多维空间。

##### 在二维空间中

为了使推广更容易，让我们将直线$y = mx + b$的系数$(b, m)$重命名为$(w_0, w_1)$。然后我们想要找到回归直线：

$$\hat{y} = w_0 + w_1 x_1$$

给定一个包含$q$个样本的数据集$DS$：$DS = \{(1, x_{i,1}, y_i) | i : 1..q\}$，其中误差定义为：

$$SSE(w_0, w_1) = \sum_{i=1}^{q} (\hat{y}_i - y_i)^2,$$
$$= \sum_{i=1}^{q} (w_0 + w_1 x_{i,1} - y_i)^2.$$

这个二维方程的梯度$\nabla SSE(\mathbf{w})$是：

$$\frac{\partial SSE(w_0, w_1)}{\partial w_0} = 2 \sum_{i=1}^{q} w_0 + w_1 x_{i,1} - y_i,$$
$$\frac{\partial SSE(w_0, w_1)}{\partial w_1} = 2 \sum_{i=1}^{q} x_{i,1} \times (w_0 + w_1 x_{i,1} - y_i).$$

从这个梯度，我们现在可以计算迭代步长。对于$q$个样本和学习率$\frac{\alpha}{2q}$（与样本数量成反比），我们有：

$$w_0 \leftarrow w_0 - \frac{\alpha}{q} \cdot \sum_{i=1}^{q} w_0 + w_1 x_{i,1} - y_i,$$
$$w_1 \leftarrow w_1 - \frac{\alpha}{q} \cdot \sum_{i=1}^{q} x_{i,1} \times (w_0 + w_1 x_{i,1} - y_i).$$

在上面的迭代中，我们在执行一次权重更新之前，先计算所有样本的梯度和。这种技术称为**批量梯度下降**。另一种技术是遍历$DS$，并用每个样本计算一次更新：

$$w_0 \leftarrow w_0 - \alpha \cdot (w_0 + w_1 x_{i,1} - y_i)$$
$$w_1 \leftarrow w_1 - \alpha \cdot x_{i,1} \cdot (w_0 + w_1 x_{i,1} - y_i).$$

样本通常从$DS$中随机选择。这称为**随机梯度下降**或**在线学习**。
对于大型数据集，批量梯度下降可能不切实际，因为它会占用太多内存。随机变体没有这个限制，并且通常收敛更快。然而，它更不稳定。为了使收敛更规律，大多数现代机器学习工具包使用小批量，即通过4到256个输入的小子集来计算梯度。这种技术称为**小批量梯度下降**。
下降的持续时间以**周期**（epoch）衡量，一个周期对应于对整个数据集（即$q$个样本）的一次迭代。

##### $N$维空间

在$n$维空间中，我们想要找到回归超平面：

$$\hat{y} = w_0 + w_1 x_1 + w_2 x_2 + \dots + w_n x_n,$$

给定一个包含$q$个样本的数据集$DS$：$DS = \{(1, x_{i,1}, x_{i,2}, \dots, x_{i,n}, y_i) | i : 1..q\}$，其中误差定义为：

$$SSE(w_0, w_1, \dots, w_n) = \sum_{i=1}^{q} (\hat{y}_i - y_i)^2,$$
$$= \sum_{i=1}^{q} (w_0 + w_1 x_{i,1} + w_2 x_{i,2} + \dots + w_n x_{i,n} - y_i)^2.$$

为了简化偏导数的计算，我们引入参数$x_{i,0} = 1$，使得：

$$SSE(w_0, w_1, \dots, w_n) = \sum_{i=1}^{q} (w_0 x_{i,0} + w_1 x_{i,1} + w_2 x_{i,2} + \dots + w_n x_{i,n} - y_i)^2.$$

$SSE$的梯度由偏导数定义：

$$\frac{\partial SSE}{\partial w_j} = 2 \sum_{i=1}^{q} x_{i,j} \cdot (w_0 x_{i,0} + w_1 x_{i,1} + w_2 x_{i,2} + \dots + w_n x_{i,n} - y_i).$$

在批量版本中，迭代步长考虑$DS$中的所有样本：

$$w_j \leftarrow w_j - \frac{\alpha}{q} \cdot \sum_{i=1}^{q} x_{i,j} \cdot (w_0 x_{i,0} + w_1 x_{i,1} + w_2 x_{i,2} + \dots + w_n x_{i,n} - y_i).$$

或使用矩阵表示：

$$\mathbf{w} \leftarrow \mathbf{w} - \frac{\alpha}{q} \cdot X^\top (\hat{\mathbf{y}} - \mathbf{y}),$$

其中$\hat{\mathbf{y}} = X\mathbf{w}$。

在随机版本中，我们一次使用一个样本来执行更新。对于对应于$\mathbf{x}_i$和$y_i$的第$i$个样本，更新结果为：

$$\mathbf{w} \leftarrow \mathbf{w} - \alpha \cdot (\hat{y}_i - y_i) \cdot \mathbf{x}_i,$$

其中$\hat{y}_i = \mathbf{x}_i \cdot \mathbf{w}$。

### 7.6 正则化

#### 7.6.1 再谈解析解

在第7.3.1节中，我们看到二维空间中的线性回归有一个解析解。这可以推广到任意维度。按照第7.3.1节的表述，线性回归包括找到权重向量**w**，以最小化$X\mathbf{w}$和$\mathbf{y}$之间的平方误差和。理想情况下，我们会有这个等式：

$$X\mathbf{w} = \mathbf{y}.$$

为了解这个方程，我们可以考虑对$X$求逆，得到：

$$\mathbf{w} = X^{-1}\mathbf{y}.$$

不幸的是，这个简单的操作通常不可行，因为$X$不是方阵，因此不可逆。尽管如此，Fredholm（1903）和后来的Moore（1920）表明，我们可以定义$X$的**伪逆**，形式为：

$$(X^\top X)^{-1}X^\top$$

它解决了最小二乘问题：

$$\mathbf{w} = (X^\top X)^{-1}X^\top\mathbf{y}.$$

#### 7.6.2 求逆$X^	op X$

此时，我们可能会想是否总能推导出伪逆。为此，我们需要对$X^\top X$求逆，如果$X$的列是线性无关的，这是可能的。在实际数据集中，我们经常遇到高度相关甚至重复的列。这意味着$X^\top X$将是奇异的，因此不可逆。

使$X^\top X$可逆的一种方法是加上一个标量矩阵$\lambda I$，其中$\lambda$很小（Hoerl 1962）：

$$\mathbf{w} = (X^\top X + \lambda I)^{-1}X^\top\mathbf{y}$$

这个操作称为**正则化**，相当于在平方误差和（SSE）中添加项$\lambda||\mathbf{w}||^2$。它也用于分类。

#### 7.6.3 正则化

相关特征会导致**w**的值很大，正则化试图对此进行惩罚。在大多数实际的回归和分类案例中，我们将损失$L$（回归中的平方误差和）替换为*代价*：

$$Cost(\mathbf{w}) = L(\mathbf{w}) + \lambda L_q(\mathbf{w}),$$其中

$$L_q = \sum_{i=1}^{n} |w_i|^q.$$

最常见的正则化形式是：

$$L_2 = \sum_{i=1}^{n} w_i^2,$$

这被称为岭回归，以及：

$$L_1 = \sum_{i=1}^{n} |w_i|$$

这被称为LASSO回归。在实践中，$w_0$ 通常也包含在正则化项中。

### 7.7 线性分类

#### 7.7.1 一个示例

我们现在将使用表7.1中的数据集来描述将文本分为法语或英语的分类技术。如果我们仔细观察，图7.1显示我们可以在两条回归线之间画一条直线来分隔这两个类别。这就是线性分类的思想。从欧几里得空间中的数据表示来看，分类将包括找到一条直线：

$$w_0 + w_1x + w_2y = 0$$

将平面分成由以下不等式定义的两个半平面：

$$w_0 + w_1x + w_2y > 0$$

和

$$w_0 + w_1x + w_2y < 0.$$

这些不等式意味着属于数据集一个类别的点位于分隔线的一侧，而其他点位于另一侧。

在表7.1和图7.1中，法语章节的斜率比相应的英语章节更陡。代表法语章节的点将位于分隔线的上方。让我们写出反映这一点的不等式，并将 $w_2$ 设为1以进行归一化。我们寻找的直线将具有以下性质：

> 对于点集：$\{(x_i, y_i)|(x_i, y_i) \in \text{French}\}$，有 $y_i > w_0 + w_1x_i$；对于点集：$\{(x_i, y_i)|(x_i, y_i) \in \text{English}\}$，有 $y_i < w_0 + w_1x_i$，

其中 $x$ 是一个章节中字母的总数，$y$ 是字母A的数量。总共，我们将有30个不等式，15个对应法语，15个对应英语，如表7.2所示。任何满足所有这些不等式的权重向量 $\mathbf{w} = (w_0, w_1)$ 都将定义一个能正确地将章节分为两类（法语或英语）的分类器。

让我们用图形表示表7.2中的不等式，并在由 $w_0$ 和 $w_1$ 定义的二维空间中求解该系统。图7.3显示了前两个章节的图，其中 $w_1$ 是横坐标，$w_0$ 是纵坐标。每个不等式定义了一个半平面，限制了可能的权重值集合。这四个不等式在白色区域划定了一个解区域，其中上面两条线是法语两个章节施加的约束，下面两条线是它们英语翻译施加的约束。

图7.4显示了所有章节的图。剩余的不等式进一步缩小了可能值的多边形区域。该区域中的点坐标 $(w_1, w_0)$，例如 $(0.066, 0)$ 或 $(0.067, -20)$，将满足所有不等式，并正确地将30个观测值分为两类：15个法语章节和15个英语章节。

表7.2 由表7.1推导出的、针对《萨朗波》法语和英语15个章节的不等式

| 章节 | 法语 | 英语 |
| :--- | :--- | :--- |
| 1 | 2503 > w_0 + 36961w_1 | 2217 < w_0 + 35680w_1 |
| 2 | 2992 > w_0 + 43621w_1 | 2761 < w_0 + 42514w_1 |
| 3 | 1042 > w_0 + 15694w_1 | 990 < w_0 + 15162w_1 |
| 4 | 2487 > w_0 + 36231w_1 | 2274 < w_0 + 35298w_1 |
| 5 | 2014 > w_0 + 29945w_1 | 1865 < w_0 + 29800w_1 |
| 6 | 2805 > w_0 + 40588w_1 | 2606 < w_0 + 40255w_1 |
| 7 | 5062 > w_0 + 75255w_1 | 4805 < w_0 + 74532w_1 |
| 8 | 2643 > w_0 + 37709w_1 | 2396 < w_0 + 37464w_1 |
| 9 | 2126 > w_0 + 30899w_1 | 1993 < w_0 + 31030w_1 |
| 10 | 1784 > w_0 + 25486w_1 | 1627 < w_0 + 24843w_1 |
| 11 | 2641 > w_0 + 37497w_1 | 2375 < w_0 + 36172w_1 |
| 12 | 2766 > w_0 + 40398w_1 | 2560 < w_0 + 39552w_1 |
| 13 | 5047 > w_0 + 74105w_1 | 4597 < w_0 + 72545w_1 |
| 14 | 5312 > w_0 + 76725w_1 | 4871 < w_0 + 75352w_1 |
| 15 | 1215 > w_0 + 18317w_1 | 1119 < w_0 + 18031w_1 |

![](img/39cfff310d50245d61f3d39d37c665c1_197_0.png)

图7.3 仅限于前两个法语章节（$f_1$ 和 $f_2$）和英语章节（$e_1$ 和 $e_2$）的不等式系统的图形表示。我们可以使用*白色区域*中的任何点坐标作为分隔这两个章节的直线的参数

![](img/39cfff310d50245d61f3d39d37c665c1_197_1.png)

图7.4 包含所有章节的不等式系统的图形表示。*白色多边形区域*中的点坐标对应于定义所有章节分隔线的权重向量（$w_1$, $w_0$）

#### 7.7.2 N维空间中的分类

在上面的例子中，我们使用了一组二维点 $(x_i, y_i)$ 来表示我们的观测值。这个过程可以推广到 $n$ 维空间中的向量。分隔器将是一个 $n-1$ 维的超平面。在二维空间中，超平面是一条直线；在三维空间中，超平面是一个二维平面，以此类推。在 $n$ 维空间中，定义两个类别的不等式将是：

$w_0 + w_1x_1 + w_2x_2 + \dots + w_nx_n > 0$

和

$w_0 + w_1x_1 + w_2x_2 + \dots + w_nx_n < 0$

其中每个观测值由一个特征向量 $\mathbf{x}$ 描述。

不等式中的求和对应于权重向量 $\mathbf{w}$ 与特征向量 $\mathbf{x}$ 的点积，定义为

$\mathbf{w} \cdot \mathbf{x} = \sum_{i=0}^{n} w_i x_i$

其中 $\mathbf{w} = (w_0, w_1, w_2, \dots, w_n)$，$\mathbf{x} = (x_0, x_1, x_2, \dots, x_n)$，且 $x_0 = 1$。

分类算法的目的是找到能最准确地将由数值向量表示的一组数据分成两类的直线或超平面。与决策树一样，这些分隔器将从训练集中近似得到，并在不同的测试集上进行评估。我们将在第10.3.2节更详细地回顾机器学习方法中使用的术语。

#### 7.7.3 线性可分性

并非总能有一条直线完美地分隔数据集的两个类别。让我们回到表7.1中的数据集，并仅限于三个最短的章节：第3、10和15章。图7.5（左）显示了根据实际文本中收集的计数绘制的这三个章节的图。一条细线可以将这些章节分为两类。现在让我们想象在另一个数据集中，法语第10章有18,317个字母和1115个A，而不是18,317和1215。图7.5（右）显示了这个图。这一次，没有一条直线可以穿过两个类别之间，该数据集被称为不是线性可分的。

虽然我们无法画出一条直线来分隔这两个类别，但有一些变通方法可以处理非线性可分的数据，我们将在下一节中解释。

![](img/39cfff310d50245d61f3d39d37c665c1_199_0.png)

![](img/39cfff310d50245d61f3d39d37c665c1_199_1.png)

图7.5 *左图*：一条细线可以将这三个章节分为法语文本和英语文本。这两个类别是线性可分的。*右图*：我们无法在两个类别之间画出一条直线。它们不是线性可分的

#### 7.7.4 分类与回归

回归和分类使用类似的术语，此时理解它们的区别很重要。给定一个输入，回归计算一个连续的数值输出。例如，回归将使我们能够根据法语文本中的字符总数来计算其中出现的字母A的数量。如果该章节有75,255个字符，回归线将预测5149次出现字母*A*（实际有5062次）。

分类的输出是一个有限的值集合。当有两个值时，我们称为二元分类。给定文本中的字符数和字母*A*的数量，分类将预测语言：法语或英语。例如，给定数对 (75,255, 5062)，分类器将预测为法语。

在接下来的几节中，我们将研究三类最受欢迎和最有效的线性分类器：感知器、逻辑回归和神经网络。为了简单起见，我们将首先将介绍限制在二元分类（两个类别）上。然而，线性分类器可以推广到处理多项式分类，即三个或更多类别。这是实践中最常见的情况，然后我们将看到如何将逻辑回归应用于多项式情况。

### 7.8 感知器

给定一个如表7.1所示的数据集，其中每个对象由特征向量 **x** 和一个类别（*P* 或 *N*）表征，感知器算法（Rosenblatt 1958）是一种简单的方法，用于找到一个将空间分割为正半空间和负半空间以分隔对象的超平面。感知器使用一种梯度下降法来迭代调整代表超平面的权重（$w_0, w_1, w_2, \dots, w_n$），直到所有属于 *P* 的对象都具有性质 $\mathbf{w} \cdot \mathbf{x} \geq 0$，而属于 *N* 的对象具有负的点积。

#### 7.8.1 Heaviside函数

由于我们使用数值向量表示示例，在计算中将负类和正类（*N* 和 *P*）与两个离散的数值集合 {0, 1} 关联起来更为方便。为此，我们将点积的结果传递给Heaviside阶跃函数（*符号函数*的一个变体）：

$$H(\mathbf{w} \cdot \mathbf{x}) = \begin{cases} 1 & \text{if } \mathbf{w} \cdot \mathbf{x} \geq 0 \\ 0 & \text{otherwise} \end{cases}$$

使用Heaviside函数 *H*，我们可以重新表述分类问题。给定一个数据集：$DS = \{(1, x_{i,1}, x_{i,2}, \dots, x_{i,n}, y_i) | i : 1..q\}$，包含 *q* 个示例，其中 $y_i \in \{0, 1\}$，我们有：

$$\hat{y}(\mathbf{x}_i) = H(\mathbf{w} \cdot \mathbf{x}_i),$$
$$= H(w_0 + w_1 x_{i,1} + w_2 x_{i,2} + \dots + w_n x_{i,n}).$$

#### 7.8.2 迭代过程

我们将第 $k$ 步的权重向量记为 $\mathbf{w}_k$。感知机算法从一个随机选择或设为 $\mathbf{0}$ 的权重向量 $\mathbf{w}_0$ 开始迭代，然后对数据集的所有成员 $i : 1..q$，逐个应用点积 $\mathbf{w}_k \cdot \mathbf{x}_i$：

- 如果对象被正确分类，感知机算法保持权重不变；
- 如果对象被错误分类，算法会尝试通过梯度下降调整 $\mathbf{w}_k$ 来纠正错误：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \alpha \cdot (\hat{y}_i - y_i) \cdot \mathbf{x}_i,$$

直到所有对象都被正确分类。

对于一个被错误分类的对象，我们有 $\hat{y}_i - y_i$ 等于 $1 - 0$ 或 $0 - 1$。那么更新值就是 $-\alpha \cdot \mathbf{x}_i$ 或 $\alpha \cdot \mathbf{x}_i$，其中 $\alpha$ 是学习率。对于一个被正确分类的对象，我们有 $\hat{y}_i - y_i = 0$，对应于 $0 - 0$ 或 $1 - 1$，因此没有权重更新。学习率通常设为 1，因为权重向量除以一个常数不会影响更新规则。

感知机还有一个批量版本，其更新规则定义为：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \frac{\alpha}{q} X^\top (\hat{\mathbf{y}} - \mathbf{y}).$$

#### 7.8.3 二维情况

让我们在二维空间中详细说明更新规则。我们将特征向量和权重向量定义为：$\mathbf{x}_i = (1, x_{i,1}, x_{i,2})$ 和 $\mathbf{w} = (w_0, w_1, w_2)$。使用随机梯度下降，我们通过以下关系进行更新：

$$w_0 \leftarrow w_0 - (\hat{y}_i - y_i) \cdot 1,$$
$$w_1 \leftarrow w_1 - (\hat{y}_i - y_i) \cdot x_{i,1},$$
$$w_2 \leftarrow w_2 - (\hat{y}_i - y_i) \cdot x_{i,2},$$

其中 $\hat{y}_i - y_i$ 是 $0$、$-1$ 或 $1$。

#### 7.8.4 停止条件

为了找到一个超平面，对象（即点）必须是可分的。这在实践中很少见，我们通常需要细化停止条件。当错误分类的样本数量低于某个阈值，或者我们超过了固定的迭代次数时，我们将停止学习过程。
如果每次迭代都从数据集中随机选择对象，感知机将收敛得更快。

### 7.9 逻辑回归

在其基本公式中，感知机使用超平面作为类别之间绝对的、未经缓和的边界。然而，在许多数据集中，并没有这样清晰的阈值来分隔点。图 7.5 就是一个例子，它显示了非线性可分的类别中，具有重叠特征值的点所在的区域。
逻辑回归试图在类别之间定义一个更平滑的过渡。逻辑回归不使用阶跃函数形式的刚性边界，而是使用逻辑曲线（Verhulst 1838, 1845）来建模一个点 x（一个观测值）属于某个类别的概率。图 7.6 显示了这条曲线，其方程为：

$$f(x) = \frac{1}{1 + e^{-x}}$$

逻辑曲线也被称为 **S型曲线**。
逻辑回归最初由 Berkson (1944) 提出，旨在建模摄入致命药物后个体的死亡率百分比。Berkson 观察到，药物剂量越高，死亡率越高，但由于某些个体比其他个体更具抵抗力，因此不存在一个阈值，低于该阈值所有个体都能存活，高于该阈值所有个体都会死亡。直观地看，这与图 7.6 中逻辑曲线的形状非常吻合，其中死亡率在 $x$（药物剂量）值较低时接近 0，然后增加，并在 $x$ 值较高时达到死亡率 1。

Berkson 使用一个特征，即剂量 $x$，来估计死亡率，并推导出概率模型：

$$P(y = 1|x) = \frac{1}{1 + e^{-w_0 - w_1 x}}$$

其中 $y$ 表示类别，即存活或死亡，分别标记为 0 和 1，而 $(w_0, w_1)$ 是使用最大似然法拟合的权重系数。

利用这个假设，我们可以为任意维度的特征向量 $\mathbf{x}$ 写出一个通用的概率模型：

$$P(y = 1|\mathbf{x}) = \frac{1}{1 + e^{-\mathbf{w} \cdot \mathbf{x}}}$$

其中 $\mathbf{w}$ 是一个权重向量。

由于我们有两个类别，且它们的概率之和为 1，我们有：

$$P(y = 0|\mathbf{x}) = \frac{e^{-\mathbf{w} \cdot \mathbf{x}}}{1 + e^{-\mathbf{w} \cdot \mathbf{x}}}$$

这些概率在实践中非常有用。

对应于优势比的对数的 logit 变换：

$$\ln \frac{P(y = 1|\mathbf{x})}{P(y = 0|\mathbf{x})} = \ln \frac{P(y = 1|\mathbf{x})}{1 - P(y = 1|\mathbf{x})} = \mathbf{w} \cdot \mathbf{x}$$

也经常用于将数据拟合到一条直线或一个超平面。

#### 7.9.1 拟合权重向量

为了构建一个功能性的分类器，我们现在需要拟合权重向量 $\mathbf{w}$；最大似然法是实现这一点的经典方法。给定一个数据集 $DS = \{(1, x_{i,1}, x_{i,2}, \ldots, x_{i,n}, y_i) | i : 1..q\}$，其中包含两个类别的划分，$P(y = 1)$ 和 $N(y = 0)$，以及一个权重向量 $\mathbf{w}$，在该数据集中观察到分类的似然函数为：

$$\mathcal{L}(\mathbf{w}) = \prod_{\mathbf{x}_i \in P} P(y_i = 1|\mathbf{x}_i) \times \prod_{\mathbf{x}_i \in N} P(y_i = 0|\mathbf{x}_i),$$

$$= \prod_{\mathbf{x}_i \in P} P(y_i = 1|\mathbf{x}_i) \times \prod_{\mathbf{x}_i \in N} (1 - P(y_i = 1|\mathbf{x}_i)).$$

我们可以使用 $y_i$ 作为概率的指数来重写乘积，因为当 $\mathbf{x}_i \in N$ 时 $y_i = 0$，当 $\mathbf{x}_i \in P$ 时 $y_i = 1$：

$$\mathcal{L}(\mathbf{w}) = \prod_{\mathbf{x}_i \in P} P(y_i = 1|\mathbf{x}_i)^{y_i} \times \prod_{\mathbf{x}_i \in N} (1 - P(y_i = 1|\mathbf{x}_i))^{1-y_i},$$
$$= \prod_{(\mathbf{x}_i, y_i) \in DS} P(y_i = 1|\mathbf{x}_i)^{y_i} \times (1 - P(y_i = 1|\mathbf{x}_i))^{1-y_i}.$$

##### 最大化似然函数

我们通过最大化观察到的分类的似然函数来拟合 $\mathbf{w}$ 并训练模型：

$$\hat{\mathbf{w}} = \arg \max_{\mathbf{w}} \prod_{(\mathbf{x}_i, y_i) \in DS} P(y_i = 1|\mathbf{x}_i)^{y_i} \times (1 - P(y_i = 1|\mathbf{x}_i))^{1-y_i}.$$

为了最大化这个项，使用求和比使用乘积更方便，我们取其对数，即 **对数似然函数**：

$$\hat{\mathbf{w}} = \arg \max_{\mathbf{w}} \sum_{(\mathbf{x}_i, y_i) \in DS} y_i \ln P(y_i = 1|\mathbf{x}_i) + (1 - y_i) \ln(1 - P(y_i = 1|\mathbf{x}_i)).$$

使用逻辑函数来表示概率，我们有：

$$\hat{\mathbf{w}} = \arg \max_{\mathbf{w}} \sum_{(\mathbf{x}_i, y_i) \in DS} y_i \ln \frac{1}{1 + e^{-\mathbf{w} \cdot \mathbf{x}_i}} + (1 - y_i) \ln \frac{e^{-\mathbf{w} \cdot \mathbf{x}_i}}{1 + e^{-\mathbf{w} \cdot \mathbf{x}_i}}.$$

与使用最小均方误差的线性回归不同，这里我们拟合一条逻辑曲线，使其最大化训练集中观察到的分类——划分——的似然函数。

### 7.9.2 梯度上升...

我们可以使用梯度上升来计算对数似然函数的最大值。这种方法类似于我们在第 7.5 节看到的梯度下降；只是我们向上移动。对数似然函数的泰勒展开给出：$\ell(\mathbf{w} + \mathbf{v}) = \ell(\mathbf{w}) + \mathbf{v} \cdot \nabla \ell(\mathbf{w}) + \dots$ 当 $\mathbf{w}$ 与梯度共线时，我们有：

$$\ell(\mathbf{w} + \alpha \nabla \ell(\mathbf{w})) \approx \ell(\mathbf{w}) + \alpha \|\nabla \ell(\mathbf{w})\|^2.$$

不等式：

$$\ell(\mathbf{w}) < \ell(\mathbf{w} + \alpha \nabla \ell(\mathbf{w}))$$

使我们能够找到一个对数似然函数值递增的序列。我们使用迭代：

$$\mathbf{w}_{k+1} = \mathbf{w}_k + \alpha \nabla \ell(\mathbf{w}_k)$$

来执行此操作，直到达到最大值。

##### ...以及梯度下降

或者，我们可以尝试找到负对数似然函数（NLL）的最小值。我们将相应的函数称为 **逻辑损失**、**对数损失** 或 **二元交叉熵**。对于一个观测值，它定义为：

$$L(\hat{y}, y) = -y \ln \hat{y} - (1 - y) \ln(1 - \hat{y}),$$

其中

$$\hat{y} = \frac{1}{1 + e^{-\mathbf{w} \cdot \mathbf{x}}}.$$

然后我们将使用梯度下降来找到最优参数，如第 7.5 节所述。这就是逻辑回归在实践中的实现方式，我们最小化二元交叉熵。此外，与第 6.1.4 节不同，大多数机器学习从业者使用自然对数而不是二进制对数，并计算数据集的平均值：

$$BCELoss(\hat{\mathbf{y}}, \mathbf{y}) = -\frac{1}{q} \sum_{i=1}^{q} y_i \ln \hat{y}_i + (1 - y_i) \ln(1 - \hat{y}_i),$$

其中

$$\hat{y}_i = \frac{1}{1 + e^{-\mathbf{w} \cdot \mathbf{x}_i}}.$$

##### 计算梯度

为了计算 $\nabla_{\mathbf{w}} BCELoss(\hat{\mathbf{y}}, \mathbf{y})$ 的梯度，我们将考虑单个点 $(\mathbf{x}_i, y_i)$ 的损失：

$$L(\hat{y}_i, y_i) = -y_i \ln \hat{y}_i - (1 - y_i) \ln(1 - \hat{y}_i).$$

损失函数的梯度 $\nabla_{\mathbf{w}} L(\hat{y}, y)$ 由偏导数定义：$\frac{\partial L(\hat{y}_i, y_i)}{\partial w_j}$。

利用链式法则，我们有：

$$\frac{\partial L(\hat{y}_i, y_i)}{\partial w_j} = \frac{\mathrm{d} L(\hat{y}_i, y_i)}{\mathrm{d} \hat{y}_i} \cdot \frac{\partial \hat{y}_i}{\partial w_j}.$$

让我们分别计算等式右边的两项，首先是 $\frac{\mathrm{d} L(\hat{y}_i, y_i)}{\mathrm{d} \hat{y}_i}$，然后是 $\frac{\partial \hat{y}_i}{\partial w_j}$：

1.  损失函数对 $\hat{y}_i$ 的导数为：

$$\begin{aligned} \frac{\mathrm{d} L(\hat{y}_i, y_i)}{\mathrm{d} \hat{y}_i} &= \frac{\mathrm{d}}{\mathrm{d} \hat{y}_i} (-y_i \ln \hat{y}_i - (1 - y_i) \ln(1 - \hat{y}_i)), \\ &= -\frac{y_i}{\hat{y}_i} + \frac{1 - y_i}{1 - \hat{y}_i}, \\ &= \frac{\hat{y}_i - y_i}{\hat{y}_i (1 - \hat{y}_i)}. \end{aligned}$$

2.  对于第二项，再次使用链式法则，我们有：

$$\frac{\partial \hat{y}_i}{\partial w_j} = \frac{\mathrm{d} \hat{y}_i}{\mathrm{d} \mathbf{w} \cdot \mathbf{x}_i} \cdot \frac{\partial \mathbf{w} \cdot \mathbf{x}_i}{\partial w_j}.$$

让我们计算右边乘积的两项：

(a) 第一项是 logistic 函数的导数：

$$\left(\frac{1}{1 + e^{-x}}\right)' = \frac{e^{-x}}{(1 + e^{-x})^2}, = \frac{1}{1 + e^{-x}} \cdot \left(1 - \frac{1}{1 + e^{-x}}\right)$$

因此我们有：

$$\frac{\mathrm{d} \hat{y}_i}{\mathrm{d} \mathbf{w} \cdot \mathbf{x}_i} = \hat{y}_i \cdot (1 - \hat{y}_i),$$

这是一个有用的恒等式。

(b) $\frac{\partial \mathbf{w} \cdot \mathbf{x}_i}{\partial w_j}$ 的偏导数就是 $x_{i,j}$。

我们将这两项相乘，得到：

$$\begin{aligned} \frac{\partial \hat{y}_i}{\partial w_j} &= \frac{\mathrm{d} \hat{y}_i}{\mathrm{d} \mathbf{w} \cdot \mathbf{x}_i} \cdot \frac{\partial \mathbf{w} \cdot \mathbf{x}_i}{\partial w_j}, \\ &= \hat{y}_i \cdot (1 - \hat{y}_i) \cdot x_{i,j}. \end{aligned}$$

最后，我们可以将梯度参数重写为：

$$\frac{\partial L(\hat{y}_i, y_i)}{\partial w_j} = \frac{\mathrm{d}L(\hat{y}_i, y_i)}{\mathrm{d}\hat{y}_i} \cdot \frac{\partial \hat{y}_i}{\partial w_j},$$
$$= \frac{\hat{y}_i - y_i}{\hat{y}_i(1 - \hat{y}_i)} \cdot \hat{y}_i \cdot (1 - \hat{y}_i) \cdot x_{i,j},$$
$$= (\hat{y}_i - y_i) \cdot x_{i,j}.$$

##### 权重更新

利用梯度值，我们现在可以计算每次迭代步骤中的权重更新。与线性回归一样，我们可以使用随机方法或批量方法。对于数据集 $DS = \{(1, x_{i,1}, x_{i,2}, \dots, x_{i,n}, y_i)|i : 1..q\}$，$\mathbf{w} = (w_0, w_1, \dots, w_n)$ 的更新如下：

-   使用随机梯度下降：

$$w_{j(k+1)} = w_{j(k)} - \alpha \cdot \left( \frac{1}{1 + e^{-\mathbf{w}_k \cdot \mathbf{x}_i}} - y_i \right) \cdot x_{i,j};$$

或者对于整个 $\mathbf{w}$ 向量：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \alpha \cdot (\hat{y}_i - y_i) \cdot \mathbf{x}_i;$$

-   使用批量梯度下降：

$$w_{j(k+1)} = w_{j(k)} - \frac{\alpha}{q} \cdot \sum_{i=1}^{q} x_{i,j} \cdot \left( \frac{1}{1 + e^{-\mathbf{w}_k \cdot \mathbf{x}_i}} - y_i \right)$$

或者使用矩阵表示法：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \frac{\alpha}{q} X^\top (\hat{\mathbf{y}} - \mathbf{y}).$$

当梯度小于预定义的阈值或经过一定数量的训练周期后，我们停止下降。

### 7.10 梯度下降优化

到目前为止，在本章中，我们在拟合模型时，在更新规则中使用了恒定的学习率。这种学习率的值对最终结果有相当大的影响。较低的学习率会使下降收敛缓慢，而较高的学习率可能会越过最小值。寻找最优值的一种可能方法是在数据集的一部分上使用不同的学习率进行收敛实验。通常的做法是在 0.1 到 $10^5$ 之间改变 $\alpha$ 的值，并观察损失函数随训练周期的变化。

优化梯度下降的另一种方法是使用随训练周期变化的自适应学习率。此类优化器包括 Momentum (Qian 1999)、RMSProp (Hinton 2012)、Adam (Kingma and Ba 2014) 和 NAdam (Dozat 2016)。我们在此考察 Momentum 和 RMSProp 优化器：

#### 7.10.1 动量法

Qian (1999) 注意到，当损失曲面是一个狭长的山谷时，下降轨迹会在山脊之间振荡，使其特别缓慢。他提出重新定义更新规则，以便能够抵消振荡并实现更直接的下降。

他在更新项 $\alpha \nabla_{\mathbf{w}} L(\mathbf{w})$ 中添加了一个表示累积过去梯度的动量。新的更新项为：

$$\Delta_k = \rho \Delta_{k-1} + \alpha \nabla_{\mathbf{w}} L(\mathbf{w}_k) \text{ if } k > 0,$$

其中 $\rho$ 是动量参数，例如 0.9，初始化为：

$$\Delta_0 = \alpha \nabla_{\mathbf{w}} L(\mathbf{w}_0).$$

动量更新规则变为：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \Delta_k.$$

#### 7.10.2 RMSprop

RMSprop 从应用于损失函数的梯度下降更新规则开始，如我们在第 7.5 节中定义的：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \alpha_k \nabla L(\mathbf{w}_k),$$

但它将常数 $\alpha$ 除以梯度的平方的移动平均。

梯度的平方是一个标量，其在步骤 $k$ 的值为 $\nabla L(\mathbf{w}_k)^2$。移动平均是梯度平方和先前移动平均的加权平均值。让我们用 $ms$ 表示这个移动平均。我们有：

$$ms_k = \rho ms_{k-1} + (1 - \rho) \nabla L(\mathbf{w}_k)^2,$$

以及以下更新规则：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \frac{\alpha}{\sqrt{ms_k}} \nabla L(\mathbf{w}_k).$$

在他的幻灯片中，Hinton (2012) 使用了 $\rho$ 值为 0.9。

最后，Adam 和 NAdam 也是自适应学习率。从 RMSprop 出发，Adam 用其移动平均替换了更新规则中的梯度。NAdam 进一步修改了 Adam，并为梯度添加了动量。Adam 和 NAdam 通常比 RMSprop 表现出更好的收敛性。它们还降低了对小批量大小的敏感性。

### 7.11 使用 Scikit-Learn 编程实现逻辑回归

在本节中，我们将使用 scikit-learn 工具包将逻辑回归应用于我们的小型 *Salammbo* 数据集。我们已经在第 6.4 节中使用了 scikit-learn，并且看到其基本的数值表示是 NumPy 数组（第 5 章，*Python 数值计算*）。我们将使用 NumPy 加载和格式化数据集，拟合模型，预测类别，并使用 scikit-learn API 评估性能。

#### 7.11.1 表示数据集

表 7.1 中数据集的所有特征值都是数值型的，以 NumPy 数组格式创建 X 和 y 很直接。由于这是一个非常小的数据集，我们可以手动完成。我们只需要决定如何表示类别的约定：我们将英语分配为 0，法语分配为 1。我们使用 `np.array()` 和值列表作为参数来创建数组：

```python
import numpy as np

X = np.array(
    [[35680, 2217], [42514, 2761], [15162, 990], [35298, 2274],
     [29800, 1865], [40255, 2606], [74532, 4805], [37464, 2396],
     [31030, 1993], [24843, 1627], [36172, 2375], [39552, 2560],
     [72545, 4597], [75352, 4871], [18031, 1119], [36961, 2503],
     [43621, 2992], [15694, 1042], [36231, 2487], [29945, 2014],
     [40588, 2805], [75255, 5062], [37709, 2643], [30899, 2126],
     [25486, 1784], [37497, 2641], [40398, 2766], [74105, 5047],
     [76725, 5312], [18317, 1215]
    ])

y = np.array(
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
     1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1])
```

#### 7.11.2 数据缩放

在本章的程序中，我们将直接使用 $X$ 值。然而，一个常见的做法是缩放它们，使其范围从 0 到 1 或从 $-1$ 到 $+1$。这将大大提高梯度下降的稳定性。我们将在下一章（第 8.5.1 节）以及相应的 scikit-learn 函数中看到这些技术。

#### 7.11.3 从文件加载数据集

在大多数应用中，数据集会更大，我们必须从文件中加载它。有许多可能的格式和加载器应用程序。我们在这里给出两个示例，使用制表符分隔值 (TSV) 和 svmlight。

##### 使用 Pandas 加载 TSV 文件

在第 4.3 节中，我们已经使用了 TSV 格式和 pandas。对于我们的数据集，TSV 文件将包含三列，分别包含字符数、A 的数量和类别：

```
35680 2217 0
42514 2761 0
15162 990 0
...
36961 2503 1
43621 2992 1
15694 1042 1
...
```

我们使用以下语句将数据集加载到 pandas DataFrame 中：

```python
import pandas as pd

dataset_pd = pd.read_csv('../salammb/salammb_a_binary.tsv',
                        sep='\t',
                        names=['cnt_chars', 'cnt_a', 'class'])
```

并使用以下代码将其转换为 numpy 数组：

```python
X = dataset_pd.to_numpy()[:, :2]
y = dataset_pd.to_numpy()[:, 2]
```

##### Svmlight 格式

Svmlight 是一种较旧的格式，但仍然广泛用于分发数值数据集。每一行的结构如下：

```
<class-label> <feature-idx>:<value> <feature-idx>:<value> ...
```

对于表 7.1 中的数据集，对应的文件包含以下几行：

```
0 1:35680 2:2217
0 1:42514 2:2761
0 1:15162 2:990
...
1 1:36961 2:2503
1 1:43621 2:2992
1 1:15694 2:1042
...
```

当特征值为 0 时，我们不需要存储它。这意味着 svmlight 非常适合稀疏数据。

我们使用以下代码加载数据集：

```
from sklearn.datasets import load_svmlight_file

X, y = load_svmlight_file(file)
```

#### 7.11.4 使用 Scikit-Learn 拟合模型

一旦我们有了 NumPy 数组格式的数据集，我们就可以选择并拟合一个模型，这里使用默认参数的逻辑回归，代码如下：

```
from sklearn.linear_model import LogisticRegression

classifier = linear_model.LogisticRegression()
classifier.fit(X, y)
```

根据数据集的大小，模型训练可能需要一些时间。这里训练是瞬时完成的。拟合完成后，我们可以预测新观测值的类别：

```
classifier.predict([X[-1]])                    # 1
classifier.predict(np.array([[35680, 2217]]))  # 0
```

下一条指令将模型重新应用于整个训练集：

```
y_predicted = classifier.predict(X)
```

它预测的类别与我们在这个集合中的类别完全一致：

```
[0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1]
```

更彻底的评估会使用测试集或交叉验证。这正是我们将在第 7.12 节中做的，但首先让我们检查一下模型。

#### 7.11.5 逻辑回归模型

我们在第 7.9 节中看到，逻辑曲线对预测的概率进行建模：我们通过 `predict_proba()` 获得它们，该函数返回两个值：$P(0|\mathbf{x})$ 和 $P(1|\mathbf{x})$：

```
classifier.predict_proba([X[2]])  # [[0.9913024, 0.0086976]]
classifier.predict_proba([X[-1]]) # [[0.0180183, 0.9819817]]
```

模型本身由一个权重向量 $(w_1, w_2)$ 和一个截距 $w_0$ 组成，分别对应 `coef_` 和 `intercept_`：

```
classifier.coef_        # [[-0.03372363  0.51169867]]
```

以及

```
classifier.intercept_   # [-4.51879339e-05]
```

预测一个类别的概率就是将逻辑函数应用于点积 $\mathbf{w} \cdot \mathbf{x}$。为此，我们创建权重向量和特征向量，分别为 $\mathbf{w} = (w_0, w_1, w_2)$ 和 $\mathbf{x} = (1, x_1, x_2)$，这里以 $X[-1]$ 为例：

```
w = np.append(classifier.intercept_, classifier.coef_)
x = np.append([1.0], X[-1])
```

然后我们应用逻辑函数：

```
1/(1 + np.exp(-w @ x))  # 0.9819817031873619
```

它返回的值与 `predict_proba` 相同。

请注意，由于初始权重向量是随机初始化的，两次拟合实验的模型参数可能会有所不同。这意味着本书中展示的结果和图表在你自己的实验中肯定会略有不同。

#### 7.11.6 损失

在第 7.9.1 节中，我们看到由以下公式定义的二元交叉熵损失

> $BCELoss(\hat{\mathbf{y}}, \mathbf{y}) = -\frac{1}{q} \sum_{i=1}^{q} y_i \ln \hat{y}_i + (1 - y_i) \ln(1 - \hat{y}_i)$

使我们能够拟合模型。这可能看起来很抽象，给定一个模型和一个数据集，我们如何具体计算它呢？

在方程中，每一对 $(\hat{y}_i, y_i)$ 代表一个观测值，其中 $y_i$ 是类别，$\hat{y}_i$ 是它属于类别 1 的概率。$y_i$ 的值是 0 或 1，而 $\hat{y}_i$ 是一个介于 0 到 1 之间的数，例如：

- 第三个观测值 $X[2]$ 属于类别 0，我们有 $(\hat{y}_2, y_2) = (0.0086976, 0)$；
- 最后一个观测值 $X[-1]$ 属于类别 1，我们有 $(\hat{y}_{29}, y_{29}) = (0.9819817, 1)$。

我们将这些值代入方程，得到 $X[2]$ 和 $X[-1]$ 的损失：

$$BCELoss(\hat{y}_2, y_2) = -0 \cdot \ln(0.0086976) - (1 - 0) \cdot \ln(1 - 0.0086976),$$
$$= -\ln(0.9913024),$$
$$= 0.0087,$$
$$BCELoss(\hat{y}_{29}, y_{29}) = -1 \cdot \ln(0.9819817) - (1 - 1) \ln(1 - 0.9819817),$$
$$= -\ln(0.9819817),$$
$$= 0.0182.$$

要将此方程应用于整个数据集，我们使用以下代码提取类别 1 的概率：

```
classifier.predict_proba(X)[:, 1]
```

然后我们使用循环计算损失：

```
-np.mean(np.log([y_hat if y_obs else 1 - y_hat
                  for y_obs, y_hat in
                  zip(y, classifier.predict_proba(X)[:, 1])]))
# 0.00206177
```

scikit-learn 有一个专门的内置函数用于此目的，在常规编程中，我们可能更愿意使用它：

```
from sklearn import metrics

metrics.log_loss(y, classifier.predict_proba(X))
# 0.00206177
```

#### 7.11.7 比较交叉熵和平方误差

在第 7.3 节的线性回归算法中，我们使用了由平方误差（MSE）的和或平均值组成的损失，而在逻辑回归中，我们使用了二元交叉熵和概率对数。二元交叉熵是我们决定在第 7.9.1 节中达到最大似然的结果。

事实上，我们也可以通过预测概率与真实类别值（0 或 1）之间的距离来衡量预测损失。图 7.7 显示了这些损失相对于类别 1 的情况，并将定义为

$$BCELoss(\hat{y}) = -\log \hat{y}$$

的二元交叉熵损失（蓝色）与平方误差损失（红色）进行了比较

$$MSELoss(\hat{y}) = (1 - \hat{y})^2.$$

在我们之前的例子上计算平方误差，我们会得到：

$$MSELoss(\hat{y}_2, y_2) = (0 - 0.0086976)^2 = 7.56 \cdot 10^{-5},$$
$$MSELoss(\hat{y}_{29}, y_{29}) = (1 - 0.9819817)^2 = 3.25 \cdot 10^{-4}.$$

而且，如图所示，这将是一个糟糕的主意。应用于概率的平方误差导致真实值和预测值之间的差异要小得多。这使得梯度下降更难找到最小值。图 7.7 显示，平方误差压缩了损失范围，而负对数强烈惩罚概率误差。一个在真实类别为 1 时却预测为类别 0 的系统将获得无限的二元交叉熵损失。

尽管 Berkson (1944) 在他关于逻辑回归的论文中使用了平方误差，但我们应该避免使用这种损失，并始终优先选择交叉熵。

#### 7.11.8 多项逻辑回归

逻辑回归可以扩展到两个以上的类别。我们称之为多项分类。使用 scikit-learn，我们使用完全相同的函数。为了说明这一点，让我们从 Project Gutenberg¹ 的 *Salammbo* 德语翻译中提取统计数据，并为三种语言训练一个分类器。

¹ https://www.gutenberg.org/.

```
X_de = np.array(
    [[37599, 1771], [44565, 2116], [16156, 715], [37697, 1804],
     [29800, 1865], [42606, 2146], [78242, 3813], [40341, 1955],
     [31030, 1993], [26676, 1346], [39250, 1902], [41780, 2106],
     [72545, 4597], [79195, 3988], [19020, 928]
    ])
```

我们使用 `vstack` 将这个数组添加到 $X$ 中，并创建一个新的 $y$ 向量，其中类别 2 是德语：

```
X = np.vstack((X, X_de))
y = np.array(
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
     1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
     2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2])
```

我们创建一个新的分类器，拟合它，并使用与二元分类相同的语句预测训练集的三个类别：

```
cls_de = LogisticRegression()
cls_de.fit(X, y)
y_hat = cls_de.predict(X)
```

```
# array([2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2,
#        1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
#        2, 2, 2, 2, 0, 2, 2, 2, 0, 2, 2, 2, 0, 2, 2])
```

通过这个实验，我们看到 scikit-learn 的编程接口对于二元和多项逻辑回归是相同的。然而，它们背后的概率模型和损失并不完全相同。我们将在第 8.6 节中看到如何推广逻辑回归。

### 7.12 分类系统的评估

#### 7.12.1 准确率

这次的预测不像英语和法语那样完美。我们可以使用 scikit-learn 内置函数更精确地评估它，使用 $N$ 折交叉验证，其中 $N = 5$，首先使用准确率：分类器正确预测了多少观测值。

我们再次使用一个 scikit-learn 函数，该函数打乱数据集，将其分成 $N$ 次训练集和测试集，拟合模型并进行评估。该函数对数据进行分层，这意味着分割保持了每个类别的原始观测值百分比。每次分割使用大约 80% 的数据作为训练集，其余作为测试集。

from sklearn.model_selection import cross_val_score

scores = cross_val_score(cls_de, X, y, cv=5, scoring='accuracy')
# array([0.88888889, 0.88888889, 0.88888889, 1.,
#        0.88888889])
scores.mean()
# 0.91

#### 7.12.2 精确率与召回率

正如我们在第6.4.3节讨论的，准确率有时会具有误导性。评估分类结果的一个更好方法是报告每个类别的三个指标：召回率、精确率和F值。后者这个指标最初借鉴自图书馆学，被证明是总结系统整体有效性的通用指标。此后，它已被广泛应用于语言处理的许多其他领域。

为了说明这些指标，让我们继续留在图书馆的场景中，想象我们想要检索所有关于特定主题的文档，比如*形态学解析*。我们希望一个自动查询图书馆目录的系统能返回其中一些文档，但可能不是全部。另一方面，任何使用过目录检索的人都知道，我们会得到不相关的文档：*形态病理学*、*细胞形态学*等等。表7.3总结了文档可能落入的几种情况。

**召回率**衡量系统检索到了多少相关信息。它定义为系统检索到的相关文档数量除以图书馆中相关文档的总数：

$$\text{Recall} = \frac{|A|}{|A \cup C|}.$$

对于给定的类别，这对应于在数据集中真实属于该类别的观测值中，有多少被正确预测为属于该类别。

**精确率**是返回结果的准确度。它衡量返回的信息中有多少是实际正确的。它定义为返回的正确文档数量除以返回的文档总数。

$$\text{Precision} = \frac{|A|}{|A \cup B|}.$$

对于给定的类别，这可以解释为：在被预测为属于该类别的观测值中，有多少是正确的？

表7.3 从目录查询中返回的图书馆文档，分为相关和不相关书籍

| | 相关文档 | 不相关文档 |
|---|---|---|
| 已检索 | A | B |
| 未检索 | C | D |

召回率和精确率结合成**F值**，定义为这两个数值的调和平均数：

$$F = \frac{2}{\frac{1}{P} + \frac{1}{R}} = \frac{2PR}{P + R}.$$

*F*值是一个综合指标，反映了系统的整体性能。它不会以牺牲召回率为代价来偏重精确率，反之亦然。如果使用算术平均数，那么通过使用例如精确率为100但召回率很低的高度选择性规则，就很容易达到50%。

使用$\beta$系数，可以给精确率（$\beta > 1$）或召回率（$\beta < 1$）额外的权重：

$$F = \frac{(\beta^2 + 1)PR}{\beta^2 P + R}.$$

最后，有时也会使用**误报率**指标，它衡量被选中的不相关文档的比例。

$$\text{Fallout} = \frac{|B|}{|B \cup D|}.$$

回到我们的*Salammbô*实验和训练集上的预测，我们使用scikit-learn的分类报告打印三个类别的分数：

```
print(metrics.classification_report(y, y_hat))
```

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.81 | 0.87 | 0.84 | 15 |
| 1 | 1.00 | 1.00 | 1.00 | 15 |
| 2 | 0.86 | 0.80 | 0.83 | 15 |
| 准确率 | | | 0.89 | 45 |
| 宏平均 | 0.89 | 0.89 | 0.89 | 45 |
| 加权平均 | 0.89 | 0.89 | 0.89 | 45 |

其中宏平均是F-1分数的算术平均值。这个宏平均经常被使用，因为它用一个数字综合了分类系统的性能。

### 7.13 延伸阅读

逻辑回归和感知器是流行的分类器，此外还有其他技术，如支持向量机。选择哪一个没有简单的答案，因为它们在不同的数据集上可能有不同的性能。尽管如此，在开始分析时，我建议将逻辑回归作为基线，尽管这并不排除其他方法。

监督机器学习是一个庞大且不断发展的领域。在本章中，我们省略了许多细节和技术。Hastie等人（2009）、Saporta（2011）、Murphy（2022）、James等人（2021）和Goodfellow等人（2016）是关于分类和统计学习的数学参考文献，可以补充本章内容。Grus（2019）是一本关于如何在Python中实现机器学习算法的教学性描述。

梯度下降是拟合机器学习模型的核心算法。它有许多变体和优化方法。我们在本章中探讨了其中一些。Ruder（2017）对最流行的算法以及实用的优化策略进行了非常好的概述。

我们使用回归来介绍线性分类技术。这个拟合直线的过程有一个有些神秘的名字。它源于Galton（1886），他模拟了身高从父母到子女的遗传。他收集了一个包含子女和父母身高的数据集，并观察到高于平均身高的父母往往有比他们矮的子女，而较矮的父母往往有比他们高的子女。Galton称此为*向平庸回归*。

字符统计，如第7.1节所述，构成了语言检测的基础。然而，检测算法通常考虑一种语言所有字符的计数，而不是单个字符。这些算法也常常扩展到两个和三个字符的序列。紧凑语言检测器v3（CLD3）²是一个现代语言检测器的例子，它使用一个简单的单隐藏层前馈神经网络。我们将在第11章*稠密向量表示*中看到它的实现。

² https://github.com/google/cld3.

## 第8章 神经网络

神经网络构成了最后一类数值分类器，与我们之前看到的其他技术相比，具有更灵活和可扩展的架构。通常，神经网络由层组成，每层包含一组节点，即神经元。输入层对应于输入特征，每个特征由一个节点表示，输出层产生分类结果。

除了这个简单的轮廓，在实践中构建和配置神经网络有无数种方法。在本章中，我们将专注于最简单的架构，**前馈**，它由一系列层组成。在给定层中，每个节点从前一层的所有节点接收信息，处理该信息，并将其传递给下一层的所有节点；见图8.1。

多年来，神经网络已成为最高效的机器学习设备之一。在本章中，我们将描述如何将感知器和逻辑回归重新表述为神经网络，然后看看如何用多层扩展网络。在接下来的章节中，我们将介绍其他类型的神经网络。

### 8.1 表示与符号

神经网络的结构最初受到大脑及其组成部分——神经细胞的启发。该领域的文献经常使用生物学术语来描述网络组件：神经元之间的连接被称为突触，两个节点之间流动的信息（一个标量数）乘以一个称为突触权重的权重。

![](img/39cfff310d50245d61f3d39d37c665c1_220_0.png)

图8.1 神经网络概览

然而，用矩阵和以下数学符号表示网络更容易：

- 与前面的章节一样，让我们用$\mathbf{x}$表示代表一个观测值的输入向量；
- 让我们用$a_i^{(j)}$表示第$(j)$层的一个节点。例如，在图8.1中，第一个隐藏层由四个节点组成：$a_1^{(1)}$、$a_2^{(1)}$、$a_3^{(1)}$和$a_4^{(1)}$；隐藏层的节点形成一个向量，我们记为$\mathbf{a}^{(j)}$，例如$\mathbf{a}^{(1)}$；
- 让我们用$\mathbf{w}_i^{(j)}$表示节点$a_i^{(j)}$处传入突触的权重向量。例如，$a_2^{(1)}$有三个传入连接，其权重由$\mathbf{w}_2^{(1)}$表示；
- 给定一个层$(j)$，我们可以将所有传入权重存储在一个矩阵中，我们称之为$W^{(j)}$。该矩阵的行数与该层中的隐藏节点数相同。在图8.1的情况下，我们将$\mathbf{w}_1^{(1)}$、$\mathbf{w}_2^{(1)}$、$\mathbf{w}_3^{(1)}$和$\mathbf{w}_4^{(1)}$向量作为矩阵的行堆叠起来；
- 这些矩阵的大小对于第一个隐藏层$W^{(1)}$将是$4 \times 3$，对于第二个隐藏层$W^{(2)}$将是$2 \times 4$，最后对于第三层$W^{(3)}$将是$1 \times 2$。

### 8.2 前馈计算

在给定层中，神经元执行的计算有两个主要步骤：

1.  组合来自前一层神经元的信息；这通过突触权重的点积简单完成。在图8.1中，在节点

### 8.2 前馈计算

**图 8.2** reLU 函数

![](img/39cfff310d50245d61f3d39d37c665c1_221_0.png)

$a_1^{(1)}$，其线性组合为：$\mathbf{w}_1^{(1)} \cdot \mathbf{x}$。我们通过将矩阵 $W^{(1)}$ 乘以 $\mathbf{x}$ 来计算所有节点 $a_i^{(1)}$ 的输入值：

$W^{(1)}\mathbf{x}$。

在大多数网络中，我们还有一个截距或偏置。我们通过一个向量来实现它，并将其加到乘积上：

$W^{(1)}\mathbf{x} + \mathbf{b}^{(1)}$。

这个偏置在图 8.1 中没有表示；

2.  将得到的数字（一个向量）传递给一个**激活函数**。这产生了神经元的输出。对于第一层，我们有：

$\text{activation}^{(1)}(W^{(1)}\mathbf{x} + \mathbf{b}^{(1)})$。

得到 $\mathbf{a}^{(1)}$ 向量；

最常用的四种激活函数是：我们已经见过的 Heaviside 函数、logistic 函数、双曲正切函数，以及修正线性单元（reLU）函数（图 8.2），其中：

$reLU(x) = \max(0, x)$。

我们将激活函数应用于向量的所有坐标。我们也说我们将函数映射到向量上。

3.  对于第 $i$ 个隐藏层，我们应用与输入和第一层之间相同的计算，我们有如下关系：

$\text{activation}^{(i)}(W^{(i)}\mathbf{a}^{(i-1)} + \mathbf{b}^{(i)}) = \mathbf{a}^{(i)}$。

构成网络的权重矩阵 $W^{(j)}$ 和偏置向量 $\mathbf{b}^{(j)}$ 是可训练的参数，我们使用数据集来拟合它们；参见第 8.2.2 节。

![](img/39cfff310d50245d61f3d39d37c665c1_222_0.png)

图 8.3 感知器的神经网络表示

![](img/39cfff310d50245d61f3d39d37c665c1_222_1.png)

图 8.4 逻辑回归的神经网络表示

#### 8.2.1 感知器与逻辑回归

第 7.8 节中的感知器是神经网络最简单的形式。它只有一个层，其中的激活函数是 Heaviside 函数。图 8.3 展示了它的图形表示。

我们也可以将第 7.9 节中的逻辑回归重新表述为一个神经网络。它也只有一个层，其中的激活函数是 logistic 函数；参见图 8.4。

#### 8.2.2 隐藏层

从上面的例子中，我们可以通过在输入特征和连接到输出的层之间添加层来构建更复杂网络。一个常见的设计是在隐藏层中使用 reLU 函数，除了最后一层，我们使用 logistic 函数；参见图 8.5。

![](img/39cfff310d50245d61f3d39d37c665c1_223_0.png)

图 8.5 具有隐藏层和两种激活函数（reLU 和 logistic 回归）的网络

训练神经网络模型与我们为感知器或逻辑回归所看到的过程相同。给定一个网络拓扑结构和激活函数，我们将一个训练算法应用于数据集，以找到（拟合）最优的突触权重，即网络的权重矩阵和偏置向量：$W^{(l)}$ 和 $\mathbf{b}^{(l)}$。为此，训练算法使用**反向传播**：一种从最后一层开始，迭代计算误差梯度，并逐层反向传播，直到到达第一层的技术。然后，第 7.5 节中的更新规则将使我们能够调整权重和偏置。

### 8.3 反向传播

#### 8.3.1 概述

反向传播是一个相对复杂的数学主题。在本书中，我们只给出一个概要。我们将使用图 8.5 以及文本来举例说明，其中我们将忽略偏置。在一个前馈网络中，对于第一层，我们有：

$f^{(1)}(W^{(1)}\mathbf{x})$

其中 $f^{(1)}$ 是第 1 层的激活函数。对于第二层：

$f^{(2)}(W^{(2)} f^{(1)}(W^{(1)}\mathbf{x}))$

直到我们到达第 $L$ 层（最后一层），并输出预测：

$$\hat{y} = f^{(L)}(W^{(L)} \dots f^{(2)}(W^{(2)} f^{(1)}(W^{(1)}\mathbf{x})) \dots).$$

对于图 8.5 中的例子，使用两个线性激活（即无激活）和一个最终的 logistic 函数，我们有：

$$\hat{y} = f^{(3)}(W^{(3)} W^{(2)} W^{(1)}\mathbf{x}),$$

其中 $f^{(3)}(x)$ 是 logistic 函数。

与线性回归一样，我们将使用一个损失函数来衡量网络的质量，我们将尝试最小化预测值与观测值之间的差异：$Loss(\hat{y}, y)$。

#### 8.3.2 朴素梯度下降

与第 7.5 节一样，为了拟合矩阵，我们可以计算关于所有权重的偏导数，即梯度，并应用梯度下降算法，直到找到最小损失。计算所有网络矩阵的乘积，并将 $w_{ij}^{(l)}$ 系数展平为一个单一向量 $\mathbf{w}$，我们将在下降的第 $k$ 步得到以下递推关系：

$$\mathbf{w}_{k+1} = \mathbf{w}_k - \alpha_k \nabla Loss(\mathbf{w}_k).$$

这个关系给出了一个权重更新规则，使我们能够拟合网络。然而，尽管理论上可行，但在实践中应用这种技术将很困难，因为现代神经网络有时有数十亿个参数。

回到图 8.5 中的例子，使用 logistic 损失，即二元交叉熵（第 7.9 节），梯度坐标将是：

$$\frac{\partial Loss(\mathbf{w})}{\partial w_{ij}^{(l)}} = \frac{\partial (-y \ln \hat{y} - (1-y) \ln(1-\hat{y}))}{\partial w_{ij}^{(l)}} = \frac{\partial (-y \ln f^{(3)}(W^{(3)} W^{(2)} W^{(1)}\mathbf{x}) - (1-y) \ln(1-f^{(3)}(W^{(3)} W^{(2)} W^{(1)}\mathbf{x})))}{\partial w_{ij}^{(l)}},$$

对于所有权重 $w_{ij}^{(l)}$。这个表达式的完整计算留给读者作为练习。同样，这将产生一个更新规则来拟合我们的权重参数，即使这种方法在实际情况下是不切实际的。

#### 8.3.3 分解计算

我们不是一次性计算整个网络的梯度，而是将问题分解，逐层计算。为此，我们将遵循 Le Cun (1987) 的方法，分两步进行：

1.  我们将首先考虑输入和隐藏层中的值，分别是激活前后的 $\mathbf{z}^{(l)}$ 和 $\mathbf{a}^{(l)}$，其中等式 $\mathbf{a}^{(l)} = f^{(l)}(\mathbf{z}^{(l)})$ 成立。从关于这些输入和隐藏节点的梯度开始更容易，因为 $\mathbf{a}^{(l)}$ 中的参数数量远少于 $W^{(l)}$ 中的权重数量。
2.  然后，我们将看到这些梯度可以作为中间步骤来计算关于权重的梯度。

为了方便起见，我们将用 $\mathbf{a}^{(L)}$ 表示变量 $\hat{y}$，以便更容易迭代。我们有：

$$\begin{aligned}
\hat{y} &= \mathbf{a}^{(L)}, \\
&= f^{(L)}(\mathbf{z}^{(L)}), \\
&= f^{(L)}(W^{(L)}\mathbf{a}^{(L-1)})
\end{aligned}$$

此时，区分行向量和列向量（第 5.5.8 节）很重要。在这里，我们将输入向量 $\mathbf{x}$ 和隐藏层中的值 $\mathbf{z}^{(l)}$ 和 $\mathbf{a}^{(l)}$ 都表示为列向量：

$$\mathbf{x} = \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{bmatrix}, \mathbf{z}^{(l)} = \begin{bmatrix} z_1^{(l)} \\ z_2^{(l)} \\ \vdots \\ z_{I^{(l)}}^{(l)} \end{bmatrix}, \text{ and } \mathbf{a}^{(l)} = \begin{bmatrix} a_1^{(l)} \\ a_2^{(l)} \\ \vdots \\ a_{I^{(l)}}^{(l)} \end{bmatrix}.$$

它们的转置将是行向量：

$$\begin{aligned}
\mathbf{x}^\top &= [x_1, x_2, \dots, x_n], \\
\mathbf{z}^{(l)\top} &= [z_1^{(l)}, z_2^{(l)}, \dots, z_{I^{(l)}}^{(l)}], \text{ and} \\
\mathbf{a}^{(l)\top} &= [a_1^{(l)}, a_2^{(l)}, \dots, a_{I^{(l)}}^{(l)}].
\end{aligned}$$

但请记住，行向量和列向量都是矩阵（参见第 5.5.8 节）。

#### 8.3.4 关于输入的梯度

正如我们所说，我们将从输出开始，向后移动到输入。让我们首先考虑最后一个隐藏层，并计算偏导数损失函数 $Loss(\hat{y}, y)$ 对 $z_i^{(L)}$ 的偏导数。利用链式法则，我们有：

$$\frac{\partial Loss(\mathbf{a}^{(L)}, y)}{\partial z_i^{(L)}} = \frac{\partial Loss(\mathbf{a}^{(L)}, y)}{\partial \mathbf{a}^{(L)}} \frac{\partial \mathbf{a}^{(L)}}{\partial z_i^{(L)}},$$
$$= \frac{\partial Loss(\mathbf{a}^{(L)}, y)}{\partial \mathbf{a}^{(L)}} f^{(L)\prime}(z_i^{(L)}).$$

计算所有偏导数，我们得到损失函数对 $\mathbf{z}^{(L)}$ 的梯度：

$$\nabla_{\mathbf{z}^{(L)}} Loss(\mathbf{a}^{(L)}, y) = \frac{\partial Loss(\mathbf{a}^{(L)}, y)}{\partial \mathbf{z}^{(L)}},$$
$$= \frac{\partial Loss(\mathbf{a}^{(L)}, y)}{\partial \mathbf{a}^{(L)}} \odot f^{(L)\prime}(\mathbf{z}^{(L)}),$$
$$= \nabla_{\mathbf{a}^{(L)}} Loss(\mathbf{a}^{(L)}, y) \odot f^{(L)\prime}(\mathbf{z}^{(L)}).$$

其中 $\odot$ 表示逐元素乘积，也称为哈达玛积。

向后退一步，我们通过以下等式将前两个隐藏层联系起来：

$$\mathbf{z}^{(L)} = W^{(L)} f^{(L-1)}(\mathbf{z}^{(L-1)}),$$

其中 $\mathbf{z}^{(L)}$ 的每个坐标 $z_i^{(L)}$ 都是一个标量函数，我们可以计算其对 $\mathbf{z}^{(L-1)}$ 的梯度：

$$\nabla_{\mathbf{z}^{(L-1)}} z_i^{(L)} = \frac{\partial z_i^{(L)}}{\partial \mathbf{z}^{(L-1)}}.$$

如果 $I^{(L)}$ 是第 $L$ 层的隐藏节点数，那么我们总共有 $I^{(L)}$ 个梯度。这些梯度是向量，我们可以将它们排列成一个矩阵，称为 *雅可比矩阵*。按照惯例，梯度对应于矩阵的行，每个单元格 $m_{ij}$ 的值为 $\frac{\partial z_i^{(L)}}{\partial z_j^{(L-1)}}$：

$$J_{\mathbf{z}^{(L-1)}}(\mathbf{z}^{(L)}) = \frac{\partial \mathbf{z}^{(L)}}{\partial \mathbf{z}^{(L-1)}} = \begin{bmatrix} \nabla_{\mathbf{z}^{(L-1)}} z_1^{(L)} \ \nabla_{\mathbf{z}^{(L-1)}} z_2^{(L)} \ \vdots \ \nabla_{\mathbf{z}^{(L-1)}} z_{I^{(L)}}^{(L)} \end{bmatrix} = \begin{bmatrix} \frac{\partial z_1^{(L)}}{\partial \mathbf{z}^{(L-1)}} \ \frac{\partial z_2^{(L)}}{\partial \mathbf{z}^{(L-1)}} \ \vdots \ \frac{\partial z_{I^{(L)}}^{(L)}}{\partial \mathbf{z}^{(L-1)}} \end{bmatrix}$$
$$= \begin{bmatrix} \frac{\partial z_1^{(L)}}{\partial z_1^{(L-1)}} & \frac{\partial z_1^{(L)}}{\partial z_2^{(L-1)}} & \cdots & \frac{\partial z_1^{(L)}}{\partial z_{l^{(L-1)}}^{(L-1)}} \ \frac{\partial z_2^{(L)}}{\partial z_1^{(L-1)}} & \frac{\partial z_2^{(L)}}{\partial z_2^{(L-1)}} & \cdots & \frac{\partial z_2^{(L)}}{\partial z_{l^{(L-1)}}^{(L-1)}} \ \vdots & \vdots & \ddots & \vdots \ \frac{\partial z_{l^{(L)}}^{(L)}}{\partial z_1^{(L-1)}} & \frac{\partial z_{l^{(L)}}^{(L)}}{\partial z_2^{(L-1)}} & \cdots & \frac{\partial z_{l^{(L)}}^{(L)}}{\partial z_{l^{(L-1)}}^{(L-1)}} \end{bmatrix}.$$

现在让我们计算第 $L$ 层的 $\mathbf{z}$ 向量对前一层变量 $z_j^{L-1}$ 的导数。它对应于索引为 $j$ 的列中的值：

$$\frac{\partial \mathbf{z}^{(L)}}{\partial z_j^{(L-1)}} = \frac{\partial W^{(L)} f^{(L-1)}(\mathbf{z}^{(L-1)})}{\partial z_j^{(L-1)}},$$
$$= f^{(L-1)\prime}(z_j^{(L-1)}) \begin{bmatrix} w_{1,j}^{(L)} \ w_{2,j}^{(L)} \ \vdots \ w_{l^{(L)},j}^{(L)} \end{bmatrix}.$$

考虑所有列并对所有 $z_j^{(L-1)}$ 变量计算偏导数，我们可以构建完整的雅可比矩阵：
$$\nabla_{\mathbf{z}^{(L-1)}} \mathbf{z}^{(L)} = f^{(L-1)\prime}(\mathbf{z}^{(L-1)})^\top \odot W^{(L)}.$$

通过哈达玛积，我们将行向量 $f^{(L-1)\prime}(\mathbf{z}^{(L-1)})^\top$ 的每个元素与 $W^{(L)}$ 中相应索引的列相乘。

我们可以证明这个关系适用于网络中任何一对相邻层 $l$ 和 $l-1$：
$$\nabla_{\mathbf{z}^{(l-1)}} \mathbf{z}^{(l)} = f^{(l-1)\prime}(\mathbf{z}^{(l-1)})^\top \odot W^{(l)}.$$

我们现在可以使用复合函数的链式法则，通过计算对隐藏单元的中间梯度的乘积来计算 $\nabla_{\mathbf{x}} Loss(y, \hat{y})$：
$$\nabla_{\mathbf{x}} Loss(\hat{y}, y) = \nabla_{\mathbf{x}} Loss(f^{(L)}(W^{(L)} \dots f^{(2)}(W^{(2)} f^{(1)}(W^{(1)} \mathbf{x})) \dots), y),$$
$$= \frac{\partial Loss(\hat{y}, y)}{\partial \mathbf{z}^{(L)}} \frac{\partial \mathbf{z}^{(L)}}{\partial \mathbf{z}^{(L-1)}} \frac{\partial \mathbf{z}^{(L-1)}}{\partial \mathbf{z}^{(L-2)}} \dots \frac{\partial \mathbf{z}^{(2)}}{\partial \mathbf{z}^{(1)}} \frac{\partial \mathbf{z}^{(1)}}{\partial \mathbf{x}},$$
$$= \nabla_{\mathbf{a}^{(L)}} Loss(\mathbf{a}^{(L)}, y) \odot f^{(L)\prime}(\mathbf{z}^{(L)}) f^{(L-1)\prime}(\mathbf{z}^{(L-1)})^\top$$
$$\odot W^{(L)} \dots f^{(1)\prime}(\mathbf{z}^{(1)})^\top \odot W^{(2)} W^{(1)}.$$

更一般地，对于索引为 $l$ 的隐藏层，我们有：

$$\nabla_{\mathbf{z}^{(l)}} Loss(\hat{y}, y) = \nabla_{\mathbf{z}^{(l)}} Loss(f^{(L)}(W^{(L)} \dots f^{(l+2)}(W^{(l+2)} f^{(l+1)} \times (W^{(l+1)} \mathbf{z}^{(l)})) \dots), y),$$
$$= \nabla_{\mathbf{a}^{(L)}} Loss(\mathbf{a}^{(L)}, y) \odot f^{(L)\prime}(\mathbf{z}^{(L)}) f^{(L-1)\prime}(\mathbf{z}^{(L-1)})^\top \odot W^{(L)} \dots f^{(l)\prime}(\mathbf{z}^{(l)})^\top \odot W^{(l+1)},$$
$$= \nabla_{\mathbf{z}^{(l+1)}} Loss(\hat{y}, y) f^{(l)\prime}(\mathbf{z}^{(l)})^\top \odot W^{(l+1)}.$$

最后一项表明，我们可以递归地计算，即**反向传播**，从输出层直到输入层的对隐藏值的梯度。注意，$\nabla_{\mathbf{z}^{(l)}} Loss(\hat{y}, y)$ 有时记为 $\delta^{(l)}$。

使用图 8.5 中的例子，两个线性激活函数代替 ReLU，$f^{(1)}$ 和 $f^{(2)}$，一个最终的逻辑函数 $f^{(3)}$，以及一个逻辑损失，我们有 $f^{(1)\prime} = f^{(2)\prime} = 1$，$f^{(3)\prime} = f^{(3)}(1 - f^{(3)})$，以及 $\frac{dL(\hat{y}, y)}{d\hat{y}} = \frac{\hat{y}-y}{\hat{y}(1-\hat{y})}$（见第 7.9.1 节）。

损失函数对 $\mathbf{x}$ 的梯度是：

$$\nabla_{\mathbf{x}} Loss(\hat{y}, y) = -\frac{\partial(y \ln \hat{y} + (1-y) \ln(1-\hat{y}))}{\partial \mathbf{x}},$$
$$= \nabla_{\hat{y}} Loss(\hat{y}, y) \hat{y}^\prime W^{(3)} W^{(2)} W^{(1)},$$
$$= \frac{\hat{y}-y}{\hat{y}(1-\hat{y})} \hat{y}(1 - \hat{y}) W^{(3)} W^{(2)} W^{(1)},$$
$$= (\hat{y} - y) W^{(3)} W^{(2)} W^{(1)},$$
$$= (f^{(3)}(W^{(3)} W^{(2)} W^{(1)} \mathbf{x}) - y) W^{(3)} W^{(2)} W^{(1)}.$$

#### 8.3.5 对权重的梯度

现在我们已经有了对输入层和隐藏层的梯度，让我们定义反向传播算法，其中我们计算对 $W^{(l)}$ 的梯度，$l$ 是任意层的索引。根据链式法则，对于最后一层 $L$，我们有：

$$\nabla_{W^{(L)}} Loss(\hat{y}, y) = \frac{\partial Loss(\hat{y}, y)}{\partial \mathbf{z}^{(L)}} \frac{\partial \mathbf{z}^{(L)}}{\partial W^{(L)}}$$

以及

$$\mathbf{z}^{(L)} = W^{(L)} f^{(L-1)}(\mathbf{z}^{(L-1)}),$$
$$= W^{(L)} \mathbf{a}^{(L-1)}.$$

$\mathbf{z}^{(L)}$ 对 $W^{(L)}$ 的偏导数简单地由 $\mathbf{a}^{(L-1)}$ 的转置组成。那么，我们有：

$$\frac{\partial \mathbf{z}^{(L)}}{\partial W^{(L)}} = \mathbf{a}^{(L-1)\top}.$$

我们现在可以计算损失函数对 $W^{(L)}$ 的梯度：

$$\nabla_{W^{(L)}} Loss(\hat{y}, y) = \nabla_{\mathbf{a}^{(L)}} Loss(\mathbf{a}^{(L)}, y) f^{(L)\prime}(\mathbf{z}^{(L)})\mathbf{a}^{(L-1)\top},$$

这使我们能够使用在前向传播中存储的 $\mathbf{a}^{(L-1)}$、$\mathbf{a}^{(L)}$ 和 $\mathbf{z}^{(L)}$ 值，对最后一层的所有权重应用更新规则。

使用图 8.5 中的例子，这对应于：

$$\begin{aligned} \nabla_{W^{(3)}} Loss(\hat{y}, y) &= -\frac{\partial(y \ln \hat{y} + (1-y) \ln(1-\hat{y}))}{\partial W^{(3)}}, \ &= \nabla_{\mathbf{a}^{(3)}} Loss(\mathbf{a}^{(3)}, y) f^{(3)\prime}(\mathbf{z}^{(3)})\mathbf{a}^{(2)\top}, \ &= (\hat{y} - y)\mathbf{a}^{(2)\top}, \ &= (f^{(3)}(W^{(3)} W^{(2)} W^{(1)} \mathbf{x}) - y)(W^{(2)} W^{(1)} \mathbf{x})^{\top}. \end{aligned}$$

回到一般情况，我们现在可以对任意 $l$ 使用链式法则向后进行：

$$\nabla_{W^{(l)}} Loss(\hat{y}, y) = \frac{\partial Loss(\hat{y}, y)}{\partial \mathbf{z}^{(l)}} \frac{\partial \mathbf{z}^{(l)}}{\partial W^{(l)}}$$

其中

$$\mathbf{z}^{(l)} = W^{(l)}\mathbf{a}^{(l-1)}$$

以及

$$\frac{\partial \mathbf{z}^{(l)}}{\partial W^{(l)}} = \mathbf{a}^{(l-1)\top}.$$

最后，我们有

$$\nabla_{W^{(l)}} Loss(\hat{y}, y) = \nabla_{\mathbf{z}^{(l)}} Loss(\hat{y}, y)\mathbf{a}^{(l-1)\top}.$$

这给出了索引为 $l$ 的权重的梯度值。这个梯度使我们能够对权重矩阵应用更新规则。

### 8.4 将神经网络应用于数据集

在实际情况下，我们将把网络应用于数据集或小批量。正如我们在第 7.4 和 7.11.1 节中看到的，数据集按行排列，每行是一个观测值。在我们第 8.2 节的前馈计算描述中，我们将输入 $\mathbf{x}$ 表示为一个列向量（一个单列矩阵）。转换输入以适应数据集格式很简单。我们只需转置矩阵乘积：

$$(W\mathbf{x})^\top = \mathbf{x}^\top W^\top,$$
$$= \hat{\mathbf{y}}.$$

$\mathbf{x}^\top$ 现在是一个单行矩阵，我们可以通过垂直堆叠所有输入行，将乘积应用于整个 $X$ 数据集。该乘积产生预测输出：

$$X W^\top = \hat{\mathbf{y}}.$$

将其扩展到具有 $L$ 层的网络，并忽略偏置项，我们有：

$$f^{(L)}(W^{(L)} \dots f^{(2)}(W^{(2)} f^{(1)}(W^{(1)}\mathbf{x})) \dots)^\top$$
$$= f^{(L)}(\dots f^{(2)}(f^{(1)}(\mathbf{x}^\top W^{(1)\top}) W^{(2)\top}) \dots W^{(L)\top}),$$
$$= \hat{\mathbf{y}},$$

对于整个 $X$ 数据集：

$$f^{(L)}(\dots f^{(2)}(f^{(1)}(X W^{(1)\top}) W^{(2)\top}) \dots W^{(L)\top}) = \hat{\mathbf{y}}.$$

对于图 8.5 中的示例，这得出：

$$f^{(3)}(X W^{(1)\top} W^{(2)\top} W^{(3)\top}) = \hat{\mathbf{y}},$$

其中 $f^{(3)}(x)$ 是逻辑函数。

### 8.5 编程实现神经网络

我们现在将把学到的概念应用于 *Salammbô* 数据集。对于这个编程部分，我们将从 Keras (Chollet 2021) 开始，因为它与 scikit-learn 的过渡很平滑，然后在本书的其余部分使用 PyTorch (Paszke et al. 2019)。两者都是全面的神经网络算法库。Keras 实际上是建立在 Tensorflow (Abadi et al. 2016)、PyTorch 或 JAX 之上的高级编程接口。

在拟合模型之前，我们将对数据进行归一化。这部分对 Keras 和 PyTorch 是通用的。然后，我们将使用两个库构建相同的网络，以便比较它们的编程接口。

#### 8.5.1 数据表示与预处理

我们使用与第 7.11.1 节相同的结构，将 *Salammbô* 数据集 $X$ 和 $y$ 存储在 NumPy 数组中。Keras 和 PyTorch 中的算法对特征间数值范围的差异相当敏感。在拟合模型之前，一个常见的做法是标准化列，这里是每个字符的计数，方法是从计数中减去均值并除以标准差：

$$x_{i,j_{std}} = \frac{x_{i,j} - \bar{x}_{.,j}}{\sigma_{x_{.,j}}}$$

对于字母 A，即 $X$ 矩阵的第二列，我们使用以下两条语句计算计数的均值和标准差：

```
mean = np.mean(X[:,1])
std = np.std(X[:,1])
```

结果分别为 2716.5 和 1236.21。应用标准化会将 $x_{15,1}$ 的值 2503 替换为 $-0.1727$。

*Salammbô* 的各章长度不同：最长的章节是最短章节的五倍。为了缓解计数差异，我们也可以在标准化之前对行进行归一化，即通过将章节向量除以其范数来实现。结果，所有章节行将具有单位范数：

$$x_{i,j_{norm}} = \frac{x_{i,j}}{\sqrt{\sum_{k=0}^{n-1} x_{i,k}^2}}$$

我们不再自己计算均值和标准差，而是依赖 scikit-learn 及其内置类 `Normalizer` 和 `StandardScaler` 来归一化和标准化数组。这些类有两个主要方法：`fit()` 和 `transform()`。我们首先使用 `fit()` 来确定归一化或标准化的参数，然后使用 `transform()` 将它们应用于数据集。我们通常只使用一次 `fit()`，并根据需要多次使用 `transform()` 来标准化数据。

我们可以在 `fit_transform()` 序列中组合 `fit()` 和 `transform()`：

```
from sklearn.preprocessing import StandardScaler, Normalizer

X_norm = Normalizer().fit_transform(X)
X_scaled = StandardScaler().fit_transform(X_norm)
```

#### 8.5.2 Keras

##### 构建网络

使用 Keras 构建前馈网络很容易。我们只需要用层来描述其结构。全连接节点对应于 `Dense` 层，我们将使用 `Sequential` 类来组装它们。为了实现逻辑回归，我们使用一个 `Sequential` 模型，其中包含一个 `Dense()` 层。在 `Dense()` 对象中，我们指定输出维度作为第一个参数，1，表示英语 (0) 或法语 (1)，然后使用命名参数指定激活函数，一个 sigmoid，`activation='sigmoid'`。为了获得可重现的模型，我们还设置了随机种子。创建我们的网络就是这么简单：

```
import numpy as np
import keras_core as keras

np.random.seed(0)
model = keras.Sequential([
    keras.layers.Dense(1, activation='sigmoid')
])
```

##### 设置梯度下降参数

在训练模型之前，我们需要指定损失函数（要最小化的量）和计算权重的算法。我们通过 `compile()` 方法和两个参数来完成：`loss` 和 `optimizer`，其中我们分别使用 `binary_crossentropy` 用于逻辑回归，`sgd` 用于随机梯度下降。拟合过程将报告每个 epoch 的损失。我们还通过 `metrics` 参数告诉它报告准确率。

```
model.compile(loss='binary_crossentropy',
              optimizer='sgd',
              metrics=['accuracy'])
```

优化器通常对下降结果有很大影响。Keras 支持最常见的算法，如 `RMSprop`、`rmsprop` 或 `Adam`、`adam`，我们在第 7.10 节中描述过。在这里，它们将产生与 `sgd` 相同的结果。

##### 训练模型

模型编译后，我们使用 `fit()` 方法训练它，其中我们传入缩放后的数据集、epoch 数和批量大小。对于批量梯度下降，`batch_size` 将设置为数据集的大小。这里我们应用随机下降，并将 `batch_size` 设置为 1。在大多数应用中，我们会使用小批量（第 7.5 节），其中批量大小应具有更高的值，例如 8、16、32 或 64。

```
history = model.fit(X_scaled, y, epochs=20, batch_size=1)
```

返回的变量 history.history 是一个包含两个键的字典：损失和准确率。我们使用以下语句绘制损失：

```
import matplotlib.pyplot as plt

plt.scatter(range(len(history.history['loss'])),
            history.history['loss'], c='b', marker='x')
plt.title('Loss')
plt.xlabel('Epochs')
plt.ylabel('BCE')
plt.show()
```

我们只需将 loss 替换为 accuracy 即可绘制准确率（图 8.6）。
我们可以看到，对于如此小的数据集，损失稳步下降，准确率立即达到 1。一个更现实的实验会使用验证数据。我们会在拟合代码中包含它们，使用以下参数：

```
history = model.fit(X_train, y_train,
                    epochs=20,
                    batch_size=1,
                    validation_data=(X_val, y_val))
```

并且我们会绘制 val_loss 和 val_accuracy。

##### 预测类别

训练完成后，我们可以使用 predict() 方法将模型应用于数据集，这里再次应用于训练集。

```
y_pred_proba = model.predict(X_scaled)
```

它返回类别 1 的概率：

```
array([[0.00461974],
       [0.14686179],
       [0.21391678],
       ...
       [0.98046577],
       [0.5141997 ]], dtype=float32)
```

当概率大于 0.5 的阈值时，我们预测类别为 1，小于时预测为 0：

```
def predict_class(y_pred_proba):
    y_pred = np.zeros(y_pred_proba.shape[0])
    for i in range(y_pred_proba.shape[0]):
        if y_pred_proba[i][0] >= 0.5:
            y_pred[i] = 1
    return y_pred
```

![](img/39cfff310d50245d61f3d39d37c665c1_234_0.png)

![](img/39cfff310d50245d61f3d39d37c665c1_234_1.png)

图 8.6 训练损失和准确率随 epoch 的变化

在这个小例子中，我们在同一个数据集上训练和应用模型，达到了 100% 的准确率。

```
predict_class(y_pred_proba)
# array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0., ...
#        ... 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.])
```

我们也可以使用 Keras 的 `evaluate()` 评估模型，并报告二元交叉熵和准确率：

```
# evaluate the model
scores = model.evaluate(X_scaled, y)
# [0.13300223648548126, 1.0]
```

请记住，如果您在自己的机器上运行此程序，由于初始化是随机的，图形将会不同。

##### 模型参数

模型参数包括矩阵权重（这里是一个列向量）和偏置，我们通过 `model.get_weights()` 获得。由于输入有两个参数，字母数量和 A 的数量，我们的向量有两个坐标。偏置只有一个坐标：

```
>>> model.get_weights()

[array([[-0.7931856],
       [ 1.1318369]], dtype=float32),
 array([0.00644173], dtype=float32)]
```

##### 添加隐藏层

到目前为止，我们只使用了一层。如果我们想添加隐藏层，例如插入一个包含五个节点的层，我们只需在传递给 `Sequential` 类的列表中声明它们。如第 8.2.2 节所述，中间层应使用 `relu` 激活函数。我们不需要指定中间层的输入大小；Keras 会自动推断：

```
model = keras.Sequential([
    layers.Dense(5, activation='relu'),
    layers.Dense(1, activation='sigmoid')
])
```

训练和运行这个新网络也将导致 100% 的准确率。
最后一个例子展示了如何构建多层前馈网络。然而，考虑到数据集的大小，这种架构在这里并不现实：相对于大小的高节点数肯定会造成过拟合。

#### 8.5.3 PyTorch

在 scikit-learn 和 Keras 之后，PyTorch 是第三个机器学习库。与 Keras 一样，它旨在用于深度学习应用，但它们的应用程序编程接口（API）差异显著。使用PyTorch时，程序员需要处理更底层的细节，这使其更具灵活性，但也增加了编程难度。

PyTorch不使用NumPy数组，而是采用名为张量（tensors）的等效数据结构——我们在第5章《Python数值计算》中已见过。由于两者并非完全相同，我们需要将数据集转换为该格式。此外，由于PyTorch中二元交叉熵损失输出格式的要求，y向量必须是列向量：

```python
import numpy as np
import torch

Y = y.reshape((-1, 1))

X_scaled = torch.from_numpy(X_scaled).float()
Y = torch.from_numpy(Y).float()
```

##### 使用Sequential构建网络

与Keras类似，PyTorch提供了`Sequential`类用于声明处理流程。我们最简单的模型——逻辑回归，仅包含一个具有两个输入参数和一个输出的层：

```python
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(2, 1)
)
```

Linear是全连接层，参数为输入和输出维度。`Linear`对象包含表示$W$矩阵和$\mathbf{b}$偏置的参数。在5.8节中，我们已知该矩阵应用于输入$X$对应于：$XW^\top + \mathbf{b}$。后续的拟合过程将确定$W$和$\mathbf{b}$的参数。

##### 设置梯度下降参数

定义模型架构后，我们需要指定梯度下降参数：待优化的损失函数和优化算法。与Keras相同，这里使用二元交叉熵和随机梯度下降。
首先通过以下语句创建损失函数：

```python
loss_fn = nn.BCEWithLogitsLoss()  # 二元交叉熵损失
```

该函数集成了逻辑函数，这解释了其较长的名称：`BCEWithLogitsLoss()`。此损失函数以`model`线性层的输出作为输入，该输出称为logit（逻辑函数的逆运算）。虽然术语略显复杂，但这是该领域的标准表述。类比而言，我们可以将正弦函数的输入称为反正弦而非角度。

真正的二元交叉熵损失（如7.9.1节定义）在PyTorch中也存在，名为BCELoss()，但不推荐使用。原因是直接计算逻辑函数$\frac{1}{1+e^{-x}}$即使在$-1000$这样的较小数值下也不稳定（math.exp(1000)会抛出溢出错误）。而logits交叉熵采用log-sum-exp技巧，通过分解项使计算成为可能。

接着选择优化器（此处为随机梯度下降），指定待优化参数model.parameters()（对应$W$和$\mathbf{b}$）和学习率lr：

```python
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
```

##### 编译模型

在2.0版本中，PyTorch引入了可选的模型代码编译功能，理论上可加速执行。若要编译模型，只需在训练前添加一条语句：

```python
model = torch.compile(model)
```

但需注意，加速效果取决于底层执行平台，且该功能仍处于不稳定阶段。

##### 训练模型

现在我们已具备模型、损失函数和优化器，可以拟合参数了。与scikit-learn和Keras不同，我们需要显式编写循环来迭代梯度下降的轮次。对于批量下降，流程如下：

```python
model.train()                    # 将PyTorch设置为训练模式
bce_loss = []
for epoch in range(30):
    Y_pred = model(X_scaled)
    loss = loss_fn(Y_pred, Y)
    bce_loss += [loss.item()]
    optimizer.zero_grad()    # 重置梯度
    loss.backward()          # 梯度反向传播
    optimizer.step()         # 权重更新
```

首先通过model.train()将模型设为训练模式，然后model()对输入执行前向传播，loss_fn()计算预测值与真实值之间的损失。接下来的两条语句执行梯度反向传播（如8.3节所述）。默认情况下PyTorch会累积梯度，zero_grad()将其重置为零。最后step()更新权重（如7.5节所述）。我们记录损失变化以便绘制如图8.6所示的曲线。

##### 预测类别

训练完成后，可将模型应用于输入（此处为训练集`X_scaled`）进行类别预测，这称为推理或评估模式。开始预测前，需通过`model.eval()`告知PyTorch当前处于该模式，这将跳过训练阶段的部分操作。接着计算矩阵乘积并输出logits：

```python
model.eval()
y_pred_logits = model(X_scaled) # 应用模型
```

然后需应用逻辑函数获取概率并预测类别：

```python
y_pred_proba = torch.sigmoid(y_pred_logits)
```

推理过程中通常禁用梯度计算（因无需反向传播），我们使用`torch.no_grad()`的`with`块实现。完整评估代码如下：

```python
model.eval()
with torch.no_grad():    # 禁用梯度计算
    y_pred_logits = model(X_scaled)
    y_pred_proba = torch.sigmoid(y_pred_logits)
y_pred_proba
```

与Keras相同，这将返回属于类别1的概率张量：

```
tensor([[0.2562],
        [0.4444],
        ...
        [0.7542],
        [0.5508]])
```

我们应用0.5的阈值获得最终类别向量。

##### 模型参数

该模型结构与Keras几乎相同。可通过以下方式获取：

```python
>>> list(model.parameters())
```

```
[Parameter containing:
tensor([[-0.6147,  0.1383]], requires_grad=True),
Parameter containing:
tensor([0.2068], requires_grad=True)]
```

这将输出生成器。也可将参数打印为有序字典（键有序的字典）：

```python
>>> model.state_dict()
```

```
OrderedDict([('0.weight', tensor([[-0.6147,  0.1383]])),
            ('0.bias', tensor([0.2068]))])
```

##### 添加隐藏层

添加隐藏层的方式与Keras类似，但需在序列中指定完整的矩阵尺寸和激活函数（此处为ReLU()）：

```python
model = nn.Sequential(
    nn.Linear(2, 5),
    nn.ReLU(),
    nn.Linear(5, 1)
)
```

我们可能希望为上述网络中的层命名，可使用以下语句：

```python
from collections import OrderedDict

model = nn.Sequential(OrderedDict([
    ('W1', nn.Linear(2, 5)),  # W1x + b1
    ('reLU', nn.ReLU()),      # reLU(W1x + b1)
    ('W2', nn.Linear(5, 1))   # W2reLU(W1x + b1) + b2
]))
```

在5.8节中，我们已知将此网络应用于X数据集对应于矩阵乘法：

$reLU(XW^{(1)\top} + \mathbf{b}^{(1)})W^{(2)\top} + \mathbf{b}^{(2)}$。

与首个PyTorch模型相同，我们省略最后的逻辑激活函数并返回logits。训练循环和预测过程与首个模型完全相同。

##### PyTorch数据加载器

我们使用循环迭代批量下降的轮次。若要应用随机下降或使用小批量，需编写如下内层循环（以批量大小4为例）。内层循环的语句序列相同：

```python
BATCH_SIZE = 4
model.train()
for epoch in range(50):
    for i in range(0, X_scaled.size(dim=0), BATCH_SIZE):
        Y_batch_pred = model(X_scaled[i:i + BATCH_SIZE])
        loss = loss_fn(Y_batch_pred, Y[i:i + BATCH_SIZE])
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

但经验表明，打乱X和y的顺序能使收敛更稳定。为此可使用两个PyTorch工具类：Dataset和DataLoader。两者的组合使我们能够管理大量数据并进行迭代。此处将介绍其最基础的功能。

`TensorDataset` 是 `Dataset` 的一个子类，它完美地模拟了我们已有的数据结构。我们以 `X` 和 `y` 张量作为输入来创建一个数据集对象。`DataLoader` 从该数据集创建一个可迭代对象。这个对象随后将为训练内循环提供打乱的小批量数据：

```python
from torch.utils.data import TensorDataset, DataLoader

dataset = TensorDataset(X_scaled, Y)
dataloader = DataLoader(dataset,
                       batch_size=BATCH_SIZE,
                       shuffle=True)
```

现在，应用小批量梯度下降的内循环更容易编写了：

```python
model.train()
for epoch in range(50):
    for X_scaled_batch, Y_batch in dataloader:
        Y_batch_pred = model(X_scaled_batch)
        loss = loss_fn(Y_batch_pred, Y_batch)
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

##### 构建网络：推导模块类

我们使用 `Sequential` 类创建了第一个 PyTorch 前馈网络。如果网络只是基本组件的流水线，这是最简单的方式。但情况并非总是如此，我们将在这里看到另一种实现方式，其中我们将在一个专用类中封装并创建所有需要的基本组件，并明确说明如何在前向传播中应用它们。

PyTorch 使用 `nn.Module` 基类来构建其所有神经网络。要创建一个新模型，我们将其子类化并实现两个方法：`__init__()` 和 `forward()`。对于逻辑回归模型：

1.  在 `__init__()` 中，我们创建网络的层，这里是一个线性层。
2.  `forward()` 方法根据第 8.4 节的描述，从输入 `X` 计算矩阵乘积 `XW^T + b`。

```python
class Model(nn.Module):
    def __init__(self, input_dim):
        super().__init__()
        self.fc1 = nn.Linear(input_dim, 1)

    def forward(self, x):
        return self.fc1(x)
```

目前的模型只是一个类。要运行它，我们创建一个实例，选择一个损失函数（这里是二元交叉熵），并选择一个优化器。我们使用以下代码创建模型对象：

```python
input_dim = X_scaled.size(dim=1)
model = Model(input_dim)
```

其余部分与 `Sequential()` 模型相同：

```python
loss_fn = nn.BCEWithLogitsLoss()
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
```

拟合过程也是相同的。

##### 添加隐藏层

要在我们之前的模型中插入一个包含五个节点的隐藏层，我们只需在类中添加一个 `Linear` 层。在 `forward()` 方法中，我们在第一层之后插入一个 `relu()`，然后应用第二层：

```python
class Model(nn.Module):
    def __init__(self, input_dim):
        super().__init__()
        self.fc1 = nn.Linear(input_dim, 5)
        self.fc2 = nn.Linear(5, 1)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        return self.fc2(x)
```

### 8.6 多类别分类

在第 8.5.2 和 8.5.3 节中，我们使用逻辑函数进行二分类，并使用二元交叉熵作为损失。现在，如果输出不是二元的（例如法语或英语），而是有三种或更多语言需要检测：拉丁语、希腊语、德语、俄语等，甚至可能是维基百科中的所有语言，我们该怎么做？

答案是，我们需要定义两个更通用的函数来量化损失，并估计向量 **x** 属于某个特定类别（这里是 *i*）的概率，即 *P(y = i|x)*。这种逻辑回归的推广被称为**多项式或多类别逻辑回归**，幸运的是，它不会太多地改变我们程序的结构。

#### 8.6.1 交叉熵损失

在第 7.9 节中，我们看到二元逻辑回归最小化二元交叉熵损失。分类交叉熵或简称交叉熵是其扩展，涵盖了多个类别，我们计算每个类别的损失并对所有损失求和或取平均。均值定义为：

$$CELoss(\hat{\mathbf{y}}, \mathbf{y}) = -\frac{1}{q} \sum_{j=1}^{q} \mathbf{y}_j \cdot \ln \hat{\mathbf{y}}_j,$$

其中 $\mathbf{y}_j$ 对应于第 $j$ 个观测值的真实类别，表示为独热向量（第 6.3 节），$\hat{\mathbf{y}}_j$ 是预测类别的概率分布，$q$ 是观测值的数量。

假设我们的数据集中有三种语言：英语、法语和德语，按此顺序，我们首先将它们关联到一个索引：0、1、2，然后将这些索引转换为独热向量。$\mathbf{y}$ 将有三个可能的值：

1.  $\mathbf{y} = (1, 0, 0)$ 对应英语，
2.  $\mathbf{y} = (0, 1, 0)$ 对应法语，以及
3.  $\mathbf{y} = (0, 0, 1)$ 对应德语。

给定一个观测值 $\mathbf{x}$，分类器将输出一个三维向量，估计其属于某个类别的概率：

$$\hat{\mathbf{y}} = (P(\mathbf{x}|\text{English}), P(\mathbf{x}|\text{French}), P(\mathbf{x}|\text{German})),$$

例如 $\hat{\mathbf{y}} = (0.2, 0.7, 0.1)$。

现在让我们用一个虚构的包含三个观测值的数据集来计算损失：一段英语文本，我们将其真实值编码为 $\mathbf{y}_1 = (1, 0, 0)$；一段法语文本，编码为 $\mathbf{y}_2 = (0, 1, 0)$；一段德语文本，编码为 $\mathbf{y}_3 = (0, 0, 1)$。假设我们的分类器以相应的概率估计预测语言：$\hat{\mathbf{y}}_1 = (0.5, 0.3, 0.2)$，$\hat{\mathbf{y}}_2 = (0.2, 0.7, 0.1)$，以及 $\hat{\mathbf{y}}_3 = (0.3, 0.5, 0.2)$。使用均值，这些预测的交叉熵损失为：

$$CELoss(\hat{\mathbf{y}}, \mathbf{y}) = -\frac{1}{3}(\mathbf{y}_1 \cdot \ln \hat{\mathbf{y}}_1 + \mathbf{y}_2 \cdot \ln \hat{\mathbf{y}}_2 + \mathbf{y}_3 \cdot \ln \hat{\mathbf{y}}_3),$$
$$= -\frac{1}{3}((1, 0, 0) \cdot (\ln 0.5, \ln 0.3, \ln 0.2) +$$
$$(0, 1, 0) \cdot (\ln 0.2, \ln 0.7, \ln 0.1) +$$
$$(0, 0, 1) \cdot (\ln 0.3, \ln 0.5, \ln 0.2)),$$
$$= -\frac{1}{3}(\ln 0.5 + \ln 0.7 + \ln 0.2),$$
$$\approx 0.89.$$

我们将在第 8.7 节看到一个计算交叉熵的实际例子。

#### 8.6.2 Softmax 函数

**x** 属于类别 *i* 的预测概率 $P(y = i|\mathbf{x})$ 由逻辑函数的推广给出，称为 **softmax 函数**。¹ 这个 softmax 函数接受一个向量 $\mathbf{z} = (z_1, z_2, \dots, z_C)$ 作为输入，并返回一个归一化的向量，其第 *i* 个坐标为：

$$\sigma(\mathbf{z})_i = \frac{e^{z_i}}{\sum_{j=1}^C e^{z_j}}.$$

很容易验证

$$\sum_{i=1}^C \sigma(\mathbf{z})_i = 1.$$

多项式逻辑回归对应于只有一个层的网络。作为模型参数，我们将拥有与要识别的语言或类别数量相同的权重向量。对于 *C* 种语言，我们将有向量 $\mathbf{w}_1$ 到 $\mathbf{w}_C$，其中 $\mathbf{w}_i$ 对应于语言 *i*。对于输入向量 **x**，在 *C* 个类别上的 softmax 概率分布为：

$$\sigma(\mathbf{w}_1 \cdot \mathbf{x}, \mathbf{w}_2 \cdot \mathbf{x}, \dots, \mathbf{w}_C \cdot \mathbf{x}) = \left( \frac{e^{\mathbf{w}_1 \cdot \mathbf{x}}}{\sum_{j=1}^C e^{\mathbf{w}_j \cdot \mathbf{x}}}, \frac{e^{\mathbf{w}_2 \cdot \mathbf{x}}}{\sum_{j=1}^C e^{\mathbf{w}_j \cdot \mathbf{x}}}, \dots, \frac{e^{\mathbf{w}_C \cdot \mathbf{x}}}{\sum_{j=1}^C e^{\mathbf{w}_j \cdot \mathbf{x}}} \right).$$

输入向量 **x** 具有语言 *i*（例如法语或德语）的概率，就是 softmax 分布的第 *i* 个坐标：

$$P(y = i|\mathbf{x}) = \frac{e^{\mathbf{w}_i \cdot \mathbf{x}}}{\sum_{j=1}^C e^{\mathbf{w}_j \cdot \mathbf{x}}}$$

基于梯度下降的训练过程确定了与每种语言 *j* 相关联的权重值 $\mathbf{w}_j$。

如果我们的网络有多个层，我们将 softmax 函数应用于最后一层。所有前面的层通常使用 **relu** 激活函数。

¹ softmax 函数实际上是更古老的玻尔兹曼分布的重命名。

### 8.7 使用 Keras 进行多类别分类

用于多类别网络的 Keras 函数与二元网络几乎相同。我们只需将损失从 `binary_crossentropy` 更改为 `categorical_crossentropy`，并将最后一层的激活函数从 sigmoid 更改为 softmax。然而，Keras 处理输出标签的方式与 scikit-learn 不同，我们需要将它们转换为 Keras 兼容的格式。有两种选择：独热向量或整数索引：

1.  我们可以将观测值的类别 $y$ 表示为独热向量，就像第 8.6 节中那样，例如英语对应 $\mathbf{y} = (1, 0, 0)$。给定一个观测值 $\mathbf{x}$，分类器输出其属于某个类别的概率，例如 $\hat{\mathbf{y}} = (0.2, 0.7, 0.1)$。我们通过选择具有最大值的索引来预测类别，即 $\arg \max_i \hat{\mathbf{y}}$，这里 $i = 1$，法语，概率为 0.7。由于在此示例中真实语言的索引为 0，损失为 $-\ln 0.2$。
2.  独热向量等同于索引，我们也可以用数字编码 $y$，例如三个类别分别用 0、1 和 2 表示。在这种情况下，我们将损失参数替换为 `sparse_categorical_crossentropy`。

我们现在将编写一个程序来说明这些概念。我们将使用与第 7.11.8 节中 scikit-learn 相同的数据集，该数据集包含法语、英语和德语版本的 *Salammbô* 的字母计数。我们将它们存储在 $\mathbf{X}$ 矩阵中，并在 $\mathbf{y}$ 向量中存储这些计数的类别：

```python
y = np.array(
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
     1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
     2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2])
```

在拟合模型之前，我们像第 8.5.1 节那样对 $\mathbf{X}$ 进行缩放，并将结果存储在 `X_scaled` 中。我们使用实用函数 `to_categorical` 将 $\mathbf{y}$ 转换为独热向量：`Y_cat = keras.utils.to_categorical(y)`，它返回矩阵：

```
array([[1., 0., 0.],
       [1., 0., 0.],
       [1., 0., 0.],
       ...
       [0., 0., 1.],
       [0., 0., 1.]])
```

模型架构与第 8.5.2 节相同，只是最后一层的参数不同，我们将输出类别数更改为 3，并将激活函数从 sigmoid 更改为 softmax。对于单层，我们有：

```python
model = keras.Sequential([
    keras.layers.Dense(3, activation='softmax')
])
```

并且包含一个隐藏层：

```python
model = keras.Sequential([
    keras.layers.Dense(5, activation='relu'),
    keras.layers.Dense(3, activation='softmax')
])
```

我们现在可以编译并拟合模型。这部分代码也与第 8.5.2 节中的代码几乎相同：我们只需要将损失函数改为 `categorical_crossentropy`，因为我们有超过两个类别：

```python
model.compile(loss='categorical_crossentropy',
              optimizer='sgd',
              metrics=['accuracy'])
model.fit(X_scaled, Y_cat, epochs=50, batch_size=1)
```

一旦我们拟合了模型，就可以预测新观测值的类别。在下面的代码中，我们再次将模型应用于训练集：

```python
Y_pred_proba = model.predict(X_scaled)
```

具有一个隐藏层的模型返回以下矩阵：

```
array([[0.692, 0.075, 0.233],
       [0.606, 0.273, 0.121],
       ...
       [0.005, 0.004, 0.991]], dtype=float32)
```

每一行代表一个观测值的概率估计。为了提取类别，我们选择最大值的索引。在第一行中，这是索引 0，代表英语，概率为 0.692。在最后一行中，这是索引 2，代表德语，概率为 0.991。

我们使用 `np.argmax()` 函数从概率估计矩阵中提取类别：

```python
y_pred = np.argmax(Y_pred_proba, axis=-1)
```

返回 $\hat{y}$：

```
np.array(
    [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
     1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
     2, 2, 2, 2, 0, 2, 2, 2, 0, 2, 2, 2, 0, 2, 2])
```

与 $y$ 相比，$\hat{y}$ 包含三个错误，因为模型错误预测了三个德语样本。这得出 93% 的准确率。

虽然准确率很直观，但梯度下降只试图最小化损失。对于一个观测值 $(x_i, y_i)$，其中 $y_i$ 是表示为 one-hot 向量的类别，这对应于点积：

$- y_i \cdot \ln \hat{y}_i$

正如我们在第 8.6 节中看到的。对于第一行，我们用以下代码计算其值：

```python
-[1, 0, 0] @ np.log([0.692, 0.075, 0.233])  # 0.368
```

对于整个数据集，我们提取观测值真实类别的概率，计算它们的对数并求平均值：

```python
-np.mean(np.log(Y_pred_proba[range(0, len(y)), y]))
```

我们得到损失为 0.32。我们也可以用以下代码计算损失和准确率：

```python
model.evaluate(X_scaled, Y_cat)
```

### 8.8 使用 PyTorch 进行多类别分类

数据集的创建和标准化与 Keras 相同。不过，我们需要将数据转换为 PyTorch 张量：

```python
X_scaled = torch.from_numpy(X_scaled).float()
y = torch.from_numpy(y).long()
```

我们将 y 向量表示为一个长整数的一维张量：

```
tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
       1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
       2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2])
```

复制逻辑回归或具有一个隐藏层的前馈架构与第 8.5.3 节中的类似。我们在最后一层有三个类别的输出，并且没有激活函数。原因是 PyTorch 的交叉熵损失会自动从 logits（最后一个矩阵输出）计算它。

逻辑回归模型由一个线性层组成：

```python
input_dim = X_scaled.size(dim=1)
model = nn.Sequential(nn.Linear(input_dim, 3))
```

我们通过添加一个线性模块后跟一个 ReLU 激活来创建一个具有五个节点隐藏层的模型：

```python
from collections import OrderedDict

model = nn.Sequential(OrderedDict([
    ('W1', nn.Linear(input_dim, 5)),
    ('reLU', nn.ReLU()),
    ('W2', nn.Linear(5, 3))
]))
```

与第 8.5.3 节一样，我们定义一个损失函数，这次是 `nn.CrossEntropyLoss()`，以及一个优化器：

```python
loss_fn = nn.CrossEntropyLoss(reduction='sum')
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)
```

默认情况下，PyTorch 交叉熵使用其均值来减少每个小批量的损失。在接下来的步骤中，我们将计算整个数据集的平均损失。因此，最好将每个小批量的损失求和，然后计算所有小批量的总和，最后再计算平均值。

![](img/39cfff310d50245d61f3d39d37c665c1_247_0.png)

图 8.7 逻辑回归模型在训练周期中的训练损失

数据加载器与第 8.5.3 节相同：

```python
BATCH_SIZE = 4
dataset = TensorDataset(X_scaled, y)
dataloader = DataLoader(dataset, batch_size=BATCH_SIZE, shuffle=True)
```

拟合循环也类似，我们记录损失。参见图 8.7。

```python
model.train()
ce_loss = []
for epoch in range(150):
    loss_train = 0
    for X_scaled_batch, y_batch in dataloader:
        y_batch_pred = model(X_scaled_batch)
        loss = loss_fn(y_batch_pred, y_batch)
        loss_train += loss.item()
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
    ce_loss += [loss_train/len(y)]
```

我们将模型应用于数据集以查看预测值：

```python
model.eval()

with torch.no_grad():
    Y_pred_logits = model(X_scaled)
```

对于逻辑回归模型，我们得到以下结果。由于最后一层没有激活函数，它没有被归一化：

```
tensor([[ 1.2929, -1.4799,  0.4301],
        [ 0.9736,  0.2044, -0.9725],
        [ 0.9331,  0.4184, -1.1506],
        ...]])
```

Logits 难以解释，我们对行应用 softmax 函数：

```python
with torch.no_grad():
    Y_pred_proba = torch.softmax(model(X_scaled), dim=-1)
```

这样我们就得到了概率：

```
tensor([[0.6736, 0.0421, 0.2843],
        [0.6226, 0.2885, 0.0889],
        [0.5807, 0.3471, 0.0723],
        ...]])
```

最后，我们使用 argmax 提取预测类别：

```python
y_pred = torch.argmax(Y_pred_proba, dim=-1)
```

结果与 Keras 相同：

```
tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
        2, 2, 2, 2, 0, 2, 2, 2, 0, 2, 2, 2, 0, 2, 2])
```

再次注意，严肃的评估应该使用单独的数据集。

### 8.9 PyTorch 中的反向传播

我们在第 8.5.3 节中首次介绍的 PyTorch 训练循环比 Keras 和 scikit-learn 的拟合函数更复杂，也更难理解。此外，它与梯度下降（第 7.5 节）和反向传播的数学方程（第 8.3 节）的联系初看并不明显。我们将使用上一节中具有 5 个隐藏节点的网络（我们使用了 0.01 的学习率）来逐步讲解这个循环，并看看 PyTorch 是如何实现这一切的。

让我们检查一下运行训练周期后的模型，并假设我们处于第 $k$ 步。我们将重点关注由五个节点组成的第一层 $W^{(1)}$。所有其他参数都会表现出相同的行为。我们用以下代码打印其权重矩阵：

```python
model.W1.weight
```

得到：

```
tensor([[-0.8995,  0.3332],
        [ 0.9948, -1.4310],
        [-0.2389,  0.5856],
        [-1.9805,  2.0227],
        [-0.6628,  0.2297]], requires_grad=True)
```

这代表了模型在某个迭代（这里是第 $k$ 步）的状态。使用这个模型，我们可以预测目标值，并用交叉熵损失（这里简化为求和）来衡量与真实值的差异。这对应于以下语句：

```python
loss = loss_fn(model(X_scaled), y)
# tensor(10.3754, grad_fn=<NllLossBackward0>)
```

当 `requires_grad` 为 true 时，张量会存储梯度。我们用以下代码打印 $W^1$ 的梯度：

```python
model.W1.weight.grad
```

得到：

```
tensor([[-0.0000,  0.0000],
        [-0.0000,  0.0000],
        [ 0.0028, -0.0114],
        [-0.0000,  0.0000],
        [ 0.0039, -0.0158]])
```

这个梯度来自之前的操作。我们看到 PyTorch 会累积它们。在我们反向传播当前损失的梯度之前，我们需要用以下代码清除旧的梯度：

```python
optimizer.zero_grad()
```

再次调用

```python
model.W1.weight.grad
```

将不会打印任何内容。我们现在可以安全地从最后一层开始，将梯度反向传播到所有层：

```python
loss.backward()
```

$W^{(1)}$ 有一个对应于当前损失的新梯度：

```python
>>> model.W1.weight.grad
tensor([[ 0.1993, -0.1766],
        [-0.0467,  0.0465],
        [ 0.0617, -0.0510],
        [ 0.5730, -0.4875],
        [ 0.0860, -0.0710]])
```

我们现在可以用以下关系更新权重参数：

$\mathbf{w}_{k+1} = \mathbf{w}_k - \alpha_k \nabla f(\mathbf{w}_k)$

以获得它们在第 $k + 1$ 步的值。这对应于以下语句：

```python
>>> model.W1.weight - 0.01 * model.W1.weight.grad
tensor([[-0.9015,  0.3350],
        [ 0.9953, -1.4314],
        [-0.2395,  0.5861],
        [-1.9862,  2.0276],
        [-0.6636,  0.2304]], grad_fn=<SubBackward0>)
```

在训练循环中，我们使用以下语句应用更新：

```
>>> optimizer.step()
```

该语句产生的权重值与我们手动计算的结果完全一致：

```
>>> model.W1.weight
tensor([[-0.9015,  0.3350],
        [ 0.9953, -1.4314],
        [-0.2395,  0.5861],
        [-1.9862,  2.0276],
        [-0.6636,  0.2304]], requires_grad=True)
```

### 8.10 延伸阅读

神经网络和梯度下降法在无数书籍中都有描述。与上一章一样，Murphy (2022)、James et al. (2021) 和 Goodfellow et al. (2016) 是很好的入门读物。在许多应用中，梯度下降的参数值对训练过程的成功至关重要。在这些参数中，优化器对结果有相当大的影响。Ruder (2017) 是对现有梯度下降算法的一篇很好的综述。

互联网上提供了许多机器学习工具包。Scikit-learn$^2$ (Pedregosa et al. 2011) 是一个全面的机器学习和数据分析算法集合，提供 Python API。Keras$^3$ (Chollet 2021) 是一个同样使用 Python 的神经网络库。PyTorch$^4$ 是另一个，它是用 Python 对用 Lua 编写的较早库 Torch 的转换。R$^5$ 是另一套统计和机器学习函数，使用脚本语言。

我们在本章中使用了 scikit-learn、Keras 和 PyTorch。Chollet (2021) 是关于 Keras 和机器学习的优秀教学教程。Stevens et al. (2020) 是由参与 PyTorch 开发的程序员编写的书籍。Raschka et al. (2022) 是第三本涵盖 PyTorch 和 scikit-learn 的书籍。

$^2$ https://scikit-learn.org/.
$^3$ https://keras.io/.
$^4$ https://pytorch.org/.
$^5$ https://www.r-project.org/.

## 第9章
单词计数与索引

### 9.1 文本分段

许多语言处理技术依赖于单词和句子。当输入数据是字符流时，我们必须先对其进行分段，即识别其中的单词和句子，然后才能对文本应用任何进一步的操作。我们将这一步称为**文本分段**或**分词**。分词器之前可能还有一个或包含一个清理步骤，以移除格式指令（如 XML 标签，如果有的话），并进行 NFC 或 NFKC 规范化，参见第 4.1.3 节。

最初，早期的欧洲文字没有标记文本内部段落边界的符号。古希腊人和罗马人将他们的铭文写成连续的字符流，从左到右和从右到左流动，没有标点或空格。*Lapis niger*（黑石）是拉丁语最古老的遗迹之一，是这种书写风格的一个例子，也称为**牛耕式转行书写法**（图 9.1）。

由于缺乏分段标记使文本难以阅读，尤其是在石头上雕刻时，罗马人插入点来分隔单词，从而提高其可读性。这个过程创造了我们所知的图形词：两个特定符号之间的字母序列。后来，空格取代了点作为单词边界，中世纪的学者引入了一套标点符号：逗号、句号、问号和感叹号、冒号和分号，来分隔短语和句子。

#### 9.1.1 什么是单词？

单词的定义，虽然表面上显而易见，但实际上却出奇地困难。一个简单的描述可以从其历史起源开始：由两个空格分隔的字母字符序列。这是一种近似。除了空格，单词还可以以逗号、问号、句号等结尾。

单词也可以包括破折号和撇号，根据上下文，它们具有不同的含义。

单词边界根据语言和正字法约定而变化。比较这些不同的拼写：*news stand*、*news-stand* 和 *newsstand*。尽管后者被认为更正确，但其他两种形式也很常见。再比较德语中将相邻名词连接在一起的约定，如 *Gesundheitsreform*，而英语则更常将它们分开，如 *health reform*。最后比较标点符号的歧义，如法语单词 *aujourd'hui*（今天），它构成一个单词，而 *l’article*（这篇文章），其中冠词和名词的序列在进一步处理之前必须分开。

在语料库处理中，文本元素通常称为**标记**。标记包括单词，也包括标点符号、数字、缩写或任何其他类似类型的字符串。标记可以混合字符和符号，例如：

- 数字：9,812.345（英语和十八至十九世纪的法语），9 812,345（现代法语和德语），9.812,345（十九世纪至二十世纪初的法语）；
- 日期：01/02/2003（法语和英式英语），02/01/2003（美式英语），2003/02/01（瑞典语）；
- 缩写和首字母缩略词：km/h、m.p.h.、S.N.C.F.；
- 命名法：A1-B45、/home/pierre/book.tex；
- 目的地：Paris–New York、Las Palmas–Stockholm、Rio de Janeiro–Frankfurt am Main；
- 电话号码：(0046) 46 222 96 40；
- 表格；
- 公式：E = mc²。

至于单词，句子的定义也很棘手。一个简单的定义是以句号结尾的单词序列。不幸的是，句号也是有歧义的。它们出现在数字中并终止缩写，如 *etc.* 或 *Mr.*，这使得句子的分离同样复杂。在接下来的章节中，我们将研究将文本分解为单词和句子以及计算单词数量的技术。

#### 9.1.2 将文本分解为单词和句子

分词将字符流（即文本文件或键盘输入）分解为标记（分隔的单词）和句子。在 Python 中，它产生一个字符串列表。对于本段，这样的列表如下所示：

```
[['Tokenization', 'breaks', 'a', 'character', 'stream', ',', 'that', 'is', ',', 'a', 'text', 'file', 'or', 'a', 'keyboard', 'input', ',', 'into', 'tokens', '-', 'separated', 'words', '-', 'and', 'sentences', '.'], ['In', 'Python', ',', 'it', 'results', 'in', 'a', 'list', 'of', 'strings', '.'], ['For', 'this', 'paragraph', ',', 'such', 'a', 'list', 'looks', 'like', ':']]
```

输出或存储分词文本的一种基本格式是每行打印一个单词，并用空行分隔句子，如下所示：

```
In
Python
,
it
results
in
a
list
of
atoms
.

For
this
paragraph
,
such
a
list
looks
like
:
```

### 9.2 单词分词

我们现在介绍两种互补的分词技术：

1. 第一种技术在分隔符之间匹配标记内容；
2. 第二种技术识别边界，并在边界处分割输入字符串。

两者都使用空格来分隔单词。我们将以《奥德赛》的前几行为例：

> Tell me, O muse, of that ingenious hero who travelled far and wide after he had sacked the famous town of Troy.

并将它们赋值给 `text` 变量：

```
text = """Tell me, O muse, of that ingenious hero who
travelled far and wide after he had sacked the famous
town of Troy."""
```

由于我们的模式将包含 Unicode 类，我们导入 `regex` 模块：

```
import regex as re
```

我们将使用字母 \p{L}、数字 \p{N}、标点 \p{P} 和符号 \p{S}；有关类的完整列表，请参见表 4.6。

#### 9.2.1 定义内容

我们可以首先使用 \p{L}+ 模式将单词定义为连续字母的序列。在 Python 中，使用 `re.findall()` 函数进行分词非常简单，该函数返回一个单词列表：

```
>>> re.findall(r'\p{L}+', text)
```

```
['Tell', 'me', 'O', 'muse', 'of', 'that', 'ingenious', 'hero',
'who', 'travelled', 'far', 'and', 'wide', ..., 'of', 'Troy']
```

这个正则表达式非常简单，但它忽略了标点符号以及其他字符序列。如果我们想提取单词和其余部分（不包括空格），我们需要添加另一个模式来指定非单词标记：

```
r'\p{L}+|[^\s\p{L}]+'
```

这个析取式从字母序列（\p{L}+）以及从其他字符序列（[^\s\p{L}]+）创建一个标记：

```
>>> re.findall(r'\p{L}+|[^\s\p{L}]+', text)
```

```
['Tell', 'me', ',', 'O', 'muse', ',', 'of', 'that',
'ingenious', 'hero', 'who', 'travelled', ..., 'Troy', '.']
```

如果我们想为数字创建单独的标记，可以添加`\p{N}+`：

```
r'\p{L}+|\p{N}+|[^\s\p{L}\p{N}]+'
```

最终，这个正则表达式：

```
r'\p{L}+|\p{N}+|\p{P}|[^\s\p{L}\p{N}\p{P}]+'
```

会将标点符号单独分词，并为每个标点符号创建一个单独的标记。

#### 9.2.2 使用边界

第二种技术是匹配单词分隔符来对文本进行分词。最简单的形式是，当我们遇到一串空白字符时，我们就分割文本，并返回分隔符之间的标记列表。

Python有一个`split()`函数可以做到这一点。它有两个变体：

- `str.split(separator)`，其中分隔符是一个常量字符串。如果没有参数，默认分隔符是一串空白字符，包括制表符和换行符；
- `re.split(pattern, string)`，其中分隔符是一个正则表达式`pattern`，它根据`pattern`在`string`中匹配的次数来分割`string`变量。

我们将使用`re.split()`，因为它更灵活，并且使用模式

```
pattern1 = r'\s+'
```

来表示一串空白字符。运行：

```
re.split(pattern1, text)
```

我们得到：

```
['Tell', 'me,', 'O', 'muse,', 'of', 'that', 'ingenious',
'hero', 'who', 'travelled', 'far', ..., 'of', 'Troy.']
```

其中逗号没有与单词分开。

为了对它们进行分词，我们需要单独处理标点符号和符号。我们用类`[\p{S}\p{P}]`来识别这些字符。然后我们使用替换操作在它们前后各插入一个空格：

```
pattern2 = r'([\p{S}\p{P}]+)'
re.sub(pattern2, r' \1 ', text)
```

结果是，我们将标点符号与单词分开了。然后我们像之前的分割一样，根据空白字符对文本进行分词。总的来说，我们有这个函数：

```
re.split(
    pattern1,
    re.sub(pattern2, r' \1 ', text))
```

在我们的小文本上运行这段代码得到：
```
['Tell', 'me', ',', 'O', 'muse', ',', 'of', 'that',
'ingenious', 'hero', 'who', ..., 'Troy', '.', '']
```

这个`re.split()`会产生空字符串。我们用语句`filter(None, token_list)`将它们从标记列表中过滤掉，其中`None`充当恒等函数。如我们所见，这第二种技术比直接识别单词要复杂一些。大多数时候，第一种技术更可取。

#### 9.2.3 改进分词

我们目前创建的分词程序还不完美。例如，小数就不会被正确处理。它们会匹配小数点，比如3.14，从而创建标记3和14。单词内部的撇号是另一个模糊的符号。英语中助动词和否定词的缩略形式的分词则需要形态分析。
改进分词器需要更复杂的正则表达式，这些表达式需要考虑诸如表9.1中的单词形式。
在法语中，对应省略*e*的撇号有规律的行为，例如
*Si j'aime et d'aventure → si j' aime et d' aventure*
但有些词如*aujourd'hui*（今天）对应一个单一的实体，不会被分词。这也需要更精细的正则表达式。

表9.1 英语中的撇号分词

| 缩略形式 | 示例 | 分词结果 | 展开形式 |
| :--- | :--- | :--- | :--- |
| 'm | I'm | I 'm | I am |
| 'd | we'd | we 'd | we had or we would |
| 'll | we'll | we 'll | we will |
| 're | you're | you 're | you are |
| 've | I've | I 've | I have |
| n't | can't | can n't | cannot |
| 's | she's | she 's | she has or she is |
| 's | Pierre's book | Pierre 's book | Possessive marking |

#### 9.2.4 使用分类器进行分词

到目前为止，我们使用的是我们明确定义并用正则表达式或Python实现的规则来进行分词。第二种选择是使用分类器，如逻辑回归（第7.9节），并从语料库中训练一个分词器。给定一个输入字符队列，我们将分词表述为一个二元分类：当前字符是否是标记的结束？如果分类器预测是标记结束，我们就插入一个新行。

在我们能够训练分类器之前，我们需要一个语料库和一个标注来标记分词边界。让我们以OpenNLP格式为例。Apache OpenNLP库是一个用于自然语言处理的开源工具包。它具有一个基于分类器的分词器，并为其定义了标注（Apache OpenNLP Development Community 2012）。训练语料库由一系列句子组成，每行一个句子，其中空白字符是明确的分词边界。其他分词边界用`<SPLIT>`标签标记，如以下两个句子：

```
Pierre Vinken<SPLIT>, 61 years old<SPLIT>, will join the
board as a nonexecutive director Nov. 29<SPLIT>.
Mr. Vinken is chairman of Elsevier N.V.<SPLIT>, the Dutch
publishing group<SPLIT>.
```

注意，在上面的例子中，句子长度太长，不适合本书的版面，我们插入了两个额外的断行和前导空格来表示一个延续的句子。在语料库文件中，每个新行对应一个新句子。

一旦我们有了标注，我们需要定义将用于分类器的特征。我们已经在第7.1节中使用了特征，形式是字母频率，用于分类文本的语言。对于分词，我们将遵循Reynar（1998，第69-70页）的描述，他描述了一个由四个特征组成的简单特征集：

- 当前字符，
- 由前一个字符和当前字符组成的字符对，
- 下一个字符，
- 由接下来两个字符组成的字符对。

例如，表9.2显示了从上面句子中三个字符提取的特征：*Pierre Vinken*中的第二个*n*，*old*中的*d*，以及*Nov*中的点。

表9.2 从*Pierre Vinken*中的第二个*n*、*old*中的*d*和*Nov*中的点提取的特征。要学习的两个类别是**标记内部**和**标记结束**

| 上下文 | 当前字符 | 前一个字符对 | 下一个字符 | 下一个字符对 | 类别 | 动作 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *Vinken*, | *n* | *en* | , | ,_ | 标记结束 | 新行 |
| *old*, | *d* | *ld* | , | ,_ | 标记结束 | 新行 |
| *Nov.* | *v* | *ov* | . | ._ | 标记内部 | 无 |

从这些特征中，分类器将创建一个模型，并区分这两个类别：**标记内部**和**标记结束**。

在我们能够学习分类器之前，我们需要一个用`<SPLIT>`标签标注的语料库。我们可以通过手动对大量文本进行分词来创建一个——这是一项乏味的任务——或者通过从已分词的文本重建一个未分词的文本。例如，参见英语的Penn Treebank（Marcus等人，1993）或包含英语在内的150多种语言的Universal Dependencies（Nivre等人，2017）。

我们通过读取所有字符并为每个字符提取其四个特征及其类别，从语料库中提取训练数据集。然后我们训练分类器，例如使用逻辑回归，来创建一个模型。最后，给定一个未分词的文本，我们将分类器和模型应用于文本的每个字符，以决定它是在标记内部还是标记结束。

### 9.3 句子分割

#### 9.3.1 句号的歧义性

句子通常以句号结尾，我们将使用这个符号来识别边界。然而，这是一个模糊的符号，它也可以是小数点，或出现在缩写或省略号中。为了消除歧义，我们现在引入与分词相同的两条主要技术路线：规则和分类器。

尽管在本章中，我们在分词之后描述句子分割，但大多数实际系统按顺序使用它们，其中句子分割是第一步，然后是分词。

#### 9.3.2 消除句号歧义的规则

我们将认为句号要么对应句子结束，要么是小数点，要么是缩写中的点。大多数时候，我们可以通过检查符号左右有限数量的字符来识别这三种情况。消除歧义规则的目标是描述每种情况下句号的左右上下文是什么。

消除歧义更容易作为两遍搜索来实现：第一遍识别小数或缩写，并用特殊标记进行标注。第二遍在结果文本上运行检测器。在第二遍中，我们还将问号和感叹号作为句子边界标记包括进来。

我们可以将此策略推广，通过特定规则来改进句子分割，这些规则可以识别日期、百分比或命名法，可以作为

### 9.3 句子分割

表 9.3 识别数字。改编自 Grefenstette 和 Tapanainen (1994)

| 分数、日期 | [0-9]+(\/[0-9]+)+ |
| --- | --- |
| 百分比 | ([+\-])?[0-9]+(\.)?[0-9]* |
| 小数 | ([0-9]+,?)+(\.[0-9]+|[0-9]+)* |

不同的处理阶段。然而，程序仍然会失败的情况，特别是涉及缩写时。

#### 9.3.3 使用正则表达式

从最简单的识别句子边界的规则开始，即句号对应句点，Grefenstette 和 Tapanainen (1994) 在一组日益复杂的正则表达式上进行了实验以执行分割。他们在 Brown 语料库（Francis 和 Kucera 1982）上对其进行了评估。

Brown 语料库中约 7% 的句子包含至少一个不是句点的句号。使用他们的第一条规则，Grefenstette 和 Tapanainen 能够正确识别 93.20% 的句子。作为第二步，他们设计了表 9.3 中的正则表达式集来识别数字，并从句点列表中移除小数点。他们将正确分割的句子数量提高到了 93.78%。

表 9.3 中的正则表达式是为英文文本设计的。法语和德语的小数形式不同，因为它们使用逗号作为小数点，使用句号或空格作为千位分隔符：

```
([0-9]+(.| )?)*[0-9](,[0-9]+)
```

最后，Grefenstette 和 Tapanainen 添加了识别缩写的正则表达式。他们使用了三种类型的模式：

- 单个大写字母后跟一个句号，如 A.、B.、C.
- 字母和句号的序列，如 U.S.、i.e.、m.p.h.
- 大写字母后跟一串辅音，如 Mr.、St.、Ms.

表 9.4 显示了相应的正则表达式，以及它们识别的缩写数量和引入的错误。将它们与识别小数的正则表达式一起使用，Grefenstette 和 Tapanainen 将正确的分割率提高到了 97.66%。

#### 9.3.4 使用词典改进分割器

Grefenstette 和 Tapanainen (1994) 通过从语料库自动构建缩写词典，进一步改进了他们的分割器。为了识别潜在的缩写，他们使用了以下想法：一个以句号结尾的单词，如果其后跟的是逗号、分号、问号或小写字母，则很可能是缩写。Grefenstette 和 Tapanainen (1994) 将此想法应用于他们的语料库；然而，由于他们收集了许多并非缩写的单词，他们从列表中移除了所有在语料库其他地方出现时没有尾随句号的字符串。然后他们达到了 98.35%。

最后，使用一个包含单词和常见缩写的词典，如 *Mr.*、*Sen.*、*Rep.*、*Oct.*、*Fig.*、*pp.* 等，他们能够识别 99.07% 的句子。Mikheev (2002) 描述了另一种高效的方法，该方法从文档中分布的歧义标记集中学习分词规则。虽然大多数已发表的实验都是在英语上进行的，但 Kiss 和 Strunk (2006) 提出了一种多语言统计方法，可以在未标注的语料库上进行训练。

表 9.4 识别缩写的正则表达式及性能细分。*Correct* 列表示正确识别的实例数，*Errors* 表示正则表达式引入的错误数，*Full stop* 表示以句号结尾的缩写，该句号同时也是句点。改编自 Grefenstette 和 Tapanainen (1994)

| 正则表达式 | 正确 | 错误 | 句点 |
|---|---|---|---|
| [A-Za-z]\. | 1327 | 52 | 14 |
| [A-Za-z]\. ([A-Za-z0-9]\. )+ | 570 | 0 | 66 |
| [A-Z] [bcdfghj-np-tvxz]+\. | 1938 | 44 | 26 |
| 总计 | 3835 | 96 | 106 |

#### 9.3.5 使用分类器进行句子检测

与分词一样，我们可以使用分类器，如决策树或逻辑回归，来分割句子。想法很简单：给定文本中的一个句号（或问号或感叹号），将其分类为句子结尾或不是。其实现与第 9.2.4 节相同，我们可以使用相同的语料库：只需忽略 `<SPLIT>` 标签。

实际上，我们需要收集一个数据集，并定义与句号相关联的特征。Reynar 和 Ratnaparkhi (1997) 提出了一种方法，我们在此描述。他们使用宾夕法尼亚树库（Penn Treebank）（Marcus 等人 1993）作为语料库，从中提取所有由空格分隔且包含句号的字符串。他们使用了一组紧凑的八个特征：

1. 句号左侧字符串中的字符（前缀）；
2. 句号右侧的字符（后缀）；
3. 字符串左侧的单词；
4. 字符串右侧的单词；
5. 前缀（或后缀）是否在缩写列表上；
6. 左侧（或右侧）的单词是否在缩写列表上。

表 9.5 从第 9.2.4 节示例句中的 *Nov.* 和 *29.* 提取的特征。要学习的两个类别是 **句内** 和 **句末**

| 上下文 | 前缀 | 后缀 | 前一个词 | 后一个词 | 前缀缩写 | 类别 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *Nov.* | *Nov* | nil | *director* | *29.* | 是 | 句内 |
| *29.* | *29* | nil | *Nov.* | *Mr.* | 否 | 句末 |

表 9.5 显示了第 9.2.4 节示例句中 *Nov.* 和 *29.* 的句号的特征。前四个特征很容易提取。其余的我们需要一个缩写列表。我们可以使用第 9.3.4 节描述的方法自动构建此列表。

Reynar 和 Ratnaparkhi (1997) 使用逻辑回归来训练他们的分类模型，并区分两个类别：**句内** 和 **句末**。

### 9.4 词频统计

#### 9.4.1 一些定义

词汇统计的第一步是从语料库中提取 **词形** 或 **类型** 列表，即不同的单词，以及它们的频率。在词汇统计的背景下，词形与词元相对，词元是语料库中连续的单词序列。乔治·奥威尔的《一九八四》中的摘录：

> 战争即和平
> 自由即奴役
> 无知即力量

有九个词元和七个词形。类符形符比通常用作文本密度的初步度量。

#### 9.4.2 使用 Python 计数单词

使用 Python 提取和计数单词非常直接且快速。我们可以通过以下算法获得它们：

1. 对文本文件进行分词；
2. 计数单词并将其存储在字典中；
3. 可选地，按字母顺序或频率对单词进行排序。

生成的程序类似于第 2.6.9 节的字母计数。让我们使用函数来实现不同的步骤。对于第一步，我们对文本应用分词器（第 9.2 节），并输出一个单词列表。然后，计数函数使用一个以单词为键、频率为值的字典。它扫描单词列表，并在单词出现时增加其频率。

该程序读取一个文件，将字符转换为小写，调用分词器和计数器。它使用 `sorted(dict.keys())` 按字母顺序对单词进行排序，并打印它们及其频率。完整的程序是：

```python
def tokenize(text):
    words = re.findall(r'\p{L}+', text)
    return words

def count_words(words):
    frequency = {}
    for word in words:
        if word in frequency:
            frequency[word] += 1
        else:
            frequency[word] = 1
    return frequency

if __name__ == '__main__':
    text = sys.stdin.read().lower()
    words = tokenize(text)
    word_freqs = count_words(words)
    for word in sorted(word_freqs()):
        print(word, '\t', word_freqs[word])
```

我们使用以下命令运行它：

```
python count.py < file.txt
```

如果我们想按频率对单词进行排序，我们在第 2.6.9 节中看到，必须在 `sorted()` 中将 `key` 参数赋值为 `word_freqs.get`。我们还将 `reverse` 参数设置为 True：

```python
sorted(word_freqs.keys(), key=word_freqs.get, reverse=True)
```

我们的程序现在准备就绪，可以将其应用于语料库。让我们用荷马的《伊利亚特》试试，其中 Samuel Butler 翻译的英文版本可在 URL https://classics.mit.edu/Homer/iliad.mb.txt 获取。我们使用以下语句下载文件：

```python
import requests
text_copyright = requests.get(
    'http://classics.mit.edu/Homer/iliad.mb.txt').text
```

全文包含我们希望从计数中排除的版权信息。它由一个页眉和一个页脚组成，与正文由一条虚线分隔。我们使用正则表达式提取叙述部分：

```python
text = re.search(r'^-+$(.+)^-+$',
                 text_copyright, re.M | re.S).group(1).strip()
```

在该文本上运行程序，并将输出限制为10个最频繁的单词，我们得到：

```
the    9948
and    6624
of     5606
to     3329
he     2905
his    2537
in     2242
him    1868
you    1810
a      1807
```

#### 9.4.3 计数器类

在文本处理中，统计词频是一项非常常见的操作。在上一节中，我们编写了一个函数来完成这项工作。我们在第2.16.3节中已经看到，Python还有一个专门的`Counter`类可以完成此任务，这将为我们节省时间。我们使用单词列表作为参数创建一个`Counter`对象：

```
from collections import Counter

words = tokenize(text)
word_freqs = Counter(words)
```

与我们最初的计数函数一样，`Counter`对象是一个字典，其中键是单词，值是频率。

```
>>> word_freqs['hector']
480
```

在第2.16.3节中，我们还看到，与普通字典不同，访问一个不存在的键不会抛出异常：

```
>>> word_freqs['computer']
0
```

但它不会在计数器中创建该键：

```
>>> 'computer' in word_freqs
False
```

最常见的n个单词与我们自己的字典结果相同：

```
>>> word_freqs.most_common(5)
[('the', 9948),
 ('and', 6624),
 ('of', 5606),
 ('to', 3329),
 ('he', 2905)]
```

#### 9.4.4 使用Unix统计词频的速成程序

最后，让我们使用Unix工具来统计词频。在他著名的专栏《编程珠玑》中，Bentley等人（1986）提出了以下问题：

> 给定一个文本文件和一个整数$k$，按频率降序打印文件中出现次数最多的$k$个单词（及其出现次数）。

Bentley收到了两个解决方案：一个来自著名的$\TeX$发明者Donald Knuth，另一个来自Unix管道的开发者Doug McIlroy的评论形式。Knuth发送了一个8页的程序，而McIlroy提出了一个引人注目的六行Unix shell脚本。$^1$ 我们在此重现它（稍作修改）：

```
1. tr -cs 'A-Za-z' '\n' <input_file |
```

将`input_file`中的文本分词，每行一个单词。这个转写命令是六个命令中最复杂的。

(a) `tr`有两个参数`search_list`和`replacement_list`。它将`search_list`中所有字符的出现替换为`replacement_list`中对应的字符：`search_list`中的第一个字符被`replacement_list`中的第一个字符替换，依此类推。例如，指令`tr 'ABC' 'abc'`将$A$、$B$和$C$的出现分别替换为$a$、$b$和$c$。

(b) `tr`有一些选项：

- `d`删除`search_list`中在`replacement_list`中没有对应字符的任何字符；
- `c`转写属于`search_list`补集的字符。在对`search_list`取补后，如果`replacement_list`长度不同，则重复该`replacement_list`的最后一个字符以使长度相等；
- `s`将转写为相同字符的字符序列压缩（squeeze, squash）为单个实例。

命令

```
tr -d 'AEIOUaeiou'
```

删除所有元音字母，而

```
tr -cs 'A-Za-z' '\n'
```

将所有非字母字符替换为换行符。连续的转写换行符序列被缩减为单个换行符。

`tr`的输出被传递给下一个命令。

$^1$ Unix Bourne shell的作者Stephen Bourne提出了一个类似的脚本；参见Bourne (1982, pp. 196–197)。

2. `tr 'A-Z' 'a-z' |`
将大写字符转换为小写字母，并将输出传递给下一个命令。

3. `sort |`
对单词进行排序。相同的单词将被分组在相邻的行中。

4. `uniq -c |`
删除重复的行。相同的相邻行将被替换为单行。输出中的每个唯一行前面都会加上其在输入文件中的重复次数（-c）。

5. `sort -rn |`
按反向（-r）数字（-n）顺序排序。最频繁的单词将排在最前面。

6. `head -5`
打印文件的前五行（五个最频繁的单词）。

前两个`tr`命令没有考虑可能的重音字符。要纠正这一点，我们只需修改字符列表并包含重音符号。尽管如此，我们可以将该脚本直接应用于英语文本。在小说《一九八四》（Orwell 1949）上，输出是：

```
6518 the
3491 of
2576 a
2442 and
2348 to
```

### 9.5 文档检索与排序

20世纪90年代中期万维网的出现，使得根据文档中包含的单词或短语自动检索数十亿文档成为可能。提供此类服务的公司很快成为互联网上最受欢迎的网站；截至今天，Google和Bing是最著名的。

网络搜索系统或搜索引擎基于“蜘蛛”或“爬虫”，它们访问互联网地址，跟踪遇到的链接，并收集它们遍历的所有页面。爬虫每月可以积累数十亿页面。

#### 9.5.1 文档索引

爬虫下载的所有页面都会被分词并进行全文索引。为了执行这第一步，索引器从集合中的所有文档中提取所有单词并构建一个字典。然后，它将字典中的每个单词链接到包含该单词的文档列表。这样的列表称为*倒排列表*，其中列表中的每个条目包含一个文档标识符和该单词在相应文档中的位置。由此产生的数据结构称为*倒排索引*，表9.6展示了包含两个文档的示例：
D1: Chrysler plans new investments in Latin America.
D2: Chrysler plans major investments in Mexico.

表9.6 一个倒排索引。字典中的每个单词都链接到一个倒排列表，该列表给出了集合中所有包含该单词的文档及其在文档中的位置。这里，位置是单词在文档中的索引。在示例中，一个单词在文档中最多出现一次。这可以很容易地推广到多次出现的情况。

| 单词 | 倒排列表 |
|---|---|
| America | (D1, 7) |
| Chrysler | (D1, 1) → (D2, 1) |
| In | (D1, 5) → (D2, 5) |
| Investments | (D1, 4) → (D2, 4) |
| Latin | (D1, 6) |
| Major | (D2, 3) |
| Mexico | (D2, 6) |
| New | (D1, 3) |
| Plans | (D1, 2) → (D2, 2) |

倒排索引非常像一本书的索引，只不过它考虑了所有单词。当用户请求一个特定单词时，搜索系统会返回包含该单词的页面。更完整的描述请参见Baeza-Yates和Ribeiro-Neto (2011)以及Manning等人 (2008)。

#### 9.5.2 在Python中构建倒排索引

为了表示倒排索引，我们将使用一个字典，其中集合中的单词是键，倒排列表是值。此外，我们将在倒排列表中增加单词在每个文档中的位置。我们还将倒排列表表示为字典，其中键是文档标识符，值是位置列表：

```
{
    index[word1]: {doc_1: [pos1, pos2, ...], ..., doc_n: [pos1, ...]},
    index[word2]: {doc_1: [pos1, pos2, ...], ..., doc_n: [pos1, ...]},
    ...
}
```

让我们首先编写两个函数来索引单个文档。我们使用第9.2.1节中的分词器提取单词，但使用`finditer()`而不是`findAll()`来返回匹配对象。我们将使用这些匹配对象来提取单词位置。

```
def tokenize(text):
    """
    使用字母将文本分割成单词。
    返回匹配对象列表
    """
    words = re.finditer(r'\p{L}+', text)
    return words
```

一旦文本被分词，我们就可以构建索引。我们将位置定义为从文件开头开始的字符数，并将它们存储在列表中：

```
def text_to_idx(words):
    """
    从匹配对象列表构建索引
    """
    word_idx = {}
    for word in words:
        try:
            word_idx[word.group()].append(word.start())
        except:
            word_idx[word.group()] = [word.start()]
    return word_idx
```

使用这两个函数，我们可以索引文档，例如狄更斯的《双城记》：²

```
>>> text = open('A Tale of Two Cities.txt').read().lower().strip()
>>> index = text_to_idx(tokenize(text))
```

并从索引中提取单词位置：

```
>>> index['congratulate']
[28076, 661716]
>>> index['deserve']
[269196, 618140, 669252]
>>> index['vendor']
[218582, 218631, 219234, 635168]
```

最后，我们收集狄更斯的书籍集合，并通过遍历文件列表来构建集合中所有书籍的索引：

```
master_index = {}
for file in corpus_files:
    text = open(file).read().lower().strip()
    words = tokenize(text)
    idx = text_to_idx(words)
    for word in idx:
        if word in master_index:
            master_index[word][file] = idx[word]
        else:
            master_index[word] = {}
            master_index[word][file] = idx[word]
```

应用此程序会生成一个主索引，通过它我们可以找到某个词（例如 *vendor*）在包含它的文档中的所有位置：

```
>>> master_index['vendor'] =
{'Dombey and Son.txt': [1080291],
'A Tale of Two Cities.txt': [218582, 218631, 219234, 635168],
'The Pickwick Papers.txt': [28715],
'Bleak House.txt': [1474429],
'Oliver Twist.txt': [788457]}
```

#### 9.5.3 将文档表示为向量

一旦建立索引，搜索引擎就会使用统计或流行度模型来比较、分类和排列文档。向量空间模型（Salton 1988）是实现这一目标的广泛使用的表示方法。其思想是将文档表示在一个以单词为轴的向量空间中。这样，文档就成了单词空间中的向量。由于单词顺序在表示中不起作用，它通常被称为*词袋*模型。

我们首先假设文档坐标是每个单词的出现次数。一个文档 $D$ 可以表示为：

$\mathbf{d} = (C(w_1), C(w_2), C(w_3), ..., C(w_n))$。

表 9.7 显示了表示第 9.5.1 节示例的文档向量，表 9.8 显示了一个表示文档集合的一般矩阵，其中每个单元格 $(w_i, D_j)$ 包含单词 $w_i$ 在文档 $D_j$ 中的频率。

**表 9.7** 表示第 9.5.1 节中两个文档的向量。单词已规范化为小写字母

| D#\ Words | America | Chrysler | In | Investments | Latin | Major | Mexico | New | Plans |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| 2 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |

**表 9.8** 词-文档矩阵。每个单元格 $(w_i, D_j)$ 包含单词 $w_i$ 在文档 $D_j$ 中的频率

| D#\Words | $w_1$ | $w_2$ | $w_3$ | ... | $w_m$ |
|---|---|---|---|---|---|
| $D_1$ | $C(w_1, D_1)$ | $C(w_2, D_1)$ | $C(w_3, D_1)$ | ... | $C(w_m, D_1)$ |
| $D_2$ | $C(w_1, D_2)$ | $C(w_2, D_2)$ | $C(w_3, D_2)$ | ... | $C(w_m, D_2)$ |
| ... | | | | | |
| $D_n$ | $C(w_1, D_n)$ | $C(w_2, D_n)$ | $C(w_3, D_n)$ | ... | $C(w_m, D_n)$ |

使用向量空间模型，我们可以通过两个文档 $D$ 和 $Q$ 在向量空间中形成的角度来衡量它们之间的相似度。在实践中，计算代表 $Q$ 的向量 $\mathbf{q}$ 和代表 $D$ 的向量 $\mathbf{d}$ 之间夹角的余弦值更为容易，其定义为：

$$\cos(\mathbf{q}, \mathbf{d}) = \frac{\mathbf{q} \cdot \mathbf{d}}{||\mathbf{q}|| \cdot ||\mathbf{d}||} = \frac{\sum_{i=1}^{n} q_i d_i}{\sqrt{\sum_{i=1}^{n} q_i^2} \sqrt{\sum_{i=1}^{n} d_i^2}}.$$

余弦值的范围从 0（表示文档非常不同）到 1（表示文档非常相似或完全相同）。

#### 9.5.4 向量坐标

事实上，大多数时候，用作向量坐标的粗略词频计数会被一个更精细的术语所取代：词频乘以逆文档频率，通常称为 $tf\text{-}idf$ 或 $tf \times idf$（Salton 1988）。为了研究其工作原理，让我们以短语 *internet in Somalia* 为例。

包含许多 *internet* 一词的文档可能比只包含一个的文档更相关。术语 $i$ 在文档 $j$ 中的频率反映了这一点。这是一种“质量”相关性。对于每个向量，词频 $tf_{i,j}$ 通常通过文档中所有术语的频率之和进行归一化，并定义为：

$$tf_{i,j} = \frac{t_{i,j}}{\sum_{i} t_{i,j}},$$

或定义为欧几里得范数：

$$tf_{i,j} = \frac{t_{i,j}}{\sqrt{\sum_{i} t_{i,j}^2}},$$

其中 $t_{i,j}$ 是术语 $i$ 在文档 $j$ 中的频率——即术语 $i$ 在文档 $j$ 中出现的次数。

我们也可以使用所有术语中的最大计数作为归一化因子，而不是求和。术语 $i$ 在文档 $j$ 中的词频然后定义为：

$$tf_{i,j} = \frac{t_{i,j}}{\max_{i} t_{i,j}}.$$

然而，由于 *internet* 是一个非常常见的词，它并不特殊。包含它的文档数量必须降低其重要性。这就是逆文档频率（Spärck Jones 1972）的作用：

$idf_i = \log \frac{N}{n_i}$

其中 $N$ 是集合中的文档总数——爬虫收集的总页面数——除以至少出现一次术语 $i$ 的页面数 $n_i$。*Somalia* 出现的文档可能比 *internet* 少，$idf_i$ 将给它一个机会。术语 $i$ 在文档 $j$ 中的最终权重定义为

$tf_{i,j} \times \log \frac{N}{n_i}$

在本节中，我们给出了 $tf\text{--}idf$ 的一个定义。事实上，这个公式可以根据应用而变化。Salton 和 Buckley（1987）报告了 287 个变体，并比较了它们各自的优点。BM25 和 BM25F（Zaragoza 等人，2004）是 $tf\text{--}idf$ 的扩展，它们考虑了文档长度。

#### 9.5.5 文档排序

用户可能会用几个词或一个短语查询搜索引擎。大多数系统随后会回答包含问题中所有单词和任何单词的页面。有些问题会返回数百甚至数千个有效文档。对文档进行排序包括使用余弦值将空间投影到问题单词的空间。使用此模型，更高的余弦值将表示更好的相关性。除了 $tf \times idf$，搜索系统可能采用启发式方法，例如给予页面标题中的单词更多权重（Mauldin 和 Leavitt 1994）。

谷歌的 PageRank 算法（Brin 和 Page 1998）使用了一种不同的技术，它考虑了页面的流行度。PageRank 考虑了“反向链接”，即指向页面的链接。其思想是，拥有许多反向链接的页面很可能是一个感兴趣的页面。每个反向链接都有一个特定的权重，这对应于它来源页面的排名。页面排名简单地定义为所有其反向链接排名的总和。一个页面的重要性通过其前向链接传播，并有助于它所指向的页面的流行度。每个这些前向链接的权重是页面排名除以外部链接的数量。排名在文档集合中传播，直到它们收敛。

### 9.6 文本分类

文本分类（或分类）是一项与排序相关的任务，但不是将文档与查询关联起来，而是为文本分配一个或多个类别。文本大小可以从几个词到整本书不等。

#### 9.6.1 语料库

文本分类中使用的语料库根据应用而异。在情感分析（或意见挖掘）中，目标是分类表达的判断或情感，例如，从消费者论坛收集的产品评论中。注释使用三个基本类别：积极、消极或中性。由电影评论组成的 IMDB 语料库是此类任务经常被引用的例子（Maas 等人，2011）；在垃圾邮件检测中，分类器将电子邮件消息分为两类：垃圾邮件或非垃圾邮件。SpamAssassin 公共邮件语料库是早期带有此类标签注释的消息集合。

路透社新闻文章语料库提供了另一个文本集合的例子，它也作为分类算法的标准化基准（Lewis 等人，2004）。该语料库包含 800,000 篇英文经济新闻稿和约 500,000 篇其他 13 种语言的新闻稿，其中每篇新闻稿都从 103 个预定义类别（例如：

- C11：战略/计划，
- C12：法律/司法，
- C13：监管/政策，
- C14：股票上市
- 等等）中手动注释一个或多个主题。

#### 9.6.2 使用 Scikit-Learn 构建分类器

使用手动分类的语料库，如路透社语料库，以及向量空间模型，我们可以应用监督机器学习技术来训练分类器（参见第 7.1 节）。训练过程使用文档的词袋表示，可以使用布尔特征、词频或 tf × idf 作为输入，以及它们的类别作为输出。

逻辑回归再次成为一种简单而有效的技术来进行文本分类。例如，LibShortText（Yu 等人，2013）是一个开源库，包含逻辑回归和不同类型的预处理和特征表示。

在本节中，我们将使用scikit-learn及其内置模块构建一个简单的文本分类器。作为语料库，我们将使用荷马的《*伊利亚特*》和《*奥德赛*》，每部作品包含24卷书。我们将把每一卷视为一个文档。

第一步是将每卷书加载为字符串，并存储在一个名为`homer_corpus`的列表中。同时，我们将作品名称（伊利亚特或奥德赛）作为字符串存储在名为`homer_titles`的列表中。

语句`homer_corpus[0][:60]`返回列表中第一卷书的前60个字符：

```
Book I\n\nTHE GODS IN COUNCIL--MINERVA'S VISIT TO ITHACA--THE
```

而`homer_titles`包含这些书卷所属的作品：

```
['odyssey', 'odyssey', 'odyssey', 'odyssey', 'odyssey', ...
..., 'iliad', 'iliad', 'iliad', 'iliad', 'iliad', 'iliad']
```

在训练模型之前，我们使用scikit-learn的`train_test_split()`函数将语料库划分为训练集和测试集。由于语料库较小，我们将测试集的大小设置为20%：

```
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    homer_corpus,
    homer_titles,
    test_size=0.20)
```

`homer_corpus`列表包含字符串。我们需要将它们转换为数值表示。为此，我们应用两种转换来生成文档的词袋表示，两者都使用scikit-learn函数。第一种`CountVectorizer()`生成词频向量，第二种`TfidfTransformer()`生成tf-idf参数：

```
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.feature_extraction.text import TfidfTransformer

count_vect = CountVectorizer()
X_train_counts = count_vect.fit_transform(X_train)

tfidf_transformer = TfidfTransformer()
X_train_tfidf = tfidf_transformer.fit_transform(X_train_counts)
```

生成的矩阵`X_train_tfidf`的形状为(38, 8833)，这意味着我们有38卷书（文档），约占语料库的80%，以及8833个代表每卷书的单词行。

我们按照第7.11.1节的方式训练模型：

```
from sklearn.linear_model import LogisticRegression

clf = LogisticRegression().fit(X_train_tfidf, y_train)
```

并在测试集上进行评估。

在应用预测之前，我们必须将测试文档转换为数值向量：

```
X_test_counts = count_vect.transform(X_test)
X_test_tfidf = tfidf_transformer.transform(X_test_counts)
```

然后我们预测测试集并计算准确率得分：

```
from sklearn.metrics import accuracy_score

y_test_hat = clf.predict(X_test_tfidf)
accuracy_score(y_test, y_test_hat)
```

在这个小实验中，我们获得了100%的准确率，这可能是因为《*伊利亚特*》和《*奥德赛*》中的名称不同。

### 9.7 延伸阅读

分词和句子分割是自然语言处理中非常频繁的操作。尽管至关重要，但它们通常被视为技术细节，并未引起太多科学兴趣。尽管如此，有几个工具包提供了执行分词和句子检测的功能：

- 1. 自然语言工具包（NLTK）³和spaCy⁴是Python中流行的开源库。它们提供了一组分词器、分割器以及文档分类器；
- 2. Apache OpenNLP⁵是Java中一套完整的自然语言处理模块，其中还包括，*除其他外*，句子检测器、分词器和文档分类器。

由于每种语言的特殊性，开发基于规则的多语言分词器很困难。统计或机器学习方法不需要专家知识，只需要经过分割的语料库。Shao等人（2018）创建了这样一个基于机器学习的分词器，作者在通用依赖关系语料库上对其进行了训练。

自互联网诞生以来，文档的索引、检索和排名经历了惊人的增长，使搜索网站成为互联网上最受欢迎的服务。关于索引和信息检索技术的更完整综述，请参见Manning等人（2008）或Baeza-Yates和Ribeiro-Neto（2011）。

将查询与使用tf-idf向量化的文档进行比较涉及计算与文档数量一样多的余弦值。这对于大型语料库来说是不可行的。加速此过程的一个解决方案是将文档向量存储在向量数据库中，并使用近似比较算法，如Faiss（Johnson等人，2019）。

Lucene⁶是一个用Java编写的流行开源索引器，带有Python API。它被用于Twitter和维基百科等数十个网站，以执行搜索和信息检索。

³ https://www.nltk.org/.
⁴ https://spacy.io/.
⁵ https://opennlp.apache.org/.
⁶ https://lucene.apache.org/.

## 第10章
词序列

> 由此我们发现，如果一个事件连续发生了任意多次，那么它下一次发生的概率等于该次数加一，除以该次数加二。例如，假设历史的最早时期是五千年前，即1826213天前，而太阳在此期间每二十四小时周期内都持续升起，那么有1826214比1的赔率赌它明天还会升起。

皮埃尔-西蒙·拉普拉斯。《*概率哲学随笔*》。1840年。
参见第10.4.2节的解释。

### 10.1 建模词序列

我们在第3章《*语料库处理工具*》中看到，词语有特定的使用语境。像*strong*和*tea*或*powerful*和*computer*这样的词对并非随机组合，而是偏好选择的结果。母语者会自然地使用它们，而学习者则必须从书籍——词典——中学习，这些词典明确列出了它们。同样，*rider*和*writer*这两个词在美式英语中发音非常相似，但它们很可能与不同的周围词语一起出现。因此，听到一个模糊的语音序列时，听者会排除不太可能的*rider of books*或*writer of horses*，而更倾向于*writer of books*或*rider of horses*（Church和Mercer，1993）。

在词典编纂中，提取重复出现的词对——搭配——对于找到一个词的可能语境并引用其真实用例至关重要。在语音识别中，词序列的统计估计——也称为**语言模型**——是识别过程的关键部分。语音识别系统的语言模型组件使系统能够根据先前的词序列预测下一个词：例如，*the writer of books, novels, poetry*等，而不是*the writer of hooks, nobles, poultry*。

了解词频和词序列频率在语言处理的许多领域都至关重要，这些领域超越了语音识别和词典编纂。在本章中，我们将介绍从语料库中获取词频和构建语言模型的技术。我们还将描述一组相关概念，这些概念对于理解它们至关重要。

### 10.2 N元语法

搭配和语言模型使用相邻词对的频率：例如，**二元语法**，即文本中有多少个*of the*；词三元组：**三元语法**；以及更一般地，固定长度为*n*个词的序列：*n*-元语法。在词汇统计中，单个词被称为**一元语法**。
Jelinek（1990）用以下句子举例说明了语料库统计和三元语法：
> We need to resolve all of the important issues within the next two days
该句子选自IBM办公室通信的9000万词语料库。表10.1显示了该句子的每个词、它在语料库中的排名，以及根据三元语法、二元语法和一元语法概率的线性组合，排名在它之前的其他词。在这个语料库中，*We*是句子开头第九个最可能的词。更可能的词是*The*、*This*等。在*We*之后，*need*是第七个最可能的词。更可能的二元语法是*We are*、*We will*、*We the*、*We would*.... 知道已经写了*We need*这两个词，*to*是紧随其后最可能的词。同样，*the*是跟在*all of*之后最可能的词。

| 词 | 排名 | 更可能的替代词 |
|---|---|---|
| *We* | 9 | *The This One Two A Three Please In* |
| *need* | 7 | *are will the would also do* |
| *to* | 1 | |
| *resolve* | 85 | *have know do...* |
| *all* | 9 | *the this these problems...* |
| *of* | 2 | *the* |
| *the* | 1 | |
| *important* | 657 | *document question first...* |
| *issues* | 14 | *thing point to...* |
| *within* | 74 | *to of and in that...* |
| *the* | 1 | |
| *next* | 2 | *company* |
| *two* | 5 | *page exhibit meeting day* |
| *days* | 5 | *weeks years pages months* |

#### 10.2.1 使用 Python 计数二元组

我们计数二元组的方式与计数一元组相同。唯一的区别在于，我们使用的是相邻词对，而非单个词。我们使用切片表示法 `words[i:i+2]` 来提取这些词对 $(w_i, w_{i+1})$，该表示法会生成一个包含两个字符串的列表。与一元组一样，我们将二元组用作字典的键，将其频率用作值。因此，我们需要确保为此使用正确的数据类型。Python 字典只接受不可变结构作为键（参见第 2.6.7 节），因此我们将二元组转换为元组。我们使用列表推导式创建二元组列表：

```
bigrams = [tuple(words[idx:idx + 2])
           for idx in range(len(words) - 1)]
```

程序的其余部分与第 9.4.2 节中用于一元组的程序几乎相同。作为输入，我们使用相同的词列表和 `Counter` 来计数列表中的项目：

```
words = tokenize(text.lower())
bigrams = [tuple(words[idx:idx + 2])
           for idx in range(len(words) - 1)]
bigram_freqs = Counter(bigrams)
```

*《伊利亚特》* 中出现频率最高的五个二元组是：

```
>>> bigram_freqs.most_common(5)

[(('of', 'the'), 1239),
 (('son', 'of'), 825),
 (('to', 'the'), 582),
 (('and', 'the'), 518),
 (('in', 'the'), 500)]
```

二元组计数可以很容易地通过以下语句推广到 *n*-元组：

```
ngrams = [tuple(words[idx:idx + n])
          for idx in range(len(words) - n + 1)]
```

设置 $n = 3$，我们可以通过以下方式从 *《伊利亚特》* 中获取出现频率最高的五个三元组：

```
>>> Counter(ngrams).most_common(5)

[(('the', 'son', 'of'), 354),
 (('of', 'the', 'achaeans'), 203),
 (('son', 'of', 'atreus'), 118),
 (('son', 'of', 'peleus'), 98),
 (('the', 'trojans', 'and'), 94)]
```

#### 10.2.2 使用 Unix 计数二元组

使用第 9.4.4 节中的 Unix 工具，也很容易将计数从一元组扩展到二元组。我们首先需要创建一个文件，其中每行包含一个二元组：索引为 $i$ 和 $i + 1$ 的词位于同一行，用空格分隔。我们使用以下 Unix 命令：

1.  `tr -cs 'A-Za-z' '\n' < input_file > token_file`
    对输入进行分词，并创建一个包含一元组的文件。
2.  `tail +2 < token_file > next_token_file`
    创建第二个一元组文件，从第一个分词文件的第二个词开始（+2）。
3.  `paste token_file next_token_file > bigrams`
    将行（分词结果）成对合并。`bigrams` 的每一行包含索引为 $i$ 和 $i + 1$ 的词，用制表符分隔。
4.  然后我们像之前的脚本一样计数二元组。

### 10.3 词序列的概率模型

#### 10.3.1 最大似然估计

我们在表 10.1 中观察到，某些词序列比其他序列更可能出现。使用统计模型，我们可以量化这些观察结果。该模型将使我们能够为词序列分配概率，并预测序列中下一个词。

设 $S = w_1, w_2, \dots, w_i, \dots, w_n$ 为一个词序列。给定一个训练语料库，序列概率 $P(S)$ 的一个直观估计是字符串 $w_1, w_2, \dots, w_i, \dots, w_n$ 在语料库中的相对频率。这个估计被称为 *最大似然估计* (MLE)：

$$P_{\text{MLE}}(S) = \frac{C(w_1, \dots, w_n)}{N},$$

其中 $C(w_1, \dots, w_n)$ 是字符串 $w_1, w_2, \dots, w_i, \dots, w_n$ 在语料库中的频率或计数，$N$ 是长度为 $n$ 的字符串的总数。

然而，大多数时候，我们无法获得这个估计。即使语料库达到数十亿词，其规模也是有限的，我们不太可能总是找到我们正在寻找的确切序列。我们可以尝试简化计算，并使用链式法则将 $P(S)$ 进一步分解为：

$$\begin{aligned} P(S) &= P(w_1, \dots, w_n), \ &= P(w_1)P(w_2|w_1)P(w_3|w_1, w_2) \dots P(w_n|w_1, \dots, w_{n-1}), \ &= \prod_{i=1}^{n} P(w_i|w_1, \dots, w_{i-1}). \end{aligned}$$

乔治·奥威尔的 *《一九八四》* 中 $P(It, was, a, bright, cold, day, in, April)$ 的概率，对应于以 $It$ 开始句子的概率，然后在已知前面有 $It$ 的情况下出现 $was$ 的概率，接着在已知前面有 *It was* 的情况下出现 $a$ 的概率，依此类推，直到句子结束。它产生条件概率的乘积：

$$P(S) = P(It) \times P(was|It) \times P(a|It, was) \times P(bright|It, was, a) \times \dots \times P(April|It, was, a, bright, \dots, in).$$

为了估计 $P(S)$，我们需要知道一元组、二元组、三元组，到目前为止还不错，但还需要 4-元组、5-元组，甚至 8-元组的统计数据。当然，没有哪个语料库足够大来生成它们。一个实用的解决方案是将 $n$-元组的长度限制为 2 或 3，从而将其近似为二元组：

$$P(w_i|w_1, w_2, \dots, w_{i-1}) \approx P(w_i|w_{i-1}),$$

或三元组：

$$P(w_i|w_1, w_2, \dots, w_{i-1}) \approx P(w_i|w_{i-2}, w_{i-1}).$$

使用三元组语言模型，$P(S)$ 近似为：

$$P(S) \approx P(It) \times P(was|It) \times P(a|It, was) \times P(bright|was, a) \times \dots \times P(April|day, in).$$

使用二元组语法，句子概率的一般情况是：

$$P(S) \approx P(w_1) \prod_{i=2}^{n} P(w_i|w_{i-1}),$$

其估计为

$$P_{\text{MLE}}(w_i|w_{i-1}) = \frac{C(w_{i-1}, w_i)}{\sum_w C(w_{i-1}, w)} = \frac{C(w_{i-1}, w_i)}{C(w_{i-1})}.$$

类似地，三元组最大似然估计是：

$$P_{\text{MLE}}(w_i|w_{i-2}, w_{i-1}) = \frac{C(w_{i-2}, w_{i-1}, w_i)}{C(w_{i-2}, w_{i-1})}.$$

而 $n$-元组估计的一般情况是：

$$P_{\text{MLE}}(w_{i+n}|w_{i+1}, \dots, w_{i+n-1}) = \frac{C(w_{i+1}, \dots, w_{i+n})}{\sum_w C(w_{i+1}, \dots, w_{i+n-1}, w)} = \frac{C(w_{i+1}, \dots, w_{i+n})}{C(w_{i+1}, \dots, w_{i+n-1})}.$$

由于我们得到的概率通常非常低，在实际应用中，更安全的做法是将它们表示为对数的和。对于二元组，我们将使用：

$$\log P(S) \approx \log P(w_1) + \sum_{i=2}^{n} \log P(w_i|w_{i-1}),$$

或负对数似然 (NLL)：

$$NLL(P(S)) \approx -\log P(w_1) - \sum_{i=2}^{n} \log P(w_i|w_{i-1}),$$

来代替 $P(S)$。尽管如此，在接下来的章节中，由于我们的示例语料库非常小，我们将使用乘积来计算概率。

#### 10.3.2 在《一九八四》中使用最大似然估计

##### 训练和测试语言模型

在计算词序列的概率之前，我们必须训练语言模型。就像在我们的机器学习实验中一样，用于推导 $n$-元组频率的语料库通常被称为 **训练集**，而我们应用模型的语料库则被称为 **测试集**。这两个集合应该是不同的。如果我们对一个属于训练语料库的词序列应用语言模型，其概率将偏向于一个较高的值，因此是不准确的。训练集和测试集可以平衡，也可以不平衡，这取决于我们希望它们是针对特定任务的还是更通用的。

对于某些模型，我们需要优化参数以获得最佳结果。同样，如果我们在测试集上同时进行优化和评估，这将使结果产生偏差。因此，一些模型需要一个单独的 **验证集**，也称为 **开发集**，来微调其参数。

在某些情况下，特别是对于小型语料库，训练集和测试集之间的特定划分可能对结果产生很大影响。因此，最好使用不同的集合多次应用训练和测试过程，并对结果取平均值。该方法是将语料库随机分成两个集合。我们从训练集中学习参数，将模型应用于测试集，并使用新的随机划分重复该过程，例如十次。这种方法被称为 **交叉验证**，如果我们重复十次，则称为十折交叉验证。交叉验证平滑了语料库特定划分的影响；参见第 6.4.3 节。

##### 语料库的标记

大多数语料库都使用某种标记语言。*N*-gram 模型最常见的标记是句子分隔符 `<s>` 用于标记句子的开始，`</s>` 用于标记句子的结束。例如：

> <s> *It was a bright cold day in April* </s>

根据具体应用，这两个符号既可以像其他词符一样被计入 *n*-gram 频率，也可以被视为上下文线索。上下文线索是出现在概率条件部分但永远不会被预测的词汇项——它们从不出现在右侧部分。在许多模型中，`<s>` 是上下文线索，而 `</s>` 是词汇表的一部分。我们将在接下来的例子中采用这一约定。

##### 词汇表

我们定义了使用预定且有限词汇集的语言模型。在现实中情况并非如此，模型必须处理词汇表外（OOV）的单词。训练语料库通常包含数百万甚至数十亿个单词。然而，无论语料库规模多大，它永远无法完全覆盖词汇表。一些在训练语料库中未见过的单词很可能出现在测试集中。此外，罕见词的频率也不可靠。

处理 OOV 单词主要有两种方法：

- 第一种方法假设一个**封闭词汇表**。训练集和测试集中的所有单词都是预先已知的。根据语言模型的设置，词汇表外的任何单词将被丢弃或导致错误。这种方法用于某些应用，如设备的语音控制。
- **开放词汇表**则为新单词的出现做了规定，使用一个特定符号 `<UNK>`，称为未知词符。所有的 OOV 单词在训练集和测试集中都被映射到 `<UNK>`。

词汇表本身可以来自外部词典，也可以直接从训练集中提取。在这种情况下，通常会排除罕见词，特别是那些只出现一次的词——即 *hapax legomena*（一次词）。词汇表将由语料库中最常见的词符类型组成，例如，最常见的 20,000 个词符类型。其他未见过或频率低于某个截止值（1、2 或最多 5）的单词将被映射到 `<UNK>`。

##### 计算句子概率

我们在一个非常小的语料库（由《一九八四》的三章组成）上训练了一个二元语言模型。我们将附录“新话原则”作为测试集，并从中选取了这个句子：

> <s> A good deal of the literature of the past was, indeed, already being transformed in this way </s>

我们首先对文本进行了规范化处理：创建了一个每行一个句子的文件。我们自动插入了分隔符 `<s>` 和 `</s>`。我们移除了标点符号、括号、引号、星号、破折号、制表符和双空格。我们将所有单词设置为小写。我们统计了单词数量，并生成了一个包含一元和二元计数的文件。

训练语料库有 115,212 个单词；8,635 个词符类型，其中包括 3,928 个一次词；以及 49,524 个二元组，其中 37,365 个二元组的频率为 1。表 10.2 显示了测试句子中单词的一元和二元频率。

表 10.2 一元和二元频率。我们在单词计数中排除了 `<s>` 符号

| $w_i$ | $C(w_i)$ | #words | $P_{MLE}(w_i)$ | $w_{i-1}, w_i$ | $C(w_{i-1}, w_i)$ | $C(w_{i-1})$ | $P_{MLE}(w_i|w_{i-1})$ |
|---|---|---|---|---|---|---|---|
| `<s>` | 7072 | – | – | – | – | – | – |
| a | 2482 | 108,140 | 0.023 | `<s>` a | 133 | 7072 | 0.019 |
| good | 53 | 108,140 | 0.00049 | a good | 14 | 2482 | 0.006 |
| deal | 5 | 108,140 | $4.62 \times 10^{-5}$ | good deal | 0 | 53 | 0.0 |
| of | 3310 | 108,140 | 0.031 | deal of | 1 | 5 | 0.2 |
| the | 6248 | 108,140 | 0.058 | of the | 742 | 3310 | 0.224 |
| literature | 7 | 108,140 | $6.47 \times 10^{-5}$ | the literature | 1 | 6248 | 0.00016 |
| of | 3310 | 108,140 | 0.031 | literature of | 3 | 7 | 0.429 |
| the | 6248 | 108,140 | 0.058 | of the | 742 | 3310 | 0.224 |
| past | 99 | 108,140 | 0.00092 | the past | 70 | 6248 | 0.011 |
| was | 2211 | 108,140 | 0.020 | past was | 4 | 99 | 0.040 |
| indeed | 17 | 108,140 | 0.00016 | was indeed | 0 | 2211 | 0.0 |
| already | 64 | 108,140 | 0.00059 | indeed already | 0 | 17 | 0.0 |
| being | 80 | 108,140 | 0.00074 | already being | 0 | 64 | 0.0 |
| transformed | 1 | 108,140 | $9.25 \times 10^{-6}$ | being transformed | 0 | 80 | 0.0 |
| in | 1759 | 108,140 | 0.016 | transformed in | 0 | 1 | 0.0 |
| this | 264 | 108,140 | 0.0024 | in this | 14 | 1759 | 0.008 |
| way | 122 | 108,140 | 0.0011 | this way | 3 | 264 | 0.011 |
| `</s>` | 7072 | 108,140 | 0.065 | way `</s>` | 18 | 122 | 0.148 |

句子中的所有单词都已在训练语料库中见过，我们可以使用一元相对频率来计算其概率估计：

$$P(S) \approx P(a) \times P(good) \times \dots \times P(way) \times P(</s>),$$
$$\approx 3.67 \times 10^{-48}.$$

由于 $P(<s>)$ 是一个常数，无论我们使用一元还是二元，它都会以相同的因子缩放所有句子，因此我们在计算 $P(S)$ 时将其排除。二元估计定义为：

$$P(S) \approx P(a|<s>) \times P(good|a) \times \dots \times P(way|this) \times P(</s>|way).$$

其概率为零。这是由于**数据稀疏**：语料库不够大，无法以现实的估计覆盖所有二元组。我们将在下一节中看到如何处理它们。

### 10.4 平滑 $N$-Gram 概率

#### 10.4.1 数据稀疏

使用最大似然估计的方法有一个明显的缺点，因为训练语料库的大小不可避免地有限。给定一个包含 20,000 个词符类型的词汇表，潜在的二元组数量为 $20,000^2 = 400,000,000$，而三元组则达到了天文数字 $20,000^3 = 8,000,000,000,000$。目前还没有任何语料库的规模能够覆盖相应的单词组合。

在潜在的 $n$-gram 集合中，有些几乎不可能出现，除非是机器生成的随机序列；另一些则只是在语料库中未被观察到。这种现象被称为**数据稀疏**，而最大似然估计器没有提供如何估计其概率的线索。

在本节中，我们将介绍**平滑**技术来估计未见过的 $n$-gram 的概率。由于给定长度的所有 $n$-gram 的概率之和为 1，平滑技术也必须重新分配已观察到的 $n$-gram 的概率。平滑将一部分概率质量分配给未见过的 $n$-gram，作为交换，它从其他 $n$-gram 中转移或**折扣**了这部分概率。

#### 10.4.2 拉普拉斯法则

拉普拉斯法则（Laplace 1820, p. 17）可能是已发表的处理数据稀疏问题的最古老方法。它只是简单地将所有计数加一。因此，一些作者也称其为加一法。

262

10 词序列

表 10.3 使用拉普拉斯法则的二元组频率

| $w_{i-1}, w_i$ | $C(w_{i-1}, w_i) + 1$ | $C(w_{i-1}) + |V|$ | $P_{Lap}(w_i|w_{i-1})$ |
| :--- | :--- | :--- | :--- |
| `<s>` a | 133 + 1 | 7072 + 8635 | 0.0085 |
| a good | 14 + 1 | 2482 + 8635 | 0.0013 |
| good deal | 0 + 1 | 53 + 8635 | 0.00012 |
| deal of | 1 + 1 | 5 + 8635 | 0.00023 |
| of the | 742 + 1 | 3310 + 8635 | 0.062 |
| the literature | 1 + 1 | 6248 + 8635 | 0.00013 |
| literature of | 3 + 1 | 7 + 8635 | 0.00046 |
| of the | 742 + 1 | 3310 + 8635 | 0.062 |
| the past | 70 + 1 | 6248 + 8635 | 0.0048 |
| past was | 4 + 1 | 99 + 8635 | 0.00057 |
| was indeed | 0 + 1 | 2211 + 8635 | 0.000092 |
| indeed already | 0 + 1 | 17 + 8635 | 0.00012 |
| already being | 0 + 1 | 64 + 8635 | 0.00011 |
| being transformed | 0 + 1 | 80 + 8635 | 0.00011 |
| transformed in | 0 + 1 | 1 + 8635 | 0.00012 |
| in this | 14 + 1 | 1759 + 8635 | 0.0014 |
| this way | 3 + 1 | 264 + 8635 | 0.00045 |
| way `</s>` | 18 + 1 | 122 + 8635 | 0.0022 |

拉普拉斯想要估计太阳明天升起的概率，他设想了这个法则：他将两个事件计数（升起和不升起）任意设为一，然后用相应的观察结果递增它们。从时间开始，人类每天都看到太阳升起。拉普拉斯从他所认为的最古老的历史时期推导出这个事件的频率：5000 年或 1,826,213 天。由于没有人观察到太阳不升起，他得出太阳明天升起的机会是 1,826,214 比 1。

拉普拉斯法则指出，未见过的 $n$-gram 的频率等于 1，二元概率的一般估计为：

$$P_{Laplace}(w_i|w_{i-1}) = \frac{C(w_{i-1}, w_i) + 1}{\sum_w (C(w_{i-1}, w) + 1)} = \frac{C(w_{i-1}, w_i) + 1}{C(w_{i-1}) + |V|},$$

其中 $|V|$ 是词汇表的基数，即词符类型的数量。分母的修正对于使概率之和等于 1 是必要的。

使用拉普拉斯法则，我们可以使用二元组来计算句子概率（表 10.3）：

$$P_{Laplace}(S) \approx P(a|<s>) \times P(good|a) \times \ldots \times P(</s>|way),$$
$$\approx 4.62 \times 10^{-57}.$$

拉普拉斯方法易于理解和实现。然而，它有一个明显的缺点：它将大量的概率转移到未见过的 *n*-gram 上，并赋予它们相当的重要性。不太可能出现的二元组 *the of* 的频率将为1，是更常见的 *this way* 的四分之一。

**折扣**值是平滑后的频率与其在语料库中实际计数之间的比率。二元组 *this way* 被折扣了 0.011/0.00045 = 24.4，以便为未见过的二元组腾出空间。这是不现实的，显示了该方法的主要缺点。对于这个小语料库，应用于二元组的拉普拉斯规则产生的结果与我们期望的相反。它并没有提高句子概率超过一元组。这意味着二元组语言模型比单词在句子中随机出现还要差。

如果加1太多，为什么不试试更少的值，比如0.5？这就是Lidstone规则的思想。这个值记为 $\lambda$。新公式变为：

$$P_{\text{Lidstone}}(w_i|w_{i-1}) = \frac{C(w_{i-1}, w_i) + \lambda}{C(w_{i-1}) + \lambda|V|},$$

然而，这并没有带来太大的改进。

#### 10.4.3 Good–Turing 估计

Good–Turing 估计（Good 1953）是最有效的平滑方法之一。与拉普拉斯规则一样，它通过折扣来重新估计语料库中观察到的 *n*-gram 的计数，并将削减的概率质量转移到未见过的二元组上。然而，折扣因子是可变的，取决于 *n*-gram 在语料库中出现的次数。对于出现一次的 *n*-gram 会有一个特定的折扣值，对于出现两次的二元组有另一个值，对于出现三次的有第三个值，依此类推。

让我们用 $N_c$ 表示在语料库中恰好出现 $c$ 次的 *n*-gram 的数量。$N_0$ 是未见过的 *n*-gram 的数量，$N_1$ 是出现一次的 *n*-gram 的数量，$N_2$ 是出现两次的 *n*-gram 的数量，依此类推。如果我们考虑二元组，$N_0$ 的值是 $|V|^2$ 减去我们见过的所有二元组。

Good–Turing 方法使用以下公式重新估计出现 $c$ 次的 *n*-gram 的频率：

$$c^* = (c + 1)\frac{E(N_{c+1})}{E(N_c)},$$

其中 $E(x)$ 表示随机变量 $x$ 的期望。这个公式通常近似为：

$$c^* = (c + 1)\frac{N_{c+1}}{N_c}.$$

为了理解这个公式是如何设计的，让我们以未见过的二元组为例，其中 $c = 0$。假设我们抽取一系列二元组来构建训练语料库，而我们抽取的最后一个二元组之前未见过。从这一刻起，它在训练语料库中出现了一次，而处于相同情况的二元组计数是 $N_1$。使用最大似然估计，抽取这样一个未见过的二元组的概率是出现一次的二元组计数除以到目前为止见过的二元组总数：$N_1/N$。我们通过将这个项除以未见过的二元组计数，得到抽取一个特定未见过的二元组的概率：

$$\frac{1}{N} \times \frac{N_1}{N_0}.$$

因此，未见过的 $n$-gram 的 Good–Turing 重新估计计数是 $c^* = \frac{N_1}{N_0}$。
类似地，对于在训练语料库中见过一次的 $n$-gram，我们将有 $c^* = \frac{2N_2}{N_1}$。
《一九八四》中的三章包含 37,365 个唯一的二元组和 5820 个出现两次的二元组。其 8635 个词的词汇表生成了 $8635^2 = 74,563,225$ 个二元组，其中 74,513,701 个未见过。Good–Turing 方法将每个未见过的二元组的频率重新估计为 37,365/74,513,701 = 0.0005，将唯一的二元组重新估计为 $2 \times (5820/37,365) = 0.31$。表 10.4 显示了高达 9 的 $n$-gram 的完整重新估计频率。

实际上，只有高值的 $N_c$ 是可靠的，这对应于低值的 $c$。此外，超过某个阈值后，大多数频率的频率将等于零。因此，Good–Turing 估计应用于 $c < k$，其中 $k$ 是一个常数，设置为 5、6、... 或 10。其他计数不重新估计。详见 Katz (1987)。

$n$-gram 的概率由以下公式给出：

$$P_{GT}(w_1, \ldots, w_n) = \frac{c^*(w_1, \ldots, w_n)}{N},$$

其中 $c^*$ 是 $w_1 \ldots w_n$ 的重新估计计数，$N$ 是语料库中 $n$-gram 的原始计数。条件频率是

$$P_{GT}(w_n|w_1, \ldots, w_{n-1}) = \frac{c^*(w_1, \ldots, w_n)}{C(w_1, \ldots, w_{n-1})}.$$

表 10.5 显示了条件概率，其中只有小于 10 的频率被重新估计。使用二元组的句子概率是 $2.56 \times 10^{-50}$。这比使用拉普拉斯规则要好，但由于语料库非常小，仍然大于一元组概率。

**表 10.4** 二元组的重新估计频率

| 出现频率 | $N_c$ | $c^*$ |
| :--- | :--- | :--- |
| 0 | 74,513,701 | 0.0005 |
| 1 | 37,365 | 0.31 |
| 2 | 5820 | 1.09 |
| 3 | 2111 | 2.02 |
| 4 | 1067 | 3.37 |
| 5 | 719 | 3.91 |
| 6 | 468 | 4.94 |
| 7 | 330 | 6.06 |
| 8 | 250 | 6.44 |
| 9 | 179 | 8.94 |

**表 10.5** 使用 Good–Turing 方法的条件频率。当频率大于 9 时，我们没有重新估计

| $w_{i-1}, w_i$ | $C(w_{i-1}, w_i)$ | $c^*(w_{i-1}, w_i)$ | $C(w_{i-1})$ | $P_{GT}(w_i|w_{i-1})$ |
| :--- | :--- | :--- | :--- | :--- |
| <s> a | 133 | 133 | 7072 | 0.019 |
| a good | 14 | 14 | 2482 | 0.006 |
| good deal | 0 | 0.0005 | 53 | $9.46 \times 10^{-6}$ |
| deal of | 1 | 0.31 | 5 | 0.062 |
| of the | 742 | 742 | 3310 | 0.224 |
| the literature | 1 | 0.31 | 6248 | $4.99 \times 10^{-5}$ |
| literature of | 3 | 2.02 | 7 | 0.29 |
| of the | 742 | 742 | 3310 | 0.224 |
| the past | 70 | 70 | 6248 | 0.011 |
| past was | 4 | 3.37 | 99 | 0.034 |
| was indeed | 0 | 0.0005 | 2211 | $2.27 \times 10^{-7}$ |
| indeed already | 0 | 0.0005 | 17 | $2.95 \times 10^{-5}$ |
| already being | 0 | 0.0005 | 64 | $7.84 \times 10^{-6}$ |
| being transformed | 0 | 0.0005 | 80 | $6.27 \times 10^{-6}$ |
| transformed in | 0 | 0.0005 | 1 | 0.00050 |
| in this | 14 | 14 | 1759 | 0.008 |
| this way | 3 | 2.02 | 264 | 0.0077 |
| way </s> | 18 | 18 | 122 | 0.148 |

### 10.5 使用可变长度的 $N$-Gram

在上一节中，我们使用平滑技术来重新估计恒定长度的 $n$-gram 的概率，无论它们是否出现在训练语料库中。这些技术的一个特点是，它们为所有未见过的 $n$-gram 分配相同的概率。

另一种策略是依赖于观察到的但长度较短的序列的频率：$n - 1$、$n - 2$ 等等。与平滑相反，每个未见过的 $n$-gram 的估计将特定于它包含的单词。在本节中，我们介绍两种技术：线性插值和 Katz 的回退模型。

#### 10.5.1 线性插值

线性插值，也称为删除插值（Jelinek and Mercer 1980），线性地组合了从长度 1 到 $n$ 的最大似然估计。对于三元组，它对应于：

$P_{\text{Interpolation}}(w_n|w_{n-2}, w_{n-1}) = \lambda_3 P_{\text{MLE}}(w_n|w_{n-2}, w_{n-1}) + \lambda_2 P_{\text{MLE}}(w_n|w_{n-1}) + \lambda_1 P_{\text{MLE}}(w_n)$,

其中 $0 \le \lambda_i \le 1$ 且 $\sum_{i=1}^3 \lambda_i = 1$。

这些值可以是常数并手动设置，例如，$\lambda_3 = 0.6$、$\lambda_2 = 0.3$ 和 $\lambda_1 = 0.1$。它们也可以从语料库中训练和优化（Jelinek 1997）。
表 10.6 显示了使用 $\lambda_2 = 0.7$ 和 $\lambda_1 = 0.3$ 的二元组插值概率。使用这些插值的句子概率是 $9.46 \times 10^{-45}$。

**表 10.6** 使用公式 $\lambda_2 P_{\text{MLE}}(w_i|w_{i-1}) + \lambda_1 P_{\text{MLE}}(w_i)$、$\lambda_2 = 0.7$ 和 $\lambda_1 = 0.3$ 的二元组插值概率。单词总数为 108,140

| $w_{i-1}, w_i$ | $C(w_{i-1}, w_i)$ | $C(w_{i-1})$ | $P_{\text{MLE}}(w_i|w_{i-1})$ | $P_{\text{MLE}}(w_i)$ | $P_{\text{Interp}}(w_i|w_{i-1})$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $<s>$ a | 133 | 7072 | 0.019 | 0.023 | 0.020 |
| a good | 14 | 2482 | 0.006 | 0.00049 | 0.0041 |
| good deal | 0 | 53 | 0.0 | $4.62 \times 10^{-5}$ | $1.38 \times 10^{-5}$ |
| deal of | 1 | 5 | 0.2 | 0.031 | 0.149 |
| of the | 742 | 3310 | 0.224 | 0.058 | 0.174 |
| the literature | 1 | 6248 | 0.00016 | $6.47 \times 10^{-5}$ | 0.000131 |
| literature of | 3 | 7 | 0.429 | 0.031 | 0.309 |
| of the | 742 | 3310 | 0.224 | 0.058 | 0.174 |
| the past | 70 | 6248 | 0.011 | 0.00092 | 0.00812 |
| past was | 4 | 99 | 0.040 | 0.020 | 0.0344 |
| was indeed | 0 | 2211 | 0.0 | 0.00016 | $4.71 \times 10^{-5}$ |
| indeed already | 0 | 17 | 0.0 | 0.00059 | 0.000177 |
| already being | 0 | 64 | 0.0 | 0.00074 | 0.000222 |
| being transformed | 0 | 80 | 0.0 | $9.25 \times 10^{-6}$ | $2.77 \times 10^{-6}$ |
| transformed in | 0 | 1 | 0.0 | 0.016 | 0.00488 |
| in this | 14 | 1759 | 0.008 | 0.0024 | 0.0063 |
| this way | 3 | 264 | 0.011 | 0.0011 | 0.00829 |
| way $<\text{/s}>$ | 18 | 122 | 0.148 | 0.065 | 0.123 |

我们现在可以理解为什么二元组 *we the* 在表 10.1 中排在 *we are* 和 *we will* 之后如此高的位置。虽然它在英语中可能出现，例如在美国宪法中，*We the people...*，但它并不是一个非常常见的组合。事实上，该估计是通过插值得到的，其中项 $\lambda_1 P_{\text{MLE}}(the)$ 由于 *the* 的高频而将该二元组提升到了顶部。

#### 10.5.2 回退

回退模型的思想是使用最长可用 $n$-gram 的频率，如果没有可用的 $n$-gram，则回退到 $(n-1)$-gram，然后到 $(n-2)$-gram，依此类推。如果 $n$ 等于 3，我们首先尝试三元组，然后是二元组，最后是一元组。对于二元组语言模型，回退概率可以表示为：

$$P_{\text{Backoff}}(w_i|w_{i-1}) = \begin{cases} P(w_i|w_{i-1}), & \text{if } C(w_{i-1}, w_i) \neq 0, \\ \alpha P(w_i), & \text{otherwise.} \end{cases}$$

到目前为止，这个模型还没有告诉我们如何估计公式右侧的 $n$-gram 概率。一个初步的想法是使用二元组和一元组的最大似然估计。当 $\alpha = 1$ 时，这对应于：

$$P_{\text{Backoff}}(w_i|w_{i-1}) = \begin{cases} P_{\text{MLE}}(w_i|w_{i-1}) = \frac{C(w_{i-1}, w_i)}{C(w_{i-1})}, & \text{if } C(w_{i-1}, w_i) \neq 0, \\ P_{\text{MLE}}(w_i) = \frac{C(w_i)}{\#\text{words}}, & \text{otherwise.} \end{cases}$$

表 10.7 显示了我们可以从小型语料库中推导出的概率估计。它们为我们的示例句子产生了 $2.11 \times 10^{-40}$ 的句子概率。

这种回退技术相对容易实现，Brants 等人 (2007) 将其应用于一个包含三万亿个词元的语料库上的 5-gram，回退因子 $\alpha = 0.4$。他们使用了递归定义：

$$P_{\text{Backoff}}(w_i|w_{i-k}, \dots, w_{i-1}) = \begin{cases} P_{\text{MLE}}(w_i|w_{i-k}, \dots, w_{i-1}), & \text{if } C(w_{i-k}, \dots, w_i) \neq 0, \\ \alpha P_{\text{Backoff}}(w_i|w_{i-k+1}, \dots, w_{i-1}), & \text{otherwise.} \end{cases}$$

然而，结果不是一个概率，因为所有概率的总和 $\sum_{w_i} P(w_i|w_{i-1})$ 可能大于 1。在下一节中，我们将描述 Katz (1987) 的回退模型，它为这个问题提供了一个高效而优雅的解决方案。

表 10.7 使用基本回退技术的概率估计

| $w_{i-1}, w_i$ | $C(w_{i-1}, w_i)$ | | $C(w_i)$ | $P_{\text{Backoff}}(w_i|w_{i-1})$ |
| :--- | :--- | :--- | :--- | :--- |
| $\langle s \rangle$ | | | 7072 | – |
| $\langle s \rangle$ $a$ | 133 | | 2482 | 0.019 |
| $a$ $good$ | 14 | | 53 | 0.006 |
| $good$ $deal$ | 0 | 回退 | 5 | $4.62 \times 10^{-5}$ |
| $deal$ $of$ | 1 | | 3310 | 0.2 |
| $of$ $the$ | 742 | | 6248 | 0.224 |
| $the$ $literature$ | 1 | | 7 | 0.00016 |
| $literature$ $of$ | 3 | | 3310 | 0.429 |
| $of$ $the$ | 742 | | 6248 | 0.224 |
| $the$ $past$ | 70 | | 99 | 0.011 |
| $past$ $was$ | 4 | | 2211 | 0.040 |
| $was$ $indeed$ | 0 | 回退 | 17 | 0.00016 |
| $indeed$ $already$ | 0 | 回退 | 64 | 0.00059 |
| $already$ $being$ | 0 | 回退 | 80 | 0.00074 |
| $being$ $transformed$ | 0 | 回退 | 1 | $9.25 \times 10^{-6}$ |
| $transformed$ $in$ | 0 | 回退 | 1759 | 0.016 |
| $in$ $this$ | 14 | | 264 | 0.008 |
| $this$ $way$ | 3 | | 122 | 0.011 |
| $way$ $\langle /s \rangle$ | 18 | | 7072 | 0.148 |

#### 10.5.3 Katz 回退模型

与第 10.5.1 节中的线性插值一样，回退结合了可变长度的 $n$-gram，同时保持概率总和为 1。这意味着对于二元组语言模型，我们需要对二元组估计进行折扣，为一元组腾出空间，然后对这些一元组进行加权，以确保概率总和等于 1。这正是 Katz 模型的定义，其中 Katz (1987) 用 Good-Turing 估计替换了二元组的最大似然估计：

$$P_{\text{Katz}}(w_i|w_{i-1}) = \begin{cases} \tilde{P}(w_i|w_{i-1}), & \text{if } C(w_{i-1}, w_i) \neq 0, \\ \alpha P(w_i), & \text{otherwise}. \end{cases}$$

我们首先使用 Good-Turing 估计对观察到的二元组进行折扣，

$$\tilde{P}(w_i|w_{i-1}) = \frac{c^*(w_{i-1}, w_i)}{C(w_{i-1})},$$

例如，使用我们句子的表 10.4 和 10.5 中的值。然后我们将剩余的概率质量分配给一元组。为了计算 $\alpha$，我们将 Katz 回退模型的两项相加：观察到的二元组的折扣概率，以及对于未见过的二元组，加权的一元组概率：

$$\sum_{w_i} P_{\text{Katz}}(w_i|w_{i-1}) = \sum_{w_i, C(w_{i-1}, w_i) > 0} \tilde{P}(w_i|w_{i-1}) + \alpha \sum_{w_i, C(w_{i-1}, w_i) = 0} P_{\text{MLE}}(w_i) = 1.$$

我们知道这个总和等于 1，我们从中推导出 $\alpha$：

$$\alpha = \alpha(w_{i-1}) = \frac{1 - \sum_{w_i, C(w_{i-1}, w_i) > 0} \tilde{P}(w_i|w_{i-1})}{\sum_{w_i, C(w_{i-1}, w_i) = 0} P_{\text{MLE}}(w_i)}.$$

对于三元组或更高阶的 $n$-gram，我们递归地应用 Katz 模型：

$$P_{\text{Katz}}(w_i|w_{i-2}, w_{i-1}) = \begin{cases} \tilde{P}(w_i|w_{i-2}, w_{i-1}), & \text{if } C(w_{i-2}, w_{i-1}, w_i) \neq 0, \\ \alpha(w_{i-2}, w_{i-1}) P_{\text{Katz}}(w_i|w_{i-1}), & \text{otherwise.} \end{cases}$$

#### 10.5.4 Kneser-Ney 平滑模型

Kneser-Ney 模型 (Ney et al. 1994) 是我们平滑概率估计的最后一种方法。$P_{KN}(w_i|w_{i-1})$ 由两项组成：

1.  第一项使用最大似然来估计存在时的二元组概率，减去一个折扣，为训练语料库中未见过的二元组腾出空间。我们通过取折扣值和 0 的最大值来确保第一项始终为正：

    $$\frac{\max(0, C(w_{i-1}, w_i) - \delta)}{C(w_{i-1})} \text{ with } 0 < \delta < 1.$$

2.  第二项 $P_{KN}(w_i)$ 衡量的是第二个词为 $w_i$ 的唯一二元组占所有唯一二元组的百分比。我们从语料库中至少出现一次的二元组集合计算它

    $$\{(w_k, w_{k+1}) : C(w_k, w_{k+1}) > 0\}$$

    并提取其中第二个词是 $w_i$ 的子集：$\{(w_k, w_i)\}$。$P_{KN}(w_i)$ 定义为它们基数的比率：

    $$P_{KN}(w_i) = \frac{|\{(w_k, w_i) : C(w_k, w_i) > 0\}|}{|\{(w_k, w_{k+1}) : C(w_k, w_{k+1}) > 0\}|}.$$

我们用 $\lambda_{w_{i-1}}$ 缩放这第二项。

最后，我们有：

$$P_{KN}(w_i|w_{i-1}) = \frac{\max(0, C(w_{i-1}, w_i) - \delta)}{C(w_{i-1})} + \lambda_{w_{i-1}} P_{KN}(w_i).$$

绝对折扣值 $\delta$ 是一个常数，例如 0.1，我们可以使用验证集对其进行优化。我们必须为所有词计算 $\lambda_{w_{i-1}}$ 值，以使 $P_{KN}(w_i|w_{i-1})$ 概率的总和为一。

Kneser-Ney 平滑模型在语言建模中表现出最佳性能，尤其是在小型语料库上。有关评估，请参见第 10.7 节。

### 10.6 工业 $N$-Gram

互联网使得汇集几年前无法想象的规模的 $n$-gram 集合成为可能。此类集合的例子包括 Google $n$-grams (Franz and Brants 2006) 和 Microsoft Web $n$-gram 服务 (Huang et al. 2010; Wang et al. 2010)。

Google $n$-grams 是从一个包含一万亿个词的语料库中提取的，包括一元组、二元组、三元组、4-gram 和 5-gram 计数。下面的摘录显示了一个三元组计数的示例：

```
ceramics collectables collectibles 55
ceramics collectables fine 130
ceramics collected by 52
ceramics collectible pottery 50
ceramics collectibles cooking 45
ceramics collection , 144
ceramics collection . 247
ceramics collection </S> 120
ceramics collection and 43
```

Google 和 Microsoft 这两家公司都在许多应用程序中使用这些 $n$-gram，并且也向公众开放。

### 10.7 语言模型的质量

#### 10.7.1 直观展示

我们可以计算任何长度序列或整个文本的概率。由于序列中的每个词都对应一个小于 1 的条件概率，乘积自然会随着序列长度的增加而减小。为了使其有意义，我们通常用序列中的词数对其进行平均，并提取其 $n$ 次方根。

这个度量，即序列 $L$ 的一种逐词概率，使用对数计算更为简便：

$$H(L) = -\frac{1}{n} \log_2 P(w_1, \dots, w_n).$$

我们已经看到，三元组比二元组是更好的预测器，而二元组又比一元组更好。这意味着，使用二元组模型计算出的非常长序列的概率通常会高于使用一元组模型计算出的概率。因此，对数度量会更低。

直观地说，这意味着 $H(L)$ 度量将成为语言模型的一个质量标志，其中较低的数值对应更好的模型。正如我们将在接下来的两节中看到的，这种直觉具有数学基础。

#### 10.7.2 熵率

我们在第4章《编码与标注方案》中使用了字符的熵。我们可以将其用于任何符号，如单词、二元组、三元组或任何 $n$ 元组。当我们用词序列的长度对其进行归一化时，我们定义了**熵率**：

$$H(L) = -\frac{1}{n} \sum_{w_1, \dots, w_n \in L} P(w_1, \dots, w_n) \log_2 P(w_1, \dots, w_n),$$

其中 $L$ 是所有长度为 $n$ 的可能序列的集合。

已经证明，当 $n \to \infty$ 或 $n$ 非常大且在某些条件下，我们有

$$H(L) = \lim_{n \to \infty} -\frac{1}{n} \sum_{w_1, \dots, w_n \in L} P(w_1, \dots, w_n) \log_2 P(w_1, \dots, w_n),$$
$$= \lim_{n \to \infty} -\frac{1}{n} \log_2 P(w_1, \dots, w_n),$$

这意味着我们可以从一个非常长的序列（理想情况下是无限长）来计算 $H(L)$，而不是对所有固定长度的序列求和。

#### 10.7.3 交叉熵

我们也可以使用交叉熵，它是在一个称为语言并由未知概率 $P$ 支配的文本与一个语言模型 $M$ 之间进行度量的。使用与第6章《信息论与机器学习主题》中相同的定义，$M$ 在 $P$ 上的交叉熵由下式给出：

$$H(P, M) = -\frac{1}{n} \sum_{w_1, \dots, w_n \in L} P(w_1, \dots, w_n) \log_2 M(w_1, \dots, w_n).$$

至于熵率，已经证明，在某些条件下

$$H(P, M) = \lim_{n \to \infty} -\frac{1}{n} \sum_{w_1, \dots, w_n \in L} P(w_1, \dots, w_n) \log_2 M(w_1, \dots, w_n),$$
$$= \lim_{n \to \infty} -\frac{1}{n} \log_2 M(w_1, \dots, w_n).$$

在应用中，我们通常使用从训练集导出的二元组或三元组模型 $M$，在由 $P$ 支配的测试集的完整词序列上计算交叉熵。

在第6章《信息论与机器学习主题》中，我们看到了不等式 $H(P) \leq H(P, M)$。这意味着交叉熵始终是 $H(P)$ 的一个上界。由于语言模型的目标是尽可能接近 $P$，因此最好的模型将是产生尽可能低值的模型。这构成了第10.7.1节中直觉性介绍的数学背景。

#### 10.7.4 困惑度

语言模型的困惑度定义为：

$$PP(P, M) = 2^{H(P, M)}.$$

困惑度被解释为一个词的平均*分支因子*：即跟在给定词后面的、统计加权的单词数量。困惑度等价于熵。困惑度的唯一优势在于它产生的数字对人类来说更易于理解。因此，它更常用于衡量语言模型的质量。与熵的情况一样，目标是最小化它：语言模型越好，困惑度越低。

### 10.8 从语言模型生成文本

在早期的语音识别系统中，给定一个词序列 $x_1, x_2, \dots, x_{i-1}$、一个词汇表 $V$ 和一个声学输入 $A$，语言模型有助于预测下一个词 $x_i$：

$$\arg \max_{x_i \in V} P(x_i | x_1, x_2, \dots, x_{i-1}, A),$$

这样我们就能得到最可能的序列。

在这个应用中，预测是以 $A$ 为条件的。我们可以将其搁置，只使用我们从语料库导出的 $n$ 元组语言模型来预测下一个词：

$$P(x_i | x_1, x_2, \dots, x_{i-1}).$$

通过将预测的词添加到现有序列中并重复此操作，我们将能够生成文本：

$$\begin{aligned} P(x_{i+1} | x_1, x_2, \dots, x_{i-1}, x_i), \ P(x_{i+2} | x_1, x_2, \dots, x_{i-1}, x_i, x_{i+1}), \ P(x_{i+3} | x_1, x_2, \dots, x_{i-1}, x_i, x_{i+1}, x_{i+2}), \ \dots \end{aligned}$$

但这仍然会相当乏味。给定一个起始词，可能是句子起始符号 <s>，并选择概率最高的下一个词，

$$\arg \max_{x_i \in V} P(x_i | x_1, x_2, \dots, x_{i-1}),$$

我们将总是生成相同的序列……

#### 10.8.1 使用多项式分布

另一个选择是根据我们语言模型的多项式分布来选择下一个词。也就是说，例如，如果一个词 $w$ 在语料库中有三个观察到的后续词 $w_a$、$w_b$ 和 $w_c$，且 $P(w_a|w) = 0.5$、$P(w_b|w) = 0.3$、$P(w_c|w) = 0.2$，那么我们将有50%的时间选择 $w_a$，30%的时间选择 $w_b$，20%的时间选择 $w_c$。然后我们将生成与训练语料库具有相同统计特性的文本。

要从一个实数值列表形式的分布中选择一个结果，例如 [0.5, 0.3, 0.2]，我们可以使用：

```
np.random.multinomial(1, distribution)
```

它将返回一个独热向量：50%的时间是 [1, 0, 0]，30%的时间是 [0, 1, 0]，20%的时间是 [0, 0, 1]。然后我们可以用 `np.argmax()` 提取词索引：

```
np.argmax(np.random.multinomial(1, distribution))
```

让我们以小写的*伊利亚特*语料库为例，并使用二元组来简化：

$P(x_i|x_{i-1})$

我们首先对文本进行分词，并将其存储在 `words` 列表中。我们计算一元组、二元组的频率，并使用以下代码计算条件概率：

```
unigram_freqs = Counter(words)

bigrams = [tuple(words[idx:idx + 2])
          for idx in range(len(words) - 1)]
bigram_freqs = Counter(bigrams)

cond_probs = {k: v/unigram_freqs[k[0]] for
              k, v in bigram_freqs.items()}
```

从序列中的最后一个词开始，比如 *Hector*，我们从语料库中估计

$P(x|hector)$

对于给定的词，我们使用以下代码提取条件概率：

```
def bigram_dist(word, cond_probs):
    bigram_cprobs = sorted(
        [(k, v) for k, v in cond_probs.items()
         if k[0] == word],
        key=lambda tup: tup[1], reverse=True)
    return bigram_cprobs
```

我们有184个二元组 (*hector*, *x*)，其中概率最高的五个是：

$P(\text{and}|\text{hector}) = 0.117,$
$P(\text{son}|\text{hector}) = 0.052,$
$P(\text{s}|\text{hector}) = 0.048,$
$P(\text{was}|\text{hector}) = 0.031,$
$P(\text{in}|\text{hector}) = 0.023.$

生成过程就很简单了。我们从一个词开始，这里是 *Hector*。然后我们运行一个循环，在循环中根据多项式分布选择下一个词，并用下一个词替换当前词：

```
print(start_word, end=' ')
current_word = start_word
for i in range(50):
    bigram_cprobs = bigram_dist(current_word, cond_probs)
    dist = [bigram_cprob[1] for bigram_cprob in bigram_cprobs]
    selected_idx = np.argmax(np.random.multinomial(1, dist))
    next_bigram_cprob = bigram_cprobs[selected_idx]
    current_word = next_bigram_cprob[0][1]
    print(current_word, end=' ')
```

这个循环每次运行时都会创建一个不同的文本：

> hector shouted to rush without a brave show but flow for his tail from their cave even for he killed in despair as luck will override fate of all gods who were thus beaten wild in all good was dead in spite him and called you are freshly come close to . . .

#### 10.8.2 变换分布

在上一节中，我们使用与训练语料库（即*伊利亚特*）相同的二元组分布生成了文本。我们可以对其进行变换，使其更具确定性或更具随机性。

Chollet (2021, pp. 369–373) 提出了一种使用幂函数对二元组的第二个词进行变换的方法，该函数具有这种特性。他将幂的倒数称为*温度*，*T*，指的是玻尔兹曼分布中的温度：

$$f_T(x) = x^{\frac{1}{T}}.$$

作为输入，我们取原始的二元组分布，对其进行变换，并进行归一化，使概率之和为1。

```python
def power_transform(distribution, T=0.5):
    new_dist = np.power(distribution, 1/T)
    return new_dist / np.sum(new_dist)
```

图10.1显示了不同温度下的幂函数。鉴于概率范围从0到1，温度为1时产生原始分布；低温会压缩低概率并增强高概率。这使得预测更具确定性。相反，高温会使分布均匀化，使预测更具随机性。

![](img/39cfff310d50245d61f3d39d37c665c1_297_0.png)

### 10.9 搭配

搭配是词语的反复组合。最早全面研究搭配的学者之一帕尔默（1933）将其定义为：

> 必须作为一个整体来学习，而非由其组成部分拼凑而成的两个或多个词的连续组合

或称为*词语的结合*。搭配在英语、法语、德语及其他语言中无处不在且具有任意性。最简单的搭配是固定的*n*元组，如 *The White House* 和 *Le Président de la République*。其他搭配则涉及一些形态或句法上的变化，例如美式英语中连接 *make* 和 *decision* 的搭配：*to make a decision*、*decisions to be made*、*make an important decision*。

搭配构成了词语偏好，这些偏好大多无法通过句法或语义推理轻易解释：它们仅仅是出于习惯用法。作为在日本的英语教师，帕尔默（1933）指出了搭配对语言学习者的重要性。搭配存在于母语者的意识中。他们能够识别出哪些搭配是有效的。相反，非母语者在未意识到搭配或试图进行逐字翻译时，可能会犯错。因此，许多第二语言学习者词典会描述最常见的词语组合。在英语中，《牛津高阶英语词典》、《朗文当代英语词典》和《柯林斯COBUILD词典》都仔细列出了常见的动词与介词或小品词的搭配，例如短语动词 *set up*、*set off* 和 *set out*。

词典编纂者过去常常通过内省和观察语料库来识别搭配，但这有遗漏某些搭配的风险。统计检验可以从原始语料库中自动提取关联词或“粘性”词对。本节将介绍其中三种检验方法，并附上用于计算它们的Python程序。

#### 10.9.1 词语偏好度量

##### 互信息

互信息（Fano 1961）是一种广泛用于量化词语关联强度的统计度量（Church and Hanks 1990）。¹ 对于二元组 $w_i, w_j$，互信息定义为：

$$I(w_i, w_j) = \log_2 \frac{P(w_i, w_j)}{P(w_i)P(w_j)},$$

如果两个词共同出现的频率高于单独出现的频率，该值为正；如果它们相互独立，则等于零，此时 $P(w_i, w_j) = P(w_i)P(w_j)$；如果它们共同出现的频率低于单独出现的频率，则为负。

使用最大似然估计，这对应于：

$$I(w_i, w_j) = \log_2 \frac{N^2}{N-1} \cdot \frac{C(w_i, w_j)}{C(w_i)C(w_j)},$$
$$\approx \log_2 \frac{N \cdot C(w_i, w_j)}{C(w_i)C(w_j)},$$

其中 $C(w_i)$ 和 $C(w_j)$ 分别是语料库中词 $w_i$ 和词 $w_j$ 的频率，$C(w_i, w_j)$ 是二元组 $w_i, w_j$ 的频率，$N$ 是语料库中的总词数。

我们不仅可以统计相邻的二元组（即 $j = i + 1$），还可以统计两个词 $w_i$ 和 $w_j$ 在足够近但不一定相邻的位置共同出现的次数。此时，$C(w_i, w_j)$ 是词 $w_i$ 在 $k$ 个词的窗口内（$k$ 通常取值在1到10之间）或在一个句子内，其后或其前出现 $w_j$ 的次数。

表10.8显示了单词 *surgery* 的搭配词。高互信息值倾向于显示那些共同出现但通常频率较低的词对，例如术语。

表10.8 使用互信息检验从英语语料库中提取的 *surgery* 的搭配词。注意拼写错误的词 *pioneering*

| 词 | 频率 | 二元组 词 + *surgery* | 互信息 |
| :--- | :--- | :--- | :--- |
| *Arthroscopic* | 3 | 3 | 11.822 |
| *Pioneering* | 3 | 3 | 11.822 |
| *Reconstructive* | 14 | 11 | 11.474 |
| *Refractive* | 6 | 4 | 11.237 |
| *Rhinoplasty* | 5 | 3 | 11.085 |

##### *t*值

给定两个词，*t*值（Church and Mercer 1993）比较了这两个词构成搭配的假设与*零假设*（即共现仅由偶然决定，亦即 $P(w_i, w_j) = P(w_i) \times P(w_j)$）。

*t*值计算两个假设之间的差异，即 *mean(P(w_i, w_j))* 和 *mean(P(w_i))mean(P(w_j))*，并将其除以方差。其定义公式为：

$$t(w_i, w_j) = \frac{mean(P(w_i, w_j)) - mean(P(w_i))mean(P(w_j))}{\sqrt{\sigma^2(P(w_i, w_j)) + \sigma^2(P(w_i)P(w_j))}}$$

假设 *w_i* 和 *w_j* 是搭配，其均值为 $\frac{C(w_i, w_j)}{N}$；在零假设下，均值乘积为 $\frac{C(w_i)}{N} \times \frac{C(w_j)}{N}$；并使用二项分布假设，分母近似为 $\sqrt{\frac{C(w_i, w_j)}{N^2}}$。于是我们得到：

$$t(w_i, w_j) = \frac{C(w_i, w_j) - \frac{1}{N}C(w_i)C(w_j)}{\sqrt{C(w_i, w_j)}}$$

表10.9显示了使用*t*值从英语语料库中提取的 *set* 的搭配词。高*t*值显示的是语法词或高频词的反复组合，如 *of the*、*and the* 等。Church and Mercer (1993) 暗示阈值为2或更高。

表10.9 使用*t*值从英语语料库中提取的 *set* 的搭配词

| 词 | 频率 | 二元组 *set* + 词 | *t*值 |
| :--- | :--- | :--- | :--- |
| *up* | 134, 882 | 5512 | 67.980 |
| *a* | 1, 228, 514 | 7296 | 35.839 |
| *to* | 1, 375, 856 | 7688 | 33.592 |
| *off* | 52, 036 | 888 | 23.780 |
| *out* | 12, 3831 | 1252 | 23.320 |

##### 似然比

Dunning (1993) 批评了*t*值检验，并提出了一种基于二项分布和似然比的替代度量。假设词语服从二项分布，我们可以将已知词 *w* 的概率为 *p* 时，在 *N* 个词的序列中出现 *k* 次的概率表示为：

$$f(k; N, p) = \binom{N}{k} p^k (1 - p)^{N-k},$$

其中

$$\binom{N}{k} = \frac{N!}{k!(N-k)!}.$$

该公式反映了词 $w$ 出现 $k$ 次的概率 $p^k$，以及不出现 $w$ 的 $N-k$ 次的概率 $(1-p)^{N-k}$。二项式系数 $\binom{N}{k}$ 对应于在 $N$ 个词的序列中分配词 $w$ 的 $k$ 次出现的不同方式的数量。

在搭配的情况下，我们不是要度量单个词的分布，而是要评估 $w_i w_j$ 二元组分布的可能性。为此，我们可以重新表述二项式公式，考虑 $w_j$ 前面的词，该词可以是 $w_i$ 或另一个我们记为 $\neg w_i$ 的词。

设 $n_1$ 为 $w_i$ 的计数，$k_1$ 为词序列（语料库）中二元组 $w_i w_j$ 的计数。设 $n_2$ 为 $\neg w_i$ 的计数，$k_2$ 为二元组 $\neg w_i w_j$ 的计数，其中 $\neg w_i w_j$ 表示第一个词不是 $w_i$ 而第二个词是 $w_j$ 的二元组。设 $p_1$ 为已知前面有 $w_i$ 时 $w_j$ 出现的概率，$p_2$ 为已知前面有 $\neg w_i$ 时 $w_j$ 出现的概率。在我们的序列中观察到词对 $w_i w_j$ 和 $\neg w_i w_j$ 的二项分布为：

$$f(k_1; n_1, p_1) f(k_2; n_2, p_2) = \binom{n_1}{k_1} p_1^{k_1} (1-p_1)^{n_1-k_1} \binom{n_2}{k_2} p_2^{k_2} (1-p_2)^{n_2-k_2}.$$

评估二元组 $w_i w_j$ 搭配强度的基本思想是检验两个假设：

- 两个词 $w_i$ 和 $w_j$ 是搭配的一部分。在这种情况下，我们将有 $p_1 = P(w_j|w_i) \neq p_2 = P(w_j|\neg w_i)$（依赖性假设，$H_{dep}$）。
- 两个词 $w_i$ 和 $w_j$ 独立出现。在这种情况下，我们将有 $p_1 = P(w_j|w_i) = p_2 = P(w_j|\neg w_i) = P(w_j) = p$（独立性假设，$H_{ind}$）。

假设比的对数对应于：

$$-2 \log \lambda = 2 \log \frac{H_{dep}}{H_{ind}},$$
$$= 2 \log \frac{f(k_1; n_1, p_1) f(k_2; n_2, p_2)}{f(k_1; n_1, p) f(k_2; n_2, p)},$$
$$= 2(\log f(k_1; n_1, p_1) + \log f(k_2; n_2, p_2) - \log f(k_1; n_1, p)$$
$$- \log f(k_2; n_2, p)),$$

其中 $k_1 = C(w_i, w_j)$，$n_1 = C(w_i)$，$k_2 = C(w_j) - C(w_i, w_j)$，$n_2 = N - C(w_i)$，且 $\log f(k; N, p) = k \log p + (N-k) \log(1-p)$。

¹ 一些作者现在使用术语*逐点互信息*来表示*互信息*。Fano (1961, pp. 27–28) 和 Church and Hanks (1990) 都未使用此术语，我们保留了原始术语。

#### 10.9.2 使用Python提取搭配

互信息、t-分数和似然比这三种度量方法都使用了一元和二元语法统计。要计算它们，我们首先对文本进行分词，并使用第9.4.2节和第10.2.1节中描述的函数来统计单词和二元语法的频率。我们还需要知道语料库中的单词总数，这对应于单词列表的大小：`len(words)`。

##### 互信息

互信息函数遍历`freq_bigrams`列表，并应用互信息公式：

```python
def mutual_info(words, freq_unigrams, freq_bigrams):
    mi = {}
    factor = len(words) * len(words) / (len(words) - 1)
    for bigram in freq_bigrams:
        mi[bigram] = (
            math.log(factor * freq_bigrams[bigram] /
                     (freq_unigrams[bigram[0]] *
                      freq_unigrams[bigram[1]]), 2))
    return mi
```

要运行计算，我们首先对文本进行分词，并收集一元和二元语法的频率。然后我们调用`mutual_info()`并打印结果：

```python
words = tokenize(text.lower())
word_freqs = Counter(words)
bigrams = [tuple(words[idx:idx + 2])
          for idx in range(len(words) - 1)]
bigram_freqs = Counter(bigrams)
mi = mutual_info(words, word_freqs, bigram_freqs)

for bigram in sorted(mi.keys(), key=lambda x: (-mi.get(x), x)):
    print(bigram, '\t',
          word_freqs[bigram[0]], '\t',
          word_freqs[bigram[1]], '\t',
          bigram_freqs[bigram], '\t',
          mi[bigram])
```

对二元语法频率设置一个阈值是常见的做法。如果我们只想考虑在语料库中出现10次或以上的二元语法，只需在for循环的开头插入以下语句：

```python
if frequency_bigrams[bigram] < 10: continue
```

##### t-分数

该程序与前一个类似，只是公式不同：

```python
def t_scores(words, word_freqs, bigram_freqs):
    ts = {}
    for bigram in bigram_freqs:
        ts[bigram] = ((bigram_freqs[bigram] -
                       word_freqs[bigram[0]] *
                       word_freqs[bigram[1]] /
                       len(words)) /
                      math.sqrt(bigram_freqs[bigram]))
    return ts
```

我们使用与`mutual_info()`中相同的函数调用序列来对文本进行分词并收集一元和二元语法的频率。

##### 对数似然比

该程序与前一个类似，只是公式不同：

```python
def likelihood_ratio(words, word_freqs, bigram_freqs):
    lr = {}
    for bigram in bigram_freqs:
        p = word_freqs[bigram[1]] / len(words)
        p1 = bigram_freqs[bigram] / word_freqs[bigram[0]]
        p2 = ((word_freqs[bigram[1]] - bigram_freqs[bigram])
              / (len(words) - word_freqs[bigram[0]]))
        if p1 != 1.0 and p2 != 0.0:
            lr[bigram] = 2.0 * (
                log_f(bigram_freqs[bigram],
                      word_freqs[bigram[0]], p1) +
                log_f(word_freqs[bigram[1]] -
                      bigram_freqs[bigram],
                      len(words) - word_freqs[bigram[0]], p2) -
                log_f(bigram_freqs[bigram],
                      word_freqs[bigram[0]], p) -
                log_f(word_freqs[bigram[1]] -
                      bigram_freqs[bigram],
                      len(words) - word_freqs[bigram[0]], p))
    return lr

def log_f(k, N, p):
    return k * math.log(p) + (N - k) * math.log(1 - p)
```

#### 10.9.3 应用搭配度量

为了具体观察这三种度量方法提取的搭配，我们将它们应用于由*《伊利亚特》*和*《奥德赛》*组成的荷马语料库。我们将文本转换为小写，进行分词，并运行第10.9.2节中的程序。表10.11展示了根据互信息、t-分数和对数似然比得出的前10个最强搭配的比较结果。

互信息在那些唯一配对中达到最大值，即配对中的第一个和第二个成员也都是唯一的。这些唯一的单词实际上并不重要；因此我们应用了一个阈值来丢弃在语料库中出现少于15次的配对。表10.11中通过互信息获得的搭配反映了荷马世界中的概念或术语，例如*rosy fingered*（玫瑰色手指的）、*barley meal*（大麦粉）或*ox hide*（牛皮）等配对。考虑到输入语料库，这并不奇怪。

表10.11还显示，对于这个语料库，t-分数和对数似然比有显著的重叠（10对中有7对），而互信息则产生了一个完全不同的列表，与其他两种度量方法没有共享任何搭配。这是一个可以在其他语料库上观察到的普遍特性。

表10.11 根据三种度量方法在由*《伊利亚特》*和*《奥德赛》*组成的语料库上得出的前10个最强搭配。我们对互信息应用了15次的阈值

| 排名 | 互信息 | t-分数 | 对数似然比 |
| :--- | :--- | :--- | :--- |
| 1 | rosy fingered | of the | son of |
| 2 | mixing bowl | son of | of the |
| 3 | barley meal | in the | the achaeans |
| 4 | fingered dawn | the achaeans | i am |
| 5 | dawn appeared | the trojans | the trojans |
| 6 | thigh bones | he was | he was |
| 7 | outer court | as he | at once |
| 8 | aegis bearing | to the | as he |
| 9 | morning rosy | on the | i will |
| 10 | ox hide | i will | you are |

### 10.10 延伸阅读

语言模型和统计技术最初应用于语音识别、词典编纂，后来应用于自然语言处理的大多数领域。关于其流行度的历史转折点，请参阅*《计算语言学》*（1993年第1卷和第2卷）的特刊。

Jurafsky和Martin（2008）以及Manning和Schütze（1999）是关于语言模型的通用优秀参考文献。Chen和Goodman（1998）提供了关于语言建模技术的更多细节，Dunning（1993）则介绍了用于改进搭配检测的$\chi^2$检验和似然比。

自然语言工具包（NLTK）提供了用于$n$-元语法计算、搭配以及语言模型的模块。KenLM语言模型工具包（Heafield 2011）是Kneser-Ney算法的快速实现。另请参阅Norvig（2009）中基于语言模型构建的优美Python程序，用于分词、破译密码或检查单词拼写。

## 第11章 密集向量表示

在第6.3节中，我们使用独热编码来表示单词，在第9.5.3节中，使用词袋来表示文档。当应用于任何有意义的语料库时，这两种技术通常会产生非常大且稀疏的矩阵，即包含许多零。在本章中，我们将研究如何构建从二维到几百维的**密集向量表示**。在自然语言处理的背景下，我们将这些密集向量称为**嵌入**。

### 11.1 向量表示

作为第一个语料库，我们将考虑*《萨朗波》*小说的章节及其英文翻译。这个设置既现实又相当紧凑。在第7.1节中，我们已经使用字母*A*的计数来区分英语和法语。图11.1显示了所有字符（转换为小写）按章节划分的其余计数；总共30章。

如该表所示，我们可以很好地用字符计数向量（而不是单词）来表示章节（文档）。我们可以将这种表示称为字符袋。在图11.1中，有多达40个字符：从*a*到*z*的26个无重音字母和14个法语重音字母：à, â, æ, ç, è, é, ê, ë, î, ï, ô, œ, ù, 和 û。这意味着我们用一个40维的向量来表示我们的30个章节，其中章节的坐标就是计数。

反过来，我们可以用字符在各章节中的计数来表示字符。我们只需要将图11.1存储在一个（30 × 40）矩阵中并转置它。这将得到图11.2所示的（40 × 30）矩阵，其中40行是每个字符在30个维度（即章节）上的向量表示。

| 章 | a | b | c | d | e | ... | v | w | x | y | z | à | â | æ | ç | è | é | ... | û | œ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 01_fr | 2503 | 365 | 857 | 1151 | 4312 | ... | 414 | 0 | 129 | 94 | 20 | 128 | 36 | 0 | 35 | 102 | 423 | ... | 7 | 5 |
| 02_fr | 2992 | 391 | 1006 | 1388 | 4993 | ... | 499 | 0 | 175 | 89 | 23 | 136 | 50 | 1 | 28 | 147 | 513 | ... | 9 | 5 |
| 03_fr | 1042 | 152 | 326 | 489 | 1785 | ... | 147 | 0 | 42 | 31 | 7 | 39 | 9 | 0 | 10 | 49 | 194 | ... | 7 | 2 |
| 04_fr | 2487 | 303 | 864 | 1137 | 4158 | ... | 422 | 0 | 138 | 81 | 27 | 110 | 43 | 0 | 22 | 138 | 424 | ... | 4 | 8 |
| 05_fr | 2014 | 268 | 645 | 949 | 3394 | ... | 315 | 1 | 83 | 67 | 18 | 90 | 67 | 0 | 24 | 112 | 367 | ... | 15 | 7 |
| 06_fr | 2805 | 368 | 910 | 1266 | 4535 | ... | 453 | 0 | 151 | 80 | 39 | 131 | 42 | 0 | 30 | 122 | 548 | ... | 15 | 9 |
| 07_fr | 5062 | 706 | 1770 | 2398 | 8512 | ... | 844 | 0 | 272 | 148 | 71 | 246 | 50 | 1 | 46 | 232 | 966 | ... | 38 | 9 |
| 08_fr | 2643 | 325 | 869 | 1085 | 4229 | ... | 437 | 0 | 135 | 64 | 30 | 130 | 43 | 0 | 34 | 119 | 502 | ... | 8 | 5 |
| 09_fr | 2126 | 289 | 771 | 920 | 3599 | ... | 348 | 0 | 119 | 58 | 20 | 90 | 24 | 2 | 16 | 99 | 370 | ... | 15 | 3 |
| 10_fr | 1784 | 249 | 546 | 805 | 3002 | ... | 270 | 0 | 65 | 61 | 11 | 73 | 18 | 0 | 16 | 68 | 304 | ... | 10 | 5 |
| 11_fr | 2641 | 381 | 817 | 1078 | 4306 | ... | 425 | 0 | 114 | 61 | 25 | 101 | 40 | 0 | 34 | 108 | 438 | ... | 9 | 7 |
| 12_fr | 2766 | 373 | 935 | 1237 | 4618 | ... | 455 | 0 | 149 | 98 | 37 | 129 | 33 | 0 | 23 | 151 | 480 | ... | 14 | 0 |
| 13_fr | 5047 | 725 | 1730 | 2273 | 8678 | ... | 767 | 0 | 288 | 119 | 41 | 209 | 55 | 3 | 61 | 237 | 940 | ... | 30 | 13 |
| 14_fr | 5312 | 689 | 1754 | 2149 | 8870 | ... | 914 | 0 | 283 | 145 | 41 | 224 | 75 | 0 | 56 | 260 | 1019 | ... | 21 | 12 |
| 15_fr | 1215 | 173 | 402 | 582 | 2195 | ... | 206 | 0 | 63 | 36 | 3 | 48 | 20 | 2 | 17 | 58 | 221 | ... | 11 | 6 |
| 01_en | 2217 | 451 | 729 | 1316 | 3967 | ... | 258 | 653 | 29 | 401 | 18 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 02_en | 2761 | 551 | 777 | 1548 | 4543 | ... | 295 | 769 | 37 | 475 | 31 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 03_en | 990 | 183 | 271 | 557 | 1570 | ... | 94 | 254 | 8 | 145 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 04_en | 2274 | 454 | 736 | 1315 | 3814 | ... | 245 | 663 | 60 | 467 | 19 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 05_en | 1865 | 400 | 553 | 1135 | 3210 | ... | 194 | 568 | 26 | 330 | 33 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 06_en | 2606 | 518 | 797 | 1509 | 4237 | ... | 277 | 733 | 49 | 464 | 37 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 07_en | 4805 | 913 | 1521 | 2681 | 7834 | ... | 465 | 1332 | 74 | 843 | 52 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 08_en | 2396 | 431 | 702 | 1416 | 4014 | ... | 266 | 695 | 65 | 379 | 24 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 09_en | 1993 | 408 | 653 | 1096 | 3373 | ... | 208 | 560 | 25 | 328 | 18 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 10_en | 1627 | 359 | 451 | 933 | 2690 | ... | 181 | 410 | 31 | 255 | 20 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 11_en | 2375 | 437 | 643 | 1364 | 3790 | ... | 246 | 632 | 20 | 457 | 39 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 12_en | 2560 | 489 | 757 | 1566 | 4331 | ... | 278 | 721 | 35 | 418 | 40 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 13_en | 4597 | 987 | 1462 | 2689 | 7963 | ... | 437 | 1374 | 77 | 673 | 49 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 14_en | 4871 | 948 | 1439 | 2799 | 8179 | ... | 539 | 1377 | 90 | 856 | 49 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |
| 15_en | 1119 | 229 | 335 | 683 | 1994 | ... | 108 | 330 | 14 | 150 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 |

图 11.1 每章的字符计数，其中 fr 和 en 后缀分别表示语言，即法语或英语。总共有多达 40 个字符：从 a 到 z 的 26 个无重音字母和 14 个法语重音字母：à、â、é 等。

### 11.2 降维

如果我们想用字符计数来表示任何语言的任何文档，我们可能需要整个 Unicode 字符集，其中的码点范围从 0 到 U+10FFFF。这对应于十进制值 1,114,111。这将维度上限设定为超过 100 万，对于单个文档而言，其中的大多数值肯定为零。

幸运的是，可以使用一种称为**奇异值分解**（SVD）的技术来显著减少这个数量，该技术将使得到的向量在语义上接近其原始值。

#### 11.2.1 奇异值分解

让我们将这种分解应用于图 11.1 中的数据。我们用 $X$ 表示每章字母计数的 $m \times n$ 矩阵，在我们的例子中，$m = 30$，$n = 40$。根据 Beltrami (1873)、Jordan (1874) 以及 Eckart 和 Young (1936) 的工作，我们知道可以将 $X$ 重写为：

$X = U \Sigma V^\top$

其中 $U$ 是维度为 $m \times m$ 的矩阵，$\Sigma$ 是维度为 $m \times n$ 的对角矩阵，$V$ 是维度为 $n \times n$ 的矩阵。$\Sigma$ 的对角线项称为**奇异值**，传统上按递减顺序排列。

奇异值分解找到一组正交归一化向量，其中行（*萨朗波*的章节）具有最大方差。$V$ 的列称为主轴，$U \Sigma$ 的列称为主成分。我们有性质：$UU^\top = I$ 和 $VV^\top = I$，其中 $I$ 是单位矩阵。

我们使用乘积 $U \Sigma$ 来减少行的初始维度 $n$，方法是将 $\Sigma$ 的一些值设为零，从最小的开始。为了将维度减少到 2，我们只保留 $\Sigma$ 的两个最大值，结果得到大小为 $m \times 2$ 的矩阵。如果我们保留三个值，我们的矩阵大小将是 $m \times 3$，依此类推。

| | 法语 | | | | | | | | | 英语 | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | 01 | 02 | 03 | 04 | 05 | ... | 12 | 13 | 14 | 15 | 01 | 02 | 03 | 04 | 05 | ... | 12 | 13 | 14 | 15 |
| a | 2503 | 2992 | 1042 | 2487 | 2014 | ... | 2766 | 5047 | 5312 | 1215 | 2217 | 2761 | 990 | 2274 | 1865 | ... | 2560 | 4597 | 4871 | 1119 |
| b | 365 | 391 | 152 | 303 | 268 | ... | 373 | 725 | 689 | 173 | 451 | 551 | 183 | 454 | 400 | ... | 489 | 987 | 948 | 229 |
| c | 857 | 1006 | 326 | 864 | 645 | ... | 935 | 1730 | 1754 | 402 | 729 | 777 | 271 | 736 | 553 | ... | 757 | 1462 | 1439 | 335 |
| d | 1151 | 1388 | 489 | 1137 | 949 | ... | 1237 | 2273 | 2149 | 582 | 1316 | 1548 | 557 | 1315 | 1135 | ... | 1556 | 2689 | 2799 | 683 |
| e | 4312 | 4993 | 1785 | 4158 | 3394 | ... | 4618 | 8678 | 8870 | 2195 | 3967 | 4543 | 1570 | 3814 | 3210 | ... | 4331 | 7963 | 8179 | 1994 |
| f | 264 | 319 | 136 | 314 | 223 | ... | 329 | 648 | 628 | 150 | 596 | 685 | 279 | 595 | 515 | ... | 677 | 1254 | 1335 | 323 |
| g | 349 | 380 | 122 | 331 | 215 | ... | 350 | 566 | 630 | 130 | 662 | 769 | 253 | 559 | 525 | ... | 650 | 1201 | 1140 | 281 |
| h | 291 | 350 | 142 | 274 | 247 | ... | 334 | 583 | 530 | 148 | 2004 | 2516 | 875 | 1968 | 1692 | ... | 2348 | 4253 | 4534 | 1108 |
| i | 1945 | 2345 | 784 | 2028 | 1617 | ... | 2273 | 3940 | 4278 | 967 | 1823 | 2163 | 787 | 1835 | 1482 | ... | 2048 | 3911 | 3989 | 912 |
| j | 65 | 81 | 41 | 57 | 37 | ... | 65 | 140 | 143 | 29 | 22 | 13 | 4 | 22 | 7 | ... | 28 | 39 | 36 | 9 |
| k | 4 | 6 | 7 | 3 | 3 | ... | 2 | 22 | 2 | 6 | 200 | 284 | 82 | 198 | 153 | ... | 234 | 432 | 427 | 112 |
| l | 1946 | 2128 | 816 | 1796 | 1513 | ... | 1955 | 3746 | 3780 | 950 | 1204 | 1319 | 520 | 1073 | 949 | ... | 1102 | 2281 | 2218 | 579 |
| m | 726 | 823 | 397 | 722 | 651 | ... | 812 | 1597 | 1610 | 387 | 656 | 829 | 333 | 690 | 571 | ... | 746 | 1493 | 1534 | 351 |
| n | 1896 | 2308 | 778 | 1958 | 1547 | ... | 2285 | 3984 | 4255 | 906 | 1851 | 2218 | 816 | 1771 | 1468 | ... | 2125 | 3774 | 4053 | 924 |
| o | 1372 | 1560 | 612 | 1318 | 1053 | ... | 1419 | 2736 | 2713 | 697 | 1897 | 2237 | 828 | 1865 | 1586 | ... | 2105 | 3991 | 3989 | 1004 |
| p | 789 | 977 | 315 | 773 | 672 | ... | 865 | 1550 | 1599 | 417 | 525 | 606 | 194 | 514 | 517 | ... | 581 | 1099 | 1019 | 305 |
| q | 248 | 281 | 102 | 274 | 166 | ... | 272 | 425 | 512 | 103 | 19 | 21 | 13 | 33 | 17 | ... | 32 | 49 | 36 | 9 |
| r | 1948 | 2376 | 792 | 2000 | 1602 | ... | 2276 | 4081 | 4271 | 983 | 1764 | 2019 | 711 | 1726 | 1357 | ... | 2139 | 3577 | 3689 | 863 |
| s | 2996 | 3411 | 1181 | 2900 | 2192 | ... | 3183 | 5599 | 5451 | 1395 | 1944 | 2274 | 825 | 1918 | 1606 | ... | 2194 | 3949 | 3949 | 997 |
| t | 1923 | 2211 | 856 | 2031 | 1606 | ... | 2141 | 3967 | 4067 | 1030 | 2547 | 3083 | 1048 | 2484 | 2178 | ... | 2750 | 5540 | 5858 | 1330 |
| u | 1792 | 2069 | 707 | 1734 | 1396 | ... | 1923 | 3480 | 3697 | 893 | 704 | 861 | 298 | 745 | 663 | ... | 750 | 1379 | 1490 | 310 |
| v | 414 | 499 | 147 | 422 | 315 | ... | 455 | 767 | 914 | 206 | 258 | 295 | 94 | 245 | 194 | ... | 278 | 437 | 539 | 108 |
| w | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 | 653 | 769 | 254 | 663 | 568 | ... | 721 | 1374 | 1377 | 330 |
| x | 129 | 175 | 42 | 138 | 83 | ... | 149 | 288 | 283 | 63 | 29 | 37 | 8 | 60 | 26 | ... | 35 | 77 | 90 | 14 |
| y | 94 | 89 | 31 | 81 | 67 | ... | 98 | 119 | 145 | 36 | 401 | 475 | 145 | 467 | 330 | ... | 418 | 673 | 856 | 150 |
| z | 20 | 23 | 7 | 27 | 18 | ... | 37 | 41 | 41 | 3 | 18 | 31 | 15 | 19 | 33 | ... | 40 | 49 | 49 | 9 |
| à | 128 | 136 | 39 | 110 | 90 | ... | 129 | 209 | 224 | 48 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| â | 36 | 50 | 9 | 63 | 47 | ... | 33 | 55 | 75 | 20 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| æ | 0 | 1 | 0 | 0 | 0 | ... | 0 | 3 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| ç | 35 | 28 | 10 | 18 | 24 | ... | 25 | 61 | 51 | 12 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| è | 103 | 127 | 49 | 138 | 116 | ... | 151 | 237 | 260 | 58 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| é | 423 | 513 | 194 | 424 | 367 | ... | 480 | 940 | 1019 | 221 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| ê | 43 | 68 | 24 | 36 | 44 | ... | 60 | 126 | 94 | 32 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| ë | 1 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| ì | 17 | 20 | 12 | 15 | 11 | ... | 13 | 32 | 28 | 12 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| î | 2 | 0 | 0 | 2 | 8 | ... | 3 | 5 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| ò | 20 | 20 | 17 | 25 | 23 | ... | 15 | 37 | 45 | 24 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| ù | 14 | 9 | 4 | 6 | 18 | ... | 11 | 24 | 21 | 7 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| û | 7 | 9 | 7 | 4 | 15 | ... | 14 | 30 | 21 | 11 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| œ | 5 | 5 | 2 | 8 | 7 | ... | 0 | 13 | 12 | 6 | 0 | 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |

图 11.2 每章的字符计数，左侧为法语，右侧为英语。总共 30 章

#### 11.2.2 数据表示与预处理

NumPy、PyTorch 和 scikit-learn 库都提供了 SVD 函数，我们可以直接调用而无需关心其数学细节。为了存储 $X$，根据所使用的工具包，我们使用第 6.3 节中的 NumPy 数组或 PyTorch 张量。在进行分解之前，我们通常会对每个字符的计数进行标准化处理，即减去均值并除以标准差。与第 8.5.1 节中的神经网络类似，在标准化之前应用归一化有时是有益的，如下述代码所示：

```python
from sklearn.preprocessing import StandardScaler, Normalizer

X_norm = Normalizer().fit_transform(X)
X_scaled = StandardScaler().fit_transform(X_norm)
```

#### 11.2.3 计算奇异值分解

为了执行奇异值分解，在下面的代码中，我们使用 NumPy 和 `linalg.svd` 函数。该语句及其返回值遵循数学公式。如果 $X$ 是对应于经过缩放（可能还经过归一化）数据的输入矩阵，我们有：

```python
import numpy as np

U, s, Vt = np.linalg.svd(X, full_matrices=False)
Us = U @ np.diag(s)
```

其中 $s$ 包含 $\Sigma$ 的奇异值。由于 $\Sigma$ 对角线以外的值为零，并且我们设置了 `full_matrices=False`，因此我们不需要计算完整的方阵 $U$。我们通过将 $U$ 与奇异值的对角矩阵 `np.diag(s)` 相乘来计算章节的新坐标，这对应于 `Us` 的行。

### 11.3 将 SVD 应用于《萨朗波》数据集

我们现在将对图 11.1 中的数据应用降维，我们将分两步进行：

1.  首先，我们将数据集限制在法语章节和两行数据：按章节统计的字母 A 的频率和字符的总计数（#A + #B + #C + ...），如表 7.1 所示。这个小数据集只有两个维度，因此易于可视化；
2.  然后，我们将使用图 11.1 中每个字符的计数来获得一个完整的示例。

#### 11.3.1 字母 A 的计数

对于第一个实验，我们将表 7.1 左侧的数据存储在一个矩阵 $X_{\text{original}}$ 中，并对其进行标准化，得到 $X_{\text{scaled}}$。对于这个非常小的数据集，我们省略了归一化步骤。

$$X_{\text{original}} = \begin{bmatrix} 36961. & 2503. \\ 43621. & 2992. \\ 15694. & 1042. \\ 36231. & 2487. \\ 29945. & 2014. \\ 40588. & 2805. \\ 75255. & 5062. \\ 37709. & 2643. \\ 30899. & 2126. \\ 25486. & 1784. \\ 37497. & 2641. \\ 40398. & 2766. \\ 74105. & 5047. \\ 76725. & 5312. \\ 18317. & 1215. \end{bmatrix} ; \quad X_{\text{scaled}} = \begin{bmatrix} -0.232 & -0.2556 \\ 0.1245 & 0.1275 \\ -1.3706 & -1.4001 \\ -0.2711 & -0.2681 \\ -0.6076 & -0.6386 \\ -0.0379 & -0.019 \\ 1.818 & 1.749 \\ -0.192 & -0.1459 \\ -0.5566 & -0.5509 \\ -0.8464 & -0.8188 \\ -0.2033 & -0.1475 \\ -0.048 & -0.0496 \\ 1.7565 & 1.7373 \\ 1.8967 & 1.9449 \\ -1.2302 & -1.2645 \end{bmatrix}$$

然后我们对标准化后的矩阵应用 SVD。分解返回：

$$U = \begin{bmatrix} -0.0630 & 0.1783 \\ 0.0325 & -0.0225 \\ -0.3577 & 0.2233 \\ -0.0696 & -0.0228 \\ -0.1609 & 0.2348 \\ -0.0073 & -0.1429 \\ 0.4606 & 0.5228 \\ -0.0436 & -0.3491 \\ -0.1430 & -0.0429 \\ -0.2150 & -0.2087 \\ -0.0453 & -0.4232 \\ -0.0126 & 0.0115 \\ 0.4511 & 0.1455 \\ 0.4960 & -0.3645 \\ -0.3221 & 0.2605 \end{bmatrix} ; \quad \Sigma = \begin{bmatrix} 5.4764 & 0 \\ 0 & 0.0933 \end{bmatrix} ; \quad V = \begin{bmatrix} 0.7071 & 0.7071 \\ 0.7071 & -0.7071 \end{bmatrix}.$$

$V$ 中的第一个列向量对应于第 7.3 节中给出的回归线方向，而第二个向量与之正交；$\Sigma$ 包含奇异值；$U \Sigma$ 包含章节在由 $V$ 定义的新系统中的坐标。我们通过简单地将 $\Sigma$ 中的所有其他值（这里是第二个值）设置为 0，将点投影到一个轴上，例如第一个轴：

$$\Sigma = \begin{bmatrix} 5.4764 & 0 \\ 0 & 0 \end{bmatrix}.$$

图 11.3 在三个窗格中显示了分析结果。左窗格显示原始的标准化数据集；中间窗格显示旋转后的数据集，对应于 $U \Sigma$；右窗格显示在第一个奇异向量上的投影。这对应于从 2 维到 1 维的降维，等价于投影到回归线上。

#### 11.3.2 所有字符的计数

既然我们已经了解了二维数据如何旋转和投影，让我们将分解应用于图 11.1 中的所有字符。这次分解产生了一个包含 30 个奇异值的向量，范围从 30.17 到 1.34 10⁻¹⁴，我们可以将其与相应方向所携带的信息量联系起来。

将数据投影到与两个最大值相关的平面上，可以将维度从 30 降低到 2，同时保留点之间的大部分方差。为此，我们只需将 $\Sigma$ 中除前两个之外的所有奇异值设置为 0。图 11.4 显示了截断的 $U \Sigma$ 矩阵中各行对应的投影章节。

结果是引人注目的：在图的左窗格中，章节形成了两个相对紧凑的簇，分别位于 x 轴的左侧和右侧，对应于英文和法文版本。此外，尽管远非完美，我们可以应用一个平移向量（我们称之为 `v_French_to_English`）来根据法文章节的位置预测英文章节的大致位置：

`chapter_in_English ≈ chapter_in_French + v_French_to_English`.

在图的右窗格中，我们有奇异值的累积和：前两个值的和为 39.37，所有值的和为 94.90。

#### 11.3.3 文档空间中的字符

在图 11.1 中，我们在字符空间中表示了章节。我们可以做相反的事情：在文档空间中描述字符。这很容易；我们只需要转置 $X$，应用分解，并截断 $U \Sigma$。

图 11.5 显示了结果。同样，它使我们能够非常快速地可视化字符相对于法语和英语的属性。在法语中常见但在英语中罕见的带重音字母，如 É 或 È，聚集在左下角；在法语和英语中都罕见的字母，如 Ê 或 Æ，位于左侧角落；在法语中罕见但在英语中常见的字母位于右侧；而在法语和英语中频率相同的字母位于中间。因此，我们可以粗略地将 x 轴解释为从法语到英语的方向；而 y 轴则是一种稀有度-频率轴。

图 11.4 左窗格：投影到平面上的章节。英文章节位于 x 轴左侧，而法文章节位于右侧；右窗格：奇异值的累积和。前两个值约占总和的 40%

#### 11.3.4 奇异值分解与主成分分析

在自然语言处理文献中，我们刚刚看到的降维技术有两个名称：SVD 和主成分分析（PCA）。它们通常意味着同一件事，尽管存在一些细微差别。PCA 是 SVD 的一种现成应用：

-   它通常包含标准化，或者至少是中心化；
-   输出维度是程序的一个参数；并且
-   它只返回 $U \Sigma$ 或 $U$ 矩阵。

我们使用 NumPy 来计算奇异值分解。PyTorch 有一个类似的函数：`torch.linalg.svd`。scikit-learn 提供了两个类来实现此功能：`PCA` 和 `TruncatedSVD`。这两个程序都有一个参数来设置维度数量。用于保留并返回一个截断矩阵。它们之间的区别在于，PCA 对列进行中心化处理，而 TruncatedSVD 则直接应用于原始矩阵。最后，fbpca 是 Facebook 开发的一个非常快速的 PCA 实现。默认情况下，它也会对列进行中心化处理。

### 11.4 潜在语义索引

我们可以将上一节描述的针对字符的技术扩展到单词。矩阵结构将保持不变，但行将对应于语料库中的单词，而列则对应于文档，或者更简单地说，对应于一个由几个单词组成的上下文，例如一个段落。表 11.1 中的单词-文档对 $(w_i, D_j)$ 矩阵恰好是表 9.8 的转置。每个矩阵元素衡量了单词 $w_i$ 和文档 $D_j$ 之间的关联强度。

在图 11.1 中，矩阵元素就是这些配对的原始计数。Deerwester 等人 (1990) 使用了一个更复杂的公式，类似于第 9.5.3 节定义的 $tf \times idf$。它由一个局部权重（从文档中计算，如词频 $tf$）和一个全局权重（从整个集合中计算，如逆文档频率 $idf$）的乘积组成。

Dumais (1991) 描述了权重的变体，其中计算文档 $j$ 中术语 $i$ 对应的系数 $x_{ij}$ 的最佳方案是：局部权重为 $\log(tf_{ij} + 1)$，其中 $tf_{ij}$ 是术语 $i$ 在文档 $j$ 中的频率；全局权重为

$$1 - \sum_j \frac{p_{ij} \log(p_{ij})}{\log(\text{ndocs})}$$

表 11.1 单词-文档矩阵。每个单元格 ($w_i$, $D_j$) 包含 $w_i$ 和 $D_j$ 之间的关联分数

| 单词\文档# | $D_1$ | $D_2$ | $D_3$ | ... | $D_n$ |
|---|---|---|---|---|---|
| $w_1$ | $X(w_1, D_1)$ | $X(w_1, D_2)$ | $X(w_1, D_3)$ | ... | $X(w_1, D_n)$ |
| $w_2$ | $X(w_2, D_1)$ | $X(w_2, D_2)$ | $X(w_2, D_3)$ | ... | $X(w_2, D_n)$ |
| $w_3$ | $X(w_3, D_1)$ | $X(w_3, D_2)$ | $X(w_3, D_3)$ | ... | $X(w_3, D_n)$ |
| ... | ... | ... | ... | ... | ... |
| $w_m$ | $X(w_m, D_1)$ | $X(w_m, D_2)$ | $X(w_m, D_3)$ | ... | $X(w_m, D_n)$ |

其中 $p_{ij} = \frac{tf_{ij}}{gf_i}$，$gf_i$ 是术语 $i$ 的全局频率：它在整个集合中出现的总次数，而 $ndocs$ 是文档总数。

一旦我们填充了矩阵，就可以应用 SVD 来降低维度并表示单词，或者在应用前转置矩阵来表示文档。Deerwester 等人 (1990) 使用这种方法对集合中的文档进行索引，他们将向量空间的维度降低到 100，即每个文档由一个 100 维向量表示。他们称之为**潜在语义索引** (LSI)。我们可以将生成的文档存储在向量数据库中，这将使我们能够加速文档查询和比较。

类似于 LSI，Benzécri (1981a) 和 Benzécri 与 Morfin (1981) 定义了一种对应分析方法，该方法将 $\chi^2$ 度量应用于单词对或单词-文档对，并对矩阵进行特定的归一化处理。

### 11.5 从共现矩阵生成词嵌入

潜在语义索引使用文档作为单词的上下文。然而，在许多情况下，我们的文档数量少于单词数量，这使得使用该技术计算词嵌入变得困难。想象一个只有一个非常长的文档的语料库。我们可以不考虑文档，而是考虑一个以焦点词 $w_i$ 为中心的左右窗口。单词上下文 $C_j$（替代文档 $D_j$）则由一个以 $w_i$ 为中心、大小为 $2K$ 的单词窗口定义：

$w_{i-K}, w_{i-K+1}, \dots, w_{i-1}, w_i, w_{i+1}, \dots, w_{i+K-1}, w_{i+K}$，

使用这个上下文，表 11.1 中关联分数 $X(w_i, D_j)$ 的一个非常简单的替代是使用计数：$C_{i \neq k}(w_i, w_k)$，$w_k \in C_j$，这些计数是在语料库中所有 $w_i$ 的上下文中计算的，如表 11.2 所示。这个矩阵的大小是 $n \times n$，其中 $n$ 是语料库中唯一单词的数量。PCA 将使我们能够将 $U \Sigma$ 的列截断到 50、100、300 或 500 维，并从其行中创建词嵌入。

在描述了共现矩阵之后，我们现在将看到如何从语料库构建它们，并使用 PCA 降低其行的维度。

表 11.2 单词-上下文矩阵。二元组 $(w_i, w_j)$ 的计数，其中 $w_j$ 出现在以 $w_i$ 为中心、大小为 $2K$ 的窗口中，该窗口称为上下文

| 单词\上下文# | $w_1$ | $w_2$ | $w_3$ | ... | $w_n$ |
|---|---|---|---|---|---|
| $w_1$ | $C(w_1, w_1)$ | $C(w_1, w_2)$ | $C(w_1, w_3)$ | ... | $C(w_1, w_n)$ |
| $w_2$ | $C(w_2, w_1)$ | $C(w_2, w_2)$ | $C(w_2, w_3)$ | ... | $C(w_2, w_n)$ |
| $w_3$ | $C(w_3, w_1)$ | $C(w_3, w_2)$ | $C(w_3, w_3)$ | ... | $C(w_3, w_n)$ |
| ... | ... | ... | ... | ... | ... |
| $w_n$ | $C(w_n, w_1)$ | $C(w_n, w_2)$ | $C(w_n, w_3)$ | ... | $C(w_n, w_n)$ |

#### 11.5.1 预处理

在构建矩阵之前，我们需要对语料库进行预处理：我们使用以下代码进行分词：

```
text = open('corpus.txt', encoding='utf8').read()
text = text.lower()
words = re.findall('\p{L}+', text)
```

我们为单词建立索引：

```
vocab = sorted(list(set(words)))
vocab_size = len(vocab)
idx2word = dict(enumerate(vocab))
word2idx = {v: k for k, v in idx2word.items()}
```

然后，我们用数字索引替换列表中的标记：

```
words_idx = [word2idx[word] for word in words]
```

#### 11.5.2 统计共现次数

一旦我们有了单词索引列表，就可以构建共现矩阵，其中对于语料库中的每个单词，我们将统计其上下文中的单词。这些计数量化了两个单词之间的关联。然而，一个距离焦点词 10 个单词远的词可能不如相邻的词重要。为了考虑这一点，我们将通过 $1/d$ 来加权每个上下文词的贡献，其中 $d$ 是到焦点词的距离。对于每个单词，我们将当前的加权计数存储在一个字典中，并使用 update_counts() 函数用新的左右上下文的计数来更新它。

```
def update_counts(start_dict: dict[int, float],
                  lc: list[int],
                  rc: list[int]) -> dict[int, float]:
    for i, word in enumerate(rc, start=1):
        if word in start_dict:
            start_dict[word] += 1.0/i
        else:
            start_dict[word] = 1.0/i
    for i, word in enumerate(lc[::-1], start=1):
        if word in start_dict:
            start_dict[word] += 1.0/i
        else:
            start_dict[word] = 1.0/i
    return start_dict
```

我们将所有共现计数存储在一个字典 C_dict 中，其中键是语料库中由其索引表示的唯一单词。对于给定的键，其值是另一个字典，包含在其上下文中找到的所有单词及其加权计数。为了计算计数，我们遍历表示语料库的索引列表，在每个索引处，如果键不存在，我们创建一个字典；我们提取左右上下文；并使用上下文的加权计数更新这个字典。

```
def build_C(words_idx: list[int],
           K: int) -> dict[int, dict[int, float]]:
    C_dict = dict()
    for i, word in tqdm(enumerate(words_idx)):
        if word not in C_dict:
            C_dict[word] = dict()
        lc = words_idx[i - K:i]
        rc = words_idx[i + 1:i + K + 1]
        C_dict[word] = update_counts(C_dict[word],
                                     lc, rc)
    return C_dict
```

我们使用以下方式调用此函数：

C_dict = build_C(words_idx, K)

其中 K 是上下文大小，例如 4。

#### 11.5.3 应用 PCA

我们现在拥有了表 11.2 所需的数据，可以降低其维度。在此之前，由于我们的数值库只能对矩阵应用 PCA，我们必须将共现字典转换为 NumPy 数组。为此，我们创建一个大小为词汇表大小的零方阵，并将字典中的值赋给它：

```
def build_matrix(C_dict):
    cooc_mat = np.zeros((len(C_dict), len(C_dict)))
    for k, coocs in C_dict.items():
        for c, cnt in coocs.items():
            cooc_mat[k, c] = float(cnt)
    return cooc_mat
```

我们使用以下方式调用此函数：

```
cooc_mat = build_matrix(C_dict)
```

我们使用Facebook的PCA来计算$U$、$\Sigma$和$V$矩阵，因为它速度非常快。在下一条语句中，我们将$U$的行向量的降维维度设置为50：

```
(U, s, Va) = fbpca.pca(cooc_mat, 50)
```

我们使用语句`U @ np.diag(s)`来计算嵌入$U\Sigma$。

#### 11.5.4 保存向量

最后，我们使用以下代码将这些嵌入存储到pandas的`DataFrame`中：

```
import pandas as pd

df = pd.DataFrame(
    U @ np.diag(s),
    index=[idx2word[i] for i in range(len(idx2word))])
```

这将使用单词作为行索引。我们使用以下方式将向量保存到文本文件中：

```
df.to_csv('cooc50d.txt', sep=' ', header=False)
```

该文件由多行组成，其中每行的第一个项目是单词字符串，后跟其嵌入：一个由50个坐标组成、以空格分隔的向量。

### 11.6 嵌入的相似性

既然我们已经统计了共现频率并随后进行了降维，那么我们该如何评估结果呢？我们在图11.4中看到，章节形成了两个聚类，并且一个法语章节与其他法语章节的距离比与英语章节的距离更近。我们将遵循这个思路，从我们的语料库中选取一些单词，并确定哪些单词最相似。如果相似的单词符合我们的预期，那么我们就对该方法有了一种定性的评估。

#### 11.6.1 余弦相似度

我们通常使用余弦相似度来衡量两个嵌入$\mathbf{u}$和$\mathbf{v}$之间的相似性：

$$\cos(\mathbf{u}, \mathbf{v}) = \frac{\mathbf{u} \cdot \mathbf{v}}{||\mathbf{u}|| \cdot ||\mathbf{v}||}$$

其范围从-1（最不相似）到1（最相似）；或者使用余弦距离，范围从0（最近）到2（最远）：

$$1 - \cos(\mathbf{u}, \mathbf{v}) = 1 - \frac{\mathbf{u} \cdot \mathbf{v}}{||\mathbf{u}|| \cdot ||\mathbf{v}||}$$

#### 11.6.2 编程实现

PyTorch有一个`nn.CosineSimilarity()`函数，它接受一个行向量$\mathbf{u}$和一个矩阵$E$作为输入，并默认返回沿维度1的相似度向量。以下函数：

```
def most_sim_vecs(u, E, N=10):
    cos = nn.CosineSimilarity()
    cos_sim = cos(u.unsqueeze(dim=0), E)
    sorted_vectors = sorted(range(len(cos_sim)),
                           key=lambda k: -cos_sim[k])
    return sorted_vectors[1:N + 1]
```

计算$E$中与$\mathbf{u}$最相似的$N$个向量的列表，并返回它们的索引。请注意，$\mathbf{u}$和$E$必须是PyTorch张量，并且我们使用`torch.from_numpy()`函数将NumPy数组转换为张量。

以荷马的《伊利亚特》和《奥德赛》作为语料库，上下文为四个单词，对于共现矩阵，*he*、*she*、*ulysses*、*penelope*、*achaeans*和*trojans*这三个最相似的单词分别是：

```
he ['she', 'it', 'they']
she ['he', 'they', 'ulysses']
ulysses ['achilles', 'hector', 'telemachus']
penelope ['telemachus', 'ulysses', 'juno']
achaeans ['danaans', 'argives', 'trojans']
trojans ['achaeans', 'danaans', 'argives']
```

在应用PCA将维度降低到50之后：

```
he ['she', 'it', 'hector']
she ['he', 'minerva', 'juno']
ulysses ['hector', 'menelaus', 'achilles']
penelope ['telemachus', 'neptune', 'ulysses']
achaeans ['danaans', 'argives', 'trojans']
trojans ['sea', 'danaans', 'achaeans']
```

请注意，由于Facebook的PCA使用随机算法，这些结果可能会因运行而异。

### 11.7 从共现到互信息

我们已经在第10.9节中尝试了语义关联，并且我们看到互信息可以产生相关的词对。在本节中，我们将把共现矩阵转换为互信息值矩阵。回顾一下Fano（1961）给出的互信息定义：

$$I(w_i, w_j) = \log_2 \frac{P(w_i, w_j)}{P(w_i)P(w_j)}$$

我们已经在表11.2或第11.5节程序中的`cooc_mat`中有了计数。

我们将首先根据计数来估计概率。我们必须考虑到，每个单词或单词对在表中出现的次数远多于在语料库中出现的次数。

1. 为了对$C(w_i, w_j)$计数进行归一化，我们必须将它们除以矩阵中所有元素的总和。这只需除以`np.sum(cooc_mat)`即可；
2. 对于焦点词$w_i$，其总计数是第$i$行元素的总和。$P(w_i)$就是这个总和除以总计数；
3. 最后，对于上下文词$w_j$，其总计数是第$j$列元素的总和。$P(w_j)$就是这个总和除以总计数。

有了这些计数，我们就可以从共现矩阵计算$\frac{P(w_i, w_j)}{P(w_i)P(w_j)}$。

下一步是计算单元格的对数。对于给定的矩阵，这是不可能的，因为某些词对$(w_i, w_j)$的计数为0，这会导致负无穷大值。为了解决这个问题，Bullinaria和Levy（2007）提出，当一对词未出现时，将其互信息设置为零，并且为了与其他词对保持一致，也将具有负互信息的词对设置为零。这意味着我们保留正值，这些值对应于比随机出现更频繁的关联，而将其余的设置为零。

最后，我们可以使用此函数计算正互信息矩阵：

```
def build_pmi_mat(cooc_mat):
    pair_cnt = np.sum(cooc_mat)
    wi_rel_freq = np.sum(cooc_mat, axis=1) / pair_cnt
    wc_rel_freq = np.sum(cooc_mat, axis=0) / pair_cnt

    mi_mat = cooc_mat / pair_cnt # P(w_i, w_j)
    mi_mat /= wc_rel_freq       # P(w_i, w_j)/P(w_j)
    mi_mat = (mi_mat.T / wi_rel_freq).T
                                # P(w_i, w_j)/P(w_j)P(w_i)

    mi_mat = np.log2(mi_mat,
                     out=np.zeros_like(mi_mat),
                     where=(mi_mat != 0))
    mi_mat[mi_mat < 0.0] = 0.0
    return mi_mat
```

其中`np.log2()`的`where`参数告诉它不要对零元素应用该函数，而`out`参数则用0替换它们。我们使用以下方式计算正互信息矩阵：

```
pmi_mat = build_pmi_mat(cooc_mat)
```

在荷马的作品上计算正互信息后，使用`fbpca()`对`pmi_mat`应用PCA将向量维度降低到50，并检索最相似的单词，我们得到以下列表：

```
he ['him', 'his', 'was']
she ['her', 'herself', 'minerva']
ulysses ['telemachus', 'eumaeus', 'said']
penelope ['telemachus', 'euryclea', 'nurse']
achaeans ['trojans', 'danaans', 'hector']
trojans ['achaeans', 'danaans', 'battle']
```

这看起来比前一种方法的相关性稍差。

### 11.8 GloVe

全局向量（Global Vectors）或GloVe（Pennington等人，2014）是另一种从语料库创建嵌入的技术。与PCA一样，GloVe的假设是具有相似含义的单词出现在相似的上下文中。为了获得这种表示的数值，作者提取了与表11.2中相同的共现计数，上下文为焦点词左侧10个单词和右侧10个单词。他们还根据距离$d$（如第11.5节所述）对每个上下文词的计数进行了加权，权重为$1/d$。

#### 11.8.1 模型

在第11.6节中，我们使用余弦来评估两个单词$w_i$和$w_j$的嵌入之间的语义相似性。GloVe使用嵌入的点积，以便与$w_j$在$w_i$附近出现的次数相匹配。更准确地说，GloVe将焦点词$w_i$和其上下文中的词$w_j$的嵌入的点积加上两个偏置项，建模为等于它们加权共现计数的对数：

$E_L(w_i) \cdot E_R(w_j) + b_L(w_i) + b_R(w_j) = \log C(w_i, w_j)$,

其中$E_L(w_i)$和$b_L(w_i)$是焦点词的嵌入及其偏置，$E_R(w_j)$和$b_R(w_j)$是上下文词的嵌入及其偏置。

#### 11.8.2 损失函数

我们描述的模型对应于一个优化问题，我们将其重新表述为一个损失函数，即一对词的平方误差：

$(E_L(w_i) \cdot E_R(w_j) + b_L(w_i) + b_R(w_j) - \log C(w_i, w_j))^2$

以及整个语料库的平方误差之和或平均值。因此我们得到：

$L = \sum_{i,j=1}^{V} (E_L(w_i) \cdot E_R(w_j) + b_L(w_i) + b_R(w_j) - \log C(w_i, w_j))^2.$

我们在第11.7节中通过互信息看到，对数可能会带来问题，因为表11.2包含零。GloVe通过在$C(w_i, w_j) = 0$时将损失设置为零来解决这个问题。为此，它定义了函数：

$f(x) = \begin{cases} \left(\frac{x}{x_{\max}}\right)^\alpha, & \text{if } x < x_{\max}, \\ 1 & \text{otherwise}, \end{cases}$

如图11.6所示，并将其与平方误差相乘。因此，当计数为零时，损失为零，因为$f(0) = 0$，并且根据惯例$0 \cdot \log 0 = 0$。此外，Pennington等人（2014）将$x_{\max}$设置为100，$\alpha$设置为3/4。

我们现在有了GloVe损失的最终定义：

$L = \sum_{i,j=1}^{V} f(C(w_i, w_j))(E_L(w_i) \cdot E_R(w_j) + b_L(w_i) + b_R(w_j) - \log C(w_i, w_j))^2$

这样的损失使我们能够通过梯度下降来拟合嵌入，我们现在将描述如何使用PyTorch来实现这一点。

![](img/39cfff310d50245d61f3d39d37c665c1_322_0.png)

#### 11.8.3 词嵌入

语料库预处理步骤中计算共现次数 $C(w_i, w_j)$ 的过程与第 11.5 节完全相同。然后，我们将表示单词的嵌入向量存储在一个查找表中，作为给定维度的行。在训练之前，它们只是随机值。

在 PyTorch 中，我们为 9768 个单词（词汇表大小）创建一个嵌入表，其中每个单词的嵌入维度为五，语句如下：

```python
>>> embedding_dim = 5
>>> embedding = nn.Embedding(vocab_size, embedding_dim)
>>> embedding.weight[:5]
tensor([[-1.1903,  0.6513, -0.0738, -0.8198,  1.0269],
        [ 1.7192,  1.9402,  0.8532,  0.0069,  0.1495],
        [ 0.0781, -0.3445, -0.4184,  2.8871, -0.2273],
        [-2.2183, -1.3953,  0.6825,  0.6301,  1.1582],
        [ 0.9579,  0.0194,  0.3023, -0.3885,  0.4006]],
       grad_fn=<SliceBackward0>)
```

这些参数默认是可训练的。

然后我们使用索引张量提取嵌入向量：

```python
>>> word_idx = torch.LongTensor([3, 2, 1])
>>> embedding(word_idx)[:5]
tensor([[-2.2183, -1.3953,  0.6825,  0.6301,  1.1582],
        [ 0.0781, -0.3445, -0.4184,  2.8871, -0.2273],
        [ 1.7192,  1.9402,  0.8532,  0.0069,  0.1495]],
       grad_fn=<EmbeddingBackward0>)
```

一旦我们训练好嵌入，我们将保存它们，并可能在其他应用中重用。我们使用 `from_pretrained()` 方法加载训练好的嵌入：

```python
>>> rand_matrix = torch.rand((vocab_size, embedding_dim))
>>> embedding_rand = nn.Embedding.from_pretrained(
        rand_matrix,
        freeze=False)
```

我们可以通过将 `freeze` 参数设置为 false 或 true 来使这些嵌入可训练或不可训练。

#### 11.8.4 数据加载器

为了为训练循环建模数据，我们将使用 PyTorch 数据集和数据加载器，如第 8.5.3 节所述。我们将数据集表示为一个 `TensorDataset`，包含两个参数：

1. 一个输入张量，包含对应于 $(w_i, w_j)$ 的配对索引，以及
2. 一个输出张量，包含表示 $C(w_i, w_j)$ 的计数。

我们使用函数 cooc_cnts2Xy() 将保存计数的原始数据结构 C_dict（见第 11.5 节）转换为这些张量：

```python
def cooc_cnts2Xy(C_dict: dict[dict[int, float]]):
    (C_pairs, C_freqs) = ([], [])
    for word_l, context in C_dict.items():
        for word_r, freq in context.items():
            C_pairs += [[word_l, word_r]]
            C_freqs += [[freq]]
    C_pairs = torch.LongTensor(C_pairs)
    C_freqs = torch.FloatTensor(C_freqs)
    return C_pairs, C_freqs
```

我们运行它，并创建数据集和数据加载器对象：

```python
C_pairs, C_freqs = cooc_cnts2Xy(C_dict)
dataset = TensorDataset(C_pairs, C_freqs)
dataloader = DataLoader(dataset, batch_size=512, shuffle=True)
```

#### 11.8.5 模型编程

损失的实现从其数学公式来看是直接的。在函数中，我们返回损失均值：

```python
def loss_fn(Cij_pred, Cij, alpha=0.75, x_max=100):
    weight_function = torch.pow(Cij/x_max, alpha)
    weight_function[weight_function > 1] = 1.0
    loss = weight_function * (Cij_pred - torch.log(Cij))**2
    return loss.mean()
```

我们派生一个 nn.Module 类来计算嵌入乘积。初始化创建两个嵌入表，其大小为单词数乘以嵌入维度。它还创建两个包含偏置的列嵌入。forward() 函数计算一批配对中 $w_i$ 和 $w_j$ 的点积，并加上偏置。

```python
class GloVe(nn.Module):
    def __init__(self, vocab_size, d, glove_init=True):
        super().__init__()
        self.E_l = nn.Embedding(vocab_size, d)
        self.E_r = nn.Embedding(vocab_size, d)
        self.b_l = nn.Embedding(vocab_size, 1)
        self.b_r = nn.Embedding(vocab_size, 1)

    def forward(self, Pij):
        focus = Pij[:, 0]
        cword = Pij[:, 1]
        batched_dot = (
            (self.E_l(focus) *
            self.E_r(cword)).sum(dim=-1, keepdim=True)
            + self.b_l(focus) + self.b_r(cword))
        return batched_dot
```

最后，我们创建模型和优化器：

```python
glove = GloVe(vocab_size, d)
optimizer = torch.optim.NAdam(glove.parameters())
```

并使用与第 8.5.3 节相同的训练循环来拟合参数。

#### 11.8.6 计算嵌入

拟合后，我们的模型包含两个嵌入表：一个用于焦点词，另一个用于上下文词。Pennington 等人（2014）提出将它们相加以获得 GloVe 嵌入：

```python
E = glove.E_l.weight + glove.E_r.weight
```

我们可以像第 11.5.4 节那样将这些向量存储在 pandas DataFrame 中。不过，我们必须使用方法 E.detach().numpy() 将张量从其计算图中分离并转换为 NumPy。然后我们像本节那样将它们保存到文件中。

#### 11.8.7 语义相似度

使用第 11.6 节的余弦相似度、相同的语料库和相同的单词列表，我们得到：

```
he ['but', 'was', 'him']
she ['he', 'her', 'then']
ulysses ['telemachus', 'achilles', 'said']
penelope ['telemachus', 'juno', 'answered']
trojans ['achaeans', 'danaans', 'the']
achaeans ['trojans', 'suitors', 'danaans']
```

这是针对 50 个坐标的向量，在 50 个 epoch 上训练，上下文为左右各四个单词。

### 11.9 来自神经网络的词嵌入

#### 11.9.1 word2vec

在 PCA 和 GloVe 之后，word2vec（Mikolov 等人，2013a）是另一种获取嵌入的技术。它使用神经网络，有两种形式：CBOW 和 skipgrams。CBOW 的目标是根据给定的上下文猜测缺失的单词，如下例所示：

Sing, O goddess, the anger of Achilles son of Peleus,

其中，读者面对不完整的短语：

Sing, O ____, the anger of Achilles

必须用单词 *goddess* 填空。这种设置与填空问卷或 *完形填空测试*（Taylor 1953）相同。

在机器学习中，这个任务对应于一个预测。输入 **x**，称为上下文，是一个缺少一个单词的单词序列。这个缺失的单词或目标就是答案 **y**。我们可以轻松地从任何文本创建数据集。使用我们上面的例子和五个单词的序列，我们通过移除中间的单词来生成 **X** 上下文，并构建要预测的单词的 **y** 向量：

$$X = \begin{bmatrix} \text{sing} & \text{o} & \text{the} & \text{anger} \\ \text{o} & \text{goddess} & \text{anger} & \text{of} \\ \text{goddess} & \text{the} & \text{of} & \text{achilles} \\ \text{the} & \text{anger} & \text{achilles} & \text{son} \\ \text{anger} & \text{of} & \text{son} & \text{of} \\ \text{of} & \text{achilles} & \text{of} & \text{peleus} \end{bmatrix} ; \mathbf{y} = \begin{bmatrix} \text{goddess} \\ \text{the} \\ \text{anger} \\ \text{of} \\ \text{achilles} \\ \text{son} \end{bmatrix}$$

skipgrams 是 word2vec 的第二部分，也是对称的部分。它不是从上下文预测单词，而是从单词预测上下文。在接下来的两节中，我们将设计架构，首先使用 CBOW 设置，然后使用 skipgrams 来生成 word2vec 嵌入。

#### 11.9.2 CBOW 架构

虽然之前的技术使用共现，但 word2vec 从 one-hot 编码的单词（以索引形式）作为输入开始，并在神经网络内部进行降维。为了计算嵌入，我们首先训练一个模型来从上下文中预测单词，然后提取模型的输入权重，这些权重将对应于 CBOW 嵌入。

给定一个训练语料库，第一步提取其单词的词汇表。网络输入由词汇表中索引编码的上下文词组成，后面跟着一个 **嵌入层**。这一层只是一个查找机制，正如我们在第 11.8.3 节中看到的，它用密集表示（嵌入维度的向量）替换单词索引。实际上，密集表示是一个 10-300 维的可训练向量。下一层计算嵌入向量的总和或平均值，得到一个单一的向量。最后，一个线性层和一个 softmax 函数预测目标词。最后一层的权重数量与嵌入的维度相同；参见图 11.7。

#### 11.9.3 编程实现CBOW

##### 文本预处理

在图11.7中，输入由五个单词或五个单词的批次组成。我们首先需要格式化数据以适应这种输入。我们使用与第11.5.1节相同的语句来分词并创建索引。我们将它们应用于由《*伊利亚特*》和《*奥德赛*》拼接而成的语料库。

然后，给定上下文大小 `c_size` 为5，左右上下文 `w_size` 为2，我们使用此函数创建上下文列表 `X` 和待预测单词列表 `y`：

```python
def create_Xy(words):
    (X, y) = ([], [])
    c_size = 2 * w_size + 1
    for i in range(len(words) - c_size + 1):
        X.append(words[i: i + w_size] + 
                 words[i + w_size + 1: i + c_size])
        y.append(words[i + w_size])
    return X, y
```

我们将此函数应用于单词列表，得到与CBOW描述中相同的X值：

```python
>>> X, y = create_Xy(words)
>>> X[2:5]
[['sing', 'o', 'the', 'anger'],
 ['o', 'goddess', 'anger', 'of'],
 ['goddess', 'the', 'of', 'achilles']]
```

以及y值：

```python
>>> y[2:5]
['goddess', 'the', 'anger']
```

为了创建等效的张量，我们需要数值。我们使用索引列表 `words_idx` 作为输入调用 `create_Xy()`，而不是使用单词：

```python
X, y = create_Xy(words_idx)
```

然后我们将X和y转换为PyTorch张量，即输入和目标值：

```python
X = torch.LongTensor(X)
y = torch.LongTensor(y)
```

现在X中的单词被替换为索引：

```python
>>> X[2:5]
tensor([[7663, 5691, 8548,  358],
        [5691, 3697,  358, 5735],
        [3697, 8548, 5735,   67]])
```

以及y：

```python
>>> y[2:5]
tensor([3697, 8548,  358])
```

##### 嵌入层

图11.7中的第一层是一个嵌入层。正如我们在第11.8.3节中看到的，这只是一个查找表，我们以给定维度的行形式存储嵌入向量。在训练之前，它们只是随机值。

我们使用以下语句提取前五个上下文的嵌入：

```python
>>> embedding(X[2:5])
>>> embedding(X[2:5]).size()
torch.Size([3, 4, 5])
```

其中第一个轴对应于批处理大小，这里为3，从X[2]到X[4]；第二个轴对应于输入大小，这里是构成上下文的四个单词；第三个轴是嵌入向量的维度：5。

在图11.7中，我们对构成上下文的嵌入进行求和或计算均值。我们只需在张量上添加 `sum()` 或 `mean()` 并指定操作的维度，这里是四个上下文单词：

```python
>>> embedding(X[2:5]).mean(dim=1)
tensor([[ 0.0108, -0.6135,  0.1026,  0.0504,  0.3282],
        [ 0.7513,  0.1777, -0.0256, -0.1262,  0.7771],
        [ 0.2507,  0.1822, -0.1035,  0.1529,  0.4330]],
       grad_fn=<MeanBackward1>)
```

##### 嵌入袋

由于嵌入的求和或均值是常见操作，PyTorch有一个专门的嵌入类 `EmbeddingBag`，可以自动计算它，默认是均值。

```python
>>> embedding_bag = nn.EmbeddingBag(vocab_size, embedding_dim)
```

此语句创建一个新的嵌入矩阵。为了拥有与我们第一个嵌入相同的内容，我们加载第一个嵌入矩阵：

```python
embedding_bag = nn.EmbeddingBag.from_pretrained(
    embedding.state_dict()['weight'])
```

结果与上一节中使用 `mean()` 的结果相同：

```python
>>> embedding_bag(X[2:5])
tensor([[ 0.0108, -0.6135,  0.1026,  0.0504,  0.3282],
        [ 0.7513,  0.1777, -0.0256, -0.1262,  0.7771],
        [ 0.2507,  0.1822, -0.1035,  0.1529,  0.4330]])
```

##### 网络结构

现在用PyTorch编程实现图11.7中的架构很容易。我们只需声明张量维度的序列：

```python
embedding_dim = 50
model = nn.Sequential(
    nn.EmbeddingBag(vocab_size, embedding_dim),
    nn.Linear(embedding_dim, vocab_size))
```

我们选择损失函数和优化器：

```python
loss_fn = nn.CrossEntropyLoss()
optimizer = torch.optim.NAdam(model.parameters(), lr=0.025)
```

最后，我们创建一个数据集和一个数据加载器：

```python
dataset = TensorDataset(X, y)
dataloader = DataLoader(dataset, batch_size=BATCH_SIZE, shuffle=True)
```

训练循环与第8.8节中的相同。

##### CBOW嵌入

我们使用以下命令保存整个模型：

```python
torch.save(model, 'cbow.model')
```

实际上，只有嵌入是真正有趣的。它们对应于模型的第一层。我们使用以下命令提取它：

```python
model[0].weight
```

我们可以像第11.5.4节中那样将这些嵌入存储在pandas DataFrame中，并将它们保存到文件中。

##### 语义相似度

一旦我们的模型训练完成，我们可以使用第11.6节中的函数计算几个单词的余弦相似度。使用批处理大小为1024，`mean()` 函数聚合向量，以及五个训练周期，*he*、*she*、*ulysses*、*penelope*、*achaeans* 和 *trojans* 的五个最相似单词分别是：

```
he ['she', 'they', 'i']
she ['he', 'vulcan', 'they']
ulysses ['telemachus', 'antinous', 'juno']
penelope ['helen', 'telemachus', 'juno']
achaeans ['danaans', 'trojans', 'argives']
trojans ['danaans', 'achaeans', 'argives']
```

这些都对应于语义相关的术语。这些列表可能因网络初始化而异。

#### 11.9.4 Skipgram模型

##### 模型概述

在skipgram任务中，我们试图预测给定单词的上下文，即其周围的单词。例如，取单词 *goddess*：

> Sing, O goddess, the anger of Achilles son of Peleus,

以及其左右各两个单词的窗口，我们将预测：*Sing*、*O*、*the* 和 *anger*。

为此，skipgram模型试图最大化上下文的平均对数概率。对于由 $T$ 个单词序列 $w_1, w_2, \dots, w_T$ 组成的语料库，这产生：

$$\frac{1}{T} \sum_{t=c+1}^{T-c} \sum_{\substack{j=-c, \ j \neq 0}}^{c} \log P(w_{t+j} | w_t),$$

其中 $c$ 是上下文大小。使用我们的例子和单词 *goddess*，这对应于以下对数的和：$P(\text{sing}|\text{goddess})$、$P(\text{o}|\text{goddess})$、$P(\text{the}|\text{goddess})$ 和 $P(\text{anger}|\text{goddess})$。

给定一个输入单词 $w_i$，例如 *goddess*，我们使用它们各自嵌入的点积来计算单词 $w_o$ 出现在其上下文中的概率 $P(w_o|w_i)$，中心词的嵌入为 $\mathbf{v}_{w_i}$，上下文词的嵌入为 $\mathbf{v}'_{w_o}$。这个点积 $\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o}$ 反映了两个嵌入的接近程度。然后我们使用softmax函数来归一化值并获得概率和为1：

$$P(w_o|w_i) = \frac{\exp(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o})}{\sum_{w \in V} \exp(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w})},$$

其中 $V$ 是词汇表。

##### Skipgram负采样

skipgram的初始设置导致模型具有大量参数。为了减少参数数量，Mikolov等人（2013b）提出了一种二元分类，他们提取由单词和上下文单词组成的对，形成正类，以及第二个单词在上下文之外的对，形成负类。作为类别，当单词共现时，我们有 $y = 1$，当不共现时，$y = 0$。

我们用它们的嵌入表示单词，并计算由输入单词和上下文中的单词组成的向量对的点积。对于负类，我们使用由输入单词和从语料库中随机抽取的单词组成的对。

再次使用我们的 *goddess* 例子和其左右各两个单词的窗口，我们有正对：

$$X = \begin{bmatrix} \text{goddess sing} \ \text{goddess o} \ \text{goddess the} \ \text{goddess anger} \end{bmatrix} ; \mathbf{y} = \begin{bmatrix} 1 \ 1 \ 1 \ 1 \end{bmatrix}$$

对于每个正对，Mikolov等人（2013b）建议随机抽取 $k$ 个负对，例如 *labours*、*to*、*end*、*before*、*and* 等。

$$X = \begin{bmatrix} \text{goddess labours} \ \text{goddess to} \ \text{goddess end} \ \text{goddess before} \ \text{goddess } \dots \end{bmatrix} ; \mathbf{y} = \begin{bmatrix} 0 \ 0 \ 0 \ 0 \ \dots \end{bmatrix}$$

其中 $k$ 是介于2和25之间的参数。

点积的取值范围是 $-\infty$ 到 $\infty$。为了使对数损失与神经网络架构兼容，我们使用逻辑曲线作为激活函数。请参阅下方的损失函数。

##### 网络

根据这些定义，我们可以构建一个网络。与CBOW模型不同，该架构不是序列结构，我们需要像第8.5.3节那样定义一个新的类。我们有一个由输入词 `i_word` 和上下文词组成的对，上下文词对应于网络中的输出 `o_word`。两个词分别通过我们在 `__init__` 方法中定义的嵌入层。在 `forward` 方法中，我们将输入 `X` 拆分为两列，并计算成对向量的点积：

```python
class Skipgram(nn.Module):
    def __init__(self):
        super().__init__()
        self.i_embedding = nn.Embedding(vocab_size,
                                       embedding_dim)
        self.o_embedding = nn.Embedding(vocab_size,
                                       embedding_dim)

    def forward(self, X):
        i_embs = self.i_embedding(X[:, 0])
        o_embs = self.o_embedding(X[:, 1])
        x = (i_embs * o_embs).sum(dim=-1, keepdim=True)
        return x
```

##### 损失函数

为了训练模型，我们需要一个损失函数。Mikolov等人（2013b）根据网络输出（即输入和输出嵌入的点积）将其定义为：

$$-\log \sigma(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o}) - \sum_{i=1}^{k} \log \sigma(-\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_n}),$$

其中 $\sigma$ 是逻辑函数，$w_i$ 是中心词，$w_o$ 是上下文中的一个词，$w_n$ 是上下文之外的一个词。这个损失函数反映了这样的特性：上下文中的词应该与中心词相似，而其他词则应该不相似。

PyTorch中没有内置这样的损失函数，所以我们需要自己定义。在第11.8.5节中，我们编写了一个计算自定义损失的函数。这里，我们将看到另一种方法，即使用一个类来处理具有相同签名 `loss_fn(y_pred, y)` 的批次，并返回批次的均值或总和。

`y_pred` 向量包含正类和负类的预测值。我们计算两个中间损失向量：对于类别1，$\log \sigma(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o})$；对于类别0，$\log \sigma(-\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_n})$。然后，我们通过与 `y` 进行逐点乘法来提取与正类相关的值：

$$y \odot \log \sigma(\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_o}),$$

对于负类，则与 $1 - y$ 进行逐点乘法：

$$(1 - y) \odot \log \sigma(-\mathbf{v}_{w_i} \cdot \mathbf{v}'_{w_n}).$$

我们将这两个向量相加，并计算均值得到损失。这对应于以下类：

```python
class NegSamplingLoss(nn.Module):
    def __init__(self):
        super().__init__()

    def forward(self, y_pred, y):
        p = y * torch.log(torch.sigmoid(y_pred))
        n = (1.0 - y) * torch.log(torch.sigmoid(-y_pred))
        return -(p + n).mean(dim=0)
```

我们使用以下语句创建损失函数、模型和优化器：

```python
model = Skipgram()
loss_fn = NegSamplingLoss()
optimizer = torch.optim.RMSprop(model.parameters(), lr=0.001)
```

##### 数据集准备

与CBOW一样，我们对语料库进行分词，并通过遍历列表提取 `(w_i, w_o)` 对。然后我们需要构建负样本对：`(w_i, w_n)`。接着我们从它们的分布中随机抽取。我们可以使用以下函数来实现：

```python
random.choices(word_idx, weights=frequencies, k=N)
```

该函数将根据权重分布返回k个索引。
为了得到分布，我们需要统计词频并除以语料库大小，从而得到一个概率分布U。然而，Mikolov等人（2013b）注意到，对U应用幂运算可以得到更好的结果：

$$U(w) = \frac{C(w)^{\text{power}}}{\sum_i C(w_i)^{\text{power}}}$$

我们使用以下函数对初始计数或分布应用幂变换：

```python
def power_transform(dist, power):
    dist_pow = {k: math.pow(v, power)
                for k, v in dist.items()}
    total = sum(dist_pow.values())
    dist_pow = {k: v/total
                for k, v in dist_pow.items()}
    return dist_pow
```

并返回经过幂变换的概率。我们使用 $\frac{3}{4}$ 作为幂值。
有了这些函数，我们就可以构建索引矩阵 $X$ 和 $\mathbf{y}$，创建数据集和数据加载器，并运行训练循环。Mikolov等人（2013b）还提出了对高频词进行下采样。为此，他们以如下概率丢弃语料库中的每个词 $w$：

$$P(w) = 1 - t \sqrt{\frac{\sum_i C(w_i)}{C(w)}}$$
其中 $t \approx 0.003$。

##### 语义相似度

在荷马的《伊利亚特》和《奥德赛》上训练五个周期后，我们列表中词语的三个最相似词是：

```
he ['she', 'they', 'it']
she ['he', 'her', 'him']
ulysses ['achilles', 'telemachus', 'hector']
penelope ['speak', 'nestor', 'telemachus']
achaeans ['trojans', 'argives', 'two']
trojans ['achaeans', 'argives', 'cyprian']
```

### 11.10 嵌入在语言检测中的应用

语言检测是分类的一个例子，我们预测文本或句子的语言，正如我们在第8.5和8.6节中看到的那样。到目前为止，我们一直使用字母计数作为逻辑回归的输入。作为本章所学内容的一个应用，我们将训练一个模型，其输入由字符 $n$-gram 的嵌入组成。这个模型类似于Google公开的紧凑语言检测器（CLD3）。$^1$
这个模型代表了一个比我们之前在本章中看到的更现实的应用案例。它的开发将需要一个更长的程序，我们将把它分解成更小的任务，其中我们将：

1.  选择和预处理一个数据集；
2.  平衡它；

$^1$ GitHub仓库：https://github.com/google/cld3。

![](img/39cfff310d50245d61f3d39d37c665c1_335_0.png)

图 11.8 Google的CLD3架构

3.  使用嵌入表对文本的字符、字符二元组和三元组进行编码，并计算它们的均值。这对应于图11.8的左侧部分；
4.  创建一个逻辑回归模型，该模型接受嵌入均值的拼接作为输入，并输出语言代码；参见图11.8的中间和右侧部分；
5.  训练这个模型，即嵌入表和逻辑层，并报告结果。

#### 11.10.1 语料库

在训练模型之前，第一步是找到一个数据集。我们将使用Tatoeba的数据集，这是一个协作网站，用户可以在其中添加或翻译短文本，并用语言标签进行标注。截至2023年底，Tatoeba语料库已包含超过400种语言的近1200万条文本。它在一个名为 **sentences.csv** 的文件中提供。² 许多应用程序使用Tatoeba来训练机器学习模型，包括翻译和语言检测。

数据集的结构如下：每行一个文本，每行由一个唯一标识符、文本和语言代码组成：

```
sentence identifier [tab] language code [tab] text [cr]
```

字段之间用制表符分隔，并以回车符结束。语言代码遵循ISO标准：eng代表英语，fra代表法语，cmn代表中文，deu代表德语，等等。以下是数据集中的几行：

² Tatoeba下载站点：https://tatoeba.org/eng/downloads。

11.10 嵌入在语言检测中的应用 315

```
('1276', 'eng', "Let's try something.")
('1277', 'eng', 'I have to go to sleep.')

('3091', 'fra', 'Essayons quelque chose\u202f!')
('3093', 'fra', "Qu'est-ce que tu fais\u202f?")

('6057', 'deu', 'Möchten Sie eine Tasse Kaffee?')
('6058', 'deu', 'Ich gehe in einem Park spazieren.')
```

#### 11.10.2 数据集的预处理和平衡

Tatoeba数据集非常庞大，同时，有些语言只有少量的文本。我们将从中提取一个工作数据集，只包含至少有20,000条句子的语言。然后我们将对这些数据进行下采样，使每种语言的句子数量相等。最后，我们将其分割为训练集、验证集和测试集。

我们首先使用一个生成器读取句子：

```python
def file_reader(file):
    with open(file, encoding='utf8', errors='ignore') as f:
        for line in f:
            row = line.strip()
            yield tuple(row.split('\t'))

line_generator = file_reader('sentences.csv')
```

并统计每种语言的文本数量，以便我们保留有足够训练数据的语言：

```python
>>> lang_freqs = Counter(map(lambda x: x[1], line_generator))
>>> lang_freqs.most_common(3)
[('eng', 1854349), ('rus', 1027631), ('ita', 867469)]
```

我们使用以下语句选择样本数超过20,000的语言：

```python
SENT_PER_LANG = 20000

selected_langs = {lang: freq for lang, freq
                  in lang_freqs.items()
                  if freq > SENT_PER_LANG}
```

分类器倾向于将其选择偏向于样本最多的类别。为了抵消这一点，我们将平衡语料库，并为每种语言保留大约20,000条文本。这对应于Tatoeba语料库的一个比例，该比例取决于语言。英语有1,854,349个样本，我们将选择其中的 $\frac{20,000}{1,854,349} = 0.011\%$；俄语有1,027,631个样本，我们将选择 $\frac{20,000}{1,027,631} = 0.019\%$，依此类推。

为了选择样本，我们将使用一个在0和1之间均匀分布的随机数生成器。我们将扫描数据集中的句子，并为每个句子抽取一个随机数。如果我们想选择给定语言句子的10%

#### 11.10.3 字符 N-Gram

谷歌的 CLD3 使用字符作为输入，同时也使用字符二元组和三元组，每种都有其独立的嵌入表。我们使用以下函数从字符串中提取给定 *n* 值的 *n*-gram：

```python
def ngrams(sentence: str,
           n: int = 1) -> list[str]:
    ngram_l = []
    for i in range(len(sentence) - n + 1):
        ngram_l += [sentence[i:i+n]]
    return ngram_l
```

我们使用以下函数收集从 *n* = 1 到 3 的所有 *n*-gram：

```python
def all_ngrams(sentence: str,
               max_ngram: int = 3,
               lc=True) -> list[list[str]]:
    if lc:
        sentence = sentence.lower()
    all_ngram_list = []
    for i in range(1, max_ngram + 1):
        all_ngram_list += [ngrams(sentence, n=i)]
    return all_ngram_list
```

应用于训练集时，这会产生超过 5000 个唯一字符、100,000 个唯一二元组和 340,000 个三元组，因为存在许多非拉丁字母。在第 4.1.2 节中，我们看到 Unicode 具有 24 位的编码容量，上限超过 1,000,000 个不同字符。这使得在此类应用中使用独热编码变得不可能。

#### 11.10.4 N-Gram 的编码

我们将使用哈希函数来减少这些数量，这种技术有时被称为 *哈希技巧*。哈希函数将数据对象映射到固定长度的数字，例如 Python 的内置哈希函数：

```python
>>> hash('a')
7642859311653074128
>>> hash('ac')
9165824848673741814
>>> hash('abc')
29577857799253695
```

我们可以通过将 *n*-gram 的哈希码除以一个固定的整数（即 *模数*，例如 100）并取余数或 *模* 来缩小其范围，从而最多产生 100 个不同的代码。

```python
>>> MOD_CHARS = 100
>>> hash('a') % MOD_CHARS
28
```

这种哈希技术在这里有许多优点，因为我们可以跳过 $n$-gram 索引：我们只需要对任何 $n$-gram 应用哈希函数。此外，没有未知值，因为它总是返回一个小于模数的整数。尽管如此，哈希也会创建编码冲突，因为编码容量从 Unicode 的 100 万个字符减少到了模数。在我们的例子中，由于我们有大约 5000 个不同的字符，这意味着平均而言，模数为 100 时，50 个字符将具有相同的哈希值。我们将看到这不会损害分类结果。

对于字符、二元组和三元组的模数，我们将使用质数 MODS = [2053, 4099, 4099]，因为它们通常具有更好的分布特性。

Python 哈希函数的一个问题是，它在不同机器上执行时并不总是返回相同的值。我们将其替换为 MD5 标准和此函数（Klang 2023）：

```python
import hashlib
def reproducible_hash(string: str) -> int:
    h = hashlib.md5(string.encode('utf-8'),
                    usedforsecurity=False)
    return int.from_bytes(h.digest()[0:8], 'big', signed=True)
```

其中 hashlib.md5() 创建一个哈希编码器，digest() 以字节形式计算代码。然后我们从中返回一个整数。

我们现在可以将 $n$-gram 转换为数字代码。我们编写一个函数来将其应用于字符串列表，其中模数是一个参数：

```python
def hash_str_list(text: list[str],
                  char_mod: int) -> list[int]:
    values = map(lambda x: x % char_mod,
                 map(reproducible_hash, text))
    return list(values)
```

#### 11.10.5 构建 X 和 y

我们现在将创建输入和输出矩阵。我们只为训练集编写代码，因为其他两个集合的代码是相同的。首先，我们为语言创建索引：

```python
idx2lang = dict(enumerate(sorted(selected_langs)))
lang2idx = {v: k for k, v in idx2lang.items()}
```

然后我们创建 y 输出的张量：

```python
y_train = torch.LongTensor(
    [lang2idx[tuple_lang[1]]
     for tuple_lang in training_set])
```

现在我们可以查看 $X$ 矩阵。我们首先创建一个函数，给定一个文本，创建 $n$-gram 并将其转换为哈希码。我们返回三个索引张量：

```python
def hash_all_ngrams(text: str,
                    max_ngram=N_MAX,
                    mod_list=MODS):
    all_ngrams_l = all_ngrams(text, max_ngram)
    x = []
    for ngram_l, mod in zip(all_ngrams_l, mod_list):
        x += [torch.LongTensor(hash_str_list(ngram_l, mod))]
    return x
```

为了构建 X 矩阵，我们只需对训练集的所有文本调用此哈希函数。我们使用 build_X() 函数执行此操作：

```python
def build_X(dataset):
    X = []
    for lang_tuple in tqdm(dataset):
        x = hash_all_ngrams(lang_tuple[2])
        X += [x]
    return X
```

我们得到

```python
X_train = build_X(training_set)
```

X_train 是一个三元组列表，其中每个三元组代表一个文本，并由字符、二元组和三元组的三个索引张量组成。

#### 11.10.6 嵌入袋

语言检测器将文本的每个字符关联到一个嵌入，并计算嵌入的均值；参见图 11.8。它也对二元组和三元组执行此操作，并连接这三个张量。最后，它将结果传递给逻辑回归层。我们在第 11.9.3 节中看到了如何创建计算均值的嵌入袋。然而，我们这里不同文本的字符或 n-gram 数量不同。这将使得无法处理输入批次，因为它们必须是矩形的。幸运的是，PyTorch 可以创建可变长度的嵌入袋。然后我们传递一个索引 ID 列表和标记每个袋位置的偏移量作为第二个参数。

让我们用一个包含三个符号和维度为 5 的嵌入的小型嵌入表示例来说明这一点：

```python
embs = nn.EmbeddingBag(3, 5)
```

我们查找两个嵌入列表并使用以下方式计算它们的均值：

```python
>>> embs(torch.LongTensor([[0, 1, 2], [2, 1, 0]]))
tensor([[-0.2384,  0.4318,  0.1966, -0.3318, -0.5874],
        [-0.2384,  0.4318,  0.1966, -0.3318, -0.5874]],
       grad_fn=<EmbeddingBagBackward0>)
```

这等效于一个扁平的索引列表和一个偏移量列表：

```python
>>> embs(torch.LongTensor([0, 1, 2, 2, 1, 0]),
        torch.LongTensor([0, 3]))
tensor([[-0.2384,  0.4318,  0.1966, -0.3318, -0.5874],
        [-0.2384,  0.4318,  0.1966, -0.3318, -0.5874]],
       grad_fn=<EmbeddingBagBackward0>)
```

通过这样的偏移量，我们可以创建不需要矩形索引表的样本批次。

我们现在可以创建一个函数，为一批哈希码生成一个袋。给定一个索引张量列表作为输入，我们连接张量，计算它们的长度，然后使用此函数计算它们的偏移量：

```python
def bag_generator(X_idx_l: list):
    X_idx = torch.cat(X_idx_l, dim=-1)
    bag_lengths = [X_idx_l[i].size(dim=0)
                   for i in range(len(X_idx_l))]
    X_offsets = [sum(bag_lengths[:i])
                 for i in range(len(bag_lengths))]
    return X_idx, torch.LongTensor(X_offsets)
```

我们返回扁平张量和偏移量。

为了处理整个 $X$ 表，我们需要一个有些复杂的语句：

```python
bags_idx, bags_offsets = zip(
    *map(bag_generator, zip(*X_train[0:5])))
```

$X$ 表中的一个批次，例如 $X[:5]$，是一个三元组的堆栈：字符、二元组和三元组。我们必须为每个生成一个单独的袋。内部 zip 提取三列，分别对应字符、二元组和三元组，并将它们应用于袋生成器。然后我们得到三个由索引和偏移量对组成的袋。第二个 zip 创建两个列表：一个用于索引，另一个用于偏移量。

#### 11.10.7 模型

该模型遵循语言检测器架构，我们首先查找字符、二元组和三元组的嵌入，使用嵌入袋计算它们各自的均值，连接这些均值，然后将向量传递给线性层：

```python
class LangDetector(nn.Module):
    def __init__(self, MODS, EMBEDDING_DIM, n_lang):
        super().__init__()
        (MAX_CHARS, MAX_BIGRAMS, MAX_TRIGRAMS) = MODS
        self.emb_chars = nn.EmbeddingBag(MAX_CHARS,
                                         EMBEDDING_DIM)
        self.emb_bigr = nn.EmbeddingBag(MAX_BIGRAMS,
                                        EMBEDDING_DIM)
        self.emb_trig = nn.EmbeddingBag(MAX_TRIGRAMS,
                                        EMBEDDING_DIM)
```

### 11.10 嵌入在语言检测中的应用

```python
self.fc = nn.Linear(3 * EMBEDDING_DIM, n_lang)

def forward(self, bags, offsets):
    (bags1, bags2, bags3) = bags
    (offsets1, offsets2, offsets3) = offsets
    x1 = self.emb_chars(bags1, offsets1)
    x2 = self.emb_bigr(bags2, offsets2)
    x3 = self.emb_trig(bags3, offsets3)
    x = torch.hstack((x1, x2, x3))
    x = self.fc(x)
    return x
```

我们使用以下代码创建一个语言检测器对象：

```python
model = LangDetector(MODS, EMBEDDING_DIM, len(lang2idx))
```

#### 11.10.8 训练循环

我们现在可以训练模型了。我们选择一个损失函数和一个优化器：

```python
loss_fn = nn.CrossEntropyLoss()    # 交叉熵损失
optimizer = torch.optim.NAdam(model.parameters(), lr=0.01)
```

训练循环与我们已经编写过的那些相同。唯一的难点在于调用词袋生成器，我们在此详细说明。我们跳过了在验证集上衡量性能的代码部分。

```python
loss_train_history = []
acc_train_history = []

for epoch in tqdm(range(5)):
    loss_train = 0
    acc_train = 0
    cnt = 0
    model.train()
    n_indices = list(range(0, len(X_train), BATCH_SIZE))
    random.shuffle(n_indices)
    for i in n_indices:
        X_train_bags_idx, X_train_bags_offsets = zip(
            *map(bag_generator,
                 zip(*X_train[i:i + BATCH_SIZE])))
        y_batch = y_train[i:i + BATCH_SIZE]
        y_pred_batch = model(X_train_bags_idx,
                             X_train_bags_offsets)
        loss_batch = loss_fn(y_pred_batch, y_batch)
        optimizer.zero_grad()
        loss_batch.backward()
        optimizer.step()
        loss_train += loss_batch.item()
        acc_train += torch.sum(
            y_batch == torch.argmax(y_pred_batch,
                                   dim=-1))/BATCH_SIZE
```

![img/39cfff310d50245d61f3d39d37c665c1_343_0.png](img/39cfff310d50245d61f3d39d37c665c1_343_0.png)

图 11.9 训练损失和准确率随训练周期的变化

```python
acc_train /= len(n_indices)
acc_train_history += [acc_train.item()]
loss_train /= len(n_indices)
loss_train_history += [loss_train]
```

#### 11.10.9 评估

图 11.9 中的曲线显示了训练和验证损失及准确率随训练周期的变化。如我们所见，训练和验证指标在两个周期后开始出现分歧，这暗示着从第 3 个周期开始就出现了过拟合。再次运行拟合循环并在两个周期后停止，我们得到验证集的宏平均值为 0.9723，测试集的宏平均值为 0.9735。

### 11.11 延伸阅读

我们在第 11.2 节看到的共现矩阵表达了上下文或语义相似性。可视化和聚类启发了使用奇异值分解进行的首批实验，因为这些矩阵的维度使其理解超出了人类的能力范围。关于早期分析的描述，请参阅 Benzécri (1973a,b)，特别是 Benzécri (1981b)，其中包含了涵盖多种语言和体裁的研究，并附有大量图表。这就是词嵌入的思想：将单词的离散表示映射到可以在平面或三维空间中展示的连续向量。

在本章中，我们看到了基于互信息的词嵌入、word2vec (Mikolov et al. 2013a) 和 Glove (Pennington et al. 2014)。fastText (Bojanowski et al. 2017) 是另一种流行的方法。所有这些系统都使用迭代训练过程，并且可以处理比奇异值分解更大的语料库。

随着计算机和图形处理单元 (GPU) 能力的急剧增强，词嵌入找到了新的应用。最值得注意的是，用预训练的嵌入替换输入单词是缓解数据稀疏性的一种有效方法。一个巨大的优势是，我们可以在大型原始语料库上训练这些嵌入，从而捕捉到语义规律性。这解释了为什么它们现在在分类和其他 NLP 模型中无处不在。

最后，我们创建了教学程序来理解其内部工作原理。word2vec、Glove 和 fastText 的原始程序是开源且经过优化的。它们可能是生产应用的更好选择。此外，作者在大型语料库上训练了它们并发布了它们的向量。这使得在神经网络模型中将它们作为预训练参数重用成为可能。我们将在第 14 章 *词性与序列标注* 中看到使用 GloVe 向量的一个应用。

## 第 12 章
单词、词性与形态学

> 词性有多少种？八种。哪八种？名词、代词、动词、副词、分词、连词、介词、感叹词。
Aelius Donatus, *Ars grammatica. Ars minor*, 四世纪。

### 12.1 单词

#### 12.1.1 词性

在前面的章节中，当我们处理单词时，我们没有对其可能的内在性质做任何区分。由于单词具有不同的语法属性，古典语言学家设计了类别来汇集那些具有共同属性的单词。他们称这些类别为**词性**。词性的概念可以追溯到古典哲学和教学。柏拉图区分了动词和名词。在他之后，单词分类进一步发展，词性的数量不断增加，直到狄奥尼修斯·特拉克斯将其固定并表述为我们今天仍在使用的形式。Aelius Donatus 在他的著作 *Ars grammatica* 中普及了八种词性的列表：名词、代词、动词、副词、分词、连词、介词和感叹词，该著作在中世纪是参考读物。

单词解析 (word parsing) 来自拉丁语短语 *partes orationis* '词性'。它对应于识别句子中单词的词性。在自然语言处理中，词性标注 (POS tagging) 是用语法类别（也称为词性标签）自动标注单词。词性有时也被称为词汇类别。

大多数欧洲语言继承了希腊语和拉丁语的词性分类，并做了一些调整。尽管存在一些不一致，但今天教授的单词类别在英语、法语和德语中大致相同。

表 12.1 封闭类类别

| 词性 | 英语 | 法语 | 德语 |
| :--- | :--- | :--- | :--- |
| 限定词 | *the, several, my* | *le, plusieurs, mon* | *der, mehrere, mein* |
| 代词 | *he, she, it* | *il, elle, lui* | *er, sie, ihm* |
| 介词 | *to, of* | *vers, de* | *nach, von* |
| 连词 | *and, or* | *et, ou* | *und, oder* |
| 助动词和情态动词 | *be, have, will, would* | *être, avoir, pouvoir* | *sein, haben, können* |

表 12.2 开放类类别

| 词性 | 英语 | 法语 | 德语 |
| :--- | :--- | :--- | :--- |
| 名词 | *name, Frank* | *nom, François* | *Name, Franz* |
| 形容词 | *big, good* | *grand, bon* | *groß, gut* |
| 动词 | *to swim* | *nager* | *schwimmen* |
| 副词 | *rather, very, only* | *plutôt, très, uniquement* | *fast, nur, sehr, endlich* |

这并不新鲜。为了处理拉丁语中冠词的不存在，拉丁语法学家试图将希腊语冠词纳入拉丁语代词类别。

词性的定义有时是武断的，并且一直存在争议。从狄奥尼修斯·特拉克斯开始，传统上使用形态和语法属性来定义词性。我们在这里将主要采用这一观点。然而，属于某一词性的单词共享语义属性，一些语法书包含诸如名词表示事物、动词表示动作之类的陈述。

词性可以聚类为两个主要类别：**封闭类**和**开放类**。封闭类单词相对稳定，具有功能作用。它们包括诸如冠词之类的单词，如英语 *the*、法语 *le* 或德语 *der*，这些词变化非常缓慢。在封闭类中，有限定词、代词、介词、连词以及助动词和情态动词（表 12.1）。

开放类单词构成了词汇的主体。它们随着语言的发展而出现或消失。如果一个新词被创造出来，比如一个 *hedgedog*，即刺猬和约克夏梗的杂交品种，它将属于一个开放类类别：这里是一个名词。开放类的主要类别是名词、形容词、动词和副词（表 12.2）。我们可以将感叹词添加到这个列表中。感叹词是诸如 *ouch*、*ha*、*oh* 等表达突然惊讶、疼痛或快乐的单词。

#### 12.1.2 语法特征

基本类别可以进一步细化，即**子分类**。例如，名词可以分为单数名词和复数名词。在法语和德语中，名词也可以根据性别进行划分：法语分为阳性和阴性，德语则分为阳性、阴性和中性。

这些语言中的性别并不对应，并且可能塑造不同的世界观。在法语中，太阳是阳性实体——*le soleil*——而在德语中则是阴性实体——*die Sonne*。相反，月亮在法语中是阴性实体——*la lune*——在德语中则是阳性实体——*der Mond*。

可以进一步限定主要类别的附加属性通常被称为**语法特征**。语法特征在欧洲语言中各不相同，主要包括数、性、人称、格和时态。每个特征都有一组可能的取值；例如，数可以是单数或复数。

语法特征根据词性而有所不同。在英语中，动词有时态，名词有数，而形容词既没有时态也没有数。在法语和德语中，形容词有数但没有时态。一个词的特征列表定义了它的词性及其在句子中的作用。

#### 12.1.3 两个重要的词性：名词和动词

##### 名词

名词分为专有名词和普通名词。专有名词是人名、民族名、国家名、公司名和商标名，例如 *England*、*Robert*、*Citroën*。普通名词是其余的名词。普通名词通常用于描述人、事物和观念。

然而，从语义角度对名词进行定义是一种有争议的近似。更确切地说，名词具有某些语法特征，即数、性和格（表12.3）。名词短语用这些特征标记，短语中的其他词，即限定词、形容词，必须与它们共享的特征保持一致。

虽然数和性可能显而易见，但对于不了解拉丁语、俄语或德语等语言的人来说，格可能有点晦涩。格是一个功能标记，它使名词或形容词等词发生屈折变化。例如，在德语中有四种格：主格、宾格、属格和与格。主格对应主语功能，宾格对应直接宾语功能，与格对应间接宾语功能。属格表示领属关系。这些格在英语和法语的代词中仍然有标记。

除了这些特征外，英语还区分可数名词和不可数名词。*Milk, water, air* 是不可数名词的例子。

##### 动词

从语义上讲，动词通常描述一个动作、一个事件、一种状态等。更积极地说，与名词一样，欧洲语言中的动词也通过其形态来标记。这种形态，即根据语法特征发生的形式变化，在像法语这样的语言中相当复杂，尤其是由于时态系统。动词基本上可以分为三种主要类型：助动词、情态动词和实义动词。

助动词是像 *be* 和 *have* 这样的辅助动词，它们使我们能够构建一些主要动词时态。情态动词是后面直接跟另一个动词不定式的动词。它们通常表示一种情态、一种可能性。情态动词在英语和德语中更为特有。在法语中，半助动词对应类似的类别。

实义动词是所有其他动词。传统上，实义动词根据其补语的功能进行分类：

- 系动词或连系动词——将主语与（形容词）补语连接起来的动词。系动词包括**存在动词**，如 *be, être, sein*（当不作为助动词使用时），以及其他动词如 *seem, sembler, scheinen*。
- 不及物动词——不带宾语的动词。
- 及物动词——带宾语的动词。
- 双及物动词——带两个宾语的动词。

动词比其他词性具有更多的特征。首先，动词短语共享名词的某些特征（表12.4）。这些特征必须与动词主语的相应特征保持一致。

动词还有特定的特征，即时态、语气和语态：

**时态**将动词和句子定位在时间中。时态系统在英语、法语和德语中都很复杂，并且不对应。时态通过形式变化或助动词构成。时态是法语中形式显著变化的一个来源；

**语气**使说话者能够以各种方式呈现或构想动作；

**语态**表征句法成分的序列。主动语态对应“主语、动词、宾语”的序列。相反的序列对应被动语态。这种语态仅适用于及物动词。法语和德语中的一些结构使用反身代词。它们对应代词性语态。

### 12.2 标准化的词性标注集和语法特征

虽然基本的词性定义相对明确：限定词、名词、代词、形容词、动词、助动词、副词、连词和介词，但关于如何为计算分析标准化它们存在争议。一个问题是细节的层次。一些标注集有十几个标签，一些则超过一百个。另一个与后者相关的问题是子类别的问题。动词有多少类？只有一类，还是我们应该创建助动词、情态动词、动名词、不及物动词、及物动词等类别？

当我们考虑多种语言时，争论变得更加复杂。在法语和德语中，主要词性可以根据其性、格和数划分为子类。在英语中，这些划分是无用的。尽管通常可以将一种语言的标注集映射到另一种语言，但即使在同一语言内，也没有无可争议的通用方案。

幸运的是，随着多语言语料库的收集和标注，实用的标准已经出现，尽管讨论尚未结束。我们将考察两种标注方案：用于词性的通用词性标注集（UPOS）（Petrov et al. 2012）和MULTTEXT的扩展（Ide and Véronis 1995; Monachini and Calzolari 1996）用于语法特征。

#### 12.2.1 多语言词性标注

构建多语言标注集需要满足一个条件，即拥有一组共同的类别，以便在语言之间进行比较。这些类别对应于传统的词性，并在欧洲语言中获得了相对广泛的共识。然而，对于任何特定语言来说，它们都不够精确。Dermatas 和 Kokkinakis (1995) 保留了传统的词性，使用统计方法对七种欧洲语言的文本进行标注。他们还添加了每种语言特有的特征（子类别）（表12.5）。

MULTEXT（Ide and Véronis 1995; Monachini and Calzolari 1996）是一项跨国倡议，旨在为所有西欧和东欧语言提供标注方案。对于词性，MULTEXT 仅仅是沿用了传统类别并为其分配了代码。通用词性标注集（UPOS）（Petrov et al. 2012）几乎相同，但包含了与旧语料库中使用的其他标注集的映射。这确保了它的普及性，UPOS 现在已被广泛采用；见表12.6。

**表12.3 普通名词的特征**

| 特征\取值 | 英语 | 法语 | 德语 |
| :--- | :--- | :--- | :--- |
| 数 | 单数，复数 | 单数，复数 | 单数，复数 |
| | Waiter/waiters, book/books | Serveur/serveurs, livre/livres | Buch/Bücher |
| 性 | | 阳性，阴性 | 阳性，阴性，中性 |
| | | Serveur/table | Ober/Gabel/Tuch |
| 格 | | | 主格，宾格，属格，与格 |
| | | | Junge/Jungen/Jungen/Jungen |

**表12.4 动词和名词共有的特征**

| 特征\取值 | 英语 | 法语 | 德语 |
| :--- | :--- | :--- | :--- |
| 人称 | 1, 2, 和 3 | 1, 2, 和 3 | 1, 2, 和 3 |
| | *I am* | *je suis* | *ich bin* |
| | *You are* | *tu es* | *du bist* |
| | *She is* | *elle est* | *sie ist* |
| 数 | 单数，复数 | 单数，复数 | 单数，复数 |
| | *I am/we are* | *je suis/nous sommes* | *ich bin/wir sind* |
| | *She eats/they eat* | *elle mange/elles mangent* | *sie ißt/sie essen* |
| 性 | | 阳性，阴性 | |
| | – | *il est mangé/elle est mangée* | – |

**表12.5 词性和语法特征**

| 主要词性 | 特征（子类别） |
| --- | --- |
| 形容词，名词，代词 | 规则 基础 比较级 最高级 疑问 人称 数 格 |
| 副词 | 规则 基础 比较级 最高级 疑问 |
| 冠词，限定词，介词 | 人称 格 数 |
| 动词 | 时态 语态 语气 人称 数 格 |

**表12.6 UPOS 词性标注集**

| 词性 | 通用词性标注集 |
| --- | --- |
| 名词 | NOUN |
| 专有名词 | PNOUN |
| 动词 | VERB |
| 助动词 | AUX |
| 形容词 | ADJ |
| 限定词（包括冠词） | DET |
| 数词 | NUM |
| 副词 | ADV |
| 代词 | PRON |
| 介词（前置词和后置词） | ADP |
| 并列连词 | CCONJ |
| 从属连词 | SCONJ |
| 感叹词 | INTJ |
| 小品词 | PART |
| 其他（外来词等） | X |
| 符号（非标点） | SYM |
| 标点 | PUNCT |

### 12.2 标准化的词性标注集与语法特征

表 12.7 名词的特征（属性）与取值

| 位置 | 属性 | 取值 | 代码 |
|---|---|---|---|
| 1 | 类型 | 普通 | c |
| | | 专有 | p |
| 2 | 性 | 阳性 | m |
| | | 阴性 | f |
| | | 中性 | n |
| 3 | 数 | 单数 | s |
| | | 复数 | p |
| 4 | 格 | 主格 | n |
| | | 属格 | g |
| | | 与格 | d |
| | | 宾格 | a |

#### 12.2.2 多语言语法特征

MULTEXT 项目用一组语法特征（他们称之为属性）补充了词性标注。属性使我们能够对词语进行更细的分类，并调和不同欧洲语言的特定特征。表 12.7 和 12.8 分别展示了名词和动词的属性。

MULTEXT 属性仅涉及形态-句法层面，并且代表了所有语言所需特征的超集。某些属性可能对特定语言不适用。例如，英语名词没有性，法语名词没有格。此外，即使某些属性是语言的一部分，应用程序也可能不会使用它们。例如，时态对某些应用可能没有用处。

词性标注是一个字符串，其中第一个字符是待标注词的主要词类，后面跟着一系列属性值。属性的位置对应于它们在表中的顺序，如表 12.7 和 12.8 中为名词和动词定义的那样。当某个属性不适用时，它会被替换为连字符（-）。一个英语名词可能被标注为：

```
N[type=common number=singular] Nc-s-
```

一个法语名词：

```
N[type=common gender=masculine number=singular] Ncms-
```

一个德语名词：

```
N[type=common gender=neuter number=singular case=nominative] Ncnsn
```

如果应用需要，用户可以扩展编码方案并添加属性。名词可以被标注一些语义特征，例如国家名称、货币等。

表 12.8 动词的属性（特征）与取值

| 位置 | 属性 | 取值 | 代码 |
|---|---|---|---|
| 1 | 类型 | 主要动词 | m |
| | | 助动词 | a |
| | | 情态动词 | o |
| 2 | 语气/形式 | 直陈式 | i |
| | | 虚拟式 | s |
| | | 祈使式 | m |
| | | 条件式 | c |
| | | 不定式 | i |
| | | 分词 | p |
| | | 动名词 | g |
| | | 目的分词 | s |
| 3 | 时态 | 基本式 | b |
| | | 现在时 | p |
| | | 未完成过去时 | i |
| | | 将来时 | f |
| | | 过去时 | s |
| 4 | 人称 | 第一人称 | 1 |
| | | 第二人称 | 2 |
| | | 第三人称 | 3 |
| 5 | 数 | 单数 | s |
| | | 复数 | p |
| 6 | 性 | 阳性 | m |
| | | 阴性 | f |
| | | 中性 | n |

最后，很容易看出，像 Nc-s- 这样的属性序列，只是键值对列表 N[type=common number=singular] 的重复。此外，这个序列需要排序。我们可以消除冗余，只使用 UPOS 代码和一组由竖线分隔的键值对。我们可以将上面的三个例子编码为：

```
NOUN number=singular
NOUN gender=masculine|number=singular
NOUN gender=neuter|number=singular|case=nominative
```

其中键值对的顺序可以任意。当与 UPOS 关联时，我们不需要名词类型，因为 UPOS 名词就是普通名词。

这种语法特征格式被 CoNLL-U 和 Universal Dependencies 语料库所采用。它已经成为一种*事实上的*标准；请参阅接下来的两节。

### 12.3 CoNLL 格式

自然语言学习会议（CoNLL）是一个专注于语言分析中统计和机器学习技术的年度会议。除了以科学会议论文形式出现的经典贡献外，CoNLL 还组织“共享任务”，以评估语言处理系统在特定问题上的表现。正如会议名称所暗示的，参赛系统应使用机器学习技术，主要是监督学习。参与者获得一个训练集来训练他们的模型，并在测试集上进行评估。CoNLL 以基于列的格式提供这些数据集，如表 12.9 和 12.11 所示。

CoNLL 格式非常流行，因为它可用于标注语言分析的任何层面：词性标注、形态分析、依存句法分析、语义分析、指代消解等。其主要特点之一是每行一个单词，单词的属性和标注显示在同一行的不同列中。给定列的内容可能因任务而异，列的总数也可能不同。

表 12.9 使用 CoNLL-U 格式对西班牙语句子 *La reestructuración de los otros bancos checos se está acompañando por la reducción del personal* ‘捷克银行的重组伴随着人员的减少’（Palomar 等人，2004）的标注

| ID | FORM | LEMMA | UPOS | FEATS |
|---|---|---|---|---|
| 1 | La | el | DET | Definite=Def\|Gender=Fem\|Number=Sing\|PronType=Art |
| 2 | reestructuración | reestructuración | NOUN | Gender=Fem\|Number=Sing |
| 3 | de | de | ADP | AdpType=Prep |
| 4 | los | el | DET | Definite=Def\|Gender=Masc\|Number=Plur\|PronType=Art |
| 5 | otros | otro | DET | Gender=Masc\|Number=Plur\|PronType=Ind |
| 6 | bancos | banco | NOUN | Gender=Masc\|Number=Plur |
| 7 | checos | checo | ADJ | Gender=Masc\|Number=Plur |
| 8 | se | se | PRON | Case=Acc\|Person=3\|PrepCase=Npr\|PronType=Prs\|Reflex=Yes |
| 9 | está | estar | AUX | Mood=Ind\|Number=Sing\|Person=3\|Tense=Pres\|VerbForm=Fin |
| 10 | acompañando | acompañar | VERB | VerbForm=Ger |
| 11 | por | por | ADP | AdpType=Prep |
| 12 | la | el | DET | Definite=Def\|Gender=Fem\|Number=Sing\|PronType=Art |
| 13 | reducción | reducción | NOUN | Gender=Fem\|Number=Sing |
| 14 | del | del | ADP | AdpType=Preppron |
| 15 | personal | personal | NOUN | Gender=Masc\|Number=Sing |
| 16 | . | . | PUNCT | PunctType=Peri |

CoNLL 的词汇和词性标注经过多年演变，最终形成了与 MULTEXT 等效的格式。CoNLL-U（de Marneffe 等人，2021）是最新版本，表 12.9 以西班牙语句子（Palomar 等人，2004）为例进行了说明：

> La reestructuración de los otros bancos checos se está acompañando por la reducción del personal.
'The restructuring of Czech banks is accompanied by the reduction of personnel'.

其中

- ID 列是句子中的单词索引；
- FORM 列对应单词本身；
- LEMMA 列包含词元，短语 *los otros bancos* 从索引 4 开始，其词元化形式为 *el otro banco*；
- UPOS 列对应词性：*los* 和 *otros* 都是限定词；*bancos* 是名词；
- 最后，FEATS 列对应语法特征，这些特征以竖线分隔的无序集合列出。单词 *bancos* ‘银行’ 具有阳性（Gender=Masc）和复数（Number=Plur）。

列之间由制表符分隔，句子之间由空行分隔。每个句子前都有以 # 字符开头的注释，提供句子标识符及其原始文本版本：

```
# sent_id = 3LB-CAST-104_C-5-s10
# text = La reestructuración de los otros bancos checos se \n    está acompañando por la reducción del personal.
# orig_file_sentence 001#29
```

表 12.10 和 12.11 展示了类似的标注，分别是来自 EWT 语料库的英语句子和来自法语 FTB 语料库（Abeillé 等人，2003；Abeillé 和 Clément，2003）的句子，后者由 Silveira 等人（2014）和 Candito 等人（2009）转换为 CoNLL-U 格式。

### 12.4 Python 中的 CoNLL 阅读器

Universal Dependencies（UD）仓库（de Marneffe 等人，2021）包含超过 100 种语言的 200 多个标注语料库。它们都采用了我们在第 12.2 和 12.3 节中描述的 CoNLL-U 格式，用于词性标注和语法特征。由于其规模庞大且涵盖多种语言，它是构建形态分析器和词性标注器的宝贵训练数据来源。我们在此描述一个 Python 阅读器，用于加载语料库并提取词形、词元和特征。

### 12.4 Python 中的 CoNLL 阅读器

表 12.10 展示了 EWT 语料库中英语句子 *Or you can visit temples or shrines in Okinawa.* 按照 CoNLL-U 格式（Silveira et al. 2014）的标注。

| ID | FORM | LEMMA | UPOS | FEATS |
|---|---|---|---|---|
| 1 | Or | or | CCONJ | _ |
| 2 | you | you | PRON | Case=Nom|Person=2|PronType=Prs |
| 3 | can | can | AUX | VerbForm=Fin |
| 4 | visit | visit | VERB | VerbForm=Inf |
| 5 | temples | temple | NOUN | Number=Plur |
| 6 | or | or | CCONJ | _ |
| 7 | shrines | shrine | NOUN | Number=Plur |
| 8 | in | in | ADP | _ |
| 9 | Okinawa | Okinawa | PROPN | Number=Sing |
| 10 | . | . | PUNCT | _ |

表 12.11 展示了法语句子 *À cette époque, on avait dénombré cent quarante candidats* '当时，我们统计了一百四十名候选人'（Abeillé et al. 2003; Abeillé and Clément 2003）按照 CoNLL-U 格式的标注。

| ID | FORM | LEMMA | UPOS | FEATS |
|---|---|---|---|---|
| 1 | À | à | ADP | _ |
| 2 | cette | ce | DET | Gender=Fem|Number=Sing|PronType=Dem |
| 3 | époque | époque | NOUN | Gender=Fem|Number=Sing |
| 4 | , | , | PUNCT | _ |
| 5 | on | il | PRON | Gender=Masc|Number=Sing|Person=3 |
| 6 | avait | avoir | AUX | Mood=Ind|Number=Sing|Person=3|Tense=Imp|VerbForm=Fin |
| 7 | dénombré | dénombrer | VERB | Gender=Masc|Number=Sing|Tense=Past|VerbForm=Part |
| 8 | cent | cent | NUM | NumType=Card |
| 9 | quarante | quarante | NUM | NumType=Card |
| 10 | candidats | candidat | NOUN | Gender=Masc|Number=Plur |
| 11 | . | . | PUNCT | _ |

UD 语料库可从 GitHub¹ 获取，我们可以使用第 2.14 节描述的技术来收集它们。然后，为了提取 CoNLL 语料库的字段，我们需要解析其结构。这里我们给出一个示例程序，包含两个用于 CoNLL-U 格式的类。我们可以轻松地将其调整以适应不同 CoNLL 任务所使用的细微格式变化。第一个类 `Token` 对 CoNLL 语料库的一行进行建模：一个被标注的词。我们只需创建一个字典的子类：

```
class Token(dict):
    pass
```

¹ https://github.com/UniversalDependencies.

我们通过传递一个表示该行及其所有列的字典来创建一个 token 对象，例如表 12.9 中的第一行：

```
tok = Token({'ID': '1', 'FORM': 'La', 'LEMMA': 'el',
    'UPOS': 'DET', 'FEATS':
    'Definite=Def|Gender=Fem|Number=Sing|PronType=Art'})
```

第二个类 `CoNLLDictorizer` 将语料库内容转换为一个句子列表，其中每个句子是一个 `Token` 列表。我们遵循 scikit-learn 的转换器结构来编写这个类，以便更容易地与该库的其他模块集成。转换器有两个方法：`fit()` 用于学习一些参数，`transform()` 用于应用转换。这里，我们只使用后者。当我们创建一个语料库对象时，我们传递列名、句子分隔符和列分隔符，并将它们存储在对象中。然后 `transform()` 将语料库分割成句子，每个句子被分割成行，每行被分割成列。我们为每一行创建一个 `Token`。

```
class CoNLLDictorizer:

    def __init__(self, column_names,
                 sent_sep='\n\n',
                 col_sep='\t+'):
        self.column_names = column_names
        self.sent_sep = sent_sep
        self.col_sep = col_sep

    def fit(self):
        pass

    def transform(self, corpus):
        corpus = corpus.strip()
        sentences = re.split(self.sent_sep, corpus)
        return list(map(self._split_in_words, sentences))

    def fit_transform(self, corpus):
        return self.transform(corpus)

    def _split_in_words(self, sentence):
        rows = re.split('\n', sentence)
        rows = [row for row in rows if row[0] != '#']
        return [Token(dict(zip(self.column_names,
                               re.split(self.col_sep, row))))
                for row in rows]
```

要读取语料库，我们需要列名。对于 CoNLL-U，这些是：

```
col_names = ['ID', 'FORM', 'LEMMA', 'UPOS', 'XPOS', 'FEATS',
            'HEAD', 'DEPREL', 'HEAD', 'DEPS', 'MISC']
```

我们使用这些名称创建一个 `CoNLLDictorizer` 对象，并使用 CoNLL 文件的内容调用 `transform()`，这里是 `train_sentences`：

```
conll_dict = CoNLLDictorizer(column_names)
train_dict = conll_dict.transform(train_sentences)
```

此方法返回 `train_dict`，一个字典列表。每个列表包含一个句子，每个字典包含一个词，以列名为键。打印表 12.10 中句子的前四个词的词形、词元、词性和特征，结果如下：

```
[{'ID': '1', 'FORM': 'Or', 'LEMMA': 'or', 'UPOS': 'CCONJ',
 'FEATS': '_'},
 {'ID': '2', 'FORM': 'you', 'LEMMA': 'you', 'UPOS': 'PRON',
 'FEATS': 'Case=Nom|Person=2|PronType=Prs'},
 {'ID': '3', 'FORM': 'can', 'LEMMA': 'can', 'UPOS': 'AUX',
 'FEATS': 'VerbForm=Fin'},
 {'ID': '4', 'FORM': 'visit', 'LEMMA': 'visit', 'UPOS': 'VERB',
 'FEATS': 'VerbForm=Inf'}
 ...]
```

### 12.5 词典

词典是一个单词列表，在此上下文中，词条也被称为**词位**。词典通常涵盖特定领域。有些专注于整个语言，如英语、法语或德语，而有些则专门针对特定领域，如专有名词、技术、科学和金融。在某些应用中，词典试图尽可能详尽。网络爬虫就是这种情况，它们索引所有能找到的网页中的所有单词。计算机化词典现在已嵌入许多流行应用中，例如拼写检查器、同义词库或文字处理程序的定义词典。它们也通常是大多数语言处理程序的第一个构建模块。

构建计算机化词典时可以采取多种选择。它们从单词集合——单词列表——到经过仔细标注其发音、形态以及句法和语义标签的单词不等。单词也可以使用语义关系和定义相互关联。

词典构建的一个关键点是许多单词在句法和语义上都是有歧义的。因此，每个单词可能有与其句法或语义读法一样多的条目。表 12.12 展示了具有两个或更多词性和意义的单词。

计算机化词典现在可以从工业界和互联网上以英语和许多其他语言获取。英语中最著名的包括源自《朗文当代英语词典》（Procter 1978）和《牛津高阶英语词典》（Hornby 1974）的单词列表。表 12.13 展示了 OALD 电子版中字母 *A* 的前几行。

**表 12.12** 词的歧义性

| | 英语 | 法语 | 德语 |
|---|---|---|---|
| 词性 | can 助动词 | le 冠词 | der 冠词 |
| | can 名词 | le 代词 | der 代词 |
| 语义 | great 大的 | grand 大的 | groß 大的 |
| | great 著名的 | grand 著名的 | groß 著名的 |

**表 12.13** 《牛津高阶英语词典》的前几行

| 单词 | 发音 | 句法标签 | 音节数或动词模式（对于动词） |
|---|---|---|---|
| a | @ | S-* | 1 |
| a | EI | Ki$ | 1 |
| a fortiori | eI ,fOtI'OraI | Pu$ | 5 |
| a posteriori | eI ,p0sterI'OraI | OA$,Pu$ | 6 |
| a priori | eI ,praI'OraI | OA$, Pu$ | 4 |
| a's | Eiz | Kj$ | 1 |
| ab initio | &b I'nISI@U | Pu$ | 5 |
| abaci | '&b@saI | Kj$ | 3 |
| aback | @'b&k | Pu% | 2 |
| abacus | '&b@k@s | K7% | 3 |
| abacuses | '&b@k@sIz | Kj% | 4 |
| abaft | @'bAft | Pu$,T-$ | 2 |
| abandon | @'b&nd@n | H0%,L@% | 36A,14 |
| abandoned | @'b&nd@nd | Hc%,Hd%,OA% | 36A,14 |
| abandoning | @'b&nd@nIN | Hb% | 46A,14 |
| abandonment | @'b&nd@nm@nt | L@% | 4 |
| abandons | @'b&nd@nz | Ha% | 36A,14 |
| abase | @'beIs | H2% | 26B |
| abased | @'beIst | Hc%,Hd% | 26B |
| abasement | @'beIsm@nt | L@% | 3 |

BDlex——代表 *Base de Données Lexicale*——是一个早期的简单法语词典示例（Pérennou and de Calmès 1987）。BDlex 的特点是一个词元化形式的单词列表，连同它们的词性和句法类型（表 12.14）。

从前面的例子可以看出，词典格式差异很大。基于 XML（见第 4.4 节）的 XML 文本编码倡议（XML-TEI）（TEI Consortium 2023）是一项标准化尝试，旨在促进标注文本数据的交换和重用。XML-TEI 为不同类别的文本定义了结构，重点关注数字人文。它特别提供了编码单语和多语词典的指南，包含主词条、发音、语法信息、词源、义项和定义等字段。采用 XML-TEI 标准的著名例子包括法国《小拉鲁斯插图词典》历史版本的数字化转录。

### 12.5 词典

表 12.14 BDLex 词典节选。数字编码表示字母上的重音符号。动词的句法标签对应于其在 *Bescherelle* 参考书中的变位类型。

| 词条 | 词性 | 词元 | 句法标签 |
|---|---|---|---|
| a2 | 介词 | a2 | Prep_00_00; |
| abaisser | 动词 | abaisser | Verbe_01_060_**; |
| abandon | 名词 | abandon | Nom_Mn_01; |
| abandonner | 动词 | abandonner | Verbe_01_060_**; |
| abattre | 动词 | abattre | Verbe_01_550_**; |
| abbe1 | 名词 | abbe1 | Nom_gn_90; |
| abdiquer | 动词 | abdiquer | Verbe_01_060_**; |
| abeille | 名词 | abeille | Nom_Fn_81; |
| abi3mer | 动词 | abi3mer | Verbe_01_060_**; |
| abolition | 名词 | abolition | Nom_Fn_81; |
| abondance | 名词 | abondance | Nom_Fn_81; |
| abondant | 形容词 | abondant | Adj_gn_01; |
| abonnement | 名词 | abonnement | Nom_Mn_01; |
| abord | 名词 | abord | Nom_Mn_01; |
| aborder | 动词 | aborder | Verbe_01_060_**; |
| aboutir | 动词 | aboutir | Verbe_00_190_**; |
| aboyer | 动词 | aboyer | Verbe_01_170_**; |
| abre1ger | 动词 | abre1ger | Verbe_01_140_**; |
| abre1viation | 名词 | abre1viation | Nom_Fn_81; |
| abri | 名词 | abri | Nom_Mn_01; |
| abriter | 动词 | abriter | Verbe_01_060_**; |

1905年的词典（Bohbot 等人，2018）和1751-1772年的狄德罗《*百科全书*》（Guilbaud 2017）。

#### 12.5.1 编码词典

字母树（de la Briandais 1959）或字典树（发音为 try ees）是存储大型词典并快速搜索单词的有用数据结构。字典树背后的思想是将单词存储为字符树，并在两个单词的字母相同时尽可能共享分支。字典树可以被视为有限状态自动机，图 12.1 展示了一个编码了单词 *bin*、*dark*、*dawn*、*tab*、*table*、*tables* 和 *tablet* 的字典树的图形表示。

在 Python 中，我们可以将这个字典树表示为嵌套列表，其中每个分支是一个列表。分支的第一个元素是根字母：对应于该分支的所有子单词的第一个字母。字典树的叶子是词条，这里就是单词本身。当然，这些词条可以包含更多信息，例如词性、发音等。

![](img/39cfff310d50245d61f3d39d37c665c1_360_0.png)

图 12.1 一个编码了单词 *tab*、*table*、*tablet* 和 *tables* 的字母树

```
[
    ['b', ['i', ['n', 'bin']]],
    ['d', ['a', ['r', ['k', 'dark']],
              ['w', ['n', 'dawn']]]],
    ['t', ['a', ['b', 'tab',
                  ['l', ['e', 'table',
                          ['s', 'tables'],
                          ['t', 'tablet']]]]]]]
]
```

### 12.6 形态学

#### 12.6.1 语素

从形态学的角度来看，语言是一组语素，分为**词汇**语素和**语法**语素。词汇语素对应于词干，构成了词汇的主体。语法语素包括语法词和词缀。在欧洲语言中，单词由一个或多个语素组成（表 12.15）。词缀连接在词干（粗体）上：在它之前——前缀（下划线）——和在它之后——后缀（双下划线）。当围绕词干的前缀和后缀结合在一起时，称为环缀，例如德语过去分词中的 (ge-, -t) 或 (ge-, -en) 对（波浪下划线）。

表 12.15 语素分解。我们用相应的词元替换了词干

| | 单词 | 语素分解 |
|---|---|---|
| 英语 | *disentangling* | *dis+en+tangle+ing* |
| | *rewritten* | *re+write+en* |
| 法语 | *désenbrouillé* | *dé+em+brouiller+é* |
| | *réécrite* | *re+écrire+te* |
| 德语 | *entwirrend* | *ent+wirren+end* |
| | *wiedergeschrieben* | *wieder+ge +schreiben+en* |

![](img/39cfff310d50245d61f3d39d37c665c1_361_0.png)

图 12.2 前缀和后缀连接到词干的连接形态学

![](img/39cfff310d50245d61f3d39d37c665c1_361_1.png)

图 12.3 德语动词 *sangst*（*singen* 的第二人称过去时）中词干嵌入语法语素。引自 Simone (2007, p. 144)

![](img/39cfff310d50245d61f3d39d37c665c1_361_2.png)

图 12.4 德语动词 *gesungen*（*singen* 的过去分词）中词干嵌入语法语素。引自 Simone (2007, p. 144)

将语法语素附加到词干是大多数欧洲语言的普遍特性，即**连接形态学**（图 12.2）。尽管存在许多例外，但它使我们能够分析大多数单词的结构。

然而，连接形态学并非普遍适用。例如，闪米特语言，如阿拉伯语或希伯来语，具有一种**模板形态学**，将语法语素与词干交织在一起。欧洲语言中也有非连接模式的例子，如德语中的不规则动词。动词 *singen* '唱' 有 *sangst* '你唱了' 和 *gesungen* '唱了' 的形式，其中词干 [s–ng] 嵌入到第二人称过去时的语法语素 [–a–st]（图 12.3）和过去分词的语法语素 [ge–u–en]（图 12.4）中。

表 12.16 复数语素

| | 名词复数 | 语素分解 |
|---|---|---|
| 英语 | hedgehogs | hedgehog+s |
| | churches | church+es |
| | sheep | sheep+∅ |
| 法语 | hérissons | hérisson+s |
| | chevaux | cheval+ux |
| 德语 | Gründe | Grund+(‘)e |
| | Hände | Hand+(‘)e |
| | Igel | Igel+∅ |

#### 12.6.2 语形

语法语素代表句法或语义功能，它们在单词中的实现称为**语形**。使用面向对象的术语，语素是类，而语形是对象。**语素变体**对应于一个语素类中所有语形的集合。

英语和法语名词的复数语素通常通过 *s* 后缀实现——在名词末尾添加一个 *s*。在英语中也可以是 *es* 或无标记 (∅)，在法语中是 *ux*。在德语中，复数语素可以有多种形式，例如后缀 *e*、*en*、*er*、*s*，或单词第一个元音上的变音符号（表 12.16）：

- 在英语中，后缀 -s, -es 等。
- 在法语中，-s, -ux 等。
- 在德语中，第一个元音上的变音符号和 -e 后缀，或仅 -e 后缀。

复数也有例外。许多例外，如 *mouse* 和 *mice*，是不可预测的，必须在词典中列出。

#### 12.6.3 屈折与派生

##### 一些定义

形态学可以分为**屈折**和**派生**。屈折是单词根据句法特征（如性、数、人称、时态等）的形式变化；派生是通过将单词与特定词缀连接来创造一个新词——一个新的意义。最后一种构词形式是两个词的**复合（合成）**，形成一个新词，例如，*part of speech*、*can opener*、*pomme de terre*。复合在德语中更为明显，因为这样的新词之间没有空格，例如 *Führerschein*。在英语和法语中，有些词是以这种方式形成的，如 *bedroom*，或者用连字符分隔，如 *centre-ville*。然而，准确确定其他复合词——用空格分隔的——可能相当棘手。

表 12.17 动词屈折与过去分词

| | 英语 | 法语 | 德语 |
|---|---|---|---|
| 基本形式 | *work* | *travailler, chanter* | *arbeiten* |
| | *sing* | *paraître* | *singen* |
| 过去分词（规则） | *worked* | *travaillé, chanté* | *gearbeitet* |
| 过去分词（例外） | *sung* | *paru* | *gesungen* |

##### 屈折

屈折对应于将语法特征应用于单词，例如将名词变为复数或将动词变为过去分词（表 12.17）。它也受其在句子中的上下文支配；例如，该词必须与某些邻居在数上保持一致。

屈折是相对可预测的——规则的——取决于语言。给定一个词元、它的词性和一组语法特征，可以使用规则构建一个词形，例如，性、复数或变位规则。英语、法语和德语规则动词的过去分词可以分别通过 *ed* 后缀、*é* 后缀以及 *ge* 前缀和 *t* 后缀构成。形态学还包括频繁的例外，这些例外有时也可以用规则来描述。

屈折系统在欧洲语言中相似，但根据句法特征显示出差异。在英语、法语和德语中，名词通过复数屈折，因此带有特定的后缀。然而，在法语和其他罗曼语族语言中，动词通过将来时屈折。动词 *chanterons* 由两个语形组成：*chant* '唱' 和 *-erons*。第一个是 *chanter* 的词干（词根），第二个是表示将来时、第一人称和复数的后缀。在英语和德语中，这个时态用助动词表示：*we shall sing* 或 *wir werden singen*。

##### 派生

派生与词汇语义学相关，涉及另一组词缀（表 12.18）。大多数词缀只能附加到特定的词汇类别（词性）上：有些附加到名词，有些附加到动词，等等。一些词缀使派生词保持相同的类别，而另一些则导致类别变化。例如，一些词缀将形容词变为副词，名词变为形容词，动词变为名词（表 12.19）。派生规则可以组合，有时很复杂。例如，单词 *disentangling* 包含两个前缀：*dis-* 和 *en-*，以及一个后缀 *-ing*。

单词的一些语义特征，如相反或可能性，可以大致与词缀相关联，因此可以使用它们来改变单词的意义（表 12.20）。然而，派生是非常不规则的。许多单词不能

### 12.6 形态学

表 12.18 派生词缀

| | 英语 | 法语 | 德语 |
|---|---|---|---|
| 前缀 | foresee, unpleasant | prévoir, déplaisant | vorhersehen, unangenehm |
| 后缀 | manageable, rigorous | gérable, rigoureux | vorsichtig, streitbar |

表 12.19 与词性相关的派生

| | 形容词 | 副词 | 名词 | 形容词 | 动词 | 名词 |
|---|---|---|---|---|---|---|
| 英语 | recent | recently | air | aerial | compute | computation |
| | frank | frankly | base | basic | | |
| 法语 | récent | récemment | lune | lunaire | calculer | calcul |
| | franc | franchement | air | aérien | | |
| 德语 | glücklich | glücklicherweise | Luft | luftig | rechnen | Rechnung |
| | möglich | möglicherweise | Grund | gründlich | | |

表 12.20 词语派生

| | 词语 | 反义 | 可能性 |
|---|---|---|---|
| 英语 | pleasant do | unpleasant undo | *pleasurable doable |
| 法语 | plaisant faire | déplaisant défaire | *plaisable faisable |
| 德语 | angenehm tun | unangenehm *untun | *angenehmbar tunlichst |

之所以生成得如此简单，是因为该词不存在或听起来很奇怪。此外，一些词缀无法映射到清晰的语义特征。

复合是德语、荷兰语和斯堪的纳维亚语言的一个特点。它类似于英语的名词序列，不同之处在于名词之间没有空格分隔。

# 形态处理

形态处理包括解析和生成（表 12.21）。解析包括将一个屈折、派生或复合的词拆分成语素；这个过程也称为**词形还原**。词形还原是指将一个词转换为其规范的词典形式，例如，将 *retrieving* 转换为 *retrieve*，将 *rechercher* 转换为 *rechercher*，或将 *suchend* 转换为 *suchen*。词干提取包括从词的其余部分移除后缀。以上述例子为例，这会得到 *retriev*、*recherch* 和 *such*。词形还原和词干提取经常被混淆。相反，生成是指从一组语素产生一个词——一个词汇形式。

在法语、英语和德语中，派生作用于开放类词。在英语和法语中，这类词的一个词由一个词干组成，前面可以有零个或多个派生前缀，后面可以有零个或多个派生后缀。屈折后缀可以附加到该词上。在德语中，一个词由一个或多个词干组成，前面可以有零个或多个派生前缀，后面可以有零个或多个派生后缀。屈折前缀和屈折后缀可以附加到该词上（表 12.22）。正如我们之前所见，这些规则是连接形态学的一般原则，但也有例外。

表 12.21 形态生成与解析

| 生成 → | | | | | |
|---|---|---|---|---|---|
| 英语 | | 法语 | | 德语 | |
| dog+s | dogs | chien+s | chiens | Hund+e | Hunde |
| work+ing | working | travailler+ant | travaillant | arbeiten+end | arbeitend |
| un+do | undo | dé+faire | défaires | | |
| ← 解析 | | | | | |

表 12.22 开放类词形态，其中 * 表示零个或多个元素，? 表示可选元素

| | |
|---|---|
| 英语和法语 | prefix* stem suffix* inflection? |
| 德语 | inflection? prefix* stem* suffix* inflection? |

表 12.23 词形还原的歧义

| | 词语 | 上下文中的词语 | 词形还原 |
|---|---|---|---|
| 英语 | Run | 1. A run in the forest<br>2. Sportsmen run every day | 1. **run**: 名词单数<br>2. **run**: 动词现在时第三人称复数 |
| 法语 | Marche | 1. Une marche dans la forêt<br>2. Il marche dans la cour | 1. **marche**: 名词单数阴性<br>2. **marcher**: 动词现在时第三人称单数 |
| 德语 | Lauf | 1. Der Lauf der Zeit<br>2. Lauf schnell! | 1. **Der Lauf**: 名词，单数，阳性<br>2. **laufen**: 动词，命令式，单数 |

# 歧义

词语词形还原通常存在歧义。一个孤立的词可能导致多种解读：多个词干和语素，因此有多个类别和特征，如表 12.23 所示。
词形还原的歧义通常使用句子中的词语上下文来解决。通常只有一种解读在语法或语义上是可能的，而其他则不是。通过考虑词语与周围词语以及句子其余部分的关系，可以确定一个词语词性的正确解读。从人类的角度来看，这对应于确定该词在句子中的功能。正如我们在引言中所看到的，这个过程已经由一代又一代的学生完成，最早可以追溯到古希腊和罗马帝国的学校。

#### 12.6.4 语言差异

纸质词典不包含一种语言的所有词语，只包含词元。每个词元都配有一个形态类别，以将其与屈折模型或可能的例外联系起来。一个法语动词会被赋予一个变位类别或其例外模式——一百个中的一个。英语或德语动词将被标记为规则或强变化，在后一种情况下，将给出其不规则形式。然后，读者可以应用形态规则来产生该语言的所有词汇形式。

自动形态处理试图模仿这种人类行为。然而，它在英语中的实现不如在其他语言中广泛。程序员通常更喜欢将所有英语单词打包到一个单独的字典中，而不是实现一个解析器来完成这项工作。这种策略对于欧洲语言是可行的，因为形态是有限的：名词形式、形容词形式或动词形式的数量是有限的。然而，将其扩展到英语以外的语言是笨拙的，因为它会显著增加词典的大小。

施乐公司的统计数据（表 12.24）表明，用于存储英语单词的技术对于许多其他语言来说成本非常高。最广泛使用的形态解析器——KIMMO——最初是为芬兰语构建的，这并不奇怪，因为芬兰语是屈折最丰富的语言之一。此外，虽然英语的屈折可以通过在词典中存储所有形式来处理，但通常需要借助形态解析器来处理诸如 *computer*、*computerize*、*computerization*、*recomputerize*（Antworth 1994）等形式，这些形式无法被词典编纂者全部预见。

**表 12.24** 来自施乐宣传单的一些语言统计数据

| 语言 | 词干数量 | 屈折形式数量 | 词典大小 (kb) |
| :--- | :--- | :--- | :--- |
| 英语 | 55,000 | 240,000 | 200–300 |
| 法语 | 50,000 | 5,700,000 | 200–300 |
| 德语 | 50,000 | 350,000 或无限（复合） | 450 |
| 日语 | 130,000 | 200 个后缀，20,000,000 个词形 | 500 |
| 西班牙语 | 40,000 | 3,000,000 | 200–300 |

### 12.7 形态解析

#### 12.7.1 形态的双层模型

使用一种内存消耗大的方法，词形还原可以通过一个包含所有单词及其所有可能屈折形式的词典来完成。然后，词典查找可以得到文本中每个单词的词元。尽管这种方法经常用于英语，但对于许多其他语言来说效率不高。我们现在介绍 Kimmo Koskenniemi（1983）的双层模型，它是通用的，并已被许多形态解析器采用。

双层形态模型使我们能够将单词的**表层形式**——单词在文本中的实际形式——与其**词汇形式**或**底层形式**——其语素序列——联系起来。Karttunen（1983）首次实现了这个模型，他将其命名为 KIMMO。后来的实现——PC-KIMMO 2——由 Antworth（1995）用 C 语言完成。

表 12.25 显示了表层形式和词汇形式之间对应的例子。词汇形式中的语素边界用 + 表示。

在双层模型中，表层形式和词汇形式之间的映射是同步的。两个字符串需要逐字母对齐。也就是说，第一个形式的第一个字母映射到第二个形式的第一个字母，依此类推。为了保持对齐，在任一形式中插入可能的空符号，用 ε 或 0 表示（如果希腊字母不可用）。它们反映了一个字母的删除或插入。表 12.26 显示了对齐的表层形式和词汇形式。

#### 12.7.2 解释语素

仅考虑屈折时，使用语法特征而不是语素来解释形态信息更容易。大多数形态解析器将词汇形式表示为词干及其特征的连接，而不是

表 12.25 表层形式和词汇形式

| 生成：词汇形式到表层形式 → | | |
| :--- | :--- | :--- |
| 英语 | dis+en+tangle+ed | disentangled |
| | happy+er | happier |
| | move+ed | moved |
| 法语 | dés+em+brouiller+é | désembrouillé |
| | dé+chanter+erons | déchanterons |
| 德语 | ent+wirren+end | entwirrend |
| | wieder+ge+schreiben+en | wiedergeschrieben |
| 解析：← 表层形式到词汇形式 | | |

### 12.7 形态解析

#### 12.7.3 有限状态转换器

双层模型通常使用有限状态转换器来实现。转换器是一种接受、翻译或生成字符串对的自动机。其弧上标有两个符号：第一个符号是输入，第二个是输出。当在弧上发生转换时，输入符号被转换为输出符号。例如，图12.6中的转换器接受或生成字符串 *abbbc*，并将其转换为 *zyyyx*。

有限状态转换器有形式化定义，类似于有限状态自动机。一个有限状态转换器由五个部分组成 $(Q, \Sigma, q_0, F, \delta)$，其中：

1.  $Q$ 是一个有限状态集。
2.  $\Sigma$ 是一个有限的符号或字符对 $i : o$ 的集合，其中 $i$ 是输入字母表中的符号，$o$ 是输出字母表中的符号。如我们所见，两个字母表都可能包含空转换。
3.  $q_0$ 是起始状态，$q_0 \in Q$。
4.  $F$ 是终止状态集，$F \subseteq Q$。
5.  $\delta$ 是转换函数 $Q \times \Sigma \rightarrow Q$，其中 $\delta(q, i, o)$ 返回自动机在状态 $q$ 并消耗输入符号对 $i : o$ 时所转移到的状态。

定义图12.6中自动机的五元组是 $Q = \{q_0, q_1, q_2\}$，$\Sigma = \{a : z, b : y, c : x\}$，$\delta = \{\delta(q_0, a : z) = q_1, \delta(q_1, b : y) = q_1, \delta(q_1, c : x) = q_2\}$，以及 $F = \{q_2\}$。

#### 12.7.4 法语动词的变位

形态有限状态转换器编码词典并表达所有合法的转换。弧上标有符号对，代表表层形式（单词）的字母和词汇形式（语素集）的字母。

表12.27展示了规则法语动词 *chanter*（“唱歌”）的将来时，其中后缀因人称和数而异，但被所有所谓的第一组动词共享。第一组动词占法语动词的绝大多数。表12.28展示了对齐形式，图12.7展示了相应的转换器。弧上标注了输入/输出对，其中左侧符号对应词汇形式，右侧符号对应表层形式。当词汇字符和表层字符相同时，如 $c : c$，我们只在弧上使用单个符号。

表12.27 法语动词 *chanter* 的将来时

| 数\人称 | 第一人称 | 第二人称 | 第三人称 |
| :--- | :--- | :--- | :--- |
| 单数 | chanterai | chanteras | chantera |
| 复数 | chanterons | chanterez | chanteront |

表12.28 对齐的词汇形式和表层形式

| 数\人称 | 第一人称 | 第二人称 | 第三人称 |
| :--- | :--- | :--- | :--- |
| 单数 | chanter+erai<br>chant000erai | chanter+eras<br>chant000eras | chanter+era<br>chant000era |
| 复数 | chanter+erons<br>chant000erons | chanter+erez<br>chant000erez | chanter+eront<br>chant000eront |

通过移除词干部分并在第一个状态上插入一个自循环转换（图12.8），这个转换器可以推广到任何第一组的规则法语动词。
图12.8中的转换器也会解析和生成不存在的形式。例如，我们可以虚构一个假想的法语动词 *palimoter*，它仍然可以被该转换器变位。相反，该转换器会成功解析不太可能的 *palimoterons*。这个过程被称为过度生成（在解析和生成中都是如此）。

只要输入是格式良好的，过度生成的危害并不大。然而，它可能导致一些错误的解析。考虑英语和德语中使用 *-er* 后缀构成的比较级。比较级转换器的原始实现会正确地将 *greater* 解析为 *great+er*，但也可能将 *better* 或 *reader* 解析为比较级。通过词典查找可以减少过度生成，即在词典中搜索解析结果。这可以消除不存在的单词。它也可以通过一组关于词缀的约束来限制，这些约束限制了词缀可以附加的词性——在这里是形容词。

#### 12.7.5 在罗曼语族语言中的应用

我们为法语动词变位创建的转换器可以轻松地移植到其他罗曼语族语言，如意大利语、西班牙语或葡萄牙语，如表12.29所示。

表12.29 意大利语动词 *cantare* 以及西班牙语和葡萄牙语动词 *cantar*（“唱歌”）的将来时

| 语言 | 数\人称 | 第一人称 | 第二人称 | 第三人称 |
| :--- | :--- | :--- | :--- | :--- |
| 意大利语 | 单数 | *canterò* | *canterai* | *canterà* |
| | 复数 | *canteremo* | *canterete* | *canteranno* |
| 西班牙语 | 单数 | *cantaré* | *cantarás* | *cantará* |
| | 复数 | *cantaremos* | *cantaréis* | *cantarán* |
| 葡萄牙语 | 单数 | *cantarei* | *cantarás* | *cantará* |
| | 复数 | *cantaremos* | *cantareis* | *cantarão* |

#### 12.7.6 歧义

在将来时的转换器中，没有歧义。也就是说，一个表层形式只有一个词汇形式和一个唯一的终止状态。现在时的情况并非如此（表12.30），并且

> *(je) chante* “我唱歌”
> *(il) chante* “他唱歌”

具有相同的表层形式，但分别对应第一人称单数和第三人称单数。

这对应于图12.9中的转换器，其中终止状态5和7是相同的。

表12.30 法语动词 *chanter* 的现在时

| 数\人称 | 第一人称 | 第二人称 | 第三人称 |
| :--- | :--- | :--- | :--- |
| 单数 | chante | chantes | chante |
| 复数 | chantons | chantez | chantent |

#### 12.7.7 有限状态转换器上的运算

有限状态转换器具有与有限状态自动机类似的数学性质。此外，它们可以被反转和组合：

-   设 $T$ 是一个转换器。反转 $T^{-1}$ 会反转转换函数的输入和输出符号。图12.6中转换器的转换函数变为 $\delta = \{\delta(q_0, z : a) = q_1, \delta(q_1, y : b) = q_1, \delta(q_1, x : c) = q_2\}$。
-   设 $T_1$ 和 $T_2$ 是两个转换器。组合 $T_1 \circ T_2$ 是一个转换器，其中 $T_1$ 的输出作为 $T_2$ 的输入。

反转和组合运算都会产生新的转换器。对于反转来说这是显而易见的。组合的证明稍微复杂一些。设 $T_1 = (\Sigma, Q_1, q_1, F_1, \delta_1)$ 和 $T_2 = (\Sigma, Q_2, q_2, F_2, \delta_2)$ 是两个转换器。组合 $T_3 = T_1 \circ T_2$ 定义为 $(\Sigma, Q_1 \times Q_2, \langle q_1, q_2 \rangle, F_1 \times F_2, \delta_3)$。转换函数 $\delta_3$ 使用转换函数 $\delta_1$ 和 $\delta_2$ 构建，并生成所有它们相互作用的对（Kaplan and Kay 1994）：

```
$\delta_3((s_1, s_2), i, o) = \{(t_1, t_2) | \exists c \in \Sigma \cup \varepsilon, t_1 \in \delta_1(s_1, i, c) \wedge t_2 \in \delta_2(s_2, c, o)\}$。
```

反转特性使转换器能够在生成或解析模式下运行。它们同时接受表层字符串和词汇字符串。第一个字符串的每个符号都映射到第二个字符串的符号。因此，你可以遍历自动机，从表层形式检索词汇形式，反之亦然。

表12.26 词汇形式与表层形式的对应关系

| 英语 | dis+en+tangle+ed | happy+er | move+ed |
| :--- | :--- | :--- | :--- |
| | ⇓⇓ ... | ⇓⇓ ... | ⇓⇓ ... |
| | dis0en0tangl00ed | happi0er | mov00ed |
| 法语 | dê+chanter+erons | cheval+ux | cheviller+é |
| | ⇓⇓ ... | ⇓⇓ ... | ⇓⇓ ... |
| | dé0chant000erons | cheva00ux | chevill000é |
| 德语 | singen+st | Grund+"e | Igel+Ø |
| | ⇓⇓ ... | ⇓⇓ ... | ⇓⇓ ... |
| | singe00st | Gründ00e | Igel00 |

语素。例如，Xerox解析器（Beersley and Karttunen 2003）对 *disentangled*、*happier* 和 *Gründe* 的输出是：

```
disentangle+Verb+PastBoth+123SP
happy+Adj+Comp
Grund+Noun+Masc+Pl+NomAccGen
```

其中特征 +Verb 表示动词，+PastBoth 表示过去时或过去分词，+123SP 表示任何人称、单数或复数；+Adj 表示形容词，+Comp 表示比较级；+Noun 表示名词，+Masc 表示阳性，+Pl 表示复数，+NomAccGen 表示主格、宾格或属格。（所有这些形式都是有歧义的，Xerox解析器为每个形式显示了不止一种解释。）

给定这些新的词汇形式，解析器必须将特征符号与字母或空符号对齐。然而，原则没有改变（图12.5）。

组合使我们能够分解形态现象。有时，使用介于表层形式和词汇形式之间的中间形式来制定解决方案会更容易。词形与语素序列之间的对应关系并非直接，而是通过一系列转换级联获得。组合使我们能够压缩这个级联，并用单个转换器替换其中涉及的转换器（Karttunen 等人，1992）。

### 12.8 延伸阅读

狄奥尼修斯·特拉克斯在公元前二世纪为希腊语确定了词性。自那时起，词性就没有改变过，他的语法著作至今读来仍很有趣，参见 Lallot (1998)。Ducrot 和 Schaeffer (1995) 是一本简短易读的法语著作，介绍了词性的历史。

关于有限状态形态学的论述可以在 Sproat (1992) 和 Ritchie 等人 (1992) 的著作中找到。Roche 和 Schabes (1997) 是一本有用的书，描述了有限状态机在语言处理中的基本算法和应用，特别是针对法语。Kornai (1999) 涵盖了其他方面和语言。Kiraz (2001) 讨论了闪米特语族的形态学：叙利亚语、阿拉伯语和希伯来语。Beesley 和 Karttunen (2003) 详细描述了与历史上的 Xerox 工具相关的双层模型。

通用的有限状态转换器工具包可在线获取。它们包括 FSA 工具（van Noord 和 Gerdemann 2001）、FSM 库（Mohri 等人 1998）及其后续版本 OpenFst。²

尽管本章中的词形还原器使用了转换器和规则，但也可以使用分类器来制定词形还原，这些分类器可以在标注语料库上进行训练。有关这些技术的有趣论述，请参见 Chrupala (2006)，有关实现，请参见 Björkelund 等人 (2010)。

² https://www.openfst.org/.

## 第 13 章
### 子词分词

在第 12 章《词、词性和形态学》中，我们使用规则将单词拆分为语素。表 12.24 中的图表显示，这大大减少了词典的大小。然而，编写形态解析器需要语言学知识，这些知识有时难以表述和实现。在本章中，我们将讨论从语料库中提取子词的自动技术，这些子词通常与语素匹配，并使我们能够为词典设置大小限制。

我们将首先研究一种算法，该算法利用字符分布的基本统计信息来识别语素，而无需任何语言规则知识。然后，我们将研究另外三种基于统计的自动方法来推导子词，即字节对编码（Byte-Pair Encoding, BPE）（Gage, 1994; Sennrich 等人, 2016）、WordPiece（Schuster & Nakajima, 2012）和 Unigram/SentencePiece（Kudo, 2018; Kudo & Richardson, 2018）。

Schuster 和 Nakajima (2012) 将他们的词汇模型应用于日语和韩语的语音搜索。他们的词汇表由两种语言共享的 200,000 个子词组成。Sennrich 等人 (2016) 表明 BPE 可以提高机器翻译的质量，而 Wu 等人 (2016) 是翻译中子词分词的另一个例子。

### 13.1 自动推导语素

Déjean (1998) 提出了一种发现语言语素的算法。其核心思想是，语素对应于固定的字符序列，而位于语素之前或之后、从而标记边界的字母具有更随机的分布。输入是一个原始语料库，该算法包含两个步骤：首先，从高频的词前缀和词后缀中选择第一组语素。然后，用行为类似于这些高频语素的语素来补充这个集合。

表 13.1 最常见的语素

| 语言 | 语素 |
| :--- | :--- |
| 英语 | -e -s -ed -ing -al -ation -ly -ic -ent |
| 法语 | -s -e -es -ent -er -ds -re -ation -ique |
| 德语 | -en -e -te -ten -er -es -lich -el |
| 土耳其语 | -m -in -lar -ler -dan -den -inl -ml |
| 斯瓦希里语 | -wa -ia -u -eni -o -isha -ana -we wa- m- ku- ali- ni- aka- ki- vi- |

1.  对于第一步，让我们从词前缀开始。该算法生成所有以单个字符开头的词前缀，并为每个前缀计算其后跟字符的分布。如果该分布中的字符数量大于字母表大小的一半，并且出现频率最高的下一个字符在分布中所占比例小于 50%，则该前缀是一个语素。我们通过反转单词，对词后缀应用相同的算法。

2.  接下来，我们通过将每个单词拆分为前缀和后缀来补充语素列表。对于给定的前缀，如果超过一半的后缀属于在步骤 1 中发现的语素，我们也认为其余的后缀是语素。我们还将此规则应用于给定的后缀，以找到带前缀的语素。两个步骤都有一个截止频率。

表 13.1 显示了 Déjean (1998) 在几种语言中发现的最常见语素。

使用这些列表，我们使用最长匹配算法对单词进行分词。我们使用由语素析取构成的正则表达式来实现它。为了提取后缀，我们需要反转相应的字符串。在下面的代码中，我们构建了表 13.1 中英语语素的列表并将其反转：

```
suffix_morphemes = ['-e', '-s', '-ed', '-ing',
                    '-al', '-ation', '-ly', '-ic', '-ent']
rev_morphemes = ['^' + suffix[1:][::-1] for
                 suffix in suffix_morphemes]
```

我们按长度递减对语素进行排序，并创建正则表达式：

```
s_patterns = sorted(rev_morphemes,
                   key=lambda x: (-len(x), x))
s_regex = '|'.join(s_patterns)
```

最后，我们使用以下函数对单词进行分词：

```
import regex as re

re.findall(s_regex + '|\p{L}+', word[::-1])
```

例如，对单词 *celebration* 进行分词：

```
list(map(lambda x: x[::-1], re.findall(s_regex +
    '|\p{L}+', 'celebration'[::-1]))[::-1])

['celebr', 'ation']
```

### 13.2 字节对编码

虽然 Déjean (1998) 设计上述方法时考虑了自然语言处理，但 Gage (1994) 创建字节对编码（BPE）是作为一种压缩算法。他的程序读取以字节形式表示的数据序列，并将最频繁出现的相邻字节对替换为原始数据中不存在的单个字节。此过程递归重复，并将找到的每对字节及其替换存储在表中。我们可以从该表中恢复原始数据。

#### 13.2.1 算法概述

Sennrich 等人 (2016) 改编了原始的 BPE 算法，以便从语料库中自动构建子词词典。这些子词由单个字符、字符序列（可能是一个完整的单词）组成，词典的大小是预先固定的。算法的主要步骤是：

1.  将语料库拆分为单个字符。这些字符将是初始子词，并构成初始词汇表；
2.  然后：
    (a) 从语料库中提取出现频率最高的相邻字符对；
    (b) 合并该字符对，并将相应的子词添加到词汇表中；
    (c) 用新的子词替换语料库中所有出现的该字符对；
    (d) 重复此过程，直到达到所需的词汇表大小。

#### 13.2.2 预分词

BPE 通常不会跨越空格。这意味着我们可以通过对语料库进行预分词和词频统计来加速学习过程。
最简单的预分词使用空格作为分隔符，我们使用第 9.2.1 节中的这个正则表达式来匹配单词、数字和其余部分（不包括空格）：

```
pattern = r'\p{L}+|\p{N}+|[^\s\p{L}\p{N}]+'
```

要将其应用于语料库，我们首先将其作为字符串读取并存储在 `text` 变量中。然后我们使用以下代码对其进行预分词，其中我们保留单词位置，如第 9.5.2 节所述：

```
import regex as re

words = [(match.group(), (match.start(), match.end()))
         for match in re.finditer(pattern, text)]
```

将此代码应用于包含《伊利亚特》和《奥德赛》的语料库，我们得到单词：

```
[('BOOK', (0, 4)), ('I', (5, 6)), ('The', (10, 13)),
('quarrel', (14, 21)), ('between', (22, 29)),
('Agamemnon', (30, 39)), ('and', (40, 43)),
('Achilles', (44, 52)), ...]
```

单词位置将使我们能够恢复原始文本。然而，在本节的其余部分，为了简化代码，我们将它们放在一边，并使用 `findall()` 定义一个 `pretokenize()` 函数：

```
def pretokenize(pattern, text):
    return re.findall(pattern, text)
```

这种预分词相当基础，因为它会为标点符号序列创建单个标记。我们可以改进它，例如，扩展正则表达式，为每个标点符号创建一个标记：

```
r'\p{L}+|\p{N}+|\p{P}|[^\s\p{L}\p{N}\p{P}]+'
```

在接下来的实现中，我们将使用一个类来封装 BPE 函数。到目前为止，该类仅包含预分词，我们在创建 BPE 对象时定义预分词模式：

```
class BPE():
    def __init__(self):
        self.pattern = r'\p{L}+|\p{N}+|[^\s\p{L}\p{N}]+'

    def pretokenize(self, text):
        return re.findall(self.pattern, text)
```

我们将在接下来的章节中添加所需的其他函数及其描述。

#### 13.2.3 初始词汇表

初始词汇表由单个字符组成，我们从这些字符开始迭代构建子词。为此，我们创建一个字典 `words_bpe`，将单词与其子词关联起来，从这些字符开始。我们使用单词字符串作为键，使用一个包含单词频率 `freq` 和构建中的子词列表 `swords` 的字典作为值。

我们使用 `Counter` 类统计预分词文本中的单词：

```
>>> from collections import Counter

>>> bpe = BPE()
>>> words = bpe.pretokenize(text)
>>> word_cnts = Counter(words)
>>> word_cnts.most_common(5)
```

结果如下：
[(',', 19518), ('the', 15311), ('and', 11521),
('of', 8677), ('.', 6870)]

利用 word_cnts，我们创建一个新函数来初始化添加到类中的子词。我们还从语料库中提取字符集，并将其赋值给 self.vocab：

```
def _bpe_init(self, text):
    words = self.pretokenize(text)
    word_cnts = Counter(words)
    self.words_bpe = {
        word: {'freq': freq,
               'swords': list(word)}
        for word, freq in word_cnts.items()}
    self.vocab = list(
        set([char for word in self.words_bpe
                    for char in self.words_bpe[word]['swords']]))
```

运行：

```
>>> bpe = BPE()
>>> bpe._bpe_init(text)
```

我们得到字典条目：

```
>>> bpe.words_bpe['her']
{'freq': 1147, 'swords': ['h', 'e', 'r']}
```

完成这个初始步骤后，我们就可以实现词汇表的构建。这是一个循环过程，在每次迭代中，我们通过合并最频繁的子词对来更新 swords 的值。

#### 13.2.4 统计二元组

我们使用以下函数统计相邻的符号对（字符或子词）：

```
def _count_bigrams(self):
    self.pair_cnts = Counter()
    for word_dict in self.words_bpe.values():
        swords = tuple(word_dict['swords'])
        freq = word_dict['freq']
        for i in range(len(swords) - 1):
            self.pair_cnts[swords[i:i + 2]] += freq
```

在第一次迭代中，我们有：

```
>>> bpe = BPE()
>>> bpe._bpe_init(text)
>>> bpe._count_bigrams()
>>> max(bpe.pair_cnts, key=bpe.pair_cnts.get)
('h', 'e')
```

#### 13.2.5 合并词对

我们在 words_bpe 的所有子词中合并 ('h', 'e') 这一对，使得

```
['h', 'e', 'r']
```

变为：

```
['he', 'r']
```

我们使用下面的函数应用此操作，其中 pair 和 swords 都是列表。我们遍历子词，并用其元素或匹配到的词对来扩展一个新列表：

```
def _merge_pair(self, pair, swords):
    pair_str = ''.join(pair)
    i = 0
    temp = []
    while i < len(swords) - 1:
        if pair == swords[i:i + 2]:
            temp += [pair_str]
            i += 2
        else:
            temp += [swords[i]]
            i += 1
    if i == len(swords) - 1:
        temp += [swords[i]]
    swords = temp
    return swords
```

将此操作应用于 they 时，我们得到：

```
>>> bpe._merge_pair(['h', 'e'], ['t', 'h', 'e', 'y'])
['t', 'he', 'y']
```

#### 13.2.6 构建合并规则

我们现在可以构建合并列表，该函数获取最频繁的相邻子词对，在所有 words_bpe 字典中合并它，并重复此过程直到达到预定的词汇表大小。我们称此函数为 fit()。当它终止时，我们使用 _build_vocab() 将这些词对添加到初始字符集中：

```
def fit(self, text):
    self._bpe_init(text)

    self.merge_ops = []
    for _ in range(self.merge_cnt):
        self._count_bigrams()
        self.best_pair = max(self.pair_cnts,
                            key=self.pair_cnts.get)
        merge_op = list(self.best_pair)
        self.merge_ops.append(merge_op)
        for word_dict in self.words_bpe.values():
            word_dict['swords'] = self._merge_pair(
                merge_op,
                word_dict['swords'])
    self._build_vocab()
```

```
def _build_vocab(self):
    swords = list(map(lambda x: ''.join(x), self.merge_ops))
    self.vocab += swords
```

在运行此函数之前，我们需要修改 `__init__()` 函数以指定合并次数：

```
def __init__(self, merge_cnt=200):
    self.pattern = r'\p{L}+|\p{N}+|[^\s\p{L}\p{N}]+'
    self.merge_cnt = merge_cnt
```

我们运行程序：

```
>>> bpe = BPE()
>>> bpe.fit(text)
```

对于我们的荷马作品语料库，`bpe.merge_ops[:5]` 中的前五次合并是：

```
[['h', 'e'], ['t', 'he'], ['a', 'n'], ['i', 'n'], ['o', 'u']]
```

#### 13.2.7 编码

一旦我们推导出合并操作列表，我们就可以按照创建它们的相同顺序将这些操作应用于单词的字符：

```
def encode(self, word):
    swords = list(word)
    for op in self.merge_ops:
        swords = self._merge_pair(op, swords)
    return swords
```

对于 *therefore*，结果如下：

```
>>> bpe = BPE()
>>> bpe.fit(text)
>>> bpe.encode('therefore')
['there', 'fore']
```

在 `fit()` 中，我们定义了一个由训练语料库中的字符和子词组成的词汇表。通过进一步处理，我们可以将此集合之外的字符映射为 'UNK'。否则，初始词汇表将包含所有 Unicode 字符。

#### 13.2.8 分词

要对文本进行分词，我们首先应用预分词。然后我们编码其所有单词。为了加速合并过程，我们使用缓存：

```
def tokenize(self, text):
    tokenized_text = []
    cache = {}
    words = self.pretokenize(text)
    for word in words:
        if word not in cache:
            cache[word] = self.encode(word)
        subwords = cache[word]
        tokenized_text += subwords
    return tokenized_text
```

我们现在可以对整个文本进行分词，例如维吉尔的这句引文。¹

> Exiled from home am I; while, Tityrus, you
Sit careless in the shade

```
bpe = BPE(pattern)
bpe.fit(text)
ecloges_str = """Sit careless in the shade"""

>>> bpe.tokenize(ecloges_str)
['S', 'it', 'c', 'are', 'le', 's', 's', 'in', 'the', 's',
 'had', 'e']
```

#### 13.2.9 可视化空白符

在上一段的分词字符串中，我们丢失了可视的单词分隔符。这使得阅读困难，并且可能有点令人困惑。GPT2 (Radford et al., 2019) 通过预分词提供了一种解决方案，该预分词创建带有前导空白符的初始标记，然后将空白符替换为 Ġ 字符。

这个想法很容易实现。我们只需要修改预分词模式，使其匹配一个可能的前导空白符：

```
pattern = r' ?\p{L}+| ?\p{N}+| ?[^\s\p{L}\p{N}]+'
```

以及预分词函数来转换前导空白符。我们添加一个 `leading_space` 参数来选择这种预分词方式：

¹ Nos patriam fugimus; tu, Tityre, lentus in umbra, Virgil, *Eclogues*, Rhoades, James, translator. London: Oxford University Press, 1921.

```
def __init__(self, merge_cnt=200, leading_space=False):
    self.merge_cnt = merge_cnt
    self.leading_space = leading_space
    if leading_space:
        self.pattern = r' ?\p{L}+| ?\p{N}+| ?[^\s\p{L}\p{N}]+'
    else:
        self.pattern = r'\p{L}+|\p{N}+|[^\s\p{L}\p{N}]+'

def pretokenize(self, text):
    words = re.findall(self.pattern, text)
    if self.leading_space:
        words = [''.join(('Ġ', word[1:]))
                 if word[0] == ' ' else word
                 for word in words]
    return words
```

我们使用这种预分词方式再次在语料库上运行程序，并获得新的合并规则。然后我们应用这些规则对维吉尔的诗句进行分词，得到：

```
['S', 'it', 'Ġc', 'a', 're', 'l', 'ess', 'Ġin', 'Ġthe',
 'Ġsh', 'ad', 'e']
```

这样我们能更容易地看到单词。

#### 13.2.10 使用字节

到目前为止，我们一直使用 Unicode 字符作为初始词汇表。由于 Unicode 大约有 150,000 个字符，如果我们想在任何语言、任何类型的文本上训练 BPE，这可能导致一个非常大的词表。这就是为什么 GPT-2 分词器使用了 Gage (1994) 的原始字节级编码，并将初始符号集限制为 256 个可能的字节。

为了使字节可打印，GPT-2 预分词将所有 ASCII 和 Latin-1 控制字符或不可打印字符替换为一个偏移了 256 的码位。这些字符的码位范围是 [0, 32] 和 [127, 160]，加上软连字符 173，参见表 4.1 和 4.3。总共有 68 个字符，我们将其编号为 0 到 67。我们使用函数 chr(n + 256) 对它们进行偏移，其中 n 是它们的序号，从 0 到 67。对于上一节中的空白符，这是第一个被偏移的字符，我们有：

```
>>> chr(ord(' ') + 256)
'Ġ'
```

虽然这种技术导致了更小的词表，但它损害了非 ASCII 字符的可读性，因此也损害了英语以外语言的可读性。例如，像 é 或 ā 这样的字母的 UTF-8 编码由两个字节组成，显示为 'Ã©' 和 'Ä'。印度语系或中文字符则会导致三个或四个这样的字节。

### 13.3 WordPiece 分词器

WordPiece（Schuster & Nakajima, 2012; Wu et al., 2016）是一种类似于 BPE 的分词器：它通过合并相邻的符号对，从语料库中逐步构建一个子词词表。然后，它使用这些子词对文本进行分词。然而，存在两个主要区别：

1.  合并一对符号的标准是生成的语言模型的质量；参见第 10 章，*词序列*；
2.  分词使用了一种贪心最长匹配算法。

对每一对符号进行精确的语言模型比较将极其昂贵。这就是为什么 Schuster 和 Nakajima（2012）应用了一系列简化措施，但不幸的是，他们并未详细描述这些措施。

在缺乏进一步信息的情况下，我们将推测 WordPiece 使用了一个简单的单字语言模型。这将加速计算。一个长度为 $N$ 的子词序列 $(x_1, x_2, ..., x_N)$ 的似然度为 $\prod_{i=1}^N P(x_i)$；使用对数，这等价于 $\sum_{i=1}^N \log P(x_i)$。给定一个在原始序列中出现 $C(xy)$ 次的相邻子词对 $(x, y)$，模型的对数似然度等价于：

$$\sum_{\substack{i=1 \ x_i, x_{i+1} \neq x, y}}^N \log P(x_i) + C(xy)(\log P(x) + \log P(y)).$$

当我们合并这对符号时，对数似然度变为：

$$\sum_{\substack{i=1 \ x_i, x_{i+1} \neq x, y}}^N \log P(x_i) + C(xy) \log P(xy).$$

这两个对数似然度之间的差异为：

$$C(xy) \cdot (\log P(xy) - \log P(x) - \log P(y)).$$

为了构建词表，我们像 BPE 一样迭代进行，在每一步中，我们选择能最大程度改善上述标准的符号对。

#### 13.3.1 预分词与初始词表

与 BPE 类似，WordPiece 使用基于空格的预分词（对应于 `str.split()` 函数），随后对标点符号进行分词（Google, 2019）。我们使用以下正则表达式来执行此操作：

```
pattern = r'\p{P}|[^\s\p{P}]+'
```

我们统计预分词后的单词，并将它们存储在与 BPE 相同的数据结构中。与 BPE 一样，我们跟踪单词的起始位置，这次使用 '▁'（U+2581）字符。

用于预分词文本和统计单词的 WordPiece 代码与 BPE 非常相似。我们还从语料库中提取字符集。这构成了初始词表：

```
class WordPiece():
    def __init__(self, merge_cnt=200):
        self.pattern = r'\p{P}|[^\s\p{P}]+'
        self.merge_cnt = merge_cnt

    def pretokenize(self, text):
        words = re.findall(self.pattern, text)
        words = list(map(lambda x: '▁' + x, words))
        return words

    def _wp_init(self, text):
        words = self.pretokenize(text)
        word_cnts = Counter(words)
        self.words_wp = {
            word: {'freq': freq, 'swords': list(word)}
            for word, freq in word_cnts.items()}
        self.vocab = list(
            set([char for word in self.words_wp
                 for char in self.words_wp[word]['swords']]))
```

在荷马的作品上运行它：

```
>>> wp = WordPiece()
>>> wp._wp_init(text)
>>> wp.words_wp
```

输出结果为：

```
{'_BOOK': {'freq': 24, 'swords': ['▁', 'B', 'O', 'O', 'K']},
 '_I': {'freq': 3202, 'swords': ['▁', 'I']},
 '_The': {'freq': 548, 'swords': ['▁', 'T', 'h', 'e']},
 '_quarrel': {'freq': 28, 'swords': ['▁', 'q', 'u', 'a',
 'r', 'r', 'e', 'l']},
 ...}
```

#### 13.3.2 计算增益

给定一对相邻符号，我们现在可以计算它们合并前后的模型似然度。我们对所有符号对执行此操作：

```
def _calc_pair_gains(self):
    sword_cnts = Counter()
    self.pair_gains = Counter()
    for word_dict in self.words_wp.values():
        subwords = tuple(word_dict['swords'])
        freq = word_dict['freq']
        for i in range(len(subwords) - 1):
            sword_cnts[subwords[i]] += freq
            self.pair_gains[subwords[i:i + 2]] += freq
        sword_cnts[subwords[len(subwords) - 1]] += freq
    pair_cnt = sum(self.pair_gains.values())
    sword_cnt = sum(sword_cnts.values())
    for pair in self.pair_gains:
        self.pair_gains[pair] *= (
            log(self.pair_gains[pair]/pair_cnt)
            - log(sword_cnts[pair[0]]/sword_cnt)
            - log(sword_cnts[pair[1]]/sword_cnt))
```

我们按改善程度降序排列符号对。对于荷马的《伊利亚特》和《奥德赛》，结果如下：

```
>>> wp = WordPiece()
>>> wp._wp_init(text)
>>> wp._calc_pair_gains()
>>> sorted(wp.pair_gains, key=wp.pair_gains.get, reverse=True)

[('t', 'h'), ('h', 'e'), ('a', 'n'), ('__', 't') ...]
```

#### 13.3.3 构建子词

我们从这个列表中选择最佳符号对，并在 `self.words_wp` 的所有子词中合并其所有出现。我们使用与 BPE 相同的函数：

`_merge_pair(self, pair, swords)`

我们循环重复此操作，在每次迭代中，我们选择能最大程度改善语言模型的符号对，并在所有单词中合并它。当我们达到预定义的子词数量（此处为 200）时，我们停止循环：

```
def fit(self, text):
    self._wp_init(text)

    self.merge_ops = []
    for _ in range(self.merge_cnt):
        self._calc_pair_gains()
        self.best_pair = max(self.pair_gains,
                            key=self.pair_gains.get)
        merge_op = list(self.best_pair)
        self.merge_ops.append(merge_op)
        for word_dict in self.words_wp.values():
            word_dict['swords'] = self._merge_pair(merge_op,
                                                  word_dict['swords'])
    self._build_vocab()

def _build_vocab(self):
    swords = list(map(lambda x: ''.join(x), self.merge_ops))
    self.vocab += swords
```

一旦我们提取了子词，我们就将它们添加到初始符号中以构建最终词表：`self.vocab`。
对于荷马的作品，最初的合并操作是：

```
>>> wp = WordPiece()
>>> wp.fit(text)
>>> wp.merge_ops
[['t', 'h'], ['th', 'e'], ['a', 'n'], ['an', 'd'], ...]
```

#### 13.3.4 编码

分词使用基于空格的预分词（Google, 2019），然后使用贪心最长匹配算法，我们可以用正则表达式来实现。为了创建正则表达式，我们按子词长度对词表进行排序，并创建所有字符串的析取式。我们对它们进行转义以匹配元字符的字面值：

```
def _create_regex(self):
    self.vocab.sort(key=lambda x: -len(x))
    # We escape metachars as for '.'
    self.vocab = [re.escape(word) for word in self.vocab]
    self.sword_regex = '|'.join(self.vocab)
```

我们在 `_build_vocabulary()` 结束时调用此 `_create_regex()` 函数：

```
def _build_vocab(self):
    swords = list(map(lambda x: ''.join(x), self.merge_ops))
    self.vocab += swords
    self._create_regex()
```

再次运行拟合过程，我们得到：

```
>>> wp = WordPiece()
>>> wp.fit(text)
>>> wp.sword_regex
'__Trojans|__should|__their|__which|__would|__about|__shall| ...
```

我们使用 `re.findall()` 查找所有子词，就像

```
>>> re.findall(wp.sword_regex, '__Therefore')
['__The', 're', 'fore']
```

如果单词包含词表中没有的字符，匹配可能会失败，无法正确分割单词。例如，在我们使用的语料库中，没有 é，`__touché` 的分割结果为：

```
>>> re.findall(wp.sword_regex, '__touché')
['__to', 'u', 'ch']
```

其中 é 在末尾缺失了。
为了处理这些情况，我们向类中添加一个未知符号，并用它替换整个单词：

```
self.unk_word = '[UNK]'
```

我们现在可以编写一个完整的编码函数，检查分割是否丢失了任何字符：

```
def encode(self, word):
    subwords = re.findall(self.sword_regex, word)
    if ''.join(subwords) != word:
        # some subwords are not in the vocabulary
        subwords = [self.unk_word]
    return subwords
```

我们得到：

```
>>> wp.encode('__Therefore')
['__The', 're', 'fore']
>>> wp.encode('__touché')
['[UNK]']
```

#### 13.3.5 分词

最后，我们编写一个完整的分词函数。它使用缓存以避免重复计算，并且与 BPE 的函数相同：

```
def tokenize(self, text):
    tokenized_text = []
    cache = {}
    words = self.pretokenize(text)
    for word in words:
        if word not in cache:
            cache[word] = self.encode(word)
        subwords = cache[word]
        tokenized_text += subwords
    return tokenized_text
```

对维吉尔诗句的分词产生：

```
>>> wp = WordPiece()
>>> wp.fit(text)
>>> swords = wp.tokenize('Sit careless in the shade!')
>>> swords
['__S', 'it', '__c', 'ar', 'e', 'le', 's', 's', '__in',
 '__the', '__sh', 'ad', 'e', '__', '!']
```

#### 13.3.6 BERT 的 WordPiece

WordPiece 最流行的实现可能是在 BERT 中。在这个变体中，分词器使用 ## 序列来标记续接片段，而不是使用 __ 前缀来标记单词的开头。我们使用此函数将我们的表示法转换为 BERT 的表示法：

def bert_wp(swords):
    i = 0
    while i < len(swords) - 1:
        if swords[i] == '__':
            swords = swords[:i] + \
                [''.join([swords[i], swords[i + 1]])] + swords[i + 2:]
        i += 1
    return [sword[1:] if sword[0] == '__' else '##' + sword
            for sword in swords]

我们得到：

```
>>> bert_wp(swords)
['S', '##it', 'c', '##ar', '##e', '##le', '##s', '##s',
 'in', 'the', 'sh', '##ad', '##e', '!']
```

### 13.4 Unigram 分词器

通常，一个词可以有多种分词方式。例如，给定词汇表 $V = \{t, h, e, th, he, the\}$，单词 *the* 有四种可能的分词方式：

- ['t', 'h', 'e']
- ['th', 'e']
- ['t', 'he']
- ['the']

BPE 和 WordPiece 总是产生相同的结果，因为它们使用确定性算法，要么应用一系列合并操作，要么寻找最长匹配。在本节中，我们将描述一种最大化单字语言模型（Unigram Language Model）的算法（Kudo, 2018）。这意味着，对于一个给定的单词，在所有可能的分词方式中，分词器会保留具有最大似然性的那一种。

与 BPE 类似，我们首先进行预分词，将文本分割成单词。然后，给定一个子词词汇表 $V$ 和一个单词 $w$，其中

$w = \text{concat}(sw_1, sw_2, ..., sw_n)$ 且 $\forall i \in 1..n, sw_i \in V$，

$w$ 的 Unigram 分词是使以下乘积最大化的子词序列 $sw_1, sw_2, ..., sw_n$：

$\prod_{i=1}^{n} P(sw_i)$

该乘积遍历所有可能的子词。

使用我们之前的例子，$V = \{t, h, e, th, he, the\}$ 和单词 *the*，分词器会评估四个乘积：

1. $P(t) \times P(h) \times P(e)$，
2. $P(th) \times P(e)$，
3. $P(t) \times P(he)$，
4. $P(the)$，

并选择概率最高的那个。这些可能的分词方式对应于图 13.1 中所示的转换。

![图 13.1 *the* 的可能分词方式](img/39cfff310d50245d61f3d39d37c665c1_389_0.png)

为防止算术下溢，在我们的实现中，如同第 10.3 节，我们将用负对数和（即负对数似然，NLL）来替代乘积：

$$-\sum_{i=1}^{n} \log P(sw_i)$$

我们将最小化这个值。

#### 13.4.1 初始类

对于这个描述，我们可以创建一个初始的 Unigram 类，它将使用以下模式进行预分词：

```
words = re.findall(r'\p{P}|[^\s\p{P}]+', text)
```

并且像 WordPiece 一样，我们在单词前添加 '▁' 前缀。

```
class Unigram():
    def __init__(self, uni_probs):
        self.uni_probs = uni_probs
        self.pattern = r'\p{P}|[^\s\p{P}]+'

    def pretokenize(self, text):
        words = re.findall(self.pattern, text)
        words = list(map(lambda x: '▁' + x, words))
        return words
```

然而，到目前为止，我们还不能创建一个 Unigram 对象，因为我们还没有单字概率的估计值。这将是下一节的主题。

#### 13.4.2 估计概率

为了计算一种分词方式的似然性，我们需要估计子词的概率，例如 $P(th)$。由于一个词有多种可能的分词方式，我们不能直接估计这些概率。我们将迭代进行：

1.  首先，使用初始的 BPE 分词计算子词分布的估计值；
2.  然后，使用这些估计值找到能使单字概率最大化的单词分词方式；
3.  使用这种分词方式计算子词分布的新估计值；
4.  从步骤 2 开始重复此过程，直到子词概率分布收敛。

这个过程被称为**期望最大化**（expectation-maximization）。在实践中，我们只重复几次。

我们从第一步开始，使用 BPE 对文本进行分词。由于单字语言模型用 `__` 标记单词的开头，我们修改第 13.2 节中 BPE 类的预分词方法：

```
class BPE():
    def __init__(self, merge_cnt=200):
        self.merge_cnt = merge_cnt
        self.pattern = r'\p{P}|[^\s\p{P}]+'

    def pretokenize(self, text):
        words = re.findall(self.pattern, text)
        words = list(map(lambda x: '__' + x, words))
        return words
```

类的其余部分相同，我们可以拟合 BPE 模型：

```
bpe = BPE()
bpe.fit(text)
tokens = bpe.tokenize(text)
```

然后我们统计词频，并创建一个包含相对频率负对数的字典。我们使用这个函数：

```
def calc_nll(tokens):
    token_cnts = Counter(tokens)
    total_cnt = token_cnts.total()
    uni_probs = {token: -log(cnt/total_cnt) for
                 token, cnt in token_cnts.items()}
    return uni_probs
```

将其应用于语料库：

```
>>> uni_probs_bpe = calc_nll(tokens)
>>> uni_probs_bpe['her']
5.885
```

这些值足以运行第一次 Unigram 分词迭代。我们将在第 13.4.4 节中，当我们用初始频率对文本进行分词后，描述期望最大化的后续步骤。

#### 13.4.3 寻找最佳分词

现在我们已经设计了一种构建初始词汇表的方法，让我们深入探讨单词分词。我们将研究两种技术：一种是暴力搜索所有可能的分词方式，另一种是使用 Viterbi 算法的更节省资源的方法。

##### 暴力搜索

给定一个单词，暴力算法会生成所有可能的子字符串序列。为此，我们用布尔值对字符间的分割点进行建模。在图 13.1 中，字符间的节点对应于起始节点和结束节点之间的节点，即 $q_1$ 和 $q_2$。如果布尔值为 1，我们就在两个字符之间分割字符串。

通过改变所有值，我们枚举所有可能的分割。表 13.2 显示了 *the* 在 ($q_1$, $q_2$) 四种可能值下的子词。

现在让我们编写 `split_word()` 函数，它根据作为二进制数字字符串给出的分割点来分割 `string`。我们遍历分割点，如果值为 1 就创建一个新列表：

```
@staticmethod
def split_word(string, splitpoints):
    subwords = []
    prev_sp = 0
    for i, sp in enumerate(splitpoints, start=1):
        if sp == '1':
            subword = string[prev_sp:i]
            prev_sp = i
            subwords.append(subword)
    subword = string[prev_sp:]
    subwords.append(subword)
    return subwords
```

表 13.2 *the* 的可能分割，其中 $q_1$ 和 $q_2$ 是图 13.1 自动机中的节点。1 表示分割，0 表示不分割

| $q_1$ | $q_2$ | 结果分割 |
|---|---|---|
| 0 | 0 | ['the'] |
| 0 | 1 | ['th', 'e'] |
| 1 | 0 | ['t', 'he'] |
| 1 | 1 | ['t', 'h', 'e'] |

让我们将这个函数作为静态方法包含在 Unigram 类中。对于 *there*，我们将分割点建模为四个布尔值的字符串，例如 '0110'：

```
>>> Unigram.split_word('there', '0110')
['th', 'e', 're']
```

为了生成二进制数字字符串，如 '0110'，我们将使用 Python 的格式化字符串字面量。这些字面量由一个 f 前缀和一个用花括号括起来的内容组成，f'{number:formatting}'。内容是一个带有格式规范的数字。格式说明符是一种迷你语言，有许多选项。这里我们将使用字面量：f'{number:0{number_of_bits}b}'，它表示将数字格式化为指定位数的二进制数，并用零填充。

对于一个有 *n* 个字符的单词，我们有 $2^{n-1}$ 个对应于可能分割点的二进制数字序列。这是幂集的一个变体，这里应用于子序列。为了创建分词方式，我们生成从 0 到 $2^{n-1}$ 的所有数字，这些数字用 $n-1$ 位编码，然后调用 Unigram.split_word()：

```
word = 'there'
cnt_sp = len(word) - 1
candidates = []
for i in range(2**cnt_sp):
    splitpoints = f'{i:0{cnt_sp}b}'
    candidates += [Unigram.split_word(word, splitpoints)]
candidates
```

结果如下：

```
[['there'],
 ['ther', 'e'],
 ['the', 're'],
 ['the', 'r', 'e'],
 ...
 ['t', 'h', 'e', 'r', 'e']]
```

现在我们有了这些序列，就可以计算单词分词的最大似然性，或者在这里是最小的对数和。我们的暴力分词器生成所有分词方式，评估它们的似然性，并返回最可能的一种。我们将单词长度限制为 20 个字符。

```
def encode(self, word):
    cnt_sp = len(word) - 1
    if cnt_sp > 20:
        return list(word)
    candidates = []
    for i in range(2**cnt_sp):
        splitpoints = f'{i:0{cnt_sp}b}'
        candidates += [Unigram.split_word(word, splitpoints)]
    return min(
        [(cand,
          sum(map(lambda x: self.uni_probs.get(x, 1000), cand))
          ) for cand in candidates],
        key=lambda x: x[1])
```

当某个片段不在词汇表中时，我们为其分配一个极不可能的值：1000。然后我们使用以下方法对文本进行分词：

```python
def tokenize(self, text):
    cache = {}
    nll_text = 0.0
    tokenized_text = []
    words = self.pretokenize(text)
    for word in words:
        if word not in cache:
            cache[word] = self.encode(word)
        subwords, nll = cache[word]
        tokenized_text += subwords
        nll_text += nll
    return tokenized_text, nll_text
```

这种暴力搜索具有指数级复杂度。这使得它在大多数实际应用中代价高昂且无法使用。在下一节中，我们将介绍维特比算法（Viterbi, 1967），它将为我们提供解决方案。

##### 维特比算法

我们的第二个算法将从一个空列表开始，并逐步添加子词。它将评估不完整序列的可能性，并剔除那些没有机会最大化可能性的序列。

以 *there* 为例。在两个字符之后，我们可以比较两种分词方式：['__t', 'h'] 和 ['__th']。在荷马作品上使用 BPE 训练后，__t、h 和 __th 的负对数似然值分别为 5.11、5.25 和 5.57。在此分词阶段，5.11 + 5.25 = 10.36 不可能优于 5.57。因此我们可以舍弃 ['__t', 'h']。我们将存储中间结果，即在索引 2 处的最佳分词 ['__th']，并在处理单词的后续部分时重用它。这就是维特比算法（Viterbi, 1967）的思想。用维特比的话来说，我们将索引 *i* 处的中间结果称为“幸存者”。

作为数据结构，给定一个包含 *n* 个字符的单词，我们将使用两个列表：一个用于存储索引 *i* 处的幸存子词 *swords*，另一个用于存储最小负对数似然值 *min_nlls*。我们用从索引 *i* 到末尾截断的输入单词 *word[:i]*（即越来越长的前缀）初始化第一个列表，用这些子词的负对数似然值初始化第二个列表。

按照我们的示例，我们用两个循环实现该算法。第一个循环使用索引 *i* 遍历单词的字符；第二个循环使用索引 *j* 从 1 遍历到 *i*，并计算子词 *word[j:i]* 的似然值。如果得到的分词更好，我们就更新索引 *i* − 1 处单词的 NLL。这里我们使用了一种动态规划技术：我们不是重新计算负对数似然值，而是从列表中查找它们。

最终，当我们到达单词末尾时，我们提取子词。为此，我们从末尾开始，那里有最后一个子词。我们移除导致此最后一个子词的不完整序列。我们重复此过程，直到到达列表的开头。

```python
def encode(self, word):
    n = len(word)
    swords = [word[:i] for i in range(1, n + 1)]
    min_nlls = [self.uni_probs.get(sword, 1000.0) for sword in swords]

    for i in range(2, n + 1):
        for j in range(1, i):
            sword = word[j:i]
            nll = self.uni_probs.get(sword, 1000.0) + min_nlls[j - 1]
            if min_nlls[i - 1] > nll:
                min_nlls[i - 1] = nll
                swords[i - 1] = sword
    # 回溯
    final_swords = [swords.pop()]
    while True:
        for i in range(len(final_swords[-1]) - 1):
            swords.pop()
        if swords:
            final_swords += [swords.pop()]
        else:
            break
    return final_swords[::-1], min_nlls[-1]
```

我们用新的方法替换了暴力编码方法：

```python
>>> unigram = Unigram(uni_probs_bpe)
>>> unigram.encode('therefore')
(['ther', 'e'], 10.34257257624196)
>>> unigram.tokenize('Sit careless in the shade')
(['__S', 'it', '__c', 'a', 're', 'le', 's', 's', '__in', '__the', '__sh', 'ad', 'e'], 61.6840259320422)
```

#### 13.4.4 期望最大化（EM）

在第 13.4.2 节中，我们概述了如何估计概率。现在我们已经使用 BPE 估计值（uni_probs_old）进行了第一次分词，我们可以重新计算新的估计值（uni_probs_new）。这对应于下面的函数。

```python
def em(text, uni_probs_old):
    cache = {}
    tokens = []
    unigram = Unigram(uni_probs_old)
    words = unigram.pretokenize(text)
    for word in words:
        if word not in cache:
            cache[word] = unigram.encode(word)[0]
        tokens += cache[word]
    uni_probs_new = calc_nll(tokens)
    return uni_probs_new
```

然后我们可以重新应用分词并重复此过程几次，这里是 5 次，或者直到估计值收敛，即在两次分词之间不再变化。

```python
uni_probs = dict(uni_probs_bpe)
for _ in range(5):
    uni_probs = em(words, uni_probs)
```

#### 13.4.5 创建词汇表

最后，到目前为止，我们还不知道用于 unigram 分词的最优子词词汇表。在前面的章节中，我们假设可以通过 BPE 获得它。但这仅仅是一种近似。对于给定的词汇表大小，我们需要生成并测试所有可能的子词组合才能找到它。在实践中，这是不可能的。

作为一种可行的实现，Kudo (2018) 提出从最终词汇表的超集开始，该超集通过另一种方法（这里是 BPE）获得。这个超集 $V$ 是种子词汇表，其大小应足够大，以确保它包含最优子集。然后，我们按照对语言模型质量最不重要的顺序从 $V$ 中移除单词，直到达到所需大小。我们始终保留长度为 1 的子词，以避免出现词汇表外的单词。

我们逐步实现消除过程：对于所有子词 $sw_i \in V$，我们在一个移除了该子词的词汇表 $V \setminus \{sw_i\}$ 的语料库上计算 NLL 值：

$$\text{NLL}(\text{corpus}, V \setminus \{sw_i\}).$$

我们用这个损失方程来衡量 $sw_i$ 对语言模型性能的贡献：

$$L_{\text{corpus}}(V \setminus \{sw_i\}, V) = \text{NLL}(\text{corpus}, V \setminus \{sw_i\}) - \text{NLL}(\text{corpus}, V),$$

即没有它我们会损失多少。

高损失意味着语言模型在包含 $sw_i$ 时更好，因为似然值降低了（记住我们使用的是负似然值）。低或负损失意味着 $sw_i$ 影响很小，甚至会降低语言模型的性能，我们可以将其舍弃。

为了构建最终词汇表，我们对 NLL 值进行排序，并移除产生最低值的一个或多个子词：

$$\arg \min_i \text{NLL}(\text{corpus}, V \setminus \{sw_i\}).$$

我们对新的词汇表应用期望最大化算法，以计算剩余子词的概率估计。我们重复这些步骤，直到达到所需的大小。

### 13.5 SentencePiece 分词器

SentencePiece (Kudo & Richardson, 2018) 是一个最终的子词分词器，使用 BPE 或 unigram 语言模型。与前面算法的主要区别在于没有预分词。这对于像中文和日文这样单词之间没有空格的语言尤其有用。SentencePiece 将空格视为其他字符。

作为预处理，SentencePiece 将所有空格替换为 '▁' (U+2581)。然后我们可以在原始语料库上训练它。分词文本的解码非常简单。Kudo 和 Richardson (2018) 只需用以下语句将 '▁' 字符替换为空格：

```python
detok = ''.join(tokens).replace('▁', ' ')
```

SentencePiece 已成为最受欢迎的子词分词器之一。它可以从 GitHub (https://github.com/google/sentencepiece) 获取，也可以通过以下命令作为 Python 模块安装：

```bash
pip install sentencepiece
```

### 13.6 Hugging Face Tokenizers

Hugging Face 公司使用最常见的算法重新实现了一套分词器。它们易于使用且速度非常快。它们附带预训练模型，我们也可以在特定语料库上训练它们。

Hugging Face 分词器在 Python 中共享一个通用 API。一个分词器由一系列类组成的管道构成：

1.  Normalizer（归一化器），用于归一化文本，例如转换为小写、移除重音符号或归一化 Unicode；
2.  PreTokenizer（预分词器），例如空格分词器；
3.  Model（模型），用于从语料库训练的算法，例如 BPE；
4.  Decoder（解码器），用于在拥有训练好的模型后对文本进行分词的程序；
5.  PostProcessor（后处理器），用于添加一些特殊标记，如开始或结束标记。

我们可以创建一个实现此序列的类，也可以重用一个在语料库上训练过的现有类。在下一节中，我们将描述一个预训练的 BPE，然后是如何从头开始构建分词器。

#### 13.6.1 预训练的 BPE

在这个实验中，我们将使用 GPT-2 分词器。我们用以下语句创建模型：

from tokenizers import Tokenizer
tokenizer = Tokenizer.from_pretrained('gpt2')

这会下载一个包含分词器参数以及合并规则的 `tokenizer.json` 文件。这会用处理组件（例如预分词器）初始化分词器。我们可以检查这些组件：

```
>>> tokenizer.pre_tokenizer
<tokenizers.pre_tokenizers.ByteLevel at 0x7fb3f018c2f0>
>>> tokenizer.model
<tokenizers.models.BPE at 0x7ff3903efd10>
```

在本节的剩余部分，我们将使用这句引文来展示分词器的结果：

```
ecloges_str = """Exiled from home am I; while, Tityrus, you
Sit careless in the shade"""
```

预分词的结果是：

```
>>> tokenizer.pre_tokenizer.pre_tokenize_str(ecloges_str)
[('Exiled', (0, 6)), ('Ġfrom', (6, 11)), ('Ġhome', (11, 16)),
('Ġam', (16, 19)), ...]
```

而完整的分词结果是：

```
>>> codes = tokenizer.encode(ecloges_str)
>>> codes.tokens
['Ex', 'iled', 'Ġfrom', 'Ġhome', 'Ġam', 'ĠI', ';', 'Ġwhile',
',', 'ĠT', 'ity', 'rus', ',', 'Ġyou', 'Ġ', 'Ċ', 'Sit',
'Ġcareless', 'Ġin', 'Ġthe', 'Ġshade']
```

#### 13.6.2 训练 BPE

我们也可以从头创建一个分词器，并在语料库上训练它。以下是 BPE 的一个最小配置：

```
from tokenizers import Tokenizer, decoders, models,
    pre_tokenizers, processors, trainers

tokenizer = Tokenizer(models.BPE())
tokenizer.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=False)
tokenizer.decoder = decoders.ByteLevel()
tokenizer.post_processor = processors.ByteLevel()
trainer = trainers.BpeTrainer(vocab_size=500)
```

我们向训练器指定词汇表大小，并在存储为文本字符串的荷马的《*伊利亚特*》和《*奥德赛*》上进行训练。在此之前，我们将字符串分割成段落：

```
trainer = trainers.BpeTrainer(vocab_size=500)
text_sentences = re.split(r'\n+', text)
tokenizer.train_from_iterator(text_sentences, trainer=trainer)
```

训练完成后，我们对我们的引文进行分词：

```
>>> codes = tokenizer.encode(ecloges_str)
>>> codes.tokens
['E', 'x', 'il', 'ed', 'Ġfrom', 'Ġhome', 'Ġam', 'ĠI', ';',
 'Ġwhile', ',', 'ĠT', 'ity', 'r', 'us', ',', 'Ġyou', 'Ġ',
 'S', 'it', 'Ġc', 'are', 'l', 'ess', 'Ġin', 'Ġthe', 'Ġsh',
 'ade']
```

并保存模型：

```
tokenizer.save('homer.json')
```

### 13.7 延伸阅读

虽然 BPE 可追溯至 1994 年，但子词分词器在自然语言处理中的应用是相当近期的。它们的采用是由于非常大的多语言语料库的出现以及无法编码无限数量的单词。这或许解释了为什么它们最初的应用是在机器翻译领域；参见 Wu 等人 (2016) 等。Transformer (Vaswani 等人, 2017) 普及了它们，因为它们是标准的输入格式。我们将在第 15 章《自注意力与 Transformer》中看到这种架构。

子词分词器有许多复杂的技术细节，如果对其具体实现有疑问，最好阅读它们的代码。Karpathy (2022) 在 GitHub 上提供了一个非常具有教学意义的 BPE 实现，Kudo (2017) 提供了 SentencePiece 的实现。Hugging Face 用 Rust 创建了许多子词分词器的快速实现²，以及良好的 API 文档³。

² https://github.com/huggingface/tokenizers/.
³ https://huggingface.co/docs/tokenizers/index.

## 第 14 章
词性与序列标注

在第 12.5 节中，我们看到同一个词可能有两个或更多的词性，从而导致不同的形态分析或句法解释。单词 *can* 就是这种歧义的一个例子，因为我们可以给它分配两个标签：名词或情态动词。在短语 *a can of soup* 中它是名词，而在 *I can swim* 中它是情态动词。

歧义消解，即只保留一个词性 (POS) 而丢弃其他词性，通常被称为词性标注或词性注释。在本章中，我们将看到如何使用机器学习技术自动完成这项工作。我们将从最简单的系统到更复杂的系统逐步进行。我们将从一个基本的基线技术开始，然后使用带有独热编码和嵌入的前馈网络；最后我们将使用一种称为循环神经网络的新设备。

### 14.1 解决词性歧义

作为儿童，我们（可能）通过考虑单词在句子中的上下文并应用规则来学习进行手动语法分析。在短语 *a can of soup* 中，*can* 前面是一个冠词，因此是名词短语的一部分。由于它前面没有其他单词，*can* 是名词。在第二个短语 *I can swim* 中，*can* 前面是 *I*，一个代词，而代词通常不会出现在名词前面，因此 *can* 是情态动词。

Voutilainen 和 Järvinen (1995) 描述了一个更复杂的例子，句子是

> That round table might collapse.

正确的词性标注是：

> *That/determiner round/adjective table/noun might/modal verb collapse/verb.*

表 14.1 句子 *That round table might collapse* 中词性标注的歧义

| 单词 | 可能的标签 | 使用示例 | UPOS 标签 |
|---|---|---|---|
| *That* | 从属连词 | *That he can swim is good* | SCONJ |
| | 限定词 | *That white table* | DET |
| | 副词 | *It is not that easy* | ADV |
| | 代词 | *That is the table* | PRON |
| | 关系代词 | *The table that collapsed* | PRON |
| *round* | 动词 | *Round up the usual suspects* | VERB |
| | 介词 | *Turn round the corner* | ADP |
| | 名词 | *A big round* | NOUN |
| | 形容词 | *A round box* | ADJ |
| | 副词 | *He went round* | ADV |
| *table* | 名词 | *That white table* | NOUN |
| | 动词 | *I table that* | VERB |
| *might* | 名词 | *The might of the wind* | NOUN |
| | 情态动词 | *She might come* | AUX |
| *collapse* | 名词 | *The collapse of the empire* | NOUN |
| | 动词 | *The empire can collapse* | VERB |

如表 14.1 所示，简单的字典查找或形态分析会产生许多可能的读法。

作为创建自动词性标注器的第一个想法，我们可以考虑单词的偏好。从字典中取出的大多数单词只有一个词性，或者对其中一个有很强的偏好，尽管高频词往往更具歧义。根据基于不同语料库的文本统计，在英语和法语中，Merialdo (1994) 和 Vergne (1999) 报告说，50% 到 60% 的单词有唯一可能的标签，15% 到 25% 的单词只有两个标签。在这两种语言中，用最常用的词性标注一个单词的成功率超过 75%。Charniak (1993) 甚至报告英语的得分超过 90%。这个数字被称为**基线**。

基线一词在自然语言处理中被广泛使用，指的是一个通常易于实现的起点以及使用相应的最小算法获得的分数。然后，我们将使用从基线获得的结果来评估更复杂算法带来的改进。

为了创建更准确的词性标注器，我们可以编写模仿人类推理的逻辑规则，如本章引言所述，或者使用机器学习技术，我们在标注语料库上训练模型。在本章的剩余部分，我们将专注于机器学习。

### 14.2 基线

在我们开始编写复杂的标注算法之前，让我们实现基线技术，因为它需要极其有限的努力。正如我们所见，这个基线是用每个词最常用的词性来标注它。我们可以从词性标注语料库（如通用依赖 (UD) 仓库中的语料库，参见第 12.3 节）中推导出频率。在英语 UD 语料库中，最大的是英语网络树库 (EWT)，包含约 250,000 个单词，分为训练集、验证集和测试集。

我们从 GitHub 收集训练集、验证集和测试集，并将它们作为字符串存储在 `train_sentences`、`val_sentences` 和 `test_sentences` 中。使用第 12.4 节中的 CoNLL 字典化器，我们从这些字符串创建字典列表，以列名作为键：

```
conll_dict = CoNLLDictorizer(col_names)
train_dict = conll_dict.transform(train_sentences)
val_dict = conll_dict.transform(val_sentences)
test_dict = conll_dict.transform(test_sentences)
```

我们使用以下函数计算这种格式化语料库的词性：

```
def count_word(corpus, word_key='FORM'):
    word_cnt = Counter()
    for sentence in corpus:
        for row in sentence:
            word_cnt[row[word_key]] += 1
    return word_cnt
```

然后我们使用这个应用于训练集的函数来计算一个单词的词性分布：

```
def distribution(corpus, word_key='FORM', pos_key='UPOS'):
    word_cnt = count_word(corpus, word_key)
    pos_dist = {key: Counter() for key in word_cnt.keys()}
    for sentence in corpus:
        for row in sentence:
            distribution = pos_dist[row[word_key]]
            distribution[row[pos_key]] += 1
    return pos_dist
```

作为预处理，我们可以将字母小写化或保持原样。表 14.2 显示了句子 *That round table might collapse* 中单词的词性分布，计数是在不改变大小写的情况下提取的。

词性标注器模型只是一个将单词与其最常用词性相关联的字典。我们使用这个函数来获取关联：

```
word_pos = {}
for word in pos_dist:
    word_pos[word] = max(pos_dist[word],
                        key=pos_dist[word].get)
```

词性标注因此非常简单：它只是一个字典查找。表 14.2 显示，在我们高度歧义的句子上，基线准确率仅为 2/5，即 40%。

### 14.3 评估

将我们的标注器应用于测试集，我们在英语EWT语料库上达到了86.4%的准确率，使用相同的方法，我们在法语GSD语料库（Guillaume et al. 2019）上获得了91.2%的准确率。

在EWT和GSD语料库中，缩写形式如 *can't*、*don't* 或 *won't* 在标注句子中会出现两次，如表14.3所示：一次是原始形式 *can't*，另一次是作为两个形态解析词元 *can* 和 *not*。同样，在法语中，单词 *du* 和 *des* 分别被扩展为 *de le* 和 *de les*。我们没有应用任何特定的预处理来移除它们，因为这对最终准确率的影响微乎其微。

除了准确率，我们还可以推导出一个混淆矩阵，它显示了每个标签对应的单词被正确或错误标注的次数。表14.4显示了基线方法在EWT测试集上的结果。它使我们能够理解和追踪错误。对角线显示了正确分配的标签分布，例如，限定词（DET）为96.8%。表格的其余部分显示了错误分配的标签，即1.7%的限定词被标注为代词（PRON），0.9%被标注为从属连词（SCONJ）。此表仅为摘录，因此行总和不等于100。

### 14.4 使用线性分类器进行词性标注

线性分类器，如逻辑回归或前馈神经网络，是一组高效的数值技术，可用于执行词性标注。作为输入，标注器从左到右依次读取句子的单词，并使用预先训练好的模型预测当前单词的词性。

为了训练和应用模型，标注器从周围的单词中提取一组特征，通常是一个以当前单词为中心、跨越五个单词的滑动窗口。核心特征是此窗口内单词的词汇值。它们由分词器生成，可能随后进行形态解析。

为了将数据集表示为矩阵，对于一个包含五个单词的上下文窗口，我们将特征向量 $\mathbf{x}_i = (w_{i-2}, w_{i-1}, w_i, w_{i+1}, w_{i+2})$ 与索引 $i$ 处的词性标签 $y_i = t_i$ 关联起来。使用表12.10中的句子，图14.1展示了以单词 *visit* 为中心的示例：

- 要预测的词性是 $t_4 = \text{VERB}$；
- 周围的单词是 $w_2 = \text{you}$、$w_3 = \text{can}$、$w_4 = \text{visit}$、$w_5 = \text{temples}$ 和 $w_6 = \text{or}$。

图14.2展示了该句子的更多特征向量。我们首先使用此表来训练模型；然后依次应用它来分配标签。如果我们使用逻辑回归，标注器会输出一个概率 $P(t_i | w_{i-2}, w_{i-1}, w_i, w_{i+1}, w_{i+2})$，我们可以将其与序列中的每个标签相关联。

在句子的开头和结尾，窗口会超出句子边界。处理此问题的一种实用方法是填充句子——单词和词性——使用虚拟符号，如BOS（句子开头）和EOS（句子结尾）或 <s> 和 </s>。如果窗口大小为五个单词，我们将在开头填充两个BOS符号，在结尾填充两个EOS符号。

我们从POS标注的语料库中提取特征，并使用机器学习库（如用于逻辑回归的scikit-learn（Pedregosa et al. 2011）或用于神经网络的PyTorch）训练模型。实际系统会使用比核心特征集更多的特征，例如单词字符、前缀和后缀、单词二元组、词性二元组等。尽管如此，原理保持不变，唯一的区别是特征集更大。

### 14.5 使用逻辑回归编程实现词性标注器

在本节中，我们将实现一个简单的标注器，它使用以当前单词为中心的五个单词的上下文来预测词性。我们将首先编写一个特征提取器，将这些特征转换为数值向量，并将它们存储在矩阵中。然后，我们将训练并应用一个逻辑回归模型。图14.3展示了这种序列标注器的整体结构，其中给定输入 $\mathbf{x}_i$，系统预测输出 $\mathbf{y}_i$。请注意，只要序列长度相等，我们就可以将此架构应用于任何类型的序列。

![](img/39cfff310d50245d61f3d39d37c665c1_406_0.png)

图14.3 序列标注，此处使用逻辑回归并应用于词性标注。输入和输出序列长度相等

---

384 14 词性与序列标注

表14.2 EWT中的词性分布。我们保留了字母的原始大小写

| 单词 | 词性计数 | 最常见词性 | 正确词性 |
|---|---|---|---|
| That | PRON: 58, DET: 15, SCONJ: 6 | PRON | DET |
| round | NOUN: 4, ADV: 3, ADJ: 2, ADP: 2 | NOUN | ADJ |
| table | NOUN: 14 | NOUN | NOUN |
| might | AUX: 77 | AUX | AUX |
| collapse | NOUN: 2, VERB: 1 | NOUN | VERB |

我们不能直接将标注器应用于测试集，因为它包含训练集中未见过的单词。最后需要决定如何处理这些单词。第一种策略是使用最频繁的标签。为此，我们只需对 word_pos 的值应用一个计数器：

```
>>> Counter(word_pos.values())
Counter({'NOUN': 7322,
        'PROPN': 3805,
        'VERB': 3412,
        ...
```

然后我们会将未见过的单词标注为名词。另一个想法是检查哪个标签在不同的语料库上能获得最佳结果。我们为此有验证集，我们将在对测试集进行最终评估之前使用它来调整模型。为了实现此方法，我们计算未见过的单词（即不在 word_pos 字典中的单词）的分布：

```
def unseen_words_pos_dist(corpus,
                         word_pos,
                         word_key='FORM',
                         pos_key='UPOS'):
    unseen_words = Counter()
    for sentence in corpus:
        for word in sentence:
            if not word[word_key] in word_pos:
                unseen_words[word[pos_key]] += 1
    return unseen_words
```

并将此函数应用于验证集：

```
>>> unseen_words_pos_dist(val_dict, word_pos)
Counter({'PROPN': 739,
        'NOUN': 622,
        'VERB': 206,
        ....
```

这些结果表明，如果我们选择将未知单词标注为名词，我们会正确622次，但如果我们选择将其标注为专有名词，则会正确739次。因此，后一种方法更好，我们将把未见过的单词标注为专有名词。

表14.3 EWT中英语句子 *I can't remember.* 的标注。请注意，在此语料库中 *not* 被标注为小品词，而不是更传统的副词

| ID | FORM | LEMMA | UPOS | FEATS |
|---|---|---|---|---|
| 1 | I | I | PRON | Case=Nom|Number=Sing|Person=1|PronType=Prs |
| 2–3 | can't | _ | _ | _ |
| 2 | ca | can | AUX | VerbForm=Fin |
| 3 | n't | not | PART | _ |
| 4 | remember | remember | VERB | VerbForm=Inf |
| 5 | . | . | PUNCT | _ |

表14.4 基线方法在EWT测试集上的结果混淆矩阵。第一列对应正确的标签，对于每个标签，行给出了分配的标签。我们从表格中省略了一些词性。完美的标注将产生一个单位矩阵

| 标注器 → | ADJ | ADP | ADV | AUX | CCONJ | DET | NOUN | PRON | PROPN | SCONJ | VERB |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ↓正确 | | | | | | | | | | | |
| ADJ | 82.8 | 0.6 | 1.5 | 0. | 0. | 0.1 | 1.9 | 0. | 11.5 | 0. | 1.6 |
| ADP | 0. | 88.2 | 0.4 | 0. | 0. | 0. | 0. | 0. | 0.3 | 0.6 | 0. |
| ADV | 5.3 | 7.1 | 78.5 | 0.1 | 0.2 | 1.3 | 0.8 | 2.5 | 2.1 | 1.4 | 0.1 |
| AUX | 0. | 0. | 0. | 88.9 | 0. | 0. | 0.1 | 0.1 | 0.3 | 0. | 6.5 |
| CCONJ | 0. | 0.1 | 0. | 0. | 99.7 | 0. | 0. | 0. | 0.1 | 0. | 0. |
| DET | 0.2 | 0. | 0.1 | 0. | 0.2 | 96.8 | 0.1 | 1.7 | 0.1 | 0.9 | 0. |
| NOUN | 0.8 | 0.1 | 0.2 | 0.1 | 0. | 0. | 76.2 | 0. | 19. | 0.1 | 3.1 |
| PRON | 0. | 0. | 0. | 0. | 0. | 2.1 | 0. | 93.2 | 0.1 | 4.4 | 0. |
| PROPN | 1.1 | 0.3 | 0. | 0.1 | 0. | 0. | 4.1 | 0. | 93.6 | 0. | 0.4 |
| SCONJ | 0. | 33.3 | 1.6 | 0. | 0. | 0. | 0. | 0.3 | 1.6 | 60.4 | 0. |
| VERB | 0.6 | 0.9 | 0.2 | 3.6 | 0. | 0. | 5.7 | 0. | 7.2 | 0. | 81.5 |

14.4 使用线性分类器进行词性标注

387

图14.1 从EWT中提取特征以预测词性。特征从围绕单词 *visit* 的五个单词的窗口中提取

| ID | FORM | UPOS |
|---|---|---|
| | BOS | Padding |
| | BOS | |
| 1 | Or | CCONJ |
| 2 | you | PRON |
| 3 | can | AUX |
| 4 | visit | VERB |
| 4 | temples | |
| 6 | or | |
| 7 | shrines | |
| 8 | in | |
| 9 | Okinawa | |
| 10 | . | |
| | EOS | Padding |
| | EOS | |

| ID | 特征向量：X | UPOS：y |
|---|---|---|
| | $w_{i-2}$ | $w_{i-1}$ | $w_i$ | $w_{i+1}$ | $w_{i+2}$ | |
| 1 | BOS | BOS | Or | you | can | CCONJ |
| 2 | BOS | Or | you | can | visit | PRON |
| 3 | Or | you | can | visit | temples | AUX |
| 4 | you | can | visit | temples | or | VERB |
| 5 | can | visit | temples | or | shrines | NOUN |
| 6 | visit | temples | or | shrines | in | CCONJ |
| 7 | temples | or | shrines | in | Okinawa | NOUN |
| 8 | or | shrines | in | Okinawa | . | ADP |
| 9 | shrines | in | Okinawa | . | EOS | PROPN |
| 10 | in | Okinawa | . | EOS | EOS | PUNCT |

图14.2 对应于 $X$ 输入矩阵的特征向量和表示 $y$ 输出的待预测词性

#### 14.5.1 构建特征向量

我们加载训练集、验证集和测试集，并按照第12.4节和第14.2节的方式将它们转换为字典列表。我们将存储为字典列表的数据集分别命名为 `train_dict`、`val_dict` 和 `test_dict`。

然后，给定一个句子，我们提取当前单词前后的单词。我们将这些单词存储在一个与scikit-learn转换器兼容的字典中，以便使用内置的 `DictVectorizer()` 类对其进行向量化；参见第6.4.1节。为了完成这个提取过程，我们将分两步进行：

1.  我们从字典中提取单词和词性；
2.  我们将单词上下文创建为表格。

我们使用以下函数提取句子的单词和词性：

```python
def extract_cols(sent_dict, x='FORM', y='UPOS'):
    (input, target) = ([], [])
    for word in sent_dict:
        input += [word[x]]
        target += [word.get(y, None)]
    return input, target
```

我们将其应用于完整的训练集、验证集和测试集：

```python
train_cols = [extract_cols(sent_dict)
              for sent_dict in train_dict]
val_cols = [extract_cols(sent_dict)
            for sent_dict in val_dict]
test_cols = [extract_cols(sent_dict)
             for sent_dict in test_dict]
```

然后我们使用以下代码将单词与词性分开：

```python
train_sent_words, train_sent_pos = zip(*train_cols)
val_sent_words, val_sent_pos = zip(*val_cols)
test_sent_words, test_sent_pos = zip(*test_cols)
```

此时，对于表12.10中的句子，我们得到单词：

```python
>>> train_sent_words[8131]
['Or', 'you', 'can', 'visit', 'temples', 'or', 'shrines',
 'in', 'Okinawa', '.']
```

以及词性：

```python
>>> train_sent_pos[8131]
['CCONJ', 'PRON', 'AUX', 'VERB', 'NOUN', 'CCONJ', 'NOUN',
 'ADP', 'PROPN', 'PUNCT']
```

现在，我们可以创建以待预测词性位置为中心的单词组成的特征向量。特征列表的长度由 `w_size` 的左右上下文决定。该函数使用句首（BOS）和句尾（EOS）符号填充句子，并提取如表14.1所示的 `2 × w_size + 1` 个单词的窗口：

```python
def create_X_cat(sentence: list[str],
                 w_size: int = 2) -> list[dict[int: str]]:
    start_pads = ['__BOS__'] * w_size
    end_pads = ['__EOS__'] * w_size
    sentence = start_pads + sentence + end_pads
    # We extract the features
    X = []
    for i in range(len(sentence) - 2 * w_size):
        x = []
        for j in range(2 * w_size + 1):
            x += [sentence[i + j]]
        X += [x]
    X = [dict(enumerate(x)) for x in X]
    return X
```

将其应用于我们的句子，我们得到一个字典列表，每个字典都是一系列特征值：

```python
>>> create_X_cat(train_sent_words[8131])
[{0: '__BOS__', 1: '__BOS__', 2: 'Or', 3: 'you', 4: 'can'},
 {0: '__BOS__', 1: 'Or', 2: 'you', 3: 'can', 4: 'visit'},
 {0: 'Or', 1: 'you', 2: 'can', 3: 'visit', 4: 'temples'},
 {0: 'you', 1: 'can', 2: 'visit', 3: 'temples', 4: 'or'},
 {0: 'can', 1: 'visit', 2: 'temples', 3: 'or', 4: 'shrines'},
 {0: 'visit', 1: 'temples', 2: 'or', 3: 'shrines', 4: 'in'},
 {0: 'temples', 1: 'or', 2: 'shrines', 3: 'in', 4: 'Okinawa'},
 {0: 'or', 1: 'shrines', 2: 'in', 3: 'Okinawa', 4: '.'},
 {0: 'shrines', 1: 'in', 2: 'Okinawa', 3: '.', 4: '__EOS__'},
 {0: 'in', 1: 'Okinawa', 2: '.', 3: '__EOS__', 4: '__EOS__'}]
```

这与图14.2中的内容相匹配。

我们使用以下代码为整个训练集创建 $X_{cat}$ 矩阵和 y 向量：

```python
X_train_cat = [row for sent in train_sent_words
               for row in create_X_cat(sent)]
y_train_cat = [pos for sent in train_sent_pos
               for pos in sent]
```

#### 14.5.2 特征编码

我们使用scikit-learn内置的 `DictVectorizer` 类对存储在 `X_train_cat` 中的上下文进行向量化。正如我们在第6.4.1节所看到的，`DictVectorizer` 使用 `fit_transform()` 函数将符号拟合为数字，并将列表转换为矩阵：

```python
from sklearn.feature_extraction import DictVectorizer

dict_vectorizer = DictVectorizer()
X_train = dict_vectorizer.fit_transform(X_train_cat)
```

scikit-learn分类器可以处理由符号组成的 y 向量，我们不需要将词性类别转换为数字。

#### 14.5.3 应用分类器

现在我们有了 `X_train` 中的特征和 `y_train_cat` 中的词性，我们可以训练一个分类器了。我们使用scikit-learn中 `linear_model` 模块的逻辑回归及其 `fit()` 函数：

```python
from sklearn import linear_model
classifier = linear_model.LogisticRegression()
model = classifier.fit(X_train, y_train_cat)
```

我们编写一个 `predict()` 函数来执行从句子进行词性预测。它使用 `DictVectorizer` 的 `transform()` 函数对特征进行编码，这次它不需要拟合符号，然后使用 `predict()` 应用分类器。我们将预测的词性标签存储在数据集字典的 `PPOS` 键中：

```python
def predict_sentence(sentence,
                    model,
                    dict_vectorizer,
                    ppos_key='PPOS'):
    sent_words, _ = extract_cols(sentence)
    X_cat = create_X_cat(sent_words)
    X = dict_vectorizer.transform(X_cat)
    y_pred_vec = model.predict(X)
    # We add the predictions in the PPOS column
    for row, y_pred in zip(sentence, y_pred_vec):
        row[ppos_key] = y_pred
    return sentence
```

然后我们将其应用于测试集的所有句子。

使用这个简单的程序（其中大部分代码用于格式化X矩阵），我们在英语Web树库（EWT）（Silveira等人，2014）上达到了90.24%的准确率，比基线提高了3.8%，在法语GSD语料库上达到了94.05%。

### 14.6 使用前馈网络进行词性标注

在本节中，我们将从逻辑回归转向前馈神经网络，并且作为编程API，我们将使用PyTorch而不是scikit-learn。

#### 14.6.1 编程实现用于词性标注的单层网络

我们像上一节一样加载数据集，构建X矩阵的预处理过程几乎相同。唯一的区别是确保PyTorch张量具有与NumPy数组相同的数值类型。为此，我们将矩阵向量化为非稀疏格式，并使用32位浮点数的数据类型：

```python
dict_vectorizer = DictVectorizer(sparse=False, dtype=np.float32)
```

向量化后，我们使用以下代码将生成的数组转换为张量：

```python
X_train = torch.from_numpy(X_train)
X_val = torch.from_numpy(X_val)
X_test = torch.from_numpy(X_test)
```

在PyTorch中，y向量是索引向量，而在scikit-learn中它可以是字符串列表。我们首先创建转换字典：

```python
idx2pos = dict(enumerate(sorted(set(y_train_cat))))
pos2idx = {v: k for k, v in idx2pos.items()}
```

然后使用以下代码转换词性字符串：

```python
y_train = torch.LongTensor(
    list(map(lambda x: pos2idx.get(x), y_train_cat)))
y_val = torch.LongTensor(
    list(map(lambda x: pos2idx.get(x), y_val_cat)))
y_test = torch.LongTensor(
    list(map(lambda x: pos2idx.get(x), y_test_cat)))
```

我们为三个数据集创建 `TensorDataset` 和 `DataLoader` 对象。我们将训练过程的 `batch_size` 设置为512，这意味着每次更新将使用512个样本：

```python
train_dataset = TensorDataset(X_train, y_train)
train_dataloader = DataLoader(
    train_dataset, batch_size=512, shuffle=True)

val_dataset = TensorDataset(X_val, y_val)
val_dataloader = DataLoader(
    val_dataset, batch_size=2048, shuffle=False)

test_dataset = TensorDataset(X_test, y_test)
test_dataloader = DataLoader(
    test_dataset, batch_size=2048, shuffle=False)
```

我们像第8.5.3节一样使用 `Sequential` 模块。逻辑回归模型只有一个线性层。输入维度是x中行的长度，输出维度由词性的总数决定：

```python
model = nn.Sequential(
    nn.Linear(X_train.size(dim=1), len(pos2idx))
)
```

作为优化器，我们使用学习率 `LR` 为0.005的nadam：

```python
loss_fn = nn.CrossEntropyLoss()  # cross entropy loss
optimizer = torch.optim.NAdam(model.parameters(), lr=LR)
```

#### 14.6.2 训练模型

我们现在可以编写一个训练循环，在训练集上拟合参数，并在验证集上评估结果。这将使我们能够监控梯度下降过程，并观察模型何时开始过拟合。为了简化代码，我们首先定义一个评估函数，用于计算模型的损失和准确率。其输入参数是模型、损失函数和一个DataLoader对象：

```python
def evaluate(model,
            loss_fn,
            dataloader) -> tuple[float, float]:
    model.eval()
    with torch.no_grad():
        loss = 0
        acc = 0
        batch_cnt = 0
        for X_batch, y_batch in dataloader:
            batch_cnt += 1
            y_batch_pred = model(X_batch)
            loss += loss_fn(y_batch_pred, y_batch).item()
            acc += (sum(torch.argmax(y_batch_pred, dim=-1)
                    == y_batch)/y_batch.size(dim=0)).item()
        return loss/batch_cnt, acc/batch_cnt
```

训练循环与我们之前编写的类似。训练部分之后是在验证集上的评估：

```python
for epoch in range(EPOCHS):
    train_loss = 0
    train_acc = 0
    batch_cnt = 0
    model.train()
    for X_batch, y_batch in tqdm(train_dataloader):
        batch_cnt += 1
        y_batch_pred = model(X_batch)
        loss = loss_fn(y_batch_pred, y_batch)
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        train_acc += (sum(
            torch.argmax(y_batch_pred, dim=-1)
            == y_batch)/y_batch.size(dim=0)).item()
        train_loss += loss.item()
    model.eval()
    with torch.no_grad():
        history['accuracy'] += [train_acc/batch_cnt]
        history['loss'] += [train_loss/batch_cnt]
        val_loss, val_acc = evaluate(model, loss_fn, val_dataloader)
        history['val_loss'] += [val_loss]
        history['val_accuracy'] += [val_acc]
```

我们绘制训练和验证的损失与准确率曲线，以监控它们是否遵循相同的趋势。当验证准确率开始下降时，这意味着模型开始过拟合，我们应该停止训练。图14.4展示了这些曲线，我们观察到过拟合从第17个epoch开始。

![图14.4 使用独热输入的前馈网络。训练损失和准确率随epoch的变化](img/39cfff310d50245d61f3d39d37c665c1_412_0.png)

我们将训练了16个epoch的模型应用于英语网络树库的测试集，并使用以下代码计算准确率：

```python
evaluate(model, loss_fn, test_dataloader)
```

我们得到了91.62%的分数。

最后，我们使用以下代码保存模型：

```python
torch.save(model.state_dict(), file_name)
```

#### 14.6.3 带有隐藏层的网络

使用PyTorch构建具有更多层的网络非常容易。我们只需将它们添加到模型中，其中各层的激活函数将是ReLU，除了最后一层。

根据经验法则，隐藏层中的节点数量应从输入节点数量逐渐减少到类别数量。这里我们创建一个隐藏层，其节点数量是词性数量的两倍：

```python
model = nn.Sequential(
    nn.Linear(X_train.size(dim=1), 2 * len(pos2idx)),
    nn.ReLU(),
    nn.Linear(2 * len(pos2idx), len(pos2idx)),
)
```

使用与我们之前实验相同的训练集和超参数，模型在第二个epoch就开始过拟合。这种带有一个隐藏层的架构在英语网络树库的测试集上经过两个epoch后，准确率为91.43%，并未提高。因此，这里得出的结论是，更简单的逻辑回归模型更有效。

### 14.7 词嵌入

在上一节中，我们将单词编码为独热向量。除了产生非常大的矩阵外，这种表示方式没有考虑单词之间可能的邻近性。我们现在将使用词嵌入：这是我们在第11.2节介绍的一种稠密表示，其中语义相似的单词在向量空间中彼此接近。因此，只要嵌入词表足够大，分类器就能够将训练集中未出现的单词与嵌入表中存在的单词联系起来，并将其整合到模型中。

在我们的程序中，我们将使用GloVe（Pennington等人，2014），这是一组流行的嵌入，我们在第11.8节见过。我们可以从互联网下载预训练的GloVe嵌入。¹ 数据存储在文件中，其中单词由25、50、100、200或300维的向量表示。在一个文件中，每一行由一个单词及其嵌入向量组成。

让我们定义一个函数来读取嵌入文件并返回一个字典，其中键是单词，值是嵌入向量。在这个例子中，我们使用GloVe.6B.100d.txt，这是一个包含400,000个不区分大小写单词的文件，每个单词由100维向量表示。读取文件的代码如下：

```python
def read_embeddings(file):
    embeddings = {}
    with open(file) as glove:
        for line in glove:
            values = line.strip().split()
            word = values[0]
            vector = torch.FloatTensor(
                list(map(float, values[1:])))
            embeddings[word] = vector
    return embeddings

>>> embeddings_dict = read_embeddings(embedding_file)
```

例如，表示单词*table*的100维嵌入向量的前几个值是：

(-0.615, 0.897, 0.568, 0.391, -0.224, 0.490, 0.109, 0.274, -0.238, -0.522, ...

要在PyTorch分类器中使用嵌入层，我们需要构建一个唯一单词的索引，该索引需要覆盖嵌入单词以及训练语料库中出现的单词：嵌入单词就是`embeddings_dict`的键，而语料库的单词对应于我们在第14.5.1节构建的上下文中的单词。我们首先从所有上下文中提取所有值，将它们转换为小写（因为GloVe不区分大小写），并构建一个集合：

```python
corpus_words = [value.lower() for x in X_train_cat
                for value in x.values()]
corpus_words = sorted(set(corpus_words))
```

为了创建索引，我们将训练语料库中的单词与GloVe文件中的单词合并，并创建所有单词的集合。

```python
embeddings_words = embeddings_dict.keys()
vocabulary = set(corpus_words + list(embeddings_words))
```

然后我们创建一个单词索引，其中索引0保留给未知单词：

```python
idx2word = dict(enumerate(sorted(vocabulary), start=1))
word2idx = {v: k for k, v in idx2word.items()}
```

最后，我们在上下文字典中将小写单词替换为它们的索引：

```python
for x_train_cat in X_train_cat:
    for word in x_train_cat:
        x_train_cat[word] = word2idx[
            x_train_cat[word].lower()]

for x_val_cat in X_val_cat:
    for word in x_val_cat:
        x_val_cat[word] = word2idx.get(
            x_val_cat[word].lower(), 0)

for x_test_cat in X_test_cat:
    for word in x_test_cat:
        x_test_cat[word] = word2idx.get(
            x_test_cat[word].lower(), 0)
```

我们应用DictVectorizer()将包含训练集、验证集和测试集的字典转换为矩阵：

```python
dict_vectorizer = DictVectorizer(dtype=np.int64, sparse=False)
X_train = dict_vectorizer.fit_transform(X_train_cat)
X_val = dict_vectorizer.transform(X_val_cat)
X_test = dict_vectorizer.transform(X_test_cat)
```

请注意，生成的矩阵包含索引，而不是独热向量。我们处理词性的方式与第14.6.1节相同。

我们使用随机初始化创建嵌入表：

```python
embedding_table = torch.randn(
    (len(vocabulary) + 1, EMBEDDING_DIM))/10
```

并在可用时用GloVe嵌入填充索引值：

```python
for word in vocabulary:
    if word in embeddings_dict:
        embedding_table[word2idx[word]] = embeddings_dict[word]
```

现在一切就绪，可以创建神经网络了。我们使用一个顺序模型：它由一个可训练的嵌入层组成，该层从存储上下文的x矩阵中的单词索引获取嵌入；我们使用from_pretrained()加载100维的GloVe嵌入，如第11.8节所述；一个Flatten()类用于展平嵌入向量；以及一个线性层：

```python
model = nn.Sequential(
    nn.Embedding.from_pretrained(
        embedding_table, freeze=False),
    nn.Flatten(),
    nn.Linear(5 * embedding_table.size(dim=1),
              len(pos2idx))
)
```

其余的代码和超参数与上一节相同。我们也使用NAdam优化器，学习率为0.005。图14.5显示了损失和准确率曲线。我们看到模型在第3个epoch开始过拟合。在英语网络树库的训练集上训练两个epoch后，我们在测试集上获得了93.34%的准确率。这比使用独热编码提高了近2%。

![图14.5 使用嵌入输入的前馈网络。训练损失和准确率随epoch的变化](img/39cfff310d50245d61f3d39d37c665c1_415_0.png)

### 14.8 循环神经网络

在图14.1和14.2中，我们从围绕它的单词$(w_{i-2}, w_{i-1}, w_i, w_{i+1}, w_{i+2})$预测词性$t_i$。一旦确定，这个词性肯定会对下一个词性施加约束，例如，限定词后面很可能不会跟动词。对我们之前程序的一个可能改进是将前一个或两个预测$t_{i-1}$和$t_{i-2}$包含在特征向量中，这样我们就能获得更多的上下文信息：

$P(t_i|w_{i-2}, w_{i-1}, w_i, w_{i+1}, w_{i+2}, t_{i-2}, t_{i-1})$。

¹ https://nlp.stanford.edu/projects/glove/.

图 14.6 一个简单的循环神经网络；虚线表示可训练的连接。改编自 Elman (1990)

![](img/39cfff310d50245d61f3d39d37c665c1_416_0.png)

![](img/39cfff310d50245d61f3d39d37c665c1_416_1.png)

图 14.7 图 14.6 中的网络在时间上展开。在此图中，隐藏状态与输出之间的连接不可训练

虽然我们可以用前馈架构实现这些特性，但循环神经网络（RNN）正是为此类任务设计的一类网络：将前一步的预测（输出）作为当前步的输入进行重用。

Elman (1990) 提出了一种包含输入、隐藏和输出单元的三层简单循环结构。这种结构与具有一个隐藏层的前馈网络非常相似。唯一的区别是，隐藏单元的输出被重新引入作为序列下一步的输入，参见图 14.6。我们可以通过输入序列展开单元来理解网络如何处理每个输入。图 14.7 展示了一个简单 RNN 模型的展开单元。

我们使用两个矩阵来建模两个可训练的连接：一个位于输入层和隐藏层之间，记为 $W$；另一个位于序列中两个连续的隐藏单元之间，记为 $U$。我们使用这些矩阵和一个包含可能截距 $\mathbf{b}$ 的递归公式来计算序列中索引 $i$ 处的隐藏层值：

$W\mathbf{x}_i + U\mathbf{h}_{i-1} + \mathbf{b}$。

$W$ 的行数对应于隐藏单元的数量。我们将结果通过一个激活函数（通常是双曲正切函数）来获得索引 $i$ 处的隐藏层输出：

$$\mathbf{h}_i = \tanh(W\mathbf{x}_i + U\mathbf{h}_{i-1} + \mathbf{b}).$$

隐藏向量 $\mathbf{h}_i$ 被传递到一个线性层，然后通过一个 softmax 函数来预测输出向量 $\mathbf{y}_i$。

#### 14.8.1 为词性标注编程 RNN

使用循环神经网络和 PyTorch 设计一个简单的词性标注器很容易。我们加载数据集，并像第 14.5.1 节那样进行字典化处理。然后，我们从所有句子中提取对齐的 $\mathbf{x}$ 和 $\mathbf{y}$ 序列，以创建 $X$ 和 $Y$ 矩阵。我们将矩阵构建分为四个步骤：

1.  对于语料库中的每个句子，收集单词和词性的并行序列。这对应于表 12.10 中的 FORM 和 UPOS 列；
2.  构建单词和词性索引，并用它们的索引替换列表中的每个单词和词性；
3.  用填充符号填充列表，使所有列表具有相同的长度，并从两个列表的列表创建两个矩阵；
4.  最后，将数字转换为嵌入向量。与第 14.7 节一样，我们将使用 GloVe 嵌入。

我们使用 `extract_cols()` 函数（如第 14.5.1 节）收集单词和词性的列表。它默认提取 FORM 和 UPOS 列，并为每个句子返回两个列表。使用与第 14.5.1 节相同的推导式，我们构建单词和词性的列表：

```
train_sent_words, train_sent_pos
val_sent_words, val_sent_pos
test_sent_words, test_sent_pos
```

对于训练集，我们运行以下语句

```
train_sent_words = [list(map(str.lower, sentence))
                    for sentence in train_sent_words]
```

其中我们将单词设置为小写以与 GloVe 兼容。我们对验证集和测试集执行相同的操作。

## 索引

为了创建单词和词性索引，我们首先从训练集中收集唯一的单词列表以及词性列表。

```
corpus_words = sorted(set([word
    for sentence in train_sent_words
        for word in sentence]))

pos_list = sorted(set([pos
    for sentence in train_sent_pos
        for pos in sentence]))
```

我们还像第 14.7 节一样从嵌入字典中收集单词，并合并词汇表：

```
embeddings_words = embeddings_dict.keys()
vocabulary = set(corpus_words + list(embeddings_words))
```

然后我们创建将用作 PyTorch 嵌入表输入的单词索引。单词或字符序列本质上长度不同。由于 PyTorch 主要处理矩形维度的张量，我们需要填充输入，使所有序列具有相等的长度。为了与其他索引区分，Embedding 类有一个参数将填充符号分配给给定索引：padding_idx。在嵌入表中，相应的行将用零填充，且参数不可训练。

```
>>> embedding_pad = nn.Embedding(vocab_size, embedding_dim,
                                padding_idx=0)
```

在单词索引中，我们从 2 开始，为填充符号 0 和未知单词 1 预留位置。词性索引将从 1 开始，以区分词性索引与填充符号：

```
idx2word = dict(enumerate(vocabulary, start=2))
idx2pos = dict(enumerate(pos_list, start=1))
word2idx = {v: k for k, v in idx2word.items()}
pos2idx = {v: k for k, v in idx2pos.items()}
```

我们使用一个 `to_index()` 函数创建并行的索引序列，该函数在索引字典中执行查找：

```
def to_index(X: list[list[str]],
             word2idx: dict[str, int],
             unk: int = 1) -> torch.LongTensor:
    X_idx = []
    for x in X:
        # 我们将未知单词映射为 1
        x_idx = torch.LongTensor(
            list(map(lambda x:
                word2idx.get(x, unk), x)))
        X_idx += [x_idx]
    return X_idx
```

我们将训练句子和词性的列表转换为张量：

```
X_train_idx = to_index(train_sent_words, word2idx)
Y_train_idx = to_index(train_sent_pos, pos2idx)
```

我们对 X_val_idx、Y_val_idx、X_test_idx 和 Y_test_idx 应用相同的程序。此时，我们已将数据集转换为单词和词性索引的并行列表。

##### 填充

我们现在可以使用 PyTorch 的内置函数 `pad_sequence()` 将序列填充到相同的长度。此长度对应于批次中最长句子的长度。如我们所决定的，我们将填充索引设置为 0。

我们之前看到，X 输入矩阵的传统格式是将观测值（此处为一个句子）的特征存储在一行中。每一行包含该句子的单词。然后我们垂直堆叠 X 中的观测值。输入矩阵的第一维因此被称为批次维度或批次轴。

PyTorch 对于循环网络和 `pad_sequence()` 函数有一个默认格式，其中列是句子，行是跨句子的单词。例如，第一行包含批次中所有句子的第一个单词。可以通过参数 `batch_first=True` 来改变此顺序，以恢复传统顺序。

为了看到区别，让我们用传统顺序填充语料库中的三个短句：

```
>>> pad_sequence(X_train_idx[8131:8134], batch_first=True)

tensor([[272459, 396470,  91221, 381705, 357368, 272459,
        331885, 189667, 270325,   925],
       [387146, 149841, 396470,  91221, 368115, 340721,
        196974,   925,     0,     0],
       [164208, 362757,  43521, 349110, 364861,   925,
            0,     0,     0,     0]])
```

以及默认顺序：

```
>>> pad_sequence(X_train_idx[8131:8134])

tensor([[272459, 387146, 164208],
       [396470, 149841, 362757],
       [ 91221, 396470,  43521],
       [381705,  91221, 349110],
       [357368, 368115, 364861],
       [272459, 340721,   925],
       [331885, 196974,     0],
       [189667,   925,     0],
       [270325,     0,     0],
       [  925,     0,     0]])
```

在本章的其余部分，我们将使用传统的批次优先顺序，因为我们已经习惯了它。

```
from torch.nn.utils.rnn import pad_sequence

X_train = pad_sequence(X_train_idx, batch_first=True)
Y_train = pad_sequence(Y_train_idx, batch_first=True)
```

我们类似地创建 X_val、Y_val、X_test 和 Y_test。
此时，我们已将数据集表示为单词和词性的索引张量。

##### 嵌入

我们使用 GloVe 的值或随机值为训练语料库中（但不在 GloVe 中）的单词创建嵌入矩阵：

```
EMBEDDING_DIM = 100

embedding_table = torch.randn(
    (len(vocabulary) + 2, EMBEDDING_DIM))/10
for word in vocabulary:
    if word in embeddings_dict:
        embedding_table[word2idx[word]] = embeddings_dict[word]
```

##### 网络架构

现在我们已经处理了数据，可以将其用作 RNN 的输入。我们使用一个派生自 Module 的类来构建网络，其中我们在管道中堆叠层。我们从一个嵌入层开始；添加一个 PyTorch 的 `RNN()` 层；最后是一个 `Linear()` 层进行预测。`RNN()` 最重要的参数是：

1.  输入大小，此处对应于嵌入维度；
2.  隐藏大小，对应于循环网络的输出维度。此处我们使用 128；
3.  我们使用 `num_layers` 定义要堆叠的循环层数。我们将创建两层；
4.  我们将 `batch_first` 设置为 true；
5.  我们可以定义一个 dropout 率，我们将在下一节中解释；
6.  默认情况下，`RNN()` 从左到右运行单元，如图 14.7 所示。它不考虑当前单词右侧的 RNN 输出。我们将双向布尔值设置为 true，以并行地从左到右和从右到左运行 `RNN()`。然后对于给定的单词，双向 RNN 层会连接左右 RNN 的输出。

在双向网络中，隐藏节点的数量是单向的两倍。因此，我们需要将线性输入大小乘以二。

作为输出，一个RNN对象返回两个值：整个预测序列和对应于句子中最后一个单词的最后一个预测。我们将预测整个词性序列。我们的类如下：

```python
class Model(nn.Module):

    def __init__(self, embedding_table, hidden_size,
                 nbr_classes, freeze_embs=True,
                 num_layers=1, bidirectional=False):
        super().__init__()
        embedding_dim = embedding_table.size(dim=-1)
        self.embeddings = nn.Embedding.from_pretrained(
            embedding_table,
            freeze=freeze_embs,
            padding_idx=0)
        self.recurrent = nn.RNN(embedding_dim,
                                hidden_size,
                                batch_first=True,
                                num_layers=num_layers,
                                bidirectional=bidirectional)
        if not bidirectional:
            self.fc = nn.Linear(hidden_size, nbr_classes)
        else:
            # twice the units if bidirectional
            self.fc = nn.Linear(2*hidden_size, nbr_classes)

    def forward(self, sentence):
        embeds = self.embeddings(sentence)
        rec_out, _ = self.recurrent(embeds)
        logits = self.fc(rec_out)
        return logits
```

我们使用以下代码创建模型：

```python
model = Model(embedding_table,
              128,
              len(pos2idx) + 1,
              freeze_embs=False,
              num_layers=2,
              bidirectional=True)
```

其中，我们将类别数加1以考虑填充符号。我们定义损失函数和优化器，并在损失函数中指定忽略填充索引：

```python
loss_fn = nn.CrossEntropyLoss(ignore_index=0)
optimizer = torch.optim.NAdam(model.parameters(), lr=0.005)
```

##### 训练循环

训练循环与我们之前编写的循环总体相同。唯一的区别在于损失的计算。我们的输入由垂直堆叠在矩阵中的句子组成，模型输出预测序列。这个输出是一个三阶张量（有时称为3D矩阵），其中第一轴是批次，第二轴是句子中的单词位置，第三轴是词性的概率。

作为损失函数的输入，我们需要提供一个概率张量和一个索引张量。为此，我们将包含真实词性索引的$Y$矩阵展平为一个单一的索引向量。我们使用：`Y.reshape(-1)`。类似地，$Y_{pred}$是句子的堆叠，其中行包含每个输入单词的词性概率。我们将它们重塑为一个矩阵，其中第一轴代表首尾相连的行，第二轴代表每个词性的预测概率：

```python
Y_pred.reshape(-1, Y_pred.size(dim=-1))
```

我们为训练集创建Dataset和DataLoader对象：

```python
train_dataset = TensorDataset(X_train, Y_train)
train_dataloader = DataLoader(
    train_dataset, batch_size=BATCH_SIZE, shuffle=True)
```

同样为验证集和测试集创建相应的对象。

评估函数比前馈网络更复杂，因为我们必须从计算中移除填充符号：

```python
def evaluate(model,
            loss_fn,
            dataloader) -> tuple[float, float]:
    model.eval()
    with torch.no_grad():
        loss = 0
        accuracy = 0
        t_words = 0
        for X_batch, Y_batch in dataloader:
            Y_batch_pred = model(X_batch)
            loss = loss_fn(
                Y_batch_pred.reshape(
                    -1,
                    Y_batch_pred.size(dim=-1)),
                Y_batch.reshape(-1))

            n_words = torch.sum(Y_batch > 0).item()
            t_words += n_words
            loss += n_words * loss.item()
            accuracy += torch.mul(
                torch.argmax(Y_batch_pred, dim=-1) == Y_batch,
                Y_batch > 0).sum().item()
    return loss/t_words, accuracy/t_words
```

我们将评估和损失计算集成到训练循环中：

```python
for epoch in range(EPOCHS):
    train_loss = 0
    train_accuracy = 0
    t_words = 0
    model.train()
    for X_batch, Y_batch in tqdm(train_dataloader):
        Y_batch_pred = model(X_batch)
        loss = loss_fn(
            Y_batch_pred.reshape(
                -1,
                Y_batch_pred.size(dim=-1)),
            Y_batch.reshape(-1))
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        with torch.no_grad():
            n_words = torch.sum(Y_batch > 0).item()
            t_words += n_words
            train_loss += n_words * loss.item()
            train_accuracy += torch.mul(
                torch.argmax(
                    Y_batch_pred, dim=-1) == Y_batch,
                Y_batch > 0).sum().item()

    model.eval()
    with torch.no_grad():
        history['accuracy'] += [
            train_accuracy/t_words]
        history['loss'] += [train_loss/t_words]
        val_loss, val_acc = evaluate(model,
                                     loss_fn,
                                     val_dataloader)
        history['val_loss'] += [val_loss]
        history['val_accuracy'] += [val_acc]
```

使用128的批次大小，其余超参数与我们之前的实验相同，模型在第3个epoch开始过拟合。在2个epoch后，我们在英语网络树库的测试集上达到了93.47%的准确率。这比使用嵌入的前馈网络略好。

#### 14.8.2 Dropout

与逻辑回归相比，神经网络具有更复杂的架构，使其能够对数据中的关联进行建模。其缺点是它们可能会对训练集过拟合，即模型能够完美分类其见过的样本，但在测试集或任何未见过的样本上的性能要低得多。

![图 14.8 带有嵌入输入的RNN网络。训练损失和准确率随epoch的变化](img/39cfff310d50245d61f3d39d37c665c1_424_0.png)

对抗神经网络过拟合的一种方法是在训练步骤的每次更新中随机丢弃一些连接，即将其设置为零。在PyTorch中，我们可以使用以下语句在顺序架构中的任何位置插入dropout层：

```python
nn.Dropout(rate)
```

其中`rate`是一个介于0和1之间的数字，表示丢弃输入的比例：0表示不丢弃任何输入，1表示丢弃所有输入。这种dropout仅用于训练步骤，我们必须注意在推理时将模型设置为评估模式：

```python
model.eval()
```

对于RNN层，我们使用`RNN`类的`dropout`参数设置相应的dropout率。

图14.8显示了使用先前超参数和0.2的dropout率时的准确率和损失。在2个epoch后，我们在英语网络树库的测试集上达到了93.60%的准确率。这与不使用dropout时大致相同，但训练曲线更规则。

#### 14.8.3 LSTM

正如我们所看到的，简单的RNN使用前一个输出作为输入。因此，它们的特征上下文非常有限。尽管我们可以双向运行它们，但它们无法记忆大的词窗口并建模长距离依赖关系。

长短期记忆单元（LSTM）（Hochreiter and Schmidhuber 1997）是RNN的一种扩展，可以记忆（可能遗忘）来自更长或更远序列的信息。这使得它们成为词性标注的一种流行技术。

给定索引$t$处的输入$\mathbf{x}_t$，一个LSTM单元产生：

- 一个短期状态，称为$\mathbf{h}_t$，以及
- 一个长期状态，称为$\mathbf{c}_t$或记忆单元。

我们使用短期状态$\mathbf{h}_t$来预测单元输出，即$\mathbf{y}_t$；长期和短期状态都作为下一个单元的输入。

LSTM单元从一个与RNN相同的核心方程开始。它使用两个矩阵，分别与输入$\mathbf{x}_t$和前一个输出$\mathbf{h}_{t-1}$计算点积。结果通过双曲正切激活函数：

$$\mathbf{g}_t = \tanh(W_g \mathbf{x}_t + U_g \mathbf{h}_{t-1} + \mathbf{b}_g).$$

根据前一个输出和当前输入，我们计算三种过滤器或门，它们将控制多少信息通过LSTM单元。每个门使用两个矩阵、一个偏置，并具有RNN方程的形式。前两个门$\mathbf{i}$和$\mathbf{f}$定义为：

$$\mathbf{i}_t = \text{activation}(W_i \mathbf{x}_t + U_i \mathbf{h}_{t-1} + \mathbf{b}_i),$$
$$\mathbf{f}_t = \text{activation}(W_f \mathbf{x}_t + U_f \mathbf{h}_{t-1} + \mathbf{b}_f),$$

分别建模我们将从基本方程中保留多少以及将从长期状态中遗忘多少。

为了实现这种选择性记忆，我们将两个门应用于基本方程和前一个长期状态，使用逐元素乘积（Hadamard积），记为$\odot$，并将结果项相加得到当前长期状态：

$$\mathbf{c}_t = \mathbf{i}_t \odot \mathbf{g}_t + \mathbf{f}_t \odot \mathbf{c}_{t-1}.$$

第三个门：

$$\mathbf{o}_t = \text{activation}(W_o \mathbf{x}_t + U_o \mathbf{h}_{t-1} + \mathbf{b}_o)$$

调节当前长期状态以产生输出：

$$\mathbf{h}_t = \mathbf{o}_t \odot \tanh(\mathbf{c}_t).$$

图14.9显示了输入$\mathbf{c}_{t-1}$和$\mathbf{h}_{t-1}$与输出$\mathbf{c}_t$和$\mathbf{h}_t$之间的数据流。与其他形式的神经网络一样，LSTM参数由梯度下降确定。

#### 14.8.4 使用LSTM进行词性标注

使用PyTorch实现LSTM标注器与实现RNN标注器完全相同。我们只需在模型定义中将RNN类替换为LSTM类。图14.10展示了训练和验证曲线。经过3个训练周期后，我们在英语网络树库的测试集上达到了94.35%的准确率。这比使用简单RNN提高了约0.75%。

#### 14.8.5 进一步改进

在我们的实验中，从准确率为86.4%的基线技术出发，通过尝试不同的架构，我们逐步将标注性能提升至最终使用LSTM达到的94.35%。

然而，这并非终点。我们可以通过多种方式进一步优化所描述的系统。一种技术是通过调整批大小、节点数量、丢弃率、优化器及其学习率等来寻找更好的超参数。这是一项繁琐的任务，但能带来性能的显著提升。另一种策略是通过添加更多层来修改架构：ReLU层、丢弃层、线性层或循环层。

我们还可以尝试减少训练和推理时间。为了获得矩形矩阵，我们之前采用的一个捷径是对整个数据集进行填充。这远非最优方案，因为填充后的矩阵包含许多无用符号，这无疑会拖慢训练和评估速度。此外，这种方法之所以在此有效，是因为数据集相对较小且我们没有非常长的句子。一个更好的做法是将相同长度的句子分组到不同的桶中，然后从这些桶中创建批次，从而避免填充或将其降至最低。

最后，我们可以添加一个层来检查输出序列的一致性。条件随机场技术可以实现这一目标。我们将在第14.12节中进行描述。

### 14.9 命名实体识别与组块分析

在第14.8节中，我们看到LSTM网络使我们能够在词性标注中获得最佳结果。事实上，这些技术可以应用于任何符号序列，无论是作为输入还是输出。在本节中，我们将描述部分句法组和命名实体的应用示例，并从一些定义开始。

#### 14.9.1 名词组与动词组

我们在第12.1.3节中看到，两个主要的词性是名词和动词。在句子中，名词和动词通常与其他修饰其意义的词相连，例如名词的形容词或限定词；动词的助动词。这些紧密相连的词对应于部分句法结构或组，当结构中最重要的词是名词时，称为**名词组**；当它是动词时，称为**动词组**。术语**名词块**和**动词块**也被广泛使用，它们在句子中的识别过程称为**组块分析**。

表14.5 名词组

| 英语 | 法语 | 德语 |
| :--- | :--- | :--- |
| *The waiter* **is** *bringing the very big dish to the table* | *Le serveur* **apporte** *le très grand plat sur la table* | *Der Ober* **bringt** *die sehr große Speise an den Tisch* |
| *Charlotte* **has** *eaten the meal of the day* | *Charlotte* **a mangé** *le plat du jour* | *Charlotte* **hat** *die Tagesspeise gegessen* |

表14.6 动词组

| 英语 | 法语 | 德语 |
| :--- | :--- | :--- |
| *The waiter* **is bringing** *the very big dish to the table* | *Le serveur* **apporte** *le très grand plat sur la table* | *Der Ober* **bringt** *die sehr große Speise an den Tisch* |
| *Charlotte* **has eaten** *the meal of the day* | *Charlotte* **a mangé** *le plat du jour* | *Charlotte* **hat** *die Tagesspeise gegessen* |

更正式地说，名词组（表14.5）和动词组（表14.6）对应于动词和名词及其直接依存词。这通常被理解为（尽管并非总是如此）从成分开头延伸到中心名词或中心动词的词。也就是说，这些组包括中心词及其左侧的依存词。它们不包括后置修饰语。对于名词组，这意味着修饰性的介词短语，或者在法语中，名词右侧的形容词，不属于这些组的一部分。

我们上面阐述的原则非常通用，文献中对组的精确定义可能有所不同。它们反映了可能共存或竞争的不同语言学观点。然而，精确的定义至关重要。与词性标注一样，手工标注的语料库将解决这个问题。大多数语料库都附带标注指南。它们通常在手工标注过程之前编写。由于定义在第一次制定时往往很困难，因此在标注过程中经常被修改或补充。指南通常包含组的定义及其示例。它们应该足够精确，以使标注者能够一致地识别这些组。然后，标注后的文本将封装关于组的语言知识，并使其可供机器学习技术使用。

#### 14.9.2 命名实体

在自然语言处理文献中，命名实体是一个与专有名词密切相关的术语。实体一词大致是对象、事物的同义词，命名实体是指其在文本中的名称指代唯一的人、地点、对象等的实体，例如短语中的*威廉·莎士比亚*或*埃文河畔斯特拉特福*：

> 威廉·莎士比亚出生于埃文河畔斯特拉特福，并在那里长大。

我们也可以说*威廉·莎士比亚*或*埃文河畔斯特拉特福*是该句子中命名实体的提及。

这与指代没有名称的实体的短语形成对比，例如*这个人*或*一条街道*，如：

在附近一条街道与这个人会面，

这再次总体上反映了普通名词和专有名词之间的区别；参见图14.11。

人名或组织名称在新闻和媒体中很常见，它们经常涌现并迅速消失。在任何进一步处理之前的第一步是识别对应于人名、组织或地点名称的短语（表14.7）。这样的短语可以是单个专有名词或一组词。

命名实体识别通常也扩展到描述时间和日期的时间表达式，以及数值和数量表达式，即使这些本身并非实体。

### 14.10 使用标签进行组标注

标记组（名词组、动词组或命名实体）最直观的方法是用开括号和闭括号将它们括起来。Ramshaw和Marcus（1995）在下面给出了名词组括号标注的例子，他们在适当的位置在单词之间插入括号：

[*NG* The government *NG*] has [*NG* other agencies and instruments *NG*] for pursuing [*NG* these other objectives *NG*].

Even [*NG* Mao Tse-tung *NG*] [*NG* 's China *NG*] began in [*NG* 1949 *NG*] with [*NG* a partnership *NG*] between [*NG* the communists *NG*] and [*NG* a number *NG*] of [*NG* smaller, non-communists parties *NG*].

我们可以将这种括号标注过程重新表述为序列标注。使用标签后，组标注将与词性标注非常相似，我们将能够使用相同的技术和算法。

为了简单起见，我们首先介绍名词组的标注方案。然后我们将它们推广到动词组和其他组。

#### 14.10.1 IOB标签集

Ramshaw和Marcus（1995）定义了一个包含三个元素{I, O, B}的标签集，其中I表示该词在名词组内部，O表示该词在名词组外部，B（between）表示该词位于一个名词组的开头，该名词组紧接在

##### 命名实体

威廉·莎士比亚出生于埃文河畔斯特拉特福，并在那里长大。

![](img/39cfff310d50245d61f3d39d37c665c1_430_0.png)

![](img/39cfff310d50245d61f3d39d37c665c1_430_1.png)

##### 其他实体

午餐时在楼梯平台与我们的客人会面

![](img/39cfff310d50245d61f3d39d37c665c1_430_2.png)

![](img/39cfff310d50245d61f3d39d37c665c1_430_3.png)

图 14.11 命名实体：我们可以通过其名称识别的实体。肖像：来源维基百科。地图：塞缪尔·刘易斯，《英格兰和威尔士地名辞典地图集》，1848年，来源：archive.org

### 14.10 使用标签进行组标注

表 14.7 英语和法语中的命名实体

| 类型 | 英语 | 法语 |
| :--- | :--- | :--- |
| 公司名称 | British Gas plc. | Compagnie générale d'électricité SA |
| 人名 | Mr. Smith | M. Dupont |
| 头衔 | The President of the United States | Le président de la République |

跟在另一个名词组之后。使用这种标注方案，对上述句子的等效标注是：

```
The/I government/I has/0 other/I agencies/I and/I instruments/I for/0 pursuing/0 these/I other/I objectives/I ./0
```

```
Even/0 Mao/I Tse-tung/I 's/B China/I began/0 in/0 1949/I with/0 a/I partnership/I between/0 the/I communists/I and/0 a/I number/I of/I smaller/I ./I non-communists/I parties/I ./0
```

有些标签序列是不一致的，例如序列 O B。自动标注器可以拒绝这样的序列，将其映射到一个合理的标注。也就是说，在上面的例子中，将 B 标签改为 I 标签。

#### 14.10.2 IOB2 标签集

在其原始定义的基础上，Tjong Kim Sang 和 Veenstra (1999) 对 IOB 格式提出了轻微的修改。最广泛使用的变体称为 IOB2 或 BIO，其中组中的第一个词获得 B 标签（begin），后续的词获得 I 标签。至于 IOB，组外的词用 O 标签标注。使用 BIO，上述两个例子将被标注为：

```
The/B government/I has/0 other/B agencies/I and/I instruments/I for/0 pursuing/0 these/B other/I objectives/I ./0
```

```
Even/0 Mao/B Tse-tung/I 's/B China/I began/0 in/0 1949/B with/0 a/B partnership/I between/0 the/B communists/I and/0 a/B number/I of/I smaller/B ./I non-communists/I parties/I ./0
```

BIO 标注方案在计算自然语言学习会议（CoNLL 2000，见第 14.14 节）上被采纳并流行起来，以至于现在许多人实际上指的是 BIO 时，却使用“IOB 方案”这个术语。

#### 14.10.3 BIOES 标签集

BIOES 标签集是第三种方案，其中 B 标签代表组的开始，I 代表组内，E 代表组的结束，S 代表由单个词组成的组，最后 O 代表组外。使用 BIOES，上述两个例子被标注为：

```
The/B government/E has/O other/B agencies/I and/I instruments/E for/O pursuing/O these/B other/I objectives/E ./O

Even/O Mao/B Tse-tung/E 's/B China/E began/O in/O 1949/S with/O a/B partnership/E between/O the/B communists/E and/O a/B number/E of/O smaller/B ./I non-communists/I parties/E ./O
```

#### 14.10.4 将 BIO 扩展到两个或更多组

我们可以将 BIO 方案扩展到标注两个或更多组类别。这很简单：我们只需要使用带有类型后缀的标签，例如标签集 {B-Type1, I-Type1, B-Type2, I-Type2, O} 来标记两种不同的组类型，Type1 和 Type2。

CoNLL 2000 (Tjong Kim Sang & Buchholz 2000) 再次是这种标注扩展的一个例子。组织者使用了 11 种不同的组类型：名词短语（NP）、动词短语（VP）、介词短语（PP）、副词短语（ADVP）、从属子句（SBAR）、形容词短语（ADJP）、小品词（PRT）、连词短语（CONJ）、感叹词（INTJ）、列表标记（LST）和不一致的并列短语（UPC）。²

名词短语、动词短语和介词短语构成了 CoNLL 2000 语料库中所有组的 90% 以上。

#### 14.10.5 CoNLL 2000、2002 和 2003 的标注示例

正如我们所看到的，CoNLL 2000 共享任务使用 BIO (IOB2) 标签集来标注句法组。图 14.12 展示了一个例子，句子是：

He reckons the current account deficit will narrow to only £1.8 billion in September.

其标注是：

```
[NG He NG] [VG reckons VG] [NG the current account deficit NG] [VG will narrow VG] [PG to PG] [NG only £1.8 billion NG] [PG in PG] [NG September NG] .
```

图 14.12 使用 CoNLL 2000 扩展 BIO 方案的句法组标注示例。词性使用 Brill 的标注器预测，而组则从宾夕法尼亚树库中提取。名词组和动词组分别用*浅蓝色*和*浅绿色*突出显示。数据由 Tjong Kim Sang 和 Buchholz (2000) 提供

| 词语 | 词性 | 组 |
|---|---|---|
| He | PRP | B-NP |
| reckons | VBZ | B-VP |
| the | DT | B-NP |
| current | JJ | I-NP |
| account | NN | I-NP |
| deficit | NN | I-NP |
| will | MD | B-VP |
| narrow | VB | I-VP |
| to | TO | B-PP |
| only | RB | B-NP |
| £ | # | I-NP |
| 1.8 | CD | I-NP |
| billion | CD | I-NP |
| in | IN | B-PP |
| September | NNP | B-NP |
| . | . | O |

其中介词组仅限于介词，以避免递归组。数据集格式是 CoNLL-U（第 12.3 节）的一个较旧变体，包含的信息较少。它只包含三列：

1.  第一列包含句子词语，每行一个词，每个句子后有一个空行。
2.  第二列包含词语的预测词性。CoNLL 2000 组织者使用 Brill 的标注器（Brill 1995），该标注器在宾夕法尼亚树库（Marcus et al. 1993）上训练，以分配这些词性（Tjong Kim Sang & Buchholz 2000）。POS 标签源自宾夕法尼亚树库，现在被认为是遗留的。在多语言语料库中，它们被通用词性所取代，见第 12.2 节；
3.  第三列包含带有手动分配标签的组。

CoNLL 2002 和 2003 共享任务的主题是标注命名实体。这些任务重用了 CoNLL 2001 中提出的 BIO (IOB2) 和 IOB 标签集的思想：

-   CoNLL 2002 标注（Tjong Kim Sang 2002）包含两列，第一列是词语，第二列是命名实体，包含四个类别：人物（PER）、组织（ORG）、地点（LOC）和杂项（MISC）。CoNLL 2002 使用 BIO (IOB2)。图 14.13 左侧部分展示了句子的标注：
-   CoNLL 2003 标注（Tjong Kim Sang and De Meulder 2003）有四列：词语、词性、句法组和命名实体。

> [$_{PER}$ Wolff $_{PER}$]，一位目前在 [$_{LOC}$ Argentina $_{LOC}$] 的记者，在七十年代末在 [$_{ORG}$ Real Madrid $_{ORG}$] 与 [$_{PER}$ Del Bosque $_{PER}$] 一起踢球。

| CoNLL 2002 | | CoNLL 2003 | | | |
|---|---|---|---|---|---|
| 词语 | 命名实体 | 词语 | 词性 | 组 | 命名实体 |
| Wolff | B-PER | U.N. | NNP | I-NP | I-ORG |
| , | O | official | NN | I-NP | O |
| currently | O | Ekeus | NNP | I-NP | I-PER |
| a | O | heads | VBZ | I-VP | O |
| journalist | O | for | IN | I-PP | O |
| in | O | Baghdad | NNP | I-NP | I-LOC |
| Argentina | B-LOC | . | . | O | O |
| , | O | | | | |
| played | O | | | | |
| with | O | | | | |
| Del | B-PER | | | | |
| Bosque | I-PER | | | | |
| in | O | | | | |
| the | O | | | | |
| final | O | | | | |
| years | O | | | | |
| of | O | | | | |
| the | O | | | | |
| seventies | O | | | | |
| in | O | | | | |
| Real | B-ORG | | | | |
| Madrid | I-ORG | | | | |
| . | O | | | | |

图 14.13 使用 CoNLL 2002（左）和 CoNLL 2003（右）IOB 方案的命名实体标注示例。CoNLL 2002 有两列，使用 BIO (IOB2)。CoNLL 2003 有四列，对组和命名实体使用 IOB。数据由 Tjong Kim Sang (2002) 和 Tjong Kim Sang and De Meulder (2003) 提供

句法组和命名实体都使用了原始的 IOB 方案。图 14.13 右侧部分展示了句子的标注：

> [_ORG_ U.N. _ORG_] official [_PER_ Ekeus _PER_] heads for [_LOC_ Baghdad _LOC_].

### 14.11 用于命名实体识别的循环网络

在第 14.8 节中，我们使用循环网络来标注词序列和词性序列。我们可以将它们应用于识别组或命名实体（NER）。我们保留词语作为输入，但使用组或命名实体标签作为输出。其他架构完全相同。

为了说明这一点，让我们将 LSTM 架构应用于 CoNLL 2003 英语数据集的 NER 标注。与之前的实验一样，我们训练

### 14.12 条件随机场

命名实体标注器会产生一个标签序列，其中给定的标签显然依赖于前面的标签，并对后续标签施加约束：例如，在BIOES标注中，一个End标签前面只能是Inside或Begin标签，反之，一个Inside标签后面只能是Inside或End标签。

在第10.8节中，我们使用贝叶斯规则对词转移概率进行了建模。在本节中，我们将使用逻辑回归来估计标签概率。这种技术被称为**条件随机场**（CRF）（Lafferty等人，2001）。条件随机场有许多变体。这里我们将考虑一种简单形式：**线性链**。

用**y**表示输出（这里是一个标签序列），用**x**表示输入序列（例如由单词和字符组成），我们将尝试最大化 $P(\mathbf{y}|\mathbf{x})$，即 $\hat{\mathbf{y}} = \arg \max_{\mathbf{y}} P(\mathbf{y}|\mathbf{x})$。

由于我们希望输出序列依赖于输入和先前预测的输出，我们将 $P(\mathbf{y}|\mathbf{x})$ 重写为联合概率 $P(\mathbf{y}, \mathbf{x})$，更具体地表示为：

$$P(\mathbf{y}|\mathbf{x}) = \frac{P(\mathbf{y}, \mathbf{x})}{\sum_{\mathbf{y}' \in Y} P(\mathbf{y}', \mathbf{x})},$$

其中 $\mathbf{y}'$ 表示一个序列，$Y$ 是所有可能序列的集合，$\sum_{\mathbf{y}' \in Y} P(\mathbf{y}', \mathbf{x})$ 是一个归一化因子，用于使概率总和为1（Sutton & McCallum 2011, p. 288）。

为了表示特征，条件随机场使用加权的**指示函数**，也称为特征函数。指示函数类似于我们在第6.3节中看到的虚拟变量或独热编码。当满足某个条件时，该函数的值为1，否则为0。对于一个序列，它可能是某个位置索引 $j$ 处的转移 $(y_{j-1}, y_j)$，例如对于给定句子 $\mathbf{x}$，在位置5处的 (Begin, Inside)。

### 14.12.1 对 $\mathbf{y}$ 转移进行建模

如果我们仅限于 $\mathbf{y}$ 在BIOES标签集（第14.10.3节）中的可能转移，并且 $\mathscr{Y}$ 是完整的标签集，那么我们将有 $|\mathscr{Y}|^2$ 个指示函数。表14.8显示了用于无类别NER标签集的函数集合。有五个标签，因此有25个指示函数。对于每一对标签，表14.8显示了在该转移时等于1的函数。例如，当我们有 I $\rightarrow$ E 的转移时，$f_9(y_{j-1}, y_j) = 1$，对于所有其他转移则为0。

对于一个位置 $j$，CRF概率定义为以下各项的指数：

$$\sum_{i=1}^{|\mathscr{Y}|^2} w_i f_i(y_{j-1}, y_j),$$

| $y_{j-1} \setminus y_j$ | B | I | O | E | S |
|---|---|---|---|---|---|
| B | $f_1$ | $f_2$ | $f_3$ | $f_4$ | $f_5$ |
| I | $f_6$ | $f_7$ | $f_8$ | $f_9$ | $f_{10}$ |
| O | $f_{11}$ | $f_{12}$ | $f_{13}$ | $f_{14}$ | $f_{15}$ |
| E | $f_{16}$ | $f_{17}$ | $f_{18}$ | $f_{19}$ | $f_{20}$ |
| S | $f_{21}$ | $f_{22}$ | $f_{23}$ | $f_{24}$ | $f_{25}$ |

表14.8 BIOES标签集的指示函数

对于长度为 $N$ 的整个序列，概率是所有概率的乘积：

$$\prod_{j=1}^{N} \exp \sum_{i=1}^{|\mathcal{Y}|^2} w_i f_i(y_{j-1}, y_j).$$

为了使概率总和等于1，我们需要一个归一化因子，即对所有可能的 $\mathbf{y}'$ 序列求和。因此我们有：

$$P(\mathbf{y}|\mathbf{x}) = \frac{\prod_{j=1}^{N} \exp \sum_{i=1}^{|\mathcal{Y}|^2} w_i f_i(y_{j-1}, y_j)}{\sum_{\mathbf{y}' \in Y} \prod_{j=1}^{N} \exp \sum_{i=1}^{|\mathcal{Y}|^2} w_i f_i(y'_{j-1}, y'_j)}.$$

我们通过梯度下降来找到 $w_i$ 权重。

### 14.12.2 添加 $\mathbf{x}$ 输入

在我们之前的介绍中，我们忽略了 $\mathbf{x}$ 输入。当然，它在预测中起着作用，这就是为什么我们需要将其包含在概率中。为了考虑它，我们将位置 $j$ 的CRF概率重写为：

$$\exp \sum_{i=1}^{K} w_i f_i(y_{j-1}, y_j, \mathbf{x}_j),$$

其中 $\mathbf{x}_j$ 是索引 $j$ 处的输入，$K$ 是指示函数的数量。$\mathbf{x}_j$ 可以简单地是索引 $j$ 处的单词，或者是 $x_j$ 周围的一个词窗口。一个指示函数可以是三元组 $(y_{i-1}, y_j, x_i)$，例如标签Outside和Begin以及单词the，或者更简单地，是二元组 $(y_{i-1}, y_j)$ 和 $(y_j, x_i)$。

对于整个序列，我们有：

$$\prod_{j=1}^{N} \exp \sum_{i=1}^{K} w_i f_i(y_{j-1}, y_j, \mathbf{x}_j),$$

我们像上面一样对其进行归一化：

$$P(\mathbf{y}|\mathbf{x}) = \frac{\prod_{j=1}^{N} \exp \sum_{i=1}^{K} w_i f_i(y_{j-1}, y_j, \mathbf{x}_j)}{\sum_{\mathbf{y}' \in Y} \prod_{j=1}^{N} \exp \sum_{i=1}^{K} w_i f_i(y'_{j-1}, y'_j, \mathbf{x}_j)}.$$

#### 14.12.3 预测序列

在预测步骤中，最优序列由以下公式给出：

$$\arg \max_{\mathbf{y}} \sum_{j=1}^{N} \sum_{i=1}^{K} w_i f_i(y_{j-1}, y_j, \mathbf{x}_j),$$

其中我们省略了分母，因为它对所有序列和指数都是相同的。

然而，我们无法预先获得 $\mathbf{y}$。我们可以使用暴力方法：生成所有可能的序列并保留概率最高的，即最佳标签序列。这当然无法扩展，我们需要转而使用维特比搜索，如第13.4.3节所述。

#### 14.12.4 在LSTM网络中添加CRF层

在处理实际应用时，潜在的指示函数数量可能非常大，使得它们的选择相当棘手。为了解决这个问题，我们将遵循Lample等人（2016）及其用于命名实体识别的序列标注器实现。这些作者提出了一个管道架构，其中他们在双向LSTM上添加了一个CRF层。在这个模型中，

1.  输入由一系列词嵌入或词嵌入和字符组成。作者使用skipgram算法来推导词嵌入，参见第11.9.4节；
2.  嵌入被传递到双向LSTM层；
3.  LSTM输出被传递到一个线性层，并产生一系列标签预测。在序列的索引 $i$ 处，每个可能的标签都与一个logit相关联。我们可以将这些logit与概率联系起来。我们只需要对它们应用softmax函数；
4.  预测最终被传递到CRF层。该层使用一组仅限于二元输出转移和LSTM输出与输出对的指示函数。

给定一个词序列作为输入：

$$\mathbf{x} = (x_1, x_2, ..., x_N),$$

Lample等人（2016）定义了预测标签序列的分数：

$$\mathbf{y} = (y_1, y_2, ..., y_N)$$

为

$$Score(\mathbf{x}, \mathbf{y}) = \sum_{i=0}^{N} a_{y_i, y_{i+1}} + \sum_{i=1}^{N} P_{i, y_i},$$

其中 $a_{i,j}$ 是从标签 $i$ 到标签 $j$ 的转移分数，$P_{i,y_i}$ 是从LSTM获得的序列中索引 $i$ 处标签 $y_i$ 的logit。后一项被称为发射分数。

条件概率为：

$$P(\mathbf{y}|\mathbf{x}) = \frac{\exp Score(\mathbf{x}, \mathbf{y})}{\sum_{\mathbf{y}' \in Y} \exp Score(\mathbf{x}, \mathbf{y}')}$$

或使用对数：

$$\log P(\mathbf{y}|\mathbf{x}) = Score(\mathbf{x}, \mathbf{y}) - \log \sum_{\mathbf{y}' \in Y} \exp Score(\mathbf{x}, \mathbf{y}').$$

为了拟合CRF模型，我们需要一个标注语料库，从中提取 $X$ 和 $Y$ 矩阵。与逻辑回归一样，我们最大化观测序列的对数似然（或最小化负对数似然）。我们通过梯度下降找到最优的CRF和LSTM权重。

截至今天，PyTorch没有内置的CRF模块。然而，PyTorch文档提供了一个关于如何为命名实体识别实现一个CRF的良好教程$^3$（Guthrie 2023）。示例程序使用的符号与Lample等人（2016）中的符号接近。

在LSTM上添加CRF层，Lample等人（2016）报告在CoNLL 2003数据集的英语部分得分为90.20，当在输入中包含字符时甚至达到90.94。

### 14.13 分词

序列标注在另一个完全不同主题上的应用是分词。我们在第9.2.4节中已经看到，我们可以使用分类器来对文本进行分词。这里我们将描述Shao等人（2018）提出的一种使用循环网络的技术。

数据集由序列对组成，其中输入是句子的原始字符，输出是标记单词及其边界的标签。Shao等人（2018）将字符与BIOES标签对齐，来自

$^3$ https://pytorch.org/tutorials/beginner/nlp/advanced_tutorial.html.

### 14.14 延伸阅读

词性标注在语言处理领域有着悠久的历史。布里尔的程序标志着一个突破，他运用了从标注语料库中归纳出的规则，并结合了符号技术。罗什和沙贝斯（1995）提出了一种使用转换器对其标注器进行大幅优化的方法。

本章中我们看到的线性分类器构成了另一类高效的工具。拉特纳帕基（1996）是早期使用逻辑回归的例子。除了局部分类，拉特纳帕基还优化了完整的词性序列。他将每次标注操作的输出概率相乘，并搜索词性序列，使得乘积：

$$\hat{T} = \arg \max_{t_1, t_2, t_3, \ldots, t_n} \prod_{i=1}^{n} P(t_i | w_{i-2}, w_{i-1}, w_i, w_{i+1}, w_{i+2}, t_{i-2}, t_{i-1}, t_{i-1})$$

达到最大值。拉特纳帕基应用了束搜索来寻找最优序列。

组块检测和命名实体识别的发展主要由应用驱动，而未拘泥于特定的语言学框架。这与当时语言处理的许多其他领域形成了显著区别。由于所涉及方法的简单性，部分或浅层句法分析在20世纪90年代引起了相当大的兴趣。

拉姆肖和马库斯（1995）创建了IOB标签集，并改编了布里尔（1995）的算法，从标注语料库中学习规则以检测组块。工藤和松本（2000）应用了基于支持向量机的分类器进行组块检测。条件随机场通常用作循环神经网络的最后一层。萨顿和麦卡勒姆（2011）对其进行了全面描述，涵盖了理论、算法和一些示例。

部分句法分析是计算自然语言学习（CoNLL）系列会议的主题。每年，CoNLL会议都会组织一个“共享任务”，提供一个标注好的训练集。参与者可以在这个集合上训练他们的系统，在一个共同的测试集上进行评估，并在会议论文集中报告他们的算法描述和结果。1999年，共享任务专注于名词组块分析；⁴ 2000年扩展到其他组块；⁵ 2001年的主题是子句识别；⁶ 而2002年和2003年的任务是多语言命名实体识别。⁷,⁸ CoNLL的网站和论文集极具价值，因为它们提供了数据集、标注方案、良好的背景文献以及对当前技术水平的清晰认识。

⁴ https://www.cnts.ua.ac.be/conll99/npb/.
⁵ https://www.cnts.ua.ac.be/conll2000/chunking/.
⁶ https://www.cnts.ua.ac.be/conll2001/clauses/.
⁷ https://www.cnts.ua.ac.be/conll2002/ner/.
⁸ https://www.cnts.ua.ac.be/conll2003/ner/.

## 第15章
自注意力与Transformer

继第8章《神经网络》和第14章《词性与序列标注》中的前馈网络和循环网络之后，Transformer（Vaswani等人，2017）是第三种网络形式（实际上是一种前馈网络）。这种基于注意力概念的架构，其特点是拥有两个称为*编码器*和*解码器*的并行处理流水线。

### 15.1 Transformer架构

给定一个长度为 $n$、由维度为 $d_{\text{model}}$ 的嵌入向量组成的输入序列，Transformer的第一部分——编码器，会输出一个长度相同、维度也相同的嵌入向量序列。输入嵌入通常代表单词、子词或字符，并且在输出端添加一个分类器后，编码器会产生一个等长的标签序列。这种应用对应于第14章《词性与序列标注》和图14.3中的序列标注。

更准确地说，编码器由 $N$ 个相同层的堆栈组成，其中每一层是一个包含两个主要组件的流水线，如图15.1所示：

- 1. 一个注意力机制，它将输入向量 $X$ 转换为依赖于上下文的向量；这种注意力是并行应用的，其结果称为“头”，被拼接起来形成多头注意力，参见图15.1中的粉色模块；
- 2. 多头注意力的输出随后被传递到一个前馈网络，以产生最终输出 $Y$，参见图15.1中的绿色模块。$X$ 和 $Y$ 矩阵具有相同的大小。

在本章中，我们将从描述注意力机制和Transformer的编码器部分开始，并概述如何用Python程序实现它们。

![](img/39cfff310d50245d61f3d39d37c665c1_443_0.png)

PyTorch也内置了注意力和编码器层的模块，可以直接使用。我们将对它们进行描述，因为它们使编程变得容易得多。
我们可以将编码器和解码器作为独立的组件使用。在接下来的章节中，我们将描述如何训练编码器Transformer，然后我们将看到完整的编码器-解码器架构。

### 15.2 自注意力

一旦训练完成，我们在第11章《稠密向量表示》中看到的词嵌入（无论是Word2Vec还是GloVe）的值就是固定的，无论其周围的单词是什么。此外，这些嵌入忽略了单词可能的含义。例如，*note* 至少有两个含义，如 *musical note*（音符）和 *taking note*（注意），但它只有一个嵌入向量。这种嵌入被称为静态或非上下文相关的。虽然静态嵌入相比独热编码改善了单词的表示，但它们对上下文的不敏感也带来了一个明显的局限性。

自注意力是一种机制，它将使我们能够根据上下文改变嵌入向量。我们将通过《奥德赛》第一卷中的这句话来展示其工作原理：

> 我必须回到我的船和我的船员身边。

并比较 *ship* 的嵌入与以下句子中同一个词的嵌入：

> 我们以最具成本效益的方式处理和运送您的订单

摘自亚马逊商业页面。¹

#### 15.2.1 GloVe静态嵌入

作为静态嵌入，我们将在本章中使用GloVe 50维向量（Pennington等人，2014）。² 我们使用第14.7节中的 `read_embeddings()` 函数从 glove.6B.50d.txt 文件读取GloVe嵌入，该函数将单词和嵌入存储在一个字典中。

```
embedding_file = '/PATH/glove.6B.50d.txt'
embeddings_dict = read_embeddings(embedding_file)
```

我们从句子中创建两个单词列表：

```
sentence_odyssey = 'I must go back to my ship and to my crew'
sentence_amazon = 'We process and ship your order'

words_o = sentence_odyssey.lower().split()
words_a = sentence_amazon.lower().split()
```

并为《奥德赛》引文中的单词从嵌入字典创建一个PyTorch张量 *X*：

```
def embedding_matrix(words, embeddings_dict):
    X = [embeddings_dict[word] for word in words]
    X = torch.stack(X)
    return X

X = embedding_matrix(words_o, embeddings_dict)
```

*ship* 的嵌入是一个50维的向量，开头部分为：

**emb**(*ship*) = (1.5213, 0.1052, 0.3816, −0.5080, 0.0324, −0.1348, −1.2474, ...)

#### 15.2.2 使用加权余弦创建上下文嵌入

我们在第11.6节中已经看到，可以通过两个词 $w_i$ 和 $w_j$ 的嵌入向量 $\mathbf{emb}(w_i)$ 和 $\mathbf{emb}(w_j)$ 的余弦值来评估它们之间的语义相似度，定义如下：

$$\cos(\mathbf{emb}(w_i), \mathbf{emb}(w_j)) = \frac{\mathbf{emb}(w_i) \cdot \mathbf{emb}(w_j)}{||\mathbf{emb}(w_i)|| \cdot ||\mathbf{emb}(w_j)||}.$$

通过自注意力机制，我们将计算句子或序列中所有词对之间的相似度。利用这种相似度，我们就能创建新的嵌入向量，以建模它们之间的相互影响。

实际上，我们使用第5.6.3节中的程序来计算词对的余弦值。图15.2展示了荷马引文中所有嵌入向量对的余弦值。对于给定的词，其周围词的余弦值反映了它们与该词共享意义的程度。例如，*ship* 和 *crew* 这对词的分数为0.78，这两个词可以说是相关的。

我们可以将余弦值用作权重，并将上下文嵌入定义为初始嵌入的加权和。使用图15.2中黄色行的值，*ship* 在此句子中的上下文嵌入为：

$$\mathbf{ctx\_emb}(ship) = 0.35 \cdot \mathbf{emb}(i) + 0.42 \cdot \mathbf{emb}(must) + 0.41 \cdot \mathbf{emb}(go) +$$
$$0.49 \cdot \mathbf{emb}(back) + 0.54 \cdot \mathbf{emb}(to) + 0.38 \cdot \mathbf{emb}(my) +$$
$$1.00 \cdot \mathbf{emb}(ship) + 0.46 \cdot \mathbf{emb}(and) + 0.54 \cdot \mathbf{emb}(to) +$$
$$0.38 \cdot \mathbf{emb}(my) + 0.78 \cdot \mathbf{emb}(crew),$$

其中 *ship* 将接收 *crew* 嵌入向量的78%。

| | i | must | go | back | to | my | ship | and | to | my | crew |
|---|---|---|---|---|---|---|---|---|---|---|---|
| i | 1.00 | 0.75 | 0.86 | 0.76 | 0.73 | 0.90 | 0.35 | 0.65 | 0.73 | 0.90 | 0.42 |
| must | 0.75 | 1.00 | 0.85 | 0.68 | 0.87 | 0.69 | 0.42 | 0.69 | 0.87 | 0.69 | 0.45 |
| go | 0.86 | 0.85 | 1.00 | 0.84 | 0.84 | 0.81 | 0.41 | 0.68 | 0.84 | 0.81 | 0.49 |
| back | 0.76 | 0.68 | 0.84 | 1.00 | 0.83 | 0.76 | 0.49 | 0.77 | 0.83 | 0.76 | 0.51 |
| to | 0.73 | 0.87 | 0.84 | 0.83 | 1.00 | 0.68 | 0.54 | 0.86 | 1.00 | 0.68 | 0.51 |
| my | 0.90 | 0.69 | 0.81 | 0.76 | 0.68 | 1.00 | 0.38 | 0.63 | 0.68 | 1.00 | 0.44 |
| ship | 0.35 | 0.42 | 0.41 | 0.49 | 0.54 | 0.38 | **1.00** | 0.46 | 0.54 | 0.38 | **0.78** |
| and | 0.65 | 0.69 | 0.68 | 0.77 | 0.86 | 0.63 | 0.46 | 1.00 | 0.86 | 0.63 | 0.49 |
| to | 0.73 | 0.87 | 0.84 | 0.83 | 1.00 | 0.68 | 0.54 | 0.86 | 1.00 | 0.68 | 0.51 |
| my | 0.90 | 0.69 | 0.81 | 0.76 | 0.68 | 1.00 | 0.38 | 0.63 | 0.68 | 1.00 | 0.44 |
| crew | 0.42 | 0.45 | 0.49 | 0.51 | 0.51 | 0.44 | **0.78** | 0.49 | 0.51 | 0.44 | **1.00** |

图15.2 嵌入向量对的余弦值笛卡尔积，其中 *ship* 和 *crew* 以粗体显示。此表使用在Wikipedia 2014和Gigaword 5上训练的GloVe 50d向量。

图15.3 嵌入向量对的余弦值笛卡尔积，其中 *ship* 和 *order* 以粗体显示。

| | we | process | and | ship | your | order |
|---|---|---|---|---|---|---|
| we | 1.00 | 0.64 | 0.70 | 0.36 | 0.75 | 0.64 |
| process | 0.64 | 1.00 | 0.61 | 0.29 | 0.52 | 0.67 |
| and | 0.70 | 0.61 | 1.00 | 0.46 | 0.58 | 0.69 |
| ship | 0.36 | 0.29 | 0.46 | **1.00** | 0.37 | **0.52** |
| your | 0.75 | 0.52 | 0.58 | 0.37 | 1.00 | 0.63 |
| order | 0.64 | 0.67 | 0.69 | **0.52** | 0.63 | **1.00** |

我们通过一个简单的矩阵乘法来计算所有词的这些加权和，从而得到新的嵌入向量。将图15.2中的余弦矩阵记为 $C$，将按行排列的初始嵌入矩阵记为 $X$，则上下文嵌入就是 $CX$ 的行。对于 *ship*，我们得到一个50维向量，其开头为：

```
ctx_emb(*ship*)
= (3.2319, 0.6408, 1.4718, -2.3434, 2.2358, -0.4188, -4.1002, ...)
```

将图15.3中《奥德赛》的句子与 *We process and ship your order* 进行比较，我们看到，这一次，*ship* 的嵌入向量从 *order* 的嵌入向量中获得了52%，从而反映了一个完全不同的上下文。

#### 15.2.3 点积注意力

Vaswani等人（2017）提出的自注意力思想与余弦相似度非常相似；它只是用缩放点积替换了余弦。与上一节一样，我们用 $X$ 表示句子词的嵌入向量，用 $\lambda$ 表示缩放因子。所有词对的缩放点积矩阵是以下乘积：

```
$\lambda X X^\top$。
```

这个矩阵等同于图15.2中的权重矩阵，并且具有相同的大小。作为缩放因子，Vaswani等人（2017）使用 $\frac{1}{\sqrt{d_{\text{model}}}}$，其中 $d_{\text{model}}$ 是输入嵌入的维度。由于我们在示例中使用GloVe 50d，因此 $d_{\text{model}} = 50$。我们使用softmax函数对这些权重进行归一化：

```
$\text{softmax}\left(\frac{X X^\top}{\sqrt{d_{\text{model}}}}\right)$，
```

| | i | must | go | back | to | my | ship | and | to | my | crew |
|---|---|---|---|---|---|---|---|---|---|---|---|
| i | 0.36 | 0.05 | 0.07 | 0.05 | 0.04 | 0.19 | 0.01 | 0.02 | 0.04 | 0.19 | 0.01 |
| must | 0.14 | 0.20 | 0.10 | 0.06 | 0.11 | 0.10 | 0.03 | 0.05 | 0.05 | 0.10 | 0.02 |
| go | 0.18 | 0.09 | 0.14 | 0.09 | 0.08 | 0.13 | 0.02 | 0.04 | 0.08 | 0.13 | 0.02 |
| back | 0.14 | 0.05 | 0.09 | 0.19 | 0.08 | 0.12 | 0.03 | 0.06 | 0.08 | 0.12 | 0.03 |
| to | 0.11 | 0.11 | 0.09 | 0.09 | 0.15 | 0.08 | 0.04 | 0.07 | 0.15 | 0.08 | 0.03 |
| my | 0.19 | 0.03 | 0.05 | 0.04 | 0.03 | 0.29 | 0.01 | 0.02 | 0.03 | 0.29 | 0.01 |
| ship | 0.03 | 0.03 | 0.03 | 0.04 | 0.05 | 0.03 | **0.55** | 0.03 | 0.05 | 0.03 | **0.13** |
| and | 0.10 | 0.08 | 0.07 | 0.10 | 0.12 | 0.09 | 0.04 | 0.15 | 0.12 | 0.09 | 0.04 |
| to | 0.11 | 0.11 | 0.09 | 0.09 | 0.15 | 0.08 | 0.04 | 0.07 | 0.15 | 0.08 | 0.03 |
| my | 0.19 | 0.03 | 0.05 | 0.04 | 0.03 | 0.29 | 0.01 | 0.02 | 0.03 | 0.29 | 0.01 |
| crew | 0.06 | 0.05 | 0.05 | 0.06 | 0.05 | 0.06 | 0.21 | 0.04 | 0.05 | 0.06 | 0.31 |

图15.4 自注意力权重。此表使用在Wikipedia 2014和Gigaword 5上训练的GloVe 50d向量。

定义如下（参见第8.6.2节）：

```
$$\text{softmax}(x_1, x_2, \dots, x_j, \dots, x_k) = \left( \frac{e^{x_1}}{\sum_{i=1}^k e^{x_i}}, \frac{e^{x_2}}{\sum_{i=1}^k e^{x_i}}, \dots, \frac{e^{x_j}}{\sum_{i=1}^k e^{x_i}}, \dots, \frac{e^{x_k}}{\sum_{i=1}^k e^{x_i}} \right)$$
```

使得每一行的和为1。

图15.4展示了使用点积和与图15.2中余弦计算相同的GloVe输入嵌入所获得的注意力权重。上下文嵌入是初始嵌入的加权和。对于 *ship*，我们有：

```
$$\text{ctx\_emb}(ship) = 0.03 \cdot \text{emb}(i) + 0.03 \cdot \text{emb}(must) + 0.03 \cdot \text{emb}(go) + 0.04 \cdot \text{emb}(back) + 0.05 \cdot \text{emb}(to) + 0.03 \cdot \text{emb}(my) + 0.55 \cdot \text{emb}(ship) + 0.03 \cdot \text{emb}(and) + 0.05 \cdot \text{emb}(to) + 0.03 \cdot \text{emb}(my) + 0.13 \cdot \text{emb}(crew),$$
```

其中这个词保留了其初始值的55%，并从 *crew* 获得了13%。

与余弦方法一样，我们通过权重矩阵与 $X$ 的乘积来计算句子中所有词的上下文嵌入：

```
$$\text{softmax}\left(\frac{XX^\top}{\sqrt{d_{\text{model}}}}\right)X.$$
```

#### 15.2.4 投影输入

上下文嵌入是权重矩阵与输入 $X$ 相乘的结果。为了跟踪它们的不同贡献，自注意力并不直接使用原始嵌入。它首先将 $X$ 乘以三个可训练矩阵：$W^Q$、$W^K$ 和 $W^V$。这些矩阵的大小为：

- 对于 $X$，是输入标记数乘以 $d_{\text{model}}$；
- 对于 $W^Q$ 和 $W^K$，是 $d_{\text{model}} \times d_k$；以及
- 对于 $W^V$，是 $d_{\text{model}} \times d_v$。

在本章的其余部分，我们将使用 $d_k = d_v$。

对于表示索引 $i$ 处标记的行输入向量 $\mathbf{x}_i$，我们有：

$$\begin{aligned}
\mathbf{q}_i &= \mathbf{x}_i W^Q, \\
\mathbf{k}_i &= \mathbf{x}_i W^K, \\
\mathbf{v}_i &= \mathbf{x}_i W^V,
\end{aligned}$$

其中 $\mathbf{x}_i$ 的大小为 $1 \times d_{\text{model}}$，而 $\mathbf{q}_i$、$\mathbf{k}_i$ 和 $\mathbf{v}_i$ 的大小为 $1 \times d_k$。在原始实现中，Vaswani等人（2017）使用了 $d_{\text{model}} = 512$ 的值。对于单个这样的注意力模块，他们提出 $d_k = d_{\text{model}}$。

使用完整的输入序列（所有标记）$X$，我们有：

$$\begin{aligned}
Q &= X W^Q, \\
K &= X W^K, \\
V &= X W^V,
\end{aligned}$$

其中 $Q$ 称为查询，$K$ 称为键，$V$ 称为值。

根据Vaswani等人（2017）的研究，自注意力的最终方程为：

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V,$$

其中 $d_k$ 是矩阵的列数，$\sqrt{d_k}$ 是缩放因子。

图15.5展示了自注意力的概要。

#### 15.2.5 编程实现注意力函数

我们现在将编写代码，使用PyTorch计算自注意力。我们首先导入模块：

```
import math
import torch
import torch.nn.functional as F
```

#### 15.2.6 添加查询、键和值矩阵

在简单示例中观察了注意力机制的效果后，我们可以将 $W^Q$、$W^K$ 和 $W^V$ 矩阵加入计算。我们将它们封装在一个类中：

```python
class Attention(nn.Module):
    def __init__(self, d_model, d_k):
        super().__init__()
        self.WQ = nn.Linear(d_model, d_k)
        self.WK = nn.Linear(d_model, d_k)
        self.WV = nn.Linear(d_model, d_k)

    def forward(self, X):
        attn_output, attn_weights = attention(self.WQ(X),
                                             self.WK(X),
                                             self.WV(X))
        return attn_output, attn_weights
```

我们根据嵌入向量的大小（此处为字典中的值）来计算 `d_model`。为此，我们读取第一个键及其对应的值：

```python
d_model = embeddings_dict[
    next(iter(embeddings_dict))].size(dim=-1)
```

得到 `d_model = 50`。
我们创建一个注意力模块，并通过以下语句将其应用于句子嵌入：

```python
>>> attn = Attention(d_model, d_model)
>>> attn_output, attn_weights = attn(X)
```

与 `attention()` 函数一样，这会产生上下文嵌入和一个权重矩阵。两个矩阵的大小与上一节相同，但由于线性模块是随机初始化的，它们的值不同。

### 15.3 多头注意力

Vaswani 等人（2017）发现，当他们将图 15.5 中的注意力机制复制成并行模块时，可以捕获更多信息。这就是多头注意力的思想，它将单个注意力模块的结果拼接起来，并传递给一个线性函数，如图 15.6 所示。
为了实现具有 $h$ 个头的多头注意力，我们创建 $h$ 组矩阵三元组 $(W_i^Q, W_i^K, W_i^V)$，其中 $i$ 的范围从 1 到 $h$，矩阵的大小为 $d_{\text{model}} \times d_k$。对于每个头，我们计算一个注意力值：

$H_i = \text{softmax} \left( \frac{Q_i K_i^\top}{\sqrt{d_k}} \right) V_i$。

我们将这些头拼接起来，并应用形式为矩阵 $W^O$ 的线性函数，将输出维度降低到 $d_{\text{model}}$：

$$\text{Concat}(H_1, H_2, \dots H_h)W^O.$$

$\text{Concat}(H_1, H_2 \dots H_h)$ 的大小是输入标记数乘以 $h \cdot d_k$，而 $W^O$ 的大小是 $h \cdot d_k \times d_{\text{model}}$。在他们的实现中，Vaswani 等人（2017）使用了 $h = 8$，$d_{\text{model}} = 512$，以及 $d_k = d_{\text{model}}/h = 64$，这样多头输出的维度就与简单注意力模块的维度相同。此时 $W^O$ 的大小为 $d_{\text{model}} \times d_{\text{model}}$。

使用我们的 `Attention` 类，我们可以轻松创建一个多头注意力。输入是模型维度 $d_{\text{model}}$ 和头的数量。这个数量必须是 $d_{\text{model}}$ 的约数。我们实例化与头数相同数量的注意力模块，并将它们存储在一个 Python 列表中。我们将这个 Python 列表注册为模块列表，以将矩阵值声明为参数。

在前向传播中，我们将注意力模块应用于输入，以获得各个头及其对应的权重。我们拼接这些头，并将它们应用于输出矩阵 $W^O$。我们还返回权重矩阵的平均值：

```python
class MultiheadAttention(nn.Module):
    def __init__(self, d_model, nhead):
        super().__init__()
        self.nhead = nhead
        d_k = d_model // nhead
        self.attn_modules = nn.ModuleList(
            [Attention(d_model, d_k)
             for i in range(nhead)])
        self.WO = nn.Linear(d_model, d_model)

    def forward(self, X):
        attn_heads, attn_weights = zip(
            *[attn_module(X)
              for attn_module in self.attn_modules])
        attn_output = self.WO(torch.cat(attn_heads, dim=-1))
        attn_weights = torch.sum(torch.stack(attn_weights),
                                dim=0)/self.nhead
        return attn_output, attn_weights
```

我们创建一个具有 5 个头的多头注意力，5 是 $d_{\text{model}}$（此处为 50）的约数。

```python
>>> nhead = 5
>>> multihead_attn = MultiheadAttention(d_model, nhead)
```

然后像前面的例子一样计算上下文嵌入：

```python
>>> attn_output, attn_weights = multihead_attn(X)
```

我们现在编写了一个多头注意力的玩具实现，以概述其结构。然而，我们必须意识到，它没有针对速度进行优化，并且无法处理批量输入。幸运的是，PyTorch 有一个现成的函数，我们将在第 15.12 节中描述。

### 15.4 残差连接

在优化神经网络时，收敛通常是不稳定的。He 等人（2016）表明，通过残差连接可以改善这种情况，即将网络的输入添加到其输出中。当应用于多头注意力模块时，新的输出为：

> $X + \text{MultiheadAttention}(X)$。

然后将此结果传递给层归一化（Ba 等人，2016），其中对于序列中索引为 $i$ 的每个标记，其嵌入向量 $\mathbf{x}_i = (x_{i,1}, x_{i,2}, \ldots, x_{i,d_{\text{model}}})$ 被单独归一化。该函数定义为向量标准化，然后与一个增益进行哈达玛积并加上一个偏置。我们有：

> $\text{LayerNorm}(x_{i,1}, \ldots, x_{i,j}, \ldots, x_{i,d_{\text{model}}})$
$= \mathbf{g} \odot \left( \frac{x_{i,1} - \bar{x}_{i.}}{\sigma_{x_{i.}}}, \ldots, \frac{x_{i,j} - \bar{x}_{i.}}{\sigma_{x_{i.}}}, \ldots, \frac{x_{i,d_{\text{model}}} - \bar{x}_{i.}}{\sigma_{x_{i.}}} \right)$
$+ \mathbf{b}$，

其中 $j$ 是坐标索引，$\bar{x}_{i.}$ 和 $\sigma_{x_{i.}}$ 是索引为 $i$ 的嵌入向量的均值和标准差。$\mathbf{g}$ 和 $\mathbf{b}$ 是可学习的参数向量，维度为 $d_{\text{model}}$，分别初始化为 1 和 0。

完整的函数定义为（图 15.7）：

$$X' = \text{LayerNorm}(X + \text{MultiheadAttention}(X)).$$

我们使用 PyTorch 的 `nn.LayerNorm()` 类来实现这个残差网络。`nn.LayerNorm()` 对小批量样本应用归一化。这里我们只对一个序列使用它。

```python
class LayerNormAttention(nn.Module):
    def __init__(self, d_model, nhead):
        super().__init__()
        self.multihead_attn = MultiheadAttention(d_model,
                                                nhead)
        self.layer_norm = nn.LayerNorm(d_model)

    def forward(self, X):
        Y, _ = self.multihead_attn(X)
        return self.layer_norm(X + Y)
```

我们通过以下方式创建一个层归一化的注意力对象：

```python
>>> ln_m_attn = LayerNormAttention(d_model, nhead)
```

并通过以下方式调用它：

```python
>>> ln_m_attn(X)
```

与前面的例子一样，这会计算大小为 $n \times d_{\text{model}}$ 的上下文嵌入。

### 15.5 前馈子层

我们编码器层的最后一部分由一个前馈网络组成，该网络包含两个线性模块，中间是一个ReLU函数，即max(x, 0)：

$$\text{FFN}(X') = \max(X'W_1 + \mathbf{b}_1, 0)W_2 + \mathbf{b}_2$$

与注意力机制一样，我们应用层归一化：

$$\text{LayerNormalization}(X' + \text{FFN}(X')).$$

$W_1$ 的大小为 $d_{\text{model}} \times d_{ff}$，$W_2$ 的大小为 $d_{ff} \times d_{\text{model}}$。

### 15.6 编码器层

图15.1中的编码器由 $N$ 个相同层的堆栈组成。每一层由一个多头注意力和一个前馈网络组成。根据描述，层的实现非常直接。我们只需在之前的类中添加前馈网络：

```python
class TransformerEncoderLayer(nn.Module):
    def __init__(self, d_model, nhead, d_ff=2048):
        super().__init__()
        self.multihead_attn = MultiheadAttention(d_model,
                                                nhead)
        self.layer_norm_1 = nn.LayerNorm(d_model)
        self.W1 = nn.Linear(d_model, d_ff)
        self.relu = nn.ReLU()
        self.W2 = nn.Linear(d_ff, d_model)
        self.layer_norm_2 = nn.LayerNorm(d_model)

    def forward(self, X):
        Xprime, _ = self.multihead_attn(X)
        Xprime = self.layer_norm_1(X + Xprime)

        Y = self.W2(self.relu(self.W1(Xprime)))
        Y = self.layer_norm_2(Xprime + Y)
        return Y
```

使用这个类，我们为具有5个头的GloVe嵌入创建一个编码器层：

```python
>>> encoder_layer = TransformerEncoderLayer(d_model, nhead)
```

然后我们将其应用于输入：

```python
>>> enc_layer_output = encoder_layer(X)
```

以从该层获得上下文嵌入。

### 15.7 完整的编码器

图15.1和15.8中的完整编码器由 $N$ 个编码器层的堆栈组成。我们现在已编程实现了构建它所需的所有模块。我们将其称为TransformerEncoder。

TransformerEncoderLayer类只有一层。我们首先创建一个层对象encoder_layer，并将其作为输入传递给TransformerEncoder类。在这个类中，我们通过深度复制编码器层来创建一个包含 $N$ 层的列表，并像第15.3节中的多头注意力一样，使用ModuleList注册参数。在原始论文中，Vaswani等人（2017）提出了 $N = 6$。

```python
class TransformerEncoder(nn.Module):
    def __init__(self,
                 encoder_layer,
                 num_layers):
        super().__init__()
        self.encoder_stack = nn.ModuleList(
            [copy.deepcopy(encoder_layer)
             for _ in range(num_layers)])

    def forward(self, x):
        for encoder_layer in self.encoder_stack:
            x = encoder_layer(x)
        return x
```

我们使用以下代码创建一个编码器层：

```python
>>> encoder_layer = TransformerEncoderLayer(d_model, nhead)
```

然后使用以下代码创建一个包含 $N$ 层 `encoder_layer` 对象的编码器：

```python
>>> num_layers = 6
>>> encoder = TransformerEncoder(encoder_layer, num_layers)
```

最后，我们调用编码器：

```python
>>> encoder(X)
```

以获得编码后的嵌入。

### 15.8 输入嵌入

在应用编码器之前，我们必须将输入单词转换为可训练的嵌入向量。我们首先从词汇表中创建索引到单词和单词到索引的字典。如第14.8节所述，我们将未知词元分配给索引1，填充符号分配给0：

```python
idx2word = dict(enumerate(vocabulary, start=2))
word2idx = {word: idx for idx, word in idx2word.items()}
```

然后我们创建一个查找表`input_embeddings`，如第14.8节所述，我们用GloVe50作为初始值填充它。我们用随机值初始化输入嵌入张量：

```python
input_embeddings = torch.rand(
    (len(word2idx) + 2, d_model))/10 - 0.05
```

当存在GloVe向量时，我们用它们替换随机的行向量。

```python
for word in embeddings_dict:
    input_embeddings[word2idx[word]] = embeddings_dict[word]
```

### 15.9 位置编码

在第9.5.3节中，我们介绍了词袋技术，在文档或句子的向量化过程中，词序并不重要。到目前为止，我们的编码器具有相同的特性和弱点。显然，句子中单词的顺序传达了其部分含义，因此词袋方法遗漏了部分语义。

Vaswani等人（2017）提出了两种添加单词位置信息的技术。两者都由维度为 $d_{\text{model}}$ 的向量组成，这些向量与输入嵌入相加：

1.  第一种是可训练的位置嵌入，即索引 $i$ 与一个维度为 $d_{\text{model}}$ 的向量相关联，该向量与索引 $i$ 处输入单词的嵌入相加；
2.  另一种是编码单词位置的固定向量。对于索引 $i$ 处的单词，向量坐标由两个函数定义：

$$PE(i, 2j) = \sin\left(\frac{i}{10000^{2j/d_{\text{model}}}}\right),$$
$$PE(i, 2j+1) = \cos\left(\frac{i}{10000^{2j/d_{\text{model}}}}\right).$$

让我们为长度为`max_len`的输入序列编程实现第二个函数。输出数据结构将是一个具有`max_len`行和 $d_{\text{model}}$ 列的矩阵，其中索引 $i$ 处的行包含该位置的嵌入向量。我们通过将其分解为被除数 $i$（代表单词索引）和除数 $10000^{2j/d_{\text{model}}}$（代表嵌入中的一个坐标）来计算正弦和余弦的角度。然后我们使用PyTorch的花式索引特性交替计算这些角度的正弦和余弦：

```python
def pos_encoding(max_len, d_model):
    dividend = torch.arange(max_len).unsqueeze(0).T
    divisor = torch.pow(10000.0,
                       torch.arange(0, d_model, 2)/d_model)
    angles = dividend / divisor
    pe = torch.zeros((max_len, d_model))
    pe[:, 0::2] = torch.sin(angles)
    pe[:, 1::2] = torch.cos(angles)
    return pe
```

我们使用以下代码创建具有最大句子长度的位置编码向量：

```python
max_len = 100
pos_embeddings = pos_encoding(max_len, d_model)
```

### 15.10 转换输入单词

我们现在可以创建一个`Embedding`类，将输入单词的索引转换为嵌入并添加位置编码。在`__init__()`方法中，我们创建嵌入表。我们将位置编码设置为不可训练。在`forward()`方法中，我们只需将输入嵌入和位置嵌入相加。遵循Vaswani等人（2017）的方法，我们将输入嵌入乘以 $\sqrt{d_{\text{model}}}$，并对嵌入之和应用dropout。

```python
class Embedding(nn.Module):
    def __init__(self,
                 vocab_size,
                 d_model,
                 dropout=0.1,
                 max_len=500):
        super().__init__()
        self.d_model = d_model
        self.input_embedding = nn.Embedding(vocab_size, d_model)
        pe = self.pos_encoding(max_len, d_model)
        self.pos_embedding = nn.Embedding.from_pretrained(
            pe, freeze=True)
        self.dropout = nn.Dropout(dropout)

    def forward(self, X):
        pos_mat = torch.arange(X.size(dim=-1))
        X = self.input_embedding(X) * math.sqrt(self.d_model)
        X += self.pos_embedding(pos_mat)
        return self.dropout(X)

    def pos_encoding(self, max_len, d_model):
        dividend = torch.arange(max_len).unsqueeze(0).T
        divisor = torch.pow(10000.0,
                           torch.arange(0, d_model, 2)/d_model)
        angles = dividend / divisor
        pe = torch.zeros((max_len, d_model))
        pe[:, 0::2] = torch.sin(angles)
        pe[:, 1::2] = torch.cos(angles)
        return pe
```

我们使用以下代码创建一个嵌入对象：

```python
>>> vocab_size = len(word2idx) + 2
>>> embedding = Embedding(vocab_size, d_model)
```

该对象的输入嵌入是随机初始化的。我们使用以下代码为其分配预训练值：

```python
>>> embedding.input_embedding.weight = nn.Parameter(input_embeddings)
```

然后我们从《奥德赛》引文的单词列表生成输入索引：

```python
>>> x = torch.LongTensor(
        list(map(lambda x: word2idx.get(x, 1), words_o)))
```

由于Embedding类包含dropout，它将在训练模式下丢弃样本。在评估模式下，它将保留所有样本。这正是我们想要的，我们将其应用于索引：

```python
>>> embedding.eval()
>>> X = embedding(x)
```

x是编码器的输入：

```python
>>> Y = encoder(X)
```

它从输入嵌入创建输出向量。

### 15.11 改进编码器

到目前为止，本章我们已经描述了构建Transformer编码器部分所需的所有元素。这使我们能够更深入地理解其结构。为了简化实现，我们创建了适用于单个样本（即一个句子）的函数。在实际应用中，对代码的可能改进之一是需要处理存储在三阶张量（有时称为3D矩阵）中的小批量数据，其中第一轴对应样本，第二轴对应词索引，第三轴对应嵌入。

为了了解如何处理小批量，让我们将《奥德赛》和Amazon.com的两个句子整合到矩阵$X$中。我们首先用以下代码创建索引列表：

```
sentences = [words_o] + [words_a]
sent_idx = []
for sent in sentences:
    sent_idx += [torch.LongTensor(
        list(map(lambda x: word2idx.get(x, 1),
                 sent)))]
```

然后用以下语句进行填充：

```
>>> from torch.nn.utils.rnn import pad_sequence
>>> X_idx = pad_sequence(sent_idx, batch_first=True)
```

得到输入张量：

```
tensor([[  43,  392,  244,  139,     6,  194, 1372,     7,
           6,  194, 1696],
        [  55,  548,     7, 1372,   394,   462,     0,     0,
           0,     0,     0]])
```

我们用以下代码创建批量嵌入：

```
>>> X_batch = embedding(X_idx)
```

并检查嵌入张量是否由两个样本组成，每个样本包含11个对齐的词索引，每个词由一个50维的嵌入表示：

```
>>> X_batch.size()
torch.Size([2, 11, 50])
```

然而，我们不能将编码器栈`encoder()`直接应用于这个新的$X_{\text{batch}}$张量，因为我们是通过矩阵乘积计算自注意力的。操作：

```
X_batch @ X_batch.T
```

会抛出错误。相反，我们必须使用批量矩阵乘法`bmm(a, b)`，它计算`a`和`b`中矩阵对的乘积。我们还需要转置第二项的索引和嵌入轴：

```
torch.bmm(X_batch,
          torch.transpose(X_batch, 1, 2))
```

相应的矩阵乘积存储在一个批次中，我们可以用softmax函数进行归一化，然后进一步与$X_{\text{batch}}$相乘。然后我们会将结果传递给栈的其余部分。尽管如此，将编码器完全适配到批量处理留作练习。

### 15.12 PyTorch Transformer模块

幸运的是，PyTorch提供了一组优化的模块来实现能够处理小批量的Transformer。我们现在来描述它们。总体而言，它们使用与前面章节相同的名称，并且对于基本输入，使用相同的参数。我们只需添加`nn.`来引用PyTorch模块。当然，这些模块有更多的选项。

在小批量中，索引矩阵与最长句子对齐，因此包含其他句子的填充标记。我们必须从注意力机制中移除这些标记。我们通过一个掩码矩阵来实现这一点，当遇到填充符号时，我们将元素设置为true。对于我们的两个句子，我们有：

```
>>> padding_mask = (X_idx == 0)
>>> padding_mask
tensor([[False, False, False, False, False, False, False,
        False, False, False, False],
       [False, False, False, False, False, False,  True,
         True,  True,  True,  True]])
```

#### 15.12.1 PyTorch多头注意力类

第一个模块是多头注意力类。我们用以下代码创建一个多头注意力对象：

```
multihead_attn = nn.MultiheadAttention(d_model,
                                       nhead,
                                       batch_first=True)
```

这里使用五个头，针对GloVe 50维嵌入。$d_k$的值遵循第15.3节的规则：`d_model // nhead`。我们使用常规顺序的批次，其中行对应输入词，我们需要将`batch_first`设置为true。

我们用以下代码将注意力应用于输入向量：

```
attn_output, attn_weights = multihead_attn(Q, K, V)
```

以及一个`key_padding_mask`参数。在自注意力的情况下，Q、K和V是与第15.2.3节相同的张量，这里是$X_{\text{batch}}$。对于我们的两个句子，这就是：

```
attn_output, attn_weights = multihead_attn(
    X_batch, X_batch, X_batch, key_padding_mask=padding_mask)
```

attn_output包含输出嵌入，默认情况下attn_weights在各头上取平均值。$W^Q$、$W^K$、$W^V$和$W^O$矩阵是随机初始化的。我们可以用state_dict()方法检查它们：

```
>>> multihead_attn.state_dict()
OrderedDict([('in_proj_weight',
             tensor([[-0.0294, -0.1154,  ...]),
            ('in_proj_bias',
             tensor([0., 0., 0., ...]),
            ('out_proj.weight',
             tensor([[ 0.1335,  0.1068, -0.0705, ...]),
            ('out_proj.bias',
             tensor([0., 0., 0., ...]))])
```

#### 15.12.2 PyTorch TransformerEncoder类

PyTorch有一个优化的类来创建一个功能完整的编码器层，它包含了上一节的多头注意力，即nn.TransformerEncoderLayer：

```
encoder_layer = nn.TransformerEncoderLayer(d_model,
                                           nhead,
                                           batch_first=True)
```

还有一个类来创建$N$个相同层的栈，即nn.TransformerEncoder：

```
encoder = nn.TransformerEncoder(encoder_layer, num_layers)
```

使用这些类，创建编码器的核心只需要两行Python代码，因此极其简单。
我们用以下代码获取单层的输出向量：

```
enc_layer_output = encoder_layer(
    X_batch, src_key_padding_mask=padding_mask)
```

用以下代码获取完整编码器栈的输出：

```
enc_output = encoder(X_batch,
                    src_key_padding_mask=padding_mask)
```

### 15.13 应用：序列标注

编码器Transformer的输入和输出序列长度相等。第一个应用是将其用作词性标注或命名实体识别的标注器，如第14章“词性与序列标注”所述。给定一个嵌入层和一个编码器栈，输出由$d_{\text{model}}$维度的向量组成。我们只需要添加一个线性层来进行标签分类。

我们将nn.TransformerEncoderLayer和nn.TransformerEncoder封装在一个类中，并添加一个线性模块。

```
class Model(nn.Module):
    def __init__(self,
                 embeddings,
                 d_model,
                 nhead,
                 num_layers,
                 nbr_classes,
                 dim_feedforward=2048,
                 dropout=0.1):
        super().__init__()
        self.embeddings = embeddings
        self.encoder_layer = nn.TransformerEncoderLayer(
            d_model,
            nhead,
            batch_first=True,
            dropout=dropout,
            dim_feedforward=dim_feedforward)
        self.encoder = nn.TransformerEncoder(
            self.encoder_layer, num_layers)
        self.fc = nn.Linear(d_model, nbr_classes)

    def forward(self, X):
        padding_mask = (X == 0)
        X = self.embeddings(X)
        X = self.encoder(
            X, src_key_padding_mask=padding_mask)
        return self.fc(X)
```

我们像第15.10节那样创建一个输入和位置嵌入对象，使用相同的类。我们用embedding_table中的GloVe值初始化输入嵌入：

```
embedding = Embedding(vocab_size, d_model, dropout=dropout)
embedding.input_embedding.weight = nn.Parameter(embedding_table)
```

在创建模型时，我们将这个嵌入对象传递给模型：

```
model = Model(embedding,
              d_model,
              nhead,
              num_layers,
              NB_CLASSES + 1,
              dim_feedforward=dim_feedforward,
              dropout=dropout)
```

程序的其余部分：数据集准备和训练循环与第14.8节相同。训练编码器并在CoNLL 2003数据上评估它，我们无法达到使用LSTM获得的分数。我们将在下一章看到如何通过预训练来改进它们。

### 15.14 应用：分类

我们也可以将编码器应用于文本分类。由于这里只有一个输出，即文本的类别，我们将在输入序列前添加一个特定的起始标记 [CLS]，参见图 15.9。然后，我们将使用其编码向量（图中的 $\mathbf{h}_0$）作为线性层的输入。收集所有标记影响的多头注意力将使其能够整合句子的语义。接着，我们将使用 softmax 函数输出类别。这种技术类似于我们将在下一章描述的 BERT 系统（Devlin et al. 2019）。

要实现这个想法，我们只需修改前一个类的最后一行：

```
return self.fc(X)
```

以及 X 矩阵，以提取批次中句子的第一个输出向量并将其传递给线性层：

```
return self.fc(X[:, 0, :])
```

### 15.15 延伸阅读

当 Vaswani 等人在 2017 年引入自注意力和 Transformer 架构时，它们立即引起了相当大的兴趣。作者报告了完整的编码器-解码器架构在翻译性能上的显著提升，不久之后，Devlin 等人（2019）仅使用编码器就在分类任务上超越了当时的最先进水平。这种架构取得了非凡的成功，并催生了无数的变体。这使其成为当今自然语言处理许多领域的主导模型；相关综述可参见 Lin 等人（2022）。

大量的程序员重新实现了 Transformer 架构。其中，Rush（2018）的《The Annotated Transformer》是一篇有趣的读物，因为它包含了原始论文的文本以及 PyTorch 和 Python notebook 的逐行实现。

像 PyTorch 或 Keras 这样的张量库对 Transformer 有出色的实现。它们的文档，以及在需要时查看其源代码，是极具价值的信息来源。最后，Hugging Face（Wolf et al. 2020）是一个 Transformer 开源实现的仓库。

## 第 16 章
预训练编码器：BERT 语言模型

*En l'an 2000, À l'École*，作者：Jean-Marc Côté？（来源：https://commons.wikimedia.org/wiki/File:France_in_XXI_Century._School.jpg）

到目前为止，除了我们最初使用的 GloVe 嵌入之外，编码器堆栈中填充的是在 CoNLL 2003（一个相对较小的标注数据集）上训练的随机参数。Devlin 等人（2019）提出了一种在非常大的原始语料库上预训练模型的方法，该方法在各种语言处理应用中得到了应用：来自 Transformer 的双向编码器表示（BERT）。

为了拟合参数，BERT 分两步进行：

1.  第一步本质上是在大型数据集上训练一个语言模型。该语言模型预测句子中被遮蔽的词以及两个句子是否连续。这一步使用原始语料库，不需要标注。它使模型能够学习词与词之间的关联。这一步称为预训练；
2.  第二步将模型调整到特定应用，例如文本分类或命名实体识别。它需要一个标注数据集，通常小得多，在那里将进一步更精细地调整参数。这一步称为微调。

第一步的两个主要支柱是语料库的收集与准备，以及语言模型的创建。我们现在来描述它们，并以《*奥德赛*》的前两个简短句子为例来说明这些过程：<sup>1</sup>

> 告诉我，缪斯，关于那位足智多谋的英雄
> 他到访过许多城市

### 16.1 预训练任务

在第 10 章《词序列》中，我们设计了一个语言模型，给定一个词序列，预测下一个词。BERT 语言模型略有不同。它的灵感来源于我们已经在第 11.9 节见过的完形填空测试（Taylor 1953）。预训练步骤包括两个同时进行的分类任务，其中每个输入样本是一对句子（实际上是词序列）：

1.  **遮蔽语言模型（MLM）**：我们用特定的遮蔽标记 [MASK] 替换输入样本中的一些标记。我们训练模型预测被遮蔽词的值，如下例所示（仅限一个句子）：

```
Input: Tell me , O [MASK] , of that ingenious [MASK]
Predictions: Muse hero
```

2.  **下一句预测（NSP）**：我们创建可能连续也可能不连续的句子对。每对对应一个输入样本，我们训练模型预测第二个句子是否是第一个句子的后续。以下是两个带有两个类别的示例，其中可能被遮蔽的词以明文写出：

```
Sentence pair:
(1) Tell me , O Muse , of that ingenious hero
(2) Many cities did he visit
Is next: True

Sentence pair:
(1) Tell me , O Muse , of that ingenious hero
(2) Exiled from home am I ;
Is next: False
```

<sup>1</sup> 完整的引文是：*Tell me, O Muse, of that ingenious hero who travelled far and wide after he had sacked the famous town of Troy. Many cities did he visit, and many were the nations with whose manners and customs he was acquainted;*

### 16.2 创建数据集

Devlin 等人（2019）创建了带有遮蔽词的句子对，以精确匹配这两个任务。作为预训练语料库，BERT 使用了英文维基百科（不包括表格和图表）和 BooksCorpus，总计约 33 亿词。他们将语料库格式化为每行一个句子，文档之间用空行分隔。他们使用 WordPiece（参见第 13 章《子词分割》）对文本进行分词，将词汇表限制为 30,000 个标记。

我们现在将编写一个小程序来实现这些想法。完整的实现可从 Google Research GitHub 仓库获取。²

#### 16.2.1 输入序列

假设我们已经读取了语料库，将其分割成句子，并将数据集格式化为句子列表，如下所示：

```
sentences = [
    'Tell me, O Muse, of that ingenious hero',
    'Many cities did he visit']
```

对于每对标记为 *A* 和 *B* 的句子，我们构建两个输入序列：标记列表和段标识符列表。

1.  我们连接段 *A* 和 *B* 的标记列表。我们插入两个特殊标记来标记它们的边界：[CLS] 在第一个段的开头，[SEP] 在两个段的末尾。考虑我们的两个句子，并暂不考虑子词分词，这会产生以下标记：
   [CLS] Tell me , O Muse , of that ingenious hero [SEP] Many cities did he visit [SEP]
2.  在段列表中，我们将段 *A* 中的每个词替换为 0，段 *B* 中的每个词替换为 1。

以下是实现此功能的代码，我们将这些对存储在一个字典列表中。一个字典目前包含三个键：**tokens**（标记列表）、**segment_ids**（段标记列表）和 **is_next**（一个布尔值，表示两个段是否连续）：

```
def create_sample(tokens_a, tokens_b, next=True):
    tokens = ['[CLS]'] + tokens_a + ['[SEP]']
    segment_ids = len(tokens) * [0]
    tokens.extend(tokens_b + ['[SEP]'])
    segment_ids += (len(tokens_b) + 1) * [1]
    sample = {'tokens': tokens,
              'segment_ids': segment_ids,
              'is_next': True}
    if not next:
        sample['is_next'] = False
    return sample
```

我们使用以下代码进行分词并创建样本：

```
import regex as re
pat = r'\p{P}|[^\s\p{P}]+'

tokenized_sents = []
for sent in sentences:
    tokenized_sents += [re.findall(pat, sent)]

dataset = []
for i in range(len(tokenized_sents) - 1):
    sample = create_sample(tokenized_sents[i],
                           tokenized_sents[i + 1])
    dataset += [sample]
```

对于我们的微型数据集，这会产生：

```
[{'tokens': ['[CLS]', 'Tell', 'me', ',', 'O', 'Muse', ',',
    'of', 'that', 'ingenious', 'hero', '[SEP]', 'Many',
    'cities', 'did', 'he', 'visit', '[SEP]'],
  'segment_ids': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
    1, 1, 1, 1, 1, 1],
  'is_next': True}]
```

#### 16.2.2 下一句预测

BERT 的预训练输入由段对组成。在这些对中，有一半的句子是连续的，如我们的例子所示。在另一半中，第二个句子是从另一个文档中随机采样的。在 BERT 的原始实现中，输入长度恰好是 128 或 512 个子词标记。要创建这些对，完整的算法是：

1.  追加语料库中的连续句子，直到达到或超过此长度；
2.  将结果随机分成两个段 A 和 B，使得每个段由非空的句子序列组成；
3.  在一半的对中，第二个段不应该是第一个段的后续。对于这些样本，用另一个文档中的句子替换第二个段；
4.  修剪最长段的前部和尾部的多余标记，以匹配长度限制。

该算法比本章中的示例更为复杂。我们将其实现留给读者完成。

一旦我们拥有了包含连续和非连续片段的数据集，就可以训练模型了。下一句预测任务是一个二元分类任务，其中**is_next**布尔值被设置为**True**或**False**。该任务旨在学习句子之间的关系。为此，我们在编码器顶部添加了一个线性层，并使用'[CLS]'标记的编码值来预测**is_next**，如第15.14节和图15.9所示。

#### 16.2.3 掩码语言模型

这个MLM任务是一个完形填空测试，其中Devlin等人（2019）随机选择了15%的单词进行掩码，每个样本至少有一个被掩码的单词。这也适用于片段对，对于我们的两个句子，由于我们有15个标记，这将对应于3个单词，例如：

[CLS] Tell me , O [MASK] , of that ingenious [MASK] [SEP] Many [MASK] did he visit [SEP]

下面的程序对句子进行分词，并将15%的标记替换为'[MASK]'。我们向字典中添加两个键：**masked_pos**，即被掩码单词的位置；以及**masked_tokens**，即它们的值。

```python
def mask_tokens(sample,
                mask_prob=0.15,
                max_predictions=20):
    cand_idx = [
        i for i in range(len(sample['tokens']))
        if sample['tokens'][i] not in ['[CLS]', '[SEP]']]
    mask_cnt = max(1, int(round(len(sample['tokens'])
                               * mask_prob)))
    mask_cnt = min(mask_cnt, max_predictions)
    random.shuffle(cand_idx)
    sample['masked_pos'] = sorted(cand_idx[:mask_cnt])
    sample['masked_tokens'] = [
        token for i, token in
        enumerate(sample['tokens'])
        if i in sample['masked_pos']]
    sample['tokens'] = [
        '[MASK]' if i in sample['masked_pos'] else token
        for i, token in enumerate(sample['tokens'])]
    return sample
```

将此函数应用于我们的数据集，得到：

```python
>>> dataset
[{'tokens': ['[CLS]', 'Tell', 'me', ',', 'O', '[MASK]', ',',
    'of', 'that', 'ingenious', '[MASK]', '[SEP]', 'Many',
    '[MASK]', 'did', 'he', 'visit', '[SEP]'],
'segment_ids': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
1, 1, 1, 1, 1, 1],
'is_next': True,
'masked_pos': [5, 10, 13],
'masked_tokens': ['Muse', 'hero', 'cities']}]
```

通过这个过程，模型在其他应用中可能过于依赖[MASK]标记进行预测。为了消除这种依赖，在完整实现中，从选出的15%标记中：

- 80%的情况下，程序保持替换为[MASK]不变；
- 10%的情况下，它用随机单词替换掩码；
- 10%的情况下，它保留原始单词。

### 16.3 输入嵌入

一旦我们创建了句子对，我们就将每个标记映射到三个可训练嵌入向量的总和：标记嵌入、片段嵌入和标记在句子中的位置嵌入：

- 词汇表中的每个标记（BERT基础模型中有30,000个WordPiece子词）都与一个特定的嵌入向量相关联；
- 对于片段，我们有两个嵌入向量，分别代表第一句或第二句；
- 序列中的每个位置索引都与一个学习到的嵌入向量相关联。两个句子的组合长度小于512，因此有512个位置嵌入。请注意，这与第15.9节中编码器的恒定位置编码有所不同。

在BERT基础版本中，每个嵌入是一个768维的向量。图16.1展示了来自上一节的两个简化句子的输入：

> Tell me of that hero. Many cities did he visit.

其中我们去掉了标点符号。对于每个标记，BERT查找三个对应的向量：标记、片段和位置，并将它们相加得到输入表示。图16.1中的前两个向量是：$E_{CLS} + E_A + E_0$ 和 $E_{Tell} + E_A + E_1$。这13个单词的最终输入表示是一个大小为 $13 \times 768$ 的矩阵，每个单词对应一个向量（行）。

为了获得词嵌入，我们使用PyTorch的`Embedding`类。我们首先需要将标记转换为索引，以及五个特殊标记：['CLS']、['UNK']、['PAD']、['SEP']和['MASK']。我们提取词汇表`vocabulary`、词汇表大小`vocab_size`、词到索引和索引到词的字典。这是我们在本书中多次做过的事情，我们跳过这段代码。我们将填充索引设置为0。为了存储它们，我们向字典中添加最后两个键：`token_ids`和`masked_ids`。

![](img/39cfff310d50245d61f3d39d37c665c1_471_0.png)

图16.1 BERT输入由两个片段组成，由[CLS]和[SEP]符号界定。输入嵌入是三个可训练嵌入的总和：标记、片段和位置。每个嵌入是一个 $d_{model}$ 维向量，其中BERT的 $d_{model} = 768$

从荷马的作品中计算这些索引并应用词到索引的转换，我们得到我们的小数据集：

```python
>>> dataset
[{'tokens': ['[CLS]', 'Tell', 'me', ',', 'O', '[MASK]', ',',
            'of', 'that', 'ingenious', '[MASK]', '[SEP]', 'Many',
            '[MASK]', 'did', 'he', 'visit', '[SEP]'],
 'token_ids': [1897, 1688, 6051, 7, 1209, 1898, 7, 6428,
               8726, 5463, 1898, 1899, 1064, 1898, 3680, 5075, 9308, 1899],
 ...}]
```

现在让我们编写一个类来表示这些嵌入。前向方法将向量相加，并且根据Devlin等人（2019）的方法，我们添加10%的dropout并应用层归一化。

```python
class BERTEmbedding(nn.Module):
    def __init__(self, vocab_size,
                 d_model=d_model,
                 maxlen=512,
                 n_segments=2,
                 dropout=0.1):
        super().__init__()
        self.d_model = d_model
        self.tok_embedding = nn.Embedding(vocab_size, d_model,
                                          padding_idx=0)
        self.pos_embedding = nn.Embedding(maxlen, d_model)
        self.seg_embedding = nn.Embedding(n_segments, d_model)
        self.dropout = nn.Dropout(dropout)
        self.layer_norm = nn.LayerNorm(d_model)

    def forward(self, token_ids, segment_ids):
        pos_ids = torch.arange(token_ids.size(dim=1),
                               dtype=torch.long).unsqueeze(0)
        embedding = self.tok_embedding(token_ids) + \
                    self.pos_embedding(pos_ids) + \
                    self.seg_embedding(segment_ids)
        return self.layer_norm(self.dropout(embedding))
```

我们创建一个嵌入对象并将其应用于我们的序列：

```python
embeddings = BERTEmbedding(vocab_size)
embeddings(dataset[0]['token_ids'].unsqueeze(0),
           dataset[0]['segment_ids'].unsqueeze(0))
```

这将产生一个大小为`torch.Size([1, 18, 768])`的张量，因为我们有一个样本，18个标记，并且 $d_{model} = 768$。

### 16.4 创建批次

训练输入由序列批次组成。我们创建一个函数来从数据集中提取所有输入参数。对于可训练的嵌入，我们需要标记和片段索引。我们在**BERTEmbedding**类中生成位置索引。对于预测，我们需要知道第二段是否是第一段的后续，以及被掩码单词的位置和它们的值：`masked_pos`和`masked_ids`。

与BERT不同，在我们的示例中，序列具有不同的长度。我们用填充符号填充标记和序列标识符以创建输入张量。它们在PyTorch填充函数和编码器转换器中的默认顺序是`(sequence, batch, d_model)`。我们更喜欢将批次索引放在前面的常见约定，因此我们使用参数`batch_first=True`来改变顺序。

```python
def make_batch(dataset, start, BATCH_SIZE=BATCH_SIZE):
    tok_ids = []
    seg_ids = []
    masked_pos = []
    masked_ids = []

    y_nsp = []
    if len(dataset) < start + BATCH_SIZE:
        end = len(dataset)
    else:
        end = start + BATCH_SIZE
    for i in range(start, end):
        tok_ids += [dataset[i]['token_ids']]
        masked_pos += [dataset[i]['masked_pos']]
        masked_ids += [dataset[i]['masked_ids']]
        seg_ids += [dataset[i]['segment_ids']]
        if dataset[i]['is_next']:
            y_nsp += [1]
        else:
            y_nsp += [0]

    y_nsp = torch.LongTensor(y_nsp)
    tok_ids = torch.nn.utils.rnn.pad_sequence(tok_ids,
```

### 16.5 BERT 架构

在其基础版本中，BERT 的架构由 12 层组成，每层包含 8 个自注意力头。嵌入维度为 768，且必须能被头数整除。使用第 15.12 节中的 PyTorch 类，我们可以在 `__init__()` 方法中轻松实现它。`forward()` 方法有两个参数：用于计算嵌入的 token 序列和段标识符序列。

由于序列长度不等，我们在批次中使用填充符号对齐了它们。我们创建了一个布尔值掩码 `input_mask` 来指示填充的位置。我们通过 `src_key_padding_mask` 参数告知编码器忽略它。这对于从注意力机制中移除相应的符号是必要的。

```python
class BERT(nn.Module):
    def __init__(self, vocab_size,
                 d_model=768,
                 maxlen=128,
                 n_segments=2,
                 nhead=8,
                 num_layers=12):
        super().__init__()
        self.embeddings = BERTEmbedding(vocab_size,
                                        d_model,
                                        maxlen,
                                        n_segments)
        self.encoder_layer = nn.TransformerEncoderLayer(
            d_model,
            batch_first=True,
            nhead=nhead,
            dim_feedforward=4 * d_model)
        self.encoder = nn.TransformerEncoder(
            self.encoder_layer,
            num_layers=num_layers)

    def forward(self, token_ids, segment_ids):
        padding_mask = (token_ids == 0)
        embeddings = self.embeddings(token_ids, segment_ids)
        y = self.encoder(embeddings,
                         src_key_padding_mask=padding_mask)
        return y
```

我们使用默认参数创建一个 BERT 对象：

```python
bert = BERT(vocab_size)
```

然后将其应用于一个批次：

```python
tok_ids, seg_ids, _, _, _ = make_batch(dataset, 0)
bert(tok_ids, seg_ids)
```

### 16.6 BERT 预训练

一旦我们构建了 BERT 结构，就可以使用掩码语言模型和下一句预测来训练它。我们在编码器顶部添加两个线性模块，参见图 16.2：

1.  一个模块将使用 [CLS] 输出来预测第二句是否是第一句的后续；
2.  第二个模块将读取被掩码 token 的输出并预测相应的单词。在原始实现中，掩码语言模型使用 token 嵌入矩阵的权重作为线性层，并添加可训练的偏置。³

编码器输出序列中所有 token 的向量。我们只考虑被掩码的词来计算损失。在预测它们的值之前，我们使用 `extract_rows()` 方法从编码器输出中提取它们。

```python
class BERTLM(nn.Module):
    def __init__(self, vocab_size,
                 d_model=768,
                 maxlen=128,
                 n_segments=2,
                 nhead=8,
                 num_layers=12):
        super().__init__()
        self.bert = BERT(vocab_size, d_model=d_model,
                         maxlen=maxlen,
                         n_segments=n_segments,
                         nhead=nhead,
                         num_layers=num_layers)
        self.masked_lm = nn.Linear(d_model, vocab_size)
        self.masked_lm.weight = self.bert.embeddings.
                                tok_embedding.weight
        self.next_sentence = nn.Linear(d_model, 2)

    def forward(self, token_ids,
                segment_ids,
                masked_pos):
        y = self.bert(token_ids, segment_ids)
        y_lm = self.extract_rows(y, masked_pos)
        y_lm = self.masked_lm(y_lm)
        y_nsp = y[:, 0, :]  # we extract CLS
        y_nsp = self.next_sentence(y_nsp)
        return y_lm, y_nsp

    def extract_rows(self, matrix, row_ids):
        y_lm_pred = []
        for x in range(matrix.size(dim=0)):
            y_lm_pred += [matrix[x, row_ids[x]]]
        return torch.cat(y_lm_pred)
```

我们创建一个语言模型对象：

```python
bert_lm = BERTLM(vocab_size)
```

并将其应用于一个批次：

```python
tok_ids, seg_ids, y_nsp, masked_pos, masked_ids = \
    make_batch(dataset, 0)
Y_lm, Y_nsp = bert_lm(tok_ids, seg_ids, masked_pos)
```

> ³ 参见：https://github.com/google-research/bert/blob/master/run_pretraining.py, line 240.

### 16.7 训练循环

对于两种预测，损失都是交叉熵。对于一个输入序列批次，我们将下一句预测损失的均值和掩码语言模型损失的均值相加。我们使用 `nn.CrossEntropyLoss()` 计算这个交叉熵损失。

我们创建损失函数和优化器：

```python
loss_fn = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(bert_lm.parameters(), lr=0.01)
```

并编写一个训练循环：

```python
for epoch in range(60):
    random.shuffle(dataset)
    loss_sum_lm = 0
    loss_sum_nsp = 0
    bert_lm.train()
    for i in tqdm(range(n_batches)):
        t_ids, s_ids, y_nsp, masked_pos, masked_ids = make_batch(
            dataset, BATCH_SIZE * i)
        y_lm_pred, y_nsp_pred = bert_lm(
            t_ids, s_ids, masked_pos)
        masked_ids = torch.LongTensor(
            [id for ids in masked_ids for id in ids])
        loss_nsp = loss_fn(y_nsp_pred, y_nsp)
        loss_lm = loss_fn(y_lm_pred, masked_ids)
        loss = loss_nsp + loss_lm
        loss_sum_lm += loss_lm.item()
        loss_sum_nsp += loss_nsp.item()
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

### 16.8 BERT 应用

Devlin 等人 (2019) 将预训练的 BERT 编码器应用于一系列应用：文本分类、句子对分类、序列标注和问答。我们首先描述句子分类和句子对分类。

#### 16.8.1 分类

Devlin 等人 (2019) 使用通用语言理解评估 (GLUE) 基准 (Wang et al. 2018) 作为分类数据集。GLUE 有两个句子分类任务和六个关于句子对的任务：

- 第一个任务是二元分类。它使用两个语料库：SST-2 (Socher et al. 2013) 和 CoLA (Warstadt et al. 2018)，其中 SST-2 中的句子被标注为正面或负面情感，而 CoLA 中的句子则标注为语言上是否可接受；
- 第二个任务使用六个以句子对为输入的语料库：MNLI (Williams et al. 2018)、QQP (Iyer et al. 2017)、QNLI (Wang et al. 2018)、STS-B (Cer et al. 2017)、MRPC (Dolan & Brockett 2005) 和 RTE (Bentivogli et al. 2009)。MNLI 将每对标注为蕴含、矛盾或中性；QQP 和 MRPC 标注两个问题或句子是否等价；STS-B 标注两个句子在语义上是否等价，分数范围从 1 到 5；RTE 标注第二句是否是第一句的蕴含。最后，在 QNLI 语料库中，每对由一个问题和一个句子组成。如果该句子包含问题的答案，则该对为正，否则为负。

在前两个任务中，我们对一个句子 $(x_1, x_2, ..., x_n)$ 进行分类，而在其他六个任务中，我们对一对句子 $(x_1, x_2, ..., x_n)$ 和 $(x'_1, x'_2, ..., x'_p)$ 进行分类。Devlin 等人 (2019) 以类似于第 16.2 节的方式表示此输入。他们在序列开头添加了一个 [CLS] token：

$([CLS], x_1, x_2, ..., x_n)$

对于句子对，他们还在中间插入了一个 [SEP] token：

$([CLS], x_1, x_2, ..., x_n, [SEP], x'_1, x'_2, ..., x'_p)$。

分类器由预训练的编码器模型组成，他们在编码器输出的 [CLS] token（图 16.3 中的 $\mathbf{h}_0$）顶部添加了一个额外的线性层 $W$。预测概率向量由下式给出：

$\hat{\mathbf{y}} = \text{softmax}(\mathbf{h}_0 W^\top)$。

对于每个语料库，他们通过拟合最后一层权重 $W$ 或包括 $W$ 在内的整个编码器参数来微调分类器。这个微调任务所需的语料库比预训练任务小得多，而且速度快得多。

通过他们的预训练和微调过程，Devlin 等人 (2019) 在 GLUE 任务上超越了其他先前的架构和方法。

#### 16.8.2 序列标注

在第 15.13 节中，我们使用编码器来标注序列。我们可以用 BERT 替换它，因为它的结构几乎相同。主要区别在于，我们使用通过掩码语言模型和下一句预测预训练的权重，而不是

## 16 预训练编码器：BERT语言模型

采用随机初始化。作为输入，我们有一个词序列：

$([CLS], x_1, x_2, ..., x_n)$

BERT将其编码为一个$d_{\text{model}}$维度的向量序列：

$(\mathbf{h}_0, \mathbf{h}_1, \mathbf{h}_2, ..., \mathbf{h}_n)$。

我们应用一个可训练的线性层$W$将其分类为一系列标签，例如词性或第14.10节描述的BIO命名实体标签，如B-PER、I-PER、B-LOC、I-LOC等。参见图16.4左侧部分：

$\hat{\mathbf{y}}_i = \text{softmax}(\mathbf{h}_i W^\top)$。

我们像上一节的分类任务一样对系统进行微调。

#### 16.8.3 问答任务

最后，Devlin等人（2019）将BERT应用于问答任务，更具体地说是应用于斯坦福问答数据集SQuAD 1.1和2.0（Rajpurkar等人，2016，2018）。SQuAD由来自维基百科的问题和段落对作为输入组成，Rajpurkar等人（2016）将问答任务定义为在输入段落中检索以文本片段形式存在的答案。

例如，从维基百科上关于*降水*一文的导言段落开始：

> 在气象学中，降水是大气水蒸气在重力作用下凝结并下落的任何产物。降水的主要形式包括毛毛雨、雨、雨夹雪、雪、霰和冰雹……降水形成于较小的水滴通过与云中其他雨滴或冰晶碰撞而合并。分散地区的短暂、强烈降雨被称为“阵雨”。

Rajpurkar等人（2016）提出了三个问题，其答案在文本中以下划线标出：

1.  什么导致降水下落？**重力**；
2.  除了毛毛雨、雨、雪、雨夹雪和冰雹，另一种主要的降水形式是什么？**霰**；
3.  水滴在哪里与冰晶碰撞形成降水？**在云中**。

在SQuAD 1.1中，100,000个问题在其相关段落中总有一个答案。在SQuAD 2.0中则不然，作者在其中增加了50,000个无法回答的问题。

为了微调BERT，Devlin等人（2019）将问题-段落对格式化为如下的序列预测：

```
([CLS], x_1, x_2, ..., x_n, [SEP], x'_1, x'_2, ..., x'_p),
```

其中$x_1, x_2, ..., x_n$是问题标记，$x'_1, x'_2, ..., x'_p$是段落标记，[SEP]是分隔符。

SQuAD问答类似于第14.10节的BIO序列标注，因为给定一个问题，我们可以用开始和内部标签在段落中标记答案，其余部分用外部标签标记。Devlin等人（2019）选择只估计两个标签：开始和结束，使用两个可训练的权重矩阵$S$和$E$（图16.4右侧部分）。实际上，由于我们进行的是二元分类，$S$和$E$只是两个向量。分类过程类似于逻辑回归，通过点积$S \cdot \mathbf{h}'_i$和$E \cdot \mathbf{h}'_i$来确定索引$i$是否是答案的开始或结束。

逻辑回归可能在一个段落中产生多个正的开始和结束标签。相反，Devlin等人（2019）计算了开始位置在整个输出序列上的点积。他们使用softmax函数对其进行归一化，得到一个概率分布：

$$\hat{y}'_{\text{start}_i} = \frac{S \cdot \mathbf{h}'_i}{\sum_j S \cdot \mathbf{h}'_j}.$$

他们对结束位置做了同样的处理：

$$\hat{y}'_{\text{end}_i} = \frac{E \cdot \mathbf{h}'_i}{\sum_j E \cdot \mathbf{h}'_j}.$$

他们最终将候选片段的分数定义为$s(i, j) = S \cdot \mathbf{h}'_i + E \cdot \mathbf{h}'_j$，其中$i \le j$，并将答案预测定义为使下式最大化的索引对：

$$(i_{\text{answer}}, j_{\text{answer}}) = \arg \max_{i \le j} S \cdot \mathbf{h}'_i + E \cdot \mathbf{h}'_j.$$

预测的答案即为段落片段$(x'_{i_{\text{answer}}}, \dots, x'_{j_{\text{answer}}})$。

Devlin等人（2019）使用图16.4右侧部分的模型进行微调，损失函数设置为正确$S$和$E$位置的交叉熵之和。

在SQuAD 2.0中，有些问题是无法回答的。Devlin等人（2019）通过预测[CLS]标记的编码输出$\mathbf{h}_0$扩展了他们的模型：

$$s_{\text{null}} = S \cdot \mathbf{h}_0 + E \cdot \mathbf{h}_0.$$

当满足以下条件时，他们预测问题可回答：

$$\max_{i \le j} S \cdot \mathbf{h}'_i + E \cdot \mathbf{h}'_j > s_{\text{null}} + \tau,$$

其中$\tau$在验证集上调整，以最大化最终分数。

Devlin等人（2019）报告的SQuAD F1分数在他们发表论文时超越了所有其他系统。

#### 16.8.4 问答系统

仅SQuAD基准测试并不能反映真实问答系统的全部复杂性。在本节中，我们概述几个实际要点。

在系统能够回答任何问题之前，我们必须首先收集大量文档，这些文档将构成其知识源，并将其存储在存储库中。与SQuAD一样，维基百科通常是此类集合的起点。实际上，我们使用第4.5节描述的爬取技术收集维基百科文章。集合的大小可以从文章子集到整个维基百科语言版本、所有语言的整个维基百科，甚至包括更多资源：无论是网络上可用的还是非公开的文档。

维基百科文章有时相当长，因此无法用Transformer处理。我们通常将它们分成较短的段落或片段。然后我们使用第9.5.1节的技术对它们进行索引。许多问答系统使用Lucene<sup>4</sup>开源工具来完成此任务。它是一个优秀的索引器，可以处理大量文本。

Transformer速度太慢，无法检查有时回答问题所需的数百万份文档。这就是为什么我们必须将回答过程分为两个步骤：使用快速算法检索候选段落的简短列表，然后在这些段落中识别答案。我们将这种组合称为检索器-阅读器模型：

1.  给定一个问题，段落检索器选择集合中可能包含答案的段落并对其进行排序。排序算法使用第9.5.3节的向量空间技术或第11章《密集向量表示》中的密集向量来表示段落；例如，我们可以使用Sentence-BERT（SBERT）（Reimers和Gurevych，2019）来创建句子或段落嵌入；然后段落检索器使用余弦相似度计算问题与段落之间的相似度。同样，我们可以使用Lucene或向量数据库来完成此任务；
2.  使用上一步的候选简短列表，阅读器应用分类器来决定答案是否在段落中，如果在，则使用Transformer识别它。

### 16.9 使用预训练模型

使用第16.1和16.6节的方法预训练BERT模型超出了许多程序员的计算能力。幸运的是，BERT团队提供了他们的预训练模型，很快就有许多其他模型跟进。在本节中，我们将描述如何将预训练的BERT模型用于分类任务。我们将依赖Hugging Face库（Wolf等人，2020），并使用IMDB电影评论数据集（Maas等人，2011）。

要微调模型，我们需要三个组件：

1.  模型，例如在大型未标注语料库上预训练的BERT。微调步骤将要么原样重用它（参数被称为冻结），要么优化其现有参数；
2.  与用于预训练模型的标记相匹配的子词分词器；
3.  分类头，将[CLS]输出向量投影到类别数量。这个分类头将从头开始训练。

<sup>4</sup> https://lucene.apache.org/.

Transformer 模型非常庞大。在本示例中，我们将使用一个更精简的 BERT 版本，称为 DistilBERT (Sanh et al. 2019)。DistilBERT 比基于 BERT 的 uncased 版本减少了 40% 的参数，但在 GLUE 基准测试中仍能达到 BERT 95% 的性能。这使得在没有图形处理单元（GPU）的个人计算机上进行实验成为可能。

### 16.10 IMDB 数据集

Hugging Face 提供了一个大型数据集仓库，这些数据集与其后续的处理流程兼容。IMDB 数据集由被标注为正面或负面的电影评论组成。我们使用以下语句导入它：

```python
from datasets import load_dataset

imdb = load_dataset('imdb')
```

这会从 Hugging Face 服务器下载数据集并将其存储在缓存文件夹中，例如：~/.cache/huggingface/datasets。后续调用将从缓存中加载它。
下载完成后，imdb 返回：

```python
>>> imdb
DatasetDict({
    train: Dataset({
        features: ['text', 'label'],
        num_rows: 25000
    })
    test: Dataset({
        features: ['text', 'label'],
        num_rows: 25000
    })
    unsupervised: Dataset({
        features: ['text', 'label'],
        num_rows: 50000
    })
})
```

这表明数据集由两个标注集（分为训练集和测试集）以及一个名为 unsupervised 的未标注集组成。
我们使用以下语句分配训练集和测试集：

```python
train_set = imdb['train']
test_set = imdb['test']
```

负面和正面评论被排列成两个长度相等的块。我们使用以下语句查看第一条评论和第 12,500 条评论的摘录：

```python
>>> train_set[0]
{'text': 'I rented I AM CURIOUS-YELLOW from my video store...
But really, this film doesn't have much of a plot.',
'label': 0}
>>> train_set[12500]
{'text': 'Zentropa has much in common with The Third Man, ...
Like TTM, there is much inventive camera work...',
'label': 1}
```

其中第一条评论被归类为负面，第二条为正面。

### 16.11 分词

每个 Hugging Face 模型都有其自己的分词器，对于 DistilBERT 来说是 BPE，它在大型语料库上训练并可直接使用。我们从模型名称创建它：

```python
from transformers import AutoTokenizer

model_name = 'distilbert-base-uncased'
tokenizer = AutoTokenizer.from_pretrained(model_name)
```

这些语句在第一次执行时会下载分词器模型。同样，它将被存储在缓存中。或者，我们可以使用以下语句显式下载整个 DistilBERT 模型，包括分词器：

```bash
git clone https://huggingface.co/distilbert-base-uncased
```

我们使用以下语句对数据集中的第一个文本进行分词：

```python
tokens = tokenizer(train_set['text'][0])
```

其中 `tokens` 有两个键：

```python
>>> tokens.keys()
dict_keys(['input_ids', 'attention_mask'])
```

`input_ids` 是词元索引，`attention_mask` 是有效词元。请记住，在一个批次中，我们必须将序列填充到相同长度以创建张量。我们在 `attention_mask` 中用 0 标记填充的词元。这里只有一个句子，所有词元都是有效的。

```python
{'input_ids': [101, 1045, 12524, 1045, 2572,..., 102],
'attention_mask': [1, 1, 1, 1, 1, ..., 1]}
```

我们使用以下语句将索引转换为词元：

```python
>>> tokenizer.convert_ids_to_tokens(tokens['input_ids'])
['[CLS]', 'i', 'rented', 'i', ..., 'a', 'plot', '.', '[SEP]']
```

现在让我们看看注意力掩码对这个包含不同长度句子的小语料库的影响：

```python
classics = [
    'Tell me, O Muse, of that hero',
    'Many cities did he visit',
    'Exiled from home am I ;']
```

我们为分词器指定填充选项。由于 DistilBERT 的最大序列长度为 512，我们要求它截断序列：

```python
>>> tokenizer(classics, padding=True, truncation=True,
...             max_length=512)

{'input_ids': [
 [101, 2425, 2033, 1010, 1051, 18437, 1010, 1997, 2008, 5394, 102],
 [101, 2116, 3655, 2106, 2002, 3942, 102, 0, 0, 0, 0],
 [101, 14146, 2013, 2188, 2572, 1045, 1025, 102, 0, 0, 0]],
 'attention_mask': [
 [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
 [1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0],
 [1, 1, 1, 1, 1, 1, 1, 0, 0, 0]]}
```

我们对数据集进行分词，为了加快处理速度，我们使用 `Dataset.map` 函数。我们将最大长度设置为 128 以节省内存：

```python
imdb_tokenized = imdb.map(lambda x: tokenizer(x['text'],
                                               truncation=True,
                                               padding=True,
                                               max_length=128),
                         batched=True)
```

### 16.12 微调

#### 16.12.1 架构

现在我们可以进行微调任务了。架构包括一个预训练模型和一个分类头。Hugging Face 有预先设计好的模型正好做这个，我们将重用它们。我们只需要指定类别数，这里是两个，以获得正确的输出：

```python
from transformers import AutoModelForSequenceClassification

num_labels = 2
model = (AutoModelForSequenceClassification
         .from_pretrained(model_name, num_labels=num_labels)
         .to('cpu'))
```

打印模型时，我们看到它的结构从嵌入层开始，然后是包含六个块的 Transformer（此处省略文本），最后是包含两个线性层 `pre_classifier` 和 `classifier` 的分类头：

```
DistilBertForSequenceClassification(
  (distilbert): DistilBertModel(
    (embeddings): Embeddings(
      (word_embeddings): Embedding(30522, 768, padding_idx=0)
      (position_embeddings): Embedding(512, 768)
      (LayerNorm): LayerNorm((768,), eps=1e-12, elementwise_affine=True)
      (dropout): Dropout(p=0.1, inplace=False)
    )
    (transformer): Transformer(
      (layer): ModuleList(
        (0-5): 6 x TransformerBlock(
          ...
    )
  (pre_classifier): Linear(in_features=768, out_features=768, bias=True)
  (classifier): Linear(in_features=768, out_features=2, bias=True)
  (dropout): Dropout(p=0.2, inplace=False))
```

#### 16.12.2 训练参数

在开始训练之前，我们需要指定训练参数。TrainingArguments 类使我们能够指定大量参数。这里我们将主要依赖 Devlin et al. (2019) 论文中的参数和类默认值：

```python
from transformers import TrainingArguments

model_output_name = 'finetuned_imdb'
training_args = TrainingArguments(output_dir=model_output_name,
                                  num_train_epochs=2,
                                  learning_rate=2e-5,
                                  per_device_train_batch_size=32,
                                  per_device_eval_batch_size=32,
                                  weight_decay=0.01,
                                  evaluation_strategy='epoch',
                                  disable_tqdm=False)
```

#### 16.12.3 训练

我们现在可以开始参数的微调了。我们创建一个 Trainer 对象并启动它。训练完成后，我们保存模型。使用此语句，我们还将分词器存储在模型中以便重用。

```python
from transformers import Trainer

trainer = Trainer(model=model, args=training_args,
                  compute_metrics=compute_accuracy,
                  train_dataset=imdb_tokenized['train'],
                  eval_dataset=imdb_tokenized['test'],
                  tokenizer=tokenizer)

trainer.train()
trainer.save_model()
```

我们添加了一个函数来计算模型在评估集（这里是测试集）上的准确率：

```python
def compute_accuracy(eval_output):
    labels_ids = eval_output.label_ids
    predictions = eval_output.predictions.argmax(axis=-1)
    return {'accuracy': np.mean(predictions == labels_ids)}
```

此函数必须与 Hugging Face 的 `transformers.EvalPrediction` 格式兼容，并返回一个度量值字典。

#### 16.12.4 预测

我们可以使用刚刚训练好的模型进行预测。然后我们需要先应用分词器。模型输入将包括输入 ID、注意力掩码，以及如果我们想计算损失的话，可能还包括标签：

```python
finetuned_model = AutoModelForSequenceClassification.from_pretrained(
    'finetuned_imdb')

finetuned_model(input_ids, attention_mask=attention_mask, labels=labels)
```

我们也可以创建一个包含分词器和模型的预测管道：

```python
from transformers import pipeline

ftuned_model_name = 'finetuned_imdb'
classifier = pipeline('text-classification',
                      model=ftuned_model_name)

>>> classifier(['I loved it!!!', 'I hate this movie!'])

[{'label': 'LABEL_1', 'score': 0.982995331287384},
 {'label': 'LABEL_0', 'score': 0.9783737659454346}]
```

#### 16.12.5 冻结层

训练模型时，默认情况下我们拟合所有参数。实际上，Transformer 的不同层学习不同类型的模式，从非常通用的语义关系到应用就绪的属性，其中较低层更为抽象。

而更高层则更偏向应用。因此，如果底层在足够大的预训练语料库上进行训练，就可以直接复用。

即使DistilBERT以今天的标准来看相对较小，它也已经拥有相当数量的参数。我们用这个函数来统计：

```python
def count_parameters(model):
    total = 0
    trainable = 0
    for params in model.parameters():
        total += params.numel()
        if params.requires_grad:
            trainable += params.numel()
    return {'total': total, 'trainable': trainable}
```

```python
>>> count_parameters(model)
{'total': 66955010, 'trainable': 66955010}
```

我们可以假设，IMDB分类的准确率将主要取决于最后的分类层，而这些层的参数数量要少得多：

```python
>>> count_parameters(model.pre_classifier)
{'total': 590592, 'trainable': 590592}
>>> count_parameters(model.classifier)
{'total': 1538, 'trainable': 1538}
```

默认情况下，所有参数都是可训练的。我们通过这个禁用梯度的循环来“冻结”它们：

```python
for param in model.parameters():
    param.requires_grad = False
```

然后，我们通过以下循环将最后两个分类层设置为可训练：

```python
for param in model.pre_classifier.parameters():
    param.requires_grad = True
for param in model.classifier.parameters():
    param.requires_grad = True
>>> count_parameters(model)
{'total': 66955010, 'trainable': 592130}
```

重新加载原始的预训练模型并按描述冻结参数后，我们创建一个新的Trainer来微调分类层。然而，经过两个epoch后，这种更简单的设置产生的准确率远低于原始设置：在测试集上约为77.87%，而训练所有参数时为87.83%。

### 16.13 延伸阅读

BERT是Transformer最早的成功成果之一。它展示了大型语言模型将海量文本知识封装在矩阵管道中的能力。其在多个基准测试上的优异成绩证明了其多功能性。BERT的作者没有将代码保密，而是在GitHub上公开了实现。⁵ 这确保了它获得巨大成功，随后涌现出大量复制品、扩展或修改版本：RoBERTa (Liu et al. 2019)、Multilingual BERT、DistilBERT等等，仅举几例，包括单语和多语版本。

Devlin et al. (2019, Sect. 5.2) 表明，编码器的性能与模型规模相关：规模越大，性能越好。这引发了Transformer模型（包括所有架构）向巨型化发展的竞赛，现在已达到万亿参数级别 (Ren et al. 2023)。然而，拟合如此天文数字的参数并非没有代价。Strubell et al. (2019) 强调了NLP模型在多大程度上依赖于耗电量巨大的计算平台的密集使用，并指出它们带来了相当大的能源成本。

在本章中，我们使用Hugging Face应用程序接口微调并应用了一个文本分类模型。Tunstall et al. (2022) 更详细地描述了该接口及其应用示例。除了IMDB和DistilBERT，Hugging Face仓库还托管了大量数据集、预训练模型和即用型类，用于实现我们在此描述的任务，包括序列标注和问答。由于其大量的开源工具，Hugging Face已成为大型语言模型领域的热门资源。

⁵ https://github.com/google-research/bert/.

## 第17章
序列到序列架构：
编码器-解码器与解码器

Vaswani et al. (2017) 设计了Transformer架构，用于将输入序列转换为输出序列，更具体地说，是用于机器翻译。事实上，自然语言处理诞生于机器翻译。面对二战后来自俄罗斯的竞争，美国政府决定资助大规模翻译项目，以便快速获取俄语文档。机器翻译的发展已远超这一目标，现在已成为网络上最受欢迎的工具之一。

在本章中，机器翻译将作为我们的主线。我们将首先描述机器翻译的原材料——平行语料库，然后介绍几种对齐其中句子的技术。接着，我们将描述编码器-解码器架构，它补充了我们在第15章《自注意力与Transformer》和第16章《预训练编码器：BERT语言模型》中看到的编码器，以及如何用Transformer构建具体的编码器-解码器，以及如何用PyTorch编程和训练它来执行翻译。最后，我们将了解如何使用独立的解码器架构来训练和构建应用。

### 17.1 平行语料库

鉴于机器翻译相对较长的历史，人们已经尝试并应用了多种方法。从Brown et al. (1993) 的开创性工作开始，机器翻译使用统计模型和平行语料库。我们现在来介绍它们。

平行语料库是机器翻译的主要数据来源。多语言国家或组织的行政或议会文本被广泛使用，因为它们易于获取且通常是免费的。加拿大的Hansard或欧洲议会的会议记录就是例子。表17.1展示了瑞士联邦法律中关于牛奶生产质量的德语、法语和意大利语摘录。

使用平行文本进行机器翻译的想法很简单：给定一个**源语言**中的句子、短语或单词，在**目标语言**中找到其对应物。翻译过程将待翻译文本分割成片段，在平行语料库中为每个源片段找到对应关系，并将生成的目标片段组合成翻译文本。使用表17.1中的标题，我们可以从法语短语 *transport du lait* ‘牛奶运输’、德语 *Milchtransport* 和意大利语 *trasporto del latte* 构建配对。

借助平行文本进行翻译的想法并不新鲜，已被许多人应用。一个著名的例子是埃及古物学家和语言学家让-弗朗索瓦·商博良，他使用著名的罗塞塔石碑（一种早期的平行文本）从希腊语中破译了埃及象形文字。

### 17.2 对齐

平行文本在用于机器翻译之前必须进行对齐。这对应于一个初步的分割和标记过程，用于确定跨文本的对应段落、句子、短语，可能还有单词。表17.1中文本的对齐更容易，因为段落是编号的，并且每种语言的句子数量相同。一些语料库，如Tatoeba，¹ 甚至有翻译句子的配对。然而，情况并非总是如此，一些文本显示出显著不同的句子结构。

Gale and Church (1993) 描述了一种简单有效的方法，其基于以下思想：

> 一种语言中较长的句子往往被翻译成另一种语言中较长的句子，而较短的句子往往被翻译成较短的句子。

他们的方法从目标文本和源文本生成句子对，为它们分配一个分数（该分数对应于对齐对在字符长度上的差异），并使用动态规划来找到句子的最大似然对齐。

源语言中的句子表示为 $s_i$，$1 \le i \le I$，目标语言中的句子表示为 $t_j$，$1 \le j \le J$。$D(i, j)$ 是句子 $s_1, s_2, \dots, s_i$ 和 $t_1, t_2, \dots, t_j$ 之间的最小距离，$d(source_1, target_1; source_2, target_2)$ 是句子之间的距离函数。该算法通过插入、删除、替换、扩展、收缩或合并来识别六种可能的对齐情况。它们由以下公式表示：

$$D(i, j) = \min \begin{cases} D(i, j-1) + d(0, t_j; 0, 0) \\ D(i-1, j) + d(s_i, 0; 0, 0) \\ D(i-1, j-1) + d(s_i, t_j; 0, 0) \\ D(i-1, j-2) + d(s_i, t_j; 0, t_{j-1}) \\ D(i-2, j-1) + d(s_i, t_j; s_{i-1}, 0) \\ D(i-2, j-2) + d(s_i, t_j; s_{i-1}, t_{j-1}) \end{cases}$$

距离函数定义为 $-\log P(alignment|\delta)$，其中

$$\delta = (l_2 - l_1 c) / \sqrt{l_1 s^2},$$

$l_1$ 和 $l_2$ 是所考虑句子的长度，$c$ 是目标语言 $L_1$ 中每个字符对应的源语言 $L_2$ 的平均字符数，$s^2$ 是其方差。Gale and Church (1993) 发现法语-英语对的 $c$ 值为1.06，德语-英语对为1.1。这意味着法语和德语文本比其英语对应文本更长：法语长6%，德语长10%。他们发现德语-英语的 $s^2 = 7.3$，法语-英语的 $s^2 = 5.6$。

使用贝叶斯定理，我们可以推导出一个新的距离函数：

$$-\log P(\delta|alignment) - \log P(alignment).$$

Gale and Church (1993) 用以下数字估算了他们六种可能对齐的概率 $P(alignment)$：替换 1–1：0.89，删除和替换

### 17.3 编码器-解码器架构

在第14章《*词性与序列标注*》、第15章《*自注意力与Transformer*》以及第16章《*预训练编码器：BERT语言模型*》中，我们了解了如何用标签序列（如词性、短语块或命名实体）来标注单词序列。那么，为什么不尝试用目标语言的单词来替代这些标签呢？不幸的是，这个想法行不通，因为大多数语言对的序列长度并不相同。

编码器-解码器架构是一种将序列转换为另一序列的技术，它对序列长度没有这样的限制。我们在第10.8节中看到，使用语言模型可以从一个种子符号（可以是单词或字符）生成一个序列。通过自回归技术，在第 $i$ 步，生成器根据前 $i-1$ 步的结果输出一个符号：

$$\text{generator}(y_1, y_2, \dots, y_{i-1}) = y_i.$$

符号 $y_i$ 被追加到输入中，然后重复生成过程，直到满足终止条件。我们还在第16章《*预训练编码器：BERT语言模型*》中看到，编码器Transformer可以构建其输入的语义表示。

Transformer由两个相似的组件组成：一个类似于第15章《*自注意力与Transformer*》中的编码器，以及一个解码器，它们被组合起来执行序列到序列的转换：

1.  编码器使用语言模型构建输入序列 $(x_1, x_2, \dots, x_n)$ 的表示。Vaswani等人（2017）将此表示称为记忆 $M$，
    $$encoder(x_1, x_2, \dots, x_n) = M;$$
2.  解码器配备了一个类似的语言模型，它使用 $M$ 和一个起始符号 $<s>$ 作为第一个输入来生成目标序列。在每一步，解码器根据前一个输入和上一个输出的拼接结果生成一个新的输出符号。除了标记序列开始的标签外，它还使用另一个标签来指示停止，即 $</s>$：
    $$decoder(M, <s>) = y'_1,$$
    $$decoder(M, <s>, y'_1) = y'_2,$$
    $$decoder(M, <s>, y'_1, y'_2) = y'_3,$$
    $$\dots$$
    $$decoder(M, <s>, y'_1, y'_2, \dots, y'_{p-1}) = y'_p,$$
    $$decoder(M, <s>, y'_1, y'_2, \dots, y'_{p-1}, y'_p) = </s>.$$

对于英语和法语的两个字符序列：

源序列：('H', 'e', 'l', 'l', 'o')
目标序列：('B', 'o', 'n', 'j', 'o', 'u', 'r')

我们首先编码源序列 *Hello*：

$$encoder(H, e, l, l, o) = M;$$

然后，使用 $M$ 并从 $<s>$ 开始，迭代地解码目标序列：

$$decoder(M, <s>) = B,$$
$$decoder(M, <s>, B) = o,$$
$$decoder(M, <s>, B, o) = n,$$
$$\dots$$
$$decoder(M, <s>, B, o, n, j, o, u) = r,$$
$$decoder(M, <s>, B, o, n, j, o, u, r) = </s>,$$

其中 $</s>$ 停止生成。实际上，我们简化了解码器的输出，因为它是一个向量。为了完整起见，我们需要一个线性层将其映射到字符预测。图17.3总结了这个架构。

### 17.4 编码器-解码器Transformer

在第15章《*自注意力与Transformer*》中，我们看到了带有前馈网络的多头注意力编码器架构；在第16章《*预训练编码器：BERT语言模型*》中，我们了解了如何将其预训练为大型语言模型，并用于分类、序列标注和问答。图17.4展示了完整的Transformer架构，它由左侧的编码器和右侧的解码器组成。

解码器也基于多头注意力构建，但略有不同：它的第一个注意力模块使用掩码使其成为自回归的，第二个注意力模块则融合了源序列和目标序列，使得解码器中的序列位置可以关注编码器中的位置。我们现在来描述这些差异。

#### 17.4.1 掩码注意力

如前所述，Vaswani等人（2017）首先将编码器-解码器Transformer应用于翻译。在图17.4中，输入和输出对应于源-目标对。移位后的输出只是带有起始符号 <s> 的目标序列，用于初始化解码：

```
输出 : B o n j o u r < / s >
       ↑ ↑ ↑ ↑ ↑ ↑ ↑ ↑
输入 : < s > H e l l o < / s > 移位后的输出 : < s > B o n j o u r
```

在翻译序列时，源序列是预先已知的，而目标序列则是一个符号一个符号地解码，可以是单词、子词或字符。这不符合我们训练模型时的数据集格式，因为如前所述，注意力函数可以完全访问源-目标对。为了获得与预测时相同的信息，在解码序列的第 $i$ 个位置，解码器堆栈应该只关注它之前的符号。

因此，Vaswani等人（2017）修改了注意力层，并添加了一个掩码来指示需要关注的位置。实际上，我们在 $QK^\top$ 上添加了一个严格上三角矩阵 $U_{-\infty}$，该矩阵填充了 $-\infty$ 值，这样softmax函数会将超过 $i$ 的注意力权重设置为0：

$$\text{MaskedAttention}(Q, K, V, U_{-\infty}) = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}} + U_{-\infty}\right)V.$$

让我们修改第15.2.5节中的 `attention()` 函数以包含这个 $U_{-\infty}$ 矩阵。我们首先使用一个函数创建一个掩码，其大小参数对应于序列长度：

```python
def attn_mask(size):
    U = torch.empty(size, size).fill_(float('-inf'))
    return torch.triu(U, diagonal=1)
```

该函数用 $-\infty$ 值填充一个方阵，并使用 `torch.triu()` 将下三角部分设置为0：

```
>>> attn_mask(5)
tensor([[0., -inf, -inf, -inf, -inf],
        [0., 0., -inf, -inf, -inf],
        [0., 0., 0., -inf, -inf],
        [0., 0., 0., 0., -inf],
        [0., 0., 0., 0., 0.]])
```

然后我们修改注意力函数，将掩码添加到 $QK^T$：

```python
def attention_masked(Q, K, V, U):
    d_k = K.size(dim=-1)
    attn_weights = F.softmax(Q @ K.T/math.sqrt(d_k)
                             + U, dim=-1)
    attn_output = attn_weights @ V
    return attn_output, attn_weights
```

我们现在可以重复第15章《*自注意力与Transformer*》中 *I must go back to my ship and to my crew* 的实验，并计算注意力权重。我们看到，虽然图15.4中的初始权重考虑了整个句子，但图17.5中的掩码权重只考虑了过去的单词。当权重与 $V$ 矩阵相乘时，单词 *I* 保留其初始嵌入向量；*must* 的嵌入向量是其原始向量与 *I* 的向量的加权和；对于 *go*，则是它自身、*I* 和 *must* 的加权和，依此类推。

| i | must | go | back | to | my | ship | and | to | my | crew |
|---|---|---|---|---|---|---|---|---|---|---|
| i | 1.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| must | 0.42 | 0.58 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| go | 0.44 | 0.22 | 0.35 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| back | 0.29 | 0.11 | 0.19 | 0.40 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| to | 0.20 | 0.20 | 0.16 | 0.17 | 0.27 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| my | 0.30 | 0.05 | 0.08 | 0.07 | 0.04 | 0.45 | 0.00 | 0.00 | 0.00 | 0.00 |
| ship | 0.04 | 0.04 | 0.04 | 0.05 | 0.06 | 0.04 | 0.73 | 0.00 | 0.00 | 0.00 |
| and | 0.14 | 0.10 | 0.09 | 0.13 | 0.16 | 0.12 | 0.05 | 0.21 | 0.00 | 0.00 |
| to | 0.12 | 0.12 | 0.10 | 0.11 | 0.16 | 0.10 | 0.04 | 0.08 | 0.16 | 0.00 |
| my | 0.20 | 0.03 | 0.05 | 0.05 | 0.03 | 0.29 | 0.01 | 0.02 | 0.03 | 0.29 |
| crew | 0.06 | 0.05 | 0.05 | 0.06 | 0.05 | 0.06 | 0.21 | 0.04 | 0.05 | 0.06 | 0.31 |

图17.5 掩码自注意力权重。此表使用在Wikipedia 2014和Gigaword 5上训练的GloVe 50d向量。与图15.4中的结果进行比较。

#### 17.4.2 交叉注意力

在神经机器翻译的早期，Bahdanau等人（2015）表明，编码器-解码器架构受益于解码器关注编码序列的所有位置。这正是解码器第二个图17.4中的注意力层，其输入包括记忆（即编码后的输入值），并与解码器第一注意力层的结果相结合。在此操作中，记忆提供键和值，即$K_{\text{enc}}$和$V_{\text{enc}}$，而解码器提供查询$Q_{\text{dec}}$：

$$\text{softmax}\left(\frac{Q_{\text{dec}} K_{\text{enc}}^{\top}}{\sqrt{d_k}}\right) V_{\text{enc}}.$$

该操作不再是自注意力，而是交叉注意力，因为它涉及源序列和目标序列。

在第二个多头注意力操作中，矩阵尺寸不同，这可能会令人困惑。让我们用单头注意力来详细说明计算过程，此时$d_k$被设置为嵌入的维度$d_{\text{model}}$。我们有三个矩阵，其中两个来自编码器且相同，$K_{\text{enc}} = V_{\text{enc}} = M$，一个来自解码器，$Q_{\text{dec}}$。我们检查它们的尺寸是否与矩阵乘法兼容：

-   一个包含$n$个词元或符号的源输入序列，例如$(H, e, l, l, o)$，产生一个大小为$n \times d_{\text{model}}$的编码器输出$M$；
-   一个包含$p$个词元的目标输入序列，例如$(<s>, B, o, n, j, o, u, r)$，产生一个大小为$p \times d_{\text{model}}$的矩阵。这也是经过掩码注意力层后$Q_{\text{enc}}$的大小。

暂且不考虑交叉注意力层输入的三个线性函数，我们有：

$$\text{CrossAttention}(Q, M) = \text{softmax}\left(\frac{Q_{\text{dec}} M^{\top}}{\sqrt{d_{\text{model}}}}\right) M.$$

乘积$Q_{\text{dec}} M^{\top}$的大小为$p \times n$，softmax函数不会改变其尺寸，将其与$M$相乘后，我们得到$p \times d_{\text{model}}$。这证实了解码器的目标输入序列长度（图17.4右下角）与Transformer输出序列长度（图右上角）是相同的：$p$个词元。

除了交叉注意力创建的连接外，Transformer还在输入、输出和解码器的最后一个线性层之间共享嵌入矩阵。

#### 17.4.3 评估翻译

Vaswani等人（2017）分别在3600万和450万的英法和英德句子对上训练了他们的Transformer。对于两者，他们都使用了子词分词，法语使用WordPiece，德语使用BPE。这使他们能够将词元数量分别限制在32,000和37,000。

他们使用双语评估替代（BLEU）算法（Papineni等人，2002）作为评估指标。BLEU将文本的机器翻译与相应的人工翻译进行比较。它使用一个测试集，其中每个句子由一个或多个人工翻译，并为每个句子计算一个分数，然后计算测试集上的平均分。最基本的分数是逐词比较。它对应于机器翻译中出现在人工翻译中的单词数量除以机器翻译句子中的总单词数。测试集上的最终分数范围从0到1。

Papineni等人指出，重复单词的序列，例如冠词，即使没有意义也可能获得高分。因此，他们修改了最初的算法，为每个单词设置了一个最大计数。这个最大计数是从人工翻译中计算得出的。

BLEU将逐词比较扩展到$n$元语法，使用机器翻译的$n$元语法与人工翻译匹配的计数，除以机器翻译句子中的$n$元语法总数。

当Vaswani等人（2017）发表论文时，他们报告了英法对41分和英德对26.4分的BLEU分数。这优于当时的最新技术水平。

### 17.5 编程：机器翻译

我们现在将用一个机器翻译程序来举例说明Transformer架构。我们将使用来自Tatoeba项目$^2$的法语和英语对齐句子语料库，该语料库来自Anki网站的精选版本。$^3$此外，我们将用字符序列替代Vaswani等人（2017）的子词输入，因为它简化了程序。

正如第15.12节中的编码器一样，PyTorch提供了现成的解码器组件，遵循图17.4右半部分的结构。它还有一个完整的Transformer类，包含编码器和解码器。我们首先描述这些类，然后将使用Transformer类来构建翻译模型。

#### 17.5.1 PyTorch TransformerDecoder类

解码器的编程方案与编码器相同。我们首先使用`TransformerDecoderLayer()`创建一个解码器层：

```
decoder_layer = nn.TransformerDecoderLayer(d_model,
                                        nhead,
                                        batch_first=True)
```

然后使用`nn.TransformerDecoder`创建一个由$N$个相同层组成的解码器堆栈：

```
decoder = nn.TransformerDecoder(decoder_layer, num_layers)
```

创建后，解码器对象的输入是一个目标和一个记忆。作为可选参数，我们通常添加一个上三角目标掩码`tgt_mask`以实现自回归模型，以及两个填充掩码，分别用于目标和记忆，即`tgt_key_padding_mask`和`memory_key_padding_mask`。它们从注意力机制中移除小批量中的填充词元，就像我们在第15.12节中对编码器所做的那样。

```
dec_output = decoder(
    target,
    memory,
    tgt_mask=U,
    tgt_key_padding_mask=tgt_padding,
    memory_key_padding_mask=mem_padding)
```

#### 17.5.2 PyTorch Transformer类

`nn.Transformer`类比解码器更容易使用。语句

```
transformer = nn.Transformer(batch_first=True)
```

创建一个具有默认参数的Transformer，这些参数与Vaswani等人的基础模型相同：

-   `d_model = 512`；
-   `nhead = 8`；
-   `num_encoder_layers`和`num_decoder_layers`设置为6；
-   `dim_feedforward = 2048`。

参见他们论文中的表3。

在`nn.Transformer`类内部，`__init__()`方法创建一个编码器和一个解码器。其`forward()`方法将它们应用于源、目标和目标掩码：

```
trans_output = transformer(source,
                          target,
                          tgt_mask=U)
```

其中编码器编码源并返回一个记忆，解码器解码这个记忆和目标。我们通过以下方式访问编码器和解码器对象：

```
>>> transformer.encoder
TransformerEncoder(
  (layers): ModuleList(
    (0-5): 6 x TransformerEncoderLayer(
      (self_attn): MultiheadAttention(
        ...
```

```
>>> transformer.decoder
TransformerDecoder(
  (layers): ModuleList(
    (0-5): 6 x TransformerDecoderLayer(
      (self_attn): MultiheadAttention(
        ...
```

Transformer具有与单独编码器或解码器相同的填充掩码参数。此外，`nn.Transformer`有一个静态方法来创建上三角掩码，我们在前面章节中将其表示为$U$：

```
nn.Transformer.generate_square_subsequent_mask(size)
```

#### 17.5.3 准备数据集

Tatoeba双语语料库$^4$由句子对组成，每个句子前都有一个句子标识符，例如：

16492 What are you doing? 4306545 Qu'est-ce que vous faites ?

我们下载它的Anki版本。$^5$这是一个仅限母语者撰写的句子子集。其格式略有不同，包含文本归属信息：

What are you doing? Qu'est-ce que vous faites ? CC-BY 2.0 (France) Attribution: tatoeba.org #16492 (CK) & #4306545 (gillux)

我们读取句子：

```
with open(data_path, 'r', encoding='utf-8') as f:
    lines = f.read().strip().split('\n')
```

并统计它们：

```
>>> len(lines)
229803
```

这已经是一个相当大的数字，我们将其限制在50,000对。我们创建两个列表，分别包含少于100个字符的源句子和目标句子：

```
max_len = 100
num_samples = 50000

def create_pairs(lines, max_len, num_samples, shuffle=True):
    src_seqs = []
    tgt_seqs = []
    if shuffle:
```

random.shuffle(lines)
for line in lines:
    src_seq, tgt_seq, _ = line.split('\t')
    if len(src_seq) <= max_len and len(tgt_seq) <= max_len:
        src_seqs.append(src_seq)
        tgt_seqs.append(tgt_seq)
return src_seqs[:num_samples], tgt_seqs[:num_samples]

```
tgt_seqs, src_seqs = create_pairs(lines, max_len, num_samples)
```

法语将作为源语言，英语作为目标语言。我们有：

```
>>> src_seqs[5]
'Je suis sans argent.'
>>> tgt_seqs[5]
"I haven't got any money."
```

现在我们可以将数据集按80/20的比例划分为训练集和验证集。我们计算训练/验证集的索引：

```
TRAIN_PERCENTAGE = 0.8
train_val = int(TRAIN_PERCENTAGE * num_samples)
```

并创建数据集：

```
train_src_seqs = src_seqs[:train_val]
train_tgt_seqs = tgt_seqs[:train_val]

val_src_seqs = src_seqs[train_val:]
val_tgt_seqs = tgt_seqs[train_val:]
```

这将产生40,000个训练样本和10,000个验证样本。

#### 17.5.4 符号索引

到目前为止，我们的数据由字符字符串组成。我们现在将它们转换为索引列表。这是我们已经做过几次的步骤。语言对将共享与Vaswani等人（2017）相同的词汇表。

我们首先从源语言和目标语言的训练集中收集字符，并提取字符集：

```
src_chars = set(''.join(train_src_seqs))
tgt_chars = set(''.join(train_tgt_seqs))
charset = sorted(
    list(set.union(src_chars,
                   tgt_chars)))
```

我们为填充和未知符号以及序列的开始和结束保留四个特殊标记：

```
special_tokens = ['<pad>', '<unk>', '<s>', '</s>']
```

我们将它们添加到字符集中，并构建索引到标记和标记到索引的字典：

```
charset = special_tokens + charset
idx2token = dict(enumerate(charset))
token2idx = {char: idx for idx, char in idx2token.items()}
```

我们现在有：

```
>>> idx2token
{0: '<pad>', 1: '<unk>', 2: '<s>', 3: '</s>', 4: ' ',
5: '!', 6: '"', 7: '$', ...}
```

总共110个符号。
我们现在有了将字符字符串列表转换为索引张量列表的数据结构：

```
def seqs2tensors(seqs, token2idx):
    tensors = []
    for seq in seqs:
        seq = ['<s>'] + list(seq) + ['</s>']
        tensors += torch.tensor([
            list(map(lambda x: token2idx.get(x, 1),
                     seq))])  # <unk> -> 1
    return tensors
```

以及反向转换：

```
def tensors2seqs(tensors, idx2token):
    seqs = []
    for tensor in tensors:
        tensor = list(tensor)
        seqs += [list(
            map(lambda x: idx2token.get(x.item(), '<unk>'),
                tensor))]
    return seqs
```

我们有：

```
>>> train_tgt_seqs[:2]
["I've always been very proud of you.",
 "I'm aware of the consequences."]
```

以及

```
>>> seqs2tensors(train_tgt_seqs[:2], token2idx)
[tensor([ 2, 36,  9, 75, 58,  4, 54, ...,  3]),
 tensor([ 2, 36,  9, 66,  4, 54, 76, ...,  3])]
```

#### 17.5.5 构建Transformer模型

图17.4中的数据输入始于源序列和目标序列的嵌入。我们已经在第15.10节实现了一个`Embedding`类，这里可以重用。Transformer本身是上一节中的PyTorch类，最后一层只是一个线性模块。我们从这些组件组合一个模型，使其封装所有需要拟合的参数。

- 在`__init__()`方法中，我们创建嵌入层、Transformer本身和最后的线性层。与Vaswani等人（2017）一样，我们共享嵌入权重；
- 在`__forward__()`方法中，我们嵌入源序列和目标序列；使用内置的Transformer方法创建目标自回归掩码；并将它们传递给Transformer。我们还传递填充掩码。

我们使用与`nn.Transformer()`类相同的默认值。大部分代码行是参数初始化：

```
class Translator(nn.Module):
    def __init__(self,
                 d_model=512,
                 nhead=8,
                 num_encoder_layers=6,
                 num_decoder_layers=6,
                 dim_feedforward=2048,  # 4 x d_model
                 dropout=0.1,
                 vocab_size=30000,
                 max_len=128):
        super().__init__()
        self.embedding = Embedding(vocab_size,
                                   d_model,
                                   max_len=max_len)
        self.transformer = nn.Transformer(
            d_model,
            nhead,
            num_encoder_layers,
            num_decoder_layers,
            dim_feedforward,
            dropout,
            batch_first=True)
        self.fc = nn.Linear(d_model, vocab_size)
        self.fc.weight = \
            self.embedding.input_embedding.weight

    def forward(self, src, tgt,
                src_padding, tgt_padding):
        src_embs = self.embedding(src)
        tgt_embs = self.embedding(tgt)
        tgt_mask = \
            nn.Transformer.generate_square_subsequent_mask(
                tgt.size(dim=1))
        x = self.transformer(
            src_embs,
            tgt_embs,
            tgt_mask=tgt_mask,
            src_key_padding_mask=src_padding,
            memory_key_padding_mask=src_padding,
            tgt_key_padding_mask=tgt_padding)
        return self.fc(x)
```

使用这个类，我们创建一个翻译器对象：

```
translator = Translator(vocab_size=len(idx2token))
```

我们现在可以将我们的Transformer应用于输入并检查其输出。我们首先分别格式化源字符和目标字符：我们选择一个包含32个样本的小批量，将两个字符字符串列表转换为两个张量列表，并填充它们以获得张量：

```
src_batch = pad_sequence(seqs2tensors(
    train_src_seqs[:32], token2idx),
    batch_first=True, padding_value=0)
tgt_batch = pad_sequence(seqs2tensors(
    train_tgt_seqs[:32], token2idx),
    batch_first=True, padding_value=0)
```

我们现在有两个张量，分别表示源序列和目标序列。
我们创建填充掩码，以便从注意力中移除填充符号：

```
src_padding_mask = (src_batch == 0)
tgt_padding_mask = (tgt_batch == 0).float()
```

最后，我们将翻译器对象应用于小批量：

```
>>> translator.eval()
>>> translator(src_batch, tgt_batch,
               src_padding_mask, tgt_padding_mask).size()
torch.Size([32, 64, 110])
```

结果是，我们有32个样本，每个样本长度为64个字符（这是我们这里小批量的最大长度），以及110个字符的logits（我们字符集的大小）。
我们甚至可以通过取最后一个轴上的最大值来提取预测，并使用以下方式将它们映射到字符：

```
>>> tensors2seqs(
        torch.argmax(
            translator(src_batch, tgt_batch,
                       src_padding_mask, tgt_padding_mask),
            dim=-1),
        idx2token)
```

[['H', 'm', 'm', '2', 'm', 'É', ...], ...]]。
这当然是无意义的，因为矩阵仍然具有随机值。

#### 17.5.6 配置模型和训练过程

在没有昂贵GPU的情况下训练模型可能需要大量时间。这里我们将使用较小的参数，这些参数不需要为我们的有限实验进行如此扩展。我们将$d_{\text{model}}$设置为512，$d_{\text{ff}}$设置为512，层数设置为3。我们在序列最大长度上加2，因为我们将用`<s>`和`</s>`符号填充它们：

```
translator = Translator(d_model=512,
                       nhead=8,
                       num_decoder_layers=3,
                       num_encoder_layers=3,
                       dim_feedforward=512,
                       vocab_size=len(token2idx),
                       max_len=max_len + 2)
```

Rush（2018）在他的教学实现*Annotated Transformer*中指出，参数初始化至关重要，但在原始论文中未记录。这对收敛有重大影响。他提出了一个我们在此遵循的初始化方法：

```
for p in translator.parameters():
    if p.requires_grad and p.dim() > 1:
        nn.init.xavier_uniform_(p)
```

Vaswani等人（2017）使用了具有可变学习率的Adam优化器。我们将其简化为使用恒定学习率，其余参数相同：

```
optimizer = torch.optim.Adam(
    translator.parameters(), lr=0.0001, betas=(0.9, 0.98),
    eps=1e-9)
```

我们也简化了他们的损失函数，使用交叉熵：

```
loss_fn = torch.nn.CrossEntropyLoss(ignore_index=0)
```

#### 17.5.7 数据集和数据加载器

在前面的章节中，我们使用内置的`TensorDataset`（`Dataset`的子类，PyTorch中数据集的通用表示）来存储数据集。这里我们的输入由张量对组成。这样的类不存在，我们必须创建它。根据PyTorch文档，要从`Dataset`派生一个类，我们必须实现三个方法：`__init__`、`__len__`和`__getitem__`，它们分别创建数据集对象、返回其长度以及从中提取一个项目。

在`__init__`中，我们以源序列和目标序列列表的形式传递数据集；在`__len__()`中，我们计算数据集的大小；在`__getitem__()`中，我们返回特定索引处的一对。为了创建一个批次，数据加载器会使用`__getitem__`的次数与批次中的样本数量相同。由于序列长度不同，我们添加一个`collate`函数，将源批次和目标批次转换为两个张量。

```
class PairDataset(Dataset):
    def __init__(self, src_seqs, tgt_seqs,
                 token2idx):
        self.src_seqs = src_seqs
```

self.tgt_seqs = tgt_seqs
self.token2idx = token2idx

def __len__(self):
    return len(self.src_seqs)

def __getitem__(self, idx):
    src_batch = seqs2tensors([self.src_seqs[idx]],
                            self.token2idx)
    tgt_batch = seqs2tensors([self.tgt_seqs[idx]],
                            self.token2idx)
    return src_batch[0], tgt_batch[0]

def collate(self, batch):
    src_batch, tgt_batch = list(zip(*batch))
    src_batch = pad_sequence(src_batch, batch_first=True,
                            padding_value=0)
    tgt_batch = pad_sequence(tgt_batch, batch_first=True,
                            padding_value=0)
    return src_batch, tgt_batch

通过这个类，我们创建一个`PairDataset`对象来存储这些配对。

train_dataset = PairDataset(train_src_seqs, train_tgt_seqs,
                           token2idx)

然后我们将其传递给将执行迭代的数据加载器：

train_dataloader = DataLoader(train_dataset, batch_size=32,
                             shuffle=True,
                             collate_fn=train_dataset.collate)

`collate_fn`参数指定了将样本整理成批次的函数。我们为验证集创建类似的对象：`val_dataset`和`val_dataloader`。

#### 17.5.8 训练模型

我们现在可以训练模型了。我们先编写一个评估函数，因为它相对简单一些。我们通过移除第一个字符`<s>`来构建目标输出，并通过移除最后一个字符来构建目标输入，以使目标序列具有相同的长度。我们创建填充掩码并应用模型。损失的计算与第14.8.1节中的类似。

def evaluate(model, loss_fn, dataloader):
    model.eval()
    with torch.no_grad():
        t_loss = 0
        t_correct, t_chars = 0, 0
        for src_batch, tgt_batch in dataloader:
            tgt_input = tgt_batch[:, :-1]
            tgt_output = tgt_batch[:, 1:]
            src_padding_mask = (src_batch == 0)
            tgt_padding_mask = (tgt_input == 0).float()
            tgt_output_pred = model(src_batch, tgt_input,
                                    src_padding_mask,
                                    tgt_padding_mask)

            loss = loss_fn(
                tgt_output_pred.reshape(
                    -1,
                    tgt_output_pred.size(dim=-1)),
                tgt_output.reshape(-1))
            n_chars = (tgt_output != 0).sum()
            t_chars += n_chars
            t_loss += loss.item() * n_chars
            char_pred = torch.argmax(tgt_output_pred, dim=-1)
            char_correct = torch.mul((char_pred == tgt_output),
                                     (tgt_output != 0)).sum()
            t_correct += char_correct.item()
        return t_loss / t_chars, t_correct / t_chars

训练函数在之前函数的基础上增加了梯度计算和更新。

def train(model, loss_fn, optimizer, dataloader):
    model.train()
    t_loss = 0
    t_correct, t_chars = 0, 0
    for src_batch, tgt_batch in tqdm(dataloader):
        tgt_input = tgt_batch[:, :-1]
        tgt_output = tgt_batch[:, 1:]
        src_padding_mask = (src_batch == 0)
        tgt_padding_mask = (tgt_input == 0).float()
        tgt_output_pred = model(src_batch, tgt_input,
                                src_padding_mask,
                                tgt_padding_mask)
        optimizer.zero_grad()
        loss = loss_fn(
            tgt_output_pred.reshape(
                -1,
                tgt_output_pred.size(dim=-1)),
            tgt_output.reshape(-1))
        loss.backward()
        optimizer.step()
        with torch.no_grad():
            n_chars = (tgt_output != 0).sum()
            t_chars += n_chars
            t_loss += loss.item() * n_chars
            char_pred = torch.argmax(tgt_output_pred, dim=-1)
            char_correct = torch.mul((char_pred == tgt_output),
                                     (tgt_output != 0)).sum()
            t_correct += char_correct.item()

    return t_loss / t_chars, t_correct / t_chars

![](img/39cfff310d50245d61f3d39d37c665c1_508_0.png)

图17.6 使用Tatoeba法英语料库训练的Transformer的训练曲线。10个周期内的损失和准确率

我们通过循环运行10个周期的训练：

history = {}
history['accuracy'] = []
history['loss'] = []
history['val_accuracy'] = []
history['val_loss'] = []

for epoch in range(EPOCHS):
    train_loss, train_acc = train(
        translator, loss_fn, optimizer, train_dataloader)
    history['loss'] += [train_loss]
    history['accuracy'] += [train_acc]
    val_loss, val_acc = evaluate(translator, loss_fn, val_dataloader)
    history['val_loss'] += [val_loss]
    history['val_accuracy'] += [val_acc]

图17.6展示了跨周期的训练曲线。它们表明模型仍在稳步改进，需要更多的周期来完全拟合。

#### 17.5.9 解码句子

既然我们已经训练了一个模型，我们就可以翻译一个序列了。我们首先嵌入源字符并将其编码到记忆中。然后，从`<s>`开始，我们嵌入当前目标字符并使用记忆对其进行解码。我们使用一个线性层应用于最后一个编码向量来预测下一个字符。我们选择概率最高的那个。由于解码器是自回归的，我们通过连接前一个输入和最后一个输出来形成下一个输入。

我们重复这个操作，总是选择最后一个字符概率最高的那个。这是一种类似于Rush (2018)提出的贪心解码。当我们遇到序列结束符`</s>`时，或者如Vaswani等人(2017)所述，当输出比输入长超过50个字符时，我们终止解码。

def greedy_decode(model, src_seq, max_len):
    src_embs = model.embedding(src_seq)
    memory = model.transformer.encoder(src_embs)
    tgt_seq = torch.LongTensor([2])  # <s>
    tgt_embs = model.embedding(tgt_seq)
    for i in range(max_len-1):
        tgt_mask = nn.Transformer.generate_square_subsequent_mask(
            tgt_embs.size(dim=0))
        tgt_output = model.transformer.decoder(tgt_embs,
                                               memory,
                                               tgt_mask)
        char_prob = model.fc(tgt_output[-1])
        next_char = torch.argmax(char_prob)
        tgt_seq = torch.cat(
            (tgt_seq,
             torch.unsqueeze(next_char, dim=0)), dim=0)
        tgt_embs = model.embedding(tgt_seq)
        if next_char.item() == 3:  # </s>
            break
    return tgt_seq[1:]

顶层的翻译函数只是将源字符串转换为张量并调用解码器，其中我们为目标设置了最大长度。我们从结果列表中清除序列结束符并将其转换为字符串：

def translate(model, src_sentence):
    model.eval()
    src = seqs2tensors([src_sentence], token2idx)[0]
    num_chars = src.size(dim=0)
    tgt_chars = greedy_decode(
        model, src, max_len=num_chars + 20)
    tgt_chars = tensors2seqs([tgt_chars], idx2token)[0]
    if tgt_chars[-1] == '</s>':
        tgt_chars = tgt_chars[:-1]
    tgt_str = ''.join(tgt_chars)
    return tgt_str

我们现在可以在一些示例上运行翻译器了。尽管远非完美，有时甚至完全错误，但对于这样一个仅使用字符的小模型来说，结果相当有前景：

>>> translate(translator, 'Bonjour !')
'Good day.'
>>> translate(translator, "Va-t'en !")
'Go away.'
>>> translate(translator, 'Attends-moi !')
'Wait me.'
>>> translate(translator, 'Viens à la maison ce soir')
'Come home at home tonight.'
>>> translate(translator, 'Viens manger !')
'Come any money.'

#### 17.5.10 提升性能

我们编写的程序仅仅是一个起点，我们可以通过一些修改来提升其性能。最好的方法是遵循Vaswani等人(2017)以及Rush (2018)在*The Annotated Transformer*笔记本⁶中的教学实现。我们在此概述几个选项：

1.  首先，我们可以增加训练数据量。例如，机器翻译研讨会（如WMT 2014）的数据集很容易获取，并且是该领域最受欢迎的数据集之一。它们也在论文中作为基准；⁷
2.  然后，我们应该用子词替换字符序列。我们可以使用BPE算法对文本进行分词，参见第13章*子词分割*和SentencePiece程序。⁸ Vaswani等人对英法配对使用了32,000个子词；
3.  Vaswani等人的优化器使用了可变学习率，他们从非常低的值开始，在所谓的预热阶段学习率随步数线性增加，然后随步数减少；
4.  Vaswani等人还通过平滑输出符号（字符或子词）获得了改进。当我们计算经典的交叉熵时，我们用单位向量（独热编码）对真实值进行编码。相反，对于给定的预测，平滑会缩小真实单位向量$\mathbf{e}_i$，并将剩余的概率质量分配给其他符号$\mathbf{e}_{j \neq i}$。新的真实分布是：

$$(1 - \epsilon)\mathbf{e}_i + \frac{\epsilon}{N_{\text{subwords}} - 1} \sum_{j=1, j \neq i}^{N_{\text{subwords}}} \mathbf{e}_j,$$

其中$\epsilon = 0.1$。我们使用第6.1.4节的KL散度来衡量真实分布和预测分布之间的损失。我们可以使用PyTorch的`nn.KLDivLoss()`来实现它。我们也可以将`nn.CrossEntropyLoss()`类的`label_smoothing`参数设置为0.1；
5.  在我们的实现中，我们使用了贪心解码。Vaswani等人(2017)使用了束搜索，他们解码了四个并发序列。在每个解码步骤，对于四个序列中的每一个（$<s>, x_1^b, x_2^b, \ldots, x_i^b$，其中$b$从1到4），束搜索考虑四个得分最高的下一个标记$x_{i+1}^b$。总共，我们有16个候选用于这四个序列。这算法为每个候选序列计算其结果序列的概率：

$P(x_{i+1}^{b}|<\text{s}>, x_{1}^{b}, x_{2}^{b}, \dots, x_{i}^{b}) \prod_{j=1}^{i} P(x_{j}^{b}|<\text{s}>, x_{1}^{b}, x_{2}^{b}, \dots, x_{j-1}^{b})$

对16个序列进行排序，并选择最优的四个继续处理。

6.  所有这些操作所需的计算能力将超过普通笔记本电脑的配置。GPU能提供显著的加速。PyTorch文档提供了关于如何将程序适配到GPU计算的教程。⁹

### 17.6 解码器

在第15章《自注意力与Transformer》和第16章《预训练编码器：BERT语言模型》介绍了编码器之后，本章的编码器-解码器架构中的独立解码器是第三种Transformer架构。实际上，这种解码器是一个带有掩码输入的编码器，因此我们可以通过自回归过程对其进行训练和运行，参见图17.7左侧。

其背后的原理是，如果编码器能够构建输入的语义表示，那么具有几乎相同结构的解码器也能做到这一点。那么，为什么不直接将输入馈送给编码器，然后让它以自回归的方式预测输出呢？Radford等人（2018）将此表述为最大化每个预测的乘积：

$\prod_{i=1}^{N} P(x_{i}|x_{1}, x_{2}, \dots, x_{i-1})$

例如，Radford等人（2019）提出使用如下序列来训练模型：

```
answer the question, document, question, answer
translate to french, english text, french text
```

以回答问题和翻译句子。在这两项任务中，我们都通过指定我们期望解码器做什么来辅助它：回答问题或翻译成法语。其余部分的数据与第16.8.3节BERT应用或第17.4节翻译中的数据类似。然后，给定如下任务：

```
answer the question, document, question
translate to french, english text
```

编码器将自回归地生成答案或法语文本。

⁹ 例如，参见关于机器翻译的 https://pytorch.org/tutorials/beginner/translation_transformer.html。

![](img/39cfff310d50245d61f3d39d37c665c1_512_0.png)

图17.7 带有后层归一化的Transformer解码器（左）和带有预归一化的Transformer解码器（右）

更正式地说，我们根据输入和任务预测输出：

$P(\text{output}|\text{input}, \text{task})$。

这个条件通常被称为**提示**，而输出则被称为**答案**或**补全**。

#### 17.6.1 解码器架构

如Touvron等人（2023a）所实现的，近期的解码器架构具有一些特殊之处。

1.  首先，归一化是在传递给注意力和前馈子层之前应用的（参见图17.7右侧）：

$X' = X + \text{MultiheadAttention}(\text{Norm}(X))$。

在第15.4节中，我们是在之后应用归一化的。

2.  其次，Norm函数是嵌入向量的单位归一化，并按嵌入维度$\sqrt{d_{\text{model}}}$进行缩放，即$\sqrt{d_{\text{model}}} \frac{\mathbf{x}_i}{\|\mathbf{x}_i\|}$（Zhang and Sennrich 2019）：

$$\text{RMSNorm}(x_{i,1}, x_{i,2}, \ldots, x_{i,d_{\text{model}}}) = \sqrt{\frac{d_{\text{model}}}{\sum_{j=1}^{d_{\text{model}}} x_{i,j}^2}} \cdot (x_{i,1}, x_{i,2}, \ldots, x_{i,d_{\text{model}}}),$$
$$= \frac{\sqrt{d_{\text{model}}}}{\|\mathbf{x}_i\|} \cdot \mathbf{x}_i.$$

这种归一化比第15.4节中的更快，因为输入只是被重新缩放。

3.  所有的ReLU激活函数$\max(0, x)$都被SwiGLU函数（Shazeer 2020）所取代。该函数使用定义为以下形式的Swish函数：

$$\text{Swish}_{\beta}(x) = x\sigma(\beta x),$$

其中$\sigma$是逻辑函数。该激活函数将Swish应用于输入的线性变换$\mathbf{x}W + \mathbf{b}$，并计算其与另一个线性变换$\mathbf{x}V + \mathbf{c}$的哈达玛积：

$$\text{Swish}_{\beta}(\mathbf{x}W + \mathbf{b}) \odot (\mathbf{x}V + \mathbf{c}).$$

ReLU将所有负数置零，是非线性的。SwiGLU是连续的，不会将小的负值置零。Shazeer（2020）表明，使用后者函数的Transformer在GLUE基准测试上获得了更好的结果。

4.  Touvron等人（2023a）用旋转位置嵌入（RoPE）（Su et al. 2024）取代了绝对位置编码。使用带状矩阵，我们通过对初始位置编码中的坐标对应用旋转来获得它们。这种技术使注意力机制能够告知两个词元它们的相对位置。

除了这些特性之外，编码器还包含大量技术细节，累积起来会产生重大差异。我们参考Touvron等人（2023a）、Touvron等人（2023b）和Jiang等人（2023）了解一些最新的细节。

#### 17.6.2 训练过程

与BERT编码器一样，解码器首先在原始语料库上进行预训练。这些语料库现在规模庞大，代表了文本网络的重要部分，包括维基百科和CommonCrawl，${}^{10}$来自arXiv的科学论文，${}^{11}$以及来自GitHub的编程语言代码。互联网包含许多重复

${}^{10}$ https://commoncrawl.org/.
${}^{11}$ https://arxiv.org/.

和低质量的内容。Wenzek等人（2020）描述了一种使用哈希码和语言模型来识别它们的技术。经过去重和清理后，一些预训练语料库现在已超过2万亿个词元。

到目前为止，我们还没有指定编码器的架构参数及其数量。作为一般原则，编码器的规模必须与文本信息的数量相匹配。当前的模型，如Llama，具有32到80层编码层，$d_{\text{model}}$值范围从4096到8192，32到64个注意力头，模型参数数量从70亿到700亿不等。一旦模型创建完成，拟合其参数的预训练过程就遵循监督自回归语言模型的过程，并根据前面的词元预测下一个词元。

一旦我们有了预训练模型，就必须使其适应我们希望它完成的不同任务。第一种可能性是在一组示例上对其进行微调，正如我们在BERT（第16.8节）中看到的那样。微调数据集由提示及其补全的配对组成。给定一个配对作为输入，模型使用监督自回归技术进行微调，就像在预训练步骤中一样。调整模型参数，使其预测正确的补全。关于公开的指令配对数据集，Longpre等人（2023）描述了包含超过1500万个示例的Flan Collection。该数据集是多语言的，作者将任务分为1800个不同的类别，如翻译、总结或解释。

解码器模型是自回归的。这意味着，给定一个输入，无论它是什么，它们都开始生成一个序列，如第10.8节所述。一个惊人的特性是，它们通常仅凭其预训练参数就能输出合理的答案。除了微调之外，第二种技术就是利用这种被称为零样本的特性。这可以通过一个示例（单样本）或几个示例（少样本）来补充，以在称为提示工程的过程中进一步引导答案。对于所有这些设置，指令、示例和提示都作为输入给出，模型生成答案。Brown等人（2020）给出了翻译的示例，我们在图17.8中复现了这些示例。

为什么这如此有效尚未完全理解；这可能是由于存储在矩阵中的海量知识。尽管如此，提示工程并非

**图17.8** 少样本学习。引自Brown等人（2020）

| **零样本** | |
| :--- | :--- |
| *任务描述* | 将英语翻译成法语： |
| *提示* | cheese $\Rightarrow$ |
| **单样本** | |
| *任务描述* | 将英语翻译成法语： |
| *示例* | sea otter $\Rightarrow$ loutre de mer |
| *提示* | cheese $\Rightarrow$ |
| **少样本** | |
| *任务描述* | 将英语翻译成法语： |
| *示例* | sea otter $\Rightarrow$ loutre de mer |
| *示例* | peppermint $\Rightarrow$ menthe poivrée |
| *示例* | plush giraffe $\Rightarrow$ girafe en peluche |
| *提示* | cheese $\Rightarrow$ |

这并非总是轻而易举，可能需要用户进行几次迭代才能从机器中获得所需的结果。

### 17.7 进一步发展

在最后一章中，我们介绍了Transformer和Transformer解码器架构。这些系统使自然语言处理在机器翻译、问答或文本生成方面取得了重大进展。它们之所以吸引人，是因为它们可以在不改变或很少改变架构的情况下扩展规模，并消化海量知识。因此，这引发了一场追求巨型化的竞赛，大型公司开始在庞大的语料库上训练Transformer，需要巨大的计算资源。不幸的是，到目前为止，这种发展超出了我们大多数人的能力范围。

幸运的是，许多模型的作者现在会发布他们的参数以及训练程序。这激发了该领域令人难以置信的活动和创造力，因为任何人都可以重用这些模型（有时是在意想不到的应用中），微调参数，优化其表示，甚至找到以更低的成本从头重新创建它们的方法。新的模型和基准测试任务以惊人的速度出现，在这样一个快速发展的领域，很难写出一个确定的结论。未来尚未书写，为了避免过时，我们能做的最好的事情就是参与其中，并尝试塑造它。

## 参考文献

Abadi, M., Barham, P., Chen, J., Chen, Z., Davis, A., Dean, J., Devin, M., Ghemawat, S., Irving, G., Isard, M., Kudlur, M., Levenberg, J., Monga, R., Moore, S., Murray, D. G., Steiner, B., Tucker, P., Vasudevan, V., Warden, P., et al. (2016). Tensorflow: A system for large-scale machine learning. In *Proceedings of the 12th USENIX Conference on Operating Systems Design and Implementation, OSDI'16, Berkeley* (pp. 265–283). USENIX Association.

Abeillé, A., & Clément, L. (2003). Annotation morpho-syntaxique. Les mots simples – Les mots composés. Corpus Le Monde. Technical report, LLF, Université Paris 7, Paris.

Abeillé, A., Clément, L., & Toussenel, F. (2003). Building a treebank for French. In A. Abeillé (Ed.), *Treebanks: Building and using parsed corpora. Text, speech and language technology* (chap. 10, vol. 20, pp. 165–187). Kluwer Academic.

Allauzen, C., Riley, M., Schalkwyk, J., Skut, W., & Mohri, M. (2007). OpenFst: A general and efficient weighted finite-state transducer library. In J. Holub & J. Žd'árek (Eds.), *Implementation and Application of Automata. 12th International Conference on Implementation and Application of Automata, CIAA 2007, Prague, July 2007. Revised Selected Papers. Lecture notes in computer science* (vol. 4783, pp. 11–23). Springer.

Antworth, E. L. (1994). Morphological parsing with a unification-based word grammar. In *North Texas Natural Language Processing Workshop*, University of Texas at Arlington.

Antworth, E. L. (1995). *User's guide to PC-KIMMO, Version 2*. Summer Institute of Linguistics, Dallas.

Apache OpenNLP Development Community. (2012). *Apache OpenNLP developer documentation*. The Apache Software Foundation, 1.5.2 edition.

Ba, J. L., Kiros, J. R., & Hinton, G. E. (2016). Layer normalization. http://arxiv.org/abs/1607.06450.

Baeza-Yates, R., & Ribeiro-Neto, B. (2011). *Modern information retrieval: The concepts and technology behind search* (2nd edn.). Addison-Wesley.

Bahdanau, D., Cho, K., & Bengio, Y. (2015). Neural machine translation by jointly learning to align and translate. In Y. Bengio & Y. LeCun (Eds.), *3rd International Conference on Learning Representations, ICLR 2015, San Diego, CA, USA, May 7–9, 2015, Conference Track Proceedings*.

Beesley, K. R., & Karttunen, L. (2003). *Finite state morphology*. CSLI Publications.

Beltrami, E. (1873). Sulle funzioni bilineari. *Giornale di Matematiche, 11*, 98–106.

Bentivogli, L., Clark, P., Dagan, I., & Giampiccolo, D. (2009). The sixth pascal recognizing textual entailment challenge. In *Text Analysis Conference*.

Bentley, J., Knuth, D., & McIlroy, D. (1986). Programming pearls. *Communications of the ACM, 6*(29), 471–483.

Benzécri, F., & Morfin, M. (1981). *Introduction à l'analyse des correspondances et à la classification automatique* (vol. 3, pp. 73–135). Dunod.

Benzécri, J.-P. (1973a). *L'Analyse des données: la taxinomie* (vol. I). Dunod.

Benzécri, J.-P. (1973b). *L'Analyse des données: l'analyse des correspondances* (vol. II). Dunod.

Benzécri, J.-P. (1981a). *Analyse statistique des données linguistiques* (vol. 3, pp. 3–45). Dunod.

Benzécri, J.-P. (Ed.). (1981b). *Pratique de l'analyse des données: Linguistique et lexicologie* (vol. 3). Dunod.

Berkson, J. (1944). Application of the logistic function to bio-assay. *Journal of the American Statistical Association, 39*(227), 357–365.

Bird, S., Klein, E., & Loper, E. (2009). *Natural Language Processing with Python*. O'Reilly Media.

Björkelund, A., Bohnet, B., Hafell, L., & Nugues, P. (2010). A high-performance syntactic and semantic dependency parser. In *Coling 2010: Demonstration volume* (pp. 33–36). Coling 2010 Organizing Committee.

Bohbot, H., Frontini, F., Luxardo, G., Khemakhem, M., & Romary, L. (2018). Presenting the nénufar project: A diachronic digital edition of the petit larousse illustré. In *GLOBALEX 2018-Globalex Workshop at LREC2018* (pp. 1–6).

Bojanowski, P., Grave, E., Joulin, A., & Mikolov, T. (2017). Enriching word vectors with subword information. *Transactions of the Association for Computational Linguistics, 5*, 135–146.

Boscovich, R. J. (1770). *Voyage astronomique et géographique dans l'État de l'Église*. N. M. Tilliard.

Bourne, S. R. (1982). *The unix system*. International computer science series. Addison-Wesley.

Brants, T., Popat, A. C., Xu, P., Och, F. J., & Dean, J. (2007). Large language models in machine translation. In *Proceedings of the 2007 Joint Conference on Empirical Methods in Natural Language Processing and Computational Natural Language Learning, Prague* (pp. 858–867).

Breiman, L., Friedman, J. H., Olshen, R. A., & Stone, C. J. (1984). *Classification and regression trees*. Wadsworth.

Brill, E. (1995). Transformation-based error-driven learning and natural language processing: A case study in part-of-speech tagging. *Computational Linguistics, 21*(4), 543–565.

Brin, S., & Page, L. (1998). The anatomy of a large-scale hypertextual web search engine. *Computer Networks, 30*(1–7), 107–117. Proceedings of WWW7.

Brown, P. F., Della Pietra, S. A., Della Pietra, V. J., & Mercer, R. L. (1993). The mathematics of statistical machine translation: Parameter estimation. *Computational Linguistics, 19*(2), 263–311.

Brown, T., Mann, B., Ryder, N., Subbiah, M., Kaplan, J. D., Dhariwal, P., Neelakantan, A., Shyam, P., Sastry, G., Askell, A., Agarwal, S., Herbert-Voss, A., Krueger, G., Henighan, T., Child, R., Ramesh, A., Ziegler, D., Wu, J., Winter, C., Hesse, C., Chen, M., Sigler, E., Litwin, M., Gray, S., Chess, B., Clark, J., Berner, C., McCandlish, S., Radford, A., Sutskever, I., & Amodei, D. (2020). Language models are few-shot learners. In H. Larochelle, M. Ranzato, R. Hadsell, M. Balcan, & H. Lin (Eds.), *Advances in neural information processing systems* (vol. 33, pp. 1877–1901). Curran Associates.

Bullinaria, J. A., & Levy, J. P. (2007). Extracting semantic representations from word co-occurrence statistics: A computational study. *Behavior Research Methods, 3*(39), 510–526.

Busa, R. (1974). *Index Thomisticus: Sancti Thomae Aquinatis operum omnium indices et concordantiae in quibus verborum omnium et singularum formae et lemmata cum suis frequentiis et contextibus variis modis referuntur*. Frommann-Holzboog.

Busa, R. (1996). *Thomae Aquinatis Opera omnia cum hypertextibus in CD-ROM*. Editoria Elettronica Editel.

Busa, R. (2009). From punched cards to treebanks: 60 years of computational linguistics. In *Website of the Eighth International Workshop on Treebanks and Linguistic Theories*.

Candito, M., Crabbé, B., Denis, P., & Guérin, F. (2009). Analyse syntaxique du français: des constituants aux dépendances. In *Actes de la 16ème conférence sur le Traitement Automatique des Langues Naturelles TALN 2009, Senlis*.

Cauchy, A. (1847). Méthode générale pour la résolution des systèmes d'équations simultanées. *Comptes rendus hebdomadaires des séances de l'Académie des sciences, 25*, 536–538.

## 参考文献

Cer, D., Diab, M., Agirre, E., Lopez-Gazpio, I., & Specia, L. (2017). SemEval-2017任务1：面向多语言和跨语言的语义文本相似性评估。收录于*第11届语义评估国际研讨会论文集 (SemEval-2017)* (第1–14页)。计算语言学协会。

Charniak, E. (1993). *统计语言学习*。麻省理工学院出版社。

Chen, S. F., & Goodman, J. (1998). 语言建模平滑技术的实证研究。技术报告TR-10-98，哈佛大学，剑桥。

Chollet, F. (2021). *Python深度学习*（第2版）。Manning出版社。

Chrupala, G. (2006). 简单的数据驱动上下文敏感词形还原。收录于*SEPLN会议论文集，萨拉戈萨*。

Church, K. W., & Hanks, P. (1990). 词关联规范、互信息与词典学。*计算语言学，16*(1)，22–29。

Church, K. W., & Mercer, R. L. (1993). 使用大型语料库的计算语言学专刊导言。*计算语言学，19*(1)，1–24。

Cooper, D. (1999). 语料库：使用Perl的KWIC索引。CORPORA邮件列表存档，索引讨论串。

Crystal, D. (1997). *剑桥语言百科全书*（第2版）。剑桥大学出版社。

d'Arc, S. J. (编). (1970). *圣经索引，新约*。Éditions du Cerf – Descleés De Brouwer出版社。

de la Briandais, R. (1959). 使用可变长度键的文件搜索。收录于*西部联合计算机会议论文集* (第295–298页)。AFIPS。

de Marneffe, M.-C., Manning, C. D., Nivre, J., & Zeman, D. (2021). 通用依存关系。*计算语言学，47*(2)，255–308。

Deerwester, S., Dumais, S. T., Furnas, G. W., Landauer, T. K., & Harshman, R. (1990). 基于潜在语义分析的索引。*美国信息科学学会杂志，41*(6)，391–407。

Dermatas, E., & Kokkinakis, G. K. (1995). 自然语言文本的自动随机标注。*计算语言学，21*(2)，137–163。

Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2019). BERT：用于语言理解的深度双向Transformer预训练。收录于*2019年北美计算语言学协会会议论文集：人类语言技术，第1卷（长文与短文）* (第4171–4186页)。计算语言学协会。

Dolan, W. B., & Brockett, C. (2005). 自动构建句子释义语料库。收录于*第三届释义国际研讨会论文集 (IWP2005)*。

Dozat, T. (2016). 将Nesterov动量融入Adam。收录于*第4届国际学习表征会议论文集* (第1–4页)。

Ducrot, O., & Schaeffer, J.-M. (编). (1995). *语言科学新百科词典*。Éditions du Seuil出版社。

Dumais, S. T. (1991). 改进从外部源检索信息的方法。*行为研究方法、仪器与计算机，23*(2)，229–236。

Dunning, T. (1993). 惊奇与巧合统计的精确方法。*计算语言学，19*(1)，61–74。

Déjean, H. (1998). 作为从无标注语料库中发现结构必要概念的语素。收录于*语言处理新方法与计算自然语言学习联合会议论文集* (第295–298页)。麦考瑞大学。

Eckart, C., & Young, G. (1936). 用低秩矩阵逼近一个矩阵。*心理测量学，1*(3)，211–218。

Elman, J. L. (1990). 在时间中发现结构。*认知科学，14*(2)，179–211。

Estoup, J.-B. (1912). *速记法：为系统习得速度而选编的文本集*（第3版）。速记学院。

Fano, R. M. (1961). *信息传输：通信的统计理论*。麻省理工学院出版社。

Ferrucci, D. A. (2012). “这就是Watson”导言。*IBM研究与发展杂志*，56(3.4)，1:1–1:15。

Francis, W. N., & Kucera, H. (1982). *英语用法频率分析*。Houghton Mifflin出版社。

Franz, A., & Brants, T. (2006). 我们所有的n-gram都属于你。检索于2013年11月7日，来自 https://googleresearch.blogspot.se/2006/08/all-our-n-gram-are-belong-to-you.html

Fredholm, I. (1903). 论一类泛函方程。*数学学报*，27，365–390。

Friedl, J. E. F. (2006). *精通正则表达式*（第3版）。O’Reilly出版社。

Friedman, J. H. (2001). 贪心函数逼近：梯度提升机。*统计年鉴*，29，1189–1232。

Gage, P. (1994). 一种新的数据压缩算法。*C用户杂志*，12(2)，23–38。

Gale, W. A., & Church, K. W. (1993). 一个用于对齐双语语料库中句子的程序。*计算语言学*，19(1)，75–102。

Galton, F. (1886). 遗传身高的回归趋中现象。*人类学研究所杂志*，15，246–263。

Good, I. J. (1953). 物种的种群频率与种群参数估计。*生物计量学*，40(16)，237–264。

Goodfellow, I., Bengio, Y., & Courville, A. (2016). *深度学习*。麻省理工学院出版社。

Google (2019). BERT中的WordPieceTokenizer。检索于2023年2月5日，来自 https://github.com/google-research/bert/blob/master/tokenization.py#L300-L359

Goyvaerts, J., & Levithan, S. (2012). *正则表达式 cookbook*（第2版）。O’Reilly Media出版社。

Grefenstette, G., & Tapanainen, P. (1994). 什么是词，什么是句子？分词问题。MLTT技术报告4，Xerox。

Grus, J. (2019). *从零开始的数据科学：Python第一性原理*（第2版）。O’Reilly Media出版社。

Guilbaud, A. (2017). ENCCRE，《百科全书》的协作与批判性数字版。收录于*狄德罗与百科全书研究* (第5–22页)。

Guillaume, B., de Marneffe, M.-C., & Perrier, G. (2019). 通用依存关系法语语料库的转换与改进。*语言自动处理*，60(2)，71–95。

Guo, P. (2014). Python现已成为美国顶尖大学最受欢迎的入门教学语言。检索于2015年11月23日，来自 https://cacm.acm.org/blogs/blog-cacm/176450-python-is-now-the-most-popular-introductory-teaching-language-at-top-us-universities/fulltext

Guthrie, R. (2023). Bi-LSTM条件随机场讨论。https://pytorch.org/tutorials/beginner/nlp/advanced_tutorial.html

Hall, M., Frank, E., Holmes, G., Pfahringer, B., Reutemann, P., & Witten, I. H. (2009). WEKA数据挖掘软件：更新。*SIGKDD探索*，11(1)，10–18。

Hastie, T., Tibshirani, R., & Friedman, J. (2009). *统计学习基础：数据挖掘、推断与预测*（第2版）。Springer出版社。

He, K., Zhang, X., Ren, S., & Sun, J. (2016). 用于图像识别的深度残差学习。收录于*2016年IEEE计算机视觉与模式识别会议 (CVPR)* (第770–778页)。IEEE计算机学会。

Heafield, K. (2011). KenLM：更快更小的语言模型查询。收录于*第六届统计机器翻译研讨会论文集* (第187–197页)。计算语言学协会。

Hinton, G. (2012). RMSProp：用近期梯度的运行平均值除以梯度。*Coursera：机器学习神经网络*，4，26–31。

Ho, T. K. (1995). 随机决策森林。收录于*第三届国际文档分析与识别会议论文集*（第1卷，第278–282页）。IEEE。

Hochreiter, S., & Schmidhuber, J. (1997). 长短期记忆。*神经计算*，9(8)，1735–1780。

Hoerl, A. E. (1962). 岭分析在回归问题中的应用。*化学工程进展*，58(3)，54–59。

Hopcroft, J. E., Motwani, R., & Ullman, J. D. (2007). *自动机理论、语言和计算导论*（第3版）。Addison-Wesley出版社。

Hornby, A. S. (编). (1974). *牛津高阶英语学习词典*（第3版）。牛津大学出版社。

Huang, J., Gao, J., Miao, J., Li, X., Wang, K., & Behr, F. (2010). 探索网络规模语言模型用于搜索查询处理。收录于*第19届国际万维网会议论文集* (第451–460页)。罗利。

Ide, N., & Véronis, J. (1995). *文本编码倡议：背景与语境*。Kluwer学术出版社。

Imbs, P., & Quemada, B. (编), (1971–1994). *法语宝库。19与20世纪法语词典 (1789–1960)*（16卷）。Éditions du CNRS后由Gallimard出版。

ISO/IEC. (2016). *信息技术 – 文档描述与处理语言 – Office Open XML文件格式*（卷ISO/IEC 29500-1:2016(E)）。ISO/IEC。

Iyer, S., Dandekar, N., & Csernai, K. (2017). 首个Quora数据集发布：问题对。[https://quoradata.quora.com/First-Quora-Dataset-Release-Question-Pairs](https://quoradata.quora.com/First-Quora-Dataset-Release-Question-Pairs)

James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *统计学习导论：R语言应用*（第2版）。Springer出版社。

Jelinek, F. (1990). 用于语音识别的自组织语言建模。收录于 A. Waibel & K.-F. Lee (编), *语音识别读本*。Morgan Kaufmann出版社。转载自IBM报告，1985年。

Jelinek, F. (1997). *语音识别的统计方法*。麻省理工学院出版社。

Jelinek, F., & Mercer, R. L. (1980). 从稀疏数据中插值估计马尔可夫源参数。收录于 E. S. Gelsema & L. N. Kanal (编), *实践中的模式识别* (第38–397页)。North-Holland出版社。

Jiang, A. Q., Sablayrolles, A., Mensch, A., Bamford, C., Chaplot, D. S., de las Casas, D., Bressand, F., Lengyel, G., Lample, G., Saulnier, L., Lavaud, L. R., Lachaux, M.-A., Stock, P., Scao, T. L., Lavril, T., Wang, T., Lacroix, T., & Sayed, W. E. (2023). Mistral 7b。[https://doi.org/10.48550/arXiv.2310.06825](https://doi.org/10.48550/arXiv.2310.06825)。

Johnson, J., Douze, M., & Jégou, H. (2019). 使用GPU进行十亿级相似性搜索。*IEEE大数据汇刊*，7(3)，535–547。

Jordan, C. (1874). 论双线性型。*纯粹与应用数学杂志，第二辑*，19，35–54。

Jurafsky, D., & Martin, J. H. (2008). *语音与语言处理：自然语言处理、计算语言学与语音识别导论*（第2版）。Pearson教育出版社。

Kaeding, F. W. (1897). *德语频率词典*。编者自出版。

Kaplan, R. M., & Kay, M. (1994). 音系规则系统的正则模型。*计算语言学*，20(3)，331–378。

Karpathy, A. (2022). mingpt。[https://github.com/karpathy/minGPT/blob/master/mingpt/bpe.py](https://github.com/karpathy/minGPT/blob/master/mingpt/bpe.py)

Karttunen, L. (1983). KIMMO：一个通用形态处理器。*德克萨斯语言论坛*，22，163–186。

Karttunen, L., Kaplan, R. M., & Zaenen, A. (1992). 带组合的双层形态学。收录于*第15届计算语言学会议论文集，COLING-92*（第1卷，第141–148页）。南特。

Katz, S. M. (1987). 从稀疏数据估计语音识别器语言模型组件的概率。*IEEE声学、语音与信号处理汇刊*，35(3)，400–401。

Kernighan, M. D., Church, K. W., & Gale, W. A. (1990). 基于噪声信道模型的拼写纠正程序。收录于*提交给第13届国际计算语言学会议 (COLING-90) 的论文*，赫尔辛基（第II卷，第205–210页）。

Kingma, D. P., & Ba, J. (2014). Adam：一种随机优化方法。arXiv:1412.6980。

Kiraz, G. A. (2001). *计算非线性形态学：侧重于闪米特语言。自然语言处理研究*。剑桥大学出版社。

## 参考文献

Kiss, T., & Strunk, J. (2006). 无监督多语言句子边界检测。*计算语言学*，32(4)，485–525。

Klang, M. (2023). 使用MD5进行哈希。个人通信。

Kleene, S. C. (1956). 神经网络和有限自动机中的事件表示。载于 C. E. Shannon & J. McCarthy (编)，*自动机研究* (第3–42页)。普林斯顿大学出版社。

Knuth, D. E. (1986). *TeXbook*。Addison-Wesley出版社。

Kong, Q., Siauw, T., & Bayen, A. (2020). *Python编程与数值方法：工程师和科学家指南*。Academic Press出版社。

Kornai, A. (编). (1999). *语言的扩展有限状态模型。自然语言处理研究*。剑桥大学出版社。

Koskenniemi, K. (1983). 两级形态学：一个用于单词识别和生成的通用计算模型。技术报告11，赫尔辛基大学普通语言学系。

Kudo, T. (2017). SentencePiece。检索于2023年6月2日，来自 https://github.com/google/sentencepiece

Kudo, T. (2018). 子词正则化：使用多个子词候选改进神经网络翻译模型。载于 *第56届计算语言学协会年会论文集（第1卷：长文）* (第66–75页)。计算语言学协会。

Kudo, T., & Richardson, J. (2018). SentencePiece：一个简单且与语言无关的子词分词器和反分词器，用于神经文本处理。载于 *2018年自然语言处理实证方法会议论文集：系统演示* (第66–71页)。计算语言学协会。

Kudoh, T., & Matsumoto, Y. (2000). 使用支持向量学习进行组块识别。载于 *CoNLL-2000和LLL-2000会议论文集，里斯本* (第142–144页)。

Kullback, S., & Leibler, R. A. (1951). 论信息与充分性。*数理统计年鉴*，22(1)，79–86。

Lafferty, J., McCallum, A., & Pereira, F. (2001). 条件随机场：用于序列数据分割和标注的概率模型。载于 *第十八届国际机器学习会议论文集 (ICML-01)* (第282–289页)。Morgan Kaufmann出版社。

Lallot, J. (编). (1998). *Denys le Thrace的语法* (第2版)。CNRS出版社，语言科学丛书。希腊文文本，由Jean Lallot译成法文。

Lample, G., Ballesteros, M., Subramanian, S., Kawakami, K., & Dyer, C. (2016). 用于命名实体识别的神经架构。载于 K. Knight, A. Nenkova, & O. Rambow (编)，*2016年北美计算语言学协会会议论文集：人类语言技术* (第260–270页)。计算语言学协会。

Laplace, P. (1820). *概率的解析理论* (第3版)。Courcier出版社。

Le Cun, Y. (1987). *连接主义学习模型*。博士论文，巴黎第六大学。

Legendre, A.-M. (1805). *确定彗星轨道的新方法*。Firmin Didot出版社。

Lewis, D. D., Yang, Y., Rose, T. G., & Li, F. (2004). RCV1：一个用于文本分类研究的新基准集合。*机器学习研究杂志*，5，361–397。

Lin, T., Wang, Y., Liu, X., & Qiu, X. (2022). Transformer综述。*AI Open*，3，111–132。

Liu, Y., Ott, M., Goyal, N., Du, J., Joshi, M., Chen, D., Levy, O., Lewis, M., Zettlemoyer, L., & Stoyanov, V. (2019). Roberta：一个鲁棒优化的BERT预训练方法。http://arxiv.org/abs/1907.11692。

Longpre, S., Hou, L., Vu, T., Webson, A., Chung, H. W., Tay, Y., Zhou, D., Le, Q. V., Zoph, B., Wei, J., 等. (2023). Flan集合：为有效指令调优设计数据和方法。arXiv:2301.13688。

Lutz, M. (2013). *学习Python* (第5版)。O'Reilly Media出版社。

Maas, A. L., Daly, R. E., Pham, P. T., Huang, D., Ng, A. Y., & Potts, C. (2011). 学习用于情感分析的词向量。载于 *第49届计算语言学协会年会论文集：人类语言技术* (第142–150页)。计算语言学协会。

Manning, C. D., Raghavan, P., & Schütze, H. (2008). *信息检索导论*。剑桥大学出版社。

Manning, C. D., & Schütze, H. (1999). *统计自然语言处理基础*。MIT出版社。

Marcus, M., Marcinkiewicz, M. A., & Santorini, B. (1993). 构建一个大型英语标注语料库：宾夕法尼亚树库。*计算语言学*，19(2)，313–330。

Matthes, E. (2019). *Python速成课：基于项目的编程入门* (第2版)。No Starch Press出版社。

Mauldin, M. L., & Leavitt, J. R. R. (1994). 机器翻译中心的网络代理相关研究。载于 *ACM SIG网络信息发现与检索会议论文集*。McLean。

McKinney, W. (2010). Python中用于统计计算的数据结构。载于 S. van der Walt & J. Millman (编)，*第九届Python科学会议论文集* (第56–61页)。

McKinney, W. (2022). *Python数据分析：使用pandas、NumPy和Jupyter进行数据整理* (第3版)。O’Reilly Media出版社。

McMahon, J. G., & Smith, F. J. (1996). 使用自动生成的单词层次结构改进统计语言模型性能。*计算语言学*，22(2)，217–247。

Merialdo, B. (1994). 使用概率模型标注英语文本。*计算语言学*，20(2)，155–171。

Mikheev, A. (2002). 句号、大写单词等。*计算语言学*，28(3)，289–318。

Mikolov, T., Chen, K., Corrado, G., & Dean, J. (2013a). 向量空间中单词表示的有效估计。载于 *第一届国际学习表示会议 (ICLR2013)，研讨会论文集*。

Mikolov, T., Sutskever, I., Chen, K., Corrado, G. S., & Dean, J. (2013b). 单词和短语的分布式表示及其组合性。载于 C. J. C. Burges, L. Bottou, M. Welling, Z. Ghahramani, & K. Q. Weinberger (编)，*神经信息处理系统进展* (第26卷，第3111–3119页)。Curran Associates出版社。

Mohri, M., Pereira, F. C. N., & Riley, M. (1998). 加权有限状态转录机库的合理设计。载于 D. Wood, & S. Yu (编)，*自动机实现。第二届自动机实现国际研讨会，WIA '97，安大略省伦敦，1997年9月。修订论文。计算机科学讲义* (第1436卷，第144–158页)。Springer出版社。

Mohri, M., Pereira, F. C. N., & Riley, M. (2000). 加权有限状态转录机库的设计原则。*理论计算机科学*，231(1)，17–32。

Monachini, M., & Calzolari, N. (1996). 词典和语料库中编码的形态句法现象概要与比较：一个通用提案及其在欧洲语言中的应用。技术报告，意大利国家研究委员会计算语言学研究所，比萨。EAGLES文件 EAG–CLWG–MORPHSYN/R。

Moore, E. H. (1920). 论一般代数矩阵的逆，摘要。*美国数学学会通报*，26，394–395。

Murphy, K. P. (2022). *概率机器学习：导论*。MIT出版社。

Ney, H., Essen, U., & Kneser, R. (1994). 论随机语言建模中概率依赖关系的结构化。*计算机语音与语言*，8(1)，1–38。

Nivre, J., Agić, Ž., Ahrenberg, L., Antonsen, L., Aranzabe, M. J., Asahara, M., Ateyah, L., Attia, M., Atutxa, A., Augustinus, L., Badmaeva, E., Ballesteros, M., Banerjee, E., Bank, S., Barbu Mititelu, V., Bauer, J., Bengoetxea, K., Bhat, R. A., Bick, 等. (2017). 通用依赖关系2.1。LINDAT/CLARIN数字图书馆，位于查理大学数学与物理学院形式与应用语言学研究所 (UFAL)。

Norvig, P. (2007). 如何编写拼写纠正器。检索于2015年11月30日，来自 https://norvig.com/spell-correct.html

Norvig, P. (2009). 自然语言语料库数据。载于 *美丽数据：优雅数据解决方案背后的故事* (第219–242页)。O’Reilly Media出版社。

Oliphant, T. E. (2015). *NumPy指南* (第2版)。CreateSpace Independent Publishing Platform出版社。

## 参考文献

奥威尔, G. (1949). *一九八四*. 塞克与沃伯格出版社.

帕尔默, H. E. (1933). *英语搭配第二次临时报告，提交给第十届英语教师年会，由英语教学研究所赞助*. 英语教学研究所.

帕洛马尔, M., 奇维特, M., 迪亚斯, A., 莫雷诺, L., 比斯巴尔, E., 阿兰扎贝, M., 阿赫诺, A., 马蒂, M. A., & 纳瓦罗, B. (2004). 3LB：为加泰罗尼亚语、巴斯克语和西班牙语构建句法-语义树数据库. 载于 *第XX届西班牙自然处理学会会议 (SEPLN)*, 巴塞罗那 (第 81–88 页).

帕皮内里, K., 鲁科斯, S., 沃德, T., & 朱, W.-J. (2002). Bleu：一种自动评估机器翻译的方法. 载于 *第40届计算语言学协会年会论文集*, 费城 (第 311–318 页).

帕斯克, A., 格罗斯, S., 马萨, F., 勒雷, A., 布拉德伯里, J., 查南, G., 基林, T., 林, Z., 吉梅尔辛, N., 安蒂加, L., 德梅松, A., 科普夫, A., 杨, E., 德维托, Z., 雷森, M., 泰贾尼, A., 奇拉姆库尔蒂, S., 施泰纳, B., 方, L., 白, J., & 辛塔拉, S. (2019). Pytorch：一种命令式风格的高性能深度学习库. 载于 *神经信息处理系统进展* (第32卷, 第 8024–8035 页). 柯伦联合出版社.

佩德雷戈萨, F., 瓦罗科, G., 格拉姆福特, A., 米歇尔, V., 蒂里翁, B., 格里塞尔, O., 布隆代尔, M., 普雷滕霍费尔, P., 韦斯, R., 杜布尔, V., 范德普拉斯, J., 帕索斯, A., 库尔纳波, D., 布吕歇尔, M., 佩罗, M., & 杜谢内, É. (2011). Scikit-learn：Python中的机器学习. *机器学习研究杂志*, 12, 2825–2830.

彭宁顿, J., 索彻, R., & 曼宁, C. (2014). Glove：词表示的全局向量. 载于 *2014年经验方法在自然语言处理会议论文集 (EMNLP)* (第 1532–1543 页). 计算语言学协会.

佩雷努, G., & 德卡尔梅斯, M. (1987). BDlex：口语和书面法语的词汇数据与知识库. 载于 *欧洲语音技术会议* (第 393–396 页).

彼得罗夫, S., 达斯, D., & 麦克唐纳, R. (2012). 一个通用的词性标注集. 载于 *第八届语言资源与评估国际会议论文集 (LREC 2012)*, 伊斯坦布尔 (第 2089–2096 页).

彼得鲁舍维奇, M. (1973). Estoup-Zipf定律的历史：文献. *数学与人文科学*, 44, 41–56.

普罗克特, P. (编). (1978). *朗文当代英语词典*. 朗文出版社.

钱, N. (1999). 论梯度下降学习算法中的动量项. *神经网络*, 12(1), 145–151.

昆兰, J. R. (1986). 决策树的归纳. *机器学习*, 1(1), 81–106.

昆兰, J. R. (1993). *C4.5：机器学习程序*. 摩根考夫曼出版社.

拉德福德, A., 纳拉辛汉, K., 萨利曼斯, T., & 苏茨克弗, I. (2018). 通过生成式预训练改进语言理解.

拉德福德, A., 吴, J., 蔡尔德, R., 卢安, D., 阿莫代, D., & 苏茨克弗, I. (2019). 语言模型是无监督的多任务学习者. *OpenAI 博客*.

拉杰普卡, P., 贾, R., & 梁, P. (2018). 知道你不知道什么：SQuAD中无法回答的问题. 载于 I. 古雷维奇 & Y. 宫尾 (编), *第56届计算语言学协会年会论文集 (第2卷：短文)* (第 784–789 页). 计算语言学协会.

拉杰普卡, P., 张, J., 洛佩列夫, K., & 梁, P. (2016). SQuAD：用于机器文本理解的10万多个问题. 载于 J. 苏, K. 杜赫, & X. 卡雷拉斯 (编), *2016年经验方法在自然语言处理会议论文集* (第 2383–2392 页). 计算语言学协会.

拉姆肖, L. A., & 马库斯, M. P. (1995). 使用基于转换的学习进行文本分块. 载于 D. 亚罗夫斯基 & K. 丘奇 (编), *第三届超大语料库研讨会论文集*, 剑桥 (第 82–94 页).

拉斯卡, S., 刘, H. Y., & 米尔贾利利, V. (2022). *使用PyTorch和Scikit-learn的机器学习*. Packt出版社.

拉特纳帕克希, A. (1996). 用于词性标注的最大熵模型. 载于 E. 布里尔 & K. 丘奇 (编), *经验方法在自然语言处理会议论文集, 费城* (第 133–142 页).

雷, E. T. (2003). *学习XML* (第2版). O’Reilly出版社.

赖默斯, N., & 古雷维奇, I. (2019). Sentence-BERT：使用孪生BERT网络的句子嵌入. 载于 K. 井上, J. 蒋, V. 吴, & X. 万 (编), *2019年经验方法在自然语言处理会议暨第九届自然语言处理国际联合会议论文集 (EMNLP-IJCNLP)* (第 3982–3992 页). 计算语言学协会, 香港.

任, X., 周, P., 孟, X., 黄, X., 王, Y., 王, W., 李, P., 张, X., 波多尔斯基, A., 阿尔希诺夫, G., 布特, A., 皮翁特科夫斯卡娅, I., 韦, J., 蒋, X., 苏, T., 刘, Q., & 姚, J. (2023). Pangu-Σ：迈向具有稀疏异构计算的万亿参数语言模型. https://doi.org/10.48550/arXiv.2303.10845.

雷纳, J. C. (1998). *主题分割：算法与应用*. 博士论文, 宾夕法尼亚大学, 费城.

雷纳, J. C., & 拉特纳帕克希, A. (1997). 一种识别句子边界的最大熵方法. 载于 *第五届应用自然语言处理会议论文集, 华盛顿* (第 16–19 页).

里奇, G. D., 拉塞尔, G. J., 布莱克, A. W., & 普尔曼, S. G. (1992). *计算形态学：英语词汇的实用机制*. MIT出版社.

罗什, E., & 沙贝斯, Y. (1995). 使用有限状态转换器进行确定性词性标注. *计算语言学, 21*(2), 227–253.

罗什, E., & 沙贝斯, Y. (编). (1997). *有限状态语言处理*. MIT出版社.

罗森布拉特, F. (1958). 感知器：一种用于大脑信息存储和组织的概率模型. *心理学评论, 65*(6), 386–408.

劳斯, R. H., & 劳斯, M. A. (1974). 圣经的词语一致性索引. *多明我修会档案, 44*, 5–30.

鲁德, S. (2017). 梯度下降优化算法概述. http://arxiv.org/abs/1609.04747.

拉什, A. (2018). 带注释的Transformer. 载于 E. L. 朴, M. 萩原, D. 米拉耶夫斯, & L. 谭 (编), *NLP开源软件研讨会论文集 (NLP-OSS)* (第 52–60 页). 计算语言学协会.

萨尔顿, G. (1988). *自动文本处理：计算机对信息的转换、分析和检索*. 艾迪生-韦斯利出版社.

萨尔顿, G., & 巴克利, C. (1987). 自动文本检索中的术语加权方法. 技术报告 TR87-881, 计算机科学系, 康奈尔大学, 伊萨卡.

桑, V., 德比, L., 肖蒙, J., & 沃尔夫, T. (2019). DistilBERT，BERT的蒸馏版本：更小、更快、更便宜、更轻量. 载于 *第五届神经信息处理系统能源高效机器学习与认知计算研讨会 @ NeurIPS 2019*.

萨波尔塔, G. (2011). *概率、数据分析与统计* (第3版). 泰克尼普出版社.

舒斯特, M., & 中岛, K. (2012). 日语和韩语语音搜索. 载于 *2012年IEEE国际声学、语音和信号处理会议 (ICASSP), 京都* (第 5149–5152 页).

森里奇, R., 哈多, B., & 伯奇, A. (2016). 使用子词单元进行罕见词的神经机器翻译. 载于 *第54届计算语言学协会年会论文集 (第1卷：长文)* (第 1715–1725 页). 计算语言学协会.

香农, C. E. (1948). 通信的数学理论. *贝尔系统技术杂志, 27*, 398–403, 623–656.

邵, Y., 哈德迈尔, C., & 尼夫雷, J. (2018). 通用词分割：实现与解释. *计算语言学协会汇刊, 6*, 421–435.

沙泽尔, N. (2020). Glu变体改进Transformer. https://arxiv.org/abs/2002.05202.

西尔维拉, N., 多扎特, T., 德马尔内夫, M.-C., 鲍曼, S., 康纳, M., 鲍尔, J., & 曼宁, C. D. (2014). 一个英语的金标准依存关系语料库. 载于 *第九届语言资源与评估国际会议论文集 (LREC-2014)*.

西蒙尼, R. (2007). *语言学基础* (第10版). 拉策出版社.

辛克莱, J. (编). (1987). *柯林斯COBUILD英语词典*. 柯林斯出版社.

索彻, R., 佩雷利金, A., 吴, J., 庄, J., 曼宁, C. D., 吴, A., & 波茨, C. (2013). 用于情感树库语义组合的递归深度模型. 载于 *2013年经验方法在自然语言处理会议论文集* (第 1631–1642 页). 计算语言学协会.

斯帕克·琼斯, K. (1972). 术语特异性的统计解释及其在检索中的应用. *文献学杂志*, *28*(1), 11–21.

斯普劳特, R. (1992). *形态学与计算*. MIT出版社.

史蒂文斯, E., 安蒂加, L., & 维曼, T. (2020). *使用PyTorch的深度学习*. Manning出版社.

斯特鲁贝尔, E., 甘尼什, A., & 麦卡勒姆, A. (2019). NLP中深度学习的能源与政策考量. 载于 A. 科霍宁, D. 特劳姆, & L. 马克斯 (编), *第57届计算语言学协会年会论文集* (第 3645–3650 页). 计算语言学协会.

苏, J., 卢, Y., 潘, S., 穆尔塔达, A., 温, B., & 刘, Y. (2024). Roformer：具有旋转位置嵌入的增强型Transformer. https://doi.org/10.1016/j.neucom.2023.127063.

萨伊茨, D. B. (1957). 虚拟变量在回归方程中的应用. *美国统计协会杂志*, *52*(280), 548–551.

萨顿, C., & 麦卡勒姆, A. (2011). 条件随机场导论. *机器学习基础与趋势*, *4*(4), 267–373.

泰勒, W. L. (1953). “完形填空程序”：一种测量可读性的新工具. *新闻学季刊*, *30*, 415–433.

TEI联盟, e. (2023). TEI P5：电子文本编码与交换指南. 检索于2023年9月29日，来自 https://www.tei-c.org/Guidelines/P5/.

Unicode联盟. (2012). *Unicode标准，版本6.1 – 核心规范*. Unicode联盟, 山景城.

Unicode联盟. (2022). *Unicode标准，版本15.0 – 核心规范*. Unicode联盟, 山景城.

汤普森, K. (1968). 正则表达式搜索算法. *ACM通讯*, *11*(6), 419–422.

童金桑, E. F. (2002). CoNLL-2002共享任务介绍：语言无关的命名实体识别. 载于 *CoNLL-2002论文集*, 台北 (第 155–158 页).

童金桑, E. F., & 布赫霍尔茨, S. (2000). CoNLL-2000共享任务介绍：分块. 载于 *CoNLL-2000和LLL-2000论文集*, 里斯本 (第 127–132 页).

童金桑, E. F., & 德米尔德, F. (2003). CoNLL-2003共享任务介绍：语言无关的命名实体识别. 载于 *CoNLL-2003论文集*, 埃德蒙顿 (第 142–147 页).

童金桑, E. F., & 芬斯特拉, J. (1999). 表示文本块. 载于 *第九届ACL欧洲分会会议*, 卑尔根 (第 173–179 页).

图夫龙, H., 拉夫里尔, T., 伊扎卡尔, G., 马丁内, X., 拉希, M.-A., 拉克鲁瓦, T., 罗齐埃, B., 戈亚尔, N., 汉布罗, E., 阿扎尔, F., 罗德里格斯, A., 茹兰, A., 格拉夫, E., & 朗普尔, G. (2023a). Llama：开放且高效的基础语言模型. arxiv:2302.13971.

图夫龙, H., 马丁, L., 斯通, K., 阿尔伯特, P., 阿尔马海里, A., 巴巴伊, Y., 巴什利科夫, N., 巴特拉, S., 巴尔加瓦, P., 博萨莱, S., 比克尔, D., 布莱歇, L., 费雷尔, C. C., 陈, M., 库库鲁尔, G., 埃西奥布, D., 费尔南德斯, J., 傅, J., 傅, W., 等. (2023b). Llama 2：开放基础模型和微调聊天模型. https://doi.org/10.48550/arXiv.2307.09288.

通斯托尔, L., 冯韦拉, L., & 沃尔夫, T. (2022). *使用Transformer的自然语言处理，修订版*. O’Reilly媒体.

## 参考文献

实现。第四届国际自动机实现研讨会，WIA’99，德国波茨坦，1999年7月，修订论文集。计算机科学讲义（第2214卷，第122–139页）。Springer。

van Rossum, G., Warsaw, B., & Coghlan, N. (2013). PEP 0008 – Python代码风格指南。检索于2015年11月23日，来自 https://www.python.org/dev/peps/pep-0008/

Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, L., & Polosukhin, I. (2017). Attention is all you need. 载于 I. Guyon, U. V. Luxburg, S. Bengio, H. Wallach, R. Fergus, S. Vishwanathan, & R. Garnett (编), *神经信息处理系统进展*（第30卷）。Curran Associates。

Vergne, J. (1999). *Étude et modélisation de la syntaxe des langues à l’aide de l’ordinateur. Analyse syntaxique automatique non combinatoire. Synthèse et résultats*. 博士论文，卡昂大学。

Verhulst, P.-F. (1838). Notice sur la loi que la population poursuit dans son accroissement. *数学与物理通信, 10*, 113–121。

Verhulst, P.-F. (1845). Recherches mathématiques sur la loi d’accroissement de la population. *比利时皇家科学与文学学院新论文集, 18*, 1–42。

Viterbi, A. J. (1967). Error bounds for convolutional codes and an asymptotically optimum decoding algorithm. *IEEE信息论汇刊, 13*(2), 260–267。

Voutilainen, A., & Järvinen, T. (1995). Specifying a shallow grammatical representation for parsing purposes. 载于 *第七届欧洲ACL会议论文集，都柏林*（第210–214页）。

Wall, L., Christiansen, T., & Orwant, J. (2000). *Programming Perl*（第3版）。O’Reilly。

Wang, A., Singh, A., Michael, J., Hill, F., Levy, O., & Bowman, S. (2018). GLUE: A multi-task benchmark and analysis platform for natural language understanding. 载于 *2018年EMNLP研讨会BlackboxNLP论文集：分析与解释自然语言处理神经网络*（第353–355页）。计算语言学协会。

Wang, K., Thrasher, C., Viegas, E., Li, X., & Hsu, B. (2010). An overview of Microsoft web n-gram corpus and applications. 载于 *NAACL HLT 2010论文集：演示会议，洛杉矶*（第45–48页）。

Wang, W., Zhang, L. S., Zinsmaier, A. K., Patterson, G., Leptich, E. J., & Tatiana A. Yatskievych, S. L. S., Gibboni, R., Pace, E., Luo, H., Zhang, J., Yang, S., & Bao, S. (2019). Neuroinflammation mediates noise-induced synaptic imbalance and tinnitus in rodent models. *PLoS Biology, 17*, e3000307。

Warstadt, A., Singh, A., & Bowman, S. R. (2018). Neural network acceptability judgments. arXiv:1805.12471。

Wenzek, G., Lachaux, M.-A., Conneau, A., Chaudhary, V., Guzmán, F., Joulin, A., & Grave, E. (2020). CCNet: Extracting high quality monolingual datasets from web crawl data. 载于 N. Calzolari, F. Béchet, P. Blache, K. Choukri, C. Cieri, T. Declerck, S. Goggi, H. Isahara, B. Maegaard, J. Mariani, H. Mazo, A. Moreno, J. Odijk, & S. Piperidis (编), *第十二届语言资源与评估会议论文集*（第4003–4012页）。欧洲语言资源协会。

Whistler, K., & Scherer, M. (2023). Unicode collation algorithm. Unicode技术标准10，Unicode联盟。

Williams, A., Nangia, N., & Bowman, S. (2018). A broad-coverage challenge corpus for sentence understanding through inference. 载于 *2018年北美计算语言学协会会议论文集：人类语言技术，第1卷（长文）*（第1112–1122页）。计算语言学协会。

Witten, I. H., & Frank, E. (2005). *Data Mining: Practical machine learning tools and techniques*（第2版）。Morgan Kaufmann。

Wolf, T., Debut, L., Sanh, V., Chaumond, J., Delangue, C., Moi, A., Cistac, P., Rault, T., Louf, R., Funtowicz, M., Davison, J., Shleifer, S., von Platen, P., Ma, C., Jernite, Y., Plu, J., Xu, C., Le Scao, T., Gugger, S., Drame, M., Lhoest, Q., & Rush, A. (2020). Transformers: State-of-the-art natural language processing. 载于 *2020年自然语言处理实证方法会议论文集：系统演示*（第38–45页）。计算语言学协会。

Wu, Y., Schuster, M., Chen, Z., Le, Q. V., Norouzi, M., Macherey, W., Krikun, M., Cao, Y., Gao, Q., Macherey, K., Klingner, J., Shah, A., Johnson, M., Liu, X., Kaiser, L., Gouws, S., Kato, Y., Kudo, T., Kazawa, 等. (2016). Google's neural machine translation system: Bridging the gap between human and machine translation. CoRR, abs/1609.08144。

Yu, H.-F., Ho, C.-H., Juan, Y.-C., & Lin, C.-J. (2013). LibShortText: A library for short-text classification and analysis. 检索于2013年11月1日，来自 https://www.csie.ntu.edu.tw/~cjlin/libshorttext

Zampolli, A. (2003). Past and on-going trends in computational linguistics. *ELRA通讯*, 8(3–4), 6–16。

Zaragoza, H., Craswell, N., Taylor, M., Saria, S., & Robertson, S. (2004). Microsoft Cambridge at TREC-13: Web and HARD tracks. 载于 *TREC-2004论文集，盖瑟斯堡*。

Zhang, B., & Sennrich, R. (2019). Root mean square layer normalization. 载于 *神经信息处理系统进展，温哥华*（第32卷）。

## 索引

A
- Abadi, M., 208
- Abeillé, A., 334, 335
- 激活函数, 199
- Adam, 186
- 形容词, 326
- 副词, 326
- Aelius Donatus, 325
- 对齐, 474
- Allauzen, C., 83
- 语素变体, 342
- 歧义, 4, 345
- 美国信息交换标准代码 (ASCII), 85
- 标注语料库, 48
- 标注方案, 85
- Antworth, E.L., 346, 347
- 近似字符串匹配, 77
- Ars grammatica, 325
- 注意力, 426
- 属性, 150
- 属性域, 150
- 助动词, 326

B
- 回退, 267
- 反向传播, 201
- Baeza-Yates, R., 244, 251
- 词袋模型, 246
- Bahdanau, D., 480
- Ba, J., 186
- Ba, J.L., 435
- 英语语料库, 277, 278
- 基线, 382, 383
- 基本多语言平面, 88
- 批量梯度下降, 170
- Baudot, É., 86
- BDLex, 338
- Beesley, K.R., 348, 353
- Beltrami, E., 287
- Bentivogli, L., 461
- Bentley, J., 242
- Benzécri, F., 294
- Benzécri, J.-P., 294, 322
- Berkson, J., 180, 192
- 圣经研究, 50
- 双向编码器表示转换器 (BERT), 449
- 双元语法, 254
- 双语评估替代方法 (BLEU), 482
- 二元交叉熵, 183
- BIOES方案, 414
- BIO方案, 413
- Bird, S., 8
- Björkelund, A., 353
- Bohbot, H., 339
- Bojanowski, P., 322
- 玻尔兹曼分布, 221
- Boscovich, R.J., 165
- Bourne, S.R., 242
- 牛耕式转行书写法, 229
- 分支因子, 272
- Brants, T., 267, 270
- Breiman, L., 158
- Brill标注器, 415
- Brill, E., 422, 423
- Brin, S., 248
- 广播, 127
- Brockett, C., 461
- Brown, P.E., 473, 476
- Brown, T., 498
- Buchholz, S., 414, 415
- Buckley, C., 248
- Bullinaria, J.A., 299
- Busa, R., 82, 83
- 字节顺序标记, 94
- 字节对编码 (BPE), 357, 379

C
- Calmès, M. de, 338
- Calzolari, N., 329, 330
- 加拿大议会辩论记录, 473
- Candito, M., 334
- Car, D., 461
- 分类与回归树, 158
- 分类交叉熵, 220
- Cauchy, A., 168
- 连续词袋模型, 304
- 链式法则, 256
- 字符类, 63
- 字符范围, 63
- Charniak, E., 382
- Chen, S.F., 283
- Chollet, F., 208, 275
- Chrupała, G., 353
- 组块标注方案, 414
- 组块分析, 409
- Church, K.W., 50, 51, 253, 276, 475
- Clément, L., 334, 335
- 封闭类, 326
- 封闭词汇表, 259
- 闭包算子, 60
- 完形填空测试, 305, 450
- 代码, 141
- 搭配, 276
- Common Crawl, 82
- 组合, 342
- 复合, 342
- 连接形态学, 341
- 语料索引, 49, 74, 82
- 条件随机场, 417
- 混淆矩阵, 385
- 连词, 326
- CoNLL格式, 333
- CoNLL读取器, 334
- Cooper, D., 75
- 系动词, 328
- 语料库, 47
- 语料库, 47
- 语料库平衡, 48
- 对应分析, 294
- Crampon, A., 50
- 交叉注意力, 480
- 交叉熵, 148, 271
- 交叉困惑度, 149
- 交叉验证, 158, 258
- Crystal, D., 48

D
- 决策树, 149
- 解码器, 425, 473, 495
- 装饰器, 38
- Deerwester, S., 293, 294
- Déjean, H., 355
- de la Briandais, R., 339
- de Marneffe, M.-C., 49, 334
- De Meulder, F., 415, 416
- 派生, 342
- Dermatas, E., 329
- 限定词, 326
- 确定性自动机, 54
- 开发集, 158, 258
- Devlin, J., 446, 449, 451, 453, 455, 460, 461, 463, 464, 469
- 词典, 339
- 降维, 286
- Dionysius Thrax, 325, 353
- 折扣, 263
- 双及物, 328
- DocBook, 104
- 文档字符串, 41
- 文档分类, 249
- 文档索引, 243
- 文档排序, 248
- 文档检索, 243
- 文档类型定义 (DTD), 103
- Dolan, W.B., 461
- Dozat, T., 186
- 丢弃法, 405
- Ducrot, O., 353
- Dumais, S.T., 293
- Dunning, T., 278, 283

E
- Eckart, C., 287
- 编辑操作, 77
- Elman, J.L., 398
- 嵌入, 395
- 编码器, 425
- 编码器-解码器, 473, 476
- 编码, 85
- 英语网络树库 (EWT), 334, 391
- 熵, 141, 142
- 熵率, 271

## 索引

515

-   纪元，170
-   转义字符，61
-   Estoup, J.-B.，83
-   欧洲语言资源协会（ELRA），48
-   欧洲议会会议记录，473
-   分类系统评估，193
-   期望最大化，371
-   可扩展超文本标记语言（XHTML），104
-   可扩展标记语言（XML），86

-   谷歌翻译，3
-   约翰福音，50
-   Goyvaerts, J.，83
-   GPT-2，362，363
-   梯度上升，182
-   梯度提升，159
-   梯度下降，167
-   语法检查器，2
-   语法特征，326，327
-   语法语素，340
-   Grefenstette, G.，237，238
-   Grep，83
-   组标注，411
-   组标注方案，414
-   Grus, J.，196
-   Guilbaud, A.，339
-   Guillaume, B.，385
-   Guo, P.，9
-   Gurevych, I.，465
-   Guthrie, R.，421

## F

-   Faiss，252
-   误报率，195
-   Fano, R.，299
-   Fano, R.M.，276
-   特征，326
-   特征向量，176
-   前馈神经网络，197
-   Ferrucci, D.A.，3
-   有限状态自动机，52
-   有限状态转换器，349
-   Flaubert, G.，142，143，149
-   F值，195
-   Frank, E.，160
-   FranText，82
-   Franz, A.，270
-   Fredholm, I.，172
-   Friedl, J.E.F.，83
-   Friedman, J.H.，159
-   FST组合，352
-   FST求逆，352
-   FST操作，352
-   函数式编程，43

## H

-   哈达玛积，127
-   Hall, M.，160
-   Hanks, P.，276
-   调和平均数，195
-   哈希技巧，317
-   Hastie, T.，196
-   Hazel, P.，83
-   Heafield, K.，283
-   赫维赛德函数，178
-   He, K.，435
-   Hinton, G.，186
-   Hochreiter, S.，406
-   Hoerl, A.E.，172
-   Hopcroft, J.E.，54，56，59，83
-   Hornby, A.S.，337
-   Ho, T.K.，159
-   Huang, J.，270
-   霍夫曼编码，145，148
-   霍夫曼编码，144
-   霍夫曼树，144
-   Hugging Face，377，447
-   圣希尔的于格，50
-   雨果，V.，148
-   超平面，176

## G

-   Gage, P.，355，357，363
-   Gale, W.A.，475
-   Galton, F.，196
-   通用语言理解评估（GLUE），460
-   生成器，32
-   创世记，48
-   Gerdemann, D.，83，353
-   GloVe，300，395，427
-   金标准，49
-   Goodfellow, I.，196，228
-   Good, I.J.，263
-   Goodman, J.，283
-   Good-Turing估计，263，264
-   谷歌，248

## I

-   IBM Watson，3
-   ID3，152，159
-   Ide, N.，329，330
-   Imbs, P.，82

516

-   IMDB语料库，249
-   索引，251
-   决策树归纳，152
-   屈折变化，342
-   信息检索，2，243，251
-   信息论，141
-   交互式语音应答，3
-   标注者间一致性，49
-   国际Unicode组件（ICU），99
-   网络爬虫，243
-   非及物，328
-   逆文档频率，248
-   倒排索引，244
-   IOB方案，411，414
-   IPython，45
-   ISO-8859-1，87
-   ISO-8859-15，87
-   迭代器，32
-   Iyer, S.，100，461

-   Kokkinakis, G.K.，329
-   Kong, Q.，46
-   Kornai, A.，353
-   Koskenniemi, K.，347
-   库布里克, S.，1
-   Kudo, T.，355，369，376，379，423
-   KL散度，148
-   Kullback, S.，148

## L

-   Lafferty, J.，417
-   Lallot, J.，353
-   Lambda表达式，43
-   Lample, G.，420，421
-   语言检测，313
-   语言模型，253
-   黑石，229
-   拉普拉斯法则，261
-   拉普拉斯, P.-S.，261
-   潜在语义索引，294
-   拉丁1字符集，87
-   拉丁9字符集，87
-   惰性匹配，62
-   学习率，169
-   最小绝对偏差（LAD），165
-   最小二乘法，164
-   留一法交叉验证，159
-   Leavitt, J.R.R.，248
-   Le Cun, Y.，203
-   勒让德, A.-M.，164
-   Leibler, R.A.，148
-   词元，344
-   词元化，344
-   字母树，339
-   Levithan, S.，83
-   Levy, J.P.，299
-   Lewis, D.D.，249
-   词汇语素，340
-   词典，337
-   似然比，278
-   线性分类，173
-   线性插值，266
-   线性回归，161，163
-   线性可分性，176
-   语言数据联盟（LDC），48，82
-   系动词，328
-   Lin, T.，447
-   Llama，497
-   区域设置，95
-   逻辑曲线，180
-   逻辑损失，183
-   逻辑回归，161，178，180，235，388
-   Logit，181，215

## J

-   Järvinen, T.，381
-   雅可比矩阵，204
-   James, G.，196，228
-   Jelinek, F.，254，266
-   危险边缘，3
-   Jiang, A.Q.，497
-   Johnson, J.，252
-   Jordan, C.，287
-   Jurafsky, D.，283

## K

-   Kaeding, F.W.，83
-   Kaplan, R.M.，352
-   Karpathy, A.，379
-   Karttunen, L.，347，348，353
-   Katz回退，268
-   Katz, S.M.，264，267，268
-   Kay, M.，352
-   KenLM，283
-   Keras，208，228
-   Kernighan, M.D.，78
-   钦定版圣经，50
-   Kingma, D.P.，186
-   Kiraz, G.A.，353
-   Kiss, T.，238
-   Klang, M.，318
-   Kleene, S.C.，83
-   克林闭包，60
-   Kneser-Ney平滑，269
-   Knuth, D.E.，103

518

-   对数似然，182
-   对数似然比，281
-   对数损失，183
-   Log-sum-exp技巧，215
-   最长匹配，61
-   长短期记忆（LSTM），406
-   Lonpre, S.，498
-   前瞻，76
-   后顾，76
-   损失函数，164，165
-   路德圣经，50
-   Lutz, M.，46

-   多项式分类，178
-   多项式逻辑回归，192
-   Murphy, K.P.，196，228
-   互信息，276，280，299

## N

-   NAdam，186
-   Nakajima, K.，355，364
-   命名实体识别，409
-   自然语言工具包（NLTK），8，251，283
-   否定字符类，63
-   负对数似然（NLL），183，258，370
-   神经网络，178，197
-   Ney, H.，269
-   n-gram，254
-   一九八四，148，149，239，243，256，258，260，264
-   Nivre, J.，236
-   非确定性自动机，54
-   不可打印位置，65
-   不可打印符号，65
-   规范化形式兼容性分解（NFKD），91
-   Norvig, P.，79，283
-   非线性可分，176
-   巴黎圣母院，148
-   名词，326
-   名词短语，409
-   名词组，409
-   零假设，277
-   NumPy，111

## M

-   Maas, A.L.，249，465
-   机器学习，141，161，197
-   机器学习库，156
-   机器学习技术，150
-   机器翻译，3
-   宏平均，195
-   Manning, C.D.，159，244，251，283
-   Marcus, M.，236，238，411，423
-   标记语言，48，103
-   Martin, J.H.，283
-   松本行弘，423
-   Matthes, E.，46
-   Mauldin, M.L.，248
-   最大似然估计（MLE），256
-   McCallum, A.，417，418，423
-   McKinney, W.，102，109
-   McMahon, J.G.，4
-   记忆函数，38
-   记忆化，38
-   Mercer, R.L.，50，51，253，266，277
-   Merialdo, B.，382
-   字符类中的元字符，63
-   Mikheev, A.，238
-   Mikolov, T.，304，306，310–313，322
-   小批量，170
-   最小编辑距离，80
-   Mistral，497
-   模型，5
-   情态动词，326
-   Mohri, M.，83，353
-   动量，186
-   Monachini, M.，329，330
-   语气，328
-   Moore, E.H.，172
-   Morfin, M.，294
-   语素变体，342
-   语素，340
-   形态学，325
-   摩尔斯电码，144

## O

-   Office Open XML，103
-   Oliphant, T.E.，139
-   独热编码，155
-   在线学习，170
-   开放类，326
-   OpenNLP，235
-   开放词汇表，259
-   观点挖掘，249
-   优化器，185
-   张量的阶，122
-   奥威尔, G.，148，239，243，256
-   词汇表外（OOV）词，259
-   过度生成，351

## P

-   Pérennou, G.，338
-   Page, L.，248
-   PageRank，248

-   Palmer, H.E.，276
-   Palomar, M.，334
-   Pandas，102
-   Papineni, K.，482
-   平行语料库，473
-   词类，325
-   词性，325
-   Paszke, A.，208
-   Pedregosa, F.，156，160，228，388
-   Pennington, J.，300，304，322，395，427
-   宾州树库，236，238
-   感知机，178
-   Pereira, F.，417
-   Perl兼容正则表达式（PCRE），60，83
-   困惑度，149，272
-   Petrov, S.，329，330
-   Petruszezyc, M.，83
-   正互信息，299
-   词性标注，381
-   使用分类器的词性标注，385
-   词性标签集，329
-   倒排列表，243
-   幂集，373
-   精确率，194
-   预定义字符类，64
-   介词，326
-   主成分分析（PCA），292
-   Procter, P.，337
-   代词，326
-   伪逆矩阵，172
-   PyCharm，45
-   Python，9
-   Python反向引用，70
-   Python字典，23
-   Python列表，17
-   Python匹配对象，73
-   Python模式匹配，67
-   Python模式替换，70
-   Python集合，22
-   Python字符串，11
-   Python元组，21
-   PyTorch，111，208

## R

-   R，160，228
-   Radford, A.，362，495
-   Rajpurkar, P.，463
-   Ramshaw, L.A.，411，423
-   随机森林，159
-   Raschka, S.，228
-   Ratnaparkhi, A.，238，239，422
-   原始字符串，71
-   Ray, E.T.，110
-   召回率，194
-   修正线性单元（reLU），199
-   循环神经网络（RNN），397
-   正则表达式，59
-   正则表达式，59
-   正则化，171
-   Reimers, N.，465
-   Ren, X.，472
-   重复元字符，60
-   检索器-阅读器模型，465
-   路透社语料库，249
-   Reynar, J.C.，235，238，239
-   Ribeiro-Neto, B.，244，251
-   Richardson, J.，355
-   Ritchie, G.D.，353
-   RMSprop，186
-   Roche, E.，59，83，353，422
-   Rosenblatt, F.，178
-   旋转位置编码，497
-   Rouse, M.A.，83
-   Rouse, R.H.，83
-   Ruder, S.，196，228
-   Rush, A.，447，489，494

## Q

-   Qian, N.，186
-   语言模型的质量，270
-   Quemada, B.，82
-   问答，3
-   Quinlan, J.R.，150–152，154
-   Quora问题对（QQP），100

## S

-   萨朗波，142，143，148，149
-   Salton, G.，246–248
-   Sanh, V.，466
-   Saporta, G.，196
-   Schütze, H.，159，283
-   Schabes, Y.，59，83，353，422
-   Schaeffer, J.-M.，353
-   Scherer, M.，97，98，109
-   Schmidhuber, J.，406
-   Schuster, M.，355，364
-   Scikit-learn，8，156，160，228
-   网页抓取，106
-   搜索编辑，82
-   分词，229
-   自注意力，425，426
-   Sennrich, R.，355，357，497

## 索引

句子检测，236
SentencePiece，377，379
句子概率，260
句子分割，236
情感分析，249
序列标注，381
香农，C.E.，141
邵，Y.，251，421
沙泽尔，N.，497
Sigmoid函数，180
西尔维拉，N.，334，391
西蒙内，R.，341
辛克莱，J.，82
奇异值分解，286
Skipgram模型，304
切片，14
史密斯，F.J.，4
平滑，261
索彻，R.，461
Softmax函数，221
源语言，474
斯帕克-琼斯，K.，248
SpaCy，8，251
垃圾邮件检测，249
稀疏数据，261
语音转录，2
拼写检查器，2
斯普劳特，R.，353
SQuAD数据集，3，463
步长，169
史蒂文斯，E.，139，228
随机梯度下降，170
斯特鲁贝尔，E.，472
斯特伦克，J.，238
萨茨，D.B.，155
苏，J.，497
误差平方和，164
监督分类，150
监督机器学习，150
萨顿，C.，418，423
SwiGLU，497
瑞士联邦法律，474
SYSTRAN系统，3
圣女贞德修女，50

## T

塔帕奈宁，P.，237，238
目标语言，474
泰勒，W.L.，305，450
模板形态学，341
时态，328
张量，122
TensorFlow框架，208
测试集，158，176，258
TeX系统，103
文本分类，249
文本编码倡议，104，338
文本生成，272
文本分割，229
tf-idf算法，246–248
汤普森，K.，83
童金·金·桑，E.F.，413–416
词元，229
分词，229，231
图尔沃龙，H.，496，497
训练集，151，158，176，258
Transformer模型，379，425
Transformer解码器，495
及物性，328
字典树，339
三元组，254
t-分数，277，281
滕斯托尔，L.，472
双层模型，347
类型，239

## U

Unicode编码，87，109
Unicode字符数据库，91
Unicode字符属性，91
Unicode排序算法，97
Unicode转换格式，94
一元组，254
一元分词器，369
通用字符集，88
通用依存关系，49，334
通用词性标注集，329
UTF-16编码，94
UTF-8编码，94

## V

验证集，158，258
范·诺德，G.，83，353
范·罗森，G.，10
瓦斯瓦尼，A.，379，425，429，431，438，446，473，477–479，481，482，485，494
向量空间模型，246
芬斯特拉，J.，413
动词，326
动词块，409
动词组，409
韦尔涅，J.，382
韦吕斯特，P.-F.，180
维罗尼斯，J.，329，330
维特比算法，374
维特比，A.J.，374
语态，328
语音控制，2
沃蒂莱宁，A.，381

## W

王，A.，3，460，461
王，K.，270
王，W.，viii
瓦施塔特，A.，461
网络爬虫，106
权重向量，176
Weka工具，160
文泽克，G.，498
惠斯勒，K.，97，98，109
维基百科，8
威廉姆斯，A.，461
威滕，I. H.，160
沃尔夫，T.，447，465
词向量，286，294
词语偏好测量，276
word2vec模型，304，322
词类型，239
WordPiece分词，364，451
吴，Y.，355，364，379

## X

XML属性，104
XML元素，104
XML实体，105
XML-TEI格式，338

## Y

杨，G.，287
余，H.F.，249

## Z

赞波利，A.，83
萨拉戈萨，H.，248
张，B.，497
Zipf定律，33
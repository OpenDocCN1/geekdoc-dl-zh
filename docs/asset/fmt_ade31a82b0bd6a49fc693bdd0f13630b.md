
Kroeger, P. (2019) Analyzing meaning: An introduction to semantics and pragmatics (Textbooks in Language Sciences). Freie Universität Berlin.

Lesk, M. (1986). Automatic sense disambiguation using machine readable dictionaries: How to tell a pine cone from an ice cream cone. ACM Special Interest Group for Design of Communication: Proceedings of the 5th annual international conference on Systems documentation. ACM; 24-26. https://doi.org/10.1145/318723.318728.

Lin, D. K. (1998) An Information-Theoretic Definition of Similarity. In Proceedings of the Fifteenth International Conference on Machine Learning (ICML'98). Morgan Kaufmann Publishers Inc., San Francisco, CA, USA, 296-304.

Melville, H. (2012). Moby-dick. Penguin English Library.

MESH (2022) MeSH browser official site. https://www.nlm.nih.gov/mesh/meshhome.html. Accessed 25 July 2022.

Niwa, Y. and Nitta, Y. (1994). Co-Occurrence Vectors From Corpora vs. Distance Vectors From Dictionaries. In COLING 1994 Volume 1: The 15th International Conference on Computational Linguistics, Kyoto, Japan. https://aclanthology.org/C94-1049.pdf.

Preiss, J. (2006). A detailed comparison of WSD systems: An analysis of the system answers for the SENSEVAL-2 english all words task. Natural Language Engineering, 12(3), 209-228.

Resnik, P. (1995). Using information content to evaluate semantic similarity in a taxonomy. Cornell University Library. https://arxiv.org/abs/cmp-lg/9511007.

Resnik, P. (1999). Semantic Similarity in a Taxonomy: An Information-Based Measure and its Application to Problems of Ambiguity in Natural Language. JAIR 11, 95-130.

Shakespeare, W. (2021) The Complete Works of Shakespeare (AmazonClassics Edition). AmazonClassics.

Sowa, J. (1991) Principles of Semantic Networks: Explorations in the Representation of Knowledge (Morgan Kaufmann Series in Representation and Reasoning). Morgan Kaufmann Publication.

Tolstoy, L. (2019) War and Peace. AmazonClassics.

WordNet (2022a) WordNet official site. https://wordnet.princeton.edu/. Accessed 25 July 2022.

WordNet (2022b) WordNet browser official site: http://wordnetweb.princeton.edu/perl/webwn. Accessed 25 July 2022.

# 第7章 语用分析与话语

## 7.1 引言

*语用学与话语分析*（Bender and Lascarides 2019; Cruse 2011; Goddard 1998; Kroeger 2019）专注于研究语言在*语境意义*中的应用，将其与早期关于词汇层面*语义学*、*句法学*、*语法关系*、*意义表征*和*语义分析*的讨论区分开来。

*语用分析*关注*语境意义*。话语分析研究书面和口语中的社会语境。它们由结构化、连贯且衔接的句子或话语集合构成，以反映什么构成一个话语，而非一组不相关的句子，以及文本如何相互关联。

日常生活中有两种类型的*话语*：（1）*独白*和（2）*对话*。*独白*是*说话者（作者）*与*听众（读者）*之间的单向交流，例如，阅读或写作一本书，观看电视节目或戏剧，聆听演讲，参加报告会或讲座，这些都依赖于对话的呈现方式。*对话*指的是说话者和听者轮流参与。它具有双向或多向的交流方式。

*对话*也有两种类型：（1）*人与人之间*，例如日常对话、小组讨论；以及（2）（a）*人机交互*（HCI），例如自然语言处理中的对话代理、聊天机器人；（b）*计算机与计算机交互*（CCI），例如智慧城市和智能交通系统中的跨机器语言通信、基于多代理的议价与谈判系统。

## 7.2 话语现象

有许多话语现象可以由人类自然地解决，但有些像*共指消解（CR）*则需要机器付出大量努力才能解决。

### 7.2.1 共指消解

CR（Bender and Lascarides 2019; Goddard 1998）是识别文本中描述真实世界实体的所有语言表达（也称为提及）的任务。这些提及被收集起来，并用正确的代词和名词短语（NPs）替换。这对人类来说很简单，但机器却经常出错。例如：

[7.1] Jack saw Andrew in the examination hall. He looked nervous.

[7.2] Jack saw the student in the examination hall. He looked nervous.

人类和机器很可能会将前一个句子或话语中提到的第一个主语视为后续句子中代词的指代对象。例如，[7.1]中的He将指代Jack。然而，从人类视角看，[7.2]中的共指消解会认为He可能不指代Jack，而是指代the student，因为将学生与考试联系起来是自然且合乎逻辑的。

下面的例子更为明显：

[7.3] Jane talked to Amy about her examination result. She looked worried.

[7.4] Jane talked to Amy about her examination result. She felt sorry about it.

[7.3]中的She很可能指代Amy，她因为参加了考试而感到担忧，而不是Jane。

[7.4]中的She很可能指代Jane，而不是参加考试的Amy，但Jane更可能因为对Amy的共情而感到遗憾。

人类可以通过语境、常识或世界知识自然地辨别上述情况，但这却困扰着计算机进行判断。

### 7.2.2 为什么它很重要？

在处理复杂的共指消解案例之前，让我们先看一些标准情况：

[7.5] Jack gives Ian 1000 dollars. He is generous. （原句）。

[7.6] Jack gives Ian 1000 dollars. Jack is generous. （进行共指消解后）。

或者计算机能妥善处理的紧凑案例：

[7.7] I voted for Jack as he is more aligned to my values, Ian said. （原句）。

[7.8] Ian voted for Jack as Jack is more aligned to Ian’s values, Ian said. （进行共指消解后）。

出自《福尔摩斯探案集》（Doyle 2019）：

[7.9] I was seized with a keen desire to see Holmes again, and to know how was employing his extraordinary powers. （原句）。

[7.10] Watson was seized with a keen desire to see Holmes again, and to know how Holmes was employing Holmes’ extraordinary powers. （进行共指消解后）。

或者出自《波西米亚丑闻》中更具挑战性的著名话语：

> [7.11] *To Sherlock Holmes, she is always “the woman.” I have seldom heard him mention her under any other name.* （原句）。

[7.12] *To Sherlock Holmes, Irene Adler is always “the woman.” Watson has seldom heard Holmes mention Irene Adler under any other name.* （进行共指消解后）。

[7.11]更具挑战性，因为*she*的指代名*Irene Adler*并未出现，但在两个句子之后，也没有表达对*Irene Adler*类似情感的情感。这种现象在语言学中被称为*下指*，即从后续的词或短语中获取意义。

后续的短语（或词组）被称为*先行词*或指称对象，与*上指*相对，上指是一个修辞术语，指在连续句子/话语开头重复出现的短语（或词组），用于许多英语句子的构建；即，[7.5]、[7.7]、[7.9]是在代词替换前重复提及的指称术语。

*CR*是一个多功能工具，适用于许多自然语言处理应用，包括*文本理解与分析*、*信息检索与抽取*、*文本摘要*、*机器翻译*，甚至*情感分析*。这是获得计算机能够理解的无歧义句子的好方法。

### 7.2.3 连贯性与共指

#### 7.2.3.1 什么是连贯性？

在语言学中，*连贯性*（Bender and Lascarides 2019; Goddard 1998）指的是各个单元之间的*意义关系*，这些单元可以是*句子（话语）*或*文本陈述*。由于这些关系，文本对读者或听者来说显得具有逻辑和语义上的一致性。

*面向连贯性*的文本分析主要关注文本中意义的构建和配置；即，各种组成部分如何连接，使文本对接受者而言有意义，而不是一串不连贯的短语和从句的随机序列。

换句话说，如果一个文本具有连贯性，它的各个部分就连接良好，并朝着同一个方向发展。没有连贯性，讨论或话语可能既没有意义，也无法被听众理解。它对口头和书面语言都具有重要意义。

以下是一些连贯性的例子：

> [7.13] *历史*揭示了*人类*自诞生以来已经走了很长一段路。*他们*发明了许多*新技术*来提高生活水平。然而，本应为我们提供更好世界的*技术*有时却导致灾难，例如*核武器*的发明、环境污染和某些动物物种的灭绝。

在[7.13]中，连贯性术语*历史* → *人类* → *他们* → *技术* → *核武器*，通过重复的术语和概念，为听者或读者提供了一股思想流和知识，以理解这段文字传达的信息。

#### 7.2.3.2 什么是共指？

*共指（coreference）*出现在两个（或一组）术语指代同一个人或事物，并具有统一的指称以实现语言连贯性时。例如：

[7.14] *Jack said Helen would arrive soon, and she did.*

– *Helen*和*she*指代同一个人。

共指并不总是容易确定，例如：

[7.15] *Jack said he would join the term vs.*

[7.16] *Jack told Ian to come, he smiled.*

比较[7.15]和[7.16]，[7.15]很简单，因为*he*只能指代一个主语（名词）（即*Jack*），而[7.16]中的*he*可以指代*Jack*或*Ian*。

确定*共指表达*在许多自然语言处理应用中很重要，例如*信息检索与抽取*、*文本摘要*以及*问答聊天机器人系统中的对话理解*。

### 7.2.4 共指关系的重要性

要理解共指关系的意义，让我们看看如何从以下文本中提取关键信息或进行摘要：

[7.17] *XYZ银行仍在努力应对严重的财务问题。根据财经新闻报道，其CEO查尔斯·史密斯将在明天上午的新闻发布会上宣布辞职。*

[7.17]中的文本是连贯的，具有典型新闻文章中结构良好的共指。连贯性概念术语也用于信息提取：

[XYZ银行] → [财务问题] → [CEO] → [查尔斯·史密斯] → [辞职] → [新闻发布会] → [明天上午]。

一个合理的文本摘要可能是：

[7.18] *XYZ银行CEO查尔斯·史密斯将在明天上午的新闻发布会上宣布辞职。*

这个例子展示了文本片段之间的连贯关系，其中第一句话为第二句话提供了语境权重。

## 7.2.5 基于实体的连贯性

注：一个结构良好的文本摘要/信息提取案例将会且应该与*菲尔默的格角色理论*相匹配，其中包含明确界定的施事、受事、地点、时间、目的、受益者、领有者、工具等；换言之，一个连贯性良好的文本信息和话语，会将第一句话视为话语的*开场*，随后是*阐述*，该阐述与一个*主题关系*（如观看电影或电视节目）存在共指关系。

除了阐述和主题关系，*共指关系*还有另一种类型，称为*推理类型*。它将第一句话/话语视为*论点*，随后是论点句的*解释*。对于推理论证，第一句话是*结果*，随后的句子是*原因*：

[7.19] *杰克保管着伊恩的车钥匙。他昨晚喝醉了。*（连贯）对比

[7.20] *杰克保管着伊恩的车钥匙。他今晚想去看电影。*（不连贯）

[7.19] 中存在*连贯性*，因为第一句话与第二句话具有*语用意义*上的关联，而第二句话*可能*是对*杰克保管着伊恩的车钥匙*这一事件的解释或*原因*，根据常识/世界知识，这是因为*伊恩*喝醉了。因此，通过推理，*他*应该指*伊恩*而不是*杰克*。

而在[7.20]中，两句话之间既没有*连贯性*，也没有逻辑上的*因果*关系，因此很难判断第二句话中的*他*应该指*杰克*还是*伊恩*。因此，在英语用法中，*杰克*被视为主语和*他*的指代对象，尽管这可能是不正确的。

让我们看以下例子：

+   [7.21] *海伦去超市买了一把大提琴。*

    [7.22] *她经常光顾那家店很久了。*

    [7.23] *她很高兴终于买到了大提琴。*

    [7.24] *她刚发现那家店关门了。*

    [7.25] *那是海伦光顾了很久的那家店。*

    [7.26] *她很高兴买到了那把大提琴。*

    [7.27] *它发出的音乐很美。*

    [7.28] *海伦到达时，它关门了。*

*基于实体的连贯性模型*通过追踪话语中显著的中心实体来衡量连贯性。*中心化理论*（Grosz 等人，1995年）是一个著名的基于实体的连贯性理论，用于追踪实体（所谓的*中心实体*，CE）在话语模型的每个点上是否突出。对于[7.21]到[7.23]的例子，*海伦*自然会成为这些句子中*她*的指代对象。而在[7.25]中，中心实体从*超市*转移到[7.26]和[7.27]中的*大提琴*，在[7.28]中中心实体又转移回*那家店*，这使得情况更加复杂。

## 7.3 话语分割

### 7.3.1 什么是话语分割？

*话语分割*是确定最小的、不重叠的话语单元的任务，这些单元被称为*基本话语单元（EDUs）*，可以进一步分为（1）*句子分割*和（2）*句子级话语分割*。话语分割的主要目的是将文本文档（一组话语）划分为一系列子主题列表。这通常是话语的更高层次简化结构。例如，一篇学术文章通常被划分为*摘要、引言、方法论、实施、结果、讨论、结论*等部分，以便理解。

话语分割有（1）*无监督*和（2）*有监督*的方法。自动话语分割的应用包括（1）*信息提取或检索*和（2）对每个片段分别进行*文本摘要*。

### 7.3.2 无监督话语分割

*无监督话语分割*通常表现为对原始数据的线性分割，并将数据分割成多个段落子主题。*无监督*意味着该任务没有提供训练数据作为示例来理解线性分割任务。这些示例涉及将文本分割成多段落单元，以表示原始文本的段落。这些算法依赖于衔接，衔接可以定义为将文本单元链接在一起的语言手段。

*基于衔接的方法*涉及将文本划分为子主题，其中句子或段落相互衔接，并揭示两个单元中两个或更多词语之间的关系，如同义词。

*衔接*是基于语言手段的文本单元链接。词汇衔接是使用相似的词语（如同一个词、同义词或上义词）来链接具有相同含义的文本单元。例如：

> [7.29] *昨天是简的生日。贝蒂和玛丽去礼品店买礼物。玛丽想买一个钱包。“别买那个，”贝蒂说。“简已经有一个了。她会让你退掉的。”*

非词汇衔接方法是使用照应。

> [7.30] *将<u>桃子</u>和<u>菠萝</u>去皮、去核、切片，然后将<u>这些水果</u>放入煎锅中。*

无监督话语分割是由 Marti Hearst 教授在她 1990 年代初关于 *TextTiling* 的经典著作中提出的。

### 7.3.3 Hearst 的 TextTiling 方法

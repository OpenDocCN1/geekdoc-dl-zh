
概率或词语计数方法可以在一个称为*语料库*（Pustejovsky 和 Stubbs 2012）的大型数据库上工作，该数据库可以是文本文档、文献、公开演讲、对话以及其他在线评论/观点的集合。

图 2.2 显示了一个以黄色和蓝色突出显示拼写和语法错误的文本。这种方法可以计算词语出现的概率频率，以提供更高频率概率的替代选项，但并不总能提供准确的选项。

![](img/533412_1_En_2_Fig2_HTML.png)

图 2.2

拼写和语法检查工具

图 2.3 展示了在示例话语 *I like photography*、*I like science* 和 *I love mathematics* 中*下一个词预测*的简单场景。*I like* 的概率是 *0.67 (2/3)*，而 *I love* 的概率是 *0.33 (1/3)*；*like photography* 和 *like science* 的概率相似，均为 *0.5 (1/2)*。为场景分配概率，*I like photography* 和 *I like science* 均为 *0.67 × 0.5 = 0.335*，而 *I love mathematics* 为 *0.33 × 1 = 0.33*。

![](img/533412_1_En_2_Fig3_HTML.png)

图 2.3

简单话语中的下一个词预测

当将概率应用于语言模型时，必须始终注意：(1) 关键词共现和术语知识的领域特定真实性因领域而异，例如医学、人工智能等；(2) 句法知识归因于句法、词汇知识；(3) 常识或世界知识归因于过去经验中习惯性行为的集合；(4) 语言使用在高级自然语言处理中的重要性。

当将概率应用于话语中的词语预测时，通常会根据*排名*和*频率*提出词语，以提供序列上的最优估计。

例如：

*   [2.1] I notice three children standing on the ??? (ground, bench …)

*   [2.2] I just bought some oranges from the ??? (supermarket, shop …)

*   [2.3] She stopped the car and then opened the ??? (door, window, …)

[2.3] 的结构令人困惑，因为具有足够知识领域的词语计数方法是足够的，但*常识*、*世界知识*或特定的*领域知识*是其中的来源。它涉及场景句法知识，该知识归因于在场景中以更高层次做某事，例如描述性知识以帮助猜测。尽管研究先行词和词语追踪是简单而平凡的，但它是词语预测最有用的技术之一。让我们从自然语言处理中一些简单的词语计数方法开始，即 *N-gram 语言模型*。

## 2.2 N-Gram 语言模型

我们了解到，词语预测的动机可以应用于语音识别、文本生成和问答聊天机器人。*N-gram 语言模型*，也称为 *N-gram 模型* 或 *N-gram*（Sidorov 2019；Liu 等人 2020）是一种使用概率计算来形式化词语预测的基本方法。N-gram 是一种统计模型，由 *N* 个词组成的词序列构成，常用的 N-gram 包括：

*   *Unigram* 指单个词，即 *N* = 1。它在实践中很少使用，因为它在 N-gram 中只包含一个词。然而，它作为更高阶 N-gram 概率归一化的基础很重要。

*   *Bigram* 指两个词的集合，即 *N* = 2。例如：*I have, I do, he thinks, she knows* 等。它被用于许多应用中，因为其出现频率高且易于计数。

*   *Trigram* 指三个词的集合，即 *N* = 3。例如：*I noticed that, noticed three children, children standing on, standing on the*。它很有用，因为它包含更多含义且不冗长。给定前三个词的计数知识，可以轻松猜测序列中的下一个词。然而，在中等规模的语料库中，其出现频率较低。

*   *Quadrigram* 指四个词的集合，即 *N* = 4。例如：*I noticed that three, noticed that three children, three children standing on*。它在文献或大型语料库（如 Brown 语料库）中很有用，因为它们具有广泛的词语组合。

一个足够大的 N-gram 可以呈现更核心的知识，但也可能带来问题。如果太大，意味着词序列的概率和出现频率很低，甚至在概率计数上为零。

语料库的规模和其他因素也会影响性能。N-gram 模型训练基于来自特定领域的广泛*知识库 (KB)* 或*数据库*，例如公开演讲、文献、主题文章（如新闻、金融、医学、科学）或来自社交媒体平台的聊天消息。因此，一个中等规模的 N-gram 是*频率*和*比例*之间的平衡。

N-gram 获得的计数知识可以评估候选词作为序列中下一个词的条件概率，例如 *It is not difficult. It is* 是一个 bigram，这意味着在大型语料库中，给定 *it* 已经被提及，计算 *is* 的出现次数，或者给定 *it* 已经被提及，计算 *it is* 的条件概率，或者可以逐个应用它来计算整个词序列的条件概率。这就像日常对话中词语和句子的形成，是逻辑思维中的一种心理解释。N-gram 以这种有序的方式进行。

它用于对句子/话语中由各种替代假设组成的序列的可能性进行排序，以应用于自动语音识别 (ASR)，例如 *[2.4] The cinema staff told me that popcorn/amelcorn sales have doubled.* 我们理解它指的是 *popcorn* 而不是 *amelcorn*，因为 *popcorn* 的概念总是与关于电影院的对话相关联。由于 *popcorn* 在句子/话语中的出现排名高于 *amelcorn*，因此自然选择 *popcorn* 作为最佳答案。

另一个目的是评估句子/话语在文本生成或机器翻译中的可能性，例如 *[2.5] The doctor recommended a cat scan to the patient*。如果没有领域知识，可能很难理解什么是 *cat scan* 或扫描如何与 *cat* 相关。由于医生的出现与医学领域相关，因此自然会搜索有关医学知识的文章、文献、网站，以了解 *CAT scan* 指的是*计算机断层扫描仪*，如图 2.4 所示，而不是 *一只猫*。这种类型的词语预测通常是特定领域的，与前面的词语相关联，作为选择合适表达的指导。

![](img/533412_1_En_2_Fig4_HTML.jpg)

图 2.4

计算机断层扫描仪（又名 *CAT scan*）（Tuchong 2022）

### 2.2.1 基本自然语言处理术语

以下是自然语言处理中常见术语的列表（Jurafsky 等人 1999；Eisenstein 2019）：

*   *句子*是书面语言的一个单位。它是对话或话语中的基本实体。

*   *话语*是口语的一个单位。与*句子*的概念不同，*话语*通常具有领域和文化特异性，这意味着它因国家甚至国家内部而异。

*   *词形*是出现在语料库中的屈折形式。它是语料库中的另一个基本实体。

*   *类型/词类型*是语料库中不同的单词。

*   *标记*是段落的通用实体或对象。它与词形不同，因为标记可以是有意义的单词或符号、标点、简单且不同的字符。

*   *词干*是单词的根形式。*词干提取*是将屈折或派生词从其词干还原的过程。

*   *词元*是同一词干、词性和词义的词形所共享的抽象形式。*词元化*是将单词的屈折形式组合在一起的过程，以便它们可以作为一个单一项目进行分析，该项目可以通过单词的词元或词典形式来识别。

图 2.5 展示了一个示例，说明了*词元*和*词干*之间的意义表示。*词元化*是生成概念的抽象形式。它表明*词干*或*词根*可以是一个有意义的单词，或者无意义，或者是一个符号，例如 *inform* 或 *comput*，用于构成有意义的单词，如 *information*、*informative*、*computer* 或 *computers*。

![](img/533412_1_En_2_Fig5_HTML.png)

图 2.5

词干提取与词元化

在自然语言处理应用中，有几个常用的语料库。

*Google* (2022) 是最大的语料库，因为它包含了来自其搜索引擎和互联网的单词和文本。它拥有超过万亿个英语标记，以及超过百万个有意义的词形类型，足以生成日常使用的句子/话语。

*Brown 语料库* (2022) 是一个重要的、著名的语料库，因为它是人类历史上第一个组织良好的语料库，由布朗大学于 1961 年创建，并持续更新。目前，它拥有超过 5.83 亿个标记、293,181 个词形类型以及外语单词。它是日常使用中最全面的语料库之一，也是许多 N-gram、相关自然语言处理模型和应用中使用的知识库。

此外，还有许多领域特定的语料库，例如*《华尔街日报》*是最早从金融新闻中发现知识的语料库之一，*美联社*专注于新闻和世界事件，*Hansard*是一个著名的*英国议会演讲语料库*，*波士顿大学广播新闻语料库*、*NLTK 语料库库*等等。(Bird et al. 2009; Eisenstein 2019; Pustejovsky and Stubbs 2012)。

让我们回到单词预测。*语言模型*是一种传统的单词计数模型，用于计数和计算条件概率，以基于单词序列预测概率，例如，当应用于像*Brown 语料库*这样规模庞大的语料库中的话语*it is difficult to… that*时，传统的单词计数方法可能会根据出现频率建议*say/tell/guess*。这种传统的语言模型术语应用于高级计算机系统中的预测和预测，以及人工智能中专门的深度网络和模型的研究。尽管技术发生了转变，但统计模型在许多情况下始终是基础模型 (Jurafsky et al. 1999; Eisenstein 2019)。

### 2.2.2 语言建模与链式法则

条件概率计算是研究条件概率的定义并寻找计数，由![$$ P\left(A|B\right)=\frac{P\left(A\cap B\right)}{P(B)} $$](img/533412_1_En_2_Chapter_TeX_Equ1.png)给出 (2.1)。例如，评估条件概率：给定单词序列“*The garden is so beautiful*”，*The garden is so beautiful that* 的概率将是![$$ {\displaystyle \begin{array}{ll}P\left(\mathrm{that}|\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\right)&amp; =\frac{P\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\ \mathrm{that}\right)}{P\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\right)}\\ {}&amp; =\frac{\mathrm{Count}\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\ \mathrm{that}\right)}{\mathrm{Count}\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\right)}\end{array}} $$](img/533412_1_En_2_Chapter_TeX_Equ2.png) (2.2)。

尽管计算很直接，但如果语料库或文本集合规模适中，这个条件概率（计数）很可能为零。

概率的链式法则作为独立假设，对于纠正这个问题很有用。

通过重写条件概率方程 (2.1)，它将变为![$$ P\left(A\cap B\right)=P\left(A|B\right)P(B) $$](img/533412_1_En_2_Chapter_TeX_Equ3.png) (2.3)。对于一系列事件 *A*、*B*、*C* 和 *D*，链式法则公式将变为![$$ P\left(A,B,C,D\right)=P(A)P\left(B|A\right)P\left(C|A,B\right)P\left(D|,A|,B|,C\right) $$](img/533412_1_En_2_Chapter_TeX_Equ4.png) (2.4)。一般来说：![$$ P\left({x}_1,{x}_2,{x}_3,\dots {x}_n\right)=P\left({x}_1\right)P\left({x}_2|{x}_1\right)P\left({x}_3|{x}_1,{x}_2\right)\dots P\left({x}_n|{x}_1\dots {x}_{n-1}\right) $$](img/533412_1_En_2_Chapter_TeX_Equ5.png) (2.5)。如果定义从位置 1 到 *n* 的单词序列为![$$ {w}_1^n $$](img/533412_1_En_2_Chapter_TeX_IEq1.png)，那么应用于单词序列的链式法则将变为![$$ {\displaystyle \begin{array}{ll}P\left({w}_1^n\right)&amp; =P\left({w}_1\right)P\left({w}_2|{w}_1\right)P\left({w}_3|{w}_1²\right)\dots P\left({w}_n|{w}_1^{n-1}\right)\\ {}&amp; =\prod \limits_{k=1}^nP\left({w}_k|{w}_1^{k-1}\right)\end{array}} $$](img/533412_1_En_2_Chapter_TeX_Equ6.png) (2.6)。因此，前一个例子的条件概率将是![$$ {\displaystyle \begin{array}{l}P\left(\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\ \mathrm{that}\right)=P\left(\mathrm{the}\right)\ast P{\left(\mathrm{garden}|\mathrm{the}\right)}^{\ast}\\ {}\kern1.6em P\left(\mathrm{is}|\mathrm{the}\ \mathrm{garden}\right)\ast P\left(\mathrm{so}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\right)\ast P{\left(\mathrm{beautiful}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\right)}^{\ast}\\ {}\kern1.6em P\left(\mathrm{that}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\right)\end{array}} $$](img/533412_1_En_2_Chapter_TeX_Equ7.png) (2.7)。

注意：通常，`<s>` 和 `</s>` 用于表示句子/话语的开始和结束，以便更好地表述。

这种方法看起来公平且易于理解，但带来了两个主要问题。首先，不太可能为前缀收集到正确的统计数据，这意味着不知道句子的起点。其次，单词序列概率的计算很繁琐。如果是一个长句子，这个方程末尾的条件概率计算起来很复杂。

让我们探索天才的*马尔可夫链*是如何应用于解决这个问题的。

## 2.3 N-Gram 模型中的马尔可夫链

安德烈·安德烈耶维奇·马尔可夫教授（1856–1922）是一位著名的俄罗斯数学家和院士，他在概率论研究方面为科学做出了重大贡献。他的主要贡献被称为*马尔可夫链*或*马尔可夫过程*，已应用于生物学、化学、计算机科学和统计学（Ching 等人 2013）。*马尔可夫链理论*可应用于语音识别、N-gram 语言模型、互联网排名、信息论和排队论（Eisenstein 2019）。在手写字符和人类语音识别中，存在一种称为*隐马尔可夫链*的单维域马尔可夫链建模。该模型有一个重要的概念，称为*马尔可夫假设*，它假设整个前缀历史并非必要，换句话说，一个事件并不依赖于其全部历史；只有固定长度的邻近历史才是*马尔可夫链理论*的本质。

*马尔可夫链*是一个随机过程，用于描述一系列可能发生的事件，其中每个事件的概率仅取决于前一个事件所达到的状态。*马尔可夫链*有多种约定。一种重要的约定称为*描述性马尔可夫链*，如图 2.6 所示。它揭示了马尔可夫链的一个事件可以是每个单独事件的关系列表。另一个概念是，前一个状态很重要，但并非所有先前的序列都重要。因此，该模型可应用于热力学、统计力学、物理学、化学、经济学、金融学、信息论和自然语言处理。一个完整的*马尔可夫链事件*就像句子/话语中的一次对话，每个词都等同于*马尔可夫链*中的一个对象。虽然可以计算整个条件概率链，但最后一个事件是最重要的。

![](img/533412_1_En_2_Fig6_HTML.png)

图 2.6

马尔可夫链模型

通过应用*马尔可夫链模型*，词序列 ![$$ {w}_1^n $$](img/533412_1_En_2_Chapter_TeX_IEq2.png) 的 N-gram 概率的条件概率将被近似为（假设前缀为 *N* 个词）


*WordNet*和*同义词词典*的应用包括信息提取、信息检索、问答系统、医学信息学和机器翻译。WordNet 的另一个常见用途是使用提出的算法来确定词语的相似度，包括测量 WordNet 同义词集图（树）中词语之间的距离，例如计算同义词集之间的边数。直觉上，词语或同义词在意义上是接近的。许多基于 WordNet 的词语相似度算法在一个名为`WordNet::Similarity`的 Perl 包中实现，而使用`NLTK`和`SpaCy`的 Python 包将在自然语言处理研讨会的第二部分中探讨。

## 6.6 其他在线同义词词典：MeSH

### 6.6.1 什么是 MeSH？

*医学主题词表*，简称*MeSH*（MeSH 2022）是由美国国家医学图书馆创建的层级组织词汇表，用于索引、编目和搜索生物医学和健康相关信息。MeSH 包含出现在 MEDLINE/PubMed、NLM 目录和其他 NLM 数据库中的主题词。它包含 177,000 个条目，26,142 个生物医学标题，并随着文献的扩展而持续增长。2020 年版包含超过 25,000 个主题词，自 1960 年推出以来增加了约 4,400 个。这些主题词被组织成一个 11 级的层次结构，包含 83 个副标题。MeSH 可以通过美国 NLM 的在线 MeSH 浏览器（MeSH 2022）免费使用。MeSH 主题词被组织在一个包含 16 个主要分支的知识树中：

A. 解剖学，B. 生物体，C. 疾病，D. 化学品和药物，E. 分析诊断和治疗技术与设备，F. 精神病学和心理学，G. 现象和过程，H. 学科和职业，I. 人类学、教育、社会学和社会现象，J. 技术、工业、农业，K. 人文学科，L. 信息科学，M. 命名群体，N. 医疗保健，V. 出版物特征和 Z. 地理。

MeSH 词汇表包含若干入口术语，这些术语旨在作为规范标题术语的同义词，此外还有规范术语的层级集合。

### 6.6.2 MeSH 本体的用途

MeSH 本体的用途包括：

1. 作为入口术语的同义词，例如*sucrose and saccharose*
2. 来自层级结构的上义词，例如*sucrose is a glycosyl glycoside*
3. 在 MEDLINE/PubMED 数据库中的索引，例如书目数据库 NLM 包含 2000 万篇期刊文章，每篇文章手动分配了 10-20 个 MeSH 术语。

## 6.7 词语相似度与同义词词典方法

## 6.8 引言

一个*同义词*可以被视为两个同义词或非同义词之间的二元关系。*相似度*或距离是一种更宽松的度量，当两个词彼此共享更多语义特征时。*相似度*是感觉之间的关系，例如，*bank*通常与*slope*不相似，但在某些情况下，它们可能具有相同的含义，例如，*bank*[*1*]与*fund*[*3*]相似，而*bank*[*2*]与*slope*[*5*]相似，其中的相似度可以通过句子中的词义关系来计算。

词相似度很重要，因为一个好的度量可以用于信息检索、问答、机器翻译、自然语言生成、语言建模、自动论文评分，甚至抄袭检测。

*词相似度*和*词关系*之间的区别在于，相似的词几乎是同义词，例如，*car, bicycle*在概念上相似，但不是一种*Is-A*关系，而相关的词可以以任何方式相关，例如，*car, gasoline*高度相关，但在语义上并不相似。

相似度算法有两种类型：(1) *基于词库的算法*和(2) *基于分布的算法*。*基于词库的算法*旨在检查具有相似注释或定义的上位词层次结构中的相邻词。*基于分布的算法*旨在检查具有相似*分布上下文*的词。

### 6.8.1 基于路径的相似度

*基于路径的相似度*旨在概括地检查两个概念。如果两个概念在词库层次结构中相邻，则它们是相似的。同义词集树（图）中两个同义词集节点之间的距离（路径）可以很好地指示两个概念之间的语义相似度。这种评估方法被称为*基于路径的相似度*度量。图 6.6 描绘了概念*car*的基于路径的相似度示例。请注意，所有路径值为 1 的概念都指向自身。

![](img/533412_1_En_6_Fig6_HTML.png)

图 6.6

与*car*相关概念的基于路径的相似度

例如：

`pathlen(car, car) = 1`

`pathlen(car, automotive) = 2`

`pathlen(car, truck) = 3`

`pathlen(car, minibike) = 5`

`pathlen(car, transport) = 5`

`pathlen(car, artifact) = 7`

`pathlen(care, tableware) = 10`

`pathlen(car, fork) = 12`

一般来说：

![$$ {\displaystyle \begin{array}{l}\mathrm{pathlen}\left({c}_1,{c}_2\right)=1+\mathrm{nos}.\mathrm{of}\ \mathrm{edges}\ \mathrm{in}\ \mathrm{the}\ \mathrm{shortest}\ \mathrm{path}\;\mathrm{at}\;\mathrm{hypernym}\ \mathrm{graph}\ \\ {}\mathrm{between}\ \mathrm{sense}\ \mathrm{nodes}\;c1\ and\ c2.\end{array}} $$](img/533412_1_En_6_Chapter_TeX_Equ1.png)

(6.1) 其中 `pathlen(c1, c2)` 的范围是 0 到 1。两个节点（概念）的基于路径的相似度 `simpath(c1, c2)` 由下式给出

![$$ \mathrm{simpath}\left({c}_1,{c}_2\right)=\frac{1}{\mathrm{pathlen}\left({c}_1,{c}_2\right)} $$](img/533412_1_En_6_Chapter_TeX_Equ2.png)

(6.2)

![$$ \mathrm{wordsim}\;\left({w}_1,{w}_2\right)=\max\;\left(\mathrm{simpath}\left({c}_1,{c}_2\right)\right) $$](img/533412_1_En_6_Chapter_TeX_Equa.png)

![$$ \forall {c}_1\in \mathrm{senses}\ \left({w}_1\right),{c}_2\in \mathrm{senses}\ \left({w}_2\right) $$](img/533412_1_En_6_Chapter_TeX_Equ3.png)

(6.3)

以*car*概念为例：

`simpath(car, car) = 1/1 = 1.0`

`simpath(car, automotive) = 1/2 = 0.50`

`simpath(car, truck) = 1/3 = 0.33`

`simpath(car, minibike) = 1/5 = 0.20`

`simpath(car, transport) = 1/5 = 0.20`

`simpath(car, artifact) = 1/7 = 0.14`

`simpath(car, tableware) = 1/10 = 0.10`

`pathlen(car, fork) = 1/12 = 0.08`

### 6.8.2 基于路径的相似度存在的问题

让我们假设每个链接表示一个均匀的距离。似乎*car*到*minibike*比*car*到*transport*更近，因为同义词集树中较高的同义词集更*抽象*，例如，*object*比*artifact*抽象，*transport*比*vehicle*抽象，等等。

尽管 `simpath(car, minibike)` 和 `simpath(car, transport)` 具有相同的值，但它们彼此之间的*语义关系*是不同的，自然地，同义词集树其他分支中的同义词集在概念上关联较小，例如，*car* 与 *tableware* 甚至 *fork*。

因此，建议采用一种能够独立表示每条边成本的度量，以便与抽象节点相关的词应具有较低的相似度分数。

### 6.8.3 基于信息内容的相似度

*基于信息内容的相似度*度量使用信息内容来评估分类法中的语义相似度，该方法最早由 Philip Resnik 教授提出，其杰出的工作《使用信息内容评估分类法中的语义相似度》发表于 1995 年 (Resnik 1995)。

让我们定义 `P(c)` 为语料库中随机词作为概念 *c* 实例的概率。存在一个唯一的随机变量，其范围是层次结构中与每个概念正式关联的词。对于给定的概念，每个观察到的名词要么是该概念的成员，概率为 `P(c)`，要么不是该概念的成员，概率为 `1-P(c)`。所有词都是根节点实体的成员，即 `P(root)=1`，层次结构中较低的节点具有较低的概率。

信息内容相似度通常通过统计语料库来确定。当应用于*car*概念示例时，*car*的每个实例都计入*automotive, wheeled vehicle, vehicle,* 等的频率。因此，给定 `word(c)` 是节点 *c* 的所有子节点的集合，语料库中信息内容相似度的概率 `P(c)` 由公式 (6.4) 给出：

![$$ P(c)=\frac{\sum_{w\in \mathrm{words}(c)}\ \mathrm{count}(w)}{N} $$](img/533412_1_En_6_Chapter_TeX_Equ4.png)

(6.4)

因此，(1) `words(transport) = {transport, wheeled vehicle, automotive, car, truck, motorcycle, minibike}` 且 (2) `words(automotive) = {car, truck}`。

图 6.7 显示了与*car*相关的同义词集树，其中每个语料库中直到 transport 级别的 `P(c)`。

![](img/533412_1_En_6_Fig7_HTML.png)

图 6.7

"*car*"的同义词集树及其关联的 `P(c)`（在语料库中直到 *transport* 级别）

信息内容 (IC) 由下式给出

![$$ IC(c)=-\log\;P(c) $$](img/533412_1_En_6_Chapter_TeX_Equ5.png)

(6.5) 其中最低公共下位词 (LCS) 由下式给出

![$$ \mathrm{LCS}\left({c}_1,{c}_2\right)=\mathrm{the}\ \mathrm{lowest}\ \mathrm{common}\ \mathrm{subsumer} $$](img/533412_1_En_6_Chapter_TeX_Equ6.png)

(6.6) 即层次结构中包含（是 `c1` 和 `c2` 的上位词）两者的最低节点，准备好应用*信息内容*作为相似度度量。

### 6.8.4 Resnik 方法

*Resnik 方法* (Resnik 1995, 1999) 指的是两个词在其共同信息邻域内的相似度。它被定义为测量最具信息量的共同信息内容，即两个节点的（最低）下位词 (MIS/LCS)，由下式给出

![$$ {\mathrm{sim}}_{\mathrm{resnik}}\;\left({c}_1,{c}_2\right)=-\log\;P\left(\mathrm{LCS}\left({C}_1,{C}_2\right)\right) $$](img/533412_1_En_6_Chapter_TeX_Equ7.png)

(6.7)

### 6.8.5 Dekang Lin 方法

*林德康方法*由林德康教授于 1998 年在 ICML 会议上提出，基于其论文《*信息论定义的相似性*》（Lin 1998）。该方法认为概念 A 与 B 之间的相似性不仅取决于它们的共同点，也取决于它们之间的差异。它关注两个方面：(1) *共同性* 和 (2) *差异性*。*共同性*，记作 *IC(*common*(A,B))*，表示 A 和 B 的共同点越多，*相似性*越高。*差异性*，记作 *IC(*description*(A,B) − IC(*common*(A,B))*，表示 A 和 B 之间的差异越大，*相似性*越低。

*相似性*定理通过衡量陈述 A 和 B 共同性所需的信息量与描述 A 和 B 各自特征所需的信息量之比，来度量 A 与 B 之间的相似性，其公式为：![$$ \mathrm{simLin}\left(A,B\right)\hbox{--} \log\;P\left(\mathrm{common}\left(A,B\right)\right)/\log\;P\left(\mathrm{description}\;\left(A,B\right)\right) $$](img/533412_1_En_6_Chapter_TeX_Equ8.png)(6.8)他进一步修正了*雷斯尼克方法*，指出共同信息量是最小公共祖先信息量的两倍，公式为：![$$ \mathrm{SimLin}\left({c}_1,{c}_2\right)=\frac{2x\log P\left(\mathrm{LCS}\left({c}_1,{c}_2\right)\right)}{\log P\left({c}_1\right)+\log P\left({c}_2\right)} $$](img/533412_1_En_6_Chapter_TeX_Equ9.png)(6.9)以*汽车*概念为例：![$$ {\displaystyle \begin{array}{l}\mathrm{SimLin}\left(\mathrm{car},\mathrm{minibike}\right)=\frac{2x\log P\left(w\mathrm{heeled}\ \mathrm{vehicle}\right)}{\log P\left(\mathrm{car}\right)+\log P\left(\mathrm{minibike}\right)}\\ {}\kern5.52em =\frac{2x\log P(0.102)}{\log P(0.00872)+\log P(0.000537)}=0.372\end{array}} $$](img/533412_1_En_6_Chapter_TeX_Equb.png)![$$ \mathrm{SimLin}\left(\mathrm{car},\mathrm{truck}\right)=\frac{2x\log P\left(\mathrm{automotive}\right)}{\log P\left(\mathrm{car}\right)+\log P\left(\mathrm{truck}\right)} $$](img/533412_1_En_6_Chapter_TeX_Equc.png)![$$ =\frac{2x\log P(0.0172)}{\log P(0.00872)+\log P(0.00117)}=0.707 $$](img/533412_1_En_6_Chapter_TeX_Equd.png)

此计算表明，在图 6.10 的层次树中，*汽车*与*卡车*的关系比与*小型摩托车*更近。

### 6.8.6 （扩展的）莱斯克算法

*（扩展的）莱斯克算法*使用基于同义词词典的方法，通过衡量释义中包含的相似词汇来计算概念相似性。例如，*绘图纸*是一种用于*制图的纸张，包括将设计从特制纸张转移到玻璃、木材甚至金属表面的艺术*。

对于两个释义中出现的所有 n 词短语：

1. 添加 *n*² 的分数
2. *纸张* 和 *特制* 得到 1 + 2² = 5
3. 评估定义上位词和下位词释义的其他关系的重叠部分

扩展的莱斯克相似性（sim[*e*Lesk]）由以下公式给出：![$$ {\mathrm{sim}}_{e\mathrm{Lesk}}\left({c}_1,{c}_2\right)=\sum \limits_{r,q\in RELS} overlap\left( gloss\left(r\left({c}_1\right)\right),\kern0.5em gloss\left(q\left({c}_2\right)\right)\right) $$](img/533412_1_En_6_Chapter_TeX_Equ10.png)(6.10)

## 6.9 分布式相似性

### 6.9.1 意义的分布模型

意义的*分布模型*可以被视为一种意义的*向量空间模型*。泽利格·哈里斯教授（1909–1992）提出，*眼科医生和眼科医师……几乎出现在相同的环境中……*（Harris 1954），这意味着如果*A 和 B 具有几乎相同的环境*，则 A 和 B 是*同义词*。约翰·R·弗斯爵士（1890–1960）也指出，*你应该通过它的伙伴来认识一个词！*（Firth 1957）：

* [6.41] *一瓶百利甜酒在桌子上*。
* [6.42] *许多咖啡饮用者喜欢百利甜酒*。
* [6.43] *百利甜酒会让你喝醉*。
* [6.44] *我们用爱尔兰威士忌和奶油制作百利甜酒*。

人类可以从上下文词汇中猜测出*百利甜酒*是一种*添加了奶油和爱尔兰威士忌的酒精咖啡饮料*。这意味着，如果两个词在用于算法解释的上下文中相似，那么它们在*语义上*就是相似的。

### 6.9.2 词向量

*词向量*是一个*权重*向量。在一个简单的*1-of-N*编码中，向量中的每个元素都与词汇表中的一个词相关联。词编码是一个向量，其中对应的元素设置为 1，其他元素为零。

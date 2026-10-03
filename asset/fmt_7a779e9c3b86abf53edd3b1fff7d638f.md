
我们还可以**可视化每个实体最常见的令牌**。我们来看看哪些地方在新闻标题中出现的次数最多。

现在我们可以看到，`GPE`和`ORG`在新闻标题中占主导地位，其次是`PERSON`实体。

我想我们可以确认这样一个事实，即新闻标题中的“美国”指的是美国。让我们也找出新闻标题中最常见的名字。

```py
def ner(text,ent="GPE"):
    doc=nlp(text)
    return [X.text for X in doc.ents if X.label_ == ent]

gpe=news['headline_text'].apply(lambda x: ner(x))
gpe=[i for x in gpe for i in x]
counter=Counter(gpe)

x,y=map(list,zip(*counter.most_common(10)))
sns.barplot(y,x)
```

[Code snippet that generates this chart](https://web.archive.org/web/20220928195456/https://ui.neptune.ai/o/neptune-ml/org/eda-nlp-tools/n/6-1-most-common-named-entity-barchart-0614fdac-0400-4460-ac3a-b3c5669906a0/4d3d398d-df9d-484c-97ec-07390ba4dd21)

萨达姆·侯赛因和乔治·布什是战时伊拉克和美国的总统。此外，我们可以看到，该模型在将“维克政府”或“新南威尔士州政府”归类为个人而非政府机构方面远非完美。

```py
per=news['headline_text'].apply(lambda x: ner(x,"PERSON"))
per=[i for x in per for i in x]
counter=Counter(per)

x,y=map(list,zip(*counter.most_common(10)))
sns.barplot(y,x)
```

[Code snippet that generates this chart](https://web.archive.org/web/20220928195456/https://ui.neptune.ai/o/neptune-ml/org/eda-nlp-tools/n/6-1-most-common-named-entity-barchart-0614fdac-0400-4460-ac3a-b3c5669906a0/4d3d398d-df9d-484c-97ec-07390ba4dd21)

## 探索 Python 中的词性标注

词性(POS)标注是一种**将词性标签分配给句子中的单词的方法**。有八种主要的词类：

- 名词(NN)-约瑟夫，伦敦，桌子，猫，老师，钢笔，城市
- 动词(VB)-读，说，跑，吃，玩，住，走，有，喜欢，是，是
- 形容词(JJ)-美丽，快乐，悲伤，年轻，有趣，三
- 副词(RB)-慢慢地，悄悄地，非常，总是，从来没有，太，嗯，明天
- 介词(在)-在，在，在，从，与，近，之间，大约，在
- 连词(CC)- and，or，but，因为，所以，然而，除非，既然，如果
- 代词(PRP)-我，你，我们，他们，他，她，它，我，我们，他们，他，她，这个
- 感叹词(INT)-哎哟！哇！太好了！救命啊！哦！嘿！嗨！

这不是一项简单的任务，因为同一个词可能在不同的上下文中用在不同的句子中。然而，一旦你这样做了，你就可以创建许多有用的可视化工具，让你对数据集有更多的了解。

我将使用`nltk`来做词性标注，但是也有其他做得很好的库（`spacy`，`textblob`）。

让我们看一个例子。

注意：我们可以在这里观察到各种依赖标签。例如，`DET`标签表示限定词“the”和名词“stories”之间的关系。

```py
import nltk
sentence="The greatest comeback stories in 2019"
tokens=word_tokenize(sentence)
nltk.pos_tag(tokens)
```

![nltk pos tagging](img/5f5bebdd3b7c614d899a72b5012ce351.png)

```py
doc = nlp('The greatest comeback stories in 2019')
displacy.render(doc, style='dep', jupyter=True, options={'distance': 90})
```

你可以在这里查看依赖标签列表及其含义[。](https://web.archive.org/web/20220928195456/https://universaldependencies.org/u/dep/index.html)

好了，现在我们知道了什么是词性标注，让我们用它来研究我们的标题数据集。

你可以在这里查看依赖标签列表及其含义[。](https://web.archive.org/web/20220928195456/https://universaldependencies.org/u/dep/index.html)

我们可以清楚地看到，名词(NN)在新闻标题中占主导地位，其次是形容词(JJ)。这对于新闻文章来说是典型的，而对于艺术形式来说，更高的形容词(ADJ)频率可能发生得相当多。

```py
def pos(text):
    pos=nltk.pos_tag(word_tokenize(text))
    pos=list(map(list,zip(*pos)))[1]
    return pos

tags=news['headline_text'].apply(lambda x : pos(x))
tags=[x for l in tags for x in l]
counter=Counter(tags)

x,y=list(map(list,zip(*counter.most_common(7))))
sns.barplot(x=y,y=x)
```

[Code snippet that generates this chart](https://web.archive.org/web/20220928195456/https://ui.neptune.ai/o/neptune-ml/org/eda-nlp-tools/n/7-0-parts-of-speach-barchart-9140250c-50d2-4343-b5e2-b3f5fb9c2089/15b07733-f02d-4a7c-b2fc-05ecffdf3e7b)

你可以通过调查哪一个单数名词在新闻标题中最常见来深入了解这个问题。让我们来了解一下。

我们可以清楚地看到，名词(NN)在新闻标题中占主导地位，其次是形容词(JJ)。这对于新闻文章来说是典型的，而**对于艺术形式，更高的形容词(ADJ)频率**可能发生得相当多。

“战争”、“伊拉克”、“人”等名词在新闻标题中占据主导地位。您可以使用上面的函数可视化和检查其他词类。

```py
def get_adjs(text):
    adj=[]
    pos=nltk.pos_tag(word_tokenize(text))
    for word,tag in pos:
        if tag=='NN':
            adj.append(word)
    return adj

words=news['headline_text'].apply(lambda x : get_adjs(x))
words=[x for l in words for x in l]
counter=Counter(words)

x,y=list(map(list,zip(*counter.most_common(7))))
sns.barplot(x=y,y=x)
```

[Code snippet that generates this chart](https://web.archive.org/web/20220928195456/https://ui.neptune.ai/o/neptune-ml/org/eda-nlp-tools/n/7-1-most-common-part-of-speach-barchart-3f896e91-e21c-4ea7-811f-02acb497479f/a41302f3-8803-47ce-98e5-bb1a73eda5cc)

## 探索文本的复杂性

了解文本的可读性（难读性）以及什么类型的读者能够完全理解它是非常有益的。我们需要大学学历才能理解这个信息吗？还是一个一年级的学生就能清楚地明白重点是什么？

实际上，你可以在文档或文本上标注一个叫做可读性指数的数字。**可读性指数是一个数值，表示阅读和理解文本的难易程度。**

有许多可读性分数公式可用于英语。一些最突出的例子是：

| 可读性测试 | 解释 | 公式 |
| --- | --- | --- |
| 自动化可读性索引 | 输出是理解一篇文章所需的美国等级水平的近似表示。 | `ARI = 4.71 * (字符/单词) + 0.5 * (单词/句子) - 21.43` |
| 轻松阅读(FRE) | 更高的分数表示材料更容易阅读，更低的数字表示更难阅读的段落：–0-30 岁大学 –50-60 岁高中 –60 岁+四年级 | `FRE = 206.835 - 1.015 * (总字数/总句子数) - 84.6 * (总音节数/总字数)` |
| FleschKincaid 等级级别(FKGL) | 结果是一个与美国年级水平相对应的数字。 | `FKGL = 0.39 * (总字数/总句子数) + 11.8 * (总音节数/总字数) - 15.59` |
| GFI | 结果是一个与美国年级水平相对应的数字。 | `GFI = 0.4 * (单词/句子) + 100 * (复合词/单词)` |

`Textstat`是一个很酷的 Python 库，它提供了所有这些文本统计计算方法的实现。让我们用`Textstat`来实现 Flesch 阅读容易指数。

现在，您可以绘制分数的直方图并可视化输出。

[Textstat](https://web.archive.org/web/20220928195456/https://github.com/shivam5992/textstat)是一个很酷的 Python 库，它提供了所有这些文本统计计算方法的实现。让我们用`Textstat`来实现 Flesch 阅读容易指数。

几乎所有的可读性分数都在 60 分以上。这意味着一个普通的 11 岁学生可以阅读和理解新闻标题。让我们检查可读性分数低于 5 分的所有新闻标题。

```py
from textstat import flesch_reading_ease

news['headline_text'].\
   apply(lambda x : flesch_reading_ease(x)).hist()
```

[Code snippet that generates this chart](https://web.archive.org/web/20220928195456/https://ui.neptune.ai/o/neptune-ml/org/eda-nlp-tools/n/8-0-text-complexity-histogram-b00e38f2-5710-4efe-85c2-77b6366dbe3b/b6b8dd8f-3ec6-4fd1-a548-7daf889444e5)

你可以在新闻标题中看到一些复杂的词汇，如“投降”、“过渡”、“诱捕”等。这些话可能导致分数降到了 5 分以下。

## 最后的想法

```py
x=[i for i in range(len(reading)) if reading[i]<5]
news.iloc[x]['headline_text'].head()
```

![text complexity](img/96c37e278f3727b9be66d06aadceb096.png)

在本文中，我们讨论并实现了针对文本数据的各种探索性数据分析方法。有些很常见，有些不太为人所知，但所有这些都是对您的数据探索工具包的巨大补充。

希望您会发现其中一些对您当前和未来的项目有用。

为了使数据探索更加容易，我创建了一个**“自然语言处理探索性数据分析模板”**，您可以在工作中使用它。

希望您会发现其中一些对您当前和未来的项目有用。

为了使数据探索更加容易，我创建了一个**“自然语言处理探索性数据分析模板”**，您可以在工作中使用它。

[Get exploratory data analysis for Natural Language Processing template](https://web.archive.org/web/20220928195456/https://ui.neptune.ai/o/neptune-ml/org/eda-nlp-tools/n/8-0-text-complexity-histogram-b00e38f2-5710-4efe-85c2-77b6366dbe3b/95b28cf3-a123-4104-bdd9-358e123b8a58)

此外，正如您可能已经看到的，对于本文中的每个图表，都有一个代码片段来创建它。只需点击图表下方的按钮。

探索愉快！

沙胡尔 ES

数据科学家，非常熟悉机器学习、NLP 和音频处理领域。他是 Kaggle 大师，也喜欢做开源。

### 阅读下一篇

## 如何构建和管理自然语言处理(NLP)项目

Dhruvil Karani | 发布于 2020 年 10 月 12 日

如果说我在 ML 行业工作中学到了什么的话，那就是：**机器学习项目很乱。**

这并不是说人们不想把事情组织起来，只是在项目过程中有很多事情很难组织和管理。

你可以从头开始，但有些事情会阻碍你。

一些典型的原因是：

- 笔记本中的快速数据探索，
- 取自 github 上的研究报告的模型代码，
- 当一切都已设置好时，添加新的数据集，
- 发现了数据质量问题并且需要重新标记数据，
- 团队中的某个人“只是快速地尝试了一些东西”，并且在没有告诉任何人的情况下改变了训练参数（通过`argparse`传递），
- 从高层推动将原型转化为产品“仅此一次”。

多年来，作为一名机器学习工程师，我学到了一堆**可以帮助你保持在事物的顶端，并检查你的 NLP 项目的东西**（就像你真的可以检查 ML 项目一样：）。

在这篇文章中，我将分享我在从事各种数据科学项目时学到的关键指针、指南、技巧和诀窍。许多东西在任何 ML 项目中都是有价值的，但有些是 NLP 特有的。

多年来，作为一名机器学习工程师，我学到了一堆**可以帮助你保持在事物的顶端，并检查你的 NLP 项目的东西**（就像你真的可以检查 ML 项目一样：）。

在这篇文章中，我将分享我在从事各种数据科学项目时学到的关键指针、指南、技巧和诀窍。许多东西在任何 ML 项目中都是有价值的，但有些是 NLP 特有的。

[继续阅读 ->](/web/20220928195456/https://neptune.ai/blog/how-to-structure-and-manage-nlp-projects-templates)

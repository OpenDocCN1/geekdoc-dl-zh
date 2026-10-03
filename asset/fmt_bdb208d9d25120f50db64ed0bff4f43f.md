
## 12.2 关联规则分析

输出确认我们生成了 764 个频繁项集，并且最小置信度阈值为 0.3 时生成了 69 条规则。请注意，倒数第三行代码将规则过滤，仅关注结果为 `Detractor=True` 的规则。这种过滤提供了一种简便的方法，让我们聚焦于可能对客户产生不利影响的问题。表 12.2 摘录了通过此过滤器的前五条规则。

**表 12.2 ■ 结果为 Detractor=True 的规则摘录**

| 前件 | 后件 | 支持度 | 置信度 | 提升度 |
|---|---|---|---|---|
| `{Blue}` | `{Detractor=True}` | 0.253882 | 0.371837 | 1.259414 |
| `{Female}` | `{Detractor=True}` | 0.182312 | 0.322912 | 1.093705 |
| `{Personal Travel}` | `{Detractor=True}` | 0.193062 | 0.627092 | 2.123965 |
| `{Price_Sensitivity=2}` | `{Detractor=True}` | 0.095736 | 0.344484 | 1.166769 |
| `{no_shopping}` | `{Detractor=True}` | 0.180451 | 0.315887 | 1.06991 |

结果（后件）都相同，因为我们应用了过滤。所有这些规则的提升度（`lift`）都大于 1。我们可以看到与客户成为 `Detractor` 相关的一些属性，例如价格敏感度和不在机场购物。在报告此类发现时，重要的是要记住我们不能做出任何因果陈述。价格敏感的客户不在机场购物是合理的，因为那里的价格更高，但我们不知道这些属性中的任何一个是否会导致一个人成为 `Detractor`。这些属性之间的联系可能要复杂得多。

为了结束本节，让我们绘制一个支持度/置信度和提升度图：

```python
support = rules['support'].tolist()
confidence = rules['confidence'].tolist()
lift = rules['lift'].tolist()
plt.scatter(support, confidence, c=lift, alpha=0.5,
            marker="*", cmap='Blues')
plt.xlabel('support')
plt.ylabel('confidence')
plt.savefig('Figure12_6.pdf',dpi=300,bbox_inches='tight')
plt.show()
```

此代码生成了图 12.6 所示的图表。该图显示了高置信度和低置信度规则的明显分离模式。

## 图 12.6 ■ 结果为 Detractor=True 的关联规则的支持度、置信度和提升度

![](img/583255821c98c4efa6f09a83af3cb6ac_257_0.png)

你可能已经注意到，通过将结果设置为 `Detractor=True`，我们进行了一种无监督的数据挖掘分析，这可以为有监督的分析突出一些有前景的预测变量。以下代码显示了提升度最高的规则的前件：

```python
rules.sort_values(by='lift',
                  ascending=False).antecedents.head(1)
(Blue, Female, no_shopping, PersonalTravel)
```

这条高提升度规则的前件包括常旅客身份（`Blue`）、性别（女性）、机场购物行为（`no_shopping`）和旅行类型（`Personal_Travel`）。这些预测变量可以在后续的有监督分析中进行探索。这个简单的例子表明，无监督和有监督的数据挖掘技术并非互斥，而是可以相互补充。

### 章节挑战

1. GitHub 仓库包含了本章早期介绍但未完全分析的完整杂货数据集。准备数据进行分析，并检查关联规则分析。对于最小支持度设置为 0.1 的频繁项集，置信度最高的规则是什么？
2. 继续分析杂货数据，找出提升度最高的关联规则。
3. 过滤练习 1 中的关联规则，仅关注最小置信度为 0.5 的规则。这样的规则有多少条？
4. 绘制上一个问题的规则集。确保在 X 轴上显示支持度，Y 轴上显示置信度，并用阴影显示提升度水平。描述你看到的模式。
5. 对杂货数据集进行新的分析，这次强制结果为 `{Milk}`，使用最小支持度 0.1 和最小置信度 0.75。报告生成了多少条规则，创建规则图，并报告最大提升度值。
6. 过滤上一个问题创建的规则集，专注于高提升度规则。根据最大提升度值选择一个过滤值，使得报告的规则少于 10 条。
7. 基于上一个问题生成的较小的高提升度规则集，报告最复杂的规则（即前件中包含最多项的规则）。确保报告该规则的支持度、置信度和提升度。用你自己的话描述该规则的含义以及为什么它是合理的。
8. 使用在线笔记本中的代码，对航空乘客数据进行完整的关联规则分析。不要专注于 `Detractor=True`，而是过滤规则为 `Detractor=False`，并报告你获得的最高提升度规则。

![](img/583255821c98c4efa6f09a83af3cb6ac_259_0.png)

## 13 智慧之言：进行文本分析

### 学习目标

- 访问和分析非结构化数据。
- 演示使用词云访问和分析非结构化数据。
- 应用 Python 库进行基本文本挖掘。
- 编写并使用情感分析文本挖掘技术。
- 编写并使用主题建模技术。

### 非结构化数据

前面的章节侧重于分析高度结构化的数据集。这包括数值和分类数据类型。对于高度结构化的数据集，我们通常有一组变量作为列，一组观测值作为行，其中每行在大多数或所有列中都包含值。我们的诊断和可视化侧重于理解每个变量，以便于分析和解释。

本章将转换方向，侧重于处理那些不提供如此方便、有序数据结构的数据集。属于此类别的三种主要数据类型是图像、视频和文本。在本章中，我们将只关注第三种类型。文本数据无处不在，可以包括书籍、新闻文章、演讲、讨论板和网页。文本的其他来源包括社交媒体平台以及产品和服务评论平台。公司经常向客户提供调查问卷，有时这些调查问卷包含文本框，客户可以在其中输入更详细的回复。这些“自然语言”文本可以为理解人们提供宝贵的信息来源。最后，对话引擎（也称为“聊天机器人”）激增，它们与人们进行基于文本的对话，这些交互产生的文本也可能包含有用信息。

那么，让我们开始探索自然语言文本数据。本章开头的图片展示了文本数据集的诊断可视化示例。该可视化是一个词云，以一篇著名演讲作为输入。词云看起来很有趣，但它们也包含有用的诊断信息。图中单词的几何排列完全是随机的，并且部分是为了取悦眼睛而设计和组织的。每个单词的字体大小传达了其在呈现给词云绘图代码的语料库中的重要性度量。“语料库”一词来自拉丁语“body”，文本分析人员用它来指代一组文本材料，通常由多个文档组成。在思考文本数据的语料库时，一组文档可以是任何东西：网页、计算机上的文字处理文档、一组推文或一组政府报告。在大多数情况下，文本分析人员检查的语料库中所有文档都属于同一类型。对公司感兴趣的语料库的一个例子是收集 1,000 份关于其某一产品的书面客户评论。在同一个语料库中混合不同类型的文本是罕见的——例如，我们通常不希望在同一个语料库中混合客户评论和税务披露文件。

与直方图和散点图等可视化类似，词云在试图快速理解某些文本数据时非常有用。当我们想要快速概览一篇演讲或文章时，词云会突出显示出现频率最高的单词。在本章中，我们将使用一些 Python 代码来研究一篇演讲的文本，并创建一个像本章开头所示的词云。在开始使用 Python 库之前，我们需要读入一个文本源。作为一个例子，我们将探索苏珊·B·安东尼的一篇著名历史演讲。1920 年之前，美国女性在联邦选举中缺乏投票权。著名女权主义者苏珊·B·安东尼在 1872 年总统选举中因投票（当时是非法行为）被捕后公开发表演讲。你可以在 http://www.historyplace.com/speeches/anthony.htm 阅读这篇演讲。我们可以使用 Python 直接从该网页读取文本。

### 读取文本文件

要开始我们的新项目，首先需要完成的任务是导入我们想要分析的文本。正如你所了解的，将数据读入 Python 有多种不同的方法。到目前为止，我们已经使用了读取 CSV 文件以及其他几种擅长存储结构化数据的格式的技术。如果我们想读取非结构化（基于文本的）数据，则需要一些新的函数，特别是当我们要从网页中提取文本时。

如下一个单元格所示，我们可以直接从网页读取内容到 Python 字符串中。如果你曾经查看过网页的最原始形式，就会知道它充满了特殊的标签，称为“标签”，这些标签使你的浏览器能够正确显示和格式化页面。这些标签是计算机语言的一部分，称为超文本标记语言（HTML）。我们必须处理 HTML，通过移除标签将其转换为简单文本。为此，我们可以使用 `urllib` 库来读取网页，并使用 `BeautifulSoup` 库来去除 HTML 标签。

```python
from urllib.request import urlopen
url = 'http://www.historyplace.com/speeches/anthony.htm'
html = urlopen(url).read()
html
b'<!doctypehtml>\n<html>\n<head>\n<metacharset="utf-8">\n

from bs4 import BeautifulSoup
soup = BeautifulSoup(html, features="html.parser")
for script in soup(["script", "style"]):
    script.extract()
text = soup.body.get_text(separator='\n', strip=True)
text
'In the 1800s, women in the United States had few legal rights and did\n not have the right to vote. This speech was given by Susan B. Anthony after\n her arrest for casting an illegal vote in the presidential election of\n 1872. She was tried and then fined $100 but refused to pay.\nFriends and fellow citizens: I stand before you tonight under indictment\n for the alleged crime of having voted at the last presidential election. . .'
```

第一段代码使用 `urlopen` 的 `read()` 方法从指定网页中提取文本。第二段代码实例化一个 `BeautifulSoup` 对象，并用我们从网页读取的 HTML 副本初始化它。然后我们有一个 `for` 循环，使用 `extract()` 函数移除我们不需要的网页编码元素。最后，我们使用 `get_text()` 方法从网页主体中提取文本。请注意，该代码单元格末尾显示的文本已被截断：在你的 Python 环境中，你可能会看到更多演讲内容，尽管不一定是完整的演讲。然而，你可以清楚地看到，所有的 HTML 标签都已被去除，只留下了演讲的纯文本以及一些不需要的额外空格和换行符。我们也可以轻松地移除这些，通过使用一个标点符号列表，该列表可以从 `string` 库中导入：

```python
import string
for s in string.punctuation:
    text = text.replace(s, '')
words = text.split()
words = [word.lower() for word in words]
words = words[:-149] # Trim out the bottom of the web page
words[:10]
['in', 'the', '1800s', 'women', 'in', 'the', 'united', 'states', 'had', 'few']
```

在这些步骤中，我们导入了 `string` 包，使用 `for` 循环移除了标点符号，通过空格将文本分割成单个单词，并将所有内容转换为小写。最后一步是文本分析人员称为“规范化”的过程，它被有意地用来使每个单词保持一致。结果是一个列表，其中每个元素包含一个字符串。当你检查列表的前 10 个元素时，可以看到每个元素都是一个包含字母和数字的字符串。分析人员通常将这些元素称为“标记”。

### 创建词云

请记住，文本挖掘专注于从文本语料库（“语料库”是 corpus 的复数形式）中提取有用的分析信息。虽然有些人将“文本挖掘”和“自然语言处理”这两个术语互换使用，但其中存在值得记住的差异。首先，文本挖掘中的“挖掘”部分指的是一个分析实践领域，它在大型数据集中寻找模式，或者有些人称之为数据库中的“知识发现”。相比之下，自然语言处理反映了对理解如何编程（或如何自行学习）机器以理解和/或产生人类语言的兴趣。从另一个角度思考差异，自然语言处理倾向于维护和使用语言信息，因此将文本组织成其语法组成部分，如名词、动词、形容词和副词。文本挖掘通常专注于分析文本的统计方法，使用涉及计算标记出现频率的策略，无论它们代表的词性或在句子中出现的顺序如何。词云是词频的图形化表示，因此作为文本挖掘分析的起点很有帮助。

在我们创建词云之前，我们应该过滤我们的标记流。为电子数据库开发早期搜索引擎的研究人员发现，像“the”、“a”和“an”这样的词在文本的许多不同部分出现得如此频繁，以至于它们干扰了搜索引擎的创建。相比之下，文档中出现的独特名词、动词和形容词在将文档与语料库中的其他文档区分开来方面做得更好，因此研究人员决定应该过滤掉所有简短、常用的词。术语“停用词”似乎起源于 20 世纪 60 年代，表示计算机处理系统会停止使用的词，因为它们在数据处理任务中意义不大。在大多数语言中，停用词不承载太多意义，尽管它们在口语和写作中显然扮演着重要角色。

如果我们未能从标记流中移除停用词，我们的词云将不会有帮助。例如，“the”通常是任何英语文本语料库中出现频率最高的词。如果我们的词云中间有一个巨大的 THE，它将无法帮助我们理解苏珊·B·安东尼的演讲。作为制作词云的准备，让我们过滤掉停用词：

```python
from collections import Counter
Counter(words).most_common(4)
[('the', 54), ('of', 32), ('to', 25), ('and', 21)]

import nltk
from nltk.corpus import stopwords
# You might also have to download the stopwords
nltk.download('stopwords')
stop_words = stopwords.words('english')
words = [w for w in words if not w in stop_words]
# look at top 5 most freq terms
Counter(words).most_common(4)
[('women', 8), ('states', 6), ('citizens', 6), ('united', 5)]
```

在这里的第一步中，我们使用 `Counter` 类来检查最频繁出现的词。正如我们所预测的，像“the”这样的停用词位于列表顶部。然后我们下载并使用来自自然语言工具包（NLTK）的停用词列表来过滤标记流中的所有停用词。NLTK 是 Python 库中的主力工具，它包含了文本分析人员经常使用的数百种有用资源。在代码的最后一行，第二次调用 `Counter()` 确认我们已经消除了停用词，留下了更相关的标记，如“women”和“states”作为最常出现的词。

现在我们准备好生成词云了。我们可以为此目的使用 `WordCloud` 库：

```python
from wordcloud import WordCloud
wordcloud=WordCloud(colormap="Blues",\n                    background_color="white",max_words=40)
sentence = ' '.join(words)
wordcloud.generate(sentence)
wordcloud.to_image()
```

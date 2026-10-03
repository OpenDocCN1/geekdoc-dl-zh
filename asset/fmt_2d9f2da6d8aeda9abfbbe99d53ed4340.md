
导入`WordCloud`包后，我们实例化一个`WordCloud`对象，提供参数来指定颜色和最大单词数。当我们调用此对象生成词云时，它期望一个单独的文本字符串而不是标记列表，因此下一行代码将标记重新连接成一个长字符串，每个单词之间用空格分隔。最后，我们使用`wordcloud`对象上的`generate()`方法处理文本，并使用`to_image()`方法显示结果图，生成如图13.1所示的图形。

词云代表了开始检查文本数据语料库时的重要第一步。在更复杂的数据集中，词云将有助于找出干扰词，例如拼写错误或首字母缩写词，你可能希望在进一步分析之前过滤掉它们。这个基本的词云看起来不错，因此我们现在将采取下一个分析步骤，使用另一种称为“情感分析”的文本数据技术。

## 情感分析

情感分析听起来很复杂，事实上，有很多方法可以进行情感分析，但我们将使用一种基于查找和计算关键词的简单策略。我们的过程将使用一个名为“效价感知词典和情感推理器”（VADER）的库中的正面和负面词汇典。开发VADER的研究人员将注意力集中在分析短文本片段上，例如在社交媒体帖子。VADER软件后来被集成到NLTK中，使我们能够方便地使用它。

作为进行情感分析之前的预处理步骤，我们可以将苏珊·B·安东尼的演讲分成句子，并假设她将每个句子作为单独的社交媒体帖子发送。在分析文本时，由你来决定多大的文本块代表一个单一的分析单元。常见的分析单元包括句子、段落、帖子、章节或完整文档。选择主要取决于分析目标：如果我们逐段分析一本书，我们将学到与逐章分析不同的东西。我们将使用NLTK的句子分词器，它又依赖于同样来自NLTK库的逐词分词器，称为“punkt”。Punkt是德语中句点或点字符的单词，导致punkt代码开发的原始论文的作者来自德国波鸿的一所大学。

```python
nltk.download('punkt')

text = soup.body.get_text(separator='\n', strip=True)

text = text.replace('\n', ' ')

sentlist = nltk.sent_tokenize(text)

# Remove the end matter of the web page
sentlist = sentlist[:-3]

print(sentlist[2])
print(sentlist[5])
```

她被审判，然后被罚款100美元，但拒绝支付。
联邦宪法的序言写道：“我们美利坚合众国人民，为了建立一个更完善的联邦，树立正义……

让我们回顾一下我们所做的。下载了punkt分词器后，我们回到了包含网页的`soup`对象，并用它来重新创建我们的大文本字符串。我们必须这样做，因为我们之前为词云做的准备工作从文本字符串中去掉了标点符号，没有留下任何信号来帮助句子分词器将文本分成句子。接下来，我们过滤掉了换行符，因为这些有时会混淆句子分词器。然后我们调用了NLTK的句子分词器，它返回了一个文本字符串列表，其中每个字符串包含一个句子。网页的页脚中有一堆不属于演讲内容的东西，所以我们从列表中删除了最后三个句子。最后，我们展示了列表中的两个句子。此时，我们准备实例化一个VADER对象并分析每个句子的情感：

```python
from nltk.sentiment.vader import SentimentIntensityAnalyzer

nltk.download('vader_lexicon')

sia = SentimentIntensityAnalyzer()

sentiment_list = [] # Start an empty list

for sent in sentlist:
    sentiment = sia.polarity_scores(sent)
    sentiment_list.append(sentiment['compound'])

sentiment_list[2], sentiment_list[5]
```

`(-0.5267, 0.9802)`

这里的第二行代码下载了VADER完成其工作所需的词典。“词典”是一种特殊的字典，包含对某种分析有用的额外信息。在这种情况下，VADER词典包含一个常用词及其情感分数的字典。词典中的每个情感分数都是由一组人类评分员开发的，他们就一个介于–4和+4之间的分数达成一致。在下一行代码中，我们实例化了情感分析器。然后我们在一个`for`循环中使用分析器来处理列表中的每个句子。每次我们调用`polarity_scores()`方法时，我们都会得到句子中正面、中性和负面特征的百分比，以及一个称为“compound”的整体情感分数。复合分数考虑了句子的所有正面和负面特征，然后计算出一个介于–1和+1之间的结果。从代码块末尾的结果中，我们可以看到我们报告了一个负面句子和一个正面句子的复合分数。这两个句子恰好是前面单元块中显示文本的那两个句子。负面句子包含“受审并被罚款但拒绝支付”，这是苏珊·B·安东尼的英勇之举，但在语言学上是一种负面情景。相比之下，宪法序言的第一句包含“完美的联邦”、“树立正义”以及其他几个VADER评分为强烈正面情感的崇高短语。

关于基于词典的情感分析，要记住的一件重要事情是，结果的性质和质量在很大程度上取决于词典的开发方式。我们不想使用VADER来分析季度收益报告，因为它的词典是为处理短文本段落而设计的，并且不包含各种各样的金融术语。幸运的是，还有其他情感分析方法可以探索，例如SentiWordNet评分（也可在NLTK中使用），当VADER不适用时，它可能适用。我们建议你在文本上尝试多种情感分析方法，并比较结果，看看哪个系统提供最有意义的输出。

也可以使用训练数据来开发自己的情感评分系统。要开始这个过程，你需要一个文本示例数据库，其中每个示例已经由人类评分员评分。网上有许多Python编码示例来演示如何完成此操作。一些情感系统，如VADER，也有方法可以让你向现有的情感词典中添加自己的自定义词。

## 主题建模

我们所做的情感分析快速而简单：我们使用NLTK内置的VADER情感评分系统处理了苏珊·B·安东尼演讲中的每个句子。虽然简单，但这种方法可以帮助我们对社交媒体帖子、短篇评论或其他简短文档的整体基调得出一些一般性结论。然而，要更深入地挖掘，我们需要使用统计技术来揭示语料库中各个文档的更多细节。

其中一类技术称为“主题建模”。主题建模创建一组词频的统计概况：集合中的每个概况称为一个“主题”，语料库中的每个文档都表示为这些主题的混合。就像我们做的基于词典的情感分析一样，主题建模使用词频来理解文档语料库。与情感分析不同，主题建模允许我们创建独特的词频概况。

为了使统计处理正常工作，每个主题实际上都包含语料库中每个词的一小部分贡献。然而，在一个好的主题模型中，某些词通过强烈贡献给该主题且仅贡献给该主题，使每个主题具有独特性。每个文档都被认为是所有主题的混合，但在一个好的模型中，每个文档仅由一个主题强烈代表。考虑图13.2中心显示的罗伯特·弗罗斯特诗歌《在一首诗中》的前两行。如果我们将诗歌的每一行视为一个文档，我们有一个包含两个文档和八个特征的语料库（特征是诗歌每行中的粗体词——停用词已被移除）。如果我们创建一个包含两个主题的主题模型，主题1包含术语“sentencing”、“goes”、“blithely”和“way”，每个权重为25%。主题1还包含单词“takes”、“playfully”、“objected”和“rhyme”，但这些权重都为零。主题2完全反转了这个权重系统。

给定这两个独特的词概况，我们可以说文档1（诗歌的第一行）由100%的主题1和0%的主题2组成。文档2由0%的主题1和100%的主题2组成。当然，更复杂的文档和术语集合永远不会这么简单。与这个有两个文档和两个主题的示例不同，我们也希望用相对较少的主题来表示一组文档——例如，用30个主题来表示1,000条餐厅评论。你可以想象将这种方法用于产品评论、网页或社交媒体帖子，以根据客户是投诉、赞扬、建议还是其他内容自动将这些文档分组。让我们将主题建模应用于苏珊·B·安东尼演讲的句子，看看我们得到什么：

注：摘自J. S. Saltz和J. M. Stanton所著的《Data Science for Business With R》，第315页。版权© 2022归Sage Publications所有。经许可转载。

```python
from sklearn.feature_extraction.text import CountVectorizer
from nltk.tokenize.casual import casual_tokenize
import string

for i, sent in enumerate(sentlist):
    sentlist[i] = "".join([ch for ch in sent if ch not in string.punctuation])

counter = CountVectorizer(min_df=2, max_df=0.9,
                          tokenizer=casual_tokenize,
                          stop_words='english')

countmatrix = counter.fit_transform(raw_documents=sentlist)

countmatrix.shape, type(countmatrix)
```

`((21, 29), scipy.sparse.csr.csr_matrix)`

在第一个`for`循环中，我们移除了标点符号——否则它们会出现在主题模型中。然后，我们实例化一个`CountVectorizer`，这是一个用于创建称为文档-词项矩阵的数据结构的类。在创建此类的实例时，我们创建了一个过滤器，规定一个词项必须至少出现在两个文档中，并且不超过所有文档的90%，才能被包含在数据结构中。这种策略可以防止只出现一次的超稀有词和倾向于出现在所有文档中的常见词。在这一步，我们还移除了所有停用词，例如“the”。最后，我们使用`fit_transform()`方法将句子列表输入到向量化器中，以生成文档-词项矩阵。最后的诊断信息显示，矩阵中有21个句子和29个词汇词（词项）。矩阵的每一行代表一个句子，每一列代表一个词项。矩阵的单元格包含每个词项在每个句子中出现的频率计数。

接下来，让我们运行一种称为潜在狄利克雷分配（LDA）的算法。该算法使用统计模型来创建主题，并分配主题-文档概率和主题-词项概率。标题中的“狄利克雷”指的是一种适合建模概率的统计分布。与许多其他建模技术一样，我们必须预先指定想要的主题数量。然而，在运行分析之前，我们不知道多少主题能产生好的结果。在接下来的代码中，我们运行三个不同的模型，分别包含四个、五个和六个主题，然后使用称为“困惑度”的指标在它们之间进行选择。我们希望困惑度尽可能小。选择四到六个主题的范围是基于经验的猜测：如果你不确定要测试的合适范围，可以轻松修改代码以筛选更大的可能性集合。同时请记住，对于任何给定的数据集，都没有完美的主题数量。我们希望在可解释性（通常主题数量较少时更容易）和拟合度（通常随着主题数量增加而提高）之间取得平衡。

```python
import pandas as pd

from sklearn.decomposition import LatentDirichletAllocation

countdf = pd.DataFrame.sparse.from_spmatrix(countmatrix,
                                            columns=counter.get_feature_names_out())

lda4 = LatentDirichletAllocation(n_components=4,
                                random_state=1)
lda4.fit_transform(countdf)

lda5 = LatentDirichletAllocation(n_components=5,
                                random_state=1)
lda5.fit_transform(countdf)

lda6 = LatentDirichletAllocation(n_components=6,
                                random_state=1)
lda6.fit_transform(countdf)

lda4.perplexity(countdf)
lda5.perplexity(countdf)
lda6.perplexity(countdf)
```

`(53.27855793562065, 46.55818564847087, 59.758787095278464)`

我们首先将稀疏矩阵转换为`pandas` DataFrame，这是LDA算法期望接收的格式。然后我们实例化并运行包含四个、五个和六个主题的LDA。注意参数`random_state=1`的使用。这控制了随机数的序列，以使输出可重复。否则，由于LDA算法初始化时使用了随机数，每次运行你都会得到略有不同的结果。`fit_transform()`方法执行将主题模型拟合到数据的工作。在代码单元格的末尾，我们报告了每个模型生成的困惑度值。五个主题的困惑度分数略小，表明这可能是一个合理的选择。

主题建模过程产生两个大的系数矩阵，称为“beta”和“gamma”，它们共同定义了词项、主题和文档之间的连接方式。`beta`矩阵显示了词项和主题之间的连接，可以通过拟合后的LDA对象的`components_`属性来揭示（例如，`lda5.components_`）。`gamma`矩阵显示了主题和文档之间的连接，可以通过使用`transform()`方法并提供文档-词项矩阵作为输入来计算，例如，`lda5.transform(countdf)`。虽然专家分析师可能喜欢详细检查这些数值，但我们将采取更高级的方法，检查一个名为`pyLDAvis`的Python库生成的一些主题可视化。

```python
import pyLDAvis
import pyLDAvis.lda_model

pyLDAvis.enable_notebook()
pyLDAvis.lda_model.prepare(lda5, countmatrix, counter)
```

根据你的笔记本环境，你可能需要在尝试导入`pyLDAvis`包之前安装它。这里的第三行代码还执行了一些重要的设置工作，以便生成的图形能在笔记本环境中正确显示。最后，单元格的最后一行提供了`pyLDAvis`创建图13.3所示可视化所需的三个要素：LDA分析的输出对象（包含`beta`和`gamma`矩阵）、用作LDA过程输入的原始文档-词项矩阵，以及用于创建该文档-词项矩阵的向量化器函数。

图13.3显示了`pyLDAvis`生成的交互式显示的快照。此快照在左侧面板中描绘了五个主题中四个主题的分离和重要性，在右侧面板中显示了主题4的预测词频分布。在左侧，气泡越大，该主题在文档中出现的频率越高。气泡离其他气泡越远，该主题在其预期词频分布方面就越独特。请注意，图中主题的编号与计算分析中的主题编号不匹配，因为该包最初是为R创建的，R的索引从1开始而不是0。当你在笔记本中创建可视化时，可以使用图表顶部的按钮和滑块来更改显示。

在右侧面板中，最上面七个词的条形图中较深的部分显示了它们在当前主题中的普遍性，而每个条形图中较浅的部分显示了该词的整体普遍性。在这种情况下，主题4的独特性来自于`government`、`women`、`law`、`persons`、`state`、`shall`和`citizens`的组合。请记住，我们的分析将演讲的每个句子视为一个文档，像演讲结尾处的这个句子与主题4有很强的联系：“Being persons, then, women are citizens; and no State has a right to make any law, or to enforce any old law, that shall abridge their privileges or immunities.”

解释LDA分析的结果需要大量的人类判断力来理解构成一个主题的词列表。你可能需要向数据科学客户提供那种人类解释，但大多数文本分析师不会止步于此。如果你思考一下`gamma`矩阵包含的内容，我们列表中的每个文档都有一个基于其包含的每个主题特定值的独特指纹。在我们的例子中，21个句子中的每一个都有一个由五个浮点数（每个主题一个）组成的向量表示。当两个文档（在这种情况下是两个句子）在它们包含的词方面彼此相似时，它们的文档-主题向量也会相似。当两个文档不同时，它们的向量也会不同。

我们可以在后续分析中使用这些文档-主题向量（即`gamma`矩阵的内容）。`gamma`矩阵的每一列可能包含我们可用于其他目的的有趣信息。看看这段代码，将本章前面计算的情感分数与主题0的文档-主题向量相关联：

```python
import numpy as np

doc_topic = lda5.transform(countdf)

np.corrcoef(sentiment_list, [d[0] for d in doc_topic])
```

```
array([[1.       , 0.66593129],
       [0.66593129, 1.       ]])
```

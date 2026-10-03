
为了了解我们如何使用温度来影响生成的文本，让我们通过在`generate()`函数中设置温度参数来使用$T = 2$进行采样（我们将在下一节解释`top_k`参数的含义）：

```
output_temp = model.generate(input_ids, max_length=max_length, do_sample=True,
                           temperature=2.0, top_k=0)
print(tokenizer.decode(output_temp[0]))
```

一项令人震惊的发现是，科学家在安第斯山脉一个偏远、此前未被探索的山谷中，发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

虽然车站不是主角接收彭加拉怀旧小食

⁵ 如果你了解一些物理学，你可能会认出它与玻尔兹曼分布有惊人的相似之处。

Jenny loclonju AgreementCON irrational ◆rite Continent seaf A jer Turner

Dorbecue WILL Pumpkin mere Thatvernuildagain YoAniamond disse *

Runewitingkusstemprop});b zo coachinginventorymodules deflation press

Vaticanpres Wrestling chargesThingsctureddong Ty physician PET KimBi66 graz Oz

at aff da temporou MD6 radi iter

我们可以清楚地看到，高温度产生了大部分是胡言乱语的文本；通过强调稀有词元，我们导致模型创造了奇怪的语法和相当多的生造词！让我们看看如果降低温度会发生什么：

```
output_temp = model.generate(input_ids, max_length=max_length, do_sample=True,
                           temperature=0.5, top_k=0)
print(tokenizer.decode(output_temp[0]))
```

一项令人震惊的发现是，科学家在安第斯山脉一个偏远、此前未被探索的山谷中，发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

科学家们当时正在寻找神秘声音的来源，那声音让动物们又哭又笑。

这些独角兽生活在安第斯山脉一个偏远的山谷里

> “当我们第一次听到动物的叫声时，我们以为是狮子或老虎，”阿根廷布宜诺斯艾利斯大学的研究人员路易斯·古兹曼说。

“但是当

这明显更加连贯，甚至还包含了另一所大学被归功于这一发现的引言！我们可以从温度中得出的主要教训是，它允许我们控制样本的质量，但在连贯性（低温度）和多样性（高温度）之间总是存在权衡，需要根据具体用例进行调整。

另一种调整连贯性和多样性之间权衡的方法是截断词汇表的分布。这允许我们使用温度自由地调整多样性，但在一个更有限的范围内，排除那些在上下文中过于奇怪的词（即低概率词）。主要有两种方法可以做到这一点：`top-k`和核（或`top-p`）采样。让我们来看看。

## Top-k和核采样

`Top-k`和核（`top-p`）采样是使用温度的两种流行替代或扩展方法。在这两种情况下，基本思想都是限制我们在每个时间步可以采样的可能词元的数量。为了了解这是如何工作的，让我们首先可视化模型在 $T = 1$ 时输出的累积概率分布，如图 5-6 所示。

让我们来仔细分析这些图表，因为它们包含大量信息。在上方的图中，我们可以看到 token 概率的直方图。它在 $10^{-8}$ 附近有一个峰值，在 $10^{-4}$ 附近有第二个较小的峰值，随后急剧下降，只有极少数 token 的概率介于 $10^{-2}$ 和 $10^{-1}$ 之间。观察此图，我们可以看到选择概率最高的 token（位于 $10^{-1}$ 处的孤立条形）的概率是十分之一。

![](img/5a3afccbac19a77dd92544d26c81e0e9_160_0.png)

图 5-6. 下一个 token 预测的概率分布（上）和按概率降序排列的 token 累积分布（下）

在下方的图中，我们按概率降序排列了 token，并计算了前 10,000 个 token 的累积和（GPT-2 的词汇表中总共有 50,257 个 token）。曲线表示选择前面任意一个 token 的概率。例如，选择概率最高的前 1,000 个 token 中任意一个的概率大约是 96%。我们看到概率迅速上升到 90% 以上，但只有在几千个 token 之后才饱和到接近 100%。该图显示，选择不在前 2,000 名之内的 token 的概率是百分之一。

尽管这些数字乍看之下可能很小，但它们变得重要是因为我们在生成文本时每个 token 都要采样一次。因此，即使只有百分之一或千分之一的概率，如果我们采样数百次，那么在某个时刻选中一个不太可能的 token 的概率就相当大——而在采样时选中这样的 token 会严重影响生成文本的质量。因此，我们通常希望避免这些非常不可能的 token。这就是 `top-k` 和 `top-p` 采样发挥作用的地方。

`top-k` 采样背后的思想是通过只从概率最高的 `k` 个 token 中进行采样来避免低概率的选择。这在分布的长尾上设置了一个固定的截断，并确保我们只从可能的选择中进行采样。回到图 5-6，`top-k` 采样相当于定义一条垂直线，并从左侧的 token 中进行采样。同样，`generate()` 函数提供了一种简单的方法来实现这一点，使用 `top_k` 参数：

```
output_topk = model.generate(input_ids, max_length=max_length, do_sample=True,
                           top_k=50)
print(tokenizer.decode(output_topk[0]))
```

在一个令人震惊的发现中，科学家在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

野生独角兽在卡哈马卡地区的安第斯山脉漫游，该地区与阿根廷接壤（图片：Alamy/Ecole Nationale Supérieure d'Histoire Naturelle）

研究人员在山谷中遇到了大约 50 只这样的动物。它们在那个位置如此偏远和孤立的地方生活了近一千年，以至于

这可以说是我们迄今为止生成的最像人类的文本。但我们如何选择 `k` 呢？`k` 的值是手动选择的，并且对于序列中的每个选择都是相同的，与实际的输出分布无关。我们可以通过查看一些文本质量指标来找到一个好的 `k` 值，我们将在下一章中探讨——但这种固定的截断可能并不令人满意。

另一种方法是使用动态截断。在 nucleus 或 `top-p` 采样中，我们不是选择一个固定的截断值，而是设置一个何时截断的条件。这个条件是当选择中达到某个概率质量时。假设我们将该值设置为 95%。然后我们按概率降序排列所有 token，并从列表顶部开始逐个添加 token，直到所选 token 的概率之和达到 95%。回到图 5-6，`p` 的值在累积概率和图上定义了一条水平线，我们只从该线以下的 token 中进行采样。根据输出分布，这可能只是一个（非常可能的）token 或一百个（更均等可能的）token。此时，您可能不会惊讶于 `generate()` 函数也提供了一个参数来激活 `top-p` 采样。让我们试试：

```
output_topp = model.generate(input_ids, max_length=max_length, do_sample=True,
                           top_p=0.90)
print(tokenizer.decode(output_topp[0]))
```

在一个令人震惊的发现中，科学家在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

科学家研究了这些动物的 DNA，并得出结论，这群独角兽是大约 5 万年前生活在阿根廷的一个史前种群的后裔。

根据科学分析，第一批迁移到南美洲的人类是在最后一个冰河时代结束后，从南非和澳大利亚迁移到安第斯山脉的。

自从它们迁徙以来，这些动物一直在适应

`Top-p` 采样也产生了一个连贯的故事，这次是关于从澳大利亚到南美洲的迁徙的新情节。您甚至可以结合两种采样方法，取两者之长。设置 `top_k=50` 和 `top_p=0.9` 对应于从最多 50 个 token 的池中选择概率质量为 90% 的 token 的规则。

![](img/5a3afccbac19a77dd92544d26c81e0e9_162_0.png)

我们也可以在使用采样时应用束搜索。我们不是贪婪地选择下一批候选 token，而是可以对它们进行采样，并以同样的方式构建束。

## 哪种解码方法最好？

不幸的是，没有普遍“最好”的解码方法。哪种方法最好将取决于您生成文本的任务性质。如果希望模型执行精确任务，如算术或回答特定问题，那么您应该降低温度或使用确定性方法，如贪婪搜索结合束搜索，以保证获得最可能的答案。如果希望模型生成更长的文本甚至有点创意，那么您应该切换到采样方法，提高温度或使用 `top-k` 和 nucleus 采样的混合。

## 结论

在本章中，我们探讨了文本生成，这与我们之前遇到的 NLU 任务非常不同。生成文本至少需要每个生成的 token 进行一次前向传播，如果使用束搜索则需要更多。这使得文本生成在计算上要求很高，并且需要合适的基础设施来大规模运行文本生成模型。此外，一个良好的解码策略，将模型的输出概率转换为离散的 token，可以提高文本质量。找到最佳的解码策略需要一些实验和对生成文本的主观评估。

然而，在实践中，我们不想仅凭直觉做出这些决定！与其他 NLP 任务一样，我们应该选择一个反映我们想要解决的问题的模型性能指标。毫不奇怪，有多种选择，我们将在下一章中遇到最常见的几种，届时我们将了解如何训练和评估一个用于文本摘要的模型。或者，如果您等不及想学习如何从头开始训练一个 GPT 类型的模型，您可以直接跳到第 10 章，我们在那里收集一个大型代码数据集，然后在其上训练一个自回归语言模型。

# 第 6 章

## 摘要

在某个时候，您可能需要总结一份文档，无论是研究文章、财务收益报告还是一系列电子邮件。仔细想想，这需要一系列能力，例如理解长段落、推理内容以及生成包含原始文档主要主题的流畅文本。此外，准确总结一篇新闻文章与总结一份法律合同非常不同，因此能够做到这一点需要高度的领域泛化能力。由于这些原因，文本摘要对于神经语言模型（包括 Transformer）来说是一项艰巨的任务。尽管存在这些挑战，文本摘要为领域专家提供了显著加快其工作流程的前景，并被企业用于精炼内部知识、总结合同、自动生成社交媒体发布内容等。

为了帮助您理解其中的挑战，本章将探讨如何利用预训练的 Transformer 来总结文档。摘要是经典的序列到序列（seq2seq）任务，具有输入文本和目标文本。正如我们在第 1 章中看到的，这是编码器-解码器 Transformer 的优势所在。

在本章中，我们将构建自己的编码器-解码器模型，将多人之间的对话精炼成简洁的摘要。但在我们开始之前，让我们先看看一个经典的摘要数据集：CNN/DailyMail 语料库。

### CNN/DailyMail 数据集

CNN/DailyMail 数据集由大约 30 万对新闻文章及其对应的摘要组成，摘自 CNN 和 DailyMail 附加在其文章上的要点。该数据集的一个重要方面是摘要具有*抽象性*而非*提取性*，这意味着它们由新句子组成，而非简单的摘录。该数据集可在Hub上获取；我们将使用3.0.0版本，这是一个为摘要任务设置的非匿名版本。我们可以像第4章中看到的那样，使用`version`关键字来选择版本。那么让我们深入了解一下：

```python
from datasets import load_dataset

dataset = load_dataset("cnn_dailymail", version="3.0.0")
print(f"Features: {dataset['train'].column_names}")
Features: ['article', 'highlights', 'id']
```

该数据集有三列：`article`包含新闻文章，`highlights`包含摘要，`id`用于唯一标识每篇文章。让我们看一篇节选文章：

```python
sample = dataset["train"][1]
print(f"""
Article (excerpt of 500 characters, total length: {len(sample["article"])}):
""")
print(sample["article"][:500])
print(f'\nSummary (length: {len(sample["highlights"])}):')
print(sample["highlights"])

Article (excerpt of 500 characters, total length: 3192):

(CNN) -- Usain Bolt rounded off the world championships Sunday by claiming his third gold in Moscow as he anchored Jamaica to victory in the men's 4x100m relay. The fastest man in the world charged clear of United States rival Justin Gatlin as the Jamaican quartet of Nesta Carter, Kemar Bailey-Cole, Nickel Ashmeade and Bolt won in 37.36 seconds. The U.S finished second in 37.56 seconds with Canada taking the bronze after Britain were disqualified for a faulty handover. The 26-year-old Bolt has n

Summary (length: 180):
Usain Bolt wins third gold of world championship .
Anchors Jamaica to 4x100m relay victory .
Eighth gold at the championships for Bolt .
Jamaica double up in women's 4x100m relay .
```

我们看到，与目标摘要相比，文章可能非常长；在这个特定案例中，长度差异达17倍。长文章对大多数 Transformer 模型构成了挑战，因为上下文大小通常限制在1000个 token 左右，相当于几段文本。处理摘要任务的标准但粗糙的方法是简单地截断超出模型上下文大小的文本。显然，文本末尾可能包含对摘要重要的信息，但目前我们需要接受模型架构的这一限制。

### 文本摘要流水线

让我们首先定性地查看前面示例的输出，看看一些最受欢迎的 Transformer 摘要模型的表现如何。尽管我们将探索的模型架构具有不同的最大输入大小，但我们将输入文本限制在2000个字符，以便所有模型具有相同的输入，从而使输出更具可比性：

```python
sample_text = dataset["train"][1]["article"][:2000]
# We'll collect the generated summaries of each model in a dictionary
summaries = {}
```

摘要的一个惯例是用换行符分隔摘要句子。我们可以在每个句号后添加换行符，但这种简单的启发式方法对于像“U.S.”或“U.N.”这样的字符串会失败。自然语言工具包（NLTK）包包含一个更复杂的算法，可以区分句子结尾和缩写中出现的标点符号：

```python
import nltk
from nltk.tokenize import sent_tokenize

nltk.download("punkt")

string = "The U.S. are a country. The U.N. is an organization."
sent_tokenize(string)

['The U.S. are a country.', 'The U.N. is an organization.']
```

在接下来的几节中，我们将加载几个大型模型。如果内存不足，你可以用较小的检查点（例如“gpt”、“t5-small”）替换大型模型，或者跳过本节，直接跳转到第154页的“在CNN/DailyMail数据集上评估PEGASUS”。

### 摘要基线

摘要新闻文章的一个常见基线是简单地取文章的前三句话。使用 NLTK 的句子分词器，我们可以轻松实现这样的基线：

```python
def three_sentence_summary(text):
    return "\n".join(sent_tokenize(text)[:3])

summaries["baseline"] = three_sentence_summary(sample_text)
```

#### GPT-2

我们在第5章中已经看到 GPT-2 如何在给定提示的情况下生成文本。该模型的一个令人惊讶的特性是，我们也可以通过简单地在输入文本末尾附加“TL;DR”来使用它生成摘要。表达式“TL;DR”（太长；没读）经常在 Reddit 等平台上使用，表示长帖子的简短版本。我们将通过使用🤗 Transformers 的`pipeline()`函数重新创建原始论文的程序来开始我们的摘要实验。我们创建一个文本生成流水线并加载大型 GPT-2 模型：

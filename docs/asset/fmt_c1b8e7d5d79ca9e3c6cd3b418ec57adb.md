

# 🍖🍲Recibrew！用深度学习预测食物成分！🍲🍖

> 原文：<https://pub.towardsai.net/recibrew-find-out-the-foods-ingredients-dbc2a4e37383?source=collection_archive---------2----------------------->

## [深度学习](https://towardsai.net/p/category/machine-learning/deep-learning)，[教程](https://towardsai.net/p/category/tutorial)

## 在 Pytorch Lightning 中实现的深度学习中使用 seq2seq 预测食品成分的▶️▶️循序渐进教程。◀️◀️

![](img/58629bc3ee4da7bceb675ed7a47c88ad.png)

照片由[丹金](https://unsplash.com/@danielcgold?utm_source=medium&utm_medium=referral)在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上拍摄

嗨，伙计们，欢迎来到我的新文章。距离上次写东西已经很久了。今天，我想写一写我的简单有趣的项目，叫做**配方酿酒师** (Recibrew)。Recipe Brewer 是我在空闲时间做的有趣项目之一，以满足我的好奇心。因此，我想尽可能诚实地分享我是如何完成这个有趣的小项目的😄。所以你可以复制和学习我做的东西。

# 概述

1. 介绍
2. 贮藏室ˌ仓库
3. 模型
4. 数据集、EDA 和数据预处理
5. 评估指标
6. 解码策略
7. 履行
8. 实验
9. 结果
10. 建议
11. 趣味配料生成器
12. 结论
13. 编后记

# 介绍

![](img/b455dee19148fb3c845e071ec3d6a953.png)

照片由 [Loija Nguyen](https://unsplash.com/@loija?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上拍摄

该项目是关于建立一个配料生成器应用程序。它是基于配方标题作为输入的配料预测器。我使用**深度学习**作为创建生成食谱名称的模型的方法。

当我妈妈做饭时，想知道用什么配料来做一些新的食物，这个想法就来了。然后我想，‘嗯，不如我建一个程序，可以从食物名称中提取配料。’既然我有开发一些深度学习(DL)应用的经验，为什么不从中获得乐趣呢，✌️.

总之，我想建立一个程序，它接收食物名称作为输入，并输出配料。下面是我想开发的一个例子:

```
Input : 'fried rice'
Model Output : '1 gr rice || 1 gr salt'
```

这篇文章将主要是关于在自然语言处理(NLP)中试验一些深度学习 **Seq2Seq** 架构。分别是**门控循环单元(GRU)+巴丹瑙注意**和**变压器**。因为我对它们在低参数下的性能很好奇，所以我把这些架构做得很小。它们每个都有几乎相似的参数(1M 左右)。稍后，我们将比较它们中的每一个，看看哪个架构是最好的。我还想介绍一些在 **Pytorch** 中开发深度学习应用的伟大工具，这就是 **Pytorch Lightning** 。我会告诉你让我的代码库更加结构化是多么有帮助。

本文的主要焦点将主要是一步一步地讲述如何实现和试验**配方酿造器**。这篇文章不会过多地讨论这个概念的细节。尽管如此，我还是会提供一些好的读物来帮助你更好地理解这个概念。如果你是新来的，不要担心！我将对这些概念进行温和的描述。如果你还不明白。不要担心！

这是我从一位医学大师那里得到的终极名言，它可能会让你精神振奋😆。

> 如果你不明白，不要担心
>
> ~吴恩达

# 贮藏室ˌ仓库

对于任何想深入研究代码的人来说，这里是存储库链接:

[](https://github.com/haryoa/ingredbrew.git) [## haryoa/ingredbrew

### 在 GitHub 上创建一个帐户，为 haryoa/ingredbrew 开发做贡献。

github.com](https://github.com/haryoa/ingredbrew.git)

几个注意事项:

* 源代码在' **recibrew** '中源代码主要用 Pytorch 写，用 Pytorch Lightning 包装。
* 存储库中的笔记本是构建代码库的“草稿本”。对于任何对我如何沮丧地实现我的想法感兴趣的人，请看笔记本。(EDA 除外)
* 要运行 GRU +巴赫达瑙注意力实验，请访问这个 [Colab 链接](https://colab.research.google.com/drive/1T_Bp_RSsNpp16wu001YF3REwAYkkD00d?usp=sharing)
* 要运行变压器实验，使用这个 [Colab 链接](https://colab.research.google.com/drive/1S91goRUhoSEu6JcflPuhhm55BUjBTC6g?usp=sharing)

# 模型

我在简介里说过，我用了 2 个 **Seq2Seq 架构**，分别是 **GRU +巴赫达瑙注意**和**变压器**。我将简要描述它们中的每一个。

## Seq2Seq

顾名思义，seq2seq 是深度学习中的一种架构“模式”，它接收顺序输入(文本、音频、视频)，也产生顺序输出(文本、音频、视频)。该架构主要包含**编码器**和**解码器**。**编码器**是一个深度学习模型，它对输入 seq2seq 进行编码，编码后的输入将由**解码器解码，以帮助产生输出序列。**解码器也是深度学习模型。请参见图像 0 以查看可视化效果。

实现 seq2seq 的一些示例:

1. **机器翻译**:输入源语言，输出目标语言
2. **摘要**:输入文章，输出文章摘要
3. **食品配料**:(本项目)

在本文中，我们将只探讨 **GRU** 和**变压器 seq2seq** 架构。

关于 seq2seq 的更多信息，可以看这个[链接](https://www.geeksforgeeks.org/seq2seq-model-in-machine-learning/)。

![](img/18c0827f96fea11c893503c35108553a.png)

图 0 : Seq2Seq 可视化

## GRU +注意 seq2seq

我建造的一个 **seq2seq** 由 **GRU** 编码器和 **GRU** 解码器组成，带有 **Bahdanau 注意**。我将在下面逐一介绍。

**门控循环单元(GRU)** 是 RNN 的变体，处理顺序(例如文本)输入。输入序列由**复位门**和**更新门**进行“门控”。**更新门**增加或删除序列中每一步的信息。同时，**复位门**决定在过去步骤中忘记多少信息。

如果你想了解更多关于 GRU 的细节，我建议你阅读这篇文章(感谢迈克尔·皮):

[](https://towardsdatascience.com/illustrated-guide-to-lstms-and-gru-s-a-step-by-step-explanation-44e9eb85bf21) [## LSTM 和 GRU 的图解指南:一步一步的解释

### 嗨，欢迎来到长短期记忆(LSTM)和门控循环单位(GRU)的图解指南。我是迈克尔…

towardsdatascience.com](https://towardsdatascience.com/illustrated-guide-to-lstms-and-gru-s-a-step-by-step-explanation-44e9eb85bf21)

**注意力，**简单来说，学习变量之间什么重要什么不重要来做一些任务。在情感分析任务中，当使用注意力时，它可能会学习使用什么令牌来使模型更容易学习。图 1 告诉我们一些例子，当看到一个单词对其他单词进行“自我关注”时。

直觉上，注意力是一种记住输入顺序的机制。在给定一个输出的情况下，它学习什么样的输入是最好的。给定单词，注意力选择性地决定需要什么输入。它可能会提高模型的性能。

![](img/ad9156e3c4d7d57a4ea70efaa000da18.png)

图 1:其他注意直观例子。

在我们的例子中，模型想要了解输入(源)和输出标记(目标)的重要性。这里有一些例子

```
Source : **fried** rice
Current token in target : **oil**
The model should learn that **oil** should become attentiveto the **fried** token in the **source.**
```

> **注**:
>
> 你用油来做油炸食品，对吗？告诉我，如果我错了，因为我在这方面一无所知 **XD。**

注意力公式如下:

![](img/9b9eb090e51d222e63b50bca5a07ed4d.png)

图二:注意力公式[来源:https://www . tensor flow . org/tutorials/text/NMT _ with _ attention](https://www.tensorflow.org/tutorials/text/nmt_with_attention)

我们使用 Bahdanau 的注意力公式。注意力的输入是作为**值(h_t)** 的源编码输出(编码器的输出)和作为**查询(h_s)的解码器 GRU 层的隐藏状态。** v，W 是学习到的参数。

要了解更多信息，我鼓励你阅读这篇关于注意力的技术细节的文章。

[](https://lilianweng.github.io/lil-log/2018/06/24/attention-attention.html) [## 注意？立正！

### 近年来，注意力已经成为深度学习社区中一个相当流行的概念和有用的工具。在这个…

lilianweng.github.io](https://lilianweng.github.io/lil-log/2018/06/24/attention-attention.html)

## 变压器序列 2 序列

变压器是**当前元炒作基础**深度学习架构。现有的 NLP 架构主要使用变压器作为基础架构。这种架构催生了很多芝麻街命名的深度学习架构，像伯特和 GPT。

**转换器**本身是一个 **seq2seq** 架构，由编码器和解码器端的几个**自关注层**组成(GRU seq2seq 在编码器和解码器端使用 GRU)。该变压器缓解了 GRU **需要等待每个顺序步骤的进程**的弱点。转换器同时处理它们中的每一个，使转换器能够并行化。

架构可视化如图 3 所示。关于 Transformer 如何工作更多信息，我强烈建议您访问这篇优秀的文章。

[](http://jalammar.github.io/illustrated-transformer/) [## 图示的变压器

### 讨论:黑客新闻(65 分，4 条评论)，Reddit r/MachineLearning (29 分，3 条评论)翻译…

jalammar.github.io](http://jalammar.github.io/illustrated-transformer/)

![](img/c18e6a094b65ce871476c8929da2ed33.png)

图 3:变形金刚在[注意你所需要的一切](https://papers.nips.cc/paper/7181-attention-is-all-you-need.pdf)

# 数据集、EDA 和数据预处理

## 资料组

![](img/21384d494f10f636e07bbbb3c1a4ad4f.png)

再见阿萨姆。来源:[维基百科](https://id.wikipedia.org/wiki/Berkas:Sayur_asem_vegetable_soup.jpg) ( CC BY-SA 2.0)

在这个项目中，我使用了一个食物食谱数据集。我试着在谷歌搜索食物食谱，在 **Kaggle** 找到了一个印尼食物食谱数据集。因为这是我想要的数据，所以我决定用它作为我项目的数据集。

数据集使用印度尼西亚语言。我试图用英语搜索数据集食物食谱，但我没有找到。所以，我放弃了，决定用印尼的。

不要担心语言。我将提供一些关于数据含义的解释(如有必要)。我想强调的是我做这个项目的过程。你可以把数据转换成你想要的其他食物食谱数据集。

这是数据集:

[](https://www.kaggle.com/canggih/indonesian-food-recipes) [## 印度尼西亚食物食谱

### 14000 份鸡肉、羊肉、牛肉、鸡蛋、豆腐、豆豉和鱼的食谱

www.kaggle.com](https://www.kaggle.com/canggih/indonesian-food-recipes)

在这个项目中，我探索和分析数据，以确定我处理什么样的数据。之后，我根据 seq2seq 模型的需要对数据进行了预处理。

## 探索性数据分析

我做的第一件事就是看数据的格式。数据在里面。csv '格式。所以我做了这个:

```
df = pd.read_csv("../data/raw/indonesia_food_recipe.csv")
```

以下是一些例子:

![](img/a0c7b42f9170e4552e7e8791cdb74c9a.png)

该数据包含'**标题**'、**配料**'、**步骤**'、**爱**'、**网址**'、【基本 _ 配料】。**Title’**是食物名称， **Steps** 是如何烹饪食物，Loves 是用户喜欢在网站中，“basic_ingredient”是制作食物所需的核心配料

> **注**
>
> (' ayam' ==鸡)。

因为这个项目是**‘预测配料给出食物名称’**此项目需要的列是“标题”、“成分”和“基本成分”。分割数据集需要“basic_ingredient”。

然后，我决定提取这些统计数据来回答这个描述性的问题:

1. 令牌数量
2. 唯一令牌的数量
3. 前 20 个频率唯一令牌

为此，我使用我的 python 包来提取它们中的每一个。我把它命名为 **Exploda(探索数据)。**该包提取数据的基本统计数据。

> 我的故事/观点
>
> 目前这个包是私有的。然而，如果有人对它感兴趣，我可能会想开源它。

**EDA 成分**

```
from exploda.explore import get_stat
result = get_stat(df, 'Ingredients', ['get_total_instances', 'get_value_counts_column_and_unique_token', 'get_sum_count_token',
                                      'get_stat_token'])
print('total_instance : ', result['get_total_instances'])
print('total token : ', result['get_sum_count_token'])
print('unique token : ', result['get_value_counts_column_and_unique_token']['total_unique'])
```

**输出:**

![](img/6a14b08b86165364bc2723c7297abb2f.png)

**数据集中前 20 个令牌**

```
[('1', 48903),
 ('2', 30534),
 ('bawang', 27729),
 ('secukupnya', 20039),
 ('merah', 16548),
 ('buah', 15676),
 ('siung', 14954),
 ('putih', 14403),
 ('3', 13590),
 ('garam', 12228),
 ('sdm', 11257),
 ('daun', 10905),
 ('4', 10013),
 ('sdt', 9542),
 ('cabe', 9451),
 ('5', 9141),
 ('gula', 7777),
 ('bumbu', 6922),
 ('air', 6892),
 ('iris', 6244)]
```

所以在数据集中，‘1’和‘2’出现的频率最高。它们可能是一种成分的数量(例如，1 件，2 公斤)。“王霸”或**洋葱是印度尼西亚一种相当常见的食材，其出现频率位居第三。**

总而言之，大多数前 20 个令牌是关于如何应用“secukupnya”(充分)、“buah”(水果)、1，2，3，4，5、sdm、SDT“iris”(切片)等成分的度量。

它还含有受欢迎的成分，如“王霸普提”(大蒜)、“王霸梅拉”(香葱)、“道恩”(叶子)、“卡布”(辣椒)、“古拉”(糖)、“空气”(水)。

**EDA 食品名称**


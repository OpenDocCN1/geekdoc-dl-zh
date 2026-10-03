
# Python Transformers 自然语言处理实用指南

## 托尼·斯内克

### 关于作者

托尼·斯内克获得美国大学计算机科学学士学位，以及美国大学工商管理学士学位。

他目前是韩国釜山49112，（国立）韩国海洋科学技术院数据信息学系的博士候选人。

他的研究兴趣包括社交网络分析、大数据、人工智能和机器人技术。

他获得了第15届多媒体信息技术与应用国际会议（MITA 2019）的最佳论文奖。

## 第一章：在Python中使用Transformer和Spacy进行命名实体识别

学习如何在Python中使用HuggingFace Transformers和spaCy库执行命名实体识别。

命名实体识别（NER）是一种典型的自然语言处理（NLP）任务，它能自动识别和识别给定文本中的预定义实体。人名、组织、日期和时间以及地点等实体是从无结构和无标签的原始文本中提取的有价值的信息。

在本教程结束时，你将能够在Python中使用HuggingFace Transformers和SpaCy对任何给定的英文文本执行命名实体识别；以下是生成的NER示例：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_5_0.png)

SpaCy是一个用于高级NLP的Python开源库。它基于最新研究构建，旨在用于现实世界的产品。我们将在SpaCy上使用两个NER模型，即常规的`en_core_web_sm`和Transformer模型`en_core_web_trf`。我们还将使用spaCy的NER可视化工具。

首先，让我们安装本教程所需的库。首先，安装transformers：

```
$ pip install --upgrade transformers sentencepiece
```

接下来，我们需要安装`spacy`和`spacy-transformers`。为此，我从`spacy-models`的发布页面获取了最新的`.whl`文件进行安装：

```
$ pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_trf-3.2.0/en_core_web_trf-3.2.0-py3-none-any.whl
```

当然，如果你在未来阅读本教程，请确保从[此页面](https://github.com/explosion/spacy-models/releases)获取最新版本，以防遇到上述命令的任何问题。

接下来，我们必须下载spaCy的`en_core_web_sm`常规模型：

```
$ python -m spacy download en_core_web_sm
```

`en_core_web_sm`是一个针对CPU优化的英文模型管道。它很小，只有13MB大小，并且在MIT许可证下。对于更大的模型，你可以使用`en_core_web_md`（中等大小）和`en_core_web_lg`（大模型）。

安装完成后，让我们开始编写代码：

```
import spacy
from transformers import *
```

在本教程中，我们将对从维基百科获取的这段文本执行NER：

```
# 来自维基百科的示例文本
text = """
Albert Einstein was a German-born theoretical physicist, widely acknowledged to be one of the greatest and most influential physicists of all time.
Einstein is best known for developing the theory of relativity, but he also made important contributions to the development of the theory of quantum mechanics.
Einstein was born in the German Empire, but moved to Switzerland in 1895, forsaking his German citizenship (as a subject of the Kingdom of Württemberg) the following year.
In 1897, at the age of 17, he enrolled in the mathematics and physics teaching diploma program at the Swiss Federal polytechnic school in Zürich, graduating in 1900
"""
```

### 使用Transformer进行NER

我们将使用HuggingFace Transformers的`pipeline` API来加载模型：

```
#### 加载为命名实体识别（NER）微调的BERT模型
ner = pipeline("ner", model="dslim/bert-base-NER")
```

我们使用的是一个在[CoNLL-2003命名实体识别数据集](https://huggingface.co/datasets/conll2003)上微调过的BERT模型（`bert-base-encased`）。你可以使用[dslim/bert-large-NER](https://huggingface.co/dslim/bert-large-NER)来获取此模型的更大版本。

让我们使用此模型提取我们文本中的实体：

```
#### 在transformer模型上执行推理
doc_ner = ner(text)
# 打印输出
```

#### doc_ner

输出：

```
[{'end': 7,
 'entity': 'B-PER',
 'index': 1,
 'score': 0.99949145,
 'start': 1,
 'word': 'Albert'},
{'end': 16,
 'entity': 'I-PER',
 'index': 2,
 'score': 0.998417,
 'start': 8,
 'word': 'Einstein'},
{'end': 29,
 'entity': 'B-MISC',
 'index': 5,
 'score': 0.99211043,
 'start': 23,
 'word': 'German'},
{'end': 158,
 'entity': 'B-PER',
 'index': 28,
 'score': 0.99736506,
 'start': 150,
 'word': 'Einstein'},
{'end': 318,
 'entity': 'B-PER',
 'index': 55,
 'score': 0.9977113,
 'start': 310,
 'word': 'Einstein'},
{'end': 341,
 'entity': 'B-LOC',
 'index': 60,
 'score': 0.50242233,
 'start': 335,
 'word': 'German'},
{'end': 348,
 'entity': 'I-LOC',
 'index': 61,
 'score': 0.95330054,
 'start': 342,
 'word': 'Empire'},
{'end': 374,
 'entity': 'B-LOC',
 'index': 66,
 'score': 0.99978524,
 'start': 363,
 'word': 'Switzerland'},
{'end': 404,
 'entity': 'B-MISC',
 'index': 74,
 'score': 0.9995827,
 'start': 398,
 'word': 'German'},
{'end': 460,
 'entity': 'B-LOC',
 'index': 84,
 'score': 0.9994709,
 'start': 449,
 'word': 'Württemberg'},
{'end': 590,
 'entity': 'B-MISC',
 'index': 111,
 'score': 0.9888771,
 'start': 585,
 'word': 'Swiss'},
{'end': 627,
 'entity': 'B-LOC',
 'index': 119,
 'score': 0.9977405,
 'start': 621,
 'word': 'Zürich'}]
```

如你所见，输出是一个字典列表，其中包含实体在文本中的起始和结束位置、预测分数、单词本身、索引以及实体名称。

该数据集的命名实体包括：

- `O`：命名实体之外。
- `B-MIS`：杂项实体的开始，紧接在另一个杂项实体之后。
- `I-MIS`：杂项实体。
- `B-PER`：人名的开始，紧接在另一个人名之后。
- `I-PER`：人名。
- `B-ORG`：组织的开始，紧接在另一个组织之后。
- `I-ORG`：组织。
- `B-LOC`：地点的开始，紧接在另一个地点之后。
- `I-LOC`：地点。

接下来，让我们创建一个使用 spaCy 可视化此 Python 字典的函数：

```
def get_entities_html(text, ner_result, title=None):
    """使用 SpaCy 可视化 NER"""
    ents = []
    for ent in ner_result:
        e = {}
        # 添加实体的起始和结束位置
        e["start"] = ent["start"]
        e["end"] = ent["end"]
        # 如果需要在标签中添加分数
        # e["label"] = f"{ent['entity']}-{ent['score']:.2f}"
        e["label"] = ent["entity"]
        if ents and -1 <= ent["start"] - ents[-1]["end"] <= 1 and ents[-1]["label"] == e["label"]:
            # 如果当前实体与前一个实体共享
            # 只需扩展实体的结束位置，而不是添加一个新的
            ents[-1]["end"] = e["end"]
            continue
        ents.append(e)
    # 构建 displacy.render() 方法所需的数据
    render_data = [
        {
            "text": text,
            "ents": ents,
            "title": title,
        }
    ]
    spacy.displacy.render(render_data, style="ent", manual=True,
                          jupyter=True)
```

上述函数使用 `spacy.displacy.render()` 函数来渲染提取了命名实体的文本。我们使用 `manual=True` 表示这是手动可视化，而不是 spaCy 文档。我们还将 `jupyter` 设置为 `True`，因为我们当前在 Jupyter notebook 或 Colab 中。

`for` 循环的全部目的是构建一个包含 `start` 和 `end` 位置以及实体标签的字典列表。我们还检查附近是否有相同的实体，以便将它们合并。

让我们调用它：

```
# 获取我们文本的 NER 的 HTML 表示
get_entities_html(text, doc_ner)
```

**AlbertB-PER EinsteinI-PER** 是一位出生于**德国B-MISC**的理论物理学家，被广泛认为是有史以来最伟大、最具影响力的物理学家之一。**EinsteinB-PER** 以发展相对论而闻名，但他也为量子力学理论的发展做出了重要贡献。**EinsteinB-PER** 出生于**德国B-LOC 帝国I-LOC**，但于 1895 年移居**瑞士B-LOC**，并于次年放弃了其**德国B-MISC**公民身份（作为**符腾堡王国B-LOC**的臣民）。1897 年，17 岁的他进入了**瑞士B-MISC**联邦理工学院在**苏黎世B-LOC**的数学和物理教学文凭课程，并于 1900 年毕业。

接下来，让我们加载另一个基于 roberta-large 的相对更大、更好的模型：

```
# 加载 roberta-large 模型
ner2 = pipeline("ner", model="xlm-roberta-large-finetuned-conll03-english")
```

执行推理：

```
#### 在此模型上执行推理
doc_ner2 = ner2(text)
```

可视化：

```
# 获取我们文本的 NER 的 HTML 表示
get_entities_html(text, doc_ner2)
```

**Albert EinsteinI-PER** 是一位出生于**德国I-MISC**的理论物理学家，被广泛认为是有史以来最伟大、最具影响力的物理学家之一。**EinsteinI-PER** 以发展相对论而闻名，但他也为量子力学理论的发展做出了重要贡献。**EinsteinI-PER** 出生于**德国帝国I-LOC**，但于 1895 年移居**瑞士I-LOC**，并于次年放弃了其**德国I-MISC**公民身份（作为**符腾堡王国I-LOC**的臣民）。1897 年，17 岁的他进入了**瑞士I-MISC 联邦I-ORG**理工学院在**苏黎世I-LOC**的数学和物理教学文凭课程，并于 1900 年毕业。

如你所见，现在情况有所改善，将阿尔伯特·爱因斯坦识别为一个单一实体，同时也识别了符腾堡王国。

还有很多其他模型也在相同的数据集上进行了微调。这是另一个：

```
# 加载另一个 roberta-large 模型
ner3 = pipeline("ner", model="Jean-Baptiste/roberta-large-ner-english")
#### 在此模型上执行推理
doc_ner3 = ner3(text)
# 获取我们文本的 NER 的 HTML 表示
get_entities_html(text, doc_ner3)
```

Albert EinsteinPER 是一位出生于德国MISC的理论物理学家，被广泛认为是有史以来最伟大、最具影响力的物理学家之一。EinsteinPER 以发展相对论而闻名，但他也为量子力学理论的发展做出了重要贡献。EinsteinPER 出生于德国帝国LOC，但于 1895 年移居瑞士LOC，并于次年放弃了其德国MISC公民身份（作为符腾堡王国LOC的臣民）。1897 年，17 岁的他进入了瑞士MISC 联邦ORG理工学院在苏黎世LOC的数学和物理教学文凭课程，并于 1900 年毕业。

然而，这个模型只有 PER、MISC、LOC 和 ORG 实体。SpaCy 会自动为熟悉的实体着色。

### 使用 SpaCy 进行 NER

要使用 SpaCy 执行 NER，我们必须首先使用 `spacy.load()` 函数加载模型：

```
#### 加载英文 CPU 优化管道
nlp = spacy.load("en_core_web_sm")
```

我们正在加载已下载的模型。请确保在加载之前下载了要使用的模型。接下来，让我们生成文档：

```
# 预测实体
doc = nlp(text)
```

然后进行可视化：

```
#### 以 jupyter 模式显示文档
spacy displacy.render(doc, style="ent", jupyter=True)
```

**Albert EinsteinPERSON** 是一位出生于**德国NORP**的理论物理学家，被广泛认为是有史以来最伟大、最具影响力的物理学家之一。**EinsteinPERSON** 以发展相对论而闻名，但他也为量子力学理论的发展做出了重要贡献**ORG**。**EinsteinPERSON** 出生于**德国帝国GPE**，但于 **1895DATE** 年移居**瑞士GPE**，并于次年**DATE**放弃了其**德国NORP**公民身份（作为**符腾堡王国GPE**的臣民）。在 **1897DATE** 年，**17DATE** 岁时，他进入了**瑞士NORP**联邦理工学院在**苏黎世GPE**的数学和物理教学文凭课程，并于 **1900DATE** 年毕业。

这个看起来好多了，而且实体数量（18个）比之前的多得多，即 <span style="color: #ff0000;">CARDINAL</span>、<span style="color: #ff0000;">DATE</span>、<span style="color: #ff0000;">EVENT</span>、<span style="color: #ff0000;">FAC</span>、<span style="color: #ff0000;">GPE</span>、<span style="color: #ff0000;">LANGUAGE</span>、<span style="color: #ff0000;">LAW</span>、<span style="color: #ff0000;">LOC</span>、<span style="color: #ff0000;">MONEY</span>、<span style="color: #ff0000;">NORP</span>、<span style="color: #ff0000;">ORDINAL</span>、<span style="color: #ff0000;">ORG</span>、<span style="color: #ff0000;">P</span>。



然而，量子力学被错误地标记为组织，因此让我们使用 `spaCy` 提供的 `Transformer` 模型：

```
#### 使用 spaCy 加载英文 transformer 管道 (roberta-base)
nlp_trf = spacy.load('en_core_web_trf')
```

让我们执行推理并可视化文本：

# 对模型执行推理

`doc_trf = nlp_trf(text)`

# 使用 jupyter 模式显示文档

`spacy.displacy.render(doc_trf, style="ent", jupyter=True)`

阿尔伯特·爱因斯坦是一位出生于德国的理论物理学家，被广泛认为是有史以来最伟大、最具影响力的物理学家之一。爱因斯坦因发展相对论而闻名，但他也为量子力学理论的发展做出了重要贡献。爱因斯坦出生于德意志帝国，但于1895年移居瑞士，并于次年放弃了德国公民身份（作为符腾堡王国的臣民）。1897年，17岁的他进入了苏黎世瑞士联邦理工学院的数学与物理教学文凭课程，并于1900年毕业。

这次瑞士联邦被标记为一个组织，尽管它并不完整（它应该是瑞士联邦理工学院），而量子力学不再是一个组织。

`en_core_web_trf` 模型的表现比之前的模型好得多。查看此表格，其中显示了 `spaCy` 提供的每个英语模型及其大小和评估指标：

| 模型名称 | 模型大小 | 精确率 | 召回率 | F分数 |

|---|---|---|---|---|

| `en_core_web_sm` | 13MB | 0.85 | 0.84 | 0.84 |

| `en_core_web_md` | 43MB | 0.85 | 0.84 | 0.84 |

| `en_core_web_lg` | 741MB | 0.86 | 0.85 | 0.85 |

| `en_core_web_trf` | 438MB | 0.90 | 0.90 | 0.90 |

## 结论

确保你尝试其他类型的文本，并亲自验证你的文本是否符合上表！你可以查看 `spaCy` 上的此页面以了解每个模型的详细信息。

对于其他语言，`spaCy` 致力于为全球每种语言提供这些模型。你可以查看[此页面](https://spacy.io/models)以查看每种语言的可用模型。

## 源代码：

`ner.py`

```python
# %%
# !pip install --upgrade transformers sentencepiece

# %%
# !pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_trf-3.2.0/en_core_web_trf-3.2.0-py3-none-any.whl

# %%
# !python -m spacy download en_core_web_sm

# %%
import spacy
from transformers import *

# %%
# 来自维基百科的示例文本
text = """
Albert Einstein was a German-born theoretical physicist, widely acknowledged to be one of the greatest and most influential physicists of all time.
Einstein is best known for developing the theory of relativity, but he also made important contributions to the development of the theory of quantum mechanics.
Einstein was born in the German Empire, but moved to Switzerland in 1895, forsaking his German citizenship (as a subject of the Kingdom of Württemberg) the following year.
In 1897, at the age of 17, he enrolled in the mathematics and physics teaching diploma program at the Swiss Federal polytechnic school in Zürich, graduating in 1900
"""
```

```python
# %%
# 加载为命名实体识别（NER）微调的 BERT 模型
ner = pipeline("ner", model="dslim/bert-base-NER")
```

```python
# %%
# 对 transformer 模型执行推理
doc_ner = ner(text)
# 打印输出
doc_ner
```

```python
# %%
def get_entities_html(text, ner_result, title=None):
    """借助 SpaCy 返回 NER 的可视化版本"""
    ents = []
    for ent in ner_result:
        e = {}
        # 添加实体的起始和结束位置
        e["start"] = ent["start"]
        e["end"] = ent["end"]
        # 如果需要，将分数添加到标签中
        # e["label"] = f"{ent['entity']}-{ent['score']:.2f}"
        e["label"] = ent["entity"]
        if ents and -1 <= ent["start"] - ents[-1]["end"] <= 1 and ents[-1]["label"] == e["label"]:
            # 如果当前实体与前一个实体共享
            # 只需扩展实体的结束位置，而不是添加一个新的
            ents[-1]["end"] = e["end"]
            continue
        ents.append(e)
    # 构建 displacy.render() 方法所需的数据
    render_data = [
        {
            "text": text,
            "ents": ents,
            "title": title,
        }
    ]
    return spacy.displacy.render(render_data, style="ent", manual=True, jupyter=True)
```

```python
# %%
# 获取我们文本的 NER 的 HTML 表示
get_entities_html(text, doc_ner)
```

```python
# %%
# 加载 roberta-large 模型
ner2 = pipeline("ner", model="xlm-roberta-large-finetuned-conll03-english")
```

```python
# %%
# 对此模型执行推理
doc_ner2 = ner2(text)
```

```python
# %%
# 获取我们文本的 NER 的 HTML 表示
get_entities_html(text, doc_ner2)
```

```python
# %%
# 加载另一个 roberta-large 模型
ner3 = pipeline("ner", model="Jean-Baptiste/roberta-large-ner-english")
```

```python
# %%
# 对此模型执行推理
doc_ner3 = ner3(text)
```

```python
# %%
# 获取我们文本的 NER 的 HTML 表示
get_entities_html(text, doc_ner3)
```

```python
# %%
# 加载英语 CPU 优化管道
nlp = spacy.load("en_core_web_sm")
```

```python
# %%
# 预测实体
doc = nlp(text)
```

```python
# %%
# 使用 jupyter 模式显示文档
spacy.displacy.render(doc, style="ent", jupyter=True)
```

```python
# %%
# 使用 spaCy 加载英语 transformer 管道（roberta-base）
nlp_trf = spacy.load('en_core_web_trf')
```

```python
# %%
# 对模型执行推理
doc_trf = nlp_trf(text)
# 使用 jupyter 模式显示文档
spacy.displacy.render(doc_trf, style="ent", jupyter=True)
```

## 第二章：Python 中的假新闻检测

探索假新闻数据集，执行数据分析（如词云和 `ngrams`），并使用 `transformers` 库在 Python 中微调 `BERT` transformer 以构建假新闻检测器。

### 引言

[假新闻](https://en.wikipedia.org/wiki/Fake_news)是指故意将虚假或误导性声明作为新闻传播，其中陈述是蓄意欺骗的。

报纸、小报和杂志已被数字新闻平台、博客、社交媒体动态以及大量移动新闻应用程序所取代。新闻机构受益于社交媒体和移动平台使用率的增加，为订阅者提供最新信息。

消费者现在可以即时获取最新新闻。这些数字媒体平台因其与世界其他地区的便捷连接而日益突出，并允许用户讨论和分享想法，以及就民主、教育、健康、研究和历史等主题进行辩论。数字平台上的假新闻越来越受欢迎，并被用于获利，例如政治和经济利益。

### 这个问题有多大？

由于互联网、社交媒体和数字平台的广泛使用，任何人都可能传播不准确和有偏见的信息。几乎不可能阻止假新闻的传播。虚假新闻的传播急剧增加，不仅限于政治等单一领域，还包括体育、健康、历史、娱乐以及科学和研究。

### 解决方案

识别和区分虚假新闻与准确新闻至关重要。一种方法是让专家决定，并对每条信息进行事实核查，但这需要时间，并且需要无法共享的专业知识。其次，我们可以使用机器学习和人工智能工具来自动识别假新闻。

在线新闻信息包括各种非结构化格式数据（如文档、视频和音频），但我们将在此处专注于文本格式的新闻。随着[机器学习](https://example.com)和[自然语言处理](https://example.com)的进步，我们现在可以识别文章或陈述的误导性和虚假性质。

正在进行多项研究和实验，以检测所有媒介中的假新闻。

我们本教程的主要目标是：

- 探索和分析假新闻数据集。

- 构建一个分类器，尽可能准确地区分假新闻。

以下是目录：

- [引言](https://example.com)

- [这个问题有多大？](https://example.com)

- [解决方案](https://example.com)

- [数据探索](https://example.com)

    - [类别分布](https://example.com)

- [用于分析的数据清洗](https://example.com)

- [探索性数据分析](https://example.com)

    - [单词云](https://example.com)

    - [最频繁的二元组（两词组合）](https://example.com)

    - [最频繁的三元组（三词组合）](https://example.com)

### 数据探索

在本研究中，我们使用了[来自Kaggle的假新闻数据集](the fake news dataset from Kaggle)来将不可信的新闻文章分类为假新闻。我们拥有一个完整的训练数据集，包含以下特征：

- `id`：新闻文章的唯一标识符

- `title`：新闻文章的标题

- `author`：新闻文章的作者

- `text`：文章正文；可能不完整

- `label`：标记文章可能不可靠的标签，用1表示（不可靠或假新闻）或0表示（可靠）。

这是一个二元分类问题，我们必须预测特定新闻报道是否可靠。

如果您有Kaggle账户，您可以直接[从该网站下载数据集](download the dataset from the website there)并解压ZIP文件。

我还将数据集上传到了Google Drive，您可以从[这里](here)获取，或者使用`gdown`库在Google Colab或Jupyter笔记本中自动下载：

```
$ pip install gdown
```

```
#### 从Google Drive下载
$ gdown "https://drive.google.com/uc?id=178f_VkNxccNidap-5-uffXUW475pAuPy&confirm=t"
```

下载中...

来自：https://drive.google.com/uc?id=178f_VkNxccNidap-5-uffXUW475pAuPy&confirm=t

保存至：/content/fake-news.zip

100% 48.7M/48.7M [00:00<00:00, 74.6MB/s]

解压文件：

```
$ unzip fake-news.zip
```

当前工作目录中将出现三个文件：`train.csv`、`test.csv`和`submit.csv`，我们将在本教程的大部分内容中使用`train.csv`。

安装所需的依赖项：

```
$ pip install transformers nltk pandas numpy matplotlib seaborn wordcloud
```

> **注意：**如果您在本地环境中，请确保为GPU安装了PyTorch，请访问[此页面](https://pytorch.org/get-started/locally/)进行正确的安装。

让我们导入用于分析的基本库：

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

NLTK语料库和模块必须使用标准的NLTK下载器安装：

```
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
```

假新闻数据集包含各种作者的原创和虚构的文章标题和文本。让我们导入我们的数据集：

```
### 加载数据集
news_d = pd.read_csv("train.csv")
```

```
print("新闻数据形状:", news_d.shape)
print("新闻数据列", news_d.columns)
```

输出：

```
新闻数据形状: (20800, 5)
新闻数据列 Index(['id', 'title', 'author', 'text', 'label'], dtype='object')
```

数据集如下所示：

```
#### 通过使用df.head()，我们可以立即熟悉数据集。
news_d.head()
```

输出：

| id | title | author | text | label |

|---|---|---|---|---|

| 0 | 0 | House Dem Aide: We Didn’t Even See Comey’s Let... | Darrell Lucus | House Dem Aide: We Didn’t Even See Comey’s Let... | 1 |

| 1 | 1 | FLYNN: Hillary Clinton, Big Woman on Campus - ... | Daniel J. Flynn | Ever get the feeling your life circles the rou... | 0 |

| 2 | 2 | Why the Truth Might Get You Fired | Consortiumnews.com | Why the Truth Might Get You Fired October 29, ... | 1 |

| 3 | 3 | 15 Civilians Killed In Single US Airstrike Hav... | Jessica Purkiss | Videos 15 Civilians Killed In Single US Airstri... | 1 |

| 4 | 4 | Iranian woman jailed for fictional unpublished... | Howard Portnoy | Print \nAn Iranian woman has been sentenced to... | 1 |

我们有20,800行，包含五列。让我们看看`text`列的一些统计数据：

```
#文本词数统计：最小值、平均值、最大值和四分位距

txt_length = news_d.text.str.split().str.len()
txt_length.describe()
```

输出：

| | |

|---|---|

| count | 20761.000000 |

| mean | 760.308126 |

| std | 869.525988 |

| min | 0.000000 |

| 25% | 269.000000 |

| 50% | 556.000000 |

| 75% | 1052.000000 |

| max | 24234.000000 |

| Name: text, dtype: float64 |

`title`列的统计信息：



# 标题统计

```
title_length = news_d.title.str.split().str.len()
title_length.describe()
```

输出：

```
count    20242.000000
mean       12.420709
std         4.098735
min         1.000000
25%        10.000000
50%        13.000000
75%        15.000000
max        72.000000
Name: title, dtype: float64
```

训练集和测试集的统计信息如下：

- `text`属性的词数较高，平均为760个词，75%超过1000个词。
- `title`属性是一个简短的陈述，平均12个词，75%在15个词左右。

我们的实验将同时使用文本和标题。

## 类别分布

两个标签的计数图：

```
sns.countplot(x="label", data=news_d);
print("1: 不可靠")
print("0: 可靠")
print("标签分布:")
print(news_d.label.value_counts());
```

输出：

```
1: 不可靠
0: 可靠
标签分布:
1    10413
0    10387
Name: label, dtype: int64
```

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_29_0.png)

```
python
print(round(news_d.label.value_counts(normalize=True),2)*100);
```

输出：

```
1    50.0
0    50.0
Name: label, dtype: float64
```

不可信文章（假新闻或1）的数量为10413，而可信文章（可靠或0）的数量为10387。几乎50%的文章是假新闻。因此，准确率指标将衡量我们在构建分类器时模型的表现。

## 用于分析的数据清洗

在本节中，我们将清洗数据集以进行一些分析：

- 删除未使用的行和列。
- 执行空值填充。
- 移除特殊字符。
- 移除停用词。

```
### 用于清理数据集的常量

column_n = ['id', 'title', 'author', 'text', 'label']
remove_c = ['id','author']
categorical_features = []
target_col = ['label']
text_f = ['title', 'text']
```

```
### 清理数据集
import nltk
from nltk.corpus import stopwords
import re
from nltk.stem.porter import PorterStemmer
from collections import Counter

ps = PorterStemmer()
wnl = nltk.stem.WordNetLemmatizer()

stop_words = stopwords.words('english')
stopwords_dict = Counter(stop_words)
```

```
### 移除未使用的列
def remove_unused_c(df,column_n=remove_c):
    df = df.drop(column_n,axis=1)
    return df
```

```
#### 用None填充空值
def null_process(feature_df):
    for col in text_f:
        feature_df.loc[feature_df[col].isnull(), col] = "None"
    return feature_df
```

```
def clean_dataset(df):
    # 移除未使用的列
    df = remove_unused_c(df)
    # 填充空值
    df = null_process(df)
    return df
```

```
### 清理文本中的无用字符
def clean_text(text):
    text = str(text).replace(r'http[\w:/\.]+' , ' ') # 移除URL
    text = str(text).replace(r'[^\.\w\s]', ' ') # 移除除字符和标点外的所有内容
    text = str(text).replace('[^a-zA-Z]', ' ')
    text = str(text).replace(r'\s\s+', ' ')
    text = text.lower().strip()
    #text = ' '.join(text)
    return text
```

```
### NLTK预处理包括：
# 停用词、词干提取和词形还原
# 对于我们的项目，我们只使用停用词移除
def nltk_preprocess(text):
    text = clean_text(text)
    wordlist = re.sub(r'[^\w\s]', '', text).split()
    #text = ' '.join([word for word in wordlist if word not in stopwords_dict])
    #text = [ps.stem(word) for word in wordlist if not word in stopwords_dict]
    text = ' '.join([wnl.lemmatize(word) for word in wordlist if word not in stopwords_dict])
    return text
```

在上面的代码块中：

- 我们导入了`NLTK`，这是一个用于开发与人类语言交互的`Python`应用程序的著名平台。接下来，我们导入`re`用于正则表达式。
- 我们从`nltk.corpus`导入停用词。在处理单词时，特别是在考虑语义时，我们有时需要消除那些对陈述没有增加任何重要意义的常见单词，例如“但是”、“能”、“我们”等。
- `PorterStemmer`用于使用`NLTK`执行词干提取。词干提取器剥离单词的形态词缀，仅保留词干。
- 我们从`NLTK`库导入`WordNetLemmatizer()`用于词形还原。词形还原比词干提取有效得多。它超越了单词缩减，评估整个语言词汇表以对单词应用形态分析，目标是仅移除屈折词尾并返回单词的基本形式或词典形式，即词元。
- `stopwords.words('english')`允许我们查看`NLTK`支持的所有英语停用词列表。
- `remove_unused_c()`函数用于移除未使用的列。
- 我们使用`null_process()`函数用`None`填充空值。
- 在`clean_dataset()`函数内部，我们调用了`remove_unused_c()`和`null_process()`函数。此函数负责数据清洗。
- 为了清理文本中的无用字符，我们创建了`clean_text()`函数。

对于预处理，我们将仅使用停用词移除。为此，我们创建了`nltk_preprocess()`函数。

预处理`text`和`title`：

```python
#### Perform data cleaning on train and test dataset by calling clean_dataset function
df = clean_dataset(news_d)
# apply preprocessing on text through apply method by calling the function nltk_preprocess
df["text"] = df.text.apply(nltk_preprocess)
# apply preprocessing on title through apply method by calling the function nltk_preprocess
df["title"] = df.title.apply(nltk_preprocess)
```

```python
# Dataset after cleaning and preprocessing step
df.head()
```

输出：

| title | text | label |
|---|---|---|
| 0 | house dem aide didnt even see comeys letter ja... | house dem aide didnt even see comeys letter ja... 1 |
| 1 | flynn hillary clinton big woman campus breitbart ever get feeling life circle roundabout rather... 0 | |
| 2 | truth might get fired truth might get fired october 29 2016 tension ... 1 | |
| 3 | 15 civilian killed single u airstrike identified video 15 civilian killed single u airstrike id... 1 | |
| 4 | iranian woman jailed fictional unpublished sto... print iranian woman sentenced six year prison ... 1 | |

## 探索性数据分析

在本节中，我们将进行：

- **单变量分析**：这是对文本的统计分析。我们将为此使用词云。词云是一种文本数据的可视化方法，其中最常见的术语以最大的字体大小呈现。
- **双变量分析**：这里将使用二元组和三元组。根据维基百科：“*n-gram 是来自给定文本或语音样本的 n 个项目的连续序列。根据应用，这些项目可以是音素、音节、字母、单词或碱基对。n-gram 通常从文本或语音语料库中收集*”。

### 单词云

最常见的单词在词云中以粗体和更大的字体出现。本节将对数据集中的所有单词执行词云。

将使用 [WordCloud 库](https://amueller.github.io/word_cloud/) 的`wordcloud()`函数，并使用`generate()`来生成词云图像：

```python
from wordcloud import WordCloud, STOPWORDS
import matplotlib.pyplot as plt

# initialize the word cloud
wordcloud = WordCloud( background_color='black', width=800, height=600)
# generate the word cloud by passing the corpus
text_cloud = wordcloud.generate(' '.join(df['text']))
# plotting the word cloud
plt.figure(figsize=(20,30))
plt.imshow(text_cloud)
plt.axis('off')
plt.show()
```

输出：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_35_0.png)

仅可靠新闻的词云：

```python
true_n = ' '.join(df[df['label']==0]['text'])
wc = wordcloud.generate(true_n)
plt.figure(figsize=(20,30))
plt.imshow(wc)
plt.axis('off')
plt.show()
```

输出：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_36_0.png)

仅假新闻的词云：

```python
fake_n = ' '.join(df[df['label']==1]['text'])
wc= wordcloud.generate(fake_n)
plt.figure(figsize=(20,30))
plt.imshow(wc)
plt.axis('off')
plt.show()
```

输出：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_37_0.png)

### 最常见的二元组（两词组合）

N-gram 是字母或单词的序列。字符 unigram 由单个字符组成，而 bigram 由两个字符的序列组成。类似地，单词 N-gram 由 n 个单词的序列组成。单词 "united" 是一个 1-gram（unigram）。单词 "united state" 的组合是一个 2-gram（bigram），"new york city" 是一个 3-gram。

让我们绘制可靠新闻中最常见的二元组：

```python
def plot_top_ngrams(corpus, title, ylabel, xlabel="Number of Occurences", n=2):
    """Utility function to plot top n-grams"""
    true_b = (pd.Series(nltk.ngrams(corpus.split(), n)).value_counts())[:20]
    true_b.sort_values().plot.barh(color='blue', width=.9, figsize=(12, 8))
    plt.title(title)
    plt.ylabel(ylabel)
    plt.xlabel(xlabel)
    plt.show()
```

```python
plot_top_ngrams(true_n, 'Top 20 Frequently Occuring True news Bigrams', "Bigram", n=2)
```

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_38_0.png)

假新闻中最常见的二元组：

```python
plot_top_ngrams(fake_n, 'Top 20 Frequently Occuring Fake news Bigrams', "Bigram", n=2)
```

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_39_0.png)

### 最常见的三元组（三词组合）

可靠新闻中最常见的三元组：

```python
plot_top_ngrams(true_n, 'Top 20 Frequently Occuring True news Trigrams', "Trigrams", n=3)
```

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_40_0.png)

现在来看假新闻：

```python
plot_top_ngrams(fake_n, "Top 20 Frequently Occuring Fake news Trigrams", "Trigrams", n=3)
```

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_41_0.png)

以上图表让我们对两个类别的外观有了一些了解。在下一节中，我们将使用 [transformers 库](https://huggingface.co/transformers/) 来构建一个假新闻检测器。

## 通过微调 BERT 构建分类器

本节将大量引用 [微调 BERT 教程](https://huggingface.co/transformers/training.html) 中的代码，使用 transformers 库制作一个假新闻分类器。因此，有关更详细的信息，您可以访问 [原始教程](https://huggingface.co/transformers/training.html)。

如果您尚未安装 transformers，则必须：

```bash
$ pip install transformers
```

让我们导入必要的库：

```python
import torch
from transformers.file_utils import is_tf_available, is_torch_available, is_torch_tpu_available
from transformers import BertTokenizerFast, BertForSequenceClassification
from transformers import Trainer, TrainingArguments
import numpy as np
from sklearn.model_selection import train_test_split

import random
```

我们希望即使重新启动环境，结果也能重现：



```python
def set_seed(seed: int):
    """
    Helper function for reproducible behavior to set the seed in ``random``,
    ``numpy``, ``torch`` and/or ``tf`` (if
    installed).

    Args:
        seed (:obj:`int`): The seed to set.
    """
    random.seed(seed)
    np.random.seed(seed)
    if is_torch_available():
        torch.manual_seed(seed)
        torch.cuda.manual_seed_all(seed)
        # ^^ safe to call this function even if cuda is not available
    if is_tf_available():
        import tensorflow as tf

        tf.random.set_seed(seed)
```

```python
set_seed(1)
```

我们将使用的模型是`bert-base-uncased`：

```python
# the model we gonna train, base uncased BERT
# check text classification models here: https://huggingface.co/models?filter=text-classification
model_name = "bert-base-uncased"
# max sequence length for each document/sentence sample
max_length = 512
```

加载分词器：

```python
# load the tokenizer
tokenizer = BertTokenizerFast.from_pretrained(model_name,
do_lower_case=True)
```

### 数据准备

现在让我们从`text`、`author`和`title`列中清除`NaN`值：

```python
news_df = news_d[news_d['text'].notna()]
news_df = news_df[news_df["author"].notna()]
news_df = news_df[news_df["title"].notna()]
```

接下来，创建一个函数，该函数接受 Pandas dataframe 类型的数据集，并返回作为列表的训练/验证集的文本和标签：

```python
def prepare_data(df, test_size=0.2, include_title=True, include_author=True):
    texts = []
    labels = []
    for i in range(len(df)):
        text = df["text"].iloc[i]
        label = df["label"].iloc[i]
        if include_title:
            text = df["title"].iloc[i] + " - " + text
        if include_author:
            text = df["author"].iloc[i] + " : " + text
        if text and label in [0, 1]:
            texts.append(text)
            labels.append(label)
    return train_test_split(texts, labels, test_size=test_size)
```

```python
train_texts, valid_texts, train_labels, valid_labels = prepare_data(news_df)
```

上述函数接受 dataframe 类型的数据集，并将其作为列表返回，分为训练集和验证集。将`include_title`设置为`True`意味着我们将`title`列添加到将用于训练的`text`中，将`include_author`设置为`True`意味着我们也添加`author`到文本中。

让我们确保标签和文本具有相同的长度：

```python
print(len(train_texts), len(train_labels))
print(len(valid_texts), len(valid_labels))
```

输出：

```
14628 14628
3657 3657
```

### 对数据集进行分词

让我们使用 BERT 分词器对数据集进行分词：

```python
# tokenize the dataset, truncate when passed `max_length`,
# and pad with 0's when less than `max_length`
train_encodings = tokenizer(train_texts, truncation=True, padding=True, max_length=max_length)
valid_encodings = tokenizer(valid_texts, truncation=True, padding=True, max_length=max_length)
```

将编码转换为 PyTorch 数据集：

```python
class NewsGroupsDataset(torch.utils.data.Dataset):
    def __init__(self, encodings, labels):
        self.encodings = encodings
        self.labels = labels

    def __getitem__(self, idx):
        item = {k: torch.tensor(v[idx]) for k, v in self.encodings.items()}
        item["labels"] = torch.tensor([self.labels[idx]])
        return item

    def __len__(self):
        return len(self.labels)

# convert our tokenized data into a torch Dataset
train_dataset = NewsGroupsDataset(train_encodings, train_labels)
valid_dataset = NewsGroupsDataset(valid_encodings, valid_labels)
```

### 加载并微调模型

我们将使用`BertForSequenceClassification`来加载我们的 BERT transformer 模型：

```python
# load the model
model = BertForSequenceClassification.from_pretrained(model_name,
    num_labels=2)
```

我们将`num_labels`设置为 2，因为这是一个二分类问题。下面的函数是一个回调函数，用于计算每个验证步骤的准确率：

```python
from sklearn.metrics import accuracy_score

def compute_metrics(pred):
    labels = pred.label_ids
    preds = pred.predictions.argmax(-1)
    # calculate accuracy using sklearn's function
    acc = accuracy_score(labels, preds)
    return {
        'accuracy': acc,
    }
```

让我们初始化训练参数：

```python
training_args = TrainingArguments(
    output_dir='./results',           # output directory
    num_train_epochs=1,               # total number of training epochs
    per_device_train_batch_size=10,   # batch size per device during training
    per_device_eval_batch_size=20,    # batch size for evaluation
    warmup_steps=100,                 # number of warmup steps for learning rate scheduler
    logging_dir='./logs',             # directory for storing logs
    load_best_model_at_end=True,      # load the best model when finished training (default metric is loss)
    # but you can specify `metric_for_best_model` argument to change to accuracy or other metric
    logging_steps=200,                # log & save weights each logging_steps
    save_steps=200,
    evaluation_strategy="steps",      # evaluate each `logging_steps`
)
```

我将`per_device_train_batch_size`设置为 10，但你应该根据你的 GPU 显存尽可能设置得高一些。将`logging_steps`和`save_steps`设置为 200，意味着我们将在每 200 个训练步骤后进行评估并保存模型权重。

你可以查看[此页面](https://huggingface.co/docs/transformers/main_classes/trainer#transformers.TrainingArguments)以获取有关可用训练参数的更详细信息。

让我们实例化训练器：

```python
trainer = Trainer(
    model=model, # the instantiated Transformers model to be trained
    args=training_args, # training arguments, defined above
    train_dataset=train_dataset, # training dataset
    eval_dataset=valid_dataset, # evaluation dataset
    compute_metrics=compute_metrics, # the callback that computes metrics of interest
)
```

训练模型：

```python
# train the model
trainer.train()
```

训练需要几个小时才能完成，具体取决于你的 GPU。如果你使用的是免费版的 Colab，使用 NVIDIA Tesla K80 大约需要一个小时。以下是输出结果：

```
***** Running training *****
Num examples = 14628
Num Epochs = 1
Instantaneous batch size per device = 10
Total train batch size (w. parallel, distributed & accumulation) = 10
Gradient Accumulation steps = 1
Total optimization steps = 1463
[1463/1463 41:07, Epoch 1/1]
Step	Training Loss	Validation Loss	Accuracy
200	0.250800	0.100533	0.983867
400	0.027600	0.043009	0.993437
600	0.023400	0.017812	0.997539
800	0.014900	0.030269	0.994258
1000	0.022400	0.012961	0.998086
1200	0.009800	0.010561	0.998633
1400	0.007700	0.010300	0.998633
***** Running Evaluation *****
Num examples = 3657
Batch size = 20
Saving model checkpoint to ./results/checkpoint-200
Configuration saved in ./results/checkpoint-200/config.json
Model weights saved in ./results/checkpoint-200/pytorch_model.bin
<SNIPPED>
***** Running Evaluation *****
Num examples = 3657
Batch size = 20
Saving model checkpoint to ./results/checkpoint-1400
Configuration saved in ./results/checkpoint-1400/config.json
Model weights saved in ./results/checkpoint-1400/pytorch_model.bin

Training completed. Do not forget to share your model on huggingface.co/models =)

Loading best model from ./results/checkpoint-1400 (score: 0.010299865156412125).
TrainOutput(global_step=1463, training_loss=0.04888018785440506, metrics={'train_runtime': 2469.1722, 'train_samples_per_second': 5.924, 'train_steps_per_second': 0.593, 'total_flos': 3848788517806080.0, 'train_loss': 0.04888018785440506, 'epoch': 1.0})
```

### 模型评估

由于`load_best_model_at_end`设置为`True`，训练完成后将加载最佳权重。让我们用验证集来评估它：

```python
#### evaluate the current model after training
trainer.evaluate()
```

输出：

```
***** Running Evaluation *****
Num examples = 3657
Batch size = 20
[183/183 02:11]
{'epoch': 1.0,
'eval_accuracy': 0.998632759092152,
'eval_loss': 0.010299865156412125,
'eval_runtime': 132.0374,
'eval_samples_per_second': 27.697,
'eval_steps_per_second': 1.386}
```

保存模型和分词器：

```python
#### saving the fine tuned model & tokenizer
model_path = "fake-news-bert-base-uncased"
model.save_pretrained(model_path)
tokenizer.save_pretrained(model_path)
```

运行上述单元格后，将出现一个包含模型配置和权重的新文件夹。如果你想执行预测，只需使用我们加载模型时使用的`from_pretrained()`方法即可。

接下来，让我们创建一个函数，该函数接受文章文本作为参数，并返回其是否为假新闻：



# 使用 BERT 进行假新闻检测

## 模型推理示例

以下代码定义了一个用于预测文本真实性的函数：

```python
def get_prediction(text, convert_to_label=False):
    # prepare our text into tokenized sequence
    inputs = tokenizer(text, padding=True, truncation=True,
    max_length=max_length, return_tensors="pt").to("cuda")
    # perform inference to our model
    outputs = model(**inputs)
    # get output probabilities by doing softmax
    probs = outputs[0].softmax(1)
    # executing argmax function to get the candidate label
    d = {
        0: "reliable",
        1: "fake"
    }
    if convert_to_label:
        return d[int(probs.argmax())]
    else:
        return int(probs.argmax())
```

我从 `test.csv` 中选取了一个模型从未见过的示例进行推理，我核实过，这是一篇来自《纽约时报》的真实文章：

```python
real_news = """
Tim Tebow Will Attempt Another Comeback, This Time in Baseball - The New York Times",Daniel Victor,"If at first you don't succeed, try a different sport. Tim Tebow, who was a Heisman quarterback at the University of Florida but was unable to hold an N. F. L. job, is pursuing a career in Major League Baseball. <SNIPPED>"""
```

原始文本位于 [Colab 环境](https://colab.research.google.com/)中，如果你想查看完整文章的话。让我们将其传递给模型并查看结果：

```python
get_prediction(real_news, convert_to_label=True)
```

输出：

```
reliable
```

## 附录：为 Kaggle 创建提交文件

在本节中，我们将预测 `test.csv` 中的所有文章，以创建提交文件，从而在 [Kaggle 竞赛](https://www.kaggle.com/competitions/fake-news-detection-702)中查看我们的测试集准确率：

```python
#### read the test set
test_df = pd.read_csv("test.csv")
#### make a copy of the testing set
new_df = test_df.copy()
#### add a new column that contains the author, title and article content
new_df["new_text"] = new_df["author"].astype(str) + " : " + new_df["title"].astype(str) + " - " + new_df["text"].astype(str)
#### get the prediction of all the test set
new_df["label"] = new_df["new_text"].apply(get_prediction)
#### make the submission file
final_df = new_df[["id", "label"]]
final_df.to_csv("submit_final.csv", index=False)
```

在我们将作者、标题和文章文本连接在一起后，我们将 `get_prediction()` 函数应用于新列以填充 `label` 列，然后使用 `to_csv()` 方法为 Kaggle 创建提交文件。以下是我的提交分数：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_52_0.png)

我们在私有和公开排行榜上分别获得了 99.78% 和 100% 的准确率。这真是太棒了！

## 结论

好了，教程到此结束。你可以查看[这个页面](https://example.com)来了解你可以调整的各种训练参数。

如果你有用于微调的自定义假新闻数据集，你只需像我们之前那样将样本列表传递给分词器，之后无需更改任何其他代码。

## 源代码：`fakenews_detection.py`

```python
# -*- coding: utf-8 -*-
"""fakenews_seq_classification.ipynb

Automatically generated by Colaboratory.

Original file is located at
    https://colab.research.google.com/drive/1e_3Zn4mPSYaMvRvLeOtA8AYXqOSbgkgc
"""

!pip install -q kaggle

from google.colab import files

files.upload()

!rm -rf ~/.kaggle
!mkdir ~/.kaggle
!cp kaggle.json ~/.kaggle/

!chmod 600 ~/.kaggle/kaggle.json
```

```python
!kaggle competitions download -c fake-news
```

```python
!unzip test.csv.zip
!unzip train.csv.zip
```

```python
!pip install gdown
```

```python
# download from Google Drive
!gdown "https://drive.google.com/uc?id=178f_VkNxccNidap-5-uffXUW475pAuPy&confirm=t"
```

```python
!unzip fake-news.zip
```

### 导入所有库

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

```python
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
```

```python
# load the dataset
news_d = pd.read_csv("train.csv")
submit_test = pd.read_csv("test.csv")
```

### 训练数据集的形状和列

```python
print(" Shape of News data :: ", news_d.shape)
print(" News data columns", news_d.columns)
```

### 通过使用 `df.head()`，我们可以立即熟悉数据集。

```python
news_d.head()
```

### 文本词数统计：最小值、平均值、最大值和四分位距

```python
txt_length = news_d.text.str.split().str.len()
txt_length.describe()
```

### 标题统计

```python
title_length = news_d.title.str.split().str.len()
title_length.describe()

sns.countplot(x="label", data=news_d);
print("1: Unreliable")
print("0: Reliable")
print("Distribution of labels:")
print(news_d.label.value_counts());

print(round(news_d.label.value_counts(normalize=True,2)*100));
```

### 用于清理数据集的常量

```python
column_n = ['id', 'title', 'author', 'text', 'label']
remove_c = ['id','author']
categorical_features = []
target_col = ['label']
text_f = ['title', 'text']
```

### 清理数据集

```python
import nltk
from nltk.corpus import stopwords
import re
from nltk.stem.porter import PorterStemmer
from collections import Counter

ps = PorterStemmer()
wnl = nltk.stem.WordNetLemmatizer()

stop_words = stopwords.words('english')
stopwords_dict = Counter(stop_words)
```

### 移除未使用的列

```python
def remove_unused_c(df,column_n=remove_c):
    df = df.drop(column_n,axis=1)
    return df
```

### 用 `None` 填充空值

```python
def null_process(feature_df):
    for col in text_f:
        feature_df.loc[feature_df[col].isnull(), col] = "None"
    return feature_df
```

```python
def clean_dataset(df):
    # remove unused column
    df = remove_unused_c(df)
    #impute null values
    df = null_process(df)
    return df
```

### 清理文本中的无用字符

```python
def clean_text(text):
    text = str(text).replace(r'http[\w:/.]+' , ' ') # removing urls
    text = str(text).replace(r'[^\.\w\s]', ' ') # remove everything but characters and punctuation
    text = str(text).replace('[^a-zA-Z]', ' ')
    text = str(text).replace(r'\s\s+', ' ')
    text = text.lower().strip()
    #text = ' '.join(text)
    return text
```

### NLTK 预处理包括：停用词、词干提取和词形还原

对于我们的项目，我们只使用停用词移除：

```python
def nltk_preprocess(text):
    text = clean_text(text)
    wordlist = re.sub(r'[^\w\s]', '', text).split()
    #text = ' '.join([word for word in wordlist if word not in stopwords_dict])
    #text = [ps.stem(word) for word in wordlist if not word in stopwords_dict]
    text = ' '.join([wnl.lemmatize(word) for word in wordlist if word not in stopwords_dict])
    return text
```

### 通过调用 `clean_dataset` 函数对训练和测试数据集执行数据清理

```python
df = clean_dataset(news_d)
# apply preprocessing on text through apply method by calling the function nltk_preprocess
df["text"] = df.text.apply(nltk_preprocess)
# apply preprocessing on title through apply method by calling the function nltk_preprocess
df["title"] = df.title.apply(nltk_preprocess)

# Dataset after cleaning and preprocessing step
df.head()
```

```python
from wordcloud import WordCloud, STOPWORDS
import matplotlib.pyplot as plt

# initialize the word cloud
wordcloud = WordCloud(background_color='black', width=800, height=600)
# generate the word cloud by passing the corpus
text_cloud = wordcloud.generate(' '.join(df['text']))
# plotting the word cloud
plt.figure(figsize=(20,30))
plt.imshow(text_cloud)
plt.axis('off')
plt.show()

true_n = ' '.join(df[df['label']==0]['text'])
wc = wordcloud.generate(true_n)
plt.figure(figsize=(20,30))
plt.imshow(wc)
plt.axis('off')
plt.show()

fake_n = ' '.join(df[df['label']==1]['text'])
wc= wordcloud.generate(fake_n)
plt.figure(figsize=(20,30))
plt.imshow(wc)
plt.axis('off')
plt.show()
```

```python
def plot_top_ngrams(corpus, title, ylabel, xlabel="Number of Occurrences", n=2):
    """Utility function to plot top n-grams"""
    true_b = (pd.Series(nltk.ngrams(corpus.split(), n)).value_counts())[:20]
    true_b.sort_values().plot.barh(color='blue', width=.9, figsize=(12, 8))
    plt.title(title)
    plt.ylabel(ylabel)
    plt.xlabel(xlabel)
    plt.show()
```

```python
plot_top_ngrams(true_n, 'Top 20 Frequently Occurring True news Bigrams', "Bigram", n=2)
```

```python
plot_top_ngrams(fake_n, "Top 20 Frequently Occurring Fake news Bigrams", "Bigram", n=2)
```

```python
plot_top_ngrams(true_n, 'Top 20 Frequently Occurring True news Trigrams', "Trigrams", n=3)
```

```python
plot_top_ngrams(fake_n, "Top 20 Frequently Occurring Fake news Trigrams", "Trigrams", n=3)
```

## 微调 BERT

```python
!pip install transformers
```

```python
import torch
from transformers.file_utils import is_tf_available, is_torch_available, is_torch_tpu_available
from transformers import BertTokenizerFast, BertForSequenceClassification
from transformers import Trainer, TrainingArguments
import numpy as np
from sklearn.model_selection import train_test_split
```

```python
import random
```



```python
def set_seed(seed: int):
    """
    Helper function for reproducible behavior to set the seed in ``random``, ``numpy``, ``torch`` and/or
    ``tf`` (if
    installed).

    Args:
        seed (:obj:`int`): The seed to set.
    """
    random.seed(seed)
    np.random.seed(seed)
    if is_torch_available():
        torch.manual_seed(seed)
        torch.cuda.manual_seed_all(seed)
    # ^^ safe to call this function even if cuda is not available
    if is_tf_available():
        import tensorflow as tf

        tf.random.set_seed(seed)

set_seed(1)
```

```python
# the model we gonna train, base uncased BERT
# check text classification models here: https://huggingface.co/models?filter=text-classification
model_name = "bert-base-uncased"
# max sequence length for each document/sentence sample
max_length = 512

# load the tokenizer
tokenizer = BertTokenizerFast.from_pretrained(model_name, do_lower_case=True)

news_df = news_d[news_d['text'].notna()]
news_df = news_df[news_df["author"].notna()]
news_df = news_df[news_df["title"].notna()]
```

```python
def prepare_data(df, test_size=0.2, include_title=True, include_author=True):
    texts = []
    labels = []
    for i in range(len(df)):
        text = df["text"].iloc[i]
        label = df["label"].iloc[i]
        if include_title:
            text = df["title"].iloc[i] + " - " + text
        if include_author:
            text = df["author"].iloc[i] + " : " + text
        if text and label in [0, 1]:
            texts.append(text)
            labels.append(label)
    return train_test_split(texts, labels, test_size=test_size)
```

```python
train_texts, valid_texts, train_labels, valid_labels = prepare_data(news_df)

print(len(train_texts), len(train_labels))
print(len(valid_texts), len(valid_labels))

# tokenize the dataset, truncate when passed `max_length`,
# and pad with 0's when less than `max_length`
train_encodings = tokenizer(train_texts, truncation=True, padding=True, max_length=max_length)
valid_encodings = tokenizer(valid_texts, truncation=True, padding=True, max_length=max_length)
```

```python
class NewsGroupsDataset(torch.utils.data.Dataset):
    def __init__(self, encodings, labels):
        self.encodings = encodings
        self.labels = labels

    def __getitem__(self, idx):
        item = {k: torch.tensor(v[idx]) for k, v in self.encodings.items()}
        item["labels"] = torch.tensor([self.labels[idx]])
        return item

    def __len__(self):
        return len(self.labels)

# convert our tokenized data into a torch Dataset
train_dataset = NewsGroupsDataset(train_encodings, train_labels)
valid_dataset = NewsGroupsDataset(valid_encodings, valid_labels)

# load the model
model = BertForSequenceClassification.from_pretrained(model_name, num_labels=2)
```

```python
from sklearn.metrics import accuracy_score

def compute_metrics(pred):
    labels = pred.label_ids
    preds = pred.predictions.argmax(-1)
    # calculate accuracy using sklearn's function
    acc = accuracy_score(labels, preds)
    return {
```



```python
'accuracy': acc,
```

```python
training_args = TrainingArguments(
    output_dir='./results',           # 输出目录
    num_train_epochs=1,               # 训练总轮数
    per_device_train_batch_size=10,   # 训练时每设备的批处理大小
    per_device_eval_batch_size=20,    # 评估时的批处理大小
    warmup_steps=100,                 # 学习率调度器的预热步数
    logging_dir='./logs',             # 日志存储目录
    load_best_model_at_end=True,      # 训练结束后加载最佳模型（默认指标是损失）
    # 但你可以指定 `metric_for_best_model` 参数来更改为准确率或其他指标
    logging_steps=200,                # 每 logging_steps 记录并保存权重
    save_steps=200,
    evaluation_strategy="steps",       # 每 `logging_steps` 进行评估
)
```

```python
trainer = Trainer(
    model=model,                      # 要训练的已实例化 Transformers 模型
    args=training_args,               # 上面定义的训练参数
    train_dataset=train_dataset,      # 训练数据集
    eval_dataset=valid_dataset,       # 评估数据集
    compute_metrics=compute_metrics,  # 计算感兴趣指标的回调函数
)
```

```python
# 训练模型
trainer.train()

# 训练后评估当前模型
trainer.evaluate()

# 保存微调后的模型和分词器
model_path = "fake-news-bert-base-uncased"
model.save_pretrained(model_path)
tokenizer.save_pretrained(model_path)
```

```python
def get_prediction(text, convert_to_label=False):
    # 将我们的文本准备成标记化的序列
    inputs = tokenizer(text, padding=True, truncation=True, max_length=max_length, return_tensors="pt").to("cuda")
    # 对我们的模型执行推理
    outputs = model(**inputs)
    # 通过执行 softmax 获取输出概率
    probs = outputs[0].softmax(1)
    # 执行 argmax 函数以获取候选标签
    d = {
        0: "reliable",
        1: "fake"
    }
    if convert_to_label:
        return d[int(probs.argmax())]
    else:
        return int(probs.argmax())
```

```python
real_news = """
Tim Tebow Will Attempt Another Comeback, This Time in Baseball - The New York Times",Daniel Victor,"If at first you don’t succeed, try a different sport. Tim Tebow, who was a Heisman quarterback at the University of Florida but was unable to hold an N. F. L. job, is pursuing a career in Major League Baseball. He will hold a workout for M. L. B. teams this month, his agents told ESPN and other news outlets. “This may sound like a publicity stunt, but nothing could be further from the truth,” said Brodie Van Wagenen, of CAA Baseball, part of the sports agency CAA Sports, in the statement. “I have seen Tim’s workouts, and people inside and outside the industry — scouts, executives, players and fans — will be impressed by his talent. ” It’s been over a decade since Tebow, 28, has played baseball full time, which means a comeback would be no easy task. But the former major league catcher Chad Moeller, who said in the statement that he had been training Tebow in Arizona, said he was “beyond impressed with Tim’s athleticism and swing. ” “I see bat speed and power and real baseball talent,” Moeller said. “I truly believe Tim has the skill set and potential to achieve his goal of playing in the major leagues and based on what I have seen over the past two months, it could happen relatively quickly. ” Or, take it from Gary Sheffield, the former outfielder. News of Tebow’s attempted comeback in baseball was greeted with skepticism on Twitter. As a junior at Nease High in Ponte Vedra, Fla. Tebow drew the attention of major league scouts, batting .494 with four home runs as a left fielder. But he ditched the bat and glove in favor of pigskin, leading Florida to two national championships, in 2007 and 2009. Two former scouts for the Los Angeles Angels told WEEI, a Boston radio station, that Tebow had been under consideration as a high school junior. “We wanted to draft him, but he never sent back his information card,” said one of the scouts, Tom Kotchman, referring to a questionnaire the team had sent him. “He had a strong arm and had a lot of power,” said the other scout, Stephen Hargett. “If he would have been there his senior year he definitely would have had a good chance to be drafted. ” “It was just easy for him,” Hargett added. “You thought, If this guy dedicated everything to baseball like he did to football how good could he be?” Tebow’s high school baseball coach, Greg Mullins, told The Sporting News in 2013 that he believed Tebow could have made the major leagues. “He was the leader of the team with his passion, his fire and his energy,” Mullins said. “He loved to play baseball, too. He just had a bigger fire for football.” Tebow wouldn’t be the first athlete to switch from the N. F. L. to M. L. B. Bo Jackson had one season as a Kansas City Royal, and Deion Sanders played several years for the Atlanta Braves with mixed success. Though Michael Jordan tried to cross over to baseball from basketball as a in 1994, he did not fare as well playing one year for a Chicago White Sox minor league team. As a football player, Tebow was unable to match his college success in the pros. The Denver Broncos drafted him in the first round of the 2010 N. F. L. Draft, and he quickly developed a reputation for clutch performances, including a memorable pass against the Pittsburgh Steelers in the 2011 Wild Card round. But his stats and his passing form weren’t pretty, and he spent just two years in Denver before moving to the Jets in 2012, where he spent his last season on an N. F. L. roster. He was cut during preseason from the New England Patriots in 2013 and from the Philadelphia Eagles in 2015.
"""
```

```python
get_prediction(real_news, convert_to_label=True)
```

```python
# 读取测试集
test_df = pd.read_csv("test.csv")

test_df.head()
```

```python
# 创建测试集的副本
new_df = test_df.()

# 添加一个包含作者、标题和文章内容的新列
new_df["new_text"] = new_df["author"].astype(str) + " : " + new_df["title"].astype(str) + " - " + new_df["text"].astype(str)
new_df.head()
```

```python
# 获取所有测试集的预测结果
new_df["label"] = new_df["new_text"].apply(get_prediction)

# 创建提交文件
final_df = new_df[["id", "label"]]
final_df.to_csv("submit_final.csv", index=False)
```

## 第三章：在 Python 中使用 Transformers 进行文本改写

探索 transformers 库中不同的预训练 transformer 模型，以在 Python 中改写句子。

改写是用自己的话表达他人想法的过程。要改写文本，你必须在不改变其含义的情况下重写它。

在本教程中，我们将探索使用 [Huggingface transformers 库](https://huggingface.co/docs/transformers/index) 在 Python 中自动改写文本的不同预训练 transformer 模型。

首先，让我们安装所需的库：

```bash
$ pip install transformers sentencepiece sacremoses
```

从 transformers 库导入所有内容：

```python
from transformers import *
```

### Pegasus Transformer

在本节中，我们将使用 [Pegasus transformer](https://huggingface.co/docs/transformers/model_doc/pegasus) 架构模型，该模型经过微调用于改写而非摘要。要实例化模型，我们需要使用 `PegasusForConditionalGeneration`，因为它是 [文本生成](https://huggingface.co/docs/transformers/generation_strategies) 的一种形式：

```python
model = PegasusForConditionalGeneration.from_pretrained("tuner007/pegasus_paraphrase")

tokenizer = PegasusTokenizerFast.from_pretrained("tuner007/pegasus_paraphrase")
```

接下来，让我们创建一个通用函数，该函数接受一个模型、其分词器、目标句子，并返回改写后的文本：

```python
def get_paraphrased_sentences(model, tokenizer, sentence,
    num_return_sequences=5, num_beams=5):
    # 将要改写的文本标记化为标记 ID 列表的形式
    inputs = tokenizer([sentence], truncation=True, padding="longest",
                       return_tensors="pt")
    # 生成改写后的句子
    outputs = model.generate(
        **inputs,
        num_beams=num_beams,
        num_return_sequences=num_return_sequences,
    )
    # 使用分词器解码生成的句子，将其转换回文本
    return tokenizer.batch_decode(outputs, skip_special_tokens=True)
```

我们还通过向 `model.generate()` 方法传递 `num_return_sequences` 来添加生成多个改写句子的可能性。

我们还设置了 `num_beams`，以便使用束搜索生成改写。将其设置为 5 将允许模型向前查看五个可能的单词，以在每个时间步保留最可能的假设，并选择总体概率最高的那个。

我强烈建议你查看 [这篇博客文章](https://huggingface.co/blog/how-to-generate) 以了解更多关于 `model.generate()` 方法的参数。

现在让我们使用这个函数：

```python
sentence = "学习是获取新理解、知识、行为、技能、价值、态度和偏好的过程。"
get_paraphrased_sentences(model, tokenizer, sentence, num_beams=10, num_return_sequences=10)
```

我们将 `num_beams` 设置为 10，并提示模型生成十个不同的句子；以下是输出结果：

```python
['学习涉及获取新的理解、知识、行为、技能、价值、态度和偏好。',
'学习是对新理解、知识、行为、技能、价值、态度和偏好的获取。',
'学习的过程是对新理解、知识、行为、技能、价值、态度和偏好的获取。',
'获取新的理解、知识、行为、技能、价值、态度和偏好是学习的过程。',
'新的理解、知识、行为、技能、价值、态度和偏好是通过学习获得的。',
'学习是对新理解、知识、行为、技能、价值、态度和偏好的获取。',
'学习的过程是对新理解、知识、行为、技能、价值、态度和偏好的获取。',
'新的理解、知识、行为、技能、价值、态度和偏好可以通过学习获得。',
'新的理解、知识、行为、技能、价值、态度和偏好是学习的内容。',
'获取新的理解、知识、行为、技能、价值、态度和偏好是学习的一个过程。']
```



结果非常出色！大多数生成的句子都是准确且可用的。你可以尝试用自己想到的不同句子，亲自看看效果。

## T5 Transformer

本节将探讨在 [PAWS 数据集](https://huggingface.co/datasets/paws) 上微调过的 [T5 架构模型](https://huggingface.co/docs/transformers/model_doc/t5)。PAWS 包含 108,463 个由人工标注的句子对和 656k 个带噪声标注的句子对。让我们加载模型和分词器：

```
tokenizer = AutoTokenizer.from_pretrained("Vamsi/T5_Paraphrase_Paws")
model = AutoModelForSeq2SeqLM.from_pretrained("Vamsi/T5_Paraphrase_Paws")
```

让我们使用之前定义的函数：

```
get_paraphrased_sentences(model, tokenizer, "学习的最佳方法之一是教授你已经学过的东西")
```

输出：

```
["学习的最佳方法之一是教授你已经学过的东西。",
 '学习的最佳方法之一是教授你已经学过的东西。',
 '学习的最佳方法之一是教授你已经知道的东西。',
 '学习的最佳方法之一是教授你已经学过的东西。',
 "学习的最佳方法之一是教授你已经学过的东西。"]
```

这些结果也很有希望。但是，如果你得到一些不太好的改写文本，可以在输入文本前加上 `"paraphrase: "`，因为 T5 旨在处理多种文本到文本的 [NLP](https://en.wikipedia.org/wiki/Natural_language_processing) 任务，例如 [机器翻译](https://en.wikipedia.org/wiki/Machine_translation)、[文本摘要](https://en.wikipedia.org/wiki/Automatic_summarization) 等。它就是这样进行预训练和微调的。

你可以在这里查看 [模型卡片](https://huggingface.co/Vamsi/T5_Paraphrase_Paws)。

## Parrot Paraphraser

最后，让我们使用一个名为 [Parrot](https://github.com/PrithivirajDamodaran/Parrot_Paraphraser) 的微调 T5 模型架构。它是一个旨在加速训练 NLU 模型的数据增强框架。该微调模型的作者编写了一个小型库来执行改写。让我们安装它：

```
$ pip install
git+https://github.com/PrithivirajDamodaran/Parrot_Paraphraser.git
```

导入并初始化模型：

```
from parrot import Parrot

parrot = Parrot()
```

这将下载模型的权重和分词器，需要一些时间，根据你的网络连接，可能需要几秒到几分钟。

这个库使用不止一个模型。它使用一个模型进行改写，一个计算充分性，另一个计算流畅性，最后一个计算多样性。

让我们使用之前的句子和另一个句子，看看结果：

```
phrases = [
    sentence,
    "学习的最佳方法之一是教授你已经学过的东西",
    "改写是用自己的话表达别人想法的过程"
]
```

```
for phrase in phrases:
    print("-"*100)
    print("Input_phrase: ", phrase)
    print("-"*100)
    paraphrases = parrot.augment(input_phrase=phrase)
    for paraphrase in paraphrases:
        print(paraphrase)
```

使用这个库，我们只需调用 `parrot.augment()` 方法并以文本形式传入句子，它会返回几个候选的改写文本。查看输出：



# 学习的最佳方式之一，就是教授你已经掌握的知识

你可以在此处[获取完整代码](https://example.com)，或在此处[获取Colab笔记本](https://example.com)。

## 源代码

`paraphrasing_with_transformers.py`

```python
# 示例代码
# 此处为演示代码，实际内容请参考完整代码链接
print("Hello, World!")
```



# 使用Python中的Transformer进行文本生成

学习如何借助Huggingface transformers库，使用GPT-2和GPT-J transformer模型在Python中生成任何类型的文本。

文本生成是使用机器学习自动生成文本的任务，其目标是使生成的文本无法被区分是人类还是机器所写。它也广泛应用于各种现实世界应用中的文本建议和补全。

近年来，许多基于Transformer的模型在此任务上表现出色。其中最著名的是[GPT-2](https://huggingface.co/gpt2)模型，它在海量无监督文本上训练，能够生成相当令人印象深刻的文本。

另一个重大突破出现在OpenAI发布[GPT-3论文](https://arxiv.org/abs/2005.14165)及其能力展示时，该模型规模巨大，比其前一版本（GPT-2）大1400多倍。

不幸的是，我们无法使用[GPT-3](https://openai.com/blog/gpt-3/)，因为OpenAI没有发布模型权重，即使发布了，我们普通人也无法拥有能够将模型权重加载到内存中的机器，因为它实在太大了。

幸运的是，[EleutherAI](https://www.eleuther.ai/)通过发布[GPT-J模型](https://huggingface.co/EleutherAI/gpt-j-6B)在模仿GPT-3能力方面做得非常出色。GPT-J模型拥有60亿参数，由28层组成，维度为4096，它在[The Pile数据集](https://pile.eleuther.ai/)上进行了预训练，这是由EleutherAI自己创建的大规模数据集。

The Pile数据集是一个超过825GB的庞大数据集，包含22个子数据集，包括维基百科英文版（6.38GB）、GitHub（95.16GB）、Stack Exchange（32.2GB）、ArXiv（56.21GB）等。这解释了GPT-J令人惊叹的性能，希望你能在本教程中体验到。

在本指南中，我们将使用Huggingface Transformers库在Python中使用GPT-2以及EleutherAI模型进行文本生成。

下表显示了一些有用的模型及其参数数量和大小，我建议你选择环境中内存能容纳的最大模型：

| 模型 | 参数数量 | 大小 |
|---|---|---|
| gpt2 | 124M | 523MB |
| EleutherAI/gpt-neo-125M | 125M | 502MB |
| EleutherAI/gpt-neo-1.3B | 1.3B | 4.95GB |
| EleutherAI/gpt-neo-2.7B | 2.7B | 9.94GB |
| EleutherAI/gpt-j-6B | 6B | 22.5GB |

EleutherAI/gpt-j-6B模型大小为22.5GB，因此请确保你拥有至少超过22.5GB的内存才能对该模型进行推理。好消息是，使用高内存选项的Google Colab对我来说是可行的。如果你无法加载那么大的模型，可以尝试其他较小的版本，例如EleutherAI/gpt-neo-2.7B或EleutherAI/gpt-neo-1.3B。我们将在本教程中使用的模型是上表中高亮显示的那些。

请注意，这与使用DialoGPT等模型生成AI聊天机器人对话不同。如果你想要那方面的内容，我们有一个教程，请务必查看。

让我们开始吧，安装transformers库：

```bash
$ pip install transformers
```

在本教程中，我们将只使用`pipeline` API，因为它对于文本生成来说已经足够了。

让我们从标准的GPT-2模型开始：

```python
from transformers import pipeline

# download & load GPT-2 model
gpt2_generator = pipeline('text-generation', model='gpt2')
```

首先，让我们使用GPT-2模型，通过从排名前50的候选词中采样来生成3个不同的句子：

```python
# generate 3 different sentences
# results are sampled from the top 50 candidates
sentences = gpt2_generator("To be honest, neural networks",
do_sample=True, top_k=50, temperature=0.6, max_length=128,
num_return_sequences=3)

for sentence in sentences:
    print(sentence["generated_text"])
    print("="*50)
```

输出：

```
Setting `pad_token_id` to `eos_token_id`:50256 for open-end generation.

To be honest, neural networks are still not very powerful. So they can't perform a lot of complex tasks like predicting the future — and they can't do that. They're just not very good at learning.

Instead, researchers are using the deep learning technology that's built into the brain to learn from the other side of the brain. It's called deep learning, and it's pretty straightforward.

For example, you can do a lot of things that are still not very well understood by the outside world. For example, you can read a lot of information, and it's a lot easier to understand what the person

========================================

To be honest, neural networks are not perfect, but they are pretty good at it. I've used them to build a lot of things. I've built a lot of things. I'm pretty good at it.

When we talk about what we're doing with our AI, it's kind of like a computer is going to go through a process that you can't see. It's going to have to go through it for you to see it. And then you can see it. And you can see it. It's going to be there for you. And then it's going to be there for you to see it

========================================

To be honest, neural networks are going to be very interesting to study for a long time. And they're going to be very interesting to read, because they're going to be able to learn a lot from what we've learned. And this is where the challenge is, and this is also something that we've been working on, is that we can take a neural network and make a neural network that's a lot simpler than a neural network, and then we can do that with a lot more complexity.

So, I think it's possible that in the next few years, we may be able to make a neural network that

========================================
```

我将`top_k`设置为50，这意味着我们选择概率最高的50个词汇标记进行过滤，我们还将`temperature`降低到0.6（默认为1），以增加选择高概率标记的概率，将其设置为0等同于[贪心搜索](即选择最可能的标记)。

请注意，第三个句子被截断且未完成，你可以随时增加`max_length`以生成更多标记。

通过将输入文本传递给`TextGenerationPipeline`(pipeline对象)，我们将参数传递给 `model.generate()` 方法。因此，我强烈建议你查阅 [model.generate() 参考文档](https://huggingface.co/docs/transformers/main_classes/text_generation#transformers.GenerationConfig) 中的参数，以进行更自定义的生成。我还建议你阅读[这篇博文](https://huggingface.co/blog/how-to-generate)，它解释了该方法提供的大部分解码技术。

现在我们已经探索了 GPT-2，是时候深入了解迷人的 GPT-J 了：

### 下载并加载 GPT-J 模型！其大小为 22.5GB

```python
gpt_j_generator = pipeline('text-generation', model='EleutherAI/gpt-j-6B')
```

模型大小约为 22.5GB，请确保你的环境能够将模型加载到内存中。我使用的是 Google Colab 上的高内存实例，运行得相当好。然而，生成句子可能需要一些时间，特别是当你传递一个较高的 `max_length` 值时。

让我们传递相同的参数，但使用不同的提示：

### 使用 TOP-K 采样生成句子

```python
sentences = gpt_j_generator("To be honest, robots will", do_sample=True, top_k=50, temperature=0.6, max_length=128, num_return_sequences=3)

for sentence in sentences:
    print(sentence["generated_text"])
    print("="*50)
```

### 输出：

```
Setting `pad_token_id` to `eos_token_id`:50256 for open-end generation.

To be honest, robots will never replace humans.

The reason is simple: We humans are far more complex than the average robot.
```



# 人脑的复杂性

人脑是一个复杂性的奇迹，能够同时执行成千上万的任务。人脑中有超过 1000 亿个神经元，每个神经元之间有超过 10,000 个连接，神经元每秒能够放电超过一百万次。

我们拥有一个能够推理、学习和记忆事物的大脑。我们可以学习并终身保留信息。我们可以交流、协作并共同努力实现目标。我们可以学习语言、演奏乐器。

---

# 机器人取代人类工作的可能性

说实话，机器人可能会取代许多人类的工作。

这是牛津大学一个经济学家团队的预测。他们说，未来我们可以期待看到更多机器人从事那些单调、重复和危险的工作。即使是像管家这样简单的工作也可能成为过去。研究人员还认为，随着时间的推移，机器人将变得更便宜、更通用。

机器人管家的想法一直很流行。一家公司已经开始了一项试验，提供一个机器人来照顾你的家。

---

# 机器人不会取代人类劳动力

说实话，机器人永远不会取代人类劳动力。这不是“是否”的问题，而是“何时”的问题。我不敢相信我正在写这个，但我很高兴我这么做了。

让我们从机器人做什么开始。机器人是一种技术形式。技术和机器之间是有区别的。机器是为执行特定任务而设计的物理对象。技术是机器的系统。

例如，一台机器可以用于特定目的，但它仍然需要人类来操作它。技术可以是...

---

# 使用 GPT-J 生成代码

老实说，我无法分辨这是由神经网络生成的还是由人类撰写的！

由于 `GPT-J` 和其他 `EleutherAI` 预训练模型是在 `Pile` 数据集上训练的，它不仅可以生成英文文本，还可以谈论任何事情，让我们尝试生成 Python 代码：

## 生成 Python 代码

```python
print(gpt_j_generator(
"""
import os

### 列出所有非洲国家
""",
do_sample=True, top_k=10, temperature=0.05, max_length=256)[0]["generated_text"]))
```

### 输出

```python
import os

### 列出所有非洲国家
african_countries = ['Algeria', 'Angola', 'Benin', 'Burkina Faso', 'Burundi', 'Cameroon', 'Cape Verde', 'Central African Republic', 'Chad', 'Comoros',
'Congo', 'Democratic Republic of Congo', 'Djibouti', 'Egypt', 'Equatorial Guinea', 'Eritrea', 'Ethiopia', 'Gabon', 'Gambia', 'Ghana', 'Guinea', 'Guinea-Bissau', 'Kenya', 'Lesotho', 'Liberia', 'Libya', 'Madagascar', 'Malawi', 'Mali', 'Mauritania', 'Mauritius', 'Morocco', 'Mozambique', 'Namibia', 'Niger', 'Nigeria', 'Rwanda', 'Sao Tome and Principe', 'Senegal', 'Sierra Leone', 'Somalia', 'South Africa', 'South Sudan', 'Sudan', 'Swaziland', 'Tanzania', 'Togo', 'Tunisia']
```

我用一个 `import os` 语句提示模型，表明这是 Python 代码，并添加了一个关于列出非洲国家的注释。令人惊讶的是，它不仅正确掌握了 Python 的语法，生成了非洲国家，而且还按字母顺序排列了这些国家，并选择了一个合适的变量名！

我绝对邀请你尝试使用这个模型，如果你发现任何更有趣的东西，请在评论中告诉我。

请注意，我将 `temperature` 降低到了 `0.05`，因为这并非真正的开放式生成，我希望非洲国家和 Python 语法都是正确的。我尝试过在这种类型的生成中提高温度，结果导致了误导性的生成。

## 生成 OpenCV 代码

再来一个 Python 提示：

```python
print(gpt_j_generator(
"""
import cv2
image = "image.png"

### 加载图像并翻转它
""",
do_sample=True, top_k=10, temperature=0.05, max_length=256)[0]["generated_text"]))
```

输出：

```python
import cv2
image = "image.png"

### 加载图像并翻转它
img = cv2.imread(image)
img = cv2.flip(img, 1)

### 将图像调整为更小的尺寸
img = cv2.resize(img, (100, 100))

### 将图像转换为灰度图
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

### 对图像进行阈值处理以获得黑白图像
thresh = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY)

### 显示图像
cv2.imshow("thresh", thresh)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

模型成功生成了可工作的 OpenCV 代码，它加载了图像，对图像应用了 `cv2.flip()` 函数并调整了大小，然后继续将图像转换为黑白，很有趣。

## 生成 Bash 脚本

接下来，让我们尝试 Bash 脚本：

```python
### 完整的 bash 脚本！
print(gpt_j_generator(
"""
### 获取 /opt 目录中的 .py 文件
ls *.py /opt

### 获取公共 IP 地址
""", max_length=256, top_k=50, temperature=0.05, do_sample=True)[0]["generated_text"]))
```

看看这个：

```bash
### 获取 /opt 目录中的 .py 文件
ls *.py /opt

### 获取公共 IP 地址
ip addr show dev eth0 | grep inet | awk '{print $2}' | cut -d/ -f1

### 获取 MAC 地址
ip link show dev eth0 | grep HWaddr | awk '{print $2}' | cut -d/ -f1

### 获取 IP 地址
ip addr show dev eth0 | grep inet | awk '{print $2}' | cut -d/ -f1
```

第一个命令在我的机器上运行得非常完美！

## 生成 Nginx 安装脚本

另一个 shell 脚本：

```python
### 生成 bash 脚本！
print(gpt_j_generator(
"""
### 更新仓库
sudo apt-get update

### 安装并启动 nginx
""", max_length=128, top_k=50, temperature=0.1, do_sample=True)[0]["generated_text"]))
```

我已经使用 `apt-get` 命令更新了仓库，并提示尝试生成安装和启动 Nginx 的命令，以下是输出：

```bash
### 更新仓库
sudo apt-get update

### 安装并启动 nginx
sudo apt-get install nginx
sudo service nginx start

### 创建一个新用户
sudo useradd -m -s /bin/bash -G sudo -u www-data www-data

### 将用户添加到 sudoers 文件
sudo visudo

### 将用户添加到 www-data 组
sudo usermod -aG www-data www-data

### 将用户添加到 www-data 组
sudo usermod -aG www-data www-data

### 添加
```

模型成功生成了安装 Nginx 和启动 Web 服务器的两个负责命令！然后它尝试创建一个用户并将其添加到 sudoers 中。然而，请注意重复，我们可以通过设置 `repetition_penalty` 参数（默认值为 1，即无惩罚）来消除这一点，更多信息请查看[这篇论文](https://arxiv.org/abs/1909.05858)。

## 生成 Java 代码

现在尝试 Java，用一个包裹在 `Test` 类中的 Java main 函数提示模型，并添加一个注释来打印前 20 个斐波那契数：

```python
### Java 代码！
print(gpt_j_generator(
"""
public class Test {
public static void main(String[] args){
    // 打印前 20 个斐波那契数
""", max_length=256, top_k=50, temperature=0.1, do_sample=True)[0]["generated_text"]))
```

非凡的是，模型添加了生成斐波那契数的完整 Java 代码：

```java
public class Test {
public static void main(String[] args){
    // 打印前 20 个斐波那契数
    for(int i=0;i<20;i++){
        System.out.println(fibonacci(i));
    }
}
public static int fibonacci(int n){
    if(n<2){
        return n;
    }
    else{
```

## 结论

好了，本教程到此结束，我们通过生成如此有趣的文本获得了许多乐趣。

如果你运行上面的代码片段，你肯定会得到与我不同的结果，因为我们通过将参数 `do_sample` 设置为 `True` 来从令牌分布中进行采样。请务必通过查看 [Huggingface 的这篇博客文章](https://huggingface.co/blog/how-to-generate)、[model.generate() 方法参数](https://huggingface.co/transformers/main_classes/model.html#transformers.GenerationMixin.generate)来探索不同的解码方法。

## 源代码

`textgeneration_transformers.py`：

```python
# -*- coding: utf-8 -*-
"""TextGeneration-Transformers-PythonCodeTutorial.ipynb

Automatically generated by Colaboratory.

Original file is located at
    https://colab.research.google.com/drive/1OUgJ92vQeFFYatf5gwtGulhA-mFwS0Md
"""

# !pip install transformers
from transformers import pipeline

# download & load GPT-2 model
gpt2_generator = pipeline('text-generation', model='gpt2')

# generate 3 different sentences
# results are sampled from the top 50 candidates
sentences = gpt2_generator("To be honest, neural networks", do_sample=True, top_k=50, temperature=0.6, max_length=128, num_return_sequences=3)
for sentence in sentences:
    print(sentence["generated_text"])
    print("="*50)
```

```python
# download & load GPT-J model! It's 22.5GB in size
gpt_j_generator = pipeline('text-generation', model='EleutherAI/gpt-j-6B')
```

```python
# generate sentences with TOP-K sampling
sentences = gpt_j_generator("To be honest, robots will", do_sample=True, top_k=50, temperature=0.6,
                             max_length=128, num_return_sequences=3)
for sentence in sentences:
    print(sentence["generated_text"])
    print("="*50)
```

```python
# generate Python Code!
print(gpt_j_generator("""
import os

# make a list of all african countries
""",
    do_sample=True, top_k=10, temperature=0.05, max_length=256)[0]["generated_text"])
```

```python
print(gpt_j_generator("""
import cv2
image = "image.png"

# load the image and flip it
""",
    do_sample=True, top_k=10, temperature=0.05, max_length=256)[0]["generated_text"])
```

```python
# complete bash script!
print(gpt_j_generator("""
# get .py files in /opt directory
ls *.py /opt

# get public ip address
""",
    max_length=256, top_k=50, temperature=0.05, do_sample=True)[0]["generated_text"])
```

```python
# generating bash script!
print(gpt_j_generator(
"""
# update the repository
sudo apt-get update

# install and start nginx
""", max_length=128, top_k=50, temperature=0.1, do_sample=True)[0]["generated_text"])
```

```python
# Java code!
print(gpt_j_generator(
"""
public class Test {
public static void main(String[] args){
    // printing the first 20 fibonacci numbers
""", max_length=128, top_k=50, temperature=0.1, do_sample=True)[0]["generated_text"])
```

```python
# Commented out IPython magic to ensure Python compatibility.
# LATEX!
print(gpt_j_generator(
r"""
# % list of Asian countries
\begin{enumerate}
""", max_length=128, top_k=15, temperature=0.1, do_sample=True)[0]["generated_text"])
```

---

# 第五章：在 Python 中使用 Transformers 进行语音识别

学习如何在 `Huggingface transformers` 库的帮助下，使用 `wav2vec2` transformer 在 Python 中执行自动语音识别（ASR）。

自动语音识别（ASR）是将人类语音转换为数字文本的技术。本教程将深入探讨使用 `Huggingface transformers` 库在 Python 中实现的当前最先进的模型——`Wav2vec2`。

[Wav2Vec2](https://huggingface.co/transformers/model_doc/wav2vec2.html) 是一个预训练模型，它首先仅在语音音频上进行训练（自监督），然后在转录的语音数据（[LibriSpeech](https://www.openslr.org/12) 数据集）上进行微调。它的性能优于之前的半监督模型。

与掩码语言建模类似，`Wav2Vec2` 通过多层卷积神经网络对语音音频进行编码，然后对生成的潜在语音表示的片段进行掩码。这些表示随后被输入到 Transformer 网络中以构建上下文化的表示；更多信息请查看 [Wav2Vec2 论文](https://arxiv.org/abs/2006.11477)。

首先，让我们安装所需的库：

```bash
pip install transformers
```



$ pip3 install transformers==4.11.2 soundfile sentencepiece torchaudio pydub pyaudio

我们将使用 [torchaudio](https://pytorch.org/audio/stable/index.html) 来加载音频文件。请注意，如果你要在自己的环境中使用代码，需要安装 `PyAudio`；如果在 Colab 环境中，则需要安装 `PyDub`。我们将使用它们在 Python 中从麦克风录制音频。

### 入门

让我们导入库：

```python
from transformers import *
import torch
import soundfile as sf
# import librosa
import os
import torchaudio
```

接下来，加载 wav2vec2 的处理器和模型权重：

```python
# model_name = "facebook/wav2vec2-base-960h" # 360MB
model_name = "facebook/wav2vec2-large-960h-lv60-self" # 1.18GB
processor = Wav2Vec2Processor.from_pretrained(model_name)
model = Wav2Vec2ForCTC.from_pretrained(model_name)
```

wav2vec 有两种最常用的模型架构和权重。`wav2vec2-base-960h` 是一个基础架构，大小约为 360MB，它在干净测试集上实现了 3.4% 的 [词错误率（WER）](https://huggingface.co/transformers/main_classes/model.html#transformers.Wav2Vec2ForCTC)，并在 16kHz 采样的语音音频上使用 960 小时的 LibriSpeech 数据集进行训练。

另一方面，`wav2vec2-large-960h-lv60-self` 是一个更大的模型，大小约为 1.18GB（可能无法放入你的笔记本电脑内存），但在干净测试集上实现了 1.9% 的 WER（越低越好）。因此，这个模型在识别方面要好得多，但更重，推理时间也更长。请随意选择最适合你的模型。

Wav2Vec2 是使用 [连接主义时间分类（CTC）](https://distill.pub/2017/ctc/) 训练的，这就是为什么我们使用 `Wav2Vec2ForCTC` 类来加载模型。

接下来，这里有一些音频样本：

```python
# audio_url = "https://github.com/x4nth055/pythoncode-tutorials/raw/master/machine-learning/speech-recognition/16-122828-0002.wav"
audio_url = "https://github.com/x4nth055/pythoncode-tutorials/raw/master/machine-learning/speech-recognition/30-4447-0004.wav"
# audio_url = "https://github.com/x4nth055/pythoncode-tutorials/raw/master/machine-learning/speech-recognition/7601-291468-0006.wav"
```

### 准备音频文件

请随意选择上述任何音频文件。下面的单元格加载音频文件：

```python
# load our wav file
speech, sr = torchaudio.load(audio_url)
speech = speech.squeeze()
# or using librosa
# speech, sr = librosa.load(audio_file, sr=16000)
sr, speech.shape
```

```
(16000, torch.Size([274000]))
```

`torchaudio.load()` 函数加载音频文件并返回音频向量和采样率。如果输入是 URL，它还会自动下载文件。如果是磁盘上的路径，它也会加载。

请注意，我们同样使用了 `squeeze()` 方法，其作用是移除大小为1的维度。也就是说，将张量从 `(1, 274000)` 转换为 `(274000,)`。

接下来，我们需要确保输入模型的音频文件采样率为16000Hz，因为wav2vec2模型是在此采样率下训练的：

```python
# 将音频采样率从任意值重采样到16000
resampler = torchaudio.transforms.Resample(sr, 16000)
speech = resampler(speech)
speech.shape
```

```
torch.Size([274000])
```

我们使用了 `torchaudio.transforms` 中的 `Resample`，它帮助我们动态地将加载的音频文件从一种采样率转换为另一种。

在进行推理之前，我们将音频向量传递给wav2vec2处理器：

```python
# 对我们的wav进行分词
input_values = processor(speech, return_tensors="pt", sampling_rate=16000)["input_values"]
input_values.shape
```

```
torch.Size([1, 274000])
```

我们指定了 `sampling_rate`，并向 `return_tensors` 参数传递 `"pt"`，以在结果中获取PyTorch张量。

### 执行推理

现在，让我们将向量传入模型：

```python
logits = model(input_values)["logits"]
logits.shape
```

```
torch.Size([1, 856, 32])
```

将logits传递给 `torch.argmax()` 以获取可能的预测：

```python
# 使用argmax获取预测的ID
predicted_ids = torch.argmax(logits, dim=-1)
predicted_ids.shape
```

```
torch.Size([1, 856, 32])
```

将它们解码回文本，同时我们将文本转换为小写，因为原文是全大写的：

```python
# 将ID解码为文本
transcription = processor.decode(predicted_ids[0])
transcription.lower()
```

and missus goddard three ladies almost always at the service of an invitation from hartfield and who were fetched and carried home so often that mister woodhouse thought it no hardship for either james or the horses had it taken place only once a year it would have been a grievance

### 代码总结

现在，让我们将之前的所有代码整合到一个函数中，该函数接受音频路径并返回转录文本：

```python
def get_transcription(audio_path):
    # 加载我们的wav文件
    speech, sr = torchaudio.load(audio_path)
    speech = speech.squeeze()
    # 或者使用librosa
    # speech, sr = librosa.load(audio_file, sr=16000)
    # 将音频采样率从任意值重采样到16000
    resampler = torchaudio.transforms.Resample(sr, 16000)
    speech = resampler(speech)
    # 对我们的wav进行分词
    input_values = processor(speech, return_tensors="pt",
                             sampling_rate=16000)["input_values"]
    # 执行推理
    logits = model(input_values)["logits"]
    # 使用argmax获取预测的ID
    predicted_ids = torch.argmax(logits, dim=-1)
    # 将ID解码为文本
    transcription = processor.decode(predicted_ids[0])
    return transcription.lower()
```

太棒了，你可以传入任何音频语音文件路径：

```python
get_transcription("http://www0.cs.ucl.ac.uk/teaching/GZ05/samples/lathe.wav")
```

a late is a big tool grab every dish of sugar

## 结论

太棒了，现在如果你想使用自己的声音，我已经在notebooks中准备了一个使用麦克风录音的代码片段。请随意选择你使用的环境：

- [Colab环境](https://colab.research.google.com/)
- [本地环境](https://github.com/huggingface/transformers/tree/main/examples/pytorch/speech-recognition)

请注意，还有其他由不同人员训练的、针对英语以外语言的wav2vec2权重。请查看[模型页面](https://huggingface.co/models?pipeline_tag=automatic-speech-recognition&sort=downloads)并按你期望的语言进行筛选，以获取所需的模型。

## 源代码：

`AutomaticSpeechRecognition_PythonCodeTutorial.py`

```python
# %%
# !pip install transformers==4.11.2 datasets soundfile sentencepiece torchaudio pyaudio
# %%
from transformers import *
import torch
import soundfile as sf
# import librosa
import os
import torchaudio
# %%
# model_name = "facebook/wav2vec2-base-960h" # 360MB
model_name = "facebook/wav2vec2-large-960h-lv60-self" # 1.18GB
processor = Wav2Vec2Processor.from_pretrained(model_name)
```

```python
model = Wav2Vec2ForCTC.from_pretrained(model_name)
```

```python
# %%
# audio_url = "https://github.com/x4nth055/pythoncode-tutorials/raw/master/machine-learning/speech-recognition/16-122828-0002.wav"
audio_url = "https://github.com/x4nth055/pythoncode-tutorials/raw/master/machine-learning/speech-recognition/30-4447-0004.wav"
# audio_url = "https://github.com/x4nth055/pythoncode-tutorials/raw/master/machine-learning/speech-recognition/7601-291468-0006.wav"
```

```python
# %%
# 加载我们的wav文件
speech, sr = torchaudio.load(audio_url)
speech = speech.squeeze()
# 或者使用librosa
# speech, sr = librosa.load(audio_file, sr=16000)
sr, speech.shape
```

```python
# %%
# 将音频采样率从任意值重采样到16000
resampler = torchaudio.transforms.Resample(sr, 16000)
speech = resampler(speech)
speech.shape
```

```python
# %%
# 对我们的wav进行分词
input_values = processor(speech, return_tensors="pt", sampling_rate=16000)["input_values"]
input_values.shape
```

```python
# %%
### 执行推理
logits = model(input_values)["logits"]
logits.shape
```

```python
# %%
# 使用argmax获取预测的ID
predicted_ids = torch.argmax(logits, dim=-1)
predicted_ids.shape
```

```python
# %%
# 将ID解码为文本
transcription = processor.decode(predicted_ids[0])
transcription.lower()
```

```python
# %%
def get_transcription(audio_path):
    # 加载我们的wav文件
    speech, sr = torchaudio.load(audio_path)
    speech = speech.squeeze()
    # 或者使用librosa
    # speech, sr = librosa.load(audio_file, sr=16000)
    # 将音频采样率从任意值重采样到16000
    resampler = torchaudio.transforms.Resample(sr, 16000)
    speech = resampler(speech)
    # 对我们的wav进行分词
    input_values = processor(speech, return_tensors="pt", sampling_rate=16000)["input_values"]
    # 执行推理
    logits = model(input_values)["logits"]
    # 使用argmax获取预测的ID
    predicted_ids = torch.argmax(logits, dim=-1)
    # 将ID解码为文本
    transcription = processor.decode(predicted_ids[0])
    return transcription.lower()
```

```python
# %%
get_transcription(audio_url)
```

```python
# %%
import pyaudio
import wave
```

```python
# 你想要录制到的输出文件名
filename = "recorded.wav"
# 设置块大小为1024个样本
chunk = 1024
# 采样格式
FORMAT = pyaudio.paInt16
# 单声道，如果你想立体声则改为2
channels = 1
# 每秒44100个样本
sample_rate = 16000
record_seconds = 10
# 初始化PyAudio对象
p = pyaudio.PyAudio()
# 打开流对象作为输入和输出
stream = p.open(format=FORMAT,
                channels=channels,
                rate=sample_rate,
                input=True,
                output=True,
                frames_per_buffer=chunk)
frames = []
print("Recording...")
for i in range(int(sample_rate / chunk * record_seconds)):
    data = stream.read(chunk)
    # 如果你想在录音时听到自己的声音
    # stream.write(data)
    frames.append(data)
print("Finished recording.")
# 停止并关闭流
stream.stop_stream()
stream.close()
# 终止pyaudio对象
p.terminate()
# 保存音频文件
# 以'write bytes'模式打开文件
wf = wave.open(filename, "wb")
# 设置声道数
wf.setnchannels(channels)
# 设置采样格式
wf.setsampwidth(p.get_sample_size(FORMAT))
```



# 设置采样率

`wf.setframerate(sample_rate)`

# 将帧写入为字节

`wf.writeframes(b"".join(frames))`

# 关闭文件

`wf.close()`

```
# %%
get_transcription("recorded.wav")
# %%
```

# 第6章：使用Python中的Transformer进行机器翻译

学习如何使用Huggingface transformer模型，通过`transformers`和`PyTorch`库在Python中对多种语言执行机器翻译。

机器翻译是使用[机器学习](https://example.com)自动将文本从一种语言翻译成另一种语言的过程，翻译过程中无需任何人工干预。

神经机器翻译在近年来兴起，超越了所有先前的方法。更具体地说，基于注意力机制的神经网络——Transformer，在这项任务上表现出色。

本教程将教你如何在不进行任何训练的情况下执行机器翻译。换句话说，我们将使用来自[Huggingface transformer模型](https://example.com)的预训练模型。

我们将使用的Helsinki-NLP模型主要是在[OPUS数据集](https://example.com)上训练的，这是一个来自网络的翻译文本集合；它是免费的在线数据。

你可以创建一个新的空Python notebook或文件来开始。你也可以通过点击上方或下方的 **Open In Colab** 按钮，在Colab中使用notebook。首先，让我们安装所需的库：

```
$ pip install transformers==4.12.4 sentencepiece
```

导入`transformers`：

```
from transformers import *
```

### 使用 Pipeline API

让我们首先从库的`pipeline` API开始；我们将使用由 [Helsinki-NLP](https://huggingface.co/Helsinki-NLP) 训练的模型。你可以查看他们的页面，了解他们提供的可用模型：

```python
# 源语言和目标语言
src = "en"
dst = "de"

task_name = f"translation_{src}_to_{dst}"
model_name = f"Helsinki-NLP/opus-mt-{src}-{dst}"

translator = pipeline(task_name, model=model_name, tokenizer=model_name)
```

`src`和`dst`分别是源语言和目标语言。你可以根据需要随意更改。我们根据源语言和目标语言动态更改`task_name`和`model_name`的名称，然后通过指定`model`和`tokenizer`参数来初始化`pipeline`。让我们测试一下：

```python
translator("You're a genius.")[0]["translation_text"]
```

输出：

```
Du bist ein Genie.
```

`Pipeline` API非常简单；我们只需将文本传递给`translator` pipeline对象即可获得输出。

好的，让我们测试一段来自维基百科的较长文本：

```python
article = """
Albert Einstein ( 14 March 1879 – 18 April 1955) was a German-born theoretical physicist, widely acknowledged to be one of the greatest physicists of all time.

Einstein is best known for developing the theory of relativity, but he also made important contributions to the development of the theory of quantum mechanics.

Relativity and quantum mechanics are together the two pillars of modern physics.

His mass–energy equivalence formula E = mc2, which arises from relativity theory, has been dubbed "the world's most famous equation".

His work is also known for its influence on the philosophy of science.

He received the 1921 Nobel Prize in Physics "for his services to theoretical physics, and especially for his discovery of the law of the photoelectric effect", a pivotal step in the development of quantum theory.

His intellectual achievements and originality resulted in "Einstein" becoming synonymous with "genius"
"""

translator(article)[0]["translation_text"]
```

输出：

Albert Einstein (* 14. März 1879 – 18. April 1955) war ein deutscher theoretischer Physiker, der allgemein als einer der größten Physiker aller Zeiten anerkannt wurde.
Einstein ist am besten für die Entwicklung der Relativitätstheorie bekannt, aber er leistete auch wichtige Beiträge zur Entwicklung der Quantenmechaniktheorie.
Relativität und Quantenmechanik sind zusammen die beiden Säulen der modernen Physik.
Seine Massenenergieäquivalenzformel E = mc2, die aus der Relativitätstheorie hervorgeht, wurde als „die berühmteste Gleichung der Welt" bezeichnet.
Seine Arbeit ist auch für ihren Einfluss auf die Philosophie der Wissenschaft bekannt.
Er erhielt 1921 den Nobelpreis für Physik „für seine Verdienste um die theoretische Physik und vor allem für seine Entdeckung des Gesetzes über den photoelektrischen Effekt", einen entscheidenden Schritt in der Entwicklung der Quantentheorie.
Seine intellektuellen Leistungen und Originalität führten dazu, dass „Einstein" zum Synonym für „Genius" wurde.

我已经在 [Google Translate](https://translate.google.com/) 上测试了这个输出，将其翻译回英文，看起来是一个非常出色的翻译！

**相关：** [如何在 Python 中使用 Transformers 改写文本](https://example.com/)。

### 手动加载模型

由于`pipeline`在翻译生成过程中没有提供太多灵活性，让我们使用模型和分词器进行手动操作：

```python
def get_translation_model_and_tokenizer(src_lang, dst_lang):
    """
    给定源语言和目标语言，返回相应的模型
    语言代码请参见此处：https://developers.google.com/admin-sdk/directory/v1/languages
    对于 3 个字符的语言代码，你可以通过谷歌搜索获取代码！
    """
    # 构建我们的模型名称
    model_name = f"Helsinki-NLP/opus-mt-{src}-{dst}"

    # 初始化分词器和模型
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForSeq2SeqLM.from_pretrained(model_name)

    # 返回它们以供使用
    return model, tokenizer
```

上述函数根据源语言和目标语言的`src_lang`和`dst_lang`返回相应的模型。有关语言代码列表，请查看[此页面](https://huggingface.co/docs/transformers/model_sharing)。例如，让我们尝试从英语翻译到中文：

```python
# 源语言和目标语言
src = "en"
dst = "zh"

model, tokenizer = get_translation_model_and_tokenizer(src, dst)
```

要翻译我们之前的段落，我们首先需要对文本进行分词：

```python
# 使用适当的分词器将文本编码为整数张量
inputs = tokenizer.encode(article, return_tensors="pt", max_length=512, truncation=True)
print(inputs)
```

输出：

```
tensor([[32614, 53456, 22, 992, 776, 822, 4048, 8, 3484, 822, 820, 50940, 17, 43, 13, 8214, 16, 32941, 34899, 60593, 2, 5514, 7131, 9, 34, 141, 4, 3, 7680, 60593, 24, 4, 61, 220, 6, 53456, 32, 1109, 3305, 15, 320, 3, 19082, 4, 1294, 24030, 28453, 2, 187, 172, 81, 157, 435, 1061, 9, 3, 92, 4, 3, 19082, 4, 52682, 54813, 6, 45978, 28453, 7, 52682, 54813, 46, 1105, 3, 263, 12538, 4, 6683, 46089, 6, 1608, 3196, 3484, 45425, 50560, 14655, 509, 8, 6873, 4374, 149, 9132, 62, 22703, 51, 1294, 24030, 28453, 19082, 2, 66, 74, 16044, 18553, 258, 40, 1862, 431, 23, 24, 447, 23761, 47364, 10594, 1608, 119, 32, 81, 3305, 15, 45, 6748, 19, 3, 34857, 4, 4102, 6, 250, 948, 3, 912, 774, 38354, 33321, 11, 58505, 40, 4161, 175, 307, 9, 34899, 46089, 2, 7, 978, 15, 175, 34026, 4, 3, 191, 4, 3, 17952, 57867, 1766, 19622, 13, 29632, 2827, 11, 3, 92, 4, 52682, 19082, 6, 1608, 6875, 5710, 7, 5099, 2665, 3897, 11, 40, 338, 767, 40272, 480, 6588, 57380, 29, 40, 9994, 20506, 480, 0]])
```

`tokenizer.encode()`方法将文本编码为token并将其转换为ID，我们将`return_tensors`设置为`"pt"`，这样它将返回一个`PyTorch`张量。我们还将`max_length`设置为`512`，`truncation`设置为`True`。

现在让我们使用[贪心搜索](https://huggingface.co/docs/transformers/main_classes/text_generation#transformers.GenerationMixin.greedy_search)来生成翻译：

```python
# 使用贪心搜索生成翻译输出
greedy_outputs = model.generate(inputs)

# 解码输出并忽略特殊 token
print(tokenizer.decode(greedy_outputs[0], skip_special_tokens=True))
```

我们只需使用`model.generate()`方法获取输出，由于输出也是经过分词的，我们需要将它们解码回人类可读的格式。我们还将`skip_special_tokens`设置为`True`，这样我们就不会看到像`<pad>`这样的token。以下是输出：

> 阿尔伯特·爱因斯坦 (1879 年 3 月 14 日至 1955 年 4 月 18 日 ) 是德国出生的理论物理学家，被广泛承认是有史以来最伟大的物理学家之一。爱因斯坦以发展相对论闻名，但他也为量子力学理论的发展做出了重要贡献。相对论和量子力学是现代物理学的两大支柱。他的质量 —— 能源等值公式 E = mc2 来自相对论，被称作“世界最著名的方程”。他的工作也因其对科学哲学的影响而著称。他获得了 1921 年诺贝尔物理奖，“因为他对理论物理学的服务，特别是他发现了光电效应法”，这是量子理论发展的关键一步。他的智力成就和创举导致“Einstein”成为“genius”的同义词。

你也可以使用[束搜索](https://huggingface.co/docs/transformers/main/en/main_classes/text_generation#transformers.GenerationMixin.generate)而不是贪心搜索，这可能会生成更好的翻译：

```python
# 使用束搜索生成翻译输出
beam_outputs = model.generate(inputs, num_beams=3)

# 解码输出并忽略特殊 token
print(tokenizer.decode(beam_outputs[0], skip_special_tokens=True))
```

我们将`num_beams`设置为`3`。我建议阅读[这篇博文](https://huggingface.co/blog/beam-search)或我们关于[文本摘要](https://huggingface.co/docs/transformers/tasks/summarization)和[对话式 AI 聊天机器人](https://huggingface.co/docs/transformers/tasks/conversational)的教程，以获取更多关于束搜索的信息。输出：

> 阿尔伯特·爱因斯坦 (1879 年 3 月 14 日至 1955 年 4 月 18 日 ) 是德国出生的理论物理学家，被广泛承认是有史以来最伟大的物理学家之一。爱因斯坦以发展相对论闻名，但他也为量子力学理论的发展做出了重要贡献。相对论和量子力学是现代物理学的两大支柱。来自相对论的其质量 —— 能源等值公式 E=mc2 被称作“世界上最著名的方程式”。他的工作也因其对科学哲学的影响而著称。他获得了 1921 年诺贝尔物理奖，“因为他对理论物理学的服务，特别是他发现了光电效应法”，这是量子理论发展的关键一步。他的智力成就和原创性使得“爱因斯坦”与“天才”成为同义词。

这是一个略有不同的翻译版本，当我使用[谷歌翻译](https://translate.google.com/)将它们翻译回英文时，两者似乎都是不错的翻译。

我们也可以一次性生成多个翻译：

```python
# 让我们更改目标语言
src = "en"
dst = "ar"

# 获取英-阿模型和分词器
model, tokenizer = get_translation_model_and_tokenizer(src, dst)

# 另一个例子
text = "It can be severe, and has caused millions of deaths around the world as well as lasting health problems in some who have survived the illness."

# 对文本进行分词
inputs = tokenizer.encode(text, return_tensors="pt", max_length=512, truncation=True)

# 这次我们使用5个束并返回5个序列，这样我们就可以比较了！
beam_outputs = model.generate(
    inputs,
    num_beams=5,
    num_return_sequences=5,
)
```



`early_stopping=True`,

)

for i, beam_output in enumerate(beam_outputs):

    print(tokenizer.decode(beam_output, skip_special_tokens=True))

    print("="*50)

```

وميك ن أنت تكون حادة ، وق د تسبب ت في ملابي ن الوفيا ت في جمي ع أنحا ء العالم ، فضل ا ع ن مشاك ل صحجي ة دائم ة في بع ص الذي ن نجو ا من المرض.

================================================================

وميك ن أنت تكون خطيرة ، وق د تسبب ت في ملابي ن الوفيا ت في جمي ع أنحا ء العالم ، فضل ا ع ن مشاك ل صحجي ة دائم ة في بع ص الذي ن نجو ا من المرض.

================================================================

وميك ن أنت تكون حادة ، وق د تسبب ت في ملابي ن الوفيا ت في جمي ع أنحا ء العالم ، فضل ا ع ن مشاك ل صحجي ة دائم ة لد ك بع ص الذي ن نجو ا من المرض.

================================================================

وميك ن أنت تكون حادة ، وق د تسبب ت في ملابي ن الوفيا ت في جمي ع أنحا ء العالم ، فضل ا ع ن مشاك ل صحجي ة دائم ة في بع ص من نجو ا من المرض.

================================================================

وميك ن أنت تكون حادة ، وق د تسبب ت في وفا ة ملابي ن الأشخا ص في جمي ع أنحا ء العالم ، فضل ا ع ن مشاك ل صحجي ة دائم ة في بع ص الذي ن نجو ا من المرض.

================================================================

## 结论

本教程到此结束！我建议你使用你的两种语言和你的文本，看看在`model.generate()`方法的参数方面，哪种最适合你。

如上所述，`model.generate()`方法中有很多参数，其中大部分在[Hugging Face博客文章](https://huggingface.co/blog)或我们关于[文本摘要](https://huggingface.co/blog/text-summarization)和[对话式AI聊天机器人](https://huggingface.co/blog/conversational-ai-chatbot)的教程中都有解释。

此外，Helsinki-NLP页面上有1300多个预训练模型，所以你的母语肯定在其中！

## 源代码：

`machine_translation.py`

```python
# -*- coding: utf-8 -*-

"""MachineTranslation-with-Transformers-PythonCode.ipynb

Automatically generated by Colaboratory.

Original file is located at

    https://colab.research.google.com/drive/1RIcKVMVRcKVbhoyqzy2s1KSchS4XJX2

"""

!pip install transformers==4.12.4 sentencepiece

from transformers import *

# 源语言和目标语言

src = "en"

dst = "de"

task_name = f"translation_{src}_to_{dst}"

model_name = f"Helsinki-NLP/opus-mt-{src}-{dst}"

translator = pipeline(task_name, model=model_name, tokenizer=model_name)

translator("You're a genius.")[0]["translation_text"]
```

```python
article = """

Albert Einstein ( 14 March 1879 – 18 April 1955) was a German-born theoretical physicist, widely acknowledged to be one of the greatest physicists of all time.

Einstein is best known for developing the theory of relativity, but he also made important contributions to the development of the theory of quantum mechanics.

Relativity and quantum mechanics are together the two pillars of modern physics.

His mass–energy equivalence formula E = mc2, which arises from relativity theory, has been dubbed "the world's most famous equation".

His work is also known for its influence on the philosophy of science.

He received the 1921 Nobel Prize in Physics "for his services to theoretical physics, and especially for his discovery of the law of the photoelectric effect", a pivotal step in the development of quantum theory.

His intellectual achievements and originality resulted in "Einstein" becoming synonymous with "genius"

"""
```

```python
translator(article)[0]["translation_text"]
```

```python
def get_translation_model_and_tokenizer(src_lang, dst_lang):

    """

    给定源语言和目标语言，返回相应的模型

    语言代码请参见此处：https://developers.google.com/admin-sdk/directory/v1/languages

    对于3个字符的语言代码，你可以通过谷歌搜索获取代码！

    """

    # 构建我们的模型名称

    model_name = f"Helsinki-NLP/opus-mt-{src}-{dst}"

    # 初始化分词器和模型

    tokenizer = AutoTokenizer.from_pretrained(model_name)

    model = AutoModelForSeq2SeqLM.from_pretrained(model_name)

    # 返回它们以供使用

    return model, tokenizer
```

```python
# 源语言和目标语言

src = "en"

dst = "zh"
```

```python
model, tokenizer = get_translation_model_and_tokenizer(src, dst)
```

```python
# 使用适当的分词器将文本编码为整数张量

inputs = tokenizer.encode(article, return_tensors="pt", max_length=512, truncation=True)

print(inputs)
```

```python
# 使用贪心搜索生成翻译输出

greedy_outputs = model.generate(inputs)

# 解码输出并忽略特殊标记

print(tokenizer.decode(greedy_outputs[0], skip_special_tokens=True))
```

```python
# 使用束搜索生成翻译输出

beam_outputs = model.generate(inputs, num_beams=3)

# 解码输出并忽略特殊标记

print(tokenizer.decode(beam_outputs[0], skip_special_tokens=True))
```

```python
# 让我们更改目标语言

src = "en"

dst = "ar"
```

```python
# 获取英-阿模型和分词器

model, tokenizer = get_translation_model_and_tokenizer(src, dst)
```

```python
# 另一个例子

text = "It can be severe, and has caused millions of deaths around the world as well as lasting health problems in some who have survived the illness."

# 对文本进行分词

inputs = tokenizer.encode(text, return_tensors="pt", max_length=512, truncation=True)

# 这次我们使用5个束并返回5个序列，这样我们就可以比较了！

beam_outputs = model.generate(

    inputs,

    num_beams=5,

    num_return_sequences=5,

    early_stopping=True,

)

for i, beam_output in enumerate(beam_outputs):

    print(tokenizer.decode(beam_output, skip_special_tokens=True))

    print("="*50)
```

# 第7章：使用Python中的Transformers从头训练BERT

学习如何使用Huggingface Transformers库在Python中，在你的自定义数据集上，针对掩码语言建模任务预训练BERT和其他Transformer模型。

预训练模型是在大型数据集上预先训练并保存以供直接使用或[微调](https://huggingface.co/docs/transformers/training)的模型。在本教程中，你将学习如何借助Python中的[Huggingface transformers](https://huggingface.co/docs/transformers/index)库，在你的自定义原始文本数据集上从头训练BERT（或任何其他Transformer模型）。

Transformer的预训练可以通过自监督任务完成，以下是在BERT上进行的一些流行任务：

- **掩码语言建模**：此任务包括遮蔽句子中一定比例的标记，模型被训练来预测这些被遮蔽的词语。我们将在本教程中使用这个任务。
- **下一句预测**：模型接收句子对作为输入，并学习预测该对中的第二个句子是否是原始文档中的后续句子。

首先，我们需要安装3个库：

```bash
$ pip install datasets transformers==4.18.0 sentencepiece
```

如果你想跟着做，请打开一个新的笔记本或Python文件，并导入必要的库：

```python
from datasets import *
```

```python
from transformers import *
from tokenizers import *
import os
import json
```

### 选择数据集

如果你打算预训练一个Transformer模型，那么你很可能拥有一个自定义数据集。但为了本教程的演示目的，我们将使用`cc_news`数据集，为此我们将使用[huggingface datasets](https://huggingface.co/docs/datasets)库。因此，请确保按照[此链接](https://huggingface.co/docs/datasets)将你的自定义数据集加载到该库中。

CC-News数据集包含来自全球新闻网站的新闻文章。它包含708,241篇于2017年1月至2019年12月间发布的英文新闻文章。

下载并准备数据集：

```python
# download and prepare cc_news dataset

dataset = load_dataset("cc_news", split="train")
```

该数据集中只有一个分割，因此我们需要将其划分为训练集和测试集：

```python
# split the dataset into training (90%) and testing (10%)

d = dataset.train_test_split(test_size=0.1)

d["train"], d["test"]
```

你也可以向`train_test_split()`方法传递`seed`参数，这样在多次运行后，划分出的集合将保持不变。

输出：

```
(Dataset({

    features: ['title', 'text', 'domain', 'date', 'description', 'url', 'image_url'],

    num_rows: 637416

}), Dataset({

    features: ['title', 'text', 'domain', 'date', 'description', 'url', 'image_url'],

    num_rows: 70825

}))
```

让我们看看它的样子：

```python
for t in d["train"]["text"][:3]:

    print(t)

    print("="*50)
```

输出（已精简）：

```
Pretty sure women wish men did this better too!!

Q: A recent survey showed that 1/3 of men wish they did THIS better. What is...<STRIPPED>

==================================================

× GoDaddy boots neo-Nazi site after a derogatory story on the Charlottesville victim

The Daily Stormer, a white supremacist and neo-Nazi website,...<STRIPPED>

==================================================

French bank Natixis under investigation over subprime losses

PARIS, Feb 15 Natixis has been placed under formal investigation...<STRIPPED>
```

如前所述，如果你有自己的自定义数据集，你可以按照上述方式设置数据集加载的[链接](https://huggingface.co/docs/datasets/loading#load-a-dataset-from-the-hub)，或者如果你的自定义数据集是一个所有句子都由换行符分隔的文本文件，你可以使用`LineByLineTextDataset`类。

然而，设置自定义数据集的一个更好方法是使用`split`命令或任何其他Python代码将你的文本文件分割成几个块文件，然后像我们上面所做的那样使用`load_dataset()`加载它们，如下所示：

```python
# if you have huge custom dataset separated into files

# load the splitted files

files = ["train1.txt", "train2.txt"] # train3.txt, etc.

dataset = load_dataset("text", data_files=files, split="train")
```



如果你的自定义数据是一个巨大的文件，那么你应该在使用`load_dataset()`函数加载之前，将其分成几个文本文件（例如在Linux或Colab上使用`split`命令），因为如果超出内存限制，运行时将会崩溃。

### 训练分词器

接下来，我们需要训练我们的分词器。为此，我们需要将数据集写入文本文件，因为这就是[tokenizers 库](https://huggingface.co/docs/tokenizers/quicktour)所要求的输入格式：

```python
# if you want to train the tokenizer from scratch (especially if you have custom
# dataset loaded as datasets object), then run this cell to save it as files
# but if you already have your custom data as text files, there is no point using this

def dataset_to_text(dataset, output_filename="data.txt"):
    """Utility function to save dataset text to disk,
    useful for using the texts to train the tokenizer
    (as the tokenizer accepts files)"""
    with open(output_filename, "w") as f:
        for t in dataset["text"]:
            print(t, file=f)

# save the training set to train.txt
dataset_to_text(d["train"], "train.txt")

# save the testing set to test.txt
dataset_to_text(d["test"], "test.txt")
```

上述代码单元格的主要目的是将数据集对象保存为文本文件。如果你的数据集已经是文本文件，那么你应该跳过此步骤。接下来，让我们定义一些参数：

```python
special_tokens = [
    "[PAD]", "[UNK]", "[CLS]", "[SEP]", "[MASK]", "<$>", "<T>"
]

# if you want to train the tokenizer on both sets
# files = ["train.txt", "test.txt"]

# training the tokenizer on the training set
files = ["train.txt"]

# 30,522 vocab is BERT's default vocab size, feel free to tweak
vocab_size = 30_522

# maximum sequence length, lowering will result to faster training (when increasing batch size)
max_length = 512

# whether to truncate
truncate_longer_samples = False
```

`files`列表是传递给分词器进行训练的文件列表。`vocab_size`是词表的大小。`max_length`是最大序列长度。

`truncate_longer_samples`是一个布尔值，指示我们是否截断长于`max_length`的句子。如果设置为`False`，我们将不会截断句子，而是将它们组合在一起并按`max_length`分割，因此所有生成的句子都将具有`max_length`的长度。

现在让我们训练分词器：

```python
# initialize the WordPiece tokenizer
tokenizer = BertWordPieceTokenizer()

# train the tokenizer
tokenizer.train(files=files, vocab_size=vocab_size,
                special_tokens=special_tokens)

# enable truncation up to the maximum 512 tokens
tokenizer.enable_truncation(max_length=max_length)
```

由于这是BERT，默认的分词器是[WordPiece](https://huggingface.co/docs/transformers/main/en/model_doc/bert#transformers.BertTokenizerFast)。因此，我们从`tokenizers`库中初始化`BertWordPieceTokenizer()`分词器类，并使用`train()`方法进行训练，这将需要几分钟才能完成。现在让我们保存它：

```python
model_path = "pretrained-bert"
```

```python
# make the directory if not already there
if not os.path.isdir(model_path):
    os.mkdir(model_path)

# save the tokenizer
tokenizer.save_model(model_path)

# dumping some of the tokenizer config to config file,
# including special tokens, whether to lower case and the maximum sequence length
with open(os.path.join(model_path, "config.json"), "w") as f:
    tokenizer_cfg = {
        "do_lower_case": True,
        "unk_token": "[UNK]",
        "sep_token": "[SEP]",
        "pad_token": "[PAD]",
        "cls_token": "[CLS]",
        "mask_token": "[MASK]",
        "model_max_length": max_length,
        "max_len": max_length,
    }
    json.dump(tokenizer_cfg, f)
```

`tokenizer.save_model()`方法将词表文件保存到该路径，我们还手动保存了一些分词器配置，例如特殊标记：

- `unk_token`：一个表示词表外标记的特殊标记，即使分词器是WordPiece分词器，`unk`标记也不是不可能出现的，但很罕见。
- `sep_token`：一个用于分隔同一输入中两个不同句子的特殊标记。
- `pad_token`：一个用于填充未达到最大序列长度的句子的特殊标记（因为标记数组必须大小相同）。
- `cls_token`：一个表示输入类别的特殊标记。
- `mask_token`：这是我们用于掩码语言建模（MLM）预训练任务的掩码标记。

分词器训练完成后，现在让我们加载它：

```python
# when the tokenizer is trained and configured, load it as BertTokenizerFast
tokenizer = BertTokenizerFast.from_pretrained(model_path)
```

当然，如果你想多次使用分词器，不必再次训练它，只需使用上面的单元格加载即可。

### 对数据集进行分词

现在我们已经准备好了分词器，下面的代码负责对数据集进行分词：

```python
def encode_with_truncation(examples):
    """Mapping function to tokenize the sentences passed with truncation"""
    return tokenizer(examples["text"], truncation=True, padding="max_length",
                     max_length=max_length, return_special_tokens_mask=True)

def encode_without_truncation(examples):
    """Mapping function to tokenize the sentences passed without truncation"""
    return tokenizer(examples["text"], return_special_tokens_mask=True)

# the encode function will depend on the truncate_longer_samples variable
encode = encode_with_truncation if truncate_longer_samples else encode_without_truncation

# tokenizing the train dataset
train_dataset = d["train"].map(encode, batched=True)

# tokenizing the testing dataset
test_dataset = d["test"].map(encode, batched=True)

if truncate_longer_samples:
    # remove other columns and set input_ids and attention_mask as PyTorch tensors
    train_dataset.set_format(type="torch", columns=["input_ids", "attention_mask"])
    test_dataset.set_format(type="torch", columns=["input_ids", "attention_mask"])
else:
    # 移除其他列，仅保留它们作为Python列表
    test_dataset.set_format(columns=["input_ids", "attention_mask", "special_tokens_mask"])
    train_dataset.set_format(columns=["input_ids", "attention_mask", "special_tokens_mask"])
```

我们用于对数据集进行分词的`encode()`回调函数取决于`truncate_longer_samples`这个布尔变量。如果设置为`True`，那么我们会截断超过最大序列长度（`max_length`参数）的句子。否则，我们不会截断。

接下来，在将`truncate_longer_samples`设置为`False`的情况下，我们需要将未截断的样本拼接在一起，并将它们切割成固定大小的向量，因为模型在训练时期望接收固定长度的序列：

```python
from itertools import chain

# 主要的数据处理函数，它将拼接我们数据集中的所有文本，并生成长度为
# max_seq_length的文本块。
# 取自：
# https://github.com/huggingface/transformers/blob/main/examples/pytorch/language-modeling/run_mlm.py

def group_texts(examples):
    # 拼接所有文本。
    concatenated_examples = {k: list(chain(*examples[k])) for k in examples.keys()}
    total_length = len(concatenated_examples[list(examples.keys())[0]])
    # 我们丢弃了较小的余数部分，如果模型支持填充，我们可以添加填充而不是丢弃，你可以
    # 根据需要自定义这部分。
    if total_length >= max_length:
        total_length = (total_length // max_length) * max_length
    # 按max_len的长度分割。
    result = {
        k: [t[i : i + max_length] for i in range(0, total_length, max_length)]
        for k, t in concatenated_examples.items()
    }
    return result
```

```python
# 注意，当`batched=True`时，这个map操作会一次处理1000个文本，因此group_texts会为每组1000个文本
# 丢弃一个余数部分。你可以在这里调整batch_size，但更高的值可能会使预处理变慢。
#
# 为了加速这部分，我们使用了多进程。更多信息请参阅map方法的文档：
#
# https://huggingface.co/docs/datasets/package_reference/main_classes.html#datasets.Dataset.map
```

```python
if not truncate_longer_samples:
    train_dataset = train_dataset.map(group_texts, batched=True,
                                      desc=f"将文本分组成长度为{max_length}的块")
    test_dataset = test_dataset.map(group_texts, batched=True,
                                    desc=f"将文本分组成长度为{max_length}的块")

    # 将它们从列表转换为torch张量
    train_dataset.set_format("torch")
    test_dataset.set_format("torch")
```

上述大部分代码来自[huggingface transformers示例](https://huggingface.co/transformers/examples.html)中的`run_mlm.py`脚本，因此这实际上是库本身使用的代码。

如果你不想将所有文本拼接然后分割成512个token的块，那么请确保将`truncate_longer_samples`设置为`True`，这样它会将每一行视为一个独立的样本，无论其长度如何。如果你将`truncate_longer_samples`设置为`True`，上述代码单元格将根本不会执行。

```python
len(train_dataset), len(test_dataset)
```

输出：

```
(643843, 71357)
```

### 加载模型

在本教程中，我们选择BERT，但你可以自由选择huggingface transformers库支持的任何transformer模型，例如[RobertaForMaskedLM](https://huggingface.co/transformers/model_doc/roberta.html#transformers.RobertaForMaskedLM)或[DistilBertForMaskedLM](https://huggingface.co/transformers/model_doc/distilbert.html#transformers.DistilBertForMaskedLM)：

```python
# 使用配置初始化模型
model_config = BertConfig(vocab_size=vocab_size,
                         max_position_embeddings=max_length)
model = BertForMaskedLM(config=model_config)
```

我们使用`BertConfig`初始化模型配置，并传入词汇表大小以及最大序列长度。然后我们将配置传递给`BertForMaskedLM`以初始化模型本身。

### 训练

在我们开始预训练模型之前，我们需要一种方法来随机遮蔽数据集中的token，以进行**遮蔽语言模型（MLM）**任务。幸运的是，该库通过简单地构建一个[DataCollatorForLanguageModeling](https://huggingface.co/docs/transformers/main_classes/data_collator#transformers.DataCollatorForLanguageModeling)对象使这变得容易：

```python
# 初始化数据整理器，为遮蔽语言建模（MLM）任务随机遮蔽20%（默认是15%）的token
data_collator = DataCollatorForLanguageModeling(
```



# 预训练 BERT 模型

我们传入`tokenizer`并将`mlm`设置为`True`，同时将`mlm_probability`设置为0.2，以20%的概率随机将每个token替换为`[MASK]` token。

接下来，让我们初始化训练参数：

```python
training_args = TrainingArguments(
    output_dir=model_path,           # 保存模型检查点的输出目录
    evaluation_strategy="steps",     # 每`logging_steps`步评估一次
    overwrite_output_dir=True,
    num_train_epochs=10,             # 训练轮数，可随意调整
    per_device_train_batch_size=10,  # 训练批大小，根据你的GPU内存尽可能设高
    gradient_accumulation_steps=8,   # 在更新权重前累积梯度
    per_device_eval_batch_size=64,   # 评估批大小
    logging_steps=1000,              # 每1000步评估、记录日志并保存模型检查点
    save_steps=1000,
    # load_best_model_at_end=True,    # 是否在训练结束时加载最佳模型（根据损失）
    # save_total_limit=3, # 如果你没有太多空间，可以只保存3个模型权重到磁盘
)
```

每个参数在注释中都有解释，更多细节请参阅[TrainingArguments文档](https://huggingface.co/docs/transformers/main_classes/trainer#transformers.TrainingArguments)。现在让我们创建我们的训练器：

```python
# 初始化训练器并将所有内容传递给它
trainer = Trainer(
    model=model,
    args=training_args,
    data_collator=data_collator,
    train_dataset=train_dataset,
    eval_dataset=test_dataset,
)
```

我们将训练参数、模型、数据整理器和训练集传递给`Trainer`。现在我们只需调用`train()`即可开始训练：

```python
# 训练模型
trainer.train()
```

| 步骤 | 训练损失 | 验证损失 |
| :--- | :--- | :--- |
| 1000 | 6.904000 | 6.558231 |
| 2000 | 6.498800 | 6.401168 |
| 3000 | 6.362600 | 6.277831 |
| 4000 | 6.251000 | 6.172856 |
| 5000 | 6.155800 | 6.071129 |
| 6000 | 6.052800 | 5.942584 |
| 7000 | 5.834900 | 5.546123 |
| 8000 | 5.537200 | 5.248503 |
| 9000 | 5.272700 | 4.934949 |
| 10000 | 4.915900 | 4.549236 |

训练将花费数小时到数天，具体取决于数据集大小、训练批大小（即根据你的GPU内存尽可能增大）以及GPU速度。

正如你在输出中看到的，模型仍在改进，验证损失仍在下降。通常，一旦验证损失停止下降或下降非常缓慢，你就需要取消训练。

由于我们已将`logging_steps`和`save_steps`设置为1000，那么训练器将在每1000步后评估并保存模型（即训练了步骤 x `gradient_accumulation_step` x `per_device_train_size` = 1000x8x10 = 80,000个样本）。因此，我在训练了大约19小时或10000步（大约1.27个epoch，或训练了800,000个样本）后取消了训练，并开始使用该模型。在下一节中，我们将看到如何使用该模型进行推理。

## 使用模型

在我们使用模型之前，让我们假设当前运行环境中没有`model`和`tokenizer`变量。因此，我们需要再次加载它们：

```python
# 加载模型检查点
model = BertForMaskedLM.from_pretrained(os.path.join(model_path, "checkpoint-10000"))

# 加载分词器
tokenizer = BertTokenizerFast.from_pretrained(model_path)
```

如果你在使用 Google Colab，那么你需要将检查点保存到 Google Drive 以供后续使用。你可以通过将 `model_path` 设置为驱动器路径（而不是像我们这里使用的本地路径）来实现这一点，只需确保那里有足够的空间即可。

或者，你也可以将你的模型和分词器推送到 Huggingface Hub，可以参考这个[实用指南](https://huggingface.co/docs/transformers/main/en/main_classes/model#transformers.PreTrainedModel.push_to_hub)来操作。

现在让我们使用我们的模型：

```python
fill_mask = pipeline("fill-mask", model=model, tokenizer=tokenizer)
```

我们使用简单的 [pipeline API](https://huggingface.co/docs/transformers/main/en/main_classes/pipelines)，并同时传入 `model` 和 `tokenizer`。让我们预测一些示例：

```python
# perform predictions
examples = [
    "Today's most trending hashtags on [MASK] is Donald Trump",
    "The [MASK] was cloudy yesterday, but today it's rainy.",
]

for example in examples:
    for prediction in fill_mask(example):
        print(f"{prediction['sequence']}, confidence: {prediction['score']}")
    print("="*50)
```

输出：

```
today's most trending hashtags on twitter is donald trump, confidence: 0.1027069091796875
today's most trending hashtags on monday is donald trump, confidence: 0.09271949529647827
today's most trending hashtags on tuesday is donald trump, confidence: 0.08099588006734848
today's most trending hashtags on facebook is donald trump, confidence: 0.04266013577580452
today's most trending hashtags on wednesday is donald trump, confidence: 0.04120611026883125
========================================================================
the weather was cloudy yesterday, but today it's rainy., confidence: 0.04445931687951088
the day was cloudy yesterday, but today it's rainy., confidence: 0.037249673157930374
the morning was cloudy yesterday, but today it's rainy., confidence: 0.023775646463036537
the weekend was cloudy yesterday, but today it's rainy., confidence: 0.022554103285074234
the storm was cloudy yesterday, but today it's rainy., confidence: 0.019406016916036606
========================================================================
```

这令人印象深刻，我已经取消了训练，但模型仍然在产生有趣的结果！如果你的模型预测效果不佳，那是一个很好的指标，表明它训练得不够充分。

## 结论

以上就是使用 Huggingface 库预训练 BERT 或其他 Transformer 模型的完整代码，以下是一些提示：

- 如上所述，训练速度将取决于 GPU 速度、数据集中的样本数量和批处理大小。我已将训练批处理大小设置为 10，因为这是 Colab 上我的 GPU 内存所能容纳的最大值。如果你有更多内存，请务必增加它，这样可以显著提高训练速度。
- 在训练过程中，如果你看到验证损失开始增加，请务必记住验证损失最低的检查点，以便稍后加载该检查点使用。如果你不想跟踪损失，也可以将 `load_best_model_at_end` 设置为 `True`，因为它会在训练结束时加载损失最小的最佳权重。
- 词汇表大小是根据原始 BERT 配置选择的，其大小为 30,522。如果你觉得数据集的语言词汇量很大，可以随意增加它，或者你可以对此进行实验。
- 如果你将 `truncate_longer_samples` 设置为 `False`，那么代码会假设你有更长的文本（即一行），你会注意到处理时间要长得多，特别是如果你在 `map()` 方法中设置了较大的 `batch_size`。如果处理需要很多小时，那么你可以将 `truncate_longer_samples` 设置为 `True`，这样就会截断超过 `max_length` 个标记的句子，或者你可以在处理后使用 `save_to_disk()` 方法保存数据集，这样你只需处理一次，就可以多次加载。
- 在较新版本的 transformers 库中，`TrainingArguments()` 类中有一个名为 `auto_find_batch_size` 的新参数，你可以将其设置为 `True`，这样它就会为你的 GPU 找到最佳的批处理大小，从而避免内存不足错误。请确保你已安装 `accelerate` 库：`pip install accelerate`。

如果你有兴趣为文本分类等下游任务微调 BERT，那么[这个教程](https://huggingface.co/docs/transformers/tasks/sequence_classification)将指导你完成。

## 源代码：`pretraining_bert.py`

```python
# -*- coding: utf-8 -*-
"""PretrainingBERT_PythonCodeTutorial.ipynb

Automatically generated by Colaboratory.

Original file is located at
    https://colab.research.google.com/drive/1An1VNpKKMRVrwcdQQNSe7Omh_fl2Gj-2
"""

!pip install datasets transformers==4.18.0 sentencepiece

from datasets import *
from transformers import *
from tokenizers import *
import os
import json

# download and prepare cc_news dataset
dataset = load_dataset("cc_news", split="train")

# split the dataset into training (90%) and testing (10%)
d = dataset.train_test_split(test_size=0.1)
d["train"], d["test"]

for t in d["train"]["text"][:3]:
    print(t)
    print("="*50)

# if you have your custom dataset
# dataset = LineByLineTextDataset(
#     tokenizer=tokenizer,
#     file_path="path/to/data.txt",
#     block_size=64,
# )

# or if you have huge custom dataset separated into files
# load the splitted files
# files = ["train1.txt", "train2.txt"] # train3.txt, etc.
# dataset = load_dataset("text", data_files=files, split="train")

# if you want to train the tokenizer from scratch (especially if you have custom
# dataset loaded as datasets object), then run this cell to save it as files
# but if you already have your custom data as text files, there is no point using this

def dataset_to_text(dataset, output_filename="data.txt"):
    """Utility function to save dataset text to disk,
    useful for using the texts to train the tokenizer
    (as the tokenizer accepts files)"""
    with open(output_filename, "w") as f:
        for t in dataset["text"]:
            print(t, file=f)

# save the training set to train.txt
dataset_to_text(d["train"], "train.txt")

# save the testing set to test.txt
dataset_to_text(d["test"], "test.txt")

special_tokens = [
    "[PAD]", "[UNK]", "[CLS]", "[SEP]", "[MASK]", "<S>", "<T>"
]

# if you want to train the tokenizer on both sets
# files = ["train.txt", "test.txt"]

# training the tokenizer on the training set
files = ["train.txt"]

# 30,522 vocab is BERT's default vocab size, feel free to tweak
vocab_size = 30_522

# maximum sequence length, lowering will result to faster training (when increasing batch size)
max_length = 512

# whether to truncate
truncate_longer_samples = False

# initialize the WordPiece tokenizer
tokenizer = BertWordPieceTokenizer()

# train the tokenizer
tokenizer.train(files=files, vocab_size=vocab_size, special_tokens=special_tokens)

# enable truncation up to the maximum 512 tokens
tokenizer.enable_truncation(max_length=max_length)

model_path = "pretrained-bert"

# make the directory if not already there
if not os.path.isdir(model_path):
    os.mkdir(model_path)

# save the tokenizer
tokenizer.save_model(model_path)

# dumping some of the tokenizer config to config file,
```



# 包括特殊令牌、是否小写化以及最大序列长度

```python
with open(os.path.join(model_path, "config.json"), "w") as f:

    tokenizer_cfg = {

        "do_lower_case": True,

        "unk_token": "[UNK]",

        "sep_token": "[SEP]",

        "pad_token": "[PAD]",

        "cls_token": "[CLS]",

        "mask_token": "[MASK]",

        "model_max_length": max_length,

        "max_len": max_length,

    }

    json.dump(tokenizer_cfg, f)
```

# 当分词器训练并配置完成后，将其加载为 `BertTokenizerFast`

```python
tokenizer = BertTokenizerFast.from_pretrained(model_path)

def encode_with_truncation(examples):
    """Mapping function to tokenize the sentences passed with truncation"""
    return tokenizer(examples["text"], truncation=True, padding="max_length",
                     max_length=max_length, return_special_tokens_mask=True)

def encode_without_truncation(examples):
    """Mapping function to tokenize the sentences passed without truncation"""
    return tokenizer(examples["text"], return_special_tokens_mask=True)

# the encode function will depend on the truncate_longer_samples variable
encode = encode_with_truncation if truncate_longer_samples else encode_without_truncation
```

# 对训练数据集进行分词

```python
train_dataset = d["train"].map(encode, batched=True)
```

# 对测试数据集进行分词

```python
test_dataset = d["test"].map(encode, batched=True)

if truncate_longer_samples:
    # 移除其他列，并将 input_ids 和 attention_mask 设置为 PyTorch 张量
    train_dataset.set_format(type="torch", columns=["input_ids", "attention_mask"])
    test_dataset.set_format(type="torch", columns=["input_ids", "attention_mask"])
else:
    # 移除其他列，但保留为 Python 列表
    test_dataset.set_format(columns=["input_ids", "attention_mask", "special_tokens_mask"])
    train_dataset.set_format(columns=["input_ids", "attention_mask", "special_tokens_mask"])

from itertools import chain
# 主要的数据处理函数，它将连接数据集中的所有文本并生成最大序列长度的块。
# 参考自：https://github.com/huggingface/transformers/blob/main/examples/pytorch/language-modeling/run_mlm.py
def group_texts(examples):
    # 连接所有文本。
    concatenated_examples = {k: list(chain(*examples[k])) for k in examples.keys()}
    total_length = len(concatenated_examples[list(examples.keys())[0]])
    # 我们丢弃较小的余数，如果模型支持，我们可以添加填充而不是丢弃，你可以根据需要自定义这部分。
    if total_length >= max_length:
        total_length = (total_length // max_length) * max_length
    # 按 max_len 的块进行分割。
    result = {
        k: [t[i : i + max_length] for i in range(0, total_length, max_length)]
        for k, t in concatenated_examples.items()
    }
    return result

# 注意，使用 `batched=True` 时，此映射一次处理 1,000 个文本，因此 group_texts 会为每组 1,000 个文本丢弃一个余数。你可以在这里调整 batch_size，但更高的值可能会使预处理变慢。
#
# 为了加速这部分，我们使用多进程。有关更多信息，请参阅 map 方法的文档：
# https://huggingface.co/docs/datasets/package_reference/main_classes.html#datasets.Dataset.map
if not truncate_longer_samples:
    train_dataset = train_dataset.map(group_texts, batched=True,
                                     desc=f"将文本分组成 {max_length} 的块")
    test_dataset = test_dataset.map(group_texts, batched=True,
                                    desc=f"将文本分组成 {max_length} 的块")
# 将它们从列表转换为 torch 张量
train_dataset.set_format("torch")
test_dataset.set_format("torch")

len(train_dataset), len(test_dataset)
```

# 使用配置初始化模型

```python
model_config = BertConfig(vocab_size=vocab_size, max_position_embeddings=max_length)
model = BertForMaskedLM(config=model_config)
```

# 初始化数据整理器，为掩码语言建模（MLM）任务随机掩码 20%（默认为 15%）的令牌

```python
data_collator = DataCollatorForLanguageModeling(
    tokenizer=tokenizer, mlm=True, mlm_probability=0.2
)

training_args = TrainingArguments(
    output_dir=model_path,          # 保存模型检查点的输出目录
    evaluation_strategy="steps",    # 每 `logging_steps` 步评估一次
    overwrite_output_dir=True,
    num_train_epochs=10,            # 训练轮数，可随意调整
    per_device_train_batch_size=10, # 训练批大小，根据你的 GPU 内存尽可能设高
    gradient_accumulation_steps=8,  # 在更新权重之前累积梯度
    per_device_eval_batch_size=64,  # 评估批大小
    logging_steps=1000,             # 每 1000 步评估、记录日志并保存模型检查点
    save_steps=1000,
    # load_best_model_at_end=True, # 是否在训练结束时加载最佳模型（基于损失）
    # save_total_limit=3, # 如果你空间不多，是否只保留 3 个模型权重在磁盘上
)
```

# 初始化训练器并将所有内容传递给它

```python
trainer = Trainer(
    model=model,
    args=training_args,
    data_collator=data_collator,
    train_dataset=train_dataset,
    eval_dataset=test_dataset,
)
```

# 训练模型

```python
trainer.train()
```

# 当你从预训练模型加载时

```python
model = BertForMaskedLM.from_pretrained(os.path.join(model_path, "checkpoint-6000"))
tokenizer = BertTokenizerFast.from_pretrained(model_path)
```

# 或者简单地使用 pipeline

```python
fill_mask = pipeline("fill-mask", model=model, tokenizer=tokenizer)
```

# 执行预测

```python
example = "It is known that [MASK] is the capital of Germany"
for prediction in fill_mask(example):
    print(prediction)
```

# 执行预测

```python
examples = [
    "Today's most trending hashtags on [MASK] is Donald Trump",
    "The [MASK] was cloudy yesterday, but today it's rainy.",
]
for example in examples:
    for prediction in fill_mask(example):
        print(f"{prediction['sequence']}, confidence: {prediction['score']}")
    print("="*50)

!nvidia-smi
```

## 第 8 章：使用 Python 中的 Transformers 构建对话式 AI 聊天机器人

学习如何使用 Huggingface transformers 库，通过预训练的 DialoGPT 模型在 Python 中生成对话式响应。

[聊天机器人](https://example.com) 近年来非常受欢迎。随着人们对在商业中使用聊天机器人的兴趣增长，研究人员在推进对话式 AI 聊天机器人方面也取得了巨大成就。

在本教程中，我们将使用 [Huggingface transformers 库](https://example.com) 来采用预训练的 [DialoGPT 模型](https://example.com) 进行对话式响应生成。

DialoGPT 是一个大规模可调的神经对话响应生成模型，训练于从 Reddit 提取的 1.47 亿条对话。好处是你可以用你自己的数据集对其进行微调，以获得比从头训练更好的性能。

本教程是关于聊天机器人中的文本生成，而不是常规文本。如果你想进行开放式生成，请参阅 [本教程](https://example.com)，我在其中展示了如何使用 GPT-2 和 GPT-J 模型生成令人印象深刻的文本。

好了，让我们开始吧，首先安装 transformers：

```bash
$ pip3 install transformers
```

打开一个新的 Python 文件或笔记本，并执行以下操作：

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

import torch
```

```python
# model_name = "microsoft/DialoGPT-large"
model_name = "microsoft/DialoGPT-medium"
# model_name = "microsoft/DialoGPT-small"

tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name)
```

DialoGPT 有三个版本：小、中、大。当然，越大越好，但如果你在自己的机器上运行，我认为小或中版本可以毫无问题地适应你的内存。我尝试加载大模型，它大约占用我 5GB 的内存。你也可以使用 Google Colab 来尝试大模型。

### 使用贪心搜索生成响应

在本节中，我们将使用 [贪心搜索算法](https://huggingface.co/blog/greedy-search) 来生成响应。我们在每个时间步选择具有最高选择概率的聊天机器人响应。

让我们编写使用贪心搜索与 AI 聊天的代码：

```python
# 使用贪心搜索聊天 5 次
for step in range(5):

    # 获取用户输入
    text = input(">> You:")

    # 编码输入并添加字符串结束令牌
    input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")

    # 将新的用户输入与聊天历史记录连接起来（如果有的话）
    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids

    # 生成机器人响应
    chat_history_ids = model.generate(
        bot_input_ids,
        max_length=1000,
        pad_token_id=tokenizer.eos_token_id,
    )

    # 打印输出
    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0], skip_special_tokens=True)
    print(f"DialoGPT: {output}")
```

让我们解释这段代码的核心：

- 我们首先获取用户输入进行聊天。
- 我们使用 DialoGPT 分词器将文本编码为 `input_ids`，我们还附加了字符串结束令牌，并将其作为 Pytorch 张量返回。
- 如果这是第一次与机器人聊天，我们直接将 `input_ids` 输入给我们的模型进行生成。否则，我们使用 `torch.cat()` 方法通过连接来附加聊天历史记录。
- 之后，我们使用 `model.generate()` 方法生成聊天机器人响应。
- 最后，由于返回的输出也是一个令牌化的序列，我们使用 `tokenizer.decode()` 解码序列，并将 `skip_special_tokens` 设置为 `True`，以确保我们不会看到任何烦人的特殊令牌，例如 `<|endoftext|>`。此外，由于模型返回整个序列，我们跳过之前的聊天历史记录，只打印新生成的聊天机器人答案。

以下是与机器人讨论的示例：

```
>> You:How can you be rich so quickly?
DialoGPT: I'm not rich, I'm just a rich man.

>> You:Ok, you don't make sense, how old are you ?
DialoGPT: I'm not a rich man, I'm just a rich man.
```

你会看到模型重复了很多回复，因为这些是概率最高的选项，它每次都选择了这些。

默认情况下，当未设置其他参数时，`model.generate()` 使用贪心搜索算法。在接下来的章节中，我们将为这个方法添加一些参数，看看是否能改进生成效果。

**另请参阅：** [如何使用Python中的Transformers从头训练BERT](https://www.google.com)。

### 使用束搜索生成回复

[束搜索](https://www.google.com)允许我们在每个时间步保留最可能的`num_beams`个假设，从而降低遗漏高概率序列的风险，然后选择整体概率最高的序列。下面的代码将使用束搜索生成聊天机器人回复：

```python
# 使用束搜索进行5次对话
for step in range(5):

    # 获取用户输入
    text = input(">> You:")

    # 编码输入并添加结束符
```



`input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")`

将新的用户输入与聊天历史（如果有）拼接：

```
bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids
```

生成机器人回复：

```
chat_history_ids = model.generate(
    bot_input_ids,
    max_length=1000,
    num_beams=3,
    early_stopping=True,
    pad_token_id=tokenizer.eos_token_id
)
```

打印输出：

```
output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0],
skip_special_tokens=True)
print(f"DialoGPT: {output}")
```

在`model.generate()`方法中将`num_beams`设置为`3`，意味着我们将在每个时间步选择三个词，并扩展它们以找到整体概率最高的序列。将`num_beams`设置为`1`则等同于贪心搜索。

以下是使用束搜索与聊天机器人对话的示例：

```
>> You:How can I be rich?
DialoGPT: You can't.

>> You:Why not?
DialoGPT: Because you can't.

>> You:Then how am I supposed to live well?
DialoGPT: You can't.

>> You:So basically, you want me to be a poor guy?
DialoGPT: No, I want you to be a rich guy.

>> You:Ok how to be rich, then?
DialoGPT: I don't know.
```

### 使用采样生成回复

在前面的章节中，我们使用了束搜索和贪心搜索来生成最高概率的序列。这对于[机器翻译](https://example.com)或[文本摘要](https://example.com)等输出可预测的任务来说很棒。然而，对于像聊天机器人这样的开放式生成任务，这并不是最佳选择。

为了获得更好的生成效果，我们需要引入一些随机性，即基于概率从广泛的候选序列中进行采样：

```python
# 使用采样进行5次对话
for step in range(5):
    # 获取用户输入
    text = input(">> You:")
    # 编码输入并添加结束符
    input_ids = tokenizer.encode(text + tokenizer.eos_token,
                                 return_tensors="pt")
    # 将新的用户输入与聊天历史（如果有）拼接
    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids
    # 生成机器人回复
    chat_history_ids = model.generate(
        bot_input_ids,
        max_length=1000,
        do_sample=True,
        top_k=0,
        pad_token_id=tokenizer.eos_token_id
    )
    # 打印输出
    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0],
                              skip_special_tokens=True)
    print(f"DialoGPT: {output}")
```

这次，我们将`do_sample`设置为`True`以启用采样，并将`top_k`设置为`0`，表示我们选择所有可能的概率。我们稍后会讨论`top_k`参数。

以下是使用这些参数的对话：

```
>> You:Hello, how can I be rich?
DialoGPT: You can't

>> You:Really? then how others get rich?
DialoGPT: They work as money artists

>> You:How to be a money artist?
DialoGPT: I don't know, I don't have enough knowledge on artists

>> You:Alright, thank you!
DialoGPT: No problem, if you need tips pm me.

>> You:Great, you're my savior!
DialoGPT: Thank you for helping a stranger out like me!
```

效果有所改善。然而，在概率较低的完整序列列表上进行采样可能导致随机生成（如你在最后一句看到的那样）。

为了进一步改进，我们可以：

- 降低采样`temperature`，这有助于我们降低选择低概率词的可能性，并增加选择高概率词的可能性。
- 使用Top-k采样，而不是选择所有可能的出现。这将帮助我们从被选中的词中剔除低概率词。

```python
# 使用Top K采样并调整温度进行5次对话
for step in range(5):
    # 获取用户输入
    text = input(">> You:")
    # 编码输入并添加结束符
    input_ids = tokenizer.encode(text + tokenizer.eos_token,
                                 return_tensors="pt")
    # 将新的用户输入与聊天历史（如果有）拼接
    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids
    # 生成机器人回复
    chat_history_ids = model.generate(
        bot_input_ids,
        max_length=1000,
        do_sample=True,
        top_k=100,
        temperature=0.75,
        pad_token_id=tokenizer.eos_token_id
    )
    # 打印输出
    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0],
                              skip_special_tokens=True)
    print(f"DialoGPT: {output}")
```

现在，我们将`top_k`设置为`100`，从按概率降序排列的前`100`个词中进行采样。我们还将`temperature`设置为`0.75`（默认值为`1.0`），以增加选择高概率词的机会。将温度设置为`0.0`等同于贪心搜索；将其设置为无穷大则等同于完全随机。

以下是使用这些参数的对话：

```
>> You:How can I get rich?
DialoGPT: I'd also like to know this.

>> You:So you don't know it?
DialoGPT: I know it, but it doesn't matter.

>> You:Really? money matters, man!
DialoGPT: Well, money is money and I gotta get my money.

>> You:Yeah how to get them?
DialoGPT: Well, that's a question. I'd like to know more, just for curiosity's sake, to know what other people have said about how I should get rich.

>> You:Some robots like you told me you have to buy gold, silver or stocks.
DialoGPT: I think my wallet is empty.
```

如你所见，现在效果好多了；请随意调整`temperature`和`top_k`参数，看看是否能进一步改进。

**相关：** [如何使用Python中的Transformers改写文本](https://www.google.com/search?q=How+to+Paraphrase+Text+using+Transformers+in+Python)。

### 核采样

[核采样](https://www.google.com/search?q=Nucleus+sampling)或Top-p采样从累积概率超过我们设定的参数`p`的最小可能词集合中进行选择。

以下是使用Top-p采样的示例：

```python
# 使用核采样并调整温度进行5次对话
for step in range(5):
    # 获取用户输入
    text = input(">> You:")
    # 编码输入并添加结束符
    input_ids = tokenizer.encode(text + tokenizer.eos_token,
    return_tensors="pt")
    # 将新的用户输入与聊天历史（如果有）拼接
    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids
    # 生成机器人回复
    chat_history_ids = model.generate(
        bot_input_ids,
        max_length=1000,
        do_sample=True,
        top_p=0.95,
        top_k=0,
        temperature=0.75,
        pad_token_id=tokenizer.eos_token_id
    )
    # 打印输出
    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0], skip_special_tokens=True)
    print(f"DialoGPT: {output}")
```

我们将`top_k`设置为`0`以禁用Top-k采样，但你可以同时使用这两种方法，效果可能更好。以下是对话示例：

```
>> You:How can I be rich fast?
DialoGPT: Inflation and free money

>> You:lol, but that takes time, I need fast money.
DialoGPT: Your post makes no sense. You just need a lot of money to be rich fast

>> You:Ok how to get a lot of money?
DialoGPT: Buy gold and then trade it for money.

>> You:Hmm, I got your point, thanks.
DialoGPT: No problem. You have to have money to buy gold, but its only good for trading it.
```

你：是的，我明白了，非常感谢。
DialoGPT：好的，如果需要帮助请告诉我。

现在，这个聊天机器人在很多情况下都能给出合理的回答了。

现在，让我们添加一些代码来生成多个聊天机器人回复，然后我们选择其中一个回复作为下一轮对话的输入：

```python
# chatting 5 times with nucleus & top-k sampling & tweaking temperature & multiple
# sentences
for step in range(5):
    # take user input
    text = input(">> You:")
    # encode the input and add end of string token
    input_ids = tokenizer.encode(text + tokenizer.eos_token,
    return_tensors="pt")
    # concatenate new user input with chat history (if there is)
    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids
    # generate a bot response
    chat_history_ids_list = model.generate(
        bot_input_ids,
        max_length=1000,
        do_sample=True,
        top_p=0.95,
        top_k=50,
        temperature=0.75,
        num_return_sequences=5,
        pad_token_id=tokenizer.eos_token_id
    )
```

```python
#print the outputs
for i in range(len(chat_history_ids_list)):
    output = tokenizer.decode(chat_history_ids_list[i][bot_input_ids.shape[-1]:], skip_special_tokens=True)
    print(f"DialoGPT {i}: {output}")

choice_index = int(input("Choose the response you want for the next input: "))
chat_history_ids = torch.unsqueeze(chat_history_ids_list[choice_index], dim=0)
```

我将`num_return_sequences`设置为`5`，以便一次返回五个句子，我们需要选择其中一个用于后续对话。以下是运行过程：

```
>> You: Hello, friend.
DialoGPT 0: Hey there!
DialoGPT 1: I am your friend, and I am also your friend.
DialoGPT 2: Hello. :
DialoGPT 3: Hiya! How are you?
DialoGPT 4: Hello. I like your username.
Choose the response you want for the next input: 3

>> You: Fine, thanks, what about you?
DialoGPT 0: Good. Not much to do.
DialoGPT 1: Not much, you?
DialoGPT 2: Fine, thanks.
DialoGPT 3: I'm okay, thank you for asking.
DialoGPT 4: I'm fine too.
Choose the response you want for the next input: 2

>> You: Can you tell me how can I get rich quickly?
DialoGPT 0: Yes, I can!
DialoGPT 1: Yes, just look up how to get rich on Google.
DialoGPT 2: Just keep doing your thing. You'll get rich.
DialoGPT 3: No, I can't.
DialoGPT 4: no, i have no money
Choose the response you want for the next input: 1

>> You: Yeah, but I thought you have an answer...
DialoGPT 0: I'm getting married in the morning.
DialoGPT 1: How do you get rich?
```



# DialoGPT 文本生成教程

## 对话示例

```
DialoGPT 2: I think there are many good answers, but I could send you one, if you want.

DialoGPT 3: I will, thanks!

DialoGPT 4: I thought you have an answer.

Choose the response you want for the next input: 2

>> You: Yes, please send me.

DialoGPT 0: You can send me link.

DialoGPT 1: I am very interested

DialoGPT 2: I sent you a PM

DialoGPT 3: I'll send you a PM

DialoGPT 4: I am always interested in new ideas.

Choose the response you want for the next input: 2
```

## 结论

就是这样。希望本教程能帮助你了解如何在 `DialoGPT` 及类似模型上生成文本。关于生成文本的更多信息，我强烈建议你阅读 [如何使用 Transformers 生成文本](https://huggingface.co/docs/transformers/main/en/tasks/sequence_generation) 指南。

我将参数调整的任务留给你，看看你是否能让机器人表现得更好。

此外，一个很棒且令人兴奋的挑战是将此与[文本转语音](https://huggingface.co/docs/transformers/tasks/text-to-speech)和[语音转文本](https://huggingface.co/docs/transformers/tasks/speech_to_text)教程结合起来，[构建一个虚拟助手](https://huggingface.co/docs/transformers/tasks/sequence_to_sequence)，类似于 [Alexa](https://developer.amazon.com/en-US/alexa)、[Siri](https://developer.apple.com/siri/) 等，以及 [Cortana](https://www.google.com/search?q=Cortana)！

## 源代码

### `dialogpt.py`

```python
# -*- coding: utf-8 -*-

"""DialoGPT.ipynb

Automatically generated by Colaboratory.

Original file is located at

    https://colab.research.google.com/drive/1KAg6X8RFHE0KSvFSZ__w7KGZrSqT4cZ3

"""

# !pip install transformers

from transformers import AutoModelForCausalLM, AutoTokenizer

import torch

# model_name = "microsoft/DialoGPT-large"

model_name = "microsoft/DialoGPT-medium"

# model_name = "microsoft/DialoGPT-small"

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModelForCausalLM.from_pretrained(model_name)

print("====Greedy search chat====")

# chatting 5 times with greedy search

for step in range(5):

    # take user input

    text = input(">> You:")

    # encode the input and add end of string token

    input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")

    # concatenate new user input with chat history (if there is)

    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids

    # generate a bot response

    chat_history_ids = model.generate(

        bot_input_ids,

        max_length=1000,

        pad_token_id=tokenizer.eos_token_id,

    )

    #print the output

    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0], skip_special_tokens=True)

    print(f"DialoGPT: {output}")

print("====Beam search chat====")

# chatting 5 times with beam search

for step in range(5):

    # take user input

    text = input(">> You:")

    # encode the input and add end of string token

    input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")

    # concatenate new user input with chat history (if there is)

    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids

    # generate a bot response

    chat_history_ids = model.generate(

        bot_input_ids,

        max_length=1000,

        num_beams=3,

        early_stopping=True,

        pad_token_id=tokenizer.eos_token_id

    )

    #print the output

    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0], skip_special_tokens=True)

    print(f"DialoGPT: {output}")

print("====Sampling chat====")

# chatting 5 times with sampling

for step in range(5):

    # take user input

    text = input(">> You:")

    # encode the input and add end of string token

    input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")

    # concatenate new user input with chat history (if there is)

    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids

    # generate a bot response

    chat_history_ids = model.generate(

        bot_input_ids,

        max_length=1000,

        do_sample=True,

        top_k=0,

        pad_token_id=tokenizer.eos_token_id

    )

    #print the output

    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0],

    skip_special_tokens=True)

    print(f"DialoGPT: {output}")

print("====Sampling chat with tweaking temperature====")

# chatting 5 times with sampling & tweaking temperature

for step in range(5):

    # take user input

    text = input(">> You:")

    # encode the input and add end of string token

    input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")

    # concatenate new user input with chat history (if there is)

    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids

    # generate a bot response

    chat_history_ids = model.generate(

        bot_input_ids,

        max_length=1000,

        do_sample=True,

        top_k=0,

        temperature=0.75,

        pad_token_id=tokenizer.eos_token_id

    )

    #print the output

    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0],

    skip_special_tokens=True)

    print(f"DialoGPT: {output}")

print("====Top-K sampling chat with tweaking temperature====")

# chatting 5 times with Top K sampling & tweaking temperature

for step in range(5):

    # take user input

    text = input(">> You:")

    # encode the input and add end of string token

    input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")

    # concatenate new user input with chat history (if there is)

    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids

    # generate a bot response

    chat_history_ids = model.generate(

        bot_input_ids,

        max_length=1000,

        do_sample=True,

        top_k=100,

        temperature=0.75,

        pad_token_id=tokenizer.eos_token_id

    )

    #print the output

    output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0],

    skip_special_tokens=True)

    print(f"DialoGPT: {output}")

print("====Nucleus sampling (top-p) chat with tweaking temperature====")

# chatting 5 times with nucleus sampling & tweaking temperature

for step in range(5):

    # take user input

    text = input(">> You:")

    # encode the input and add end of string token

    input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")

    # concatenate new user input with chat history (if there is)

    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids

    # generate a bot response

    chat_history_ids = model.generate(

        bot_input_ids,

        max_length=1000,

        do_sample=True,

        top_p=0.95,

        top_k=0,

        temperature=0.75,

        pad_token_id=tokenizer.eos_token_id

    )

```

```python
#print the output

output = tokenizer.decode(chat_history_ids[:, bot_input_ids.shape[-1]:][0],

skip_special_tokens=True)

print(f"DialoGPT: {output}")

print("====使用核采样、top-k采样、调整温度参数和多句生成进行5次对话====")

# 使用核采样、top-k采样、调整温度参数和多句生成进行5次对话

for step in range(5):

    # 获取用户输入

    text = input(">> You:")

    # 对输入进行编码并添加结束符

    input_ids = tokenizer.encode(text + tokenizer.eos_token, return_tensors="pt")

    # 将新的用户输入与聊天历史（如果存在）拼接

    bot_input_ids = torch.cat([chat_history_ids, input_ids], dim=-1) if step > 0 else input_ids

    # 生成机器人回复

    chat_history_ids_list = model.generate(

        bot_input_ids,

        max_length=1000,

        do_sample=True,

        top_p=0.95,

        top_k=50,

        temperature=0.75,

        num_return_sequences=5,

        pad_token_id=tokenizer.eos_token_id

    )

    #打印输出结果

    for i in range(len(chat_history_ids_list)):

        output = tokenizer.decode(chat_history_ids_list[i][bot_input_ids.shape[-1]:],

skip_special_tokens=True)

        print(f"DialoGPT {i}: {output}")

    choice_index = int(input("选择你想要用于下一次输入的回复："))

    chat_history_ids = torch.unsqueeze(chat_history_ids_list[choice_index], dim=0)
```



## 第9章：使用Python中的Transformers微调BERT进行文本分类

学习如何使用`HuggingFace transformers`库在Python中微调`BERT`及其他`Transformer`模型，以完成文本分类任务。

`Transformer`模型在[自然语言处理](https://www.google.com/search?q=natural+language+processing)领域的大多数任务中都展现出了惊人的成果。迁移学习的力量与大规模`Transformer`语言模型的结合，已成为最先进NLP技术的标准。

NLP发展史上最重大的里程碑之一是[谷歌的BERT](https://www.google.com/search?q=Google%27s+BERT)模型在2018年底的发布，这标志着NLP新纪元的开始。

在本教程中，我们将通过一个示例，向你展示如何使用[Huggingface Transformers库](https://www.google.com/search?q=Huggingface+Transformers+library)在你选择的数据集上微调`BERT`（及其他`Transformer`模型）进行文本分类。

请注意，本教程是关于在下游任务（如文本分类）上微调`BERT`模型。如果你想[从头训练BERT](https://www.google.com/search?q=train+BERT+from+scratch)，那被称为预训练；这个[教程](https://www.google.com/search?q=tutorial)肯定会对你有所帮助。

我们将使用[20个新闻组数据集](https://www.google.com/search?q=20+newsgroups+dataset)作为本教程的演示；这是一个包含约18,000篇关于20个不同主题的新闻帖子的数据集。如果你有自定义的分类数据集，你也可以跟着做，因为只需要做很少的改动。例如，我已经在[假新闻检测](https://www.google.com/search?q=fake+news+detection)上实现了这个教程，效果很好。

首先，让我们安装`Huggingface transformers`库以及其他必要的库：

```
pip3 install transformers numpy torch sklearn
```

打开一个新的`notebook`/Python文件，并导入必要的模块：

```
import torch

from transformers.file_utils import is_tf_available, is_torch_available, is_torch_tpu_available

from transformers import BertTokenizerFast, BertForSequenceClassification

from transformers import Trainer, TrainingArguments

import numpy as np

import random

from sklearn.datasets import fetch_20newsgroups

from sklearn.model_selection import train_test_split
```

接下来，让我们创建一个设置随机种子的函数，以便在不同的运行中获得相同的结果：

```
def set_seed(seed: int):
    """
    用于设置``random``、``numpy``、``torch``和/或``tf``（如果已安装）种子的辅助函数，以确保行为可复现。

    Args:
        seed (:obj:`int`): 要设置的种子。
    """
    random.seed(seed)
    np.random.seed(seed)
    if is_torch_available():
        torch.manual_seed(seed)
        torch.cuda.manual_seed_all(seed)
        # ^^ 即使cuda不可用，调用此函数也是安全的
    if is_tf_available():
        import tensorflow as tf
        tf.random.set_seed(seed)

set_seed(1)
```

如前所述，我们将使用`BERT`模型。更具体地说，我们将使用库中的`bert-base-uncased`预训练权重。同样，如果你希望使用你的大型数据集进行预训练，[这个教程](https://huggingface.co/models?filter=text-classification)应该能帮助你完成。

另外，我们将使用`max_length`为512：

```
### 我们要训练的模型，基础版无大小写BERT
# 在此查看文本分类模型：https://huggingface.co/models?filter=text-classification
model_name = "bert-base-uncased"
# 每个文档/句子样本的最大序列长度
max_length = 512
```

`max_length`是我们序列的最大长度。换句话说，我们将只从每个文档或帖子中选取前512个标记，你可以随时将其更改为任何你想要的值。但是，如果你增加它，请确保它在训练期间适合你的内存，即使使用较小的批量大小也是如此。

*另请学习：* [使用Python中的Transformers构建对话式AI聊天机器人](https://www.datacamp.com/tutorial/conversational-ai-chatbot-with-transformers-in-python)。

### 加载数据集

接下来，让我们下载并加载负责将我们的文本转换为标记序列的分词器：

```
# 加载分词器
tokenizer = BertTokenizerFast.from_pretrained(model_name, do_lower_case=True)
```

我们还将`do_lower_case`设置为`True`，以确保我们将所有文本转换为小写（记住，我们使用的是无大小写模型）。

以下代码下载并加载数据集：

```
def read_20newsgroups(test_size=0.2):
    # 从sklearn的仓库下载并加载20newsgroups数据集
    dataset = fetch_20newsgroups(subset="all", shuffle=True, remove=("headers", "footers", "quotes"))
    documents = dataset.data
    labels = dataset.target
    # 划分为训练集和测试集，并返回数据以及标签名称
    return train_test_split(documents, labels, test_size=test_size), dataset.target_names

# 调用函数
(train_texts, valid_texts, train_labels, valid_labels), target_names = read_20newsgroups()
```

`train_texts`和`valid_texts`分别是训练集和验证集的文档列表（字符串列表），`train_labels`和`valid_labels`也是如此，每个都是从0到19的整数或标签列表。`target_names`是我们的20个标签的列表，每个标签都有自己的名称。

现在让我们使用我们的分词器对我们的语料库进行编码：

```
# 对数据集进行分词，当超过`max_length`时截断，
# 当小于`max_length`时用0填充
train_encodings = tokenizer(train_texts, truncation=True, padding=True, max_length=max_length)
valid_encodings = tokenizer(valid_texts, truncation=True, padding=True, max_length=max_length)
```

我们将`truncation`设置为`True`，以便消除超过`max_length`的标记，我们还将`padding`设置为`True`，以便用空标记填充小于`max_length`的文档。

以下代码将我们分词后的文本数据包装成一个`torch Dataset`：

```
class NewsGroupsDataset(torch.utils.data.Dataset):
    def __init__(self, encodings, labels):
        self.encodings = encodings
        self.labels = labels

    def __getitem__(self, idx):
        item = {k: torch.tensor(v[idx]) for k, v in self.encodings.items()}
        item["labels"] = torch.tensor([self.labels[idx]])
        return item

    def __len__(self):
        return len(self.labels)

# 将我们分词后的数据转换为torch Dataset
train_dataset = NewsGroupsDataset(train_encodings, train_labels)
valid_dataset = NewsGroupsDataset(valid_encodings, valid_labels)
```

由于我们将使用`Transformers`库中的`Trainer`，它期望我们的数据集是一个`torch.utils.data.Dataset`，所以我们创建了一个简单的类，实现了返回样本数量的`__len__()`方法，以及返回特定索引处数据样本的`__getitem__()`方法。

## 训练模型

现在我们的数据已经准备好了，让我们下载并加载我们的`BERT`模型及其预训练权重：

```
# 加载模型并传递到CUDA
model = BertForSequenceClassification.from_pretrained(model_name, num_labels=len(target_names)).to("cuda")
```

我们使用`Transformers`库中的`BertForSequenceClassification`类，我们将`num_labels`设置为可用标签的数量，在本例中为20。

我们还将模型转换到我们的CUDA GPU上。如果你使用的是CPU（不建议），那么只需删除`to()`方法。

在我们开始微调模型之前，让我们创建一个简单的函数来计算我们想要的指标。在本例中，是准确率：

```
from sklearn.metrics import accuracy_score

def compute_metrics(pred):
    labels = pred.label_ids
    preds = pred.predictions.argmax(-1)
    # 使用sklearn的函数计算准确率
```

### 执行推理

现在我们已经在数据集上训练好了一个模型，让我们来尝试一些有趣的应用吧！

下面的函数接收一个文本字符串，使用我们的分词器进行分词，通过`softmax`函数计算输出概率，并返回实际的标签：

```python
def get_prediction(text):
    # prepare our text into tokenized sequence
    inputs = tokenizer(text, padding=True, truncation=True, max_length=max_length, return_tensors="pt").to("cuda")
    # perform inference to our model
    outputs = model(**inputs)
    # get output probabilities by doing softmax
    probs = outputs[0].softmax(1)
    # executing argmax function to get the candidate label
    return target_names[probs.argmax()]
```

这是一个示例：

```python
# Example #1
text = """
The first thing is first.
If you purchase a Macbook, you should not encounter performance issues
that will prevent you from learning to code efficiently.
However, in the off chance that you have to deal with a slow computer, you
will need to make some adjustments.
Having too many background apps running in the background is one of the
most common causes.
The same can be said about a lack of drive storage.
For that, it helps if you uninstall xcode and other unnecessary applications, as
well as temporary system junk like caches and old backups.
"""
print(get_prediction(text))
```

输出：

```
comp.sys.mac.hardware
```

正如预期，我们谈论的是`Macbook`。这是第二个示例：

```python
# Example #2
text = """
A black hole is a place in space where gravity pulls so much that even light can not get out.
The gravity is so strong because matter has been squeezed into a tiny space. This can happen when a star is dying.
Because no light can get out, people can't see black holes.
They are invisible. Space telescopes with special tools can help find black holes.
The special tools can see how stars that are are very close to black holes act differently than other stars.
"""
print(get_prediction(text))
```

输出：

```
sci.space
```

正如预期，这是一个科学 -> 太空的标签！

再看一个示例：

```python
# Example #3
text = """
Coronavirus disease (COVID-19) is an infectious disease caused by a newly discovered coronavirus.
Most people infected with the COVID-19 virus will experience mild to moderate respiratory illness and recover without requiring special treatment. Older people, and those with underlying medical problems like cardiovascular disease, diabetes, chronic respiratory disease, and cancer are more likely to develop serious illness.
"""
print(get_prediction(text))
```

输出：

```
sci.med
```



## 结论

在本教程中，你已经学习了如何使用[Huggingface Transformers库](https://huggingface.co/docs/transformers/index)在你自己的数据集上训练BERT模型。

请注意，你也可以使用其他Transformer模型，例如使用`GPT2ForSequenceClassification`的[GPT-2](https://huggingface.co/gpt2)、使用`GPT2ForSequenceClassification`的[RoBERTa](https://huggingface.co/roberta-base)、[DistilBERT](https://huggingface.co/distilbert-base-uncased)等等。请前往[官方文档](https://huggingface.co/docs/transformers/index)查看可用模型列表。

另外，如果你的数据集不是英文的，请确保选择适合你语言的权重，这将在训练过程中大有帮助。查看[此链接](https://huggingface.co/models?filter=text-classification)并使用筛选器来获取你需要的模型权重。

## 源代码

### `train.py`

```python
# !pip install transformers

import torch
from transformers.file_utils import is_tf_available, is_torch_available, is_torch_tpu_available
from transformers import BertTokenizerFast, BertForSequenceClassification
from transformers import Trainer, TrainingArguments
import numpy as np
import random
from sklearn.datasets import fetch_20newsgroups
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

def set_seed(seed: int):
    """
    用于确保可复现性的辅助函数，用于设置 ``random``、``numpy``、``torch`` 和/或
    ``tf``（如果已安装）的种子。

    Args:
        seed (:obj:`int`): 要设置的种子值。
    """
    random.seed(seed)
    np.random.seed(seed)
    if is_torch_available():
        torch.manual_seed(seed)
        torch.cuda.manual_seed_all(seed)
        # 即使 CUDA 不可用，调用此函数也是安全的
    if is_tf_available():
        import tensorflow as tf
        tf.random.set_seed(seed)

set_seed(1)

# 我们将要训练的模型，基础版无大小写 BERT
# 在此查看文本分类模型：https://huggingface.co/models?filter=text-classification
model_name = "bert-base-uncased"
# 每个文档/句子样本的最大序列长度
max_length = 512
# 加载分词器
tokenizer = BertTokenizerFast.from_pretrained(model_name, do_lower_case=True)

def read_20newsgroups(test_size=0.2):
    # 从 sklearn 的仓库下载并加载 20newsgroups 数据集
    dataset = fetch_20newsgroups(subset="all", shuffle=True, remove=("headers", "footers", "quotes"))
    documents = dataset.data
    labels = dataset.target
    # 划分为训练集和测试集，并返回数据以及标签名称
    return train_test_split(documents, labels, test_size=test_size), dataset.target_names

# 调用函数
(train_texts, valid_texts, train_labels, valid_labels), target_names = read_20newsgroups()
# 对数据集进行分词，当超过 `max_length` 时截断，
# 当少于 `max_length` 时用 0 填充
train_encodings = tokenizer(train_texts, truncation=True, padding=True, max_length=max_length)
valid_encodings = tokenizer(valid_texts, truncation=True, padding=True, max_length=max_length)

class NewsGroupsDataset(torch.utils.data.Dataset):
    def __init__(self, encodings, labels):
        self.encodings = encodings
        self.labels = labels

    def __getitem__(self, idx):
        item = {k: torch.tensor(v[idx]) for k, v in self.encodings.items()}
        item["labels"] = torch.tensor([self.labels[idx]])
        return item

    def __len__(self):
        return len(self.labels)

# 将分词后的数据转换为 torch Dataset
train_dataset = NewsGroupsDataset(train_encodings, train_labels)
valid_dataset = NewsGroupsDataset(valid_encodings, valid_labels)
# 加载模型并传递到 CUDA
model = BertForSequenceClassification.from_pretrained(model_name,
    num_labels=len(target_names)).to("cuda")

def compute_metrics(pred):
    labels = pred.label_ids
    preds = pred.predictions.argmax(-1)
    # 使用 sklearn 的函数计算准确率
    acc = accuracy_score(labels, preds)
    return {
        'accuracy': acc,
    }

training_args = TrainingArguments(
    output_dir='./results',           # 输出目录
    num_train_epochs=3,               # 训练总轮数
    per_device_train_batch_size=8,    # 训练时每个设备的批处理大小
    per_device_eval_batch_size=20,    # 评估时的批处理大小
    warmup_steps=500,                 # 学习率调度器的预热步数
    weight_decay=0.01,                # 权重衰减的强度
    logging_dir='./logs',             # 存储日志的目录
    load_best_model_at_end=True,      # 训练结束时加载最佳模型（默认指标是损失）
    # 但你可以指定 `metric_for_best_model` 参数更改为准确率或其他指标
    logging_steps=200,                # 每隔 logging_steps 步记录并保存权重
    save_steps=200,
    evaluation_strategy="steps",       # 每隔 `logging_steps` 步评估一次
)

trainer = Trainer(
    model=model,                     # 要训练的已实例化的 Transformers 模型
    args=training_args,              # 上面定义的训练参数
    train_dataset=train_dataset,     # 训练数据集
    eval_dataset=valid_dataset,      # 评估数据集
    compute_metrics=compute_metrics, # 计算感兴趣指标的回调函数
)

# 训练模型
trainer.train()
# 训练后评估当前模型
trainer.evaluate()
# 保存微调后的模型和分词器
model_path = "20newsgroups-bert-base-uncased"
model.save_pretrained(model_path)
tokenizer.save_pretrained(model_path)
```

### `inference.py`

```python
from transformers import BertForSequenceClassification, BertTokenizerFast
from sklearn.model_selection import train_test_split
from sklearn.datasets import fetch_20newsgroups

model_path = "20newsgroups-bert-base-uncased"
max_length = 512

def read_20newsgroups(test_size=0.2):
    dataset = fetch_20newsgroups(subset="all", shuffle=True, remove=("headers", "footers", "quotes"))
    documents = dataset.data
    labels = dataset.target
    return train_test_split(documents, labels, test_size=test_size), dataset.target_names

(train_texts, valid_texts, train_labels, valid_labels), target_names = read_20newsgroups()

model = BertForSequenceClassification.from_pretrained(model_path, num_labels=len(target_names)).to("cuda")
tokenizer = BertTokenizerFast.from_pretrained(model_path)

def get_prediction(text):
    # 将我们的文本准备成已分词的序列
    inputs = tokenizer(text, padding=True, truncation=True, max_length=max_length, return_tensors="pt").to("cuda")
    # 对我们的模型执行推理
    outputs = model(**inputs)
    # 通过执行 softmax 获取输出概率
    probs = outputs[0].softmax(1)
    # 执行 argmax 函数以获取候选标签
    return target_names[probs.argmax()]

# 示例 #1
text = """随着智能手机演进的步伐如此之快，总有新事物在酝酿之中。

你刚发现最新的手机，就又开始期待下一个大事件。

这里我们来看看那些尚未发布的手机，即 2021 年即将推出的手机。

我们将定期更新此列表，加入我们认为可靠且令人兴奋的设备传闻。"""

print(get_prediction(text))

# 示例 #2
text = """
黑洞是太空中一个引力如此之强，以至于连光都无法逃脱的地方。

引力如此之强是因为物质被挤压到了一个微小的空间里。这可能发生在恒星垂死之时。

因为没有光能逃出来，人们无法看到黑洞。

它们是不可见的。配备特殊工具的太空望远镜可以帮助寻找黑洞。

这些特殊工具可以看到非常靠近黑洞的恒星与其他恒星的行为有何不同。
"""

print(get_prediction(text))
```

## 第 10 章：在 Python 中使用 Transformers 执行文本摘要

学习如何使用 Huggingface transformers 和 PyTorch 库，通过 pipeline API 和 T5 transformer 模型在 Python 中对长文本进行摘要。

[文本摘要](https://example.com) 是将长篇文本缩短为简洁摘要的任务，该摘要保留了关键信息内容和整体意义。

有两种广泛用于文本摘要的不同方法：

- **抽取式摘要**：模型从原始文本中识别出有意义的句子和短语，并仅输出这些内容。
- **生成式摘要**：模型生成一段与原始文本不同但更短的文本。它以新的形式生成新的句子，就像人类所做的那样。在本教程中，我们将使用 transformers 来实现这种方法。

本教程将使用 Python 中的 [HuggingFace 的 transformers](https://example.com) 库，对我们想要的任何文本执行生成式文本摘要。

我们选择 HuggingFace 的 Transformers，因为它不仅为文本摘要提供了数千个预训练模型，还为各种 [NLP](https://example.com) 任务提供了模型，例如 [文本分类](https://example.com)、[文本改写](https://example.com)、问答 [机器翻译](https://example.com)、[文本生成](https://example.com)、[聊天机器人](https://example.com) 等等。

首先，让我们安装所需的库：

```bash
pip3 install transformers torch sentencepiece
```

### 使用 pipeline API

在 transformers 中使用模型最直接的方式是使用 pipeline API：

```python
from transformers import pipeline

# 使用 pipeline API 执行摘要任务
summarization = pipeline("summarization")

original_text = """

保罗·沃克远非第一位在拍摄期间去世的演员。

但沃克于2013年11月因车祸去世，享年40岁，考虑到他在“速度与激情”系列电影中声名鹊起，这一事件显得格外诡异。

周五上映的《速度与激情7》为粉丝们提供了一个纪念——并可能再次哀悼——这位被许多人誉为好莱坞最友善人士之一的机会。

“他是一个谦逊、正直、富有同情心的人，”退伍军人凯尔·厄珀姆在给CNN的电子邮件中说道。

厄珀姆为新娘挑选订婚戒指时，沃克秘密地支付了费用。

“我们并不认识他本人，但这一点在我们与他短暂相处的时间里显而易见。

我知道我们永远不会忘记他，他将永远是我们心中非常特别的人，”厄珀姆说。

这位演员当时正在拍摄《速度与激情7》的休息期间遭遇了这场致命事故，事故也夺走了汽车司机罗杰·罗达斯的生命。

制片人早些时候表示，他们不会让沃克的角色布莱恩·奥康纳（一位前警察转行的公路赛车手）死去。相反，剧本被重写，并使用了特效来完成场景，沃克的兄弟科迪和凯勒布担任了替身。

有些场景会引起观众的共鸣——包括结局，电影制作者们想出了一种感人的方式来向沃克致敬，同时“退役”了他的角色。在周三晚于好莱坞举行的首映式上，沃克的搭档兼好友范·迪塞尔在放映前发表了含泪的演讲，他说：“这部电影不仅仅是一部电影。”“当你看到它时，你会感受到的，”迪塞尔说。“你会经历一些情感上的触动，当你走出这部电影时，你会感激你所爱的每一个人，因为你永远不知道哪一天会是最后一次见到他们。”在电影上映前，已经有多次向沃克致敬的活动。迪塞尔在接受《今日秀》采访时表示，他以沃克的名字命名了他刚出生的女儿。

社交媒体也在向这位已故演员致敬。沃克去世一周后，约5000人在洛杉矶参加了他的户外追悼会。大多数人从未见过他。马库斯·科尔曼告诉CNN，他花了近1000美元从贝克斯菲尔德运来一条横幅，供人们在追悼会上签名。“这就像失去了一位朋友或一位非常亲近的家庭成员……尽管他是一位演员，我们从未真正面对面见过，”科尔曼说。“坐在那里，把他的电影带回家或在电视上观看，就像认识一个人一样。这真的，真的非常痛苦。”沃克的弟弟科迪告诉《人物》杂志，他最初对《速度与激情7》的最终效果感到紧张，但他对这部电影感到满意。“这是苦乐参半的，但我认为保罗会感到骄傲，”他说。CNN的保罗·韦尔卡门为本报道做出了贡献。

"""

summary_text = summarization(original_text)[0]['summary_text']
```



`print("Summary:", summary_text)`

请注意，第一次执行此操作时，它将下载模型架构、权重和分词器配置。

我们向`pipeline`指定`"summarization"`任务，然后只需将长文本传递给它。以下是输出：

```
Summary: Paul Walker died in November 2013 after a car crash in Los Angeles .
The late actor was one of the nicest guys in Hollywood .
The release of "Furious 7" on Friday offers a chance to grieve again .
There have been multiple tributes to Walker leading up to the film's release .
```

这是另一个示例：

```python
print("="*50)

# 另一个示例
original_text = """
八年来首次，一位电视传奇人物回归了他最擅长的工作。
在4月1日播出的《价格猜猜猜》节目中，参赛者被告知“请下来！”时，遇到的不是主持人德鲁·凯利，而是另一位熟悉的面孔负责主持。
取而代之的是鲍勃·巴克，他在2007年卸任前主持了这档电视游戏节目长达35年。
91岁的巴克看起来精神矍铄，他主持了节目中第一个猜价游戏——经典的“幸运七”，然后将主持任务交给了凯利，由凯利完成节目。
尽管在过去八年的大部分时间里离开了这档节目，但巴克似乎没有错过任何节奏。
"""

summary_text = summarization(original_text)[0]['summary_text']

print("Summary:", summary_text)
```

输出：

```
==================================================
Summary: Bob Barker returns to "The Price Is Right" for the first time in eight years .
The 91-year-old hosted the show for 35 years before stepping down in 2007 .
Drew Carey finished up hosting duties on the April 1 edition of the game show .
Barker handled the first price-guessing game of the show .
```

**注意：** 我从 [CNN/DailyMail 数据集](https://huggingface.co/datasets/cnn_dailymail) 中选取了这些样本。

如您所见，模型生成了一段全新的摘要文本，它并不属于原文。

这是使用`transformers`最快的方式。在下一节中，我们将学习另一种执行文本摘要并自定义输出生成方式的方法。

### 使用 T5 模型

以下代码单元初始化了 [T5 transformer](https://huggingface.co/t5-base) 模型及其分词器：

```python
from transformers import T5ForConditionalGeneration, T5Tokenizer

# 初始化模型架构和权重
model = T5ForConditionalGeneration.from_pretrained("t5-base")

# 初始化模型分词器
tokenizer = T5Tokenizer.from_pretrained("t5-base")
```

第一次执行上述代码时，将下载`t5-base`模型架构、权重、分词器词汇表和配置。

我们使用`from_pretrained()`方法将其作为预训练模型加载，T5 在此库中有三个版本：`t5-small`（比`t5-base`更小的版本）和`t5-large`（比其他版本更大且更准确）。

如果您想用英语以外的语言进行摘要，并且该语言在[可用模型](the available models)中不可用，请考虑使用您的数据集[从头开始预训练模型](pre-training a model from scratch)。[本教程](This tutorial)将帮助您完成此操作。

让我们设置要摘要的文本：

```python
article = """
贾斯汀·汀布莱克和杰西卡·贝尔，欢迎成为父母。
这对名人夫妇通过向《人物》杂志发表声明宣布了他们的儿子西拉斯·兰德尔·汀布莱克的出生。
《人物》杂志报道称：“西拉斯是汀布莱克外祖父比尔·博马尔的中间名，他于2012年去世，而兰德尔是这位音乐家自己的中间名，也是他父亲的名字。”
这对夫妇在一月份通过Instagram帖子宣布了怀孕的消息。这是他们第一个孩子。
"""
```

现在让我们将这段文本编码为适合模型输入的格式：

```python
# 使用适当的分词器将文本编码为整数张量
inputs = tokenizer.encode("summarize: " + article, return_tensors="pt", max_length=512, truncation=True)
```

我们使用了`tokenizer.encode()`方法将字符串文本转换为整数列表，其中每个整数都是一个唯一的标记。

我们将`max_length`设置为 512，表示我们不希望原始文本超过 512 个标记；我们还将`return_tensors`设置为 `"pt"` 以获得 PyTorch 张量作为输出。

注意我们在文本前添加了 `"summarize: "` 文本，这是因为 T5 不仅仅用于文本摘要。您可以将其用于任何文本到文本的转换，例如[机器翻译](machine translation)或问答，甚至改写。

例如，我们可以使用 T5 transformer 进行机器翻译，您可以设置 `"translate English to German: "` 而不是 `"summarize: "`，您将获得德语翻译输出（更准确地说，您将获得一个摘要的德语翻译，正如您将在`model.generate()`中看到的那样）。有关翻译的更多信息，请查看[本教程](https://huggingface.co/docs/transformers/tasks/translation)。

最后，让我们生成摘要文本并打印出来：

```python
# 生成摘要输出
outputs = model.generate(
    inputs,
    max_length=150,
    min_length=40,
    length_penalty=2.0,
    num_beams=4,
    early_stopping=True)

# 仅用于调试
print(outputs)
print(tokenizer.decode(outputs[0]))
```

输出：

```
tensor([[    0,     8,  1158,  2162,     8,  8999,    16,  1762,     3,
            5,    34,    19,     8,   166,  1871,    21,   321,    13,
          135,     3,     5,     8,  1871,    19,     8,  2214,   564,
           13, 25045, 16948,    31,     7, 28574, 18573,     6,   113,
         3977,    16,  1673,     3,     5]])
```

```
the couple announced the pregnancy in January. it is the first baby for both of
```

它们。

这个婴儿是Timberlake外祖父的中间名，他于2012年去世。

很好，输出看起来简洁，并且是使用新的总结风格新生成的。

现在进入最令人兴奋的部分，传递给`model.generate()`方法的参数是：

- `max_length`：生成的最大令牌数，我们已指定总共150个。你可以根据需要更改。
- `min_length`：生成的最小令牌数。如果你仔细观察张量输出，你会数出总共41个令牌，所以它遵守了我们指定的40。请注意，如果你将其设置为其他任务，例如英语到德语翻译，这也会起作用。
- `length_penalty`：长度的指数惩罚，1.0表示没有惩罚。增加此参数将增加输出文本的大小。
- `num_beams`：指定此参数将引导模型使用束搜索而不是贪婪搜索，将`num_beams`设置为4，将允许模型前瞻四个可能的词（贪婪搜索情况下为1），在每个时间步保留最可能的4个假设，并选择整体概率最高的那个。
- `early_stopping`：我们将其设置为`True`，以便当所有束假设都到达字符串令牌（EOS）的末尾时，生成结束。

然后我们使用分词器的`decode()`方法将张量转换回人类可读的文本。

## 结论

在`model.generate()`方法中还有许多其他参数可以调整。我强烈建议你查看 HuggingFace 博客的[这个教程](https://huggingface.co/blog)。

好了，本教程到此结束。你已经学习了两种使用 HuggingFace 的`transformers`库执行文本摘要的方法。可以在这里查看文档[here](here)。

## 源代码：

### using_pipeline.py

```python
from transformers import pipeline

# using pipeline API for summarization task
summarization = pipeline("summarization")

original_text = """
Paul Walker is hardly the first actor to die during a production.
But Walker's death in November 2013 at the age of 40 after a car crash was especially eerie given his rise to fame in the "Fast and Furious" film franchise.
The release of "Furious 7" on Friday offers the opportunity for fans to remember -- and possibly grieve again -- the man that so many have praised as one of the nicest guys in Hollywood.
"He was a person of humility, integrity, and compassion," military veteran Kyle Upham said in an email to CNN.
Walker secretly paid for the engagement ring Upham shopped for with his bride.
"We didn't know him personally but this was apparent in the short time we spent with him.
I know that we will never forget him and he will always be someone very special to us," said Upham.
The actor was on break from filming "Furious 7" at the time of the fiery accident, which also claimed the life of the car's driver, Roger Rodas.
Producers said early on that they would not kill off Walker's character, Brian O'Connor, a former cop turned road racer. Instead, the script was rewritten and special effects were used to finish scenes, with Walker's brothers, Cody and Caleb, serving as body doubles.
There are scenes that will resonate with the audience -- including the ending, in which the filmmakers figured out a touching way to pay tribute to Walker while "retiring" his character. At the premiere Wednesday night in Hollywood, Walker's co-star and close friend Vin Diesel gave a tearful speech before the screening, saying "This movie is more than a movie." "You'll feel it when you see it," Diesel said. "There's something emotional that happens to you, where you walk out of this movie and you appreciate everyone you love because you just never know when the last day is you're gonna see them."
There have been multiple tributes to Walker leading up to the release. Diesel revealed in an interview with the "Today" show that he had named his newborn daughter after Walker.
Social media has also been paying homage to the late actor. A week after Walker's death, about 5,000 people attended an outdoor memorial to him in Los Angeles. Most had never met him. Marcus Coleman told CNN he spent almost $1,000 to truck in a banner from Bakersfield for people to sign at the memorial. "It's like losing a friend or a really close family member ... even though he is an actor and we never really met face to face," Coleman said. "Sitting there, bringing his movies into your house or watching on TV, it's like getting to know somebody. It really, really hurts." Walker's younger brother Cody told People magazine that he was initially nervous about how "Furious 7" would turn out, but he is happy with the film. "It's bittersweet, but I think Paul would be proud," he said. CNN's Paul Vercammen contributed to this report.
"""

summary_text = summarization(original_text)[0]['summary_text']

print("Summary:", summary_text)
print("="*50)

# another example
original_text = """
For the first time in eight years, a TV legend returned to doing what he does best.
Contestants told to "come on down!" on the April 1 edition of "The Price Is Right" encountered not host Drew Carey but another familiar face in charge of the proceedings.
Instead, there was Bob Barker, who hosted the TV game show for 35 years before stepping down in 2007.
"""



Looking spry at 91, Barker handled the first price-guessing game of the show, the classic "Lucky Seven," before turning hosting duties over to Carey, who finished up.

Despite being away from the show for most of the past eight years, Barker didn't seem to miss a beat.

```
summary_text = summarization(original_text)[0]['summary_text']

print("Summary:", summary_text)
```

### using_t5.py

```python
from transformers import T5ForConditionalGeneration, T5Tokenizer

# initialize the model architecture and weights
model = T5ForConditionalGeneration.from_pretrained("t5-base")

# initialize the model tokenizer
tokenizer = T5Tokenizer.from_pretrained("t5-base")

article = """
Justin Timberlake and Jessica Biel, welcome to parenthood.
The celebrity couple announced the arrival of their son, Silas Randall Timberlake, in statements to People.
"Silas was the middle name of Timberlake's maternal grandfather Bill Bomar, who died in 2012, while Randall is the musician's own middle name, as well as his father's first," People reports.
The couple announced the pregnancy in January, with an Instagram post. It is the first baby for both.
"""

# encode the text into tensor of integers using the appropriate tokenizer
inputs = tokenizer.encode("summarize: " + article, return_tensors="pt", max_length=512,
truncation=True)

# generate the summarization output
outputs = model.generate(
    inputs,
    max_length=150,
    min_length=40,
    length_penalty=2.0,
    num_beams=4,
    early_stopping=True)

# just for debugging
print(outputs)
print(tokenizer.decode(outputs[0]))
```

## 第11章：在Python中使用VADER进行情感分析

学习如何使用`vaderSentiment`库在Python中轻松地对文本进行情感分析。

基于文本的数据是众所周知的丰富，因为它通常几乎无处不在，包括社交媒体互动、评论、评价甚至调查。

句子包含许多有价值的信息，这些信息可能对给定公司的决策过程产生巨大影响，因为它是执行[客户分析](https://example.com)的一种方式，以便更好地了解你的用户，从而在未来为他们提供更好的产品。

在本教程中，我们将学习如何使用[vaderSentiment](https://example.com)库从任何给定文本中提取情感分数（-1表示负面，0表示中性，1表示正面）。

VADER代表**V**alence **A**ware **D**ictionary and s**E**ntiment **R**easoner，这是一个基于词典和规则的情感分析工具，专门针对社交媒体中表达的情感进行了调整，并且在其他领域的文本上也表现良好。

安装本教程的要求：

```bash
pip install vaderSentiment
```

这个库的好处在于你不需要训练任何东西就可以使用它，你很快就会意识到使用它非常简单，打开一个新的Python文件并导入`SentimentIntensityAnalyzer`类：

```python
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer
```

## 第12章：在Python中翻译语言

学习如何使用`Googletrans`库（Google翻译API）制作语言翻译器和检测器，以Python实现超过100种语言的翻译。

Google翻译是一项免费服务，可将单词、短语和整个网页翻译成100多种语言。你可能已经知道它，并且在生活中多次使用过。

在本教程中，你将学习如何使用[Googletrans](https://pypi.org/project/googletrans/)库在Python中执行语言翻译。`Googletrans`是一个免费且无限制的Python库，它通过非官方的[Ajax](https://en.wikipedia.org/wiki/Ajax_(programming))调用Google翻译API，以检测语言和翻译文本。

以下是该库的主要功能：

- 自动语言检测（它也提供语言检测功能）
- 批量翻译
- 快速且可靠
- 支持HTTP/2
- 连接池

请注意，`Googletrans`会调用Google翻译API，如果你需要可靠的使用体验，建议考虑使用官方API或[构建自己的机器翻译机器学习模型](https://realpython.com/python-ai-neural-network/)。

首先，让我们使用`pip`安装它：

```
pip3 install googletrans
```

### 翻译文本

导入必要的库：

```
from googletrans import Translator, constants
from pprint import pprint
```

`Googletrans`为我们提供了一个便捷的接口，让我们初始化翻译器实例：

```
# 初始化Google API翻译器
translator = Translator()
```

请注意，`Translator`类有几个可选参数：

- `service_urls`：这应该是一个字符串列表，包含Google翻译API的URL，例如`["translate.google.com", "translate.google.co.uk"]`。
- `user_agent`：一个字符串，将包含在请求的User-Agent头中。
- `proxies`（字典）：一个Python字典，将协议或协议和主机映射到代理的URL，例如`{'http': 'example.com:3128', 'http://domain.example': 'example.com:3555'}`，更多关于代理的信息请参阅[本教程](https://docs.python.org/3/library/urllib.request.html)。
- `timeout`：你发出的每个请求的超时时间，以秒为单位。

现在我们只需使用`translate()`方法即可获取翻译后的文本：

```
# 将西班牙语文本翻译成英语文本（默认）
translation = translator.translate("Hola Mundo")
print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")
```

这将打印原始文本和语言以及翻译后的文本和语言：

```
Hola Mundo (es) --> Hello World (en)
```

如果上述代码导致如下错误：

```
AttributeError: 'NoneType' object has no attribute 'group'
```

那么你需要卸载当前的[googletrans](https://pypi.org/project/googletrans/)版本，并使用以下命令安装新版本：

```
$ pip3 uninstall googletrans
$ pip3 install googletrans==3.1.0a0
```

回到代码，它会自动检测语言并默认翻译成英语，让我们翻译成另一种语言，例如阿拉伯语：

```
# 将西班牙语文本翻译成阿拉伯语
translation = translator.translate("Hola Mundo", dest="ar")
print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")
```

`"ar"`是阿拉伯语的语言代码，输出如下：

```
Hola Mundo (es) --> مرحبا بالعالم (ar)
```

现在让我们指定源语言并翻译成英语：

```
# 指定源语言
translation = translator.translate("Wie gehts ?", src="de")
print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")
```

输出：

```
Wie gehts ? (de) --> How are you ? (en)
```

你还可以查看其他翻译和一些额外数据：

```
# 打印所有翻译和其他数据
pprint(translation.extra_data)
```

查看输出：

```
{'all-translations': [['interjection',
                     ['How are you doing?', "What's up?"],
                     [['How are you doing?', ["Wie geht's?"]],
                      ["What's up?", ["Wie geht's?"]]],
                     "Wie geht's?",
                     9]],
 'confidence': 1.0,
 'definitions': None,
 'examples': None,
 'language': [['de'], None, [1.0], ['de']],
 'original-language': 'de',
 'possible-mistakes': None,
 'possible-translations': [['Wie gehts ?',
                            None,
                            [['How are you ?', 1000, True, False],
```

### 翻译短语列表

你也可以传入一个文本列表，逐句翻译每个句子：

```python
# 翻译多个短语
sentences = [
    "Hello everyone",
    "How are you ?",
    "Do you speak english ?",
    "Good bye!"
]

translations = translator.translate(sentences, dest="tr")
for translation in translations:
    print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")
```

输出：

```
Hello everyone (en) --> herkese merhaba (tr)
How are you ? (en) --> Nasılsın ? (tr)
Do you speak english ? (en) --> İngilizce biliyor musunuz ? (tr)
Good bye! (en) --> Güle güle! (tr)
```

### 语言检测

Google Translate API也为我们提供了语言检测调用：

```python
# 检测一种语言
detection = translator.detect(" नमस्ते दुनिया ")
print("Language code:", detection.lang)
print("Confidence:", detection.confidence)
```

这将打印检测到的语言代码以及置信度（1.0表示100%确信）：

```
Language code: hi
Confidence: 1.0
```

这将返回语言代码，要获取完整的语言名称，你可以使用`Googletrans`提供的`LANGUAGES`字典：

```python
print("Language:", constants.LANGUAGES[detection.lang])
```

输出：

```
Language: hindi
```

### 支持的语言

如你所知，Google Translate支持超过100种语言，让我们打印所有语言：

```python
# 打印所有可用语言
print("Total supported languages:", len(constants.LANGUAGES))
print("Languages:")
pprint(constants.LANGUAGES)
```

以下是截断的输出：

```
Total supported languages: 107
{'af': 'afrikaans',
'sq': 'albanian',
'am': 'amharic',
'ar': 'arabic',
'hy': 'armenian',
...
'vi': 'vietnamese',
'cy': 'welsh',
'xh': 'xhosa',
'yi': 'yiddish',
'yo': 'yoruba',
'zu': 'zulu'}
```

## 结论

就是这样，这个库对于任何想要在应用程序中快速翻译文本的人来说都是一个很好的选择。然而，正如前面提到的，这个库是非官方的，作者指出单个文本的最大字符长度为15K。

它也不保证该库在所有时间都能正常工作，如果你想使用稳定的API，你应该使用[官方的Google Translate API](https://cloud.google.com/translate/docs)。

如果你使用这个库时遇到HTTP `5xx`错误，那么Google已经封禁了你的IP地址，这是因为频繁使用这个库，Google Translate可能会阻止你的IP地址，你需要考虑[使用代理](https://docs.python.org/3/library/urllib.request.html)，通过将代理字典传递给`Translator()`类的`proxies`参数，或者如前所述使用官方API。

另外，我编写了一个快速的Python脚本，允许你在命令行中将文本翻译成句子以及文档，可以在这里查看[here](https://github.com/ssut/py-googletrans)。

最后，我鼓励你进一步探索这个库，查看其[官方文档](https://py-googletrans.readthedocs.io/en/latest/)。

最后，如果你是初学者并且想学习Python，我建议你参加[Python For Everybody Coursera课程](https://www.coursera.org/specializations/python)，在那里你将学到很多关于Python的知识。你也可以查看我们的[资源和课程页面](https://www.freecodecamp.org/learn/)，看看我推荐的Python资源！

## 源代码

### translator.py

```python
from googletrans import Translator, constants
from pprint import pprint

# 初始化Google API翻译器
translator = Translator()

# 将西班牙语文本翻译成英语文本（默认）
translation = translator.translate("Hola Mundo")
print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")

# 例如，将西班牙语文本翻译成阿拉伯语
translation = translator.translate("Hola Mundo", dest="ar")
```



`print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")`

# 指定源语言

`translation = translator.translate("Wie gehts ?", src="de")`

`print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")`

# 打印所有翻译和其他数据

`pprint(translation.extra_data)`

# 翻译多个短语

```
sentences = [
    "Hello everyone",
    "How are you ?",
    "Do you speak english ?",
    "Good bye!"
]

translations = translator.translate(sentences, dest="tr")

for translation in translations:
    print(f"{translation.origin} ({translation.src}) --> {translation.text} ({translation.dest})")
```

# 检测一种语言

`detection = translator.detect(" नमस्ते दुनिया ! ")`

`print("Language code:", detection.lang)`

`print("Confidence:", detection.confidence)`

# 打印检测到的语言

`print("Language:", constants.LANGUAGES[detection.lang])`

# 打印所有可用语言

`print("Total supported languages:", len(constants.LANGUAGES))`

`print("Languages:")`

`pprint(constants.LANGUAGES)`

### translate_doc.py

```python
from googletrans import Translator
import argparse
import os

# 初始化翻译器
translator = Translator()

def translate(text, src="auto", dest="en"):
    """将 `text` 从 `src` 语言翻译成 `dest` 语言"""
    return translator.translate(text, src=src, dest=dest).text

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="使用 Google Translate API（googletrans 封装）翻译文本的简单 Python 脚本")
    parser.add_argument("target", help="要翻译的文本/文档")
    parser.add_argument("-s", "--source", help="源语言，默认是 Google Translate 的自动检测", default="auto")
    parser.add_argument("-d", "--destination", help="目标语言，默认是英语", default="en")
    args = parser.parse_args()

    target = args.target
    src = args.source
    dest = args.destination

    if os.path.isfile(target):
        # 翻译文档
        # 获取文件的基本名称
        basename = os.path.basename(target)
        # 获取路径目录
        dirname = os.path.dirname(target)
        try:
            filename, ext = basename.split('.')
        except:
            # 没有扩展名
            filename = basename
            ext = ""
        translated_text = translate(open(target).read(), src=src, dest=dest)
        # 写入新的文档文件
        open(os.path.join(dirname, f"{filename}_{dest}{f'.{ext}' if ext else ''}"), "w").write(translated_text)
    else:
        # 不是文件，只是文本，将翻译后的文本打印到标准输出
        print(translate(target, src=src, dest=dest))
```

### 用法

```
python translate_doc.py --help
```

输出：

```
usage: translate_doc.py [-h] [-s SOURCE] [-d DESTINATION] target

使用 Google Translate API（googletrans 封装）翻译文本的简单 Python 脚本

positional arguments:
  target                要翻译的文本/文档

optional arguments:
  -h, --help            显示此帮助消息并退出
  -s SOURCE, --source SOURCE
                        源语言，默认是 Google Translate 的自动检测
  -d DESTINATION, --destination DESTINATION
                        目标语言，默认是英语
```

例如，如果你想将文档 `wonderland.txt` 中的文本从英语（`en`）翻译成阿拉伯语（`ar`），你可以使用：

```
python translate_doc.py wonderland.txt --source en --destination ar
```

当前目录中将出现一个新文件 `wonderland_ar.txt`，其中包含翻译后的文档。

你也可以翻译文本并打印到标准输出：

```
python translate_doc.py 'Bonjour' -s fr -d en
```

输出：

```
'Hello'
```

## 第 13 章：使用 Tensorflow 2 和 Keras 在 Python 中执行文本分类

使用 Python 中的 Tensorflow 和 Keras 构建深度学习模型（使用嵌入层和循环层），用于不同的文本分类问题，例如情感分析或 20 个新闻组分类。

[文本分类](https://example.com)是监督机器学习中基本且常见的任务之一。它涉及将文档、文章、书籍、评论、推文或任何涉及文本的内容分配一个类别（一个类）。它是自然语言处理中的核心任务。

许多应用程序将文本分类作为主要任务；例子包括[垃圾邮件过滤](https://example.com)、[情感分析](https://example.com)、语音标注、语言检测等。

在本教程中，我们将使用 Python 中的 Tensorflow 构建一个基于 RNN 的文本分类模型；我们将使用 [IMDB 评论数据集](https://example.com)，该数据集包含 50K 条真实的电影评论及其情感（正面或负面）。在本教程结束时，我将向你展示如何集成你自己的数据集，以便你可以在其上训练模型。

尽管我们使用的是情感分析数据集，但本教程旨在执行任何任务的文本分类。如果你希望开箱即用地执行情感分析，请查看[本教程](https://example.com)。

如果你希望使用最先进的 Transformer 模型，例如 BERT，请查看[本教程，我们为自定义数据集微调 BERT](https://example.com)。

首先，你需要安装以下库：

```
pip3 install tqdm numpy tensorflow==2.0.0 sklearn
```

现在打开一个新的 Python notebook 或文件，跟着一起操作。让我们导入必要的模块：

```python
from tqdm import tqdm
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.layers import Dense, Dropout, LSTM, Embedding, Bidirectional
from tensorflow.keras.models import Sequential
from tensorflow.keras.preprocessing.text import Tokenizer
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.utils import to_categorical
from tensorflow.keras.callbacks import TensorBoard
from sklearn.model_selection import train_test_split
import numpy as np
from glob import glob
import random
import os
```

### 数据准备

在将数据集加载到 Python 之前，你需要[在此处](https://www.kaggle.com/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)下载数据集；你会看到两个文件，`reviews.txt`，其中每行包含一条电影评论，以及 `labels.txt`，其中包含其对应的标签。

以下函数用于加载和预处理数据集：

```python
def load_imdb_data(num_words, sequence_length, test_size=0.25, oov_token=None):
    # read reviews
    reviews = []
    with open("data/reviews.txt") as f:
        for review in f:
            review = review.strip()
            reviews.append(review)

    labels = []
    with open("data/labels.txt") as f:
        for label in f:
            label = label.strip()
            labels.append(label)

    # tokenize the dataset corpus, delete uncommon words such as names, etc.
    tokenizer = Tokenizer(num_words=num_words, oov_token=oov_token)
    tokenizer.fit_on_texts(reviews)
    X = tokenizer.texts_to_sequences(reviews)
    X, y = np.array(X), np.array(labels)

    # pad sequences with 0's
    X = pad_sequences(X, maxlen=sequence_length)

    # convert labels to one-hot encoded
    y = to_categorical(y)

    # split data to training and testing sets
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=test_size, random_state=1)

    data = {}
    data["X_train"] = X_train
    data["X_test"] = X_test
    data["y_train"] = y_train
    data["y_test"] = y_test
    data["tokenizer"] = tokenizer
    data["int2label"] = {0: "negative", 1: "positive"}
    data["label2int"] = {"negative": 0, "positive": 1}
    return data
```

这里有很多内容需要讲解。这个函数执行以下操作：

- 它从前面提到的文件中加载数据集。
- 之后，它使用 Keras 的实用工具 `Tokenizer` 类，该类帮助我们自动移除所有标点符号、对语料库进行分词、移除像名字这样的罕见词，并将文本句子转换为数字序列（每个词对应一个数字）。
- 我们已经知道神经网络期望固定长度的输入，而由于评论的词数并不相同，我们需要一种方法来使序列长度固定。`pad_sequences()` 函数就派上了用场；我们告诉它我们只想要每条评论中大约 300 个词（`maxlen` 参数），它会移除超过该数量的词，并为少于 300 个词的评论用 0 填充。
- 我们使用 Keras 的 `to_categorical()` 函数对标签进行独热编码，这是一个二元分类问题，所以它会将标签 0 转换为 [1, 0] 向量，将 1 转换为 [0, 1]。但总的来说，它将分类标签转换为固定长度的向量。
- 之后，我们使用 sklearn 的 `train_test_split()` 函数将数据集分为训练集和测试集，并使用数据字典添加训练过程中所需的所有内容：数据集、分词器和标签编码字典。

# 构建模型

现在我们知道了如何加载数据集，让我们来构建模型。

我们将使用一个**嵌入层**作为模型的第一层。[嵌入](https://www.google.com/search?q=embedding+layer)被证明在将分类变量（在这种情况下是词）映射到连续数字向量方面非常有用；它在自然语言处理任务中被广泛使用。

更准确地说，我们将使用预训练的 [GloVe](https://www.google.com/search?q=glove+word+vectors) 词向量，这些是预训练的向量，将每个词映射到一个特定大小的向量。这个大小参数通常被称为嵌入大小，尽管 GloVe 使用 50、100、200 或 300 维的嵌入大小向量。我们将在本教程中尝试所有这些，看看哪个表现最好。此外，两个意思相同的词往往具有非常接近的向量。

第二层将是[循环层](recurrent)，你可以选择任何你想要的循环单元，包括 [LSTM](LSTM)、[GRU](GRU)，或者甚至只是 **SimpleRNN**，同样，我们将看看哪一个表现更优。

最后一层应该是一个具有 N 个神经元的**全连接层**。N 应该与你数据集中的类别数量相同。在正/负情感分析的情况下，它应该是 2。

模型的一般架构如下图所示（摘自[垃圾邮件分类器教程](spam classifier tutorial)）：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_208_0.png)

现在你需要下载预训练的 GloVe（在此处下载）。完成之后，将它们全部解压到 data 文件夹中（你会发现不同嵌入大小对应不同的向量），以下函数加载这些向量：

```python
def get_embedding_vectors(word_index, embedding_size=100):
    embedding_matrix = np.zeros((len(word_index) + 1, embedding_size))
    with open(f"data/glove.6B.{embedding_size}d.txt", encoding="utf8") as f:
        for line in tqdm(f, "Reading GloVe"):
            values = line.split()
            # get the word as the first word in the line
            word = values[0]
            if word in word_index:
                idx = word_index[word]
                # get the vectors as the remaining values in the line
                embedding_matrix[idx] = np.array(values[1:], dtype="float32")
    return embedding_matrix
```

现在我们需要一个函数，根据给定的[超参数](hyperparameters)从头开始创建模型：

```python



# 构建模型

`def create_model(word_index, units=128, n_layers=1, cell=LSTM, bidirectional=False, embedding_size=100, sequence_length=100, dropout=0.3, loss="categorical_crossentropy", optimizer="adam", output_length=2):`

```python
def create_model(word_index, units=128, n_layers=1, cell=LSTM, bidirectional=False,
                 embedding_size=100, sequence_length=100, dropout=0.3,
                 loss="categorical_crossentropy", optimizer="adam",
                 output_length=2):
    """Constructs a RNN model given its parameters"""
    embedding_matrix = get_embedding_vectors(word_index, embedding_size)
    model = Sequential()
    # add the embedding layer
    model.add(Embedding(len(word_index) + 1,
                        embedding_size,
                        weights=[embedding_matrix],
                        trainable=False,
                        input_length=sequence_length))
    for i in range(n_layers):
        if i == n_layers - 1:
            # last layer
            if bidirectional:
                model.add(Bidirectional(cell(units, return_sequences=False)))
            else:
                model.add(cell(units, return_sequences=False))
        else:
            # first layer or hidden layers
            if bidirectional:
                model.add(Bidirectional(cell(units, return_sequences=True)))
            else:
                model.add(cell(units, return_sequences=True))
    model.add(Dropout(dropout))
    model.add(Dense(output_length, activation="softmax"))
    # compile the model
    model.compile(optimizer=optimizer, loss=loss, metrics=["accuracy"])
    return model
```

我知道这个函数有很多参数。嗯，为了测试各种参数，这个函数将对提供的所有参数保持灵活。让我们解释一下它们：

- `word_index`：这是一个将每个词映射到其对应索引号的字典；这是由前面提到的 `Tokenizer` 对象生成的。
- `units`：这是每个循环层中的神经元数量；默认为 128，但你可以使用任何你想要的数字，注意，单元越多，需要调整的权重就越多，因此训练过程会越慢。
- `n_layers`：这是我们想要使用的循环层数量；1 是一个不错的起点。
- `cell`：你希望使用的循环单元，`LSTM` 是一个不错的选择。
- `bidirectional`：这是一个布尔变量，表示我们是否使用[双向循环层](https://www.google.com/search?q=bidirectional+recurrent+layers)。
- `embedding_size`：我们之前提到的嵌入向量的大小，我们将尝试不同的大小。
- `sequence_length`：每个文本样本中要输入神经网络的分词数量，我们也将尝试调整这个参数。
- `dropout`：这是训练时层中给定节点被保留的概率。它有助于减少过拟合。40%在这个任务上效果相当不错，但你可以尝试调整它，看看是否能获得更好的性能。查看[这个教程](https://www.google.com/search?q=dropout+tutorial)了解更多关于 `dropout` 的信息。
- `loss`：这是训练使用的损失函数。默认情况下，我们使用[分类交叉熵](https://www.google.com/search?q=categorical+cross-entropy)函数。
- `optimizer`：使用的优化器函数，我们这里使用[ADAM](https://www.google.com/search?q=ADAM+optimizer)。
- `output_length`：这是最后一层使用的神经元数量。由于我们只进行正面和负面情感分类，所以它必须是2。

仔细观察，你会注意到我使用了带有 `weights` 参数的 `Embedding` 类。它指定了我们刚刚下载的预训练权重，我们还将 `trainable` 设置为 `False`，这样这些向量在训练过程中就不会改变。

如果你的数据集语言不是英语，请确保找到你所使用语言的嵌入向量，如果没有，你根本不应该设置 `weights` 参数，并且需要将 `trainable` 设置为 `True`，这样你将从头开始训练向量的参数，查看[这个页面](https://www.google.com/search?q=word+vectors+for+your+language)获取你语言的词向量。

# 训练模型

现在开始训练，我们需要定义所有先前提到的超参数以及更多参数：

```python
# 每个句子中的最大单词数
SEQUENCE_LENGTH = 300

# N维GloVe嵌入向量
EMBEDDING_SIZE = 300

# 使用的单词数量，丢弃其余的
N_WORDS = 10000

# 词表外标记
OOV_TOKEN = None

# 30%测试集，70%训练集
TEST_SIZE = 0.3

# 单元层数
N_LAYERS = 1

# 使用的RNN单元，这里是LSTM
RNN_CELL = LSTM

# 是否是双向RNN
IS_BIDIRECTIONAL = False

# 每层中的单元数（RNN单元，节点）
UNITS = 128

# dropout率
DROPOUT = 0.4

#### 训练参数
LOSS = "categorical_crossentropy"
OPTIMIZER = "adam"
BATCH_SIZE = 64
EPOCHS = 6

def get_model_name(dataset_name):
    # 构建唯一的模型名称
    model_name = f"{dataset_name}-{RNN_CELL.__name__}-seq-{SEQUENCE_LENGTH}-em-{EMBEDDING_SIZE}-w-{N_WORDS}-layers-{N_LAYERS}-units-{UNITS}-opt-{OPTIMIZER}-BS-{BATCH_SIZE}-d-{DROPOUT}"
    if IS_BIDIRECTIONAL:
        # 如果是双向的，添加'bid'字符串
        model_name = "bid-" + model_name
    if OOV_TOKEN:
        # 如果指定了OOV标记，添加'oov'字符串
        model_name += "-oov"
    return model_name
```

我设置了目前找到的最佳参数，`get_model_name()` 函数根据参数生成唯一的模型名称；这在[TensorBoard](https://www.tensorflow.org/tensorboard)上比较各种参数时很有用。

让我们把所有内容整合起来，开始训练我们的模型：

```python
# 如果这些文件夹不存在，则创建它们
if not os.path.isdir("results"):
    os.mkdir("results")
if not os.path.isdir("logs"):
    os.mkdir("logs")
if not os.path.isdir("data"):
    os.mkdir("data")

# 数据集名称，IMDB电影评论数据集
dataset_name = "imdb"

# 根据parameters.py中的超参数获取唯一的模型名称
model_name = get_model_name(dataset_name)

# 加载数据
data = load_imdb_data(N_WORDS, SEQUENCE_LENGTH, TEST_SIZE, oov_token=OOV_TOKEN)

# 构建模型
model = create_model(data["tokenizer"].word_index, units=UNITS,
            n_layers=N_LAYERS,
            cell=RNN_CELL, bidirectional=IS_BIDIRECTIONAL,
            embedding_size=EMBEDDING_SIZE,
            sequence_length=SEQUENCE_LENGTH, dropout=DROPOUT,
            loss=LOSS, optimizer=OPTIMIZER,
            output_length=data["y_train"][0].shape[0])
model.summary()

# 在'logs'文件夹中使用tensorboard
tensorboard = TensorBoard(log_dir=os.path.join("logs", model_name))

# 开始训练
history = model.fit(data["X_train"], data["y_train"],
            batch_size=BATCH_SIZE,
            epochs=EPOCHS,
            validation_data=(data["X_test"], data["y_test"]),
            callbacks=[tensorboard],
            verbose=1)

# 将结果模型保存到'results'文件夹
model.save(os.path.join("results", model_name) + ".h5")
```

这将需要几分钟来训练。训练完成后，以下是我的执行输出：

```
Reading GloVe: 400000it [00:17, 23047.55it/s]
Model: "sequential"
```

| 层 (类型) | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| embedding (Embedding) | (None, 300, 300) | 37267200 |
| lstm (LSTM) | (None, 128) | 219648 |
| dropout (Dropout) | (None, 128) | 0 |
| dense (Dense) | (None, 2) | 258 |

总参数: 37,487,106
可训练参数: 219,906
不可训练参数: 37,267,200

```
在35000个样本上训练，在15000个样本上验证

Epoch 1/6
35000/35000 [==============================] - 186s 5ms/sample - loss: 0.4359 - accuracy: 0.7919 - val_loss: 0.2912 - val_accuracy: 0.8788

Epoch 2/6
35000/35000 [==============================] - 179s 5ms/sample - loss: 0.2857 - accuracy: 0.8820 - val_loss: 0.2608 - val_accuracy: 0.8919

Epoch 3/6
35000/35000 [==============================] - 175s 5ms/sample - loss: 0.2501 - accuracy: 0.8985 - val_loss: 0.2472 - val_accuracy: 0.8977

Epoch 4/6
35000/35000 [==============================] - 174s 5ms/sample - loss: 0.2184 - accuracy: 0.9129 - val_loss: 0.2525 - val_accuracy: 0.8997

Epoch 5/6
35000/35000 [==============================] - 185s 5ms/sample - loss: 0.1918 - accuracy: 0.9246 - val_loss: 0.2576 - val_accuracy: 0.9035

Epoch 6/6
35000/35000 [==============================] - 188s 5ms/sample - loss: 0.1598 - accuracy: 0.9391 - val_loss: 0.2494 - val_accuracy: 0.9004
```

太棒了，经过6个epoch的训练，准确率达到了约90%。

### 测试模型

使用模型非常简单。下面的函数使用 `model.predict()` 方法来生成输出：

```python
def get_predictions(text):
    sequence = data["tokenizer"].texts_to_sequences([text])
    # 填充序列
    sequence = pad_sequences(sequence, maxlen=SEQUENCE_LENGTH)
    # 获取预测结果
    prediction = model.predict(sequence)[0]
    return prediction, data["int2label"][np.argmax(prediction)]
```

所以如你所见，为了正确生成预测，我们需要使用之前使用的分词器将文本转换为序列，然后填充序列使其成为固定长度的序列，最后使用 `model.predict()` 方法生成输出，让我们来试试这个模型：

```python
text = "The movie is awesome!"
output_vector, prediction = get_predictions(text)
print("Output vector:", output_vector)
print("Prediction:", prediction)
```

输出：

```
Output vector: [0.3001343  0.69986564]
Prediction: positive
```

让我们使用另一段文本：

```python
text = "The movie is bad."
output_vector, prediction = get_predictions(text)
print("Output vector:", output_vector)
print("Prediction:", prediction)
```

输出：

```
Output vector: [0.92491007 0.07508987]
Prediction: negative
```

它非常确定这是负面情感，置信度约为92%。让我们来点更有挑战性的：

```python
text = "Not very good, but pretty good try."
output_vector, prediction = get_predictions(text)
print("Output vector:", output_vector)
print("Prediction:", prediction)
```

输出：

```
Output vector: [0.38528103 0.61471903]
Prediction: positive
```



它有约61%的把握认为这是正面情感，如你所见，它给出了有趣的结果，花些时间来"戏弄"一下这个模型吧！

### 超参数调优

在我达到90%准确率之前，我尝试了各种超参数，以下是一些有趣的实验结果：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_218_0.png)

这是4个模型，每个模型的嵌入维度不同。如你所见，使用300维向量（每个词对应一个300维向量）的模型达到了最低的验证损失值。

以下是另一个实验，我将序列长度作为变化参数：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_218_1.png)

序列长度为300的模型（绿色线）表现更好。

使用TensorBoard可以看到，在训练到第4-5-6个epoch后，验证损失会再次上升，这明显是过拟合现象。这就是为什么我将epoch设置为6。你可以尝试调整其他参数，如dropout率，看看是否能进一步降低损失。

### 集成自定义数据集

由于这是一个文本分类教程，如果你能在不修改太多代码的情况下使用自己的数据集，那将非常有用。实际上，你只需要更改数据加载函数。之前我们使用了`load_imdb_data()`函数，它返回一个包含以下内容的数据字典：

- `X_train`：一个NumPy数组，形状为（训练样本数，序列长度），包含每个数据样本的所有序列。
- `X_test`：与上述相同，但用于测试样本。
- `y_train`：训练集的标签，是一个NumPy数组，形状为（测试样本数，总类别数）。在情感分析中，这应该是类似(15000, 2)的形状。
- `y_test`：与上述相同，但用于测试样本。
- `tokenizer`：来自`tensorflow.keras.preprocessing.text`模块的Tokenizer实例，用于对语料库进行分词。
- `label2int`：一个Python字典，将标签转换为对应的编码整数。在情感分析示例中，我们用1表示正面，0表示负面。
- `int2label`：与上述相反。

以下是一个加载[20个新闻组数据集](https://scikit-learn.org/0.19/datasets/twenty_newsgroups.html)（包含约18000篇关于20个主题的新闻组帖子）的示例函数，它使用了sklearn的内置函数`fetch_20newsgroups()`：

```python
from sklearn.datasets import fetch_20newsgroups

def load_20_newsgroup_data(num_words, sequence_length, test_size=0.25, oov_token=None):
    # load the 20 news groups dataset
    # shuffling the data & removing each document's header, signature blocks
    # and quotation blocks
    dataset = fetch_20newsgroups(subset="all", shuffle=True, remove=("headers", "footers", "quotes"))
    documents = dataset.data
    labels = dataset.target
    tokenizer = Tokenizer(num_words=num_words, oov_token=oov_token)
    tokenizer.fit_on_texts(documents)
    X = tokenizer.texts_to_sequences(documents)
    X, y = np.array(X), np.array(labels)
    # pad sequences with 0's
    X = pad_sequences(X, maxlen=sequence_length)
    # convert labels to one-hot encoded
    y = to_categorical(y)
    # split data to training and testing sets
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=test_size, random_state=1)
    data = {}
    data["X_train"] = X_train
    data["X_test"] = X_test
    data["y_train"] = y_train
    data["y_test"] = y_test
    data["tokenizer"] = tokenizer
    data["int2label"] = { i: label for i, label in enumerate(dataset.target_names) }
    data["label2int"] = { label: i for i, label in enumerate(dataset.target_names) }
    return data
```

好了，祝你成功实现自己的文本分类器。如果在集成过程中遇到任何问题，请在下方留言，我会尽快回复你。

正如我之前提到的，尝试实验所有提供的超参数。我尽量将代码写得灵活，这样你只需更改参数而无需做其他修改。如果你的参数表现优于我的，请在下方评论区分享给我们！

## 源代码：

### parameters.py

```python
from tensorflow.keras.layers import LSTM

# max number of words in each sentence
SEQUENCE_LENGTH = 300

# N-Dimensional GloVe embedding vectors
EMBEDDING_SIZE = 300

# number of words to use, discarding the rest
N_WORDS = 10000

# out of vocabulary token
OOV_TOKEN = None

# 30% testing set, 70% training set
TEST_SIZE = 0.3

# number of CELL layers
N_LAYERS = 1

# the RNN cell to use, LSTM in this case
RNN_CELL = LSTM

# whether it's a bidirectional RNN
IS_BIDIRECTIONAL = False

# number of units (RNN_CELL, nodes) in each layer
UNITS = 128

# dropout rate
DROPOUT = 0.4

### Training parameters
LOSS = "categorical_crossentropy"
OPTIMIZER = "adam"
BATCH_SIZE = 64
EPOCHS = 6

def get_model_name(dataset_name):
    # construct the unique model name
    model_name = f"{dataset_name}-{RNN_CELL.__name__}-seq-{SEQUENCE_LENGTH}-em-{EMBEDDING_SIZE}-w-{N_WORDS}-layers-{N_LAYERS}-units-{UNITS}-opt-{OPTIMIZER}-BS-{BATCH_SIZE}-d-{DROPOUT}"
    if IS_BIDIRECTIONAL:
        # add 'bid' str if bidirectional
        model_name = "bid-" + model_name
    if OOV_TOKEN:
        # add 'oov' str if OOV token is specified
        model_name += "-oov"
    return model_name
```

### utils.py

```python
from tqdm import tqdm
import numpy as np
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.layers import Dense, Dropout, LSTM, Embedding, Bidirectional
from tensorflow.keras.models import Sequential
from tensorflow.keras.preprocessing.text import Tokenizer
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.utils import to_categorical
from sklearn.model_selection import train_test_split
from sklearn.datasets import fetch_20newsgroups
from glob import glob
import random

def get_embedding_vectors(word_index, embedding_size=100):
    embedding_matrix = np.zeros((len(word_index) + 1, embedding_size))
    with open(f"data/glove.6B.{embedding_size}d.txt", encoding="utf8") as f:
        for line in tqdm(f, "Reading GloVe"):
            values = line.split()
            # get the word as the first word in the line
            word = values[0]
            if word in word_index:
                idx = word_index[word]
                # get the vectors as the remaining values in the line
                embedding_matrix[idx] = np.array(values[1:], dtype="float32")
    return embedding_matrix

def create_model(word_index, units=128, n_layers=1, cell=LSTM, bidirectional=False,
                 embedding_size=100, sequence_length=100, dropout=0.3,
                 loss="categorical_crossentropy", optimizer="adam",
                 output_length=2):
    """
    Constructs a RNN model given its parameters
    """
    embedding_matrix = get_embedding_vectors(word_index, embedding_size)
    model = Sequential()
    # add the embedding layer
    model.add(Embedding(len(word_index) + 1,
                        embedding_size,
                        weights=[embedding_matrix],
                        trainable=False,
                        input_length=sequence_length))
    for i in range(n_layers):
        if i == n_layers - 1:
            # last layer
            if bidirectional:
                model.add(Bidirectional(cell(units, return_sequences=False)))
            else:
                model.add(cell(units, return_sequences=False))
        else:
            # first layer or hidden layers
            if bidirectional:
                model.add(Bidirectional(cell(units, return_sequences=True)))
            else:
                model.add(cell(units, return_sequences=True))
        model.add(Dropout(dropout))
    model.add(Dense(output_length, activation="softmax"))
    # compile the model
    model.compile(optimizer=optimizer, loss=loss, metrics=["accuracy"])
    return model

def load_imdb_data(num_words, sequence_length, test_size=0.25, oov_token=None):
    # read reviews
    reviews = []
    with open("data/reviews.txt") as f:
        for review in f:
            review = review.strip()
            reviews.append(review)
    labels = []
    with open("data/labels.txt") as f:
        for label in f:
            label = label.strip()
            labels.append(label)
    # tokenize the dataset corpus, delete uncommon words such as names, etc.
    tokenizer = Tokenizer(num_words=num_words, oov_token=oov_token)
    tokenizer.fit_on_texts(reviews)
    X = tokenizer.texts_to_sequences(reviews)
    X, y = np.array(X), np.array(labels)
    # pad sequences with 0's
    X = pad_sequences(X, maxlen=sequence_length)
    # convert labels to one-hot encoded
```



# 使用 Python 中的 TensorFlow 2 和 Keras 构建文本生成器

使用 Python 中的 TensorFlow 和 Keras 框架，通过循环神经网络（RNNs）和 LSTM 构建一个能生成人类可读文本的深度学习模型。

**循环神经网络（RNNs）** 是用于分类问题的强大序列模型。然而，在本教程中，我们将做一些不同的事情，我们将使用 RNNs 作为生成模型，这意味着它们可以学习问题的序列，然后为问题领域生成全新的序列。

阅读本教程后，你将学习如何使用 Python 中的 TensorFlow 和 Keras 构建一个可以生成文本（逐字符）的 **LSTM** 模型。

请注意，本教程的最终目标是使用 TensorFlow 和 Keras 来使用 LSTM 模型进行文本生成。如果你想要一个更好的文本生成器，请查看这个使用 Transformer 模型生成文本的教程。

在文本生成中，我们向模型展示许多训练样本，以便它能学习输入和输出之间的模式。每个输入是一个字符序列，输出是下一个单个字符。例如，假设我们想在句子 "python is a great language" 上进行训练，第一个样本的输入是 "python is a great langua"，输出将是 "g"。第二个样本的输入将是 "ython is a great languag"，输出是 "e"，依此类推，直到我们遍历整个数据集。我们需要向模型展示尽可能多的样本，以便做出合理的预测。

## 入门

让我们安装本教程所需的依赖项：`pip3 install tensorflow==2.0.1 numpy requests tqdm`

导入所有依赖：

```python
import tensorflow as tf
import numpy as np
import os
import pickle
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, LSTM, Dropout
from string import punctuation
```

## 准备数据集

我们将使用一本免费可下载的书籍作为本教程的数据集：刘易斯·卡罗尔的《爱丽丝梦游仙境》。但你也可以使用任何你想要的书籍/语料库。

以下代码将下载它并保存为文本文件：

```python
import requests
content = requests.get("http://www.gutenberg.org/cache/epub/11/pg11.txt").text
open("data/wonderland.txt", "w", encoding="utf-8").write(content)
```

请确保你的当前目录下存在一个名为 "data" 的文件夹。

现在，让我们定义参数并尝试清理这个数据集：

```python
sequence_length = 100
BATCH_SIZE = 128
EPOCHS = 30

# 数据集文件路径
FILE_PATH = "data/wonderland.txt"
BASENAME = os.path.basename(FILE_PATH)

# 读取数据
text = open(FILE_PATH, encoding="utf-8").read()

# 移除大写字母，如果你也想保留大写字符，请注释掉这行代码
text = text.lower()

# 移除标点符号
text = text.translate(str.maketrans("", "", punctuation))
```

上述代码通过移除大写字母和标点符号，并将两个连续的换行符替换为一个，从而减少了我们的词汇表，以便进行更好、更快的训练。如果你希望保留逗号、句号和冒号，只需定义你自己的 `punctuation` 字符串变量即可。

让我们打印一些关于数据集的统计信息：

```python
# 打印一些统计信息
n_chars = len(text)
vocab = "".join(sorted(set(text)))
print("unique_chars:", vocab)
n_unique_chars = len(vocab)
print("Number of characters:", n_chars)
print("Number of unique characters:", n_unique_chars)
```

输出：

```
unique_chars:
0123456789abcdefghijklmnopqrstuvwxyz
Number of characters: 154207
Number of unique characters: 39
```

## 工具函数与数据加载

以下代码定义了数据加载和模型创建的工具函数，用于 IMDB 电影评论数据集和 20 个新闻组数据集。

```python
def load_imdb_data(num_words, sequence_length, test_size=0.25, oov_token=None):
    # 加载 IMDB 电影评论数据集
    # 打乱数据并移除每个文档的标题、签名块和引用块
    dataset = fetch_20newsgroups(subset="all", shuffle=True, remove=("headers", "footers", "quotes"))
    documents = dataset.data
    labels = dataset.target

    tokenizer = Tokenizer(num_words=num_words, oov_token=oov_token)
    tokenizer.fit_on_texts(documents)
    X = tokenizer.texts_to_sequences(documents)

    X, y = np.array(X), np.array(labels)

    # 用0填充序列
    X = pad_sequences(X, maxlen=sequence_length)

    # 将标签转换为独热编码
    y = to_categorical(y)

    # 将数据划分为训练集和测试集
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=test_size, random_state=1)

    data = {}

    data["X_train"] = X_train
    data["X_test"] = X_test
    data["y_train"] = y_train
    data["y_test"] = y_test
    data["tokenizer"] = tokenizer
    data["int2label"] = {0: "negative", 1: "positive"}
    data["label2int"] = {"negative": 0, "positive": 1}

    return data

def load_20_newsgroup_data(num_words, sequence_length, test_size=0.25, oov_token=None):
    # 加载20个新闻组数据集
    # 打乱数据并移除每个文档的标题、签名块和引用块
    dataset = fetch_20newsgroups(subset="all", shuffle=True, remove=("headers", "footers", "quotes"))
    documents = dataset.data
    labels = dataset.target

    tokenizer = Tokenizer(num_words=num_words, oov_token=oov_token)
    tokenizer.fit_on_texts(documents)
    X = tokenizer.texts_to_sequences(documents)

    X, y = np.array(X), np.array(labels)

    # 用0填充序列
    X = pad_sequences(X, maxlen=sequence_length)

    # 将标签转换为独热编码
    y = to_categorical(y)

    # 将数据划分为训练集和测试集
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=test_size, random_state=1)

    data = {}

    data["X_train"] = X_train
    data["X_test"] = X_test
    data["y_train"] = y_train
    data["y_test"] = y_test
    data["tokenizer"] = tokenizer

    data["int2label"] = { i: label for i, label in enumerate(dataset.target_names) }
    data["label2int"] = { label: i for i, label in enumerate(dataset.target_names) }

    return data
```

## 情感分析脚本

### `sentiment_analysis.py`

```python
from tensorflow.keras.callbacks import TensorBoard
import os
from parameters import *
from utils import create_model, load_imdb_data

# 如果这些文件夹不存在，则创建它们
if not os.path.isdir("results"):
    os.mkdir("results")

if not os.path.isdir("logs"):
    os.mkdir("logs")

if not os.path.isdir("data"):
    os.mkdir("data")

# 数据集名称，IMDB电影评论数据集
dataset_name = "imdb"

# 根据parameters.py中的超参数获取唯一的模型名称
model_name = get_model_name(dataset_name)

# 加载数据
data = load_imdb_data(N_WORDS, SEQUENCE_LENGTH, TEST_SIZE,
                      oov_token=OOV_TOKEN)

model = create_model(data["tokenizer"].word_index, units=UNITS, n_layers=N_LAYERS,
                     cell=RNN_CELL, bidirectional=IS_BIDIRECTIONAL,
                     embedding_size=EMBEDDING_SIZE,
                     sequence_length=SEQUENCE_LENGTH, dropout=DROPOUT,
                     loss=LOSS, optimizer=OPTIMIZER, output_length=data["y_train"][0].shape[0])

model.summary()

tensorboard = TensorBoard(log_dir=os.path.join("logs", model_name))

history = model.fit(data["X_train"], data["y_train"],
                    batch_size=BATCH_SIZE,
                    epochs=EPOCHS,
                    validation_data=(data["X_test"], data["y_test"]),
                    callbacks=[tensorboard],
                    verbose=1)

model.save(os.path.join("results", model_name) + ".h5")
```

### `20_news_group_classification.py`

```python
from tensorflow.keras.callbacks import TensorBoard
import os
from parameters import *
from utils import create_model, load_20_newsgroup_data

# 如果这些文件夹不存在，则创建它们
if not os.path.isdir("results"):
    os.mkdir("results")

if not os.path.isdir("logs"):
    os.mkdir("logs")

if not os.path.isdir("data"):
    os.mkdir("data")

# 数据集名称，20个新闻组数据集
dataset_name = "20_news_group"

# 根据parameters.py中的超参数获取唯一的模型名称
model_name = get_model_name(dataset_name)

# 加载数据
data = load_20_newsgroup_data(N_WORDS, SEQUENCE_LENGTH, TEST_SIZE,
                              oov_token=OOV_TOKEN)

model = create_model(data["tokenizer"].word_index, units=UNITS, n_layers=N_LAYERS,
                     cell=RNN_CELL, bidirectional=IS_BIDIRECTIONAL,
                     embedding_size=EMBEDDING_SIZE,
                     sequence_length=SEQUENCE_LENGTH, dropout=DROPOUT,
                     loss=LOSS, optimizer=OPTIMIZER, output_length=data["y_train"][0].shape[0])

model.summary()

tensorboard = TensorBoard(log_dir=os.path.join("logs", model_name))

history = model.fit(data["X_train"], data["y_train"],
                    batch_size=BATCH_SIZE,
                    epochs=EPOCHS,
                    validation_data=(data["X_test"], data["y_test"]),
                    callbacks=[tensorboard],
                    verbose=1)

model.save(os.path.join("results", model_name) + ".h5")
```

### `test.py`

```python
from tensorflow.keras.preprocessing.sequence import pad_sequences
import numpy as np
from parameters import *
from utils import create_model, load_20_newsgroup_data, load_imdb_data
import pickle
import os

# 数据集名称，IMDB电影评论数据集
dataset_name = "imdb"

# 根据parameters.py中的超参数获取唯一的模型名称
model_name = get_model_name(dataset_name)

# data = load_20_newsgroup_data(N_WORDS, SEQUENCE_LENGTH, TEST_SIZE,
# oov_token=OOV_TOKEN)
data = load_imdb_data(N_WORDS, SEQUENCE_LENGTH, TEST_SIZE,
                      oov_token=OOV_TOKEN)

model = create_model(data["tokenizer"].word_index, units=UNITS, n_layers=N_LAYERS,
                     cell=RNN_CELL, bidirectional=IS_BIDIRECTIONAL,
                     embedding_size=EMBEDDING_SIZE,
                     sequence_length=SEQUENCE_LENGTH, dropout=DROPOUT,
                     loss=LOSS, optimizer=OPTIMIZER, output_length=data["y_train"][0].shape[0])

model.load_weights(os.path.join("results", f"{model_name}.h5"))

def get_predictions(text):
    sequence = data["tokenizer"].texts_to_sequences([text])
    # 填充序列
    sequence = pad_sequences(sequence, maxlen=SEQUENCE_LENGTH)
    # 获取预测结果
    prediction = model.predict(sequence)[0]
    print("输出向量:", prediction)
    return data["int2label"][np.argmax(prediction)]

while True:
    text = input("请输入你的文本: ")
    prediction = get_predictions(text)
    print("="*50)
    print("类别是:", prediction)
```



现在我们已经成功加载并清理了数据集，我们需要一种方法将这些字符转换为整数。虽然有很多 Keras 和 Scikit-Learn 的工具可以做到这一点，但我们将用 Python 手动实现。

由于 `vocab` 包含了我们数据集的所有唯一字符，我们可以创建两个字典，一个将每个字符映射到一个整数，另一个则相反：

```python
# 将字符转换为整数的字典
char2int = {c: i for i, c in enumerate(vocab)}

# 将整数转换为字符的字典
int2char = {i: c for i, c in enumerate(vocab)}
```

让我们将它们保存到文件中（以便在文本生成时检索）：

```python
# 保存这些字典以供后续生成使用
pickle.dump(char2int, open(f"{BASENAME}-char2int.pickle", "wb"))
pickle.dump(int2char, open(f"{BASENAME}-int2char.pickle", "wb"))
```

现在，让我们对数据集进行编码，换句话说，我们将每个字符转换为对应的整数：

```python
# 将所有文本转换为整数
encoded_text = np.array([char2int[c] for c in text])
```

由于我们希望代码能够扩展到更大的数据集，我们需要使用 `tf.data.API` 来高效地处理数据集。因此，让我们在这个 `encoded_text` 数组上创建一个 `tf.data.Dataset` 对象：

```python
# 构建 tf.data.Dataset 对象
char_dataset = tf.data.Dataset.from_tensor_slices(encoded_text)
```

太棒了，现在这个 `char_dataset` 对象包含了这个数据集的所有字符；让我们尝试打印前几个字符：

```python
# 打印前8个字符
for char in char_dataset.take(8):
    print(char.numpy(), int2char[char.numpy()])
```

这将取出前8个字符并打印它们及其整数表示：

```
38
27 p
29 r
26 o
21 j
16 e
14 c
```

很好，现在我们需要构建序列。如前所述，我们希望每个输入样本是一个长度为 `sequence_length` 的字符序列，而输出是下一个字符。幸运的是，我们可以使用 `tf.data.Dataset` 的 `batch()` 方法将字符组合在一起：

```python
# 通过批处理构建序列
sequences = char_dataset.batch(2*sequence_length + 1,
                               drop_remainder=True)

# 打印序列
for sequence in sequences.take(2):
    print(".join([int2char[i] for i in sequence.numpy()]))
```

你可能注意到，我使用了 `2*sequence_length + 1` 作为每个样本的大小，你很快就会明白为什么这样做。查看输出：

```
project gutenbergs alices adventures in wonderland by lewis carroll
this ebook is for the use of anyone anywhere at no cost and with
almost no restrictions whatsoever  you may  it give it away or
reuse it under the terms of the project gutenberg license included
with this ebook or online at wwwgutenbergorg
...
<SNIPPED>
```

你注意到我使用了之前构建的 `int2char` 字典将整数序列转换回了普通文本。

现在你知道了每个样本是如何表示的，让我们准备输入和目标。我们需要一种方法将单个样本（字符序列）转换为多个（输入，目标）样本。幸运的是，`flat_map()` 方法正是我们需要的；它接受一个回调函数，该函数遍历我们所有的数据样本：

```python
def split_sample(sample):
    # 示例：
    # sequence_length 是 10
    # sample 是 "python is a great pro" (长度为21)
    # ds 将等于 ('python is ', 'a')，编码为整数
    ds = tf.data.Dataset.from_tensors((sample[:sequence_length], sample[sequence_length]))
    for i in range(1, (len(sample)-1) // 2):
        # 第一个 (input_, target) 将是 ('ython is a', ' ')
        # 第二个 (input_, target) 将是 ('thon is a ', 'g')
        # 第三个 (input_, target) 将是 ('hon is a g', 'r')
        # 以此类推
        input_ = sample[i: i+sequence_length]
        target = sample[i+sequence_length]
        # 通过 concatenate() 方法将这些样本扩展到数据集中
        other_ds = tf.data.Dataset.from_tensors((input_, target))
        ds = ds.concatenate(other_ds)
    return ds
```

```python
# 准备输入和目标
dataset = sequences.flat_map(split_sample)
```

为了更好地理解上述代码的工作原理，让我们举个例子：假设我们有一个长度为10的序列（太小了，但便于解释），`sample` 参数是一个长度为21的字符序列（记住 `2*sequence_length+1`），编码为整数。为了方便起见，让我们假设它没有被编码，比如它是 "python is a great pro"。

现在我们要生成的第一个数据样本将是以下输入和目标的元组 `('python is ', 'a')`，第二个是 `('ython is a', ' ')`，第三个是 `('thon is a ', 'g')`，以此类推。我们对所有样本都这样做，最后，我们会发现训练样本的数量显著增加了。我们使用了 `ds.concatenate()` 方法将这些样本组合在一起。

构建好样本后，让我们对输入和标签（目标）进行[独热编码](https://en.wikipedia.org/wiki/One-hot)：

```python
def one_hot_samples(input_, target):
    # 对输入和目标进行独热编码
    # 示例：
    # 如果字符 'd' 被编码为 3 且 n_unique_chars = 5
    # 结果应该是向量：[0, 0, 0, 1, 0]，因为 'd' 是第4个字符
    return tf.one_hot(input_, n_unique_chars), tf.one_hot(target, n_unique_chars)

dataset = dataset.map(one_hot_samples)
```

我们使用了便捷的 `map()` 方法对数据集中的每个样本进行独热编码，`tf.one_hot()` 方法实现了我们的预期。让我们尝试打印前两个数据样本及其形状：

```python
# 打印前2个样本
for element in dataset.take(2):
    print("Input:", "".join([int2char[np.argmax(char_vector)] for char_vector in element[0].numpy()]))
    print("Target:", int2char[np.argmax(element[1].numpy())])
    print("Input shape:", element[0].shape)
    print("Target shape:", element[1].shape)
    print("="*50, "\n")
```

以下是第二个元素的输出：

```
Input: project gutenbergs alices adventures in wonderland by lewis carroll
本电子书仅供
目标：y
输入形状：(100, 39)
目标形状：(39,)
```

因此，每个输入元素的形状为（序列长度，词汇表大小），在本例中，有39个唯一字符，100是序列长度。输出的形状是一个经过独热编码的一维向量。

> **注意：** 如果你使用不同的数据集和/或使用其他字符过滤机制，你会看到不同的词汇表大小，每个问题都有其自身的领域。例如，我也曾用此方法生成Python代码，它有92个唯一字符，那是因为我应该允许一些Python代码所必需的标点符号。

最后，我们重复、打乱并批处理我们的数据集：

```python
# 重复、打乱并批处理数据集
ds = dataset.repeat().shuffle(1024).batch(BATCH_SIZE, drop_remainder=True)
```

我们将可选参数 `drop_remainder` 设置为 `True`，这样我们就可以消除那些大小小于 `BATCH_SIZE` 的剩余样本。

# 构建模型

现在让我们构建模型，它基本上有两个LSTM层，每个层有任意数量的128个LSTM单元。尝试用不同的模型架构进行实验，你可以自由发挥！

输出层是一个全连接层，有39个单元，每个神经元对应一个字符（每个字符出现的概率）。

```python
model = Sequential([
    LSTM(256, input_shape=(sequence_length, n_unique_chars), return_sequences=True),
    Dropout(0.3),
    LSTM(256),
    Dense(n_unique_chars, activation="softmax"),
])
```

我们这里使用 [Adam优化器](https://www.example.com)，我建议你尝试不同的优化器。

构建好模型后，让我们打印摘要并编译它：

```python
# 定义模型路径
model_weights_path = f"results/{BASENAME}-{sequence_length}.h5"

model.summary()
model.compile(loss="categorical_crossentropy", optimizer="adam", metrics=["accuracy"])
```

# 训练模型

现在让我们训练模型：

```python
# 如果结果文件夹不存在，则创建它
if not os.path.isdir("results"):
    os.mkdir("results")

# 训练模型
model.fit(ds, steps_per_epoch=(len(encoded_text) - sequence_length) // BATCH_SIZE, epochs=EPOCHS)
```

```python
# 保存模型
model.save(model_weights_path)
```

我们输入了之前准备好的Dataset对象，由于`model`对象不知道数据集中有多少样本，我们指定了`steps_per_epoch`参数，该参数设置为训练样本数除以批处理大小。

运行上述代码后，它应该开始训练，看起来会像这样：

```
Train for 6473 steps
...
<SNIPPED>
Epoch 29/30
6473/6473 [==============================] - 486s 75ms/step - loss: 0.8728 - accuracy: 0.7509
Epoch 30/30
2576/6473 [==========>.......................] - ETA: 4:56 - loss: 0.8063 - accuracy: 0.7678
```

这将花费几个小时，取决于你的硬件，尝试将`batch_size`增加到256以加快训练速度。

训练结束后，结果文件夹中应该会出现一个新文件，即训练好的模型权重。

### 生成新文本

有趣的部分来了，现在我们已经成功构建并训练了模型，我们如何生成新文本？

让我们导入必要的模块（如果你在单个notebook中，你不需要这样做）：

```python
import numpy as np
import pickle
import tqdm
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, LSTM, Dropout, Activation
import os
```

```python
sequence_length = 100

# 数据集文件路径
FILE_PATH = "data/wonderland.txt"
# FILE_PATH = "data/python_code.py"
BASENAME = os.path.basename(FILE_PATH)
```

我们需要一个示例文本来开始生成。这将取决于你的问题，你可以从训练数据中取句子，这样效果会更好，但我将尝试生成这本书的新章节：

```python
seed = "chapter xiii"
```

让我们加载之前在数据准备阶段保存的将每个整数映射到字符以及反向映射的字典：

```python
# 加载词汇字典
char2int = pickle.load(open(f"{BASENAME}-char2int.pickle", "rb"))
int2char = pickle.load(open(f"{BASENAME}-int2char.pickle", "rb"))
vocab_size = len(char2int)
```

再次构建模型：

```python
# 构建模型
model = Sequential([
    LSTM(256, input_shape=(sequence_length, vocab_size), return_sequences=True),
    Dropout(0.3),
    LSTM(256),
    Dense(vocab_size, activation="softmax"),
])
```

现在我们需要加载最优的模型权重集：

```python
# 加载最优权重
model.load_weights(f"results/{BASENAME}-{sequence_length}.h5")
```

让我们开始生成：

```python
s = seed
n_chars = 400

# 生成400个字符
generated = ""
for i in tqdm.tqdm(range(n_chars), "Generating text"):
    # 构建输入序列
    X = np.zeros((1, sequence_length, vocab_size))
    for t, char in enumerate(seed):
        X[0, (sequence_length - len(seed)) + t, char2int[char]] = 1

    # 预测下一个字符
    predicted = model.predict(X, verbose=0)[0]
```

```python
# 将向量转换为整数
next_index = np.argmax(predicted)
# 将整数转换为字符
next_char = int2char[next_index]
# 将字符添加到结果中
generated += next_char
# 移动种子文本和预测的字符
seed = seed[1:] + next_char
```

```python
print("Seed:", s)
print("Generated text:")
print(generated)
```

我们这里所做的就是从一个种子文本开始，构建输入序列，然后预测下一个字符。之后，我们通过移除第一个字符并添加最后预测的字符来移动输入序列。这给了我们一个略有变化的输入序列，其长度仍然等于我们的序列长度。

然后我们将这个更新后的输入序列输入模型以预测另一个字符。重复这个过程N次将生成一个包含N个字符的文本。

以下是一个有趣的生成文本：

```
Seed: chapter xiii
Generated Text:
ded of and alice as it go on and the court
well you wont you wouldn thing
there was not a long to growing anxiously any only a low every cant
go on a litter which was proves of any only here and the things and the mort
meding and the mort and alice was the things said to herself i cant remeran as
```



> if i can repeat eften to alice any of great offf its archive of and alice and a cancur as the mo

这显然是英语！但正如你可能注意到的，大多数句子都没有任何意义，这是由于许多原因。主要原因之一是数据集仅在非常少的样本上进行了训练。此外，模型架构并非最优，其他最先进的架构（如 [GPT-2](https://openai.com/blog/better-language-models/) 和 [BERT](https://arxiv.org/abs/1810.04805)）往往能显著超越这个模型。

不过请注意，这不仅限于英语文本，你可以使用任何类型的文本。事实上，一旦你有足够的代码行数，你甚至可以生成`Python`代码。

## 结论

很好，我们完成了。现在你知道如何：

- 在`TensorFlow`和`Keras`中构建`RNN`作为生成模型。
- 清理文本并使用 [tf.data API](https://www.tensorflow.org/api_docs/python/tf/data) 构建`TensorFlow`输入管道。
- 在文本序列上训练`LSTM`网络。
- 调整模型的性能。

为了进一步改进模型，你可以：

- 通过移除罕见字符来减小词汇表大小。
- 添加更多的`LSTM`和 [Dropout层](https://www.tensorflow.org/api_docs/python/tf/keras/layers/Dropout)，使用更多的`LSTM`单元，甚至添加 [双向层](https://www.tensorflow.org/api_docs/python/tf/keras/layers/Bidirectional)。
- 调整一些超参数，如批处理大小、优化器，甚至`sequence_length`，看看哪个效果最好。
- 训练更多的轮次。
- 使用更大的数据集。

## 源代码：

`train.py`

```python
import tensorflow as tf

import numpy as np

import os

import pickle

from tensorflow.keras.models import Sequential

from tensorflow.keras.layers import Dense, LSTM, Dropout

from tensorflow.keras.callbacks import ModelCheckpoint

from string import punctuation

sequence_length = 100

BATCH_SIZE = 128

EPOCHS = 3

# 数据集文件路径

FILE_PATH = "data/wonderland.txt"

# FILE_PATH = "data/python_code.py"

BASENAME = os.path.basename(FILE_PATH)

# 因为已经下载所以注释掉了

# import requests

# content = requests.get("http://www.gutenberg.org/cache/epub/11/pg11.txt").text

# open("data/wonderland.txt", "w", encoding="utf-8").write(content)

# 读取数据

text = open(FILE_PATH, encoding="utf-8").read()

# 移除大写字母，如果你也想要大写字母，请注释掉这段代码

text = text.lower()

# 移除标点符号

text = text.translate(str.maketrans("", "", punctuation))

# 打印一些统计信息

n_chars = len(text)

vocab = "".join(sorted(set(text)))

print("unique_chars:", vocab)
```

```python
n_unique_chars = len(vocab)

print("字符数量:", n_chars)

print("唯一字符数量:", n_unique_chars)
```

```python
# 将字符转换为整数的字典

char2int = {c: i for i, c in enumerate(vocab)}

# 将整数转换为字符的字典

int2char = {i: c for i, c in enumerate(vocab)}
```

```python
# 保存这些字典以供后续生成使用

pickle.dump(char2int, open(f"{BASENAME}-char2int.pickle", "wb"))

pickle.dump(int2char, open(f"{BASENAME}-int2char.pickle", "wb"))
```

```python
# 将所有文本转换为整数

encoded_text = np.array([char2int[c] for c in text])

# 构建 tf.data.Dataset 对象

char_dataset = tf.data.Dataset.from_tensor_slices(encoded_text)

# 打印前5个字符

for char in char_dataset.take(8):

    print(char.numpy(), int2char[char.numpy()])
```

```python
# 通过批处理构建序列

sequences = char_dataset.batch(2*sequence_length + 1, drop_remainder=True)
```

```python
# 打印序列

for sequence in sequences.take(2):

    print("".join([int2char[i] for i in sequence.numpy()]))
```

```python
def split_sample(sample):

    # 示例：

    # sequence_length 为 10

    # sample 为 "python is a great pro" (长度为21)

    # ds 将等于 ('python is ', 'a')，编码为整数

    ds = tf.data.Dataset.from_tensors((sample[:sequence_length], sample[sequence_length]))

    for i in range(1, (len(sample)-1) // 2):

        # 第一个 (input_, target) 将是 ('ython is a', ' ')

        # 第二个 (input_, target) 将是 ('thon is a ', 'g')

        # 第三个 (input_, target) 将是 ('hon is a g', 'r')

        # 依此类推

        input_ = sample[i: i+sequence_length]

        target = sample[i+sequence_length]

        # 通过 concatenate() 方法将这些样本扩展到数据集中

        other_ds = tf.data.Dataset.from_tensors((input_, target))

        ds = ds.concatenate(other_ds)

    return ds
```

```python
# 准备输入和目标

dataset = sequences.flat_map(split_sample)
```

```python
def one_hot_samples(input_, target):

    # 对输入和目标进行独热编码

    # 示例：

    # 如果字符 'd' 被编码为 3 且 n_unique_chars = 5

    # 结果应为向量：[0, 0, 0, 1, 0]，因为 'd' 是第4个字符

    return tf.one_hot(input_, n_unique_chars), tf.one_hot(target, n_unique_chars)
```

```python
dataset = dataset.map(one_hot_samples)

# 打印前2个样本

for element in dataset.take(2):

    print("输入: ", "".join([int2char[np.argmax(char_vector)] for char_vector in element[0].numpy()]))

    print("目标: ", int2char[np.argmax(element[1].numpy())])

    print("输入形状: ", element[0].shape)

    print("目标形状: ", element[1].shape)

    print("="*50, "\n")
```

```python
# 重复、打乱和批处理数据集

ds = dataset.repeat().shuffle(1024).batch(BATCH_SIZE, drop_remainder=True)
```

```python
# 构建模型

# model = Sequential([

# LSTM(128, input_shape=(sequence_length, n_unique_chars)),

# Dense(n_unique_chars, activation="softmax"),

# ])
```

```python
# 一个更好的模型（训练显然更慢）

model = Sequential([

    LSTM(256, input_shape=(sequence_length, n_unique_chars), return_sequences=True),

    Dropout(0.3),

    LSTM(256),

    Dense(n_unique_chars, activation="softmax"),

])
```

```python
model.load_weights(f"results/{BASENAME}-{sequence_length}.h5")
```

```python
model.summary()
```

```python
model.compile(loss="categorical_crossentropy", optimizer="adam", metrics=["accuracy"])
```

```python
if not os.path.isdir("results"):

    os.mkdir("results")
```

```python
# checkpoint = ModelCheckpoint("results/{}-{loss:.2f}.h5".format(BASENAME), verbose=1)
```

```python
# 训练模型

model.fit(ds, steps_per_epoch=(len(encoded_text) - sequence_length) // BATCH_SIZE,

          epochs=EPOCHS)

# 保存模型

model.save(f"results/{BASENAME}-{sequence_length}.h5")
```

## `generate.py`

```python
import numpy as np

import pickle

import tqdm

from tensorflow.keras.models import Sequential

from tensorflow.keras.layers import Dense, LSTM, Dropout, Activation

import os
```

```python
sequence_length = 100

# 数据集文件路径

FILE_PATH = "data/wonderland.txt"

# FILE_PATH = "data/python_code.py"

BASENAME = os.path.basename(FILE_PATH)
```

```python
# 加载词汇字典

char2int = pickle.load(open(f"{BASENAME}-char2int.pickle", "rb"))

int2char = pickle.load(open(f"{BASENAME}-int2char.pickle", "rb"))

sequence_length = 100

vocab_size = len(char2int)

# 构建模型

model = Sequential([

    LSTM(256, input_shape=(sequence_length, vocab_size), return_sequences=True),

    Dropout(0.3),

    LSTM(256),

    Dense(vocab_size, activation="softmax"),

])

# 加载最优权重

model.load_weights(f"results/{BASENAME}-{sequence_length}.h5")

# 指定用于生成的初始字符

seed = "alice is pretty"

s = seed

n_chars = 400

# 生成400个字符

generated = ""

for i in tqdm.tqdm(range(n_chars), "生成文本"):

    # 构建输入序列

    X = np.zeros((1, sequence_length, vocab_size))

    for t, char in enumerate(seed):

        X[0, (sequence_length - len(seed)) + t, char2int[char]] = 1

    # 预测下一个字符

    predicted = model.predict(X, verbose=0)[0]

    # 将向量转换为整数

    next_index = np.argmax(predicted)

    # 将整数转换为字符

    next_char = int2char[next_index]

    # 将字符添加到结果中

    generated += next_char

    # 移动种子和预测的字符

    seed = seed[1:] + next_char
```

```python
print("种子:", s)

print("生成的文本:")

print(generated)
```

# 第15章：使用Keras和TensorFlow在Python中构建垃圾邮件分类器

使用`Keras`和`TensorFlow`在`Python`中，通过`GloVe`嵌入向量和`RNN`/`LSTM`单元对电子邮件（垃圾邮件或非垃圾邮件）进行分类。

电子邮件垃圾邮件或垃圾邮件是未经请求、无法避免且重复发送的电子邮件消息。自20世纪90年代初以来，电子邮件垃圾邮件不断增长，到2014年，据估计它占发送的电子邮件消息的90%左右。

由于我们都面临垃圾邮件塞满收件箱的问题，在本教程中，我们将在[Keras](https://keras.io/)中构建一个模型，该模型可以区分垃圾邮件和合法邮件。

目录：

- 1. [安装和导入依赖项](#installing-and-importing-dependencies)
- 2. [加载数据集](#loading-the-dataset)
- 3. [准备数据集](#preparing-the-dataset)
- 4. [构建模型](#building-the-model)
- 5. [训练模型](#training-the-model)
- 6. [评估模型](#evaluating-the-model)

### 1. 安装和导入依赖项

我们首先需要安装一些依赖项：

```bash
pip3 install sklearn tqdm numpy tensorflow
```

现在打开一个交互式`shell`或`Jupyter notebook`并导入：

```python
import time

import pickle

import tensorflow as tf

gpus = tf.config.experimental.list_physical_devices('GPU')

if gpus:

    # 只使用我们需要的GPU内存，而不是分配所有GPU内存

    tf.config.experimental.set_memory_growth(gpus[0], enable=True)

import tqdm

import numpy as np

from tensorflow.keras.preprocessing.text import Tokenizer

from tensorflow.keras.preprocessing.sequence import pad_sequences

from tensorflow.keras.utils import to_categorical

from tensorflow.keras.callbacks import ModelCheckpoint, TensorBoard

from sklearn.model_selection import train_test_split
```



`from tensorflow.keras.layers import Embedding, LSTM, Dropout, Dense`

`from tensorflow.keras.models import Sequential`

`from tensorflow.keras.metrics import Recall, Precision`

让我们定义一些超参数：

```python
SEQUENCE_LENGTH = 100 # 所有序列的长度（每个样本的单词数）
EMBEDDING_SIZE = 100 # 使用100维的GloVe嵌入向量
TEST_SIZE = 0.25 # 测试集的比例
BATCH_SIZE = 64
EPOCHS = 10 # 训练轮数

label2int = {"ham": 0, "spam": 1}
int2label = {0: "ham", 1: "spam"}
```

如果您不确定这些参数的含义，请不要担心，我们将在构建模型时讨论它们。

### 2. 加载数据集

我们将使用的数据集是[SMS垃圾邮件收集数据集](https://www.kaggle.com/uciml/sms-spam-collection-dataset)，下载、解压并将其放入名为“data”的文件夹中，让我们定义加载它的函数：

```python
def load_data():
    """
    加载SMS垃圾邮件收集数据集
    """
    texts, labels = [], []
    with open("data/SMSSpamCollection") as f:
        for line in f:
            split = line.split()
            labels.append(split[0].strip())
            texts.append(' '.join(split[1:]).strip())
    return texts, labels
```

数据集位于单个文件中，每行对应一个数据样本，第一word是标签，其余部分是实际的电子邮件内容，这就是为什么我们取`split[0]`作为标签，`split[1:]`作为内容。

调用函数：

```python
# load the data
X, y = load_data()
```

### 3. 准备数据集

现在，我们需要一种方法来向量化文本语料库，即将每个文本转换为整数序列。你现在可能想知道为什么需要将文本转换为整数序列。嗯，记住我们要将文本输入到神经网络中，而神经网络只理解数字。更准确地说，是固定长度的整数序列。

但在我们做所有这些之前，我们需要清理这个语料库，比如移除标点符号、将所有字符转换为小写等等。幸运的是，Keras有一个内置的`Tokenizer`类，来自`tensorflow.keras.preprocessing.text`模块，它可以在几行代码内完成所有这些工作：

```python
# Text tokenization
# vectorizing text, turning each text into sequence of integers
tokenizer = Tokenizer()
tokenizer.fit_on_texts(X)

# lets dump it to a file, so we can use it in testing
pickle.dump(tokenizer, open("results/tokenizer.pickle", "wb"))

# convert to sequence of integers
X = tokenizer.texts_to_sequences(X)
```

让我们尝试打印第一个样本：

```python
In [4]: print(X[0])
```

```python
[49, 472, 4436, 843, 756, 659, 64, 8, 1328, 87, 123, 352, 1329, 148, 2996, 1330, 67, 58, 4437, 144]
```

一堆数字，每个整数对应词汇表中的一个单词，这正是神经网络所需要的。然而，样本的长度并不相同，我们需要一种方法来获得固定长度的序列。

因此，我们使用`tensorflow.keras.preprocessing.sequence`模块中的`pad_sequences()`函数，该函数在每个序列的开头用零填充：

```python
# convert to numpy arrays
X = np.array(X)
y = np.array(y)

# pad sequences at the beginning of each sequence with 0's
# for example if SEQUENCE_LENGTH=4:
# [[5, 3, 2], [5, 1, 2, 3], [3, 4]]
# will be transformed to:
# [[0, 5, 3, 2], [5, 1, 2, 3], [0, 0, 3, 4]]
X = pad_sequences(X, maxlen=SEQUENCE_LENGTH)
```

正如你可能记得的，我们将`SEQUENCE_LENGTH`设置为100，这样所有序列的长度都是100。让我们打印一下每个句子转换后的样子：

```python
In [6]: print(X[0])
```

```python
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 49, 471, 4435, 842, 755, 658, 64, 8, 1327, 88, 123, 351, 1328, 148, 2996, 1329, 67, 58, 4436, 144]
```

现在我们的标签也是文本，但我们将在这里采用不同的方法，因为标签只有"spam"和"ham"，我们需要对它们进行[独热编码](https://en.wikipedia.org/wiki/One-hot)：

```python
# One Hot encoding labels
# [spam, ham, spam, ham, ham] will be converted to:
# [1, 0, 1, 0, 1] and then to:
# [[0, 1], [1, 0], [0, 1], [1, 0], [0, 1]]
y = [ label2int[label] for label in y ]
y = to_categorical(y)
```

我们在这里使用了`keras.utils.to_categorical()`，它正如其名所示。让我们尝试打印标签的第一个样本：

```python
In [7]: print(y[0])
[1.0, 0.0]
```

这意味着第一个样本是ham。

接下来，让我们打乱并分割训练和测试数据：

```python
# split and shuffle
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=TEST_SIZE, random_state=7)

# print our data shapes
print("X_train.shape:", X_train.shape)
print("X_test.shape:", X_test.shape)
print("y_train.shape:", y_train.shape)
print("y_test.shape:", y_test.shape)
```

单元格输出：

```python
X_train.shape: (4180, 100)
X_test.shape: (1394, 100)
y_train.shape: (4180, 2)
y_test.shape: (1394, 2)
```

如你所见，我们总共有4180个训练样本和1494个验证样本。

### 4. 构建模型

现在我们准备好构建模型了，总体架构如下图所示：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_259_0.png)

第一层是一个预训练的[嵌入层](embedding layer)，它将每个单词映射到一个N维的实数向量（`EMBEDDING_SIZE`对应于这个向量的大小，在本例中为100）。两个意思相近的单词往往具有非常接近的向量。

第二层是带有[LSTM](LSTM)单元的循环神经网络。最后，输出层是2个神经元，分别对应"spam"或"ham"，并使用[softmax](softmax)激活函数。

让我们从编写一个加载预训练嵌入向量的函数开始：

```python
def get_embedding_vectors(tokenizer, dim=100):
    embedding_index = {}
    with open(f"data/glove.6B.{dim}d.txt", encoding='utf8') as f:
        for line in tqdm.tqdm(f, "Reading GloVe"):
            values = line.split()
            word = values[0]
            vectors = np.asarray(values[1:], dtype='float32')
            embedding_index[word] = vectors

    word_index = tokenizer.word_index
    embedding_matrix = np.zeros((len(word_index)+1, dim))
    for word, i in word_index.items():
        embedding_vector = embedding_index.get(word)
        if embedding_vector is not None:
            # words not found will be 0s
            embedding_matrix[i] = embedding_vector
    return embedding_matrix
```

注意：为了正确运行此函数，你需要下载GloVe，解压并放入"data"文件夹，我们将在这里使用100维的向量。

让我们定义构建模型的函数：

```python
def get_model(tokenizer, lstm_units):
    """
    Constructs the model,
    Embedding vectors => LSTM => 2 output Fully-Connected neurons with softmax activation
    """
    # get the GloVe embedding vectors
    embedding_matrix = get_embedding_vectors(tokenizer)
    model = Sequential()
    model.add(Embedding(len(tokenizer.word_index)+1,
                        EMBEDDING_SIZE,
                        weights=[embedding_matrix],
                        trainable=False,
                        input_length=SEQUENCE_LENGTH))
    model.add(LSTM(lstm_units, recurrent_dropout=0.2))
    model.add(Dropout(0.3))
    model.add(Dense(2, activation="softmax"))

    # compile as rmsprop optimizer
    # aswell as with recall metric
    model.compile(optimizer="rmsprop", loss="categorical_crossentropy",
                  metrics=["accuracy", keras_metrics.precision(),
                           keras_metrics.recall()])
    model.summary()
    return model
```

上面的函数构建了整个模型，我们将预训练的嵌入向量加载到`Embedding`层，并设置`trainable=False`，这将在训练过程中冻结嵌入权重。

在添加RNN层之后，我们添加了30%的dropout概率，这将在每次迭代中冻结前一层30%的神经元，这将帮助我们[减少过拟合](https://en.wikipedia.org/wiki/Overfitting)。

请注意，仅凭准确率不足以判断模型是否表现良好，这是因为此数据集不平衡，只有少数样本是垃圾邮件。因此，我们将使用[精确率和召回率](https://en.wikipedia.org/wiki/Precision_and_recall)指标。

让我们调用该函数：

```python
# constructs the model with 128 LSTM units
model = get_model(tokenizer=tokenizer, lstm_units=128)
```

### 5. 训练模型

我们快完成了，我们需要用刚刚加载的数据来训练这个模型：

```python
# initialize our ModelCheckpoint and TensorBoard callbacks
# model checkpoint for saving best weights
model_checkpoint = ModelCheckpoint("results/spam_classifier_{val_loss:.2f}.h5",
                    save_best_only=True,
                    verbose=1)

# for better visualization
tensorboard = TensorBoard(f"logs/spam_classifier_{time.time()}")

# train the model
model.fit(X_train, y_train, validation_data=(X_test, y_test),
          batch_size=BATCH_SIZE, epochs=EPOCHS,
          callbacks=[tensorboard, model_checkpoint],
          verbose=1)
```

训练已经开始：

| 层 (类型) | 输出形状 | 参数数量 |
|---|---|---|
| embedding_1 (Embedding) | (None, 100, 100) | 901300 |
| lstm_1 (LSTM) | (None, 128) | 117248 |
| dropout_1 (Dropout) | (None, 128) | 0 |
| dense_1 (Dense) | (None, 2) | 258 |

总参数: 1,018,806
可训练参数: 117,506
不可训练参数: 901,300

在4180个样本上训练，在1394个样本上验证

```python
Epoch 1/10
66/66 [==============================] - 86s 1s/step - loss: 0.2315 - accuracy: 0.8980 - precision: 0.8980 - recall: 0.8980 - val_loss: 0.1192 - val_accuracy: 0.9555 - val_precision: 0.9555 - val_recall: 0.9555
Epoch 00001: val_loss improved from inf to 0.11920, saving model to results\spam_classifier_0.12.h5
```

```python
Epoch 2/10
66/66 [==============================] - 87s 1s/step - loss: 0.0824 - accuracy: 0.9726 - precision: 0.9726 - recall: 0.9726 - val_loss: 0.0769 - val_accuracy: 0.9749 - val_precision: 0.9749 - val_recall: 0.9749
Epoch 00002: val_loss improved from 0.11920 to 0.07687, saving model to results\spam_classifier_0.08.h5
```

训练完成：

```python
Epoch 10/10
66/66 [==============================] - 89s 1s/step - loss: 0.0216 - accuracy: 0.9932 - precision: 0.9932 - recall: 0.9932 - val_loss: 0.0546 - val_accuracy: 0.9828 - val_precision: 0.9828 - val_recall: 0.9828
```



`val_accuracy: 0.9842 - val_precision: 0.9842 - val_recall: 0.9842`

`Epoch 00010`: `val_loss` 从 `0.06224` 改善至 `0.05463`，模型已保存至 `results\spam_classifier_0.05.h5`

### 6. 评估模型

让我们来评估我们的模型：

```python
# 获取损失和指标
result = model.evaluate(X_test, y_test)

# 提取这些值
loss = result[0]
accuracy = result[1]
precision = result[2]
recall = result[3]

print(f"[+] Accuracy: {accuracy*100:.2f}%")
print(f"[+] Precision: {precision*100:.2f}%")
print(f"[+] Recall: {recall*100:.2f}%")
```

输出：

```
1394/1394 [==============================] - 1s 569us/step
[+] Accuracy: 98.21%
[+] Precision: 99.16%
[+] Recall: 98.75%
```

以下是每个指标的含义：

- **准确率**：预测正确的百分比。
- **召回率**：正确预测的垃圾邮件百分比。
- **精确率**：被分类为垃圾邮件的邮件中，实际是垃圾邮件的百分比。

太棒了！让我们来测试一下：

```python
def get_predictions(text):
    sequence = tokenizer.texts_to_sequences([text])
    # 填充序列
    sequence = pad_sequences(sequence, maxlen=SEQUENCE_LENGTH)
    # 获取预测结果
    prediction = model.predict(sequence)[0]
    # 独热编码向量，使用 np.argmax 进行还原
    return int2label[np.argmax(prediction)]
```

让我们伪造一封垃圾邮件：

```python
text = "You won a prize of 1,000$, click here to claim!"
get_predictions(text)
```

输出：

```
spam
```

好的，让我们尝试一封正常的邮件：

```python
text = "Hi man, I was wondering if we can meet tomorrow."
print(get_predictions(text))
```

输出：

```
ham
```

太棒了！这种方法是当前最先进的技术，尝试调整训练和模型参数，看看你是否能改进它。

要查看训练过程中的各种指标，我们需要在命令行或终端中输入以下命令进入 `tensorboard`：

```
tensorboard --logdir="logs"
```

在浏览器中输入 `"localhost:6006"` 并查看各种指标，以下是我的结果：

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_266_0.png)

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_267_0.png)

![](img/ac767be95f1d27b40cc2e66cee3fd1f6_267_1.png)

最后，如果你想扩展你在机器学习方面的技能（即使你是初学者），我建议你学习 [机器学习](https://www.coursera.org/specializations/machine-learning-introduction) 和 [深度学习专项课程](https://www.coursera.org/specializations/deep-learning)。祝你好运！

## 源代码：

### utils.py

```python
import tqdm
import numpy as np
from tensorflow.keras.layers import Embedding, LSTM, Dropout, Dense
from tensorflow.keras.models import Sequential
from tensorflow.keras.metrics import Recall, Precision

SEQUENCE_LENGTH = 100 # 所有序列的长度（每个样本的单词数）
EMBEDDING_SIZE = 100 # 使用100维的GloVe嵌入向量
TEST_SIZE = 0.25 # 测试集的比例
BATCH_SIZE = 64
EPOCHS = 20 # 训练轮数

label2int = {"ham": 0, "spam": 1}
int2label = {0: "ham", 1: "spam"}

def get_embedding_vectors(tokenizer, dim=100):
    embedding_index = {}
    with open(f"data/glove.6B.{dim}d.txt", encoding='utf8') as f:
        for line in tqdm.tqdm(f, "Reading GloVe"):
            values = line.split()
            word = values[0]
            vectors = np.asarray(values[1:], dtype='float32')
            embedding_index[word] = vectors

    word_index = tokenizer.word_index
    # 我们加1是因为 Tokenizer() 从1开始
    embedding_matrix = np.zeros((len(word_index)+1, dim))
    for word, i in word_index.items():
        embedding_vector = embedding_index.get(word)
        if embedding_vector is not None:
            # 未找到的单词将为0
            embedding_matrix[i] = embedding_vector
    return embedding_matrix

def get_model(tokenizer, lstm_units):
    """
    构建模型，
    嵌入向量 => LSTM => 2个输出全连接神经元，使用softmax激活函数
    """
    # 获取GloVe嵌入向量
    embedding_matrix = get_embedding_vectors(tokenizer)
    model = Sequential()
    model.add(Embedding(len(tokenizer.word_index)+1,
                        EMBEDDING_SIZE,
                        weights=[embedding_matrix],
                        trainable=False,
                        input_length=SEQUENCE_LENGTH))
    model.add(LSTM(lstm_units, recurrent_dropout=0.2))
    model.add(Dropout(0.3))
    model.add(Dense(2, activation="softmax"))
    # 使用rmsprop优化器编译
    # 同时使用召回率指标
    model.compile(optimizer="rmsprop", loss="categorical_crossentropy",
                  metrics=["accuracy", Precision(), Recall()])
    model.summary()
    return model
```

### spam_classifier.py

```python
import tensorflow as tf
gpus = tf.config.experimental.list_physical_devices('GPU')
if gpus:
    # 只使用我们需要的GPU内存，而不是分配所有GPU内存
    tf.config.experimental.set_memory_growth(gpus[0], enable=True)

from tensorflow.keras.preprocessing.text import Tokenizer
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.utils import to_categorical
from tensorflow.keras.callbacks import ModelCheckpoint, TensorBoard
from sklearn.model_selection import train_test_split
import time
import numpy as np
import pickle
from utils import get_model, SEQUENCE_LENGTH, TEST_SIZE
from utils import BATCH_SIZE, EPOCHS, label2int

def load_data():
    """
    加载SMS垃圾邮件收集数据集
    """
    texts, labels = [], []
    with open("data/SMSSpamCollection") as f:
        for line in f:
            split = line.split()
            labels.append(split[0].strip())
            texts.append(' '.join(split[1:]).strip())
    return texts, labels

# 加载数据
X, y = load_data()

# 文本分词
# 将文本向量化，将每个文本转换为整数序列
tokenizer = Tokenizer()
tokenizer.fit_on_texts(X)
# 将其转储到文件中，以便在测试中使用
pickle.dump(tokenizer, open("results/tokenizer.pickle", "wb"))

# 转换为整数序列
X = tokenizer.texts_to_sequences(X)
print(X[0])

# 转换为numpy数组
X = np.array(X)
y = np.array(y)

# 在每个序列的开头用0填充序列
# 例如，如果 SEQUENCE_LENGTH=4：
# [[5, 3, 2], [5, 1, 2, 3], [3, 4]]
# 将被转换为：
# [[0, 5, 3, 2], [5, 1, 2, 3], [0, 0, 3, 4]]
X = pad_sequences(X, maxlen=SEQUENCE_LENGTH)
print(X[0])

# 独热编码标签
# [spam, ham, spam, ham, ham] 将被转换为：
# [1, 0, 1, 0, 1] 然后转换为：
# [[0, 1], [1, 0], [0, 1], [1, 0], [0, 1]]
y = [ label2int[label] for label in y ]
y = to_categorical(y)
print(y[0])

# 划分并打乱数据
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=TEST_SIZE, random_state=7)

# 打印我们的数据形状
print("X_train.shape:", X_train.shape)
print("X_test.shape:", X_test.shape)
print("y_train.shape:", y_train.shape)
print("y_test.shape:", y_test.shape)

# 使用128个LSTM单元构建模型
model = get_model(tokenizer=tokenizer, lstm_units=128)

# 初始化我们的ModelCheckpoint和TensorBoard回调
# 用于保存最佳权重的模型检查点
model_checkpoint = ModelCheckpoint("results/spam_classifier_{val_loss:.2f}.h5",
                                   save_best_only=True,
                                   verbose=1)
# 为了更好的可视化
tensorboard = TensorBoard(f"logs/spam_classifier_{time.time()}")

# 训练模型
model.fit(X_train, y_train, validation_data=(X_test, y_test),
          batch_size=BATCH_SIZE, epochs=EPOCHS,
          callbacks=[tensorboard, model_checkpoint],
          verbose=1)

# 获取损失和指标
result = model.evaluate(X_test, y_test)

# 提取这些值
loss = result[0]
accuracy = result[1]
precision = result[2]
recall = result[3]

print(f"[+] Accuracy: {accuracy*100:.2f}%")
print(f"[+] Precision: {precision*100:.2f}%")
print(f"[+] Recall: {recall*100:.2f}%")
```

### test.py

```python
import tensorflow as tf
gpus = tf.config.experimental.list_physical_devices('GPU')
if gpus:
    # 只使用我们需要的GPU内存，而不是分配所有GPU内存
    tf.config.experimental.set_memory_growth(gpus[0], enable=True)

from utils import get_model, int2label
from tensorflow.keras.preprocessing.sequence import pad_sequences
import pickle
import numpy as np

SEQUENCE_LENGTH = 100

# 获取分词器
tokenizer = pickle.load(open("results/tokenizer.pickle", "rb"))
model = get_model(tokenizer, 128)

# 更改为results文件夹中的模型名称
model.load_weights("results/spam_classifier_0.06.h5")

def get_predictions(text):
    sequence = tokenizer.texts_to_sequences([text])
    # 填充序列
    sequence = pad_sequences(sequence, maxlen=SEQUENCE_LENGTH)
    # 获取预测结果
    prediction = model.predict(sequence)[0]
    # 独热编码向量，使用 np.argmax 进行还原
    return int2label[np.argmax(prediction)]

while True:
    text = input("请输入邮件内容：")
    # 转换为序列
    print(get_predictions(text))
```

## 总结

本书献给那些每天花时间给我写信的读者。每天早晨，我都会收到各种各样的邮件——有些是请求，少数是抱怨，还有极少数只是简单地说声谢谢。所有这些邮件都激励并挑战着我这位作者——促使我不断改进我的书籍，也提升我自己。

谢谢！

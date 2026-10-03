
# 打印第一个问题中词元的词性标注

```python
# Print Part-of-speech tags for tokens in the first question
print("Here are the Part-of-speech tags for each token in the first question:")
for token in example_question_tokens:
    print(token.text, token.pos_, spacy.explain(token.pos_))
```

以下是第一个问题中每个词元的词性标注：

- `For`：`ADP`（介词）
- `the`：`DET`（限定词）
- `last`：`ADJ`（形容词）
- `8`：`NUM`（数词）
- `years`：`NOUN`（名词）
- `of`：`ADP`（介词）
- `his`：`PRON`（代词）
- `life`：`NOUN`（名词）
- `,`：`PUNCT`（标点符号）
- `Galileo`：`PROPN`（专有名词）
- `was`：`AUX`（助动词）
- `under`：`ADP`（介词）
- `house`：`NOUN`（名词）
- `arrest`：`NOUN`（名词）
- `for`：`ADP`（介词）
- `espousing`：`VERB`（动词）
- `this`：`DET`（限定词）
- `man`：`NOUN`（名词）
- `'s`：`PART`（小品词）
- `theory`：`NOUN`（名词）

第一个标记`For`被标记为介词（例如`in`、`to`、`during`）；第二个标记`the`是限定词（例如`a`、`an`、`the`）；第三个标记`last`是形容词，第四个标记`8`是数词；第五个标记`years`是名词；依此类推。

表 1-1 显示了所有可能的词性标签的完整列表，包括每个标签的描述和示例。⁷

### 表 1-1. 通用词性标签

| POS | 描述 | 示例 |
|---|---|---|
| `ADJ` | 形容词 | `Big`, `old`, `green`, `incomprehensible`, `first` |
| `ADP` | 介词 | `In`, `to`, `during` |
| `ADV` | 副词 | `Very`, `tomorrow`, `down`, `where`, `there` |
| `AUX` | 助动词 | `Is`, `has (done)`, `will (do)`, `should (do)` |
| `CONJ` | 连词 | `And`, `or`, `but` |
| `CCONJ` | 并列连词 | `And`, `or`, `but` |
| `DET` | 限定词 | `A`, `an`, `the` |
| `INTJ` | 感叹词 | `Psst`, `ouch`, `bravo`, `hello` |
| `NOUN` | 名词 | `Girl`, `cat`, `tree`, `air`, `beauty` |
| `NUM` | 数词 | `1`, `2017`, `one`, `seventy-seven`, `IV`, `MMXIV` |
| `PART` | 小品词 | `'s`, `not` |
| `PRON` | 代词 | `I`, `you`, `he`, `she`, `myself`, `themselves`, `somebody` |
| `PROPN` | 专有名词 | `Mary`, `John`, `London`, `NATO`, `HBO` |
| `PUNCT` | 标点符号 | `.`, `(`, `)`, `?` |
| `SCONJ` | 从属连词 | `If`, `while`, `that` |
| `SYM` | 符号 | `×`, `%`, `$`, `©`, `+`, `-`, `×`, `÷`, `=`, `:)` |
| `VERB` | 动词 | `Run`, `runs`, `running`, `eat`, `ate`, `eating` |
| `X` | 其他 | `Sfpksdpsxmsa` |
| `SPACE` | 空格 | |

现在我们已经使用分词器为每个句子创建了标记，并使用词性标注为每个标记添加了有意义的属性，让我们标记每个标记与句子中其他标记的关系。换句话说，让我们根据已生成的词性元数据，找出标记之间的内在结构。

⁷ 访问`spaCy`词性标注文档以获取更多信息。

## 依存句法分析

依存句法分析是寻找词元之间这些关系的过程。一旦完成这一步，我们就能使用依存句法分析图来可视化这些关系。

首先，让我们查看第一个问题中每个词元的依存句法分析标签：

```python
# Print Dependency Parsing tags for tokens in the first question
for token in example_question_tokens:
    print(token.text, token.dep_, spacy.explain(token.dep_))
```

- `For`：`prep`（介词修饰语）
- `the`：`det`（限定词）
- `last`：`amod`（形容词修饰语）
- `8`：`nummod`（数字修饰语）
- `years`：`pobj`（介词宾语）
- `of`：`prep`（介词修饰语）
- `his`：`poss`（所有格修饰语）
- `life`：`pobj`（介词宾语）
- `,`：`punct`（标点符号）
- `Galileo`：`nsubj`（名词性主语）
- `was`：`ROOT`（根节点）
- `under`：`prep`（介词修饰语）
- `house`：`compound`（复合词）
- `arrest`：`pobj`（介词宾语）
- `for`：`prep`（介词修饰语）
- `espousing`：`pcomp`（介词补足语）
- `this`：`det`（限定词）
- `man`：`poss`（所有格修饰语）
- `'s`：`case`（格标记）
- `theory`：`dobj`（直接宾语）

第一个词元`For`被标记为介词修饰语；第二个词元`the`是限定词；第三个词元`last`是形容词修饰语；第四个词元`8`是数字修饰语；第五个词元`years`是介词宾语；依此类推。

表 1-2 列出了所有可能的句法依存标签，包括每个标签的描述和示例。⁸

### 表 1-2. 通用依存标签

| 标签 | 描述 |
|---|---|
| `acl` | 名词的从句修饰语（形容词性从句） |
| `advcl` | 副词性从句修饰语 |
| `advmod` | 副词性修饰语 |
| `amod` | 形容词性修饰语 |
| `appos` | 同位语修饰语 |
| `aux` | 助动词 |
| `case` | 格标记 |
| `cc` | 并列连词 |
| `ccomp` | 从句补足语 |
| `clf` | 分类词 |
| `compound` | 复合词 |
| `conj` | 连词 |
| `cop` | 系动词 |
| `csubj` | 从句主语 |
| `dep` | 未指定的依存关系 |
| `det` | 限定词 |
| `discourse` | 话语成分 |
| `dislocated` | 移位成分 |
| `expl` | 虚指成分 |
| `fixed` | 固定多词表达式 |
| `flat` | 平坦多词表达式 |
| `goeswith` | 随附成分 |
| `iobj` | 间接宾语 |
| `list` | 列表 |
| `mark` | 标记 |
| `nmod` | 名词性修饰语 |
| `nsubj` | 名词性主语 |
| `nummod` | 数字修饰语 |
| `obj` | 宾语 |
| `obl` | 斜格名词 |
| `orphan` | 孤儿成分 |
| `parataxis` | 并列关系 |
| `punct` | 标点符号 |
| `reparandum` | 被覆盖的不流畅成分 |
| `root` | 根节点 |
| `vocative` | 呼语 |
| `xcomp` | 开放式从句补足语 |

⁸ 访问`spaCy`文档以获取更多信息。

这些标签有助于定义词元之间的关系；使用这些标签，我们可以理解构成句子的词元之间的关系结构。

依存句法分析难以解析，因此让我们使用`spaCy`内置的可视化工具来更好地理解词元之间的依存关系：

```python
# Visualize the dependency parse
from spacy import displacy

displacy.render(example_question_tokens, style='dep',
                 jupyter=True, options={'distance': 120})
```

图 1-2 显示了句子第一部分的解析结果。

![](img/bef2737432932b89d3973fb5f01f26fa_43_0.png)

注意介词短语中`For`和`years`的重要性——多个词元映射到这两个词。

图 1-3 显示了句子第二部分的解析结果。

![](img/bef2737432932b89d3973fb5f01f26fa_43_1.png)

词元`was`连接到名词性主语`Galileo`和两个介词短语：`under house arrest`和`for espousing this man's theory`。

这些图展示了某些词元如何被分组在一起，以及这些词元组如何相互关联。这是自然语言处理中的一个关键步骤。首先，机器将句子分解为词元。然后，它为每个词元分配元数据（例如，词性），接着根据它们之间的关系连接这些词元。

让我们继续讨论组块分析，这是另一种对相关词元进行分组的形式。

## 组块分析

让我们对句子`My parents live in New York City`进行组块分析：

```python
# Print tokens for example sentence without chunking
for token in nlp("My parents live in New York City."):
    print(token.text)
```

- `My`
- `parents`
- `live`
- `in`
- `New`
- `York`
- `City`
- `.`

组块分析将相关的词元组合成一个单一的词元。

通过组块分析，`spaCy`语言模型会将`My parents`和`New York City`识别为名词组块，就像人类解析句子时所做的那样：

```python
# Print chunks for example sentence
for chunk in nlp("My parents live in New York City.").noun_chunks:
    print(chunk.text)
```

- `My parents`
- `New York City`

通过将相关的词元组合成组块，机器处理句子会变得更容易。机器不再孤立地看待每个词元，而是认识到某些词元与其他词元相关，这是自然语言处理中必要的一步。

## 词形还原

现在，让我们更进一步，进行词形还原。如果你还记得，词形还原是将单词转换为其基本（或规范）形式的过程；例如，将`horses`转换为`horse`，`slept`转换为`sleep`，`biggest`转换为`big`。就像词性标注、依存句法分析和组块分析一样，词形还原有助于机器“处理”词元。通过词形还原，机器能够通过将一些词元转换为其最基本的形式来简化它们。

词干提取是一个相关概念，但更简单。词干提取将单词还原为词干，通常使用基于规则的方法。

词形还原是一个更复杂的过程，但通常会产生更好的结果；词干提取有时会产生无意义的输出（非单词）。事实上，`spaCy`甚至不支持词干提取；它只支持词形还原。

我们将创建一个`DataFrame`来并排存储和查看词元的原始版本和词形还原版本：

```python
# Print lemmatization for tokens in the first question
lemmatization = pd.DataFrame(data=[], \
    columns=["original","lemmatized"])
i = 0
for token in example_question_tokens:
    lemmatization.loc[i,"original"] = token.text
    lemmatization.loc[i,"lemmatized"] = token.lemma_
    i = i+1

lemmatization
```

| 索引 | 原始 | 词形还原 |
|---|---|---|
| 0 | `For` | `for` |
| 1 | `the` | `the` |
| 2 | `last` | `last` |
| 3 | `8` | `8` |
| 4 | `years` | `year` |
| 5 | `of` | `of` |
| 6 | `his` | `his` |
| 7 | `life` | `life` |
| 8 | `,` | `,` |
| 9 | `Galileo` | `Galileo` |
| 10 | `was` | `be` |
| 11 | `under` | `under` |
| 12 | `house` | `house` |
| 13 | `arrest` | `arrest` |
| 14 | `for` | `for` |
| 15 | `espousing` | `espouse` |
| 16 | `this` | `this` |
| 17 | `man` | `man` |
| 18 | `'s` | `'s` |
| 19 | `theory` | `theory` |

如你所见，像`years`、`was`和`espousing`这样的词被词形还原为其基本形式。其他词元已经是其基本形式，因此词形还原的输出与原始形式相同。词形还原在可能的情况下将词元简化为其最简单的形式，以简化机器解析句子的过程。

### 命名实体识别

将我们目前所做的所有工作——分词、词性标注、依存句法分析、组块分析和词形还原——结合起来，使得机器能够执行更复杂的自然语言处理任务成为可能。一个复杂自然语言处理任务的例子是*命名实体识别*（也称为`NER`），它解析自然语言中的显著实体，并为其分配适当的类别标签。例如，`NER`将人名标记为`Person`标签，将城市名标记为`Location`标签。

命名实体识别之所以可能，是因为机器能够使用我们之前介绍的自然语言处理任务生成的元数据进行文本分类。如果没有早期自然语言处理任务的元数据，机器将很难执行命名实体识别，因为它没有足够的特征来将人名分类为`Person`，将城市名分类为`Location`等。

命名实体识别是一项有价值的自然语言处理任务，因为许多组织需要处理大量的文档，而将显著实体标记为适当的类别标签这一简单行为是分析文本信息有意义的第一步，特别是对于信息检索任务（例如，尽快找到所需信息）。

这些文档包括合同、租约、房地产购买协议、财务报告、新闻文章等。在命名实体识别出现之前，人类必须手动标记此类实体（在许多公司，他们仍然这样做）。现在，命名实体识别提供了一种执行此任务的算法方法。

`spaCy`的命名实体识别模型能够标记许多类型的显著实体（“现实世界对象”）。表 1-3 显示了`spaCy`模型当前能够识别的实体类型集合。

### 表 1-3. `spaCy`命名实体识别实体类型

| 类型 | 描述 |
| :--- | :--- |
| `PERSON` | 人物，包括虚构人物 |
| `NORP` | 国籍或宗教或政治团体 |
| `FAC` | 建筑物、机场、高速公路、桥梁等 |
| `ORG` | 公司、机构、组织等 |
| `GPE` | 国家、城市、州 |
| `LOC` | 非`GPE`地点、山脉、水体 |
| `PRODUCT` | 物品、车辆、食品等（非服务） |

## 命名实体识别（NER）

| 类型 | 描述 |
| --- | --- |
| `EVENT` | 命名的飓风、战役、战争、体育赛事等。 |
| `WORK_OF_ART` | 书籍、歌曲等的标题。 |
| `LAW` | 被制定为法律的命名文件。 |
| `LANGUAGE` | 任何命名的语言。 |
| `DATE` | 绝对或相对的日期或时间段。 |
| `TIME` | 小于一天的时间。 |
| `PERCENT` | 百分比，包括`%`。 |
| `MONEY` | 货币价值，包括单位。 |
| `QUANTITY` | 度量，如重量或距离。 |
| `ORDINAL` | “第一”、“第二”等。 |
| `CARDINAL` | 不属于其他类型的数字。 |

需要特别注意的是，`NER`的核心是一个分类模型。它利用目标词元周围的上下文来预测该词元的实体类型。`NER`是一个统计模型，模型训练所用的数据语料库至关重要。为了获得更好的性能，企业中的模型开发者会在其特定的文档语料库上对基础`NER`模型进行微调，以实现优于基础`NER`模型的性能。

让我们尝试使用`spaCy`的`NER`模型。我们将对描述美国首任总统乔治·华盛顿的维基百科文章（截至 2021 年 3 月访问）的第一句话进行`NER`处理。这句话是：

> 乔治·华盛顿是一位美国政治领袖、军事将领、政治家和开国元勋，于 1789 年至 1797 年担任美国首任总统。

如你所见，这里有几个现实世界的对象需要识别，包括`乔治·华盛顿`和`美国`：

```python
# 打印 NER 结果
example_sentence = "George Washington was an American political leader, \n    military general, statesman, and Founding Father who served as the \n    first president of the United States from 1789 to 1797.\n"

print(example_sentence)

print("Text Start End Label")
doc = nlp(example_sentence)
for token in doc.ents:
    print(token.text, token.start_char, token.end_char, token.label_)
```

乔治·华盛顿是一位美国政治领袖、军事将领、政治家和开国元勋，于 1789 年至 1797 年担任美国首任总统。

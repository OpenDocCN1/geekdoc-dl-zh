
```
[(('and'), 2607),
(('of', 'the'), 1847),
(("'", 's'), 1737),
(('in', 'the'), 1120),
((';', 'the'), 908),
((';', 'and'), 853),
(('to', 'the'), 712),
((';', 'But'), 596),
((';', 'that'), 584),
((';', '"'), 557),
((';', 'as'), 523),
((';', 'T'), 461),
((';', 'he'), 446),
(('from', 'the'), 428),
((';', 'in'), 402),
(('of', 'his'), 371),
(('the', 'whale'), 369),
((';', 'The'), 369),
(('and', 'the'), 357),
((';', 'but'), 340)]
```

## 研讨会 2.3 移除不必要标点符号的N-gram统计

结果一般且不尽如人意。值得注意的是，*and*、*of the*、*'s* 和 *in the* 是整个 *Moby Dick* 文学作品中出现频率最高的前四个二元语法。之所以说一般，是因为这些二元语法是常见的英语用法，而简单句子中的原始二元语法统计需要通过以下方式移除所有标点符号：

1. 列出所有需要移除的标点符号。
2. 修改上述Python脚本，从令牌列表中移除这些标点符号。
3. 生成不带标点符号的 *Moby Dick* 前20个二元语法摘要。
4. 使用示例方法从 *Moby Dick*、*Adventures of Sherlock Holmes*、*Sense and Sensibility*、*Book of Genesis*、*Inaugural Address Corpus* 和 *Wall Street Journal* 生成（清理后的）二元语法统计。
5. 验证结果并评论发现的任何模式。
6. 尝试对三元语法（N=3）和四元语法（N=4）进行相同的分析，以寻找任何模式。

## 12.6 spaCy 在自然语言处理中的应用

### 12.6.1 什么是 spaCy？

SpaCy（spaCy 2024）是一个免费的开源库，用于高级自然语言处理，使用 Python 和 Cython 编程语言编写。

该库在 MIT 许可证下发布，由软件公司 Explosion 的创始人 Matthew Honnibal 博士和 Ines Montani 博士开发。

SpaCy 专为生产用途而设计，用于构建处理大量文本的自然语言处理应用程序（Altinok 2021；Srinivasa-Desikan 2018；Vasiliev 2020），这与侧重于教学和学习视角的 NLTK 不同。

它还为机器学习和深度学习工具提供工作流程管道，可以通过其名为 Thinc 的机器学习库与 PyTorch、MXNet 和 TensorFlow 等常见平台集成。spaCy 通过采用 Thinc 提供循环神经模型，例如用于自然语言处理实现的卷积神经网络（CNN），如依存句法分析（DP）、命名实体识别（NER）、词性标注和文本分类，以及其他高级自然语言处理应用，如自然语言理解（NLU）系统、信息检索（IR）系统、信息抽取（IE）系统和问答聊天机器人系统。

spaCy 系统架构如图 12.1 所示，其主要功能支持：

- 基于自然语言处理的统计模型，支持超过19种常用语言。
- 为超过60种国际语言实现分词工具。
- 自然语言处理管道组件包括 NER、词性标注、DP、文本分类和聊天机器人实现。
- 与 TensorFlow、PyTorch 等常见 Python 平台以及其他高级框架集成。
- 与最新的 Transformer 和 BERT 技术集成。
- 用户友好的模块化系统打包、评估和部署工具。

```bash
$ pip install -U pip setuptools wheel
$ pip install -U 'spacy[cuda113]'
$ python -m spacy download en_core_web_sm
```

图 12.2 spaCy 配置选择截图

## 12.7 如何安装 spaCy？

SpaCy 可以在 MacOS/OSX、MS Windows 和 Linux 平台上安装（spaCy 2024），与其他基于 Python 的开发工具（如 NLTK）类似。

spaCy.io 为用户提供一站式流程，以选择他们自己的 spaCy (1) 作为训练管道的语言，(2) 基于大型数据集和词汇数据库，为自然语言处理应用程序开发选择系统效率与准确性的最佳目标，以及 (3) 下载适当的 API 和模块，以在 CPU 和 GPU 硬件配置下最大化效率。图 12.2 显示了使用 CUDA 11.3 GPU 的基于 Windows 的 PIP 下载环境，以英语作为训练管道，目标是速度效率而非准确性。

## 12.8 使用 spaCy 进行分词

分词是自然语言处理中的一项操作。spaCy 提供了一个易于使用的方案，可以像 NLTK 一样将任何文本文档分词为句子，并进一步将句子分词为单词。

本节使用 *Adventures_Holmes.txt* 作为示例来演示 spaCy 中的分词。

### 步骤 1：导入 spaCy 模块

### 步骤 2：加载 spaCy 模块 "en_core_web_sm"

```python
import spacy
```

使用 `en_core_web_md-3.2.0` 包，这是一个针对当前平台 CPU 优化的英文处理管道，包含以下组件：`tok2vec`、`tagger`、`parser`、`senter`、`ner`、`attribute_ruler`、`lemmatizer`。

```python
nlp = spacy.load("en_core_web_sm")
```

### 步骤 3：打开并读取文本文件 "Adventures_Holmes.txt" 到文件处理器 "fholmes"

注意：由于文本文件已存在，跳过 try-except 模块以节省编程步骤。

```python
fholmes = open("Adventures_Holmes.txt", "r", encoding="utf-8")
```

### 步骤 4：读取《福尔摩斯探险集》

使用 `read()` 方法将整个文本文档读取为一个复杂的字符串对象 "holmes"。

```python
holmes = fholmes.read()
holmes
'\ufeffThe Adventures of Sherlock Holmes\n\nby Arthur Conan Doyle\n\nContents\n\nI. A Scandal in Bohemia\n II. The Red-Headed League\n III. A Case of Identity\n IV. The Boscombe Valley Mystery\n V. The Five Orange Pips\n VI. The Man with the Twisted Lip\n VII. The Adventure of the Blue Carbuncle\n VIII. The Adventure of the Speckled Band\n IX. The Adventure of the Engineer's Thumb\n X. The Adventure of the Noble Bachelor\n XI. The Adventure of the Beryl Coronet\n XII. The Adventure of the Copper Beeches\n\n\n\nI. A SCANDAL IN BOHEMIA\n\n\nI.\n\nTo Sherlock Holmes she is always _the_ woman. I have seldom heard him\nmention her under any other name. In his eyes she eclipses and\npredominates the whole of her sex. It was not that he felt any emotion\nakin to love for Irene Adler. All emotions, and that one particularly,\nwere abhorrent to his cold, precise but admirably balanced mind. He\nwas, I take it, the most perfect reasoning and observing machine that\nthe world has seen, but as a lover he would have placed himself in a\nfalse position. ...'
```

### 步骤 5：替换所有换行符

将所有换行符 `"\n"` 替换为空格字符。

```python
holmes = holmes.replace("\n", " ")
```

### 步骤 6：简单计数

查看《福尔摩斯探险集》中的总字符数，并检查结果文档。

```python
len(holmes)
580632
```

```python
holmes
'\ufeffThe Adventures of Sherlock Holmes by Arthur Conan Doyle Contents I. A Scandal in Bohemia II. The Red-Headed League III. A Case of Identity IV. The Boscombe Valley Mystery V. The Five Orange Pips VI. The Man with the Twisted Lip VII. The Adventure of the Blue Carbuncle VIII. The Adventure of the Speckled Band IX. The Adventure of the Engineer's Thumb X. The Adventure of the Noble Bachelor XI. The Adventure of the Beryl Coronet XII. The Adventure of the Copper Beeches I. A SCANDAL IN BOHEMIA I. To Sherlock Holmes she is always _the_ woman. I have seldom heard him mention her under any other name. In his eyes she eclipses and predominates the whole of her sex. It was not that he felt any emotion akin to love for Irene Adler. All emotions, and that one particularly, were abhorrent to his cold, precise but admirably balanced mind. He was, I take it, the most perfect reasoning and observing machine that the world has seen, but as a lover he would have placed himself in a false position. ...'
```

### 步骤 7：调用 spaCy 中的 nlp() 方法

SpaCy 的 `nlp()` 方法是一个重要的文本处理管道，用于初始化 `nlp` 对象（本例中为英文），以进行 NLP 处理，例如分词。它会将任何文本字符串对象转换为 NLP 对象。

研究 `nlp()` 的文档字符串以了解其工作原理。

```python
nlp?
Signature:
nlp(
    text: Union[str, spacy.tokens.doc.Doc],
    *,
    disable: Iterable[str] = [],
    component_cfg: Optional[Dict[str, Dict[str, Any]]] = None,
) -> spacy.tokens.doc.Doc
Type: English
String form: <spacy.lang.en.English object at 0x000001A70F4CCDD0>
File: d:\anaconda3\envs\py311nlp\lib\site-packages\spacy\lang\en\__init__.py
Docstring: <no docstring>
Class docstring:
A text-processing pipeline. Usually you'll load this once per process,
and pass the instance around your application.
...
```

```python
holmes_doc = nlp(holmes)
```

```python
holmes_doc
```

The Adventures of Sherlock Holmes by Arthur Conan Doyle Contents I. A Scandal in Bohemia II. The Red-Headed League III. A Case of Identity IV. The Boscombe Valley Mystery V. The Five Orange Pips VI. The Man with the Twisted Lip VII. The Adventure of the Blue Carbuncle VIII. The Adventure of the Speckled Band IX. The Adventure of the Engineer's Thumb X. The Adventure of the Noble Bachelor XI. The Adventure of the Beryl Coronet XII. The Adventure of the Copper Beeches I. A SCANDAL IN BOHEMIA I. To Sherlock Holmes she is always _the_ woman. I have seldom heard him mention her under any other name. In his eyes she eclipses and predominates the whole of her sex. It was not that he felt any emotion akin to love for Irene Adler. All emotions, and that one particularly, were abhorrent to his cold, precise but admirably balanced mind. He was, I take it, the most perfect reasoning and observing machine that the world has seen, but as a lover he would have placed himself in a false position. He never spoke of the softer passions, save with a gibe and a sneer. They were admirable things for the observer—excellent for drawing the veil from men's motives and actions. But for the trained reasoner to admit such intrusions into his own delicate and finely adjusted temperament was to introduce a distracting factor which might throw a doubt upon all his mental results. Grit in a sensitive instrument, or a crack in one of his own high-power lenses, would not be more disturbing than a strong emotion in a nature such as his. And yet there was but one woman to him, and that woman was the late Irene Adler, of dubious and questionable memory.

...

### 步骤 8：将文本文档转换为句子对象

SpaCy 非常适合用于文本文档分词，可以将文本文档对象转换为 (1) 句子对象和 (2) 词元。

本示例使用 *for-in* 语句将整个福尔摩斯文档转换为 `holmes_sentences`。

```python
holmes_sentences = [sentence.text for sentence in holmes_doc.sents]
holmes_sentences
```

['\ufeffThe Adventures of Sherlock Holmes by Arthur Conan Doyle Contents I. A Scandal in Bohemia II. ',

 'The Red-Headed League III. ',

 'A Case of Identity IV. ',

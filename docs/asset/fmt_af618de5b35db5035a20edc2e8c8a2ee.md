
# 创建数据集仓库

首先，我们使用 `huggingface-cli` 命令创建两个数据集仓库，一个用于训练集，一个用于验证集：

```bash
$ huggingface-cli repo create --type dataset --organization transformersbook codeparrot-train
$ huggingface-cli repo create --type dataset --organization transformersbook codeparrot-valid
```

这里我们指定了仓库应该是数据集（与用于存储权重的模型仓库相反），以及我们希望存储仓库的组织。如果你在个人账户下运行此代码，可以省略 `--organization` 标志。接下来，我们需要将这些空仓库克隆到本地机器，将 JSON 文件复制到其中，并将更改推送到 Hub。我们将从我们拥有的 184 个文件中取出最后一个压缩的 JSON 文件作为验证文件（即大约占我们数据集的 0.5%）。执行以下命令将仓库从 Hub 克隆到你的本地机器：

```bash
$ git clone https://huggingface.co/datasets/transformersbook/codeparrot-train
$ git clone https://huggingface.co/datasets/transformersbook/codeparrot-valid
```

接下来，复制除最后一个 GitHub 文件外的所有文件作为训练集：

```bash
$ cd codeparrot-train
$ cp ../codeparrot/*.json.gz .
$ rm ./file-000000000183.json.gz
```

然后提交文件并将其推送到 Hub：

```bash
$ git add .
$ git commit -m "Adding dataset files"
$ git push
```

现在，对验证集重复此过程：

```bash
$ cd ../codeparrot-valid
$ cp ../codeparrot/file-000000000183.json.gz .
$ mv ./file-000000000183.json.gz ./file-000000000183_validation.json.gz
$ git add .
$ git commit -m "Adding dataset files"
$ git push
```

`git add .` 步骤可能需要几分钟，因为需要计算所有文件的哈希值。上传所有文件也需要一点时间。然而，由于这将使我们能够在本章后面使用流式传输，因此这不是浪费时间，并且此步骤将使我们在其余实验中显著加快速度。请注意，我们在验证文件名中添加了 `_validation` 后缀。这将使我们能够在以后将其作为验证集划分加载。

就是这样！我们的两个数据集划分以及完整数据集现在已在 Hugging Face Hub 上上线，可通过以下 URL 访问：

- https://huggingface.co/datasets/transformersbook/codeparrot
- https://huggingface.co/datasets/transformersbook/codeparrot-train
- https://huggingface.co/datasets/transformersbook/codeparrot-valid

> ### 注意
>
> 添加解释数据集如何创建并提供尽可能多有用信息的 README 卡片是一个好习惯。文档完善的数据集更有可能对其他人以及你未来的自己有用。你可以阅读 🤗 Datasets README 指南，了解如何编写良好的数据集文档的详细描述。你也可以稍后使用 Web 编辑器直接在 Hub 上修改你的 README 卡片。

# 构建分词器

既然我们已经收集并加载了大型数据集，接下来让我们看看如何高效地处理数据以供模型使用。在前面的章节中，我们使用了随模型附带的分词器。这是合理的，因为这些模型是使用通过分词器中定义的特定预处理流程处理的数据进行预训练的。使用预训练模型时，重要的是坚持与预训练时相同的预处理设计选择。否则，模型可能会接收到分布外模式或未知词元。

然而，当我们训练新模型时，使用为其他数据集准备的分词器可能不是最优的。以下是使用现有分词器时可能遇到的几类问题示例：

- T5分词器是在我们之前遇到的C4语料库上训练的，但创建它时使用了广泛的停用词过滤步骤。因此，T5分词器从未见过像“sex”这样的常见英语单词。
- CamemBERT分词器也是在非常大的文本语料库上训练的，但仅包含法语文本（OSCAR语料库的法语子集）。因此，它不知道像“being”这样的常见英语单词。

我们可以在实践中轻松测试每个分词器的这些特性：

```python
from transformers import AutoTokenizer

def tok_list(tokenizer, string):
    input_ids = tokenizer(string, add_special_tokens=False)["input_ids"]
    return [tokenizer.decode(tok) for tok in input_ids]

tokenizer_T5 = AutoTokenizer.from_pretrained("t5-base")
tokenizer_camembert = AutoTokenizer.from_pretrained("camembert-base")
```

```python
print(f"T5 tokens for "sex": {tok_list(tokenizer_T5,"sex")}")
print(f"CamemBERT tokens for "being": {tok_list(tokenizer_camembert,"being")}")
```

```
T5 tokens for "sex": [', 's', 'ex']
CamemBERT tokens for "being": ['be', 'ing']
```

在许多情况下，将如此短且常见的单词拆分为子部分将是低效的，因为这会增加模型的输入序列长度（其上下文有限）。因此，重要的是要了解用于训练分词器的数据集的领域和预处理。分词器和模型可能会从数据集中编码偏差，这会影响模型的下游行为。为了为我们的数据集创建一个最优的分词器，我们需要自己训练一个。让我们看看如何做到这一点。

> 注意
> 训练模型涉及从一组给定的权重开始，并使用来自设计目标上误差信号的反向传播来最小化模型的损失，并找到一组最优权重以使模型执行由训练目标定义的任务。另一方面，训练分词器*不*涉及反向传播或权重。它是一种创建从文本字符串到整数列表的最优映射的方法，该整数列表可被模型摄取。在当今的分词器中，最优的字符串到整数转换涉及一个词汇表，该词汇表由一组原子字符串列表和一个关联的方法组成，用于将文本字符串转换、规范化、切割或映射到该词汇表中的索引列表。然后，这个索引列表就是我们神经网络的输入。

## 分词器模型

正如你在第4章所看到的，分词器是一个由四个步骤组成的处理流程：规范化、预分词、分词器模型和后处理。分词器流程中可以在数据上训练的部分是分词器模型。正如我们在第2章讨论的，有几种子词分词算法可以使用，例如BPE、WordPiece和Unigram。

BPE从一组基本单元（单个字符）列表开始，通过逐步创建由最频繁共同出现的基本单元合并而成的新词元并将其添加到词汇表中，从而创建词汇表。这个过程会重复进行，直到达到预定义的词汇表大小。

Unigram从另一端开始，通过用语料库中的所有单词和潜在子词初始化其基础词汇表。然后，它逐步移除或拆分不太有用的词元，以获得越来越小的词汇表，直到达到目标词汇表大小。WordPiece是Unigram的前身，其官方实现从未被Google开源。

这些不同算法对下游性能的影响因任务而异，总体上很难确定一种算法是否明显优于其他算法。BPE和Unigram在大多数情况下都有合理的性能，但让我们看看评估时需要考虑的一些方面。

## 衡量分词器性能

分词器的最优性和性能在实践中很难衡量。一些可能的指标包括：

- *子词繁殖率*，计算每个分词单词产生的平均子词数
- *连续词比例*，指语料库中被拆分为至少两个子词元的分词单词的比例
- *覆盖指标*，如分词语料库中未知单词或很少使用的词元的比例

此外，通常还会估计对拼写错误或噪声的鲁棒性，以及模型在此类域外样本上的性能，因为这在很大程度上取决于分词过程。

这些度量提供了关于分词器性能的不同视角，但它们往往忽略了分词器与模型的交互。例如，通过将所有可能的单词包含在词汇表中可以最小化子词繁殖率，但这将为模型产生一个非常大的词汇表。

最终，各种分词方法的性能通常最好通过使用模型的下游性能作为最终指标来估计。例如，早期BPE方法的良好性能通过展示使用这些分词器和词汇表训练的模型在机器翻译任务上的性能优于基于字符或单词的分词而得到证明。

让我们看看如何构建一个针对Python代码优化的分词器。

## 用于Python的分词器

我们需要一个针对我们用例的自定义分词器：对Python代码进行分词。对于编程语言，预分词的问题值得讨论。如果我们按空格分割并移除它们，我们将失去所有缩进信息，这在Python中对于程序的语义很重要（想想while循环或if-then-else语句）。另一方面，换行符没有意义，可以添加或移除而不影响语义。同样，按标点符号（如下划线）分割，下划线用于将几个子部分组合成一个变量名，可能不如在自然语言中那么有意义。因此，使用自然语言预分词器对代码进行分词可能不是最优的。

让我们看看Hub上提供的集合中是否有任何分词器可能对我们有用。我们想要一个保留空格的分词器，因此一个好的候选者可能是像GPT-2那样的字节级分词器。让我们加载这个分词器并探索其分词特性：

```python
from transformers import AutoTokenizer

python_code = r"""def say_hello():
    print("Hello, World!")
### Print it
say_hello()
"""

tokenizer = AutoTokenizer.from_pretrained("gpt2")
print(tokenizer(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'Ġ', 'Ġ', 'Ġ', 'Ġprint', '("',
'Hello', ',', 'ĠWorld', '!"', ')', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 'say', '_',
'hello', '()', 'Ġ']
```

> 注意
> Python有一个内置的`tokenize`模块，可以将Python代码字符串拆分为有意义的单元（代码操作、注释、缩进和去缩进等）。使用这种方法的一个问题是，这个预分词器是基于Python的，因此通常相当慢，并且受Python全局解释器锁（GIL）的限制。另一方面，🤗 Transformers库中的大多数分词器由🤗 Tokenizers库提供，并使用Rust编码。Rust分词器在训练和使用上快了几个数量级，因此考虑到我们语料库的大小，我们可能希望使用它们。

这是一个相当奇怪的输出，所以让我们尝试通过运行分词器流程的各个子模块来理解这里发生了什么。首先，让我们看看这个分词器中应用了什么规范化：

```python
print(tokenizer.backend_tokenizer.normalizer)
```

```
None
```

正如我们所看到的，GPT-2分词器不使用任何规范化。它直接处理原始Unicode输入，没有任何规范化步骤。现在让我们看看预分词：

```python
print(tokenizer.backend_tokenizer.pre_tokenizer.pre_tokenize_str(python_code))
```

```
[('def', (0, 3)), ('Ġsay', (3, 7)), ('_', (7, 8)), ('hello', (8, 13)), ('():', (13, 16)), ('ĠĠĠĠ', (16, 20)), ('Ġprint', (20, 26)), ('("', (26, 28)), ('Hello', (28, 33)), (',', (33, 34)), ('ĠWorld', (34, 40)), ('!")', (40, 43)), ('Ġ#', (43, 45)), ('ĠPrint', (45, 51)), ('Ġit', (51, 54)), ('ĠÇ', (54, 55)), ('ĠÇ', (55, 56)), ('say', (56, 59)), ('_', (59, 60)), ('hello', (60, 65)), ('()', (65, 67)), ('ĠÇ', (67, 68))]
```

所有这些Ġ符号是什么，伴随词元的数字是什么？让我们解释这两者，看看我们是否能更好地理解这个分词器是如何工作的。

让我们从数字开始。🤗 Tokenizers有一个非常有用的功能，用于在字符串和词元之间切换，称为*偏移跟踪*。输入字符串上的所有操作都被跟踪，以便可以知道

## 字节级分词

分词后，每个标记对应输入字符串的哪个部分。这些数字仅表示每个标记在原始字符串中的位置；例如，第一行中的单词“hello”对应原始字符串中的第8到13个字符。如果在规范化步骤中移除了某些字符，我们仍然能够将每个标记与原始字符串中的相应部分关联起来。

分文本的另一个奇特之处是那些看起来奇怪的字符，如 Ċ 和 Ġ。*字节级*意味着这个分词器处理的是字节而非Unicode字符。每个Unicode字符由1到4个字节组成，具体取决于字符。字节的好处在于，虽然Unicode字母表中有143,859个字符，但字节字母表中只有256个元素，你可以将每个Unicode字符表示为这些字节的序列。如果我们处理字节，就可以将UTF-8世界中组成的所有字符串表示为这个256值字母表中的更长字符串。也就是说，我们可以使用一个仅包含256个词的字母表来构建模型，并能够处理任何Unicode字符串。让我们看看一些字符的字节表示是什么样的：

```python
a, e = u"a", u"€"
byte = ord(a.encode("utf-8"))
print(f'{a} is encoded as {a.encode("utf-8")} with a single byte: {byte}')
byte = [ord(chr(i)) for i in e.encode("utf-8")]
print(f'{e} is encoded as {e.encode("utf-8")} with three bytes: {byte}')
```

```
a is encoded as b'a' with a single byte: 97
€ is encoded as b'\xe2\x82\xac' with three bytes: [226, 130, 172]
```

此时你可能会想：为什么要在字节级别上工作？回想一下我们在第2章中关于字符标记和词标记之间权衡的讨论。我们可以决定从143,859个Unicode字符构建词汇表，但我们也希望将词——即Unicode字符的组合——包含在词汇表中，因此这个（已经非常大的）大小只是词汇表总大小的下限。这将使我们模型的嵌入层非常大，因为它为每个词汇表标记包含一个向量。

另一方面，如果我们只使用256个字节值作为词汇表，输入序列将被分割成许多小片段（每个字节构成Unicode字符），因此我们的模型将不得不处理长输入，并花费大量计算能力从单独的字节重建Unicode字符，然后再从这些字符重建词。关于这种开销的详细研究，请参阅伴随ByT5模型发布的论文。⁶

一个折中方案是通过扩展256个词的词汇表，加入最常见的字节组合，来构建一个中等大小的词汇表。这就是BPE算法采用的方法。其思想是通过迭代合并词汇表中最频繁共现的标记对，逐步构建一个预定义大小的词汇表。例如，如果t和h经常一起出现，就像在英语中那样，我们将添加一个标记th到词汇表中来建模这对标记，而不是将它们分开。t和h标记保留在词汇表中，用于标记它们不一起出现的情况。从基本单元的基础词汇表开始，我们就可以有效地建模任何字符串。

### 警告

注意不要混淆“字节对编码”中的“字节”和“字节级”中的“字节”。字节对编码这个名称来源于Philip Gage在1994年提出的一种数据压缩技术，最初是在字节上操作的。⁷ 与这个名字可能暗示的不同，NLP中的标准BPE算法通常在Unicode字符串上操作，而不是字节（尽管有一种新型的BPE专门在字节上操作，称为*字节级BPE*）。因此，如果我们以字节形式读取Unicode字符串，就可以重用一个简单的BPE子词分割算法。

在NLP中使用典型的BPE算法时，只有一个问题。这些算法设计用于处理干净的Unicode字符串作为输入，而不是字节，并且期望输入中是常规的ASCII字符，没有空格或控制字符。但在对应前256个字节的Unicode字符中，有许多控制字符（换行符、制表符、转义符、换行符和其他不可打印字符）。为了克服这个问题，GPT-2分词器首先将所有256个输入字节映射到标准BPE算法可以轻松处理的Unicode字符串——也就是说，我们将我们的256个基本值映射到所有对应标准可打印Unicode字符的Unicode字符串。

这些Unicode字符是用1个字节还是更多字节编码并不重要；重要的是我们最终有256个单一值，构成我们的基础词汇表，并且这256个值能被我们的BPE算法正确处理。让我们看一些使用GPT-2分词器的映射示例。我们可以按如下方式访问整个映射：

```python
from transformers.models.gpt2.tokenization_gpt2 import bytes_to_unicode

byte_to_unicode_map = bytes_to_unicode()
unicode_to_byte_map = dict((v, k) for k, v in byte_to_unicode_map.items())
```

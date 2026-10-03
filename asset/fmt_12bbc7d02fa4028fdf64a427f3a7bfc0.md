
# 生成配置文件

我们将要用于训练的输出文件路径为`config_file_path_output = cwd + "/data/ag_dataset/textcat/config_final.cfg"`。

执行以下命令生成配置文件：

```
python -m spacy init config "$config_file_path_output" --lang en \
--pipeline textcat_multilabel --optimize efficiency --gpu --force
```

如果成功，你应该会看到类似示例3-3的消息。我们将此模型配置为多标签文本分类模型，针对效率进行了优化，利用GPU，并使用RoBERTa transformer模型作为其基础模型。

## 示例3-3. spaCy textcat配置

```
[i] Generated config template specific for your use case
- Language: en
- Pipeline: textcat_multilabel
- Optimize for: efficiency
- Hardware: GPU
- Transformer: roberta-base
[+] Auto-filled config with all values
[+] Saved config
```

让我们首先使用Prodigy标注来训练文本分类模型。正如我们在NER训练过程中之前所做的那样，我们将使用spaCy中的`train`命令（图3-15）：⁹

![](img/bef2737432932b89d3973fb5f01f26fa_106_0.png)

## 图3-15. spaCy train命令

```
# Train model on text classification annotations
# Few Labels from Prodigy
import spacy
annots_path = "data/ag_dataset/textcat/annotations/binary/"
output_path = cwd + "/models/ag_dataset/textcat/few_labels"
train_path = cwd + annots_path + "train_few_labels"
dev_path = cwd + annots_path + "eval"
```

然后通过单独的命令启动脚本：

```
python -m spacy train "$config_file_path_output" \
--output "$output_path" --paths.train "$train_path" \
--paths.dev "$dev_path" --gpu-id 0 --training.max_epochs 30 --verbose
```

示例3-4展示了训练过程的结果。

## 示例3-4. spaCy文本分类模型：Prodigy标注

```
==================== Initializing pipeline ====================
Set up nlp object from config
Loading corpus from path: /content/drive/My Drive/Applied_NLP-
Loading corpus from path: /content/drive/My Drive/Applied_NLP-
Pipeline: ['transformer', 'textcat_multilabel']
Created vocabulary
Finished initializing nlp object
Initialized pipeline components: ['transformer', 'textcat_mult
✓ Initialized pipeline

==================== Training pipeline ====================
Loading corpus from path: /content/drive/My Drive/Applied_NLP-
Loading corpus from path: /content/drive/My Drive/Applied_NLP-
Removed existing output directory: /content/drive/My Drive/App
Removed existing output directory: /content/drive/My Drive/App
i Pipeline: ['transformer', 'textcat_multilabel']
i Initial learn rate: 0.0
E    #        LOSS TRANS...  LOSS TEXTC...  CATS_SCORE  SCORE
---  -------  --------------  ------------  ----------  -----
  0        0            0.00          0.75       50.00    0.50
  9      200            0.00        139.63       76.09    0.76
 18      400            0.00        114.52       79.24    0.79
 27      600            0.00         79.26       83.00    0.83
```

如你所见，模型在30个epoch后达到了约83的F1分数。考虑到我们仅在几百个标注上训练了模型，这仍然是非常出色的性能。

现在，让我们使用`textcat_train`集中的96,000个原始标签来训练文本分类模型（记住，使用`train_test_split`将24,000个样本留给了`textcat_eval`集）。由于我们现在将在多得多的标签上进行训练，我们应该会看到更高的F1分数。

`spacy train`命令与之前相同，只是输出和训练路径是新的：

```
# Train model on text classification annotations
# Full Set of Labels from AG Dataset
import spacy
annots_path = "data/ag_dataset/textcat/annotations/binary/"
output_path = cwd + "/models/ag_dataset/textcat/full_labels"
train_path = cwd + annots_path + "train_full_labels"
dev_path = cwd + annots_path + "eval"

python -m spacy train "$config_file_path_output" \
--output "$output_path" --paths.train "$train_path" \
--paths.dev "$dev_path" --gpu-id 0 --training.max_epochs 1 --verbose
```

示例3-5展示了训练过程的结果。

## 示例3-5. spaCy文本分类模型：96k原始标注

```
==================== Initializing pipeline ====================
Set up nlp object from config
Loading corpus from path: /content/drive/My Drive/Applied_NLP-in
Loading corpus from path: /content/drive/My Drive/Applied_NLP-in
Pipeline: ['transformer', 'textcat_multilabel']
Created vocabulary
Finished initializing nlp object
Initialized pipeline components: ['transformer', 'textcat_mult
✓ Initialized pipeline

==================== Training pipeline ====================
Loading corpus from path: /content/drive/My Drive/Applied_NLP-in
Loading corpus from path: /content/drive/My Drive/Applied_NLP-in
Removed existing output directory: /content/drive/My Drive/Appli
Removed existing output directory: /content/drive/My Drive/Appli
i Pipeline: ['transformer', 'textcat_multilabel']
i Initial learn rate: 0.0
E    #        LOSS TRANS...   LOSS TEXTC...   CATS_SCORE   SCORE
---  -------  ------------   -----------   ----------   ------
0    0        0.00           1.75          50.00        0.50
9    200      0.00           128.94        76.53        0.77
18   400      0.00           118.95        79.97        0.80
27   600      0.00           97.88         83.81        0.84
0    800      0.00           83.77         86.83        0.87
0    1000     0.00           92.94         89.22        0.89
0    1200     0.00           87.01         91.01        0.91
0    1400     0.00           81.47         92.29        0.92
0    1600     0.00           86.40         93.19        0.93
0    1800     0.00           70.29         93.87        0.94
0    2000     0.00           60.79         94.39        0.94
0    2200     0.00           63.48         94.78        0.95
```

如你所见，使用原始的96k标签，模型仅在一个epoch后就获得了超过94的F1分数。这应该不足为奇；有了更多的数据，模型性能会显著提升。

太棒了！我们现在刚刚完成了第二个NLP模型的训练。

## 结论

在本章中，我们使用当今市场上最广泛使用且具有商业相关性的NLP库之一：spaCy，构建了模型来解决两个非常流行和核心的NLP任务——命名实体识别和文本分类。我们还使用Prodigy从头开始标注了自己的数据，以开发这两个模型。你现在应该对如何轻松启动和运行NLP模型有了更好的感觉。这两个模型都已准备好投入生产，我们将在第11章探讨如何在生产流水线中部署它们。

我们怎么强调都不为过：如果可能，最好从一个大型的预训练语言模型开始，然后在你的特定语料库上针对你的特定任务对模型进行微调。通过利用预训练模型的先前学习，你将需要少得多的标签和相当少的时间，就能在诸如我们本章一起解决的任务上取得真正出色的性能。简而言之，这种将学习从预训练模型迁移到加速新模型构建的能力，正是NLP在当今企业中如此热门的原因。

既然你对最先进的NLP以及如何解决一些现实世界的NLP任务有了更好的感觉，让我们回到基础，构建一些你将需要的、用于良好执行NLP的基础知识。我们将在下一章从预处理和分词开始，然后是词嵌入、RNN和Transformer。在本书后面，当我们讨论机器学习模型的生产化时，我们将重新讨论这些模型。

## 第二部分

## 机器的齿轮

在对自然语言处理（NLP）有了高层次的理解之后，现在是时候深入细节，从第一性原理出发，理解现代NLP究竟是如何工作的了。

在本节中，我们将按顺序涵盖以下内容：

- 分词器
- 嵌入
- 循环神经网络（RNNs）
- Transformer
- 迁移学习（第二部分）

## 第四章

分词

这是我们在“从零开始学NLP”部分的第一章。在前三章中，我们向你介绍了NLP流程的高层组件。从这里到第九章，我们将涵盖许多底层细节，以真正理解现代NLP系统是如何工作的。其主要组成部分包括：

- 分词
- 嵌入
- 架构

此前，所有这些步骤都在我们使用的库（`spaCy`、`transformers`和`fastai`）中被抽象掉了。但现在，我们将尝试理解这些库实际是如何工作的，以及你如何在底层修改代码，以构建超越本书中简单示例的惊人NLP应用。

需要注意的一点是：“底层”是一个主观术语。虽然有些人可能称PyTorch为底层深度学习库，但另一些人可能会嘲笑将这个词用于除了用x86汇编构建自定义内存分配器之外的任何事物。这取决于视角。我们这里所说的“底层”是指，在学习了这些内容之后，你将有足够的理解来在现实世界中构建有用的NLP应用，并且你也能够理解和跟进该领域的最新研究。我们*不会*讨论任何超出NLP范围太远的内容。例如，了解CUDA的工作原理当然既有趣又有用，我们将在附录B中稍作介绍。但CUDA本身作为一个工具，在NLP之外的许多事情上都很有用，因此我们认为它超出了本书的范围。我们将尽可能保持焦点放在那些实际上能提高模型在生产环境中性能的事物上。

我们刚才看到的列表中的每一项（即分词器、嵌入和模型）都可以被视为一个独立的函数。它们接收一些输入并生成一些输出。然后，这些函数中的每一个都将其输出传递给流程的下一阶段。更具体地说，我们将分词后的文本传递给嵌入层，将嵌入传递给模型。如果你愿意，可以将这些函数视为黑盒子，并选择一次只关注一个。我们将单独查看每一个，首先是分词器。

## 一个最小的分词器

当我们开始思考深度学习栈的底层部分时，从输入和输出的角度来理解组件是很有用的。

那么这里的输入和输出是什么？输入是文本。通常，这以`.txt`文件或其他读入Python对象的形式提供。输出是一个标记序列。本章的主要话题之一将是讨论“标记”到底是什么以及它应该做什么。

一如既往，理解某事物的最佳方式之一是查看代码。所以这本质上就是一个分词器：

```
text = open('example.txt', 'r').read()
words = text.split(" ")
tokens = {v: k for k, v in enumerate(words)}

tokens
{'The': 0,
 'quick': 1,
 'brown': 2,
 'fox': 3,
 'jumps': 4,
 'over': 5,
 'the': 6,
 'lazy': 7,
 'dog.': 8}
```

分词器读取文本并返回单词和索引之间的映射。本质上，它创建了一个字典（既是比喻也是字面意思，因为前面的例子创建了一个Python字典），将单词映射到数字。这非常有用，因为现在我们有了源文本的表示，可以输入到NLP模型中：

```
token_map = map(lambda t: tokens[t], words)
list(token_map)

[0, 1, 2, 3, 4, 5, 6, 7, 8]
```

当然，这是一个极度简化的例子。在实践中，你绝不会想以这种方式进行分词。首先，它很慢，而且没有考虑到不同语言的许多复杂性。此外，这个简单的分词器没有以任何有意义的方式考虑标点、语法或复合词结构（即，以“-ing”、“-ify”等结尾的单词是相关的这一事实）。尽管如此，这是一个开始。

这里有一个更精确的方式来陈述分词器*应该*是什么：分词器是一个将字符序列转换为标记序列的程序。分词器作为通用工具，即使在NLP之外也非常有用。任何需要解析文本的地方，都可能有某种形式的分词器。让我们从编译器的世界中举一个例子，因为事实证明，分词是一件非常古老、基础且有用的事情。

![](img/bef2737432932b89d3973fb5f01f26fa_114_0.png)

事实上，它非常有用，以至于在80年代就出现了像`lex`和`flex`这样的流行工具，它们可以根据你想要解析的标记的简单描述，生成用于快速分词器的C代码！

在为编程语言构建编译器时，首先要做的事情之一是识别并标记像`if`和`for`这样的关键字，以便传递给下一阶段。在这里，分词器读取一个文件并构建源代码的新表示，其中原始的ASCII/Unicode字符被代表这些关键字的标记所取代，然后这些标记可用于构建称为*解析树*的数据结构。

我们这里不是在构建编译器，所以解析树并不完全相关，在实践中，我们将使用库而不是复杂的代码生成过程。但我们想说明一个例子，说明分词器即使在NLP之外也是一个非常有用和健壮的程序。

然而，作为深度学习从业者，我们感兴趣的分词器类型通常不会给我们解析树。我们想要的是一个读取文本并生成一个独热向量序列的分词器。

从我们自顶向下的角度来看，这是关于分词器最重要的事情。输入是原始文本，输出是向量序列。更具体地说，在我们的例子中，向量只是独热编码的PyTorch张量，我们将其传递给`nn.Embedding`层。一旦我们到达那个阶段，我们可以将某些东西传递给嵌入层（我们将在下一章讨论），我们就完成了分词。

现在我们理解了输入和输出，让我们直接进入实现，之后我们将看看这个领域的一些新想法，并以更底层的细节来审视它们。

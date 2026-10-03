
```
import keyword

print(f'There are in total {len(keyword.kwlist)} Python keywords.')
for keyw in keyword.kwlist:
    if keyw not in new_tokenizer.vocab:
        print(f'No, keyword `{keyw}` is not in the vocabulary')

There are in total 35 Python keywords.
No, keyword `await` is not in the vocabulary
No, keyword `finally` is not in the vocabulary
No, keyword `nonlocal` is not in the vocabulary
```

看来有几个相当频繁的关键字，比如 `finally`，也不在词汇表中。让我们尝试使用我们数据集的更大样本来构建一个更大的词汇表。例如，我们可以构建一个包含32,768个单词的词汇表（8的倍数对于某些高效的GPU/TPU计算更好），并在我们语料库的两倍大的片段上训练分词器：

```
length = 200000
new_tokenizer_larger = tokenizer.train_new_from_iterator(batch_iterator(),
    vocab_size=32768, initial_alphabet=base_vocab)
```

我们不期望在添加更多文档时最频繁的标记会发生太大变化，但让我们看看最后的标记：

```
tokens = sorted(new_tokenizer_larger.vocab.items(), key=lambda x: x[1],
                reverse=False)
print([f'{tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[-12:]]);
```

```
['lineEdit', 'spik', ' BC', ' pective', 'OTA', ' theus', ' FLUSH', ' excutils',
'00000002', ' DIVISION', 'CursorPosition', ' InfoBar']
```

简要检查没有发现任何常规的编程关键字，这是有希望的。让我们尝试用新的更大的分词器对我们的示例代码进行分词：

```
print(new_tokenizer_larger(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'ĠĠĠĠ', 'Ġprint', '(', 'Hello', ',',
'ĠWorld', '!')', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 'say', '_', 'hello', '()',
'Ġ']
```

在这里，缩进也方便地保留在词汇表中，我们看到像 `Hello`、`World` 和 `say` 这样的常见英语单词也作为单个标记包含在内。这似乎更符合我们对模型在下游任务中可能看到的数据的期望。让我们像之前一样研究一下常见的Python关键字：

```
for keyw in keyword.kwlist:
    if keyw not in new_tokenizer_larger.vocab:
        print(f'No, keyword `{keyw}` is not in the vocabulary')
```

```
No, keyword `nonlocal` is not in the vocabulary
```

我们仍然缺少 `nonlocal` 关键字，但它在实践中也很少使用，因为它使语法更复杂。将其排除在词汇表之外似乎是合理的。经过这次手动检查，我们更大的分词器似乎很适合我们的任务——但正如我们之前提到的，在没有衡量模型性能的情况下，客观评估分词器的性能是一项具有挑战性的任务。我们将继续使用这个分词器并训练一个模型，看看它在实践中效果如何。

![](img/5a3afccbac19a77dd92544d26c81e0e9_344_0.png)

通过比较分词后代码示例的序列长度，你可以轻松验证新的分词器比标准的GPT-2分词器效率大约高一倍。我们的分词器编码文本所使用的标记大约是现有分词器的一半，这为我们免费提供了两倍的有效模型上下文。当我们使用新的分词器在大小为1,024的上下文窗口上训练一个新模型时，它相当于使用旧分词器在大小为2,048的上下文窗口上训练相同的模型，其优势在于速度更快且内存效率更高。

## 在 Hub 上保存自定义分词器

既然我们的分词器已经训练完成，就该保存它了。保存它并能从任何地方访问它的最简单方法是将其推送到 Hugging Face Hub。这在后续使用独立的训练服务器时将特别有用。

要创建一个私有模型仓库并将我们的分词器作为第一个文件保存其中，我们可以直接使用分词器的 `push_to_hub()` 方法。由于我们已经通过 `huggingface-cli login` 完成了账户认证，我们可以简单地按如下方式推送分词器：

```python
model_ckpt = "codeparrot"
org = "transformersbook"
new_tokenizer_larger.push_to_hub(model_ckpt, organization=org)
```

如果你不想推送到一个组织，可以简单地省略 `organization` 参数。这将在你的命名空间下创建一个名为 `codeparrot` 的仓库，然后任何人都可以通过运行以下代码来加载它：

```python
reloaded_tokenizer = AutoTokenizer.from_pretrained(org + "/" + model_ckpt)
print(reloaded_tokenizer(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'ĠĠĠĠ', 'Ġprint', '("', 'Hello', ',', 'ĠWorld', '!"', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 'say', '_', 'hello', '()', 'Ġ']
```

从 Hub 加载的分词器的行为与我们刚才看到的完全一致。我们也可以在 Hub 上查看其文件和保存的词汇表。为了可复现性，让我们也保存我们较小的分词器：

```python
new_tokenizer.push_to_hub(model_ckpt + "-small-vocabulary", organization=org)
```

以上是深入构建特定用例分词器的过程。接下来，我们将最终创建一个新模型并从头开始训练它。

## 从头训练模型

这可能是你一直在等待的部分：模型训练。在本节中，我们将决定哪种架构最适合该任务，初始化一个没有预训练权重的新模型，设置一个自定义的数据加载类，并创建一个可扩展的训练循环。在最后的高潮部分，我们将分别训练具有 1.11 亿和 15 亿参数的小型和大型 GPT-2 模型！但让我们不要操之过急。首先，我们需要决定哪种架构最适合代码自动补全。

![](img/5a3afccbac19a77dd92544d26c81e0e9_346_0.png)

在本节中，我们将实现一个比通常更长的脚本，以在分布式基础设施上训练模型。因此，你不应该独立运行每个代码片段，而应该下载 🤗 Transformers 仓库中提供的脚本。请按照随附的说明，在你的硬件上使用 🤗 Accelerate 执行该脚本。

### 预训练目标的故事

既然我们有了大规模的预训练语料库和一个高效的分词器，我们就可以开始思考如何预训练一个 Transformer 模型。面对如此庞大的代码库，其中包含如图 10-1 所示的代码片段，我们可以处理多项任务。我们选择哪一项任务将影响我们对预训练目标的选择。让我们看看三个常见的任务。

![](img/5a3afccbac19a77dd92544d26c81e0e9_346_1.png)

#### 因果语言建模

文本数据的一个自然任务是向模型提供代码样本的开头，并要求它生成可能的补全。这是一个自监督训练目标，我们可以使用没有标注的数据集。这应该听起来很熟悉：它就是我们在第 5 章遇到的*因果语言建模*任务。一个直接相关的下游任务是代码自动补全，因此我们肯定会将此模型列入候选名单。如图 10-2 所示，仅解码器架构（如 GPT 系列模型）通常最适合此任务。

![](img/5a3afccbac19a77dd92544d26c81e0e9_347_0.png)

图 10-2. 在因果语言建模中，未来的 token 被遮蔽，模型需要预测它们；通常为此类任务使用解码器模型，如 GPT

#### 掩码语言建模

一个相关但略有不同的任务是向模型提供一个带噪声的代码样本，例如将一条代码指令替换为随机或遮蔽的词，并要求它重建原始的干净样本，如图 10-3 所示。这也是一个自监督训练目标，通常被称为掩码语言建模或去噪目标。很难想到一个与去噪直接相关的下游任务，但去噪通常是一个很好的预训练任务，可以学习通用表示，以便用于后续的下游任务。我们在前面章节中使用的许多模型（如 BERT 和 XLM-RoBERTa）都是以这种方式预训练的。因此，在大规模语料库上训练掩码语言模型，可以与在具有有限标注样本的下游任务上微调模型相结合。

![](img/5a3afccbac19a77dd92544d26c81e0e9_347_1.png)

图 10-3. 在掩码语言建模中，部分输入 token 被遮蔽或替换，模型的任务是预测原始 token；这是 Transformer 模型编码器分支的基础架构

#### 序列到序列训练

一个替代任务是使用启发式方法（如正则表达式）将注释或文档字符串与代码分离，并构建一个大规模的（代码，注释）对数据集，该数据集可用作标注数据集。然后，训练任务是一个监督训练目标，其中一类（代码或注释）用作模型的输入，另一类（注释或代码）用作标签。这是一个使用（输入，标签）对的监督学习案例，如图 10-4 所示。有了大规模、干净且多样化的数据集以及具有足够容量的模型，我们可以尝试训练一个模型，使其学会将注释转录为代码，反之亦然。与此监督训练任务直接相关的下游任务是根据代码生成文档，或根据文档生成代码，具体取决于我们如何设置输入/输出。在这种设置下，一个序列被翻译成另一个序列，这正是编码器-解码器架构（如 T5、BART 和 PEGASUS）大放异彩的地方。

![](img/5a3afccbac19a77dd92544d26c81e0e9_348_0.png)

图 10-4. 使用编码器-解码器架构处理序列到序列任务，其中输入使用启发式方法分割为注释/代码对：模型接收一个元素作为输入，并需要生成另一个元素

由于我们想要构建一个代码自动补全模型，我们将选择第一个目标，并为此任务选择 GPT 架构。那么，让我们初始化一个新的 GPT-2 模型吧！

### 初始化模型

这是本书中我们第一次不使用 `from_pretrained()` 方法加载模型，而是初始化新模型。然而，我们将加载 `gpt2-xl` 的配置，以便使用相同的超参数，仅为新的分词器调整词汇表大小。然后，我们使用 `from_config()` 方法用此配置初始化一个新模型：

```python
from transformers import AutoConfig, AutoModelForCausalLM, AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
config = AutoConfig.from_pretrained("gpt2-xl", vocab_size=len(tokenizer))
model = AutoModelForCausalLM.from_config(config)
```

让我们检查一下模型实际有多大：

```python
print(f'GPT-2 (xl) size: {model_size(model)/1000**2:.1f}M parameters')
```

```
GPT-2 (xl) size: 1529.6M parameters
```

这是一个 15 亿参数的模型！容量非常大，但我们也有一个大型数据集。通常，只要数据集足够大，大型语言模型的训练效率会更高。让我们将新初始化的模型保存到 *models/* 文件夹中，并将其推送到 Hub：

```python
model.save_pretrained("models/" + model_ckpt, push_to_hub=True,
                     organization=org)
```

考虑到检查点的大小（> 5 GB），将模型推送到 Hub 可能需要几分钟。由于这个模型相当大，我们还将创建一个较小的版本，在扩大规模之前先训练它以确保一切正常。我们将以标准 GPT-2 大小为基础：

```python
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
config_small = AutoConfig.from_pretrained("gpt2", vocab_size=len(tokenizer))
model_small = AutoModelForCausalLM.from_config(config_small)

print(f'GPT-2 size: {model_size(model_small)/1000**2:.1f}M parameters')
```

```
GPT-2 size: 111.0M parameters
```

让我们也将它保存到 Hub，以便于共享和重用：

```python
model_small.save_pretrained("models/" + model_ckpt + "-small", push_to_hub=True,
                           organization=org)
```

现在我们有了两个可以训练的模型，我们需要确保在训练期间能够高效地向它们输入数据。

### 实现数据加载器

为了能够以最大效率进行训练，我们希望向模型提供填满其上下文的序列。例如，如果模型的上下文长度为 1,024 个 token，我们总是希望在训练期间提供 1,024 个 token 的序列。但我们的一些代码示例可能短于或长于 1,024 个 token。为了向模型提供完整 `sequence_length` 的批次，我们应该要么丢弃最后一个不完整的序列，要么对其进行填充。然而，这将使我们的训练效率略有降低，并迫使我们处理填充和遮蔽填充 token 标签的问题。我们更受计算能力而非数据量的限制，因此我们将在这里采取简单高效的方法。我们可以使用一个小技巧来确保我们不会丢失太多尾部片段：我们可以对多个示例进行分词，然后将它们连接起来，用特殊的序列结束 token 分隔，以获得一个非常长的序列。最后，我们将这个序列分成大小相等的块，如图 10-5 所示。通过这种方法，我们最多只会在末尾丢失一小部分数据。

### 定义训练循环

我们现在已具备编写训练循环的所有要素。训练我们自己的语言模型有一个明显的限制，即我们所使用的GPU的内存限制。即使在现代显卡上，你也无法在合理时间内训练出GPT-2规模的模型。在本教程中，我们将实现*数据并行*，这将帮助我们利用多个GPU进行训练。幸运的是，我们可以使用🤗 Accelerate来使我们的代码具备可扩展性。🤗 Accelerate库旨在使分布式训练——以及更换底层训练硬件——变得简单。我们也可以使用Trainer进行分布式训练，但🤗 Accelerate让我们能完全控制训练循环，这正是我们这里想要探索的。

🤗 Accelerate提供了一个简单的API，使训练脚本能够以混合精度在任何类型的分布式设置（单GPU、多GPU和TPU）中运行。相同的代码随后可以无缝地在你的本地机器上运行以进行调试，或在你强大的训练集群上运行以进行最终训练。你只需要对原生的PyTorch训练循环进行少量更改：

```python
import torch
import torch.nn.functional as F
from datasets import load_dataset
from accelerate import Accelerator

accelerator = Accelerator()

model = torch.nn.Transformer()
optimizer = torch.optim.Adam(model.parameters())
dataset = load_dataset('my_dataset')
data = torch.utils.data.DataLoader(dataset, shuffle=True)
model, optimizer, data = accelerator.prepare(model, optimizer, data)

model.train()
for epoch in range(10):
    for source, targets in data:
        optimizer.zero_grad()
        output = model(source)
        loss = F.cross_entropy(output, targets)
        accelerator.backward(loss)
        optimizer.step()
```

更改的核心部分是调用`prepare()`，它确保模型、优化器和数据加载器都已准备好并分布在基础设施上。对PyTorch训练循环的这些微小更改使你能够轻松地在不同基础设施上扩展训练。考虑到这一点，让我们开始构建训练脚本并定义一些辅助函数。首先，我们设置训练的超参数，并将它们包装在一个Namespace中以便于访问：

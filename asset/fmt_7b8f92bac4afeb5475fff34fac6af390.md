
```python
tokens = tokenizer(train_set['text'][0])
```

其中`tokens`有两个键：

```python
>>> tokens.keys()
dict_keys(['input_ids', 'attention_mask'])
```

`input_ids`是标记索引，`attention_mask`是有效标记。请记住，在一个批次中，我们必须将序列填充到相同长度以创建张量。我们在`attention_mask`中用 0 标记填充的标记。这里只有一个句子，所有标记都是有效的。

```python
{'input_ids': [101, 1045, 12524, 1045, 2572,..., 102],
'attention_mask': [1, 1, 1, 1, 1, ..., 1]}
```

我们使用以下语句将索引转换为标记：

```python
>>> tokenizer.convert_ids_to_tokens(tokens['input_ids'])
['[CLS]', 'i', 'rented', 'i', ..., 'a', 'plot', '.', '[SEP]']
```

现在让我们看看注意力掩码对这个包含不同长度句子的小语料库的影响：

```python
classics = [
    'Tell me, O Muse, of that hero',
    'Many cities did he visit',
    'Exiled from home am I ;',
]
```

我们为分词器指定填充选项。由于`DistilBERT`的最大序列长度为 512，我们要求它截断序列：

```python
>>> tokenizer(classics, padding=True, truncation=True,
              max_length=512)
{'input_ids': [[101, 2425, 2033, 1010, 1051, 18437, 1010, 1997, 2008, 5394, 102],
[101, 2116, 3655, 2106, 2002, 3942, 102, 0, 0, 0, 0],
[101, 14146, 2013, 2188, 2572, 1045, 1025, 102, 0, 0, 0]],
'attention_mask': [[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1],
[1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0],
[1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0]]}
```

我们对数据集进行分词，为了加快处理速度，我们使用`Dataset.map`函数。我们将最大长度设置为 128 以节省内存：

```python
imdb_tokenized = imdb.map(lambda x: tokenizer(x['text'],
                                              truncation=True,
                                              padding=True,
                                              max_length=128),
                          batched=True)
```

## 16.12 微调

### 16.12.1 架构

现在我们可以开始微调任务了。架构包括一个预训练模型和一个分类头。Hugging Face 有预先设计好的模型正好做这个，我们将复用它们。我们只需要指定类别数量，这里是两个，以获得正确的输出：

```python
from transformers import AutoModelForSequenceClassification
num_labels = 2
model = (AutoModelForSequenceClassification
         .from_pretrained(model_name, num_labels=num_labels)
         .to('cpu'))
```

打印模型时，我们看到它的结构从嵌入层开始，然后是包含六个块的 Transformer（此处省略文本），最后是包含两个线性层`pre_classifier`和`classifier`的分类头：

```
DistilBertForSequenceClassification(
  (distilbert): DistilBertModel(
    (embeddings): Embeddings(
      (word_embeddings): Embedding(30522, 768, padding_idx=0)
      (position_embeddings): Embedding(512, 768)
      (LayerNorm): LayerNorm((768,), eps=1e-12, elementwise_affine=True)
      (dropout): Dropout(p=0.1, inplace=False)
    )
    (transformer): Transformer(
      (layer): ModuleList(
        (0-5): 6 x TransformerBlock(
      ...
  (pre_classifier): Linear(in_features=768, out_features=768, bias=True)
  (classifier): Linear(in_features=768, out_features=2, bias=True)
  (dropout): Dropout(p=0.2, inplace=False)
```

### 16.12.2 训练参数

在开始训练之前，我们需要指定训练参数。`TrainingArguments`类使我们能够指定大量参数。这里我们将主要依赖 Devlin 等人（2019）论文中的参数和类默认值：

```python
from transformers import TrainingArguments
model_output_name = 'finetuned_imdb'
training_args = TrainingArguments(output_dir=model_output_name,
                                  num_train_epochs=2,
                                  learning_rate=2e-5,
                                  per_device_train_batch_size=32,
                                  per_device_eval_batch_size=32,
                                  weight_decay=0.01,
                                  evaluation_strategy='epoch',
                                  disable_tqdm=False)
```

### 16.12.3 训练

我们现在可以开始参数的微调了。我们创建一个`Trainer`对象并启动它。训练完成后，我们保存模型。使用这个语句，我们还将分词器存储在模型中以便重用。

```python
from transformers import Trainer
trainer = Trainer(model=model, args=training_args,
                  compute_metrics=compute_accuracy,
                  train_dataset=imdb_tokenized['train'],
                  eval_dataset=imdb_tokenized['test'],
                  tokenizer=tokenizer)
trainer.train()
trainer.save_model()
```

我们添加了一个函数来计算模型在评估集（这里是测试集）上的准确率：

```python
def compute_accuracy(eval_output):
    labels_ids = eval_output.label_ids
    predictions = eval_output.predictions.argmax(axis=-1)
    return {'accuracy': np.mean(predictions == labels_ids)}
```

此函数必须兼容 Hugging Face 的 `EvalPrediction` 格式，并返回一个包含指标值的字典。

### 16.12.4 预测

我们可以使用刚刚训练好的模型进行预测。在此之前，我们需要先应用分词器。模型输入将包含输入 ID、注意力掩码，以及可能用于计算损失的标签：

```python
finetuned_model = AutoModelForSequenceClassification.from_pretrained('finetuned_imdb')
finetuned_model(input_ids, attention_mask=attention_mask, labels=labels)
```

我们也可以创建一个包含分词器和模型的预测管道：

```python
from transformers import pipeline

ftuned_model_name = 'finetuned_imdb'
classifier = pipeline('text-classification',
                      model=ftuned_model_name)
>>> classifier(['I loved it!!!', 'I hate this movie!'])
[{'label': 'LABEL_1', 'score': 0.982995331287384}, {'label': 'LABEL_0', 'score': 0.9783737659454346}]
```

### 16.12.5 冻结层

训练模型时，默认情况下我们会拟合所有参数。实际上，Transformer 的不同层学习不同类型的模式，从非常通用的语义关系到应用就绪的特性，其中较低层更抽象，较高层更应用导向。因此，如果较低层在足够大的预训练语料库上训练过，它们可以原样重用。

即使 `DistilBERT` 按照今天的标准相对较小，它也已经拥有相当数量的参数。我们用这个函数来统计它们：

```python
def count_parameters(model):
    total = 0
    trainable = 0
    for params in model.parameters():
        total += params.numel()
        if params.requires_grad:
            trainable += params.numel()
    return {'total': total, 'trainable': trainable}

>>> count_parameters(model)
{'total': 66955010, 'trainable': 66955010}
```

我们可以假设，IMDB 分类的准确率主要取决于最后的分类层，这些层的参数数量要少得多：

```python
>>> count_parameters(model.pre_classifier)
{'total': 590592, 'trainable': 590592}
>>> count_parameters(model.classifier)
{'total': 1538, 'trainable': 1538}
```

默认情况下，所有参数都是可训练的。我们通过这个禁用梯度的循环来“冻结”它们：

```python
for param in model.parameters():
    param.requires_grad = False
```

然后，我们通过以下循环将最后两个分类层设置为可训练：

```python
for param in model.pre_classifier.parameters():
    param.requires_grad = True
for param in model.classifier.parameters():
    param.requires_grad = True

>>> count_parameters(model)
{'total': 66955010, 'trainable': 592130}
```

重新加载原始预训练模型并按描述冻结参数后，我们创建一个新的 `Trainer` 并微调分类层。然而，经过两个 epoch 后，这种更简单的设置产生的准确率远低于原始设置：在测试集上约为 77.87%，而训练所有参数时为 87.83%。

## 16.13 延伸阅读

BERT 是 Transformer 最早的成功成果之一。它展示了大型语言模型将大量文本知识封装在矩阵管道中的能力。其在多个基准测试上的优异成绩证明了其多功能性。BERT 的作者没有将其代码保密，而是在 GitHub 上公开了实现。^(⁶¹) 这确保了它获得巨大成功，随后出现了众多复制品、扩展或修改：`RoBERTa`（Liu 等人 2019）、多语言 BERT、`DistilBERT` 等，仅举几例，包括单语和多语言版本。

Devlin 等人（2019，第 5.2 节）表明，编码器的性能与模型大小相关：越大越好。这引发了 Transformer 模型（包括所有架构）的巨型化竞赛，现在已达到万亿参数（Ren 等人 2023）。然而，拟合如此天文数字的参数并非没有代价。Strubell 等人（2019）强调了 NLP 模型在多大程度上依赖于大量使用耗电的计算平台，并且它们带来了相当大的能源成本。

在本章中，我们使用 Hugging Face 应用程序编程接口微调并应用了一个文本分类模型。Tunstall 等人（2022）更详细地描述了该接口及其应用示例。除了 IMDB 和 `DistilBERT`，Hugging Face 仓库还托管了大量数据集、预训练模型和即用型类，用于实现我们在此描述的任务，包括序列标注和问答。由于其大量的开源工具，Hugging Face 已成为大型语言模型领域的热门资源。

脚注 12345© 作者，根据 Springer Nature Switzerland AG 2024 的独家许可 P. M. NuguesPython for Natural Language ProcessingCognitive Technologies[`doi.org/10.1007/978-3-031-57549-5_17`](https://doi.org/10.1007/978-3-031-57549-5_17)

# 17. 序列到序列架构：编码器-解码器和解码器

Pierre M. Nugues^(1  )(1)Department of Computer Science, Lund University, Lund, Sweden

Vaswani 等人（2017）设计了 Transformer 架构，用于将输入序列转换为输出序列，更具体地说，用于机器翻译。事实上，自然语言处理诞生于机器翻译。面对二战后来自俄罗斯的竞争，美国政府决定资助大规模翻译计划，以便快速获取用俄语撰写的文件。机器翻译已经发展得远超这一目标，现在是网络上最受欢迎的工具之一。

在本章中，机器翻译将作为我们的主线。我们将首先描述平行语料库，即机器翻译的原材料，然后介绍一些对齐其中包含句子的技术。我们将继续描述编码器-解码器架构，它补充了我们在第 15 章 *自注意力与 Transformer* 和第 16 章 *预训练编码器：BERT 语言模型* 中看到的编码器，以及如何使用 Transformer 构建具体的编码器-解码器，以及如何使用 PyTorch 编程和训练它以执行翻译。最后，我们将了解如何使用独立的解码器架构来训练和构建应用程序。

## 17.1 平行语料库

鉴于机器翻译相对较长的历史，已经尝试并应用了多种方法。从 Brown 等人（1993）的开创性工作开始，机器翻译使用统计模型和平行语料库。我们现在介绍它们。

平行语料库是机器翻译的主要数据来源。多语言国家或组织的行政或议会文本被广泛使用，因为它们易于获取且通常是免费的。加拿大的 Hansard 或欧洲议会的会议记录就是例子。表 17.1 展示了瑞士联邦法律中关于牛奶生产质量的德语、法语和意大利语摘录。表 17.1

瑞士联邦法律中关于牛奶运输的平行文本

| 德语 | 法语 | 意大利语 |

| --- | --- | --- |

| Art. 35 Milchtransport | Art. 35 Transport du lait | Art. 35 Trasporto del latte |

## 17.2 对齐

在将平行文本用于机器翻译之前，必须先进行对齐。这相当于一个初步的分割和标记过程，用于确定跨文本的对应段落、句子、短语，甚至可能是单词。表 17.1 中文本的对齐较为容易，因为段落已编号，且每种语言中的句子数量相同。一些语料库，如 Tatoeba，^(⁶²) 甚至提供成对的翻译句子。然而，情况并非总是如此，一些文本显示出显著不同的句子结构。

Gale 和 Church (1993) 描述了一种简单有效的方法，其基于以下思想：

> 一种语言中较长的句子往往被翻译成另一种语言中较长的句子，而较短的句子则倾向于被翻译成较短的句子。

他们的方法从目标文本和源文本中生成句子对，为它们分配一个分数（该分数对应于对齐句子对之间的字符长度差异），并使用动态规划来找到句子的最大似然对齐。

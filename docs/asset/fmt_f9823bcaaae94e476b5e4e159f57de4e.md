
# 填充与序列预处理

填充涉及在序列的开头或结尾添加特殊的“填充”标记，直到它们都具有相同的长度。填充标记通常是一个不属于词表的特殊标记。

以下是如何在 PyTorch 中使用`torch.nn.utils.rnn.pad_sequence`：

```python
import torch
import torch.nn as nn
from torch.nn.utils.rnn import pad_sequence
```

```python
# 示例文本张量，因为我们需要2个项目
def generate_batch(batch):
    label = torch.tensor([entry[1] for entry in batch])
    text = [entry[0] for entry in batch]

    padding_value = 0  # 用一个代表“无词”的值进行填充
    padded_text = nn.utils.rnn.pad_sequence(text, batch_first=True,
                                            padding_value=padding_value)
    return padded_text, label

# 检查数据加载器的值

from torch.utils.data import DataLoader

train_dataset = list(zip(train_data, train_labels))

batch_size = 64
train_iter = DataLoader(train_dataset, batch_size=batch_size,
                        shuffle=False, collate_fn=generate_batch)

# 测试神经网络是否工作，打印一些值。
for text, label in train_iter:
    print('文本的形状: {}'.format(text.shape))
    print('标签的形状: {}'.format(label.shape))
    break
```

## 为什么需要所有这些额外的步骤？整理函数

虽然许多问题的数据可能具有相同的大小和格式，但并非所有数据场景都是如此。在这种情况下，我们使用`collate_fn`来获取所有已加载和预处理的不同数据项，并将其格式化，以便张量可以正确训练。`batch_first=True`指定批次是否在张量结构中位于第一位。如果内存是个问题，可以将其更改为`False`。此外，填充最好使用一个空值——在本例中为“0”——以免干扰神经网络的计算。

## 专家点评：选择正确的填充策略

有几种常见的填充策略：

- **前置填充：** 在序列的*开头*添加填充标记。
- **后置填充：** 在序列的*结尾*添加填充标记。

填充策略的选择取决于具体任务和数据的特征。对于语言建模任务，通常首选后置填充，而前置填充有时用于时间序列任务。还要注意潜在的性能影响，特别是在使用基于 Transformer 的架构时，这些架构会处理序列中的每个标记，包括填充标记。在这些情况下，使用掩码来指示模型忽略填充标记。

**个人见解：** 我记得需要根据标记的上限长度来填充文本。然而，许多文本超出了这个参数，导致了意想不到的问题。也值得考虑截断文本，以及哪些标记最适合截断。在我的案例中，我发现切掉较大、不相关的词比简单地截断文本文件的末尾有用得多。

## 总结：搭建舞台

分词和填充是为 RNN 训练准备序列数据的基本步骤。通过理解如何使用这些技术，你可以确保你的数据格式正确，并且你的 RNN 可以有效地从序列信息中学习。记住为你的数据选择适当的分词方案，并考虑填充策略对模型性能的潜在影响。

# 6.3 为序列任务构建 RNN 架构

你已经掌握了单个循环层，并且知道如何预处理序列数据。现在，是时候将这些构建块组装成针对特定任务量身定制的完整 RNN 架构了。将本节视为你的模型设计工作室，在这里你将学习如何使 RNN 适应不同的序列问题。本节探讨了序列分类和序列生成等任务的常见架构，为应对广泛的基于序列的挑战提供了实践基础。

## 理解序列任务的格局

序列任务有多种形式，需要不同的架构方法。在我们单独深入研究每种方法之前，了解这些方法将很有用。以下是一些常见类别及其相应的 RNN 方法：

1. **序列分类**：为整个序列分配单个标签（例如，情感分析、垃圾邮件检测）。最简单的解决方案就是一次前向传播。
2. **序列生成**：基于输入提示或上下文生成新序列（例如，机器翻译、文本摘要、图像描述）。`Seq2Seq`架构通常用于这些任务。
3. **多对多**：当你有一个输入序列和一个输出序列，并且两者都需要在所有层面上被跟踪时。

每个任务都需要不同的架构方法，有些解决方案可能会有所不同。以下是每种方法的示例。

## 序列分类：编码与分类

对于序列分类，目标是为整个输入序列分配单个标签。此任务在各种情况下都很常用，因为序列通常映射到一个具体的答案。以下是一些可能的模型：

### 简单模型

```python
import torch
import torch.nn as nn

class RNNModel(nn.Module):
    def __init__(self, vocab_size, embed_dim, hidden_dim, num_class):
        super(RNNModel, self).__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.rnn = nn.RNN(embed_dim, hidden_dim, batch_first=True)
        self.fc = nn.Linear(hidden_dim, num_class)

    def forward(self, text):
        embedded = self.embedding(text)
        output, hidden = self.rnn(embedded)
        # output (batch, seq_len, hidden_size)
        # hidden (batch, hidden_size)
        return self.fc(output[:, -1, :])
```

以下是几个正在进行的事项。

1. *嵌入*：此步骤使用词汇表根据你的输入数据生成向量。
2. *RNN*：我们指定使用一个基础RNN来逐步处理数据。
3. *FC*：一个全连接的前馈网络，用于接收RNN处理后的数据并进行分类。

为了训练这个模型，我们像之前的代码一样迭代运行：

```python
def train(dataloader, model, optimizer, criterion, device):
    model.train()
    total_acc, total_count = 0, 0
    log_interval = 500
    for idx, (text, label) in enumerate(dataloader):
        optimizer.zero_grad()
        text, label = text.to(device), label.to(device)
        output = model(text)
        loss = criterion(output, label)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 0.1)
        optimizer.step()
        total_acc += (output.argmax(1) == label).sum().item()
        total_count += label.size(0)
        if idx % log_interval == 0 and idx > 0:
            print(f'| epoch {epoch:3d} | {idx:5d}/{len(dataloader):5d} batches '
                  f'| accuracy {total_acc/total_count:8.3f}')
```

## 双向模型

另一个有趣的实现是在定义RNN的那一行添加`bidirectional=True`。

```python
self.lstm = nn.LSTM(embed_dim, hidden_dim, batch_first=True, bidirectional=True)
```

为了处理它，需要将这一行

```python
return self.fc(output[:, -1, :])
```

修改为类似这样的形式：

```python
def forward(self, text):
    embedded = self.embedding(text)
    output, (hidden, cell) = self.lstm(embedded)
    # 拼接
    hidden = torch.cat((hidden[-2,:,:], hidden[-1,:,:]), dim = 1)
    return self.fc(hidden)
```

## 专家点评：选择合适的嵌入维度

嵌入维度（代码示例中的`embed_dim`）决定了词汇表中每个词元的向量表示大小。更大的嵌入维度允许模型捕捉更细粒度的语义信息，但也会增加模型中的参数数量。在创建和处理嵌入时，有几种方法值得考虑。以下是一些：

- *词元/数据限制*：如果你的数据高度特定，那么你需要为每个条目使用非常专门的词元。数据越通用，使用神经网络执行通用功能就越容易。
- *迁移嵌入*：预先存在的嵌入集（如预定义的词汇表）已经过训练，可以关联输入和输出。这是一个有效的起点，但如果实现不当，可能会影响性能。

## 序列生成：编码与解码

对于序列生成，目标是基于输入提示或上下文生成一个新的序列。这个任务常用于机器翻译、文本摘要和图像描述。如前所述，这是一个比单个前馈神经网络更复杂的架构。

序列生成最常见的架构之一是*序列到序列（seq2seq）*模型。

- **编码器**：将输入序列编码为固定长度的向量表示，通常称为*上下文向量*。这编码了一个表示，所有下游值现在都将基于此进行理解和关联。
- **解码器**：将上下文向量解码为输出序列，一次一个词元。在每个时间步，解码器接收前一个隐藏状态和前一个输出词元，并产生一个新的隐藏状态和下一个输出词元。

其他可以使用这种架构的模型是Transformer。自其被开发出来以实现高效的并行操作以来，它越来越受欢迎。

**个人见解：** 我最初觉得序列到序列模型因其复杂性而令人生畏。然而，我意识到它们只是两个RNN（一个编码器和一个解码器）协同工作，将一个序列转换为另一个序列的组合。

## 总结：为手头的任务而设计

通过理解不同的RNN架构及其应用，你可以设计出有效处理各种序列任务的模型。记住，在选择架构时，要仔细考虑数据的特性和任务的具体要求。通过实践和实验，你将能够熟练地为各种实际应用构建强大的序列模型。

# 6.4 实际应用：情感分析

你已经探索了RNN的世界，并学习了如何构建不同的架构。现在是时候将你的知识付诸实践，完成一个经典的序列任务：情感分析！把情感分析想象成教计算机理解人类情感。它涉及将文本分类为表达积极、消极或中立的情感。这对公司和组织理解如何根据消费者和客户反馈进行改进具有价值。这是RNN一个常见且重要的应用，由于其帮助个人和企业的潜力而具有巨大价值。本节将指导你使用PyTorch构建一个情感分析模型，从数据加载和预处理到模型训练和评估。

## 理解情感分析任务

情感分析是一项具有挑战性的任务，因为它需要理解人类语言的细微差别，包括讽刺、反语和文化背景。RNN非常适合这项任务，因为它们可以捕捉句子中单词之间的序列依赖关系，并学习识别与不同情感相关的模式。

## 使用RNN进行情感分析的基本步骤

1. **数据加载与预处理**：加载数据集并应用适当的预处理技术，包括分词和填充。
2. **词汇表创建**：创建一个将每个词元映射到唯一整数索引的词汇表。
3. **模型定义**：定义RNN架构。除了前面提到的，你也可以使用线性网络来帮助处理输出并连接结果。
4. **训练循环**：实现训练循环，包括前向传播、损失计算、反向传播和优化步骤。
5. **评估**：使用适当的评估指标在验证数据集上评估模型的性能。

在这些代码中，这些步骤被组合在一起，提供了一个展示关键实现的示例：

```python
import torch
import torch.nn as nn
from torch.utils.data import Dataset, DataLoader
from torchtext.data import get_tokenizer
from torchtext.vocab import build_vocab_from_iterator

# 1. 定义数据集
# 数据集和数据加载器（如前所述）在此处定义，为简洁起见省略。
# 此部分还需要 `load_data` 函数
class TextClassificationDataset(Dataset):
    def __init__(self, data, labels, vocab, tokenizer):
        self.data = data
        self.labels = labels
        self.vocab = vocab
        self.tokenizer = tokenizer

    def __len__(self):
        return len(self.labels)

    def __getitem__(self, idx):
        text = self.data[idx]
        label = self.labels[idx]
        text_data = torch.tensor([self.vocab[token] for token in self.tokenizer(text)])
        return text_data, label

# 2. 定义分词器、词汇表和处理函数
# 加载数据函数，从源数据集中提取一行以简化操作
def load_data(train_test = "train"):
    if train_test == "test":
        row = 1
    else:
        row = 0

    data_csv, test_csv = train_urls
    if train_test == "test":
        csv_path = test_csv
    else:
        csv_path = data_csv
    with open(csv_path, encoding="utf8") as f:
        data = f.readlines()
        split = []
        for single_split in data[1:]: # 跳过列标题
            split.append(single_split.split(','))
    label_list = []
    desc_list = []

    for line in split:
        label = line[0].replace('"', '') # 清理 " 字符
        desc = line[2].replace('"', '') # 清理 " 字符
        label_list.append(int(label))
        desc_list.append(desc)

    return desc_list, label_list

# 2. 分词
tokenizer = get_tokenizer("basic_english") # 英语内置分词器
data, labels = load_data()
tokens_it = map(tokenizer, data)
# 3. 构建词汇表
vocab = build_vocab_from_iterator(tokens_it, min_freq = 2, specials = ["<UNK>"])
vocab.set_default_index(vocab["<UNK>"])
```

# 7.1 Transformer与注意力机制简介

准备好踏上一段颠覆认知的旅程，探索重新定义自然语言处理的架构：Transformer。虽然循环神经网络为序列处理带来了记忆能力，但Transformer引入了一种全新的方法：并行处理和*注意力*的力量。可以将注意力想象成一个聚光灯，让模型在做出预测时能够聚焦于输入中最相关的部分。本节将揭开Transformer架构和注意力机制的神秘面纱，为理解这些模型如何在广泛的NLP任务上取得最先进成果奠定基础。

## 超越顺序处理：Transformer的并行能力

传统的RNN逐步处理序列，这可能效率低下，并且难以捕捉长距离依赖关系。相比之下，Transformer并行处理整个输入序列，使其能够捕捉词与词之间的关系，无论它们在序列中的距离有多远。

这种并行处理是通过自注意力机制实现的。

# 第7章：使用Transformer进行自然语言处理（NLP）

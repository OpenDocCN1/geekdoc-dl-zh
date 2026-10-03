
这里我们使用了`AutoConfig`类来加载与`bert-base-uncased`检查点关联的`config.json`文件。在🤗 Transformers中，每个检查点都分配有一个配置文件，指定了各种超参数，如`vocab_size`和`hidden_size`，在我们的示例中，这表明每个输入ID将被映射到存储在`nn.Embedding`中的30,522个嵌入向量之一，每个向量的大小为768。`AutoConfig`类还存储额外的元数据，例如标签名称，用于格式化模型的预测结果。

请注意，此时的词元嵌入与其上下文无关。这意味着同音词（拼写相同但意义不同的词），如前面例子中的"flies"，具有相同的表示。后续注意力层的作用将是混合这些词元嵌入，以消除歧义，并利用其上下文内容来丰富每个词元的表示。

现在我们有了查找表，可以通过输入ID来生成嵌入：

```python
inputs_embeds = token_emb(inputs.input_ids)
inputs_embeds.size()
```

```
torch.Size([1, 5, 768])
```

这给了我们一个形状为`[batch_size, seq_len, hidden_dim]`的张量，就像我们在第2章看到的那样。我们将推迟位置编码，因此下一步是创建查询、键和值向量，并使用点积作为相似度函数计算注意力分数：

```python
import torch
from math import sqrt

query = key = value = inputs_embeds
dim_k = key.size(-1)
scores = torch.bmm(query, key.transpose(1,2)) / sqrt(dim_k)
scores.size()
```

```
torch.Size([1, 5, 5])
```

这为批次中的每个样本创建了一个5 × 5的注意力分数矩阵。我们稍后会看到，查询、键和值向量是通过对嵌入应用独立的权重矩阵`W_Q,K,V`生成的，但为了简单起见，我们暂时让它们相等。在缩放点积注意力中，点积会根据嵌入向量的大小进行缩放，这样在训练过程中就不会产生太多大数值，从而避免接下来要应用的softmax饱和。

> 注意
> `torch.bmm()`函数执行批矩阵乘法，简化了查询和键向量形状为`[batch_size, seq_len, hidden_dim]`时的注意力分数计算。如果我们忽略批次维度，我们可以通过简单地将键张量转置为形状`[hidden_dim, seq_len]`，然后使用矩阵乘法来收集所有点积到一个`[seq_len, seq_len]`矩阵中，从而计算每个查询和键向量之间的点积。由于我们希望独立地对批次中的所有序列执行此操作，我们使用`torch.bmm()`，它接受两个批次的矩阵，并将第一个批次中的每个矩阵与第二个批次中的对应矩阵相乘。

现在让我们应用softmax：

```python
import torch.nn.functional as F

weights = F.softmax(scores, dim=-1)
weights.sum(dim=-1)
tensor([[1., 1., 1., 1., 1.]], grad_fn=<SumBackward1>)
```

最后一步是将注意力权重与值相乘：

```python
attn_outputs = torch.bmm(weights, value)
attn_outputs.shape
torch.Size([1, 5, 768])
```

就是这样——我们已经完成了实现简化版自注意力的所有步骤！请注意，整个过程只是两次矩阵乘法和一个softmax，所以你可以将"自注意力"看作一种巧妙的平均形式。

让我们将这些步骤封装成一个函数，以便后续使用：

```python
def scaled_dot_product_attention(query, key, value):
    dim_k = query.size(-1)
    scores = torch.bmm(query, key.transpose(1, 2)) / sqrt(dim_k)
    weights = F.softmax(scores, dim=-1)
    return torch.bmm(weights, value)
```

我们的注意力机制在查询和键向量相等时，会为上下文中的相同单词分配非常大的分数，特别是当前单词本身：查询与自身的点积始终为1。但在实践中，一个单词的含义会更好地由上下文中的互补单词来补充，而不是由相同的单词来补充——例如，"flies"的含义通过整合"time"和"arrow"的信息来定义，比再次提及"flies"要好。我们如何促进这种行为呢？

让我们允许模型通过使用三个不同的线性投影，将初始词元向量投影到三个不同的空间中，从而为词元的查询、键和值创建一组不同的向量。

## 多头注意力

在我们的简单示例中，我们只是"原样"使用嵌入来计算注意力分数和权重，但这远非全部。在实践中，自注意力层对每个嵌入应用三个独立的线性变换，以生成查询、键和值向量。这些变换将嵌入进行投影，每个投影都拥有自己的一组可学习参数，这使得自注意力层能够专注于序列的不同语义方面。

事实证明，拥有*多组*线性投影也是有益的，每一组代表一个所谓的*注意力头*。由此产生的*多头注意力层*如图3-5所示。但为什么我们需要多个注意力头呢？原因在于，单个头的softmax往往主要关注相似性的一个方面。拥有多个头可以让模型同时关注多个方面。例如，一个头可以专注于主谓互动，而另一个头则寻找附近的形容词。显然，我们不是将这些关系手工设计到模型中，而是完全从数据中学习。如果你熟悉计算机视觉模型，你可能会看到它与卷积神经网络中滤波器的相似之处，其中一个滤波器可能负责检测人脸，而另一个则在图像中寻找汽车的轮子。

![图3-5. 多头注意力](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_108_0.png)

让我们通过首先编写一个单注意力头来实现这一层：

```python
class AttentionHead(nn.Module):
    def __init__(self, embed_dim, head_dim):
        super().__init__()
        self.q = nn.Linear(embed_dim, head_dim)
        self.k = nn.Linear(embed_dim, head_dim)
        self.v = nn.Linear(embed_dim, head_dim)

    def forward(self, hidden_state):
        attn_outputs = scaled_dot_product_attention(
            self.q(hidden_state), self.k(hidden_state), self.v(hidden_state))
        return attn_outputs
```

这里我们初始化了三个独立的线性层，它们对嵌入向量应用矩阵乘法，生成形状为`[batch_size, seq_len, head_dim]`的张量，其中`head_dim`是我们投影到的维度数。虽然`head_dim`不必小于词元的嵌入维度数（`embed_dim`），但在实践中，它通常被选择为`embed_dim`的倍数，以便每个头的计算量保持恒定。例如，BERT有12个注意力头，因此每个头的维度是768 / 12 = 64。

现在我们有了一个单注意力头，我们可以将每个头的输出连接起来，以实现完整的多头注意力层：

```python
class MultiHeadAttention(nn.Module):
    def __init__(self, config):
        super().__init__()
        embed_dim = config.hidden_size
        num_heads = config.num_attention_heads
        head_dim = embed_dim // num_heads
        self.heads = nn.ModuleList(
            [AttentionHead(embed_dim, head_dim) for _ in range(num_heads)]
        )
        self.output_linear = nn.Linear(embed_dim, embed_dim)

    def forward(self, hidden_state):
        x = torch.cat([h(hidden_state) for h in self.heads], dim=-1)
        x = self.output_linear(x)
        return x
```

请注意，来自注意力头的连接输出也会通过一个最终的线性层，以产生一个形状为`[batch_size, seq_len, hidden_dim]`的输出张量，该张量适用于下游的前馈网络。为了确认，让我们看看多头注意力层是否产生了我们输入的预期形状。我们在初始化`MultiHeadAttention`模块时，传递了我们之前从预训练BERT模型加载的配置。这确保了我们使用与BERT相同的设置：

```python
multihead_attn = MultiHeadAttention(config)
attn_output = multihead_attn(inputs_embeds)
attn_output.size()
torch.Size([1, 5, 768])
```

它工作了！为了结束关于注意力的这一节，让我们再次使用`BertViz`来可视化单词"flies"的两种不同用法的注意力。这里我们可以使用`BertViz`的`head_view()`函数，通过计算预训练检查点的注意力并指出句子边界的位置：

```python
from bertviz import head_view
from transformers import AutoModel

model = AutoModel.from_pretrained(model_ckpt, output_attentions=True)
sentence_a = "time flies like an arrow"
sentence_b = "fruit flies like a banana"
viz_inputs = tokenizer(sentence_a, sentence_b, return_tensors='pt')
attention = model(**viz_inputs).attentions
sentence_b_start = (viz_inputs.token_type_ids == 0).sum(dim=1)
tokens = tokenizer.convert_ids_to_tokens(viz_inputs.input_ids[0])
head_view(attention, tokens, sentence_b_start, heads=[8])
```

![注意力权重可视化](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_111_0.png)

此可视化将注意力权重显示为连接正在更新其嵌入的词元（左侧）与每个被关注的单词（右侧）的线条。线条的强度表示注意力权重的强度，深色线条代表接近1的值，浅色线条代表接近0的值。

在这个例子中，输入由两个句子组成，`[CLS]`和`[SEP]`词元是我们在第2章中遇到的BERT分词器中的特殊词元。从可视化中我们可以看到的一点是，属于同一句子的单词之间的注意力权重最强，这表明BERT能够识别出它应该关注同一句子中的单词。然而，对于单词"flies"，我们可以看到BERT在第一个句子中识别出"arrow"是重要的，在第二个句子中识别出"fruit"和"banana"是重要的。这些注意力权重允许模型根据"flies"出现的上下文，区分其作为动词或名词的用法！

现在我们已经介绍了注意力，让我们来看看实现编码器层中缺失的部分：逐位置前馈网络。

### 前馈层

编码器和解码器中的前馈子层只是一个简单的两层全连接神经网络，但有一个特点：它不是将整个嵌入序列作为一个向量来处理，而是*独立地*处理每个嵌入。因此，这一层通常被称为*逐位置前馈层*。你可能也会看到它被称为核大小为一的一维卷积，这通常是有计算机视觉背景的人的说法（例如，OpenAI GPT代码库就使用了这种命名法）。文献中的一个经验法则是，第一层的隐藏大小是嵌入大小的四倍，并且最常使用GELU激活函数。据推测，这是大部分容量和记忆发生的地方，也是在扩展模型时最常被缩放的部分。我们可以将其作为一个简单的`nn.Module`实现如下：

```python
class FeedForward(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.linear_1 = nn.Linear(config.hidden_size, config.intermediate_size)
        self.linear_2 = nn.Linear(config.intermediate_size, config.hidden_size)
        self.gelu = nn.GELU()
        self.dropout = nn.Dropout(config.hidden_dropout_prob)

    def forward(self, x):
        x = self.linear_1(x)
        x = self.gelu(x)
        x = self.linear_2(x)
        x = self.dropout(x)
        return x
```

请注意，像`nn.Linear`这样的前馈层通常应用于形状为`(batch_size, input_dim)`的张量，它独立地作用于批处理维度的每个元素。实际上，除了最后一个维度外，任何维度都是如此，因此当我们传递一个形状为`(batch_size, seq_len, hidden_dim)`的张量时，该层会独立地应用于批处理和序列中的所有词元嵌入，这正是我们想要的。让我们通过传递注意力输出来测试这一点：

```python
feed_forward = FeedForward(config)
ff_outputs = feed_forward(attn_outputs)
ff_outputs.size()
```

```
torch.Size([1, 5, 768])
```

我们现在拥有了构建一个完整Transformer编码器层的所有组件！唯一需要决定的是在哪里放置跳跃连接和层归一化。让我们看看这如何影响模型架构。

## 添加层归一化

如前所述，Transformer架构使用了*层归一化*和*跳跃连接*。前者将批次中的每个输入归一化为零均值和单位方差。跳跃连接将张量不经过处理直接传递到模型的下一层，并将其与处理后的张量相加。在Transformer的编码器或解码器层中放置层归一化时，文献中主要有两种选择：

*后置层归一化*

这是Transformer论文中使用的安排；它将层归一化放置在跳跃连接之间。这种安排从头开始训练比较棘手，因为梯度可能会发散。因此，你经常会看到一个称为*学习率预热*的概念，即在训练期间将学习率从一个小值逐渐增加到某个最大值。

*前置层归一化*

这是文献中最常见的安排；它将层归一化放置在跳跃连接的范围内。这在训练过程中往往更加稳定，并且通常不需要任何学习率预热。

这两种安排的区别如图3-6所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_115_0.png)

我们将使用第二种安排，因此我们可以简单地将我们的构建模块组合如下：

```python
class TransformerEncoderLayer(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.layer_norm_1 = nn.LayerNorm(config.hidden_size)
        self.layer_norm_2 = nn.LayerNorm(config.hidden_size)
        self.attention = MultiHeadAttention(config)
        self.feed_forward = FeedForward(config)

    def forward(self, x):
        # Apply layer normalization and then copy input into query, key, value
        hidden_state = self.layer_norm_1(x)
        # Apply attention with a skip connection
        x = x + self.attention(hidden_state)
        # Apply feed-forward layer with a skip connection
        x = x + self.feed_forward(self.layer_norm_2(x))
        return x
```

现在让我们用我们的输入嵌入来测试这个：

```python
encoder_layer = TransformerEncoderLayer(config)
inputs_embeds.shape, encoder_layer(inputs_embeds).size()
```


现在我们了解了 SentencePiece 的工作原理，让我们看看如何将我们的简单示例编码为适合命名实体识别的形式。首先要做的是加载带有标记分类头的预训练模型。但与其直接从 🤗 Transformers 加载这个头，我们将自己构建它！通过更深入地了解 🤗 Transformers API，我们只需几个步骤就能做到这一点。

## 用于命名实体识别的 Transformers

在第 2 章中，我们看到对于文本分类，BERT 使用特殊的 `[CLS]` 标记来表示整个文本序列。然后，这个表示通过一个全连接或密集层，输出所有离散标签值的分布，如图 4-2 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_146_0.png)

BERT 和其他仅编码器的 Transformer 对于命名实体识别采用类似的方法，不同之处在于每个输入标记的表示被输入到同一个全连接层，以输出该标记的实体。因此，命名实体识别通常被构建为一个标记分类任务。该过程看起来类似于图 4-3 中的图表。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_146_1.png)

到目前为止一切顺利，但如何在标记分类任务中处理子词呢？例如，图 4-3 中的名字"Christa"被分词为子词"Chr"和"##ista"，那么应该将 `B-PER` 标签分配给哪一个（或哪些）呢？

在 BERT 论文中，⁵ 作者将此标签分配给第一个子词（在我们的例子中是"Chr"），并忽略后续的子词（"##ista"）。这是我们将在此采用的约定，我们将用 `IGN` 表示被忽略的子词。我们稍后可以在后处理步骤中轻松地将第一个子词的预测标签传播到后续子词。我们也可以选择通过分配 `B-LOC` 标签的副本来包含"##ista"子词的表示，但这违反了 `IOB2` 格式。

幸运的是，我们在 BERT 中看到的所有架构方面都适用于 XLM-R，因为它的架构基于 RoBERTa，而 RoBERTa 与 BERT 完全相同！接下来，我们将看到 🤗 Transformers 如何通过微小的修改支持许多其他任务。

## Transformers 模型类的剖析

🤗 Transformers 围绕每种架构和任务的专用类进行组织。与不同任务相关的模型类按照 `<ModelName>For<Task>` 约定命名，或者在使用 `AutoModel` 类时使用 `AutoModelFor<Task>`。

然而，这种方法有其局限性，为了激励更深入地了解 🤗 Transformers API，请考虑以下场景。假设你有一个绝妙的想法，想用 Transformer 模型解决一个你思考已久的 NLP 问题。于是你与老板安排了一次会议，并通过精心制作的 PowerPoint 演示文稿，提出如果你能最终解决这个问题，就能增加部门的收入。老板对你丰富多彩的演示和关于利润的谈话印象深刻，慷慨地同意给你一周时间来构建一个概念验证。对结果感到满意，你立即开始工作。你启动 GPU 并打开一个笔记本。你执行 `from transformers import BertForTaskXY`（注意 `TaskXY` 是你想解决的虚构任务），然后你的脸色变了，可怕的红色充满了你的屏幕：`ImportError: cannot import name BertForTaskXY`。哦不，没有适合你用例的 BERT 模型！如果你必须自己实现整个模型，如何在一周内完成项目？！你甚至应该从哪里开始？

不要惊慌！🤗 Transformers 旨在使你能够轻松地扩展现有模型以适应你的特定用例。你可以加载预训练模型的权重，并且可以访问特定任务的辅助函数。这让你能够以非常小的开销为特定目标构建自定义模型。在本节中，我们将看到如何实现我们自己的自定义模型。

## 主体和头部

使 🤗 Transformers 如此通用的主要概念是将架构分为*主体*和*头部*（正如我们在[第 1 章](https://example.com)中看到的）。我们已经看到，当我们从预训练任务切换到下游任务时，我们需要将模型的最后一层替换为适合该任务的层。这最后一层被称为模型头部；它是*特定于任务*的部分。模型的其余部分被称为主体；它包括*与任务无关*的标记嵌入和 Transformer 层。这种结构也反映在 🤗 Transformers 代码中：模型的主体在 `BertModel` 或 `GPT2Model` 等类中实现，这些类返回最后一层的隐藏状态。特定于任务的模型，如 `BertForMaskedLM` 或 `BertForSequenceClassification`，使用基础模型并在隐藏状态之上添加必要的头部，如[图 4-4](#figure-4-4) 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_149_0.png)

正如我们接下来将看到的，这种主体和头部的分离允许我们为任何任务构建自定义头部，并将其安装在预训练模型之上。

## 为标记分类创建自定义模型

让我们通过构建一个用于 XLM-R 的自定义标记分类头部的练习。由于 XLM-R 使用与 RoBERTa 相同的模型架构，我们将使用 RoBERTa 作为基础模型，但会添加特定于 XLM-R 的设置。请注意，这是一个教育性练习，旨在向你展示如何为自己的任务构建自定义模型。对于标记分类，已经存在一个 `XLMRobertaForTokenClassification` 类，你可以从 🤗 Transformers 导入。如果你愿意，可以跳到下一节并直接使用它。

首先，我们需要一个数据结构来表示我们的 XLM-R NER 标记器。作为初步猜测，我们需要一个配置对象来初始化模型，以及一个 `forward()` 函数来生成输出。让我们继续构建用于标记分类的 XLM-R 类：

```python
import torch.nn as nn

from transformers import XLMRobertaConfig

from transformers.modeling_outputs import TokenClassifierOutput

from transformers.models.roberta.modeling_roberta import RobertaModel

from transformers.models.roberta.modeling_roberta import RobertaPreTrainedModel

class XLMRobertaForTokenClassification(RobertaPreTrainedModel):

    config_class = XLMRobertaConfig

    def __init__(self, config):

        super().__init__(config)

        self.num_labels = config.num_labels

        # Load model body

        self.roberta = RobertaModel(config, add_pooling_layer=False)

        # Set up token classification head

        self.dropout = nn.Dropout(config.hidden_dropout_prob)

        self.classifier = nn.Linear(config.hidden_size, config.num_labels)

        # Load and initialize weights

        self.init_weights()

    def forward(self, input_ids=None, attention_mask=None, token_type_ids=None,

                labels=None, **kwargs):

        # Use model body to get encoder representations

        outputs = self.roberta(input_ids, attention_mask=attention_mask,

                               token_type_ids=token_type_ids, **kwargs)

        # Apply classifier to encoder representation

        sequence_output = self.dropout(outputs[0])

        logits = self.classifier(sequence_output)

        # Calculate losses

        loss = None

        if labels is not None:

            loss_fct = nn.CrossEntropyLoss()

            loss = loss_fct(logits.view(-1, self.num_labels), labels.view(-1))

        # Return model output object

        return TokenClassifierOutput(loss=loss, logits=logits,

                                     hidden_states=outputs.hidden_states,

                                     attentions=outputs.attentions)
```

`config_class` 确保在初始化新模型时使用标准的 XLM-R 设置。如果你想更改默认参数，可以通过覆盖配置中的默认设置来实现。通过 `super()` 方法，我们调用 `RobertaPreTrainedModel` 类的初始化函数。这个抽象类处理预训练权重的初始化或加载。然后我们加载模型主体，即 `RobertaModel`，并用我们自己的分类头部（由一个 dropout 层和一个标准的前馈层组成）对其进行扩展。请注意，我们设置 `add_pooling_layer=False` 以确保返回所有隐藏状态，而不仅仅是与 `[CLS]` 标记相关的那个。最后，我们通过调用从 `RobertaPreTrainedModel` 继承的 `init_weights()` 方法来初始化所有权重，该方法将加载模型主体的预训练权重，并随机初始化我们的标记分类头部的权重。

剩下的唯一事情就是定义模型在 `forward()` 方法的前向传播中应该做什么。在前向传播期间，数据首先通过模型主体。有许多输入变量，但唯一目前我们需要的是 `input_ids` 和 `attention_mask`。模型主体输出中的隐藏状态，随后会通过 dropout 层和分类层。如果在前向传播中也提供了标签，我们可以直接计算损失。如果存在注意力掩码，我们需要做更多工作以确保只计算未被掩码的 token 的损失。最后，我们将所有输出包装在一个 `TokenClassifierOutput` 对象中，该对象允许我们像之前章节中熟悉的命名元组一样访问其中的元素。

通过实现一个简单类的两个函数，我们就可以构建自己的自定义 Transformer 模型。并且由于我们继承自 `PreTrainedModel`，我们立即获得了所有有用的 🤗 Transformers 实用工具，例如 `from_pretrained()`！让我们看看如何将预训练权重加载到我们的自定义模型中。

## 加载自定义模型

现在我们准备好加载我们的 token 分类模型了。除了模型名称外，我们还需要提供一些额外信息，包括用于标记每个实体的标签，以及每个标签到 ID 的映射（反之亦然）。所有这些信息都可以从我们的 `tags` 变量中推导出来，它是一个 `ClassLabel` 对象，具有一个 `names` 属性，我们可以用它来推导映射关系：

```python
index2tag = {idx: tag for idx, tag in enumerate(tags.names)}

tag2index = {tag: idx for idx, tag in enumerate(tags.names)}
```

我们将这些映射和 `tags.num_classes` 属性存储在我们在第 3 章遇到的 `AutoConfig` 对象中。将关键字参数传递给 `from_pretrained()` 方法会覆盖默认值：

```python
from transformers import AutoConfig

xlmr_config = AutoConfig.from_pretrained(xlmr_model_name,

                                        num_labels=tags.num_classes,

                                        id2label=index2tag, label2id=tag2index)
```

`AutoConfig` 类包含模型架构的蓝图。当我们使用 `AutoModel.from_pretrained(model_ckpt)` 加载模型时，与该模型关联的配置文件会自动下载。但是，如果我们想修改诸如类别数量或标签名称之类的内容，那么我们可以先使用我们想要自定义的参数加载配置。

现在，我们可以像往常一样使用 `from_pretrained()` 函数加载模型权重，并附带额外的 `config` 参数。请注意，我们在自定义模型类中没有实现加载预训练权重；通过继承自 `RobertaPreTrainedModel`，我们免费获得了这个功能：

```python
import torch

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

xlmr_model = (XLMRobertaForTokenClassification

              .from_pretrained(xlmr_model_name, config=xlmr_config)

              .to(device))
```

为了快速检查我们是否正确初始化了分词器和模型，让我们在已知实体的小序列上测试预测：

```python
input_ids = xlmr_tokenizer.encode(text, return_tensors="pt")

pd.DataFrame([xlmr_tokens, input_ids[0].numpy()], index=["Tokens", "Input IDs"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Tokens | `<s>` | `_Jack` | `_Spar` | `row` | `_love` | `s` | `_N` |
| Input IDs | 0 | 21763 | 37456 | 15555 | 5161 | 7 | 235 |

如你所见，起始 `<s>` 和结束 `</s>` token 分别被赋予了 ID 0 和 2。
最后，我们需要将输入传递给模型，并通过取 argmax 来提取预测结果，以获得每个 token 最可能的类别：

```python
outputs = xlmr_model(input_ids.to(device)).logits

predictions = torch.argmax(outputs, dim=-1)

print(f"Number of tokens in sequence: {len(xlmr_tokens)}")

print(f"Shape of outputs: {outputs.shape}")
```

Number of tokens in sequence: 10
Shape of outputs: torch.Size([1, 10, 7])

这里我们看到 logits 的形状是 `[batch_size, num_tokens, num_tags]`，每个 token 在七个可能的 NER 标签中都有一个 logit 值。通过遍历序列，我们可以快速查看预训练模型的预测结果：

```python
preds = [tags.names[p] for p in predictions[0].cpu().numpy()]

pd.DataFrame([xlmr_tokens, preds], index=["Tokens", "Tags"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Tokens | `<s>` | `_Jack` | `_Spar` | `row` | `_love` | `s` | `_N` |
| Tags | O | I-LOC | B-LOC | B-LOC | O | I-LOC | O |

毫不奇怪，我们随机初始化的 token 分类层效果不尽如人意；让我们在一些有标签的数据上进行微调以使其更好！在这样做之前，让我们将前面的步骤包装成一个辅助函数以备后用：

```python
def tag_text(text, tags, model, tokenizer):

    # Get tokens with special characters

    tokens = tokenizer(text).tokens()

    # Encode the sequence into IDs

    input_ids = xlmr_tokenizer(text, return_tensors="pt").input_ids.to(device)

    # Get predictions as distribution over 7 possible classes

    outputs = model(input_ids)[0]

    # Take argmax to get most likely class per token
```


这有望提示模型预测单词“merci”的 token。我们在第 6 章使用 GPT-2 进行摘要时已经看到，在文本中添加“TL;DR”会提示模型生成摘要，而无需明确训练它这样做。GPT-3 论文的一个有趣发现是，大型语言模型能够有效地从提示中呈现的示例中学习——因此，前面的翻译示例可以添加几个英语到德语的示例，这将使模型在该任务上表现得更好。⁶

此外，作者发现，模型规模越大，它们使用上下文示例的能力就越强，从而带来显著的性能提升。尽管 GPT-3 规模的模型在生产中使用具有挑战性，但这是一个令人兴奋的新兴研究领域，人们已经构建了很酷的应用程序，例如一个自然语言 shell，其中命令以自然语言输入，并由 GPT-3 解析为 shell 命令。

使用带标签数据的另一种方法是创建提示和期望预测的示例，并在这些示例上继续训练语言模型。一种名为 ADAPET 的新方法使用了这种方法，并在各种任务上击败了 GPT-3，⁷ 使用生成的提示调整模型。Hugging Face 研究人员最近的工作表明，这种方法可能比微调自定义头部更节省数据。⁸

在本节中，我们简要介绍了如何充分利用我们拥有的少量带标签示例的各种方法。通常，除了带标签的示例外，我们还可以访问大量无标签数据；在下一节中，我们将讨论如何充分利用这些数据。

## 利用无标签数据

虽然能够获取大量高质量的有标签数据是训练分类器的最佳情况，但这并不意味着无标签数据毫无价值。想想我们使用的大多数模型的预训练过程：即使它们是在互联网上大多不相关的数据上训练的，我们仍然可以利用预训练的权重来处理各种文本的其他任务。这是自然语言处理中迁移学习的核心思想。自然地，如果下游任务与预训练文本具有相似的文本结构，迁移效果会更好。因此，如果我们能让预训练任务更接近下游目标，就有可能改善迁移效果。

让我们从具体用例的角度来思考这个问题：BERT是在BookCorpus和英文维基百科上预训练的，而包含代码和GitHub问题的文本在这些数据集中绝对是一个小众领域。如果我们从头开始预训练BERT，例如可以在所有GitHub问题的爬取数据上进行。然而，这将非常昂贵，而且BERT学到的许多语言方面对于GitHub问题仍然有效。那么，在从头重新训练和直接使用模型进行分类之间是否存在折中方案？答案是肯定的，这就是领域适应（我们在第7章的问答任务中也见过）。我们不必从头重新训练语言模型，而是可以在我们领域的数据上继续训练它。在这一步中，我们使用经典的掩码语言模型目标来预测被掩码的词语，这意味着我们不需要任何有标签的数据。之后，我们可以将适应后的模型作为分类器加载并进行微调，从而利用无标签数据。

领域适应的妙处在于，与有标签数据相比，无标签数据通常非常丰富。此外，适应后的模型可以重复用于多种用例。想象一下，你想构建一个电子邮件分类器，并对所有历史电子邮件应用领域适应。之后，你可以将同一模型用于命名实体识别或其他分类任务，如情感分析，因为这种方法与下游任务无关。

现在让我们看看微调预训练语言模型需要采取的步骤。

## 微调语言模型

在本节中，我们将使用掩码语言建模在数据集的无标签部分上微调预训练的BERT模型。为此，我们只需要两个新概念：标记化数据时的额外步骤和一个特殊的数据整理器。让我们从标记化开始。

除了文本中的普通标记外，标记器还会向序列添加特殊标记，例如用于分类和下一句预测的`[CLS]`和`[SEP]`标记。当我们进行掩码语言建模时，我们希望确保不会训练模型也预测这些标记。因此，我们从损失中掩码它们，并且可以通过设置`return_special_tokens_mask=True`在标记化时获得掩码。让我们用这个设置重新标记文本：

```python
def tokenize(batch):
    return tokenizer(batch["text"], truncation=True,
                    max_length=128, return_special_tokens_mask=True)

ds_mlm = ds.map(tokenize, batched=True)
ds_mlm = ds_mlm.remove_columns(["labels", "text", "label_ids"])
```

开始掩码语言建模所缺少的是在输入序列中掩码标记并让目标标记出现在输出中的机制。一种方法是设置一个函数来掩码随机标记并为这些序列创建标签。但这会使数据集大小翻倍，因为我们还会在数据集中存储目标序列，并且这意味着每个epoch都会使用相同的序列掩码。

一个更优雅的解决方案是使用数据整理器。记住，数据整理器是构建数据集和模型调用之间桥梁的函数。从数据集中采样一个批次，数据整理器准备批次中的元素以馈送给模型。在我们遇到的最简单情况下，它只是将每个元素的张量连接成一个张量。在我们的案例中，我们可以用它来动态进行掩码和标签生成。这样我们就不需要存储标签，并且每次采样时都会获得新的掩码。此任务的数据整理器称为`DataCollatorForLanguageModeling`。我们用模型的标记器和通过`mlm_probability`参数指定的要掩码的标记比例来初始化它。我们将使用这个整理器掩码15%的标记，这遵循BERT论文中的程序：

```python
from transformers import DataCollatorForLanguageModeling, set_seed

data_collator = DataCollatorForLanguageModeling(tokenizer=tokenizer,
                                               mlm_probability=0.15)
```

让我们快速查看数据整理器的实际操作，看看它到底做了什么。为了在DataFrame中快速显示结果，我们将标记器和数据整理器的返回格式切换为NumPy：

```python
set_seed(3)
data_collator.return_tensors = "np"
inputs = tokenizer("Transformers are awesome!", return_tensors="np")
outputs = data_collator([{"input_ids": inputs["input_ids"][0]}])
pd.DataFrame({
    "Original tokens": tokenizer.convert_ids_to_tokens(inputs["input_ids"][0]),
    "Masked tokens": tokenizer.convert_ids_to_tokens(outputs["input_ids"][0]),
    "Original input_ids": original_input_ids,
    "Masked input_ids": masked_input_ids,
    "Labels": outputs["labels"][0]}).T
```

| | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 原始标记 | `[CLS]` | transformers | are | awesome | ! | `[SEP]` |
| 掩码标记 | `[CLS]` | transformers | are | awesome | `[MASK]` | `[SEP]` |
| 原始`input_ids` | 101 | 19081 | 2024 | 12476 | 999 | 102 |
| 掩码`input_ids` | 101 | 19081 | 2024 | 12476 | 103 | 102 |
| 标签 | -100 | -100 | -100 | -100 | 999 | -100 |

我们看到对应于感叹号的标记已被替换为掩码标记。此外，数据整理器返回了一个标签数组，对于原始标记是-100，对于掩码标记是标记ID。正如我们之前看到的，在计算损失时，包含-100的条目会被忽略。让我们将数据整理器的格式切换回PyTorch：

```python
data_collator.return_tensors = "pt"
```

有了标记器和数据整理器，我们就可以微调掩码语言模型了。我们像往常一样设置`TrainingArguments`和`Trainer`：

```python
from transformers import AutoModelForMaskedLM

training_args = TrainingArguments(
    output_dir=f"{model_ckpt}-issues-128", per_device_train_batch_size=32,
    logging_strategy="epoch", evaluation_strategy="epoch", save_strategy="no",
    num_train_epochs=16, push_to_hub=True, log_level="error", report_to="none")

trainer = Trainer(
    model=AutoModelForMaskedLM.from_pretrained("bert-base-uncased"),
    tokenizer=tokenizer, args=training_args, data_collator=data_collator,
    train_dataset=ds_mlm["unsup"], eval_dataset=ds_mlm["train"])

trainer.train()
trainer.push_to_hub("Training complete!")
```

我们可以访问训练器的日志历史来查看模型的训练和验证损失。所有日志都存储在`trainer.state.log_history`中，作为一个字典列表，我们可以轻松地将其加载到Pandas DataFrame中。由于训练和验证损失是在不同的步骤记录的，因此数据框中存在缺失值。因此，我们在绘制指标之前删除缺失值：

```python
df_log = pd.DataFrame(trainer.state.log_history)
(df_log.dropna(subset=["eval_loss"]).reset_index()["eval_loss"]
 .plot(label="Validation"))
df_log.dropna(subset=["loss"]).reset_index()["loss"].plot(label="Train")
plt.xlabel("Epochs")
plt.ylabel("Loss")
plt.legend(loc="upper right")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_361_0.png)

看起来训练和验证损失都显著下降了。所以让我们检查一下，当我们基于这个模型微调分类器时，是否也能看到改进。

## 微调分类器

现在我们将重复微调过程，但有一个细微差别：我们加载自己的自定义检查点：

```python
model_ckpt = f'{model_ckpt}-issues-128'
config = AutoConfig.from_pretrained(model_ckpt)
config.num_labels = len(all_labels)
config.problem_type = "multi_label_classification"

for train_slice in train_slices:
    model = AutoModelForSequenceClassification.from_pretrained(model_ckpt,
                                                              config=config)
    trainer = Trainer(
        model=model,
        tokenizer=tokenizer,
        args=training_args_fine_tune,
        compute_metrics=compute_metrics,
        train_dataset=ds_enc["train"].select(train_slice),
        eval_dataset=ds_enc["valid"],
    )
    trainer.train()
    pred = trainer.predict(ds_enc['test'])
    metrics = compute_metrics(pred)
    # DA 指领域自适应
    macro_scores['Fine-tune (DA)'].append(metrics['macro f1'])
    micro_scores['Fine-tune (DA)'].append(metrics['micro f1'])
```

将结果与基于原始 BERT 的微调进行比较，我们看到在低数据领域尤其获得了优势。在有更多标注数据可用的情况下，我们也获得了几个百分点的提升：

```python
plot_metrics(micro_scores, macro_scores, train_samples, "Fine-tune (DA)")
```

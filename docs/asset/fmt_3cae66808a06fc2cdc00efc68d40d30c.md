
`k, m = np.unravel_index(perf_micro.argmax(), perf_micro.shape)`

在测试集上获取预测：

```
_, samples = embs_train_tmp.get_nearest_examples_batch("embedding",
                                                      test_queries,
                                                      k=int(k))
y_pred = np.array([get_sample_preds(s, m) for s in samples])
```

评估预测。

## 使用FAISS进行高效相似性搜索

我们首次接触FAISS是在第7章，当时我们用它通过DPR嵌入向量来检索文档。这里我们将简要介绍FAISS库的工作原理，以及它为何是机器学习工具箱中的强大工具。

我们习惯于使用Google等搜索引擎在维基百科或网络等海量数据集上进行快速文本查询。当我们从文本转向嵌入向量时，我们希望保持这种性能；然而，用于加速文本查询的方法并不适用于嵌入向量。

为了加速文本搜索，我们通常会创建一个倒排索引，将术语映射到文档。倒排索引的工作原理类似于书末的索引：每个词都映射到它出现的页面（或在我们的情况下，是文档）。当我们稍后运行查询时，可以快速查找搜索词出现在哪些文档中。这种方法对离散对象（如单词）很有效，但对连续对象（如向量）则不适用。每个文档可能都有一个唯一的向量，因此索引永远不会与新向量匹配。我们需要寻找的是接近或相似的匹配，而不是精确匹配。

当我们想要在数据库中找到与查询向量最相似的向量时，理论上需要将查询向量与数据库中的每个`n`个向量进行比较。对于本章中的小型数据库来说这没有问题，但如果扩展到数千甚至数百万条目，每次查询都需要等待一段时间才能处理完成。

FAISS通过几种技巧解决了这个问题。主要思想是对数据集进行分区。如果我们只需要将查询向量与数据库的一个子集进行比较，就可以显著加快速度。但如果只是随机分区数据集，我们如何决定搜索哪个分区，以及如何保证找到最相似的条目？显然，必须有一个更好的解决方案：对数据集应用`k`-均值聚类！这将根据相似性将嵌入向量分组。此外，对于每个组，我们得到一个质心向量，即该组所有成员的平均值（图9-4）。

![](img/5a3afccbac19a77dd92544d26c81e0e9_306_0.png)

*图9-4. FAISS索引的结构：灰色点表示添加到索引的数据点，粗体黑点是通过k-means聚类找到的聚类中心，彩色区域表示属于某个聚类中心的区域*

有了这样的分组，在`n`个向量中搜索就容易多了：我们首先在`k`个质心中搜索与查询最相似的那个（`k`次比较），然后在组内搜索（`n/k`个元素需要比较）。这将比较次数从`n`减少到`k + n/k`。那么问题来了，`k`的最佳值是多少？如果`k`太小，每个组在第二步中仍然包含许多需要比较的样本；如果`k`太大，则需要搜索许多质心。寻找函数`f(k) = k + n/k`关于`k`的最小值，我们发现`k = sqrt(n)`。实际上，我们可以用下面的图形来可视化这一点，其中`n = 2^20`。

![](img/5a3afccbac19a77dd92544d26c81e0e9_307_0.png)

在图中，你可以看到比较次数作为聚类数量的函数。我们正在寻找这个函数的最小值，即需要进行最少比较次数的地方。我们可以看到最小值正好在我们预期的地方，即`sqrt(2^20) = 2^10 = 1,024`。

除了通过分区加速查询外，FAISS还允许你利用GPU进一步加速。如果内存成为问题，还有几种选项可以通过高级量化方案压缩向量。如果你想在项目中使用FAISS，该仓库有一个简单的[指南](https://github.com/facebookresearch/faiss/wiki)，帮助你为用例选择合适的方法。

使用FAISS的最大项目之一是[Facebook](https://ai.facebook.com/)创建的CCMatrix语料库。作者使用多语言嵌入向量在不同语言中查找平行句子。这个庞大的语料库随后被用来训练[M2M100](https://ai.facebook.com/blog/introducing-many-to-many-multilingual-machine-translation/)，一个能够直接在100种语言之间进行翻译的大型机器翻译模型。

# 微调标准Transformer

如果我们有标注数据，也可以尝试显而易见的方法：直接微调预训练的Transformer模型。在本节中，我们将使用标准的BERT检查点作为起点。稍后，我们将看到微调语言模型对性能的影响。

![](img/5a3afccbac19a77dd92544d26c81e0e9_308_0.png)

对于许多应用，从预训练的类BERT模型开始是个好主意。然而，如果你的语料库领域与预训练语料库（通常是维基百科）差异显著，你应该探索Hugging Face Hub上可用的许多模型。很可能已经有人在你的领域预训练了一个模型！

让我们从加载预训练的分词器开始，对数据集进行分词，并删除训练和评估不需要的列：

```python
import torch
from transformers import (AutoTokenizer, AutoConfig,
                         AutoModelForSequenceClassification)

model_ckpt = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)

def tokenize(batch):
    return tokenizer(batch["text"], truncation=True, max_length=128)

ds_enc = ds.map(tokenize, batched=True)
ds_enc = ds_enc.remove_columns(['labels', 'text'])
```

多标签损失函数期望标签为浮点类型，因为它也允许类别概率而不仅仅是离散标签。因此，我们需要更改`label_ids`列的类型。由于逐元素更改列格式与Arrow的类型化格式不太兼容，我们将采用一个小变通方法。首先，我们创建一个包含标签的新列。该列的格式从第一个元素推断。然后我们删除原始列，并将新列重命名以替代原始列：

```python
ds_enc.set_format("torch")
ds_enc = ds_enc.map(lambda x: {"label_ids_f": x["label_ids"].to(torch.float)},
                   remove_columns=["label_ids"])
ds_enc = ds_enc.rename_column("label_ids_f", "label_ids")
```

由于训练数据有限，我们很可能会很快过拟合，因此我们设置`load_best_model_at_end=True`，并根据微平均`F1`分数选择最佳模型：

```python
from transformers import Trainer, TrainingArguments

training_args_fine_tune = TrainingArguments(
    output_dir="./results", num_train_epochs=20, learning_rate=3e-5,
    lr_scheduler_type='constant', per_device_train_batch_size=4,
    per_device_eval_batch_size=32, weight_decay=0.0,
    evaluation_strategy="epoch", save_strategy="epoch", logging_strategy="epoch",
    load_best_model_at_end=True, metric_for_best_model='micro f1',
    save_total_limit=1, log_level='error')
```

我们需要`F1`分数来选择最佳模型，因此需要确保在评估过程中计算该分数。由于模型返回的是logits，我们首先需要用sigmoid函数对预测结果进行归一化，然后通过简单阈值将其二值化。接着从分类报告中提取我们关注的分数：

```python
from scipy.special import expit as sigmoid

def compute_metrics(pred):
    y_true = pred.label_ids
    y_pred = sigmoid(pred.predictions)
    y_pred = (y_pred > 0.5).astype(float)
    clf_dict = classification_report(y_true, y_pred, target_names=all_labels,
                                    zero_division=0, output_dict=True)
    return {"micro f1": clf_dict["micro avg"]["f1-score"],
            "macro f1": clf_dict["macro avg"]["f1-score"]}
```

现在我们准备开始行动！对于每个训练集切片，我们从头训练一个分类器，在训练循环结束时加载最佳模型，并将测试集上的结果存储起来：

```python
config = AutoConfig.from_pretrained(model_ckpt)
config.num_labels = len(all_labels)
config.problem_type = "multi_label_classification"

for train_slice in train_slices:
    model = AutoModelForSequenceClassification.from_pretrained(model_ckpt,
                                                               config=config)
    trainer = Trainer(
        model=model, tokenizer=tokenizer,
        args=training_args_fine_tune,
        compute_metrics=compute_metrics,
        train_dataset=ds_enc["train"].select(train_slice),
        eval_dataset=ds_enc["valid"],)
    trainer.train()
    pred = trainer.predict(ds_enc["test"])
    metrics = compute_metrics(pred)
    macro_scores["Fine-tune (vanilla)"].append(metrics["macro f1"])
    micro_scores["Fine-tune (vanilla)"].append(metrics["micro f1"])
plot_metrics(micro_scores, macro_scores, train_samples, "Fine-tune (vanilla)")
```

![](img/5a3afccbac19a77dd92544d26c81e0e9_310_0.png)

![](img/5a3afccbac19a77dd92544d26c81e0e9_310_1.png)

首先我们看到，当有大约64个样本时，仅仅在数据集上微调一个标准的BERT模型就能取得有竞争力的结果。我们还看到，在此之前行为有些不稳定，这同样是由于在小样本上训练模型，其中某些标签可能分布极不平衡。在利用数据集的无标签部分之前，让我们快速了解另一种在少样本领域使用语言模型的有前景的方法。

### 基于提示的上下文学习与少样本学习

我们在本章前面看到，可以使用像BERT或GPT-2这样的语言模型，通过使用提示并解析模型的token预测来将其适配到监督任务。这与添加特定任务头部并调整模型参数以适应任务的经典方法不同。优点是这种方法不需要任何训练数据，但缺点是如果我们有标签数据，似乎无法利用它。存在一个我们可以有时利用的中间地带，称为*上下文*或*少样本学习*。

为了说明这个概念，考虑一个英法翻译任务。在零样本范式中，我们可能会构建如下提示：

```python
prompt = """\nTranslate English to French:
thanks =>
"""
```

这有望提示模型预测单词“merci”的token。我们在第6章使用GPT-2进行摘要时已经看到，在文本中添加“TL;DR”会提示模型生成摘要，而无需显式训练。GPT-3论文的一个有趣发现是，大型语言模型能够有效地从提示中呈现的示例中学习——因此，前面的翻译示例可以添加几个英德翻译示例，这将使模型在该任务上表现得更好。⁶

此外，作者发现，模型规模越大，它们利用上下文示例的能力就越强，从而带来显著的性能提升。尽管GPT-3规模的模型在生产中使用具有挑战性，但这是一个令人兴奋的新兴研究领域，人们已经构建了很酷的应用程序，例如一个自然语言shell，其中命令以自然语言输入，并由GPT-3解析为shell命令。

使用标签数据的另一种方法是创建提示和期望预测的示例，并在这些示例上继续训练语言模型。一种名为ADAPET的新方法采用了这种方法，并在各种任务上击败了GPT-3，⁷ 使用生成的提示调整模型。Hugging Face研究人员最近的工作表明，这种方法可能比微调自定义头部更节省数据。⁸

⁶ T. Brown et al., “Language Models Are Few-Shot Learners”, (2020).
⁷ D. Tam et al., “Improving and Simplifying Pattern Exploiting Training”, (2021).
⁸ T. Le Scao and A.M. Rush, “How Many Data Points Is a Prompt Worth?”, (2021).

在本节中，我们简要了解了如何充分利用我们拥有的少量标记示例。通常，除了标记示例之外，我们还可以访问大量无标签数据；在下一节中，我们将讨论如何充分利用这些数据。

### 利用无标签数据

虽然能够访问大量高质量的标记数据是训练分类器的最佳情况，但这并不意味着无标签数据毫无价值。想想我们使用的大多数模型的预训练：尽管它们是在互联网上大多不相关的数据上训练的，但我们可以利用预训练权重在各种文本上执行其他任务。这是自然语言处理中迁移学习的核心思想。自然，如果下游任务与预训练文本具有相似的文本结构，迁移效果会更好，因此如果我们能使预训练任务更接近下游目标，我们可能可以改进迁移。

让我们从我们的具体用例来思考这个问题：BERT是在BookCorpus和英文维基百科上预训练的，包含代码和GitHub issues的文本在这些数据集中绝对是一个小众领域。如果我们从头开始预训练BERT，我们可以在所有GitHub issues的爬取数据上进行。然而，这将非常昂贵，而且BERT学到的许多语言方面对于GitHub issues仍然有效。那么，在从头重新训练和直接使用模型进行分类之间是否存在中间地带？是的，它被称为领域适应（我们在第7章的问答中也见过）。我们不必从头重新训练语言模型，而是可以在来自我们领域的数据上继续训练它。在这一步中，我们使用经典的掩码语言建模目标，这意味着我们不需要任何标记数据。之后，我们可以将适应后的模型作为分类器加载并进行微调，从而利用无标签数据。

领域适应的美妙之处在于，与标记数据相比，无标签数据通常非常丰富。此外，适应后的模型可以重用于许多用例。想象一下，你想构建一个电子邮件分类器，并对所有历史电子邮件进行领域适应。你以后可以将相同的模型用于命名实体识别或另一个分类任务，如情感分析，因为这种方法与下游任务无关。

现在让我们看看微调预训练语言模型需要采取的步骤。

#### 微调语言模型

在本节中，我们将使用掩码语言建模在数据集的无标签部分上微调预训练的BERT模型。为此，我们只需要两个新概念：标记化数据时的额外步骤和一个特殊的数据整理器。让我们从标记化开始。

除了文本中的普通token外，标记器还会向序列添加特殊token，例如用于分类和下一句预测的`[CLS]`和`[SEP]`token。当我们进行掩码语言建模时，我们希望确保不会训练模型也预测这些token。为此，我们将它们从损失中屏蔽掉，我们可以通过设置`return_special_tokens_mask=True`在标记化时获得掩码。让我们用这个设置重新标记文本：

```python
def tokenize(batch):
    return tokenizer(batch["text"], truncation=True,
                    max_length=128, return_special_tokens_mask=True)

ds_mlm = ds.map(tokenize, batched=True)
ds_mlm = ds_mlm.remove_columns(["labels", "text", "label_ids"])
```

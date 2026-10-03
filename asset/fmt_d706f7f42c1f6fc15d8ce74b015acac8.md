
注意我们指定了`skip_incorrect_retrieval=False`。这是为了确保检索器始终将上下文传递给阅读器（如 SQuAD 评估中那样）。现在我们已经让每个问题都通过了阅读器，让我们打印分数：

```python
def plot_reader_eval(reader_eval):
    fig, ax = plt.subplots()
    df = pd.DataFrame.from_dict(reader_eval)
    df.plot(kind="bar", ylabel="Score", rot=0, ax=ax)
    ax.set_xticklabels(["EM", "F1"])
    plt.legend(loc='upper left')
    plt.show()

plot_reader_eval(reader_eval)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_251_0.png)

好的，看起来微调后的模型在 SubjQA 上的表现明显差于在 SQuAD 2.0 上的表现，其中 MiniLM 分别实现了 76.1 和 79.5 的 EM 和 $F_1$ 分数。性能下降的一个原因是客户评论与生成 SQuAD 2.0 数据集的维基百科文章有很大不同，而且它们使用的语言通常是非正式的。另一个因素可能是我们数据集固有的主观性，其中问题和答案都与维基百科中包含的事实信息不同。让我们看看如何通过领域适应在数据集上微调模型以获得更好的结果。

## 领域适应

尽管在 SQuAD 上微调的模型通常能很好地泛化到其他领域，但我们已经看到，对于 SubjQA，我们模型的 EM 和 $F_1$ 分数比 SQuAD 差很多。这种泛化失败也在其他抽取式 QA 数据集中被观察到，并被理解为 transformer 模型特别容易过拟合到 SQuAD 的证据。¹⁵ 改进阅读器最直接的方法是在 SubjQA 训练集上进一步微调我们的 MiniLM 模型。`FARMReader` 有一个为此目的设计的 `train()` 方法，并期望数据采用 SQuAD JSON 格式，其中所有问题-答案对按项目分组，如图 7-11 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_252_0.png)

这是一个相当复杂的数据格式，因此我们需要一些函数和一些 Pandas 技巧来帮助我们进行转换。我们需要做的第一件事是实现一个函数，该函数可以为每个产品 ID 创建关联的 `paragraphs` 数组。此数组中的每个元素包含一个上下文（即评论）和一个包含问题-答案对的 `qas` 数组。这是一个构建 `paragraphs` 数组的函数：

```python
def create_paragraphs(df):
    paragraphs = []
    id2context = dict(zip(df["review_id"], df["context"]))
    for review_id, review in id2context.items():
        qas = []
        # Filter for all question-answer pairs about a specific context
        review_df = df.query(f"review_id == '{review_id}'")
        id2question = dict(zip(review_df["id"], review_df["question"]))
        # Build up the qas array
        for qid, question in id2question.items():
            # Filter for a single question ID
            question_df = df.query(f"id == '{qid}'").to_dict(orient="list")
            ans_start_idxs = question_df["answers.answer_start"][0].tolist()
            ans_text = question_df["answers.text"][0].tolist()
            # Fill answerable questions
            if len(ans_start_idxs):
                answers = [
                    {"text": text, "answer_start": answer_start}
                    for text, answer_start in zip(ans_text, ans_start_idxs)]
                is_impossible = False
            else:
                answers = []
                is_impossible = True
            # 将问答对添加到 qas 中
            qas.append({"question": question, "id": qid,
                        "is_impossible": is_impossible, "answers": answers})
        # 将上下文和问答对添加到 paragraphs 中
        paragraphs.append({"qas": qas, "context": review})
    return paragraphs
```

现在，当我们将其应用于与单个产品 ID 关联的 DataFrame 的行时，我们得到了 SQuAD 格式：

```python
product = dfs["train"].query("title == 'B00001P4ZH'")
create_paragraphs(product)
```

```python
[{'qas': [{'question': '低音效果如何？',
    'id': '2543d296da9766d8d17d040ecc781699',
    'is_impossible': True,
    'answers': []}],
'context': '我曾用过Koss耳机……',
    'id': 'd476830bf9282e2b9033e2bb44bbb995',
    'is_impossible': False,
    'answers': [{'text': '低音如预期般薄弱', 'answer_start': 1302},
        {'text': '低音如预期般薄弱，即使调整了均衡器', 'answer_start': 1302}]}],
'context': '对于任何没有尝试过所有……'},
{'qas': [{'question': '低音效果如何？',
    'id': '455575557886d6dfeea5aa19577e5de4',
    'is_impossible': False,
    'answers': [{'text': '声音中唯一的缺点是低音', 'answer_start': 650}]}],
'context': "我曾用过许多低于100美元的耳机……"}]
```

最后一步是将此函数应用于每个划分的 DataFrame 中的每个产品 ID。以下 `convert_to_squad()` 函数完成了这个技巧，并将结果存储在 `electronics-{split}.json` 文件中：

```python
import json

def convert_to_squad(dfs):
    for split, df in dfs.items():
        subjqa_data = {}
        # 为每个产品ID创建 `paragraphs`
        groups = (df.groupby("title").apply(create_paragraphs)
            .to_frame(name="paragraphs").reset_index())
        subjqa_data["data"] = groups.to_dict(orient="records")
        # 将结果保存到磁盘
        with open(f"electronics-{split}.json", "w+", encoding="utf-8") as f:
            json.dump(subjqa_data, f)

convert_to_squad(dfs)
```

现在我们已经以正确的格式获得了划分，让我们通过指定训练集和验证集划分的位置以及微调模型的保存位置来微调我们的阅读器：

```python
train_filename = "electronics-train.json"
dev_filename = "electronics-validation.json"

reader.train(data_dir=".", use_gpu=True, n_epochs=1, batch_size=16,
              train_filename=train_filename, dev_filename=dev_filename)
```

阅读器微调完成后，现在让我们将其在测试集上的性能与我们的基线模型进行比较：

```python
reader_eval["Fine-tune on SQuAD + SubjQA"] = evaluate_reader(reader)
plot_reader_eval(reader_eval)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_254_0.png)

哇，领域适应使我们的 EM 分数提高了六倍，$F_1$ 分数也翻了一倍多！此时，你可能会想为什么我们不直接在 SubjQA 训练集上微调预训练语言模型。一个原因是 SubjQA 中只有 1,295 个训练样本，而 SQuAD 有超过 100,000 个，所以我们可能会遇到过拟合的挑战。尽管如此，让我们看看朴素微调会产生什么结果。为了公平比较，我们将使用与在 SQuAD 上微调基线相同的语言模型。和之前一样，我们将使用 `FARMReader` 加载模型：

```python
minilm_ckpt = "microsoft/MiniLM-L12-H384-uncased"
minilm_reader = FARMReader(model_name_or_path=minilm_ckpt, progress_bar=False,
                           max_seq_len=max_seq_length, doc_stride=doc_stride,
                           return_no_answer=True)
```

接下来，我们微调一个 epoch：

```python
minilm_reader.train(data_dir=".", use_gpu=True, n_epochs=1, batch_size=16,
                    train_filename=train_filename, dev_filename=dev_filename)
```

并包含在测试集上的评估：

```python
reader_eval["Fine-tune on SubjQA"] = evaluate_reader(minilm_reader)
plot_reader_eval(reader_eval)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_255_0.png)

我们可以看到，直接在 SubjQA 上微调语言模型的性能明显差于在 SQuAD 和 SubjQA 上微调。

> **警告**
>
> 处理小数据集时，评估 Transformer 模型的最佳实践是使用交叉验证，因为它们容易过拟合。你可以在 [FARM 仓库](https://github.com/deepset-ai/FARM) 中找到如何对 SQuAD 格式数据集进行交叉验证的示例。

## 评估整个问答流程

现在我们已经了解了如何单独评估阅读器和检索器组件，让我们将它们结合起来衡量我们流程的整体性能。为此，我们需要用阅读器及其评估节点来增强我们的检索器流程。我们看到在 `k = 10` 时几乎达到了完美的召回率，因此我们可以固定这个值并评估这对阅读器性能的影响（因为与 SQuAD 风格的评估相比，它现在每个查询会接收多个上下文）：

```python
# 初始化检索器流程
pipe = EvalRetrieverPipeline(es_retriever)
# 添加阅读器节点
eval_reader = EvalAnswers()
pipe.pipeline.add_node(component=reader, name="QAReader",
                      inputs=["EvalRetriever"])
pipe.pipeline.add_node(component=eval_reader, name="EvalReader",
                      inputs=["QAReader"])
# 评估！
run_pipeline(pipe)
# 从阅读器中提取指标
reader_eval["QA Pipeline (top-1)"] = {
    k:v for k,v in eval_reader.__dict__.items()
    if k in ["top_1_em", "top_1_f1"]
}
```

然后我们可以比较模型在检索器返回的文档中预测答案的 top 1 EM 和 $F_1$ 分数，如图 7-12 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_256_0.png)

从这个图中我们可以看到检索器对整体性能的影响。特别是，与 SQuAD 风格评估中进行的问答对匹配相比，整体性能有所下降。这可以通过增加阅读器允许预测的可能答案数量来规避。

到目前为止，我们只从上下文中提取答案片段，但通常情况下，答案的片段可能分散在整个文档中，我们希望我们的模型将这些片段综合成一个连贯的答案。让我们看看如何使用生成式问答来成功完成这项任务。

## 超越抽取式问答

抽取文档中文本片段作为答案的一个有趣替代方案是使用预训练语言模型生成答案。这种方法通常被称为*抽象式*或*生成式*问答，具有产生更好措辞答案的潜力，这些答案综合了多个段落的证据。虽然不如抽取式问答成熟，但这是一个快速发展的研究领域，因此当你阅读本文时，这些方法很可能已在工业界广泛采用！在本节中，我们将简要介绍当前最先进的技术：*检索增强生成*（RAG）。<sup>16</sup>

RAG 扩展了我们在本章中看到的经典检索器-阅读器架构，将阅读器替换为*生成器*，并使用 DPR 作为检索器。生成器是一个预训练的序列到序列 Transformer，如 T5 或 BART，它接收来自 DPR 的文档潜在向量，然后基于查询和这些文档迭代地生成答案。由于 DPR 和生成器都是可微分的，整个过程可以端到端地进行微调，如图 7-13 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_257_0.png)

为了展示 RAG 的实际应用，我们将使用之前的 `DPRetriever`，因此我们只需要实例化一个生成器。有两种类型的 RAG 模型可供选择：

*RAG-Sequence*

- 使用相同的检索文档生成完整答案。具体来说，检索器的 top *k* 个文档被输入生成器，生成器为每个文档生成一个输出序列，然后对结果进行边缘化以获得最佳答案。

*RAG-Token*

- 可以使用不同的文档生成答案中的每个标记。这允许生成器综合多个文档的证据。

由于 RAG-Token 模型往往比 RAG-Sequence 模型表现更好，我们将使用在 NQ 上微调的 token 模型作为我们的生成器。在 Haystack 中实例化生成器类似于实例化阅读器，但我们不是指定用于上下文滑动窗口的 `max_seq_length` 和 `doc_stride` 参数，而是指定控制文本生成的超参数：

```python
from haystack.generator.transformers import RAGenerator

generator = RAGenerator(model_name_or_path="facebook/rag-token-nq",
                       embed_title=False, num_beams=5)
```

这里 `num_beams` 指定了束搜索中使用的束数量（文本生成在第 5 章中有详细介绍）。就像我们对 DPR 检索器所做的那样，我们不嵌入文档标题，因为我们的语料库总是按产品 ID 进行过滤。

接下来要做的是使用 Haystack 的 `GenerativeQAPipeline` 将检索器和生成器连接起来：

```python
from haystack.pipeline import GenerativeQAPipeline

pipe = GenerativeQAPipeline(generator=generator, retriever=dpr_retriever)
```

> **注意**
>
> 在 RAG 中，查询编码器和生成器都是端到端训练的，而上下文编码器是冻结的。在 Haystack 中，`GenerativeQAPipeline` 使用来自 `RAGenerator` 的查询编码器和来自 `DensePassageRetriever` 的上下文编码器。

现在，让我们通过输入一些关于之前提到的亚马逊 Fire 平板电脑的查询来试用 RAG。为了简化查询，我们将编写一个简单的函数，该函数接收查询并打印出最佳答案：

```python
def generate_answers(query, top_k_generator=3):
    preds = pipe.run(query=query, top_k_generator=top_k_generator,
                     top_k_retriever=5, filters={"item_id":["B0074BW614"]})
    print(f"Question: {preds['query']} \n")
    for idx in range(top_k_generator):
        print(f"Answer {idx+1}: {preds['answers'][idx]['answer']}")
```


```python
print("Summarized", len(text.split(" ")), "words into", len(summary.split(" ")), "words")
```

```
Summarized 818 words into 301 words
```

该模型能够将文章压缩63%，缩减为301个单词。

## 15.3.2 合同审查助手

传统的合同管理方法需要大量人工操作，耗时费力[13]。更不用说，这严重浪费了计费律师本可用于为客户计费和为公司创收的时间。

人工智能可以通过帮助自动化某些任务来缓解这一问题。例如，在生成提案的过程中，AI算法可以学会区分一系列保密协议。AI可以在文档集合中识别保密协议，然后根据您的需求设计后续流程。它还可以通过根据预定义的数据规则创建流程来协助合同检查过程，例如“如果这是保密协议，则将此合同发送给x员工进行合规检查。”

AI能够从海量文本中发现模式，并找出各种合同之间的联系。此外，它可以发现错误和异常，并制定模式以改进商业合同。您可以使用它来提取有用信息，例如签署时间和经常重新谈判的合同条款。

这意味着在合同审查过程中收集的信息可用于改进流程、协助重新谈判策略、发现追加销售机会，并逐步提升运营。

在本例中，我们将演示如何利用人工智能通过回答所提供合同文本中的问题来协助合同审查过程[7, 8]。

首先，让我们从下面的链接下载数据集[6]：`https://github.com/TheAtticusProject/cuad/raw/main/data.zip`。并将内容解压到名为`cuad-data`的文件夹中。

然后，我们将从`https://zenodo.org/record/4599830/files/roberta-base.zip?download=1`下载模型权重，并将内容解压到名为`cuad-model`的文件夹中。

接着，我们可以开始导入预训练模型、分词器和问答数据集。该模型此前已在该数据集上进行过训练，该数据集是为商业合同理解而策划的，将能够回答关于合同的问题。

```python
import torch
from transformers import AutoConfig, AutoModelForQuestionAnswering, AutoTokenizer
import json

model_path = "Business_Law/cuad-models/roberta-base/"
config_class, model_class, tokenizer_class = (AutoConfig, AutoModelForQuestionAnswering, AutoTokenizer)
config = config_class.from_pretrained(model_path)
tokenizer = tokenizer_class.from_pretrained(model_path, do_lower_case=True, use_fast=False)
model = model_class.from_pretrained(model_path, config=config)

with open('Business_Law/cuad-data/CUADv1.json') as json_file:
    data = json.load(json_file)

questions = [i["question"] for i in data['data'][0]['paragraphs'][0]['qas'][0:10]]
paragraph = ' '.join(data['data'][0]['paragraphs'][0]['context'].split())
```

这是一个关于合同可能被问到的问题示例。

```python
questions[2]
```

`'Highlight the parts (if any) of this contract related to "Agreement Date" that should be reviewed by a lawyer. Details: The date of the contract'`

这将是模型需要查阅以提供答案的合同段落。

```python
paragraph[0:1000]
```

`'EXHIBIT 10.6 DISTRIBUTOR AGREEMENT THIS DISTRIBUTOR AGREEMENT (the "Agreement") is made by and between Electric City Corp., a Delaware corporation ("Company") and Electric City of Illinois LLC ("Distributor") this 7th day of September, 1999. RECITALS A. The Company\'s Business. The Company is presently engaged in the business of selling an energy efficiency device, which is referred to as an "Energy Saver" which may be improved or otherwise changed from its present composition (the "Products"). The Company may engage in the business of selling other products or other devices other than the Products, which will be considered Products if Distributor exercises its options pursuant to Section~7 hereof. B. Representations. As an inducement to the Company to enter into this Agreement, the Distributor has represented that it has or will have the facilities, personnel, and financial capability to promote the sale and use of Products. As an inducement to Distributor to enter into this Agreement '`

我们可以将问题与我们希望它搜索的文本一起输入模型，以提供答案。

```python
# concatenates & encodes question and paragraph
encoding = tokenizer.encode_plus(text=questions[2],
    text_pair=paragraph[0:1000])
# extracts the embeddings for model prediction
inputs = encoding['input_ids']
# get the tokens
tokens = tokenizer.convert_ids_to_tokens(inputs)

# make model prediction
outputs = model(input_ids=torch.tensor([inputs]))
```

### 获取起始和结束 logits

```python
start_scores = outputs.start_logits

end_scores = outputs.end_logits

# 检索概率最高的起始和结束 token
start_index = torch.argmax(start_scores)

end_index = torch.argmax(end_scores)

# 检索模型预测的答案
answer = tokenizer.convert_tokens_to_string(tokens[start_index:end_index+1]).strip()

print(answer.strip())
```

`1999年9月7日。`

如你所见，模型能够从提供的文本中确定协议日期。

然而，你可能已经注意到，我们只将合同的前1000个字符输入了模型。Transformer 模型使用固定长度的输入进行训练，无法输入超过其训练长度的 token。因此，我们需要通过将输入分割成多个块来解决这个问题，以便我们的网络能够逐个处理它们，然后合并结果。

```python
import torch
import time
from torch.utils.data import DataLoader, RandomSampler, SequentialSampler

from transformers import (
    AutoConfig,
    AutoModelForQuestionAnswering,
    AutoTokenizer,
    squad_convert_examples_to_features
)

from transformers.data.processors.squad import SquadResult, SquadV2Processor, SquadExample
from transformers.data.metrics.squad_metrics import compute_predictions_logits
```

我们将为算法设置以下超参数。这些可以根据不同的用例进行调整。

### 设置超参数

```python
max_seq_length = 512
doc_stride = 256
n_best_size = 1
max_query_length = 64
max_answer_length = 512
do_lower_case = False
null_score_diff_threshold = 0.0
```

我们将使用 `Squad Examples` 和 `Squad Results` 来帮助我们处理大段文本的数据集。这是通过让网络预测每个单词是答案的起始 token 还是结束 token 来实现的。为此，问题将在从合同分割出的每个文本段中重复输入给网络。

```python
examples = []

for i, question in enumerate(questions):
    example = SquadExample(
        qas_id=str(i),
        question_text=question,
        context_text=paragraph,
        answer_text=None,
        start_position_character=None,
        title="Predict",
        answers=None,
    )

    examples.append(example)

features, dataset = squad_convert_examples_to_features(
    examples=examples,
    tokenizer=tokenizer,
    max_seq_length=max_seq_length,
    doc_stride=doc_stride,
    max_query_length=max_query_length,
    is_training=False,
    return_dataset="pt",
    threads=1,
)
```

```python
eval_sampler = SequentialSampler(dataset)
eval_dataloader = DataLoader(dataset, sampler=eval_sampler, batch_size=10)
```

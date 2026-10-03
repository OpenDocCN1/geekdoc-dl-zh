
```
text = """Dear Amazon, last week I ordered an Optimus Prime action figure from your online store in Germany. Unfortunately, when I opened the package, I discovered to my horror that I had been sent an action figure of Megatron instead! As a lifelong enemy of the Decepticons, I hope you can understand my dilemma. To resolve the issue, I demand an exchange of Megatron for the Optimus Prime figure I ordered. Enclosed are copies of my records concerning this purchase. I expect to hear from you soon. Sincerely, Bumblebee."""
```

根据您的应用，您处理的文本可能是一份法律合同、一份产品描述，或者其他完全不同的东西。对于客户反馈，您可能想知道反馈是积极的还是消极的。这项任务称为*情感分析*，是更广泛的*文本分类*主题的一部分，我们将在第2章中探讨。现在，让我们看看使用🤗 Transformers从我们的文本中提取情感需要什么。

## 文本分类

正如我们将在后续章节中看到的，🤗 Transformers具有分层API，允许您在不同的抽象级别与库进行交互。在本章中，我们将从`pipeline`开始，它抽象了将原始文本转换为来自微调模型的预测集所需的所有步骤。

在🤗 Transformers中，我们通过调用`pipeline()`函数并提供我们感兴趣的任务名称来实例化一个pipeline：

```
from transformers import pipeline

classifier = pipeline("text-classification")
```

第一次运行此代码时，您会看到几个进度条出现，因为pipeline会自动从Hugging Face Hub下载模型权重。第二次实例化pipeline时，库会注意到您已经下载了权重，并将使用缓存版本。默认情况下，文本分类pipeline使用专为情感分析设计的模型，但它也支持多类和多标签分类。

现在我们有了pipeline，让我们生成一些预测！每个pipeline接受一个文本字符串（或字符串列表）作为输入，并返回一个预测列表。每个预测是一个Python字典，因此我们可以使用Pandas将其漂亮地显示为DataFrame：

```
import pandas as pd

outputs = classifier(text)
pd.DataFrame(outputs)
```

| | label | score |
|---|---|---|
| 0 | NEGATIVE | 0.901546 |

在这种情况下，模型非常确信文本具有负面情绪，考虑到我们处理的是一位愤怒客户的投诉，这是合理的！请注意，对于情感分析任务，pipeline只返回`POSITIVE`或`NEGATIVE`标签之一，因为另一个可以通过计算`1-score`来推断。

现在让我们看看另一个常见任务：识别文本中的命名实体。

## 命名实体识别

预测客户反馈的情感是良好的第一步，但您通常想知道反馈是否关于特定的物品或服务。在NLP中，现实世界中的对象（如产品、地点和人）称为*命名实体*，从文本中提取它们称为*命名实体识别*（NER）。我们可以通过加载相应的pipeline并将我们的客户评论输入其中来应用NER：

```
ner_tagger = pipeline("ner", aggregation_strategy="simple")
outputs = ner_tagger(text)
pd.DataFrame(outputs)
```

| | entity_group | score | word | start | end |
|---|---|---|---|---|---|
| 0 | ORG | 0.879010 | Amazon | 5 | 11 |
| 1 | MISC | 0.990859 | Optimus Prime | 36 | 49 |
| 2 | LOC | 0.999755 | Germany | 90 | 97 |
| 3 | MISC | 0.556569 | Mega | 208 | 212 |
| 4 | PER | 0.590256 | ##tron | 212 | 216 |
| 5 | ORG | 0.669692 | Decept | 253 | 259 |
| 6 | MISC | 0.498350 | ##icons | 259 | 264 |
| 7 | MISC | 0.775361 | Megatron | 350 | 358 |
| 8 | MISC | 0.987854 | Optimus Prime | 367 | 380 |
| 9 | PER | 0.812096 | Bumblebee | 502 | 511 |

您可以看到，pipeline检测到了所有实体，并为每个实体分配了一个类别，如`ORG`（组织）、`LOC`（地点）或`PER`（人）。这里我们使用了`aggregation_strategy`参数，根据模型的预测对词语进行分组。例如，实体“Optimus Prime”由两个词组成，但被分配了一个单一的类别：`MISC`（杂项）。分数告诉我们模型对其识别的实体有多自信。我们可以看到，它对“Decepticons”和第一次出现的“Megatron”最不自信，它未能将这两者都归为一个单一的实体。

![](img/5a3afccbac19a77dd92544d26c81e0e9_35_0.png)

看到上表中`word`列里那些奇怪的井号（`#`）了吗？这些是由模型的分词器产生的，它将词语分割成称为标记的原子单元。您将在第2章中全面了解分词。

提取文本中所有的命名实体很好，但有时我们希望提出更有针对性的问题。这就是我们可以使用问答的地方。

## 问答

在问答中，我们向模型提供一段称为上下文的文本，以及一个我们希望提取答案的问题。然后模型返回与答案对应的文本片段。让我们看看当我们针对客户反馈提出一个具体问题时会得到什么：

```
reader = pipeline("question-answering")
question = "What does the customer want?"
outputs = reader(question=question, context=text)
pd.DataFrame([outputs])
```

| | score | start | end | answer |
|---|---|---|---|---|
| 0 | 0.631291 | 335 | 358 | an exchange of Megatron |

我们可以看到，除了答案之外，管道还返回了对应于答案片段在文本中起始和结束位置的整数索引（就像命名实体识别标注一样）。问答任务有多种类型，我们将在第7章中探讨，但这种特定类型被称为*抽取式问答*，因为答案是直接从文本中抽取出来的。

通过这种方法，你可以快速阅读并提取客户反馈中的相关信息。但如果你收到一大堆冗长的投诉，却没有时间全部阅读怎么办？让我们看看摘要模型是否能帮上忙！

## 摘要

文本摘要的目标是将长文本作为输入，并生成包含所有相关事实的简短版本。这比之前的任务要复杂得多，因为它要求模型*生成*连贯的文本。按照现在应该已经熟悉的模式，我们可以如下实例化一个摘要管道：

```
summarizer = pipeline("summarization")
outputs = summarizer(text, max_length=45, clean_up_tokenization_spaces=True)
print(outputs[0]['summary_text'])
```

> 大黄蜂从你们德国的在线商店订购了一个擎天柱动作人偶。不幸的是，当我打开包裹时，我惊恐地发现收到的竟然是一个威震天的动作人偶。

这个摘要还不错！虽然复制了原文的部分内容，但模型能够抓住问题的本质，并正确识别出出现在末尾的“大黄蜂”是投诉的作者。在这个例子中，你还可以看到我们向管道传递了一些关键字参数，如`max_length`和`clean_up_tokenization_spaces`；这些参数允许我们在运行时调整输出。

但当你收到一种你不懂的语言的反馈时，该怎么办？你可以使用谷歌翻译，或者使用你自己的transformer模型来为你翻译！

## 翻译

与摘要类似，翻译也是一项输出由生成文本组成的任务。让我们使用翻译管道将英文文本翻译成德文：

```
translator = pipeline("translation_en_to_de",
                     model="Helsinki-NLP/opus-mt-en-de")
outputs = translator(text, clean_up_tokenization_spaces=True, min_length=100)
print(outputs[0]['translation_text'])
```

> 尊敬的亚马逊，上周我从你们德国的在线商店订购了一个擎天柱动作人偶。不幸的是，当我打开包裹时，我惊恐地发现收到的竟然是一个威震天的动作人偶！作为霸天虎的终身敌人，我希望你们能理解我的困境。为了解决这个问题，我要求将威震天换成我订购的擎天柱人偶。随信附上我此次购买的记录副本。期待尽快收到你们的回复。此致敬礼，大黄蜂。

同样，模型生成了非常好的翻译，正确使用了德语的正式代词，如“Ihrem”和“Sie”。这里我们也展示了如何覆盖管道中的默认模型，以选择最适合你应用的模型——你可以在Hugging Face Hub上找到数千种语言对的模型。在我们退后一步，审视整个Hugging Face生态系统之前，让我们先看最后一个应用。

## 文本生成

假设你希望通过自动完成功能，能够更快地回复客户反馈。使用文本生成模型，你可以这样做：

```
generator = pipeline("text-generation")
response = "Dear Bumblebee, I am sorry to hear that your order was mixed up."
prompt = text + "\n\nCustomer service response:\n" + response
outputs = generator(prompt, max_length=200)
print(outputs[0]['generated_text'])
```

亲爱的亚马逊，上周我从你们德国的在线商店订购了一个擎天柱动作人偶。不幸的是，当我打开包裹时，我惊恐地发现收到的竟然是一个威震天的动作人偶！作为霸天虎的终身敌人，我希望你们能理解我的困境。为了解决这个问题，我要求将威震天换成我订购的擎天柱人偶。随信附上我此次购买的记录副本。期待尽快收到你们的回复。此致敬礼，大黄蜂。

客户服务回复：

亲爱的大黄蜂，很抱歉听到你的订单被搞混了。订单标签完全贴错了，这在我们在线商店很常见，但我能理解，因为根据我们网站和前一天的客服信息，我们意识到你的订单在我们这边没有处理正确，我们正在解决这个问题。我们可以向你保证，你的订单

好吧，也许我们不会想用这个回复来安抚大黄蜂，但你大概明白了意思。

现在你已经看到了transformer模型的一些酷炫应用，你可能想知道训练是在哪里进行的。本章中我们使用的所有模型都是公开可用的，并且已经针对手头的任务进行了微调。然而，通常情况下，你会希望在自己的数据上微调模型，在接下来的章节中，你将学习如何做到这一点。

但训练模型只是任何NLP项目的一小部分——能够高效地处理数据、与同事分享结果以及使你的工作可复现也是关键组成部分。幸运的是，🤗 Transformers周围有一个庞大的有用工具生态系统，支持现代机器学习工作流程的大部分内容。让我们来看看。

## Hugging Face生态系统

从🤗 Transformers开始，它已经迅速发展成一个完整的生态系统，包含许多库和工具，以加速你的NLP和机器学习项目。Hugging Face生态系统主要由两部分组成：一系列库和Hub，如图1-9所示。库提供代码，而Hub提供预训练模型权重、数据集、评估指标脚本等。在本节中，我们将简要介绍各个组成部分。我们将跳过🤗 Transformers，因为我们已经讨论过它，并且在本书的后续内容中会看到更多。

![](img/5a3afccbac19a77dd92544d26c81e0e9_38_0.png)

图1-9. Hugging Face生态系统概览

## Hugging Face Hub

如前所述，迁移学习是推动transformer成功的关键因素之一，因为它使得为新任务重用预训练模型成为可能。因此，能够快速加载预训练模型并用其进行实验至关重要。

Hugging Face Hub托管了超过20,000个免费可用的模型。如图1-10所示，有针对任务、框架、数据集等的过滤器，旨在帮助你浏览Hub并快速找到有希望的候选模型。正如我们在管道中看到的，在代码中加载一个有希望的模型实际上只需要一行代码。这使得尝试各种模型变得简单，并让你能够专注于项目的特定领域部分。

![](img/5a3afccbac19a77dd92544d26c81e0e9_39_0.png)

图1-10. Hugging Face Hub的模型页面，左侧显示过滤器，右侧显示模型列表

除了模型权重，Hub还托管数据集和用于计算指标的脚本，这些可以让你复现已发表的结果或为你的应用利用额外数据。

Hub还提供*模型卡*和*数据集卡*，以记录模型和数据集的内容，并帮助你做出明智的决定，判断它们是否适合你。Hub最酷的功能之一是你可以通过各种特定任务的交互式小部件直接试用任何模型，如图1-11所示。

![](img/5a3afccbac19a77dd92544d26c81e0e9_40_0.png)

图1-11. Hugging Face Hub上的一个示例模型卡：右侧显示了推理小部件，允许你与模型交互

让我们继续我们的之旅，看看🤗 Tokenizers。

![](img/5a3afccbac19a77dd92544d26c81e0e9_40_1.png)

PyTorch和TensorFlow也提供自己的Hub，如果特定模型或数据集在Hugging Face Hub上不可用，值得去看看。

## Hugging Face Tokenizers

本章中我们看到的每个管道示例背后都有一个分词步骤，它将原始文本分割成称为标记的更小片段。我们将在第2章中详细讨论这是如何工作的，但现在只需理解标记可以是单词、单词的一部分，或者只是像标点符号这样的字符。Transformer模型是在这些标记的数值表示上训练的，因此正确完成这一步对于整个NLP项目非常重要！

🤗 Tokenizers提供了多种分词策略，并且由于其Rust后端，分词速度极快。12 它还负责所有预处理和后处理步骤，例如规范化输入和将模型输出转换为所需格式。使用🤗 Tokenizers，我们可以像使用🤗 Transformers加载预训练模型权重一样加载分词器。

12 Rust是一种高性能编程语言。

我们需要数据集和指标来训练和评估模型，因此让我们来看看🤗 Datasets，它负责这一方面。

## Hugging Face Datasets

加载、处理和存储数据集可能是一个繁琐的过程，尤其是当数据集变得太大而无法放入笔记本电脑的内存时。此外，你通常需要实现各种脚本来下载数据并将其转换为标准格式。

🤗 Datasets 通过为 Hub 上的数千个数据集提供标准接口来简化此过程。它还提供智能缓存（这样你就不必每次运行代码时都重新进行预处理），并利用一种称为*内存映射*的特殊机制来避免内存限制，该机制将文件内容存储在虚拟内存中，并使多个进程能够更高效地修改文件。该库还与 Pandas 和 NumPy 等流行框架互操作，因此你无需离开你最喜欢的数据处理工具。

然而，拥有一个良好的数据集和强大的模型，如果无法可靠地衡量性能，也是毫无价值的。不幸的是，经典的 NLP 指标有许多不同的实现，这些实现可能略有不同，从而导致具有欺骗性的结果。通过提供许多指标的脚本，🤗 Datasets 有助于使实验更具可重复性，结果更值得信赖。

有了🤗 Transformers、🤗 Tokenizers 和🤗 Datasets 库，我们就拥有了训练我们自己的 Transformer 模型所需的一切！然而，正如我们将在第 10 章看到的，有些情况下我们需要对训练循环进行细粒度的控制。这就是生态系统中最后一个库发挥作用的地方：🤗 Accelerate。

## Hugging Face Accelerate

如果你曾经不得不在 PyTorch 中编写自己的训练脚本，那么当你试图将代码从在笔记本电脑上运行移植到在组织的集群上运行时，你可能遇到过一些令人头疼的问题。🤗 Accelerate 为你的正常训练循环添加了一个抽象层，负责处理训练基础设施所需的所有自定义逻辑。这通过在必要时简化基础设施的更改，实际上加速了你的工作流程。

以上总结了 Hugging Face 开源生态系统的核心组件。但在结束本章之前，让我们看看在现实世界中部署 Transformer 时面临的一些常见挑战。

## Transformer 的主要挑战

在本章中，我们已经了解了 Transformer 模型可以解决的广泛 NLP 任务。阅读媒体头条新闻，有时听起来它们的能力是无限的。然而，尽管它们很有用，但 Transformer 远非万能药。以下是与它们相关的一些挑战，我们将在本书中进行探讨：

- **语言**：NLP 研究以英语为主。有其他语言的模型，但很难找到针对稀有或低资源语言的预训练模型。在第 4 章，我们将探讨多语言 Transformer 及其执行零样本跨语言迁移的能力。

- **数据可用性**：虽然我们可以使用迁移学习来大幅减少模型所需的标记训练数据量，但与人类执行任务所需的数据量相比，这仍然很多。处理标记数据很少或没有标记数据的场景是第 9 章的主题。

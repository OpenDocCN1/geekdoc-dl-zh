
```py
from transformers import AutoTokenizer,
AutoModelForSeq2SeqLM

# English to Italian:
tokenizer = AutoTokenizer.from_pretrained
(“Helsinki-NLP/opus-mt-en-it”)
model = AutoModelForSeq2SeqLM.from_
pretrained(“Helsinki-NLP/opus-mt-en-it”)
text = “I love deep dish pizza!”
tokenized_text = tokenizer.prepare_seq2seq_batch
([text], return_tensors=’pt’)

# Perform translation and decode the output
translation = model.generate(**tokenized_text)
translated_text = tokenizer.batch_decode
(translation, skip_special_tokens=True)[0]

# Print translation from English to Italian:
print(“Initial English text:”, text)
print(“Italian translation: “, translated_text)

# English to Japanese:
tokenizer = AutoTokenizer.from_pretrained
(“Helsinki-NLP/opus-mt-en-jap”)
model = AutoModelForSeq2SeqLM.from_pretrained
(“Helsinki-NLP/opus-mt-en-jap”)
text = “I love deep dish pizza!”
tokenized_text = tokenizer.prepare_seq2seq_batch
([text], return_tensors=’pt’)

# Perform translation and decode the output
translation = model.generate(**tokenized_text)
translated_text = tokenizer.batch_decode
(translation, skip_special_tokens=True)[0]

# Print translation from English to Japanese:
print(“Japanese translation:”, translated_text)
```

列表 6.9 以一个导入语句开始，然后初始化`tokenizer`和`model`变量分别为分词器和模型实例。接下来，变量`text`被初始化为一个测试字符串，变量`tokenized_text`被初始化为对变量`text`内容进行分词的结果。

列表 6.9 的下一部分执行了意大利语的翻译，之后显示翻译后的文本。另一个文本块执行了类似的操作，将初始的英语文本翻译成日语，然后显示结果。运行列表 6.9 中的代码，您将看到以下输出：

```py
Initial English text: I love deep dish pizza!
Italian translation: Adoro la pizza dei piatti
profondi!
Japanese translation: ,
```

现在您已经看到了一个在两种语言之间翻译文本的例子，让我们看看提供多语言支持的 LLM，这是下节的主题。

## 多语言语言模型

在 LLM 中的多语言支持变得越来越重要，这有时会涉及额外的挑战。例如，英语有大量的可用标记，而有些语言的数据可用性较低。我们如何训练一个标记数量有限的语言模型？下节将讨论几种技术。

### 训练多语言语言模型

训练多语言 LLM 的一种技术涉及一个称为*跨语言迁移*的概念：

*[`medium.com/dailymotion/how-we-used-cross-lingual-transfer-learning-to-categorize-our-content-c8e0f9c1c6c3`](https://medium.com/dailymotion/how-we-used-cross-lingual-transfer-learning-to-categorize-our-content-c8e0f9c1c6c3)*

多语言模型包括预训练，然后是 XLM-R，然后是跨语言迁移。以下 GitHub 仓库展示了如何从英语到葡萄牙语进行跨语言迁移：*[`github.com/lersouza/cross-lingual-transfer`](https://github.com/lersouza/cross-lingual-transfer)*。

在各种语言上训练参数的模型可以学习文本的跨语言表示。有趣的结果是，这种表示使得多语言预训练模型能够利用不同低数据语言中的一个语言的有监督数据。另一种方法涉及现有的多语言语言模型，这是下节的主题。

### 基于 BERT 的多语言语言模型

有一些基于 BERT 的模型支持多种语言，其中一些在此列出：

- m-BERT
- XLM 和 XLM-R
- XLSR
- mSLAM
- MUSE
- OSCAR

在线搜索更多关于上一条项目符号中 LLM 的信息。

### 为 1,000 种语言翻译

本节包含了对一些任务和有趣技术的概述（包括来自母语者的数据集审计），这些是谷歌研究人员团队用来为超过 1,000 种语言实现语言翻译所使用的。

由于“高资源”语言（如英语和法语）有大量的训练数据，Google Translate 为一些语言对提供了高质量的语言翻译。有些语言由于训练数据有限而不受支持，对于这些语言，数据收集可能非常困难。在某些情况下，低资源语言在互联网上没有可用数据。

以下包括一些与语言翻译相关的术语。*平行数据*指的是给定句子存在于多种语言中，而*单语数据*指的是仅存在于单一语言的句子。目前，在 Google Translate（以及其他翻译系统）中，有超过 100 种平行语言得到了良好的服务。

对于单语数据来说，一种有用的技术被称为*回译*，它涉及将句子从源语言翻译成目标语言，然后将句子在目标语言中翻译回源语言。实际上，你可能已经看到这种技术被应用于包含习语表达的句子中，并且原始句子与其回译之间的比较可能非常有趣。

为 1,000 种语言启用语言翻译的过程包括以下步骤：

- 为 1,000 种语言收集单语数据。
- 将现有的平行数据与单语数据相结合。
- 使用组合数据训练模型。

当然，收集单语数据是一项困难的任务，部分原因是噪声的存在，这些噪声难以与有效数据分离。用于处理单语数据的一种技术是字符袋（BoC）算法，它是基于字符的词袋（BoW）算法的对应物。基于字符的 n-gram 在这些语言中可能非常有效，因为它们避免了单词分段的必要性，并且可以在字符级别捕获有意义的模式。然而，值得注意的是，基于字符的方法有时会错过基于单词的方法所能捕获的更高层次的模式，并且它们也可能导致非常高的维数特征空间，特别是对于较大的 n 值。

在数据收集过程中会执行额外的任务，例如句子去重以及移除对于预测语言来说高频词数量不足的句子。

除了使用基于 transformer 的模型之外，另一个需要注意的点是使用紧凑语言检测器 3（CLD3）模型。CLD3 是一个支持数十种语言的神经网络语言识别模型，更多信息可以在*[`github.com/google/cld3`](https://github.com/google/cld3)*找到。

你也可以通过以下命令安装 CLD3 的 Python 绑定：

```py
pip3 install gcld3
```

关于 1,000 种语言翻译的更多信息可在网上找到（数据和模型目前不可用）：*[`arxiv.org/abs/2205.03983`](https://arxiv.org/abs/2205.03983)*。

将谷歌的这项倡议与 Meta 开源的 NLLB 模型进行对比，该模型支持 200 种语言。

### M-BERT

由于 BERT 仅限于英语文本，我们需要使用多语言 BERT（也称为 M-BERT）来处理其他语言的文本。M-BERT 是一个多语言 BERT 模型，它可以确定超出英语语言的单词表示。

尽管 BERT 和 M-BERT 都是通过 MLM 和 NSP 任务进行训练的，但 BERT 使用的是维基百科文本和多伦多图书语料库进行训练，而 M-BERT 则从超过多种语言的维基百科文本中进行训练。

高资源语言（如英语）的维基百科文本大小高于低资源语言。

M-BERT 不需要配对或语言对齐的训练数据。M-BERT 没有使用任何跨语言目标进行训练；它的训练方式与 BERT 模型相同。M-BERT 产生了一种可以推广到多种语言的表示，适用于下游任务。预训练的开源 M-BERT 模型可以从以下链接下载

*[`github.com/google-research/bert/blob/master/multilingual.md`](https://github.com/google-research/bert/blob/master/multilingual.md)*

两种预训练的 M-BERT 模型是 BERT-Base，多语言带大小写和 BERT-Base，多语言不带大小写。

列表 6.10 展示了 `multi_bert.py` 的内容，该内容说明了如何将文本字符串转换为 BERT 兼容的字符串，然后将后者字符串分词成 BERT 标记。

*列表 6.10: multi_bert.py*

```py
from transformers import BertTokenizer, BertModel

model = BertModel.from_pretrained
(‘bert-base-multilingual-cased’)
tokenizer = BertTokenizer.from_pretrained
(‘bert-base-multilingual-cased’)

# Japanese sentence:
sentence = “”
print(“sentence:”)
print(sentence)
print()

# get the sentence tokens:
inputs = tokenizer(sentence, return_tensors=”pt”)
print(“inputs:”)
print(inputs)
print()

# pass tokens to the model and get the
representation:
hidden_rep, cls_head = model(**inputs)
print(“hidden_rep:”)
print(hidden_rep)
print()

print(“cls_head:”)
print(cls_head)
Print()
```

列表 6.10 导入了 `BertTokenizer` 和 `BertModel`，并将变量`model`初始化为 `bert-base-multilingual-cased` 的一个实例，然后初始化了变量`tokenizer`。

下三个 `print()`语句块显示了 `text1`、`tokenized_text1` 和一系列 20 个 BERT 标记的内容。运行列表 6.10 中的代码，你将看到 BERT 标记。

### 比较基于 BERT 的模型

原始 BERT 模型有许多变体，存在一些模型可以提升 BERT 的预测能力或性能。ALBERT、RoBERTa 和 DistilBERT 是最受欢迎的基于 BERT 的模型之一。ALBERT 和 RoBERTa 在减小模型大小和增加速度方面都优于 BERT。相比之下，DistilBERT 在准确率仅降低 3%的情况下，与 BERT 相比减小了模型大小。

几种其他模型实现了 SOTA 性能，包括 XLNet，它是一个自回归语言模型，扩展了 Transformer-XL 模型。XLNet 通过使用*排列语言建模*实现了比 BERT 更好的预测，并达到了与 RoBERTa 相当 SOTA 结果。这种建模技术对于随机顺序的标记实现了 100%的准确率。回想一下，BERT 预测的是占所有标记 15%的掩码标记。XLNet 使用了超过 130 GB 的文本数据和运行了 2.5 天的 512 个 TPU 芯片进行训练，这两者都远大于 BERT。

另一个模型是 Mobile-BERT，它与 DistilBERT 类似。与 BERT-Base 相比，Mobile-BERT 小 4 倍以上，速度快 5 倍以上，但性能仍然可以相提并论。第三个模型是 BART，这是一个在 NLU 任务上性能与 RoBERTa 相当的前训练模型。有关 BART 的更多信息可在网上找到：

*[`tungmphung.com/a-review-of-pre-trained-language-models-from-bert-roberta-to-electra-deberta-bigbird-and-more/#albert`](https://tungmphung.com/a-review-of-pre-trained-language-models-from-bert-roberta-to-electra-deberta-bigbird-and-more/#albert)*

*[`towardsdatascience.com/everything-you-need-to-know-about-albert-roberta-and-distilbert-11a74334b2da`](https://towardsdatascience.com/everything-you-need-to-know-about-albert-roberta-and-distilbert-11a74334b2da)*

RoBERTa 也取得了显著的改进。回想一下，BERT 使用 NSP，而 RoBERTa 使用一种称为*动态掩码*的技术，在训练过程中，不同的 token 在不同的训练迭代中被掩码。RoBERTa 与 BERT 相比的另一个不同之处在于训练阶段的批量大小更大。结果是令人印象深刻的：RoBERTa 在许多任务和数据集上优于 BERT 和 XLNet。

另一种方法与其它语言模型的工作方式“相反”：目标是减小基于 transformer 的语言模型的大小，同时仍然取得显著的效果。特别是，DistilBERT 使用了 BERT 一半的层数，并放弃了 token 风格的嵌入，但 DistilBERT 仍然达到了 BERT 性能的 95%。此外，DistilBERT 使用了一种称为*蒸馏*的技术，该技术在网上有描述：

*[`www.kdnuggets.com/2019/09/bert-roberta-distilbert-xlnet-one-use.html`](https://www.kdnuggets.com/2019/09/bert-roberta-distilbert-xlnet-one-use.html)*

*[`www.kdnuggets.com/2019/07/pre-training-transformers-bi-directionality.html`](https://www.kdnuggets.com/2019/07/pre-training-transformers-bi-directionality.html)*

### 如何在您的笔记本电脑上训练 BERT 模型

如果你有动力，并且有足够的磁盘空间，你可以在你的笔记本电脑上训练 BERT。导航到以下链接，你将找到一个基于 Python 的代码示例，它提供了必要的细节：

*[`www.kdnuggets.com/2021/08/train-bert-model-scratch.html`](https://www.kdnuggets.com/2021/08/train-bert-model-scratch.html)*

如果你没有足够的磁盘空间，当你从前面的链接启动 Python 代码时，你会看到以下错误消息（或类似的消息），这表明你需要大约 95GB 的磁盘空间来下载这个 LLM：

```py
f”Not enough disk space. Needed: {size_str(self.
info.size_in_bytes or 0)} (download: {size_
str(self.info.download_size or 0)}, generated:
{size_str(self.info.dataset_size or 0)}, post-
processed: {size_str(self.info.post_processing_size
or 0)})”
OSError: Not enough disk space. Needed: 94.79 GiB
(download: 26.01 GiB, generated: 68.77 GiB,
post-processed: Unknown size)
```

### 基于 WEB 的 BERT 工具

有几种非常好的在线工具可用于实验 BERT 模型，例如 exBERT 和 bertvix，这两个工具将在以下小节中简要讨论。

#### exBERT

这是 exBERT 的正式描述，根据其主页上的描述：

exBERT 是一个帮助人类进行灵活、交互式调查并为模型内部推理过程制定假设的工具，支持对各种 Hugging Face Transformer 模型的分析。exBERT 通过将人类指定的输入与大型标注数据集中的相似上下文进行匹配，提供了对上下文表示和注意力的见解。

更多信息可在 exBERT 主页找到：

*[`huggingface.co/exbert/?model=bert-base-case`](https://huggingface.co/exbert/?model=bert-base-case)*

#### BertViz

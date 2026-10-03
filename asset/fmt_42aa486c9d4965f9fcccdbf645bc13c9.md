
**图 8.16** 分类结果

#### 任务

在这个例子中，我们使用了 `Inception-v3` 进行图像分类。现在尝试使用 `ResNet50` 模型执行相同的分类，并相应地重建代码。需要特别注意的领域是导入相应的 `tensorflow.keras` 库（`tensorflow.keras.applications.resnet50`）。当你定义模型时（参考代码清单 8.16），权重也应使用 `ImageNet` 数据集训练得到。还应注意输入图像的尺寸——它是 `(224,224,3)`。

尝试使用下载区域中的其他图像或你自己的图像来测试你的代码！

## 8.3 使用 Transformer 神经网络进行迁移学习

自然语言处理（NLP）领域的一些典型任务在以下列表中描述：

*   **文本分类**

    将文本分配给一个或多个预定义类别，例如垃圾邮件检测或情感分析。

*   **机器翻译**

    在不同语言之间自动翻译文本。

*   **文本摘要**

    自动创建包含核心内容的文本的较短版本。

*   **问答**

    基于训练好的知识库回答问题。

*   **文本生成**

    根据提示自动创建新文本。

使用来自 Hugging Face 的 `transformer` 库，我们现在将演示如何利用预训练的 transformer 网络来完成不同的任务。

## Hugging Face

Hugging Face 是一家公司，也是一个开源平台，最初专注于自然语言处理技术。如今，Hugging Face 以其为各类 AI 任务提供的海量预训练模型库，以及用于开发和实施 AI 解决方案的工具而闻名。其主要目标是让研究人员和开发者更容易地使用现代机器学习模型。

在这个平台上，你可以找到以下内容（以及更多）：

*   用于训练神经网络的数据集集合
*   一个包含数千个针对各种任务的预训练模型的中央仓库
*   一个借助用户友好界面来尝试应用程序（此处称为 spaces）的平台

### 8.3.1 Transformer 库

在开始之前，你必须安装必要的库。你应该已经熟悉在 Anaconda 环境和 Google Colab 中的安装过程。在代码清单 8.21 中，我们在 Jupyter Notebook 或 Google Colab 单元格中指定了安装命令。

```
!pip install transformers datasets evaluate accelerate 
```

**代码清单 8.21** 安装 Transformer 库

要访问用于特定 NLP 任务的模型之一，我们创建一个 `pipeline()` 实例并定义任务类型。在代码清单 8.22 中，我们展示了一个执行文本分类——更准确地说，是情感分析——的示例。其目标是根据文本的积极或消极程度对其进行分类。

```
from transformers import pipeline
sentclassifier = pipeline("text-classification")
result= sentclassifier("I am very happy with this book on Neural Nets!")
print(result) 
```

```
# 输出：
([{'label': 'POSITIVE', 'score': 0.9998326301574707}] 
```

**代码清单 8.22** 使用预训练默认模型进行文本分类

我们在这里只指定了任务；然后 `pipeline()` 函数会使用一个默认的 transformer 网络，在本例中是一个 BERT transformer：`distilbert/distilbert-base-uncased-finetuned-sst-2-english`。然而，这个模型仅适用于英语。

你也会在 Hugging Face 上找到其他语言的模型，届时你需要更详细地指定它们，如代码清单 8.23 所示。

```
from transformers import pipeline
sentclassifier = pipeline("text-classification", model=" nlptown/bert-base-multilingual-uncased-sentiment",device="cuda")
result= sentclassifier("I am very happy with this book on neural networks!")
print(result) 
```

```
# 输出：
[{'label': '5 stars', 'score': 0.8118821382522583}] 
```

**代码清单 8.23** 使用指定模型进行文本分类

你可以看到输出略有不同，但文本仍然被评为积极。此外，我们在定义 `sentclassifier` 时指定了 `device="cuda"` 参数，以便该函数也使用 GPU 进行情感分析。

当然，也可以同时传输多个句子，如代码清单 8.24 所示。

```
from transformers import pipeline
sentclassifier = pipeline("text-classification", model="nlptown/bert-base-multilingual-uncased-sentiment",device="cuda")
results = sentclassifier(["I am very happy with this book on Neural Nets!", "I don't like the topic at all!"])
print(results) 
```

```
# 输出：
[{'label': '5 stars', 'score': 0.7789900898933411}, {'label': '1 star', 'score': 0.673673152923584}] 
```

**代码清单 8.24** 使用多个输入进行文本分类

#### 任务

用你自己的句子进行实验，并随机检查文本分类模型的质量。在 Hugging Face 网站上搜索其他模型，并在 Google Colab 中测试它们。

### 8.3.2 分词器和模型

现在让我们更仔细地看看内部过程。正如你在第 7 章中学到的，第一步是将文本转换为词元或词元 ID。在前面的示例中，这是自动发生的，但现在我们想在代码清单 8.25 中确切地看看这里发生了什么。

```
from transformers import pipeline
from transformers import AutoTokenizer, AutoModelForSequenceClassification
model_name = "nlptown/bert-base-multilingual-uncased-sentiment"
model = AutoModelForSequenceClassification.from_pretrained(model_name)
tokenizer = AutoTokenizer.from_pretrained(model_name)
sentclassifier = pipeline("sentiment-analysis", model=model, tokenizer=tokenizer) 
```

**代码清单 8.25** 分词器和预训练模型的定义

我们使用与前面代码清单 8.24 中相同的模型，并查看词元列表是什么样子。`AutoTokenizer()` 函数在运行模型时为我们提供词元。需要注意的是，所有模型都有自己的分词器，而且这些分词器通常是不同的，如代码清单 8.26 所示。

```
sequence = "I still like this book about neural networks!"
# 转换为词元
tokens = tokenizer.tokenize(sequence)
print("Tokens: ", tokens)
# 转换为 ID
ids = tokenizer.convert_tokens_to_ids(tokens)
print("IDs: ", ids)
# 将 ID 反向转换为句子
decode_ids = tokenizer.decode(ids)
print("IDs for sentence: ", decode_ids) 
```

```
# 输出：
Tokens: ['I', 'still', 'like', 'this', 'book', 'about', 'neural', 'networks', '!']
IDs: [151, 12440, 11531, 10372, 11768, 10935, 86165, 28310, 106]
IDs for sentence: i still like this book about neural networks! 
```

**代码清单 8.26** 词元和 ID 的表示

在这里，你可以看到并非每个词实际上都是一个词元，有些词被细分了。每个词元都有自己的 ID，这最终被使用。同样有趣的是，词元和反向转换后的句子都是小写的。为什么呢？嗯，如果我们看看所用模型的名称 `bert-base-multilingual-uncased-sentiment`，我们会读到 `uncased`，这意味着不区分大小写。

### 8.3.3 Hugging Face 的模型中心

那么，我们如何为我们的 NLP 任务找到合适的模型呢？首先，我们想找到一个能总结文本的模型，所以请访问 [`huggingface.co/models`](https://huggingface.co/models) 以获取 Hugging Face 为我们提供的所有模型的概览（参见图 8.17）。

![Hugging Face 上的模型选择](img/img-f8.17.html)

**图 8.17** Hugging Face 上的模型选择

然后，我们在“任务”下选择“摘要”任务（在图 8.17 左下角），并在“语言”下选择英语。现在让我们总结本章的文本。

我们可以从模型选择中选择任何模型。已经下载过多次的模型是理想的选择。这通常表明质量可接受。因此，我们选择 `facebook/bart-large-cnn` 模型，该模型基于 `facebook/bart-base` 模型，并使用特殊数据集进行了定制（代码清单 8.27）。

```
from transformers import pipeline

summarizer = pipeline("summarization",model="facebook/bart-large-cnn", device="cuda")

text = "Having acquired the theoretical knowledge of Convolutional Neural Networks and Transformer Neural Networks in the previous chapter, we will now implement the tools using TensorFlow and the integrated Keras library. We first created our own network model to generate a classifier for the MNIST dataset. We then used (very complex and powerful) pre-trained Deep Neural Nets to apply them to tasks. On the one hand, we used a Convolutional Neural Net called Inception-v3, which is already very good at extracting essential features from an image. Secondly, we used the Hugging Face library to solve typical NLP tasks. This approach, also known as transfer learning, saves us the time-consuming training of our own complex network."

summary = summarizer(text, min_length=10, max_length=100)
print(summary) 
```

```
# Output:
Device set to use cuda
[{'summary_text': 'We first created our own network model to generate a classifier for the MNIST dataset. We then used (very complex and powerful) pre-trained Deep Neural Nets to apply them to tasks. This approach, also known as transfer learning, saves us the time-consuming training of our own complex network.'}] 
```

**清单 8.27** 使用选定模型进行文本摘要

请记住，Transformer 神经网络的输出并不总是相同的。因此，你应该预期会收到不同的文本摘要。

## 8.4 总结

在第 7 章中学习了 CNN 和 Transformer 神经网络的理论知识后，你已经熟悉了使用 TensorFlow、集成的 Keras 库和 Transformer 库进行实践实现的工具。你首先创建了自己的网络模型，为 MNIST 数据集生成了一个分类器。然后，你使用了（非常复杂且强大的）预训练深度神经网络，将其应用于不同的任务。一方面，你使用了名为 Inception-v3 的 CNN，它已经非常擅长从图像中提取关键特征。其次，你使用了 Hugging Face Transformer 库来解决典型的 NLP 任务。这种方法，也称为迁移学习，为你节省了训练自己复杂网络的耗时过程。

## 8.5 延伸阅读

*   Yann LeCun 的《Gradient-Based Learning Applied to Document Recognition》（1998，[`vision.stanford.edu/cs598_spring07/papers/Lecun98.pdf`](http://vision.stanford.edu/cs598_spring07/papers/Lecun98.pdf)）
*   Hugging Face（[`huggingface.co`](https://huggingface.co)）
*   Inception-v3：Christian Szegedy 等人的《Going Deeper with Convolutions》（2014，[`arxiv.org/abs/1409.4842`](https://arxiv.org/abs/1409.4842)）和《1000 Synsets for Task 2 (Same as in ILSVRC2012)》（2014，[`image-net.org/challenges/LSVRC/2014/browse-synsets`](http://image-net.org/challenges/LSVRC/2014/browse-synsets)）
*   Keras（[`keras.io`](https://keras.io)）

# 第二部分

深入探索

在第二部分中，我们将继续关注实践方面，但也会侧重于理论基础。为了帮助你跳出前馈网络的思维定式，并学习如何将其他网络类型用于你的项目，本书的这一部分涵盖了更多关于生物学和生物机制的内容。我们描述了人工神经网络（ANN）的历史发展，描述了机器学习（ML）过程，介绍了不同的学习方法，并提供了应用领域和实际案例的汇编。那么，让我们进入下一轮吧！

# 9 从大脑到网络

以生物学作为数学模型的模板，意味着思考“思考”本身。这难道不是矛盾的吗？大脑能理解自身吗？

到目前为止，我们的重点一直是前馈网络，因为它们是人工神经网络（ANN）模型中最流行和最受欢迎的变体。当然，实际存在的模型远不止于此。生物学原型为我们提供了许多可以在模型中考虑的要点。当然，我们已经可以给出一些此类模型的例子，尽管我们将在后面解释它们的生物学基础：

*   **脉冲神经网络（SNN）** 不使用信号幅度（即输出值）来编码信息，而是使用信号频率，即神经元在特定时间段内放电的次数。这些网络对于时间相关任务非常有用，例如语音处理和传感器数据分析。

*   **自组织映射（SOM）** 模拟大脑中的拓扑表征，用于在皮层中定位身体功能。每个感觉器官和每个动作序列都在大脑的特定区域（表征）中得到表征，因此身体的相邻区域在大脑中也保持其邻近性。这一方面被称为拓扑保持。

*   **新认知机（Neocognitron）** 基于视觉皮层的结构和功能。新认知机由多个层次结构排列的层组成。每层包含对某些特征作出反应的细胞。这些特征从下层到上层变得越来越复杂。新认知机的概念对卷积神经网络（CNN）的发展做出了重大贡献。

*   **循环神经网络（RNN）和长短期记忆（LSTM）网络** 模拟了人脑的时间依赖性和记忆能力，特别是在处理序列数据方面。它们用于语言处理、时间序列分析和机器翻译。

关于其中一些模型及其工作原理的详细讨论，请参阅第 10 章。

## 9.1 你的大脑在行动

让我们从一个简短的例子开始。你正在阅读一本实际上拿在手中的书。现在你读到了这一页的末尾，下一行几乎够不到下一页，不幸的是，只能通过翻页才能看到。令人难以置信的是，你的手伸向书页，用食指和拇指捏住书页，然后翻了过去。你成功地翻了页，并继续阅读，而没有有意识地关注这个神经交互达到顶峰的时刻。如果我们详细审视你完成的这一壮举，那么各种神经元正忙于用这种技能支持你。首先，中枢神经系统在运动神经元的帮助下激活手部和手臂肌肉。感觉信息，例如你的手或手指的位置以及手指压力，不断通过感觉神经元发送到你的大脑，在那里由神经元进行控制，并通过运动神经元发送回肌肉。就这样！你成功地，但可能是无意识地，翻过了这一页。

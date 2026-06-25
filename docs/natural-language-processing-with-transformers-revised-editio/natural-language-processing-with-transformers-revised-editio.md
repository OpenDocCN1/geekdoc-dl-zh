# Transformer 自然语言处理



# 对《*使用Transformer进行自然语言处理*》的赞誉

预训练Transformer语言模型已席卷自然语言处理领域，而🤗 Transformers等库的出现使其更易于使用。还有谁比该库的创建者更能教你如何利用自然语言处理的最新突破呢？《*使用Transformer进行自然语言处理*》是一部杰作，反映了其作者在工程和研究方面的深厚专业素养。这是一本罕见的书，既提供了广泛的覆盖面，又具有深刻的洞察力，并以易于理解的方式巧妙地将研究进展与实际应用相结合。本书对当前自然语言处理中最重要的方法和应用进行了深入的介绍，涵盖从多语言模型到高效模型，从问答系统到文本生成。每一章都提供了基于丰富代码示例的细致概述，突出了最佳实践以及实际考量，使你能够将专注于研究的模型应用于有影响力的现实世界。无论你是自然语言处理新手还是资深人士，这本书都将加深你的理解，并加速你开发和部署最先进模型的过程。

> ——塞巴斯蒂安·鲁德，Google DeepMind

Transformer改变了我们进行自然语言处理的方式，而Hugging Face则开创了我们在产品和研究中使用Transformer的方式。来自Hugging Face的刘易斯·滕斯特尔、莱昂德罗·冯·韦拉和托马斯·沃尔夫合著了这本及时的著作，为这一关键主题提供了便捷且实践性的入门介绍。本书为Transformer机制提供了坚实的概念基础，介绍了Transformer的多样性、Transformer的应用，以及训练和将Transformer投入生产中的实际问题。阅读了本书的部分章节后，凭借其内容的深度和清晰的呈现，我确信这将是任何有兴趣学习Transformer，特别是自然语言处理的人的首选资源。

> ——德利普·拉奥，《*使用PyTorch进行自然语言处理与深度学习*》作者

> 化繁为简。这是一本关于自然语言处理、Transformer及其不断发展的生态系统（Hugging Face）的罕见而珍贵的书。无论这些对你来说是流行术语，还是你已经对其有了扎实的掌握，作者们都将引导你，以幽默、科学的严谨性和大量的代码示例，深入探索这项最酷技术的最深层秘密。从“现成的预训练”到“从头定制”的模型，从性能到缺失标签问题，作者们几乎解决了机器学习工程师在实际中遇到的每一个难题，并提供了最先进的解决方案，使这本书注定在未来几年内成为该领域的标准。

——卢卡·佩罗齐博士，埃森哲数据科学与机器学习副经理

# 序言

当你阅读这些文字时，一个奇迹正在发生：页面上的这些曲线符号正在穿越你的大脑皮层，转化为词语、概念和情感。我于2021年11月写下的这些想法，此刻已成功侵入你的大脑。如果它们能吸引你的注意力，并在这个严酷且竞争激烈的环境中存活足够长的时间，那么当你与他人分享这些想法时，它们或许有机会再次繁衍。多亏了语言，思想变成了空中传播的、极具传染性的脑部病菌——而且没有疫苗可用。

幸运的是，大多数脑部病菌是无害的，¹ 而少数则非常有用。事实上，人类的脑部病菌构成了我们最宝贵的两种财富：知识和文化。正如没有健康的肠道细菌我们就无法正常消化一样，没有健康的脑部病菌我们也无法正常思考。你的大部分想法实际上并不属于你：它们在感染你之前，已经在许多其他大脑中产生、发展和演变。因此，如果我们想构建智能机器，我们就需要找到一种方法来感染它们。

好消息是，过去几年里另一个奇迹正在展开：深度学习的几项突破催生了强大的语言模型。既然你在读这本书，你可能已经看过一些令人惊叹的语言模型演示，比如GPT-3，它只需一个简短的提示，如“一只青蛙遇到一只鳄鱼”，就能写出一个完整的故事。虽然它还远不及莎士比亚，但有时很难相信这些文本是由人工神经网络写成的。事实上，GitHub的Copilot系统正在帮助我写下这些文字：你永远无法知道我真正写了多少。

这场革命远不止于文本生成。它涵盖了自然语言处理的整个领域，从文本分类到摘要、翻译、问答、聊天机器人、自然语言理解等等。只要有语言、语音或文本的地方，就有自然语言处理的应用。你已经可以向手机询问明天的天气，或者与虚拟帮助台助手聊天以解决问题，或者从搜索引擎中获得似乎真正理解你查询的有意义的结果。但这项技术如此新颖，最好的可能尚未到来。

像大多数科学进步一样，自然语言处理的这场近期革命建立在数百位无名英雄的辛勤工作之上。但其成功的三个关键要素确实尤为突出：

-   *Transformer* 是一种神经网络架构，于2017年在一篇名为“Attention Is All You Need”的开创性论文中提出，由谷歌研究团队发表。短短几年内，它席卷了整个领域，击败了通常基于循环神经网络的先前架构。Transformer架构非常擅长捕捉长序列数据中的模式并处理海量数据集——以至于其应用现已远远超出自然语言处理领域，例如扩展到图像处理任务。

-   在大多数项目中，你无法获得庞大的数据集来从头训练模型。幸运的是，通常可以下载一个在通用数据集上*预训练*过的模型：然后你只需要在自己的（小得多的）数据集上对其进行微调。预训练自2010年代初以来一直是图像处理的主流，但在自然语言处理中，它仅限于无上下文的词嵌入（即单个词的密集向量表示）。例如，“bear”这个词在“teddy bear”和“to bear”中具有相同的预训练嵌入。然后，在2018年，几篇论文提出了完整的语言模型，这些模型可以进行预训练并针对各种自然语言处理任务进行微调；这彻底改变了游戏规则。

-   像Hugging Face这样的*模型中心*也改变了游戏规则。早期，预训练模型被随意发布，因此不容易找到你需要的东西。墨菲定律保证了PyTorch用户只能找到TensorFlow模型，反之亦然。而当你确实找到一个模型时，弄清楚如何微调它也并非总是容易。这就是Hugging Face的Transformers库的用武之地：它是开源的，同时支持TensorFlow和PyTorch，并且可以轻松地从Hugging Face Hub下载最先进的预训练模型，只需几行代码即可进行微调。Face Hub，根据你的任务进行配置，在你的数据集上进行微调，并进行评估。该库的使用量正在快速增长：2021年第四季度，超过五千个组织使用了它，并且每月通过pip安装的次数超过四百万次。此外，该库及其生态系统正在超越自然语言处理领域扩展：图像处理模型也已可用。你还可以从Hub下载大量数据集来训练或评估你的模型。

那么，你还能要求什么呢？嗯，就是这本书！它由Hugging Face的开源开发者撰写——包括Transformers库的创建者！——这一点显而易见：你将在这些页面中找到的信息的广度和深度令人惊叹。它涵盖了从Transformer架构本身，到Transformers库及其整个生态系统的所有内容。我特别欣赏其实践导向的方法：你可以在Jupyter笔记本中跟着操作，所有的代码示例都直截了当且易于理解。作者们在训练超大型Transformer模型方面拥有丰富的经验，他们提供了大量关于如何高效运作一切的技巧和窍门。最后但同样重要的是，他们的写作风格直接而生动：读起来就像小说一样。

总之，我非常喜欢这本书，我确信你也会喜欢。任何对构建具有最先进语言处理功能产品感兴趣的人都需要阅读它。它充满了所有正确的思想萌芽！

**奥雷利安·杰龙**
*2021年11月，新西兰奥克兰*

1 关于大脑卫生技巧，请参见CGP Grey关于模因的[精彩视频](https://www.youtube.com/watch?v=NMre0gqWSGQ)。

## 前言

自2017年问世以来，Transformer已成为学术界和工业界处理各种自然语言处理任务的事实标准。你可能在不知不觉中，今天就与一个Transformer进行了交互：谷歌现在使用BERT来增强其搜索引擎，更好地理解用户的搜索查询。同样，OpenAI的GPT系列模型因其生成类人文本和图像的能力，屡次成为主流媒体的头条新闻。¹ 这些Transformer现在为像[GitHub Copilot](https://github.com/features/copilot)这样的应用提供支持，如图P-1所示，它可以将注释转换为源代码，自动为你创建一个神经网络！

那么，Transformer究竟是什么，几乎在一夜之间改变了这个领域？像许多伟大的科学突破一样，它是当时研究界正在酝酿的几个想法的综合，比如*注意力*、*迁移学习*和*扩大神经网络规模*。

但无论多么有用，任何花哨的新方法要想在工业界获得认可，都需要工具使其易于使用。🤗 [Transformers库](https://huggingface.co/transformers/)及其周围的生态系统响应了这一需求，使从业者能够轻松地使用、训练和共享模型。这极大地加速了Transformer的采用，该库现在已被超过五千个组织使用。在整本书中，我们将指导你如何为实际应用训练和优化这些模型。

```python
# Create a convolutional neural network to classify MNIST images in PyTorch.
class ConvNet(nn.Module):
    def __init__(self):
        super(ConvNet, self).__init__()
        self.conv1 = nn.Conv2d(1, 10, kernel_size=5)
        self.conv2 = nn.Conv2d(10, 20, kernel_size=5)
        self.conv2_drop = nn.Dropout2d()
        self.fc1 = nn.Linear(320, 50)
        self.fc2 = nn.Linear(50, 10)

    def forward(self, x):
        x = F.relu(F.max_pool2d(self.conv1(x), 2))
        x = F.relu(F.max_pool2d(self.conv2_drop(self.conv2(x)), 2))
        x = x.view(-1, 320)
        x = F.relu(self.fc1(x))
        x = F.dropout(x, training=self.training)
        x = self.fc2(x)
        return F.log_softmax(x, dim=1)
```

图P-1. GitHub Copilot的一个示例，其中，给定任务的简要描述，应用程序为整个类提供了建议（`class`之后的所有内容都是自动生成的）

## 本书适合谁？

本书是为数据科学家和机器学习工程师编写的，他们可能听说过涉及Transformer的最新突破，但缺乏深入的指南来帮助他们将这些模型应用于自己的用例。本书并非机器学习入门，我们假设你熟悉Python编程，并对PyTorch和TensorFlow等深度学习框架有基本了解。我们还假设你有一些在GPU上训练模型的实践经验。尽管本书侧重于🤗 Transformers的PyTorch API，但第2章向你展示了如何将所有示例转换为TensorFlow。

以下资源为本书涵盖的主题提供了良好的基础。我们假设你的技术水平大致与它们相当：

- *使用Scikit-Learn和TensorFlow进行动手机器学习*，作者：奥雷利安·杰龙（O’Reilly）
- *使用fastai和PyTorch的深度学习实战*，作者：杰瑞米·霍华德和西尔万·古格（O’Reilly）
- *使用PyTorch进行自然语言处理*，作者：德利普·拉奥和布莱恩·麦克马汉（O’Reilly）
- *Hugging Face课程*，由Hugging Face开源团队提供

## 你将学到什么

本书的目标是使你能够构建自己的语言应用。为此，它侧重于实际用例，并仅在必要时深入探讨理论。本书的风格是实践性的，我们强烈建议你通过亲自运行代码示例来进行实验。

本书涵盖了Transformer在自然语言处理中的所有主要应用，每一章（少数例外）都专注于一项任务，并结合一个实际用例和数据集。每一章还介绍了一些额外的概念。以下是我们将涵盖的任务和主题的高层概述：

- 第1章，*你好，Transformer*，介绍Transformer并将其置于背景中。它还提供了对Hugging Face生态系统的介绍。
- 第2章，*文本分类*，专注于情感分析任务（一个常见的文本分类问题），并介绍Trainer API。
- 第3章，*Transformer剖析*，更深入地探讨Transformer架构，为你学习后续章节做准备。
- 第4章，*多语言命名实体识别*，专注于在多种语言的文本中识别实体的任务（一个标记分类问题）。
- 第5章，*文本生成*，探索Transformer模型生成文本的能力，并介绍解码策略和评估指标。
- 第6章，*摘要生成*，深入探讨文本摘要这一复杂的序列到序列任务，并探索用于此任务的评估指标。
- 第7章，*问答*，专注于构建基于评论的问答系统，并介绍使用Haystack进行检索。
- **第8章，*让Transformer在生产中高效运行***，专注于模型性能。我们将研究意图检测任务（一种序列分类问题），并探索知识蒸馏、量化和剪枝等技术。
- **第9章，*处理少量或无标签数据***，探讨在缺乏大量标记数据的情况下提高模型性能的方法。我们将构建一个GitHub问题标签器，并探索零样本分类和数据增强等技术。
- **第10章，*从头训练Transformer***，向你展示如何从头构建和训练一个用于自动补全Python源代码的模型。我们将研究数据集流式处理和大规模训练，并构建我们自己的分词器。
- **第11章，*未来方向***，探讨Transformer面临的挑战以及该领域研究的一些令人兴奋的新方向。

🤗 Transformers为使用和训练Transformer模型提供了多个抽象层次。我们将从易于使用的管道开始，这些管道允许我们通过几行代码将文本示例传递给模型并检查预测结果。然后我们将转向分词器、模型类和Trainer API，这些允许我们为自己的用例训练模型。稍后，我们将向你展示如何用🤗 Accelerate库替换Trainer，该库让我们完全控制训练循环，并允许我们完全从头开始训练大规模Transformer！尽管每一章基本上是独立的，但后期章节的任务难度会增加。因此，我们建议从第1章和第2章开始，然后再深入你最感兴趣的主题。

除了🤗 Transformers和🤗 Accelerate，我们还将广泛使用🤗 Datasets，它与其他库无缝集成。🤗 Datasets提供了与Pandas类似的数据处理功能，但它是从头开始设计用于处理大型数据集和机器学习的。

有了这些工具，你便拥有了应对几乎所有自然语言处理挑战所需的一切！

## 软件和硬件要求

由于本书注重实践，我们强烈建议你在阅读每一章时运行代码示例。由于我们处理的是Transformer模型，你需要一台配备NVIDIA GPU的计算机来训练这些模型。幸运的是，有几个免费的在线选项可供使用，包括：

- Google Colaboratory
- Kaggle Notebooks
- Paperspace Gradient Notebooks

要运行这些示例，你需要按照我们提供在本书GitHub仓库中的安装指南操作。你可以在 https://github.com/nlp-with-transformers/notebooks 找到该指南和代码示例。

> **提示**

我们使用NVIDIA Tesla P100 GPU（16GB显存）开发了本书的大部分章节。一些免费平台提供的GPU显存较小，因此在训练模型时你可能需要减小批量大小。

## 本书使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

*等宽字体*

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**等宽粗体**

显示用户应原样输入的命令或其他文本。

*等宽斜体*

显示应替换为用户提供的值或由上下文确定的值的文本。

> **提示**

此元素表示提示或建议。

> **注意**

此元素表示一般性说明。

> **警告**

此元素表示警告或注意事项。

## 使用代码示例

补充材料（代码示例、练习等）可在 https://github.com/nlp-with-transformers/notebooks 下载。

如果你在使用代码示例时遇到技术问题或问题，请发送电子邮件至 bookquestions@oreilly.com。

本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在你的程序和文档中使用它。除非你复制了大量代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码片段的程序不需要许可。销售或分发O'Reilly书籍中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量示例代码纳入你的产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和ISBN。例如：“*Natural Language Processing with Transformers* by Lewis Tunstall, Leandro von Werra, and Thomas Wolf (O’Reilly). Copyright 2022 Lewis Tunstall, Leandro von Werra, and Thomas Wolf, 978-1-098-13679-6.”

如果你认为你对代码示例的使用超出了合理使用范围或上述许可范围，请随时通过 permissions@oreilly.com 联系我们。

## O'Reilly在线学习

> **注意**

40多年来，*O'Reilly Media* 一直提供技术和商业培训、知识和见解，帮助企业取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O'Reilly的在线学习平台为你提供按需访问的直播培训课程、深入的学习路径、交互式编码环境以及来自O'Reilly和200多家其他出版商的大量文本和视频资源。更多信息，请访问 [http://oreilly.com](http://oreilly.com)。

## 如何联系我们

请将有关本书的评论和问题寄给出版商：

- O’Reilly Media, Inc.
- 1005 Gravenstein Highway North
- Sebastopol, CA 95472
- 800-998-9938 (美国或加拿大)
- 707-829-0515 (国际或本地)
- 707-829-0104 (传真)

我们为本书设有一个网页，其中列出了勘误、示例和任何其他信息。你可以通过 [https://oreil.ly/nlp-with-transformers](https://oreil.ly/nlp-with-transformers) 访问此页面。

通过电子邮件 [bookquestions@oreilly.com](mailto:bookquestions@oreilly.com) 对本书发表评论或提出技术问题。

有关我们书籍和课程的新闻和信息，请访问 [http://oreilly.com](http://oreilly.com)。

在Facebook上找到我们：[http://facebook.com/oreilly](http://facebook.com/oreilly)

在Twitter上关注我们：[http://twitter.com/oreillymedia](http://twitter.com/oreillymedia)

在YouTube上观看我们：[http://youtube.com/oreillymedia](http://youtube.com/oreillymedia)

## 致谢

撰写一本关于机器学习领域发展最快方向之一的书籍，离不开许多人的帮助。我们感谢出色的O'Reilly团队，特别是Melissa Potter、Rebecca Novack和Katherine Tozer的支持和建议。本书也受益于出色的审稿人，他们花费了无数小时为我们提供了宝贵的反馈。我们特别感谢Luca Perozzi、Hamel Husain、Shabie Iqbal、Umberto Lupo、Malte Pietsch、Timo Möller和Aurélien Géron的详细审阅。我们感谢deepset的Branden Chan帮助扩展Haystack库以支持第7章中的用例。本书中精美的插图归功于出色的Christa Lanz——感谢你让这本书格外特别。我们也很幸运得到了整个Hugging Face团队的支持。非常感谢Quentin Lhoest回答了关于🤗 Datasets的无数问题，感谢Lysandre Debut在与Hugging Face Hub相关的所有事情上提供的帮助，感谢Sylvain Gugger在🤗 Accelerate方面的帮助，以及感谢Joe Davison在第9章关于零样本学习方面的启发。我们还感谢Sidd Karamcheti和整个Mistral团队为GPT-2添加了稳定性调整，使第10章成为可能。本书完全在Jupyter Notebooks中编写，我们感谢Jeremy Howard和Sylvain Gugger创建了像fastdoc这样令人愉快的工具，使这成为可能。

## Lewis

致Sofia，感谢你一直以来的支持和鼓励——没有这两者，这本书就不会存在。经过长时间的写作，我们终于可以再次享受周末了！

## Leandro

感谢Janine，在这一年漫长的夜晚和忙碌的周末里，感谢你的耐心和鼓励的支持。

## Thomas

我首先要感谢Lewis和Leandro提出了这本书的想法，并大力推动以如此美观和易于理解的形式制作它。我还要感谢所有Hugging Face团队，相信AI是一项社区努力的使命，以及整个NLP/AI社区与我们一起构建和使用本书中描述的库和研究。

比我们构建的东西更重要的是我们所走的旅程，我们很荣幸能与成千上万的社区成员和像你这样的读者一起走这条路。我们衷心感谢大家。

1 NLP研究人员倾向于以*芝麻街*中的角色命名他们的创造物。我们将在[第1章](#chapter-1)中解释所有这些首字母缩略词的含义。

# 第1章. 你好，Transformer

2017年，谷歌的研究人员发表了一篇论文，提出了一种用于序列建模的新型神经网络架构。¹ 这种被称为*Transformer*的架构在机器翻译任务上超越了循环神经网络（RNN），无论是在翻译质量还是训练成本方面。

与此同时，一种名为ULMFiT的有效迁移学习方法表明，在非常大且多样化的语料库上训练长短期记忆（LSTM）网络，可以用很少的标注数据产生最先进的文本分类器。²

这些进步是当今两个最著名的Transformer的催化剂：生成式预训练Transformer（GPT）³和来自Transformer的双向编码器表示（BERT）。⁴ 通过将Transformer架构与无监督学习相结合，这些模型消除了从头开始训练特定任务架构的需要，并在几乎所有NLP基准测试中以显著优势打破了记录。自GPT和BERT发布以来，涌现出了一大堆Transformer模型；图1-1展示了最突出模型的时间线。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_25_0.png)

但我们有点超前了。要理解Transformer的新颖之处，我们首先需要解释：

- 编码器-解码器框架
- 注意力机制
- 迁移学习

在本章中，我们将介绍Transformer普遍存在的核心概念，概览一些它们擅长的任务，并以Hugging Face工具和库生态系统作为结尾。

让我们从探索编码器-解码器框架和Transformer崛起之前的架构开始。

## 编码器-解码器框架

在Transformer出现之前，LSTM等循环架构是自然语言处理领域的前沿技术。这类架构在网络连接中包含反馈循环，允许信息从一步传递到下一步，使其非常适合对文本等序列数据进行建模。如图1-2左侧所示，循环神经网络接收输入（可以是单词或字符），通过网络处理后输出一个称为*隐藏状态*的向量。同时，模型通过反馈循环将部分信息反馈给自身，供下一步使用。如果我们像图1-2右侧那样“展开”这个循环，就能更清晰地看到：循环神经网络在每一步都会将其状态信息传递给序列中的下一个操作。这使得循环神经网络能够跟踪先前步骤的信息，并将其用于输出预测。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_26_0.png)

这些架构（并且至今仍然）广泛应用于自然语言处理任务、语音处理和时间序列分析。你可以在安德烈·卡帕西的博客文章“[循环神经网络的惊人有效性](https://karpathy.github.io/2015/05/21/rnn-effectiveness/)”中找到对其能力的精彩阐述。

循环神经网络发挥重要作用的一个领域是机器翻译系统的开发，其目标是将一种语言的单词序列映射到另一种语言。这类任务通常采用*编码器-解码器*或*序列到序列*架构来解决，^5 这种架构非常适合输入和输出都是任意长度序列的情况。编码器的任务是将输入序列的信息编码为数值表示，通常称为*最终隐藏状态*。然后将该状态传递给解码器，由解码器生成输出序列。

通常，编码器和解码器组件可以是任何能够建模序列的神经网络架构。图1-3展示了一对循环神经网络的示例，其中英文句子“Transformers are great!”被编码为隐藏状态向量，然后解码生成德语翻译“Transformer sind grossartig!”。输入单词按顺序通过编码器，输出单词则从上到下逐个生成。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_27_0.png)

图1-3. 使用一对循环神经网络的编码器-解码器架构（通常，循环层远多于图中所示）

尽管这种架构简洁优雅，但其一个弱点是编码器的最终隐藏状态会造成*信息瓶颈*：它必须表示整个输入序列的含义，因为这是解码器在生成输出时唯一能访问的信息。对于长序列来说，这尤其具有挑战性，因为在将所有信息压缩为单一固定表示的过程中，序列开头的信息可能会丢失。

幸运的是，有一种方法可以突破这个瓶颈，即让解码器能够访问编码器的所有隐藏状态。这种通用机制称为*注意力机制*，⁶ 它是许多现代神经网络架构的关键组成部分。理解注意力机制如何为循环神经网络发展而来，将为我们理解Transformer架构的主要构建模块之一奠定良好基础。让我们深入探讨一下。

## 注意力机制

注意力机制背后的主要思想是：编码器不再为输入序列生成单一的隐藏状态，而是在每一步都输出一个解码器可以访问的隐藏状态。然而，同时使用所有状态会给解码器带来巨大的输入，因此需要某种机制来确定优先使用哪些状态。这就是注意力机制的作用：它允许解码器在每个解码时间步为编码器的每个状态分配不同的权重或“注意力”。图1-4展示了这一过程，其中显示了注意力机制在预测输出序列第三个标记时的作用。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_28_0.png)

通过关注每个时间步最相关的输入标记，这些基于注意力的模型能够学习生成翻译中的单词与源句子中单词之间的非平凡对齐关系。例如，图1-5可视化了一个英法翻译模型的注意力权重，其中每个像素表示一个权重。该图展示了解码器如何正确对齐“zone”和“Area”这两个在两种语言中顺序不同的单词。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_29_0.png)

尽管注意力机制使得翻译质量大幅提升，但使用循环模型作为编码器和解码器仍然存在一个主要缺点：计算本质上是顺序的，无法在输入序列上并行化。

Transformer引入了一种新的建模范式：完全摒弃循环，转而完全依赖一种特殊形式的注意力机制，称为*自注意力*。我们将在第3章更详细地介绍自注意力，但其基本思想是允许注意力在神经网络的*同一层*中的所有状态上操作。如图1-6所示，编码器和解码器都有各自的自注意力机制，其输出被馈送到前馈神经网络中。这种架构的训练速度比循环模型快得多，为自然语言处理领域的许多近期突破铺平了道路。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_29_1.png)

在原始Transformer论文中，翻译模型是在包含多种语言句子对的大型语料库上从头开始训练的。然而，在自然语言处理的许多实际应用中，我们无法获得大量带标签的文本数据来训练模型。要启动Transformer革命，还缺少最后一块拼图：迁移学习。

## 自然语言处理中的迁移学习

如今，在计算机视觉领域，使用迁移学习来训练卷积神经网络（如ResNet）已成为常见做法：先在一个任务上训练，然后将其适配或*微调*到新任务上。这使得网络能够利用从原始任务中学到的知识。在架构上，这涉及将模型分为*主体*和*头部*，其中头部是特定任务的网络。在训练过程中，主体的权重学习源域的广泛特征，这些权重被用于初始化新任务的新模型。⁷ 与传统的监督学习相比，这种方法通常能产生高质量的模型，可以在各种下游任务上更高效地训练，并且所需标签数据少得多。图1-7展示了两种方法的比较。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_31_0.png)

在计算机视觉中，模型首先在ImageNet等大规模数据集上进行训练，这些数据集包含数百万张图像。这个过程称为*预训练*，其主要目的是教会模型图像的基本特征，如边缘或颜色。然后，这些预训练模型可以在下游任务（如使用相对较少的标记样本（通常每个类别几百个）对花卉物种进行分类）上进行微调。微调后的模型通常比在相同数量标记数据上从头开始训练的监督模型达到更高的准确率。

尽管迁移学习已成为计算机视觉领域的标准方法，但多年来，人们并不清楚自然语言处理领域类似的预训练过程是什么。因此，自然语言处理应用通常需要大量标记数据才能达到高性能。即便如此，其性能也无法与视觉领域取得的成果相提并论。

2017年和2018年，几个研究小组提出了新方法，最终使迁移学习在自然语言处理领域得以实现。这始于OpenAI研究人员的一个洞察：他们通过使用从无监督预训练中提取的特征，在情感分类任务上获得了强劲的性能。⁸ 随后是ULMFiT，它引入了一个通用框架，用于将预训练的LSTM模型适配到各种任务。⁹

如图1-8所示，ULMFiT涉及三个主要步骤：

### 预训练

初始训练目标相当简单：根据前面的单词预测下一个单词。这个任务被称为*语言建模*。这种方法的精妙之处在于不需要标记数据，并且可以利用维基百科等来源提供的丰富文本。¹⁰

### 领域适配

一旦语言模型在大规模语料库上完成预训练，下一步就是将其适配到目标领域语料库（例如，从维基百科适配到图1-8中的IMDb电影评论语料库）。这个阶段仍然使用语言建模，但现在模型需要预测目标语料库中的下一个单词。

### 微调

在这一步，语言模型通过为目标任务添加分类层进行微调（例如，图1-8中对电影评论情感进行分类）。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_32_0.png)

通过为自然语言处理引入一个可行的预训练和迁移学习框架，ULMFiT提供了让Transformer腾飞所缺失的关键部分。2018年，两个Transformer模型发布，它们将自注意力与迁移学习相结合：

## GPT

仅使用Transformer架构的解码器部分，以及与ULMFiT相同的语言建模方法。GPT在BookCorpus上进行了预训练，¹¹ 该语料库包含来自冒险、奇幻和浪漫等多种类型的7,000本未出版书籍。

## BERT

使用了Transformer架构的编码器部分，以及一种称为*掩码语言建模*的特殊语言建模形式。掩码语言建模的目标是预测文本中被随机掩码的词语。例如，给定一个句子如“我看了看我的[MASK]，发现[MASK]迟到了。”，模型需要预测由[MASK]表示的被掩码词语最可能的候选词。BERT在BookCorpus和英文维基百科上进行了预训练。

GPT和BERT在各种NLP基准测试中设立了新的最先进水平，并开启了Transformer的时代。

然而，由于不同的研究实验室以不兼容的框架（PyTorch或TensorFlow）发布其模型，NLP从业者并不总是能轻松地将这些模型移植到自己的应用中。随着🤗 Transformers的发布，一个统一的API逐渐构建起来，涵盖了超过50种架构。这个库催化了Transformer研究的爆发，并迅速传播到NLP从业者手中，使得将这些模型集成到当今许多实际应用中变得轻而易举。让我们一起来看看！

## Hugging Face Transformers：弥合鸿沟

将一种新颖的机器学习架构应用于新任务可能是一项复杂的任务，通常涉及以下步骤：

1.  用代码实现模型架构，通常基于PyTorch或TensorFlow。
2.  从服务器加载预训练权重（如果可用）。
3.  预处理输入，将其传递给模型，并应用一些特定于任务的后处理。
4.  实现数据加载器，并定义损失函数和优化器来训练模型。

每个步骤都需要针对每个模型和任务进行定制逻辑。传统上（但并非总是如此！），当研究小组发表新论文时，他们也会随模型权重一起发布代码。然而，这些代码很少标准化，通常需要数天的工程工作来适应新的用例。

这就是🤗 Transformers拯救NLP从业者的地方！它提供了一个标准化的接口，用于访问广泛的Transformer模型，以及代码和工具，以便将这些模型适应新的用例。该库目前支持三大深度学习框架（PyTorch、TensorFlow和JAX），并允许您轻松地在它们之间切换。此外，它还提供了特定于任务的头部，使您可以轻松地在下游任务（如文本分类、命名实体识别和问答）上微调Transformer。这将从业者训练和测试几个模型的时间从一周缩短到一个下午！

您将在下一节中亲眼看到这一点，我们将展示仅用几行代码，🤗 Transformers就可以应用于解决您在实际中可能遇到的一些最常见的NLP应用。

## Transformer应用之旅

每个NLP任务都从一段文本开始，比如下面这段关于某个在线订单的虚构客户反馈：

```
text = """Dear Amazon, last week I ordered an Optimus Prime action figure from your online store in Germany. Unfortunately, when I opened the package, I discovered to my horror that I had been sent an action figure of Megatron instead! As a lifelong enemy of the Decepticons, I hope you can understand my dilemma. To resolve the issue, I demand an exchange of Megatron for the Optimus Prime figure I ordered. Enclosed are copies of my records concerning this purchase. I expect to hear from you soon. Sincerely, Bumblebee."""
```

根据您的应用，您处理的文本可能是一份法律合同、一份产品描述，或者其他完全不同的东西。对于客户反馈，您可能想知道反馈是积极的还是消极的。这个任务称为*情感分析*，是更广泛的*文本分类*主题的一部分，我们将在[第2章](https://example.com/chapter2)中探讨。现在，让我们看看使用🤗 Transformers从我们的文本中提取情感需要什么。

## 文本分类

正如我们将在后续章节中看到的，🤗 Transformers有一个分层的API，允许您在不同的抽象级别上与库交互。在本章中，我们将从*pipeline*开始，它抽象了将原始文本转换为来自微调模型的预测集所需的所有步骤。

在🤗 Transformers中，我们通过调用`pipeline()`函数并提供我们感兴趣的任务名称来实例化一个pipeline：

```
from transformers import pipeline

classifier = pipeline("text-classification")
```

第一次运行此代码时，您会看到几个进度条出现，因为pipeline会自动从[Hugging Face Hub](https://huggingface.co/)下载模型权重。第二次实例化pipeline时，库会注意到您已经下载了权重，并将使用缓存版本。默认情况下，文本分类pipeline使用一个专为情感分析设计的模型，但它也支持多类和多标签分类。

现在我们有了pipeline，让我们生成一些预测！每个pipeline接受一个字符串文本（或字符串列表）作为输入，并返回一个预测列表。每个预测都是一个Python字典，因此我们可以使用Pandas将其漂亮地显示为DataFrame：

```
import pandas as pd

outputs = classifier(text)
pd.DataFrame(outputs)
```

| | label | score |
|---|---|---|
| 0 | NEGATIVE | 0.901546 |

在这种情况下，模型非常确信文本具有负面情感，考虑到我们正在处理一位愤怒客户的投诉，这是合理的！请注意，对于情感分析任务，pipeline只返回POSITIVE或NEGATIVE标签之一，因为另一个可以通过计算1-score来推断。

现在让我们看看另一个常见任务：识别文本中的命名实体。

## 命名实体识别

预测客户反馈的情感是一个好的开始，但您通常想知道反馈是否关于特定的物品或服务。在NLP中，现实世界中的对象（如产品、地点和人）被称为*命名实体*，从文本中提取它们被称为*命名实体识别*（NER）。我们可以通过加载相应的pipeline并将我们的客户评论输入其中来应用NER：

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

您可以看到，pipeline检测到了所有实体，并为每个实体分配了一个类别，如ORG（组织）、LOC（地点）或PER（人）。这里我们使用了`aggregation_strategy`参数，根据模型的预测对单词进行分组。例如，实体“Optimus Prime”由两个单词组成，但被分配了一个单一的类别：MISC（杂项）。分数告诉我们模型对其识别的实体有多自信。我们可以看到，它对“Decepticons”和第一次出现的“Megatron”最不自信，这两个实体它都未能分组为单一实体。

> **注意**
> 看到上表中word列里那些奇怪的井号（#）了吗？这些是由模型的*分词器*产生的，它将单词分割成称为*标记*的原子单元。您将在[第2章](Chapter 2)中了解有关分词的所有内容。

从文本中提取所有命名实体很好，但有时我们希望提出更有针对性的问题。这就是我们可以使用*问答*的地方。

## 问答

在问答任务中，我们向模型提供一段称为*上下文*的文本，以及一个我们希望提取答案的问题。然后，模型会返回与答案相对应的文本片段。让我们看看当针对客户反馈提出一个具体问题时，会得到什么结果：

```python
reader = pipeline("question-answering")
question = "What does the customer want?"
outputs = reader(question=question, context=text)
pd.DataFrame([outputs])
```

| | score | start | end | answer |
|---|---|---|---|---|
| 0 | 0.631291 | 335 | 358 | an exchange of Megatron |

我们可以看到，除了答案之外，管道还返回了起始和结束整数，它们对应于答案片段在文本中被找到的字符索引（就像NER标注一样）。问答有几种不同的类型，我们将在第7章中探讨，但这种特定的类型被称为*抽取式问答*，因为答案是直接从文本中抽取出来的。

通过这种方法，你可以快速阅读并提取客户反馈中的相关信息。但如果你收到一大堆冗长的投诉，而你又没有时间全部阅读呢？让我们看看摘要模型是否能帮上忙！

## 摘要

文本摘要的目标是将长文本作为输入，并生成一个包含所有相关事实的简短版本。这比之前的任务要复杂得多，因为它要求模型*生成*连贯的文本。按照现在应该已经熟悉的模式，我们可以如下实例化一个摘要管道：

```python
summarizer = pipeline("summarization")
outputs = summarizer(text, max_length=45, clean_up_tokenization_spaces=True)
print(outputs[0]['summary_text'])
```

> 大黄蜂从您在德国的在线商店订购了一个擎天柱动作人偶。不幸的是，当我打开包裹时，我惊恐地发现收到的竟然是一个威震天的动作人偶。

这个摘要还不错！虽然复制了原文的部分内容，但模型能够抓住问题的本质，并正确识别出出现在末尾的“大黄蜂”是投诉的作者。在这个例子中，你还可以看到我们向管道传递了一些关键字参数，如`max_length`和`clean_up_tokenization_spaces`；这些参数允许我们在运行时调整输出。

但是，当你收到一种你不懂的语言的反馈时，该怎么办呢？你可以使用谷歌翻译，或者使用你自己的Transformer模型来为你翻译！

## 翻译

与摘要类似，翻译也是一个输出由生成文本组成的任务。让我们使用一个翻译管道将英文文本翻译成德文：

```python
translator = pipeline("translation_en_to_de",
                    model="Helsinki-NLP/opus-mt-en-de")
outputs = translator(text, clean_up_tokenization_spaces=True, min_length=100)
print(outputs[0]['translation_text'])
```

Sehr geehrter Amazon, letzte Woche habe ich eine Optimus Prime Action Figur aus Ihrem Online-Shop in Deutschland bestellt. Leider, als ich das Paket öffnete, entdeckte ich zu meinem Entsetzen, dass ich stattdessen eine Action Figur von Megatron geschickt worden war! Als lebenslanger Feind der Decepticons, Ich hoffe, Sie können mein Dilemma verstehen. Um das Problem zu lösen, Ich fordere einen Austausch von Megatron für die Optimus Prime Figur habe ich bestellt. Anbei sind Kopien meiner Aufzeichnungen über diesen Kauf. Ich erwarte, bald von Ihnen zu hören. Aufrichtig, Bumblebee.

同样，模型生成了一个非常好的翻译，正确地使用了德语的正式代词，如“Ihrem”和“Sie”。这里我们还展示了如何覆盖管道中的默认模型，以选择最适合你应用的模型——你可以在Hugging Face Hub上找到数千种语言对的模型。在我们退后一步，审视整个Hugging Face生态系统之前，让我们先看最后一个应用。

## 文本生成

假设你希望通过一个自动补全功能，能够更快地回复客户反馈。使用文本生成模型，你可以这样做：

```python
generator = pipeline("text-generation")
response = "Dear Bumblebee, I am sorry to hear that your order was mixed up."
prompt = text + "\n\nCustomer service response:\n" + response
outputs = generator(prompt, max_length=200)
print(outputs[0]['generated_text'])
```

Dear Amazon, last week I ordered an Optimus Prime action figure from your online store in Germany. Unfortunately, when I opened the package, I discovered to my horror that I had been sent an action figure of Megatron instead! As a lifelong enemy of the Decepticons, I hope you can understand my dilemma. To resolve the issue, I demand an exchange of Megatron for the Optimus Prime figure I ordered. Enclosed are copies of my records concerning this purchase. I expect to hear from you soon. Sincerely, Bumblebee.

Customer service response:
Dear Bumblebee, I am sorry to hear that your order was mixed up. The order was completely mislabeled, which is very common in our online store, but I can appreciate it because it was my understanding from this site and our customer service of the previous day that your order was not made correct in our mind and that we are in a process of resolving this matter. We can assure you that your order

好吧，也许我们不会想用这个补全结果来安抚大黄蜂，但你大概明白了意思。

既然你已经看到了Transformer模型的一些酷炫应用，你可能想知道训练是在哪里进行的。我们在本章中使用的所有模型都是公开可用的，并且已经针对手头的任务进行了微调。然而，通常情况下，你会希望在自己的数据上微调模型，在接下来的章节中，你将学习如何做到这一点。

但训练模型只是任何NLP项目的一小部分——能够高效地处理数据、与同事分享结果以及使你的工作可复现也是关键组成部分。幸运的是，🤗 Transformers周围有一个庞大的有用工具生态系统，支持现代机器学习工作流程的大部分内容。让我们来看看。

## Hugging Face生态系统

从🤗 Transformers开始，它已经迅速发展成一个完整的生态系统，包含许多库和工具，以加速你的NLP和机器学习项目。Hugging Face生态系统主要由两部分组成：一系列库和Hub，如图1-9所示。库提供代码，而Hub提供预训练模型权重、数据集、评估指标脚本等。在本节中，我们将简要介绍各个组成部分。我们将跳过🤗 Transformers，因为我们已经讨论过它，并且在本书的后续内容中会看到更多。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_42_0.png)

## Hugging Face Hub

如前所述，迁移学习是推动Transformer成功的关键因素之一，因为它使得为新任务重用预训练模型成为可能。因此，能够快速加载预训练模型并用其进行实验至关重要。

Hugging Face Hub托管了超过20,000个免费可用的模型。如图1-10所示，有针对任务、框架、数据集等的过滤器，旨在帮助你浏览Hub并快速找到有希望的候选模型。正如我们在管道中看到的，在代码中加载一个有希望的模型实际上只需要一行代码。这使得尝试各种模型变得简单，并让你能够专注于项目中特定领域的部分。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_43_0.png)

除了模型权重，Hub还托管数据集和用于计算指标的脚本，这些脚本让你能够复现已发表的结果或为你的应用利用额外的数据。

Hub还提供*模型卡*和*数据集卡*，以记录模型和数据集的内容，并帮助你做出明智的决定，判断它们是否适合你。Hub最酷的功能之一是，你可以通过各种特定任务的交互式小部件直接试用任何模型，如图1-11所示。

## Hugging Face Tokenizers

本章中我们看到的每个管道示例背后，都有一个分词步骤，它将原始文本分割成称为“词元”的更小片段。我们将在[第2章](Chapter 2)中详细探讨其工作原理，但目前只需理解词元可以是单词、单词的一部分，或仅仅是标点符号等字符。Transformer模型是在这些词元的数值表示上进行训练的，因此正确完成这一步对于整个NLP项目至关重要！

🤗 Tokenizers提供了多种分词策略，并且得益于其Rust后端，分词速度极快。¹² 它还负责所有预处理和后处理步骤，例如规范化输入和将模型输出转换为所需格式。通过🤗 Tokenizers，我们可以像使用🤗 Transformers加载预训练模型权重一样，轻松加载分词器。

我们需要数据集和指标来训练和评估模型，因此让我们来看看负责这一部分的🤗 Datasets。

## Hugging Face Datasets

加载、处理和存储数据集可能是一个繁琐的过程，尤其是当数据集过大而无法放入笔记本电脑的内存时。此外，你通常需要编写各种脚本来下载数据并将其转换为标准格式。

🤗 Datasets通过为Hub上数千个数据集提供标准接口，简化了这一过程。它还提供智能缓存（这样你就不必每次运行代码时都重新进行预处理），并利用一种称为*内存映射*的特殊机制来避免内存限制，该机制将文件内容存储在虚拟内存中，并使多个进程能够更高效地修改文件。该库还与Pandas和NumPy等流行框架兼容，因此你无需离开自己喜爱的数据处理工具。

然而，如果没有可靠的性能衡量方法，拥有好的数据集和强大的模型也是徒劳的。不幸的是，经典的NLP指标有许多不同的实现，这些实现可能存在细微差异，从而导致误导性结果。🤗 Datasets通过提供许多指标的脚本，有助于使实验更具可重复性，结果更值得信赖。

有了🤗 Transformers、🤗 Tokenizers和🤗 Datasets库，我们就拥有了训练自己的Transformer模型所需的一切！然而，正如我们将在第10章看到的，在某些情况下，我们需要对训练循环进行细粒度控制。这就是生态系统中最后一个库发挥作用的地方：🤗 Accelerate。

## Hugging Face Accelerate

如果你曾经不得不在PyTorch中编写自己的训练脚本，那么在尝试将代码从笔记本电脑移植到组织集群时，你可能遇到过一些头疼的问题。🤔 Accelerate在你的常规训练循环之上添加了一个抽象层，负责处理训练基础设施所需的所有自定义逻辑。这通过简化必要时基础设施的更改，实实在在地加速了你的工作流程。

以上总结了Hugging Face开源生态系统的核心组件。但在结束本章之前，让我们看看在现实世界中部署Transformer时面临的一些常见挑战。

## Transformer的主要挑战

在本章中，我们已经初步了解了Transformer模型可以处理的广泛NLP任务。阅读媒体头条新闻，有时听起来它们的能力是无限的。然而，尽管它们很有用，但Transformer远非万能良药。以下是与它们相关的一些挑战，我们将在本书中进行探讨：

*语言*

NLP研究主要由英语主导。虽然有其他语言的模型，但很难找到针对稀有或低资源语言的预训练模型。在第4章中，我们将探讨多语言Transformer及其执行零样本跨语言迁移的能力。

*数据可用性*

尽管我们可以使用迁移学习来显著减少模型所需的标记训练数据量，但与人类执行任务所需的数据量相比，这仍然很多。处理标记数据很少或没有标记数据的场景是第9章的主题。

*处理长文档*

自注意力机制在段落长度的文本上效果极佳，但当我们处理更长的文本（如整个文档）时，它会变得非常昂贵。第11章将讨论缓解这一问题的方法。

*不透明性*

与其他深度学习模型一样，Transformer在很大程度上是不透明的。很难或不可能解开模型“为什么”做出某个预测。当这些模型被部署用于做出关键决策时，这是一个特别艰巨的挑战。我们将在第2章和第4章探讨一些探测Transformer模型错误的方法。

*偏见*

Transformer模型主要是在来自互联网的文本数据上进行预训练的。这会将数据中存在的所有偏见烙印到模型中。确保这些模型既不种族主义、性别歧视，也不更糟，是一项艰巨的任务。我们将在第10章更详细地讨论其中一些问题。

尽管令人生畏，但这些挑战中的许多都是可以克服的。除了在提到的特定章节中，我们将在接下来的几乎每一章中触及这些主题。

## 结论

希望到现在为止，你已经对如何开始训练并将这些多功能模型集成到自己的应用中感到兴奋了！你在本章中看到，只需几行代码，你就可以使用最先进的模型进行分类、命名实体识别、问答、翻译和摘要，但这真的只是“冰山一角”。

在接下来的章节中，你将学习如何将Transformer应用于广泛的用例，例如构建文本分类器、用于生产的轻量级模型，甚至从头开始训练语言模型。我们将采用实践方法，这意味着对于涵盖的每个概念，都会有相应的代码，你可以在Google Colab或自己的GPU机器上运行。

现在我们已经掌握了Transformer背后的基本概念，是时候动手实践我们的第一个应用了：文本分类。这是下一章的主题！

1.  A. Vaswani et al., “Attention Is All You Need”, (2017). 这个标题如此吸引人，以至于不少于50篇后续论文的标题中都包含了“all you need”！
2.  J. Howard and S. Ruder, “Universal Language Model Fine-Tuning for Text Classification”, (2018).
3.  A. Radford et al., “Improving Language Understanding by Generative Pre-Training”, (2018).
4.  J. Devlin et al., “BERT: Pre-Training of Deep Bidirectional Transformers for Language Understanding”, (2018).
5.  I. Sutskever, O. Vinyals, and Q.V. Le, “Sequence to Sequence Learning with Neural Networks”, (2014).
6.  D. Bahdanau, K. Cho, and Y. Bengio, “Neural Machine Translation by Jointly Learning to Align and Translate”, (2014).
7.  权重是神经网络的可学习参数。
8.  A. Radford, R. Jozefowicz, and I. Sutskever, “Learning to Generate Reviews and Discovering Sentiment”, (2017).
9.  当时的一项相关工作是ELMo（来自语言模型的嵌入），它展示了如何通过预训练LSTM为下游任务生成高质量的词嵌入。
10. 这对于英语比世界上大多数语言更为真实，因为在这些语言中获取大量数字化文本语料库可能很困难。寻找弥合这一差距的方法是NLP研究和行动主义的一个活跃领域。
11. Y. Zhu et al., “Aligning Books and Movies: Towards Story-Like Visual Explanations by Watching Movies and Reading Books”, (2015).
12. Rust是一种高性能编程语言。

# 第2章 文本分类

文本分类是自然语言处理中最常见的任务之一；它可用于广泛的应用场景，例如将客户反馈标记为不同类别，或根据语言类型分配支持工单。很可能你的电子邮件程序的垃圾邮件过滤器正在使用文本分类来保护你的收件箱免受大量无用垃圾邮件的侵扰！

另一种常见的文本分类类型是情感分析，正如我们在第1章中看到的，它旨在识别给定文本的极性。例如，像特斯拉这样的公司可能会分析如图2-1所示的推文，以确定人们是否喜欢其新款车顶。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_50_0.png)

图2-1. 分析推特内容可以从客户那里获得有用的反馈（由Aditya Veluri提供）

现在，想象你是一名数据科学家，需要构建一个系统，能够自动识别人们在推特上表达的关于你公司产品的情绪状态，如“愤怒”或“喜悦”。在本章中，我们将使用BERT的一个变体——DistilBERT来解决这个任务。¹ 这个模型的主要优势在于，它在性能上与BERT相当，但体积更小、效率更高。这使我们能够在几分钟内训练一个分类器，如果你想训练一个更大的BERT模型，只需更改预训练模型的检查点即可。*检查点*对应于加载到给定Transformer架构中的一组权重。

这也将是我们首次接触Hugging Face生态系统中的三个核心库：🤗 Datasets、🤗 Tokenizers和🤗 Transformers。如图2-2所示，这些库将使我们能够快速从原始文本到微调模型，该模型可用于对新推文进行推理。所以，本着擎天柱的精神，让我们深入进去，“变形，出发！”²

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_51_0.png)

## 数据集

为了构建我们的情绪检测器，我们将使用一篇探讨英语推特消息中情绪如何表示的文章中的优秀数据集。³ 与大多数仅涉及“正面”和“负面”极性的情感分析数据集不同，该数据集包含六种基本情绪：愤怒、厌恶、恐惧、喜悦、悲伤和惊讶。给定一条推文，我们的任务是训练一个模型，将其分类为这些情绪之一。

## 初识Hugging Face Datasets

我们将使用🤗 Datasets从Hugging Face Hub下载数据。我们可以使用list_datasets()函数查看Hub上有哪些可用数据集：

```python
from datasets import list_datasets

all_datasets = list_datasets()
print(f"There are {len(all_datasets)} datasets currently available on the Hub")
print(f"The first 10 are: {all_datasets[:10]}")
```

There are 1753 datasets currently available on the Hub
The first 10 are: ['acronym_identification', 'ade_corpus_v2', 'adversarial_qa', 'aeslc', 'afrikaans_ner_corpus', 'ag_news', 'ai2_arc', 'air_dialogue', 'ajgt_twitter_ar', 'allegro_reviews']

我们看到每个数据集都有一个名称，所以让我们用load_dataset()函数加载emotion数据集：

```python
from datasets import load_dataset

emotions = load_dataset("emotion")
```

如果我们查看emotions对象内部：

```python
emotions
```

```
DatasetDict({
    train: Dataset({
        features: ['text', 'label'],
        num_rows: 16000
    })
    validation: Dataset({
        features: ['text', 'label'],
        num_rows: 2000
    })
    test: Dataset({
        features: ['text', 'label'],
        num_rows: 2000
    })
})
```

我们看到它类似于一个Python字典，每个键对应一个不同的划分。我们可以使用常规的字典语法来访问单个划分：

```python
train_ds = emotions["train"]
train_ds
```

```
Dataset({
    features: ['text', 'label'],
    num_rows: 16000
})
```

这返回一个Dataset类的实例。Dataset对象是🤗 Datasets中的核心数据结构之一，我们将在本书的整个过程中探索它的许多特性。首先，它的行为类似于普通的Python数组或列表，因此我们可以查询其长度：

```python
len(train_ds)
```

```
16000
```

或者通过索引访问单个样本：

```python
train_ds[0]
```

```
{'label': 0, 'text': 'i didnt feel humiliated'}
```

在这里，我们看到单行表示为一个字典，其中键对应于列名：

```python
train_ds.column_names
```

```
['text', 'label']
```

值分别是推文和情绪。这反映了🤗 Datasets基于*Apache Arrow*的事实，它定义了一种类型化的列式格式，比原生Python更节省内存。我们可以通过访问Dataset对象的features属性来查看底层使用了哪些数据类型：

```python
print(train_ds.features)
```

```
{'text': Value(dtype='string', id=None), 'label': ClassLabel(num_classes=6,
names=['sadness', 'joy', 'love', 'anger', 'fear', 'surprise'], names_file=None,
id=None)}
```

在这种情况下，text列的数据类型是字符串，而label列是一个特殊的ClassLabel对象，包含有关类名及其与整数映射的信息。我们还可以通过切片访问多行：

```python
print(train_ds[:5])
```

```
{'text': ['i didnt feel humiliated', 'i can go from feeling so hopeless to so
damned hopeful just from being around someone who cares and is awake', 'im
grabbing a minute to post i feel greedy wrong', 'i am ever feeling nostalgic
about the fireplace i will know that it is still on the property', 'i am feeling
grouchy'], 'label': [0, 0, 3, 2, 3]}
```

请注意，在这种情况下，字典的值现在是列表而不是单个元素。我们也可以通过名称获取整列：

```python
print(train_ds["text"][:5])
```

```
['i didnt feel humiliated', 'i can go from feeling so hopeless to so damned hopeful just from being around someone who cares and is awake', 'im grabbing a minute to post i feel greedy wrong', 'i am ever feeling nostalgic about the fireplace i will know that it is still on the property', 'i am feeling grouchy']
```

现在我们已经了解了如何使用🤗 Datasets加载和检查数据，让我们对推文内容进行一些检查。

## 如果我的数据集不在Hub上怎么办？

本书中的大多数示例我们将使用Hugging Face Hub来下载数据集。但在许多情况下，你会发现自己处理的数据要么存储在你的笔记本电脑上，要么存储在组织中的远程服务器上。🤗 Datasets提供了几个加载脚本来处理本地和远程数据集。表2-1显示了最常见数据格式的示例。

表2-1. 如何加载各种格式的数据集

| 数据格式 | 加载脚本 | 示例 |
|---|---|---|
| CSV | csv | load_dataset("csv", data_files="my_file.csv") |
| Text | text | load_dataset("text", data_files="my_file.txt") |
| JSON | json | load_dataset("json", data_files="my_file.jsonl") |

如你所见，对于每种数据格式，我们只需将相关的加载脚本传递给load_dataset()函数，以及一个data_files参数，该参数指定一个或多个文件的路径或URL。例如，emotion数据集的源文件实际上托管在Dropbox上，因此加载数据集的另一种方法是首先下载其中一个划分：

```python
dataset_url = "https://www.dropbox.com/s/1pzkadrvffbqw6o/train.txt"
!wget {dataset_url}
```

如果你想知道为什么前面的shell命令中有一个!字符，那是因为我们正在Jupyter notebook中运行命令。如果你想在终端中下载和解压数据集，只需移除前缀即可。现在，如果我们查看train.txt文件的第一行：

```python
!head -n 1 train.txt
```

```
i didnt feel humiliated;sadness
```

我们可以看到这里没有列标题，每条推文和情绪用分号分隔。尽管如此，这与CSV文件非常相似，因此我们可以使用csv脚本在本地加载数据集，并将data_files参数指向train.txt文件：

```python
emotions_local = load_dataset("csv", data_files="train.txt", sep=";",
                           names=["text", "label"])
```

在这里，我们还指定了分隔符的类型和列的名称。更简单的方法是直接将data_files参数指向URL本身：

```python
dataset_url = "https://www.dropbox.com/s/1pzkadrvffbqw6o/train.txt?dl=1"
emotions_remote = load_dataset("csv", data_files=dataset_url, sep=";",
```

## 从数据集到数据表

虽然 🤗 Datasets 提供了大量底层功能来切分和处理我们的数据，但将 Dataset 对象转换为 Pandas DataFrame 通常更方便，这样我们就能使用高级 API 进行数据可视化。为了实现这种转换，🤗 Datasets 提供了 `set_format()` 方法，允许我们更改 Dataset 的*输出格式*。请注意，这不会改变底层的*数据格式*（即 Arrow 表），并且如果需要，你可以稍后切换到另一种格式：

```python
import pandas as pd

emotions.set_format(type="pandas")
df = emotions["train"][:]
df.head()
```

| | text | label |
|---|---|---|
| 0 | i didnt feel humiliated | 0 |
| 1 | i can go from feeling so hopeless to so damned... | 0 |
| 2 | im grabbing a minute to post i feel greedy wrong | 3 |
| 3 | i am ever feeling nostalgic about the fireplac... | 2 |
| 4 | i am feeling grouchy | 3 |

如你所见，列标题得以保留，前几行也与我们之前查看的数据一致。然而，标签是以整数形式表示的，因此让我们使用标签特征的 `int2str()` 方法，在 DataFrame 中创建一个包含相应标签名称的新列：

```python
def label_int2str(row):
    return emotions["train"].features["label"].int2str(row)

df["label_name"] = df["label"].apply(label_int2str)
df.head()
```

| | text | label | label_name |
|---|---|---|---|
| 0 | i didnt feel humiliated | 0 | sadness |
| 1 | i can go from feeling so hopeless to so damned... | 0 | sadness |
| 2 | im grabbing a minute to post i feel greedy wrong | 3 | anger |
| 3 | i am ever feeling nostalgic about the fireplac... | 2 | love |
| 4 | i am feeling grouchy | 3 | anger |

在深入构建分类器之前，让我们更仔细地看看这个数据集。正如 Andrej Karpathy 在他著名的博客文章“训练神经网络的秘诀”中指出的那样，与数据“合二为一”是训练优秀模型的关键步骤！

## 查看类别分布

在处理文本分类问题时，检查各类别样本的分布是一个好习惯。类别分布不平衡的数据集，在训练损失和评估指标方面可能需要与平衡数据集不同的处理方式。

使用 Pandas 和 Matplotlib，我们可以快速可视化类别分布，如下所示：

```python
import matplotlib.pyplot as plt

df["label_name"].value_counts(ascending=True).plot.barh()
plt.title("Frequency of Classes")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_59_0.png)

在这种情况下，我们可以看到数据集严重不平衡；joy 和 sadness 类别出现频繁，而 love 和 surprise 则稀少约 5-10 倍。处理不平衡数据有多种方法，包括：

-   随机过采样少数类。
-   随机欠采样多数类。
-   从代表性不足的类别中收集更多带标签的数据。

为了在本章中保持简单，我们将使用原始的、不平衡的类别频率。如果你想了解更多关于这些采样技术的内容，我们建议查看 [Imbalanced-learn 库](https://imbalanced-learn.org/)。只需确保不要在创建训练/测试集划分*之前*应用采样方法，否则会导致数据泄露！

现在我们已经查看了类别，让我们看看推文本身。

## 我们的推文有多长？

Transformer 模型有一个最大输入序列长度，称为*最大上下文大小*。对于使用 DistilBERT 的应用，最大上下文大小是 512 个 token，相当于几段文本。正如我们将在下一节看到的，token 是文本的原子单位；目前，我们将 token 视为单个单词。我们可以通过查看每条推文的单词数分布来粗略估计每种情绪的推文长度：

```python
df["Words Per Tweet"] = df["text"].str.split().apply(len)
df.boxplot("Words Per Tweet", by="label_name", grid=False,
           showfliers=False, color="black")
plt.suptitle("")
plt.xlabel("")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_61_0.png)

从图中我们可以看到，对于每种情绪，大多数推文长度在 15 个单词左右，最长的推文也远低于 DistilBERT 的最大上下文大小。超过模型上下文大小的文本需要被截断，如果截断的文本包含关键信息，这可能导致性能下降；在这种情况下，看起来不会成为问题。

现在让我们弄清楚如何将这些原始文本转换为适合 🤗 Transformers 的格式！同时，既然我们不再需要 DataFrame 格式，让我们也重置数据集的输出格式：

```python
emotions.reset_format()
```

## 从文本到 Token

像 DistilBERT 这样的 Transformer 模型不能接收原始字符串作为输入；相反，它们假设文本已经过*分词*和*编码*为数值向量。分词是将字符串分解为模型使用的原子单位的步骤。有几种分词策略可以采用，而将单词最优地拆分为子单元通常是从语料库中学习到的。在查看用于 DistilBERT 的分词器之前，让我们考虑两种极端情况：*字符*分词和*单词*分词。

## 字符分词

最简单的分词方案是将每个字符单独输入模型。在 Python 中，`str` 对象在底层实际上是数组，这使我们只需一行代码就能快速实现字符级分词：

```python
text = "Tokenizing text is a core task of NLP."
tokenized_text = list(text)
print(tokenized_text)
```

```
['T', 'o', 'k', 'e', 'n', 'i', 'z', 'i', 'n', 'g', ' ', 't', 'e', 'x', 't', ' ',
 'i', 's', ' ', 'a', ' ', 'c', 'o', 'r', 'e', ' ', 't', 'a', 's', 'k', ' ', 'o',
 'f', ' ', 'N', 'L', 'P', '.']
```

这是一个好的开始，但我们还没完成。我们的模型期望将每个字符转换为整数，这个过程有时称为*数值化*。一个简单的方法是为每个唯一的 token（在这种情况下是字符）分配一个唯一的整数进行编码：

```python
token2idx = {ch: idx for idx, ch in enumerate(sorted(set(tokenized_text)))}
print(token2idx)
```

```
{' ': 0, '.': 1, 'L': 2, 'N': 3, 'P': 4, 'T': 5, 'a': 6, 'c': 7, 'e': 8, 'f': 9,
 'g': 10, 'i': 11, 'k': 12, 'n': 13, 'o': 14, 'r': 15, 's': 16, 't': 17, 'x': 18,
 'z': 19}
```

这为我们提供了从词汇表中每个字符到唯一整数的映射。我们现在可以使用 `token2idx` 将分词后的文本转换为整数列表：

```python
input_ids = [token2idx[token] for token in tokenized_text]
print(input_ids)
```

```
[5, 14, 12, 8, 13, 11, 19, 11, 13, 10, 0, 17, 8, 18, 17, 0, 11, 16, 0, 6, 0, 7,
 14, 15, 8, 0, 17, 6, 16, 12, 0, 14, 9, 0, 3, 2, 4, 1]
```

每个 token 现在都映射到一个唯一的数字标识符（因此得名 `input_ids`）。最后一步是将 `input_ids` 转换为 one-hot 向量的二维张量。One-hot 向量在机器学习中常用于编码分类数据，这些数据可以是有序的或名义的。例如，假设我们想编码 *Transformers* 电视剧中角色的名字。一种方法是将每个名字映射到一个唯一的 ID，如下所示：

```python
categorical_df = pd.DataFrame(
    {"Name": ["Bumblebee", "Optimus Prime", "Megatron"], "Label ID": [0,1,2]})
categorical_df
```

| | Name | Label ID |
|---|---|---|
| 0 | Bumblebee | 0 |
| 1 | Optimus Prime | 1 |
| 2 | Megatron | 2 |

这种方法的问题在于它在名字之间创造了一种虚构的顺序关系，而神经网络*非常*擅长学习这类关系。因此，我们可以为每个类别创建一个新列，并在该类别为真时分配 1，否则分配 0。在 Pandas 中，可以使用 `get_dummies()` 函数实现如下：

```python
pd.get_dummies(categorical_df["Name"])
```

| | Bumblebee | Megatron | Optimus Prime |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 2 | 0 | 1 | 0 |

这个 DataFrame 的行就是 one-hot 向量，其中只有一个“热”条目为 1，其他位置均为 0。现在，看看我们的 `input_ids`，我们有一个类似的问题：这些元素创建了一个有序尺度。这意味着对两个 ID 进行加法或减法是没有意义的操作，因为结果是一个代表另一个随机 token 的新 ID。

另一方面，两个 one-hot 编码相加的结果很容易解释：两个“热”条目表示相应的 token 共同出现。我们可以通过将 `input_ids` 转换为张量并应用 `one_hot()` 函数在 PyTorch 中创建 one-hot 编码，如下所示：

```python
import torch
import torch.nn.functional as F

input_ids = torch.tensor(input_ids)
one_hot_encodings = F.one_hot(input_ids, num_classes=len(token2idx))
one_hot_encodings.shape
```

```
torch.Size([38, 20])
```

对于 38 个输入 token 中的每一个，我们现在都有一个 20 维的 one-hot 向量，因为我们的词汇表由 20 个唯一字符组成。

> **警告**
>
> 始终在 `one_hot()` 函数中设置 `num_classes` 很重要，否则 one-hot 向量可能最终会短于词汇表长度（并且需要手动用零填充）。在 TensorFlow 中，等效函数是 `tf.one_hot()`，其中 `depth` 参数扮演 `num_classes` 的角色。

通过检查第一个向量，我们可以验证在 `input_ids[0]` 指示的位置出现了一个 1：

```
print(f"Token: {tokenized_text[0]}")
print(f"Tensor index: {input_ids[0]}")
print(f"One-hot: {one_hot_encodings[0]}")
```

Token: T
Tensor index: 5
One-hot: tensor([0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0])

从我们的简单示例中可以看出，字符级分词忽略了文本中的任何结构，并将整个字符串视为字符流。虽然这有助于处理拼写错误和罕见词，但主要缺点是像单词这样的语言结构需要从数据中*学习*。这需要大量的计算、内存和数据。因此，字符分词在实践中很少使用。相反，在分词步骤中会保留文本的某些结构。*词分词*是实现这一目标的直接方法，因此让我们看看它是如何工作的。

## 词分词

与其将文本拆分为字符，我们可以将其拆分为单词，并将每个单词映射到一个整数。从一开始就使用单词使模型能够跳过从字符学习单词的步骤，从而降低训练过程的复杂性。

一类简单的词分词器使用空格来分词文本。我们可以通过直接对原始文本应用 Python 的 `split()` 函数来实现这一点（就像我们之前测量推文长度时所做的那样）：

```
tokenized_text = text.split()
print(tokenized_text)
```

['Tokenizing', 'text', 'is', 'a', 'core', 'task', 'of', 'NLP.']

由此，我们可以采取与字符分词器相同的步骤，将每个单词映射到一个 ID。然而，我们已经可以看到这种分词方案的一个潜在问题：标点符号没有被考虑在内，因此 `NLP.` 被视为一个单独的标记。考虑到单词可能包含词形变化、动词变位或拼写错误，词汇表的大小很容易增长到数百万！

> **注意**
一些词分词器对标点符号有额外的规则。也可以应用词干提取或词形还原，这会将单词规范化为其词干（例如，“great”、“greater”和“greatest”都变成“great”），但代价是丢失文本中的一些信息。

拥有庞大的词汇表是一个问题，因为它要求神经网络具有大量的参数。为了说明这一点，假设我们有 100 万个唯一单词，并希望在神经网络的第一层将 100 万维的输入向量压缩到 1000 维的向量。这是大多数 NLP 架构中的标准步骤，而这一层的权重矩阵将包含 100 万 × 1000 = 10 亿个权重。这已经与最大的 GPT-2 模型⁣相当，该模型总共有大约 15 亿个参数！

自然，我们希望避免如此浪费模型参数，因为模型训练成本高昂，且更大的模型更难维护。一种常见的方法是限制词汇表并丢弃罕见词，例如，只考虑语料库中最常见的 100,000 个单词。不属于词汇表的单词被归类为“未知”并映射到一个共享的 UNK 标记。这意味着我们在词分词过程中丢失了一些潜在的重要信息，因为模型对与 UNK 相关的单词一无所知。

如果能在字符分词和词分词之间找到一个折中方案，既能保留所有输入信息*又能*保留部分输入结构，那不是很好吗？确实存在这样的方案：*子词分词*。

## 子词分词

子词分词背后的基本思想是结合字符分词和词分词的优点。一方面，我们希望将罕见词拆分为更小的单元，以便模型能够处理复杂的单词和拼写错误。另一方面，我们希望将频繁出现的单词保持为独立的实体，以便将输入长度保持在可管理的范围内。子词分词（以及词分词）的主要区别特征在于，它是使用统计规则和算法的混合从预训练语料库中*学习*得到的。

NLP 中有几种常用的子词分词算法，但让我们从 WordPiece⁵ 开始，BERT 和 DistilBERT 分词器就使用了它。理解 WordPiece 工作原理最简单的方法是看它的实际应用。🤗 Transformers 提供了一个方便的 `AutoTokenizer` 类，允许你快速加载与预训练模型关联的分词器——我们只需调用它的 `from_pretrained()` 方法，并提供 Hub 上的模型 ID 或本地文件路径。让我们从加载 DistilBERT 的分词器开始：

```
from transformers import AutoTokenizer

model_ckpt = "distilbert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
```

`AutoTokenizer` 类属于更大的“auto”类集合，其工作是从检查点的名称自动检索模型的配置、预训练权重或词汇表。这允许你在模型之间快速切换，但如果你希望手动加载特定类，也可以这样做。例如，我们可以这样加载 DistilBERT 分词器：

```
from transformers import DistilBertTokenizer

distilbert_tokenizer = DistilBertTokenizer.from_pretrained(model_ckpt)
```

> **注意**

当你第一次运行 `AutoTokenizer.from_pretrained()` 方法时，你会看到一个进度条，显示预训练分词器的哪些参数是从 Hugging Face Hub 加载的。当你第二次运行代码时，它会从缓存中加载分词器，通常位于 `~/.cache/huggingface`。

让我们通过向其输入我们简单的“Tokenizing text is a core task of NLP.”示例文本来检查这个分词器的工作原理：

```
encoded_text = tokenizer(text)
print(encoded_text)

{'input_ids': [101, 19204, 6026, 3793, 2003, 1037, 4563, 4708, 1997, 17953,
2361, 1012, 102], 'attention_mask': [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]}
```

就像字符分词一样，我们可以看到单词已经被映射到 `input_ids` 字段中的唯一整数。我们将在下一节讨论 `attention_mask` 字段的作用。现在我们有了 `input_ids`，可以使用分词器的 `convert_ids_to_tokens()` 方法将它们转换回标记：

```
tokens = tokenizer.convert_ids_to_tokens(encoded_text.input_ids)
print(tokens)
```

```
['[CLS]', 'token', '##izing', 'text', 'is', 'a', 'core', 'task', 'of', 'nl',
'##p', '.', '[SEP]']
```

我们可以观察到三件事。首先，一些特殊的 `[CLS]` 和 `[SEP]` 标记被添加到了序列的开头和结尾。这些标记因模型而异，但它们的主要作用是指示序列的开始和结束。其次，标记都被转换成了小写，这是这个特定检查点的一个特征。最后，我们可以看到“tokenizing”和“NLP”被拆分成了两个标记，这是合理的，因为它们不是常见词。`##izing` 和 `##p` 中的 `##` 前缀表示前面的字符串不是空格；任何带有此前缀的标记在将标记转换回字符串时都应与前一个标记合并。`AutoTokenizer` 类有一个 `convert_tokens_to_string()` 方法正是用于此目的，因此让我们将其应用于我们的标记：

```
print(tokenizer.convert_tokens_to_string(tokens))
```

```
[CLS] tokenizing text is a core task of nlp. [SEP]
```

`AutoTokenizer` 类还有几个属性可以提供有关分词器的信息。例如，我们可以检查词汇表大小：

```
tokenizer.vocab_size
```

```
30522
```

以及相应模型的最大上下文大小：

```
tokenizer.model_max_length
```

```
512
```

另一个需要了解的有趣属性是模型在前向传播中期望的字段名称：

```
tokenizer.model_input_names
```

```
['input_ids', 'attention_mask']
```

现在我们对单个字符串的分词过程有了基本的了解，让我们看看如何对整个数据集进行分词！

> **警告**

使用预训练模型时，确保使用与模型训练时相同的分词器*真的*很重要。从模型的角度来看，更换分词器就像打乱词汇表。如果你周围的人都开始随机交换像“house”和“cat”这样的词，你也会很难理解发生了什么！

## 对整个数据集进行分词

要对整个语料库进行分词，我们将使用 `DatasetDict` 对象的 `map()` 方法。在本书中，我们将多次遇到这个方法，因为它提供了一种便捷的方式来对数据集中的每个元素应用一个处理函数。正如我们很快将看到的，`map()` 方法也可以用来创建新的行和列。

首先，我们需要一个处理函数来对我们的样本进行分词：

```python
def tokenize(batch):
    return tokenizer(batch["text"], padding=True, truncation=True)
```

这个函数将分词器应用于一批样本；`padding=True` 会用零填充样本，使其长度与批次中最长的样本一致，而 `truncation=True` 会将样本截断到模型的最大上下文长度。为了看看 `tokenize()` 的实际效果，让我们传入训练集中的两个样本：

```python
print(tokenize(emotions["train"][:2]))
```

```
{'input_ids': [[101, 1045, 2134, 2102, 2514, 26608, 102, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0

## 训练文本分类器

如第1章所述，像DistilBERT这样的模型经过预训练，可以预测文本序列中被遮蔽的词语。然而，我们不能直接将这些语言模型用于文本分类；我们需要对它们进行一些修改。为了理解需要进行哪些修改，让我们看看像DistilBERT这样的编码器模型的架构，如图2-4所示。

首先，文本被分词并表示为称为*词元编码*的独热向量。分词器词汇表的大小决定了词元编码的维度，通常包含20k到200k个独特的词元。接下来，这些词元编码被转换为*词元嵌入*，即存在于低维空间中的向量。然后，词元嵌入通过编码器块层，为每个输入词元生成一个*隐藏状态*。对于语言建模的预训练目标，⁶每个隐藏状态被输入到一个预测被遮蔽输入词元的层。对于分类任务，我们用分类层替换语言建模层。

> **注意**
> 在实践中，PyTorch跳过了为词元编码创建独热向量的步骤，因为将矩阵与独热向量相乘等同于从矩阵中选择一列。这可以通过直接从矩阵中获取词元ID对应的列来完成。我们将在第3章使用`nn.Embedding`类时看到这一点。

我们有两个选项在Twitter数据集上训练这样的模型：

- **特征提取**：我们使用隐藏状态作为特征，只在其上训练分类器，而不修改预训练模型。
- **微调**：我们端到端地训练整个模型，这也会更新预训练模型的参数。

在接下来的章节中，我们将探讨DistilBERT的这两种选项，并研究它们的权衡。

## 将Transformer用作特征提取器

将Transformer用作特征提取器相当简单。如图2-5所示，我们在训练期间冻结主体的权重，并使用隐藏状态作为分类器的特征。这种方法的优点是我们可以快速训练一个小型或浅层模型。这样的模型可以是一个神经分类层，或者一种不依赖梯度的方法，例如随机森林。如果GPU不可用，这种方法尤其方便，因为隐藏状态只需要预先计算一次。

### 使用预训练模型

我们将使用🤗 Transformers中另一个方便的自动类`AutoModel`。与`AutoTokenizer`类类似，`AutoModel`有一个`from_pretrained()`方法来加载预训练模型的权重。让我们使用这个方法加载DistilBERT检查点：

```python
from transformers import AutoModel

model_ckpt = "distilbert-base-uncased"
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model = AutoModel.from_pretrained(model_ckpt).to(device)
```

这里我们使用PyTorch检查GPU是否可用，然后将PyTorch的`nn.Module.to()`方法链接到模型加载器。这确保了如果我们有GPU，模型将在GPU上运行。如果没有，模型将在CPU上运行，这可能会慢得多。

`AutoModel`类将词元编码转换为嵌入，然后将它们通过编码器堆栈以返回隐藏状态。让我们看看如何从我们的语料库中提取这些状态。

### 框架间的互操作性

尽管本书中的代码主要用PyTorch编写，但🤗 Transformers提供了与TensorFlow和JAX的紧密互操作性。这意味着你只需要更改几行代码，就可以在你喜欢的深度学习框架中加载预训练模型！例如，我们可以使用`TFAutoModel`类在TensorFlow中加载DistilBERT，如下所示：

```python
from transformers import TFAutoModel

tf_model = TFAutoModel.from_pretrained(model_ckpt)
```

当模型仅在一个框架中发布，但你想在另一个框架中使用时，这种互操作性特别有用。例如，我们将在第4章遇到的XLM-RoBERTa模型只有PyTorch权重，所以如果你尝试像之前那样在TensorFlow中加载它：

```python
tf_xlmr = TFAutoModel.from_pretrained("xlm-roberta-base")
```

你会得到一个错误。在这些情况下，你可以向`TFAutoModel.from_pretrained()`函数指定一个`from_pt=True`参数，库将自动为你下载并转换PyTorch权重：

```python
tf_xlmr = TFAutoModel.from_pretrained("xlm-roberta-base", from_pt=True)
```

如你所见，在🤗 Transformers中切换框架非常简单！在大多数情况下，你只需在类名前添加“TF”前缀，就可以获得等效的TensorFlow 2.0类。当我们使用“pt”字符串（例如，在下一节中）时，它是PyTorch的缩写，只需将其替换为“tf”，即TensorFlow的缩写。

### 提取最后一个隐藏状态

作为热身，让我们检索单个字符串的最后一个隐藏状态。我们需要做的第一件事是编码字符串并将词元转换为PyTorch张量。这可以通过向分词器提供`return_tensors="pt"`参数来完成，如下所示：

```python
text = "this is a test"
inputs = tokenizer(text, return_tensors="pt")
print(f"Input tensor shape: {inputs['input_ids'].size()}")
```

```
Input tensor shape: torch.Size([1, 6])
```

如我们所见，生成的张量形状为`[batch_size, n_tokens]`。现在我们有了编码的张量，最后一步是将它们放在与模型相同的设备上，并传递输入，如下所示：

```python
inputs = {k:v.to(device) for k,v in inputs.items()}
with torch.no_grad():
    outputs = model(**inputs)
print(outputs)
```

```
BaseModelOutput(last_hidden_state=tensor([[[-0.1565, -0.1862,  0.0528, ...,
 -0.1188,  0.0662,  0.5470],
        [-0.3575, -0.6484, -0.0618, ..., -0.3040,  0.3508,  0.5221],
        [-0.2772, -0.4459,  0.1818, ..., -0.0948, -0.0076,  0.9958],
        [-0.2841, -0.3917,  0.3753, ..., -0.2151, -0.1173,  1.0526],
        [ 0.2661, -0.5094, -0.3180, ..., -0.4203,  0.0144, -0.2149],
        [ 0.9441,  0.0112, -0.4714, ...,  0.1439, -0.7288, -0.1619]]],
       device='cuda:0'), hidden_states=None, attentions=None)
```

这里我们使用了`torch.no_grad()`上下文管理器来禁用梯度的自动计算。这对于推理很有用，因为它减少了计算的内存占用。根据模型配置，输出可以包含多个对象，例如隐藏状态、损失或注意力，排列在类似Python中`namedtuple`的类中。在我们的示例中，模型输出是`BaseModelOutput`的一个实例，我们可以通过名称简单地访问其属性。当前模型只返回一个属性，即最后一个隐藏状态，所以让我们检查它的形状：

```python
outputs.last_hidden_state.size()
```

```
torch.Size([1, 6, 768])
```

查看隐藏状态张量，我们看到它的形状是`[batch_size, n_tokens, hidden_dim]`。换句话说，为6个输入词元中的每一个返回一个768维的向量。对于分类任务，通常的做法是只使用与`[CLS]`词元相关的隐藏状态作为输入特征。由于此词元出现在每个序列的开头，我们可以通过简单地索引`outputs.last_hidden_state`来提取它，如下所示：

```python
outputs.last_hidden_state[:,0].size()
```

```
torch.Size([1, 768])
```

现在我们知道如何获取单个字符串的最后一个隐藏状态；让我们为整个数据集做同样的事情，创建一个新的`hidden_state`列来存储所有这些向量。就像我们使用分词器一样，我们将使用`DatasetDict`的`map()`方法一次性提取所有隐藏状态。我们需要做的第一件事是将前面的步骤包装在一个处理函数中：

```python
def extract_hidden_states(batch):
    # 将模型输入放在GPU上
    inputs = {k:v.to(device) for k,v in batch.items()
              if k in tokenizer.model_input_names}
    # 提取最后一个隐藏状态
    with torch.no_grad():
        last_hidden_state = model(**inputs).last_hidden_state
    # 返回[CLS]词元的向量
    return {"hidden_state": last_hidden_state[:,0].cpu().numpy()}
```

一旦我们定义了处理函数，我们就可以在一行代码中将其应用于语料库中的所有分割：

```python
emotions_encoded = emotions.map(tokenize, batched=True, batch_size=None)
```

默认情况下，`map()`方法对语料库中的每个示例单独操作，因此设置`batched=True`将对推文进行批量编码。因为我们设置了`batch_size=None`，我们的`tokenize()`函数将作为单个批次应用于整个数据集。这确保了输入张量和注意力掩码在全局具有相同的形状，我们可以看到此操作已向数据集添加了新的`input_ids`和`attention_mask`列：

```python
print(emotions_encoded["train"].column_names)
```

```
['attention_mask', 'input_ids', 'label', 'text']
```

> **注意**
> 在后面的章节中，我们将看到如何使用*数据整理器*来动态填充每个批次中的张量。全局填充将在下一节中派上用场，我们将从整个语料库中提取特征矩阵。

这个函数与我们之前的逻辑唯一的区别在于最后一步：我们将最终的隐藏状态作为NumPy数组放回CPU。当我们使用批量输入时，`map()`方法要求处理函数返回Python或NumPy对象。
由于我们的模型期望张量作为输入，接下来需要将`input_ids`和`attention_mask`列转换为"torch"格式，如下所示：

```
emotions_encoded.set_format("torch",
                       columns=["input_ids", "attention_mask", "label"])
```

然后我们可以一次性提取所有数据分割中的隐藏状态：

```
emotions_hidden = emotions_encoded.map(extract_hidden_states, batched=True)
```

注意，这次我们没有设置`batch_size=None`，这意味着使用了默认的`batch_size=1000`。正如预期的那样，应用`extract_hidden_states()`函数后，我们的数据集新增了一个`hidden_state`列：

```
emotions_hidden["train"].column_names
```

```
['attention_mask', 'hidden_state', 'input_ids', 'label', 'text']
```

现在我们已经获得了与每条推文相关的隐藏状态，下一步是在这些状态上训练一个分类器。为此，我们需要一个特征矩阵——让我们来看看。

## 创建特征矩阵

预处理后的数据集现在包含了训练分类器所需的所有信息。我们将使用隐藏状态作为输入特征，标签作为目标。我们可以轻松地在广为人知的Scikit-learn格式中创建相应的数组，如下所示：

```
import numpy as np

X_train = np.array(emotions_hidden["train"]["hidden_state"])
X_valid = np.array(emotions_hidden["validation"]["hidden_state"])
y_train = np.array(emotions_hidden["train"]["label"])
y_valid = np.array(emotions_hidden["validation"]["label"])
X_train.shape, X_valid.shape
```

```
((16000, 768), (2000, 768))
```

在我们基于隐藏状态训练模型之前，最好进行一次快速检查，以确保它们提供了对我们想要分类的情感的有用表示。在下一节中，我们将看到如何通过可视化特征来快速实现这一点。

## 可视化训练集

由于可视化768维的隐藏状态至少可以说是棘手的，我们将使用强大的UMAP算法将向量投影到二维空间。由于UMAP在特征被缩放到[0,1]区间时效果最佳，我们将首先应用MinMaxScaler，然后使用umap-learn库中的UMAP实现来降维隐藏状态：

```
from umap import UMAP
from sklearn.preprocessing import MinMaxScaler

### 将特征缩放到[0,1]范围
X_scaled = MinMaxScaler().fit_transform(X_train)
### 初始化并拟合UMAP
mapper = UMAP(n_components=2, metric="cosine").fit(X_scaled)
### 创建二维嵌入的DataFrame
df_emb = pd.DataFrame(mapper.embedding_, columns=["X", "Y"])
df_emb["label"] = y_train
df_emb.head()
```

| | X | Y | label |
|---|---|---|---|
| 0 | 4.358075 | 6.140816 | 0 |
| 1 | -3.134567 | 5.329446 | 0 |
| 2 | 5.152230 | 2.732643 | 3 |
| 3 | -2.519018 | 3.067250 | 2 |
| 4 | -3.364520 | 3.356613 | 3 |

结果是一个具有相同训练样本数量的数组，但只有2个特征，而不是我们开始时的768个！让我们进一步研究压缩后的数据，并分别绘制每个类别的点密度图：

```
fig, axes = plt.subplots(2, 3, figsize=(7,5))
axes = axes.flatten()
cmaps = ["Greys", "Blues", "Oranges", "Reds", "Purples", "Greens"]
labels = emotions["train"].features["label"].names

for i, (label, cmap) in enumerate(zip(labels, cmaps)):
    df_emb_sub = df_emb.query(f"label == {i}")
    axes[i].hexbin(df_emb_sub["X"], df_emb_sub["Y"], cmap=cmap,
                   gridsize=20, linewidths=(0,))
    axes[i].set_title(label)
    axes[i].set_xticks([]), axes[i].set_yticks([])

plt.tight_layout()
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_80_0.png)

> **注意**

这些只是投影到低维空间的结果。仅仅因为某些类别重叠，并不意味着它们在原始空间中不可分。相反，如果它们在投影空间中可分，那么在原始空间中也将是可分的。

从这个图中我们可以看到一些清晰的模式：负面情绪如悲伤、愤怒和恐惧都占据着相似的区域，分布略有不同。另一方面，快乐和爱与负面情绪明显分离，也共享一个相似的空间。最后，惊讶则分散在各处。尽管我们可能希望看到一些分离，但这并不能保证，因为模型并没有被训练来区分这些情绪。它只是通过猜测文本中的掩码词来隐式地学习它们。

现在我们已经对数据集的特征有了一些了解，让我们最终在上面训练一个模型吧！

## 训练一个简单的分类器

我们已经看到，不同情绪之间的隐藏状态有些不同，尽管对于其中几种情绪来说没有明显的边界。让我们使用这些隐藏状态，用Scikit-learn训练一个逻辑回归模型。训练这样一个简单的模型很快，而且不需要GPU：

```
from sklearn.linear_model import LogisticRegression

### 我们增加`max_iter`以保证收敛
lr_clf = LogisticRegression(max_iter=3000)
```

```
lr_clf.fit(X_train, y_train)
lr_clf.score(X_valid, y_valid)
```

0.633

看准确率，我们的模型似乎只比随机猜测好一点——但由于我们处理的是一个不平衡的多类数据集，它实际上要好得多。我们可以通过与一个简单的基线进行比较来检查我们的模型是否足够好。在Scikit-learn中有一个DummyClassifier，可以用来构建一个使用简单启发式方法的分类器，例如总是选择多数类或总是随机选择一个类。在这种情况下，表现最好的启发式方法是总是选择最频繁的类别，这大约能产生35%的准确率：

```
from sklearn.dummy import DummyClassifier

dummy_clf = DummyClassifier(strategy="most_frequent")
dummy_clf.fit(X_train, y_train)
dummy_clf.score(X_valid, y_valid)
```

0.352

因此，我们使用DistilBERT嵌入的简单分类器明显优于我们的基线。我们可以通过查看分类器的混淆矩阵来进一步研究模型的性能，混淆矩阵告诉我们真实标签和预测标签之间的关系：

```
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix

def plot_confusion_matrix(y_preds, y_true, labels):
    cm = confusion_matrix(y_true, y_preds, normalize="true")
    fig, ax = plt.subplots(figsize=(6, 6))
    disp = ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=labels)
    disp.plot(cmap="Blues", values_format=".2f", ax=ax, colorbar=False)
    plt.title("归一化混淆矩阵")
    plt.show()

y_preds = lr_clf.predict(X_valid)
plot_confusion_matrix(y_preds, y_valid, labels)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_82_0.png)

我们可以看到，愤怒和恐惧最常与悲伤混淆，这与我们在可视化嵌入时观察到的结果一致。此外，爱和惊讶也经常被误认为是快乐。

在下一节中，我们将探索微调方法，这种方法能带来更好的分类性能。然而，重要的是要注意，这样做需要更多的计算资源，例如GPU，而这些资源在您的组织中可能不可用。在这种情况下，基于特征的方法可以作为传统机器学习和深度学习之间的一个良好折中方案。

## 微调Transformer

现在让我们探索端到端微调Transformer需要什么。在微调方法中，我们不使用隐藏状态作为固定特征，而是如图2-6所示训练它们。这要求分类头是可微的，这就是为什么这种方法通常使用神经网络进行分类。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_83_0.png)

训练作为分类模型输入的隐藏状态将帮助我们避免处理可能不适合分类任务的数据的问题。相反，初始隐藏状态在训练过程中会进行调整，以减少模型损失，从而提高其性能。

我们将使用🤗 Transformers中的Trainer API来简化训练循环。让我们看看设置它所需的要素！

## 加载预训练模型

我们需要的第一件事是一个预训练的DistilBERT模型，就像我们在基于特征的方法中使用的那个一样。唯一的轻微修改是，我们使用AutoModelForSequenceClassification模型而不是AutoModel。区别在于，AutoModelForSequenceClassification模型在预训练模型输出之上有一个分类头，可以很容易地与基础模型一起训练。我们只需要指定模型需要预测多少个标签（在我们的案例中是六个），因为这决定了分类头的输出数量：

```
from transformers import AutoModelForSequenceClassification

num_labels = 6
model = (AutoModelForSequenceClassification
```

## 定义性能指标

为了在训练期间监控指标，我们需要为Trainer定义一个`compute_metrics()`函数。该函数接收一个`EvalPrediction`对象（这是一个包含`predictions`和`label_ids`属性的命名元组），并需要返回一个将每个指标名称映射到其值的字典。对于我们的应用，我们将计算模型的F1分数和准确率，如下所示：

```python
from sklearn.metrics import accuracy_score, f1_score

def compute_metrics(pred):
    labels = pred.label_ids
    preds = pred.predictions.argmax(-1)
    f1 = f1_score(labels, preds, average="weighted")
    acc = accuracy_score(labels, preds)
    return {"accuracy": acc, "f1": f1}
```

数据集和指标准备就绪后，在定义Trainer类之前，我们只需处理最后两件事：

- 1. 登录我们在Hugging Face Hub上的账户。这将允许我们将微调后的模型推送到Hub上的账户，并与社区分享。
- 2. 定义训练运行的所有超参数。

我们将在下一节中处理这些步骤。

## 训练模型

如果你在Jupyter notebook中运行此代码，可以使用以下辅助函数登录Hub：

```python
from huggingface_hub import notebook_login

notebook_login()
```

这将显示一个小部件，你可以在其中输入用户名和密码，或具有写权限的访问令牌。你可以在Hub文档中找到有关如何创建访问令牌的详细信息。如果你在终端中工作，可以通过运行以下命令登录：

```bash
$ huggingface-cli login
```

要定义训练参数，我们使用`TrainingArguments`类。该类存储大量信息，并让你对训练和评估进行细粒度控制。需要指定的最重要的参数是`output_dir`，这是存储所有训练产物的地方。以下是`TrainingArguments`的一个完整示例：

```python
from transformers import Trainer, TrainingArguments

batch_size = 64
logging_steps = len(emotions_encoded["train"]) // batch_size
model_name = f"{model_ckpt}-finetuned-emotion"
training_args = TrainingArguments(output_dir=model_name,
                                  num_train_epochs=2,
                                  learning_rate=2e-5,
                                  per_device_train_batch_size=batch_size,
                                  per_device_eval_batch_size=batch_size,
                                  weight_decay=0.01,
                                  evaluation_strategy="epoch",
                                  disable_tqdm=False,
                                  logging_steps=logging_steps,
                                  push_to_hub=True,
                                  log_level="error")
```

这里我们还设置了批大小、学习率和训练轮数，并指定在训练结束时加载最佳模型。有了这最后的要素，我们就可以用Trainer实例化并微调我们的模型：

```python
from transformers import Trainer

trainer = Trainer(model=model, args=training_args,
                  compute_metrics=compute_metrics,
                  train_dataset=emotions_encoded["train"],
                  eval_dataset=emotions_encoded["validation"],
                  tokenizer=tokenizer)
trainer.train();
```

| Epoch | Training Loss | Validation Loss | Accuracy | F1 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 0.840900 | 0.327445 | 0.896500 | 0.892285 |
| 2 | 0.255000 | 0.220472 | 0.922500 | 0.922550 |

查看日志，我们可以看到我们的模型在验证集上的$F_1$分数约为92%——这比基于特征的方法有了显著的提升！

我们可以通过计算混淆矩阵来更详细地查看训练指标。为了可视化混淆矩阵，我们首先需要获取验证集上的预测结果。Trainer类的`predict()`方法返回几个可用于评估的有用对象：

```python
preds_output = trainer.predict(emotions_encoded["validation"])
```

`predict()`方法的输出是一个`PredictionOutput`对象，其中包含预测和`label_ids`的数组，以及我们传递给Trainer的指标。例如，可以按如下方式访问验证集上的指标：

```python
preds_output.metrics
```

```python
{'test_loss': 0.22047173976898193,
'test_accuracy': 0.9225,
'test_f1': 0.9225500751072866,
'test_runtime': 1.6357,
'test_samples_per_second': 1222.725,
'test_steps_per_second': 19.564}
```

它还包含每个类别的原始预测。我们可以使用`np.argmax()`贪心地解码预测。这会产生预测标签，其格式与基于特征方法中Scikit-learn模型返回的标签相同：

```python
y_preds = np.argmax(preds_output.predictions, axis=1)
```

有了预测结果，我们可以再次绘制混淆矩阵：

```python
plot_confusion_matrix(y_preds, y_valid, labels)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_86_0.png)

这更接近理想的对角线混淆矩阵。“爱”类别仍然经常与“喜悦”混淆，这似乎很自然。“惊讶”也经常被误认为“喜悦”，或与“恐惧”混淆。总体而言，模型的性能看起来相当不错，但在我们结束之前，让我们更深入地研究一下模型可能犯的错误类型。

## 使用KERAS进行微调

如果你使用TensorFlow，也可以使用Keras API来微调你的模型。与PyTorch API的主要区别在于没有Trainer类，因为Keras模型已经提供了内置的`fit()`方法。为了了解这是如何工作的，让我们首先将DistilBERT作为TensorFlow模型加载：

```python
from transformers import TFAutoModelForSequenceClassification

tf_model = (TFAutoModelForSequenceClassification
            .from_pretrained(model_ckpt, num_labels=num_labels))
```

接下来，我们将数据集转换为`tf.data.Dataset`格式。因为我们已经对分词后的输入进行了填充，所以可以通过对`emotions_encoded`应用`to_tf_dataset()`方法轻松完成此转换：

```python
### 要转换为TensorFlow张量的列名
tokenizer_columns = tokenizer.model_input_names

tf_train_dataset = emotions_encoded["train"].to_tf_dataset(
    columns=tokenizer_columns, label_cols=["label"], shuffle=True,
    batch_size=batch_size)
tf_eval_dataset = emotions_encoded["validation"].to_tf_dataset(
    columns=tokenizer_columns, label_cols=["label"], shuffle=False,
    batch_size=batch_size)
```

这里我们还打乱了训练集，并为其和验证集定义了批大小。最后要做的是编译和训练模型：

```python
import tensorflow as tf

tf_model.compile(
    optimizer=tf.keras.optimizers.Adam(learning_rate=5e-5),
    loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
    metrics=tf.metrics.SparseCategoricalAccuracy())

tf_model.fit(tf_train_dataset, validation_data=tf_eval_dataset, epochs=2)
```

### 错误分析

在继续之前，我们应该进一步研究模型的预测。一种简单但强大的技术是按模型损失对验证样本进行排序。当我们传递标签时，损失会在前向传播过程中自动计算并返回。这是一个返回损失和预测标签的函数：

```python
from torch.nn.functional import cross_entropy

def forward_pass_with_label(batch):
    # 将所有输入张量放在与模型相同的设备上
    inputs = {k:v.to(device) for k,v in batch.items()
              if k in tokenizer.model_input_names}

    with torch.no_grad():
        output = model(**inputs)
        pred_label = torch.argmax(output.logits, axis=-1)
        loss = cross_entropy(output.logits, batch["label"].to(device),
                            reduction="none")
    # 将输出放在CPU上以与其他数据集列兼容
    return {"loss": loss.cpu().numpy(),
            "predicted_label": pred_label.cpu().numpy()}
```

再次使用`map()`方法，我们可以应用此函数来获取所有样本的损失：

```python
### 将我们的数据集转换回PyTorch张量
emotions_encoded.set_format("torch",
                           columns=["input_ids", "attention_mask", "label"])
### 计算损失值
emotions_encoded["validation"] = emotions_encoded["validation"].map(
    forward_pass_with_label, batched=True, batch_size=16)
```

最后，我们创建一个包含文本、损失和预测/真实标签的DataFrame：

```python
emotions_encoded.set_format("pandas")
cols = ["text", "label", "predicted_label", "loss"]
df_test = emotions_encoded["validation"][:][cols]
df_test["label"] = df_test["label"].apply(label_int2str)
df_test["predicted_label"] = (df_test["predicted_label"]
                              .apply(label_int2str))
```

我们现在可以轻松地按升序或降序对`emotions_encoded`按损失进行排序。此练习的目标是检测以下情况之一：

## 错误的标签

任何为数据添加标签的过程都可能存在缺陷。标注者可能会犯错或意见不一，而从其他特征推断出的标签也可能是错误的。如果自动标注数据很容易，那么我们就不需要模型来做了。因此，存在一些错误标注的示例是正常的。通过这种方法，我们可以快速找到并纠正它们。

## 数据集的特性

现实世界中的数据集总是有些杂乱。在处理文本时，输入中的特殊字符或字符串可能会对模型的预测产生很大影响。检查模型预测最弱的样本有助于识别此类特征，清理数据或注入类似样本可以使模型更加稳健。

让我们首先看看损失最高的数据样本：

```
df_test.sort_values("loss", ascending=False).head(10)
```

| text | label | predicted_label | loss |
| :--- | :--- | :--- | :--- |
| i feel that he was being overshadowed by the supporting characters | love | sadness | 5.704531 |
| i called myself pro life and voted for perry without knowing this information i would feel betrayed but moreover i would feel that i had betrayed god by supporting a man who mandated a barely year old vaccine for little girls putting them in danger to financially support people close to him | joy | sadness | 5.484461 |
| i guess i feel betrayed because i admired him so much and for someone to do this to his wife and kids just goes beyond the pale | joy | sadness | 5.434768 |
| i feel badly about reneging on my commitment to bring donuts to the faithful at holy family catholic church in columbus ohio | love | sadness | 5.257482 |
| i as representative of everything thats wrong with corporate america and feel that sending him to washington is a ludicrous idea | surprise | sadness | 4.827708 |
| i guess this is a memoir so it feels like that should be fine too except i dont know something about such a deep amount of self absorption made me feel uncomfortable | joy | fear | 4.713047 |
| i am going to several holiday parties and i can t wait to feel super awkward i am going to several holiday parties and i can t wait to feel super awkward a href http badplaydate | joy | sadness | 4.704955 |
| i felt ashamed of these feelings and was scared because i knew that something wrong with me and thought i might be gay | fear | sadness | 4.656096 |
| i guess we would naturally feel a sense of loneliness even the people who said unkind things to you might be missed | anger | sadness | 4.593202 |
| im lazy my characters fall into categories of smug and or blas people and their foils people who feel inconvenienced by smug and or blas people | joy | fear | 4.311287 |

我们可以清楚地看到，模型错误地预测了一些标签。另一方面，似乎有不少样本没有明确的类别，这些样本可能被错误标注，或者需要一个新的类别。特别是，joy（喜悦）似乎被多次错误标注。利用这些信息，我们可以优化数据集，这通常能带来与使用更多数据或更大模型相当（甚至更大）的性能提升！

在查看损失最低的样本时，我们观察到模型在预测 sadness（悲伤）类似乎最为自信。深度学习模型非常擅长寻找并利用捷径来得出预测。因此，也值得花时间研究模型最有信心的样本，以确保模型没有不当利用文本的某些特征。所以，让我们也看看损失最小的预测：

```
df_test.sort_values("loss", ascending=True).head(10)
```

| text | label | predicted_label | loss |
| :--- | :--- | :--- | :--- |
| i feel try to tell me im ungrateful tell me im basically the worst daughter sister in the world | sadness | sadness | 0.017331 |
| im kinda relieve but at the same time i feel disheartened | sadness | sadness | 0.017392 |
| i and feel quite ungrateful for it but i m looking forward to summer and warmth and light nights | sadness | sadness | 0.017400 |
| i remember feeling disheartened one day when we were studying a poem really dissecting it verse by verse stanza by stanza | sadness | sadness | 0.017461 |
| i feel like an ungrateful asshole | sadness | sadness | 0.017485 |
| i leave the meeting feeling more than a little disheartened | sadness | sadness | 0.017670 |
| i am feeling a little disheartened | sadness | sadness | 0.017685 |
| i feel like i deserve to be broke with how frivolous i am | sadness | sadness | 0.017888 |
| i started this blog with pure intentions i must confess to starting to feel a little disheartened lately by the knowledge that there doesnt seem to be anybody reading it | sadness | sadness | 0.017899 |
| i feel so ungrateful to be wishing this pregnancy over now | sadness | sadness | 0.017913 |

我们现在知道，joy（喜悦）有时被错误标注，并且模型在预测 sadness（悲伤）标签时最为自信。利用这些信息，我们可以对数据集进行针对性的改进，并密切关注模型似乎非常自信的那个类别。

在部署训练好的模型之前的最后一步是将其保存以备后续使用。🤗 Transformers 允许我们通过几个步骤完成此操作，我们将在下一节中向您展示。

## 保存和共享模型

NLP 社区通过共享预训练和微调模型受益匪浅，每个人都可以通过 Hugging Face Hub 与他人共享他们的模型。任何社区生成的模型都可以从 Hub 下载，就像我们下载 DistilBERT 模型一样。使用 Trainer API，保存和共享模型非常简单：

```
trainer.push_to_hub(commit_message="Training completed!")
```

我们也可以使用微调后的模型对新的推文进行预测。由于我们已经将模型推送到 Hub，我们现在可以像在

### 第 1 章中那样使用 pipeline() 函数。首先，让我们加载 pipeline：

```
from transformers import pipeline

### Change `transformersbook` to your Hub username
model_id = "transformersbook/distilbert-base-uncased-finetuned-emotion"
classifier = pipeline("text-classification", model=model_id)
```

然后让我们用一条示例推文测试 pipeline：

```
custom_tweet = "I saw a movie today and it was really good."
preds = classifier(custom_tweet, return_all_scores=True)
```

最后，我们可以用条形图绘制每个类别的概率。显然，模型估计最可能的类别是 joy（喜悦），考虑到这条推文，这似乎是合理的：

```
preds_df = pd.DataFrame(preds[0])
plt.bar(labels, 100 * preds_df["score"], color='C0')
plt.title(f"'{custom_tweet}'")
plt.ylabel("Class probability (%)")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_91_0.png)

## 结论

恭喜，你现在知道如何训练一个 Transformer 模型来对推文中的情感进行分类了！我们已经看到了基于特征和微调的两种互补方法，并研究了它们的优缺点。

然而，这只是使用 Transformer 模型构建实际应用的第一步，我们还有很长的路要走。以下是您在 NLP 旅程中可能遇到的一些挑战：

*我的老板昨天就要我的模型上线！*

在大多数应用中，您的模型不会只是放在某处积灰——您希望确保它正在提供预测！当模型被推送到 Hub 时，会自动创建一个推理端点，可以通过 HTTP 请求调用。如果您想了解更多，我们建议查看 [Inference API 文档](https://huggingface.co/docs/api-inference/)。

*我的用户想要更快的预测！*

我们已经看到了解决这个问题的一种方法：使用 DistilBERT。在[第 8 章](https://huggingface.co/course/chapter8)中，我们将深入探讨知识蒸馏（DistilBERT 的创建过程），以及其他加速 Transformer 模型的技巧。

*你的模型也能做 X 吗？*

正如我们在本章中提到的，Transformer 极其通用。在本书的其余部分，我们将探索一系列任务，如问答和命名实体识别，所有这些都使用相同的基本架构。

*我的文本都不是英文的！*

事实证明，Transformer 也有多语言版本，我们将在[第 4 章](https://huggingface.co/course/chapter4)中使用它们来同时处理多种语言。

*我没有任何标签！*

如果可用的标注数据非常少，微调可能不是一个选择。在[第 9 章](https://huggingface.co/course/chapter9)中，我们将探讨一些处理这种情况的技术。

现在我们已经了解了训练和共享 Transformer 所涉及的内容，在下一章中，我们将探索从头开始实现我们自己的 Transformer 模型。

> 1 V. Sanh et al., “DistilBERT, a Distilled Version of BERT: Smaller, Faster, Cheaper and Lighter”, (2019).
2 擎天柱（Optimus Prime）是流行儿童（以及童心未泯者！）变形金刚系列中一个机器人种族的领袖。

# 第三章 Transformer 架构剖析

在第二章中，我们了解了微调和评估 Transformer 模型所需的知识。现在，让我们深入探究其内部工作原理。本章将探索 Transformer 模型的主要构建模块，以及如何使用 PyTorch 实现它们。我们还将提供如何在 TensorFlow 中实现相同功能的指导。我们将首先聚焦于构建注意力机制，然后逐步添加使 Transformer 编码器工作所需的各个组件。我们还将简要探讨编码器和解码器模块之间的架构差异。学完本章后，你将能够自己实现一个简单的 Transformer 模型！

虽然深入理解 Transformer 架构对于使用 🤗 Transformers 库和针对你的用例微调模型通常并非必需，但它有助于理解 Transformer 的局限性，并在新领域中应用它们。

本章还介绍了 Transformer 的分类体系，以帮助你理解近年来涌现的各种模型。在深入代码之前，让我们先概览一下开启 Transformer 革命的原始架构。

## Transformer 架构

正如我们在第一章中看到的，原始的 Transformer 基于*编码器-解码器*架构，该架构广泛应用于机器翻译等任务，即将一个词序列从一种语言翻译成另一种语言。该架构由两个组件组成：

*编码器*

将输入的 token 序列转换为嵌入向量序列，通常称为*隐藏状态*或*上下文*

*解码器*

利用编码器的隐藏状态，逐个 token 迭代地生成输出 token 序列

如图 3-1 所示，编码器和解码器本身由多个构建模块组成。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_95_0.png)

我们稍后将详细研究每个组件，但从图 3-1 中我们已经可以看出一些体现 Transformer 架构特点的东西：

- 输入文本经过分词，并使用我们在第二章中介绍的技术转换为 *token 嵌入*。由于注意力机制并不知道 token 的相对位置，我们需要一种方法将关于 token 位置的信息注入到输入中，以建模文本的序列特性。因此，token 嵌入与包含每个 token 位置信息的*位置嵌入*相结合。
- 编码器由一堆*编码器层*或“块”组成，类似于计算机视觉中堆叠卷积层。解码器也是如此，它有自己的*解码器层*堆栈。
- 编码器的输出被送入每个解码器层，然后解码器为序列中最可能的下一个 token 生成预测。该步骤的输出随后被反馈回解码器以生成下一个 token，如此循环，直到达到特殊的序列结束（EOS）token。在图 3-1 的示例中，假设解码器已经预测了“Die”和“Zeit”。现在它将这两个词以及所有编码器的输出作为输入，来预测下一个 token “fliegt”。在下一步中，解码器将“fliegt”作为额外的输入。我们重复这个过程，直到解码器预测出 EOS token 或达到最大长度。

Transformer 架构最初是为机器翻译等序列到序列任务设计的，但编码器和解码器模块很快就被改造为独立的模型。尽管有数百种不同的 Transformer 模型，但大多数属于以下三种类型之一：

### 仅编码器

这些模型将输入的文本序列转换为丰富的数值表示，非常适合文本分类或命名实体识别等任务。BERT 及其变体，如 RoBERTa 和 DistilBERT，属于这类架构。在这种架构中，为给定 token 计算的表示既依赖于左侧（token 之前）上下文，也依赖于右侧（token 之后）上下文。这通常被称为*双向注意力*。

### 仅解码器

给定一个文本提示，如“Thanks for lunch, I had a…”，这些模型将通过迭代预测最可能的下一个词来自动补全序列。GPT 模型家族属于这类。在这种架构中，为给定 token 计算的表示仅依赖于左侧上下文。这通常被称为*因果*或*自回归注意力*。

### 编码器-解码器

用于建模从一个文本序列到另一个文本序列的复杂映射；它们适用于机器翻译和摘要任务。除了我们看到的结合了编码器和解码器的 Transformer 架构外，BART 和 T5 模型也属于这一类。

> **注意**

实际上，仅解码器与仅编码器架构的应用之间的区别有点模糊。例如，像 GPT 家族中的模型这样的仅解码器模型，可以被引导用于传统上被认为是序列到序列任务的翻译任务。同样，像 BERT 这样的仅编码器模型也可以应用于通常与编码器-解码器或仅解码器模型相关的摘要任务。¹

现在你已经对 Transformer 架构有了高层次的理解，让我们更仔细地看看编码器的内部工作原理。

### 编码器

正如我们之前看到的，Transformer 的编码器由许多堆叠在一起的编码器层组成。如图 3-2 所示，每个编码器层接收一个嵌入序列，并将其通过以下子层：

- 一个多头自注意力层
- 一个应用于每个输入嵌入的全连接前馈层

每个编码器层的输出嵌入与输入具有相同的大小，我们很快会看到编码器堆栈的主要作用是“更新”输入嵌入，以产生编码了序列中某些上下文信息的表示。例如，如果“keynote”或“phone”等词靠近“apple”，那么“apple”这个词将被更新得更“像公司”而更不像“水果”。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_99_0.png)

每个子层还使用了跳跃连接和层归一化，这是有效训练深度神经网络的标准技巧。但要真正理解 Transformer 的工作原理，我们需要更深入。让我们从最重要的构建模块开始：自注意力层。

## 自注意力

正如我们在第一章中讨论的，注意力是一种允许神经网络为序列中的每个元素分配不同权重或“注意力”的机制。对于文本序列，元素是*token 嵌入*，就像我们在第二章中遇到的那样，其中每个 token 被映射到一个固定维度的向量。例如，在 BERT 中，每个 token 被表示为一个 768 维的向量。自注意力中的“自”部分指的是这些权重是为同一组中的所有隐藏状态计算的——例如，编码器的所有隐藏状态。相比之下，与循环模型相关的注意力机制涉及计算每个编码器隐藏状态与给定解码时间步的解码器隐藏状态的相关性。

自注意力背后的主要思想是，我们不是为每个 token 使用固定的嵌入，而是可以使用整个序列来计算每个嵌入的*加权平均值*。另一种表述方式是，给定一个 token 嵌入序列 x 1 , ... , x n，自注意力产生一个新的嵌入序列 x 1 ' , ... , x n '，其中每个 x i ' 是所有 x j 的线性组合：

x i ' = Σ j=1 n w ji x j

系数 w ji 称为*注意力权重*，并经过归一化使得 Σ j w ji = 1。要理解为什么对 token 嵌入进行平均可能是个好主意，可以想想当你看到“flies”这个词时会想到什么。你可能会想到烦人的昆虫，但如果你得到更多上下文，比如“time flies like an arrow”，那么你会意识到“flies”指的是动词。同样，我们可以通过以不同的比例组合所有 token 嵌入来为“flies”创建一个包含此上下文的表示，也许是对“time”和“arrow”的 token 嵌入分配更大的权重 w ji。以这种方式生成的嵌入称为*上下文化嵌入*，它早于 Transformer 的发明，在 ELMo 等语言模型中就已出现。² 该过程的示意图如下

3 E. Saravia 等人，“CARER: Contextualized Affect Representations for Emotion Recognition”，*Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing*（2018年10-11月）：3687–3697，http://dx.doi.org/10.18653/v1/D18-1404。

4 GPT-2 是 GPT 的后继者，它以其生成逼真文本的惊人能力吸引了公众的注意。我们将在第六章详细探讨 GPT-2。

5 M. Schuster 和 K. Nakajima，“Japanese and Korean Voice Search”，*2012 IEEE International Conference on Acoustics, Speech and Signal Processing*（2012）：5149–5152，https://doi.org/10.1109/ICASSP.2012.6289079。

6 在 DistilBERT 的情况下，它是在猜测被掩盖的 token。

7 L. McInnes, J. Healy, 和 J. Melville，“UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction”，（2018）。

## 缩放点积注意力

实现自注意力层有多种方式，但最常见的是*缩放点积注意力*，它源自介绍Transformer架构的论文。³ 实现该机制需要四个主要步骤：

1.  将每个词元嵌入投影为三个向量，分别称为*查询*、*键*和*值*。
2.  计算注意力分数。我们使用*相似度函数*来确定查询向量和键向量之间的相关程度。顾名思义，缩放点积注意力的相似度函数就是点积，通过嵌入的矩阵乘法高效计算。相似的查询和键会产生较大的点积，而关联性不强的则点积很小甚至为零。此步骤的输出称为*注意力分数*，对于一个包含*n*个输入词元的序列，会有一个对应的 n × n 注意力分数矩阵。
3.  计算注意力权重。点积通常会产生任意大的数值，这可能会使训练过程不稳定。为了解决这个问题，注意力分数首先乘以一个缩放因子以归一化其方差，然后通过softmax进行归一化，确保所有列值之和为1。得到的 *n × n* 矩阵现在包含了所有的注意力权重 w ji。
4.  更新词元嵌入。一旦计算出注意力权重，我们将它们与值向量 v 1 , ... , v n 相乘，以获得更新后的嵌入表示 x i ' = Σ j w ji v j。

我们可以使用一个名为*BertViz for Jupyter*的巧妙库来可视化注意力权重的计算过程。该库提供了多个函数，可用于可视化Transformer模型中注意力的不同方面。要可视化注意力权重，我们可以使用neuron_view模块，它会追踪权重的计算过程，展示查询向量和键向量如何结合以产生最终权重。由于BertViz需要访问模型的注意力层，我们将使用BertViz中的模型类来实例化我们的BERT检查点，然后使用show()函数为特定的编码器层和注意力头生成交互式可视化。请注意，你需要点击左侧的“+”来激活注意力可视化：

```python
from transformers import AutoTokenizer
from bertviz.transformers_neuron_view import BertModel
from bertviz.neuron_view import show

model_ckpt = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = BertModel.from_pretrained(model_ckpt)
```

```python
text = "time flies like an arrow"
show(model, "bert", tokenizer, text, display_mode="light", layer=0, head=8)
```

从可视化中，我们可以看到查询向量和键向量的值表示为垂直条带，每个条带的强度对应其大小。连接线根据词元之间的注意力进行加权，我们可以看到“flies”的查询向量与“arrow”的键向量重叠最强。

### 揭秘查询、键和值

查询、键和值向量的概念初次接触时可能显得有些晦涩。它们的命名灵感来源于信息检索系统，但我们可以通过一个简单的类比来理解其含义。想象一下，你正在超市购买晚餐所需的所有食材。你有菜谱，每种所需的食材都可以看作一个查询。当你扫描货架时，你会查看标签（键），并检查它们是否与你清单上的食材匹配（相似度函数）。如果匹配，你就从货架上取下该物品（值）。

在这个类比中，每个匹配食材的标签只对应一件商品。自注意力是这个过程更抽象、更“平滑”的版本：超市里的*每个*标签都与食材匹配，匹配程度取决于每个键与查询的匹配程度。所以，如果你的清单上有一打鸡蛋，你最终可能会拿到10个鸡蛋、一个煎蛋卷和一个鸡翅。

让我们通过实现计算缩放点积注意力的操作图（如图3-4所示）来更详细地了解这个过程。

本章我们将使用PyTorch来实现Transformer架构，但TensorFlow中的步骤是类似的。我们在表3-1中提供了两个框架中最重要的函数之间的映射。

表3-1. 本章使用的PyTorch和TensorFlow (Keras)类和方法

| PyTorch | TensorFlow (Keras) | 创建/实现 |
| :--- | :--- | :--- |
| nn.Linear | keras.layers.Dense | 一个密集神经网络层 |
| nn.Module | keras.layers.Layer | 模型的构建块 |
| nn.Dropout | keras.layers.Dropout | 一个dropout层 |
| nn.LayerNorm | keras.layers.LayerNormalization | 层归一化 |
| nn.Embedding | keras.layers.Embedding | 一个嵌入层 |
| nn.GELU | keras.activations.gelu | 高斯误差线性单元激活函数 |
| nn.bmm | tf.matmul | 批矩阵乘法 |
| model.forward | model.call | 模型的前向传播 |

我们需要做的第一件事是对文本进行分词，所以让我们使用分词器来提取输入ID：

```python
inputs = tokenizer(text, return_tensors="pt", add_special_tokens=False)
inputs.input_ids
```

```
tensor([[ 2051, 10029, 2066, 2019, 8612]])
```

正如我们在第2章所看到的，句子中的每个词元都被映射到分词器词汇表中的一个唯一ID。为了简单起见，我们还通过设置add_special_tokens=False排除了[CLS]和[SEP]词元。接下来，我们需要创建一些密集嵌入。这里的*密集*意味着嵌入中的每个条目都包含一个非零值。相比之下，我们在第2章看到的独热编码是*稀疏*的，因为除一个条目外所有条目都为零。在PyTorch中，我们可以使用torch.nn.Embedding层来实现这一点，它充当每个输入ID的查找表：

```python
from torch import nn
from transformers import AutoConfig

config = AutoConfig.from_pretrained(model_ckpt)
token_emb = nn.Embedding(config.vocab_size, config.hidden_size)
token_emb
```

```
Embedding(30522, 768)
```

这里我们使用了AutoConfig类来加载与bert-base-uncased检查点关联的*config.json*文件。在🤗 Transformers中，每个检查点都分配有一个配置文件，指定了各种超参数，如vocab_size和hidden_size，在我们的示例中，这表明每个输入ID将被映射到存储在nn.Embedding中的30,522个嵌入向量之一，每个向量的大小为768。AutoConfig类还存储额外的元数据，例如标签名称，用于格式化模型的预测结果。

请注意，此时的词元嵌入与其上下文无关。这意味着同音词（拼写相同但意义不同的词），如前面例子中的“flies”，具有相同的表示。后续注意力层的作用将是混合这些词元嵌入，以消除歧义，并利用其上下文内容来丰富每个词元的表示。

现在我们有了查找表，可以通过输入ID来生成嵌入：

```python
inputs_embeds = token_emb(inputs.input_ids)
inputs_embeds.size()
```

```
torch.Size([1, 5, 768])
```

这给了我们一个形状为[batch_size, seq_len, hidden_dim]的张量，就像我们在第2章看到的那样。我们将推迟位置编码，因此下一步是创建查询、键和值向量，并使用点积作为相似度函数计算注意力分数：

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

这为批次中的每个样本创建了一个5 × 5的注意力分数矩阵。我们稍后会看到，查询、键和值向量是通过对嵌入应用独立的权重矩阵 W Q,K,V 生成的，但为了简单起见，我们暂时让它们相等。在缩放点积注意力中，点积会根据嵌入向量的大小进行缩放，这样在训练过程中就不会产生太多大数值，从而避免接下来要应用的softmax饱和。

> 注意
torch.bmm()函数执行批矩阵乘法，简化了查询和键向量形状为[batch_size, seq_len, hidden_dim]时的注意力分数计算。如果我们忽略批次维度，我们可以通过简单地将键张量转置为形状[hidden_dim, seq_len]，然后使用矩阵乘法来收集所有点积到一个[seq_len, seq_len]矩阵中，从而计算每个查询和键向量之间的点积。由于我们希望独立地对批次中的所有序列执行此操作，我们使用torch.bmm()，它接受两个批次的矩阵，并将第一个批次中的每个矩阵与第二个批次中的对应矩阵相乘。现在让我们应用softmax：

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

就是这样——我们已经完成了实现简化版自注意力的所有步骤！请注意，整个过程只是两次矩阵乘法和一个softmax，所以你可以将“自注意力”看作一种巧妙的平均形式。

让我们将这些步骤封装成一个函数，以便后续使用：

```python
def scaled_dot_product_attention(query, key, value):
    dim_k = query.size(-1)
    scores = torch.bmm(query, key.transpose(1, 2)) / sqrt(dim_k)
    weights = F.softmax(scores, dim=-1)
    return torch.bmm(weights, value)
```

我们的注意力机制在查询和键向量相等时，会为上下文中的相同单词分配非常大的分数，特别是当前单词本身：查询与自身的点积始终为1。但在实践中，一个单词的含义会更好地由上下文中的互补单词来补充，而不是由相同的单词来补充——例如，“flies”的含义通过整合“time”和“arrow”的信息来定义，比再次提及“flies”要好。我们如何促进这种行为呢？

让我们允许模型通过使用三个不同的线性投影，将初始词元向量投影到三个不同的空间中，从而为词元的查询、键和值创建一组不同的向量。

## 多头注意力

在我们的简单示例中，我们只是“原样”使用嵌入来计算注意力分数和权重，但这远非全部。在实践中，自注意力层对每个嵌入应用三个独立的线性变换，以生成查询、键和值向量。这些变换将嵌入进行投影，每个投影都拥有自己的一组可学习参数，这使得自注意力层能够专注于序列的不同语义方面。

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

这里我们初始化了三个独立的线性层，它们对嵌入向量应用矩阵乘法，生成形状为[batch_size, seq_len, head_dim]的张量，其中head_dim是我们投影到的维度数。虽然head_dim不必小于词元的嵌入维度数（embed_dim），但在实践中，它通常被选择为embed_dim的倍数，以便每个头的计算量保持恒定。例如，BERT有12个注意力头，因此每个头的维度是768 / 12 = 64。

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

请注意，来自注意力头的连接输出也会通过一个最终的线性层，以产生一个形状为[batch_size, seq_len, hidden_dim]的输出张量，该张量适用于下游的前馈网络。为了确认，让我们看看多头注意力层是否产生了我们输入的预期形状。我们在初始化MultiHeadAttention模块时，传递了我们之前从预训练BERT模型加载的配置。这确保了我们使用与BERT相同的设置：

```python
multihead_attn = MultiHeadAttention(config)
attn_output = multihead_attn(inputs_embeds)
attn_output.size()

torch.Size([1, 5, 768])
```

它工作了！为了结束关于注意力的这一节，让我们再次使用BertViz来可视化单词“flies”的两种不同用法的注意力。这里我们可以使用BertViz的head_view()函数，通过计算预训练检查点的注意力并指出句子边界的位置：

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

在这个例子中，输入由两个句子组成，[CLS]和[SEP]词元是我们在第2章中遇到的BERT分词器中的特殊词元。从可视化中我们可以看到的一点是，属于同一句子的单词之间的注意力权重最强，这表明BERT能够识别出它应该关注同一句子中的单词。然而，对于单词“flies”，我们可以看到BERT在第一个句子中识别出“arrow”是重要的，在第二个句子中识别出“fruit”和“banana”是重要的。这些注意力权重允许模型根据“flies”出现的上下文，区分其作为动词或名词的用法！

现在我们已经介绍了注意力，让我们来看看实现编码器层中缺失的部分：逐位置前馈网络。

### 前馈层

编码器和解码器中的前馈子层只是一个简单的两层全连接神经网络，但有一个特点：它不是将整个嵌入序列作为一个向量来处理，而是*独立地*处理每个嵌入。因此，这一层通常被称为*逐位置前馈层*。你可能也会看到它被称为核大小为一的一维卷积，这通常是有计算机视觉背景的人的说法（例如，OpenAI GPT代码库就使用了这种命名法）。文献中的一个经验法则是，第一层的隐藏大小是嵌入大小的四倍，并且最常使用GELU激活函数。据推测，这是大部分容量和记忆发生的地方，也是在扩展模型时最常被缩放的部分。我们可以将其作为一个简单的nn.Module实现如下：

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

请注意，像nn.Linear这样的前馈层通常应用于形状为(batch_size, input_dim)的张量，它独立地作用于批处理维度的每个元素。实际上，除了最后一个维度外，任何维度都是如此，因此当我们传递一个形状为(batch_size, seq_len, hidden_dim)的张量时，该层会独立地应用于批处理和序列中的所有词元嵌入，这正是我们想要的。让我们通过传递注意力输出来测试这一点：

feed_forward = FeedForward(config)
ff_outputs = feed_forward(attn_outputs)
ff_outputs.size()

torch.Size([1, 5, 768])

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

(torch.Size([1, 5, 768]), torch.Size([1, 5, 768]))

我们现在已经从头实现了我们的第一个Transformer编码器层！然而，我们设置编码器层的方式有一个注意事项：它们对令牌的位置完全不变。由于多头注意力层实际上是一个花哨的加权和，令牌位置的信息就丢失了。⁴

幸运的是，有一个简单的技巧可以使用位置嵌入来融入位置信息。让我们来看看。

## 位置嵌入

位置嵌入基于一个简单但非常有效的想法：用一个依赖于位置的值模式（排列在一个向量中）来增强令牌嵌入。如果这个模式对每个位置都是特征性的，那么每个堆栈中的注意力头和前馈层就可以学习将位置信息融入到它们的变换中。

有几种方法可以实现这一点，最受欢迎的方法之一是使用可学习的模式，尤其是在预训练数据集足够大的时候。这与令牌嵌入的工作方式完全相同，只是使用位置索引而不是令牌ID作为输入。通过这种方法，在预训练期间可以学习到一种高效编码令牌位置的方式。

让我们创建一个自定义的`Embeddings`模块，它将一个将`input_ids`投影到密集隐藏状态的令牌嵌入层，与一个对`position_ids`执行相同操作的位置嵌入层结合起来。生成的嵌入就是这两个嵌入的总和：

```python
class Embeddings(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.token_embeddings = nn.Embedding(config.vocab_size,
                                            config.hidden_size)
        self.position_embeddings = nn.Embedding(config.max_position_embeddings,
                                                config.hidden_size)
        self.layer_norm = nn.LayerNorm(config.hidden_size, eps=1e-12)
        self.dropout = nn.Dropout()

    def forward(self, input_ids):
        # Create position IDs for input sequence
        seq_length = input_ids.size(1)
        position_ids = torch.arange(seq_length, dtype=torch.long).unsqueeze(0)
        # Create token and position embeddings
        token_embeddings = self.token_embeddings(input_ids)
        position_embeddings = self.position_embeddings(position_ids)
        # Combine token and position embeddings
        embeddings = token_embeddings + position_embeddings
        embeddings = self.layer_norm(embeddings)
        embeddings = self.dropout(embeddings)
        return embeddings
```

```python
embedding_layer = Embeddings(config)
embedding_layer(inputs.input_ids).size()
```

torch.Size([1, 5, 768])

我们看到嵌入层现在为每个令牌创建了一个单一的、密集的嵌入。

虽然可学习的位置嵌入易于实现且广泛使用，但也有一些替代方案：

### 绝对位置表示

Transformer模型可以使用由调制的正弦和余弦信号组成的静态模式来编码令牌的位置。当没有大量数据可用时，这种方法尤其有效。

### 相对位置表示

虽然绝对位置很重要，但有人可能会争辩说，在计算嵌入时，周围的令牌是最重要的。相对位置表示遵循这一直觉，并编码令牌之间的相对位置。这不能仅仅通过在开始时引入一个新的相对嵌入层来设置，因为相对嵌入会根据我们从序列的哪个位置关注它而对每个令牌发生变化。相反，注意力机制本身被修改，加入了考虑令牌之间相对位置的额外项。像DeBERTa这样的模型就使用了这种表示。⁵

现在让我们将所有这些组合起来，构建一个完整的Transformer编码器，将嵌入与编码器层结合起来：

```python
class TransformerEncoder(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.embeddings = Embeddings(config)
        self.layers = nn.ModuleList([TransformerEncoderLayer(config)
                                     for _ in range(config.num_hidden_layers)])

    def forward(self, x):
        x = self.embeddings(x)
        for layer in self.layers:
            x = layer(x)
        return x
```

让我们检查编码器的输出形状：

```python
encoder = TransformerEncoder(config)
encoder(inputs.input_ids).size()
```

```
torch.Size([1, 5, 768])
```

我们可以看到，我们得到了批次中每个令牌的隐藏状态。这种输出格式使得架构非常灵活，我们可以轻松地将其适应各种应用，例如在掩码语言建模中预测缺失的令牌，或在问答中预测答案的起始和结束位置。在下一节中，我们将看到如何构建一个像我们在第2章中使用的分类器。

## 添加分类头

Transformer模型通常分为与任务无关的主体和与任务特定的头部。我们将在第4章中再次遇到这种模式，届时我们将探讨🤗 Transformers的设计模式。我们到目前为止构建的是主体，因此如果我们希望构建一个文本分类器，我们需要在该主体上附加一个分类头。我们有每个令牌的隐藏状态，但我们只需要进行一次预测。有几种方法可以处理这个问题。传统上，此类模型中的第一个令牌用于预测，我们可以附加一个dropout层和一个线性层来进行分类预测。以下类扩展了现有的编码器用于序列分类：

```python
class TransformerForSequenceClassification(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.encoder = TransformerEncoder(config)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)
        self.classifier = nn.Linear(config.hidden_size, config.num_labels)

    def forward(self, x):
        x = self.encoder(x)[:, 0, :] # select hidden state of [CLS] token
        x = self.dropout(x)
        x = self.classifier(x)
        return x
```

在初始化模型之前，我们需要定义我们想要预测多少个类别：

```python
config.num_labels = 3
encoder_classifier = TransformerForSequenceClassification(config)
encoder_classifier(inputs.input_ids).size()
```

```
torch.Size([1, 3])
```

这正是我们一直在寻找的。对于批次中的每个示例，我们在输出中得到每个类别的未归一化对数几率。这对应于我们在第2章中用于检测推文情感的BERT模型。
至此，我们对编码器的分析以及如何将其与特定任务的头部结合使用就告一段落了。现在，让我们将注意力（双关语！）转向解码器。

## 解码器

如图3-7所示，解码器与编码器的主要区别在于解码器有*两个*注意力子层：

- 带掩码的多头自注意力层
    确保我们在每个时间步生成的令牌仅基于过去的输出和当前正在预测的令牌。如果没有这个，解码器在训练时可能会通过简单地复制目标翻译来作弊；对输入进行掩码确保了任务不会变得平凡。

- 编码器-解码器注意力层
    对编码器堆栈的输出键和值向量执行多头注意力，其中解码器的中间表示充当查询。⁶ 这样，编码器-解码器注意力层学会了如何关联来自两个不同序列的令牌，例如两种不同的语言。解码器在每个块中都可以访问编码器的键和值。

让我们看看需要对自注意力层进行哪些修改以包含掩码，并将编码器-解码器注意力层的实现留作作业问题。带掩码自注意力的技巧是引入一个*掩码矩阵*，其下对角线为1，上方为0：

```
seq_len = inputs.input_ids.size(-1)
mask = torch.tril(torch.ones(seq_len, seq_len)).unsqueeze(0)
mask[0]

tensor([[1., 0., 0., 0., 0.],
        [1., 1., 0., 0., 0.],
        [1., 1., 1., 0., 0.],
        [1., 1., 1., 1., 0.],
        [1., 1., 1., 1., 1.]])
```

这里我们使用了PyTorch的`tril()`函数来创建下三角矩阵。一旦我们有了这个掩码矩阵，我们就可以通过使用`Tensor.masked_fill()`将所有零替换为负无穷大，来防止每个注意力头窥视未来的令牌：

```
scores.masked_fill(mask == 0, -float("inf"))
```

```
tensor([[[26.8082, -inf, -inf, -inf, -inf],
         [-0.6981, 26.9043, -inf, -inf, -inf],
         [-2.3190, 1.2928, 27.8710, -inf, -inf],
         [-0.5897, 0.3497, -0.3807, 27.5488, -inf],
         [ 0.5275, 2.0493, -0.4869, 1.6100, 29.0893]]],
       grad_fn=<MaskedFillBackward0>)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_123_0.png)

通过将上三角值设置为负无穷大，我们保证了在对分数进行softmax后，注意力权重全部为零，因为 e⁻∞ = 0（回想一下softmax计算的是归一化指数）。我们可以通过对本章前面实现的缩放点积注意力函数进行微小修改，轻松地包含这种掩码行为：

```
def scaled_dot_product_attention(query, key, value, mask=None):
    dim_k = query.size(-1)
    scores = torch.bmm(query, key.transpose(1, 2)) / sqrt(dim_k)
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float("-inf"))
    weights = F.softmax(scores, dim=-1)
    return weights.bmm(value)
```

从这里开始，构建解码器层就很简单了；我们建议读者参考Andrej Karpathy对minGPT的出色实现以获取详细信息。

我们在这里给了你很多技术信息，但现在你应该对Transformer架构的每个部分如何工作有了很好的理解。在我们继续构建比文本分类更高级的任务模型之前，让我们稍微退后一步，看看不同Transformer模型的全景以及它们之间的关系，以此来结束本章。

> ### 揭秘编码器-解码器注意力
让我们看看是否能揭开编码器-解码器注意力的神秘面纱。想象一下，你（解码器）正在教室里参加考试。你的任务是根据之前的单词（解码器输入）预测下一个单词，这听起来很简单，但极其困难（你自己试试预测本书中一段话的下一个单词）。幸运的是，你的邻居（编码器）有完整的文本。不幸的是，他们是一名外国交换生，文本是他们的母语。作为狡猾的学生，你还是想出了作弊的方法。你画了一幅小漫画来说明你已有的文本（查询），并把它交给你的邻居。他们试图找出哪段文字与该描述匹配（键），画一幅漫画描述该段文字之后的单词（值），然后传回给你。有了这个系统，你就能在考试中取得好成绩。

## 认识Transformer

正如你在本章所看到的，Transformer模型有三种主要架构：编码器、解码器和编码器-解码器。早期Transformer模型的初步成功引发了模型开发的寒武纪大爆发，研究人员在各种不同规模和性质的数据集上构建模型，使用新的预训练目标，并调整架构以进一步提高性能。尽管模型动物园仍在快速增长，但它们仍然可以分为这三类。

在本节中，我们将简要概述每个类别中最重要的Transformer模型。让我们首先看看Transformer的家谱。

## Transformer生命之树

随着时间的推移，三种主要架构中的每一种都经历了自身的演变。如图3-8所示，该图展示了一些最突出的模型及其后代。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_126_0.png)

🤗 Transformers中包含了超过50种不同的架构，这个家谱图绝没有提供所有现有模型的完整概述：它只是突出了一些架构里程碑。我们在本章已经深入介绍了原始的Transformer架构，所以让我们仔细看看一些关键的后代，从编码器分支开始。

### 编码器分支

第一个基于Transformer架构的纯编码器模型是BERT。在它发布时，它在流行的GLUE基准测试上超越了所有最先进的模型，⁷ 该基准测试衡量了跨多个不同难度任务的自然语言理解（NLU）。随后，BERT的预训练目标和架构被调整以进一步提高性能。纯编码器模型在NLU任务（如文本分类、命名实体识别和问答）的研究和工业界仍然占据主导地位。让我们简要看看BERT模型及其变体：

- BERT
    BERT通过两个目标进行预训练：预测文本中的掩码令牌，以及确定一个文本段落是否可能跟随另一个。⁸ 前者任务称为*掩码语言建模*（MLM），后者称为*下一句预测*（NSP）。

- DistilBERT
    尽管BERT效果很好，但其规模可能使其在需要低延迟的环境中部署变得棘手。通过在预训练期间使用一种称为知识蒸馏的技术，DistilBERT在使用更少40%内存和快60%的情况下，达到了BERT性能的97%。⁹ 你可以在第8章找到更多关于知识蒸馏的细节。

- RoBERTa
    BERT发布后的一项研究表明，通过修改预训练方案可以进一步提高其性能。RoBERTa训练时间更长，使用更大的批次和更多的训练数据，并且它去掉了NSP任务。¹⁰ 总的来说，与原始BERT模型相比，这些变化显著提高了其性能。

- XLM
    在跨语言语言模型（XLM）的工作中，探索了几种构建多语言模型的预训练目标，¹¹ 包括来自GPT类模型的自回归语言建模和来自BERT的MLM。此外，XLM预训练论文的作者引入了*翻译语言建模*（TLM），这是MLM扩展到多语言输入的形式。通过实验这些预训练任务，他们在多个多语言NLU基准测试以及翻译任务上取得了最先进的结果。

- XLM-RoBERTa
    在XLM和RoBERTa的工作基础上，XLM-RoBERTa或XLM-R模型通过大规模扩展训练数据，将多语言预训练更进一步。¹² 使用Common Crawl语料库，其开发者创建了一个包含2.5太字节文本的数据集；然后他们在这个数据集上使用MLM训练了一个编码器。由于该数据集只包含没有平行文本（即翻译）的数据，因此XLM的TLM目标被去掉了。这种方法在低资源语言上尤其大幅超越了XLM和多语言BERT变体。

- ALBERT
    ALBERT模型引入了三项更改以使编码器架构更高效。¹³ 首先，它将令牌嵌入维度与隐藏维度解耦，从而允许嵌入维度较小，从而节省参数，尤其是在词汇表变大时。其次，所有层共享相同的参数，这进一步减少了有效参数的数量。最后，NSP目标被替换为句子顺序预测：模型需要预测两个连续句子的顺序是否被交换，而不是预测它们是否属于一起。这些更改使得能够用更少的参数训练更大的模型，并在NLU任务上达到卓越的性能。

- ELECTRA

标准MLM预训练目标的一个局限性在于，每个训练步骤中只有被掩码的token的表示会被更新，而其他输入token则不会。为了解决这个问题，ELECTRA采用了一种双模型方法：¹⁴ 第一个模型（通常较小）的工作方式类似于标准的掩码语言模型，用于预测被掩码的token。第二个模型，称为*判别器*，则被赋予任务去预测第一个模型输出中哪些token是原始被掩码的。因此，判别器需要对每个token进行二元分类，这使得训练效率提高了30倍。对于下游任务，判别器像标准BERT模型一样进行微调。

## DeBERTa

DeBERTa模型引入了两个架构上的改变。¹⁵ 首先，每个token被表示为两个向量：一个用于内容，另一个用于相对位置。通过将token的内容与其相对位置解耦，自注意力层可以更好地建模附近token对之间的依赖关系。另一方面，一个词的绝对位置也很重要，尤其是在解码时。因此，在token解码头的softmax层之前，会添加一个绝对位置嵌入。DeBERTa是第一个（作为集成模型）在SuperGLUE基准测试¹⁶上超越人类基线的模型，该基准测试是GLUE的一个更难版本，包含多个用于衡量自然语言理解性能的子任务。

既然我们已经重点介绍了一些主要的仅编码器架构，让我们来看看仅解码器模型。

### 解码器分支

Transformer解码器模型的进展在很大程度上是由OpenAI引领的。这些模型在预测序列中的下一个词方面表现异常出色，因此主要用于文本生成任务（更多细节请参见第5章）。它们的进展得益于使用更大的数据集以及将语言模型扩展到越来越大的规模。让我们来看看这些迷人的生成模型的演变：

## GPT

GPT的引入结合了自然语言处理中的两个关键思想：¹⁷ 新颖高效的Transformer解码器架构，以及迁移学习。在这种设置下，模型通过基于前面的词预测下一个词来进行预训练。该模型在BookCorpus上进行训练，并在分类等下游任务上取得了优异的结果。

## GPT-2

受这种简单且可扩展的预训练方法成功的启发，原始模型和训练集被扩大以产生GPT-2。¹⁸ 这个模型能够生成长序列的连贯文本。由于担心可能被滥用，该模型以分阶段的方式发布，先发布较小的模型，然后才发布完整模型。

## CTRL

像GPT-2这样的模型可以继续输入序列（也称为提示）。然而，用户对生成序列的风格几乎没有控制权。条件Transformer语言（CTRL）模型通过在序列开头添加“控制token”来解决这个问题。¹⁹ 这些token允许控制生成文本的风格，从而实现多样化的生成。

## GPT-3

继将GPT扩展到GPT-2的成功之后，对不同规模语言模型行为的深入分析揭示出，存在简单的幂律来支配计算、数据集大小、模型大小和语言模型性能之间的关系。²⁰ 受这些见解的启发，GPT-2被扩大了100倍，从而产生了GPT-3，²¹ 拥有1750亿参数。除了能够生成令人印象深刻的逼真文本段落外，该模型还表现出少样本学习能力：通过提供少量新任务的示例（例如将文本翻译为代码），模型能够在新的示例上完成该任务。OpenAI没有开源这个模型，但通过OpenAI API提供了一个接口。

## GPT-Neo/GPT-J-6B

GPT-Neo和GPT-J-6B是EleutherAI训练的类GPT模型，EleutherAI是一个旨在重新创建和发布GPT-3规模模型的研究人员集体。²² 当前的模型是完整1750亿参数模型的较小变体，拥有13亿、27亿和60亿参数，与OpenAI提供的较小GPT-3模型具有竞争力。

Transformer生命之树的最后一个分支是编码器-解码器模型。让我们来看看。

### 编码器-解码器分支

尽管使用单个编码器或解码器堆栈构建模型已成为常态，但Transformer架构有几种编码器-解码器变体，在自然语言理解和自然语言生成领域都有新颖的应用：

## T5

T5模型通过将所有自然语言理解和自然语言生成任务转换为文本到文本任务来统一它们。²³ 所有任务都被构建为序列到序列任务，采用编码器-解码器架构是自然的。例如，对于文本分类问题，这意味着文本用作编码器输入，而解码器必须生成标签作为普通文本，而不是一个类别。我们将在第6章更详细地探讨这一点。T5架构使用了原始的Transformer架构。使用大型爬取的C4数据集，该模型通过将所有任务转换为文本到文本任务，使用掩码语言建模以及SuperGLUE任务进行预训练。拥有110亿参数的最大模型在多个基准测试上取得了最先进的结果。

## BART

BART在编码器-解码器架构中结合了BERT和GPT的预训练程序。²⁴ 输入序列经历几种可能的转换之一，从简单的掩码到句子排列、token删除和文档旋转。这些修改后的输入通过编码器传递，解码器必须重建原始文本。这使得模型更加灵活，因为它可以用于自然语言理解和自然语言生成任务，并且在这两方面都达到了最先进的性能。

## M2M-100

传统上，翻译模型是为一对语言和一个翻译方向构建的。自然，这无法扩展到多种语言，此外，语言对之间可能存在可以利用的共享知识，用于稀有语言之间的翻译。M2M-100是第一个可以在100种语言中的任意两种之间进行翻译的模型。²⁵ 这允许在稀有和代表性不足的语言之间进行高质量翻译。该模型使用前缀token（类似于特殊的[CLS] token）来指示源语言和目标语言。

## *BigBird*

Transformer模型的一个主要限制是最大上下文大小，这是由于注意力机制的二次内存需求。BigBird通过使用一种可线性扩展的稀疏注意力形式来解决这个问题。²⁶ 这允许将上下文从大多数BERT模型中的512个token大幅扩展到BigBird中的4,096个。这在需要保留长距离依赖关系的情况下特别有用，例如文本摘要。

我们在本节中看到的所有模型的预训练检查点都可在[Hugging Face Hub](https://huggingface.co/)上获取，并可以使用🤗 Transformers根据您的用例进行微调，如前一章所述。

## 结论

在本章中，我们从Transformer架构的核心开始，深入探讨了自注意力，随后添加了构建Transformer编码器模型所需的所有必要部分。我们添加了用于token和位置信息的嵌入层，构建了前馈层以补充注意力头，最后在模型主体上添加了分类头以进行预测。我们还了解了Transformer架构的解码器方面，并以最重要的模型架构概述结束了本章。

既然您对基本原理有了更好的理解，让我们超越简单的分类，构建一个多语言命名实体识别模型。

1. Y. Liu and M. Lapata, “Text Summarization with Pretrained Encoder”, (2019).
2. M.E. Peters et al., “Deep Contextualized Word Representations”, (2017).
3. A. Vaswani et al., “Attention Is All You Need”, (2017).
4. 用更专业的术语来说，自注意力层和前馈层被称为*置换等变*——如果输入被置换，那么该层的相应输出也会以完全相同的方式被置换。
5. 通过结合绝对和相对位置表示的思想，旋转位置嵌入在许多任务上取得了优异的结果。GPT-Neo就是使用旋转位置嵌入的模型的一个例子。
6. 请注意，与自注意力层不同，编码器-解码器注意力中的键和查询向量可以具有不同的长度。这是因为编码器和解码器输入通常涉及不同长度的序列。因此，该层中的注意力分数矩阵是矩形的，而不是方形的。
7. A. Wang et al., “GLUE: A Multi-Task Benchmark and Analysis Platform for Natural Language Understanding”, (2018).
8. J. Devlin et al., “BERT: Pre-Training of Deep Bidirectional Transformers for Language Understanding”, (2018).
9. V. Sanh et al., “DistilBERT, a Distilled Version of BERT: Smaller, Faster, Cheaper and Lighter”, (2019).
10. Y. Liu et al., “RoBERTa: A Robustly Optimized BERT Pretraining Approach”, (2019).

# 第四章 多语言命名实体识别

到目前为止，本书中我们已将Transformer应用于解决英语语料库上的NLP任务——但当你的文档是用希腊语、斯瓦希里语或克林贡语写成时，该怎么办呢？一种方法是在Hugging Face Hub上搜索合适的预训练语言模型，并在当前任务上对其进行微调。然而，这些预训练模型往往只存在于“高资源”语言中，如德语、俄语或普通话，因为这些语言有大量网络文本可用于预训练。另一个常见的挑战出现在你的语料库是多语言的时候：在生产环境中维护多个单语模型，对你或你的工程团队来说都不会是一件轻松的事。

幸运的是，有一类多语言Transformer模型可以拯救我们。与BERT类似，这些模型使用掩码语言建模作为预训练目标，但它们是在超过一百种语言的文本上联合训练的。通过在涵盖多种语言的大型语料库上进行预训练，这些多语言Transformer模型实现了*零样本跨语言迁移*。这意味着，在一个语言上微调过的模型，无需任何进一步训练，就可以应用于其他语言！这也使得这些模型非常适合“语码转换”，即说话者在单一对话中交替使用两种或多种语言或方言的情况。

在本章中，我们将探索如何微调一个名为XLM-RoBERTa（在第3章中介绍）的单一Transformer模型，以在多种语言上执行命名实体识别（NER）。正如我们在第1章中看到的，NER是一项常见的NLP任务，用于识别文本中的人、组织或地点等实体。这些实体可用于各种应用，例如从公司文档中获取洞察、提升搜索引擎质量，或简单地从语料库构建结构化数据库。

在本章中，我们假设要为一家位于瑞士的客户执行NER任务，瑞士有四种官方语言（英语通常作为它们之间的桥梁）。让我们首先为这个问题获取一个合适的多语言语料库。

> **注意**

*零样本迁移*或*零样本学习*通常指在一个标签集上训练模型，然后在另一个不同的标签集上评估它的任务。在Transformer的语境下，零样本学习也可能指像GPT-3这样的语言模型在未经过微调的下游任务上进行评估的情况。

## 数据集

在本章中，我们将使用跨语言多语言编码器迁移评估基准（XTREME）的一个子集，称为WikiANN或PAN-X。² 该数据集包含多种语言的维基百科文章，包括瑞士最常用的四种语言：德语（62.9%）、法语（22.9%）、意大利语（8.4%）和英语（5.9%）。每篇文章都使用“内部-外部-开始”（IOB2）格式标注了LOC（地点）、PER（人物）和ORG（组织）标签。在这种格式中，B-前缀表示实体的开始，属于同一实体的连续词元被赋予I-前缀。O标签表示该词元不属于任何实体。例如，以下句子：

*Jeff Dean is a computer scientist at Google in California*

在IOB2格式下的标注如表4-1所示。

*表4-1. 一个用命名实体标注的序列示例*

| 词元 | Jeff | Dean | is | a | computer | scientist | at |
|---|---|---|---|---|---|---|---|
| 标签 | B-PER | I-PER | O | O | O | O | O |

要加载XTREME中的PAN-X子集之一，我们需要知道将哪个*数据集配置*传递给load_dataset()函数。每当处理具有多个领域的数据集时，可以使用get_dataset_config_names()函数来找出有哪些可用的子集：

```
from datasets import get_dataset_config_names

xtreme_subsets = get_dataset_config_names("xtreme")
print(f"XTREME has {len(xtreme_subsets)} configurations")
```

XTREME has 183 configurations

哇，配置真多！让我们缩小搜索范围，只查找以“PAN”开头的配置：

```
panx_subsets = [s for s in xtreme_subsets if s.startswith("PAN")]
panx_subsets[:3]
```

['PAN-X.af', 'PAN-X.ar', 'PAN-X.bg']

好的，看来我们已经确定了PAN-X子集的命名规则：每个子集都有一个双字母后缀，看起来是ISO 639-1语言代码。这意味着要加载德语语料库，我们需要将de代码作为name参数传递给load_dataset()，如下所示：

```
from datasets import load_dataset

load_dataset("xtreme", name="PAN-X.de")
```

为了创建一个真实的瑞士语料库，我们将根据PAN-X中德语（de）、法语（fr）、意大利语（it）和英语（en）语料库的使用比例进行抽样。这将产生一种在现实世界数据集中非常常见的语言不平衡现象，即由于缺乏精通该语言的领域专家，获取少数语言的标注样本可能成本高昂。这个不平衡的数据集将模拟在开发多语言应用时常见的场景，我们将看到如何构建一个适用于所有语言的模型。

为了跟踪每种语言，让我们创建一个Python defaultdict，将语言代码作为键，类型为DatasetDict的PAN-X语料库作为值：

```
from collections import defaultdict
from datasets import DatasetDict

langs = ["de", "fr", "it", "en"]
fracs = [0.629, 0.229, 0.084, 0.059]
### Return a DatasetDict if a key doesn't exist
panx_ch = defaultdict(DatasetDict)

for lang, frac in zip(langs, fracs):
    # Load monolingual corpus
    ds = load_dataset("xtreme", name=f"PAN-X.{lang}")
    # Shuffle and downsample each split according to spoken proportion
    for split in ds:
        panx_ch[lang][split] = (
            ds[split]
            .shuffle(seed=0)
            .select(range(int(frac * ds[split].num_rows))))
```

这里我们使用了shuffle()方法来确保不会意外地使数据集划分产生偏差，而select()允许我们根据fracs中的值对每个语料库进行下采样。让我们通过访问Dataset.num_rows属性来查看训练集中每种语言有多少样本：

```
import pandas as pd

pd.DataFrame({lang: [panx_ch[lang]["train"].num_rows] for lang in langs},
             index=["Number of training examples"])
```

| | de | fr | it | en |
|---|---|---|---|---|
| Number of training examples | 12580 | 4580 | 1680 | 1180 |

根据设计，德语的样本数量比其他所有语言加起来还要多，因此我们将以它为起点，执行零样本跨语言迁移到法语、意大利语和英语。让我们检查德语语料库中的一个样本：

```
element = panx_ch["de"]["train"][0]
for key, value in element.items():
    print(f"{key}: {value}")

langs: ['de', 'de', 'de', 'de', 'de', 'de', 'de', 'de', 'de', 'de', 'de', 'de']
ner_tags: [0, 0, 0, 0, 5, 6, 0, 0, 5, 5, 6, 0]
tokens: ['2.000', 'Einwohnern', 'an', 'der', 'Danziger', 'Bucht', 'in', 'der',
'polnischen', 'Woiwodschaft', 'Pommern', '.']
```

与我们之前遇到的Dataset对象一样，示例的键对应于Arrow表的列名，而值表示每列中的条目。特别是，我们看到ner_tags列对应于每个实体到类ID的映射。这对人类来说有点难以理解，所以让我们创建一个包含熟悉的LOC、PER和ORG标签的新列。为此，首先要注意的是我们的Dataset对象有一个features属性，它指定了每列关联的底层数据类型：

```
for key, value in panx_ch["de"]["train"].features.items():
    print(f"{key}: {value}")

tokens: Sequence(feature=Value(dtype='string', id=None), length=-1, id=None)
ner_tags: Sequence(feature=ClassLabel(num_classes=7, names=['O', 'B-PER',
'I-PER', 'B-ORG', 'I-ORG', 'B-LOC', 'I-LOC'], names_file=None, id=None),
length=-1, id=None)
langs: Sequence(feature=Value(dtype='string', id=None), length=-1, id=None)
```

Sequence类指定该字段包含一个特征列表，在ner_tags的情况下，对应于一个ClassLabel特征列表。让我们从训练集中提取这个特征，如下所示：

11 G. Lample, and A. Conneau, “Cross-Lingual Language Model Pretraining”, (2019).
12 A. Conneau et al., “Unsupervised Cross-Lingual Representation Learning at Scale”, (2019).
13 Z. Lan et al., “ALBERT: A Lite BERT for Self-Supervised Learning of Language Representations”, (2019).
14 K. Clark et al., “ELECTRA: Pre-Training Text Encoders as Discriminators Rather Than Generators”, (2020).
15 P. He et al., “DeBERTa: Decoding-Enhanced BERT with Disentangled Attention”, (2020).
16 A. Wang et al., “SuperGLUE: A Stickier Benchmark for General-Purpose Language Understanding Systems”, (2019).
17 A. Radford et al., “Improving Language Understanding by Generative Pre-Training”, OpenAI (2018).
18 A. Radford et al., “Language Models Are Unsupervised Multitask Learners”, OpenAI (2019).
19 N.S. Keskar et al., “CTRL: A Conditional Transformer Language Model for Controllable Generation”, (2019).
20 J. Kaplan et al., “Scaling Laws for Neural Language Models”, (2020).
21 T. Brown et al., “Language Models Are Few-Shot Learners”, (2020).
22 S. Black et al., “GPT-Neo: Large Scale Autoregressive Language Modeling with Mesh-TensorFlow”, (2021); B. Wang and A. Komatsuzaki, “GPT-J-6B: A 6 Billion Parameter Autoregressive Language Model”, (2021).
23 C. Raffel et al., “Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer”, (2019).
24 M. Lewis et al., “BART: Denoising Sequence-to-Sequence Pre-Training for Natural Language Generation, Translation, and Comprehension”, (2019).
25 A. Fan et al., “Beyond English-Centric Multilingual Machine Translation”, (2020).
26 M. Zaheer et al., “Big Bird: Transformers for Longer Sequences”, (2020).

## 多语言Transformer

多语言Transformer的架构和训练流程与单语言模型类似，不同之处在于预训练使用的语料库包含多种语言的文档。这种方法的一个显著特点是，尽管模型没有接收明确的语言区分信息，但其生成的语言表征能够在多种下游任务中实现良好的跨语言泛化。在某些情况下，这种跨语言迁移能力产生的结果甚至能与单语言模型相媲美，从而避免了为每种语言单独训练模型的需要！

为了衡量命名实体识别任务中跨语言迁移的进展，[CoNLL-2002](https://huggingface.co/datasets/conll2002)和[CoNLL-2003](https://huggingface.co/datasets/conll2003)数据集常被用作英语、荷兰语、西班牙语和德语的基准测试。该基准测试包含与PAN-X相同的LOC、PER和ORG类别标注的新闻文章，但额外包含一个MISC标签，用于不属于前三类的杂项实体。多语言Transformer模型通常通过三种不同方式进行评估：

- *en*：在英语训练数据上微调，然后在每种语言的测试集上评估。
- *each*：在单语言测试数据上微调和评估，以衡量每种语言的性能。
- *all*：在所有训练数据上微调，然后在每种语言的测试集上评估。

我们将为我们的命名实体识别任务采用类似的评估策略，但首先需要选择一个模型进行评估。最早的多语言Transformer之一是mBERT，它使用与BERT相同的架构和预训练目标，但在预训练语料库中加入了多种语言的维基百科文章。此后，mBERT已被XLM-RoBERTa（简称XLM-R）取代，因此本章我们将重点讨论这个模型。

正如我们在[第3章](https://huggingface.co/learn/nlp-course/chapter3/3)中看到的，XLM-R仅使用MLM作为100种语言的预训练目标，但其显著特点在于预训练语料库的规模远超前代模型：包含每种语言的维基百科转储数据和2.5 *TB*的网络Common Crawl数据。这个语料库比早期模型使用的数据大了几个数量级，为缅甸语和斯瓦希里语等低资源语言提供了显著的信号增强，这些语言的维基百科文章数量很少。

模型名称中的RoBERTa部分指的是其预训练方法与单语言RoBERTa模型相同。RoBERTa的开发者改进了BERT的多个方面，特别是完全移除了下一句预测任务。³ XLM-R还去除了XLM中使用的语言嵌入，并使用SentencePiece直接对原始文本进行分词。⁴ 除了多语言特性外，XLM-R与RoBERTa的一个显著区别在于词汇表的大小：250,000个标记 vs 55,000个！

XLM-R是多语言自然语言理解任务的绝佳选择。在下一节中，我们将探讨它如何高效地对多种语言进行分词。

## 深入了解分词

XLM-R没有使用WordPiece分词器，而是使用了一种名为SentencePiece的分词器，该分词器在所有一百种语言的原始文本上进行训练。为了了解SentencePiece与WordPiece的比较，让我们使用🤗 Transformers库以通常方式加载BERT和XLM-R分词器：

```python
from transformers import AutoTokenizer

bert_model_name = "bert-base-cased"
xlmr_model_name = "xlm-roberta-base"
bert_tokenizer = AutoTokenizer.from_pretrained(bert_model_name)
xlmr_tokenizer = AutoTokenizer.from_pretrained(xlmr_model_name)
```

通过对一小段文本进行编码，我们还可以检索每个模型在预训练期间使用的特殊标记：

```python
text = "Jack Sparrow loves New York!"
bert_tokens = bert_tokenizer(text).tokens()
xlmr_tokens = xlmr_tokenizer(text).tokens()
```

| BERT | [CLS] | Jack | Spa | ##rrow | loves | New | Yor |
|---|---|---|---|---|---|---|---|
| XLM-R | <s> | _Jack | _Spar | row | _love | s | _N |

这里我们看到，XLM-R没有使用BERT用于句子分类任务的[CLS]和[SEP]标记，而是使用<s>和</s>来表示序列的开始和结束。这些标记是在分词的最后阶段添加的，我们接下来会看到。

## 分词器流程

到目前为止，我们将分词视为一个将字符串转换为可输入模型的整数的单一操作。这并不完全准确，如果我们仔细观察，会发现它实际上是一个完整的处理流程，通常包含四个步骤，如图4-1所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_143_0.png)

让我们更仔细地观察每个处理步骤，并以例句“Jack Sparrow loves New York!”来说明它们的效果：

**规范化**

此步骤对应于应用于原始字符串以使其“更干净”的一系列操作。常见操作包括去除空白字符和重音字符。Unicode规范化是许多分词器应用的另一个常见规范化操作，用于处理同一字符通常存在多种书写方式的事实。这可能导致“相同”字符串（即具有相同抽象字符序列）的两个版本看起来不同；Unicode规范化方案（如NFC、NFD、NFKC和NFKD）将同一字符的各种书写方式替换为标准形式。规范化的另一个例子是小写化。如果模型预期只接受和使用小写字符，可以使用此技术来减少其所需的词汇表大小。规范化后，我们的示例字符串将变为“jack sparrow loves new york!”。

**预分词**

此步骤将文本分割成较小的对象，这些对象为最终训练结束时的标记提供了上限。可以这样理解：预分词器会将你的文本分割成“单词”，而最终的标记将是这些单词的一部分。对于允许这样做的语言（英语、德语和许多印欧语言），字符串通常可以根据空白字符和标点符号分割成单词。例如，此步骤可能会将我们的文本转换为["jack", "sparrow", "loves", "new", "york", "!"]。然后，这些单词在流程的下一步中更容易使用字节对编码（BPE）或Unigram算法分割成子词。然而，分割成“单词”并不总是一个简单且确定性的操作，甚至可能不是一个有意义的操作。例如，在中文、日文或韩文等语言中，将符号分组为类似印欧语单词的语义单元可能是一个非确定性操作，存在多种同样有效的分组方式。在这种情况下，最好不对文本进行预分词，而是使用特定语言的库进行预分词。

**分词器模型**

一旦输入文本被规范化和预分词，分词器就会对单词应用子词分割模型。这是流程中需要在你的语料库上进行训练的部分（或者如果你使用预训练分词器，则已经训练过）。模型的作用是将单词分割成子词，以减少词汇表大小并尽量减少词汇表外标记的数量。存在多种子词分词算法，包括BPE、Unigram和WordPiece。例如，我们的示例在应用分词器模型后可能看起来像[jack, spa, rrow, loves, new, york, !]。注意，此时我们不再有一个字符串列表，而是一个整数列表（输入ID）；为了保持示例的说明性，我们保留了单词但去掉了引号以表示这种转换。

**后处理**

这是分词流程的最后一步，可以对标记列表应用一些额外的转换——例如，在标记索引的输入序列的开头或结尾添加特殊标记。例如，BERT风格的分词器会添加分类和分隔符标记：[CLS, jack, spa, rrow, loves, new, york, !, SEP]。

## SentencePiece 分词器

SentencePiece 分词器基于一种名为 Unigram 的子词分割方法，将每个输入文本编码为 Unicode 字符序列。后一个特性对多语言语料库尤其有用，因为它使 SentencePiece 能够忽略重音、标点符号以及许多语言（如日语）没有空格字符的事实。SentencePiece 的另一个特殊之处在于，空格被分配了 Unicode 符号 U+2581，即 ▁ 字符，也称为下四分之一块字符。这使得 SentencePiece 能够无歧义地对序列进行分词，并且无需依赖特定语言的预分词器。例如，在我们上一节的例子中，我们可以看到 WordPiece 丢失了“York”和“!”之间没有空格的信息。相比之下，SentencePiece 在分词后的文本中保留了空格，因此我们可以无歧义地转换回原始文本：

```
"".join(xlmr_tokens).replace(u"\u2581", " ")
'<s> Jack Sparrow loves New York!</s>'
```

现在我们了解了 SentencePiece 的工作原理，让我们看看如何将我们的简单示例编码为适合命名实体识别的形式。首先要做的是加载带有标记分类头的预训练模型。但与其直接从 🤗 Transformers 加载这个头，我们将自己构建它！通过更深入地了解 🤗 Transformers API，我们只需几个步骤就能做到这一点。

## 用于命名实体识别的 Transformers

在第 2 章中，我们看到对于文本分类，BERT 使用特殊的 [CLS] 标记来表示整个文本序列。然后，这个表示通过一个全连接或密集层，输出所有离散标签值的分布，如图 4-2 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_146_0.png)

BERT 和其他仅编码器的 Transformer 对于命名实体识别采用类似的方法，不同之处在于每个输入标记的表示被输入到同一个全连接层，以输出该标记的实体。因此，命名实体识别通常被构建为一个标记分类任务。该过程看起来类似于图 4-3 中的图表。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_146_1.png)

到目前为止一切顺利，但如何在标记分类任务中处理子词呢？例如，图 4-3 中的名字“Christa”被分词为子词“Chr”和“##ista”，那么应该将 B-PER 标签分配给哪一个（或哪些）呢？

在 BERT 论文中，⁵ 作者将此标签分配给第一个子词（在我们的例子中是“Chr”），并忽略后续的子词（“##ista”）。这是我们将在此采用的约定，我们将用 IGN 表示被忽略的子词。我们稍后可以在后处理步骤中轻松地将第一个子词的预测标签传播到后续子词。我们也可以选择通过分配 B-LOC 标签的副本来包含“##ista”子词的表示，但这违反了 IOB2 格式。

幸运的是，我们在 BERT 中看到的所有架构方面都适用于 XLM-R，因为它的架构基于 RoBERTa，而 RoBERTa 与 BERT 完全相同！接下来，我们将看到 🤗 Transformers 如何通过微小的修改支持许多其他任务。

## Transformers 模型类的剖析

🤗 Transformers 围绕每种架构和任务的专用类进行组织。与不同任务相关的模型类按照 <ModelName>For<Task> 约定命名，或者在使用 AutoModel 类时使用 AutoModelFor<Task>。

然而，这种方法有其局限性，为了激励更深入地了解 🤗 Transformers API，请考虑以下场景。假设你有一个绝妙的想法，想用 Transformer 模型解决一个你思考已久的 NLP 问题。于是你与老板安排了一次会议，并通过精心制作的 PowerPoint 演示文稿，提出如果你能最终解决这个问题，就能增加部门的收入。老板对你丰富多彩的演示和关于利润的谈话印象深刻，慷慨地同意给你一周时间来构建一个概念验证。对结果感到满意，你立即开始工作。你启动 GPU 并打开一个笔记本。你执行 `from transformers import BertForTaskXY`（注意 TaskXY 是你想解决的虚构任务），然后你的脸色变了，可怕的红色充满了你的屏幕：`ImportError: cannot import name BertForTaskXY`。哦不，没有适合你用例的 BERT 模型！如果你必须自己实现整个模型，如何在一周内完成项目？！你甚至应该从哪里开始？

不要惊慌！🤗 Transformers 旨在使你能够轻松地扩展现有模型以适应你的特定用例。你可以加载预训练模型的权重，并且可以访问特定任务的辅助函数。这让你能够以非常小的开销为特定目标构建自定义模型。在本节中，我们将看到如何实现我们自己的自定义模型。

## 主体和头部

使 🤗 Transformers 如此通用的主要概念是将架构分为*主体*和*头部*（正如我们在[第 1 章](https://example.com)中看到的）。我们已经看到，当我们从预训练任务切换到下游任务时，我们需要将模型的最后一层替换为适合该任务的层。这最后一层被称为模型头部；它是*特定于任务*的部分。模型的其余部分被称为主体；它包括*与任务无关*的标记嵌入和 Transformer 层。这种结构也反映在 🤗 Transformers 代码中：模型的主体在 BertModel 或 GPT2Model 等类中实现，这些类返回最后一层的隐藏状态。特定于任务的模型，如 BertForMaskedLM 或 BertForSequenceClassification，使用基础模型并在隐藏状态之上添加必要的头部，如[图 4-4](#figure-4-4) 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_149_0.png)

正如我们接下来将看到的，这种主体和头部的分离允许我们为任何任务构建自定义头部，并将其安装在预训练模型之上。

## 为标记分类创建自定义模型

让我们通过构建一个用于 XLM-R 的自定义标记分类头部的练习。由于 XLM-R 使用与 RoBERTa 相同的模型架构，我们将使用 RoBERTa 作为基础模型，但会添加特定于 XLM-R 的设置。请注意，这是一个教育性练习，旨在向你展示如何为自己的任务构建自定义模型。对于标记分类，已经存在一个 XLMRobertaForTokenClassification 类，你可以从 🤗 Transformers 导入。如果你愿意，可以跳到下一节并直接使用它。

首先，我们需要一个数据结构来表示我们的 XLM-R NER 标记器。作为初步猜测，我们需要一个配置对象来初始化模型，以及一个 forward() 函数来生成输出。让我们继续构建用于标记分类的 XLM-R 类：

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

`config_class` 确保在初始化新模型时使用标准的 XLM-R 设置。如果你想更改默认参数，可以通过覆盖配置中的默认设置来实现。通过 `super()` 方法，我们调用 RobertaPreTrainedModel 类的初始化函数。这个抽象类处理预训练权重的初始化或加载。然后我们加载模型主体，即 RobertaModel，并用我们自己的分类头部（由一个 dropout 层和一个标准的前馈层组成）对其进行扩展。请注意，我们设置 `add_pooling_layer=False` 以确保返回所有隐藏状态，而不仅仅是与 [CLS] 标记相关的那个。最后，我们通过调用从 RobertaPreTrainedModel 继承的 `init_weights()` 方法来初始化所有权重，该方法将加载模型主体的预训练权重，并随机初始化我们的标记分类头部的权重。

剩下的唯一事情就是定义模型在 forward() 方法的前向传播中应该做什么。在前向传播期间，数据首先通过模型主体。有许多输入变量，但唯一目前我们需要的是 `input_ids` 和 `attention_mask`。模型主体输出中的隐藏状态，随后会通过 dropout 层和分类层。如果在前向传播中也提供了标签，我们可以直接计算损失。如果存在注意力掩码，我们需要做更多工作以确保只计算未被掩码的 token 的损失。最后，我们将所有输出包装在一个 `TokenClassifierOutput` 对象中，该对象允许我们像之前章节中熟悉的命名元组一样访问其中的元素。

通过实现一个简单类的两个函数，我们就可以构建自己的自定义 Transformer 模型。并且由于我们继承自 `PreTrainedModel`，我们立即获得了所有有用的 🤗 Transformers 实用工具，例如 `from_pretrained()`！让我们看看如何将预训练权重加载到我们的自定义模型中。

## 加载自定义模型

现在我们准备好加载我们的 token 分类模型了。除了模型名称外，我们还需要提供一些额外信息，包括用于标记每个实体的标签，以及每个标签到 ID 的映射（反之亦然）。所有这些信息都可以从我们的 `tags` 变量中推导出来，它是一个 `ClassLabel` 对象，具有一个 `names` 属性，我们可以用它来推导映射关系：

```
index2tag = {idx: tag for idx, tag in enumerate(tags.names)}
tag2index = {tag: idx for idx, tag in enumerate(tags.names)}
```

我们将这些映射和 `tags.num_classes` 属性存储在我们在第 3 章遇到的 `AutoConfig` 对象中。将关键字参数传递给 `from_pretrained()` 方法会覆盖默认值：

```
from transformers import AutoConfig

xlmr_config = AutoConfig.from_pretrained(xlmr_model_name,
                                        num_labels=tags.num_classes,
                                        id2label=index2tag, label2id=tag2index)
```

`AutoConfig` 类包含模型架构的蓝图。当我们使用 `AutoModel.from_pretrained(model_ckpt)` 加载模型时，与该模型关联的配置文件会自动下载。但是，如果我们想修改诸如类别数量或标签名称之类的内容，那么我们可以先使用我们想要自定义的参数加载配置。

现在，我们可以像往常一样使用 `from_pretrained()` 函数加载模型权重，并附带额外的 `config` 参数。请注意，我们在自定义模型类中没有实现加载预训练权重；通过继承自 `RobertaPreTrainedModel`，我们免费获得了这个功能：

```
import torch

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
xlmr_model = (XLMRobertaForTokenClassification
              .from_pretrained(xlmr_model_name, config=xlmr_config)
              .to(device))
```

为了快速检查我们是否正确初始化了分词器和模型，让我们在已知实体的小序列上测试预测：

```
input_ids = xlmr_tokenizer.encode(text, return_tensors="pt")
pd.DataFrame([xlmr_tokens, input_ids[0].numpy()], index=["Tokens", "Input IDs"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Tokens | <s> | _Jack | _Spar | row | _love | s | _N |
| Input IDs | 0 | 21763 | 37456 | 15555 | 5161 | 7 | 235 |

如你所见，起始 `<s>` 和结束 `</s>` token 分别被赋予了 ID 0 和 2。
最后，我们需要将输入传递给模型，并通过取 argmax 来提取预测结果，以获得每个 token 最可能的类别：

```
outputs = xlmr_model(input_ids.to(device)).logits
predictions = torch.argmax(outputs, dim=-1)
print(f"Number of tokens in sequence: {len(xlmr_tokens)}")
print(f"Shape of outputs: {outputs.shape}")
```

Number of tokens in sequence: 10
Shape of outputs: torch.Size([1, 10, 7])

这里我们看到 logits 的形状是 `[batch_size, num_tokens, num_tags]`，每个 token 在七个可能的 NER 标签中都有一个 logit 值。通过遍历序列，我们可以快速查看预训练模型的预测结果：

```
preds = [tags.names[p] for p in predictions[0].cpu().numpy()]
pd.DataFrame([xlmr_tokens, preds], index=["Tokens", "Tags"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Tokens | <s> | _Jack | _Spar | row | _love | s | _N |
| Tags | O | I-LOC | B-LOC | B-LOC | O | I-LOC | O |

毫不奇怪，我们随机初始化的 token 分类层效果不尽如人意；让我们在一些有标签的数据上进行微调以使其更好！在这样做之前，让我们将前面的步骤包装成一个辅助函数以备后用：

```
def tag_text(text, tags, model, tokenizer):
    # Get tokens with special characters
    tokens = tokenizer(text).tokens()
    # Encode the sequence into IDs
    input_ids = xlmr_tokenizer(text, return_tensors="pt").input_ids.to(device)
    # Get predictions as distribution over 7 possible classes
    outputs = model(input_ids)[0]
    # Take argmax to get most likely class per token
    predictions = torch.argmax(outputs, dim=2)
    # Convert to DataFrame
    preds = [tags.names[p] for p in predictions[0].cpu().numpy()]
    return pd.DataFrame([tokens, preds], index=["Tokens", "Tags"])
```

在我们能够训练模型之前，我们还需要对输入进行分词并准备标签。我们接下来将做这件事。

## 为 NER 分词文本

既然我们已经确定分词器和模型可以编码单个示例，我们的下一步是对整个数据集进行分词，以便我们可以将其传递给 XLM-R 模型进行微调。正如我们在第 2 章看到的，🤗 Datasets 提供了一种使用 `map()` 操作对 `Dataset` 对象进行快速分词的方法。为了实现这一点，回想一下我们首先需要定义一个具有最小签名的函数：

```
function(examples: Dict[str, List]) -> Dict[str, List]
```

其中 `examples` 等同于 `Dataset` 的一个切片，例如 `panx_de['train'][:10]`。由于 XLM-R 分词器返回模型输入的 `input_ids`，我们只需要用注意力掩码和标签 ID 来增强这些信息，标签 ID 编码了哪个 token 与哪个 NER 标签相关联的信息。

遵循 🤗 Transformers 文档中采用的方法，让我们看看这如何与我们的单个德语示例一起工作，首先将单词和标签收集为普通列表：

```
words, labels = de_example["tokens"], de_example["ner_tags"]
```

接下来，我们对每个单词进行分词，并使用 `is_split_into_words` 参数告诉分词器我们的输入序列已经被分割成单词：

```
tokenized_input = xlmr_tokenizer(de_example["tokens"], is_split_into_words=True)
tokens = xlmr_tokenizer.convert_ids_to_tokens(tokenized_input["input_ids"])
pd.DataFrame([tokens], index=["Tokens"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Tokens | <s> | _2.000 | _Einwohner | n | _an | _der | _D |

在这个例子中，我们可以看到分词器将 “Einwohnern” 分成了两个子词，“_Einwohner” 和 “n”。由于我们遵循只有 “_Einwohner” 应该与 B-LOC 标签相关联的约定，我们需要一种方法来掩码第一个子词之后的子词表示。幸运的是，`tokenized_input` 是一个包含 `word_ids()` 函数的类，可以帮助我们实现这一点：

```
word_ids = tokenized_input.word_ids()
pd.DataFrame([tokens, word_ids], index=["Tokens", "Word IDs"])
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Tokens | <s> | _2.000 | _Einwohner | n | _an | _der | _D |
| Word IDs | None | 0 | 1 | 1 | 2 | 3 | 4 |

这里我们可以看到 `word_ids` 将每个子词映射到 `words` 序列中的相应索引，因此第一个子词 “_2.000” 被分配了索引 0，而 “_Einwohner” 和 “n” 被分配了索引 1（因为 “Einwohnern” 是 `words` 中的第二个单词）。我们还可以看到像 `<s>` 和 `</s>` 这样的特殊 token 被映射到 `None`。让我们为这些特殊 token 和我们希望在训练期间掩码的子词设置 -100 作为标签：

```
previous_word_idx = None
label_ids = []

for word_idx in word_ids:
    if word_idx is None or word_idx == previous_word_idx:
        label_ids.append(-100)
    elif word_idx != previous_word_idx:
        label_ids.append(labels[word_idx])
    previous_word_idx = word_idx
```

labels = [index2tag[l] if l != -100 else "IGN" for l in label_ids]
index = ["Tokens", "Word IDs", "Label IDs", "Labels"]

pd.DataFrame([tokens, word_ids, label_ids, labels], index=index)

| | 0 | 1 | 2 | 3 | 4 | 5 | ... |
|---|---|---|---|---|---|---|---|
| Tokens | <s> | _2.000 | _Einwohner | n | _an | _der | ... |
| Word IDs | None | 0 | 1 | 1 | 2 | 3 | ... |
| Label IDs | -100 | 0 | 0 | -100 | 0 | 0 | ... |
| Labels | IGN | O | O | IGN | O | O | ... |

> **注意**

为什么我们选择 –100 作为掩码子词表示的 ID？原因在于 PyTorch 的交叉熵损失类 `torch.nn.CrossEntropyLoss` 有一个名为 `ignore_index` 的属性，其值为 –100。该索引在训练过程中会被忽略，因此我们可以用它来忽略与连续子词相关的 token。

就是这样！我们可以清楚地看到标签 ID 是如何与 token 对齐的，所以让我们通过定义一个封装所有逻辑的函数，将其扩展到整个数据集：

```python
def tokenize_and_align_labels(examples):
    tokenized_inputs = xlmr_tokenizer(examples["tokens"], truncation=True,
                                       is_split_into_words=True)
    labels = []
    for idx, label in enumerate(examples["ner_tags"]):
        word_ids = tokenized_inputs.word_ids(batch_index=idx)
        previous_word_idx = None
        label_ids = []
        for word_idx in word_ids:
            if word_idx is None or word_idx == previous_word_idx:
                label_ids.append(-100)
            else:
                label_ids.append(label[word_idx])
            previous_word_idx = word_idx
        labels.append(label_ids)
    tokenized_inputs["labels"] = labels
    return tokenized_inputs
```

现在我们有了编码每个数据集分割所需的所有要素，让我们编写一个可以迭代的函数：

```python
def encode_panx_dataset(corpus):
    return corpus.map(tokenize_and_align_labels, batched=True,
                      remove_columns=['langs', 'ner_tags', 'tokens'])
```

通过将此函数应用于一个 `DatasetDict` 对象，我们为每个分割获得一个编码后的 `Dataset` 对象。让我们用它来编码我们的德语语料库：

```python
panx_de_encoded = encode_panx_dataset(panx_ch["de"])
```

现在我们有了模型和数据集，我们需要定义一个性能度量标准。

## 性能度量

评估一个 NER 模型类似于评估一个文本分类模型，通常报告精确率、召回率和 $F_1$ 分数。唯一的微妙之处在于，一个实体的*所有*单词都需要被正确预测，该预测才能被计为正确。幸运的是，有一个名为 *seqeval* 的巧妙库，专为这类任务设计。例如，给定一些占位符 NER 标签和模型预测，我们可以通过 seqeval 的 `classification_report()` 函数计算指标：

```python
from seqeval.metrics import classification_report

y_true = [["O", "O", "O", "B-MISC", "I-MISC", "I-MISC", "O"],
          ["B-PER", "I-PER", "O"]]
y_pred = [["O", "O", "B-MISC", "I-MISC", "I-MISC", "I-MISC", "O"],
          ["B-PER", "I-PER", "O"]]
print(classification_report(y_true, y_pred))
```

```
          precision    recall  f1-score   support

      MISC       0.00      0.00      0.00         1
       PER       1.00      1.00      1.00         1

micro avg       0.50      0.50      0.50         2
macro avg       0.50      0.50      0.50         2
weighted avg       0.50      0.50      0.50         2
```

如我们所见，*seqeval* 期望预测和标签是列表的列表，每个列表对应于验证集或测试集中的一个样本。为了在训练过程中集成这些指标，我们需要一个函数，该函数可以接收模型的输出并将其转换为 *seqeval* 期望的列表。以下函数通过确保我们忽略与后续子词相关的标签 ID 来实现这一点：

```python
import numpy as np

def align_predictions(predictions, label_ids):
    preds = np.argmax(predictions, axis=2)
    batch_size, seq_len = preds.shape
    labels_list, preds_list = [], []

    for batch_idx in range(batch_size):
        example_labels, example_preds = [], []
        for seq_idx in range(seq_len):
            # 忽略标签 ID = -100
            if label_ids[batch_idx, seq_idx] != -100:
                example_labels.append(index2tag[label_ids[batch_idx][seq_idx]])
                example_preds.append(index2tag[preds[batch_idx][seq_idx]])

        labels_list.append(example_labels)
        preds_list.append(example_preds)

    return preds_list, labels_list
```

有了性能度量标准，我们可以继续实际训练模型了。

## 微调 XLM-RoBERTa

我们现在拥有了微调模型的所有要素！我们的第一个策略是在 PAN-X 的德语子集上微调我们的基础模型，然后评估其在法语、意大利语和英语上的零样本跨语言性能。像往常一样，我们将使用 🤗 Transformers Trainer 来处理训练循环，因此首先我们需要使用 `TrainingArguments` 类定义训练属性：

```python
from transformers import TrainingArguments

num_epochs = 3
batch_size = 24
logging_steps = len(panx_de_encoded["train"]) // batch_size
model_name = f"{xlmr_model_name}-finetuned-panx-de"
training_args = TrainingArguments(
    output_dir=model_name, log_level="error", num_train_epochs=num_epochs,
    per_device_train_batch_size=batch_size,
    per_device_eval_batch_size=batch_size, evaluation_strategy="epoch",
    save_steps=1e6, weight_decay=0.01, disable_tqdm=False,
    logging_steps=logging_steps, push_to_hub=True)
```

这里我们在每个 epoch 结束时评估模型在验证集上的预测，调整权重衰减，并将 `save_steps` 设置为一个很大的数字以禁用检查点保存，从而加快训练速度。
这也是确保我们已登录到 Hugging Face Hub 的好时机（如果你在终端中工作，可以执行命令 `huggingface-cli login`）：

```python
from huggingface_hub import notebook_login

notebook_login()
```

我们还需要告诉 Trainer 如何在验证集上计算指标，因此这里我们可以使用之前定义的 `align_predictions()` 函数，以 seqeval 计算 F1 分数所需的格式提取预测和标签：

```python
from seqeval.metrics import f1_score

def compute_metrics(eval_pred):
    y_pred, y_true = align_predictions(eval_pred.predictions,
                                       eval_pred.label_ids)
    return {"f1": f1_score(y_true, y_pred)}
```

最后一步是定义一个数据整理器，以便我们可以将每个输入序列填充到批次中的最大序列长度。🤗 Transformers 提供了一个专门用于 token 分类的数据整理器，它会将标签与输入一起填充：

```python
from transformers import DataCollatorForTokenClassification

data_collator = DataCollatorForTokenClassification(xlmr_tokenizer)
```

填充标签是必要的，因为与文本分类任务不同，标签也是序列。这里一个重要的细节是，标签序列是用值 –100 填充的，正如我们所看到的，PyTorch 的损失函数会忽略这个值。
我们将在本章中训练多个模型，因此我们将通过创建一个 `model_init()` 方法来避免为每个 Trainer 初始化一个新模型。此方法加载一个未训练的模型，并在 `train()` 调用开始时被调用：

```python
def model_init():
    return (XLMRobertaForTokenClassification
            .from_pretrained(xlmr_model_name, config=xlmr_config)
            .to(device))
```

我们现在可以将所有这些信息连同编码后的数据集一起传递给 Trainer：

```python
from transformers import Trainer

trainer = Trainer(model_init=model_init, args=training_args,
                  data_collator=data_collator, compute_metrics=compute_metrics,
                  train_dataset=panx_de_encoded["train"],
                  eval_dataset=panx_de_encoded["validation"],
                  tokenizer=xlmr_tokenizer)
```

然后按如下方式运行训练循环，并将最终模型推送到 Hub：

```python
trainer.train()
trainer.push_to_hub(commit_message="Training completed!")
```

| Epoch | Training Loss | Validation Loss | F1 |
|---|---|---|---|
| 1 | 0.2652 | 0.160244 | 0.822974 |
| 2 | 0.1314 | 0.137195 | 0.852747 |
| 3 | 0.0806 | 0.138774 | 0.864591 |

这些 F1 分数对于一个 NER 模型来说相当不错。为了确认我们的模型按预期工作，让我们在我们的简单示例的德语翻译上进行测试：

```python
text_de = "Jeff Dean ist ein Informatiker bei Google in Kalifornien"
tag_text(text_de, tags, trainer.model, xlmr_tokenizer)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | ... |
|---|---|---|---|---|---|---|---|
| Tokens | <s> | _Jeff | _De | an | _ist | _ein | ... |
| Tags | O | B-PER | I-PER | I-PER | O | O | ... |

它工作了！但我们永远不应该仅凭单个示例就对性能过于自信。相反，我们应该对模型的错误进行适当而彻底的调查。在下一节中，我们将探讨如何为 NER 任务执行此操作。

### 错误分析

在我们深入探讨 XLM-R 的多语言特性之前，让我们花点时间来研究一下模型的错误。正如我们在第 2 章中看到的，对模型进行彻底的错误分析是训练和调试 Transformer（以及一般的机器学习模型）时最重要的方面之一。有几种失败模式可能看起来模型表现良好，但实际上存在严重缺陷。训练可能失败的例子包括：

- 我们可能意外地掩盖了过多的 token，甚至掩盖了一些标签，从而得到了一个看似非常有希望的损失下降。
- `compute_metrics()` 函数可能存在一个 bug，高估了真实性能。
- 我们可能将零类或 NER 中的 O 实体作为正常类别包含进来，这将严重扭曲准确率和 $F_1$ 分数，因为它在数量上占绝对多数。

当模型表现远低于预期时，查看错误可以提供有用的见解，并揭示仅通过查看代码难以发现的 bug。即使模型表现良好且代码中没有错误，错误分析仍然是理解模型优势和劣势的有用工具。这些方面在我们将模型部署到生产环境中时，始终需要牢记。

对于我们的分析，我们将再次使用我们可用的最强大的工具之一，即查看具有最高损失的验证样本。我们可以重用在第 2 章中构建的用于分析序列分类模型的大部分函数，但现在我们将计算样本序列中每个 token 的损失。

让我们定义一个可以应用于验证集的方法：

```python
from torch.nn.functional import cross_entropy

def forward_pass_with_label(batch):
    # Convert dict of lists to list of dicts suitable for data collator
    features = [dict(zip(batch, t)) for t in zip(*batch.values())]
    # Pad inputs and labels and put all tensors on device
    batch = data_collator(features)
    input_ids = batch["input_ids"].to(device)
    attention_mask = batch["attention_mask"].to(device)
    labels = batch["labels"].to(device)
    with torch.no_grad():
        # Pass data through model
        output = trainer.model(input_ids, attention_mask)
        # logit.size: [batch_size, sequence_length, classes]
        # Predict class with largest logit value on classes axis
        predicted_label = torch.argmax(output.logits, axis=-1).cpu().numpy()
    # Calculate loss per token after flattening batch dimension with view
    loss = cross_entropy(output.logits.view(-1, 7),
                         labels.view(-1), reduction="none")
    # Unflatten batch dimension and convert to numpy array
    loss = loss.view(len(input_ids), -1).cpu().numpy()

    return {"loss":loss, "predicted_label": predicted_label}
```

我们现在可以使用 `map()` 将此函数应用于整个验证集，并将所有数据加载到 DataFrame 中以进行进一步分析：

```python
valid_set = panx_de_encoded["validation"]
valid_set = valid_set.map(forward_pass_with_label, batched=True, batch_size=32)
df = valid_set.to_pandas()
```

token 和标签仍然使用它们的 ID 进行编码，因此让我们将 token 和标签映射回字符串，以便更容易阅读结果。对于标签为 -100 的填充 token，我们分配一个特殊标签 IGN，以便稍后过滤它们。我们还通过将 loss 和 predicted_label 字段截断到输入的长度来去除其中的所有填充：

```python
index2tag[-100] = "IGN"
df["input_tokens"] = df["input_ids"].apply(
    lambda x: xlmr_tokenizer.convert_ids_to_tokens(x))
df["predicted_label"] = df["predicted_label"].apply(
    lambda x: [index2tag[i] for i in x])
df["labels"] = df["labels"].apply(
    lambda x: [index2tag[i] for i in x])
df["loss"] = df.apply(
    lambda x: x["loss"][:len(x["input_ids"])], axis=1)
df["predicted_label"] = df.apply(
    lambda x: x["predicted_label"][:len(x["input_ids"])], axis=1)
df.head(1)
```

| attention_mask | input_ids | labels | loss | predicted_label | input_tokens |
|---|---|---|---|---|---|
| [1, 1, 1, 1, 1, 1, 1] | [0, 10699, 11, 15, 16104, 1388, 2] | [IGN, B-ORG, IGN, I-ORG, I-ORG, I-ORG, IGN] | [0.0, 0.014679872, 0.0, 0.009469474, 0.010393422, 0.01293836, 0.0] | [I-ORG, B-ORG, I-ORG, I-ORG, I-ORG, I-ORG, I-ORG] | [<s>, __Ham, a, __(_, __Unternehmen, __), </s>] |

每一列都包含每个样本的 token 列表、标签列表、预测标签列表等。让我们通过解包这些列表来单独查看这些 token。pandas.Series.explode() 函数允许我们通过为原始行列表中的每个元素创建一行来在一行中完成此操作。由于一行中的所有列表长度相同，我们可以对所有列并行执行此操作。我们还删除了我们命名为 IGN 的填充 token，因为它们的损失无论如何都是零。最后，我们将仍然是 numpy.Array 对象的损失转换为标准浮点数：

```python
df_tokens = df.apply(pd.Series.explode)
df_tokens = df_tokens.query("labels != 'IGN'")
df_tokens["loss"] = df_tokens["loss"].astype(float).round(2)
df_tokens.head(7)
```

| attention_mask | input_ids | labels | loss | predicted_label | input_tokens |
|---|---|---|---|---|---|
| 1 | 10699 | B-ORG | 0.01 | B-ORG | __Ham |
| 1 | 15 | I-ORG | 0.01 | I-ORG | __(_ |
| 1 | 16104 | I-ORG | 0.01 | I-ORG | __Unternehmen |
| 1 | 1388 | I-ORG | 0.01 | I-ORG | __) |
| 1 | 56530 | O | 0.00 | O | __WE |
| 1 | 83982 | B-ORG | 0.34 | B-ORG | __Luz |
| 1 | 10 | I-ORG | 0.45 | I-ORG | __a |

数据整理成这种形状后，我们现在可以按输入 token 对其进行分组，并使用计数、均值和总和来聚合每个 token 的损失。最后，我们按损失总和对聚合数据进行排序，看看哪些 token 在验证集中积累了最多的损失：

```python
(
    df_tokens.groupby("input_tokens")["loss"]
    .agg(["count", "mean", "sum"])
    .droplevel(level=0, axis=1) # Get rid of multi-level columns
    .sort_values(by="sum", ascending=False)
    .reset_index()
    .round(2)
    .head(10)
    .T
)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| input_tokens | __ | __der | __in | __von | __/ | __und | __(|
| count | 6066 | 1388 | 989 | 808 | 163 | 1171 | 246 |
| mean | 0.03 | 0.1 | 0.14 | 0.14 | 0.64 | 0.08 | 0.3 |
| sum | 200.71 | 138.05 | 137.33 | 114.92 | 104.28 | 99.15 | 74.4 |

我们可以观察到这个列表中的几个模式：

- 空白 token 的总损失最高，这并不奇怪，因为它也是列表中最常见的 token。然而，它的平均损失远低于列表中的其他 token。这意味着模型在分类它时并不困难。
- 像 "in"、"von"、"der" 和 "und" 这样的词出现得相对频繁。它们经常与命名实体一起出现，有时是命名实体的一部分，这解释了为什么模型可能会混淆它们。
- 括号、斜杠和单词开头的大写字母较少见，但平均损失相对较高。我们将进一步研究它们。

我们还可以按标签 ID 分组，并查看每个类别的损失：

```python
(
    df_tokens.groupby("labels")[["loss"]]
    .agg(["count", "mean", "sum"])
    .droplevel(level=0, axis=1)
    .sort_values(by="mean", ascending=False)
    .reset_index()
    .round(2)
    .T
)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| labels | B-ORG | I-LOC | I-ORG | B-LOC | B-PER | I-PER | O |
| count | 2683 | 1462 | 3820 | 3172 | 2893 | 4139 | 436 |
| mean | 0.66 | 0.64 | 0.48 | 0.35 | 0.26 | 0.18 | 0.03 |
| sum | 1769.47 | 930.94 | 1850.39 | 1111.03 | 760.56 | 750.91 | 135 |

我们看到 B-ORG 的平均损失最高，这意味着确定组织的开头对我们的模型构成了挑战。

我们可以通过绘制 token 分类的混淆矩阵来进一步分解这一点，从中我们看到组织的开头经常与后续的 I-ORG token 混淆：

```python
from sklearn.metrics import ConfusionMatrixDisplay, confusion_matrix

def plot_confusion_matrix(y_preds, y_true, labels):
    cm = confusion_matrix(y_true, y_preds, normalize="true")
    fig, ax = plt.subplots(figsize=(6, 6))
    disp = ConfusionMatrixDisplay(confusion_matrix=cm, display_labels=labels)
    disp.plot(cmap="Blues", values_format=".2f", ax=ax, colorbar=False)
    plt.title("Normalized confusion matrix")
    plt.show()

plot_confusion_matrix(df_tokens["labels"], df_tokens["predicted_label"],
                      tags.names)
```

从图中可以看出，我们的模型最容易混淆 B-ORG 和 I-ORG 实体。除此之外，它在分类其余实体方面表现相当不错，这一点从混淆矩阵接近对角线的特性可以清楚地看出。

既然我们已经分析了词元级别的错误，接下来让我们看看损失较高的序列。对于这个计算，我们将重新审视我们的“未展开”DataFrame，并通过对每个词元的损失求和来计算总损失。为此，我们首先编写一个函数来帮助我们显示带有标签和损失的词元序列：

```python
def get_samples(df):
    for _, row in df.iterrows():
        labels, preds, tokens, losses = [], [], [], []
        for i, mask in enumerate(row["attention_mask"]):
            if i not in {0, len(row["attention_mask"])}:
                labels.append(row["labels"][i])
                preds.append(row["predicted_label"][i])
                tokens.append(row["input_tokens"][i])
                losses.append(f"{row['loss'][i]:.2f}")
        df_tmp = pd.DataFrame({"tokens": tokens, "labels": labels,
                               "preds": preds, "losses": losses}).T
        yield df_tmp

df["total_loss"] = df["loss"].apply(sum)
df_tmp = df.sort_values(by="total_loss", ascending=False).head(3)

for sample in get_samples(df_tmp):
    display(sample)
```

| | 0 | 1 | 2 | 3 | 4 | ... | 13 |
|---|---|---|---|---|---|---|---|
| tokens | _" | 8 | . | _Juli | _" | ... | n |
| labels | B-ORG | IGN | IGN | I-ORG | I-ORG | ... | IGN |
| preds | O | O | O | O | O | ... | I-O |
| losses | 7.89 | 0.00 | 0.00 | 6.88 | 8.05 | ... | 0.00 |

| | 0 | 1 | 2 | 3 | 4 | ... | 14 |
|---|---|---|---|---|---|---|---|
| tokens | _' | _" | _T | K | _" | ... | k |
| labels | O | O | O | IGN | O | ... | IGN |
| preds | O | O | B-ORG | O | O | ... | O |
| losses | 0.00 | 0.00 | 3.59 | 0.00 | 0.00 | ... | 0.00 |

| | 0 | 1 | 2 | 3 | 4 | ... | 10 |
|---|---|---|---|---|---|---|---|
| tokens | _United | _Nations | _Multi | dimensional | _Integra | ... | _th |
| labels | B-PER | I-PER | I-PER | IGN | I-PER | ... | I-P |
| preds | B-ORG | I-ORG | I-ORG | I-ORG | I-ORG | ... | I-O |
| losses | 6.46 | 5.59 | 5.51 | 0.00 | 5.11 | ... | 4.75 |

很明显，这些样本的标签存在问题；例如，联合国和中非共和国都被标记为人物！同时，第一个例子中的“8. Juli”被标记为一个组织。事实证明，PAN-X 数据集的标注是通过自动化过程生成的。这种标注通常被称为“银标准”（与人工生成的“金标准”相对），自动化方法未能产生合理标签的情况也就不足为奇了。事实上，这种失败模式并非自动化方法独有；即使人类仔细标注数据，当标注者注意力不集中或仅仅误解句子时，也可能发生错误。

我们之前还注意到括号和斜杠的损失相对较高。让我们看几个包含左括号的序列示例：

```python
df_tmp = df.loc[df["input_tokens"].apply(lambda x: u"\u2581(" in x)].head(2)
for sample in get_samples(df_tmp):
    display(sample)
```

| | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| tokens | _Ham | a | _( | _Unternehmen | _) | </s> |
| labels | B-ORG | IGN | I-ORG | I-ORG | I-ORG | IGN |
| preds | B-ORG | I-ORG | I-ORG | I-ORG | I-ORG | I-ORG |
| losses | 0.01 | 0.00 | 0.01 | 0.01 | 0.01 | 0.00 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| tokens | _Kesk | kül | a | _( | _Mart | na | _) |
| labels | B-LOC | IGN | IGN | I-LOC | I-LOC | IGN | I-L |
| preds | B-LOC | I-LOC | I-LOC | I-LOC | I-LOC | I-LOC | I-L |
| losses | 0.02 | 0.00 | 0.00 | 0.01 | 0.01 | 0.00 | 0.00 |

通常我们不会将括号及其内容作为命名实体的一部分，但这似乎是自动提取标注文档的方式。在其他例子中，括号包含地理说明。虽然这确实也是一个地点，但我们可能希望在标注中将其与原始地点断开关联。该数据集由不同语言的维基百科文章组成，文章标题通常包含括号中的某种解释。例如，在第一个例子中，括号中的文本表明 Hama 是一个“Unternehmen”，即英文中的公司。这些是我们在部署模型时需要了解的重要细节，因为它们可能对模型所属整个管道的下游性能产生影响。

通过相对简单的分析，我们识别出了模型和数据集中的一些弱点。在实际用例中，我们会迭代这一步骤，清理数据集、重新训练模型并分析新的错误，直到我们对性能满意为止。

这里我们分析了单一语言的错误，但我们也对跨语言的性能感兴趣。在下一节中，我们将进行一些实验，看看 XLM-R 中的跨语言迁移效果如何。

## 跨语言迁移

既然我们已经在德语上微调了 XLM-R，我们可以通过 Trainer 的 predict() 方法评估其迁移到其他语言的能力。由于我们计划评估多种语言，让我们创建一个简单的函数来为我们完成这项工作：

```python
def get_f1_score(trainer, dataset):
    return trainer.predict(dataset).metrics["test_f1"]
```

我们可以使用这个函数来检查测试集上的性能，并在一个字典中跟踪我们的分数：

```python
f1_scores = defaultdict(dict)
f1_scores["de"]["de"] = get_f1_score(trainer, panx_de_encoded["test"])
print(f"F1-score of [de] model on [de] dataset: {f1_scores['de']['de']:.3f}")
```

F1-score of [de] model on [de] dataset: 0.868

对于 NER 任务来说，这些结果相当不错。我们的指标在 85% 左右，我们可以看到模型似乎在 ORG 实体上最吃力，可能是因为这些实体在训练数据中最不常见，而且许多组织名称在 XLM-R 的词汇表中很少见。其他语言呢？作为热身，让我们看看我们微调在德语上的模型在法语上的表现：

```python
text_fr = "Jeff Dean est informaticien chez Google en Californie"
tag_text(text_fr, tags, trainer.model, xlmr_tokenizer)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Tokens | <s> | _Jeff | _De | an | _est | _informatic | ien |
| Tags | O | B-PER | I-PER | I-PER | O | O | O |

还不错！尽管名称和组织在两种语言中相同，但模型确实正确地标注了“Kalifornien”的法语翻译。接下来，让我们通过编写一个简单的函数来量化我们的德语模型在整个法语测试集上的表现，该函数对数据集进行编码并生成分类报告：

```python
def evaluate_lang_performance(lang, trainer):
    panx_ds = encode_panx_dataset(panx_ch[lang])
    return get_f1_score(trainer, panx_ds["test"])
```

```python
f1_scores["de"]["fr"] = evaluate_lang_performance("fr", trainer)
print(f"F1-score of [de] model on [fr] dataset: {f1_scores['de']['fr']:.3f}")
```

F1-score of [de] model on [fr] dataset: 0.714

尽管我们看到微平均指标下降了约 15 个点，但请记住，我们的模型没有见过一个带标签的法语样本！通常，性能下降的幅度与语言之间的“距离”有关。尽管德语和法语被归为印欧语系，但它们技术上属于不同的语族：分别是日耳曼语族和罗曼语族。

接下来，让我们评估在意大利语上的性能。由于意大利语也是一种罗曼语，我们预期会得到与法语相似的结果：

```python
f1_scores["de"]["it"] = evaluate_lang_performance("it", trainer)
print(f"F1-score of [de] model on [it] dataset: {f1_scores['de']['it']:.3f}")
```

F1-score of [de] model on [it] dataset: 0.692

确实，我们的预期在$F_1$分数上得到了印证。最后，让我们考察一下属于日耳曼语族的英语的表现：

```python
f1_scores["de"]["en"] = evaluate_lang_performance("en", trainer)
print(f"F1-score of [de] model on [en] dataset: {f1_scores['de']['en']:.3f}")
```

F1-score of [de] model on [en] dataset: 0.589

令人惊讶的是，我们的模型在英语上的表现*最差*，尽管我们可能直觉上认为德语比法语更接近英语。在德语上进行了微调，并对法语和英语进行了零样本迁移之后，接下来让我们探讨一下何时直接在目标语言上进行微调是合理的。

## 零样本迁移何时有意义？

到目前为止，我们已经看到在德语语料库上微调XLM-R可以得到约85%的$F_1$分数，并且在*没有任何额外训练*的情况下，模型在我们语料库中的其他语言上也能取得不错的性能。问题是，这些结果有多好，与在单语语料库上微调的XLM-R模型相比如何？

在本节中，我们将通过在不同规模的训练集上微调XLM-R来探讨法语语料库的这个问题。通过这种方式跟踪性能，我们可以确定零样本跨语言迁移在哪个点上更优，这在实践中对于指导是否收集更多标注数据的决策很有用。

为简单起见，我们将沿用在德语语料库微调时相同的超参数，只是我们会调整`TrainingArguments`的`logging_steps`参数以适应不断变化的训练集大小。我们可以将所有这些封装在一个简单的函数中，该函数接受一个对应于单语语料库的`DatasetDict`对象，按`num_samples`进行下采样，并在该样本上微调XLM-R，返回最佳轮次的指标：

```python
def train_on_subset(dataset, num_samples):
    train_ds = dataset["train"].shuffle(seed=42).select(range(num_samples))
    valid_ds = dataset["validation"]
    test_ds = dataset["test"]
    training_args.logging_steps = len(train_ds) // batch_size

    trainer = Trainer(model_init=model_init, args=training_args,
                      data_collator=data_collator, compute_metrics=compute_metrics,
                      train_dataset=train_ds, eval_dataset=valid_ds, tokenizer=xlmr_tokenizer)
    trainer.train()
    if training_args.push_to_hub:
        trainer.push_to_hub(commit_message="Training completed!")

    f1_score = get_f1_score(trainer, test_ds)
    return pd.DataFrame.from_dict(
        {"num_samples": [len(train_ds)], "f1_score": [f1_score]})
```

就像我们在德语语料库上微调时所做的那样，我们也需要将法语语料库编码为输入ID、注意力掩码和标签ID：

```python
panx_fr_encoded = encode_panx_dataset(panx_ch["fr"])
```

接下来，让我们通过在一个包含250个示例的小型训练集上运行来检查我们的函数是否有效：

```python
training_args.push_to_hub = False
metrics_df = train_on_subset(panx_fr_encoded, 250)
metrics_df
```

| | num_samples | f1_score |
|---|---|---|
| 0 | 250 | 0.137329 |

我们可以看到，仅使用250个示例，在法语上微调的性能远低于从德语进行的零样本迁移。现在让我们将训练集大小增加到500、1,000、2,000和4,000个示例，以了解性能如何提升：

```python
for num_samples in [500, 1000, 2000, 4000]:
    metrics_df = metrics_df.append(
        train_on_subset(panx_fr_encoded, num_samples), ignore_index=True)
```

我们可以通过绘制测试集上的$F_1$分数随训练集大小增加的变化曲线，来比较在法语样本上微调与从德语进行零样本跨语言迁移的效果：

```python
fig, ax = plt.subplots()
ax.axline(f1_scores["de"]["fr"], ls="--", color="r")
metrics_df.set_index("num_samples").plot(ax=ax)
plt.legend(["Zero-shot from de", "Fine-tuned on fr"], loc="lower right")
plt.ylim((0, 1))
plt.xlabel("Number of Training Samples")
plt.ylabel("F1 Score")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_168_0.png)

从图中我们可以看到，零样本迁移在大约750个训练示例之前仍具有竞争力，之后在法语上微调的性能达到了与在德语上微调时相似的水平。尽管如此，这个结果也不容小觑！根据我们的经验，让领域专家标注数百份文档可能成本高昂，尤其是对于命名实体识别，其标注过程是细粒度且耗时的。

最后，我们还可以尝试一种技术来评估多语言学习：同时在多种语言上进行微调！让我们看看如何做到这一点。

## 同时在多种语言上微调

到目前为止，我们已经看到从德语到法语或意大利语的零样本跨语言迁移会导致性能下降约15个百分点。缓解这种情况的一种方法是同时在多种语言上进行微调。为了看看我们能获得什么样的收益，让我们首先使用🤗 Datasets中的`concatenate_datasets()`函数将德语和法语语料库连接在一起：

```python
from datasets import concatenate_datasets

def concatenate_splits(corpora):
    multi_corpus = DatasetDict()
    for split in corpora[0].keys():
        multi_corpus[split] = concatenate_datasets(
            [corpus[split] for corpus in corpora]).shuffle(seed=42)
    return multi_corpus

panx_de_fr_encoded = concatenate_splits([panx_de_encoded, panx_fr_encoded])
```

对于训练，我们将再次使用前面章节中相同的超参数，因此我们只需更新训练器中的日志步骤、模型和数据集：

```python
training_args.logging_steps = len(panx_de_fr_encoded["train"]) // batch_size
training_args.push_to_hub = True
training_args.output_dir = "xlm-roberta-base-finetuned-panx-de-fr"

trainer = Trainer(model_init=model_init, args=training_args,
                  data_collator=data_collator, compute_metrics=compute_metrics,
                  tokenizer=xlmr_tokenizer, train_dataset=panx_de_fr_encoded["train"],
                  eval_dataset=panx_de_fr_encoded["validation"])

trainer.train()
trainer.push_to_hub(commit_message="Training completed!")
```

让我们看看模型在每种语言的测试集上的表现如何：

```python
for lang in langs:
    f1 = evaluate_lang_performance(lang, trainer)
    print(f"F1-score of [de-fr] model on [{lang}] dataset: {f1:.3f}")
```

F1-score of [de-fr] model on [de] dataset: 0.866
F1-score of [de-fr] model on [fr] dataset: 0.868
F1-score of [de-fr] model on [it] dataset: 0.815
F1-score of [de-fr] model on [en] dataset: 0.677

它在法语部分的表现比以前好得多，与在德语测试集上的性能相当。有趣的是，它在意大利语和英语部分的性能也提高了大约10个百分点！因此，即使添加另一种语言的训练数据也能提高模型在未见过的语言上的性能。

让我们通过比较在每种语言上单独微调与在所有语料库上进行多语言学习的性能来完善我们的分析。由于我们已经在德语语料库上进行了微调，我们可以使用`train_on_subset()`函数在剩余语言上进行微调，其中`num_samples`等于训练集中的示例数量：

```python
corpora = [panx_de_encoded]

### Exclude German from iteration
for lang in langs[1:]:
    training_args.output_dir = f"xlm-roberta-base-finetuned-panx-{lang}"
    # Fine-tune on monolingual corpus
    ds_encoded = encode_panx_dataset(panx_ch[lang])
    metrics = train_on_subset(ds_encoded, ds_encoded["train"].num_rows)
```

```python
### Collect F1-scores in common dict
f1_scores[lang][lang] = metrics["f1_score"][0]
### Add monolingual corpus to list of corpora to concatenate
corpora.append(ds_encoded)
```

现在我们已经在每种语言的语料库上进行了微调，下一步是将所有部分连接在一起，创建一个包含所有四种语言的多语言语料库。与之前的德语和法语分析一样，我们可以使用`concatenate_splits()`函数在上一步生成的语料库列表上完成这一步：

```python
corpora_encoded = concatenate_splits(corpora)
```

现在我们有了多语言语料库，我们使用熟悉的训练器步骤：

```python
training_args.logging_steps = len(corpora_encoded["train"]) // batch_size
training_args.output_dir = "xlm-roberta-base-finetuned-panx-all"

trainer = Trainer(model_init=model_init, args=training_args,
                  data_collator=data_collator, compute_metrics=compute_metrics,
                  tokenizer=xlmr_tokenizer, train_dataset=corpora_encoded["train"],
                  eval_dataset=corpora_encoded["validation"])

trainer.train()
trainer.push_to_hub(commit_message="Training completed!")
```

最后一步是从训练器生成每种语言测试集上的预测。这将让我们深入了解多语言学习的实际效果。我们将把$F_1$分数收集到我们的`f1_scores`字典中，然后创建一个DataFrame来总结我们多语言实验的主要结果：

```python
for idx, lang in enumerate(langs):
    f1_scores["all"][lang] = get_f1_score(trainer, corpora[idx]["test"])

scores_data = {"de": f1_scores["de"],
               "each": {lang: f1_scores[lang][lang] for lang in langs},
               "all": f1_scores["all"]}
f1_scores_df = pd.DataFrame(scores_data).T.round(4)
f1_scores_df.rename_axis(index="Fine-tune on", columns="Evaluated on",
                        inplace=True)
f1_scores_df
```

| Evaluated on | de | fr | it | en |
| :--- | :--- | :--- | :--- | :--- |
| **Fine-tune on** | | | | |
| de | 0.8677 | 0.7141 | 0.6923 | 0.5890 |
| each | 0.8677 | 0.8505 | 0.8192 | 0.7068 |
| all | 0.8682 | 0.8647 | 0.8575 | 0.7870 |

从这些结果中，我们可以得出几个普遍结论：

- 多语言学习可以显著提高性能，特别是如果用于跨语言迁移的低资源语言属于相似的语系。在我们的实验中，我们可以看到德语、法语和意大利语在“all”类别中取得了相似的性能，表明这些语言彼此之间比与英语更相似。
- 作为一种通用策略，将注意力集中在语言家族*内部*的跨语言迁移上是一个好主意，尤其是在处理像日语这样的不同文字时。

## 与模型组件交互

在本章中，我们已经将相当多的微调模型推送到了 Hub。虽然我们可以使用 `pipeline()` 函数在本地机器上与它们交互，但 Hub 提供了非常适合此类工作流程的 *组件*。图 4-5 展示了我们的 `transformersbook/xlm-roberta-base-finetuned-panx-all` 检查点的一个示例，如你所见，它在识别德语文本中的所有实体方面表现出色。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_171_0.png)

## 结论

在本章中，我们了解了如何使用一个在 100 种语言上预训练的单一 Transformer 模型 XLM-R 来处理多语言语料库上的 NLP 任务。尽管我们能够证明，当只有少量标注样本可用于微调时，从德语到法语的跨语言迁移具有竞争力，但如果目标语言与基础模型微调所用的语言差异显著，或者该语言不属于预训练时使用的 100 种语言之一，这种良好的性能通常不会出现。最近提出的 MAD-X 等方案正是为这些低资源场景设计的，并且由于 MAD-X 构建在 🤗 Transformers 之上，你可以轻松地将本章的代码适配到它！⁶

到目前为止，我们已经研究了两个任务：序列分类和标记分类。这两者都属于自然语言理解领域，其中文本被综合成预测结果。在下一章中，我们将首次接触文本生成，其中不仅输入是文本，模型的输出也是文本。

1. A. Conneau 等人，“Unsupervised Cross-Lingual Representation Learning at Scale”，(2019)。
2. J. Hu 等人，“XTREME: A Massively Multilingual Multi-Task Benchmark for Evaluating Cross-Lingual Generalization”，(2020)；X. Pan 等人，“Cross-Lingual Name Tagging and Linking for 282 Languages”，*Proceedings of the 55th Annual Meeting of the Association for Computational Linguistics 1* (July 2017): 1946–1958, http://dx.doi.org/10.18653/v1/P17-1178。
3. Y. Liu 等人，“RoBERTa: A Robustly Optimized BERT Pretraining Approach”，(2019)。
4. T. Kudo 和 J. Richardson，“SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing”，(2018)。
5. J. Devlin 等人，“BERT: Pre-Training of Deep Bidirectional Transformers for Language Understanding”，(2018)。
6. J. Pfeiffer 等人，“MAD-X: An Adapter-Based Framework for Multi-Task Cross-Lingual Transfer”，(2020)。

# 第 5 章. 文本生成

基于 Transformer 的语言模型最令人惊叹的特征之一是它们能够生成几乎与人类所写文本无法区分的文本。一个著名的例子是 OpenAI 的 GPT-2，当给定以下提示时：¹

> 在一项令人震惊的发现中，科学家们在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

它能够生成一篇关于会说话的独角兽的引人入胜的新闻文章：

> 科学家们根据其独特的角，将这个种群命名为奥维德的独角兽。这些四角、银白色的独角兽此前不为科学界所知。现在，近两个世纪后，引发这一奇特现象的谜团终于被解开了。来自拉巴斯大学的进化生物学家豪尔赫·佩雷斯博士和几位同伴在探索安第斯山脉时，发现了一个没有其他动物或人类的小山谷。佩雷斯注意到山谷中有一个看似天然的喷泉，被两座岩石和银雪覆盖的山峰环绕。佩雷斯和其他人随后冒险深入山谷。“当我们到达其中一座山顶时，水看起来是蓝色的，上面有一些晶体，”佩雷斯说。佩雷斯和他的朋友们惊讶地看到了独角兽群。这些生物可以从空中看到，无需移动太多就能看到它们——它们离得如此之近，几乎可以触摸到它们的角。在检查这些奇异生物时，科学家们发现这些生物也能说一些相当规范的英语……

这个例子之所以如此引人注目，是因为它是在没有任何明确监督的情况下生成的！通过简单地学习预测数百万网页文本中的下一个词，GPT-2 及其更强大的后代如 GPT-3，能够获得广泛的技能和模式识别能力，这些能力可以通过不同类型的输入提示来激活。图 5-1 展示了语言模型在预训练期间有时会接触到任务序列，它们需要仅根据上下文预测后续标记，例如加法、单词拼乱和翻译。这使得它们能够在微调期间或（如果模型足够大）在推理时有效地转移这些知识。这些任务不是预先选择的，而是自然地出现在用于训练数十亿参数语言模型的海量语料库中。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_173_0.png)

Transformer 生成逼真文本的能力催生了多种多样的应用，例如 InferKit、Write With Transformer、AI Dungeon，以及像 Google 的 Meena 这样的对话代理，它甚至能讲冷笑话，如图 5-2 所示！²

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_174_0.png)

图 5-2. 左边的 Meena 正在给右边的人类讲冷笑话（由 Daniel Adiwardana 和 Thang Luong 提供）

在本章中，我们将使用 GPT-2 来说明语言模型的文本生成工作原理，并探索不同的解码策略如何影响生成的文本。

## 生成连贯文本的挑战

到目前为止，在本书中，我们一直专注于通过预训练和监督微调的组合来处理 NLP 任务。正如我们所看到的，对于像序列或标记分类这样的特定任务头，生成预测相当直接；模型产生一些 logits，我们要么取最大值得到预测类别，要么应用 softmax 函数获得每个类别的预测概率。相比之下，将模型的概率输出转换为文本需要一种 *解码方法*，这引入了文本生成所特有的一些挑战：

- 解码是 *迭代* 进行的，因此涉及的计算量远不止将输入通过模型的前向传播一次。
- 生成文本的 *质量* 和 *多样性* 取决于解码方法的选择和相关的超参数。

为了理解这个解码过程是如何工作的，让我们首先研究 GPT-2 是如何预训练的，以及随后如何应用于生成文本。

与其他 *自回归* 或 *因果语言模型* 一样，GPT-2 的预训练目标是估计给定某个初始提示或上下文序列 x = x₁, x₂, ... xₖ 时，文本中出现标记序列 y = y₁, y₂, ... yₜ 的概率 P(y | x)。由于直接获取足够的训练数据来估计 P(y | x) 是不切实际的，通常使用概率链式法则将其分解为 *条件* 概率的乘积：

P(y₁, ... , yₜ | x) = ∏ₜ₌₁ᴺ P(yₜ | y<ₜ, x)

其中 y<ₜ 是序列 y₁, ... , yₜ₋₁ 的简写。正是从这些条件概率中，我们获得了自回归语言建模相当于根据句子中前面的单词预测每个单词的直觉；这正是前面等式右侧概率所描述的内容。请注意，这个预训练目标与 BERT 的非常不同，BERT 利用 *过去* 和 *未来* 的上下文来预测一个 *被遮蔽* 的标记。

到现在你可能已经猜到我们如何将这个下一个标记预测任务调整为生成任意长度的文本序列。如图 5-3 所示，我们从一个像“Transformers are the”这样的提示开始，使用模型预测下一个标记。一旦我们确定了下一个标记，就将其附加到提示后面，然后使用新的输入序列生成另一个标记。我们重复这个过程，直到达到一个特殊的序列结束标记或预定义的最大长度。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_175_0.png)

## 贪心搜索解码

从模型的连续输出中获取离散标记的最简单解码方法，是在每个时间步贪婪地选择概率最高的标记：

$$\hat{y}_t = \arg\max_{y_t} P(y_t | y_{<t}, x)$$

为了了解贪心搜索的工作原理，让我们首先加载带有语言建模头的15亿参数版本的GPT-2：³

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

device = "cuda" if torch.cuda.is_available() else "cpu"
model_name = "gpt2-xl"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name).to(device)
```

现在让我们生成一些文本！虽然🤗 Transformers为GPT-2等自回归模型提供了`generate()`函数，但我们将自己实现这种解码方法，以了解其底层工作原理。作为热身，我们将采用图5-3所示的相同迭代方法：使用“Transformers are the”作为输入提示，并运行八个时间步的解码。在每个时间步，我们提取提示中最后一个标记的模型logits，并用softmax包装它们以获得概率分布。然后，我们选择概率最高的下一个标记，将其添加到输入序列中，并再次运行该过程。以下代码完成了这项工作，并在每个时间步存储了五个最可能的标记，以便我们可以可视化备选项：

```python
import pandas as pd

input_txt = "Transformers are the"
input_ids = tokenizer(input_txt, return_tensors="pt")["input_ids"].to(device)
iterations = []
n_steps = 8
choices_per_step = 5

with torch.no_grad():
    for _ in range(n_steps):
        iteration = dict()
        iteration["Input"] = tokenizer.decode(input_ids[0])
        output = model(input_ids=input_ids)
        # Select logits of the first batch and the last token and apply softmax
        next_token_logits = output.logits[0, -1, :]
        next_token_probs = torch.softmax(next_token_logits, dim=-1)
        sorted_ids = torch.argsort(next_token_probs, dim=-1, descending=True)
        # Store tokens with highest probabilities
        for choice_idx in range(choices_per_step):
            token_id = sorted_ids[choice_idx]
            token_prob = next_token_probs[token_id].cpu().numpy()
            token_choice = (
                f"{tokenizer.decode(token_id)} ({100 * token_prob:.2f}%)"
            )
            iteration[f"Choice {choice_idx+1}"] = token_choice
        # Append predicted next token to input
        input_ids = torch.cat([input_ids, sorted_ids[None, 0, None]], dim=-1)
        iterations.append(iteration)

pd.DataFrame(iterations)
```

| | 输入 | 选择 1 | 选择 2 | 选择 3 | 选择 4 | 选择 5 |
|---|---|---|---|---|---|---|
| 0 | Transformers are the | most (8.53%) | only (4.96%) | best (4.65%) | Transformers (4.37%) | ultimate (2.16%) |
| 1 | Transformers are the most | popular (16.78%) | powerful (5.37%) | common (4.96%) | famous (3.72%) | successful (3.20%) |
| 2 | Transformers are the most popular | toy (10.63%) | toys (7.23%) | Transformers (6.60%) | of (5.46%) | and (3.76%) |
| 3 | Transformers are the most popular toy | line (34.38%) | in (18.20%) | of (11.71%) | brand (6.10%) | line (2.69%) |
| 4 | Transformers are the most popular toy line | in (46.28%) | of (15.09%) | , (4.94%) | on (4.40%) | ever (2.72%) |
| 5 | Transformers are the most popular toy line in | the (65.99%) | history (12.42%) | America (6.91%) | Japan (2.44%) | North (1.40%) |
| 6 | Transformers are the most popular toy line in the | world (69.26%) | United (4.55%) | history (4.29%) | US (4.23%) | U (2.30%) |
| 7 | Transformers are the most popular toy line in the world | , (39.73%) | . (30.64%) | and (9.87%) | with (2.32%) | today (1.74%) |

通过这个简单的方法，我们能够生成句子“Transformers are the most popular toy line in the world”。有趣的是，这表明GPT-2已经内化了关于变形金刚媒体特许经营权的一些知识，该特许经营权由两家玩具公司（孩之宝和Takara Tomy）创建。我们还可以看到每一步的其他可能延续，这显示了文本生成的迭代性质。与序列分类等只需要单次前向传播即可生成预测的任务不同，对于文本生成，我们需要一次解码一个输出标记。

实现贪心搜索并不太难，但我们将希望使用🤗 Transformers内置的`generate()`函数来探索更复杂的解码方法。为了重现我们的简单示例，让我们确保采样已关闭（默认情况下是关闭的，除非您加载检查点的特定模型配置另有说明），并指定`max_new_tokens`作为新生成标记的数量：

```python
input_ids = tokenizer(input_txt, return_tensors="pt")["input_ids"].to(device)
output = model.generate(input_ids, max_new_tokens=n_steps, do_sample=False)
print(tokenizer.decode(output[0]))
```

```
Transformers are the most popular toy line in the world,
```

现在让我们尝试一些更有趣的事情：我们能重现OpenAI的独角兽故事吗？像之前一样，我们将用分词器对提示进行编码，并指定更大的`max_length`值以生成更长的文本序列：

```python
max_length = 128
input_txt = """In a shocking finding, scientist discovered \na herd of unicorns living in a remote, previously unexplored \nvalley, in the Andes Mountains. Even more surprising to the \nresearchers was the fact that the unicorns spoke perfect English.\n\n"""

input_ids = tokenizer(input_txt, return_tensors="pt")["input_ids"].to(device)
output_greedy = model.generate(input_ids, max_length=max_length,
                               do_sample=False)
print(tokenizer.decode(output_greedy[0]))
```

```
In a shocking finding, scientist discovered a herd of unicorns living in a remote, previously unexplored valley, in the Andes Mountains. Even more surprising to the researchers was the fact that the unicorns spoke perfect English.

The researchers, from the University of California, Davis, and the University of Colorado, Boulder, were conducting a study on the Andean cloud forest, which is home to the rare species of cloud forest trees.

The researchers were surprised to find that the unicorns were able to communicate with each other, and even with humans.

The researchers were surprised to find that the unicorns were able
```

嗯，前几句话与OpenAI的例子大不相同，并且有趣地涉及不同的大学被归功于这一发现！我们还可以看到贪心搜索解码的一个主要缺点：它倾向于产生重复的输出序列，这在新闻文章中肯定是不可取的。这是贪心搜索算法的一个常见问题，它们可能无法给你最优解；在解码的背景下，它们可能会错过整体概率更高的词序列，仅仅因为高概率词恰好跟在低概率词之后。

幸运的是，我们可以做得更好——让我们研究一种流行的方法，称为*束搜索解码*。

> **注意**
>
> 虽然贪心搜索解码很少用于需要多样性的文本生成任务，但它对于生成像算术这样的短序列很有用，因为确定性和事实正确的输出是首选。⁴ 对于这些任务，您可以通过提供几个以换行符分隔的示例（格式为“5 + 8 => 13 \n 7 + 2 => 9 \n 1 + 0 =>”）作为输入提示来调整GPT-2。

## 束搜索解码

束搜索并非在每一步都选择概率最高的词元，而是保留概率最高的前 $b$ 个候选词元，其中 $b$ 被称为 *束* 或 *部分假设* 的数量。下一组束的选择方式是：考虑现有束集合所有可能的词元扩展，并从中选出概率最高的 $b$ 个扩展。这个过程会重复进行，直到达到最大长度或遇到 EOS 词元，然后根据对数概率对 $b$ 个束进行排序，选出最可能的序列。图 5-4 展示了一个束搜索的示例。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_180_0.png)

为什么我们使用对数概率而不是概率本身来评估序列？原因之一是，计算序列 $P(y_1, y_2, ..., y_t | x)$ 的总概率需要计算条件概率 $P(y_t | y_{<t}, x)$ 的 *乘积*。由于每个条件概率通常是一个介于 $[0, 1]$ 之间的较小数字，它们的乘积很容易导致总概率过小，从而引发下溢。这意味着计算机无法再精确表示计算结果。例如，假设我们有一个包含 $t = 1024$ 个词元的序列，并且我们乐观地假设每个词元的概率为 0.5。该序列的总概率是一个极其微小的数字：

```
0.5 ** 1024

5.562684646268003e-309
```

这会导致数值不稳定，因为我们遇到了下溢问题。我们可以通过计算一个相关项——对数概率来避免这个问题。如果我们对联合概率和条件概率取对数，那么借助对数的乘积法则，我们可以得到：

$\log P(y_1, ..., y_t | x) = \sum_{t=1}^{N} \log P(y_t | y_{<t}, x)$

换句话说，我们之前看到的概率乘积变成了对数概率的和，这大大降低了遇到数值不稳定的可能性。例如，计算与之前相同示例的对数概率得到：

```
import numpy as np

sum([np.log(0.5)] * 1024)

-709.7827128933695
```

这是一个我们可以轻松处理的数字，而且这种方法对于更小的数字也同样有效。由于我们只想比较相对概率，我们可以直接使用对数概率进行比较。

让我们计算并比较贪婪搜索和束搜索生成的文本的对数概率，看看束搜索是否能提高整体概率。由于 🤗 Transformers 模型返回的是给定输入词元后下一个词元的未归一化 logits，我们首先需要对 logits 进行归一化，为序列中的每个词元创建整个词汇表上的概率分布。然后，我们需要只选择序列中实际出现的词元概率。以下函数实现了这些步骤：

```
import torch.nn.functional as F

def log_probs_from_logits(logits, labels):
    logp = F.log_softmax(logits, dim=-1)
    logp_label = torch.gather(logp, 2, labels.unsqueeze(2)).squeeze(-1)
    return logp_label
```

这给出了单个词元的对数概率，因此要获得序列的总对数概率，我们只需将每个词元的对数概率相加：

```
def sequence_logprob(model, labels, input_len=0):
    with torch.no_grad():
        output = model(labels)
        log_probs = log_probs_from_logits(
            output.logits[:, :-1, :], labels[:, 1:])
        seq_log_prob = torch.sum(log_probs[:, input_len:])
    return seq_log_prob.cpu().numpy()
```

请注意，我们忽略了输入序列的对数概率，因为它们不是由模型生成的。我们还可以看到，对齐 logits 和标签很重要；由于模型预测的是下一个词元，我们无法获得第一个标签的 logits，并且我们不需要最后一个 logits，因为我们没有它的真实词元。

让我们使用这些函数首先计算贪婪解码器在 OpenAI 提示上的序列对数概率：

```
logp = sequence_logprob(model, output_greedy, input_len=len(input_ids[0]))
print(tokenizer.decode(output_greedy[0]))
print(f"\nlog-prob: {logp:.2f}")
```

在一个令人震惊的发现中，科学家们在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

来自加州大学戴维斯分校和科罗拉多大学博尔德分校的研究人员当时正在进行一项关于安第斯云雾林的研究，那里是珍稀云雾林树种的家园。

研究人员惊讶地发现，这些独角兽能够相互交流，甚至能与人类交流。

研究人员惊讶地发现，这些独角兽能够

log-prob: -87.43

现在让我们将其与使用束搜索生成的序列进行比较。要使用 `generate()` 函数激活束搜索，我们只需通过 `num_beams` 参数指定束的数量。我们选择的束越多，结果可能越好；然而，生成过程会变得慢得多，因为我们为每个束生成并行序列：

```
output_beam = model.generate(input_ids, max_length=max_length, num_beams=5,
                            do_sample=False)
logp = sequence_logprob(model, output_beam, input_len=len(input_ids[0]))
print(tokenizer.decode(output_beam[0]))
print(f"\nlog-prob: {logp:.2f}")
```

在一个令人震惊的发现中，科学家们在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

这一发现是由加州大学圣克鲁兹分校和国家地理学会的一个科学家团队做出的。

科学家们当时正在对安第斯山脉进行研究，这时他们发现了一群独角兽生活在一个偏远、此前未被探索的山谷中。更让研究人员惊讶的是，这些独角兽能说一口流利的英语

log-prob: -55.23

我们可以看到，与简单的贪婪解码相比，束搜索得到了更好的对数概率（越高越好）。然而，我们也可以看到束搜索也存在文本重复的问题。解决这个问题的一种方法是使用 `no_repeat_ngram_size` 参数施加 *n*-gram 惩罚，该参数会跟踪已出现的 *n*-gram，并在下一个词元可能产生之前见过的 *n*-gram 时，将其概率设为零：

```
output_beam = model.generate(input_ids, max_length=max_length, num_beams=5,
                            do_sample=False, no_repeat_ngram_size=2)
logp = sequence_logprob(model, output_beam, input_len=len(input_ids[0]))
print(tokenizer.decode(output_beam[0]))
print(f"\nlog-prob: {logp:.2f}")
```

在一个令人震惊的发现中，科学家们在安第斯山脉一个偏远、此前未被探索的山谷中发现了一群独角兽。更让研究人员惊讶的是，这些独角兽能说一口流利的英语。

这一发现是由加州大学圣克鲁兹分校和国家地理学会的一个科学家团队做出的。

根据一份新闻稿，科学家们当时正在对该地区进行调查，这时他们遇到了这群独角兽。他们惊讶地发现，尽管以前从未亲眼见过独角兽，但他们能够用英语与这些动物交流。研究人员

log-prob: -93.12

这还不错！我们成功地阻止了重复，并且我们可以看到，尽管得分较低，但文本仍然连贯。带有 *n*-gram 惩罚的束搜索是在专注于高概率词元（通过束搜索）和减少重复（通过 *n*-gram 惩罚）之间找到平衡的好方法，它通常用于摘要或机器翻译等事实正确性很重要的应用中。当事实正确性不如生成输出的多样性重要时，例如在开放域闲聊或故事生成中，另一种在减少重复的同时提高多样性的替代方法是使用采样。让我们通过考察几种最常见的采样方法来结束我们对文本生成的探索。

## 采样方法

最简单的采样方法是在每个时间步，从模型输出在整个词汇表上的概率分布中随机采样：

P ( y t = w i | y <t , x ) = softmax ( z t,i ) = exp(z t,i ) ∑ j=1 |V| exp(z t,j )

其中 | V | 表示词汇表的基数。我们可以通过添加一个温度参数 T 来轻松控制输出的多样性，该参数在进行 softmax 之前对 logits 进行缩放：

P ( y t = w i | y <t , x ) = exp(z t,i /T) ∑ j=1 |V| exp(z t,j /T)

通过调整 T，我们可以控制概率分布的形状。⁵ 当 T ≪ 1 时，分布变得尖锐，集中在原点附近，稀有 token 被抑制。另一方面，当 T ≫ 1 时，分布变得平坦，每个 token 变得同等可能。温度对 token 概率的影响如图 5-5 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_183_0.png)

为了了解如何使用温度来影响生成的文本，让我们通过在 generate() 函数中设置温度参数为 T = 2 来进行采样（我们将在下一节解释 top_k 参数的含义）：

```
output_temp = model.generate(input_ids, max_length=max_length, do_sample=True,
                           temperature=2.0, top_k=0)
print(tokenizer.decode(output_temp[0]))
```

In a shocking finding, scientist discovered a herd of unicorns living in a remote, previously unexplored valley, in the Andes Mountains. Even more surprising to the researchers was the fact that the unicorns spoke perfect English.

While the station aren protagonist receive Pengala nostalgiates tidbitRegarding
Jenny loclonju AgreementCON irrational �rite Continent seaf A jer Turner
Dorbecue WILL Pumpkin mere Thatvernuildagain YoAniamond disse *
Runewitingkusstemporop});b zo coachinginventorymodules deflation press
Vaticanpres Wrestling chargesThingscureddong Ty physician PET KimBi66 graz Oz
at aff da temporou MD6 radi iter

我们可以清楚地看到，高温度产生了大部分是乱码的文本；通过强调稀有 token，我们导致模型创建了奇怪的语法和不少编造的词！让我们看看如果降低温度会发生什么：

```
output_temp = model.generate(input_ids, max_length=max_length, do_sample=True,
                           temperature=0.5, top_k=0)
print(tokenizer.decode(output_temp[0]))
```

In a shocking finding, scientist discovered a herd of unicorns living in a remote, previously unexplored valley, in the Andes Mountains. Even more surprising to the researchers was the fact that the unicorns spoke perfect English.

The scientists were searching for the source of the mysterious sound, which was making the animals laugh and cry.

The unicorns were living in a remote valley in the Andes mountains

'When we first heard the noise of the animals, we thought it was a lion or a tiger,' said Luis Guzman, a researcher from the University of Buenos Aires, Argentina.

'But when

这明显更加连贯，甚至包含了来自另一所大学的引述，将发现归功于他们！我们可以从温度中得出的主要教训是，它允许我们控制样本的质量，但连贯性（低温度）和多样性（高温度）之间总是存在权衡，需要根据具体用例进行调整。

另一种调整连贯性和多样性之间权衡的方法是截断词汇表的分布。这允许我们使用温度自由调整多样性，但在一个更有限的范围内，排除在上下文中过于奇怪的词（即低概率词）。主要有两种方法可以做到这一点：top-k 和 nucleus（或 top-p）采样。让我们来看看。

## Top-k 和 Nucleus 采样

Top-k 和 nucleus（top-p）采样是使用温度的两种流行替代方案或扩展。在这两种情况下，基本思想都是限制我们在每个时间步可以采样的可能 token 的数量。为了了解这是如何工作的，让我们首先可视化模型在 T = 1 时输出的累积概率分布，如图 5-6 所示。

让我们仔细分析这些图表，因为它们包含大量信息。在上图中，我们可以看到 token 概率的直方图。它在 10 -8 附近有一个峰值，在 10 -4 附近有第二个较小的峰值，随后急剧下降，只有少数 token 的概率在 10 -2 和 10 -1 之间。查看此图，我们可以看到选择概率最高的 token（在 10 -1 处的孤立条）的概率是十分之一。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_185_0.png)

图 5-6。下一个 token 预测的概率分布（上）和按概率降序排列的 token 累积分布（下）

在下图中，我们按概率降序排列 token，并计算了前 10,000 个 token 的累积和（GPT-2 的词汇表中总共有 50,257 个 token）。曲线表示选择任何前面 token 的概率。例如，选择概率最高的 1,000 个 token 中任何一个的概率大约是 96%。我们看到概率迅速上升到 90% 以上，但只有在几千个 token 之后才饱和到接近 100%。该图显示，有百分之一的机会不会选择任何甚至不在前 2,000 名中的 token。

尽管这些数字乍一看可能很小，但它们变得很重要，因为我们在生成文本时每个 token 采样一次。因此，即使只有百分之一或千分之一的机会，如果我们采样数百次，就有很大的机会在某个时刻选择一个不太可能的 token——而在采样时选择这样的 token 会严重影响生成文本的质量。因此，我们通常希望避免这些非常不可能的 token。这就是 top-k 和 top-p 采样发挥作用的地方。

top-k 采样背后的思想是通过仅从概率最高的 *k* 个 token 中采样来避免低概率选择。这在分布的长尾上设置了一个固定的截断，并确保我们只从可能的选择中采样。回到图 5-6，top-k 采样等同于定义一条垂直线，并从左侧的 token 中采样。同样，generate() 函数提供了一种简单的方法，通过 top_k 参数来实现这一点：

```
output_topk = model.generate(input_ids, max_length=max_length, do_sample=True,
                            top_k=50)
print(tokenizer.decode(output_topk[0]))
```

In a shocking finding, scientist discovered a herd of unicorns living in a remote, previously unexplored valley, in the Andes Mountains. Even more surprising to the researchers was the fact that the unicorns spoke perfect English.

The wild unicorns roam the Andes Mountains in the region of Cajamarca, on the border with Argentina (Picture: Alamy/Ecole Nationale Supérieure d'Histoire Naturelle)

The researchers came across about 50 of the animals in the valley. They had lived in such a remote and isolated area at that location for nearly a thousand years that

这可以说是迄今为止我们生成的最像人类的文本。但我们如何选择 *k* 呢？*k* 的值是手动选择的，并且对于序列中的每个选择都是相同的，与实际的输出分布无关。我们可以通过查看一些文本质量指标来找到一个好的 *k* 值，我们将在下一章中探讨——但这种固定的截断可能并不令人满意。

另一种方法是使用*动态*截断。使用 nucleus 或 top-p 采样，我们不是选择一个固定的截断值，而是设置一个截断的条件。这个条件是当选择中达到某个概率质量时。假设我们将该值设置为 95%。然后我们按概率降序排列所有 token，并从列表顶部开始逐个添加 token，直到所选 token 的概率之和为 95%。回到图 5-6，*p* 的值在概率累积和图上定义了一条水平线，我们只从该线以下的 token 中采样。根据输出分布，这可能只是一个（非常可能的）token 或一百个（更同等可能的）token。此时，您可能不会惊讶 generate() 函数也提供了一个参数来激活 top-p 采样。让我们试试：

```
output_topp = model.generate(input_ids, max_length=max_length, do_sample=True,
                            top_p=0.90)
print(tokenizer.decode(output_topp[0]))
```

In a shocking finding, scientist discovered a herd of unicorns living in a remote, previously unexplored valley, in the Andes Mountains. Even more surprising to the researchers was the fact that the unicorns spoke perfect English.

The scientists studied the DNA of the animals and came to the conclusion that这群动物是大约5万年前生活在阿根廷的一个史前种群的后代。

根据科学分析，第一批迁移到南美洲的人类是在最后一个冰河时代结束后，从南非和澳大利亚迁徙到安第斯山脉的。

自迁徙以来，这些动物一直在适应环境。

Top-p采样也生成了一个连贯的故事，这次还加入了一个关于从澳大利亚迁徙到南美洲的新情节。你甚至可以结合两种采样方法，取长补短。设置`top_k=50`和`top_p=0.9`对应于从最多50个词元的池中，选择概率质量为90%的词元的规则。

> 注意
我们也可以在使用采样时应用束搜索。我们不必贪婪地选择下一批候选词元，而是可以对它们进行采样，并以同样的方式构建束。

## 哪种解码方法最好？

不幸的是，没有普遍“最好”的解码方法。哪种方法最好取决于你生成文本的任务性质。如果你希望你的模型执行精确的任务，如算术或回答特定问题，那么你应该降低温度或使用确定性方法，如贪心搜索结合束搜索，以保证得到最可能的答案。如果你希望模型生成更长的文本，甚至有点创意，那么你应该切换到采样方法，提高温度或使用top-k和核采样的混合。

## 结论

在本章中，我们探讨了文本生成，这是一个与我们之前遇到的NLU任务非常不同的任务。生成文本至少需要每个生成的词元进行一次前向传播，如果使用束搜索则需要更多。这使得文本生成在计算上要求很高，需要合适的基础设施来大规模运行文本生成模型。此外，一个良好的解码策略，将模型的输出概率转换为离散词元，可以提高文本质量。找到最佳的解码策略需要一些实验和对生成文本的主观评估。

然而，在实践中，我们不想仅仅基于直觉来做这些决定！与其他NLP任务一样，我们应该选择一个能反映我们想要解决的问题的模型性能指标。毫不奇怪，有各种各样的选择，我们将在下一章遇到最常见的几种，届时我们将了解如何训练和评估一个文本摘要模型。或者，如果你等不及想学习如何从头训练一个GPT类型的模型，你可以直接跳到第10章，我们在那里收集一个大型代码数据集，然后在其上训练一个自回归语言模型。

1.  这个例子来自OpenAI关于GPT-2的博客文章。
2.  然而，正如Delip Rao指出的，Meena是否打算讲冷笑话是一个微妙的问题。
3.  如果你的机器内存不足，你可以通过将`model_name = "gpt-xl"`替换为`model_name = "gpt"`来加载一个更小的GPT-2版本。
4.  N.S. Keskar等人，“CTRL：用于可控生成的条件Transformer语言模型”，（2019年）。
5.  如果你懂一些物理学，你可能会认出它与玻尔兹曼分布有惊人的相似之处。

# 第6章 摘要

在某个时候，你可能需要总结一份文档，无论是研究文章、财务收益报告还是一系列电子邮件。仔细想想，这需要一系列能力，比如理解长段落、推理内容，以及生成流畅的文本，该文本需包含原始文档的主要主题。此外，准确总结一篇新闻文章与总结一份法律合同非常不同，因此能够做到这一点需要高度的领域泛化能力。由于这些原因，文本摘要对于神经语言模型（包括Transformer）来说是一项艰巨的任务。尽管存在这些挑战，文本摘要为领域专家提供了显著加快其工作流程的前景，并被企业用于精炼内部知识、总结合同、自动生成社交媒体发布内容等。

为了帮助你理解其中的挑战，本章将探讨如何利用预训练的Transformer来总结文档。摘要是经典的序列到序列（seq2seq）任务，有输入文本和目标文本。正如我们在[第1章](#)中看到的，这是编码器-解码器Transformer擅长的领域。

在本章中，我们将构建自己的编码器-解码器模型，将多人之间的对话浓缩成一个简洁的摘要。但在我们开始之前，让我们先看看摘要的经典数据集之一：CNN/DailyMail语料库。

## CNN/DailyMail数据集

CNN/DailyMail数据集包含约30万对新闻文章及其对应的摘要，这些摘要是从CNN和DailyMail附加在文章上的要点中整理出来的。该数据集的一个重要方面是摘要是*抽象的*而不是*抽取的*，这意味着它们由新句子组成，而不是简单的摘录。该数据集可在Hub上获取；我们将使用3.0.0版本，这是一个为摘要任务设置的非匿名版本。我们可以像第4章中看到的那样，使用`version`关键字来选择版本。那么，让我们深入了解一下：

```python
from datasets import load_dataset

dataset = load_dataset("cnn_dailymail", version="3.0.0")
print(f"Features: {dataset['train'].column_names}")
```

Features: ['article', 'highlights', 'id']

该数据集有三列：`article`包含新闻文章，`highlights`包含摘要，`id`用于唯一标识每篇文章。让我们看一篇文章的摘录：

```python
sample = dataset["train"][1]
print(f"""
Article (excerpt of 500 characters, total length: {len(sample["article"])}):
""")
print(sample["article"][:500])
print(f"\nSummary (length: {len(sample['highlights'])}):")
print(sample["highlights"])
```

Article (excerpt of 500 characters, total length: 3192):

(CNN) -- Usain Bolt rounded off the world championships Sunday by claiming his third gold in Moscow as he anchored Jamaica to victory in the men's 4x100m relay. The fastest man in the world charged clear of United States rival Justin Gatlin as the Jamaican quartet of Nesta Carter, Kemar Bailey-Cole, Nickel Ashmeade and Bolt won in 37.36 seconds. The U.S finished second in 37.56 seconds with Canada taking the bronze after Britain were disqualified for a faulty handover. The 26-year-old Bolt has n

Summary (length: 180):

Usain Bolt wins third gold of world championship .
Anchors Jamaica to 4x100m relay victory .
Eighth gold at the championships for Bolt .
Jamaica double up in women's 4x100m relay .

我们看到，与目标摘要相比，文章可能非常长；在这个特定案例中，差异是17倍。长文章对大多数Transformer模型构成了挑战，因为上下文大小通常限制在1000个词元左右，相当于几段文本。处理摘要任务的标准但粗糙的方法是简单地截断超出模型上下文大小的文本。显然，文本末尾可能有对摘要很重要的信息，但目前我们需要接受模型架构的这个限制。

## 文本摘要流水线

让我们通过首先定性地查看前面示例的输出，来看看一些最受欢迎的Transformer摘要模型的表现如何。尽管我们将探索的模型架构具有不同的最大输入大小，但让我们将输入文本限制在2000个字符，以便所有模型具有相同的输入，从而使输出更具可比性：

```python
sample_text = dataset["train"][1]["article"][:2000]
### 我们将在一个字典中收集每个模型生成的摘要
summaries = {}
```

摘要的一个惯例是用换行符分隔摘要句子。我们可以在每个句号后添加一个换行符，但这个简单的启发式方法对于像“U.S.”或“U.N.”这样的字符串会失败。自然语言工具包（NLTK）包包含一个更复杂的算法，可以区分句子的结尾和缩写中出现的标点符号：

```python
import nltk
from nltk.tokenize import sent_tokenize

nltk.download("punkt")

string = "The U.S. are a country. The U.N. is an organization."
sent_tokenize(string)
```

['The U.S. are a country.', 'The U.N. is an organization.']

> 警告
在接下来的几节中，我们将加载几个大型模型。如果你内存不足，你可以用较小的检查点（例如，“gpt”、“t5-small”）替换大型模型，或者跳过本节，直接跳到“在CNN/DailyMail数据集上评估PEGASUS”。

## 摘要基线

一个常见的新闻文章摘要基线是直接取文章的前三句话。使用NLTK的句子分词器，我们可以轻松实现这样的基线：

```python
def three_sentence_summary(text):
    return "\n".join(sent_tokenize(text)[:3])

summaries["baseline"] = three_sentence_summary(sample_text)
```

## GPT-2

我们在第5章已经看到，GPT-2如何根据给定的提示生成文本。该模型的一个令人惊讶的特性是，我们也可以通过简单地在输入文本末尾附加“TL;DR”来使用它生成摘要。表达式“TL;DR”（太长；没读）经常在Reddit等平台上使用，表示长帖子的简短版本。我们将通过使用🤗 Transformers的pipeline()函数重新创建原始论文的流程来开始我们的摘要实验。¹ 我们创建一个文本生成管道并加载大型GPT-2模型：

```python
from transformers import pipeline, set_seed

set_seed(42)
pipe = pipeline("text-generation", model="gpt2-xl")
gpt2_query = sample_text + "\nTL;DR:\n"
pipe_out = pipe(gpt2_query, max_length=512, clean_up_tokenization_spaces=True)
summaries["gpt2"] = "\n".join(
    sent_tokenize(pipe_out[0]["generated_text"][len(gpt2_query) :]))
```

这里我们只是通过切掉输入查询来存储生成文本的摘要，并将结果保存在Python字典中以供后续比较。

## T5

接下来让我们尝试T5转换器。正如我们在第3章所看到的，该模型的开发者对NLP中的迁移学习进行了全面研究，并发现他们可以通过将所有任务表述为文本到文本任务来创建一个通用的转换器架构。T5检查点是在无监督数据（用于重构被遮蔽的词）和多个任务的监督数据（包括摘要）的混合数据上训练的。因此，这些检查点可以直接用于执行摘要，而无需微调，只需使用预训练期间使用的相同提示。在这个框架中，模型用于总结文档的输入格式是“summarize: <ARTICLE>”，对于翻译则类似于“translate English to German: <TEXT>”。如图6-1所示，这使得T5极其通用，并允许你使用单个模型解决许多任务。

我们可以直接使用pipeline()函数加载T5进行摘要，该函数还负责将输入格式化为文本到文本格式，因此我们不需要在它们前面加上“summarize”：

```python
pipe = pipeline("summarization", model="t5-large")
pipe_out = pipe(sample_text)
summaries["t5"] = "\n".join(sent_tokenize(pipe_out[0]["summary_text"]))
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_196_0.png)

## BART

BART也使用编码器-解码器架构，并被训练来重构损坏的输入。它结合了BERT和GPT-2的预训练方案。² 我们将使用facebook/bart-large-cnn检查点，该检查点已在CNN/DailyMail数据集上专门进行了微调：

```python
pipe = pipeline("summarization", model="facebook/bart-large-cnn")
pipe_out = pipe(sample_text)
summaries["bart"] = "\n".join(sent_tokenize(pipe_out[0]["summary_text"]))
```

## PEGASUS

与BART类似，PEGASUS是一个编码器-解码器转换器。³ 如图6-2所示，其预训练目标是预测多句子文本中被遮蔽的句子。作者认为，预训练目标越接近下游任务，其效果就越好。为了找到一个比通用语言建模更接近摘要的预训练目标，他们在一个非常大的语料库中自动识别出包含其周围段落大部分内容的句子（使用摘要评估指标作为内容重叠的启发式方法），并预训练PEGASUS模型来重构这些句子，从而获得了用于文本摘要的最先进模型。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_198_0.png)

这个模型有一个用于换行符的特殊标记，这就是为什么我们不需要sent_tokenize()函数：

```python
pipe = pipeline("summarization", model="google/pegasus-cnn_dailymail")
pipe_out = pipe(sample_text)
summaries["pegasus"] = pipe_out[0]["summary_text"].replace(".<n>", "\n")
```

## 比较不同的摘要

现在我们已经用四个不同的模型生成了摘要，让我们来比较一下结果。请记住，有一个模型根本没有在数据集上训练过（GPT-2），一个模型在此任务以及其他任务上进行了微调（T5），还有两个模型专门在此任务上进行了微调（BART和PEGASUS）。让我们看看这些模型生成的摘要：

```python
print("GROUND TRUTH")
print(dataset["train"][1]["highlights"])
print("")

for model_name in summaries:
    print(model_name.upper())
    print(summaries[model_name])
    print("")
```

GROUND TRUTH
Usain Bolt wins third gold of world championship .
Anchors Jamaica to 4x100m relay victory .
Eighth gold at the championships for Bolt .
Jamaica double up in women's 4x100m relay .

BASELINE
(CNN) -- Usain Bolt rounded off the world championships Sunday by claiming his third gold in Moscow as he anchored Jamaica to victory in the men's 4x100m relay.
The fastest man in the world charged clear of United States rival Justin Gatlin as the Jamaican quartet of Nesta Carter, Kemar Bailey-Cole, Nickel Ashmeade and Bolt won in 37.36 seconds.
The U.S finished second in 37.56 seconds with Canada taking the bronze after Britain were disqualified for a faulty handover.

GPT2
Nesta, the fastest man in the world.
Gatlin, the most successful Olympian ever.
Kemar, a Jamaican legend.
Shelly-Ann, the fastest woman ever.
Bolt, the world's greatest athlete.
The team sport of pole vaulting

T5
usain bolt wins his third gold medal of the world championships in the men's 4x100m relay .
the 26-year-old anchored Jamaica to victory in the event in the Russian capital .
he has now collected eight gold medals at the championships, equaling the record .

BART
Usain Bolt wins his third gold of the world championships in Moscow.
Bolt anchors Jamaica to victory in the men's 4x100m relay.
The 26-year-old has now won eight gold medals at world championships.
Jamaica's women also win gold in the relay, beating France in the process.

PEGASUS
Usain Bolt wins third gold of world championships.
Anchors Jamaica to victory in men's 4x100m relay.
Eighth gold at the championships for Bolt.
Jamaica also win women's 4x100m relay .

通过观察模型输出，我们首先注意到GPT-2生成的摘要与其他模型有很大不同。它没有给出文本的摘要，而是总结了人物。GPT-2模型经常“产生幻觉”或捏造事实，因为它没有被明确训练来生成真实的摘要。例如，在撰写本文时，Nesta并不是世界上最快的人，而是排在第九位。将其他三个模型的摘要与标准答案进行比较，我们看到有显著的重叠，其中PEGASUS的输出具有最惊人的相似性。

既然我们已经检查了几个模型，让我们试着决定在生产环境中使用哪一个。所有四个模型似乎都提供了质量上合理的结果，我们可以生成更多示例来帮助我们决定。然而，这不是确定最佳模型的系统方法！理想情况下，我们会定义一个指标，在某个基准数据集上为所有模型测量它，并选择性能最好的那个。但是，你如何为文本生成定义一个指标呢？我们见过的标准指标，如准确率、召回率和精确率，并不容易应用到这个任务上。对于每个由人类编写的“黄金标准”摘要，其他几十个使用同义词、释义或稍有不同的方式来表述事实的摘要可能同样可以接受。

在下一节中，我们将探讨一些为衡量生成文本质量而开发的常见指标。

## 衡量生成文本的质量

良好的评估指标至关重要，因为我们不仅在训练模型时使用它们来衡量性能，在后续的生产环境中也是如此。如果指标不佳，我们可能无法察觉模型性能的下降；如果指标与业务目标不一致，我们可能无法创造任何价值。

衡量文本生成任务的性能并不像情感分析或命名实体识别等标准分类任务那样简单。以翻译为例；给定一个英文句子“I love dogs!”并将其翻译成西班牙语，可能存在多种有效的可能性，例如“¡Me encantan los perros!”或“¡Me gustan los perros!”。简单地检查与参考翻译的精确匹配并非最优；即使是人类在这样的指标上表现也会不佳，因为我们每个人写文本的方式都略有不同（甚至同一个人在一天中的不同时间或一年中的不同时间写法也不同！）。幸运的是，存在替代方案。

用于评估生成文本的两个最常见指标是BLEU和ROUGE。让我们看看它们是如何定义的。

## BLEU

BLEU的思想很简单：⁴ 我们不是查看生成文本中有多少标记与参考文本标记完美对齐，而是查看单词或*n*-gram。BLEU是一个基于精确率的指标，这意味着当我们比较两个文本时，我们计算生成文本中出现在参考文本中的单词数量，并将其除以生成文本的长度。

然而，这种朴素的精确率存在问题。假设生成文本只是重复同一个单词，而这个单词也出现在参考文本中。如果它重复的次数与参考文本的长度相同，那么我们将获得完美的精确率！因此，BLEU论文的作者引入了一个轻微的修改：一个单词只被计算它在参考文本中出现的次数。为了说明这一点，假设我们有参考文本“the cat is on the mat”和生成文本“the the the the the the”。

从这个简单的例子中，我们可以计算精确率值如下：

p vanilla = 6/6

p mod = 2/6

我们可以看到，简单的修正产生了一个合理得多的值。现在让我们扩展这一点，不仅查看单个单词，还查看*n*-gram。假设我们有一个生成的句子snt，我们想将其与参考句子snt'进行比较。我们提取所有可能的*n*-gram（度数为*n*），并进行计数以获得精确率p_n：

p_n = ∑_{n-gram∈snt'} Count_clip(n-gram) / ∑_{n-gram∈snt} Count(n-gram)

为了避免奖励重复的生成，分子中的计数被截断。这意味着一个*n*-gram的出现次数被限制在它在参考句子中出现的次数。还要注意，在这个方程中句子的定义不是很严格，如果你有一个跨越多个句子的生成文本，你会将其视为一个句子。

通常，我们在测试集中有多个样本需要评估，因此我们需要稍微扩展方程，对语料库$C$中的所有样本求和：

$p_n = \sum_{\text{snt} \in C} \sum_{\text{n-gram} \in \text{snt}} \text{Count}_{\text{clip}}(\text{n-gram}) / \sum_{\text{snt} \in C} \sum_{\text{n-gram} \in \text{snt}} \text{Count}(\text{n-gram})$

我们快完成了。由于我们不考虑召回率，所有短但精确的生成序列与较长的句子相比具有优势。因此，精确率分数偏向于较短的生成。为了补偿这一点，BLEU的作者引入了一个额外的项，即*简短惩罚*：

$BR = \min(1, e^{1 - \ell_{\text{ref}} / \ell_{\text{gen}}})$

通过取最小值，我们确保这个惩罚永远不会超过1，并且当生成文本的长度$\ell_{\text{gen}}$小于参考文本的长度$\ell_{\text{ref}}$时，指数项会指数级变小。此时你可能会问，为什么我们不直接使用像$F_1$分数这样的东西来同时考虑召回率呢？答案是，在翻译数据集中通常有多个参考句子，而不仅仅是一个，所以如果我们也测量召回率，我们会激励使用所有参考句子中所有单词的翻译。因此，最好在翻译中寻找高精确率，并确保翻译和参考具有相似的长度。

最后，我们可以将所有内容组合起来，得到BLEU分数的方程：

$\text{BLEU-N} = BR \times \prod_{n=1}^{N} p_n^{1/N}$

最后一项是直到$n$-gram $N$的修正精确率的几何平均值。在实践中，通常报告BLEU-4分数。然而，你可能已经看到这个指标有许多局限性；例如，它不考虑同义词，并且推导过程中的许多步骤看起来像是临时且相当脆弱的启发式方法。你可以在Rachel Tatman的博客文章“[Evaluating Text Output in NLP: BLEU at Your Own Risk](https://rachel-tatman.medium.com/evaluating-text-output-in-nlp-bleu-at-your-own-risk-943d7c4f57cd)”中找到关于BLEU缺陷的精彩阐述。

总的来说，文本生成领域仍在寻找更好的评估指标，寻找克服BLEU等指标局限性的方法是一个活跃的研究领域。BLEU指标的另一个弱点是它期望文本已经被标记化。如果不使用完全相同的文本标记化方法，这可能导致结果不同。SacreBLEU指标通过内部化标记化步骤来解决这个问题；因此，它是基准测试的首选指标。

我们现在已经研究了一些理论，但我们真正想做的是为一些生成文本计算分数。这是否意味着我们需要在Python中实现所有这些逻辑？别担心，🤗 Datasets也提供了指标！加载指标就像加载数据集一样：

```python
from datasets import load_metric

bleu_metric = load_metric("sacrebleu")
```

bleu_metric对象是Metric类的一个实例，其工作方式类似于聚合器：你可以使用add()添加单个实例，或者通过add_batch()添加整个批次。一旦你添加了所有需要评估的样本，然后调用compute()，指标就会被计算。这返回一个包含多个值的字典，例如每个n-gram的精确率、长度惩罚以及最终的BLEU分数。让我们看看之前的例子：

```python
import pandas as pd
import numpy as np

bleu_metric.add(
    prediction="the the the the the the", reference=["the cat is on the mat"])
results = bleu_metric.compute(smooth_method="floor", smooth_value=0)
results["precisions"] = [np.round(p, 2) for p in results["precisions"]]
pd.DataFrame.from_dict(results, orient="index", columns=["Value"])
```

| | Value |
|---|---|
| score | 0.0 |
| counts | [2, 0, 0, 0] |
| totals | [6, 5, 4, 3] |
| precisions | [33.33, 0.0, 0.0, 0.0] |
| bp | 1.0 |
| sys_len | 6 |
| ref_len | 6 |

> 注意

即使有多个参考翻译，BLEU分数也适用。这就是为什么reference作为列表传递。为了使指标在*n*-gram中为零计数时更平滑，BLEU集成了修改精确率计算的方法。一种方法是在分子上添加一个常数。这样，缺失的*n*-gram不会导致分数自动变为零。为了说明这些值，我们通过设置smooth_value=0将其关闭。

我们可以看到1-gram的精确率确实是2/6，而2/3/4-gram的精确率都是0。（有关各个指标的更多信息，如counts和bp，请参见[SacreBLEU仓库](https://github.com/mjpost/sacrebleu)。）这意味着几何平均值为零，因此BLEU分数也为零。让我们看另一个预测几乎正确的例子：

```python
bleu_metric.add(
    prediction="the cat is on mat", reference=["the cat is on the mat"])
results = bleu_metric.compute(smooth_method="floor", smooth_value=0)
results["precisions"] = [np.round(p, 2) for p in results["precisions"]]
pd.DataFrame.from_dict(results, orient="index", columns=["Value"])
```

| | Value |
|---|---|
| score | 57.893007 |
| counts | [5, 3, 2, 1] |
| totals | [5, 4, 3, 2] |
| precisions | [100.0, 75.0, 66.67, 50.0] |
| bp | 0.818731 |
| sys_len | 5 |
| ref_len | 6 |

我们观察到精确率分数要好得多。预测中的1-gram全部匹配，只有在精确率分数中我们才看到有些不对劲。对于4-gram，只有两个候选，["the", "cat", "is", "on"]和["cat", "is", "on", "mat"]，其中最后一个不匹配，因此精确率为0.5。

BLEU 分数广泛用于评估文本，尤其是在机器翻译领域，因为精确的翻译通常比包含所有可能且恰当词汇的翻译更受青睐。

在其他应用中，例如文本摘要，情况则有所不同。在那里，我们希望生成的文本包含所有重要信息，因此我们更看重高召回率。这正是 ROUGE 分数通常被使用的场景。

## ROUGE

ROUGE 分数是专门为文本摘要等应用开发的，在这些应用中，高召回率比单纯的精确率更重要。⁵ 其方法与 BLEU 分数非常相似，都是查看不同的 *n*-gram 并比较它们在生成文本和参考文本中的出现情况。区别在于，ROUGE 检查的是参考文本中有多少 *n*-gram 也出现在生成文本中。而对于 BLEU，我们查看的是生成文本中有多少 *n*-gram 出现在参考文本中，因此我们可以复用精确率公式，只需稍作修改，即在分母中计算参考 *n*-gram 在生成文本中的（未截断的）出现次数：

ROUGE-N = Σ snt’∈C Σ n-gram∈snt ' Count match (n-gram) Σ snt’∈C Σ n-gram∈snt ' Count(n-gram)

这是 ROUGE 的原始提案。随后，研究人员发现完全移除精确率可能会产生强烈的负面影响。回到不带截断计数的 BLEU 公式，我们也可以测量精确率，然后可以将精确率和召回率的 ROUGE 分数结合成调和平均数，得到一个 *F*₁ 分数。这个分数是如今通常报告的 ROUGE 指标。

ROUGE 中还有一个单独的分数用于测量最长公共子串，称为 ROUGE-L。最长公共子串可以为任何一对字符串计算。例如，“abab”和“abc”的最长公共子串是“ab”，其长度为 2。如果我们想比较两个样本之间的这个值，我们需要以某种方式对其进行归一化，否则较长的文本会占优势。为此，ROUGE 的发明者提出了一个类似 F 分数的方案，其中最长公共子串用参考文本和生成文本的长度进行归一化，然后将两个归一化分数混合在一起：

R LCS = LCS(X,Y) m

P LCS = LCS(X,Y) n

F LCS = (1+β 2 )R LCS P LCS R LCS +βP LCS , 其中 β = P LCS / R LCS

这样，最长公共子串分数就得到了适当的归一化，可以在不同样本之间进行比较。在 🤗 Datasets 的实现中，计算了两种 ROUGE 变体：一种是按句子计算分数并为摘要取平均值（ROUGE-L），另一种是直接在整个摘要上计算（ROUGE-Lsum）。

我们可以如下加载该指标：

```
rouge_metric = load_metric("rouge")
```

我们已经用 GPT-2 和其他模型生成了一组摘要，现在我们有了一个指标来系统地比较这些摘要。让我们将 ROUGE 分数应用于模型生成的所有摘要：

```
reference = dataset["train"][1]["highlights"]
records = []
rouge_names = ["rouge1", "rouge2", "rougeL", "rougeLsum"]

for model_name in summaries:
    rouge_metric.add(prediction=summaries[model_name], reference=reference)
    score = rouge_metric.compute()
    rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
    records.append(rouge_dict)
pd.DataFrame.from_records(records, index=summaries.keys())
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| baseline | 0.303571 | 0.090909 | 0.214286 | 0.232143 |
| gpt2 | 0.187500 | 0.000000 | 0.125000 | 0.187500 |
| t5 | 0.486486 | 0.222222 | 0.378378 | 0.486486 |
| bart | 0.582278 | 0.207792 | 0.455696 | 0.506329 |
| pegasus | 0.866667 | 0.655172 | 0.800000 | 0.833333 |

> 注意
🤗 Datasets 库中的 ROUGE 指标还会计算置信区间（默认是第 5 和第 95 百分位数）。平均值存储在 `mid` 属性中，区间可以通过 `low` 和 `high` 获取。

这些结果显然不太可靠，因为我们只查看了一个样本，但我们可以比较该示例的摘要质量。表格证实了我们的观察：在我们考虑的模型中，GPT-2 表现最差。这并不奇怪，因为它是该组中唯一没有经过明确摘要训练的模型。然而，令人惊讶的是，简单的前三句基线与拥有约十亿参数的 Transformer 模型相比表现并不差！PEGASUS 和 BART 总体上是最好的模型（ROUGE 分数越高越好），但 T5 在 ROUGE-1 和最长公共子串分数上略胜一筹。这些结果将 T5 和 PEGASUS 列为最佳模型，但同样，这些结果应谨慎对待，因为我们只在一个示例上评估了模型。查看 PEGASUS 论文中的结果，我们预计 PEGASUS 在 CNN/DailyMail 数据集上会优于 T5。

让我们看看是否能用 PEGASUS 复现这些结果。

## 在 CNN/DailyMail 数据集上评估 PEGASUS

我们现在已具备所有必要条件来正式评估模型：我们有一个来自 CNN/DailyMail 的测试集数据集，一个 ROUGE 指标，以及一个摘要模型。我们只需要将这些部分组合起来。首先评估三句基线的性能：

```
def evaluate_summaries_baseline(dataset, metric,
                                column_text="article",
                                column_summary="highlights"):
    summaries = [three_sentence_summary(text) for text in dataset[column_text]]
    metric.add_batch(predictions=summaries,
                     references=dataset[column_summary])
    score = metric.compute()
    return score
```

现在我们将该函数应用于数据的一个子集。由于 CNN/DailyMail 数据集的测试部分包含大约 10,000 个样本，为所有这些文章生成摘要需要大量时间。回想第 5 章，每个生成的 token 都需要一次模型的前向传播；因此，仅为每个样本生成 100 个 token 就需要 100 万次前向传播，如果我们使用束搜索，这个数字还会乘以束的数量。为了保持计算相对快速，我们将对测试集进行子采样，改为在 1,000 个样本上运行评估。这应该能给我们一个更稳定的分数估计，同时在单个 GPU 上运行 PEGASUS 模型时能在一小时内完成：

```
test_sampled = dataset["test"].shuffle(seed=42).select(range(1000))

score = evaluate_summaries_baseline(test_sampled, rouge_metric)
rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
pd.DataFrame.from_dict(rouge_dict, orient="index", columns=["baseline"]).T
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| baseline | 0.396061 | 0.173995 | 0.245815 | 0.361158 |

分数大多比之前的示例差，但仍然优于 GPT-2 所达到的分数！现在让我们为评估 PEGASUS 模型实现相同的评估函数：

```
from tqdm import tqdm
import torch

device = "cuda" if torch.cuda.is_available() else "cpu"

def chunks(list_of_elements, batch_size):
    """Yield successive batch-sized chunks from list_of_elements."""
    for i in range(0, len(list_of_elements), batch_size):
        yield list_of_elements[i : i + batch_size]

def evaluate_summaries_pegasus(dataset, metric, model, tokenizer,
                               batch_size=16, device=device,
                               column_text="article",
                               column_summary="highlights"):
    article_batches = list(chunks(dataset[column_text], batch_size))
    target_batches = list(chunks(dataset[column_summary], batch_size))

    for article_batch, target_batch in tqdm(
        zip(article_batches, target_batches), total=len(article_batches)):

        inputs = tokenizer(article_batch, max_length=1024, truncation=True,
                           padding="max_length", return_tensors="pt")

        summaries = model.generate(input_ids=inputs["input_ids"].to(device),
                                   attention_mask=inputs["attention_mask"].to(device),
                                   length_penalty=0.8, num_beams=8, max_length=128)

        decoded_summaries = [tokenizer.decode(s, skip_special_tokens=True,
                                              clean_up_tokenization_spaces=True)
                             for s in summaries]
        decoded_summaries = [d.replace("<n>", " ") for d in decoded_summaries]
        metric.add_batch(predictions=decoded_summaries, references=target_batch)

    score = metric.compute()
    return score
```

让我们稍微解析一下这段评估代码。首先，我们将数据集分成更小的批次，以便同时处理。然后，对于每个批次，我们对输入文章进行分词，并将它们馈送到 `generate()` 函数中，使用束搜索生成摘要。我们使用了论文中提出的相同生成参数。新的 `length_penalty` 参数确保了模型不会生成过长的序列。最后，我们解码生成的文本，替换 `<n>` 标记，并将解码后的文本与参考文本一起添加到评估指标中。最后，我们计算并返回 ROUGE 分数。现在，让我们再次使用 `AutoModelForSeq2SeqLM` 类（用于序列到序列生成任务）加载模型，并对其进行评估：

```python
from transformers import AutoModelForSeq2SeqLM, AutoTokenizer

model_ckpt = "google/pegasus-cnn_dailymail"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = AutoModelForSeq2SeqLM.from_pretrained(model_ckpt).to(device)
score = evaluate_summaries_pegasus(test_sampled, rouge_metric,
                                   model, tokenizer, batch_size=8)
rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
pd.DataFrame(rouge_dict, index=["pegasus"])
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| pegasus | 0.434381 | 0.210883 | 0.307195 | 0.373231 |

这些数字与已发布的结果非常接近。这里需要注意的一点是，损失和每词元准确率在某种程度上与 ROUGE 分数是解耦的。损失独立于解码策略，而 ROUGE 分数则与之紧密相关。

由于 ROUGE 和 BLEU 与人类判断的相关性优于损失或准确率，我们在构建文本生成模型时应重点关注它们，并仔细探索和选择解码策略。然而，这些指标远非完美，因此也应始终考虑人类判断。

既然我们已经掌握了评估函数，现在是时候训练我们自己的摘要模型了。

## 训练摘要模型

我们已经详细讨论了文本摘要和评估的诸多细节，那么让我们将这些知识付诸实践，来训练一个自定义的文本摘要模型！对于我们的应用，我们将使用三星开发的 SAMSum 数据集，该数据集包含一系列对话及其简要摘要。在企业环境中，这些对话可能代表客户与支持中心之间的互动，因此生成准确的摘要有助于改善客户服务并发现客户请求中的常见模式。让我们加载它并查看一个示例：

```python
dataset_samsum = load_dataset("samsum")
split_lengths = [len(dataset_samsum[split])for split in dataset_samsum]

print(f"Split lengths: {split_lengths}")
print(f"Features: {dataset_samsum['train'].column_names}")
print("\nDialogue:")
print(dataset_samsum["test"][0]["dialogue"])
print("\nSummary:")
print(dataset_samsum["test"][0]["summary"])
```

Split lengths: [14732, 819, 818]
Features: ['id', 'dialogue', 'summary']

Dialogue:
Hannah: Hey, do you have Betty's number?
Amanda: Lemme check
Hannah: <file_gif>
Amanda: Sorry, can't find it.
Amanda: Ask Larry
Amanda: He called her last time we were at the park together
Hannah: I don't know him well
Hannah: <file_gif>
Amanda: Don't be shy, he's very nice
Hannah: If you say so..
Hannah: I'd rather you texted him
Amanda: Just text him 😊
Hannah: Urgh.. Alright
Hannah: Bye
Amanda: Bye bye

Summary:
Hannah needs Betty's number but Amanda doesn't have it. She needs to contact Larry.

这些对话看起来就像你通过短信或 WhatsApp 进行的聊天，包括表情符号和 GIF 占位符。对话字段包含完整文本，摘要字段则是对话的总结。一个在 CNN/DailyMail 数据集上微调过的模型能处理这个吗？让我们来看看！

## 在 SAMSum 上评估 PEGASUS

首先，我们将使用 PEGASUS 运行相同的摘要流程，看看输出是什么样子。我们可以重用之前用于 CNN/DailyMail 摘要生成的代码：

```python
pipe_out = pipe(dataset_samsum["test"][0]["dialogue"])
print("Summary:")
print(pipe_out[0]["summary_text"].replace(" .<n>", ".\n"))
```

Summary:
Amanda: Ask Larry Amanda: He called her last time we were at the park together.
Hannah: I'd rather you texted him.
Amanda: Just text him .

我们可以看到，模型主要尝试通过从对话中提取关键句子来进行摘要。这在 CNN/DailyMail 数据集上可能效果相对较好，但 SAMSum 中的摘要更具抽象性。让我们通过对测试集运行完整的 ROUGE 评估来确认这一点：

```python
score = evaluate_summaries_pegasus(dataset_samsum["test"], rouge_metric, model,
                                tokenizer, column_text="dialogue",
                                column_summary="summary", batch_size=8)

rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
pd.DataFrame(rouge_dict, index=["pegasus"])
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| pegasus | 0.296168 | 0.087803 | 0.229604 | 0.229514 |

嗯，结果并不理想，但这并不意外，因为我们已经远离了 CNN/DailyMail 的数据分布。尽管如此，在训练前建立评估流程有两个优势：我们可以直接用指标衡量训练的成功与否，并且我们有了一个良好的基线。在我们的数据集上微调模型应该会立即带来 ROUGE 指标的提升，如果情况并非如此，我们就知道训练循环出了问题。

## 微调 PEGASUS

在处理训练数据之前，让我们快速看一下输入和输出的长度分布：

```python
d_len = [len(tokenizer.encode(s)) for s in dataset_samsum["train"]["dialogue"]]
s_len = [len(tokenizer.encode(s)) for s in dataset_samsum["train"]["summary"]]

fig, axes = plt.subplots(1, 2, figsize=(10, 3.5), sharey=True)
axes[0].hist(d_len, bins=20, color="C0", edgecolor="C0")
axes[0].set_title("Dialogue Token Length")
axes[0].set_xlabel("Length")
axes[0].set_ylabel("Count")
axes[1].hist(s_len, bins=20, color="C0", edgecolor="C0")
axes[1].set_title("Summary Token Length")
axes[1].set_xlabel("Length")
plt.tight_layout()
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_217_0.png)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_217_1.png)

我们看到，大多数对话比 CNN/DailyMail 的文章短得多，每个对话大约有 100-200 个词元。同样，摘要也短得多，大约 20-40 个词元（一条推文的平均长度）。

在为 Trainer 构建数据整理器时，请记住这些观察结果。首先，我们需要对数据集进行词元化。目前，我们将对话和摘要的最大长度分别设置为 1024 和 128：

```python
def convert_examples_to_features(example_batch):
    input_encodings = tokenizer(example_batch["dialogue"], max_length=1024,
                                truncation=True)

    with tokenizer.as_target_tokenizer():
        target_encodings = tokenizer(example_batch["summary"], max_length=128,
                                    truncation=True)

    return {"input_ids": input_encodings["input_ids"],
            "attention_mask": input_encodings["attention_mask"],
            "labels": target_encodings["input_ids"]}

dataset_samsum_pt = dataset_samsum.map(convert_examples_to_features,
                                      batched=True)
columns = ["input_ids", "labels", "attention_mask"]
dataset_samsum_pt.set_format(type="torch", columns=columns)
```

在词元化步骤中使用的一个新东西是 `tokenizer.as_target_tokenizer()` 上下文。一些模型需要在解码器输入中使用特殊标记，因此区分编码器和解码器输入的词元化非常重要。在 `with` 语句（称为*上下文管理器*）中，词元化器知道它正在为解码器进行词元化，并可以相应地处理序列。

现在，我们需要创建数据整理器。这个函数在 Trainer 中被调用，就在批次数据被送入模型之前。在大多数情况下，我们可以使用默认的整理器，它收集批次中的所有张量并简单地堆叠它们。对于摘要任务，我们不仅需要堆叠输入，还需要在解码器端准备目标。PEGASUS 是一个编码器-解码器 Transformer，因此具有经典的序列到序列架构。在序列到序列设置中，一个常见的方法是在解码器中应用“教师强制”。采用这种策略时，解码器接收输入词元（类似于仅解码器模型如 GPT-2），这些输入由标签向右移动一位再加上编码器输出组成；因此，在预测下一个词元时，解码器得到的是向右移动一位的真实标签作为输入，如下表所示：

| 步骤 | 解码器输入 | 标签 |
|---|---|---|
| 1 | [PAD] | Transformers |
| 2 | [PAD, Transformers] | are |
| 3 | [PAD, Transformers, are] | awesome |
| 4 | [PAD, Transformers, are, awesome] | for |
| 5 | [PAD, Transformers, are, awesome, for] | text |
| 6 | [PAD, Transformers, are, awesome, for, text] | summarization |

我们将标签向右移动一位，这样解码器只能看到之前的正确标签，而看不到当前或未来的标签。仅移动就足够了，因为解码器具有掩码自注意力机制，会掩蔽所有当前及未来的输入。
因此，在准备批次数据时，我们通过将标签向右移动一位来设置解码器输入。之后，我们通过将填充标记设置为–100来确保损失函数忽略它们。实际上，我们不必手动执行此操作，因为`DataCollatorForSeq2Seq`会拯救我们并处理所有这些步骤：

```python
from transformers import DataCollatorForSeq2Seq

seq2seq_data_collator = DataCollatorForSeq2Seq(tokenizer, model=model)
```

然后，像往常一样，我们为训练设置`TrainingArguments`：

```python
from transformers import TrainingArguments, Trainer

training_args = TrainingArguments(
    output_dir='pegasus-samsum', num_train_epochs=1, warmup_steps=500,
    per_device_train_batch_size=1, per_device_eval_batch_size=1,
    weight_decay=0.01, logging_steps=10, push_to_hub=True,
    evaluation_strategy='steps', eval_steps=500, save_steps=1e6,
    gradient_accumulation_steps=16)
```

与之前设置不同的一点是新参数`gradient_accumulation_steps`。由于模型相当大，我们不得不将批次大小设置为1。然而，过小的批次大小可能会影响收敛。为了解决这个问题，我们可以使用一种巧妙的技术，称为*梯度累积*。顾名思义，我们不是一次性计算整个批次的梯度，而是创建较小的批次并累积梯度。当我们累积了足够的梯度后，就运行优化步骤。自然，这比一次性完成要慢一些，但它为我们节省了大量的GPU内存。
现在，让我们确保已登录到Hugging Face，以便在训练后将模型推送到Hub：

```python
from huggingface_hub import notebook_login

notebook_login()
```

我们现在拥有了初始化训练器所需的一切，包括模型、分词器、训练参数和数据整理器，以及训练集和评估集：

```python
trainer = Trainer(model=model, args=training_args,
                  tokenizer=tokenizer, data_collator=seq2seq_data_collator,
                  train_dataset=dataset_samsum_pt["train"],
                  eval_dataset=dataset_samsum_pt["validation"])
```

我们准备好进行训练了。训练完成后，我们可以直接在测试集上运行评估函数，看看模型表现如何：

```python
trainer.train()
score = evaluate_summaries_pegasus(
    dataset_samsum["test"], rouge_metric, trainer.model, tokenizer,
    batch_size=2, column_text="dialogue", column_summary="summary")

rouge_dict = dict((rn, score[rn].mid.fmeasure) for rn in rouge_names)
pd.DataFrame(rouge_dict, index=[f"pegasus"])
```

| | rouge1 | rouge2 | rougeL | rougeLsum |
|---|---|---|---|---|
| pegasus | 0.427614 | 0.200571 | 0.340648 | 0.340738 |

我们看到，与未经微调的模型相比，ROUGE分数有了显著提高，因此即使之前的模型也是针对摘要任务训练的，但它并未很好地适应新领域。让我们将模型推送到Hub：

```python
trainer.push_to_hub("Training complete!")
```

在下一节中，我们将使用该模型为我们生成一些摘要。

> **提示**

你也可以在训练循环中评估生成结果：使用`TrainingArguments`的扩展`Seq2SeqTrainingArguments`，并指定`predict_with_generate=True`。将其传递给专用的`Seq2SeqTrainer`，该训练器随后使用`generate()`函数而不是模型的前向传播来创建用于评估的预测。试试看！

## 生成对话摘要

观察损失和ROUGE分数，该模型似乎比仅在CNN/DailyMail上训练的原始模型有了显著改进。让我们看看在测试集样本上生成的摘要是什么样子：

```python
gen_kwargs = {"length_penalty": 0.8, "num_beams":8, "max_length": 128}
sample_text = dataset_samsum["test"][0]["dialogue"]
reference = dataset_samsum["test"][0]["summary"]
pipe = pipeline("summarization", model="transformersbook/pegasus-samsum")

print("Dialogue:")
print(sample_text)
print("\nReference Summary:")
print(reference)
print("\nModel Summary:")
print(pipe(sample_text, **gen_kwargs)[0]["summary_text"])
```

对话：
Hannah: 嘿，你有Betty的号码吗？
Amanda: 我查一下
Hannah: <file_gif>
Amanda: 抱歉，找不到。
Amanda: 问Larry吧
Amanda: 上次我们一起在公园时他给她打过电话
Hannah: 我跟他不太熟
Hannah: <file_gif>
Amanda: 别害羞，他人很好
Hannah: 既然你这么说..
Hannah: 我宁愿你给他发短信
Amanda: 直接给他发短信吧 😊
Hannah: 唉.. 好吧
Hannah: 再见
Amanda: 再见

参考摘要：
Hannah需要Betty的号码，但Amanda没有。她需要联系Larry。

模型摘要：
Amanda找不到Betty的号码。上次他们在公园时Larry给Betty打过电话。Hannah希望Amanda给Larry发短信，而不是给Betty打电话。

这看起来更像参考摘要。看来模型已经学会了将对话综合成摘要，而不仅仅是提取段落。现在，最终测试：模型在自定义输入上表现如何？

```python
custom_dialogue = """\nThom: 嗨，大家好，你们听说过transformers吗？
Lewis: 是的，我最近用过！
Leandro: 确实，Hugging Face有一个很棒的库。
Thom: 我知道，我帮忙构建了它 ;)
Lewis: 酷，也许我们应该写一本关于它的书。你们觉得呢？
Leandro: 好主意，能有多难？！
Thom: 我加入！
Lewis: 太棒了，我们一起做吧！
"""
print(pipe(custom_dialogue, **gen_kwargs)[0]["summary_text"])
```

Thom、Lewis和Leandro打算写一本关于transformers的书。Thom帮忙构建了Hugging Face的一个库。他们打算一起完成。

自定义对话的生成摘要很有意义。它很好地总结了讨论中的所有人都想一起写这本书，而不仅仅是提取单个句子。例如，它将第三行和第四行综合成一个逻辑组合。

## 结论

与其他可以归类为分类任务的任务（如情感分析、命名实体识别或问答）相比，文本摘要带来了一些独特的挑战。传统的指标（如准确率）无法反映生成文本的质量。正如我们所看到的，BLEU和ROUGE指标可以更好地评估生成文本；然而，人类判断仍然是最佳的衡量标准。

使用摘要模型时的一个常见问题是，我们如何对文本长度超过模型上下文长度的文档进行摘要。遗憾的是，目前还没有单一的策略来解决这个问题，这仍然是一个开放且活跃的研究问题。例如，OpenAI最近的工作展示了如何通过递归地应用于长文档并使用人类反馈循环来扩展摘要。⁶

在下一章中，我们将探讨问答，即根据文本段落为问题提供答案的任务。与摘要相比，对于这个任务，存在处理长文档或多文档的良好策略，我们将向你展示如何将问答扩展到数千个文档。

1 A. Radford等人，《Language Models Are Unsupervised Multitask Learners》，OpenAI (2019)。
2 M. Lewis等人，《BART: Denoising Sequence-to-Sequence Pre-training for Natural Language Generation, Translation, and Comprehension》，(2019)。
3 J. Zhang等人，《PEGASUS: Pre-Training with Extracted Gap-Sentences for Abstractive Summarization》，(2019)。
4 K. Papineni等人，《BLEU: A Method for Automatic Evaluation of Machine Translation》，Proceedings of the 40th Annual Meeting of the Association for Computational Linguistics (July 2002): 311–318, http://dx.doi.org/10.3115/1073083.1073135。
5 C-Y. Lin，《ROUGE: A Package for Automatic Evaluation of Summaries》，Text Summarization Branches Out (July 2004), https://aclanthology.org/W04-1013.pdf。
6 J. Wu等人，《Recursively Summarizing Books with Human Feedback》，(2021)。

# 第七章 问答系统

无论你是研究人员、分析师还是数据科学家，很可能在某个时刻，你都曾需要在浩如烟海的文档中跋涉，以寻找所需的信息。更糟糕的是，谷歌和必应不断提醒你，存在更好的搜索方式！例如，如果我们在谷歌上搜索“玛丽·居里何时获得她的第一个诺贝尔奖？”，我们会立即得到正确答案“1903年”，如图7-1所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_224_0.png)

在这个例子中，谷歌首先检索了大约319,000份与查询相关的文档，然后执行了额外的处理步骤，以提取包含相应段落和网页的答案片段。不难看出这些答案片段为何有用。例如，如果我们搜索一个更棘手的问题，比如“哪种吉他调音最好？”，谷歌不会提供答案，相反，我们必须点击搜索引擎返回的其中一个网页来自己寻找答案。¹

这项技术背后的一般方法被称为*问答*（QA）。问答有许多类型，但最常见的是*抽取式问答*，它涉及的问题其答案可以在文档中被识别为一段文本，该文档可能是网页、法律合同或新闻文章。首先检索相关文档，然后从中提取答案的两阶段过程，也是许多现代问答系统的基础，包括语义搜索引擎、智能助手和自动信息提取器。在本章中，我们将应用这一过程来解决电子商务网站面临的一个常见问题：帮助消费者回答特定查询以评估产品。我们将看到，客户评论可以作为问答丰富且具有挑战性的信息来源，同时我们将学习Transformer如何作为强大的*阅读理解*模型从文本中提取意义。让我们首先详细阐述这个用例。

> **注意**

本章侧重于抽取式问答，但其他形式的问答可能更适合你的用例。例如，*社区问答*涉及收集用户在[Stack Overflow](https://stackoverflow.com/)等论坛上生成的问答对，然后使用语义相似性搜索来找到与新问题最匹配的答案。还有*长文本问答*，旨在为开放式问题（如“天空为什么是蓝色的？”）生成复杂的段落长度答案。值得注意的是，也可以对表格进行问答，像[TAPAS](https://arxiv.org/abs/2004.02349)这样的Transformer模型甚至可以执行聚合操作来产生最终答案！

## 构建基于评论的问答系统

如果你曾经在网上购买过产品，你可能依赖客户评论来帮助你做出决定。这些评论通常可以帮助回答特定问题，比如“这把吉他附带背带吗？”或“我可以在晚上使用这个相机吗？”，这些问题可能仅从产品描述中很难回答。然而，热门产品可能有数百到数千条评论，因此找到一条相关的评论可能非常耗时。一个替代方案是在亚马逊等网站提供的社区问答平台上发布你的问题，但这通常需要几天才能得到答案（如果能得到的话）。如果我们能像图7-1中的谷歌示例那样立即得到答案，岂不是很好？让我们看看是否可以使用Transformer来实现这一点！

## 数据集

为了构建我们的问答系统，我们将使用SubjQA数据集，该数据集包含超过10,000条关于六个领域（TripAdvisor、餐厅、电影、图书、电子产品和杂货）产品和服务的英文客户评论。如图7-2所示，每条评论都关联一个问题，该问题可以使用评论中的一个或多个句子来回答。

**产品：** Nokia Lumia 521 RM-917 8GB

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_226_0.png)

**查询：** 为什么相机质量差？
**评论：** 物品与图片一致，发货快3天包装好，价格合理质量不错。相机还不错（就手机相机而言），<u>不过没有闪光灯...</u>

*图7-2. 关于产品的问题及相应评论（答案片段带下划线）*

这个数据集有趣的地方在于，大多数问题和答案都是*主观的*；也就是说，它们取决于用户的个人体验。图7-2中的例子说明了为什么这个特性使得任务可能比寻找事实性问题（如“英国的货币是什么？”）的答案更困难。首先，查询是关于“质量差”，这是主观的，取决于用户对质量的定义。其次，查询的重要部分根本没有出现在评论中，这意味着无法通过关键词搜索或改写输入问题等捷径来回答。这些特性使得SubjQA成为一个现实的数据集，可用于评估我们基于评论的问答模型，因为像图7-2所示的用户生成内容类似于我们在实际场景中可能遇到的内容。

> **注意**
问答系统通常根据它们在响应查询时可访问数据的*领域*进行分类。*封闭领域*问答处理关于狭窄主题（例如，单个产品类别）的问题，而*开放领域*问答处理关于几乎任何事物（例如，亚马逊的整个产品目录）的问题。一般来说，封闭领域问答涉及搜索的文档比开放领域情况少。

首先，让我们从Hugging Face Hub下载数据集。就像我们在第4章所做的那样，我们可以使用`get_dataset_config_names()`函数来找出哪些子集可用：

```
from datasets import get_dataset_config_names
```

```
domains = get_dataset_config_names("subjqa")
domains
```

['books', 'electronics', 'grocery', 'movies', 'restaurants', 'tripadvisor']

对于我们的用例，我们将专注于为电子产品领域构建问答系统。要下载电子产品子集，我们只需将此值传递给`load_dataset()`函数的`name`参数：

```
from datasets import load_dataset

subjqa = load_dataset("subjqa", name="electronics")
```

与Hub上的其他问答数据集一样，SubjQA将每个问题的答案存储为嵌套字典。例如，如果我们检查`answers`列中的一行：

```
print(subjqa["train"]["answers"][1])
```

```
{'text': ['Bass is weak as expected', 'Bass is weak as expected, even with EQ adjusted up'], 'answer_start': [1302, 1302], 'answer_subj_level': [1, 1], 'ans_subj_score': [0.508333253860474, 0.508333253860474], 'is_ans_subjective': [True, True]}
```

我们可以看到答案存储在`text`字段中，而起始字符索引则在`answer_start`中提供。为了更轻松地探索数据集，我们将使用`flatten()`方法展平这些嵌套列，并将每个分割转换为Pandas DataFrame，如下所示：

```
import pandas as pd

dfs = {split: dset.to_pandas() for split, dset in subjqa.flatten().items()}

for split, df in dfs.items():
    print(f"Number of questions in {split}: {df['id'].nunique()}")
```

Number of questions in train: 1295
Number of questions in test: 358
Number of questions in validation: 255

请注意，数据集相对较小，总共只有1,908个样本。这模拟了现实世界的场景，因为让领域专家标注抽取式问答数据集是劳动密集型且昂贵的。例如，用于法律合同抽取式问答的CUAD数据集，据估计其价值为200万美元，以体现标注其13,000个样本所需的法律专业知识！⁴

SubjQA数据集有很多列，但构建我们的问答系统最有趣的列如表7-1所示。

### 表7-1. SubjQA数据集中的列名及其描述

| 列名 | 描述 |
|---|---|
| title | 与每个产品关联的亚马逊标准识别号（ASIN） |
| question | 问题 |
| answers.answer_text | 标注者标记的评论中的文本片段 |
| answers.answer_start | 答案片段的起始字符索引 |
| context | 客户评论 |

让我们聚焦于这些列，并查看一些训练样本。我们可以使用 `sample()` 方法来选择一个随机样本：

```python
qa_cols = ["title", "question", "answers.text",
           "answers.answer_start", "context"]
sample_df = dfs['train'][qa_cols].sample(2, random_state=7)
sample_df
```

| title | question | answers.text | answers.answer_start | context |
|---|---|---|---|---|
| B005DKZTMG | 这个键盘轻便吗？ | [这个键盘很紧凑] | [215] | 我真的很喜欢这个键盘。我给它4星，因为它没有CAPS LOCK键，所以我永远不知道我的大写锁定是否开启。但就价格而言，它作为无线键盘确实足够了。我的手很大，这个键盘很紧凑，但我没有任何抱怨。 |
| B00AAIPT76 | 电池怎么样？ | [] | [] | 我是在购买的第一个备用gopro电池无法保持电量后买的这个。我对这类产品有非常现实的期望，我对充电时间和电池寿命的惊人说法持怀疑态度，但我确实期望电池至少能保持几周的电量，并且充电器能像充电器一样工作。在这方面我没有失望。我是一名漂流者，发现gopro耗电很快，所以这次购买解决了这个问题。电池保持了电量，在较短的旅途中，额外的两个电池就足够了，在较长的旅途中，我可以使用我朋友的JOOS Orange来给它们充电。我刚买了一个newtrent xtreme powerpak，希望能用它给这些电池充电，这样我就不会再没电了。 |

从这些例子中我们可以得出一些观察结果。首先，问题在语法上并不正确，这在电子商务网站的常见问题解答部分很常见。其次，空的 `answers.text` 条目表示“无法回答”的问题，其答案无法在评论中找到。最后，我们可以使用答案片段的起始索引和长度来切分出评论中对应答案的文本片段：

```python
start_idx = sample_df["answers.answer_start"].iloc[0][0]
end_idx = start_idx + len(sample_df["answers.text"].iloc[0][0])
sample_df["context"].iloc[0][start_idx:end_idx]
```

'this keyboard is compact'

接下来，让我们通过统计以几个常见起始词开头的问题，来了解训练集中有哪些类型的问题：

```python
counts = {}
question_types = ["What", "How", "Is", "Does", "Do", "Was", "Where", "Why"]

for q in question_types:
    counts[q] = dfs["train"]["question"].str.startswith(q).value_counts()[True]

pd.Series(counts).sort_values().plot.barh()
plt.title("Frequency of Question Types")
plt.show()
```

我们可以看到，以“How”、“What”和“Is”开头的问题是最常见的，所以让我们看一些例子：

```python
for question_type in ["How", "What", "Is"]:
    for question in (
        dfs["train"][dfs["train"].question.str.startswith(question_type)]
        .sample(n=3, random_state=42)['question']):
        print(question)
```

How is the camera?
How do you like the control?
How fast is the charger?
What is direction?
What is the quality of the construction of the bag?
What is your impression of the product?
Is this how zoom works?
Is sound clear?
Is it a wireless keyboard?

## 斯坦福问答数据集

SubjQA 的 *(问题，评论，[答案句子])* 格式在抽取式问答数据集中很常见，并由斯坦福问答数据集（SQuAD）开创。$^5$ 这是一个著名的数据集，经常用于测试机器阅读一段文本并回答相关问题的能力。该数据集是通过从维基百科中抽样数百篇英文文章，将每篇文章划分为段落，然后让众包工作者为每个段落生成一组问题和答案而创建的。在 SQuAD 的第一个版本中，每个问题的答案都保证存在于相应的段落中。但没过多久，序列模型在提取包含答案的正确文本片段方面就开始表现得比人类更好。为了使任务更具挑战性，SQuAD 2.0 通过在 SQuAD 1.1 的基础上增加一组与给定段落相关但无法仅从文本中回答的对抗性问题而创建。$^6$ 截至本书撰写时的最新技术如图 7-3 所示，自 2019 年以来的大多数模型都超越了人类的表现。

然而，这种超人表现似乎并未反映真正的阅读理解能力，因为对“无法回答”问题的答案通常可以通过段落中的模式（如反义词）来识别。为了解决这些问题，谷歌发布了自然问题（NQ）数据集，$^7$ 其中包含从谷歌搜索用户那里获得的事实性问题。NQ 中的答案比 SQuAD 中的长得多，并提出了更具挑战性的基准。

既然我们已经对数据集进行了一些探索，让我们深入了解 transformer 如何从文本中提取答案。

## 从文本中提取答案

我们的问答系统首先需要找到一种方法，将潜在答案识别为客户评论中的一段文本。例如，如果我们有一个问题“它是防水的吗？”，而评论段落是“这款手表在30米深度下是防水的”，那么模型应该输出“在30米深度下是防水的”。为此，我们需要理解如何：

- 构建监督学习问题。
- 为问答任务对文本进行分词和编码。
- 处理超过模型最大上下文长度的长段落。

让我们首先看看如何构建这个问题。

### 片段分类

从文本中提取答案最常见的方法是将问题构建为一个 *片段分类* 任务，其中答案片段的起始和结束标记作为模型需要预测的标签。这个过程如图 7-4 所示。

由于我们的训练集相对较小，只有 1,295 个样本，一个好的策略是从一个已经在大规模问答数据集（如 SQuAD）上微调过的语言模型开始。通常，这些模型具有强大的阅读理解能力，可以作为构建更精确系统的良好基线。这与前面章节中采取的方法有些不同，我们通常从一个预训练模型开始，然后自己微调特定任务的头部。例如，在第 2 章中，我们必须微调分类头部，因为类别数量与手头的数据集相关。对于抽取式问答，我们实际上可以从一个微调过的模型开始，因为标签的结构在不同数据集之间保持不变。

你可以通过导航到 Hugging Face Hub 并在 Models 选项卡中搜索“squad”来找到抽取式 QA 模型的列表（图 7-5）。

如你所见，在撰写本文时，有超过 350 个 QA 模型可供选择——那么你应该选择哪一个呢？一般来说，答案取决于各种因素，例如你的语料库是单语还是多语，以及在生产环境中运行模型的约束。表 7-2 列出了一些提供良好基础的模型。

*表 7-2. 在 SQuAD 2.0 上微调的基线 transformer 模型*

| Transformer | 描述 | 参数数量 | SQuAD 2.0 上的 F₁ 分数 |
| :--- | :--- | :--- | :--- |
| MiniLM | BERT-base 的蒸馏版本，保留了 99% 的性能，同时速度快一倍 | 66M | 79.5 |
| RoBERTa-base | RoBERTa 模型比其对应的 BERT 模型性能更好，并且可以使用单个 GPU 在大多数 QA 数据集上进行微调 | 125M | 83.0 |
| ALBERT-XXL | 在 SQuAD 2.0 上达到最先进的性能，但计算密集且难以部署 | 235M | 88.1 |
| XLM-RoBERTa-large | 支持 100 种语言的多语言模型，具有强大的零样本性能 | 570M | 83.8 |

出于本章的目的，我们将使用一个微调过的 MiniLM 模型，因为它训练速度快，可以让我们快速迭代我们将要探索的技术。⁸ 和往常一样，我们需要的第一件事是一个分词器来编码我们的文本，所以让我们看看这在 QA 任务中是如何工作的。

### 为 QA 对文本进行分词

为了编码我们的文本，我们将像往常一样从 [Hugging Face Hub](https://huggingface.co) 加载 MiniLM 模型检查点：

```python
from transformers import AutoTokenizer

model_ckpt = "deepset/minilm-uncased-squad2"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
```

为了看看模型的实际效果，让我们首先尝试从一段短文本中提取一个答案。在抽取式 QA 任务中，输入以（问题，上下文）对的形式提供，因此我们将它们都传递给分词器，如下所示：

```python
question = "How much music can this hold?"
context = """An MP3 is about 1 MB/minute, so about 6000 hours depending on \nfile size."""
inputs = tokenizer(question, context, return_tensors="pt")
```

这里我们返回了 PyTorch Tensor 对象，因为我们需要它们来运行模型的前向传播。如果我们把分词后的输入看作一个表格：

## 处理长文本段落

阅读理解模型面临的一个微妙之处在于，上下文通常包含的标记数量超过了模型的最大序列长度（通常最多只有几百个标记）。如图7-7所示，SubjQA训练集的相当一部分包含的问题-上下文对，无法放入MiniLM的512个标记的上下文窗口中。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_235_0.png)

对于其他任务，如文本分类，我们只需截断长文本，其假设是[CLS]标记的嵌入中包含了足够的信息来生成准确的预测。然而，对于问答任务，这种策略是有问题的，因为问题的答案可能位于上下文的末尾，因此会被截断移除。如图7-8所示，处理此问题的标准方法是在输入上应用滑动窗口，其中每个窗口包含一段适合模型上下文的标记序列。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_236_0.png)

在🤗 Transformers中，我们可以在分词器中设置`return_overflowing_tokens=True`来启用滑动窗口。滑动窗口的大小由`max_seq_length`参数控制，步幅的大小由`doc_stride`控制。让我们从训练集中获取第一个示例，并定义一个小窗口来说明其工作原理：

```python
example = dfs["train"].iloc[0][["question", "context"]]
tokenized_example = tokenizer(example["question"], example["context"],
                              return_overflowing_tokens=True, max_length=100,
                              stride=25)
```

在这种情况下，我们现在得到一个`input_ids`列表，每个窗口对应一个。让我们检查每个窗口中的标记数量：

```python
for idx, window in enumerate(tokenized_example["input_ids"]):
    print(f"Window #{idx} has {len(window)} tokens")
```

```
Window #0 has 100 tokens
Window #1 has 88 tokens
```

最后，我们可以通过解码输入来查看两个窗口的重叠部分：

```python
for window in tokenized_example["input_ids"]:
    print(f"{tokenizer.decode(window)} \n")
```

```
[CLS] how is the bass? [SEP] i have had koss headphones in the past, pro 4aa and qz - 99. the koss portapro is portable and has great bass response. the work great with my android phone and can be " rolled up " to be carried in my motorcycle jacket or computer bag without getting crunched. they are very light and don't feel heavy or bear down on your ears even after listening to music with them on all day. the sound is [SEP]
```

```
[CLS] how is the bass? [SEP] and don't feel heavy or bear down on your ears even after listening to music with them on all day. the sound is night and day better than any ear - bud could be and are almost as good as the pro 4aa. they are " open air " headphones so you cannot match the bass to the sealed types, but it comes close. for $ 32, you cannot go wrong. [SEP]
```

现在我们对问答模型如何从文本中提取答案有了一些直观的理解，让我们来看看构建端到端问答管道所需的其他组件。

## 使用 Haystack 构建问答管道

在我们简单的答案提取示例中，我们同时向模型提供了问题和上下文。然而，在实际应用中，系统的用户只会提供关于某个产品的问题，因此我们需要某种方法从语料库的所有评论中筛选出相关段落。一种方法是将某个产品的所有评论拼接在一起，作为一个长上下文输入给模型。这种方法虽然简单，但缺点是上下文可能变得非常长，从而给用户的查询带来不可接受的延迟。例如，假设平均每个产品有30条评论，每条评论处理需要100毫秒。如果需要处理所有评论才能得到答案，这将导致每个用户查询平均延迟3秒——对于电子商务网站来说太长了！

为了解决这个问题，现代问答系统通常基于*检索器-阅读器*架构，该架构有两个主要组件：

*检索器*

负责为给定查询检索相关文档。检索器通常分为*稀疏*和*密集*两类。稀疏检索器使用词频将每个文档和查询表示为稀疏向量。¹¹ 查询和文档的相关性通过计算向量的内积来确定。另一方面，密集检索器使用编码器（如Transformer）将查询和文档表示为上下文化嵌入（即密集向量）。这些嵌入编码了语义信息，使密集检索器能够通过理解查询内容来提高搜索准确性。

*阅读器*

负责从检索器提供的文档中提取答案。阅读器通常是阅读理解模型，尽管在本章末尾我们将看到能够生成自由形式答案的模型示例。

如图7-9所示，还可以有其他组件对检索器获取的文档或阅读器提取的答案进行后处理。例如，检索到的文档可能需要重新排序，以消除可能混淆阅读器的噪声或无关文档。同样，当正确答案来自长文档中的多个段落时，通常需要对阅读器的答案进行后处理。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_237_0.png)

为了构建我们的问答系统，我们将使用由专注于NLP的德国公司*deepset*开发的*Haystack*库。Haystack基于检索器-阅读器架构，抽象了构建这些系统的大部分复杂性，并与🤗 Transformers紧密集成。

除了检索器和阅读器之外，使用Haystack构建问答管道还涉及另外两个组件：

*文档存储*

一种面向文档的数据库，用于存储文档和元数据，在查询时提供给检索器。

*管道*

将问答系统的所有组件组合在一起，以支持自定义查询流程、合并来自多个检索器的文档等。

在本节中，我们将了解如何使用这些组件快速构建一个原型问答管道。稍后，我们将研究如何改进其性能。

> **警告**
> 本章使用Haystack库的0.9.0版本编写。在[0.10.0版本](https://github.com/deepset-ai/haystack/releases/tag/v0.10.0)中，管道和评估API经过重新设计，以便更容易检查是检索器还是阅读器影响了性能。要查看本章代码在新API下的样子，请查看[GitHub仓库](https://github.com/deepset-ai/haystack/tree/main/tutorials)。

## 初始化文档存储

在Haystack中，有多种文档存储可供选择，每种都可以与一组专用的检索器配对。表7-3展示了这一点，其中显示了每种可用文档存储与稀疏（TF-IDF、BM25）和密集（嵌入、DPR）检索器的兼容性。我们将在本章后面解释所有这些缩写的含义。

*表7-3. Haystack检索器和文档存储的兼容性*

| | 内存中 | Elasticsearch | FAISS | Milvus |
|---|---|---|---|---|
| TF-IDF | 是 | 是 | 否 | 否 |
| BM25 | 否 | 是 | 否 | 否 |
| 嵌入 | 是 | 是 | 是 | 是 |
| DPR | 是 | 是 | 是 | 是 |

由于我们将在本章中同时探索稀疏和密集检索器，我们将使用与两种检索器类型都兼容的ElasticsearchDocumentStore。Elasticsearch是一个搜索引擎，能够处理多种数据类型，包括文本、数值、地理空间、结构化和非结构化数据。它存储海量数据并通过全文搜索功能快速过滤的能力，使其特别适合开发问答系统。它还有一个优势，即作为基础设施分析的行业标准，因此您的公司很可能已经有一个可以使用的集群。

要初始化文档存储，我们首先需要下载并安装Elasticsearch。按照Elasticsearch的[指南](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html)，我们可以使用wget获取适用于Linux的最新版本，并使用tar shell命令解压：

```
url = """https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.9.2-linux-x86_64.tar.gz"""
!wget -nc -q {url}
!tar -xzf elasticsearch-7.9.2-linux-x86_64.tar.gz
```

接下来我们需要启动Elasticsearch服务器。由于我们将在本书的所有代码都在Jupyter笔记本中运行，我们需要使用Python的Popen()函数来启动一个新进程。同时，让我们也使用chown shell命令在后台运行子进程：

```
import os
from subprocess import Popen, PIPE, STDOUT
```

```
### 以后台进程运行Elasticsearch
!chown -R daemon:daemon elasticsearch-7.9.2
es_server = Popen(args=['elasticsearch-7.9.2/bin/elasticsearch'],
                   stdout=PIPE, stderr=STDOUT, preexec_fn=lambda: os.setuid(1))
### 等待Elasticsearch启动
!sleep 30
```

在Popen()函数中，args指定我们希望执行的程序，而stdout=PIPE为标准输出创建一个新管道，stderr=STDOUT将错误收集到同一个管道中。preexec_fn参数指定我们希望使用的子进程ID。默认情况下，Elasticsearch在本地端口9200上运行，因此我们可以通过向localhost发送HTTP请求来测试连接：

```
!curl -X GET "localhost:9200/?pretty"
```

```
{
  "name" : "96938eee37cd",
  "cluster_name" : "docker-cluster",
  "cluster_uuid" : "ABGDdvbbRWmMb9Umz79HbA",
  "version" : {
    "number" : "7.9.2",
    "build_flavor" : "default",
    "build_type" : "docker",
    "build_hash" : "d34da0ea4a966c4e49417f2da2f244e3e97b4e6e",
    "build_date" : "2020-09-23T00:45:33.626720Z",
    "build_snapshot" : false,
    "lucene_version" : "8.6.2",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

现在我们的Elasticsearch服务器已经启动并运行，下一步是实例化文档存储：

```
from haystack.document_store.elasticsearch import ElasticsearchDocumentStore

### 返回文档嵌入，供后续密集检索器使用
document_store = ElasticsearchDocumentStore(return_embedding=True)
```

默认情况下，ElasticsearchDocumentStore在Elasticsearch上创建两个索引：一个名为document（你猜对了）用于存储文档，另一个名为label用于存储标注的答案片段。目前，我们将只用SubjQA评论填充document索引，Haystack的文档存储期望一个包含text和meta键的字典列表，如下所示：

```
{
    "text": "<上下文>",
    "meta": {
        "field_01": "<附加元数据>",
        "field_02": "<附加元数据>",
        ...
    }
}
```

meta中的字段可用于在检索期间应用过滤器。出于我们的目的，我们将包含SubjQA的item_id和q_review_id列，以便我们可以按产品和问题ID进行过滤，以及相应的训练集划分。然后，我们可以遍历每个DataFrame中的示例，并使用write_documents()方法将它们添加到索引中，如下所示：

```
for split, df in dfs.items():
    # 排除重复评论
    docs = [{"text": row["context"],
             "meta": {"item_id": row["title"], "question_id": row["id"],
```

## 初始化检索器

Elasticsearch文档存储可以与任何Haystack检索器配合使用，因此我们首先使用基于BM25（"Best Match 25"的缩写）的稀疏检索器。BM25是经典词频-逆文档频率（TF-IDF）算法的改进版本，它将问题和上下文表示为稀疏向量，可在Elasticsearch上高效搜索。BM25分数衡量匹配文本与搜索查询的相关程度，并通过快速饱和TF值和归一化文档长度来改进TF-IDF，使得短文档比长文档更受青睐。¹³

在Haystack中，BM25检索器默认在ElasticsearchRetriever中使用，因此我们通过指定要搜索的文档存储来初始化这个类：

```python
from haystack.retriever.sparse import ElasticsearchRetriever

es_retriever = ElasticsearchRetriever(document_store=document_store)
```

接下来，让我们看看训练集中一个简单电子产品的查询示例。对于像我们这样的基于评论的问答系统，将查询限制在单个产品上很重要，否则检索器会返回与用户查询无关的产品评论。例如，如果没有产品过滤器，询问"相机质量好吗？"可能会返回关于手机的评论，而用户可能是在询问特定的笔记本电脑摄像头。我们数据集中的ASIN值本身有点晦涩，但我们可以使用*amazon ASIN*等在线工具或通过将item_id的值附加到www.amazon.com/dp/ URL来解码它们。以下项目ID对应亚马逊Fire平板电脑之一，因此让我们使用检索器的retrieve()方法来询问它是否适合阅读：

```python
item_id = "B0074BW614"
query = "Is it good for reading?"
retrieved_docs = es_retriever.retrieve(
    query=query, top_k=3, filters={"item_id":[item_id], "split":["train"]})
```

这里我们通过top_k参数指定了要返回的文档数量，并对文档元数据字段中包含的item_id和split键应用了过滤器。retrieved_docs的每个元素都是一个Haystack Document对象，用于表示文档，包括检索器的查询分数和其他元数据。让我们查看其中一个检索到的文档：

```python
print(retrieved_docs[0])
```

```python
{'text': 'This is a gift to myself. I have been a kindle user for 4 years and this is my third one. I never thought I would want a fire for I mainly use it for book reading. I decided to try the fire for when I travel I take my laptop, my phone and my iPod classic. I love my iPod but watching movies on the plane with it can be challenging because it is so small. Laptops battery life is not as good as the Kindle. So the Fire combines for me what I needed all three to do. So far so good.', 'score': 6.243799, 'probability': 0.6857824513476455, 'question': None, 'meta': {'item_id': 'B0074BW614', 'question_id': '868e311275e26dbafe5af70774a300f3', 'split': 'train'}, 'embedding': None, 'id': '252e83e25d52df7311d597dc89eef9f6'}
```

除了文档文本，我们还可以看到Elasticsearch计算的与查询相关性的分数（分数越高表示匹配度越好）。在底层，Elasticsearch依赖Lucene进行索引和搜索，因此默认使用Lucene的*实用评分函数*。你可以在[Elasticsearch文档](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)中找到评分函数背后的详细信息，但简而言之，它首先通过布尔测试（文档是否匹配查询？）过滤候选文档，然后应用基于将文档和查询都表示为向量的相似度度量。

既然我们有了检索相关文档的方法，接下来需要的是从中提取答案的方法。这就是阅读器的作用，让我们看看如何在Haystack中加载我们的MiniLM模型。

## 初始化阅读器

在Haystack中，有两种类型的阅读器可用于从给定上下文中提取答案：

*FARMReader*

基于deepset的*FARM框架*，用于微调和部署Transformer模型。兼容使用🤗 Transformers训练的模型，可以直接从Hugging Face Hub加载模型。

*TransformersReader*

基于🤗 Transformers的QA管道。仅适用于运行推理。

尽管两种阅读器处理模型权重的方式相同，但在将预测转换为生成答案的方式上存在一些差异：

- 在🤗 Transformers中，QA管道在每个段落中使用softmax对起始和结束逻辑值进行归一化。这意味着只有比较从同一段落提取的答案分数才有意义，因为概率总和为1。例如，一个段落中0.9的答案分数不一定比另一个段落中0.8的分数更好。在FARM中，逻辑值没有归一化，因此更容易比较跨段落的答案。
- TransformersReader有时会预测相同的答案两次，但分数不同。如果答案跨越两个重叠的窗口，在长上下文中可能发生这种情况。在FARM中，这些重复项会被移除。

由于我们将在本章后面微调阅读器，我们将使用FARMReader。与🤗 Transformers一样，要加载模型，我们只需要指定Hugging Face Hub上的MiniLM检查点以及一些QA特定参数：

```python
from haystack.reader.farm import FARMReader

model_ckpt = "deepset/minilm-uncased-squad2"
max_seq_length, doc_stride = 384, 128
reader = FARMReader(model_name_or_path=model_ckpt, progress_bar=False,
                    max_seq_len=max_seq_length, doc_stride=doc_stride,
                    return_no_answer=True)
```

> **注意**

也可以直接在🤗 Transformers中微调阅读理解模型，然后将其加载到TransformersReader中运行推理。有关微调步骤的详细信息，请参阅[库文档](https://haystack.deepset.ai/)中的问答教程。

在FARMReader中，滑动窗口的行为由与分词器相同的max_seq_length和doc_stride参数控制。这里我们使用了MiniLM论文中的值。为了确认，让我们现在在之前的简单示例上测试阅读器：

```python
print(reader.predict_on_texts(question=question, texts=[context], top_k=1))
```

```python
{'query': 'How much music can this hold?', 'no_ans_gap': 12.648084878921509,
'answers': [{'answer': '6000 hours', 'score': 10.69961929321289, 'probability':
0.3988136053085327, 'context': 'An MP3 is about 1 MB/minute, so about 6000 hours
depending on file size.', 'offset_start': 38, 'offset_end': 48,
'offset_start_in_doc': 38, 'offset_end_in_doc': 48, 'document_id':
'e344757014e804eff50faa3ecf1c9c75'}]}
```

很好，阅读器似乎按预期工作——接下来，让我们使用Haystack的管道之一将所有组件组合在一起。

## 整合所有组件

Haystack提供了一个Pipeline抽象，允许我们将检索器、阅读器和其他组件组合成一个图，可以轻松地为每个用例进行定制。还有类似于🤗 Transformers中的预定义管道，但专门用于问答系统。在我们的案例中，我们对提取答案感兴趣，因此我们将使用ExtractiveQAPipeline，它接受单个检索器-阅读器对作为参数：

```python
from haystack.pipeline import ExtractiveQAPipeline

pipe = ExtractiveQAPipeline(reader, es_retriever)
```

每个Pipeline都有一个run()方法，指定查询流应如何执行。对于ExtractiveQAPipeline，我们只需要传递查询、使用top_k_retriever检索的文档数量，以及使用top_k_reader从这些文档中提取的答案数量。在我们的案例中，我们还需要指定对项目ID的过滤器，可以使用filters参数完成，就像我们之前对检索器所做的那样。让我们再次使用关于亚马逊Fire平板电脑的问题运行一个简单示例，但这次返回提取的答案：

```python
n_answers = 3
preds = pipe.run(query=query, top_k_retriever=3, top_k_reader=n_answers,
                  filters={"item_id": [item_id], "split":["train"]})

print(f"Question: {preds['query']} \n")
for idx in range(n_answers):
    print(f"Answer {idx+1}: {preds['answers'][idx]['answer']}")
    print(f"Review snippet: ...{preds['answers'][idx]['context']}...")
    print("\n\n")
```

问题：它适合阅读吗？

答案1：我主要用它来阅读书籍
评论片段：...这是我的第三个。我从没想过我会想要Fire，因为我主要用它来阅读书籍。我决定尝试Fire，因为旅行时我会带上我的la...

答案2：与Kindle相比更大的屏幕使阅读更容易
评论片段：...足够轻便，我可以拿着阅读，但与Kindle相比更大的屏幕使阅读更容易。我喜欢这个颜色，这是我从未想...

答案3：在没有光线时非常适合阅读书籍
评论片段：...开始沉迷于她的！我们的儿子很喜欢它，在没有光线时非常适合阅读书籍。音效惊人，但我建议使用好的耳机...

很好，我们现在有了一个端到端的亚马逊产品评论问答系统！这是一个好的开始，但请注意第二个和第三个答案更接近问题实际询问的内容。为了做得更好，我们需要一些指标来量化检索器和阅读器的性能。接下来我们将看看这一点。

## 改进我们的问答流程

尽管近期许多问答研究都聚焦于改进阅读理解模型，但在实践中，如果检索器一开始就无法找到相关文档，那么阅读器的性能再好也无济于事！特别是，检索器为整个问答系统的性能设定了上限，因此确保其良好运作至关重要。考虑到这一点，让我们首先介绍一些评估检索器的常用指标，以便我们能够比较稀疏表示和密集表示的性能。

## 评估检索器

评估检索器的一个常用指标是*召回率*，它衡量的是被检索到的相关文档占所有相关文档的比例。在此上下文中，“相关”仅指答案是否存在于一段文本中，因此给定一组问题，我们可以通过计算答案出现在检索器返回的前*k*个文档中的次数来计算召回率。

在Haystack中，有两种评估检索器的方法：

-   使用检索器内置的eval()方法。这可用于开放域和封闭域问答，但不适用于像SubjQA这样的数据集，其中每个文档与单个产品配对，并且我们需要为每个查询按产品ID进行过滤。
-   构建一个自定义流程，将检索器与EvalRetriever类结合起来。这允许实现自定义指标和查询流程。

> **注意**
> 与召回率互补的一个指标是*平均精度均值*（mAP），它奖励那些能将正确答案在文档排名中位置靠前的检索器。

由于我们需要评估每个产品的召回率，然后对所有产品进行汇总，我们将选择第二种方法。流程图中的每个节点代表一个类，该类通过run()方法接收一些输入并产生一些输出：

```python
class PipelineNode:
    def __init__(self):
        self.outgoing_edges = 1

    def run(self, **kwargs):
        ...
        return (outputs, "outgoing_edge_name")
```

这里kwargs对应于图中前一个节点的输出，在run()方法中进行处理，返回一个包含下一个节点输出的元组，以及出边的名称。唯一其他的要求是包含一个outgoing_edges属性，该属性指示节点的输出数量（在大多数情况下outgoing_edges=1，除非你的流程中有根据某些标准路由输入的分支）。

在我们的案例中，我们需要一个节点来评估检索器，因此我们将使用EvalRetriever类，其run()方法会跟踪哪些文档包含与真实答案匹配的答案。使用这个类，我们可以通过在代表检索器本身的节点之后添加评估节点来构建流程图：

```python
from haystack.pipeline import Pipeline
from haystack.eval import EvalDocuments

class EvalRetrieverPipeline:
    def __init__(self, retriever):
        self.retriever = retriever
        self.eval_retriever = EvalDocuments()
        pipe = Pipeline()
        pipe.add_node(component=self.retriever, name="ESRetriever",
                      inputs=["Query"])
        pipe.add_node(component=self.eval_retriever, name="EvalRetriever",
                      inputs=["ESRetriever"])
        self.pipeline = pipe

pipe = EvalRetrieverPipeline(es_retriever)
```

请注意，每个节点都被赋予一个名称和一个输入列表。在大多数情况下，每个节点只有一个出边，因此我们只需在inputs中包含前一个节点的名称。

现在我们有了评估流程，我们需要传递一些查询及其对应的答案。为此，我们将答案添加到文档存储中的专用标签索引。Haystack提供了一个Label对象，它以标准化的方式表示答案跨度及其元数据。为了填充标签索引，我们将首先通过遍历测试集中的每个问题并提取匹配的答案和额外的元数据来创建一个Label对象列表：

```python
from haystack import Label

labels = []
for i, row in dfs["test"].iterrows():
    # 用于在检索器中进行过滤的元数据
    meta = {"item_id": row["title"], "question_id": row["id"]}
    # 为有答案的问题填充标签
    if len(row["answers.text"]):
        for answer in row["answers.text"]:
            label = Label(
                question=row["question"], answer=answer, id=i, origin=row["id"],
                meta=meta, is_correct_answer=True, is_correct_document=True,
                no_answer=False)
            labels.append(label)
    # 为没有答案的问题填充标签
    else:
        label = Label(
            question=row["question"], answer="", id=i, origin=row["id"],
            meta=meta, is_correct_answer=True, is_correct_document=True,
            no_answer=True)
        labels.append(label)
```

如果我们查看其中一个标签：

```python
print(labels[0])
```

```
{'id': 'e28f5e62-85e8-41b2-8a34-fbff63b7a466', 'created_at': None, 'updated_at': None, 'question': 'What is the tonal balance of these headphones?', 'answer': 'I have been a headphone fanatic for thirty years', 'is_correct_answer': True, 'is_correct_document': True, 'origin': 'd0781d13200014aa25860e44da9d5ea7', 'document_id': None, 'offset_start_in_doc': None, 'no_answer': False, 'model_id': None, 'meta': {'item_id': 'B00001WRSJ', 'question_id': 'd0781d13200014aa25860e44da9d5ea7'}}
```

我们可以看到问答对，以及一个包含唯一问题ID的origin字段，这样我们就可以按问题过滤文档存储。我们还将产品ID添加到了meta字段，以便我们可以按产品过滤标签。现在我们有了标签，可以将它们写入Elasticsearch上的标签索引，如下所示：

```python
document_store.write_labels(labels, index="label")
print(f"""Loaded {document_store.get_label_count(index="label")} \nquestion-answer pairs""")
```

```
Loaded 358 question-answer pairs
```

接下来，我们需要构建问题ID与相应答案之间的映射，以便传递给流程。为了获取所有标签，我们可以使用文档存储的get_all_labels_aggregated()方法，该方法将聚合与唯一ID关联的所有问答对。此方法返回一个MultiLabel对象列表，但在我们的案例中，由于我们按问题ID过滤，我们只得到一个元素。我们可以如下构建聚合标签列表：

```python
labels_agg = document_store.get_all_labels_aggregated(
    index="label",
    open_domain=True,
    aggregate_by_meta=["item_id"]
)
print(len(labels_agg))
```

```
330
```

通过查看其中一个标签，我们可以看到与给定问题相关的所有答案都聚合在一个multiple_answers字段中：

```python
print(labels_agg[109])
```

```
{'question': 'How does the fan work?', 'multiple_answers': ['the fan is really really good', "the fan itself isn't super loud. There is an adjustable dial to change fan speed"], 'is_correct_answer': True, 'is_correct_document': True, 'origin': '5a9b7616541f700f103d21f8ad41bc4b', 'multiple_document_ids': [None, None], 'multiple_offset_start_in_docs': [None, None], 'no_answer': False, 'model_id': None, 'meta': {'item_id': 'B002MU1ZRS'}}
```

我们现在拥有了评估检索器的所有要素，因此让我们定义一个函数，将每个产品相关的每个问答对输入到评估流程中，并在我们的pipe对象中跟踪正确的检索：

```python
def run_pipeline(pipeline, top_k_retriever=10, top_k_reader=4):
    for l in labels_agg:
        _ = pipeline.pipeline.run(
            query=l.question,
            top_k_retriever=top_k_retriever,
            top_k_reader=top_k_reader,
            top_k_eval_documents=top_k_retriever,
            labels=l,
            filters={"item_id": [l.meta["item_id"]], "split": ["test"]})
```

```python
run_pipeline(pipe, top_k_retriever=3)
print(f"Recall@3: {pipe.eval_retriever.recall:.2f}")
```

```
Recall@3: 0.95
```

很好，它起作用了！请注意，我们为top_k_retriever选择了一个特定的值来指定要检索的文档数量。通常，增加此参数会提高召回率，但代价是向阅读器提供更多文档并减慢端到端流程的速度。为了指导我们选择哪个值，我们将创建一个函数，循环遍历多个k值，并计算整个测试集上每个k的召回率：

```python
def evaluate_retriever(retriever, topk_values = [1,3,5,10,20]):
    topk_results = {}

    for topk in topk_values:
        # 创建流程
        p = EvalRetrieverPipeline(retriever)
        # 遍历测试集中的每个问答对
        run_pipeline(p, top_k_retriever=topk)
        # 获取指标
        topk_results[topk] = {"recall": p.eval_retriever.recall}

    return pd.DataFrame.from_dict(topk_results, orient="index")
```

```python
es_topk_df = evaluate_retriever(es_retriever)
```

如果我们绘制结果，可以看到随着k的增加，召回率如何提高：

```python
def plot_retriever_eval(dfs, retriever_names):
    fig, ax = plt.subplots()
    for df, retriever_name in zip(dfs, retriever_names):
```

df.plot(y="recall", ax=ax, label=retriever_name)
plt.xticks(df.index)
plt.ylabel("Top-k Recall")
plt.xlabel("k")
plt.show()

plot_retriever_eval(es_topk_df, ["BM25"])

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_247_0.png)

从图中我们可以看到，在 k = 5 附近有一个拐点，从 k = 10 开始我们几乎获得了完美的召回率。现在让我们来看看使用稠密向量技术检索文档。

## 稠密段落检索

我们已经看到，当稀疏检索器返回 k = 10 个文档时，我们几乎获得了完美的召回率，但我们能否在更小的 k 值下做得更好？这样做的好处是，我们可以将更少的文档传递给阅读器，从而降低问答管道的整体延迟。像 BM25 这样的稀疏检索器的一个众所周知的局限性是，如果用户查询包含与评论不完全匹配的术语，它们可能无法捕获相关文档。一个有前景的替代方案是使用稠密嵌入来表示问题和文档，而当前最先进的架构被称为 *稠密段落检索* (DPR)。<sup>14</sup> DPR 背后的主要思想是使用两个 BERT 模型作为问题和段落的编码器。如图 7-10 所示，这些编码器将输入文本映射到 [CLS] 标记的 *d* 维向量表示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_248_0.png)

在 Haystack 中，我们可以以类似于 BM25 的方式初始化一个 DPR 检索器。除了指定文档存储外，我们还需要为问题和段落选择 BERT 编码器。这些编码器通过向它们提供带有相关（正）段落和不相关（负）段落的问题进行训练，目标是学习到相关的问题-段落对具有更高的相似度。对于我们的用例，我们将使用在 NQ 语料库上以这种方式微调过的编码器：

```python
from haystack.retriever.dense import DensePassageRetriever

dpr_retriever = DensePassageRetriever(document_store=document_store,
    query_embedding_model="facebook/dpr-question_encoder-single-nq-base",
    passage_embedding_model="facebook/dpr-ctx_encoder-single-nq-base",
    embed_title=False)
```

这里我们还设置了 embed_title=False，因为连接文档的标题（即 item_id）不会提供任何额外信息，因为我们是按产品进行过滤的。一旦我们初始化了稠密检索器，下一步就是遍历 Elasticsearch 索引中所有已索引的文档，并应用编码器来更新嵌入表示。这可以按如下方式完成：

```python
document_store.update_embeddings(retriever=dpr_retriever)
```

我们现在准备就绪！我们可以用与评估 BM25 相同的方式评估稠密检索器，并比较 top-k 召回率：

```python
dpr_topk_df = evaluate_retriever(dpr_retriever)
plot_retriever_eval([es_topk_df, dpr_topk_df], ["BM25", "DPR"])
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_249_0.png)

这里我们可以看到，DPR 并没有比 BM25 提供召回率的提升，并且在 k = 3 左右达到饱和。

> **提示**

使用 Facebook 的 FAISS 库作为文档存储可以加速嵌入的相似性搜索。同样，通过在目标领域上进行微调可以提高 DPR 检索器的性能。如果你想了解如何微调 DPR，请查看 Haystack 教程。

既然我们已经探讨了检索器的评估，让我们转向评估阅读器。

## 评估阅读器

在抽取式问答中，有两个主要指标用于评估阅读器：

*精确匹配 (EM)*

一个二元指标，如果预测答案和真实答案的字符完全匹配，则 EM = 1，否则 EM = 0。如果不需要答案，而模型预测了任何文本，则得到 EM = 0。

*F₁ 分数*

衡量精确率和召回率的调和平均值。

让我们通过从 FARM 导入一些辅助函数并将其应用于一个简单的例子来看看这些指标是如何工作的：

```python
from farm.evaluation.squad_evaluation import compute_f1, compute_exact

pred = "about 6000 hours"
label = "6000 hours"
print(f"EM: {compute_exact(label, pred)}")
print(f"F1: {compute_f1(label, pred)}")

EM: 0
F1: 0.8
```

在底层，这些函数首先通过移除标点符号、修正空格和转换为小写来规范化预测和标签。然后将规范化后的字符串作为词袋进行分词，最后在标记级别计算指标。从这个简单的例子中，我们可以看到 EM 是一个比 F₁ 分数严格得多的指标：在预测中添加一个标记就会得到零的 EM。另一方面，F₁ 分数可能无法捕捉到真正错误的答案。例如，如果我们的预测答案跨度是“about 6000 dollars”，那么我们得到：

```python
pred = "about 6000 dollars"
print(f"EM: {compute_exact(label, pred)}")
print(f"F1: {compute_f1(label, pred)}")

EM: 0
F1: 0.4
```

因此，仅依赖 F₁ 分数是具有误导性的，同时跟踪这两个指标是平衡低估（EM）和高估（F₁ 分数）模型性能之间权衡的好策略。

通常，每个问题有多个有效答案，因此这些指标是针对评估集中的每个问题-答案对计算的，并选择所有可能答案中的最佳分数。模型的整体 EM 和 F₁ 分数然后通过对每个问题-答案对的单独分数进行平均获得。

为了评估阅读器，我们将创建一个包含两个节点的新管道：一个阅读器节点和一个用于评估阅读器的节点。我们将使用 EvalAnswers 类，它接收阅读器的预测并计算相应的 EM 和 F₁ 分数。为了与 SQuAD 评估进行比较，我们将使用存储在 EvalAnswers 中的 top_1_em 和 top_1_f1 指标来获取每个查询的最佳答案：

```python
from haystack.eval import EvalAnswers

def evaluate_reader(reader):
    score_keys = ['top_1_em', 'top_1_f1']
    eval_reader = EvalAnswers(skip_incorrect_retrieval=False)
    pipe = Pipeline()
    pipe.add_node(component=reader, name="QAReader", inputs=["Query"])
    pipe.add_node(component=eval_reader, name="EvalReader", inputs=["QAReader"])
    for l in labels_agg:
        doc = document_store.query(l.question,
                                  filters={"question_id":[l.origin]})
        _ = pipe.run(query=l.question, documents=doc, labels=l)
    return {k:v for k,v in eval_reader.__dict__.items() if k in score_keys}

reader_eval = {}
reader_eval["Fine-tune on SQuAD"] = evaluate_reader(reader)
```

注意我们指定了 skip_incorrect_retrieval=False。这是为了确保检索器始终将上下文传递给阅读器（如 SQuAD 评估中那样）。现在我们已经让每个问题都通过了阅读器，让我们打印分数：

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

### 领域适应

尽管在 SQuAD 上微调的模型通常能很好地泛化到其他领域，但我们已经看到，对于 SubjQA，我们模型的 EM 和 $F_1$ 分数比 SQuAD 差很多。这种泛化失败也在其他抽取式 QA 数据集中被观察到，并被理解为 transformer 模型特别容易过拟合到 SQuAD 的证据。¹⁵ 改进阅读器最直接的方法是在 SubjQA 训练集上进一步微调我们的 MiniLM 模型。FARMReader 有一个为此目的设计的 train() 方法，并期望数据采用 SQuAD JSON 格式，其中所有问题-答案对按项目分组，如图 7-11 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_252_0.png)

这是一个相当复杂的数据格式，因此我们需要一些函数和一些 Pandas 技巧来帮助我们进行转换。我们需要做的第一件事是实现一个函数，该函数可以为每个产品 ID 创建关联的 paragraphs 数组。此数组中的每个元素包含一个上下文（即评论）和一个包含问题-答案对的 qas 数组。这是一个构建 paragraphs 数组的函数：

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
```

answers = [
    {"text": text, "answer_start": answer_start}
    for text, answer_start in zip(ans_text, ans_start_idxs)]
is_impossible = False
else:
    answers = []
    is_impossible = True
### 将问答对添加到 qas 中
qas.append({"question": question, "id": qid,
            "is_impossible": is_impossible, "answers": answers})
### 将上下文和问答对添加到 paragraphs 中
paragraphs.append({"qas": qas, "context": review})
return paragraphs

现在，当我们将其应用于与单个产品ID关联的DataFrame的行时，我们得到了SQuAD格式：

product = dfs["train"].query("title == 'B00001P4ZH'")
create_paragraphs(product)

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

最后一步是将此函数应用于每个划分的DataFrame中的每个产品ID。以下 `convert_to_squad()` 函数完成了这个技巧，并将结果存储在 *electronics-{split}.json* 文件中：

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

现在我们已经以正确的格式获得了划分，让我们通过指定训练集和验证集划分的位置以及微调模型的保存位置来微调我们的阅读器：

train_filename = "electronics-train.json"
dev_filename = "electronics-validation.json"

reader.train(data_dir=".", use_gpu=True, n_epochs=1, batch_size=16,
              train_filename=train_filename, dev_filename=dev_filename)

阅读器微调完成后，现在让我们将其在测试集上的性能与我们的基线模型进行比较：

reader_eval["Fine-tune on SQuAD + SubjQA"] = evaluate_reader(reader)
plot_reader_eval(reader_eval)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_254_0.png)

哇，领域适应使我们的EM分数提高了六倍，$F_1$分数也翻了一倍多！此时，你可能会想为什么我们不直接在SubjQA训练集上微调预训练语言模型。一个原因是SubjQA中只有1,295个训练样本，而SQuAD有超过100,000个，所以我们可能会遇到过拟合的挑战。尽管如此，让我们看看朴素微调会产生什么结果。为了公平比较，我们将使用与在SQuAD上微调基线相同的语言模型。和之前一样，我们将使用FARMReader加载模型：

minilm_ckpt = "microsoft/MiniLM-L12-H384-uncased"
minilm_reader = FARMReader(model_name_or_path=minilm_ckpt, progress_bar=False,
                           max_seq_len=max_seq_length, doc_stride=doc_stride,
                           return_no_answer=True)

接下来，我们微调一个epoch：

minilm_reader.train(data_dir=".", use_gpu=True, n_epochs=1, batch_size=16,
                    train_filename=train_filename, dev_filename=dev_filename)

并包含在测试集上的评估：

reader_eval["Fine-tune on SubjQA"] = evaluate_reader(minilm_reader)
plot_reader_eval(reader_eval)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_255_0.png)

我们可以看到，直接在SubjQA上微调语言模型的性能明显差于在SQuAD和SubjQA上微调。

> **警告**

处理小数据集时，评估Transformer模型的最佳实践是使用交叉验证，因为它们容易过拟合。你可以在 [FARM 仓库](https://github.com/deepset-ai/FARM) 中找到如何对SQuAD格式数据集进行交叉验证的示例。

## 评估整个问答流程

现在我们已经了解了如何单独评估阅读器和检索器组件，让我们将它们结合起来衡量我们流程的整体性能。为此，我们需要用阅读器及其评估节点来增强我们的检索器流程。我们看到在 k = 10 时几乎达到了完美的召回率，因此我们可以固定这个值并评估这对阅读器性能的影响（因为与SQuAD风格的评估相比，它现在每个查询会接收多个上下文）：

### 初始化检索器流程
pipe = EvalRetrieverPipeline(es_retriever)
### 添加阅读器节点
eval_reader = EvalAnswers()
pipe.pipeline.add_node(component=reader, name="QAReader",
                      inputs=["EvalRetriever"])
pipe.pipeline.add_node(component=eval_reader, name="EvalReader",
                      inputs=["QAReader"])
### 评估！
run_pipeline(pipe)
### 从阅读器中提取指标
reader_eval["QA Pipeline (top-1)"] = {
    k:v for k,v in eval_reader.__dict__.items()
    if k in ["top_1_em", "top_1_f1"]
}

然后我们可以比较模型在检索器返回的文档中预测答案的 top 1 EM 和 $F_1$ 分数，如图7-12所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_256_0.png)

从这个图中我们可以看到检索器对整体性能的影响。特别是，与SQuAD风格评估中进行的问答对匹配相比，整体性能有所下降。这可以通过增加阅读器允许预测的可能答案数量来规避。

到目前为止，我们只从上下文中提取答案片段，但通常情况下，答案的片段可能分散在整个文档中，我们希望我们的模型将这些片段综合成一个连贯的答案。让我们看看如何使用生成式问答来成功完成这项任务。

## 超越抽取式问答

抽取文档中文本片段作为答案的一个有趣替代方案是使用预训练语言模型生成答案。这种方法通常被称为*抽象式*或*生成式*问答，具有产生更好措辞答案的潜力，这些答案综合了多个段落的证据。虽然不如抽取式问答成熟，但这是一个快速发展的研究领域，因此当你阅读本文时，这些方法很可能已在工业界广泛采用！在本节中，我们将简要介绍当前最先进的技术：*检索增强生成*（RAG）。<sup>16</sup>

RAG扩展了我们在本章中看到的经典检索器-阅读器架构，将阅读器替换为*生成器*，并使用DPR作为检索器。生成器是一个预训练的序列到序列Transformer，如T5或BART，它接收来自DPR的文档潜在向量，然后基于查询和这些文档迭代地生成答案。由于DPR和生成器都是可微分的，整个过程可以端到端地进行微调，如图7-13所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_257_0.png)

为了展示RAG的实际应用，我们将使用之前的DPRetriever，因此我们只需要实例化一个生成器。有两种类型的RAG模型可供选择：

*RAG-Sequence*

- 使用相同的检索文档生成完整答案。具体来说，检索器的 top *k* 个文档被输入生成器，生成器为每个文档生成一个输出序列，然后对结果进行边缘化以获得最佳答案。

*RAG-Token*

- 可以使用不同的文档生成答案中的每个标记。这允许生成器综合多个文档的证据。

由于RAG-Token模型往往比RAG-Sequence模型表现更好，我们将使用在NQ上微调的token模型作为我们的生成器。在Haystack中实例化生成器类似于实例化阅读器，但我们不是指定用于上下文滑动窗口的 `max_seq_length` 和 `doc_stride` 参数，而是指定控制文本生成的超参数：

from haystack.generator.transformers import RAGenerator

generator = RAGenerator(model_name_or_path="facebook/rag-token-nq",
                       embed_title=False, num_beams=5)

这里 `num_beams` 指定了束搜索中使用的束数量（文本生成在第5章中有详细介绍）。就像我们对DPR检索器所做的那样，我们不嵌入文档标题，因为我们的语料库总是按产品ID进行过滤。

接下来要做的是使用Haystack的 `GenerativeQAPipeline` 将检索器和生成器连接起来：

from haystack.pipeline import GenerativeQAPipeline

pipe = GenerativeQAPipeline(generator=generator, retriever=dpr_retriever)

> **注意**

在RAG中，查询编码器和生成器都是端到端训练的，而上下文编码器是冻结的。在Haystack中，GenerativeQAPipeline使用来自RAGenerator的查询编码器和来自DensePassageRetriever的上下文编码器。

现在，让我们通过输入一些关于之前提到的亚马逊Fire平板电脑的查询来试用RAG。为了简化查询，我们将编写一个简单的函数，该函数接收查询并打印出最佳答案：

```python
def generate_answers(query, top_k_generator=3):
    preds = pipe.run(query=query, top_k_generator=top_k_generator,
                     top_k_retriever=5, filters={"item_id":["B0074BW614"]})
    print(f"Question: {preds['query']} \n")
    for idx in range(top_k_generator):
        print(f"Answer {idx+1}: {preds['answers'][idx]['answer']}")
```

好的，现在我们准备进行测试：

```python
generate_answers(query)
```

Question: Is it good for reading?

Answer 1: the screen is absolutely beautiful
Answer 2: the Screen is absolutely beautiful
Answer 3: Kindle fire

这个结果作为答案来说还不错，但它确实表明问题的主观性质让生成器感到困惑。让我们尝试一些更客观的问题：

```python
generate_answers("What is the main drawback?")
```

Question: What is the main drawback?

Answer 1: the price
Answer 2: no flash support
Answer 3: the cost

这个结果更合理了！为了获得更好的结果，我们可以在SubjQA上对RAG进行端到端的微调；我们将此留作练习，但如果你有兴趣探索，🤗 Transformers仓库中有脚本可以帮助你入门。

## 结论

好了，以上是对问答系统的快速概览，你可能还有更多问题想要解答（双关语！）。在本章中，我们讨论了两种问答方法（抽取式和生成式），并研究了两种不同的检索算法（BM25和DPR）。在此过程中，我们看到领域适应可以作为一种简单的技术，显著提升问答系统的性能，我们还了解了一些用于评估此类系统的最常用指标。尽管我们专注于封闭领域问答（即电子产品单一领域），但本章的技术可以轻松推广到开放领域场景；我们推荐阅读Cloudera出色的Fast Forward QA系列，以了解其中涉及的内容。

在实际环境中部署问答系统可能是一件棘手的事情，我们的经验是，其大部分价值首先来自于为最终用户提供有用的搜索功能，其次是抽取式组件。在这方面，阅读器可以以新颖的方式使用，而不仅仅是回答按需用户查询。例如，Grid Dynamics的研究人员能够使用他们的阅读器自动提取客户目录中每个产品的优缺点。他们还表明，阅读器可以通过创建诸如“什么类型的相机？”之类的查询，以零样本方式提取命名实体。鉴于其不成熟和微妙的故障模式，我们建议在穷尽其他两种方法之后再探索生成式问答。解决问答问题的这种“需求层次结构”如图7-14所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_259_0.png)

展望未来，一个令人兴奋的研究领域是多模态问答，它涉及对文本、表格和图像等多种模态的问答。正如MultiModalQA基准测试¹⁷所描述的，此类系统可以使用户能够回答整合不同模态信息的复杂问题，例如“那幅著名的两指相触的画作是何时完成的？”。另一个具有实际商业应用价值的领域是知识图谱问答，其中图的节点对应于现实世界中的实体，它们的关系由边定义。通过将事实编码为（主语，谓语，宾语）三元组，可以使用图来回答关于缺失元素的问题。有关结合Transformer和知识图谱的示例，请参阅Haystack教程。另一个有前景的方向是自动生成问题，作为使用未标记数据或数据增强进行某种形式的无监督/弱监督训练的一种方式。最近的两个例子包括关于“可能被问到的问题”（PAQ）基准测试的论文，以及跨语言环境下的合成数据增强。¹⁸

在本章中，我们已经看到，为了成功地将问答模型用于实际用例，我们需要应用一些技巧，例如实现快速检索管道以进行近实时预测。尽管如此，在生产硬件上将问答模型应用于少量预选文档可能需要几秒钟。虽然这听起来可能不多，但想象一下，如果你必须等待几秒钟才能获得谷歌搜索的结果，你的体验会有多么不同——几秒钟的等待时间可能决定你基于Transformer的应用程序的命运。在下一章中，我们将探讨一些进一步加速模型预测的方法。

1.  尽管在这种特殊情况下，所有人都同意Drop C是最佳的吉他调音方式。
2.  J. Bjerva等人，“SubjQA：一个用于主观性和评论理解的数据集”，（2020）。
3.  正如我们很快将看到的，还有一些旨在产生更健壮模型的*无法回答*的问题。
4.  D. Hendrycks等人，“CUAD：一个用于法律合同审查的专家标注NLP数据集”，（2021）。
5.  P. Rajpurkar等人，“SQuAD：超过10万个用于机器文本理解的问题”，（2016）。
6.  P. Rajpurkar, R. Jia, and P. Liang，“知道你不知道什么：SQuAD中无法回答的问题”，（2018）。
7.  T. Kwiatkowski等人，“自然问题：问答研究的基准”，*计算语言学协会汇刊* 7（2019年3月）：452–466，http://dx.doi.org/10.1162/tacl_a_00276。
8.  W. Wang等人，“MINILM：用于任务无关压缩预训练Transformer的深度自注意力蒸馏”，（2020）。
9.  请注意，token_type_ids并非存在于所有Transformer模型中。在像MiniLM这样的类BERT模型中，token_type_ids在预训练期间也用于纳入下一句预测任务。
10. 有关如何提取这些隐藏状态的详细信息，请参见第2章。
11. 如果一个向量的大部分元素为零，则该向量是稀疏的。
12. 该指南还提供了macOS和Windows的安装说明。
13. 有关使用TF-IDF和BM25进行文档评分的深入解释，请参见D. Jurafsky和J.H. Martin的《语音与语言处理》第3版（Prentice Hall）第23章。
14. V. Karpukhin等人，“用于开放领域问答的密集段落检索”，（2020）。
15. D. Yogatama等人，“学习和评估通用语言智能”，（2019）。
16. P. Lewis等人，“用于知识密集型NLP任务的检索增强生成”，（2020）。
17. A. Talmor等人，“MultiModalQA：基于文本、表格和图像的复杂问答”，（2021）。
18. P. Lewis等人，“PAQ：6500万个可能被问到的问题及其用途”，（2021）；A. Riabi等人，“用于零样本跨语言问答的合成数据增强”，（2020）。

# 第8章. 让Transformer在生产环境中高效运行

在前面的章节中，你已经了解了如何微调Transformer，以在广泛的任务上产生出色的结果。然而，在许多情况下，准确性（或你正在优化的任何指标）是不够的；如果你的最先进模型太慢或太大，无法满足应用程序的业务需求，那么它就不是很有用。一个显而易见的替代方案是训练一个更快、更紧凑的模型，但模型容量的减少通常伴随着性能的下降。那么，当你需要一个快速、紧凑但又高度准确的模型时，你能做什么呢？

在本章中，我们将探讨四种互补的技术，可用于加速预测并减少Transformer模型的内存占用：*知识蒸馏*、*量化*、*剪枝*以及使用开放神经网络交换（ONNX）格式和ONNX Runtime（ORT）进行*图优化*。我们还将看到如何将其中一些技术结合起来，以产生显著的性能提升。例如，Roblox工程团队在他们的文章“我们如何将BERT扩展到在CPU上服务每天超过10亿次请求”中就采用了这种方法，如图8-1所示，他们发现结合知识蒸馏和量化使他们的BERT分类器的延迟和吞吐量提高了30倍以上！

## 意图检测案例研究

假设我们正在为公司的呼叫中心构建一个基于文本的助手，以便客户无需与人工客服沟通即可查询账户余额或进行预订。为了理解客户的目标，我们的助手需要能够将各种自然语言文本分类到一组预定义的行动或*意图*中。例如，客户可能会发送如下关于即将到来的旅行的消息：

> 嘿，我想从11月1日到11月15日在巴黎租一辆车，我需要一辆15座的面包车

我们的意图分类器可以自动将其归类为*汽车租赁*意图，然后触发相应的行动和响应。为了在生产环境中保持稳健，我们的分类器还需要能够处理*超出范围*的查询，即客户提出的问题不属于任何预定义的意图，系统应给出一个回退响应。例如，在图8-2所示的第二种情况中，客户询问了一个关于体育的问题（这超出了范围），而文本助手错误地将其分类为已知的范围内意图之一，并返回了发薪日响应。在第三种情况中，文本助手经过训练可以检测超出范围的查询（通常标记为单独的类别），并告知客户它可以回答哪些主题的问题。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_264_0.png)

图8-2. 人类（右侧）与基于文本的个人财务助手（左侧）之间的三次交流（由Stefan Larson等人提供）

作为基线，我们微调了一个BERT-base模型，在CLINC150数据集上达到了约94%的准确率。¹ 该数据集包含22,500个范围内查询，涵盖150个意图和10个领域（如银行和旅行），还包括1,200个属于oos意图类别的超出范围查询。在实践中，我们也会收集自己的内部数据集，但使用公开数据是快速迭代和生成初步结果的好方法。

首先，让我们从Hugging Face Hub下载我们微调好的模型，并将其包装在用于文本分类的管道中：

```python
from transformers import pipeline

bert_ckpt = "transformersbook/bert-base-uncased-finetuned-clinc"
pipe = pipeline("text-classification", model=bert_ckpt)
```

现在我们有了管道，可以传递一个查询来获取模型预测的意图和置信度分数：

```python
query = "Hey, I'd like to rent a vehicle from Nov 1st to Nov 15th in Paris and I need a 15 passenger van"
pipe(query)
```

```
[{'label': 'car_rental', 'score': 0.549003541469574}]
```

很好，car_rental意图是合理的。现在让我们看看如何创建一个基准测试，用于评估我们基线模型的性能。

## 创建性能基准

与其他机器学习模型一样，在生产环境中部署Transformer模型需要在几个约束之间进行权衡，最常见的有：²

*模型性能*

我们的模型在一个精心设计的、反映生产数据的测试集上表现如何？当错误成本很高（最好通过人在回路中来缓解），或者我们需要对数百万个样本进行推理且模型指标的微小改进能转化为整体上的巨大收益时，这一点尤为重要。

*延迟*

我们的模型能多快地提供预测？我们通常在处理大量流量的实时环境中关心延迟，例如Stack Overflow需要一个分类器来快速[检测网站上不受欢迎的评论](https://stackoverflow.com/questions/58819895/how-to-detect-unwelcome-comments-on-the-website)。

*内存*

我们如何部署像GPT-2或T5这样需要数GB磁盘存储和RAM的数十亿参数模型？内存在移动设备或边缘设备中扮演着特别重要的角色，因为模型必须在没有强大云服务器访问权限的情况下生成预测。

未能解决这些约束可能会对应用程序的用户体验产生负面影响。更常见的是，它可能导致运行昂贵的云服务器的成本膨胀，而这些服务器可能只需要处理少量请求。为了探索如何使用各种压缩技术优化每个约束，让我们首先创建一个简单的基准测试，用于测量给定管道和测试集的每个量。我们需要的框架由以下类给出：

```python
class PerformanceBenchmark:
    def __init__(self, pipeline, dataset, optim_type="BERT baseline"):
        self.pipeline = pipeline
        self.dataset = dataset
        self.optim_type = optim_type

    def compute_accuracy(self):
        # We'll define this later
        pass

    def compute_size(self):
        # We'll define this later
        pass

    def time_pipeline(self):
        # We'll define this later
        pass

    def run_benchmark(self):
        metrics = {}
        metrics[self.optim_type] = self.compute_size()
        metrics[self.optim_type].update(self.time_pipeline())
        metrics[self.optim_type].update(self.compute_accuracy())
        return metrics
```

我们定义了一个optim_type参数来跟踪本章将涵盖的不同优化技术。我们将使用run_benchmark()方法将所有指标收集到一个字典中，键由optim_type给出。

现在让我们通过计算模型在测试集上的准确率来充实这个类。首先我们需要一些测试数据，所以让我们下载用于微调基线模型的CLINC150数据集。我们可以使用🤗 Datasets从Hub获取数据集，如下所示：

```python
from datasets import load_dataset

clinc = load_dataset("clinc_oos", "plus")
```

这里，plus配置指的是包含超出范围训练示例的子集。CLINC150数据集中的每个示例由text列中的查询及其对应的意图组成。我们将使用测试集来基准测试我们的模型，所以让我们看看数据集的一个示例：

```python
sample = clinc["test"][42]
sample
```

```
{'intent': 133, 'text': 'transfer $100 from my checking to saving account'}
```

意图以ID形式提供，但我们可以通过访问数据集的features属性轻松获取到字符串的映射（反之亦然）：

```python
intents = clinc["test"].features["intent"]
intents.int2str(sample["intent"])
```

```
'transfer'
```

现在我们对CLINC150数据集的内容有了基本了解，让我们实现PerformanceBenchmark的compute_accuracy()方法。由于数据集在各个意图类别上是平衡的，我们将使用准确率作为指标。我们可以使用🤗 Datasets加载此指标，如下所示：

```python
from datasets import load_metric

accuracy_score = load_metric("accuracy")
```

准确率指标期望预测值和参考值（即真实标签）为整数。我们可以使用管道从text字段提取预测，然后使用intents对象的str2int()方法将每个预测映射到其对应的ID。以下代码在返回数据集上的准确率之前，将所有预测和标签收集到列表中。让我们也将其添加到我们的PerformanceBenchmark类中：

## 通过知识蒸馏压缩模型

知识蒸馏是一种通用方法，用于训练一个更小的*学生*模型，以模仿一个更慢、更大但性能更好的*教师*模型的行为。该方法最初于2006年在集成模型的背景下提出，^3 后来在2015年一篇著名的论文中得到推广，该论文将该方法推广到深度神经网络，并应用于图像分类和自动语音识别。^4

鉴于预训练语言模型参数规模不断增长的趋势（截至撰写本文时，最大的模型已超过一万亿参数），^5 知识蒸馏也成为压缩这些巨大模型、使其更适合构建实际应用的流行策略。

## 用于微调的知识蒸馏

那么，在训练过程中，知识实际上是如何从教师“蒸馏”或转移到学生的呢？对于像微调这样的监督任务，其主要思想是用教师提供的“软概率”分布来增强真实标签，这些软概率为学生提供了互补的学习信息。例如，如果我们基于BERT的分类器为多个意图分配了高概率，那么这可能表明这些意图在特征空间中彼此接近。通过训练学生模仿这些概率，目标是蒸馏出教师学到的一些“暗知识”⁶——即仅从标签中无法获得的知识。

从数学上讲，其工作原理如下。假设我们将输入序列 $x$ 输入给教师模型，生成一个logits向量 $\mathbf{z}(x) = [z_1(x), \dots, z_N(x)]$。我们可以通过应用softmax函数将这些logits转换为概率：

$$
p_i(x) = \frac{\exp(z_i(x))}{\sum_j \exp(z_j(x))}
$$

但这并不完全是我们想要的，因为在许多情况下，教师会为一个类别分配高概率，而其他所有类别的概率都接近于零。当这种情况发生时，教师除了真实标签外并没有提供太多额外信息。因此，我们通过在应用softmax之前使用温度超参数 $T$ 缩放logits来“软化”概率：⁷

$$
p_i(x) = \frac{\exp(z_i(x)/T)}{\sum_j \exp(z_j(x)/T)}
$$

如图8-3所示，较高的 $T$ 值会产生更平滑的类别概率分布，并揭示出教师为每个训练样本学到的决策边界的更多信息。当 T = 1 时，我们恢复原始的softmax分布。

---

```python
def compute_accuracy(self):
    """This overrides the PerformanceBenchmark.compute_accuracy() method"""
    preds, labels = [], []
    for example in self.dataset:
        pred = self.pipeline(example["text"])[0]["label"]
        label = example["intent"]
        preds.append(intents.str2int(pred))
        labels.append(label)
    accuracy = accuracy_score.compute(predictions=preds, references=labels)
    print(f"Accuracy on test set - {accuracy['accuracy']:.3f}")
    return accuracy

PerformanceBenchmark.compute_accuracy = compute_accuracy
```

接下来，让我们使用PyTorch的 `torch.save()` 函数将模型序列化到磁盘，以计算模型的大小。在底层，`torch.save()` 使用Python的pickle模块，可以用于保存从模型、张量到普通Python对象的任何内容。在PyTorch中，保存模型的推荐方式是使用其 `state_dict`，这是一个Python字典，将模型中的每一层映射到其可学习参数（即权重和偏置）。让我们看看基线模型的 `state_dict` 中存储了什么：

```python
list(pipe.model.state_dict().items())[42]
```

```python
('bert.encoder.layer.2.attention.self.value.weight',
 tensor([[-1.0526e-02, -3.2215e-02,  2.2097e-02,  ..., -6.0953e-03,
           4.6521e-03,  2.9844e-02],
         [-1.4964e-02, -1.0915e-02,  5.2396e-04,  ...,  3.2047e-05,
          -2.6890e-02, -2.1943e-02],
         [-2.9640e-02, -3.7842e-03, -1.2582e-02,  ..., -1.0917e-02,
           3.1152e-02, -9.7786e-03],
         ...,
         [-1.5116e-02, -3.3226e-02,  4.2063e-02,  ..., -5.2652e-03,
           1.1093e-02,  2.9703e-03],
         [-3.6809e-02,  5.6848e-02, -2.6544e-02,  ..., -4.0114e-02,
           6.7487e-03,  1.0511e-03],
         [-2.4961e-02,  1.4747e-03, -5.4271e-02,  ...,  2.0004e-02,
           2.3981e-02, -4.2880e-02]]))
```

我们可以清楚地看到，每个键值对对应于BERT中的一个特定层和张量。因此，如果我们用以下方式保存模型：

```python
torch.save(pipe.model.state_dict(), "model.pt")
```

然后我们可以使用Python `pathlib` 模块中的 `Path.stat()` 函数来获取底层文件的信息。特别是，`Path("model.pt").stat().st_size` 将以字节为单位给出模型大小。让我们将所有这些整合到 `compute_size()` 函数中，并将其添加到 `PerformanceBenchmark`：

```python
import torch
from pathlib import Path

def compute_size(self):
    """This overrides the PerformanceBenchmark.compute_size() method"""
    state_dict = self.pipeline.model.state_dict()
    tmp_path = Path("model.pt")
    torch.save(state_dict, tmp_path)
    # Calculate size in megabytes
    size_mb = Path(tmp_path).stat().st_size / (1024 * 1024)
    # Delete temporary file
    tmp_path.unlink()
    print(f"Model size (MB) - {size_mb:.2f}")
    return {"size_mb": size_mb}

PerformanceBenchmark.compute_size = compute_size
```

最后，让我们实现 `time_pipeline()` 函数，以便我们可以测量每个查询的平均延迟。对于此应用，延迟指的是将文本查询输入到管道并从模型返回预测意图所需的时间。在底层，管道也会对文本进行分词，但这比生成预测快约一千倍，因此对总延迟的贡献可以忽略不计。测量代码片段执行时间的一种简单方法是使用Python `time` 模块中的 `perf_counter()` 函数。该函数比 `time.time()` 函数具有更好的时间分辨率，非常适合获得精确结果。

我们可以使用 `perf_counter()` 来计时我们的管道，方法是传入测试查询并计算开始和结束之间的时间差（以毫秒为单位）：

```python
from time import perf_counter

for _ in range(3):
    start_time = perf_counter()
    _ = pipe(query)
    latency = perf_counter() - start_time
    print(f"Latency (ms) - {1000 * latency:.3f}")
```

```
Latency (ms) - 85.367
Latency (ms) - 85.241
Latency (ms) - 87.275
```

这些结果显示延迟存在相当大的波动，并表明每次运行代码时，对管道进行单次计时可能会得到截然不同的结果。因此，我们将收集多次运行的延迟，然后使用所得分布来计算均值和标准差，这将使我们了解数值的离散程度。以下代码实现了我们需要的功能，并包含一个在执行实际计时运行之前预热CPU的阶段：

```python
import numpy as np

def time_pipeline(self, query="What is the pin number for my account?"):
    """This overrides the PerformanceBenchmark.time_pipeline() method"""
    latencies = []
    # Warmup
    for _ in range(10):
        _ = self.pipeline(query)
    # Timed run
    for _ in range(100):
        start_time = perf_counter()
        _ = self.pipeline(query)
        latency = perf_counter() - start_time
        latencies.append(latency)
    # Compute run statistics
    time_avg_ms = 1000 * np.mean(latencies)
    time_std_ms = 1000 * np.std(latencies)
    print(f"Average latency (ms) - {time_avg_ms:.2f} +/- {time_std_ms:.2f}")
    return {"time_avg_ms": time_avg_ms, "time_std_ms": time_std_ms}

PerformanceBenchmark.time_pipeline = time_pipeline
```

为了简单起见，我们将对所有模型使用相同的查询值进行基准测试。通常，延迟将取决于查询长度，一个好的做法是使用模型在生产环境中可能遇到的查询来对模型进行基准测试。

现在我们的 `PerformanceBenchmark` 类已经完成，让我们来试用一下！首先，让我们对我们的BERT基线进行基准测试。对于基线模型，我们只需要传入管道和我们希望执行基准测试的数据集。我们将结果收集在 `perf_metrics` 字典中，以跟踪每个模型的性能：

```python
pb = PerformanceBenchmark(pipe, clinc["test"])
perf_metrics = pb.run_benchmark()
```

```
Model size (MB) - 418.16
Average latency (ms) - 54.20 +/- 1.91
Accuracy on test set - 0.867
```

现在我们有了一个参考点，让我们来看看我们的第一种压缩技术：知识蒸馏。

> **注意**
> 平均延迟值将因您运行的硬件类型而异。例如，通过在GPU上运行推理通常可以获得更好的性能，因为它支持批处理。对于本章而言，重要的是模型之间延迟的相对差异。一旦我们确定了性能最佳的模型，我们就可以探索不同的后端来减少绝对延迟（如果需要的话）。

由于学生模型也会产生自己的软化概率 $q_i(x)$，我们可以使用 KL 散度来衡量两个概率分布之间的差异：

$$D_{KL}(p, q) = \sum_i p_i(x) \log \frac{p_i(x)}{q_i(x)}$$

通过 KL 散度，我们可以计算出用学生模型近似教师模型的概率分布时损失了多少信息。这使我们能够定义一个知识蒸馏损失：

$$L_{KD} = T^2 D_{KL}$$

其中 $T^2$ 是一个归一化因子，用于解释由软标签产生的梯度大小按 $1/T^2$ 缩放的事实。对于分类任务，学生损失是蒸馏损失与真实标签的常规交叉熵损失 $L_{CE}$ 的加权平均：

$$L_{student} = \alpha L_{CE} + (1 - \alpha) L_{KD}$$

其中 $\alpha$ 是一个控制每个损失相对强度的超参数。整个过程的示意图如图 8-4 所示；在推理时，温度被设置为 1 以恢复标准的 softmax 概率。

图 8-4. 知识蒸馏过程

## 用于预训练的知识蒸馏

知识蒸馏也可以在预训练期间使用，以创建一个通用的学生模型，该模型随后可以在下游任务上进行微调。在这种情况下，教师是一个像 BERT 这样的预训练语言模型，它将其关于掩码语言建模的知识转移给学生。例如，在 DistilBERT 论文^8 中，掩码语言建模损失 $L_{mlm}$ 增加了一个来自知识蒸馏的项和一个余弦嵌入损失 $L_{cos} = 1 - \cos(h_s, h_t)$，以对齐教师和学生之间隐藏状态向量的方向：

$$L_{DistilBERT} = \alpha L_{mlm} + \beta L_{KD} + \gamma L_{cos}$$

既然我们已经有了一个微调过的 BERT-base 模型，让我们看看如何使用知识蒸馏来微调一个更小、更快的模型。为此，我们需要一种方法来用 $L_{KD}$ 项增强交叉熵损失。幸运的是，我们可以通过创建自己的训练器来实现这一点！

## 创建知识蒸馏训练器

要实现知识蒸馏，我们需要在 Trainer 基类中添加一些内容：

- 新的超参数 $\alpha$ 和 $T$，它们控制蒸馏损失的相对权重以及标签的概率分布应该被平滑的程度
- 微调过的教师模型，在我们的例子中是 BERT-base
- 一个将交叉熵损失与知识蒸馏损失结合起来的新损失函数

添加新的超参数相当简单，因为我们只需要继承 TrainingArguments 并将它们作为新属性包含进来：

```python
from transformers import TrainingArguments

class DistillationTrainingArguments(TrainingArguments):
    def __init__(self, *args, alpha=0.5, temperature=2.0, **kwargs):
        super().__init__(*args, **kwargs)
        self.alpha = alpha
        self.temperature = temperature
```

对于训练器本身，我们需要一个新的损失函数。实现这一点的方法是继承 Trainer 并重写 compute_loss() 方法，以包含知识蒸馏损失项 $L_{KD}$：

```python
import torch.nn as nn
import torch.nn.functional as F
from transformers import Trainer

class DistillationTrainer(Trainer):
    def __init__(self, *args, teacher_model=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.teacher_model = teacher_model

    def compute_loss(self, model, inputs, return_outputs=False):
        outputs_stu = model(**inputs)
        # Extract cross-entropy loss and logits from student
        loss_ce = outputs_stu.loss
        logits_stu = outputs_stu.logits
        # Extract logits from teacher
        with torch.no_grad():
            outputs_tea = self.teacher_model(**inputs)
            logits_tea = outputs_tea.logits
        # Soften probabilities and compute distillation loss
        loss_fct = nn.KLDivLoss(reduction="batchmean")
        loss_kd = self.args.temperature ** 2 * loss_fct(
            F.log_softmax(logits_stu / self.args.temperature, dim=-1),
            F.softmax(logits_tea / self.args.temperature, dim=-1))
        # Return weighted student loss
        loss = self.args.alpha * loss_ce + (1. - self.args.alpha) * loss_kd
        return (loss, outputs_stu) if return_outputs else loss
```

让我们稍微解析一下这段代码。当我们实例化 DistillationTrainer 时，我们传递一个 teacher_model 参数，该参数包含一个已经在我们的任务上微调过的教师模型。接下来，在 compute_loss() 方法中，我们从学生和教师模型中提取 logits，按温度进行缩放，然后用 softmax 进行归一化，之后再传递给 PyTorch 的 nn.KLDivLoss() 函数来计算 KL 散度。nn.KLDivLoss() 的一个特点是它期望输入是 log 概率的形式，而标签是普通概率。这就是为什么我们使用 F.log_softmax() 函数来归一化学生的 logits，而教师的 logits 则通过标准的 softmax 转换为概率。nn.KLDivLoss() 中的 reduction=batchmean 参数指定我们在批次维度上对损失取平均值。

> **提示**
> 你也可以使用 🤗 Transformers 库的 Keras API 来执行知识蒸馏。为此，你需要实现一个自定义的 Distiller 类，该类重写 tf.keras.Model() 的 train_step()、test_step() 和 compile() 方法。有关如何执行此操作的示例，请参阅 Keras 文档。

## 选择一个好的学生模型初始化

现在我们有了自定义训练器，你可能有的第一个问题是应该为学生选择哪个预训练语言模型？通常，我们应该为学生选择一个更小的模型，以减少延迟和内存占用。文献中的一个经验法则是，当教师和学生属于相同的*模型类型*时，知识蒸馏效果最佳。⁹ 一个可能的原因是，不同的模型类型，比如 BERT 和 RoBERTa，可能具有不同的输出嵌入空间，这阻碍了学生模仿教师的能力。在我们的案例研究中，教师是 BERT，因此 DistilBERT 是初始化学生的自然候选者，因为它减少了 40% 的参数，并且已被证明在下游任务上能取得强劲的结果。

首先，我们需要对查询进行分词和编码，所以让我们从 DistilBERT 实例化分词器，并创建一个简单的 tokenize_text() 函数来处理预处理：

```python
from transformers import AutoTokenizer

student_ckpt = "distilbert-base-uncased"
student_tokenizer = AutoTokenizer.from_pretrained(student_ckpt)

def tokenize_text(batch):
    return student_tokenizer(batch["text"], truncation=True)

clinc_enc = clinc.map(tokenize_text, batched=True, remove_columns=["text"])
clinc_enc = clinc_enc.rename_column("intent", "labels")
```

在这里，我们移除了文本列，因为不再需要它，并且还将意图列重命名为标签，以便训练器可以自动检测它。¹⁰

现在我们已经处理了文本，接下来需要做的是为我们的 DistillationTrainer 定义超参数和 compute_metrics() 函数。我们还将把所有的模型推送到 Hugging Face Hub，所以让我们先登录我们的账户：

```python
from huggingface_hub import notebook_login

notebook_login()
```

接下来，我们将定义训练期间要跟踪的指标。正如我们在性能基准测试中所做的那样，我们将使用准确率作为主要指标。这意味着我们可以在 DistillationTrainer 中包含的 compute_metrics() 函数中重用我们的 accuracy_score() 函数：

```python
def compute_metrics(pred):
    predictions, labels = pred
    predictions = np.argmax(predictions, axis=1)
    return accuracy_score.compute(predictions=predictions, references=labels)
```

在这个函数中，来自序列建模头的预测以 logits 的形式出现，因此我们使用 np.argmax() 函数来找到最自信的类别预测，并将其与真实标签进行比较。

接下来我们需要定义训练参数。为了热身，我们将设置 $\alpha = 1$，以查看 DistilBERT 在没有任何来自教师信号的情况下的表现。¹¹ 然后我们将把我们的微调模型推送到一个名为 distilbert-base-uncased-finetuned-clinc 的新仓库，所以我们只需要在 DistillationTrainingArguments 的 output_dir 参数中指定这一点：

```python
batch_size = 48

finetuned_ckpt = "distilbert-base-uncased-finetuned-clinc"
student_training_args = DistillationTrainingArguments(
    output_dir=finetuned_ckpt, evaluation_strategy = "epoch",
    num_train_epochs=5, learning_rate=2e-5,
    per_device_train_batch_size=batch_size,
    per_device_eval_batch_size=batch_size, alpha=1, weight_decay=0.01,
    push_to_hub=True)
```

我们还调整了一些默认的超参数值，比如训练轮数、权重衰减和学习率。接下来要做的是初始化一个学生模型。由于我们将使用训练器进行多次运行，我们将创建一个 student_init() 函数来初始化模型每次运行时。当我们将此函数传递给`DistillationTrainer`时，这将确保每次调用`train()`方法时都会初始化一个新模型。

我们还需要做的一件事是为学生模型提供每个意图与标签ID之间的映射。这些映射可以从我们在流程中下载的BERT-base模型中获取：

```
id2label = pipe.model.config.id2label
label2id = pipe.model.config.label2id
```

有了这些映射，我们现在可以使用我们在第3章和第4章中遇到的`AutoConfig`类创建一个自定义模型配置。让我们用它来为我们的学生模型创建一个包含标签映射信息的配置：

```
from transformers import AutoConfig

num_labels = intents.num_classes
student_config = (AutoConfig
                  .from_pretrained(student_ckpt, num_labels=num_labels,
                                   id2label=id2label, label2id=label2id))
```

这里我们还指定了模型应该预期的类别数量。然后我们可以将此配置提供给`AutoModelForSequenceClassification`类的`from_pretrained()`函数，如下所示：

```
import torch
from transformers import AutoModelForSequenceClassification

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

def student_init():
    return (AutoModelForSequenceClassification
            .from_pretrained(student_ckpt, config=student_config).to(device))
```

现在我们有了蒸馏训练器所需的所有要素，所以让我们加载教师模型并进行微调：

```
teacher_ckpt = "transformersbook/bert-base-uncased-finetuned-clinc"
teacher_model = (AutoModelForSequenceClassification
                 .from_pretrained(teacher_ckpt, num_labels=num_labels)
                 .to(device))
```

```
distilbert_trainer = DistillationTrainer(model_init=student_init,
    teacher_model=teacher_model, args=student_training_args,
    train_dataset=clinc_enc['train'], eval_dataset=clinc_enc['validation'],
    compute_metrics=compute_metrics, tokenizer=student_tokenizer)
```

```
distilbert_trainer.train()
```

| Epoch | Training Loss | Validation Loss | Accuracy |
|---|---|---|---|
| 1 | 4.2923 | 3.289337 | 0.742258 |
| 2 | 2.6307 | 1.883680 | 0.828065 |
| 3 | 1.5483 | 1.158315 | 0.896774 |
| 4 | 1.0153 | 0.861815 | 0.909355 |
| 5 | 0.7958 | 0.777289 | 0.917419 |

与BERT-base教师模型达到的94%准确率相比，验证集上92%的准确率看起来相当不错。既然我们已经微调了DistilBERT，让我们将模型推送到Hub，以便以后可以重用它：

```
distilbert_trainer.push_to_hub("Training completed!")
```

现在我们的模型已安全存储在Hub上，我们可以立即将其用于性能基准测试的流程中：

```
finetuned_ckpt = "transformersbook/distilbert-base-uncased-finetuned-clinc"
pipe = pipeline("text-classification", model=finetuned_ckpt)
```

然后我们可以将此流程传递给我们的`PerformanceBenchmark`类，以计算与此模型相关的指标：

```
optim_type = "DistilBERT"
pb = PerformanceBenchmark(pipe, clinc["test"], optim_type=optim_type)
perf_metrics.update(pb.run_benchmark())
```

Model size (MB) - 255.89
Average latency (ms) - 27.53 +/- 0.60
Accuracy on test set - 0.858

为了将这些结果与我们的基线进行比较，让我们创建一个准确率与延迟的散点图，其中每个点的半径对应于磁盘上模型的大小。以下函数实现了我们需要的功能，并将当前优化类型标记为虚线圆圈，以帮助与之前的结果进行比较：

```
import pandas as pd

def plot_metrics(perf_metrics, current_optim_type):
    df = pd.DataFrame.from_dict(perf_metrics, orient='index')

    for idx in df.index:
        df_opt = df.loc[idx]
        # Add a dashed circle around the current optimization type
        if idx == current_optim_type:
            plt.scatter(df_opt["time_avg_ms"], df_opt["accuracy"] * 100,
                        alpha=0.5, s=df_opt["size_mb"], label=idx,
                        marker='$\u25CC$')
        else:
            plt.scatter(df_opt["time_avg_ms"], df_opt["accuracy"] * 100,
                        s=df_opt["size_mb"], label=idx, alpha=0.5)

    legend = plt.legend(bbox_to_anchor=(1,1))
    for handle in legend.legendHandles:
        handle.set_sizes([20])

    plt.ylim(80,90)
    # Use the slowest model to define the x-axis range
    xlim = int(perf_metrics["BERT baseline"]["time_avg_ms"] + 3)
    plt.xlim(1, xlim)
    plt.ylabel("Accuracy (%)")
    plt.xlabel("Average latency (ms)")
    plt.show()

plot_metrics(perf_metrics, optim_type)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_285_0.png)

从图中我们可以看到，通过使用更小的模型，我们成功地显著降低了平均延迟。而这一切仅仅以准确率降低略高于1%为代价！让我们看看是否能通过纳入教师的蒸馏损失并找到合适的α和T值来缩小最后的差距。

## 使用Optuna寻找合适的超参数

为了找到合适的α和T值，我们可以在二维参数空间上进行网格搜索。但一个好得多的替代方案是使用*Optuna*，<sup>12</sup>它是一个专为这类任务设计的优化框架。Optuna通过一个目标函数来表述搜索问题，该函数通过多次*试验*进行优化。例如，假设我们希望最小化Rosenbrock的“香蕉函数”：

f ( x , y ) = (1-x) 2 + 100 (y-x 2 ) 2

这是优化框架的一个著名测试案例。如图8-5所示，该函数因其弯曲的等高线而得名，并在( x , y ) = ( 1 , 1 )处有一个全局最小值。找到山谷是一个简单的优化问题，但收敛到全局最小值则不然。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_286_0.png)

图8-5. 两个变量的Rosenbrock函数图

在Optuna中，我们可以通过定义一个返回f ( x , y )值的`objective()`函数来找到f ( x , y )的最小值：

```
def objective(trial):
    x = trial.suggest_float("x", -2, 2)
    y = trial.suggest_float("y", -2, 2)
    return (1 - x) ** 2 + 100 * (y - x ** 2) ** 2
```

`trial.suggest_float`对象指定了要均匀采样的参数范围；Optuna还提供了`suggest_int`和`suggest_categorical`分别用于整数和分类参数。Optuna将多次试验收集为一个*study*，因此要创建一个study，我们只需将`objective()`函数传递给`study.optimize()`，如下所示：

```
import optuna

study = optuna.create_study()
study.optimize(objective, n_trials=1000)
```

study完成后，我们可以如下找到最佳参数：

```
study.best_params

{'x': 1.003024865971437, 'y': 1.00315167589307}
```

我们看到，经过一千次试验，Optuna成功找到了与全局最小值相当接近的*x*和*y*值。要在🤗 Transformers中使用Optuna，我们使用类似的逻辑，首先定义我们希望优化的超参数空间。除了α和T，我们还将包括训练轮数，如下所示：

```
def hp_space(trial):
    return {"num_train_epochs": trial.suggest_int("num_train_epochs", 5, 10),
            "alpha": trial.suggest_float("alpha", 0, 1),
            "temperature": trial.suggest_int("temperature", 2, 20)}
```

使用Trainer运行超参数搜索非常简单；我们只需要指定要运行的试验次数和优化方向。因为我们希望获得最佳准确率，所以在Trainer的`hyperparameter_search()`方法中指定`direction="maximize"`，并传递超参数搜索空间，如下所示：

```
best_run = distilbert_trainer.hyperparameter_search(
    n_trials=20, direction="maximize", hp_space=hp_space)
```

`hyperparameter_search()`方法返回一个`BestRun`对象，其中包含被最大化的目标值（默认情况下是所有指标的总和）以及该次运行使用的超参数：

```
print(best_run)
```

```
BestRun(run_id='1', objective=0.927741935483871,
hyperparameters={'num_train_epochs': 10, 'alpha': 0.12468168730193585,
'temperature': 7})
```

这个α值告诉我们，大部分训练信号来自知识蒸馏项。让我们用这些值更新我们的训练参数，并运行最终的训练：

```
for k,v in best_run.hyperparameters.items():
    setattr(student_training_args, k, v)

### Define a new repository to store our distilled model
distilled_ckpt = "distilbert-base-uncased-distilled-clinc"
student_training_args.output_dir = distilled_ckpt

### Create a new Trainer with optimal parameters
distil_trainer = DistillationTrainer(model_init=student_init,
    teacher_model=teacher_model, args=student_training_args,
    train_dataset=clinc_enc['train'], eval_dataset=clinc_enc['validation'],
    compute_metrics=compute_metrics, tokenizer=student_tokenizer)

distil_trainer.train();
```

| 轮次 | 训练损失 | 验证损失 | 准确率 |
| :--- | :--- | :--- | :--- |
| 1 | 0.9031 | 0.574540 | 0.736452 |
| 2 | 0.4481 | 0.285621 | 0.874839 |
| 3 | 0.2528 | 0.179766 | 0.918710 |
| 4 | 0.1760 | 0.139828 | 0.929355 |
| 5 | 0.1416 | 0.121053 | 0.934839 |
| 6 | 0.1243 | 0.111640 | 0.934839 |
| 7 | 0.1133 | 0.106174 | 0.937742 |
| 8 | 0.1075 | 0.103526 | 0.938710 |
| 9 | 0.1039 | 0.101432 | 0.938065 |
| 10 | 0.1018 | 0.100493 | 0.939355 |

值得注意的是，尽管学生模型的参数量几乎只有教师模型的一半，我们仍然成功地将其训练到与教师模型相当的准确率！让我们将模型推送到 Hub 以备将来使用：

```
distil_trainer.push_to_hub("Training complete")
```

## 对我们的蒸馏模型进行基准测试

既然我们有了一个准确的学生模型，让我们创建一个管道并重新进行基准测试，看看它在测试集上的表现如何：

```
distilled_ckpt = "transformersbook/distilbert-base-uncased-distilled-clinc"
pipe = pipeline("text-classification", model=distilled_ckpt)
optim_type = "Distillation"
pb = PerformanceBenchmark(pipe, clinc["test"], optim_type=optim_type)
perf_metrics.update(pb.run_benchmark())
```

模型大小 (MB) - 255.89
平均延迟 (ms) - 25.96 +/- 1.63
测试集准确率 - 0.868

为了理解这些结果，让我们也用 `plot_metrics()` 函数将它们可视化：

```
plot_metrics(perf_metrics, optim_type)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_291_0.png)

正如预期的那样，与 DistilBERT 基准相比，模型大小和延迟基本保持不变，但准确率有所提高，甚至超过了教师模型的表现！解释这一惊人结果的一种方式是，教师模型可能没有像学生模型那样系统地进行微调。这很好，但我们实际上可以使用一种称为**量化**的技术进一步压缩我们的蒸馏模型。这就是下一节的主题。

## 通过量化使模型更快

我们现在看到，通过知识蒸馏，我们可以将教师模型的信息转移到一个更小的学生模型中，从而降低运行推理的计算和内存成本。量化则采用了不同的方法；它不是减少计算次数，而是通过使用低精度数据类型（如 8 位整数 (INT8) 而不是通常的 32 位浮点数 (FP32)）来表示权重和激活值，从而使计算效率大大提高。减少位数意味着最终模型所需的内存存储更少，并且像矩阵乘法这样的操作可以使用整数运算更快地执行。值得注意的是，这些性能提升可以在几乎不损失准确率的情况下实现！

### 浮点数和定点数入门

如今，大多数 Transformer 模型都是使用浮点数（通常是 FP32 或 FP16 和 FP32 的混合）进行预训练和微调的，因为它们提供了所需的精度来适应权重、激活值和梯度非常不同的范围。像 FP32 这样的浮点数表示 32 位的序列，这些位按*符号*、*指数*和*尾数*进行分组。符号决定数字是正还是负，而尾数对应于有效数字的数量，这些数字使用某个固定基数（二进制通常为 2，十进制通常为 10）的指数进行缩放。

例如，数字 137.035 可以通过以下算术表示为十进制浮点数：

137.035 = (-1)^0 × 1.37035 × 10^2

其中 1.37035 是尾数，2 是基数 10 的指数。通过指数，我们可以表示很宽范围的实数，并且小数点可以相对于有效数字放置在任何位置（因此得名“浮点数”）。

然而，一旦模型训练完成，我们只需要前向传播来运行推理，因此我们可以在不影响太多准确性的情况下降低数据类型的精度。对于神经网络，通常使用*定点格式*作为低精度数据类型，其中实数表示为 *B* 位整数，这些整数对于同一类型的所有变量都按一个公共因子缩放。例如，137.035 可以表示为整数 137,035，缩放因子为 1/1,000。我们可以通过调整缩放因子来控制定点数的范围和精度。

量化背后的基本思想是，我们可以通过将每个张量中的浮点值 *f* 的范围 [ *f*<sub>max</sub>, *f*<sub>min</sub> ] 映射到一个更小的定点数 *q* 的范围 [ *q*<sub>max</sub>, *q*<sub>min</sub> ]，并线性分布其间的所有值，从而“离散化”这些值。数学上，这种映射由以下方程描述：

f = (f<sub>max</sub> - f<sub>min</sub>) / (q<sub>max</sub> - q<sub>min</sub>) * (q - Z) = S * (q - Z)

其中缩放因子 S 是一个正浮点数，常数 Z 与 q 具有相同的类型，称为*零点*，因为它对应于浮点值 f = 0 的量化值。请注意，该映射需要是*仿射*的，以便在反量化定点数时可以得到浮点数。¹³ 转换的示意图如图 8-6 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_294_0.png)

现在，Transformer（以及更广泛的深度神经网络）是量化主要候选对象的主要原因之一是，权重和激活值往往取值在相对较小的范围内。这意味着我们不必将整个可能的 FP32 数字范围压缩到，例如，由 INT8 表示的 2^8 = 256 个数字中。为了看到这一点，让我们从我们的蒸馏模型中挑选一个注意力权重矩阵，并绘制其值的频率分布：

```
import matplotlib.pyplot as plt

state_dict = pipe.model.state_dict()
weights = state_dict["distilbert.transformer.layer.0.attention.out_lin.weight"]
plt.hist(weights.flatten().numpy(), bins=250, range=(-0.3,0.3), edgecolor="C0")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_295_0.png)

正如我们所看到的，权重的值分布在零附近的小范围 [ -0.1, 0.1 ] 内。现在，假设我们想将这个张量量化为有符号 8 位整数。在这种情况下，我们整数的可能值范围是 [ q<sub>max</sub>, q<sub>min</sub> ] = [ -128, 127 ]。零点与 FP32 的零点重合，缩放因子根据前面的方程计算：

```
zero_point = 0
scale = (weights.max() - weights.min()) / (127 - (-128))
```

要获得量化后的张量，我们只需要反转映射 q = f / S + Z，将值限制在范围内，四舍五入到最接近的整数，并使用 Tensor.char() 函数将结果表示为 torch.int8 数据类型：

```
(weights / scale + zero_point).clamp(-128, 127).round().char()
```

```
tensor([[ -5, -8,  0, ..., -6, -4,  8],
        [  8,  3,  1, ..., -4,  7,  0],
        [ -9, -6,  5, ...,  1,  5, -3],
        ...,
        [  6,  0, 12, ...,  0,  6, -1],
        [  0, -2, -12, ..., 12, -7, -13],
        [-13, -1, -10, ...,  8,  2, -2]], dtype=torch.int8)
```

太好了，我们刚刚量化了第一个张量！在 PyTorch 中，我们可以使用 `quantize_per_tensor()` 函数以及为整数算术运算优化的量化数据类型 `torch.qint` 来简化转换：

```
from torch import quantize_per_tensor

dtype = torch.qint8
quantized_weights = quantize_per_tensor(weights, scale, zero_point, dtype)
quantized_weights.int_repr()
```

```
tensor([[ -5, -8,  0, ..., -6, -4,  8],
        [  8,  3,  1, ..., -4,  7,  0],
        [ -9, -6,  5, ...,  1,  5, -3],
        ...,
        [  6,  0, 12, ...,  0,  6, -1],
        [  0, -2, -12, ..., 12, -7, -13],
        [-13, -1, -10, ...,  8,  2, -2]], dtype=torch.int8)
```

图 8-7 中的图表非常清楚地显示了仅精确映射部分权重值并对其余值进行四舍五入所引起的离散化。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_297_0.png)

图 8-7. 量化对 Transformer 权重的影响

为了完善我们的小分析，让我们比较一下使用 FP32 和 INT8 值计算两个权重张量乘法所需的时间。对于 FP32 张量，我们可以使用 PyTorch 方便的 `@` 运算符进行乘法：

```
%%timeit
weights @ weights
```

393 µs ± 3.84 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)

对于量化后的张量，我们需要 `QFunctional` 包装类，以便我们可以使用特殊的 `torch.qint8` 数据类型执行操作：

```
from torch.nn.quantized import QFunctional

q_fn = QFunctional()
```

这个类支持各种基本操作，比如加法，在我们的例子中，我们可以这样计时量化张量的乘法：

## 基准测试我们的量化模型

模型量化完成后，让我们将其通过基准测试并可视化结果：

```python
pipe = pipeline("text-classification", model=model_quantized,
                tokenizer=tokenizer)
optim_type = "Distillation + quantization"
pb = PerformanceBenchmark(pipe, clinc["test"], optim_type=optim_type)
perf_metrics.update(pb.run_benchmark())
```

模型大小 (MB) - 132.40
平均延迟 (ms) - 12.54 +/- 0.73
测试集准确率 - 0.876

```python
plot_metrics(perf_metrics, optim_type)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_301_0.png)

很好，量化模型的大小几乎只有我们蒸馏模型的一半，而且准确率甚至略有提升！让我们看看能否借助一个名为 ONNX Runtime 的强大框架，将优化推向极限。

## 使用 ONNX 和 ONNX Runtime 优化推理

ONNX 是一个开放标准，它定义了一组通用的运算符和一种通用的文件格式，用于在包括 PyTorch 和 TensorFlow 在内的多种框架中表示深度学习模型。¹⁴ 当模型导出为 ONNX 格式时，这些运算符被用来构建一个计算图（通常称为*中间表示*），该图表示了数据在神经网络中的流动。图 8-8 展示了 BERT-base 模型的一个此类图示例，其中每个节点接收一些输入，执行诸如 Add 或 Squeeze 之类的操作，然后将输出传递给下一组节点。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_302_0.png)

通过公开具有标准化运算符和数据类型的图，ONNX 使得在不同框架之间切换变得容易。例如，在 PyTorch 中训练的模型可以导出为 ONNX 格式，然后导入到 TensorFlow 中（反之亦然）。

ONNX 真正大放异彩的地方在于它与专用加速器（如 ONNX Runtime，简称 ORT）的结合。¹⁵ ORT 提供了通过运算符融合和常量折叠等技术来优化 ONNX 图的工具，¹⁶ 并定义了一个*执行提供程序*接口，允许你在不同类型的硬件上运行模型。这是一个强大的抽象。图 8-9 展示了 ONNX 和 ORT 生态系统的高层架构。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_303_0.png)

图 8-9. ONNX 和 ONNX Runtime 生态系统架构（由 ONNX Runtime 团队提供）

要看到 ORT 的实际效果，我们首先需要将蒸馏模型转换为 ONNX 格式。🤗 Transformers 库有一个名为 `convert_graph_to_onnx.convert()` 的内置函数，它通过以下步骤简化了该过程：

1.  将模型初始化为一个 Pipeline。
2.  将占位符输入通过管道运行，以便 ONNX 可以记录计算图。
3.  定义动态轴以处理动态序列长度。
4.  保存带有网络参数的图。

要使用此函数，我们首先需要为 ONNX 设置一些 OpenMP 环境变量：

```python
import os
from psutil import cpu_count

os.environ["OMP_NUM_THREADS"] = f"{cpu_count()}"
os.environ["OMP_WAIT_POLICY"] = "ACTIVE"
```

OpenMP 是一个旨在开发高度并行化应用程序的 API。`OMP_NUM_THREADS` 环境变量设置了 ONNX Runtime 中用于并行计算的线程数，而 `OMP_WAIT_POLICY=ACTIVE` 指定等待的线程应处于活动状态（即使用 CPU 处理周期）。

接下来，让我们将蒸馏模型转换为 ONNX 格式。这里我们需要指定参数 `pipeline_name="text-classification"`，因为 `convert()` 在转换过程中会将模型包装在 🤗 Transformers 的 `pipeline()` 函数中。除了 `model_ckpt`，我们还需要传递分词器来初始化管道：

```python
from transformers.convert_graph_to_onnx import convert

model_ckpt = "transformersbook/distilbert-base-uncased-distilled-clinc"
onnx_model_path = Path("onnx/model.onnx")
convert(framework="pt", model=model_ckpt, tokenizer=tokenizer,
        output=onnx_model_path, opset=12, pipeline_name="text-classification")
```

ONNX 使用*运算符集*将不可变的运算符规范分组在一起，因此 `opset=12` 对应于特定版本的 ONNX 库。

既然我们已经保存了模型，就需要创建一个 `InferenceSession` 实例来向模型输入数据：

```python
from onnxruntime import (GraphOptimizationLevel, InferenceSession,
                        SessionOptions)

def create_model_for_provider(model_path, provider="CPUExecutionProvider"):
    options = SessionOptions()
    options.intra_op_num_threads = 1
    options.graph_optimization_level = GraphOptimizationLevel.ORT_ENABLE_ALL
    session = InferenceSession(str(model_path), options, providers=[provider])
    session.disable_fallback()
    return session

onnx_model = create_model_for_provider(onnx_model_path)
```

现在，当我们调用 `onnx_model.run()` 时，就可以从 ONNX 模型中获取类别 logits。让我们用测试集中的一个例子来测试一下。由于 `convert()` 的输出告诉我们 ONNX 只需要 `input_ids` 和 `attention_mask` 作为输入，我们需要从样本中删除标签列：

```python
inputs = clinc_enc["test"][:1]
del inputs["labels"]
logits_onnx = onnx_model.run(None, inputs)[0]
logits_onnx.shape
```

```
(1, 151)
```

一旦我们有了 logits，就可以通过取 argmax 来轻松获得预测标签：

```python
np.argmax(logits_onnx)
```

```
61
```

这确实与真实标签一致：

```python
clinc_enc["test"][0]["labels"]
```

ONNX 模型与文本分类管道不兼容，因此我们将创建自己的类来模拟其核心行为：

```python
from scipy.special import softmax

class OnnxPipeline:
    def __init__(self, model, tokenizer):
        self.model = model
        self.tokenizer = tokenizer

    def __call__(self, query):
        model_inputs = self.tokenizer(query, return_tensors="pt")
        inputs_onnx = {k: v.cpu().detach().numpy()
                       for k, v in model_inputs.items()}
        logits = self.model.run(None, inputs_onnx)[0][0, :]
        probs = softmax(logits)
        pred_idx = np.argmax(probs).item()
        return [{"label": intents.int2str(pred_idx), "score": probs[pred_idx]}]
```

然后我们可以在一个简单的查询上测试它，看看是否能恢复 `car_rental` 意图：

```python
pipe = OnnxPipeline(onnx_model, tokenizer)
pipe(query)
```

```
[{'label': 'car_rental', 'score': 0.7848334}]
```

很好，我们的管道按预期工作。下一步是为 ONNX 模型创建一个性能基准。这里我们可以基于之前使用 `PerformanceBenchmark` 类所做的工作，只需重写 `compute_size()` 方法，而保持 `compute_accuracy()` 和 `time_pipeline()` 方法不变。我们需要重写 `compute_size()` 方法的原因是，我们不能依赖 `state_dict` 和 `torch.save()` 来测量模型大小，因为 `onnx_model` 从技术上讲是一个 ONNX InferenceSession 对象，无法访问 PyTorch 的 `nn.Module` 的属性。无论如何，最终的逻辑很简单，可以如下实现：

```python
class OnnxPerformanceBenchmark(PerformanceBenchmark):
    def __init__(self, *args, model_path, **kwargs):
        super().__init__(*args, **kwargs)
        self.model_path = model_path

    def compute_size(self):
        size_mb = Path(self.model_path).stat().st_size / (1024 * 1024)
        print(f"Model size (MB) - {size_mb:.2f}")
        return {"size_mb": size_mb}
```

使用我们的新基准，让我们看看蒸馏模型转换为 ONNX 格式后的表现：

```python
optim_type = "Distillation + ORT"
pb = OnnxPerformanceBenchmark(pipe, clinc["test"], optim_type,
                              model_path="onnx/model.onnx")
perf_metrics.update(pb.run_benchmark())
```

```
Model size (MB) - 255.88
Average latency (ms) - 21.02 +/- 0.55
Accuracy on test set - 0.868
```

```python
plot_metrics(perf_metrics, optim_type)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_307_0.png)

值得注意的是，转换为 ONNX 格式并使用 ONNX Runtime 为我们的蒸馏模型（即图中的“Distillation”圆圈）带来了延迟上的提升！让我们看看是否可以通过添加量化来进一步提升性能。

与 PyTorch 类似，ORT 提供了三种量化模型的方式：动态量化、静态量化和量化感知训练。就像我们对 PyTorch 所做的那样，我们将对蒸馏模型应用动态量化。在 ORT 中，量化通过 `quantize_dynamic()` 函数实现，该函数需要一个待量化的 ONNX 模型路径、一个保存量化模型的目标路径，以及要将权重降低到的数据类型：

```python
from onnxruntime.quantization import quantize_dynamic, QuantType

model_input = "onnx/model.onnx"
model_output = "onnx/model.quant.onnx"
quantize_dynamic(model_input, model_output, weight_type=QuantType.QInt8)
```

现在模型已经量化，让我们通过基准测试来运行它：

```python
onnx_quantized_model = create_model_for_provider(model_output)
pipe = OnnxPipeline(onnx_quantized_model, tokenizer)
optim_type = "Distillation + ORT (quantized)"
pb = OnnxPerformanceBenchmark(pipe, clinc["test"], optim_type,
                               model_path=model_output)
perf_metrics.update(pb.run_benchmark())
```

```
Model size (MB) - 64.20
Average latency (ms) - 9.24 +/- 0.29
Accuracy on test set - 0.877
```

```python
plot_metrics(perf_metrics, optim_type)
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_309_0.png)

与从 PyTorch 量化获得的模型（蒸馏 + 量化部分）相比，ORT 量化将模型大小和延迟都降低了约 30%。其中一个原因是 PyTorch 只优化了 `nn.Linear` 模块，而 ONNX 也量化了嵌入层。从图中我们还可以看到，对我们的蒸馏模型应用 ORT 量化，与我们的 BERT 基线相比，带来了近三倍的性能提升！

这结束了我们对加速 Transformer 推理技术的分析。我们已经看到，诸如量化之类的方法通过降低表示的精度来减小模型大小。另一种减小大小的策略是完全移除一些权重。这种技术被称为*权重剪枝*，这也是下一节的重点。

## 通过权重剪枝使模型更稀疏

到目前为止，我们已经看到知识蒸馏和权重量化在生成更快的推理模型方面非常有效，但在某些情况下，你可能还对模型的内存占用有严格的约束。例如，如果我们的产品经理突然决定我们的文本助手需要部署在移动设备上，那么我们就需要让意图分类器占用尽可能小的存储空间。为了全面介绍压缩方法，让我们看看如何通过识别和移除网络中不重要的权重来减少模型中的参数数量。

## 深度神经网络中的稀疏性

如图 8-10 所示，剪枝背后的主要思想是在训练过程中逐渐移除权重连接（以及可能的神经元），从而使模型变得越来越稀疏。由此产生的剪枝模型具有更少的非零参数，然后可以存储在紧凑的稀疏矩阵格式中。剪枝也可以与量化结合以获得进一步的压缩。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_311_0.png)

图 8-10. 剪枝前后的权重和神经元（由 Song Han 提供）

## 权重剪枝方法

从数学上讲，大多数权重剪枝方法的工作方式是计算一个*重要性*分数矩阵 **S**，然后根据重要性选择前 k% 的权重：

Top k (**S**) ij = 1 如果 S_ij 在前 k% 中，否则为 0

实际上，k 作为一个新的超参数来控制模型中的稀疏度——即值为零的权重的比例。较低的 k 值对应于更稀疏的矩阵。根据这些分数，我们可以定义一个*掩码矩阵* **M**，它在输入 x_i 的前向传播过程中掩码权重 W_ij，并有效地创建一个激活 a_i 的稀疏网络：

a_i = ∑_k W_ik M_ik x_k

正如在半开玩笑的“最优脑外科医生”论文中所讨论的，^17 每种剪枝方法的核心是一组需要考虑的问题：

- 应该移除哪些权重？
- 应该如何调整剩余的权重以获得最佳性能？
- 如何以计算高效的方式进行这种网络剪枝？

这些问题的答案决定了分数矩阵 **S** 的计算方式，因此让我们首先看看最早也是最受欢迎的剪枝方法之一：幅度剪枝。

### 幅度剪枝

顾名思义，幅度剪枝根据权重的幅度计算分数 **S** = | W_ij | 1≤j,j≤n，然后从 **M** = Top k ( **S** ) 推导出掩码。在文献中，通常以迭代方式应用幅度剪枝，首先训练模型以学习哪些连接是重要的，并修剪最不重要的权重。¹⁸ 然后重新训练稀疏模型，并重复该过程，直到达到所需的稀疏度。

这种方法的一个缺点是计算成本高昂：在修剪的每一步，我们都需要将模型训练至收敛。因此，通常最好在若干步 N 之后，将初始稀疏度 s i（通常为零）逐渐增加到最终值 s f：¹⁹

s t = s f + ( s i - s f ) 1 - t-t 0 NΔt 3 for t ∈ { t 0 , t 0 + Δt , ... , t 0 + N Δt }

这里的想法是每 Δ t 步更新一次二进制掩码 **M**，以允许被掩蔽的权重在训练期间重新激活，并从修剪过程可能引起的任何精度损失中恢复。如图 8-11 所示，立方因子意味着权重修剪的速率在早期阶段（当冗余权重数量较多时）最高，并逐渐减缓。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_313_0.png)

图 8-11. 用于修剪的立方稀疏度调度器

幅度修剪的一个问题是，它实际上是为纯监督学习设计的，其中每个权重的重要性与手头的任务直接相关。相比之下，在迁移学习中，权重的重要性主要由预训练阶段决定，因此幅度修剪可能会移除对微调任务重要的连接。最近，Hugging Face 的研究人员提出了一种称为移动修剪的自适应方法——让我们来看看。²⁰

## 移动修剪

移动修剪背后的基本思想是在微调过程中*逐渐*移除权重，使模型变得*越来越稀疏*。关键的新颖之处在于，权重和分数都是在微调过程中学习的。因此，与幅度修剪（分数直接从权重派生）不同，移动修剪中的分数是任意的，并且像任何其他神经网络参数一样通过梯度下降学习。这意味着在反向传播过程中，我们还需要跟踪损失 L 相对于分数 S ij 的梯度。

一旦分数被学习，使用 **M** = Top k ( **S** ) 生成二进制掩码就变得简单直接。²¹

移动修剪背后的直觉是，那些从零“移动”最多的权重是需要保留的最重要的权重。换句话说，正权重在微调期间增加（负权重则相反），这等同于说分数随着权重远离零而增加。如图 8-12 所示，这种行为与幅度修剪不同，后者选择*离零最远*的权重作为最重要的权重。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_315_0.png)

图 8-12. 幅度修剪（左）和移动修剪（右）中移除权重的比较

这两种修剪方法之间的差异在剩余权重的分布中也很明显。如图 8-13 所示，幅度修剪产生两个权重簇，而移动修剪产生更平滑的分布。

截至本书撰写时，🤗 Transformers 并不直接支持开箱即用的修剪方法。幸运的是，有一个名为 *Neural Networks Block Movement Pruning* 的巧妙库实现了许多这些想法，如果内存限制是一个问题，我们建议查看它。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_316_0.png)

图 8-13. 幅度修剪 (MaP) 和移动修剪 (MvP) 的剩余权重分布

## 结论

我们已经看到，为在生产环境中部署而优化 Transformer 涉及两个维度的压缩：延迟和内存占用。从微调模型开始，我们应用了蒸馏、量化以及通过 ORT 的优化，显著减少了这两者。特别是，我们发现通过 ORT 进行量化和转换以最小的努力获得了最大的收益。

尽管修剪是减少 Transformer 模型存储大小的有效策略，但当前硬件并未针对稀疏矩阵运算进行优化，这限制了该技术的实用性。然而，这是一个活跃的研究领域，等到本书出版时，其中许多限制可能已经解决。

那么接下来该怎么做？本章中的所有技术都可以应用于其他任务，例如问答、命名实体识别或语言建模。如果你发现自己难以满足延迟要求，或者你的模型消耗了所有的计算预算，我们建议尝试其中一种技术。

在下一章中，我们将从性能优化转向探讨每个数据科学家最头疼的问题：处理很少甚至没有标签的数据。

1.  S. Larson 等人，“An Evaluation Dataset for Intent Classification and Out-of-Scope Prediction”，(2019)。
2.  正如 Emmanuel Ameisen 在 *Building Machine Learning Powered Applications* (O’Reilly) 中所描述的，业务或产品指标是*最*需要考虑的指标。毕竟，如果模型不能解决你的业务关心的问题，那么它有多准确都无关紧要。在本章中，我们将假设你已经定义了对你的应用重要的指标，并专注于优化模型指标。
3.  C. Buciluă 等人，“Model Compression”，*Proceedings of the 12th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (August 2006): 535–541, https://doi.org/10.1145/1150402.1150464。
4.  G. Hinton, O. Vinyals, and J. Dean，“Distilling the Knowledge in a Neural Network”，(2015)。
5.  W. Fedus, B. Zoph, and N. Shazeer，“Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity”，(2021)。
6.  Geoff Hinton 在一次演讲中创造了这个术语，指的是软化概率揭示了教师的隐藏知识这一观察。
7.  我们在第 5 章的文本生成上下文中也遇到了温度。
8.  V. Sanh 等人，“DistilBERT, a Distilled Version of BERT: Smaller, Faster, Cheaper and Lighter”，(2019)。
9.  Y. Kim and H. Awadalla，“FastFormers: Highly Efficient Transformer Models for Natural Language Understanding”，(2020)。
10. 默认情况下，Trainer 在分类任务上微调时会查找名为 labels 的列。你也可以通过指定 TrainingArguments 的 label_names 参数来覆盖此行为。
11. 这种微调通用蒸馏语言模型的方法有时被称为“任务无关”蒸馏。
12. T. Akiba 等人，“Optuna: A Next-Generation Hyperparameter Optimization Framework”，(2019)。
13. 仿射映射只是你熟悉的神经网络线性层中 y = A x + b 映射的花哨名称。
14. 有一个单独的标准 ONNX-ML，专为随机森林等传统机器学习模型和 Scikit-learn 等框架设计。
15. 其他流行的加速器包括 NVIDIA 的 TensorRT 和 Apache TVM。
16. 融合操作涉及将一个运算符（通常是激活函数）合并到另一个运算符中，以便它们可以一起执行。例如，假设我们想对矩阵乘积 A × B 应用激活 f。通常，乘积的结果需要在计算激活之前写回 GPU 内存。运算符融合允许我们在单个步骤中计算 f ( A × B )。常量折叠指的是在编译时而不是运行时计算常量表达式的过程。
17. B. Hassibi and D. Stork，“Second Order Derivatives for Network Pruning: Optimal Brain Surgeon”，*Proceedings of the 5th International Conference on Neural Information Processing Systems* (November 1992): 164–171, https://papers.nips.cc/paper/1992/hash/303ed4c69846ab36c2904d3ba8573050-Abstract.html。
18. S. Han 等人，“Learning Both Weights and Connections for Efficient Neural Networks”，(2015)。
19. M. Zhu and S. Gupta，“To Prune, or Not to Prune: Exploring the Efficacy of Pruning for Model Compression”，(2017)。
20. V. Sanh, T. Wolf, and A.M. Rush，“Movement Pruning: Adaptive Sparsity by Fine-Tuning”，(2020)。

# 第九章 处理少量或无标签数据

有一个问题深深植根于每位数据科学家的脑海中，通常是他们在新项目开始时首先提出的问题：是否有任何带标签的数据？答案往往是“没有”或“有一点”，随后客户期望你们团队的高级机器学习模型仍然能表现良好。由于在非常小的数据集上训练模型通常效果不佳，一个显而易见的解决方案是标注更多数据。然而，这需要时间，而且可能非常昂贵，特别是如果每次标注都需要领域专业知识来验证。

幸运的是，有几种方法非常适合处理少量或无标签数据！你可能已经熟悉其中一些，例如*零样本*或*小样本学习*，正如GPT-3仅凭几十个示例就能执行各种任务的惊人能力所证明的那样。

一般来说，表现最佳的方法取决于任务、可用数据量以及其中带标签数据的比例。图9-1所示的决策树可以帮助我们选择最合适的方法。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_320_0.png)

让我们逐步分析这个决策树：

1.  *你有带标签的数据吗？*
    即使只有少量带标签的样本，也会影响哪种方法最有效。如果你完全没有带标签的数据，可以从零样本学习方法开始，这通常能建立一个强大的基线。

2.  *有多少标签？*
    如果有带标签的数据，决定因素是数量多少。如果你有大量的训练数据可用，可以使用第二章讨论的标准微调方法。

3.  *你有无标签的数据吗？*
    如果你只有少量带标签的样本，但能访问大量无标签数据，这将大有帮助。如果你能访问无标签数据，可以在训练分类器之前用它来微调语言模型，或者使用更复杂的方法，如无监督数据增强（UDA）或不确定性感知自训练（UST）。¹ 如果你没有任何无标签数据可用，你就没有标注更多数据的选项。在这种情况下，你可以使用小样本学习，或者使用预训练语言模型的嵌入向量进行最近邻搜索查找。

在本章中，我们将通过解决许多支持团队面临的一个常见问题来逐步分析这个决策树，这些问题涉及使用像[Jira](https://www.atlassian.com/software/jira)或[GitHub](https://github.com/)这样的问题跟踪器来协助用户：根据问题描述为问题添加元数据标签。这些标签可能定义了问题类型、导致问题的产品，或者负责处理报告问题的团队。自动化这个过程可以大大提高生产力，使支持团队能够专注于帮助用户。作为一个持续的示例，我们将使用与一个流行的开源项目相关的GitHub问题：🤗 Transformers！现在让我们看看这些问题包含什么信息，如何定义任务，以及如何获取数据。

> **注意**

本章介绍的方法适用于文本分类，但其他技术（如数据增强）可能对于处理更复杂的任务（如命名实体识别、问答或摘要）是必要的。

## 构建GitHub问题标签器

如果你导航到🤗 Transformers仓库的[问题标签页](https://github.com/huggingface/transformers/issues)，你会看到如图9-2所示的问题，其中包含标题、描述以及一组表征问题的标签或标记。这表明了一种自然的方式来定义监督学习任务：给定一个问题的标题和描述，预测一个或多个标签。由于每个问题可以分配可变数量的标签，这意味着我们正在处理一个*多标签文本分类*问题。这通常比我们在第二章遇到的多类问题更具挑战性，那里每条推文只被分配一种情绪。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_322_0.png)

图9-2. 🤗 Transformers仓库上的一个典型GitHub问题

现在我们已经看到了GitHub问题的样子，让我们看看如何下载它们来创建我们的数据集。

## 获取数据

为了获取仓库的所有问题，我们将使用[GitHub REST API](https://docs.github.com/en/rest)来轮询[问题端点](https://docs.github.com/en/rest/issues/issues)。这个端点返回一个JSON对象列表，每个对象包含关于当前问题的大量字段，包括其状态（打开或关闭）、谁打开了问题，以及我们在图9-2中看到的标题、正文和标签。

由于获取所有问题需要一些时间，我们在这本书的[GitHub仓库](https://github.com/huggingface/nlp)中包含了一个`github-issues-transformers.jsonl`文件，以及一个`fetch_issues()`函数，你可以用它来自己下载。

> **注意**

GitHub REST API将拉取请求视为问题，因此我们的数据集包含两者的混合。为了简单起见，我们将为两种类型的问题开发分类器，尽管在实践中你可能考虑构建两个单独的分类器，以便更精细地控制模型的性能。

现在我们知道如何获取数据了，让我们看看如何清理它。

## 准备数据

一旦我们下载了所有问题，我们可以使用Pandas加载它们：

```python
import pandas as pd

dataset_url = "https://git.io/nlp-with-transformers"
df_issues = pd.read_json(dataset_url, lines=True)
print(f"DataFrame shape: {df_issues.shape}")
```

DataFrame shape: (9930, 26)

我们的数据集中有近10,000个问题，通过查看单行数据，我们可以看到从GitHub API检索到的信息包含许多字段，如URL、ID、日期、用户、标题、正文以及标签：

```python
cols = ["url", "id", "title", "user", "labels", "state", "created_at", "body"]
df_issues.loc[2, cols].to_frame()
```

| | 2 |
|---|---|
| url | https://api.github.com/repos/huggingface/trans... |
| id | 849529761 |
| title | [DeepSpeed] ZeRO stage 3 integration: getting ... |
| user | {'login': 'stas00', 'id': 10676103, 'node_id':... |
| labels | [{'id': 2659267025, 'node_id': 'MDU6TGFiZWwyNj... |
| state | open |
| created_at | 2021-04-02 23:40:42 |
| body | **[This is not yet alive, preparing for the re... |

标签列是我们感兴趣的，每一行包含一个JSON对象列表，其中包含每个标签的元数据：

```json
[
  {
    "id":2659267025,
    "node_id":"MDU6TGFiZWwyNjU5MjY3MDI1",
    "url":"https://api.github.com/repos/huggingface...",
    "name":"DeepSpeed",
    "color":"4D34F7",
    "default":false,
    "description":""
  }
]
```

出于我们的目的，我们只对每个标签对象的name字段感兴趣，所以让我们用仅包含标签名称来覆盖标签列：

```python
df_issues["labels"] = (df_issues["labels"]
                       .apply(lambda x: [meta["name"] for meta in x]))
df_issues[["labels"]].head()
```

| | labels |
|---|---|
| 0 | [] |
| 1 | [] |
| 2 | [DeepSpeed] |
| 3 | [] |
| 4 | [] |

现在标签列中的每一行都是一个GitHub标签列表，因此我们可以计算每一行的长度来找出每个问题的标签数量：

```python
df_issues["labels"].apply(lambda x : len(x)).value_counts().to_frame().T
```

| | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| labels | 6440 | 3057 | 305 | 100 | 25 | 3 |

这表明大多数问题有零个或一个标签，而拥有多个标签的问题要少得多。接下来，让我们看看数据集中最常见的10个标签。在Pandas中，我们可以通过“展开”标签列来实现这一点，这样列表中的每个标签都成为一行，然后简单地计算每个标签的出现次数：

```python
df_counts = df_issues["labels"].explode().value_counts()
print(f"Number of labels: {len(df_counts)}")
### 显示前8个标签类别
df_counts.to_frame().head(8).T
```

Number of labels: 65

| | wontfix | model card | Core: Tokenization | New model | Core: Modeling | Help wanted | Go... |
|---|---|---|---|---|---|---|---|
| labels | 2284 | 649 | 106 | 98 | 64 | 52 | 50 |

我们可以看到数据集中有65个唯一的标签，而且类别非常不平衡，wontfix和model card是最常见的标签。为了使分类问题更易于处理，我们将专注于为标签子集构建标签器。例如，一些标签，如Good First Issue或Help Wanted，可能很难从问题描述中预测，而其他标签，如model card，可以通过一个简单的规则来分类，该规则检测何时在Hugging Face Hub上添加了模型卡。

以下代码过滤数据集以获取我们将使用的标签子集，并标准化名称使其更易于阅读：

```python
label_map = {"Core: Tokenization": "tokenization",
             "New model": "new model",
             "Core: Modeling": "model training",
             "Usage": "usage",
             "Core: Pipeline": "pipeline",
             "TensorFlow": "tensorflow or tf",
             "PyTorch": "pytorch",
             "Examples": "examples",
             "Documentation": "documentation"}

def filter_labels(x):
    return [label_map[label] for label in x if label in label_map]

df_issues["labels"] = df_issues["labels"].apply(filter_labels)
all_labels = list(label_map.values())
```

现在让我们看看新标签的分布：

df_counts = df_issues["labels"].explode().value_counts()
df_counts.to_frame().T

| | tokenization | new model | model training | usage | pipeline | tensorflow or tf | pyt |
|---|---|---|---|---|---|---|---|
| labels | 106 | 98 | 64 | 46 | 42 | 41 | 37 |

在本章后面，我们会发现将未标记的问题作为一个单独的训练集划分会很有用，因此让我们创建一个新列来指示问题是否未标记：

```python
df_issues["split"] = "unlabeled"
mask = df_issues["labels"].apply(lambda x: len(x)) > 0
df_issues.loc[mask, "split"] = "labeled"
df_issues["split"].value_counts().to_frame()
```

| | split |
|---|---|
| unlabeled | 9489 |
| labeled | 441 |

现在让我们看一个例子：

```python
for column in ["title", "body", "labels"]:
    print(f"{column}: {df_issues[column].iloc[26][:500]}\n")
```

title: Add new CANINE model

body: # ⭐ New model addition

## Model description

Google recently proposed a new **C**haracter **A**rchitecture with **N**o tokenization **I**n **N**eural **E**ncoders architecture (CANINE). Not only the title is exciting:

Pipelined NLP systems have largely been superseded by end-to-end neural modeling, yet nearly all commonly-used models still require an explicit tokenization step. While recent tokenization approaches based on data-derived subword lexicons are less brittle than manually en

labels: ['new model']

在这个例子中，提出了一个新的模型架构，所以“new model”标签是合理的。我们还可以看到标题包含了对我们的分类器有用的信息，因此让我们将其与问题在body字段中的描述连接起来：

```python
df_issues["text"] = (df_issues
                .apply(lambda x: x["title"] + "\n\n" + x["body"], axis=1))
```

在查看其余数据之前，让我们检查数据中是否有任何重复项，并使用`drop_duplicates()`方法将其删除：

```python
len_before = len(df_issues)
df_issues = df_issues.drop_duplicates(subset="text")
print(f"Removed {(len_before-len(df_issues))/len_before:.2%} duplicates.")
```

Removed 1.88% duplicates.

我们可以看到数据集中有一些重复的问题，但它们只占很小的比例。正如我们在其他章节中所做的那样，快速查看一下我们文本中的单词数量也是一个好主意，看看当我们截断到每个模型的上下文大小时，是否会丢失很多信息：

```python
import numpy as np
import matplotlib.pyplot as plt

(df_issues["text"].str.split().apply(len)
 .hist(bins=np.linspace(0, 500, 50), grid=False, edgecolor="C0"))
plt.title("Words per issue")
plt.xlabel("Number of words")
plt.ylabel("Number of issues")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_327_0.png)

该分布具有许多文本数据集的长尾特征。大多数文本相当短，但也有一些问题超过500个单词。出现一些非常长的问题是很常见的，特别是当错误消息和代码片段与之一起发布时。鉴于大多数Transformer模型的上下文大小为512个token或更大，截断少数长问题不太可能影响整体性能。现在我们已经探索并清理了我们的数据集，最后要做的就是定义我们的训练集和验证集，以对我们的分类器进行基准测试。让我们看看如何做到这一点。

## 创建训练集

对于多标签问题，创建训练集和验证集有点棘手，因为无法保证所有标签的平衡。然而，可以近似实现，我们可以使用专门为此目的设置的Scikit-multilearn库。我们需要做的第一件事是将我们的标签集（如pytorch和tokenization）转换为模型可以处理的格式。这里我们可以使用Scikit-learn的`MultiLabelBinarizer`类，它接受一个标签名称列表，并创建一个向量，其中不存在的标签为零，存在的标签为一。我们可以通过在`all_labels`上拟合`MultiLabelBinarizer`来学习从标签名称到ID的映射，如下所示：

```python
from sklearn.preprocessing import MultiLabelBinarizer

mlb = MultiLabelBinarizer()
mlb.fit([all_labels])
mlb.transform([["tokenization", "new model"], ["pytorch"]])

array([[0, 0, 0, 1, 0, 0, 0, 1, 0],
       [0, 0, 0, 0, 0, 1, 0, 0, 0]])
```

在这个简单的例子中，我们可以看到第一行有两个1，对应于tokenization和new model标签，而第二行只有一个命中，对应于pytorch。
为了创建划分，我们可以使用Scikit-multilearn中的`iterative_train_test_split()`函数，该函数迭代地创建训练/测试划分以实现标签平衡。我们将其包装在一个可以应用于DataFrame的函数中。由于该函数期望一个二维特征矩阵，我们需要在进行划分之前向可能的索引添加一个维度：

```python
from skmultilearn.model_selection import iterative_train_test_split

def balanced_split(df, test_size=0.5):
    ind = np.expand_dims(np.arange(len(df)), axis=1)
    labels = mlb.transform(df["labels"])
    ind_train, _, ind_test, _ = iterative_train_test_split(ind, labels,
                                                          test_size)
    return df.iloc[ind_train[:, 0]], df.iloc[ind_test[:, 0]]
```

有了`balanced_split()`函数，我们可以将数据划分为有监督和无监督数据集，然后为有监督部分创建平衡的训练集、验证集和测试集：

```python
from sklearn.model_selection import train_test_split

df_clean = df_issues[["text", "labels", "split"]].reset_index(drop=True).copy()
df_unsup = df_clean.loc[df_clean["split"] == "unlabeled", ["text", "labels"]]
df_sup = df_clean.loc[df_clean["split"] == "labeled", ["text", "labels"]]

np.random.seed(0)
df_train, df_tmp = balanced_split(df_sup, test_size=0.5)
df_valid, df_test = balanced_split(df_tmp, test_size=0.5)
```

最后，让我们创建一个包含所有划分的`DatasetDict`，以便我们可以轻松地对数据集进行分词并与Trainer集成。这里我们将使用巧妙的`from_pandas()`方法直接从相应的Pandas DataFrame加载每个划分：

```python
from datasets import Dataset, DatasetDict

ds = DatasetDict({
    "train": Dataset.from_pandas(df_train.reset_index(drop=True)),
    "valid": Dataset.from_pandas(df_valid.reset_index(drop=True)),
    "test": Dataset.from_pandas(df_test.reset_index(drop=True)),
    "unsup": Dataset.from_pandas(df_unsup.reset_index(drop=True))})
```

这看起来不错，所以最后要做的就是创建一些训练切片，以便我们可以评估每个分类器的性能作为训练集大小的函数。

## 创建训练切片

该数据集具有我们希望在本章中研究的两个特征：稀疏标记数据和多标签分类。训练集仅包含220个示例用于训练，即使使用迁移学习，这无疑也是一个挑战。为了深入了解本章中每种方法在标记数据很少的情况下的表现，我们还将创建训练数据的切片，其中包含更少的样本。然后我们可以绘制样本数量与性能的关系图，并研究各种情况。我们将从每个标签仅八个样本开始，并使用`iterative_train_test_split()`函数逐步增加，直到切片覆盖整个训练集：

```python
np.random.seed(0)
all_indices = np.expand_dims(list(range(len(ds["train"]))), axis=1)
indices_pool = all_indices
labels = mlb.transform(ds["train"]["labels"])
train_samples = [8, 16, 32, 64, 128]
train_slices, last_k = [], 0

for i, k in enumerate(train_samples):
    # Split off samples necessary to fill the gap to the next split size
    indices_pool, labels, new_slice, _ = iterative_train_test_split(
        indices_pool, labels, (k-last_k)/len(labels))
    last_k = k
    if i==0: train_slices.append(new_slice)
    else: train_slices.append(np.concatenate((train_slices[-1], new_slice)))

### Add full dataset as last slice
train_slices.append(all_indices), train_samples.append(len(ds["train"]))
train_slices = [np.squeeze(train_slice) for train_slice in train_slices]
```

请注意，这种迭代方法仅近似地将样本划分为所需的大小，因为并非总能在给定的划分大小下找到平衡的划分：

```python
print("Target split sizes:")
print(train_samples)
print("Actual split sizes:")
print([len(x) for x in train_slices])
```

Target split sizes:
[8, 16, 32, 64, 128, 223]
Actual split sizes:
[10, 19, 36, 68, 134, 223]

我们将使用指定的划分大小作为后续图表的标签。太好了，我们终于将数据集准备成了训练划分——接下来让我们看看如何训练一个强大的基线模型！

## 实现朴素贝叶斯基线

每当启动一个新的自然语言处理项目时，实施一套强大的基线模型总是一个好主意。这主要有两个原因：

1.  基于正则表达式、手工规则或非常简单的模型的基线可能已经能很好地解决问题。在这些情况下，没有必要动用像Transformer这样通常更复杂、在生产环境中更难部署和维护的“重型武器”。
2.  基线模型可以在你探索更复杂模型时提供快速检查。例如，假设你训练了BERT-large，并在验证集上获得了80%的准确率。你可能会认为这是一个困难的数据集，然后就此作罢。但如果你知道像逻辑回归这样的简单分类器就能达到95%的准确率呢？这会引起你的怀疑，并促使你调试自己的模型。

因此，让我们从训练一个基线模型开始我们的分析。对于文本分类，一个很好的基线是*朴素贝叶斯分类器*，因为它非常简单、训练快速，并且对输入的扰动相当鲁棒。Scikit-learn中的朴素贝叶斯实现开箱即用并不支持多标签分类，但幸运的是，我们可以再次使用Scikit-multilearn库将问题转化为一对多分类任务，即为$L$个标签训练$L$个二元分类器。首先，让我们使用一个多标签二值化器在我们的训练集中创建一个新的`label_ids`列。我们可以使用`map()`函数一次性处理所有操作：

```python
def prepare_labels(batch):
    batch["label_ids"] = mlb.transform(batch["labels"])
    return batch

ds = ds.map(prepare_labels, batched=True)
```

为了衡量我们分类器的性能，我们将使用微观和宏观$F_1$分数，前者追踪频繁标签上的性能，后者则忽略频率，追踪所有标签上的性能。由于我们将在不同大小的训练集划分上评估每个模型，让我们创建一个带有列表的`defaultdict`来存储每个划分的分数：

```python
from collections import defaultdict

macro_scores, micro_scores = defaultdict(list), defaultdict(list)
```

现在我们终于准备好训练我们的基线模型了！以下是训练模型并在递增的训练集大小上评估我们分类器的代码：

```python
from sklearn.naive_bayes import MultinomialNB
from sklearn.metrics import classification_report
from skmultilearn.problem_transform import BinaryRelevance
from sklearn.feature_extraction.text import CountVectorizer

for train_slice in train_slices:
    # 获取训练切片和测试数据
    ds_train_sample = ds["train"].select(train_slice)
    y_train = np.array(ds_train_sample["label_ids"])
    y_test = np.array(ds["test"]["label_ids"])
    # 使用简单的计数向量器将我们的文本编码为词频计数
    count_vect = CountVectorizer()
    X_train_counts = count_vect.fit_transform(ds_train_sample["text"])
    X_test_counts = count_vect.transform(ds["test"]["text"])
    # 创建并训练我们的模型！
    classifier = BinaryRelevance(classifier=MultinomialNB())
    classifier.fit(X_train_counts, y_train)
    # 生成预测并评估
    y_pred_test = classifier.predict(X_test_counts)
    clf_report = classification_report(
        y_test, y_pred_test, target_names=mlb.classes_, zero_division=0,
        output_dict=True)
    # 存储指标
    macro_scores["Naive Bayes"].append(clf_report["macro avg"]["f1-score"])
    micro_scores["Naive Bayes"].append(clf_report["micro avg"]["f1-score"])
```

这段代码块中有很多内容，让我们来解析一下。首先，我们获取训练切片并编码标签。然后我们使用一个计数向量器来编码文本，方法是简单地创建一个大小等于词汇表的向量，其中每个条目对应于一个词在文本中出现的频率。这被称为*词袋*方法，因为所有关于词序的信息都丢失了。接着我们训练分类器，并使用在测试集上的预测，通过分类报告获得微观和宏观$F_1$分数。

通过以下辅助函数，我们可以绘制这个实验的结果：

```python
import matplotlib.pyplot as plt

def plot_metrics(micro_scores, macro_scores, sample_sizes, current_model):
    fig, (ax0, ax1) = plt.subplots(1, 2, figsize=(10, 4), sharey=True)

    for run in micro_scores.keys():
        if run == current_model:
            ax0.plot(sample_sizes, micro_scores[run], label=run, linewidth=2)
            ax1.plot(sample_sizes, macro_scores[run], label=run, linewidth=2)
        else:
            ax0.plot(sample_sizes, micro_scores[run], label=run,
                     linestyle="dashed")
            ax1.plot(sample_sizes, macro_scores[run], label=run,
                     linestyle="dashed")

    ax0.set_title("Micro F1 scores")
    ax1.set_title("Macro F1 scores")
    ax0.set_ylabel("Test set F1 score")
    ax0.legend(loc="lower right")
    for ax in [ax0, ax1]:
        ax.set_xlabel("Number of training samples")
        ax.set_xscale("log")
        ax.set_xticks(sample_sizes)
        ax.set_xticklabels(sample_sizes)
        ax.minorticks_off()
    plt.tight_layout()
    plt.show()

plot_metrics(micro_scores, macro_scores, train_samples, "Naive Bayes")
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_333_0.png)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_333_1.png)

请注意，我们以对数刻度绘制样本数量。从图中我们可以看到，随着训练样本数量的增加，微观和宏观$F_1$分数都有所提高。由于训练样本如此之少，结果也略显嘈杂，因为每个切片可能具有不同的类别分布。然而，这里重要的是趋势，所以现在让我们看看这些结果与基于Transformer的方法相比如何！

## 处理无标签数据

我们将考虑的第一种技术是*零样本分类*，它适用于你完全没有标签数据的场景。这在工业界出奇地常见，可能是因为没有带标签的历史数据，或者因为获取数据的标签很困难。在本节中，我们将稍微“作弊”一下，因为我们仍然会使用测试数据来衡量性能，但我们不会使用任何数据来训练模型（否则与后续方法的比较将很困难）。

零样本分类的目标是利用一个预训练模型，而无需在你的特定任务语料库上进行任何额外的微调。为了更好地理解这如何运作，请回想一下像BERT这样的语言模型是在数千本书和大型维基百科转储上进行预训练的，以预测文本中的掩码标记。为了成功预测一个缺失的标记，模型需要意识到上下文中的主题。我们可以通过提供一个这样的句子来“欺骗”模型为我们分类文档：

> “本节是关于主题[MASK]的。”

模型应该能为文档的主题给出一个合理的建议，因为这是数据集中自然会出现的文本。²

让我们用以下一个简单问题来进一步说明：假设你有两个孩子，其中一个喜欢有汽车的电影，而另一个更喜欢有动物的电影。不幸的是，他们已经看过了你知道的所有电影，所以你想构建一个函数来告诉你一部新电影是关于什么主题的。自然地，你转向Transformer来完成这项任务。首先要尝试的是在fill-mask管道中加载BERT-base，该管道使用掩码语言模型来预测掩码标记的内容：

```python
from transformers import pipeline

pipe = pipeline("fill-mask", model="bert-base-uncased")
```

接下来，让我们构造一个简短的电影描述，并在其中添加一个带有掩码词的提示。提示的目的是引导模型帮助我们进行分类。fill-mask管道返回最有可能填充掩码位置的标记：

```python
movie_desc = "The main characters of the movie madagascar \nare a lion, a zebra, a giraffe, and a hippo. "
prompt = "The movie is about [MASK]."

output = pipe(movie_desc + prompt)
for element in output:
    print(f"Token {element['token_str']}:{element['score']:.3f}%")
```

Token animals: 0.103%
Token lions: 0.066%
Token birds: 0.025%
Token love: 0.015%
Token hunting: 0.013%

显然，模型只预测与动物相关的标记。我们也可以反过来，不获取最可能的标记，而是查询管道以获取几个给定标记的概率。对于这个任务，我们可能会选择“cars”和“animals”，所以我们可以将它们作为目标传递给管道：

```python
output = pipe(movie_desc + prompt, targets=["animals", "cars"])
for element in output:
    print(f"Token {element['token_str']}:{element['score']:.3f}%")
```

Token animals: 0.103%
Token cars: 0.001%

不出所料，对于token "cars"的预测概率远小于"animals"。让我们看看这是否也适用于更接近汽车的描述：

```python
movie_desc = "In the movie transformers aliens \ncan morph into a wide range of vehicles."

output = pipe(movie_desc + prompt, targets=["animals", "cars"])
for element in output:
    print(f"Token {element['token_str']}:\t{element['score']:.3f}%")
```

Token cars: 0.139%
Token animals: 0.006%

确实有效！这只是一个简单的例子，如果我们想确保它工作良好，应该进行彻底的测试，但它阐明了本章讨论的许多方法的核心思想：找到一种方法，在不进行训练的情况下，将预训练模型适配到另一个任务。在这种情况下，我们设置了一个带有掩码的提示，使得我们可以直接使用掩码语言模型进行分类。让我们看看通过适配一个在更接近文本分类的任务上微调过的模型——*自然语言推理*（NLI）——是否能做得更好。

使用掩码语言模型进行分类是一个不错的技巧，但通过使用在一个更接近分类的任务上训练过的模型，我们可以做得更好。有一个巧妙的代理任务叫做*文本蕴含*，它符合这个要求。在文本蕴含中，模型需要确定两个文本段落是否可能相互跟随或相互矛盾。模型通常使用诸如多类型NLI语料库（MNLI）或跨语言NLI语料库（XNLI）等数据集进行训练，以检测蕴含和矛盾。³

这些数据集中的每个样本由三部分组成：前提、假设和标签，标签可以是蕴含、中立或矛盾之一。当假设文本在前提下必然为真时，分配蕴含标签。当假设在前提下必然为假或不恰当时，使用矛盾标签。如果这两种情况都不适用，则分配中立标签。示例见表9-1。

*表9-1. MNLI数据集中的三个类别*

| 前提 | 假设 | 标签 |
| --- | --- | --- |
| 他最喜欢的颜色是蓝色。 | 他喜欢重金属音乐。 | 中立 |
| 她觉得这个笑话很搞笑。 | 她认为这个笑话一点也不好笑。 | 矛盾 |
| 这栋房子是最近建造的。 | 这栋房子是新的。 | 蕴含 |

现在，事实证明，我们可以利用在MNLI数据集上训练的模型来构建一个完全不需要标签的分类器！关键思想是将我们希望分类的文本视为前提，然后将假设表述为：

> “这个例子是关于{label}的。”

其中我们插入标签的类别名称。蕴含分数告诉我们该前提在多大程度上是关于该主题的，我们可以对任意数量的类别依次运行此操作。这种方法的缺点是，我们需要为每个类别执行一次前向传播，这使得它比标准分类器效率低。另一个稍微棘手的方面是，标签名称的选择可能对准确性有很大影响，通常选择具有语义意义的标签是最好的方法。例如，如果标签只是Class 1，模型就无法知道这可能意味着什么，以及这是否构成矛盾或蕴含。

🤗 Transformers内置了一个用于零样本分类的MNLI模型。我们可以通过管道初始化它，如下所示：

```python
from transformers import pipeline

pipe = pipeline("zero-shot-classification", device=0)
```

设置device=0确保模型在GPU上运行，而不是默认的CPU，以加速推理。要对文本进行分类，我们只需将其与标签名称一起传递给管道。此外，我们可以设置multi_label=True，以确保返回所有分数，而不仅仅是单标签分类的最大值：

```python
sample = ds["train"][0]
print(f"Labels: {sample['labels']}")
output = pipe(sample["text"], all_labels, multi_label=True)
print(output["sequence"][:400])
print("\nPredictions:")

for label, score in zip(output["labels"], output["scores"]):
    print(f"{label}, {score:.2f}")
```

Labels: ['new model']
Add new CANINE model

### ⭐ 新模型添加

## 模型描述

谷歌最近提出了一个新的**C**haracter **A**rchitecture with **N**o tokenization **I**n **N**eural **E**ncoders架构（CANINE）。不仅标题令人兴奋：

> 流水线NLP系统在很大程度上已被端到端神经建模所取代，但几乎所有常用模型仍然需要显式的分词。

Predictions:
new model, 0.98
tensorflow or tf, 0.37
examples, 0.34
usage, 0.30
pytorch, 0.25
documentation, 0.25
model training, 0.24
tokenization, 0.17
pipeline, 0.16

> 注意
> 由于我们使用的是子词分词器，我们甚至可以将代码传递给模型！分词可能效率不高，因为零样本流水线的预训练数据集中只有一小部分是代码片段，但由于代码也由许多自然语言单词组成，所以这不是一个大问题。此外，代码块可能包含重要信息，例如框架（PyTorch或TensorFlow）。

我们可以看到，模型非常确信这段文本是关于新模型的，但它也为其他标签产生了相对较高的分数。零样本分类的一个重要方面是我们所处的领域。我们这里处理的文本非常技术性，且大多关于编码，这使得它们与MNLI数据集中的原始文本分布有很大不同。因此，这对模型来说是一个具有挑战性的任务也就不足为奇了；根据与训练数据的接近程度，它在某些领域可能比其他领域工作得更好。

让我们编写一个函数，将单个示例输入零样本流水线，然后通过运行map()将其扩展到整个验证集：

```python
def zero_shot_pipeline(example):
    output = pipe(example["text"], all_labels, multi_label=True)
    example["predicted_labels"] = output["labels"]
    example["scores"] = output["scores"]
    return example

ds_zero_shot = ds["valid"].map(zero_shot_pipeline)
```

现在我们有了分数，下一步是确定应该为每个示例分配哪组标签。我们可以尝试几种选择：

- 定义一个阈值，并选择所有高于阈值的标签。
- 选择得分最高的$k$个标签。

为了帮助我们确定哪种方法最好，让我们编写一个`get_preds()`函数，应用其中一种方法来获取预测：

```python
def get_preds(example, threshold=None, topk=None):
    preds = []
    if threshold:
        for label, score in zip(example["predicted_labels"], example["scores"]):
            if score >= threshold:
                preds.append(label)
    elif topk:
        for i in range(topk):
            preds.append(example["predicted_labels"][i])
    else:
        raise ValueError("Set either `threshold` or `topk`.")
    return {"pred_label_ids": list(np.squeeze(mlb.transform([preds])))}
```

接下来，让我们编写第二个函数`get_clf_report()`，它从带有预测标签的数据集中返回Scikit-learn分类报告：

```python
def get_clf_report(ds):
    y_true = np.array(ds["label_ids"])
    y_pred = np.array(ds["pred_label_ids"])
    return classification_report(
        y_true, y_pred, target_names=mlb.classes_, zero_division=0,
        output_dict=True)
```

有了这两个函数，让我们从top-$k$方法开始，通过增加$k$的几个值，然后绘制验证集上的micro和macro $F_1$分数：

```python
macros, micros = [], []
topks = [1, 2, 3, 4]
for topk in topks:
    ds_zero_shot = ds_zero_shot.map(get_preds, batched=False,
                                    fn_kwargs={'topk': topk})
    clf_report = get_clf_report(ds_zero_shot)
    micros.append(clf_report['micro avg']['f1-score'])
    macros.append(clf_report['macro avg']['f1-score'])

plt.plot(topks, micros, label='Micro F1')
plt.plot(topks, macros, label='Macro F1')
plt.xlabel("Top-k")
plt.ylabel("F1-score")
plt.legend(loc='best')
plt.show()
```

从图中可以看出，通过为每个样本选择得分最高的标签（top 1）可以获得最佳结果。考虑到我们数据集中的大多数样本只有一个标签，这或许并不令人意外。现在，让我们将这种方法与设置阈值进行比较，这样我们就可以为每个样本预测多个标签：

```python
macros, micros = [], []
thresholds = np.linspace(0.01, 1, 100)
for threshold in thresholds:
    ds_zero_shot = ds_zero_shot.map(get_preds,
                                   fn_kwargs={"threshold": threshold})
    clf_report = get_clf_report(ds_zero_shot)
    micros.append(clf_report["micro avg"]["f1-score"])
    macros.append(clf_report["macro avg"]["f1-score"])

plt.plot(thresholds, micros, label="Micro F1")
plt.plot(thresholds, macros, label="Macro F1")
plt.xlabel("Threshold")
plt.ylabel("F1-score")
plt.legend(loc="best")
plt.show()
```

```python
best_t, best_micro = thresholds[np.argmax(micros)], np.max(micros)
print(f'Best threshold (micro): {best_t} with F1-score {best_micro:.2f}.')
best_t, best_macro = thresholds[np.argmax(macros)], np.max(macros)
print(f'Best threshold (micro): {best_t} with F1-score {best_macro:.2f}.')
```

Best threshold (micro): 0.75 with F1-score 0.46.
Best threshold (micro): 0.72 with F1-score 0.42.

这种方法的效果比 top-1 结果稍差，但我们可以从图中清楚地看到精确率/召回率之间的权衡。如果我们将阈值设置得太低，那么预测结果就会太多，导致精确率降低。如果我们将阈值设置得太高，那么我们几乎不会做出任何预测，从而导致召回率降低。从图中可以看出，阈值在 0.8 左右是两者之间的最佳平衡点。

由于 top-1 方法表现最佳，让我们用它来比较测试集上的零样本分类与朴素贝叶斯：

```python
ds_zero_shot = ds['test'].map(zero_shot_pipeline)
ds_zero_shot = ds_zero_shot.map(get_preds, fn_kwargs={'topk': 1})
clf_report = get_clf_report(ds_zero_shot)
for train_slice in train_slices:
    macro_scores['Zero Shot'].append(clf_report['macro avg']['f1-score'])
    micro_scores['Zero Shot'].append(clf_report['micro avg']['f1-score'])

plot_metrics(micro_scores, macro_scores, train_samples, "Zero Shot")
```

将零样本管道与基线进行比较，我们观察到两点：

1.  如果我们有少于 50 个带标签的样本，零样本管道会轻松超越基线。
2.  即使样本数超过 50 个，当同时考虑微平均和宏平均 $F_1$ 分数时，零样本管道的性能也更优。微平均 $F_1$ 分数的结果告诉我们，基线在常见类别上表现良好，而零样本管道在这些类别上表现出色，因为它不需要任何示例来学习。

> **注意**
>
> 你可能会注意到本节中存在一个轻微的悖论：尽管我们讨论的是处理无标签数据，但我们仍然使用了验证集和测试集。我们使用它们来展示不同的技术，并使结果之间具有可比性。即使在实际用例中，收集少量带标签的示例来进行一些快速评估也是有意义的。重要的是，我们没有使用数据来调整模型的参数；相反，我们只是调整了一些超参数。

如果你发现在自己的数据集上难以获得良好的结果，以下是一些可以改进零样本管道的方法：

-   该管道的工作方式使其对标签的名称非常敏感。如果名称意义不大或与文本不易关联，管道的表现可能会很差。可以尝试使用不同的名称，或者并行使用多个名称，然后在额外的步骤中进行聚合。
-   另一个可以改进的地方是假设的形式。默认情况下，假设是 `hypothesis="This is example is about {}"`，但你可以向管道传递任何其他文本。根据具体用例，这可能会提高性能。

现在，让我们转向拥有少量带标签示例可用于训练模型的情况。

## 处理少量标签

在大多数自然语言处理项目中，你至少会有一些带标签的示例。标签可能直接来自客户或跨公司团队，或者你可能决定自己坐下来标注一些示例。即使是之前的方法，我们也需要一些带标签的示例来评估零样本方法的效果。在本节中，我们将探讨如何最好地利用我们拥有的少量、宝贵的带标签示例。让我们首先了解一种称为数据增强的技术，它可以帮助我们倍增我们拥有的少量带标签数据。

## 数据增强

一种简单但有效的方法是应用*数据增强*技术，从现有示例生成新的训练示例，从而提升文本分类器在小数据集上的性能。这是计算机视觉中的一种常见策略，其中图像被随机扰动而不改变数据的含义（例如，一只略微旋转的猫仍然是猫）。对于文本，数据增强有些棘手，因为扰动单词或字符可能会完全改变含义。例如，两个问题“大象比老鼠重吗？”和“老鼠比大象重吗？”只差一个单词的交换，但答案却相反。然而，如果文本包含多个句子（就像我们的 GitHub issues），那么这些类型的转换引入的噪声通常不会影响标签。在实践中，有两种常用的数据增强技术：

*回译*

取一种源语言的文本，使用机器翻译将其翻译成一种或多种目标语言，然后再翻译回源语言。回译通常对高资源语言或不包含太多领域特定词汇的语料库效果最好。

*词元扰动*

给定训练集中的一个文本，随机选择并执行简单的转换，如随机同义词替换、单词插入、交换或删除。⁴

这些转换的示例如表 9-2 所示。有关其他 NLP 数据增强技术的详细列表，我们推荐阅读 Amit Chaudhary 的博文“A Visual Survey of Data Augmentation in NLP”。

表 9-2. 文本的不同类型数据增强技术

| 增强方式 | 句子 |
|---|---|
| 无 | Even if you defeat me Megatron, others will rise to defeat your tyranny |
| 同义词替换 | Even if you kill me Megatron, others will prove to defeat your tyranny |
| 随机插入 | Even if you defeat me Megatron, others humanity will rise to defeat your tyranny |
| 随机交换 | You even if defeat me Megatron, others will rise defeat to tyranny your |
| 随机删除 | Even if you me Megatron, others to defeat tyranny |
| 回译（德语） | Even if you defeat me, others will rise up to defeat your tyranny |

你可以使用像 M2M100 这样的机器翻译模型来实现回译，而像 *NlpAug* 和 *TextAttack* 这样的库则提供了各种词元扰动的方案。在本节中，我们将重点使用同义词替换，因为它实现简单，并且能很好地传达数据增强背后的主要思想。

我们将使用 NlpAug 中的 ContextualWordEmbsAug 增强器，利用 DistilBERT 的上下文词嵌入进行同义词替换。让我们从一个简单的例子开始：

```python
from transformers import set_seed
import nlpaug.augmenter.word as naw

set_seed(3)
aug = naw.ContextualWordEmbsAug(model_path="distilbert-base-uncased",
                                device="cpu", action="substitute")

text = "Transformers are the most popular toys"
```

print(f"原始文本: {text}")
print(f"增强文本: {aug.augment(text)}")

原始文本: Transformers are the most popular toys
增强文本: transformers'the most popular toys

这里我们可以看到单词“are”是如何被替换为撇号以生成新的合成训练样本的。我们可以将这个增强过程包装在一个简单的函数中，如下所示：

```python
def augment_text(batch, transformations_per_example=1):
    text_aug, label_ids = [], []
    for text, labels in zip(batch["text"], batch["label_ids"]):
        text_aug += [text]
        label_ids += [labels]
        for _ in range(transformations_per_example):
            text_aug += [aug.augment(text)]
            label_ids += [labels]
    return {"text": text_aug, "label_ids": label_ids}
```

现在，当我们把这个函数传递给 `map()` 方法时，就可以通过 `transformations_per_example` 参数生成任意数量的新样本。我们可以在代码中使用这个函数来训练朴素贝叶斯分类器，只需在选择数据切片后添加一行代码：

```python
ds_train_sample = ds_train_sample.map(augment_text, batched=True,
    remove_columns=ds_train_sample.column_names).shuffle(seed=42)
```

包含这一步并重新运行分析后，会生成此处显示的图表：

```python
plot_metrics(micro_scores, macro_scores, train_samples, "Naive Bayes + Aug")
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_345_0.png)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_345_1.png)

从图中我们可以看到，少量的数据增强将朴素贝叶斯分类器的 $F_1$ 分数提高了约5分，并且当训练样本达到约170个时，其宏平均分数就超过了零样本流程。现在，让我们来看一种基于使用大型语言模型嵌入的方法。

## 使用嵌入作为查找表

像 GPT-3 这样的大型语言模型已被证明在数据有限的任务上表现出色。原因是这些模型学习到了有用的文本表示，这些表示编码了跨多个维度的信息，例如情感、主题、文本结构等。因此，大型语言模型的嵌入可用于开发语义搜索引擎、查找相似文档或评论，甚至对文本进行分类。

在本节中，我们将创建一个模仿 OpenAI API 分类端点的文本分类器。其思路遵循一个三步流程：

1.  使用语言模型对所有带标签的文本进行嵌入。
2.  在存储的嵌入上执行最近邻搜索。
3.  聚合最近邻的标签以获得预测结果。

该过程如图 9-3 所示，图中展示了带标签的数据如何通过模型进行嵌入并与标签一起存储。当需要对新文本进行分类时，也会对其进行嵌入，并根据最近邻的标签给出预测。校准要搜索的邻居数量很重要，因为邻居太少可能带来噪声，太多则可能混入相邻组的数据。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_346_0.png)

这种方法的美妙之处在于，无需对模型进行微调即可利用有限的可用带标签数据点。相反，使该方法奏效的主要决策是选择一个合适的模型，理想情况下该模型应在与你的数据集相似的领域上进行过预训练。

由于 GPT-3 仅通过 OpenAI API 提供，我们将使用 GPT-2 来测试该技术。具体来说，我们将使用一个在 Python 代码上训练的 GPT-2 变体，希望它能捕捉到我们 GitHub issues 中包含的一些上下文信息。

让我们编写一个辅助函数，它接收一个文本列表，并使用模型为每个文本创建一个单一的向量表示。我们需要处理的一个问题是，像 GPT-2 这样的 Transformer 模型实际上会为每个 token 返回一个嵌入向量。例如，给定句子“I took my dog for a walk”，我们可能会得到多个嵌入向量，每个 token 一个。但我们真正想要的是整个句子（或在我们的应用中是整个 GitHub issue）的一个单一嵌入向量。为了解决这个问题，我们可以使用一种称为*池化*的技术。最简单的池化方法之一是平均 token 嵌入，这被称为*平均池化*。使用平均池化时，我们唯一需要注意的是不要将填充 token 包含在平均值中，因此我们可以使用注意力掩码来处理这一点。

为了了解其工作原理，让我们加载一个 GPT-2 分词器和模型，定义平均池化操作，并将整个过程包装在一个简单的 `embed_text()` 函数中：

```python
import torch
from transformers import AutoTokenizer, AutoModel

model_ckpt = "miguelvictor/python-gpt2-large"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = AutoModel.from_pretrained(model_ckpt)

def mean_pooling(model_output, attention_mask):
    # Extract the token embeddings
    token_embeddings = model_output[0]
    # Compute the attention mask
    input_mask_expanded = (attention_mask
                           .unsqueeze(-1)
                           .expand(token_embeddings.size())
                           .float())
    # Sum the embeddings, but ignore masked tokens
    sum_embeddings = torch.sum(token_embeddings * input_mask_expanded, 1)
    sum_mask = torch.clamp(input_mask_expanded.sum(1), min=1e-9)
    # Return the average as a single vector
    return sum_embeddings / sum_mask

def embed_text(examples):
    inputs = tokenizer(examples["text"], padding=True, truncation=True,
                      max_length=128, return_tensors="pt")
    with torch.no_grad():
        model_output = model(**inputs)
    pooled_embeds = mean_pooling(model_output, inputs["attention_mask"])
    return {"embedding": pooled_embeds.cpu().numpy()}
```

现在我们可以获取每个数据分割的嵌入。请注意，GPT 风格的模型没有填充 token，因此在像前面代码中那样以批处理方式获取嵌入之前，我们需要添加一个。为此，我们将重用字符串结束 token：

```python
tokenizer.pad_token = tokenizer.eos_token
embs_train = ds["train"].map(embed_text, batched=True, batch_size=16)
embs_valid = ds["valid"].map(embed_text, batched=True, batch_size=16)
embs_test = ds["test"].map(embed_text, batched=True, batch_size=16)
```

现在我们有了所有的嵌入，需要建立一个搜索系统。我们可以编写一个函数来计算，例如，我们查询的新文本嵌入与训练集中现有嵌入之间的余弦相似度。或者，我们可以使用 🤗 Datasets 的一个内置结构，称为 *FAISS 索引*。⁵ 我们在第 7 章已经遇到过 FAISS。你可以将其视为嵌入的搜索引擎，我们稍后会更仔细地了解它的工作原理。我们可以使用数据集的现有字段通过 `add_faiss_index()` 创建一个 FAISS 索引，或者通过 `add_faiss_index_from_external_arrays()` 将新的嵌入加载到数据集中。让我们使用前一个函数将我们的训练嵌入添加到数据集中，如下所示：

```python
embs_train.add_faiss_index("embedding")
```

这创建了一个名为 `embedding` 的新 FAISS 索引。我们现在可以通过调用 `get_nearest_examples()` 函数来执行最近邻查找。它返回最近的邻居以及每个邻居的匹配分数。我们需要指定查询嵌入以及要检索的最近邻数量。让我们试一试，看看与某个示例最接近的文档：

```python
i, k = 0, 3 # Select the first query and 3 nearest neighbors
rn, nl = "\r\n", "\n" # Used to remove newlines in text for compact display

query = np.array(embs_valid[i]["embedding"], dtype=np.float32)
scores, samples = embs_train.get_nearest_examples("embedding", query, k=k)

print(f"QUERY LABELS: {embs_valid[i]['labels']}")
print(f"QUERY TEXT:\n{embs_valid[i]['text'][:200].replace(rn, nl)} [...]\n")
print("="*50)
print(f"Retrieved documents:")
for score, label, text in zip(scores, samples["labels"], samples["text"]):
    print("="*50)
    print(f"TEXT:\n{text[:200].replace(rn, nl)} [...]")
    print(f"SCORE: {score:.2f}")
    print(f"LABELS: {label}")
```

查询标签: ['new model']
查询文本:
在 T5 中实现高效的自注意力

### ⭐ 新模型添加
我和我的队友（包括 @ice-americano）希望使用高效的自注意力方法，如 Linformer、Performer 和 [...]

==================================================
检索到的文档:
==================================================
文本:
添加 Linformer 模型

### ⭐ 新模型添加
## 模型描述
### Linformer: 线性复杂度的自注意力
论文于 6 月 9 日在 ArXiv 发布: https://arxiv.org/abs/2006.04768
La [...]
分数: 54.92
标签: ['new model']
==================================================
文本:
添加 FAVOR+ / Performer 注意力

### ⭐ FAVOR+ / Performer 注意力添加
是否有计划将这个新的注意力近似模块添加到 Transformers 库中？
## 模型描述
The n [...]
分数: 57.90
标签: ['new model']
==================================================
文本:
实现 DeLightT: 非常深且轻量级的 Transformer

### ⭐ 新模型添加
## 模型描述
DeLight，提供与基于 Transformer 的模型相似或更好的性能，同时具有显著 [...]
分数: 60.12
标签: ['new model']

很好！这正是我们所期望的：通过嵌入查找获得的三个检索文档都具有相同的标签，而且从标题我们已经可以看出它们都非常相似。查询和检索到的文档都围绕着添加新的高效 Transformer 模型。然而，问题仍然存在，$k$ 的最佳值是多少？同样，我们应如何聚合检索到的文档的标签？例如，我们是否应该检索三个文档并分配所有至少出现两次的标签？或者我们应该检索二十个文档并使用所有至少出现五次的标签？让我们系统地研究这个问题：我们将尝试几个 $k$ 值，然后使用一个辅助函数来改变标签分配的阈值 $m < k$。我们将记录每种设置的宏平均和微平均性能，以便稍后决定哪次运行表现最好。我们不必遍历验证集中的每个样本，而是可以利用函数 `get_nearest_examples_batch()`，它接受一批查询：

```python
def get_sample_preds(sample, m):
    return (np.sum(sample["label_ids"], axis=0) >= m).astype(int)

def find_best_k_m(ds_train, valid_queries, valid_labels, max_k=17):
    max_k = min(len(ds_train), max_k)
    perf_micro = np.zeros((max_k, max_k))
    perf_macro = np.zeros((max_k, max_k))
    for k in range(1, max_k):
        for m in range(1, k + 1):
            _, samples = ds_train.get_nearest_examples_batch("embedding",
                                                            valid_queries, k=k)
            y_pred = np.array([get_sample_preds(s, m) for s in samples])
            clf_report = classification_report(valid_labels, y_pred,
                                              target_names=mlb.classes_, zero_division=0, output_dict=True)
            perf_micro[k, m] = clf_report["micro avg"]["f1-score"]
            perf_macro[k, m] = clf_report["macro avg"]["f1-score"]
    return perf_micro, perf_macro
```

让我们检查使用所有训练样本时的最佳值，并可视化所有 $k$ 和 $m$ 配置的分数：

```python
valid_labels = np.array(embs_valid["label_ids"])
valid_queries = np.array(embs_valid["embedding"], dtype=np.float32)
perf_micro, perf_macro = find_best_k_m(embs_train, valid_queries, valid_labels)

fig, (ax0, ax1) = plt.subplots(1, 2, figsize=(10, 3.5), sharey=True)
ax0.imshow(perf_micro)
ax1.imshow(perf_macro)

ax0.set_title("micro scores")
ax0.set_ylabel("k")
ax1.set_title("macro scores")
for ax in [ax0, ax1]:
    ax.set_xlim([0.5, 17 - 0.5])
    ax.set_ylim([17 - 0.5, 0.5])
    ax.set_xlabel("m")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_349_0.png)

从图中我们可以看到一个规律：对于给定的 $k$，选择过大的 $m$ 或过小的 $m$ 都会导致次优结果。当选择大约 $m / k = 1 / 3$ 的比例时，性能最佳。让我们看看哪个 $k$ 和 $m$ 总体上给出最佳结果：

```python
k, m = np.unravel_index(perf_micro.argmax(), perf_micro.shape)
print(f"Best k: {k}, best m: {m}")
```

Best k: 15, best m: 5

当我们选择 $k = 15$ 和 $m = 5$ 时，性能最好，换句话说，就是检索 15 个最近邻，然后分配至少出现 5 次的标签。现在我们有了一个寻找嵌入查找最佳值的好方法，我们可以像处理朴素贝叶斯分类器那样，遍历训练集的切片并评估性能。在切分数据集之前，我们需要移除索引，因为我们无法像切分数据集那样切分 FAISS 索引。其余的循环保持完全相同，只是增加了使用验证集来获取最佳 $k$ 和 $m$ 值：

```python
embs_train.drop_index("embedding")
test_labels = np.array(embs_test["label_ids"])
test_queries = np.array(embs_test["embedding"], dtype=np.float32)

for train_slice in train_slices:
    # Create a Faiss index from training slice
    embs_train_tmp = embs_train.select(train_slice)
    embs_train_tmp.add_faiss_index("embedding")
    # Get best k, m values with validation set
    perf_micro, _ = find_best_k_m(embs_train_tmp, valid_queries, valid_labels)
    k, m = np.unravel_index(perf_micro.argmax(), perf_micro.shape)
    # Get predictions on test set
    _, samples = embs_train_tmp.get_nearest_examples_batch("embedding",
                                                          test_queries,
                                                          k=int(k))
    y_pred = np.array([get_sample_preds(s, m) for s in samples])
    # Evaluate predictions
    clf_report = classification_report(test_labels, y_pred,
                                       target_names=mlb.classes_, zero_division=0, output_dict=True,)
    macro_scores["Embedding"].append(clf_report["macro avg"]["f1-score"])
    micro_scores["Embedding"].append(clf_report["micro avg"]["f1-score"])

plot_metrics(micro_scores, macro_scores, train_samples, "Embedding")
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_351_0.png)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_351_1.png)

嵌入查找在微平均分数上与之前的方法具有竞争力，而只有两个“可学习”参数 $k$ 和 $m$，但在宏平均分数上表现稍差。

对这些结果要持保留态度；哪种方法效果最好很大程度上取决于领域。零样本流程的训练数据与我们使用的 GitHub issues 数据集有很大不同，后者包含大量模型可能以前很少遇到的代码。对于更常见的任务，如评论的情感分析，该流程可能效果好得多。同样，嵌入的质量取决于模型及其训练数据。我们尝试了半打模型，例如 sentence-transformers/stsb-roberta-large（该模型经过训练以提供高质量的句子嵌入），以及 microsoft/codebert-base 和 dbernsohn/roberta-python（它们在代码和文档上进行了训练）。对于这个特定用例，在 Python 代码上训练的 GPT-2 效果最好。

由于你实际上不需要更改代码中的任何内容，只需替换模型检查点名称即可测试另一个模型，因此一旦设置了评估流程，你就可以快速尝试几个模型。

现在让我们将这个简单的嵌入技巧与在有限数据上微调 transformer 进行比较。

## 使用 FAISS 进行高效相似性搜索

我们在第 7 章首次遇到 FAISS，当时我们使用它通过 DPR 嵌入来检索文档。这里我们将简要解释 FAISS 库的工作原理以及为什么它是机器学习工具箱中的强大工具。

我们习惯于使用 Google 等搜索引擎在维基百科或网络等大型数据集上执行快速文本查询。当我们从文本转向嵌入时，我们希望保持这种性能；然而，用于加速文本查询的方法不适用于嵌入。

为了加速文本搜索，我们通常创建一个倒排索引，将术语映射到文档。倒排索引的工作原理类似于书末的索引：每个单词都映射到它出现的页面（或在我们的情况下，文档）。当我们稍后运行查询时，我们可以快速查找搜索词出现在哪些文档中。这对于像单词这样的离散对象效果很好，但对于像向量这样的连续对象则不适用。每个文档可能都有一个唯一的向量，因此索引永远不会与新向量匹配。我们需要寻找的是接近或相似的匹配，而不是精确匹配。

当我们想要在数据库中找到与查询向量最相似的向量时，理论上我们需要将查询向量与数据库中的每个 *n* 个向量进行比较。对于像本章这样的小数据库来说，这不是问题，但如果将其扩展到数千甚至数百万个条目，我们将需要等待一段时间才能处理每个查询。

FAISS 通过几个技巧解决了这个问题。主要思想是划分数据集。如果我们只需要将查询向量与数据库的一个子集进行比较，我们可以显著加快过程。但如果我们只是随机划分数据集，我们如何决定搜索哪个分区，以及我们对于找到最相似条目有什么保证？显然，必须有一个更好的解决方案：对数据集应用 *k*-means 聚类！这将嵌入按相似性分组。此外，对于每个组，我们得到一个质心向量，它是组中所有成员的平均值（图 9-4）。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_352_0.png)

给定这样的分组，在 *n* 个向量中搜索要容易得多：我们首先在 *k* 个质心中搜索与我们的查询最相似的那个（*k* 次比较），然后在组内搜索（*k* * n 个元素需要比较）。这将比较次数从 *n* 减少到 *k* + *n* * k*。所以问题是，*k* 的最佳选择是什么？如果它太小，每个组仍然包含许多我们需要在第二步中比较的样本；如果 *k* 太大，我们需要搜索的质心就很多。寻找函数 f ( k ) = k + n k 关于 k 的最小值，我们求得 k = n。实际上，我们可以通过下面的图形来可视化这一点，其中 n = 2 20。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_353_0.png)

在图中，你可以看到比较次数作为聚类数量的函数。我们正在寻找这个函数的最小值，即我们需要进行最少比较次数的地方。我们可以看到，最小值恰好出现在我们预期的地方，即 2 20 = 2 10 = 1 , 024。

除了通过分区加速查询外，FAISS 还允许你利用 GPU 进一步加速。如果内存成为问题，也有多种选项可以通过先进的量化方案压缩向量。如果你想在你的项目中使用 FAISS，该仓库有一个简单的[指南](https://github.com/facebookresearch/faiss/wiki)，帮助你为你的用例选择正确的方法。

使用 FAISS 的最大项目之一是 [Facebook](https://ai.facebook.com/) 创建的 CCMatrix 语料库。作者使用多语言嵌入来查找不同语言中的平行句子。这个巨大的语料库随后被用来训练 [M2M100](https://ai.facebook.com/research/m2m-100)，一个能够直接在 100 种语言之间进行翻译的大型机器翻译模型。

## 微调一个标准的 Transformer

如果我们有带标签的数据，我们也可以尝试做显而易见的事情：简单地微调一个预训练的 transformer 模型。在本节中，我们将使用标准的 BERT 检查点作为起点。稍后，我们将看到微调语言模型对性能的影响。

> **提示**

对于许多应用，从一个类似 BERT 的预训练模型开始是个好主意。然而，如果你的语料库领域与预训练语料库（通常是 Wikipedia）差异很大，你应该探索 Hugging Face Hub 上可用的众多模型。很可能已经有人在你的领域上预训练了一个模型！

让我们从加载预训练的分词器、对我们的数据集进行分词，并删除训练和评估不需要的列开始：

```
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

多标签损失函数期望标签的类型为浮点数，因为它也允许类别概率而不仅仅是离散标签。因此，我们需要更改 label_ids 列的类型。由于逐元素更改列的格式与 Arrow 的类型化格式不太兼容，我们将采用一个小变通方法。首先，我们创建一个包含标签的新列。该列的格式从第一个元素推断。然后我们删除原始列，并将新列重命名以取代原始列：

```
ds_enc.set_format("torch")
ds_enc = ds_enc.map(lambda x: {"label_ids_f": x["label_ids"].to(torch.float)},
                   remove_columns=["label_ids"])
ds_enc = ds_enc.rename_column("label_ids_f", "label_ids")
```

由于训练数据有限，我们很可能会很快过拟合，因此我们设置 load_best_model_at_end=True 并根据 micro $F_1$-score 选择最佳模型：

```
from transformers import Trainer, TrainingArguments

training_args_fine_tune = TrainingArguments(
    output_dir="./results", num_train_epochs=20, learning_rate=3e-5,
    lr_scheduler_type='constant', per_device_train_batch_size=4,
    per_device_eval_batch_size=32, weight_decay=0.0,
    evaluation_strategy="epoch", save_strategy="epoch",logging_strategy="epoch",
    load_best_model_at_end=True, metric_for_best_model='micro f1',
    save_total_limit=1, log_level='error')
```

我们需要 $F_1$-score 来选择最佳模型，因此我们需要确保在评估期间计算它。因为模型返回的是 logits，我们首先需要用 sigmoid 函数对预测进行归一化，然后可以通过一个简单的阈值将其二值化。然后我们从分类报告中返回我们感兴趣的分数：

```
from scipy.special import expit as sigmoid
```

```
def compute_metrics(pred):
    y_true = pred.label_ids
    y_pred = sigmoid(pred.predictions)
    y_pred = (y_pred>0.5).astype(float)

    clf_dict = classification_report(y_true, y_pred, target_names=all_labels,
                                    zero_division=0, output_dict=True)
    return {"micro f1": clf_dict["micro avg"]["f1-score"],
            "macro f1": clf_dict["macro avg"]["f1-score"]}
```

现在我们准备好开始了！对于每个训练集切片，我们从头开始训练一个分类器，在训练循环结束时加载最佳模型，并将结果存储在测试集上：

```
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

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_356_0.png)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_356_1.png)

首先，我们看到，当我们可以访问大约 64 个样本时，简单地微调一个标准的 BERT 模型在数据集上就能产生有竞争力的结果。我们还看到，在此之前，行为有点不稳定，这同样是由于在小样本上训练模型，其中一些标签可能不平衡。在我们利用数据集的无标签部分之前，让我们快速看看另一种在少样本领域使用语言模型的有前途的方法。

## 使用提示的上下文学习和少样本学习

我们在本章前面看到，我们可以使用像 BERT 或 GPT-2 这样的语言模型，并通过使用提示和解析模型的 token 预测来将其适应监督任务。这与添加特定任务的头部并调整模型参数以适应任务的经典方法不同。优点是，这种方法不需要任何训练数据，但缺点是，如果我们有带标签的数据，似乎无法利用它。有一个中间地带我们有时可以利用，称为*上下文*或*少样本学习*。

为了说明这个概念，考虑一个英语到法语的翻译任务。在零样本范式中，我们会构建一个可能如下所示的提示：

```
prompt = """\nTranslate English to French:
thanks =>
"""
```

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

除了文本中的普通标记外，标记器还会向序列添加特殊标记，例如用于分类和下一句预测的[CLS]和[SEP]标记。当我们进行掩码语言建模时，我们希望确保不会训练模型也预测这些标记。因此，我们从损失中掩码它们，并且可以通过设置return_special_tokens_mask=True在标记化时获得掩码。让我们用这个设置重新标记文本：

```python
def tokenize(batch):
    return tokenizer(batch["text"], truncation=True,
                    max_length=128, return_special_tokens_mask=True)

ds_mlm = ds.map(tokenize, batched=True)
ds_mlm = ds_mlm.remove_columns(["labels", "text", "label_ids"])
```

开始掩码语言建模所缺少的是在输入序列中掩码标记并让目标标记出现在输出中的机制。一种方法是设置一个函数来掩码随机标记并为这些序列创建标签。但这会使数据集大小翻倍，因为我们还会在数据集中存储目标序列，并且这意味着每个epoch都会使用相同的序列掩码。

一个更优雅的解决方案是使用数据整理器。记住，数据整理器是构建数据集和模型调用之间桥梁的函数。从数据集中采样一个批次，数据整理器准备批次中的元素以馈送给模型。在我们遇到的最简单情况下，它只是将每个元素的张量连接成一个张量。在我们的案例中，我们可以用它来动态进行掩码和标签生成。这样我们就不需要存储标签，并且每次采样时都会获得新的掩码。此任务的数据整理器称为DataCollatorForLanguageModeling。我们用模型的标记器和通过mlm_probability参数指定的要掩码的标记比例来初始化它。我们将使用这个整理器掩码15%的标记，这遵循BERT论文中的程序：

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
| 原始标记 | [CLS] | transformers | are | awesome | ! | [SEP] |
| 掩码标记 | [CLS] | transformers | are | awesome | [MASK] | [SEP] |
| 原始input_ids | 101 | 19081 | 2024 | 12476 | 999 | 102 |
| 掩码input_ids | 101 | 19081 | 2024 | 12476 | 103 | 102 |
| 标签 | -100 | -100 | -100 | -100 | 999 | -100 |

我们看到对应于感叹号的标记已被替换为掩码标记。此外，数据整理器返回了一个标签数组，对于原始标记是-100，对于掩码标记是标记ID。正如我们之前看到的，在计算损失时，包含-100的条目会被忽略。让我们将数据整理器的格式切换回PyTorch：

```python
data_collator.return_tensors = "pt"
```

有了标记器和数据整理器，我们就可以微调掩码语言模型了。我们像往常一样设置TrainingArguments和Trainer：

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

我们可以访问训练器的日志历史来查看模型的训练和验证损失。所有日志都存储在trainer.state.log_history中，作为一个字典列表，我们可以轻松地将其加载到Pandas DataFrame中。由于训练和验证损失是在不同的步骤记录的，因此数据框中存在缺失值。因此，我们在绘制指标之前删除缺失值：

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

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_363_0.png)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_363_1.png)

这突显了领域自适应可以利用未标注数据，以较小的代价为模型性能提供轻微提升。自然，你拥有的未标注数据越多，标注数据越少，这种方法带来的影响就越大。在结束本章之前，我们将向你展示更多利用未标注数据的技巧。

## 高级方法

在调整分类头之前微调语言模型是一种简单但可靠的提升性能的方法。然而，还有一些更复杂的方法可以进一步利用未标注数据。我们在此总结其中几种方法，如果你需要更多性能提升，它们应该能提供一个良好的起点。

### 无监督数据增强

无监督数据增强（UDA）背后的关键思想是，模型对一个未标注样本和一个轻微扰动的样本的预测应该保持一致。这种扰动通过标准的数据增强策略引入，例如标记替换和回译。然后通过最小化原始样本和扰动样本预测之间的 KL 散度来强制一致性。这个过程如图 9-5 所示，其中一致性要求通过在交叉熵损失中增加一个来自未标注样本的额外项来实现。这意味着你使用标准的监督方法在标注数据上训练模型，但约束模型在未标注数据上做出一致的预测。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_364_0.png)

这种方法的性能相当令人印象深刻：使用少量标注样本，通过 UDA 训练的 BERT 模型可以获得与在数千个样本上训练的模型相似的性能。缺点是，你需要一个数据增强管道，并且训练时间要长得多，因为你需要多次前向传播来生成未标注和增强样本的预测分布。

### 不确定性感知自训练

另一种利用未标注数据的有前景的方法是不确定性感知自训练（UST）。这里的思想是在标注数据上训练一个教师模型，然后使用该模型在未标注数据上创建伪标签。然后在一个学生模型上训练这些伪标签数据，训练完成后，该学生模型就成为下一次迭代的教师。

这种方法的一个有趣方面是伪标签的生成方式：为了获得模型预测的不确定性度量，相同的输入在开启 dropout 的情况下多次通过模型。然后预测的方差可以作为模型对特定样本确定性的代理。利用这个不确定性度量，然后使用一种称为“基于分歧的贝叶斯主动学习”（BALD）的方法对伪标签进行采样。完整的训练管道如图 9-6 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_365_0.png)

通过这种迭代方案，教师模型在创建伪标签方面持续改进，因此模型的性能也随之提升。最终，这种方法在性能上接近于在包含数千个样本的完整训练数据上训练的模型，甚至在几个数据集上超越了 UDA。

既然我们已经了解了一些高级方法，让我们退一步，总结一下本章所学的内容。

## 结论

在本章中，我们看到即使我们只有很少甚至没有标签，也并非毫无希望。我们可以利用在其他任务上预训练的模型，例如 BERT 语言模型或在 Python 代码上训练的 GPT-2，来对 GitHub issue 分类这一新任务进行预测。此外，当使用普通的分类头训练模型时，我们可以利用领域自适应来获得额外的性能提升。

哪种方法在特定用例上效果最好，取决于多个方面：你有多少标注数据、数据噪声有多大、数据与预训练语料库的接近程度等等。为了找出最有效的方法，建立一个评估管道并快速迭代是一个好主意。🤗 Transformers 的灵活 API 允许你快速加载几个模型并进行比较，而无需任何代码更改。Hugging Face Hub 上有超过 10,000 个模型，很可能有人过去处理过类似的问题，你可以在此基础上进行构建。

一个超出本书范围的方面是，像 UDA 或 UST 这样更复杂的方法与获取更多数据之间的权衡。为了评估你的方法，尽早建立一个验证集和测试集是有意义的。在每一步，你也可以收集更多标注数据。通常，标注几百个样本只需要几个小时或几天的工作，并且有许多工具可以协助你完成。根据你的目标，投入时间创建一个小型、高质量的数据集，而不是设计一个非常复杂的方法来弥补数据的不足，可能是有意义的。通过我们在本章介绍的方法，你可以确保从宝贵的标注数据中获得最大价值。

在这里，我们深入探讨了低数据领域，并看到即使只有几百个样本，Transformer 模型仍然强大。在下一章中，我们将看到完全相反的情况：当我们拥有数百 GB 的数据和大量计算资源时，我们能做些什么。我们将从头开始训练一个大型 Transformer 模型，让它为我们自动补全代码。

1. Q. Xie 等人，《无监督数据增强用于一致性训练》，(2019)；S. Mukherjee 和 A.H. Awadallah，《不确定性感知自训练用于少样本文本分类》，(2020)。
2. 我们感谢 Joe Davison 向我们建议了这种方法。
3. A. Williams, N. Nangia, 和 S.R. Bowman，《一个用于通过推理理解句子的广泛覆盖挑战语料库》，(2018)；A. Conneau 等人，《XNLI：评估跨语言句子表示》，(2018)。
4. J. Wei 和 K. Zou，《EDA：用于提升文本分类任务性能的简单数据增强技术》，(2019)。
5. J. Johnson, M. Douze, 和 H. Jégou，《使用 GPU 进行十亿规模相似性搜索》，(2017)。
6. T. Brown 等人，《语言模型是少样本学习者》，(2020)。
7. D. Tam 等人，《改进和简化模式利用训练》，(2021)。
8. T. Le Scao 和 A.M. Rush，《一个提示值多少数据点？》，(2021)。
9. S. Mukherjee 和 A.H. Awadallah，《不确定性感知自训练用于少样本文本分类》，(2020)。

# 第10章 从零开始训练Transformer

在本书的开篇段落中，我们提到了一个名为GitHub Copilot的复杂应用，它使用类似GPT的Transformer来执行代码自动补全，这一功能在使用新语言或框架编程、学习编程或自动生成样板代码时特别有用。其他使用AI模型实现此目的的产品包括TabNine和Kite。后来，在第5章中，我们更深入地探讨了如何使用GPT模型生成高质量文本。在本章中，我们将完成这个循环，构建我们自己的类GPT模型来生成Python源代码！我们将最终得到的模型称为CodeParrot。

到目前为止，我们主要处理的是数据受限的应用，其中标记的训练数据量有限。在这些情况下，迁移学习帮助我们构建了性能良好的模型。在第9章中，我们将迁移学习发挥到了极致，几乎没有使用任何训练数据。

在本章中，我们将转向另一个极端，探讨当我们拥有海量数据时可以做些什么。我们将探索预训练步骤本身，并学习如何从零开始训练一个Transformer。在解决这个问题的过程中，我们将探讨一些我们尚未考虑过的训练方面，例如：

- 收集和处理一个非常大的数据集
- 为我们的数据集创建自定义分词器
- 在多个GPU上大规模训练模型

为了高效地训练具有数十亿参数的大型模型，我们需要用于分布式训练的特殊工具。虽然🤗 Transformers中的Trainer支持分布式训练，但我们将借此机会展示一个强大的PyTorch库——🤗 Accelerate。我们最终将触及当今使用的一些最大的NLP模型——但首先，我们需要找到一个足够大的数据集。

> ### 警告
> 与本书其他章节的代码（可以在单个GPU上使用Jupyter notebook运行）不同，本章的训练代码设计为使用多个GPU作为脚本运行。如果你想训练自己的CodeParrot版本，我们建议运行🤗 Transformers仓库中提供的脚本。

## 大型数据集及其获取途径

在许多领域，你实际上可能手头拥有大量数据，从法律文档到生物医学数据集再到编程代码库。在大多数情况下，这些数据集是未标记的，其庞大的规模意味着它们通常只能通过启发式方法或使用收集过程中存储的伴随元数据进行标记。

然而，即使未标记或仅通过启发式方法标记，一个非常大的语料库也可能是有用的。我们在第9章中看到了一个例子，我们使用数据集的未标记部分来微调语言模型以进行领域适应。当可用数据有限时，这种方法通常能带来性能提升。决定是从头开始训练还是微调现有模型，主要取决于你的微调语料库的大小以及可用预训练模型与语料库之间的领域差异。

使用预训练模型迫使你使用模型对应的分词器，但使用在另一个领域语料库上训练的分词器通常不是最优的。例如，在法律文档、其他语言甚至完全不同的序列（如音乐符号或DNA序列）上使用GPT的预训练分词器会导致分词效果不佳（我们很快就会看到）。

随着你可访问的训练数据量接近用于预训练的数据量，因此考虑从头开始训练模型和分词器就变得有意义了，前提是拥有必要的计算资源。在我们进一步讨论不同的预训练目标之前，我们首先需要构建一个适合预训练的大型语料库。构建这样的语料库会带来一系列挑战，我们将在下一节中探讨。

## 构建大规模语料库的挑战

预训练后模型的质量在很大程度上反映了预训练语料库的质量。特别是，模型将继承预训练语料库中的任何缺陷。因此，在我们尝试创建自己的语料库之前，最好了解一些与构建用于预训练的大型语料库相关的常见问题和挑战。

随着数据集越来越大，你完全控制——或至少精确了解——其中内容的可能性越来越小。一个非常大的数据集很可能不是由专门的创建者精心制作的，他们一次创建一个示例，同时了解并掌握整个流程以及机器学习模型将要应用的任务。相反，一个非常大的数据集更有可能是通过自动或半自动方式创建的，收集的是作为其他活动副产品而生成的数据。例如，它可能包含公司存储的所有文档（例如，合同、采购订单等）、用户活动日志或从互联网收集的数据。

大规模数据集主要是在高度自动化的情况下创建的，这一事实有几个重要的后果。一个重要的考虑因素是对其内容和创建方式的控制有限，因此在有偏见和质量较低的数据上训练模型的风险增加。最近对著名的大规模数据集（如用于训练BERT和T5的BookCorpus和C4）的调查揭示了（除其他外）：¹

- C4语料库中有很大一部分是机器翻译的，而不是人工翻译的。
- C4中由于停用词过滤导致的非裔美国人英语的差异性删除，导致此类内容代表性不足。
- 在大型文本语料库中，通常很难在包含（通常过多的）性或其他露骨内容与完全消除所有关于性或性别的提及之间找到平衡点。一个令人惊讶的结果是，像“sex”（可以同时具有中性和露骨含义）这样相当常见的词，对于在C4上训练的分词器来说是完全未知的，因为这个词在语料库中完全缺失。
- BookCorpus中存在许多版权侵权行为，其他大型数据集中可能也存在。²
- BookCorpus中存在向“言情”小说的类型偏斜。

这些发现可能与在这些语料库上训练的模型的下游使用并不矛盾。例如，如果模型旨在用作言情小说写作工具或用于构建游戏，那么BookCorpus中言情小说的强烈过度代表可能是可以接受的。

让我们通过比较GPT和GPT-2的文本来说明模型被数据偏斜的概念。GPT主要在BookCorpus上训练，而GPT-2则在Reddit链接的网页、博客和新闻文章上训练。我们将比较两个模型在相同提示下的相似大小版本，因此主要区别在于预训练数据集，我们将使用文本生成管道来研究模型输出：

```python
from transformers import pipeline, set_seed

generation_gpt = pipeline("text-generation", model="openai-gpt")
generation_gpt2 = pipeline("text-generation", model="gpt2")
```

接下来，让我们创建一个简单的函数来计算每个模型中的参数数量：

```python
def model_size(model):
    return sum(t.numel() for t in model.parameters())

print(f"GPT size: {model_size(generation_gpt.model)/1000**2:.1f}M parameters")
print(f"GPT2 size: {model_size(generation_gpt2.model)/1000**2:.1f}M parameters")
```

GPT size: 116.5M parameters
GPT2 size: 124.4M parameters

原始的GPT模型与最小的GPT-2模型大小大致相同。现在我们可以从每个模型生成三个不同的补全，每个都使用相同的输入提示：

```python
def enum_pipeline_ouputs(pipe, prompt, num_return_sequences):
    out = pipe(prompt, num_return_sequences=num_return_sequences,
               clean_up_tokenization_spaces=True)
    return "\n".join(f"{i+1}." + s["generated_text"] for i, s in enumerate(out))

prompt = "\nWhen they came back"
print("GPT completions:\n" + enum_pipeline_ouputs(generation_gpt, prompt, 3))
print("")
print("GPT-2 completions:\n" + enum_pipeline_ouputs(generation_gpt2, prompt, 3))
```

GPT completions:
1.
When they came back.
" we need all we can get, " jason said once they had settled into the back of the truck without anyone stopping them. " after getting out here, it 'll be up to us what to find. for now
2.
When they came back.
his gaze swept over her body. he 'd dressed her, too, in the borrowed clothes that she 'd worn for the journey.
" i thought it would be easier to just leave you there. " a woman like
3.
When they came back to the house and she was sitting there with the little boy.
" don't be afraid, " he told her. she nodded slowly, her eyes wide. she was so lost in whatever she discovered that tom knew her mistake

GPT-2 completions:
1.
When they came back we had a big dinner and the other guys went to see what their opinion was on her. I did an hour and they were happy with it.
2.
When they came back to this island there had been another massacre, but he could not help but feel pity for the helpless victim who had been left to die, and that they had failed that day. And so was very, very grateful indeed.
3.
When they came back to our house after the morning, I asked if she was sure. She said, "Nope." The two kids were gone that morning. I thought they were back to being a good friend.

当陀思妥耶夫斯基

只需从两个模型中采样少量输出，我们就能看到GPT生成内容中明显的“浪漫”倾向，它通常会想象一段男女之间的浪漫对话。另一方面，GPT-2是在与Reddit文章相关联的网页文本上训练的，其生成内容大多采用中性的“他们”，并包含“博客式”或冒险相关的元素。

通常，任何在数据集上训练的模型都会反映其训练数据中语言偏见以及人群和事件的过度或代表性不足。在考虑与模型交互的目标受众时，模型行为中的这些偏见非常重要；关于一些有用的指南，我们向您推荐Google的一篇论文，该论文提供了一个数据集开发框架。³

这个简要介绍应该让您了解创建大型文本语料库时面临的艰巨挑战。考虑到这些，现在让我们来看看如何创建自己的数据集！

## 构建自定义代码数据集

为了简化任务，我们将专注于构建仅针对Python编程语言的代码生成模型。⁴ 我们首先需要的是一个由Python源代码组成的大型预训练语料库。幸运的是，有一个每个软件工程师都知道的天然资源：GitHub！这个著名的代码共享网站托管着数太字节的代码仓库，这些仓库是公开可访问的，并且可以根据各自的许可证下载和使用。在撰写本书时，GitHub托管着超过2000万个代码仓库。其中许多是用户为了学习、未来的副项目或测试目的而创建的小型或测试仓库。

GitHub仓库可以通过两种主要方式访问：

- 通过[GitHub REST API](https://github.com)，就像我们在[第9章](https://github.com)中下载🤗 Transformers仓库的所有GitHub issues时看到的那样
- 通过公共数据集目录，如[Google BigQuery](https://cloud.google.com/bigquery)

由于REST API有速率限制，而我们需要大量数据用于预训练语料库，我们将使用Google BigQuery来提取所有Python仓库。bigquery-public-data.github_repos.contents表包含所有小于10 MB的ASCII文件的副本。项目还需要是开源的才能被包含在内，这由[GitHub的许可证API](https://github.com)确定。

> **提示**

Google BigQuery数据集不包含星标或下游使用信息。对于这些属性，我们可以使用GitHub REST API或像[Libraries.io](https://libraries.io)这样的服务来监控开源包。事实上，GitHub的一个团队最近发布了一个名为[CodeSearchNet](https://github.com)的数据集，该数据集使用来自Libraries.io的信息筛选了至少在一个下游任务中使用的仓库。

让我们看看使用Google BigQuery创建代码数据集需要什么。

## 使用Google BigQuery创建数据集

我们将首先从Google BigQuery的快照中提取GitHub公共仓库中的所有Python文件。为了可重复性，并以防BigQuery免费使用政策将来发生变化，我们还将把这个数据集共享到Hugging Face Hub。导出这些文件的步骤改编自TransCoder的实现，如下所示：⁵

1. 创建一个Google Cloud账户（免费试用应该足够）。
2. 在您的账户下创建一个Google BigQuery项目。
3. 在此项目中，创建一个数据集。
4. 在此数据集中，创建一个表来存储SQL请求的结果。
5. 准备并在github_repos上运行以下SQL查询（要保存查询结果，请选择“更多”>“查询选项”，勾选“为查询结果设置目标表”框，并指定表名）：

```sql
SELECT
    f.repo_name, f.path, c.copies, c.size, c.content, l.license
FROM
    `bigquery-public-data.github_repos.files` AS f
JOIN
    `bigquery-public-data.github_repos.contents` AS c
ON
    f.id = c.id
JOIN
    `bigquery-public-data.github_repos.licenses` AS l
ON
    f.repo_name = l.repo_name
WHERE
    NOT c.binary
    AND ((f.path LIKE '%.py')
    AND (c.size BETWEEN 1024 AND 1048575))
```

此命令处理约2.6 TB的数据以提取2680万个文件。结果是一个约50 GB的压缩JSON文件数据集，每个文件包含Python文件的源代码。我们过滤掉了空文件和像`__init__.py`这样不包含太多有用信息的小文件。我们还过滤掉了大于1 MB的文件，并下载了所有文件的许可证，以便以后可以根据许可证过滤训练数据。

接下来，我们将结果下载到本地机器。如果您在家尝试，请确保有足够的带宽和至少50 GB的可用磁盘空间。将结果表获取到本地机器的最简单方法是遵循以下两步流程：

1. 将结果导出到Google Cloud：
   a. 在Google Cloud Storage (GCS)中创建一个存储桶和一个文件夹。
   b. 通过选择“导出”>“导出到GCS”将表导出到此存储桶，导出格式为JSON，压缩格式为gzip。
2. 要将存储桶下载到您的机器，请使用gsutil库：
   a. 使用`pip install gsutil`安装gsutil。
   b. 使用您的Google账户配置gsutil：`gsutil config`。
   c. 在您的机器上复制您的存储桶：

```bash
$ gsutil -m -o "GSUtil:parallel_process_count=1" cp -r gs://<name_of_bucket>
```

或者，您可以使用以下命令直接从Hugging Face Hub下载数据集：

```bash
$ git clone https://huggingface.co/datasets/transformersbook/codeparrot
```

## 是否过滤噪声？

任何人都可以创建GitHub仓库，因此项目的质量各不相同。关于如何让系统在现实世界中运行，需要做出一些有意识的选择。在训练数据集中包含一些噪声会使我们的系统在推理时对噪声输入更具鲁棒性，但也会使其预测更加随机。根据预期用途和整个系统集成，您可能会选择或多或少的噪声数据，并添加预过滤和后过滤操作。

出于本章的教育目的，并保持数据准备代码简洁，我们将不根据星标或使用情况进行过滤，而只是获取GitHub BigQuery数据集中的所有Python文件。然而，数据准备是一个关键步骤，您应该确保尽可能清理数据集。在我们的案例中，需要考虑的一些事项包括：是否平衡数据集中的编程语言；过滤低质量数据（例如，通过GitHub星标或其他仓库的引用）；删除重复的代码样本；考虑版权信息；调查文档、注释或文档字符串中使用的语言；以及删除个人身份信息，如密码或密钥。

处理50 GB的数据集可能具有挑战性；它需要足够的磁盘空间，并且必须小心不要耗尽RAM。在下一节中，我们将看看🤗 Datasets如何帮助解决在小型机器上处理大型数据集的这些限制。

## 处理大型数据集

加载非常大的数据集通常是一项具有挑战性的任务，特别是当数据大于机器的RAM时。对于大规模预训练数据集，这是一种非常常见的情况。在我们的示例中，我们有50 GB的压缩数据和大约200 GB的未压缩数据，这对于标准尺寸的笔记本电脑或台式计算机来说很难提取并加载到RAM内存中。

值得庆幸的是，🤗 Datasets从底层设计就旨在通过两个特定功能来克服这个问题，使您摆脱RAM和硬盘空间限制：内存映射和流式传输。

### 内存映射

为了克服RAM限制，🤗 Datasets使用了一种默认启用的零拷贝和零开销内存映射机制。基本上，每个数据集都缓存在驱动器上的一个文件中，该文件是RAM内存中内容的直接反映。🤗 Datasets不是将数据集加载到RAM中，而是打开一个指向此文件的只读指针，并将其用作RAM的替代品，基本上将硬盘用作RAM内存的直接扩展。

到目前为止，我们主要使用🤗 Datasets来访问Hugging Face Hub上的远程数据集。在这里，我们将直接加载我们存储在本地codeparrot仓库中的50 GB压缩JSON文件。由于JSON文件是压缩的，我们首先需要解压缩它们，🤗 Datasets会为我们处理。请注意，这需要大约180 GB的可用磁盘空间！然而，它几乎不使用RAM。通过在数据集的下载配置中设置`delete_extracted=True`，我们可以确保尽快删除所有不再需要的文件：

```python
from datasets import load_dataset, DownloadConfig
```

download_config = DownloadConfig(delete_extracted=True)
dataset = load_dataset("./codeparrot", split="train",
                       download_config=download_config)

在底层，🤗 Datasets 通过将所有压缩的 JSON 文件加载到一个优化的缓存文件中来提取和读取它们。让我们看看加载后的数据集有多大：

```python
import psutil

print(f"Number of python files code in dataset : {len(dataset)}")
ds_size = sum(os.stat(f["filename"]).st_size for f in dataset.cache_files)
### os.stat.st_size is expressed in bytes, so we convert to GB
print(f"Dataset size (cache file) : {ds_size / 2**30:.2f} GB")
### Process.memory_info is expressed in bytes, so we convert to MB
print(f"RAM used: {psutil.Process(os.getpid()).memory_info().rss >> 20} MB")
```

```
Number of python files code in dataset : 18695559
Dataset size (cache file) : 183.68 GB
RAM memory used: 4924 MB
```

如我们所见，数据集比我们通常的 RAM 内存大得多，但我们仍然可以加载和访问它，而且我们实际上只使用了非常有限的内存。

你可能会想这是否会使我们的训练受限于 I/O。实际上，与模型处理计算相比，NLP 数据的加载通常非常轻量级，因此这很少成为问题。此外，零拷贝/零开销格式在底层使用了 Apache Arrow，这使得访问任何元素都非常高效。根据你的硬盘速度和批处理大小，遍历数据集通常可以达到每秒零点几 GB 到几 GB 的速率。这很棒，但如果你无法释放足够的磁盘空间来在本地存储整个数据集怎么办？每个人都知道当磁盘空间已满的警告出现时，需要痛苦地尝试通过查找要删除的隐藏文件来回收几个 GB 空间的无助感。幸运的是，如果你使用 🤗 Datasets 的流式传输功能，你就不需要在本地存储整个数据集！

## 流式传输

一些数据集（达到 1 TB 或更多）甚至难以放入标准硬盘。在这种情况下，除了升级你正在使用的服务器之外，另一种选择是*流式传输*数据集。使用 🤗 Datasets 也可以实现这一点，它支持多种可以逐行读取的压缩或未压缩文件格式，例如 JSON Lines、CSV 或文本（原始格式或 zip、gzip 或 zstandard 压缩）。让我们直接从压缩的 JSON 文件加载数据集，而不是从中创建缓存文件：

```python
streamed_dataset = load_dataset('./codeparrot', split="train", streaming=True)
```

正如你将看到的，加载数据集是即时的！在流式传输模式下，压缩的 JSON 文件将被动态打开和读取。我们的数据集现在是一个 IterableDataset 对象。这意味着我们不能像 `streamed_dataset[1264]` 那样访问其随机元素，而是需要按顺序读取它，例如使用 `next(iter(streamed_dataset))`。仍然可以使用像 `shuffle()` 这样的方法，但这些方法将通过获取一个示例缓冲区并在该缓冲区内进行洗牌来操作（缓冲区的大小是可调的）。当多个文件作为原始文件提供时（如我们这里的 184 个文件），`shuffle()` 还会随机化文件的迭代顺序。

流式数据集的样本与非流式数据集的样本是相同的，正如我们所看到的：

```python
iterator = iter(streamed_dataset)

print(dataset[0] == next(iterator))
print(dataset[1] == next(iterator))
```

```
True
True
```

使用流式数据集的主要好处是，加载此数据集不会在驱动器上创建缓存文件，也不需要任何（显著的）RAM 内存。当请求新的示例批次时，原始文件会被动态提取和读取，并且只有该批次被加载到内存中。这将我们数据集的内存占用从 180 GB 减少到 50 GB。但我们可以更进一步——不是指向本地数据集，我们可以引用 Hub 上的数据集，然后直接下载样本，而无需在本地下载原始文件：

```python
remote_dataset = load_dataset('transformersbook/codeparrot', split="train",
                            streaming=True)
```

此数据集的行为与前一个完全相同，但在幕后动态下载示例。通过这样的设置，我们可以在（几乎）任意小的服务器上使用任意大的数据集。让我们将带有训练集和验证集划分的数据集推送到 Hugging Face Hub，并使用流式传输访问它。

## 将数据集添加到 Hugging Face Hub

将我们的数据集推送到 Hugging Face Hub 将允许我们：

-   轻松地从我们的训练服务器访问它。
-   查看流式数据集如何与 Hub 上的数据集无缝协作。
-   与社区（包括你，亲爱的读者）分享它！

要上传数据集，我们首先需要通过在终端中运行以下命令并提供相关凭据来登录我们的 Hugging Face 账户：

```bash
$ huggingface-cli login
```

这等同于我们在前面章节中使用的 `notebook_login()` 辅助函数。完成后，我们可以直接在 Hub 上创建一个新数据集并上传压缩的 JSON 文件。为简化起见，我们将创建两个仓库：一个用于训练集划分，一个用于验证集划分。我们可以通过运行 CLI 的 `repo create` 命令来实现，如下所示：

```bash
$ huggingface-cli repo create --type dataset --organization transformersbook codeparrot-train
$ huggingface-cli repo create --type dataset --organization transformersbook codeparrot-valid
```

这里我们指定了仓库应该是数据集（与用于存储权重的模型仓库相反），以及我们希望存储仓库的组织。如果你在个人账户下运行此代码，可以省略 `--organization` 标志。接下来，我们需要将这些空仓库克隆到本地机器，将 JSON 文件复制到其中，并将更改推送到 Hub。我们将从我们拥有的 184 个文件中取出最后一个压缩的 JSON 文件作为验证文件（即大约占我们数据集的 0.5%）。执行以下命令将仓库从 Hub 克隆到你的本地机器：

```bash
$ git clone https://huggingface.co/datasets/transformersbook/codeparrot-train
$ git clone https://huggingface.co/datasets/transformersbook/codeparrot-valid
```

接下来，复制除最后一个 GitHub 文件外的所有文件作为训练集：

```bash
$ cd codeparrot-train
$ cp ../codeparrot/*.json.gz .
$ rm ./file-000000000183.json.gz
```

然后提交文件并将其推送到 Hub：

```bash
$ git add .
$ git commit -m "Adding dataset files"
$ git push
```

现在，对验证集重复此过程：

```bash
$ cd ../codeparrot-valid
$ cp ../codeparrot/file-000000000183.json.gz .
$ mv ./file-000000000183.json.gz ./file-000000000183_validation.json.gz
$ git add .
$ git commit -m "Adding dataset files"
$ git push
```

`git add .` 步骤可能需要几分钟，因为需要计算所有文件的哈希值。上传所有文件也需要一点时间。然而，由于这将使我们能够在本章后面使用流式传输，因此这不是浪费时间，并且此步骤将使我们在其余实验中显著加快速度。请注意，我们在验证文件名中添加了 `_validation` 后缀。这将使我们能够在以后将其作为验证集划分加载。

就是这样！我们的两个数据集划分以及完整数据集现在已在 Hugging Face Hub 上上线，可通过以下 URL 访问：

-   https://huggingface.co/datasets/transformersbook/codeparrot
-   https://huggingface.co/datasets/transformersbook/codeparrot-train
-   https://huggingface.co/datasets/transformersbook/codeparrot-valid

> ### 注意
>
> 添加解释数据集如何创建并提供尽可能多有用信息的 README 卡片是一个好习惯。文档完善的数据集更有可能对其他人以及你未来的自己有用。你可以阅读 🤗 Datasets README 指南，了解如何编写良好的数据集文档的详细描述。你也可以稍后使用 Web 编辑器直接在 Hub 上修改你的 README 卡片。

## 构建分词器

既然我们已经收集并加载了大型数据集，接下来让我们看看如何高效地处理数据以供模型使用。在前面的章节中，我们使用了随模型附带的分词器。这是合理的，因为这些模型是使用通过分词器中定义的特定预处理流程处理的数据进行预训练的。使用预训练模型时，重要的是坚持与预训练时相同的预处理设计选择。否则，模型可能会接收到分布外模式或未知词元。

然而，当我们训练新模型时，使用为其他数据集准备的分词器可能不是最优的。以下是使用现有分词器时可能遇到的几类问题示例：

- T5分词器是在我们之前遇到的C4语料库上训练的，但创建它时使用了广泛的停用词过滤步骤。因此，T5分词器从未见过像“sex”这样的常见英语单词。
- CamemBERT分词器也是在非常大的文本语料库上训练的，但仅包含法语文本（OSCAR语料库的法语子集）。因此，它不知道像“being”这样的常见英语单词。

我们可以在实践中轻松测试每个分词器的这些特性：

```python
from transformers import AutoTokenizer

def tok_list(tokenizer, string):
    input_ids = tokenizer(string, add_special_tokens=False)["input_ids"]
    return [tokenizer.decode(tok) for tok in input_ids]

tokenizer_T5 = AutoTokenizer.from_pretrained("t5-base")
tokenizer_camembert = AutoTokenizer.from_pretrained("camembert-base")
```

```python
print(f"T5 tokens for "sex": {tok_list(tokenizer_T5,"sex")}")
print(f"CamemBERT tokens for "being": {tok_list(tokenizer_camembert,"being")}")
```

```
T5 tokens for "sex": [", 's', 'ex']
CamemBERT tokens for "being": ['be', 'ing']
```

在许多情况下，将如此短且常见的单词拆分为子部分将是低效的，因为这会增加模型的输入序列长度（其上下文有限）。因此，重要的是要了解用于训练分词器的数据集的领域和预处理。分词器和模型可能会从数据集中编码偏差，这会影响模型的下游行为。为了为我们的数据集创建一个最优的分词器，我们需要自己训练一个。让我们看看如何做到这一点。

> 注意
> 训练模型涉及从一组给定的权重开始，并使用来自设计目标上误差信号的反向传播来最小化模型的损失，并找到一组最优权重以使模型执行由训练目标定义的任务。另一方面，训练分词器*不*涉及反向传播或权重。它是一种创建从文本字符串到整数列表的最优映射的方法，该整数列表可被模型摄取。在当今的分词器中，最优的字符串到整数转换涉及一个词汇表，该词汇表由一组原子字符串列表和一个关联的方法组成，用于将文本字符串转换、规范化、切割或映射到该词汇表中的索引列表。然后，这个索引列表就是我们神经网络的输入。

## 分词器模型

正如你在第4章所看到的，分词器是一个由四个步骤组成的处理流程：规范化、预分词、分词器模型和后处理。分词器流程中可以在数据上训练的部分是分词器模型。正如我们在第2章讨论的，有几种子词分词算法可以使用，例如BPE、WordPiece和Unigram。

BPE从一组基本单元（单个字符）列表开始，通过逐步创建由最频繁共同出现的基本单元合并而成的新词元并将其添加到词汇表中，从而创建词汇表。这个过程会重复进行，直到达到预定义的词汇表大小。

Unigram从另一端开始，通过用语料库中的所有单词和潜在子词初始化其基础词汇表。然后，它逐步移除或拆分不太有用的词元，以获得越来越小的词汇表，直到达到目标词汇表大小。WordPiece是Unigram的前身，其官方实现从未被Google开源。

这些不同算法对下游性能的影响因任务而异，总体上很难确定一种算法是否明显优于其他算法。BPE和Unigram在大多数情况下都有合理的性能，但让我们看看评估时需要考虑的一些方面。

## 衡量分词器性能

分词器的最优性和性能在实践中很难衡量。一些可能的指标包括：

- *子词繁殖率*，计算每个分词单词产生的平均子词数
- *连续词比例*，指语料库中被拆分为至少两个子词元的分词单词的比例
- *覆盖指标*，如分词语料库中未知单词或很少使用的词元的比例

此外，通常还会估计对拼写错误或噪声的鲁棒性，以及模型在此类域外样本上的性能，因为这在很大程度上取决于分词过程。

这些度量提供了关于分词器性能的不同视角，但它们往往忽略了分词器与模型的交互。例如，通过将所有可能的单词包含在词汇表中可以最小化子词繁殖率，但这将为模型产生一个非常大的词汇表。

最终，各种分词方法的性能通常最好通过使用模型的下游性能作为最终指标来估计。例如，早期BPE方法的良好性能通过展示使用这些分词器和词汇表训练的模型在机器翻译任务上的性能优于基于字符或单词的分词而得到证明。

让我们看看如何构建一个针对Python代码优化的分词器。

## 用于Python的分词器

我们需要一个针对我们用例的自定义分词器：对Python代码进行分词。对于编程语言，预分词的问题值得讨论。如果我们按空格分割并移除它们，我们将失去所有缩进信息，这在Python中对于程序的语义很重要（想想while循环或if-then-else语句）。另一方面，换行符没有意义，可以添加或移除而不影响语义。同样，按标点符号（如下划线）分割，下划线用于将几个子部分组合成一个变量名，可能不如在自然语言中那么有意义。因此，使用自然语言预分词器对代码进行分词可能不是最优的。

让我们看看Hub上提供的集合中是否有任何分词器可能对我们有用。我们想要一个保留空格的分词器，因此一个好的候选者可能是像GPT-2那样的字节级分词器。让我们加载这个分词器并探索其分词特性：

```python
from transformers import AutoTokenizer

python_code = r"""def say_hello():
    print("Hello, World!")

### Print it
say_hello()
"""

tokenizer = AutoTokenizer.from_pretrained("gpt2")
print(tokenizer(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'Ġ', 'Ġ', 'Ġ', 'Ġprint', '("',
'Hello', ',', 'ĠWorld', '!"', ')', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 'say', '_',
'hello', '()', 'Ġ']
```

> 注意
> Python有一个内置的tokenize模块，可以将Python代码字符串拆分为有意义的单元（代码操作、注释、缩进和去缩进等）。使用这种方法的一个问题是，这个预分词器是基于Python的，因此通常相当慢，并且受Python全局解释器锁（GIL）的限制。另一方面，🤗 Transformers库中的大多数分词器由🤗 Tokenizers库提供，并使用Rust编码。Rust分词器在训练和使用上快了几个数量级，因此考虑到我们语料库的大小，我们可能希望使用它们。

这是一个相当奇怪的输出，所以让我们尝试通过运行分词器流程的各个子模块来理解这里发生了什么。首先，让我们看看这个分词器中应用了什么规范化：

```python
print(tokenizer.backend_tokenizer.normalizer)
```

```
None
```

正如我们所看到的，GPT-2分词器不使用任何规范化。它直接处理原始Unicode输入，没有任何规范化步骤。现在让我们看看预分词：

```python
print(tokenizer.backend_tokenizer.pre_tokenizer.pre_tokenize_str(python_code))
```

```
[('def', (0, 3)), ('Ġsay', (3, 7)), ('_', (7, 8)), ('hello', (8, 13)), ('():', (13, 16)), ('ĠĠĠĠ', (16, 20)), ('Ġprint', (20, 26)), ('("', (26, 28)), ('Hello', (28, 33)), (',', (33, 34)), ('ĠWorld', (34, 40)), ('!")', (40, 43)), ('Ġ#', (43, 45)), ('ĠPrint', (45, 51)), ('Ġit', (51, 54)), ('ĠÇ', (54, 55)), ('ĠÇ', (55, 56)), ('say', (56, 59)), ('_', (59, 60)), ('hello', (60, 65)), ('()', (65, 67)), ('ĠÇ', (67, 68))]
```

所有这些Ġ符号是什么，伴随词元的数字是什么？让我们解释这两者，看看我们是否能更好地理解这个分词器是如何工作的。

让我们从数字开始。🤗 Tokenizers有一个非常有用的功能，用于在字符串和词元之间切换，称为*偏移跟踪*。输入字符串上的所有操作都被跟踪，以便可以知道

## 字节级分词

分词后，每个标记对应输入字符串的哪个部分。这些数字仅表示每个标记在原始字符串中的位置；例如，第一行中的单词“hello”对应原始字符串中的第8到13个字符。如果在规范化步骤中移除了某些字符，我们仍然能够将每个标记与原始字符串中的相应部分关联起来。

分文本的另一个奇特之处是那些看起来奇怪的字符，如 Ċ 和 Ġ。*字节级*意味着这个分词器处理的是字节而非Unicode字符。每个Unicode字符由1到4个字节组成，具体取决于字符。字节的好处在于，虽然Unicode字母表中有143,859个字符，但字节字母表中只有256个元素，你可以将每个Unicode字符表示为这些字节的序列。如果我们处理字节，就可以将UTF-8世界中组成的所有字符串表示为这个256值字母表中的更长字符串。也就是说，我们可以使用一个仅包含256个词的字母表来构建模型，并能够处理任何Unicode字符串。让我们看看一些字符的字节表示是什么样的：

```python
a, e = u"a", u"€"
byte = ord(a.encode("utf-8"))
print(f'{a} is encoded as {a.encode("utf-8")} with a single byte: {byte}')
byte = [ord(chr(i)) for i in e.encode("utf-8")]
print(f'{e} is encoded as {e.encode("utf-8")} with three bytes: {byte}')
```

```
a is encoded as b'a' with a single byte: 97
€ is encoded as b'\xe2\x82\xac' with three bytes: [226, 130, 172]
```

此时你可能会想：为什么要在字节级别上工作？回想一下我们在第2章中关于字符标记和词标记之间权衡的讨论。我们可以决定从143,859个Unicode字符构建词汇表，但我们也希望将词——即Unicode字符的组合——包含在词汇表中，因此这个（已经非常大的）大小只是词汇表总大小的下限。这将使我们模型的嵌入层非常大，因为它为每个词汇表标记包含一个向量。

另一方面，如果我们只使用256个字节值作为词汇表，输入序列将被分割成许多小片段（每个字节构成Unicode字符），因此我们的模型将不得不处理长输入，并花费大量计算能力从单独的字节重建Unicode字符，然后再从这些字符重建词。关于这种开销的详细研究，请参阅伴随ByT5模型发布的论文。⁶

一个折中方案是通过扩展256个词的词汇表，加入最常见的字节组合，来构建一个中等大小的词汇表。这就是BPE算法采用的方法。其思想是通过迭代合并词汇表中最频繁共现的标记对，逐步构建一个预定义大小的词汇表。例如，如果t和h经常一起出现，就像在英语中那样，我们将添加一个标记th到词汇表中来建模这对标记，而不是将它们分开。t和h标记保留在词汇表中，用于标记它们不一起出现的情况。从基本单元的基础词汇表开始，我们就可以有效地建模任何字符串。

### 警告

注意不要混淆“字节对编码”中的“字节”和“字节级”中的“字节”。字节对编码这个名称来源于Philip Gage在1994年提出的一种数据压缩技术，最初是在字节上操作的。⁷ 与这个名字可能暗示的不同，NLP中的标准BPE算法通常在Unicode字符串上操作，而不是字节（尽管有一种新型的BPE专门在字节上操作，称为*字节级BPE*）。因此，如果我们以字节形式读取Unicode字符串，就可以重用一个简单的BPE子词分割算法。

在NLP中使用典型的BPE算法时，只有一个问题。这些算法设计用于处理干净的Unicode字符串作为输入，而不是字节，并且期望输入中是常规的ASCII字符，没有空格或控制字符。但在对应前256个字节的Unicode字符中，有许多控制字符（换行符、制表符、转义符、换行符和其他不可打印字符）。为了克服这个问题，GPT-2分词器首先将所有256个输入字节映射到标准BPE算法可以轻松处理的Unicode字符串——也就是说，我们将我们的256个基本值映射到所有对应标准可打印Unicode字符的Unicode字符串。

这些Unicode字符是用1个字节还是更多字节编码并不重要；重要的是我们最终有256个单一值，构成我们的基础词汇表，并且这256个值能被我们的BPE算法正确处理。让我们看一些使用GPT-2分词器的映射示例。我们可以按如下方式访问整个映射：

```python
from transformers.models.gpt2.tokenization_gpt2 import bytes_to_unicode

byte_to_unicode_map = bytes_to_unicode()
unicode_to_byte_map = dict((v, k) for k, v in byte_to_unicode_map.items())
base_vocab = list(unicode_to_byte_map.keys())

print(f'Size of our base vocabulary: {len(base_vocab)}')
print(f'First element: `{base_vocab[0]}`, last element: `{base_vocab[-1]}`')
```

```
Size of our base vocabulary: 256
First element: `!`, last element: `Ã`
```

我们可以在表10-1中查看一些常见的字节值和相关的映射Unicode字符。

表10-1. BPE中的字符映射示例

| 描述 | 字符 | 字节 | 映射后的字节 |
| :--- | :--- | :--- | :--- |
| 常规字符 | `a` 和 `?` | 97 和 63 | `a` 和 `?` |
| 不可打印的控制字符（回车符） | `U+000D` | 13 | `Đ` |
| 空格 | ` ` | 32 | `Ġ` |
| 不间断空格 | `\xa0` | 160 | `Ń` |
| 换行符 | `\n` | 10 | `Ċ` |

我们本可以使用更明确的转换，比如将换行符映射到NEWLINE字符串，但BPE算法通常设计用于处理字符。因此，为每个字节字符保留一个Unicode字符更容易与开箱即用的BPE算法处理。现在我们已经了解了Unicode编码的“黑魔法”，可以更好地理解我们的分词转换了：

```python
print(tokenizer.backend_tokenizer.pre_tokenizer.pre_tokenize_str(python_code))
```

```
[('def', (0, 3)), ('Ġsay', (3, 7)), ('_', (7, 8)), ('hello', (8, 13)), ('():', (13, 16)), ('ĠĠĠĠ', (16, 20)), ('Ġprint', (20, 26)), ('("', (26, 28)), ('Hello', (28, 33)), ('.', (33, 34)), ('ĠWorld', (34, 40)), ('!")', (40, 43)), ('Ġ#', (43, 45)), ('ĠPrint', (45, 51)), ('Ġit', (51, 54)), ('Ċ', (54, 55)), ('Ċ', (55, 56)), ('say', (56, 59)), ('_', (59, 60)), ('hello', (60, 65)), ('()', (65, 67)), ('Ċ', (67, 68))]
```

我们可以识别出换行符，正如我们现在知道的，它们被映射到 Ċ，以及空格，被映射到 Ġ。我们还看到：
- 空格，特别是连续的空格，被保留了下来（例如，'ĠĠĠĠ'中的三个空格）。
- 连续的空格被视为一个单词。
- 每个单词前的空格都附着在该单词上，并被视为该单词的一部分（例如，在'Ġsay'中）。

现在让我们尝试使用BPE模型。正如我们提到的，它负责将单词分割成子单元，直到所有子单元都属于预定义的词汇表。

我们的GPT-2分词器的词汇表包含50,257个词：
- 包含256个字节值的基础词汇表
- 通过反复合并最常共现的标记创建的50,000个额外标记
- 添加到词汇表中以表示文档边界的特殊字符

我们可以通过查看分词器的length属性轻松验证这一点：

```python
print(f"Size of the vocabulary: {len(tokenizer)}")
```

```
Size of the vocabulary: 50257
```

在我们的输入代码上运行完整管道，得到以下输出：

```python
print(tokenizer(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'Ġ', 'Ġ', 'Ġ', 'Ġ', 'Ġprint', '("',
 'Hello', ',', 'ĠWorld', '!"', ')', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 'say', '_',
 'hello', '()', 'Ġ']
```

正如我们所看到的，BPE分词器保留了大部分单词，但会将我们缩进中的多个空格分割成几个连续的空格。这是因为这个分词器并非专门针对代码进行训练，而主要是在连续空格很少见的文本上训练的。因此，BPE模型没有在词汇表中包含用于缩进的特定标记。这是分词器模型不适合数据集领域的一个例子。正如我们之前讨论的，解决方案是在目标语料库上重新训练分词器。那么，让我们开始吧！

## 训练分词器

让我们在语料库的一个片段上重新训练我们的字节级BPE分词器，以获得一个更适应Python代码的词汇表。重新训练🤗 Transformers提供的分词器很简单。我们只需要：

- 指定我们的目标词汇表大小。
- 准备一个迭代器，向其提供要处理的输入字符串列表，以训练分词器的模型。
- 调用 `train_new_from_iterator()` 方法。

与通常需要记忆训练语料库中大量特定细节的深度学习模型不同，分词器实际上只是被训练来提取主要的统计数据。简而言之，分词器只是被训练来了解哪些字母组合在我们的语料库中最常见。

因此，你不一定需要在非常大的语料库上训练你的分词器；语料库只需要能代表你的领域，并且足够大，以便分词器能够提取具有统计意义的度量。但根据词汇表大小和语料库中的确切文本，分词器最终可能会存储一些意想不到的词。例如，当我们查看GPT-2分词器词汇表中最长的词时，我们可以看到这一点：

```python
tokens = sorted(tokenizer.vocab.items(), key=lambda x: len(x[0]), reverse=True)
print([f'{tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[:8]]);
```

```
['ÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃÃ

## 在 Hub 上保存自定义分词器

现在我们的分词器已经训练完成，应该将其保存下来。保存它并能从任何地方访问的最简单方法是将其推送到 Hugging Face Hub。这在后续使用单独的训练服务器时将特别有用。

要创建一个私有模型仓库并将我们的分词器作为第一个文件保存其中，我们可以直接使用分词器的 `push_to_hub()` 方法。由于我们已经通过 `huggingface-cli login` 完成了账户认证，我们可以简单地按如下方式推送分词器：

```python
model_ckpt = "codeparrot"
org = "transformersbook"
new_tokenizer_larger.push_to_hub(model_ckpt, organization=org)
```

如果你不想推送到一个组织，可以简单地省略 `organization` 参数。这将在你的命名空间下创建一个名为 `codeparrot` 的仓库，任何人都可以通过运行以下代码来加载它：

```python
reloaded_tokenizer = AutoTokenizer.from_pretrained(org + "/" + model_ckpt)
print(reloaded_tokenizer(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'ĠĠĠĠ', 'Ġprint', '("', 'Hello', ',',
'ĠWorld', '!")', 'Ġ#', 'ĠPrint', 'ĠGit', 'Ġ', 'Ġ', 'say', '_', 'hello', '()',
'Ġ']
```

从 Hub 加载的分词器的行为与我们刚才看到的完全一致。我们也可以在 Hub 上查看其文件和保存的词汇表。为了可复现性，让我们也保存我们较小的分词器：

```python
new_tokenizer.push_to_hub(model_ckpt+ "-small-vocabulary", organization=org)
```

以上是深入构建一个针对特定用例的分词器的过程。接下来，我们将最终创建一个新模型并从头开始训练它。

---

这些标记看起来像是论坛上可能使用的分隔线。这很合理，因为 GPT-2 是在一个以 Reddit 为中心的语料库上训练的。现在让我们看看添加到词汇表中的最后几个词，也就是最不常见的词：

```python
tokens = sorted(tokenizer.vocab.items(), key=lambda x: x[1], reverse=True)
print([f'{tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[:12]]);
```

```
['<|endoftext|>', ' gazed', ' informants', ' Collider', ' regress', 'ominated',
 ' amplification', ' Compar', ' ..."', ' (/', ' Commission', ' Hitman']
```

第一个标记 `<|endoftext|>` 是用于指定文本序列结束的特殊标记，是在 BPE 词汇表构建之后添加的。对于这些标记中的每一个，我们的模型都必须学习一个相关的词嵌入，而我们可能不希望嵌入矩阵包含太多噪声词。还要注意，一些非常具有时间和空间特定性的世界知识（例如，像 Hitman 和 Commission 这样的专有名词）是如何通过这些词在词汇表中被赋予单独的标记和相关向量，从而嵌入到我们建模方法的非常底层的。BPE 分词器创建此类特定标记也可能表明目标词汇表大小过大，或者语料库包含特殊的标记。

让我们在我们的语料库上训练一个新的分词器，并检查其学习到的词汇表。由于我们只需要一个能合理代表我们数据集统计信息的语料库，让我们从语料库中选择大约 1-2 GB 的数据，或大约 100,000 个文档：

```python
from tqdm.auto import tqdm

length = 100000
dataset_name = 'transformersbook/codeparrot-train'
dataset = load_dataset(dataset_name, split="train", streaming=True)
iter_dataset = iter(dataset)

def batch_iterator(batch_size=10):
    for _ in tqdm(range(0, length, batch_size)):
        yield [next(iter_dataset)['content'] for _ in range(batch_size)]
```

```python
new_tokenizer = tokenizer.train_new_from_iterator(batch_iterator(),
                                            vocab_size=12500,
                                            initial_alphabet=base_vocab)
```

让我们研究一下 BPE 算法创建的第一个和最后一个词，以查看我们的词汇表有多相关。我们跳过 256 个字节标记，查看此后添加的第一个标记：

```python
tokens = sorted(new_tokenizer.vocab.items(), key=lambda x: x[1], reverse=False)
print([f'{tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[257:280]]);
```

```
[' ', ' ', ' ', ' ', ' ', 'se', 'in', ' ', 're', 'on', 'te', '\n', '\n', 'or', 'st', 'de', '\n ', 'th', 'le', '=', 'lf', 'self', 'me', 'al']
```

在这里我们可以看到各种标准级别的缩进和空白标记，以及像 `self`、`or` 和 `in` 这样的短常见 Python 关键字。这是一个好迹象，表明我们的 BPE 算法正在按预期工作。现在让我们看看最后几个词：

```python
print([f'{new_tokenizer.convert_tokens_to_string(t)}' for t,_ in tokens[-12:]]);
```

```
[' capt', ' embedded', ' regarding', 'Bundle', '355', ' recv', ' dmp', ' vault', ' Mongo', ' possibly', 'implementation', 'Matches']
```

这里仍然有一些相对常见的词，比如 `recv`，以及一些可能来自注释的更嘈杂的词。
我们也可以对我们简单的 Python 代码示例进行分词，以查看我们的分词器在简单示例上的表现：

```python
print(new_tokenizer(python_code).tokens())
```

```
['def', 'Ġs', 'ay', '_', 'hello', '():', 'ĠĠĠĠ', 'Ġprint', '(', '"', 'Hello', ',', 'ĠWor', 'ld', '!")', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 's', 'ay', '_', 'hello', '()', 'Ġ']
```

即使它们不是代码关键字，看到像 `World` 或 `say` 这样的常见英语单词被我们的分词器拆分也有点烦人，因为我们期望它们在语料库中出现得相当频繁。让我们检查一下所有 Python 保留关键字是否都在词汇表中：

```python
import keyword

print(f'There are in total {len(keyword.kwlist)} Python keywords.')
for keyw in keyword.kwlist:
    if keyw not in new_tokenizer.vocab:
        print(f'No, keyword `{keyw}` is not in the vocabulary')
```

```
There are in total 35 Python keywords.
No, keyword `await` is not in the vocabulary
No, keyword `finally` is not in the vocabulary
No, keyword `nonlocal` is not in the vocabulary
```

看起来有几个相当频繁的关键字，比如 `finally`，也不在词汇表中。让我们尝试使用数据集的更大样本来构建一个更大的词汇表。例如，我们可以构建一个包含 32,768 个词的词汇表（8 的倍数对于某些高效的 GPU/TPU 计算更好），并在我们语料库的两倍大小的切片上训练分词器：

```python
length = 200000
new_tokenizer_larger = tokenizer.train_new_from_iterator(batch_iterator(),
    vocab_size=32768, initial_alphabet=base_vocab)
```

我们不期望在添加更多文档时最频繁的标记会发生太大变化，但让我们看看最后几个标记：

```python
tokens = sorted(new_tokenizer_larger.vocab.items(), key=lambda x: x[1],
                reverse=False)
print([f'{tokenizer.convert_tokens_to_string(t)}' for t, _ in tokens[-12:]]);
```

```
['lineEdit', 'spik', ' BC', 'pective', 'OTA', 'theus', 'FLUSH', ' excutils',
'00000002', ' DIVISION', 'CursorPosition', ' InfoBar']
```

简要检查没有发现任何常规的编程关键字，这是有希望的。让我们尝试用新的更大的分词器对我们的示例代码进行分词：

```python
print(new_tokenizer_larger(python_code).tokens())
```

```
['def', 'Ġsay', '_', 'hello', '():', 'ĠĠĠĠ', 'Ġprint', '("', 'Hello', ',', 'ĠWorld', '!")', 'Ġ#', 'ĠPrint', 'Ġit', 'Ġ', 'Ġ', 'say', '_', 'hello', '()', 'Ġ']
```

在这里，缩进也方便地保留在词汇表中，我们看到像 `Hello`、`World` 和 `say` 这样的常见英语单词也作为单个标记被包含在内。这似乎更符合我们对模型在下游任务中可能看到的数据的期望。让我们像之前一样检查常见的 Python 关键字：

```python
for keyw in keyword.kwlist:
    if keyw not in new_tokenizer_larger.vocab:
        print(f'No, keyword `{keyw}` is not in the vocabulary')
```

```
No, keyword `nonlocal` is not in the vocabulary
```

我们仍然缺少 `nonlocal` 关键字，但它在实践中也很少使用，因为它使语法更复杂。将其排除在词汇表之外似乎是合理的。经过这次手动检查，我们更大的分词器似乎很适合我们的任务——但正如我们之前提到的，在不衡量模型性能的情况下，客观评估分词器的性能是一项具有挑战性的任务。我们将继续使用这个分词器并训练一个模型，看看它在实践中效果如何。

> **注意**
> 你可以通过比较分词后代码示例的序列长度，轻松验证新分词器的效率大约是标准 GPT-2 分词器的两倍。我们的分词器编码文本所使用的标记数量大约是现有分词器的一半，这免费为我们提供了两倍的有效模型上下文。当我们使用新的分词器在大小为 1,024 的上下文窗口上训练一个新模型时，这相当于使用旧分词器在大小为 2,048 的上下文窗口上训练相同的模型，其优势在于速度更快且内存效率更高。

## 从头训练模型

这可能是你一直期待的部分：模型训练。在本节中，我们将确定哪种架构最适合该任务，初始化一个没有预训练权重的新模型，设置一个自定义的数据加载类，并创建一个可扩展的训练循环。在最后的高潮部分，我们将分别训练拥有1.11亿和15亿参数的小型和大型GPT-2模型！但让我们不要操之过急。首先，我们需要确定哪种架构最适合代码自动补全。

> **提示**

在本节中，我们将实现一个比通常更长的脚本，以在分布式基础设施上训练模型。因此，你不应该独立运行每个代码片段，而应该下载🤗 Transformers仓库中提供的脚本。按照随附的说明，在你的硬件上使用🤗 Accelerate执行该脚本。

## 预训练目标的故事

既然我们有了大规模的预训练语料库和高效的分词器，我们就可以开始思考如何预训练一个Transformer模型。面对如此庞大的代码库，其中包含如图10-1所示的代码片段，我们可以处理多项任务。我们选择哪个任务将影响我们对预训练目标的选择。让我们看看三个常见的任务。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_403_0.png)

图10-1. 我们数据集中可能出现的Python函数示例

### 因果语言建模

文本数据的一个自然任务是向模型提供代码样本的开头，并要求它生成可能的补全。这是一个自监督训练目标，我们可以使用没有标注的数据集。这应该听起来很熟悉：它就是我们在第5章遇到的*因果语言建模*任务。一个直接相关的下游任务是代码自动补全，因此我们肯定会将这个模型列入候选名单。如图10-2所示，像GPT系列模型这样的仅解码器架构通常最适合这个任务。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_403_1.png)

图10-2. 在因果语言建模中，未来的token被遮蔽，模型必须预测它们；通常使用像GPT这样的解码器模型来完成此类任务

### 掩码语言建模

一个相关但略有不同的任务是向模型提供一个带噪声的代码样本，例如，将一条代码指令替换为随机词或掩码词，并要求它重建原始的干净样本，如图10-3所示。这也是一个自监督训练目标，通常被称为*掩码语言建模*或*去噪目标*。很难想到一个与去噪直接相关的下游任务，但去噪通常是一个很好的预训练任务，可以学习通用表示，以便用于后续的下游任务。我们在前面章节中使用的许多模型（如BERT和XLM-RoBERTa）都是以这种方式预训练的。因此，在大规模语料库上训练掩码语言模型，可以与在有限数量的标注样本上对下游任务进行微调相结合。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_404_0.png)

### 序列到序列训练

一个替代任务是使用启发式方法（如正则表达式）将注释或文档字符串与代码分离，并构建一个大规模的（代码，注释）对数据集，该数据集可用作标注数据集。然后，训练任务是一个监督训练目标，其中一类（代码或注释）用作模型的输入，另一类（注释或代码）用作标签。如图10-4所示，这是一个使用（输入，标签）对的*监督学习*案例。有了大规模、干净且多样化的数据集，以及具有足够容量的模型，我们可以尝试训练一个模型，使其学会将注释转录为代码，反之亦然。与这个监督训练任务直接相关的下游任务是根据代码生成文档，或根据文档生成代码，这取决于我们如何设置输入/输出。在这种设置下，一个序列被翻译成另一个序列，这正是T5、BART和PEGASUS等编码器-解码器架构大放异彩的地方。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_405_0.png)

由于我们想要构建一个代码自动补全模型，我们将选择第一个目标，并为该任务选择GPT架构。那么，让我们初始化一个新的GPT-2模型吧！

## 初始化模型

这是本书中我们第一次不使用`from_pretrained()`方法加载模型，而是初始化一个新模型。然而，我们将加载`gpt2-xl`的配置，以便使用相同的超参数，只调整新分词器的词汇表大小。然后，我们使用`from_config()`方法用这个配置初始化一个新模型：

```python
from transformers import AutoConfig, AutoModelForCausalLM, AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
config = AutoConfig.from_pretrained("gpt2-xl", vocab_size=len(tokenizer))
model = AutoModelForCausalLM.from_config(config)
```

让我们检查一下模型实际有多大：

```python
print(f'GPT-2 (xl) size: {model_size(model)/1000**2:.1f}M parameters')
```

```
GPT-2 (xl) size: 1529.6M parameters
```

这是一个拥有15亿参数的模型！这容量很大，但我们也有一个大型数据集。通常，只要数据集足够大，大型语言模型的训练效率会更高。让我们将新初始化的模型保存到*models/*文件夹中，并将其推送到Hub：

```python
model.save_pretrained("models/" + model_ckpt, push_to_hub=True,
                    organization=org)
```

考虑到检查点的大小（> 5 GB），将模型推送到Hub可能需要几分钟。由于这个模型相当大，我们还将创建一个更小的版本进行训练，以确保在扩大规模之前一切正常。我们将采用标准的GPT-2大小作为基础：

```python
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
config_small = AutoConfig.from_pretrained("gpt2", vocab_size=len(tokenizer))
model_small = AutoModelForCausalLM.from_config(config_small)
```

```python
print(f'GPT-2 size: {model_size(model_small)/1000**2:.1f}M parameters')
```

```
GPT-2 size: 111.0M parameters
```

让我们也将它保存到Hub，以便于共享和重用：

```python
model_small.save_pretrained("models/" + model_ckpt + "-small", push_to_hub=True, organization=org)
```

现在我们有了两个可以训练的模型，我们需要确保在训练期间能够高效地向它们输入数据。

## 实现数据加载器

为了能够以最大效率进行训练，我们希望向模型提供填满其上下文的序列。例如，如果我们的模型上下文长度为1,024个token，我们总是希望在训练期间提供1,024个token的序列。但我们的一些代码示例可能短于或长于1,024个token。为了向模型提供完整`sequence_length`的批次，我们应该要么丢弃最后一个不完整的序列，要么对其进行填充。然而，这将使我们的训练效率略有降低，并迫使我们处理填充和遮蔽填充token标签的问题。我们更受计算能力而非数据量的限制，因此我们将在这里采取简单高效的方法。我们可以使用一个小技巧来确保我们不会丢失太多尾部片段：我们可以对多个示例进行分词，然后用特殊的序列结束token将它们连接起来，得到一个非常长的序列。最后，我们将这个序列分成大小相等的块，如图10-5所示。通过这种方法，我们最多只会在末尾丢失一小部分数据。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_408_0.png)

例如，我们可以通过定义输入字符串的字符长度来确保在分词后的示例中大约有一百个完整的序列：

```python
input_characters = number_of_sequences * sequence_length * characters_per_token
```

其中：

- `input_characters`是输入到我们分词器的字符串中的字符数。
- `number_of_sequences`是我们希望从分词器获得的（截断后的）序列数量（例如，100）。
- `sequence_length`是分词器返回的每个序列的token数量（例如，1,024）。
- `characters_per_token`是我们首先需要估计的每个输出token的平均字符数。

如果我们输入一个包含`input_characters`个字符的字符串，那么平均我们将得到`number_of_sequences`个输出序列，并且我们可以轻松计算出通过丢弃最后一个序列我们损失了多少输入数据。如果`number_of_sequences=100`，这意味着我们堆叠了大约100个序列，最多丢失最后一个元素，该元素可能太短或太长。这相当于最多损失我们数据集的1%。同时，这种方法确保我们不会因为截断大多数文件结尾而引入偏差。

让我们首先估计我们数据集中每个token的平均字符长度：

```python
examples, total_characters, total_tokens = 500, 0, 0
dataset = load_dataset('transformersbook/codeparrot-train', split='train',
                      streaming=True)

for _, example in tqdm(zip(range(examples), iter(dataset)), total=examples):
    total_characters += len(example['content'])
    total_tokens += len(tokenizer(example['content']).tokens())

characters_per_token = total_characters / total_tokens

print(characters_per_token)
```

## 定义训练循环

我们现在已具备编写训练循环的所有要素。训练我们自己的语言模型有一个明显的限制，即我们所使用的GPU的内存限制。即使在现代显卡上，你也无法在合理时间内训练一个GPT-2规模的模型。在本教程中，我们将实现*数据并行*，这将帮助我们利用多个GPU进行训练。幸运的是，我们可以使用🤗 Accelerate来使我们的代码具备可扩展性。🤗 Accelerate库旨在使分布式训练——以及更换底层训练硬件——变得简单。我们也可以使用Trainer进行分布式训练，但🤗 Accelerate让我们能完全控制训练循环，这正是我们在此想要探索的。

🤗 Accelerate提供了一个简单的API，使训练脚本能够以混合精度在任何类型的分布式设置（单GPU、多GPU和TPU）中运行。相同的代码随后可以无缝地在您的本地机器上运行以进行调试，或在您强大的训练集群上运行以进行最终训练。您只需要对原生的PyTorch训练循环进行少量更改：

```python
import torch
import torch.nn.functional as F
from datasets import load_dataset
+ from accelerate import Accelerator

- device = 'cpu'
+ accelerator = Accelerator()

- model = torch.nn.Transformer().to(device)
+ model = torch.nn.Transformer()
optimizer = torch.optim.Adam(model.parameters())
dataset = load_dataset('my_dataset')
data = torch.utils.data.DataLoader(dataset, shuffle=True)
+ model, optimizer, data = accelerator.prepare(model, optimizer, data)

model.train()
for epoch in range(10):
    for source, targets in data:
-        source = source.to(device)
-        targets = targets.to(device)
        optimizer.zero_grad()
        output = model(source)
        loss = F.cross_entropy(output, targets)
-        loss.backward()
+        accelerator.backward(loss)
        optimizer.step()
```

更改的核心部分是调用`prepare()`，它确保模型、优化器和数据加载器都已准备好并分布在基础设施上。对PyTorch训练循环的这些微小更改使您能够轻松地在不同基础设施上扩展训练。考虑到这一点，让我们开始构建训练脚本并定义一些辅助函数。首先，我们设置训练的超参数，并将它们包装在一个Namespace中以便于访问：

```python
from argparse import Namespace

### 注释掉的参数对应于小模型
config = {"train_batch_size": 2, # 12
          "valid_batch_size": 2, # 12
          "weight_decay": 0.1,
          "shuffle_buffer": 1000,
          "learning_rate": 2e-4, # 5e-4
          "lr_scheduler_type": "cosine",
          "num_warmup_steps": 750, # 2000
          "gradient_accumulation_steps": 16, # 1
          "max_train_steps": 50000, # 150000
          "max_eval_steps": -1,
          "seq_length": 1024,
          "seed": 1,
          "save_checkpoint_steps": 50000} # 15000

args = Namespace(**config)
```

接下来，我们设置训练日志。由于我们是从头开始训练模型，训练过程将花费一段时间并需要昂贵的基础设施。因此，我们希望确保所有相关信息都被存储且易于访问。`setup_logging()`方法设置了三个级别的日志记录：使用标准Python Logger、TensorBoard和Weights & Biases。根据您的偏好和用例，您可以在此处添加或移除日志框架：

```python
from torch.utils.tensorboard import SummaryWriter
import logging
import wandb

def setup_logging(project_name):
    logger = logging.getLogger(__name__)
    logging.basicConfig(
        format="%(asctime)s - %(levelname)s - %(name)s - %(message)s",
        datefmt="%m/%d/%Y %H:%M:%S", level=logging.INFO, handlers=[
        logging.FileHandler(f"log/debug_{accelerator.process_index}.log"),
        logging.StreamHandler()])
    if accelerator.is_main_process: # 我们只想设置一次日志
        wandb.init(project=project_name, config=args)
        run_name = wandb.run.name
        tb_writer = SummaryWriter()
        tb_writer.add_hparams(vars(args), {'0': 0})
        logger.setLevel(logging.INFO)
        datasets.utils.logging.set_verbosity_debug()
        transformers.utils.logging.set_verbosity_info()
    else:
        tb_writer = None
        run_name = ""
        logger.setLevel(logging.ERROR)
        datasets.utils.logging.set_verbosity_error()
        transformers.utils.logging.set_verbosity_error()
    return logger, tb_writer, run_name
```

每个工作进程都有一个唯一的`accelerator.process_index`，我们将其与`FileHandler`一起使用，将每个工作进程的日志写入单独的文件。我们还使用了`accelerator.is_main_process`属性，该属性仅对主工作进程为真。我们确保不会多次初始化TensorBoard和Weights & Biases日志记录器，并降低其他工作进程的日志级别。我们返回自动生成的、唯一的`wandb.run.name`，我们稍后将用它来命名我们在Hub上的实验分支。

我们还将定义一个函数，使用TensorBoard和Weights & Biases记录指标。我们再次在此处使用`accelerator.is_main_process`，以确保我们只记录一次指标，而不是为每个工作进程都记录：

```python
def log_metrics(step, metrics):
    logger.info(f"Step {step}: {metrics}")
    if accelerator.is_main_process:
```

至此，我们已具备创建自己的`IterableDataset`（这是PyTorch提供的一个辅助类）所需的一切，用于为模型准备恒定长度的输入。我们只需要继承自`IterableDataset`并设置`__iter__()`函数，该函数使用我们刚刚讨论过的逻辑来生成下一个元素：

```python
import torch
from torch.utils.data import IterableDataset

class ConstantLengthDataset(IterableDataset):
    def __init__(self, tokenizer, dataset, seq_length=1024,
                 num_of_sequences=1024, chars_per_token=3.6):
        self.tokenizer = tokenizer
        self.concat_token_id = tokenizer.eos_token_id
        self.dataset = dataset
        self.seq_length = seq_length
        self.input_characters = seq_length * chars_per_token * num_of_sequences

    def __iter__(self):
        iterator = iter(self.dataset)
        more_examples = True
        while more_examples:
            buffer, buffer_len = [], 0
            while True:
                if buffer_len >= self.input_characters:
                    m=f"Buffer full: {buffer_len}>={self.input_characters:.0f}"
                    print(m)
                    break
                try:
                    m=f"Fill buffer: {buffer_len}<{self.input_characters:.0f}"
                    print(m)
                    buffer.append(next(iterator)["content"])
                    buffer_len += len(buffer[-1])
                except StopIteration:
                    iterator = iter(self.dataset)

        all_token_ids = []
        tokenized_inputs = self.tokenizer(buffer, truncation=False)
        for tokenized_input in tokenized_inputs["input_ids"]:
            for tokenized_input in tokenized_inputs:
                all_token_ids.extend(tokenized_input + [self.concat_token_id])

        for i in range(0, len(all_token_ids), self.seq_length):
            input_ids = all_token_ids[i : i + self.seq_length]
            if len(input_ids) == self.seq_length:
                yield torch.tensor(input_ids)
```

`__iter__()`函数会构建一个字符串缓冲区，直到其中包含足够的字符。缓冲区中的所有元素都会被分词并与EOS标记连接，然后`all_token_ids`中的长序列被分割成`seq_length`大小的片段。通常，我们需要注意力掩码来堆叠不同长度的填充序列，并确保在训练期间忽略填充。我们通过只提供相同（最大）长度的序列来处理这个问题，因此我们这里不需要掩码，只返回`input_ids`。让我们测试一下我们的可迭代数据集：

```python
shuffled_dataset = dataset.shuffle(buffer_size=100)
constant_length_dataset = ConstantLengthDataset(tokenizer, shuffled_dataset,
                                               num_of_sequences=10)
dataset_iterator = iter(constant_length_dataset)

lengths = [len(b) for _, b in zip(range(5), dataset_iterator)]
print(f"Lengths of the sequences: {lengths}")
```

```
Fill buffer: 0<36864
Fill buffer: 3311<36864
Fill buffer: 9590<36864
Fill buffer: 22177<36864
Fill buffer: 25530<36864
Fill buffer: 31098<36864
Fill buffer: 32232<36864
Fill buffer: 33867<36864
Buffer full: 41172>=36864
Lengths of the sequences: [1024, 1024, 1024, 1024, 1024]
```

很好，这按预期工作，我们得到了模型的恒定长度输入。现在我们有了模型的可靠数据源，是时候构建实际的训练循环了。

> **提示**

请注意，我们在创建`ConstantLengthDataset`之前打乱了原始数据集。由于这是一个可迭代数据集，我们不能在开始时就打乱整个数据集。相反，我们设置一个大小为`buffer_size`的缓冲区，并在从数据集获取元素之前打乱此缓冲区中的元素。

## 模型保存

我们在模型仓库内运行脚本，开始时会根据从Weights & Biases获取的`run_name`检出一个新分支。之后，我们在每个检查点提交模型并推送到Hub。通过这种设置，每个实验都在一个新分支上，每次提交代表一个模型检查点。请注意，我们需要调用`wait_for_everyone()`和`unwrap_model()`来确保存储模型时模型已正确同步。

## 优化

对于模型优化，我们使用AdamW优化器，并在初始线性预热阶段后采用余弦学习率调度。对于超参数，我们严格遵循GPT-3论文中描述的类似规模模型的参数设置。⁸

## 评估

我们每次保存模型时都会在评估集上进行评估——即每`save_checkpoint_steps`步以及训练结束后。除了验证损失，我们还会记录验证困惑度。

## 梯度累积与检查点

即使使用最新的GPU，所需的批量大小也无法完全放入单个GPU的显存中。因此，我们实现了梯度累积，它会在多次反向传播过程中累积梯度，并在累积足够梯度后进行一次优化。在第6章中，我们已经看到如何使用Trainer来实现这一点。对于大型模型，即使单个批次也无法完全放入单个GPU。通过一种称为梯度检查点的方法，我们可以用大约20%的训练速度下降来换取显存占用的减少。⁹ 这使我们能够将大型模型放入单个GPU中。

一个可能仍然有些模糊的方面是在多个GPU上训练模型意味着什么。根据模型大小和数据量，有几种分布式训练模型的方法。🤗 Accelerate使用的方法称为数据并行分布式训练（DataDistributedParallelism，DDP）。这种方法的主要优势在于，它允许你使用更大的批量大小来更快地训练模型，而这些批量大小无法放入任何单个GPU中。该过程如图10-6所示。

接下来，让我们编写一个函数，使用我们全新的`ConstantLengthDataset`类为训练集和验证集创建数据加载器：

```python
from torch.utils.data.dataloader import DataLoader

def create_dataloaders(dataset_name):
    train_data = load_dataset(dataset_name+'-train', split="train",
                              streaming=True)
    train_data = train_data.shuffle(buffer_size=args.shuffle_buffer,
                                    seed=args.seed)
    valid_data = load_dataset(dataset_name+'-valid', split="validation",
                              streaming=True)

    train_dataset = ConstantLengthDataset(tokenizer, train_data,
                                          seq_length=args.seq_length)
    valid_dataset = ConstantLengthDataset(tokenizer, valid_data,
                                          seq_length=args.seq_length)

    train_dataloader=DataLoader(train_dataset, batch_size=args.train_batch_size)
    eval_dataloader=DataLoader(valid_dataset, batch_size=args.valid_batch_size)
    return train_dataloader, eval_dataloader
```

最后，我们将数据集包装在`DataLoader`中，它也负责处理批处理。🤗 Accelerate将负责将批次分发给每个工作进程。

我们需要实现的另一个方面是优化。我们将在主循环中设置优化器和学习率调度，但这里我们定义一个辅助函数来区分应该应用权重衰减的参数。通常，偏置和LayerNorm权重不应用权重衰减：

```python
def get_grouped_params(model, no_decay=["bias", "LayerNorm.weight"]):
    params_with_wd, params_without_wd = [], []
    for n, p in model.named_parameters():
        if any(nd in n for nd in no_decay):
            params_without_wd.append(p)
        else:
            params_with_wd.append(p)
    return [{'params': params_with_wd, 'weight_decay': args.weight_decay},
            {'params': params_without_wd, 'weight_decay': 0.0}]
```

最后，我们希望不时地在验证集上评估模型，因此让我们添加一个评估函数，可以调用它来计算评估集上的损失和困惑度：

```python
def evaluate():
    model.eval()
    losses = []
    for step, batch in enumerate(eval_dataloader):
        with torch.no_grad():
            outputs = model(batch, labels=batch)
        loss = outputs.loss.repeat(args.valid_batch_size)
        losses.append(accelerator.gather(loss))
        if args.max_eval_steps > 0 and step >= args.max_eval_steps: break
    loss = torch.mean(torch.cat(losses))
    try:
        perplexity = torch.exp(loss)
    except OverflowError:
        perplexity = torch.tensor(float("inf"))
    return loss.item(), perplexity.item()
```

困惑度衡量模型输出概率分布预测目标词元的效果。因此，较低的困惑度对应更好的性能。请注意，我们可以通过对模型输出的交叉熵损失取指数来计算困惑度。特别是在训练开始时，当损失仍然很高时，计算困惑度时可能会出现数值溢出。我们捕获此错误，并在这些情况下将困惑度设置为无穷大。

在我们将所有内容整合到训练脚本之前，还有一个额外的函数需要使用。正如你现在所知，Hugging Face Hub在底层使用Git来存储和版本化模型和数据集。通过*huggingface_hub*库中的`Repository`类，你可以以编程方式访问仓库，并进行拉取、分支、提交或推送。我们将在脚本中使用它，在训练期间持续将模型检查点推送到Hub。

现在我们已经准备好了所有这些辅助函数，可以编写训练脚本的核心部分了：

```python
set_seed(args.seed)

### Accelerator
accelerator = Accelerator()
samples_per_step = accelerator.state.num_processes * args.train_batch_size

### Logging
logger, tb_writer, run_name = setup_logging(project_name.split("/")[1])
logger.info(accelerator.state)

### Load model and tokenizer
if accelerator.is_main_process:
    hf_repo = Repository("./", clone_from=project_name, revision=run_name)
model = AutoModelForCausalLM.from_pretrained("./", gradient_checkpointing=True)
tokenizer = AutoTokenizer.from_pretrained("./")

### Load dataset and dataloader
train_dataloader, eval_dataloader = create_dataloaders(dataset_name)

### Prepare the optimizer and learning rate scheduler
optimizer = AdamW(get_grouped_params(model), lr=args.learning_rate)
lr_scheduler = get_scheduler(name=args.lr_scheduler_type, optimizer=optimizer,
                            num_warmup_steps=args.num_warmup_steps,
                            num_training_steps=args.max_train_steps,)
def get_lr():
    return optimizer.param_groups[0]['lr']

### Prepare everything with our `accelerator` (order of args is not important)
model, optimizer, train_dataloader, eval_dataloader = accelerator.prepare(
    model, optimizer, train_dataloader, eval_dataloader)

### Train model
model.train()
completed_steps = 0
for step, batch in enumerate(train_dataloader, start=1):
    loss = model(batch, labels=batch).loss
    log_metrics(step, {'lr': get_lr(), 'samples': step*samples_per_step,
                       'steps': completed_steps, 'loss/train': loss.item()})
    loss = loss / args.gradient_accumulation_steps
    accelerator.backward(loss)
    if step % args.gradient_accumulation_steps == 0:
        optimizer.step()
        lr_scheduler.step()
        optimizer.zero_grad()
        completed_steps += 1
        if step % args.save_checkpoint_steps == 0:
            logger.info('Evaluating and saving model checkpoint')
            eval_loss, perplexity = evaluate()
            log_metrics(step, {'loss/eval': eval_loss, 'perplexity': perplexity})
            accelerator.wait_for_everyone()
            unwrapped_model = accelerator.unwrap_model(model)
            if accelerator.is_main_process:
                unwrapped_model.save_pretrained("./")
                hf_repo.push_to_hub(commit_message=f'step {step}')
            model.train()
        if completed_steps >= args.max_train_steps:
            break

### Evaluate and save the last checkpoint
logger.info('Evaluating and saving model after training')
eval_loss, perplexity = evaluate()
log_metrics(step, {'loss/eval': eval_loss, 'perplexity': perplexity})
accelerator.wait_for_everyone()
unwrapped_model = accelerator.unwrap_model(model)
if accelerator.is_main_process:
    unwrapped_model.save_pretrained("./")
    hf_repo.push_to_hub(commit_message=f'final model')
```

这是一个相当长的代码块，但请记住，这就是在分布式基础设施上训练一个精巧的大型语言模型所需的全部代码。让我们稍微分解一下这个脚本，并强调最重要的部分：

## 训练过程

我们将训练脚本保存在名为 *codeparrot_training.py* 的文件中，以便在训练服务器上执行。为了让操作更简便，我们会将该文件与包含所有必需 Python 依赖项的 *requirements.txt* 文件一起添加到 Hub 上的模型仓库中。请记住，Hub 上的模型本质上是 Git 仓库，因此我们可以直接克隆仓库、添加所需文件，然后推送回 Hub。在训练服务器上，我们只需执行以下几条命令即可启动训练：

```
$ git clone https://huggingface.co/transformersbook/codeparrot
$ cd codeparrot
$ pip install -r requirements.txt
$ wandb login
$ accelerate config
$ accelerate launch codeparrot_training.py
```

就这样——我们的模型开始训练了！请注意，`wandb login` 会提示你通过 Weights & Biases 进行身份验证以记录日志。`accelerate config` 命令将引导你完成基础设施设置；你可以在表 10-2 中查看本实验使用的配置。我们所有实验均使用 a2-megagpu-16g 实例，这是一台配备 16 块 A100 GPU（每块 40 GB 显存）的工作站。

### 表 10-2. 训练 CodeParrot 模型所用的配置

| 设置项 | 值 |
|---|---|
| 计算环境？ | 多 GPU |
| 机器数量？ | 1 |
| 使用 DeepSpeed？ | 否 |
| 进程数量？ | 16 |
| 使用 FP16？ | 是 |

在该基础设施上使用这些设置运行训练脚本，小型模型和大型模型分别需要约 24 小时和 7 天。如果你训练自己的自定义模型，请确保代码能在较小规模的基础设施上顺利运行，以确保昂贵的长时间训练也能顺利完成。当整个训练过程成功完成后，你可以使用以下命令将 Hub 上的实验分支合并回主分支：

```
$ git checkout main
$ git merge <RUN_NAME>
$ git push
```

当然，*RUN_NAME* 应替换为你想要合并的 Hub 上的实验分支名称。现在我们有了一个训练好的模型，让我们来看看如何评估其性能。

## 结果与分析

在焦急地监控日志一周后，你可能会看到类似图 10-7 所示的损失和困惑度曲线。训练损失和验证困惑度持续下降，并且在对数-对数坐标系下损失曲线几乎呈线性。我们还观察到，尽管总体训练时间更长，但大型模型在处理的 token 数量方面收敛得更快。

那么，我们能用这个刚从 GPU 烤箱中出炉的新鲜语言模型做什么呢？嗯，我们可以用它来为我们编写一些代码。我们可以进行两类分析：定性分析和定量分析。前者我们查看具体示例，试图更好地理解模型在哪些情况下成功、在哪些情况下失败。后者我们则在大量测试用例上对模型性能进行统计评估。在本节中，我们将探讨如何使用我们的模型。首先看几个示例，然后简要讨论如何系统、更稳健地评估模型。首先，我们将小型模型封装到一个 pipeline 中，并用它来续写一些代码输入：

```python
from transformers import pipeline, set_seed

model_ckpt = 'transformersbook/codeparrot-small'
generation = pipeline('text-generation', model=model_ckpt, device=0)
```

现在我们可以使用生成 pipeline 从给定的提示生成候选补全。默认情况下，pipeline 会生成代码直到达到预定义的最大长度，输出可能包含多个函数或类。因此，为了保持输出简洁，我们将实现一个 `first_block()` 函数，使用正则表达式提取第一个出现的函数或类。下面的 `complete_code()` 函数应用此逻辑来打印 CodeParrot 生成的补全：

```python
import re
from transformers import set_seed

def first_block(string):
    return re.split('\nclass\ndef\n#\n@\nprint\nif', string)[0].rstrip()

def complete_code(pipe, prompt, max_length=64, num_completions=4, seed=1):
    set_seed(seed)
    gen_kwargs = {"temperature":0.4, "top_p":0.95, "top_k":0, "num_beams":1,
                  "do_sample":True,}
    code_gens = generation(prompt, num_return_sequences=num_completions,
                           max_length=max_length, **gen_kwargs)
    code_strings = []
    for code_gen in code_gens:
        generated_code = first_block(code_gen['generated_text'][len(prompt):])
        code_strings.append(generated_code)
    print(('\n'+'='*80 + '\n').join(code_strings))
```

让我们从一个简单的例子开始，让模型为我们编写一个计算矩形面积的函数：

```python
prompt = """def area_of_rectangle(a: float"""
```

```python
return [url for url in re.findall(r'<a href="(/.*)"', html)]
==============================================================================
============

return re.findall(r'<a href="(.*?)" class="url"[^>]*>', html)
```

虽然第二次尝试没有完全正确，但其他三个生成结果是正确的。我们可以在 Hugging Face 主页上测试该函数：

```python
import requests

def get_urls_from_html(html):
    return [url for url in re.findall(r'<a href="(.*?)"', html) if url]

print(" | ".join(get_urls_from_html(requests.get('https://hf.co/').text)))
```

```
https://github.com/huggingface/transformers | /allenai | /facebook |
/asteroid-team | /google | /amazon | /speechbrain | /microsoft | /grammarly |
/models | /inference-api | /distilbert-base-uncased |
/dbmdz/bert-large-cased-finetuned-conll03-english |
https://huggingface.co/transformers | https://arxiv.org/abs/1811.06031 |
https://arxiv.org/abs/1803.10631 | https://transformer.huggingface.co/ | /coref
| https://medium.com/huggingface/distilbert-8cf3380435b5
```

我们可以看到，所有以 https 开头的 URL 都是外部页面，而其他则是主网站的子页面。这正是我们想要的。最后，让我们加载大型模型，看看能否用它将一个函数从纯 Python 翻译成 NumPy：

```python
model_ckpt = 'transformersbook/codeparrot'
generation = pipeline('text-generation', model=model_ckpt, device=0)

prompt = """# a function in native python:
def mean(a):
    return sum(a)/len(a)

### the same function using numpy:
import numpy as np
def mean(a):"""
complete_code(generation, prompt, max_length=64)
```

将 `pad_token_id` 设置为 `eos_token_id`:0 以进行开放式生成。

```
return np.mean(a)
==============================================================================
============

return np.mean(a)
==============================================================================
============

return np.mean(a)
==============================================================================
============

return np.mean(a)
```

这成功了！让我们看看是否也能使用 CodeParrot 模型来帮助我们构建一个 Scikit-learn 模型：

```
prompt = """X = np.random.randn(100, 100)
y = np.random.randint(0, 1, 100)

### fit random forest classifier with 20 estimators"""
complete_code(generation, prompt, max_length=96)
```

将 `pad_token_id` 设置为 `eos_token_id`:0 以进行开放式生成。

```
reg = DummyRegressor()

forest = RandomForestClassifier(n_estimators=20)

forest.fit(X, y)
==============================================================================
============

clf = ExtraTreesClassifier(n_estimators=100, max_features='sqrt')
clf.fit(X, y)
==============================================================================
============

clf = RandomForestClassifier(n_estimators=20, n_jobs=n_jobs, random_state=1)
clf.fit(X, y)
==============================================================================
============
```

```
clf = RandomForestClassifier(n_estimators=20)
clf.fit(X, y)
```

尽管在第二次尝试中，它试图训练一个极端随机树分类器，但在其他情况下，它生成了我们要求的内容。

在第5章中，我们探讨了一些衡量生成文本质量的指标。其中之一是 BLEU 分数，它经常被用于此目的。虽然这个指标总体上有其局限性，但它尤其不适合我们的用例。BLEU 分数衡量的是参考文本和生成文本之间 *n*-gram 的重叠度。在编写代码时，我们在变量和类名方面有很大的自由度，只要命名方案保持一致，程序的成功并不取决于具体的命名。然而，BLEU 分数会惩罚那些偏离参考命名的生成结果，而这种命名实际上几乎是无法预测的（即使对于人类程序员也是如此）。

在软件开发中，有更好、更可靠的方法来衡量代码质量，例如单元测试。所有 OpenAI Codex 模型都是这样评估的：通过运行多个代码生成任务，并通过一组单元测试来计算通过测试的生成结果的比例。¹⁰ 为了进行适当的性能衡量，我们应该对我们的模型应用相同的评估方案，但这超出了本章的范围。你可以在该模型的配套博客文章中找到关于 CodeParrot 在 HumanEval 基准测试上表现的详细信息。

## 结论

让我们暂时退一步，思考一下我们在本章中取得的成就。我们的目标是为 Python 创建一个代码自动补全功能。首先，我们构建了一个适合预训练大型语言模型的自定义大规模数据集。然后，我们创建了一个自定义分词器，能够使用该数据集高效地编码 Python 代码。最后，在 🤗 Accelerate 的帮助下，我们将所有内容整合在一起，并编写了一个训练脚本，在多 GPU 基础设施上，用不到两百行代码从头开始训练 GPT-2 模型的小型和大型版本。通过研究模型输出，我们看到它可以生成合理的代码续写，并且我们讨论了如何系统地评估该模型。

你现在不仅知道如何微调 Hub 上的众多预训练模型中的任何一个，还知道当有足够的数据和计算资源时，如何从头开始预训练一个自定义模型。你现在已准备好使用 transformers 来处理几乎任何 NLP 用例。那么问题是：下一步去哪里？在下一章也是最后一章中，我们将探讨该领域目前的发展方向，以及除了 NLP 之外，transformer 模型还能应对哪些令人兴奋的新应用和领域。

1.  Y. Zhu 等人，《Aligning Books and Movies: Towards Story-Like Visual Explanations by Watching Movies and Reading Books》，(2015)；J. Dodge 等人，《Documenting the English Colossal Clean Crawled Corpus》，(2021)。
2.  J. Bandy 和 N. Vincent，《Addressing Documentation Debt in Machine Learning Research: A Retrospective Datasheet for BookCorpus》，(2021)。
3.  B. Hutchinson 等人，《Towards Accountability for Machine Learning Datasets: Practices from Software Engineering and Infrastructure》，(2020)。
4.  相比之下，GitHub Copilot 支持十几种编程语言。
5.  M.-A. Lachaux 等人，《Unsupervised Translation of Programming Languages》，(2020)。
6.  L. Xue 等人，《ByT5: Towards a Token-Free Future with Pre-Trained Byte-to-Byte Models》，(2021)。
7.  P. Gage，《A New Algorithm for Data Compression》，*The C Users Journal* 12, no. 2 (1994): 23–38, https://dx.doi.org/10.14569/IJACSA.2012.030803。
8.  T. Brown 等人，《Language Models Are Few-Shot Learners》，(2020)。
9.  你可以在 OpenAI 的[发布文章](https://openai.com/blog/research)中阅读更多关于梯度检查点的信息。
10. M. Chen 等人，《Evaluating Large Language Models Trained on Code》，(2021)。

# 第11章 未来方向

在整本书中，我们探索了 transformers 在广泛 NLP 任务中的强大能力。在最后一章中，我们将转换视角，看看这些模型当前面临的一些挑战以及试图克服这些挑战的研究趋势。在第一部分，我们探讨扩展 transformers 的主题，包括模型和语料库规模。然后，我们将注意力转向为提高自注意力机制效率而提出的各种技术。最后，我们探索新兴且令人兴奋的 *多模态 transformers* 领域，它可以对跨多个领域（如文本、图像和音频）的输入进行建模。

## 扩展 Transformers

2019年，研究员 Richard Sutton 写了一篇题为《The Bitter Lesson》的挑衅性文章，他在文中论证道：

> 从70年的AI研究中可以读到的最大教训是，利用计算的通用方法最终是最有效的，而且效果显著……为了寻求短期内能产生差异的改进，研究人员试图利用他们对领域的知识，但从长远来看，唯一重要的是利用计算。这两者不必相互对立，但在实践中它们往往如此……而基于人类知识的方法倾向于以使方法更不适合利用通用计算方法的方式使方法复杂化。

这篇文章提供了几个历史例子，比如下棋或围棋，在这些例子中，在AI系统中编码人类知识的方法最终被增加的计算能力所超越。Sutton 称之为AI研究领域的“惨痛教训”：

> 我们必须吸取这个惨痛的教训：从长远来看，植入我们认为的思考方式是行不通的……从这个惨痛教训中应该学到的一件事是通用方法的巨大威力，这些方法即使在可用计算变得非常巨大时，也能随着计算的增加而持续扩展。似乎能以这种方式任意扩展的两种方法是搜索和学习。

现在有迹象表明，类似的教训正在 transformers 领域上演；尽管许多早期的 BERT 和 GPT 后续模型专注于调整架构或预训练目标，但到2021年中期，表现最好的模型，如 GPT-3，本质上是原始模型的基本扩展版本，没有太多架构修改。在图11-1中，你可以看到自2017年原始 Transformer 架构发布以来最大模型发展的时间线，这表明模型规模在短短几年内增长了超过四个数量级！

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_435_0.png)

这种显著的增长源于经验证据：大型语言模型在下游任务上表现更优，并且在100亿至1000亿参数范围内，零样本学习和少样本学习等有趣能力开始涌现。然而，参数数量并非影响模型性能的唯一因素；计算量和训练数据量也必须同步扩展，才能训练这些“巨兽”。鉴于像GPT-3这样的大型语言模型训练成本估计高达460万美元，能够提前预估模型性能显然是非常可取的。有些令人惊讶的是，语言模型的性能似乎遵循一种*幂律关系*，这种关系与模型规模及其他因素相关，并被一系列缩放定律所规范化。¹ 让我们来看看这个令人兴奋的研究领域。

## 缩放定律

缩放定律通过研究语言模型在不同计算预算 $C$、数据集大小 $D$ 和模型规模 $N$ 下的行为，能够经验性地量化“越大越好”的范式。² 基本思路是绘制交叉熵损失 $L$ 对这三个因素的依赖关系，并确定是否存在某种规律。对于像GPT系列这样的自回归模型，其损失曲线如图11-2所示，其中每条蓝色曲线代表单个模型的训练过程。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_437_0.png)

从这些损失曲线中，我们可以得出以下几点结论：

*性能与规模的关系*

尽管许多NLP研究人员专注于架构调整或超参数优化（如调整层数或注意力头数）以在固定数据集上提升性能，但缩放定律的启示在于，通向更好模型的更有效路径是专注于同步增加 $N$、$C$ 和 $D$。

*平滑的幂律关系*

测试损失 $L$ 与 $N$、$C$ 和 $D$ 中的每一个在多个数量级上都存在幂律关系（幂律关系在双对数尺度上呈线性）。对于 X = N , C , D，我们可以将这些幂律关系表示为 L ( X ) ~ 1 / X α，其中 α 是通过拟合图11-2所示的损失曲线确定的缩放指数。³ α X 的典型值在0.05到0.095之间，这些幂律的一个吸引人之处在于，损失曲线的早期部分可以外推，以预测如果训练时间大大延长，近似损失会是多少。

*样本效率*

大型模型能够以更少的训练步骤达到与较小模型相同的性能。这可以通过比较损失曲线在若干训练步骤后趋于平稳的区域看出，这表明与单纯扩大模型相比，性能提升的收益在递减。

有些令人惊讶的是，缩放定律在其他模态中也被观察到，如图像、视频和数学问题求解，如图11-3所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_438_0.png)

幂律缩放是否是Transformer语言模型的普遍属性目前尚不清楚。目前，我们可以将缩放定律用作一种工具，来外推大型、昂贵的模型，而无需显式地训练它们。然而，缩放并不像听起来那么容易。现在让我们来看看在探索这一前沿领域时出现的一些挑战。

## 缩放的挑战

虽然理论上扩大规模听起来很简单（“只需增加更多层！”），但实际上存在许多困难。以下是扩展语言模型时可能遇到的一些最大挑战：

*基础设施*

配置和管理可能跨越数百或数千个节点（每个节点配备相应数量GPU）的基础设施，这绝非胆小者能胜任。所需数量的节点是否可用？节点间的通信是否成为瓶颈？解决这些问题需要与大多数数据科学团队不同的技能组合，通常涉及熟悉运行大规模分布式实验的专业工程师。

*成本*

大多数机器学习从业者都经历过半夜惊醒、冷汗直流，想起忘记关闭云端那台昂贵GPU的感觉。运行大规模实验时，这种感觉会加剧，而且大多数公司无法负担在最大规模上训练模型所需的团队和资源。训练一个GPT-3规模的模型可能耗资数百万美元，这不是许多公司手头能轻易拿出的零钱。⁴

*数据集整理*

模型的好坏取决于其训练数据。训练大型模型需要大规模、高质量的数据集。当使用太字节的文本数据时，确保数据集包含高质量文本变得更加困难，甚至预处理也变得具有挑战性。此外，需要确保有办法控制这些语言模型在大规模网络文本语料库上训练时可能习得的性别歧视和种族主义等偏见。另一类考虑涉及训练数据的许可问题以及可能嵌入大型文本数据集中的个人信息。

*模型评估*

模型训练完成后，挑战并未结束。在下游任务上评估模型再次需要时间和资源。此外，即使你确信创建了一个干净的数据集，你也需要探测模型是否存在偏见和有毒内容生成。这些步骤需要时间，并且必须彻底执行，以最小化后续产生不良影响的风险。

*部署*

最后，服务大型语言模型也带来了重大挑战。在[第8章](Chapter 8)中，我们探讨了几种方法，如蒸馏、剪枝和量化，以帮助解决这些问题。然而，如果你从一个数百GB大小的模型开始，这可能还不够。托管服务，如OpenAI API或Hugging Face的加速推理API，旨在帮助那些无法或不愿处理这些部署挑战的公司。

这绝不是一个详尽的列表，但它应该让你了解将语言模型扩展到更大规模时所伴随的考量和挑战类型。虽然这些努力大多集中在少数拥有资源和专业知识来突破边界的机构，但目前有两个社区主导的项目，旨在公开地创建和探索大型语言模型：

## BigScience

这是一个从2021年持续到2022年的为期一年的研究研讨会，专注于大型语言模型。该研讨会旨在促进围绕这些模型的研究问题（能力、局限性、潜在改进、偏见、伦理、环境影响、在通用AI/认知研究格局中的作用）以及围绕为研究目的和研究界创建和共享此类模型和数据集的挑战进行讨论和反思。协作任务包括创建、共享和评估一个大型多语言数据集和一个大型语言模型。为这些协作任务分配了异常庞大的计算预算（在数千个GPU上运行数百万GPU小时）。如果成功，该研讨会未来将再次举行，重点是纳入更新或不同的协作任务集。如果你想加入这项努力，可以在项目网站上找到更多信息。

### EleutherAI

这是一个由志愿者研究人员、工程师和开发者组成的去中心化集体，专注于AI对齐、缩放和开源AI研究。其目标之一是训练并开源一个GPT-3规模的模型，该组织已经发布了一些令人印象深刻的模型，如GPT-Neo和GPT-J，后者是一个60亿参数的模型，目前在零样本性能方面是表现最佳的公开可用Transformer。你可以在EleutherAI的网站上找到更多信息。

既然我们已经探讨了如何跨计算、模型规模和数据集大小来扩展Transformer，现在让我们审视另一个活跃的研究领域：使自注意力机制更高效。

## 请注意！

我们在本书中已经看到，自注意力机制在Transformer架构中扮演着核心角色；毕竟，最初的Transformer论文就名为“Attention Is All You Need”！然而，自注意力机制存在一个关键挑战：由于权重是通过对序列中所有token进行成对比较生成的，当处理长文档或将Transformer应用于语音处理或计算机视觉等领域时，这一层就会成为计算瓶颈。就时间和内存复杂度而言，Transformer架构的自注意力层朴素地按$\mathcal{O}(n^2)$缩放，其中$n$是序列的长度。$^5$

因此，近期关于Transformer的大量研究都集中在如何使自注意力机制更高效上。研究方向大致如图11-4所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_441_0.png)

一种常见的模式是通过引入稀疏性到注意力机制中，或对注意力矩阵应用核函数，来使注意力计算更高效。让我们快速了解一些使自注意力更高效的最流行方法，首先从稀疏性开始。

## 稀疏注意力

减少自注意力层计算量的一种方法是简单地根据某种预定义的模式限制生成的查询-键对的数量。文献中已经探索了许多稀疏模式，但其中大多数可以分解为图11-5所示的少数几种“原子”模式。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_442_0.png)

我们可以将这些模式描述如下：⁷

- **全局注意力**：在序列中定义几个特殊token，允许它们关注所有其他token。
- **带状注意力**：在对角带状区域上计算注意力。
- **扩张注意力**：通过使用带有间隔的扩张窗口跳过一些查询-键对。
- **随机注意力**：为每个查询随机采样几个键来计算注意力分数。
- **块局部注意力**：将序列划分为块，并将注意力限制在这些块内。

在实践中，大多数具有稀疏注意力的Transformer模型使用图11-5所示的原子稀疏模式的混合来生成最终的注意力矩阵。如图11-6所示，像Longformer这样的模型使用了全局注意力和带状注意力的混合，而BigBird则在此基础上增加了随机注意力。在注意力矩阵中引入稀疏性使得这些模型能够处理更长的序列；以Longformer和BigBird为例，其最大序列长度为4,096个token，是BERT的8倍！

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_443_0.png)

(a) Star-Transformer (b) Longformer (c) ETC (d) BigBird

图11-6. 近期Transformer模型的稀疏注意力模式（由Tianyang Lin提供）

> **注意**

也可以通过数据驱动的方式*学习*稀疏模式。这类方法背后的基本思想是将token聚类成块。例如，Reformer使用哈希函数将相似的token聚类在一起。

既然我们已经了解了稀疏性如何降低自注意力的复杂度，让我们看看另一种基于直接改变操作的流行方法。

## 线性化注意力

使自注意力更高效的另一种方法是改变计算注意力分数所涉及的操作顺序。回想一下，为了计算查询和键的自注意力分数，我们需要一个相似度函数，对于Transformer来说，这只是一个简单的点积。然而，对于一般的相似度函数sim ( q i , k j )，我们可以将注意力输出表示为以下方程：

y i = Σ j sim (Q i ,K j ) Σ k sim (Q i ,K k ) V j

线性化注意力机制背后的技巧是将相似度函数表示为一个*核函数*，将操作分解为两部分：

sim ( Q j , K j ) = φ (Q i ) T φ ( K j )

其中φ通常是一个高维特征映射。由于φ ( Q i )独立于*j*和*k*，我们可以将其移到求和符号内，从而将注意力输出写为：

y i = φ(Q i ) T Σ j φ(K j )V j T φ(Q i ) T Σ k φ(K k )

通过首先计算Σ j φ ( K j ) V j T和Σ k φ ( K k )，我们可以有效地线性化自注意力的空间和时间复杂度！两种方法的比较如图11-7所示。实现线性化自注意力的流行模型包括Linear Transformer和Performer。⁸

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_444_0.png)

在本节中，我们已经了解了Transformer架构，特别是注意力机制，如何被扩展以在广泛的任务上实现更好的性能。在下一节中，我们将看看Transformer如何从自然语言处理扩展到其他领域，如音频和计算机视觉。

## 超越文本

使用文本来训练语言模型，结合迁移学习，一直是Transformer语言模型成功的驱动力。一方面，文本资源丰富，能够实现大型模型的自监督训练。另一方面，分类和问答等文本任务很常见，为这些任务开发有效的策略使我们能够解决广泛的现实世界问题。

然而，这种方法存在局限性，包括：

- **人类报告偏差**：文本中事件的频率可能不代表其真实频率。⁹ 一个仅在互联网文本上训练的模型可能对世界有非常扭曲的认识。
- **常识**：常识是人类推理的基本品质，但很少被写下来。因此，在文本上训练的语言模型可能知道许多关于世界的事实，但缺乏基本的常识推理能力。
- **事实**：概率语言模型无法以可靠的方式存储事实，并且可能生成事实错误的文本。同样，这类模型可以检测命名实体，但没有直接的方法来访问关于它们的信息。
- **模态**：语言模型无法连接到其他模态，例如音频或视觉信号或表格数据，而这些模态可能解决上述问题。

因此，如果我们能够解决模态限制，我们可能也能解决其他一些问题。最近，在将Transformer推向新模态，甚至构建多模态模型方面取得了很大进展。在本节中，我们将重点介绍其中的一些进展。

## 视觉

自卷积神经网络（CNN）开启深度学习革命以来，视觉一直是其优势领域。最近，Transformer开始应用于这一领域，并实现了与CNN相当或更好的效率。让我们看几个例子。

### iGPT

受GPT系列模型在文本上成功的启发，iGPT（图像GPT的简称）将相同的方法应用于图像。¹⁰ 通过将图像视为像素序列，iGPT使用GPT架构和自回归预训练目标来预测下一个像素值。在大型图像数据集上进行预训练使iGPT能够“自动补全”部分图像，如图11-8所示。当在模型上添加分类头时，它在分类任务上也取得了优异的结果。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_446_0.png)

### ViT

我们看到iGPT紧密遵循GPT风格的架构和预训练流程。Vision Transformer (ViT)¹¹是针对视觉的Transformer的BERT风格变体，如图11-9所示。首先，图像被分割成更小的块，每个块通过线性投影进行嵌入。结果与BERT中的token嵌入非常相似，接下来的处理几乎相同。块嵌入与位置嵌入相结合，然后输入到一个普通的Transformer编码器中。在预训练期间，一些块被遮盖或扭曲，目标是预测被遮盖块的平均颜色。

## Vision Transformer (ViT)

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_447_0.png)

图 11-9. ViT 架构（由 Alexey Dosovitskiy 等人提供）

尽管这种方法在标准 ImageNet 数据集上预训练时并未产生更好的结果，但它在更大规模数据集上的扩展性显著优于 CNN。

ViT 已集成在 🤗 Transformers 中，其使用方式与我们在本书中使用的 NLP 流水线非常相似。让我们从加载一张相当著名的狗的图片开始：

```python
from PIL import Image
import matplotlib.pyplot as plt

image = Image.open("images/doge.jpg")
plt.imshow(image)
plt.axis("off")
plt.show()
```

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_448_0.png)

要加载 ViT 模型，我们只需指定图像分类流水线，然后输入图像以提取预测的类别：

```python
import pandas as pd
from transformers import pipeline

image_classifier = pipeline("image-classification")
preds = image_classifier(image)
preds_df = pd.DataFrame(preds)
preds_df
```

| | score | label |
|---|---|---|
| 0 | 0.643599 | Eskimo dog, husky |
| 1 | 0.207407 | Siberian husky |
| 2 | 0.060160 | dingo, warrigal, warragal, Canis dingo |
| 3 | 0.035359 | Norwegian elkhound, elkhound |
| 4 | 0.012927 | malamute, malemute, Alaskan malamute |

很好，预测的类别似乎与图像相符！

图像模型的一个自然扩展是视频模型。除了空间维度，视频还具有时间维度。这使得任务更具挑战性，因为数据量变得更大，并且需要处理额外的维度。像 TimeSformer 这样的模型引入了空间和时间注意力机制来同时考虑两者。12 未来，此类模型可以帮助构建用于各种任务的工具，例如视频序列的分类或标注。

## 表格

许多数据，例如公司内部的客户数据，存储在结构化数据库中，而不是原始文本。我们在第 7 章看到，使用问答模型，我们可以用自然语言文本查询文本。如果我们能对表格做同样的事情，岂不是很好？如图 11-10 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_449_0.png)

TAPAS（Table Parser 的缩写）<sup>13</sup> 来救场了！该模型将 Transformer 架构应用于表格，通过将表格信息与查询相结合，如图 11-11 所示。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_449_1.png)

让我们看一个 TAPAS 在实践中如何工作的例子。我们创建了本书目录的一个虚构版本。它包含章节号、章节名称以及章节的起始和结束页码：

```python
book_data = [
    {"chapter": 0, "name": "Introduction", "start_page": 1, "end_page": 11},
    {"chapter": 1, "name": "Text classification", "start_page": 12,
     "end_page": 48},
    {"chapter": 2, "name": "Named Entity Recognition", "start_page": 49,
     "end_page": 73},
    {"chapter": 3, "name": "Question Answering", "start_page": 74,
     "end_page": 120},
    {"chapter": 4, "name": "Summarization", "start_page": 121,
     "end_page": 140},
    {"chapter": 5, "name": "Conclusion", "start_page": 141,
     "end_page": 144}
]
```

我们还可以使用现有字段轻松添加每章的页数。为了与 TAPAS 模型良好配合，我们需要确保所有列都是 str 类型：

```python
table = pd.DataFrame(book_data)
table['number_of_pages'] = table['end_page']-table['start_page']
table = table.astype(str)
table
```

| chapter | name | start_page | end_page | number_of_pages |
|---|---|---|---|---|
| 0 | Introduction | 1 | 11 | 10 |
| 1 | Text classification | 12 | 48 | 36 |
| 2 | Named Entity Recognition | 49 | 73 | 24 |
| 3 | Question Answering | 74 | 120 | 46 |
| 4 | Summarization | 121 | 140 | 19 |
| 5 | Conclusion | 141 | 144 | 3 |

现在你应该知道流程了。我们首先加载表格问答流水线：

```python
table_qa = pipeline("table-question-answering")
```

然后传递一些查询来提取答案：

```python
table_qa = pipeline("table-question-answering")
queries = ["What's the topic in chapter 4?",
           "What is the total number of pages?",
           "On which page does the chapter about question-answering start?",
           "How many chapters have more than 20 pages?"]
preds = table_qa(table, queries)
```

这些预测将表格操作类型存储在聚合器字段中，以及答案。让我们看看 TAPAS 在我们的问题上表现如何：

```python
for query, pred in zip(queries, preds):
    print(query)
    if pred["aggregator"] == "NONE":
        print("Predicted answer: " + pred["answer"])
    else:
        print("Predicted answer: " + pred["answer"])
    print('='*50)
```

What's the topic in chapter 4?
Predicted answer: Summarization
==================================================
What is the total number of pages?
Predicted answer: SUM > 10, 36, 24, 46, 19, 3
==================================================
On which page does the chapter about question-answering start?
Predicted answer: AVERAGE > 74
==================================================
How many chapters have more than 20 pages?
Predicted answer: COUNT > 1, 2, 3
==================================================

对于第一个问题，模型预测了一个单元格，没有聚合。如果我们查看表格，会发现答案实际上是正确的。在下一个例子中，模型预测了所有包含页数的单元格，并结合了求和聚合器，这再次是计算总页数的正确方式。第三个问题的答案也是正确的；在这种情况下平均聚合并非必要，但并无影响。最后，我们有一个稍微复杂一点的问题。要确定有多少章节超过 20 页，我们首先需要找出哪些章节满足该条件，然后进行计数。看来 TAPAS 再次答对了，正确地确定了第 1、2 和 3 章超过 20 页，并为这些单元格添加了计数聚合器。

我们提出的问题类型也可以用一些简单的 Pandas 命令来解决；然而，能够用自然语言而不是 Python 代码提问的能力，使得更广泛的受众可以查询数据以回答特定问题。想象一下，这些工具掌握在业务分析师或经理手中，他们能够验证自己关于数据的假设！

## 多模态 Transformer

到目前为止，我们已经探讨了将 Transformer 扩展到单一新模态。TAPAS 可以说是多模态的，因为它结合了文本和表格，但表格也被视为文本。在本节中，我们研究同时结合两种模态的 Transformer：音频加文本，以及视觉加文本。

## 语音转文本

尽管能够使用文本与计算机交互是一个巨大的进步，但使用口语对我们来说是一种更自然的交流方式。你可以在行业中看到这种趋势，Siri 和 Alexa 等应用程序正在兴起并变得越来越有用。此外，对于很大一部分人群来说，读写比说话更具挑战性。因此，能够处理和理解音频不仅方便，还可以帮助许多人获取更多信息。该领域的一个常见任务是*自动语音识别*（ASR），它将口语转换为文本，并使 Siri 等语音技术能够回答诸如“今天天气怎么样？”之类的问题。

wav2vec 2.0 系列模型是 ASR 领域最新的发展之一：它们结合了 Transformer 层和 CNN，如图 11-12 所示。14 通过在预训练期间利用无标签数据，这些模型仅使用几分钟的有标签数据就能取得有竞争力的结果。

![](img/7f4c40a1d1a0ba320c6cf7cabf89f13a_453_0.png)

wav2vec 2.0 模型已集成在 🤗 Transformers 中，你不会惊讶地发现加载和使用它们遵循我们在本书中看到的熟悉步骤。让我们加载一个在 960 小时语音音频上训练的预训练模型：

```python
asr = pipeline("automatic-speech-recognition")
```

要将此模型应用于一些音频文件，我们将使用 SUPERB 数据集的 ASR 子集，该模型正是在此数据集上预训练的。由于数据集相当大，为了演示目的，我们只加载一个示例：

```python
from datasets import load_dataset

ds = load_dataset("superb", "asr", split="validation[:1]")
print(ds[0])
```

## 视觉与文本

视觉与文本是另一对自然的模态组合，因为我们经常使用语言来交流和推理图像与视频的内容。除了视觉Transformer之外，在结合视觉和文本信息的方向上也取得了一些进展。在本节中，我们将探讨四个结合视觉和文本的模型示例：VisualQA、LayoutLM、DALL·E 和 CLIP。

## VQA

在第7章中，我们探讨了如何使用Transformer模型来提取基于文本问题的答案。这可以临时从文本中提取信息，也可以离线进行，即使用问答模型从一组文档中提取结构化信息。已有若干努力将这种方法扩展到视觉领域，例如VQA数据集，如图11-14所示。

像LXMERT和VisualBERT这样的模型使用ResNets等视觉模型从图片中提取特征，然后使用Transformer编码器将这些特征与自然问题结合，并预测答案。¹⁷

## LayoutLM

分析扫描的商业文档（如收据、发票或报告）是另一个领域，其中提取视觉和布局信息可以成为识别感兴趣文本字段的有用方式。目前，LayoutLM系列模型是该领域的最先进方法。它们使用增强的Transformer架构，接收三种模态作为输入：文本、图像和布局。因此，如图11-15所示，每种模态都有相关的嵌入层、一个空间感知的自注意力机制，以及图像和文本/图像预训练目标的混合，以对齐不同的模态。通过在数百万扫描文档上进行预训练，LayoutLM模型能够以类似于BERT在NLP中的方式迁移到各种下游任务。

## DALL·E

一个结合视觉和文本用于*生成*任务的模型是DALL·E。¹⁸ 它使用GPT架构和自回归建模从文本生成图像。受iGPT启发，它将单词和像素视为一个token序列，因此能够从文本提示继续生成图像，如图11-16所示。

## CLIP

最后，让我们看看CLIP，¹⁹ 它也结合了文本和视觉，但设计用于监督任务。其创建者构建了一个包含4亿图像/标题对的数据集，并使用对比学习来预训练模型。CLIP架构由一个文本编码器和一个图像编码器（都是Transformer）组成，它们为标题和图像创建嵌入。采样一批带有标题的图像，对比目标是最大化对应对的嵌入相似性（通过点积衡量），同时最小化其余对的相似性，如图11-17所示。

为了将预训练模型用于分类，可能的类别使用文本编码器进行嵌入，类似于我们使用零样本流水线的方式。然后，将所有类别的嵌入与我们想要分类的图像嵌入进行比较，并选择相似性最高的类别。

### 1. 对比预训练

### 2. 从标签文本创建数据集分类器

### 3. 用于零样本预测

CLIP的零样本图像分类性能非常出色，与完全监督训练的视觉模型具有竞争力，同时在新类别方面更加灵活。CLIP也完全集成在🤗 Transformers中，因此我们可以尝试一下。对于图像到文本任务，我们实例化一个*处理器*，它由一个*特征提取器*和一个分词器组成。特征提取器的作用是将图像转换为适合模型的形式，而分词器负责将模型的预测解码为文本：

```python
from transformers import CLIPProcessor, CLIPModel

clip_ckpt = "openai/clip-vit-base-patch32"
model = CLIPModel.from_pretrained(clip_ckpt)
processor = CLIPProcessor.from_pretrained(clip_ckpt)
```

然后我们需要一张合适的图片来尝试。还有什么比擎天柱的照片更合适的呢？

```python
image = Image.open("images/optimusprime.jpg")
plt.imshow(image)
plt.axis("off")
plt.show()
```

接下来，我们设置要与图像进行比较的文本，并将其传递给模型：

```python
import torch

texts = ["a photo of a transformer", "a photo of a robot", "a photo of agi"]
inputs = processor(text=texts, images=image, return_tensors="pt", padding=True)
with torch.no_grad():
    outputs = model(**inputs)
logits_per_image = outputs.logits_per_image
probs = logits_per_image.softmax(dim=1)
probs
```

```
tensor([[0.9557, 0.0413, 0.0031]])
```

嗯，它几乎给出了正确答案（当然是AGI的照片）。玩笑归玩笑，CLIP通过允许我们通过文本定义类别，而不是将类别硬编码在模型架构中，使得图像分类非常灵活。这结束了我们对多模态Transformer模型的探索，但我们希望这激发了你的兴趣。

## 下一步去哪里？

好了，旅程到此结束；感谢你加入我们穿越Transformer领域的旅程！在整本书中，我们探讨了Transformer如何处理广泛的任务并取得最先进的结果。在本章中，我们看到了当前一代模型如何通过扩展被推向极限，以及它们如何扩展到新的领域和模态。

如果你想巩固你在本书中学到的概念和技能，这里有一些后续建议：

- *加入Hugging Face社区活动*

Hugging Face举办专注于改进生态系统中库的短期冲刺活动，这些活动是结识社区和体验开源软件开发的好方法。迄今为止，已经有关于向🤗 Datasets添加600多个数据集、微调300多种不同语言的ASR模型，以及在JAX/Flax中实现数百个项目的冲刺活动。

- *构建你自己的项目*

测试你在机器学习中知识的一个非常有效的方法是构建一个项目来解决你感兴趣的问题。你可以重新实现一篇Transformer论文，或者将Transformer应用于一个新领域。

- *向🤗 Transformers贡献模型*

如果你在寻找更高级的内容，那么向🤗 Transformers贡献一个新发布的架构是深入了解该库内部机制的好方法。🤗 Transformers文档中有一个详细的指南帮助你入门。

- *撰写你所学内容的博客*

将你所学的知识教授给他人是你自身知识的一个有力检验，从某种意义上说，这也是我们撰写本书的主要动力之一！有一些很好的工具可以帮助你开始技术博客写作；我们推荐*fastpages*，因为你可以轻松地使用Jupyter笔记本完成所有事情。

1 J. Kaplan et al., "Scaling Laws for Neural Language Models", (2020).

2 数据集大小以token数量衡量，而模型大小不包括嵌入层的参数。

3 T. Henighan et al., "Scaling Laws for Autoregressive Generative Modeling", (2020).

4 然而，最近提出了一个分布式深度学习框架，使较小的团队能够汇集他们的计算资源并以协作方式预训练模型。参见 M. Diskin et al., "Distributed Deep Learning in Open Collaborations", (2021).

尽管标准自注意力实现具有 O(n²) 的时间和内存复杂度，但谷歌研究人员最近的一篇论文表明，通过简单地重新排列操作，可以将内存复杂度降低到 O(log n)。

Yi Tay 等人，《Efficient Transformers: A Survey》，(2020)。

T. Lin 等人，《A Survey of Transformers》，(2021)。

A. Katharopoulos 等人，《Transformers Are RNNs: Fast Autoregressive Transformers with Linear Attention》，(2020)；K. Choromanski 等人，《Rethinking Attention with Performers》，(2020)。

J. Gordon 和 B. Van Durme，《Reporting Bias and Knowledge Extraction》，(2013)。

M. Chen 等人，《Generative Pretraining from Pixels》，*Proceedings of the 37th International Conference on Machine Learning* 119 (2020):1691–1703, https://proceedings.mlr.press/v119/chen20s.html。

A. Dosovitskiy 等人，《An Image Is Worth 16x16 Words: Transformers for Image Recognition at Scale》，(2020)。

G. Bertasius, H. Wang, 和 L. Torresani，《Is Space-Time Attention All You Need for Video Understanding?》，(2021)。

J. Herzig 等人，《TAPAS: Weakly Supervised Table Parsing via Pre-Training》，(2020)。

A. Baevski 等人，《wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations》，(2020)。

A. Baevski 等人，《Unsupervised Speech Recognition》，(2021)。

Y. Goyal 等人，《Making the V in VQA Matter: Elevating the Role of Image Understanding in Visual Question Answering》，(2016)。

H. Tan 和 M. Bansal，《LXMERT: Learning Cross-Modality Encoder Representations from Transformers》，(2019)；L.H. Li 等人，《VisualBERT: A Simple and Performant Baseline for Vision and Language》，(2019)。

A. Ramesh 等人，《Zero-Shot Text-to-Image Generation》，(2021)。

A. Radford 等人，《Learning Transferable Visual Models from Natural Language Supervision》，(2021)。

# 索引

## A

绝对位置表示，[位置嵌入](Positional Embeddings)

抽象式问答，[超越抽取式问答](Going Beyond Extractive QA)

抽象式摘要，[CNN/DailyMail 数据集](The CNN/DailyMail Dataset)

### Accelerate 库

- 关于，[Hugging Face Accelerate](Hugging Face Accelerate)
- 作为 Hugging Face 生态系统的一部分，[Hugging Face 生态系统](The Hugging Face Ecosystem)
- 对训练循环的更改，[定义训练循环](Defining the Training Loop)
- 与 Trainer 的比较，[定义训练循环](Defining the Training Loop)
- 基础设施配置，[训练运行](The Training Run)
- 启动训练任务，[训练运行](The Training Run)

### Accelerator

- is_main_process，[定义训练循环](Defining the Training Loop)
- prepare()，[定义训练循环](Defining the Training Loop)
- process_index，[定义训练循环](Defining the Training Loop)

准确率指标，[定义性能指标](Defining the performance metrics)，[结论](Conclusion)，[创建性能基准](Creating a Performance Benchmark)

ADAPET 方法，[使用提示的上下文学习和少样本学习](In-Context and Few-Shot Learning with Prompts)

AI Dungeon，[文本生成](Text Generation)

ALBERT 模型，编码器分支，跨度分类

Amazon ASIN，初始化检索器

Ameisen, Emmanuel，创建性能基准

分析，预训练运行，结果与分析-结果与分析

Apache Arrow，初识 Hugging Face Datasets，内存映射

argmax，加载自定义模型，贪心搜索解码，为问答分词文本，为问答分词文本，使用 ONNX 和 ONNX Runtime 优化推理

ASR（自动语音识别），语音转文本

### 注意力

- 块局部，稀疏注意力
- 因果，Transformer 架构
- 膨胀，稀疏注意力
- 编码器-解码器，解码器
- 全局，稀疏注意力
- 线性化，线性化注意力
- 掩码多头自注意力，解码器
- 多头，多头注意力
- 缩放点积，缩放点积注意力
- 自注意力，注意力机制，请注意！
- 稀疏，稀疏注意力

"Attention Is All You Need"，前言

注意力头，多头注意力

注意力机制，注意力机制

注意力分数，缩放点积注意力

注意力权重，自注意力

自动类，使用预训练模型

### AutoConfig

- 定义，缩放点积注意力
- from_pretrained()，选择良好的学生初始化
- 覆盖默认值，加载自定义模型，选择良好的学生初始化，初始化模型

### AutoModel

- 关于，使用预训练模型
- from_pretrained()，使用预训练模型
- output_attentions，多头注意力
- TensorFlow 类，使用预训练模型

### AutoModelForCausalLM

- from_config()，初始化模型
- from_pretrained()，贪心搜索解码，初始化模型
- gradient_checkpointing，定义训练循环

AutoModelForMaskedLM，微调语言模型

AutoModelForQuestionAnswering，为问答分词文本

AutoModelForSeq2SeqLM，在 CNN/DailyMail 数据集上评估 PEGASUS

### AutoModelForSequenceClassification

- 关于，加载预训练模型
- from_pretrained()，加载预训练模型
- TensorFlow 类，训练模型

自回归注意力，Transformer 架构

自回归语言模型，生成连贯文本的挑战

### AutoTokenizer

- add_special_tokens，构建分词器
- as_target_tokenizer()，微调 PEGASUS
- backend_tokenizer.normalizer，Python 分词器
- backend_tokenizer.pre_tokenizer，Python 分词器
- convert_ids_to_tokens()，微调语言模型
- convert_tokens_to_string()，子词分词
- decode()，为命名实体识别分词文本，贪心搜索解码，为问答分词文本
- from_pretrained()，子词分词
- 从缓存加载，子词分词
- padding，为整个数据集分词，微调 PEGASUS
- push_to_hub()，在 Hub 上保存自定义分词器
- return_special_tokens_mask，微调语言模型
- return_tensors，在 CNN/DailyMail 数据集上评估 PEGASUS
- truncation，为整个数据集分词
- vocab_size，子词分词

## B

回译，数据增强

balanced_split() 函数，创建训练集

BALD（基于分歧的贝叶斯主动学习），不确定性感知自训练

带状注意力，稀疏注意力

BART 模型，编码器-解码器分支，BART

基线摘要，摘要基线

束搜索解码，束搜索解码-束搜索解码

束，束搜索解码

BERT 模型，你好 Transformers，NLP 中的迁移学习，编码器分支，意图检测案例研究，用于微调的知识蒸馏，用于预训练的知识蒸馏，选择良好的学生初始化，使用 ONNX 和 ONNX Runtime 优化推理，实现朴素贝叶斯基线，处理无标签数据

BertViz 库，缩放点积注意力

偏差，Transformer 的主要挑战，构建大规模语料库的挑战

双向注意力，Transformer 架构

BigBird 模型，编码器-解码器分支，稀疏注意力

BigQuery，使用 Google BigQuery 创建数据集

BigScience，扩展的挑战

BLEU 分数，BLEU-BLEU

（神经网络的）主体，主体与头部

玻尔兹曼分布，采样方法

BookCorpus 数据集，NLP 中的迁移学习，编码器分支，构建大规模语料库的挑战

BPE（字节对编码），分词器流水线，分词器模型，Python 分词器

字节级，Python 分词器

## C

C4 数据集，编码器-解码器分支，构建大规模语料库的挑战，构建分词器

CamemBERT 分词器，构建分词器

因果注意力，Transformer 架构

因果语言建模，生成连贯文本的挑战，因果语言建模

CCMatrix 语料库，使用嵌入作为查找表

字符分词，字符分词

Chaudhary, Amit，数据增强

类别分布，查看类别分布

分类头，添加分类头

分类器，微调，训练模型，微调分类器

### ClassLabel

- 关于，初识 Hugging Face Datasets
- int2str()，从数据集到数据框，数据集
- names，加载自定义模型

## D

- DALL-E 模型，DALL·E
- 数据
    - 数据增强，数据增强
    - 数据可用性，作为 Transformer 的挑战之一，Transformer 的主要挑战
    - 数据领域，数据集
    - 数据格式转换，从数据集到数据帧
- 数据整理器，对整个数据集进行分词，微调 XLM-RoBERTa，微调 PEGASUS，微调语言模型
- 数据并行，定义训练循环
- 数据帧，由数据集对象转换而来，从数据集到数据帧，错误分析，创建训练集
- 数据加载器，实现，实现数据加载器-实现数据加载器
- 数据集（对象）
    - 更改输出格式，从数据集到数据帧，从文本到词元，提取最后的隐藏状态
    - 创建 FAISS 索引，使用嵌入作为查找表
    - 由数据帧转换而来，从数据集到数据帧，错误分析，创建训练集
    - 特征，初识 Hugging Face 数据集
    - flatten()，数据集
    - 使用 map() 函数处理数据，对整个数据集进行分词，错误分析，为 NER 对文本进行分词-为 NER 对文本进行分词
    - select()，数据集
    - shuffle()，数据集
- 数据集卡片，[Hugging Face Hub](https://huggingface.co/docs/datasets/index)，[将数据集添加到 Hugging Face Hub](https://huggingface.co/docs/datasets/add_dataset)
- 数据集
    - 添加到 Hugging Face Hub，[将数据集添加到 Hugging Face Hub](https://huggingface.co/docs/datasets/add_dataset)
    - add_faiss_index() 函数，[使用嵌入作为查找表](https://huggingface.co/docs/datasets/faiss)
    - add_faiss_index_from_external_arrays() 函数，[使用嵌入作为查找表](https://huggingface.co/docs/datasets/faiss)
    - BookCorpus，[NLP 中的迁移学习](https://huggingface.co/docs/datasets/transfer_learning)，[编码器分支](https://huggingface.co/docs/datasets/encoder)，[构建大规模语料库的挑战](https://huggingface.co/docs/datasets/large_scale)
    - 构建自定义代码，[构建自定义代码数据集-使用 Google BigQuery 创建数据集](https://huggingface.co/docs/datasets/custom_dataset)
    - C4，[编码器-解码器分支](https://huggingface.co/docs/datasets/encoder_decoder)，[构建大规模语料库的挑战](https://huggingface.co/docs/datasets/large_scale)，[构建分词器](https://huggingface.co/docs/datasets/tokenizer)
    - CLINC150，[创建性能基准](https://huggingface.co/docs/datasets/benchmark)
    - CNN/DailyMail，[CNN/DailyMail 数据集](https://huggingface.co/docs/datasets/cnn_dailymail)，[在 CNN/DailyMail 数据集上评估 PEGASUS](https://huggingface.co/docs/datasets/pegasus)
    - CodeParrot，[从头训练 Transformer](https://huggingface.co/docs/datasets/training)，[训练运行](https://huggingface.co/docs/datasets/training_run)，[结果与分析](https://huggingface.co/docs/datasets/results)
    - CodeSearchNet，[构建自定义代码数据集](https://huggingface.co/docs/datasets/custom_dataset)
    - CommonCrawl，[编码器分支](https://huggingface.co/docs/datasets/encoder)
    - CoNLL，[多语言 Transformer](https://huggingface.co/docs/datasets/multilingual)
    - 使用 Google BigQuery 创建，[使用 Google BigQuery 创建数据集](https://huggingface.co/docs/datasets/bigquery)
    - CSV，[初识 Hugging Face 数据集](https://huggingface.co/docs/datasets/first_look)
    - CUAD，数据集
    - 数据整理，作为扩展的挑战，扩展的挑战
    - 自定义，初识 Hugging Face 数据集
    - Emotion，初识 Hugging Face 数据集
    - 用于构建基于评论的问答系统，数据集-数据集
    - 用于多语言命名实体识别，数据集-数据集
    - GitHub，获取数据-准备数据
    - GLUE，初识 Hugging Face 数据集
    - ImageNet，NLP 中的迁移学习
    - JSON，初识 Hugging Face 数据集
    - 大型，大型数据集及其获取途径-将数据集添加到 Hugging Face Hub
    - 以各种格式加载，初识 Hugging Face 数据集
    - MNLI，使用无标签数据
    - NQ，数据集
    - OSCAR，构建分词器
    - PAN-X，数据集
    - 数据集的特殊性，错误分析
    - SAMSum，训练摘要模型
    - SQUAD，初识 Hugging Face 数据集，数据集
    - SubjQA，数据集-数据集
    - SUPERB，语音转文本
    - SuperGLUE，编码器分支，编码器-解码器分支
    - 文本，初识 Hugging Face 数据集
    - 对整个数据集进行分词，对整个数据集进行分词
    - VQA，VQA
    - WikiANN，数据集
    - Wikipedia，编码器分支
    - XTREME，数据集
- Datasets 库
    - 关于，Hugging Face 数据集
    - 作为 Hugging Face 生态系统的一部分，Hugging Face Hub
    - 检查所有数据集配置，数据集
    - 检查元数据，初识 Hugging Face 数据集
    - 列出 Hub 上的数据集，初识 Hugging Face 数据集
    - 从 Hub 加载数据集，初识 Hugging Face 数据集
    - 加载本地数据集，初识 Hugging Face 数据集
    - 从 Hub 加载指标，BLEU，ROUGE，创建性能基准
    - 加载远程数据集，初识 Hugging Face 数据集
- Davison, Joe，使用无标签数据
- DDP（数据分布式并行），定义训练循环
- DeBERTa 模型，编码器分支
- 解码器，Transformer 架构，解码器

- str2int()，创建性能基准
- CLINC150 数据集，创建性能基准
- CLIP 模型，CLIP
- 封闭域问答，数据集
- [CLS] 词元
    - 关于，子词分词
    - 从分词器中排除，缩放点积注意力
    - 在问答中的作用，处理长段落
    - 在文本分类中的作用，训练文本分类器
    - 特殊词元 ID，对整个数据集进行分词
- CNN（卷积神经网络），视觉
- CNN/DailyMail 数据集，CNN/DailyMail 数据集，在 CNN/DailyMail 数据集上评估 PEGASUS
- CodeParrot 模型，从头训练 Transformer，训练运行，结果与分析
- CodeSearchNet 数据集，构建自定义代码数据集
- Colab 笔记本，软件和硬件要求，结论
- Common Crawl 语料库，编码器分支，多语言 Transformer
- 常识局限性，文本与，超越文本
- 社区问答，问答
- compile() 方法，创建知识蒸馏训练器
- compute() 函数，BLEU
- compute_accuracy() 方法，创建性能基准，使用 ONNX 和 ONNX Runtime 优化推理
- compute_loss() 方法，创建知识蒸馏训练器
- compute_metrics() 函数，定义性能指标，错误分析，选择良好的学生初始化
- compute_size() 函数，创建性能基准，使用 ONNX 和 ONNX Runtime 优化推理
- concatenate_datasets() 函数，同时在多种语言上微调
- 条件文本生成，生成连贯文本的挑战
- CoNLL 数据集，多语言 Transformer
- 常量折叠，使用 ONNX 和 ONNX Runtime 优化推理
- 上下文，问答
- 上下文管理器，微调 PEGASUS
- 上下文大小，我们的推文有多长？，子词分词，编码器-解码器分支，训练分词器
- 上下文化嵌入，自注意力
- convert_graph_to_onnx.convert() 函数，使用 ONNX 和 ONNX Runtime 优化推理
- convert_ids_to_tokens() 方法，子词分词
- convert_tokens_to_string() 方法，子词分词
- 语料库，NLP 中的迁移学习，编码器分支，多语言 Transformer，使用嵌入作为查找表，构建大规模语料库的挑战-构建大规模语料库的挑战，构建分词器
- 成本，作为扩展的挑战，扩展的挑战
- 覆盖率指标，衡量分词器性能
- 交叉熵损失，为 NER 对文本进行分词，用于微调的知识蒸馏，无监督数据增强，缩放定律
- 跨语言迁移
    - 关于，跨语言迁移
    - 同时微调多种语言，同时在多种语言上微调-同时在多种语言上微调
    - 零样本迁移，零样本迁移何时有意义？
- CSV 数据集，初识 Hugging Face 数据集
- CTRL 模型，解码器分支
- CUAD 数据集，数据集
- 自定义数据集，初识 Hugging Face 数据集
- 自定义模型，为词元分类创建自定义模型-加载自定义模型，加载自定义模型
- 截断，Top-k 和核采样

### 解码器分支
解码器分支

### 解码器层
Transformer 架构

### 仅解码器模型
Transformer 架构

### 解码
- 束搜索解码，束搜索解码-束搜索解码
- 贪心搜索，贪心搜索解码-贪心搜索解码

### 解码方法
生成连贯文本的挑战，哪种解码方法最佳？

### 深度神经网络
深度神经网络中的稀疏性

### deepset
致谢，使用 Haystack 构建问答管道，初始化阅读器

### 部署
作为扩展的挑战，扩展的挑战

### 对话（会话）
摘要，训练摘要模型

### 对话摘要
生成，生成对话摘要

### 膨胀注意力
稀疏注意力

### 判别器
编码器分支

### DistilBERT 模型
文本分类，我们的推文有多长？，子词分词，训练文本分类器，编码器分支

### 文档长度
作为 Transformer 的挑战，Transformer 的主要挑战

### 文档存储
- 与 Haystack 检索器的兼容性，使用 Haystack 构建问答管道
- 定义，使用 Haystack 构建问答管道
- 使用 Elasticsearch 初始化，初始化文档存储
- 加载文档，初始化检索器
- 加载标签，评估检索器

### 领域
- 适应，NLP 中的迁移学习，领域适应-领域适应，利用未标记数据
- 数据的，数据集

### 领域适应
NLP 中的迁移学习，领域适应-领域适应，利用未标记数据

### 点积
缩放点积注意力-缩放点积注意力，解码器，线性化注意力，CLIP

### 下采样
数据集，零样本迁移何时有意义？

### DPR（密集段落检索）
密集段落检索

### 动态量化
使用量化使模型更快

## E

### 效率
使 Transformer 在生产中高效-移动剪枝
- 关于，使 Transformer 在生产中高效
- 量化模型基准测试，基准测试我们的量化模型
- 创建性能基准，创建性能基准-创建性能基准
- 意图检测，意图检测案例研究
- 知识蒸馏，通过知识蒸馏使模型更小-基准测试我们的蒸馏模型
- 使用 ONNX/ONNX Runtime 优化推理，使用 ONNX 和 ONNX Runtime 优化推理-使用 ONNX 和 ONNX Runtime 优化推理
- 量化，使用量化使模型更快-使用量化使模型更快
- 权重剪枝，使用权重剪枝使模型更稀疏-移动剪枝

### Elasticsearch
初始化文档存储，初始化检索器

### ElasticsearchRetriever.eval() 方法
评估检索器

### ELECTRA 模型
编码器分支

### EleutherAI
解码器分支，扩展的挑战

### ELMO 模型
NLP 中的迁移学习，自注意力

### EM（精确匹配）分数
评估阅读器

### 嵌入
- 上下文化的，自注意力
- 密集的，缩放点积注意力
- distilBERT，训练文本分类器
- 位置的，位置嵌入
- 词元的，Transformer 架构，Transformer 架构
- 用作查找表，使用嵌入作为查找表-使用嵌入作为查找表
- 词的，前言，NLP 中的迁移学习

### Emotion 数据集
初识 Hugging Face 数据集

### 编码器
- 关于，编码器
- 添加分类头，添加分类头
- 添加层归一化，添加层归一化
- 定义，Transformer 架构
- 前馈层，前馈层
- 位置嵌入，位置嵌入
- 自注意力，自注意力-多头注意力

### 编码器分支
编码器分支-编码器分支

### 编码器层
Transformer 架构

### 编码器-解码器注意力
解码器

### 编码器-解码器分支
编码器-解码器分支

### 编码器-解码器模型
编码器-解码器框架，Transformer 架构

### 仅编码器模型
Transformer 架构

### 端到端
训练文本分类器，微调 Transformer，处理长段落，整合所有内容，评估检索器，超越抽取式问答

### 英文维基百科数据集
编码器分支

### EOS（序列结束）词元
Transformer 架构

### 错误分析
错误分析-错误分析，错误分析-错误分析

### 指数
使用量化使模型更快

### 提取
- 从文本中提取答案，从文本中提取答案-处理长段落
- 最后隐藏状态，提取最后隐藏状态

### 抽取式问答
问答，问答

### 抽取式摘要
CNN/DailyMail 数据集

## F

### F.log_softmax() 函数
创建知识蒸馏训练器

### F1 分数
训练模型，性能度量，同时在多种语言上微调，BLEU，评估阅读器，实现朴素基线，微调普通 Transformer

### 事实局限性
文本与，超越文本

### FAISS
- 文档存储，初始化文档存储，密集段落检索
- 使用 FAISS 进行高效相似性搜索，使用嵌入作为查找表
- 索引，添加到数据集对象，使用嵌入作为查找表
- 库，密集段落检索，使用嵌入作为查找表

### 家谱
Transformer 的，认识 Transformer

### FARM 库
- 用于问答的阅读器，初始化阅读器
- 使用 FARM 训练模型，领域适应-领域适应

### FARMReader
- 关于，初始化阅读器
- 与 pipeline() 函数的比较，初始化阅读器
- 使用 FARMReader 加载模型，初始化阅读器
- predict_on_texts()，初始化阅读器
- train()，领域适应，领域适应

### Fast Forward QA 系列
结论

### fastdoc 库
致谢

### fastpages
接下来去哪里？

### 特征提取器
作为特征提取器的 Transformer-训练简单分类器，CLIP

### 特征矩阵
创建，创建特征矩阵

### 前馈层
前馈层

### 少样本学习
使用提示的上下文和少样本学习

### FF NNs（前馈神经网络）
注意力机制

### 过滤噪声
使用 Google BigQuery 创建数据集

### 微调
- 作为 ULMFiT 过程的一步，NLP 中的迁移学习
- 分类器，训练模型，微调分类器
- 用于微调的知识蒸馏，用于微调的知识蒸馏
- 语言模型，微调语言模型-微调语言模型

## G

- 多语言同时处理，多语言同时微调
- PEGASUS，微调 PEGASUS
- transformers，微调 Transformers-保存和共享模型
- 原生 transformers，微调原生 Transformer
- 使用 Keras，训练模型
- XLM-RoBERTa，微调 XLM-RoBERTa-错误分析

fit() 方法，训练模型

定点数，通过量化使模型更快

flatten() 方法，数据集

浮点数，通过量化使模型更快

forward() 函数，为标记分类创建自定义模型

框架，互操作性，使用预训练模型

from_config() 方法，初始化模型

from_pandas() 方法，创建训练集

from_pretrained() 方法，子词标记化，使用预训练模型，加载自定义模型，选择良好的学生初始化，初始化模型

融合操作，使用 ONNX 和 ONNX Runtime 优化推理

generate() 函数，贪心搜索解码，束搜索解码，采样方法，Top-k 和核采样，在 CNN/DailyMail 数据集上评估 PEGASUS

生成式问答，超越抽取式问答

生成任务，DALL·E

Geron, Aurelien，本书适合谁？

getsizeof() 函数，通过量化使模型更快

get_all_labels_aggregated() 方法，评估检索器

get_dataset_config_names() 函数，数据集

get_dummies() 函数，字符标记化

get_nearest_examples() 函数，使用嵌入作为查找表

get_nearest_examples_batch() 函数，使用嵌入作为查找表

get_preds() 函数，处理无标签数据

GitHub

- 构建问题标签器，构建 GitHub 问题标签器-创建训练切片
- 许可证 API，构建自定义代码数据集
- 仓库，获取数据，从头训练 Transformer
- 网站，处理少量或无标签数据

GitHub Copilot，从头训练 Transformer，构建自定义代码数据集

GitHub REST API，获取数据，构建自定义代码数据集

全局注意力，稀疏注意力

GLUE 数据集，初识 Hugging Face Datasets，编码器分支

Google Colaboratory (Colab)，软件和硬件要求，结论

Google 搜索，问答

Google 的 Meena，文本生成

GPT 模型，Hello Transformers，NLP 中的迁移学习，解码器分支，构建大规模语料库的挑战

GPT-2 模型，解码器分支，文本生成，贪心搜索解码，GPT-2，比较不同摘要，使用嵌入作为查找表，构建大规模语料库的挑战，Python 的标记器，训练标记器，定义训练循环

GPT-3 模型，解码器分支，使用嵌入作为查找表，扩展 Transformer

GPT-J 模型，解码器分支，扩展的挑战

GPT-Neo 模型，解码器分支，扩展的挑战

梯度累积，微调 PEGASUS，定义训练循环

梯度检查点，定义训练循环

贪心搜索编码，贪心搜索解码

Grid Dynamics，结论

真实答案，束搜索解码，比较不同摘要，微调 PEGASUS，评估检索器，评估阅读器，创建性能基准，用于微调的知识蒸馏，选择良好的学生初始化，使用 ONNX 和 ONNX Runtime 优化推理

Gugger, Sylvain，本书适合谁？

## H

硬件要求，软件和硬件要求

井号 (#)，命名实体识别

Haystack 库

- 使用其构建问答管道，使用 Haystack 构建问答管道-整合所有部分
- 评估阅读器，评估阅读器
- 评估检索器，评估检索器-稠密段落检索
- 评估整个管道，评估整个问答管道
- 初始化文档存储，初始化文档存储
- 初始化管道，整合所有部分
- 初始化阅读器，初始化阅读器
- 初始化检索器，初始化检索器
- 检索器-阅读器架构，使用 Haystack 构建问答管道
- 教程，稠密段落检索，结论
- 网站，使用 Haystack 构建问答管道

（神经网络的）头，主体和头

head_view() 函数，多头注意力

隐藏状态，编码器-解码器框架，训练文本分类器

Hinton, Geoff，用于微调的知识蒸馏

"我们如何将 Bert 扩展到在 CPU 上服务超过 10 亿日常请求"，在生产中使 Transformer 高效

Howard, Jeremy，本书适合谁？

Hub（参见 Hugging Face Hub）

Hugging Face

- Accelerate 库，Hugging Face Accelerate
- 社区活动，未来方向？
- Datasets 库，Hugging Face Datasets
- 生态系统，Hugging Face 生态系统
- Tokenizers 库，Hugging Face Tokenizers

Hugging Face Datasets，初识 Hugging Face Datasets

Hugging Face Hub

- 关于，Hugging Face Hub
- 向其添加数据集，向 Hugging Face Hub 添加数据集
- 在其上选择问答模型，数据集
- 在其上列出数据集，初识 Hugging Face Datasets
- 登录，定义性能指标
- 在其上保存自定义标记器，在 Hub 上保存自定义标记器
- 在其上保存模型，保存和共享模型
- 小部件，与模型小部件交互

Hugging Face Transformers，发布，Hugging Face Transformers：弥合差距

- （另见 transformers）

Hugging Face 课程，本书适合谁？

人类报告偏差限制，文本与，超越文本

超参数，使用 Optuna 寻找，使用 Optuna 寻找良好的超参数

hyperparameter_search() 方法，使用 Optuna 寻找良好的超参数

## I

iGPT 模型，iGPT

ImageNet 数据集，NLP 中的迁移学习

Imbalanced-learn 库，查看类别分布

IMDb，NLP 中的迁移学习

上下文学习，使用提示进行上下文和少样本学习

推理 API，结论，扩展的挑战

推理小部件，Hugging Face Hub

InferKit，文本生成

信息瓶颈，编码器-解码器框架

基础设施，作为扩展的挑战，扩展的挑战

初始化

- 文档存储，初始化文档存储
- 模型，初始化模型
- 阅读器，初始化阅读器
- 检索器，初始化检索器

init_weights() 方法，为标记分类创建自定义模型

int2str() 方法，从数据集到数据框

意图检测，意图检测案例研究

中间表示，使用 ONNX 和 ONNX Runtime 优化推理

互操作性，框架之间，使用预训练模型

ISO 639-1 语言代码，数据集

Issues 标签页，构建 GitHub 问题标签器

问题标签器，构建，构建 GitHub 问题标签器-创建训练切片

iter() 函数，实现数据加载器

iterative_train_test_split() 函数，创建训练集，创建训练切片

## J

JAX 库，Hugging Face Transformers：弥合差距

Jira，处理少量或无标签数据

JSON 数据集，初识 Hugging Face Datasets

Jupyter Notebook，训练模型，从头训练 Transformer，语音转文本

## K

Kaggle Notebooks，软件和硬件要求

Karpathy, Andrej，编码器-解码器框架，从数据集到数据框，解码器

### Keras 库、训练模型、创建知识蒸馏训练器

核函数、线性化注意力

键、缩放点积注意力

键/值对、创建性能基准

Kite、从头训练 Transformer

KL（Kullback-Leibler）散度、用于微调的知识蒸馏

知识蒸馏

-   关于、通过知识蒸馏使模型更小
-   模型基准测试、对我们的蒸馏模型进行基准测试
-   选择学生初始化、选择良好的学生初始化
-   创建训练器、创建知识蒸馏训练器
-   使用 Optuna 寻找超参数、使用 Optuna 寻找良好的超参数
-   用于微调、用于微调的知识蒸馏
-   用于预训练、用于预训练的知识蒸馏

## L

标签、处理少量或无标签数据

-   关于、处理少量或无标签数据
-   构建 GitHub Issues 标签器、构建 GitHub Issues 标签器
-   不正确的、错误分析
-   利用未标记数据、利用未标记数据
-   处理少量标签、处理少量标签
-   处理无标签数据、处理无标签数据

语言模型、微调、微调语言模型

语言、作为 Transformer 的挑战、Transformer 的主要挑战

最后隐藏状态、编码器-解码器框架、提取最后隐藏状态

延迟、作为性能基准、创建性能基准

层归一化、添加层归一化

LayoutLM 模型、LayoutLM

LCS（最长公共子串）、ROUGE

学习率预热、添加层归一化

Libraries.io、构建自定义代码数据集

线性化注意力、线性化注意力

list_datasets() 函数、初识 Hugging Face 数据集

加载

-   自定义数据集、初识 Hugging Face 数据集
-   自定义模型、加载自定义模型
-   预训练模型、加载预训练模型
-   分词器、子词分词

load_dataset() 函数

-   下载配置、内存映射
-   加载单个配置、数据集
-   加载特定版本、CNN/DailyMail 数据集
-   流式传输、流式传输

对数概率、束搜索解码

logits、添加分类头、加载自定义模型、生成连贯文本的挑战、束搜索解码、采样方法、为问答分词文本、初始化阅读器、用于微调的知识蒸馏、创建知识蒸馏训练器、使用 ONNX 和 ONNX Runtime 优化推理、微调原生 Transformer

长文本问答、问答

Longformer 模型、稀疏注意力

查找表、用作查找表的嵌入、用作查找表的嵌入

LSTM（长短期记忆）网络、Hello Transformers

Lucene、初始化检索器

LXMERT 模型、VQA

## M

M2M100 模型、编码器-解码器分支、数据增强、用作查找表的嵌入

MAD-X 库、结论

幅度剪枝、幅度剪枝

尾数、通过量化使模型更快

mAP（平均精度均值）、评估检索器

map() 方法、对整个数据集分词、提取最后隐藏状态、错误分析、为 NER 分词文本、实现朴素基线、处理无标签数据、数据增强

掩码矩阵、解码器、权重剪枝方法

掩码多头自注意力、解码器

矩阵、缩放点积注意力、通过量化使模型更快、权重剪枝方法

最大内容长度、我们的推文有多长？

平均池化、用作查找表的嵌入

Meena（Google）、文本生成

内存映射、Hugging Face 数据集、内存映射

内存、作为性能基准、创建性能基准

指标

-   准确率、定义性能指标、结论、创建性能基准
-   add() 函数、BLEU
-   add_batch() 函数、BLEU
-   BLEU、BLEU
-   compute()、BLEU
-   完全匹配、评估阅读器
-   F1 分数、训练模型、性能度量、同时在多语言上微调、BLEU、评估阅读器、实现朴素基线、微调原生 Transformer
-   对数概率、束搜索解码
-   平均精度均值、评估检索器
-   困惑度、定义训练循环
-   精确率、性能度量、BLEU
-   召回率、性能度量、BLEU、评估检索器
-   ROUGE、ROUGE
-   SacreBLEU、BLEU

minGPT 模型、解码器

MiniLM 模型、跨度分类

MLM（掩码语言建模）、NLP 中的迁移学习、编码器分支、掩码语言建模

MNLI 数据集、处理无标签数据

模态限制、文本与、超越文本

模型卡片、Hugging Face Hub

模型中心、前言

模型权重、Hugging Face Hub

模型小部件、与模型小部件交互、与模型小部件交互

模型

-   ALBERT、编码器分支、跨度分类
-   BART、编码器-解码器分支、BART
-   BERT、Hello Transformers、NLP 中的迁移学习、编码器分支、意图检测案例研究、用于微调的知识蒸馏、用于预训练的知识蒸馏、选择良好的学生初始化、使用 ONNX 和 ONNX Runtime 优化推理、实现朴素基线、处理无标签数据
-   BigBird、编码器-解码器分支、稀疏注意力
-   CamemBERT、构建分词器
-   CLIP、CLIP
-   CodeParrot、从头训练 Transformer、训练运行、结果与分析
-   CTRL、解码器分支
-   DALL-E、DALL·E
-   DeBERTa、编码器分支
-   DistilBERT、文本分类、我们的推文有多长？、子词分词、训练文本分类器、编码器分支
-   DPR、密集段落检索
-   ELECTRA、编码器分支
-   ELMO、NLP 中的迁移学习、自注意力
-   模型评估、作为扩展的挑战、扩展的挑战
-   GPT、Hello Transformers、NLP 中的迁移学习、解码器分支、构建大规模语料库的挑战
-   GPT-2、解码器分支、用作查找表的嵌入、构建大规模语料库的挑战、Python 分词器、训练分词器、定义训练循环
-   GPT-3、解码器分支、用作查找表的嵌入、扩展 Transformer
-   GPT-J、解码器分支、扩展的挑战
-   GPT-Neo、解码器分支、扩展的挑战
-   iGPT、iGPT
-   初始化、初始化模型
-   LayoutLM、LayoutLM
-   Longformer、稀疏注意力
-   LSTM、Hello Transformers
-   LXMERT、VQA
-   M2M100、编码器-解码器分支、数据增强、用作查找表的嵌入
-   Meena、文本生成
-   minGPT、解码器
-   miniLM、跨度分类
-   朴素贝叶斯、实现朴素基线
-   PEGASUS、PEGASUS、在 CNN/DailyMail 数据集上评估 PEGASUS、在 SAMSum 上评估 PEGASUS、微调 PEGASUS
-   模型性能、作为性能基准、创建性能基准
-   RAG、超越抽取式问答
-   Reformer、稀疏注意力
-   ResNet、NLP 中的迁移学习、VQA
-   RNN、编码器-解码器框架
-   RoBERTa、编码器分支、跨度分类
-   保存、保存和共享模型
-   共享、保存和共享模型
-   T5、编码器-解码器分支、T5、构建分词器
-   TAPAS、问答、表格
-   训练、训练模型
-   模型类型、创建知识蒸馏训练器
-   ULMFiT、Hello Transformers、NLP 中的迁移学习
-   VisualBERT、VQA
-   ViT、ViT
-   Wav2Vec2、语音转文本
-   XLM、编码器分支
-   XLM-RoBERTa、使用预训练模型、编码器分支、多语言 Transformer、微调 XLM-RoBERTa、跨度分类

model_init() 方法、微调 XLM-RoBERTa

移动剪枝、移动剪枝

多头注意力、多头注意力

多标签文本分类问题、构建 GitHub Issues 标签器

多语言命名实体识别，多语言命名实体识别-与模型组件交互

- 关于，多语言命名实体识别
- Transformer模型类剖析，Transformer模型类剖析
- 主体，主体与头部
- 为分词分类创建自定义模型，为分词分类创建自定义模型-加载自定义模型
- 跨语言迁移，跨语言迁移-同时在多种语言上微调
- 数据集，数据集-数据集
- 错误分析，错误分析-错误分析
- 同时在多种语言上微调，同时在多种语言上微调-同时在多种语言上微调
- 微调XLM-RoBERTa，微调XLM-RoBERTa-错误分析
- 头部，主体与头部
- 与模型组件交互，与模型组件交互
- 加载自定义模型，加载自定义模型-加载自定义模型
- 多语言Transformer，多语言Transformer
- 性能度量，性能度量
- SentencePiece分词器，SentencePiece分词器
- 分词，深入探讨分词-SentencePiece分词器
- 分词器流水线，分词器流水线
- 为NER分词文本，为NER分词文本-为NER分词文本
- 用于命名实体识别的Transformer，用于命名实体识别的Transformer
- XLM-RoBERTa，多语言Transformer
- 零样本迁移，零样本迁移何时有意义？

多语言Transformer，多语言Transformer
多模态Transformer，多模态Transformer-语音转文本

## N

n-gram惩罚，束搜索解码
n-gram，ROUGE
朴素基线，实现，实现朴素基线-实现朴素基线
朴素贝叶斯分类器，实现朴素基线
命名实体，命名实体识别
NER（命名实体识别）

- 对齐预测，性能度量
- 作为Transformer应用，命名实体识别
    - （另见多语言命名实体识别）
- 任务，多语言Transformer，错误分析，跨语言迁移
- 为NER分词文本，为NER分词文本-为NER分词文本
- 用于命名实体识别的Transformer，用于命名实体识别的Transformer

神经网络架构，前言，你好Transformer，编码器-解码器框架

Neural Networks Block Movement Pruning库，运动剪枝

下一个词元概率，束搜索解码

NLI（自然语言推理），使用无标签数据-使用无标签数据

NLP（自然语言处理），迁移学习，NLP中的迁移学习-Hugging Face Transformer：弥合差距

NlpAug库，数据增强

NLU（自然语言理解），编码器分支

噪声，过滤，使用Google BigQuery创建数据集

nonlocal关键字，训练分词器

归一化，添加层归一化，分词器流水线

notebook_login()函数，向Hugging Face Hub添加数据集

NQ数据集，数据集

NSP（下一句预测），编码器分支

核采样，Top-k和核采样-Top-k和核采样

数值化，字符分词

## O

objective()函数，使用Optuna寻找良好超参数

偏移量跟踪，Python分词器

独热编码，字符分词，缩放点积注意力

独热向量，字符分词，训练文本分类器

one_hot()函数，字符分词

ONNX-ML，使用ONNX和ONNX Runtime优化推理

ONNX/ONNX Runtime，优化推理，使用ONNX和ONNX Runtime优化推理-使用ONNX和ONNX Runtime优化推理

不透明性，作为Transformer的挑战，Transformer的主要挑战

开源，处理少量或无标签，构建自定义代码数据集，分词器模型，扩展的挑战，未来方向？

开放域问答，数据集

OpenAI，NLP中的迁移学习，解码器分支，文本生成，贪心搜索解码，使用嵌入作为查找表，扩展的挑战

OpenMP，使用ONNX和ONNX Runtime优化推理

算子集，使用ONNX和ONNX Runtime优化推理

"Optimal Brain Surgeon"论文，权重剪枝方法

Optuna，寻找超参数，使用Optuna寻找良好超参数

ORT（ONNX Runtime），使用ONNX和ONNX Runtime优化推理

OSCAR语料库，构建分词器

超出范围的查询，意图检测案例研究

## P

PAN-X数据集，数据集，错误分析

pandas.Series.explode()函数，错误分析

Paperspace Gradient Notebooks，软件和硬件要求

部分假设，束搜索解码

Path.stat()函数，创建性能基准

PEGASUS模型

- 关于，PEGASUS
- 在CNN/DailyMail数据集上评估，在CNN/DailyMail数据集上评估PEGASUS
- 在SAMSum上评估，在SAMSum上评估PEGASUS
- 微调，微调PEGASUS-微调PEGASUS

性能

- 创建基准，创建性能基准-创建性能基准
- 定义指标，定义性能指标
- 度量，性能度量
- 与规模的关系，缩放定律

perf_counter()函数，创建性能基准

置换等变，添加层归一化

pip，前言

流水线

- 使用Haystack构建，使用Haystack构建问答流水线-整合所有内容
- 分词器，分词器流水线，分词器模型
- Transformers库，文本分类

pipeline()函数

- aggregation_strategy，文本分类
- 定义，文本分类
- 命名实体识别，文本分类
- 问答，问答
- 摘要，摘要
- 文本分类，文本分类
- 文本生成，文本生成
- 翻译，翻译
- 使用Hub上的模型，摘要

plot_metrics()函数，基准测试我们的蒸馏模型

池化，使用嵌入作为查找表

Popen()函数，初始化文档存储

逐位置前馈层，前馈层

位置嵌入，Transformer架构，位置嵌入

后层归一化，添加层归一化

后处理，分词器流水线

前层归一化，添加层归一化

predict()方法，训练模型，跨语言迁移

prepare()函数，定义训练循环

预分词，分词器流水线

预训练模型，使用预训练模型，加载预训练模型

预训练

- 关于，NLP中的迁移学习
- 作为ULMFiT过程中的一步，NLP中的迁移学习
- 知识蒸馏，用于预训练的知识蒸馏
- 目标，预训练目标的故事

提示，使用提示进行上下文和少样本学习

比例，连续词，衡量分词器性能

伪标签，不确定性感知自训练

push_to_hub()方法，保存和共享模型，在Hub上保存自定义分词器

Python，分词器，Python分词器-Python分词器

PyTorch库

- 关于，Hugging Face Transformer：弥合差距
- 类和方法，缩放点积注意力
- Hub，Hugging Face Hub
- 互操作性，使用预训练模型

## Q

问答（QA），问答——超越抽取式问答

- 关于，问答
- 生成式，超越抽取式问答
- 作为Transformer应用，问答
- 使用Haystack构建流水线，使用Haystack构建问答流水线——整合所有组件
- 构建基于评论的系统，构建基于评论的问答系统——整合所有组件
- 封闭域，数据集
- 社区，问答
- 数据集，数据集——数据集
- 领域适应，领域适应——领域适应
- 评估阅读器，评估阅读器——评估阅读器
- 评估检索器，评估检索器——稠密段落检索
- 评估整个流水线，评估整个问答流水线
- 从文本中提取答案，从文本中提取答案——处理长段落
- 抽取式，问答，问答
- 生成式，超越抽取式问答
- 改进流水线，改进我们的问答流水线——评估阅读器
- 长段落，处理长段落
- 长文本，问答
- 开放域，数据集
- RAG（检索增强生成），超越抽取式问答
- 区间分类任务，区间分类
- SQuAD数据集，数据集
- 表格问答，表格
- 为问答分词文本，为问答分词文本——为问答分词文本

生成文本的质量，衡量生成文本的质量——ROUGE

量化

- 关于，通过量化使模型更快——通过量化使模型更快
- 基准测试模型，基准测试我们的量化模型
- 动态，通过量化使模型更快
- 量化感知训练，通过量化使模型更快
- 静态，通过量化使模型更快
- 策略，通过量化使模型更快

quantize_dynamic()函数，通过量化使模型更快，使用ONNX和ONNX Runtime优化推理

quantize_per_tensor()函数，通过量化使模型更快

查询，缩放点积注意力

问答对，问答，评估检索器，评估阅读器，领域适应

问题-上下文对，处理长段落

## R

小数点，通过量化使模型更快

RAG（检索增强生成），超越抽取式问答

RAG-Sequence模型，超越抽取式问答

RAG-Token模型，超越抽取式问答

随机注意力，稀疏注意力

阅读器

- 作为检索器-阅读器架构的组件，使用Haystack构建问答流水线
- 评估，评估阅读器——评估阅读器
- 初始化，初始化阅读器

阅读理解模型，问答

README卡片，将数据集添加到Hugging Face Hub

召回率，评估检索器

recv关键字，训练分词器

Reformer模型，稀疏注意力

相对位置表示，位置嵌入

ResNet模型，NLP中的迁移学习，VQA

retrieve()方法，初始化检索器

检索器

- 作为检索器-阅读器架构的组件，使用Haystack构建问答流水线
- 评估，评估检索器——稠密段落检索
- 初始化，初始化检索器

检索器-阅读器架构，使用Haystack构建问答流水线

基于评论的问答系统，构建，构建基于评论的问答系统——整合所有组件

RNN（循环神经网络），编码器-解码器框架

RoBERTa模型，编码器分支，区间分类

ROUGE分数，ROUGE

run()方法，整合所有组件，评估检索器

run_benchmark()方法，创建性能基准

Rust编程语言，Hugging Face分词器，Python的分词器

## S

SacreBLEU，BLEU

样本效率，缩放定律

sample()方法，数据集

采样方法，采样方法——Top-k和核采样

SAMSum数据集，训练摘要模型

三星，训练摘要模型

保存

- 在Hugging Face Hub上保存自定义分词器，在Hub上保存自定义分词器
- 模型，保存和共享模型

缩放点积注意力，缩放点积注意力——缩放点积注意力

缩放定律，缩放定律

缩放Transformer

- 关于，缩放Transformer
- 挑战，缩放的挑战
- 线性化注意力，线性化注意力
- 缩放定律，缩放定律
- 自注意力机制，请注意！
- 稀疏注意力，稀疏注意力

Scikit-learn格式，创建特征矩阵

Scikit-multilearn库，创建训练集

select()方法，数据集

自注意力，注意力机制，请注意！

自注意力层

- 关于，自注意力
- 多头注意力，多头注意力——多头注意力
- 缩放点积注意力，缩放点积注意力——缩放点积注意力

SentencePiece分词器，深入探讨分词，SentencePiece分词器

情感分析，Transformer应用之旅

sent_tokenize()函数，PEGASUS

[SEP]标记，子词分词，对整个数据集分词，缩放点积注意力，多头注意力，深入探讨分词，分词器流水线，为问答分词文本，处理长段落，微调语言模型

seq2seq（序列到序列），编码器-解码器框架，序列到序列训练

seqeval库，性能度量

Sequence类，数据集

setup_logging()方法，定义训练循环

set_format()方法，从数据集到DataFrame

共享模型，保存和共享模型

shuffle()方法，数据集，流式处理

符号，通过量化使模型更快

有效数字，通过量化使模型更快

银标准，错误分析

相似度函数，缩放点积注意力

跳跃连接，添加层归一化

平滑幂律，缩放定律

softmax，缩放点积注意力，缩放点积注意力，解码器，编码器分支，生成连贯文本的挑战，贪心搜索解码，采样方法，为问答分词文本，初始化阅读器，用于微调的知识蒸馏，创建知识蒸馏训练器

软件要求，软件和硬件要求

SoundFile库，语音转文本

区间分类任务，区间分类

稀疏注意力，缩放与，稀疏注意力

语音转文本，语音转文本——语音转文本

加速，使用嵌入作为查找表

split()函数，词分词

SQuAD（斯坦福问答数据集），初识Hugging Face数据集，数据集，评估阅读器，领域适应

Stack Overflow，问答，创建性能基准

最先进，使Transformer在生产中高效

静态量化，通过量化使模型更快

str2int()方法，创建性能基准

流式数据集，流式处理

主观性，数据集

SubjQA数据集，数据集——数据集

子层，编码器，前馈层，解码器

子词生育率，衡量分词器性能

子词分词，子词分词

摘要，摘要——生成对话摘要

## T

T5 模型，编码器-解码器分支，T5，构建分词器

表格问答，表格

TabNine，从头训练 Transformer

TAPAS 模型，问答，表格

任务无关蒸馏，选择良好的学生初始化

Tensor.masked_fill() 函数，解码器

Tensor.storage() 函数，通过量化使模型更快

TensorBoard，定义训练循环

TensorFlow

- 关于，Hugging Face Transformers：弥合差距
- 类和方法，缩放点积注意力
- 使用 Keras API 微调模型，训练模型
- Hub，Hugging Face Hub
- 网站，本书适合谁？

张量

- 批量矩阵乘积，缩放点积注意力
- 转换为 TensorFlow，训练模型
- 创建独热编码，字符分词
- 用掩码填充元素，解码器
- 整数表示，通过量化使模型更快
- 量化，通过量化使模型更快
- 在分词器中返回，提取最后隐藏状态
- 存储大小，通过量化使模型更快

test_step() 方法，创建知识蒸馏训练器

文本

- 从文本中提取答案，从文本中提取答案-处理长段落
- 超越文本，超越文本-接下来去哪里？
- 为问答分词，为问答分词文本-为问答分词文本
- 视觉与文本，视觉与文本-接下来去哪里？

文本分类，文本分类-结论

- 关于，文本分类
- 作为 Transformer 应用，文本分类
- 字符分词，字符分词
- 类别分布，查看类别分布
- DataFrames，从数据集到 DataFrames
- 数据集，数据集-Hugging Face 数据集初探
- Datasets 库，数据集-Hugging Face 数据集初探
- 微调 Transformer，微调 Transformer-保存和共享模型
- 推文长度，我们的推文有多长？
- 子词分词，子词分词
- 对整个数据集分词，对整个数据集分词
- 训练文本分类器，训练文本分类器-训练一个简单分类器
- Transformer 作为特征提取器，Transformer 作为特征提取器-训练一个简单分类器
- 词分词，词分词

文本数据集，Hugging Face 数据集初探

文本蕴含，使用无标签数据

文本生成，文本生成-哪种解码方法最佳？

- 关于，文本生成
- 作为 Transformer 应用，文本生成
- 束搜索解码，束搜索解码-束搜索解码
- 挑战，生成连贯文本的挑战
- 选择解码方法，哪种解码方法最佳？
- 贪心搜索解码，贪心搜索解码
- 采样方法，采样方法-Top-k 和核采样

文本摘要管道，文本摘要管道-PEGASUS

TextAttack 库，数据增强

TF-IDF（词频-逆文档频率）算法，初始化检索器

TimeSformer 模型，ViT

时间步，注意力机制，自注意力，解码器，生成连贯文本的挑战，束搜索解码，采样方法

time_pipeline() 函数，创建性能基准

TLM（翻译语言建模），编码器分支

令牌分类，为令牌分类创建自定义模型，为令牌分类创建自定义模型-加载自定义模型

令牌嵌入，Transformer 架构，自注意力

令牌扰动，数据增强

分词

- 关于，从文本到令牌，深入分词
- 字符，字符分词
- 整个数据集，对整个数据集分词
- 子词，子词分词
- 为问答分词文本，为问答分词文本-为问答分词文本
- 为 NER 分词文本，为 NER 分词文本-为 NER 分词文本
- 词，词分词

分词器模型，分词器管道，分词器模型

分词器管道，分词器管道

分词器

- 关于，命名实体识别
- 构建，构建分词器-训练分词器
- 用于 Python，用于 Python 的分词器-用于 Python 的分词器
- 测量性能，测量分词器性能
- 保存到 Hugging Face Hub，在 Hub 上保存自定义分词器
- 训练，训练分词器-训练分词器

Tokenizers 库

- 关于，Hugging Face Tokenizers
- 作为 Hugging Face 生态系统的一部分，Hugging Face 生态系统
- 自动类，使用预训练模型
- 从 Hub 加载分词器，使用预训练模型
- 对文本分词，使用预训练模型

Top-k 采样，Top-k 和核采样-Top-k 和核采样

Top-p 采样，Top-k 和核采样-Top-k 和核采样

torch.bmm() 函数，缩放点积注意力

torch.save() 函数，创建性能基准，使用 ONNX 和 ONNX Runtime 优化推理

torch.tril() 函数，解码器

to_tf_dataset() 方法，训练模型

train() 方法，领域适应，选择良好的学生初始化

### Trainer

- 关于，你将学到什么
- 计算自定义损失，创建知识蒸馏训练器
- 创建自定义 Trainer，创建知识蒸馏训练器
- 定义指标，定义性能指标，微调 XLM-RoBERTa，选择良好的学生初始化，微调一个普通 Transformer
- 微调模型，训练模型
- 生成预测，训练模型
- hyperparameter_search()，使用 Optuna 寻找良好超参数
- 知识蒸馏，创建知识蒸馏训练器
- 记录历史，微调语言模型
- model_init()，微调 XLM-RoBERTa

## U

- UDA（无监督数据增强），处理少量至无标签数据，无监督数据增强
- ULMFiT（通用语言模型微调），你好Transformer，NLP中的迁移学习
- UMAP算法，可视化训练集
- Unicode规范化，分词器流水线，Python分词器
- Unigram，分词器模型
- 无标签数据，利用，利用无标签数据-不确定性感知自训练
- 上采样，解码器分支
- UST（不确定性感知自训练），处理少量至无标签数据，不确定性感知自训练

## V

- 值，缩放点积注意力
- 原始Transformer，微调，微调原始Transformer
- 视觉，视觉-ViT，视觉与文本-未来走向何方？
- VisualBERT模型，VQA
- 可视化训练集，可视化训练集
- ViT模型，ViT
- VQA数据集，VQA

## W

- Wav2Vec2模型，语音转文本
- 网络文本，多语言命名实体识别，构建大规模语料库的挑战，扩展性挑战
- 权重剪枝
  - 关于，通过权重剪枝使模型更稀疏
  - 方法，权重剪枝方法-移动剪枝
  - 深度神经网络中的稀疏性，深度神经网络中的稀疏性
- 加权平均，自注意力
- Weights & Biases，定义训练循环
- WikiANN数据集，数据集
- 词分词，词分词
- WordPiece，子词分词，深入探讨分词，分词器模型
- word_ids()函数，为NER分词文本
- Write With Transformer，文本生成
- write_documents()方法，初始化文档存储

## X

- XLM模型，编码器分支
- XLM-RoBERTa模型，使用预训练模型，编码器分支，多语言Transformer，微调XLM-RoBERTa-错误分析，跨度分类
- XTREME基准测试，数据集

## Z

- 零点，通过量化使模型更快
- 零样本分类，处理无标签数据-处理无标签数据
- 零样本跨语言迁移，多语言命名实体识别
- 零样本学习，多语言命名实体识别
- 零样本迁移，多语言命名实体识别，零样本迁移何时有意义？

## 关于作者

**刘易斯·滕斯特尔**是Hugging Face的机器学习工程师。他曾在NLP、拓扑数据分析和时间序列领域为初创公司和企业构建机器学习应用。刘易斯拥有理论物理学博士学位，并在澳大利亚、美国和瑞士担任过研究职位。他目前的工作重点是为NLP社区开发工具并教授人们如何有效使用它们。

**莱安德罗·冯·韦拉**是Hugging Face开源团队的机器学习工程师。他拥有多年行业经验，通过在整个机器学习技术栈上工作将NLP项目投入生产，并且是一个名为TRL的流行Python库的创建者，该库将Transformer与强化学习相结合。

**托马斯·沃尔夫**是Hugging Face的首席科学官兼联合创始人。他的团队致力于催化和普及NLP研究。在联合创立Hugging Face之前，托马斯获得了物理学博士学位，后来又获得了法学学位。他曾担任物理学研究员和欧洲专利律师。

## 版权页

《*Natural Language Processing with Transformers*》封面上的鸟是椰子吸蜜鹦鹉（*Trichoglossus haematodus*），它是长尾鹦鹉和鹦鹉的近亲。它也被称为绿颈吸蜜鹦鹉，原产于大洋洲。

椰子吸蜜鹦鹉的羽毛与其色彩斑斓的热带和亚热带环境融为一体；它们的绿色颈背下方是黄色领圈，上方是深蓝色的头部，头部末端是橙红色的喙。它们的眼睛是橙色的，胸部羽毛是红色的。椰子吸蜜鹦鹉拥有七种吸蜜鹦鹉中最长、最尖的尾巴之一，尾巴上部为绿色，下部为黄色。这些鸟的体长为10到12英寸，体重为3.8到4.8盎司。

椰子吸蜜鹦鹉实行一夫一妻制，一次产下两枚哑光白色的卵。它们在桉树上建造超过80英尺高的巢穴，在野外可存活15到20年。该物种因栖息地丧失和宠物贸易捕捉而受到威胁。奥莱利封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由Karen Montgomery绘制，基于《*English Cyclopedia*》中的一幅黑白版画。封面字体为Gilroy Semibold和Guardian Sans。正文字体为Adobe Minion Pro；标题字体为Adobe Myriad Condensed；代码字体为Dalton Maag的Ubuntu Mono。

这些类型的方法在它们的向量中编码很少的语义意义。我们可以用它们来分类文本和识别文档之间的相似性，但是训练它们是困难的，并且它们的整体准确性是有限的。

`Word2Vec` 通过设计两种新的神经网络架构改变了这一切；跳跃式语法和连续词袋（`CBOW`）让我们能够在大量文本中训练单词嵌入。这些方法迫使神经网络在给出句子中其他单词的一些例子的情况下尝试并预测正确的单词。

这种方法背后的理论是[常用词将一起使用](https://web.archive.org/web/20230308023938/https://en.wikipedia.org/wiki/Distributional_semantics)。例如，如果你在谈论“*手机*”，那么我们很可能也会看到类似“*手机*”、`iPhone`、`Android`、*电池*、*触摸屏*等词汇。这些词可能会在足够频繁的基础上同时出现，以至于该模型可以开始设计一个具有权重的大向量，这将有助于它预测当它看到“*电话*”或“*移动*”等时可能会发生什么。然后，我们可以使用这些权重或嵌入来识别彼此相似的单词。

![Word2Vec_embeddings](img/e9a62f6c68dd012561c0bea9d532b501.png)

*Word2Vec showed that embeddings could be used to show relationships between words like capital cities and their corresponding countries | Source:* [*Semantic Scholar Paper*](https://web.archive.org/web/20230308023938/https://www.semanticscholar.org/paper/Distributed-Representations-of-Words-and-Phrases-Mikolov-Sutskever/87f40e6f3022adbc1f1905e3e506abad05a9964f)

通过对更大的文本序列（如句子）做类似的事情，这种方法通过文本生成的例子得到了扩展。这就是所谓的顺序对顺序方法。它扩展了深度学习架构的范围，以执行越来越复杂的 `NLP` 任务。

这里要解决的关键问题是语言是一个连续的单词流。一个句子没有标准长度，每个句子都不一样。通常，这些深度学习模型需要知道它们正在处理的数据序列的固定长度。但是，这在文本中是不可能的。

因此，序列对序列模型使用了一种称为递归神经网络（`RNNs`）的技术。有了它，这些架构可以执行“循环”，并连续处理文本。这使他们能够创建响应输入提示产生文本的 `LMs`。

![RNNs as looping output](img/566c53d2f4bdb6f644367dc6e0829871.png)

*An example of how to think of RNNs as “looping” output from one part of the network to the input of the next step in a continuous sequence | Source:* [*Chis Olah’s (amazing) post on RNNs*](https://web.archive.org/web/20230308023938/https://colah.github.io/posts/2015-08-Understanding-LSTMs/)

尽管像 `Word2Vec` 这样的模型和 `RNNs` 这样的体系结构在 `NLP` 方面取得了令人难以置信的进步，但它们仍然有一些缺点。`Word2Vec` 嵌入是静态的——每个单词都有一个固定的嵌入，即使单词根据上下文有不同的含义。`RNN` 架构的训练速度很慢，这限制了它可以训练的数据量。

正如我们所提到的，每一个新的模型都可以被看作是在以前的基础上进行改进的尝试。`ELMo` 试图解决 `Word2Vec` 的静态单词嵌入的缺点，采用 `RNN` 方法来训练模型识别单词含义的动态性质。

这是通过尝试根据单词所在的句子，动态地给单词分配一个向量来实现的。`ELMo` 模型允许用户向模型中输入文本，并基于该句子生成嵌入，而不是像 `Word2Vec` 那样使用带有单词和嵌入的查找表。因此，它可以根据上下文为一个单词产生不同的含义。

![NLP ELMo](img/0054c9b3d22a20f99b70450ecd0a2478.png)

*ELMo uses two separate networks to try and process text “bidirectionally” | Source* [*Google AI Blog*](https://web.archive.org/web/20230308023938/https://ai.googleblog.com/2018/11/open-sourcing-bert-state-of-art-pre.html)

这里需要注意的另一个要点是，`ELMo` 是第一个尝试非顺序处理文本的模型。以前的模型如 `Word2Vec` 一次读取一个单词，并按顺序处理每个单词。埃尔莫试图复制人类阅读文本的方式，他用两种方式处理文本：

1. **开始到结束**：架构的一部分正常读取文本，从开始到结束。
2. **反过来，end to start**：架构的另一部分从后往前读文本。理想的情况是，模型可以通过阅读“未来”来学习其他东西。
3. **组合**：在文本被阅读后，两个嵌入被连接起来“组合”意思。

这是一种双向阅读文本的尝试。虽然它不是“真正”双向的（它更像是一种反向的单向方法），但它可以被描述为“浅”双向的。

在很短的时间内，我们已经看到了一些快速的进步，从 `Word2Vec` 到更复杂的神经网络架构，如用于文本生成的 `RNNs`，再到通过 `ELMo` 基于上下文的单词嵌入。然而，使用这些方法训练大量数据的限制仍然存在问题。这严重阻碍了这些模型提高在一系列 `NLP` 任务中表现良好的能力的潜力。这就是预训练的概念为伯特这样的模型的到来奠定了基础，以加速进化。

## 3. 预训练的 NLP 模型

简单地说，如果没有预训练模型的出现，`BERT`（或任何其他基于 `Transformer` 的模型）的成功是不可能的。预训练模型的理想在深度学习中并不新鲜。在图像识别方面已经实践了很多年。

![NLP transfer learning](img/171203e85a6917a7b8004aed6954b49d.png)

*Training a model on a massive amount of data and then making it available pre-trained enabled innovation in machine vision |* [*Source*](https://web.archive.org/web/20230308023938/https://madhuramiah.medium.com/deep-learning-using-resnets-for-transfer-learning-d7f4799fa863)

`ImageNet` 是一个巨大的标签图像数据集。多年来，它一直是训练图像识别模型的基础。这些模型学会了从这些大型数据库中识别图像识别的关键方面。这是识别图像边界、边缘和线条以及常见形状和物体的能力。

这些通用的训练模型可以下载，并用于训练你自己的，小得多的数据集。假设你想训练它识别你公司的人的脸。你不需要从零开始，让模型了解图像识别的一切，而是只需建立一般训练的模型，并根据你的数据调整它们。

像 `Word2Vec` 这样的模型的问题是，虽然它们是在大量数据上训练的，但它们不是通用的语言模型。您可以根据您的数据从头开始训练 `Word2Vec`，或者您可以简单地使用 `Word2Vec` 作为网络的第一层来初始化您的参数，然后添加层来为您的特定任务训练模型。因此，您可以使用 `Word2Vec` 来处理您的输入，然后为您的情感分类或 `POS` 或 `NER` 任务设计您自己的模型层。这里的主要限制是，每个人都在训练自己的模型，很少有人有资源（无论是数据还是计算成本）来训练任何非常大的模型。

正如我们在第 2 节中提到的那样，直到 2018 年像 `ELMo` 这样的模型出现。在那段时间，我们看到其他模型，如 [ULMFit](https://web.archive.org/web/20230308023938/https://arxiv.org/pdf/1801.06146.pdf) 和 [Open AIs first transformer model](https://web.archive.org/web/20230308023938/https://ruder.io/nlp-imagenet/)，也创建预训练模型。

这就是领先的 `NLP` 研究人员 `Sebastian Ruder` 所说的 `NLPs` [ImageNet moment](https://web.archive.org/web/20230308023938/https://ruder.io/nlp-imagenet/)——`NLP` 研究人员开始在预训练模型的强大基础上构建新的更强大的 `NLP` 应用程序。他们不需要大量的资金或数据来做这件事，这些模型可以“开箱即用”。

这对于像 `BERT` 这样的模型至关重要的原因有两个：

1. **数据集大小**：语言杂乱、复杂，对计算机来说比识别图像要难学得多。他们需要更多的数据来更好地识别语言模式，识别单词和短语之间的关系。像最新的 `GPT-3` 这样的模型是在 45TB 的数据上训练的，包含 1750 亿个参数。这些是巨大的数字，所以很少有人甚至组织有资源来训练这些类型的模型。如果每个人都必须训练自己的 `BERT`，如果研究人员不利用这些模型的力量，我们将会看到很少的进展。进展将是缓慢的，并且仅限于几个大玩家。

2. **微调**：预先训练的模型具有双重优势，即它们可以“现成”使用，即无需任何更改，企业只需将 `BERT` 插入他们的管道，并与聊天机器人或其他应用程序一起使用。但这也意味着这些模型可以针对具体任务进行微调，而无需太多数据或模型调整。对于 `BERT` 来说，你所需要的只是几千个例子，你可以根据你的数据进行微调。预训练甚至使得像 `GPT-3` 这样的模型可以在如此多的数据上进行训练，以至于他们可以采用一种被称为[零或少量拍摄学习](https://web.archive.org/web/20230308023938/https://medium.com/analytics-vidhya/openai-gpt-3-language-models-are-few-shot-learners-82531b3d3122)的技术。这意味着他们只需要看一些例子就能学会执行一项新任务，比如[编写一个计算机程序](https://web.archive.org/web/20230308023938/https://analyticsindiamag.com/open-ai-gpt-3-code-generator-app-building/)。

随着预训练模型的兴起，以及从 `Word2Vec` 到 `ELMo` 的训练和架构的进步，现在是 `BERT` 登场的时候了。在这一点上，我们知道我们需要一种方法来处理更多的数据并从这些数据中学习更多的上下文，然后使其在预训练的模型中可用，供其他人在他们自己的领域特定的应用中使用。

## 4. 变压器架构

如果你从这篇文章中学到了什么，那就是对 `Transformer` 架构的总体理解，以及它与 `BERT` 和 `GPT-3` 等模型的关系。这将让您查看不同的 `Transformer` 模型，了解他们对 vanilla 架构做了哪些调整，并了解他们试图解决什么问题或任务。这提供了一个关键的洞察力，它可能更适合什么任务或领域。

据我们所知，最初的变形金刚论文叫做“[注意力是你所需要的全部](https://web.archive.org/web/20230308023938/https://arxiv.org/pdf/1706.03762.pdf)”。名称本身很重要，因为它指出了它与以前的方法有什么不同。在第 2 节中，我们注意到 `ELMo` 等模型采用 `RNNs` 以类似循环的方式顺序处理文本。

![ELMo RNN](img/49df65ce14a91f8666d07dfa70ae9107.png)

*RNNs with sequence to sequence approaches processed text sequentially until they reached an end of sentence token (`<eos>`). In this example an request, “ABC” is mapped to a reply “WXYZ”. When the model receives the `<eos>` token the hidden state of the model stores the entire context of the preceding text sequence. Source: [A Neural Conversation Model](https://web.archive.org/web/20230308023938/https://arxiv.org/pdf/1506.05869.pdf)*

现在想一个简单的句子，比如“*狗在街上追着猫跑*”。对于一个人来说，这是一个容易理解的句子，但是如果你想按顺序处理它，实际上有很多困难。一旦你到了“*它*”部分，你怎么知道它指的是什么？您可能需要存储一些状态来识别这个句子中的主角是“*猫*”。然后，当你继续阅读这个句子时，你必须找到某种方法将“*它*”和“*猫*”联系起来。

现在想象这个句子的长度可以是任意数量的单词，试着想想当你处理越来越多的文本时，你将如何跟踪被引用的内容。

这就是序列模型遇到的问题。

它们是有限的。他们只能优先考虑最近处理过的单词的重要性。随着他们继续沿着句子前进，前面单词的重要性或相关性开始减弱。

你可以把它想象成在处理每个新单词时向列表中添加信息。您处理的单词越多，就越难引用列表开头的单词。本质上，你需要一次一个元素，一个单词一个单词地往回移动，直到你找到更早的单词，然后看看那些实体是否相关。

“*它*”是指“*猫*”吗？这就是所谓的“[消失梯度](https://web.archive.org/web/20230308023938/https://www.superdatascience.com/blogs/recurrent-neural-networks-rnn-the-vanishing-gradient-problem)”问题，`ELMo` 使用了一种称为长短期记忆网络（`LSTMs`）的特殊网络来缓解这种现象的后果。`LSTMs` 确实解决了这个问题，但没有消除它。

最终，他们无法创造一种有效的方式来“聚焦”每个句子中的重要单词。这就是变压器网络通过使用我们已知的“注意”机制来解决的问题。

![Attention in Transformers](img/95c811dbefc6f65306909b2c75ce9d46.png)

*This gif is from a great blog post about understanding attention in Transformers. The green vectors at the bottom represent the encoded inputs, i.e. the input text encoded into a vector. The dark green vector at the top represents the output for input 1. This process is repeated for each input to generate an output vector which has attention weights for the “importance” of each word in the input which are relevant to the current word being processed. It does this via a series of multiplication operations between the Key, Value and Query matrices which are derived from the inputs. Source: [Illustrated Self-Attention](https://web.archive.org/web/20230308023938/https://towardsdatascience.com/illustrated-self-attention-2d627e33b20a).*

“注意力是你所需要的全部”这篇论文使用注意力来提高机器翻译的性能。他们创建了一个包含两个主要部分的模型：

1. **编码器**：这部分“注意力是你所需要的全部”模型处理输入文本，寻找重要部分，并根据与句子中其他单词的相关性为每个单词创建嵌入。
2. **解码器**：它接收编码器的输出，这是一个嵌入，然后将这个嵌入转换回文本输出，即输入文本的翻译版本。

然而，论文的关键部分不是编码器或解码器，而是用于创建它们的层。具体来说，编码器和解码器都不像传统的 `RNNs` 那样使用任何递归或循环。取而代之的是，他们使用“注意力”层，信息通过它线性传递。它没有多次循环输入——相反，转换器通过多个注意层传递输入。

你可以把每一个注意力层看作是“学习”更多的输入信息，也就是看着句子的不同部分，试图发现更多的语义或句法信息。这在我们之前提到的渐变消失问题中是很重要的。

随着句子长度的增加，`rnn` 处理它们和学习更多信息变得越来越困难。每一个新单词都意味着要存储更多的数据，并且更难检索这些数据来理解句子中的上下文。

![Attention_diagram_transformer](img/c94ef156bd017b01c5796468a6c8f966.png)

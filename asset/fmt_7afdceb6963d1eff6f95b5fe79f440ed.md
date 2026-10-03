
### 3. 它仍然假设单词由空格分隔，但是…

虽然 `wordpartie` 确实假设单词由空格分隔，但新的子单词令牌库，如 [sentepiece](https://web.archive.org/web/20230308023938/https://github.com/google/sentencepiece)（与基于 Transformer 的模型一起使用）或 [多语言通用句子编码器](https://web.archive.org/web/20230308023938/https://arxiv.org/abs/1907.04307)（`MUSE`），是这种子单词方法的进一步增强，也是新模型最常用的库。

如果你想更深入地了解这个主题，我在这里写了一篇关于记号赋予者的深入评论。

## 8. 掩盖：努力工作对聪明工作

正如我们在第 6 节中提到的，当你在看不同的基于 Transformer 的模型时，看看它们在训练方法上的不同会很有趣。就 `BERT` 而言，培训方法是最具创新性的方面之一。Transformer 模型提供了足够的改进，你可以使用传统的语言模型方法训练它们，并看到巨大的好处。

![Transformer models challenge](img/24240d1e0991413f38d04466d11dbfe4.png)

*One problem with BERT and other Transformer based models which use the encoder is that they have access to all the words at input time. So asking it to predict the next words is too easy. It can “cheat” and just look it up. This was not an issue with RNNs based models which could only see the current word and not the next one, so they couldn’t “cheat” this way. Source:* [*Stanford NLP*](https://web.archive.org/web/20230308023938/https://nlp.stanford.edu/seminar/details/jdevlin.pdf)

这是从以前的标记预测未来标记的地方。以前的 `RNN` 使用自回归技术来训练它们的模型。`GPT` 模型同样使用自回归方法来训练它们的模型。除了变压器架构（即我们之前提到的解码器），他们可以训练比以往更多的数据。而且，正如我们现在所知，模型可以通过注意力机制和双向处理输入的能力更好地学习上下文。

![BERT masking](img/e9a8f1c2653a1c7a4a10d7c107223c9c.png)

*BERT uses a technique called masking to prevent the model from “cheating” and looking ahead at the words it needs to predict. Now it never knows whether the word it’s actually looking at is the real word or not, so it forces it to learn the context of all the words in the input, not just the words being predicted.*

相反，`BERT` 使用了一种创新技术，试图“强迫”模型从给定的数据中学习更多。这项技术还提出了许多关于深度学习模型如何与给定的训练技术进行交互的有趣方面：

1. **为什么需要掩蔽？** 记住，转换器允许模型双向处理文本。本质上，模型可以同时看到输入序列中的所有单词。以前，对于 `RNN` 模型，他们只看到输入中当前的工作，不知道下一个单词是什么。让这些模型预测下一个单词很容易，模型不知道它，所以必须尝试预测它，并从中学习。然而，有了 Transformer，`BERT` 可以“欺骗”并查看下一个单词，因此它什么也学不到。这就像参加一个考试，并得到答案。如果你知道答案永远在那里，你就不会学习。`BERT` 使用掩蔽来解决这个问题。

2. **什么是掩蔽？** 掩蔽（[也称为完形填空](https://web.archive.org/web/20230308023938/https://en.wikipedia.org/wiki/Cloze_test)）简单地说就是我们隐藏或“掩蔽”一个单词，然后强迫模型预测这个单词，而不是预测下一个单词。对于 `BERT` 来说，15%的输入令牌在模型看到之前就被屏蔽了，所以它不可能作弊。为此，随机选择一个单词，简单地用`[MASK]`标记替换，然后输入到模型中。

3. **不需要标签**：对于这些任务，要记住的另一件事是，如果你正在设计一种新的训练技术，最好是你不需要为训练标记或手动构造数据。屏蔽通过要求一种简单的方法来实现对大量非结构化数据的训练来实现这一点。这意味着它可以在完全无人监督的情况下进行训练。

4. **15%的80%**：虽然蒙版看起来是一个简单的技术，但它有很多细微的差别。在被选择用于屏蔽的 15%的令牌中，只有 80%实际上被替换为屏蔽令牌。取而代之的是，10%用一个随机的单词替换，10%用正确的单词替换。

5. **蒙版有什么好玩的？** 为什么不直接屏蔽 100%选择的 15%输入？这是个有趣的问题。如果你这样做，模型将知道它只需要预测被屏蔽的单词，而不需要了解输入中的其他单词。不太好。你需要模型去了解所有的输入，而不仅仅是 15%的屏蔽输入。为了“强迫”模型学习非屏蔽单词的上下文，我们需要用随机单词替换一些标记，用正确的单词替换一些标记。这意味着 `BERT` 永远不知道它被要求预测的非屏蔽单词是否是正确的单词。作为一种替代方法，如果我们在 90%的时间里使用掩码标记，然后在 10%的时间里使用不正确的单词，`BERT` 会在预测非掩码标记时知道它总是错误的单词。类似地，如果我们只在 10%的时间里使用正确的单词，`BERT` 会知道它总是正确的，所以它会继续重用它为那个单词学习的静态单词。它永远也学不会这个单词的上下文嵌入。这是对 Transformer 模型如何在内部表示这些状态的一个有趣的洞察。毫无疑问，我们会在其他模型中看到更多类似的训练调整。

## 9. 伯特：微调和迁移学习

现在应该很清楚了，当它在几年前出版时，`BERT` 在很多方面打破了这个模式。另一个区别是能够适应特定的领域。这建立在我们已经讨论过的许多事情的基础上，例如作为一个预先训练的模型，这意味着人们不需要访问大型数据集来从头训练它。您可以构建从更大的数据集中学习的模型，并将该知识“转移”到特定任务或领域的模型中。

![BERT transfer learning](img/ad2170635af1cc3218c5cda1870e2ae7.png)

*In Transfer Learning we take knowledge learned in one setting, usually via a very large dataset, and apply it to another domain where, generally, we have much less data available. | Source* [*Sebastian Ruder blog post*](https://web.archive.org/web/20230308023938/https://ruder.io/state-of-transfer-learning-in-nlp/)

`BERT` 是一个预先训练好的模型，这意味着我们可以根据我们的领域对它进行微调，因为：

1. **BERT 可以进行迁移学习**：迁移学习是一个 power 概念，最早是为机器视觉实现的。然后，在 `ImageNet` 上训练的模型可用于其他“下游”任务，在这些任务中，它们可以基于在更多数据上训练的模型的知识。换句话说，这些预先训练的模型可以将它们在大型数据集上学习的知识“转移”到另一个模型，后者需要更少的数据来出色地完成特定任务。对于机器视觉，预先训练的模型知道如何识别图像的一般方面，如线条、边缘、面部轮廓、图片中的不同对象等等。他们不知道像个人面部差异这样的细微细节。一个小模型可以很容易地被训练来将这种知识转移到它的任务中，并识别特定于它的任务的人脸或物体。如果你想让[识别一株患病的植物](https://web.archive.org/web/20230308023938/https://heartbeat.fritz.ai/plantvillage-helping-farmers-in-east-africa-identify-and-treat-plant-disease-9a26b167b400)，你不需要从头开始。

2. **你可以选择相关的层来调优**：虽然这仍然是[正在进行的研究](https://web.archive.org/web/20230308023938/https://arxiv.org/pdf/2002.12327.pdf)的问题，但似乎 `BERT` 模型的较高层学习更多的上下文或语义知识，而较低层往往在句法相关的任务上表现更好。较高层通常与特定任务的知识更相关。对于微调，您可以在 `BERT` 的基础上添加自己的层，并使用少量的数据来训练一些任务，如分类。在这些情况下，您可以冻结后面层的参数，只允许您添加的层参数发生变化。或者，您可以“解冻”这些更高层，并通过更改这些值来微调 `BERT`。

3. **伯特需要更少的数据**：既然 `BERT` 似乎已经学习了一些关于语言的“一般”知识，你需要更少的数据来微调它。这意味着你可以使用带标签的数据来训练分类器，但你需要标记的数据要少得多，或者你可以使用 `BERT` 的原始训练技术，如 `NSP`，来训练它对未标记的数据。如果你有 3000 个句子对，你可以用你的未标记数据来微调 `BERT`。

所有这些意味着 `BERT` 和许多其他 Transformer 模型可以很容易地适应您的业务领域。虽然微调似乎确实存在一些问题，而且许多模型已经从零开始为独特的领域训练 `BERT`，如 [Covid19 信息检索](https://web.archive.org/web/20230308023938/https://www.aclweb.org/anthology/2020.coling-main.59.pdf)，但这些模型的设计仍然有很大的转变，它们能够在无人监督和相对少量的数据上进行训练。

## 10. 鳄梨椅：伯特和变形建筑的下一步是什么

![Avocado chairs](img/bc0ebae5346813d150eb81a5f0343dd0.png)

*Avocado chairs designed by a decoder based Transformer model which was trained with images as well as text. | Source:* [*OpenAI*](https://web.archive.org/web/20230308023938/https://openai.com/blog/dall-e/)

现在，我们已经结束了对 `BERT` 和 Transformer 架构的旋风式回顾，让我们期待一下深度学习这一令人兴奋的领域的未来：

1. **关于这些模型局限性的问题**：围绕着试图仅从文本中提取意义的潜在局限性，有一场引人入胜、近乎哲学的讨论。一些[最近发表的论文](https://web.archive.org/web/20230308023938/https://arxiv.org/pdf/2004.10151.pdf)展示了关于深度学习模型可以从语言中学习什么的一种新的思维形式。在对越来越多的数据进行训练方面，这些模型注定会达到收益递减的点吗？这些都是令人兴奋的问题，它们正在超越自然语言处理的界限，进入更广泛的通用人工智能领域。关于这些模型的更多限制，请看我们之前关于这个话题的 [neptune.ai 帖子](/web/20230308023938/https://neptune.ai/blog/ai-limits-can-deep-learning-models-like-bert-ever-understand-language)。

2. **模型的可解释性**：人们常说我们开始使用一项技术，然后才弄清楚它是如何工作的。例如，我们在真正理解湍流和空气动力学的一切之前就学会了驾驶飞机。同样，我们使用这些模型，我们真的不明白他们在学习什么或如何学习。对于这些工作，我强烈推荐[莉娜·沃伊塔的博客](https://web.archive.org/web/20230308023938/https://lena-voita.github.io/)。她对 `BERT`、`GPT` 和其他变压器模型的研究令人难以置信，是我们开始逆向工程这些模型如何工作的越来越多的工作的一个例子。

3. **一幅图像胜过千言万语**：变形金刚模型的一个有趣的潜在发展是[已经在进行一些工作](https://web.archive.org/web/20230308023938/https://openai.com/blog/dall-e/)将文本和视觉结合起来，使模型能够根据句子提示生成图像。类似地，卷积神经网络（`CNN`）一直是机器视觉的核心技术，直到最近，基于[变压器的模型](https://web.archive.org/web/20230308023938/https://ai.googleblog.com/2020/12/transformers-for-image-recognition-at.html)开始被用于该领域。这是一个令人兴奋的发展，因为视觉和文本的结合有可能改善这些模型的性能，而不是单独使用文本。正如我们前面提到的，最初的机器翻译模型已经演变成一种技术，似乎比人工智能的任何其他领域都更接近于实现一般智能的圣杯。仔细观察这个空间，它可能是目前人工智能最令人兴奋的领域。

## 结论

仅此而已。如果你做到了这一步，非常感谢你的阅读！我希望这篇文章能帮助您理解 `BERT` 和 Transformer 架构。

这确实是目前人工智能中最有趣的领域之一，所以我鼓励你继续探索和学习。您可以从我在本文中留下的各种不同的链接开始。

祝你的人工智能之旅好运！

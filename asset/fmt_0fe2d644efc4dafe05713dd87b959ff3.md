
如果我们能够使用实时反馈（人工或自动化）来评估生成的文本作为性能指标，甚至作为优化模型的损失函数，那会怎么样？你可能已经看到了这个趋势，因为这就是**基于反馈的强化学习**（RLHF 用于人类反馈，RLAIF 用于 AI 反馈）发挥作用的地方。通过采用强化学习方法，RLF 可以直接使用实时反馈来优化语言模型，使得在通用文本数据集上训练的模型能够更紧密地与细微的人类价值观对齐。

ChatGPT 是 RLHF（基于人类反馈的强化学习）的第一个显著应用之一，虽然 OpenAI 提供了一个令人印象深刻的 RLHF 解释，但它并没有涵盖所有内容，所以我会填补这些空白。

训练过程基本上可以分为三个核心步骤（如图 7.9 所示）：

![图片](img/07fig09.jpg)

**图 7.9** *基于强化学习的 LLM 训练的核心步骤包括预训练 LLM、定义和可能训练奖励模型，并使用该奖励模型从步骤 1 更新 LLM*。

1. **预训练语言模型** - 预训练语言模型涉及在大量文本数据集上训练模型，如文章、书籍和网站，甚至可以是精心挑选的数据集。在这个阶段，模型学习为通用语料库或服务于特定任务生成文本。这个过程有助于模型从文本数据中学习语法、句法和一定程度的语义。预训练期间使用的目标函数通常是交叉熵损失，它衡量预测标记概率与真实标记概率之间的差异。预训练使模型能够获得语言的基础理解，这可以后来针对特定任务进行微调。

2. **定义（可能训练）奖励模型** - 在预训练语言模型之后，下一步是定义一个可以用来评估生成文本质量的奖励模型。这涉及到收集人类反馈，如对不同文本样本的排名或评分，这些可以用来创建一个人类偏好数据集。奖励模型的目的是捕捉这些偏好，并且可以作为一个监督学习问题进行训练，其目标是学习一个将生成文本映射到表示文本质量的奖励信号（一个标量值）的函数。奖励模型作为人类评估的代理，在强化学习阶段用于指导微调过程。

3. **使用强化学习微调 LM** - 在预训练语言模型和奖励模型就绪后，最后一步是使用强化学习技术微调语言模型。在这个阶段，模型生成文本，从奖励模型接收反馈，并根据奖励信号更新其参数。目标是优化语言模型，使生成的文本与人类偏好紧密一致。在此背景下常用的强化学习算法包括近端策略优化（PPO）和信任区域策略优化（TRPO）。使用强化学习进行微调使模型能够适应特定任务，并生成更好地反映人类价值观和偏好的文本。

我们将在下一章中完整地执行这个过程，但为了设置这个相当复杂的过程，我首先将概述一个更简单的版本。在我们的版本中，我们将从货架上取一个预训练的 LLM（FLAN-T5），使用一个已经定义和训练的奖励模型，并真正专注于第 3 步——强化学习循环。

#### 我们的模式 - FLAN-T5

我们之前已经见过并使用过 FLAN-T5（如图 7.10 所示，图片来自 FLAN-T5 原始论文）了，所以这应该是一个复习的机会。FLAN-T5 是一个编码器-解码器模型（实际上是一个纯 Transformer 模型），这意味着它已经内置了训练好的交叉注意力层，并且它有像 GPT3.5、ChatGPT 和 GPT-4 那样进行指令微调的优势。我们将使用该模型的“小型”开源版本。

![图片](img/07fig10.jpg)

**图 7.10** *FLAN-T5 是一个经过指令微调并开源的编码器-解码器架构。*

在下一章中，我们将执行我们自己的指令微调版本，但到目前为止，我们将借用 Google AI 中的好人已经指令微调好的 LLM，并继续定义奖励模型。

#### 我们的奖励模型——情感和语法正确性

一个奖励模型必须接受一个 LLM（在我们的案例中是一个文本序列）的输出，并返回一个标量（单个数字）奖励，该奖励应从数值上表示对输出的反馈。这种反馈可以来自实际的人类，这将非常慢，或者可以来自另一个语言模型，甚至是一个更复杂的系统，该系统对潜在模型输出进行排名，并将这些排名转换为奖励。只要我们为每个输出分配一个标量奖励，它就是一个可行的奖励系统。

在下一章中，我们将做一些非常有趣的工作来定义我们自己的奖励模型，但现在我们再次依赖他人的辛勤工作，并使用以下预构建的 LLM：

![图片](img/square.jpg) 来自 `cardiffnlp/twitter-roberta-base-sentiment` LLM 的情感——目的是促进性质中立的摘要，因此这个模型的奖励将被定义为“中性”类的 logit 值

![图片](img/square.jpg) 来自 `textattack/roberta-base-CoLA` LLM 的“语法分数”——我们希望我们的摘要语法正确，因此使用这个模型的分数应该会促进易于阅读的摘要。奖励将被定义为“语法正确”类的 logit 值

我应该指出，通过选择这些分类器作为我们奖励系统的基础，我隐含地信任它们的性能。我查看了 HuggingFace 模型存储库中它们的描述，以了解它们的训练方式和可以找到的性能指标，但一般来说，要注意奖励系统在这个过程中起着重要作用，所以如果它们与您真正奖励文本序列的方式不一致，您可能会遇到一些麻烦。

可以在列表 7.5 中找到一段代码片段，该代码片段使用我们两个模型的 logit 权重和将生成的文本转换为分数（奖励）。

**列表 7.5** *定义我们的奖励系统*

```py
from transformers import pipeline

# Initialize the CoLA pipeline
tokenizer = AutoTokenizer.from_pretrained("textattack/roberta-base-CoLA")
model = AutoModelForSequenceClassification.from_pretrained("textattack/roberta-base-CoLA")
cola_pipeline = pipeline('text-classification', model=model, tokenizer=tokenizer)

# Initialize the sentiment analysis pipeline
sentiment_pipeline = pipeline('text-classification', 'cardiffnlp/twitter-roberta-base-sentiment')

# Function to get CoLA scores for a list of texts
def get_cola_scores(texts):
    scores = []
    results = cola_pipeline(texts, function_to_apply='none', top_k=None)
    for result in results:
        for label in result:
            if label['label'] == 'LABEL_1':  # Good grammar
                scores.append(label['score'])
    return scores

# Function to get sentiment scores for a list of texts
def get_sentiment_scores(texts):
    scores = []
    results = sentiment_pipeline(texts, function_to_apply='none', top_k=None)
    for result in results:
        for label in result:
            if label['label'] == 'LABEL_1':  # Neutral sentiment
                scores.append(label['score'])
    return scores

texts = [
    'The Eiffel Tower in Paris is the tallest structure in the world, with a height of 1,063 metres',
    'This is a bad book',
    'this is a bad books'
]

# Get CoLA and neutral sentiment scores for the list of texts
cola_scores = get_cola_scores(texts)
neutral_scores = get_sentiment_scores(texts)

# Combine the scores using zip
transposed_lists = zip(cola_scores, neutral_scores)

# Calculate the weighted averages for each index
rewards = [1 * values[0] +  0.5 * values[1] for values in transposed_lists]

# Convert the rewards to a list of tensors
rewards = [torch.tensor([_]) for _ in rewards]

## rewards are [2.52644997, -0.453404724, -1.610627412]
```

在准备好模型和奖励系统后，我们只需要引入一个最终的全新组件，我们的强化学习库：TRL。

#### Transformer 强化学习

Transformer 强化学习（TRL）是一个开源库，我们可以用它来使用强化学习训练 transformer 模型。该库与我们的最爱包：HuggingFace `transformers`集成。

TRL 库支持纯解码器模型，如 GPT-2 和 GPT-Neo（关于这一点将在下一章中详细介绍）以及序列到序列模型，如 FLAN-T5。所有模型都可以使用所谓的**近端策略优化**（PPO）进行优化。说实话，我不会在这本书中深入探讨它是如何工作的，但如果你好奇，这绝对是你应该查找的东西。TRL 在其 GitHub 页面上也有许多示例，如果你想看到更多应用。

图 7.11 展示了我们（目前）简化的 RLF 循环的高级过程。

![图片](img/07fig11.jpg)

**图 7.11** *我们的第一个基于反馈的强化学习循环使用预训练的 LLM（FLAN-T5）从预筛选的数据集和预构建的奖励系统中学习。在下一章中，我们将看到这个循环以更多的定制和严谨性执行。*

让我们通过一些代码来定义我们的训练循环，真正看到一些结果。

#### 强化学习训练循环

我们的 RL 微调循环有几个步骤：

1. 实例化**两个**版本的我们的模型：

a. 我们的“参考”模型，这是原始的 FLAN-T5 模型，它将永远不会更新**任何**时刻

b. 我们的“当前”模型，在每批数据更新后都会进行更新

2. 从一个来源（在我们的案例中，我们将使用从 HuggingFace 找到的新闻文章语料库）获取一批数据

3. 从我们的两个奖励模型中计算奖励，并将它们汇总成一个单一的标量（数字），作为两个奖励的加权总和

4. 将奖励传递给 TRL 包，它计算两件事：

a. 如何根据奖励系统稍微更新模型

b. 文本与参考模型生成的文本之间的差异程度（这通过我们两个输出的**KL-Divergence**来衡量。在这篇文章中，我们不会深入探讨这个计算，但简单来说，它衡量的是两个序列（在我们的案例中是两段文本）之间的差异，目的是不让输出偏离原始模型的生成能力太远。

5. TRL 从数据批次中更新“当前”模型，将任何内容记录到报告系统中（我喜欢免费的 Weights & Biases 平台），然后从头开始步骤！

这个训练循环可以在图 7.12 中可视化。

![图片](img/07fig12.jpg)

**图 7.12** *我们的强化学习训练循环有 4 个主要步骤：我们的 LLM 将生成输出，我们的奖励系统将分配一个标量奖励（正面表示好，负面表示坏），TRL 库将在进行任何更新之前考虑奖励和发散，然后最终 PPO 策略将更新 LLM。*

这个训练循环的一个片段在列表 7.6 中，整个循环定义在我们的代码仓库中。

**列表 7.6** *使用 TRL 定义我们的 RL 训练循环*


Analyze the tweet in terms of its sentiment. Depending on the sentiment, classify it as positive, neutral, or negative.

Tweet: "I'm seriously worried that super intelligent AI will be disappointed in humans."

Sentiment analysis(positive, neutral, negative): negative

Tweet: "I cannot wait for super intelligent AI to emerge and deepen our understanding of the Universe."

Sentiment analysis(positive, neutral, negative): positive

Tweet: "I think it is neither super likely nor super unlikely that the super intelligent AI will emerge one day."

Sentiment analysis(positive, neutral, negative): neutral

Tweet: "Super intelligent AI is going to be the most exciting discovery in human history."

Sentiment analysis(positive, neutral, negative):

输出结果：

```
positive
```

## 批量分类

在理解了使用 GPT-3 的少次分类之后，让我们深入探讨批量分类，它使你能够在单次 API 调用中批量分类输入样本，而不是每次 API 调用只分类一个示例。它适用于你希望一次性分类多个示例的应用程序，就像我们研究的推文情感分析任务一样，但分析的是连续几条推文。

与少次分类一样，你需要为模型提供足够的上下文以达到预期结果，但采用批量配置格式。在这里，我们使用批量配置格式中的各种示例定义了推文情感分类的不同类别（图 2-16 和 2-17）。然后我们要求模型分析下一批推文。

![](img/gpt3_0216.png)

###### 图 2-16\. 批量分类示例（第 1 部分）

![](img/gpt3_0217.png)

###### 图 2-17\. 批量分类示例（第 2 部分）

以下是我们的提示：

```
Analyze tweets in terms of their sentiment. Depending on their sentiment, 
classify them as positive, neutral, or negative.
Tweet: "I’m seriously worried that super intelligent AI will be disappointed in 
humans."
Sentiment analysis(positive, neutral, negative): negative
###
Tweet: "I cannot wait for super intelligent AI to emerge and deepen our 
understanding of the Universe."
Sentiment analysis(positive, neutral, negative): positive
###
Tweet: "I think it is neither super likely nor super unlikely that the super 
intelligent AI will emerge one day."
Sentiment analysis(positive, neutral, negative): neutral
###
Tweet: "Super intelligent AI is going to be the most exciting discovery in human 
history."
Sentiment analysis(positive, neutral, negative): positive
###

Tweet:
1\. "I'm seriously worried that super intelligent AI will be disappointed in 
humans."
2\. "I cannot wait for super intelligent AI to emerge and deepen our understanding 
of the Universe."
3\. "I think it is neither super likely nor super unlikely that the super 
intelligent AI will emerge one day."
4\. "Super intelligent AI is going to be the most exciting discovery in human 
history."
5\. "This is the latest report on the state of the AI"

Tweet sentiment:
1\. negative
2\. positive
3\. neutral
4\. positive
5\. neutral

Tweet:
1\. "I can't stand bad techno music"
2\. "This is a tweet"
3\. "I can't wait for going to the Moon!!!"
4\. "AI is super cute ❤️"
5\. "Got VERY ANGRY now!!! "
Tweet sentiment:
1.
```

输出结果：

```
1\. negative
2\. neutral
3\. positive
4\. positive
5\. negative
```

正如你所看到的，模型重新创建了批量情感分析格式并成功分类了推文。现在让我们继续看看它在命名实体识别任务中的表现。

## 命名实体识别

命名实体识别（NER）是一项信息提取任务，旨在将非结构化文本中提到的命名实体定位并分类到预定义的类别中，例如人名、组织、地点、时间表达式、数量、货币价值、百分比等。

NER 有助于使响应更加个性化和相关，但当前最先进的方法需要大量数据进行训练，然后才能开始预测。另一方面，GPT-3 可以开箱即用地识别人、地点和组织等通用实体，甚至不需要人类提供单个训练示例。

在下面的例子中，我们使用了`davinci-instruct-series`版本的模型，该模型在撰写本书时处于测试阶段，模型收集提示以训练和改进未来的 OpenAI API 模型。我们给它一个简单的任务：从示例电子邮件中提取联系信息。它在第一次尝试时就成功完成了任务（图 2-18）。

![](img/gpt3_0218.png)

###### 图 2-18\. NER 示例

以下是我们的输入：

```
Extract the name and mailing address from this email:

Shubham,

It was great to talk to you the other day!
I'm SO looking forward to start working on our book.

Here's my address 1307 Roosevelt Street, San Francisco CA 94107

Best,
Sandra Kublik

Name and mailing address:
```

输出结果：

```
Sandra Kublik
1307 Roosevelt Street, San Francisco CA 94107
```

## 文本摘要

*文本摘要*是一种生成冗长文本简洁而准确摘要的技术，同时专注于传达有用信息的部分，而不丢失整体含义。基于 GPT-3 的文本摘要旨在将冗长的 tl;dr^(2)文本转换为其精简版本。此类任务通常难以手动完成且成本高昂。使用 GPT-3，只需一次输入和几秒钟！

NLP 模型可以被训练来理解文档，并在生成摘要文本之前识别传达重要事实和信息的部分。然而，此类模型需要大量训练样本才能学习上下文并开始对未见过的输入进行摘要。

GPT-3 的抽象式摘要生成是解决信息提取问题的关键。通过生成摘要而不仅仅是提取关键信息，GPT-3 能够提供对文本更全面、更准确的理解。它采用零样本或少样本方法进行文本摘要，使其适用于多种用例。使用 GPT-3 时，根据您的用例，有多种方式可以对文本进行摘要：基本摘要、单行摘要或年级水平摘要。让我们快速了解一下这些方法。

大多数情况下，模型能够以评论摘要的形式生成不错的结果，但有时它会根据先前的上下文输出不相关的结果。为了避免得到不需要的结果，您可以将“best of”参数设置为 3，这将始终为您提供 API 生成的三个结果中最好的一个。在图 2-19 所示的示例中，经过几次尝试和轻微的参数调整，我们得到了不错的结果。

![](img/gpt3_0219.png)

###### 图 2-19\. 文本摘要示例

这是我们的提示：

```
The problem is that when it works, it works, but when it doesn't, it really 
doesn't. Luckily, the game's low points like the horrible binary stealth system 
and the bugs and lack of QoL are either fixable or vastly outweighed by the good 
bits, and the overall tally still ends up being much higher than the average of 
many other games out there. That's helped a lot by the moment-to-moment gameplay, 
which pays off just as much as the story beats; the movement system lets you 
climb almost any short object, vehicles are weighty to drive, and have fantastic 
interior and exterior designs, and guns feel properly loud and heavy. Its story
and narrative kept me glued to the screen, and everything – from sex scenes
and romance options to Keanu Reeves trying to kill you or help you throughout
the game – are remarkably well done. Cyberpunk 2077 is a game crafted with love, 
and it shows.
tl;dr:
```

输出结果：

```
Cyberpunk 2077 is a game crafted with love, and it shows. The story is great, 
the gameplay is great, the worldbuilding is great. It's not perfect by any means, 
but it's still one of the best games I've played in years. 
The Good: 
- Great story and characters 
- Amazing worldbuilding 
- Excellent gunplay and movement system 
The Bad: 
- Binary stealth system (sometimes you're seen no matter what) - Bugs
```

由于许多人每天花数小时阅读和撰写电子邮件，对它们进行摘要是 GPT-3 的一个广泛期望的用例。让我们看看 GPT-3 如何将一封三段式的电子邮件摘要成一句简洁的话（图 2-20）。

![](img/gpt3_0220.png)

###### 图 2-20\. 电子邮件摘要示例

为了达到预期的结果，我们粘贴了完整的电子邮件，然后简单地在末尾添加了“one-sentence summary:”。我们还包含了一个“.”停止序列，告诉模型在生成单句摘要后应停止。

我们的提示：

```
Hey Greg,

We are Sandra and Shubham. We are the co-authors of a GPT-3 based book that 
aims to be a go-to manual for API users. It will provide the readers with the 
knowledge to get started with GPT-3 as well as the context of the growing 
ecosystem surrounding it. The book will be released by O'Reilly publishing 
house by early 2022.

We'd like to connect and explore the possibility of collaboration with OpenAI 
to evangelize access to API for people from all backgrounds and enable them to 
build exciting new solutions using GPT-3\. We would appreciate your input to 
ensure we accurately represent OpenAI's stance on GPT-3 and inform our readers 
on the upcoming advancements/features of the API.

It will be great if we can catch up sometime this week to discuss it further?

Best,
S&S
one-sentence summary:
```

输出结果：

```
We're writing a book on GPT-3 and would like to connect with OpenAI to get a 
better understanding of the API and the future developments.
```

## 文本生成

在 GPT-3 推出之前，人们普遍认为 AI 模型能够与人类进行简短的对话，回答特定问题或处理特定任务。然而，这些模型还不够复杂，无法处理复杂的文本生成任务，一旦遇到复杂或抽象的内容，它们就会开始偏离对话。

在复杂的自然语言生成领域，GPT-3 颠覆了语言模型仅限于简单任务的观念。文本生成是 GPT-3 最大的优势。它能够生成几乎与人类撰写的文本无法区分的文本内容。GPT-3 在训练数据集上使用数十亿个单词进行训练，以响应各种提示生成文本。根据 OpenAI 的数据，它平均每天生成 45 亿个单词。

在接下来的两个示例中，我们尝试使用 GPT-3 为个人生产力应用初创公司和社交媒体帖子创建内容。我们只给模型最少的上下文，它在第一次尝试时就生成了图 2-21 和 2-22 中的许多回复。

### 文章生成

![](img/gpt3_0221.png)

###### 图 2-21\. 文章生成示例

我们的提示：

```
Here are the top 5 tips for personal productivity.
```

输出结果：

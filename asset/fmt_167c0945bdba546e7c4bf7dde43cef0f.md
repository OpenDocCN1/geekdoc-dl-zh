
# 使用Python中的Transformer进行文本生成

学习如何借助Huggingface transformers库，使用GPT-2和GPT-J transformer模型在Python中生成任何类型的文本。

文本生成是使用机器学习自动生成文本的任务，其目标是使生成的文本无法被区分是人类还是机器所写。它也广泛应用于各种现实世界应用中的文本建议和补全。

近年来，许多基于Transformer的模型在此任务上表现出色。其中最著名的是[GPT-2](https://huggingface.co/gpt2)模型，它在海量无监督文本上训练，能够生成相当令人印象深刻的文本。

另一个重大突破出现在OpenAI发布[GPT-3论文](https://arxiv.org/abs/2005.14165)及其能力展示时，该模型规模巨大，比其前一版本（GPT-2）大1400多倍。

不幸的是，我们无法使用[GPT-3](https://openai.com/blog/gpt-3/)，因为OpenAI没有发布模型权重，即使发布了，我们普通人也无法拥有能够将模型权重加载到内存中的机器，因为它实在太大了。

幸运的是，[EleutherAI](https://www.eleuther.ai/)通过发布[GPT-J模型](https://huggingface.co/EleutherAI/gpt-j-6B)在模仿GPT-3能力方面做得非常出色。GPT-J模型拥有60亿参数，由28层组成，维度为4096，它在[The Pile数据集](https://pile.eleuther.ai/)上进行了预训练，这是由EleutherAI自己创建的大规模数据集。

The Pile数据集是一个超过825GB的庞大数据集，包含22个子数据集，包括维基百科英文版（6.38GB）、GitHub（95.16GB）、Stack Exchange（32.2GB）、ArXiv（56.21GB）等。这解释了GPT-J令人惊叹的性能，希望你能在本教程中体验到。

在本指南中，我们将使用Huggingface Transformers库在Python中使用GPT-2以及EleutherAI模型进行文本生成。

下表显示了一些有用的模型及其参数数量和大小，我建议你选择环境中内存能容纳的最大模型：

| 模型 | 参数数量 | 大小 |
|---|---|---|
| gpt2 | 124M | 523MB |
| EleutherAI/gpt-neo-125M | 125M | 502MB |
| EleutherAI/gpt-neo-1.3B | 1.3B | 4.95GB |
| EleutherAI/gpt-neo-2.7B | 2.7B | 9.94GB |
| EleutherAI/gpt-j-6B | 6B | 22.5GB |

EleutherAI/gpt-j-6B模型大小为22.5GB，因此请确保你拥有至少超过22.5GB的内存才能对该模型进行推理。好消息是，使用高内存选项的Google Colab对我来说是可行的。如果你无法加载那么大的模型，可以尝试其他较小的版本，例如EleutherAI/gpt-neo-2.7B或EleutherAI/gpt-neo-1.3B。我们将在本教程中使用的模型是上表中高亮显示的那些。

请注意，这与使用DialoGPT等模型生成AI聊天机器人对话不同。如果你想要那方面的内容，我们有一个教程，请务必查看。

让我们开始吧，安装transformers库：

```bash
$ pip install transformers
```

在本教程中，我们将只使用`pipeline` API，因为它对于文本生成来说已经足够了。

让我们从标准的GPT-2模型开始：

```python
from transformers import pipeline

# download & load GPT-2 model
gpt2_generator = pipeline('text-generation', model='gpt2')
```

首先，让我们使用GPT-2模型，通过从排名前50的候选词中采样来生成3个不同的句子：

```python
# generate 3 different sentences
# results are sampled from the top 50 candidates
sentences = gpt2_generator("To be honest, neural networks",
do_sample=True, top_k=50, temperature=0.6, max_length=128,
num_return_sequences=3)

for sentence in sentences:
    print(sentence["generated_text"])
    print("="*50)
```

输出：

```
Setting `pad_token_id` to `eos_token_id`:50256 for open-end generation.

To be honest, neural networks are still not very powerful. So they can't perform a lot of complex tasks like predicting the future — and they can't do that. They're just not very good at learning.

Instead, researchers are using the deep learning technology that's built into the brain to learn from the other side of the brain. It's called deep learning, and it's pretty straightforward.

For example, you can do a lot of things that are still not very well understood by the outside world. For example, you can read a lot of information, and it's a lot easier to understand what the person

========================================

To be honest, neural networks are not perfect, but they are pretty good at it. I've used them to build a lot of things. I've built a lot of things. I'm pretty good at it.

When we talk about what we're doing with our AI, it's kind of like a computer is going to go through a process that you can't see. It's going to have to go through it for you to see it. And then you can see it. And you can see it. It's going to be there for you. And then it's going to be there for you to see it

========================================

To be honest, neural networks are going to be very interesting to study for a long time. And they're going to be very interesting to read, because they're going to be able to learn a lot from what we've learned. And this is where the challenge is, and this is also something that we've been working on, is that we can take a neural network and make a neural network that's a lot simpler than a neural network, and then we can do that with a lot more complexity.

So, I think it's possible that in the next few years, we may be able to make a neural network that

========================================
```

我将`top_k`设置为50，这意味着我们选择概率最高的50个词汇标记进行过滤，我们还将`temperature`降低到0.6（默认为1），以增加选择高概率标记的概率，将其设置为0等同于[贪心搜索](即选择最可能的标记)。

请注意，第三个句子被截断且未完成，你可以随时增加`max_length`以生成更多标记。

通过将输入文本传递给`TextGenerationPipeline`(pipeline对象)，我们将参数传递给 `model.generate()` 方法。因此，我强烈建议你查阅 [model.generate() 参考文档](https://huggingface.co/docs/transformers/main_classes/text_generation#transformers.GenerationConfig) 中的参数，以进行更自定义的生成。我还建议你阅读[这篇博文](https://huggingface.co/blog/how-to-generate)，它解释了该方法提供的大部分解码技术。

现在我们已经探索了 GPT-2，是时候深入了解迷人的 GPT-J 了：

### 下载并加载 GPT-J 模型！其大小为 22.5GB

```python
gpt_j_generator = pipeline('text-generation', model='EleutherAI/gpt-j-6B')
```

模型大小约为 22.5GB，请确保你的环境能够将模型加载到内存中。我使用的是 Google Colab 上的高内存实例，运行得相当好。然而，生成句子可能需要一些时间，特别是当你传递一个较高的 `max_length` 值时。

让我们传递相同的参数，但使用不同的提示：

### 使用 TOP-K 采样生成句子

```python
sentences = gpt_j_generator("To be honest, robots will", do_sample=True, top_k=50, temperature=0.6, max_length=128, num_return_sequences=3)

for sentence in sentences:
    print(sentence["generated_text"])
    print("="*50)
```

### 输出：

```
Setting `pad_token_id` to `eos_token_id`:50256 for open-end generation.

To be honest, robots will never replace humans.

The reason is simple: We humans are far more complex than the average robot.
```

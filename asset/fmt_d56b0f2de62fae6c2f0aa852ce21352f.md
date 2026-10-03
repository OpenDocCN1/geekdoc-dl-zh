
# Microsoft 365 CoPilot

Microsoft 365 CoPilot可以分析Excel电子表格中的数据，在PowerPoint中插入AI生成的图像，并生成求职信草稿。微软还将Microsoft 365 CoPilot集成到其一些现有产品中，例如Loop和OneNote。

根据以下文章，微软打算对Office 365 Copilot每月收费30美元：

https://www.extremetech.com/extreme/microsoft-to-charge-30-per-month-for-ai-powered-office-apps

Copilot在2022年底被逆向工程，此处有描述：

https://thakkarparth007.github.io/copilot-explorer/posts/copilot-internals

以下文章向您展示如何创建一个使用NextJS、React和CoPilot的GPT-3应用程序：

https://github.blog/2023-07-25-how-to-build-a-gpt-3-app-with-nextjs-react-and-github-copilot/

## Codex (OpenAI)

OpenAI Codex 是一个基于 GPT3 微调的大型语言模型，能够根据文本生成代码。事实上，Codex 为 GitHub Copilot（在前一节中讨论过）提供支持。Codex 是在超过 150GB 的 Python 代码上训练的，这些代码来自超过 5000 万个 GitHub 仓库。

根据 OpenAI 的说法，Codex 的主要目的是加速人类编程，它能够完成近 40% 的请求。Codex 在为解决较简单任务生成代码方面往往表现相当出色。访问 Codex 主页以获取更多信息：https://openai.com/blog/openai-codex

## Apple GPT

2023 年年中，苹果公司宣布了 Apple GPT，这是 OpenAI 的 ChatGPT 的竞争对手。预计实际发布日期为 2024 年。“Apple GPT”是当前产品的名称，旨在与 Google Bard、OpenAI ChatGPT 和 Microsoft Bing AI 竞争。

简而言之，大型语言模型 PaLM 2（在下一节中讨论）为 Google Bard 提供支持，GPT-4 为 ChatGPT 以及 Bing Chat 提供支持，而 Ajax 则为 Apple GPT 提供支持。Ajax 基于 Google 的 Jax，而 Ajax 这个名字是一个巧妙的组合（“Apple Jax？”也许是？）

## PaLM-2

路径语言模型 (PaLM-2) 是 PaLM（约 2022 年）的后续版本。PaLM-2 为 Bard 提供支持，它也是 GPT-4 的直接竞争对手。相比之下，PaLM 包含 5400 亿参数，而 PaLM-2 很可能是一个更大的大型语言模型（后者的细节尚未公开）。

PaLM-2 提供了四个子模型，分别称为 Gecko、Otter、Bison 和 Unicorn（从小到大）。PaLM-2 在超过 100 种人类语言以及 Fortran 等编程语言上进行了训练。此外，PaLM-2 已部署到众多 Google 产品中，包括 Gmail 和 YouTube。

### Med-PaLM M

除了上一节列出的四个子模型外，Med-PaLM 2（Med-PaLM 的后续版本）是一个能够回答医学问题的大型语言模型，可在此处访问：http://sites.research.google/med-palm/

Med-PaLM 的后续版本是 Med-PaLM M，有关此大型语言模型的详细信息可在此处访问：https://arxiv.org/abs/2307.14334

一篇直接比较 PaLM 2 和 GPT-4 性能基准的文章可在此处访问：

https://www.makeuseof.com/google-palm-2-vs-openai-gpt-4/

总而言之，PaLM-2 拥有强大的功能集，绝对是 GPT-4 的重要竞争对手。

## Claude 2

Anthropic 创建的大型语言模型 Claude 2 不仅可以回答关于特定主题的查询，还可以执行涉及多个文档的搜索、总结文档、创建文档和生成代码。

Claude 2 是 Anthropic 前代产品 Claude 1.3 的改进版，它可以摄取整本书籍，并根据用户的提示生成代码。事实上，Claude 2 在竞争功能方面似乎与其竞争对手 ChatGPT 和 GPT-4 相当。

此外，Claude 2 支持 100,000 个令牌的上下文窗口。而且，Claude 2 是在 2023 年初的数据上训练的，而 ChatGPT 是在 2021 年之前的数据上训练的。然而，Claude 2 无法搜索网络（不像其竞争对手 GPT-4）。请持续关注 Anthropic，您可能会在大型语言模型领域看到更多好消息。

## LLAMA-2

大型语言模型 Meta AI (LlaMa 2) 是 Meta 的一个开源微调大型语言模型，仅在公共数据上训练，在 AI 社区引起了很大轰动。LlaMa-2 提供了三个模型（70 亿、130 亿和 700 亿参数），在预训练步骤中使用了比许多其他大型语言模型更多的数据。LlaMa-2 经过优化以提供更快的推理速度，并且比其他大型语言模型提供更长的上下文长度（4K）。

此外，LLaMa-2-Chat 大型语言模型表现出色：在某些情况下，其质量接近于高性能大型语言模型（如 ChatGPT 和 GPT-4）的质量。与 GPT-4 相比，LlaMa-2 更用户友好，并且在文本写作方面提供更好的结果。另一方面，GPT-4 更擅长生成代码等任务。

### 如何下载 LlaMa-2

Llama-2 为社区使用和商业使用提供了宽松的许可，Meta 已将代码以及预训练模型和微调模型公开提供。

有几种方法可以下载 Llama-2，首先从 Meta 的此链接开始，您需要提供一些信息（姓名、国家/地区和所属机构）：

https://ai.meta.com/llama/

另一种访问 70 亿、130 亿和 700 亿模型演示的方式是通过以下链接：

https://huggingface.co/spaces/huggingface-projects/llama-2-7b-chat

https://huggingface.co/spaces/huggingface-projects/llama-2-13b-chat

https://huggingface.co/spaces/ysharma/Explore_llamav2_with_TGI

第三种访问 Llama-2 的方式是通过 Hugging Face 的以下链接：

https://huggingface.co/blog/llama2

如果您有兴趣在笔记本电脑上训练 Llama-2，有关操作的更多详细信息可在此处访问：https://blog.briankitano.com/llama-from-scratch/

### LLaMa-2 架构特性

本节仅包含 LLaMa-2 一些重要区分特性的高级列表，如下所示：

- 仅解码器大型语言模型（第 3 章）
- 更好的预训练
- 改进的模型架构
- SwiGLU 激活函数
- 不同的位置嵌入（第 4 章）
- 分组查询注意力 (GQA)
- 幽灵注意力 (GAtt)
- RLHF 和 PPO（第 5 章）
- BPE SentencePiece 分词器
- 修改的归一化步骤

大多数大型语言模型包含原始 Transformer 架构中的层归一化。相比之下，LLaMA 使用了一种简化的替代方案，涉及均方根层归一化（也称为 RMSNorm）。RMSNorm 在训练稳定性和泛化方面都取得了改进的结果。

尽管 SwiGLU 在计算上比原始 Transformer 架构中的 ReLU 激活函数更昂贵，但 SwiGLU 实现了更好的性能。

请注意，RLHF 在第 5 章中讨论，该章还包括对 TRPO 和 PPO 的简要描述。有关如何在三个任务上微调 LLaMa-2 的详细描述，请导航到以下链接：

https://www.anyscale.com/blog/fine-tuning-llama-2-a-comprehensive-case-study-for-tailoring-models-to-unique-applications

### 微调 LLaMa-2

尽管 LLaMa-2 是其前身 LLaMa 的改进版，但您可以通过对此大型语言模型进行一些微调来进一步提高 Llama-2 的性能。

https://medium.com/@murtuza753/using-llama-2-0-faiss-and-langchain-for-question-answering-on-your-own-data-682241488476

以下文章向您展示如何在 Google Colaboratory 笔记本中微调 LLaMa-2：

https://towardsdatascience.com/fine-tune-your-own-llama-2-model-in-a-colab-notebook-df9823a04a32

以下文章描述了如何使用 MonsterAPI（也在文章中讨论过）在五个步骤中微调 LLaMa-2：

https://blog.monsterapi.ai/how-to-fine-tune-llama-2-llm/

以下链接描述了如何在 Google Colaboratory 中访问 LLaMa-2：

https://levelup.gitconnected.com/harnessing-the-power-of-llama-2-using-google-colab-2e1dedc2d1d8

## GPT-5 何时可用？

在本书付印时，尚无关于 GPT-5 状态的官方信息，也就是说一切都是推测性的。2023 年初，OpenAI 首席执行官 Sam Altman 表示，GPT-5 “没有官方计划”。

然而，在 2023 年年中，OpenAI 为 GPT-5 申请了专利，其中包含一些关于 GPT-5 功能的高级细节。一些人推测 GPT-5 将是 GPT-4 的更强大版本，而另一些人则认为申请专利可能只是 OpenAI 为了确保 GPT-5 这个名称。

无论申请专利的动机如何，GPT-4 都面临着来自多家公司的激烈竞争。因此，OpenAI 极有可能发布 GPT-5，也许在 2023 年底之前。关于模型大小，请记住 GPT-3 有 1750 亿参数，一些人推测 GPT-4 有 10 万亿参数，这意味着 GPT-4 大约比 GPT-3 大 60 倍。GPT-5 同样的规模增长似乎不太可能，因为那样 GPT-5 将包含 600 万亿参数。

另一种可能性是 GPT-4 基于 MoE（混合专家）方法，涉及多个组件。例如，GPT-4 可能是 8 个组件的组合，每个组件包含 2.2 亿参数，因此 GPT-4 将包含 1.76 万亿参数。

请记住，训练像 GPT-4 这样的大型语言模型成本非常高，并且需要巨大的数据集用于预训练步骤。无论 GPT-5 的最终大小如何，训练过程都可能涉及巨大的成本。

## 总结

本章首先讨论了 OpenAI 的 ChatGPT 及其一些功能。此外，您还将了解 ChatGPT 的一些竞争对手，例如 Anthropic 的 Claude-2。

接下来，您了解了 OpenAI 的 GPT-4，它为 ChatGPT 提供支持，以及它的一些功能。然后您了解了 GPT-4 的一些竞争对手，例如 Llama-2 (Meta) 和 Bard (Google)。

# 第六章

## CHATGPT 与 PYTHON 代码

本章包含使用 ChatGPT 执行各种 Python 任务的示例，从为简单计算器生成 Python 代码，到生成计算投掷两个或更多骰子所涉及概率的代码。

请记住，本章中的所有代码示例均由 ChatGPT 生成。尽管清单 6.10 中的 asyncio 示例在执行时出现错误，但 ChatGPT 提供了调试建议，最终促成了清单 6.11 中所示代码的成功执行。与 ChatGPT 的完整调试“会话”大约有三页，它在清单 6.10 之后完整展示。确实，这个代码示例向您展示了 ChatGPT 的卓越能力。

另一点说明：第五章详细介绍了 ChatGPT 和 GPT-4，如果您愿意，可以在阅读本章之前先阅读那一章，但这对于理解本章内容并非必需。

本章的第一部分从一个生成简单数字计算器的示例开始，您可以通过提供额外功能（例如支持三角函数）来扩展它。本节还包含用于处理文本文件和抓取网站的 Python 代码。

本章的第二部分包含用于创建基本聊天机器人以及执行数据可视化的 Python 代码。此外，您将学习如何使用 Pandas 生成随机数。

本章的第三部分向您介绍斐波那契数、OOP（面向对象编程）、异步编程以及如何在 Python 中使用 requests 库。

本章的第四部分向您展示如何使用 PIL 处理图像、如何处理异常，以及 Python 中生成器和装饰器的介绍。本章的最后一节向您展示如何计算投掷两个、三个或四个公平骰子时获得特定数字的概率。

### 简单计算器

清单 6.1 显示了 ChatGPT 生成的 `simple_calculator.py` 的内容，这是一个基本的计算器。

**清单 6.1：simple_calculator.py**

```python
def calculator(a, b, operation):
    if operation == 'add':
        return a + b
    elif operation == 'subtract':
        return a - b
    elif operation == 'multiply':
        return a * b
    elif operation == 'divide':
        if b == 0:
            return "Cannot divide by zero!"
        return a / b
    else:
        return "Invalid operation"

# Usage
result = calculator(5, 3, 'add')
print(result)  # Output: 8
```

清单 6.1 以一个 Python 函数开始，该函数处理两个整数 `a` 和 `b` 以及一个算术运算符。代码由一系列 `if/elif` 语句组成，用于对数字 `a` 和 `b` 执行加、减、乘或除运算，前提是运算符的值分别为 `add`、`subtract`、`multiply` 和 `divide`。如果运算符不在此列表中，则向程序的主部分返回一条消息。清单 6.1 的最后部分使用数字 `3` 和 `5` 以及运算符 `add` 调用 `calculate()` 函数。

如您所见，没有进行错误检查以确保 `a` 和 `b` 都是数值，也没有检查运算符以确保它始终由小写字母组成。启动清单 6.1 中的代码，您将看到其输出值为 `8`。

### 简单文件处理

清单 6.2 显示了 ChatGPT 生成的 `file_handling.py` 的内容，用于从文件读取内容，然后将新内容写入不同的文件。

**清单 6.2：file_handling.py**

```python
def read_file(file_path):
    with open(file_path, 'r') as file:
        return file.read()

def write_to_file(file_path, content):
    with open(file_path, 'w') as file:
        file.write(content)

# Usage
content = read_file('source.txt')
write_to_file('destination.txt', content)
```

清单 6.2 以两个 Python 函数 `read_file()` 和 `write_to_file()` 开始，它们分别读取文件内容和将文本写入文件。

函数 `read_file()` 调用 `open()` 函数以只读模式打开文本文件，然后通过 `file.read()` 代码片段返回文件内容。

函数 `write_to_file()` 调用 `open()` 函数以只写模式打开文本文件，然后将 `content` 的内容写入文件。清单 6.2 的最后部分使用文件名 `source.txt` 调用 `read_file()` 函数，然后使用文件 `source.txt` 的内容调用 `write_to_file()` 函数。

请注意此代码示例的几个细节。首先，没有错误处理来检查文件 `destination.txt` 的路径是否存在，或者处理路径有效但文件不存在的情况。其次，代码没有检查文件 `destination.txt` 是否具有写入权限。

创建一个名为 `source.txt` 的文件，并在此文件中放置一些文本。接下来，启动清单 6.2 中的代码，然后确认 `destination.txt` 包含与文件 `source.txt` 相同的文本。

### 简单网页抓取

清单 6.3 显示了 ChatGPT 生成的 `web_scraping.py` 的内容，用于执行网页抓取。确保您已安装库 `BeautifulSoup` 和 `requests`，您可以从命令行执行以下操作：

```
pip3 install bs4
pip3 install requests
```

**清单 6.3：web_scraping.py**

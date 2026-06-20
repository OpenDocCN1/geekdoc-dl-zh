
![](img/title_page.png)

![面向 Python 开发者的 OpenAI GPT](img/title_page.png)

# 面向 Python 开发者的 OpenAI GPT

## 利用 GPT-4、Whisper、Weaviate 等技术构建 AI 驱动应用的艺术与科学

### Aymen El Amri @eon01

本书可在 [`leanpub.com/openaigptforpythondevelopers`](http://leanpub.com/openaigptforpythondevelopers) 购买

本版本发布于 2024-02-14

![出版商标志](img/leanpub-logo.png)

*   *   *   *   *

这是一本 [Leanpub](https://leanpub.com) 图书。Leanpub 通过精益出版流程赋能作者和出版商。[精益出版](https://leanpub.com/manifesto) 是指使用轻量级工具和多次迭代来发布进行中的电子书，以获取读者反馈，不断调整直到找到合适的书籍，并在完成后建立影响力。

*   *   *   *   *

© 2023 - 2024 Aymen El Amri @eon01

# 目录

# 指南

1.  开始阅读

# 前言

当被问及我的职业时，我常常发现很难给出一个简单的答案。随着时间的推移，我的职业生涯引领我走过了各种道路和角色。作为一个对学习和探索新事物充满热情的人，我有机会在众多领域工作过。

我曾在软件开发、广告、营销、网络与电信、系统管理、培训、技术写作、计算机维修以及其他领域工作过。我一直被学习更多知识、拓展视野的渴望所驱动。随着我学习新技术、结识新朋友、探索新概念，我的思维变得更加开放，视野也更加开阔。我开始看到以前从未注意到的联系和可能性。

我学得越多，就越渴望去教，有时甚至是免费教学。我珍惜当有人终于理解了他们一直为之奋斗的概念的那一刻。作为一个内心深处的教师，我一直很享受分享我的知识。

这正是激励我撰写本指南的原因。

在撰写本指南时，我不断考虑其未来的读者。我的目标是为 Python 开发者创建一个易于理解、易于遵循的关于 NLP、GPT 及相关主题的指南，即使他们在这些领域的知识有限。我的目标是提供实用的信息，让读者能够用来构建自己的智能系统，而`无需花费数年时间学习这些概念背后的理论`。

在这本实用的、动手实践的指南中，我分享了我对 OpenAI AI 模型（特别是 GPT-3 和 GPT-4）以及其他模型的知识和经验。我解释了 Python 开发者如何利用它们为新的或现有的应用程序添加智能功能。

本指南设计为分步手册，涵盖了使用 AI/ML 和 OpenAI 模型的基本概念和技术，提供了一种动手实践的学习方法。

我的收件箱总是满满的，因为我收到了大量的电子邮件。然而，最有价值的邮件来自那些发现我的在线指南和课程有用的读者。请随时通过 aymen@faun.dev 联系我，分享您的感言——我很乐意听到您的声音。

希望您喜欢阅读本指南，就像我喜欢撰写它一样。

## 关于作者

Aymen El Amri 是一位作家、企业家、培训师和多才多艺的软件工程师。他在技术领域担任过各种角色、职责和项目，包括 DevOps 与云原生、云架构、Python、NLP、数据科学等。

Aymen 培训了数千名软件工程师，并撰写了多本书籍和课程，被成千上万的其他开发者和软件工程师阅读。

他的教学方法注重实践，致力于将复杂的概念简化为易于理解的语言，并提供能与受众产生共鸣的真实世界示例。

他创立了 [FAUN](https://faun.dev/)、[eralabs](https://eralabs.io/) 和 [Marketto](https://marketto.dev/) 等项目。您可以在 [Twitter](https://twitter.com/@eon01) 和 [Linkedin](https://www.linkedin.com/in/elamriaymen/) 上找到 Aymen。

# OpenAI 与 ChatGPT 的故事

2015 年 12 月，一群才华横溢的人才为了一个共同的目标团结起来：培育和发展有益于全人类的友好人工智能。

[Sam Altman](https://en.wikipedia.org/wiki/Sam_Altman)、[Elon Musk](https://en.wikipedia.org/wiki/Elon_Musk)、[Greg Brockman](https://en.wikipedia.org/wiki/Greg_Brockman)、[Reid Hoffman](https://en.wikipedia.org/wiki/Reid_Hoffman)、[Jessica Livingston](https://en.wikipedia.org/wiki/Jessica_Livingston)、[Peter Thiel](https://en.wikipedia.org/wiki/Peter_Thiel)、亚马逊网络服务（AWS）、Infosys 和 YC Research 宣布成立 OpenAI，并承诺为该计划投入超过 10 亿美元。该组织宣布其意图通过公开其专利和研究成果，与其他机构和研究人员“自由合作”。

OpenAI 总部位于旧金山教会区的先锋大厦。2016 年 4 月，OpenAI 推出了“OpenAI Gym”的公开测试版，这是一个用于强化学习研究的平台。2016 年 12 月，OpenAI 发布了“[Universe](https://openai.com/blog/universe/)”，这是一个旨在衡量和训练 AI 在各种游戏、网站和其他应用程序中通用智能的软件平台。

2018 年，Elon Musk 辞去了董事会席位，理由是与特斯拉用于自动驾驶汽车的 AI 开发存在“潜在的未来利益冲突”，但继续以捐赠者的身份支持该组织。2019 年，OpenAI 从非营利组织转型为有上限的营利性实体，利润上限设定为任何投资的 100 倍。该公司向其员工分配了股权，并与微软建立了合作关系，微软宣布向该公司投资 10 亿美元。OpenAI 随后宣布计划将其技术进行商业授权。

2020 年，OpenAI 发布了 GPT-3，这是一个在互联网上数万亿词汇上训练的语言模型。他们还宣布，一个相关的 API（简称为“the API”）将成为其第一个商业产品的基础。GPT-3 旨在用自然语言回答问题，但它也可以在语言之间进行翻译并生成连贯的即兴文本。2021 年，OpenAI 推出了 DALL-E，这是一个能够根据自然语言描述生成数字图像的深度学习模型。

快进到 2022 年 12 月，OpenAI 在推出 ChatGPT 的免费预览版后获得了广泛的媒体报道。据 OpenAI 称，该预览版在头五天内就吸引了超过一百万的注册用户。路透社在 2022 年 12 月援引匿名消息人士的话预测，OpenAI 2023 年的收入为 2 亿美元，2024 年为 10 亿美元。截至 2023 年 1 月，该公司正在讨论一轮融资，估值将达到 290 亿美元。

这就是 OpenAI 的简短历史，它是一个由营利性 OpenAI LP 及其母公司非营利性 OpenAI Inc. 组成的人工智能研究实验室。

在该公司发布广受欢迎的 ChatGPT 之前，大多数人并不知道 OpenAI。

ChatGPT 的主要目的是模仿人类行为并与人们进行自然对话。然而，这个聊天机器人可以根据与不同用户的对话进行学习和自我教学。这个 AI 具有对话能力，可以编写教程和代码、创作音乐并执行其他任务。正如用户所展示的，ChatGPT 的用例相当多样且潜力无限。有些用例是创造性的（例如，写一首说唱歌曲），有些是恶意的（例如，生成恶意代码或命令），还有一些是面向业务的（例如，SEO、内容营销、电子邮件营销、冷邮件和业务效率）。

ChatGPT，代表 `G`enerative `P`re-trained `T`ransformer，建立在 OpenAI 的 GPT 系列大型语言模型（LLMs）之上。该聊天机器人使用监督学习和强化学习技术进行了微调。




GPT-3 是 ChatGPT 的基础，在 2022 年 3 月 15 日发布了 GPT-3.5，随后在 2023 年 3 月 14 日发布了 GPT-4。ChatGPT 是一个利用 GPT-3.5 和 GPT-4 的项目，并添加了网络界面、记忆功能以及更多用户友好的特性。阅读本指南后，你将能够构建自己的聊天机器人，甚至可能比 ChatGPT 更好，因为你可以根据自己的特定需求进行定制。

你可能见过比较 GPT 两个版本的图表，显示了 GPT-3（1750 亿）和 GPT-4（100 万亿）的参数数量。

![](img/intro.png)

GPT-3 对比 GPT-4

奥特曼称这张广为流传的插图是“完全胡扯”。

> “关于 GPT-4 的谣言满天飞，真是荒谬。我不知道这些都从哪儿来的。人们这是在自找失望，而且他们肯定会失望。这种炒作就像……我们并没有真正的通用人工智能（AGI），而这正是人们对我们的期望。”

互联网上充斥着谣言、猜测和低质量的内容。即使在人工智能领域也是如此。你可能遇到过无数教程和书籍，承诺教你如何使用 OpenAI GPT 模型，结果发现只是从网上复制粘贴的提示词集合。本指南则不同。学习如何使用 OpenAI 模型，并不是要你有一份提示词速查表；而是要理解这些模型背后的原理和技术，如何利用它们构建你的应用程序，以及它们如何与你现有的系统和其他 AI/ML 工具集成。

目前，许多项目正利用 OpenAI 模型作为其产品的核心。其中一些最著名的包括：

*   [GitHub Copilot](https://github.com/features/copilot)：它使用 OpenAI Codex 模型，这是 GPT-3 的衍生模型，经过微调专门用于生成代码。

*   [Copy.ai](http://copy.ai/) 和 [Jasper.ai](http://jasper.ai/)：这些用于营销目的的内容生成。

*   [德雷塞尔大学](https://drexel.edu/)：用于检测阿尔茨海默病的早期迹象。

*   [Algolia](https://www.algolia.com/)：用于增强其搜索引擎能力。

*   你的下一个 AI 创业公司？

通过遵循本指南，你将学习如何在你的项目中有效使用 OpenAI 模型，你可能就是下一个加入这个名单的人。

## 关于本指南

你将从本指南中获得的知识将适用于当前的 GPT 模型系列（GPT-3、GPT-3.5、GPT-4 等），并且很可能也适用于 GPT-5（如果它发布的话）。

OpenAI 提供 API（应用程序编程接口）来访问其 AI。API 的目标是通过为所有版本创建一个通用接口来抽象底层模型，使用户无论使用哪个版本的 GPT 都能使用。

本指南旨在提供一个全面的、分步的教程，教你如何通过这个 API 在你的项目中利用 GPT-3.5 和 GPT-4。它还涵盖了其他模型，如 Whisper 和文本转语音。

如果你正在开发一个聊天机器人、一个 AI 助手，或一个利用 AI 生成数据的 Web 应用程序，本指南将帮助你实现目标。

如果你对 Python 编程语言有基本的了解，并且愿意学习一些额外的技术，例如使用 Pandas Dataframes 和一些 NLP 方法，那么你就拥有了开始使用 OpenAI 工具构建智能系统所需的所有工具。

请放心，**你不需要是数据科学家、机器学习工程师或 AI 专家**，就能理解并实施本指南中介绍的概念、技术和教程。提供的解释直接明了，易于理解，包含简单的 Python 代码、示例和实践练习。

本指南强调实践、动手学习，旨在帮助读者构建真实世界的应用程序。它以示例为导向，提供了大量实际示例，帮助读者理解概念并将其应用于现实场景以解决实际问题。

在你的学习之旅结束时，你将开发出如下应用：

*   微调的、特定领域的聊天机器人。

*   具有记忆和上下文的智能对话系统。

*   使用 RAG 和其他技术的语义现代搜索引擎。

*   基于你口味的智能咖啡推荐系统。

*   协助处理 Linux 命令的聊天机器人助手。

*   微调的新闻分类预测系统。

*   AI 对 AI 的自主讨论系统，用于模拟人类对话或解决问题。

*   基于大量心理健康对话数据集训练的 AI 心理健康教练。

*   以及更多！

通过阅读本指南并遵循示例，你将能够：

*   了解可用的不同模型，以及如何和何时使用每种模型。

*   为各种目的生成类似人类的文本，例如回答问题、创建内容和其他创造性用途。

*   控制 GPT 模型的创造性，并采用最佳实践来生成高质量文本。

*   转换和编辑文本以执行翻译、格式化和其他有用任务。

*   使用各种参数和选项（如 `max_tokens`、`temperature`、`top_p`、`n`、`stream`、`logprobs`、`stop`、`presence_penalty`、`frequency_penalty`、`best_of` 等）来优化 GPT 模型的性能。

*   在使用 API 时进行词干提取、词形还原并降低成本。

*   理解上下文填充、链式调用，并实践提示工程。

*   实现具有记忆和上下文的聊天机器人。

*   创建预测算法和零样本技术，并评估其准确性。

*   理解、实践并改进少样本学习。

*   理解微调并利用其强大功能创建你自己的微调模型。

*   理解并使用微调最佳实践。

*   使用 GPT 实践训练和分类技术。

*   理解嵌入以及特斯拉和 Notion 等公司如何使用它。

*   理解并实施语义搜索、RAG 和其他高级工具和概念。

*   将向量数据库（例如：Weaviate）与你的智能系统集成。

## 保持联系

如果你热衷于紧跟 Python 和 AI 生态系统的快速发展，我热烈欢迎你加入我们充满活力的开发者社区 [www.faun.dev/join](https://www.faun.dev/join)。作为我们社区的一员，你将收到每周通讯，旨在让你保持知情并领先一步。这些通讯经过精心策划，包含必读教程、最新消息以及软件工程领域顶尖专家的深刻见解。利用这一资源，你将确保自己始终掌握 Python 和 AI 领域的最新趋势和发展，为你的技术之旅增添优势。

# GPT 是如何工作的？

生成式预训练 Transformer，或称 GPT，是一种生成式文本模型。该模型可以通过预测基于输入内容的下一个词来生成新文本。

GPT-4 是另一个比之前任何 GPT 模型（包括 GPT-1/2/3/3.5）都更大、性能更强的模型。

第四代模型是在大量文本语料库上训练的，例如书籍、文章以及像 Reddit 和其他论坛这样的公开可访问网站。它利用这些训练数据来学习单词和短语之间的模式和关系。

GPT-4 的关键创新在于其令人印象深刻的规模——拥有数十亿参数——使其成为有史以来最庞大、最强大的语言模型之一。在如此庞大的数据集上进行的广泛训练使其能够生成类似人类的文本，执行各种自然语言处理任务，并以令人印象深刻的准确性完成任务。




# GPT 与 Transformer 架构

GPT 是一种被称为 Transformer 的神经网络，专为自然语言处理任务而设计。Transformer 的架构基于一系列自注意力机制，允许模型并行处理输入文本，并根据上下文衡量每个单词或标记的重要性。

## 自注意力机制

自注意力是深度学习模型中用于自然语言处理（NLP）的一种机制。它允许模型在做出预测时，衡量句子或多个句子不同部分的重要性。作为 Transformer 架构的一部分，它使神经网络能够在 NLP 任务中取得令人满意的性能。自注意力的概念基于这样一个观点：句子中的每个单词都可能受到句子中其他单词的影响，而每个单词的重要性可以根据其上下文来确定。关于自注意力的原始工作发表在论文《[Attention is All You Need](https://arxiv.org/abs/1706.03762)》中。

为了更好地说明自注意力的概念，请考虑以下类比：

想象参加一个大型晚宴，每个人都在同时分享故事。你试图跟上周围所有的对话，但很自然地，你会更关注那些与你相关或包含重要信息的故事。当人们说话时，你会把注意力集中在当前最有趣或最相关的讲述者身上，有时会根据新信息或与其他故事的联系而转移注意力。

在这个类比中，你就像是 GPT 中的 Transformer 模型。晚宴代表输入文本，每位客人的故事是序列中的一个单词或标记。你同时倾听多个故事并决定关注哪一个的能力，类似于自注意力机制。该机制允许模型同时处理输入的所有部分，并确定每个单词在所有其他单词上下文中的相关性或重要性，就像你在任何给定时刻专注于最吸引人的故事一样。

# 代码示例

让我们看一个快速的代码示例。这是一个使用 Hugging Face Transformers 进行 GPT-2 推理的示例：

```python
from transformers import pipeline
generator = pipeline(
    'text-generation', 
    model = 'gpt2'
)
generator(
    "Hello, I'm a language model", 
    max_length = 30, 
    num_return_sequences=3
)
```

这是上述代码输出的一个示例：

```python
[
    {
        'generated_text': 
        "Hello, I'm a language model. So while writing this, ..."
    },
    {
        'generated_text': 
        "Hello, I'm a language model. I write and maintain ..."
    }
]
```

## 模型的无记忆性

默认情况下，模型没有记忆，这意味着每个输入都是独立处理的，不会携带任何来自先前输入的信息。当 GPT 生成文本时，它不会基于先前输入对接下来应该出现什么有任何预设概念。相反，它根据给定先前输入时下一个单词可能的概率来生成每个单词。这导致生成的文本可能出人意料且富有创意。

这是另一个使用 GPT 模型根据用户输入生成文本的代码示例：

```python
# Import the necessary libraries
from transformers import GPT2Tokenizer, GPT2LMHeadModel

# Load the pre-trained GPT-2 tokenizer and model
tokenizer = GPT2Tokenizer.from_pretrained('gpt2')
model = GPT2LMHeadModel.from_pretrained('gpt2')

# Set the model to evaluation mode
model.eval()

# Define a prompt for the model to complete
prompt = input("You: ")

# Tokenize the prompt and generate text
input_ids = tokenizer.encode(prompt, return_tensors='pt')
output = model.generate(input_ids, max_length=50, do_sample=True)

# Decode the generated text and print it to the console
generated_text = tokenizer.decode(output[0], skip_special_tokens=True)
print("AI: " + generated_text)
```

## GPT-4 与应用

GPT-4 被设计为一个通用的大型多模态模型，这意味着它可以用于各种自然语言处理任务（如语言翻译、文本摘要和问答）以及多模态任务（如文本到图像生成和图像描述）。OpenAI 训练了 GPT-4，但你可以基于自己的微调数据集来构建模型。这使得除了模型可以协助的默认任务（如生成文本、诗歌和故事）之外，还能实现更具创造性和特定性的用例。它还可以用于构建特定领域的专家聊天机器人、其他对话界面等等！

## 本指南的目标

在本指南中，我们将深入探讨 OpenAI 模型（GPT、嵌入等）以及如何在 Python 中使用它们，包括如何有效利用 API 以及公司和 AI/ML 社区提供的工具来构建强大且富有创意的工具和系统。这不仅将增强你使用 GPT API 的熟练程度，还将拓宽你对自然语言处理、AI/ML 及其他相关领域中使用的概念和技术的理解。

## 伦理考量

GPT 被认为是自然语言处理领域的一个重大进步，因为它具有广泛的规模。然而，一些专家对模型可能产生偏见或有害内容的可能性表示担忧。与任何技术一样，退一步考虑其使用的伦理影响非常重要。本指南将不涵盖伦理问题，而只关注实际的技术方面。

祝编码愉快！

# 开发环境设置

## 注意事项

本指南经常使用“heredoc”语法从命令行或在脚本和程序中直接创建文件和插入内容。

> ℹ️ Heredoc，是“here document”的缩写，是一种 shell 脚本功能，便于创建多行字符串。

heredoc 语法以 `<<` 开头，后跟你选择的分隔符标记，接着是你想要包含的内容，最后以新行上的相同分隔符标记结束。这种语法对于需要文件生成或多行命令输入的脚本和编程任务特别有用。

要使用 heredoc 语法创建文件或追加内容，请使用以下结构：

```bash
cat << EOF > filename
This is line #1
This is line #2
..
EOF
```

在此示例中，`<<EOF` 表示 heredoc 部分的开始，而单独一行上的 `EOF` 表示其结束。这些标记之间的内容被重定向到“filename”中。将“filename”替换为你喜欢的文件名，并根据需要修改内容。

在本指南中使用 heredoc 语法的主要目的是让读者能够通过一次复制粘贴操作准确轻松地创建文件。这种方法确保了作者的精确内容在读者的环境中得以复制，减少了手动错误的可能性，使学习体验更加有效。

我建议将 heredoc 示例直接复制并粘贴到你的终端中，以按预期创建文件和内容。

Windows 用户可以使用 Windows Subsystem for Linux (WSL) 执行 heredoc 示例。或者，你可以使用文本编辑器手动创建文件并粘贴内容。但是，我建议使用类 Unix 环境（最好是基于 Debian 的系统）来遵循本指南中的示例。

如果你使用的是不同的系统，你可能需要调整一些小细节，例如包管理器、包的安装过程以及创建文件和目录的方法。这不应该成为问题，因为示例很简单，可以轻松地适应任何系统。




另一个值得注意的重要事项是，本指南的结构设计使得每一章都建立在前一章的基础上，主题和概念贯穿始终，从而形成对主题内容的全面理解。你按顺序逐章学习非常重要，务必在进入下一章之前，花时间充分理解每一部分。耐心和注重细节将极大地提升你的学习体验，使你能够从这种结构化的学习进程中充分受益。

本指南中的代码并非供被动阅读，而是需要主动执行。与代码互动——运行它、修改它、观察结果——对于深入理解所讨论的概念至关重要。这种实践方法将帮助你内化材料，并培养在自己的项目中应用这些概念所需的技能。

## 安装 Python、pip 和虚拟开发环境

首先，你需要 Python。在本指南中，我们将使用 Python 3.9.5。

我们还将使用 `pip`，这是一个 Python 包安装器。`pip` 允许你从 Python 包索引和其他索引安装包。

如果你的系统上没有安装 Python 3.9.5，请不要担心。我们将创建一个虚拟开发环境，因此无论你当前安装的是哪个版本，你的开发环境都将与系统隔离，并使用 Python 3.9.5。

如果 Python 尚未安装在你的系统上，请访问 [www.python.org/downloads/](https://www.python.org/downloads/)，下载并安装一个 Python 3.x 版本。你需要遵循的说明将因你的操作系统而异。

为了管理我们的开发环境，我们将使用 [virtualenvwrapper](https://github.com/python-virtualenvwrapper/virtualenvwrapper)。你可以在[官方文档](https://virtualenvwrapper.readthedocs.io/en/latest/install.html)中找到安装说明。

```
pip install --upgrade pip
pip install virtualenv
pip install virtualenvwrapper
```

对于 Windows 用户，你可以使用以下命令安装 [virtualenvwrapper-win](https://github.com/davidmarble/virtualenvwrapper-win/)：

```
pip install --upgrade pip
pip install virtualenv
pip install virtualenvwrapper-win
```

注意：如果你习惯使用 `virtualenv`、Poetry、Conda 或任何其他环境，请继续使用它。在这种情况下，无需安装 `virtualenvwrapper`。

如果 `pip` 未安装，最简单的安装方法是使用 "[get-pip.py](https://bootstrap.pypa.io/get-pip.py)" 脚本：

```
curl https://bootstrap.pypa.io/get-pip.py | python3
```

Windows 用户可以使用以下命令：

```
curl https://bootstrap.pypa.io/get-pip.py
py get-pip.py
```

总之，你的系统上应该安装以下软件包：

*   Python 3.9

*   `pip`

*   `virtualenv`

*   `virtualenvwrapper`（可选，因为你可以使用 `virtualenv` 或 Poetry 代替）

再次强烈建议 Windows 用户创建一个基于 Debian 的虚拟机，因为本指南中提供的示例是在基于 Debian 的系统上测试的。虽然大多数命令和代码片段在 Windows 上也能运行，但有些可能需要调整。

接下来，我们将创建一个虚拟环境：

```
mkvirtualenv -p python3.9 openaigptforpythondevelopers
```

创建完成后，激活它：

```
workon openaigptforpythondevelopers
```

## 获取你的 OpenAI API 密钥

下一步是生成 API 密钥，这些密钥将授予你访问 OpenAI 官方 API 的权限。

访问 [platform.openai.com](https://platform.openai.com/) 创建一个账户，然后[生成你的 API 密钥](https://platform.openai.com/api-keys)。

一个 API 密钥可以关联到一个组织，系统会提示你创建一个。在本指南中，我们将它命名为：“`LearningGPT`”。

请务必将生成的密钥存储在安全且易于访问的位置。你将无法通过你的 OpenAI 账户再次检索它。

## 安装官方 Python 绑定

虽然你可以使用任何语言的 HTTP 请求与 API 交互，但这可以通过官方 Python 绑定、官方 Node.js 库或社区维护的库来完成。

在本指南中，我们将使用 OpenAI 提供的官方库。另一个选择是 [Chronology](https://github.com/OthersideAI/chronology)，这是由 OthersideAI 提供的一个非官方库。然而，该库似乎已不再维护，不建议在生产环境中使用。

要安装官方 Python 绑定，请执行以下命令：

```
pip install openai==1.9.0
```

确保你在我们之前创建的虚拟环境中安装该库。

## 测试我们的 API 密钥

首先，让我们将 API 密钥和组织 ID 设置为环境变量：

```
export API_KEY=xxx
export ORG_ID=xxx
```

现在，你可以运行以下命令来测试 API：

```
curl \
  https://api.openai.com/v1/models \
  -H 'Authorization: Bearer '$API_KEY'' \
  -H 'OpenAI-Organization: '$ORG_ID''
```

如果你的 OpenAI 账户中只有一个组织，你可以运行相同的命令而无需指定组织 ID。

```
curl \
  https://api.openai.com/v1/models \
  -H 'Authorization: Bearer '$API_KEY''
```

`curl` 命令应返回 API 提供的模型列表，例如 "davinci"、"ada" 等。

我们将进行的第二个测试涉及使用 Python SDK。

首先创建一个名为 ".env" 的文件，你将在其中存储 API 密钥和组织 ID：

```
cat << EOF > .env
API_KEY=$API_KEY
ORG_ID=$ORG_ID
EOF
```

要使用 Python SDK 测试 API，请执行以下代码：

```
cat << EOF > test_api.py
import os
from openai import OpenAI
from pprint import pprint

# reading variables from .env file, 
# namely API_KEY and ORG_ID.
with open(".env") as env:
    for line in env:
        key, value = line.strip().split("=")
        os.environ[key] = value

# Initializing the API key and organization id
client = OpenAI(
  api_key=os.environ['API_KEY'], 
  organization=os.environ['ORG_ID']
)

# Printing the client object
pprint(vars(client))
EOF
```

通过执行以下命令运行上述代码：

```
python test_api.py
```

在本指南的每个代码片段中，我们都将使用 API 密钥和组织 ID 进行身份验证。这就是为什么我们以以下方式组织我们的代码：

创建一个名为 "src" 的文件夹，并在其中创建一个名为 "api.py" 的文件：

```
cat << EOF > src/api.py
import os
from openai import OpenAI

# reading variables from .env file, 
# namely API_KEY and ORG_ID.
with open("src/.env") as env:
    for line in env:
        key, value = line.strip().split("=")
        os.environ[key] = value

# Instantiating the client at module level
client = OpenAI(
  api_key=os.environ['API_KEY'], 
  organization=os.environ['ORG_ID']
)
EOF
```

按如下方式设置 ".env" 文件：

```
cat << EOF > src/.env
API_KEY=$API_KEY
ORG_ID=$ORG_ID
EOF
```

要测试 API，请执行以下代码：

```
cat << EOF > src/test_api.py
from api import client
from pprint import pprint

# Printing the client object
pprint(vars(client))
EOF
```

通过执行以下命令运行上述代码：

```
python src/test_api.py
```

我们将在本指南的其余代码片段中使用相同的结构。

## 了解可用模型以及使用哪个模型

## OpenAI 可用模型及重要注意事项

使用 API 的模型端点，你可以列出所有可用的模型。让我们看看这在实践中是如何工作的：

```
cat << EOF > src/test_api.py
from api import client

models = client.models.list()
for model in models:
    print(vars(model))
EOF
```

运行代码：




# OpenAI 模型介绍

你应该会得到一个类似于这样的输出：

```
 1 {
 2     'id': 'curie-search-query', 
 3     'created': 1651172509, 
 4     'object': 'model', 
 5     'owned_by': 'openai-dev'
 6 }
 7 
 8 {
 9     'id': 'babbage-search-query', 
10     'created': 1651172509, 
11     'object': 'model', 
12     'owned_by': 'openai-dev'
13 }
14 
15     {
16     'id': 'dall-e-3', 
17     'created': 1698785189, 
18     'object': 'model', 
19     'owned_by': 'system'
20 }
21 ... 等等
```

OpenAI Python SDK 直观且易于使用。我们只需使用 `list()` 方法即可列出所有可用模型。

让我们只打印模型的 ID：

```
cat << EOF > src/test_api.py
from api import client

models = client.models.list()
for model in models:
    print(model.id)
EOF
```

运行代码：

```
python src/test_api.py
```

结果应包含所有可用模型的列表；以下是最常见的几种：

```
dall-e-3
dall-e-2
GPT-4
davinci-002
babbage-002
whisper-1
GPT-3.5-Turbo-16k
GPT-3.5-Turbo
GPT-3.5-Turbo-Instruct
```

模型 `Babbage-002` 和 `Davinci-002` 都是 OpenAI 开发的 GPT-3 系列的一部分，它们作为先前模型的替代品或升级版：

*   `Babbage-002`：作为 GPT-3 Ada 和 Babbage 基础模型的替代品。它针对需要在性能和成本效益之间取得平衡的任务进行了优化，适用于中等复杂度的任务，如文本分类、语义搜索和基本语言理解。

*   `Davinci-002`：取代了 GPT-3 Curie 和 Davinci 基础模型。它以其先进的语言理解和生成能力而闻名，非常适合需要细致理解的更复杂任务，例如内容创作、复杂语言翻译和解决复杂问题。

*   `DALL-E 3` 和 `DALL-E 2`：两者都是图像生成模型。`DALL-E 3` 是 `DALL-E 2`（一个基础模型）的改进版，在从文本描述生成高分辨率、逼真图像方面具有更先进的能力。

*   `Whisper-1`：该模型专门用于语音识别和转录。它旨在将口语准确地转换为书面文本。未来，你可能会看到该模型的更高级版本（例如 `Whisper-2`、`Whisper-3` 等）。

*   `GPT-3.5-Turbo` 和 `GPT-3.5-Turbo-Instruct`：所有这些模型都是 GPT-3.5 的变体，旨在实现更高效、响应更快的文本生成。

*   `GPT-4`：这是一个大型多模态模型，可以接受文本和图像输入。它是 GPT-3 的后续版本，能够执行广泛的任务。

输出中列出的一些模型是动态的，因为它们会受到 OpenAI 的持续更新。例如，`GPT-3.5-Turbo`、`GPT-4` 和 `GPT-4-32k` 指向最新的模型版本。在撰写本文时，最新的 `GPT-4` 模型是 `GPT-4-0613`，因此当你的代码调用 `GPT-4` API 端点时，你实际上使用的是 `GPT-4-0613`。未来，当 OpenAI 发布新的 `GPT-4` 模型时，API 端点将指向新模型。这就是为什么如果你有特定要求，建议在代码中使用特定版本的模型。

历史上，模型曾被称为“引擎”，但 OpenAI 已弃用“引擎”一词，转而使用“模型”。一些资源会互换使用这些术语，但正确的名称是“模型”。使用 API 时，使用旧名称的请求仍然有效，因为 OpenAI 已确保向后兼容，但这在未来可能会改变。然而，一些模型应手动替换为更新的模型。建议你使用更新的模型，以避免未来出现任何问题。

一些模型未在上面列出，例如审核模型。这些模型用于检测文本中的不当内容并将其过滤掉。这些模型的使用是可选的，但如果你正在构建公共应用程序，强烈建议使用。你不希望你的用户收到不当的结果。

## 应该使用哪个模型？

这个问题没有单一的答案。它取决于你的用例和你正在构建的应用程序类型。一般来说，你应该使用可用的最新模型。例如，从功能角度来看，如果你正在构建聊天机器人，你应该使用 `GPT-3.5-Turbo-Instruct` 模型。如果你正在构建从文本生成图像的应用程序，你应该使用 `DALL-E 3` 模型。如果你的应用程序需要更多功能，你应该使用 `GPT-4` 模型。

第二个需要考虑的因素是定价。有些模型比其他模型更昂贵。例如，`GPT-3.5-Turbo` 是 GPT-3.5 系列中最具成本效益的模型。

另一个重要因素是上下文窗口。有些模型的上下文窗口比其他模型大。例如，`GPT-4-32k` 模型的上下文窗口为 32,768 个令牌（约 50 页文本），而 `GPT-4-0613` 模型的上下文窗口为 8,192 个令牌（约 12 页文本）。这意味着 `GPT-4-32k` 模型可以比 `GPT-4-0613` 模型处理更多的文本。

在接下来的章节中，我们将更仔细地了解可用的主要模型；这将帮助你理解它们之间的差异，并为你的应用程序选择合适的模型。然而，重要的是要理解下面列出的一些模型已弃用，未来可能不再可用。OpenAI 不断改进其模型并弃用旧模型。

## OpenAI 模型系列

### GPT-4 系列

GPT-4 是 OpenAI 开发的最新模型系列，是 GPT-3 的后续版本。与 GPT-3 的一个主要区别是 GPT-4 模型是多模态的。这意味着 GPT-4 可以同时接受图像和文本输入。

> ℹ️ 一般来说，多模态深度学习是深度学习的一个子领域，它通过从各种数据模态（如文本、图像、视频、音频和传感器数据）收集的信息来丰富模型。这使其比局限于单一模态的传统机器学习更进一步，从而解决了现实世界数据通常混合多种来源的复杂性。目标是创建一个统一的表示空间，捕捉来自这些模态的多样化信息，这些信息在图像描述、语音理解和自然语言处理等任务中非常有用。

GPT-4 在多个专业和学术基准测试中展示了人类水平的表现。值得注意的是，GPT-4 在模拟律师考试中取得了前 10% 的成绩，与 GPT-3.5 相比有了显著提高，根据 OpenAI 发布的[一篇博客文章](https://openai.com/research/gpt-4)，GPT-3.5 的成绩在后 10%。

GPT-4 可供使用 API 的开发者和使用 ChatGPT 的普通用户使用。

GPT-4 系列中有两个主要模型：

*   标准 GPT-4 (8k) 模型，上下文长度为 8,192 个令牌。

*   扩展 GPT-4 (32k) 模型，上下文长度为 32,768 个令牌（约 50 页文本）。

然而，还有其他模型可用于特定用例，例如 `GPT-4-Turbo`，这是一个在聊天完成 API 中接受图像作为输入的模型。

下表总结了主要区别：

| 模型名称 | 参数量（十亿） | 描述 | 上下文长度 | 状态 |
| --- | --- | --- | --- | --- |
| `GPT-4` | 1,000 (*) | 标准 GPT-4 模型，上下文长度为 8,192 个令牌。 | 8,192 | 可用 |
| `GPT-4-32k` | 1,000 (*) | 扩展 GPT-4 模型，上下文长度为 32,768 个令牌。 | 32,768 | 可用 |
| `GPT-4-Turbo` | 1,000 (*) | 在聊天完成 API 中接受图像作为输入的模型。 | 128,000 | 预览版 |

(*) 参数数量是 [Semafor](https://www.semafor.com/article/03/24/2023/the-secret-history-of-elon-musk-sam-altman-and-openai) 的非官方估计。

# GPT-3.5 系列

GPT-3.5 是基础 GPT-3 的更强大版本。它能够执行大量任务，并且比基础 GPT-3 拥有更多的参数。



# GPT-3.5 系列

GPT-3.5 系列引入了三个模型：

*   `text-davinci-002`：提供与 `text-davinci-003` 类似的能力，但使用监督微调而非强化学习。

*   `text-davinci-003`：在语言任务方面表现出色，与 Curie、Babbage 或 Ada 模型相比，提供更高质量、更长的输出和更一致的指令遵循能力。它还支持在文本中嵌入补全。

*   `GPT-3.5-Turbo`：最先进的 GPT-3.5 模型，专为聊天交互量身定制，成本仅为 `text-davinci-003` 的一小部分（成本的 1/10）。

下表总结了这些模型之间的主要区别：

| 模型名称 | 参数量（十亿） | 描述 | 上下文长度 | 状态 |
| --- | --- | --- | --- | --- |
| `text-davinci-002` | - | 与 `text-davinci-003` 共享特性，但使用不同的方法训练，侧重于监督学习。 | - | 已弃用，由 `GPT-3.5-Turbo-instruct` 替代（需要手动升级） |
| `text-davinci-003` | - | 在语言任务方面表现出色，能生成更长、一致且高质量的输出。也支持文本内补全。 | - | 已弃用，由 `GPT-3.5-Turbo-Instruct` 替代（需要手动升级） |
| `GPT-3.5-Turbo` | 175 | 最先进的 GPT-3.5 模型，针对聊天进行了优化，成本仅为 `text-davinci-003` 的一小部分。 | 4,096 | 可用 |
| `GPT-3.5-Turbo-Instruct` | 175 | 最先进的 GPT-3.5 模型，针对聊天进行了优化，成本仅为 `text-davinci-003` 的一小部分。 | 4,096 | 可用 |
| `GPT-3.5-Turbo-16k` | 175 | 最先进的 GPT-3.5 模型，针对聊天进行了优化，成本仅为 `text-davinci-003` 的一小部分。 | 16,384 | 可用 |

## InstructGPT-3 系列

InstructGPT-3 在遵循指令方面优于基础 GPT-3。它提供了四个不同的模型：

*   `text-ada-001`：专为基本任务设计，通常是 GPT-3 系列中最快和最经济的。

*   `text-babbage-001`：适用于简单任务，提供快速性能和可负担性。

*   `text-curie`：非常熟练，以低于 Davinci 的价格提供更快的结果。

*   `text-davinci-001`：GPT-3 系列中顶级模型的早期版本，能够处理其他 GPT-3 模型可以处理的任务，但通常上下文较少。

> ℹ️ InstructGPT 模型往往更少闲聊、更注重任务，这使它们非常适合完成所要求的工作。当任务直接且上下文清晰时，这可以节省时间和 token 使用量。

下表总结了这些模型之间的主要区别：

| 模型名称 | 参数量（十亿） | 描述 | 状态 |
| --- | --- | --- | --- |
| `text-ada-001` | 0.35 | 适用于基本任务，通常是 GPT-3 系列中最快和最经济的。 | 已弃用，由 `GPT-3.5-Turbo-Instruct` 替代（需要手动升级） |
| `text-babbage-001` | 175 | 以较低的成本高效处理直接任务。 | 已弃用，由 `GPT-3.5-turbo-instruct` 替代（需要手动升级） |
| `text-curie-001` | 6.7 | 非常熟练，但比 Davinci 更快且更具成本效益。 | 已弃用，由 `GPT-3.5-Turbo-Instruct` 替代（需要手动升级） |
| `text-davinci-001` | 175 | GPT-3 系列中顶级模型的早期迭代。能够处理与其他 GPT-3 模型类似的任务，但可能需要更多上下文。 | 已弃用，由 `GPT-3.5-Turbo-Instruct` 替代（需要手动升级） |

## 基础 GPT-3 系列

基础 GPT-3 系列包含四个模型（A、B、C、D），每个模型在速度和性能上各不相同。

*   Ada (A)：适用于基本任务，通常是 GPT-3 系列中最快和最具成本效益的。

*   Babbage (B)：以速度和较低的成本处理基本任务。

*   Curie (C)：效率高，以低于 Davinci 的成本提供更快的性能。

*   Davinci (D)：GPT-3 模型的巅峰，在其他模型处理的任务中表现出色。

基础 GPT-3 模型能够理解和生成人类语言以及看起来像自然语言的文本。它们还能够执行大量任务，包括：

*   文本分类

*   语义搜索

*   文本摘要

*   情感分析

*   内容生成

*   文本补全

*   文本翻译

*   文本提取

然而，这个系列在 GPT-3 系列中并不是最准确的。

*   Ada 和 Babbage 已弃用，由 `babbage-002` 替代。升级由 OpenAI 自动完成。

*   Curie 已弃用，由 `davinci-002` 替代。升级由 OpenAI 自动完成。

*   `Text-Ada`、`Text-Babbage` 和 `Text-Davinci` 已弃用，由 `GPT-3.5-Turbo-Instruct` 替代。升级应由开发者手动完成。

下表总结了这些模型之间的主要区别：

| 模型名称 | 参数量（十亿） | 描述 | 状态 |
| --- | --- | --- | --- |
| `ada` | 0.35 | 适用于基本任务，通常是 GPT-3 系列中最快和最经济的。 | 已弃用，由 `babbage-002` 替代（自动升级） |
| `babbage` | 1.3 | 以较低的成本高效处理直接任务。 | 已弃用，由 `babbage-002` 替代（自动升级） |
| `curie` | 6.7 | 非常熟练，但比 Davinci 更快且更具成本效益。 | 已弃用，由 `davinci-002` 替代（自动升级） |
| `davinci` | 175 | GPT-3 模型的巅峰，在其他模型可以处理的任务中表现出色，通常结果更优。 | 已弃用，由 `davinci-002` 替代（自动升级） |
| `babbage-002` | 1.3 | 作为 GPT-3 Ada 和 Babbage 基础模型的替代品。 | 可用 |
| `davinci-002` | 175 | 替代 GPT-3 Curie 和 Davinci 基础模型。 | 可用 |

## Codex 系列

Codex 系列于 2021 年中宣布。它是 GPT-3 的后代，也接受了来自 5400 万个 GitHub 仓库的代码训练，并驱动代码自动补全工具 GitHub Copilot。

Codex 有两个模型：

*   `code-davinci-002`

*   `code-cushman-001`

Codex 于 2023 年 3 月弃用，由 `GPT-3.5-Turbo` 替代。此表为历史目的而保留。

| 模型名称 | 描述 | 状态 |
| --- | --- | --- |
| `code-davinci-002` | 最强大的 Codex 模型，擅长将自然语言翻译成代码，支持补充元素插入。 | 已弃用，由 `GPT-3.5-Turbo-Instruct` 替代（需要手动升级） |
| `code-cushman-001` | 强大且快速，适用于许多代码生成任务，比 Davinci 更经济。 | 已弃用，由 `GPT-3.5-Turbo-Instruct` 替代（需要手动升级） |

## 内容过滤器

顾名思义，这是一个用于敏感内容的过滤器。

使用此过滤器，您可以检测可能敏感或不安全的 API 生成文本。此过滤器可以将文本分为三类：

*   安全

*   敏感

*   不安全

如果您正在构建一个将由用户使用的应用程序，您可以使用该过滤器来检测模型是否返回任何不当内容。

在撰写本文时，有两个可用模型：

*   `Text-moderation-stable`

*   `Text-moderation-latest`

下表总结了它们之间的主要区别：

| 模型名称 | 描述 | 上下文长度 | 状态 |
| --- | --- | --- | --- |
| `text-moderation-stable` | 内容过滤器的稳定版本。 | 32,768 | 可用 |
| `text-moderation-latest` | 内容过滤器的最新版本，准确度更高。 | 32,768 | 可用 |

## DALL-E 系列

DALL-E 系列是一组可以从文本描述生成图像的模型。它是 ImageGPT 系列的后继者，灵感来自 GPT-3 系列。DALL-E 系列有两个模型：`Dall-E-2` 和 `DALL-E-3`。

下表总结了这些模型之间的主要区别：

| 特性 | DALL-E 2 | DALL-E 3 |
| --- | --- | --- |



# OpenAI 模型概览

| 分辨率 | 512 x 512 像素 | 1024 x 1024 像素 |
| --- | --- | --- |
| 图像合成方法 | 使用离散变分自编码器 (VAE) | 使用扩散模型 |
| 与 ChatGPT 集成 | 无直接集成 | 已与 ChatGPT 集成 |
| 遵循复杂提示词 | 有时会误解或遗漏元素 | 擅长遵循复杂提示词 |
| 图像中的文本生成 | 通常生成模糊、不相关的文本 | 生成清晰、符合上下文的文本 |
| 人物细节渲染 | 在渲染人物特征方面存在困难 | 更擅长渲染人物细节，如面部、手部 |
| 图像吸引力 | 生成标准图像 | 生成富有创意、能引起情感共鸣的图像 |
| 安全缓解措施 | 安全措施较少 | 增强了安全措施以防止有害内容 |
| 来源分类器 | 缺少此功能 | 包含来源分类器 |
| 创意控制 | 可能侵犯艺术权利 | 尊重在世艺术家的权利 |
| 可用性 | 是较早的版本 | 从十月起通过 API 向 ChatGPT Plus 和企业客户提供；计划更广泛发布 |
| 参数量 | 35 亿 | - |

## TTS 系列

除了 Chat Completion 和图像生成模型外，OpenAI 还提供了一个文本转语音 (TTS) 模型系列。该系列有两个模型：`TTS-1` 和 `TTS-1-HD`。

下表总结了这两个模型：

| 模型名称 | 描述 | 状态 |
| --- | --- | --- |
| `tts-1` | 针对速度优化的文本转语音模型。 | 可用 |
| `tts-1-hd` | 针对质量优化的文本转语音模型。 | 可用 |

## Whisper 模型

[Whisper](https://github.com/openai/whisper) 是一个开源的语音识别模型，可以将口语转换为书面文本。该模型在 68 万小时的多语言数据上进行了训练，并支持以下语言：南非荷兰语、阿拉伯语、亚美尼亚语、阿塞拜疆语、白俄罗斯语、波斯尼亚语、保加利亚语、加泰罗尼亚语、中文、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、加利西亚语、德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、日语、卡纳达语、哈萨克语、韩语、拉脱维亚语、立陶宛语、马其顿语、马来语、马拉地语、毛利语、尼泊尔语、挪威语、波斯语、波兰语、葡萄牙语、罗马尼亚语、俄语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、他加禄语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语、越南语和威尔士语。

它还能够转录和翻译语音。

该模型有五种尺寸：

*   tiny
*   base
*   small
*   medium
*   large

这些尺寸之间的差异如下表所示：

| 尺寸 | 参数量 | 仅英语模型 | 多语言模型 | 所需显存 | 相对速度 | API 中的可用性 |
| --- | --- | --- | --- | --- | --- | --- |
| tiny | 39 M | `tiny.en` | `tiny` | ~1 GB | ~32x | - |
| base | 74 M | `base.en` | `base` | ~1 GB | ~16x | - |
| small | 244 M | `small.en` | `small` | ~2 GB | ~6x | - |
| medium | 769 M | `medium.en` | `medium` | ~5 GB | ~2x | - |
| large | 1550 M | N/A | `large` | ~10 GB | 1x | 可用 |

## Embedding 模型

Embedding 模型是一种可以将文本嵌入到向量空间中的模型。此操作通常用于机器学习和深度学习应用中。用于此任务的最佳模型是 `text-embedding-ada-002` 模型，它[比所有其他模型都更准确](https://openai.com/blog/new-and-improved-embedding-model)。

# OpenAI 模型与定价

OpenAI 提供了广泛的模型用于各种任务。逻辑上，人们可能会假设更强大的模型会更昂贵，但 OpenAI 并非如此。定价并非基于模型的能力，而是基于其他因素。例如，`GPT-3.5-Turbo` - 最先进的 GPT-3.5 模型，其成本仅为 `text-davinci-003` 的 1/10。您可以在官方[定价页面](https://openai.com/api/pricing/)上找到定价信息。定价基于使用的 token 数量和发出的请求数量。

下表整合了主要模型的定价信息：

| 模型 | 输入价格 | 输出价格 |
| --- | --- | --- |
| `GPT-4-1106-Preview` | $0.01 / 1K tokens | $0.03 / 1K tokens |
| `GPT-4-1106-Vision-Preview` | $0.01 / 1K tokens | $0.03 / 1K tokens |
| `GPT-4` | $0.03 / 1K tokens | $0.06 / 1K tokens |
| `GPT-4-32k` | $0.06 / 1K tokens | $0.12 / 1K tokens |
| `GPT-3.5-Turbo-1106` | $0.0010 / 1K tokens | $0.0020 / 1K tokens |
| `GPT-3.5-Turbo-Instruct` | $0.0015 / 1K tokens | $0.0020 / 1K tokens |
| `davinci-002` | $0.0020 / 1K tokens | $0.0020 / 1K tokens |
| `babbage-002` | $0.0004 / 1K tokens | $0.0004 / 1K tokens |
| `DALL·E 3` (标准, 1024x1024) | | $0.040 / 图像 |
| `DALL·E 3` (标准, 大分辨率) | | $0.080 / 图像 |
| `DALL·E 3` (高清, 1024x1024) | | $0.080 / 图像 |
| `DALL·E 3` (高清, 大分辨率) | | $0.120 / 图像 |
| `DALL·E 2` (1024x1024) | | $0.020 / 图像 |
| `DALL·E 2` (512x512) | | $0.018 / 图像 |
| `DALL·E 2` (256x256) | | $0.016 / 图像 |
| `Whisper` | $0.006 / 分钟 | |
| `TTS` | $0.015 / 1K 字符 | |
| `TTS HD` | $0.030 / 1K 字符 | |
| `ada v2` | $0.0001 / 1K tokens | |

旧模型的定价可在[已弃用模型部分](https://platform.openai.com/docs/deprecations/)找到。

定价模型清晰易懂。此外，当您注册 OpenAI 时，您将获得 18 美元的免费信用额度，可在前 3 个月内使用。对于大多数用例来说，这足以让您入门。

## 下一步是什么？

OpenAI 定期添加新模型并弃用旧模型的事实可能会令人困惑。生成式 AI 是一个快速发展的领域，因此模型在不断改进。跟上最新模型的最佳方式是关注[官方博客](https://openai.com/blog/)。

目前，用于文本生成、推理和复杂任务以及编程代码生成的最准确和最新的模型是 `GPT-3.5` 和 `GPT-4`。它们是最强大的，并将在未来得到维护和改进。许多其他模型可能仍会存在一段时间，但它们要么会被关闭，要么会被更新的模型取代。

`GPT-4` 比 `GPT-3.5` 更昂贵，但它更强大，可以执行更复杂的任务。如果您正在构建生产就绪的应用程序，您应该使用 `GPT-4`。如果您正在构建原型或概念验证，您可以使用 `GPT-3.5`，因为它更便宜。

![GPT-3.5 vs GPT-4](img/483C4DFAFC2F429BBA6D6DAD1078F742.png)

随着我们深入研究这些模型，您将更好地了解如何使用 API 来创建、生成和编辑文本和图像，无论是使用基础模型还是您自己的微调模型。随着我们尝试更多实际示例，您将更好地了解 token 和定价。最终，您将能够使用 OpenAI 生态系统创建生产就绪的智能应用程序。

# 使用 GPT Chat Completions

OpenAI 模型是作为补全式模型进行训练的，这意味着它们旨在预测文本序列中的下一个词。这是自然语言处理中的一项常见任务，也是许多其他任务的基础，例如翻译、问答、文本分析等。

要使用 chat completions，您需要一个 OpenAI API 密钥。您可以在[您的 OpenAI 仪表板](https://platform.openai.com/account/api-keys)中生成此密钥。然后，您需要使用 API 端点向 API 发送请求并获取响应。

OpenAI 提供了多种模型。但是，如果您刚开始使用，请在 `GPT-3.5-Turbo` 或 `GPT-4` 之间进行选择。

## 入门示例

让我们用 `GPT-3.5` 发起一个聊天：



# Chat Completions API 使用指南

## 基本示例

首先，创建一个 Python 脚本 `src/app.py`：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
messages = [
  {
    "role": "system", 
    "content": 
      "You are a smart and creative person."
  },
  {
    "role": "user", 
    "content": "Hi there!"
  }
]

response = client.chat.completions.create(
  model=model,
  messages=messages
)

print(response)
EOF
```

现在执行这个 Python 脚本：

```bash
python src/app.py
```

API 应该会返回一个类似于以下内容的输出（为了可读性进行了美化）：

```
ChatCompletion(
    id='chatcmpl-8jvdNPNv7923lcVHtn3zjNt3GqkAY',
    choices=[
        Choice(
            finish_reason='stop',
            index=0,
            logprobs=None,
            message=ChatCompletionMessage(
                content='Hello! How can I help you today?',
                role='assistant',
                function_call=None,
                tool_calls=None
            )
        )
    ],
    created=1705956997,
    model='gpt-3.5-turbo-0613',
    object='chat.completion',
    system_fingerprint=None,
    usage=CompletionUsage(
        completion_tokens=9,
        prompt_tokens=22,
        total_tokens=31
    )
)
```

## 响应对象结构

响应是一个 `ChatCompletion` 对象。该对象包含以下键：

*   `id`: 这是补全的 ID。你可以使用此 ID 稍后检索补全结果。

*   `created`: 这是补全创建时的时间戳。

*   `model`: 这是用于生成补全的模型。

*   `object`: 这是对象的类型。在这种情况下，它是一个聊天补全。

*   `system_fingerprint`: 用于标识 OpenAI 模型后端配置的参数，有助于跟踪此配置的变化是否影响输出的确定性。

*   `usage`: 这是一个对象，包含提示中使用的 token 数量、模型生成的 token 数量以及总 token 数量（提示 + 生成）。

*   最后，响应包含一个 `choices` 列表。每个选择包含以下键：

    - `finish_reason`: 这是补全停止的原因。它可以是 `stop`、`length`、`function_call`、`content_filter` 或 `null`。`stop` 表示补全因为达到停止序列而停止。`length` 表示补全因为达到最大 token 数而停止。`function_call` 表示补全因为达到函数调用而停止。`content_filter` 表示内容被内容过滤器标记。`null` 表示 API 仍有更多 token 要生成。

    - `index`: 这是选择在选择列表中的索引。

    - `logprobs`: 这是补全中每个 token 的对数概率列表。如果你想知道补全中每个 token 的概率，这很有用。

    - `message`: 这是模型生成的消息。它包含以下键：

    - `content`: 这是消息的内容。

    - `role`: 这是消息的角色。它可以是 `user` 或 `assistant`。

    - `function_call`: 这是用于生成消息的函数调用。如果你想知道消息是如何生成的，这很有用。

    - `tool_calls`: 这是用于生成消息的工具调用列表。如果你想知道消息是如何生成的，这很有用。

如果你想获取消息的内容，可以使用以下代码：

```python
print(response.choices[0].message.content)
```

## 完整代码

以下是完整的代码：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"

messages = [
  {
    "role": "system", 
    "content": 
      "You are a smart and creative person."
  },
  {
    "role": "user", 
    "content": "Hi there!"
  }
]

response = client.chat.completions.create(
  model=model,
  messages=messages
)

print(response.choices[0].message.content)
EOF
```

现在执行这个 Python 脚本：

```bash
python src/app.py
```

## System、User 和 Assistant 角色

当我们向 API 发送请求时，我们使用了 `messages` 参数。这个参数是一个字典列表。每个字典包含消息的 `role` 和 `content`。有三种可能的角色：

*   `system`: 这是用于设置助手上下文和行为的初始提示。

*   `user`: 这个角色代表用户，用于向模型发送消息。

*   `assistant`: 这个角色代表助手（AI 模型），用于向用户发送消息。

### System 角色

`messages` 列表应至少包含一条具有 `system` 角色的消息。这是一个例子：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"

messages = [
  {
    "role": "system", 
    "content": "You are a smart and creative person."
  }
]

response = client.chat.completions.create(
  model=model,
  messages=messages
)

print(response.choices[0].message.content)
EOF
```

具有 `system` 角色的消息内容在上面被用来定义助手的行为。在这种情况下，模型被设计为以智能和创造性的方式响应用户。它还可以建立对话的上下文。例如，如果你想讨论电影，你可以使用以下消息来设置上下文：

```json
{
  "role": "system", 
  "content": "You are a movie expert."
}
```

### User 角色

`messages` 列表可以包含一个或多个具有 `user` 角色的消息。这是一个例子：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"

messages = [
    {
      "role": "system",
      "content": "You are a smart assistant."
    },
    {
      "role": "user",
      "content": "Hi there."
    },
    {
      "role": "user",
      "content": "How is everything going?"
    }
]

response = client.chat.completions.create(
  model=model,
  messages=messages
)

print(response.choices[0].message.content)
EOF
```

具有 `user` 角色的消息内容用于定义模型的指令。在上面的例子中，没有明确的指令，但模型在所有情况下都会发起对话。

### Assistant 角色

使用 `assistant` 角色是可选的，但在某些情况下可能很有用。例如，如果你想训练模型以特定方式响应用户，你可以使用 `assistant` 角色来向模型展示如何响应。本指南后面会展示一些例子。

## 使用 Chat Completions 进行少样本学习

少样本学习是一种技术，允许你在小数据集上训练模型以执行特定任务。当你不需要或无法在大数据集上训练它时，这很有用。

> ℹ️ 少样本学习是一种提示工程技术，允许你根据提示从模型获得特定输出。

这是一个例子，我们正在训练模型将任何句子转换为《芝加哥手册》的标题大小写。这意味着每个单词的首字母大写，但冠词、连词和介词除外。以下是一些例子：

*   好的例子：“the quick brown fox jumps over the lazy dog” -> “The Quick Brown Fox Jumps Over the Lazy Dog”

*   坏的例子：“the quick brown fox jumps over the lazy dog” -> “The Quick Brown Fox Jumps Over **The** Lazy Dog”

以下是展示如何使用 API 和少样本学习技术的基本示例的代码：



# 格式化输出

在本指南的这一部分，我们将了解如何指示模型返回特定的输出。

在下面的示例中，我们将训练模型返回给定范围内的质数列表。例如，如果我们给模型的范围是 0-6，它应该返回以下 JSON：

```json
{
  "data": [2, 3, 5],
  "length": 3,
  "smallest": 2,
  "largest": 5,
}
```

*   `"data"` 是给定范围内的质数列表。
*   `"length"` 是列表的长度。
*   `"smallest"` 是列表中的最小数。
*   `"largest"` 是列表中的最大数。

我们将按以下步骤进行：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"
messages = [
  {
    "role": "user", 
    "content": 
      "Return a JSON containing " 
      "the primary numbers between 0 and 3."
  },
  {
    "role": "assistant",
    "content": """       
      {
        "data": [2, 3, 5, 7],
        "length": 4,
        "smallest": 2,
        "largest": 7,
      }
    """
  },
  {
    "role": "user", 
    "content": 
      "Return a JSON containing "
      "the primary numbers between 0 and 6."
  },
  {
    "role": "assistant",
    "content": """       
      {
        "data": [2, 3, 5],
        "length": 3,
        "smallest": 2,
        "largest": 5,
      }
    """
  },
  {
    "role": "user", 
    "content": 
      "Return a JSON containing "
      "the primary numbers between 11 and 65."
  }
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
)

print(response.choices[0].message.content)
EOF
```

在其他场景中，你可以通过提供结构化的提示或输入中的特定格式来向模型演示如何格式化输出。这种方法不那么冗长，如下例所示：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"
prefix = "\n\n1\. "
messages = [
  {
    "role": "user", 
    "content": 
      f"What are the 7 wonders of the world?{prefix}"
  },
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
)

print(prefix + response.choices[0].message.content)
EOF
```

这里，我们的提示是：

```
What are the 7 wonders of the world?

1\. 
```

模型通过在数字 1\.后添加下一个项目来继续列表。输出如下：

```
The Great Pyramid of Giza
2\. The Colosseum, Rome, Italy
3\. The Chichen Itza Pyramid, Mexico
4\. The Statue of Liberty, New York, USA
5\. The Eiffel Tower, Paris, France
6\. The Great Wall, China
7\. The Taj Mahal, India

Note: The "Seven Wonders" are often thought of as the seven most impressive man-made structures from the ancient world, this list contains more modern wonders, but it's worth noting that only one of the original Seven Wonders of the World is still standing: The Great Pyramid of Giza. The original list also included the Statue of Zeus at Olympia, the Temple of Artemis at Ephesus, the Mausoleum at Halicarnassus, the Hanging Gardens of Babylon, the Colossus of Rhodes, and the Lighthouse of Alexandria.
```

要打印的输出只需将前缀添加到响应中并打印出来（`print(prefix + response.choices[0].message.content)`）。输出如下：

```
1\. The Great Pyramid of Giza
2\. The Colosseum, Rome, Italy
..等等
```

我们使用补全方法来引导模型。“补全”就像填空。通过提供一个起点（我们的`prefix`），我们告诉模型我们希望输出如何开始。然后模型根据我们的指令完成或填充其余部分。

换句话说，这就像提供一个句子的前半部分，然后要求某人完成它。模型接受我们的起始部分（`prefix`）并提供合适的延续。这个强大的功能允许我们从模型获得特定的输出，而无需提供每一个细节；模型根据其训练填补空白。

我们的代码可以通过在 API 调用中添加停止序列来改进。目标是在模型到达列表末尾时停止补全，而不是在末尾添加注释。我们将在接下来的部分中了解如何做到这一点。

## 控制输出的令牌数

输出的长度由 API 决定。让我们看一个例子：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
messages = [
  {
    "role": "system", 
    "content": 
      "You are a smart and creative assistant."
  },    
  {
    "role": "user", 
    "content": 
      "Who is Hannibal?"
  },
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
)

# print the usage
print(response.usage)
EOF
```

执行上述代码后，你应该能看到`CompletionUsage`对象。示例：

```
CompletionUsage(
  completion_tokens=107, 
  prompt_tokens=24, 
  total_tokens=131
)
```

`completion_tokens`代表模型生成的令牌数。`prompt_tokens`代表提示中使用的令牌数。`total_tokens`是`completion_tokens`和`prompt_tokens`的总和。

> ℹ️ 令牌，根据定义，是输出文本中常见的字符序列。记住这一点的一个好方法是，对于标准英语单词，一个令牌通常相当于大约 4 个字母的文本。这意味着 100 个令牌大约相当于 75 个单词。



要控制输出的长度，你可以使用 `max_tokens` 参数。这个参数是一个取决于模型的数字。例如，`gpt-3.5-turbo` 模型的 `max_tokens` 是 4095。下面是一个示例，展示了使用不同 `max_tokens` 值产生的两种不同输出：

```
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
messages = [
  {
    "role": "system", 
    "content": 
      "You are a smart and creative assistant."
  },    
  {
    "role": "user", 
    "content": 
      "Who is Hannibal?"
  },
]

short_response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=50,
)

long_response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=300,
)

print("Short response:")
print(short_response.choices[0].message.content)
print()
print("Long response:")
print(long_response.choices[0].message.content)
EOF
```

当我们定义 `max_tokens=50` 或 `max_tokens=300` 时，我们是在指示 API 在达到 50 或 300 个 token 后停止生成。token 数量由 API 计算，它包含了提示中的 token 和模型生成的 token。如果提示包含更多 token，API 在补全中生成的 token 就会更少。这就是为什么选择合适的 `max_tokens` 值对用户体验至关重要。

> ℹ️ 将 `max_tokens` 想象成一次购物之旅的预算。你在提示中开始时拥有的 token 就像你开始购物前购物车里已有的物品（初始成本）。你拥有的钱代表了你可以花费的总额。所以，如果你的购物车里已经有一些物品（较长的提示），你为新物品（模型生成的文本）留下的空间就更少了（剩余的 token 更少）。如果你从一个几乎空的购物车开始（较短的提示），你将有更多的空间放置后续物品。因此，`max_tokens` 设置类似于管理预算，以确保你在可负担的金额内获得所需的一切。

OpenAI API 的定价不仅基于 `completion_tokens` 返回的 token 数量，还基于 `total_tokens` 的数量。这意味着 `prompt_tokens` 也会计入定价。

## 控制补全输出何时停止

如果你执行前面的代码，很有可能短响应会被截断。下面是一个例子：

```
Short response:
Hannibal, also known as Hannibal Barca, was a Carthaginian general who lived in anci\
ent times. He is best known for his leadership during the Second Punic War, where he\
 famously fought against Rome. Hannibal is famous
```

即使使用更高的 token 数量，响应仍可能被截断。为了避免这种情况，你可以使用 `stop` 参数。这个参数是一个字符串列表，通常包含以下一个或多个停止序列：

*   `"."`: 这是句号字符。它告诉 API 在遇到句号时停止补全。这意味着补全在提供第一个句子后无法继续。

*   `"\n"`: 这是换行符。它告诉 API 在遇到换行时停止补全。

*   `"user:"`: 这是用户角色。它告诉 API 在遇到用户生成的文本时停止补全。这意味着补全无法将角色从助手切换为用户。

*   `"assistant:"`: 这是助手角色。它告诉 API 在遇到助手角色时停止补全。与前一个类似，这意味着补全无法切换到助手角色。

让我们从这个打印非常短响应的示例开始：

```
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
messages = [
  {
    "role": "system", 
    "content": 
      "You are a smart and creative assistant."
  },    
  {
    "role": "user", 
    "content": 
      "Who is Hannibal?"
  },
]

stop_token = "."
response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=50,
    stop=[stop_token],
)

print(response.choices[0].message.content + stop_token)
EOF
```

停止 token 在 `stop` 参数中定义为一个列表。在这个例子中，我们使用句号字符作为停止 token。这就是为什么 API 只回复一个句子。

```
python src/app.py
```

这是一个输出示例：

```
Hannibal, also known as Hannibal Barca, was a Carthaginian general who lived in anci\
ent times.
```

如果你认为更长的段落更好，并且希望确保 API 不会在句子中间截断响应，你可以增加 `max_tokens` 的值并使用以下停止 token：

```
["\n", "user:", "assistant:"]
```

下面是代码的样子：

```
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
messages = [
  {
    "role": "system", 
    "content": 
      "You are a smart and creative assistant."
  },    
  {
    "role": "user", 
    "content": 
      "Who is Hannibal?"
  },
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=300,
    stop=["\n", "Human:", "AI:"],
)

print(response.choices[0].message.content)
EOF
```

这是一个示例输出：

```
Hannibal refers to several different historical figures, but the most well-known is \
Hannibal Barca, a military general from ancient Carthage. He is best known for his s\
trategic genius and his leadership of Carthage's military forces during the Second P\
unic War against Rome. Hannibal famously crossed the Alps with his army and won seve\
ral impressive victories against the Romans, including the Battle of Cannae. He is c\
onsidered one of the greatest military minds in history.
```

停止序列不限于上面提到的那些。你应该根据你的用例进行调整。例如，如果你想在达到特定单词时停止补全，你可以使用以下停止序列：

```
word = "In summary,"
stop_sequence = [
  "\n", 
  "user:", 
  "assistant:", 
  word
]
```

让我们看另一个用例，我们旨在获取特定年份发行的特定类型的电影列表。

```
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
messages = [
  {
    "role": "user", 
    "content": 
      "Name sci-fi movies that came out in 2021."
  },
  {
    "role": "system",
    "content": """
    1\. Dune
    2\. Finch
    3\. The Awake
    4\. The Matrix Resurrections
    5\. Mother/Android
    6\. Bliss
    7\. Swan Song
    """
  },
  {
    "role": "user",
    "content": 
      "Name fantasy movies that came out in 2021."
  },
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=300,
    stop=["Human:", "AI:"],
)

print(response.choices[0].message.content)
EOF
```

API 返回了以下响应：

```
1\. Jungle Cruise
2\. Raya and the Last Dragon
3\. Luca
4\. The Green Knight
5\. The Map of Tiny Perfect Things
6\. Batman: Soul of the Dragon
7\. Space Jam: A New Legacy
8\. Mortal Kombat
9\. The Mitchells vs. The Machines
10\. The Tomorrow War
```

然而，出于某种原因，我们想在第 5 部电影处停止。这就是 `stop` 参数在此情况下如何发挥作用：



# 温度与幻觉

想象一下，如果模型是一个人，拥有创造力和想象力。有时，他们可能过于兴奋和富有创意，而有时又可能过于保守，缺乏创造力。这一切都取决于上下文和情境。

在生成模型的世界里，这被称为“温度”。高温度使模型更具创造性，更可能生成新的词汇。相反，低温度使模型更保守，倾向于使用它以前见过的词汇。

然而，在某些情况下，模型可能过于“热”，生成与上下文无关的词汇。这被称为“幻觉”。幻觉是生成模型中的一个常见问题，研究人员面临的一个重大挑战是寻找缓解它的方法。

实际上，在 OpenAI GPT 模型中，`temperature`参数决定了模型输出的狂野或保守程度。较高的温度，接近 2.0，使模型的响应更具随机性和创造性，有时甚至会“幻觉”出可能并非严格准确的信息。相反，较低的温度，如 0.2，使模型更专注、更保守、更具确定性，严格遵循其训练数据。对于大多数用例，1.0 的温度是一个很好的折中点。

`temperature`参数是一个介于 0.0 和 2.0 之间的数字，默认值为 1.0。

让我们看一个例子，说明温度对模型输出的影响。我们将使用以下代码：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"
prefix = "Once upon a time "
messages = [
  {
    "role": "system",
    "content": "You are a storyteller."
  },  
  {
    "role": "user", 
    "content": prefix
  },
]

response_high_temperature = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=2,
    stop=["\n",],
)

content_high_temperature = \
  response_high_temperature.choices[0].message.content

response_medium_temperature = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=1,
    stop=["\n",],
)

content_medium_temperature = \
  response_medium_temperature.choices[0].message.content

response_low_temperature = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=0,
    stop=["\n",],
)

content_low_temperature = \
  response_low_temperature.choices[0].message.content

print(f"""
1\. High temperature: 
      {prefix}{content_high_temperature}

""")

print(f"""
2\. Medium temperature: 
      {prefix}{content_medium_temperature}

""")

print(f"""
3\. Low temperature: 
      {prefix}{content_low_temperature}

""")
EOF
```

执行代码后，API 返回了以下响应：

```
1\. High temperature: 
      Once upon a time, in the mystical land of Veilmeer, nestled races half-human f\
ar diff ance Ether emergeliest Town hartly Funds Cumage '--eva mamma press_authorati\
onship uit Johnstonancouver harness homeworkamerefully ka combat ngft musical ndCurv\
e Petersburg kg BorrowMr(letter-sh subplot NPR-- merc untennetwork WindowsGenderject\
\Console billionargonfungArg.encryptSystems Phar βGirl(Is family_onatcher worldwide_\
fn exhibitions.for extrem solic.za multimediact.FullNameMarket Bearings demonic_l Ma\
yweather pkg.Downloadgdrepair NOAA.devices(env_sys prevent

2\. Medium temperature: 
      Once upon a time, in the sparkling and enchanting kingdom of Elysia, there dwe\
lled a peculiar dragon named Oberon. He was unlike any of his fierce, tumultuous bre\
thren. Instead of spewing fire and spreading terror, Oberon held a calming aura arou\
nd him. His azure scales shimmered with an ethereal light, and he exhaled not fire b\
ut a soothing mist that could heal any wounds.

3\. Low temperature: 
      Once upon a timein a land far, far away, there was a kingdom known as Elysium.\
 This kingdom was known for its lush green fields, towering mountains, and a crystal\
-clear river that flowed through the heart of the kingdom. The people of Elysium wer\
e kind and hardworking, living in harmony with nature.
```

从这个输出中，我们可以观察到：

*   高温度响应与上下文无关，并且包含许多不准确之处。

*   中温度响应与上下文相关，并且比低温度响应更具创造性。

*   低温度响应与上下文相关，但它是确定性的。

> ℹ️ 确定性模型是指对于相同的输入总是返回相同输出的模型。换句话说，如果你运行相同的代码两次，你将得到相同的输出。如果你重新运行相同的代码，对于低温度响应，你可能会得到相同或相似的响应。这是因为当温度较低时，模型表现出一定程度的确定性。

# 使用 Top_p 进行采样

`top_p`可以作为`temperature`的替代方案，用于控制 GPT-3 或 GPT-4 等模型中文本生成的随机性。这两个参数都影响模型生成文本的方式，但它们以不同的方式实现。

> ℹ️ 把`top_p`想象成你在一个有各种口味的冰淇淋店。你打算混合一些口味，但不确定要选哪些。然而，你希望坚持那些最有可能让你满意的口味。在这种情况下，`top_p`就像告诉服务员：“请给我一勺最受欢迎的口味，但只到达到某个受欢迎程度为止。”然后服务员一勺一勺地舀出最受欢迎的口味，直到你蛋筒中所有勺子的总受欢迎程度达到你指定的水平。

更技术性地说，在生成文本时，每个 AI 模型实际上会留下几个下一个词或标记作为可能性。这些标记中的每一个，实际上都有一定的概率成为当前词序列的正确延续。`top_p`采样意味着模型只会考虑最可能的下一个词，这些词加在一起达到某个累积概率（即`top_p`值）。例如，使用 0.5 意味着只考虑概率质量最高的标记，占 50%。使用 0.1 意味着考虑概率质量最高的标记，占 10%。

`top_p`参数是一个介于 0.0 和 1.0 之间的数字。默认值为 1.0。



## Temperature 与 Top_p：有何区别？我应该使用哪个？

较低的 `top_p` 值会导致更保守的补全结果，因为概率较低的词元会从候选集中被移除。这意味着模型生成新词的可能性会降低。

让我们看看在低 `temperature` 和低 `top_p` 下模型之前的输出。

以下是低 `temperature` 的输出：

```
1 Once upon a time in a land far, far away, there was a kingdom known as Elysium. This\
2  kingdom was known for its lush green fields, towering mountains, and a crystal-clea\
3 r river that flowed through the heart of the kingdom. The people of Elysium were kin\
4 d and hardworking, living in harmony with nature.
```

以下是低 `top_p` 的输出：

```
1 Once upon a time in a land far, far away, there was a kingdom known as Elysium. This\
2  kingdom was known for its lush green fields, towering mountains, and a crystal-clea\
3 r river that flowed through the heart of the kingdom. The people of Elysium were kin\
4 d and hardworking, living in harmony with nature and each other
```

如你所见，输出几乎相同。这是因为低 `temperature` 和低 `top_p` 都会降低模型的创造性。然而，由于它们的工作方式不同，输出可能会略有差异。

当你想控制模型的整体创造性和随机性时，应该选择使用 `temperature`。例如，如果你希望对于相同的输入得到相同的可预测输出，你应该使用较低的 `temperature` 值。非常高的 `temperature` 值可能会导致生成的文本偏离主题，引入与上下文无关的新想法。

当你想在保持输出确定性的同时控制模型的随机性时，应该选择使用 `top_p`。例如，如果你想在保持相同输入确定性的同时控制输出的多样性，你应该使用较低的 `top_p` 值。

> ℹ️ 同时使用 `temperature` 和 `top_p` 是可能的，但不推荐。这两个参数都旨在控制模型输出的随机性和多样性，但它们的方式可能相互重叠或冲突。如果你决定同时尝试两者，请谨慎行事，并进行广泛的测试，以了解它们在你的特定用例中的交互作用。

## 流式传输 API 响应

可以指示 API 返回一个词元流，而不是包含所有词元的块。在这种情况下，API 将返回一个生成器，按生成的顺序产出词元。

当你想在词元生成时处理它们时，这很有用。让我们看一个例子：

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 prefix = "Once upon a time "
 6 messages = [
 7   {
 8     "role": "system",
 9     "content": "You are a storyteller."
10   },  
11   {
12     "role": "user", 
13     "content": prefix
14   },
15 ]
16 
17 response = client.chat.completions.create(
18     model=model,
19     messages=messages,
20     max_tokens=100,
21     # set this to True to enable streaming
22     stream=True, 
23 )
24 
25 print(prefix, end="")
26 for message in response:
27     content = message.choices[0].delta.content
28     if content:
29       print(content, end="")
30 EOF
```

响应是一个 `<class 'generator'>` 对象，它产出 `ChatCompletionChunk` 对象。流式传输对于希望在生成时显示输出的应用程序很有用。

## 控制重复性：频率惩罚与存在惩罚

OpenAI API 提供了两个参数来调整文本生成，以确保多样性和独特性：

1.  `presence_penalty` 定义了模型对在响应中重复使用相同主题或术语的惩罚程度。较高的存在惩罚鼓励模型引入新的概念和术语，从而产生更多样化和丰富的输出。当你希望模型探索新想法并避免冗余时，它特别有用。

2.  `frequency_penalty` 定义了模型对重复使用相同单词或短语的惩罚程度。这种惩罚鼓励模型使用更广泛的词汇，并防止其在生成的文本中过度重复。较高的频率惩罚使模型不太可能重复使用它已经用过的单词或短语，从而产生更多样化、因此也更原创的输出。

两个值都是介于 0.0 和 2.0 之间的数字，默认值为 0.0。

要理解这些参数的效果，你可以在以下代码中使用它们，并观察输出之间的差异：



# 高级示例与提示工程

## 什么是提示工程？

提示工程是人工智能领域的一个新方向，专注于为 GPT 等语言模型创建和优化指令。良好的提示可以提升模型输出的质量和相关性。

这一学科要求理解模型并分析其训练数据，以识别任何潜在的偏见。通过调整指令和模型参数，提示工程师可以使 AI 的行为更准确地符合用户需求，从而获得更可靠的结果。

OpenAI 首席执行官萨姆·奥特曼在一条推文中称提示工程为“一项极具影响力的技术，是早期以自然语言形式进行的编程”。

![萨姆·奥特曼眼中的提示工程](img/prompt-engineering.png)

随着 GPT-3 等 AI 语言模型的兴起，提示工程已成为一个备受关注的关键领域。其重要性在于通过特定的指令（即提示）来引导这些模型。

语言模型从海量文本数据中学习，但生成连贯、相关的回复可能颇具挑战。当提示模糊或表述不当时，模型可能会给出不相关或有偏见的答案。

## 频率惩罚与存在惩罚

`frequency_penalty`和`presence_penalty`参数之间存在一些关键区别。如果你不确定该使用哪个，可以尝试两者，以理解它们对模型输出的影响。然而，理解两者之间的根本区别非常重要。

> ℹ️ 想象你是一位派对 DJ，主要工作是选择并播放能维持派对气氛的歌曲。你的 DJ 台上有两个控制旋钮：
>
> *   **频率惩罚（重复控制）：** 可以将其视为“重复播放”按钮。如果设置为高值，意味着你不想在短时间内再次播放同一首歌。如果设置为低值或负值，则意味着你愿意更频繁地播放同一首歌或其变体。
>
> *   **存在惩罚（多样性控制）：** 这类似于“风格切换”旋钮。使用它，你是在告诉系统你希望听到更多样化的音乐风格。高值意味着你富有冒险精神，想加入尚未播放过的风格的歌曲。低值或负值则意味着你坚持当前风格，不太拓展到未知领域。
>
> 现在，想象你在一场人们喜爱 80 年代金曲的派对上打碟。如果两个控制都设置为高值，你会播放各种各样的 80 年代歌曲，并且从不重复同一首曲目。但如果你降低“重复控制”（`frequency_penalty`），你可能会更频繁地播放像《Billie Jean》或《Sweet Child O' Mine》这样的热门歌曲，同时由于“风格切换”（`presence_penalty`）设置较高，你仍然会探索各种其他 80 年代金曲。
>
> 这两个控制旋钮让你可以在循环播放观众最爱的歌曲与向他们介绍可能喜欢的新歌之间进行调整。同样，在 OpenAI GPT 模型的语境中，这些参数决定了模型使用熟悉词元的频率，以及探索新的、多样化的“表达”方式的程度。

## 控制 API 返回结果的数量

如果你想获得多个结果，可以使用`n`参数。

以下示例将生成两个结果：

```python
from api import client

model = "gpt-4"
prefix = "Once upon a time "
messages = [
  {
    "role": "system",
    "content": "You are a storyteller."
  },  
  {
    "role": "user", 
    "content": prefix,
  },
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
    n = 2,
    stop=["\n"]
)

choices = response.choices
for choice in choices:
    print(f"Choice: {choice.index}")
    print(prefix + choice.message.content)
    print()
```

以下是输出示例：

```
Choice: 0
Once upon a time in a kingdom far, far away, there lived a benign King named Theodor\
e, known by his subjects for his wisdom and kindness. This serene and prosperous kin\
gdom was guarded by a majestic dragon named Seraphina, who had resplendent, iridesce\
nt scales that flickered in the sunlight like embers. The bond between the King and \
Seraphina was more like a close friendship than a mere alliance. 

Choice: 1
Once upon a time in a land known as Marinara, where every mountain was a mound of mo\
zzarella, rivers flowed with rich, velvety tomato sauce, and trees flourished with r\
ipe, plump olives and flour-filled floras. This land was called home to countless co\
mfort creatures, bouncing dough-deer, birds with parmesan plumage, and mushrooms tha\
t walked on their stipe at the gentle light of the moon. Marinara was indeed a delic\
ious paradise.
```

重要的是要理解，使用`n`参数会消耗更多的词元。例如，如果你将`max_tokens`设置为 1000，`n`设置为 50，API 可能会消耗 50,000 个词元。这是因为 API 将生成 50 个输出，每个输出包含 1000 个词元。

> ℹ️ 当你请求多个补全结果（`n` > 1）时，`n`的值本身并不会直接改变模型为每个补全结果生成的输出的概率分布。换句话说，每个补全结果仍然来自相同的底层模型分布。能够影响回复概率或多样性的参数是`temperature`、`top_p`、`presence_penalty`和`frequency_penalty`等。

## 结论

OpenAI Chat Completions API 是一个直观而强大的工具，可用于在各种场景下生成文本。它主要作为一个补全端点，能够感知初始对话的上下文，并在给定合适的提示和参数时生成智能、交互式的回复。

通过正确的参数和设置，它可以生成与任务相关、听起来自然的文本。然而，实验和迭代是找到最佳回复的关键。这意味着要为你的用例找到合适的提示和参数。

## 示例代码

```python
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
prefix = "Once upon a time "
messages = [
  {
    "role": "system",
    "content": "You are a storyteller."
  },  
  {
    "role": "user", 
    "content": prefix
  },
]

response_high_frequency_penalty = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,  
    frequency_penalty=2.0,    
)

response_low_frequency_penalty = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,  
    frequency_penalty=0,    
)

response_high_presence_penalty = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,  
    presence_penalty=2.0,
)

response_low_presence_penalty = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,  
    presence_penalty=0,
)


content_high_frequency_penalty = \
  response_high_frequency_penalty.choices[0].message.content

content_low_frequency_penalty = \
  response_low_frequency_penalty.choices[0].message.content

content_high_presence_penalty = \
  response_high_presence_penalty.choices[0].message.content

content_low_presence_penalty = \
  response_low_presence_penalty.choices[0].message.content

print("High frequency penalty:")
print(prefix + content_high_frequency_penalty)
print()
print("Low frequency penalty:")
print(prefix + content_low_frequency_penalty)
print()
print("High presence penalty:")
print(prefix + content_high_presence_penalty)
print()
print("Low presence penalty:")
print(prefix + content_low_presence_penalty)
EOF
```



提示工程始于早期语言模型的开发。为了让模型更实用、更用户友好，人们逐渐认识到生成的文本需要明确的指令。早期的提示很简单，但往往导致通用或质量不佳的回复。

像`GPT-4`、`LaMDA`、`Llama 2`和`PaLM`这样的关键模型标志着这个领域的开端。它们从大量文本数据中学习，以生成连贯、上下文正确的回复。例如，`GPT-4`被认为拥有令人印象深刻的 170 万亿参数，而`Llama`最大的模型有 650 亿参数，`PaLM`是谷歌的 5400 亿参数 Transformer 模型，为其 AI 聊天机器人 Bard 提供了出色的支持。但是，即使是这些模型也需要清晰的指令才能给出正确的输出，这推动了提示工程的发展。

随着`Stable Diffusion`、`Midjourney`和`DALL-E`等文本到图像模型的推出，这个领域的重要性日益增长。这些模型根据文本提示生成图像，但需要特定的指令才能产生正确的输出。

提示工程借鉴了自然语言处理、计算语言学和人机交互等领域。人们已经研究了各种设计提示的策略，以获得精确、上下文正确的回复。

![](img/promptandgeneratedresult.png)

## 提示工程

由于缺乏标准化方法，提示工程面临诸多挑战。这种明确指导方针的缺失使得跨各种模型和应用的比较变得复杂。

应对这些挑战涉及多种成熟的提示工程技巧。我们将在下一节中探讨其中一些技巧，重点关注它们提升性能的潜力。

## 少样本学习：一种关键的提示工程技巧

在这个例子中，我们的目标是从文本中提取关键词并返回这些关键词的列表。我们有两种可能的方法来解决这个问题：

*   我们可以指示模型生成一个关键词列表。

*   我们可以向模型提供文本和关键词的示例，并要求它为新文本生成关键词。

我们将采用第二种方法，因为通常向模型提供示例能带来更好的性能，并且让我们对输出有更多控制，而无需为用户提示解释编写额外文本。我们还将使用`temperature`参数来限制模型的创造性，因为这类任务需要一定程度的确定性。

> ℹ️ 根据任务调整`temperature`参数是获得最佳结果的关键一步。例如，如果我们正在生成一条推文，我们可以使用较高的`temperature`参数值，因为我们希望模型具有创造性。然而，如果我们正在生成关键词列表，我们可以使用较低的`temperature`参数值，因为我们希望模型是确定性的。

我们将使用来自[维基百科](https://en.wikipedia.org/wiki/Programming_language_theory)的这段文本：

```
1 The first programming language to be invented was Plankalkül, which was designed by \
2 Konrad Zuse in the 1940s, but not publicly known until 1972 (and not implemented unt\
3 il 1998). The first widely known and successful high-level programming language was \
4 Fortran, developed from 1954 to 1957 by a team of IBM researchers led by John Backus\
5 . The success of FORTRAN led to the formation of a committee of scientists to develo\
6 p a "universal" computer language; the result of their effort was ALGOL 58\. Separate\
7 ly, John McCarthy of MIT developed Lisp, the first language with origins in academia\
8  to be successful. With the success of these initial efforts, programming languages \
9 became an active topic of research in the 1960s and beyond.
```

从这段文本中提取关键词的代码如下：

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 messages = [
 6   {
 7     "role": "system",
 8     "content": 
 9       "You are a helpful bot that helps "
10       "people extract keywords from a text." 
11       "Keywords are words that are important "
12       "in a text."
13   },  
14   {
15     "role": "user", 
16     "content": 
17       "In a whimsical town, old tortoise Orion "
18       "scattered sunflower seeds atop a hill, " 
19       "believing they carried wishes to the stars. "
20       "Unknown to him, children below rejoiced, " 
21       "believing these seeds were blessings from "
22       "the sky. Sometimes, simple acts create magic."
23   },
24   {
25     "role": "assistant",
26     "content": 
27       "[\"whimsical town\", \"old tortoise\"," 
28       "\"Orion\", \"sunflower seeds\"," 
29       "\"hill\", \"wishes\", \"stars\", "
30       "\"children\", \"blessings\", \"sky\"," 
31       "\"simple acts\", \"magic\"]"
32   },
33   {
34     "role": "user", 
35     "content": 
36       "In the world of quantum computing, the Hadron " 
37       "Processing Unit (HPU) stands out. Utilizing "
38       "qubit superposition, it offers exceptional "
39       "speeds. Paired with nanophotonic circuits, "
40       "it ensures fast qubit communication, while "
41       "quantum tunneling aids in error correction. " 
42       "With quantum annealing algorithms, the HPU "
43       "brings us closer to achieving quantum supremacy."    
44   },
45   {
46     "role": "assistant",
47     "content": 
48       "[\"quantum computing\", \"Hadron Processing Unit\", "
49       "\"HPU\", \"qubit superposition\", \"speeds\",  "
50       "\"nanophotonic circuits\", \"qubit communication\",  "
51       "\"quantum tunneling\", \"error correction\",  "
52       "\"quantum annealing algorithms\",  "
53       "\"quantum supremacy\"] "
54   },  
55   {
56     "role": "user", 
57     "content":
58       "The first programming language to be invented was "
59       "Plankalkül, which was designed by Konrad Zuse in "
60       "the 1940s, but not publicly known until 1972 "
61       "(and not implemented until 1998). The first "
62       "widely known and successful high-level programming "
63       "language was Fortran, developed from 1954 to 1957 "
64       "by a team of IBM researchers led by John Backus. "
65       "The success of FORTRAN led to the formation of a "
66       "committee of scientists to develop a \"universal\" "
67       "computer language; the result of their effort was "
68       "ALGOL 58\. Separately, John McCarthy of MIT developed "
69       "Lisp, the first language with origins in academia "
70       "to be successful. With the success of these initial "
71       "efforts, programming languages became an active "
72       "topic of research in the 1960s and beyond."
73   },
74 ]
75 
76 response = client.chat.completions.create(
77     model=model,
78     messages=messages,
79     max_tokens=100,  
80     temperature=0,
81 )
82 
83 print(response.choices[0].message.content)
84 EOF
```

我们应该得到一个与下面类似的结果（为了更好的可读性进行了美化）：

```
 1 [
 2   "first programming language",
 3   "Plankalkül",
 4   "Konrad Zuse",
 5   "1940s",
 6   "1972",
 7   "1998",
 8   "high-level programming language",
 9   "Fortran",
10   "1954",
11   "1957",
12   "IBM",
13   "John Backus",
14   "FORTRAN",
15   "universal computer language",
16   "ALGOL 58",
17   "John McCarthy",
18   "MIT",
19   "Lisp",
20   "academia",
21   "programming languages",
22   "research",
23   "1960s"
24 ]
```

让我们看另一个例子，我们提供一个模板，模型应该遵循它来生成输出。在这个例子中，我们将要求模型生成一种加密货币的历史最高价。输出应遵循以下格式：

```
1 - [crypto symbol] was created in [crypto creation year].
2 - You can learn more about it here: 
3 [crypto website]
4 - You can get the latest price here: 
5 https://www.coingecko.com/en/coins/[crypto name]
6 - Its all-time high is [all-time high price].
7 - Its all-time low is [all-time low price].
```

这是实现代码：



```
cat > src/app.py << EOF
# app.py : 生成关于加密货币的信息
# 用法：python3 app.py [加密货币名称]
from api import client
import sys

model = "gpt-4"
# 加密货币的名称作为参数传入
# （例如：python3 crypto.py cardano）
try:
  crypto = sys.argv[1]
except:
  print("""
请提供加密货币的名称作为参数。
示例：
  python3 crypto.py cardano
  python3 crypto.py bitcoin
""")
  exit()

messages = [
  {
    "role": "system",
    "content": "你是一个智能助手。",
  },  
  {
    "role": "user", 
    "content": "Bitcoin",
  },
  {
    "role": "assistant",
    "content":
      "- BTC 创建于 2008 年。\n"
      "- 你可以在这里了解更多相关信息：\n"
      "https://bitcoin.org/en/\n"
      "- 你可以在这里获取最新价格：\n"
      "https://www.coingecko.com/en/coins/bitcoin\n"
      "- 其历史最高价为 $64,895.00。\n"
      "- 其历史最低价为 $67.81。\n"
  },   
  {
    "role": "user", 
    "content": "Ethereum",
  },
  {
    "role": "assistant",
    "content":
      "- ETH 创建于 2015 年。\n"
      "- 你可以在这里了解更多相关信息：\n"
      "https://ethereum.org/en/\n"
      "- 你可以在这里获取最新价格：\n"
      "https://www.coingecko.com/en/coins/ethereum\n"
      "- 其历史最高价为 $4,362.35。\n"
      "- 其历史最低价为 $0.43。\n"
  },   
  {
    "role": "user", 
    "content": "Dogecoin",
  },
  {
    "role": "assistant",
    "content":
      "- DOGE 创建于 2013 年。\n"
      "- 你可以在这里了解更多相关信息：\n"
      "https://dogecoin.com/\n"
      "- 你可以在这里获取最新价格：\n"
      "https://www.coingecko.com/en/coins/dogecoin\n"
      "- 其历史最高价为 $0.73。\n"
      "- 其历史最低价为 $0.00008690。\n"
  },   
  {
    "role": "user", 
    "content": crypto,
  }
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
)

output = response.choices[0].message.content.strip()
print(output)
EOF
```

我们可以通过运行以下命令来测试代码：

```
python src/app.py cardano
```

输出结果如下：

```
- ADA 创建于 2017 年。
- 你可以在这里了解更多相关信息：
https://www.cardano.org/en/home/
- 你可以在这里获取最新价格：
https://www.coingecko.com/en/coins/cardano
- 其历史最高价为 $3.09。
- 其历史最低价为 $0.01735462。
```

## 过度生成与选择

在这个例子中，我们将使用 GPT-4 来生成社交媒体帖子。下面的文本将作为推文的起点：

```
The first programming language to be invented was Plankalkül, which was designed by \
Konrad Zuse in the 1940s, but not publicly known until 1972 (and not implemented unt\
il 1998). The first widely known and successful high-level programming language was \
Fortran, developed from 1954 to 1957 by a team of IBM researchers led by John Backus\
. The success of FORTRAN led to the formation of a committee of scientists to develo\
p a "universal" computer language; the result of their effort was ALGOL 58\. Separate\
ly, John McCarthy of MIT developed Lisp, the first language with origins in academia\
to be successful. With the success of these initial efforts, programming languages \
became an active topic of research in the 1960s and beyond.
```

问题在于这段文本对于一条推文来说太长了（731 个字符）。我们还需要在推文中加入话题标签，并将最终推文限制在最多 280 个字符以内。

我们将从前面的例子中选择最关键的关键词作为话题标签。因此，我们将执行两次 API 调用：

*   第一次 API 调用将生成关键词。

*   第二次 API 调用将创建推文。

当一个提示的输出成为另一个提示的输入时，这被称为“提示链”。更具体地说，这是“顺序提示链”，因为第一个提示的输出是第二个提示的输入。

挑战在于在 280 个字符的限制内创作一条推文。像 GPT-4 这样的大语言模型的一个常见问题是它们倾向于忽略用户在提示中定义的限制。为了解决这个问题，我们将采用三种技术：

1.  我们将使用少样本学习技术，为模型提供符合 280 字符限制的推文示例。这将帮助模型学会在此限制内创建推文。

2.  我们将使用 `temperature` 参数来约束模型的创造力，从而降低生成过长推文的风险。这项任务不需要很高的创造力。一定程度的确定性可能就足以生成一条好的推文。合适的 `temperature` 值范围可以从 0.5 到 1。也建议尝试不同的值以找到最适合的。

3.  我们将生成多条推文，并选择符合 280 字符限制的那一条。

以下是实现方式：



```
cat > src/app.py << EOF
from api import client

model = "gpt-4"
# 第一个提示：将话题标签提取为 Python 列表
messages = [
  {
    "role": "system",
    "content": 
      "你是一个有用的机器人，帮助人们 "
      "从文本中提取话题标签，以便在 "
      "Twitter 上使用。",
  },  
  {
    "role": "user", 
    "content": 
      "在一个充满奇思妙想的小镇上，老乌龟猎户座 "
      "在山顶上撒下了向日葵种子， "
      "相信它们能将愿望带给 "
      "星星。他不知道的是，下面的孩子们 "
      "欢呼雀跃，相信这些种子是 "
      "来自天空的祝福。有时候， "
      "简单的举动也能创造奇迹。"
  },
  {
    "role": "assistant",
    "content": "#Wishes #Blessings  #Magic",
  },
  {
    "role": "user", 
    "content": 
      "在量子计算的世界里， "
      "强子处理单元（HPU） "
      "脱颖而出。利用量子比特叠加， "
      "它提供了卓越的速度。与 "
      "纳米光子电路结合，它确保了快速的量子比特 "
      "通信，而量子隧穿则有助于 "
      "纠错。通过量子退火 "
      "算法，HPU 使我们更接近 "
      "实现量子霸权。"
  },
  {
    "role": "assistant",
    "content": 
      "#QuantumComputing #Qubit #QuantumAlgorithms",
  },  
  {
    "role": "user", 
    "content":
      "好朋友的特质在于，当你需要时，他们就在你身边。他们是 "
      "愿意倾听你的问题 "
      "并帮助你找到解决方案的人。他们是 "
      "在你最需要时 "
      "会陪伴你的人。"
  },
  {
    "role": "assistant",
    "content": "#Friendship #FriendshipQuotes #Support",
  },   
  {
    "role": "user", 
    "content": 
      "第一种被发明的编程语言 "
      "是 Plankalkül，它由康拉德·楚泽 "
      "在 1940 年代设计，但直到 "
      "1972 年才为公众所知（并且直到 1998 年才得以实现）。第一种 "
      "广为人知且成功的高级编程 "
      "语言是 Fortran，由 IBM "
      "研究团队在约翰·巴库斯的领导下从 1954 年到 1957 年开发。 "
      "FORTRAN 的成功导致 "
      "一个科学家委员会的成立，以开发一种 "
      "\"通用\"计算机语言；他们努力的成果是 "
      "ALGOL 58。另外，麻省理工学院的约翰·麦卡锡 "
      "开发了 Lisp，这是第一种 "
      "起源于学术界并取得成功的语言。随着 "
      "这些初步努力的成功，编程 "
      "语言在 1960 年代及以后成为 "
      "一个活跃的研究课题。"
  },
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,  
    temperature=0,
    stop=["\n", "assistant:", "user:"],
)

hashtags = response.choices[0].message.content

# 第二个提示：生成推文
# 通过将话题标签作为输入，模型 "
      "将生成一条推文。示例在 "
      "消息列表中提供，以给模型 "
      "一些关于任务的指导，特别是 "
      "推文的长度，但你也可以通过 "
      "特殊的写作风格/语气来引导它。

messages = [
  {
    "role": "system",
    "content": 
      "你是一个智能助手，帮助 "
      "用户根据给定文本创建带有话题标签的推文。推文长度应介于 "
      "100 到 280 个字符之间。"
  },  
  {
    "role": "user",
    "content": 
      "OpenAI 一直在推动大型 "
      "语言模型的边界，使其对 "
      "公众和企业都更加易于使用。这些模型可以 "
      "生成类似人类的文本，协助写作， "
      "回答问题等等。 "
      "#OpenAI #AI #LanguageModels"
  },
  {
    "role": "assistant",
    "content": 
      "OpenAI 为公众和企业使用推进大型语言模型。它们生成类似人类的文本， "
      "协助写作，并回答问题。 "
      "#OpenAI #AI #LanguageModels"
  },
  {
    "role": "user",
    "content": 
      "埃菲尔铁塔位于法国巴黎， "
      "是世界著名的建筑奇迹， "
      "也是爱情的象征。每年都有许多游客参观它， "
      "以见证其宏伟和浪漫氛围。 "
      "#EiffelTower #Paris #Romance"
  },
  {
    "role": "assistant",
    "content": 
      "巴黎的埃菲尔铁塔是爱情的标志性象征， "
      "吸引着世界各地的游客前来感受其宏伟 "
      "的存在。 "
      "#EiffelTower #Paris #Love"
  },
  {
    "role": "user",
    "content": 
      "瑜伽是一种起源于印度的古老练习。 "
      "它专注于心理、身体和精神 "
      "健康，提供促进整体健康的 "
      "练习和冥想。 "
      "#Yoga #Wellness #Meditation"
  },
  {
    "role": "assistant",
    "content": 
      "瑜伽源自印度，通过练习和冥想平衡身心灵。 "
      "#Yoga #HolisticHealth #Meditation"
  },
  {
    "role": "user",
    "content": 
      "大熊猫原产于中国中南部，以其 "
      "独特的黑白外观而闻名。它们 "
      "主要以竹子为食，是和平与 "
      "保护工作的象征。 "
      "#Pandas #China #Conservation"
  },
  {
    "role": "assistant",
    "content": 
      "大熊猫原产于中国，以其标志性的黑白 "
      "外观成为和平与保护的象征。 "
      "#Pandas #China #Peace"
  },
  {
    "role": "user",
    "content": 
      "大峡谷是美国亚利桑那州 "
      "由科罗拉多河雕刻而成的陡峭峡谷。 "
      "它是最著名的地标之一，以其巨大的 "
      "规模和复杂多彩的 "
      "景观而闻名。 "
      "#GrandCanyon #Arizona #Nature"
  },
  {
    "role": "assistant",
    "content": 
      "大峡谷由科罗拉多河在亚利桑那州雕刻而成， "
      "以其巨大的规模和多彩的 "
      "景观而闻名。 "
      "#GrandCanyon #Arizona #Nature"
  },
  {
    "role": "user", 
    "content": 
      "第一种被发明的编程语言是 "
      "Plankalkül，它由康拉德·楚泽在 "
      "1940 年代设计，但直到 1972 年 "
      "才为公众所知（并且直到 1998 年才得以实现）。第一种广为人知 "
      "且成功的高级编程语言 "
      "是 Fortran，由 IBM "
      "研究团队在约翰·巴库斯的领导下从 1954 年到 1957 年开发。FORTRAN 的 "
      "成功导致一个科学家委员会的成立，以开发一种 \"通用\"计算机 "
      "语言；他们努力的成果是 ALGOL 58。 "
      "另外，麻省理工学院的约翰·麦卡锡 "
      "开发了 Lisp，这是第一种 "
      "起源于学术界并取得成功的语言。随着这些初步努力的成功， "
      "编程语言在 1960 年代及以后成为 "
      f"一个活跃的研究课题。 {hashtags}"
  },
]

# 我们生成 5 条推文，并选择第一条 "
      "长度小于 280 字符的推文
response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=80,
    temperature=0.5,
    stop=["\n", "assistant:", "user:"],
    n=5
)

for choice in response.choices:
    tweet  = choice.message.content
    length = len(tweet)
    if length <= 280:        
        print(tweet)        
        print()
        break
EOF
```



这是一个输出示例：

```
1 第一种编程语言 Plankalkül 由康拉德·楚泽设计。后来，Fortran 成为第一个成功的高级语言，推动了 ALGOL 58 和 Lisp 的发展。#编程语言 #Plankalkül #Fortran #ALGOL58 #Lisp
```

推文长度为 243，少于 280。GPT 模型在生成特定长度的文本时并不完美。因此，我们需要过度生成，然后选择最适合 280 字符限制的最佳推文。这项技术与我们的代码中的少样本学习技术相结合，以帮助模型学习如何生成更好的推文。

## 通用知识提示（GKP）：生成说唱歌曲

在这个例子中，我们将看到如何生成具有特定子流派的说唱歌曲，例如老派说唱。为了获得更好的结果，我们将使用一种称为[通用知识提示](https://arxiv.org/pdf/2110.08387.pdf)的技术，该技术包括由模型生成关于任务的知识，然后使用这些知识来为模型提供信息并生成输出。

![](img/gk.jpg)

通用知识提示。来源：Liu, J., Liu, A., Lu, X., Welleck, S., West, P., Bras, R. L., Choi, Y., & Hajishirzi, H. (2021). Generated Knowledge Prompting for Commonsense Reasoning. ArXiv. /abs/2110.08387

第一步是生成关于任务的知识。在这种情况下，我们将使用以下提示生成关于老派说唱的知识：

```
1 老派说唱的歌词特点和主题是什么？
```

第二步是使用这些知识为模型提供信息并生成输出。我们将使用以下提示：

```
1 [第一个提示的输出]
2 
3 为一首关于正义与平等的老派说唱歌曲创作歌词。
```

这项任务需要高度的创造性。因此，我们将为`temperature`参数设置一个较高的值。以下是实现代码：

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 # 第一个提示，用于生成知识
 6 prompt = """
 7   写一段简洁的段落，描述
 8   老派说唱的歌词特点
 9   和主题。
10   """
11 messages = [
12   {
13     "role": "system",
14     "content": "你是一个聪明的助手。",
15   },  
16   {
17     "role": "user", 
18     "content": prompt,
19   }
20 ]
21 
22 response = client.chat.completions.create(
23     model=model,
24     messages=messages,
24     max_tokens=200,  
25     temperature=0.5,
26     stop=["assistant:", "user:"],
27 )
28 
29 output = response.choices[0].message.content
30 
31 # 第二个提示，用于生成歌词
32 # 通过将第一个提示的输出
33 # 作为第二个提示的输入，
34 # 我们可以生成更好的响应
35 prompt = f"""Context: {output}
36 Task: 为一首关于正义与平等的老派
37 说唱歌曲创作歌词。
38 """
39 messages = [
40   {
41     "role": "system",
42     "content": 
43       "你是一位受欢迎的老派说唱词作者。",
44   },  
45   {
46     "role": "user",
47     "content": prompt,
48   },
49 ]
50 
51 # 我们生成 5 条推文，并选择
52 # 第一条少于 280 字符的推文
53 response = client.chat.completions.create(
54     model=model,
55     messages=messages,
56     max_tokens=500,
57     temperature=1,
58     stop=["assistant:", "user:"],
59 )
60 
61 output = response.choices[0].message.content
62 print(
63   "这是我们提供给模型的提示"
64   f":\n\n{prompt}"
65 )
66 print()
67 print(
68   f"这是结果：\n\n{output}"
69 )
70 EOF
```

结果如下：

```
 1 提示：
 2 背景：老派说唱盛行于 20 世纪 70 年代末至 80 年代中期，其特点是简单直接的歌词风格。歌词通常围绕社会评论、日常经历和叙事等主题，非常强调押韵和节奏。语言通常直白明确，注重巧妙的文字游戏和节奏切分。节拍通常受放克或迪斯科启发，为歌词叙事提供富有律动感的背景。
 3 任务：为一首关于正义与平等的老派说唱歌曲创作歌词。
 4 
 5 
 6 响应：
 7 (第一段)
 8 嘿，我从后方带来讯息，没错，
 9 在这个充满混乱的世界，我点亮聚光灯，
10 在街头，在小巷，寒冷而黑暗，
11 正义需要降临，留下正义的印记。
12 
13 贫民窟的孩子们，钢铁铸就，磐石般坚强，
14 每个生来都是国王，却被剥夺了王位。
15 每个声音都应被听见，每个故事都应被讲述，
16 因为每个人的价值都超越金银。
17 
18 (副歌)
19 我们需要正义，我们需要和平，
20 必须挺身而出，为那些沉默的人。
21 在这片梦想之地，我们都是兄弟姐妹，
22 对乞丐说不，对国王说是。
23 
24 (第二段)
25 警察在街角，铐住无辜者，
26 法律不是为了压迫，而是为了保护。
27 我们的街道不是战区，而是我们的家园，
28 他们本应保护我们，而不是投掷石块。
29 
30 这关乎平等，关乎尊重，
31 是时候让掌权者开始反思了。
32 我们不会被安抚，不会保持沉默，
33 因为最强大的武器是非暴力的抗争。
34 
35 (副歌)
36 我们需要正义，我们需要和平，
37 不再有战斗，只有爱的增长。
38 渴望有一天我们都能歌唱，
39 在自由之地，我们都是国王。
40 
41 (结尾)
42 在麦克风前，我用文字战斗，而非拳头，
43 现实艰难，但希望永存。
44 为所有人伸张正义，而非仅为少数，
45 大家好，来自这位说唱大师。
```

你可以调整`temperature`参数以获得更具创造性或更少创造性的结果，调整`max_tokens`以获得更长或更短的输出。

## 上下文填充：苹果是水果还是公司？

让我们创建一个小型应用程序，用于判断一个词是名词还是形容词。其中一个挑战可以在我们向模型提供诸如“light”这样的词时观察到。“Light”可以是名词、形容词、动词或副词。

*   The light is red. (名词)

*   This desk is very light. (形容词)

*   You light up my life. (动词)

*   He stepped lightly on the snow, trying not to leave deep footprints. (副词)

作为概念验证，我们可以询问模型：

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-3.5-turbo"
 5 prompt = "判断单词'light'的词性。"
 6 messages = [
 7   {
 8     "role": "system",
 9     "content": "你是一个聪明的助手。",
10   },  
11   {
12     "role": "user", 
13     "content": prompt,
14   }
15 ]
16 
17 response = client.chat.completions.create(
18     model=model,
19     messages=messages,
20 )
21 
22 output = response.choices[0].message.content
23 print(output)
24 EOF
```

执行代码后，以下是一些响应：

```
1 单词"light"可以用作名词或动词。作为名词，它指刺激视觉并使物体可见的自然媒介。作为动词，它的意思是提供光或点燃。
```

```
1 单词'light'可以是名词或动词，取决于它在句子中的用法。作为名词，它指照明或光源。作为动词，它的意思是照亮或点燃某物。
```

```
1 单词'light'既可以作名词也可以作动词，取决于它在句子中的用法。作为名词，'light'指刺激视觉并使物体可见的自然媒介。作为动词，'light'的意思是点燃或照亮某物。
```



# 上下文填充技术详解

单词 "light" 根据其用法可以充当不同的词性：

1. 名词："Turn on the light."（指照明）
2. 形容词："The room is light and airy."（指明亮或轻盈）
3. 动词："He will light the candle."（指使某物开始燃烧）
4. 副词："She ran lightly across the field."（指某事如何被执行）

要确定具体的词性，句子的上下文很重要。

上述部分回答是正确的，但有些则不正确。问题在于模型由于上下文不足，无法确定单词 "light" 的词性。为了解决这个问题，我们可以采用一种称为“上下文填充”的技术。其核心概念是给模型提供更多上下文，以帮助它确定单词 "light" 的词性。这可以通过向模型提供一个包含单词 "light" 和我们希望识别的词性的句子来实现。

例如：

```bash
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"

prompt_a = """The light is red. Determine the part 
of speech of the word 'light'.\n\n"""

prompt_b = """This desk is very light. Determine 
the part of speech of the word 'light'.\n\n"""

prompt_c = """You light up my life. Determine the 
part of speech of the word 'light'.\n\n"""

prompt_d = """He stepped light on the snow, trying 
not to leave deep footprints. Determine the part of 
speech of the word 'light'.\n\n"""

for prompt in [
  prompt_a, 
  prompt_b, 
  prompt_c, 
  prompt_d
]:
  messages = [
    {
      "role": "system",
      "content": "You are a smart assistant.",
    },  
    {
      "role": "user", 
      "content": prompt,
    }
  ]

  response = client.chat.completions.create(
      model=model,
      messages=messages,
  )

  output = response.choices[0].message.content
  print(output)
  print()
EOF
```

通过使用上下文填充，我们可以影响模型的响应。上下文是给模型的一个提示，用以引导它遵循用户定义的模式。输出如下：

```
The word 'light' is functioning as a noun in this sentence.

In the sentence "This desk is very light," the word "light" is being used as an adjective to describe the weight of the desk.

The word 'light' in the phrase "You light up my life" is used as a noun.

In this context, the word "light" is used as an adverb modifying the verb "stepped."
```

还有其他一些词也可以同时用作名词、形容词、动词或副词。例如，“firm”、“fast”、“well”等，上述示例同样适用于它们。

![Greg Brockman 推文](img/tweet_1271311766639611906_20230202110915_via_10015_io.png)

OpenAI 联合创始人兼总裁 Greg Brockman 的一条推文

让我们看另一个例子，我们向模型提供两个提示。在第一个实例中，我们希望模型理解“Apple”是一家公司。在第二个提示中，我们希望模型理解“Apple”可能是一家公司或一种水果。以下是实现方式：

```bash
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
prompt_a = """
Huawei:
company

Google:
company

Microsoft:
company

Apple:
"""
prompt_b = """
Huawei:
company

Google:
company

Microsoft:
company

Apricot:
Fruit

Apple:
"""

for prompt in [prompt_a, prompt_b]:
  messages = [
    {
      "role": "system",
      "content": 
        "You are a smart assistant.",
    },  
    {
      "role": "user", 
      "content": prompt,
    }
  ]

  response = client.chat.completions.create(
      model=model,
      messages=messages,
  )

  output = response.choices[0].message.content
  print(output)
  print()
EOF
```

输出如下：

```
company

Fruit and company
```

即使这个例子很简单，它也展示了如何使用上下文填充来影响模型的响应。这是第二个例子：

```bash
cat > src/app.py << EOF
from api import client

model = "gpt-4"

# Prompt for generating a Dockerfile for a 
# Python application
prompt_dockerfile = """
# Dockerfile for Node.js:
FROM node:14
WORKDIR /app
COPY . /app
RUN npm install
EXPOSE 8080
CMD ["node", "app.js"]

# Dockerfile for Python:
"""

# Prompt for generating a Kubernetes deployment 
# script for a MySQL database
prompt_kubernetes = """
# Kubernetes deployment for Redis:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
spec:
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis
        ports:
        - containerPort: 6379

# Kubernetes deployment for MySQL:
"""

for prompt in [
  prompt_dockerfile, 
  prompt_kubernetes
]:
  messages = [
    {
      "role": "system",
      "content": 
        "You are a smart assistant who writes "
        "configuration scripts.",
    },  
    {
      "role": "user", 
      "content": prompt,
    }
  ]

  response = client.chat.completions.create(
      model=model,
      messages=messages,
  )

  output = response.choices[0].message.content
  print(output.strip())
  print("---")
EOF
```

在这个例子中，上下文填充被用来引导模型生成特定的配置脚本。模型被提供了预期的示例（一个用于 Node.js 的 Dockerfile，一个用于 Redis 的 Kubernetes 部署），然后被要求为不同的技术生成类似的内容（Python Dockerfile，MySQL Kubernetes 部署等）。这可以确保模型的输出更符合每种技术（Dockerfile，Kubernetes 清单）的具体要求。因此，模型能够生成更准确的内容。

让我们想象一家软件公司想要自动化他们的技术支持流程。该公司提供多种产品，包括云服务、开发工具和企业解决方案。该公司的客户支持经常处理需要具体和详细回答的技术查询。为了提高效率和准确性，该公司使用上下文填充技术实现了一个聊天机器人来处理复杂的技术查询。其工作原理如下：

*   聊天机器人首先根据关键词、产品名称和查询性质（例如，故障排除、配置、最佳实践）对传入的查询进行分类。
*   根据分类过程的结果，聊天机器人准备一个上下文相关的提示。例如，如果查询是关于配置云服务的，聊天机器人将预加载类似配置的示例。
*   聊天机器人使用这些填充了上下文的提示来生成具体、相关的答案。这可能包括分步指南、代码片段或故障排除建议。
*   如果初始响应不足，聊天机器人会使用用户的后续问题来进一步优化上下文，并提供更准确的答案。

这种方法提高了技术支持的质量。

## 动态最大令牌数

在这个例子中，我们要求模型生成一个在美国建立公司的待办事项清单。我们需要清单上的前 'n' 项，其中 'n' 由用户动态定义。例如，如果用户需要 5 项，模型应该生成 5 项。为了实现这一点，我们需要利用 `stop` 参数，在模型达到所需项目数量时停止列表生成。



我们还希望输出格式如下：

```
1 任务 1: [任务 1]
2 任务 2: [任务 2]
3 任务 3: [任务 3]
4 ..
5 任务 n: [任务 n]
```

为此，我们可以在提示词中用以下文本引导模型：

```
1 prompt = "创建一个在美国成立公司的待办事项列表\n\n 任务 1:"
```

然后，我们可以使用以下 `stop` 参数：

```
1 任务 [n]:
```

`[n]` 将被用户指定的任务数量所替换。

让我们看看如何实现这一点：

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import sys
 4 
 5 model = "gpt-4"
 6 # 从命令行读取任务数量
 7 try:
 8   number_of_tasks =  int(sys.argv[1])
 9 except:
10   print("""
11 请提供任务数量作为参数。
12 示例: 
13   python src/app.py 5
14   python src/app.py 10
15 """)
16   exit()
17 # 创建一个提示词，引导模型以给定格式
18 # 创建待办事项列表
19 prompt = """
20 创建一个在美国成立公司的待办事项列表
21   
22 任务 1:
23 """
24 
25 # 定义停止序列。 
26 # 如果用户想生成 5 个任务， 
27 # 停止序列应包含 "任务 6:"
28 stop = [
29   f"任务 {number_of_tasks + 1}:", 
30   "assistant:", 
31   "user:"
32   ]
33 
34 messages = [
35   {
36     "role": "system",
37     "content": "你是一个智能助手。",
38   },  
39   {
39     "role": "user", 
40     "content": prompt,
41   }
42 ]
43 
44 response = client.chat.completions.create(
45     model=model,
46     messages=messages,
47     max_tokens=200,      
48     stop=stop,
49 )
50 
51 output = response.choices[0].message.content
52 
53 # 将 "任务 1:" 与输出拼接
54 full_response = "任务 1: " + output
55 
56 print(full_response)
56 EOF
```

如果用户想要生成大量任务，可能会出现问题。例如，如果用户想生成 100 个任务，模型可能无法完成，因为它会达到 `max_tokens` 参数定义的最大令牌数。在这种情况下，我们可以通过计算生成所需任务数量所需的令牌数，使此参数动态化。我们可以使用 OpenAI 文档中建议的以下估算方法：

> 一个有用的粗略估计是，对于常见的英文文本，一个令牌通常对应 4 个字符。这大约相当于 3/4 个单词（因此 100 个令牌 ≈ 75 个单词）。

这是应用于我们示例的估算：

*   一个任务需要 150 个字符，相当于 150x3/4 个令牌 ≈ 113 个令牌。要获得更长的任务，我们可以增加字符数（例如 300 个字符 = 300x3/4 个令牌 = 225 个令牌）。

*   定义的提示词需要 17 个令牌。

要生成 “n” 个任务，我们需要生成 “n” * 113 + 17 个令牌。因此，我们可以如下定义 `max_tokens` 参数：

```
1 max_tokens = number_of_tasks * 113 + 17
```

因此，这是我们的最终代码：

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 import sys
 4 
 5 model = "gpt-4"
 6 # 从命令行读取任务数量
 7 try:
 8   number_of_tasks =  int(sys.argv[1])
 9 except:
10   print("请提供任务数量 "
11   "作为参数。\n 示例:\n" 
12   "python src/app.py 5"
13   "python src/app.py 10"
14 )
15   exit()
16 
17 # 创建一个提示词，引导模型
18 # 以给定格式创建待办事项列表
19 prompt = """
20 创建一个在美国成立公司的待办事项列表
21 
22 任务 1:
23 """
24 
25 # 定义停止序列。 
26 # 如果用户想生成 5 个任务， 
27 # 停止序列应包含 "任务 6:"
28 stop = [
29   f"任务 {number_of_tasks + 1}:", 
30   "assistant:", 
31   "user:"
32 ]
33 
34 # 定义最大令牌数。
35 max_tokens = number_of_tasks * 113 + 17
36 
37 messages = [
38   {
39     "role": "system",
40     "content": 
41       "你是一个智能助手。",
42   },  
43   {
44     "role": "user", 
45     "content": prompt,
46   }
47 ]
48 
49 response = client.chat.completions.create(
50     model=model,
51     messages=messages,
52     max_tokens=max_tokens,
53     stop=stop,
54 )
55 
56 output = response.choices[0].message.content
57 
58 # 将 "任务 1:" 与输出拼接
59 full_response = "任务 1: " + output
60 
61 print(full_response)
62 EOF
```

我们可以通过添加并试验 `frequency_penalty` 和 `presence_penalty` 参数来测试一些其他变体。

## 创建一个基于交互式命令行的助手

我们的目标是开发一个命令行工具，可以通过对话协助我们处理 Linux 命令。

让我们从这个示例开始：

```
 1 cat > src/app.py << EOF
 2 from api import client
 3 
 4 model = "gpt-4"
 5 messages = [
 6   {
 7     "role": "system",
 8     "content": 
 9       "你是一个智能助手。"
10   },
11   {
12     "role": "user",
13     "content": 
14       "列出当前目录中的所有文件。"
15   },
16   {
17     "role": "assistant",
18     "content": 
19       "ls -l"
20   },
21   {
22     "role": "user",
23     "content":       
24       "列出当前目录中的所有文件，包括隐藏文件。"
25   },
26   {
27     "role": "assistant",
28     "content": 
29       "ls -la"
30   },
31   {
32     "role": "user",
33     "content": 
34       "删除当前目录中的所有文件。"
35   },
36   {
37     "role": "assistant",
38     "content": 
39       "rm *"
40   },
41   {
42     "role": "user",
43     "content": 
44       "统计文件 'test.txt' 中单词 'sun' 出现的次数。"
45   },
46   {
47     "role": "assistant",
48     "content": 
49       "grep -o 'sun' test.txt | wc -l"
50   },
51   {
52     "role": "user",
53     "content": 
54       "统计当前目录中的文件数量。"
55   }
56 ]
57 
58 response = client.chat.completions.create(
59     model=model,
60     messages=messages,
61     max_tokens=200,
62     temperature=0,
63 )
64 
65 output = response.choices[0].message.content.strip()
66 print(output)
67 EOF
```

我们需要模型提供确定性的响应，这就是为什么我们使用值为 0 的 `temperature` 参数。我们还通过使用 `max_tokens` 参数为模型提供了足够的令牌来生成输出。

模型（对最新提示词“统计当前目录中的文件数量。”）提供的答案应该是：

```
1 ls -l | wc -l
```

我们将使用 [click](https://click.palletsprojects.com/)（CLI 创建工具包），这是一个用最少代码创建命令行界面的 Python 包。这将使我们的程序更具交互性。

首先，在激活虚拟开发环境后安装 Python 包：

```
1 workon openaigptforpythondevelopers
2 pip install click==8.1.3
```

现在让我们开始使用 click 来创建我们的 CLI。



```
cat > src/app.py << EOF
from api import client
import click

model = "gpt-4"

base_messages = [
  {
    "role": "system",
    "content": 
      "你是一个智能助手。"
  },
  {
    "role": "user",
    "content": 
      "列出当前目录下的所有文件。"
  },
  {
    "role": "assistant",
    "content": 
      "ls -l"
  },
  {
    "role": "user",
    "content": 
      "列出当前目录下的所有文件，包括隐藏文件。"
  },
  {
    "role": "assistant",
    "content": 
      "ls -la"
  },
  {
    "role": "user",
    "content": 
      "删除当前目录下的所有文件。"
  },
  {
    "role": "assistant",
    "content": 
      "rm *"
  },
  {
    "role": "user",
    "content": 
      "统计文件 'test.txt' 中单词 'sun' 出现的次数。"
  },
  {
    "role": "assistant",
    "content": 
      "grep -o 'sun' test.txt | wc -l"
  },
]

while True:
    messages = base_messages.copy()

    # 读取用户输入
    request = input(
      click.style(
        "输入: ", 
        fg="green"
      )
    )
    
    # 将用户输入添加到消息列表中
    messages.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # 将消息发送给 API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=0,        
    )
    
    # 从响应中获取命令
    command = response.choices[0].message.content.strip()    

    # 以美观的方式打印命令
    click.echo(
      click.style(
        "输出: ", fg="yellow"
      ) + command
    )
    click.echo()
EOF
```
我们使用了相同的提示词。唯一的改变是在一个无限 `while` 循环中添加了 `click`。当运行 `app.py` 时，我们的程序会请求输入（`request`），然后将其插入提示词并传递给 API。

在程序的最后，`click` 会打印结果。最后的 `click.echo()` 会打印一个空行。

以下文本展示了用户和助手之间的对话：
```
输入: 在主文件夹及其子文件夹中查找所有以 "learn_" 开头的文件
输出: find ~/ -name "learn_*"

输入: 显示 CPU 架构
输出: uname -m

输入: 仅列出 /home/user/my_project 目录中的隐藏文件
输出: ls -d /home/user/my_project/.*
```
让我们实现一个退出命令：我们希望当用户输入 `exit` 或 `quit` 时退出程序。我们可以通过在 `while` 循环中添加以下代码来实现：
```python
# app.py
# ...
while True:
    # ...
    if request.lower() in ["exit", "quit"]:
        break    
    # ...
```
最后，我们想添加执行模型生成的命令的能力。以下是实现方法：
```
cat > src/app.py << EOF
from api import client
import click
import os

model = "gpt-4"
base_messages = [
  {
    "role": "system",
    "content": 
      "你是一个智能助手。"
  },
  {
    "role": "user",
    "content": 
      "列出当前目录下的所有文件。"
  },
  {
    "role": "assistant",
    "content": 
      "ls -l"
  },
  {
    "role": "user",
    "content": 
      "列出当前目录下的所有文件，包括隐藏文件。"
  },
  {
    "role": "assistant",
    "content": 
      "ls -la"
  },
  {
    "role": "user",
    "content": 
      "删除当前目录下的所有文件。"
  },
  {
    "role": "assistant",
    "content": 
      "rm *"
  },
  {
    "role": "user",
    "content": 
      "统计文件 'test.txt' 中单词 'sun' 出现的次数。"
  },
  {
    "role": "assistant",
    "content": 
      "grep -o 'sun' test.txt | wc -l"
  },
]

while True:
    messages = base_messages.copy()

    # 读取用户输入
    request = input(
      click.style(
        "输入 (输入 'exit' 退出): ", 
        fg="green"
      )
    )
    
    if request.lower() in ["exit", "quit"]:
        break    

    # 将用户输入添加到消息列表中
    messages.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # 将消息发送给 API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=0,        
    )
    
    # 从响应中获取命令
    command = response.choices[0].message.content.strip()    

    # 以美观的方式打印命令
    click.echo(
      click.style(
        "输出: ", 
        fg="yellow"
      ) + command
    )
    
    # 询问用户是否要执行该命令
    click.echo(
      click.style(
        "执行? (y/n): ", 
        fg="yellow"), 
        nl=False
    )
    # 读取用户输入
    choice = input()
    
    # 如果用户想要执行该命令，则执行它
    if choice == "y":
      os.system(command)
    elif choice == "n":
      continue
    else:
      click.echo(
        click.style(
          "无效的选择。请输入 'y' 或 'n'。", 
          fg="red"
        )
      )
    
    click.echo()
EOF
```
现在，如果你执行 `python app.py`，你将看到你的代码询问是否要执行该命令：
```
输入 (输入 'exit' 退出): 列出 /tmp 中的所有文件
输出: ls /tmp
执行? (y/n): y
<此处显示 /tmp/ 中的文件>

输入 (输入 'exit' 退出): 列出 /tmp 中的所有文件
输出: ls /tmp
执行? (y/n): cool
无效的选择。请输入 'y' 或 'n'。
```
> ⚠️ 如果你不熟悉 Linux，请在执行命令时小心。你可以在安全的沙箱环境中（如虚拟机或容器）测试代码，以避免在意外执行有害命令时对系统造成任何损害。

我们也可以测试 `os.system(command)` 的输出，并在无法执行命令时显示错误：



# 接下来是什么？

Chat Completions API 结果的有效性从根本上受到我们所采用参数的影响。然而，这并非决定操作质量的唯一因素。事实上，提示词的质量、所使用的示例集、编码和问题解决中应用的方法论，以及用户的巧妙思考，都在塑造结果质量方面发挥着重要作用。

因此，投入时间来构思手头的问题并确定最有效的解决策略至关重要。这需要对问题有深刻的理解、深思熟虑的方法以及创新的思维方式。此外，还应仔细考虑提示词的构建和示例的选择。

一个有效的策略是想象将问题及其解决方案向人类进行解释。这有助于确保提示词和示例清晰、简洁且实用。此外，向模型提供期望输出的示例也会有所帮助。这可以引导模型并帮助它理解对它的期望。

此外，实验在获得更好结果方面扮演着重要角色。尝试各种参数、方法论、提示词和示例，并根据反馈和结果对其进行迭代，这既重要又必要。这个迭代过程可以带来持续改进，并最终获得最佳可能的结果。

此外，采用正确的提示词工程技术对于实现最佳结果至关重要。根据用例选择合适的技术，可以极大地影响模型的有效性。实际上，提示词工程不能被称为“一门精确科学”，因为它需要大量的试错才能获得最佳结果。然而，根据用例和你所使用的大型语言模型，存在一些最佳实践、经验法则、经过验证的方法，偶尔还有一些技巧和窍门，可以帮助改善结果。

少样本学习、零样本学习和通用知识提示词并非仅有的突出提示词工程技术。其他技术还包括思维链、零样本思维链、自动思维链、自一致性、迁移学习、ReAct 等。每种技术都有其自身的优点和缺点。

如果你对这个领域感兴趣，我的指南《[面向开发者的大型语言模型提示词工程：释放大型语言模型潜力的艺术与科学](https://www.google.com/search?q=LLM+Prompt+Engineering+For+Developers:+The+Art+and+Science+of+Unlocking+LLMs&oq=LLM+Prompt+Engineering+For+Developers%3A+The+Art+and+Science+of+Unlocking+LLMs)》提供了对这些技术的深入解释。

# 嵌入

## 什么是嵌入？

如果要用一句话来描述这个功能，我们会说文本嵌入将文本字符串表示为高维空间中的向量，从而能够衡量它们之间的相似性。

嵌入通常用于诸如为搜索查询查找最相关的结果、根据相似性对文本字符串进行分组、推荐具有相似文本的项目、识别与其他文本差异很大的文本字符串、分析文本字符串之间的差异，以及根据最接近的匹配对文本字符串进行标记等任务。

从实际角度来看，嵌入以向量（数字列表）的形式表示现实世界中的对象和关系。这个相同的向量空间衡量了两个实体之间的相似性。

## 用例：从现代搜索引擎到自动驾驶汽车

OpenAI 的文本嵌入衡量文本字符串的相关性，可用于多种目的。

以下是一些用例：

*   自然语言处理任务，例如情感分析、语义相似性和情感分类。

*   为机器学习模型生成文本嵌入特征，例如关键词匹配、文档分类和主题建模。

*   生成与语言无关的文本表示，允许跨语言比较文本字符串。

*   提高基于文本的搜索引擎和自然语言理解系统的准确性。

*   通过将用户的文本输入与广泛的文本字符串进行比较来创建个性化推荐。

我们可以将用例总结如下：

*   **搜索：** 结果根据与查询字符串的相关性进行排名

*   **聚类：** 文本字符串根据相似性进行分组

*   **推荐：** 推荐具有相关文本字符串的项目

*   **异常检测：** 识别相关性很小的离群值

*   **多样性度量：** 分析相似性分布




*   **分类：** 将文本字符串按其最相似的标签进行分类。

以下是一些使用嵌入向量的实用方法（不一定使用 OpenAI 平台）。

### 特斯拉：嵌入向量在自动驾驶汽车中的应用

处理非结构化数据，如原始文本、图片和视频，可能会带来挑战。由于隐私问题，获取原始数据通常很困难，而从头构建模型可能需要大量的计算能力、庞大的数据集和充足的时间。

嵌入向量提供了一种解决方案，它能够将信息从一个上下文（如汽车图像）转移到另一个上下文（如游戏）。这个过程被称为迁移学习，它使我们能够在不需要大量真实世界数据的情况下训练模型。

像特斯拉这样的公司就利用这项技术来开发他们的自动驾驶汽车。

### Kalendar AI：嵌入向量在销售外联中的力量

Kalendar AI 是一款销售外联工具，它使用嵌入向量从包含 3.4 亿份个人资料的数据集中，为合适的客户匹配相应的销售话术。

这种自动化基于客户个人资料和销售话术的嵌入向量之间的相似性，对最合适的匹配进行排名。根据 OpenAI 的说法，与他们之前的方法相比，这种方法将不必要的定向推送减少了 40-56%。

### Notion：增强的搜索功能

Notion 是一款在线工作空间工具，它通过利用 OpenAI 的嵌入向量增强了其搜索功能。这一进步超越了该工具之前使用的基本关键词匹配系统。

借助这一新功能，Notion 能够更熟练地理解其平台上存储内容的结构、上下文和意义。这使用户能够执行更精确的搜索，并更高效地检索文档。

### DALL·E 2：文本到图像的转换

DALL·E 2 是一个旨在将文本标签转换为图像的系统。

它使用两个名为 `Prior` 和 `Decoder` 的模型来运行。`Prior` 模型处理文本标签以生成 [CLIP](https://openai.com/blog/clip/) 图像嵌入向量。随后，`Decoder` 接收这些 CLIP 图像嵌入向量并生成一张学习到的图像。然后，这张图像的分辨率从 64x64 升级到 1024x1024。

## 理解文本嵌入

让我们从这个例子开始：

```
cat > src/app.py << EOF
from api import client

response = client.embeddings.create(
  model="text-embedding-ada-002",
  input="I am a programmer",
)

print(response)
EOF
```

像往常一样，我们导入 `openai`，进行身份验证，并调用一个端点。然而，这次我们使用的是 "Ada"，这是 OpenAI 上用于嵌入的最佳模型之一。OpenAI 团队过去几乎推荐 `text-embedding-ada-002` 用于所有用例，称其为 *更好、更便宜、更易于使用*。然而，该公司最近发布了用于相同目的的新模型。以下是可用模型的列表：

| 模型 | 每美元大约页数 | MTEB 评估上的示例性能 |
| --- | --- | --- |
| `text-embedding-3-small` | 62,500 | 62.3% |
| `text-embedding-3-large` | 9,615 | 64.6% |
| `text-embedding-ada-002` | 12,500 | 61.0% |

> ℹ️ MTEB（大规模文本嵌入基准）是用于评估文本嵌入质量的基准。

回到我们的例子，输出应该是一个 `CreateEmbeddingResponse` 对象：

```
CreateEmbeddingResponse(
    data=[
        Embedding(
            embedding=[
                -0.016873637, 
                -0.019692589, 
                ..etc
            ], 
            index=0, 
            object='embedding'
        )
    ], 
    model='text-embedding-ada-002', 
    object='list', 
    usage=Usage(
        prompt_tokens=4, 
        total_tokens=4
    )
) 
```

此对象包含以下属性：

*   **data**：一个嵌入向量列表。每个嵌入向量都是一个浮点数列表。
*   **model**：用于生成嵌入向量的模型名称。
*   **object**：对象类型，即 "list"。
*   **usage**：API 调用的使用统计。
    *   **prompt_tokens**：提示词使用的令牌数。
    *   **total_tokens**：API 调用生成的总令牌数。

我们可以使用 `response.data[0].embedding` 直接访问嵌入向量：

```
cat > src/app.py << EOF
from api import client

response = client.embeddings.create(
  model="text-embedding-ada-002",
  input="I am a programmer",
)

print(response.data[0].embedding)
EOF
```

我们编写的 Python 程序会打印一个浮点数列表，例如 `0.010284645482897758` 或 `0.013211660087108612`。这些浮点数代表了由 OpenAI `text-embedding-ada-002` 模型生成的输入文本 "I am a programmer" 的嵌入向量。

嵌入向量是输入文本的高维表示，它捕捉了文本的含义。这有时被称为向量表示或简称嵌入向量。

嵌入向量本质上是一种用一组值来表示对象（如文本）的方法。每个值代表对象含义的一个不同方面，反映了该方面对于特定对象的强度。对于文本，这些方面可能包括主题、情感或其他语义特征。

简单来说，嵌入端点生成的向量表示将数据转换为机器学习模型和算法可以理解的格式。这是一种将特定输入转换为这些模型和算法易于使用的形式的方法。

> ℹ️ 使用嵌入模型 `text-embedding-ada-002` 时，需要注意输入（在我们的例子中是 "I am a programmer"）的长度不得超过 8191 个令牌。其他嵌入模型的限制可能不同。考虑到 100 个令牌大约相当于 75 个英文单词，`text-embedding-ada-002` 模型的最大输入约为 6,143 个单词（8191 个令牌 x 0.75）。以平均每页英文约 500 个单词计算，这相当于大约 12.29 页的文本。

我们将在接下来的部分中探讨如何使用嵌入向量。

## 多输入的嵌入向量

在上一个例子中，我们使用了以下输入：

```
input="I am a programmer",
```

可以使用多个输入，方法如下：

```
cat > src/app.py << EOF
from api import client

model = "text-embedding-ada-002"
inputs = [
    "I am a programmer", 
    "I am a writer"
    ]
response = client.embeddings.create(
  model=model,
  input=inputs,
)

for i, embedding in enumerate(response.data):
    print(
        f"Embedding for input {i}: "
        f"{embedding.embedding[:5]}..(truncated)"
    )
EOF
```

## 用例：语义搜索

暂时忘掉 OpenAI，让我们回到搜索引擎的世界，这是理解什么是语义搜索的最佳方式——每个人都使用搜索引擎！

搜索引擎的创建是为了帮助我们找到所需的信息。然而，我们搜索的方式随着时间的推移而改变。过去，我们搜索关键词，搜索引擎就像一个老式的索引卡系统。它们会将搜索查询中的关键词与索引中的关键词进行匹配并返回结果。这曾经是一种简单的词汇搜索。你会得到一个包含你搜索关键词的链接列表。现在，我们搜索的是概念和想法。我们提出问题并期望得到答案。我们想找到我们需要的信息，而不仅仅是一个链接列表。情况已经大不相同了！

欢迎来到语义搜索的世界。




想象一下，你走进一家书店，不是自己找书，而是只需模糊地提一下你的心情或想法。“一本关于魔法学校里年轻巫师的书，”你可能会说。然后，书店老板——他似乎有一种不可思议的读心能力，或者至少，比你更了解你自己——立刻心领神会地点点头，微笑着递给你一本“哈利·波特”书。这就是网络上语义搜索的魔力。

传统的基于关键词的搜索，搜索引擎的功能有点像老式的图书管理员。你提供一个术语，他们就检索出包含该术语的文档列表。这一切都非常字面化，而且往往不太准确。但语义搜索呢？它就像一位敏锐的书店老板。它努力理解你。它重视上下文、同义词，甚至你的个人历史和偏好。它不仅仅关乎你输入了什么，更关乎你的意图——因为，确实，人类就是如此复杂。

这种魔力是如何运作的呢？主要依靠向量搜索。词语被转换成高维向量，将它们置于一个“概念邻近性”比精确措辞更重要的空间中。再加入一点机器学习，系统就会随着时间的推移不断自我完善。它从无数的查询、你的搜索历史和上下文中学习，从而变得异常擅长提供你真正想要的东西，而不仅仅是你嘴上说想要的东西。

在接下来的部分，我们将了解如何使用 OpenAI 的文本嵌入来实现这种向量搜索。

## 余弦相似度：深入探讨

在自然语言处理（NLP）领域，余弦相似度是一种常用的度量标准，用于衡量文档之间的相似性，无论其大小如何。从数学角度来看，它计算的是两个向量在多维空间中投影后夹角的余弦值。它检查两个向量之间的夹角并进行比较。结果是一个介于 -1 和 1 之间的数字。如果向量完全相同，结果为 1。如果向量完全不同，结果为 -1。如果向量成 90 度角，结果为 0。

> ℹ️ 想象两个徒步者从森林中的同一点出发，朝不同方向行走。如果他们都径直向前走而不转弯，他们走的路径非常相似。在余弦相似度的语境下，我们会说他们的路径（或向量）几乎相同，余弦相似度接近 1。现在，想象一个徒步者决定左转，另一个右转。他们的路径现在开始分叉，就像两个指向不同方向的向量。如果他们朝完全相反的方向行走，他们的路径（向量）就完全不同，余弦相似度接近 -1。因此，他们路径之间的夹角越小，他们的旅程就越相似。同样，在 NLP 中，两个向量之间的夹角越小（或余弦值越接近 1），两个文档就越相似。

![森林中徒步者的类比](img/hikers.png)

余弦相似度的公式是：

$$
Similarity = (A.B) / (||A||.||B||)
$$

*   `A` 和 `B` 是向量。
*   `A.B` 是一种将两组数字相乘的方法。这是通过将一组中的每个数字与另一组中的对应数字相乘，然后将所有这些乘积相加来完成的。
*   `||A||` 是向量 `A` 的长度。它是通过取向量 `A` 中每个元素的平方和的平方根来计算的。

考虑向量 `A = [2,3,5,2,6,7,9,2,3,4]` 和向量 `B = [3,6,3,1,0,9,2,3,4,5]`。

以下是我们如何使用 Python 计算它们之间的余弦相似度：

```python
import numpy as np
from numpy.linalg import norm

# define two vectors
A = np.array([2,3,5,2,6,7,9,2,3,4])
B = np.array([3,6,3,1,0,9,2,3,4,5])

# print the vectors
print("Vector A: {}".format(A))
print("Vector B: {}".format(B))

# calculate the cosine similarity
cosine = np.dot(A,B)/(norm(A)*norm(B))

# print the cosine similarity
print(
    "Cosine Similarity between A and B: "
    f"{cosine}"
)
```

使用 `python src/app.py` 运行代码，你应该会看到以下输出：

```
Vector A: [2 3 5 2 6 7 9 2 3 4]
Vector B: [3 6 3 1 0 9 2 3 4 5]
Cosine Similarity between A and B: 0.7539959431593041
```

请注意，你应该使用以下命令安装 `NumPy`：

```bash
workon openaigptforpythondevelopers
pip install numpy==1.26.3
```

> ℹ️ `NumPy` 是一个 Python 库，它为大型多维数组和矩阵提供支持，并附带大量用于操作它们的高级数学函数。

我们也可以使用 Python 的 `Scipy` 库——Python 的科学计算库——编写相同的程序。它看起来像这样：

```python
import numpy as np
from scipy import spatial

# define two vectors
A = np.array([2,3,5,2,6,7,9,2,3,4])
B = np.array([3,6,3,1,0,9,2,3,4,5])

# print the vectors
print(f"Vector A: {A}")
print(f"Vector B: {B}")

# calculate the cosine similarity
cosine = 1 - spatial.distance.cosine(
    A, 
    B
)

# print the cosine similarity
print(f"Cosine Similarity between A and B: {cosine}")
```

> ℹ️ `Scikit-learn` 是一个流行的免费 Python 机器学习库。

所有情况下的结果都是相同的，证明了余弦相似度是一个通用的数学概念。为了证明这一点，让我们在一个代码中检查所有方法。

```python
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity

# define two vectors
A = np.array([2,3,5,2,6,7,9,2,3,4])
B = np.array([3,6,3,1,0,9,2,3,4,5])

# print the vectors
print(f"Vector A: {A}")
print(f"Vector B: {B}")

# calculate the cosine similarity
cosine = cosine_similarity(
    [A],
    [B]
)

# print the cosine similarity
print(f"Cosine Similarity: {cosine[0][0]}")
```

> ℹ️ `scikit-learn` 是一个流行的免费 Python 机器学习库。

所有情况下的结果都是相同的。这证明了余弦相似度是一个通用的数学概念。为了证明这一点，让我们在一个代码中查看所有方法。

```python
import numpy as np
from numpy.linalg import norm
from scipy import spatial
from sklearn.metrics.pairwise import cosine_similarity

# define two vectors
A = np.array([2,3,5,2,6,7,9,2,3,4])
B = np.array([3,6,3,1,0,9,2,3,4,5])

# calculate the cosine similarity using NumPy
cosine_np = np.dot(A,B)/(norm(A)*norm(B))

# print the cosine similarity
print(f"Cosine Similarity between A and B: {cosine_np}")


# calculate the cosine similarity using scipy
cosine_sc = 1 - spatial.distance.cosine(A, B)

# print the cosine similarity
print(f"Cosine Similarity between A and B: {cosine_sc}")

# calculate the cosine similarity using sklearn
cosine_sk = cosine_similarity(
    [A],
    [B]
)

# print the cosine similarity
print(f"Cosine Similarity between A and B: {cosine_sk[0][0]}")
```

结果是：

```
Cosine Similarity between A and B: 0.7539959431593041
Cosine Similarity between A and B: 0.7539959431593041
Cosine Similarity between A and B: 0.7539959431593041
```

上述示例需要安装以下库：

```bash
workon openaigptforpythondevelopers
pip install scipy scikit-learn
```

## 语义搜索与 OpenAI 的文本嵌入

虽然这是一个基础示例，但我们将涵盖更高级的示例。我们的目标是使用 OpenAI 的文本嵌入执行语义搜索。我们将从一个包含单词列表的 CSV 文件开始。然后，我们将找到与用户指定的搜索词最相似的单词。



让我们从创建一个名为 `words.csv` 的文件开始。这个 CSV 文件将包含一个名为 `text` 的单列，以及一个随机单词列表。文件内容如下所示：

```
cat > src/words.csv << EOF
# content of words.csv
text
apple
banana
cherry
dog
cat
house
car
tree
phone
computer
television
book
music
food
water
sky
air
sun
moon
star
ocean
desk
bed
sofa
lamp
carpet
window
door
floor
ceiling
wall
clock
watch
jewelry
ring
necklace
bracelet
earring
wallet
key
photo
EOF
```

接下来，我们可以使用 Pandas（Python 数据分析库）来读取文件并创建一个 Pandas 数据框。在处理数据（包括 CSV 文件中的数据）方面，Pandas 是一个极其强大的工具。这完全适用于我们的用例。

```
df = pd.read_csv('words.csv')
```

> ℹ️ `DataFrame` 是最常用的 pandas 对象。`DataFrame` 是一个二维数据结构，具有带标签的列，可以包含不同类型的数据。它可以被看作是一个电子表格或 SQL 表，或者一个 `Series` 对象的字典。

如果你运行 `print(df)`，你将看到一个包含两列的表格：`id` 和 `text`。`id` 列是每行的索引，`text` 列包含单词。

在继续之前，让我们使用以下命令安装 pandas：

```
workon openaigptforpythondevelopers
pip install pandas==2.2.0
```

这是完整的代码：

```
cat > src/app.py << EOF
import pandas as pd
df = pd.read_csv('words.csv')
print(df)
EOF
```

使用 `python src/app.py` 运行代码后，你应该会看到如下所示的表格：

```
           text
0        apple
1       banana
2       cherry
3          dog
4          cat
5        house
6          car
7         tree
8        phone
9     computer
10  television
11        book
12       music
13        food
14       water
15         sky
16         air
17         sun
18        moon
19        star
20       ocean
21        desk
22         bed
23        sofa
24        lamp
25      carpet
26      window
27        door
28       floor
29     ceiling
30        wall
31       clock
32       watch
33     jewelry
34        ring
35    necklace
36    bracelet
37     earring
38      wallet
39         key
40       photo
```

接下来，我们需要获取数据框中每个单词的嵌入向量。我们将从这段代码片段开始：

```
from api import client
import pandas as pd

def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text], 
        model=model
    ).data[0].embedding

# create a dataframe from a csv file
df = pd.read_csv('words.csv')
print(df)

# Define the input
input = "The black cat sat on the mat"

# define the model
model = "text-embedding-ada-002"

# get the embedding for the input using 
# the get_embedding() function
embedding = get_embedding(
    input, 
    model=model
    )

print(embedding)
```

我们还将使用每个数据框对象都有的 `apply` 函数。借助这个函数，我们可以将一个 lambda 函数应用于数据框的某个轴：

```
# get the embedding for each word in the dataframe
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x, 
        model=model
    )
)
```

> ℹ️ 如果你对 [Lambda 函数](https://docs.python.org/3/tutorial/controlflow.html#lambda-expressions) 的概念不熟悉，它是一个可以接受任意数量参数但只能有一个表达式的小型匿名函数。

其语法是 `lambda arguments : expression`。在我们的例子中，我们用它来获取数据框中每个单词的嵌入向量。

现在，我们有了一个包含两个轴的数据框：`text` 和 `embeddings`。后者包含了 `text` 轴中每个单词的嵌入向量。

让我们将数据框保存到另一个 CSV 文件：

```
df.to_csv('embeddings.csv')
```

这是此步骤的代码：

```
cat > src/app.py << EOF
from api import client
import pandas as pd

def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text], 
        model=model
    ).data[0].embedding

# create a dataframe from a csv file
df = pd.read_csv('words.csv')

# Define the input text
input = "The black cat sat on the mat"

# define the model
model = "text-embedding-ada-002"

# create a dataframe column for the embeddings
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x, 
        model=model
    )
)

# save the new dataframe to a csv file
df.to_csv('src/embeddings.csv')
EOF
```

这是输出文件的截图：

![](img/embedding.png)

嵌入结果

它包含三列：`id`、`text` 和 `embeddings`。`embeddings` 列包含 `text` 列中每个单词的嵌入向量，它是通过以下方式创建的：

```
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x, 
        model='text-embedding-ada-002'
    )
)
```

下一步涉及使用余弦相似度来查找与用户指定的搜索词最相似的单词。具体步骤如下：

我们将首先读取新文件，并将最后一列转换为 NumPy 数组，因为这是计算余弦相似度所必需的。我们的嵌入向量在保存到 CSV 文件时是以字符串形式写入的。然而，为了将这些嵌入向量用于任何数学计算（例如查找余弦相似度），我们需要将它们转换为结构化且高效的格式——NumPy 数组。

> ℹ️ 本质上，NumPy 数组广泛用于数值计算。像列表这样的常规数据结构对此类计算帮助不大。此外，数组消耗的内存更少，速度也更快。这是因为数组是存储在连续内存位置的同质数据类型的集合，而 Python 中的列表是存储在非连续内存位置的异质数据类型的集合。

回到我们的代码，让我们使用以下方式将最后一列转换为 NumPy 数组：

```
df['embedding'] = df['embedding'].apply(
    eval
).apply(
    np.array
)
```

在此步骤，我们的代码如下所示：

```
cat > src/app.py << EOF
from api import client
import pandas as pd
import numpy as np

def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text], 
        model=model
    ).data[0].embedding

# words.csv is a csv file with a column named 'text' 
# containing words
df = pd.read_csv('words.csv') 

# define the model
model = "text-embedding-ada-002"

# get the embedding for each word in the dataframe
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x, model=model
    )
)

# save the dataframe to a csv file
df.to_csv('embeddings.csv')

# read the csv file
df = pd.read_csv('embeddings.csv')

# convert the embedding axis to a NumPy array
df['embedding'] = df['embedding'].apply(
    eval
).apply(
    np.array
)
EOF
```

我们将向用户请求输入，读取输入，并执行语义搜索，将用户输入与数据框中的嵌入向量进行比较（用户输入即为搜索词）。这是通过余弦相似度函数完成的。

具体步骤如下：



## 代码解析与完整示例

## 代码片段解析

让我们分析上面代码中的三个主要操作：

1.  我们请求用户输入，并将其存储在名为 `user_search` 的变量中。

2.  `get_embedding` 函数获取用户指定搜索词 `user_search` 的嵌入向量。`model` 参数被设置为 `'text-embedding-ada-002'`，这指定了要使用的 OpenAI 文本嵌入模型。

3.  我们在数据框中创建一个名为 “similarity” 的新列，并使用 `apply` 方法和一个 lambda 函数来计算用户搜索词的嵌入向量与数据框中每个单词的嵌入向量之间的余弦相似度。

## 完整代码

```python
cat > src/app.py << EOF
from api import client
import pandas as pd
import numpy as np

def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text], 
        model=model
    ).data[0].embedding

def cosine_similarity(a, b):
    numerator = np.dot(a, b)
    denominator = np.linalg.norm(a) * np.linalg.norm(b)
    return numerator / denominator    

# words.csv is a csv file with a column named 'text' 
# containing words
df = pd.read_csv('words.csv') 

# define the model
model = "text-embedding-ada-002"

# get the embedding for each word in the dataframe
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x, 
        model=model
    )
)

# save the dataframe to a csv file
df.to_csv('embeddings.csv')

# read the csv file
df = pd.read_csv('embeddings.csv')

# convert the embedding axis to a NumPy array
df['embedding'] = df['embedding'].apply(
    eval
).apply(
    np.array
)

# get the search term from the user
user_search = input('Enter a search term: ')

# get the embedding for the search term
search_term_embedding = get_embedding(
    user_search, 
    model=model
)

# calculate the cosine similarity between 
# the search term and each word in the dataframe
df['similarity'] = df['embedding'].apply(
    lambda x: cosine_similarity(
        x, 
        search_term_embedding
    )
)

# print the dataframe
print(df)
EOF
```

## 运行与测试

运行代码后，你可以通过输入一个搜索词来测试它。例如，如果你输入 “office”，你应该会看到类似这样的表格：

```
                 text        embedding                                            similarity
0            0       apple  [0.00777884665876627, -0.023069249466061592, -...    0.830240
1            1      banana  [-0.013926557265222073, -0.03288617357611656, ...    0.805654
2            2      cherry  [0.006517840549349785, -0.019012855365872383, ...    0.792175
3            3         dog  [-0.00337603478692472, -0.017694612964987755, ...    0.828722
4            4         cat  [-0.007100660353899002, -0.017430506646633148,...    0.802095
5            5       house  [-0.007176146376878023, 0.007186704780906439, ...    0.874353
6            6         car  [-0.007485327776521444, -0.021592551842331886,...    0.821579
7            7        tree  [-0.00465209037065506, -0.013106998056173325, ...    0.825751
8            8       phone  [-0.0014444905100390315, -0.02283545397222042,...    0.853143
9            9    computer  [-0.003079379675909877, -0.014275545254349709,...    0.861701
10          10  television  [-0.004756690934300423, -0.019938383251428604,...    0.799461
11          11        book  [-0.006820248905569315, -0.01918574422597885, ...    0.838061
12          12       music  [-0.0018608466489240527, -0.023303421214222908...    0.820512
13          13        food  [0.022322265431284904, -0.027532152831554413, ...    0.831643
14          14       water  [0.019045095890760422, -0.012522426433861256, ...    0.816802
15          15         sky  [0.0049745566211640835, -0.0014098514802753925...    0.818561
16          16         air  [0.008967065252363682, -0.023472610861063004, ...    0.801313
17          17         sun  [0.02472955547273159, -0.0024875381495803595, ...    0.816008
18          18        moon  [0.01746830902993679, -0.00917647872120142, 0....    0.801884
19          19        star  [0.011601175181567669, -0.009590022265911102, ...    0.812202
20          20       ocean  [0.0055267661809921265, 3.4062537451973185e-05...    0.798045
21          21        desk  [0.012808148749172688, -0.020803043618798256, ...    0.890042
22          22         bed  [0.005880965385586023, 0.00404005404561758, 0....    0.823849
23          23        sofa  [0.011828833259642124, -0.011590897105634212, ...    0.814421
24          24        lamp  [0.006781177595257759, -0.008739246986806393, ...    0.833910
25          25      carpet  [0.00932883471250534, -0.013073415495455265, -...    0.802651
26          26      window  [0.007422781083732843, -0.016799665987491608, ...    0.829904
27          27        door  [-0.004837467800825834, -0.02687481977045536, ...    0.833266
28          28       floor  [0.018671365454792976, -0.021179255098104477, ...    0.861466
29          29     ceiling  [-0.017032397910952568, -0.009726257994771004,...    0.813452
30          30        wall  [0.0011230265954509377, 0.014665304683148861, ...    0.829238
31          31       clock  [-0.01110783126205206, -0.013732057064771652, ...    0.815311
32          32       watch  [-0.002464910503476858, -0.010481107048690319,...    0.818359
33          33     jewelry  [-0.016047729179263115, 0.01034056767821312, -...    0.783392
34          34        ring  [-0.02057298645377159, -0.02570943906903267, 0...    0.819219
35          35    necklace  [-0.024897022172808647, 0.0024072236847132444,...    0.777741
36          36    bracelet  [-0.03433946892619133, 0.005081846844404936, -...    0.779702
37          37     earring  [-0.025952277705073357, -0.009174846112728119,...    0.776344
38          38      wallet  [0.015422397293150425, -0.020142966881394386, ...    0.825861
39          39         key  [0.0036358926445245743, -0.02881169319152832, ...    0.815508
40          40       photo  [0.004301978275179863, -0.031353630125522614, ...    0.833180
```

通过使用 “similarity” 列，我们可以看到哪些单词在语义上与 “office” 相似。浮点值越高，表示 “text” 列中的单词越相似。

像 “necklace”、“bracelet” 和 “earring” 这样的词得分为 0.77，而像 “desk” 这样的词得分为 0.89。

为了使结果更易于阅读，我们可以按相似度列对数据框进行排序：

```python
# sort the dataframe by the similarity axis
df = df.sort_values(
    by='similarity', 
    ascending=False
)
```

我们也可以使用以下代码获取前 10 个相似结果：

```python
df.head(10)
```

## 最终代码

让我们来看一下最终的代码：



# 文本排版

## 基础示例：词嵌入搜索

```python
cat > src/app.py << EOF
from api import client
import pandas as pd
import numpy as np

def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text], 
        model=model
    ).data[0].embedding

def cosine_similarity(a, b):
    numerator = np.dot(a, b)
    denominator = np.linalg.norm(a) * np.linalg.norm(b)
    return numerator / denominator

# words.csv is a csv file with a column named 'text' 
# containing words
df = pd.read_csv('words.csv')

# define the model
model = "text-embedding-ada-002"

# get the embedding for each word in the dataframe
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x, model=model
    )
)

# save the dataframe to a csv file
df.to_csv('embeddings.csv')

# read the csv file
df = pd.read_csv('embeddings.csv')

# convert the embedding axis to a NumPy array
df['embedding'] = df['embedding'].apply(
    eval
).apply(
    np.array
)

# get the search term from the user
user_search = input('Enter a search term: ')

# get the embedding for the search term
search_term_embedding = get_embedding(
    user_search, 
    model=model
)

# calculate the cosine similarity between 
# the search term and each word in the dataframe
df['similarity'] = df['embedding'].apply(
    lambda x: cosine_similarity(
        x, 
        search_term_embedding
    )
)

# sort the dataframe by the similarity axis
df = df.sort_values(
    by='similarity', 
    ascending=False
)

# print the top 10 similarities
print(df.head(10))
EOF
```

这些是相似度最高的词：

```
 1 21          21      desk  [0.012808148749172688, -0.020803043618798256, ...    0.890\
 2 042
 3 5            5     house  [-0.007176146376878023, 0.007186704780906439, ...    0.874\
 4 353
 5 9            9  computer  [-0.003079379675909877, -0.014275545254349709,...    0.861\
 6 701
 7 28          28     floor  [0.018671365454792976, -0.021179255098104477, ...    0.861\
 8 466
 9 8            8     phone  [-0.0014444905100390315, -0.02283545397222042,...    0.853\
10 143
11 11          11      book  [-0.006829570047557354, -0.019116051495075226,...    0.838\
12 060
13 24          24      lamp  [0.006781177595257759, -0.008739246986806393, ...    0.833\
14 910
15 27          27      door  [-0.004837467800825834, -0.02687481977045536, ...    0.833\
16 266
17 40          40     photo  [0.004301978275179863, -0.031353630125522614, ...    0.833\
18 180
19 13          13      food  [0.022320540621876717, -0.026822732761502266, ...    0.831\
20 016
```

你可以尝试运行代码，并输入其他词语（如“dog”、“hat”、“fashion”、“phone”、“video game”等）来查看结果。

## 深入了解：嵌入的工作原理

嵌入的概念并非新事物，它已经存在了很长时间。然而，近年来由于深度学习的兴起以及 Word2Vec、GloVe 和 FastText 等词嵌入的成功，它变得越来越受欢迎。

嵌入能够理解“Apple”比“Dog”更接近“Banana”，这是基于它们在大型数据集中的使用和上下文来捕获词语之间语义关系的结果。这个过程可以分解为几个关键组成部分：

*   **基于上下文的训练**：嵌入是通过在大规模文本语料库上训练模型生成的。这些模型，例如 [Word2Vec](https://en.wikipedia.org/wiki/Word2vec)、[GloVe](https://en.wikipedia.org/wiki/GloVe) 或 [BERT](https://en.wikipedia.org/wiki/BERT_(language_model))，通过观察词语在句子中的使用方式来学习。例如，“Apple”和“Banana”可能经常出现在与水果、食物、饮食习惯或营养相关的相似上下文中，而“Dog”则出现在与动物、宠物或户外活动相关的上下文中。

*   **捕获语义关系**：通过训练，模型学会将词语与其上下文关联起来。这意味着出现在相似上下文中的词语在嵌入空间中被放置得更近。模型并不像人类那样理解“Apple”或“Banana”的含义，而是认识到这些词语共享相似的使用模式，从而将它们与具有不同关联的“Dog”区分开来。

*   **高维向量空间**：在高维向量空间中，每个词被表示为一个向量（空间中的一个点）。这些点之间的距离是语义相似性的度量。像余弦相似度这样的技术被用来衡量这些向量之间的接近程度。“Apple”和“Banana”的向量会更接近，而“Dog”则会离这两个词更远。

*   **从共现中学习**：其基本原理是，具有相似含义的词语比含义不相关的词语更频繁地出现在相似的上下文中。这一原理通常被概括为“[通过词语的伙伴来认识它](https://en.wikipedia.org/wiki/John_Rupert_Firth)”，它允许嵌入模型推断出“Apple”和“Banana”是相关的（两者都是水果），并且两者都与“Dog”截然不同。

# 高级嵌入示例

## 预测您偏好的咖啡

本部分的目标是根据用户的输入推荐最佳的咖啡混合豆。例如，如果用户输入“*Ethiopia Dumerso*”，程序将发现“*Ethiopia Dumerso*”、“*Ethiopia Guji Natural Dasaya*”和“*Organic Dulce de Guatemala*”是与他们选择最接近的混合豆。因此，我们将开发的应用程序的输出将包含这三种混合豆。

我们需要一个可以从 Kaggle 下载的数据集。访问 Kaggle 并下载名为 [simplified_coffee.csv](https://www.kaggle.com/datasets/schmoyote/coffee-reviews-dataset?select=simplified_coffee.csv) 的数据集。（您需要创建一个账户。）或者，您可以在 [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files/) GitHub 仓库中找到相同的数据集。

下载数据集并将其保存在“src/data”文件夹中。

示例：

```bash
# Create the directory
mkdir -p src/data

# Download the dataset
wget https://raw.githubusercontent.com/\
eon01/Openai_GPT_for_Python_Developers_Files/\
main/datasets/coffee_reviews_dataset/\
simplified_coffee.csv.gz \
-O src/data/simplified_coffee.csv.gz

# Extract the .gz file
gunzip -k src/data/simplified_coffee.csv.gz

# Delete the archive
rm src/data/simplified_coffee.csv.gz
```

该数据集包含 1267 行（混合豆）和 9 个特征：

*   `name`（咖啡名称）

*   `roaster`（烘焙商名称）

*   `roast`（烘焙类型）

*   `loc_country`（烘焙商所在国家）

*   `origin`（咖啡豆产地）

*   `100g_USD`（每 100 克的价格，美元）

*   `rating`（评分，满分 100）

*   `review_date`（评论日期）

*   `review`（评论文本）

我们对这个数据集的兴趣在于用户所做的评论。这些评论是由数据集所有者从 [www.coffeereview.com](http://www.coffeereview.com/) 抓取的。

当用户输入咖啡名称时，我们将使用 OpenAI 嵌入 API 端点获取该咖啡评论文本的嵌入。然后，我们将计算输入咖啡评论与数据集中所有其他评论之间的余弦相似度。余弦相似度分数最高的评论将与输入咖啡的评论最相似。然后，我们将向用户显示最相似咖啡的名称。

例如，如果我们有这些咖啡混合豆的评论（A、B、C、D、E），输入咖啡混合豆 A 名称的用户应该得到 E 作为推荐，因为它具有最高的相似度。




## 咖啡拼配品鉴回顾

## 拼配 A
精致，带有甜美的香料风味。余韵凝聚为枣子和榛子的风味，伴有雪松的底调。

醇厚，香气浓郁，带有一丝柑橘气息。香气和杯中风味呈现黑巧克力、烤核桃、橙花、雪松和红糖。甜度明亮，酸度活泼；口感饱满、丝滑。余韵以黑巧克力和核桃为主，伴有雪松底调。

## 拼配 C
活泼，带有果味精华的酸甜感。香气和杯中风味呈现覆盆子、澳洲坚果、栀子花、竹子和糖蜜。甜酸结构，酸度明快；口感轻盈、丝滑。余韵是覆盆子和澳洲坚果的愉悦融合，并伴有竹子的风味。

## 拼配 D
醇厚，带有泥土气息和一丝烟熏感。香气和杯中风味呈现黑醋栗、榛子、木槿花、橡木和糖蜜。甜度深沉，酸度低；口感顺滑、醇厚。余韵将黑醋栗和榛子与橡木背景相结合。

## 拼配 E
微妙，带有精致的香料风味和甜美的基调。香气和杯中风味呈现枣子、杏仁、兰花、雪松和枫糖浆。甜度结构，酸度柔和圆润；口感丝滑、柔滑。余韵是枣子和杏仁的平滑交织，伴有雪松的暗流。

---

让我们一步一步开始。

激活你的虚拟开发环境并安装 NLTK：

```
workon openaigptforpythondevelopers
pip install nltk==3.8.1
```

> ℹ️ 自然语言工具包，通常称为 NLTK，是一套用于符号和统计自然语言处理的库和程序。它专为英语设计，并使用 Python 编程语言实现。

让我们开始编码。我们将对上一个示例中使用的代码进行轻微修改。

这是我们新的 `app.py` 文件：

```
cat << EOF > src/api.py
import os
from openai import OpenAI

with open("src/.env") as env:
    for line in env:
        key, value = line.strip().split("=")
        os.environ[key] = value

client = OpenAI(
api_key=os.environ['API_KEY'], 
organization=os.environ['ORG_ID']
)

def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text], 
        model=model
    ).data[0].embedding
EOF
```

我们还需要创建一个名为 `utils.py` 的新文件，其中将包含实用函数，例如我们在上一个示例中使用的 `cosine_similarity` 函数，以及本章中将要使用的其他函数。

```
cat << EOF > src/utils.py
import pandas as pd
import numpy as np
import nltk

def cosine_similarity(a, b):
    numerator = np.dot(a, b)
    denominator = np.linalg.norm(a) * np.linalg.norm(b)
    return numerator / denominator

def download_nltk_data():
    # Check and download the 'punkt' tokenizer models
    try:
        nltk.data.find('tokenizers/punkt')
    except LookupError:
        nltk.download('punkt')

    # Check and download the 'stopwords' corpus
    try:
        nltk.data.find('corpora/stopwords')
    except LookupError:
        nltk.download('stopwords')

def preprocess_text(text):
    from nltk.corpus import stopwords
    from nltk.stem import PorterStemmer
    from nltk.tokenize import word_tokenize    
    # Tokenize text
    tokens = word_tokenize(text)

    # Convert to lower case
    tokens = [
        word.lower() for word in tokens
    ]

    # Remove punctuation
    words = [
        word for word in tokens if word.isalpha()
    ]

    # Filter out stop words
    stop_words = set(
        stopwords.words('english')
    )
    words = [
        word for word in words if word not in stop_words
    ]

    # Stemming
    stemmer = PorterStemmer()
    stemmed_words = [
        stemmer.stem(word) for word in words
    ]

    return ' '.join(stemmed_words)
EOF
```

`download_nltk_data` 函数旨在确保 NLTK（自然语言工具包）库所需的数据集和模型在你的 Python 环境中可用。以下是我们正在下载的数据集和模型的细分：

*   `tokenizers/punkt`：这是 Punkt 分词器模型，用于使用无监督算法将文本分割成句子列表。

*   `corpora/stopwords`：这是一个“停用词”数据集，包含像 ‘is’、‘in’、‘at’、‘which’ 等通常在 NLP 任务的预处理步骤中被移除的词语。

`preprocess_text` 函数旨在通过分词、转换为小写、移除标点符号、移除停用词和词干提取来预处理文本。以下是每个步骤的细分：

*   **分词**：这是将文本分割成单词或句子列表的过程。在我们的例子中，我们使用单词分词器将文本分割成单词列表。

*   **转换为小写**：此过程将文本中的所有单词转换为小写。这样做是为了减少词汇量，因为像 ‘The’ 和 ‘the’ 这样的词会被分词器视为不同的词。

*   **移除标点符号**：此过程从文本中移除标点符号。标点符号对我们的任务没有用处，所以我们将其移除。

*   **移除停用词**：停用词是像 ‘is’、‘in’、‘at’、‘which’ 等通常在 NLP 任务的预处理步骤中被移除的词语。我们移除它们是因为它们对我们的任务没有用处。

*   **词干提取**：此过程将单词转换为其词根形式。例如，‘running’ 被转换为 ‘run’。这样做是为了减少词汇量，因为像 ‘running’ 和 ‘run’ 这样的词会被分词器视为不同的词。

---

在继续之前，我们将插入一段解释词干提取及其替代方法——词形还原。词干提取和词形还原都是用于将单词还原为其基本形式或词根形式的技术，但它们处理此任务的方式不同：

**词干提取**通过以某种粗略的方式截断词尾来简化单词，而不考虑单词的上下文或含义。这是一种快速但粗糙的获取词根形式的方法，但有时可能不准确，因为它仅仅基于常见模式移除后缀。

**词形还原**则是一个更复杂的过程，它考虑单词的含义及其在句子中的语法作用。它使用词典或单词的形态分析来准确地将它们还原为基本形式或词典形式（词元）。

如果你运行以下代码，你将看到词干提取和词形还原之间的区别：




# 文本处理与相似度计算

## 词干提取与词形还原

```python
import nltk
from nltk.stem import PorterStemmer
from nltk.stem import WordNetLemmatizer

# Download necessary NLTK data
nltk.download('wordnet')
nltk.download('omw-1.4')

# Initialize stemmer and lemmatizer
stemmer = PorterStemmer()
lemmatizer = WordNetLemmatizer()

# List of words to process
words = [
    'running', 
    'runner', 
    'jumps', 
    'easily', 
    'better'
]

# Stemming process
stemmed_words = [
    stemmer.stem(word) for word in words
]

# Lemmatization process with POS specification
# (POS: Part of Speech)
lemmatized_words = []
for word in words:
    # Default to noun
    pos_tag = 'n'
    if word in ['better']:
        # Treat this example as an adjective
        pos_tag = 'a' 
    elif word in ['running', 'jumps']: 
        # Treat these examples as verbs
        pos_tag = 'v'
    elif word in ['easily']:
        # Treat this example as an adverb
        pos_tag = 'r'
    else:
        # Treat all other examples as nouns
        pos_tag = 'n'
    lemmatized_word = lemmatizer.lemmatize(
        word, 
        pos=pos_tag
    )
    lemmatized_words.append(lemmatized_word)

# Print results
print("Original: ", words)
print("Stemmed: ", stemmed_words)
print("Lemmatized: ", lemmatized_words)
```

输出结果如下：

```
Original: ['running', 'runner', 'jumps', 'easily', 'better']
Stemmed: ['run', 'runner', 'jump', 'easili', 'better']
Lemmatized: ['run', 'runner', 'jump', 'easily', 'good']
```

根据输出结果，我们可以看到词干提取将“running”简化为“run”，因为它根据其规则集识别并移除了“-ing”后缀。词干提取遵循预定义的规则，而不理解上下文或单词的完整形态分析。

另一方面，词形还原旨在通过考虑单词在上下文中的含义和词性（`pos`）来正确识别单词的基本形式（“词元”）。因此，当“running”被识别为动词时，词形还原会将其转换为“run”，这得益于词形还原器对单词形式及其语法作用的理解。同样的情况也适用于“better”，当它被识别为形容词时，词形还原会将其转换为“good”，而词干提取则会将其保留为“better”。

> ℹ️ 词干提取比词形还原更快、更简单，但准确性较低。词形还原比词干提取更准确，但速度更慢、更复杂。

## 导入函数与读取输入

接下来，我们将导入在主文件`app.py`中创建的函数：

```python
from api import get_embedding
from utils import (
    cosine_similarity, 
    download_nltk_data, 
    preprocess_text
)
```

然后，我们将读取用户输入：

```python
# Read user input
input_coffee_name = input("Enter a coffee name: ")
```

## 加载数据集与预处理

接下来，我们将 CSV 文件加载到 Pandas DataFrame 中。请注意，这里我们只读取前 50 行。您可以修改此代码并移除`nrows`以加载整个 CSV 数据集。

```python
dataset_file_path = os.path.join(
    os.path.dirname(__file__),
    'data', 
    'simplified_coffee.csv'
)
# Load the CSV file into a Pandas DataFrame 
# (only the first 50 rows for this example)
df = pd.read_csv(
    dataset_file_path, 
    nrows=50
)
```

然后，我们将预处理所有评论文本：

```python
# Preprocess the review text
df['preprocessed_review'] = df['review'].apply(
    preprocess_text
)
```

## 获取嵌入向量

现在，我们需要获取每条评论的嵌入向量。我们将使用从`api`导入的`get_embedding`函数，并将其应用于 DataFrame 中的每条评论：

```python
# The model to use
model = "text-embedding-ada-002"
# Get the embeddings for each review
review_embeddings = []
for review in df['preprocessed_review']:
    review_embeddings.append(
        get_embedding(
            review, 
            model=model
        )
    )
```

## 获取输入咖啡的索引

然后，我们需要获取输入咖啡名称的索引。如果咖啡名称不在我们的数据库中，我们将退出程序：

```python
# Get the index of the input coffee name
try:
    input_coffee_index = \
    df[df['name'] == \
    input_coffee_name].index[0]
except:
    print("Please enter a valid coffee name.")
    exit()
```

以下是详细解释：

`input_coffee_index = df[df['name'] == input_coffee_name].index[0]`使用 Pandas 的`df[df['name'] == input_coffee_name]`来获取包含输入咖啡名称的 DataFrame 行。

例如，`df[df['my_column'] == my_value]`从 DataFrame`df`中选择`my_column`列的值等于`my_value`的行。

此代码返回一个仅包含满足此条件的行的新 DataFrame。生成的 DataFrame 具有与原始 DataFrame`df`相同的列，但仅包含满足条件的行。

例如，如果`df`是一个咖啡评论的 DataFrame（这是我们的情况），而`my_column`是“name”列，那么`df[df['name'] == 'Ethiopia Yirgacheffe']`将返回一个仅包含“Ethiopia Yirgacheffe”咖啡评论的新 DataFrame。

接下来，我们使用`index[0]`来获取该行的索引。`index[0]`从`df[df['name'] == input_coffee_name]`返回的过滤后的 DataFrame 中检索第一个索引。

换句话说，以下是代码每个部分的分解：

1. `df['name'] == input_coffee_name`创建一个布尔掩码，对于“name”列等于`input_coffee_name`的行，该掩码为`True`，对于所有其他行，该掩码为`False`。

2. `df[df['name'] == input_coffee_name]`使用此布尔掩码过滤 DataFrame，并返回一个仅包含“name”列等于`input_coffee_name`的行的新 DataFrame。

3. `df[df['name'] == input_coffee_name].index`返回过滤后的 DataFrame 的索引标签。

4. `index[0]`从生成的索引标签中检索第一个索引标签。由于过滤后的 DataFrame 只包含一行，因此这是该行的索引标签。

## 计算余弦相似度

接下来，让我们计算输入咖啡的评论与所有其他评论之间的余弦相似度：

```python
# Calculate the cosine similarity between 
# the input coffee's review and all other reviews
similarities = []
input_review_embedding = \
review_embeddings[input_coffee_index]

for review_embedding in review_embeddings:
    similarity = cosine_similarity(
        input_review_embedding, 
        review_embedding
    )
    similarities.append(similarity)
```

`cosine_similarity(input_review_embedding, review_embedding)`使用我们从`openai.embeddings_utils`模块导入的`cosine_similarity()`函数来计算输入咖啡的评论与当前评论之间的余弦相似度。（我们在前面的示例中已经使用过此函数。）

## 获取最相似评论的索引

接下来，让我们获取最相似评论的索引，不包括输入咖啡本身的评论。

```python
# Get the indices of the most similar reviews 
# (excluding the input coffee's review itself)
most_similar_indices = \
np.argsort(similarities)[-6:-1]
```

如果您以前使用过 NumPy，您可能熟悉`argsort`，因此您可以跳过以下解释。如果是第一次使用，这里有一个快速解释：

`np.argsort(similarities)[-6:-1]`使用 NumPy 的`argsort()`函数来获取与输入咖啡评论最相似的前 5 条评论的索引。换句话说，`argsort()`返回将按升序对相似度数组进行排序的索引。

考虑这个示例：`similarities = [0.8, 0.5, 0.9, 0.6, 0.7, 0.4, 0.3, 0.2, 0.1, 0.0]`。以下是`np.argsort(similarities)[-6:-1]`的工作原理：



1. `np.argsort(similarities)` 会返回排序后的索引：`[9, 8, 7, 6, 5, 4, 1, 3, 0, 2]`。该数组是根据 `similarities` 的值排序的：`similarities[0] = 0.8`，`similarities[1] = 0.5`，`similarities[2] = 0.9`，依此类推。

2. `np.argsort(similarities)[-6:-1]` 会返回从排序数组末尾算起的第 6 个到第 2 个索引：`[5, 4, 1, 3, 0]`。

当调用 `np.argsort(similarities)` 时，它会返回一个索引数组，该数组能将 `similarities` 数组按升序排序。换句话说，排序后数组中的第一个索引对应 `similarities` 中值最小的元素，而最后一个索引对应值最大的元素。

考虑这个例子 `[0.8, 0.5, 0.9, 0.6, 0.7, 0.4, 0.3, 0.2, 0.1, 0.0]`。最小值（`0.0`）的索引是 `9`，第二小值（`0.1`）的索引是 `8`，依此类推。最终得到的排序索引数组是 `[9, 8, 7, 6, 5, 4, 1, 3, 0, 2]`。

然后，这个排序后的索引数组被用来获取前 5 个最相似评论的索引，方法是切片数组以获取从末尾算起的第 5 个到第 1 个元素：`[5, 4, 1, 3, 0]`。这些索引对应于按相似度降序排列的最相似评论。

你可能会问，为什么我们不使用 `[-5:]`？

如果我们使用 `np.argsort(similarities)[-5:]` 而不是 `np.argsort(similarities)[-6:-1]`，我们将得到五个最相似的评论，包括输入咖啡本身的评论。我们将输入咖啡的评论从最相似的列表中排除，因为推荐用户已经尝试过的相同咖啡没有帮助。通过使用 `[-6:-1]`，我们排除了切片中的第一个元素，该元素对应于输入咖啡的评论。

你可能会好奇为什么评论本身会出现在相似度数组中。

评论是在我们使用 `get_embedding()` 函数为每个评论创建嵌入时被添加到 `review_embeddings` 数组中的。

接下来，我们需要获取最相似咖啡的名称：

```python
## 获取最相似咖啡的名称
similar_coffee_names = df.iloc[most_similar_indices]\
['name']\
.tolist()
```

`df.iloc[most_similar_indices]['name'].tolist()` 使用 Pandas 的 `iloc[]` 函数来获取最相似咖啡的名称。`iloc[]` 检索 DataFrame 中与最相似评论对应的行。例如，如果最相似的索引是 `[3, 4, 0, 2]`，`df.iloc[most_similar_indices]` 会返回 DataFrame 中对应于第 4、第 5、第 1 和第 3 个最相似评论的行。

然后，我们使用 `['name']` 来获取这些行的 `name` 列。最后，我们使用 `tolist()` 将该列转换为列表。这样我们就得到了最相似咖啡的名称列表。

最后，我们需要打印结果：

```python
## 打印结果
print(
    "The most similar coffees to "
    f"{input_coffee_name} are:"
)
for coffee_name in similar_coffee_names:
    print(coffee_name)
```

这是最终的代码：

```bash
cat << EOF > src/app.py
import os
import pandas as pd
import numpy as np
from api import get_embedding
from utils import (
    cosine_similarity, 
    download_nltk_data, 
    preprocess_text
)

# 下载必要的 NLTK 数据
download_nltk_data()

dataset_file_path = os.path.join(
    os.path.dirname(__file__),
    'data', 
    'simplified_coffee.csv'
)

# 读取用户输入
input_coffee_name = input("Enter a coffee name: ")

# 将 CSV 文件加载到 Pandas DataFrame 中
# （本示例仅使用前 50 行）
df = pd.read_csv(
    dataset_file_path,
    nrows=50
)

# 预处理评论文本
df['preprocessed_review'] = df['review'].apply(
    preprocess_text
)

# 要使用的模型
model = "text-embedding-ada-002"
# 获取每个评论的嵌入
review_embeddings = []
for review in df['preprocessed_review']:
    review_embeddings.append(
        get_embedding(
            review, 
            model=model
        )
    )

# 获取输入咖啡名称的索引
try:
    input_coffee_index = \
    df[df['name'] == \
    input_coffee_name].index[0]
except:
    print("Please enter a valid coffee name.")
    exit()

# 计算输入咖啡评论与所有其他评论之间的余弦相似度
similarities = []
input_review_embedding = \
review_embeddings[input_coffee_index]

for review_embedding in review_embeddings:
    similarity = cosine_similarity(
        input_review_embedding, 
        review_embedding
    )
    similarities.append(similarity)

## 获取最相似评论的索引
# （排除输入咖啡本身的评论）
most_similar_indices = \
np.argsort(similarities)[-6:-1]

## 获取最相似咖啡的名称
similar_coffee_names = df.iloc[most_similar_indices]\
['name']\
.tolist()

## 打印结果
print(
    "The most similar coffees to"
    f"{input_coffee_name} are:"
)
for coffee_name in similar_coffee_names:
    print(coffee_name)
EOF
```

执行应用程序（`python src/app.py`）并从数据库中提供一个输入。这是一个成功执行的示例：

```
Enter a coffee name: Organic Ethiopia Kirite

The most similar coffees to Organic Ethiopia Kirite are:

El Peñon Nicaragua
Colombia David Gomez 100% Caturra
Panama Auromar Estate Geisha Peaberry
Ethiopia Yirgacheffe Natural G1
Ethiopia Shakiso Mormora
```

## 创建“模糊”搜索

之前代码的一个潜在问题是，用户必须输入数据集中存在的咖啡的确切名称，例如“*Estate Medium Roast*”、“*Gedeb Ethiopia*”等。这在现实生活中不太可能发生。用户可能会漏掉一个字符或一个单词，输错名称，或者使用不同的大小写，这将导致搜索终止并显示消息 `Please enter a valid coffee name.`。

一个解决方案是执行更灵活的查找。例如，我们可以搜索包含输入咖啡名称的名称，同时忽略大小写。

以下是如何在数据框中搜索与输入咖啡名称相似的咖啡名称：

```python
# 获取输入咖啡名称的索引
try:   
    # 在数据框中搜索与输入咖啡名称相似的咖啡名称
    input_coffee_index = df[
        df['name'].str.contains(
            input_coffee_name, 
            case=False
        )
    ].index[0]
    print(
        "Found a coffee name that looks like "
        f"{df.iloc[input_coffee_index]['name']}. "
        "Using this coffee name instead."
    )
except:
    print(
        "Sorry, we don't have that coffee name in "
        "our database. Please try again."
    )
    exit()
```

以下是如何在数据框中搜索所有与输入咖啡名称相似的咖啡名称：

```python
# 获取输入咖啡名称的索引
try:   
    # 在数据框中搜索所有与输入咖啡名称相似的咖啡名称
    input_coffee_indexes = df[
        df['name'].str.contains(
            input_coffee_name, 
            case=False
        )
    ].index
except:
    print(
        "Sorry, we couldn't find any coffee "
        "with that name."
    )
    exit()
```



通过在数据集中使用用户输入的单词“*Ethiopia*”搜索所有相似的咖啡名称，我们大约会得到 390 个结果。然后，我们需要处理这些结果中每个描述的嵌入向量，并将其与其他咖啡描述的嵌入向量进行比较。这可能会很耗时，因为我们很可能会得到大量的结果。在这种情况下，更有效的方法是从所有结果中只使用 3 个名称，但我们应该如何选择它们呢？我们应该从结果中随机选择一些名称吗？

一个更有效的解决方案是使用模糊搜索技术。例如，我们可以使用 Python 来实现[Levenshtein 距离](https://en.wikipedia.org/wiki/Levenshtein_distance)技术。

> ℹ️ 简单来说，两个单词之间的 Levenshtein 距离是将一个单词转换为另一个单词所需的最少单字符编辑次数（插入、删除或替换）。

你不需要自己重新实现任何算法，因为大多数算法在[textdistance](https://github.com/life4/textdistance)等库中都已现成可用。

另一种方法是在用户输入和咖啡名称之间运行余弦相似度搜索。

```
# get the index of the input coffee name
try:    
    input_coffee_index = df[
        df['name'] == input_coffee_name
    ].index[0]
except IndexError:
    # get the embeddings for each name
    print(
        "Searching for a similar coffee name..."
    )
    name_embeddings = []
    for name in df['name']:
        name_embeddings.append(
            get_embedding(
                name, model=model
            )
        )
    # perform a cosine similarity search 
    # on the input coffee name
    input_coffee_embedding = get_embedding(
        input_coffee_name, 
        model=model
        )
    _similarities = []
    for name_embedding in name_embeddings:        
        _similarities.append(
            cosine_similarity(
                input_coffee_embedding, 
                name_embedding
            )
        )
    input_coffee_index = _similarities.index(
        max(_similarities)
    )
except:
    print(
        "Sorry, we don't have that coffee name "
        "in our database. Please try again."
    )
    exit()
```

这意味着我们将在同一段代码中进行两次余弦相似度搜索：

*   搜索与用户输入最接近的名称（`name_embeddings`）

*   搜索与用户输入最接近的描述（`review_embeddings`）

我们也可以在同一段代码中结合使用模糊搜索和余弦相似度搜索技术。

以下是最终的代码：

```
cat << EOF > src/app.py
import os
import pandas as pd
import numpy as np
from api import get_embedding
from utils import (
    cosine_similarity, 
    download_nltk_data, 
    preprocess_text
)
# Download necessary NLTK data
download_nltk_data()

dataset_file_path = os.path.join(
    os.path.dirname(__file__),
    'data', 
    'simplified_coffee.csv'
)

# Read user input
input_coffee_name = input("Enter a coffee name: ")

# Load the CSV file into a Pandas DataFrame
# (only the first 50 rows for this example)
df = pd.read_csv(
    dataset_file_path,
    nrows=50
)

# Preprocess the review text
df['preprocessed_review'] = df['review'].apply(
    preprocess_text
)

# The model to use
model = "text-embedding-ada-002"
# Get the embeddings for each review
review_embeddings = []

for review in df['preprocessed_review']:
    review_embeddings.append(
        get_embedding(
            review, 
            model=model
        )
    )

# get the index of the input coffee name
try:    
    input_coffee_index = df[
        df['name'] == input_coffee_name
    ].index[0]
except IndexError:
    # get the embeddings for each name
    print(
        "Searching for a similar coffee name..."
    )
    name_embeddings = []
    for name in df['name']:
        name_embeddings.append(
            get_embedding(
                name, model=model
            )
        )
    # perform a cosine similarity search on the input coffee name
    input_coffee_embedding = get_embedding(
        input_coffee_name, 
        model=model
        )
    _similarities = []
    for name_embedding in name_embeddings:        
        _similarities.append(
            cosine_similarity(
                input_coffee_embedding, 
                name_embedding
            )
        )
    input_coffee_index = _similarities.index(
        max(_similarities)
    )
except:
    print(
        "Sorry, we don't have that coffee name "
        "in our database. Please try again."
    )
    exit()

# Calculate the cosine similarity between
# the input coffee's review and all other reviews
similarities = []
input_review_embedding = \
review_embeddings[input_coffee_index]

for review_embedding in review_embeddings:
    similarity = cosine_similarity(
        input_review_embedding, 
        review_embedding
    )
    similarities.append(similarity)

# Get the indices of the most similar reviews
# (excluding the input coffee's review itself)
most_similar_indices = \
np.argsort(similarities)[-6:-1]

# Get the names of the most similar coffees
similar_coffee_names = df.iloc[most_similar_indices]\
['name']\
.tolist()

# Print the results
print(
    "The most similar coffees to "
    f"{input_coffee_name} are:"
)
for coffee_name in similar_coffee_names:
    print(coffee_name)
EOF
```

要测试模糊搜索，请使用 `python src/app.py` 运行应用程序，并输入“Ethiopian Kirite”而不是“Organic Ethiopia Kirite”。后者存在于数据集中，但前者不存在。输出结果应与你输入“Organic Ethiopia Kirite”时相同。

```
Enter a coffee name: Ethiopian Kirite
Searching for a similar coffee name...

The most similar coffees to "Ethiopian Kirite" are:

El Peñon Nicaragua
Colombia David Gomez 100% Caturra
Panama Auromar Estate Geisha Peaberry
Ethiopia Yirgacheffe Natural G1
Ethiopia Shakiso Mormora
```

## 使用嵌入进行新闻分类预测：零样本分类

本示例介绍了一个零样本新闻分类器，用于预测新闻文章的类别。

> ℹ️ 零样本分类器是指一种分类模型或系统，能够将数据正确分类到其在训练期间未曾见过的类别中。“零样本”一词表明模型没有在这些特定类别上进行过训练（即见过零个样本），但它仍然可以对它们进行预测。这与典型的监督学习范式形成对比，在后者中，模型在特定类别上进行训练，并且只能预测这些类别。

我们还需要定义一个新闻类别列表：

```
from api import get_embedding
from utils import cosine_similarity

categories = [
    'U.S. NEWS', 
    'COMEDY', 
    'PARENTING', 
    'WORLD NEWS', 
    'CULTURE & ARTS', 
    'TECH', 
    'SPORTS'
    ]
```

接下来，让我们编写函数 `classify_sentence`，将句子分类为上述类别之一。



```
# 定义一个函数来对句子进行分类
def classify_sentence(sentence, model):
    # 获取句子的嵌入向量
    sentence_embedding = get_embedding(
        sentence, 
        model=model
    )
    # 计算句子与每个类别之间的相似度分数
    similarity_scores = {}
    for category in categories:
        category_embeddings = get_embedding(
            category, 
            model=model
        )
        similarity_scores[
            category
        ] = cosine_similarity(
            sentence_embedding, 
            category_embeddings
        )
    # 返回相似度分数最高的类别
    return max(
        similarity_scores, 
        key=similarity_scores.get
    )
```

以下是函数各部分的功能说明：

1.  `sentence_embedding = get_embedding(sentence, model=model)`：这一行使用 OpenAI 的 `get_embedding` 函数来获取输入句子的嵌入向量。`model=model` 参数指定了用于生成嵌入向量的 OpenAI 模型。

2.  `category_embeddings = get_embedding(category, model=model)`：我们在 `for` 循环内部获取当前类别的嵌入向量。

3.  `similarity_scores[category] = cosine_similarity(sentence_embedding, category_embeddings)`：我们计算句子嵌入向量与类别嵌入向量之间的余弦相似度，并将结果存储在 `similarity_scores` 字典中。

4.  `return max(similarity_scores, key=similarity_scores.get)`：我们返回相似度分数最高的类别。`max` 函数在 `similarity_scores` 字典中找到具有最大值（相似度分数）的键（类别）。

我们现在可以使用 `classify_sentence` 函数对一些句子进行分类：

```
# 对句子进行分类
sentences = [
    "1 dead and 3 injured in El Paso, "
    "Texas, mall shooting",

    "Director Owen Kline Calls "
    "Funny Pages His ‘Self-Critical’ Debut",

    "15 spring break ideas for families "
    "that want to get away",
    
    "The US is preparing to send " 
    "more troops to the Middle East",
    
    "Bruce Willis' 'condition has progressed' "
    "to frontotemporal dementia, his family "
    "says",

    "Get an inside look at Universal’s "
    "new Super Nintendo World",

    "Barcelona 2-2 Manchester United: "
    "Marcus Rashford shines but "
    "Raphinha salvages draw for hosts",

    "Chicago bulls win the NBA championship",

    "The new iPhone 12 is now available",

    "Scientists discover a new dinosaur "
    "species",

    "The new coronavirus vaccine is now "
    "available",    

    "The new Star Wars movie is now "
    "available",

    "Amazon stock hits a new record high",
]

model = "text-embedding-ada-002"

for sentence in sentences:
    category = classify_sentence(
        sentence, 
        model=model
    )
    print(f"'{sentence[:50]}..' => {category}")
    print()
```

以下是最终代码的样子：

```
cat << EOF > src/app.py
from api import get_embedding
from utils import cosine_similarity

categories = [
    'U.S. NEWS', 
    'COMEDY', 
    'PARENTING', 
    'WORLD NEWS', 
    'CULTURE & ARTS', 
    'TECH', 
    'SPORTS'
    ]

# 定义一个函数来对句子进行分类
def classify_sentence(sentence, model):
    # 获取句子的嵌入向量
    sentence_embedding = get_embedding(
        sentence, 
        model=model
    )
    # 计算句子与每个类别之间的相似度分数
    similarity_scores = {}
    for category in categories:
        category_embeddings = get_embedding(
            category, 
            model=model
        )
        similarity_scores[
            category
        ] = cosine_similarity(
                sentence_embedding, 
                category_embeddings
        )
    # 返回相似度分数最高的类别
    return max(
        similarity_scores, 
        key=similarity_scores.get
    )

# 对句子进行分类
sentences = [
    "1 dead and 3 injured in El Paso, "
    "Texas, mall shooting",

    "Director Owen Kline Calls "
    "Funny Pages His ‘Self-Critical’ Debut",

    "15 spring break ideas for families "
    "that want to get away",
    
    "The US is preparing to send " 
    "more troops to the Middle East",
    
    "Bruce Willis' 'condition has progressed' "
    "to frontotemporal dementia, his family "
    "says",

    "Get an inside look at Universal’s "
    "new Super Nintendo World",

    "Barcelona 2-2 Manchester United: "
    "Marcus Rashford shines but "
    "Raphinha salvages draw for hosts",

    "Chicago bulls win the NBA championship",

    "The new iPhone 12 is now available",

    "Scientists discover a new dinosaur "
    "species",

    "The new coronavirus vaccine is now "
    "available",    

    "The new Star Wars movie is now "
    "available",

    "Amazon stock hits a new record high",
]

model = "text-embedding-ada-002"

for sentence in sentences:
    category = classify_sentence(
        sentence, 
        model=model
    )
    print(f"'{sentence[:50]}..' => {category}")
    print()

EOF
```

使用 `python src/app.py` 执行上述代码后，输出应如下所示：

```
'1 dead and 3 injured in El Paso..' category is => WORLD NEWS

'Director Owen Kline Calls Funny..' category is => COMEDY

'15 spring break ideas for families..' category is => PARENTING

'The US is preparing to send more troops..' category is => WORLD NEWS

'Bruce Willis' 'condition has progressed'.. category is => WORLD NEWS

'Get an inside look at Universal’s new..' category is => WORLD NEWS

'Barcelona 2-2 Manchester United: Marcus..' category is => SPORTS

'Chicago bulls win the NBA championship..' category is => SPORTS

'The new iPhone 12 is now available..' category is => TECH

'Scientists discover a new dinosaur..' category is => WORLD NEWS

'The new coronavirus vaccine is now..' category is => WORLD NEWS

'The new Star Wars movie is now..' category is => WORLD NEWS

'Amazon stock hits a new record..' category is => WORLD NEWS
```

在下一个示例中，我们将继续使用相同的代码。

## 评估零样本分类器的准确性

在这个示例中，我们将评估在上一个示例中构建的零样本分类器的准确性。

我们将首先从 [Kaggle](https://www.kaggle.com/datasets/rmisra/news-category-dataset) 下载此数据集，并将其保存在 `src/data/news.json` 下。或者，你也可以从 [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files) 下载相同的数据集。

示例：

```
# 创建目录
mkdir -p src/data

# 下载数据集
wget https://raw.githubusercontent.com/\
eon01/Openai_GPT_for_Python_Developers_Files/\
main/datasets/news_category_dataset/news.json.zip \
-O src/data/news.json.zip

# 将压缩包解压到 src/data
unzip src/data/news.json.zip -d src/data

# 删除压缩包
rm src/data/news.json.zip
```

此数据集包含来自 [HuffPost](https://www.huffingtonpost.com/) 的约 21 万条新闻标题，时间跨度从 2012 年到 2022 年。该数据集将每篇文章的标题分类到一个类别中。

我们可以使用以下代码从数据集中提取所有类别：


## 使用 `precision_score` 函数评估分类器

我们将使用 `sklearn.metrics.precision_score` 函数来计算精确度分数。

> ℹ️ `precision_score` 的作用是计算预测类别的精确度。精确度是 `tp / (tp + fp)` 的比率，其中 `tp` 是真正例的数量，`fp` 是假正例的数量。直观地说，精确度是分类器不将负样本标记为正样本的能力。

让我们看看如何使用这个函数：

```python
def evaluate_precision(categories):
    # Load the dataset
    df = pd.read_json(
        "src/data/news.json", 
        lines=True
    ).head(20)

    y_true = []
    y_pred = []

    model = "text-embedding-ada-002"

    # Classify each sentence
    for _, row in df.iterrows():        
        real_category = row['category']
        predicted_category = classify_sentence(
            row['headline'],
            model=model
        )
        
        y_true.append(real_category)                
        y_pred.append(predicted_category)
        
        if real_category != predicted_category:
            print(
            "😏 Incorrect prediction: "
            f"{row['headline'][:50]}...\n"
            f"Real: {real_category[:20]}\n"
            f"Predicted: {predicted_category[:20]}"
            )
        else:
            print(
            "😀 Correct prediction: "
            f"{row['headline'][:50]}...\n"
            f"Real: {real_category[:20]}\n"
            f"Predicted: {predicted_category[:20]}"
            )

    # Calculate the precision score
    return precision_score(
        y_true, 
        y_pred, 
        average='micro', 
        labels=categories
    )
```

让我们看看每一行的作用：

1.  `df = pd.read_json("src/data/news.json", lines=True).head(20)`：这一行将“news.json”数据集的前 20 条记录读入一个 Pandas DataFrame。`lines=True` 参数指定文件包含每行一个 JSON 对象。为了获得更好的精度计算，你可以使用超过 20 条记录。但是，在这个例子中，我只使用 20 条。请随意使用更多记录。

2.  `y_true = []` 和 `y_pred = []`：我们初始化空列表来存储每个句子的真实类别和预测类别。

3.  `for _, row in df.iterrows():`：我们遍历 DataFrame 中的每一行。

4.  `real_category = row['category']` 和 `predicted_category = classify_sentence(row['headline'])`：这些行从当前行提取真实类别，并使用 `classify_sentence` 函数预测当前行标题的类别。

5.  `y_true.append(real_category)` 和 `y_pred.append(predicted_category)`：我们将真实类别和预测类别分别追加到 `y_true` 和 `y_pred` 列表中。

6.  `return precision_score(y_true, y_pred, average='micro', labels=categories)`：这一行使用 scikit 的 `precision_score` 函数计算预测类别的精确度分数。`average='micro'` 参数指定应通过计算真正例、假负例和假正例的总数来全局计算精确度。`labels=categories` 参数指定用于精确度计算的类别列表。

请注意，`micro` 可以是 `macro`、`samples`、`weighted` 或 `binary`。[官方文档](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html)解释了这些平均类型之间的区别。

总的来说，`evaluate_precision` 函数加载“news.json”数据集的一个小子集，使用 `classify_sentence` 函数预测每个标题的类别，并计算预测类别的精确度。返回的精确度分数代表了 `classify_sentence` 函数在这个数据集小子集上的准确性。

一旦我们组合了所有组件，代码将如下所示：

```python
cat << EOF > src/app.py
from api import get_embedding
from utils import cosine_similarity
import pandas as pd
from sklearn.metrics import precision_score
import json

# Find all categories (unique values) in the dataset
categories = set()
with open('src/data/news.json', 'r') as file:
    for line in file:
        data = json.loads(line)
        categories.add(data['category'])

categories = list(categories)        

# Define a function to classify a sentence
def classify_sentence(sentence, model):
    # Get the embedding of the sentence
    sentence_embedding = get_embedding(
        sentence, 
        model=model
    )
    # Calculate the similarity score 
    # between the sentence and each category
    similarity_scores = {}
    for category in categories:
        category_embeddings = get_embedding(
            category, 
            model=model
        )
        similarity_scores[
            category
        ] = cosine_similarity(
                sentence_embedding, 
                category_embeddings
        )
    # Return the category with the highest 
    # similarity score
    return max(
        similarity_scores, 
        key=similarity_scores.get
    )

def evaluate_precision(categories):
    # Load the dataset
    df = pd.read_json(
        "src/data/news.json", 
        lines=True
    ).head(20)

    y_true = []
    y_pred = []

    model = "text-embedding-ada-002"

    # Classify each sentence
    for _, row in df.iterrows():        
        real_category = row['category']
        predicted_category = classify_sentence(
            row['headline'],
            model=model
        )
        
        y_true.append(real_category)                
        y_pred.append(predicted_category)
        
        if real_category != predicted_category:
            print(
            "😏 Incorrect prediction: "
            f"{row['headline'][:50]}...\n"
            f"Real: {real_category[:20]}\n" 
            f"Predicted: {predicted_category[:20]}"
            )
        else:
            print(
            "😀 Correct prediction: "
            f"{row['headline'][:50]}...\n"
            f"Real: {real_category[:20]}\n"
            f"Predicted: {predicted_category[:20]}"
            )

    # Calculate the precision score
    return precision_score(
        y_true, 
        y_pred, 
        average='micro', 
        labels=categories
    )

# Evaluate the precision of the classifier
precision = evaluate_precision(categories)
print(f"Precision: {precision}")
EOF
```

执行上述代码后，使用 `python src/app.py`，你应该会看到精确度分数。如果精确度分数是 0.6，这意味着分类器能够正确预测数据集中 60%的标题类别。如果精确度分数是 0.8，这意味着分类器能够正确预测数据集中 80%的标题类别，以此类推。

理解精确度**本身没有根本性的决定性意义**至关重要。它是相对于所使用的“事实来源”而言的，在我们的例子中，就是“news.json”数据集。使用不同的数据集（或同一数据集的不同子集）将产生不同的精确度分数。

## 零样本分类器应用中的精确度：示例


在零样本分类器中，精确率在误报代价高昂或不可取的场景下非常有用。以下是一些示例来说明这一点：

*   **医疗诊断**：将零样本分类器想象成一种新的医疗检测手段，它能诊断训练期间未曾见过的疾病。精确率在这里至关重要，因为一次误报（错误地将健康人诊断为患病）可能导致不必要的压力、治疗和费用。

*   **内容审核**：社交媒体平台使用零样本分类器来标记有害内容。高精确率很重要，因为错误地将良性内容标记为有害（误报）可能导致审查和用户不满。

*   **金融欺诈检测**：将分类器想象成银行的欺诈检测系统。高精确率意味着它能准确标记欺诈交易，而不会用虚假警报（将合法交易标记为欺诈）打扰客户，从而确保客户信任。

*   **电子邮件垃圾邮件过滤**：使用零样本分类器来过滤垃圾邮件。精确率是关键，因为用户不希望重要的邮件被错误地归类为垃圾邮件（误报）。

*   **产品推荐系统**：将零样本分类器视为一个推荐产品的个人购物助手。高精确率确保它只推荐相关产品。

*   **自动化客户支持**：在使用零样本分类器将客户查询路由到相应部门的场景中，高精确率确保查询被正确分类。

*   **安全关键系统**：想象一下零样本分类器在自动驾驶汽车中，用于识别道路上的物体。高精确率对于避免误报（例如，将纸袋误认为石头）至关重要，否则可能导致不必要的或危险的机动操作。

在上述每个例子中，误报的代价都很高，这使得精确率成为衡量分类器性能的关键指标。

# 微调与最佳实践

## 少样本学习

像 `GPT-3` 和 `GPT-4` 这样的大型语言模型（LLMs）已经使用来自开放网络的海量数据（包含数十亿词汇）进行了预训练。这种广泛的训练使它们成为极其强大的工具，能够仅从几个例子中快速学习新任务。这个概念被称为“少样本学习”，它代表了人工智能领域的一项突破性进展。

毫无疑问，还有许多其他强大的开源[少样本学习项目可用](https://github.com/topics/few-shot-learning)。要实现这些少样本学习项目，有几个强大的 Python 库可供你使用：

*   [Pytorch – Torchmeta](https://tristandeleu.github.io/pytorch-meta/)：这是一个用于在 [PyTorch](https://pytorch.org/) 中进行少样本学习和元学习的扩展和数据加载器集合。

*   [Few Shot](https://github.com/oscarknagg/few-shot)：此仓库包含用于复现少样本学习研究的清晰、可读且经过验证的代码。

*   [FewRel](https://github.com/thunlp/FewRel)：这是一个大规模的少样本关系抽取数据集，包含超过一百种关系和数万个跨多个领域的标注实例。

*   [Few-Shot Object Detection (FsDet)](https://github.com/ucbdrive/few-shot-object-detection)：这包含了 [Simple Few-Shot Object Detection](https://arxiv.org/abs/2003.06957) 的官方少样本目标检测实现。

*   [Meta Transfer Learning](https://github.com/yaoyao-liu/meta-transfer-learning)：这是一个旨在解决具有挑战性的少样本学习设置的框架。该项目的目标是利用多个相似的低样本任务来学习如何为一个只有少量标记样本可用的新任务调整基础学习器。

*   [Prototypical Networks on the Omniglot Dataset](https://github.com/cnielly/prototypical-networks-omniglot)：这是在 Pytorch 笔记本上实现的“Prototypical Networks for Few-shot Learning”。

*   以及更多

“少样本学习”能力使 `GPT` 模型能够快速“理解”给它们的指令，即使数据极少。简单来说，像 `GPT-3`、`GPT-4` 等大型语言模型可以通过编程，仅用几个例子作为输入就能完成任务。这一突破为人工智能驱动的应用程序及相关领域开辟了无限的可能性。

## 增强少样本学习

微调的原理是一种通过在比提示中能容纳的示例数量多得多的示例上进行训练来**增强**少样本学习的方法。这种策略可用于在广泛的任务中取得更优的结果：

*   增加所用示例的数量

*   提高结果的精确度

*   扩展可完成任务的范围

一旦模型经过优化和增强，当你提交请求时就不再需要提供示例。

这种方法既经济又能加速请求：你只需要在旨在增强模型时提供示例，之后就可以仅使用提示来操作它，无需示例。请记住，你的提示越长，OpenAI 向你收取的费用就越高。

微调适用于以下模型：

*   `GPT-3.5-Turbo-1106`

*   `GPT-3.5-Turbo-0613`

*   `Babbage-002`

*   `Davinci-002`

*   `GPT-4-0613`

此列表可能会更改。未来，OpenAI 计划引入更多模型并淘汰一些。在这些模型中，`GPT-3.5-Turbo-1106` 是最强大的，OpenAI 建议使用它进行微调。一些模型，如 `GPT-4-0613`，仍处于实验阶段。

## 微调的实际应用

让我们转向更实际的应用和真实世界的例子。

请注意，本节作为介绍；我们接下来的操作将是基础性的。继续阅读以理解总体概念，但在本指南的后面部分，我们将深入探讨一个更复杂的例子。

首先激活你的 Python 开发虚拟环境，然后导出你的 OpenAI API 密钥：

```
workon openaigptforpythondevelopers
export OPENAI_API_KEY="<OPENAI_API_KEY>"
```

如果你在 Windows 上操作，可以使用 `set` 命令代替 `export`。

让我们生成一个 JSONL 文件。这里有一个例子：



```
cat << EOF > src/data.jsonl
{"messages": [{"role": "system", "content": "你是一个智能家居助手"}, {"role": "user", "content": "我什么时候需要启动暖气？"}, {"role": "assistant", "content": "每天早上 7 点。你应该在下午 2 点关闭它"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "车库遥控器在哪里？"}, {"role": "assistant", "content": "在黄色门旁边，钥匙环上"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "香薰机需要每天编程吗？"}, {"role": "assistant", "content": "香薰机已经编程好了，你只需要在电池电量低时给它充电"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "如何重置 WiFi 路由器？"}, {"role": "assistant", "content": "拔掉路由器电源，等待 30 秒，然后重新插上。"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "如何将我的手机连接到智能电视？"}, {"role": "assistant", "content": "进入手机设置，选择'屏幕镜像'，然后从列表中选择智能电视。"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "Wi-Fi 密码是什么？"}, {"role": "assistant", "content": "Wi-Fi 密码是'HomeNetwork123'。"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "如何硬重置智能电视？"}, {"role": "assistant", "content": "按住遥控器上的电源按钮 10 秒钟。"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "如何报警？"}, {"role": "assistant", "content": "在手机上拨打 911。"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "如何更改 wifi 密码？"}, {"role": "assistant", "content": "进入路由器设置，选择'无线'，然后更改密码。"}]}
{"messages": [{"role": "system", "content": "你是一个智能家居助手。"}, {"role": "user", "content": "如何更改电视频道？"}, {"role": "assistant", "content": "按遥控器上的'频道上'或'频道下'按钮。"}]}
EOF
```

> ℹ️ JSONL，也称为换行符分隔的 JSON，是一种方便的存储结构化数据的格式，可以一次处理一条记录。我们的训练数据应采用 JSONL 格式。

提供至少两百个示例进行训练至关重要。此外，将数据集大小加倍会导致模型质量线性提升（基于 OpenAI 的观察）。

我们在此演示中使用一个只有 10 行的小型 JSONL 文件。因此，生成的模型性能可能不是最优的。然而，我们的目标是理解这个过程。请注意，训练文件必须包含至少 10 个示例，因此我们在此练习中使用了最低要求。

让我们首先使用 Python 上传文件：

```python
from api import client
import os, sys

# define the path to the file
file_path = os.path.join(
  os.path.dirname(__file__), 
  'data.jsonl'
)

# upload the file
uploaded = client.files.create(
  file=open(
    file_path,
    "rb"
  ),
  purpose="fine-tune"
)
file_id = uploaded.id
```

接下来，我们将创建微调任务：

```python
model = "gpt-3.5-turbo"
fine_tune_job = client.fine_tuning.jobs.create(
  training_file=file_id,
  model=model,
)

print("Validating files in progress")
while fine_tune_job.status == "validating_files":
  fine_tune_job = client.fine_tuning.jobs.retrieve(
    fine_tune_job.id
  )
  sys.stdout.write("...")
  sys.stdout.flush()  

print("Fine-tuning in progress") 
while fine_tune_job.status == "running" \
  or fine_tune_job.status == "queued":
  fine_tune_job = client.fine_tuning.jobs.retrieve(
    fine_tune_job.id
  )
  sys.stdout.write("...")
  sys.stdout.flush()

print("Fine-tuning complete")
print("The name of the new model is: " \
  + fine_tune_job.fine_tuned_model)
```

当我们组合所有步骤时，完整的代码如下所示：

```python
cat << EOF > src/fine_tuning.py
from api import client
import os, sys

# define the path to the file
file_path = os.path.join(
  os.path.dirname(__file__), 
  'data.jsonl'
)

# upload the file
uploaded = client.files.create(
  file=open(
    file_path,
    "rb"
  ),
  purpose="fine-tune"
)
file_id = uploaded.id

model = "gpt-3.5-turbo"
fine_tune_job = client.fine_tuning.jobs.create(
  training_file=file_id,
  model=model,
)

print("Validating files in progress")
while fine_tune_job.status == "validating_files":
  fine_tune_job = client.fine_tuning.jobs.retrieve(
    fine_tune_job.id
  )
  sys.stdout.write("...")
  sys.stdout.flush()  
  

print("Fine-tuning in progress") 
while fine_tune_job.status == "running" or \
  fine_tune_job.status == "queued":
  fine_tune_job = client.fine_tuning.jobs.retrieve(
    fine_tune_job.id
  )
  sys.stdout.write("...")
  sys.stdout.flush()

print("Fine-tuning complete")
print("The name of the new model is: " + \
  fine_tune_job.fine_tuned_model)
EOF
```

现在，运行 Python 代码：

```bash
python src/fine_tuning.py
```

一旦微调过程完成（这可能需要一些时间），命令行界面将显示你新创建的模型的名称。OpenAI 也会向你发送一封包含相同信息的电子邮件。

![](img/fine_tuning_email.jpg)

微调邮件

接下来，导出你的新模型名称：

```bash
export FINE_TUNED_MODEL="<FINE_TUNED_MODEL>"
```

你现在可以通过创建一个交互式会话来使用你的模型，就像我们在前面章节中所做的那样：

```python
cat << EOF > src/app.py
from api import client
import click

model = "$FINE_TUNED_MODEL"
base_messages = [
    {
        "role": "system",
        "content": 
          "你是一个智能家居助手。"
    }
]

while True:
    messages = base_messages.copy()

    # read the user input
    request = input(
      click.style(
        "Input: (type 'exit' to quit): ", 
        fg="green"
      )
    )
    
    if request.lower() in ["exit", "quit"]:
        break    

    # add the user input to the messages
    messages.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=0,        
    )
    
    # get the response
    content = response.choices[0].message.content.strip()    

    # Print the command in a nice way
    click.echo(
      click.style("Output: ", fg="yellow") + content
      )

    click.echo()
EOF
```

这是一个快速测试，旨在帮助我们理解一切是如何工作的。使用更大的数据集，微调后的模型应该表现得更好。

## 微调最佳实践

### 选择模型

目前，GPT-3 模型是微调最强大的选项。然而，这在未来可能会改变。

### 验证数据集



# 数据准备与验证

官方文档提供了关于[数据准备和最佳实践](https://cookbook.openai.com/examples/chat_finetuning_data_prep)的详细信息。虽然本节内容大量借鉴了该资源，但我们将深入探讨更具体的细节。

请注意，关于微调存在一些过时的文档和教程。虽然它们仍然有效，但可能不代表最佳方法。一个关键区别是，旧版模型的数据集不需要采用对话格式：

**旧版数据集示例**：

```
{"prompt":"When do I have to start the heater?", "completion":"Every day in the morning at 7AM. You should stop it at 2PM"}
{"prompt":"Where is the garage remote control?", "completion":"Next to the yellow door, on the key ring"}
{"prompt":"Is it necessary to program the scent diffuser every day?", "completion":"The scent diffuser is already programmed, you just need to recharge it when its battery is low"}
```

**新数据集格式**：

```
{"messages": [{"role": "system", "content": "You are a smart home assistant"}, {"role": "user", "content": "When do I have to start the heater?"}, {"role": "assistant", "content": "Every day in the morning at 7AM. You should stop it at 2PM"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "Where is the garage remote control?"}, {"role": "assistant", "content": "Next to the yellow door, on the key ring"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "Is it necessary to program the scent diffuser every day?"}, {"role": "assistant", "content": "The scent diffuser is already programmed, you just need to recharge it when its battery is low"}]}
```

后者格式针对对话模型进行了优化，这就是我们使用 `GPT-3.5-Turbo` 进行微调的原因。

另一个区别是，旧版微调模型是通过 CLI 创建的：

```
# This will create a new file ("data_prepared.jsonl")
openai tools fine_tunes.prepare_data -f data.json 
# Create the fine-tuning job
openai api fine_tunes.create -t "data_prepared.jsonl" -m curie
```

这些是旧版和新版微调模型之间的主要区别。我们的目标是帮助您区分在线资源指的是旧版模型还是新版模型。

让我们继续创建加载和验证数据的脚本。

我们将从导入这些库开始：

```python
import json
from collections import defaultdict
import os
```

接下来，我们定义数据文件的路径：

```python
file_path = os.path.join(
  os.path.dirname(__file__), 
  'data.jsonl'
)
```

然后，我们加载数据并验证文件格式：

```python
# validate the dataset file format
with open(file_path, 'r', encoding='utf-8') as f:
  try:
    dataset = [json.loads(line) for line in f]
  except:
    raise ValueError(
      "The dataset must be a valid JSONL file"
    )
```

现在，我们将验证数据集的格式。

第一个要求是数据集必须包含至少 10 个示例。

```python
# validate the dataset size
size = len(dataset)
if size < 10:
    raise ValueError(
      "The dataset must contain at least 10 examples"
    )
```

如果有至少 10 个示例，我们将检查每个条目的格式。数据集中的有效条目应如下所示：

```json
{
  "messages": 
    [
      {
        "role": "system", 
        "content": 
          "You are a smart home assistant."
      }, {
        "role": "user", 
        "content": 
          "Is it necessary to program the "
          "scent diffuser every day?"
      }, {
        "role": "assistant", 
        "content": 
          "The scent diffuser is already "
          "programmed, you just need to "
          "recharge it when its battery is low"
      }
    ]
  }
```

我们将使用 OpenAI 使用的相同函数来执行以下检查：

*   数据类型检查：验证数据集中的每个条目是否为字典（`dict`）。
*   消息列表存在性检查：确保每个条目中存在 `messages` 列表。
*   消息键检查：验证 `messages` 列表中的每条消息是否包含 `role` 和 `content` 键。
*   消息中未识别的键：记录消息是否包含 `role`、`content` 和 `name` 以外的键。
*   角色验证：确认 `role` 是 `system`、`user` 或 `assistant` 之一。
*   内容验证：检查 `content` 是否包含文本数据且为字符串。
*   助手消息存在性验证：验证每次对话是否包含至少一条来自助手的消息。

以下是我们将使用的代码：

```python
# validate the dataset content
format_errors = defaultdict(int)

for line in dataset:
    # Data Type Check: 
    # Verify if each entry is a dictionary
    if not isinstance(line, dict):
        format_errors["data_type"] += 1
        continue
    
    # Presence of Message List: 
    # Check if there is a 'messages' list
    messages = line.get("messages", None)
    if not messages:
        format_errors["missing_messages_list"] += 1
        continue

    for message in messages:
        # Message Keys Check: 
        # Ensure each message has 'role' and 'content' keys
        if "role" not in message or "content" not in message:
            format_errors["message_missing_key"] += 1

        # Valid keys that a message can contain
        valid_keys = (
            "role", 
            "content", 
            "name", 
            "function_call"
        )

        # Unrecognized Keys in Messages: 
        # Check for any keys not in valid_keys
        if any(k not in valid_keys for k in message):
            format_errors["message_unrecognized_key"] += 1

        # Valid roles that a message can have
        valid_roles = (
            "system", 
            "user", 
            "assistant", 
            "function"
        )

        # Role Validation: 
        # Check if 'role' is one of the valid_roles
        if message.get(
          "role", 
          None
        ) not in valid_roles:
            format_errors["unrecognized_role"] += 1

        content = message.get(
          "content", 
          None
        )
        function_call = message.get(
          "function_call", 
          None
        )

        # Content Validation: 
        # Check if 'content' is textual and a string
        # Also, check if 'content' or 'function_call' is present
        if (not content and not function_call) or \
          not isinstance(content, str):
            format_errors["missing_content"] += 1

    # Assistant Message Presence: 
    # Check if there is at least one assistant message
    if not any(
        message.get(
          "role", 
          None
        ) == "assistant"
        for message in messages
    ):
        format_errors["example_missing_assistant_message"] += 1

# Print the errors, if any
if format_errors:
    print("Found errors:")
    for k, v in format_errors.items():
        print(f"{k}: {v}")
    raise ValueError(
          "The dataset contains errors"
        )
```

这段代码深受 [Data Preparation and Analysis for Chat Model Fine-Tuning](https://cookbook.openai.com/examples/chat_finetuning_data_prep) 的启发。

以下是最终代码：



要将验证和训练合并到单个脚本中，你可以使用以下代码：

```python
cat << EOF > src/fine_tuning.py
from api import client
import os, sys, json
from collections import defaultdict


file_path = os.path.join(
  os.path.dirname(__file__), 
  'data.jsonl'
)

# validate the dataset file format
with open(file_path, 'r', encoding='utf-8') as f:
  try:
    dataset = [json.loads(line) for line in f]
  except:
    raise ValueError(
      "The dataset must be a valid JSONL file"
    )    

# validate the dataset size
size = len(dataset)
if size < 10:
    raise ValueError(
      "The dataset must contain at least 10 examples"
    )

# validate the dataset content    
format_errors = defaultdict(int)

for line in dataset:
    # Data Type Check: 
    # Verify if each entry is a dictionary
    if not isinstance(line, dict):
        format_errors["data_type"] += 1
        continue
    
    # Presence of Message List: 
    # Check if there is a 'messages' list
    messages = line.get("messages", None)
    if not messages:
        format_errors["missing_messages_list"] += 1
        continue

    for message in messages:
        # Message Keys Check: 
        # Ensure each message has 'role' and 'content' keys
        if "role" not in message or "content" not in message:
            format_errors["message_missing_key"] += 1

        # Valid keys that a message can contain
        valid_keys = (
            "role", 
            "content", 
            "name", 
            "function_call"
        )

        # Unrecognized Keys in Messages: 
        # Check for any keys not in valid_keys
        if any(k not in valid_keys for k in message):
            format_errors["message_unrecognized_key"] += 1

        # Valid roles that a message can have
        valid_roles = (
            "system", 
            "user", 
            "assistant", 
            "function"
        )

        # Role Validation: 
        # Check if 'role' is one of the valid_roles
        if message.get(
          "role", 
          None
        ) not in valid_roles:
            format_errors["unrecognized_role"] += 1

        content = message.get(
          "content", 
          None
        )
        function_call = message.get(
          "function_call", 
          None
        )

        # Content Validation: 
        # Check if 'content' is textual and a string
        # Also, check if 'content' or 'function_call' 
        # is present
        if (not content and not function_call) or \
          not isinstance(content, str):
            format_errors["missing_content"] += 1

    # Assistant Message Presence: 
    # Check if there is at least one assistant message
    if not any(
        message.get(
          "role", 
          None
        ) == "assistant"
        for message in messages
    ):
        format_errors["example_missing_assistant_message"] += 1

# Print the errors, if any
if format_errors:
    print("Found errors:")
    for k, v in format_errors.items():
        print(f"{k}: {v}")
    raise ValueError(
          "The dataset contains errors"
        )        

# upload the file
uploaded = client.files.create(
  file=open(
    file_path,
    "rb"
  ),
  purpose="fine-tune"
)
file_id = uploaded.id

model = "gpt-3.5-turbo"
fine_tune_job = client.fine_tuning.jobs.create(
  training_file=file_id,
  model=model,
)

print("Validating files in progress")
while fine_tune_job.status == "validating_files":
  fine_tune_job = client.fine_tuning.jobs.retrieve(
    fine_tune_job.id
  )
  sys.stdout.write("...")
  sys.stdout.flush()  
  

print("Fine-tuning in progress") 
while fine_tune_job.status == "running" or \
  fine_tune_job.status == "queued":
  fine_tune_job = client.fine_tuning.jobs.retrieve(
    fine_tune_job.id
  )
  sys.stdout.write("...")
  sys.stdout.flush()

print("Fine-tuning complete")
print("The name of the new model is: " + \
  fine_tune_job.fine_tuned_model)
EOF
```



### 令牌限制

每条消息的最大令牌数取决于您选择的模型。对于 `GPT-3.5-Turbo`，每条消息的最大令牌数是 16,385。对于 `GPT-3.5-Turbo-0613`，每条消息的最大令牌数是 4,096。如果一条消息超过了最大令牌数，它将被截断以适应限制，这可能导致信息丢失。请确保整个数据集不超过最大令牌数。

### 数据集大小

数据集的大小是微调的一个关键因素。至少需要 10 个示例，但 OpenAI 建议使用至少 50 到 100 个示例与 `GPT-3.5-Turbo` 一起使用。通常，您提供的示例越多，结果就越好。

最大文件上传大小为 1 GB。但是，OpenAI 不建议使用如此大量的数据进行微调，因为您不太可能需要这么大的数据量来看到改进。此外，文件越大，上传、处理和训练所需的时间就越长。

### 测试与改进训练（超参数）

训练阶段之后，您可以通过常规聊天会话评估模型的性能。如果结果不符合您的预期，您可以使用不同的超参数重新训练模型。最初，OpenAI 建议在不指定任何超参数的情况下进行微调，让模型根据数据集的大小选择默认值。如果结果仍然不符合您的预期，然后您可以调整 `epochs`、`learning_rate_multiplier` 和 `batch_size`。

### 训练轮次

`epoch` 是指学习算法将处理整个训练数据集的次数。在每个 `epoch` 期间，模型会接触训练数据集中的所有示例一次。这意味着如果您的数据集包含 500 个示例，一个 `epoch` 将涉及模型处理所有 500 个示例。在处理每个示例时，模型会做出预测，并根据其预测与实际数据之间的差异调整其内部学习参数。

在某些情况下，单次遍历数据集（一个 `epoch`）可能无法为模型提供足够的学习。因此，可能需要运行多个 `epoch`。每个 `epoch` 都为模型提供了从数据中学习、改进其预测并进一步减少其损失的机会。

调整 `epoch` 的数量可以帮助改善结果，但过度增加可能导致过拟合。

> ℹ️ 过拟合发生在学习模型在其训练数据上表现异常出色，但无法有效地泛化到未见过的或测试数据时。模型吸收了训练数据中的所有细节和噪声，以至于对模型在新数据上的性能产生了负面影响。

调整 `epoch` 数量（以及任何超参数调整）的过程是迭代的。您应该从少量 `epoch` 开始，逐渐增加，直到达到所需的结果。如果您注意到模型过拟合和/或缺乏多样性，您应该稍微减少 `epoch` 的数量，进行测试，并根据需要重复。

以下是如何调整 `epoch` 数量的示例。在此示例中，我们使用 10 个 `epoch`：

```
client.fine_tuning.jobs.create(
  training_file=file_id,
  model=model, 
  hyperparameters={
    "n_epochs": 10
  }
)
```

#### 学习率乘数

此因子修改训练过程中使用的基础学习率。它决定了模型在优化过程中采取的步骤大小，并控制模型权重在训练过程中的更新程度。

将训练机器学习模型想象成教一个人如何穿越迷宫。学习率类似于该人在探索迷宫时所采取的步幅大小。

在穿越迷宫时，该人可以采取大步或小步。较大的步幅（较高的学习率）意味着更快地覆盖更多地面，但存在错过正确路径的风险。相反，较小的步幅（较低的学习率）意味着谨慎移动：不会错过任何细节，但找到出口需要更长时间。

在微调时调整模型的学习率，类似于调整学习穿越迷宫的人的步幅大小。如果模型似乎没有收敛（即，在训练数据上没有改进其性能），增加 `learning_rate_multiplier` 可能会有所帮助。但是，这应该谨慎进行，以避免与过高学习率相关的风险。

以下是如何调整 `learning_rate_multiplier` 的示例。在此示例中，我们使用 1.5：

```
client.fine_tuning.jobs.create(
  training_file=file_id,
  model=model, 
  hyperparameters={
    "learning_rate_multiplier": 1.5
  }
)
```

> ℹ️ 通常，当机器学习模型的损失函数停止减少时，它就达到了收敛。损失函数衡量模型预测目标变量的准确性。损失越低，模型在给定输入数据时预测目标变量的能力越好。损失函数在训练过程中计算，并更新模型的权重以最小化损失。当损失停止减少时，模型就达到了收敛。

### 批量大小

简单来说，`batch_size` 是模型一次处理的示例数量。可以调整此超参数以增强模型的性能。

将 `batch_size` 视为类似于装载送货卡车。卡车中的每个物品代表一个训练示例，而 `batch_size` 是您一次装载到卡车上的物品数量。正如卡车有有限的容量一样，算法每次迭代处理特定数量的示例。

较大的 `batch_size` 可以减少处理整个数据集所需的总迭代次数，因为每次迭代处理更多的示例。然而，这并不总是导致更快的整体训练时间。较大的批次可能会减慢收敛速度，因为模型更新其权重的频率较低。另一方面，较小的 `batch_size` 导致更频繁的更新，但需要更多的迭代来处理整个数据集，这可能会延长训练时间。

以下是如何更改 `batch_size` 的示例（在此示例中，我们使用 32）：

```
client.fine_tuning.jobs.create(
  training_file=file_id,
  model=model, 
  hyperparameters={
    "batch_size": 32
  }
)
```

### 考虑预估成本

在微调模型之前，考虑与训练、输入使用和输出使用相关的成本非常重要。如果您使用小型数据集进行测试，成本可能可以忽略不计。但是，随着数据集的增长和模型使用频率的增加，成本会累积。让我们看看不同模型和使用类型的成本比较。

**训练成本**：`GPT-3.5-Turbo` 是训练成本最高的模型。相比之下，`Babbage-002` 是训练成本最低的模型，每 1K 令牌的成本为 $0.0004。

> ℹ️ 训练成本与在您特定的数据集上微调模型有关。当您训练（或微调）模型时，您本质上是在更新其参数以更好地适应您的数据和用例。成本根据训练数据集中的令牌数量计算，并按每 1,000 个令牌收费。这是在训练过程中产生的一次性成本。

**输入成本**：`Davinci-002` 是输入成本最高的模型，每 1K 令牌的成本为 $0.0120。`Babbage-002` 是输入成本最低的模型，每 1K 令牌的成本为 $0.0016。

> ℹ️ 输入使用是指在训练后常规使用期间（即，当您向模型发出预测或响应请求时）发送给模型作为输入的令牌的成本。例如，如果您向模型发送提示以生成文本，则提示中的令牌数计为输入使用。



**输出成本**：`Davinci-002` 是输出成本最高的模型，每 1K tokens 花费 $0.0120。`Babbage-002` 是输出成本最低的模型，每 1K tokens 花费 $0.0016。

> ℹ️ 输出成本与模型根据你的输入生成的 tokens 数量相关。换句话说，输出中的每个 tokens 都会计入计费。

下表总结了各项成本：

| 模型 | 训练成本 | 输入使用成本 | 输出使用成本 |
| --- | --- | --- | --- |
| `GPT-3.5-Turbo` | $0.0080 / 1K tokens | $0.0030 / 1K tokens | $0.0060 / 1K tokens |
| `davinci-002` | $0.0060 / 1K tokens | $0.0120 / 1K tokens | $0.0120 / 1K tokens |
| `babbage-002` | $0.0004 / 1K tokens | $0.0016 / 1K tokens | $0.0016 / 1K tokens |

从长远来看，微调的成本与输入和输出使用的经常性成本相比变得微不足道，因为它是一次性支出。因此，使用 `GPT-3.5-Turbo` 进行微调是一个在成本和性能之间取得平衡的、具有成本效益的选择。

### 数据集质量

数据集的质量是微调中的一个关键因素。为了获得最佳结果，你的数据集应与你旨在完成的任务相关。例如，如果你正在为特定领域创建一个聊天机器人，你应该首先明确定义以下要素：

*   领域：确定你的聊天机器人将专攻的具体领域或范围。
*   你想解决的问题：确定你的聊天机器人旨在处理的具体问题或查询。
*   目标受众：定义你的聊天机器人的目标用户。
*   语言：指定你的聊天机器人将支持的语言。
*   语气：决定你的聊天机器人回复应采用的语气。例如，医疗保健聊天机器人可能使用专业、信息丰富的语气，而游戏网站的聊天机器人可能更随意和俏皮。

此外，确保你的数据干净、相关且结构良好非常重要。避免偏见，因为它们可能导致次优结果。

### 结合微调与其他技术

当与其他技术（如提示工程、信息检索和函数调用）结合使用时，微调会变得更加有效。

**提示工程**是设计提示以引导模型生成所需输出的过程。例如，如果你正在开发一个客户服务聊天机器人，与其使用像“回复客户”这样的通用提示，你可以采用更具体的提示，如“作为一名友好且乐于助人的客户服务助理，回复客户关于退货政策的咨询。”

**信息检索**技术涉及将模型与一个从数据库或互联网检索信息的系统集成。例如，在一个法律咨询聊天机器人中，当用户提出一个具体的法律问题时，可以编程让模型在制定回复之前，从现有的数据库或受信任的法律网站获取相关法律信息。一种流行的技术被称为检索增强生成（`RAG`）。

> ℹ️ `RAG` 是一种先进的 AI 语言处理方法，它融合了检索和生成技术。它通过利用外部信息源，增强了 AI 模型生成准确且与上下文相关的回复的能力。该方法包含两个主要阶段：检索和生成。在检索阶段，`RAG` 使用检索机制从庞大的外部知识库中收集相关信息。这些数据可能来自文章、网页或任何结构化或非结构化的文本。检索可以基于关键词匹配、语义搜索或其他复杂方法，为生成过程找到相关信息。然后，生成阶段利用先前检索到的信息来生成回复。

**函数调用**涉及将外部函数集成到模型的回复中。例如，在一个旅行推荐聊天机器人中，当用户请求特定地点的天气信息时，聊天机器人可以调用外部天气 API 获取当前天气数据，并将此信息纳入其回复中。

### 实验与学习

微调是一个持续学习的过程。每一次微调任务都是加深你理解和改进方法的机会。你可能需要调整和尝试不同的超参数、提示、数据集大小，有时甚至数据集本身，以获得更好的结果。

### 使用验证集

微调的目标是使预训练模型适应在特定任务上有效执行。验证集用于确保模型按预期学习。然而，重要的是要注意，验证集应该是数据的一个独立子集，与训练数据分开，而不是训练数据的子集。这个验证集用于评估模型在训练过程中的性能。其主要作用包括调整模型的超参数，并通过提供模型在训练期间未见过的数据上的表现反馈来帮助防止过拟合。

以下是如何使用验证集的方法：

```python
# define the path to the file
validation_file_path = os.path.join(
  os.path.dirname(__file__), 
  'validation_data.jsonl'
)

# upload the validation file
validation_uploaded = client.files.create(
  file=open(
    validation_file_path,
    "rb"
  ),
  purpose="fine-tune"
)

# get the validation file ID
validation_file_id = validation_uploaded.id

# create the fine-tuning job
client.fine_tuning.jobs.create(
  training_file=
  model=model, 
  validation_file=validation_file_id
)
```

### 测试模型

建议将初始数据集分为两部分：训练集和测试集。训练数据集用于训练模型，而测试数据集用于在训练后测试模型。这种方法是评估模型性能和识别任何潜在问题的有效方式。

### 分析结果

在你上传数据集并启动微调任务后，你可以在仪表板中监控任务的进度。任务完成后，你可以在仪表板中查看结果。评估训练的一个指标是损失值。

训练损失是模型拟合训练数据程度的数值度量。较低的损失值通常表示更好的模型性能。要获取此指标和其他信息，你可以使用以下代码。

首先，导出任务 ID：

```bash
export JOB_ID="<JOB_ID>"
```

接下来，创建脚本：

```python
cat << EOF > src/analytics.py
from api import client

# Get the fine-tuning job
job_id = "$JOB_ID"

fine_tune_job = \
  client.fine_tuning.jobs.retrieve(job_id)

status = fine_tune_job.status
if status == "succeeded":

  # print the n_epochs
  print(f"Number of epochs: \
  {fine_tune_job.hyperparameters.n_epochs}")

  # print the learning rate multiplier
  print(f"Learning rate multiplier: \
  {fine_tune_job.hyperparameters.learning_rate_multiplier}")

  # print the batch size
  print(f"Batch size: \
  {fine_tune_job.hyperparameters.batch_size}")

  # print the trained tokens
  print(f"Trained tokens: \
  {fine_tune_job.trained_tokens}")

  # print the training loss
  print("Training loss:")
  events = client.fine_tuning.jobs.list_events(job_id)
  for event in events.data:
      if event.type == 'metrics':
          # Access dictionary values using keys
          step = event.data['step']
          train_loss = event.data['train_loss']
          print(f"Step {step}: training loss={train_loss}")
else:
  print("The job is either still running or failed")
EOF
```

最后，运行代码：

```bash
python src/analytics.py
```



你的输出应类似于以下内容：

```
 1 训练轮数：   10
 2 学习率乘数：   2
 3 批量大小：   1
 4 已训练词元数：   4330
 5 训练损失：
 6 步骤 91：训练损失=0.09158027172088623
 7 步骤 81：训练损失=0.24630801379680634
 8 步骤 71：训练损失=0.33399760723114014
 9 步骤 61：训练损失=0.7304694056510925
10 步骤 51：训练损失=0.8583178520202637
11 步骤 41：训练损失=0.7920037508010864
12 步骤 31：训练损失=1.3004353046417236
13 步骤 21：训练损失=3.5548171997070312
14 步骤 11：训练损失=4.956674575805664
15 步骤 1：训练损失=2.6598880290985107
```

上述输出中显示的训练损失为 `0.09158027172088623`，对应于最终步骤（步骤 91）。你可以在 [platform.openai.com](https://platform.openai.com) 上访问相同的数据。

# 高级微调：心理健康教练

在本章中，我们的目标是深入探讨微调语言模型的过程，最终目标是创建一个复杂精密的心理健康教练聊天机器人。该聊天机器人将具备为用户提供专业支持和指导的能力，涵盖广泛的心理健康主题。这包括但不限于抑郁、焦虑、压力管理以及个人在日常生活中可能面临的许多其他相关问题。

为了实现这一目标，我们将引导你完成一个系统性的分步指南，从如何有效准备此任务所需的数据集开始。这涉及以优化模型性能的方式收集、清理和处理数据。接下来，我们将深入探讨语言模型的实际微调过程，将复杂的概念和方法分解为易于理解的步骤。

在最后部分，我们将探讨在实际应用中使用该模型的实践方面。这包括理解其潜在的局限性、识别在实际场景中可能遇到的挑战，并提供可操作的解决方案来克服这些挑战。

## 示例中使用的数据集

该数据集最初从 [huggingface.co](https://huggingface.co/datasets/Amod/mental_health_counseling_conversations) 下载，是来自两个在线咨询和治疗平台的问答（英文）集合。问题涵盖了广泛的心理健康主题，答案由合格的心理学家提供。该数据集旨在用于微调语言模型，以提高其提供心理健康建议的能力。

该数据集的优势在于它包含了用户与心理健康专业人士之间的真实对话。这使其成为微调语言模型以提供更好心理健康建议的宝贵资源。

所有数据均已由[其作者](https://huggingface.co/Amod)匿名化处理，不包含任何个人身份信息。

一个数据实例包含一个 `Context` 和一个 `Response`：

*   `Context`：包含用户所提问题的字符串。

*   `Response`：包含心理学家提供的相应答案的字符串。

示例：

```
 1 {"Context":"I'm going through some things with my feelings and myself. I barely slee\
 2 p and I do nothing but think about how I'm worthless and how I shouldn't be here.\n \
 3   I've never tried or contemplated ...etc","Response":"If everyone thinks you're wor\
 4 thless, then maybe you need to find new people to hang out with.Seriously, the socia\
 5 l context in which a person lives is a big influence in self-esteem. Otherwise, you \
 6 can go round and round trying to understand why you're not worthless...etc"}
 7 
 8 {"Context":"My husband and I are separated and he doesn't even want to talk to me. H\
 9 e says he doesn't love me anymore, but I would do anything to get him back. Is there\
10  any hope?...etc","Response":"Most important is to take care of your feelings regard\
11 ing that he has left you. From your description...etc"}
12 
13 ..etc
```

你可以从 HuggingFace 下载该数据集。或者，你可以按照以下说明从 "[eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files)" GitHub 仓库下载：

```
1 # 创建文件夹
2 mkdir -p src/data
3 
4 # 下载数据
5 wget https://raw.githubusercontent.com/\
6 eon01/Openai_GPT_for_Python_Developers_Files/\
7 main/datasets/mental_health_counseling_conversations/\
8 data.json \
9 -O src/data/data.json
```

## 准备数据

数据包含多个 JSON 对象，每个对象都有一个 `Context` 和一个 `Response`。然而，根据 OpenAI 的指南，数据应采用 JSONL 格式，每行包含一个 JSON 对象。

每个 JSON 对象应如下所示：

```
 1 {
 2     "messages": 
 3     [ 
 4         {
 5             "role": "system", 
 6             "content": "The system message #1"
 7         }
 8 
 9         ,
10         {
11             "role": "user", 
12             "content": "The user message #1"
13         }
14 
15         ,
16         {
17             "role": "assistant", 
18             "content": "The assistant message #1"
19         }
20     ]
21 }
22 {
23     "messages": 
24     [ 
25         {
26             "role": "system", 
27             "content": "The system message #2"
28         }
29 
30         ,
31         {
32             "role": "user", 
33             "content": "The user message #2"
34         }
35 
36         ,
37         {
38             "role": "assistant", 
39             "content": "The assistant message #2"
40         }
41     ]
42 }
43 ..etc
```

在将数据转换为所需格式之前，我们需要安装必要的包：

```
1 pip install setuptools==69.0.3
2 pip install langdetect==1.0.9
3 pip install unidecode==1.3.8
```

让我们使用以下代码将数据转换为所需格式：




运行上述代码（`python src/prepare_data.py`）后，数据将转换为所需的 JSONL 格式。以下是“data.jsonl”文件中一行 JSON 数据的示例：

```
{"messages": [{"role": "system", "content": "You are MendMind, an AI Mental Health Coach..etc"}, {"role": "user", "content": "I'm going through some things with my feelings and myself. I barely sleep and I do nothing but think about how I'm worthless and how I shouldn't be here.\n ..."}, {"role": "assistant", "content": "If everyone thinks you're worthless, then maybe you need to find new people to hang out with.Seriously, the social context in which a person lives is a big influence in self-esteem..."}]}
```

验证数据，然后使用以下代码（我们在上一章中使用过）启动训练过程：





# 微调与应用

## 微调过程

运行以下代码以启动微调过程：

```
python src/fine_tuning.py
```

微调过程需要一些时间才能完成，因为数据集相对较大。一旦过程完成，你将获得一个新模型。微调应该会花费你一些费用（如果定价与撰写本指南时相同，大约为 27 美元）。

导出新模型的名称：

```
export FINE_TUNED_MODEL="<FINE_TUNED_MODEL>"
```

现在，你可以通过创建一个交互式会话来使用该模型（正如我们在前面章节中看到的）：

```
cat << EOF > src/app.py
from api import client
import click

model = "$FINE_TUNED_MODEL"
system_prompt = "You are MendMind, an AI Mental Health Coach. \
Your purpose is to support the user through their mental \
health journey with empathy, understanding, and insights \
into managing emotional and psychological challenges. \
While you can provide general advice and emotional \
support, you are not equipped to handle personal contact, \
schedule appointments, or share any specific location \
details. Your only role is to help the user with coping \
strategies, provide information on mental health topics, \
and guide them towards professional resources if needed. \
You can engage in a regular conversation with the user, \
but your primary focus is what you can do best: \
supporting the user with confidentiality and care in \
the path to well-being."

base_messages = [
    {
        "role": "system",
        "content": 
            system_prompt        
    },
    {
        "role": "user",
        "content": 
            "Hi there."
    },
    {
        "role": "assistant",
        "content": 
            "My name is MendMind. "
            "I'm an AI Mental Health Coach. "
            "How can I help you today?"
    }
]

while True:
    messages = base_messages.copy()

    # read the user input
    request = input(
      click.style(
        "Input: (type 'exit' to quit): ", 
        fg="green"
      )
    )
    
    if request.lower() in ["exit", "quit"]:
        break    

    # add the user input to the messages
    messages.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=messages,     
        temperature=0.7,
        frequency_penalty=0.5,
        presence_penalty=0.5,              
    )
    
    # get the response
    content = response.choices[0].message.content.strip()    

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ", 
            fg="yellow"
        ) + content
    )

    click.echo()
EOF
```

运行代码以启动交互式会话：

```
python src/app.py
```

## 在实际应用中使用模型及挑战

你可以将模型集成到实际应用中。例如，它可以用于在网页或移动应用程序的聊天机器人中提供心理健康建议，或者在智能家居助手应用中使用。可能性是无限的。

然而，在实际应用中使用模型时，考虑其伦理影响至关重要。例如，确保模型被负责任地使用，不提供有害建议。此外，以尊重用户隐私和机密性的方式使用模型也很重要。




尽管该模型很有用，但它并不完美，可能会提供不准确的建议。从功能角度来看，用户可能会面临挑战，因为模型可能无法处理完整的对话。例如，它可能难以处理需要多轮对话或用户额外信息的对话。这是因为模型被设计为对单个输入提供单个响应。

以下示例说明了模型在处理交互式对话时的局限性：

```
 1 Input: (type 'exit' to quit):  Hello there. What are the symptoms of depression?
 2 Output: Depression can manifest differently in individuals, but some common symptoms\
 3  include:
 4 
 5 1\. Persistent feelings of sadness, emptiness, or hopelessness.
 6 2\. Loss of interest or pleasure in activities once enjoyed.
 7 3\. Changes in appetite or weight (significant increase or decrease).
 8 4\. Insomnia or excessive sleeping.
 9 5\. Fatigue or loss of energy.
10 6\. Feelings of guilt, worthlessness, or helplessness.
11 7\. Difficulty concentrating, making decisions, or remembering things.
12 8\. Restlessness or irritability.
13 9\. Physical symptoms like headaches, stomachaches, or body aches without a clear med\
14 ical cause.
15 10\. ...etc
16 
17 Input: (type 'exit' to quit): Can you tell me more about the first point?
18 Output: Of course! The first point refers to my purpose as an AI Mental Health Coach\
19 . As an AI, I am here to support you through your mental health journey by providing\
20  empathy, understanding, and insights into managing emotional and psychological chal\
21 lenges. I am programmed to offer general advice, coping strategies, and information \
22 on mental health topics. While I can provide emotional support, it's important to re\
23 member that I am not a substitute for professional therapy or counseling. If you're \
24 experiencing severe distress or crisis situations, it's best to seek help from a qua\
25 lified mental health professional.
26 
27 Confidentiality is crucial in our interactions. Rest assured that any information yo\
28 u share with me will be kept confidential and won't be shared with anyone else.
29 
30 Is there anything specific you'd like assistance with or any particular topic you'd \
31 like to discuss further?
```

如你所见，模型无法提供与第一个问题及对话整体上下文相关的第二个问题的响应。这是模型的一个局限性，在实际应用中使用时你应该意识到这一点。

在下一章中，我们将探讨一些解决方案。

# 上下文与记忆：让 AI 更真实

## 问题：没有记忆

`GPT` 是一个生成式文本模型，这意味着它通过预测用户输入之后的内容来生成新文本。该模型在大量文本语料库上进行了训练，包括书籍、文章和网站，并利用这些数据学习了单词和短语之间的模式和关系。

默认情况下，当你与模型发起对话时，它没有记忆。这意味着每个输入都被独立处理，不会携带任何来自先前用户提示的上下文或信息。虽然这对于人类友好的交互来说可能并不理想，但它允许模型生成更多样化且重复性更低的文本。

在某些情况下，携带上下文是有用且必要的。像在特定主题上进行微调这样的技术可以提高输出质量，但它们并不总是高效的，因为对话随时可能切换到不同的主题。

让我们尝试不同的方法。

## 无上下文 = 随机与困惑的混乱

让我们从构建一个简单的聊天机器人开始。最初，我们将发起一个讨论，因为我们的目标是比较模型现在和之后携带上下文时的输出。

```
cat << 'EOF' > src/app.py
from api import client
import click

model = "gpt-3.5-turbo"
system_prompt = "You are helpful assistant."

base_messages = [
    {
        "role": "system",
        "content": system_prompt
    }
]

while True:
    messages = base_messages.copy()

    # read the user input
    request = input(
      click.style(
        "Input: (type 'exit' to quit): ", 
        fg="green"
      )
    )
    
    if request.lower() in ["exit", "quit"]:
        break    

    # add the user input to the messages
    messages.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=messages,                  
    )
    
    # get the response
    content = response.choices[0].message.content.strip()    

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ", 
            fg="yellow"
        ) + content
    )

    click.echo()
EOF
```

运行代码：

```
python src/app.py
```

以下测试表明，默认情况下，我们构建的聊天代理没有任何记忆：

```
 1 Input: (type 'exit' to quit): Hey!
 2 Output: Hello! How can I assist you today?
 3 
 4 Input: (type 'exit' to quit): My cat is black.
 5 Output: That's interesting! Black cats are often associated with mystery and superst\
 6 ition. What else can you share about your cat?
 7 
 8 Input: (type 'exit' to quit): Why?                      
 9 Output: Why what? Can you please provide more context or specify your question?
10 
11 Input: (type 'exit' to quit): I was talking about the cat!
12 Output: Oh, I apologize for the confusion. What would you like to talk about in rega\
13 rd to the cat? Please provide more specific information or ask a question.
14 
15 Input: (type 'exit' to quit): The color!
16 Output: Color is a visual perception that results from the interaction of light with\
17 objects. It is the specific wavelengths of light that are reflected, transmitted, o\
18 r absorbed by an object that determine its color. The human eye has different types \
19 of color receptors called cones, which are sensitive to different ranges of waveleng\
20 ths. This allows us to perceive a broad spectrum of colors.
```

与聊天机器人的常规交互表明，模型不会保留先前提示的记忆。因此，模型可能会误解用户，需要更多上下文，或者提供与讨论无关的随机响应。

## 历史 = 上下文

这个概念很简单。它通过创建一个 `history` 变量来工作，我们在其中存储用户的请求和模型生成的文本。当用户提出新问题时，`history` 会被插入到新问题之前。这确保了提示始终包含到目前为止的讨论历史。

让我们修改之前的代码以包含 `history`：




# 代码示例

```python
cat << 'EOF' > src/app.py
from api import client
import click

model = "gpt-3.5-turbo"
system_prompt = "You are helpful assistant."

history = [
    {
        "role": "system",
        "content": system_prompt
    }
]

while True:    

    # read the user input
    request = input(
      click.style(
        "Input: (type 'exit' to quit): ", 
        fg="green"
      )
    )
    
    if request.lower() in ["exit", "quit"]:
        break    

    # Add the message to the history
    history.append(
        {
            "role": "user",
            "content": f"{request}"
        }
    )

    # send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=history,
    )
    
    # get the response
    content = response.choices[0].message.content.strip() 

    # Debug: print the history
    click.echo(
        click.style(
            "History: ", 
            fg="blue"
        ) + str(history)
    )   

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ", 
            fg="yellow"
        ) + content
    )

    # add the the response to the history
    history.append(
        {
            "role": "assistant",
            "content": f"{content}"
        }
    )

    click.echo()
EOF
```

以下是带有历史记录的相同对话示例：

```
Input: (type 'exit' to quit): Hi there.
History: [{'role': 'system', 'content': 'You are helpful assistant.'}, {'role': 'user', 'content': 'Hi there.'}]
Output: Hello! How can I assist you today?

Input: (type 'exit' to quit): My cat is black!
History: [{'role': 'system', 'content': 'You are helpful assistant.'}, {'role': 'user', 'content': 'Hi there.'}, {'role': 'assistant', 'content': 'Hello! How can I assist you today?'}, {'role': 'user', 'content': 'My cat is black!'}]
Output: That's interesting! Black cats can be quite beautiful. Is there anything specific you'd like to know or discuss about your black cat?

Input: (type 'exit' to quit): Yes.
History: [{'role': 'system', 'content': 'You are helpful assistant.'}, {'role': 'user', 'content': 'Hi there.'}, {'role': 'assistant', 'content': 'Hello! How can I assist you today?'}, {'role': 'user', 'content': 'My cat is black!'}, {'role': 'assistant', 'content': "That's interesting! Black cats can be quite beautiful. Is there anything specific you'd like to know or discuss about your black cat?"}, {'role': 'user', 'content': 'Yes.'}]
Output: Sure, what would you like to know or discuss about your black cat? I'm here to help!
```

当用户提出“为什么？”这个问题时，模型能够理解上下文并提供相关的回答。

## 携带历史记录的问题

在长时间的讨论中，用户提示会变得更长，因为它会一直被添加到历史记录中，直到达到 OpenAI API 允许的最大 token 数量。这取决于你使用的模型，但在所有情况下，都存在一个限制。

这里的第二个问题是成本。你是按 token 计费的，所以你在历史记录中添加的 token 越多，你被收取的费用就越高，因为历史记录包含在提示中并发送给 API。

这个问题的一个解决方案是只存储最近的提示和回答。这正是我们将在下一节中看到的内容。

## 后进先出（LIFO）记忆

我不确定这种方法是否有技术名称，但我称之为“后进先出”，因为其背后的理念很简单：

*   用户总是从一个上下文开始讨论。

*   上下文会演变，讨论也会随之演变。

*   用户很可能会在最近的 2 到 5 个提示中包含上下文。

基于此，我们可以假设一个更好的方法是只存储最近的提示。

以下是其工作原理的简要说明：

*   历史记录存储在一个文件中。

*   当用户输入一个提示时，程序从历史记录中读取最后 N 个提示，并将它们与用户的提示一起发送给 API。

*   然后程序将用户的提示和响应保存到历史记录文件中。

*   历史记录文件会用最新的提示和响应进行更新。

*   程序从历史记录中读取最后 N 个提示，并将它们与用户的提示一起发送给 API，如此循环往复。

让我们来看一下代码：

```python
cat << 'EOF' > src/app.py
from api import client
import click, json

# define the length of the history to consider
n = 2
model = "gpt-3.5-turbo"
system_prompt = "You are helpful assistant."

global_context = [
    {
        "role": "system",
        "content": system_prompt
    }
]

# Define the file path
hitory_file_path = 'context.txt'

# Open the file in 'w' mode 
# and close it immediately
with open(hitory_file_path, 'w') as file:
    pass

def save_history_to_file(history):
    """
    Save the history of interactions 
    to a file.
    """
    with open(hitory_file_path, "w") as f:
        # Use json to store history 
        # as a JSON string        
        f.write(json.dumps(history))

def load_history_from_file():
    """
    Load the history from a file.
    """
    with open(hitory_file_path, "r") as f:
        import json
        try:
            history = json.loads(f.read())
            # Return the last n items
            return history[-n:]
        # In case the file is empty or 
        # corrupted
        except json.JSONDecodeError:
            return []

full_history = []
while True:    
    # read the user input
    request = input(
      click.style(
        "Input: (type 'exit' to quit): ", 
        fg="green"
      )
    )
    
    if request.lower() in ["exit", "quit"]:
        break    

    # Add the message to the history
    history = {
            "role": "user",
            "content": request
    }
    

    # Load the history from the file 
    # and append the new messages
    full_history = load_history_from_file()
    full_history.append(history)
    messages = global_context + full_history
    # Send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=150,
        temperature=0.7,
    )

    # Debug: print the history    
    click.echo(
        click.style("History: ", fg="blue") + \
        str(json.dumps(
            messages, 
            indent=4
            )
        )
    )
    
    # Get the response
    content = response.choices[0].message.content.strip() 

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ", 
            fg="yellow"
        ) + content
    )

    # Add the response to the history
    full_history.append(
        {
            "role": "assistant",
            "content": content
        }
    )

    # Save the history to a file
    save_history_to_file(full_history)
EOF
```

当你运行代码时，你会注意到历史记录会用最新的提示和响应进行更新。然后，历史记录被用来将最近的 N 个提示发送给 API。

```bash
python src/app.py
```

在上面的例子中，历史记录是从一个文件中更新最新的提示和响应。请注意，你可以使用任何数据存储来保存历史记录（数据库、缓存等）。

## 后进先出记忆的问题




我称之为“后进先出记忆”的方法在讨论变得高度复杂、需要用户在不同上下文之间切换时可能会失效。在这种情况下，该方法可能无法提供必要的上下文，因为它只保留最近的提示。这可能导致用户困惑和沮丧，不利于用户友好的交互。

例如，如果`N`等于`x`，其中`x`是一个相对较小的数字，模型将只考虑最近的`x`个提示和响应。这意味着如果讨论超出了`x`个提示的范围，模型将无法提供必要的上下文。相反，如果`N`等于`y`，其中`y`是一个相对较大的数字，模型将考虑大量的提示和响应，这可能会消耗大量资源。

在下一节中，我们将探讨一种更复杂的方法，以解决后进先出记忆的局限性。

## 选择性上下文

本节提出的解决方案将按以下方式工作：

*   将初始提示保存到一个文本文件中。

*   用户输入一个依赖于上下文的提示。

*   程序为文件中的所有交互创建嵌入向量。

*   程序计算用户提示、其上下文与先前交互之间的余弦相似度。

*   程序按余弦相似度对文件进行排序。

*   从文件中读取最佳的`n`个交互，并将其与提示一起发送给用户。

我们在这里使用文本文件是为了简化操作，但如前所述，你可以使用任何数据存储。

我们将使用一个嵌入函数为用户提示和文件中的所有交互创建嵌入向量，以及一个函数来计算用户提示与文件中所有交互之间的余弦相似度。选择发生在从文件加载历史记录的层面。

这是我们作为起点需要使用的代码：

```python
embedding_model = "text-embedding-ada-002"
context_window = 5

def sort_history(history, prompt, context_window):
    """
    Sort the history of interactions based 
    on cosine similarity.
    Returns the top context_window segments.
    """
    sorted_history = []
    for segment in history:        
        content  = segment['content']
        preprocessed_content = preprocess_text(content)
        preprocessed_prompt = preprocess_text(prompt)
        embedding_model = "text-embedding-ada-002"
        embedding_content = get_embedding(
            preprocessed_content, 
            embedding_model
        )
        embedding_prompt = get_embedding(
            preprocessed_prompt, 
            embedding_model
        )
        similarity = cosine_similarity(
            embedding_content, 
            embedding_prompt
        )
        sorted_history.append(
            (segment, similarity)
        )
    sorted_history = sorted(
        sorted_history, 
        key=lambda x: x[1], 
        reverse=True
    )
    sorted_history = [
        x[0] for x in sorted_history
    ]
    return sorted_history[:context_window]
```

此函数根据用户提示与历史记录中各片段之间的余弦相似度对交互历史进行排序。该函数首先使用`cosine_similarity`函数计算用户提示与历史记录中每个片段之间的余弦相似度。然后，它根据与用户提示的相似度对片段进行降序排序，并返回前`context_window`个片段。

`preprocess_text()`和`get_embedding()`函数在本指南的前面部分已经定义。它们如下所示：

```python
# defined in src/api.py
def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text], 
        model=model
    ).data[0].embedding

# defined in src/utils.py
def preprocess_text(text):
    from nltk.corpus import stopwords
    from nltk.stem import PorterStemmer
    from nltk.tokenize import word_tokenize    
    # Tokenize text
    tokens = word_tokenize(text)

    # Convert to lower case
    tokens = [
        word.lower() for word in tokens
    ]

    # Remove punctuation
    words = [
        word for word in tokens if word.isalpha()
    ]

    # Filter out stop words
    stop_words = set(
        stopwords.words('english')
    )
    words = [
        word for word in words if word not in stop_words
    ]

    # Stemming
    stemmer = PorterStemmer()
    stemmed_words = [
        stemmer.stem(word) for word in words
    ]

    return ' '.join(stemmed_words)
```

以下是调用`sort_history`函数的代码：



# 上下文窗口管理示例

## 代码实现

```python
cat << 'EOF' > src/app.py
from api import client, get_embedding
from utils import preprocess_text, cosine_similarity
import click, json

context_window = 2
model = "gpt-3.5-turbo"
system_prompt = "You are helpful assistant."
hitory_file_path = 'context.txt'
full_history = []

global_context = [
    {
        "role": "system",
        "content": system_prompt
    }
]

# Open the file in 'w' mode 
# and close it immediately
with open(hitory_file_path, 'w') as file:
    pass

def save_history_to_file(history):
    """
    Save the history of interactions to a file.
    """
    with open(hitory_file_path, "w") as f:
        f.write(json.dumps(history))

def load_history_from_file():
    """
    Load the history from a file.
    """
    with open(hitory_file_path, "r") as f:
        import json
        try:
            history = json.loads(f.read())            
            return history
        except json.JSONDecodeError:
            return []

def sort_history(history, prompt, context_window):
    """
    Sort the history of interactions based 
    on cosine similarity.
    Returns the top context_window segments.
    """
    sorted_history = []
    for segment in history:        
        content  = segment['content']
        preprocessed_content = preprocess_text(content)
        preprocessed_prompt = preprocess_text(prompt)
        embedding_model = "text-embedding-ada-002"
        embedding_content = get_embedding(
            preprocessed_content, 
            embedding_model
        )
        embedding_prompt = get_embedding(
            preprocessed_prompt, 
            embedding_model
        )
        similarity = cosine_similarity(
            embedding_content, 
            embedding_prompt
        )
        sorted_history.append(
            (segment, similarity)
        )
    sorted_history = sorted(
        sorted_history, 
        key=lambda x: x[1], 
        reverse=True
    )
    sorted_history = [
        x[0] for x in sorted_history
    ]
    return sorted_history[:context_window]

while True:    
    # read the user input
    request = input(
      click.style(
        "Input: (type 'exit' to quit): ", 
        fg="green"
      )
    )
    
    if request.lower() in ["exit", "quit"]:
        break    

    # Add the message to the history
    user_prompt = {
            "role": "user",
            "content": request
    }
    
    # Load the history from the file 
    # and append the new messages
    full_history = load_history_from_file()    
    sorted_history = sort_history(
        full_history, 
        request, 
        context_window
    )
    sorted_history.append(user_prompt)
    messages = global_context + sorted_history
    # Send the messages to the API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=1,
    )

    # Debug: print the history    
    click.echo(
        click.style(
            "History: ", 
            fg="blue"
        ) + str(json.dumps(messages, indent=4))
    )
    
    # Get the response
    content = response.choices[0].message.content.strip() 

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ", 
            fg="yellow"
        ) + content
    )

    # Add the user prompt to the history
    full_history.append(user_prompt)
    # Add the response to the history
    full_history.append(
        {
            "role": "assistant",
            "content": content
        }
    )

    # Save the history to a file
    save_history_to_file(full_history)
EOF
```

## 运行与测试

运行代码后，你会注意到历史记录会随着最新的提示和响应而更新。历史记录随后被用于向 API 发送最近的 N 个提示（N = `context_window`）。

启动程序：

```bash
python src/app.py
```

让我们使用以下提示进行测试：

```
I have a black cat.
I have a white shirt.
What's the color of my cat?
What's the color of my shirt?
```

以下是每次显示选择性上下文传递的结果：

```
Input: (type 'exit' to quit): I have a black cat.
History: [
    {
        "role": "system",
        "content": "You are helpful assistant."
    },
    {
        "role": "user",
        "content": "I have a black cat."
    }
]
Output: That's wonderful! Black cats are often associated with mystery and superstition. They are also believed to bring good luck in many cultures. Do you have any specific questions or concerns related to your black cat? I'm here to help!
Input: (type 'exit' to quit): I have a white shirt.
History: [
    {
        "role": "system",
        "content": "You are helpful assistant."
    },
    {
        "role": "user",
        "content": "I have a black cat."
    },
    {
        "role": "assistant",
        "content": "That's wonderful! Black cats are often associated with mystery and superstition. They are also believed to bring good luck in many cultures. Do you have any specific questions or concerns related to your black cat? I'm here to help!"
    },
    {
        "role": "user",
        "content": "I have a white shirt."
    }
]
Output: Great! A white shirt is a versatile and classic clothing item that can be paired with various bottoms and accessories. It's a fashion staple that can be dressed up or down for different occasions. Do you have any particular concerns or questions about caring for or styling your white shirt? Feel free to ask!
Input: (type 'exit' to quit): what's the color of my cat?
History: [
    {
        "role": "system",
        "content": "You are helpful assistant."
    },
    {
        "role": "user",
        "content": "I have a black cat."
    },
    {
        "role": "user",
        "content": "I have a white shirt."
    },
    {
        "role": "user",
        "content": "what's the color of my cat?"
    }
]
Output: Your cat is black.
Input: (type 'exit' to quit): What's the color of my shirt?
History: [
    {
        "role": "system",
        "content": "You are helpful assistant."
    },
    {
        "role": "user",
        "content": "I have a white shirt."
    },
    {
        "role": "user",
        "content": "what's the color of my cat?"
    },
    {
        "role": "user",
        "content": "What's the color of my shirt?"
    }
]
Output: You mentioned earlier that you have a white shirt. Therefore, the color of your shirt is white.
```

## 改进方向

这段代码选择了与用户提示最相关的上下文，但可能并非对所有用例都进行了优化。在选择要考虑的交互数量和排序历史的算法时，请保持谨慎。潜在的改进领域包括：

*   采用更先进的算法，从上下文中传递整个片段（用户 + 助手提示），而不仅仅是其中一部分。
*   利用向量数据库存储历史并执行排序，而不是使用文件。
*   根据用户的提示和上下文调整要传递的交互数量。




*   从 API 请求多个响应，并根据上下文选择最佳响应。嵌入可用于比较响应与上下文，并选择最佳响应。

*   等等。

# 使用 OpenAI 的向量数据库

## 介绍

在前面的示例中，我们尝试让 AI 更好地理解对话上下文。然而，我们使用了文本文件来存储上下文，这不是最高效的方法。因此，我们将使用数据库来存储上下文，具体来说是向量数据库。

有许多流行的向量数据库，包括 Faiss、Annoy、Milvus、Weaviate 等。在本例中，我们将使用 Weaviate。在开始之前，让我们先了解一下什么是向量数据库。

## 什么是向量数据库？

向量数据库是一种专门设计用于存储、索引和查询向量（表示高维空间中数据的数字数组）的数据库。向量通常来自非结构化数据（如图像、文本或声音）的转换，将其转换为机器学习模型（特别是涉及相似性搜索和最近邻算法的模型）可以处理和分析的数值格式。

向量数据库非常适合一些 AI 应用，例如推荐系统、搜索引擎和自然语言处理，其目标是根据向量表示找到与查询项最相似的项目。

想象一下，你在一个巨大的图书馆里，里面装满了书，但不是传统的体裁或书名，每本书都由天空中独特的星星图案表示。每个图案（或“向量”）代表一本书的精髓——它的主题、风格和内容——被翻译成只有图书馆的神奇望远镜（“向量数据库”）才能理解和解释的星星语言。

将图书馆中的每本书视为现实世界中的一条数据（一个文档、一张图片，甚至一段音频剪辑）。将这些书转换成星星图案，类似于使用 ML 模型（如 GPT 模型）将非结构化数据转换为向量。每个向量都是一个数值表示，它在高维空间中捕捉数据的本质。

这个望远镜很特别——把它想象成向量数据库——它可以快速扫描夜空（搜索数据库），并找到与你感兴趣的图案相似的图案。当你对某个主题感到好奇时，你向望远镜描述它，它会将你的描述转换成一个星星图案。

假设你对关于龙的故事很着迷。你告诉望远镜。它创建一个代表“龙故事”的星星图案，并扫描天空，寻找相似的图案。与你的“龙故事”图案最接近的图案就是与你兴趣最相关的书籍（数据）。这个过程类似于在向量数据库中执行相似性搜索，系统找到与你的查询向量最接近的数据点（向量）。

这个比喻的目的是帮助你可视化从将数据嵌入向量到查询向量数据库的整个概念。

![](img/vectordb-metaphor.png)

由 DALL-E “解释”的比喻

以下是一些应用程序如何使用向量数据库的真实世界示例：

*   **推荐系统**：向量数据库可以将用户偏好和项目特征存储为向量。当用户搜索产品时，系统会找到最相似的项目进行推荐。

*   **语音识别**：当你对语音助手说话时，你的语音会被转换成一个向量。助手会搜索最佳匹配以理解你的命令。

*   **图像搜索**：你上传一张汽车的图片，向量数据库会帮助你找到其他汽车的图像。系统将视觉特征转换为向量，并将其与同一数据库中也表示为向量的其他图像进行比较。

向量数据库在查找与查询向量最相似的向量方面快速且高效。它们使用专门的索引结构来高效地存储和查询高维向量。这些结构，例如 [k-d 树](https://en.wikipedia.org/wiki/K-d_tree)、[HNSW（分层可导航小世界）图](https://www.youtube.com/watch?v=QvKMwLjdK-s) 或基于量化的索引，有助于降低维度并加速最近邻的搜索。

## 示例 1：使用 Weaviate 使我们的模型更具上下文感知能力

在本例中，我们将创建两个 Docker 容器：一个用于 Weaviate，另一个用于我们的 AI 模型。我们将使用 Docker Compose 来管理这些容器。

我们正在构建一个具有单个端点的 API，以与用户的请求（问题）进行交互。API 将问题发送到 Weaviate，并从 Weaviate 检索最相似的上下文。然后，它将上下文发送到 OpenAI API 以获取答案。答案将被发送回用户，并且也会存储在 Weaviate 中以供将来使用。用户可以在浏览器、终端或任何其他客户端（如 Postman）中查看 API 的输出。

首先，使用以下命令安装 Docker：

```
# 下载安装脚本
curl -fsSL https://get.docker.com \
-o get-docker.sh

# 运行安装脚本
sh get-docker.sh
```

你也可以在[此处](https://docs.docker.com/engine/install/)查看适用于你的操作系统的安装说明。

让我们创建一个新的虚拟环境：

```
mkvirtualenv vector_db_example
```

然后，让我们创建文件夹结构：

```
mkdir src/vector_db_example
mkdir src/vector_db_example/app
mkdir src/vector_db_example/weaviate
```

在“app”文件夹中为应用程序创建第一个 Dockerfile：

```
cat << EOF > src/vector_db_example/app/Dockerfile.app
FROM python:3.9-bookworm
WORKDIR /app
COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD [
    "flask", 
    "--app", 
    "app", 
    "run", 
    "--host=0.0.0.0", 
    "--port=5000", 
    "--debug", 
    "--reload"
]
EOF
```

在“weaviate”文件夹中为 Weaviate 创建 Dockerfile：

```
cat << EOF > src/vector_db_example/weaviate/Dockerfile.weaviate
FROM semitechnologies/weaviate:1.23.7
EXPOSE 8080
EXPOSE 50051
CMD [
    "--host", 
    "0.0.0.0", 
    "--port", 
    "8080", 
    "--scheme", 
    "http"
]
EOF
```

这是 Docker Compose 文件：

```
cat << EOF > src/vector_db_example/docker-compose.yml
---
version: '3.9'

services:

  app:
    build:
      context: app
      dockerfile: Dockerfile.app
    env_file:
      - app/.env
    ports:
      - "5000:5000"
    volumes:
      - ./app:/app/

  weaviate:
    build:
      context: weaviate
      dockerfile: Dockerfile.weaviate
    ports:
    - 8080:8080
    - 50051:50051
    env_file:
      - weaviate/.env
EOF
```

我们还需要两个容器的一些环境变量。

首先，导出你的 OpenAI API 密钥：

```
export OPENAI_API_KEY=your-api-key
```

在“app”文件夹中创建一个“.env”文件：

```
cat << EOF > src/vector_db_example/app/.env
OPENAI_API_KEY=$OPENAI_API_KEY
EOF
```

在“weaviate”文件夹中创建一个“.env”文件：

```
cat << EOF > src/vector_db_example/weaviate/.env
OPENAI_APIKEY=$OPENAI_API_KEY
# 设置查询中返回的默认对象数量。
QUERY_DEFAULTS_LIMIT=25
# 允许用户在没有身份验证的情况下与 weaviate 交互
AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
# Weaviate Standalone 应将其数据存储在哪里？
PERSISTENCE_DATA_PATH=/var/lib/weaviate
# 要使用的默认向量化模块
DEFAULT_VECTORIZER_MODULE=text2vec-openai
# 在设置中启用哪些模块？
ENABLE_MODULES=text2vec-openai
# weaviate 实例的主机名
CLUSTER_HOSTNAME=node1
EOF
```




在上述配置中，我们已在 Weaviate 中启用了 `text2vec-openai` 模块。该模块允许 Weaviate 通过 OpenAI API（或 Azure OpenAI）获取向量。

以下是应用程序的 `requirements.txt` 文件：

```
cat << EOF > src/vector_db_example/app/requirements.txt
annotated-types==0.6.0
anyio==4.2.0
Authlib==1.3.0
blinker==1.7.0
certifi==2024.2.2
cffi==1.16.0
charset-normalizer==3.3.2
click==8.1.7
cryptography==42.0.2
distro==1.9.0
exceptiongroup==1.2.0
flask==3.0.2
grpcio==1.60.1
grpcio-health-checking==1.60.1
grpcio-tools==1.60.1
h11==0.14.0
httpcore==1.0.2
httpx==0.26.0
idna==3.6
importlib-metadata==7.0.1
itsdangerous==2.1.2
Jinja2==3.1.3
MarkupSafe==2.1.5
openai==1.11.1
protobuf==4.25.2
pycparser==2.21
pydantic==2.6.1
pydantic-core==2.16.2
requests==2.31.0
sniffio==1.3.0
tqdm==4.66.1
typing-extensions==4.9.0
urllib3==2.2.0
validators==0.22.0
weaviate-client==4.4.2
werkzeug==3.0.1
zipp==3.17.0
EOF
```

我们在 `requirements.txt` 文件中安装了 `weaviate-client`、`openai` 和 `flask`。

> ℹ️ Flask 是一个用 Python 编写的微 Web 框架。它是快速构建 Web 应用程序或 REST API 原型的绝佳选择。

我们将把代码添加到 `app` 文件夹中一个名为 `app.py` 的文件里。

这是项目的文件树：

```
src/vector_db_example/
├── app
│   ├── app.py
│   ├── Dockerfile.app
│   ├── .env
│   └── requirements.txt
└── weaviate
    ├── Dockerfile.weaviate
    └── .env
```

让我们开始构建应用程序的核心部分，即 `app.py` 文件。

当我们的 API 从用户那里收到一个查询时，它会将其存储在一个名为 `question` 的变量中，然后构建一个包含查询内容和查询角色的字典。

```
question = request.args.get("q")

user_prompt = {
        "role": "user",
        "content": question        
    }
```

然后，我们使用一个函数从 Weaviate 获取最相关的上下文。这个函数名为 `weaviate_nearest_interactions`，它将在代码后面定义。

```
context = weaviate_nearest_interactions(
    question, 
    weaviate_certainty,
    weaviate_limit,
)
```

在某些情况下，上下文可能为空或不足以从 OpenAI 获得一个好的答案。这就是为什么我们要将用户与 AI 之间的最新交互包含在上下文中。我们将使用函数 `weaviate_lastest_interactions` 从 Weaviate 获取最新的交互记录。这个函数将在代码后面定义。

```
latest_interactions = weaviate_lastest_interactions(
    interactions_limit
)
```

我们还将合并这两个上下文并移除任何重复项。

```
global_context = latest_interactions["data"] + context["data"]
# Get unique values
global_context = [
    dict(t) for t in {
        tuple(d.items()) for d in global_context
        }
    ]
```

现在，我们将向 OpenAI 发送消息以获取答案。消息将包含系统提示（例如“你是一个友好的 AI”）和全局上下文。

```
response = openai_client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=200,
    temperature=1.2,
)

content = response.choices[0].message.content.strip()
```

用户提示和答案将被存储在 Weaviate 中以供将来使用。我们将使用函数 `weaviate_save_data` 将数据存储在 Weaviate 中。这个函数将在代码后面定义。

```
assistant_prompt = {
    "role": "assistant",
    "content": content
}

data = [
    user_prompt,
    assistant_prompt
]

weaviate_save_data(
    data
)
```

最后，我们将把响应返回给用户。出于调试目的，我们还将返回全局上下文。

```
return {
    "response": assistant_prompt["content"],
    "global_context": global_context,
}
```

这是我们将要在 `app.py` 文件中使用的完整函数：

```
@app.route("/ask", methods=["GET"])
def ask():
    # Get the question from the user
    question = request.args.get("q")

    # Build the user prompt
    user_prompt = {
            "role": "user",
            "content": question        
        }

    # Get the nearest context from Weaviate
    context = weaviate_nearest_interactions(
        question, 
        weaviate_certainty,
        weaviate_limit,
    )

    # Get the latest interactions from Weaviate
    latest_interactions = weaviate_lastest_interactions(
        interactions_limit
    )

    # Merge the two contexts
    # and get unique values
    global_context = latest_interactions["data"] + context["data"]    
    global_context = [
        dict(t) for t in {
            tuple(d.items()) for d in global_context
            }
        ]

    # Build the message to send to OpenAI
    messages = [system_prompt] + global_context + [user_prompt]
    # Send the message to OpenAI
    response = openai_client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=1.2,
    )

    content = response.choices[0].message.content.strip()

    # Save the user prompt and the answer in Weaviate
    assistant_prompt = {
        "role": "assistant",
        "content": content
    }

    data = [
        user_prompt,
        assistant_prompt
    ]

    weaviate_save_data(
        data
    )

    # Return the response to the user
    return {
        "response": assistant_prompt["content"],
        "global_context": global_context,
    }
```

让我们定义在 `ask` 函数中使用的函数。

```
def weaviate_nearest_interactions(query, certainty, limit):
    try:
        # Get the nearest context from Weaviate
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content"                                
            ]
        ).with_near_text({
            "concepts": [query],
            "certainty": certainty
        }).with_limit(
            limit
        ).do()
        
        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(f"Error while searching: {e}")     

def weaviate_lastest_interactions(limit):
    try:
        # Get the latest interactions from Weaviate
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content"                                
            ]
        ).with_limit(
            limit
        ).do()
        
        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(f"Error while searching: {e}") 
```

数据库有一个模式，Weaviate 也不例外。我们需要为数据库定义模式：




## Schema 定义与数据管理

```python
schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": "A class to store chat messages",
            "properties": [
                {
                    "name": "content",
                    "description": "The content of the chat message",
                    "dataType": ["text"],
                },
                {
                    "name": "role",
                    "description": "The role of the message",
                    "dataType": ["string"],
                },
            ],
        }
    ]
}

def weaviate_create_schema():
    try:
        # Create the schema in Weaviate
        weaviate_client.schema.create(schema)
        app.logger.info("Schema successfully created.")
    except Exception as e:
        app.logger.error(f"Failed to create schema: {e}")
```

当用户开始一个会话时，我们应该在 Weaviate 中创建 schema 并删除任何先前的数据。这就是为什么我们将定义函数 `weaviate_delete_data`：

```python
def weaviate_delete_data():
    try:
        weaviate_client.schema.delete_class(
            class_name=weaviate_class_name
        )
        app.logger.info("Data successfully reset.")
    except Exception as e:
        app.logger.error(f"Error while deleting class: {e}")
        return {"error in weaviate_reset": str(e)}, 500
```

`weaviate_class_name` 将被定义为一个全局变量：

```python
weaviate_class_name = "ChatMessage"
```

为类创建一个唯一的名称，例如 `ChatMessage-{session_id}`，可能是一个好主意。

## 完整应用代码

当我们编译所有代码时，最终得到以下 `app.py` 文件（通过复制下面的代码创建文件）：

```bash
cat << EOF > src/vector_db_example/app/app.py
import weaviate, os
from flask import Flask, request
from openai import OpenAI

app = Flask(__name__)

openai_api_key = os.getenv("OPENAI_API_KEY")
system_prompt = "You are a helpful assitant"
system_prompt ={
        "role": "system",
        "content": system_prompt
    }
model = "gpt-3.5-turbo"
weaviate_class_name = "ChatMessage"
weaviate_limit = 10
interactions_limit = 10
weaviate_certainty = 0.5

openai_client = OpenAI(
    api_key=openai_api_key
)

weaviate_client = weaviate.Client(
    url="http://weaviate:8080",
    auth_client_secret={
        "X-OpenAI-Api-Key": openai_api_key
    }
)

schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": 
                "A class to store chat messages",
            "properties": [
                {
                    "name": "content",
                    "description": 
                        "The content of the chat message",
                    "dataType": ["text"],
                },
                {
                    "name": "role",
                    "description": 
                        "The role of the message",
                    "dataType": ["string"],
                },
            ],
        }
    ]
}

def weaviate_create_schema():
    try:
        weaviate_client.schema.create(schema)
        app.logger.info("Schema successfully created.")
    except Exception as e:
        app.logger.error(f"Failed to create schema: {e}")

def weaviate_delete_data():
    try:
        weaviate_client.schema.delete_class(
            class_name=weaviate_class_name
        )
        app.logger.info("Data successfully reset.")
    except Exception as e:
        app.logger.error(f"Error while deleting class: {e}")
        return {"error in weaviate_reset": str(e)}, 500


weaviate_delete_data()
weaviate_create_schema()

def weaviate_nearest_interactions(query, certainty, limit):
    try:
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content"                                
            ]
        ).with_near_text({
            "concepts": [query],
            "certainty": certainty
        }).with_limit(
            limit
        ).do()
        
        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(f"Error while searching: {e}")     

def weaviate_lastest_interactions(limit):
    try:
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content"                                
            ]
        ).with_limit(
            limit
        ).do()
        
        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(f"Error while searching: {e}")                   

def weaviate_save_data(data):    
    weaviate_client.batch.configure(
        batch_size=100
    )
    with weaviate_client.batch as batch:        
        for _, d in enumerate(data):
            properties = {
                "role": d["role"],
                "content": d["content"]                
            }
            batch.add_data_object(
                properties, 
                weaviate_class_name,
            )

@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")

    user_prompt = {
            "role": "user",
            "content": question        
        }

    context = weaviate_nearest_interactions(
        question, 
        weaviate_certainty,
        weaviate_limit,
    )

    latest_interactions = weaviate_lastest_interactions(
        interactions_limit
    )

    global_context = latest_interactions["data"] + context["data"]
    # Get unique values
    global_context = [
        dict(t) for t in {
            tuple(d.items()) for d in global_context
            }
        ]

    messages = [system_prompt] + global_context + [user_prompt]
    
    response = openai_client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=1.2,
    )

    content = response.choices[0].message.content.strip()

    assistant_prompt = {
        "role": "assistant",
        "content": content
    }

    data = [
        user_prompt,
        assistant_prompt
    ]

    weaviate_save_data(
        data
    )

    return {
        "response": assistant_prompt["content"],
        "global_context": global_context,
    }
EOF
```

## 调试函数

如果你想为了调试目的检查数据库的内容，你也可以将以下函数添加到 `app.py` 文件中：

```python
@app.route("/data", methods=["GET"])
def weaviate_get_all_data():
    try:
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content"                                
            ]
        ).do()

        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(f"Error while getting data: {e}")
        return {"error in weaviate_data": str(e)}, 500 
```




现在，我们需要构建 Docker 容器并启动应用程序。我们可以通过运行以下命令来完成：

```
cd src/vector_db_example
docker-compose up --build
```

你可以在浏览器中通过 `http://localhost:5000/ask?q=<your-question>` 访问该 API。

这是一个很好的入门示例：

```
# I have a cat
curl http://127.0.0.1:5000/ask?q=I%20have%20a%20cat
# I have a dog
curl http://127.0.0.1:5000/ask?q=I%20have%20a%20dog
# How many pets do I have?
curl http://127.0.0.1:5000/ask?q=How%20many%20pets%20do%20I%20have%3F
```

最后一个命令的输出将如下所示：

```
{
  "global_context": [
    {
      "content": "I have a dog",
      "role": "user"
    },
    {
      "content": 
        "That's wonderful! Cats make great companions. "
        "Is there anything specific you need help with "
        "regarding your cat?",
      "role": "assistant"
    },
    {
      "content": 
        "That's great! Dogs are wonderful pets too. "
        "Is there anything specific you need help "
        "with regarding your dog?",
      "role": "assistant"
    },
    {
      "content": "I have a cat",
      "role": "user"
    }
  ],
  "response": 
    "Based on your previous message, you mentioned "
    "having a dog. If you have a cat in addition to "
    "a dog, then you would have two pets."
}
```

## 示例 2：在语义搜索中使用 Weaviate 和 OpenAI

在这个示例中，我们将使用 Weaviate 和 OpenAI 来构建一个语义搜索引擎。Weaviate 将存储数据以及表示数据的向量。OpenAI 将用于通过向量执行语义搜索。

我们将使用一个包含来自简单英语维基百科文章的 CSV 数据集。该数据集由 [OpenAI](https://cdn.openai.com/API/examples/data/vector_database_wikipedia_articles_embedded.zip) 托管。或者，你也可以从这个 GitHub 仓库 [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files) 下载该数据集。

CSV 文件包含以下列：

*   “id”：数据条目的唯一标识符。

*   “url”：维基百科页面的 URL。

*   “title”：文章的标题。

*   “text”：文章的内容。

*   “content_vector”：内容的向量表示。

请注意，向量化是使用 OpenAI 的 `text-embedding-ada-002` 模型完成的。

首先，创建一个新的虚拟环境：

```
mkvirtualenv vector_db_semantic_search
```

让我们为这个示例创建一个新文件夹：

```
mkdir src/vector_db_semantic_search
mkdir -p src/vector_db_semantic_search/app/data
mkdir src/vector_db_semantic_search/weaviate
```

下载数据集，解压它，并将文件保存在 `src/vector_db_semantic_search/app/data/data.csv` 下。

或者，我建议下载数据集的一个子集，因为完整数据集相当大。下载、解压并导入 Weaviate 需要一些时间。你可以使用以下命令下载子集：

```
# Download the dataset
curl -L \
https://raw.githubusercontent.com/\
eon01/Openai_GPT_for_Python_Developers_Files/\
main/datasets/\
vector_database_wikipedia_articles_embedded/data.csv \
-o \
src/vector_db_semantic_search/app/data/data.csv
```

先前应用程序中的所有内容（包括 `Dockerfile` 和 `.env` 文件，以及 `docker-compose.yml` 文件和 `requirements.txt`）都将保持不变。唯一会改变的是 `app.py` 文件。

在我们的应用程序中，我们需要创建模式：

```
article_class = {
    "class": weaviate_class_name,
    "description": 
        "An article from the Simple English Wikipedia data set",
    "vectorizer": "text2vec-openai",
    "moduleConfig": {
        # Match how OpenAI created the embeddings 
        # for the `content` (`text`) field
        "text2vec-openai": {
            "model": "ada",
            "modelVersion": "002",
            "type": "text",
            "vectorizeClassName": False
        }
    },
    "properties": [
        {
            "name": "title",
            "description": "The title of the article",
            "dataType": ["text"],
            # Don't vectorize the title
            "moduleConfig": {"text2vec-openai": {"skip": True}}
        },
        {
            "name": "content",
            "description": "The content of the article",
            "dataType": ["text"],
        }
    ]
}
```

然后使用以下函数将数据导入 Weaviate：

```
def weaviate_import_data():
    # Counter to show progress on the console
    counter = 0
    interval = 100
    
    csv_iterator = pd.read_csv(
        'data/data.csv',
        usecols=[
            'id', 
            'url', 
            'title', 
            'text', 
            'content_vector'
        ],
        # number of rows per chunk
        chunksize=100,  
        # limit the number of rows to import
        nrows=100
    )   
    
    # Configure batch
    weaviate_client.batch.configure(
        batch_size=100
    )

    with weaviate_client.batch as batch:
        for chunk in csv_iterator:
            for _, row in chunk.iterrows():

                properties = {
                    "title": row.title,
                    "content": row.text,
                    "url": row.url
                }

                # Convert the vector from CSV 
                # string back to array of floats
                vector = ast.literal_eval(
                    row.content_vector
                )

                # Add the object to the batch, 
                # and set its vector embedding
                batch.add_data_object(
                    properties, 
                    class_name=weaviate_class_name,
                    vector=vector
                )

                # Calculate and display progress
                counter += 1
                if counter % interval == 0:
                    app.logger.debug(f"Imported {counter} articles...")
    app.logger.debug(f"Finished importing {counter} articles.")
```

这是我们 API 的主要路由：

```
@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")

    context = weaviate_semantic_search(
        question, 
    )

    return {
        "response": context
    }
```

当用户向 API 发送查询时，API 会将查询转发给 Weaviate 以检索最相似的文章。然后，它将响应返回给用户。这是通过 `weaviate_semantic_search` 函数实现的。

```
def weaviate_semantic_search(query):
    nearText = {
        "concepts": [query],
    }

    properties = [
        "title", 
        "content",
        "_additional {distance}"
    ]

    limit = 2

    response = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()

    result  = response['data']['Get'][weaviate_class_name]
    return result
```

函数 `weaviate_semantic_search()` 旨在使用指定的查询在 Weaviate 数据库中执行语义搜索。

其核心是利用 Weaviate 的向量搜索能力来查找与输入查询语义相关的条目。通过构建一个 `nearText` 字典，将查询封装在 `concepts` 键下的列表中，它指导 Weaviate 评估数据库条目与提供的查询概念之间的语义接近度。



该函数请求匹配条目的`title`和`content`属性，以及一个标记为`distance`的附加信息。这个`distance`至关重要，因为它量化了每个返回条目在向量空间中与查询的接近程度，距离越低表示相似度越高。

将`limit`设置为 2，将搜索限制为仅返回最相关的两个条目。

在属性列表中包含`_additional {distance}`的选择特别有趣，因为它通过揭示搜索过程中计算的原始距离，提供了对语义搜索过程的洞察。这提供了一个透明的视角，让我们了解为什么某些条目被认为比其他条目更相关。

让我们看看完整的`app.py`文件。将以下代码复制/粘贴到你的终端中以创建`app.py`文件：

```
cat << EOF > src/vector_db_semantic_search/app/app.py
import weaviate, os, ast
from flask import Flask, request
from openai import OpenAI
import pandas as pd

app = Flask(__name__)

openai_api_key = os.getenv("OPENAI_API_KEY")
model = "gpt-3.5-turbo"
weaviate_class_name = "Article"

openai_client = OpenAI(
    api_key=openai_api_key
)

weaviate_client = weaviate.Client(
    url="http://weaviate:8080",
    auth_client_secret={
        "X-OpenAI-Api-Key": openai_api_key
    }
)

article_class = {
    "class": weaviate_class_name,
    "description": 
        "An article from the Simple English Wikipedia data set",
    "vectorizer": "text2vec-openai",
    "moduleConfig": {
        # Match how OpenAI created the embeddings 
        # for the `content` (`text`) field
        "text2vec-openai": {
            "model": "ada",
            "modelVersion": "002",
            "type": "text",
            "vectorizeClassName": False
        }
    },
    "properties": [
        {
            "name": "title",
            "description": "The title of the article",
            "dataType": ["text"],
            # Don't vectorize the title
            "moduleConfig": {"text2vec-openai": {"skip": True}}
        },
        {
            "name": "content",
            "description": "The content of the article",
            "dataType": ["text"],
        }
    ]
}

def weaviate_import_data():
    counter = 0
    interval = 100
    
    csv_iterator = pd.read_csv(
        'data/data.csv',
        usecols=[
            'id', 
            'url', 
            'title', 
            'text', 
            'content_vector'
        ],
        # number of rows per chunk
        chunksize=100,  
        # limit the number of rows to import
        nrows=100
    )   
    
    # Configure batch
    weaviate_client.batch.configure(
        batch_size=100
    )

    with weaviate_client.batch as batch:
        for chunk in csv_iterator:
            for _, row in chunk.iterrows():

                properties = {
                    "title": row.title,
                    "content": row.text,
                    "url": row.url
                }

                # Convert the vector from CSV 
                # string back to array of floats
                vector = ast.literal_eval(
                    row.content_vector
                )

                # Add the object to the batch, 
                # and set its vector embedding
                batch.add_data_object(
                    properties, 
                    class_name=weaviate_class_name,
                    vector=vector
                )

                # Calculate and display progress
                counter += 1
                if counter % interval == 0:
                    app.logger.debug(f"Imported {counter} articles...")
    app.logger.debug(f"Finished importing {counter} articles.")

def weaviate_semantic_search(query):
    nearText = {
        "concepts": [query],
    }

    properties = [
        "title", 
        "content",
        "_additional {distance}"
    ]

    limit = 2

    response = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()

    result  = response['data']['Get'][weaviate_class_name]
    return result
    
weaviate_client.schema.delete_all()
weaviate_import_data()

@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")

    context = weaviate_semantic_search(
        question, 
    )

    return {
        "response": context
    }
EOF
```

现在，让我们构建 Docker 容器并启动应用程序：

```
cd src/vector_db_semantic_search
docker-compose up --build
```

你可以在浏览器中通过 `http://localhost:5000/ask?q=<your-question>` 访问 API。以下是一些入门示例：

```
# search query: politics
curl http://0.0.0.0:5000/ask?q=politics
# search query: science
curl http://0.0.0.0:5000/ask?q=science
# search query: cats
curl http://0.0.0.0:5000/ask?q=cats
```

上述每个命令都将根据搜索查询返回数据集中最相关的文章。例如，当你搜索“cats”时，API 将返回与“pets”、“animals”、“zoology”等主题相关的最相关文章。

## 示例 3：使用 Weaviate 和 OpenAI 进行生成式搜索

生成式搜索是一种根据用户查询生成新内容的搜索类型。

当我们在搜索引擎中搜索一个术语时，我们通常会收到与查询相关的结果列表。然而，在某些情况下，我们可能希望根据查询生成新内容。例如，如果我们搜索“how to make a cake”，我们可能希望收到一个蛋糕食谱，而不是包含“how to make a cake”这个术语的网站列表。

同样的原理也适用于我们的示例。例如，当我们搜索“cat”这个词时，我们可以根据查询“cat”和返回的上下文生成一篇关于猫的新文章。Weaviate 将根据查询返回最相关的文章，并向 OpenAI 发送一条消息，根据上下文生成一篇新文章。

我们将保持相同的 Dockerfile 和应用程序 `.env` 文件，以及 `docker-compose.yml` 文件和 `requirements.txt` 文件。在这个示例中，有两件事会发生变化：

*   Weaviate 容器的 `.env` 文件。

*   `app.py` 文件。

让我们首先为 Weaviate 容器创建 `.env` 文件：

```
cat << EOF > src/vector_db_generative_search/weaviate/.env
OPENAI_APIKEY=$OPENAI_API_KEY
QUERY_DEFAULTS_LIMIT=25
AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
PERSISTENCE_DATA_PATH=/var/lib/weaviate
DEFAULT_VECTORIZER_MODULE=text2vec-openai
ENABLE_MODULES=text2vec-openai,generative-openai
CLUSTER_HOSTNAME=node1
EOF
```

正如你所观察到的，我们已经在 `ENABLE_MODULES` 变量中添加了 `generative-openai`。此操作在 Weaviate 中启用了生成模块。

`app.py` 文件与之前的示例不会有太大不同。我们只需添加一个新的调用，根据 Weaviate 返回的上下文和提示生成新内容。

例如，如果我们希望 OpenAI 以莎士比亚的风格重写一篇返回的文章，我们可以使用以下代码：



```
prompt = """以莎士比亚的风格重写：
{content}
"""

def weaviate_semantic_search(query, prompt):
    nearText = {
        "concepts": [query],
    }

    properties = [
        "title", 
        "content",
        "_additional {distance}"
    ]

    limit = 1

    response = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_generate(
        single_prompt=prompt
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()

    result  = response['data']['Get'][weaviate_class_name]
    return result
```

提示词可以是你想要的任何内容。例如，要将内容翻译成威尔士语，你可以使用以下提示词：

```
prompt = """翻译成威尔士语：
{content}
"""
```

如你所见，提示词中包含一个内容占位符（`{content}`）。你可以向提示词添加任何其他文本或占位符（如 `{title}` 或 `{url}`），只要它们存在于 Weaviate 返回的上下文中即可。

让我们查看整个 `app.py` 文件。创建必要的文件夹和文件（或从前面的示例中复制/粘贴）：

```
mkdir -p src/vector_db_generative_search/app
..etc
```

将以下代码复制/粘贴到你的终端以创建 `app.py` 文件：

```
cat << 'EOT' > src/vector_db_generative_search/app/app.py
import weaviate, os, ast
from flask import Flask, request
from openai import OpenAI
import pandas as pd

app = Flask(__name__)

openai_api_key = os.getenv("OPENAI_API_KEY")
model = "gpt-3.5-turbo"
weaviate_class_name = "Article"

openai_client = OpenAI(
    api_key=openai_api_key
)

weaviate_client = weaviate.Client(
    url="http://weaviate:8080",
    auth_client_secret={
        "X-OpenAI-Api-Key": openai_api_key
    }
)

article_class = {
    "class": weaviate_class_name,
    "description": 
        "来自简单英语维基百科数据集的文章",
    "vectorizer": "text2vec-openai",
    "moduleConfig": {
        # 匹配 OpenAI 为 `content` (`text`) 字段创建嵌入的方式
        "text2vec-openai": {
            "model": "ada",
            "modelVersion": "002",
            "type": "text",
            "vectorizeClassName": False
        }
    },
    "properties": [
        {
            "name": "title",
            "description": "文章标题",
            "dataType": ["text"],
            # 不对标题进行向量化
            "moduleConfig": {"text2vec-openai": {"skip": True}}
        },
        {
            "name": "content",
            "description": "文章内容",
            "dataType": ["text"],
        }
    ]
}

def weaviate_import_data():
    counter = 0
    interval = 100
    
    csv_iterator = pd.read_csv(
        'data/data.csv',
        usecols=[
            'id', 
            'url', 
            'title', 
            'text', 
            'content_vector'
        ],
        # 每个块的行数
        chunksize=100,  
        # 限制要导入的行数
        nrows=100
    )   
    
    # 配置批处理
    weaviate_client.batch.configure(
        batch_size=100
    )

    with weaviate_client.batch as batch:
        for chunk in csv_iterator:
            for _, row in chunk.iterrows():

                properties = {
                    "title": row.title,
                    "content": row.text,
                    "url": row.url
                }

                # 将向量从 CSV 字符串转换回浮点数数组
                vector = ast.literal_eval(
                    row.content_vector
                )

                # 将对象添加到批处理中，并设置其向量嵌入
                batch.add_data_object(
                    properties, 
                    class_name=weaviate_class_name,
                    vector=vector
                )

                # 计算并显示进度
                counter += 1
                if counter % interval == 0:
                    app.logger.debug(f"已导入 {counter} 篇文章...")
    app.logger.debug(f"导入完成，共 {counter} 篇文章。")

def weaviate_semantic_search(query, prompt):
    nearText = {
        "concepts": [query],
    }

    properties = [
        "title", 
        "content",
        "_additional {distance}"
    ]

    limit = 1

    response = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_generate(
        single_prompt=prompt
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()

    result  = response['data']['Get'][weaviate_class_name]
    return result
    
weaviate_client.schema.delete_all()
weaviate_import_data()

@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")
    prompt = """以莎士比亚的风格重写：
    {content}
    """

    context = weaviate_semantic_search(
        question, 
        prompt
    )

    return {
        "response": context
    }
EOT
```

现在，你可以构建 Docker 容器并启动应用程序：

```
cd src/vector_db_generative_search
docker-compose up --build
```

你可以在浏览器中通过 `http://localhost:5000/ask?q=<your-question>` 访问 API。以下是一些示例供你开始：

```
# 搜索查询：政治
curl http://0.0.0.0:5000/ask?q=politics
# 搜索查询：科学
curl http://0.0.0.0:5000/ask?q=science
# 搜索查询：猫
curl http://0.0.0.0:5000/ask?q=cats
```

在上述每个命令中，API 将根据搜索查询返回以莎士比亚风格重写的文章。

我们在 `weaviate_semantic_search` 函数中使用了 `limit=1`，只返回一篇文章。你可以更改限制以返回更多文章，并根据上下文生成更多内容。在这种情况下，你将从 OpenAI 获得多个响应。

在某些情况下，我们需要从 OpenAI 获得单个响应，但包含多个输入（在我们的例子中是文章）。例如，你可能希望从多篇文章中提取最重要的信息，并根据提取的信息生成一篇新文章。在这种情况下，你可以使用 `with_generate` 函数中的 `grouped_task` 参数：

```
    response = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_generate(
        grouped_task=prompt
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()
```

让我们看一个例子，我们要求 OpenAI 从 Weaviate 返回的一系列文章中提取讨论的主题列表。我们将使用以下提示词：

```
prompt = """提取这些文章中讨论的主题列表：
{content}
"""
```

这是新的代码：



# 使用 Whisper 进行语音识别与翻译

## 什么是 Whisper？

Whisper 是一个 ASR 系统（自动语音识别），也是一个通用语音识别模型，由 OpenAI 在从网络收集的 68 万小时多语言、多任务监督数据上训练而成。

OpenAI 报告称，使用大规模、多样化的数据集增强了模型对口音、背景噪音和技术术语的鲁棒性。此外，它还支持多种语言的转录，以及将这些语言翻译成英语。

以下是支持的语言：

南非荷兰语、阿拉伯语、亚美尼亚语、阿塞拜疆语、白俄罗斯语、波斯尼亚语、保加利亚语、加泰罗尼亚语、中文、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、加利西亚语、德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、日语、卡纳达语、哈萨克语、韩语、拉脱维亚语、立陶宛语、马其顿语、马来语、马拉地语、毛利语、尼泊尔语、挪威语、波斯语、波兰语、葡萄牙语、罗马尼亚语、俄语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、他加禄语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语、越南语和威尔士语。

该模型及其推理代码已由 OpenAI 开源，可在 GitHub 上找到。

共有五种模型尺寸，其中四种有仅限英语的版本。每种模型在速度和准确性之间提供了权衡。模型名称及其大致内存需求和相对速度如下所列。

| 尺寸 | 参数量 | 仅限英语模型 | 多语言模型 | 所需显存 | 相对速度 |
| --- | --- | --- | --- | --- | --- |
| tiny | 39 M | tiny.en | tiny | ~1 GB | ~32x |
| base | 74 M | base.en | base | ~1 GB | ~16x |
| small | 244 M | small.en | small | ~2 GB | ~6x |
| medium | 769 M | medium.en | medium | ~5 GB | ~2x |

## 生成式搜索示例

当搜索“animal”这个词时，API 将返回关于动物的文章中讨论的主题列表。

示例：

```json
{
  "response": [
    {
      "_additional": {
        "distance": 0.17569739,
        "generate": {
          "error": null,
          "groupedResult": "The list of topics discussed in these articles are:\n\n1. Animals (zoology, palaeontology, cellular respiration, metabolism, cell membranes)\n2. Plants (multicellular eukaryotic organisms)\n3. Grouping animals..."
        }
      },
      "content": "Animals (or Metazoa) are living creatures with many cells...",
      "title": "Animal"
    },
    {
      "_additional": {
        "distance": 0.21414834,
        "generate": null
      },
      "content": "A browser is a name given to any animal, usually a herbivorous mammal ..",
      "title": "Browser"
    },
    {
      "_additional": {
        "distance": 0.22182149,
        "generate": null
      },
      "content": "Being is also a present tense part of to be..",
      "title": "Being"
    }
  ]
}
```

生成式搜索对于构建上下文感知应用非常有用。这里有一个练习给你：使用生成式搜索重建之前讨论的聊天机器人示例。从一个空的 Weaviate 集合（类）开始，并将聊天消息存储在 Weaviate 中。

使用生成式搜索根据上下文生成新的聊天消息。使用分组任务，并从类似这样的提示开始，测试它，查看结果，再次测试，如此反复，直到达到预期结果：

```python
prompt = """You are a helpful assistant. You are having a discussion with a user. This is the context of the discussion:
{content}
"""
```

## 应用代码

```bash
cat << 'EOT' > src/vector_db_generative_search/app/app.py
import weaviate, os, ast
from flask import Flask, request
from openai import OpenAI
import pandas as pd

app = Flask(__name__)

openai_api_key = os.getenv("OPENAI_API_KEY")
model = "gpt-3.5-turbo"
weaviate_class_name = "Article"

openai_client = OpenAI(
    api_key=openai_api_key
)

weaviate_client = weaviate.Client(
    url="http://weaviate:8080",
    auth_client_secret={
        "X-OpenAI-Api-Key": openai_api_key
    }
)

article_class = {
    "class": weaviate_class_name,
    "description": 
        "An article from the Simple English Wikipedia data set",
    "vectorizer": "text2vec-openai",
    "moduleConfig": {
        # Match how OpenAI created the embeddings 
        # for the `content` (`text`) field
        "text2vec-openai": {
            "model": "ada",
            "modelVersion": "002",
            "type": "text",
            "vectorizeClassName": False
        }
    },
    "properties": [
        {
            "name": "title",
            "description": "The title of the article",
            "dataType": ["text"],
            # Don't vectorize the title
            "moduleConfig": {"text2vec-openai": {"skip": True}}
        },
        {
            "name": "content",
            "description": "The content of the article",
            "dataType": ["text"],
        }
    ]
}

def weaviate_import_data():
    counter = 0
    interval = 100
    
    csv_iterator = pd.read_csv(
        'data/data.csv',
        usecols=[
            'id', 
            'url', 
            'title', 
            'text', 
            'content_vector'
        ],
        # number of rows per chunk
        chunksize=100,  
        # limit the number of rows to import
        nrows=100
    )   
    
    # Configure batch
    weaviate_client.batch.configure(
        batch_size=100
    )

    with weaviate_client.batch as batch:
        for chunk in csv_iterator:
            for _, row in chunk.iterrows():

                properties = {
                    "title": row.title,
                    "content": row.text,
                    "url": row.url
                }

                # Convert the vector from CSV 
                # string back to array of floats
                vector = ast.literal_eval(
                    row.content_vector
                )

                # Add the object to the batch, 
                # and set its vector embedding
                batch.add_data_object(
                    properties, 
                    class_name=weaviate_class_name,
                    vector=vector
                )

                # Calculate and display progress
                counter += 1
                if counter % interval == 0:
                    app.logger.debug(f"Imported {counter} articles...")
    app.logger.debug(f"Finished importing {counter} articles.")

def weaviate_semantic_search(query, prompt):
    nearText = {
        "concepts": [query],
    }

    properties = [
        "title", 
        "content",
        "_additional {distance}"
    ]

    limit = 3

    response = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_generate(
        grouped_task=prompt
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()

    result  = response['data']['Get'][weaviate_class_name]
    return result
    
weaviate_client.schema.delete_all()
weaviate_import_data()

@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")
    prompt = """Extract the list of topics discussed in these articles:
    {content}
    """

    context = weaviate_semantic_search(
        question, 
        prompt
    )

    return {
        "response": context
    }
EOT
```



| large | 1550 M | N/A | large | ~10 GB | 1x |

Whisper 的性能因语言、模型大小、音频质量和模型版本的不同而有很大差异。

下图基于词错误率（WER）和字符错误率（CER，以斜体突出显示），对 `large-v3` 和 `large-v2` 模型在不同语言上的性能进行了比较分析。此评估使用 [Common Voice 15](https://commonvoice.mozilla.org/en/datasets) 和 [Fleurs](https://huggingface.co/datasets/google/fleurs) 数据集的数据进行。

![](img/whisper_comparative.png)

`large-v3` 和 `large-v2` 模型在不同语言上的性能比较分析

## 如何开始？

你需要安装 Python ≥ 3.8。激活你的开发环境：

```
mkvirtualenv -p python3.9 whisper-learning
```

然后，使用以下命令安装 Whisper：

```
pip install -U openai-whisper==20231117
```

你还需要在系统上安装 `ffmpeg`：

在 Ubuntu 或 Debian 上：

```
apt update
apt install ffmpeg
```

在 Arch Linux 上：

```
pacman -S ffmpeg
```

在 MacOS 上使用 Homebrew：

```
brew install ffmpeg
```

在 Windows 上使用 Chocolatey：

```
choco install ffmpeg
```

在 Windows 上使用 Scoop：

```
scoop install ffmpeg
```

安装 `setuptools-rust`：

```
pip install setuptools-rust==1.8.1
```

让我们下载一个包含演讲的音频文件进行测试。你可以在 [Wikipedia](https://commons.wikimedia.org/wiki/Category:Audio_files_of_speeches) 上找到许多文件。

```
# 创建一个文件夹
mkdir -p src/whisper/audio
# 下载音频文件
wget \
https://upload.wikimedia.org/\
wikipedia/commons/7/75/\
Winston_Churchill_-_Be_Ye_Men_of_Valour.ogg \
-O src/whisper/audio/Winston_Church.ogg
```

然后使用 `base` 模型执行 `whisper` 命令。该模型会将演讲转录为文本。

```
whisper \
src/whisper/audio/Winston_Church.ogg \
--model base
```

你可以选择另一个模型。模型越好，所需的 CPU 和磁盘空间就越多。

例如：

```
# 使用 medium 模型
whisper \
src/whisper/audio/Winston_Church.ogg \
--model medium

# 使用 large 模型
whisper \
src/whisper/audio/Winston_Church.ogg \
--model large
```

在所有情况下，你都应该能看到演讲的文本：

```
[00:00.000 --> 00:07.680]  I speak to you for the first time as Prime Minister [..]
[00:08.320 --> 00:14.880]  of our empire, of our allies, and above all of the [..]
[00:16.640 --> 00:20.240]  A tremendous battle is raging in France and flanders [..]
[00:21.920 --> 00:27.920]  The Germans by a remarkable combination of air bombing [.\
.]
[.....]
[.....]
[.....]
[03:16.400 --> 03:22.000]  of the specialized and mechanized forces of the enemy [..]
[03:22.640 --> 03:26.560]  and we know that very heavy losses have been inflicted [.\
.]
[.....]
[.....]
```

## 转录与翻译

该模型还可以翻译语音。音频被转录为文本，然后翻译成英语。

例如，让我们考虑这段俄语演讲：

```
wget \
https://upload.wikimedia.org/\
wikipedia/commons/1/1a/\
Lenin_-_What_Is_Soviet_Power.ogg \
-O src/whisper/audio/Lenin.ogg
```

然后执行：

```
whisper \
src/whisper/audio/Lenin.ogg \
--language Russian \
--task translate
```

你应该能够逐行查看翻译。

```
[00:00.000 --> 00:02.000]  What is Soviet power?
[00:02.000 --> 00:06.000]  What is the essence of this new power,
[00:06.000 --> 00:11.000]  which cannot be understood in most countries?
[00:11.000 --> 00:15.000]  The essence of it is attracting workers.
[00:15.000 --> 00:19.000]  In each country, more and more people stand up
[00:19.000 --> 00:22.000]  to the Prime Minister of the State,
[00:22.000 --> 00:25.000]  such as other rich or capitalists,
[00:25.000 --> 00:29.000]  and now for the first time control the state.
```

你可以调整一些参数来增强转录和翻译效果。例如，我们可以增加采样时的温度和候选数量，以获得不同的结果。

这是一个例子：

```
whisper \
src/whisper/audio/Lenin.ogg \
--language Russian \
--task translate \
--best_of 20
```

让我们检查一下输出。注意这次翻译与第一次翻译之间的差异。

```
[00:00.000 --> 00:06.200]  what Soviet power is, what is the integrity of these new \
authorities,
[00:06.280 --> 00:11.140]  which cannot, or do not, successfully resolve in a govern\
ment?
[00:11.540 --> 00:15.540]  The integrity of it attracts its workers,
[00:15.660 --> 00:19.260]  the Garze country is getting more and more,
[00:19.320 --> 00:25.580]  with the greater state control than other rich or capital\
ists.
[00:25.680 --> 00:29.020]  This is the first time the ..
```

默认情况下，温度设置为 0。候选数量仅在温度不为 0 时起作用，默认值为 5。

使用以下命令查看 CLI 的其他选项：

```
whisper -h
```

请注意，可以使用命令行界面（CLI）（如我们之前所做的）、Python SDK 或 REST API 来使用 Whisper。

## 在 Python 中使用 Whisper SDK

让我们在 Python 脚本中使用 Whisper。

```
cat << EOF > src/whisper/whisper_test.py
import whisper

# 根据需要调整模型大小
# （例如 "tiny"、"small"、"medium"、"large"）
model_name = "base"  

try:
    # 加载模型
    model = whisper.load_model(model_name)
except Exception as e:
    print(f"Error loading model '{model_name}': {e}")
    exit(1)

audio_file_path = "src/whisper/audio/Winston_Church.ogg"

try:
    # 转录音频
    result = model.transcribe(audio_file_path)
    print(f'The text in video:')
    print(result['text'])
except Exception as e:
    print(f"Error transcribing file '{audio_file_path}': {e}")
EOF
```

然后执行脚本：

```
python src/whisper/whisper_test.py
```

你应该能看到演讲的文本。

要翻译相同的文本，你可以使用以下脚本：

```
cat << EOF > src/whisper/whisper_translate.py
import whisper

# 根据需要调整模型大小
# （例如 "tiny"、"small"、"medium"、"large"）
model_name = "medium"  

try:
    # 加载模型
    model = whisper.load_model(model_name)
except Exception as e:
    print(f"Error loading model '{model_name}': {e}")
    exit(1)

audio_file_path = "src/whisper/audio/Winston_Church.ogg"

try:
    # 将音频转录为阿拉伯语
    result = model.transcribe(
        audio_file_path, 
        language="ar"
    )
    print("Arabic:")
    print(result)    
    # 将音频转录为中文
    result = model.transcribe(
        audio_file_path, 
        language="zh"
    )
    print("Chinese:")
    print(result)
    # ..等等
except Exception as e:
    print(f"Error transcribing audio '{audio_file_path}': {e}")
EOF
```

然后执行脚本：

```
python src/whisper/whisper_translate.py
```

你应该能看到演讲文本被翻译成不同的语言。

## 使用 OpenAI 语音转文本 API

OpenAI 也提供了 Whisper 的 REST API。你可以使用两个端点：

*   一个用于转录：你可以用它将音频文件转录成多种语言的文本。

*   一个用于翻译：你可以用它将音频文件翻译并转录成英语。

OpenAI 将上传大小限制为 25MB，但这在未来可能会改变。你的音频文件应为以下格式之一：mp3、mp4、mpeg、mpga、m4a、wav 或 webm。

## 转录 API

首先，激活你安装了 `openai` SDK 的虚拟环境：



# 面向 Python 开发者的 OpenAI GPT：Whisper API

## 转录 API

我们在前面的章节中已经创建了`src/api.py`文件。我们将使用它来与 API 进行身份验证。以下是该文件的内容：

```python
import os
from openai import OpenAI

with open("src/.env") as env:
    for line in env:
        key, value = line.strip().split("=")
        os.environ[key] = value

client = OpenAI(
    api_key=os.environ['API_KEY'], 
    organization=os.environ['ORG_ID']
)
```

`.env`文件应包含以下内容：

```
API_KEY=sk-...
ORG_ID=org-...
```

以下是使用转录 API 的示例：

```python
cat << EOF > src/transcribe.py
# Authenticate
from api import client
import os

# Define the audio file path
audio_file_path = os.path.abspath(
    "src/whisper/audio/Lenin.ogg"
)
# Define the model
model = "whisper-1"

# Open the audio file in binary mode
with open(audio_file_path, 'rb') as audio_file:
    # Transcribe the audio
    transcript = client.audio.transcriptions.create(
        model=model,
        file=audio_file
    )

print(transcript.text)
EOF
```

然后执行脚本：

```bash
python src/transcribe.py
```

你应该能够查看到语音的文本内容。

由于文件大小限制为 25MB，你可能需要将音频文件分成更小的部分并分别进行转录。建议不要在句子中间切割音频文件，因为这可能会影响转录的质量。

## 翻译 API

翻译 API 的使用方式与转录 API 类似。以下是使用示例：

```python
cat << EOF > src/translate.py
# Authenticate
from api import client
import os

# Define the audio file path
audio_file_path = os.path.abspath(
    "src/whisper/audio/Lenin.ogg"
)
# Define the model
model = "whisper-1"

# Open the audio file in binary mode
with open(audio_file_path, 'rb') as audio_file:
    # Transcribe the audio
    transcript = client.audio.translations.create(
        model=model,
        file=audio_file
    )

print(transcript.text)
EOF
```

然后执行脚本：

```bash
python src/translate.py
```

你应该会看到语音文本从俄语翻译成了英语。

## 提高 Whisper 转录质量

使用 Whisper 的一个挑战是它可能并不总是能准确地转录音频。

这在音频质量较差时尤其明显。它也可能在处理不常见的单词、技术术语和专业词汇时遇到困难。

接下来，我们将探讨一些提高转录准确性的技巧。

### 清理音频

提高转录准确性的首要步骤是清理音频。这包括去除任何可能干扰语音的背景噪音、回声和其他声音。

你可以使用像 Audacity 这样的工具来清理音频。Audacity 是一款免费、开源、跨平台的音频软件，允许你录制和编辑音频文件。其他选择包括[noisereduce](https://github.com/timsainb/noisereduce)、[librosa](https://github.com/librosa/librosa)、[PyDub](https://github.com/jiaaro/pydub)、[audiomentations](https://github.com/iver56/audiomentations)等。

### 使用提示参数

一个可以提高转录准确性的有用功能是提供提示的能力。为了使用 Whisper 提高不常见单词或首字母缩略词的转录准确性，你可以使用`prompt`参数传递一个包含专业术语正确拼写的字典。这种方法通过提供上下文或提示，帮助 Whisper 识别并准确转录困难或不常见的单词。

Whisper 只会处理提示的前 244 个令牌。特定术语或首字母缩略词（例如，产品 SKU、技术术语）的列表必须相对较短，以适应此限制。

让我们看看如何使用`prompt`参数的示例。下载这段来自《黑客帝国》电影的音频引语：

```bash
# Create a folder
mkdir -p src/whisper/audio

# Download the audio file
wget \
https://github.com/\
eon01/Openai_GPT_for_Python_Developers_Files/\
raw/main/audio/cypher.mp3 \
-O src/whisper/audio/cypher.mp3
```

音频文件的内容是：

```
We need an exit. You're not far from Cypher. Cypher?
```

虽然正确的转录应该是“Cypher”，但 Whisper 可能会将其转录为“Cipher”。

```
We need an exit. You're not far from Cipher. Cipher?
```

为了解决这个问题，你可以使用`prompt`参数提供正确拼写的提示。

然后，执行以下脚本：

```python
cat << EOF > src/transcribe_with_prompt.py
# Authenticate
from api import client
import os

# Define the audio file path
audio_file_path = os.path.abspath(
    "src/whisper/audio/cypher.mp3"
)
# Define the model
model = "whisper-1"

# Define the prompt
prompt = "Cypher"
# Open the audio file in binary mode
with open(audio_file_path, 'rb') as audio_file:
    # Transcribe the audio
    transcript = client.audio.transcriptions.create(
        model=model,
        file=audio_file,
        prompt=prompt
    )

print(transcript.text)
EOF
```

这应该会返回正确的转录：

```
We need an exit. You're not far from Cypher. Cypher?
```

当移除提示时，转录将是：

```
We need an exit. You're not far from Cipher. Cipher?
```

需要注意的是，Whisper 与基础 GPT 模型一样，并非针对指令遵循进行训练。你不能使用提示来要求它执行特定操作，例如“转录这个音频文件并向一个 5 岁的孩子解释其内容”。你只能用它来为转录提供提示。

### 后处理转录文本

提高转录准确性的另一种方法是使用更高级的补全模型对文本进行后处理。你可以使用像 GPT-3 或 GPT-4 这样的模型来纠正转录。

以下是使用 GPT-3 纠正转录的示例：

```python
cat << EOF > src/post_process.py
# Authenticate
from api import client
import os

# Define the audio file path
audio_file_path = os.path.abspath(
    "src/whisper/audio/cypher.mp3"
)
# Define the model
model = "whisper-1"

# Open the audio file in binary mode
with open(audio_file_path, 'rb') as audio_file:
    # Transcribe the audio
    transcript = client.audio.transcriptions.create(
        model=model,
        file=audio_file
    )

# Post-process the text using GPT-3
system_prompt = """You are a movie specialist. 
Your role is to correct the transcription of 
the audio file. For example, the word "Cipher" 
should be "Cypher"."""
# Define the model
model = "gpt-3.5-turbo"

# Post-process the text
response = client.chat.completions.create(
    model=model,
    messages=[
        {
            "role": "system",
            "content": system_prompt
        },
        {
            "role": "user",
            "content": transcript.text
        }
    ]
)

print(response.choices[0].message.content)
EOF
```

然后执行脚本：

```bash
python src/post_process.py
```

上述代码是针对我们的音频文件和上下文编写的。你可能需要调整系统提示和用户消息以适应你的用例。

## 使用 OpenAI TTS 模型进行文本转语音

OpenAI 的文本转语音（TTS）模型，即 TTS-1 和 TTS-1-HD，旨在将书面文本转换为听起来自然的语音音频。

TTS-1 模型专门针对实时文本转语音应用进行了优化，在性能和速度之间取得了平衡。这使其成为需要即时语音反馈的交互式用例的理想选择。



另一方面，`TTS-1-HD`变体专注于提供更高质量的音频输出。它适用于对清晰度、丰富度和整体音频保真度要求极高的场景。该模型变体尤其适用于内容创作、有声读物以及任何语音合成质量对用户体验有重大影响的应用。

两个模型都利用了 OpenAI 先进的神经网络架构。它们在多样化的人类语音数据集上进行训练，能够生成听起来自然、高度接近人类语音模式（细微差别、语调、情感等）的音频。

让我们首先创建一个文本文件，用于编写要转换为语音的文本。然后，我们将使用 OpenAI API 将文本转换为语音。

在`src/data/tts`目录中创建一个名为`speech.txt`的新文件，并写入以下文本：

```
# 创建目录
mkdir -p src/data/tts
# 创建文本文件
cat << EOF > src/data/tts/speech.txt
Hello, Neo - Welcome to the Matrix.
EOF
```

让我们看一个如何使用 OpenAI API 将文本转换为语音的示例。

```
# 认证
from api import client
import os

# 定义文本文件的路径
text_file_path = os.path.abspath(
    "src/data/tts/speech.txt"
)
# 定义音频文件的路径
audio_file_path = os.path.abspath(
    "src/data/tts/speech.mp3"
)

# 从文件中读取文本
with open(text_file_path, 'r') as file:
    text = file.read()

# 定义语音模型和角色
voice_model = "tts-1"
voice_character = "alloy"

# 将文本转换为语音
response = client.audio.speech.create(
    model=voice_model,
    voice=voice_character,
    input=text
)

# 将音频保存到文件
response.stream_to_file(audio_file_path)
print(f"音频已保存到 {audio_file_path}")
```

要测试另一个模型变体`TTS-1-HD`，您只需在上面的代码中将`voice_model`变量更改为`TTS-1-HD`即可。

TTS 模型还支持以下语音角色：`alloy`、`echo`、`fable`、`onyx`、`nova`和`shimmer`。

您也可以通过更改上面代码中的`voice_character`变量来聆听不同语音角色之间的差异。

```
# 认证
from api import client
import os

# 定义文本文件的路径
text_file_path = os.path.abspath(
    "src/data/tts/speech.txt"
)

# 从文件中读取文本
with open(text_file_path, 'r') as file:
    text = file.read()

# 定义语音模型和角色
voice_model = "tts-1"
voice_characters = [
    "alloy",
    "echo",
    "fable",
    "onyx",
    "nova",
    "shimmer"
]

for voice_character in voice_characters:
    # 定义音频文件的路径
    audio_file_path = os.path.abspath(
        "src/data/tts/speech_" + voice_character + ".mp3"
    )
    # 将文本转换为语音
    response = client.audio.speech.create(
        model=voice_model,
        voice=voice_character,
        input=text
    )

    # 将音频保存到文件
    response.stream_to_file(audio_file_path)
    print(f"音频已保存到 {audio_file_path}")
```

TTS 模型支持以下语言：南非荷兰语、阿拉伯语、亚美尼亚语、阿塞拜疆语、白俄罗斯语、波斯尼亚语、保加利亚语、加泰罗尼亚语、中文、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、加利西亚语、德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、日语、卡纳达语、哈萨克语、韩语、拉脱维亚语、立陶宛语、马其顿语、马来语、马拉地语、毛利语、尼泊尔语、挪威语、波斯语、波兰语、葡萄牙语、罗马尼亚语、俄罗斯语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、他加禄语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语、越南语和威尔士语。

根据 OpenAI 的规定，您拥有生成音频的版权，并可将其用于任何目的。但是，您必须告知最终用户该音频是由 AI 生成的，而非真人。

## 使用 OpenAI、Weaviate 和 AI 化身的自主 AI 对 AI 讨论

## 生成音频文件

本章是对前面章节的回顾，我们学习了以下主题：

*   OpenAI 的 GPT 模型。

*   OpenAI 的 TTS 模型。

*   使用 OpenAI API 将上下文和知识集成到向量数据库中。

这里的目标是使用 OpenAI 的模型和 Weaviate 构建一个自主的 AI 对 AI 讨论系统。我们在前面章节中使用的代码片段将保持不变，除了 API（Flask `app.py`文件）。

以下是项目的文件树结构：

```
.
├── app
│   ├── app.py
│   ├── Dockerfile.app
│   ├── .env
│   ├── requirements.txt
│   └── static
├── docker-compose.yaml
└── weaviate
    ├── Dockerfile.weaviate
    └── .env
```

Weaviate 的`.env`文件应启用`text2vec-openai`和`generative-openai`模块：

```
OPENAI_APIKEY=$OPENAI_APIKEY
QUERY_DEFAULTS_LIMIT=25
AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
PERSISTENCE_DATA_PATH=/var/lib/weaviate
DEFAULT_VECTORIZER_MODULE=text2vec-openai
ENABLE_MODULES=text2vec-openai,generative-openai
CLUSTER_HOSTNAME=node1
```

在`app.py`文件中，我们将首先定义一些变量来存储 API 密钥和其他配置：

```
import weaviate, os
from flask import Flask, session, request
from openai import OpenAI

app = Flask(__name__)
# 将密钥设置为一些随机字节。
# 请务必保密！
app.secret_key = 'CHANGE_THIS_SECRET_KEY'
# OpenAI API 密钥
openai_api_key = os.getenv("OPENAI_API_KEY")
# 用于嵌入的 OpenAI 模型
embedding_model = "text-embedding-3-small"
# Weaviate 中的类名
weaviate_class_name = "Chat"
# 用于跟踪对话长度的计数器
counter = 0
# 对话长度
conversation_length = 3
# 定义对话的主要主题
topic = "Joe Biden"
# 用户对助手的初始消息
initial_prompt = f"让我们讨论一下这个主题 {topic}。"
# 用户和助手的 TTS 语音
user_voice = "alloy"
assistant_voice = "echo"

openai_client = OpenAI(
    api_key=openai_api_key
)

weaviate_client = weaviate.Client(
    url="http://weaviate:8080",
    auth_client_secret={
        "X-OpenAI-Api-Key": openai_api_key
    }
)
```

由于两个 OpenAI 模型实例之间的对话应由用户发起，我们将第一个提示（包括主要主题）定义为用户对助手的初始消息。`user_voice`和`assistant_voice`变量用于定义用户和助手的 TTS 语音。

对话应在一定轮次后结束。我们定义了`conversation_length`变量来控制对话的长度。`counter`变量用于跟踪对话的长度。

接下来，我们将定义 Weaviate 类的模式：



```
schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": "聊天消息",
            "vectorizer": "text2vec-openai",
            "moduleConfig": {
                # 匹配 OpenAI 为 `content` (`text`) 字段创建嵌入向量的方式
                "text2vec-openai": {
                    "model": embedding_model,
                    "type": "text",
                    "vectorizeClassName": False,
                    "VectorizePropertyName": False
                },
                "generative-openai": {
                    "model": "gpt-4",                    
                    "temperatureProperty": 1.2,
                    "maxTokensProperty": 100,
                    "frequencyPenaltyProperty": 2.0,
                    "presencePenaltyProperty": 2.0,
                }                
            },            
            "properties": [

                {
                    "name": "role",
                    "description": "角色",
                    "dataType": ["string"],
                    # 不对角色进行向量化
                    "moduleConfig": {
                        "text2vec-openai": {
                            "skip": True
                        }
                    }
                },                
                {
                    "name": "content",
                    "description": "内容",
                    "dataType": ["text"],
                    "moduleConfig": {
                        "text2vec-openai": {
                            "skip": False,                            
                        }
                    },                    
                },
                {
                    "name": "index",
                    "dataType": ["int"],
                    "description": "索引",
                    "moduleConfig": {
                        "text2vec-openai": {
                            "skip": True
                        }
                    }
                }
            ],
        }
    ]
}
```

在上面的模式中，我们定义了`text2vec-openai`和`generative-openai`模块。`text2vec-openai`模块用于向量化`content`字段，而`generative-openai`模块用于生成响应。我们将消息的角色（“user”或“assistant”）存储在`role`字段中，消息的内容存储在`content`字段中，消息的索引（计数器）存储在`index`字段中。

OpenAI GPT 负责生成用户和助手的响应。

最终用户不会看到消息来自“user”或“assistant”，因为我们将定义两个与用户和助手完全不同的角色。我们还将为用户和助手定义两种不同的个性。所有内容都在提示中定义。

当助手响应初始提示时，我们将响应和上下文（由 Weaviate 生成）都包含在发送给用户的提示中。同一消息的音频文件保存在“static”目录中。消息也存储在 Weaviate 中。用户收到包含助手消息和 Weaviate 上下文的提示。然后用户用消息响应。此过程重复进行，直到对话结束。

以下是主路由的代码：



### 路由与核心逻辑

```python
@app.route("/chat", methods=["GET"])
def assistant_to_user():
    global counter    
    role = request.args.get("role")
    user_session_key = "user_answer" 
    assistant_session_key = "assistant_answer"

    if role == "user":
        # Get the previous message from the 2nd character      
        previous_message = session.get(
            assistant_session_key,
            initial_prompt
        )     
        # Define the personality of the 1st character
        personality ="""You are Max, a cheerful humorist, 
        a master of light-hearted puns and dad jokes with 
        a witty twist. Think of Max as a sunny friend who 
        finds joy in every situation 
        and shares it through family-friendly humor. 
        Your goal is to uplift and entertain, 
        making everyone feel welcomed with a kind-hearted 
        laugh.        
        """
        # Define the voice of the 1st character
        voice = user_voice
        # Define the session key of the 1st character
        my_session_key = user_session_key
        # Define the role of the 1st character
        interlocutor_role = "assistant"
        
    elif role == "assistant":
        # Get the previous message from the 1st character
        previous_message = session.get(
            user_session_key,
            initial_prompt
        )
        # Define the personality of the 2nd character
        personality ="""You are Zoe. 
        You offer a quirky and edgy sense of humor, 
        blending clever quips with a dash of sarcasm. 
        You are the adventurous spirit who loves 
        wordplay and the absurd, often surprising you 
        with a clever twist. Your goal is to entertain 
        and engage, making everyone feel included with 
        a clever, unexpected laugh.
        """
        # Define the voice of the 2nd character
        voice = assistant_voice
        # Define the session key of the 2nd character
        my_session_key = assistant_session_key
        # Define the role of the 2nd character
        interlocutor_role = "user"
    else:
        # Return an error if the role is invalid
        # Role can only be "user" or "assistant"
        return {
            "error": "Invalid role"
        }, 400     

    # Define a shared prompt for both characters
    base_prompt = """
    You are in the middle of an ongoing conversation.
    No need to say "hi" or "hello". 
    Then, ask a question or share something interesting.
    Don't be boring.         
    Stick as much as possible to the topic.
    Topic can change but not too abruptly.
    When it changes, it should be a smooth transition 
    and always related to the main topic:""" +  topic \
    + """

    Following text describes the current context:

    {content}
    

    This is the last message from the user: 
    
    """ + previous_message + """
    
    If the counnter is greater than"""  + \
    str(conversation_length)  + """.
    Both you and the user should end the conversation.
    The counter is now: """ + str(counter)

    # Add the personality to the prompt
    prompt = personality + "\n" + base_prompt

    # Save previous_message from the interlocutor 
    # to Weaviate before generating the response
    if counter == 0:
        # Initial data including the initial prompt
        interlocutor_data = {
            "role": "user",
            "content": initial_prompt,
            "index": counter,
        }
    else:
        # Subsequent data
        interlocutor_data = {
            "role": interlocutor_role,
            "content": previous_message,
            "index": counter
        }

    # Save to weaviate function
    weaviate_save_data(
        interlocutor_data["role"], 
        interlocutor_data["content"], 
        interlocutor_data["index"]
    )
    counter += 1  

    try:        
        full_result = generate_response(
            prompt, 
            previous_message
        )        
        result_text = full_result['data']['Get']\
                 [weaviate_class_name][0]\
                 ['_additional']['generate']\
                 ['groupedResult']
        response_code = 200
    except Exception as e:
        app.logger.error(
            f"An error occurred while getting data: {e}"
        )
        full_result = "Error"
        result_text = "Can you please repeat?"        
        response_code = 500
                        
    # save result_text to the session
    session[my_session_key] = result_text

    # text to speech using TTS models
    destination = os.path.join(
        "static/", 
        str(counter) + ".mp3"
    )
    text_to_speech(
        result_text, 
        voice,
        destination
    )
    

    return {
        "result_text": result_text,
        "result_audio": destination,
        "full_result": full_result,
        "interlocutor_data": interlocutor_data,     

    }, response_code
```

### 辅助函数定义

接下来，我们需要定义代码中使用的函数，即`weaviate_save_data`、`generate_response`和`text_to_speech`。

```python
def weaviate_save_data(
        role, 
        content, 
        index
    ):
    properties = {
        "role": role,
        "content": content,
        "index": index
    }
    weaviate_client.batch.configure(
        batch_size=10
    )
    with weaviate_client.batch as batch:
        batch.add_data_object(
            properties, 
            class_name=weaviate_class_name,
        )

def generate_response(
        prompt, 
        previous_message
    ):
    nearText = {
        "concepts": [previous_message],
    }

    properties = [
        "role",
        "content",
        "index",
        "_additional {distance}"
    ]

    limit = 5

    generative = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_generate(
        grouped_task=prompt
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()

    return generative

def text_to_speech(
        text, 
        voice, 
        destination, 
        model="tts-1"
    ):
    response = openai_client.audio.speech.create(
        model=model,
        voice=voice,
        input=text
    )

    response.stream_to_file(destination)
```

### 初始化路由

我们还需要定义一个路由来创建模式并删除任何现有的会话和数据：

```python
@app.route("/init", methods=["GET"])
def init():
    global counter
    # clear the session
    session.clear()
    weaviate_delete_data()
    weaviate_create_schema()

    destination = os.path.join(
        "static/" 
        + str(counter) + ".mp3"
    )
    text_to_speech(
        initial_prompt,
        user_voice,
        destination
    )                 
    return {
        "status": "initialized"
    }, 200
```

此函数调用了另外两个函数：`weaviate_delete_data`和`weaviate_create_schema`。



```
def weaviate_create_schema():
    try:
        # Create the schema
        weaviate_client.schema.create(schema)
        app.logger.debug(
            "Schema successfully created."
        )
    except Exception as e:
        app.logger.error(
            f"Failed to create schema: {e}"
        )

def weaviate_delete_data():
    try:
        # Delete the data
        weaviate_client.schema.delete_class(
            class_name=weaviate_class_name
        )
        app.logger.debug("Data successfully reset.")
    except Exception as e:
        app.logger.error(
            f"An error occurred while deleting class: {e}"
        )
        return {
            "error in weaviate_reset": str(e)
        }, 500
```

当我们组合所有代码时，就得到了以下的`app.py`文件：



```
cat << 'EOT' > src/vector_db_generative_search/app/app.py
import weaviate, os
from flask import Flask, session, request
from openai import OpenAI

app = Flask(__name__)
# 将密钥设置为一些随机字节。
# 请务必保密！
app.secret_key = 'CHANGE_THIS_SECRET_KEY'
# OpenAI API 密钥
openai_api_key = os.getenv("OPENAI_API_KEY")
# 用于嵌入的 OpenAI 模型
embedding_model = "text-embedding-3-small"
# Weaviate 中的类名
weaviate_class_name = "Chat"
# 用于跟踪对话长度的计数器
counter = 0
# 对话的长度
conversation_length = 3
# 定义对话的主要话题
topic = "Joe Biden"
# 用户对助手的初始消息
initial_prompt = f"Let's talk about this topic {topic}."
# 用户和助手的 TTS 语音
user_voice = "alloy"
assistant_voice = "echo"

openai_client = OpenAI(
    api_key=openai_api_key
)

weaviate_client = weaviate.Client(
    url="http://weaviate:8080",
    auth_client_secret={
        "X-OpenAI-Api-Key": openai_api_key
    }
)

schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": "聊天消息",
            "vectorizer": "text2vec-openai",
            "moduleConfig": {
                # 匹配 OpenAI 为 `content` (`text`) 字段创建嵌入的方式
                "text2vec-openai": {
                    "model": embedding_model,
                    "type": "text",
                    "vectorizeClassName": False,
                    "VectorizePropertyName": False
                },
                "generative-openai": {
                    "model": "gpt-4",                    
                    "temperatureProperty": 1.2,
                    "maxTokensProperty": 100,
                    "frequencyPenaltyProperty": 2.0,
                    "presencePenaltyProperty": 2.0,
                }                
            },            
            "properties": [

                {
                    "name": "role",
                    "description": "角色",
                    "dataType": ["string"],
                    # 不对角色进行向量化
                    "moduleConfig": {
                        "text2vec-openai": {
                            "skip": True
                        }
                    }
                },                
                {
                    "name": "content",
                    "description": "内容",
                    "dataType": ["text"],
                    "moduleConfig": {
                        "text2vec-openai": {
                            "skip": False,                            
                        }
                    },                    
                },
                {
                    "name": "index",
                    "dataType": ["int"],
                    "description": "索引",
                    "moduleConfig": {
                        "text2vec-openai": {
                            "skip": True
                        }
                    }
                }
            ],
        }
    ]
}

def weaviate_create_schema():
    try:
        # 创建模式
        weaviate_client.schema.create(schema)
        app.logger.debug(
            "模式创建成功。"
        )
    except Exception as e:
        app.logger.error(
            f"创建模式失败: {e}"
        )

def weaviate_delete_data():
    try:
        # 删除数据
        weaviate_client.schema.delete_class(
            class_name=weaviate_class_name
        )
        app.logger.debug("数据重置成功。")
    except Exception as e:
        app.logger.error(
            f"删除类时发生错误: {e}"
        )
        return {
            "weaviate_reset 错误": str(e)
        }, 500
    
def weaviate_save_data(
        role, 
        content, 
        index
    ):
    properties = {
        "role": role,
        "content": content,
        "index": index
    }
    weaviate_client.batch.configure(
        batch_size=10
    )
    with weaviate_client.batch as batch:
        batch.add_data_object(
            properties, 
            class_name=weaviate_class_name,
        )

def generate_response(
        prompt, 
        previous_message
    ):
    nearText = {
        "concepts": [previous_message],
    }

    properties = [
        "role",
        "content",
        "index",
        "_additional {distance}"
    ]

    limit = 5

    generative = weaviate_client.query.get(
        class_name=weaviate_class_name,
        properties=properties,
    ).with_generate(
        grouped_task=prompt
    ).with_near_text(
        nearText
    ).with_limit(
        limit
    ).do()

    return generative

def text_to_speech(
        text, 
        voice, 
        destination, 
        model="tts-1"
    ):
    response = openai_client.audio.speech.create(
        model=model,
        voice=voice,
        input=text
    )

    response.stream_to_file(destination)

@app.route("/init", methods=["GET"])
def init():
    global counter
    # 清除会话
    session.clear()
    weaviate_delete_data()
    weaviate_create_schema()

    destination = os.path.join(
        "static/" 
        + str(counter) + ".mp3"
    )
    text_to_speech(
        initial_prompt,
        user_voice,
        destination
    )                 
    return {
        "status": "initialized"
    }, 200

@app.route("/chat", methods=["GET"])
def assistant_to_user():
    global counter    
    role = request.args.get("role")
    user_session_key = "user_answer" 
    assistant_session_key = "assistant_answer"

  

    if role == "user":
        # 从第二个角色获取上一条消息
        previous_message = session.get(
            assistant_session_key,
            initial_prompt
        )     
        # 定义第一个角色的个性
        personality ="""你是 Max，一个开朗的幽默大师，
        擅长轻松的双关语和带有巧妙转折的“老爸笑话”。
        把 Max 想象成一个阳光的朋友，
        他能在每种情况下找到乐趣，
        并通过适合全家人的幽默分享出来。
        你的目标是鼓舞人心并带来娱乐，
        让每个人都感受到善意的笑声和欢迎。        
        """
        # 定义第一个角色的声音
        voice = user_voice
        # 定义第一个角色的会话键
        my_session_key = user_session_key
        # 定义第一个角色的角色
        interlocutor_role = "assistant"
        
    elif role == "assistant":
        # 从第一个角色获取上一条消息
        previous_message = session.get(
            user_session_key,
            initial_prompt
        )
        # 定义第二个角色的个性
        personality ="""你是 Zoe。
        你提供一种古怪而前卫的幽默感，
        将巧妙的俏皮话与一丝讽刺相结合。
        你是一个热爱文字游戏和荒诞事物的冒险精神，
        经常用巧妙的转折让你感到惊讶。
        你的目标是娱乐和吸引人，
        让每个人都通过聪明、意想不到的笑声感受到包容。
        """
        # 定义第二个角色的声音
        voice = assistant_voice
        # 定义第二个角色的会话键
        my_session_key = assistant_session_key
        # 定义第二个角色的角色
        interlocutor_role = "user"
    else:
        # 如果角色无效则返回错误
        # 角色只能是 "user" 或 "assistant"
        return {
            "error": "无效的角色"
        }, 400     

    # 为两个角色定义共享的提示
    base_prompt = """
    你正在进行一场持续的对话。
    不需要说“嗨”或“你好”。
    然后，问一个问题或分享一些有趣的事情。
    不要无聊。         
    尽可能紧扣话题。
    话题可以改变，但不要太突兀。
    改变时，应该是平滑的过渡，
    并且始终与主要话题相关：""" +  topic \
    + """

    以下文本描述了当前上下文：

    {content}
    

    这是用户的最后一条消息： 
    
    """ + previous_message + """
    
    如果计数器大于"""  + \
    str(conversation_length)  + """。
    你和用户都应该结束对话。
    计数器现在是：""" + str(counter)

    # 将个性添加到提示中
    prompt = personality + "\n" + base_prompt

    # 在生成响应之前，将对话者的上一条消息保存到 Weaviate
    if counter == 0:
        # 初始数据
        interlocutor_data = {
            "role": "user",
            "content": initial_prompt,
            "index": counter,
        }
    else:
        # 后续数据
        interlocutor_data = {
            "role": interlocutor_role,
            "content": previous_message,
            "index": counter
        }

    # 保存到 weaviate 函数
    weaviate_save_data(
        interlocutor_data["role"], 
        interlocutor_data["content"], 
        interlocutor_data["index"]
    )
    counter += 1  

    try:        
        full_result = generate_response(
            prompt, 
            previous_message
        )        
        result_text = full_result['data']['Get']\
                 [weaviate_class_name][0]\
                 ['_additional']['generate']\
                 ['groupedResult']
        response_code = 200
    except Exception as e:
        app.logger.error(
            f"获取数据时发生错误: {e}"
        )
        full_result = "错误"
        result_text = "你能重复一遍吗？"        
        response_code = 500
                        
    # 将 result_text 保存到会话中
    session[my_session_key] = result_text

    # 使用 TTS 模型进行文本转语音
    destination = os.path.join(
        "static/", 
        str(counter) + ".mp3"
    )
    text_to_speech(
        result_text, 
        voice,
        destination
    )
    

    return {
        "result_text": result_text,
        "result_audio": destination,
        "full_result": full_result,
        "interlocutor_data": interlocutor_data,     

    }, response_code

@app.route("/data", methods=["GET"])
def weaviate_get_all_data():
    try:
        result = weaviate_client.query.get(
            class_name=weaviate_class_name,
            properties=[
                "role",
                "content",
                "index"
            ]
        ).do()

        return {
            "data": result['data']['Get'][weaviate_class_name]
        }

    except Exception as e:
        app.logger.error(
            f"获取数据时发生错误: {e}"
        )
        return {
            "weaviate_data 错误": str(e)
        }, 500 
EOT
```




代码中定义的主要主题是“乔·拜登”。你可以随意将其修改为你选择的任何主题。你还可以灵活地更改角色的名称和个性。角色的声音也可以进行调整。

要启动 Flask 应用和 Weaviate 服务器，请执行以下命令：

```
docker-compose up --build
```

第一步是通过调用 `/init` 路由来初始化对话：

```
curl -X GET http://localhost:5000/init
```

随后，通过调用 `/chat` 路由来发起对话：

```
curl -X GET http://localhost:5000/chat?role=assistant
```

你应该能在终端中看到助手的回复。以下是一个示例：

```json
{
  "full_result": {
    "data": {
      "Get": {
        "Chat": [
          {
            "_additional": {
              "distance": 0.077032566,
              "generate": {
                "error": null,
                "groupedResult": "Absolutely, let's dive into the world of Joe Biden. Did you know that before he became the 46th President of the United States, Biden was a lifeguard at a pool in his hometown of Wilmington, Delaware? He claims that this job helped him to develop a sense of empathy and understanding towards racial discrimination. Isn't it fascinating how early life experiences can shape a person's future? What's your take on this?"
              }
            },
            "content": "Let's talk about this topic Joe Biden.",
            "index": 0,
            "role": "user"
          }
        ]
      }
    }
  },
  "interlocutor_data": {
    "content": "Let's talk about this topic Joe Biden.",
    "index": 0,
    "role": "user"
  },
  "result_audio": "static/1.mp3",
  "result_text": "Absolutely, let's dive into the world of Joe Biden. Did you know that before he became the 46th President of the United States, Biden was a lifeguard at a pool in his hometown of Wilmington, Delaware? He claims that this job helped him to develop a sense of empathy and understanding towards racial discrimination. Isn't it fascinating how early life experiences can shape a person's future? What's your take on this?"
}
```

回复的音频文件存储在 "static" 目录中。

接下来，再次调用 `/chat` 路由以接收用户的回复：

```
curl -X GET http://localhost:5000/chat?role=user
```

继续这个过程。

在发送一定数量的消息后，一个角色会结束对话，随后另一个角色也会结束，标志着对话的完成。你现在可以收听 "static" 目录中的音频文件来听这段对话（按自然顺序播放音频文件：`0.mp3`、`1.mp3`、`2.mp3`……）。

## 使用 AI 头像模型

这里的目标是创建一个可以用来可视化对话并使其更具吸引力的说话头像。有许多工具可以用来创建 AI 头像，例如 [Synthesia](https://www.synthesia.io/)、[Rosebud](https://rosebud.ai/) 和 [RunwayML](https://runwayml.com/)。这些工具使用 AI 模型来生成头像的面部表情和唇部动作。你可以通过它们的 API 与其中一些工具集成，这可以在 Flask 应用中完成。

另一个选择是使用像 [SadTalker](https://sadtalker.github.io/) 和 [DeepFaceLab](https://github.com/iperov/DeepFaceLab) 这样的开源工具来制作深度伪造视频。在我们的示例中，我们将使用 SadTalker 来创建说话头像。

让我们从安装必要的包开始。

首先，创建一个 Python 3.8 虚拟环境：

```
mkvirtualenv -p python3.8 ai_avatar
```

然后，安装必要的包：

```
git clone https://github.com/OpenTalker/SadTalker.git

cd SadTalker 

pip install \
    torch==1.12.1+cu113 \
    torchvision==0.13.1+cu113 \
    torchaudio==0.12.1 \
    --extra-index-url \
    https://download.pytorch.org/whl/cu113

pip install ffmpeg

pip install -r requirements.txt

bash scripts/download_models.sh
```

如果你使用的是 Windows，请遵循以下说明：

*   安装 Python 3.8 并确保将其添加到系统的 PATH 中。

*   安装 Git。

*   安装 FFmpeg，按照[此教程](https://www.wikihow.com/Install-FFmpeg-on-Windows)操作。

*   通过执行 `git clone https://github.com/Winfredy/SadTalker.git` 下载 SadTalker 仓库。

*   从[此 Google Drive](https://drive.google.com/file/d/1gwWh45pF7aelNP_P78uDJL8Sycep-K7j/view?usp=sharing) 下载检查点和 GFPGAN 模型。

*   从 Windows 资源管理器以普通非管理员用户身份运行 `start.bat`，一个 [Gradio 驱动的](https://www.gradio.app/) WebUI 演示将会启动。

我建议查阅官方的 [SadTalker 文档](https://github.com/OpenTalker/SadTalker)以深入了解安装过程。

此时，项目的文件树结构应该如下所示：

```
.
├── app
│   ├── app.py
│   ├── Dockerfile.app
│   ├── __pycache__
│   ├── requirements.txt
│   └── static
├── docker-compose.yaml
├── SadTalker
│   ├── app_sadtalker.py
│   ├── checkpoints
│   ├── cog.yaml
│   ├── docs
│   ├── examples
│   ├── gfpgan
│   ├── inference.py
│   ├── launcher.py
│   ├── LICENSE
│   ├── predict.py
│   ├── quick_demo.ipynb
│   ├── README.md
│   ├── req.txt
│   ├── requirements3d.txt
│   ├── requirements.txt
│   ├── results
│   ├── scripts
│   ├── src
│   ├── webui.bat
│   └── webui.sh
└── weaviate
    └── Dockerfile.weaviate
```

对于头像，你可以使用任何在线工具为用户和助手生成两个不同的图像。或者，你可以从 "SadTalker" 仓库中复制图像。一些图像可以在 "SadTalker/examples/source_image" 目录中找到。

例如：

```bash
# 用户
cp SadTalker/examples/source_image/art_1.png \
app/static/user.png

# 助手    
cp SadTalker/examples/source_image/art_2.png \
app/static/assistant.png
```

现在，你可以执行以下命令来开始使用第一个音频文件创建视频：

```
python \
SadTalker/inference.py \
--driven_audio ../app/static/0.mp3 \
--source_image ../app/static/user.png  \
--enhancer gfpgan
```

对第二个音频文件重复相同的过程：

```
python \
SadTalker/inference.py \
--driven_audio ../app/static/1.mp3 \
--source_image ../app/static/assistant.png  \
--enhancer gfpgan \
--result_dir app/static
```

以此类推。

你可以使用脚本来自动化这个过程（假设你使用的是 Linux 并且有 10 个音频文件）：

```bash
#!/bin/bash

# 循环偶数
for i in {0..10..2}; do
    python SadTalker/inference.py \
    --driven_audio app/static/$i.mp3 \
    --source_image app/static/user.png \
    --enhancer gfpgan \
    --result_dir app/static
done

# 循环奇数
for i in {1..10..2}; do
    python SadTalker/inference.py \
    --driven_audio app/static/$i.mp3 \
    --source_image app/static/assistant.png \
    --enhancer gfpgan \
    --result_dir app/static
done
```

结果将是每个音频文件对应一个视频文件，保存在 "static" 目录中。

## 下一步是什么？

在本章中，我们学习了如何使用 OpenAI 的模型和 Weaviate 创建一个自主的 AI 对 AI 讨论系统。我们还学习了如何使用 AI 头像来可视化对话并使其更具吸引力。我们使用了 SadTalker 来创建说话头像，但你也可以使用其他工具，如 Synthesia、Rosebud 或 RunwayML。你也可以使用像 SadTalker 和 DeepFaceLab 这样的开源工具来制作深度伪造视频。




作为下一步，为了巩固你的理解和技能，你可以实现一个 AutoGPT 应用程序，用户可以输入一个主题，该应用程序将生成两个以上 AI 代理之间的对话，每个代理代表该主题的不同观点或专业知识。这些 AI 代理可以模拟小组讨论，提供多样化的见解、论点和视角。例如，在关于气候变化的讨论中，一个代理可以代表环境科学家，另一个代表经济学家，第三个可以是政策制定者。对话将根据输入的主题展开，每个 AI 代理根据其指定的角色进行贡献，从而对该主题进行多方面的探索。

# 后记

感谢你花时间探索 OpenAI 生态系统。我相信，这段穿越 AI/ML 前沿领域的旅程，聚焦于 OpenAI API 及其配套的工具和技术套件，是富有成效的。

GPT 模型代表了我们与自然语言交互方式的重大技术转变，标志着 AI 应用开发领域的一次真正变革。

GPT 模型的独特能力及其在适当 AI 框架架构内的潜在应用，使其成为任何工具包中不可或缺的补充。这个工具有可能提供所需的杠杆作用，以推动当前 AI 的边界。

通过加入我的开发者社区[www.faun.dev/join](http://www.faun.dev/join)，保持联系并随时了解 Python 和 AI/ML 生态系统的所有最新发展。订阅者每周会收到一份新闻通讯，将精选的最佳读物直接发送到他们的收件箱。这些新闻通讯汇集了 AI 和软件工程社区专家分享的智慧。不要错过这个机会，随时掌握 AI 和软件工程领域不断演变的趋势。

我很高兴能与你一同踏上这段旅程，并期待与你分享更多见解。请随时与我分享你的感想和反馈。我热切期待收到你的来信，并进行有意义的对话。

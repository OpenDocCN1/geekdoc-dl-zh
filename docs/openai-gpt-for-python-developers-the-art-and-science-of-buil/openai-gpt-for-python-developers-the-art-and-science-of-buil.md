

# 面向Python开发者的OpenAI GPT

运用GPT-4、Whisper、Weaviate等技术构建AI驱动应用的艺术与科学

适合所有水平的学习者

Aymen EL Amri

# 面向Python开发者的OpenAI GPT

运用GPT-4、Whisper、Weaviate等技术构建AI驱动应用的艺术与科学

Aymen El Amri @eon01

本书可在 http://leanpub.com/openaigptforpythondevelopers 购买

本版本发布于 2024-02-14

这是一本Leanpub图书。Leanpub通过精益出版流程赋能作者和出版商。精益出版是指使用轻量级工具和多次迭代来发布进行中的电子书，以获取读者反馈，不断调整直到获得合适的书籍，并在完成后建立影响力。

© 2023 - 2024 Aymen El Amri @eon01

## 目录

- 前言

## 目录

频率惩罚与存在惩罚

## 目录

- 没有上下文 = 随机性的混乱与困惑

## 前言

当被问及我的职业时，我常常发现很难给出一个简单的答案。我的职业生涯随着时间的推移，引领我走过了不同的道路和角色。作为一个对学习和探索新事物充满热情的人，我有机会在众多领域工作过。

我曾在软件开发、广告、市场营销、网络与电信、系统管理、培训、技术写作、计算机维修以及其他领域工作过。我一直被学习更多知识、拓展视野的渴望所驱动。随着我学习新技术、结识新朋友、探索新概念，我的思维变得更加开放，视野也更加开阔。我开始看到以前从未注意到的联系和可能性。

我学得越多，就越渴望去教，有时甚至是免费教学。我珍惜当有人终于理解了他们一直苦苦挣扎的概念的那一刻。作为一个内心深处的教师，我一直很享受分享我的知识。

这正是激励我撰写本指南的原因。

在撰写本指南时，我不断考虑其未来的读者。我的目标是为那些在这些领域知识有限的Python开发者，创建一个易于理解、易于遵循的关于NLP、GPT及相关主题的指南。我的目标是提供实用的信息，让读者能够用来构建自己的智能系统，**而无需花费数年时间学习这些概念背后的理论**。

在这本实用的、动手实践的指南中，我将分享我关于OpenAI AI模型（特别是GPT-3和GPT-4）以及其他模型的知识和经验。我将解释Python开发者如何利用它们为新的或现有的应用程序添加智能功能。

本指南被设计为一本分步手册，涵盖了使用AI/ML和OpenAI模型的基本概念和技术，提供了一种动手实践的学习方法。

我的收件箱总是满满的，因为我收到了大量的邮件。然而，最有价值的邮件来自那些发现我的在线指南和课程有用的读者。请随时通过 [aymen@faun.dev](mailto:aymen@faun.dev) 联系我，分享你的感言——我很乐意听到你的声音。

希望你喜欢阅读本指南，就像我享受撰写它一样。

## 关于作者

Aymen El Amri 是一位作家、企业家、培训师和多才多艺的软件工程师。他在技术领域担任过各种角色、职责和项目，包括DevOps与云原生、云架构、Python、NLP、数据科学等。

Aymen 培训了数千名软件工程师，并撰写了多本书籍和课程，被成千上万的其他开发者和软件工程师阅读。

他的教学方法注重实践，致力于将复杂的概念简化为易于理解的语言，并提供能与受众产生共鸣的真实世界案例。

他创立了FAUN、eralabs和Marketto等项目。你可以在Twitter和Linkedin上找到Aymen。

- https://faun.dev/
- https://eralabs.io/
- https://marketto.dev/
- https://twitter.com/@eon01
- https://www.linkedin.com/in/elamriaymen/

## OpenAI与ChatGPT的故事

2015年12月，一群才华横溢的人才为了一个共同的目标而联合起来：为了全人类的利益，培育和发展友好的人工智能。

Sam Altman、Elon Musk、Greg Brockman、Reid Hoffman、Jessica Livingston、Peter Thiel、Amazon Web Services (AWS)、Infosys和YC Research宣布成立OpenAI，并承诺为该计划投入超过10亿美元。该组织宣布其意图通过公开其专利和研究成果，与其他机构和研究人员“自由合作”。

OpenAI的总部位于旧金山Mission区的Pioneer大楼。2016年4月，OpenAI发布了“OpenAI Gym”的公开测试版，这是一个用于强化学习研究的平台。2016年12月，OpenAI推出了“Universe”，这是一个旨在衡量和训练AI在各种游戏、网站和其他应用程序中通用智能的软件平台。

2018年，Elon Musk辞去了董事会席位，理由是与特斯拉用于自动驾驶汽车的AI开发存在“潜在的未来利益冲突”，但继续以捐赠者的身份支持该组织。2019年，OpenAI从非营利组织转变为有上限的营利性实体，利润上限设定为任何投资的100倍。该公司向其员工分配了股权，并与微软建立了合作关系，微软宣布向该公司投资10亿美元。OpenAI随后宣布了商业化其技术的计划。

2020年，OpenAI发布了GPT-3，这是一个在互联网上数万亿词汇上训练的语言模型。他们还宣布，一个相关的API（简单地命名为“the API”）将成为其第一个商业产品的基础。GPT-3旨在用自然语言回答问题，但它也可以在语言之间进行翻译并生成连贯的即兴文本。2021年，OpenAI推出了DALL-E，这是一个能够根据自然语言描述生成数字图像的深度学习模型。

时间快进到2022年12月，OpenAI在推出ChatGPT的免费预览版后获得了广泛的媒体报道。据OpenAI称，该预览版在头五天内就吸引了超过一百万的注册用户。路透社在2022年12月援引匿名消息人士的话预测，OpenAI在2023年的收入为2亿美元，2024年为10亿美元。截至2023年1月，该公司正在讨论一轮融资，该轮融资将使其估值达到290亿美元。

这就是OpenAI的简短历史，一个由营利性OpenAI LP及其母公司非营利性OpenAI Inc.组成的人工智能研究实验室。

- https://en.wikipedia.org/wiki/Sam_Altman
- https://en.wikipedia.org/wiki/Elon_Musk
- https://en.wikipedia.org/wiki/Greg_Brockman
- https://en.wikipedia.org/wiki/Reid_Hoffman
- https://en.wikipedia.org/wiki/Jessica_Livingston
- https://en.wikipedia.org/wiki/Peter_Thiel
- https://openai.com/blog/universe/

在OpenAI发布其广受欢迎的ChatGPT之前，大多数人并不知道这家公司。

ChatGPT的主要目的是模仿人类行为并与人们进行自然对话。然而，这个聊天机器人可以根据与不同用户的对话进行学习和自我教学。这个AI具有对话能力，可以编写教程和代码、创作音乐并执行其他任务。正如用户所展示的，ChatGPT的用例非常多样且潜力无限。有些用例是创造性的（例如，写一首说唱歌曲），有些是恶意的（例如，生成恶意代码或命令），还有一些是面向商业的（例如，SEO、内容营销、电子邮件营销、冷邮件和商业效率）。

ChatGPT，代表**生成式预训练转换器**，建立在OpenAI的GPT系列大型语言模型之上。该聊天机器人使用监督学习和强化学习技术进行了微调。

在2022年3月15日发布GPT-3.5以及2023年3月14日发布GPT-4之前，GPT-3是ChatGPT的基础。ChatGPT是一个利用GPT-3.5和GPT-4的项目，并添加了网络界面、记忆和更多用户友好的功能。阅读本指南后，你将能够构建自己的聊天机器人，甚至可能比ChatGPT更好，因为你可以根据自己的特定需求对其进行定制。

你可能见过比较GPT两个版本的图表，显示了GPT-3（1750亿）和GPT-4（100万亿）的参数数量。

![GPT-3 vs 4](img/61c34b937f082147447e76b0105de253_9_0.png)

Altman称这张病毒式传播的插图是“*完全胡扯*”。

> “关于GPT-4的谣言满天飞，真是荒谬。我不知道这些都从哪里来的。人们正在让自己失望，他们将会失望。这种炒作就像……我们并没有真正的通用人工智能，而这正是人们对我们的期望。”

互联网上充斥着谣言、猜测和低质量的内容。即使在AI领域也是如此。你可能遇到过无数的教程和书籍，承诺教你如何使用OpenAI GPT模型，结果却发现只是从网上复制粘贴的提示集合。本指南则不同。学习如何使用OpenAI模型，并不是要你有一份提示的速查表；而是要理解这些模型背后的原则和技术，如何利用它们来构建你的应用程序，以及它们如何与你现有的系统和其他AI/ML工具集成。

目前，许多项目正在利用OpenAI模型作为其产品的核心。其中一些最著名的包括：

## 关于本指南

你将从本指南中学到的知识适用于当前的GPT模型系列（GPT-3、GPT-3.5、GPT-4等），并且很可能也适用于未来发布的GPT-5。

OpenAI提供了API（应用程序编程接口）来访问其AI。API的目标是通过为所有版本创建一个通用接口来抽象底层模型，使用户无论使用哪个版本的GPT都能轻松调用。

本指南旨在提供一份全面、分步的教程，教你如何通过此API在项目中利用GPT-3.5和GPT-4。它还涵盖了其他模型，如Whisper和文本转语音。

如果你正在开发聊天机器人、AI助手或利用AI生成数据的Web应用程序，本指南将帮助你实现目标。

如果你对Python编程语言有基本了解，并愿意学习一些额外的技术，例如使用Pandas DataFrames和一些自然语言处理方法，那么你就拥有了使用OpenAI工具开始构建智能系统所需的所有工具。

请放心，**你不需要是数据科学家、机器学习工程师或AI专家**，也能理解并实施本指南中介绍的概念、技术和教程。提供的解释直接明了、易于理解，包含简单的Python代码、示例和实践练习。

本指南强调实践、动手学习，旨在帮助读者构建实际应用。它以示例为导向，提供了大量实际示例，帮助读者理解概念并将其应用于现实场景以解决实际问题。

在你的学习旅程结束时，你将能够开发出如下应用：

- 经过微调的、特定领域的聊天机器人。
- 具有记忆和上下文能力的智能对话系统。
- 使用RAG等技术的语义现代搜索引擎。
- 基于你口味的智能咖啡推荐系统。
- 辅助Linux命令的聊天机器人助手。
- 经过微调的新闻分类预测系统。
- 用于模拟人类对话或解决问题的AI对AI自主讨论系统。
- 基于大量心理健康对话数据集训练的AI心理健康教练。
- 以及更多！

通过阅读本指南并跟随示例，你将能够：

- 了解可用的不同模型，以及如何和何时使用每种模型。
- 为各种目的生成类人文本，例如回答问题、创建内容和其他创造性用途。
- 控制GPT模型的创造性，并采用最佳实践来生成高质量文本。
- 转换和编辑文本以执行翻译、格式化和其他有用任务。
- 使用各种参数和选项（如max_tokens、temperature、top_p、n、stream、logprobs、stop、presence_penalty、frequency_penalty、best_of等）优化GPT模型的性能。
- 在使用API时进行词干提取、词形还原并降低成本。
- 理解上下文填充、链式调用，并实践提示工程。
- 实现具有记忆和上下文的聊天机器人。
- 创建预测算法和零样本技术，并评估其准确性。
- 理解、实践并改进少样本学习。
- 理解微调并利用其强大功能创建自己的微调模型。
- 理解并使用微调最佳实践。
- 使用GPT实践训练和分类技术。
- 理解嵌入以及特斯拉和Notion等公司如何使用它。
- 理解并实施语义搜索、RAG和其他高级工具与概念。
- 将向量数据库（例如：Weaviate）与你的智能系统集成。

## 保持联系

如果你热衷于紧跟Python和AI生态系统快速发展的步伐，我热烈欢迎你加入我们充满活力的开发者社区 [www.faun.dev/join](https://www.faun.dev/join)。作为社区成员，你将收到精心策划的每周通讯，旨在让你保持信息灵通并领先一步。这些通讯内容丰富，包含必读教程、最新消息以及软件工程领域顶尖专家的深刻见解。利用这一资源，你将确保自己始终掌握Python和AI领域的最新趋势和发展，为你的技术之旅增添优势。

## GPT是如何工作的？

生成式预训练Transformer，或称GPT，是一种生成式文本模型。该模型可以通过预测基于输入内容的下一个词来生成新文本。

GPT-4是另一个比以往任何GPT模型（包括GPT-1/2/3/3.5）更大、性能更强的模型。

第四代模型在大量文本语料库上进行了训练，例如书籍、文章以及像Reddit和其他论坛这样的公开可访问网站。它利用这些训练数据来学习单词和短语之间的模式和关系。

GPT-4的关键创新在于其令人印象深刻的规模——拥有数十亿参数——使其成为有史以来最庞大、最强大的语言模型之一。在如此庞大的数据集上进行的广泛训练使其能够生成类人文本、执行各种自然语言处理任务，并以惊人的准确性完成任务。

GPT是一种被称为Transformer的神经网络，专门为自然语言处理任务设计。Transformer的架构基于一系列自注意力机制，允许模型并行处理输入文本，并根据上下文权衡每个单词或标记的重要性。

自注意力是深度学习模型中用于自然语言处理（NLP）的一种机制。它允许模型在做出预测时权衡句子或多个句子不同部分的重要性。作为Transformer架构的一部分，它使神经网络能够在NLP任务中取得令人满意的性能。自注意力的概念基于这样一个想法：句子中的每个单词都可能受到句子中其他单词的影响，而每个单词的重要性可以根据其上下文来确定。关于自注意力的原始工作发表在论文《Attention is All You Need》中。

为了更好地说明自注意力的概念，请考虑以下类比：

想象参加一个大型晚宴，每个人都在同时分享故事。你试图跟上周围所有的对话，但自然地，你会更关注那些与你相关或包含重要信息的故事。当人们说话时，你会将注意力集中在当前最有趣或最相关的叙述者身上，有时会根据新信息或你与其他正在讲述的故事建立的联系而切换焦点。

在这个类比中，你就像GPT中的Transformer模型。晚宴代表输入文本，其中每位客人的故事是序列中的一个单词或标记。你同时倾听多个故事并决定关注哪一个的能力，类似于自注意力机制。该机制允许模型同时处理输入的所有部分，并确定

---

**OpenAI模型应用示例**

- GitHub Copilot<sup>14</sup>：使用OpenAI Codex模型，这是GPT-3的一个衍生模型，经过微调用于生成代码。
- Copy.ai<sup>15</sup> 和 Jasper.ai<sup>16</sup>：用于营销目的的内容生成。
- 德雷塞尔大学<sup>17</sup>：用于检测阿尔茨海默病的早期迹象。
- Algolia<sup>18</sup>：用于增强其搜索引擎能力。
- 你的下一个AI初创公司？

通过遵循本指南，你将学习如何在项目中有效使用OpenAI模型，你可能就是下一个加入此列表的人。

<sup>14</sup>https://github.com/features/copilot
<sup>15</sup>http://copy.ai/
<sup>16</sup>http://jasper.ai/
<sup>17</sup>https://drexel.edu/
<sup>18</sup>https://www.algolia.com/
<sup>19</sup>https://www.faun.dev/join
<sup>20</sup>https://arxiv.org/abs/1706.03762

每个词在所有其他词的语境中的相关性或重要性，就像你在任何给定时刻调谐到最引人入胜的故事一样。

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

默认情况下，模型没有记忆，这意味着每个输入都是独立处理的，不会从之前的输入中携带任何信息。当 GPT 生成文本时，它不会基于之前的输入对接下来应该出现什么有任何先入为主的观念。相反，它基于给定先前输入时下一个词可能出现的概率来生成每个词。这导致生成的文本可能出人意料且富有创意。

这是另一个使用 GPT 模型根据用户输入生成文本的代码示例。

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

GPT-4 被设计为一个通用的大型多模态模型，这意味着它可以用于各种自然语言处理任务（如语言翻译、文本摘要和问答）以及多模态任务（如文本到图像生成和图像描述）。OpenAI 训练了 GPT-4，但你可以基于你微调过的数据集来构建自己的模型。这使得除了模型可以协助的默认任务（如生成文本、诗歌和故事）之外，还能实现更具创造性和特定性的用例。它还可以用于构建特定领域的专家聊天机器人、其他对话界面等等！

在本指南中，我们将深入探讨 OpenAI 模型（GPT、嵌入等）以及如何在 Python 中使用它们，包括如何有效利用 API 以及公司和 AI/ML 社区提供的工具来构建强大且富有创意的工具和系统原型。这不仅将提高你使用 GPT API 的熟练程度，还将拓宽你对自然语言处理、AI/ML 和其他相关领域中使用的概念和技术的理解。

GPT 被认为是自然语言处理领域的一个重大进步，因为它具有广泛的规模。然而，一些专家对模型可能产生偏见或有害内容的可能性表示担忧。与任何技术一样，退一步考虑其使用的伦理影响非常重要。本指南不涵盖伦理问题，只关注实际的技术方面。

编码愉快！

## 开发环境设置

### 注意事项

本指南经常使用“heredoc”语法从命令行或在脚本和程序中直接创建文件和插入内容。

> Heredoc，是“here document”的缩写，是一种 shell 脚本功能，便于创建多行字符串。

heredoc 语法以 << 开头，后跟你选择的分隔符令牌，接着是你想要包含的内容，最后以新行上的相同分隔符令牌结束。这种语法对于需要文件生成或多行命令输入的脚本和编程任务特别有用。

要使用 heredoc 语法创建文件或追加内容，请使用以下结构：

```bash
cat << EOF > filename
This is line #1
This is line #2
..
EOF
```

在此示例中，<<EOF 表示 heredoc 部分的开始，而单独一行上的 EOF 表示其结束。这些标记之间的内容被重定向到“filename”中。将“filename”替换为你喜欢的文件名，并根据需要修改内容。

在本指南中使用 heredoc 语法的主要目的是让读者能够通过一次复制粘贴操作准确轻松地创建文件。这种方法确保作者的精确内容在读者的环境中得到复制，减少了手动错误的可能性，并使学习体验更加有效。

我建议将 heredoc 示例直接复制并粘贴到你的终端中，以按预期创建文件和内容。

Windows 用户可以使用 Windows Subsystem for Linux (WSL) 执行 heredoc 示例。或者，你可以使用文本编辑器手动创建文件并粘贴内容。但是，我建议使用类 Unix 环境（最好是基于 Debian 的系统）来遵循本指南中的示例。

如果你使用的是不同的系统，你可能需要调整一些小细节，例如包管理器、包的安装过程以及创建文件和目录的方法。这不应该成为问题，因为示例很简单，可以轻松适应任何系统。

另一个值得注意的重要事项是，本指南的结构是每一章都建立在前一章的基础上，主题和概念贯穿始终，以形成对主题的全面理解。重要的是你要按顺序阅读各章，在进入下一章之前花时间完全理解每一节。耐心和注重细节将极大地提升你的学习体验，使你能够从结构化的学习过程中充分受益。

本指南中的代码不是用来被动阅读的，而是要主动执行的。与代码互动——运行它、修改它并观察结果——对于深入理解所讨论的概念非常重要。这种实践方法将帮助你内化材料，并培养在自己的项目中应用这些概念所需的技能。

## 安装 Python、pip 和虚拟开发环境

首先，你需要 Python。在本指南中，我们将使用 Python 3.9.5。我们还将使用 pip，它是 Python 的一个包安装程序。pip 允许你从 Python 包索引和其他索引安装包。

如果你的系统上没有安装 Python 3.9.5，请不要担心。我们将创建一个虚拟开发环境，因此无论你当前拥有哪个版本，你的开发环境都将与你的系统隔离，并使用 Python 3.9.5。

如果 Python 尚未安装在你的系统上，请访问 [www.python.org/downloads/](https://www.python.org/downloads/)，下载并安装一个 Python 3.x 版本。你需要遵循的说明将因你的操作系统而异。

为了管理我们的开发环境，我们将使用 [virtualenvwrapper](https://github.com/python-virtualenvwrapper/virtualenvwrapper)。你可以在[官方文档](https://virtualenvwrapper.readthedocs.io/en/latest/install.html)中找到安装说明。

```bash
pip install --upgrade pip
pip install virtualenv
pip install virtualenvwrapper
```

对于 Windows 用户，你可以使用以下命令安装 [virtualenvwrapper-win](https://github.com/davidmarble/virtualenvwrapper-win/)：

- https://www.python.org/downloads/
- https://github.com/python-virtualenvwrapper/virtualenvwrapper
- https://virtualenvwrapper.readthedocs.io/en/latest/install.html
- https://github.com/davidmarble/virtualenvwrapper-win/

pip install --upgrade pip
pip install virtualenv
pip install virtualenvwrapper-win

注意：如果你习惯使用 virtualenv、Poetry、Conda 或其他任何环境，可以继续使用它们。在这种情况下，无需安装 virtualenvwrapper。
如果 pip 未安装，最简单的安装方式是使用 "get-pip.py" 脚本：

```
curl https://bootstrap.pypa.io/get-pip.py | python3
```

Windows 用户可以使用以下命令：

```
curl https://bootstrap.pypa.io/get-pip.py
py get-pip.py
```

总之，你的系统上应该安装以下软件包：

- Python 3.9
- Pip
- Virtualenv
- virtualenvwrapper（可选，因为你可以使用 virtualenv 或 Poetry 代替）

再次强调，我强烈建议 Windows 用户创建一个基于 Debian 的虚拟机，因为本指南中提供的示例是在基于 Debian 的系统上测试的。虽然大多数命令和代码片段在 Windows 上也能运行，但有些可能需要进行调整。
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

一个 API 密钥可以关联到一个组织，系统会提示你创建一个。在本指南中，我们将它命名为："LearningGPT"。

请确保将生成的密钥存储在安全且易于访问的位置。你将无法通过你的 OpenAI 账户再次检索它。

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

curl 命令应返回 API 提供的模型列表，例如 "davinci"、"ada" 等等。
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

# 从 .env 文件读取变量，
# 即 API_KEY 和 ORG_ID。
with open(".env") as env:
    for line in env:
        key, value = line.strip().split("=")
        os.environ[key] = value

# 初始化 API 密钥和组织 ID
client = OpenAI(
    api_key=os.environ['API_KEY'],
    organization=os.environ['ORG_ID']
)

# 打印客户端对象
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

# 从 .env 文件读取变量，
# 即 API_KEY 和 ORG_ID。
with open("src/.env") as env:
    for line in env:
        key, value = line.strip().split("=")
        os.environ[key] = value

# 在模块级别实例化客户端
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

# 打印客户端对象
pprint(vars(client))
EOF
```

通过执行以下命令运行上述代码：

```
python src/test_api.py
```

我们将在本指南的其余代码片段中使用相同的结构。

## 了解可用模型以及使用哪个模型

### OpenAI 可用模型及重要注意事项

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

```
python src/test_api.py
```

你应该看到类似这样的输出：

```
{
    'id': 'curie-search-query',
    'created': 1651172509,
    'object': 'model',
    'owned_by': 'openai-dev'
}

{
    'id': 'babbage-search-query',
    'created': 1651172509,
    'object': 'model',
    'owned_by': 'openai-dev'
}

{
    'id': 'dall-e-3',
    'created': 1698785189,
    'object': 'model',
    'owned_by': 'system'
}
... 等等
```

OpenAI Python SDK 直观且易于使用。我们只需使用 `list()` 方法即可列出所有可用的模型。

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

结果应包含所有可用模型的列表；这些是最常见的模型：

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

模型 Babbage-002 和 Davinci-002 都是 OpenAI 开发的 GPT-3 系列的一部分，它们作为先前模型的替代品或升级版：

- Babbage-002：作为 GPT-3 Ada 和 Babbage 基础模型的替代品。它针对需要在性能和成本效益之间取得平衡的任务进行了优化，适用于中等复杂度的任务，如文本分类、语义搜索和基本语言理解。
- Davinci-002：取代了 GPT-3 Curie 和 Davinci 基础模型。它以其先进的语言理解和生成能力而闻名，非常适合需要细致理解的更复杂任务，例如内容创作、复杂语言翻译和解决复杂问题。
- DALL-E 3 和 DALL-E 2：两者都是图像生成模型。DALL-E 3 是 DALL-E 2（一个基础模型）的改进版，在从文本描述生成高分辨率、逼真图像方面具有更先进的能力。
- Whisper-1：该模型专门用于语音识别和转录。它旨在将口语准确地转换为书面文本。未来，你可能会看到该模型的更高级版本（例如 Whisper-2、Whisper-3 等）。
- GPT-3.5-Turbo 和 GPT-3.5-Turbo-Instruct：所有这些模型都是 GPT-3.5 的变体，旨在实现更高效、响应更快的文本生成。
- GPT-4：这是一个大型多模态模型，可以接受文本和图像输入。它是 GPT-3 的后继者，能够执行广泛的任务。

输出中列出的一些模型是动态的，因为它们会受到 OpenAI 的持续更新。例如，GPT-3.5-Turbo、GPT-4 和 GPT-4-32k 指向最新的模型版本。在撰写本文时，最新的 GPT-4 模型是 GPT-4-0613，因此当你的代码调用 GPT-4 API 端点时，你实际上使用的是 GPT-4-0613。未来，当 OpenAI 发布新的 GPT-4 模型时，API 端点将指向新模型。这就是为什么如果你有特定要求，建议在代码中使用特定版本的模型。

历史上，模型曾被称为 "engines"，但 OpenAI 已弃用 "engine" 一词，转而使用 "model"。一些资源会互换使用这些术语，但正确的名称是 "model"。使用 API 时，使用旧名称的请求仍然有效，因为 OpenAI 确保了向后兼容性，但这在未来可能会改变。但是，一些模型应手动替换为更新的模型。建议你使用更新的模型，以避免将来出现任何问题。

一些模型未在上面列出，例如审核模型。这些模型用于检测文本中的不当内容并将其过滤掉。这些模型的使用是可选的，但如果你正在构建公共应用程序，强烈建议使用。你不希望你的用户收到不当的结果。

### 使用哪个模型？

这个问题没有单一的答案。它取决于你的用例和你正在构建的应用程序类型。一般来说，你应该使用可用的最新模型。例如，从功能角度来看，如果你正在构建一个聊天机器人，你应该使用 GPT-3.5-Turbo-Instruct 模型。如果你正在构建一个从文本生成图像的应用程序，你应该使用 DALL-E 3 模型。如果你的应用程序需要更多功能，你应该使用 GPT-4 模型。

第二个需要考虑的因素是定价。有些模型比其他模型更昂贵。例如，GPT-3.5-Turbo 是 GPT-3.5 系列中最具成本效益的模型。

另一个重要因素是上下文窗口。有些模型的上下文窗口比其他模型更大。例如，GPT-4-32k模型的上下文窗口为32,768个token（约50页文本），而GPT-4-0613模型的上下文窗口为8,192个token（约12页文本）。这意味着GPT-4-32k模型可以处理比GPT-4-0613模型更多的文本。

在接下来的章节中，我们将更仔细地了解可用的主要模型；这将帮助你理解它们之间的差异，并为你的应用选择合适的模型。然而，重要的是要理解下面列出的一些模型已被弃用，未来可能不再可用。OpenAI正在不断改进其模型并弃用旧模型。

## OpenAI模型系列

## GPT-4系列

GPT-4是OpenAI开发的最新模型系列，是GPT-3的后继者。与GPT-3的一个主要区别是GPT-4模型是多模态的。这意味着GPT-4可以同时接受图像和文本输入。

> 一般来说，多模态深度学习是深度学习的一个子领域，它通过从各种数据模态（如文本、图像、视频、音频和传感器数据）收集的信息来丰富模型。这使其领先于局限于单一模态的传统机器学习，从而解决了现实世界数据通常混合多种来源的复杂性问题。其目标是创建一个统一的表示空间，捕捉来自这些模态的多样化信息，这些信息在图像描述、语音理解和自然语言处理等任务中非常有用。

GPT-4在多个专业和学术基准测试中展示了人类水平的表现。值得注意的是，根据OpenAI发布的一篇博客文章，GPT-4在模拟律师考试中取得了前10%的成绩，相比GPT-3.5（得分在后10%）有了显著提升。

GPT-4可供使用API的开发者和使用ChatGPT的普通用户使用。

GPT-4系列主要有两个模型：

- 标准GPT-4 (8k) 模型，上下文长度为8,192个token。
- 扩展GPT-4 (32k) 模型，上下文长度为32,768个token（约50页文本）。

然而，也有针对特定用例的其他模型，例如GPT-4-Turbo，这是一个在聊天补全API中接受图像作为输入的模型。

下表总结了主要区别：

| 模型名称 | 参数量（十亿） | 描述 | 上下文长度 | 状态 |
|---|---|---|---|---|
| GPT-4 | 1,000 (*) | 标准GPT-4模型，上下文长度为8,192个token。 | 8,192 | 可用 |
| GPT-4-32k | 1,000 (*) | 扩展GPT-4模型，上下文长度为32,768个token。 | 32,768 | 可用 |
| GPT-4-Turbo | 1,000 (*) | 在聊天补全API中接受图像作为输入的模型。 | 128,000 | 预览版 |

(*) 参数数量是Semafor的非官方估计。

## GPT-3.5系列

GPT-3.5是基础GPT-3的一个更强大的版本。它能够执行大量任务，并且比基础GPT-3拥有更多参数。

GPT-3.5系列引入了三个模型：

- text-davinci-002：提供与text-davinci-003类似的功能，但使用监督微调而非强化学习。
- text-davinci-003：在语言任务方面表现出色，与Curie、Babbage或Ada模型相比，提供更高质量、更长的输出和更一致的指令遵循。它还支持文本内的嵌入式补全。
- GPT-3.5-Turbo：最先进的GPT-3.5模型，专为聊天交互量身定制，成本仅为text-davinci-003的一小部分（成本的1/10）。

下表总结了模型之间的主要区别：

理解可用模型以及使用哪个模型

23

| 模型名称 | 参数量（十亿） | 描述 | 上下文长度 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| text-davinci-002 | - | 与text-davinci-003共享功能，但使用不同的方法训练，侧重于监督学习。 | - | 已弃用，由GPT-3.5-Turbo-instruct取代（需要手动升级） |
| text-davinci-003 | - | 在语言任务方面表现出色，产生更长、一致且高质量的输出。还支持文本内补全。 | - | 已弃用，由GPT-3.5-Turbo-Instruct取代（需要手动升级） |
| GPT-3.5-Turbo | 175 | 最先进的GPT-3.5模型，针对聊天进行了优化，成本仅为text-davinci-003的一小部分。 | 4,096 | 可用 |
| GPT-3.5-Turbo-Instruct | 175 | 最先进的GPT-3.5模型，针对聊天进行了优化，成本仅为text-davinci-003的一小部分。 | 4,096 | 可用 |

| 模型名称 | 参数量（十亿） | 描述 | 上下文长度 | 状态 |
|---|---|---|---|---|
| GPT-3.5-Turbo-16k | 175 | 最先进的GPT-3.5模型，针对聊天进行了优化，成本仅为text-davinci-003的一小部分。 | 16,384 | 可用 |

## InstructGPT-3系列

InstructGPT-3在遵循指令方面优于基础GPT-3。它提供了四个不同的模型：

- text-ada-001：专为基础任务设计，通常是GPT-3系列中最快和最经济的。
- text-babbage-001：高效处理简单任务，提供快速性能和可负担性。
- text-curie：高度熟练，以低于Davinci的价格提供更快的结果。
- text-davinci-001：GPT-3系列中顶级模型的早期版本，能够处理其他GPT-3模型可以处理的任务，但通常上下文较少。

> InstructGPT模型往往更少闲聊，更注重任务，这使它们非常适合完成所要求的任务。这可以节省时间和token使用量，尤其是在任务简单且上下文清晰的情况下。

下表总结了这些模型之间的主要区别：

| 模型名称 | 参数量（十亿） | 描述 | 状态 |
|---|---|---|---|
| text-ada-001 | 0.35 | 适合基础任务，通常是GPT-3系列中最快和最经济的。 | 已弃用，由GPT-3.5-Turbo-Instruct取代（需要手动升级） |
| text-babbage-001 | 175 | 以较低的成本高效处理直接任务。 | 已弃用，由GPT-3.5-turbo-instruct取代（需要手动升级） |
| text-curie-001 | 6.7 | 高度熟练，但比Davinci更快且更具成本效益。 | 已弃用，由GPT-3.5-Turbo-Instruct取代（需要手动升级） |
| text-davinci-001 | 175 | GPT-3系列中顶级模型的早期迭代。能够处理与其他GPT-3模型类似的任务，但可能需要更多上下文。 | 已弃用，由GPT-3.5-Turbo-Instruct取代（需要手动升级） |

## 基础GPT-3系列

基础GPT-3系列包含四个模型（A、B、C、D），每个模型在速度和性能上各不相同。

- Ada (A)：适合基础任务，通常是GPT-3系列中最快和最具成本效益的。
- Babbage (B)：以速度和较低的成本处理基本任务。
- Curie (C)：高度高效，以低于Davinci的成本提供更快的性能。
- Davinci (D)：GPT-3模型的巅峰，在其他模型执行的任务中表现出色。

基础GPT-3模型能够理解和生成人类语言以及看起来像自然语言的文本。它们还能够执行大量任务，包括：

- 文本分类
- 语义搜索
- 文本摘要
- 情感分析
- 内容生成
- 文本补全
- 文本翻译
- 文本提取

然而，这个系列在GPT-3系列中并不是最准确的。

- Ada和Babbage已被弃用，由babbage-002取代。升级由OpenAI自动完成。
- Curie已被弃用，由davinci-002取代。升级由OpenAI自动完成。
- Text-Ada、Text-Babbage和Text-Davinci已被弃用，由GPT-3.5-Turbo-Instruct取代。升级应由开发者手动完成。

下表总结了模型之间的主要区别：

| 模型名称 | 参数量（十亿） | 描述 | 状态 |
| :--- | :--- | :--- | :--- |
| ada | 0.35 | 适合基础任务，通常是GPT-3系列中最快和最经济的。 | 已弃用，由babbage-002取代（自动升级） |
| babbage | 1.3 | 以较低的成本高效处理直接任务。 | 已弃用，由babbage-002取代（自动升级） |
| curie | 6.7 | 高度熟练，但比Davinci更快且更具成本效益。 | 已弃用，由davinci-002取代（自动升级） |
| davinci | 175 | GPT-3模型的巅峰，在其他模型可以执行的任务中表现出色，通常结果更优。 | 已弃用，由davinci-002取代（自动升级） |
| babbage-002 | 1.3 | 作为GPT-3 Ada和Babbage基础模型的替代品。 | 可用 |
| davinci-002 | 175 | 取代GPT-3 Curie和Davinci基础模型。 | 可用 |

## Codex系列

Codex系列于2021年中宣布。它是GPT-3的后代，也在来自5400万个GitHub仓库的代码上进行了训练，并为代码自动补全工具GitHub Copilot提供支持。

Codex有两个模型：

- code-davinci-002

## 内容过滤器

顾名思义，这是一个用于敏感内容的过滤器。使用此过滤器，你可以检测由API生成的可能敏感或不安全的文本。此过滤器可以将文本分为三类：

- 安全
- 敏感
- 不安全

如果你正在构建一个供用户使用的应用程序，你可以使用该过滤器来检测模型是否返回了任何不当内容。在撰写本文时，有两个可用的模型：

- Text-moderation-stable
- Text-moderation-latest

下表总结了它们之间的主要区别：

| 模型名称 | 描述 | 上下文长度 | 状态 |
|---|---|---|---|
| text-moderation-stable | 内容过滤器的稳定版本。 | 32,768 | 可用 |
| text-moderation-latest | 内容过滤器的最新版本，准确度更高。 | 32,768 | 可用 |

## DALL-E 系列

DALL-E 系列是一组可以根据文本描述生成图像的模型。它是 ImageGPT 系列的后继者，并受到 GPT-3 系列的启发。DALL-E 系列有两个模型：Dall-E-2 和 DALL-E-3。

此表总结了模型之间的主要区别：

| 特性 | DALL-E 2 | DALL-E 3 |
| :--- | :--- | :--- |
| 分辨率 | 512 x 512 像素 | 1024 x 1024 像素 |
| 图像合成方法 | 使用离散变分自编码器 (VAE) | 使用扩散模型 |
| 与 ChatGPT 集成 | 无直接集成 | 与 ChatGPT 集成 |
| 遵循复杂提示 | 有时会误解或遗漏元素 | 擅长遵循复杂提示 |
| 图像中的文本生成 | 通常生成模糊、不相关的文本 | 生成清晰、与上下文相关的文本 |
| 人物细节渲染 | 在渲染人物特征方面存在困难 | 更擅长渲染面部、手部等人物细节 |
| 引人入胜的图像 | 生成标准图像 | 生成富有创意、能引起情感共鸣的图像 |
| 安全缓解措施 | 安全措施较少 | 增强的安全措施以防止有害内容 |
| 来源分类器 | 缺少此功能 | 包含来源分类器 |
| 创意控制 | 可能侵犯艺术权利 | 尊重在世艺术家的权利 |
| 可用性 | 是较早的版本 | 从10月起通过API向ChatGPT Plus和企业客户提供；计划更广泛发布 |
| 参数 | 35亿 | - |

## TTS 系列

除了聊天补全和图像生成模型外，OpenAI 还提供了一个文本转语音 (TTS) 模型系列。该系列有两个模型：TTS-1 和 TTS-1-HD。

此表总结了这两个模型：

| 模型名称 | 描述 | 状态 |
| :--- | :--- | :--- |
| tts-1 | 针对速度优化的文本转语音模型。 | 可用 |
| tts-1-hd | 针对质量优化的文本转语音模型。 | 可用 |

## Whisper 模型

Whisper<sup>31</sup> 是一个开源的语音识别模型，可以将口语转换为书面文本。该模型已在68万小时的多语言数据上进行训练，并支持以下语言：南非荷兰语、阿拉伯语、亚美尼亚语、阿塞拜疆语、白俄罗斯语、波斯尼亚语、保加利亚语、加泰罗尼亚语、中文、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、加利西亚语、德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、日语、卡纳达语、哈萨克语、韩语、拉脱维亚语、立陶宛语、马其顿语、马来语、马拉地语、毛利语、尼泊尔语、挪威语、波斯语、波兰语、葡萄牙语、罗马尼亚语、俄语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、他加禄语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语、越南语和威尔士语。

它还能够转录和翻译语音。

该模型有五种尺寸：

- tiny
- base
- small
- medium
- large

这些尺寸之间的差异如下表所示：

| 尺寸 | 参数 | 仅英语模型 | 多语言模型 | 所需显存 | 相对速度 | API 中的可用性 |
|---|---|---|---|---|---|---|
| tiny | 39 M | tiny.en | tiny | ~1 GB | ~32x | - |
| base | 74 M | base.en | base | ~1 GB | ~16x | - |
| small | 244 M | small.en | small | ~2 GB | ~6x | - |
| medium | 769 M | medium.en | medium | ~5 GB | ~2x | - |
| large | 1550 M | N/A | large | ~10 GB | 1x | 可用 |

## 嵌入模型

嵌入模型是一种可以将文本嵌入到向量空间中的模型。此操作通常用于机器学习和深度学习应用中。用于此任务的最佳模型是 text-embedding-ada-002 模型，它[比所有其他模型更准确](https://openai.com/blog/new-and-improved-embedding-model)<sup>32</sup>。

## OpenAI 模型与定价

OpenAI 提供了广泛的模型用于各种任务。从逻辑上讲，人们可能会假设更强大的模型会更昂贵，但 OpenAI 并非如此。定价并非基于模型的能力，而是基于其他因素。例如，GPT-3.5-Turbo——最先进的 GPT-3.5 模型，其成本仅为 text-davinci-003 的 1/10。你可以在官方[定价页面](https://openai.com/api/pricing/)³³上找到定价信息。定价基于使用的令牌数量和发出的请求数量。

下表汇总了主要模型的定价信息：

| 模型 | 输入价格 | 输出价格 |
|---|---|---|
| GPT-4-1106-Preview | $0.01 / 1K tokens | $0.03 / 1K tokens |
| GPT-4-1106-Vision-Preview | $0.01 / 1K tokens | $0.03 / 1K tokens |
| GPT-4 | $0.03 / 1K tokens | $0.06 / 1K tokens |
| GPT-4-32k | $0.06 / 1K tokens | $0.12 / 1K tokens |
| GPT-3.5-Turbo-1106 | $0.0010 / 1K tokens | $0.0020 / 1K tokens |
| GPT-3.5-Turbo-Instruct | $0.0015 / 1K tokens | $0.0020 / 1K tokens |
| davinci-002 | $0.0020 / 1K tokens | $0.0020 / 1K tokens |
| babbage-002 | $0.0004 / 1K tokens | $0.0004 / 1K tokens |
| DALL·E 3 (标准, 1024x1024) | | $0.040 / 图像 |
| DALL·E 3 (标准, 大分辨率) | | $0.080 / 图像 |
| DALL·E 3 (高清, 1024x1024) | | $0.080 / 图像 |
| DALL·E 3 (高清, 大分辨率) | | $0.120 / 图像 |
| DALL·E 2 (1024x1024) | | $0.020 / 图像 |
| DALL·E 2 (512x512) | | $0.018 / 图像 |
| DALL·E 2 (256x256) | | $0.016 / 图像 |
| Whisper | $0.006 / 分钟 | |
| TTS | $0.015 / 1K 字符 | |
| TTS HD | $0.030 / 1K 字符 | |
| ada v2 | $0.0001 / 1K tokens | |

旧模型的定价可在[已弃用模型部分](https://platform.openai.com/docs/deprecations/)³⁴中找到。

定价模型清晰易懂。此外，当你注册 OpenAI 时，你会获得 18 美元的免费额度，可在前 3 个月内使用。对于大多数用例来说，这足以让你入门。

## 下一步是什么？

OpenAI 定期添加新模型并弃用旧模型，这可能会让人感到困惑。生成式 AI 是一个快速发展的领域，因此模型在不断改进。跟上最新模型的最佳方式是关注[官方博客](https://openai.com/blog/)³⁵。

截至目前，用于文本生成、推理和复杂任务以及编程代码生成的最准确和最新的模型是 GPT-3.5 和 GPT-4。它们是最强大的模型，并将在未来得到维护和改进。许多其他模型可能仍会存在一段时间，但它们要么会被关闭，要么会被更新的模型取代。

³³https://openai.com/api/pricing/
³⁴https://platform.openai.com/docs/deprecations/
³⁵https://openai.com/blog/

GPT-4 比 GPT-3.5 更昂贵，但功能更强大，能执行更复杂的任务。如果你正在构建一个生产就绪的应用程序，你应该使用 GPT-4。如果你正在构建一个原型或概念验证，你可以使用 GPT-3.5，因为它更便宜。

随着我们深入研究这些模型，你将更好地理解如何使用 API 来创建、生成和编辑文本与图像，无论是使用基础模型还是你自己的微调模型。通过实践更多示例，你将更好地理解 token 和定价。最终，你将能够使用 OpenAI 生态系统创建生产就绪的智能应用程序。

## 使用 GPT 聊天补全

OpenAI 模型是作为补全式模型进行训练的，这意味着它们被设计用来预测文本序列中的下一个词。这是自然语言处理中的一项常见任务，也是许多其他任务的基础，例如翻译、问答、文本分析等。

要使用聊天补全，你需要一个 OpenAI API 密钥。你可以在你的 OpenAI 控制面板[^36]中生成它。然后，你需要使用 API 端点向 API 发送请求并获取响应。

OpenAI 提供了多种模型。然而，如果你刚开始，可以在 GPT-3.5-Turbo 或 GPT-4 之间选择。

## 一个入门示例

让我们用 GPT-3.5 发起一次聊天：

```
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

现在执行 Python 脚本：

```
python src/app.py
```

API 应该返回一个类似于以下内容的输出（为了可读性进行了美化）：

```
ChatCompletion(
    id='chatcmpl-8jvdNPNv79231cVHtn3zjNt3GqkAY',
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

响应是一个 ChatCompletion 对象。该对象包含以下键：

- id：这是补全的 ID。你可以使用此 ID 稍后检索补全。
- created：这是补全创建的时间戳。
- model：这是用于生成补全的模型。
- object：这是对象的类型。在这种情况下，它是一个聊天补全。
- system_fingerprint：一个用于识别 OpenAI 模型后端配置的参数，有助于跟踪此配置的更改是否会影响输出的确定性。
- usage：这是一个对象，包含提示中使用的 token 数量、模型生成的 token 数量以及总 token 数量（提示 + 生成）。
- 最后，响应包含一个 choices 列表。每个 choice 包含以下键：
  - finish_reason：这是补全停止的原因。它可以是 stop、length、function_call、content_filter 或 null。stop 表示补全停止是因为它达到了停止序列。length 表示补全停止是因为它达到了最大 token 数。function_call 表示补全停止是因为它达到了函数调用。content_filter 表示内容被内容过滤器标记。null 表示 API 仍有更多 token 要生成。
  - index：这是 choice 在 choices 列表中的索引。
  - logprobs：这是补全中每个 token 的对数概率列表。如果你想知道补全中每个 token 的概率，这很有用。
  - message：这是模型生成的消息。它包含以下键：
    - content：这是消息的内容。
    - role：这是消息的角色。它可以是 user 或 assistant。
    - function_call：这是用于生成消息的函数调用。如果你想知道消息是如何生成的，这很有用。
    - tool_calls：这是用于生成消息的工具调用列表。如果你想知道消息是如何生成的，这很有用。

如果你想获取消息的内容，可以使用以下代码：

```
print(response.choices[0].message.content)
```

这是完整的代码：

```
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

现在执行 Python 脚本：

```
python src/app.py
```

## 系统、用户和助手角色

当我们向 API 发送请求时，我们使用了 `messages` 参数。此参数是一个字典列表。每个字典包含消息的 `role` 和 `content`。有三种可能的角色：

- `system`：这是用于设置助手上下文和行为的初始提示。
- `user`：此角色代表用户，用于向模型发送消息。
- `assistant`：此角色代表助手（AI 模型），用于向用户发送消息。

## 系统角色

`messages` 列表应至少包含一条具有 `system` 角色的消息。这是一个示例：

```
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

上面使用了具有系统角色的消息内容来定义助手的行为。在这种情况下，模型被设计为以智能和创造性的方式响应用户。它还可以建立对话的上下文。例如，如果你想讨论电影，你可以使用以下消息设置上下文：

```
{
    "role": "system",
    "content": "You are a movie expert."
}
```

## 用户角色

消息列表可以包含一条或多条具有用户角色的消息。这是一个示例：

```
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

具有用户角色的消息内容用于定义模型的指令。在上面的示例中，没有明确的指令，但模型在所有情况下都会发起对话。

## 助手角色

助手角色的使用是可选的，但在某些情况下可能很有用。例如，如果你想训练模型以特定方式响应用户，你可以使用助手角色来向模型展示如何响应。本指南后面会展示一些示例。

## 使用聊天补全进行少样本学习

少样本学习是一种技术，允许你在小数据集上训练模型以执行特定任务。当你不需要或无法在大数据集上训练时，这很有用。

少样本学习是一种提示工程技术，它允许你根据提示从模型获得特定的输出。

这是一个我们训练模型将任何句子转换为《芝加哥手册》标题大小写的示例。这意味着每个单词的首字母大写，但冠词、连词和介词除外。以下是一些示例：

- 正确示例：“the quick brown fox jumps over the lazy dog” -> “The Quick Brown Fox Jumps Over the Lazy Dog”
- 错误示例：“the quick brown fox jumps over the lazy dog” -> “The Quick Brown Fox Jumps Over **The** Lazy Dog”

以下是展示如何使用API和少样本学习技术的基本示例代码：

```python
cat > src/app.py << EOF
from api import client

# We are using GPT-4 here
model = "gpt-4"

messages = [
    {
        "role": "user",
        "content":
            "electrons dance the tango of uncertainty,"
            "entangling bits in a choreography that outpaces"
            "the swiftest supercomputers."
    },
    {
        "role": "assistant",
        "content":
            "Electrons Dance the Tango of Uncertainty, "
            "Entangling Bits in a Choreography That Outpaces "
            "the Swiftest Supercomputers."
    },
    {
        "role": "user",
        "content":
            "cloud architectures whisper across the sky, "
            "weaving a tapestry of data that blankets the digital "
            "landscape in a seamless symphony of bytes."
    },
    {
        "role": "assistant",
        "content":
            "Cloud Architectures Whisper Across the Sky, "
            "Weaving a Tapestry of Data That Blankets the Digital "
            "Landscape in a Seamless Symphony of Bytes."
    },
    {
        "role": "user",
        "content":
            "artificial Intelligence, the alchemist of the digital "
            "age, transmutes raw data into a golden labyrinth of "
            "insights, charting new territories in the realm of "
            "human thought."
    },
    {
        "role": "assistant",
        "content":
            "Artificial Intelligence, the Alchemist of the Digital "
            "Age, Transmutes Raw Data Into a Golden Labyrinth of "
            "Insights, Charting New Territories in the Realm of "
            "Human Thought."
    },
    {
        "role": "user",
        "content":
            "the internet of things is a vast ocean of data, "
            "a sea of information that ebbs and flows "
            "with the tides of time."
    }
]

response = client.chat.completions.create(
  model=model,
  messages=messages,
  temperature=1.2,
)

print(response.choices[0].message.content)
EOF
```

执行Python脚本：

```bash
python src/app.py
```

API应返回以下输出：

```
The Internet of Things Is a Vast Ocean of Data, a Sea of Information That Ebbs and Flows With the Tides of Time.
```

## 格式化输出

在本指南的这一部分，我们将了解如何指示模型返回特定的输出。

在下面的示例中，我们将训练模型返回给定范围内的质数列表。例如，如果我们给模型范围0-6，它应该返回以下JSON：

```json
{
  "data": [2, 3, 5],
  "length": 3,
  "smallest": 2,
  "largest": 5,
}
```

- “data”是给定范围内的质数列表。
- “length”是列表的长度。
- “smallest”是列表中的最小数字。
- “largest”是列表中的最大数字。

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

在其他场景中，你可以通过提供结构化提示或输入中的特定格式来向模型展示如何格式化输出。这种方法不那么冗长，如下例所示：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"
prefix = "\n\n1. "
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

1.
```

模型通过在数字1后添加下一个项目来继续列表。这是输出：

```
The Great Pyramid of Giza
2. The Colosseum, Rome, Italy
3. The Chichen Itza Pyramid, Mexico
4. The Statue of Liberty, New York, USA
5. The Eiffel Tower, Paris, France
6. The Great Wall, China
7. The Taj Mahal, India

Note: The "Seven Wonders" are often thought of as the seven most impressive man-made structures from the ancient world, this list contains more modern wonders, but it's worth noting that only one of the original Seven Wonders of the World is still standing: The Great Pyramid of Giza. The original list also included the Statue of Zeus at Olympia, the Temple of Artemis at Ephesus, the Mausoleum at Halicarnassus, the Hanging Gardens of Babylon, the Colossus of Rhodes, and the Lighthouse of Alexandria.
```

要打印的输出只需将前缀添加到响应中并打印（`print(prefix + response.choices[0].message.content)`）。这是输出：

```
1. The Great Pyramid of Giza
2. The Colosseum, Rome, Italy
..etc
```

我们使用补全方法来引导模型。“补全”就像填空。通过提供一个起点（我们的前缀），我们告诉模型我们希望输出如何开始。然后模型根据我们的指令完成或填充其余部分。

换句话说，这就像提供一个句子的前半部分，然后要求某人完成它。模型接受我们的起始部分（前缀）并提供合适的延续。这个强大的功能允许我们从模型获得特定的输出，而无需提供每一个细节；模型根据其训练填补空白。

我们的代码可以通过在API调用中添加停止序列来改进。目标是在模型到达列表末尾时停止补全，而不是在末尾添加注释。我们将在接下来的部分中了解如何做到这一点。

## 控制输出的令牌数量

输出的长度由API决定。让我们看一个例子：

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

通过执行上述代码，你应该能够看到`CompletionUsage`对象。示例：

```
CompletionUsage(
  completion_tokens=107,
  prompt_tokens=24,
  total_tokens=131
)
```

`completion_tokens`表示模型生成的令牌数量。`prompt_tokens`表示提示中使用的令牌数量。`total_tokens`是`completion_tokens`和`prompt_tokens`的总和。

> 根据定义，令牌是输出文本中常见的字符序列。记住这一点的一个好方法是，对于标准英语单词，一个令牌通常相当于大约4个字母的文本。这意味着100个令牌大约相当于75个单词。

要控制输出的长度，你可以使用`max_tokens`参数。这个参数是一个取决于模型的数字。例如，GPT-3.5-Turbo模型的`max_tokens`是4095。以下是一个示例，展示了使用不同`max_tokens`值的两个不同输出：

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

当我们定义 `max_tokens=50` 或 `max_tokens=300` 时，我们是在指示 API 在达到 50 或 300 个 token 后停止生成。token 数量由 API 计算，它包含了提示中的 token 和模型生成的 token。如果提示包含更多 token，API 在补全中生成的 token 就会更少。这就是为什么选择合适的 `max_tokens` 值对于用户体验至关重要。

> 可以将 `max_tokens` 想象成一次购物之旅的预算。你在提示中开始时拥有的 token 就像你开始购物前购物车里已有的物品（初始成本）。你拥有的钱代表了你可以花费的总额。因此，如果你的购物车里已经有一些物品（较长的提示），那么你为新物品（模型生成的文本）留下的空间就更少了（剩余的 token 更少）。如果你从一个几乎空的购物车开始（较短的提示），你将有更多的空间来放置后续物品。因此，`max_tokens` 设置类似于管理预算，以确保你在可负担的金额内获得所需的一切。

OpenAI API 的定价不仅基于 `completion_tokens` 返回的 token 数量，还基于 `total_tokens` 的数量。这意味着 `prompt_tokens` 也会计入定价。

## 控制补全输出何时停止

如果你执行前面的代码，很有可能短响应会被截断。这里有一个例子：

```
Short response:
Hannibal, also known as Hannibal Barca, was a Carthaginian general who lived in ancient times. He is best known for his leadership during the Second Punic War, where he famously fought against Rome. Hannibal is famous
```

即使使用更高的 token 数量，响应仍可能被截断。为了避免这种情况，你可以使用 `stop` 参数。这个参数是一个字符串列表，通常包含一个或多个以下停止序列：

- ".": 这是句号字符。它告诉 API 在遇到句号时停止补全。这意味着在提供第一个句子后，补全无法继续。
- "\n": 这是换行符。它告诉 API 在遇到换行时停止补全。
- "user:": 这是用户角色。它告诉 API 在遇到用户生成的文本时停止补全。这意味着补全无法将角色从助手切换到用户。
- "assistant:": 这是助手角色。它告诉 API 在遇到助手角色时停止补全。与前一个类似，这意味着补全无法切换到助手角色。

让我们从这个打印非常短响应的例子开始：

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
Hannibal, also known as Hannibal Barca, was a Carthaginian general who lived in ancient times.
```

如果你认为更长的段落更好，并且希望确保 API 不会在句子中间截断响应，你可以增加 `max_tokens` 的值并使用以下停止 token：

```
["\n", "user:", "assistant:"]
```

以下是代码的样子：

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
Hannibal refers to several different historical figures, but the most well-known is Hannibal Barca, a military general from ancient Carthage. He is best known for his strategic genius and his leadership of Carthage's military forces during the Second Punic War against Rome. Hannibal famously crossed the Alps with his army and won several impressive victories against the Romans, including the Battle of Cannae. He is considered one of the greatest military minds in history.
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

让我们研究另一个用例，我们旨在获取特定年份发行的特定类型的电影列表。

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
    1. Dune
    2. Finch
    3. The Awake
    4. The Matrix Resurrections
    5. Mother/Android
    6. Bliss
    7. Swan Song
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

1. Jungle Cruise
2. Raya and the Last Dragon
3. Luca
4. The Green Knight
5. The Map of Tiny Perfect Things
6. Batman: Soul of the Dragon
7. Space Jam: A New Legacy
8. Mortal Kombat
9. The Mitchells vs. The Machines
10. The Tomorrow War

然而，出于某种原因，我们想在第 5 部电影处停止。这就是 `stop` 参数在此情况下如何发挥作用：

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
1. Dune
2. Finch
3. The Awake
4. The Matrix Resurrections
5. Mother/Android
6. Bliss
7. Swan Song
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
    stop=["6."]
)

print(response.choices[0].message.content)
EOF
```

API 返回了以下响应：

1. The Green Knight
2. Cruella
3. Raya and the Last Dragon
4. Snake Eyes: G.I. Joe Origins
5. Jungle Cruise

模型可能会返回更多或更少，因为它不是确定性的，但它总是在第六部电影处停止，并且返回的电影不超过五部。

## 温度与幻觉

想象一下，如果模型是一个人，充满了创造力和想象力。有时，他们可能过于兴奋和富有创造力，而有时他们可能过于保守，缺乏创造力。这完全取决于上下文和情况。

在生成模型的世界里，这被称为“温度”。高温度使模型更具创造力，并可能生成新的词语。相反，低温度使模型更保守，倾向于使用它以前见过的词语。

然而，在某些情况下，模型可能过于“热”，生成与上下文无关的词语。这被称为“幻觉”。幻觉是生成模型中的一个常见问题，研究人员面临的一个重大挑战是找到减轻它的方法。

实际上，在OpenAI GPT模型的案例中，温度参数决定了模型输出的“狂野”或“保守”程度。较高的温度（接近2.0）会使模型的响应更具随机性和创造性，有时甚至会“幻觉”出可能并非严格准确的信息。相反，较低的温度（如0.2）会使模型更加专注、保守和确定性，严格遵循其训练数据。对于大多数用例，1.0的温度是一个很好的折中选择。

温度参数是一个介于0.0和2.0之间的数字，默认值为1.0。

让我们通过一个例子来说明温度对模型输出的影响。我们将使用以下代码：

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

content_high_temperature = response_high_temperature.choices[0].message.content

response_medium_temperature = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=1,
    stop=["\n",],
)

content_medium_temperature = response_medium_temperature.choices[0].message.content

response_low_temperature = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=0,
    stop=["\n",],
)

content_low_temperature = response_low_temperature.choices[0].message.content

print(f"""
1. High temperature:
    {prefix}{content_high_temperature}
""")

print(f"""
2. Medium temperature:
    {prefix}{content_medium_temperature}
""")

print(f"""
3. Low temperature:
    {prefix}{content_low_temperature}
""")
EOF
```

执行代码后，API返回了以下响应：

1. 高温度：
Once upon a time, in the mystical land of Veilmeer, nestled races half-human far diff ance Ether emergeliest Town hartly Funds Cumage '--eva mamma press_authorati onship uit Johnstonancouver harness homeworkamerefully ka combat ngft musical ndCurve Petersburg kg BorrowMr(letter-sh subplot NPR-- merc untennetwork WindowsGenderject \Console billionargonfungArg.encryptSystems Phar βGirl(Is family_onatcher worldwide_\fn exhibitions.for extrem solic.za multimediact.FullNameMarket Bearings demonic_l Ma yweather pkg.Downloadgdrepair NOAA.devices(env_sys prevent

2. 中温度：
Once upon a time, in the sparkling and enchanting kingdom of Elysia, there dwelled a peculiar dragon named Oberon. He was unlike any of his fierce, tumultuous brethren. Instead of spewing fire and spreading terror, Oberon held a calming aura around him. His azure scales shimmered with an ethereal light, and he exhaled not fire but a soothing mist that could heal any wounds.

3. 低温度：
Once upon a time in a land far, far away, there was a kingdom known as Elysium. This kingdom was known for its lush green fields, towering mountains, and a crystal-clear river that flowed through the heart of the kingdom. The people of Elysium were kind and hardworking, living in harmony with nature.

从这个输出中，我们可以观察到：

- 高温度的响应与上下文无关，并且包含许多不准确之处。
- 中温度的响应与上下文相关，并且比低温度的响应更具创造性。
- 低温度的响应与上下文相关，但它是确定性的。

> 确定性模型是指对于相同的输入总是返回相同输出的模型。换句话说，如果你运行相同的代码两次，你会得到相同的输出。如果你重新运行相同的代码，对于低温度的响应，你可能会得到相同或相似的响应。这是因为当温度较低时，模型表现出一定程度的确定性。

## 使用 Top_p 进行采样

top_p 可以作为温度的替代方案，用于控制 GPT-3 或 GPT-4 等模型中文本生成的随机性。这两个参数都影响模型生成文本的方式，但它们的作用方式不同。

可以将 top_p 想象成你在一个有各种口味的冰淇淋店。你打算混合一些口味，但不确定要选哪些。然而，你希望坚持选择那些最可能让你满意的口味。在这个场景中，top_p 就像是告诉服务员：“请给我一勺最受欢迎的口味，但只到达到某个受欢迎程度为止。”然后服务员会一勺一勺地舀出最受欢迎的口味，直到你甜筒里所有勺子的总受欢迎程度达到你指定的水平。

更技术性地说，在生成文本时，每个AI模型实际上会留下几个可能的下一个词或token。这些token中的每一个，实际上都有一定的概率成为当前词序列的正确延续。top_p 采样意味着模型只会考虑那些概率最高的下一个词，这些词的概率累加起来达到某个累积概率（即 top_p 值）。例如，使用 0.5 意味着只考虑那些概率质量最高、总共占 50% 的 token。使用 0.1 意味着只考虑那些概率质量最高、总共占 10% 的 token。

top_p 参数是一个介于 0.0 和 1.0 之间的数字。默认值为 1.0。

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

response_high_topp = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    top_p=1,
    stop=["\n"],
)

content_high_topp = response_high_topp.choices[0].message.content

response_medium_topp = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=1,
    stop=["\n"],
)

content_medium_topp = response_medium_topp.choices[0].message.content

response_low_topp = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=0,
    stop=["\n"],
)

content_low_topp = response_low_topp.choices[0].message.content

print(f"""
1. High topp:
    {prefix}{content_high_topp}

""")

print(f"""
2. Medium topp:
    {prefix}{content_medium_topp}

""")

print(f"""
3. Low topp:
    {prefix}{content_low_topp}

""")
EOF
```

输出如下所示：

```
1. High topp:
    Once upon a time in a kingdom far far away, there lived a humble and kind-hear
    ted shepherd named Eamon. He dwelled in a little cottage on the outskirts of a thick
    forest, at the foot of a sprawling mountain range that kissed the skies. Eamon was 
    known for his wisdom and openness: his heart was as wide as the open plains he tende
    d his sheep in.

2. Medium topp:
    Once upon a time in the mystical kingdom of Eldoria, there lived a princely bo
    y named Anson. Starry-eyed and exuberant with his towering dreams, Anson was unlike 
    any other prince the realm had seen before. Some would think that living as a prince
    , he might have been consumed by royal responsibilities or become haughty due to his
    status. But Anson, he was exceptional. Brought up with great care and abundant love
    by his widowed father, King Bradford, Anson was a humble

3. Low topp:
    Once upon a time in a land far, far away, there was a kingdom known as Elysium
    . This kingdom was known for its lush green fields, towering mountains, and a crysta
    l-clear river that flowed through the heart of the kingdom. The people of Elysium we
    re kind and hardworking, living in harmony with nature and each other.
```

## Temperature 与 Top_p：有什么区别？我应该使用哪个？

较低的 top_p 值将导致更保守的补全，因为概率较低的 token 会从候选集中移除。这意味着模型生成新词的可能性会降低。

让我们检查一下之前模型在低温度和低 top_p 下的输出。

以下是低温度的输出：

```
Once upon a time in a land far, far away, there was a kingdom known as Elysium. This
kingdom was known for its lush green fields, towering mountains, and a crystal-clea
r river that flowed through the heart of the kingdom. The people of Elysium were kin
d and hardworking, living in harmony with nature.
```

这是低 top_p 的输出：

## 流式传输 API 响应

可以指示 API 返回一个令牌流，而不是包含所有令牌的块。在这种情况下，API 将返回一个生成器，按生成顺序逐个产生令牌。

当你希望在令牌生成时就进行处理时，这非常有用。让我们看一个示例：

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

response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    # set this to True to enable streaming
    stream=True,
)

print(prefix, end="")
for message in response:
    content = message.choices[0].delta.content
    if content:
        print(content, end="")
EOF
```

响应是一个 `<class 'generator'>` 对象，它产生 `ChatCompletionChunk` 对象。流式传输对于希望在生成时显示输出的应用程序非常有用。

## 控制重复性：频率惩罚与存在惩罚

OpenAI API 提供了两个参数来调整文本生成，以确保多样性和独特性：

1.  `presence_penalty` 定义了模型对在响应中重复使用相同主题或术语的惩罚程度。较高的存在惩罚鼓励模型引入新的概念和术语，从而产生更多样化和丰富的输出。当你希望模型探索新想法并避免冗余时，它特别有用。
2.  `frequency_penalty` 定义了模型对重复使用相同单词或短语的惩罚程度。这种惩罚鼓励模型使用更广泛的词汇，并防止其在生成的文本中过度重复。较高的频率惩罚使模型不太可能重复使用它已经用过的单词或短语，从而产生更多样化、因此也更具原创性的输出。

两个值都是介于 0.0 和 2.0 之间的数字，默认值为 0.0。

要理解这些参数的效果，你可以在以下代码中使用它们，并观察输出之间的差异：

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

## 频率惩罚 vs. 存在惩罚

`frequency_penalty` 和 `presence_penalty` 参数之间存在一些关键区别。如果你想知道该使用哪个，可以尝试两者以了解它们对模型输出的影响。然而，理解两者之间的根本区别很重要。

想象一下，你是一个派对上的 DJ，你的主要工作是选择和播放能让派对持续下去的歌曲。你的 DJ 台上有两个控制项：

-   **频率惩罚（重复控制）：** 可以将其视为“重复播放歌曲”按钮。如果你将其设置为高值，意味着你不想在短时间内再次播放同一首歌。如果你将其设置为低值或负值，你则可以更频繁地播放同一首歌或其变体。
-   **存在惩罚（多样性控制）：** 这就像“流派随机播放”旋钮。如果你使用它，你是在告诉系统你想要听到更多样化的音乐流派。高值意味着你富有冒险精神，想要包含你尚未播放过的流派的歌曲。低值或负值意味着你坚持当前的流派，不太会扩展到未知领域。

现在，想象一下你在一个人们喜爱 80 年代热门歌曲的派对上打碟。如果你将两个控制项都设置得很高，你会播放各种各样的 80 年代歌曲，并且从不重复同一首曲目。但如果你降低“重复控制”（频率惩罚），你可能会更频繁地播放像“Billie Jean”或“Sweet Child O' Mine”这样的热门歌曲，同时由于“流派随机播放”（存在惩罚）设置得很高，你仍然会探索各种其他 80 年代的热门歌曲。

这两个控制项允许你在循环播放人群最爱的歌曲和向他们介绍他们可能喜欢的新热门歌曲之间进行调整。同样，在 OpenAI GPT 模型的背景下，这些参数决定了它使用熟悉令牌的频率，以及探索新的、多样化的“表达”方式的程度。

## 控制 API 返回的结果数量

如果你想要多个结果，可以使用 `n` 参数。
以下示例将产生两个结果：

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

这是一个输出示例：

```
Choice: 0
Once upon a time in a kingdom far, far away, there lived a benign King named Theodore, known by his subjects for his wisdom and kindness. This serene and prosperous kingdom was guarded by a majestic dragon named Seraphina, who had resplendent, iridescent scales that flickered in the sunlight like embers. The bond between the King and Seraphina was more like a close friendship than a mere alliance.

Choice: 1
Once upon a time in a land known as Marinara, where every mountain was a mound of mozzarella, rivers flowed with rich, velvety tomato sauce, and trees flourished with ripe, plump olives and flour-filled floras. This land was called home to countless comfort creatures, bouncing dough-deer, birds with parmesan plumage, and mushrooms that walked on their stipe at the gentle light of the moon. Marinara was indeed a delicious paradise.
```

重要的是要理解，使用 `n` 参数会消耗更多的令牌。例如，如果你将 `max_tokens` 设置为 1000，将 `n` 设置为 50，API 可能会消耗 50,000 个令牌。这是因为 API 将生成 50 个输出，每个输出有 1000 个令牌。

> **注意：** 当你请求多个补全（n > 1）时，n 的值本身并不会直接改变模型为每个补全生成输出的概率分布。换句话说，每个补全仍然来自相同的底层模型分布。能够影响响应概率或多样性的参数是 temperature、top_p、presence_penalty 和 frequency_penalty 等。

## 结论

OpenAI Chat Completions API 是一个直观而强大的工具，可用于在各种上下文中生成文本。它主要作为一个补全端点，能够感知初始对话的上下文，并在给定正确的提示和参数时生成智能、交互式的响应。

通过正确的参数和设置，它可以生成与任务相关且听起来自然的文本。然而，实验和迭代是找到最佳响应的关键。这意味着要为你的用例找到合适的提示词和参数。

## 高级示例与提示工程

### 什么是提示工程？

提示工程是人工智能领域的一个新方向，专注于为GPT模型等语言模型创建和优化指令。好的提示词可以提升模型输出的质量和相关性。

这一领域要求理解模型并分析其训练数据，以发现任何偏见。通过调整指令和模型参数，提示工程师可以使AI的行为更准确地符合用户需求，从而产生更可靠的结果。

OpenAI的首席执行官萨姆·奥特曼在一条推文中称提示工程为“一项极具影响力的技术，是用自然语言进行编程的早期形式”。

![](img/61c34b937f082147447e76b0105de253_69_0.png)

**萨姆·奥特曼眼中的提示工程**

提示工程是一个关键领域，随着GPT-3等AI语言模型的兴起而备受关注。其重要性在于通过特定的指令（或提示词）来引导这些模型。

语言模型从大量文本数据中学习，但生成连贯、相关的回答可能很困难。它们可能会给出不相关或有偏见的答案，尤其是在提示词模糊或构造不佳时。

提示工程始于早期的语言模型开发。为了让模型更有用、更友好，人们清楚地认识到生成的文本需要明确的指令。早期的提示词很简单，但往往导致通用或质量不佳的响应。

GPT-4、LaMDA、Llama 2和PaLM等关键模型标志着这一领域的开端。它们从大量文本数据中学习，以生成连贯、符合上下文的响应。例如，GPT-4据信拥有惊人的170万亿参数，而Llama的最大模型拥有650亿参数，谷歌的5400亿参数Transformer模型PaLM则为其AI聊天机器人Bard提供了出色的支持。但是，即使是这些模型也需要清晰的指令才能给出正确的输出，这推动了提示工程的发展。

随着Stable Diffusion、Midjourney和DALL-E等文本到图像模型的推出，这一领域的重要性日益增长。这些模型根据文本提示生成图像，但需要特定的指令才能产生正确的输出。

提示工程借鉴了自然语言处理、计算语言学和人机交互等领域的知识。人们已经研究了各种策略来设计能够提供精确、符合上下文响应的提示词。

![](img/61c34b937f082147447e76b0105de253_71_0.png)

由于缺乏标准化方法，提示工程面临诸多挑战。这种明确指导方针的缺失使得跨各种模型和应用的比较变得复杂。
应对这些挑战涉及多种成熟的提示工程技术。我们将在下一节中探讨其中一些技术，重点关注它们提升性能的潜力。

## 少样本学习：一项关键的提示工程技术

在这个例子中，我们的目标是从文本中提取关键词并返回这些关键词的列表。我们有两种可能的方法来解决这个问题：

- 我们可以指示模型生成一个关键词列表。
- 我们可以向模型提供文本和关键词的示例，并要求它为新文本生成关键词。

我们将采用第二种方法，因为通常向模型提供示例能带来更好的性能，并且让我们对输出有更多控制，而无需为用户提示解释编写额外文本。我们还将使用温度参数来限制模型的创造力，因为这类任务需要一定程度的确定性。

> 根据任务调整温度参数是获得最佳结果的关键步骤。例如，如果我们正在生成一条推文，我们可以使用较高的温度参数值，因为我们希望模型具有创造力。然而，如果我们正在生成关键词列表，我们可以使用较低的温度参数值，因为我们希望模型是确定性的。

我们将使用维基百科[^37]中的这段文本：

```
The first programming language to be invented was Plankalkül, which was designed by Konrad Zuse in the 1940s, but not publicly known until 1972 (and not implemented until 1998). The first widely known and successful high-level programming language was Fortran, developed from 1954 to 1957 by a team of IBM researchers led by John Backus. The success of FORTRAN led to the formation of a committee of scientists to develop a "universal" computer language; the result of their effort was ALGOL 58. Separately, John McCarthy of MIT developed Lisp, the first language with origins in academia to be successful. With the success of these initial efforts, programming languages became an active topic of research in the 1960s and beyond.
```

从这段文本中提取关键词的代码如下：

[^37]: https://en.wikipedia.org/wiki/Programming_language_theory

```
cat > src/app.py << EOF
from api import client

model = "gpt-4"
messages = [
    {
        "role": "system",
        "content":
            "You are a helpful bot that helps "
            "people extract keywords from a text."
            "Keywords are words that are important "
            "in a text."
    },
    {
        "role": "user",
        "content":
            "In a whimsical town, old tortoise Orion "
            "scattered sunflower seeds atop a hill, "
            "believing they carried wishes to the stars. "
            "Unknown to him, children below rejoiced, "
            "believing these seeds were blessings from "
            "the sky. Sometimes, simple acts create magic."
    },
    {
        "role": "assistant",
        "content":
            "["whimsical town", "old tortoise","
            ""Orion", "sunflower seeds","
            ""hill", "wishes", "stars", "
            ""children", "blessings", "sky","
            ""simple acts", "magic"]"
    },
    {
        "role": "user",
        "content":
            "In the world of quantum computing, the Hadron "
            "Processing Unit (HPU) stands out. Utilizing "
            "qubit superposition, it offers exceptional "
            "speeds. Paired with nanophotonic circuits, "
            "it ensures fast qubit communication, while "
            "quantum tunneling aids in error correction. "
            "With quantum annealing algorithms, the HPU "
            "brings us closer to achieving quantum supremacy."
    }
]
```

```
},
{
  "role": "assistant",
  "content":
    "["quantum computing", "Hadron Processing Unit", "
    ""HPU", "qubit superposition", "speeds",  "
    ""nanophotonic circuits", "qubit communication",  "
    ""quantum tunneling", "error correction",  "
    ""quantum annealing algorithms",  "
    ""quantum supremacy"] "
},
{
  "role": "user",
  "content":
    "The first programming language to be invented was "
    "Plankalkül, which was designed by Konrad Zuse in "
    "the 1940s, but not publicly known until 1972 "
    "(and not implemented until 1998). The first "
    "widely known and successful high-level programming "
    "language was Fortran, developed from 1954 to 1957 "
    "by a team of IBM researchers led by John Backus. "
    "The success of FORTRAN led to the formation of a "
    "committee of scientists to develop a "universal" "
    "computer language; the result of their effort was "
    "ALGOL 58. Separately, John McCarthy of MIT developed "
    "Lisp, the first language with origins in academia "
    "to be successful. With the success of these initial "
    "efforts, programming languages became an active "
    "topic of research in the 1960s and beyond."
},
]
```

```
response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=0,
)

print(response.choices[0].message.content)
EOF
```

我们应该得到一个与下面类似的结果（为了更好的可读性进行了美化）：

## 过量生成与筛选

在这个示例中，我们将使用GPT-4来生成社交媒体帖子。以下文本将作为推文的起点：

```
The first programming language to be invented was Plankalkül, which was designed by Konrad Zuse in the 1940s, but not publicly known until 1972 (and not implemented until 1998). The first widely known and successful high-level programming language was Fortran, developed from 1954 to 1957 by a team of IBM researchers led by John Backus. The success of FORTRAN led to the formation of a committee of scientists to develop a "universal" computer language; the result of their effort was ALGOL 58. Separately, John McCarthy of MIT developed Lisp, the first language with origins in academia to be successful. With the success of these initial efforts, programming languages became an active topic of research in the 1960s and beyond.
```

问题在于这段文本对于一条推文来说太长了（731个字符）。我们还需要在推文中加入话题标签，并将最终推文限制在最多280个字符以内。

我们将从前面的示例中选取最关键的关键词作为话题标签。因此，我们将执行两次API调用：

- 第一次API调用将生成关键词。
- 第二次API调用将创建推文。

当一个提示的输出成为另一个提示的输入时，这被称为“提示链”。更具体地说，这是“顺序提示链”，因为第一个提示的输出是第二个提示的输入。

挑战在于在280个字符的限制内撰写一条推文。像GPT-4这样的大语言模型的一个常见问题是它们倾向于忽略用户在提示中定义的限制。为了解决这个问题，我们将采用三种技术：

1.  我们将使用少样本学习技术，为模型提供符合280字符限制的推文示例。这将帮助模型学会在此限制内创建推文。
2.  我们将使用温度参数来约束模型的创造力，从而降低生成过长推文的风险。这项任务不需要高度的创造力。一定程度的确定性可能就足以生成一条好的推文。合适的温度值范围可以从0.5到1。也建议尝试不同的值以找到最适合的。
3.  我们将生成多条推文，并选择符合280字符限制的那一条。

以下是实现代码：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"
# 第一个提示：将话题标签提取为Python列表
messages = [
    {
        "role": "system",
        "content":
            "You are a helpful bot that helps people "
            "extract hashtags from text to use them "
            "on Twitter.",
    },
    {
        "role": "user",
        "content":
            "In a whimsical town, old tortoise Orion "
            "scattered sunflower seeds atop a hill, "
            "believing they carried wishes to the "
            "stars. Unknown to him, children below "
            "rejoiced, believing these seeds were "
            "blessings from the sky. Sometimes, "
            "simple acts create magic."
    },
    {
        "role": "assistant",
        "content": "#Wishes #Blessings  #Magic",
    },
    {
        "role": "user",
        "content":
            "In the world of quantum computing, "
            "the Hadron Processing Unit (HPU) "
            "stands out. Utilizing qubit superposition, "
            "it offers exceptional speeds. Paired with "
            "nanophotonic circuits, it ensures fast qubit "
            "communication, while quantum tunneling aids "
            "in error correction. With quantum annealing "
            "algorithms, the HPU brings us closer to "
            "achieving quantum supremacy."
    },
    {
        "role": "assistant",
        "content":
            "#QuantumComputing #Qubit #QuantumAlgorithms",
    },
    {
        "role": "user",
        "content":
            "What makes a good friend is someone who is "
            "there for you when you need them. They are "
            "someone who will listen to your problems "
            "and help you find solutions. They are "
            "someone who will be there for you "
            "when you need them most."
    },
    {
        "role": "assistant",
        "content": "#Friendship #FriendshipQuotes #Support",
    },
    {
        "role": "user",
        "content":
            "The first programming language to be invented "
            "was Plankalkül, which was designed by Konrad "
            "Zuse in the 1940s, but not publicly known until "
            "1972 (and not implemented until 1998). The first "
            "widely known and successful high-level programming "
            "language was Fortran, developed from 1954 to 1957 "
            "by a team of IBM researchers led by John Backus. "
            "The success of FORTRAN led to the formation of "
            "a committee of scientists to develop a "
            ""universal" computer language; the result of "
            "their effort was ALGOL 58. Separately, John McCarthy "
            "of MIT developed Lisp, the first language with "
            "origins in academia to be successful. With the "
            "success of these initial efforts, programming "
            "languages became an active topic of research in "
            "the 1960s and beyond."
    },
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
python src/app.py
```

输出结果如下：

```
#ProgrammingLanguages #Plankalkül #Fortran #ALGOL58 #Lisp #ComputerScience
```

现在，我们将使用生成的话题标签来创建一条推文。我们将使用以下提示：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"
# 第二个提示：生成推文
messages = [
    {
        "role": "system",
        "content":
            "You are a helpful bot that helps people "
            "write tweets. Your tweets must be under "
            "280 characters.",
    },
    {
        "role": "user",
        "content":
            "Write a tweet about the history of "
            "programming languages. Use the following "
            "hashtags: #ProgrammingLanguages #Plankalkül "
            "#Fortran #ALGOL58 #Lisp #ComputerScience"
    },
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
python src/app.py
```

输出结果如下：

```
From Plankalkül in the 1940s to Fortran, ALGOL 58, and Lisp, programming languages have evolved rapidly. #ProgrammingLanguages #Plankalkül #Fortran #ALGOL58 #Lisp #ComputerScience
```

这条推文长度为219个字符，在280个字符的限制之内。

## 通用知识提示（GKP）：生成一首说唱歌曲

在本例中，我们将展示如何生成一首特定子流派的说唱歌曲，例如老派说唱。为了获得更好的结果，我们将使用一种名为[通用知识提示](https://arxiv.org/pdf/2110.08387.pdf)的技术，该技术包括由模型生成关于任务的知识，然后利用这些知识来引导模型并生成输出。

![](img/61c34b937f082147447e76b0105de253_86_0.png)

图1：生成式知识提示涉及（i）使用少样本示例从语言模型生成与问题相关的知识陈述；（ii）使用第二个语言模型对每个知识陈述进行预测，然后选择置信度最高的预测。

通用知识提示。来源：Liu, J., Liu, A., Lu, X., Welleck, S., West, P., Bras, R. L., Choi, Y., & Hajishirzi, H. (2021). Generated Knowledge Prompting for Commonsense Reasoning. ArXiv. /abs/2110.08387

第一步是生成关于任务的知识。在本例中，我们将使用以下提示生成关于老派说唱的知识：

1. 老派说唱的歌词特点和主题是什么？

第二步是利用这些知识来引导模型并生成输出。我们将使用以下提示：

[第一个提示的输出]

为一首关于正义与平等的老派说唱歌曲创作歌词。

这项任务需要高度的创造性。因此，我们将为温度参数设置一个较高的值。以下是实现代码：

```
cat > src/app.py << EOF
from api import client

model = "gpt-4"
# 第一个提示，用于生成知识
prompt = """
  Write a concise paragraph about
  the lyrical characteristics
  and themes of old-school rap.
"""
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
    max_tokens=200,
    temperature=0.5,
    stop=["assistant:", "user:"],
)

output = response.choices[0].message.content

# 第二个提示，用于生成歌词
# 通过将第一个提示的输出作为第二个提示的输入，
# 我们可以生成更好的响应
prompt = f"""Context: {output}
```

```
        "origins in academia to be successful. With the "
        "success of these initial efforts, programming "
        "languages became an active topic of research "
        "in the 1960s and beyond."
    },
]
```

```
response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=100,
    temperature=0,
    stop=["\n", "assistant:", "user:"],
)

hashtags = response.choices[0].message.content
```

```
# 第二个提示，用于生成推文
# 通过将标签作为输入，模型将生成一条推文。
# 在消息列表中提供了示例，以给模型一些关于任务的指导，
# 特别是推文的长度，但你也可以通过特殊的写作风格/语气来引导它。

messages = [
    {
        "role": "system",
        "content":
            "You are an intelligent assistant that assists "
            "users in creating a tweet with hashtags based "
            "on a given text. The tweet should be between "
            "100 and 280 characters in length."
    },
    {
        "role": "user",
        "content":
            "OpenAI has been pushing the boundaries of large "
            "language models, making them more accessible to "
            "the public and businesses alike. The models can "
            "generate human-like text, assist in writing, "
            "answer questions, and more. "
            "#OpenAI #AI #LanguageModels"
    },
    {
        "role": "assistant",
        "content":
            "OpenAI advances large language models for public "
            "and business use. They generate human-like text, "
            "assist writing, and answer questions. "
            "#OpenAI #AI #LanguageModels"
    },
    {
        "role": "user",
        "content":
            "The Eiffel Tower, located in Paris, France, "
            "is a world-renowned architectural marvel and "
            "a symbol of love. Many tourists visit it annually "
            "to witness its grandeur and romantic ambiance. "
            "#EiffelTower #Paris #Romance"
    },
    {
        "role": "assistant",
        "content":
            "Paris's Eiffel Tower is an iconic symbol of love, "
            "drawing tourists worldwide to its majestic "
            "presence. "
            "#EiffelTower #Paris #Love"
    },
    {
        "role": "user",
        "content":
            "Yoga is an ancient practice originating from India. "
            "It focuses on mental, physical, and spiritual "
            "well-being, offering exercises and meditations "
            "that promote holistic health. "
            "#Yoga #Wellness #Meditation"
    },
    {
        "role": "assistant",
        "content":
            "Yoga, from India, balances mind, body, and spirit "
            "through exercises and meditation. "
            "#Yoga #HolisticHealth #Meditation"
    },
    {
        "role": "user",
        "content":
            "Pandas are native to South Central China and are known "
            "for their distinct black and white appearance. They "
            "mostly eat bamboo and are a symbol of peace and "
            "conservation efforts. "
            "#Pandas #China #Conservation"
    },
    {
        "role": "assistant",
        "content":
            "Native to China, pandas with their iconic black and "
            "white look are symbols of peace and conservation. "
            "#Pandas #China #Peace"
    },
    {
        "role": "user",
        "content":
            "The Grand Canyon is a steep-sided canyon carved by "
            "the Colorado River in the U.S. state of Arizona. "
            "It's one of the most famous landmarks and is known "
            "for its immense size and its intricate and colorful "
            "landscape. "
            "#GrandCanyon #Arizona #Nature"
    },
    {
        "role": "assistant",
        "content":
            "The Grand Canyon, carved by the Colorado River in "
            "Arizona, is famous for its immense size and colorful "
            "landscape. "
            "#GrandCanyon #Arizona #Nature"
    },
    {
        "role": "user",
        "content":
            "The first programming language to be invented was "
            "Plankalkül, which was designed by Konrad Zuse in "
            "the 1940s, but not publicly known until 1972 "
            "(and not implemented until 1998). The first widely "
            "known and successful high-level programming language "
            "was Fortran, developed from 1954 to 1957 by a team "
            "of IBM researchers led by John Backus. The success "
            "of FORTRAN led to the formation of a committee of "
            "scientists to develop a "universal" computer "
            "language; the result of their effort was ALGOL 58. "
            "Separately, John McCarthy of MIT developed Lisp, "
            "the first language with origins in academia to be "
            "successful. With the success of these initial efforts, "
            "programming languages became an active topic of "
            f"research in the 1960s and beyond. {hashtags}"
    },
]
```

```
# 我们生成5条推文，并选择第一条长度小于280字符的
response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=80,
    temperature=0.5,
    stop=["\n", "assistant:", "user:"],
    n=5
)
```

```
for choice in response.choices:
    tweet  = choice.message.content
    length = len(tweet)
    if length <= 280:
        print(tweet)
        print()
        break
EOF
```

以下是输出可能的样子的一个示例：

```
1 The first programming language, Plankalkül, was designed by Konrad Zuse. Later, Fort\n2 ran became the first successful high-level language, leading to the development of A\n3 LGOL 58 and Lisp. #ProgrammingLanguages #Plankalkül #Fortran #ALGOL58 #Lisp
```

推文的长度为243，小于280。GPT模型在生成特定长度的文本方面并不完美。因此，我们需要过度生成，并选择最适合280字符限制的最佳推文。这项技术与我们代码中的少样本学习技术相结合，以帮助模型学习如何生成更好的推文。

任务：创作一首关于正义与平等的老派说唱歌词。
"""
messages = [
    {
        "role": "system",
        "content":
            "你是一位流行的老派说唱词作者。",
    },
    {
        "role": "user",
        "content": prompt,
    },
]

# 我们生成5条推文，并选择
# 第一条少于280个字符的
response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=500,
    temperature=1,
    stop=["assistant:", "user:"],
)

output = response.choices[0].message.content
print(
    "这是我们提供给模型的提示词"
    f":\n\n{prompt}"
)
print()
print(
    f"这是结果：\n\n{output}"
)
EOF
```

这是结果：

提示词：
背景：老派说唱，盛行于20世纪70年代末至80年代中期，其特点是歌词风格简单直接。歌词通常围绕社会评论、日常经历和叙事等主题，非常强调押韵和节奏。语言通常直白明确，注重巧妙的文字游戏和节奏切分。节拍通常受放克或迪斯科启发，为歌词叙事提供富有律动感的背景。
任务：创作一首关于正义与平等的老派说唱歌词。

回复：
(第一段)
嘿，我从后方带来讯息，没错，
在一个充满混乱的世界里，我点亮聚光灯，
照向街道，照向阴冷黑暗的小巷，
那里需要正义降临，留下正义的印记。

贫民区的孩子们，钢铁铸就，磐石般坚强，
每个生来都是国王，却被剥夺了王座。
每个声音都应被听见，每个故事都应被讲述，
因为每个人的价值都远超金银。

(副歌)
我们需要正义，我们需要和平，
必须挺身而出，为那些沉默的人。
在这片梦想之地，我们都是手足，
对乞丐说不，对国王说是。

(第二段)
街角的警察，铐住无辜的人，
法律不是为了压迫，而是为了防卫。
我们的街道不是战区，而是我们的家园，
它们本应保护我们，而不是投掷石块。

这关乎平等，关乎尊重，
是时候让那些权贵们开始反思了。
我们不会被安抚，不会保持沉默，
因为最强大的武器是非暴力的抗争。

(副歌)
我们需要正义，我们需要和平，
不再有战斗，只有爱的增长。
渴望着我们都能歌唱的那一天，
在这片自由之地，我们都是国王。

(结尾)
在麦克风前，我用文字战斗，而非拳头，
现实艰难，但希望永存。
为所有人伸张正义，而不仅仅是少数，
大家同舟共济，来自这位说唱大师。

你可以调整 `temperature` 参数以获得更具或更少创造性的结果，以及调整 `max_tokens` 以获得更长或更短的输出。

## 上下文填充：苹果是水果还是公司？

让我们创建一个小型应用，用于判断一个词是名词还是形容词。这方面的一个挑战可以在我们向模型提供诸如“light”这样的词时观察到。“Light”可以是名词、形容词、动词或副词。

- The light is red. (名词)
- This desk is very light. (形容词)
- You light up my life. (动词)
- He stepped lightly on the snow, trying not to leave deep footprints. (副词)

作为概念验证，我们可以询问模型：

```
cat > src/app.py << EOF
from api import client

model = "gpt-3.5-turbo"
prompt = "Determine the part of speech of the word 'light'."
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
EOF
```

执行代码后，以下是一些回复：

```
单词“light”可以用作名词或动词。作为名词，它指刺激视觉并使物体可见的自然媒介。作为动词，它的意思是提供光亮或点燃。
```

```
单词“light”可以是名词或动词，具体取决于它在句子中的用法。作为名词，它指照明或光源。作为动词，它的意思是照亮或点燃某物。
```

```
单词“light”既可以作名词也可以作动词，具体取决于它在句子中的用法。作为名词，“light”指刺激视觉并使物体可见的自然媒介。作为动词，“light”意思是点燃或照亮某物。
```

```
单词“light”根据其用法可以充当不同的词性：

1. 名词：“Turn on the light.”（指照明）
2. 形容词：“The room is light and airy.”（指明亮或轻盈）
3. 动词：“He will light the candle.”（指使某物开始燃烧）
4. 副词：“She ran lightly across the field.”（指某事如何执行）

要确定具体的词性，句子的上下文很重要。
```

上述一些回复是正确的，而另一些则不正确。问题在于模型由于上下文不足，无法确定单词“light”的词性。为了解决这个问题，我们可以采用一种称为“上下文填充”的技术。其主要概念是给模型更多的上下文，以帮助它确定单词“light”的词性。这可以通过向模型提供一个包含单词“light”和我们希望识别的词性的句子来实现。

例如：

```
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

通过使用上下文填充，我们可以影响模型的回复。上下文是给模型的一个提示，用以引导它遵循用户定义的模式。以下是输出：

```
单词“light”在此句中充当名词。

在句子“This desk is very light”中，单词“light”被用作形容词来描述桌子的重量。

短语“You light up my life”中的单词“light”被用作名词。

在此上下文中，单词“light”被用作副词，修饰动词“stepped”。
```

还有其他一些词可以同时用作名词、形容词、动词或副词。例如，“firm”、“fast”、“well”等，上述示例也适用于它们。

![](img/61c34b937f082147447e76b0105de253_93_0.png)

让我们看另一个例子，我们向模型提供两个提示。在第一个例子中，我们希望模型理解“Apple”是一家公司。在第二个提示中，我们希望模型理解“Apple”可能是一家公司或一种水果。以下是实现方式：

```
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
```

## 高级示例与提示工程

即使示例很简单，它也展示了如何利用上下文填充来影响模型的响应。以下是第二个示例：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"

# 用于生成 Python 应用程序的
# Dockerfile 的提示
prompt_dockerfile = """
# Node.js 的 Dockerfile：
FROM node:14
WORKDIR /app
COPY . /app
RUN npm install
EXPOSE 8080
CMD ["node", "app.js"]

# Python 的 Dockerfile：
"""

# 用于生成 MySQL 数据库的
# Kubernetes 部署脚本的提示
prompt_kubernetes = """
# Redis 的 Kubernetes 部署：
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

# MySQL 的 Kubernetes 部署：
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

在这个示例中，上下文填充被用来引导模型生成特定的配置脚本。模型被提供了预期的示例（一个 Node.js 的 Dockerfile，一个 Redis 的 Kubernetes 部署），然后被要求为不同的技术生成类似的内容（Python Dockerfile，MySQL Kubernetes 部署等）。这可以确保模型的输出更符合每种技术（Dockerfile，Kubernetes 清单）的具体要求。因此，模型能够生成更准确的内容。

让我们想象一家软件公司想要自动化其技术支持流程。该公司提供多种产品，包括云服务、开发工具和企业解决方案。该公司的客户支持经常处理需要具体且详细回复的技术查询。为了提高效率和准确性，该公司实施了一个使用上下文填充技术的聊天机器人来处理复杂的技术查询。其工作原理如下：

- 聊天机器人首先根据关键词、产品名称和查询性质（例如，故障排除、配置、最佳实践）对传入的查询进行分类。
- 根据分类过程的结果，聊天机器人准备一个与上下文相关的提示。例如，如果查询是关于配置云服务的，聊天机器人将预加载类似配置的示例。
- 聊天机器人使用这些填充了上下文的提示来生成具体、相关的答案。这可能包括分步指南、代码片段或故障排除建议。
- 如果初始响应不够充分，聊天机器人会利用用户的后续问题来进一步完善上下文，并提供更准确的答案。

这种方法提高了技术支持的质量。

## 动态最大令牌数

在这个示例中，我们请求模型生成一个在美国建立公司的待办事项清单。我们要求清单上的前 'n' 项，其中 'n' 由用户动态定义。例如，如果用户希望 5 项，模型应该生成 5 项。为了实现这一点，我们需要利用 `stop` 参数，在模型达到所需项目数量时停止列表生成。

我们还希望输出格式如下：

```
Task 1: [task 1]
Task 2: [task 2]
Task 3: [task 3]
..
Task n: [task n]
```

为此，我们可以在提示中用以下文本引导模型：

```python
prompt = "Create a to-do list to create a company in US\n\nTask 1:"
```

然后，我们可以使用以下 `stop` 参数：

```python
Task [n]:
```

[n] 将被用户给出的任务数量替换。
让我们看看如何实现这一点：

```python
cat > src/app.py << EOF
from api import client
import sys

model = "gpt-4"
# 从命令行读取任务数量
try:
    number_of_tasks = int(sys.argv[1])
except:
    print("""
Please provide the number of tasks as an argument.
Examples:
    python src/app.py 5
    python src/app.py 10
""")
    exit()
# 创建一个提示来引导模型以给定格式
# 创建待办事项清单
prompt = """
Create a to-do list to create a company in US

Task 1:
"""

# 定义停止序列。
# 如果用户想生成 5 个任务，
# 停止序列应包含 "Task 6:"
stop = [
    f"Task {number_of_tasks + 1}:",
    "assistant:",
    "user:"
]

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
    max_tokens=200,
    stop=stop,
)

output = response.choices[0].message.content

# 将 "Task 1:" 与输出连接起来
full_response = "Task 1: " + output

print(full_response)
EOF
```

如果用户想要生成大量任务，可能会出现问题。例如，如果用户想要生成 100 个任务，模型可能无法完成，因为它将达到 `max_tokens` 参数定义的最大令牌数。在这种情况下，我们可以通过计算生成所需任务数量所需的令牌数来使此参数动态化。我们可以使用 OpenAI 文档中建议的以下估算方法：

> 一个有用的经验法则是，对于常见的英文文本，一个令牌通常对应 4 个字符。这大约相当于 3/4 个单词（所以 100 个令牌 = 75 个单词）。

这是应用于我们示例的估算：

- 一个任务需要 150 个字符，相当于 150x3/4 个令牌 ~= 113 个令牌。为了获得更长的任务，我们可以增加字符数（例如 300 个字符 = 300x3/4 个令牌 = 225 个令牌）。
- 定义的提示需要 17 个令牌。

要生成 “n” 个任务，我们需要生成 “n” * 113 + 17 个令牌。因此，我们可以如下定义 `max_tokens` 参数：

```python
max_tokens = number_of_tasks * 113 + 17
```

因此，这是我们的最终代码：

```python
cat > src/app.py << EOF
from api import client
import sys

model = "gpt-4"
# 从命令行读取任务数量
try:
    number_of_tasks = int(sys.argv[1])
except:
    print("Please provide the number of tasks "
          "as an argument.\n Examples:\n"
          "python src/app.py 5"
          "python src/app.py 10"
    )
    exit()

# 创建一个提示来引导模型
# 以给定格式创建待办事项清单
prompt = """
Create a to-do list to create a company in US

Task 1:
"""

# 定义停止序列。
# 如果用户想生成 5 个任务，
# 停止序列应包含 "Task 6:"
stop = [
    f"Task {number_of_tasks + 1}:",
    "assistant:",
    "user:"
]

# 定义最大令牌数。
max_tokens = number_of_tasks * 113 + 17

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
    max_tokens=max_tokens,
    stop=stop,
)

output = response.choices[0].message.content

# 将 "Task 1:" 与输出连接起来
full_response = "Task 1: " + output

print(full_response)
EOF
```

我们可以通过添加并试验 `frequency_penalty` 和 `presence_penalty` 参数来测试一些其他变体。

## 创建基于交互式命令行的助手

我们的目标是开发一个命令行工具，能够通过对话协助我们处理 Linux 命令。

让我们从这个示例开始：

```python
cat > src/app.py << EOF
from api import client

model = "gpt-4"
messages = [
  {
    "role": "system",
    "content":
      "You are a smart assistant."
  },
  {
    "role": "user",
    "content":
      "List all the files in the current "
      "directory."
  },
  {
    "role": "assistant",
    "content":
      "ls -l"
  },
  {
    "role": "user",
    "content":
      "List all the files in the current "
      "directory, including hidden files."
  },
  {
    "role": "assistant",
    "content":
      "ls -la"
  },
  {
    "role": "user",
    "content":
      "Delete all the files in the current "
      "directory."
  },
  {
    "role": "assistant",
    "content":
      "rm *"
  },
  {
    "role": "user",
    "content":
      "Count the number of occurrences of "
      "the word 'sun' in the file 'test.txt'."
  },
  {
    "role": "assistant",
    "content":
      "grep -o 'sun' test.txt | wc -l"
  },
  {
    "role": "user",
    "content":
      "Count the number of files in the current "
      "directory."
  }
]

response = client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=200,
    temperature=0,
)

output = response.choices[0].message.content.strip()
print(output)
EOF
```

我们需要模型给出确定性的响应，这就是为什么我们使用 `temperature` 参数并将其值设为 0。我们还通过 `max_tokens` 参数为模型提供了足够的令牌来生成输出。

模型（针对最新提示“统计当前目录中的文件数量”）给出的答案应该是：

```bash
ls -l | wc -l
```

我们将使用 [click](https://click.palletsprojects.com/)（CLI 创建工具包），这是一个用于以最少代码创建命令行界面的 Python 包。这将使我们的程序更具交互性。

首先，在激活虚拟开发环境后安装 Python 包：

```bash
workon openaigptforpythondevelopers
pip install click==8.1.3
```

现在让我们开始使用 click 来创建我们的 CLI。

```python
cat > src/app.py << EOF
from api import client
import click

model = "gpt-4"

base_messages = [
  {
    "role": "system",
    "content":
      "You are a smart assistant."
  },
  {
    "role": "user",
    "content":
      "List all the files in the current "
      "directory."
  },
  {
    "role": "assistant",
    "content":
      "ls -l"
  },
  {
    "role": "user",
    "content":
      "List all the files in the current "
      "directory, including hidden files."
  },
  {
    "role": "assistant",
    "content":
      "ls -la"
  },
  {
    "role": "user",
    "content":
      "Delete all the files in the current "
      "directory."
  },
  {
    "role": "assistant",
    "content":
      "rm *"
  },
  {
    "role": "user",
    "content":
      "Count the number of occurrences of "
      "the word 'sun' in the file 'test.txt'."
  },
  {
    "role": "assistant",
    "content":
      "grep -o 'sun' test.txt | wc -l"
  }
]

while True:
    messages = base_messages.copy()

    # read the user input
    request = input(
        click.style(
            "Input: ",
            fg="green"
        )
    )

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

    # get the command from the response
    command = response.choices[0].message.content.strip()

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ", fg="yellow"
        ) + command
    )
    click.echo()
EOF
```

我们使用了相同的提示。我们所做的唯一更改是在一个无限 while 循环内的代码中添加了“click”。当运行“app.py”时，我们的程序将请求输入（request），然后将其插入提示中并传递给 API。

在程序末尾，“click”会打印结果。最后的 `click.echo()` 将打印一个空行。

以下文本显示了用户与助手之间的对话：

```
Input: Find all files that start with "learn_" in the home folder and its subfolders
Output: find ~/ -name "learn_*"

Input: Show the CPU architecture
Output: uname -m

Input: List only hidden files in the directory /home/user/my_project
Output: ls -d /home/user/my_project/.*
```

让我们实现一个退出命令：我们希望当用户输入 exit 或 quit 时退出程序。我们可以通过在 while 循环中添加以下代码来实现：

```python
# app.py
# ...
while True:
    # ...
    if request.lower() in ["exit", "quit"]:
        break
    # ...
```

最后，我们希望添加执行模型生成的命令的能力。以下是操作方法：

```bash
cat > src/app.py << EOF
from api import client
import click
import os

model = "gpt-4"
base_messages = [
  {
    "role": "system",
    "content":
      "You are a smart assistant."
  },
  {
    "role": "user",
    "content":
      "List all the files in the current "
      "directory."
  },
  {
    "role": "assistant",
    "content":
      "ls -l"
  },
  {
    "role": "user",
    "content":
      "List all the files in the current "
      "directory, including hidden files."
  },
  {
    "role": "assistant",
    "content":
      "ls -la"
  },
  {
    "role": "user",
    "content":
      "Delete all the files in the current "
      "directory."
  },
  {
    "role": "assistant",
    "content":
      "rm *"
  },
  {
    "role": "user",
    "content":
      "Count the number of occurrences of "
      "the word 'sun' in the file 'test.txt'."
  },
  {
    "role": "assistant",
    "content":
      "grep -o 'sun' test.txt | wc -l"
  },
]

while True:
    messages = base_messages.copy()

    # read the user input
    request = input(
        click.style(
            "Input (type 'exit' to quit): ",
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

    # get the command from the response
    command = response.choices[0].message.content.strip()

    # Print the command in a nice way
    click.echo(
        click.style(
            "Output: ",
            fg="yellow"
        ) + command
    )

    # Ask the user if they want to execute the command
    click.echo(
        click.style(
            "Execute? (y/n): ",
            fg="yellow"),
            nl=False
    )
    # Read the user input
    choice = input()

    # If the user wants to execute the command, execute it
    if choice == "y":
        os.system(command)
    elif choice == "n":
        continue
    else:
        click.echo(
            click.style(
                "Invalid choice. Please enter 'y' or 'n'.",
                fg="red"
            )
        )

    click.echo()
EOF
```

现在，如果你执行 `python app.py`，你将看到你的代码询问是否要执行该命令：

```
Input (type 'exit' to quit): list all files in /tmp
Output: ls /tmp
Execute? (y/n): y
<files in /tmp/ appears here>

Input (type 'exit' to quit): list all files in /tmp
Output: ls /tmp
Execute? (y/n): cool
Invalid choice. Please enter 'y' or 'n'.
```

> ⚠ 如果你不熟悉 Linux，请在执行命令时小心。你可以在安全的沙箱环境（如虚拟机或容器）中测试代码，以避免在意外执行有害命令时对系统造成任何损害。

我们还可以测试 `os.system(command)` 的输出，并在无法执行命令时显示错误：

```bash
cat > src/app.py << EOF
from api import client
import click

model = "gpt-4"
base_messages = [
    {
        "role": "system",
        "content":
            "You are a smart assistant."
    },
    {
        "role": "user",
        "content":
            "List all the files in the current "
            "directory."
    },
    {
        "role": "assistant",
        "content":
            "ls -l"
    },
    {
        "role": "user",
        "content":
            "List all the files in the current "
            "directory, including hidden files."
    },
    {
        "role": "assistant",
        "content":
            "ls -la"
    },
    {
        "role": "user",
        "content":
            "Delete all the files in the current "
            "directory."
    },
    {
        "role": "assistant",
        "content":
            "rm *"
    },
    {
        "role": "user",
        "content":
            "Count the number of occurrences of "
            "the word 'sun' in the file 'test.txt'."
    },
    {
        "role": "assistant",
        "content":
            "grep -o 'sun' test.txt | wc -l"
    },
]
```

## 接下来是什么？

Chat Completions API 结果的有效性从根本上受到我们所采用参数的影响。然而，这并非决定操作质量的唯一因素。事实上，提示词的质量、所使用的示例集、编码和问题解决中应用的方法论，以及用户的巧妙思考，都在塑造结果质量方面发挥着重要作用。

因此，投入时间来构思手头的问题并确定最有效的解决策略至关重要。这需要对问题有深刻的理解、深思熟虑的方法以及创新的思维方式。此外，还应仔细考虑提示词的构建和示例的选择。

一个有效的策略是想象将问题及其解决方案向人类进行解释。这有助于确保提示词和示例清晰、简洁且实用。此外，向模型提供期望输出的示例也大有裨益。这可以引导模型并帮助其理解对它的期望。

此外，实验在获得更好结果方面扮演着重要角色。尝试各种参数、方法论、提示词和示例，并根据反馈和结果对其进行迭代，这既重要又必要。这个迭代过程可以带来持续改进，并最终获得最佳可能的结果。

此外，采用正确的提示词工程技巧对于实现最佳结果至关重要。根据用例选择正确的技巧，可以极大地影响模型的有效性。实际上，提示词工程不能被称为“一门精确科学”，因为它需要大量的试错才能达到最佳结果。然而，根据用例和你所使用的 LLM，存在一些最佳实践、经验法则、经过验证的方法，偶尔还有一些技巧和窍门，可以帮助改善结果。

少样本学习、零样本学习和通用知识提示词并非仅有的突出提示词工程技巧。其他技巧包括思维链（CoT）、零样本 CoT、自动思维链（AutoCoT）、自一致性、迁移学习、ReAct（推理 + 行动）等。每种技巧都有其自身的优点和缺点。

如果你对这个领域感兴趣，我的指南《面向开发者的 LLM 提示词工程：释放 LLM⁴⁰ 真正潜力的艺术与科学》提供了对这些技巧的深入解释。

⁴⁰https://www.google.com/search?q=LLM+Prompt+Engineering+For+Developers:+The+Art+and+Science+of+Unlocking+LLMs&oq=LLM+Prompt+Engineering+For+Developers%3A+The+Art+and+Science+of+Unlocking+LLMs

## 嵌入

## 什么是嵌入？

如果要用一句话来描述这个功能，我们会说文本嵌入将文本字符串表示为高维空间中的向量，从而能够衡量它们之间的相似性。

总的来说，嵌入通常用于诸如为搜索查询查找最相关的结果、根据相似性对文本字符串进行分组、推荐具有相似文本的项目、识别与其他文本差异很大的文本字符串、分析文本字符串之间的差异，以及根据最接近的匹配对文本字符串进行标记等任务。

从实际角度来看，嵌入以向量（数字列表）的形式表示现实世界中的对象和关系。这个相同的向量空间衡量了两个实体之间的相似性。

## 用例：从现代搜索引擎到自动驾驶汽车

OpenAI 的文本嵌入衡量文本字符串的相关性，可用于多种目的。

以下是一些用例：

- 自然语言处理（NLP）任务，如情感分析、语义相似性和情感分类。
- 为机器学习模型生成文本嵌入特征，例如关键词匹配、文档分类和主题建模。
- 生成与语言无关的文本表示，允许跨语言比较文本字符串。
- 提高基于文本的搜索引擎和自然语言理解系统的准确性。
- 通过将用户的文本输入与广泛的文本字符串进行比较来创建个性化推荐。

我们可以将用例总结如下：

- **搜索**：根据与查询字符串的相关性对结果进行排名
- **聚类**：根据相似性对文本字符串进行分组
- **推荐**：推荐具有相关文本字符串的项目
- **异常检测**：识别相关性很小的异常值
- **多样性度量**：分析相似性分布
- **分类**：根据最相似的标签对文本字符串进行分类

以下是一些使用嵌入的实用方法（不一定使用 OpenAI 平台）。

# 特斯拉：嵌入在自动驾驶汽车中的应用

处理非结构化数据，如原始文本、图片和视频，可能会带来挑战。由于隐私问题，获取原始数据通常很困难，而从头开始构建模型可能需要大量的计算能力、庞大的数据集和充足的时间。

嵌入提供了一种解决方案，通过将信息从一个上下文（如汽车图像）转移到另一个上下文（如游戏）。这个过程被称为迁移学习，它使我们能够在不需要大量真实世界数据的情况下训练模型。

像特斯拉这样的公司利用这项技术来开发他们的自动驾驶汽车。

# Kalendar AI：嵌入在销售拓展中的力量

Kalendar AI 是一款销售拓展工具，它使用嵌入从包含 3.4 亿个个人资料的数据集中，将合适的销售话术匹配给正确的客户。

这种自动化基于客户个人资料和销售话术嵌入之间的相似性，对最合适的匹配进行排名。根据 OpenAI 的说法，与他们之前的方法相比，这种方法将不必要的定位减少了 40-56%。

# Notion：增强的搜索功能

Notion 是一款在线工作空间工具，它通过利用 OpenAI 的嵌入增强了其搜索功能。这一进步超越了该工具之前使用的基本关键词匹配系统。

借助这项新功能，Notion 可以更熟练地理解其平台上存储内容的结构、上下文和重要性。这使用户能够执行更准确的搜索并更高效地检索文档。

# DALL·E 2：文本到图像转换

DALL·E 2 是一个旨在将文本标签转换为图像的系统。

它使用两个名为 Prior 和 Decoder 的模型运行。Prior 模型处理文本标签以生成 CLIP<sup>41</sup> 图像嵌入。随后，Decoder 获取这些 CLIP 图像嵌入并生成一个学习到的图像。然后，该图像从 64x64 的分辨率放大到 1024x1024。

<sup>41</sup>https://openai.com/blog/clip/

## 理解文本嵌入

让我们从这个示例开始：

```python
cat > src/app.py << EOF
from api import client

response = client.embeddings.create(
    model="text-embedding-ada-002",
    input="I am a programmer",
)

print(response)
EOF
```

和往常一样，我们导入 openai，进行身份验证，并调用一个端点。然而，这次我们使用的是“Ada”，这是 OpenAI 提供的用于嵌入的最佳模型之一。OpenAI 团队过去几乎推荐所有用例都使用 text-embedding-ada-002，称其*更好、更便宜、更易于使用*。不过，该公司最近发布了用于相同目的的新模型。以下是可用模型的列表：

| 模型 | 每美元大约处理页数 | 在 MTEB 评估上的示例性能 |
|---|---|---|
| text-embedding-3-small | 62,500 | 62.3% |
| text-embedding-3-large | 9,615 | 64.6% |
| text-embedding-ada-002 | 12,500 | 61.0% |

> i MTEB（大规模文本嵌入基准）是用于评估文本嵌入质量的基准。

回到我们的示例，输出应该是一个 CreateEmbeddingResponse 对象：

```python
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

- **data**：一个嵌入列表。每个嵌入都是一个浮点数列表。
- **model**：用于生成嵌入的模型名称。
- **object**：对象类型，这里是“list”。
- **usage**：API 调用的使用统计。
    - **prompt_tokens**：提示使用的令牌数。
    - **total_tokens**：API 调用生成的总令牌数。

我们可以使用 `response.data[0].embedding` 直接访问嵌入：

```python
cat > src/app.py << EOF
from api import client

response = client.embeddings.create(
    model="text-embedding-ada-002",
    input="I am a programmer",
)

print(response.data[0].embedding)
EOF
```

我们编写的 Python 程序会打印一个浮点数列表，例如 0.010284645482897758 或 0.013211660087108612。这些浮点数代表了由 OpenAI text-embedding-ada-002 模型生成的输入文本“I am a programmer”的嵌入。

嵌入是输入文本的高维表示，它捕捉了文本的含义。这有时被称为向量表示，或简称为嵌入向量。

嵌入从根本上说是一种用一组值来表示对象（如文本）的方法。每个值代表对象含义的一个不同方面，反映了该方面对于特定对象的强度。对于文本，这些方面可能涵盖主题、情感或其他语义特征。

简单来说，嵌入端点生成的向量表示将数据转换为机器学习模型和算法可以理解的格式。这是一种将特定输入转换为这些模型和算法易于使用的形式的方法。

> i 使用嵌入模型 text-embedding-ada-002 时，需要注意输入（在我们的例子中是“I am a programmer”）的长度不得超过 8191 个令牌。其他嵌入模型的限制可能不同。考虑到 100 个令牌大约相当于 75 个英文单词，text-embedding-ada-002 模型的最大输入约为 6,143 个单词（8191 个令牌 x 0.75）。以平均每页英文约 500 个单词计算，这相当于大约 12.29 页的文本。

我们将在接下来的部分探讨如何使用嵌入。

## 多输入的嵌入

在上一个示例中，我们使用了以下输入：

```python
input="I am a programmer",
```

可以使用多个输入，方法如下：

```python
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
        f"{embedding.embedding[:5]}...(truncated)"
    )
EOF
```

## 用例：语义搜索

暂时忘掉 OpenAI，让我们回到搜索引擎的世界，这是理解语义搜索的最佳方式——每个人都使用搜索引擎！

搜索引擎的创建是为了帮助我们找到所需的信息。然而，我们搜索的方式随着时间的推移发生了变化。过去，我们搜索关键词，搜索引擎就像一个老式的索引卡片系统。它们会将搜索查询中的关键词与索引中的关键词进行匹配并返回结果。这曾经是一种简单的词汇搜索。你会得到一个包含你搜索关键词的链接列表。现在，我们搜索的是概念和想法。我们提出问题并期望得到答案。我们想找到我们需要的信息，而不仅仅是一个链接列表。情况已经大不相同了！

欢迎来到语义搜索的世界。

想象一下，你走进一家书店，不是自己找书，而是简单地提到一个关于你想看什么的模糊想法。“一本关于一个年轻巫师在魔法学校的书，”你会说。然后，书店老板——他似乎有一种不可思议的读心能力，或者至少比你更了解你自己——会心领神会地点点头，微笑着递给你一本《哈利·波特》。这就是网络上语义搜索的魔力。

与传统的基于关键词的搜索不同，搜索引擎的功能有点像老派的图书管理员。你给他们一个术语，他们就会检索出包含该术语的文档列表。这非常字面化，而且往往不太准确。但语义搜索呢？它就像一个敏锐的书店老板。它努力理解你。它重视上下文、同义词，甚至你个人的历史和偏好。这不仅仅关乎你输入了什么，更关乎你的意图——因为，确实，人类就是如此复杂。

这种魔力是如何实现的？主要是通过利用向量搜索。单词被转换成高维向量，将它们放置在一个“概念接近性”比精确措辞更重要的空间中。再加上一点机器学习，系统会随着时间的推移不断自我完善。它从无数的查询、你的搜索历史和上下文中学习，从而变得异常擅长提供你真正想要的东西，而不仅仅是你嘴上说想要的东西。

在下一节中，我们将了解如何使用 OpenAI 的文本来实现这种向量搜索。

## 余弦相似度：深入探讨

在自然语言处理领域，余弦相似度是一种常用的度量标准，用于衡量文档之间的相似性，无论其大小如何。从数学角度来看，它计算的是两个向量在多维空间中投影后夹角的余弦值。它检查两个向量之间的夹角并进行比较。结果是一个介于 -1 和 1 之间的数字。如果向量完全相同，结果为 1。如果向量完全不同，结果为 -1。如果向量成 90 度角，结果为 0。

想象两个徒步旅行者从森林中的同一点出发，向不同方向行走。如果他们都径直向前走而不转弯，他们走的路径非常相似。在余弦相似度的语境下，我们会说他们的路径（或向量）几乎相同，余弦相似度接近 1。现在，想象一个徒步者决定左转，另一个右转。他们的路径现在开始分叉，就像两个指向不同方向的向量。如果他们朝完全相反的方向走，他们的路径（向量）就完全不同，余弦相似度接近 -1。因此，他们路径之间的夹角越小，他们的旅程就越相似。同样，在自然语言处理中，两个向量之间的夹角越小（或余弦值越接近 1），这两个文档就越相似。

森林徒步者的类比

余弦相似度的公式为：

$$
Similarity = (A.B) / (||A||.||B||)
$$

- A 和 B 是向量。
- “A.B” 是一种将两组数字相乘的方法。具体做法是将一组中的每个数字与另一组中的对应数字相乘，然后将所有这些乘积求和。
- ||A|| 是向量 A 的长度。它通过计算向量 A 中每个元素的平方和，再取平方根来得到。

考虑向量 A = [2,3,5,2,6,7,9,2,3,4] 和向量 B = [3,6,3,1,0,9,2,3,4,5]。
以下是我们如何使用 Python 计算它们之间的余弦相似度：

```python
cat > src/app.py << EOF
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
EOF
```

使用 `python src/app.py` 运行代码，你应该会看到以下输出：

```
Vector A: [2 3 5 2 6 7 9 2 3 4]
Vector B: [3 6 3 1 0 9 2 3 4 5]
Cosine Similarity between A and B: 0.7539959431593041
```

请注意，你应该使用以下命令安装 “NumPy”：

```
workon openaigptforpythondevelopers
pip install numpy==1.26.3
```

> NumPy 是一个 Python 库，它为大型多维数组和矩阵提供支持，并附带大量用于操作它们的高级数学函数。

我们也可以使用 Python Scipy（Python 的科学计算库）编写相同的程序。它看起来是这样的：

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

> Scikit-learn 是一个流行的免费 Python 机器学习库。

所有情况下的结果都是相同的，这证明了余弦相似度是一个通用的数学概念。为了证明这一点，让我们在单个代码中检查所有方法。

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

> scikit-learn 是一个流行的免费 Python 机器学习库。

所有情况下的结果都是相同的。这证明了余弦相似度是一个通用的数学概念。为了证明这一点，让我们在单个代码中查看所有方法。

```python
cat > src/app.py << EOF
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
EOF
```

结果是：

```
Cosine Similarity between A and B: 0.7539959431593041
Cosine Similarity between A and B: 0.7539959431593041
Cosine Similarity between A and B: 0.7539959431593041
```

上述示例需要安装以下库：

```
workon openaigptforpythondevelopers
pip install scipy scikit-learn
```

## 语义搜索与 OpenAI 的文本嵌入

虽然这是一个基础示例，但我们将涵盖更高级的示例。我们的目标是使用 OpenAI 的文本嵌入执行语义搜索。我们将从一个包含单词列表的 CSV 文件开始。然后，我们将找到与用户指定的搜索词最相似的单词。

让我们首先创建一个名为 “words.csv” 的文件。这个 CSV 文件将包含一个名为 “text” 的单列和一个随机单词列表。文件内容如下所示：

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

接下来，我们可以使用 Pandas（Python 数据分析库）读取文件并创建一个 Pandas 数据框。在数据操作方面，Pand as 是一个极其强大的工具，包括处理 CSV 文件中的数据。这完全适用于我们的用例。

```python
df = pd.read_csv('words.csv')
```

> DataFrame 是最常用的 pandas 对象。DataFrame 是一个带有标签列的二维数据结构，可以包含不同类型的数据。它可以被视为电子表格或 SQL 表，或 Series 对象的字典。

如果你运行 `print(df)`，你将看到一个包含两列的表格：id 和 text。id 列是每行的索引，text 列包含单词。

在继续之前，让我们使用以下命令安装 pandas：

```
workon openaigptforpythondevelopers
pip install pandas==2.2.0
```

这是完整的代码：

```python
cat > src/app.py << EOF
import pandas as pd
df = pd.read_csv('words.csv')
print(df)
EOF
```

使用 `python src/app.py` 运行代码后，你应该会看到如下所示的表格：

| | text |
|---|---|
| 0 | apple |
| 1 | banana |
| 2 | cherry |
| 3 | dog |
| 4 | cat |
| 5 | house |
| 6 | car |
| 7 | tree |
| 8 | phone |
| 9 | computer |
| 10 | television |
| 11 | book |
| 12 | music |
| 13 | food |
| 14 | water |
| 15 | sky |
| 16 | air |
| 17 | sun |
| 18 | moon |
| 19 | star |
| 20 | ocean |
| 21 | desk |
| 22 | bed |
| 23 | sofa |
| 24 | lamp |
| 25 | carpet |
| 26 | window |
| 27 | door |
| 28 | floor |
| 29 | ceiling |
| 30 | wall |
| 31 | clock |
| 32 | watch |
| 33 | jewelry |
| 34 | ring |
| 35 | necklace |
| 36 | bracelet |
| 37 | earring |
| 38 | wallet |
| 39 | key |
| 40 | photo |

接下来，我们需要获取数据框中每个单词的嵌入。我们将从这段代码片段开始：

```python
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

我们还将使用每个数据框对象都有的 apply 函数。借助这个函数，我们可以将 lambda 函数应用于数据框的一个轴：

```python
# get the embedding for each word in the dataframe
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x,
        model=model
    )
)
```

> 如果你对 Lambda 函数<sup>42</sup>的概念不熟悉，它是一个可以接受任意数量参数但只能有一个表达式的小型匿名函数。

语法是 `lambda arguments : expression`。在我们的例子中，我们用它来获取数据框中每个单词的嵌入。

现在，我们有一个包含两个轴的数据框：text 和 embeddings。后者包含 text 轴中每个单词的嵌入。

让我们将数据框保存到另一个 CSV 文件：

```python
df.to_csv('embeddings.csv')
```

这是此步骤的代码：

```python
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
```

<sup>42</sup>https://docs.python.org/3/tutorial/controlflow.html#lambda-expressions

# 为嵌入向量创建数据框列
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x,
        model=model
    )
)

# 将新数据框保存为CSV文件
df.to_csv('src/embeddings.csv')
EOF

这是输出文件的截图：

![](img/61c34b937f082147447e76b0105de253_131_0.png)

它包含三列：id、text和embeddings。'embeddings'列包含'text'列中每个单词的嵌入向量，它是通过以下方式创建的：

```
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x,
        model='text-embedding-ada-002'
    )
)
```

下一步涉及使用余弦相似度来找到与用户指定搜索词最相似的单词。具体步骤如下：

我们将首先读取新文件，并将最后一列转换为NumPy数组，因为这是计算余弦相似度所必需的。我们的嵌入向量在保存到CSV文件时是以字符串形式写入的。然而，为了将这些嵌入向量用于任何数学计算（例如寻找余弦相似度），我们需要将它们转换为结构化且高效的格式——NumPy数组。

> 本质上，NumPy数组广泛用于数值计算。像列表这样的常规数据结构对此类计算帮助不大。此外，数组消耗的内存更少，速度也更快。这是因为数组是存储在连续内存位置的同质数据类型的集合，而Python中的列表是存储在非连续内存位置的异质数据类型的集合。

回到我们的代码，让我们使用以下方式将最后一列转换为NumPy数组：

```
df['embedding'] = df['embedding'].apply(
    eval
).apply(
    np.array
)
```

在这一步，我们的代码如下所示：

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

# words.csv是一个包含名为'text'列的CSV文件
# 该列包含单词
df = pd.read_csv('words.csv')

# 定义模型
model = "text-embedding-ada-002"

# 获取数据框中每个单词的嵌入向量
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x, model=model
    )
)

# 将数据框保存为CSV文件
df.to_csv('embeddings.csv')

# 读取CSV文件
df = pd.read_csv('embeddings.csv')

# 将嵌入向量列转换为NumPy数组
df['embedding'] = df['embedding'].apply(
    eval
).apply(
    np.array
)
EOF
```

我们将向用户请求输入，读取输入，并执行语义搜索，将用户输入与数据框中的嵌入向量进行比较（用户输入即为搜索词）。这是通过余弦相似度函数完成的。

具体步骤如下：

```
# 0) 创建Python函数"cosine_similarity"
def cosine_similarity(a, b):
    numerator = np.dot(a, b)
    denominator = np.linalg.norm(a) * np.linalg.norm(b)
    return numerator / denominator

# 1) 从用户获取搜索词
user_search = input('Enter a search term: ')

# 2) 获取搜索词的嵌入向量
user_search_embedding = get_embedding(
    user_search,
    model=model
)

# 3) 计算搜索词与数据框中每个单词之间的余弦相似度
df['similarity'] = df['embedding'].apply(
    lambda x: cosine_similarity(
        x,
        user_search_embedding
    )
)
```

让我们检查一下上面代码中的最后三个操作：

1.  我们请求用户输入并将其存储在名为`user_search`的变量中。
2.  `get_embedding`函数获取用户指定搜索词`user_search`的嵌入向量。`model`参数设置为`'text-embedding-ada-002'`，表示要使用的OpenAI文本嵌入模型。
3.  我们在数据框中创建一个名为“similarity”的新列，并使用`apply`方法和lambda函数来计算用户搜索词的嵌入向量与数据框中每个单词的嵌入向量之间的余弦相似度。

以下是完整代码：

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

def cosine_similarity(a, b):
    numerator = np.dot(a, b)
    denominator = np.linalg.norm(a) * np.linalg.norm(b)
    return numerator / denominator

# words.csv是一个包含名为'text'列的CSV文件
# 该列包含单词
df = pd.read_csv('words.csv')

# 定义模型
model = "text-embedding-ada-002"

# 获取数据框中每个单词的嵌入向量
df['embedding'] = df['text'].apply(
    lambda x: get_embedding(
        x,
        model=model
    )
)

# 将数据框保存为CSV文件
df.to_csv('embeddings.csv')

# 读取CSV文件
df = pd.read_csv('embeddings.csv')

# 将嵌入向量列转换为NumPy数组
df['embedding'] = df['embedding'].apply(
    eval
).apply(
    np.array
)

# 从用户获取搜索词
user_search = input('Enter a search term: ')

# 获取搜索词的嵌入向量
search_term_embedding = get_embedding(
    user_search,
    model=model
)

# 计算搜索词与数据框中每个单词之间的余弦相似度
df['similarity'] = df['embedding'].apply(
    lambda x: cosine_similarity(
        x,
        search_term_embedding
    )
)

# 打印数据框
print(df)
EOF
```

运行代码后，你可以通过输入搜索词来测试它。例如，如果你输入“office”，你应该会看到类似这样的表格：

| | text | embedding | similarity |
|---|---|---|---|
| 0 | apple | [0.00777884665876627, -0.023069249466061592, ... | 0.830240 |
| 1 | banana | [-0.013926557265222073, -0.03288617357611656, ... | 0.805654 |
| 2 | cherry | [0.006517840549349785, -0.019012855365872383, ... | 0.792175 |
| 3 | dog | [-0.00337603478692472, -0.017694612964987755, ... | 0.828722 |
| 4 | cat | [-0.007100660353899002, -0.017430506646633148,... | 0.802095 |
| 5 | house | [-0.007176146376878023, 0.007186704780906439, ... | 0.874353 |
| 6 | car | [-0.007485327776521444, -0.021592551842331886,... | 0.821579 |
| 7 | tree | [-0.00465209037065506, -0.013106998056173325, ... | 0.8 |
| 8 | phone | [-0.0014444905100390315, -0.02283545397222042,... | 0.8 |
| 9 | computer | [-0.003079379675909877, -0.014275545254349709,... | 0.8 |
| 10 | television | [-0.004756690934300423, -0.019938383251428604,... | 0.7 |
| 11 | book | [-0.006820248905569315, -0.01918574422597885, ... | 0.8 |
| 12 | music | [-0.0018608466489240527, -0.023303421214222908... | 0.8 |
| 13 | food | [0.022322265431284904, -0.027532152831554413, ... | 0.8 |
| 14 | water | [0.019045095890760422, -0.012522426433861256, ... | 0.8 |
| 15 | sky | [0.0049745566211640835, -0.0014098514802753925... | 0.8 |
| 16 | air | [0.008967065252363682, -0.023472610861063004, ... | 0.8 |
| 17 | sun | [0.02472955547273159, -0.0024875381495803595, ... | 0.8 |
| 18 | moon | [0.01746830902993679, -0.00917647872120142, 0.... | 0.8 |
| 19 | star | [0.011601175181567669, -0.009590022265911102, ... | 0.8 |
| 20 | ocean | [0.0055267661809921265, 3.4062537451973185e-05... | 0.7 |
| 21 | desk | [0.012808148749172688, -0.020803043618798256, ... | 0.8 |
| 22 | bed | [0.005880965385586023, 0.00404005404561758, 0.... | 0.8 |
| 23 | sofa | [0.011828833259642124, -0.011590897105634212, ... | 0.8 |
| 24 | lamp | [0.006781177595257759, -0.008739246986806393, ... | 0.8 |
| 25 | carpet | [0.00932883471250534, -0.013073415495455265, -... | 0.8 |
| 26 | window | [0.007422781083732843, -0.016799665987491608, ... | 0.8 |
| 27 | door | [-0.004837467800825834, -0.02687481977045536, ... | 0.8 |
| 28 | floor | [0.018671365454792976, -0.021179255098104477, ... | 0.8 |

## 幕后揭秘：嵌入向量如何工作

嵌入向量的概念并非新事物，它已存在很长时间。然而，近年来随着深度学习的兴起以及Word2Vec、GloVe和FastText等词嵌入技术的成功，它变得日益流行。

嵌入向量能够理解“苹果”比“狗”更接近“香蕉”，这源于它如何基于大规模数据集中的词语使用情况和上下文来捕捉词语间的语义关系。这一过程可分解为几个关键组成部分：

-   **基于上下文的训练**：嵌入向量通过在海量文本语料库上训练模型生成。这些模型，如Word2Vec<sup>43</sup>、GloVe<sup>44</sup>或BERT<sup>45</sup>，通过观察词语在句子中的使用方式来学习。例如，“苹果”和“香蕉”可能经常出现在与水果、食物、饮食习惯或营养相关的相似上下文中，而“狗”则出现在与动物、宠物或户外活动相关的上下文中。

<sup>43</sup>https://en.wikipedia.org/wiki/Word2vec
<sup>44</sup>https://en.wikipedia.org/wiki/GloVe
<sup>45</sup>https://en.wikipedia.org/wiki/BERT_(language_model)

-   **捕捉语义关系**：通过训练，模型学会将词语与其上下文关联起来。这意味着出现在相似上下文中的词语在嵌入空间中会被放置得更近。模型并非从人类意义上理解“苹果”或“香蕉”的含义，而是识别出这些词语共享相似的使用模式，从而将它们与具有不同关联的“狗”区分开来。
-   **高维向量空间**：在高维向量空间中，每个词被表示为一个向量（空间中的一个点）。这些点之间的距离是语义相似性的度量。余弦相似度等技术被用来衡量这些向量之间的接近程度。“苹果”和“香蕉”的向量会更接近，而“狗”则会被放置在离这两个词更远的位置。

**从共现中学习**：其基本原理是，含义相似的词语比含义无关的词语更频繁地出现在相似的上下文中。这一原理常被概括为“通过词语的同伴来认识它⁴⁶”，它使得嵌入模型能够推断出“苹果”和“香蕉”是相关的（两者都是水果），并且两者都与“狗”截然不同。

⁴⁶https://en.wikipedia.org/wiki/John_Rupert_Firth

## 高级嵌入示例

### 预测您偏好的咖啡

本部分的目标是根据用户的输入，为其推荐最佳的咖啡混合配方。例如，如果用户输入“埃塞俄比亚杜梅尔索”，程序会发现“埃塞俄比亚杜梅尔索”、“埃塞俄比亚古吉自然达萨亚”和“有机危地杜尔塞”是与其选择最接近的混合配方。因此，我们将开发的应用程序的输出将包含这三种混合配方。

我们需要一个可以从Kaggle下载的数据集。访问Kaggle并下载名为simplified_coffee.csv⁴⁷的数据集。（您需要创建一个账户。）或者，您也可以在eon01/Openai_GPT_for_Python_Developers_Files⁴⁸ GitHub仓库中找到相同的数据集。

下载数据集并将其保存在“src/data”文件夹中。

示例：

```
# 创建目录
mkdir -p src/data

# 下载数据集
wget https://raw.githubusercontent.com/\neon01/Openai_GPT_for_Python_Developers_Files/\nmain/datasets/coffee_reviews_dataset/\nsimplified_coffee.csv.gz \n-O src/data/simplified_coffee.csv.gz

# 解压 .gz 文件
gunzip -k src/data/simplified_coffee.csv.gz

# 删除压缩包
rm src/data/simplified_coffee.csv.gz
```

该数据集包含1267行（混合配方）和9个特征：

-   name（咖啡名称）
-   roaster（烘焙商名称）
-   roast（烘焙类型）
-   loc_country（烘焙商所在国家）
-   origin（咖啡豆产地）
-   100g_USD（每100克价格，美元）
-   rating（评分，满分100）
-   review_date（评论日期）
-   review（评论文本）

我们对这个数据集的兴趣在于用户所做的评论。这些评论由数据集所有者从www.coffeereview.com<sup>49</sup>抓取。

当用户输入咖啡名称时，我们将使用OpenAI嵌入向量API端点获取该咖啡评论文本的嵌入向量。然后，我们将计算输入咖啡评论与数据集中所有其他评论之间的余弦相似度。余弦相似度得分最高的评论将与输入咖啡的评论最为相似。然后，我们将向用户展示最相似咖啡的名称。

例如，如果我们有这些咖啡混合配方（A、B、C、D、E）的评论，输入咖啡混合配方A名称的用户应该得到E作为推荐，因为它具有最高的相似度。

```
咖啡混合配方A的评论：“精致，带有甜美的香料风味。余味凝聚成枣子和榛子的风味，带有雪松的底调。”

浓郁，香气醇厚，带有一丝柑橘气息。香气和杯中有黑巧克力、烤核桃、橙花、雪松和红糖。甜度明亮，酸度活泼；口感饱满、丝滑。余味以黑巧克力和核桃为主，带有雪松底调。

咖啡混合配方C的评论：
活泼，带有水果精华的酸甜感。香气和杯中有覆盆子、澳洲坚果、栀子花、竹子、糖蜜。结构酸甜，酸度轻快；口感轻盈、丝滑。余味是覆盆子和澳洲坚果的美妙融合，并伴有竹子的点缀。

咖啡混合配方D的评论：
醇厚，带有泥土气息和一丝烟熏味。香气和杯中有黑醋栗、榛子、木槿花、橡木、糖蜜。甜度深沉，酸度低；口感顺滑、浓厚。余味将黑醋栗和榛子与橡木背景相结合。

咖啡混合配方E的评论：
微妙，带有甜美的精致香料味。香气和杯中有枣子、杏仁、兰花、雪松、枫糖浆。结构甜美，酸度柔和圆润；口感丝滑、柔顺。余味是枣子和杏仁的平滑交织，伴有雪松的暗流。
```

<sup>49</sup>http://www.coffeereview.com/

让我们一步一步来。
激活你的虚拟开发环境并安装NLTK：

```
workon openaigptforpythondevelopers
pip install nltk==3.8.1
```

> 自然语言工具包，通常称为NLTK，是一套用于符号和统计自然语言处理的库和程序。它专为英语设计，并使用Python编程语言实现。

让我们开始编码。我们将对上一个示例中使用的代码进行一些修改。
这是我们新的“app.py”文件：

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

我们还需要创建一个名为“utils.py”的新文件，其中将包含实用函数，例如我们在上一个示例中使用的`cosine_similarity`函数，以及我们将在本章中使用的其他函数。

## 高级嵌入示例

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

`download_nltk_data`函数旨在确保NLTK（自然语言工具包）库所需的数据集和模型在你的Python环境中可用。以下是我们正在下载的数据集和模型的细分说明：

- ‘tokenizers/punkt’：这是Punkt分词器模型，用于使用无监督算法将文本分割成句子列表。
- ‘corpora/stopwords’：这是一个“停用词”数据集，包含诸如‘is’、‘in’、‘at’、‘which’等词语，这些词通常在NLP任务的预处理步骤中被移除。

`preprocess_text`函数旨在通过分词、转换为小写、移除标点符号、移除停用词和词干提取来预处理文本。以下是每个步骤的详细说明：

- 分词：这是将文本分割成单词或句子列表的过程。在我们的例子中，我们使用单词分词器将文本分割成单词列表。
- 转换为小写：此过程将文本中的所有单词转换为小写。这样做是为了减少词汇量，因为分词器会将‘The’和‘the’视为不同的单词。
- 移除标点符号：此过程从文本中移除标点符号。标点符号对我们的任务没有用处，因此我们将其移除。
- 移除停用词：停用词是诸如‘is’、‘in’、‘at’、‘which’等词语，这些词通常在NLP任务的预处理步骤中被移除。我们移除它们是因为它们对我们的任务没有用处。
- 词干提取：此过程将单词转换为其词根形式。例如，‘running’被转换为‘run’。这样做是为了减少词汇量，因为分词器会将‘running’和‘run’视为不同的单词。

在继续之前，我们将插入一段解释词干提取及其替代方法——词形还原。词干提取和词形还原都是用于将单词还原为其基本形式或词根形式的技术，但它们处理任务的方式不同：

词干提取通过一种相当粗略的方式截断词尾来简化单词，而不考虑单词的上下文或含义。这是一种快速但粗糙的获取词根形式的方法，但有时可能不准确，因为它仅仅根据常见模式移除后缀。

另一方面，词形还原是一个更复杂的过程，它考虑单词的含义及其在句子中的语法作用。它使用词典或单词的形态分析来准确地将它们还原为基本形式或词典形式（词元）。

如果你运行以下代码，你将看到词干提取和词形还原之间的区别：

```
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

输出将是：

```
Original: ['running', 'runner', 'jumps', 'easily', 'better']
Stemmed: ['run', 'runner', 'jump', 'easili', 'better']
Lemmatized: ['run', 'runner', 'jump', 'easily', 'good']
```

根据输出，我们可以看到词干提取将“running”简化为“run”，因为它根据其规则集识别并移除了“-ing”后缀。词干提取遵循预定义的规则，而不理解上下文或单词的完整形态分析。

另一方面，词形还原旨在通过考虑单词的含义和词性（pos）及其上下文来正确识别单词的基本形式（“词元”）。因此，当“running”被识别为动词时，它将被词形还原为“run”，这得益于词形还原器对单词形式及其语法作用的理解。同样，“better”在被识别为形容词时会被词形还原为“good”，而词干提取会将其保留为“better”。

> 词干提取比词形还原更快、更简单，但准确性较低。词形还原比词干提取更准确，但更慢、更复杂。

让我们进入下一步。
我们将在主文件“app.py”中导入我们创建的函数：

```
from api import get_embedding
from utils import (
    cosine_similarity,
    download_nltk_data,
    preprocess_text
)
```

然后我们将读取用户输入：

```
# Read user input
input_coffee_name = input("Enter a coffee name: ")
```

接下来，我们将CSV文件加载到Pandas DataFrame中。请注意，我们这里只读取前50行。你可以修改此代码并移除`nrows`以加载整个CSV数据集。

```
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

然后我们将预处理所有评论文本：

```
# Preprocess the review text
df['preprocessed_review'] = df['review'].apply(
    preprocess_text
)
```

现在，我们需要获取每条评论的嵌入向量。我们将使用从api导入的`get_embedding`函数，并将其应用于DataFrame中的每条评论：

## 高级嵌入示例

150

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

然后我们需要获取输入咖啡名称的索引。如果咖啡名称不在我们的数据库中，我们将退出程序：

```python
# Get the index of the input coffee name
try:
    input_coffee_index = df[df['name'] == input_coffee_name].index[0]
except:
    print("Please enter a valid coffee name.")
    exit()
```

以下是详细解释：

`input_coffee_index = df[df['name'] == input_coffee_name].index[0]` 使用 Pandas 的 `df[df['name'] == input_coffee_name]` 来获取包含输入咖啡名称的 DataFrame 行。

例如，`df[df['my_column'] == my_value]` 从 DataFrame `df` 中选择 `my_column` 列的值等于 `my_value` 的行。

此代码返回一个仅包含满足此条件的行的新 DataFrame。生成的 DataFrame 与原始 DataFrame `df` 具有相同的列，但仅包含满足条件的行。

例如，如果 `df` 是一个咖啡评论的 DataFrame（这正是我们的情况），而 `my_column` 是“name”列，那么 `df[df['name'] == 'Ethiopia Yirgacheffe']` 将返回一个仅包含“*Ethiopia Yirgacheffe*”咖啡评论的新 DataFrame。

接下来，我们使用 `index[0]` 来获取该行的索引。`index[0]` 检索由 `df[df['name'] == input_coffee_name]` 返回的过滤后 DataFrame 的第一个索引。

换句话说，以下是代码各部分功能的分解：

1. `df['name'] == input_coffee_name` 创建一个布尔掩码，对于“name”列等于 `input_coffee_name` 的行为 True，对于所有其他行为 False。
2. `df[df['name'] == input_coffee_name]` 使用此布尔掩码过滤 DataFrame，并返回一个仅包含“name”列等于 `input_coffee_name` 的行的新 DataFrame。
3. `df[df['name'] == input_coffee_name].index` 返回过滤后 DataFrame 的索引标签。
4. `index[0]` 从生成的索引标签中检索第一个索引标签。由于过滤后的 DataFrame 仅包含一行，因此这是该行的索引标签。

让我们继续下一块代码，该代码计算输入咖啡评论与所有其他评论之间的余弦相似度：

```python
# Calculate the cosine similarity between
# the input coffee's review and all other reviews
similarities = []
input_review_embedding = review_embeddings[input_coffee_index]

for review_embedding in review_embeddings:
    similarity = cosine_similarity(
        input_review_embedding,
        review_embedding
    )
    similarities.append(similarity)
```

`cosine_similarity(input_review_embedding, review_embedding)` 使用来自 `openai.embeddings_utils` 模块的 `cosine_similarity()` 函数来计算输入咖啡评论与当前评论之间的余弦相似度。（我们在前面的示例中已经使用过此函数。）

接下来，让我们获取最相似评论的索引，排除输入咖啡评论本身。

```python
# Get the indices of the most similar reviews
# (excluding the input coffee's review itself)
most_similar_indices = np.argsort(similarities)[-6:-1]
```

如果你以前使用过 NumPy，你可能熟悉 `argsort`，因此可以跳过以下解释。如果是第一次使用，这里有一个快速解释：

`np.argsort(similarities)[-6:-1]` 使用 NumPy 的 `argsort()` 函数来获取与输入咖啡评论最相似的前 5 条评论的索引。换句话说，`argsort()` 返回将 `similarities` 数组按升序排序的索引。

考虑这个例子：`similarities = [0.8, 0.5, 0.9, 0.6, 0.7, 0.4, 0.3, 0.2, 0.1, 0.0]`。以下是 `np.argsort(similarities)[-6:-1]` 的工作方式：

1. `np.argsort(similarities)` 将返回排序后的索引：`[9, 8, 7, 6, 5, 4, 1, 3, 0, 2]`。数组根据 `similarities` 的值排序：`similarities[0] = 0.8`，`similarities[1] = 0.5`，`similarities[2] = 0.9`，依此类推。
2. `np.argsort(similarities)[-6:-1]` 将返回排序数组末尾的第 6 个到第 2 个索引：`[5, 4, 1, 3, 0]`。

当调用 `np.argsort(similarities)` 时，它返回一个索引数组，该数组将 `similarities` 数组按升序排序。换句话说，排序数组中的第一个索引对应于 `similarities` 中值最小的元素，而最后一个索引对应于值最大的元素。

考虑示例 `[0.8, 0.5, 0.9, 0.6, 0.7, 0.4, 0.3, 0.2, 0.1, 0.0]`。最小值（0.0）的索引是 9，第二小值（0.1）的索引是 8，依此类推。生成的排序索引数组是 `[9, 8, 7, 6, 5, 4, 1, 3, 0, 2]`。

然后，此排序索引数组用于通过切片数组获取数组末尾的第 5 个到第 1 个元素来获取最相似的前 5 条评论的索引：`[5, 4, 1, 3, 0]`。这些索引对应于按相似度降序排列的最相似评论。

你可能会问，为什么我们不使用 `[-5:]`？

如果我们使用 `np.argsort(similarities)[-5:]` 而不是 `np.argsort(similarities)[-6:-1]`，我们将得到最相似的五条评论，包括输入咖啡评论本身。我们从最相似的评论中排除输入咖啡评论，因为推荐用户已经尝试过的相同咖啡没有帮助。通过使用 `[-6:-1]`，我们排除了切片中的第一个元素，该元素对应于输入咖啡评论。

你可能想知道为什么评论本身在相似度数组中。

当我们使用 `get_embedding()` 函数为每条评论创建嵌入时，该评论被添加到 `review_embeddings` 数组中。

接下来，我们需要获取最相似咖啡的名称：

```python
# Get the names of the most similar coffees
similar_coffee_names = df.iloc[most_similar_indices]['name'].tolist()
```

`df.iloc[most_similar_indices]['name'].tolist()` 使用 Pandas 的 `iloc[]` 函数来获取最相似咖啡的名称。`iloc[]` 检索 DataFrame 中与最相似评论对应的行。例如，如果最相似的索引是 `[3, 4, 0, 2]`，`df.iloc[most_similar_indices]` 返回 DataFrame 中与第 4、5、1 和 3 条最相似评论对应的行。

然后，我们使用 `['name']` 来获取这些行的名称列。最后，我们使用 `tolist()` 将该列转换为列表。这为我们提供了最相似咖啡的名称列表。

最后，我们需要打印结果：

```python
# Print the results
print(
    "The most similar coffees to "
    f"{input_coffee_name} are:"
)
for coffee_name in similar_coffee_names:
    print(coffee_name)
```

这是最终的代码：

```python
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

# Get the index of the input coffee name
try:
    input_coffee_index = df[df['name'] == input_coffee_name].index[0]
except:
    print("Please enter a valid coffee name.")
    exit()

# Calculate the cosine similarity between
# the input coffee's review and all other reviews
similarities = []
input_review_embedding = review_embeddings[input_coffee_index]

for review_embedding in review_embeddings:
    similarity = cosine_similarity(
        input_review_embedding,
        review_embedding
    )
    similarities.append(similarity)

# Get the indices of the most similar reviews
# (excluding the input coffee's review itself)
most_similar_indices = np.argsort(similarities)[-6:-1]

# Get the names of the most similar coffees
similar_coffee_names = df.iloc[most_similar_indices]['name'].tolist()

# Print the results
print(
    "The most similar coffees to "
    f"{input_coffee_name} are:"
)
for coffee_name in similar_coffee_names:
    print(coffee_name)
EOF
```

## 创建“更模糊”的搜索

之前代码的一个潜在问题是，用户必须输入数据集中存在的咖啡确切名称，例如“Estate Medium Roast”、“Gedeb Ethiopia”等。这在现实生活中不太可能发生。用户可能漏掉一个字符或一个单词、输错名称，或者使用不同的大小写，这将终止搜索并显示消息“请输入有效的咖啡名称”。

一个解决方案是执行更灵活的查找。例如，我们可以搜索包含输入咖啡名称的名称，同时忽略大小写。

以下是如何在数据框中搜索与输入咖啡名称相似的咖啡名称：

```python
# get the index of the input coffee name
try:
    # search for a coffee name in the dataframe
    # that looks like the input coffee name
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
# get the index of the input coffee name
try:
    # search for all coffee names in the dataframe
    # that looks like the input coffee name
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

通过使用用户输入的单词“Ethiopia”在数据集中搜索所有相似的咖啡名称，我们获得了大约390个结果。然后，我们应该处理这些结果中每个描述的嵌入，并将其与其他咖啡描述的嵌入进行比较。这可能很耗时，因为我们可能会获得大量结果。在这种情况下，使用所有结果中的3个名称会更有效率，但我们应该如何选择它们？我们应该从结果中随机选择一些名称吗？

一个更有效的解决方案是使用模糊搜索技术。例如，我们可以使用Python的Levenshtein距离<sup>50</sup>技术。

> 简单来说，两个单词之间的Levenshtein距离是将一个单词转换为另一个单词所需的最小单字符编辑次数（插入、删除或替换）。

无需自己重新实现任何算法，因为大多数算法在textdistance<sup>51</sup>等库中都很容易获得。

另一个替代方案是在用户输入和咖啡名称之间运行余弦相似度搜索。

```python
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

这意味着我们将在同一代码中有两个余弦相似度搜索：

- 搜索与用户输入最接近的名称（name_embeddings）
- 搜索与用户输入最接近的描述（review_embeddings）

我们也可以在同一代码中结合模糊搜索和余弦相似度搜索技术。
以下是最终代码：

```python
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
input_review_embedding = review_embeddings[input_coffee_index]

for review_embedding in review_embeddings:
    similarity = cosine_similarity(
        input_review_embedding,
        review_embedding
    )
    similarities.append(similarity)

# Get the indices of the most similar reviews
# (excluding the input coffee's review itself)
most_similar_indices = np.argsort(similarities)[-6:-1]

# Get the names of the most similar coffees
similar_coffee_names = df.iloc[most_similar_indices]['name'].tolist()

# Print the results
print(
    "The most similar coffees to "
    f"{input_coffee_name} are:"
)
for coffee_name in similar_coffee_names:
    print(coffee_name)
EOF
```

要测试模糊搜索，请使用 `python src/app.py` 运行应用程序，并提供“Ethiopian Kirite”而不是“Organic Ethiopia Kirite”。后者存在于数据集中，但前者不存在。输出应与提供“Organic Ethiopia Kirite”作为输入时相同。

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

## 预测新闻类别：使用嵌入进行零样本分类

本示例介绍了一个零样本新闻分类器，用于预测新闻文章的类别。

> 零样本分类器是指一种分类模型或系统，它可以将数据正确分类到训练期间未见过的类别中。“零样本”一词表示模型没有在那些特定类别上进行过训练（即见过零个示例），但它仍然可以对它们进行预测。这与典型的监督学习范式形成对比，在监督学习中，模型在特定类别上进行训练，并且只能预测这些类别。

我们还需要定义一个新闻类别列表：

```python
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

接下来，我们来编写函数 `classify_sentence`，该函数将句子分类为上述类别之一。

```python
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
```

以下是该函数各部分的功能说明：

1.  `sentence_embedding = get_embedding(sentence, model=model)`：此行使用 OpenAI 的 `get_embedding` 函数获取输入句子的嵌入向量。`model=model` 参数指定了用于生成嵌入向量的 OpenAI 模型。
2.  `category_embeddings = get_embedding(category, model=model)`：我们在 for 循环内部获取当前类别的嵌入向量。
3.  `similarity_scores[category] = cosine_similarity(sentence_embedding, category_embeddings)`：我们计算句子嵌入向量与类别嵌入向量之间的余弦相似度，并将结果存储在 `similarity_scores` 字典中。
4.  `return max(similarity_scores, key=similarity_scores.get)`：我们返回相似度得分最高的类别。`max` 函数在 `similarity_scores` 字典中找到具有最大值（相似度得分）的键（类别）。

我们现在可以使用 `classify_sentence` 函数对一些句子进行分类：

```python
# Classify a sentence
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

    "Get an inside look at Universal's "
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
    print(f"'{sentence[:50]}...' => {category}")
    print()
```

以下是最终的代码：

```python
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

# Classify a sentence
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

    "Get an inside look at Universal's "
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
    print(f"'{sentence[:50]}...' => {category}")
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

'Get an inside look at Universal's new..' category is => WORLD NEWS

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

在本示例中，我们将评估在上一个示例中构建的零样本分类器的准确性。

我们将首先从 [Kaggle](https://www.kaggle.com/datasets/rmisra/news-category-dataset) 下载此数据集，并将其保存在 `src/data/news.json` 下。或者，您也可以从 [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files) 下载相同的数据集。

示例：

```bash
# Create the directory
mkdir -p src/data

# Download the dataset
wget https://raw.githubusercontent.com/eon01/Openai_GPT_for_Python_Developers_Files/main/datasets/news_category_dataset/news.json.zip -O src/data/news.json.zip

# Extract the archive to src/data
unzip src/data/news.json.zip -d src/data

# Delete the archive
rm src/data/news.json.zip
```

此数据集包含来自 HuffPost[^54] 的约 21 万条 2012 年至 2022 年的新闻标题。该数据集将每篇文章的标题分类到一个类别中。

我们可以使用以下代码从数据集中提取所有类别：

```python
cat << EOF > src/extract_categories.py
categories = set()
with open('src/data/news.json', 'r') as file:
    for line in file:
        data = json.loads(line)
        categories.add(data['category'])
categories = list(categories)
EOF
```

我们将使用 `sklearn.metrics.precision_score` 函数，该函数用于计算精确率得分。

> `precision_score` 的作用是计算预测类别的精确率。精确率是 `tp / (tp + fp)` 的比值，其中 `tp` 是真正例的数量，`fp` 是假正例的数量。直观地说，精确率是分类器不将负样本标记为正样本的能力。

让我们看看如何使用此函数：

def evaluate_precision(categories):
    # 加载数据集
    df = pd.read_json(
        "src/data/news.json",
        lines=True
    ).head(20)

    y_true = []
    y_pred = []

    model = "text-embedding-ada-002"

    # 对每个句子进行分类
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
                "❌ 预测错误："
                f"{row['headline'][:50]}...\n"
                f"真实类别：{real_category[:20]}\n"
                f"预测类别：{predicted_category[:20]}"
            )
        else:
            print(
                "✅ 预测正确："
                f"{row['headline'][:50]}...\n"
                f"真实类别：{real_category[:20]}\n"
                f"预测类别：{predicted_category[:20]}"
            )

    # 计算精确率分数
    return precision_score(
        y_true,
        y_pred,
        average='micro',
        labels=categories
    )

让我们看看每一行代码的作用：

1.  `df = pd.read_json("src/data/news.json", lines=True).head(20)`：这行代码将“news.json”数据集的前20条记录读入一个Pandas DataFrame。`lines=True`参数指定文件包含每行一个JSON对象。为了获得更准确的计算结果，你可以使用超过20条记录。然而，在这个示例中，我只使用了20条。请随意使用更多记录。
2.  `y_true = []` 和 `y_pred = []`：我们初始化空列表，用于存储每个句子的真实类别和预测类别。
3.  `for _, row in df.iterrows()::` 我们遍历DataFrame中的每一行。
4.  `real_category = row['category']` 和 `predicted_category = classify_sentence(row['headline'])`：这些代码从当前行提取真实类别，并使用`classify_sentence`函数预测当前行标题的类别。
5.  `y_true.append(real_category)` 和 `y_pred.append(predicted_category)`：我们将真实类别和预测类别分别追加到`y_true`和`y_pred`列表中。
6.  `return precision_score(y_true, y_pred, average='micro', labels=categories)`：这行代码使用scikit的`precision_score`函数计算预测类别的精确率分数。`average='micro'`参数指定应通过计算真阳性、假阴性和假阳性的总数来全局计算精确率。`labels=categories`参数指定用于精确率计算的类别列表。

请注意，`micro`可以是`macro`、`samples`、`weighted`或`binary`。[官方文档](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html)解释了这些平均类型之间的区别。

总的来说，`evaluate_precision`函数加载了“news.json”数据集的一个小子集，使用`classify_sentence`函数预测每个标题的类别，并计算预测类别的精确率。返回的精确率分数代表了`classify_sentence`函数在这个数据集小子集上的准确性。

一旦我们组合所有组件，代码将如下所示：

```python
cat << EOF > src/app.py
from api import get_embedding
from utils import cosine_similarity
import pandas as pd
from sklearn.metrics import precision_score
import json

# 查找数据集中的所有类别（唯一值）
categories = set()
with open('src/data/news.json', 'r') as file:
    for line in file:
        data = json.loads(line)
        categories.add(data['category'])

categories = list(categories)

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

def evaluate_precision(categories):
    # 加载数据集
    df = pd.read_json(
        "src/data/news.json",
        lines=True
    ).head(20)

    y_true = []
    y_pred = []

    model = "text-embedding-ada-002"

    # 对每个句子进行分类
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
                "❌ 预测错误："
                f"{row['headline'][:50]}...\n"
                f"真实类别：{real_category[:20]}\n"
                f"预测类别：{predicted_category[:20]}"
            )
        else:
            print(
                "✅ 预测正确："
                f"{row['headline'][:50]}...\n"
                f"真实类别：{real_category[:20]}\n"
                f"预测类别：{predicted_category[:20]}"
            )

    # 计算精确率分数
    return precision_score(
        y_true,
        y_pred,
        average='micro',
        labels=categories
    )

# 评估分类器的精确率
precision = evaluate_precision(categories)
print(f"精确率：{precision}")
EOF
```

使用`python src/app.py`执行上述代码后，你应该会看到精确率分数。如果精确率分数是0.6，这意味着分类器能够正确预测数据集中60%的标题类别。如果精确率分数是0.8，这意味着分类器能够正确预测数据集中80%的标题类别，以此类推。

理解精确率**本身没有根本性的确定意义**至关重要。它是相对于所使用的“真实来源”而言的，在我们的例子中，就是“news.json”数据集。使用不同的数据集（或同一数据集的不同子集）将产生不同的精确率分数。

## 零样本分类器应用中的精确率：示例

零样本分类器中的精确率在误报代价高昂或不受欢迎的场景中非常有用。以下是一些示例来说明这一点：

- **医疗诊断：** 将零样本分类器想象成一种新的医疗检测，可以诊断其在训练期间未见过的疾病。精确率在这里至关重要，因为误报（错误地将健康人诊断为患病）可能导致不必要的压力、治疗和费用。
- **内容审核：** 社交媒体平台使用零样本分类器来标记有害内容。高精确率很重要，因为错误地将良性内容标记为有害（误报）可能导致审查和用户不满。
- **金融欺诈检测：** 将分类器想象成银行的欺诈检测系统。高精确率意味着它能准确标记欺诈交易，而不会因误报（将合法交易标记为欺诈）打扰客户，从而确保客户信任。
- **电子邮件垃圾邮件过滤：** 使用零样本分类器来过滤垃圾邮件。精确率是关键，因为用户不希望重要的邮件被错误地归类为垃圾邮件（误报）。
- **产品推荐系统：** 将零样本分类器想象成一个推荐产品的个人购物助手。高精确率确保它只推荐相关产品。
- **自动化客户支持：** 在使用零样本分类器将客户查询路由到相应部门的场景中，高精确率确保查询被正确分类。

+   - **安全关键系统**：想象一个自动驾驶汽车中的零样本分类器，用于识别道路上的物体。高精度对于避免误报（例如，将纸袋误认为石头）至关重要，因为误报可能导致不必要的或危险的机动操作。

在上述每个例子中，误报的代价都很高，这使得精确度成为衡量分类器性能的关键指标。

## 微调与最佳实践

### 少样本学习

像GPT-3和GPT-4这样的大型语言模型（LLMs）已经使用来自开放网络的海量数据进行了预训练，这些数据包含数十亿个单词。这种广泛的训练将它们转变为极其强大的工具，能够仅从几个例子中快速学习新任务。这个概念被称为“少样本学习”，它代表了人工智能领域的一项突破性进展。

毫无疑问，还有许多其他强大的开源[少样本学习项目可用](https://github.com/topics/few-shot-learning)。要实现这些少样本学习项目，有几个强大的Python库可供您使用：

- [Pytorch – Torchmeta](https://tristandelev.github.io/pytorch-meta/)：这是一个用于[PyTorch](https://pytorch.org/)中少样本学习和元学习的扩展和数据加载器集合。
- [Few Shot](https://github.com/oscarknagg/few-shot)：此存储库包含用于重现少样本学习研究的干净、可读且经过验证的代码。
- [FewRel](https://github.com/thunlp/FewRel)：这是一个大规模的少样本关系抽取数据集，包含超过一百种关系和数万个跨不同领域的标注实例。
- [少样本目标检测 (FsDet)](https://github.com/ucbdrive/few-shot-object-detection)：包含[简单少样本目标检测](https://arxiv.org/abs/2003.06957)的官方少样本目标检测实现。
- [元迁移学习](https://github.com/yaoyao-liu/meta-transfer-learning)：这是一个旨在解决具有挑战性的少样本学习设置的框架。该项目的目标是利用多个相似的低样本任务来学习如何为只有少量标记样本可用的新任务修改基础学习器。
- [Omniglot数据集上的原型网络](https://github.com/cnielly/prototypical-networks-omniglot)：这是在Pytorch笔记本上实现的“少样本学习的原型网络”。
- 以及更多

“少样本学习”能力使GPT模型能够快速“理解”给它们的指令，即使数据很少。简单来说，像GPT-3、GPT-4等大型语言模型可以被编程，仅需几个例子作为输入就能完成任务。这一突破为人工智能驱动的应用程序和其他相关领域开辟了无限的可能性。

## 增强少样本学习

微调的原理是一种通过在比提示中能容纳的多得多的例子上进行训练来**增强**少样本学习的方法。这种策略可用于在广泛的任务中获得更优的结果：

- 增加所用示例的数量
- 提高结果的精确度
- 扩展可完成任务的范围

一旦模型经过优化和增强，您在提交请求时就不再需要提供示例。

这种方法既经济又能加速请求：您只需在旨在增强模型时提供示例，之后就可以仅使用提示来操作它，无需示例。请记住，您的提示越长，OpenAI向您收取的费用就越高。

微调适用于以下模型：

- GPT-3.5-Turbo-1106
- GPT-3.5-Turbo-0613
- Babbage-002
- Davinci-002
- GPT-4-0613

此列表可能会更改。未来，OpenAI计划引入更多模型并淘汰一些。在这些模型中，GPT-3.5-Turbo-1106是最强大的，OpenAI建议使用它进行微调。一些模型，如GPT-4-0613，仍处于实验阶段。

## 微调的实际应用

让我们转向更实际的应用和现实世界的例子。

请注意，本节作为介绍；我们接下来的操作将是基础性的。继续阅读以理解总体概念，但在本指南的后面，我们将深入探讨一个更复杂的例子。

首先激活您的Python虚拟环境进行开发，然后导出您的OpenAI API密钥：

```
workon openaigptforpythondevelopers
export OPENAI_API_KEY="<OPENAI_API_KEY>"
```

如果您在Windows上操作，可以使用set命令代替export。

让我们生成一个JSONL文件。这是一个例子：

```
cat << EOF > src/data.jsonl
{"messages": [{"role": "system", "content": "You are a smart home assistant"}, {"role": "user", "content": "When do I have to start the heater?"}, {"role": "assistant", "content": "Every day in the morning at 7AM. You should stop it at 2PM"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "Where is the garage remote control?"}, {"role": "assistant", "content": "Next to the yellow door, on the key ring"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "Is it necessary to program the scent diffuser every day?"}, {"role": "assistant", "content": "The scent diffuser is already programmed, you just need to recharge it when its battery is low"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "How do I reset the WiFi router?"}, {"role": "assistant", "content": "Unplug the router, wait for 30 seconds, then plug it back in."}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "How do I connect my phone to the smart TV?"}, {"role": "assistant", "content": "Go to settings on your phone, select 'Screen Mirroring', and choose the smart TV from the list."}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "What's the Wi-Fi password?"}, {"role": "assistant", "content": "The Wi-Fi password is 'HomeNetwork123'."}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "How to hard-reset the smart TV?"}, {"role": "assistant", "content": "Press and hold the power button on the remote for 10 seconds."}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "How to call the police?"}, {"role": "assistant", "content": "Dial 911 on your phone."}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "How to change the wifi password?"}, {"role": "assistant", "content": "Go to the router settings, select 'Wireless', and change the password."}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "How to change the channel on the TV?"}, {"role": "assistant", "content": "Press the 'Channel Up' or 'Channel Down' button on the remote."}]}
EOF
```

JSONL，也称为换行符分隔的JSON，是一种方便的存储结构化数据的格式，可以一次处理一条记录。我们的训练数据应采用JSONL格式。

至关重要的是，至少要提供两百个示例用于训练。此外，根据OpenAI的观察，数据集大小加倍会导致模型质量线性提升。

我们在此演示中使用一个只有10行的小型JSONL文件。因此，生成的模型性能可能不是最优的。然而，我们的目标是理解这个过程。请注意，训练文件必须包含至少10个示例，因此我们在此练习中使用了最低要求。

让我们首先使用Python上传文件：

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
```

当我们把所有步骤组合起来，完整的代码如下所示：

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

微调过程完成后（这可能需要一些时间），命令行界面将显示你新创建模型的名称。OpenAI 也会向你发送一封包含相同信息的电子邮件。

你好 LearningGPT，

你的微调任务 ftjob-kEz0R3TkEmZmuUWvt2LIP4yE 已成功完成，并且已为你创建了一个新模型 ft:gpt-3.5-turbo-0613:learninggpt::8mQaoUsf 供你使用。

你可以在 OpenAI Playground 上试用它，在微调界面中查看训练结果，或者使用 Chat Completions 或 Legacy Completions API 将其集成到你的应用程序中。

感谢你在 OpenAI 平台上进行构建，
OpenAI 团队

## 微调邮件

接下来，导出你的新模型名称：

```bash
export FINE_TUNED_MODEL="<FINE_TUNED_MODEL>"
```

现在，你可以通过创建一个交互式会话来使用你的模型，就像我们在前面章节中所做的那样：

```python
cat << EOF > src/app.py
from api import client
import click

model = "$FINE_TUNED_MODEL"
base_messages = [
    {
        "role": "system",
        "content":
           "You are a smart home assistant."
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

这是一个快速测试，旨在帮助我们理解整个流程是如何运作的。使用更大的数据集，微调后的模型应该会表现得更好。

## 微调最佳实践

### 选择模型

目前，GPT-3 模型是微调最强大的选项。然而，这在未来可能会改变。

### 验证数据集

官方文档提供了关于[数据准备和最佳实践](https://cookbook.openai.com/examples/chat_finetuning_data_prep)的详细信息。虽然本节内容大量借鉴了该资源，但我们将深入探讨更具体的细节。

请注意，网上有一些关于微调的过时文档和教程。虽然它们仍然有效，但可能不代表最佳方法。一个关键区别是，旧版模型的数据集不需要采用对话格式：

**旧版数据集示例：**

```json
{"prompt":"When do I have to start the heater?", "completion":"Every day in the morning at 7AM. You should stop it at 2PM"}
{"prompt":"Where is the garage remote control?", "completion":"Next to the yellow door, on the key ring"}
{"prompt":"Is it necessary to program the scent diffuser every day?", "completion":"The scent diffuser is already programmed, you just need to recharge it when its battery is low"}
```

**新数据集格式：**

```json
{"messages": [{"role": "system", "content": "You are a smart home assistant"}, {"role": "user", "content": "When do I have to start the heater?"}, {"role": "assistant", "content": "Every day in the morning at 7AM. You should stop it at 2PM"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "Where is the garage remote control?"}, {"role": "assistant", "content": "Next to the yellow door, on the key ring"}]}
{"messages": [{"role": "system", "content": "You are a smart home assistant."}, {"role": "user", "content": "Is it necessary to program the scent diffuser every day?"}, {"role": "assistant", "content": "The scent diffuser is already programmed, you just need to recharge it when its battery is low"}]}
```

后一种格式针对对话模型进行了优化，这就是为什么我们使用 GPT-3.5-Turbo 进行微调。

另一个区别是，旧版微调模型是通过 CLI 创建的：

```bash
# This will create a new file ("data_prepared.jsonl")
openai tools fine_tunes.prepare_data -f data.json
# Create the fine-tuning job
openai api fine_tunes.create -t "data_prepared.jsonl" -m curie
```

这些是旧版和新版微调模型之间的主要区别。我们的目标是帮助你区分在线资源指的是旧版模型还是新版模型。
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

然后我们加载数据并验证文件格式：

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

如果至少有 10 个示例，我们将检查每个条目的格式。数据集中的一个有效条目应如下所示：

```json
{
    "messages": [
        {
            "role": "system",
            "content": "You are a smart home assistant."
        }, {
            "role": "user",
            "content": "Is it necessary to program the scent diffuser every day?"
        }, {
            "role": "assistant",
            "content": "The scent diffuser is already programmed, you just need to recharge it when its battery is low"
        }
    ]
}
```

我们将使用与 OpenAI 相同的函数来执行以下检查：

- 数据类型检查：验证数据集中的每个条目是否为字典（dict）。
- 消息列表存在性检查：确保每个条目中都存在一个 messages 列表。
- 消息键检查：验证 messages 列表中的每条消息是否都包含 role 和 content 键。
- 消息中未识别的键：如果消息包含 role、content 和 name 以外的键，则记录日志。
- 角色验证：确认 role 是 system、user 或 assistant 之一。
- 内容验证：检查 content 是否包含文本数据且为字符串。

+   - 助手消息存在性检查：此步骤验证每段对话是否至少包含一条来自助手的消息。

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

此代码深受《为聊天模型微调进行数据准备与分析》<sup>66</sup>手册的启发。
以下是最终代码：

```bash
cat << EOF > src/data_analysis.py
import json
from collections import defaultdict
import os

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
EOF
```

<sup>66</sup>https://cookbook.openai.com/examples/chat_finetuning_data_prep

微调与最佳实践

186

要将验证和训练合并到单个脚本中，您可以使用以下代码：

```bash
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
```

# 内容验证：
# 检查 'content' 是否为文本字符串
# 同时，检查 'content' 或 'function_call'
# 是否存在
if (not content and not function_call) or \
    not isinstance(content, str):
    format_errors["missing_content"] += 1

# 助手消息存在性检查：
# 检查是否至少存在一条助手消息
if not any(
    message.get(
        "role",
        None
    ) == "assistant"
    for message in messages
):
    format_errors["example_missing_assistant_message"] += 1

# 打印错误（如果存在）
if format_errors:
    print("Found errors:")
    for k, v in format_errors.items():
        print(f"{k}: {v}")
    raise ValueError(
        "The dataset contains errors"
    )

# 上传文件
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

# Token 限制

每条消息的最大 token 数量取决于您选择的模型。对于 GPT-3.5-Turbo，每条消息的最大 token 数为 16,385。对于 GPT-3.5-Turbo-0613，每条消息的最大 token 数为 4,096。如果一条消息超过最大 token 数，它将被截断以适应限制，这可能导致信息丢失。请确保整个数据集不超过最大 token 数。

# 数据集大小

数据集的大小是微调中的一个关键因素。最少需要 10 个示例，但 OpenAI 建议使用至少 50 到 100 个示例与 GPT-3.5-Turbo 配合。通常，您提供的示例越多，结果就越好。

最大文件上传大小为 1 GB。但是，OpenAI 不建议使用如此大量的数据进行微调，因为您不太可能需要这么大的数据量才能看到改进。此外，文件越大，上传、处理和训练所需的时间就越长。

# 测试和改进训练（超参数）

在训练阶段之后，您可以通过常规聊天会话来评估模型的性能。如果结果不符合您的预期，您可以使用不同的超参数重新训练模型。最初，OpenAI 建议在不指定任何超参数的情况下进行微调，让模型根据数据集的大小选择默认值。如果结果仍然不符合您的预期，那么您可以调整训练轮数、学习率乘数和批处理大小。

# 训练轮数

训练轮数是指学习算法将处理整个训练数据集的次数。在每个训练轮次中，模型会接触训练数据集中的所有示例一次。这意味着如果您的数据集包含 500 个示例，一个训练轮次将涉及模型处理所有 500 个示例。在处理每个示例时，模型会进行预测，并根据其预测与实际数据之间的差异调整其内部学习参数。

在某些情况下，仅对数据集进行一次遍历（一个训练轮次）可能无法为模型提供足够的学习。因此，可能需要运行多个训练轮次。每个训练轮次都为模型提供了另一个从数据中学习、改进其预测并进一步减少其损失的机会。

调整训练轮数可以帮助改善结果，但过度增加可能导致过拟合。

> 过拟合发生在学习模型在其训练数据上表现异常出色，但无法有效地泛化到未见过的或测试数据时。模型吸收了训练数据中的所有细节和噪声，以至于对模型在新数据上的性能产生了负面影响。

调整训练轮数（以及任何超参数调整）的过程是迭代的。您应该从少量的训练轮数开始，逐渐增加，直到达到预期的结果。如果您注意到模型过拟合和/或缺乏多样性，您应该稍微减少训练轮数，进行测试，并根据需要重复。

以下是如何调整训练轮数。在此示例中，我们使用 10 个训练轮次：

```
client.fine_tuning.jobs.create(
    training_file=file_id,
    model=model,
    hyperparameters={
        "n_epochs": 10
    }
)
```

# 学习率乘数

此因子修改训练过程中使用的基础学习率。它决定了模型在优化过程中采取的步长大小，并控制训练过程中模型权重的更新幅度。

将训练机器学习模型想象成教一个人如何穿越迷宫。学习率类似于这个人在探索迷宫时所采取的步长大小。

在穿越迷宫时，这个人可以迈大步或小步。较大的步长（较高的学习率）意味着可以更快地覆盖更多区域，但存在错过正确路径的风险。相反，较小的步长（较低的学习率）意味着谨慎移动：不会错过任何细节，但找到出口需要更长时间。

在微调时调整模型的学习率，类似于调整学习穿越迷宫的人的步长。如果模型似乎没有收敛（即，在训练数据上的性能没有提高），增加学习率乘数可能会有所帮助。但是，这应该谨慎进行，以避免与过高学习率相关的风险。

以下是如何调整学习率乘数。在此示例中，我们使用 1.5：

```
client.fine_tuning.jobs.create(
    training_file=file_id,
    model=model,
    hyperparameters={
        "learning_rate_multiplier": 1.5
    }
)
```

> 通常，当机器学习模型的损失函数停止下降时，它就达到了收敛。损失函数衡量模型预测目标变量的准确性。损失越低，模型在给定输入数据时对目标变量的预测就越好。损失函数在训练过程中计算，模型的权重会更新以最小化损失。当损失停止下降时，模型就达到了收敛。

# 批处理大小

简单来说，批处理大小是模型一次处理的示例数量。可以调整这个超参数以增强模型的性能。

可以将批处理大小类比为装载送货卡车。卡车中的每个物品代表一个训练示例，批处理大小是您一次装载到卡车上的物品数量。就像卡车有有限的容量一样，算法每次迭代处理特定数量的示例。

较大的批处理大小可以减少处理整个数据集所需的总迭代次数，因为每次迭代处理更多的示例。然而，这并不总是导致更快的整体训练时间。较大的批处理可能会减慢收敛速度，因为模型更新其权重的频率较低。另一方面，较小的批处理大小会导致更频繁的更新，但需要更多的迭代来处理整个数据集，这可能会延长训练时间。

以下是如何更改批处理大小（在此示例中，我们使用 32）：

```
client.fine_tuning.jobs.create(
    training_file=file_id,
    model=model,
    hyperparameters={
        "batch_size": 32
    }
)
```

# 考虑预估成本

在微调模型之前，考虑与训练、输入使用和输出使用相关的成本非常重要。如果您使用小型数据集进行测试，成本可能可以忽略不计。但是，随着数据集的增长和模型使用频率的增加，成本会累积。让我们看看不同模型和使用类型的成本比较。

**训练成本：** GPT-3.5-Turbo 是训练成本最高的模型。相比之下，Babbage-002 的训练成本最低，每 1K token 费用为 $0.0004。

> 训练成本与在您特定数据集上微调模型相关。当您训练（或微调）模型时，您本质上是在更新其参数以更好地适应您的数据和用例。成本根据您训练数据集中的 token 数量计算，并按每 1,000 个 token 收费。这是在训练过程中产生的一次性成本。

**输入成本：** Davinci-002 是输入成本最高的模型，每 1K token 费用为 $0.0120。Babbage-002 的输入成本最低，每 1K token 费用为 $0.0016。

> 输入使用是指在训练后常规使用期间（即，当您向模型发出预测或响应请求时）您作为输入发送给模型的 token 的成本。例如，如果您向模型发送提示以生成文本，则提示中的 token 数量计入输入使用量。

**输出成本：** Davinci-002 是输出成本最高的模型，每 1K token 费用为 $0.0120。Babbage-002 的输出成本最低，每 1K token 费用为 $0.0016。

> 输出成本与模型响应您的输入而生成的 token 数量相关。换句话说，输出中的每个 token 都计入计费。

下表总结了成本：| 模型 | 训练成本 | 输入使用成本 | 输出使用成本 |
|---|---|---|---|
| GPT-3.5-Turbo | $0.0080 / 1K tokens | $0.0030 / 1K tokens | $0.0060 / 1K tokens |
| davinci-002 | $0.0060 / 1K tokens | $0.0120 / 1K tokens | $0.0120 / 1K tokens |
| babbage-002 | $0.0004 / 1K tokens | $0.0016 / 1K tokens | $0.0016 / 1K tokens |

从长远来看，微调的成本与输入和输出使用的经常性成本相比变得微不足道，因为它是一次性支出。因此，使用 GPT-3.5-Turbo 进行微调是一个具有成本效益的选择，能够在成本和性能之间取得长期平衡。

## 数据集质量

数据集的质量是微调中的一个关键因素。为了获得最佳结果，你的数据集应与你旨在完成的任务相关。例如，如果你正在为特定领域创建聊天机器人，你应该首先明确定义以下要素：

- 领域：确定你的聊天机器人将专攻的具体领域或范围。
- 你想解决的问题：确定你的聊天机器人旨在处理的具体问题或查询。
- 目标受众：定义你的聊天机器人的目标用户。
- 语言：指定你的聊天机器人将支持的语言。
- 语气：决定你的聊天机器人回复应采用的语气。例如，医疗保健聊天机器人可能使用专业、信息丰富的语气，而游戏网站的聊天机器人可能更随意和俏皮。

此外，确保你的数据干净、相关且结构良好非常重要。避免偏见，因为它们可能导致次优结果。

## 结合微调与其他技术

微调与提示工程、信息检索和函数调用等其他技术结合使用时会更加有效。

**提示工程**是设计提示以引导模型生成所需输出的过程。例如，如果你正在开发客户服务聊天机器人，与其使用像“回复客户”这样的通用提示，你可以采用更具体的提示，如“作为友好且乐于助人的客户服务助理，回复客户关于退货政策的咨询。”

**信息检索**技术涉及将模型与从数据库或互联网检索信息的系统集成。例如，在法律咨询聊天机器人中，当用户提出特定的法律问题时，可以编程让模型在制定回复之前从预先存在的数据库或受信任的法律网站获取相关法律信息。一种流行的技术被称为检索增强生成（RAG）。

RAG 是一种先进的 AI 语言处理方法，它融合了检索和生成技术。它通过利用外部信息源，增强了 AI 模型生成准确且与上下文相关的回复的能力。该方法包含两个主要阶段：检索和生成。在检索阶段，RAG 使用检索机制从庞大的外部知识库中收集相关信息。这些数据可能来自文章、网页或任何结构化或非结构化的文本。检索可以基于关键词匹配、语义搜索或其他复杂方法，为生成过程找到相关信息。然后，生成阶段利用先前检索到的信息来生成回复。

**函数调用**涉及将外部函数集成到模型的回复中。例如，在旅行推荐聊天机器人中，当用户请求特定地点的天气信息时，聊天机器人可以调用外部天气 API 获取当前天气数据，并将此信息纳入其回复中。

## 实验与学习

微调是一个持续学习的过程。每次微调工作都是加深你理解和改进方法的机会。你可能需要调整和尝试不同的超参数、提示、数据集大小，有时甚至数据集本身，以获得更好的结果。

## 使用验证集

微调的目标是使预训练模型适应在特定任务上有效执行。验证集用于确保模型按预期学习。然而，重要的是要注意，验证集应该是数据的一个独立子集，与训练数据分开，而不是训练数据的子集。此验证集用于评估模型在训练过程中的性能。其主要作用包括调整模型的超参数，并通过提供模型在训练期间未见过的数据上的表现反馈来帮助防止过拟合。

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

## 测试模型

建议将初始数据集分为两部分：训练集和测试集。训练数据集用于训练模型，而测试数据集用于在训练后测试模型。这种方法是评估模型性能和识别任何潜在问题的有效方式。

## 分析结果

上传数据集并启动微调作业后，你可以在仪表板中监控作业进度。作业完成后，你可以在仪表板中查看结果。评估训练的一个指标是损失值。

训练损失是模型拟合训练数据程度的数值度量。较低的损失值通常表示更好的模型性能。要获取此指标和其他信息，你可以使用以下代码。

首先，导出作业 ID：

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
Number of epochs:    10
Learning rate multiplier:    2
Batch size:    1
Trained tokens:    4330
Training loss:
Step 91: training loss=0.09158027172088623
Step 81: training loss=0.24630801379680634
Step 71: training loss=0.33399760723114014
Step 61: training loss=0.7304694056510925
Step 51: training loss=0.8583178520202637
Step 41: training loss=0.7920037508010864
Step 31: training loss=1.3004353046417236
Step 21: training loss=3.5548171997070312
Step 11: training loss=4.956674575805664
Step 1: training loss=2.6598880290985107
```

上面输出中显示的训练损失为 0.09158027172088623，对应于最后一步（第 91 步）。你可以在 [platform.openai.com](https://platform.openai.com)⁶⁷ 上访问相同的数据。

⁶⁷https://platform.openai.com

## 高级微调：心理健康教练

在本章中，我们将深入探讨微调语言模型的过程，最终目标是创建一个功能完善的心理健康教练聊天机器人。该聊天机器人将具备为用户提供专业支持和指导的能力，涵盖广泛的心理健康主题。这包括但不限于抑郁、焦虑、压力管理以及个人在日常生活中可能面临的许多其他相关问题。

为实现这一目标，我们将引导您完成一个系统性的分步指南，首先从如何有效准备此任务所需的数据集开始。这涉及以优化模型性能的方式收集、清理和处理数据。随后，我们将深入探讨语言模型的实际微调过程，将复杂的概念和方法分解为易于理解的步骤。

在最后部分，我们将探讨在实际应用中使用该模型的实践方面。这包括理解其潜在局限性、识别在实际场景中可能遇到的挑战，并提供可操作的解决方案来克服这些挑战。

## 示例中使用的数据集

该数据集最初从 [huggingface.co](https://huggingface.co)⁶⁸ 下载，是来自两个在线咨询和治疗平台的问答（英文）集合。问题涵盖了广泛的心理健康主题，答案由合格的心理学家提供。该数据集旨在用于微调语言模型，以提高其提供心理健康建议的能力。

该数据集的优势在于它包含了用户与心理健康专业人士之间的真实对话。这使其成为微调语言模型以提供更好心理健康建议的宝贵资源。

所有数据均已由[其作者](https://huggingface.co/Amod)⁶⁹匿名化处理，不包含任何个人身份信息。

一个数据实例包含一个‘Context’（上下文）和一个‘Response’（回复）：

- ‘Context’：包含用户所提问题的字符串。
- ‘Response’：包含心理学家提供的相应答案的字符串。

示例：

⁶⁸https://huggingface.co/datasets/Amod/mental_health_counseling_conversations
⁶⁹https://huggingface.co/Amod

```
1 {"Context":"I'm going through some things with my feelings and myself. I barely slee\n2 p and I do nothing but think about how I'm worthless and how I shouldn't be here.\n \n3 I've never tried or contemplated ...etc","Response":"If everyone thinks you're wor\n4 thless, then maybe you need to find new people to hang out with.Seriously, the socia\n5 l context in which a person lives is a big influence in self-esteem. Otherwise, you \n6 can go round and round trying to understand why you're not worthless...etc"}
7 
8 {"Context":"My husband and I are separated and he doesn't even want to talk to me. H\n9 e says he doesn't love me anymore, but I would do anything to get him back. Is there\n10 any hope?...etc","Response":"Most important is to take care of your feelings regard\n11 ing that he has left you. From your description...etc"}
12 
13 ..etc
```

您可以从 HuggingFace 下载该数据集。或者，您可以按照以下说明从“eon01/Openai_GPT_for_Python_Developers_Files⁷⁰” GitHub 仓库下载：

```
1 # Create the folder
2 mkdir -p src/data
3 
4 # Download the data
5 wget https://raw.githubusercontent.com/\n6 eon01/Openai_GPT_for_Python_Developers_Files/\n7 main/datasets/mental_health_counseling_conversations/\n8 data.json \n9 -O src/data/data.json
```

## 准备数据

数据包含多个 JSON 对象，每个对象都有一个‘Context’和一个‘Response’。然而，根据 OpenAI 的指南，数据应采用 JSONL 格式，每行包含一个 JSON 对象。

每个 JSON 对象应如下所示：

```
1  {
2      "messages":
3      [
4          {
5              "role": "system",
6              "content": "The system message #1"
7          }
8  
9  
10         {
11             "role": "user",
12             "content": "The user message #1"
13         }
14 
15 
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
30 
31         {
32             "role": "user",
33             "content": "The user message #2"
34         }
35 
36 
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

```
1 cat << 'EOF' > src/prepare_data.py
2 import json, re
3 from langdetect import detect
4 from unidecode import unidecode
5 
6 data = []
7 
8 def clean_text(text):
9     # Replace common Unicode characters with
10    # ASCII equivalents
11    text = unidecode(text)
12 
13    # Remove URLs
14    text = re.sub(
15        r'https?://\S+|www\.\S+', '',
16        text
17    )
18 
19    # Correct spacing around punctuation
20    text = re.sub(
21        r'\s*([,.!?])\s*', r'\1 ',
22        text
23    )
24 
25    # Trim leading and trailing whitespace
26    text = text.strip()
27 
28    # Correct space after punctuation if missing
29    text = re.sub(
30        r'([:,.!?])([^\s])', r'\1 \2',
31        text
32    )
33 
34    return text
35 # Open src/data/data.jsonl and remove all data
```

```
open('src/data/data.jsonl', 'w').close()

system_prompt = "You are MendMind, an AI Mental Health Coach. \nYour purpose is to support the user through their mental \nhealth journey with empathy, understanding, and insights \ninto managing emotional and psychological challenges. \nWhile you can provide general advice and emotional \nsupport, you are not equipped to handle personal contact, \nschedule appointments, or share any specific location \ndetails. Your only role is to help the user with coping \nstrategies, provide information on mental health topics, \nand guide them towards professional resources if needed. \nYou can engage in a regular conversation with the user, \nbut your primary focus is what you can do best: \nsupporting the user with confidentiality and care in \nthe path to well-being."

# Open the data file and read the data
with open('src/data/data.json', 'r') as file:
    for line in file:
        json_line = json.loads(line)
        context = json_line["Context"]
        response = json_line["Response"]

        try:
            # If the context is not empty and the response
            # is longer than 10 words
            if len(context) > 0 and len(response.split()) > 10:
                # Check if the context and
                # response are in English
                if detect(context) == "en" and detect(response) == "en":
                    system = {
                        "role": "system",
                        "content": system_prompt
                    }

                    user = {
                        "role": "user",
                        "content": clean_text(context)
                    }

                    assistant = {
                        "role": "assistant",
```

```
79                     "content": clean_text(response)
80                 }
81 
82                 messages = {
83                     "messages": [system, user, assistant]
84                 }
85 
86                 # write to data.jsonl
87                 with open('src/data/data.jsonl', 'a') as file:
88                     # write the messages to the file
89                     file.write(json.dumps(messages) + '\n')
90             # Check if the context
91             # and response are in English
92             if detect(context) == "en" and detect(response) == "en":
93                 system = {
94                     "role": "system",
95                     "content": system_prompt
96                 }
97 
98                 user = {
99                     "role": "user",
100                    "content": clean_text(context)
101                }
102 
103                assistant = {
104                    "role": "assistant",
105                    "content": clean_text(response)
106                }
107 
108                messages = {
109                    "messages": [system, user, assistant]
110                }
111 
112                # write to data.jsonl
113                with open('src/data/data.jsonl', 'a') as file:
114                    file.write(json.dumps(messages) + "\n")
115            except:
116                print(f"Error:\n Context: {context}\n Response: {response}")
117 EOF
```

运行上述代码（python src/prepare_data.py）后，数据将转换为所需的 JSONL 格式。以下是“data.jsonl”文件中一个 JSON 行的示例：{"messages": [{"role": "system", "content": "你是MendMind，一个AI心理健康教练。等等"}, {"role": "user", "content": "我正在经历一些情绪和自我方面的困扰。我几乎睡不着，除了思考自己多么没价值、不应该在这里之外，什么也不做。\n ..."}, {"role": "assistant", "content": "如果每个人都认为你没价值，那么也许你需要找些新朋友交往。说真的，一个人生活的社会环境对自尊有很大影响。\n.."}]}

验证数据，然后使用以下代码（我们在上一章中使用过的）启动训练过程：

```python
cat << EOF > src/fine_tuning.py
from api import client
import os, sys, json
from collections import defaultdict

file_path = os.path.join(
    os.path.dirname(__file__),
    'data/data.jsonl'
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
        if message.get("role", None) not in valid_roles:
            format_errors["unrecognized_role"] += 1

        content = message.get("content", None)
        function_call = message.get("function_call", None)

        # Content Validation:
        # Check if 'content' is textual and a string
        # Also, check if 'content' or 'function_call' is present
        if (not content and not function_call) or \
            not isinstance(content, str):
            format_errors["missing_content"] += 1

    # Assistant Message Presence:
    # Check if there is at least one assistant message
    if not any(
        message.get("role", None) == "assistant"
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

运行代码以启动微调过程：

```bash
python src/fine_tuning.py
```

微调过程需要一些时间才能完成，因为数据集相对较大。一旦过程完成，你将获得一个新模型。微调应该会花费你一些费用（如果定价与撰写本指南时相同，大约是27美元）。

导出新模型的名称：

```bash
export FINE_TUNED_MODEL="<FINE_TUNED_MODEL>"
```

现在，你可以通过使用click创建一个交互式会话来使用该模型（正如我们在前面章节中看到的）：

```python
cat << EOF > src/app.py
from api import client
import click

model = "$FINE_TUNED_MODEL"
system_prompt = "You are MendMind, an AI Mental Health Coach. \nYour purpose is to support the user through their mental \nhealth journey with empathy, understanding, and insights \ninto managing emotional and psychological challenges. \nWhile you can provide general advice and emotional \nsupport, you are not equipped to handle personal contact, \nschedule appointments, or share any specific location \ndetails. Your only role is to help the user with coping \nstrategies, provide information on mental health topics, \nand guide them towards professional resources if needed. \nYou can engage in a regular conversation with the user, \nbut your primary focus is what you can do best: \nsupporting the user with confidentiality and care in \nthe path to well-being."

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

```bash
python src/app.py
```

## 在实际应用中使用模型及其挑战

你可以将模型集成到实际应用中。例如，它可以用于在网页或移动应用程序的聊天机器人中提供心理健康建议，或者在智能家居助手应用中使用。可能性是无穷无尽的。

然而，在实际应用中使用模型时，考虑其伦理影响至关重要。例如，确保模型被负责任地使用，不提供有害建议。同样重要的是，以尊重用户隐私和机密性的方式使用模型。

尽管模型很有用，但它并不完美，可能会提供不准确的建议。从功能角度来看，用户可能会面临挑战，因为模型可能无法处理完整的对话。例如，它可能难以处理需要多轮对话或需要用户提供额外信息的对话。这是因为模型被设计为对单个输入提供单个响应。

以下示例说明了模型在处理交互式对话方面的局限性：

```
Input: (type 'exit' to quit): Hello there. What are the symptoms of depression?
Output: Depression can manifest differently in individuals, but some common symptoms include:

1. Persistent feelings of sadness, emptiness, or hopelessness.
2. Loss of interest or pleasure in activities once enjoyed.
3. Changes in appetite or weight (significant increase or decrease).
4. Insomnia or excessive sleeping.
5. Fatigue or loss of energy.
6. Feelings of guilt, worthlessness, or helplessness.
7. Difficulty concentrating, making decisions, or remembering things.
8. Restlessness or irritability.
9. Physical symptoms like headaches, stomachaches, or body aches without a clear medical cause.
10. ...etc

Input: (type 'exit' to quit): Can you tell me more about the first point?
Output: Of course! The first point refers to my purpose as an AI Mental Health Coach. As an AI, I am here to support you through your mental health journey by providing empathy, understanding, and insights into managing emotional and psychological challenges. I am programmed to offer general advice, coping strategies, and information on mental health topics. While I can provide emotional support, it's important to re
```

## 上下文与记忆：让AI更真实

### 问题：没有记忆

GPT是一个生成式文本模型，这意味着它通过预测用户输入之后的内容来生成新文本。该模型在大量文本语料库上进行了训练，包括书籍、文章和网站，并利用这些数据学习单词和短语之间的模式和关系。

默认情况下，当你与模型开始对话时，它没有记忆。这意味着每次输入都被独立处理，不会从之前的用户提示中携带任何上下文或信息。虽然这可能不利于人类友好的交互，但它允许模型生成更多样化且重复性更低的文本。

在某些情况下，携带上下文是有用且必要的。像在特定主题上进行微调这样的技术可以提高输出质量，但它们并不总是高效的，因为对话随时可能切换到不同的主题。

让我们尝试不同的方法。

### 没有上下文 = 随机与困惑的混乱

让我们从构建一个简单的聊天机器人开始。最初，我们将发起一个讨论，因为我们的目标是比较模型现在和之后携带上下文时的输出。

```bash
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
Input: (type 'exit' to quit): Hey!
Output: Hello! How can I assist you today?

Input: (type 'exit' to quit): My cat is black.
Output: That's interesting! Black cats are often associated with mystery and superstition. What else can you share about your cat?

Input: (type 'exit' to quit): Why?
Output: Why what? Can you please provide more context or specify your question?

Input: (type 'exit' to quit): I was talking about the cat!
Output: Oh, I apologize for the confusion. What would you like to talk about in regard to the cat? Please provide more specific information or ask a question.

Input: (type 'exit' to quit): The color!
Output: Color is a visual perception that results from the interaction of light with objects. It is the specific wavelengths of light that are reflected, transmitted, or absorbed by an object that determine its color. The human eye has different types of color receptors called cones, which are sensitive to different ranges of wavelengths. This allows us to perceive a broad spectrum of colors.
```

与聊天机器人的常规交互表明，模型不会保留之前提示的记忆。因此，模型可能会误解用户，需要更多上下文，或者提供与讨论无关的随机响应。

### 历史记录 = 上下文

这个概念很简单。它通过创建一个历史变量来工作，我们在其中存储用户的请求和模型生成的文本。当用户提出新问题时，历史记录会插入到新问题之前。这确保了提示始终包含到目前为止的讨论历史。

让我们修改之前的代码以包含历史记录：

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

这是包含历史记录的相同讨论的样子：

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

当用户问“为什么？”时，模型能够理解上下文并提供相关的响应。

### 携带历史记录的问题

对于长讨论，用户提示会更长，因为它总是会被添加到历史记录中，直到达到OpenAI API允许的最大令牌数。这取决于你使用的模型，但在所有情况下，都有一个限制。

这里的第二个问题是成本。你是按令牌收费的，所以你在历史记录中添加的令牌越多，你被收取的费用就越多，因为历史记录包含在提示中并发送到API。

这个问题的一个解决方案是只存储最近的提示和答案。这正是我们将在下一节中看到的。

### 后进先出（LIFO）记忆

我不确定这种方法是否有技术名称，但我称之为“后进先出”，因为其背后的理念很简单：

- 用户总是从一个上下文开始讨论。
- 上下文会演变，讨论也会随之演变。
- 用户很可能会在最近的2到5个提示中包含上下文。

基于此，我们可以假设一个更好的方法是只存储最近的提示。
以下是其工作原理的简要说明：

- 历史记录存储在一个文件中。
- 当用户输入提示时，程序从历史记录中读取最近的N个提示，并将它们与用户的提示一起发送到API。
- 然后程序将用户的提示和响应保存到历史记录文件中。
- 历史记录文件会用最新的提示和响应进行更新。

## 后进先出内存的问题

我称之为“后进先出内存”的方法在讨论变得高度复杂、需要用户在不同上下文之间切换时可能会失效。在这种情况下，该方法可能无法提供必要的上下文，因为它只保留最近的提示。这可能导致用户困惑和挫败感，不利于用户友好的交互。

例如，如果 N 等于 x，其中 x 是一个相对较小的数字，模型将只考虑最近的 x 个提示和响应。这意味着如果讨论超出了 x 个提示的范围，模型将无法提供必要的上下文。相反，如果 N 等于 y，其中 y 是一个相对较大的数字，模型将考虑大量的提示和响应，这可能会消耗大量资源。

在下一节中，我们将探讨一种更复杂的方法，以解决后进先出内存的局限性。

## 选择性上下文

本节提出的解决方案将按以下方式工作：

- 将初始提示保存到文本文件中。
- 用户输入一个依赖于上下文的提示。
- 程序为文件中的所有交互创建嵌入向量。
- 程序计算用户提示、其上下文与先前交互之间的余弦相似度。
- 程序按余弦相似度对文件进行排序。
- 从文件中读取最佳的 n 个交互，并将其与提示一起发送给用户。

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

此函数根据用户提示与历史记录中各片段之间的余弦相似度对交互历史进行排序。该函数首先使用 cosine_similarity 函数计算用户提示与历史记录中每个片段之间的余弦相似度。然后，根据片段与用户提示的相似度按降序对片段进行排序，并返回前 context_window 个片段。
preprocess_text() 和 get_embedding() 函数在本指南前面已经定义。如下所示：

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

这是调用 sort_history 函数的代码：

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
        ))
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

当你运行代码时，你会注意到历史记录会随着最新的提示和响应而更新。然后，历史记录被用于将最新的 N 个提示发送给 API。

```bash
python src/app.py
```

在上面的示例中，历史记录会根据文件中的最新提示和响应进行更新。请注意，你可以使用任何数据存储来保存历史记录（数据库、缓存等）。

```python
try:
    history = json.loads(f.read())
    return history
except json.JSONDecodeError:
    return []
```

```python
def sort_history(history, prompt, context_window):
    """
    根据余弦相似度对交互历史进行排序。
    返回最相关的 context_window 个片段。
    """
    sorted_history = []
    for segment in history:
        content = segment['content']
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

```python
while True:
    # 读取用户输入
    request = input(
        click.style(
            "Input: (type 'exit' to quit): ",
            fg="green"
        )
    )

    if request.lower() in ["exit", "quit"]:
        break

    # 将消息添加到历史记录
    user_prompt = {
        "role": "user",
        "content": request
    }

    # 从文件加载历史记录
    # 并追加新消息
    full_history = load_history_from_file()
    sorted_history = sort_history(
        full_history,
        request,
        context_window
    )
    sorted_history.append(user_prompt)
    messages = global_context + sorted_history
    # 将消息发送给 API
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=1,
    )

    # 调试：打印历史记录
    click.echo(
        click.style(
            "History: ",
            fg="blue"
        ) + str(json.dumps(messages, indent=4))
    )

    # 获取响应
    content = response.choices[0].message.content.strip()

    # 以美观的方式打印命令
    click.echo(
        click.style(
            "Output: ",
            fg="yellow"
        ) + content
    )

    # 将用户提示添加到历史记录
    full_history.append(user_prompt)
    # 将响应添加到历史记录
    full_history.append(
        {
            "role": "assistant",
            "content": content
        }
    )

    # 将历史记录保存到文件
    save_history_to_file(full_history)
EOF
```

运行代码时，你会注意到历史记录会随着最新的提示和响应而更新。然后，历史记录被用于向 API 发送最近的 N 个提示（N = context_window）。

要启动程序：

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

以下是每次显示所携带的选择性上下文的结果：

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

这段代码选择了与用户提示最相关的上下文，但它可能并非针对所有用例都进行了优化。在选择要考虑的交互数量和排序历史记录的算法时，请务必谨慎。潜在的改进领域包括：

-   采用更先进的算法，从上下文中携带整个片段（用户 + 助手提示），而不仅仅是其中一部分。
-   使用向量数据库来存储历史记录并执行排序，而不是使用文件。
-   根据用户的提示和上下文调整要携带的交互数量。
-   从 API 请求多个响应，并根据上下文选择最佳响应。可以重用嵌入来比较响应与上下文，并选择最佳响应。
-   等等。

## 使用 OpenAI 的向量数据库

### 简介

在前面的示例中，我们尝试让 AI 更好地感知对话上下文。然而，我们使用了文本文件进行上下文存储，这不是最有效的方法。因此，我们将使用数据库进行上下文存储，特别是向量数据库。

有许多流行的向量数据库，包括 Faiss、Annoy、Milvus、Weaviate 等。在本例中，我们将使用 Weaviate。在开始之前，让我们先了解一下什么是向量数据库。

### 什么是向量数据库？

向量数据库是一种专门设计用于存储、索引和查询向量（代表高维空间中数据的数字数组）的数据库。向量通常来自非结构化数据（如图像、文本或声音）的转换，将其转换为机器学习模型（特别是涉及相似性搜索和最近邻算法的模型）可以处理和分析的数值格式。

向量数据库非常适合某些 AI 应用，例如推荐系统、搜索引擎和自然语言处理，其目标是根据向量表示找到与查询项最相似的项目。

想象一下，你在一个巨大的图书馆里，里面摆满了书，但不是传统的体裁或书名，每本书都由天空中独特的星图模式表示。每个模式（或“向量”）代表一本书的精髓——它的主题、风格和内容——被翻译成只有图书馆的神奇望远镜（“向量数据库”）才能理解和解释的星星语言。

将图书馆中的每本书视为现实世界中的一条数据（一个文档、一张图片，甚至一段音频片段）。将这些书转换为星图模式，类似于使用 ML 模型（如 GPT 模型）将非结构化数据转换为向量。每个向量都是一个数值表示，在高维空间中捕捉数据的本质。

这个望远镜很特别——把它想象成向量数据库——它可以快速扫描夜空（搜索数据库），并找到与你感兴趣的模式相似的模式。当你对某个主题感到好奇时，你向望远镜描述它，它会将你的描述转换成一个星图模式。

假设你对关于龙的故事很着迷。你告诉望远镜。它创建一个代表“龙故事”的星图模式，并扫描天空，寻找类似的模式。与你的“龙故事”模式最接近的模式就是与你兴趣最相关的书籍（数据）。这个过程这类似于在向量数据库中执行相似性搜索，系统会找到与你的查询向量最接近的数据点（向量）。
这个比喻的目的是帮助你将从数据嵌入到向量再到查询向量数据库的整个概念可视化。

![](img/61c34b937f082147447e76b0105de253_238_0.png)

DALL-E “解读” 的比喻

以下是一些应用程序如何使用向量数据库的真实世界示例：

- **推荐系统**：向量数据库可以将用户偏好和物品特征存储为向量。当用户搜索产品时，系统会找到最相似的物品进行推荐。
- **语音识别**：当你对语音助手说话时，你的语音会被转换成一个向量。助手会搜索最佳匹配以理解你的指令。
- **图像搜索**：你上传一张汽车图片，向量数据库会帮助你找到其他汽车图片。系统将视觉特征转换为向量，并将其与数据库中同样表示为向量的其他图像进行比较。

向量数据库在查找与查询向量最相似的向量方面快速且高效。它们使用专门的索引结构来高效地存储和查询高维向量。这些结构，例如 k-d 树<sup>71</sup>、HNSW（分层可导航小世界）图<sup>72</sup>或基于量化的索引，有助于降低维度并加速最近邻搜索。

## 示例 1：使用 Weaviate 让我们的模型更具上下文感知能力

在这个示例中，我们将创建两个 Docker 容器：一个用于 Weaviate，另一个用于我们的 AI 模型。我们将使用 Docker Compose 来管理这些容器。

我们将构建一个具有单一端点的 API，以与用户的请求（问题）进行交互。API 会将问题发送给 Weaviate，并从 Weaviate 检索最相似的上下文。然后，它会将上下文发送给 OpenAI API 以获取答案。答案将被发送回用户，同时也会存储在 Weaviate 中以供将来使用。用户可以在浏览器、终端或任何其他客户端（如 Postman）中查看 API 的输出。

首先，使用以下命令安装 Docker：

```
# Download the installation script
curl -fsSL https://get.docker.com \
  -o get-docker.sh

# Run the installation script
sh get-docker.sh
```

你也可以在[这里](https://docs.docker.com/engine/install/)<sup>73</sup>查看适用于你操作系统的安装说明。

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

在 “app” 文件夹中为应用程序创建第一个 Dockerfile：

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

在 “weaviate” 文件夹中为 Weaviate 创建 Dockerfile：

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

我们还需要为两个容器设置一些环境变量。
首先，导出你的 OpenAI API 密钥：

```
export OPENAI_API_KEY=your-api-key
```

在 “app” 文件夹中创建一个 “.env” 文件：

```
cat << EOF > src/vector_db_example/app/.env
OPENAI_API_KEY=$OPENAI_API_KEY
EOF
```

在 “weaviate” 文件夹中创建一个 “.env” 文件：

```
cat << EOF > src/vector_db_example/weaviate/.env
OPENAI_APIKEY=$OPENAI_API_KEY
# Sets the default number of objects to be returned in a query.
QUERY_DEFAULTS_LIMIT=25
# Allow users to interact with weaviate without auth
AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
# Where should Weaviate Standalone store its data?
PERSISTENCE_DATA_PATH=/var/lib/weaviate
# Default vectorizer module to use
DEFAULT_VECTORIZER_MODULE=text2vec-openai
# Which modules to enable in the setup?
ENABLE_MODULES=text2vec-openai
# Hostname of the weaviate instance
CLUSTER_HOSTNAME=node1
EOF
```

在上述配置中，我们已在 Weaviate 中启用了 text2vec-openai 模块。此模块允许 Weaviate 使用 OpenAI API（或 Azure OpenAI）获取向量。

以下是应用程序的 “requirements.txt” 文件：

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

我们在 “requirements.txt” 文件中安装了 “weaviate-client”、 “openai” 和 “flask”。

> Flask 是一个用 Python 编写的微 Web 框架。它是快速构建 Web 应用程序或 REST API 原型的绝佳选择。

我们将把代码添加到 “app” 文件夹中一个名为 “app.py” 的文件中。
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

让我们开始构建应用程序的核心部分，即 “app.py” 文件。
当我们的 API 收到用户的查询时，它会将其存储在一个名为 question 的变量中，然后构建一个包含查询和查询角色的字典。

```python
question = request.args.get("q")

user_prompt = {
    "role": "user",
    "content": question
}
```

然后，我们使用一个函数从 Weaviate 获取最近的上下文。这个函数名为 weaviate_nearest_interactions，将在代码后面定义。

```python
context = weaviate_nearest_interactions(
    question,
    weaviate_certainty,
    weaviate_limit,
)
```

在某些情况下，上下文可能为空或不足以从 OpenAI 获得良好的答案。这就是为什么我们要将用户和 AI 之间的最新交互包含在上下文中。我们将使用函数 weaviate_lastest_interactions 从 Weaviate 获取最新的交互。此函数将在代码后面定义。

```python
latest_interactions = weaviate_lastest_interactions(
    interactions_limit
)
```

我们还将合并两个上下文并删除任何重复项。

```python
global_context = latest_interactions["data"] + context["data"]
# Get unique values
global_context = [
    dict(t) for t in {
        tuple(d.items()) for d in global_context
    }
]
```

现在，我们将向 OpenAI 发送消息以获取答案。消息将包含系统提示（例如 “You are a friendly AI”）和全局上下文。

```python
response = openai_client.chat.completions.create(
    model=model,
    messages=messages,
    max_tokens=200,
    temperature=1.2,
)

content = response.choices[0].message.content.strip()
```

用户提示和答案将被存储在 Weaviate 中以供将来使用。我们将使用函数 weaviate_save_data 将数据存储在 Weaviate 中。此函数将在代码后面定义。

```python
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

```python
return {
    "response": assistant_prompt["content"],
    "global_context": global_context,
}
```

这是我们将要在 “app.py” 文件中使用的完整函数：

@app.route("/ask", methods=["GET"])
def ask():
    # 从用户获取问题
    question = request.args.get("q")

    # 构建用户提示
    user_prompt = {
        "role": "user",
        "content": question
    }

    # 从 Weaviate 获取最接近的上下文
    context = weaviate_nearest_interactions(
        question,
        weaviate_certainty,
        weaviate_limit,
    )

    # 从 Weaviate 获取最新的交互记录
    latest_interactions = weaviate_lastest_interactions(
        interactions_limit
    )

    # 合并两个上下文
    # 并获取唯一值
    global_context = latest_interactions["data"] + context["data"]
    global_context = [
        dict(t) for t in {
            tuple(d.items()) for d in global_context
        }
    ]

    # 构建要发送给 OpenAI 的消息
    messages = [system_prompt] + global_context + [user_prompt]
    # 将消息发送给 OpenAI
    response = openai_client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=200,
        temperature=1.2,
    )

    content = response.choices[0].message.content.strip()

    # 将用户提示和答案保存到 Weaviate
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

    # 将响应返回给用户
    return {
        "response": assistant_prompt["content"],
        "global_context": global_context,
    }

让我们定义在 `ask` 函数中使用的函数。

```
def weaviate_nearest_interactions(query, certainty, limit):
    try:
        # 从 Weaviate 获取最接近的上下文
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
        # 从 Weaviate 获取最新的交互记录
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

```
schema = {
    "classes": [
        {
            "class": weaviate_class_name,
            "description": "用于存储聊天消息的类",
            "properties": [
                {
                    "name": "content",
                    "description": "聊天消息的内容",
                    "dataType": ["text"],
                },
                {
                    "name": "role",
                    "description": "消息的角色",
                    "dataType": ["string"],
                },
            ],
        }
    ]
}
```

```
def weaviate_create_schema():
    try:
        # 在 Weaviate 中创建模式
        weaviate_client.schema.create(schema)
        app.logger.info("Schema successfully created.")
    except Exception as e:
        app.logger.error(f"Failed to create schema: {e}")
```

当用户开始一个会话时，我们应该在 Weaviate 中创建模式并删除任何先前的数据。这就是为什么我们将定义 `weaviate_delete_data` 函数：

```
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

```
weaviate_class_name = "ChatMessage"
```

为类创建一个唯一的名称，例如 `ChatMessage-{session_id}`，可能是一个好主意。当我们编译所有代码时，我们最终得到以下的 “app.py” 文件（通过复制下面的代码创建文件）：

```
cat << EOF > src/vector_db_example/app/app.py
import weaviate, os
from flask import Flask, request
from openai import OpenAI

app = Flask(__name__)

openai_api_key = os.getenv("OPENAI_API_KEY")
system_prompt = "You are a helpful assistant"
system_prompt = {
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
                "用于存储聊天消息的类",
            "properties": [
                {
                    "name": "content",
                    "description":
                        "聊天消息的内容",
                    "dataType": ["text"],
                },
                {
                    "name": "role",
                    "description":
                        "消息的角色",
                    "dataType": ["string"],
                },
            ],
        }
    ]
}
```

```
def weaviate_create_schema():
    try:
        weaviate_client.schema.create(schema)
        app.logger.info("Schema successfully created.")
    except Exception as e:
        app.logger.error(f"Failed to create schema: {e}")
```

```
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

```
weaviate_delete_data()
weaviate_create_schema()
```

```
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
    # 获取唯一值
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
```

## 示例 2：在语义搜索中使用 Weaviate 和 OpenAI

在本示例中，我们将使用 Weaviate 和 OpenAI 来构建一个语义搜索引擎。Weaviate 将存储数据及其向量表示。OpenAI 将用于通过向量执行语义搜索。

我们将使用一个包含来自简单英语维基百科文章的 CSV 数据集。该数据集由 OpenAI<sup>74</sup> 托管。或者，你也可以从这个 GitHub 仓库 eon01/Openai_GPT_for_Python_Developers_Files<sup>75</sup> 下载该数据集。

CSV 文件包含以下列：

- “id”：数据条目的唯一标识符。
- “url”：维基百科页面的 URL。
- “title”：文章的标题。
- “text”：文章的内容。
- “content_vector”：内容的向量表示。

请注意，向量化是使用 OpenAI 的 text-embedding-ada-002 模型完成的。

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

下载数据集，解压，并将文件保存在 “src/vector_db_semantic_search/app/data/data.csv” 下。

或者，我建议下载数据集的一个子集，因为完整数据集相当大。下载、解压并导入 Weaviate 需要一些时间。你可以使用以下命令下载子集：

```
# Download the dataset
curl -L https://raw.githubusercontent.com/eon01/Openai_GPT_for_Python_Developers_Files/main/datasets/vector_database_wikipedia_articles_embedded/data.csv -o src/vector_db_semantic_search/app/data/data.csv
```

先前应用程序中的所有内容（包括 Dockerfiles 和 .env 文件，以及 “docker-compose.yml” 文件和 “requirements.txt”）将保持不变。唯一会改变的是 “app.py” 文件。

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

    result = response['data']['Get'][weaviate_class_name]
    return result
```

函数 `weaviate_semantic_search()` 旨在使用指定的查询在 Weaviate 数据库中执行语义搜索。

其核心是利用 Weaviate 的向量搜索能力来查找与输入查询语义相关的条目。通过构建一个 `nearText` 字典，将查询封装在 `concepts` 键下的列表中，它指导 Weaviate 评估数据库条目与提供的查询概念的语义接近程度。

该函数请求匹配条目的 `title` 和 `content` 属性，以及一个标记为 `distance` 的附加信息。这个 `distance` 至关重要，因为它量化了每个返回的条目在向量空间中与查询的接近程度，距离越低表示相似度越高。

使用设置为 2 的 `limit` 将搜索限制为仅返回最相关的前两个条目。

在属性列表中包含 `_additional {distance}` 的选择特别有趣，因为它通过揭示搜索过程中计算的原始距离，提供了对语义搜索过程的洞察。这提供了一个透明的视角，说明为什么某些条目被认为比其他条目更相关。

<sup>74</sup>https://cdn.openai.com/API/examples/data/vector_database_wikipedia_articles_embedded.zip
<sup>75</sup>https://github.com/eon01/Openai_GPT_for_Python_Developers_Files

让我们查看完整的“app.py”文件。将以下代码复制/粘贴到你的终端中以创建“app.py”文件：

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

    result = response['data']['Get'][weaviate_class_name]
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

你可以在浏览器中通过 http://localhost:5000/ask?q=<your-question> 访问 API。以下是一些示例供你开始使用：

```
# search query: politics
curl http://0.0.0.0:5000/ask?q=politics
# search query: science
curl http://0.0.0.0:5000/ask?q=science
# search query: cats
curl http://0.0.0.0:5000/ask?q=cats
```

上述每个命令都将根据搜索查询返回数据集中最相关的文章。例如，当你搜索“cats”时，API 将返回关于相关主题（如“宠物”、“动物”、“动物学”等）的最相关文章。

## 示例 3：使用 Weaviate 和 OpenAI 进行生成式搜索

生成式搜索是一种根据用户查询生成新内容的搜索类型。
当我们在搜索引擎中搜索一个术语时，我们通常会收到与查询相关的结果列表。然而，在某些情况下，我们可能希望根据查询生成新内容。例如，如果我们搜索“how to make a cake”，我们可能希望收到一个蛋糕食谱，而不是包含“how to make a cake”这个术语的网站列表。
同样的原理也适用于我们的示例。例如，当我们搜索“cat”这个词时，我们可以根据查询“cat”和返回的上下文生成一篇关于猫的新文章。Weaviate 将根据查询返回最相关的文章，并向 OpenAI 发送消息以根据上下文生成新文章。
我们将保持相同的 Dockerfile 和应用程序 .env 文件，以及“docker-compose.yml”文件和“requirements.txt”文件。在此示例中，有两处会发生变化：

- Weaviate 容器的“.env”文件。
- “app.py”文件。

让我们首先为 Weaviate 容器创建“.env”文件：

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

如你所见，我们已在 ENABLE_MODULES 变量中添加了“generative-openai”。此操作在 Weaviate 中启用了生成式模块。
“app.py”文件与之前的示例不会有太大不同。我们只需添加一个新的调用，以根据 Weaviate 返回的上下文和提示生成新内容。
例如，如果我们希望 OpenAI 以莎士比亚的风格重写返回的文章，我们可以使用以下代码：

```
prompt = """Rewrite in the style of Shakespeare:
{content}
"""
```

```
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

    result = response['data']['Get'][weaviate_class_name]
    return result
```

提示可以是你想要的任何内容。例如，要将内容翻译成威尔士语，你可以使用以下提示：

```
prompt = """Translate to Welsh:
{content}
"""
```

如你所见，提示包含一个用于内容的占位符（{content}）。你可以向提示添加任何其他文本或占位符（如 {title} 或 {url}），只要它们存在于 Weaviate 返回的上下文中即可。

让我们查看完整的“app.py”文件。创建必要的文件夹和文件（或从之前的示例复制/粘贴）：

```
mkdir -p src/vector_db_generative_search/app
..etc
```

将以下代码复制/粘贴到你的终端中以创建“app.py”文件：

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
```

```python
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
        # 每个数据块的行数
        chunksize=100,
        # 限制导入的行数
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

                # 将向量从CSV字符串
                # 转换回浮点数数组
                vector = ast.literal_eval(
                    row.content_vector
                )

                # 将对象添加到批处理中，
                # 并设置其向量嵌入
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

    result = response['data']['Get'][weaviate_class_name]
    return result

weaviate_client.schema.delete_all()
weaviate_import_data()

@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")
    prompt = """提取这些文章中讨论的主题列表：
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

你可以在浏览器中通过 http://localhost:5000/ask?q=<your-question> 访问 API。以下是一些示例供你开始使用：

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

让我们看一个例子，我们要求 OpenAI 提取 Weaviate 返回的一系列文章中讨论的主题列表。我们将使用以下提示：

```
prompt = """提取这些文章中讨论的主题列表：
{content}
"""
```

这是新的代码：

```python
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
        # 匹配 OpenAI 为 `content` (`text`) 字段
        # 创建嵌入的方式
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
        # 每个数据块的行数
        chunksize=100,
        # 限制导入的行数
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

                # 将向量从CSV字符串
                # 转换回浮点数数组
                vector = ast.literal_eval(
                    row.content_vector
                )

                # 将对象添加到批处理中，
                # 并设置其向量嵌入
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

    result = response['data']['Get'][weaviate_class_name]
    return result

weaviate_client.schema.delete_all()
weaviate_import_data()

@app.route("/ask", methods=["GET"])
def ask():
    question = request.args.get("q")
    prompt = """提取这些文章中讨论的主题列表：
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
          "groupedResult": "这些文章中讨论的主题列表如下：\n\n1. 动物（动物学、古生物学、细胞呼吸、新陈代谢、细胞膜）\n2. 植物（多细胞真核生物）\n3. 动物分类..."
        }
      },
      ...
```

## 使用 Whisper 进行语音识别与翻译

### 什么是 Whisper？

Whisper 是一个 ASR 系统（自动语音识别），也是一个通用语音识别模型，由 OpenAI 在从网络收集的 68 万小时多语言、多任务监督数据上训练而成。

OpenAI 报告称，使用大规模、多样化的数据集增强了模型对口音、背景噪音和技术术语的鲁棒性。此外，它还实现了多语言转录，以及将这些语言翻译成英语的功能。

以下是支持的语言：

南非荷兰语、阿拉伯语、亚美尼亚语、阿塞拜疆语、白俄罗斯语、波斯尼亚语、保加利亚语、加泰罗尼亚语、中文、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、加利西亚语、德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、日语、卡纳达语、哈萨克语、韩语、拉脱维亚语、立陶宛语、马其顿语、马来语、马拉地语、毛利语、尼泊尔语、挪威语、波斯语、波兰语、葡萄牙语、罗马尼亚语、俄语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、他加禄语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语、越南语和威尔士语。

该模型及其推理代码已由 OpenAI 开源，可在 GitHub 上找到。

共有五种模型尺寸，其中四种有仅限英语的版本。每种模型在速度和精度之间提供了权衡。模型名称及其大致内存需求和相对速度如下所列。

| 尺寸 | 参数量 | 仅限英语模型 | 多语言模型 | 所需显存 | 相对速度 |
|---|---|---|---|---|---|
| tiny | 39 M | tiny.en | tiny | ~1 GB | ~32x |
| base | 74 M | base.en | base | ~1 GB | ~16x |
| small | 244 M | small.en | small | ~2 GB | ~6x |
| medium | 769 M | medium.en | medium | ~5 GB | ~2x |
| large | 1550 M | N/A | large | ~10 GB | 1x |

Whisper 的性能因语言、模型大小、音频质量和模型版本的不同而有很大差异。

下图基于词错误率（WER）和字符错误率（CER，以斜体突出显示），对 large-v3 和 large-v2 模型在不同语言上的性能进行了比较分析。此评估使用 Common Voice 15<sup>76</sup> 和 Fleurs<sup>77</sup> 数据集的数据进行。

<sup>76</sup>https://commonvoice.mozilla.org/en/datasets
<sup>77</sup>https://huggingface.co/datasets/google/fleurs

![](img/61c34b937f082147447e76b0105de253_279_0.png)

![](img/61c34b937f082147447e76b0105de253_279_1.png)

large-v3 和 large-v2 模型在不同语言上的性能比较分析

### 如何开始？

你需要安装 Python ≥ 3.8。激活你的开发环境：

```
mkvirtualenv -p python3.9 whisper-learning
```

然后，使用以下命令安装 Whisper：

```
pip install -U openai-whisper==20231117
```

你还需要在系统上安装 "ffmpeg"：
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

安装 "setuptools-rust"：

```
pip install setuptools-rust==1.8.1
```

让我们下载一个包含演讲的音频文件进行测试。你可以在 [Wikipedia](https://commons.wikimedia.org/wiki/Category:Audio_files_of_speeches) 上找到许多文件。

```
# 创建一个文件夹
mkdir -p src/whisper/audio
# 下载音频文件
wget https://upload.wikimedia.org/wikipedia/commons/7/75/Winston_Churchill_-_Be_Ye_Men_of_Valour.ogg -O src/whisper/audio/Winston_Church.ogg
```

然后使用 base 模型执行 Whisper 命令。该模型会将演讲转录为文本。

```
whisper src/whisper/audio/Winston_Church.ogg --model base
```

你可以选择另一个模型。模型越好，所需的 CPU 和磁盘空间就越多。
例如：

```
# 使用 medium 模型
whisper src/whisper/audio/Winston_Church.ogg --model medium

# 使用 large 模型
whisper src/whisper/audio/Winston_Church.ogg --model large
```

在所有情况下，你都应该能看到演讲的文本：

```
[00:00.000 --> 00:07.680]  I speak to you for the first time as Prime Minister [..]
[00:08.320 --> 00:14.880]  of our empire, of our allies, and above all of the [..]
[00:16.640 --> 00:20.240]  A tremendous battle is raging in France and flanders [..]
[00:21.920 --> 00:27.920]  The Germans by a remarkable combination of air bombing [...]
[.....]
[.....]
[.....]
[03:16.400 --> 03:22.000]  of the specialized and mechanized forces of the enemy [..]
[03:22.640 --> 03:26.560]  and we know that very heavy losses have been inflicted [...]
[.....]
[.....]
```

### 转录与翻译

该模型还可以翻译语音。音频被转录为文本，然后翻译成英语。

例如，让我们考虑这段俄语演讲：

```
wget https://upload.wikimedia.org/wikipedia/commons/1/1a/Lenin_-_What_Is_Soviet_Power.ogg -O src/whisper/audio/Lenin.ogg
```

然后执行：

```
whisper src/whisper/audio/Lenin.ogg --language Russian --task translate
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

你可以调整一些参数来增强转录和翻译效果。例如，我们可以增加温度和采样时的候选数量以获得不同的结果。

这是一个例子：

```
whisper src/whisper/audio/Lenin.ogg --language Russian --task translate --best_of 20
```

让我们检查一下输出。注意这次翻译与第一次翻译之间的差异。

```
[00:00.000 --> 00:06.200]  what Soviet power is, what is the integrity of these new authorities,
[00:06.280 --> 00:11.140]  which cannot, or do not, successfully resolve in a government?
[00:11.540 --> 00:15.540]  The integrity of it attracts its workers,
[00:15.660 --> 00:19.260]  the Garze country is getting more and more,
[00:19.320 --> 00:25.580]  with the greater state control than other rich or capitalists.
[00:25.680 --> 00:29.020]  This is the first time the ..
```

默认情况下，温度设置为 0。候选数量仅在温度不为 0 时起作用，默认值为 5。

使用以下命令查看 CLI 的其他选项：

```
whisper -h
```

请注意，可以使用命令行界面（CLI）（如我们之前所做的）、Python SDK 或 REST API 来使用 Whisper。

### 在 Python 中使用 Whisper SDK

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
```

## 使用 OpenAI 语音转文本 API

OpenAI 还为 Whisper 提供了 REST API。你可以使用两个端点：

-   一个用于转录：你可以用它将音频文件转录成多种语言的文本。
-   一个用于翻译：你可以用它将音频文件翻译并转录成英语。

OpenAI 将上传大小限制为 25MB，但未来可能会改变。你的音频文件应为以下格式之一：mp3、mp4、mpeg、mpga、m4a、wav 或 webm。

## 转录 API

首先，激活你安装了 “openai” SDK 的虚拟环境：

```bash
workon openaigptforpythondevelopers
```

我们在前面的章节中已经创建了 “src/api.py” 文件。我们将用它来向 API 进行身份验证。以下是文件内容：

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

“.env” 文件应包含以下内容：

```
API_KEY=sk-...
ORG_ID=org-...
```

以下是使用转录 API 的示例：

```bash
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

你应该能够查看到语音的文本。
由于文件大小限制为 25MB，你可能需要将音频文件分成更小的部分并分别转录。建议不要在句子中间切割音频文件，因为这可能会影响转录质量。

## 翻译 API

翻译 API 的使用方式与转录 API 类似。以下是使用示例：

```bash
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

你应该会看到从俄语翻译成英语的语音文本。

## 改进 Whisper 转录

使用 Whisper 的挑战之一是它可能并不总是能准确转录音频。当音频质量较差时尤其如此。它也可能难以处理不常见的单词、技术术语和专业词汇。

接下来，我们将探讨一些提高转录准确性的技术。

## 清理音频

提高转录准确性你可以做的第一件事是清理音频。这包括去除任何可能干扰语音的背景噪音、回声和其他声音。

你可以使用像 Audacity 这样的工具来清理音频。Audacity 是一款免费、开源、跨平台的音频软件，允许你录制和编辑音频文件。其他选择包括 noisereduce<sup>79</sup>、librosa<sup>80</sup>、PyDub<sup>81</sup>、audiomentations<sup>82</sup> 等等。

## 使用提示参数

一个可以提高转录准确性的有用功能是提供提示的能力。为了提高使用 Whisper 转录不常见单词或首字母缩略词的准确性，你可以使用 `prompt` 参数传递一个包含专业术语正确拼写的字典。这种方法通过提供上下文或提示，帮助 Whisper 识别并准确转录困难或不寻常的单词。

Whisper 只会处理提示的前 244 个令牌。特定术语或首字母缩略词（例如，产品 SKU、技术术语）的列表必须相对较短，以适应此限制。

让我们看看如何使用 `prompt` 参数的示例。下载这段来自《黑客帝国》电影的音频引语：

```bash
# Create a folder
mkdir -p src/whisper/audio

# Download the audio file
wget \
https://github.com/neon01/Openai_GPT_for_Python_Developers_Files/raw/main/audio/cypher.mp3 \
-O src/whisper/audio/cypher.mp3
```

音频文件的内容是：

<sup>79</sup>https://github.com/timsainb/noisereduce
<sup>80</sup>https://github.com/librosa/librosa
<sup>81</sup>https://github.com/jiaaro/pydub
<sup>82</sup>https://github.com/iver56/audiomentations

我们需要一个出口。你离 Cypher 不远了。Cypher？

虽然正确的转录应该是 “Cypher”，但 Whisper 可能会将其转录为 “Cipher”。

我们需要一个出口。你离 Cipher 不远了。Cipher？

要解决这个问题，你可以使用 `prompt` 参数提供正确拼写的提示。
然后，执行以下脚本：

```bash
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

我们需要一个出口。你离 Cypher 不远了。Cypher？

当移除提示时，转录将是：

我们需要一个出口。你离 Cipher 不远了。Cipher？

需要注意的是，Whisper 和基础 GPT 模型一样，并非在指令遵循上进行训练。你不能使用提示来要求它做特定的事情，比如 “转录这个音频文件并向一个 5 岁的孩子解释其内容”。你只能用它来为转录提供提示。

## 后处理转录

另一种提高转录准确性的方法是使用更优的补全模型对文本进行后处理。你可以使用像 GPT-3 或 4 这样的模型来纠正转录。

以下是使用 GPT-3 纠正转录的示例：

```bash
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
```

## 使用 OpenAI TTS 模型进行文本转语音

OpenAI 的文本转语音（TTS）模型，即 TTS-1 和 TTS-1-HD，旨在将书面文本转换为听起来自然的语音音频。

TTS-1 模型专门针对实时文本转语音应用进行了优化，在性能和速度之间取得了平衡。这使其成为需要即时语音反馈的交互式用例的理想选择。

另一方面，TTS-1-HD 变体专注于提供更高质量的音频输出。它适用于清晰度、丰富度和整体音频保真度至关重要的用例。这种模型变体对于内容创作、有声读物以及任何语音合成质量显著影响用户体验的应用尤其有益。

这两个模型都利用了 OpenAI 先进的神经网络架构。它们在多样化的人类语音数据集上进行训练，从而能够生成听起来自然、与人类语音模式（细微差别、语调、情感等）高度相似的音频。

让我们首先创建一个文本文件，其中将写入我们想要转换为语音的文本。然后，我们将使用 OpenAI API 将文本转换为语音。

在“src/data/tts”目录中创建一个名为“speech.txt”的新文件，并写入以下文本：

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
cat << EOF > src/tts.py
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
EOF
```

要测试另一个模型变体 TTS-1-HD，您只需在上面的代码中将 `voice_model` 变量更改为 'TTS-1-HD' 即可。

TTS 模型还支持以下语音角色：“alloy”、“echo”、“fable”、“onyx”、“nova”和“shimmer”。

您也可以通过更改上面代码中的 `voice_character` 变量来聆听不同语音角色之间的差异。

```
cat << EOF > src/tts_all.py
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
EOF
```

TTS 模型支持以下语言：南非荷兰语、阿拉伯语、亚美尼亚语、阿塞拜疆语、白俄罗斯语、波斯尼亚语、保加利亚语、加泰罗尼亚语、中文、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、加利西亚语、德语、希腊语、希伯来语、印地语、匈牙利语、冰岛语、印度尼西亚语、意大利语、日语、卡纳达语、哈萨克语、韩语、拉脱维亚语、立陶宛语、马其顿语、马来语、马拉地语、毛利语、尼泊尔语、挪威语、波斯语、波兰语、葡萄牙语、罗马尼亚语、俄语、塞尔维亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、斯瓦希里语、瑞典语、他加禄语、泰米尔语、泰语、土耳其语、乌克兰语、乌尔都语、越南语和威尔士语。

根据 OpenAI 的规定，您拥有生成音频的版权，并可将其用于任何目的。但是，您必须告知最终用户该音频是由 AI 生成的，而非真人。

## 使用 OpenAI、Weaviate 和 AI 虚拟形象的自主 AI 对 AI 讨论

### 生成音频文件

本章是对前面章节的回顾，我们学习了以下主题：

- OpenAI 的 GPT 模型。
- OpenAI 的 TTS 模型。
- 使用 OpenAI API 将上下文和知识集成到向量数据库中。

这里的目标是使用 OpenAI 的模型和 Weaviate 构建一个自主的 AI 对 AI 讨论系统。我们在前面章节中使用的代码片段将保持不变，除了 API（Flask 的“app.py”文件）。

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

Weaviate 的“.env”文件应启用“text2vec-openai”和“generative-openai”模块：

```
OPENAI_APIKEY=$OPENAI_APIKEY
QUERY_DEFAULTS_LIMIT=25
AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true
PERSISTENCE_DATA_PATH=/var/lib/weaviate
DEFAULT_VECTORIZER_MODULE=text2vec-openai
ENABLE_MODULES=text2vec-openai,generative-openai
CLUSTER_HOSTNAME=node1
```

在“app.py”文件中，我们将首先定义一些变量来存储 API 密钥和其他配置：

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
# 对话的长度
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

由于两个 OpenAI 模型实例之间的对话应由用户发起，我们将第一个提示（包括主要主题）定义为用户对助手的初始消息。`user_voice` 和 `assistant_voice` 变量用于定义用户和助手的 TTS 语音。

对话应在一定轮次后结束。我们定义了 `conversation_length` 变量来控制对话的长度。`counter` 变量用于跟踪对话的长度。

接下来，我们将定义 Weaviate 类的模式：

```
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
```

## 代码示例

```python
{
    "dataType": ["string"],
    # Don't vectorize the role
    "moduleConfig": {
        "text2vec-openai": {
            "skip": True
        }
    }
},
{
    "name": "content",
    "description": "The content",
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
    "description": "The index",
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

在上面的模式中，我们定义了 `text2vec-openai` 和 `generative-openai` 模块。`text2vec-openai` 模块用于将 `content` 字段向量化，而 `generative-openai` 模块用于生成响应。我们将消息的角色（“user”或“assistant”）存储在 `role` 字段中，消息内容存储在 `content` 字段中，消息的索引（计数器）存储在 `index` 字段中。

OpenAI GPT 负责生成用户和助手的响应。

最终用户不会看到消息来自“user”或“assistant”，因为我们将定义两个与用户和助手完全不同的角色。我们还将为用户和助手定义两种不同的个性。所有内容都在提示中定义。

当助手响应初始提示时，我们将响应和上下文（由 Weaviate 生成）都包含在发送给用户的提示中。相同消息的音频文件保存在“static”目录中。消息也存储在 Weaviate 中。用户收到包含助手消息和来自 Weaviate 上下文的提示。然后用户用一条消息进行响应。此过程重复进行，直到对话结束。

以下是主路由的代码：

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
    and always related to the main topic:""" +  topic + """

    Following text describes the current context:

    {content}

    This is the last message from the user:

    """ + previous_message + """

    If the counter is greater than""" + str(conversation_length) + """.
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
        result_text = full_result['data']['Get'][weaviate_class_name][0]['_additional']['generate']['groupedResult']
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

接下来，我们需要定义上面代码中使用的函数，即 `weaviate_save_data`、`generate_response` 和 `text_to_speech`。

它们如下：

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
    )
```

```python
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

我们还需要定义一个路由，用于创建模式并删除任何现有的会话和数据：

```python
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
```

此函数调用了另外两个函数：`weaviate_delete_data` 和 `weaviate_create_schema`：

```python
def weaviate_create_schema():
    try:
        # 创建模式
        weaviate_client.schema.create(schema)
        app.logger.debug(
            "模式创建成功。"
        )
    except Exception as e:
        app.logger.error(
            f"创建模式失败：{e}"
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
            f"删除类时发生错误：{e}"
        )
        return {
            "error in weaviate_reset": str(e)
        }, 500
```

当我们组合所有代码时，就得到了以下的 “app.py” 文件：

```python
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
# 对话长度
conversation_length = 3
# 定义对话的主要主题
topic = "Joe Biden"
# 用户对助手的初始消息
initial_prompt = f"让我们来谈谈这个话题 {topic}。"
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

```python
def weaviate_create_schema():
    try:
        # 创建模式
        weaviate_client.schema.create(schema)
        app.logger.debug(
            "模式创建成功。"
        )
    except Exception as e:
        app.logger.error(
            f"创建模式失败：{e}"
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
            f"删除类时发生错误：{e}"
        )
        return {
            "error in weaviate_reset": str(e)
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
擅长轻松的双关语和带有巧妙转折的冷笑话。
把 Max 想象成一个阳光的朋友，
能在每种情况下找到乐趣，
并通过适合全家的幽默分享出来。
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
        将聪明的俏皮话与一丝讽刺相结合。
        你是一个热爱文字游戏和荒诞事物的冒险家，
        经常用一个巧妙的转折让你感到惊讶。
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
```

## 为两个角色定义共享提示词

```python
base_prompt = """
You are in the middle of an ongoing conversation.
No need to say "hi" or "hello".
Then, ask a question or share something interesting.
Don't be boring.
Stick as much as possible to the topic.
Topic can change but not too abruptly.
When it changes, it should be a smooth transition
and always related to the main topic:""" + topic + """

Following text describes the current context:

{content}

This is the last message from the user:

""" + previous_message + """

If the counter is greater than""" + str(conversation_length) + """.
Both you and the user should end the conversation.
The counter is now: """ + str(counter)

# Add the personality to the prompt
prompt = personality + "\n" + base_prompt

# Save previous_message from the interlocutor
# to Weaviate before generating the response
if counter == 0:
    # Initial data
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
        result_text = full_result['data']['Get'] \
            [weaviate_class_name][0] \
            ['_additional']['generate'] \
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
            f"An error occurred while getting data: {e}"
        )
        return {
            "error in weaviate_data": str(e)
        }, 500
```

代码中定义的主要话题是“乔·拜登”。你可以随意将其修改为任何你选择的话题。你还可以灵活地更改角色的名称和个性。角色的声音也可以进行调整。

要启动 Flask 应用和 Weaviate 服务器，请执行以下命令：

```bash
docker-compose up --build
```

第一步是通过调用 `/init` 路由来初始化对话：

```bash
curl -X GET http://localhost:5000/init
```

随后，通过调用 `/chat` 路由来发起对话：

```bash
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

回复的音频文件存储在“static”目录中。

接下来，再次调用 `/chat` 路由以接收用户的回复：

```bash
curl -X GET http://localhost:5000/chat?role=user
```

继续这个过程。在发送一定数量的消息后，一个角色会结束对话，随后另一个角色也会结束，这标志着对话的完成。你现在可以收听“static”目录中的音频文件来回顾对话（按自然顺序播放音频文件：0.mp3, 1.mp3, 2.mp3, ...）。

## 使用 AI 头像模型

这里的目标是创建一个可以用来可视化对话并使其更具吸引力的“会说话的头像”。有许多工具可以用来创建 AI 头像，例如 Synthesia<sup>83</sup>、Rosebud<sup>84</sup> 和 RunwayML<sup>85</sup>。这些工具使用 AI 模型来生成头像的面部表情和唇部动作。你可以通过它们的 API 与其中一些工具集成，这可以在 Flask 应用中完成。

另一个选择是使用像 SadTalker<sup>86</sup> 和 DeepFaceLab<sup>87</sup> 这样的开源工具来制作深度伪造视频。在我们的示例中，我们将使用 SadTalker 来创建会说话的头像。

让我们从安装必要的包开始。

首先，创建一个 Python 3.8 虚拟环境：

```bash
mkvirtualenv -p python3.8 ai_avatar
```

然后，安装必要的包：

```bash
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

- 安装 Python 3.8 并确保将其添加到系统的 PATH 环境变量中。
- 安装 Git。
- 安装 FFmpeg，按照[此教程](https://www.wikihow.com/Install-FFmpeg-on-Windows)操作。
- 通过执行 `git clone https://github.com/Winfredy/SadTalker.git` 下载 SadTalker 仓库。
- 从[此 Google Drive](https://drive.google.com/file/d/1gwWh45pF7aelNP_P78uDJL8Sycep-K7j/view?usp=sharing) 下载检查点和 GFPGAN 模型。
- 以普通非管理员用户身份从 Windows 资源管理器运行 `start.bat`，一个 [Gradio 驱动的](https://www.gradio.app/) WebUI 演示将会启动。

我建议查阅官方的 [SadTalker 文档](https://github.com/OpenTalker/SadTalker)以深入了解安装过程。

此时，项目的文件树结构应如下所示：

<sup>83</sup>https://www.synthesia.io/
<sup>84</sup>https://rosebud.ai/
<sup>85</sup>https://runwayml.com/
<sup>86</sup>https://sadtalker.github.io/
<sup>87</sup>https://github.com/iperov/DeepFaceLab

## 目录结构

```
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

对于头像，你可以使用任何在线工具为用户和助手生成两张不同的图片。或者，你也可以从“SadTalker”仓库中复制图片。一些图片可以在“SadTalker/examples/source_image”目录中找到。

例如：

```
# 用户
cp SadTalker/examples/source_image/art_1.png app/static/user.png

# 助手
cp SadTalker/examples/source_image/art_2.png app/static/assistant.png
```

现在，你可以执行以下命令来开始使用第一个音频文件创建视频：

```
python SadTalker/inference.py --driven_audio ../app/static/0.mp3 --source_image ../app/static/user.png --enhancer gfpgan
```

对第二个音频文件重复相同的过程：

```
python SadTalker/inference.py --driven_audio ../app/static/1.mp3 --source_image ../app/static/assistant.png --enhancer gfpgan --result_dir app/static
```

以此类推。
你可以使用脚本来自动化这个过程（假设你使用的是 Linux 并且有 10 个音频文件）：

```
#!/bin/bash

# 循环偶数
for i in {0..10..2}; do
    python SadTalker/inference.py --driven_audio app/static/$i.mp3 --source_image app/static/user.png --enhancer gfpgan --result_dir app/static
done

# 循环奇数
for i in {1..10..2}; do
    python SadTalker/inference.py --driven_audio app/static/$i.mp3 --source_image app/static/assistant.png --enhancer gfpgan --result_dir app/static
done
```

结果将是每个音频文件对应一个视频文件，保存在“static”目录中。

## 下一步是什么？

在本章中，我们学习了如何使用 OpenAI 的模型和 Weaviate 创建一个自主的 AI 对 AI 讨论系统。我们还学习了如何使用 AI 头像来可视化对话并使其更具吸引力。我们使用了 SadTalker 来创建说话的头像，但你也可以使用其他工具，如 Synthesia、Rosebud 或 RunwayML。你也可以使用开源工具，如 SadTalker 和 DeepFaceLab 来制作深度伪造视频。

作为下一步，为了巩固你的理解和技能，你可以实现一个 AutoGPT 应用程序，用户可以输入一个主题，应用程序将生成两个以上 AI 代理之间的对话，每个代理代表该主题的不同观点或专业知识。这些 AI 代理可以模拟小组讨论，提供多样化的见解、论点和视角。例如，在关于气候变化的讨论中，一个代理可以代表环境科学家，另一个代表经济学家，第三个可以是政策制定者。对话将根据输入的主题展开，每个 AI 代理根据其分配的角色进行贡献，从而对该主题进行多方面的探索。

## 后记

感谢你花时间探索 OpenAI 生态系统。我相信，这段穿越 AI/ML 前沿领域的旅程，重点关注 OpenAI API 及其配套的工具和技术，是富有成效的。

GPT 模型代表了我们与自然语言交互方式的重大技术转变，标志着 AI 应用程序发展的一次真正变革。

GPT 模型的独特能力及其在适当 AI 框架架构内的潜在应用，使其成为任何工具包中不可或缺的补充。这个工具有可能提供所需的杠杆作用，以推动当前 AI 的边界。

通过加入我的开发者社区 [www.faun.dev/join](http://www.faun.dev/join)，保持联系并随时了解 Python 和 AI/ML 生态系统的所有最新发展。订阅者每周会收到一份新闻通讯，将精选的最佳读物直接发送到他们的收件箱。这些新闻通讯汇集了 AI 和软件工程社区专家分享的智慧。不要错过这个机会，随时了解 AI 和软件工程领域不断演变的趋势。

我很高兴能与你同行，并期待与你分享更多见解。请随时与我分享你的感想和反馈。我热切期待收到你的来信并进行有意义的对话。


# 面向开发者的生成式AI工具：实用指南

版权所有 © 2023 SitePoint Pty. Ltd.

电子书 ISBN：978-1-925836-59-2

- **作者：** Timi Omoyeni
- **封面设计：** Volodymyr Boyarinov
- **技术编辑：** Christian Heilmann
- **系列编辑：** Oliver Lindberg

# 版权声明

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、存储于检索系统或传播本书的任何部分，除非在评论文章或书评中简短引用。

# 免责声明

作者和出版商已尽一切努力确保本书中信息的准确性。然而，本书所含信息按“原样”出售，不附带任何明示或暗示的保证。作者和 SitePoint Pty. Ltd.，以及其经销商或分销商，均不对因本书所含说明或所描述的软件或硬件产品直接或间接造成的任何损害承担责任。

# 商标声明

本书并非在每次出现商标名称时都加以标注，而仅以编辑方式使用这些名称，旨在为商标所有者提供便利，并无侵犯商标的意图。

![](img/71ed64a297b558986c99c7664b8f74d1_0_0.png)

由 SitePoint Pty. Ltd. 出版。

地址：71 Balmain Street, Cremorne, VIC, 3121
澳大利亚

网站：www.sitepoint.com
邮箱：books@sitepoint.com

# 关于 SitePoint

SitePoint 专注于为网络专业人士出版有趣、实用且易于理解的内容。访问 http://www.sitepoint.com/ 可获取我们的博客、书籍、通讯、文章和社区论坛。您将找到大量关于 JavaScript、PHP、设计等方面的信息。

# 关于作者

Timi 是一名前端工程师，专精于使用 Vue.js 构建 Web 应用程序。他也是一名技术撰稿人，乐于为读者简化学习过程。他为 Smashing Magazine 和 Vue Mastery 等平台撰写从 Vue.js 到 Web 可访问性等广泛主题的文章。

# 前言

## 谁应该阅读本书？

本书面向有兴趣在专业工作中使用 AI 工具的开发者。本书不假设读者已具备任何 AI 工具的现有知识。

## 使用的约定

### 代码示例

本书中的代码使用等宽字体显示，如下所示：

```
<h1>A Perfect Summer's Day</h1>
<p>It was a lovely day for a walk in the park.
The birds were singing and the kids were all back at school.</p>
```

您会注意到，我们在本书中使用了某些布局样式来表示不同类型的信息。请注意以下项目。

## 提示、说明和警告

> **嘿，你！**

提示提供有用的小提示。

> **嗯，打扰一下……**

说明是与当前主题相关但非关键的有用旁注。可将其视为额外的信息片段。

> **务必注意……**

……这些重要的要点。

> **小心！**

警告突出显示了可能在过程中让您绊倒的任何陷阱。

# 补充材料

- [https://www.sitepoint.com/community/](https://www.sitepoint.com/community/) 是 SitePoint 的论坛，可就任何棘手问题寻求帮助。
- **books@sitepoint.com** 是我们的电子邮件地址，如果您需要联系我们报告问题或出于任何其他原因。

# 第一章：AI 聊天机器人简介：ChatGPT vs. Bing Chat vs. Bard

人工智能（AI）已成为焦点一段时间，它在全球范围内引发了不同的意见。虽然一些人对 AI 的进步充满热情并表示欢迎，但另一些人则对就业保障、伦理道德以及用户数据隐私等问题提出了担忧——这些都是合理的关切。人工智能绝非一个新话题或新技术领域，但开发者们多年来一直在努力改进这项技术，并推出由 AI 驱动的新工具。

在本系列中，我们将探讨当今我们所看到的一些 AI 应用，以及 AI 如何成为我们工程师日常工作中非常有用的工具。AI 的创新带来了一些明显的好处，例如效率和生产力的提升。一个很好的例子是 [GitHub Copilot](https://github.com/features/copilot)，一个由 AI 驱动的结对编程伙伴，它帮助工程师改进标准实践、编写更好的测试并提高生产力。

[OpenAI](https://openai.com/) 开发的语言模型 ChatGPT 的推出，引发了近期围绕 AI 的热议。竞争对手公司也推出了其他几款由 AI 驱动的聊天机器人。鉴于当前 AI 驱动的聊天机器人的激增，现在是时候审视一下聊天机器人及其工作原理了。

在本部分，我们将探讨聊天机器人是什么、它们的历史以及当今聊天机器人的现状。我们还将比较新推出的聊天机器人，如 ChatGPT、Bing Chat 和 Bard。

## 聊天机器人简介

[聊天机器人](https://en.wikipedia.org/wiki/Chatbot)是一种旨在通过文本或语音交互（通常是在线）来模仿人类对话的软件应用程序。聊天机器人最早出现于 1966 年，当时一位名叫 Joseph Weizenbaum 的麻省理工学院教授创建了 [ELIZA](https://en.wikipedia.org/wiki/ELIZA)，这是一个早期的[自然语言处理](https://en.wikipedia.org/wiki/Natural_language_processing)计算机程序，旨在探索人与机器之间的交流。

下图（[来自维基百科](https://en.wikipedia.org/wiki/ELIZA)）展示了 ELIZA 的运行情况。

![](img/71ed64a297b558986c99c7664b8f74d1_5_0.png)

1994 年，计算机科学家 [Michael Mauldin](https://en.wikipedia.org/wiki/Michael_Mauldin) 在发明了 [Verbot](https://en.wikipedia.org/wiki/Verbot)（一个用于 Windows 和 Web 的聊天机器人程序和人工智能软件开发工具包）之后，决定将这类程序称为“聊天机器人”。

## 聊天机器人的演变

ELIZA 之后，聊天机器人继续发展，用途各异，从娱乐（如 [Jabberwacky](https://en.wikipedia.org/wiki/Jabberwacky)）到医疗保健（如 [PARRY](https://en.wikipedia.org/wiki/PARRY)）。这一时期创建的聊天机器人旨在模仿不同情况下的互动。但在 1992 年，Creative Labs 构建了 [Dr Sbaitso](https://en.wikipedia.org/wiki/Dr._Sbaitso)，一个具有语音合成功能的聊天机器人。这是机器学习首次被集成到聊天机器人中，尽管它只能识别有限的或预编程的响应和命令。

下图展示了 Dr Sbaitso 的界面。

![](img/71ed64a297b558986c99c7664b8f74d1_5_1.png)

1995 年，另一个名为 ALICE（[人工智能语言互联网计算机实体](https://en.wikipedia.org/wiki/ALICE_(chatbot))）的聊天机器人被开发出来——这是一个使用启发式模式匹配进行对话的程序。

这一时期发布的所有聊天机器人都被称为**“基于规则的聊天机器人”**，因为它们都基于人类开发者或对话设计师创建的一组预定义规则和模式来生成响应。这意味着这些聊天机器人的灵活性有限，因为它们依赖于预定的规则。它们缺乏从用户消息中学习并生成新响应的能力。此类规则的示例包括：

- 如果用户询问产品定价，则提供有关定价计划的信息。
- 如果用户提到技术问题，则提供故障排除步骤。
- 如果用户表示感谢，则回复感谢信息。

2001 年，ActiveBuddy, Inc. 公开推出了一款名为 SmarterChild 的新聊天机器人。它是一个智能机器人，分布在全球即时通讯网络（AIM、MSN 和 Yahoo Messenger）上，能够提供从新闻、天气、体育、股票信息等各类信息，并允许用户玩游戏，还可以访问麻省理工学院 [Boris Katz](https://example.com) 的 START 自然语言问答系统。它是革命性的，因为它展示了对话式计算的力量，在许多方面可以说它是 Siri 的前身。

聊天机器人的下一组显著发展出现在 2010 年代，部分原因是网络的发展和原始数据的可用性。在此期间，自然语言处理（NLP）取得了巨大进展，因为表示学习和深度神经网络式的机器学习方法在 NLP 中变得普及。

这一时期的一些成就包括：

- **深度学习和神经网络。** [循环神经网络](https://example.com)（RNN）取得了重大进展，使其能够捕获复杂的语言模式、上下文关系和语义理解，从而显著提高了聊天机器人的性能。
- **情感分析和情绪理解。** 2010 年代，情感分析和情绪理解被添加到 NLP 技术中。聊天机器人也整合了这些能力，使其能够识别用户的情绪和情感，并做出适当的回应。这一发展增强了聊天机器人提供共情和个性化互动的能力。
- **命名实体识别和实体链接。** 当 Alan Ritter 在社交媒体文本的 NER [开创性实验](https://example.com)中使用基于常见 Freebase 实体类型的层次结构时，命名实体识别（NER）和实体链接的过程也得到了改进。
- **上下文理解和对话管理。** 语言模型在理解和维持对话上下文方面变得更加熟练，因此聊天机器人在处理对话时表现更好，能够提供更连贯的响应。强化学习技术也改善了互动的流畅性和质量。

## 语音激活的虚拟助手。
从20世纪90年代到2010年代，自然语言处理、人工智能和语音识别技术等领域取得了巨大发展。这些技术的结合催生了智能的、语音激活的虚拟助手，其音频质量优于Dr Sbaitso——第一个语音操作的聊天机器人。这一时期开发的助手中，一个显著的例子是[苹果的Siri](https://www.apple.com/siri/)，它于2011年发布，在普及与聊天机器人进行语音交互方面发挥了关键作用。

## 消息平台和API的集成。
由于人工智能领域的进步，Facebook、Slack、WhatsApp等消息平台越来越多地采用聊天机器人。这些平台还通过提供API和开发者工具，使用户能够开发并集成具有不同功能的个性化聊天机器人，所有这些最终促使聊天机器人在各个行业得到采用。

所有这些进步使得构建能够进行更好对话的聊天机器人成为可能。它们对主题的理解更深入，提供的体验也优于其前身那种脚本化的感觉。

# 大型语言模型

在互联网早期，搜索引擎不如现在这样精确。[Ask.com](https://www.ask.com/)（最初称为Ask Jeeves）是第一个允许用户用日常自然语言获取问题答案的搜索引擎。自然语言搜索使用自然语言处理，这是一个利用大量数据运行统计和机器学习模型，以推断复杂语法句子含义的过程。这使得计算机能够理解并与人类语言交互，并为各种应用铺平了道路。自然语言处理促进了显著的演变，催生了大型语言模型的出现。

**大型语言模型**是一种计算机化的语言模型，可以执行各种自然语言处理任务，包括生成和分类文本、以类人方式回答问题以及将文本从一种语言翻译成另一种语言。它在大量文章、维基百科条目、书籍、互联网资源和其他输入上进行训练，因此可以学习如何根据这些来源的数据生成响应。

大多数大型语言模型的底层架构是以下两种类型之一：

- 双向编码器表示转换器（[BERT](https://arxiv.org/abs/1810.04805)）
- 生成式预训练转换器（[GPTs](https://openai.com/research/gpt-4)）

这些大型语言模型都基于转换器模型架构。转换器是一种神经网络架构，它彻底改变了自然语言处理领域，并使得开发强大的大型语言模型成为可能。

它使用[自注意力机制](self-attention mechanisms)来计算输入序列的加权和，并动态确定序列中哪些标记彼此最相关。

下图描绘了转换器模型架构的工作原理。

![](img/71ed64a297b558986c99c7664b8f74d1_9_0.png)

# 大型语言模型如何工作

为了理解大型语言模型如何工作，我们必须首先了解它们是如何训练的。使用来自书籍、文章和互联网各部分的大量文本，它们学习单词之间的模式和联系。这是第一步，称为**预训练**。它利用分布式计算框架和专用硬件，如图形处理单元或张量处理单元，以实现高效的并行处理。完成此步骤后，预训练模型仍需要知道如何有效地执行特定任务，这就需要微调。

**微调**是训练大型语言模型的第二步。它涉及在特定任务或数据集上训练模型，使其更加专业化，并对特定应用更有用。例如，可以在文本补全、翻译、情感分析或问答等任务上对大型语言模型进行微调。

# 聊天机器人的现状

如今，我们拥有比以往任何时候都更强大的聊天机器人。它们可以执行更复杂的任务，也更擅长处理对话。这是因为人工智能、自然语言处理、机器学习取得了重大进步，同时计算能力和互联网速度也有所提升。

聊天机器人持续利用这些进步。这些进步的一些显著方面包括：

- **先进的人工智能模型。** 先进人工智能模型的引入在近年来彻底改变了聊天机器人的能力。像OpenAI的GPT系列这样的模型极大地推动了自然语言处理和机器学习的边界。这些模型在广泛的数据集上进行训练，可以生成与上下文相关的响应，使与聊天机器人的对话更具吸引力和人性化。
- **多渠道和多模态能力。** 聊天机器人不再局限于单一平台或界面，因为它们可以无缝地在网站、消息应用/平台和移动应用等渠道上运行。尽管它们通常需要付费，但聊天机器人也已超越基于文本的交互，现在支持多模态输入，包括图像和语音，为用户提供了通过不同媒介参与的自由。
- **持续学习和适应性。** 聊天机器人通过用户交互持续学习和改进，采用强化学习和反馈机制，使其响应能够随时间调整，从而优化性能并更好地满足用户需求。
- **行业应用。** 聊天机器人在各行各业都找到了广泛的应用。例如，Airbnb利用聊天机器人帮助用户回答常见问题、解决预订问题和寻找住宿，而Duolingo则利用聊天机器人模拟外语学习中的对话并提供反馈。它们还被用于金融机构、医疗保健和电子商务等其他行业。这通常需要为这些机器人提供特定领域的知识，以便它们在各自的应用场景中表现出色。
- **与后端系统集成。** 由于这种巨大的增长，我们现在有了与后端系统和数据库集成的聊天机器人。这使它们能够访问并提供最新信息，进一步增强了它们准确、及时地响应用户查询的能力。

由于所有这些发展，我们现在拥有了更智能的聊天机器人，能够处理不同规模的多项任务，从在您喜欢的餐厅预订座位，到对各种主题进行广泛研究并提供参考，再到解决软件开发中的技术问题。我们今天一些最受欢迎的聊天机器人包括谷歌的[Bard](https://bard.google.com)、微软的[Bing Chat](https://www.bing.com/chat)和OpenAI的[ChatGPT](https://chat.openai.com)，它们都由大型语言模型驱动。

# ChatGPT

ChatGPT（聊天生成式预训练转换器）是一个基于转换器架构模型构建的人工智能程序。它在大量文本数据和代码上进行训练，可以生成自然语言响应、编写代码、翻译语言等。它由OpenAI开发，并于2022年11月30日推出。在推出后的几天内，它就拥有了超过一百万用户。到2023年1月，它拥有约[1亿](https://www.reuters.com/technology/chatgpt-sets-record-fastest-growing-user-base-history-report-says-2023-02-01/)月活跃用户。这种快速的用户增长也导致人工智能重新成为个人和公司关注的热门话题。

ChatGPT建立在GPT-3.5和GPT-4之上，这两者都是OpenAI专有的基础GPT模型系列的产物。

# ChatGPT的功能

ChatGPT有许多令人惊叹的功能，其中一些我们将在下面探讨：

- **自然语言理解。** 基于ChatGPT训练所用的数据类型，它具备生成类人文本的能力，使对话感觉更自然、更引人入胜。它能够理解和生成涵盖广泛主题的响应，既能处理开放式讨论，也能处理特定查询。
- **代码知识。** ChatGPT在大量文本数据和代码上进行了训练，包括编程语言、代码片段、文档，以及在GitHub和Stack Overflow等平台上的讨论。这使得它能够理解和编写多种语言的代码。例如，它可以解决[FizzBuzz](https://en.wikipedia.org/wiki/Fizz_buzz)测试，这是一个流行的面试题，涉及遍历某个范围内的数字，以确定它们是否是3、5或同时是3和5（15、30）的倍数。这由OpenAI [Codex](https://openai.com/blog/openai-codex)驱动，该系统将自然语言转换为代码。

下图展示了ChatGPT对FizzBuzz的响应。

![](img/71ed64a297b558986c99c7664b8f74d1_12_0.png)

- **上下文响应。** ChatGPT最出色的功能之一是能够根据当前对话的流程提供响应。这意味着它能够将用户的消息存储在内存中，以便分析并提供与之相关的未来响应。

下图展示了ChatGPT的上下文响应。

![](img/71ed64a297b558986c99c7664b8f74d1_13_0.png)

- **文本摘要。** ChatGPT的另一个流行功能是能够获取冗长的文本、文档或文章并提供摘要，同时保留关键信息和观点。

下图展示了ChatGPT对一篇文章的摘要。

![](img/71ed64a297b558986c99c7664b8f74d1_14_0.png)

虽然ChatGPT免费版的知识仅限于2021年之前收集的信息，但希望使用它从网络获取最新信息以及其他酷炫功能（如插件）的用户，可以在ChatGPT Plus上实现，这是一个每月收费20美元的高级版本。ChatGPT Plus的一些优势包括：

- **更高的可用性。** 成为ChatGPT Plus用户的好处之一是，即使在需求高峰期，也能无限制地访问该服务。
- **抢先体验新功能。** 随着ChatGPT获得新功能，付费用户将比其他人更早获得这些改进。
- **访问GPT-4。** ChatGPT的免费版目前由GPT-3.5驱动，这已被证明是一个非常强大的模型。然而，OpenAI还有GPT-4，这是一个更强大的语言模型，仅对付费版应用的用户开放。

## ChatGPT的局限性

尽管ChatGPT非常出色，但仍有改进空间：

- **输入敏感性。** ChatGPT目前对用户输入的措辞表现出敏感性，从而导致对相同请求给出不同的响应。例如，当以一种措辞提出问题时，模型可能声称不知道答案，但当同一问题稍作重新表述时，它却能提供正确答案。
- **缺乏更新数据。** ChatGPT的免费版无法访问互联网，因此只能提供截至2021年9月关于某些主题的信息。但是，用户可以通过升级到ChatGPT Plus来获取最新信息。
- **冗长性。** 该模型通常过于冗长，并且过度使用某些短语。这些问题可归因于训练数据中的偏差，其中训练者倾向于更长的响应，认为这样更全面。
- **无法提出澄清性问题。** 该模型存在一个局限性，即当用户的请求模棱两可或不清楚时，它无法向用户寻求澄清。相反，它通常会建议或猜测用户的意图。

## Bing Chat

Bing Chat是一个基于下一代OpenAI大型语言模型[GPT-4](https://openai.com/gpt-4)构建的AI驱动的聊天机器人，它比[GPT-3](https://openai.com/blog/gpt-3-apps)和[GPT-3.5](https://openai.com/blog/chatgpt)更快、更准确、功能更强大。它随2023年2月7日宣布的[Bing](https://www.bing.com/)版本一同推出。目前仅对Microsoft Edge用户可用，因为它与Bing搜索集成在一起。

## Bing Chat功能

Bing Chat的一些功能如下：

- **多语言支持。** Bing Chat的用户不受特定语言的限制，因为它支持通过语音输入和文本输入使用多种语言。
- **最新信息。** Bing Chat与微软旗下的搜索引擎Bing集成，因此可以访问互联网。这使其能够实时为用户提供更新的信息。
- **代码生成。** Bing Chat的另一个令人兴奋的功能是能够读取和编写代码。这是因为它由一个在包含各种编程语言代码示例的大型数据集上训练的语言模型驱动。

下图展示了Bing Chat尝试FizzBuzz测试。

![](img/71ed64a297b558986c99c7664b8f74d1_16_0.png)

- **对话风格。** 作为Bing Chat灵活性的一部分，用户可以根据自己的目标选择对话风格。例如，“更有创意”在尝试起草求职信时效果最佳，而“更精确”在进行工作或作业研究时则是更好的选择。

下图展示了Bing Chat的对话选项。

![](img/71ed64a297b558986c99c7664b8f74d1_16_1.png)

## Bing Chat的局限性

与ChatGPT一样，Bing Chat仍有改进空间：

- **问题数量有限。** Bing Chat用户目前每天可以提问的数量有上限。该限制是在多位用户报告其提供不准确响应或粗鲁回答后设置的。目前限制为每次会话30次聊天，每天总计200次聊天。一旦超过此限制，用户会收到提示，要求在24小时后重试。
- **仅对Microsoft Edge用户可用。** 目前，Bing Chat仅存在于Microsoft Edge浏览器中，因为它与搜索引擎集成，只能从浏览器访问。这使得非Microsoft Edge用户无法利用其众多功能。

## Bard

Bard是由Google AI开发的AI驱动的聊天机器人。它最初由用于对话应用的语言模型（LaMDA）系列大型语言模型驱动。后来，它更新为由[PaLM 2 LLM](https://en.wikipedia.org/wiki/PaLM)（路径语言模型）驱动。PaLM是一种基于Transformer的最先进语言模型，具有改进的多语言、推理和编码能力，使用类似于UL2（[统一语言学习器](https://en.wikipedia.org/wiki/Unified_Language_Learner)）的混合目标进行训练，这是一种突破性的语言预训练范式，可提高语言模型在所有给定设置和数据集中的有效性。

Bard于2023年3月21日首次以有限容量发布，具体取决于用户的位置，最终于2023年5月10日向公众开放。

## Bard功能

Bard拥有许多有趣的功能和能力，其中一些如下：

- **多种响应选项。** Bard提供了让用户在多种可用响应之间切换的能力，而无需重新表述他们的消息。这为用户提供了针对同一问题或请求的多种答案，以便他们能够对请求有不同、更好和更清晰的理解。

下图展示了Bard提供多种答案。

![](img/71ed64a297b558986c99c7664b8f74d1_17_0.png)

- **语音输入。** Bard提供语音功能，用户可以使用语音进行交互。当试图口述长句时，此功能非常方便，同时也便于无障碍访问。
- **代码解释。** Bard还可以充当同行编码伙伴，因为它能够理解和解释代码片段。虽然相关代码可能并不总是准确，但它可以作为理解该代码块的良好起点。

下图展示了Bard解释一段代码片段。

![](img/71ed64a297b558986c99c7664b8f74d1_18_0.png)

## Bard的局限性

自发布以来，Bard凭借其众多功能，在研究助手和个人助手方面都证明了相当大的用处，但它仍在开发中，存在一些局限性。其中一些局限性如下：

- **偏见。** Bard是在可能存在偏见的文本和代码数据集上训练的，因此其响应可能存在偏见。
- **不一致性。** Bard有可能提供不一致和不准确的响应，这可能导致用户混淆。用户在考虑从Bard获取信息的可靠性时，注意这些不一致性并进行批判性评估非常重要。
- **安全性。** Bard能够生成可能有害或冒犯性的内容，这可能基于用户的原始输入。为确保负责任的使用，谨慎行事并了解与Bard相关的局限性非常重要。

## 总结

自第一个聊天机器人ELIZA以来，聊天机器人已经取得了长足的进步。在过去几年中，人工智能和机器学习领域取得了大量的发展和增长，出现了更先进的语言模型和自然语言处理技术。尽管取得了这些进展，聊天机器人仍然远非完美，因为人们对其存在诸如[幻觉](https://example.com)等问题表示担忧。但有一点是明确的：这个领域将持续发展和改进。

在下一个教程中，我们将探讨如何利用人工智能和聊天机器人技术的最新进展来增强我们的学习和技能获取。

# 第二章：生成式AI如何增强开发者的工作

成为程序员没有捷径可走。学习成为一名软件工程师需要大量的时间和精力，而且由于软件行业变化迅速，学习过程必须持续进行。值得庆幸的是，既有帮助学习过程的协作性行业实践，也有新的、更好的工具来帮助开发者在这个不断发展的行业中快速上手并*保持*领先。

软件工程师面临着高效工作以及跟上技术、编程语言和最佳实践发展的巨大压力。在本教程中，我们将介绍如何利用人工智能的力量来入门编程、高效工作，并作为软件工程师持续成长。特别地，我们将重点关注那些正在革新结对编程的工具，结对编程是学习Web开发技能和保持知识更新的基本实践。我们还将探讨如何使用这些工具来提高效率和代码质量。

## 软件开发中的学习

维基百科将[学习](https://en.wikipedia.org/wiki/Learning)定义为获取新理解、知识、行为、技能、价值观、态度和偏好的过程。学习是一段终身的旅程，从我们出生的那一刻就开始了，包括学习爬行、走路、说话以及我们需要掌握的所有其他技能，以便在这个世界上作为完全成熟的参与者发挥作用。如今，我们甚至看到了[能够学习的机器](https://en.wikipedia.org/wiki/Machine_learning)的兴起，这是近期人工智能发展力量的关键。

学习的能力和意愿是成为成功专业开发者的关键——无论我们发现自己处于需要掌握新技能的情境中，还是我们经过深思熟虑后决定学习新事物（称为**有意学习**）。无论哪种方式，我们都需要能够在明确意图的驱动下，寻求信息、资源或学习机会，以实现特定成果。

即使我们计划专攻一个狭窄的工程领域，软件开发也需要广泛的专业知识和技能。这通常涉及学习新技术，以便理解和执行手头的任务。在技术日新月异的动态世界中，持续学习对我们工程师的生活至关重要。作为专业人士，我们不断遇到不断演进的框架、编程语言和最佳实践。无论经验水平如何，拥抱终身学习对于保持与时俱进和职业发展都变得至关重要。雇主期望工程师精通快速变化的技术进步格局，并具备必要的软件工程技能。因此，投资持续学习是一种战略方法，确保工程师在行业中保持能力和相关性。

为了满足这些期望，许多公司认识到提升员工技能的重要性，并为专业发展分配预算。通过为工程师提供扩展知识和专业技能的机会，公司培养了成长和创新的文化。工程师被鼓励参加专业培训、研讨会或课程，以提升他们的能力。这不仅有利于工程师个人，也提高了组织的整体生产力和竞争力。

以下是持续学习在软件开发中重要的一些原因：

- **个人成长。** 随着工程师不断适应日常工作中使用的工具、框架和语言的变化，这有助于增加他们在这些技术领域的知识储备。这也增加了他们的技能组合，特别是当学习导致掌握新工具（如新的编程语言）时。它还在就业市场上提供了优势，因为雇主和面试官通常会关注那些跟上领域变化的工程师。
- **增强问题解决能力。** 在学习过程中，我们经常面临因不熟悉的情况而产生的挫败感。但通过坚持不懈，我们最终会找到新的、创新的问题解决方法。尽管这是成长型思维的结果，但持续这样做有助于我们发展多种解决问题的方法。
- **跟上行业标准。** 随着技术的不断发展，与之相关的一些行业标准也会发生变化。通过持续学习，开发者可以保持符合这些标准，这对于生产高质量、安全和可维护的代码至关重要。
- **拥抱新挑战。** 持续学习也使开发者能够以开放的心态接受新机会，这些机会可能以多种形式出现，从新项目、新角色到新框架。

## 软件开发中的人工智能

**生成式AI**（也称为GenAI）是一种利用生成模型生成各种媒体的人工智能。这些模型接收大量的训练数据，并用它来学习模式和结构，然后利用这些模式和结构生成具有相似特征的新数据。

生成式AI系统包括大型语言模型聊天机器人，如ChatGPT、Bing Chat和Bard——我们在第一个教程中介绍过——以及其他工具，如文本到图像的艺术系统，如Stable Diffusion、Midjourney和DALL-E。

随着人工智能的迅速崛起，各种AI驱动的工具开始出现在摄影、视频编辑、图像创作、写作以及当然还有编码等领域。公司正在将AI整合到用户的工作流程中——例如Adobe为其设计师提供的[生成式AI](https://www.adobe.com/products/generative-ai.html)。AI分析、处理和理解海量数据的能力，为新一代工具铺平了道路，这些工具可以显著增强软件开发和学习编码的过程。

与AI将取代工程师工作的信念相反，它只是一种能够增强人类能力的工具。AI可以集成到开发者的工作流程中，处理某些繁琐的任务，如测试和调试，使开发者能够减少在平凡任务上的时间，而将更多时间用于有意义和创新的工作。新的AI工具不仅因为帮助开发者更高效地工作而成为福音，还因为它们引入了更快速、更高效、更可靠地学习的新机会。

随着GPT-3.5和GPT-4等语言模型的引入，像ChatGPT和Bing Chat这样的聊天机器人能够理解、编写和解释代码。虽然这些聊天机器人主要存在于浏览器中，但专门为执行与软件开发相关任务而创建的AI驱动工具也开始出现。

GitHub是最早创建能够读取、理解和生成代码的AI驱动工具的公司之一，名为GitHub Copilot，目前由OpenAI Codex提供支持。

### OpenAI Codex

[OpenAI Codex](https://openai.com/blog/openai-codex/) 是由OpenAI开发的一种语言模型，能够解释简单的自然语言命令并代表用户执行操作。这使得为现有应用程序构建自然语言界面成为可能。它是GPT-3的后代，精通十几种编程语言，包括JavaScript、Go、Ruby、Swift、TypeScript和Python。

尽管它是基于GPT-3（一个使用公开可用数据训练的模型）构建的，但Codex还在GitHub上托管的5400万个公共代码库——159GB的代码——上进行了训练，使其更擅长理解和处理代码。

由于其对自然语言的理解，Codex可以接受英语命令，如“创建一个带有阴影和圆角的div”，并生成可工作的代码。它可能并非每次都有效，但它生成的编码解决方案接近预期结果。

下图展示了OpenAI Codex的实际应用。

此外，OpenAI Codex 是一个多功能的编程模型，能够处理各种编程任务，而不仅仅是从头开始编写代码，还包括解释和重构代码。

然而，尽管该模型具备所有这些能力和前景，OpenAI 在 2022 年 3 月关闭了 Codex 的 API 访问权限，转而通过其[研究人员访问计划](https://openai.com/researcher-access-program)提供访问。

## 结对编程

**结对编程**（有时也称为“同行编程”）是软件开发中的一种流程，两名程序员在一台工作站上共同工作，以提高质量、共享知识并提升效率。

在结对编程中，一名程序员担任**驾驶员**的角色——即主动编写代码并实现逻辑的人——而另一名团队成员则担任**观察员**或**导航员**的角色，负责审查正在编写的代码、检查错误、提出改进建议，并从战略角度思考设计。这些角色并非固定不变，可以根据手头的情况随时切换。

结对编程有几个好处，例如：

- **提高代码质量。** 俗语“三个臭皮匠，顶个诸葛亮”正是结对编程的好处之一。它允许两位工程师在逻辑和问题处理方法上做出最佳选择。最终，这会带来更可靠、更易于维护的高质量代码。
- **提升效率。** 通过提高代码库中的代码质量，开发者可以更高效地将时间用于实现新目标和为代码库添加新功能，从而总体上提高生产力。
- **减少错误。** 在结对编程过程中，更容易发现并修复错误。这不仅提高了生产环境中的代码质量，还减少了未来需要修复的错误数量。这使得开发者能够专注于添加新功能和改进软件。
- **有利于技能提升。** 结对编程是让初级团队成员接触高级编码技术的好方法。这也是亲眼目睹经验更丰富的队友如何处理复杂问题并实施高效解决方案的机会。
- **增强代码理解。** 驾驶员和观察员都通过结对编程对代码库有了更深入的理解。这种知识转移确保了团队成员熟悉项目的各个部分。

随着人工智能的发展，结对编程的选择显著增加。在下一节中，我们将探讨一些人工智能驱动的工具示例，这些工具正在证明是软件工程和学习编码领域的变革者。

## 人工智能驱动的结对编程工具

由于在人工智能和语言模型方面所做的大量工作，许多人工智能驱动的结对编程工具开始出现——这些工具能够理解自然语言和代码。现在有一些工具可以处理自然语言并生成代码，将代码从一种语言翻译成另一种语言，以及用英语解释代码块。这些工具为开发者提供了生产力的显著提升和学习新技能的选择。

其中一些工具由 OpenAI Codex、GPT-4 和其他语言模型提供支持。它们包括：

- GitHub Copilot
- Replit 的 Ghostwriter
- Sourcegraph 的 Cody
- Amazon 的 CodeWhisperer

让我们在下面依次看看这些工具。

### GitHub Copilot

[GitHub Copilot](https://github.com/features/copilot) 是一款人工智能驱动的工具，充当结对程序员的角色，允许开发者使用自然语言提供命令，同时直接在代码编辑器中提供多种编程语言的自动补全式建议。

通过分析正在编辑的文件中的上下文，并考虑代码库中的相关文件，Copilot 会考虑细微差别，并提供高度相关且有价值的建议。

Copilot 于 2021 年 6 月 29 日由 GitHub 首次宣布，作为 [Visual Studio Code](https://code.visualstudio.com/) 文本编辑器的扩展进行技术预览，目前由 OpenAI Codex 提供支持。它现在作为 Neovim、Visual Studio、Visual Studio Code 和 JetBrains IDE 套件的扩展向所有人开放。

目前，Copilot 能够建议多行函数、加速测试生成，并过滤掉常见的、有漏洞的编码模式。

GitHub 目前为 Copilot 客户提供两种订阅类型：

- 个人版 Copilot：每月 10 美元或每年 100 美元
- 商业版 Copilot：每用户每月 19 美元

除了 Copilot，GitHub 还提供了一个名为 [Copilot Labs](https://github.com/features/copilot#copilot-labs) 的配套 VS Code 扩展。这是一个独立的扩展，依赖于 GitHub Copilot。它为用户提供访问实验性功能的权限，这些功能有助于改进 Copilot。其一些功能包括：

- **解释代码。** 此功能允许开发者高亮显示一段代码，并要求 Copilot 使用自然语言进行解释。这是一个非常有用的功能，尤其是在处理多人协作的代码库时。借助 Copilot 解释代码的能力，可以减少新团队成员入职或理解代码库所花费的时间。它也为那些学习编码的人提供了增强信心和经验的绝佳资源。
- **编写测试。** 编写测试是软件开发的另一个重要部分，有时可能很繁琐且容易被忽视。借助 [TestPilot](https://github.com/features/copilot#testpilot)，Copilot 可以根据现有代码和文档建议测试。
- **代码翻译。** 语言翻译是 Copilot 的另一项强大功能。它涉及将一段代码从一种语言（如 JavaScript）转换为另一种语言（如 Ruby）。在处理不熟悉的语言时，语言翻译会派上用场。将代码翻译成熟悉的语言可以更容易地理解其工作原理，并为学习新语言提供了一条令人兴奋的新途径。
- **任务自动化。** 编写文档、代码重构、添加注释等重复性任务，如果手动完成，通常很繁琐且容易出错。使用 Copilot 可以更可靠、更高效地处理此类任务。

### Ghostwriter

[Ghostwriter](https://ghostwriter.replit.com/) 是一款由机器学习驱动的结对程序员，可以实时完成代码。它包括用于生成、转换和解释代码的工具，以及一个编辑器内搜索实用程序，帮助开发者在不离开编辑器的情况下查找和导入开源代码。它由 Replit 创建，于 2022 年 9 月 8 日首次宣布进行 Beta 测试，然后于 2022 年 10 月 31 日向公众开放。

下图展示了 Ghostwriter 的转换功能。

Ghostwriter 是使用 [Salesforce 的 CodeGen](https://www.salesforce.com/) 开源大型语言模型（LLM）构建的。它通过多种技术进行了优化，以实现超低延迟和低于 400 毫秒的中位响应时间。

它能够执行以下操作：

- **代码补全。** Ghostwriter 可以在开发者输入时生成代码并提供[自动补全建议](https://www.salesforce.com/)。
- **代码解释。** Ghostwriter 使用 [Explain Code](https://www.salesforce.com/) 功能在编辑器中提供代码的逐步解释。
- **重构代码块。** Ghostwriter 可以使用 [Transform Code](https://replit.com) 功能重构代码块并将其翻译成不同的语言。
- **生成代码。** 当使用自然语言提示（英语）给出命令时，Ghostwriter 也可以[生成代码](https://replit.com)。生成的代码长度可以从几行代码到多个相关函数不等。

结合其所有功能，允许用户自动化重复性任务，并更快、更轻松地重构其代码库。对于那些学习成为软件工程师的人来说，它也是一个很好的资源，能够通过提示解释和生成代码。

Replit 的 Ghostwriter 可以通过 [Pro 计划](https://replit.com)或 [Cycles](https://replit.com)（每月 1,000 个周期）访问。

### Cody

[Cody](https://sourcegraph.com) 是由 Sourcegraph 创建的 AI 编码助手。它通过阅读整个代码库并检查[代码图](https://sourcegraph.com)来编写代码和回答问题。它能够编写单元测试、生成文档注释、总结代码以及生成代码自动补全建议。它可以通过在代码库中寻找上下文来准确预测开发者试图实现的内容，然后再提供自动补全建议。它结合使用 Sourcegraph 的代码图和 LLM 来消除繁琐工作，让人类开发者保持流畅状态。

它还配备了一个聊天界面，完全了解用户的代码库，并允许就代码库以及其他内容（如编码环境）进行提问。它于 2023 年 3 月 23 日首次[宣布](https://sourcegraph.com)。

下图展示了 Cody 在 VS Code 中的情况。

### Cody

Cody 目前对所有新老 Sourcegraph 用户开放。想要尝试 Cody 的用户可以轻松[创建账户](https://sourcegraph.com)并免费开始使用 Cody。这可以通过 [Sourcegraph 网站](https://sourcegraph.com)或 [VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=sourcegraph.cody-ai)来完成。

基于其对代码库的理解，以及根据当前和最近打开的文件提供的额外上下文，Cody 能够执行以下操作：

- **测试生成。** Cody 可以利用其对代码库的知识生成单元测试。
- **自然语言处理。** Cody 能够理解自然语言，因此可以使用自然语言指令来编写和重构代码。
- **自动补全建议。** Cody 会考虑开发者的当前文件和工作流程，并在编码过程中实时提供自动补全建议。
- **聊天机器人。** Cody 还提供了一个了解代码库的聊天机器人界面。该聊天机器人可以利用这些知识来编写代码并回答有关开发者代码库的问题。

## CodeWhisperer

亚马逊的 [CodeWhisperer](https://aws.amazon.com/codewhisperer/) 是一项由机器学习驱动的通用服务，它通过根据开发者的自然语言注释和先前代码提供代码建议，帮助提高开发者的生产力。换句话说，它的工作原理是获取使用英语（自然语言）注释（取决于用户编程语言的注释风格）留下的命令，并将其翻译成可工作的代码建议。

CodeWhisperer 在来自开源仓库、亚马逊内部仓库、API 文档和论坛的数十亿行代码上进行了训练。它由亚马逊开发，于 2022 年 6 月 23 日首次宣布预览，并于 2023 年 4 月 13 日向公众开放。

CodeWhisperer 使用多种上下文线索来驱动推荐，包括源代码中的光标位置、光标之前的代码、注释以及同一项目中其他文件的代码。CodeWhisperer 支持多达 15 种语言，其中对 Java、Python、JavaScript、TypeScript 和 C# 的支持最为完善。

下图展示了 CodeWhisperer 漏洞扫描功能的实际应用。

![](img/71ed64a297b558986c99c7664b8f74d1_30_0.png)

CodeWhisperer 可在[多种 IDE](https://example.com) 中使用，例如 Visual Studio Code 和 JetBrains。然而，语言支持因用户的 IDE 而异。例如，在 [Amazon Sagemaker Studio](https://example.com) 和 [JupyterLab](https://example.com) 上使用 CodeWhisperer 时，仅支持 Python 语言。

CodeWhisperer 目前有一个个人层级计划，对所有开发者免费使用。其部分功能包括：

- **代码生成。** CodeWhisperer 可以使用代码注释生成代码和建议。这旨在将开发者的生产力提高 27%。
- **代码引用。** 当生成的代码与其训练数据相似时，CodeWhisperer 还可以扫描生成的代码以查找仓库 URL 和许可证，从而降低使用该代码的风险，并增强开发者对代码的信心。
- **漏洞检查。** CodeWhisperer 可以扫描代码中难以检测的漏洞，例如 [Open Web Application Security Project](https://owasp.org/) 列出的十大漏洞，并提供有关如何修复此类漏洞的建议。

## 远程结对编程

传统上，结对编程需要两个人物理上在同一地点，共同使用一台电脑。我们上面讨论的 AI 驱动的结对编程工具使我们不必与另一个人搭档，而是与机器协作。

但是，如果你更喜欢与真人协作，即使他们不在同一个房间呢？有一些优秀的远程结对编程选项，不需要驾驶员和领航员位于同一地点。推动远程结对编程的部分动力来自 Covid-19，它迫使许多开发者在家工作。

现在远程结对编程已被广泛采用。[多种工具](https://www.google.com/)允许从任何地方进行远程结对编程，只要有稳定的互联网连接即可。例如：

- [Replit](https://replit.com/)
- [Visual Studio Live Share](https://visualstudio.microsoft.com/services/live-share/)
- [CodeSandbox Live](https://codesandbox.io/)
- [CodePen Pro](https://codepen.io/)

虽然这些工具不一定由 AI 驱动，但我们认为在讨论结对编程的新进展以及学习和发展软件工程技能的机会时，值得一提。

## 在编程中使用 AI 的利弊

我们已经介绍了一些现在可用的新 AI 工具，这些工具可以增强程序员的学习和日常工作，让他们的生活更轻松一些。但关于基于 AI 的编程，我们还应该考虑其他一些事情，至少要提一下，比如它们的利弊。

### AI 在编程中的优势

尽管对于在编程中使用人工智能存在不同的看法，但 AI 有可能以多种方式彻底改变这个行业。其好处包括：

- **任务自动化。** 随着能够生成代码和提供自动补全建议的 AI 编程工具的引入，自动化繁琐任务成为可能，让开发者能够专注于更复杂、更高价值的任务。
- **提高效率。** AI 有可能增强流程和工作流，从而腾出时间专注于更紧迫的任务和业务逻辑。这有可能带来效率和生产力的提升。
- **调试。** 能够处理代码库上下文的 AI 工具（如 Cody）可以使调试代码块、在代码库中搜索错误以及建议可能的解决方案变得更容易。
- **学习。** 学习编程并非易事，AI 工具为初学者和经验丰富的程序员提供了强大的新方式来学习新技能，无需依赖他人的帮助或随机搜索网络来查找信息。

### 在编程中使用 AI 的弊端

尽管有可用的强大工具及其提供的功能，但考虑在编程中使用 AI 的一些挑战和缺点也很重要。其中一些包括：

- **安全漏洞和恶意使用。** AI 驱动的工具可能会引入新的安全漏洞，并容易受到恶意使用。黑客可以利用 AI 生成的代码来渗透系统或发动攻击，因此彻底测试和保护 AI 驱动的软件至关重要。
- **AI 生成代码的合法使用。** AI 生成的代码可能像人类创建的代码一样受到知识产权法的约束。在决定使用此类代码之前，必须确定代码的所有权以及任何相关的版权、专利或许可证。
- **无意的偏见和歧视。** 许多驱动这些工具的模型是在有偏见的公开可用数据/代码上训练的。这可能导致生成表现出歧视性偏见的代码。经验不足的程序员或刚入门的程序员可能会在不知不觉中被引向无益的道路。

## 使用 AI 学习编程的伦理考量

AI 为开发者学习编程和发展技能提供了看似无限的机会。但这样做也伴随着风险，例如：

- **数据隐私和安全。** AI 驱动的系统总是依赖数据来工作，这要求它们收集、存储和处理数据以提供个性化的学习体验。用户的数据必须得到妥善保护，仅用于学习，而不用于商业化、监控或画像等其他目的。
- **偏见和公平性。** AI 模型是在公开可用的数据上训练的，因此它们经常表现出或放大其训练数据中存在的人类偏见和偏见。在学习的背景下，这可能导致不平等的教育机会，甚至强化刻板印象。定期评估和减轻 AI 模型中的偏见，以确保所有学习者获得公平和无偏见的学习体验非常重要。
- **自主性和人类监督。** 虽然 AI 可以成为有价值的学习伙伴，但它不应完全取代人类教师或导师。人类监督对于提供情感支持、道德指导以及解决 AI 可能难以回答的复杂问题至关重要。在 AI 辅助和人类互动之间保持平衡，对于培养全面的学习和工作环境至关重要。

## 总结

由于生成式 AI 仍处于早期阶段，我们应该期待它在未来以越来越多的创新方式得到应用。在帮助软件工程学习、个人发展以及一般学习方面，开发出新的甚至更好的工具的潜力似乎是无限的。

在本教程中，我们探讨了一些新的、基于 AI 的工具，这些工具可以增强开发者的工作，使学习编码和作为程序员工作的过程变得更容易。我们还考虑了在编程和学习编程中应用 AI 所带来的一些伦理问题。

在下一个教程中，我们将详细探讨 AI 驱动工具的好处，考虑编程的几个领域以及我们涵盖的工具如何用于解决这些问题。这将涉及如何使用这些工具来提高生产力的实际示例。

# 第三章：AI辅助结对编程实用指南

到目前为止，我们已经探讨了AI工具如何增强软件工程师的工作。在本教程的最后一部分，我们将探索一些实际案例，了解如何将这些工具整合到我们的日常工作流程中。

## 集成AI工具

虽然我们介绍的一些工具需要付费订阅，但像[Codeium](https://codeium.com/)和[Cody](https://sourcegraph.com/cody)这样的工具是免费的。一旦我们拥有了这些工具的账户（或有效订阅），下一步就是为我们的IDE/文本编辑器安装相应的扩展。大多数工具都为VS Code或Sublime Text等流行编辑器提供扩展。

以Cody为例，如果我们使用VS Code，第一步是为该编辑器安装Cody扩展。下图展示了Cody VS Code扩展的主页。

![](img/71ed64a297b558986c99c7664b8f74d1_34_0.png)

安装完成后，VS Code侧边栏应该会出现一个Cody图标。

![](img/71ed64a297b558986c99c7664b8f74d1_35_0.png)

我们可以点击该图标打开Cody聊天界面。

![](img/71ed64a297b558986c99c7664b8f74d1_35_1.png)

然后我们就可以开始使用Cody的功能了。

既然我们已经成功设置了第一个AI工具，让我们来看看如何将其整合到工作流程中，以实现以下目标：

- 任务自动化
- 调试
- 用作数字导师
- 语言翻译
- 文档编写

## 任务自动化

工程师利用AI工具的一种方式是进行任务自动化。许多平凡重复的任务都可以借助AI编码助手来完成。

![](img/71ed64a297b558986c99c7664b8f74d1_37_0.png)

例如，我们可以让AI助手**生成样板代码**——用于创建带有路由、控制器、模型等的基本REST API等常见任务。这节省了最初搭建项目骨架的时间。

使用Codeium，以下是如何生成样板代码的示例。

![](img/71ed64a297b558986c99c7664b8f74d1_38_0.png)

我们也可以使用Cody来生成样板代码。

![](img/71ed64a297b558986c99c7664b8f74d1_39_0.png)

在这里，我们可以看到，使用像Codeium或Cody这样的AI编码助手，我们能够快速创建一个简单的Express服务器，足以开始定义基本结构和路由。为此，我们需要点击Codeium图标，它应该位于编辑器左侧（或右侧，取决于我们放置图标的位置）的扩展列表中。点击后会打开Codeium聊天界面，允许我们与Codeium服务器进行通信。这比从头手动编写所有样板代码要快得多。

以下是Codeium为我们生成的代码：

```
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`Server listening on port ${port}`);
});
```

使用Cody，我们得到的是：

```
const express = require('express');

const app = express();

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(3000, () => {
  console.log('Server listening on port 3000');
});
```

现在让我们要求AI助手**编写一些测试**。AI工具也可以帮助我们生成测试用例，作为测试代码的起点。这确保了代码从一开始就被测试，这对于保证质量和避免错误非常重要。这可以帮助仍在学习如何编写测试的工程师，也有助于在没有测试的代码库中引入测试驱动开发实践。

以下是如何使用GitHub Copilot Labs实现这一点的示例。

![](img/71ed64a297b558986c99c7664b8f74d1_40_0.png)

我们也可以使用Codeium生成测试。

![](img/71ed64a297b558986c99c7664b8f74d1_41_0.png)

在这个例子中，我们看到了Copilot Labs的测试功能和Codeium的实际应用。为了使其工作，我们需要提供一个函数供其测试：

```javascript
function milliSecondsToDayHourMin = (timeRemaining) => {
  let dayInMilliseconds = 86400000;
  let hourInMilliseconds = 3600000;
  let day = Math.floor(timeRemaining / dayInMilliseconds);
  let hour = Math.floor(
    (timeRemaining - day * dayInMilliseconds) / hourInMilliseconds
  );
  let min = Math.round(
    (timeRemaining - day * dayInMilliseconds - hour * hourInMilliseconds) /
      60000
  );
  let seconds = Math.round(timeRemaining - min / 60);
  const pad = function (num) {
    return num < 10 ? "0" + num : num;
  };
  if (min === 60) {
    hour++;
    min = 0;
  }
  if (hour === 24) {
    day++;
    hour = 0;
  }
  return `${day} : ${pad(hour)} : ${pad(min)}: ${pad(seconds)}`;
};
```

完成此操作后，它能够生成测试用例来覆盖不同的场景，例如有效、无效和边界情况。生成的测试用例可以作为开发人员实施适当测试的良好起点。

以下是Copilot为我们生成的代码：

```javascript
describe('test Untitled_1', function() {
  it('test Untitled-1.milliSecondsToDayHourMin', function(done) {
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(0), '0 : 00 : 00:');
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(60000), '0 : 00 :');
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(3600000), '0 : 01 :');
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(86400000), '1 : 00');
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(172800000), '2 : 00');
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(259200000), '3 : 00');
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(604800000), '7 : 00');
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(604800000), '7 : 00');
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(86400000 + 3600000 +),
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(86400000 + 3600000 +),
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(86400000 + 3600000 +),
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(86400000 + 3600000 +),
    assert.deepEqual(Untitled_1.milliSecondsToDayHourMin(86400000 + 3600000 +),
    done();
  })
})
```

以下是Codeium为我们生成的代码：

```javascript
test("milliSecondsToDayHourMin - should return 0 : 00 : 00 : 00 for 0 millisec
  expect(milliSecondsToDayHourMin(0)).toBe("0 : 00 : 00 : 00");
});

test("milliSecondsToDayHourMin - should return 1 : 00 : 00 : 00 for 86400000 m
  expect(milliSecondsToDayHourMin(86400000)).toBe("1 : 00 : 00 : 00");
});

test("milliSecondsToDayHourMin - should return 1 : 01 : 00 : 00 for 90000000 m
  expect(milliSecondsToDayHourMin(90000000)).toBe("1 : 01 : 00 : 00");
});

test("milliSecondsToDayHourMin - should return 1 : 01 : 01 : 00 for 90060000 m
  expect(milliSecondsToDayHourMin(90060000)).toBe("1 : 01 : 01 : 00");
});

test("milliSecondsToDayHourMin - should return 1 : 01 : 01 : 01 for 90061000 m
  expect(milliSecondsToDayHourMin(90061000)).toBe("1 : 01 : 01 : 01");
});
```

## 调试

AI工具对于调试也很有用。调试是每位工程师无论经验水平如何，每天都要处理的最耗时的任务之一。将AI工具集成到调试工作流程中，可以减少试图理解问题所在的时间。

以下是如何使用Codeium进行调试的示例：

```javascript
function cleanupFounders() {
  const founders = this.orgInfo.founders;
  foundeers.map((document) => {
    delete document.organisation;
    delete document.createdAt;
    delete document.updatedAt;
    delete document.__v;
  });
  this.orgInfo.founders = founders;
}
```

## 欢迎，Timi

今天我能帮你什么？

为什么这段代码不工作？cleanupFounders() {
    const founders = this.orgInfo.founders;
    foundeers.map((document) => {
        delete document.organisation;
        delete document.createdAt;
        delete document.updatedAt;
        delete document.__v;
    });
    this.orgInfo.founders = founders;
},

你提供的代码片段似乎有一个拼写错误。在 `cleanupFounders()` 函数中，你正在对 `foundeers` 数组调用 `map()` 方法，这里应该是 `founders`。

以下是修正后的代码：

```javascript
cleanupFounders() {
    const founders = this.orgInfo.founders;
    founders.map((document) => {
        delete document.organisation;
        delete document.createdAt;
        delete document.updatedAt;
        delete document.__v;
    });
    this.orgInfo.founders = founders;
}
```

经过此修正，`cleanupFounders()` 函数应该能按预期工作，从 `founders` 数组中的每个对象中移除指定的属性（`organisation`、`createdAt`、`updatedAt`、`__v`）。

我们也可以使用 Cody 来调试代码。

![](img/71ed64a297b558986c99c7664b8f74d1_45_0.png)

这是另一个使用 GitHub Copilot Labs 进行调试的示例。

![](img/71ed64a297b558986c99c7664b8f74d1_45_1.png)

从上图中我们可以看到，Codeium 首先理解了 `founders` 变量的声明，发现了代码中的拼写错误，从而指出了代码中的问题。然后，它生成了一个可运行的代码版本（修正了拼写错误），同时解释了函数的真实意图。

以下是 Codeium 修正后的代码：

```
function cleanupFounders() {
  const founders = this.orgInfo.founders;
  founders.map((document) => {
    delete document.organisation;
    delete document.createdAt;
    delete document.updatedAt;
    delete document.__v;
  });
  this.orgInfo.founders = founders;
}
```

使用 Cody，我们也可以通过提供一个函数来进行调试。它随后会生成一个可运行的代码版本，同时解释函数的真实意图。它甚至更进一步，提出了改进代码的额外建议。

在使用 Copilot Labs 的调试功能时，我们需要提供一个函数供其调试。当我们这样做时，可以看到它自动修复了我们的代码，并给出了一个可运行的版本：

```
function cleanupFounders() {
  const founders = this.orgInfo.founders;
  this.orgInfo.founders = founders.map((document) => {
    delete document.organisation;
    delete document.createdAt;
    delete document.updatedAt;
    delete document.__v;
    return document;
  });
}
```

有了这些工具，调试变得更容易、更快捷、更高效。然而，尽管这些工具能帮助我们完成所有这些任务，我们仍然需要检查解决方案以验证代码质量。这样，我们就能将时间花在学习上，而不是调试、搜索互联网以及为代码中的错误而烦恼。

## 将 AI 用作数字导师

得益于人工智能的进步，聊天机器人已经发展成为功能异常强大的工具。它们通过海量数据进行训练，数据来源包括博客、维基百科、公共 GitHub 仓库以及 [Stack Overflow](https://stackoverflow.com/) 等，因此掌握了互联网上广泛的知识（具体取决于聊天机器人平台）。这种能力使得聊天机器人在文本生成或摘要之外的任务中也极具价值。它们擅长协助开发者寻求知识和支持。

例如，想象一位正在探索 TypeScript 的 JavaScript 工程师，遇到了关于两者差异的问题。在这种情况下，向聊天机器人寻求解释通常比传统的 Google 搜索更快、更高效。

下图展示了 Codeium 解释 TypeScript 和 JavaScript 之间的区别。

![](img/71ed64a297b558986c99c7664b8f74d1_47_0.png)

我们可以看到，Codeium 在不到一分钟的时间内就整理出了一份关于 TypeScript 和 JavaScript 区别的详细列表。以下是它对差异的解释：

TypeScript (TS) 是 JavaScript (JS) 的超集，它为 JavaScript 语言添加了静态类型和其他特性。以下是 TypeScript 和 JavaScript 之间的一些关键区别：

1.  静态类型：TypeScript 引入了静态类型，允许你为变量、函数参数和返回值指定类型。这有助于在编译时捕获错误，并提供比 JavaScript 动态类型更好的代码文档和工具支持。
2.  类型推断：TypeScript 拥有强大的类型推断系统，这意味着即使没有显式声明，它也常常能推断出变量和表达式的类型。这减少了显式类型注解的需要，使 TypeScript 代码更简洁。
3.  可选类型：TypeScript 允许你将变量注解为可选的，这意味着它们可以有值或为 `undefined`。这有助于在开发过程中捕获潜在的 `null` 或 `undefined` 值，从而防止某些类型的运行时错误。
4.  严格空值检查：TypeScript 具有严格的空值检查功能，有助于避免 `null` 和 `undefined` 错误。它通过明确变量何时可以具有 `null` 或 `undefined` 值来强制执行严格的空值检查。
5.  高级 JavaScript 特性：TypeScript 支持最新的 ECMAScript (ES) 特性和语法，允许你使用较新 JavaScript 版本的特性，即使这些特性尚未被所有浏览器完全支持。
6.  改进的工具支持：TypeScript 提供了增强的工具支持，包括 IDE 中的自动补全、代码导航、重构和智能错误检查。这有助于开发者更高效地捕获错误和编写代码。
7.  兼容性：TypeScript 向后兼容 JavaScript，这意味着你可以在 TypeScript 项目中包含现有的 JavaScript 代码而无需任何修改。TypeScript 文件可以被转译为 JavaScript，使其能够在任何 JavaScript 运行时或浏览器上运行。

值得注意的是，TypeScript 代码在浏览器或 Node.js 环境中执行之前需要被转译为 JavaScript。这个额外的步骤在 TypeScript 项目中引入了构建过程。然而，静态类型和改进工具支持的好处通常超过了额外的构建步骤。

我们也可以使用 Cody 的聊天功能来获取技术术语和概念的解释。下图展示了 Cody 解释 TDD 的好处。

![](img/71ed64a297b558986c99c7664b8f74d1_49_0.png)

以下是测试驱动开发 (TDD) 的一些主要好处：

-   提高代码质量和设计——TDD 鼓励编写易于测试的小型、模块化代码。这往往能带来更好的整体代码质量和设计。
-   增加测试覆盖率——通过 TDD，你预先编写测试，这有助于确保全面的测试覆盖。
-   更快的反馈——通过在编码过程中频繁运行测试，你可以快速获得更改是否破坏了现有功能的反馈。这有助于尽早发现错误。
-   重构的信心——现有的测试让你有信心重构代码而不破坏现有行为。
-   文档——编写良好的单元测试有效地记录了代码应如何工作。
-   减少调试时间——有了良好的测试覆盖，你往往花在调试上的时间更少，因为测试有助于快速识别问题。

总之，TDD 通过编写测试、编写代码和重构的快速反馈循环，促进编写干净、经过充分测试的代码。这产生了健壮、可维护的代码，并确信更改不会破坏现有功能。

在这个例子中，我们可以看到 Cody 解释了测试驱动开发的好处。它还在答案底部建议了一些后续问题，以防用户对该主题有更多兴趣。

这有助于工程师快速理解关键区别，而无需花费时间在各种博客和文档页面中搜索。这些工具能够非常快速地提供上下文相关且量身定制的响应，这得益于它们在大量与编程主题相关的在线数据上的训练。

除了能够解释技术术语和概念外，AI 驱动的工具还能够通过将代码块分解成更小的部分，然后解释代码中每一行和每个变量的作用来解释代码块。

下图展示了 Copilot 解释一段代码。

![](img/71ed64a297b558986c99c7664b8f74d1_50_0.png)

在这里，我们可以看到 Copilot 试图通过将代码分解成更小的部分并解释代码中每一行和每个变量的作用来解释这段代码的功能。这对于仍在学习新语言或框架的工程师来说非常有用。在这个特定的例子中，我们可以看到 Copilot 并没有真正帮助我们理解这个函数，这部分是因为它是从现有代码库中提取的一段代码。

还有其他内置了聊天界面的 AI 驱动工具。这些工具能够帮助我们完成代码翻译、代码生成和代码补全等任务。将聊天界面内置在这些工具中使其更易于使用，因为我们可以轻松地与它们交互并获得所需的结果，而无需离开我们的 IDE。这也使得将这些工具集成到我们的工作流程中变得更加容易。

这些工具的例子包括我们在上一个教程中遇到的两个：

- [GitHub Copilot Labs](https://github.com/features/copilot)（需要有效的 GitHub Copilot 订阅）。下图展示了 VS Code 中的 Copilot Labs 界面。

![](img/71ed64a297b558986c99c7664b8f74d1_51_0.png)

- Sourcegraph 的 Cody。下图展示了 Cody 聊天界面。

![](img/71ed64a297b558986c99c7664b8f74d1_52_0.png)

## 语言翻译

AI 驱动的工具对工程师有用的另一个独特方式是语言翻译。在软件开发中，由于各种原因会产生语言翻译的需求，例如：

- 处理用另一种编程语言编写的代码库（例如，JavaScript 开发者处理一个遗留的 Python 项目）
- 集成来自用其他语言编写的库、框架或服务的代码或 API
- 正在学习新编程语言的初学者，发现示例和文档是用其他语言编写的

借助 AI 驱动的工具，我们可以轻松地在不同编程语言之间翻译代码片段、文档甚至整个文件。这有助于我们通过理解用不熟悉的语言编写的代码示例和文档来更快地学习新语言。

下图展示了 Copilot 将 JavaScript 代码翻译成 Go。

![](img/71ed64a297b558986c99c7664b8f74d1_53_0.png)

在这个例子中，我们有一个名为 `getTimeLeft` 的 JavaScript 函数，我们想将其翻译成 Go：

```javascript
getTimeLeft = (countDownDate) => {
  const now = new Date().getTime();

  // Find the distance between now and the count down date
  const distance = countDownDate - now;
  if (distance < 0) return "EXPIRED";
  // Time calculations for days, hours, minutes and seconds
  const days = Math.floor(distance / (1000 * 60 * 60 * 24));
  const hours = Math.floor(
    (distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)
  );
  const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
  const seconds = Math.floor((distance % (1000 * 60)) / 1000);
  const pad = function (num) {
    return num < 10 ? "0" + num : num;
  };
  return `${days} : ${pad(hours)}  :  ${pad(minutes)}:  ${pad(seconds)}`;
};
```

使用 Copilot，我们需要高亮显示要翻译的代码块。之后，我们需要点击 Copilot 扩展中的语言翻译部分。

![](img/71ed64a297b558986c99c7664b8f74d1_54_0.png)

执行此操作后，我们应该能在窗口中看到选定的代码，以及各种在 JavaScript、Python、Java、C#、PHP 等语言之间进行翻译的选项，具体选项可能因工具而异。选择 **Go** 后，我们得到如下结果：

```go
func getTimeLeft(countDownDate time.Time) string {
    now := time.Now()
    // Find the distance between now and the count down date
    distance := countDownDate.Sub(now)
    if distance < 0 {
        return "EXPIRED"
    }
    // Time calculations for days, hours, minutes and seconds
    days := distance / (time.Duration(1000) * time.Duration(60) * time.Duration(60) * time.Duration(24))
    hours := (distance % (time.Duration(1000) * time.Duration(60) * time.Duration(60) * time.Duration(24))) / (time.Duration(1000) * time.Duration(60) * time.Duration(60))
    minutes := (distance % (time.Duration(1000) * time.Duration(60) * time.Duration(60))) / (time.Duration(1000) * time.Duration(60))
    seconds := (distance % (time.Duration(1000) * time.Duration(60))) / time.Duration(1000)
    pad := func(num int) string {
        if num < 10 {
            return "0" + strconv.Itoa(num)
        }
        return strconv.Itoa(num)
    }
    return strconv.Itoa(days) + " : " + pad(int(hours)) + " : " + pad(int(minutes)) + " : " + pad(int(seconds))
}
```

我们也可以利用 Codeium 将相同的代码翻译成 Go、Python 和 Java。

![](img/71ed64a297b558986c99c7664b8f74d1_55_0.png)

以下是 Go 输出的一个示例：

```go
package main

import (
    "fmt"
    "time"
)

func getTimeLeft(countDownDate int64) string {
    now := time.Now().UnixNano() / int64(time.Millisecond)

    // Find the distance between now and the count down date
    distance := countDownDate - now
    if distance < 0 {
        return "EXPIRED"
    }

    // Time calculations for days, hours, minutes and seconds
    days := distance / (1000 * 60 * 60 * 24)
    hours := (distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)
    minutes := (distance % (1000 * 60 * 60)) / (1000 * 60)
    seconds := (distance % (1000 * 60)) / 1000

    pad := func(num int64) string {
        if num < 10 {
            return "0" + fmt.Sprintf("%d", num)
        }
        return fmt.Sprintf("%d", num)
    }

    return fmt.Sprintf("%d : %s : %s : %s", days, pad(hours), pad(minutes), pad(seconds))
}
```

需要注意的是，这些建议并不总是完美的，可能需要一些手动调整才能得到想要的结果。然而，对于仍在学习新语言或框架的工程师来说，它们可以作为一个很好的起点。

## 文档

编程的另一个重要方面是文档。文档完善的代码和项目更容易理解、维护和扩展。良好的文档也使得将作者和贡献者的思考过程传递给接手此类项目的人变得容易。

尽管文档有诸多好处，但并非所有项目和代码库都有完善的文档。这可能是由于各种原因，例如缺乏时间、缺乏文档编写技能，或者只是忘记了。借助 Codeium 和 GitHub Copilot 等 AI 驱动的工具，开发者只需点击几下就能为他们的代码和项目生成文档。这对于处理文档很少或没有文档的代码库的工程师来说非常有用。这样，他们就可以为编写代码库文档获得一个良好的起点。

要尝试这一点，让我们看看这段代码片段：

```javascript
import { gsap } from "gsap/dist/gsap";

export default {
  gsapClass: () => {
    return gsap;
  },

  randomMovement1: (element) => {
    gsap
      .timeline({
        defaults: {
          repeat: -1,
          duration: 6,
          ease: "none",
          repeatRefresh: true,
        },
      })
      .to(element, { x: 480, repeat: -1, yoyo: true })
      .to(element, { y: 280, repeat: -1, yoyo: true }, 0)
      .to(element, { x: 280, repeat: -1, yoyo: true }, 0)
      .to(element, { y: 480, repeat: -1, yoyo: true }, 0);
  },

  randomMovement2: (element) => {
    gsap
      .timeline({
        defaults: {
          repeat: -1,
          duration: 6,
          ease: "none",
          repeatRefresh: true,
        },
      })
      .to(element, { x: -300, repeat: -1, yoyo: true })
      .to(element, { y: -180, repeat: -1, yoyo: true }, 0)
      .to(element, { x: -180, repeat: -1, yoyo: true }, 0)
      .to(element, { y: -300, repeat: -1, yoyo: true }, 0);
  },
};
```

下图展示了 Cody 编写文档。

![](img/71ed64a297b558986c99c7664b8f74d1_57_0.png)

我们能够要求 Cody 为我们的 [GSAP](https://gsap.com/) 动画代码生成文档。它能够理解代码并提供关于代码如何用于在页面上制作元素动画的基本解释。这为编写全面的文档提供了一个良好的起点。

以下是我们从 Cody 得到的响应，为我们的 gsap.js 文件编写文档：

此文件导出一个包含创建 GSAP 动画方法的对象。

它从 GSAP 库导入 gsap 以使用其时间线和动画方法。

### 方法

**gsapClass**

- 返回导入的 gsap 实例。

**randomMovement1**

- 创建一个具有无限重复和 yoyo 效果的 GSAP 时间线。
- 通过以随机模式水平和垂直平移提供的元素来制作动画。

**randomMovement2**

- 创建一个具有无限重复和 yoyo 效果的 GSAP 时间线。
- 通过以与 randomMovement1 不同的随机模式水平和垂直平移提供的元素来制作动画。

方法 `randomMovement1` 和 `randomMovement2` 可以通过将元素作为参数传递来以不同的随机模式制作元素动画。

`gsapClass` 方法返回 gsap 实例，可用于创建其他自定义 GSAP 动画。

使用 Github Copilot，我们也可以为我们的代码生成文档。以下是我们如何做到这一点的一个示例。

Copilot 能够理解代码并提供其功能的基本解释。这为编写全面的文档提供了一个良好的起点。

## 总结

借助提供自动化日常任务、调试代码块、指出问题、建议可能的解决方案、帮助浏览代码库、提供代码片段以及函数名和注释、准备文档以及将代码翻译成不同语言等功能的 AI 工具，开发者可以节省大量时间，从而专注于工作中更重要（也更有趣）的方面，例如学习和构建。AI 工具提供的所有这些好处都带来了效率的提升。

考虑到 AI 工具的发展速度以及它们被纳入开发者工作流程的速度，可以肯定地说它们将长期存在。目前还有其他令人兴奋的新型 AI 产品即将推出，例如 [Copilot for Pull Requests](https://github.com/features/copilot#copilot-for-pull-requests)，它旨在帮助我们更好地编写 PR 描述、进行审查和合并。

在这些教程中，我们探讨了通过结对编程将 AI 工具集成到开发工作流程中的一些好处。我们还通过实际例子了解了如何在结对编程环境中使用 GitHub Copilot 和 Cody 等工具。希望你现在对 AI 驱动的结对编程如何运作以及如何开始使用它有了很好的理解。

正如我们已经强调的，AI 并不是来取代我们的工作。相反，它是来增强我们的工具包，让我们成为更好的工程师。AI 驱动的结对编程是未来，我们应该拥抱它，成为更好的软件工程师。尝试使用这些工具，并了解更多关于它们如何增强你的结对编程体验。
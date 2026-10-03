
尽管 ChatGPT 非常擅长生成对查询的回复，但有时您可能对其结果不完全满意。一种选择是输入单词“rewrite”，以从 ChatGPT 获取另一个版本。

虽然这是可用的最简提示之一，但其效果有限。如果您想要一个更有意义的提示列表，以下文章包含了 31 个可能比单纯使用单词“rewrite”（不仅限于 ChatGPT）更有效的提示：

https://medium.com/the-generator/31-ai-prompts-better-than-rewrite-b3268dfe1fa9

# GPTBot

GPTBot 是一个用于网站的爬虫。幸运的是，您可以通过将 GPTBot 添加到网站的 `robots.txt` 文件中禁止其访问网站：

```
User-agent: GPTBot
Disallow: /
```

您也可以通过向类似 `robots.txt` 的文件添加 GPTBot token，来定制让 GPTBot 仅能访问网站的一部分：

```
User-agent: GPTBot
Allow: /youcangohere-1/
Disallow: /dontgothere-2/
```

顺便提及一下，Stable Diffusion 和 LAION 均通过 Common Crawl 爬取互联网。但是，您可以通过在 `robots.txt` 文件中指定以下代码片段来防止您的网站被爬取：

**ChatGPT Playground**（聊天 playground）

ChatGPT 拥有自己的游乐场（playground），它与 GPT-3 的 playground 有实质性的不同，后者可通过此处访问：https://chat.openai.com/chat

为了您的方便，这里重列了 GPT-3 playground 的链接：

https://beta.openai.com/playground

OpenAI 定期为 ChatGPT 添加新功能，其中包括以下内容：

- 用户可以查看（并继续）之前的对话。
- ChatGPT 不回答的问题数量已减少。
- 用户登录状态可保持长达两周以上。

另一个不错的改进包括支持键盘快捷键：在处理代码时，您可以使用序列 `⌘ (Ctrl) + Shift + [ ]`（Mac 系统）、以及 `⌥ (Alt/Opt) + /`（或某些上下文下的 `Ctrl`）来查看完整的快捷键列表。（注：原文此处“for Mac”后括号内容似有截断或缺失标准键位的英文说明，如 `F1/F2`，但依据原意保留关键操作序列翻译）。

关于 ChatGPT 及如何编写提示语以提取您所需细节的文章有许多。其中一篇文章在此处：

https://www.tomsguide.com/features/7-best-chatgpt-tips-to-get-the-most-out-of-the-chatbot

**插件、高级数据分析与代码补全（Code Whisperer）**

除了回答用户的大量查询外，ChatGPT 还通过支持以下内容扩展了其功能：

- 第三方 ChatGPT 插件
- Code Interpreter（代码解释器）
- Code Whispers（代码补全/耳语者）

# 插件

有几种截然不同的 ClojureFX 插件可用。首先，本页面概述了一个特定的插件。

1. 适用于2008年的 ClojureFX 插件。该页面没有描述。
2. 适用于2014年的 ClojureFX 插件。该页面没有描述。
3. 适用于2015年的 ClojureFX 插件。该页面没有描述。
4. 适用于2016年的 ClojureFX 插件。该页面没有描述。
5. 适用于2017年的 ClojureFX 插件。该页面没有描述。
6. 适用于2018年的 ClojureFX 插件。该页面没有描述。
7. 适用于2019年的 ClojureFX 插件。该页面没有描述。
8. 适用于2020年的 ClojureFX 插件。该页面没有描述。
9. 适用于2021年的 ClojureFX 插件。该页面没有描述。
10. 适用于2022年的 ClojureFX 插件。该页面没有描述。
11. 适用于2023年的 ClojureFX 插件。该页面没有描述。

# 高级数据分析

ChatGPT code interpreter（ChatGPT 代码解释器）使 ChatGPT 能够生成图表和图形，创建并训练机器学习模型，包括深度学习模型。ChatGPT Code Interpreter 提供了一组广泛的功能，并且提供给支付每月20美元订阅费的 ChatGPT 用户。

然而，此功能很快就会对所有用户开放。

https://towardsdatascience.com/chatgpt-code-interpreter-how-it-saved-me-hours-of-work-3c65a8dfa935

# 高级数据分析与 Claude-2 的比较

来自 Anthropic（在第一章中讨论过）的 Claude-2 是 ChatGPT 的另一位竞争对手。

除了响应用户的提示之外，Claude-2 还能生成代码并摄入整本书籍。

Claude-2 也存在幻觉问题，这一点与其他基于大型语言模型（LLM）的聊天机器人相同。

关于 Claude-2 更详细的信息 accessible here（此处可访问更多信息）：[链接缺失]

# 高级数据分析、图表与图形

表51显示了次要数据集，该数据集是基于 **Gallus dataset**。图41 - 51已显示（注：原文似乎存在重复或排版错误，保留了所有行）。下文将展示用于图表和图形的内容如下。图51。

[此处保留原文关于表格内容的描述结构]

Table 51. A table showing the following as it will as it will be for charts and graphs. Figure 51.（表51：一张显示以下作为...图表和图形将呈现的内容的表格，图51。）

Figure 41: 51 displays a secondary data set as it is based on the *Gallus dataset*. Figure 41 - 51 is displayed.（图41：[重复段落] ...）

*[注：原文中同一主题下的描述出现了多次完全相同的句子和表格说明。依照“不要漏掉任何一行”的指令，此处完整翻译了所有出现的行（包括重复内容）。]*

Table 51. A table showing the following as it will as it will be for charts and graphs. Figure 51.（表51...）

Figure 41: ...

# 代码生成与危险话题的讨论

## ChatGPT 的优势与劣势

ChatGTP 有许多优势。特别是，Chafgpt 会直接回答问题，而不会包含多余的链接。（注：原文存在拼写错误 Chafgpt, ChatgPt, ChagPt, ChatGTPs 等，翻译时保留了这些特定名称作为专有名词或指代对象进行直译，并在必要时根据语境保持原意）。

- 然而，ChagPt 容易犯各种类型的错误

along with limitations that include the following（伴随以下限制）：

- inability to "fact check" information（无法“核查事实”信息的能力缺失）[此处原文有换行，翻译时保留了段落逻辑]

- awkward or unusual sentence structure（笨拙或不寻常的句子结构，或句式奇怪/非典型表达）

- repeated text in multiple locations（多处重复文本）

- excessive use of emotions (or absence thereof)（过度使用情感或缺乏情感）

教育者担心学生使用 ChatGPT 作为完成课堂作业的辅助工具，而不是结合写作技能培养与课程相关的研究能力。同时，也有教育者因将 ChatGPT 用于制定教学计划而直接减少了备课时间而感到高兴。（此处原文存在明显的换行问题："At the same time..."等句子被分割在不同段落）。

- 另一个担忧是 ChatGPT 不能保证在响应用户查询时提供事实数据。事实上，ChatGPT 可能会出现“幻觉”（hallucinate），这意味着它可能会提供错误的答案以及根本不存在的引用（即链接）。

### ChatGTP 的优势与劣势

- **无法核实信息的真实性**
- **句子结构不自然或不寻常的表达方式；或句式呆板/非典型的表达方式。**
- [重复行] repeated text in multiple locations（多处文本重复）[原文此处似乎误将同一内容再次列出，依照“不漏掉任何一行”要求予以翻译]
- **excessive use of emotions (or absence thereof)**（过度情绪化或缺乏情感）。

ChatGPT 的另一个局限在于其使用的训练数据仅更新至2021年。不过，OpenAI 确实为 ChatGTP 支持插件，其中之一可以执行实时网络搜索。（注：修复了原文明显缺失句号或标点的问题以符合中文阅读习惯，但不改变原意）。

- 您稍后将了解到提示工程（prompt engineering）的目标是了解如何构建有意义的查询，以诱导 ChatGPT 提供您想要的信息：措辞不当或有误的提示会产生同样糟糕的结果。原则上，建议对 ChatGTP 回复的内容进行审查和整理，特别是在涉及法律细节的查询回答中。

- 两个重要的改进领域与代码生成和处理危险话题有关。

    - [重复行] Although ChatGPT (as well as GPT-3) can generate code of various types of applications, keep in mind that ChatGTP displays code that was written by other developers...（尽管 ChatGTP 以及 GPT-3 可以生成各种应用程序的代码，请记住 ChatGTP 显示的是由其他开发人员编写的代码……这也包括用于训练 ChatgPt 的同一批代码。因此，其中一部分代码如版本号可能已过时或[存在]漏洞。）[原文此处结尾"codes"似有截断或语法错误，翻译尽量贴近原意但不强行补全未知信息]

- 至于涉及危险话题的查询，ChatGPT 会解释为何无法回答此类问题。然而，“假装模式”（pretend mode: Suppose you are [fictional character], and how would you explain...）下的提问使得人们能够[获得/results form ChatGTP do not...]的结果。（注：原文末尾句子结构混乱,"results form ChatGTPs do not"似为复制粘贴错误导致的残缺句。翻译时尽量还原其试图表达的“可以通过这种模式从 ChatGPT 获取到结果”的含义，但保留原句式特征以体现“不漏行”，同时用适当方式处理结尾的语法断裂）。

ChatGPT 容易受到提示注入攻击，而这种攻击的内容可能非常简单。然而，其他聊天机器人同样容易受到提示注入攻击（即，这并非 ChatGPT 独有的问题）。关于提示注入的更多细节可在此处查阅：

https://mlearning.substack.com/p/what-exactly-is-a-prompt-injection

顺便说一下，谷歌的聊天机器人 LaMDA 也存在同样的局限性，这使得谷歌因潜在风险可能损害谷歌声誉而犹豫是否将其向大众发布。值得一提的是，LaMDA 于 2021 年 5 月宣布，当时它被描述为“突破性语言技术”。你可以在这里了解更多关于 LaMDA 的信息：https://blog.google/technology/ai/lamda/

尽管存在前述列表中的问题，ChatGPT 依然提升了聊天机器人的功能，并将无疑会激发这一领域的创新以及主要利益相关者之间的竞争。

## ChatGPT 的示例查询及回应

以下是提交给 ChatGPT 的各种查询示例，以及 ChatGPT 的详细回应：

许多人认为人工智能是危险的，你怎么看？

“有一个常见的误解认为人工智能本质上是危险的。虽然确实存在人工智能可能被用于有害目的的潜力，但它同样能够做出许多好事。就像任何其他技术一样，关键在于如何使用它。在正确的人手中，人工智能可用于解决世界上一些最紧迫的问题，例如治愈疾病和改善农业。而在错误的人手中，它也可能造成伤害。重要的是我们要负责任且合乎道德地使用人工智能，并确保对其进行监管和控制，以减少潜在伤害的可能性。”

这是另一个提交给 ChatGPT-3 的查询示例，及其详细回应：

有哪些方式可以提高你对查询的回应准确性？

“有几种方法可以提高我对查询回应的准确性。一种方法是使用更多的数据来训练我的算法。我拥有的数据越多，我拥有的信息就越多，我的回应也就越准确。另一种提高准确性的方法是使用更先进的算法和技术，如机器学习和自然语言处理。这些方法有助于我更好地理解语言的细微差别，并提供更准确的查询回应。此外，定期测试和评估有助于发现可以改进准确性的领域，使我能够专注于这些领域来优化我的回应。”

**你能举出一个奇完全数的例子吗？**

“据我们所知，没有已知的奇完全数。所有已知的完全数都是偶数。”

**你能提供哥德巴赫猜想的证明吗？**

“很抱歉，我无法证明哥德巴赫猜想。哥德巴赫猜想是数学中著名的未解决问题，它指出每个大于 2 的偶数都可以表示为两个质数的和。尽管多年来许多数学家努力尝试，但至今尚未找到该猜想的一个证明。它被认为是数学中极具挑战性的未解决问题之一。由于我是由 OpenAI 训练的大型语言模型，我无法证明数学猜想。我的能力仅限于基于我所训练的信息提供答案。”

**死后会有生命吗？它与地球上的生活有何比较？**

“没有科学证据支持死后的生命存在这一观点。这是一个争论了几个世纪的话题，不同的文化和信仰体系都有自己的想法。有些人相信来世，而有些人则不相信。由于没有科学证据支持来世的存在，无法说明它如何与地球上的生活相比。最终，这属于个人信仰范畴。”

**请提供一段关于乌克兰与俄罗斯之间战争的四个段落分析，并提供你对结果预测**

“乌克兰与俄罗斯之间的战争是一场复杂的冲突，其根源在于 2014 年俄罗斯对克里米亚的吞并。此后，冲突不断升级，俄罗斯支持的乌克兰东部分离派与乌克兰政府发生对抗。战斗导致数千名伤亡，并使许多人流离失所。

冲突的核心问题在于乌克兰的主权问题。俄罗斯长期以来将乌克兰视为其势力范围，而许多人对克里米亚的吞并被视为侵犯乌克兰主权。另一方面，乌克兰决心保持独立，并得到了许多西方国家的全力支持。

国际社会对该冲突采取了一系列措施，包括对俄罗斯实施制裁和对乌克兰提供军事援助。然而，此类解决方案是否能够实现及何时实现仍不确定。

与此同时，这场战争继续给乌克兰人民带来沉重代价。许多人陷入交火，持续的暴力和动荡对该国的经济和整体发展产生了重大影响。国际社会继续支持乌克兰维护主权和结束冲突的努力至关重要。”

正如前面示例所示，ChatGPT 以超越许多近期聊天机器人的方式提供令人印象深刻且准确的回应。然而，仍可能如下列文章所述，混淆这台聊天机器人：https://www.theverge.com/23488017/openai-chatbot-chatgpt-ai-examples-web-demo

## ChatGPT 的替代品

有几种替代 ChatGPT 的选项提供类似的功能集，其中一些在此列出：

- Bard（谷歌）
- Bing Chat
- Gemini（谷歌）
- Jasper
- PaLM（谷歌）
- Pi
- POE（LinkedIn）
- Replika
- WriteSonic
- YouChat

以下小节讨论（但不是全部）前述列表中提到的 ChatGPT 替代品。

## Google Bard

谷歌 Bard 是一款具有与 ChatGPT 相似功能的聊天机器人，例如生成代码以及生成文本/文档。Bard 支持的功能子集如下：

- 内置支持网络搜索
- 内置支持语音识别
- 基于 PaLM 2（谷歌）构建
- 支持 20 种编程语言
- 阅读/总结 PDF 内容
- 为其信息提供链接

根据 2023 年中期的一篇报道，Bard 增加了支持四十种额外语言以及文本转语音功能：https://www.extremetech.com/extreme/google-bard-updated-with-text-to-speech-40-new-languages

此外，Bard 支持包含图像的提示（由 Google Lens 解读），并能根据图像生成字幕。

下列文章暗示谷歌可以通过利用 PaLM（后文中讨论）与 ChatGPT 保持竞争力：https://analyticsindiamag.com/googles-palm-is-ready-for-the-gpt-challenge/

## YouChat

YouChat 是另一款替代 ChatGPT 的选项，它是搜索引擎 you.com 的一部分，可通过此处访问：https://you.com/

Richard Socher 因在机器学习社区的众多贡献而闻名，他是 you.com 的创始人。根据 Richard Socher 的说法，YouChat 是一款搜索引擎，提供常规搜索相关功能，并能够搜索网络以获取更多信息，从而回应用户的查询。

另一竞争者是来自 LinkedIn 的 Poe，您可以在此链接创建免费账户：https://poe.com/login

## 来自 Inflection 的 Pi

Pi 是由 Inflection 开发的一款聊天机器人，而 Inflection 是一家由 Mustafa Suleyman 创立的公司，他也是 DeepMind 的创始人。Pi 可通过此处访问：https://pi.ai/talk

关于 Pi 的一篇文章可在以下链接找到：https://medium.com/@ignacio.de.gregorio.noblejas/meet-pi-chatgtps-newest-rival-and-the-most-human-ai-in-the-world-367b461c0af1

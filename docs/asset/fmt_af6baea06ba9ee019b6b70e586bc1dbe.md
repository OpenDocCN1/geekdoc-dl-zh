
2022 年 12 月，Google 的首席执行官就 ChatGPT 作为 Google 搜索引擎竞争对手的潜在威胁发布了“红色代码”：

[`www.yahoo.com/news/googles-management-reportedly-issued-code-190131705.html`](https://www.yahoo.com/news/googles-management-reportedly-issued-code-190131705.html)

根据前文，Google 正在投资资源开发基于 AI 的产品，预计是为了提供能够成功与 ChatGPT 竞争的功能。其中一些基于 AI 的产品也可能生成与 DALL-E 的图形效果相当的画面。实际上，争夺 AI 主导权的竞赛仍在继续，并且无疑将在可预见的未来继续下去。

## ChatGPT 与 Google 搜索的较量

鉴于经常有人猜测 ChatGPT 注定要取代 Google 搜索，让我们简要比较一下 Google 和 ChatGPT 对特定查询的响应方式。首先，Google 是一个使用 Page Rank 算法（由拉里·佩奇开发）的搜索引擎，以及一些对此算法的微调，这些微调是严格保密的。Google 使用这个算法对网站进行排名，并为特定查询生成搜索结果。然而，搜索结果中包括付费广告，这可能会“扰乱”链接列表。

相比之下，ChatGPT 不是一个搜索引擎：它会对给定的查询提供直接回应。用通俗的话说，ChatGPT 会“直截了当”并消除多余的链接。ChatGPT *可能*会产生错误的结果，其后果可能从无害到严重不等。

因此，谷歌搜索和 ChatGPT 都有其优势和劣势，它们在不同类型的查询中表现出色：前者擅长处理具有多方面答案的查询（例如，关于法律问题的问题），而后者擅长处理直接了当的查询（例如，编码问题）。显然，它们在许多其他类型的查询中也表现出色。

根据玛格丽特·米切尔的说法，ChatGPT 不会取代谷歌搜索，她提供了一些关于谷歌搜索和 PageRank 的有趣细节：[`twitter.com/mmitchell_ai/status/1605013368560943105`](https://twitter.com/mmitchell_ai/status/1605013368560943105)

## ChatGPT 自定义指令

ChatGPT 增加了对自定义指令的支持，这使您可以在 ChatGPT 回复您的查询时指定一些偏好。

ChatGPT Plus 用户可以通过访问 ChatGPT 网站并执行以下步骤来启用自定义指令：

```py
Settings > Beta features > Opt into Custom
instructions
```

作为简单的例子，您可以指定您更喜欢以除 Python 以外的语言查看代码。通过 ChatGPT 中的自定义指令，也可以指定一套常见的初始需求用于常规任务。设置自定义指令的详细步骤可在网上找到：

[`artificialcorner.com/custom-instructions-a-new-feature-you-must-enable-to-improve-chatgpt-responses-15820678bc02`](https://artificialcorner.com/custom-instructions-a-new-feature-you-must-enable-to-improve-chatgpt-responses-15820678bc02)

自定义指令的另一个有趣例子来自杰里米·豪沃德，他准备了一套详尽且详细的自定义指令：

[`twitter.com/jeremyphoward/status/1689464587077509120`](https://twitter.com/jeremyphoward/status/1689464587077509120)

当这本书准备印刷时，自定义指令仅适用于已注册 ChatGPT Plus 的用户。然而，OpenAI 表示，到 2023 年底，自定义指令将免费对所有用户开放。

## ChatGPT 在移动设备和浏览器上的应用

ChatGPT 在 2023 年首先对 iOS 设备开放，然后是对 Android 设备。您可以在 iOS 设备上下载 ChatGPT：

[`www.macobserver.com/tips/how-to/how-to-install-and-use-the-official-chatgpt-app-on-iphone/`](https://www.macobserver.com/tips/how-to/how-to-install-and-use-the-official-chatgpt-app-on-iphone/)

或者，如果您有 Android 设备，您可以从以下链接下载 ChatGPT：[`play.google.com/store/apps/details?id=com.openai.chatgpt`](https://play.google.com/store/apps/details?id=com.openai.chatgpt).

您还可以从微软安装 ChatGPT 到 Bing 浏览器：

[`chrome.google.com/webstore/detail/chatgpt-for-bing/pkkmgcildaegadhngpjkklnbfbmhpdng`](https://chrome.google.com/webstore/detail/chatgpt-for-bing/pkkmgcildaegadhngpjkklnbfbmhpdng)

## ChatGPT 和提示

尽管 ChatGPT 擅长对查询生成响应，但有时您可能对结果并不完全满意。一个选项是键入单词“重写”以从 ChatGPT 获取另一个版本。

尽管这是可用的最简单的提示之一，但在有效性方面有限。如果您想要更多有意义的提示列表，以下文章包含了 31 个提示，这些提示有可能比使用“重写”这个词（不仅仅是在 ChatGPT 中）更有效：

[`medium.com/the-generator/31-ai-prompts-better-than-rewrite-b3268dfe1fa9`](https://medium.com/the-generator/31-ai-prompts-better-than-rewrite-b3268dfe1fa9)

## GPTBot

GPTBot 是网站爬虫。幸运的是，您可以通过将 GPTBot 添加到网站的 robots.txt 文件中来禁止 GPTBot 访问网站：

```py
User-agent: GPTBot
Disallow: /
```

您也可以通过将 GPTBot 令牌添加到网站的 robots.txt 文件（类似于文件）来仅对网站的一部分进行 GPTBot 访问：

```py
User-agent: GPTBot
Allow: /youcangohere-1/
Disallow: /dontgohere-2/
```

作为旁注，Stable Diffusion 和 LAION 都通过 Common Crawl 抓取互联网。然而，您可以通过在 robots.txt 文件中指定以下片段来防止您的网站被抓取：

```py
User-agent: CCBot
Disallow: /
```

关于 GPTBot 的更多信息可在网上找到：

[`platform.openai.com/docs/gptbot`](https://platform.openai.com/docs/gptbot)

[`platform.openai.com/docs/gptbot`](https://platform.openai.com/docs/gptbot)

[`www.yahoo.com/finance/news/openai-prepares-unleash-crawler-devour-020628225.html`](https://www.yahoo.com/finance/news/openai-prepares-unleash-crawler-devour-020628225.html)

## ChatGPT 游乐场

ChatGPT 有一个自己的游乐场，您会发现它与 GPT-3 游乐场在实质上有所不同：[`chat.openai.com/chat`](https://chat.openai.com/chat).

为了您的方便，GPT-3 游乐场的链接在此重现：

[`beta.openai.com/playground`](https://beta.openai.com/playground).

OpenAI 定期向 ChatGPT 添加新功能，例如以下功能：

- 用户可以查看（并继续）之前的对话
- 减少了 ChatGPT 不会回答的问题数量
- 用户登录时间超过两周

另一个很好的增强功能包括对键盘快捷键的支持：当与代码一起工作时，您可以使用序列 ![Image](img/transformer-bert-and-gpt-img17.jpg) (Ctrl) + Shift + (对于 Mac) 来复制最后一个代码块，以及序列 ![Image](img/transformer-bert-and-gpt-img17.jpg) (Ctrl) + / 来查看快捷键的完整列表。

关于 ChatGPT 以及如何编写提示以从 ChatGPT 中提取您想要的细节的文章有很多。其中一篇文章在以下位置：

[`www.tomsguide.com/features/7-best-chatgpt-tips-to-get-the-most-out-of-the-chatbot`](https://www.tomsguide.com/features/7-best-chatgpt-tips-to-get-the-most-out-of-the-chatbot)

## 插件、代码解释器和代码精灵

除了回答用户的大量查询外，ChatGPT 通过提供以下支持来扩展其功能：

- 第三方 ChatGPT 插件
- 高级数据分析
- 代码精灵

前面的列表中的每个主题都在以下小节中简要讨论，同时还有一个讨论高级数据分析与 Anthropic 的 Claude-2 的简短部分。

### 插件

可用的 ChatGPT 插件有数百个，一些流行插件的列表可在网上找到：

[`levelup.gitconnected.com/5-chatgpt-plugins-that-will-put-you-ahead-of-99-of-data-scientists-4544a3b752f9`](https://levelup.gitconnected.com/5-chatgpt-plugins-that-will-put-you-ahead-of-99-of-data-scientists-4544a3b752f9)

[`www.zdnet.com/article/the-10-best-chatgpt-plugins-of-2023/`](https://www.zdnet.com/article/the-10-best-chatgpt-plugins-of-2023/)

“最佳”ChatGPT 插件的列表经常变化，因此进行在线搜索以了解新的 ChatGPT 插件是个好主意。以下链接还包含有关高度评价的插件（以下文章的作者）的详细信息：

[`www.tomsguide.com/features/i-tried-a-ton-of-chatgpt-plugins-and-these-3-are-the-best`](https://www.tomsguide.com/features/i-tried-a-ton-of-chatgpt-plugins-and-these-3-are-the-best)

根据您的需求，这里展示了一组推荐的插件：

- AskYourPDF
- 视频聊天
- Noteable
- Upskillr
- Wolfram

如果您担心 ChatGPT 可能会抓取您网站的内容，OpenAI 的浏览器插件支持一个名为 ChatGPT-User 的用户代理令牌，该令牌遵守许多网站提供的 robots.txt 文件中指定的内容，以限制对内容的访问。

如果您想为 ChatGPT 开发插件，请访问此网站获取更多信息：[`platform.openai.com/docs/plugins/introduction`](https://platform.openai.com/docs/plugins/introduction).

除了开发 ChatGPT 插件的详细信息外，前面的 OpenAI 网站还提供了有关插件的有用信息：

- 认证
- 示例
- 插件评审
- 插件政策

OpenAI 不控制您添加到 ChatGPT 的任何插件：它们将 ChatGPT 连接到外部应用程序。此外，ChatGPT 会根据您在 ChatGPT 账户中启用的特定插件，在您的会话期间确定使用哪个插件。

### 高级数据分析

ChatGPT 高级数据分析使 ChatGPT 能够生成图表和图形，创建和训练机器学习模型，包括深度学习模型。ChatGPT 高级数据分析提供了一套广泛的功能，并且对支付每月 $20 订阅费的 ChatGPT 用户开放。然而，这个功能可能很快就会对所有用户开放：

[`towardsdatascience.com/chatgpt-code-interpreter-how-it-saved-me-hours-of-work-3c65a8dfa935`](https://towardsdatascience.com/chatgpt-code-interpreter-how-it-saved-me-hours-of-work-3c65a8dfa935)

OpenAI 的模型可以访问一个限制在沙盒和防火墙执行环境中的 Python 解释器。在评估 Python 代码期间，解释器插件也有一些临时磁盘空间可以使用。尽管临时磁盘空间是有限的，但在同一会话中的多次查询可以在代码和执行环境方面产生累积效应。

此外，ChatGPT 可以生成下载链接（如有请求）以下载数据。另一个有趣的功能：从 2023 年中开始，高级数据分析现在可以一次性分析多个文件，包括 CSV 文件和 Excel 电子表格。

高级数据分析可以执行各种有趣的任务，其中一些列在这里：

- 解决数学问题
- 执行数据分析与可视化
- 在不同格式之间转换文件
- 使用 Excel 电子表格
- 读取 PDF 中的文本内容

以下文章讨论了您可以使用 Code Interpreter 的多种方式：

[`mlearning.substack.com/p/the-best-88-ways-to-use-chatgpt-code-interpreter`](https://mlearning.substack.com/p/the-best-88-ways-to-use-chatgpt-code-interpreter)

### 高级数据分析与 Claude-2 的比较

Anthropic 的 Claude-2 是 ChatGPT 的另一个竞争对手。除了响应用户的提示外，Claude-2 还可以生成代码并快速总结整本书。Claude-2 也受到幻觉的影响，这是基于 LLM 的聊天机器人的共同特点。有关 Claude-2 的更详细信息，可在网上找到：

[`medium.com/mlearning-ai/claude-2-vs-code-interpreter-gpt-4-5-d2e5c9ee00c3`](https://medium.com/mlearning-ai/claude-2-vs-code-interpreter-gpt-4-5-d2e5c9ee00c3)

顺便提一下，目前可用的 ChatGPT 版本是在 2021 年 9 月训练的，这意味着 ChatGPT 无法回答关于 Claude-2 或 Google Bard 的问题，这两者都是在该日期之后发布的。

### 代码 whisperer

ChatGPT Code Whisperer 允许您简化一些任务，其中一些列在这里（将此列表与 Bard 的对应列表进行比较）：

- 从图像创建视频
- 从图像中提取文本
- 从图像中提取颜色

ChatGPT 生成视频后，还会提供下载生成视频的链接。有关前面列表中功能的更详细信息，可在以下链接找到：

[`artificialcorner.com/chatgpt-code-interpreter-is-not-just-for-coders-here-are-6-ways-it-can-benefit-everyone-b3cc94a36fce`](https://artificialcorner.com/chatgpt-code-interpreter-is-not-just-for-coders-here-are-6-ways-it-can-benefit-everyone-b3cc94a36fce)

## 检测生成文本

ChatGPT 提高了用户对生成文本质量的期望，这进一步复杂化了抄袭的任务。当你阅读一段文本时，有几个线索表明这是生成的文本，例如：

- 不自然或异常的句子结构
- 在多个位置重复的文本
- 过度使用情感（或缺乏情感）

然而，有一些工具可以帮助检测生成的代码。一个免费在线工具是来自 OpenAI 的 GPT-2 检测器：[`huggingface.co/openai-detector`](https://huggingface.co/openai-detector).

作为一个简单（尽管是人为的）例子，在 GPT-2 检测器中输入以下句子：

```py
This is an original sentence written by me and nobody else.
```

GPT-2 检测器分析了这句话，并报告说这句话有 19.35%的概率是真实的。现在，让我们通过添加一些额外的文本来修改前面的句子，如下所示：

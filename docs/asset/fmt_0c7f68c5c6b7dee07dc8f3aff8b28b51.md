
# 使用 ChatGPT Builder 进行微调

准备大干一场吗？让我们挽起袖子，深入到微调过程。OpenAI 的 ChatGPT Builder 是你的工作室。以下是你的工具箱：

- **访问构建器**：登录你的 OpenAI 账户并导航到微调部分。熟悉界面。
- **上传数据**：上传您准备好的数据集。确保没有错误——您的 AI 就像一块海绵，它会学习一切，包括缺点。
- **设置参数**：这是您变得技术性的地方。设置训练参数——将这些视为调整乐器以达到完美音高的过程。它将决定您的模型如何学习。
- **启动训练**：点击“训练”按钮，看看魔法发生。您的模型现在正在学习，将数据重新组合成新的、定制的样子。

# 测试和评估您的自定义模型

演示时间！测试您的模型。它是否以您想要的音调唱歌？在高音（复杂查询）上是否有所犹豫？测试就是给您的 AI 一个小测验，看看它是否学好了。评估响应，做笔记，并在需要时准备回到调整板。迭代是关键——即使是最好的也需要练习。

# 可选：将您的自定义 GPT 集成到应用程序中

（此活动需要一些编程知识或学习的愿望。如果您不是这样的人，请跳过此步骤。）

恭喜！您的自定义 GPT 模型已训练完毕，准备就绪。现在，是时候让它发挥作用了。将您的 GPT 视为一位专门员工，可以在您的数字工作空间中处理特定任务。以下是介绍方法：

## 理解 API 集成

您的 GPT 模型通过称为 API（应用程序编程接口）的东西运行。这是一组规则，允许您的应用程序与 GPT 模型通信。您可以将其想象成在餐厅下订单的方式；您提供具体信息，厨房（在这种情况下，GPT 模型）准备您的订单（输出）。

## 前提条件

- **API 密钥**：当您创建账户时，OpenAI 会为您提供唯一的密钥。像守护宝藏一样保护这个密钥；这是您使用模型通行证。
- **开发环境**：这可以是您感到舒适的任何代码编辑器。有许多免费选项，如 Visual Studio Code 或 Atom。
- **编程基础**：您不需要成为专家，但理解编程语言（如 Python）的基础是必要的。您只需一周时间就可以通过查看我们的其他书籍《Python 编程入门从易到难》（[Python Programming for Beginners Made Easy](https://alsoby.me/r/amazon/B0CY2VGHQ5?fc=us&ds=1)）来实现。

## 步骤指南

**设置您的环境**：

- 如果您还没有安装，请安装代码编辑器。
- 安装 Python，这是我们用来与 GPT 模型交流的语言。
- 在您将保存集成脚本的文件夹中设置一个项目文件夹。

**安装所需库**：

- 打开您的代码编辑器并打开终端或命令行。
- 输入`pip install openai`以安装 OpenAI 库，这是一个使与 GPT 模型交流更简单的代码集合。

**编写您的集成脚本**：

- 在您的项目文件夹中创建一个新的 Python 文件。您可能将其命名为`gpt_integration.py`。
- 在此文件的顶部，您将使用`import openai`行导入 openai 库。
- 在下面，你将设置你的 API 密钥。OpenAI 的文档将向你展示如何安全地完成此操作。

**与你的 GPT 模型进行沟通**：

- 现在，编写一个函数，该函数接受一个提示（你希望你的 GPT 响应的问题或陈述）并将其发送到模型。
- 函数将等待响应并打印出来或发送到需要的地方。

**测试一下**：

- 使用测试提示运行你的脚本，看看你是否得到响应。
- 如果出现问题，检查你的代码是否有错别字，并确保你的 API 密钥设置正确。

**连接到你的应用程序**：

- 如果你的 GPT 模型将是一个聊天机器人，例如，你将编写代码来获取用户输入并使用它作为函数的提示。
- 你的脚本将提示发送到 GPT 模型，然后将模型的响应返回给用户。

**调试和安全**：

- 仔细测试你的应用程序，以找到和修复任何问题。
- 确保你的 API 密钥永远不会暴露给公众。遵循 OpenAI 文档中概述的安全最佳实践。

集成可能涉及试错，这是完全正常的。不要害怕在论坛或从更有经验的程序员朋友那里寻求帮助。并且始终参考 OpenAI 的文档，其中包含丰富的示例和技巧。

当你对基础知识感到舒适时，你可以开始探索更高级的功能，如处理不同类型的输入、管理更复杂的对话或与其他服务和 API 集成。

记住，每个专家最初都是新手。有耐心和练习，你将把你的自定义 GPT 模型集成到应用程序中，以你想象不到的方式增强你的数字生活。

## 练习：构建自定义 GPT

使用上述逐步指导和提供的资源，构建你自己的定制 GPT。

# 维护和改进你的模型

现在你已经将你的自定义 GPT 集成到应用程序中，这并不是结束。你的模型就像一个花园；它需要定期的照顾和偶尔的更新才能茁壮成长。以下是如何让你的数字花园绽放的方法：

## 定期监控

**为什么需要监控？**

- **性能**：你想要确保你的模型仍在提供相关和准确的响应。
- **用户满意度**：了解用户对你的模型有何反应至关重要。他们是否得到了他们需要的帮助？
- **错误率**：注意错误率增加或误解的模式。

**如何监控？**

- 使用日志记录交互。这可以帮助你了解你的模型是如何被使用的，并识别任何重复出现的问题。
- 通过调查或应用程序内的反馈选项直接从用户那里收集反馈。
- 为性能指标中的异常设置警报，如错误率突然上升。

## 使用新数据进行再训练

**何时重新训练？**

- **数据漂移**：如果模型交互的数据类型开始变化，可能需要重新训练。
- **新功能**：如果你想让你的模型处理新的主题或任务，你需要用新的数据来教授它。
- **性能下降**：如果模型的性能开始下降，新鲜数据可能是它需要的活力剂。

**如何重新训练？**

- 收集反映当前使用和您想实现的新功能的新相关数据集。
- 使用您 GPT 模型的微调功能，用新数据更新其知识。
- 记得使用一组新的测试数据验证模型，以确保重新训练是有效的。

## 微调参数

随着您收集更多关于模型表现的数据，您可能会发现调整某些参数，如温度（影响响应的随机性）或最大令牌数（控制响应长度），可以提高结果。

**如何调整？**

- 使用 A/B 测试来比较模型在不同参数设置下的性能。这意味着设置两个具有不同参数的模型版本，以查看哪个表现更好。
- 根据测试结果和用户反馈，逐步实施更改。

## 维护清单

- **每周**：审查日志和用户反馈，进行快速修复和细微调整。
- **每月**：检查性能指标，并与目标进行比较。
- **季度**：如果需要，根据新数据和用户需求计划重新训练会话。
- **双年**：对模型的参数进行全面审查，并考虑进行重大调整或使用大量新数据集进行重新训练。

## 持续循环

维护定制的 GPT 模型是一个持续的过程，包括监控、改进和适应。通过关注模型的表现和用户的需求，您可以确保您的 GPT 模型始终是一个有价值的资产。

在您定制的 GPT 模型的数字花园中，维护是增长和长寿的关键。通过勤奋的照料，您可以培养出一个工具，它不仅能满足今天的需要，还能适应明天的挑战。

# 资源和支持

开始构建您定制的 GPT 模型的冒险并不意味着您必须独自一人。外面有丰富的资源和社区，随时准备在您的旅途中支持您。无论您遇到技术问题还是寻找灵感，这里就是您可以求助的地方：

## 文档

- **OpenAI 文档**：这应该是您的首选。OpenAI 提供了广泛的文档，涵盖了从入门到高级使用的所有内容。

链接：[OpenAI API 文档](https://beta.openai.com/docs/)

- **模型特定指南**：对于每个 GPT 模型，通常都有专门的指南，可以帮助您了解该特定版本的细微差别和最佳实践。

链接：[OpenAI 模型指南](https://beta.openai.com/docs/models/overview)

## 社区论坛

- **OpenAI 社区论坛**：一个讨论想法、分享工作和从其他 GPT 用户那里获得帮助的地方。

链接：[OpenAI 社区](https://community.openai.com/)

- **Reddit**：如 r/MachineLearning 和 r/LanguageTechnology 这样的子版块是寻求建议和讨论您项目的绝佳地方。

链接：[Reddit 机器学习](https://www.reddit.com/r/MachineLearning/)

- **Stack Overflow**：对于编码特定问题，没有比 Stack Overflow 更好的地方了。使用 openai-gpt 标签查找相关讨论。

链接：[Stack Overflow](https://stackoverflow.co/)

## 支持渠道

- **OpenAI 支持**：如果您在使用 API 或服务时遇到问题，联系 OpenAI 支持可以帮助您解决问题。

联系：[OpenAI 支持](https://beta.openai.com/support/)

- **GitHub 问题**：对于与特定软件库或工具相关的错误或问题，相关 GitHub 仓库的问题部分是您需要去的地方。

链接：[GitHub](https://github.com/)

- **技术博客和教程**：像 Towards Data Science 这样的网站提供了大量的教程和案例研究，可以提供指导和灵感。

链接：[Towards Data Science](https://towardsdatascience.com/)

## 社交媒体和网络

- **LinkedIn 群组**：LinkedIn 上的专业群组可以是一个很好的地方来建立人脉并找到正在从事类似项目的人。
- **Twitter**：关注 Twitter 上的 AI 专家和组织可以让您了解该领域的最新新闻和见解。

记住，这些资源只是起点。该领域始终在发展，与这些社区和资源保持互动将帮助您保持在 GPT 模型开发的前沿。

# 章节总结

由此，您就有了引导您穿越定制 GPT 模型创建激动人心的领域的地图。从定义您的目标到将您的模型集成到应用程序中，以及随着时间的推移保持其相关性，您现在拥有了开始制作您的 AI 个人助理的知识。

记住，一个精细且稳健的 GPT 模型是迭代和持续的。使用列出的资源和支持渠道来完善您的技艺，解决问题，并持续学习。参与社区，参与讨论，并在需要时不要犹豫寻求帮助。

# 参考文献

Admin. (2019, June 28). 36 条关于大数据、机器学习和人工智能的鼓舞人心的引言。Data Semantics。https://datasemantics.co/36-inspirational-quotes-on-big-data-machine-learning-and-artificial-intelligence/

Costello, K. (2019, January 21). Gartner 调查显示 37% 的组织已以某种形式实施 AI。Gartner。[`www.gartner.com/en/newsroom/press-releases/2019-01-21-gartner-survey-shows-37-percent-of-organizations-have`](https://www.gartner.com/en/newsroom/press-releases/2019-01-21-gartner-survey-shows-37-percent-of-organizations-have)

Deutscher, M. (2024). OpenAI 的年度收入据称达到 16 亿美元。Silicon Angle。[`siliconangle.com/2024/01/01/openais-annualized-revenue-reportedly-tops-1-6b/`](https://siliconangle.com/2024/01/01/openais-annualized-revenue-reportedly-tops-1-6b/)

Kolmar, C. (2023, 6 月 11 日)。23+ 人工智能与失业统计数据 [2023]：自动化如何影响劳动力——Zippia。Zippia - 职业专家。[`www.zippia.com/advice/ai-job-loss-statistics/#:~:text=Automation%20and%20AI%20will%20lift`](https://www.zippia.com/advice/ai-job-loss-statistics/#:~:text=Automation%20and%20AI%20will%20lift)

Markoff, J. (2011, 2 月 16 日)。在“危险边缘！”中，沃森的胜利并非微不足道。纽约时报。[`www.nytimes.com/2011/02/17/science/17jeopardy-watson.html`](https://www.nytimes.com/2011/02/17/science/17jeopardy-watson.html)

Marr, B. (2023, 5 月 19 日). ChatGPT 简史：我们是如何到达今天的。福布斯。[`www.forbes.com/sites/bernardmarr/2023/05/19/a-short-history-of-chatgpt-how-we-got-to-where-we-are-today/?sh=386b957f674f`](https://www.forbes.com/sites/bernardmarr/2023/05/19/a-short-history-of-chatgpt-how-we-got-to-where-we-are-today/?sh=386b957f674f)

Mearian, L. (2023, 8 月 23 日). 最受欢迎的人工智能技能——以及公司如何使用它们。计算机世界。[`www.computerworld.com/article/3705095/the-most-in-demand-ai-skills-and-how-companies-want-to-use-them.html`](https://www.computerworld.com/article/3705095/the-most-in-demand-ai-skills-and-how-companies-want-to-use-them.html)

OpenAI. (2024)。ChatGPT-4 [软件]。2024 年 2 月 28 日检索自 [`openai.com/chatgpt`](https://openai.com/chatgpt)

Pykes, K. (2023, 11 月)。DALL-E 3 使用指南：技巧、示例和功能。Datacamp。[`www.datacamp.com/tutorial/an-introduction-to-dalle3`](https://www.datacamp.com/tutorial/an-introduction-to-dalle3)

Rotman, D. (2019, 2 月 15 日). 人工智能正在重新定义我们的创新方式。麻省理工学院技术评论。[`www.technologyreview.com/2019/02/15/137023/ai-is-reinventing-the-way-we-invent/`](https://www.technologyreview.com/2019/02/15/137023/ai-is-reinventing-the-way-we-invent/)

斯坦福大学个人简介。 (未注明)。李飞飞的个人简介 | 斯坦福大学个人简介。[`profiles.stanford.edu/fei-fei-li`](https://profiles.stanford.edu/fei-fei-li)

Statista. (未注明)。人工智能 - 全球 | Statista 市场预测。Statista。[`www.statista.com/outlook/tmo/artificial-intelligence/worldwide`](https://www.statista.com/outlook/tmo/artificial-intelligence/worldwide)

白宫。 (2023, 5 月 4 日)。事实清单：拜登-哈里斯政府宣布采取新行动，以促进保护美国人权利和安全的负责任人工智能创新。白宫。[`www.whitehouse.gov/briefing-room/statements-releases/2023/05/04/fact-sheet-biden-harris-administration-announces-new-actions-to-promote-responsible-ai-innovation-that-protects-americans-rights-and-safety/#:~:text=The%20National%20Science%20Foundation%20is`](https://www.whitehouse.gov/briefing-room/statements-releases/2023/05/04/fact-sheet-biden-harris-administration-announces-new-actions-to-promote-responsible-ai-innovation-that-protects-americans-rights-and-safety/#:~:text=The%20National%20Science%20Foundation%20is)

"该文件使用 Grammarly 进行了清晰度和语法准确性的审查。"

# 附录

## 如何修复常见的设置问题

**故障排除：常见的 ChatGPT 错误和修复**

将故障排除视为不仅仅是必须做的事情；它是一种才能，将在更广泛的数字问题解决世界中为你服务，而不仅仅是 ChatGPT 设置的环境下。把每一次挫折都看作是提高这一技能的机会。你会发现，整个经历因为问题和答案而变得具有塑造性，为超越初始配置的掌握奠定了框架。有时，由于几个错误，访问 ChatGPT 可能会变得麻烦。以下是典型的错误提示和如何排除它们的方法。

**登录错误**

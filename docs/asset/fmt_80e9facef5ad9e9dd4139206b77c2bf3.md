
OpenAI 自 2015 年以来一直是 LLM 的领导者。在 CEO Sam Altman 的领导下，公司推出了其**生成式预训练变换器**（**GPT**）LLM 的多个版本。虽然这些版本受到了好评，但 2022 年 12 月 ChatGPT 的发布改变了全球对 AI 的看法。

ChatGPT 是一个由 AI 驱动的聊天机器人，是一种设计用于使用自然语言进行文本对话的应用程序。它的发布引发了广泛的使用，在下一个月达到了 1 亿用户。它继续成为全球最受欢迎的网站之一。

尽管与 ChatGPT 进行自然语言对话通常能够成功引发问题的答案，但**提示工程**已被证明是一种更稳健的技术。这是一种制作指令以产生更理想输出的艺术。提示通常包括上下文、指令、对话历史，有时还包括期望输出的示例。本书将提供结构化的格式，引导读者有效地进行提示工程，以生成代码、注释、测试和其他输出。

## OpenAI API

ChatGPT 是最受欢迎的与 LLM 交互的工具之一。然而，在许多情况下，提示工程缺乏软件中常见的简单结构，如循环和条件。OpenAI 提供了一个开发者平台，可以直接针对 ChatGPT 使用的相同 OpenAI LLM 进行编码。通过其**应用程序编程接口**（**API**），OpenAI 使开发者能够结合软件和提示工程。该 API 还提供了特定附加功能，这对于解决软件工程问题非常有用。

## GitHub Copilot

虽然 GitHub 是使用 Git 分布式版本控制共享代码最受欢迎的平台之一，但该公司于 2021 年发布了 GitHub Copilot。最初由 OpenAI 的 LLM 提供动力，它利用生成式 AI 的编程能力提供智能代码补全。该功能已集成到许多 IDE 中，包括 Visual Studio Code 和 PyCharm——这两个都是 Python 最受欢迎的 IDE。

与其他 OpenAI 模型不同，Copilot 充当一个**配对程序员**。这个概念源于**极限编程**（**XP**）敏捷方法，其中两位开发者使用一个键盘共同编写代码。尽管 Copilot 还不是完全功能的配对程序员，但它可以快速找到并显示代码语法的引用，甚至根据用户的要求提供注释示例或完整的代码。它从函数和变量名中解读意图。结合周围的代码作为上下文，它可以预测并建议下一块代码。

接下来，我们将回顾最近的研究，评估使用生成式 AI 进行软件开发的情况。

## 使用生成式 AI 提升软件开发

许多研究评估了生成式 AI 在编码任务中是否提高了生产力。*麦肯锡*报告了从最小到 50%的增长，具体取决于任务的复杂程度。对于代码文档和生成，收益远高于困难任务。他们发现，对于常规任务和重复性工作，以及新代码项目的初步探索特别有效。通过生成式 AI 技术重构代码以进行更改和应对新挑战也得到了改善。也许更重要的是，他们的研究表明，使用生成式 AI 进行软件开发的用户感到更快乐，能够更多地专注于有意义的工作，并且更频繁地达到*心流*状态。研究详情可以在[`www.mckinsey.com/capabilities/mckinsey-digital/our-insights/unleashing-developer-productivity-with-generative-ai`](https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/unleashing-developer-productivity-with-generative-ai)找到。

*Exadel* 进行的一项类似研究报告称，他们研究中的一半开发者至少 50% 的时间使用 GitHub Copilot。其中三分之二的开发者完成任务更快，节省了 10-30% 的开发时间。Copilot 使他们更加高效和满足。更多关于该研究的详细信息，请参阅 [`exadel.com/news/measuring-generative-ai-software-development/`](https://exadel.com/news/measuring-generative-ai-software-development/).

*Colombatto 和 Rivadulla* 的研究 ([`aws.amazon.com/blogs/apn/transforming-the-software-development-lifecycle-sdlc-with-generative-ai/`](https://aws.amazon.com/blogs/apn/transforming-the-software-development-lifecycle-sdlc-with-generative-ai/)) 发现，在软件开发全生命周期 (SDLC) 中应用 GenAI 具有诸多益处。通过分析 AWS 和 IBM 的数据，他们发现益处始于需求工程阶段。即使在 SDLC 的早期阶段，研究人员观察到使用 GenAI 的时间减少了高达 60%。他们发现开发时间减少了 30%，生成单元测试和测试计划的时间减少了 25%。尽管花费的时间较少，但代码质量提高了 25%，这有助于减少错误和降低软件维护成本。

由 *BlueOptima* 从 2022 年至 2024 年进行的一项研究，利用代码仓库分析了 77,338 名开发者的生产力、质量和成本。与其他报告显著节省的研究相比，这些发现要谦虚得多。他们发现，对于能够访问 GenAI 的人来说，生产力仅提高了 3.99%，而没有访问的人则下降了 5.12%。质量仍然略有提高，这很重要，因为它证明生产力提升并没有损害质量，但提升幅度并不显著。然而，该研究将这些工具的访问权限作为输入变量，而没有描述 GenAI 在其工作流程中的培训、熟悉度或集成。此外，随着 GenAI 工具的预测准确性和整体性能的持续快速提高，生产力很可能会增加。该研究的详细信息可以通过此链接找到：[`www.blueoptima.com/resource/llm-paper-1/`](https://www.blueoptima.com/resource/llm-paper-1/).

接下来，我们将讨论我们对在软件开发中使用 GenAI 的利弊的看法。

# 对于软件工程来说，学习 GenAI 是否值得？

我们已经使用代码补全工具超过十年，但当前的 GenAI 工具有所不同。我们使用了所有工具，例如键盘快捷键、Stack Overflow 搜索帮助、代码 API 搜索工具，以及 IDE 中可用的所有最新重构工具和模板。所有这些策略都有助于我们提高工作效率，但总有大量枯燥、重复的工作限制了我们的编码速度和乐趣。

## 使用 GenAI 编码的好处

GenAI 工具已经改变了我们的输出。在使用 GitHub Copilot 早期版本的三个月内，我们的编码速度提高了 15%。现在，经过两年，GitHub Copilot、ChatGPT 和 OpenAI API 的组合比我们使用过的任何其他东西都极大地提升了我们的编码输出。我们完成的工作量是之前使用多个工具时的两倍。生产力的提升是工具本身的进步以及如何使用它们的熟悉度的结合，这两者都在本书的各个部分进行了介绍。

除了仅仅编写代码的生产力之外，GenAI 还对软件开发的其他方面做出了贡献。GenAI 可以帮助自动重构代码，这有助于使其更易于阅读和维护。正如后续章节所示，代码还可以通过选择执行速度更快的更好算法来改进。GenAI 还可以帮助编写代码文档并自动化测试的创建。使用 GitHub Copilot，高效的编码配对方法包括提供帮助，这对资深开发者很有用，但对于学习新语言或框架的开发者来说则价值连城。

## 使用 GenAI 编码的缺点

软件开发背后的 GenAI 技术仍然相当新颖。2022 年早期的研究表明，GitHub Copilot 在生成正确代码的准确性低于 50%。尽管底层模型每几个月就会发布新的版本和改进，但它们当然并不完美。

事实上，GenAI 已经产生了一些我们见过的最糟糕的致命开发错误。为了更清楚地说明这一点，我们看到了一位数据科学家将他们的整个环境文件推送到公司仓库，这暴露了需要更换的秘密令牌。一位软件开发者在将文件重命名为 `pandas` 后导致了一个微服务崩溃。一位数据工程师花了两周时间学习 *Cython* 来处理 Python `DataFrame` 的内存问题，而不是简单地切换到 `Dask` 或 `PySpark`。GenAI 可能不仅会放大你的优势，还可能放大你的弱点。毕竟，它仍然是一个发展中的技术，但它的改进速度可能比任何人预期的都要快。

AI 编码成为了头条新闻，但可能并不清楚为什么会失败。底层编码模型是在可用的 GitHub 仓库数据和各种语言中公开可用的其他代码上训练的。对于广泛记录的问题，例如斐波那契数列计算或用于通过 *LeetCode* 面试问题的许多代码片段，答案几乎是完美的。因此，YouTube 上充满了展示 GitHub Copilot 如何在 3 分钟内编写 React 网页的视频。

GenAI 在解决更不为人知的编码任务时遇到了更大的困难，因为这些任务中的训练数据要少得多。即使是最著名的 *LeetCode 的两数之和问题* 稍微改变以包括 Python `Threads`，例如，解决方案也是不可预测的。

对于 LLM 生成文本的一个常见问题是，当答案不明显时，它们往往会虚构或编造信息。针对这个不太为人所知的问题正在进行重大研究。然而，当 GenAI 应用于软件工程时，幻觉和其他 LLM 问题确实会发生。

一些开发人员担心 GenAI 编码工具会将他们变成能力较弱的开发者。他们害怕依赖自动代码补全、建议和示例会导致他们失去编程优势或对函数的熟悉度。

迈克尔·格尔利克（Michael Gerlick）的最新研究（[`doi.org/10.3390/soc15010006`](https://doi.org/10.3390/soc15010006)）表明，AI 工具可能通过认知卸载的过程降低我们的批判性思维能力。然而，类似的论点也曾经被用来讨论自动拼写检查器，它们能产生更好的文档，但也许会加强我们的拼写错误。确实，当网络断开时，可能需要更长的时间来记住在`matplotlib`图中添加标记的确切语法。然而，如果你可以用更少的按键来加倍你的输出，你就可以专注于 GenAI 尚未解决的更重要的问题。

## 吸收要点

近期博客描述了一种名为**氛围编码**的新趋势，其中开发人员甚至非开发人员可以在周末利用 GenAI 广泛设计和构建完整的应用程序，这通常可能需要几个月的时间。令人印象深刻的是，技术已经发展到快速原型设计有效的程度。然而，原型并非生产代码。

在许多 GenAI 失败的教程中，常见的观点是“你应该验证你得到的结果”，然而没有人提供一种实用方法，甚至没有提供一种指导性的心态，来说明如何有效地评估输出并改进代码。

被认为是一种良好的实践，为所有代码应用单元测试和其他测试方法。然而，使用 GenAI 既不是盲目信任，也不是事实核查一切。GenAI 的失败并不意味着我们必须对它产生的每一块代码进行过度的事实核查。同样，GenAI 成功的证据并不意味着你应该将每个内存优化建议都推入生产。

利用 GenAI 是关于开发一套新的技能，以形式化从 LLM 获得的输入和输出。这将使你能够在整个 SDLC 中真正加速你的编码任务。它使你能够拥有代码，无论你是从头开始自己编写的，还是利用了 LLM。当你能够评估这些工具生成的输出质量和风险时，你将能够改变你对软件工程的方法。

# 摘要

本章强调了编码领域的生成式人工智能（GenAI）是从软件工具的进步与大型语言模型（LLMs）的结合中产生的。这项新兴技术不仅适用于编码，还可以增强软件开发生命周期的许多方面。ChatGPT、OpenAI API 和 GitHub Copilot 的结合提供了一套互补的工具，这些工具已被证明不仅能提高生产力并提升代码质量，甚至能给程序员带来快乐。

尽管这项技术尚新且仍在发展中，但生成式人工智能（GenAI）已经改变了软件工程领域。本书旨在提供一个结构化的方法，以有效地利用工具并在软件开发生命周期（SDLC）的许多方面取得最佳结果。

在下一章中，我们将介绍 OpenAI API 的快速入门指南，并使用 **聊天服务** 进行编码任务。我们将构建自己的代码补全程序，该程序以函数签名作为输入，并返回其实施作为输出。

# 进一步阅读

要了解更多关于本章所涉及的主题，请查看以下资源：

+   VS Code 插件：[`github.com/kiteco/vscode-plugin`](https://github.com/kiteco/vscode-plugin)

+   Begum Karaci Deniz, Chandra Gnanasambandam, Martin Harrysson, Alharith Hussin, Shivam Srivastava. *利用生成式人工智能（Generative AI）释放开发者生产力*：[`www.mckinsey.com/capabilities/mckinsey-digital/our-insights/unleashing-developer-productivity-with-generative-ai`](https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/unleashing-developer-productivity-with-generative-ai).

+   Alexey Girzhadovich. *科学测量生成式人工智能软件开发的真实影响*：[`exadel.com/news/measuring-generative-ai-software-development/`](https://exadel.com/news/measuring-generative-ai-software-development/).

+   Diego Colombatto 和 Jose Manual Pose Rivadulla. *使用生成式人工智能（Generative AI）改造软件开发生命周期（SDLC）*：[`aws.amazon.com/blogs/apn/transforming-the-software-development-lifecycle-sdlc-with-generative-ai/`](https://aws.amazon.com/blogs/apn/transforming-the-software-development-lifecycle-sdlc-with-generative-ai/)

+   研究和市场报告：2024 年至 2029 年编码市场中的生成式人工智能（AI）预测：[`www.researchandmarkets.com/reports/6014321/generative-artificial-intelligence-ai-in?utm_source=GNE&utm_medium=PressRelease&utm_code=8xz7cm&utm_campaign=2014387+-+Generative+Artificial+Intelligence+(AI)+in+Coding+Market+Research+2024-2029%2c+Profil`](https://www.researchandmarkets.com/reports/6014321/generative-artificial-intelligence-ai-in?utm_source=GNE&utm_medium=PressRelease&utm_code=8xz7cm&utm_campaign=2014387+-+Generative+Artificial+Intelligence+(AI)+in+Coding+Market+Research+2024-2029%2c+Profil)

+   Michael Gerlick. *AI Tools in Society: Impacts on Cognitive Offloading and the Future of Critical Thinking:* [`doi.org/10.3390/soc15010006`](https://doi.org/10.3390/soc15010006)

|

#### 现在解锁本书的独家优惠

扫描此二维码或访问 [packtpub.com/unlock](http://packtpub.com/unlock)，然后通过名称搜索此书。 | ![白色背景上的二维码 AI 生成的内容可能不正确](img/supercharged-coding-with-genai-Split-B-PEN-Unlock-QR.png) |

| *注意：在开始之前，请准备好您的购买发票。* |

| --- |

# 2

# 您的 OpenAI API 快速入门指南

**生成式人工智能**（**GenAI**）平台，如 OpenAI，通过赋予普通用户生成针对问题、报告和图像的定制答案的能力，正在改变整个行业。您不必成为 AI 专家就可以利用 OpenAI 来加速您的软件开发。本章重点介绍设置 OpenAI 以及使用其 **应用程序编程接口**（**API**）调用生成高质量代码。

OpenAI 提供了众多服务，如聊天、图像生成和文本到语音。这些服务可以通过 **RESTful HTTP** 请求获得，这是应用程序在网络上通信的标准方式，或者通过 `openai` Python 包的程序化接口。

在本书的第一篇快速入门指南中，我们将通过三个交互式实验室和三组请求，使用 OpenAI Chat 服务进行操作。我们将深入了解通过 OpenAI API 可用的不同模型，以及如何影响 AI 生成的输出。

我们将获取我们的项目 API 密钥，分析服务的限制，并学习如何计算每个请求的成本。成本是根据模型输入和输出的 **tokens** 或子词片段的数量来计算的。

我们将通过创建一个基本的代码补全程序来结束本章，该程序可以根据函数签名生成 Python 代码实现。

在本章中，我们将探讨以下主题：

+   介绍 OpenAI API

+   从 OpenAI 获取您的项目 API 密钥

+   使用 `openai` Python 包发送您的第一个 OpenAI API 请求

+   学习如何计算请求成本

+   理解免费和付费 OpenAI 账户的速率限制和使用限制

+   分析请求参数

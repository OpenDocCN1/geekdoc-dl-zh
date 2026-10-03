
Cohere 的平台是一个丰富的模型库，可满足广泛的用例需求。对于寻求更多定制化的用户，Cohere 提供了训练模型的选项，可根据您的特定需求进行调整。

## Command

`Command` 是 Cohere 的旗舰生成模型。它接收用户的指令（或命令）并根据指令生成文本。`Command` 模型还具备对话能力，使其非常适合聊天应用。

## Generation

`Generation` 模型生成的自然语言可用于交互式自动补全、增强人类写作过程、摘要、文本改写以及非敏感领域的其他文本到文本任务。

## Representation

`Representation` 模型能够从文本创建嵌入向量，或使用不同标准对其进行分类。这些嵌入向量有多种用途，例如估计两个句子之间的语义相似度、预测最可能跟随另一个句子的句子，或对用户反馈进行分类。从 `Classify` 端点获得的结果适用于任何分类或分析任务。此外，`Representation` 模型提供一系列辅助功能，包括输入语言检测和分词/反分词能力。

## Rerank (Beta)

`Rerank` 模型可以通过根据某些参数重新组织其结果来增强已创建的模型。这可用于改进搜索算法。

请注意，`Rerank` 接受的是完整字符串而非词元，因此词元限制不适用。有关为 `Rerank` 端点格式化文档的更多信息，请参阅 Cohere 的最佳实践指南（[`docs.cohere.com/docs/reranking-best-practices`](https://docs.cohere.com/docs/reranking-best-practices)）。

## 摘要（Beta）

`Summarize` 模型会生成所提供文本的简洁版本。此摘要传达了文本最重要的信息，用户可以通过多种参数配置结果，以支持独特的用例。

## 探索 Cohere Playground

Cohere Playground 是一个用户友好的可视化界面，允许用户无需编码即可尝试 Cohere 的大型语言模型。它是用户熟悉 Cohere 端点的绝佳起点。通过点击每个端点页面上的 `Generate` 或 `Calculate` 按钮，用户可以观察输出并测试他们的用例。一旦用户准备好将 Cohere 的功能集成到他们的应用程序中，他们只需点击 `Export Code`。

### 使用 Playground

#### Generate

`Generate` 函数根据输入提示生成自然语言文本。例如，如果你提供与产品描述和关键词相关的提示，模型会基于这些输入生成文本。

为了针对你的用例优化结果，Cohere 提供了提示工程指南。用户还可以尝试不同的 `temperature` 和 `token-picking` 设置来修改模型的输出行为。为了在特定主题上生成更聚焦的文本，用户可以上传示例文本来训练模型。

我们将在后续章节中讨论提示工程。

高级参数中的 `Show Likelihood` 按钮会输出给定序列中每个词元被模型生成的可能性，以及输入中每个词元的平均对数似然。这对于评估模型性能非常有用，尤其是在测试用户训练的模型时。

#### Embed

Playground 中的 `Embed` 函数允许用户为字符串分配数值表示，并在二维平面上可视化比较含义。相似的短语在此可视化中应理想地更接近。Cohere 的嵌入可用于训练语义分类器，为用户节省了自己收集数据训练模型的无数小时。

#### Classify

`Classify` 端点使用户能够从少量标记示例中创建分类器。这可以成为分类和分析数据的强大工具。

让我们尝试一个使用 Playground 的示例：

**步骤：**

1. **`注册/登录`** Cohere。

2. 点击网页右上角的 **`Playground`**。

   ![](img/Figure-3.15.jpg)

   **图 3.15：** Cohere - Playground

3. 我们选择了 **`Generate`** 选项，并要求 LLM 根据提示写一首诗。

4. 点击右下角的 **`RUN`** 来执行命令。

5. `Generate` API 会根据提示无缝地创建一首诗。

   ![](img/Figure-3.16.jpg)

   **图 3.16：** Playground - Generate 示例

请随意使用 Playground 探索 Cohere 模型的选项和功能，并选择最适合你用例的模型。

## 选择合适的模型大小

选择合适的模型大小至关重要，因为更大的模型更能胜任复杂任务，但更小的模型响应更快且成本更低。以下是针对不同任务使用哪种模型大小的指南：

### 生成模型

* **`command`**：这是能力最强的生成模型，非常适合复杂任务，包括提取、重写、问答、摘要、对话和头脑风暴。

* **`command-light`**：此模型在性能和速度之间取得了平衡。它非常适合生成营销广告文案、从文本中提取关键实体或驱动对话代理等任务。

### 表示模型

* **`embed-english-v2.0`**：这是能力最强的表示模型。该大型模型在单标签和多标签场景下的少样本分类任务中表现更佳。

* **`embed-english-light-v2.0`**：这是最快的模型，存储要求也最轻。

* **`embed-multilingual-v2.0`**：这是平台上唯一可用的多语言表示模型。

## 其他 AI 驱动工具

本节概述了一些可用于各种目的的 AI 驱动工具。

### 用于搜索目的的 AI

* **Perplexity AI：** Perplexity AI 是一个由人工智能驱动的聊天工具，可作为高效的搜索引擎。当用户提出问题时，AI 模型会搜索网络以提供答案，同时显示信息来源。Perplexity AI 网站类似于 Google，具有一个中央搜索栏，用户可以在其中向 AI 提出任何问题。

### 用于代码审查和辅助的 AI

* **DeepCode**：一个由 AI 驱动的代码审查工具，使用机器学习技术自动化该过程。它从数十亿行代码和代码修复中学习，为开发者提供深刻的建议。`DeepCode` 支持多种编程语言，对开源软件和最多 30 名开发者的商业团队免费。

* **GitHub Copilot**：一个 AI 结对程序员，在用户编码时提供自动完成式的建议。由 `OpenAI Codex` 驱动，它根据正在编辑的文件和相关文件的上下文生成建议。`GitHub Copilot` 支持多种编程语言，可通过订阅计划使用。

* **Amazon CodeWhisperer**：一个 AI 编码助手，在 IDE 中生成整行和完整函数的代码建议，以帮助开发者更高效地工作。`CodeWhisperer` 在数十亿行代码上训练，可以根据注释和现有代码实时生成从代码片段到完整函数的代码建议。它还提供代码安全功能，扫描代码以检测漏洞并提供修复建议。

### 用于内容生成和辅助的 AI

* **Synthesia**：一个 AI 视频生成平台，允许用户只需输入文本即可创建带有虚拟形象的逼真视频。该软件提供各种工具，包括自定义形象、视频模板和多语言支持。

* **Jasper AI**：一个由 AI 驱动的写作工具，利用先进的人工智能技术生成内容，速度比普通人类文案快五倍。它旨在协助各种写作任务，包括博客文章、社交媒体内容等。

* **Google Bard**：由 Google 开发的一个实验性对话式 AI 聊天服务。其设计功能类似于 `ChatGPT`，主要区别在于 `Bard` 基于 Google 对高质量信息的理解进行训练，以生成与上下文相关的响应。

* **Claude**：由 Anthropic（一家由 Google 支持的公司）开发的下一代 AI 助手。它基于 Anthropic 在训练有益、诚实和无害的 AI 系统方面的研究。`Claude` 可以协助摘要、搜索、创意和协作写作、问答、编码等。

### 用于对话目的的 AI

* **Poe by Quora**：一个聊天机器人服务，使用户能够与不同公司开发的各种聊天机器人进行交互。它包括著名的聊天机器人，如 `ChatGPT` 和 Quora 自己的通用知识机器人 `Sage`。

* **Bing AI Chat**：由微软开发的 AI 聊天机器人体验，基于 OpenAI 广受欢迎的 ChatGPT（第 4 版）大语言模型。它能提供类似人类的问答响应，旨在给出完整答案，而非传统搜索引擎生成的链接列表。

* **Ernie**：由百度开发的自然语言处理深度学习模型，包含 100 亿参数。它在非结构化文本和结构化知识图谱数据上进行训练，这有助于模型输出连贯的响应。

* **Chatsonic**：一个由 GPT-3.5 和 GPT-4 驱动的对话式 AI 工具。它提供文本创作、图像创作、语音指令以及问答等功能。

### 用于创意目的的 AI

* **Midjourney**：由旧金山独立研究实验室 Midjourney, Inc.创建的生成式人工智能程序和服务。该程序根据自然语言描述（称为“提示”）生成图像，类似于 OpenAI 的 DALL-E 和 Stable Diffusion。

## 结论

本章全面概述了与 OpenAI 及其模型相关的各种主题。它首先介绍了内容结构。讨论涵盖了 OpenAI 作为一家公司，特别关注 GPT-3、GPT-3.5、DALL·E Beta 和 Whisper Beta。探讨了嵌入及其应用的概念，以及审核和 Codex。本章还深入探讨了通过 OpenAI API 访问 GPT 模型、通过 Playground 实验 GPT 模型，以及理解 Chat Completions API。

此外，本章讨论了使用 OpenAI 进行函数调用、Completions API 以及 DALL·E 图像生成模型，包括图像编辑和变体。主题还包括内容审核、特定语言提示和嵌入模型。文档介绍了这些模型的用例、局限性和风险。

特别关注 Whisper（OpenAI 的语音转文本模型），内容涵盖了转录和翻译、支持的语言、处理较长输入以及提示。还讨论了审核模型及其通过 Moderation API 的实现。本章简要讨论了 Cohere、其模型、命令、生成、表示和摘要（beta），并探讨了 Cohere Playground。此外，它还提供了关于选择合适模型大小的见解，并提到了其他用于搜索、内容生成和辅助、对话目的以及创意目的的 AI 驱动工具。总体而言，本章是 OpenAI 和 Cohere 提供的各种 AI 模型和工具的综合指南。

在下一章中，我们将全面探讨将大语言模型作为服务用于各种自然语言处理和计算机视觉任务。

## 参考资料

* [`openai.com/`](https://openai.com/)
* [`cohere.com/`](https://cohere.com/)
* [`www.perplexity.ai/`](https://www.perplexity.ai/)
* [`claude.ai/chats`](https://claude.ai/chats)
* [`poe.com/`](https://poe.com/)
* [`github.com/features/copilot`](https://github.com/features/copilot)
* [`www.midjourney.com/`](https://www.midjourney.com/)

# 第 4 章

## 用于各种大语言模型任务的 LLM API

### 引言

本章旨在作为掌握 Hugging Face 使用方法的综合指南，同时介绍用于访问 Hugging Face、OpenAI 和 Cohere 模型的推理 API。本章旨在让读者全面了解这些工具的广泛应用和潜在挑战，深入探讨 Hugging Face 生态系统、使用大语言模型进行 API 推理，以及涵盖自然语言处理、音频和计算机视觉的多样化用例。我们深入研究这些模型的复杂性，探索其功能，并解决处理敏感数据时的重要问题，如优势、劣势和安全问题。本章力求提供理论知识与实际应用的结合，从而使读者能够在各自领域有效利用这些技术。

**注意：** 本章所有代码可在[`github.com/ava-orange-education/Hands-On-Large-Language-Models-for-Enterprise/blob/main/Chapter_4_LLM_APIs_for_Various_Large_Language_Model_Tasks.ipynb`](https://github.com/ava-orange-education/Hands-On-Large-Language-Models-for-Enterprise/blob/main/Chapter_4_LLM_APIs_for_Various_Large_Language_Model_Tasks.ipynb)访问。

### 结构

本章将涵盖以下主题：

* Hugging Face 生态系统简介
* 掌握推理 API：访问 Hugging Face 中的模型
* 使用大语言模型进行 API 推理的优势与劣势
* 跨越自然语言处理、音频和计算机视觉的广泛应用案例
* 掌握推理 API：访问 OpenAI 和 Cohere 中的模型
* 探索 OpenAI 和 Cohere 提供的不同功能

### Hugging Face 生态系统概览

Hugging Face 生态系统的核心由几个关键组件组成：

* **Transformers 库：** 一个基于 Python 的库，包含大量用于自然语言处理任务的最先进预训练模型，包括但不限于 BERT、GPT-2 和 RoBERTa。
* **Datasets 库：** 一个用于加载和预处理机器学习任务数据集的实用工具。
* **Tokenizers 库：** 一个专门用于文本分词的库，这是为自然语言处理模型准备数据的基本步骤。
* **Hugging Face Hub：** 一个用于托管和共享预训练模型、数据集和其他资源的中央仓库。

### 掌握推理 API：访问 Hugging Face 中的模型

Hugging Face 的推理 API 允许轻松集成预训练模型，用于文本分类、命名实体识别、翻译等各种任务。使用推理 API 涉及以下过程：

1. **选择模型：** 浏览 Hugging Face Hub，找到适合您任务的预训练模型。可以根据任务、架构或其他相关标准搜索模型。

2. **生成 API 令牌：** 注册 Hugging Face 账户，并通过账户设置生成 API 令牌。此令牌对于向推理 API 进行身份验证至关重要。

   1. 步骤
      1. 登录/注册 Hugging Face。
      2. 点击个人资料图标并选择*设置*。

         ![](img/Figure-4.1.jpg)

         **图 4.1：** Hugging Face — 设置

      3. 选择访问令牌和新建令牌。

         ![](img/Figure-4.2.jpg)

         **图 4.2：** Hugging Face — 访问令牌

      4. 点击`New token`，提供一个名称并将角色设为`read`。然后点击`Generate a token`。

         ![](img/Figure-4.3.jpg)

         **图 4.3：** 生成令牌

      5. 将生成一个新的访问令牌。复制它，我们将在使用 Hugging Face API 的练习中使用此令牌。

         ![](img/Figure-4.4.jpg)

         **图 4.4：** 复制访问令牌

3. **发出 API 请求：** 使用 API 令牌向推理 API 发出 HTTP 请求，在请求负载中指定模型 ID 和输入数据。API 将以 JSON 格式响应模型的预测结果。

### 使用大语言模型进行 API 推理的优势与劣势

使用 API 推理大语言模型比在本地运行模型有几个好处，尤其是在面临硬件限制时。

然而，尽管 API 推理具有诸多优势，但与在本地执行大型语言模型相比，它也存在一些权衡。这些包括延迟问题、对外部服务的依赖、与请求数量或资源使用相关的成本、数据隐私和安全问题、有限的自定义选项，以及可能的速率限制或节流。在评估这些因素时，必须根据您应用程序的具体需求进行彻底考量。

### 使用 API 推理处理敏感数据时的安全顾虑

使用 API 推理处理敏感数据会引入多种安全风险，包括数据隐私和泄露、对外部服务的依赖、API 层面的潜在安全漏洞以及有限的自定义能力。为解决这些顾虑，您必须部署严格的数据保护措施，如加密、安全协议和访问控制，并对 API 服务提供商的安全实践和隐私法规合规性进行彻底审查。

为了在使用 API 推理时最大化数据安全，建议考虑实施强大的身份验证和授权机制，对传输中的数据进行加密，限制敏感数据的暴露，定期监控和审计 API 使用情况，并选择具有良好安全记录的可信 API 服务提供商。

**安全风险与顾虑：**

* **数据隐私与泄露**

  使用 API 进行推理时，敏感数据面临暴露风险。这可能通过数据泄露、未经授权的访问或意外泄露发生。对外部服务的依赖加剧了这一风险，因为这些服务可能不具备与内部系统相同的安全级别。

* **对外部服务的依赖**

  使用 API 通常意味着依赖第三方服务，如果这些服务被攻破，可能会引入漏洞。评估任何外部服务提供商的安全措施至关重要。

* **API 层面的潜在安全漏洞**

  API 本身可能成为网络攻击的目标，因为它们是访问敏感数据的门户。如果 API 未得到妥善保护，就可能发生安全漏洞。

* **有限的自定义能力**

  API 可能提供有限的自定义选项，这可能会限制实施针对组织需求量身定制的特定安全措施的能力。

**最大化数据安全的最佳实践**

* **实施强大的身份验证和授权**

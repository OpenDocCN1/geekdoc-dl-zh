
# GPT-Neo 与 GPT-3 替代方案

## 引言

要了解更多关于 GPT-Neo 的信息，这个 GitHub 仓库包含了 GPT-Neo 的代码：

[`github.com/EleutherAI/gpt-neo`](https://github.com/EleutherAI/gpt-neo)

以下文章也详细讨论了 GPT-Neo：

[`www.marktechpost.com/2021/05/24/eleutherai-develops-gpt-3s-free-alternative-gpt-neo`](https://www.marktechpost.com/2021/05/24/eleutherai-develops-gpt-3s-free-alternative-gpt-neo)

[`medium.com/georgian-impact-blog/gpt-neo-vs-gpt-3-are-commercialized-nlp-models-really-that-much-better-f4c73ffce10b`](https://medium.com/georgian-impact-blog/gpt-neo-vs-gpt-3-are-commercialized-nlp-models-really-that-much-better-f4c73ffce10b)

相比之下，OpenAI 的 GPT-3 有四个模型，从 27 亿参数（最小的模型）到 1750 亿参数的模型 Davinci，这是四个模型中最大和最著名的。有趣的是，GPT-Neo 在性能上超过了前三个 GPT-3 模型，但被 GPT-3 Davinci 模型超越。

## EleutherAI 和 GPT-J

除了上一节中讨论的两个模型之外，EleutherAI 还开发了 GPT-J 作为 GPT-3 的替代品：

[`github.com/philschmid/amazon-sagemaker-gpt-j-sample`](https://github.com/philschmid/amazon-sagemaker-gpt-j-sample)

此外，GPT-J Playground 可在线访问：

[`github.com/marshmellow77/gptj-playground`](https://github.com/marshmellow77/gptj-playground)

GPT-J 模型可在以下位置获取：[`huggingface.co/EleutherAI/gpt-j-6B`](https://huggingface.co/EleutherAI/gpt-j-6B)。

GPT-J 也在 SageMaker 中可用：

[`huggingface.co/blog/gptj-sagemaker`](https://huggingface.co/blog/gptj-sagemaker)

[`blog.eleuther.ai/why-release-a-large-language-model`](https://blog.eleuther.ai/why-release-a-large-language-model)

### GPT-J 的变体

使用 8 位权重的量化 Cedille/fr-boris 是 Cedille 的 GPT-J (fr-boris) 版本，具有 60 亿参数。您可以在 Google Colaboratory 或提供类似 GPU 的台式机上生成和微调该模型。该模型灵感来源于 GPT-J 8 位：

[`huggingface.co/gustavecortal/fr-boris-8bit`](https://huggingface.co/gustavecortal/fr-boris-8bit)

[`huggingface.co/hivemind/gpt-j-6B-8bit`](https://huggingface.co/hivemind/gpt-j-6B-8bit)

## YaLM (Yandex)

YaLM 100 B 是一个具有 1000 亿参数的开源类似 GPT 的神经网络，用于生成和处理文本。YaLM 在超过两个月的时间里使用来自各种来源的近 2 太字节的数据进行训练。如果您计划下载 YaLM，则需要 200 GB 的空闲空间。有关 YaLM 的更多信息，请在此处获取：

[`github.com/yandex/YaLM-100B`](https://github.com/yandex/YaLM-100B)

## GPT-3 的其他替代方案

前一节包含了对 GPT-3 的开源替代方案，而本节包含了对 GPT-3 的闭源替代方案。实际上，来自各个公司的竞争性模型很多，其中一些在此列出：

- AlexaTM (Amazon)
- Atlas (Meta)
- Chinchilla (DeepMind)
- Clova (Naver CLOVA)
- ColBERT
- Galactica (Meta)
- Gato (DeepMind)
- GLaM (Google)
- Gopher (DeepMind)
- Gshard (Google)
- M6 (Alibaba DAMO)
- Jurassic-1 (AI21)
- LaMDA (Google)
- Macaw (AI2)
- NLLB (Meta)
- RETRO (DeepMind)
- SetFit
- Sphere (Meta)
- Switch (Google)
- T-NLG (Microsoft)
- UniT (Meta)
- Wu Dao (中国大学)
- XGLM (Meta)

您可以在网上找到更多关于这些模型的信息。这些模型的一些比较可以帮助您更好地理解它们的本质和应用。

例如，Chinchilla 是一个 700 亿参数的模型，它在 Gopher（一个 2800 亿参数的模型）、GPT-3（1750 亿参数模型）、Jurassic-1（1780 亿参数）、Megatron-Turing NLG（5300 亿参数）以及 MMLU 基准测试中均显著优于 Gopher。鉴于当前 NLP 发展的高速度，预计在可预见的未来将开发出更大、更快的 LLM。

还有一点需要记住的是，一些大型语言模型是稀疏的，这意味着它们在任何给定时间点只激活相对较小的参数子集。其他模型被称为*密集模型*，因为它们激活模型中的所有参数。这里展示了这两种类型模型的示例。

稀疏型大型语言模型：

- GLaM: 1.2 T (97 B)
- Switch: 1.6 T
- Wu DAO 2.0: 1.75 T

稠密型大型语言模型：

- LaMDA: 137 B
- Gopher: 280 B
- Megatron: 530 B

## 其他话题

最近有几个重要话题（本书未讨论）引起了人们的关注，例如与大规模部署人工智能系统相关的伦理问题、算法对决策过程的影响，以及数据来源和数据中的偏差程度。更多信息可以在网上找到：

[`artificialintelligence-news.com/2021/12/16/oxford-union-invites-an-ai-to-debate-the-ethics-of-its-own-existence/`](https://artificialintelligence-news.com/2021/12/16/oxford-union-invites-an-ai-to-debate-the-ethics-of-its-own-existence/)

另一个问题与许多模型提供错误信息的事实有关：即使没有涉及伦理问题，不可靠的答案也可能成为问题。有趣的是，真实的（更准确）模型往往更具有伦理性，因此人工智能模型中的伦理与真实性之间存在联系。

人工智能的最新进展正在创造一种乐观情绪，突破可能即将到来。确实，自然语言处理和人工智能的总体未来看起来既具有挑战性又充满希望，这些领域受到伦理原则的指导，可能引导我们走向更加谨慎和繁荣的生活方式。

### 有毒内容

人们更加关注解决种族主义、性别歧视、性别偏见、年龄偏见和仇恨相关的内容。不幸的是，有毒输出的可能性与输入文本的有毒性相关。随着人工智能系统变得更加强大，这些系统产生的输出与可接受的人类价值观偏离的可能性更大。然而，更强大的人工智能系统可能能够阻止有毒文本。

在医疗保健领域，人们开始关注由人工智能控制的机器人开药和进行手术的问题。此外，当机器人出错时，还涉及法律问题和责任问题，例如谁负责（所有者还是机器人制造商？）以及确定应施加何种处罚（停用一个机器人还是同一系列中的所有机器人？）。

## AI 在医疗保健领域

DeepMind 开发了 AlphaFold，为解决蛋白质折叠问题做出了重大贡献，这个问题被称为“生物学中的 50 年难题”。AlphaFold 在比赛中以大幅优势获胜。

为了让您了解 AlphaFold 的显著影响，德国图宾根马克斯·普朗克发育生物学研究所的进化生物学家 Andrei Lupas 表示：“在花费了十年时间尝试一切之后，427 组的[AlphaFold]模型在半小时内就为我们提供了结构。” ([`www.nature.com/articles/d41586-020-03348-4`](https://www.nature.com/articles/d41586-020-03348-4)) AlphaFold 的成功导致了 DeepMind 和弗朗西斯·克里克研究所之间的紧密合作，共同研究蛋白质设计和基因组学：

[`www.crick.ac.uk/news/2022-07-06_the-francis-crick-institute-and-deepmind-join-forces-to-apply-machine-learning-to-biology`](https://www.crick.ac.uk/news/2022-07-06_the-francis-crick-institute-and-deepmind-join-forces-to-apply-machine-learning-to-biology)

## 人工智能与能源消耗

另一个研究领域涉及模型训练过程中的能源消耗和碳足迹。由艾伦研究所、微软、Hugging Face 等机构参与的协作创建了一个用于测量 Azure 上机器学习程序电力消耗（但不包括排放）的工具：

[`techcommunity.microsoft.com/t5/green-tech-blog/charting-the-path-towards-sustainable-ai-with-azure-machine/ba-p/2866923`](https://techcommunity.microsoft.com/t5/green-tech-blog/charting-the-path-towards-sustainable-ai-with-azure-machine/ba-p/2866923)

Carbontracker、Experiment Tracker、EnergyVis 和 CodeCarbon 使用内存消耗、CPU 和 GPU 的值来计算估算。进行在线搜索以获取有关这些产品的更多信息。

## 摘要

本章从对 Gini 不纯度、熵和交叉熵的快速介绍开始，这些是理解 Kullback-Leibler（KL）散度的基础。此外，您还学习了使用人类反馈的强化学习（RLHF），它可以利用 KL 散度。

接下来，您看到了 GPT-3 的各种提示及其完成情况，包括 SVG、代数和数论、烹饪食谱、与股票相关的提示以及数学提示。

此外，您还学习了如何从 Python 代码中创建和使用 `OPEN_API_KEY` 变量来调用 OpenAI API。您还看到了 OpenAI 的 `temperature` inference 参数和 `completion()` API 的详细信息。

此外，您还了解了一些基于 GPT-3 的应用，例如 AlphaCode、BlenderBot 3 和一些写作助手。最后，您还了解了一些 GPT-3 的开源变体，如 EleutherAI 和 YaLM。

# 第九章：CHATGPT 和 GPT-4

本章包含了关于 ChatGPT 和 GPT-4 的主要特性以及它们的一些竞争对手的信息。

本章的第一部分深入探讨了 ChatGPT，以及 ChatGPT 与 Google 搜索的比较。您还将了解 ChatGPT 的自定义指令、提示和 ChatGPT 游戏场。此外，您还将了解 ChatGPT 插件，如高级数据分析（以前称为代码解释器）和代码低语者。

本章的第二部分讨论了关于 ChatGPT 的一些担忧，以及 ChatGPT 的优缺点。此外，您还将了解 ChatGPT 的替代方案和 VizGPT 的数据可视化。

本章的第三部分深入探讨了 GPT-4，一些 GPT-4 的推理参数和微调。您还将了解一些竞争对手，如 CoPilot 和 Codex。本章的最后部分向您介绍了 LlaMa-2 以及如何下载 LlaMa-2，以便您可以在笔记本电脑上微调此模型。

## 什么是 CHATGPT？

“聊天机器人战争”正在加剧，主要竞争对手的长期价值仍有待确定。一个竞争对手是 ChatGPT-3.5（或简称 ChatGPT），这是 OpenAI 的一款基于 AI 的聊天机器人。ChatGPT 通过提供对话式回复来响应用户的查询：[`chat.openai.com/chat`](https://chat.openai.com/chat)。

ChatGPT 注册用户的增长率非常惊人。最接近的竞争对手是 iPhone，它在 2.5 个月内达到一百万用户，而 ChatGPT 在 *六天内* 达到一百万用户。ChatGPT 达到约 18 亿用户后，然后下降到大约 15 亿用户，您可以在图表 [`decrypt.co/147595/traffic-dip-hits-openais-chatgpt-first-times-hardest`](https://decrypt.co/147595/traffic-dip-hits-openais-chatgpt-first-times-hardest) 中看到。

注意，尽管 Meta 的 Threads 在会员数量方面超过了 ChatGPT，但 Threads 的日活跃用户数量下降了约 50%。六个知名公司/产品与 ChatGPT 达到一百万会员的时间框架比较可以在 [`www.syntheticmind.io/p/01`](https://www.syntheticmind.io/p/01) 上找到。

前面的 URL 还包含有关 Will Hobick 的信息，他使用 ChatGPT 编写了一个用于电子邮件相关任务的 Chrome 扩展程序，尽管他没有 JavaScript 经验或编写 Chrome 扩展程序的能力。Will Hobick 在线提供了更多关于他的 Chrome 扩展程序的信息：

[`www.linkedin.com/posts/will-hobick_gpt3-chatgpt-ai-activity-7008081003080470528-8QCh`](https://www.linkedin.com/posts/will-hobick_gpt3-chatgpt-ai-activity-7008081003080470528-8QCh)

### ChatGPT：GPT-3 的“强化版”？

ChatGPT 被称为 GPT-3 的“强化版”，并且有一些共识认为 ChatGPT-3 是目前世界上最好的聊天机器人。确实，ChatGPT 可以执行多种任务：

- 写诗
- 写作文章
- 编写代码
- 角色扮演
- 拒绝不适当的要求

此外，它对自然语言查询的响应质量超过了其前辈 GPT-3 的能力。另一个有趣的特性包括能够承认自己的错误。ChatGPT 还提供“提示回复”，这是你可以问 ChatGPT 的例子。ChatGPT 的一个有趣用途是生成分手的短信：

[`www.reddit.com/r/ChatGPT/comments/zgpk6c/breaking_up_with_my_girlfriend/`](https://www.reddit.com/r/ChatGPT/comments/zgpk6c/breaking_up_with_my_girlfriend/)

ChatGPT 生成的圣诞歌词可在网上找到：

[`www.cnet.com/culture/entertainment/heres-what-it-sounds-like-when-ai-writes-christmas-lyrics`](https://www.cnet.com/culture/entertainment/heres-what-it-sounds-like-when-ai-writes-christmas-lyrics)

ChatGPT 的一个可能不会让有小孩的父母感到亲切的事实是，ChatGPT 告诉孩子们圣诞老人不存在：

[`futurism.com/the-byte/openai-chatbot-santa`](https://futurism.com/the-byte/openai-chatbot-santa)

[`www.forbes.com/sites/lanceeliot/2022/12/21/pointedly-asking-generative-ai-chatgpt-about-whether-santa-claus-is-real-proves-to-be-eye-opening-for-ai-ethics-and-ai-law`](https://www.forbes.com/sites/lanceeliot/2022/12/21/pointedly-asking-generative-ai-chatgpt-about-whether-santa-claus-is-real-proves-to-be-eye-opening-for-ai-ethics-and-ai-law)

### ChatGPT: Google “Code Red”

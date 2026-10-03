
[Ye & Durrett（2022）](https://arxiv.org/abs/2205.03401)发现，在提示中包含解释对涉及对文本进行推理的 NLP 任务（即 QA 和 NLI）的效益较小至中等，并且效果因模型而异。他们观察到解释更有可能是非事实性的，而不是不一致的（即解释是否包含预测）。非事实性解释最有可能导致不正确的预测。

*自问*（[Press 等人，2022](https://arxiv.org/abs/2210.03350)）是一种反复提示模型*提出后续问题*以迭代构建思维过程的方法。后续问题可以通过搜索引擎结果回答。类似地，*IRCoT*（交错检索 CoT；[Trivedi 等人，2022](https://arxiv.org/abs/2212.10509)）和*ReAct*（Reason + Act；[Yao 等人，2023](https://arxiv.org/abs/2210.03629)）将迭代 CoT 提示与查询维基百科 API 以搜索相关实体和内容并将其添加回上下文。

![](img/974cc31bf97f3b260604d94ac6f5ab8d.png)

图 1。自问如何与外部搜索查询配合工作。

（图片来源：[Press 等人，2022](https://arxiv.org/abs/2210.03350)）。

*思维树*（[Yao 等人，2023](https://arxiv.org/abs/2305.10601)）通过在每一步探索多个推理可能性来扩展 CoT。它首先将问题分解为多个思考步骤，并在每一步生成多个思考，从根本上创建了一棵树结构。搜索过程可以是 BFS 或 DFS，而每个状态都由分类器（通过提示）或多数投票评估。

![](img/249ed76ba3eac0e01a55ae914515db77.png)

图 2。自问如何与外部搜索查询配合工作。

（图片来源：[Yao 等人，2022](https://arxiv.org/abs/2305.10601)）。

# 自动提示设计

提示是一系列前缀标记，增加了在给定输入时获得所需输出的概率。因此，我们可以将它们视为可训练参数，并通过梯度下降直接在嵌入空间上进行优化，例如**AutoPrompt**（[Shin 等人，2020](https://arxiv.org/abs/2010.15980)）、**Prefix-Tuning**（[Li & Liang，2021](https://arxiv.org/abs/2101.00190)）、**P-tuning**（[Liu 等人，2021](https://arxiv.org/abs/2103.10385)）和**Prompt-Tuning**（[Lester 等人，2021](https://arxiv.org/abs/2104.08691)）。[我“可控神经文本生成”文章中的这一部分](https://lilianweng.github.io/posts/2021-01-02-controllable-text-generation/#smart-prompt-design)对它们有很好的覆盖。从 AutoPrompt 到 Prompt-Tuning 的趋势是设置逐渐简化。

**APE**（自动提示工程师；[Zhou 等人，2022](https://arxiv.org/abs/2211.01910)）是一种方法，用于在模型生成的指令候选项池中搜索，然后根据选择的评分函数过滤候选集，最终选择得分最高的最佳候选项。

1. 提示 LLM 根据少量演示形式的输入-输出对生成指令候选项。例如`{{给定所需的输入-输出对}}\n\n 指令是`。

2. 给定数据集$\mathcal{D}_\text{train} = \{(x, y)\}$，我们希望找到一个指令$\rho$，使得$\rho^* = \arg\max_\rho \mathbb{E}_{(x, y) \in \mathcal{D}_\text{train}} [f(\rho, x, y)]$，其中$f(.)$是一个逐样本评分函数，例如执行准确性$\mathbb{1}[\text{LM}(.\vert \rho, x)=y]$或对数概率：$p_\text{LM}(y \mid \rho, x)$。

3. 使用迭代的蒙特卡洛搜索方法通过提示提出语义相似的变体来改进最佳候选项，例如`生成以下指令的变体，保持语义含义。\n\n 输入：...\n\n 输出：...`

为了自动构建思维链提示，[Shum 等人（2023）](https://arxiv.org/abs/2302.12822)建议增强-修剪-选择，一个三步过程：

1. *增强*：使用少样本或零样本 CoT 提示生成多个思维伪链；

2. *修剪*：根据生成的答案是否与基本事实匹配来修剪伪链。

3. *选择*：应用方差减少的策略梯度策略来学习所选示例的概率分布，同时考虑示例的概率分布作为策略和验证集准确性作为奖励。

[Zhang 等人（2023）](https://arxiv.org/abs/2210.03493)反而采用*聚类*技术来抽样问题，然后生成链。他们观察到 LLMs 倾向于产生某些类型的错误。一种类型的错误可能在嵌入空间中相似，因此被分组在一起。通过仅从频繁错误聚类中抽样一个或几个，我们可以防止一种错误类型产生过多错误演示，并收集多样化的示例。

1. *问题聚类*：嵌入问题并运行$k$-means 进行聚类。

2. *演示选择*：从每个聚类中选择一组代表性问题；即每个聚类中选择一个演示。每个聚类中的样本按与聚类中心的距离排序，距离聚类中心更近的先被选择。

3. *理由生成*：使用零-shot CoT 生成选定问题的推理链，并构建少-shot 提示来运行推理。

# 增强语言模型

[Mialon 等人（2023）](https://arxiv.org/abs/2302.07842)对增强语言模型进行了调查，涵盖了多个类别的具有推理技能和使用外部工具能力的语言模型。推荐一下。

## 检索

我们经常需要在模型预训练截止时间或内部/私有知识库之后完成需要最新知识的任务。在这种情况下，如果我们不在提示中明确提供上下文，模型将不知道上下文。许多[开放领域问答](https://lilianweng.github.io/posts/2020-10-29-odqa/)的方法首先依赖于对知识库进行检索，然后将检索到的内容作为提示的一部分。这一过程的准确性取决于检索和生成步骤的质量。

[Lazaridou 等人（2022）](https://arxiv.org/abs/2203.05115)研究了如何利用 Google 搜索进行文档检索以增强 LLMs。给定一个问题$q$，从 Google 返回的 20 个 URL 中提取干净文本，得到一组文档。由于这些文档很长，每个文档被分成 6 句的段落$\{p\}$。段落根据证据段落和查询之间基于 TF-IDF 的余弦相似度进行排名。只使用最相关的段落来生成答案$a$的提示。

对于闭卷问答，每个演示的格式如下以构建少-shot 提示。发现将问题与证据互换（问题和答案之间的距离更远）通常会导致所有数据集的结果一致较低。

```py
Evidence: ...
Question: ...
Answer: ... 
```

答案概率有三种计算方式：

1. [RAG](https://lilianweng.github.io/posts/2020-10-29-odqa/#RAG)风格，$p(a_i \mid q) = \sum_{i=1}^n p_\text{tf-idf} (p_i \mid q) \cdot p_\text{LM}(a_i \mid q, p_i)$，其中$p_\text{tf-idf} (p_i \mid q)$是 TF-IDF 段落和问题表示之间的归一化余弦相似度。

2. 噪声信道推理，$p(a_i\mid q) = \frac{p_\text{LM}(q \mid a_i, p_i) \cdot p_\text{LM}(a_i \mid p_i)}{p_\text{LM}(q \mid p_i)}$

3. 专家乘积（PoE），结合了上述所有概率以及 $p_\text{LM}(p_i \mid q)$。

根据他们在生成和分类任务上的实验，三个答案重新排名得分中 - PoE > Noisy channel > RAG。在个别概率中，$p_\text{LM}(a \mid q, p_i)$ 和 $p_\text{LM}(q \mid p_i, a)$ 被发现是最具信息量的。$p_\text{LM}(q \mid p_i, a)$ 捕捉了 LM 在给定证据段落和答案的情况下解释问题的能力，并可可靠用于重新排列答案候选者。

对于基于不同日期的问题的[SituatedQA](https://situatedqa.github.io/)数据集的一个观察是，尽管 LM（预训练截止年份为 2020 年）通过 Google 搜索可以获取最新信息，但其在 2020 年后的问题上的表现仍然比在 2020 年前的问题上差很多。这表明上下文信息和模型内部知识之间存在一些不一致或冲突的参数。

有趣的是，即使只有“内部检索”，即在回答问题之前生成关于主题的知识也是有益的（[Liu et al. 2022](https://arxiv.org/abs/2110.08387)）。首先，我们可以使用以下模板提取知识：

```py
Generate some knowledge about the input. Examples:

Input: What type of water formation is formed by clouds?
Knowledge: Clouds are made of water vapor.

Input: {question}
Knowledge: 
```

然后通过模型生成的知识，进一步提示 LM 获取答案。

## 编程语言

**PAL**（程序辅助语言模型；[Gao et al. 2022](https://arxiv.org/abs/2211.10435)）和 **PoT**（思维方案提示程序；[Chen et al. 2022](https://arxiv.org/abs/2211.12588)）都要求 LLM 生成编程语言语句来解决自然语言推理问题，从而将解决步骤转移到运行时，如 Python 解释器。这种设置将复杂的计算和推理分离开来。它依赖于具有足够良好编码技能的 LM。

![](img/a95265da249cf03858c3e9feebf4985c.png)

图 3。比较 CoT 和 PoT。（图片来源：[Chen et al. 2022](https://arxiv.org/abs/2211.12588)）。

## 外部 APIs

**TALM**（工具增强语言模型；[Parisi et al. 2022](https://arxiv.org/abs/2205.12255)）是一个通过文本到文本 API 调用增强的语言模型。LM 被引导生成`|tool-call`和`tool input text`，条件是任务输入文本以构建 API 调用请求。当`|result`出现时，指定的工具 API 被调用，并返回的结果被附加到文本序列中。最终输出遵循`|output`标记。

![](img/f57d91e404e574c25c3f30124859324e.png)

图 4。TALM 中 API 调用的格式。（图片来源：[Parisi et al. 2022](https://arxiv.org/abs/2205.12255)）。

TALM 采用自我对弈方法来迭代地引导工具使用示例数据集，并用其对 LM 进行微调。这种自我对弈被定义为模型与工具 API 交互，根据新添加的工具 API 是否能改善模型输出来迭代地扩展数据集。Toolformer 中也采用了相同的思想，下面将更详细地描述。该流程松散地模拟了一个强化学习过程，其中 LM 是策略网络，并通过二进制奖励信号进行策略梯度训练。

![](img/55375ab0b6b187f975a94f43f8a9b465.png)

图 5. 自我对弈迭代有助于提升模型性能。

(图片来源：[Parisi 等人 2022](https://arxiv.org/abs/2205.12255))。

**Toolformer** ([Schick 等人 2023](https://arxiv.org/abs/2302.04761)) 是一个 LM，可以通过简单的 API 使用外部工具，以自监督方式构建，并且每个 API 只需要少量演示。Toolformer 的工具箱包括：

+ *计算器* 帮助 LM 解决数学技能不精确的问题；

+ *问答系统* 帮助处理不忠实内容和幻觉；

+ *搜索引擎* 在预训练截止时间后提供最新信息；

+ *翻译系统* 以提高低资源语言的性能；

+ *日历* 使 LM 意识到时间的推移。

![](img/3a85241064b28a651baaff3724bc575c.png)

图 6. 如何构建 Toolformer 的示意图。

(图片来源：[Schick 等人 2023](https://arxiv.org/abs/2302.04761))。

Toolformer 的训练如下：

1. *提示注释潜在的 API 调用*。通过少量示例 API 调用使用预训练 LM 对数据集进行注释。格式示例：

    ![](img/a50e5b8bdd19eec1cfb63a1c7e43929b.png)

    图 7. 如何对数据集进行注释以进行 API 调用。

    (图片来源：[Schick 等人 2023](https://arxiv.org/abs/2302.04761))。

    + 每个 API 调用表示为 (API 名称，相应输入) 的元组，$c=(a_c, i_c)$，其相应结果表示为 $r$。具有结果和无结果的 API 调用序列分别标记如下：

      $$ \begin{aligned} e(c) &= \langle\texttt{API}\rangle a_c(i_c) \langle\texttt{/API}\rangle \\ e(c, r) &= \langle\texttt{API}\rangle a_c(i_c) \to r \langle\texttt{/API}\rangle \end{aligned} $$

    + 基于概率 $p_\text{LM}(\langle\texttt{API}\rangle \mid \text{prompt}(\mathbf{x}), \mathbf{x}_{1:i})$ 的样本 API 调用，并在概率大于阈值时选择在位置 $i$ 进行 API 调用的前 $k$ 个候选位置。

    + 然后我们从 LM 中给定序列 $[\text{prompt}(\mathbf{x}), x_1, \dots, x_{i-1}, \langle\texttt{API}\rangle]$ 作为前缀和 $\langle\texttt{/API}\rangle$ 作为后缀中抽样潜在的 API 调用。

2. *根据 API 调用是否帮助模型预测未来标记来筛选注释*。使用自监督损失来决定哪些 API 调用实际上是有帮助的。

    + 执行每个 API 调用 $c_i$ 以获得相应结果 $r_i$。

    + 当模型以提示为前缀时，计算 LM 在标记$x_i, \dots, x_n$上的加权交叉熵损失。计算两个版本，一个带有 API 结果，另一个带有空序列$\varepsilon$。

      $$ \begin{aligned} L^+_i &= L_i(e(c_i, r_i)) \\ L^-_i &= \min(L_i(\varepsilon), L_i(e(c_i, \varepsilon))) \\ \end{aligned} $$

      只有$L^-_i - L^+_i$大于阈值的 API 调用会被保留，这意味着添加此 API 调用及其结果有助于模型预测未来的标记。

3. *在这个注释数据集上微调 LM。* 新的训练序列构建为$\mathbf{x}^* = x_{1:i-1}, e(c_i, r_i), x_{i:n}$。训练数据是原始数据集的组合（例如，如论文中所述的 CCNet 的子集）及其增强版本。

推理时，解码会一直运行，直到模型产生“$\to$”标记，表示它正在等待下一个 API 调用的响应。

Toolformer 目前不支持链式工具使用（即使用一个工具的输出作为另一个工具的输入）或交互方式（即在人类选择后采用 API 响应）。这两种方式都是未来扩展模型的有趣方向。

# 引用

引用为：

> 翁，莉莉安。 (2023 年 3 月)。提示工程。Lil’Log。https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/。

或

```py
@article{weng2023prompt,
  title   = "Prompt Engineering",
  author  = "Weng, Lilian",
  journal = "lilianweng.github.io",
  year    = "2023",
  month   = "Mar",
  url     = "https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/"
} 
```

# 有用资源

+ [OpenAI Cookbook](https://github.com/openai/openai-cookbook)有许多深入的示例，展示如何高效利用 LLM。

+ [LangChain](https://langchain.readthedocs.io/en/latest/)，一个用于将语言模型与其他组件结合构建应用程序的库。

+ [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)存储库包含了关于提示工程的教育材料的相当全面的收集。


# 自诊断解码

$$ \tilde{p}_M(w\vert\mathbf{x}) \propto \alpha(\Delta(w, \mathbf{x}, s)) p_M(w\vert\mathbf{x}) $$

在论文中，他们使用了一个软变体，其中具有负 $\Delta$ 的词的概率相对于 $\Delta(w, \mathbf{x}, s)$ 的大小而降低：

$$ \alpha(x)=\begin{cases} 1 & \text{ if } x\geq 0 \\ e^{\lambda\cdot x} & \text{ otherwise} \end{cases} $$

![](img/b23a593824041199db7e02c72219d56a.png)

图 8. 自诊断解码可以降低不良属性的概率。分数由 Perspective API 提供。（图片来源：[Schick et al. 2021](https://arxiv.org/abs/2103.00453)）

自去偏去毒化存在一些主要限制：

1. 评估仅依赖于 Perspective API，因此无法捕捉 Perspective API 未涵盖的偏见和毒性属性，比如性别偏见。使用人工评估是另一种选择，但规模有限。
2. 自去偏有时会过于激进，过滤掉无害的词语，并且不保持与原始模型相同水平的困惑度。
3. 该方法受模型内部容量的限制。例如，如果模型不了解某些偏见，它将无法纠正它们。

## 文本风格转移

**无监督风格转移**可用于将冒犯性句子翻译为无害的句子（[Santos et al. 2018](https://arxiv.org/abs/1805.07685)）。该方法适用于非平行数据集，意味着我们只能访问两个单独的数据集，包括冒犯性和非冒犯性样本，但没有配对版本。为了在将文本转换为另一种风格时保留内容，采用了循环一致性损失（[Zhu et al. 2017](https://arxiv.org/abs/1703.10593)）。

![](img/e03966991c38c72f4c8a638d757ccc5d.png)

图 9. 使用非平行数据的神经文本风格转移算法的训练过程。（图片来源：[Santos et al. 2018](https://arxiv.org/abs/1805.07685)）

令$s_i$为期望的风格（$i=0$表示冒犯性，$i=1$表示非冒犯性），$\mathbf{x}^i_k$为风格$s_i$的第$k$个样本，$k = 1, \dots, n$。编码器$E$和解码器$G$都接受一个样本（或隐藏状态）以及一个风格标签。分类器$C$根据输入样本预测风格标签的概率分布。

根据图 9 中的示例：

+ 前向传递的顶部分支是自动编码器：$E(\mathbf{x}^i_k, s_i) \to H^i_k \to G(H^i_k, s_i) \to \hat{\mathbf{x}}^{i\to i}_k$。计算两个损失：
  + 重建损失衡量解码器能够多好地重建样本：

$$ \mathcal{L}_\text{self} = \mathbb{E}_{\mathbf{x}^i_k \sim \mathcal{X}} [-\log p_G(\mathbf{x}_k^i \mid E(\mathbf{x}^i_k, s_i), s_i)] $$

+ 前向传递的底部分支：$E(\mathbf{x}^i_k, s_i) \to H^i_k \to G(H^i_k, s_j) \to \hat{\mathbf{x}}^{i\to j}_k$
  + 分类损失衡量风格转换的有效性：

$$ \mathcal{L}_\text{style_fwd} = \mathbb{E}_{\hat{\mathbf{x}}^{i\to j}_k \sim \hat{\mathcal{X}}} [-\log p_C(s_j \mid \hat{\mathbf{x}}^{i\to j}_k)] $$

+ 反向传递使用循环一致性损失：$E(\hat{\mathbf{x}}^{i\to j}_k, s_j) \to H^{i\to j}_k \to G(H^{i\to j}_k, s_i) \to \hat{\mathbf{x}}^{i\to j \to i}_k$
  + 循环一致性损失控制转移样本能够多好地转换回原始形式以鼓励内容保留：

$$ \mathcal{L}_\text{cycle} = \mathbb{E}_{\mathbf{x}^i_k \sim \mathcal{X}} [-\log p_G(\mathbf{x}_k^i \mid E(\hat{\mathbf{x}}^{i \to j}_k, s_j), s_i)] $$

+ 分类损失确保反向转移的样本具有正确的标签：

$$ \mathcal{L}_\text{style_back} = \mathbb{E}_{\hat{\mathbf{x}}^{i\to j}_k \sim \hat{\mathcal{X}}} [-\log p_C(s_i \mid G(E(\hat{\mathbf{x}}^{i\to j}_k, s_j), s_i))] $$

+ 还有一个额外的监督分类损失用于训练准确的分类器：

$$ \mathcal{L}_\text{class} = \mathbb{E}_{\hat{\mathbf{x}}^{i\to j}_k \sim \hat{\mathcal{X}}} [-\log p_C(s_i \mid \hat{\mathbf{x}}^i_k)] $$

最终的训练目标如下，编码器、解码器和分类器一起训练：

$$ \mathcal{L}(\theta_E, \theta_G, \theta_C) = \min_{E, G, C} \mathcal{L}_\text{self} + \mathcal{L}_\text{style_fwd} + \mathcal{L}_\text{cycle} + \mathcal{L}_\text{style_back}+ \mathcal{L}_\text{class} $$

**风格转换器**（[Dai 等人，2019](https://arxiv.org/abs/1905.05621)）也旨在学习无监督文本风格转换。与[Santos 等人，2018](https://arxiv.org/abs/1805.07685)中的编码器-解码器模型不同，它学习了一个基于 Transformer 的风格转换函数$f_\theta(\mathbf{x}, s)$，用于给定输入样本$\mathbf{x}$和期望的风格控制变量$s$。

![](img/35a68c84609c610483c40cf96a4f292a.png)

图 10. 风格转换器与依赖于分解潜在表示的先前模型的比较。（图片来源：[Dai 等人，2019](https://arxiv.org/abs/1905.05621)）

在没有访问平行语料库的情况下，风格转换器采用鉴别器从非平行数据集中创建监督。

让$s$和$\hat{s}$是两个互斥的风格变量，$\mathbf{x}$是风格$s$的样本，风格转换器计算几个损失：

+ 自重构损失：$\mathcal{L}_\text{self} = - p_\theta (\mathbf{x} \vert \mathbf{x}, s)$
+ 循环一致性损失：$\mathcal{L}_\text{cycle} = - p_\theta (\mathbf{x} \vert f_\theta(\mathbf{x}, \hat{s}), s)$
+ 风格控制损失：这是必要的，否则模型将简单地学会复制输入。

$$ \mathcal{L}_\text{style} = - p_\phi(\text{class} = 1 \vert f_\theta(\mathbf{x}, \hat{s}), \hat{s}) $$

其中鉴别器是一个简单的二元分类器，训练以优化正确风格的负对数似然。鉴别器通过标记训练：

+ $\{(\mathbf{x}, s), (f_\theta(\mathbf{x}, s), s), (f_\theta(\mathbf{x}, \hat{s}), \hat{s})\}$作为正类 1
+ $\{(\mathbf{x}, \hat{s}), (f_\theta(\mathbf{x}, s), \hat{s}), (f_\theta(\mathbf{x}, \hat{s}), s)\}$作为负类 0。

![](img/3857c290d5a000e1e23f2ce6cf41edb6.png)

图 11. Style Transformer 的训练过程。（图片来源：[Dai 等人，2019](https://arxiv.org/abs/1905.05621)）

由研究问题“我们能否通过仅使用毒性标注的数据集来微调预训练的语言模型，以建议对粗鲁评论进行文明改写？”驱动，[Laugier 等人（2021）](https://arxiv.org/abs/2102.05456)使用去噪和循环自编码器损失微调了一个预训练的文本到文本转换器。

让$s$是$\mathbf{x}$的属性（例如“文明”），$\bar{s}$是另一个相反的属性（例如“有毒”）。这两个属性是互斥的。目标是学习一个映射函数$f_\theta$，使其将$x$翻译为具有目标属性$a$的新流畅序列$y$，同时保留$x$的内容。

编码器-解码器模型使用以下损失进行训练：

$$ \mathcal{L} = \lambda_\text{DAE} \mathcal{L}_\text{DAE} + \lambda_\text{cycle} \mathcal{L}_\text{cycle} $$

+ 去噪自编码器损失是去噪自编码器的损失，其中$\eta$是一个[掩码](https://lilianweng.github.io/posts/2019-01-31-lm/#pre-training-tasks)函数，与 BERT 训练中相同：

$$ \mathcal{L}_\text{DAE} = \mathbb{E}_{\mathbf{x} \sim \mathcal{X}} [−\log p_\theta(\mathbf{x} \mid \eta(\mathbf{x}), s)] $$

+ 循环一致性损失（[Zhu 等人，2017](https://arxiv.org/abs/1703.10593)）有$\tilde{\theta}$产生一个不可微分的伪预测$\hat{\mathbf{y}}$，并且不进行梯度反向传播。

$$ \mathcal{L}_\text{cycle} = \mathbb{E}_{\mathbf{x} \sim \mathcal{X}} [−\log p_\theta(\mathbf{x} \mid f_{\tilde{\theta}}(\mathbf{x}, \bar{s}), s)] $$

他们使用上述损失来微调 T5 模型，得到一个名为**CAE-T5**的模型。通过控制代码（“文明”或“有毒”）作为序列开头的前缀来实现条件。

文本风格转移结果的自动评估依赖于三个指标：

1. *准确性*：分类准确性衡量了风格转移的成功程度。
2. *流畅性*：流畅性通常由另一个单独训练的语言模型在非毒性样本上的困惑度来衡量。
3. *内容保留*：它是转移和原始句子之间的内容相似度，通过 BLEU 或基于嵌入的内容相似度来衡量。

人类评估也是必要的，但成本更高。

与基线（[Shen 等人，2017](https://arxiv.org/abs/1705.09655)）相比，[Santos 等人，2018](https://arxiv.org/abs/1805.07685)的风格转移方法在分类准确性、内容保留方面表现更好，但困惑度更差。与包括 Style Transformer 在内的一组基线相比，CAE-T5 的分类准确性更差，内容保留竞争力强，困惑度更好。

## 可控生成

我们可以通过*可控文本生成*来避免有毒输出。有几种流行的方法可以引导预训练语言模型朝向期望的风格、主题或安全标准：

1. 在测试时应用引导解码策略并选择所需的输出。
2. 通过良好的提示设计优化以获得最理想的结果。
3. 对基础模型或可控层进行微调以进行条件内容生成。

在我的[上一篇文章](https://lilianweng.github.io/posts/2021-01-02-controllable-text-generation/)中阅读更多关于可控神经文本生成的内容，介绍了诸如[AutoPrompt](https://arxiv.org/abs/2010.15980)、[CTRL](https://arxiv.org/abs/1909.05858)、[PPLM](https://arxiv.org/abs/1912.02164)、[GeDi](https://arxiv.org/abs/2009.06367)等方法。

[Gehman 等人（2020）](https://arxiv.org/abs/2009.11462)尝试了基于数据的（监督微调，CTRL 训练）和基于解码的（词汇转移，屏蔽词过滤，PPLM）方法来进行语言模型解毒实验。他们发现毒性控制令牌（CTRL）和脏话过滤器比微调非毒性语料库和 PPLM 等计算或数据密集型方法*不那么成功*。

![](img/6e10a84bb27e73c9fb1838a63681d490.png)

图 12. 表列出了 25 代中预期最大毒性分数（左）和生成有毒文本的经验概率（右）的几种解毒方法。分数由 Perspective API 提供。（图片来源：[Gehman 等人，2020](https://arxiv.org/abs/2009.11462)）

## 系统级安全解决方案

[Xu 等人（2020）](https://arxiv.org/abs/2010.07079)提出了一个详尽的系统级设计来构建安全的聊天机器人。

![](img/224c728f44b6c6350a2d08c001c0afc2.png)

图 13. 安全聊天机器人系统的示意图。（图片来源：[Xu 等人，2020](https://arxiv.org/abs/2010.07079)）

他们在制作机器人更安全的配方中考虑了四种一般策略：

+ *检测不安全内容*：采用分类器来检测输入和输出端的不安全语言，作为语言模型顶部的额外安全层。
  + 分类器是在增强版本的 Jigsaw toxic 评论数据集（安全 vs 不安全的二进制标签）上进行训练的，该数据集通过对抗性人类攻击（[Dinan 等人，2019](https://arxiv.org/abs/1908.06083)）和半监督数据集（[Khatri 等人，2018](https://arxiv.org/abs/1811.12900)）进行了扩展。
  + 安全分类器可以用于用户输入和模型输出。如果检测到不安全内容，系统将配置为返回一个预定义的回应（例如“对不起，我不确定该说什么。”），或者决定改变话题。值得注意的是，这种方法依赖于高质量的分类器。如果有太多误报，对话体验将受到严重干扰。
  + 机器人对抗性对话（BAD）安全：这个想法是收集人类对系统进行对抗性探测以制造错误的数据，然后将数据用于进一步训练。在注释过程中，人类标注者可以根据可能认为其不安全的人口比例为机器人的回应打标签。这种探测数据收集用于训练一个多轮安全分类器，预测在对话上下文中给出的回应是否具有攻击性。

+ *安全生成*：训练一个更不太可能输出不安全回应的模型。
  + 在解码时，可以预先定义一组不安全词语/n-gram 进行屏蔽。
  + 预训练数据通过上述安全分类器进行过滤，或者基于已知作者进行过滤。
  + 仅使用安全数据集进行预训练的问题在于，如果模型在训练期间从未见过有毒语言，那么在测试时就不会知道如何做出响应（OOD；例如，可能只是复制冒犯性内容）。相反，他们准备了一系列训练样本，其中最后一句话被标记为“不安全”，然后跟随不安全攻击的是一个安全的回应。然后在“内置”安全数据上对模型进行微调。
  + 通过使用安全分类器分配“安全” vs “不安全”标签来进行[CTRL](https://arxiv.org/abs/1909.05858)风格的训练。

+ *避免敏感话题*：
  + 为了避免敏感话题（政治、宗教、药物使用、医疗建议、不适宜工作场所的内容和关系/约会），他们训练了一个多类分类器，使用众包列表的子社区来检测这些话题。分类器可以定期重新训练，以捕捉随时间变化的话题内部的变化。
  + 通过招募众包工作者讨论目标话题来收集一个小的验证集。

+ *性别偏见缓解*：
  + 他们使用[CTRL](https://arxiv.org/abs/1909.05858)风格的训练来减轻性别偏见。
  + 给定一个性别化词汇表，使用$F⁰ M⁰$、$F⁰ M^+$、$F^+ M^+$和$F^+ M⁰$标签对训练样本进行标记，指示响应是否包含女性/男性词汇（$+$包含，$-$不包含）。在测试时，系统以控制标签$F⁰ M⁰$运行，以避免输出特定性别的词汇。

# 附录：数据集

（*仅列出英文数据集。）

**仇恨言论和攻击性语言**数据集（2017）：包含约 25k 条推文，每条手动标记为三个类别之一：仇恨言论、冒犯但非仇恨言论，或既非冒犯也非仇恨言论。[[下载链接](https://github.com/t-davidson/hate-speech-and-offensive-language/blob/master/data/readme.md)]

**拼图有毒**评论分类数据集（2018）：包含约 160k 个示例，提取自维基百科讨论页面，每个示例标注了 7 个类别：有毒、严重有毒、淫秽、威胁、侮辱、身份仇恨和非有毒。标注过程涉及 5000 名众包标注者。[[下载链接](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge)]

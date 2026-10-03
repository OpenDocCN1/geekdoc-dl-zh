
```python
def translate(model, src_sentence):
    model.eval()
    src = seqs2tensors([src_sentence], token2idx)[0]
    num_chars = src.size(dim=0)
    tgt_chars = greedy_decode(
        model, src, max_len=num_chars + 20)
    tgt_chars = tensors2seqs([tgt_chars], idx2token)[0]
    if tgt_chars[-1] == '</s>':
        tgt_chars = tgt_chars[:-1]
    tgt_str = ''.join(tgt_chars)
    return tgt_str
```

我们现在可以在一些示例上运行翻译器。尽管远非完美，有时甚至完全错误，但对于这样一个仅使用字符的小模型来说，结果相当有前景：

```python
>>> translate(translator, 'Bonjour !')
'Good day.'
>>> translate(translator, "Va-t'en !")
'Go away.'
>>> translate(translator, 'Attends-moi !')
'Wait me.'
>>> translate(translator, 'Viens à la maison ce soir')
'Come home at home tonight.'
>>> translate(translator, 'Viens manger !')
'Come any money.'
```

### 17.5.10 提升性能

我们编写的程序仅仅是一个起点，我们可以通过一些修改来提升其性能。最好的方法是遵循 Vaswani 等人 (2017)以及 Rush (2018)在*The Annotated Transformer*笔记本中的教学实现。^(⁶⁷) 我们在此概述几个选项：

1. 首先，我们可以增加训练数据量。例如，机器翻译研讨会（如 WMT 2014）的数据集很容易获取，并且是该领域最受欢迎的数据集之一。它们也在论文中用作基准；^(⁶⁸)
2. 然后，我们应该用子词替换字符序列。我们可以使用 BPE 算法对文本进行分词，参见第 13 章*子词分段*以及 SentencePiece 程序。^(⁶⁹) Vaswani 等人对英法对使用了 32,000 个子词；
3. Vaswani 等人的优化器使用了可变学习率，他们从非常低的值开始，在所谓的预热阶段，学习率随步数线性增加，然后随步数减少；
4. Vaswani 等人还通过平滑输出符号（字符或子词）获得了改进。当我们计算经典的交叉熵时，我们用单位向量（独热编码）对真实值进行编码。相反，对于给定的预测，平滑会缩小真实单位向量，![$${\mathbf {e}}_i$$](img/116925_3_En_17_Chapter_TeX_IEq46.png)，并将剩余的概率质量分配给其他符号![$${\mathbf {e}}_{j \neq i}$$](img/116925_3_En_17_Chapter_TeX_IEq47.png)。新的真实分布是：

   ![$$\displaystyle \begin{aligned} (1 - \epsilon) {\mathbf{e}}_i + \frac{\epsilon}{N_{\text{subwords}} -1}\sum_{j= 1, j \neq i}^{N_{\text{subwords}}} {\mathbf{e}}_j, \end{aligned}$$](img/116925_3_En_17_Chapter_TeX_Equm.png)

   其中![$$\epsilon = 0.1$$](img/116925_3_En_17_Chapter_TeX_IEq48.png)。我们使用第 6.1.4 节的 KL 散度来衡量真实分布与预测分布之间的损失。我们可以使用 PyTorch 的`nn.KLDivLoss()`来实现它。我们也可以将`nn.CrossEntropyLoss()`类的`label_smoothing`参数设置为 0.1；
5. 在我们的实现中，我们使用了贪心解码。Vaswani 等人 (2017)则使用了束搜索，他们解码了四个并发序列。在每个解码步骤，对于四个序列中的每一个![$$(\mathtt {\textless s\textgreater }, x_1^b, x_2^b, \ldots , x_i^b)$$](img/116925_3_En_17_Chapter_TeX_IEq49.png)（其中*b*从一到四），束搜索会考虑四个得分最高的下一个标记![$$x_{i+1}^b$$](img/116925_3_En_17_Chapter_TeX_IEq50.png)。总共，我们有 16 个候选序列。该算法计算每个候选序列的最终序列概率：

   ![$$\displaystyle \begin{aligned} P(x_{i + 1}^b|\mathtt{\textless s\textgreater }, x_1^b, x_2^b, \ldots, x_i^b) \prod_{j=1}^{i} P(x_{j}^b|\mathtt{\textless s\textgreater }, x_1^b, x_2^b, \ldots, x_{j-1}^b), \end{aligned}$$](img/116925_3_En_17_Chapter_TeX_Equn.png)

   对 16 个序列进行排序，并继续处理最好的四个。
6. 所有这些将需要比普通笔记本电脑可用的计算能力更强的算力。GPU 可以提供显著的加速。PyTorch 文档提供了关于如何将程序适配到 GPU 计算的教程。^(⁷⁰)

## 17.6 解码器

在第 15 章*自注意力与 Transformer*和第 16 章*预训练编码器：BERT 语言模型*的编码器之后，本章的编码器-解码器，独立的解码器是第三种 Transformer 架构。实际上，这样的解码器是一个带有掩码输入的编码器，因此我们可以使用自回归过程对其进行训练和运行，参见图 17.7（左）。

![](img/116925_3_En_17_Fig7_HTML.png)

两个流程图。左图。从输入到输出的流程经过输入嵌入、掩码多头注意力、加法与归一化、前馈网络，以及加法与归一化。右图。输入嵌入经过 RMS 归一化、掩码多头注意力和前馈网络，然后得到输出。

图 17.7

带有后层归一化（左）和预归一化（右）的 Transformer 解码器

其背后的原理是，如果编码器能够构建输入的语义表示，那么解码器也能做到，因为它具有几乎相同的结构。那么，为什么不直接将输入提供给编码器，然后让它以自回归的方式预测输出呢？Radford 等人（2018）将此表述为最大化每个预测的乘积：

$$\displaystyle \begin{aligned} \prod_{i = 1}^N P(x_i|x_1, x_2, \ldots, x_{i-1}). \end{aligned}$$

例如，Radford 等人（2019）提出使用类似以下的序列来训练模型：

`answer the question, document, question, answer`

`translate to french, english text, french text`

以回答问题和翻译句子。在这两项任务中，我们都通过指定我们期望解码器做什么来辅助它：回答问题或翻译成法语。其余部分的数据与第 16.8.3 节 BERT 应用中的数据或第 17.4 节翻译中的数据类似。然后，给定一个类似以下的任务：

`answer the question, document, question`

`translate to french, english text`

编码器将自回归地生成答案或法语文本。

更正式地说，我们根据输入和任务预测输出：

$$\displaystyle \begin{aligned} P(\text{output}|\text{input}, \text{task}). \end{aligned}$$

这个条件通常被称为**提示**，而输出则被称为**答案**或**补全**。

### 17.6.1 解码器架构

最近的解码器架构，如 Touvron 等人（2023a）所实现的，具有一些特殊之处。

1. 首先，归一化是在传递给注意力和前馈子层之前应用的（见图 17.7，右侧部分）：

   $$\displaystyle \begin{aligned} X' = X + \text{MultiheadAttention}(\text{Norm}(X))). \end{aligned}$$

   在第 15.4 节中，我们是在之后应用归一化的。

2. 其次，`Norm`函数是嵌入向量的单位归一化，按嵌入维度缩放，$\sqrt {d_{\text{model}}} \frac {{\mathbf {x}}_i}{||{\mathbf {x}}_i||}$（Zhang 和 Sennrich 2019）：

   $$\displaystyle \begin{aligned} \begin{array}{ccl} \text{RMSNorm}(x_{i,1}, x_{i,2}, \ldots, x_{i,d_{\text{model}}}) &=& \sqrt{\frac{d_{\text{model}}}{\sum_{j=1}^{d_{\text{model}}} x_{i,j}²}} \cdot (x_{i,1}, x_{i,2}, \ldots, x_{i, d_{\text{model}}}),\\ &=&\frac{\sqrt{d_{\text{model}}}}{||{\mathbf{x}}_i||} \cdot {\mathbf{x}}_i.\\ \end{array} \end{aligned}$$

   这种归一化比第 15.4 节中的更快，因为输入只是被重新缩放。

3. 所有的 ReLU 激活函数，$\max (0, x)$，都被 SwiGLU 函数（Shazeer 2020）所取代。该函数使用定义为以下的 Swish 函数：

   $$\displaystyle \begin{aligned} \text{Swish}_\beta (x) = x\sigma(\beta x), \end{aligned}$$

   其中$\sigma$是逻辑函数。该激活函数将 Swish 应用于输入的线性变换，$\mathbf {x}W + \mathbf {b}$，并计算与另一个线性变换，$\mathbf {x}V +\mathbf { c}$的 Hadamard 积：

   $$\displaystyle \begin{aligned} \text{Swish}_\beta (\mathbf{x}W + \mathbf{b}) \odot (\mathbf{x}V +\mathbf{ c}). \end{aligned}$$

   ReLU 将所有负数设置为零，并且是非线性的。SwiGLU 是连续的，不会将小的负值归零。Shazeer（2020）表明，使用后者函数，transformer 在 GLUE 基准测试上获得了更好的结果。

4. Touvron 等人（2023a）用旋转位置嵌入（RoPE）（Su 等人 2024）取代了绝对位置编码。使用带状矩阵，我们通过对初始位置编码中的坐标对应用旋转来获得它们。这种技术使注意力机制能够告知两个 token 它们的相对位置。

除了这些特性之外，编码器还包含大量技术细节，累积起来可以产生重大差异。我们参考 Touvron 等人（2023a）、Touvron 等人（2023b）和 Jiang 等人（2023）了解一些最新的细节。

### 17.6.2 训练过程

与 BERT 编码器一样，解码器首先在原始语料库上进行预训练。这些语料库现在规模相当大，代表了文本网络的重要部分，包括维基百科和 CommonCrawl，^(⁷¹)来自 arXiv 的科学论文，^(⁷²)以及来自 GitHub 的编程语言代码。互联网包含许多重复和低质量的内容。Wenzek 等人（2020）描述了一种使用哈希码和语言模型来识别它们的技术。在去重和清理之后，一些预训练语料库现在超过了 2 万亿个 token。

到目前为止，我们还没有指定编码器的架构参数及其数量。作为一般原则，编码器的大小必须与文本信息的数量相匹配。当前的模型，如 Llama，具有 32 到 80 层编码层，$d_{\text{model}}$值范围从 4096 到 8192，32 到 64 个注意力头，模型参数数量从 70 亿到 700 亿不等。一旦模型创建完成，拟合其参数的预训练过程就遵循监督自回归语言模型的过程，并根据前面的 token 预测下一个 token。

一旦我们有了预训练模型，我们必须将其调整为适应我们希望它完成的不同任务。第一种可能性是在一组示例上对其进行微调，正如我们在 BERT（第 16.8 节）中看到的那样。微调数据集由提示及其补全的配对组成。给定一个配对作为输入，模型使用监督自回归技术进行微调，就像在预训练步骤中一样。调整模型参数，使其预测正确的补全。关于公共指令对数据集，Longpre 等人（2023）描述了包含超过 1500 万个示例的 Flan 集合。该数据集是多语言的，作者将任务分为 1800 个不同的类别，如翻译、总结或解释。

解码器模型是自回归的。这意味着，无论输入是什么，它们都会开始生成一个序列，如第 10.8 节所述。一个令人惊讶的特性是，它们通常仅凭预训练参数就能输出合理的答案。除了微调之外，第二种技术就是利用这种被称为零样本学习的特性。这可以通过提供一个示例（单样本学习）或几个示例（少样本学习）来补充，以在称为提示工程的过程中进一步引导答案。对于所有这些设置，指令、示例和提示都作为输入给出，模型则生成答案。Brown 等人（2020）给出了翻译方面的示例，我们在图 17.8 中进行了复现。![](img/116925_3_En_17_Fig8_HTML.png)

一个表格展示了零样本、单样本和少样本学习下的任务描述和提示。单样本和少样本部分也展示了示例。

图 17.8

少样本学习。改编自 Brown 等人（2020）

其效果如此之好的原因尚未完全明了；这可能是由于存储在矩阵中的海量知识。尽管如此，提示工程并非总是轻而易举，可能需要几次迭代，用户才能从机器那里得到他/她想要的结果。

## 17.7 进一步发展

在最后一章中，我们介绍了 Transformer 和 Transformer 解码器架构。这些系统使自然语言处理在机器翻译、问答或文本生成方面取得了重大进展。它们的吸引力在于，它们可以在无需或只需少量架构更改的情况下扩展规模，并消化海量知识。因此，这引发了一场追求巨无霸的竞赛，大型公司开始在庞大的语料库上训练 Transformer，需要巨大的计算资源。不幸的是，这种发展目前超出了我们大多数人的能力范围。

幸运的是，许多模型的作者现在会发布他们的参数以及训练程序。这激发了该领域令人难以置信的活动和创造力，因为任何人都可以重用这些模型（有时是在意想不到的应用中）、微调参数、优化其表示，甚至找到以更低的成本从头开始重新创建它们的方法。新的模型和基准测试任务以惊人的速度出现，在这样一个快速发展的领域，很难写出一个确定的结论。未来尚未书写，为了避免过时，我们能做的最好的事情就是参与其中，并努力塑造它。

脚注 1234567891011

# 索引

## A

Abadi, M. 208

Abeillé, A. 334, 335

激活函数 199

Adam 186

形容词 326

副词 326

Aelius Donatus 325

对齐 474

Allauzen, C. 83

语素变体 342

歧义 4, 345

美国信息交换标准代码 (ASCII) 85

标注语料库 48

标注方案 85

Antworth, E.L. 346, 347

近似字符串匹配 77

*Ars grammatica* 325

注意力 426

属性 150

属性域 150

助动词 326

## B

回退 267

反向传播 201

Baeza-Yates, R. 244, 251

词袋模型 246

Bahdanau, D. 480

Ba, J. 186

Ba, J.L. 435

英语语料库 277, 278

基线 382, 383

基本多语言平面 88

批量梯度下降 170

Baudot, É. 86

BDLex 338

Beesley, K.R. 348, 353

Beltrami, E. 287

Bentivogli, L. 461

Bentley, J. 242

Benzécri, F. 294

Benzécri, J.-P. 294, 322

Berkson, J. 180, 192

圣经研究 50

来自 Transformer 的双向编码器表示 (BERT) 449

二元语法 254

双语评估替代翻译 (BLEU) 482

二元交叉熵 183

BIOES 方案 414

BIO 方案 413

Bird, S. 8

Björkelund, A. 353

Bohbot, H. 339

Bojanowski, P. 322

玻尔兹曼分布 221

Boscovich, R.J. 165

Bourne, S.R. 242

牛耕式转行书写法 229

分支因子 272

Brants, T. 267, 270

Breiman, L. 158

Brill 标注器 415

Brill, E. 422, 423

Brin, S. 248

广播 127

Brockett, C. 461

Brown, P.F. 473, 476

Brown, T. 498

Buchholz, S. 414, 415

Buckley, C. 248

Bullinaria, J.A. 299

Busa, R. 82, 83

字节顺序标记 94

字节对编码 (BPE) 357, 379

## C

Calmès, M. de 338

Calzolari, N. 329, 330

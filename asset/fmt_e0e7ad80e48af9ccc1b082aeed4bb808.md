
```
LlamaForCausalLM(
  (model): LlamaModel(
    (embed_tokens): Embedding(32000, 8192)
    (layers): ModuleList(
      (0-79): 80 x LlamaDecoderLayer(
        (self_attn): LlamaAttention(
          (q_proj): Linear(in=8192, out=8192)
          (k_proj): Linear(in=8192, out=1024)
          (v_proj): Linear(in=8192, out=1024)
          (o_proj): Linear(in=8192, out=8192)
          (rotary_emb): LlamaRotaryEmbedding()
        )
        (mlp): LlamaMLP(
          (gate_proj): Linear(in=8192, out=28672)
          (up_proj): Linear(in=8192, out=28672)
          (down_proj): Linear(in=28672, out=8192)
          (act_fn): SiLUActivation()
        )
        (input_layernorm): LlamaRMSNorm()
        (post_attention_layernorm): LlamaRMSNorm()
      )
    )
    (norm): LlamaRMSNorm()
  )
  (lm_head): Linear(in=8192, out=32000)
)
```

为了适应页面行长度，我修改了原始输出：`in`代表`in_features`，`out`代表`out_features`，所有线性层都有一个额外的`bias=False`参数。令牌词汇表大小为32,000，嵌入大小（`$d_{model}$`）为8,192。模型有80个相同的解码器块（`LlamaDecoderLayer`）。每个块包含一个自注意力子层（`*_proj`是投影层）、一个具有单个隐藏层的前馈网络（`LlamaMLP`）、旋转嵌入（`LlamaRotaryEmbedding`）、均方根（RMS）归一化（`LlamaRMSNorm`）和SiLU激活（`SiLUActivation`）。我们注意到，该激活函数与论文中定义的SwiGLU激活函数不同。

7. 然后，我们运行推理：

```python
sequences = text_gen_pipeline(
    text_inputs='What is the answer to the ultimate question of life, the universe, and everything?',
    max_new_tokens=200,
    num_beams=2,
    top_k=10,
    top_p=0.9,
    do_sample=True,
    num_return_sequences=2,
)
```

这里，`text_inputs`是用户提示，作为初始输入序列。`num_return_sequences=2`参数表示模型将生成两个独立的响应（稍后详述）。以下是第一个响应：

```
**Answer:** The answer to the ultimate question of life, the universe, and everything is 42.
**Explanation:**
The answer 42 is a humorous and satirical response to the idea that there is a single, definitive answer to the ultimate questions of life, the universe, and everything. The answer was first proposed by Douglas Adams in his science fiction series "The Hitchhiker's Guide to the Galaxy," where
```

正如我们所看到的，响应在事实上是正确的，但由于`max_new_tokens=200`参数设置的限制而被中断。

让我们分析`text_gen_pipeline`调用的其余参数，因为它们都与生成新令牌的策略有关。LLM以softmax操作结束，该操作输出词汇表中所有令牌的概率分布。选择下一个令牌的最简单方法是贪婪策略，总是选择概率最高的令牌。然而，这通常不是最优的，因为它可能会将高概率词隐藏在低概率词之后。澄清一下，一个令牌在当前生成序列状态下可能被分配了低概率，而另一个令牌会被选中代替它。这意味着包含当前低概率令牌的潜在序列将不存在。因此，即使它后面有高概率令牌，我们也永远不会知道，因为低概率令牌阻止了进一步探索。解决这个问题的一种方法是通过设置`do_sample=True`来使用束搜索策略。在这种情况下，算法考虑整个当前序列的概率，而不仅仅是最新令牌的概率。因此，新令牌将是最大化序列整体概率而非其局部概率的令牌。`num_beams=2`参数表示算法总是保留两个概率最高的序列（束）。由于我们可以有多个输出序列时，`num_return_sequences=2`参数表示要返回的序列数量。例如，如果`num_beams=5`且`num_return_sequences=3`，算法将从所有五个可用序列中返回三个最高概率的序列（`num_return_sequences > num_beams`是无效参数）。`early_stopping=True`参数表示当所有束假设都达到序列结束符（`[EOS]`）时，生成即告完成。`top_k=10`参数表示算法将仅从概率最高的前10个词元中采样，无论它们的序列概率如何。`top_p=0.9`类似于`top_k`，但它不是仅从最可能的`$k$`个词元中采样，而是从组合概率超过概率`$p$`的最小可能词元集合中进行选择。

至此，我们对 Transformers 库及整个章节的介绍就结束了。

## 总结

LLM 是经过各种修改以适应其巨大规模的大型 Transformer。在本章中，我们讨论了这些修改，以及 LLM 与常规 Transformer 之间的定性差异。首先，我们关注了它们的架构，包括更高效的注意力机制，如稀疏注意力和前缀解码器。我们还讨论了 LLM 架构的细节。接下来，我们调研了最新的 LLM 架构，特别关注了 GPT 和 LLaMa 系列模型。然后，我们讨论了 LLM 训练，包括训练数据集、Adam 优化算法和各种性能改进。我们还讨论了 RLHF 技术和 LLM 的涌现能力。最后，我们介绍了 Hugging Face Transformers 库。

在下一章中，我们将讨论用于计算机视觉 (CV) 的 Transformer、多模态 Transformer，并继续介绍 Transformers 库。

# 9 大语言模型的高级应用

在前两章中，我们介绍了 Transformer 架构，并了解了其最新的大规模化身，即大语言模型 (LLMs)。我们在自然语言处理 (NLP) 任务的背景下讨论了它们。NLP 是 Transformer 最初的应用领域，至今仍是 LLM 发展的前沿领域。然而，该架构的成功促使研究界探索 Transformer 在其他领域的应用，例如计算机视觉。

在本章中，我们将重点关注这些领域。我们将讨论 Transformer 作为卷积网络（CNN，*第4章*）的替代品，用于图像分类和目标检测等任务。我们还将学习如何将它们用作图像的生成模型，而不是像我们之前所做的那样用于文本。我们还将实现一个模型微调示例——这是我们在*第8章*中未能做到的。最后，我们将实现一个新颖的 LLM 驱动应用。

在本章中，我们将涵盖以下主要主题：

- 使用 Vision Transformer 进行图像分类
- 检测 Transformer
- 使用稳定扩散生成图像
- 微调 Transformer
- 利用 LangChain 发挥 LLM 的威力

## 技术要求

我们将使用 Python、PyTorch、Hugging Face Transformers 库 (https://github.com/huggingface/transformers) 和 LangChain 框架 (https://www.langchain.com/, https://github.com/langchain-ai/langchain) 来实现本章中的示例。如果您没有包含这些工具的环境，请不要担心——该示例可作为 Jupyter Notebook 在 Google Colab 上获取。代码示例可在本书的 GitHub 仓库中找到：https://github.com/PacktPublishing/Python-Deep-Learning-Third-Edition/tree/main/Chapter09。

## 使用 Vision Transformer 进行图像分类

**Vision Transformer** (*ViT, An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale*, https://arxiv.org/abs/2010.11929) 通过引入一种巧妙的图像处理技术，证明了注意力机制的适应性。将 Transformer 用于图像输入的一种方法是用四个变量对每个像素进行编码——像素强度、行、列和通道位置。每个像素编码都是一个简单**神经网络 (NN)** 的输入，该网络输出一个`$d_{model}$`维的嵌入向量。我们可以将三维图像表示为这些嵌入向量的一维序列。它作为模型的输入，其方式与词元嵌入序列相同。每个像素将在注意力块中关注其他每个像素。

这种方法存在一些与输入序列长度（上下文窗口）相关的缺点。与一维文本序列不同，图像具有二维结构（颜色通道不会增加像素数量）。因此，输入序列长度随着图像尺寸的增加而呈二次方增长。即使是一个小的 64x64 图像也会导致输入序列长度为 64*64=4,096。一方面，这使得模型计算密集。另一方面，由于每个像素都关注整个长序列，模型将难以学习图像的结构。CNN 通过使用滤波器来解决这个问题，滤波器将单元的输入大小限制在其直接周围区域（感受野）。为了理解 ViT 如何解决这个问题，让我们从下图开始：

![](img/5f071b2e626bf363c4b0bd4a6b06a2f5_294_0.png)

让我们用`$(H, W)$`表示输入图像的分辨率，用`$C$`表示通道数。然后，我们可以将输入图像表示为一个张量，`$\mathbf{x} \in \mathbb{R}^{H \times W \times C}$`。ViT 将图像分割成一系列二维方形块，`$\mathbf{x}_p \in \mathbb{R}^{N \times P^2 \times C}$`（图 9.1）。这里，`$(P, P)$`是每个图像块的分辨率（`$P=16$`），`$N = (H \times W)/P^2$`是块的数量（也是输入序列长度）。块序列作为模型的输入，其方式与词元序列相同。

接下来，输入块`$\mathbf{x}_p$`作为线性投影的输入，该投影为每个块输出一个`$d_{model}$`维的**块嵌入**向量。块嵌入形成输入序列`$\mathbf{z}_0$`。我们可以用以下公式总结从块到嵌入的过程：

`$$\mathbf{z}_o = \left[\mathbf{x}_{cls}; \mathbf{x}_p^{(1)} E; \mathbf{x}_p^{(2)} E; \dots \mathbf{x}_p^{(N)} E\right] + \mathbf{E}_{pos}$$`

这里，`$\mathbf{E} \in \mathbb{R}^{(P^2 \cdot C) \times d_{model}}$`是线性投影，`$\mathbf{E}_{pos} \in \mathbb{R}^{(N+1) \times d_{model}}$`是静态位置编码（与原始 Transformer 中相同）。

一旦我们有了嵌入序列，ViT 就使用一个标准的仅编码器预归一化 Transformer 来处理它，类似于 BERT（第7章）。它有三种变体，如下所示：

| 变体 | 层数 | `$d_{model}$` | FFN 大小 | 注意力头数 | 参数量 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ViT-Base | 12 | 768 | 3072 | 12 | 86M |
| ViT-Large | 24 | 1024 | 4096 | 16 | 307M |
| ViT-Huge | 32 | 1280 | 5120 | 16 | 632M |

图 9.2 – ViT 变体。基于 https://arxiv.org/abs/2010.11929

编码器架构使用未掩码的自注意力，这允许一个词元关注整个序列，而不仅仅是前面的词元。这是合理的，因为在图像像素之间的关系中，前面的或下一个元素并不像文本序列中元素的顺序那样具有相同的意义。这两个模型之间的相似之处不止于此。像 BERT 一样，输入序列以一个特殊的 [CLS] (`$\mathbf{x}_{cls}$`) 词元（用于分类任务）开始。`$\mathbf{x}_{cls}$`词元的模型输出就是整个图像的输出。通过这种方式，`$\mathbf{x}_{cls}$`词元关注整个输入序列（即整个图像）。或者，如果我们取任何其他块的模型输出，我们将在所选块和序列中的其他块之间引入不平衡。

遵循 BERT 的先例，ViT 有预训练和微调阶段。预训练使用大型通用图像数据集（如 ImageNet），而微调则在较小的特定任务数据集上训练模型。

模型以一个**分类头**结束，该头在预训练期间包含一个隐藏层，在微调期间没有隐藏层。

ViT 的一个问题是，它在使用非常大的数据集（如包含 3 亿张带标签图像的 JFT-300M）进行预训练时表现最佳（*Revisiting Unreasonable Effectiveness of Data in Deep Learning Era*, https://arxiv.org/abs/1707.02968）。这使得训练比可比的 CNN 计算密集得多。许多 ViT 的进一步变体试图解决这个挑战，并且对原始模型提出其他改进。你可以在*《视觉Transformer综述》*（https://arxiv.org/abs/2012.12556）中了解更多，该论文会定期更新该领域的最新进展。

那么，让我们看看如何在实践中使用ViT。

### 使用Hugging Face Transformers中的ViT

在本节中，我们将借助Hugging Face Transformers及其`pipeline`抽象（我们在*第8章*中介绍过）来实现一个ViT图像分类的基本示例。让我们开始：

1. 导入`pipeline`抽象：

```python
from transformers import pipeline
```

2. 创建一个图像分类pipeline实例。该pipeline使用ViT-Base模型：

```python
img_classification_pipeline = pipeline(
    task="image-classification",
    model="google/vit-base-patch16-224")
```

3. 使用来自维基百科的自行车图像运行该实例：

```python
img_classification_pipeline("https://upload.wikimedia.org/wikipedia/commons/thumb/4/41/Left_side_of_Flying_Pigeon.jpg/640px-Left_side_of_Flying_Pigeon.jpg")
```

此代码输出以下前5个类别的概率分布（仅显示第一个类别）：

```
[{'score': 0.4616938531398773, 'label': 'tricycle, trike, velocipede'}]
```

这个例子很简单，但让我们深入分析ViT模型本身。我们可以通过`print(img_classification_pipeline.model)`命令来实现，该命令输出如下内容：


```python
# 假设 fine_tune_images 和 fine_tune_labels 是您的新数据集
# 像处理原始 MNIST 数据集一样进行规范化和重塑
fine_tune_images = fine_tune_images / 255.0
fine_tune_images = fine_tune_images.reshape(-1, 28, 28)
```

## 微调过程

准备好新数据集后，微调过程与最初训练模型的过程几乎完全相同。另一方面，如果您想防止模型忘记对其有用的信息，您应该考虑使用较慢的学习率。

```python
# 调整学习率
new_optimizer = Adam(learning_rate=0.0001)
# 再次编译模型
transformer.compile(optimizer=new_optimizer, loss=loss_object, metrics=['accuracy'])
# 微调模型
fine_tune_history = transformer.fit(fine_tune_images, fine_tune_labels, epochs=5, batch_size=32)
```

## 评估与适应

模型微调后，必须使用新获得的数据以及（如果可能）验证集重新评估它。这次评估的结果将揭示微调过程的效率。

```python
# 评估微调后的模型
fine_tune_loss, fine_tune_accuracy = transformer.evaluate(fine_tune_images, fine_tune_labels)
print("Fine-tuned model accuracy: {:.2f}%".format(fine_tune_accuracy * 100))
```

对模型进行微小调整的能力为现实世界中的广泛应用铺平了道路。例如，在医疗领域，一个经过训练可以识别 X 光图像中多种疾病的模型可以被微调以识别一种罕见疾病，这将有助于更快地做出诊断。在金融领域，一个经过训练可以预测股票价格的模型可以被微调以专注于特定行业。迁移学习，以及延伸的微调，是现代机器学习的重要组成部分，原因有很多，包括它提供的适应性。它使得将高容量模型（如 Transformer）应用于专门任务成为可能，与从头开始训练相比，通常能带来更好的性能。

# 文本摘要技术

将较长的文档浓缩成简洁而合乎逻辑的摘要，同时保留其最关键信息的过程被称为文本摘要。这是神经网络和机器学习中序列到序列任务的一个例子。最初为机器翻译开发的 Transformer 模型特别适合文本摘要过程。分析文本的两种主要方法是抽取式摘要和生成式摘要。

## 抽取式摘要

抽取式摘要技术通过筛选原始文本，找出并提取出体现内容精髓的完整句子来工作。这种方法保持了原始句子的完整性，只是挑选出承载大部分信息的句子来形成摘要。虽然这种技术对计算资源的要求可能较低，但有时会导致摘要虽然连贯，但缺乏简洁性。抽取式摘要的主要优点之一是其实施的简单性，以及产生语法正确摘要的高可能性。为此，`TextRank` 等算法利用句子嵌入和其他自然语言处理技术的力量，对最能代表文本整体主题的句子进行排序和选择。

## 生成式摘要

生成式摘要更进一步，不仅直接从源文本中选择文本，还允许摘要模型创造性地释义甚至创新新的短语或整个句子。这种先进的方法旨在构建不仅连贯而且简洁的摘要，以更紧凑的形式捕捉原始文本的含义。这里的主要挑战是确保新的、更简短的版本保留源材料的完整上下文和原始意图。基于 Transformer 的模型以其复杂的注意力机制而闻名，特别擅长生成式摘要。它们能够理解和处理文档的全部范围，考虑其所有细微差别，从而能够生成忠于源内容的高质量摘要。

## 混合方法

混合摘要方法结合了抽取式和生成式技术，以利用两者的优势。在这种方法中，模型首先利用抽取式过程来识别和挑选出构成内容骨干的关键句子。之后，它采用生成式方法来重新表述和完善这些句子，确保最终摘要不仅连贯全面，而且表达优雅。这种双步方法在处理复杂密集的文档时特别有价值，因为准确找出关键要素并以清晰简洁的方式表达它们至关重要。这种混合方法确保摘要既能准确反映源材料，又易于阅读和享受，提供了一种平衡有效的摘要解决方案。

通常用于文本摘要任务，特别是生成式摘要的架构是编码器-解码器模型。编码器处理输入文档并将信息压缩成固定大小的上下文向量。然后解码器使用该向量生成摘要。Transformer 模型自然地适合这种编码器-解码器框架。原始的 Transformer 模型本身就是一个编码器-解码器模型，其中编码器处理输入序列，解码器生成输出序列，两者协同工作。

文本摘要有其自身的一系列挑战。主要问题之一是保持信息量和简洁性之间的平衡。摘要应该简短，但也必须捕捉文档的精髓。另一个挑战是确保摘要的事实准确性，特别是在生成式摘要中，模型被允许生成新的句子。正在探索强化学习等先进技术来解决这些挑战。

## 构建生成式文本摘要模型

### 数据集与预备知识

在本演示中，让我们考虑使用 CNN/Daily Mail 数据集，这是一个常用于文本摘要任务的数据集。该数据集由新闻文章及其各自的摘要组成。您可以从以下 URL 下载：

[`cs.nyu.edu/~kcho/DMQA/`](https://cs.nyu.edu/~kcho/DMQA/)

下载后，您通常需要预处理文本，对其进行分词，然后将其转换为整数序列。我们将假设此预处理步骤已经完成。

### 模型架构

基于 Transformer 的编码器-解码器模型将作为我们将采用的生成式摘要方法的架构。作为输入提供的文本将由编码器处理，编码器将生成一个上下文向量。然后解码器将使用该上下文向量来生成摘要文本。编码器和解码器都将由多层 Transformer 单元组成。由于 Transformer 单元包含自注意力机制，这种架构使模型能够有效地管理长序列。这是因为该架构被设计成这样。

### 编码器实现

编码器部分将包含多层 Transformer 单元。每个单元将具有多头自注意力，后跟前馈神经网络。批归一化和层归一化将在适当的阶段应用。以下是使用 TensorFlow 创建编码器的简化代码片段：

```python
from tensorflow.keras import layers

class Encoder(layers.Layer):
    def __init__(self, num_layers, d_model, num_heads):
        super(Encoder, self).__init__()
        self.num_layers = num_layers
        self.enc_layers = [TransformerLayer(d_model, num_heads) for _ in range(num_layers)]

    def call(self, x, training, mask):
        for i in range(self.num_layers):
            x = self.enc_layers[i]
        return x  # (batch_size, input_seq_len, d_model)
```

### 解码器实现

此外，解码器将具有多层不同的 Transformer 单元。另一方面，它将具有额外的层来隐藏其多头注意力。因此，解码器能够在生成摘要中的每个单词时专注于编码器输出的不同方面。

```python
class Decoder(layers.Layer):
    def __init__(self, num_layers, d_model, num_heads):
        super(Decoder, self).__init__()
        self.num_layers = num_layers
        self.dec_layers = [TransformerLayer(d_model, num_heads) for _ in range(num_layers)]

    def call(self, x, enc_output, training, look_ahead_mask, padding_mask):
        for i in range(self.num_layers):
            x = self.dec_layers[i]
        return x
```

### 训练模型

定义编码器和解码器后，您可以继续编译和训练模型。选择合适的损失函数和优化器至关重要。鉴于这是一个序列到序列任务，损失函数的常见选择是分类交叉熵。

```python
model.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy'])
model.fit(train_dataset, epochs=20, batch_size=64, validation_data=val_dataset)
```

### 模型评估与摘要生成

训练阶段之后，您通常会使用单独的测试集评估模型，以确定其性能。为了生成摘要，您将使用束搜索或贪心解码等方法，这些方法旨在将解码器的输出转换为人类可读的文本。

### 底线

总结文本的任务，特别是以生成式方式进行，是一项既具有挑战性又值得回报的任务。因为它能够生成既简洁又连贯的摘要，所以它在医疗保健、律师事务所和新闻机构等各个领域都有应用。事实证明，基于 Transformer 的模型，凭借其所有的并行化和注意力机制，是执行此活动的极其有用的工具。因为它能够在考虑整个序列的同时生成单个单词，所以它非常适合生成高质量的摘要。通过这个实践练习，您现在拥有了构建、训练和实施文本摘要模型的基础知识。

# 性能优化技术

## 梯度裁剪

在优化 Transformer 模型时，梯度裁剪是最直接的技术之一。在训练深度神经网络的过程中，反向传播过程中计算的梯度如果变得过大或过小，可能会经历数值不稳定。这个问题被称为梯度爆炸和梯度消失问题。梯度裁剪技术通过将梯度限制在给定范围内来解决这个问题。当使用高学习率训练 Transformer 模型或处理涉及长序列的任务时，您会发现它特别有用。梯度裁剪技术通过调节梯度，确保模型更新既不过大也不过小。因此，训练过程更加一致和快速。

## 学习率调度

另一种重要的优化策略是学习率调度，它在训练过程的不同阶段调整学习率。在整个训练过程中保持恒定的学习率可能不是最有效的。在初始阶段，增加学习率可以帮助加速训练过程。然而，一旦模型开始收敛，最好降低学习率，以便对参数进行微调。`Vaswani` 等人提出的原始 Transformer 架构使用了一个定制的学习率调度器。该调度器在几个 epoch 内线性增加学习率，然后开始以与 epoch 数的平方根倒数成比例的方式降低学习率。这种学习率的动态调整有可能显著加速收敛，从而提高模型的整体性能。

## 层归一化

层归一化是一种已被证明在确保深度神经网络训练一致性方面非常有效的策略。在使用 Transformer 模型时，层归一化通常在残差连接之后和每个子层（如前馈神经网络或自注意力神经网络）之前应用。当每一层的激活被归一化时，它保证它们具有一致的均值和标准差，这有助于稳定训练。它还减少了内部协变量偏移现象的可能性，这种现象发生在训练过程中激活分布发生变化并阻碍学习速率时。

## 权重共享

权重共享是另一种优化策略，除了降低可训练参数的总数外，还有可能提高整体性能。权重共享是 Transformer 模型中经常使用的一种技术。这种技术应用于嵌入层和解码器中的预 softmax 线性变换之间。这种参数共享方法对齐了模型的输入和输出表示，并作为一种正则化形式，从而降低了模型过拟合的可能性。由于 Transformer 具有大量的参数，有时需要采用权重共享等策略来有效地训练模型。当数据量有限时，尤其如此。

## 混合精度训练

由于 Transformer 通常涉及大量的参数和计算，训练可能计算密集。混合精度训练需要对某些计算使用较低精度的算术（例如 `float16` 而不是 `float32`）。这降低了内存需求并加速了训练过程。尽管并非所有操作都可以在不承担风险的情况下以较低的精度执行，但许多深度学习框架（如 TensorFlow 和 PyTorch）提供了用于混合精度训练的简单 API。困难在于确保降低的精度不会对模型的性能产生负面影响，这通常是现代深度学习框架能够很好处理的问题。

## 选择正确的技术

为了使用 Transformer 模型实现最佳性能，需要深思熟虑地选择和组合各种优化方法。虽然有些方法旨在加速学习过程，但其他方法则专注于增强模型的泛化能力。由于架构的复杂性和对计算能力的要求，高效的优化对于成功部署是绝对必要的。如果您了解并实施多种知名的优化技术，您将能够显著提高 Transformer 模型的性能和效率。

## 应用学习率调度

在稳定 Transformer 模型训练的有效优化策略中，学习率调度是最有用的策略之一。在本节中，我们的主要重点是在 TensorFlow 中实现一个自定义学习率调度器，类似于 `Vaswani` 等人最初为 Transformer 架构提出的那个。该调度器最初将线性改进学习率，然后以与 epoch 数的平方根倒数成比例的方式降低该速率。

### 自定义学习率调度器

首先，让我们为我们的学习率制作一个专门的调度器。以下公式描述了学习率：

![](img/image-0-13.jpg)

以下是如何在 TensorFlow 中实现这一点：

```python
import tensorflow as tf

class CustomSchedule(tf.keras.optimizers.schedules.LearningRateSchedule):
    def __init__(self, d_model, warmup_steps=4000):
        super(CustomSchedule, self).__init__()
        self.d_model = d_model
        self.d_model = tf.cast(self.d_model, tf.float32)
        self.warmup_steps = warmup_steps

    def __call__(self, step):
        arg1 = tf.math.rsqrt(step)
        arg2 = step * (self.warmup_steps ** -1.5)
        return tf.math.rsqrt(self.d_model) * tf.math.minimum(arg1, arg2)
```

您可以在编译 Transformer 模型时使用此自定义调度器：

```python
learning_rate = CustomSchedule(d_model)
optimizer = tf.keras.optimizers.Adam(learning_rate, beta_1=0.9, beta_2=0.98, epsilon=1e-9)
model.compile(optimizer=optimizer, loss='sparse_categorical_crossentropy', metrics=['accuracy'])
```

最后，您可以像往常一样训练模型。学习率现在将根据调度动态变化：

```python
model.fit(train_dataset, epochs=20, batch_size=64, validation_data=val_dataset)
```

### 评估影响

模型训练完成后，必须进行分析以确定学习率调度对模型整体性能的影响。与另一个未使用学习率调度训练的模型版本相比，应分析训练损失、验证损失和其他指标。您应该注意到模型收敛更快，甚至可能达到更低的验证损失；这证明了您所使用的优化技术的有效性。

当您应用学习率调度时，您正在实施一种策略，该策略不仅加速了训练过程，而且有可能导致在未见过的数据上实现更好的泛化和性能。通过这个实践示例，您应该更好地理解如何有效地将优化技术应用于 Transformer 模型模拟。

## 总结

在本章中，主要重点是深入探讨 Transformer 模型的架构和优化技术。从 Transformer 的架构独特性开始，我们理解了它们与循环神经网络和卷积神经网络的显著不同，特别是在处理序列方面。自注意力机制被强调为基石，使模型能够考虑整个上下文，从而在机器翻译和摘要等任务中表现出色。这种详细的探索阐明了为什么 Transformer 现在是各种自然语言处理应用的首选架构。

我们还实际实现了一个 Transformer 模型，重点关注编码器和解码器架构。实践练习涵盖了从初始化到训练的步骤，提供了使用 TensorFlow 构建 Transformer 的全面理解。正是这种架构优势，结合自注意力机制，使得 Transformer 在序列到序列任务中非常强大，在各个方面都优于循环神经网络和 LSTM 等旧架构。

本章的后半部分深入探讨了专门为 Transformer 模型量身定制的优化技术。我们学习了各种策略，从梯度裁剪和学习率调度到层归一化和权重共享，每种策略都有其独特的优势。其中一个突出的技术是学习率调度，我们将其实际应用于我们的 Transformer 模型。这个练习展示了这些技术如何能够显著提高训练效率和模型性能。

本章旨在提供理论理解和实践技能的平衡结合。有了这些知识，您应该能够很好地构建、优化和理解 Transformer 模型，用于从文本摘要和翻译到问答和语言生成等更复杂任务的各种应用。这种理论与实践的结合对于任何希望使用 Transformer 深入自然语言处理领域的人来说都至关重要。

# 第七章：用于数据压缩和生成的自编码器

## 自编码器简介

### 简要概述

自编码器构成了无监督机器学习模型这一更大领域中的一个独特子类别。这些模型主要用于降维和特征学习。与传统的监督学习模型（其目标是将输入映射到标签）不同，自编码器的目标是尽可能准确地重建其输入数据。因此，它们对于异常检测、去噪，甚至在某种程度上生成建模等无监督任务特别有用。

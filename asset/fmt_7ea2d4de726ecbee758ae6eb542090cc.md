
结果表明，现代基于变压器的模型如何优于`GloVe`等经典模型，但性能往往是以速度为代价的，这对于一些应用来说是不可接受的。您可以在[hugging face 排行榜](https://huggingface.co/spaces/mteb/leaderboard)上查看最新结果。

![](img/2056360d0af161680a63f85233d54470.png)

来源:[https://arxiv.org/pdf/2210.07316.pdf](https://arxiv.org/pdf/2210.07316.pdf)

## [10. 高保真神经音频压缩](https://arxiv.org/abs/2210.13438) | [博文](https://ai.facebook.com/blog/ai-powered-audio-compression-technique/) | [代码+模型](https://github.com/facebookresearch/encodec)

*作者：Alexandre Défossez、Jade Copet、Gabriel Synnaeve 和 Yossi Adi。*

**❓为什么→** 压缩算法是互联网的支柱。经过多年对神经编解码器的研究，它们不仅在质量上，而且在方便性上都赶上了经典的健壮替代品。

**💡关键见解→** Meta 提出的压缩音频的方法由一个量化的自动编码器组成，该编码器根据重建和不利损失的组合进行训练。重构损失既在原始音频信号上也在`mel`谱图上，并且对抗性损失来自于需要对压缩表示和结果音频是否彼此对应进行分类的鉴别器。最后，量化表示上的额外正则化损失用于防止量化过度改变压缩表示。

![](img/fd4e83f22e3101b653bd9047263abe56.png)

来源：https://arxiv.org/pdf/2210.13438.pdf

所描述的方法并不特别新颖，但高度的优化性和稳健性是。这种方法在合理的音频质量下实现的压缩增益令人印象深刻，以低至`6kbps`的速度编码音频，保持了与`64kbps` `mp3`编解码器相当的质量，同时以大约`10`倍的实时系数解码。[这个例子](https://ai.facebook.com/blog/ai-powered-audio-compression-technique/)你可以自己听。

但是性能并不是唯一重要的变量，尽管对于压缩编解码器来说，便利性是经典编解码器难以超越的。从 Meta 关于这项研究的博客帖子来看，他们认为这是一项关键的使能技术，用于他们涉及元宇宙的更广泛的公司使命，因此我们预计该公司将很快在生产中利用这些模型。

*参考文献：*

*【1】《微调过的语言模型是零射学习者》Jason Wei 等人，2021。*

*【2】《思维链提示引发大型语言模型中的推理》Jason Wei 等，2022。*

*【3】《领域：检索-增强语言模型预训练》Kelvin Guu 等人 2020。*

*【4】《语言模型中自洽性提高思维推理链》王学智等 2022。*


*   `Perceiver_for_Multimodal_Autoencoding.ipynb`：多模态自动编码是指模型同时处理多种类型的输入数据。在此笔记本中，使用 UCF101 数据集的视频、音频和类别标签数据加载该数据集。使用多模态预处理和后处理，并且结果输出示出了重构的视频、音频和视频正在显示的内容的预测类别标签。

*   `Perceiver_for_masked_language_modeling_and_image_classification.ipynb`：在同一模型架构上显示屏蔽语言建模和图像分类，产生正确的文本和分类输出。

## 结论

我们已经介绍了通才模型感知者 IO、数据 2vec 和加托，并展示了感知者 IO 在 Paperspace 上的运行。它执行与图像、文本、音频和视频相关的任务。每一个都可以直接加载并运行，就像通常的 Paperspace 方式一样。

与大多数模型相比，这些模型在通用性方面向前迈进了一步。特别重要的是，它们不仅推广了早期的模型，而且在某些情况下还超越了它们。

虽然真正的人工智能在未来仍有一段路要走，但在短期内，这些模型可能会简化和拓宽人工智能和端到端数据科学的范围和能力。

感谢阅读！

### 后续步骤

我们可以采取的一些后续步骤是在 Paperspace 上运行这些模型，或者通过参考原始博客和论文来了解比这里给出的更详细的模型。请注意，许多更详细的论述将假设我们已经知道这里介绍的许多深度学习概念。

像他们的博客一样，感知者 IO 拥抱面部内容基于 DeepMind 的原始内容，但在 PyTorch + `.ipynb` 而不是 JAX + `.py` 中实现。

*   在 Paperspace 上尝试感知 IO

*   感知者 IO：博客（[深度思维](https://www.deepmind.com/blog/building-architectures-that-can-handle-the-worlds-data)、[抱脸](https://huggingface.co/blog/perceiver)）、[知识库](https://github.com/NielsRogge/Transformers-Tutorials/tree/master/Perceiver)、[论文](https://arxiv.org/abs/2107.14795)、[维基](https://en.wikipedia.org/wiki/Perceiver)

*   Data2vec：[博客](https://ai.facebook.com/blog/the-first-high-performance-self-supervised-algorithm-that-works-for-speech-vision-and-text/)，[知识库](https://github.com/facebookresearch/fairseq/tree/main/examples/data2vec)，[论文](https://arxiv.org/abs/2202.03555)

*   加托：[博客](https://www.deepmind.com/blog/a-generalist-agent)，[论文](https://arxiv.org/pdf/2205.06175)，[维基](https://en.wikipedia.org/wiki/Gato_(DeepMind))

*   在[文档](https://docs.paperspace.com/gradient/)和[教程](https://docs.paperspace.com/gradient/tutorials/)中了解更多关于 Paperspace 的信息

*   从其[存储库](https://github.com/facebookresearch/fairseq/tree/main/examples/data2vec)中试用 Data2vec

*   在其他任务、完整数据和此处未显示的不同数据集上试用代理

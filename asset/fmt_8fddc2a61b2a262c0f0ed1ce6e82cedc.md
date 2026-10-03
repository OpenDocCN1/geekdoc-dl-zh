
从下面的比较中可以看出，结果非常接近 `transformer-XL`，但是在优化内存使用方面有很大的好处。

![](img/2a5c91ce062b1f7d09681253f30b1de9.png)

*对比结果来自原论文* [*来源*](https://deepmind.com/blog/article/A_new_model_and_dataset_for_long-range_memory)

# 相关著作

## 改革家

用对位置敏感的散列法代替点积注意力，这种散列法将模型的复杂度从 `O(L2)` 变为 `O(L log L)`，并使用残差层的可逆版本而不是使用标准残差层。这些变化降低了计算成本，并使模型在更快的同时与变压器模型的状态竞争。

# 结论

仅此而已。我们探索了三种类型的变形金刚模型，希望现在能弄清楚它们为什么会复活。

受人类视觉和记忆的启发，这些模型让我们更接近真正像人脑一样工作的模型。我们离它还很远，但是变形金刚是朝着正确方向迈出的一大步。

感谢阅读！

查看我的最新文章：

[ML 模型的版本控制：为什么需要它，它是什么，如何实现它— neptune.ai](https://medium.com/coderbyte/version-control-for-ml-models-why-you-need-it-what-it-is-how-to-implement-it-neptune-ai-497ff85b2b1a)

# 关于变形金刚的其他资源

*   [深入研究深度学习参考书](https://d2l.ai/index.html) — 一本在线书籍，包含了对大多数深度学习算法的解释，并附有良好的代码样本。
*   [注意力是你所需要的全部](https://arxiv.org/abs/1706.03762) — 最初介绍变形金刚的原文。
*   [变形金刚——你只需要关注](https://mchromiak.github.io/articles/2017/Sep/12/Transformer-Attention-is-all-you-need/#.YIDgVpAzbIX) — 一篇文章用大量细节和代码示例展示了变形金刚。
*   [图示变压器](http://jalammar.github.io/illustrated-transformer/)
*   [压缩变压器与 LSTM](https://medium.com/ml2b/introduction-to-compressive-transform-53acb767361e)
*   [可视化神经机器翻译模型](https://jalammar.github.io/visualizing-neural-machine-translation-mechanics-of-seq2seq-models-with-attention/)
*   [改革者：高效的变压器](https://arxiv.org/pdf/2001.04451.pdf)
*   [图像转换器](https://arxiv.org/pdf/1802.05751.pdf)
*   [Transformer-XL：专注语言模型](https://arxiv.org/pdf/1901.02860.pdf)
*   [用于长程序列建模的压缩变压器](https://arxiv.org/abs/1911.05507)
*   [Transformer-XL 由 Rani Horev 解释](https://towardsdatascience.com/transformer-xl-explained-combining-transformers-and-rnns-into-a-state-of-the-art-language-model-c0cfe9e5a924)

*原载于 2021 年 5 月 7 日* [*https://Neptune.ai*](https://neptune.ai/blog/comprehensive-guide-to-transformers)*。*

[加入我的介绍链接媒体 - 艾哈迈德哈希什](https://medium.com/@ahmhashesh/membership)

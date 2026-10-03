
# GPU 成本与性能对比

| 成本（每小时美元） | $1.89 | $3.09 | $2.30 |
| --- | --- | --- | --- |
| StyleGAN_XL（最大批量） | Thirty-two | Thirty-two | Sixteen |
| StyleGAN_XL（用于批处理项） | 0.0590625 | 0.0965625 | 0.14375 |
| 效率网（最大批量） | Two hundred and fifty-six | One hundred and twenty-eight | One hundred and twenty-eight |
| 效率净值（每批项目美元） | 0.0073828125 | 0.024140625 | 0.01796875 |

48 GB 的 GPU 内存和 10,752 个 CUDA 内核使 A6000 成为处理大量输入和批量数据的最强大的 GPU。这也表明 A6000 GPU 是执行并行处理的最佳 GPU。此外，A6000 在每批次项目的加工成本方面比其竞争对手更具成本效益，这在一定程度上归功于其处理大批量的能力。

A6000 每小时 1.89 美元，比 A100 每小时便宜 1.20 美分。在考虑成本时，A6000 的成本约为 A100 的 2/3，应始终将其视为 A100 的替代产品。其原因反映在完成时间基准时间中。YOLOR 任务和 EfficientNet 任务在 A6000 上运行的时间分别是 A100 的 111.73% 和 118.75%，而 StyleGAN XL 训练在 A6000 上实际上更快。因此，很容易看出，运行一个训练时间大约是训练时间的 115% 而成本是 61.16% 的模型是一个很好的权衡。

因此，我们可以从这一证据中推断出，A6000 是比稍快的 A100 更具成本效益的替代产品。我们建议用户在处理特别复杂的任务、大批量时使用 A6000，尤其是在对模型进行长时间训练时。特别是对于输入量特别大的任务，A6000 可能比 A100 更好。

## 总结想法

在这篇博客文章中，我们研究了安培 RTX GPU 架构，然后将其中三个 GPU A4000、A5000 和 A6000 与其他具有类似 GPU 内存值的 Paperspace GPUs 进行了比较。我们看到了安培 RTX 架构相对于上一代微架构的改进，然后将它们的规格和基准测试结果与其他上一代 GPU 进行了比较，以了解它们在实际任务中的表现。

我们发现，对于寻求每小时成本低于 1 美元的机器的用户来说，A4000 是 Paperspace 上的最佳 GPU。性能仍然非常出色，而成本只是具有类似规格的 V100 16 GB 的一小部分。接下来，我们确定 A5000 是一款出色的普通 GPU。当速度和成本必须同等考虑时，A5000 是最佳的首选。最后，显示了 A6000 可能是 Paperspace 上最强大的 GPU，其成本不到 A100 的 2/3。我们建议在梯度上处理特别复杂或冗长的任务时使用 A6000，如训练像 [YOLOR 这样的对象检测模型](https://blog.paperspace.com/yolor/)。

有关 Paperspace 机器的更多信息，请访问[我们的文档](https://docs.paperspace.com/gradient/machines/)。

有关 Nvidia Ampere 和 Ampere RTX GPU 的更多信息，请访问以下链接：

- [https://www.nvidia.com/en-us/design-visualization/ampere-architecture/](https://www.nvidia.com/en-us/design-visualization/ampere-architecture/)
- [https://www.nvidia.com/content/PDF/nvidia-ampere-ga-102-gpu-architecture-whitepaper-v2.pdf](https://www.nvidia.com/content/PDF/nvidia-ampere-ga-102-gpu-architecture-whitepaper-v2.pdf)
- [https://www.nvidia.com/en-us/data-center/a100/](https://www.nvidia.com/en-us/data-center/a100/)
- [https://www.nvidia.com/content/dam/en-zz/Solutions/design-visualization/quadro-product-literature/proviz-print-nvidia-rtx-a6000-datasheet-us-nvidia-1454980-r9-web%20(1).pdf](https://www.nvidia.com/content/dam/en-zz/Solutions/design-visualization/quadro-product-literature/proviz-print-nvidia-rtx-a6000-datasheet-us-nvidia-1454980-r9-web%20(1).pdf)
- [https://www.nvidia.com/content/dam/en-zz/Solutions/gtcs21/rtx-a5000/nvidia-rtx-a5000-datasheet.pdf](https://www.nvidia.com/content/dam/en-zz/Solutions/gtcs21/rtx-a5000/nvidia-rtx-a5000-datasheet.pdf)
- [https://www.nvidia.com/content/dam/en-zz/Solutions/gtcs21/rtx-a4000/nvidia-rtx-a4000-datasheet.pdf](https://www.nvidia.com/content/dam/en-zz/Solutions/gtcs21/rtx-a4000/nvidia-rtx-a4000-datasheet.pdf)

感谢阅读！

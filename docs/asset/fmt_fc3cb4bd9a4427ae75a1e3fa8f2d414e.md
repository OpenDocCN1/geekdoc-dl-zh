
对于文本识别模型，广泛使用的度量是`CER`（字符错误率）。对于该测量，将每个预测特征与地面真实值进行比较，以告知模型性能，`CER`越低，模型性能越好。您需要您的模型有少于10%的`CER`，以便用手动过程替换它。想了解更多`CER`以及如何计算，可以查看下面的[链接](https://web.archive.org/web/20230311220621/https://towardsdatascience.com/evaluating-ocr-output-quality-with-character-error-rate-cer-and-word-error-rate-wer-853175297510)。

### 部署和监控

#### 问题

一旦你有了足够精确的最终模型，你就必须把它们部署到某个地方，让目标受众能够接触到它们。无论在哪里部署，这都是您可能会面临一些问题的主要步骤之一。我在部署这些模型时面临的三个重要挑战是：

1. 我使用了[PyTorch](https://web.archive.org/web/20230311220621/https://pytorch.org/)库来实现对象检测模型，如果你在训练的时候没有把它训练成多线程，这个库不允许你在推断的时候使用多线程。
2. 模型大小可能太大，因为它是基于`DL`的模型，并且在推断时可能需要更长的时间来加载。
3. 部署模型是不够的，您需要对它进行几个月的监控，以了解它是否如预期的那样执行，或者它是否有进一步改进的空间。

#### 解决办法

因此，为了解决第一个问题，我建议您必须意识到，您必须使用`Pytorch`和多线程来训练模型，以便您可以在推理时使用它，或者另一个解决方案是切换到另一个框架，即寻找您想要的`torch`模型的[TensorFlow](https://web.archive.org/web/20230311220621/https://www.tensorflow.org/)替代方案，因为它已经支持多线程，并且非常容易使用。

对于第二点，如果您有一个非常大的模型，需要花费大量时间来加载进行推理，您可以将您的模型转换为[ONNX](https://web.archive.org/web/20230311220621/https://onnx.ai/)模型，它可以通过⅓减少模型的大小，但对您的准确性有轻微的影响。

模型监控可以手动完成，但需要一些工程资源来查找`OCR`模型失败的情况。相反，你可以使用不同的自动监控解决方案，如[Neptune](/web/20230311220621/https://neptune.ai/)、[Arize](https://web.archive.org/web/20230311220621/https://arize.com/)、[WhyLabs](https://web.archive.org/web/20230311220621/https://whylabs.ai/)等。

![Tracking KPIs with Neptune](img/40fb21d805d094f7eb14fda81523019e.png)

*Tracking KPIs with Neptune | [Source](https://web.archive.org/web/20230311220621/https://docs.neptune.ai/you-should-know/what-can-you-log-and-display)*

你可以在这篇文章中了解更多：[做 ML 模型监控的最佳工具](/web/20230311220621/https://neptune.ai/blog/ml-model-monitoring-best-tools)。

## 结论

读完这篇文章后，您现在知道什么是基于深度学习的`OCR`，它的各种用例，并最终看到了一些基于我在处理`OCR`用例时看到的场景的经验教训。`OCR`技术现在正在取代手工数据输入和文档处理工作，这可能是一个实践它的好时机，这样你就不会感到被排除在数字图书馆的世界之外。当处理这些类型的用例时，你必须记住你不可能一次就有一个好的模型。你需要尝试不同的事情，从你要做的每一步中学习。

从头开始创建解决方案可能不是一个好的解决方案，因为在处理不同的用例时，您不会有大量的数据，所以尝试迁移学习和微调不同的数据模型可以帮助您实现良好的准确性。这篇文章的目的是告诉您我在处理`OCR`用例时遇到的不同问题，这样您就不必在工作中面对它们。尽管如此，随着技术和库的变化，可能会出现一些新的问题，但是您必须寻找不同的解决方案来完成工作。

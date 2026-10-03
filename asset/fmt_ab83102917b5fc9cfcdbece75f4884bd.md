
# TensorFlow 的 GIoULoss 损失度量

[TensorFlow 的 GIoULoss 损失度量](https://www.tensorflow.org/addons/api_docs/python/tfa/losses/GIoULoss)，最早由 Rezatofighi 等人在 [*《并集上的广义交集：包围盒回归的一个度量和一个损失》*](https://giou.stanford.edu/GIoU.pdf) 中引入，就像你训练一个神经网络使均方误差、交叉熵等最小化一样。这种方法充当插入替换损失函数，潜在地导致更高的对象检测精度。

- IoU 的 PyTorch 实现（我没有测试或使用过），但似乎对 PyTorch 社区有所帮助。
- 我们有一个很棒的使用 COCO 评估器的[平均精度（mAP）](https://pyimg.co/nwoka)教程，将带您了解如何使用交集/并集来评估 YOLO 性能。了解平均精度（mAP）的理论概念，并使用黄金标准 COCO 评估器评估 YOLOv4 检测器。

当然，您可以随时将我的 IoU Python/NumPy 实现转换成您自己的库、语言等。

黑客快乐！

---

## 总结

在这篇博文中，我讨论了用于评估对象检测器的 Union 上的*交集度量。该指标可用于评估*任何*物体检测器，前提是（1）模型为图像中的物体生成预测的 *(x，y)* 坐标【即边界框】，以及（2）您拥有数据集的真实边界框。

通常，您会看到该指标用于评估 HOG + 线性 SVM 和基于 CNN 的物体检测器。

要了解更多关于训练你自己的自定义对象检测器的信息，请参考这篇关于 [HOG + 线性 SVM 框架](https://pyimagesearch.com/2014/11/10/histogram-oriented-gradients-object-detection/)的博客文章，以及 [***PyImageSearch 大师课程***](https://pyimagesearch.com/pyimagesearch-gurus/)，在那里我演示了如何从头开始实现自定义对象检测器。如果你想深入研究，可以考虑通过我们的免费课程[学习计算机视觉](https://pyimagesearch.com/)。

***最后，在你离开之前，请务必在下面的表格中输入你的电子邮件地址，以便在将来发布 PyImageSearch 博客文章时得到通知——你不会想错过它们的！***

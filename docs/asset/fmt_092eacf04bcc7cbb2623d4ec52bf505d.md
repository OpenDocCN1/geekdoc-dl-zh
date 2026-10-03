
# 模型性能对比

## 图像分类结果

| 模型 | Top-1 准确率 | Top-5 准确率 | 参数（百万） | FLOPs（十亿） |
| --- | --- | --- | --- | --- |
| Vanilla ResNet18（加宽=2.0） | 45.62 | 6.696 | 25.63 | 8.2 |
| WideResNet18（加宽=2.0）+ SE | 45.97 | 6.696 | 24.93 | 7.65 |
| WideResNet18（加宽=2.0）+ CBAM | 45.97 | 6.697 | **24.84** | **7.63** |

| 模型 | Top-1 准确率 | Top-5 准确率 | 参数（百万） | FLOPs（十亿） |
| --- | --- | --- | --- | --- |
| Vanilla ResNeXt50（32x4d） | 25.03 | 3.768 | 22.85 | 6.48 |
| ResNeXt50（32x4d）+ SE | 27.56 | 3.771 | 21.91 | 6.04 |
| ResNeXt50（32x4d）+ CBAM | 27.56 | 3.774 | **21.92** | **5.91** |

| 模型 | Top-1 准确率 | Top-5 准确率 | 参数（百万） | FLOPs（十亿） |
| --- | --- | --- | --- | --- |
| Vanilla MobileNet | 4.23 | 0.569 | 31.39 | 11.51 |
| MobileNet + SE | 5.07 | 0.57 | 29.97 | 10.63 |
| MobileNet + CBAM | 5.07 | 0.576 | **29.01** | **9.99** |

## 目标检测结果

### MS-COCO

| 骨干网络 | 检测器 | mAP@0.5 | mAP@0.75 | mAP@[0.5, 0.95] |
| --- | --- | --- | --- | --- |
| Vanilla ResNet101 | Faster RCNN | 48.4 | 30.7 | 29.1 |
| ResNet101 + CBAM | Faster RCNN | **50.5** | **32.6** | **30.8** |

### PASCAL VOC

| 骨干网络 | 检测器 | mAP@0.5 | 参数（百万） |
| --- | --- | --- | --- |
| VGG16 | SSD | 77.8 | 26.5 |
| VGG16 | StairNet | 78.9 | 32 |
| VGG16 | StairNet + SE | 79.1 | 32.1 |
| VGG16 | StairNet + CBAM | **79.3** | **32.1** |

如上所述，在复杂网络的挑战性数据集上，如 ImageNet 和 MS-COCO，CBAM 明显优于 Vanilla 模型及其后续的 Squeeze-and-Excitation 版本。

## Grad-CAM 可视化分析

作者甚至更进一步，通过在 ImageNet 的一些样本图像上可视化 Grad-CAM 结果，并将它们与 Squeeze-and-Excitation 模型和基线 Vanilla 模型的结果进行比较，来提供对 CBAM 在模型性能中的影响的额外见解。梯度加权类激活图（Grad-CAM）基本上采用来自最终卷积层的梯度来提供图像内重要区域的粗略定位，这使得模型为该特定目标标签提供预测。例如，对于狗的图像，Grad-CAM 应该基本上突出显示图像中具有狗的区域，因为图像的该部分对于模型将其分类（即识别）为狗是重要的（或驱动原因）。

CBAM 论文提供的一些结果如下：

![GradCAM results for CBAM](img/3e0d5af43ee235d4dc37e833a0457ff4.png)

底部的 *P* 值显示了类别置信度得分，如图所示，CBAM 给出的 Grad-CAM 结果比其 SE 对手和 Vanilla 同类产品好得多。为了锦上添花，作者进行了一项调查，向用户展示了混洗图像样本的 Vanilla、SE 和 CBAM 模型的 Grad-CAM 结果以及它们的真实标签，并要求用户投票选择哪个 Grad-CAM 输出突出显示了描述该标签的更好的上下文区域。根据调查，CBAM 以明显优势赢得了投票。

感谢您的阅读。

## 参考资料

* [关注深度学习，Alex Smola 和 Aston Zhang，亚马逊网络服务（AWS），2019](https://icml.cc/media/Slides/icml/2019/halla(10-09-15)-10-15-45-4343-a_tutorial_on.pdf)
* [注意力是你所需要的，谷歌大脑，NIPS 2017](https://papers.nips.cc/paper/7181-attention-is-all-you-need.pdf)
* [自我关注生成对抗网络](https://arxiv.org/abs/1805.08318)
* [计算机视觉中的自我注意](https://towardsdatascience.com/self-attention-in-computer-vision-2782727021f6)
* [注意？立正！](https://lilianweng.github.io/lil-log/2018/06/24/attention-attention.html)
* [CBAM：卷积块注意模块，ECCV 2018](http://openaccess.thecvf.com/content_ECCV_2018/papers/Sanghyun_Woo_Convolutional_Block_Attention_ECCV_2018_paper.pdf)
* [SCA-CNN：图像字幕卷积网络中的空间和信道注意力](https://arxiv.org/pdf/1611.05594.pdf)
* [挤压和激励网络，CVPR/TPAMI 2018](https://arxiv.org/pdf/1709.01507.pdf)

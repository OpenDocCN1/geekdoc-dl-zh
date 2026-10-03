

# 综述：DUNet——用于视网膜血管分割的可变形 U 网（生物医学图像分割）

> 原文：<https://pub.towardsai.net/review-dunet-deformable-u-net-for-retinal-vessels-segmentation-biomedical-image-segmentation-fc0c2f72bb19?source=collection_archive---------0----------------------->

## DUNet | 对 AI 的技术回顾

## U-Net + DCN，胜过 U-Net & DCN

在这个故事中，**DUNet**，由天津大学、林雪平大学和。

可变形 U 形网：

*   利用视网膜血管的**局部特征**的 U 形架构，用上采样算子提取**上下文信息**。
*   将低层特征地图与高层特征地图相结合，实现**精确定位**。
*   使用可变形卷积网络（DCN）根据血管的尺度和形状通过**自适应地调整感受野**来捕捉各种形状和尺度的视网膜血管。

有了 DUNet，就有可能对疾病进行早期诊断。发表于 **2019 JKNOSYS**（当前影响因子：5.101）。（Sik-Ho Tsang @中）

## 概述

1.  DUNet 架构
2.  实验结果

## 1. DUNet 架构

![](img/54fb3eb425e1567ba3b2938d46ac0dd4.png)

**DUNet 架构**

*   DUNet 网络架构如上图所示。
*   该架构由 U-Net 框架中的**卷积编码器（左侧）**和**解码器（右侧）**组成。
*   在每个编码和解码阶段，**可变形卷积块**用于**通过学习局部、密集和自适应感受野**对各种形状和尺度的视网膜血管建模。

![](img/3eee3928b4e227bfee28974413c73e89.png)

**可变形卷积网络**

*   每个可变形卷积块由卷积偏移层、卷积层、批量归一化层和激活层组成，卷积偏移层是可变形卷积的核心概念。

![](img/e2652481089b6add86a0a033d222c668.png)

*   没有 DCN，对于正常卷积中的每个网格点（绿色），感受野是固定的：

![](img/7012b065285e5a4ce4ca99c4536eafa6.png)

*   用 DCN，对于正常卷积中的每个格点（蓝色），δ*mi*（δ*Xi*和δ*易*）被学习到具有自适应感受野：

![](img/594dfb3a50aa010b0dd2ebd389ea9f19.png)

*   （如果有兴趣，请阅读我对 DCN 的评论。）
*   在 DUNet 的底部，我们使用正常的卷积层而不是可变形块，因为大量的参数将被引入而没有实质的性能改进。

## 2. 实验结果

![](img/e3d69394feddbf8718a5d473b98133c5.png)

*   在上述 3 个数据集上，DUNet 的表现优于 DCN 和 U-Net。

![](img/a3e365608557bb41eed3d04c447d0605.png)

*   DUNet 只需要 0.88M 个参数，比 U-Net 少。

![](img/117018a47fe29328c76b73fe439ab18c.png)

*   与其他方法相比，DUNet 获得了最好的或相当的性能。

![](img/0619ae39ca357c4198f91125bc451efa.png)

**第一列：眼底图像。第二栏：地面真相。第三列：DUNet 生成的分割结果。**

*   高分辨率 HRF 数据集也如上所述进行测试。
*   DUNet 可能无法分割一些粗血管（黄色圆圈），这些结果可能与用于训练的低分辨率补片有关。
*   相反，DUNet 成功地分割了微血管（蓝色圆圈）。

通过结合 DCN 和 T2 的 U-Net，组成了 DUNet。（文中显示了很多结果。请放心自己看。谢谢：）

## 参考

【2019 JKNOSYS】【DUNet】

[DUNet：用于视网膜血管分割的可变形网络](https://www.sciencedirect.com/science/article/pii/S0950705119301984#aep-article-footnote-id1)

## 我以前的评论

**物体检测** [OverFeat] [R-CNN] [Fast R-CNN] [Faster R-CNN] [MR-CNN & S-CNN] [DeepID-Net] [CRAFT] [R-FCN] [ION] [G-RMI] [TDM] [SSD] [DSSD] [YOLO v1] [YOLO v2/YOLO 9000] [YOLO v3] [FPN] [RetinaNet] [DCN]




他们都不在这些事上，我们还不在这件事上有什么情况呢？我们都不在这些情况下，我们还没有什么情况，我们还没有什么情况，我们还没有什么好的情感，我们还没有什么好的情感。

他们都不是真实的，我们都不知道，我们还是不知道，我们还是不知道，我们还是不知道，我们还不知道，我们还是不知道。

**实例分割** [SDS](https://medium.com/datadriveninvestor/review-sds-simultaneous-detection-and-segmentation-instance-segmentation-80b2a8ce842b?source=post_page---------------------------) [超列](https://towardsdatascience.com/review-hypercolumn-instance-segmentation-367180495979?source=post_page---------------------------) [深度掩码](https://towardsdatascience.com/review-deepmask-instance-segmentation-30327a072339?source=post_page---------------------------) [清晰度掩码](https://towardsdatascience.com/review-sharpmask-instance-segmentation-6509f7401a61?source=post_page---------------------------) [多路径网络](https://towardsdatascience.com/review-multipath-mpn-1st-runner-up-in-2015-coco-detection-segmentation-object-detection-ea9741e7c413?source=post_page---------------------------) [MNC](https://towardsdatascience.com/review-mnc-multi-task-network-cascade-winner-in-2015-coco-segmentation-instance-segmentation-42a9334e6a34?source=post_page---------------------------) [实例中心](https://towardsdatascience.com/review-instancefcn-instance-sensitive-score-maps-instance-segmentation-dbfe67d4ee92?source=post_page---------------------------) [FCIS](https://towardsdatascience.com/review-fcis-winner-in-2016-coco-segmentation-instance-segmentation-ee2d61f465e2?source=post_page---------------------------)

我们都不知道，我们还是不知道，我们还是不知道，我们还是不知道，我们还是不知道，我们还是不知道，我们还是不知道，我们还是不知道。

[汤普森 NIPS'14](https://towardsdatascience.com/review-tompson-nips14-joint-training-of-cnn-and-graphical-model-human-pose-estimation-95016bc510c?source=post_page---------------------------) 汤普森 CVPR'15 汤普森 CVPR'15 汤普森 CVPR'15 [CPM](https://medium.com/@sh.tsang/review-cpm-convolutional-pose-machines-human-pose-estimation-224cfeb70aac?source=post_page---------------------------)

**编解码后期处理** [ARCNN](https://towardsdatascience.com/review-arcnn-deblocking-denoising-a098deeb792) [林 DCC'16](https://medium.com/@sh.tsang/review-cnn-for-h-264-hevc-compressed-image-deblocking-codec-post-processing-361a84e65b94) [IFCNN](https://medium.com/@sh.tsang/review-ifcnn-in-loop-filtering-using-convolutional-neural-network-codec-post-processing-1b89c8ddf417) [李 ICME ' 17](https://medium.com/@sh.tsang/review-cnn-for-compressed-image-deblocking-deblocking-44508bf99bdc) [VR CNN](https://medium.com/@sh.tsang/review-vrcnn-variable-filter-size-residue-learning-cnn-codec-post-processing-4a8a337ea73c) [DCAD](https://medium.com/@sh.tsang/review-dcad-deep-cnn-based-auto-decoder-codec-post-processing-e05a8f15f0c6) [DS-CNN](https://medium.com/@sh.tsang/review-ds-cnn-decode-side-scalable-cnn-codec-post-processing-4bd85a4cfcfd)

**生成对抗网络** [甘](https://medium.com/@sh.tsang/review-gan-generative-adversarial-nets-gan-e12793e1fb75)

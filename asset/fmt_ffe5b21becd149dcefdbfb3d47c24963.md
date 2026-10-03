
一般来说，当使用 OpenCV 的`dnn`模块时，你可以遵循相同的方法——如果你有一个与 OpenCV 和`dnn`兼容的模型，那么它很可能可以简单地通过将 CUDA 设置为后端和目标来用于 GPU 推理。

您真正需要做的是用您用来从磁盘加载网络的任何方法替换掉`cv2.dnn.readNetFromCaffe`函数，包括：

*   `cv2.dnn.readNet`
*   `cv2.dnn.readNetFromDarknet`
*   `cv2.dnn.readNetFromModelOptimizer`
*   `cv2.dnn.readNetFromONNX`
*   `cv2.dnn.readNetFromTensorflow`
*   `cv2.dnn.readNetFromTorch`
*   `cv2.dnn.readTensorFromONNX`

你需要参考你的模型被训练的确切框架来确认它是否与 OpenCV 的`dnn`库兼容——我希望将来也能涵盖这样的教程。

### 下一步是什么？我推荐 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/?utm_source=blogPost&utm_medium=bottomBanner&utm_campaign=What%27s%20next%3F%20I%20recommend)。

![](img/b8569e853fb16d171cb25dac571beae0.png)

**Course information:**

60+ total classes • 64+ hours of on-demand code walkthrough videos • Last updated: Dec 2022

★★★★★ 4.84 (128 Ratings) • 15,800+ Students Enrolled

我坚信，如果你有合适的老师，你可以掌握计算机视觉和深度学习的 T2。

你认为学习计算机视觉和深度学习一定会很费时间、让人不知所措、很复杂吗？还是必须涉及复杂的数学和方程？还是需要计算机科学的学位？

那不是的情况。

要掌握计算机视觉和深度学习，你只需要有人用简单、直观的术语向你解释事情。这正是我所做的。我的使命是改变教育和复杂的人工智能主题的教学方式。

如果你认真学习计算机视觉，你的下一站应该是 PyImageSearch 大学，这是当今最全面的计算机视觉、深度学习和 OpenCV 在线课程。在这里，你将学习如何成功地和自信地将计算机视觉应用到你的工作、研究和项目中。和我一起掌握计算机视觉。

**在 PyImageSearch 大学你会发现:**

*   &check; **60 多门课程**关于基本的计算机视觉、深度学习和 OpenCV 主题
*   &check; **60+结业证书**
*   &check; **64+小时**的点播视频
*   &check; **全新课程定期发布**，确保您能跟上最新技术
*   &check; **Google Colab 中预先配置的 Jupyter 笔记本**
*   &check; 在您的 web 浏览器中运行所有代码示例——适用于 Windows、macOS 和 Linux(不需要开发环境配置！)
*   &check; 访问 PyImageSearch 上*所有* 500+教程的**集中代码仓库**
*   &check; **轻松一键下载**代码、数据集、预训练模型等。
*   &check; **在手机、笔记本、台式机等设备上访问**。

[点击这里加入 PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/?utm_source=blogPost&utm_medium=bottomBanner&utm_campaign=What%27s%20next%3F%20I%20recommend)

## 摘要

在本教程中，您学习了如何应用 OpenCV 的“深度神经网络”(`dnn`)模块进行 GPU 优化推理。

直到 OpenCV 4.2 发布之前，OpenCV 的`dnn`模块具有极其有限的计算能力——大多数读者只能在他们的 CPU 上运行推理，这当然不太理想。

然而，由于 dlib 的 Davis King、Yashas Samaga(他实现了 OpenCV 的“dnn”NVIDIA GPU 支持)和 Google Summer of Code 2019 计划， [OpenCV 现在可以享受 NVIDIA GPU 和 CUDA 支持](https://github.com/opencv/opencv/pull/14827)，使比以往任何时候都更容易将最先进的网络应用到您自己的项目中。

**要下载这篇文章的源代码，包括预先训练的 SSD、YOLO 和 Mask R-CNN 模型，只需在下面的表格中输入您的电子邮件地址！**

![](img/33fc2eb6666ea8570187af03f2b0c3d4.png)

#### 下载源代码和 17 页的免费资源指南

在下面输入您的电子邮件地址，获得代码的 .zip 文件和一份关于计算机视觉、OpenCV 和深度学习的 17 页免费资源指南。在里面你会找到我亲手挑选的教程、书籍、课程和图书馆，帮助你掌握 CV 和 DL！

Download the code!Website

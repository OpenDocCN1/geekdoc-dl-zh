
第三步是使用`dlib` Python 库初始化用于检测图像中人脸和面部关键点的模型。`dlib`库中的函数`get_frontal_face_detector()`初始化一个预训练模型，用于检测图像中的人脸正面。

![](img/Figure10.7.jpg)

**图 10.7：** 显示人脸检测和面部关键点检测函数的代码片段

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

4. 用于对第 3 步中检测到的人脸执行随机遮挡/丢弃操作的函数。这是通过函数`blackout_convex_hull()`完成的。

![](img/Figure10.8.jpg)

**图 10.8：** 显示对检测到的人脸随机区域进行遮挡的函数的代码片段

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

上述代码从图像中检测人脸和面部关键点，将关键点转换为 NumPy 数组，并使用关键点的子集来定义人脸的轮廓，包括下颌线、眉毛和鼻梁。然后，它使用`skimage.draw.polygon`函数基于凸包轮廓创建一个二进制掩码。表示人脸区域的多边形内的像素被设置为 1，其余设置为 0。然后，它随机遮挡图像的上/下或左/右部分。因此，该函数检测人脸，基于人脸图像的凸包创建掩码，并随机遮挡图像中人脸区域的上/下或左/右半部分。

图 10.9 展示了在视频帧中裁剪的人脸区域上应用丢弃增强的效果：

![](img/Figure10.9.jpg)

**图 10.9：** 在 Selim 的解决方案中应用于裁剪人脸区域的丢弃增强

**图片来源：** [`github.com/selimsef/dfdc_deepfake_challenge`](https://github.com/selimsef/dfdc_deepfake_challenge)

5. 定义用于计算两点之间欧几里得距离以及从图像中移除特定面部特征（眼睛、鼻子和嘴巴）和关键点的函数。函数`remove_eyes()`、`remove_nose()`、`remove_mouth()`和`remove_landmark()`根据检测到的关键点移除特定的面部特征（眼睛、鼻子、嘴巴、关键点）。

![](img/Figure10.10.jpg)

**图 10.10：** 显示基于检测到的关键点移除面部特征的函数的代码片段

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

函数`remove_eyes()`创建输入图像的副本，并提取表示眼睛外眼角的前两个关键点的坐标。然后，它创建一个与图像大小相同的、填充为零的掩码。该掩码用于遮挡区域。它在掩码上绘制两个眼角点之间的线，作为眼睛区域的初始基础。

然后，该函数计算两个眼角点之间的距离，并使用此距离的四分之一作为膨胀因子，以确定眼睛周围需要遮挡的区域大小。然后，它使用二进制膨胀操作膨胀掩码上的线以扩展眼睛区域，并在膨胀掩码非零的位置将原始图像中的像素值设置为零，以遮挡眼睛区域。最后，它返回眼睛被遮挡的修改后的图像。

其他函数类似地遮挡其他面部特征。

6. 移除关键点的函数。

该函数根据提供的面部关键点，随机移除图像中的特征，如眼睛、嘴巴和鼻子。

![](img/Figure10.11.jpg)

**图 10.11：** 显示调用预定义函数移除特定面部特征的函数的代码片段

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

7. 定义更改图像周围填充的函数。

![](img/Figure10.12.jpg)

**图 10.12：** 显示更改图像周围填充的函数的代码片段

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

8. 定义遮挡图像随机部分的函数。

![](img/Figure10.13.jpg)

**图 10.13：** 显示根据给定掩码和标签遮挡图像部分的函数的代码片段

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

函数`blackout_random()`在尝试根据提供的掩码和标签保留一些信息的同时，向图像引入随机遮挡。

9. 定义将变形和模糊处理后的人脸区域混合回原始图像的函数。

![](img/Figure10.14.jpg)

**图 10.14：** 显示将变换后的图像与原始图像混合的函数的代码片段

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

该函数通过获取检测到的人脸，对其进行轻微变形，将其混合回原始图像，并引入一些模糊和压缩效果，来执行额外的数据增强。这有助于深度学习模型在各种失真和变换下识别人脸。

### 10. 定义`DeepFakeClassifierDataset`类以加载和预处理数据

定义`DeepFakeClassifierDataset`类以加载和预处理数据，用于训练深度伪造分类器模型。这个自定义数据集类加载视频数据，执行各种预处理步骤（包括数据增强），并返回一个包含处理后的图像、标签和附加信息的字典，用于训练深度学习模型。该类有一个`_oversample()`方法，以及其他方法，用于对 pandas dataframe 进行过采样，以平衡真实和伪造视频类别的样本数量。

![](img/Figure10.15.jpg)

**图 10.15：** 代码片段展示了`DeepFakeClassifierDataset`类的功能，该类通过过采样来平衡伪造和真实视频的数量

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

### 11. 深度伪造分类器的训练配置

![](img/Figure10.16.jpg)

**图 10.16：** 代码片段展示了基于深度神经网络的深度伪造分类器的训练配置

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/tools/config.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/tools/config.py)

### 12. 基于 EfficientNet 的编码器实现

实现基于 EfficientNet 的编码器，用于从人脸中提取特征。

![](img/Figure10.17.jpg)

**图 10.17：** 代码片段展示了 EfficientNet 编码器的参数

**代码来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py)

### 13. 包含多个组件的深度伪造分类器实现

1. 使用特定区域方法（SRM）进行噪声分析。该方法计算 SRM 核以检测输入图像中的噪声模式，并使用这些核创建一个卷积层。

2. 使用在 ImageNet 上预训练的 EfficientNet 编码器进行特征提取。

3. 实现`DeepFakeClassifierSRM`，使用 SRM 层提取噪声特征，然后是 EfficientNet 编码器骨干网络、标准平均池化、dropout 和用于分类的全连接层。

4. 实现`GlobalWeightedAvgPool2d`，使用全局加权平均池化（GWAP）进行特征聚合。

5. 除了`DeepFakeClassifierSRM`，还有两个分类器模型：`DeepFakeClassifier`和`DeepFakeClassifierGWAP`。`DeepFakeClassifier`使用标准平均池化层，而`DeepFakeClassifierGWAP`使用全局加权平均池化层。

该解决方案实现了用于创建深度伪造分类器的构建模块。构建模块包括：

*   使用 SRM 的噪声分析模块

*   不同的编码器架构

*   两种池化策略（标准平均池化和 GWAP）

*   基本的分类层

这些组件可以组合起来，创建各种深度伪造分类器模型，用于实验和评估。

![](img/Figure10.18.jpg)

**图 10.18：** 代码片段展示了`DeepFakeClassifierSRM`的实现

**来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py)

### 14. 全局加权平均池化 2D 类的实现

![](img/Figure10.19.jpg)

**图 10.19：** 代码片段展示了全局加权平均池化的实现

**来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py)

### 15. `DeepFakeClassifier`的实现

实现带有自适应平均池化 2D 和全局加权平均池化 2D 层的`DeepFakeClassifier`。

![](img/Figure10.20.jpg)

**图 10.20：** 代码片段展示了深度伪造分类器的实现

**来源：** [`github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py`](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py)

### 16. 绘制选定模型检查点的加权损失

日志文件中的`fake_loss`和`real_loss`值用于使用以下公式计算加权损失：

加权损失 = (¼ * `fake_loss` + `real_loss`) / 2

加权损失是伪造视频和真实视频组合损失的平均值。

图 10.21 显示了最低损失和相应训练轮次的图表。低于 16 个轮次的损失因噪声较大而被忽略。

![](img/Figure10.21.jpg)

**图 10.21：** 解决方案的加权损失

**图片来源：** [`github.com/selimsef/dfdc_deepfake_challenge/tree/master`](https://github.com/selimsef/dfdc_deepfake_challenge/tree/master)

该解决方案是 Meta、Microsoft 和全球学术机构主办的 DFDC 挑战赛中，在黑盒私有数据集上表现最佳的深度伪造分类器。接下来，我们将介绍深度伪造检测领域的一些开放挑战、最新进展和未来方向。

## 深度伪造检测中的开放问题

深度伪造检测是一个具有挑战性的过程，而深度伪造生成技术的不断演进使其变得更加困难（Patel 等人，2023）。该领域的开放挑战包括：

*   **泛化性**

    深度伪造检测解决方案通常在识别使用特定深度学习算法（如特定的 GAN 变体）生成的深度伪造方面表现良好，但无法识别使用更先进版本算法生成的伪造内容。这使得快速发展的深度伪造生成技术难以跟上。

    深度伪造检测方法泛化性的另一个方面是使其在与模型训练数据不同的数据集上表现良好。除非检测模型能够在真实数据中工作，否则其有用性仍然有限。

    全球研究人员和科学家正在致力于构建能够识别无论使用何种技术和工具生成的深度伪造的检测系统（Han 等人，2024）。

*   **鲁棒性和可靠性**

    对抗性攻击可能会欺骗深度伪造检测系统，使其错误地将伪造内容分类为真实内容。增强检测系统对对抗性攻击的鲁棒性并使其决策更加可靠是一项持续的努力（Zhou 等人，2022）。

*   **实时检测**

    深度伪造的实时检测对于视频会议、直播、基于视频或语音的身份验证等应用非常重要。这些系统需要在实时环境中准确快速地响应。然而，由于深度伪造的多样性（基于所使用的生成技术）以及媒体在网络传输过程中应用的压缩，这变得非常困难。这个实时检测任务在计算上是密集的，在技术上是具有挑战性的。

*   **可解释性**

    通常，深度伪造检测系统将媒体分类为真实或伪造，而不向人类用户提供用于得出决策的解释或推理。这种可解释性的缺乏使得人类用户难以根据检测算法的决策来证明所采取行动的合理性。

    提升检测模型的可解释性与可理解性，以理解模型如何判断媒体内容的真伪，是一项持续进行的研究工作（Mathews, Trivedi, House, Povolny, & Fralick, 2022）。

*   **多模态深度伪造检测**

    研究人员正在开发能够识别包含多种模态的深度伪造内容的模型，这些模态可能被独立篡改，或其中任意一个被篡改（Zhou, Yang, Ying, Qian, & Zhang, 2023）。

*   **隐私保护的深度伪造检测**

    深度伪造检测模型通常使用真实人物的真实和伪造媒体（图像、视频、音频）进行训练。所有这些媒体都包含了主体的个人身份和信息。

    如果这些信息在未经同意的情况下泄露或被滥用，可能导致严重的隐私侵犯、安全漏洞、声誉损失、社会不公以及对媒体中所涉主体的创伤。因此，研究隐私保护的深度伪造检测方法至关重要（Chen, Liu, Xia, & Zhao, 2023）。

## 深度伪造检测的最新进展

深度伪造检测领域的最新进展包括：

*   开发全面的基准测试和多样化的数据集。构建包含使用多种深度伪造生成技术生成的样本的多样化和大型数据集，有助于在现实且多样化的深度伪造内容上测试深度伪造检测技术。

    例如，在（Yan, et al., 2024）中，研究人员构建了`DF40`基准数据集，该数据集包含使用 40 种深度伪造生成方法生成的深度伪造样本（视频和图像）。他们使用多种评估协议和深度伪造检测方法对该数据集进行了全面评估，包括在相同数据域下评估不同的伪造方法，以及在相同伪造方法下评估不同的数据域。

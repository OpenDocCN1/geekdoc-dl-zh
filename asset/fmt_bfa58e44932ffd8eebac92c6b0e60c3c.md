
这些模型是二元分类器，使用机器学习技术学习真实媒体和深度伪造媒体中的区分模式（特征），然后利用学到的模式进行区分。这些模型在包含真实媒体和深度伪造媒体的大规模数据集上进行训练。此类数据集被称为深度伪造数据集。除了训练数据集外，我们还需要基准数据集来验证检测模型。

使用深度学习技术构建的深度伪造检测模型在该任务上已显示出有希望的结果，它们能从训练数据中自动提取相关特征，而传统的机器学习模型则需要手工设计特征。

深度伪造检测模型对于保护我们免受普遍存在的深度伪造技术和操纵内容造成的伤害至关重要。早期检测深度伪造媒体可以防止其广泛传播，从而避免其造成广泛的错误信息或损害。检测模型将深度伪造色情内容标记为虚假，可以保护视频中出现人物的社会声誉。同样，一个能够正确识别冒充行为的强大检测模型可以防止网络安全漏洞和金融犯罪。此类模型还可以恢复对原始新闻和新闻业的信任。深度伪造检测模型的创建和使用也将阻止深度伪造技术的恶意使用。

深度伪造检测模型作为机器学习模型，需要在包含真实数据点和深度伪造数据点的数据集上进行训练。例如，检测深度伪造视频的模型需要在真实视频和深度伪造视频上进行训练，以学习每一类的统计细微差别。

深度伪造技术不断发展，创造出越来越逼真和令人信服的深度伪造媒体，相应的检测技术需要跟上这一发展才能保持有效。一种方法是将最新的深度伪造数据集纳入训练数据。

除了训练数据集需要是最新的，数据集还需要具有多样性。也就是说，检测模型必须在各种各样的深度伪造样本上进行训练，这些样本应代表不同的种族、地理位置、光照条件和深度伪造生成技术。

现有的数据集可以通过数据增强来增加其规模或多样性。深度伪造数据集的数据增强包括通过变换现有数据点（旋转、翻转）、添加噪声、改变光照条件等方式为数据增加变化。

深度伪造检测模型的鲁棒性取决于训练数据集的质量。训练数据越新、越全面，检测模型就越强大。

## 深度伪造检测数据集

任何媒体，包括图像、视频和音频，都可以使用深度学习技术进行伪造。接下来，我们将详细介绍一些可以从互联网下载的流行深度伪造数据集。

用于图像、视频和音频的深度伪造数据集通常包含真实媒体和深度伪造媒体，以便我们训练监督式检测模型。

现在，让我们深入了解可以在互联网上下载的流行深度伪造数据集。其中一些数据集是在无限制许可下提供的，可用于任何类型的任务，而大多数则是在非商业许可下提供的。

### FaceForensics++ 数据集

**FaceForensics++ 数据集** (Rossler A., et al., 2019)：FaceForensics++ 数据集包含 1000 个原始视频片段，其中包含来自 YouTube 等真实来源的 509,914 张图像。该数据集还包含使用人脸操纵方法从 1000 个真实视频中的图像合成的 180 万张操纵图像。此外，该数据集还包含这 180 万张人脸图像的目标真实标签。

该数据集允许我们训练一个基于监督学习的人脸图像操纵伪造检测模型。

该数据集可在此处下载：(Rossler A., et al., FaceForenscis++ GithHub, 2019)：[`github.com/ondyari/FaceForensics`](https://github.com/ondyari/FaceForensics)（最后访问于 2024 年 5 月 12 日）

### 深度伪造检测挑战数据集 (DFDC)

**深度伪造检测挑战数据集 (DFDC)：** 深度伪造检测挑战 (DFDC) 数据集 (Dolhansky, et al., 2020) 包含大量用于训练检测模型的人脸交换视频。该数据集是为名为深度伪造检测挑战的 Kaggle 竞赛而创建的。

DFDC 是最大的公开可用视频数据集，包含约 124,000 个视频片段，涉及 3,426 名付费演员。它拥有超过 470 GB 的视频片段，其中大部分是深度伪造内容。

该数据集是不平衡的，因为大多数视频是伪造的，每个真实媒体都被多次深度伪造，平均每个真实图像对应 5.19 个深度伪造。该数据集还代表了在创建伪造内容时使用的多样化深度伪造创建技术。世界各地的专家使用 DFDC 数据集来基准测试他们的深度伪造检测模型。

DFDC 数据集可以从该网站下载 (Dolhansky, et al., DFDC Download, 2020)：[`ai.meta.com/datasets/dfdc/`](https://ai.meta.com/datasets/dfdc/)（最后访问于 2024 年 5 月 12 日）。

![](img/Figure5.1.jpg)

**图 5.1：** FaceForensics++ 数据集的 GitHub 页面

**来源网址：** [`github.com/ondyari/FaceForensics`](https://github.com/ondyari/FaceForensics)。

*图 5.2* 展示了 DFDC 数据集的下载页面。该数据集由 Meta 于 2019 年与多家企业和学术合作伙伴共同创建，用于深度伪造检测挑战赛（DFDC）。

![](img/Figure5.2.jpg)

**图 5.2：** DFDC 数据集下载页面

**来源网址：** [`ai.meta.com/datasets/dfdc/`](https://ai.meta.com/datasets/dfdc/)

### Celeb-DF 数据集

**Celeb-DF 数据集** (Li, Yang, Sun, Qi, & Lyu, 2020)：该数据集有版本 1 和版本 2。Celeb-DF V1 包含从 YouTube 收集的 408 个原始视频和从原始视频创建的 795 个深度伪造视频。这些视频中的人物来自不同年龄、种族和性别的名人。

Celeb-DF V2 包含来自 YouTube 的 590 个原始视频和从原始视频创建的 5639 个深度伪造视频。该数据集包含图像中人物的面部细节和表情，可用于训练检测被篡改人脸的模型。

您可以在此处下载 Celeb-DF 数据集：**[`github.com/yuezunli/celeb-deepfakeforensics/tree/master/Celeb-DF-v1`](https://github.com/yuezunli/celeb-deepfakeforensics/tree/master/Celeb-DF-v1)**

### Vid-TIMIT 数据集

**Vid-TIMIT 数据集** (Sanderson & Lovell, Multi-Region Probabilistic Histograms for Robust and Scalable Identity Inference, 2009)：VidTIMIT 数据集包含 43 人朗读短句的视频和相应的音频记录。每人说 10 句话，并执行头部旋转序列：将头向左、向右、回到中心、向上、然后向下，最后回到中心。

每个人的视频存储为编号的 JPEG 图像序列，分辨率为 512x384 像素。音频存储为单声道、16 位、32kHz WAV 文件。VidTIMIT 数据集包含 44 个文件，总大小为 3GB。每个 zip 文件约为 71 Mb。

您可以将此数据集用于以下领域的研究：自动唇读、多视角人脸识别、多模态语音识别和人员识别。

可以在此处下载数据集：**[`conradsanderson.id.au/vidtimit/`](https://conradsanderson.id.au/vidtimit/)**

### Deepfake TIMIT 数据集

**Deepfake TIMIT 数据集** (Korshunov & Marcel, 2018)：Deepfake TIMIT 包含使用基于开源 GAN 的方法（faceswap-GAN, 2018）交换人脸的视频。

该数据集的创建者使用了 VidTIMIT 数据集中 16 对相似外貌的人的视频，并为这 32 人中的每一位生成了 620 个交换了人脸的视频。音轨未被篡改。

您可以在此处下载数据集：**[`www.idiap.ch/en/scientific-research/data/deepfaketimit`](https://www.idiap.ch/en/scientific-research/data/deepfaketimit)**（最后访问于 2024 年 5 月 13 日）。

### UADFV 数据集

**UADFV 数据集** (Yang, Li, & Lyu, 2019)：UADFV 数据集包含 49 个真实视频和相应的 48 个深度伪造视频，总共 98 个视频。每个视频长约 11.14 秒，分辨率为 294 x 500 像素。该数据集包含通过切片使用深度神经网络合成的人脸区域而创建的假人脸图像。

您可以在此处访问此数据集：**[`www.kaggle.com/datasets/ahmadawad732/uadfv-dataset-new`](https://www.kaggle.com/datasets/ahmadawad732/uadfv-dataset-new)**（最后访问于 2024 年 5 月 14 日）。

### Labeled Faces in the Wild (LFW) 数据集

**Labeled Faces in the Wild (LFW) 数据集** (Huang, Ramesh, Berg, & Learned-Miller, 2007)：Labeled Faces in the Wild 是一个面部照片数据库，旨在研究无约束人脸识别问题。

该数据集包含从网络收集的超过 13000 张人脸图像。人脸图像以其中人物的姓名进行标注。在这 13000 张人脸图像中，有 1680 人拥有多张不同的图像。该数据集可用作人脸验证任务的公共基准。

您可以在此处下载数据集：[`vis-www.cs.umass.edu/lfw/`](https://vis-www.cs.umass.edu/lfw/)（最后访问于 2024 年 5 月 14 日）。

![](img/Figure5.3.jpg)

**图 5.3：** Labeled Faces in the Wild 数据集下载页面

**来源：** [`vis-www.cs.umass.edu/lfw/`](https://vis-www.cs.umass.edu/lfw/)

### WildDeepfake 数据集

**WildDeepfake 数据集** (Zi, Chang, Chen, Ma, & Jiang, 2021)：该数据集包含从网络收集的 707 个深度伪造视频中提取的 4314 个人脸片段。

您可以在此处下载数据集：**[`github.com/deepfakeinthewild/deepfake-in-the-wild`](https://github.com/deepfakeinthewild/deepfake-in-the-wild)**（最后访问于 2024 年 5 月 14 日）。

![](img/Figure5.4.jpg)

**图 5.4：** WildDeepfake 数据集下载页面

### ChokePoint 数据集

**ChokePoint 数据集** (Wong, Chen, Mau, Sanderson, & Lovell, 2011)：该数据集包含 48 个视频片段和 64204 张人脸图像。每个视频的帧率为 30 fps，每张图像为 800x600 像素。视频中总共出现了 54 人（42 名男性和 12 名女性）。在每个视频中，画面中只有一个人。

每个视频的前 100 帧用于背景建模，没有前景对象。该数据集还包含具有连续遮挡的视频片段和一些包含拥挤场景的序列。

该数据集可用于以下任务：

*   人员重新识别
*   图像集匹配
*   人脸质量测量
*   人脸聚类
*   3D 人脸重建
*   行人/人脸跟踪
*   背景估计和减除

您可以从此处下载此数据集：[`arma.sourceforge.net/chokepoint/#overview`](https://arma.sourceforge.net/chokepoint/#overview)（最后访问于 2024 年 5 月 14 日）。

### Flickr-Faces-HQ 数据集 (FFHQ)

**Flickr-Faces-HQ 数据集 (FFHQ)** (Karras, Laine, & Aila, 2019)：FFHQ 是一个高质量的人脸图像数据集。它被创建为生成对抗网络的基准。

该数据集包含从 Flickr 抓取的 70000 张高质量 PNG 格式图像，分辨率为 1024x1024。这些图像代表了不同的年龄、种族和图像背景。该数据集涵盖了眼镜、太阳镜、帽子等配饰。

您可以在此处下载数据集：[`github.com/NVlabs/ffhq-dataset`](https://github.com/NVlabs/ffhq-dataset)（最后访问于 2024 年 5 月 14 日）。

![](img/Figure5.5.jpg)

**图 5.5：** FFHQ 数据集下载页面

### Diverse Fake Face Dataset (DFFD)

**Diverse Fake Face Dataset (DFFD)** (Dang, Liu, Stehouwer, Liu, & Jain, 2020)：该数据集包含来自 CelebA、FFHQ 和 FaceForensics++ 数据集的真实图像，以及使用公开可用方法从这些真实图像创建的深度伪造图像。它总共有 58703 张真实图像和 240336 张伪造图像。

该数据集在图像和视频帧中包含 47.7% 的男性受试者和 52.3% 的女性受试者，大多数受试者的年龄在 21 至 50 岁之间。真实和伪造图像的质量既有低的也有高的。因此，该数据集具有多样性，并提供了性别、年龄和图像质量的公平分布。

您可以在此处下载数据集：**[`cvlab.cse.msu.edu/dffd-dataset.html`](https://cvlab.cse.msu.edu/dffd-dataset.html)**（最后访问于 2024 年 5 月 15 日）。

### 1 million Fake Faces 数据集

**1 million Fake Faces 数据集** (Reben, 2019)：该数据集包含使用 AI 创建的一百万张人脸伪造图像。它有 100 个 tar 文件，每个文件包含 10000 张图像。每张图像的分辨率为 1024x1024。

您可以在此处下载数据集：[`archive.org/details/1mFakeFaces`](https://archive.org/details/1mFakeFaces)（最后访问于 2024 年 5 月 15 日）。

### 140K Real and Fake Faces 数据集

**140K Real and Fake Faces 数据集** (Kaggle 140k Real and Fake Faces, 2020)：该数据集包含来自 Flickr-Faces-HQ 数据集的 70000 张真实人脸，以及从 StyleGAN 生成的 1 million FAKE faces 数据集中采样的 70000 张伪造人脸。

你可以在此处下载该数据集：[`www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces/data`](https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces/data)（最后访问于 2024 年 5 月 15 日）。

### FakeAVCeleb 数据集

**FakeAVCeleb** 数据集 (Khalid, Tariq, Kim, & Woo, 2022)：这是一个多模态数据集，包含深度伪造视频和相应的合成克隆音频。该数据集在完整的 CC0 公共领域许可下提供，也可用于商业目的。

你可以在此处下载该数据集：[`github.com/hasam6400/fakevaceleb`](https://github.com/hasam6400/fakevaceleb)（最后访问于 2024 年 5 月 15 日）。

### 韩国深度伪造检测数据集 (KoDF)

**韩国深度伪造检测数据集 (KoDF)** (Kwon, You, Nam, Park, & Chae, 2021)：KoDF 是目前最大的公开可用数据集，包含 62166 个真实视频片段（每个片段 90 秒）、175776 个合成视频片段（每个片段 15 秒或更长），涉及 403 位主要为韩国籍的人物。该数据集包含带有对抗性攻击的片段以及元数据。每个片段代表三种情感类别之一——积极、消极和中性。

该数据集中的深度伪造样本由 6 种不同的合成模型生成——`FaceSwap` (FaceSwap, 2024)、`DeepFaceLab` (Petrov, et al., 2021)、`FSGAN` (Nirkin, Keller, & Hassner, 2019)、`FOMM` (Siarohin, Lathuiliere, Tulyakov, Ricci, & Sebe, 2019)、`ATFHP` (Yi, Ye, Zhang, Bao, & Liu, 2020) 和 `Wav2Lip` (Prajwal, Mukhopadhyay, Namboodiri, & Jawahar, 2020)。

`FaceSwap`、`DeepFaceLab` 和 `FSGAN` 是用于人脸交换的模型，`FOMM` 是一个视频驱动的人脸重演模型，音频驱动的说话人脸头部姿态 (`ATFHP`) 和 `Wav2Lip` 是音频驱动的人脸重演模型。在实际合成前后，视频片段都经过处理以减少噪声并提高清晰度。

你可以在此处下载该数据集：[`deepbrainai-research.github.io/kodf/`](https://deepbrainai-research.github.io/kodf/)（最后访问于 2024 年 5 月 17 日）。

### DeeperForensics-1.0 数据集

**DeeperForensics-1.0 数据集** (Jiang, Li, Wu, Qian, & Loy, 2020)：DeeperForensics-1.0 是用于人脸伪造检测任务的最大数据集。它包含 60000 个视频，总计 1760 万帧。视频中包含来自 26 个国家的 100 名付费演员。

源视频在人物身份、姿势、表情、情绪和视频中显示的光照条件方面具有多样性。应用了真实世界的扰动以提高数据集的多样性和规模，使该数据集成为一个更具挑战性的基准。该基准测试还包含一个隐藏的测试数据集，其中包含在人类评估中获得高欺骗分数的篡改视频。

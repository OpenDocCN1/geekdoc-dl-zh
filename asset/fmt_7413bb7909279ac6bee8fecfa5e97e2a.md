
* O. de Lima, S. F. (2020). Deepfake Detection using Spatiotemporal Convolutional Networks. `arXiv:2006.14749`.

* Passos, L. A., Jodas, D., Costa, K. A., Souza Junior, L. A., Rodrigues, G., Ser, J. D., … Paulo, J. (2024). A Review of Deep Learning-based Approaches for Deepfake Content Detection. `arXiv:2202.06095v3 [cs.CV] 15 Feb 2024`.

* Petrov, I., Gao, G., Chervoniy, N., Liu, K., Marangonda, S., Umé, C., … Zhang, W. (2021). DeepFaceLab: Integrated, flexible and extensible face-swapping framework. `arXiv:2005.05535v5`.

* Prajwal, K., Mukhopadhyay, R., Namboodiri, V., & Jawahar, C. (2020). A lip sync expert is all you need for speech to lip generation in the wild. `28th ACM International Conference on Multimedia.`

* Rahman, M., Liu, R., Wong, C.-W., & Dai, H. (2023). Individualized Deepfake Detection Exploiting Traces Due to Double Neural-Network Operations. `arXiv:2312.08034v1`.

* Reben, A. (2019, 04 18). `Archive 1 million fake faces.` 检索自 Archive.org: [`archive.org/details/1mFakeFaces`](https://archive.org/details/1mFakeFaces)

* Rossler, A., Cozzolino, D., Verdoliva, L., Reiss, C., Thies, J., & Nießner, M. (2019). FaceForensics++: Learning to Detect Manipulated Facial Images. `International Conference on Computer Vision (ICCV)`.

* Rossler, A., Cozzolino, D., Verdoliva, L., Riess, C., Thies, J., & Nießner, M. (2019). `FaceForenscis++ GithHub`. 检索自 [`github.com/ondyari/FaceForensics`](https://github.com/ondyari/FaceForensics)

* Rossler, A., Cozzolino, D., Verdoliva, L., Riess, C., Thies, J., & Nießner, M. (2019). Faceforensics++: Learning to detect manipulated facial images. `The IEEE/CVF international conference on computer vision.` (pp. 1-11). IEEE.

* Sanderson, C., & Lovell, B. C. (2009). Multi-Region Probabilistic Histograms for Robust and Scalable Identity Inference. `Lecture Notes in Computer Science (LNCS), Vol. 5558,`, 199-208.

* Siarohin, A., Lathuiliere, S., Tulyakov, S., Ricci, E., & Sebe, N. (2019). First order motion model for image animation. `Advances in Neural Information Processing Systems (NeurIPS).`

* Takamichi, S. (2017). `JSUT Dataset`. 检索自 [`sites.google.com/site/shinnosuketakamichi/publication/jsut?pli=1`](https://sites.google.com/site/shinnosuketakamichi/publication/jsut?pli=1)

* Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., … Polosukhin, I. (n.d.). Attention Is All You Need. `arxiv.org`.

* `Vice Journal`. (2024, 4 18). 检索自 vice: [www.vice.com](http://www.vice.com)

* Wang, S.-Y., Wang, O., Zhang, R., Owens, A., & Efros, A. A. (2020). CNN-generated images are surprisingly easy to spot... for now. `CVPR.`

* Wang, X., Yamagishi, J., Todisco, M., Delgado, H., Nautsch, A., Evans, N., … Vestman, V. (2020). ASVspoof 2019: A large-scale public database of synthesized, converted and replayed speech. `Computer Speech & Language`.

* Wong, Y., Chen, S., Mau, S., Sanderson, C., & Lovell, B. C. (2011). Patch-based Probabilistic Image Quality Assessment for Face Selection and Improved Video-based Face Recognition. `IEEE Biometrics Workshop, Computer Vision and Pattern Recognition (CVPR) Workshops` (pp. 81-811). IEEE.

* Yang, X., Li, Y., & Lyu, S. (2019). Exposing Deep Fakes Using Inconsistent Head Poses. `IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP).`

* Yang, X., Li, Y., & Lyu, S. (2019). Exposing deep fakes using inconsistent head poses. `ICASSP 2019-2019 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP).` (pp. 8261-8265). IEEE.

* Yi, R., Ye, Z., Zhang, J., Bao, H., & Liu, Y. (2020). Audio-driven talking face video generation with learning-based personalized head pose. `arXiv:2002.10137`.

* Zi, B., Chang, M., Chen, J., Ma, X., & Jiang, Y.-G. (2021). WildDeepfake: A Challenging Real-World Dataset for Deepfake. `arXiv:2101.01456v1`.

在本章中，我们将学习用于构建深度伪造检测系统的深度学习方法。我们将探索强大的深度学习技术，如卷积神经网络及其变体（如 `XceptionNet`、胶囊网络），这些技术用于检测深度伪造的图像和视频。我们还将介绍用于深度伪造检测的循环神经网络、注意力机制和 `Transformer` 模型等技术。

## 结构

在本章中，我们将讨论以下主题：

* 深度伪造检测的必要性
* 深度伪造生成技术的演变
* 深度伪造检测工具
  * 几款商业深度伪造检测工具
  * 几款开源深度伪造检测工具
* 深度伪造检测技术
  * 卷积神经网络
  * `XceptionNet` 架构
  * 循环神经网络
  * 生成对抗网络
  * 变分自编码器
  * 胶囊网络
  * 注意力机制
  * `Transformer` 模型

## 深度伪造检测的必要性

深度伪造是一种经过操纵或完全合成的信息，以图像、视频、音频或这些模态的混合形式呈现，但看起来却很真实。通常，深度伪造涉及将原始人物的图像、声音、信息或行为替换为其他人或其他事物的，意图欺骗或造成伤害。

深度伪造生成技术已经发展到如此程度，以至于超逼真的深度伪造品人眼和人耳难以分辨。恶意用户很容易滥用深度伪造品进行不道德、非法、反社会或反国家的活动。只需少量数据和一台简单的计算机，任何人都可以使用许多现有且公开可用的深度伪造创建应用程序来制作深度伪造品。在 2023 年，使用深度伪造品的欺诈企图增加了 3000%（深度伪造欺诈增加 3000%，2023）。这归因于易于获取的深度伪造生成工具和生成式人工智能平台。

已有多起深度伪造名人色情、报复性色情或学生深度伪造色情的报道。曾发生过利用深度伪造视频和音频破坏银行安全系统的事件。

以下是滥用深度伪造品已知的威胁：

* 身份盗窃、声誉损失及其造成的心理伤害。
* 传播错误信息和误导公众
* 金融欺诈和安全漏洞
* 对民主、国家安全和社会和谐的威胁
* 削弱对媒体和新闻等机构的信任

面对日益增长的深度伪造威胁，开发能够检测深度伪造媒体的系统至关重要，以便减轻其传播和影响。强大的深度伪造检测系统对于应对日益增长的操纵媒体威胁至关重要。

然而，由于深度伪造品形式多样且发展迅速，单一的深度伪造检测系统或软件极难检测所有类型的深度伪造品。所有 AI 检测方法都有失败率，研究人员的目标是构建更强大的检测方法，以维护和认证我们所接触的媒体和信息的真实性。

## 深度伪造生成技术的演变

计算机视觉是人工智能的一个领域，使计算机能够分析和理解来自图像和视频的视觉数据。它允许计算机从视觉数据中提取信息。计算机视觉涉及使用大量数据来训练机器学习模型以识别模式。

计算机视觉的研究历史悠久。1997 年，计算机视觉研究人员使用机器学习创建了一个程序，可以改变视频片段中人物的唇部动作，使其看起来在说与原始片段中不同的话。

在 2010 年代中期，研究人员开始使用深度神经网络进行计算机视觉任务，如人脸识别和图像分类。2013 年和 2014 年，当变分自编码器（`VAE`）（Kingma & Welling, 2013）、生成对抗网络（`GAN`）和架构被引入时，深度神经网络开始用于生成图像和视频内容，由此开启了合成内容的时代。

在深度伪造图像/视频中，可以使用两种主要技术——替换和重演——来改变真实人物的身份，使其成为深度伪造的受害者。替换或换脸意味着将一个人的脸替换为另一个人的脸。这改变了被操纵图像或视频中人物的身份。重演是一种操纵，其中人物的身份保持不变，但通过复制另一个人的动作/言语/表情来改变其行为/言语/表情。2015 年，`LSTM`深度神经网络（Shimba, Sakurai, Yamazoe, & Lee, 2015）被用于面部重演任务。

“深度伪造”一词出现在 2017 年，当时一位 Reddit 用户创建了一个名为“r/deepfakes”的页面（[www.vice.com](http://www.vice.com), 2017），在上面分享了使用 AI 技术制作的色情视频。这些视频包含了许多名人电影明星的深度伪造品。很快这个页面就被下线了；然而，深度伪造品的爆发已经开始。

2017 年，条件对抗网络被用于创建通用的图像到图像翻译解决方案（`pix2pix`）（Isola, Zhu, Zhou, & Efros, 2017）。这些网络不仅学习了从输入图像到输出图像的映射，还学习了一个损失函数来训练这种映射。通过这种方法，研究人员可以从标签地图合成照片、从边缘地图重建对象、为图像着色等等。

2018 年，研究人员引入了条件生成对抗网络和语义标签地图，以生成高分辨率的逼真图像（Wang et al., 2018）。

2019 年，研究人员引入了模型，用于将身体动作从一个人转移到另一个人，使用从互联网收集的视频（Zhou, Wang, Fang, Bui, & Berg, 2019）。在这种方法中，研究人员使用单个视频来训练模型，以生成该视频中人物的视频，并将其与其他视频中其他人的目标运动风格相结合。该方法使用了两个生成网络——一个用于在目标姿势中生成前景逼真图像，另一个用于将此前景与适当的背景相结合，并融入阴影、反射等特征。

自那时起，使用基于深度学习技术构建的公开可用应用程序来生成虚假内容或操纵真实内容变得相当容易和便捷。只需配备图形处理单元（`GPU`）的计算机和开源免费软件，任何人都可以创建深度伪造品。

## 深度伪造的生成

创建深度伪造品通常涉及以下步骤（how-easy-is-it-to-make-and-detect-a-deepfake, 2022）：

1. 收集源媒体和目标媒体的数据。对于深度伪造视频创建，这意味着收集源视频和目标视频的视频片段。源视频和目标视频片段的时长都应长达几分钟。源视频和目标视频之间必须有相似性；否则，通过混合源视频和目标视频创建的视频或图像将显示出明显的操纵痕迹。
2. 将源视频和目标视频分割成帧。
3. 通过源视频帧和目标视频帧中的人脸关键点识别人脸。
4. 像编码器/解码器网络这样的深度神经网络模型，是在来自源视频帧和目标视频帧的对齐人脸集上进行训练的。这些视频中经过对齐和遮罩处理的人脸批次，被作为输入送入同一个编码器网络。编码器学习所有输入人脸的低维潜在表示。这些潜在表示被传递给两个独立的解码器。解码器尝试分别从潜在表示中重建源视频和目标视频。

   解码器生成的人脸与原始人脸进行比较以计算损失。损失通过反向传播来更新编码器-解码器网络的权重。这个学习过程会持续固定的轮数，或者直到损失达到可接受的水平。

5. 现在，训练好的深度神经网络可以用于创建深度伪造。例如，要在两个视频帧中交换人脸，将一个帧中经过对齐和遮罩处理的输入人脸送入编码器，而编码器已经学习了源视频和目标视频中人脸的潜在表示。当编码器的输出被送入解码器 B 时，它将生成一个包含与输入帧人脸交换后的人脸的帧。
6. 最后，对输出帧进行后处理，以去除任何明显的伪影，纠正诸如颜色不一致等错误，并将它们组合成一个输出视频，其中人物的脸部已被目标视频（训练期间使用）中的脸部替换。有许多工具可用于对 AI 生成的视频进行后处理。

训练用于生成高质量深度伪造的复杂 AI 模型需要强大的计算能力。有限的资源可能导致质量较低的结果，最终产品中出现伪影或不一致。

除了计算需求外，生成的深度伪造媒体的质量还取决于以下因素：

* 训练视频的质量和数量（以分钟计的时长），包括源视频和目标视频片段。为了生成逼真的深度伪造，生成模型需要关于目标人物的大量视觉信息（面部表情、皮肤纹理、光照变化）。低分辨率或有限的训练数据可能导致模糊、看起来不自然的深度伪造。

  训练数据应涵盖目标人物可能处于的各种姿势、表情、光照条件和角度。多样化的数据集使 AI 能够更好地泛化，并在不同场景中创建令人信服的深度伪造。

* 深度神经网络的架构，例如深度、潜在节点数量、编码和解码维度。更复杂的模型可以捕捉更精细的细节和细微差别，从而产生更逼真的深度伪造。然而，这些模型需要更多的计算能力和训练时间。

* 超参数，例如训练轮数、学习率、损失函数和训练算法，会显著影响最终输出的质量。

* 用于处理源视频和叠加目标人物脸部的特定技术会影响质量。更先进的技术可以处理诸如眼球运动、眨眼模式和头部姿势等微妙细节，从而创建更令人信服的深度伪造。确保深度伪造视频中帧之间的平滑过渡非常重要。使用后处理技术来去除不一致的光照、生硬的动作或不自然的眨眼模式，可以显著提高最终输出的质量。

## 深度伪造检测工具

深度伪造媒体的检测工具既有付费的商业产品或服务，也有开源实现。让我们来看一些可用于深度伪造检测的商业和开源工具。

### 几款用于深度伪造检测的商业工具

1. `Sensity` (Sensity, 2024) 是一个用于图像、音频和视频深度伪造检测的在线平台。它可以识别人脸交换、人脸重演、GAN 生成的人脸、合成音频、唇形同步和 AI 生成的图像。它还提供诸如身份证件验证、人脸识别、活体检测、在 KYC 服务中防止深度伪造注入，以及对图像、视频和音频进行 AI 驱动的取证分析等服务。

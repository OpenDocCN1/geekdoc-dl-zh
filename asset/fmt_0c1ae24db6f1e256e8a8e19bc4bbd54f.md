
# 变分自编码器（VAEs）

变分自编码器（VAEs）是一种神经网络架构，它学习以编码和解码数据的方式，使得编码表示可以用来生成新的、相似的数据。

# 受限玻尔兹曼机（RBMs）

受限玻尔兹曼机（RBMs）是一种具有两层（可见层和隐藏层）的神经网络，它学习输入数据的概率模型。

# 生成对抗网络（GANs）

生成对抗网络（GANs）是一种生成模型，它使用两个称为生成器和判别器的神经网络。

## GANs（生成对抗网络）

GANs 是由 Ian Goodfellow 及其合作者于 2014 年引入的一种特定类型的生成式人工智能。GANs 是一种具有生成器网络和判别器网络对抗性训练过程的生成式人工智能模型。

GANs 的独特之处在于它们的对抗性训练过程，这个过程涉及两个称为生成器和判别器的神经网络。

生成器试图根据随机噪声作为输入来生成数据，然后生成样本作为输出。相比之下，判别器试图区分来自训练集的真实数据和生成器产生的伪造数据。以下是训练过程的步骤：

- 生成器试图产生尽可能逼真的假数据。
- 判别器试图提高区分真实数据和伪造数据的能力。
- 这个过程类似于一个伪造者试图创作一幅假画，而一个艺术侦探则试图检测哪一幅是假的。随着时间的推移，伪造者变得越来越擅长创作画作，以至于侦探无法分辨真伪。

GANs 的优势包括以下方面：

- 他们可以生成非常高质量的数据，尤其是图像。
- 它们不需要对数据分布进行任何显式的建模。

GANs 的挑战包括以下方面：

- 训练可能不稳定，并且对超参数的选择敏感。
- 它们可能会遭受模式坍塌的问题，其中生成器产生的样本种类有限。

## 什么是扩散？

在本质上，生成式人工智能中的*扩散*是关于模拟一个过程，其中数据逐渐从噪声细化到逼真的样本。这个过程受到扩散的想法的启发，即随着时间的推移，事物会扩散并混合，但应用于数据生成的背景下。

在生成式人工智能的背景下，扩散并不指物理或生物意义上的粒子被动移动。相反，它通常指的是扩散模型，这是一种生成模型类别，它通过模拟扩散过程来生成新的数据样本。

以下列表包含了生成式 AI 中扩散的主要方面：

- 扩散模型
- 噪声驱动过程
- 表示分数匹配
- 生成过程

*扩散模型*通过模拟扩散过程生成新的数据样本。从一个随机样本开始，它们通过一系列噪声更新迭代地细化这个样本，直到它成为目标数据分布中的一个样本。

*噪声驱动过程*指的是扩散模型向/从数据样本中添加和移除噪声的事实。具体来说，这个过程从真实数据点开始，然后通过一系列步骤添加噪声，直到它变成纯随机噪声。接下来，生成过程涉及逆转这个噪声添加过程，从随机噪声回到类似于真实数据的样本。

分数匹配技术指的是模型学习预测噪声数据和原始数据之间差异（或“分数”）的方式。通过学习这个分数，模型理解了如何去噪数据，这对于生成过程是有用的。

生成过程步骤是在模型训练完成后发生的推理步骤。在这个步骤中，扩散模型从一个随机噪声样本开始，然后通过一系列步骤迭代地使用学习到的去噪分数细化这个样本。这个过程逐渐将噪声转换成类似于目标数据分布中某个样本的样本。

扩散模型可以生成高质量的样本，并且已经证明在与其他生成模型如 GANs 和 VAEs 的竞争中表现良好。与其他生成模型一样，扩散模型可用于数据生成、图像合成、修复、超分辨率以及其他需要生成新数据样本的任务。

### 扩散图像样本

以下 URL 是一个从给定图像生成扩散图像的在线应用：[`replicate.com/tommoore515/material_stable_diffusion`](https://replicate.com/tommoore515/material_stable_diffusion)。

图 10.1 展示了指定为前述链接输入图像的 `sample3.tiff` 的内容，以及图 10.1 展示的生成的扩散图像。

![图像](img/transformer-bert-and-gpt-img10.1.jpg)

***图 10.1*** 基于 CSS3 的图像

![图像](img/transformer-bert-and-gpt-img10.2.jpg)

***图 10.2*** 扩散图像

该应用的代码作为 GitHub 仓库提供：

[`github.com/TomMoore515/material_stable_diffusion`](https://github.com/TomMoore515/material_stable_diffusion)

### 扩散模型与 GANs

根据 OpenAI 于 2021 年 6 月发表的一篇论文，标题为“Diffusion Models Beat GANs on Image Synthesis”，扩散模型在图像合成方面可以超越生成模型（附带一些限制）：[`arxiv.org/pdf/2105.05233.pdf`](https://arxiv.org/pdf/2105.05233.pdf)。

以下文章讨论了 GAN 与扩散模型之间的比较，以及如何在这两种选项之间做出选择的建议：

[`analyticsindiamag.com/diffusion-models-vs-gans-which-one-to-choose-for-image-synthesis/`](https://analyticsindiamag.com/diffusion-models-vs-gans-which-one-to-choose-for-image-synthesis/)

### 什么是扩散器和 DDPMs？

*扩散器* 指的是 SOTA 扩散模型（用 PyTorch 编写），可用于多种模态，如图像和音频生成，相关的 Github 仓库位于：[`github.com/huggingface/diffusers`](https://github.com/huggingface/diffusers)。更多信息可以在网上找到：

[`towardsdatascience.com/hugging-face-just-released-the-diffusers-library-846f32845e65`](https://towardsdatascience.com/hugging-face-just-released-the-diffusers-library-846f32845e65)

去噪扩散概率模型（DDPMs）是深度生成模型，是 DALL-E 2 和 Imagen 图像生成的基石：

[`medium.com/mlearning-ai/enerating-images-with-ddpms-a-pytorch-implementation-cef5a2ba8cb1`](https://medium.com/mlearning-ai/enerating-images-with-ddpms-a-pytorch-implementation-cef5a2ba8cb1)

## CLIP (OpenAI)

CLIP 是对比语言-图像预训练（Contrastive Language-Image Pre-training）的缩写，是由 OpenAI 开发的模型。虽然它本身不是一个生成模型，但它被设计用来理解与自然语言配对的图像，弥合视觉和语言任务之间的差距。

CLIP 是一个旨在理解和弥合视觉与语言之间差距的模型。通过学习将图像与自然语言描述关联起来，它实现了可以应用于各种任务的通用理解，无论是在视觉任务中还是在与生成模型结合的场景中。CLIP 包含以下组件：

- 训练机制
- 对比学习
- 零样本学习

*训练机制* 涉及到大量图像与文本描述的配对。目标是确保图像及其对应的文本描述在嵌入空间中更接近，而其他不匹配的配对则被推开。

*对比学习* 是训练机制的基础。在这种方法中，模型学习区分正对（正确的图像-文本匹配）和负对（随机的图像-文本组合）。

*零样本学习* 是 CLIP 可以在不进行微调的情况下执行任务的功能。给定一组用自然语言描述的类别，CLIP 可以将新图像分类到这些类别中，而无需为每个类别提供特定于任务的训练数据。

CLIP 可以使用相同的模型处理广泛的视觉任务。这包括图像分类、目标检测，甚至与其他生成模型结合时的一些图像生成形式。

虽然 CLIP 不是一个生成模型，但它可以与生成模型配对，用于有趣的应用。例如，当与 VQ-VAE-2（一个生成模型）这样的模型结合时，CLIP 可以通过文本描述来引导生成过程，从而产生一个可以从文本提示生成图像的系统。

虽然 CLIP 被设计成健壮的，但它可能仍然容易受到复杂的对抗攻击，但与传统的模型相比，它通常提供了更好的抵抗力。CLIP 还提供了可迁移性，因为其对图像和文本的理解使得 CLIP 能够将其知识迁移到广泛的任务中，而无需针对特定任务进行微调。

## GLIDE (OpenAI)

GLIDE 是 Guided Language-to-Image Diffusion for Generation and Editing 的缩写，它由一个 CLIP 嵌入和一个与 DALL-E 相比有竞争力的扩散模型组成，尽管 GLIDE 的体积小于 DALL-E 的三分之一。

更多详细信息将在以下子节中提供。DALL-E 是一个 VQVAE：

[`towardsdatascience.com/DALL-E2-explained-the-promise-and-limitations-of-a-revolutionary-ai-3faf691be220`](https://towardsdatascience.com/DALL-E2-explained-the-promise-and-limitations-of-a-revolutionary-ai-3faf691be220)

GLIDE 通过文本转换器对语言提示进行编码，除了文本之外，GLIDE 还可以处理通过 NLP 提示修改过的图像，以插入新对象。GLIDE 还可以通过各种其他效果增强图像，例如反射和阴影效果。实际上，有些人更喜欢 GLIDE，因为它具有功能集。以下链接提供了有关 GLIDE 的更多详细信息：

[`www.marktechpost.com/2021/12/29/openai-introduces-glide-model-for-photorealistic-image-generation/`](https://www.marktechpost.com/2021/12/29/openai-introduces-glide-model-for-photorealistic-image-generation/)

现在你已经了解了 CLIP 和 GLIDE，让我们来探索一些执行文本到图像生成的工具，这是下一节的主题。

## 文本到图像生成

由于新图像生成工具（如 DALL-E、Craiyon 和 Stable Diffusion）的可用性，文本到图像生成正处于令人难以置信的创新之中。其他工具正在开发中，对更好功能支持的竞赛仍在继续。确实，图像生成正在经历一场复兴，将对艺术家、设计师以及提供图形相关工具和产品的公司产生深远的影响。

随着文本到图像生成技术的成功，也出现了一些争议，例如版权问题。例如，Getty Images 提供了近 5 亿张图片的库，由于对这类图像合法性的担忧，它禁止将 AI 生成的图片上传到其图像库。其他实施类似禁令的网站包括 Newgrounds 和 PurplePort。另一个有争议的事件涉及一个美术比赛，该比赛授予了一个 AI 生成的艺术作品奖项。此外，艺术家和 UI 图形领域相关人员对基于 AI 的艺术和设计可能对他们的职业生涯产生的不利影响感到日益担忧。

请记住，一些图像生成工具，如 Craiyon 和 DALL-E，可以通过 API 调用或 Web 界面访问，而 Stable Diffusion 则可在您的机器上下载。具体来说，Stable Diffusion 的 GitHub 仓库可在网上访问：

[`github.com/CompVis/stable-diffusion`](https://github.com/CompVis/stable-diffusion)

最近，文本到图像生成模型迅速涌现，其中一些（包括 DALL-E）基于 GPT-3。在大多数情况下，基于 AI 的生成艺术技术专注于特定领域的功能，例如图像到图像或文本到图像。目前，以下模型在图像生成方面提供了最先进的能力，并且它们使用基于 NLP 的技术来创建令人印象深刻的高质量图像：

- Stable Diffusion
- DALL-E 2（OpenAI）
- Glide（OpenAI）
- Imagen（谷歌）
- Muse
- Make-a-Scene（Meta）
- Diffuse the Rest
- Latent Diffusion
- DreamBooth（谷歌）

更多信息，请参阅以下网站：

[`www.howtogeek.com/830870/best-ai-image-generators/`](https://www.howtogeek.com/830870/best-ai-image-generators/)

DALL-E 2 模型可以说是第一个高级基于 AI 的图像生成模型。

### Stability AI 和 Stable Diffusion

Stability AI 是一家盈利公司，与视频编辑初创公司 RunwayML 合作创建了 Stable Diffusion，这是一个开源的文本到图像生成器。

目前，Stable Diffusion 在 DALL-E 2 和 Midjourney 等竞争对手中获得了显著的关注。确实，开源社区使得 Stable Diffusion 成为（到目前为止）竞争中的图像到文本模型的领导者。

以下 GitHub 仓库包含了一个基于 Stable Diffusion 文本到 2D 图像模型的文本到 3D Dreamfusion 的实现：

[`github.com/ashawkey/stable-dreamfusion`](https://github.com/ashawkey/stable-dreamfusion)

前面的仓库包含一个可在线访问的 Google Colaboratory Jupyter 笔记本：

[`colab.research.google.com/drive/1MXT3yfOFvO0ooKEfiUUvTKwUkrrlCHpF`](https://colab.research.google.com/drive/1MXT3yfOFvO0ooKEfiUUvTKwUkrrlCHpF)

其他 Stable Diffusion 工具也在线可用：

[`huggingface.co/spaces/lnyan/stablediffusion-infinity`](https://huggingface.co/spaces/lnyan/stablediffusion-infinity)

[`huggingface.co/spaces/sd-concepts-library/stable-diffusion-conceptualizer`](https://huggingface.co/spaces/sd-concepts-library/stable-diffusion-conceptualizer)

[`huggingface.co/spaces/fffiloni/whisper-to-stable-diffusion`](https://huggingface.co/spaces/fffiloni/whisper-to-stable-diffusion)

### Imagen (Google)

Google 创建了 Imagen，这是一种文本到图像的扩散模型（类似于 GLIDE），它还通过文本转换器编码语言提示：[`imagen.research.google/`](https://imagen.research.google/)。

Google 研究人员确定，在仅文本语料库上预训练的通用 LLM 在编码文本进行图像合成方面非常有效。其他两个值得注意的细节：Imagen 在 COCO 数据集上实现了 SOTA 分数，并且人类将 Imagen 评为高于其他图像生成工具。

以下 Github 仓库包含一个优于 DALL-E 2 的 Imagen PyTorch 实现：[`github.com/lucidrains/imagen-pytorch`](https://github.com/lucidrains/imagen-pytorch)。

Imagen 使用场景的文本描述来生成高质量图像。有关 Imagen 的工作原理的更多详细信息，请在此处查看：

[`www.reddit.com/r/MachineLearning/comments/viyh17/d_how_imagen_actually_works/`](https://www.reddit.com/r/MachineLearning/comments/viyh17/d_how_imagen_actually_works/)

[`www.assemblyai.com/blog/how-imagen-actually-works/`](https://www.assemblyai.com/blog/how-imagen-actually-works/)

DALL-E 2 和 Imagen 之间的有趣比较已在线发布：

[`www.linkedin.com/pulse/google-imagen-vs-openai-dalle-2-ritesh-kanjee/`](https://www.linkedin.com/pulse/google-imagen-vs-openai-dalle-2-ritesh-kanjee/)

Google 还创建了 DrawBench，这是一个用于对文本到图像模型进行排名的基准，以及一个可在线访问的 Imagen 提示列表：

[`docs.google.com/spreadsheets/d/1y7nAbmR4FREi6npB1u-Bo3GFdwdOPYJc617rBOxIRHY/edit#gid=0`](https://docs.google.com/spreadsheets/d/1y7nAbmR4FREi6npB1u-Bo3GFdwdOPYJc617rBOxIRHY/edit#gid=0)

### Make-a-Scene (Meta)
